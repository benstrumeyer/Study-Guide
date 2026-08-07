# Electron — Desktop Apps with Web Tech: Tools

> The staff engineer's instrument panel for a two-process desktop app — what each tool sees, what it is blind to, and what to wire in before the incident starts.

Electron is really two runtimes fused at the hip: a Chromium renderer (your UI) and a Node.js main process (your privileged controller), talking over IPC. That split is the single fact that shapes every tool choice here. A bug is never just "an Electron bug" — it lives on one side of the boundary or in the wire between them, and your first job with any tool is to know which side it can actually observe. A DevTools console that shows a clean renderer tells you nothing about a main-process crash; a main-process log that shows a handler returning cleanly tells you nothing about a renderer that never received the reply. Pick the tool that sees the failing side.

If you have not yet internalized the two-process model or the preload/IPC trust boundary, read [the concepts ladder](./concepts.md) first — the tools below assume that vocabulary.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Renderer DevTools** (Chromium DevTools on the window) | "What is the UI actually doing — DOM, network, renderer-side JS, layout, memory?" | Any bug that manifests in the window: blank screen, broken layout, a `window.api` call that throws, a CSP violation. |
| **Main-process debugger / inspector** | "What is my Node side doing — is the handler running, is it throwing, is it blocking?" | IPC that never returns, crashes with no window, lifecycle bugs (`ready`, `window-all-closed`), filesystem/OS calls. |
| **Main-process logging (structured, to a file)** | "What happened on the privileged side, in the field, when I wasn't attached?" | Production incidents, user-reported "it just froze," anything you cannot reproduce locally. |
| **IPC tracing / instrumentation** | "Which channel fired, with what payload, and did a reply come back?" | Round-trips that hang, wrong-data bugs, contract mismatches between preload and main. |
| **Process/task inspector** (OS-level + Electron's own process view) | "How many renderers/utility processes exist, and which one is eating CPU/RAM?" | Memory bloat, a runaway renderer, deciding whether heavy work needs to move off main. |
| **Renderer Performance & Memory profiler** | "Where is startup/interaction time going, and what is leaking?" | Slow launch, janky UI, growing footprint over a long session. |
| **CSP / security console warnings** | "Is the renderer loading or executing something it shouldn't?" | Hardening work, blank content after adding a policy, supply-chain review. |
| **Packaging & signing verification tools** | "Is the shipped artifact correctly built, signed, and launchable outside dev?" | Release gates, "works in dev, broken when installed," notarization/trust failures. |

## Core tools, deeply

### Renderer DevTools (Chromium DevTools)

**What it is.** The exact DevTools you know from Chrome, attached to a `BrowserWindow`'s web contents. Elements, Console, Network, Sources, Performance, Memory — all of it — pointed at your renderer.

**How a staff engineer actually uses it.** The tutorial reflex is to open the Console and read errors. The staff move is to treat DevTools as your window into *one side of the boundary only*, and to use its less-obvious panels deliberately. You live in the **Network** panel to catch remote content the renderer is quietly loading (every external request is a trust-boundary question, not just a perf one). You watch the **Console for CSP violation reports** because a too-strict policy fails silently as a blank page and the only breadcrumb is a violation line. You use **Sources** to set breakpoints inside the preload-exposed functions to confirm the renderer is calling the contract you think it is. And you keep in mind that you can open DevTools on *any* web contents — not just the main window, but secondary windows and webviews — which is how you debug the window you forgot you spawned.

**One power move.** When a renderer call into `window.api` "does nothing," breakpoint the preload function itself and step across the `contextBridge` seam. Because context isolation puts preload and page in separate JS worlds, a value that looks passed can arrive as `undefined` or a stripped clone. Watching the argument cross the bridge in the debugger collapses an hour of guessing into one observation.

**Its blind spot.** DevTools cannot see the main process. A hung `invoke`, a handler that threw on the Node side, a blocked main thread — none of it appears here. The renderer just waits. If DevTools shows a clean renderer sitting on a pending promise, you are looking at the wrong process; stop and attach to main.

### Main-process debugger / inspector

**What it is.** The Node inspector attached to Electron's main process, driving through the same Chromium DevTools protocol — breakpoints, stepping, and a console for your privileged code.

**How a staff engineer actually uses it.** Main is where the dangerous, un-sandboxed work happens, so this is where you go the instant a bug has no visible renderer symptom or the renderer is merely *waiting*. The staff habit is to break on the `ipcMain` handler entry, not on the renderer call, because the boundary is where contracts break: you confirm the handler was even reached (channel-name typos are silent — a `send` to a channel with no listener just vanishes), then confirm it returns rather than throws, then confirm the return value survives serialization. You also use it to inspect lifecycle timing — many "window never appears" bugs are ordering bugs around `app` `ready` and window creation that only a breakpoint on the lifecycle handlers makes obvious.

**One power move.** When the whole app freezes — UI frozen, nothing responds — attach to main and pause execution. If the pause lands inside a synchronous filesystem call, a sync `require` of something heavy, or a tight loop, you have found the classic mistake: blocking work on the main thread starves *every* renderer, because they all depend on main. The stack at the pause point names the culprit directly.

**Its blind spot.** It cannot see inside a sandboxed renderer's DOM or page state, and it cannot see native crashes below the JS layer — a crash in a native module or the Chromium core exits below where JS breakpoints live. For those you need crash reports and OS-level tools, not the Node inspector.

### Main-process logging (structured, written to a file)

**What it is.** Durable, structured logs from the main process, written to a file in a known per-user location so they survive a crash and can be pulled from a user's machine.

**How a staff engineer actually uses it.** DevTools is a *reproduction* tool; logging is a *field* tool. The staff engineer assumes the worst bugs will only ever happen on someone else's machine, on an OS they don't have open, so they log the main process as if they will never get to attach a debugger. That means logging on both sides of every IPC boundary crossing (channel + a request id), logging lifecycle transitions, logging the resolved paths of every file operation (path bugs are cross-platform and invisible until you see the actual string), and logging update-check outcomes. Logs go to a file under the app's per-user data directory so a user can zip and send them.

**One power move.** Thread a request id through each IPC round-trip and log it on entry in the renderer, on arrival in main, and on reply. When a "sometimes it hangs" report comes in, the log tells you instantly whether the request never left the renderer, arrived and never returned, or returned and was dropped — three completely different bugs that look identical from the outside.

**Its blind spot.** Logs only contain what you thought to record. They cannot answer a question you didn't instrument for, and by the time you realize you need a field that isn't there, the incident has already happened. This is exactly why the *Setup that pays rent* section exists.

### IPC tracing / instrumentation

**What it is.** A thin, deliberate layer of observability over your `invoke`/`handle`, `send`/`on`, and `webContents.send` traffic — not a separate product so much as a discipline you build into your own IPC wrappers.

**How a staff engineer actually uses it.** Because you should never expose `ipcRenderer` wholesale — every channel gets a named preload function — you already have a chokepoint. The staff move is to make that chokepoint observable: each wrapped channel records that it fired, with a redacted payload shape and a correlation id, on both ends. This turns the IPC layer from an opaque wire into something you can read like a request log. It also makes contract drift visible: when the renderer sends `{userId}` and main reads `{id}`, tracing shows the mismatch immediately instead of surfacing as a mysterious `undefined` three calls later.

**One power move.** Log the *shape* of payloads, not the values (redact freely). Most IPC bugs are contract bugs — a renamed field, a missing key, a value that arrived as a serialized clone that dropped its methods — and shape-level tracing catches all of them without dumping user data into logs you might ship.

**Its blind spot.** Tracing tells you a message was sent and (maybe) received; it does not tell you the message was *correct to send*. A perfectly delivered call driven by unvalidated renderer input is still a security bug. Tracing sees the wire, not the wisdom.

### Process / task inspector

**What it is.** The view of every OS process your app spawns — one main, N renderers, plus any utility or child processes — combined with the OS task manager. Electron also surfaces per-process metrics you can query from main.

**How a staff engineer actually uses it.** The multi-process model means "the app is slow" is never a complete sentence — *which process* is slow is the whole question. The staff habit is to look at process count and per-process CPU/RAM before touching code: an unexpected extra renderer means a window or webview you're leaking; one renderer pinned at 100% CPU is a runaway in that window's JS; steadily climbing main-process memory is a leak in your privileged code, not the UI. This view is also how you *decide architecture*: if main's CPU spikes during a heavy task and freezes the UI, that's the measured evidence that the task belongs in a utility or child process, not a hunch.

**One power move.** Before and after moving a heavy task off the main process, read the per-process metrics. The staff-level deliverable isn't "I moved it off main" — it's "main-thread stall dropped from X to ~0 and the work now lives in a utility process," a number you can only get by measuring both processes across the change.

**Its blind spot.** It tells you *which* process hurts and *how much*, never *why*. A renderer at 100% CPU could be a layout thrash, a runaway timer, or a tight loop — the process view can't distinguish them. You've localized the fault to a process; now you switch to that process's profiler.

### Renderer Performance & Memory profiler

**What it is.** Chromium's Performance and Memory panels aimed at a renderer: flame charts of where frame time goes, and heap snapshots of what's retained.

**How a staff engineer actually uses it.** For startup, you profile the *first* window's load, because Electron startup cost is Chromium boot + your renderer's initial work stacked together, and only the flame chart tells you which dominates. For leaks — the ones that matter in a desktop app people leave open for days — you take a heap snapshot, exercise the suspect flow, snapshot again, and compare retained sets. Detached DOM nodes and listeners that outlived their window are the usual catch. The staff framing is that a desktop app's memory budget is judged over *hours*, not a page load, so you profile long sessions, not cold clicks.

**One power move.** Snapshot the heap, open and close a secondary window several times, snapshot again. If retained memory climbs monotonically, you're leaking windows or the listeners/`webContents.send` subscriptions attached to them — the single most common Electron memory leak, and invisible to any single-snapshot glance.

**Its blind spot.** It profiles the renderer only. Main-process memory growth — leaked handles, accumulating cached buffers, retained large objects on the Node side — does not show up in a renderer heap snapshot at all. If the process inspector says main is the one growing, this tool is looking at the wrong process.

### CSP and security console

**What it is.** The Content Security Policy you set on renderer content, plus the console warnings Electron and Chromium emit about insecure configuration and blocked loads.

**How a staff engineer actually uses it.** They treat CSP as an *observability* tool as much as a control: a violation report is a precise statement of "the renderer tried to load/execute X," which is exactly what you want to know during hardening and supply-chain review. The staff move is to read Electron's own security warnings as a checklist made concrete — they name the insecure default you left on. And they remember that CSP failures are silent to the *user*: a policy that blocks your bundle produces a blank window, so a blank renderer after a security change sends you straight to the violation log, not to the layout code.

**One power move.** When content mysteriously fails to render after any hardening change, read the CSP violations first — before touching HTML, bundler config, or paths. Nine times in ten the policy blocked a script or style and the "layout bug" is a security-config bug wearing a costume.

**Its blind spot.** CSP constrains the renderer's content; it says nothing about the privileged side. A locked-down CSP does not protect you from an `ipcMain.handle` that trusts renderer input, or from `shell.openExternal` handed an unvalidated URL. The renderer being caged does not mean the main process is safe.

### Packaging & signing verification

**What it is.** The build (via `electron-builder`), plus the OS-level checks that verify the shipped artifact is correctly packaged, signed, and trusted — the asar archive, the installer, the signature/notarization.

**How a staff engineer actually uses it.** They verify on a *clean* machine, not the dev box, because the entire class of "works in dev, broken when installed" bugs lives in the gap between the two: an asset that was resolved from a dev path, a native module that wasn't rebuilt, a path that only exists in your checkout. The staff habit is to treat the installed-and-launched app as the real test target and to verify the signature/notarization explicitly, since a broken signature doesn't just look bad — it breaks auto-update integrity downstream.

**One power move.** Install and launch the *packaged* build on a machine that has never seen the source, and confirm every file operation still resolves. Path assumptions that hold in dev (relative to `__dirname`, unpacked from asar) fail exactly here and nowhere earlier.

**Its blind spot.** These tools verify the artifact is well-formed and trusted; they say nothing about runtime behavior, security posture, or performance. A perfectly signed installer can still ship a renderer with `nodeIntegration` left on. Signing proves *provenance*, not *quality*.

## Choosing under pressure

**"The window is blank / white."** Renderer DevTools first, Console tab — but look specifically for CSP violations before anything else, because a hardening change silently blocking your bundle is the most common cause and the least obvious. Only if the console is truly clean do you suspect a load-path or main-side window-creation bug.

**"A `window.api` call hangs forever."** This is a boundary bug, so instrument the boundary. Attach to *main* and breakpoint the `ipcMain.handle` for that channel. Either it never gets hit (channel-name/registration bug on the wire) or it's hit and throws/blocks (handler bug). The renderer DevTools will only ever show you a pending promise — it can't see the far side.

**"The whole app froze."** Attach to main and pause. A frozen UI in a multi-process app almost always means the main thread is blocked, because every renderer depends on it. The pause stack names the synchronous call doing the blocking. Do not start in the renderer — a starved renderer is a symptom, main is the disease.

**"It's using too much memory / getting slower over time."** Process inspector first to attribute the growth to a specific process — you cannot fix what you haven't localized. If it's a renderer, switch to heap snapshots and look for leaked windows/listeners. If it's main, the renderer profiler is useless; hunt retained handles and buffers on the Node side.

## Setup that pays rent

The incident is not the time to add logging. Everything here is cheap to wire in *before* you need it and impossible to conjure *during* the outage.

- **Structured main-process logging to a file, from day one.** To a known per-user path, rotating, capturing lifecycle transitions, every IPC boundary crossing (channel + request id), resolved file paths, and update outcomes. This is the single highest-leverage investment: field bugs you cannot reproduce are only debuggable through logs that already exist. Add the request-id correlation before you ship, because retrofitting it means shipping an update just to diagnose the last one.

- **IPC wrappers with built-in tracing and validation.** Since you're already funneling every channel through a named preload function (never raw `ipcRenderer`), make that wrapper the place where tracing and input validation live. Then every future channel is observable and least-privileged by construction, not by remembering. A compromised renderer meets validation at the door regardless of which handler it targets.

- **A crash-reporting path wired up before launch.** JS breakpoints can't see native crashes; only a crash-report pipeline captures the exit that happens below your code. Standing it up costs little and is the only way you'll ever learn about the crashes that kill the app before any log flushes.

- **A restrictive CSP and the security defaults locked at project start.** `contextIsolation` on, `nodeIntegration` off, `sandbox` on, plus navigation and new-window handlers (`will-navigate`, `setWindowOpenHandler`) constrained. Setting these on a greenfield app is trivial; retrofitting them onto an app that grew assuming full Node access in the renderer is a painful migration. Configure the cage before anything moves in. See [L05: security baseline](./lessons/L05-security-baseline-isolation-csp.md).

- **Per-process metrics you can read on demand.** Wire a way to sample main and per-renderer CPU/RAM into your logs or a debug view. When "it's slow in the field" arrives, you want attribution data already flowing, not a code change to start collecting it.

- **A packaged-build smoke test on a clean machine, as a release gate.** Automate install-and-launch verification off the dev box so the "works in dev" class of bug is caught before users, not after. This is the difference between a signing/path bug being a pre-release checklist item and a post-release incident.

## See also

- [Debugging at Staff Level](./debug.md) — the playbook that puts these instruments to work
- [Concepts ladder](./concepts.md) — the two-process model and IPC/preload vocabulary these tools assume
- [../debugging/_index.md](../debugging/_index.md) — general debugging discipline that generalizes beyond Electron
- [../incident-response/_index.md](../incident-response/_index.md) — mitigate-first judgment and evidence preservation under pressure
