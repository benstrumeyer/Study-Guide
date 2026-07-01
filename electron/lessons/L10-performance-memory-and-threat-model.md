# Architect Level: Performance, Memory, and the Security Threat Model
> **From feature-builder to architect**: reason about your whole Electron app as one system — profiling it, hardening it, and writing down the trade-offs that matter.

**Tier:** Master  ·  **Lesson handle:** Produce an architecture review of the app built across rungs 1–9: a written threat model identifying trust boundaries and the renderer-compromise blast radius, plus a measured performance pass (startup and memory before/after moving a heavy task off the main process) with the trade-offs documented.

---

## Intuition

Imagine a small government building. The public walks in through the front door, talks to a clerk at a window (that's your preload/contextBridge), and the clerk passes requests down a secure corridor to officials who do the actual work (the main process). The building functions fine until someone asks: *what happens if a member of the public gets behind the clerk's window?* That question — and what the architect did to constrain the blast radius — is the difference between a building that's merely open and one that's *designed*.

An Electron app is that building. Rungs 1–9 taught you how to wire the rooms. This rung teaches you to read the blueprint as a security and performance architect: Where are the doors? How much weight can each floor hold? What gets sealed off if the lobby is compromised? And — just as important — how do you keep the building from grinding to a halt every time someone walks in?

Architects don't just code. They profile, model threats, make deliberate trade-offs, and *write those decisions down* so the next person doesn't have to reverse-engineer them from git blame. That's the artifact this lesson produces.

---

## What's actually happening

### The multi-process model as a system, not a feature

Electron's process topology is not a quirk you work around — it is the primary security and performance instrument you have. Understanding it at the system level means knowing the cost and capability of each process:

**The main process** runs your application's Node.js runtime. It owns the event loop that drives every `BrowserWindow`, every IPC handler, every OS-level API call (dialogs, tray, menus, auto-update). There is exactly one main process per app. If it blocks — even for tens of milliseconds — every window stutters and every IPC call queues behind whatever is blocking it. This is the most load-bearing piece of your system, and it is single-threaded by default.

**Each renderer process** is a Chromium render process. It runs the JavaScript and CSS of one `BrowserWindow` (or `webview`). Renderers are sandboxed: they cannot call Node APIs, they cannot reach the filesystem, they cannot open network sockets outside what the browser already permits. They are, by design, untrusted. When `contextIsolation` is on and `nodeIntegration` is off (both required by the security baseline you set in rung 5), a compromised renderer is quarantined — it can only call whatever your preload script explicitly exposed.

**Utility processes** (added in a later Electron version as a formal API, but spawnable earlier as `child_process` workers) run in a separate Node.js context with no renderer or window. They are the right home for CPU-bound or long-running work: parsing a large file, running a compression task, talking to a local database, executing a heavy algorithm. Moving work here keeps the main process free to handle IPC and OS events with sub-millisecond latency.

**Worker threads** (available inside the main process via Node's `worker_threads` module) give you parallelism without a separate process boundary. They share memory via `SharedArrayBuffer` and `Atomics`, which is faster than IPC serialization but requires careful synchronization. Use them for CPU-bound tasks that would otherwise block the main thread but do not need the full isolation of a separate process.

### Trust boundaries and what crosses them

Every piece of data that crosses a process boundary is a potential attack vector. The trust model in a well-architected Electron app looks like this:

```
[Renderer / Web Content]  -- untrusted input --
        |
   [preload + contextBridge]  <-- trust boundary
        |
   [IPC channel]  <-- serialized, validated
        |
   [main process handlers]  <-- privileged, validates again
        |
   [OS / filesystem / network]  <-- system resources
```

The preload script is the only legitimate bridge. `contextBridge.exposeInMainWorld` is the only sanctioned way to put something callable into the renderer's JavaScript context. Anything you expose there is callable by any script running in that renderer — including injected scripts if you ever load remote content or if a dependency has a supply-chain issue. The surface area of what you expose is therefore a direct measure of your blast radius.

IPC handlers in main are the second line of defense. Even if the preload exposure is minimal, every `ipcMain.handle('do-something', ...)` must treat its arguments as hostile: validate types, sanitize paths, enforce allowlists. A handler that accepts `{ path: '../../.ssh/id_rsa' }` and reads it is a vulnerability whether or not contextBridge was designed carefully.

### Startup time: what actually takes so long

Electron startup has several identifiable phases:

1. **Process launch** — the OS forks the main process and Chromium's browser process. Fixed cost, not easily changed.
2. **App initialization** — your `app.whenReady()` code runs: loading config, setting up IPC handlers, registering protocols. Every synchronous `require()` here is charged against startup time.
3. **Window creation** — `new BrowserWindow(...)` starts a renderer process and begins loading your HTML. The larger your preload script, the longer this takes.
4. **First paint** — Chromium parses HTML, loads CSS and JS bundles, runs your framework's init, and renders the first frame.

The most common startup regression is doing expensive work — reading large files, querying a database, making network requests — in the `app.whenReady()` callback before the window is even shown. The fix is to show a window immediately (even a loading screen) and defer heavy initialization until after first paint.

### Memory: the per-renderer cost

Each renderer process is a Chromium process. It carries its own V8 heap, its own Blink rendering engine, its own JavaScript runtime. On a typical system, a fresh renderer process costs tens of megabytes of resident memory before your application code loads. The number of open windows is therefore directly proportional to your memory baseline.

Single-window apps have a natural floor. Multi-window apps — especially those with hidden background windows for preloading or notifications — pay the renderer tax for each one. This is a deliberate trade-off, not a bug, but it should be recorded as an architecture decision.

Renderer memory leaks follow the same patterns as web apps: event listeners not cleaned up, closures holding large objects, unbounded caches. Main process leaks are less common but more dangerous because the main process never restarts between sessions. A reference to a `BrowserWindow` object after the window has been closed is a classic one — Electron will not garbage-collect the renderer process if the main process holds a live reference to the window object.

---

## The workflow (copy this)

This is a two-track workflow: one track for the security architecture review, one for the performance pass. Run them in order — security first, because performance trade-offs sometimes have security implications.

### Track A: Write the threat model

**1. Enumerate your trust boundaries.**
List every place where data crosses from untrusted to trusted territory. In the app from rungs 1–9 this is:
- The `contextBridge` surface (what methods are exposed)
- Every `ipcMain.handle` and `ipcMain.on` handler (what it accepts, what it does)
- Any `webview` or `BrowserView` that loads remote content
- Any `loadURL` call pointing to a remote server

**2. For each boundary, write down: who controls the input, and what can the handler do with it?**
If the renderer sends a filename and the handler reads that file, ask: can a compromised renderer send `../../etc/passwd`? Can it send a 10 GB filename designed to exhaust memory? These are concrete threat questions with concrete answers.

**3. Identify the renderer-compromise blast radius.**
Assume an attacker controls the renderer JavaScript context — either through a supply-chain attack on a dependency or through remote content. Walk through every API you exposed via `contextBridge`. For each one: what is the worst thing an attacker can do with it? A `readFile(path)` with no validation is a full-disk read primitive. A `shell.openExternal(url)` with no allowlist is a remote code execution primitive (it opens executables if the OS associates a protocol handler with one).

**4. Check your defaults against the security baseline (rung 5).**
Verify in code:
- `contextIsolation: true` on every `webPreferences`
- `sandbox: true` on every `webPreferences`
- `nodeIntegration: false` on every `webPreferences`
- `webSecurity: true` (the default; do not override it)
- A Content Security Policy header or meta tag on every loaded HTML
- No `enableRemoteModule: true` (this API was removed in later Electron versions, but older code sometimes re-enables it)

**5. Assess supply-chain and remote-content risk.**
Count the number of direct and transitive `npm` dependencies. Every one is a potential supply-chain attack. Do you load any remote URLs in a renderer? If so, that content runs in your app's process with access to your preload bridge. This is one of the most underestimated risks in Electron apps that use web views for external content.

**6. Write the threat model document.**
Use the template in the "Produce the artifact" section below.

### Track B: The performance pass

**7. Measure startup time before any changes.**
Add a timestamp at the very first line of your `main.js` entry point and another after `app.whenReady()` resolves and after the window finishes loading (`did-finish-load`). Log these to the console. This is your baseline.

```js
// main.js — very first line
const T0 = Date.now();
```

```js
app.whenReady().then(() => {
  console.log(`[perf] app ready: ${Date.now() - T0}ms`);
  const win = new BrowserWindow({ ... });
  win.webContents.on('did-finish-load', () => {
    console.log(`[perf] first load: ${Date.now() - T0}ms`);
  });
});
```

**8. Profile the main process for blocking work.**
Open Chrome DevTools for the main process: in Electron, launch with `--inspect` or `--inspect-brk` and connect from `chrome://inspect`. Record a CPU profile during startup. Look for any synchronous calls (especially `fs.readFileSync`, `JSON.parse` on large files, `crypto` operations) that appear in the startup flame chart.

**9. Identify the most expensive synchronous operation.**
Pick the single heaviest task that runs on startup in the main process. In the rung 1–9 app, a likely candidate is any file-reading or parsing that happens before the window opens.

**10. Move it off the main process.**
Spawn a utility process or a worker thread and post the result back via a message channel. The pattern is:

```js
// main.js
const { utilityProcess } = require('electron');

app.whenReady().then(() => {
  const child = utilityProcess.fork(path.join(__dirname, 'workers/heavy-task.js'));
  child.on('message', (result) => {
    // result is ready — store it, send it to the renderer via IPC
  });
  child.postMessage({ start: true });

  // show the window immediately, don't wait
  createWindow();
});
```

```js
// workers/heavy-task.js
process.parentPort.on('message', ({ data }) => {
  if (data.start) {
    const result = doExpensiveWork();
    process.parentPort.postMessage(result);
  }
});
```

**11. Measure again.**
Re-run the startup timing from step 7. Record the before and after. The main-thread startup time should drop by at least the duration of the task you moved. The total wall-clock time to "result available" may be the same or slightly longer (due to process spawn overhead), but the main thread is now free to paint the window and handle IPC during that time.

**12. Measure memory.**
Use `process.memoryUsage()` in the main process and `performance.memory` in the renderer (if available). On macOS, `Instruments` gives you a full per-process breakdown. On Windows, Task Manager or `process.getProcessMemoryInfo()` via Electron's API gives resident set size per process. Record: main process RSS, renderer RSS per window.

**13. Document trade-offs.**
For every architectural decision — number of windows, utility processes used, what's exposed via contextBridge — write one sentence on why you chose it and what the alternative cost would have been.

---

## Produce the artifact

### Artifact 1: Threat Model Document

```markdown
# Threat Model: [App Name]
**Date:** [YYYY-MM-DD]  
**Revision:** 1.0  
**Author:** [Your name]

## 1. System Overview
[One paragraph. What does the app do? What processes does it run?]

## 2. Trust Boundaries

| Boundary | From (untrusted) | To (trusted) | Data crossing it |
|---|---|---|---|
| contextBridge | Renderer JS | Preload | [list of exposed APIs] |
| IPC: readFile | Renderer | Main | `{ path: string }` |
| IPC: openExternal | Renderer | Main | `{ url: string }` |
| [add more] | | | |

## 3. Threat Scenarios

### T1: Renderer Compromise via Dependency Injection
**Precondition:** An attacker controls JavaScript running in the renderer (e.g., via a malicious npm package with a browser-side bundle, or XSS in loaded remote content).  
**Blast radius without mitigations:** Full access to every API in contextBridge surface.  
**Mitigations in place:**  
- `contextIsolation: true` — attacker cannot access Node globals  
- `sandbox: true` — attacker cannot spawn child processes from renderer  
- contextBridge surface is [N] methods: [list them]  
- Each IPC handler validates: [describe validation]  
**Residual risk:** Attacker can call [list remaining exposed APIs]. Worst case: [describe].

### T2: Path Traversal via IPC
**Precondition:** Renderer sends a crafted path string to a file-reading IPC handler.  
**Blast radius:** Read (or write, if applicable) arbitrary files accessible to the app's user account.  
**Mitigations in place:**  
- Path is resolved against an allowed base directory using `path.resolve` + prefix check  
- Handler rejects paths containing `..` segments  
**Residual risk:** [describe any remaining surface]

### T3: `shell.openExternal` Abuse
**Precondition:** Renderer supplies a crafted URL to an `openExternal` IPC handler.  
**Blast radius:** On some OS/protocol combinations, opening a crafted URI can execute arbitrary code (e.g., a `file://` path to an executable, or a custom protocol handler registered by malware).  
**Mitigations in place:**  
- Handler enforces an allowlist of permitted protocols: `['https:', 'mailto:']`  
- Handler validates the URL parses correctly before passing to shell  
**Residual risk:** [describe]

### T4: Supply-Chain Attack via npm Dependency
**Precondition:** A direct or transitive dependency is compromised and runs malicious code at install or bundle time, or ships a malicious browser-side bundle.  
**Blast radius:** At bundle time: arbitrary code on developer machine. At runtime in renderer: same as T1.  
**Mitigations in place:**  
- `package-lock.json` / lockfile committed and enforced  
- [Any dependency audit tooling in CI]  
**Residual risk:** Transitive dependencies are [N] packages. No audit is complete.

## 4. Security Defaults Checklist

| Setting | Required value | Actual value | Compliant? |
|---|---|---|---|
| contextIsolation | true | [check your code] | [Y/N] |
| sandbox | true | [check your code] | [Y/N] |
| nodeIntegration | false | [check your code] | [Y/N] |
| webSecurity | true | [check your code] | [Y/N] |
| CSP header / meta | present | [check your code] | [Y/N] |
| allowRunningInsecureContent | false | [check your code] | [Y/N] |

## 5. Architecture Decisions

| Decision | Choice made | Alternative considered | Reason |
|---|---|---|---|
| Window count | 1 main window | Multiple background windows | Memory cost: each renderer costs ~[N]MB RSS |
| Heavy task location | Utility process | Main process thread | Keeps main event loop free; adds ~[N]ms spawn overhead |
| contextBridge surface | [N] methods | Full Node API | Minimize blast radius of T1 |
| Remote content | None loaded | webview for embed | Eliminates T1 attack surface from remote scripts |
```

### Artifact 2: Performance Measurement Log

```markdown
# Performance Pass: [App Name]
**Date:** [YYYY-MM-DD]

## Baseline (before changes)
- `app.whenReady()` time: [N]ms from process start
- `did-finish-load` time: [N]ms from process start
- Main process RSS at idle: [N]MB
- Renderer RSS per window at idle: [N]MB
- Identified bottleneck: [description, e.g., "synchronous JSON.parse of 2MB config file in app.whenReady()"]

## Changes Made
- Moved [task] to utility process at `workers/[name].js`
- Window now shown immediately; data delivered via IPC once worker finishes

## After Changes
- `app.whenReady()` time: [N]ms (delta: [+/-N]ms)
- `did-finish-load` time: [N]ms (delta: [+/-N]ms)
- Main thread blocked during startup: [N]ms (was: [N]ms)
- Main process RSS at idle: [N]MB (delta: [+/-N]MB — utility process adds separate RSS)
- Utility process RSS: [N]MB

## Trade-off Notes
- Worker process spawn adds ~[N]ms cold-start overhead on first launch
- Total wall-clock time to "data ready" is [same/longer/shorter] — but main thread is now free during that window
- On low-memory devices, the extra process may be undesirable — consider worker_threads as alternative
```

---

## Pitfalls

**Pitfall 1: Treating the preload as a security layer you can relax later.**
The preload is the only place you get to choose what the renderer can do. Every method you add to `contextBridge.exposeInMainWorld` is permanent for the life of that renderer session — you cannot retract it once the page has loaded. Design the surface once, conservatively. If you find yourself adding more and more methods to "make things easier," treat that as a signal that your IPC contract is poorly structured, not a reason to expose more.

*Fix:* Audit the contextBridge surface quarterly. For every method, write down who calls it and what the worst-case input looks like.

**Pitfall 2: Validating only in the renderer before sending IPC.**
It is tempting to validate user input in the renderer form and then trust that the IPC handler will receive clean data. A compromised renderer skips your renderer-side validation entirely. IPC handlers in main must be written as if the caller is adversarial — because under T1, they are.

*Fix:* Every `ipcMain.handle` and `ipcMain.on` handler validates its arguments first, before touching any OS resource. Treat it like an HTTP API endpoint exposed to the public internet.

**Pitfall 3: Loading remote content and forgetting it extends the attack surface.**
A `webview` or `BrowserView` loading an external URL runs that external page's JavaScript in your app's process. If `contextIsolation` is off, or if you have incorrectly set `nodeIntegration: true` on the webview, the external page gains access to Node. Even with isolation on, the external page gains access to any contextBridge APIs visible in that renderer.

*Fix:* Never expose privileged contextBridge methods to a renderer that loads remote URLs. If you must load remote content, do it in a `BrowserView` or `webview` with a completely separate, minimal (or empty) preload. Document this isolation decision explicitly.

**Pitfall 4: Blocking the main process with "just a small" synchronous call.**
`fs.readFileSync` on a 50KB file takes microseconds on a warm cache and tens of milliseconds on a cold SSD. During startup — when the OS is also loading Chromium, the V8 runtime, and your node_modules — "cold" is the norm. A chain of small synchronous reads adds up fast and freezes the app before the user sees a pixel.

*Fix:* Make startup initialization a two-phase operation: phase 1 is synchronous, minimal, and only does what is required to show a loading state; phase 2 is async and loads everything else.

**Pitfall 5: Holding a reference to a closed BrowserWindow.**
```js
let win = new BrowserWindow({ ... });
win.on('closed', () => {
  // missing: win = null;
});
```
If you store `win` in a module-level variable and forget to null it out on `closed`, the main process holds a live reference. Electron cannot garbage-collect the underlying renderer process. Multiply by the number of windows your app opens and closes over a session, and you have a memory leak that accumulates indefinitely.

*Fix:* Always null out window references in the `closed` event handler. If you need to track multiple windows, use a `Map` and `delete` from it on close.

**Pitfall 6: Spawning a utility process for every small task.**
Process creation has overhead — on Windows especially, process spawning is significantly slower than on macOS or Linux. Spawning a utility process for a task that takes 5ms is a net loss: you pay 20–100ms of spawn overhead to save 5ms of main-thread blocking.

*Fix:* Use the "move heavy work off main" optimization only for tasks that are (a) actually slow enough to cause perceptible jank and (b) long-running or recurring. For one-off small tasks, `setImmediate` or breaking work into microbatches is often sufficient.

**Pitfall 7: Writing no architecture decisions down.**
The architectural choices you made in rungs 1–9 — which IPC channels to use, what the contextBridge exposes, how many windows — are invisible to the next engineer. Six months from now, that engineer is you. Without recorded decisions, every trade-off gets revisited from scratch, and hard-won security posture silently erodes as features are added.

*Fix:* The threat model and performance log from this lesson are not busywork — they are the minimum viable decision record. Keep them in the repository, update them when the architecture changes, and reference them in code review.

**Pitfall 8: Thinking signing is optional until shipping.**
Rungs 8 and 9 covered packaging and auto-update, both of which depend on code signing. Auto-update integrity verification relies on the signed update package. macOS Gatekeeper will block an unsigned app. Windows SmartScreen will warn users. These are not configuration details to figure out at release time — they affect your distribution architecture from day one.

*Fix:* Stand up signing infrastructure — certificates, notarization, CI steps — before you need them. Verify current requirements against your OS vendor's developer documentation, as requirements change.

---

## Terms used

**Blast radius** — The maximum damage an attacker can cause if a given component (typically a renderer process) is fully compromised. Minimizing blast radius is the goal of contextBridge surface reduction and IPC input validation.

**contextBridge surface** — The set of methods and values you explicitly expose to the renderer via `contextBridge.exposeInMainWorld`. Everything not in this set is inaccessible to renderer JavaScript.

**CPU profile / flame chart** — A recording of which functions were on the call stack over a time interval, visualized as a chart of nested colored bars. The wider a bar, the more time that function (and its callees) consumed. Used to identify hot paths and blocking work.

**IPC handler validation** — The practice of treating all arguments arriving via `ipcMain.handle` or `ipcMain.on` as untrusted input and validating them before use, regardless of what the renderer-side caller was supposed to send.

**Least privilege** — The security principle of giving each component (renderer, main, utility process) only the permissions it needs to do its job and no more. A renderer that can only call `readFileInSandboxedDir` has less privilege than one that can call `readFile(arbitraryPath)`.

**Main process event loop** — The single-threaded Node.js event loop that drives the Electron main process. A blocked event loop means all IPC, all OS events, and all window management stall until the blocking call returns.

**Renderer compromise** — The threat scenario in which an attacker gains control of JavaScript execution inside a renderer process, typically via a supply-chain attack on a bundled dependency or via XSS in loaded remote content.

**Resident Set Size (RSS)** — The amount of physical RAM (not virtual memory) a process is currently occupying. The practical memory metric for Electron processes.

**Supply-chain attack** — A compromise that targets a dependency (direct or transitive) rather than your code directly. The malicious code runs when the dependency is installed, bundled, or executed.

**Threat model** — A structured document that names the components of a system, identifies trust boundaries, enumerates realistic attack scenarios, and records the mitigations in place and the residual risk after those mitigations.

**Trust boundary** — A line in the architecture across which data moves from a less-trusted context (the renderer) to a more-trusted context (the main process). Every trust boundary requires validation of crossing data.

**Utility process** — An Electron-managed child process (using the `utilityProcess` API, or `child_process.fork` in older versions) that runs Node.js code outside the main process, with no renderer or window. Used to offload CPU-bound or blocking work.

**Worker thread** — A thread spawned within the main process using Node's `worker_threads` module. Cheaper to create than a utility process; shares memory via `SharedArrayBuffer`. Appropriate for parallelism that doesn't need full process isolation.

---

## Going deeper

### On performance

- **Chrome DevTools Protocol (CDP)** — Electron exposes CDP for both main and renderer processes. Learning to drive it programmatically unlocks automated performance testing in CI: you can assert that startup takes under a target duration before merging a PR.
- **`v8.writeHeapSnapshot()`** — Available in the main process, this dumps the V8 heap to a `.heapsnapshot` file you can open in Chrome DevTools to find retained objects and diagnose leaks.
- **Lazy-loading windows and modules** — The single highest-leverage startup optimization is deferring window creation and `require()` calls until they are actually needed. Electron supports background pages, but the cheapest background page is one you never create until the user asks for it.
- **`process.getProcessMemoryInfo()`** — An Electron-specific async API that returns detailed memory metrics (private bytes, shared bytes) for the calling process. Use it to build an in-app memory dashboard during development.

### On security

- **The Electron Security Checklist** — Electron's official documentation maintains a living security checklist. Read it. Re-read it after major Electron version upgrades, because both the threat model and the available mitigations evolve.
- **`app.enableSandbox()`** — Calling this in main before `app.whenReady()` forces `sandbox: true` on all renderers, even if a `webPreferences` object forgets to set it. Use it as a defense-in-depth measure.
- **Subresource Integrity (SRI)** — If your app loads any scripts from a CDN or external URL (even your own), SRI hashes in the HTML ensure the browser refuses to execute a tampered script.
- **`protocol.handle`** — Registering a custom protocol lets you serve app assets without loading them from `file://` URIs, which can be trickier to secure against directory traversal. Combined with CSP, it narrows the origins your app trusts.
- **Dependency auditing** — `npm audit` is table stakes. For stricter supply-chain posture, explore lockfile-based integrity checks and tools that alert on new transitive dependencies added by a dependency update.

### What comes after this guide

This is the final rung. You have now built, shipped, and reasoned about a complete Electron application from its two-process foundations through native UI, packaging, auto-update, and full architectural review. The next frontier has three branches:

1. **Deeper native integration** — Electron's `nativeAddon` support lets you write C++ Node addons for the main process. This is where you go when you need performance or OS access that JavaScript cannot provide — hardware sensors, GPU compute, low-level networking.

2. **Alternative runtimes** — Tools like Tauri (Rust backend, system webview) and Neutraliino offer smaller binaries by trading Electron's bundled Chromium for the OS's native webview. Understanding Electron's architecture deeply makes evaluating these trade-offs rigorous rather than hype-driven.

3. **Production operations** — Crash reporting (Electron ships `crashReporter`), telemetry, A/B testing in a desktop context, and staged rollouts at scale are the operational concerns of a shipped app. Each one has Electron-specific considerations that build directly on the auto-update and packaging foundations from rungs 8 and 9.

The skill you've built across this guide is not Electron-specific. It's the ability to look at any multi-process, multi-trust-level system and ask: *who owns what, who trusts whom, what blocks whom, and what's the blast radius if this component fails?* That question is architecture.
