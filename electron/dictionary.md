---
title: "Electron — Desktop Apps with Web Tech: Dictionary"
tags: [electron, desktop, dictionary, reference]
---

# Electron — Desktop Apps with Web Tech: Dictionary

An exhaustive, alphabetically sorted glossary of Electron terms of art. Each entry is 1–3 sentences; brief examples are included where they clarify usage. Version-specific limits and exact API shapes change across releases — always verify against the current Electron docs.

---

## A

**accelerator**
A keyboard shortcut string attached to a `MenuItem`, expressed in Electron's cross-platform shortcut syntax (e.g., `CmdOrCtrl+Shift+K`). Electron translates the string into the correct native key combination on each OS. Accelerators registered via a `Menu` work even when the app's windows are not focused, as long as the menu is visible in the menu bar.

**activate event**
A macOS-specific `app` event fired when the user clicks the app's Dock icon and no windows are currently open. The conventional response is to re-create the main `BrowserWindow`, matching the macOS expectation that clicking a Dock icon reopens the app rather than doing nothing.

**app (module)**
The core Electron module (imported as `require('electron').app` in the main process) that controls the application's lifecycle, paths, single-instance locking, and OS-level integrations. All lifecycle events — `ready`, `window-all-closed`, `before-quit`, `quit`, etc. — are emitted on this object.

**app lifecycle**
The sequence of states an Electron application moves through: launch → `ready` → running (windows open/close) → all windows closed → optional macOS background state → `before-quit` → `quit`. Understanding the lifecycle is essential for initializing resources at the right moment and tearing them down cleanly.

**app.getPath(name)**
A method that returns OS-appropriate absolute paths for well-known locations such as `userData`, `temp`, `downloads`, `documents`, `exe`, `home`, and others. Using `app.getPath` instead of hardcoding paths ensures the app works correctly across Windows, macOS, and Linux without manual path construction.

**app.requestSingleInstanceLock()**
Attempts to acquire a system-level lock so that only one instance of the app runs at a time. If the lock cannot be acquired (another instance is running), the current instance should quit; the already-running instance receives a `second-instance` event so it can bring its window to the foreground.

**architecture decision record (ADR)**
A short document that captures a significant design choice, the context in which it was made, and the alternatives considered. In Electron projects, ADRs are useful for recording decisions like "we use contextIsolation + contextBridge" or "we moved heavy work to a utility process" so future contributors understand why the code is structured as it is.

**asar archive**
A simple, concatenated archive format (similar in spirit to `tar`) used by Electron to bundle an app's source files into a single `app.asar` file. Reading from an asar is transparent to most Node.js and Electron APIs; the format speeds up startup by reducing file-system directory traversal and makes it slightly harder (though not impossible) for end users to inspect source code. Native addons and files that need to be writable must be placed outside the asar.

**autoUpdater**
Electron's built-in module (`require('electron').autoUpdater`) that wraps each platform's native update mechanism — Squirrel on Windows and macOS, with no built-in Linux support. It checks an update feed URL for a new release manifest, downloads the update in the background, and applies it on restart. Most projects replace or wrap this with `electron-updater` from `electron-builder` for richer cross-platform support.

---

## B

**before-quit event**
An `app` event fired when the application is about to exit, before any windows are destroyed. Handlers can call `event.preventDefault()` to cancel the quit (e.g., to show a "save unsaved changes?" dialog), though apps should avoid doing so unconventionally.

**BrowserView** *(deprecated in recent releases — prefer WebContentsView)*
A formerly common way to embed additional web content inside a `BrowserWindow` by attaching a view that renders independently. It has been superseded by `WebContentsView` and the compositing `BaseWindow` API in more recent Electron versions; check current docs before using.

**BrowserWindow**
The primary class for creating and managing native OS windows in Electron. Each `BrowserWindow` instance hosts a renderer process that loads a URL or local HTML file. Construction options control native chrome (title bar, frame, traffic lights), sizing, opacity, web preferences (sandbox, contextIsolation, preload), and more.

---

## C

**channel contract**
The informal (or formally documented) agreement between main and renderer processes about what IPC channel names exist, what argument shapes they accept, and what they return. Treating channel contracts as a typed API boundary — and versioning them deliberately — prevents subtle runtime bugs when either side changes.

**child process**
Any process spawned by Electron's main process via Node.js's `child_process` module. Child processes can run arbitrary executables (e.g., a native binary bundled with the app) but do not have access to Electron APIs. For compute-heavy Node.js work, prefer `UtilityProcess` over raw child processes so you retain Electron IPC.

**chromium**
The open-source browser project that Electron embeds to provide the renderer layer — HTML parsing, CSS layout, JavaScript execution via V8, GPU compositing, and more. Each Electron release is pinned to a specific Chromium version; this determines which web platform features are available and which CVEs have been patched. Check the Electron release notes to find the bundled Chromium version for your target release.

**code signing**
The process of cryptographically signing the app binary with a developer certificate so the OS can verify it has not been tampered with. On macOS, signing is a prerequisite for notarization and Gatekeeper approval; on Windows, signing prevents "Unknown Publisher" SmartScreen warnings. `electron-builder` automates signing during the build if the certificate and credentials are available in the environment.

**Content Security Policy (CSP)**
An HTTP-like header (or `<meta>` tag) that instructs the renderer's Chromium engine which sources of scripts, styles, images, and other resources are permitted to load. A strict CSP — e.g., disallowing `unsafe-inline` scripts and restricting `script-src` to `'self'` — is one of the most effective defenses against XSS-based renderer compromise. Electron apps should set a CSP on every loaded page and tighten it as much as the app's needs allow.

**context menu**
A native popup menu that appears on right-click (or equivalent gesture). In Electron, you build the menu with `Menu.buildFromTemplate(...)` and show it via `menu.popup({ window: targetWindow })`, typically triggered by a `contextmenu` event forwarded from the renderer to the main process over IPC.

**contextBridge**
An Electron API (`require('electron').contextBridge`) used inside a preload script to safely expose selected functionality from the privileged preload context into the untrusted renderer context. `contextBridge.exposeInMainWorld('api', { ... })` creates `window.api` in the renderer, but the bridge enforces that only plain, serializable values and function wrappers cross the boundary — preventing prototype pollution and direct Node.js access.

**contextIsolation**
A `BrowserWindow` web preference (`contextIsolation: true`) that runs the preload script and the renderer page in separate JavaScript contexts, preventing the renderer from accessing or overwriting preload/Node.js globals. This is the default in modern Electron and is a critical security control; disabling it is strongly discouraged and should be treated as a known risk.

**crash reporter**
Electron's built-in mechanism (`require('electron').crashReporter`) for capturing native crash dumps (minidumps) from both the main and renderer processes and submitting them to a configurable endpoint. Call `crashReporter.start(...)` early in the main process before anything can crash; the reporter runs out-of-process so it can survive a renderer or main process crash.

**custom protocol**
A URL scheme registered with Electron's `protocol` module (e.g., `myapp://`) that intercepts navigation and lets the main process serve responses from disk, memory, or generated content instead of making a network request. Custom protocols are commonly used to serve app assets securely without a local HTTP server and to enable deep linking.

---

## D

**deep linking**
A technique where an OS-level URI (e.g., `myapp://open/document/123`) launches or focuses the app and passes parameters to it. On Windows and Linux, this requires registering a custom protocol in the OS and handling `open-url` or `second-instance` events; on macOS, the `open-url` event is fired on the `app` object. Deep links are also used by OAuth flows to deliver auth codes back to the desktop app.

**Dock (macOS)**
The macOS application launcher bar. Electron exposes `app.dock` to set a badge count, bounce the icon, change the Dock menu, or hide/show the Dock icon entirely. Matching macOS Dock conventions (showing a badge for notifications, re-opening the window on Dock click via the `activate` event) is important for a polished macOS experience.

---

## E

**electron-builder**
A popular third-party packaging and distribution tool for Electron apps that handles bundling, native dependency rebuild, code signing, notarization, and producing platform-specific installers (NSIS, DMG, AppImage, Snap, etc.). It also ships `electron-updater`, a cross-platform auto-update library that extends Electron's built-in `autoUpdater` with Linux support and a richer API.

**electron-updater**
The auto-update library bundled with `electron-builder`. It supports Windows (Squirrel or NSIS), macOS (Squirrel), and Linux (AppImage), reads a versioned YAML feed from your update server, verifies the download signature before installation, and emits lifecycle events (`checking-for-update`, `update-available`, `download-progress`, `update-downloaded`). It is generally preferred over Electron's built-in `autoUpdater` for new projects.

**exposeInMainWorld(apiKey, api)**
The method on `contextBridge` that attaches `api` to `window[apiKey]` in the renderer's world. The name `exposeInMainWorld` refers to the renderer's "main world" (as opposed to the isolated preload world). Only call this from a preload script; calling it from renderer code throws an error.

---

## F

**frameless window**
A `BrowserWindow` created with `frame: false`, which hides the native OS title bar and window chrome, letting the app render its own custom title bar in HTML/CSS. Frameless windows require the app to implement dragging (via `-webkit-app-region: drag`) and window controls (close, minimize, maximize) itself.

---

## G

**GPU process**
A separate process Electron (via Chromium) spawns to handle hardware-accelerated rendering and video decoding, isolating GPU driver code from the rest of the app. Crashes in the GPU process show up in crash reports and in the `child-process-gone` event.

---

## H

**handle (ipcMain.handle)**
The main-process counterpart to `ipcRenderer.invoke`. `ipcMain.handle(channel, async (event, ...args) => result)` registers an async handler that receives invoke calls and returns (or throws) a value that resolves the renderer's Promise. This is the recommended pattern for request/response IPC because it avoids the manual correlation of reply channels.

---

## I

**installer target**
The final artifact produced by `electron-builder` for distribution: NSIS (Windows installer), Squirrel (macOS/Windows), DMG (macOS disk image), AppImage (Linux portable), Snap, Flatpak, and others. Choosing the right target depends on distribution channel (direct download, Microsoft Store, Mac App Store), update mechanism, and user expectations per platform.

**invoke (ipcRenderer.invoke)**
An `ipcRenderer` method that sends a message to the main process on a named channel and returns a `Promise` that resolves with the value returned by the corresponding `ipcMain.handle` handler. `invoke/handle` is the idiomatic two-way IPC pattern for renderer-initiated requests because it avoids manual event correlation and propagates errors cleanly.

**IPC (Inter-Process Communication)**
The mechanism by which Electron's main process and renderer processes exchange messages. Because they run in separate OS processes with separate memory, IPC is the only way for a renderer to trigger Node.js or native functionality. Electron provides two complementary IPC APIs: `ipcMain` (main side) and `ipcRenderer` (renderer side), used via preload scripts.

**ipcMain**
The main-process IPC endpoint (`require('electron').ipcMain`). It listens for messages from renderers with `.on(channel, handler)` for fire-and-forget sends, and `.handle(channel, asyncHandler)` for request/response invokes. Always validate the shape and origin of incoming messages before acting on them.

**ipcRenderer**
The renderer-process IPC endpoint, accessed only in a preload script or (if `contextIsolation` is disabled, which is discouraged) directly in renderer code. Exposes `.send(channel, ...args)` for one-way messages and `.invoke(channel, ...args)` for Promise-returning calls. Should be wrapped by `contextBridge` rather than exposed raw to renderer scripts.

---

## L

**least privilege**
A security principle applied to Electron architecture: give each process only the permissions it actually needs. Renderer processes should not have `nodeIntegration: true`; preload scripts should expose only the specific operations the renderer requires (not raw IPC or `require`); utility processes should not hold OS handles they don't use. Least privilege limits the blast radius of a renderer compromise.

---

## M

**main process**
The single privileged Node.js process that Electron starts when the app launches, corresponding to the entry point specified in `package.json`'s `main` field. It has full access to Node.js APIs, Electron's native modules, and the OS. It is responsible for creating windows, managing the app lifecycle, and brokering privileged operations on behalf of renderer processes. There is exactly one main process per app.

**main-to-renderer push**
The pattern of the main process proactively sending a message to a renderer (rather than responding to a renderer request). This is done via `webContents.send(channel, ...args)` on the main side and `ipcRenderer.on(channel, handler)` on the renderer side. Common uses include pushing progress updates, system event notifications, or real-time data from the OS.

**memory footprint**
The total RAM consumed by an Electron app across all its processes (main, renderer(s), GPU, utility). Because each renderer is a full Chromium process and Electron bundles both Chromium and Node.js, the baseline footprint is relatively high compared with native apps. Strategies to reduce footprint include lazy-loading windows, using `BrowserWindow.addTabbedWindow` on macOS, offloading work to utility processes that terminate when done, and auditing renderer-side memory leaks with DevTools.

**Menu**
A class that represents a native application menu or context menu. Menus are built from templates (arrays of `MenuItem`-like plain objects) via `Menu.buildFromTemplate(...)` and set as the application menu with `Menu.setApplicationMenu(menu)`. On macOS, the app menu always appears in the system menu bar; on Windows and Linux, it typically appears inside the window frame.

**menu roles**
Predefined string values (e.g., `'copy'`, `'paste'`, `'undo'`, `'quit'`, `'togglefullscreen'`) that can be assigned to `MenuItem` objects instead of writing custom click handlers. Using roles lets Electron (and the OS) provide correct localized labels, native behavior, and keyboard shortcuts automatically, with no extra code.

**messagePort / MessageChannel**
Web-standard APIs that Electron extends to enable direct, low-overhead communication between arbitrary contexts — renderer-to-renderer or renderer-to-utility-process — without routing every message through the main process. Ports are transferred via IPC on setup, then used directly for high-throughput data exchange.

---

## N

**native dependency rebuild**
The process of recompiling Node.js native addons (`.node` files built with C/C++) against the exact Electron version that will load them, because native addons are compiled against a specific Node.js ABI. Tools like `electron-rebuild` or `electron-builder`'s built-in rebuild step automate this. Forgetting to rebuild is a common source of `NODE_MODULE_VERSION mismatch` errors.

**native dialog**
OS-native dialog boxes surfaced through `require('electron').dialog`: `dialog.showOpenDialog`, `dialog.showSaveDialog`, `dialog.showMessageBox`, and `dialog.showErrorBox`. Using native dialogs instead of HTML modals gives users familiar, accessible system UI and correct platform conventions (e.g., macOS sheets attached to a window).

**native Notification**
Desktop notifications sent via `require('electron').Notification`, which wraps the OS notification system (Windows Action Center, macOS Notification Center, Linux libnotify). Notifications can carry a title, body, icon, and action buttons; the user can click them to focus the app window.

**nodeIntegration**
A `BrowserWindow` web preference that, when `true`, gives renderer scripts direct access to Node.js `require` and built-ins. This is disabled by default in modern Electron and should remain disabled for any window that loads remote or untrusted content, because it would allow that content to access the filesystem, spawn processes, and more. Use `contextBridge` + preload scripts instead.

**notarization**
An Apple-specific process in which a compiled, signed macOS app is uploaded to Apple's servers for automated security scanning, and a notarization ticket is stapled to the binary. Without notarization, macOS Gatekeeper blocks users from opening the app with a warning that it cannot be verified. `electron-builder` can automate notarization using `notarytool` credentials stored in environment variables.

---

## P

**preload script**
A JavaScript file specified in `BrowserWindow`'s `webPreferences.preload` option that runs in the renderer process's context before the page's own scripts, but with access to a limited set of Node.js/Electron APIs (regardless of `nodeIntegration` and `contextIsolation` settings). Its purpose is to act as a controlled bridge: it can call Node.js APIs and then expose a safe, narrow API to the renderer via `contextBridge`. Every renderer that needs main-process communication should have a preload.

**profiling**
The act of measuring where CPU time and memory are spent in an Electron app. Renderer processes can be profiled with Chromium DevTools (CPU flamechart, memory heap snapshots, performance timeline) opened via `webContents.openDevTools()`. The main process can be profiled with Node.js profiling tools (`--prof`, `--cpu-prof`) or by attaching the V8 inspector. Identifying hot paths is essential before optimizing startup performance or memory footprint.

---

## R

**ready event**
The `app` event that fires when Electron has finished initializing and is ready to create browser windows and use most APIs. Creating a `BrowserWindow` before this event is not safe. The idiomatic pattern is `app.whenReady().then(createWindow)`.

**release channel**
A named stream of app updates (e.g., `stable`, `beta`, `canary`) that allows different user groups to receive different versions. `electron-updater` supports channels via the `channel` field in the update feed manifest. Users on `beta` get pre-release builds while `stable` users only see fully released versions.

**remote content**
Any HTML, JavaScript, or other resource loaded from an external URL rather than bundled with the app. Loading remote content in a renderer is a significant security boundary — that content could be compromised or injected. Electron's security recommendations strongly advise against enabling `nodeIntegration` or disabling `contextIsolation` for windows that load remote content.

**remote module** *(removed in Electron v14+)*
A formerly available module that allowed renderer processes to synchronously require main-process objects across process boundaries. It was removed because its synchronous nature blocked the renderer and its transparent object proxying created subtle security and performance issues. Modern code uses IPC with `contextBridge` instead.

**renderer compromise**
A threat model scenario in which attacker-controlled code runs in a renderer process — either through XSS in loaded content or a supply-chain attack in renderer-side JavaScript. The impact of renderer compromise is bounded by what the preload exposes via `contextBridge`. If `nodeIntegration` is disabled and `contextIsolation` is enabled, attacker code in the renderer cannot directly call Node.js APIs; it can only call whatever the preload has deliberately exposed.

**renderer process**
A Chromium-based process that renders a single `BrowserWindow` (or `WebContentsView`). Each renderer runs web content — HTML, CSS, JavaScript — in an isolated V8 context. Renderer processes cannot access Node.js APIs directly unless `nodeIntegration` is explicitly enabled (not recommended); instead, they communicate with the main process via IPC through a preload script.

**restart-to-update**
The user experience pattern where a downloaded update is staged and applied when the user next restarts the app (or when the app calls `autoUpdater.quitAndInstall()`). Electron's update model does not hot-patch a running binary; the new version replaces the old one on next launch. Apps typically show a banner or notification prompting the user to restart when `update-downloaded` fires.

**rollback**
The ability to revert to a previously working version of the app after a bad update. Squirrel on macOS keeps old versions around to enable this; however, rollback support varies by platform and update mechanism. Staged rollouts (shipping to a small percentage of users first) are a more common mitigation strategy than post-hoc rollback.

---

## S

**sandbox**
A Chromium-level process isolation feature that restricts what renderer processes and their child processes can do at the OS level — blocking direct filesystem access, limiting syscalls, and restricting network calls to go through the browser process. In Electron, `sandbox: true` in `webPreferences` enables this for a renderer. Sandboxed renderers cannot use Node.js APIs at all, even in the preload (only a limited set of Electron preload APIs remain); `contextBridge` is the sole communication channel. Enabling the sandbox is the highest-security configuration for windows that load remote or untrusted content.

**send/on (ipcRenderer.send / ipcMain.on)**
The fire-and-forget IPC pattern: `ipcRenderer.send(channel, ...args)` posts a message from renderer to main; `ipcMain.on(channel, (event, ...args) => { ... })` handles it on the main side. There is no built-in reply mechanism (unlike `invoke/handle`), so this pattern is suited for one-directional notifications where the renderer does not need a result.

**setWindowOpenHandler**
A `webContents` method that intercepts `window.open()` calls and link navigations that would create a new window, letting the app decide whether to allow, deny, or redirect them. This is the recommended replacement for the old `new-window` event and is important for preventing renderer content from opening arbitrary windows with elevated privileges.

**shell.openExternal(url)**
An Electron API that opens a URL or file path in the user's default external application (browser, email client, file manager, etc.). It must only be called with URLs that have been validated and sanitized; passing user-controlled input without validation can allow an attacker to launch arbitrary executables on some platforms (e.g., via `file://` or protocol handlers).

**single-instance lock**
The pattern of ensuring only one copy of the app runs at a time, implemented with `app.requestSingleInstanceLock()`. If a second instance is launched (e.g., by the user double-clicking the icon or following a deep link), the first instance receives a `second-instance` event with the new instance's arguments and can act on them (e.g., open a new window or navigate to the linked resource).

**startup performance**
The elapsed time from app launch to a usable first window. Electron apps can have slow startup due to large asar bundles being traversed, synchronous `require` chains, or blocking main-process code before the window is shown. Common mitigations include lazy-loading modules, deferring non-critical initialization, using `app.setPath` caching, enabling V8 snapshots (via `v8-compile-cache`), and ensuring the preload script is minimal.

**supply-chain risk**
The threat that a malicious or compromised npm package in the app's dependency tree executes hostile code. In an Electron app this is especially serious because npm packages run in Node.js with filesystem and network access. Mitigations include locking dependencies with a lockfile, auditing with `npm audit`, using `electron-builder`'s `asar` integrity features, and limiting what the preload exposes even to "trusted" renderer code.

---

## T

**taskbar (Windows)**
The Windows equivalent of the macOS Dock. Electron apps can integrate with the Windows taskbar to show progress bars, thumbnail toolbars (small buttons on the taskbar thumbnail), jump lists (right-click shortcuts to recent files or actions), and overlay icons. These integrations are accessed via `BrowserWindow` methods like `setProgressBar`, `setThumbarButtons`, and `app.setJumpList`.

**threat model**
A structured analysis of who might attack the app, what they might want, and which components are exposed. For Electron, the canonical threat model distinguishes between: (1) compromised renderer content attempting to escalate to Node.js access; (2) malicious local files opened by the app; (3) supply-chain attacks via npm; (4) update infrastructure being tampered with. The model drives decisions about `contextIsolation`, CSP, `nodeIntegration`, code signing, and update verification.

**Tray**
An Electron class that creates an icon in the system tray (Windows/Linux) or menu bar (macOS). Tray icons can have context menus, tooltip text, and badge counts, and can respond to click events. They are commonly used for apps that run in the background (e.g., a sync client) and need a minimal always-visible presence without keeping a window open.

**trust boundary**
The line between code that is trusted (main process, preload) and code that is untrusted (renderer page content, especially if it loads remote scripts). `contextBridge` enforces the trust boundary by controlling exactly what crosses it; the preload script sits on the boundary and must be written defensively — validating inputs before forwarding them to the main process.

---

## U

**update feed**
A server-hosted file (typically YAML for `electron-updater`, JSON for Squirrel) that describes the latest available release: version number, download URL, file hash, and signature. The app polls this endpoint periodically or on demand. The feed URL is configured in `autoUpdater.setFeedURL(...)` or in `electron-builder`'s `publish` configuration.

**userData directory**
The OS-specific directory returned by `app.getPath('userData')` where an app should store user-specific data: preferences, databases, logs, cached files. On macOS it is `~/Library/Application Support/<AppName>`, on Windows `%APPDATA%\<AppName>`, and on Linux `~/.config/<AppName>`. Never store user data in the app's installation directory, which may not be writable.

**utility process**
A Node.js child process created via Electron's `UtilityProcess` API (introduced to replace raw `child_process.fork` for Electron-aware workers). Utility processes can use Node.js APIs and communicate with the main process via a `MessagePort`, but they do not run Chromium and cannot create windows. They are ideal for CPU-intensive tasks, file I/O, or third-party Node.js libraries that you want to isolate from the main process.

---

## V

**V8 (JavaScript engine)**
The JavaScript engine embedded in both Node.js and Chromium (and therefore Electron). Both the main process and each renderer share the same V8 version bundled with Electron; this means all modern JavaScript syntax supported by that V8 version is available in both contexts. V8 snapshots can be used to pre-compile JavaScript for faster startup.

---

## W

**webContents**
The object representing the web page loaded inside a `BrowserWindow` (accessible as `win.webContents`). It provides APIs for navigation (`loadURL`, `loadFile`, `goBack`), DevTools (`openDevTools`), communication (`send`, `executeJavaScript`), event interception (`will-navigate`, `did-navigate`, `new-window`), and page capture. Many security controls are configured by listening to `webContents` events.

**WebContentsView**
The current recommended API for embedding web content as a composable view within a `BaseWindow`, superseding the older `BrowserView`. Multiple `WebContentsView` instances can be layered within one window, each with its own independent `webContents`, sizing, and Z-ordering. Check current Electron docs for the stability status and migration path from `BrowserView`.

**will-navigate event**
A `webContents` event that fires before navigation to a new URL begins, allowing the main process to inspect and optionally cancel it (`event.preventDefault()`). It is a key security hook: apps should listen for `will-navigate` and block any navigation to unexpected origins, especially in windows that load local content but should never leave the app's own URL scheme.

**window-all-closed event**
An `app` event fired when all `BrowserWindow` instances have been closed. On non-macOS platforms, the conventional behavior is to quit the app here (`app.quit()`); on macOS, apps conventionally remain running without any windows. Checking `process.platform !== 'darwin'` before calling `app.quit()` is the standard cross-platform pattern.

**worker threads**
Node.js's `worker_threads` module, available in Electron's main process and utility processes, which allows running JavaScript in separate threads that share memory via `SharedArrayBuffer` and communicate via `postMessage`. Worker threads avoid blocking the main process event loop for CPU-intensive JavaScript without the overhead of spawning a full child process.

---

## Z

**zero-trust renderer**
An architectural stance in which the main process treats every message from every renderer as untrusted input, regardless of which URL the renderer loaded. This means validating argument types and ranges, never passing back unsanitized renderer input to the filesystem or shell, and never granting a renderer capabilities based solely on its origin. The zero-trust stance is the practical application of the renderer-compromise threat model.

---

*Verify all API names, option keys, and event names against the current [Electron documentation](https://www.electronjs.org/docs/latest) — APIs evolve across major versions.*
