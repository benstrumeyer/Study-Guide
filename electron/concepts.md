# Electron — Desktop Apps with Web Tech: Concepts Ladder

Electron lets you ship a desktop application using HTML, CSS, and JavaScript — the same skills that power the web. The catch is that "desktop app" here means two distinct processes running in tight coordination, and understanding that split is the foundation everything else builds on. This ladder takes you from running your first window all the way to threat-modeling and profiling a production app.

---

## Rung 1 — [Beginner] What Electron Actually Is: Chromium + Node, and the Two-Process Mental Model

**Cluster:** Electron as Chromium (the renderer, your UI) bundled with a Node.js runtime (the main process, your backend); why a "desktop app" here is really a browser window plus a privileged controller; the app lifecycle (`app ready`, `window-all-closed`, `activate`) and platform quit conventions; running your first window with `BrowserWindow` and `loadURL`/`loadFile`; the dev vs packaged distinction.

**Handle:** Build and run a minimal Electron app from scratch — a `main.js` that creates a `BrowserWindow` loading an HTML file — and correctly handle quit-on-all-windows-closed on Windows/Linux while keeping the app alive on macOS.

---

## Rung 2 — [Beginner] Main vs Renderer: Who Owns What, and Why the Split Exists

**Cluster:** The division of labor: main process owns windows, menus, the filesystem, OS APIs, and app-wide state; renderer processes own the DOM and per-window UI; one main process, potentially many renderers; why renderers are sandboxed and untrusted by default; what code belongs where and the cost of putting heavy logic in the wrong process; main-process vs renderer-process modules in the Electron API surface.

**Handle:** Take a feature spec (e.g., "open a file and show its contents") and produce a written responsibility map assigning each step to main or renderer, justifying the boundary — then stub both sides without yet wiring them together.

---

## Rung 3 — [Novice] The Preload Script and contextBridge: The Only Safe Door

**Cluster:** What a preload script is and when it runs (after page load setup, with limited privileged access); `contextBridge.exposeInMainWorld` as the controlled API surface; why you expose narrow functions rather than raw Node or `ipcRenderer`; designing a small, intentional `window.api` shape; the contrast with the dangerous old pattern of full `nodeIntegration` in the renderer.

**Handle:** Write a preload script that exposes a deliberately minimal, typed `window.api` (e.g., a single `readConfig()` method) via `contextBridge` — and demonstrate that the renderer cannot reach `require`, `process`, or `ipcRenderer` directly.

---

## Rung 4 — [Novice] IPC in Practice: invoke/handle, send/on, and Push from Main

**Cluster:** The IPC channels: `ipcRenderer.invoke` ⇄ `ipcMain.handle` for request/response (promise-based), `ipcRenderer.send` ⇄ `ipcMain.on` for fire-and-forget, and `webContents.send` for main-to-renderer push; choosing the right pattern per interaction; designing channel names and payload contracts; error propagation across the boundary; why you never expose `ipcRenderer` wholesale and instead wrap each channel in a named preload function.

**Handle:** Implement a round-trip feature end to end: renderer calls `window.api.doThing(args)` → preload → `ipcRenderer.invoke` → `ipcMain.handle` returns a result; plus one main-initiated push event the renderer subscribes to — with errors surfaced cleanly on both paths.

---

## Rung 5 — [Intermediate] The Security Baseline: contextIsolation, Sandbox, nodeIntegration, and CSP

**Cluster:** The non-negotiable defaults — `contextIsolation` on, `nodeIntegration` off, `sandbox` on — and what each one actually prevents; how `contextIsolation` keeps preload and page in separate JS worlds; a Content Security Policy to constrain what the renderer can load and execute; restricting navigation and `window.open` (`will-navigate`, `setWindowOpenHandler`); validating and least-privileging every IPC handler so a compromised renderer can't escalate.

**Handle:** Audit and harden the app from rungs 1–4: enforce `contextIsolation`/`sandbox`/no-`nodeIntegration`, add a restrictive CSP, block unexpected navigation and new-window requests, and add input validation to every `ipcMain.handle` so untrusted renderer input can't drive privileged actions.

---

## Rung 6 — [Intermediate] Filesystem and OS Integration: Dialogs, Paths, Shell, and Protocols

**Cluster:** Doing real OS work from main: native open/save dialogs; `userData` and app-specific directories via `app.getPath`; reading/writing files safely off the UI thread; `shell.openExternal` and `shell.openPath` with validation; deep links and custom protocol handling, and single-instance locking; understanding cross-platform path and permission differences rather than assuming one OS.

**Handle:** Build a working open-edit-save flow: a native file-open dialog in main, file read/write against the proper `userData` location, an "open in browser" link routed safely through `shell.openExternal`, and registration of a custom protocol with single-instance handling.

---

## Rung 7 — [Advanced] Native UI Surfaces: Application Menus, Context Menus, Tray, and Notifications

**Cluster:** Building a proper `Menu` and application menu with platform-aware roles and accelerators; context (right-click) menus driven from the renderer but built in main; a Tray icon with its own menu and lifecycle; native Notifications and click handling; macOS Dock vs Windows taskbar conventions; wiring menu/tray actions back through IPC to drive app behavior.

**Handle:** Add a platform-correct application menu (with working accelerators and roles), a right-click context menu, a tray icon with show/quit actions, and a native notification whose click focuses the window — all wired to real app actions over IPC.

---

## Rung 8 — [Advanced] Packaging and Distribution: electron-builder, Installers, and Signing

**Cluster:** Turning source into distributable apps with `electron-builder`; per-platform targets and installer formats; the asar archive and what to include/exclude; native dependency rebuilds; code signing and notarization as the gate to a trustworthy, installable app on each OS; build configuration, app metadata, and reproducible builds. Treat exact tool versions, certificate requirements, and store rules as things to verify in current docs — they shift frequently.

**Handle:** Configure `electron-builder` to produce a signed installer for at least one platform from a clean checkout — correct app id and metadata, asar packaging, and a documented signing step — and verify the installed app launches outside the dev environment.

---

## Rung 9 — [Expert] Auto-Update: Channels, Staged Rollouts, and Safe Upgrade UX

**Cluster:** How auto-update works (check a release feed, download in the background, apply on quit/relaunch) with `autoUpdater` / `electron-updater`; hosting update artifacts and update metadata; the relationship between code signing and update integrity; release channels and staged/percentage rollouts; designing the user-facing update flow (notify, restart-to-update) and a rollback story; differences and caveats across platforms.

**Handle:** Wire end-to-end auto-update into the signed app from rung 8: publish an update artifact and metadata to a feed, have the app detect and download it, surface a "restart to update" prompt, and verify a real version upgrade — with signature verification intact.

---

## Rung 10 — [Master] Architect Level: Performance, Memory, and the Security Threat Model

**Cluster:** Treating the multi-process app as a system: startup time and lazy-loading, memory footprint and per-renderer cost, keeping the main process responsive by moving heavy work off it (utility/child processes or worker threads), profiling renderer and main; the full threat model — renderer compromise as the primary adversary, the trust boundary at preload/IPC, supply-chain and dependency risk, remote-content dangers, and least privilege end to end; making deliberate trade-offs (window strategy, process count, what to expose) and writing them down as architecture decisions.

**Handle:** Produce an architecture review of the app built across rungs 1–9: a written threat model identifying trust boundaries and the renderer-compromise blast radius, plus a measured performance pass (startup and memory before/after moving a heavy task off the main process) with the trade-offs documented.
