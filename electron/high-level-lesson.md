# Electron — Desktop Apps with Web Tech: The Complete Mini-Course

Electron lets you ship a desktop application using HTML, CSS, and JavaScript — the same skills that power the web. But "desktop app" here means two distinct OS processes running in tight, deliberately-constrained coordination: a Chromium **renderer** (your UI, treated as untrusted) and a Node.js **main process** (your privileged backend). Almost everything interesting in Electron — every security rule, every API split, every packaging decision — traces back to that one architectural fact.

By the end of level 10 you will be able to: reason instinctively about which process owns a piece of work; build a hardened preload/IPC bridge; do real OS work (dialogs, files, shell, deep links); build native menus/tray/notifications; package and sign an installer; wire up auto-update with staged rollouts; and produce a threat model + performance review of the whole system as an architect would.

## How to use this lesson

Read top to bottom — each level builds directly on the concepts before it (level 4's IPC depends on level 3's preload; level 9's auto-update depends on level 8's signing). Use it as a spoken-dialogue script: ask "why" at any pitfall, or "show me the code" for any mechanism — the source depth is baked into the prose, not just cross-referenced.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain the Chromium+Node two-process model; launch a first window with correct lifecycle/quit handling |
| 2 | Beginner | Assign every feature step to main or renderer; know why the split is enforced |
| 3 | Novice | Write a preload script exposing a minimal `window.api` via `contextBridge` |
| 4 | Novice | Implement all three IPC patterns (invoke/handle, send/on, push) end to end |
| 5 | Intermediate | Enforce contextIsolation/sandbox/no-nodeIntegration, CSP, navigation locks, IPC validation |
| 6 | Intermediate | Do real OS work: dialogs, `userData` paths, shell, custom protocols, single-instance |
| 7 | Advanced | Build native menus, context menus, tray, and notifications wired through IPC |
| 8 | Advanced | Package and sign an installer with electron-builder |
| 9 | Expert | Wire auto-update: feeds, channels, staged rollouts, safe upgrade UX |
| 10 | Master | Architect the whole app: performance profiling + full security threat model |

---

## Level 1 — What Electron Actually Is: Chromium + Node, and the Two-Process Mental Model

**Capability:** Explain that an Electron app is a Chromium renderer (UI) bundled with a Node.js main process (privileged backend); launch a first window correctly; handle platform quit conventions.

**Cluster:** Electron as Chromium+Node fusion; the two-process mental model; app lifecycle (`ready`/`whenReady`, `window-all-closed`, `activate`); platform quit conventions; `BrowserWindow` + `loadURL`/`loadFile`; dev vs packaged.

### Teaching

Think of a restaurant: the **dining room** (Chromium/renderer) is what the customer sees — it renders HTML/CSS/JS, runs your UI framework, handles clicks. It has no key to the walk-in freezer. The **kitchen** (Node.js/main) has the real machinery — filesystem, child processes, OS APIs. The two run in **separate OS processes that do not share memory**. A variable in one is invisible to the other; the only bridge is a deliberately narrow message-passing channel (IPC, level 4). This split is not incidental — it is the foundation everything else is built on.

There is exactly **one main process** per running app — the Node.js entry point named by `package.json`'s `"main"` field. It has full access to `fs`, `path`, `child_process`, plus Electron's main-only APIs (`app`, `BrowserWindow`, `ipcMain`, `Menu`, `Tray`, `dialog`, `shell`). There can be **many renderer processes**, one per `BrowserWindow`. Each renderer is a full Chromium browser context with DOM, Fetch, Web Workers — but by default and by strong convention, **no direct Node.js access**.

The `app` object is main's lifecycle event emitter. Three events matter immediately:
- **`app.whenReady()`** — resolves once Chromium finishes initializing. You must never call `new BrowserWindow()` before this resolves; doing so throws or crashes.
- **`window-all-closed`** — fires when every window closes. Windows/Linux convention: quit here. macOS convention: stay alive (menu bar/dock persist) until the user explicitly quits (Cmd+Q). The idiomatic guard: `if (process.platform !== 'darwin') app.quit()`.
- **`activate`** (macOS only) — fires when the user clicks the dock icon with no windows open. You are responsible for re-creating the window; Electron does not do this automatically.

`BrowserWindow` is the class you instantiate to create a native window; each instance spawns a renderer process. Load content with `win.loadFile('index.html')` (local files — the normal production path) or `win.loadURL('http://localhost:3000')` (dev-server convenience only). Prefer `loadFile` over manually building `file://` URLs — path separators differ across OSes and manual construction breaks silently on Windows.

**Dev vs packaged**: in dev your files sit on disk; in a packaged app (level 8) they're bundled into a read-only `.asar` archive that Electron reads transparently but cannot write into. This is why user data must always go through `app.getPath('userData')`, never adjacent to the app bundle.

The mental shift to internalize now: **the renderer is an untrusted UI layer, not your app's brain.** It cannot touch the filesystem or open a dialog. Every confusing Electron bug traces back to either doing privileged work in the renderer, or trying to render UI from main.

**Prove it:** Build and run a minimal Electron app from scratch — a `main.js` creating a `BrowserWindow` that loads an HTML file — correctly handling quit-on-all-windows-closed on Windows/Linux while staying alive on macOS.

---

## Level 2 — Main vs Renderer: Who Owns What, and Why the Split Exists

**Capability:** Articulate the division of labor without looking it up; identify which Electron API modules belong to which process; explain the cost of putting heavy work in the wrong process.

**Cluster:** Division of labor (main: windows, menus, filesystem, OS, app-wide state; renderer: DOM, per-window UI); one main, many renderers; why renderers are sandboxed/untrusted by default; the Electron API surface split; cost of blocking the wrong event loop.

### Teaching

The question to tattoo on your wrist for the rest of this course: **"Which process owns this?"** Ask it for every function, every npm module, every API call — it becomes instinctive fast.

**Main owns**: windows (`BrowserWindow`), native menus (`Menu`, `MenuItem`), the system tray (`Tray`), dialogs (`dialog`), the filesystem, OS APIs, app-wide state, and the application lifecycle (`app`). **Renderer owns**: the DOM, per-window UI state, user interaction. A partial API map: `app`, `BrowserWindow`, `Menu`, `Tray`, `dialog`, `globalShortcut`, `ipcMain`, `protocol`, `session`, `powerMonitor`, `autoUpdater` are **main-only**; `ipcRenderer`, `desktopCapturer` are **renderer-only**; `clipboard`, `nativeImage`, and a limited `shell` are available in both. Call a main-only API from the renderer and you get a throw, silent no-op, or an empty object depending on version and sandbox state.

**Why untrusted-by-default**: a renderer runs web content — the most hostile code-execution surface on a modern computer. It may run third-party scripts, fetch remote data, or display user-supplied HTML. If it had direct Node access, one XSS flaw or one compromised npm dependency could `require('child_process')` and run arbitrary commands with the user's OS permissions — a browser tab with root. Electron's answer: **the renderer asks, main decides.** Privileged operations are explicitly delegated from main over a narrow IPC channel, validated on the main side.

**State ownership**: app-wide state (a settings object, the current open file) belongs in main, dispatched to renderers via IPC. Per-window UI state (which accordion is open, what's typed in a box) belongs in the renderer. Mixing these up is the source of bugs where two windows drift out of sync.

**The cost of the wrong process**: main runs a single-threaded event loop that also processes IPC, OS signals, and lifecycle events. Heavy synchronous work there (`fs.readFileSync` on a big file, a CPU-bound loop) freezes the *entire app* — every window. A renderer doing the same freezes only its own window. But push too much logic into the renderer instead, and you've grown the attack surface: a renderer doing filesystem work or spawning processes is a renderer worth attacking.

**The disciplined workflow this level teaches** (repeat for every feature): (1) write the feature as a one-sentence user story; (2) break it into atomic steps; (3) assign each step to main or renderer using the ownership table above; (4) name the IPC crossing explicitly (channel name, request shape, response shape) before writing any wiring code; (5) stub both sides with `TODO`s, no real IPC yet; (6) review the stubs — flag any renderer file that imports `dialog`, `app`, `fs`, or similar.

**Prove it:** Take a feature spec ("open a file and show its contents") and produce a written responsibility map assigning each step to main or renderer, justifying the boundary — then stub both sides without wiring them together.

---

## Level 3 — The Preload Script and contextBridge: The Only Safe Door

**Capability:** Write a preload script using `contextBridge.exposeInMainWorld` to publish a small, intentional `window.api`; explain why this replaced `nodeIntegration: true`.

**Cluster:** Preload script (when it runs, what it can access); `contextBridge.exposeInMainWorld` as the controlled surface; designing a narrow `window.api`; the dangerous old `nodeIntegration: true` pattern.

### Teaching

Picture a government building: a public lobby and a classified back office, physically separated. A clerk works a small teller window between them — you hand over a request, the clerk does privileged work out of sight, and returns only what you asked for. You never get a master key. **The preload script is the clerk; `contextBridge` is the teller window's slot.**

Three JS contexts exist simultaneously in a loaded page: **main-process context** (full Node — never touches DOM), **preload context** (hybrid: runs before the page's own JS, has curated Node/Electron access plus `contextBridge` and `ipcRenderer`, and crucially runs *before* `contextIsolation` seals the world off), and **renderer context** (plain browser JS — no Node globals when `nodeIntegration: false` / `contextIsolation: true`, today's defaults).

**What `contextIsolation` does mechanically**: the preload and the page share the same DOM but run in separate JS heaps/worlds (Chromium's "isolated world" mechanism — the same one Chrome extensions use), each with its own copy of built-ins like `Object` and `Array`. The page cannot reach into preload's scope or corrupt shared prototypes to escalate privileges.

**What `exposeInMainWorld(apiKey, apiObject)` does**: it clones the object's shape across the isolation boundary and installs it as `window[apiKey]`. Crucially it clones **functions as safe call-membrane wrappers, not references** — the renderer gets a callable proxy that triggers preload-side code, never the real closure. Non-cloneable or privileged objects (like `ipcRenderer` itself) are rejected. Arguments/return values are structured-cloned — only plain data crosses, no live Node objects, no prototype-chain walking to escape.

**Timing**: preload runs after the renderer process spawns but before the page's HTML/JS loads — so by `DOMContentLoaded`, `window.api` already exists. The preload is the *constructor* of the API surface, not an ongoing participant.

**The dangerous old pattern**: before `contextBridge`, apps used `nodeIntegration: true`, giving `require`/`process`/`__dirname` directly to renderer JS. Convenient, and catastrophic — any XSS or malicious third-party script in that renderer instantly had full Node access to the OS. The preload+contextBridge pattern closes this entirely: the renderer has zero Node access, and the preload exposes only what you explicitly named.

**Design discipline**: write down the API shape *before* coding it — a flat list of named async functions (`readConfig() → Promise<{theme, language}>`), never a raw exposed `ipcRenderer` object (that hands out a master key to every channel) and never deep nesting (`api.fs.read` style — harder to audit). Keep the preload thin: it dispatches to `ipcRenderer.invoke`, it does not itself read files or do computation — that belongs in main. Validate every input in main handlers regardless, since a compromised renderer can call `ipcRenderer.invoke` with anything.

**Prove it:** Write a preload script exposing a deliberately minimal, typed `window.api` (e.g. a single `readConfig()`) via `contextBridge` — and demonstrate the renderer cannot reach `require`, `process`, or `ipcRenderer` directly (check `typeof` of each in renderer DevTools — all should be `undefined` except `window.api`).

---

## Level 4 — IPC in Practice: invoke/handle, send/on, and Push from Main

**Capability:** Implement all three IPC patterns; choose the right one per interaction; propagate errors cleanly; never expose `ipcRenderer` wholesale.

**Cluster:** `ipcRenderer.invoke` ⇄ `ipcMain.handle` (request/response); `ipcRenderer.send` ⇄ `ipcMain.on` (fire-and-forget); `webContents.send` (main→renderer push); channel naming/payload contracts; error propagation; wrapping every channel in a named preload function.

### Teaching

Picture a drive-through: you speak an order and wait for food back — that's **invoke/handle**, request/response. A loudspeaker blasting "order 42 ready" to the whole lot, unrequested — that's **`webContents.send`**, main pushing to renderer. Shouting your order and driving off without waiting — that's **send/on**, fire-and-forget. The core skill: recognize which shape of conversation you're building and use *only* that shape.

**Pattern 1 — `ipcRenderer.invoke(channel, ...args)` / `ipcMain.handle(channel, handler)`**: renderer gets back a Promise; main's handler return value (or resolved Promise) becomes that Promise's resolution. If the handler throws, the rejection propagates to the renderer — this is the single biggest reason to prefer invoke/handle for anything that can fail. Electron auto-manages a unique reply channel per call, so concurrent invokes never cross wires. Only one handler per channel is allowed (`ipcMain.handle` twice on the same name throws — call `removeHandler` first to replace).

**Pattern 2 — `ipcRenderer.send(channel, ...args)` / `ipcMain.on(channel, listener)`**: no reply mechanism at all. Right for "log this," "preference changed," anything where the sender genuinely doesn't need to know the outcome. `ipcMain.on` is a *persistent* listener — call it twice and you get two listeners (a common duplicate-handler bug); use `ipcMain.once` for one-shot needs.

**Pattern 3 — `webContents.send(channel, ...payload)` / `ipcRenderer.on(channel, listener)`**: the only direction that originates in main — push for progress updates, background sync, OS events. The renderer cannot initiate a push, only ask or listen. Cleanup matters here: an unremoved `ipcRenderer.on` listener across component remounts multiplies silently (memory leaks, duplicate handler firing) — always return and call a cleanup function (`ipcRenderer.removeListener`).

**The preload contract, reinforced**: never expose raw `ipcRenderer`. Wrap each channel in a named function inside `contextBridge.exposeInMainWorld`. This means the renderer can't invent channel names, every IPC surface is documented in one file, and you can validate/sanitize in the preload before anything leaves the renderer world.

**Serialization**: IPC payloads use the structured clone algorithm (same one `postMessage`/IndexedDB use) — primitives, plain objects, arrays, `Date`, `Map`, `Set`, `ArrayBuffer` survive; functions, DOM nodes, and class-instance methods do not (they arrive stripped to plain objects). `Error` objects partially survive — `message` comes through but custom properties (like a `code` field) typically do not, so normalize errors explicitly: `throw Object.assign(new Error(err.message), { code: err.code })`, or return an explicit `{ ok, error }` shape and pick one convention app-wide.

**Naming discipline**: adopt `domain:action` channel names (`file:read`, `sync:status-update`) from day one, and share them as constants imported by both main and preload — a typo becomes a module error instead of a silent no-op miss.

**Prove it:** Implement a round-trip: renderer calls `window.api.doThing(args)` → preload → `ipcRenderer.invoke` → `ipcMain.handle` returns a result; plus one main-initiated push event the renderer subscribes to — with errors surfaced cleanly on both paths.

---

## Level 5 — The Security Baseline: contextIsolation, Sandbox, nodeIntegration, and CSP

**Capability:** Treat `contextIsolation`/`nodeIntegration`/`sandbox` as load-bearing, not cosmetic; write a restrictive CSP; lock down navigation and new-window creation; validate every IPC handler.

**Cluster:** The non-negotiable defaults and what each prevents; CSP; `will-navigate` / `setWindowOpenHandler`; IPC input validation and least privilege.

### Teaching

Picture a bank branch: bulletproof teller glass (preload/contextBridge), a locked building admitting visitors only through the front door (contextIsolation/sandbox), a fire exit that must stay bolted (`nodeIntegration`), and a broken window an attacker could climb through (a weak CSP). This level makes every one of those properties an explicit, reviewable decision rather than an assumed default.

**`contextIsolation: true`**: preload and page run in separate JS worlds sharing one DOM but with entirely separate heaps and built-in prototypes (`Object`, `Array`, etc.). Without it, an XSS payload could do something like overwrite `Object.prototype.toString` to reach into preload's Node-capable scope — with it, that's structurally impossible because the worlds don't share built-ins.

**`nodeIntegration: false`**: the renderer's main world has no `require`/`process`/`__dirname` at all — it is just a browser. Setting it `true` makes any script running there (including third-party libraries and any XSS) a full Node environment: the single most dangerous flag in Electron.

**`sandbox: true`**: an OS-level constraint (seccomp-BPF on Linux, a Job Object on Windows, the macOS sandbox) that blocks the renderer process from making most syscalls directly, even if the JS inside asks — no direct file I/O, no raw sockets. With sandbox on, even the *preload* runs sandboxed and cannot `require('fs')` directly; it's limited to `ipcRenderer`/`contextBridge`. If you're tempted to set `sandbox: false` just to get `require` working in preload, that's the wrong fix — move the Node work into a main-process `ipcMain.handle`.

**Content Security Policy (CSP)**: an HTTP header (or meta tag) constraining what sources the renderer's Chromium engine may load/execute. A strict local-app baseline: `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'`. Because you control both "server" and page in an Electron app, you can afford a policy far tighter than a public website could. Set it via `session.defaultSession.webRequest.onHeadersReceived` rather than only a `<meta>` tag — the meta-tag approach misses worker scripts and some resource types in older Chromium.

**Navigation and new-window locks**: `webContents.on('will-navigate', ...)` fires before a renderer-initiated navigation and lets you `event.preventDefault()` anything off your allowlist — note it does **not** fire for main-initiated `loadURL` calls (those are trusted, since you made them). `webContents.setWindowOpenHandler(({url}) => ...)` intercepts `window.open()`/`target="_blank"` and lets you deny by default, optionally routing legitimate external links through `shell.openExternal` instead of ever opening a new Electron window. Without these guards, a compromised renderer could navigate to or open a `file://` URL and read the filesystem — even with `nodeIntegration` off — because `file://` pages skip the same-origin restrictions `https://` pages get.

**IPC input validation / zero-trust renderer**: every `ipcMain.handle` argument must be treated as hostile — a renderer (compromised or not) can send `../../etc/passwd` as a "filename," `{__proto__: {isAdmin: true}}` for prototype pollution, or a raw shell-command string. The fix pattern: type-check, then resolve the full path with `path.resolve` and assert it `startsWith(baseDir + path.sep)` (the trailing separator matters — without it `/safe/dir-evil` would false-pass a `startsWith('/safe/dir')` check).

**Prove it:** Audit and harden the app from levels 1–4: enforce `contextIsolation`/`sandbox`/no-`nodeIntegration`, add a restrictive CSP, block unexpected navigation and new-window requests, and add input validation to every `ipcMain.handle` so untrusted renderer input can't drive privileged actions.

---

## Level 6 — Filesystem and OS Integration: Dialogs, Paths, Shell, and Protocols

**Capability:** Do real OS work from main — dialogs, `userData` paths, non-blocking file I/O, validated shell calls, custom protocols, single-instance locking.

**Cluster:** Native open/save dialogs; `app.getPath` and per-app data directories; file I/O off the UI thread; `shell.openExternal`/`shell.openPath` with validation; deep links/custom protocols; single-instance locking; cross-platform path differences.

### Teaching

What separates a native desktop app from a browser tab pinned to the taskbar: it can pop a real Save dialog, write to `~/Documents`, intercept a `myapp://` deep link, and prevent two copies of itself from fighting over the same file. All of this lives in **main** — the renderer asks (via IPC, as established), main (the "concierge" with the keys) does the OS work and reports back.

**`dialog.showOpenDialog(win, options)`** and **`showSaveDialog`** are async calls into the OS's native picker (NSOpenPanel on macOS, IFileOpenDialog on Windows, GTK/Qt on Linux). Open resolves to `{canceled, filePaths}` (plural — could be multi-select); save resolves to `{canceled, filePath}` (singular). Pass a `BrowserWindow` to make it modal — omitting it gives a floating dialog that lets the user interact with the window behind it, usually wrong. The `filters` option (`{name, extensions}`, extensions without the dot) pre-filters the picker.

**`app.getPath(name)`** is the *only* correct way to locate OS directories — never hardcode `C:\Users\...` or `~/Library/...`. Key names: `userData` (per-user, per-app data — write config/DBs/cache here), `documents`, `downloads`, `desktop`, `temp`, `exe`, `logs`. `userData`'s path derives from `app.getName()` (read from `package.json`) — if you rename the app after shipping, existing users' data lands in the *old* location, so pick the name you intend to keep.

**File I/O**: use `fs/promises` in main inside async `ipcMain.handle` callbacks — errors bubble to the renderer as rejected promises automatically. Distinguish error codes: `ENOENT` (no such file) is often fine to swallow into `null`; `EACCES`/`ENOSPC` should surface to the user; everything else should be logged and re-thrown. Remember to `fs.mkdir(dir, {recursive: true})` before writing into a subdirectory that might not exist yet.

**`shell.openExternal(url)`** hands a URL to the OS default handler (browser for `https:`, mail client for `mailto:`); **`shell.openPath(path)`** opens a file/folder in Finder/Explorer/Nautilus. Both are dangerous with unvalidated renderer-controlled input — a renderer-supplied string flowing unchecked into `openExternal` is effectively a one-line exploit (arbitrary protocol/executable launch). Mandatory pattern: parse the URL, check its protocol against an allowlist (typically just `https:`, maybe `mailto:`) in main, and only then call `shell.openExternal`. Never call `shell` APIs from the preload directly — route through IPC so validation happens in main.

**Custom protocols / deep links**: register a scheme like `myapp://` in two phases — `protocol.registerSchemesAsPrivileged([...])` must run *before* `app.whenReady()` (registers with Chromium at startup); `protocol.handle(scheme, handler)` must run *after* `whenReady()` (registers the Node-side responder, receiving a `Request` and returning a `Response`). Deep links arrive differently per OS: macOS fires `app.on('open-url', ...)` on the existing instance; Windows/Linux relaunch the app with the URL as a command-line argument, requiring `second-instance` handling.

**Single-instance locking**: `app.requestSingleInstanceLock()` returns `true` if this is the primary instance; if `false`, immediately `app.quit()`. The primary instance receives `second-instance` with the second launch's command-line args — use this to focus the existing window and extract any deep-link URL from `commandLine`. Custom protocols and single-instance locking are a **mandatory pair** on Windows/Linux — without the lock, a deep-link click can spawn a second window that both mishandle the link.

**Cross-platform discipline**: always use `path.join`/`path.dirname`/`path.resolve` rather than string-splitting on `/` — Windows uses `\`. Never assume macOS conventions apply everywhere.

**Prove it:** Build a working open-edit-save flow: a native file-open dialog in main, file read/write against the proper `userData` location, an "open in browser" link routed safely through `shell.openExternal`, and registration of a custom protocol with single-instance handling.

---

## Level 7 — Native UI Surfaces: Application Menus, Context Menus, Tray, and Notifications

**Capability:** Build a platform-aware application menu, right-click context menus, a persistent tray icon, and click-to-focus notifications, all wired to real app behavior over IPC.

**Cluster:** `Menu`/application menu with roles and accelerators; context menus (renderer-triggered, main-built); Tray lifecycle; native `Notification`; macOS Dock vs Windows taskbar conventions.

### Teaching

The gap between "a website pinned to the taskbar" and "an app built for the desktop" is exactly this level's content: a menu bar that belongs to the OS, a right-click menu that knows what you clicked, a tray icon that survives window close, notifications that feel native. The governing rule, extending the process split you already know: **menus and tray live in main; the renderer only triggers them via IPC.** Main builds the `Menu`, calls `.popup()`, and handles the result — the renderer is a waiter, never touching the stove.

**`Menu` and templates**: build via `Menu.buildFromTemplate(templateArray)`, where each item is a `MenuItemConstructorOptions` (`label`, `role`, `accelerator`, `click`, `type: 'normal'|'separator'|'submenu'|'checkbox'|'radio'`, `submenu`). Two distinct uses: **application menu** via `Menu.setApplicationMenu(menu)` (the persistent bar — system menu bar on macOS, in-window on Windows/Linux), and **context menu** via `menu.popup({window, x, y})` (a floating popup, usually cursor-positioned automatically).

**Roles**: assigning `role: 'quit'`/`'copy'`/`'undo'`/`'toggleDevTools'` etc. delegates to Electron's *native, platform-correct* implementation — correct localized label, correct accelerator per OS, correct behavior — with zero click-handler code from you. This is the idiomatic default; write custom `click` handlers only for app-specific actions.

**Accelerators**: custom items use strings like `'CmdOrCtrl+N'` — Electron maps `CmdOrCtrl` to `Cmd` on macOS and `Ctrl` on Windows/Linux. These fire globally within the focused app (even without a specific window focused), which is why they're handled in main rather than a renderer `addEventListener`.

**The macOS app-menu convention**: on macOS, the *first* template entry must be the app-name menu (label: `app.name`) containing at minimum `about`/`services`/`hide`/`hideOthers`/`unhide`/`quit` roles — skip this and macOS silently swallows your first menu's label into the app name anyway, and users lose the standard quit/hide/services items. The canonical pattern conditionally spreads this in: `...(isMac ? [{label: app.name, submenu: [...]}] : [])`. Windows/Linux have no such structural requirement.

**Context menus — the IPC handshake**: the renderer cannot call `Menu.popup()` directly (no access to main's `Menu` class). Flow: renderer listens for `contextmenu` DOM events, calls `e.preventDefault()` (or the browser's own menu appears on top), sends IPC with identifying context (row id, file path); main builds a template with real `click` handlers and calls `menu.popup({window: BrowserWindow.fromWebContents(event.sender)})`.

**Tray**: `new Tray(iconPath)` creates a system tray icon (Windows/Linux) or menu-bar icon (macOS calls this "menu extras," not "tray"). On macOS use a monochrome, transparent-background "template" image (filename containing `Template`) so it auto-adapts to light/dark mode; on Windows use `.ico`. **Critical bug class**: the `Tray` instance must be held in a **module-level variable**, never a local one inside a function — a local reference gets garbage-collected and the icon vanishes seconds after appearing (the "ghost tray" bug). Windows convention: single click shows/hides the window. macOS convention: click opens the context menu.

**Notifications**: `new Notification({title, body, icon})` then `.show()`; attach `.on('click', () => { win.show(); win.focus(); })` to bring the app forward on click. Platform caveats to verify against current docs: macOS requires signing (or dev mode) and respects Do Not Disturb; Windows requires an `AppUserModelId` registered correctly by your installer (handled by `electron-builder` in practice — dev-mode notifications work but can silently fail after packaging if this isn't wired); Linux depends on a running notification daemon (libnotify).

**Tray-app lifecycle pattern**: override `window-all-closed` to *not* quit on Windows/Linux (stay in tray); override the window's `close` event to `event.preventDefault()` + `.hide()` instead of destroying it, gated by a custom `app.isQuitting` flag set in `before-quit` so the tray's real "Quit" item can still fully exit.

**Prove it:** Add a platform-correct application menu (working accelerators and roles), a right-click context menu, a tray icon with show/quit actions, and a native notification whose click focuses the window — all wired to real app actions over IPC.

---

## Level 8 — Packaging and Distribution: electron-builder, Installers, and Signing

**Capability:** Configure `electron-builder` to produce a signed, per-platform installer from a clean checkout; verify it launches outside the dev environment.

**Cluster:** `electron-builder` pipeline; asar archive; native dependency rebuilds; code signing and notarization as mandatory gates; build config/metadata; reproducible builds. *(Verify exact tool versions, certificate requirements, and store rules in current docs — they shift frequently.)*

### Teaching

`npm start` is eating the cake at home. Packaging is boxing it. Signing/notarization is the food-safety inspection. The installer is the shipping container. Skip a step and something breaks: unsigned macOS apps get quarantined by Gatekeeper; unsigned Windows apps trigger a full-screen SmartScreen warning most users won't click through; unpackaged source ships slowly and leaks implementation detail.

**What `electron-builder build` actually does, in sequence**: installs production-only deps and rebuilds native addons for the target platform/arch; packs source into a single `.asar` archive; copies Electron's pre-built Chromium+Node binary into the output; **signs** the binary and bundled helpers (macOS/Windows); wraps everything in a platform installer (`.dmg`+`.zip` for macOS, NSIS `.exe` for Windows, `.deb`/`.rpm`/`.AppImage` for Linux); **notarizes** (macOS only, as a separate async upload-to-Apple step). Config lives under a `"build"` key in `package.json` or a standalone `electron-builder.yml`.

**The asar archive — the single most common packaging bug**: `.asar` is a flat, read-only virtual filesystem Electron's `fs` reads transparently. But native `.node` addons, files a child process must `exec` directly, and anything the app needs to write at runtime **cannot live inside it** — they must be excluded via the `asarUnpack` config key, landing in a sibling `app.asar.unpacked/` directory. A `path.join(__dirname, ...)` path that resolves *inside* the asar will fail when handed to a native API expecting a real filesystem path — for those, use `extraResources` and `process.resourcesPath` instead.

**Native dependency rebuilds**: a native addon (sqlite3, sharp, etc.) compiled during `npm install` targets your dev machine's Node ABI — Electron embeds a *different* Node version, so the addon must be recompiled against Electron's headers. `@electron/rebuild` (invoked automatically by `electron-builder` when configured) does this, but requires the platform's native toolchain present (Xcode, Visual Studio Build Tools, build-essential).

**Code signing — why the OS enforces it**: macOS **Gatekeeper** blocks apps not signed with an Apple Developer ID Application certificate (paid Apple Developer Program membership required); on Apple Silicon unsigned apps may simply refuse to run. **Notarization** is a further requirement — you submit the signed app to Apple's servers, they scan for malware, and return a ticket you staple to the `.dmg` for offline verification. Windows **SmartScreen** shows a persistent warning for unsigned `.exe`s until enough users build reputation with an identical signed binary — an EV (Extended Validation) certificate skips this reputation-building period; OV certificates don't. Linux doesn't enforce signing at the OS level the same way, though package repositories sign their own metadata.

**Key config fields, gotten right once**: `appId` (reverse-domain, e.g. `com.yourcompany.myapp`) is baked into OS identity and the auto-updater's notion of "same app" — **never change it after shipping**, or updates and identity break. `productName` is cosmetic and safe to change. `files` should be an explicit, deliberate glob list (a careless `**/*` balloons the installer with dev caches and test fixtures). `asarUnpack` must list every native module directory. `forceCodeSigning: true` makes an unsigned build fail loudly instead of silently shipping unsigned.

**Verifying the installed app**: never test by double-clicking the built `.app` from inside your project directory (it can still see your local `node_modules`). Install from the actual `.dmg`/`.exe`/`.AppImage` to its real OS location and launch from there — this is the only way to catch asar path bugs, missing `asarUnpack` entries, or files excluded from the `files` glob.

**Prove it:** Configure `electron-builder` to produce a signed installer for at least one platform from a clean checkout — correct app id and metadata, asar packaging, and a documented signing step — and verify the installed app launches outside the dev environment.

---

## Level 9 — Auto-Update: Channels, Staged Rollouts, and Safe Upgrade UX

**Capability:** Wire end-to-end auto-update: publish an artifact+feed, detect and download updates, surface a safe restart prompt, verify a real version upgrade with signature verification intact.

**Cluster:** The check→download→apply loop via `autoUpdater`/`electron-updater`; hosting update artifacts/metadata; code signing as an update-integrity prerequisite; release channels and staged/percentage rollouts; user-facing update UX and rollback story; platform caveats. *(Verify feed formats and event names against current docs — they shift across versions.)*

### Teaching

Think of firmware on a smart thermostat you can never physically touch again: it periodically asks a known URL "anything newer than me?", downloads a signed update in the background, and swaps it in on next reboot — the homeowner never sees an installer. Electron auto-update is exactly that loop, with three beats: **check** (poll a feed URL), **download** (background, invisible, while the user keeps working), **apply** (at a moment the app chooses — usually a user-confirmed restart).

**Two layers**: Electron ships a built-in `autoUpdater` wrapping native Squirrel on macOS/Windows (no useful Linux support). In practice almost nobody uses it directly — production apps use **`electron-updater`**, the `electron-builder`-ecosystem library that wraps the native modules, adds its own cross-platform download engine, adds Linux support, and implements staged rollouts and a richer event API.

**The feed**: a structured file (`latest.yml` for the `electron-builder` generic provider, with per-platform variants like `latest-mac.yml`) containing the version string, installer filename, file size, a **SHA-512 hash** of the installer (verifies integrity), and — only if you code-sign — a **cryptographic signature of the YAML itself** (verifies authenticity). The integrity chain: your private key signs the YAML → the YAML declares the installer's hash → the running app verifies both before applying. **This is why signing is not optional for auto-update** — without it, anyone who can intercept the feed response or write to your bucket can push arbitrary code to every installed user.

**Providers**: GitHub Releases (simplest — `electron-builder publish` creates the release and constructs the feed URL automatically), generic S3/CDN (you own the bucket and CDN, common for commercial apps), or third-party update servers (Keygen, Nuts, Hazel) adding auth/analytics/rollout logic.

**Main-process lifecycle, entirely in main** (never import `electron-updater` in preload/renderer — expose events through IPC like every other privileged capability): `checking-for-update` → feed fetched → `update-available` (with an `UpdateInfo`) if newer → silent background download with periodic `download-progress` → `update-downloaded` once hash-verified (nothing installed yet — it's staged) → your code calls `autoUpdater.quitAndInstall()` (ideally only after explicit user confirmation) → app quits, installer runs, relaunches at the new version. `update-not-available` and `error` cover the other outcomes — **always** attach an `error` listener or an unhandled rejection can crash main.

**Delta (differential) updates**: `electron-builder` can publish a `.blockmap` binary-diff alongside the full installer so users download only changed blocks instead of the whole ~100MB+ artifact — automatic once blockmap files are present, full installer as fallback.

**Channels**: named release streams (`latest`/stable, `beta`, `alpha`), each with its own feed file. The installed app sets `autoUpdater.channel = 'beta'` (persisted to a user-data preference) to opt into early releases.

**Staged/percentage rollouts**: a `stagingPercentage` field in the feed YAML. `electron-updater` generates (and persists) a stable per-installation random number and only treats the update as "available" if that number falls under the percentage — everyone else sees `update-not-available` as if the version doesn't exist. Widen the rollout over time by raising the percentage; **never lower it** ("rollback via percentage" causes version confusion — publish a new fixed version at a low percentage instead if a bad release must be pulled). This is client-side randomization, not server-side per-user targeting.

**Rollback**: `electron-updater` has no built-in rollback mechanism. Design the story ahead of time — keep prior release artifacts on your CDN, maintain a swap-in `rollback.yml`, test the rollback path the same way you test the upgrade path.

**Platform caveats**: development builds no-op update checks by default (`app.isPackaged === false`) — use `autoUpdater.forceDevUpdateConfig = true` plus a local `dev-app-update.yml` to test pre-packaging. Linux has no Squirrel-equivalent silent install; AppImage targets can be overwritten in-place, but `.deb`/`.rpm` installs must defer to the system package manager — don't promise seamless auto-update to those users.

**Prove it:** Wire end-to-end auto-update into the signed app from level 8: publish an update artifact and metadata to a feed, have the app detect and download it, surface a "restart to update" prompt, and verify a real version upgrade — with signature verification intact.

---

## Level 10 — Architect Level: Performance, Memory, and the Security Threat Model

**Capability:** Treat the multi-process app as one system: measure and optimize startup/memory, offload heavy work, and hold the full renderer-as-adversary threat model — then write the trade-offs down.

**Cluster:** Startup time and lazy-loading; per-renderer memory cost; utility processes and worker threads; profiling both process types; the full threat model (renderer compromise, trust boundaries, supply-chain risk, remote-content danger, least privilege); documented architecture decisions.

### Teaching

Rungs 1–9 taught you to wire the rooms of a building — a public lobby, a clerk's window, a secure back office. This level teaches you to read the blueprint as an architect: where are the doors, how much weight can each floor hold, what gets sealed off if the lobby is compromised, and — separately but just as importantly — how do you keep the building from grinding to a halt every time someone walks in?

**The process topology as instrument, not accident**: **main** owns the single event loop driving every window, every IPC handler, every OS call — if it blocks even tens of milliseconds, everything stutters and IPC queues up behind the block. **Renderers** are sandboxed Chromium processes, untrusted by design; with `contextIsolation`+no-`nodeIntegration` (level 5), a compromised one can only call what the preload explicitly exposed. **Utility processes** (the `UtilityProcess` API, formerly raw `child_process.fork`) run Node with no window/renderer attached — the right home for CPU-bound or long-running work, keeping main free for IPC/OS events. **Worker threads** (`worker_threads`, inside main) give parallelism without a process boundary, sharing memory via `SharedArrayBuffer`/`Atomics` — cheaper than a utility process but needs careful synchronization; use for CPU-bound work that doesn't need full isolation.

**Trust boundaries, drawn explicitly**: renderer (untrusted input) → preload/contextBridge (the sanctioned bridge — its exposed surface *is* your blast radius) → IPC channel (serialized, must be validated) → main handlers (privileged, validates again) → OS/filesystem/network. Every `ipcMain.handle` must treat its arguments as hostile regardless of how careful the contextBridge design was — a handler accepting `{path: '../../.ssh/id_rsa'}` and reading it is a vulnerability independent of anything upstream.

**Startup time, phase by phase**: process launch (fixed OS cost) → app initialization (your `whenReady()` code — every synchronous `require()` here is charged to startup) → window creation (a larger preload script slows this) → first paint (Chromium parses/loads/renders). The most common regression: expensive work (file reads, DB queries, network calls) inside `whenReady()` *before* the window is shown. Fix: show a window (even a loading state) immediately, defer heavy init to after first paint.

**Memory, the per-renderer cost**: each renderer is a full Chromium process carrying its own V8 heap and Blink engine — tens of MB of baseline RSS before your app code even loads. Window count is therefore directly proportional to memory floor; multi-window and hidden background-window apps pay this tax per window (a deliberate trade-off to record, not a bug). A classic main-process leak: holding a live reference to a `BrowserWindow` after it closes — Electron cannot GC the underlying renderer while main holds the reference. Always null out window references in the `closed` handler.

**Profiling in practice**: timestamp `main.js`'s first line, log deltas at `whenReady()` and `did-finish-load` for a startup baseline; launch with `--inspect`/`--inspect-brk` and record a CPU flame chart via `chrome://inspect` to spot blocking synchronous calls (`fs.readFileSync`, large `JSON.parse`, `crypto` ops) in the startup path; move the heaviest one to a `utilityProcess.fork()` worker, re-measure — main-thread startup should drop by roughly the moved task's duration (total wall-clock to "data ready" may be flat or even slightly longer due to spawn overhead, but main stays responsive throughout). Measure memory with `process.memoryUsage()` (main) and platform tools (Instruments on macOS, Task Manager on Windows) per process.

**The threat model, concretely**: enumerate every trust boundary (the full contextBridge surface, every IPC handler, any `webview`/`BrowserView` loading remote content, any remote `loadURL`). For each, ask: who controls the input, and what's the worst the handler can do with it? Walk the **renderer-compromise blast radius** — assume the attacker fully controls renderer JS (supply-chain or XSS) and enumerate every exposed contextBridge method's worst case: an unvalidated `readFile(path)` is a full-disk-read primitive; an unvalidated `shell.openExternal(url)` can be a remote-code-execution primitive. Re-verify the security-baseline checklist from level 5 (`contextIsolation`, `sandbox`, `nodeIntegration: false`, `webSecurity: true`, CSP present, no re-enabled `enableRemoteModule`). Count dependencies — every one is supply-chain surface; a compromised dependency's code runs with the same access as your own.

**Deliberate trade-offs, written down**: window strategy (single window vs multiple, each renderer's RSS cost), where heavy work lives (utility process vs main thread — spawn overhead vs event-loop responsiveness; don't spawn a process for a 5ms task, spawn overhead often costs more than it saves), and exactly what the contextBridge exposes. The discipline: an Architecture Decision Record (ADR) — decision, alternative considered, reason — for each. The preload surface especially is effectively permanent once a renderer session has loaded it; design it once, conservatively, and audit it periodically rather than continuously "just adding one more method."

**Prove it:** Produce an architecture review of the app built across levels 1–9: a written threat model identifying trust boundaries and the renderer-compromise blast radius, plus a measured performance pass (startup and memory before/after moving a heavy task off the main process) with the trade-offs documented.

---

## Glossary

**accelerator** — A keyboard shortcut string on a `MenuItem` (e.g. `CmdOrCtrl+Shift+K`); Electron maps it to the correct native combo per OS.

**activate event** — macOS-only `app` event when the dock icon is clicked with no open windows; convention is to re-create the main window.

**app (module)** — The main-process object controlling lifecycle, paths, single-instance locking; emits `ready`, `window-all-closed`, `before-quit`, `quit`.

**app lifecycle** — launch → `ready` → running → all-windows-closed → (macOS background) → `before-quit` → `quit`.

**app.getPath(name)** — Returns OS-correct absolute paths for semantic locations (`userData`, `temp`, `downloads`, etc.).

**app.requestSingleInstanceLock()** — Acquires a system lock so only one app instance runs; losers should quit; the winner gets `second-instance`.

**architecture decision record (ADR)** — Short doc capturing a design choice, context, and alternatives considered.

**asar archive** — Electron's concatenated single-file archive format for bundling source; transparent to most APIs but native addons/writable files must live outside it (`app.asar.unpacked`).

**autoUpdater** — Electron's built-in update module wrapping Squirrel (macOS/Windows only); most projects use `electron-updater` instead.

**before-quit event** — Fires before windows are destroyed on quit; cancellable with `event.preventDefault()`.

**BrowserWindow** — The class creating a native window; each instance hosts a renderer process.

**channel contract** — The agreed name/argument-shape/return-shape for an IPC channel; treat as a versioned API boundary.

**child process** — A process spawned via Node's `child_process`; no Electron API access. Prefer `UtilityProcess` for Electron-aware workers.

**chromium** — The embedded browser engine providing the renderer layer (HTML/CSS/V8/GPU compositing); each Electron release pins a specific version.

**code signing** — Cryptographically signing the binary so the OS can verify it wasn't tampered with; prerequisite for macOS notarization and avoiding Windows SmartScreen warnings.

**Content Security Policy (CSP)** — Header/meta tag restricting what a page may load/execute; primary XSS defense.

**context menu** — A native popup built via `Menu.buildFromTemplate` and shown with `menu.popup()`, typically triggered by a renderer `contextmenu` event over IPC.

**contextBridge** — Preload-only API whose `exposeInMainWorld` safely publishes a serialized, function-wrapped surface into the renderer.

**contextIsolation** — `webPreferences` flag isolating preload and page JS worlds; must stay `true`.

**crash reporter** — Electron's built-in minidump capture/submission mechanism for main and renderer crashes.

**custom protocol** — A registered URL scheme (`myapp://`) letting main intercept navigation and serve content; used for asset serving and deep links.

**deep linking** — An OS-level URI launching/focusing the app with parameters; needs custom-protocol registration + `open-url`/`second-instance` handling.

**Dock (macOS)** — The macOS launcher bar; `app.dock` controls badges, bounce, dock menu.

**electron-builder** — Third-party packaging/signing/notarization/installer tool; ships `electron-updater`.

**electron-updater** — The cross-platform auto-update library from the electron-builder ecosystem; reads a versioned feed, verifies signatures, supports staged rollout.

**exposeInMainWorld(apiKey, api)** — The `contextBridge` method attaching `api` to `window[apiKey]` in the renderer; preload-only.

**frameless window** — `frame: false` window hiding native chrome; requires manual drag regions and window controls.

**GPU process** — A separate Chromium process for hardware-accelerated rendering, isolated from the rest of the app.

**handle (ipcMain.handle)** — Main-side async handler registration for `ipcRenderer.invoke` calls; the recommended request/response pattern.

**installer target** — The final distributable artifact (NSIS, DMG, AppImage, Snap, etc.).

**invoke (ipcRenderer.invoke)** — Renderer call returning a Promise resolved by the matching `ipcMain.handle`.

**IPC (Inter-Process Communication)** — The mechanism (`ipcMain`/`ipcRenderer`) by which main and renderer exchange messages — the only way a renderer can trigger privileged work.

**ipcMain / ipcRenderer** — Main-side and renderer-side IPC endpoints; `ipcRenderer` must be wrapped by `contextBridge`, never exposed raw.

**least privilege** — Give each process only the permissions it actually needs; limits renderer-compromise blast radius.

**main process** — The single privileged Node.js entry-point process; owns windows, lifecycle, and all privileged APIs.

**main-to-renderer push** — `webContents.send` / `ipcRenderer.on` — main proactively messaging a renderer.

**memory footprint** — Total RAM across all processes; reduced via lazy-loading windows, offloading to utility processes, auditing renderer leaks.

**Menu** — The class representing a native application or context menu, built from templates.

**menu roles** — Predefined strings (`'copy'`, `'quit'`, etc.) giving native, localized, platform-correct behavior with zero custom code.

**messagePort / MessageChannel** — Direct low-overhead channels between arbitrary contexts, bypassing main for high-throughput data.

**native dependency rebuild** — Recompiling native `.node` addons against Electron's Node ABI (via `@electron/rebuild`); forgetting it causes `NODE_MODULE_VERSION` mismatches.

**native dialog** — `dialog.showOpenDialog`/`showSaveDialog`/`showMessageBox`/`showErrorBox` — OS-native pickers.

**native Notification** — `electron.Notification`, wrapping the OS notification center; supports click-to-focus.

**nodeIntegration** — `webPreferences` flag giving renderer scripts direct Node access when `true`; must stay `false` for any window loading remote/untrusted content.

**notarization** — Apple's post-signing malware scan + ticket-stapling requirement for macOS distribution.

**preload script** — The script specified via `webPreferences.preload` that runs before page JS with controlled Node/Electron access; the sole legitimate bridge builder.

**profiling** — Measuring CPU/memory usage; renderer via Chromium DevTools, main via Node profiling tools or the V8 inspector.

**ready event** — Fires when Electron finishes initializing and windows can safely be created (`app.whenReady()`).

**release channel** — A named update stream (`stable`/`beta`/`canary`), each with its own feed file.

**remote content** — HTML/JS loaded from an external URL rather than bundled; a significant security boundary — never pair with `nodeIntegration` or disabled `contextIsolation`.

**remote module** *(removed Electron v14+)* — Formerly let renderers synchronously require main-process objects; replaced by IPC + contextBridge.

**renderer compromise** — The threat scenario where attacker code runs in a renderer (XSS or supply-chain); its impact is bounded by exactly what the preload exposed.

**renderer process** — A Chromium-based process rendering one `BrowserWindow`'s web content; no direct Node access by default.

**restart-to-update** — The UX pattern of staging an update and applying it on next launch or explicit restart, never hot-patching a running binary.

**rollback** — Reverting to a previous working version after a bad update; support varies by platform — staged rollouts are the more reliable mitigation.

**sandbox** — Chromium-level OS process isolation (`sandbox: true`) blocking direct filesystem/syscall access even if renderer JS is compromised; `contextBridge` remains the sole communication path.

**send/on (ipcRenderer.send / ipcMain.on)** — Fire-and-forget IPC with no reply mechanism.

**setWindowOpenHandler** — Intercepts `window.open()`/new-window navigations; the modern replacement for the old `new-window` event.

**shell.openExternal(url)** — Opens a URL/path in the user's default app; must only be called with validated, allowlisted input.

**single-instance lock** — Ensures only one app copy runs, via `app.requestSingleInstanceLock()` and the `second-instance` event.

**startup performance** — Time from launch to a usable first window; mitigated via lazy-loading, deferred init, minimal preload, V8 snapshots.

**supply-chain risk** — Threat from a compromised npm dependency running with the app's full filesystem/network access.

**taskbar (Windows)** — Windows' Dock equivalent; supports progress bars, thumbnail toolbars, jump lists, overlay icons.

**threat model** — A structured analysis of attackers, goals, and exposed components, driving `contextIsolation`/CSP/signing/update-verification decisions.

**Tray** — A system tray/menu-bar icon class; must be held at module scope to avoid garbage collection.

**trust boundary** — The line between trusted (main, preload) and untrusted (renderer page content) code; `contextBridge` enforces it.

**update feed** — A server-hosted manifest (YAML/JSON) describing the latest release: version, URL, hash, signature.

**userData directory** — The OS-specific per-app data directory from `app.getPath('userData')`; never store user data in the install directory.

**utility process** — A `UtilityProcess`-API Node child process with no window/renderer, ideal for CPU-intensive or isolatable work.

**V8 (JavaScript engine)** — The shared JS engine in both Node.js and Chromium/Electron.

**webContents** — The object representing a `BrowserWindow`'s loaded page; provides navigation, DevTools, IPC send, and event interception (`will-navigate`, etc.).

**WebContentsView** — The current API for embedding composable web content in a `BaseWindow`, superseding `BrowserView`.

**will-navigate event** — Fires before a renderer-initiated navigation; cancellable via `event.preventDefault()`. Does not fire for main-initiated `loadURL`.

**window-all-closed event** — Fires when all windows close; conventionally quits on non-macOS, stays alive on macOS.

**worker threads** — Node's `worker_threads` module for shared-memory parallelism inside main or a utility process, without full process-spawn overhead.

**zero-trust renderer** — The stance that every IPC message from every renderer is untrusted input regardless of origin — the practical application of the renderer-compromise threat model.

*Verify all API names, option keys, and event names against the current [Electron documentation](https://www.electronjs.org/docs/latest) — APIs evolve across major versions.*
