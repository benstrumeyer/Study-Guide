---
tags: [iis, windows, web-server, tools]
---

# IIS: Tools

> The staff engineer's instrument panel for IIS — what each instrument answers, how you actually use it under fire, and what to wire up before the incident finds you.

IIS is not one system you observe through one window. It is a stack: HTTP.sys in the kernel, the `w3wp.exe` worker in user mode, the module pipeline inside that worker, and a tree of XML config that governs all of it. Every tool in this panel looks at a different layer. The staff move is knowing which window shows the layer where your problem actually lives — so you do not spend twenty minutes reading access logs for a failure that never reached user mode. If any of the object-model or pipeline terms below feel loose, keep [./concepts.md](./concepts.md) and [./dictionary.md](./dictionary.md) open beside this.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **IIS Manager (`inetmgr`)** | "What is the current shape of the tree, and what does the GUI think is configured?" | Orientation on an unfamiliar box; one-off changes; confirming a config actually took |
| **`appcmd.exe`** | "What is the *exact* config, as text, and can I change it scriptably?" | Auditing, diffing, and scripting config; listing live worker processes and in-flight requests |
| **PowerShell (WebAdministration / IISAdministration)** | "Can I automate this repeatably across boxes?" | Provisioning, farm-wide changes, anything you want in source control |
| **W3C access logs** | "What requests arrived, and what status/substatus did each get?" | Post-hoc forensics; traffic patterns; the first evidence pull in almost any incident |
| **Failed Request Tracing (FRET)** | "For *this* failing request, which pipeline stage or module broke it, and how long did each take?" | Any failure that leaves no application log; slow-request hunts; auth mysteries |
| **`netsh http show ...`** | "What does the *kernel* believe — URL reservations, SSL cert bindings, current service state?" | Bindings that 'exist' in the GUI but don't serve; 503s with no worker; TLS-won't-bind puzzles |
| **Event Viewer / ETW** | "Did Windows itself log a crash, a WAS/WWW Service event, or an ANCM startup failure?" | Worker crashes, pool-start failures, ASP.NET Core boots that die before Kestrel is healthy |
| **Performance Monitor (perfmon)** | "Is this a capacity/contention problem, and where is the queue?" | Latency under load; thread/queue exhaustion; memory growth over hours |
| **Sysinternals (Process Explorer, Process Monitor)** | "What is `w3wp` actually doing — which files, registry keys, handles, threads?" | Access-denied puzzles, native hangs, "it can't find a file it clearly has" |
| **Certificate store (`certlm.msc`) + `netsh http show sslcert`** | "Which cert is bound, is its chain intact, does its private key exist and is it readable?" | Every TLS trust failure and every cert-rotation change |

---

## Core tools, deeply

### IIS Manager (`inetmgr`)

**What it is.** The MMC snap-in that renders the whole object model — sites, applications, pools, bindings, and the per-feature config panes — as a clickable tree.

**How a staff engineer actually uses it.** Not primarily for making changes. You open `inetmgr` to *orient* — to read the shape of a box you did not build in the first ninety seconds: how many pools, which pipeline mode and identity each runs, which sites share an IP, which apps are nested. The single most valuable button in the whole GUI is **Configuration Editor**: it lets you navigate to any config section (say `system.webServer/aspNetCore`) and, crucially, shows you *which config file* a given value is coming from and generates the equivalent `appcmd`/PowerShell for the change you are about to make. That is how you learn where a setting truly lives instead of guessing.

**One power move.** Use the **Worker Processes** view (visible when you select the server node) to see live `w3wp` processes, then double-click one to see its **currently executing requests** — the URL, the pipeline state, and the elapsed time of every request in flight *right now*. That is a real-time hang detector built into the GUI.

**Blind spot.** It shows you the *merged, effective* config and the user-mode world. It cannot show you what HTTP.sys in the kernel believes, and it happily displays a binding that the kernel will refuse to serve. When the GUI says "this is configured" but the request never arrives, the GUI is the wrong window — go to `netsh`.

### `appcmd.exe`

**What it is.** The command-line front end to the same config model the GUI edits, living at `%windir%\System32\inetsrv\`. It reads and writes the exact XML files.

**How a staff engineer actually uses it.** As the *truth serum* for config. The GUI merges and hides; `appcmd list config` shows you the resolved configuration section as text you can pipe, diff, and paste into a ticket. Two commands earn their keep in incidents: `appcmd list wp` tells you which pools have a live worker and its PID (a pool with no worker is your 503 story starting to write itself), and `appcmd list requests` dumps every request executing across all workers with its age — the fastest possible "what is stuck?" from a terminal, no GUI round-trip.

**One power move.** Capture a full config snapshot as text before and after any change (`appcmd list config` scoped to the app, plus the site/pool definitions) and diff them. Now your change has a reviewable delta, and if it breaks something you know *exactly* what moved. This is how you make IIS config behave like code even on a box with no automation.

**Blind spot.** It operates on config and process state, not on request *content* or timing detail. It will tell you a handler mapping exists; it will not tell you that the handler threw at `ExecuteRequestHandler`. For that you need FRET.

### PowerShell (WebAdministration / IISAdministration modules)

**What it is.** The `IIS:\` drive and cmdlets that expose sites, pools, apps, and bindings as objects you can script. `IISAdministration` is the newer, more direct wrapper over the config API; `WebAdministration` is the older one you will still find everywhere.

**How a staff engineer actually uses it.** For anything that must happen the *same way twice* — provisioning a new node, applying a hardening baseline, rotating a cert across a farm. The staff instinct is: if you did it by hand in `inetmgr`, you will do it slightly differently on the next box and spend a Friday finding out why node 2 behaves differently from node 1. You write it once, check it in, and run it everywhere.

**One power move.** Keep a small script that *reads* the live config off a reference node and asserts it against a checked-in baseline — a drift detector. Run it on a schedule and you find the manual 3 a.m. change someone made before it becomes an incident.

**Blind spot.** Two cmdlet families with overlapping, subtly different semantics is itself a hazard — mixing `WebAdministration` and `IISAdministration` in one script produces confusing state. It also cannot reach the kernel/Schannel layer; TLS protocol enablement lives in the registry, not in these modules.

### W3C access logs

**What it is.** One-line-per-request text logs IIS writes to disk, one file per site per rollover period, with configurable fields: client IP, method, URI stem and query, **status**, **substatus (`sc-substatus`)**, `win32-status`, `time-taken`, and bytes.

**How a staff engineer actually uses it.** As the first evidence pull, and with three fields most people ignore. **`sc-substatus`** turns a generic `403` into a specific root cause — `403.14` is directory-listing-denied, `500.19` is a malformed/locked `web.config`. **`win32-status`** is the underlying Windows error code and often names the real failure (e.g., a `2` for file-not-found behind a `404`). **`time-taken`** is your latency histogram hiding in plain sight — grep and sort it and the slow endpoints announce themselves. The move is to add `sc-substatus`, `win32-status`, and `time-taken` to the logged fields *before* you need them, then use LogParser (or any SQL-over-text tool) to aggregate.

**One power move.** Parse `time-taken` into a percentile distribution per URI stem. A p50 that is fine with a p99 that is catastrophic tells you it is a tail problem — contention or an external dependency — not a uniformly slow endpoint, and that redirects your entire investigation.

**Blind spot.** The log records what *completed* through IIS. A request that HTTP.sys rejected or queued and dropped may leave nothing here — which is exactly why a "no logs at all" symptom points you *down* to the kernel, not up to the app.

### Failed Request Tracing (FRET)

**What it is.** IIS's deep-trace mechanism. You define a rule — match on a status range, a URL pattern, or a `time-taken` threshold — and IIS writes a full XML trace of every pipeline event for matching requests: which module ran at each stage, timing between stages, and any error detail each module emitted.

**How a staff engineer actually uses it.** As the scalpel for failures that leave no application log — auth rejections, config-time 500s, module ordering problems, and *slow* requests. The underused mode is the **time-taken trigger**: set a rule to trace any request over some threshold and IIS captures the full pipeline breakdown of your slow requests automatically, showing you exactly which stage ate the milliseconds. That converts "the site is sometimes slow" into "the `AuthenticateRequest` stage is spending 4 seconds," which is a solvable problem.

**One power move.** Scope the rule tightly — one URL, one status, or a narrow time band — so you get a handful of rich traces instead of a flood. A FRET rule left wide open on a busy site generates gigabytes and becomes its own incident. Precision is the skill.

**Blind spot.** FRET sees the pipeline *inside* the worker. If the request never reached the worker (kernel reject, pool not started, HTTP.sys queue full), FRET has nothing to trace. Absence of a FRET trace for a "failing" request is itself a signal: the failure is below the pipeline.

### `netsh http show ...`

**What it is.** The command-line window into HTTP.sys, the kernel-mode listener. `show servicestate` dumps the live kernel view of every registered URL, the request queues, and connections. `show urlacl` lists which accounts are allowed to reserve which URL prefixes. `show sslcert` lists the certificate-to-endpoint bindings the kernel holds.

**How a staff engineer actually uses it.** As the answer to "the GUI says it is configured but nothing serves." IIS Manager edits user-mode config; the kernel is a separate world with its own reservations and SSL bindings that can drift out of sync. When a binding refuses to work, `netsh http show servicestate` tells you whether the kernel even knows about that URL, and `show sslcert` tells you whether a cert is actually bound to that IP:port at the kernel — the layer where TLS is truly wired.

**One power move.** When TLS "won't bind" or a site silently fails HTTPS, `netsh http show sslcert` reveals the bound cert hash *and* the application ID and store — letting you catch a binding pointing at a thumbprint whose cert was deleted, or bound in the wrong store. That is a failure no user-mode tool will show you clearly.

**Blind spot.** It speaks kernel truth but knows nothing about your application, your handler mappings, or why the app throws once the request is safely delivered. It is the bottom of the stack, not the top.

### Event Viewer / ETW

**What it is.** The Windows event log. IIS-adjacent components write here: **WAS** and the **World Wide Web Publishing Service** log pool start/stop/crash events; the **Application** log captures unhandled worker exceptions and .NET runtime errors; and the **ASP.NET Core Module (ANCM)** writes startup-failure events here when a hosted app dies before it can log anything itself.

**How a staff engineer actually uses it.** As the crash and cold-start ledger. When a pool won't stay up or a worker recycles under a crash, the System/Application logs carry the faulting-module name and the exception — the thing the access log can't tell you because the request never completed. For ASP.NET Core specifically, an app that 500.30/500.31s at startup logs the reason to the Application log via ANCM, which is frequently the *only* place the true cause (a missing dependency, a bad config value read at boot) appears.

**One power move.** When you see rhythmic recycles, correlate the Application-log crash timestamps against the pool's configured recycle schedule and against a memory-limit event. If crashes align with a memory ceiling you set, it is not a crash — it is your own recycle policy, and the fix is config, not code.

**Blind spot.** It is coarse. It tells you a worker died and often what faulted, but rarely the request-level path that got it there. Pair it with FRET (for the pipeline) or a memory dump (for the call stack).

### Performance Monitor (perfmon)

**What it is.** The Windows counter system. IIS exposes counter sets — Web Service, W3SVC_W3WP, ASP.NET / ASP.NET Core, and HTTP Service Request Queues — plus process, CPU, memory, and .NET CLR counters.

**How a staff engineer actually uses it.** To decide whether a slowdown is *capacity* or *code*. The counters that matter most are the **request-queue lengths** (both the HTTP.sys queue and the ASP.NET queue) and **current connections / current requests** against CPU. A rising queue with idle CPU means requests are blocked waiting on something — a downstream dependency, a lock, thread starvation — not that the box is out of horsepower. That single distinction changes whether you scale out or go hunting for a blocking call.

**One power move.** Capture a counter set to a data-collector log continuously (a lightweight always-on baseline) so that when latency spikes you can look *backward* at the minutes before, not just forward from the moment you noticed. The shape of the queue right as it started climbing is the tell.

**Blind spot.** Counters describe *symptoms* at aggregate — they tell you a queue grew, not which request or which line of code grew it. They point you at the layer; they don't name the culprit.

### Sysinternals (Process Explorer, Process Monitor)

**What it is.** Free deep-inspection tools. **Process Explorer** shows a live process's threads, handles, loaded DLLs, and stacks. **Process Monitor (ProcMon)** captures every file-system, registry, and process/thread operation with its result code.

**How a staff engineer actually uses it.** As the last resort that actually works. When IIS insists it "can't find" or "can't access" a file that plainly exists with plainly correct permissions, you run ProcMon, filter to the `w3wp` PID, and watch the *exact* path it tries and the *exact* result — and almost always discover it is looking somewhere you didn't expect (a wrong physical path, a probing path, an impersonated identity hitting a share it can't reach) or getting `ACCESS DENIED` under an identity you didn't realize it was using. Process Explorer's thread stacks catch native hangs where the managed tools show nothing.

**One power move.** In ProcMon, filter on `Result` is not `SUCCESS` for the worker PID. The noise collapses and every failed file/registry access the worker just attempted is laid out in order — the fastest route to "IIS is running as an identity that can't read its own content."

**Blind spot.** It shows OS-level operations, not application intent. It tells you the worker got `ACCESS DENIED` reading a key; it doesn't tell you which feature needed that key. You supply the interpretation.

### Certificate store + `netsh http show sslcert`

**What it is.** `certlm.msc` is the Local Machine certificate store where IIS server certs live (typically under Personal). `netsh http show sslcert` is the kernel-side view of which cert is bound to which endpoint.

**How a staff engineer actually uses it.** As a *two-window* check, because TLS lives in two places at once. The store tells you whether the cert exists, whether its **full chain** is present (the missing-intermediate problem is the number-one "not trusted" cause), whether it is expired, and — critically — whether its **private key is present and readable by the pool identity**. The `netsh` side tells you what the kernel actually bound. A trust or handshake failure is almost always a disagreement between these two windows.

**One power move.** After importing a renewed cert, verify the pool identity has read access to the *private key* (not just the cert) before flipping the binding. The classic zero-downtime-rotation failure is a perfectly valid new cert whose private key the worker can't read — the handshake dies with a misleading error, and you were looking at the cert dates the whole time.

**Blind spot.** Neither window knows what protocol versions or cipher suites are negotiable — that is Schannel, configured in the registry, inherited by IIS. A cert can be flawless and the connection still fail because the client and Schannel share no acceptable protocol. Treat specific protocol/cipher guidance as time-sensitive and verify current recommendations (see Rung 7 in [./concepts.md](./concepts.md)).

---

## Choosing under pressure

**"The site returns 503 / Service Unavailable."** Go to process state first, not logs. `appcmd list wp` (or the Worker Processes view) — is there a worker at all? No worker usually means the pool is stopped or crash-looping on start: check the Application/System event log for the stop reason. A worker present but 503-ing points at the HTTP.sys queue being full or the pool disabled — `netsh http show servicestate`. Access logs come *after* you know whether a worker exists.

**"It works on HTTP but HTTPS fails or shows 'not trusted'."** Two windows, in order: `certlm.msc` to confirm the cert's chain, expiry, and readable private key; then `netsh http show sslcert` to confirm what the kernel actually bound to that IP:port. If both look right and it still fails, suspect Schannel protocol/cipher mismatch — the layer neither IIS tool controls.

**"Requests are slow, intermittently."** perfmon first to classify: rising request queue with idle CPU = blocked/contended, not capacity. Then a FRET rule with a **time-taken trigger** to capture the pipeline breakdown of the slow requests and name the stage eating the time. Don't start in the access log; `time-taken` there tells you *which* endpoint is slow but not *why*.

**"A request fails with a 4xx/5xx and the app logged nothing."** Read the **substatus** in the access log to narrow the family (`401.2` vs `401.1`, `500.19` vs `500.0`), then set a tightly-scoped FRET rule on that exact status and URL to see which module or pipeline stage produced it. If FRET captures nothing, the failure is below the pipeline — go to `netsh` and the event log.

---

## Setup that pays rent

The incident is not the time to add logging. Everything below is cheap to wire up on a calm afternoon and decisive at 3 a.m.

- **Log the diagnostic fields now.** The default W3C field set is thin. Add `sc-substatus`, `win32-status`, and `time-taken` to every site's logging *before* an incident — otherwise your forensic evidence is missing the three fields that actually localize a fault, and you cannot retroactively enrich logs you already wrote.
- **Pre-stage FRET, keep it disarmed.** Define the tracing provider areas you care about and know the exact scoped rule you'd enable, so during an incident you *arm* a rule rather than *learn the feature*. A tight rule (one URL, one status or a time band) is the difference between three useful traces and a gigabyte of noise that fills the disk mid-incident.
- **Keep an always-on perfmon baseline.** A lightweight data-collector capturing queue lengths, current requests, CPU, worker memory, and .NET CLR counters means that when latency spikes you can look at the minutes *before* it started. Without it you only ever see the aftermath.
- **Snapshot config as text, on a schedule.** Export the full config (`appcmd list config` scopes, plus site/pool/binding definitions) into source control so you always have a known-good baseline to diff against and a drift detector to catch the undocumented manual change. This is what makes "what changed?" answerable.
- **Turn on ANCM stdout / enhanced diagnostics for ASP.NET Core hosts — deliberately, and remember to turn stdout back off.** A boot-failing Core app tells you nothing unless ANCM diagnostics are capturing startup. Wire the path and know the toggle before the deploy that fails, but treat persistent stdout logging as temporary — it grows unbounded and is a diagnostic aid, not a steady-state log.
- **Verify cert private-key ACLs at import, not at cutover.** Bake "grant the pool identity read on the private key" into your rotation runbook so the zero-downtime rotation is actually zero-downtime.
- **Have Sysinternals on the box (or ready to drop).** ProcMon and Process Explorer are the tools you reach for exactly when you're already in trouble; a box without them means downloading tools during an incident.

For the debugging playbook that puts these instruments to work — the failure taxonomy, the triage order, and the classic nightmare bugs — see [./debug.md](./debug.md).
