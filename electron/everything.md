Electron. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/high-level-lesson.md)
5. [What Electron Is And The Two Process Model](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L01-what-electron-is-and-the-two-process-model.md)
6. [Main Vs Renderer Responsibilities](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L02-main-vs-renderer-responsibilities.md)
7. [Preload And Contextbridge](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L03-preload-and-contextbridge.md)
8. [Ipc Patterns Invoke Handle Send On](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L04-ipc-patterns-invoke-handle-send-on.md)
9. [Security Baseline Isolation Csp](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L05-security-baseline-isolation-csp.md)
10. [Filesystem And Os Integration](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L06-filesystem-and-os-integration.md)
11. [Native Ui Menus Tray Notifications](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L07-native-ui-menus-tray-notifications.md)
12. [Packaging And Code Signing](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L08-packaging-and-code-signing.md)
13. [Auto Update Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L09-auto-update-pipeline.md)
14. [Performance Memory And Threat Model](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/lessons/L10-performance-memory-and-threat-model.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/electron/dictionary.md)


Part 1. Index.

Electron, Desktop Apps with Web Tech.
From "I wrapped a web app" to "I architect secure, performant, auto updating desktop apps."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what electron is and the two process model
L02: main vs renderer responsibilities
L03: preload and contextbridge
L04: ipc patterns invoke handle send on
L05: security baseline isolation csp
L06: filesystem and os integration
L07: native ui menus tray notifications
L08: packaging and code signing
L09: auto update pipeline
L10: performance memory and threat model


Part 2. Rubric.

Electron, Desktop Apps with Web Tech: 1, 10 Self Assessment Rubric.

Electron lets you ship a desktop application using HTML, CSS, and JavaScript, but it is not simply "a browser wrapper." The runtime bundles Chromium for rendering and Node.js for system access, and the architecture enforces a hard boundary between them. Most beginner mistakes come from ignoring that boundary; most security incidents come from deliberately punching holes through it. Rate yourself honestly against the rungs below: each one names a concrete thing you can do, not just a topic you have heard of. Verify any version specific details (API names, builder config keys, notarization steps) against the current official Electron docs before relying on them in production.


Part 3. Concepts.

Electron, Desktop Apps with Web Tech: Concepts Ladder.

Electron lets you ship a desktop application using HTML, CSS, and JavaScript, the same skills that power the web. The catch is that "desktop app" here means two distinct processes running in tight coordination, and understanding that split is the foundation everything else builds on. This ladder takes you from running your first window all the way to threat modeling and profiling a production app.

Rung 1, Beginner What Electron Actually Is: Chromium + Node, and the Two Process Mental Model.

Cluster: Electron as Chromium (the renderer, your UI) bundled with a Node.js runtime (the main process, your backend); why a "desktop app" here is really a browser window plus a privileged controller; the app lifecycle (, activate) and platform quit conventions; running your first window with BrowserWindow and loadURL/loadFile; the dev vs packaged distinction.

Handle: Build and run a minimal Electron app from scratch, a main.js that creates a BrowserWindow loading an HTML file, and correctly handle quit on all windows closed on Windows/Linux while keeping the app alive on macOS.

Rung 2, Beginner Main vs Renderer: Who Owns What, and Why the Split Exists.

Cluster: The division of labor: main process owns windows, menus, the filesystem, OS APIs, and app wide state; renderer processes own the DOM and per window UI; one main process, potentially many renderers; why renderers are sandboxed and untrusted by default; what code belongs where and the cost of putting heavy logic in the wrong process; main process vs renderer process modules in the Electron API surface.

Handle: Take a feature spec (e.g., "open a file and show its contents") and produce a written responsibility map assigning each step to main or renderer, justifying the boundary, then stub both sides without yet wiring them together.

Rung 3, Novice The Preload Script and contextBridge: The Only Safe Door.

Cluster: What a preload script is and when it runs (after page load setup, with limited privileged access); contextBridge.exposeInMainWorld as the controlled API surface; why you expose narrow functions rather than raw Node or ipcRenderer; designing a small, intentional window.api shape; the contrast with the dangerous old pattern of full nodeIntegration in the renderer.

Handle: Write a preload script that exposes a deliberately minimal, typed window.api (e.g., a single readConfig method) via contextBridge, and demonstrate that the renderer cannot reach require, process, or ipcRenderer directly.

Rung 4, Novice IPC in Practice: invoke/handle, send/on, and Push from Main.

Cluster: The IPC channels: ipcRenderer.invoke ⇄ ipcMain.handle for request/response (promise based), ipcRenderer.send ⇄ ipcMain.on for fire and forget, and webContents.send for main to renderer push; choosing the right pattern per interaction; designing channel names and payload contracts; error propagation across the boundary; why you never expose ipcRenderer wholesale and instead wrap each channel in a named preload function.

Handle: Implement a round trip feature end to end: renderer calls becomes preload becomes ipcRenderer.invoke becomes ipcMain.handle returns a result; plus one main initiated push event the renderer subscribes to, with errors surfaced cleanly on both paths.

Rung 5, Intermediate The Security Baseline: contextIsolation, Sandbox, nodeIntegration, and CSP.

Cluster: The non negotiable defaults, contextIsolation on, nodeIntegration off, sandbox on, and what each one actually prevents; how contextIsolation keeps preload and page in separate JS worlds; a Content Security Policy to constrain what the renderer can load and execute; restricting navigation and window.open (, setWindowOpenHandler); validating and least privileging every IPC handler so a compromised renderer can't escalate.

Handle: Audit and harden the app from rungs 1, 4: enforce contextIsolation/sandbox/no nodeIntegration, add a restrictive CSP, block unexpected navigation and new window requests, and add input validation to every ipcMain.handle so untrusted renderer input can't drive privileged actions.

Rung 6, Intermediate Filesystem and OS Integration: Dialogs, Paths, Shell, and Protocols.

Cluster: Doing real OS work from main: native open/save dialogs; userData and app specific directories via app.getPath; reading/writing files safely off the UI thread; shell.openExternal and shell.openPath with validation; deep links and custom protocol handling, and single instance locking; understanding cross platform path and permission differences rather than assuming one OS.

Handle: Build a working open edit save flow: a native file open dialog in main, file read/write against the proper userData location, an "open in browser" link routed safely through shell.openExternal, and registration of a custom protocol with single instance handling.

Rung 7, Advanced Native UI Surfaces: Application Menus, Context Menus, Tray, and Notifications.

Cluster: Building a proper Menu and application menu with platform aware roles and accelerators; context (right click) menus driven from the renderer but built in main; a Tray icon with its own menu and lifecycle; native Notifications and click handling; macOS Dock vs Windows taskbar conventions; wiring menu/tray actions back through IPC to drive app behavior.

Handle: Add a platform correct application menu (with working accelerators and roles), a right click context menu, a tray icon with show/quit actions, and a native notification whose click focuses the window, all wired to real app actions over IPC.

Rung 8, Advanced Packaging and Distribution: electron builder, Installers, and Signing.

Cluster: Turning source into distributable apps with; per platform targets and installer formats; the asar archive and what to include/exclude; native dependency rebuilds; code signing and notarization as the gate to a trustworthy, installable app on each OS; build configuration, app metadata, and reproducible builds. Treat exact tool versions, certificate requirements, and store rules as things to verify in current docs, they shift frequently.

Handle: Configure to produce a signed installer for at least one platform from a clean checkout, correct app id and metadata, asar packaging, and a documented signing step, and verify the installed app launches outside the dev environment.

Rung 9, Expert Auto Update: Channels, Staged Rollouts, and Safe Upgrade UX.

Cluster: How auto update works (check a release feed, download in the background, apply on quit/relaunch) with autoUpdater /; hosting update artifacts and update metadata; the relationship between code signing and update integrity; release channels and staged/percentage rollouts; designing the user facing update flow (notify, restart to update) and a rollback story; differences and caveats across platforms.

Handle: Wire end to end auto update into the signed app from rung 8: publish an update artifact and metadata to a feed, have the app detect and download it, surface a "restart to update" prompt, and verify a real version upgrade, with signature verification intact.

Rung 10, Master Architect Level: Performance, Memory, and the Security Threat Model.

Cluster: Treating the multi process app as a system: startup time and lazy loading, memory footprint and per renderer cost, keeping the main process responsive by moving heavy work off it (utility/child processes or worker threads), profiling renderer and main; the full threat model, renderer compromise as the primary adversary, the trust boundary at preload/IPC, supply chain and dependency risk, remote content dangers, and least privilege end to end; making deliberate trade offs (window strategy, process count, what to expose) and writing them down as architecture decisions.

Handle: Produce an architecture review of the app built across rungs 1, 9: a written threat model identifying trust boundaries and the renderer compromise blast radius, plus a measured performance pass (startup and memory before/after moving a heavy task off the main process) with the trade offs documented.


Part 4. High Level Lesson.

Electron, Desktop Apps with Web Tech: The Complete Mini Course.

Electron lets you ship a desktop application using HTML, CSS, and JavaScript, the same skills that power the web. But "desktop app" here means two distinct OS processes running in tight, deliberately constrained coordination: a Chromium renderer (your UI, treated as untrusted) and a Node.js main process (your privileged backend). Almost everything interesting in Electron, every security rule, every API split, every packaging decision, traces back to that one architectural fact.

By the end of level 10 you will be able to: reason instinctively about which process owns a piece of work; build a hardened preload/IPC bridge; do real OS work (dialogs, files, shell, deep links); build native menus/tray/notifications; package and sign an installer; wire up auto update with staged rollouts; and produce a threat model + performance review of the whole system as an architect would.

How to use this lesson.

Read top to bottom, each level builds directly on the concepts before it (level 4's IPC depends on level 3's preload; level 9's auto update depends on level 8's signing). Use it as a spoken dialogue script: ask "why" at any pitfall, or "show me the code" for any mechanism, the source depth is baked into the prose, not just cross referenced.

The 10 Level Map.

Level 1, What Electron Actually Is: Chromium + Node, and the Two Process Mental Model.

Capability: Explain that an Electron app is a Chromium renderer (UI) bundled with a Node.js main process (privileged backend); launch a first window correctly; handle platform quit conventions.

Cluster: Electron as Chromium+Node fusion; the two process mental model; app lifecycle (ready/whenReady, activate); platform quit conventions; BrowserWindow + loadURL/loadFile; dev vs packaged.

Teaching.

Think of a restaurant: the dining room (Chromium/renderer) is what the customer sees, it renders HTML/CSS/JS, runs your UI framework, handles clicks. It has no key to the walk in freezer. The kitchen (Node.js/main) has the real machinery, filesystem, child processes, OS APIs. The two run in separate OS processes that do not share memory. A variable in one is invisible to the other; the only bridge is a deliberately narrow message passing channel (IPC, level 4). This split is not incidental, it is the foundation everything else is built on.

There is exactly one main process per running app, the Node.js entry point named by package.json's field. It has full access to fs, path, child process, plus Electron's main only APIs (app, BrowserWindow, ipcMain, Menu, Tray, dialog, shell). There can be many renderer processes, one per BrowserWindow. Each renderer is a full Chromium browser context with DOM, Fetch, Web Workers, but by default and by strong convention, no direct Node.js access.

The app object is main's lifecycle event emitter. Three events matter immediately, resolves once Chromium finishes initializing. You must never call before this resolves; doing so throws or crashes., fires when every window closes. Windows/Linux convention: quit here. macOS convention: stay alive (menu bar/dock persist) until the user explicitly quits (Cmd+Q). The idiomatic guard.
activate (macOS only), fires when the user clicks the dock icon with no windows open. You are responsible for re creating the window; Electron does not do this automatically.

BrowserWindow is the class you instantiate to create a native window; each instance spawns a renderer process. Load content with (local files, the normal production path) or (dev server convenience only). Prefer loadFile over manually building URLs, path separators differ across OSes and manual construction breaks silently on Windows.

Dev vs packaged: in dev your files sit on disk; in a packaged app (level 8) they're bundled into a read only archive that Electron reads transparently but cannot write into. This is why user data must always go through, never adjacent to the app bundle.

The mental shift to internalize now: the renderer is an untrusted UI layer, not your app's brain. It cannot touch the filesystem or open a dialog. Every confusing Electron bug traces back to either doing privileged work in the renderer, or trying to render UI from main.

Prove it: Build and run a minimal Electron app from scratch, a main.js creating a BrowserWindow that loads an HTML file, correctly handling quit on all windows closed on Windows/Linux while staying alive on macOS.

Level 2, Main vs Renderer: Who Owns What, and Why the Split Exists.

Capability: Articulate the division of labor without looking it up; identify which Electron API modules belong to which process; explain the cost of putting heavy work in the wrong process.

Cluster: Division of labor (main: windows, menus, filesystem, OS, app wide state; renderer: DOM, per window UI); one main, many renderers; why renderers are sandboxed/untrusted by default; the Electron API surface split; cost of blocking the wrong event loop.

Teaching.

The question to tattoo on your wrist for the rest of this course: "Which process owns this?" Ask it for every function, every npm module, every API call, it becomes instinctive fast.

Main owns: windows (BrowserWindow), native menus (Menu, MenuItem), the system tray (Tray), dialogs (dialog), the filesystem, OS APIs, app wide state, and the application lifecycle (app). Renderer owns: the DOM, per window UI state, user interaction. A partial API map: app, BrowserWindow, Menu, Tray, dialog, globalShortcut, ipcMain, protocol, session, powerMonitor, autoUpdater are main only; ipcRenderer, desktopCapturer are renderer only; clipboard, nativeImage, and a limited shell are available in both. Call a main only API from the renderer and you get a throw, silent no op, or an empty object depending on version and sandbox state.

Why untrusted by default: a renderer runs web content, the most hostile code execution surface on a modern computer. It may run third party scripts, fetch remote data, or display user supplied HTML. If it had direct Node access, one XSS flaw or one compromised npm dependency could and run arbitrary commands with the user's OS permissions, a browser tab with root. Electron's answer: the renderer asks, main decides. Privileged operations are explicitly delegated from main over a narrow IPC channel, validated on the main side.

State ownership: app wide state (a settings object, the current open file) belongs in main, dispatched to renderers via IPC. Per window UI state (which accordion is open, what's typed in a box) belongs in the renderer. Mixing these up is the source of bugs where two windows drift out of sync.

The cost of the wrong process: main runs a single threaded event loop that also processes IPC, OS signals, and lifecycle events. Heavy synchronous work there (fs.readFileSync on a big file, a CPU bound loop) freezes the entire app, every window. A renderer doing the same freezes only its own window. But push too much logic into the renderer instead, and you've grown the attack surface: a renderer doing filesystem work or spawning processes is a renderer worth attacking.

The disciplined workflow this level teaches (repeat for every feature): (1) write the feature as a one sentence user story; (2) break it into atomic steps; (3) assign each step to main or renderer using the ownership table above; (4) name the IPC crossing explicitly (channel name, request shape, response shape) before writing any wiring code; (5) stub both sides with TODOs, no real IPC yet; (6) review the stubs, flag any renderer file that imports dialog, app, fs, or similar.

Prove it: Take a feature spec ("open a file and show its contents") and produce a written responsibility map assigning each step to main or renderer, justifying the boundary, then stub both sides without wiring them together.

Level 3, The Preload Script and contextBridge: The Only Safe Door.

Capability: Write a preload script using contextBridge.exposeInMainWorld to publish a small, intentional window.api; explain why this replaced.

Cluster: Preload script (when it runs, what it can access); contextBridge.exposeInMainWorld as the controlled surface; designing a narrow window.api; the dangerous old pattern.

Teaching.

Picture a government building: a public lobby and a classified back office, physically separated. A clerk works a small teller window between them, you hand over a request, the clerk does privileged work out of sight, and returns only what you asked for. You never get a master key. The preload script is the clerk; contextBridge is the teller window's slot.

Three JS contexts exist simultaneously in a loaded page: main process context (full Node, never touches DOM), preload context (hybrid: runs before the page's own JS, has curated Node/Electron access plus contextBridge and ipcRenderer, and crucially runs before contextIsolation seals the world off), and renderer context (plain browser JS, no Node globals when /, today's defaults).

What contextIsolation does mechanically: the preload and the page share the same DOM but run in separate JS heaps/worlds (Chromium's "isolated world" mechanism, the same one Chrome extensions use), each with its own copy of built ins like Object and Array. The page cannot reach into preload's scope or corrupt shared prototypes to escalate privileges.

What does: it clones the object's shape across the isolation boundary and installs it as. Crucially it clones functions as safe call membrane wrappers, not references, the renderer gets a callable proxy that triggers preload side code, never the real closure. Non cloneable or privileged objects (like ipcRenderer itself) are rejected. Arguments/return values are structured cloned, only plain data crosses, no live Node objects, no prototype chain walking to escape.

Timing: preload runs after the renderer process spawns but before the page's HTML/JS loads, so by DOMContentLoaded, window.api already exists. The preload is the constructor of the API surface, not an ongoing participant.

The dangerous old pattern: before contextBridge, apps used, giving require/process/ dirname directly to renderer JS. Convenient, and catastrophic, any XSS or malicious third party script in that renderer instantly had full Node access to the OS. The preload+contextBridge pattern closes this entirely: the renderer has zero Node access, and the preload exposes only what you explicitly named.

Design discipline: write down the API shape before coding it, a flat list of named async functions, never a raw exposed ipcRenderer object (that hands out a master key to every channel) and never deep nesting (api.fs.read style, harder to audit). Keep the preload thin: it dispatches to ipcRenderer.invoke, it does not itself read files or do computation, that belongs in main. Validate every input in main handlers regardless, since a compromised renderer can call ipcRenderer.invoke with anything.

Prove it: Write a preload script exposing a deliberately minimal, typed window.api (e.g. a single readConfig) via contextBridge, and demonstrate the renderer cannot reach require, process, or ipcRenderer directly (check typeof of each in renderer DevTools, all should be undefined except window.api).

Level 4, IPC in Practice: invoke/handle, send/on, and Push from Main.

Capability: Implement all three IPC patterns; choose the right one per interaction; propagate errors cleanly; never expose ipcRenderer wholesale.

Cluster: ipcRenderer.invoke ⇄ ipcMain.handle (request/response); ipcRenderer.send ⇄ ipcMain.on (fire and forget); webContents.send (main becomes renderer push); channel naming/payload contracts; error propagation; wrapping every channel in a named preload function.

Teaching.

Picture a drive through: you speak an order and wait for food back, that's invoke/handle, request/response. A loudspeaker blasting "order 42 ready" to the whole lot, unrequested, that's webContents.send, main pushing to renderer. Shouting your order and driving off without waiting, that's send/on, fire and forget. The core skill: recognize which shape of conversation you're building and use only that shape.

Pattern 1, /: renderer gets back a Promise; main's handler return value (or resolved Promise) becomes that Promise's resolution. If the handler throws, the rejection propagates to the renderer, this is the single biggest reason to prefer invoke/handle for anything that can fail. Electron auto manages a unique reply channel per call, so concurrent invokes never cross wires. Only one handler per channel is allowed (ipcMain.handle twice on the same name throws, call removeHandler first to replace).

Pattern 2, /: no reply mechanism at all. Right for "log this," "preference changed," anything where the sender genuinely doesn't need to know the outcome. ipcMain.on is a persistent listener, call it twice and you get two listeners (a common duplicate handler bug); use ipcMain.once for one shot needs.

Pattern 3, /: the only direction that originates in main, push for progress updates, background sync, OS events. The renderer cannot initiate a push, only ask or listen. Cleanup matters here: an unremoved ipcRenderer.on listener across component remounts multiplies silently (memory leaks, duplicate handler firing), always return and call a cleanup function (ipcRenderer.removeListener).

The preload contract, reinforced: never expose raw ipcRenderer. Wrap each channel in a named function inside contextBridge.exposeInMainWorld. This means the renderer can't invent channel names, every IPC surface is documented in one file, and you can validate/sanitize in the preload before anything leaves the renderer world.

Serialization: IPC payloads use the structured clone algorithm (same one postMessage/IndexedDB use), primitives, plain objects, arrays, Date, Map, Set, ArrayBuffer survive; functions, DOM nodes, and class instance methods do not (they arrive stripped to plain objects). Error objects partially survive, message comes through but custom properties (like a code field) typically do not, so normalize errors explicitly, or return an explicit shape and pick one convention app wide.

Naming discipline: adopt channel names  from day one, and share them as constants imported by both main and preload, a typo becomes a module error instead of a silent no op miss.

Prove it: Implement a round trip: renderer calls becomes preload becomes ipcRenderer.invoke becomes ipcMain.handle returns a result; plus one main initiated push event the renderer subscribes to, with errors surfaced cleanly on both paths.

Level 5, The Security Baseline: contextIsolation, Sandbox, nodeIntegration, and CSP.

Capability: Treat contextIsolation/nodeIntegration/sandbox as load bearing, not cosmetic; write a restrictive CSP; lock down navigation and new window creation; validate every IPC handler.

Cluster: The non negotiable defaults and what each prevents; CSP; / setWindowOpenHandler; IPC input validation and least privilege.

Teaching.

Picture a bank branch: bulletproof teller glass (preload/contextBridge), a locked building admitting visitors only through the front door (contextIsolation/sandbox), a fire exit that must stay bolted (nodeIntegration), and a broken window an attacker could climb through (a weak CSP). This level makes every one of those properties an explicit, reviewable decision rather than an assumed default.: preload and page run in separate JS worlds sharing one DOM but with entirely separate heaps and built in prototypes (Object, Array, etc.). Without it, an XSS payload could do something like overwrite Object.prototype.toString to reach into preload's Node capable scope, with it, that's structurally impossible because the worlds don't share built ins.: the renderer's main world has no require/process/ dirname at all, it is just a browser. Setting it true makes any script running there (including third party libraries and any XSS) a full Node environment: the single most dangerous flag in Electron.: an OS level constraint (seccomp BPF on Linux, a Job Object on Windows, the macOS sandbox) that blocks the renderer process from making most syscalls directly, even if the JS inside asks, no direct file I/O, no raw sockets. With sandbox on, even the preload runs sandboxed and cannot directly; it's limited to ipcRenderer/contextBridge. If you're tempted to set just to get require working in preload, that's the wrong fix, move the Node work into a main process ipcMain.handle.

Content Security Policy (CSP): an HTTP header (or meta tag) constraining what sources the renderer's Chromium engine may load/execute. A strict local app baseline. Because you control both "server" and page in an Electron app, you can afford a policy far tighter than a public website could. Set it via rather than only a tag, the meta tag approach misses worker scripts and some resource types in older Chromium.

Navigation and new window locks: fires before a renderer initiated navigation and lets you anything off your allowlist, note it does not fire for main initiated loadURL calls (those are trusted, since you made them). intercepts / and lets you deny by default, optionally routing legitimate external links through shell.openExternal instead of ever opening a new Electron window. Without these guards, a compromised renderer could navigate to or open a URL and read the filesystem, even with nodeIntegration off, because pages skip the same origin restrictions pages get.

IPC input validation / zero trust renderer: every ipcMain.handle argument must be treated as hostile, a renderer (compromised or not) can send as a "filename," for prototype pollution, or a raw shell command string. The fix pattern: type check, then resolve the full path with path.resolve and assert it (the trailing separator matters, without it would false pass a check).

Prove it: Audit and harden the app from levels 1, 4: enforce contextIsolation/sandbox/no nodeIntegration, add a restrictive CSP, block unexpected navigation and new window requests, and add input validation to every ipcMain.handle so untrusted renderer input can't drive privileged actions.

Level 6, Filesystem and OS Integration: Dialogs, Paths, Shell, and Protocols.

Capability: Do real OS work from main, dialogs, userData paths, non blocking file I/O, validated shell calls, custom protocols, single instance locking.

Cluster: Native open/save dialogs; app.getPath and per app data directories; file I/O off the UI thread; shell.openExternal/shell.openPath with validation; deep links/custom protocols; single instance locking; cross platform path differences.

Teaching.

What separates a native desktop app from a browser tab pinned to the taskbar: it can pop a real Save dialog, write to, intercept a deep link, and prevent two copies of itself from fighting over the same file. All of this lives in main, the renderer asks (via IPC, as established), main (the "concierge" with the keys) does the OS work and reports back.

and showSaveDialog are async calls into the OS's native picker (NSOpenPanel on macOS, IFileOpenDialog on Windows, GTK/Qt on Linux). Open resolves to (plural, could be multi select); save resolves to (singular). Pass a BrowserWindow to make it modal, omitting it gives a floating dialog that lets the user interact with the window behind it, usually wrong. The filters option (, extensions without the dot) pre filters the picker.

is the only correct way to locate OS directories, never hardcode or. Key names: userData (per user, per app data, write config/DBs/cache here), documents, downloads, desktop, temp, exe, logs. userData's path derives from (read from package.json), if you rename the app after shipping, existing users' data lands in the old location, so pick the name you intend to keep.

File I/O: use in main inside async ipcMain.handle callbacks, errors bubble to the renderer as rejected promises automatically. Distinguish error codes: ENOENT (no such file) is often fine to swallow into null; EACCES/ENOSPC should surface to the user; everything else should be logged and re thrown. Remember to before writing into a subdirectory that might not exist yet.

hands a URL to the OS default handler (browser for, mail client for ); opens a file/folder in Finder/Explorer/Nautilus. Both are dangerous with unvalidated renderer controlled input, a renderer supplied string flowing unchecked into openExternal is effectively a one line exploit (arbitrary protocol/executable launch). Mandatory pattern: parse the URL, check its protocol against an allowlist (typically just, maybe ) in main, and only then call shell.openExternal. Never call shell APIs from the preload directly, route through IPC so validation happens in main.

Custom protocols / deep links: register a scheme like in two phases, must run before (registers with Chromium at startup); must run after whenReady (registers the Node side responder, receiving a Request and returning a Response). Deep links arrive differently per OS: macOS fires on the existing instance; Windows/Linux relaunch the app with the URL as a command line argument, requiring handling.

Single instance locking: returns true if this is the primary instance; if false, immediately. The primary instance receives with the second launch's command line args, use this to focus the existing window and extract any deep link URL from commandLine. Custom protocols and single instance locking are a mandatory pair on Windows/Linux, without the lock, a deep link click can spawn a second window that both mishandle the link.

Cross platform discipline: always use path.join/path.dirname/path.resolve rather than string splitting on, Windows uses. Never assume macOS conventions apply everywhere.

Prove it: Build a working open edit save flow: a native file open dialog in main, file read/write against the proper userData location, an "open in browser" link routed safely through shell.openExternal, and registration of a custom protocol with single instance handling.

Level 7, Native UI Surfaces: Application Menus, Context Menus, Tray, and Notifications.

Capability: Build a platform aware application menu, right click context menus, a persistent tray icon, and click to focus notifications, all wired to real app behavior over IPC.

Cluster: Menu/application menu with roles and accelerators; context menus (renderer triggered, main built); Tray lifecycle; native Notification; macOS Dock vs Windows taskbar conventions.

Teaching.

The gap between "a website pinned to the taskbar" and "an app built for the desktop" is exactly this level's content: a menu bar that belongs to the OS, a right click menu that knows what you clicked, a tray icon that survives window close, notifications that feel native. The governing rule, extending the process split you already know: menus and tray live in main; the renderer only triggers them via IPC. Main builds the Menu, calls, and handles the result, the renderer is a waiter, never touching the stove.

Menu and templates: build via, where each item is a MenuItemConstructorOptions (label, role, accelerator, click, submenu). Two distinct uses: application menu via (the persistent bar, system menu bar on macOS, in window on Windows/Linux), and context menu via (a floating popup, usually cursor positioned automatically).

Roles: assigning /// etc. delegates to Electron's native, platform correct implementation, correct localized label, correct accelerator per OS, correct behavior, with zero click handler code from you. This is the idiomatic default; write custom click handlers only for app specific actions.

Accelerators: custom items use strings like, Electron maps CmdOrCtrl to Cmd on macOS and Ctrl on Windows/Linux. These fire globally within the focused app (even without a specific window focused), which is why they're handled in main rather than a renderer addEventListener.

The macOS app menu convention: on macOS, the first template entry must be the app name menu (label: app.name) containing at minimum about/services/hide/hideOthers/unhide/quit roles, skip this and macOS silently swallows your first menu's label into the app name anyway, and users lose the standard quit/hide/services items. The canonical pattern conditionally spreads this in. Windows/Linux have no such structural requirement.

Context menus, the IPC handshake: the renderer cannot call directly (no access to main's Menu class). Flow: renderer listens for contextmenu DOM events, calls (or the browser's own menu appears on top), sends IPC with identifying context (row id, file path); main builds a template with real click handlers and calls.

Tray: creates a system tray icon (Windows/Linux) or menu bar icon (macOS calls this "menu extras," not "tray"). On macOS use a monochrome, transparent background "template" image (filename containing Template) so it auto adapts to light/dark mode; on Windows use. Critical bug class: the Tray instance must be held in a module level variable, never a local one inside a function, a local reference gets garbage collected and the icon vanishes seconds after appearing (the "ghost tray" bug). Windows convention: single click shows/hides the window. macOS convention: click opens the context menu.

Notifications: then; attach to bring the app forward on click. Platform caveats to verify against current docs: macOS requires signing (or dev mode) and respects Do Not Disturb; Windows requires an AppUserModelId registered correctly by your installer (handled by in practice, dev mode notifications work but can silently fail after packaging if this isn't wired); Linux depends on a running notification daemon (libnotify).

Tray app lifecycle pattern: override to not quit on Windows/Linux (stay in tray); override the window's close event to + instead of destroying it, gated by a custom app.isQuitting flag set in so the tray's real "Quit" item can still fully exit.

Prove it: Add a platform correct application menu (working accelerators and roles), a right click context menu, a tray icon with show/quit actions, and a native notification whose click focuses the window, all wired to real app actions over IPC.

Level 8, Packaging and Distribution: electron builder, Installers, and Signing.

Capability: Configure to produce a signed, per platform installer from a clean checkout; verify it launches outside the dev environment.

Cluster: pipeline; asar archive; native dependency rebuilds; code signing and notarization as mandatory gates; build config/metadata; reproducible builds. (Verify exact tool versions, certificate requirements, and store rules in current docs, they shift frequently.)

Teaching.

is eating the cake at home. Packaging is boxing it. Signing/notarization is the food safety inspection. The installer is the shipping container. Skip a step and something breaks: unsigned macOS apps get quarantined by Gatekeeper; unsigned Windows apps trigger a full screen SmartScreen warning most users won't click through; unpackaged source ships slowly and leaks implementation detail.

What actually does, in sequence: installs production only deps and rebuilds native addons for the target platform/arch; packs source into a single archive; copies Electron's pre built Chromium+Node binary into the output; signs the binary and bundled helpers (macOS/Windows); wraps everything in a platform installer (+ for macOS, NSIS for Windows, // for Linux); notarizes (macOS only, as a separate async upload to Apple step). Config lives under a key in package.json or a standalone.

The asar archive, the single most common packaging bug: is a flat, read only virtual filesystem Electron's fs reads transparently. But native addons, files a child process must exec directly, and anything the app needs to write at runtime cannot live inside it, they must be excluded via the asarUnpack config key, landing in a sibling directory. A path that resolves inside the asar will fail when handed to a native API expecting a real filesystem path, for those, use extraResources and process.resourcesPath instead.

Native dependency rebuilds: a native addon (sqlite3, sharp, etc.) compiled during targets your dev machine's Node ABI, Electron embeds a different Node version, so the addon must be recompiled against Electron's headers. (invoked automatically by when configured) does this, but requires the platform's native toolchain present (Xcode, Visual Studio Build Tools, build essential).

Code signing, why the OS enforces it: macOS Gatekeeper blocks apps not signed with an Apple Developer ID Application certificate (paid Apple Developer Program membership required); on Apple Silicon unsigned apps may simply refuse to run. Notarization is a further requirement, you submit the signed app to Apple's servers, they scan for malware, and return a ticket you staple to the for offline verification. Windows SmartScreen shows a persistent warning for unsigned s until enough users build reputation with an identical signed binary, an EV (Extended Validation) certificate skips this reputation building period; OV certificates don't. Linux doesn't enforce signing at the OS level the same way, though package repositories sign their own metadata.

Key config fields, gotten right once: appId (reverse domain, e.g. com.yourcompany.myapp) is baked into OS identity and the auto updater's notion of "same app", never change it after shipping, or updates and identity break. productName is cosmetic and safe to change. files should be an explicit, deliberate glob list (a careless balloons the installer with dev caches and test fixtures). asarUnpack must list every native module directory. makes an unsigned build fail loudly instead of silently shipping unsigned.

Verifying the installed app: never test by double clicking the built from inside your project directory (it can still see your local node modules). Install from the actual // to its real OS location and launch from there, this is the only way to catch asar path bugs, missing asarUnpack entries, or files excluded from the files glob.

Prove it: Configure to produce a signed installer for at least one platform from a clean checkout, correct app id and metadata, asar packaging, and a documented signing step, and verify the installed app launches outside the dev environment.

Level 9, Auto Update: Channels, Staged Rollouts, and Safe Upgrade UX.

Capability: Wire end to end auto update: publish an artifact+feed, detect and download updates, surface a safe restart prompt, verify a real version upgrade with signature verification intact.

Cluster: The check becomes download becomes apply loop via autoUpdater/; hosting update artifacts/metadata; code signing as an update integrity prerequisite; release channels and staged/percentage rollouts; user facing update UX and rollback story; platform caveats. (Verify feed formats and event names against current docs, they shift across versions.)

Teaching.

Think of firmware on a smart thermostat you can never physically touch again: it periodically asks a known URL "anything newer than me?", downloads a signed update in the background, and swaps it in on next reboot, the homeowner never sees an installer. Electron auto update is exactly that loop, with three beats: check (poll a feed URL), download (background, invisible, while the user keeps working), apply (at a moment the app chooses, usually a user confirmed restart).

Two layers: Electron ships a built in autoUpdater wrapping native Squirrel on macOS/Windows (no useful Linux support). In practice almost nobody uses it directly, production apps use, the ecosystem library that wraps the native modules, adds its own cross platform download engine, adds Linux support, and implements staged rollouts and a richer event API.

The feed: a structured file (latest.yml for the generic provider, with per platform variants like ) containing the version string, installer filename, file size, a SHA 512 hash of the installer (verifies integrity), and, only if you code sign, a cryptographic signature of the YAML itself (verifies authenticity). The integrity chain: your private key signs the YAML becomes the YAML declares the installer's hash becomes the running app verifies both before applying. This is why signing is not optional for auto update, without it, anyone who can intercept the feed response or write to your bucket can push arbitrary code to every installed user.

Providers: GitHub Releases (simplest, creates the release and constructs the feed URL automatically), generic S3/CDN (you own the bucket and CDN, common for commercial apps), or third party update servers (Keygen, Nuts, Hazel) adding auth/analytics/rollout logic.

Main process lifecycle, entirely in main (never import in preload/renderer, expose events through IPC like every other privileged capability): becomes feed fetched becomes (with an UpdateInfo) if newer becomes silent background download with periodic becomes once hash verified (nothing installed yet, it's staged) becomes your code calls (ideally only after explicit user confirmation) becomes app quits, installer runs, relaunches at the new version. and error cover the other outcomes, always attach an error listener or an unhandled rejection can crash main.

Delta (differential) updates: can publish a binary diff alongside the full installer so users download only changed blocks instead of the whole 100MB+ artifact, automatic once blockmap files are present, full installer as fallback.

Channels: named release streams (latest/stable, beta, alpha), each with its own feed file. The installed app sets (persisted to a user data preference) to opt into early releases.

Staged/percentage rollouts: a stagingPercentage field in the feed YAML. generates (and persists) a stable per installation random number and only treats the update as "available" if that number falls under the percentage, everyone else sees as if the version doesn't exist. Widen the rollout over time by raising the percentage; never lower it ("rollback via percentage" causes version confusion, publish a new fixed version at a low percentage instead if a bad release must be pulled). This is client side randomization, not server side per user targeting.

Rollback: has no built in rollback mechanism. Design the story ahead of time, keep prior release artifacts on your CDN, maintain a swap in rollback.yml, test the rollback path the same way you test the upgrade path.

Platform caveats: development builds no op update checks by default, use plus a local to test pre packaging. Linux has no Squirrel equivalent silent install; AppImage targets can be overwritten in place, but / installs must defer to the system package manager, don't promise seamless auto update to those users.

Prove it: Wire end to end auto update into the signed app from level 8: publish an update artifact and metadata to a feed, have the app detect and download it, surface a "restart to update" prompt, and verify a real version upgrade, with signature verification intact.

Level 10, Architect Level: Performance, Memory, and the Security Threat Model.

Capability: Treat the multi process app as one system: measure and optimize startup/memory, offload heavy work, and hold the full renderer as adversary threat model, then write the trade offs down.

Cluster: Startup time and lazy loading; per renderer memory cost; utility processes and worker threads; profiling both process types; the full threat model (renderer compromise, trust boundaries, supply chain risk, remote content danger, least privilege); documented architecture decisions.

Teaching.

Rungs 1, 9 taught you to wire the rooms of a building, a public lobby, a clerk's window, a secure back office. This level teaches you to read the blueprint as an architect: where are the doors, how much weight can each floor hold, what gets sealed off if the lobby is compromised, and, separately but just as importantly, how do you keep the building from grinding to a halt every time someone walks in?

The process topology as instrument, not accident: main owns the single event loop driving every window, every IPC handler, every OS call, if it blocks even tens of milliseconds, everything stutters and IPC queues up behind the block. Renderers are sandboxed Chromium processes, untrusted by design; with contextIsolation+no nodeIntegration (level 5), a compromised one can only call what the preload explicitly exposed. Utility processes (the UtilityProcess API, formerly raw child process.fork) run Node with no window/renderer attached, the right home for CPU bound or long running work, keeping main free for IPC/OS events. Worker threads (worker threads, inside main) give parallelism without a process boundary, sharing memory via SharedArrayBuffer/Atomics, cheaper than a utility process but needs careful synchronization; use for CPU bound work that doesn't need full isolation.

Trust boundaries, drawn explicitly: renderer (untrusted input) becomes preload/contextBridge (the sanctioned bridge, its exposed surface is your blast radius) becomes IPC channel (serialized, must be validated) becomes main handlers (privileged, validates again) becomes OS/filesystem/network. Every ipcMain.handle must treat its arguments as hostile regardless of how careful the contextBridge design was, a handler accepting and reading it is a vulnerability independent of anything upstream.

Startup time, phase by phase: process launch (fixed OS cost) becomes app initialization (your whenReady code, every synchronous require here is charged to startup) becomes window creation (a larger preload script slows this) becomes first paint (Chromium parses/loads/renders). The most common regression: expensive work (file reads, DB queries, network calls) inside whenReady before the window is shown. Fix: show a window (even a loading state) immediately, defer heavy init to after first paint.

Memory, the per renderer cost: each renderer is a full Chromium process carrying its own V8 heap and Blink engine, tens of MB of baseline RSS before your app code even loads. Window count is therefore directly proportional to memory floor; multi window and hidden background window apps pay this tax per window (a deliberate trade off to record, not a bug). A classic main process leak: holding a live reference to a BrowserWindow after it closes, Electron cannot GC the underlying renderer while main holds the reference. Always null out window references in the closed handler.

Profiling in practice: timestamp main.js's first line, log deltas at whenReady and for a startup baseline; launch with / and record a CPU flame chart via to spot blocking synchronous calls (fs.readFileSync, large JSON.parse, crypto ops) in the startup path; move the heaviest one to a worker, re measure, main thread startup should drop by roughly the moved task's duration (total wall clock to "data ready" may be flat or even slightly longer due to spawn overhead, but main stays responsive throughout). Measure memory with (main) and platform tools (Instruments on macOS, Task Manager on Windows) per process.

The threat model, concretely: enumerate every trust boundary (the full contextBridge surface, every IPC handler, any webview/BrowserView loading remote content, any remote loadURL). For each, ask: who controls the input, and what's the worst the handler can do with it? Walk the renderer compromise blast radius, assume the attacker fully controls renderer JS (supply chain or XSS) and enumerate every exposed contextBridge method's worst case: an unvalidated is a full disk read primitive; an unvalidated can be a remote code execution primitive. Re verify the security baseline checklist from level 5 (contextIsolation, sandbox, CSP present, no re enabled enableRemoteModule). Count dependencies, every one is supply chain surface; a compromised dependency's code runs with the same access as your own.

Deliberate trade offs, written down: window strategy (single window vs multiple, each renderer's RSS cost), where heavy work lives (utility process vs main thread, spawn overhead vs event loop responsiveness; don't spawn a process for a 5ms task, spawn overhead often costs more than it saves), and exactly what the contextBridge exposes. The discipline: an Architecture Decision Record (ADR), decision, alternative considered, reason, for each. The preload surface especially is effectively permanent once a renderer session has loaded it; design it once, conservatively, and audit it periodically rather than continuously "just adding one more method."

Prove it: Produce an architecture review of the app built across levels 1, 9: a written threat model identifying trust boundaries and the renderer compromise blast radius, plus a measured performance pass (startup and memory before/after moving a heavy task off the main process) with the trade offs documented.

Glossary.

accelerator, A keyboard shortcut string on a MenuItem (e.g. ); Electron maps it to the correct native combo per OS.

activate event, macOS only app event when the dock icon is clicked with no open windows; convention is to re create the main window.

app (module), The main process object controlling lifecycle, paths, single instance locking; emits ready, quit.

app lifecycle, launch becomes ready becomes running becomes all windows closed becomes (macOS background) becomes becomes quit.

app.getPath(name), Returns OS correct absolute paths for semantic locations (userData, temp, downloads, etc.).

app.requestSingleInstanceLock, Acquires a system lock so only one app instance runs; losers should quit; the winner gets.

architecture decision record (ADR), Short doc capturing a design choice, context, and alternatives considered.

asar archive, Electron's concatenated single file archive format for bundling source; transparent to most APIs but native addons/writable files must live outside it (app.asar.unpacked).

autoUpdater, Electron's built in update module wrapping Squirrel (macOS/Windows only); most projects use instead.

before quit event, Fires before windows are destroyed on quit; cancellable with.

BrowserWindow, The class creating a native window; each instance hosts a renderer process.

channel contract, The agreed name/argument shape/return shape for an IPC channel; treat as a versioned API boundary.

child process, A process spawned via Node's child process; no Electron API access. Prefer UtilityProcess for Electron aware workers.

chromium, The embedded browser engine providing the renderer layer (HTML/CSS/V8/GPU compositing); each Electron release pins a specific version.

code signing, Cryptographically signing the binary so the OS can verify it wasn't tampered with; prerequisite for macOS notarization and avoiding Windows SmartScreen warnings.

Content Security Policy (CSP), Header/meta tag restricting what a page may load/execute; primary XSS defense.

context menu, A native popup built via Menu.buildFromTemplate and shown with, typically triggered by a renderer contextmenu event over IPC.

contextBridge, Preload only API whose exposeInMainWorld safely publishes a serialized, function wrapped surface into the renderer.

contextIsolation, webPreferences flag isolating preload and page JS worlds; must stay true.

crash reporter, Electron's built in minidump capture/submission mechanism for main and renderer crashes.

custom protocol, A registered URL scheme  letting main intercept navigation and serve content; used for asset serving and deep links.

deep linking, An OS level URI launching/focusing the app with parameters; needs custom protocol registration + / handling.

Dock (macOS), The macOS launcher bar; app.dock controls badges, bounce, dock menu.

electron builder, Third party packaging/signing/notarization/installer tool; ships.

electron updater, The cross platform auto update library from the electron builder ecosystem; reads a versioned feed, verifies signatures, supports staged rollout.

exposeInMainWorld(apiKey, api), The contextBridge method attaching api to in the renderer; preload only.

frameless window, window hiding native chrome; requires manual drag regions and window controls.

GPU process, A separate Chromium process for hardware accelerated rendering, isolated from the rest of the app.

handle (ipcMain.handle), Main side async handler registration for ipcRenderer.invoke calls; the recommended request/response pattern.

installer target, The final distributable artifact (NSIS, DMG, AppImage, Snap, etc.).

invoke (ipcRenderer.invoke), Renderer call returning a Promise resolved by the matching ipcMain.handle.

IPC (Inter Process Communication), The mechanism (ipcMain/ipcRenderer) by which main and renderer exchange messages, the only way a renderer can trigger privileged work.

ipcMain / ipcRenderer, Main side and renderer side IPC endpoints; ipcRenderer must be wrapped by contextBridge, never exposed raw.

least privilege, Give each process only the permissions it actually needs; limits renderer compromise blast radius.

main process, The single privileged Node.js entry point process; owns windows, lifecycle, and all privileged APIs.

main to renderer push, webContents.send / ipcRenderer.on, main proactively messaging a renderer.

memory footprint, Total RAM across all processes; reduced via lazy loading windows, offloading to utility processes, auditing renderer leaks.

Menu, The class representing a native application or context menu, built from templates.

menu roles, Predefined strings (, etc.) giving native, localized, platform correct behavior with zero custom code.

messagePort / MessageChannel, Direct low overhead channels between arbitrary contexts, bypassing main for high throughput data.

native dependency rebuild, Recompiling native addons against Electron's Node ABI (via ); forgetting it causes NODE MODULE VERSION mismatches.

native dialog, dialog.showOpenDialog/showSaveDialog/showMessageBox/showErrorBox, OS native pickers.

native Notification, electron.Notification, wrapping the OS notification center; supports click to focus.

nodeIntegration, webPreferences flag giving renderer scripts direct Node access when true; must stay false for any window loading remote/untrusted content.

notarization, Apple's post signing malware scan + ticket stapling requirement for macOS distribution.

preload script, The script specified via webPreferences.preload that runs before page JS with controlled Node/Electron access; the sole legitimate bridge builder.

profiling, Measuring CPU/memory usage; renderer via Chromium DevTools, main via Node profiling tools or the V8 inspector.

ready event, Fires when Electron finishes initializing and windows can safely be created.

release channel, A named update stream (stable/beta/canary), each with its own feed file.

remote content, HTML/JS loaded from an external URL rather than bundled; a significant security boundary, never pair with nodeIntegration or disabled contextIsolation.

remote module (removed Electron v14+), Formerly let renderers synchronously require main process objects; replaced by IPC + contextBridge.

renderer compromise, The threat scenario where attacker code runs in a renderer (XSS or supply chain); its impact is bounded by exactly what the preload exposed.

renderer process, A Chromium based process rendering one BrowserWindow's web content; no direct Node access by default.

restart to update, The UX pattern of staging an update and applying it on next launch or explicit restart, never hot patching a running binary.

rollback, Reverting to a previous working version after a bad update; support varies by platform, staged rollouts are the more reliable mitigation.

sandbox, Chromium level OS process isolation  blocking direct filesystem/syscall access even if renderer JS is compromised; contextBridge remains the sole communication path.

send/on (ipcRenderer.send / ipcMain.on), Fire and forget IPC with no reply mechanism.

setWindowOpenHandler, Intercepts /new window navigations; the modern replacement for the old event.

shell.openExternal(url), Opens a URL/path in the user's default app; must only be called with validated, allowlisted input.

single instance lock, Ensures only one app copy runs, via and the event.

startup performance, Time from launch to a usable first window; mitigated via lazy loading, deferred init, minimal preload, V8 snapshots.

supply chain risk, Threat from a compromised npm dependency running with the app's full filesystem/network access.

taskbar (Windows), Windows' Dock equivalent; supports progress bars, thumbnail toolbars, jump lists, overlay icons.

threat model, A structured analysis of attackers, goals, and exposed components, driving contextIsolation/CSP/signing/update verification decisions.

Tray, A system tray/menu bar icon class; must be held at module scope to avoid garbage collection.

trust boundary, The line between trusted (main, preload) and untrusted (renderer page content) code; contextBridge enforces it.

update feed, A server hosted manifest (YAML/JSON) describing the latest release: version, URL, hash, signature.

userData directory, The OS specific per app data directory from; never store user data in the install directory.

utility process, A UtilityProcess API Node child process with no window/renderer, ideal for CPU intensive or isolatable work.

V8 (JavaScript engine), The shared JS engine in both Node.js and Chromium/Electron.

webContents, The object representing a BrowserWindow's loaded page; provides navigation, DevTools, IPC send, and event interception (, etc.).

WebContentsView, The current API for embedding composable web content in a BaseWindow, superseding BrowserView.

will navigate event, Fires before a renderer initiated navigation; cancellable via. Does not fire for main initiated loadURL.

window all closed event, Fires when all windows close; conventionally quits on non macOS, stays alive on macOS.

worker threads, Node's worker threads module for shared memory parallelism inside main or a utility process, without full process spawn overhead.

zero trust renderer, The stance that every IPC message from every renderer is untrusted input regardless of origin, the practical application of the renderer compromise threat model.

Verify all API names, option keys, and event names against the current Electron documentation, APIs evolve across major versions.


Part 5. What Electron Is And The Two Process Model.

What Electron Actually Is: Chromium + Node, and the Two Process Mental Model.
Two runtimes, one app: Electron bundles a full browser engine and a full Node.js runtime, and they run in separate processes that can never directly touch each other.

Tier: Beginner Lesson handle: Build and run a minimal Electron app from scratch, a main.js that creates a BrowserWindow loading an HTML file, and correctly handle quit on all windows closed on Windows/Linux while keeping the app alive on macOS.

Intuition.

Imagine you are building a restaurant. You need two completely separate teams who never swap jobs:
The dining room is what customers see, tables, menus, lights, music. It looks beautiful but it has no access to the kitchen's gas line, the walk in refrigerator, or the cash register software.
The kitchen runs the real machinery, ovens, cold storage, the POS system, the delivery door. Staff back here have keys the dining room staff never get.

Electron's architecture is exactly this split. Chromium is your dining room, it renders HTML, CSS, and JavaScript, runs your React or vanilla UI, and handles everything the user sees and clicks. Node.js is your kitchen, it can read and write files, spawn child processes, open TCP sockets, query the operating system, and do everything a privileged backend can do.

Here is the critical insight the rest of this entire guide depends on: these two environments run in separate OS processes. They do not share memory. A variable you declare in your UI code is completely invisible to the Node.js side, and vice versa. The only way they can communicate is through a carefully controlled message passing channel, and that channel exists precisely so neither side can accidentally (or maliciously) break into the other.

If you have ever built a web app, you already know the dining room half. The Node.js half is the part that makes this a desktop app rather than a website.

What's Actually Happening.

The two processes.

When you launch an Electron app, the operating system starts (at minimum) two distinct processes:

The main process is a standard Node.js environment. It is the entry point your package.json's field points to, typically main.js. This process:
Has full access to the Node.js standard library (fs, path, net, child process, everything).
Has access to Electron's main process APIs (app, BrowserWindow, ipcMain, Menu, Tray, dialog, shell, and more).
Is responsible for creating and managing windows.
Is the only process that can perform privileged OS operations.
There is exactly one main process per running app instance.

The renderer process is a Chromium browser context. It runs inside a BrowserWindow. This process:
Runs HTML + CSS + JavaScript exactly like a browser tab does.
Has access to the full web platform (DOM, Fetch, Web Workers, Canvas, WebGL, etc.).
Has access to a limited set of Electron renderer process APIs (ipcRenderer, and some others).
By default and by strong convention, it does not have direct access to Node.js APIs, that access is deliberately withheld for security reasons you will study in depth in rung 5.
There can be many renderer processes, one per BrowserWindow, plus any additional hidden windows or BrowserViews your app creates.

Under the hood, Electron is essentially the Chromium multi process architecture (which already separates browser process from renderer processes) fused with Node.js. The Chromium "browser process" role is taken over by Electron's main process, which also gains Node.js capabilities.

The app lifecycle.

The app object (imported from electron in the main process) is an event emitter that fires events as the application moves through its lifecycle. The three you must internalize for this lesson are:

(or the equivalent app event) fires once Chromium's initialization is complete and it is safe to create windows. You must not call before this, doing so will throw. In modern Electron, returns a Promise, making it clean to use with or.

app fires when every open window has been closed. On Windows and Linux, the conventional behavior is to quit the app here. On macOS, apps conventionally stay alive even with no open windows (the menu bar and dock icon remain), the user quits explicitly via Cmd+Q or the application menu. The standard handling pattern checks process.platform to implement this convention:

app fires on macOS when the user clicks the dock icon and no windows are currently open. The convention is to re create the main window at this point. This event does not fire on Windows or Linux.

The platform dependent quit decision that the and activate handlers implement together.

BrowserWindow.

BrowserWindow is the class you instantiate to create a native OS window containing a Chromium renderer. Every window you create spawns a new renderer process (or reuses one in some configurations, but treat it as one process per window). The constructor accepts an options object that controls:
Physical dimensions and whether they are resizable.
Whether the native title bar is shown or hidden (for custom chrome).
Security options like contextIsolation and sandbox (covered in depth in rung 5, for now, know they exist and should never be carelessly disabled).
A webPreferences.preload path pointing to a script that runs in a special middle ground context before the renderer's page loads (covered in depth in rung 3).

After creating a BrowserWindow, you load content into it with one of two methods, loads a local HTML file relative to the project root. This is what you use in development and in a packaged app for static UI., loads a URL, used in development when you have a dev server (Vite, webpack dev server, etc.) serving your renderer code with hot reload.

In a packaged/production app, you always serve files locally. The dev server pattern is purely a development convenience.

Dev vs packaged.

In development, your source files live in a directory on disk and Electron loads them directly with loadFile or via a local dev server with loadURL. When you package the app for distribution (covered in rung 8), Electron Builder or Forge bundles your files into an archive, a read only virtual filesystem that Electron knows how to read. The paths your app uses internally still work because Electron maps the paths transparently, but you cannot write into it at runtime. This is why user data (config files, downloads, caches) must always go in or other OS appropriate locations, never adjacent to the app bundle.

The Workflow (copy this).

This is the exact sequence to get a window on screen from nothing. Do this now, in a real terminal.

1. Create a new directory and enter it.

2. Initialize a Node.js project.

This creates package.json. The flag accepts all defaults.

3. Install Electron as a dev dependency.

Electron is large (it bundles Chromium). The install will take a minute. This is normal. Always install as devDependency, Electron itself is never shipped in a production Node module; it becomes the container for your packaged app.

4. Set the field in package.json.

Open package.json and make sure the field points to your entry file:

The start script tells Electron to look in the current directory for the field and run that file.

5. Create main.js.

See the "Produce the artifact" section below for the full file.

6. Create index.html.

See the "Produce the artifact" section below for the full file.

7. Run the app.

A native OS window should appear showing your HTML content.

8. Verify platform quit behavior.
On Windows or Linux: close the window. The process should exit.
On macOS: close the window. The app should remain in the dock. Click the dock icon. The window should reappear. Then use Cmd+Q to fully quit.

Produce the Artifact.

main.js.

index.html.

What you should see.

A native OS window, 800 no 600, with a dark background and two lines of text. There is no console output in your terminal beyond Electron's startup messages. The window has the native title bar with "Hello Electron" as the title (pulled from the tag). On macOS, the traffic light buttons appear in the top left. On Windows, the minimize/maximize/close buttons appear in the top right.

The file layout at this point.

This is the entire skeleton. Every Electron app, no matter how complex, traces back to this structure. More complex apps add a preload.js, a directory for renderer JavaScript, and a build system, but the fundamental shape does not change.

Pitfalls.

Pitfall 1: Calling before.

Symptom: or a crash on launch, or a cryptic error.

Why: Chromium's initialization is asynchronous. BrowserWindow requires a fully initialized GPU/display context that is not ready until the event fires.

Fix: Always create windows inside or inside a handler for the event. Never call at module top level.

Pitfall 2: Not handling on macOS.

Symptom: On macOS, closing the window quits the app entirely, which feels wrong to Mac users and fails the macOS Human Interface Guidelines.

Why: If you omit the handler (or omit the check), runs on all platforms when the last window closes. On Mac, that kills the process even though the app should stay alive.

Fix: Always guard with in that handler.

Pitfall 3: Not handling activate on macOS.

Symptom: The app stays in the dock after the window is closed (correct), but clicking the dock icon does nothing (incorrect).

Why: The event fires when the dock icon is clicked and there are no open windows, but it is your responsibility to create a new window. Electron does not do this automatically.

Fix: Add the listener that checks and calls createWindow if so.

Pitfall 4: Using loadURL with a path constructed manually.

Symptom: Works on one OS but breaks on another, or works in dev but breaks in packaged builds due to path separators.

Why: On Windows, produces backslashes, and URLs require forward slashes. Manual string construction is fragile.

Fix: Use for local files. Electron handles the path to URL conversion correctly on all platforms. Reserve loadURL for actual HTTP URLs (dev servers).

Pitfall 5: Expecting to work in the renderer.

Symptom: in the renderer's DevTools console.

Why: The renderer process is a browser context. Browsers do not have require. Even though Node.js is part of Electron, the renderer deliberately does not expose it by default (and you should not enable it, rung 5 explains why this is a security requirement, not just a style choice).

Fix: Accept that the renderer is a browser. Do not try to require anything there. In rung 3, you will learn the correct and secure way to expose specific Node capabilities to the renderer via a preload script and contextBridge.

Pitfall 6: Hardcoding dirname assumptions that break in packaged apps.

Symptom: App works in development  but crashes after packaging because loadFile cannot find the HTML file.

Why: In development, dirname is your project root. In a packaged, paths are different. Electron's loadFile is smart about this when given a relative path, but if you manually build a path like, you may land outside the.

Fix: For now, keep your HTML file at the project root alongside main.js and use. When your project grows (rung 8 covers packaging), use consistently, and test a packaged build before shipping.

Pitfall 7: Ignoring the Content Security Policy warning in DevTools.

Symptom: Electron's DevTools console warns.

Why: Without a CSP header, a renderer that loads remote content could execute injected scripts, a serious attack vector. Electron surfaces this as a dev warning.

Fix: Add a tag to your HTML as shown in the artifact above. Start with (allows only same origin resources) and relax it deliberately when you need to load external fonts, images, or scripts. Rung 5 covers CSP in detail.

Terms Used.

Main process
The single Node.js process that is the entry point for an Electron app. It has full Node.js and OS access, is responsible for managing windows, and runs the app, BrowserWindow, ipcMain, and other main process Electron APIs.

Renderer process
A Chromium browser context associated with one BrowserWindow. It renders HTML/CSS/JS like a browser tab and has no direct access to Node.js or the OS by default. Multiple renderer processes can exist simultaneously, one per window.

app
The global Electron object (main process only) that represents the application lifecycle. It is an event emitter; the events /whenReady, and are the core lifecycle hooks.

A method on app that returns a Promise resolving once Electron has fully initialized (equivalent to listening for the event). You must wait for this before creating any BrowserWindow.

BrowserWindow
The class used in the main process to create and control a native OS window containing a Chromium renderer. Each instance spawns a renderer process.

A BrowserWindow method that loads a local HTML file into the window. Handles OS path differences automatically. Preferred over manual URL construction.

A BrowserWindow method that loads a URL into the window. Used in development with local dev servers; in production, prefer loadFile.

webPreferences
An options object passed to BrowserWindow that controls the security and capability settings of the renderer process. Key properties include contextIsolation, sandbox, and preload.

contextIsolation
A webPreferences flag (default true in modern Electron) that isolates the preload script's context from the renderer page's context. Never disable this. Covered in depth in rungs 3 and 5.

process.platform
A Node.js global string that identifies the host operating system: for macOS, for Windows (regardless of 32/64 bit), for Linux. Used to apply platform specific behavior.

An archive format used by Electron's packaging tools to bundle app source files into a single read only file for distribution. Electron reads it transparently using a virtual filesystem layer. Covered in depth in rung 8.

A main process method that returns the OS appropriate directory for storing user specific app data (settings, caches, databases). Always write user data here, never into the app bundle.

Content Security Policy (CSP)
An HTTP header (or equivalent tag) that restricts what resources a web page can load and execute. Essential for preventing script injection attacks in Electron's renderer. Covered in depth in rung 5.

Going Deeper.

The mental shift to make right now.

Before you move on, sit with this sentence until it is obvious: the renderer is an untrusted UI layer. It is not your app's brain. It cannot access the filesystem. It cannot open a dialog. It cannot read environment variables. It renders pixels and responds to user input, that is all. The main process is your app's brain.

Every Electron bug that seems mysterious usually traces back to one of two root mistakes: either someone tried to do privileged work in the renderer, or someone tried to render UI from the main process. Keep the two sides clean.

What to study next.

Rung 2, Main vs Renderer: Who Owns What, and Why the Split Exists takes the mental model you built here and makes it precise and actionable. You will map every major Electron API to the process that owns it, learn why the split is an architectural requirement and not an arbitrary limitation, and practice making the reflexive judgment: "which process does this belong in?", the judgment that will save you hours of confusion on every feature you build from this point forward.

The bridge: now that you have a window on screen and understand the two process model abstractly, you are ready to zoom in and understand the boundary in detail, who owns what, what happens if you try to cross it naively, and how the mental habit of asking "main or renderer?" before writing any line of Electron code makes everything click into place.


Part 6. Main Vs Renderer Responsibilities.

Main vs Renderer: Who Owns What, and Why the Split Exists.
Ask "which process owns this?" before writing a single line: the architectural split is not a convention, it is the load bearing wall every Electron app is built on.

Tier: Beginner Lesson handle: Take a feature spec (e.g., "open a file and show its contents") and produce a written responsibility map assigning each step to main or renderer, justifying the boundary, then stub both sides without yet wiring them together.

Intuition.

Imagine a restaurant. The dining room is beautiful: soft lighting, white tablecloths, attentive servers who carry plates, refill water, and respond to every guest request. None of them have a key to the walk in freezer, and none of them know the vendor's delivery schedule. That knowledge lives in the kitchen, with the chef.

The chef does not walk into the dining room and seat guests. The servers do not walk into the kitchen and operate the ovens. There is a pass through window, a small, intentional gap in the wall where plates move from kitchen to table and special requests move back the other way.

This is the Electron process model.
The renderer process is the dining room. It runs Chromium. It owns the DOM, handles user interaction, renders HTML and CSS, and runs the JavaScript your web page code is written in. It is where your React components live, where your buttons get clicked, where your text fields get typed into. It is visible, friendly, and, by design, it has no keys to the freezer.
The main process is the kitchen. It runs Node.js. It owns the filesystem, spawns and manages windows, talks to the operating system, handles application wide state, and has full access to every privileged API Electron exposes. It is invisible to the user, but nothing significant happens without it.
The pass through window is IPC, Inter Process Communication. We will build it properly in lesson 4. For now, the important thing is that it is narrow and intentional. You decide exactly what passes through.

The question to tattoo on your wrist: "Which process owns this?"

Ask it for every function you write, every npm module you reach for, every API you call. The answer is almost always obvious once you internalize the model. It becomes instinctive fast, but only if you practice it explicitly at first.

What's Actually Happening.

Two separate OS processes.

When you launch an Electron app, the operating system starts at least two processes:
The main process, one, exactly one, for the lifetime of the application. It is the entry point: the file you point at in package.json. It runs Node.js with full system access. It creates and manages BrowserWindow instances. It controls the application lifecycle (the app module). It handles native UI surfaces like menus, the system tray, and dock integration.
One renderer process per BrowserWindow, potentially many. Each browser window is an isolated Chromium renderer. It loads an HTML file (your UI) and runs the JavaScript in that page's context. By default, it does not have access to Node.js modules. It does not know the filesystem exists. It cannot create other windows.

These processes do not share memory. Variables declared in main are invisible to the renderer, and vice versa. If you set in main, the renderer cannot read it. They are siblings managed by the OS, communicating only through the channels Electron provides.

This is not an accident or a limitation. It is a deliberate architectural choice, and understanding why it was made is what separates engineers who fight Electron from engineers who use it fluently.

Why renderers are sandboxed and untrusted.

A renderer loads and executes web content. Web content, even your own, is the most hostile code execution surface on a modern computer. It runs third party scripts, fetches remote data, handles user supplied input, and in many real apps loads content from URLs you do not fully control (markdown previews, embedded webviews, user pasted links).

If that renderer had direct access to Node.js, a single cross site scripting flaw, a malicious npm dependency, or a compromised CDN script could and run arbitrary commands on the user's machine with the user's permissions. The renderer would be a browser tab with root access.

Electron's answer is to treat every renderer as potentially compromised. The renderer is untrusted by design. Privileged operations must be explicitly delegated from main, over a narrow IPC channel, with validation on the main side. This is the security posture you will harden in lesson 5. For now, internalize the principle: the renderer asks, main decides.

The Electron API surface is split along the same boundary.

Electron exports a large API. Most modules are available only in the process they belong to. A partial map:

If you try to call from a renderer, Electron either throws or silently does nothing depending on the version and context. The API surface enforces the model. When in doubt, check the Electron docs, each module's page says which process context it belongs to.

One main process, many renderer processes.

There is always exactly one main process. There can be zero, one, or many renderer processes, one per BrowserWindow. This matters for state:
App wide state belongs in main. If two windows need to share data (a settings object, the currently open file path, a user session), main owns it and dispatches updates to renderers via IPC.
Per window UI state belongs in the renderer. Which accordion panel is expanded, what text is in the search box, which row is selected in a table, that is renderer territory.

Getting this wrong is the source of a whole class of Electron bugs where two windows go out of sync, or where state mysteriously resets when a window closes and reopens.

The cost of putting heavy logic in the wrong process.

The main process runs the application event loop. It processes window events, IPC messages, OS signals, and the app lifecycle. It is single threaded.

If you do heavy synchronous work in main, reading a large file synchronously, running a CPU intensive computation, doing a blocking network call, you block the event loop. The application freezes. Windows stop responding. The OS marks the app as unresponsive.

The renderer, being a separate process running Chromium's V8, has its own event loop. CPU heavy work in the renderer freezes that window but does not freeze other windows and does not block main. This is one reason some heavy computation intentionally lives in renderer processes or dedicated worker threads spawned from them, but this is an advanced topic. The beginner rule is: do not block main's event loop with synchronous heavy work.

Conversely, putting too much logic in the renderer increases the attack surface. A renderer doing filesystem work, spawning child processes, or touching raw OS APIs is a renderer that an attacker could exploit to do those same things.

The Workflow (copy this).

Use this process every time you sit down to add a feature to an Electron app.

1. Write the feature as a user story.

Do not touch code. Write one sentence: "The user clicks a button and the app reads a local file, then displays its contents in the window."

2. Identify every discrete action in that story.

Break the story into atomic steps. For the file reading example:
User clicks a button
App opens a file picker dialog
User selects a file
App reads the file from disk
App sends the file contents to the window
Window displays the contents in a element

3. Assign each step to main or renderer using these rules.

Running the example:

4. Draw the boundary explicitly.

Mark the IPC crossing. What message does the renderer send? What does main return? What does the renderer do with the response? You do not need to write IPC code yet, just name the crossing.

For the example:
Renderer sends: (no payload)
Main returns:
Renderer does: render content into a, show path in a header

The temporal order behind the responsibility map above, who asks, who acts, who receives.

5. Stub both sides without wiring them together.

Write the skeletons. Empty function bodies, TODO comments for the IPC channel, no actual calls across the boundary yet. The goal is to force yourself to think through the interface before implementing it.

6. Review: does any renderer code touch a main only API?

Scan your stubs. If a renderer file imports dialog, app, BrowserWindow, or any Node built in like fs or path, stop. Move that logic to main or flag it as a TODO to wire through IPC.

Produce the Artifact.

Below is the responsibility map and stub scaffold for the "open a file and show its contents" feature. This is the deliverable you produce at the end of this lesson for any new feature.

Responsibility Map.

main.js stub.

renderer.js stub.

preload.js stub.

index.html stub.

Read these stubs carefully. Notice what is absent:
renderer.js imports nothing from electron or Node. It cannot; nothing has been exposed to it yet.
main.js never touches the DOM. It does not know what a element is.
The IPC channel is named but empty, that is intentional. The names and form a contract. Both sides agree on them before the plumbing is connected.

This stub pattern, responsibility map first, stubs second, wiring third, is the discipline that keeps Electron apps from becoming tangled messes where filesystem calls appear in button click handlers and DOM manipulation leaks into main.

Pitfalls.

Pitfall 1: Calling main only APIs from the renderer.

Symptom, or, worse, silent failures where nothing happens and no error is thrown.

Why it happens: You wrote something like in a renderer file, expecting it to work the way it does in main.

Fix: Move the call to main and expose the result or action via IPC. The renderer never calls directly. It sends a message to main and main does the dialog work. We build this bridge properly in lessons 3 and 4.

Pitfall 2: Putting all your app logic in main because "Node is available there".

Symptom: A main.js that is thousands of lines long, containing business logic, data transformation, string parsing, and UI state management. The renderer is a thin shell that forwards everything to main.

Why it happens: New Electron developers discover that main has Node, and they write all their logic there to avoid the renderer's constraints. This seems safe. It is not.

Consequences: You are blocking main's event loop with synchronous logic. Your app freezes during computation. You are also making the code harder to test (main logic is not unit testable without spinning up an Electron environment) and harder to reason about.

Fix: Move data transformation, parsing, and business logic to the renderer or to utility modules that can be shared. Main should be an orchestrator, thin glue between the OS and the renderer, not a monolith.

Pitfall 3: Sharing state via global variables in main.

Symptom: You store the "current open file" in a module level variable in main.js, and then you try to access it from a renderer.

Why it happens: People coming from web development are used to a single JavaScript runtime. The concept that two files in the same project live in completely isolated processes, with no shared memory, no shared module cache, takes a moment to land.

Fix: All cross process state access must go through IPC. Main holds the state; main exposes it through handlers; renderers request it. There is no shortcut.

Pitfall 4: nodeIntegration: true as a quick fix.

Symptom: You are frustrated that the renderer cannot use require or access Node APIs, so you add to webPreferences and everything suddenly works.

Why it happens: It does solve the immediate problem. The renderer can now call and.

Consequences: You have removed the security boundary that protects your users. Any malicious script that runs in that renderer, a compromised dependency, an XSS vulnerability, a script injected via a webview, now has full Node.js access on the user's machine. This is a known critical vulnerability class in Electron apps. Lesson 5 covers this in depth. For now: do not do this. The correct path is the preload script, covered in lesson 3.

Pitfall 5: Blocking the main event loop with synchronous I/O.

Symptom: The application hangs when reading large files. Window controls become unresponsive. The OS spins the beach ball / shows "not responding."

Why it happens: Using synchronous Node APIs (fs.readFileSync, fs.readdirSync) in main process code that runs in a hot path, inside an IPC handler that gets called frequently, or during app startup for large operations.

Fix: Use async APIs (fs.promises.readFile, fs.promises.readdir). IPC handlers registered with accept async functions and will await them. Make every I/O call in main use promises or async/await. Reserve synchronous I/O for truly one time startup configuration reads of tiny files.

Pitfall 6: Forgetting that there can be multiple renderer processes.

Symptom: An app with two windows behaves unexpectedly, closing one window clears state that the other window was displaying, or sending a message to "the renderer" ends up going to the wrong window.

Why it happens: You mentally modeled the app as one main + one renderer, and that model breaks the moment a second window opens.

Fix: Main tracks BrowserWindow instances explicitly. When pushing data to a renderer, target a specific window via. When accepting requests from a renderer, the IPC event carries a sender reference (event.sender) that identifies exactly which window sent the message. Build window management into main from the start, not as an afterthought.

Terms Used.

main process
The single Node.js process that serves as the entry point of an Electron application. It manages application lifecycle, creates and controls BrowserWindow instances, and owns all privileged OS APIs. There is exactly one per running app.

renderer process
A Chromium based process associated with a single BrowserWindow. It runs the web content (HTML, CSS, JavaScript) that the user sees. Each window has its own isolated renderer. By default, renderers do not have access to Node.js.

process isolation
The operating system separation between the main process and renderer processes. They do not share memory or module scope. All communication must be explicit and intentional.

IPC (Inter Process Communication)
The mechanism Electron provides for main and renderer processes to exchange messages. The primary APIs are ipcMain (in main) and ipcRenderer (in renderer). Covered fully in lesson 4.

sandboxed renderer
A renderer running without Node.js integration, isolated from the host OS. This is the desired default security posture. A sandboxed renderer can only do what its web page JavaScript can normally do, plus whatever the preload script explicitly exposes.

nodeIntegration
A webPreferences option that, when true, gives the renderer full Node.js access. This is a security risk and should be left false (the default) in all production apps.

app module
The main process only Electron module that controls the application lifecycle. Inaccessible from renderers.

BrowserWindow
The main process class that creates and manages application windows. Each BrowserWindow spawns a renderer process to display its content.

ipcMain
The main process side of IPC. Registers handlers (ipcMain.handle) for request/response patterns and listeners (ipcMain.on) for fire and forget messages from renderers.

ipcRenderer
The renderer process side of IPC. Sends messages to main (ipcRenderer.invoke, ipcRenderer.send) and listens for pushes from main (ipcRenderer.on). Not directly accessible in renderer code, it must be exposed through the preload script (lesson 3).

responsibility map
The deliverable from this lesson: a written diagram or table assigning each step of a feature to main or renderer, with the IPC boundary named explicitly.

webPreferences
The configuration object passed to BrowserWindow at creation time. Controls security settings (nodeIntegration, contextIsolation, sandbox) and specifies the preload script path.

preload script
A special script that runs before the renderer's web content loads, with controlled access to both renderer context and Electron/Node APIs. The correct mechanism for exposing capabilities to the renderer. Covered in depth in lesson 3.

Going Deeper.

You now have the architectural model and the discipline of the responsibility map. Two directions from here:

Solidify the model: Pick any existing Electron app you have worked with or can inspect (VS Code is open source and is built on Electron). Read its main process entry point and identify: how many BrowserWindows does it create? What IPC channels does it register? What OS APIs does it use? Then look at one renderer file and confirm: it never touches main only APIs directly. Seeing the pattern in a production codebase cements it.

Go to lesson 3, The Preload Script and contextBridge: The responsibility map you produced in this lesson has a gap: the renderer's stubs say but the renderer has no access to ipcRenderer. How does the renderer side of the IPC channel get wired up without enabling nodeIntegration? The answer is the preload script, a thin, carefully controlled script that runs in a privileged context and uses to hand exactly the right capabilities to the renderer's web content. Lesson 3 builds that bridge and explains why its smallness is a feature, not a limitation.


Part 7. Preload And Contextbridge.

The Preload Script and contextBridge: The Only Safe Door.
Controlled exposure: The preload script is the one place where Node and the browser world touch, and contextBridge makes sure that touch is deliberate, narrow, and safe.

Tier: Novice Lesson handle: Write a preload script that exposes a deliberately minimal, typed window.api (e.g., a single readConfig method) via contextBridge, and demonstrate that the renderer cannot reach require, process, or ipcRenderer directly.

Intuition.

Picture a government building with classified offices in the back and a public lobby up front. The two spaces are physically separate. You cannot wander from the lobby into the classified wing, there are locked doors, guards, and access logs between them. But the building still functions: a clerk works a window at the front of the lobby. You hand the clerk a form, they disappear into the back, do the privileged work, and return with only the specific information you asked for. You never see the back rooms. You never get a master key. The clerk is the only door.

In Electron, the main process is the classified back office: it has full Node.js, it can read files, spawn processes, access the OS. The renderer process is the public lobby: it runs your HTML and JavaScript in Chromium, the same way a webpage runs in a browser. These two runtimes are kept strictly separate, they don't share memory, and the renderer deliberately has no Node globals.

The preload script is the clerk. It runs in a special in between context that has controlled access to Node, and it is the only legitimate way to pass capabilities from the main world into the renderer. The contextBridge API is the service window, the narrow slot through which you pass exactly what you meant to pass, and nothing else.

The moment you internalize "preload is the only door, and contextBridge is the only slot in that door," the rest of Electron's security model becomes obvious rather than mysterious.

What's Actually Happening.

The three execution contexts.

When an Electron app loads a page, three JavaScript contexts exist simultaneously:
Main process context, Node.js. Has require, process, fs, ipcMain, everything. Runs main.js. Never touches the DOM.
Preload script context, A hybrid. Runs before the page's own JavaScript, in the same thread as the renderer, but with access to a curated subset of Node APIs and Electron's contextBridge and ipcRenderer. Critically, it runs before contextIsolation seals the world off, which is what lets it install things on window.
Renderer context, Standard browser JavaScript. Has window, document, the DOM, web APIs. Has no Node globals by default when and (the current defaults). This is intentional: a renderer that loads third party content, ads, user generated HTML, a malicious iframe, should not be able to call.

What contextIsolation actually means.

When contextIsolation is true, the preload script and the renderer page share the same DOM (the same window object physically), but their JavaScript contexts are isolated from each other. Code running in the page cannot reach into the preload script's scope and steal ipcRenderer out of a closure. They cannot prototype pollute their way to Node APIs. The only things that cross the boundary are what explicitly installs.

Think of it as a one way valve: you can push things through from the preload side, but the renderer side cannot pull anything through it didn't receive.

What contextBridge.exposeInMainWorld does.

takes a name and an object, serializes the object's shape through the isolation boundary, and makes it available as in the renderer. The serialization step is the key security property: it clones functions (wrapping them in a safe call membrane), not references. The renderer gets a callable function that triggers something in the preload context, it does not get a reference to the actual function or its closure.

This means:
You cannot accidentally leak ipcRenderer by including it in the exposed object. Even if you tried, contextBridge would refuse to serialize it (it rejects non cloneable or privileged objects and throws an error).
The renderer cannot walk up the prototype chain of exposed objects to escape the sandbox.
Arguments and return values are structured cloned (or proxied through a membrane), meaning only plain data flows back and forth, no live Node objects.

When the preload script runs.

The preload runs after the renderer process is created but before the page's HTML loads. The sequence is:
BrowserWindow is created in main with a webPreferences.preload path.
Electron spawns the renderer process.
The preload script executes, it can call, set up ipcRenderer listeners, or do any synchronous setup.
The page's HTML starts loading; the page's own JavaScript runs.
By the time DOMContentLoaded fires in the renderer, window.api (or whatever you named it) is already there.

This timing is important: the preload is the constructor of the API surface. It runs once, installs what it installs, and then the renderer takes over.

The preload always finishes installing window.api before the page's own script runs.

The old dangerous pattern.

Before contextBridge was introduced, the common pattern was to set in webPreferences. This made require, process, and dirname available directly in the renderer's JavaScript, the same as a Node.js script. It was convenient. It was also deeply unsafe.

If your renderer ever loaded any external content, a user pasted URL, a markdown file with embedded HTML, a third party script, that content could call. The attack surface was the entire operating system. Many early Electron apps shipped with and had serious vulnerabilities as a result.

The preload + contextBridge pattern closes this entirely: the renderer has no Node access at all, and the preload exposes only what you explicitly allowed.

The Workflow (Copy This).

This is the repeatable procedure for wiring up a safe preload API. Do it in this order every time.

1. Scaffold the project (if starting fresh)

2. Configure BrowserWindow in main.js to point at the preload

Open main.js. When you create your BrowserWindow, add a webPreferences block:

The pattern is mandatory. Do not use a relative string like, the working directory at runtime is not guaranteed. Always build the absolute path with dirname.

3. Decide what your API surface will be before writing a single line of preload

This is the discipline the rung is really teaching. Ask: what does the renderer actually need from the OS or main process? Write it down as a list of named operations with their inputs and outputs.

For this example, we want one operation: readConfig. It returns the app's current configuration object. No arguments. Returns a plain object.

That's the entire surface. If you haven't written it down, you haven't designed it.

4. Write the preload script

That's it. Four lines that do everything correctly:
ipcRenderer is used inside the preload, the renderer never touches it.
Only ipcRenderer.invoke is called, not the whole ipcRenderer object exposed.
The function is named (readConfig) so the renderer has a clear, stable contract.
The return value of invoke is a Promise, the renderer gets a promise, not a callback, not a node stream.

5. Handle the IPC call in main.js

The preload calls. Something in main needs to handle that channel:

Notice ipcMain.handle mirrors ipcRenderer.invoke, they form a matched pair. The handle callback's return value becomes the resolved value of the invoke promise. This pattern (invoke/handle) is for request response flows, which is exactly what readConfig is.

6. Call the API from the renderer

The renderer has no require. No ipcRenderer. No process. It just calls like any other async function.

7. Prove the isolation

Add this to renderer.js and open DevTools:

If require is anything other than undefined, your nodeIntegration is on or contextIsolation is off. Fix it before proceeding.

Produce the Artifact.

Here is the complete, working skeleton. Fill it in for your own app by replacing the readConfig example with your actual operations.

main.js

preload.js

package.json (minimum)

Run then. You should see the window, the config values rendered, and the isolation proof in DevTools console.

Pitfalls.

Pitfall 1: Pointing preload at the wrong path.

Symptom: The app opens, window.api is undefined, and no error appears in DevTools. Main process console may log.

Cause: The preload path in webPreferences is wrong. If you use a relative path like, Node resolves it from the current working directory, which at runtime is usually the project root, but if you launch from a different directory, it breaks.

Fix: Always use. This resolves relative to main.js, which is always correct.

Pitfall 2: Exposing ipcRenderer directly.

Symptom: The app works, but your preload looks like:

Why it's wrong: You've handed the renderer a fully featured IPC object. The renderer can now send to any IPC channel, including channels you didn't intend it to reach. In a real app with many handlers, this is the same as handing out a master key. Any bug or XSS in the renderer can abuse it.

Fix: Expose named wrapper functions, not the raw object.

Pitfall 3: Forgetting (or setting it to false).

Symptom: Everything seems to work, but opening DevTools shows that require, process, or ipcRenderer are accessible from the renderer console.

Cause: contextIsolation defaults to true in modern Electron, but if you're working from an old tutorial or copied someone's webPreferences block, you might have explicitly set.

Fix: Never set. Without it, the preload's scope bleeds into the renderer, and contextBridge itself has no isolation boundary to enforce. The whole security model collapses.

Pitfall 4: Returning non serializable values from a handler.

Symptom: rejects with a serialization error, or the promise resolves to undefined when you expected an object.

Cause: ipcMain.handle returned something that cannot be structured cloned: a class instance with methods, a Map, a Set, a function, a Buffer (without conversion), etc.

Fix: Return only plain JSON compatible values from handlers: objects, arrays, strings, numbers, booleans, null. If you need to return binary data, convert it to a Uint8Array or a base64 string first.

Pitfall 5: Putting logic in the preload that belongs in main.

Symptom: Your preload script is reading files, hitting the network, or doing computation.

Why it's wrong: The preload is wiring, not work. It should be thin: import contextBridge and ipcRenderer, call exposeInMainWorld once, and exit. If you put real logic there, you're growing the trusted surface area unnecessarily, any bug in preload logic is a bug in privileged code.

Fix: Move the logic to main.js inside an ipcMain.handle. The preload's only job is to dispatch.

Pitfall 6: Naming channels with generic strings.

Symptom: No error, but as the app grows, it becomes hard to know which renderer triggered which handler, and channel name collisions start causing weird behavior.

Fix: Adopt a naming convention from day one. Use the same string in both the preload and the handler, consider defining channel names as shared constants.

Pitfall 7: Testing isolation in the wrong console.

Symptom: You check and it says, panic.

Cause: You're looking at the main process DevTools console (the terminal output from ), not the renderer DevTools. The main process absolutely has require, that's expected. The renderer DevTools are the ones you open with Ctrl+Shift+I (or in code).

Fix: Open DevTools from inside the app window. Type there. That's the renderer context.

Terms Used.

Preload script
A JavaScript file that runs in the renderer process before the page loads, with controlled access to Node and Electron APIs. Specified via webPreferences.preload. It is the designated setup location for the contextBridge.

contextBridge
An Electron API available only in the preload context. Its primary method, installs a safe, serialized copy of api onto the renderer's window object under the given key.

The single call that defines the renderer's entire API surface. Arguments and return values crossing this boundary are structured cloned, preventing live references or prototypes from escaping the preload context.

Context isolation
A BrowserWindow option that places the preload script's JavaScript context and the renderer page's JavaScript context in separate V8 contexts, even though they share the same DOM. Without this, the preload's variables are directly accessible from the renderer, defeating the isolation model.

A BrowserWindow option (the default) that removes Node.js globals (require, process, dirname, etc.) from the renderer context entirely. When false, the renderer is a plain browser sandbox with no OS access.

An async IPC call from the renderer (or preload) to main. Returns a Promise that resolves to whatever ipcMain.handle returns. The request response primitive for preload initiated calls.

The main process counterpart to invoke. Registers an async function that receives IPC requests on channel and whose return value becomes the resolved value of the matching invoke promise.

IPC channel
A named string identifying a communication route between processes. By convention, name channels (e.g., ) to make routes readable and to avoid collisions.

Structured clone
The serialization algorithm used to copy values across the contextBridge and IPC boundaries. Supports plain objects, arrays, primitives, ArrayBuffer, Uint8Array. Does not support class instances with methods, functions (except as wrapped by the bridge membrane), Map, Set, or circular references in some cases.

A BrowserWindow option that further restricts the renderer process at the OS level, similar to how Chrome sandboxes its renderer processes. Covered in depth in rung 5.

Main world
The JavaScript execution context of the renderer page. exposeInMainWorld installs your API into this world, making it available as window.api (or whatever key you pass).

Preload context
The special JavaScript execution context in which the preload script runs. Isolated from the main world by contextIsolation, but able to see both the DOM and a subset of Node/Electron APIs.

Going Deeper.

TypeScript types for your API.

The renderer can't import the preload's types directly, they're in different bundles. The standard pattern is to declare the window.api shape as a global interface in a file that your renderer TypeScript sees:

Add this file to your tsconfig.json's include array and the renderer gains full type checked access to window.api. The preload itself should be typed with the same shape as a sanity check.

Keeping the API flat and small.

Resist the urge to build a deep nested API object (window.api.fs.read, window.api.config.user.preferences.get). Every level of nesting is one more place to accidentally expose something. A flat list of named async functions is easier to audit, easier to type, and easier to reason about. If you have more than a dozen methods, consider whether some of them should be folded into fewer, more intentional calls.

Validating inputs in main.

The preload is trusted, but a compromised renderer could invoke ipcRenderer.invoke with unexpected arguments, corrupted data, injection payloads, pathologically large objects. The ipcMain.handle callback should validate its inputs the same way a web server validates request bodies. Do not assume the data coming over IPC is well formed. This is covered fully in rung 5, but start the habit now.

Multiple windows, one preload.

If your app creates multiple BrowserWindow instances, settings panel, about dialog, main view, each gets its own renderer process, but they can share the same preload file. The window.api each window sees is the same shape. This is the right default. Only diverge if a window genuinely needs a different privilege set (e.g., a sandboxed preview window that should see no API at all).

What adds.

In this rung, we set but haven't explained it. The preload still runs correctly in sandbox mode, it has access to contextBridge and ipcRenderer regardless. But sandbox mode removes most of the remaining Node access the preload would otherwise have (raw require of arbitrary modules, fs, child process, etc.), further narrowing what a compromised preload could do. Rung 5 explains the full picture.

Bridge to Rung 4.

Right now, readConfig is a one shot request: the renderer asks, the main responds, done. But real apps need more than that. What if the main process wants to push information to the renderer unprompted, a file system watcher fires, a background download completes, a system event occurs? And what if the renderer needs to fire and forget rather than wait for a response?

Rung 4, IPC in Practice: invoke/handle, send/on, and Push from Main, covers the full IPC vocabulary. You'll learn when to use (request response), (fire and forget), and webContents.send (server push from main to renderer), and how to keep each channel narrow and contract driven, building directly on the window.api pattern you established here.


Part 8. Ipc Patterns Invoke Handle Send On.

IPC in Practice: invoke/handle, send/on, and Push from Main.
The wire between worlds: Three IPC patterns cover every interaction, pick the right one and your bridge stays narrow, typed, and honest.

Tier: Novice Lesson handle: Implement a round trip feature end to end: renderer calls becomes preload becomes ipcRenderer.invoke becomes ipcMain.handle returns a result; plus one main initiated push event the renderer subscribes to, with errors surfaced cleanly on both paths.

Intuition.

Picture a drive through window at a fast food restaurant.

You (the renderer) pull up and speak your order into the intercom. The kitchen (main process) hears it, prepares the food, and hands it back through the window. That exchange, you ask, they answer, is ipcRenderer.invoke paired with ipcMain.handle. It is a request/response loop. You wait. You get a result. You move on.

Now imagine the restaurant has a loudspeaker that blasts "Order 42 is ready!" to the whole parking lot. Nobody asked for the announcement; the kitchen decided to push it out. That is webContents.send, main pushing to the renderer without the renderer asking first. Progress updates, download completions, background sync results, anything the main process discovers on its own, come through this channel.

Finally, imagine you shout your order and drive away before the food is ready. You are not waiting at the window. That is ipcRenderer.send paired with ipcMain.on, fire and forget. Useful when you genuinely do not need to know if the thing worked.

Three patterns. Three different shapes of conversation. The single most important skill in Electron IPC is recognising which shape fits the interaction you are building, then using only that shape, not reaching for the most powerful one by default.

What's Actually Happening.

The channel system.

Electron IPC is built on named string channels. Every message travels on a channel. Both sides must agree on the channel name, it is the contract identifier. There is no type enforcement at runtime; the channel name is the only thing that routes the message to the right handler. This is why naming discipline matters: sloppy channel names produce spaghetti that is nearly impossible to audit.

Pattern 1, Request/response: ipcRenderer.invoke / ipcMain.handle.

When the renderer calls, Electron sends a message to the main process and returns a Promise. The main process must have registered a handler with. Whatever the handler returns (or resolves to) is serialised, sent back, and becomes the resolved value of the renderer's Promise.

If the handler throws, or returns a rejected Promise, Electron serialises the error and the renderer's Promise rejects with it. This round trip error propagation is the most important reason to prefer over for anything that can fail.

Under the hood, Electron assigns an internal reply channel for each invocation so responses cannot be confused across concurrent calls. You do not manage this yourself; it is automatic. The practical implication is that is safe to call concurrently, each in flight call gets its own reply envelope.

One handler per channel is enforced: calling ipcMain.handle twice for the same channel name throws. If you need to replace a handler (for testing, say), call first.

Pattern 2, Fire and forget: ipcRenderer.send / ipcMain.on.

sends a message to the main process and returns undefined. There is no Promise. There is no reply. The main process registers and handles it whenever it arrives.

This is the right pattern for things like "log this event", "user changed a preference", or "start this background task and I'll hear about progress separately." If you find yourself wanting to reply to a send, switch to, you are reinventing the wheel.

ipcMain.on registers a persistent listener. If you call it multiple times for the same channel, you get multiple listeners, a common source of duplicate handler bugs. Use ipcMain.once when you only want to hear the message one time.

Pattern 3, Server push: webContents.send.

The main process can push a message to a renderer at any time by calling, where win is a BrowserWindow reference. The renderer listens with.

This is the only direction that originates in main. The renderer cannot initiate a push, it can only ask (invoke/send) or listen. Push is the right tool for: download progress, background sync events, OS level notifications (battery, network), or any state change that happens in main and must be reflected in the UI.

Because the renderer is listening with ipcRenderer.on, cleanup matters. If a component mounts, registers a listener, and unmounts without removing it, each remount adds another listener, memory leaks and ghost callbacks result. Always return a cleanup function from your effect, or call ipcRenderer.removeListener explicitly.

The three shapes of conversation, ask and wait, tell and forget, and unsolicited push, side by side.

The preload contract.

As established in rung 3, you never expose ipcRenderer itself to the renderer page. You wrap each channel in a named function in the preload script and expose only that function through contextBridge. This is important here because it means:
The renderer cannot invent new channel names at runtime, it can only call the functions you explicitly exposed.
Every IPC call is documented in one place (the preload's contextBridge.exposeInMainWorld call).
You can validate and sanitise arguments in the preload before they ever leave the renderer world.

The shape of a healthy preload for this lesson looks like:

That is the entire public surface area. The renderer sees window.api and nothing else.

Serialisation and the structured clone algorithm.

IPC payloads are serialised using the structured clone algorithm, the same one used by postMessage and IndexedDB. This means:
Primitives, plain objects, arrays, Date, Map, Set, ArrayBuffer, all fine.
Functions, DOM nodes, class instances with prototype methods, not cloneable. They arrive as plain objects stripped of their prototype chain.
Error objects serialise partially: message survives, but custom properties may not. This affects error propagation; see Pitfalls.

The practical rule: design IPC payloads as plain data. If you need to pass a rich object, serialise it to JSON compatible structure first.

The Workflow (copy this).

Follow this sequence every time you add a new IPC channel to an Electron app.

1. Name the channel.
Use a consistent naming convention. A good format is or, for example. Whatever you choose, be consistent across the whole app. Write it down in a constants file so both main and preload import the same string literal.

2. Register the handler in main.
For, register inside so the app is in a stable state. For, same rule.

3. Wrap the channel in the preload.
One function per channel. No naked ipcRenderer calls in the renderer.

4. Call the API from renderer code.
The renderer only ever touches window.api. It never imports from electron.

5. Push from main when needed.
Store the BrowserWindow reference where the push originates, then call webContents.send.

6. Verify the round trip.
Open DevTools in the renderer, run your function, confirm the result. If anything is undefined, the most common causes are: channel name mismatch, handler not registered yet (race with whenReady), or payload not serialisable.

Produce the Artifact.

Below is a complete, minimal Electron app that demonstrates all three patterns. It is intentionally small, every line is load bearing. Read it top to bottom before building anything on top of it.

File layout..

package.json (minimum viable).
Note: ESM  requires a recent version of Electron. If you are on an older version, convert to CommonJS (require/module.exports), the IPC patterns are identical, only the module syntax differs. Check the Electron docs for the minimum version that supports ESM in the main process.

Pitfalls.
Using when you need the result.

Symptom: You send a message and then poll a variable, or you fire a second "reply" channel manually, or you just never get the result.

Fix: If you need a result, use. That is exactly what it exists for. The pair has no built in reply mechanism. Do not build one yourself.
Forgetting to guard webContents.send against destroyed windows.

Symptom: in the main process log, usually when the window was closed while a timer or async operation was still running.

Fix: Always check before pushing:

Store the interval or async reference somewhere you can clean it up in the event handler.
Registering ipcMain.on multiple times.

Symptom: The handler runs two, four, eight times per message, doubling each time a module is re evaluated or a setup function is called again.

Fix: Register handlers once, in, not inside createWindow or any function that might be called repeatedly. If you need to replace a handler, remove it first. For handle, Electron will throw on the second registration; for on, it will silently stack, the silent version is harder to debug.
Leaking ipcRenderer listeners in the renderer.

Symptom: Push event fires once, twice, four times, more, and the count grows with each page navigation or component remount.

Fix: Always return (and call) a cleanup function from any onXxx subscription:
Error objects losing their properties across the boundary.

Symptom: You throw in a handler, but in the renderer the caught error only has message, code is gone.

Fix: The structured clone algorithm does not preserve custom class prototypes or non standard properties reliably on thrown errors. Normalise errors before throwing:

Or return an explicit error shaped plain object and check it in the renderer:

Decide on one convention and use it throughout the app.
Magic string channel names in both files.

Symptom: A channel works locally but silently does nothing after a refactor. The handler is on but the preload is calling.

Fix: Use a shared constants module (as shown in the workflow). Both main and preload import the same string. A typo becomes a module error, not a silent miss.
Calling ipcRenderer directly in the renderer.

Symptom: or in the renderer console.

Fix: This is the correct behaviour. nodeIntegration is off and contextIsolation is on. ipcRenderer must never appear in renderer code. It lives in the preload only, and the renderer calls window.api.xxx. If you find yourself wanting to in a renderer file, you are in the wrong file.
Passing non serialisable values as IPC payloads.

Symptom: A function you passed as part of a payload arrives as undefined or an empty object on the other side.

Fix: IPC payloads are plain data. If you need to pass a callback, design the channel differently, for example, have the renderer subscribe to a push channel and pass a channel identifier, not a function. Keep payloads as simple objects, arrays, strings, and numbers.

Terms Used.

channel, A named string that routes IPC messages to the correct handler. Both sender and receiver must use the same string. Treat channel names as part of your public API contract.

ipcRenderer.invoke(channel.args), Renderer side call that sends a message and returns a Promise resolving to the handler's return value, or rejecting with the handler's thrown error. Use for any request that needs a result or could fail.

ipcMain.handle(channel, handler), Main side registration of an async handler for an invoke call. One handler per channel. The return value (or resolved Promise value) is sent back to the renderer.

ipcRenderer.send(channel.args), Renderer side fire and forget. Sends a message to main with no reply. Returns undefined.

ipcMain.on(channel, listener), Main side persistent listener for send messages. Stays registered until explicitly removed. Multiple calls add multiple listeners.

ipcMain.once(channel, listener), Like ipcMain.on but auto removes after the first message.

webContents.send(channel.args), Main side push to a specific renderer. Requires a live BrowserWindow reference. The renderer listens with ipcRenderer.on.

ipcRenderer.on(channel, listener), Renderer side listener for main pushed events. Must be cleaned up with ipcRenderer.removeListener to avoid listener leaks.

ipcRenderer.removeListener(channel, listener), Removes a specific listener registered with ipcRenderer.on. The listener reference must be the same function, do not create a new arrow function inline when removing.

structured clone, The serialisation algorithm used for IPC payloads. Handles plain objects, arrays, primitives, Date, Map, Set, ArrayBuffer. Does not handle functions, DOM nodes, or class prototypes.

contextBridge, The Electron API that safely exposes a named surface from the preload's isolated world to the renderer's page. The only legitimate way to give the renderer access to IPC channels.

channel contract, The implicit or explicit agreement about what arguments a channel accepts and what it returns. Keeping this narrow and documented is the single biggest maintainability lever in a multi channel Electron app.

fire and forget, A messaging pattern where the sender does not wait for a reply and does not handle errors from the recipient. Appropriate only when the outcome genuinely does not matter to the sender.

server push, In Electron, any message originating in the main process and delivered to the renderer without the renderer having asked for it. Implemented via webContents.send.

Going Deeper.

Practice extension: Add a second invoke channel that can fail on purpose, for example, where main throws if the path does not exist. Observe how the rejection propagates across the boundary, then apply the error normalisation pattern from Pitfall 5 and confirm the code field survives.

Next reading: The Electron documentation pages for ipcMain, ipcRenderer, and webContents are short and worth reading in full now that you have the mental model. Pay particular attention to the notes on handle versus handleOnce, and the removeHandler method.

Cross reference rung 3: If the preload patterns here felt unfamiliar, revisit L03 (The Preload Script and contextBridge) before moving forward. Everything in this lesson depends on the isolated worlds architecture that rung established.

Rung 5 preview: Now that you know how to talk across the boundary, the next question is: how hostile is the boundary? Rung 5 (The Security Baseline) codifies the settings, contextIsolation, sandbox, nodeIntegration, CSP, that determine what an attacker can do if they compromise your renderer, and why you must treat every IPC payload as untrusted input even when it came from your own page.


Part 9. Security Baseline Isolation Csp.

The Security Baseline: contextIsolation, Sandbox, nodeIntegration, and CSP.
Lock the doors before you open them: every production Electron app must hold a specific security posture by default, learn not just which switches to flip, but what attack each one stops.

Tier: Intermediate Lesson handle: Audit and harden the app from rungs 1, 4: enforce contextIsolation/sandbox/no nodeIntegration, add a restrictive CSP, block unexpected navigation and new window requests, and add input validation to every ipcMain.handle so untrusted renderer input can't drive privileged actions.

Intuition.

Picture a bank branch. The teller's window is a small slot of bulletproof glass, you can slide documents back and forth, but you cannot reach through it, and the teller cannot hand you the vault keys. The branch itself is a locked building: visitors can only enter through the front door, not through the fire exit or a window they pried open.

That is exactly what a secure Electron app looks like:
The vault = the main process, where Node.js runs and your OS privileges live.
The bulletproof window = the preload script / contextBridge API (rung 3).
The visitor lobby = the renderer, running your web UI in a Chromium sandbox.
The fire exit =, a door you must keep bolted.
The broken window = an insecure, letting attackers inject scripts through XSS.

When you first scaffold an Electron app the defaults are not always safe. In older versions nodeIntegration was on by default. In current Electron contextIsolation defaults to on and nodeIntegration defaults to off, but you need to verify your WebPreferences explicitly, relying on defaults is fragile. This lesson is about making every security property an intentional decision that survives a code review.

Why does this matter more in Electron than in a normal web app? Because your renderer is a browser tab with Node.js one careless flag away. If an attacker exploits an XSS vulnerability in your renderer and nodeIntegration is true, they have a shell on the user's machine. The blast radius of a renderer compromise is the entire OS user account.

What's actually happening.

contextIsolation.

When (the default in modern Electron), the preload script and the web page run in separate JavaScript worlds inside the same Chromium renderer process. They share the same DOM, but their JavaScript heaps are completely isolated, the page cannot reach into the preload's scope, and the preload cannot accidentally pollute the page's globals.

Under the hood Electron uses Chromium's "isolated world" mechanism (the same one Chrome extensions use). Each world has its own copy of JavaScript built ins (Object, Array, Promise, etc.). When your preload does:

Electron creates a proxy clone of the object that crosses the world boundary. The page receives a proxy, not the real object, so it cannot walk prototype chains back into the preload's Node capable world.

What does contextIsolation prevent?
Without it, a clever XSS payload could do something like and corrupt built ins that the preload uses. With it, that attack is defeated because the page and preload have entirely separate Object prototypes.

nodeIntegration.

When (the default), require, process, and dirname are not available inside the renderer's main world. The renderer is just a browser. Period.

When, the renderer's main world is a Node.js environment. Any script that runs in the renderer, including third party libraries you loaded, and any XSS, has full Node.js access. This is the single most dangerous flag in Electron.

Rule: nodeIntegration must be false. If you need Node access in the renderer, that is what the preload + contextBridge is for.

sandbox.

Chromium's renderer process sandbox is a powerful OS level constraint: it uses OS primitives (seccomp BPF on Linux, a Job Object on Windows, sandbox on macOS) to prevent the renderer process from making most system calls directly, even if the JavaScript inside it asks. File I/O, network sockets, spawning processes, all blocked at the OS level.

In Electron, on a BrowserWindow ensures the renderer process is fully sandboxed. In recent Electron versions this is the default for most situations, but explicit opt in is still the right practice. When the sandbox is on, the preload script also runs sandboxed, which means the preload itself cannot call directly. Instead, it uses Electron's sandboxed preload APIs (ipcRenderer, contextBridge) which are safe cross process thin wrappers.

A common stumbling block: developers who upgrade from older Electron or who set to use Node in the preload are trading real OS level protection for convenience. The correct fix is to move the Node work into the main process and expose it through a narrow IPC handler.

Content Security Policy (CSP).

CSP is an HTTP response header (or tag) that tells Chromium which sources are allowed to load scripts, styles, images, and other resources. It is the web's primary defense against cross site scripting.

In an Electron app, you control both the "server" and the page, so you can set an extremely restrictive policy, far tighter than a public website can afford. A strict baseline for a local file Electron app looks like:

Key directives, only load resources from the same origin (your app bundle) unless a more specific directive overrides., no inline scripts, no eval, no CDN scripts. Only bundled JS files., blocks Flash and other plugins entirely., prevents an injected tag from redirecting all relative URLs.

You set this in the main process via a hook or (for apps) directly as a tag in your HTML. The approach is simpler but covers only document level requests; the onHeadersReceived hook is more complete.

Restricting navigation (will navigate, setWindowOpenHandler).

A compromised renderer might try to navigate itself to or to a phishing page that looks like your app. Two interception points stop this, fires before the renderer navigates to any new URL. You can inspect the URL and call if it's not on your allowlist., fires when the renderer tries to open a new window (via, a link with, etc.). You return by default and only allow specific cases.

Without these guards, an XSS payload could open a URL in a new window and read the user's filesystem through the renderer, even with nodeIntegration off, because pages load without any of the same origin restrictions that apply to pages.

IPC input validation.

Every must treat args as hostile. The renderer, and therefore the IPC payload, is untrusted. Attackers can:
Pass a path like to a handler that reads files.
Pass to exploit prototype pollution in your handler.
Send a command string that a naive handler passes directly to exec.

The fix is simple: validate before you act. Check types, enforce a whitelist of allowed values, and never pass renderer supplied strings directly to shell commands or filesystem paths without sanitization.

Every renderer supplied path takes this gate before it ever reaches the filesystem.

The workflow (copy this).

This workflow assumes you have the app from rungs 1, 4 and want to harden it. Work through each step in order.

1. Audit your BrowserWindow constructor.

Open every place you call and inspect the webPreferences object. Write down the current value of contextIsolation, nodeIntegration, sandbox, and preload. If any are missing, the current Electron default applies, look up the default for your Electron version, do not assume.

2. Enforce the three flags explicitly.

3. Verify contextBridge is your only bridge.

Search your preload for any direct assignment to outside of contextBridge.exposeInMainWorld. If you find any, migrate them into the bridge. Direct assignments bypass isolation.

4. Add a Content Security Policy via onHeadersReceived.

If your renderer loads nothing external (typical for bundled apps), this policy is safe to use as is. If you load fonts from Google Fonts or images from your own API, add those origins to the relevant directive, but be specific, not.

5. Block unexpected navigation.

Adapt ALLOWED ORIGINS to match how your app loads content. An app using a protocol for its pages blocks everything else; an app using a custom protocol blocks all navigations.

6. Block unexpected new windows.

7. Validate every IPC handler input.

Review each ipcMain.handle you wrote in rung 4. For each one:
Define the expected type and shape of each argument.
Reject anything that doesn't match.
Never pass string arguments directly to shell commands or fs calls without sanitization.

8. Test your hardening.

Open DevTools in the renderer (Ctrl+Shift+I / Cmd+Option+I). In the console:
Try window.require, should be undefined.
Try window.process, should be undefined (or a stripped, safe subset if Electron exposes process.platform for you).
Try window.api, should show only the functions you explicitly bridged.
Trigger the CSP by typing, should throw a CSP violation.
Try a navigation, should be blocked.

Produce the artifact.

Below is a complete, hardened main.js skeleton that replaces whatever you had from rungs 1, 4. Drop it in, then layer your IPC handlers back on top.

And the matching preload:

Pitfalls.

Pitfall 1: Setting webPreferences on some windows but not others.

You hardened your main window but then created a secondary BrowserWindow (for a settings panel, or a print preview) and forgot to copy the webPreferences block.

Fix: Extract webPreferences into a shared constant or factory function:

Pitfall 2: Using sandbox: false to get require in the preload.

Some tutorials show as a quick fix for using or directly in the preload. This kills the OS level sandbox protecting the renderer process.

Fix: Move all Node work into ipcMain.handle in the main process. The preload only passes the call through ipcRenderer.invoke. This is the entire point of the preload/IPC architecture from rungs 3 and 4.

Pitfall 3: CSP written as a tag only.

The approach works for document level requests but is not enforced for worker scripts, service workers, or some resource types in older Chromium versions.

Fix: Use (as shown above) so the header is applied at the network layer and covers all request types.

Pitfall 4: eval in your own code breaking under CSP.

You add and suddenly your bundler's hot reload, your template engine, or a third party library stops working because they use eval or.

Fix: In development you can temporarily allow in. But in production, audit the library, any library that requires eval to function is a red flag. Webpack can be configured with (or a source map mode that avoids eval) to remove eval from your bundle.

Pitfall 5: Forgetting will navigate after loadURL.

The event fires for in page navigations triggered by the renderer. But if you later call from the main process, that goes through, not. Confusingly, does not fire for loadURL calls from main, those are trusted calls you initiated. The event is specifically to intercept renderer initiated navigations.

Fix: Understand the distinction: trust your own loadURL calls; distrust renderer initiated navigation. Your handler is still the right guard for renderer originated navigation.

Pitfall 6: Path traversal in IPC handlers.

A handler that does looks safe, but resolves to.

Fix: Always the final path, then check that it. The trailing path.sep is critical, without it, would pass the check.

Pitfall 7: Exposing ipcRenderer directly through contextBridge.

Some code examples do this:

This gives the page direct access to all IPC channels, including ones you didn't intend to expose, and lets the page call ipcRenderer.send to any channel name it wants.

Fix: Expose only named functions that call specific channels, never the ipcRenderer object itself.

Terms used.

contextIsolation, A Chromium isolated world mechanism that places the preload script and the page's JavaScript in separate heaps with separate built in prototypes, preventing the page from reaching into the preload's Node capable scope.

nodeIntegration, A BrowserWindow webPreference flag. When true, the renderer's main world is a full Node.js environment; when false (required baseline), it is a standard browser context.

sandbox, The OS level process sandbox applied to the renderer process (seccomp BPF, Windows Job Object, macOS sandbox). Prevents the renderer process from making privileged system calls even if its JavaScript is compromised.

Content Security Policy (CSP), An HTTP header (or tag) that instructs the browser which sources are allowed to load scripts, styles, images, and other resources, and whether inline scripts and eval are permitted. The primary defense against XSS escalation.

will navigate, A webContents event that fires when the renderer initiates a navigation to a new URL, giving the main process a chance to inspect and cancel it via.

setWindowOpenHandler, A webContents method that registers a callback to approve or deny renderer initiated new window opens (via or links). Returns.

path traversal, An attack where a renderer supplied path like is joined to a trusted base directory and the result escapes the intended directory. Prevented by resolving the full path and asserting it remains under the base directory.

isolated world, Chromium's internal mechanism for running multiple JavaScript contexts inside one renderer process that share a DOM but have completely separate JavaScript heaps and prototype chains.

webRequest.onHeadersReceived, An Electron session hook that intercepts HTTP response headers before they reach the renderer, used here to inject the CSP header for all responses (including responses).

shell.openExternal, An Electron API in the main process that opens a URL in the user's default system application (browser, mail client, etc.), the safe way to handle external links without opening a new Electron window.

Going deeper.

Electron's official security checklist, The Electron documentation has a security checklist page that enumerates every known configuration risk. Cross reference your app against it each time you bump your Electron version; the recommendations evolve as the framework and Chromium change.

Chromium sandbox deep dive, Understanding exactly what the OS sandbox does and does not prevent requires reading the Chromium sandbox documentation. In particular, understand that the sandbox blocks OS calls but not JavaScript level attacks, which is why contextIsolation and nodeIntegration are still necessary even with the sandbox on.

CSP Level 3, nonces and hashes, If your app uses inline scripts that you cannot eliminate (for example, a small inline bootstrap), CSP nonces (a random per load token) or hashes (a SHA 256 of the script content) let you allow specific inline scripts without the blanket. This is more advanced but eliminates the last loophole in.

Prototype pollution defense, The pitfall is one form of input attack. Another is prototype pollution via deeply nested object arguments passed over IPC. Research Object.freeze, JSON schema validation (via libraries like ajv), and structured cloning behavior in IPC to understand how to close that gap.

Bridge to rung 6: Now that the security posture is locked in, you can safely do the interesting OS work, opening files, showing dialogs, and launching shell operations, knowing that every IPC handler is validated, every new window attempt is intercepted, and a compromised renderer cannot escalate to the main process. Rung 6 covers the filesystem and OS integration APIs that make Electron feel like a real desktop app rather than a browser tab.


Part 10. Filesystem And Os Integration.

Filesystem and OS Integration: Dialogs, Paths, Shell, and Protocols.
The OS payoff: This is where your Electron app stops being a website and starts being software.

Tier: Intermediate Lesson handle: Build a working open edit save flow: a native file open dialog in main, file read/write against the proper userData location, an 'open in browser' link routed safely through shell.openExternal, and registration of a custom protocol with single instance handling.

Intuition.

Think about what separates a native desktop app from a browser tab. The browser tab can render beautiful UI and talk to servers, but it cannot open a Save File dialog, it cannot write to, it cannot intercept a deep link, and it cannot prevent two copies of itself from running at once. These capabilities are not cosmetic, they are the entire reason users install software instead of just bookmarking a URL.

Electron gives you access to all of them. But because the renderer is essentially a browser tab (Chromium, sandboxed, untrusted), every one of these OS operations lives in the main process. The renderer asks; main does the work; main returns the result. You already learned this protocol in rungs 3 and 4. Now you are filling in the most important category of "work main can do."

A useful analogy: imagine a hotel. The renderer is a guest, they can call the front desk and make requests. Main is the concierge, they have the keys, the contacts, and the authority. The guest never goes behind the desk themselves. They say "I need a file opened" and the concierge uses the right tool and reports back. The guest does not care whether the concierge called the bellhop or went personally; they just get the result.

This lesson covers five distinct OS capabilities:
Native dialogs, dialog.showOpenDialog, dialog.showSaveDialog: let the OS draw the file picker so you don't have to.
Canonical paths: never hardcode or; ask Electron where things actually live on the current machine and OS.
File I/O off the UI thread, using Node's from main and returning results over IPC.
Shell integration, shell.openExternal and shell.openPath: hand URLs and files back to the OS respectfully, with mandatory validation.
Custom protocols and single instance locking, register deep links and prevent two app windows from fighting over them.

What's Actually Happening.

The Dialog APIs.

is an async call into the OS's native file picker machinery. On macOS it summons an NSOpenPanel; on Windows it triggers IFileOpenDialog (the modern COM shell dialog); on Linux it calls GTK or Qt depending on the desktop environment. You get back a Promise that resolves to. The path strings are absolute, native format paths, backslashes on Windows, forward slashes on macOS/Linux.

dialog.showSaveDialog works identically but returns. Note the singular: you get one path or nothing.

Both dialogs are modal when given a BrowserWindow argument. Pass null or omit the window to get a floating dialog, fine for quick tools, wrong for most apps because the user can interact with the window behind it.

The filters option accepts an array of objects. Extensions are strings without the dot. The OS uses this to pre filter the file picker.

app.getPath, The Only Safe Way to Locate Directories.

Electron exposes where name is a semantic key. The important ones:

Never hardcode paths. is wrong on a machine where the user profile lives on a network share, on a non English Windows, or on any non Windows OS. always returns the right location. Check the current Electron docs to confirm the exact resolution per platform for any key you rely on.

The userData directory is especially important. Its path is derived from, which reads from your package.json. If you change your app's name after shipping, existing users' data will be in the old location. Ship the name you intend to keep.

File I/O: fs/promises in Main, Results Over IPC.

The renderer cannot use fs directly (and should not, even with, that was rung 5). Main reads and writes files using Node's module, then returns results over IPC channels established through the preload.

The important pattern is that ipcMain.handle is async, so you can await fs.readFile and fs.writeFile directly inside the handler. Errors bubble back to the renderer as rejected promises on the invoke side, wrap them in try/catch in both main and renderer.

Encoding matters. returns a string. Without the encoding argument it returns a Buffer. For text files you almost always want the string. For binary files (images, PDFs), keep the Buffer and convert or write it as is.

shell.openExternal and shell.openPath.

hands a URL string to the OS's default handler. For URLs that means the default browser. For that means the default email client. For it opens in the default file viewer. It is the correct way to open links in the user's browser from within your app.

opens a file or directory in whatever the OS considers appropriate, Finder on macOS, Explorer on Windows, Nautilus on GNOME, etc.

Both are powerful and both are dangerous. A renderer controlled string that flows into shell.openExternal without validation is a one line exploit: an attacker who can run JavaScript in the renderer can open or URLs that exfiltrate data or run code. The fix is mandatory allowlist validation in main before every call. You will see the pattern in the workflow below.

Custom Protocols (Deep Links).

Registering a custom scheme, for example, lets the OS route URLs with that prefix to your app. When a user clicks in a browser, email client, or Slack message, the OS launches (or focuses) your app and passes the URL to it.

Protocol registration has two parts:

Privileged scheme registration (before app is ready):

Handler registration (after app is ready):

On macOS, deep links arrive via the event on app. On Windows and Linux they arrive as command line arguments, the URL is when the app is launched cold. Both paths need handling.

Single Instance Locking.

If the OS launches your app a second time to handle a deep link, you don't want two windows. returns true if this instance is the primary, false if another instance is already running. When it returns false, quit immediately. The primary instance receives the event with the command line arguments from the attempted second launch, use those arguments to handle the deep link in the already running window.

The Workflow (Copy This).

This workflow builds a complete open edit save flow from scratch. It assumes you have a working app from rungs 1, 5: a main process, a preload script that exposes an api object via contextBridge, and a renderer that talks to main via window.api.

1. Add IPC channels to the preload

Notice that openExternal goes through IPC rather than calling shell in the preload directly. This is deliberate: the URL is validated in main before any OS action is taken. Never call shell.openExternal from the preload.

2. Set up single instance lock and protocol registration in main (top of file, before app ready)

3. Create the window and register IPC handlers after app is ready

4. Register the IPC handlers

5. Wire up the renderer

Produce the Artifact.

Below is the complete main.js that composes everything above. This is your reference implementation, copy it, strip the parts you don't need, and build from here.

Pitfalls.
Calling dialog or shell from the renderer.

Mistake: Importing electron in the renderer or preload and calling dialog.showOpenDialog or shell.openExternal directly.

Fix: These APIs only work in the main process. The renderer has no access to them even if it tries to import them, in a sandboxed renderer returns an empty object. Always route through IPC. If you are confused about where something runs, re read rung 2.
Forgetting to validate IPC arguments before filesystem access.

Mistake:

Fix: Always validate. A renderer supplied filename of would write to the user's SSH authorized keys. Use isValidFilename (or your own equivalently strict check) and resolve the path relative to a fixed root like. Never trust renderer supplied absolute paths for writes.
Passing a BrowserWindow that might be null to dialog.

Mistake:

Fix: Guard before calling:

On macOS, app stays alive after all windows close. Your IPC handler might be invoked when no window exists. A null window means a floating dialog, usually acceptable, but be aware of it.
Using shell.openExternal without protocol validation.

Mistake:

Fix: Parse the URL and validate the protocol against an allowlist before calling openExternal. This is not paranoia, any XSS in the renderer, any injected content, any compromised dependency that reaches this handler can exploit an unvalidated openExternal. The allowlist should contain only the protocols your app legitimately needs, typically just and maybe.
Hardcoding paths.

Mistake:

Fix: Use. This is portable across Windows, macOS, and Linux, respects the XDG base directory specification on Linux, and places files where the OS expects per user app data to live. The path above breaks on Windows (different conventions), might break on systems where XDG CONFIG HOME is customized, and can cause confusion with system administrators.
Skipping single instance lock when using custom protocols.

Mistake: Registering a custom protocol but forgetting. On Windows/Linux, the OS launches a new app instance to handle the deep link. Without the lock, the user ends up with two windows; both handle the link; neither focuses correctly.

Fix: Always pair custom protocol registration with single instance locking. They are a mandatory pair on Windows and Linux. On macOS, the event fires on the existing instance automatically, but the lock is still good practice for the general case.
Registering the protocol handler before app is ready (wrong API).

Electron has two different protocol APIs and they are not interchangeable:
protocol.registerSchemesAsPrivileged must be called before. It registers the scheme with Chromium at startup.
protocol.handle (or protocol.registerFileProtocol in older versions) must be called after. It registers the Node side handler.

Mistake: Calling protocol.handle at the top level, before app is ready. You will get a runtime error.

Fix: Follow the pattern in the workflow: registerSchemesAsPrivileged at module scope, protocol.handle inside the whenReady callback.
Assuming file read/write errors are always ENOENT.

Mistake: Catching all filesystem errors as "file not found":

Fix: Distinguish error codes. ENOENT (no such file) is expected and often fine, return null or a default. EACCES (permission denied) and ENOSPC (disk full) should surface to the user. Other errors should be logged and re thrown. At minimum:
Cross platform path separator assumptions.

Mistake:

Fix: Always use path.join, path.dirname, path.basename, path.extname, and related utilities from Node's path module. Never split or join paths with string operations. On Windows, path.sep is; on POSIX it is. path.join handles both.
Writing to app.getPath('userData') without ensuring the directory exists.

Mistake: Calling fs.writeFile to a path inside userData that includes a subdirectory you created conceptually but never actually made. The write fails with ENOENT even though you specified.

Fix: Call before writing. is idempotent, it succeeds whether or not the directory already exists.

Terms Used.

An async Electron API that invokes the OS's native file open picker and returns a promise resolving to.

Invokes the native file save picker. Returns.

Returns the platform appropriate absolute path for a semantic location (userData, documents, temp, etc.). The only correct way to locate OS standard directories in Electron.

userData
The per user, per application data directory. The safe place to write config files, local databases, and cached state. Its path includes the app name.

Passes a URL to the OS's default handler. For URLs, opens the default browser. Must be called from main with validated input.

Opens a file or directory in the OS's default application (Finder, Explorer, etc.).

Called before app is ready. Registers custom URI schemes with Chromium's internal security model so they are treated as secure standard schemes.

Called after app is ready. Registers a Node side handler function for a custom URI scheme. The handler receives a Request object and must return a Response.

Returns true if this is the first instance of the app. If another instance is already running, returns false and that other instance receives the event. The correct response to false is.

event
Fired on the primary app instance when a second launch is attempted. The event receives the command line arguments of the attempted second instance, used to handle deep links passed via argv on Windows/Linux.

event (macOS)
Fired on the app when the OS routes a custom protocol URL to it. The URL is the first argument. Must call to consume it.

Path traversal
An attack where a renderer supplied filename like escapes the intended directory. Prevented by validating filenames before joining them to a base path.

Protocol allowlist
A set of allowed URI schemes (e.g., ) used to validate URLs before passing them to shell.openExternal. Blocks attempts to open, or other dangerous schemes.

ENOENT
Node.js filesystem error code meaning "no such file or directory." The only filesystem error that should routinely be swallowed and converted to a null/default value response.

Node's built in promise based filesystem module. The modern replacement for callback style fs. Imported as or.

Going Deeper.

This lesson gave you the OS primitives that make desktop apps feel real. The next layer is native UI: application menus, context menus, system tray icons, and desktop notifications. Those surfaces also live in main and are triggered via IPC from the renderer, the same architecture you practiced here, applied to native chrome instead of native file operations.

Rung 7 preview: You will build a real application menu (with platform aware roles like quit and hide), a tray icon that persists when the window is closed, and a right click context menu triggered from the renderer. The payoff is an app that feels genuinely native on each platform rather than like a web page in a frame.

Before moving on, verify the following:
Opening a file via dialog.showOpenDialog works and displays content in the renderer.
Saving a file via dialog.showSaveDialog writes to disk and confirms the path back.
Writing and reading via / lands in.
Clicking a link triggers in main, which opens the browser.
A non URL is rejected by the allowlist with a thrown error.
Launching the app a second time (while it's already running) does not open a second window.
On macOS, a URL clicked in Safari focuses the existing window.


Part 11. Native Ui Menus Tray Notifications.

Native UI Surfaces: Application Menus, Context Menus, Tray, and Notifications.
Dress the part: Give your app the native chrome users expect, menus, tray, and notifications built in main and wired to real actions over IPC.

Tier: Advanced Lesson handle: Add a platform correct application menu (with working accelerators and roles), a right click context menu, a tray icon with show/quit actions, and a native notification whose click focuses the window, all wired to real app actions over IPC.

Intuition.

Think about the difference between a website you pinned to your taskbar and an app that was actually built for the desktop. The website has no menu bar, no right click options that make sense, no tray icon when you minimize it, and no notifications that feel like they belong to the OS. It's a tourist in the wrong country, technically present but not participating in the culture.

A real desktop app speaks the OS's native language. On macOS, there is always an application menu anchored to the left side of the menu bar. On Windows, the menu lives inside the window frame. Right clicking on a list item opens a menu that knows what you right clicked on. Closing the window doesn't kill the app, a tray icon sits in the corner of the screen, ready to show you again. A notification appears in the OS notification center and, when clicked, brings your window forward.

Electron gives you the tools to build all of this. But here is the key rule you need to internalize before writing a single line: menus and tray live in the main process, not in the renderer. The renderer can trigger them via IPC, "the user right clicked row 42, please show a context menu", but main is the one who constructs the Menu object, calls popup, and handles the result. This keeps the UI surface in the trusted process where it belongs, and it respects the process split you learned in rungs 1 and 2.

The analogy: your renderer is a waiter. It takes orders from the customer (the user) and relays them to the kitchen (main). The kitchen builds the meal. The waiter never touches the stove.

What's Actually Happening.

The Menu API.

Electron's Menu class lives in the main process. You build a menu by passing an array of MenuItemConstructorOptions to. Each item can be a normal clickable item, a separator, a submenu, a checkbox, or a radio button. The result is a Menu instance. There are two distinct uses:
Application menu: Sets the global menu bar. On macOS this appears in the system menu bar. On Windows and Linux it appears inside each BrowserWindow that has autoHideMenuBar set appropriately.
Context menu: Pops up a floating menu at a position, typically in response to a contextmenu event from the renderer.

Roles.

Menu items can have a role string, things like, (macOS only), etc. When you assign a role, Electron uses the platform's native implementation of that action, complete with the correct label in the user's language, the correct keyboard accelerator for the platform, and the correct system behavior. You do not write a click handler for a role item, Electron handles it.

This is important because on macOS  and on Windows  have different conventional shortcuts, and the native role handles this for you. Using roles wherever possible is the idiomatic Electron way.

Accelerators.

For custom items (not roles), you can specify an accelerator string like or. Electron maps CmdOrCtrl to Cmd on macOS and Ctrl on Windows/Linux, which is almost always what you want. The accelerator is global, it fires even if your BrowserWindow doesn't have focus (as long as the app is focused), which is why menu level shortcuts are handled in main rather than with addEventListener in the renderer.

The macOS App Menu Convention.

On macOS, the first menu in the application menu template must be the app menu, the one named after your application. This menu must contain at minimum the, and roles. If you skip this, your app will look broken to macOS users. On Windows and Linux there is no such structural requirement.

The idiomatic pattern is:

The spread with is the canonical way to conditionally include platform specific menus.

Context Menus, The IPC Handshake.

The renderer cannot call directly (it does not have access to the Menu class from the main process module). The flow is:
The renderer listens for contextmenu events on elements of interest.
It sends an IPC message to main with enough context to know what was right clicked (e.g., a row ID, a file path).
Main builds a Menu from a template, with click handlers that perform the appropriate action.
Main calls.

The menu appears at the cursor position (Electron figures this out automatically from popup's internal cursor tracking when no x/y is provided explicitly, or you can pass them from the renderer's MouseEvent).

Tray.

Tray is a main process class that creates a system tray icon (Windows/Linux) or a menu bar icon (macOS, note: macOS calls it the "menu extras" area, not a "tray"). You instantiate it with the path to a native image:

On macOS, use a template image (a monochrome PNG with a transparent background, following Apple's naming convention with Template in the filename) so the icon automatically adapts to dark/light mode. On Windows, use a file. Using gives you a cross platform way to load icons.

A Tray instance has a context menu (set with ) and event handlers like and. On Windows, the canonical UX is that a single click shows/hides the window; on macOS, a click opens the context menu (single click rarely focuses a window in macOS menu bar convention).

The tray must be stored in a variable that persists for the app's lifetime (not a local variable that gets garbage collected). A common bug is putting in a function scope without holding the reference, the tray disappears seconds later.

Notifications.

Notification is a main process class (there is also a web Notification API available in the renderer, but the Electron main process version gives you more control and consistent behavior across platforms). You instantiate and show it:

On macOS, notifications require the app to be signed (or running in development mode) and respect system Do Not Disturb settings. On Windows, notifications come from the Windows Action Center and require an AppUserModelId to be set for production apps (this is handled automatically by packaging tools like ). Linux support depends on a running notification daemon (libnotify). Verify current platform requirements in the Electron docs, they shift between versions.

The Workflow (Copy This).

This procedure builds the four native surfaces from scratch in a working Electron project that already has a main.js, a preload script, and a renderer. It assumes you have the security baseline from rung 5 in place (, sandbox, no nodeIntegration).

1. Set up constants and imports at the top of main.js

2. Build and set the application menu

Create a buildAppMenu function and call it after:

Call it:

3. Expose the context menu trigger in the preload

Your preload script needs to expose a method the renderer can call when it detects a right click. Add this to your existing contextBridge.exposeInMainWorld call:

4. Build the context menu handler in main

5. Wire up the context menu in the renderer

6. Build the tray

7. Keep the app alive when all windows are closed (tray apps)

By default, Electron quits when all windows are closed. A tray app should stay alive. Override the event:

8. Add a native notification with window focus on click

Create a helper in main:

Expose it via an IPC handler so the renderer can trigger notifications:

Add to preload:

Trigger from renderer:

Produce the Artifact.

Below is the complete main.js skeleton incorporating all four surfaces. Drop this into a fresh project (with a preload and renderer already in place) and fill in your app specific logic:

And the matching preload.js additions:

Pitfalls.
Storing the Tray in a local variable (the "ghost tray" bug).

The mistake:

The tray icon appears for a moment and then vanishes, V8 collected the object.

The fix: Declare at module scope and assign to it inside buildTray. Never store a Tray instance in a local variable.
Calling on in a tray app.

The mistake: Leaving the default handler in place (which calls on Windows/Linux). The user closes the window expecting to go to tray, and the app dies.

The fix: Listen for and either do nothing (Windows/Linux tray app) or call only on macOS. Combine this with overriding the window's close event to hide instead of destroy:
Forgetting on the renderer's contextmenu event.

The mistake: Sending the IPC message but not calling. The browser's own context menu (with "Inspect Element", etc.) appears on top of or instead of yours.

The fix: Always call before or after sending the IPC:
Building the application menu before.

The mistake: Calling at the top level of main.js, before app is ready. This causes errors on some platforms.

The fix: Always call buildAppMenu inside.
Skipping the macOS app menu (first menu must be the app name).

The mistake: Starting the template with on macOS. macOS replaces the first menu's label with your app name anyway, meaning your "File" label becomes the app name, and users lose all the standard macOS quit/hide/services items.

The fix: Always conditionally prepend the macOS specific app menu using.
Using hardcoded as an accelerator instead of.

The mistake: Writing. On macOS, users expect.

The fix: Use (or, both work). Electron maps this to the correct modifier per platform.
Trying to in the renderer.

The mistake: Importing Menu in renderer.js. The renderer only has access to what you expose through the preload's contextBridge. in the renderer either throws (with ) or returns a limited subset of APIs.

The fix: Keep all Menu, Tray, and Notification code in main. Send IPC from the renderer to trigger them. If you find yourself importing main process modules in the renderer, that is a sign you need to move the logic to main and wire it via IPC.
Expecting notifications to work without an AppUserModelId on Windows.

The mistake: Testing notifications in development (where Electron sets a default AppUserModelId automatically) and assuming they will work the same in a production build. In a packaged Windows app, the AppUserModelId must match the one registered by your installer, or notifications silently fail.

The fix: Use or for packaging, they handle AppUserModelId registration correctly. Verify the current guidance in the Electron and electron builder docs before shipping; this is an area that has changed across Windows versions.

Terms Used.

Menu (electron.Menu): The main process class used to construct both the application menu bar and popup (context) menus. Built from a template array of MenuItemConstructorOptions.

MenuItemConstructorOptions: The plain JavaScript object describing a single menu item. Key properties: label, role, accelerator, click, type (, ), submenu.

Role: A string value on a menu item that delegates to Electron's built in, platform native implementation of a common action (e.g., ). Using roles gives you correct labels, shortcuts, and behavior without writing any click handler.

Accelerator: A keyboard shortcut string assigned to a custom menu item (e.g., ). Fires globally within the focused application, handled by the main process.

Application menu: Sets the global menu bar for the application. Appears in the macOS system menu bar or inside each window on Windows/Linux.

Context menu: A floating menu shown at the cursor position in response to a right click, built in main and triggered via IPC from the renderer.

Tray (electron.Tray): A main process class representing a system tray icon (Windows/Linux) or menu bar icon (macOS). Must be stored at module scope to avoid garbage collection.

Template image: A macOS convention for tray/menu bar icons, a monochrome PNG with transparent background, typically named with Template in the filename (e.g., iconTemplate.png). macOS automatically inverts it for dark/light mode.

app.isQuitting: A custom flag (not a built in Electron property) used to distinguish between "user closed the window" (hide to tray) and "app is actually shutting down" (allow the window to be destroyed). Set in the event.: An app event that fires when every BrowserWindow has been closed. The default handler quits on Windows/Linux but not macOS. Tray apps override this to stay alive.

Notification (electron.Notification): A main process class that shows a native OS notification. Supports a click event for bringing the app window to focus when the user clicks the notification.

nativeImage: A main process module for loading image files as Electron compatible image objects, used for tray icons, notification icons, dock badges, and window icons.

Dock (macOS): The macOS application launcher bar. Electron exposes app.dock for setting badges, bouncing, and setting the dock icon programmatically. Separate from the tray/menu bar icon.

Going Deeper.

With your app now wearing proper native chrome, a menu bar that feels right on every OS, a context menu that knows what you right clicked, a tray icon that keeps the app alive, and notifications that bring users back, you have closed the gap between "Electron app" and "desktop app." The next challenge is getting that app off your machine and onto everyone else's.

What to study next:
How turns your source directory into a platform specific installer (, ).
The asar archive format and why it matters for load performance and file access.
Code signing certificates and why macOS Gatekeeper and Windows SmartScreen will block your unsigned app.
's publish configuration as the foundation for the auto update system in rung 9.

Bridge to rung 8: A menu item that says "Check for Updates" wired to an IPC call into main is the canonical UI entry point for the update system, but what main does with that call depends entirely on the packaging and signing infrastructure that rung 8 establishes. Build that first.


Part 12. Packaging And Code Signing.

Packaging and Distribution: electron builder, Installers, and Signing.
From source to shelf: Turn your working Electron app into a signed installer a real user can download and run.

Tier: Advanced Lesson handle: Configure electron builder to produce a signed installer for at least one platform from a clean checkout, correct app id and metadata, asar packaging, and a documented signing step, and verify the installed app launches outside the dev environment.

Intuition.

Imagine you have baked the world's best cake in your home kitchen. It tastes perfect when you eat it right there, surrounded by all your familiar equipment, the right ambient temperature, your own oven calibrated just so. Now a friend asks you to ship it across the country. That is an entirely different problem. The cake needs to be boxed, sealed, labeled, inspected by food safety regulators, and wrapped in packaging that survives a courier truck.

Distributing an Electron app is exactly that transition. is eating the cake at home. Packaging is boxing it. Code signing and notarization are the food safety inspection. An installer is the shipping container.

Each step in the chain exists for a reason. The packaging step bundles your source, Node modules, and Electron's own Chromium+Node binary into a self contained directory that runs without any development tools installed. The asar archive compresses that source into a single file so users do not see thousands of raw files on their filesystem. The code signature tells the operating system that a real, identified developer built this binary and that it has not been tampered with since. The installer takes that signed, packaged directory and writes it to the user's machine in the correct platform native way, a drag to Applications on macOS, an NSIS or Squirrel on Windows, a or on Linux.

Skip any step and something breaks: unsigned macOS apps are quarantined by Gatekeeper; unsigned Windows apps trigger SmartScreen warnings that most users abort on; unpackaged source leaks implementation details and loads slowly. The whole chain is mandatory for a trustworthy, installable app.

What's actually happening.

electron builder's job.

is the community standard tool for this pipeline. It does several distinct things in sequence when you run:
Compiles/transpiles (optional, if you've set up a beforeBuild hook or a separate build step).
Installs production dependencies only into a temporary staging area, rebuilding any native addons for the target platform and architecture.
Packs source into an archive (by default). This archive is a tar like, read only virtual filesystem that Electron can open natively, it is not a real directory on disk.
Copies Electron's pre built binaries (downloaded and cached from GitHub releases) into the output directory, embedding your app.
Signs the resulting binary and all bundled helpers (on macOS and Windows) using your certificates.
Wraps everything in a platform installer, + for macOS, NSIS for Windows, // for Linux.
Notarizes (macOS only, as a separate async step) by uploading the signed app to Apple's servers and stapling the ticket.

The configuration lives in package.json under a key, or in a standalone / file. Both are equivalent; the package.json approach is more common for smaller projects.

What one invocation does, in order.

The asar archive.

files deserve their own paragraph because they cause the single most common packaging bug.

An is a flat virtual filesystem. Electron's fs module can read files inside it transparently, just works. But native modules that call into actual OS filesystem APIs cannot. Any native addon, any file that needs to be written at runtime, any file that a child process executes directly, all of these must be excluded from asar and placed in an app.asar.unpacked directory alongside it. electron builder handles this via the asarUnpack config key.

Similarly, if your app reads its own source to do something clever (self patching, dynamic require of arbitrary paths), that will break inside asar. Design around it.

Native dependency rebuilds.

If your app uses a native Node addon (sqlite3, better sqlite3, sharp, canvas, etc.), the binary compiled during targets your development machine's Node version and architecture. Inside an Electron app, the native addon must target Electron's embedded Node ABI, a different version. electron builder uses (formerly ) to recompile native addons against the correct headers before packaging. This happens automatically if you have configured electron builder correctly, but it requires the native build toolchain (Xcode on macOS, on Windows, on Linux) to be present.

Code signing: why the OS enforces it.

Modern operating systems treat unsigned executables as presumptively hostile:
macOS Gatekeeper blocks any app that is not signed by an Apple registered Developer ID certificate. Even if the user clicks through the warning, on Apple Silicon, unsigned apps may simply not run. Notarization, submitting the signed app to Apple's servers for malware scanning and receiving a ticket stapled to the binary, is an additional requirement for distribution outside the Mac App Store.
Windows SmartScreen shows a full screen blue warning for unsigned installers. The warning disappears only after enough users have run the same signed binary to build reputation with Microsoft. Without a signature, this warning is permanent and most users will not proceed.
Linux distributions do not enforce signing at the OS level in the same way, but package repositories ( for apt, for dnf) sign their repository metadata, and AppImage supports optional signing.

A code signing certificate is not the same as a TLS certificate. On macOS you need an Apple Developer ID Application certificate (requires a paid Apple Developer Program membership). On Windows you need a Code Signing Certificate from a CA in Microsoft's trusted list, traditionally OV (Organization Validation) or EV (Extended Validation) certificates; EV certificates skip the SmartScreen reputation building period. The exact requirements, costs, and enrollment steps change; verify the current requirements in Apple's and Microsoft's developer documentation before you start.

Notarization on macOS.

Notarization is a two phase process:
You submit the signed or to Apple's notary service (via notarytool or electron builder's built in support) using your Apple ID credentials or an App Store Connect API key.
Apple's servers scan the submission and, if it passes, return a notarization ticket.
You staple that ticket to the so users can verify notarization offline.

electron builder can do steps 1, 3 automatically if you supply the right credentials. The submission is asynchronous, it can take anywhere from under a minute to several minutes. Treat notarization time as part of your release pipeline's wall clock cost.

The workflow (copy this).

These steps assume a project that already runs under. Adjust paths to match your structure.
Install electron builder.

Add convenience scripts to package.json:

prevents accidental uploads during local builds. You will override this in CI.
Add the build configuration.

In package.json, add a key (or create ):

Key fields to get right:
appId, reverse domain format, unique, used by auto updater and OS for app identity. Do not change this after shipping.
productName, what users see in Finder, taskbar, etc.
files, glob patterns for what to include. Be deliberate: excluding test files and dev only assets reduces installer size., almost always what you want.
asarUnpack, list native addons and runtime written files here.
Create the macOS entitlements file.

macOS requires an entitlements plist when using hardened runtime. Create:

Chromium's JIT compiler requires. The exact set of entitlements you need depends on your app's capabilities, check Apple's current documentation for the full list and what each enables.
Set up signing credentials as environment variables.

Never commit credentials to version control. electron builder reads signing configuration from environment variables:

macOS:

Windows (on a Windows machine or CI):

In CI (GitHub Actions, etc.), store these as encrypted repository secrets.
Run a build.

Output lands in. Inspect it:
Verify the installed app launches outside dev.

Do not test by double clicking from Finder while in your project directory. That still has access to your local node modules. Instead:
Install from the, drag to.
Open from.
Confirm it launches and the core features work.
On Windows, run the NSIS installer, then launch from Start Menu.
On Linux, the and run it from a different directory.

If the app fails to launch from the installed location, the most common culprits are:
A path computed relative to dirname that breaks inside asar.
A native module not listed in asarUnpack.
A missing file that was excluded from the files glob.
Document the signing step in your repo.

Add a RELEASING.md or a section in your existing docs that describes:
Which certificate type is required for each platform.
Which environment variables must be set before.
How to export the certificate from Keychain / Windows Certificate Store.
The notarization step and expected turnaround time.

This documentation is the difference between "only one person can ship" and "any team member can ship."

Produce the artifact.

Here is a minimal but complete (equivalent to the JSON above, preferred by many teams for readability) and accompanying CI snippet. Fill in your values where indicated.:

(abbreviated):

What this does: on every tag push matching, build the app on all three platforms in parallel, sign and notarize, and upload the artifacts to a GitHub Release. The config in tells it where to upload; GH TOKEN authorizes the upload., see the file in step 3 above. Commit this to version control; it is not a secret.

Pitfalls.
Wrong appId or productName after shipping.

The appId is baked into the OS's understanding of your app's identity. On macOS it ends up in the bundle's Info.plist. On Windows it is used by the installer to find the previous installation. If you change it between versions, the update system will not recognize the old installation, and users may end up with two copies. Set it once, set it correctly, never change it.

Fix: treat appId like a database schema, migration is painful. Choose the reverse domain form of a domain you own before your first release.
Native module not in asarUnpack, app crashes on launch.

Symptom: the app starts fine in development, but immediately crashes or shows an error about a missing native binding after installing from the or.

Fix: add the native module's directory to asarUnpack. For example:

electron builder will place these files in next to app.asar, and Electron knows to look there.
dirname paths break inside asar.

Code like works in development. Inside asar, dirname resolves to a path within the asar archive. If you then pass that path to a native API that tries to open the file on the real filesystem, it fails, the file is inside a virtual archive, not on disk.

Fix: for files that need to be accessible to native APIs, place them in via the extraResources config key and access them via process.resourcesPath:

Or exclude them from asar via asarUnpack.
Signing credentials not set, build silently skips signing.

electron builder will complete the build without signing if credentials are not present, unless you explicitly enable. An unsigned build looks fine locally but will be blocked on the user's machine.

Fix: add to your build config. This makes the build fail loudly rather than produce an unsigned artifact. In local development where you do not have certs, you can override with to explicitly opt out.
Notarization times out in CI.

The notarization submission is an HTTP call to Apple's servers with an asynchronous polling loop. If Apple's servers are slow, the CI job may hit its timeout.

Fix: configure a longer timeout in your CI job. electron builder's notarize config has a timeout option, check current docs for the parameter name and unit. Alternatively, structure your pipeline so that notarization is a separate job that can retry independently.
Windows build on macOS cross compilation fails for native modules.

electron builder can produce a Windows from a macOS machine for pure JS apps. As soon as you have a native addon, cross compilation breaks, the native build toolchain needs to target the correct OS.

Fix: build Windows targets on a Windows runner (GitHub Actions ). The matrix strategy in the CI snippet above handles this correctly.
files glob includes dev only files, installer is gigantic.

If you use a wildcard like without exclusions, your installer will include, test fixtures, large dev assets, etc.

Fix: be explicit. List only the directories your production app actually needs. Use electron builder's ignore patterns or adjust files globs. Measure installer size before and after each dependency you add, it is easy for installers to balloon to hundreds of MB.
Forgetting to update version in package.json before building.

The installer filename, the auto updater feed, and the About dialog all derive from package.json's version. Shipping two releases with the same version breaks the auto updater.

Fix: automate version bumping as part of your release process ( or a release tool like / ). Tie your CI trigger to a git tag that matches the version.

Terms used.

asar, Electron's proprietary archive format (similar conceptually to a but with fast random access). Your app's source is packed into app.asar at build time and read transparently at runtime. Native files that cannot live inside it go into.

asarUnpack, An electron builder config key listing glob patterns of files that should be extracted from the asar archive and placed in so native code can access them on the real filesystem.

appId, The unique reverse domain identifier for your app (e.g., com.acme.myapp). Used by the OS, the installer, and the auto updater to identify your application across versions. Do not change after shipping.

productName, The human readable name displayed in Finder, taskbar, Start Menu, etc. Can be changed between versions; does not break updater identity.

code signing, Attaching a cryptographic signature (backed by a CA issued certificate) to a binary so the OS and the user can verify the publisher's identity and confirm the binary has not been modified.

Developer ID Application certificate, The Apple issued certificate required to sign macOS apps for distribution outside the Mac App Store. Requires a paid Apple Developer Program membership.

Code Signing Certificate (Windows), A certificate from a Microsoft trusted CA that allows you to sign Windows executables and installers. OV or EV type; EV skips SmartScreen reputation building.

Gatekeeper, macOS's mechanism that checks the signature and notarization status of downloaded apps before allowing them to run.

notarization, Apple's additional requirement beyond code signing: you submit the signed or to Apple's servers, they scan it, and return a ticket you staple to the binary. Required for macOS distribution since macOS Catalina.

stapling, Embedding the notarization ticket into the so users can verify notarization offline without querying Apple's servers.

SmartScreen, Windows Defender's mechanism that warns users about unsigned or low reputation executables.

hardened runtime, A macOS security mode that restricts an app from using potentially dangerous runtime behaviors (JIT compilation, loading unsigned libraries, etc.) unless explicitly granted via entitlements. Required for notarization.

entitlements, A macOS plist file listing the capabilities your app needs that would otherwise be blocked by hardened runtime (e.g., for Chromium's JIT).

NSIS, Nullsoft Scriptable Install System. The most common Windows installer format used by electron builder. Produces a single that installs the app into Program Files.

AppImage, A Linux distribution format that packages the app and all its dependencies into a single executable file that runs on most Linux distributions without installation.

@electron/rebuild, A tool (formerly ) that recompiles native Node addons against Electron's embedded Node ABI headers. electron builder invokes it automatically during packaging when native modules are present.

forceCodeSigning, An electron builder config flag that causes the build to fail if signing credentials are not present, rather than silently producing an unsigned binary.

CSC LINK / CSC KEY PASSWORD, Environment variables electron builder reads for the code signing certificate path/data and its password. Never commit these values.

publish provider, electron builder's mechanism for uploading release artifacts. github uploads to GitHub Releases and generates the update feed consumed by the auto updater in rung 9.

Going deeper.

Now that your app can be installed by a real user, the logical next problem is keeping that installed app up to date without asking users to manually download a new installer every time you ship a fix. That is what rung 9 covers.

What to study next:
The electron builder documentation for your target platform's signing options, certificate types, the mac.identity vs mac.notarize config split, and Windows EV certificate hardware token requirements. These details change; always read the current docs rather than tutorials., the companion package to electron builder that reads the update feed generated by. Understanding the latest.yml / files that electron builder produces will make rung 9 much clearer.
The concept of universal macOS binaries, a single containing both arm64 and x64 slices, and when to prefer separate per arch builds versus a universal binary. electron builder supports both via the universal target.
Delta updates: electron updater can produce binary diffs so users only download what changed, not the full installer. This is configured at publish time and has implications for how you structure your asar output.

Bridge to rung 9: The publish key in your does two jobs, it uploads the installer and generates a feed file (latest.yml) that the running app polls to discover new versions. Rung 9 picks up exactly there: how the installed app reads that feed, downloads the update in the background, and presents a safe restart to upgrade flow to the user without destroying their trust.


Part 13. Auto Update Pipeline.

Auto Update: Channels, Staged Rollouts, and Safe Upgrade UX.
Push new versions to installed users: Wire the check download apply loop so your app can heal itself without user intervention, and without breaking their trust.

Tier: Expert Lesson handle: Wire end to end auto update into the signed app from rung 8: publish an update artifact + metadata to a feed, have the app detect and download it, surface a "restart to update" prompt, and verify a real version upgrade, with signature verification intact.

Intuition.

Imagine you ship a physical product, a smart thermostat. Once it leaves your warehouse you can never physically touch it again. But if you built a firmware update mechanism into it, you can silently fix bugs, patch security holes, and add features while the device sits on someone's wall. The firmware updater checks a known server URL, compares the installed version number against what the server advertises, downloads a signed binary if a newer one exists, and swaps it in on the next reboot. The homeowner never opens a browser, never downloads a zip file, never runs an installer.

Auto update for Electron works exactly like that thermostat firmware mechanism, except you have the additional complexity of three very different operating systems and the trust model of code signing holding the whole thing together.

The loop has exactly three beats:
Check: The running app periodically asks a URL "is there something newer than me?" The server replies with a manifest (a structured JSON file) describing the latest version.
Download: If a newer version exists, the updater downloads the installer or delta package in the background, invisibly, while the user keeps working.
Apply: At a moment the app chooses, usually when the user quits, or after they click a "Restart to Update" button, the installer swaps the old binary for the new one and relaunches.

Everything else, channels, staged rollouts, rollback, UX dialogs, is layering on top of that three beat loop. Understanding the loop first makes every subsequent concept obvious.

What's Actually Happening.

The Two Layers: autoUpdater vs.

Electron ships a built in autoUpdater module in the main process. On macOS it wraps the system native Squirrel.Mac framework. On Windows it wraps Squirrel.Windows. On Linux there is no native Squirrel binding, the built in module does essentially nothing useful.

In practice, almost no production Electron app uses the raw autoUpdater directly. Instead, teams use, a library that ships as part of the ecosystem. wraps the native module on macOS and Windows, provides its own cross platform download engine, adds Linux support, implements staged rollouts, differential updates, and a richer event API. It is the de facto standard. This lesson focuses on; be aware the raw autoUpdater module exists and understand it is the lower layer.
Verify the current API against the electron builder documentation before shipping. The event names, config keys, and feed formats have evolved across major versions.

The Feed: What the Server Actually Serves.

When checks for updates, it fetches a feed, a structured file at a known URL that describes the latest release. The exact format depends on which provider you configure, but the canonical format for 's generic provider is a YAML file called latest.yml (or, ) that contains:
The version string
The filename of the installer/package
The file size in bytes
A SHA 512 hash of the installer file (this is what verifies integrity)
A cryptographic signature of the YAML itself (this is what verifies authenticity, and it only exists if you code sign)

A minimal latest.yml for a plain (non staged) release looks like:

When the running app fetches this YAML and sees a version newer than its own, it proceeds to download. Before it applies the update it verifies the SHA 512 hash of what it downloaded against the hash declared in the YAML. If code signing is configured, it also verifies the YAML's signature. This chain, signed YAML points to hashed binary, is how you know the update you're applying is genuinely from you and has not been tampered with.

This is why code signing is not optional for auto update. Without signing, an attacker who can intercept the YAML response (or who can write to your S3 bucket) can push arbitrary code to every installed user. The signature on the YAML ties the update to your private key. Rung 8 covered signing and notarization; rung 9 depends on it.

Providers: Where You Host the Feed.

supports several hosting providers out of the box. You configure one in your configuration:
GitHub Releases, the simplest for open source or small team apps. creates a GitHub Release and uploads the installer + YAML. The feed URL is constructed automatically from your repo.
Generic (S3 / any static host), you specify a base URL; appends to form the feed URL. Works with S3, GCS, Cloudflare R2, Backblaze B2, or any CDN fronting a bucket.
Keygen, Nuts, Hazel, self hosted or SaaS update servers that add authentication, analytics, and staged rollout logic on top of a static artifact store.
Electron Forge / Update.Electronjs.org, maintained by the Electron team, free for open source projects.

For a production commercial app the generic S3 provider is the most common choice: you control the bucket, you control the CDN, the feed URL never changes, and you can implement staged rollouts by overwriting latest.yml with a rollout aware manifest.
Always consult the current electron builder provider documentation. Feed URL formats, required bucket permissions, and YAML field names have changed across versions. Do not hardcode format details from tutorials older than six months.

The Main Process Lifecycle During an Update.

Everything in runs in the main process. The renderer never touches the updater directly; it communicates through IPC, exactly as rung 4 established.

When runs (or you call checkForUpdates and handle events yourself), the sequence is:
event fires.
The library fetches the feed YAML over HTTPS.
If the remote version is newer: fires with an UpdateInfo object, roughly:
Download begins silently in the background. fires periodically with bytes per second and percent complete.
When the download finishes and passes hash verification: fires.
At this point the update is staged. Nothing has been installed yet.
When you call, either immediately on or after user confirmation, the app quits, the installer runs, and the app relaunches at the new version.

If no update is available, fires. If anything goes wrong (network error, hash mismatch, signature failure), error fires.

The check download apply loop, with the events each step actually fires.

Delta Updates.

Downloading a 150 MB installer to deliver a 2 KB bug fix is wasteful. supports delta updates (also called differential updates) on Windows and macOS. When you publish, computes a binary diff between the previous and current installers and publishes a small file alongside the full installer. On update, downloads only the changed blocks. The full installer is a fallback if the delta path fails. You do not need to configure this explicitly, it is automatic when the blockmap files are present in the release.

Staged Rollouts and Channels.

Channels.

A channel is a named stream of releases. Common names are latest (stable), beta, and alpha. The feed file for each channel has a matching name: latest.yml, beta.yml, alpha.yml.

In config you specify a channel per publish target. In config in the app you specify which channel the installed copy is subscribed to. A user who opted into beta receives updates from beta.yml; everyone else stays on latest.yml. Channel selection is stored in the app's user data directory as a small JSON file.

The concrete pattern is: users who want early access run your app, navigate to Settings, toggle "Join Beta Program", which writes the channel preference to disk. From that point forward, is set before each checkForUpdates call.

Staged Rollouts (Percentage Rollouts).

Rather than shipping a new version to all users at once, you want to expose it to, say, 10% of your user base first, watch your error telemetry, and gradually widen the rollout. supports staged rollouts natively via the stagingPercentage field in the YAML feed:

When reads a stagingPercentage field, it generates (or reads from disk) a random number for this installation and compares it against the percentage. Only installations whose stored number falls within the percentage will treat this version as "available." The remaining 90% see as if the new version does not exist. When you are ready to widen the rollout, overwrite latest.yml with a higher stagingPercentage (or remove the field to ship to 100%). The random number is stable per installation, so a user who was in the 10% cohort stays in it; they do not randomly flip in and out.
The stagingPercentage mechanism is local client side randomization, not a server side feature flag. It is simple and effective for gradual rollouts but does not give you per user targeting or cohort analytics. For those, use a dedicated feature flag or update server.

Code Signing and Update Integrity.

The integrity chain is:

On macOS, Gatekeeper additionally enforces that the installed app bundle is notarized. On Windows, SmartScreen enforces that the installer has a valid Authenticode signature. If either check fails, the OS blocks the installation, not silently, but with a loud warning dialog that will cause most users to abort.

Without signing: can still check for updates and download, but on macOS the installer will be blocked, and on Windows users will see an "Unknown Publisher" SmartScreen warning. Treat signing as a hard prerequisite. Rung 8 covered obtaining certificates; here we assume they are already configured in.

The Workflow (Copy This).

This procedure assumes you have already completed rung 8: your app builds with, it is code signed and notarized, and you have a publish destination (GitHub Releases or an S3 compatible bucket).

Step 1: Install.

is a runtime dependency (not devDependency) because it runs in your packaged app.

Step 2: Configure the Publish Target in.

In your config (inside package.json or a separate ), add a publish section. Example for GitHub:

Example for a generic S3 compatible bucket:
Verify which provider fields are required in the current electron builder docs. Field names like channel and updaterCacheDirName have moved between versions.

Step 3: Wire the Updater in main.js.

Keep all updater logic in the main process. Do not import in preload or renderer.

Step 4: Expose Update Events Through the Preload.

Following the pattern established in rung 3, expose only what the renderer needs:

Step 5: Build the Update UI in the Renderer.

A minimal but complete update banner:

Step 6: Publish a Release.

Build and publish in one command (GitHub example, requires GH TOKEN env var set to a Personal Access Token with repo scope):

This builds the app, signs it, generates latest.yml (with SHA 512 hash), and uploads both the installer and the YAML to a new GitHub Release draft. After inspecting the release, mark it as published.
For the generic/S3 provider, uploads files to your bucket. Configure credentials via environment variables (e.g., AWS ACCESS KEY ID, AWS SECRET ACCESS KEY) or a provider specific config block. Consult the current electron builder docs for your provider, credential fields vary.

Step 7: Bump the Version and Publish an Update.

Change version in package.json (e.g., becomes ), make any code change, rebuild and publish:

Now run your installed app. Within the check interval (or immediately if you call checkForUpdates on app ready), it will discover in latest.yml, download it, and surface the "restart to update" prompt.

Step 8: Verify the Upgrade.

After clicking "Restart to Update":
The app quits.
The installer runs silently (on Windows, a Squirrel updater; on macOS, a zip extract).
The app relaunches.
Call in main and confirm it returns.
Check that the signature on the installed binary is still valid (on macOS; on Windows: right click the.exe becomes Properties becomes Digital Signatures).

Produce the Artifact.

Below is a self contained update module you can drop into any project. Save it as and call from main.js after the window is created.

Companion preload additions (merge into your existing preload):

Pitfalls.
Testing auto update on a dev build.

Problem: refuses to check for updates when running from (i.e., the app is not packaged). It detects and no ops. You call checkForUpdates and nothing happens.

Fix: Use to bypass the packaged check during development. You also need a file at the project root that mirrors your production publish config. This file tells the updater where to look. Never ship this file in production; add it to if it contains credentials.
Calling quitAndInstall too aggressively.

Problem: You call immediately in the handler without asking the user. The app abruptly quits mid work, destroying unsaved state. Users are angry.

Fix: Never auto quit without user confirmation. Store a flag  when fires, surface a non intrusive banner or badge, and only call quitAndInstall when the user explicitly clicks "Restart Now", or offer "Update on next launch" and call it in the handler.
Forgetting to handle errors.

Problem: The network is down, the bucket is inaccessible, the YAML is malformed. emits error but you have no listener. In some configurations this throws an unhandled rejection that crashes the main process.

Fix: Always attach an error handler. Log it, notify the renderer with a non alarming message ("Could not check for updates, will try again later"), and move on. Update failures should be silent degradations, not crashes.
Publishing without code signing.

Problem: You publish latest.yml and the installer, but your build is unsigned. On macOS, downloads the update but when it tries to replace the app bundle, Gatekeeper blocks it, or worse, the user sees a quarantine dialog. On Windows, SmartScreen warns "Unknown publisher" on every install.

Fix: Never publish an update without a valid, trusted code signing certificate. macOS requires Developer ID Application signing plus notarization. Windows requires an EV or OV Authenticode certificate. See rung 8. There is no workaround, signing is the integrity anchor for the entire update chain.
Hardcoding the update URL in the binary.

Problem: You hardcode in your main process source. A year later you migrate your CDN and the URL changes. All installed copies of the app now fetch from a dead URL and auto update is permanently broken for every user on the old version.

Fix: The update URL is read from the file that embeds in your app's resources directory at build time (generated from your publish config). Do not duplicate it in code. If you need runtime URL selection (e.g., different URLs per environment), use, but do this carefully and document it clearly.
Staged rollout percentage drift.

Problem: You set, watch for problems, then update to. A user who was excluded at 10% is now included at 50%, which is correct, but a user who already downloaded (but not installed) the update at 10% may see confusing behavior if you pull the release.

Fix: Treat staged rollout as a one way ratchet: increase the percentage over time, never decrease it once the update is live. If a critical bug is found, publish a new, fixed version at a low percentage rather than withdrawing the current one. "Rolling back" a release by lowering stagingPercentage leads to version confusion and is not reliable.
Not testing the full installed flow.

Problem: You test auto update by running from source with forceDevUpdateConfig, conclude it works, and ship. The first real users report that clicking "Restart to Update" does nothing, or the app relaunches at the old version.

Fix: At least once per release cycle, do a full end to end test:
Install version N from a built installer on a clean machine or VM.
Publish version N+1.
Launch the installed N, wait for the update to be detected and downloaded.
Click "Restart to Update."
Confirm the relaunched app reports version N+1.
Verify code signing on the newly installed binary.

This test cannot be faked with.
Linux: no Squirrel, no auto apply.

Problem: On Linux, can detect and download an update, but there is no equivalent to Squirrel's silent install. Applying an update requires the user to run a new installer (, ) manually, or your code explicitly replaces the AppImage file.

Fix: For AppImage targets, can overwrite the AppImage file in place before relaunching. This is the closest Linux gets to a seamless update. For / packages, defer to the system package manager (apt, dnf) and use your update check only to notify the user that a new package is available in your repository. Document this difference clearly in your release notes. Do not promise "automatic update" to Linux users running / installs.

Terms Used.

autoUpdater, The built in Electron module (wrapping Squirrel) for checking and applying updates. Typically replaced in production by for broader platform support and richer API., The third party update library in the ecosystem. Provides cross platform update support, delta updates, staged rollouts, and a comprehensive event API.

Feed, A structured file (typically YAML) hosted at a known URL that describes the latest available release. fetches this to determine whether an update is available.

latest.yml, The default feed filename for the latest release channel. Contains version, installer filename, SHA 512 hash, and optionally a cryptographic signature.

Provider, The hosting backend for update artifacts. Examples: GitHub Releases, generic S3/CDN, Keygen, Hazel.

Channel, A named release stream (e.g., latest, beta, alpha). Each channel has its own feed file. Installed copies subscribe to exactly one channel.

Staged rollout, Releasing an update to a percentage of the installed base first, then gradually widening. Controlled via stagingPercentage in the feed YAML.

stagingPercentage, A field in the feed YAML. generates a stable random number per installation and compares it against this value. Installations outside the percentage see.

Delta update, An update that downloads only the binary diff between the installed and new version, rather than the full installer. Requires files published alongside the installer., A file embedded in the packaged app's resources directory by. Contains the publish provider config so the running app knows where to check for updates., A local file used during development to configure the update feed URL when running unpackaged. Required when.

quitAndInstall, The method that triggers the update swap: quits the running app, runs the downloaded installer, and (optionally) relaunches.

event, Fired by when the downloaded installer has passed SHA 512 hash verification and is ready to be applied.

Squirrel, The native update framework on macOS and Windows that Electron's built in autoUpdater wraps. delegates to Squirrel internally on those platforms.

Blockmap, A metadata file published alongside each installer. Enables to download only changed binary blocks rather than the entire installer.

Going Deeper.

Verify feed format details against current docs, The exact YAML fields (sha512, releaseDate, stagingPercentage, signature fields) and provider configuration options change between major versions. Before shipping, read the current and your chosen provider's documentation line by line. This is not a "probably fine from memory" area, a single wrong field name silently breaks update detection.

Logging with, Auto update failures in production are nearly impossible to diagnose without logs. writes to platform appropriate log directories (e.g., on macOS, on Windows). Integrate it from day one and ship the log file path in your support documentation.

Rollback strategy, has no built in rollback mechanism. Design a rollback story before you need one: keep the previous release's artifacts on your CDN, maintain a rollback.yml feed that an operator can swap in for latest.yml, and test the rollback path the same way you test the upgrade path.

Release notes in the prompt, The UpdateInfo object passed to includes releaseNotes if you populate them in your GitHub Release or YAML. Surface these in your update dialog so users understand what they are getting before they agree to restart.

Update analytics, Knowing which version your users are running, how quickly they adopt updates, and where in the update funnel they drop off is critical for a healthy distribution. Instrument, and the restart confirmation click. Even a simple counter per version in your analytics pipeline tells you whether staged rollout is working.

Next rung, Rung 10: Architect Level, Rung 9 closes the distribution loop. Rung 10 pulls back to the full picture: how does auto update interact with your security threat model? What happens if the update feed is compromised? How do you reason about main process memory and IPC performance at scale across a large installed base? Rung 10 is where you stop thinking feature by feature and start thinking about the entire system as a security and performance surface.


Part 14. Performance Memory And Threat Model.

Architect Level: Performance, Memory, and the Security Threat Model.
From feature builder to architect: reason about your whole Electron app as one system, profiling it, hardening it, and writing down the trade offs that matter.

Tier: Master Lesson handle: Produce an architecture review of the app built across rungs 1, 9: a written threat model identifying trust boundaries and the renderer compromise blast radius, plus a measured performance pass (startup and memory before/after moving a heavy task off the main process) with the trade offs documented.

Intuition.

Imagine a small government building. The public walks in through the front door, talks to a clerk at a window (that's your preload/contextBridge), and the clerk passes requests down a secure corridor to officials who do the actual work (the main process). The building functions fine until someone asks: what happens if a member of the public gets behind the clerk's window? That question, and what the architect did to constrain the blast radius, is the difference between a building that's merely open and one that's designed.

An Electron app is that building. Rungs 1, 9 taught you how to wire the rooms. This rung teaches you to read the blueprint as a security and performance architect: Where are the doors? How much weight can each floor hold? What gets sealed off if the lobby is compromised? And, just as important, how do you keep the building from grinding to a halt every time someone walks in?

Architects don't just code. They profile, model threats, make deliberate trade offs, and write those decisions down so the next person doesn't have to reverse engineer them from git blame. That's the artifact this lesson produces.

What's actually happening.

The multi process model as a system, not a feature.

Electron's process topology is not a quirk you work around, it is the primary security and performance instrument you have. Understanding it at the system level means knowing the cost and capability of each process:

The main process runs your application's Node.js runtime. It owns the event loop that drives every BrowserWindow, every IPC handler, every OS level API call (dialogs, tray, menus, auto update). There is exactly one main process per app. If it blocks, even for tens of milliseconds, every window stutters and every IPC call queues behind whatever is blocking it. This is the most load bearing piece of your system, and it is single threaded by default.

Each renderer process is a Chromium render process. It runs the JavaScript and CSS of one BrowserWindow (or webview). Renderers are sandboxed: they cannot call Node APIs, they cannot reach the filesystem, they cannot open network sockets outside what the browser already permits. They are, by design, untrusted. When contextIsolation is on and nodeIntegration is off (both required by the security baseline you set in rung 5), a compromised renderer is quarantined, it can only call whatever your preload script explicitly exposed.

Utility processes (added in a later Electron version as a formal API, but spawnable earlier as child process workers) run in a separate Node.js context with no renderer or window. They are the right home for CPU bound or long running work: parsing a large file, running a compression task, talking to a local database, executing a heavy algorithm. Moving work here keeps the main process free to handle IPC and OS events with sub millisecond latency.

Worker threads (available inside the main process via Node's worker threads module) give you parallelism without a separate process boundary. They share memory via SharedArrayBuffer and Atomics, which is faster than IPC serialization but requires careful synchronization. Use them for CPU bound tasks that would otherwise block the main thread but do not need the full isolation of a separate process.

Trust boundaries and what crosses them.

Every piece of data that crosses a process boundary is a potential attack vector. The trust model in a well architected Electron app looks like this:

The preload script is the only legitimate bridge. contextBridge.exposeInMainWorld is the only sanctioned way to put something callable into the renderer's JavaScript context. Anything you expose there is callable by any script running in that renderer, including injected scripts if you ever load remote content or if a dependency has a supply chain issue. The surface area of what you expose is therefore a direct measure of your blast radius.

IPC handlers in main are the second line of defense. Even if the preload exposure is minimal, every must treat its arguments as hostile: validate types, sanitize paths, enforce allowlists. A handler that accepts and reads it is a vulnerability whether or not contextBridge was designed carefully.

Startup time: what actually takes so long.

Electron startup has several identifiable phases:
Process launch, the OS forks the main process and Chromium's browser process. Fixed cost, not easily changed.
App initialization, your code runs: loading config, setting up IPC handlers, registering protocols. Every synchronous require here is charged against startup time.
Window creation, starts a renderer process and begins loading your HTML. The larger your preload script, the longer this takes.
First paint, Chromium parses HTML, loads CSS and JS bundles, runs your framework's init, and renders the first frame.

The most common startup regression is doing expensive work, reading large files, querying a database, making network requests, in the callback before the window is even shown. The fix is to show a window immediately (even a loading screen) and defer heavy initialization until after first paint.

Memory: the per renderer cost.

Each renderer process is a Chromium process. It carries its own V8 heap, its own Blink rendering engine, its own JavaScript runtime. On a typical system, a fresh renderer process costs tens of megabytes of resident memory before your application code loads. The number of open windows is therefore directly proportional to your memory baseline.

Single window apps have a natural floor. Multi window apps, especially those with hidden background windows for preloading or notifications, pay the renderer tax for each one. This is a deliberate trade off, not a bug, but it should be recorded as an architecture decision.

Renderer memory leaks follow the same patterns as web apps: event listeners not cleaned up, closures holding large objects, unbounded caches. Main process leaks are less common but more dangerous because the main process never restarts between sessions. A reference to a BrowserWindow object after the window has been closed is a classic one, Electron will not garbage collect the renderer process if the main process holds a live reference to the window object.

The workflow (copy this).

This is a two track workflow: one track for the security architecture review, one for the performance pass. Run them in order, security first, because performance trade offs sometimes have security implications.

Track A: Write the threat model.

1. Enumerate your trust boundaries.
List every place where data crosses from untrusted to trusted territory. In the app from rungs 1, 9 this is:
The contextBridge surface (what methods are exposed)
Every ipcMain.handle and ipcMain.on handler (what it accepts, what it does)
Any webview or BrowserView that loads remote content
Any loadURL call pointing to a remote server

2. For each boundary, write down: who controls the input, and what can the handler do with it?
If the renderer sends a filename and the handler reads that file, ask: can a compromised renderer send? Can it send a 10 GB filename designed to exhaust memory? These are concrete threat questions with concrete answers.

3. Identify the renderer compromise blast radius.
Assume an attacker controls the renderer JavaScript context, either through a supply chain attack on a dependency or through remote content. Walk through every API you exposed via contextBridge. For each one: what is the worst thing an attacker can do with it? A with no validation is a full disk read primitive. A with no allowlist is a remote code execution primitive (it opens executables if the OS associates a protocol handler with one).

4. Check your defaults against the security baseline (rung 5).
Verify in code:
on every webPreferences
on every webPreferences
on every webPreferences
(the default; do not override it)
A Content Security Policy header or meta tag on every loaded HTML
No (this API was removed in later Electron versions, but older code sometimes re enables it)

5. Assess supply chain and remote content risk.
Count the number of direct and transitive npm dependencies. Every one is a potential supply chain attack. Do you load any remote URLs in a renderer? If so, that content runs in your app's process with access to your preload bridge. This is one of the most underestimated risks in Electron apps that use web views for external content.

6. Write the threat model document.
Use the template in the "Produce the artifact" section below.

Track B: The performance pass.

7. Measure startup time before any changes.
Add a timestamp at the very first line of your main.js entry point and another after resolves and after the window finishes loading. Log these to the console. This is your baseline.

8. Profile the main process for blocking work.
Open Chrome DevTools for the main process: in Electron, launch with or and connect from. Record a CPU profile during startup. Look for any synchronous calls (especially fs.readFileSync, JSON.parse on large files, crypto operations) that appear in the startup flame chart.

9. Identify the most expensive synchronous operation.
Pick the single heaviest task that runs on startup in the main process. In the rung 1, 9 app, a likely candidate is any file reading or parsing that happens before the window opens.

10. Move it off the main process.
Spawn a utility process or a worker thread and post the result back via a message channel. The pattern is:

11. Measure again.
Re run the startup timing from step 7. Record the before and after. The main thread startup time should drop by at least the duration of the task you moved. The total wall clock time to "result available" may be the same or slightly longer (due to process spawn overhead), but the main thread is now free to paint the window and handle IPC during that time.

12. Measure memory.
Use in the main process and performance.memory in the renderer (if available). On macOS, Instruments gives you a full per process breakdown. On Windows, Task Manager or via Electron's API gives resident set size per process. Record: main process RSS, renderer RSS per window.

13. Document trade offs.
For every architectural decision, number of windows, utility processes used, what's exposed via contextBridge, write one sentence on why you chose it and what the alternative cost would have been.

Produce the artifact.

Artifact 1: Threat Model Document.

Artifact 2: Performance Measurement Log.

Pitfalls.

Pitfall 1: Treating the preload as a security layer you can relax later.
The preload is the only place you get to choose what the renderer can do. Every method you add to contextBridge.exposeInMainWorld is permanent for the life of that renderer session, you cannot retract it once the page has loaded. Design the surface once, conservatively. If you find yourself adding more and more methods to "make things easier," treat that as a signal that your IPC contract is poorly structured, not a reason to expose more.

Fix: Audit the contextBridge surface quarterly. For every method, write down who calls it and what the worst case input looks like.

Pitfall 2: Validating only in the renderer before sending IPC.
It is tempting to validate user input in the renderer form and then trust that the IPC handler will receive clean data. A compromised renderer skips your renderer side validation entirely. IPC handlers in main must be written as if the caller is adversarial, because under T1, they are.

Fix: Every ipcMain.handle and ipcMain.on handler validates its arguments first, before touching any OS resource. Treat it like an HTTP API endpoint exposed to the public internet.

Pitfall 3: Loading remote content and forgetting it extends the attack surface.
A webview or BrowserView loading an external URL runs that external page's JavaScript in your app's process. If contextIsolation is off, or if you have incorrectly set on the webview, the external page gains access to Node. Even with isolation on, the external page gains access to any contextBridge APIs visible in that renderer.

Fix: Never expose privileged contextBridge methods to a renderer that loads remote URLs. If you must load remote content, do it in a BrowserView or webview with a completely separate, minimal (or empty) preload. Document this isolation decision explicitly.

Pitfall 4: Blocking the main process with "just a small" synchronous call.
fs.readFileSync on a 50KB file takes microseconds on a warm cache and tens of milliseconds on a cold SSD. During startup, when the OS is also loading Chromium, the V8 runtime, and your node modules, "cold" is the norm. A chain of small synchronous reads adds up fast and freezes the app before the user sees a pixel.

Fix: Make startup initialization a two phase operation: phase 1 is synchronous, minimal, and only does what is required to show a loading state; phase 2 is async and loads everything else.

Pitfall 5: Holding a reference to a closed BrowserWindow.

If you store win in a module level variable and forget to null it out on closed, the main process holds a live reference. Electron cannot garbage collect the underlying renderer process. Multiply by the number of windows your app opens and closes over a session, and you have a memory leak that accumulates indefinitely.

Fix: Always null out window references in the closed event handler. If you need to track multiple windows, use a Map and delete from it on close.

Pitfall 6: Spawning a utility process for every small task.
Process creation has overhead, on Windows especially, process spawning is significantly slower than on macOS or Linux. Spawning a utility process for a task that takes 5ms is a net loss: you pay 20, 100ms of spawn overhead to save 5ms of main thread blocking.

Fix: Use the "move heavy work off main" optimization only for tasks that are (a) actually slow enough to cause perceptible jank and (b) long running or recurring. For one off small tasks, setImmediate or breaking work into microbatches is often sufficient.

Pitfall 7: Writing no architecture decisions down.
The architectural choices you made in rungs 1, 9, which IPC channels to use, what the contextBridge exposes, how many windows, are invisible to the next engineer. Six months from now, that engineer is you. Without recorded decisions, every trade off gets revisited from scratch, and hard won security posture silently erodes as features are added.

Fix: The threat model and performance log from this lesson are not busywork, they are the minimum viable decision record. Keep them in the repository, update them when the architecture changes, and reference them in code review.

Pitfall 8: Thinking signing is optional until shipping.
Rungs 8 and 9 covered packaging and auto update, both of which depend on code signing. Auto update integrity verification relies on the signed update package. macOS Gatekeeper will block an unsigned app. Windows SmartScreen will warn users. These are not configuration details to figure out at release time, they affect your distribution architecture from day one.

Fix: Stand up signing infrastructure, certificates, notarization, CI steps, before you need them. Verify current requirements against your OS vendor's developer documentation, as requirements change.

Terms used.

Blast radius, The maximum damage an attacker can cause if a given component (typically a renderer process) is fully compromised. Minimizing blast radius is the goal of contextBridge surface reduction and IPC input validation.

contextBridge surface, The set of methods and values you explicitly expose to the renderer via contextBridge.exposeInMainWorld. Everything not in this set is inaccessible to renderer JavaScript.

CPU profile / flame chart, A recording of which functions were on the call stack over a time interval, visualized as a chart of nested colored bars. The wider a bar, the more time that function (and its callees) consumed. Used to identify hot paths and blocking work.

IPC handler validation, The practice of treating all arguments arriving via ipcMain.handle or ipcMain.on as untrusted input and validating them before use, regardless of what the renderer side caller was supposed to send.

Least privilege, The security principle of giving each component (renderer, main, utility process) only the permissions it needs to do its job and no more. A renderer that can only call readFileInSandboxedDir has less privilege than one that can call.

Main process event loop, The single threaded Node.js event loop that drives the Electron main process. A blocked event loop means all IPC, all OS events, and all window management stall until the blocking call returns.

Renderer compromise, The threat scenario in which an attacker gains control of JavaScript execution inside a renderer process, typically via a supply chain attack on a bundled dependency or via XSS in loaded remote content.

Resident Set Size (RSS), The amount of physical RAM (not virtual memory) a process is currently occupying. The practical memory metric for Electron processes.

Supply chain attack, A compromise that targets a dependency (direct or transitive) rather than your code directly. The malicious code runs when the dependency is installed, bundled, or executed.

Threat model, A structured document that names the components of a system, identifies trust boundaries, enumerates realistic attack scenarios, and records the mitigations in place and the residual risk after those mitigations.

Trust boundary, A line in the architecture across which data moves from a less trusted context (the renderer) to a more trusted context (the main process). Every trust boundary requires validation of crossing data.

Utility process, An Electron managed child process (using the utilityProcess API, or child process.fork in older versions) that runs Node.js code outside the main process, with no renderer or window. Used to offload CPU bound or blocking work.

Worker thread, A thread spawned within the main process using Node's worker threads module. Cheaper to create than a utility process; shares memory via SharedArrayBuffer. Appropriate for parallelism that doesn't need full process isolation.

Going deeper.

On performance.
Chrome DevTools Protocol (CDP), Electron exposes CDP for both main and renderer processes. Learning to drive it programmatically unlocks automated performance testing in CI: you can assert that startup takes under a target duration before merging a PR., Available in the main process, this dumps the V8 heap to a file you can open in Chrome DevTools to find retained objects and diagnose leaks.
Lazy loading windows and modules, The single highest leverage startup optimization is deferring window creation and require calls until they are actually needed. Electron supports background pages, but the cheapest background page is one you never create until the user asks for it., An Electron specific async API that returns detailed memory metrics (private bytes, shared bytes) for the calling process. Use it to build an in app memory dashboard during development.

On security.
The Electron Security Checklist, Electron's official documentation maintains a living security checklist. Read it. Re read it after major Electron version upgrades, because both the threat model and the available mitigations evolve., Calling this in main before forces on all renderers, even if a webPreferences object forgets to set it. Use it as a defense in depth measure.
Subresource Integrity (SRI), If your app loads any scripts from a CDN or external URL (even your own), SRI hashes in the HTML ensure the browser refuses to execute a tampered script.
protocol.handle, Registering a custom protocol lets you serve app assets without loading them from URIs, which can be trickier to secure against directory traversal. Combined with CSP, it narrows the origins your app trusts.
Dependency auditing, is table stakes. For stricter supply chain posture, explore lockfile based integrity checks and tools that alert on new transitive dependencies added by a dependency update.

What comes after this guide.

This is the final rung. You have now built, shipped, and reasoned about a complete Electron application from its two process foundations through native UI, packaging, auto update, and full architectural review. The next frontier has three branches:
Deeper native integration, Electron's nativeAddon support lets you write C++ Node addons for the main process. This is where you go when you need performance or OS access that JavaScript cannot provide, hardware sensors, GPU compute, low level networking.
Alternative runtimes, Tools like Tauri (Rust backend, system webview) and Neutraliino offer smaller binaries by trading Electron's bundled Chromium for the OS's native webview. Understanding Electron's architecture deeply makes evaluating these trade offs rigorous rather than hype driven.
Production operations, Crash reporting (Electron ships crashReporter), telemetry, A/B testing in a desktop context, and staged rollouts at scale are the operational concerns of a shipped app. Each one has Electron specific considerations that build directly on the auto update and packaging foundations from rungs 8 and 9.

The skill you've built across this guide is not Electron specific. It's the ability to look at any multi process, multi trust level system and ask: who owns what, who trusts whom, what blocks whom, and what's the blast radius if this component fails? That question is architecture.


Part 15. Debug.

Electron, Desktop Apps with Web Tech: Debugging at Staff Level.
A two process app fails in ways neither a web engineer nor a backend engineer expects, here is how to triage, localize, and corner the bugs that live in the seams.

The thing that makes Electron debugging its own discipline is the seam. You are not debugging a web page and you are not debugging a Node service, you are debugging two runtimes and the IPC wire between them, and the hardest bugs live in the wire or at the boundary, where neither side's tools can see the whole picture. A staff engineer's edge here is almost entirely about knowing, fast, which of three places a bug lives, renderer, main, or the boundary, and refusing to debug the wrong one. Everything below is in service of that localization.

This assumes the vocabulary of the concepts ladder and the instruments in tools.md.

How this layer fails.

The characteristic failure modes of an Electron app are not the failure modes of a website. Learn to recognize these on sight:
Boundary/contract failures. The renderer calls a channel and nothing comes back, because the channel name is misspelled (a send with no listener vanishes silently), the payload shape drifted ( sent, read), or a value didn't survive serialization across the contextBridge (functions, class instances, and some objects arrive as stripped clones or undefined). These look like renderer bugs but live on the wire.
Main thread starvation. Any synchronous heavy work on the main process, a sync filesystem read, a big require, a tight loop, JSON parsing a huge file, freezes every renderer at once, because they all depend on main. The symptom is "the whole app locked up," and it points at main even though the user experienced it as frozen UI.
Process count / lifecycle bugs. Windows created before app is ready, quit logic that fires on the wrong platform ( should not kill the app on macOS but should elsewhere), or windows that are closed but whose webContents and listeners leak. These manifest as "no window appears," "app won't quit," or slow memory growth over a long session.
Security config as bug. A CSP that silently blocks your own bundle (blank window), contextIsolation interactions that make preload values arrive undefined in the page, or navigation handlers that block a link you meant to allow. The app looks broken; it's actually the cage working as configured.
Dev only vs packaged only bugs. Code that resolves assets from a dev relative path, a native module that wasn't rebuilt for the target, files expected outside the asar archive, all fine in, all broken once installed. The bug exists only in the artifact.
Cross platform divergence. Path separators, permission models, userData locations, menu roles, tray behavior, and signing/notarization differ per OS. A flow that works on your machine fails on another OS in ways your machine can never reproduce.
Native / sub JS crashes. The app exits with no JS error because the crash happened in a native module or Chromium core, below where your breakpoints and try/catch live. Logs may not even flush.

The triage sequence.

The first fifteen minutes are about localization, not diagnosis. You are answering one question, renderer, main, or boundary?, and each step is chosen to cut that question down fast.

First: reproduce and note which process shows the symptom. Is there a visible renderer symptom (error, blank page, broken UI) or not? A symptom in the window sends you to renderer DevTools. No visible symptom but wrong behavior, a hang, or a crash with no window sends you to main. This first fork saves you from the most common time sink: debugging the renderer for a main process bug.

Second: if the renderer is merely waiting, jump the boundary immediately. A pending promise on window.api is not a renderer bug, the renderer has done its job and is waiting on main. Do not read renderer code. Attach to main and breakpoint the target ipcMain.handle. The next observation, handler hit or not hit, splits the entire problem in half.

Third: check whether the main thread is blocked. If the whole app froze (nothing responds, not just one interaction), attach to main and pause. If the pause lands in a synchronous call, you're done localizing, the stack names the blocker. This is third only because it's a specific pattern; when the symptom is total freeze, promote it to first.

The why of this order: you look at the cheapest, most decisive signal first. "Which process shows the symptom" is free and eliminates half the codebase. "Is the renderer waiting" is one glance and eliminates the renderer. "Is main blocked" is one pause and names the culprit. You spend expensive step through debugging only after the cheap signals have cornered the process.

Localizing the fault.

Bisection in Electron is about cutting across the boundary, not through call stacks.
Bisect at the IPC seam. For any round trip bug, the boundary is the natural midpoint. Log or breakpoint at three points: renderer before send, main on arrival, main before reply (and renderer on receive). Whichever gap the message dies in tells you which half to keep. This one cut turns "somewhere in a round trip" into "it arrived but never returned", a main side handler bug, or "it never arrived", a wire/registration bug.
Bisect by process, using per process metrics. For performance or memory, read the process inspector to attribute the cost to main or a specific renderer before profiling. You've halved the search space (which process) before opening a single flame chart or heap snapshot.
Bisect dev vs packaged. For "works in dev, broken installed," the boundary is the build itself. Anything that reproduces in is a logic bug; anything that appears only in the packaged app is a path, asar, native rebuild, or signing bug. Reproduce in both to place the fault on the correct side of the build line, don't debug packaged only symptoms in your dev checkout.
Bisect by configuration. For security config bugs, toggle one hardening setting at a time (or read the CSP violation / security warning, which names the exact resource). A blank window that fills in when you relax the CSP localizes the fault to the policy in one step, without touching app code.
Bisect by platform. When a bug is reported on one OS and not another, the divergence is the clue. The differing behavior points straight at the platform specific surface, paths, permissions, menu roles, signing, rather than your shared logic.

The hard bugs.

The vanishing IPC message (silent channel mismatch). A send to a channel no one listens on, or an invoke to a handler that isn't registered, produces no error, just silence or a promise that never resolves. It's a heisenbug of omission. How to corner it: instrument both ends of the channel so "sent" and "received" are separate log lines with a shared request id. The absence of the "received" line is the diagnosis. Never debug this by reading code hoping to spot the typo; make the wire observable and let the missing line point at it.

The main thread freeze that only bites big inputs. Synchronous work on main is invisible until the input is large enough to matter, a small config file parses instantly, a large one freezes the app. It passes every dev test and fails in the field. How to corner it: when the whole app hangs, attach to main and pause (don't wait for a breakpoint, you don't know where it is). The pause lands inside the blocking call. The fix is architectural: move the work off main to a utility or worker process, then confirm with per process metrics that the main thread stall is gone.

The leaked window / listener. A secondary window is "closed" but its webContents, its webContents.send subscribers, or listeners registered against it are still retained, so memory climbs across a long session, exactly the sessions desktop users have. It never shows up in a quick test. How to corner it: heap snapshot, open/close the suspect window several times, snapshot again, and diff retained sets. Monotonic growth of window related objects or detached listeners is the signature. The fix is disciplined teardown of every subscription when a window goes away.

The serialization ghost. A value looks correct on the renderer, is "passed" across contextBridge or IPC, and arrives as undefined, a stripped clone missing its methods, or a plain object where a class instance was expected, because context isolation and IPC only pass structured cloneable data between separate JS worlds. The downstream failure appears far from the crossing. How to corner it: breakpoint on both sides of the seam and compare the value before and after. Debugging only the failure site is a trap, the corruption happened at the boundary, upstream of where it hurts.

The packaged only path bug. Every file operation works in dev and fails once installed, because a path was resolved relative to the dev checkout or expected to sit outside the asar archive. Your dev machine can never reproduce it. How to corner it: install and launch the packaged build on a clean machine and log the resolved path string of every file operation (not the template, the actual string). The log shows the path pointing somewhere that doesn't exist in the artifact, which names the fix directly.

False trails.

These symptoms reliably send people at the wrong cause. Recognizing them is a staff level time saver.
A pending renderer promise looks like a renderer bug. It almost never is. The renderer did its job and is waiting on main. Debugging the renderer here burns time on the innocent process, jump to main.
A blank window looks like a layout or bundler bug. After any hardening change, it's far more often a CSP that silently blocked your own script or style. Read the violation log before touching HTML or the bundler.
"The whole app is slow" looks like a renderer performance problem. If the freeze is total (nothing responds), it's main thread starvation, not renderer jank. Renderer profiling will show a bored renderer waiting on a blocked main.
A crash with no error looks like "no information." It's information: a JS level error would have been catchable, so silence points below JS, a native module or Chromium core crash. Stop grepping your JS; go to crash reports.
An undefined at the use site looks like a bug where it's used. With a boundary in play, undefined frequently means a value failed to survive serialization at a crossing far upstream. The use site is the victim, not the crime scene.
"It works on my machine" is doubly treacherous here because dev vs packaged and cross platform both hide behind it. Your machine cannot reproduce a packaged path bug or an other OS bug no matter how carefully you look, reproduce on the artifact, on the platform.

When to stop debugging.

Staff level judgment is knowing when root causing is the wrong use of the next hour. Because a desktop app is installed on users' machines, you cannot hot patch a running fleet, every fix ships as an update, so stabilizing fast is often worth more than understanding fully in the moment.

Mitigate first when: users are actively broken and you have a lever that stops the bleeding without full understanding. For a bad release that crashes or corrupts, the fastest lever is your update pipeline, halt the rollout so no new users are hit, and if the release is truly harmful, ship a rollback build through the same auto update channel that shipped the break. A staged/percentage rollout is exactly what turns a total incident into a contained one; if you have it, use it, and if you don't, this incident is the argument for adding it (see L09: auto update pipeline). For a config driven break, a server controlled flag that disables the broken path beats a code fix you have to ship.

Rollback over root cause when: the previous version was healthy, the regression is fresh, and the blast radius grows with every minute. Reverting to the last good signed build restores users now and lets you root cause at leisure on a branch. The signed artifact + auto update machinery exists precisely so that "go back to what worked" is a button, not a fire drill.

Preserve evidence while you stabilize. The mistake is stabilizing in a way that destroys the crime scene. Before you roll back or wipe a user's broken state: pull the main process log file and any crash reports first, those are the only witnesses to a field bug you can't reproduce. Capture the exact broken version and the resolved paths/state it left behind. If you disable a feature with a flag, keep the code path intact so you can still reproduce it in a controlled build. The discipline is: stop the harm to users immediately, but never let mitigation delete the one artifact that lets you fix the root cause tomorrow. A rollback with the logs already saved is a win; a rollback that took the evidence with it just guarantees the bug comes back.

See also.
Tools, the instruments each triage step depends on
Concepts ladder, the two process, preload, and IPC model these tactics assume./debugging/ index.md, general systematic debugging discipline./incident response/ index.md, mitigate first, evidence preservation, and rollback judgment./threat modeling/ index.md, the renderer compromise adversary model behind the security config failures above


Part 16. Tools.

Electron, Desktop Apps with Web Tech: Tools.
The staff engineer's instrument panel for a two process desktop app, what each tool sees, what it is blind to, and what to wire in before the incident starts.

Electron is really two runtimes fused at the hip: a Chromium renderer (your UI) and a Node.js main process (your privileged controller), talking over IPC. That split is the single fact that shapes every tool choice here. A bug is never just "an Electron bug", it lives on one side of the boundary or in the wire between them, and your first job with any tool is to know which side it can actually observe. A DevTools console that shows a clean renderer tells you nothing about a main process crash; a main process log that shows a handler returning cleanly tells you nothing about a renderer that never received the reply. Pick the tool that sees the failing side.

If you have not yet internalized the two process model or the preload/IPC trust boundary, read the concepts ladder first, the tools below assume that vocabulary.

The toolbox at a glance.

Core tools, deeply.

Renderer DevTools (Chromium DevTools).

What it is. The exact DevTools you know from Chrome, attached to a BrowserWindow's web contents. Elements, Console, Network, Sources, Performance, Memory, all of it, pointed at your renderer.

How a staff engineer actually uses it. The tutorial reflex is to open the Console and read errors. The staff move is to treat DevTools as your window into one side of the boundary only, and to use its less obvious panels deliberately. You live in the Network panel to catch remote content the renderer is quietly loading (every external request is a trust boundary question, not just a perf one). You watch the Console for CSP violation reports because a too strict policy fails silently as a blank page and the only breadcrumb is a violation line. You use Sources to set breakpoints inside the preload exposed functions to confirm the renderer is calling the contract you think it is. And you keep in mind that you can open DevTools on any web contents, not just the main window, but secondary windows and webviews, which is how you debug the window you forgot you spawned.

One power move. When a renderer call into window.api "does nothing," breakpoint the preload function itself and step across the contextBridge seam. Because context isolation puts preload and page in separate JS worlds, a value that looks passed can arrive as undefined or a stripped clone. Watching the argument cross the bridge in the debugger collapses an hour of guessing into one observation.

Its blind spot. DevTools cannot see the main process. A hung invoke, a handler that threw on the Node side, a blocked main thread, none of it appears here. The renderer just waits. If DevTools shows a clean renderer sitting on a pending promise, you are looking at the wrong process; stop and attach to main.

Main process debugger / inspector.

What it is. The Node inspector attached to Electron's main process, driving through the same Chromium DevTools protocol, breakpoints, stepping, and a console for your privileged code.

How a staff engineer actually uses it. Main is where the dangerous, un sandboxed work happens, so this is where you go the instant a bug has no visible renderer symptom or the renderer is merely waiting. The staff habit is to break on the ipcMain handler entry, not on the renderer call, because the boundary is where contracts break: you confirm the handler was even reached (channel name typos are silent, a send to a channel with no listener just vanishes), then confirm it returns rather than throws, then confirm the return value survives serialization. You also use it to inspect lifecycle timing, many "window never appears" bugs are ordering bugs around app ready and window creation that only a breakpoint on the lifecycle handlers makes obvious.

One power move. When the whole app freezes, UI frozen, nothing responds, attach to main and pause execution. If the pause lands inside a synchronous filesystem call, a sync require of something heavy, or a tight loop, you have found the classic mistake: blocking work on the main thread starves every renderer, because they all depend on main. The stack at the pause point names the culprit directly.

Its blind spot. It cannot see inside a sandboxed renderer's DOM or page state, and it cannot see native crashes below the JS layer, a crash in a native module or the Chromium core exits below where JS breakpoints live. For those you need crash reports and OS level tools, not the Node inspector.

Main process logging (structured, written to a file).

What it is. Durable, structured logs from the main process, written to a file in a known per user location so they survive a crash and can be pulled from a user's machine.

How a staff engineer actually uses it. DevTools is a reproduction tool; logging is a field tool. The staff engineer assumes the worst bugs will only ever happen on someone else's machine, on an OS they don't have open, so they log the main process as if they will never get to attach a debugger. That means logging on both sides of every IPC boundary crossing (channel + a request id), logging lifecycle transitions, logging the resolved paths of every file operation (path bugs are cross platform and invisible until you see the actual string), and logging update check outcomes. Logs go to a file under the app's per user data directory so a user can zip and send them.

One power move. Thread a request id through each IPC round trip and log it on entry in the renderer, on arrival in main, and on reply. When a "sometimes it hangs" report comes in, the log tells you instantly whether the request never left the renderer, arrived and never returned, or returned and was dropped, three completely different bugs that look identical from the outside.

Its blind spot. Logs only contain what you thought to record. They cannot answer a question you didn't instrument for, and by the time you realize you need a field that isn't there, the incident has already happened. This is exactly why the Setup that pays rent section exists.

IPC tracing / instrumentation.

What it is. A thin, deliberate layer of observability over your invoke/handle, send/on, and webContents.send traffic, not a separate product so much as a discipline you build into your own IPC wrappers.

How a staff engineer actually uses it. Because you should never expose ipcRenderer wholesale, every channel gets a named preload function, you already have a chokepoint. The staff move is to make that chokepoint observable: each wrapped channel records that it fired, with a redacted payload shape and a correlation id, on both ends. This turns the IPC layer from an opaque wire into something you can read like a request log. It also makes contract drift visible: when the renderer sends and main reads, tracing shows the mismatch immediately instead of surfacing as a mysterious undefined three calls later.

One power move. Log the shape of payloads, not the values (redact freely). Most IPC bugs are contract bugs, a renamed field, a missing key, a value that arrived as a serialized clone that dropped its methods, and shape level tracing catches all of them without dumping user data into logs you might ship.

Its blind spot. Tracing tells you a message was sent and (maybe) received; it does not tell you the message was correct to send. A perfectly delivered call driven by unvalidated renderer input is still a security bug. Tracing sees the wire, not the wisdom.

Process / task inspector.

What it is. The view of every OS process your app spawns, one main, N renderers, plus any utility or child processes, combined with the OS task manager. Electron also surfaces per process metrics you can query from main.

How a staff engineer actually uses it. The multi process model means "the app is slow" is never a complete sentence, which process is slow is the whole question. The staff habit is to look at process count and per process CPU/RAM before touching code: an unexpected extra renderer means a window or webview you're leaking; one renderer pinned at 100% CPU is a runaway in that window's JS; steadily climbing main process memory is a leak in your privileged code, not the UI. This view is also how you decide architecture: if main's CPU spikes during a heavy task and freezes the UI, that's the measured evidence that the task belongs in a utility or child process, not a hunch.

One power move. Before and after moving a heavy task off the main process, read the per process metrics. The staff level deliverable isn't "I moved it off main", it's "main thread stall dropped from X to 0 and the work now lives in a utility process," a number you can only get by measuring both processes across the change.

Its blind spot. It tells you which process hurts and how much, never why. A renderer at 100% CPU could be a layout thrash, a runaway timer, or a tight loop, the process view can't distinguish them. You've localized the fault to a process; now you switch to that process's profiler.

Renderer Performance & Memory profiler.

What it is. Chromium's Performance and Memory panels aimed at a renderer: flame charts of where frame time goes, and heap snapshots of what's retained.

How a staff engineer actually uses it. For startup, you profile the first window's load, because Electron startup cost is Chromium boot + your renderer's initial work stacked together, and only the flame chart tells you which dominates. For leaks, the ones that matter in a desktop app people leave open for days, you take a heap snapshot, exercise the suspect flow, snapshot again, and compare retained sets. Detached DOM nodes and listeners that outlived their window are the usual catch. The staff framing is that a desktop app's memory budget is judged over hours, not a page load, so you profile long sessions, not cold clicks.

One power move. Snapshot the heap, open and close a secondary window several times, snapshot again. If retained memory climbs monotonically, you're leaking windows or the listeners/webContents.send subscriptions attached to them, the single most common Electron memory leak, and invisible to any single snapshot glance.

Its blind spot. It profiles the renderer only. Main process memory growth, leaked handles, accumulating cached buffers, retained large objects on the Node side, does not show up in a renderer heap snapshot at all. If the process inspector says main is the one growing, this tool is looking at the wrong process.

CSP and security console.

What it is. The Content Security Policy you set on renderer content, plus the console warnings Electron and Chromium emit about insecure configuration and blocked loads.

How a staff engineer actually uses it. They treat CSP as an observability tool as much as a control: a violation report is a precise statement of "the renderer tried to load/execute X," which is exactly what you want to know during hardening and supply chain review. The staff move is to read Electron's own security warnings as a checklist made concrete, they name the insecure default you left on. And they remember that CSP failures are silent to the user: a policy that blocks your bundle produces a blank window, so a blank renderer after a security change sends you straight to the violation log, not to the layout code.

One power move. When content mysteriously fails to render after any hardening change, read the CSP violations first, before touching HTML, bundler config, or paths. Nine times in ten the policy blocked a script or style and the "layout bug" is a security config bug wearing a costume.

Its blind spot. CSP constrains the renderer's content; it says nothing about the privileged side. A locked down CSP does not protect you from an ipcMain.handle that trusts renderer input, or from shell.openExternal handed an unvalidated URL. The renderer being caged does not mean the main process is safe.

Packaging & signing verification.

What it is. The build (via ), plus the OS level checks that verify the shipped artifact is correctly packaged, signed, and trusted, the asar archive, the installer, the signature/notarization.

How a staff engineer actually uses it. They verify on a clean machine, not the dev box, because the entire class of "works in dev, broken when installed" bugs lives in the gap between the two: an asset that was resolved from a dev path, a native module that wasn't rebuilt, a path that only exists in your checkout. The staff habit is to treat the installed and launched app as the real test target and to verify the signature/notarization explicitly, since a broken signature doesn't just look bad, it breaks auto update integrity downstream.

One power move. Install and launch the packaged build on a machine that has never seen the source, and confirm every file operation still resolves. Path assumptions that hold in dev (relative to dirname, unpacked from asar) fail exactly here and nowhere earlier.

Its blind spot. These tools verify the artifact is well formed and trusted; they say nothing about runtime behavior, security posture, or performance. A perfectly signed installer can still ship a renderer with nodeIntegration left on. Signing proves provenance, not quality.

Choosing under pressure.

"The window is blank / white." Renderer DevTools first, Console tab, but look specifically for CSP violations before anything else, because a hardening change silently blocking your bundle is the most common cause and the least obvious. Only if the console is truly clean do you suspect a load path or main side window creation bug.

"A window.api call hangs forever." This is a boundary bug, so instrument the boundary. Attach to main and breakpoint the ipcMain.handle for that channel. Either it never gets hit (channel name/registration bug on the wire) or it's hit and throws/blocks (handler bug). The renderer DevTools will only ever show you a pending promise, it can't see the far side.

"The whole app froze." Attach to main and pause. A frozen UI in a multi process app almost always means the main thread is blocked, because every renderer depends on it. The pause stack names the synchronous call doing the blocking. Do not start in the renderer, a starved renderer is a symptom, main is the disease.

"It's using too much memory / getting slower over time." Process inspector first to attribute the growth to a specific process, you cannot fix what you haven't localized. If it's a renderer, switch to heap snapshots and look for leaked windows/listeners. If it's main, the renderer profiler is useless; hunt retained handles and buffers on the Node side.

Setup that pays rent.

The incident is not the time to add logging. Everything here is cheap to wire in before you need it and impossible to conjure during the outage.
Structured main process logging to a file, from day one. To a known per user path, rotating, capturing lifecycle transitions, every IPC boundary crossing (channel + request id), resolved file paths, and update outcomes. This is the single highest leverage investment: field bugs you cannot reproduce are only debuggable through logs that already exist. Add the request id correlation before you ship, because retrofitting it means shipping an update just to diagnose the last one.
IPC wrappers with built in tracing and validation. Since you're already funneling every channel through a named preload function (never raw ipcRenderer), make that wrapper the place where tracing and input validation live. Then every future channel is observable and least privileged by construction, not by remembering. A compromised renderer meets validation at the door regardless of which handler it targets.
A crash reporting path wired up before launch. JS breakpoints can't see native crashes; only a crash report pipeline captures the exit that happens below your code. Standing it up costs little and is the only way you'll ever learn about the crashes that kill the app before any log flushes.
A restrictive CSP and the security defaults locked at project start. contextIsolation on, nodeIntegration off, sandbox on, plus navigation and new window handlers (, setWindowOpenHandler) constrained. Setting these on a greenfield app is trivial; retrofitting them onto an app that grew assuming full Node access in the renderer is a painful migration. Configure the cage before anything moves in. See L05: security baseline.
Per process metrics you can read on demand. Wire a way to sample main and per renderer CPU/RAM into your logs or a debug view. When "it's slow in the field" arrives, you want attribution data already flowing, not a code change to start collecting it.
A packaged build smoke test on a clean machine, as a release gate. Automate install and launch verification off the dev box so the "works in dev" class of bug is caught before users, not after. This is the difference between a signing/path bug being a pre release checklist item and a post release incident.

See also.
Debugging at Staff Level, the playbook that puts these instruments to work
Concepts ladder, the two process model and IPC/preload vocabulary these tools assume./debugging/ index.md, general debugging discipline that generalizes beyond Electron./incident response/ index.md, mitigate first judgment and evidence preservation under pressure


Part 17. Dictionary.

Electron, Desktop Apps with Web Tech: Dictionary.

An exhaustive, alphabetically sorted glossary of Electron terms of art. Each entry is 1, 3 sentences; brief examples are included where they clarify usage. Version specific limits and exact API shapes change across releases, always verify against the current Electron docs.

A.

accelerator
A keyboard shortcut string attached to a MenuItem, expressed in Electron's cross platform shortcut syntax (e.g., ). Electron translates the string into the correct native key combination on each OS. Accelerators registered via a Menu work even when the app's windows are not focused, as long as the menu is visible in the menu bar.

activate event
A macOS specific app event fired when the user clicks the app's Dock icon and no windows are currently open. The conventional response is to re create the main BrowserWindow, matching the macOS expectation that clicking a Dock icon reopens the app rather than doing nothing.

app (module)
The core Electron module (imported as in the main process) that controls the application's lifecycle, paths, single instance locking, and OS level integrations. All lifecycle events, ready, quit, etc., are emitted on this object.

app lifecycle
The sequence of states an Electron application moves through: launch becomes ready becomes running (windows open/close) becomes all windows closed becomes optional macOS background state becomes becomes quit. Understanding the lifecycle is essential for initializing resources at the right moment and tearing them down cleanly.

app.getPath(name)
A method that returns OS appropriate absolute paths for well known locations such as userData, temp, downloads, documents, exe, home, and others. Using app.getPath instead of hardcoding paths ensures the app works correctly across Windows, macOS, and Linux without manual path construction.

app.requestSingleInstanceLock
Attempts to acquire a system level lock so that only one instance of the app runs at a time. If the lock cannot be acquired (another instance is running), the current instance should quit; the already running instance receives a event so it can bring its window to the foreground.

architecture decision record (ADR)
A short document that captures a significant design choice, the context in which it was made, and the alternatives considered. In Electron projects, ADRs are useful for recording decisions like "we use contextIsolation + contextBridge" or "we moved heavy work to a utility process" so future contributors understand why the code is structured as it is.

asar archive
A simple, concatenated archive format (similar in spirit to tar) used by Electron to bundle an app's source files into a single app.asar file. Reading from an asar is transparent to most Node.js and Electron APIs; the format speeds up startup by reducing file system directory traversal and makes it slightly harder (though not impossible) for end users to inspect source code. Native addons and files that need to be writable must be placed outside the asar.

autoUpdater
Electron's built in module  that wraps each platform's native update mechanism, Squirrel on Windows and macOS, with no built in Linux support. It checks an update feed URL for a new release manifest, downloads the update in the background, and applies it on restart. Most projects replace or wrap this with from for richer cross platform support.

B.

before quit event
An app event fired when the application is about to exit, before any windows are destroyed. Handlers can call to cancel the quit (e.g., to show a "save unsaved changes?" dialog), though apps should avoid doing so unconventionally.

BrowserView (deprecated in recent releases, prefer WebContentsView)
A formerly common way to embed additional web content inside a BrowserWindow by attaching a view that renders independently. It has been superseded by WebContentsView and the compositing BaseWindow API in more recent Electron versions; check current docs before using.

BrowserWindow
The primary class for creating and managing native OS windows in Electron. Each BrowserWindow instance hosts a renderer process that loads a URL or local HTML file. Construction options control native chrome (title bar, frame, traffic lights), sizing, opacity, web preferences (sandbox, contextIsolation, preload), and more.

C.

channel contract
The informal (or formally documented) agreement between main and renderer processes about what IPC channel names exist, what argument shapes they accept, and what they return. Treating channel contracts as a typed API boundary, and versioning them deliberately, prevents subtle runtime bugs when either side changes.

child process
Any process spawned by Electron's main process via Node.js's child process module. Child processes can run arbitrary executables (e.g., a native binary bundled with the app) but do not have access to Electron APIs. For compute heavy Node.js work, prefer UtilityProcess over raw child processes so you retain Electron IPC.

chromium
The open source browser project that Electron embeds to provide the renderer layer, HTML parsing, CSS layout, JavaScript execution via V8, GPU compositing, and more. Each Electron release is pinned to a specific Chromium version; this determines which web platform features are available and which CVEs have been patched. Check the Electron release notes to find the bundled Chromium version for your target release.

code signing
The process of cryptographically signing the app binary with a developer certificate so the OS can verify it has not been tampered with. On macOS, signing is a prerequisite for notarization and Gatekeeper approval; on Windows, signing prevents "Unknown Publisher" SmartScreen warnings. automates signing during the build if the certificate and credentials are available in the environment.

Content Security Policy (CSP)
An HTTP like header (or tag) that instructs the renderer's Chromium engine which sources of scripts, styles, images, and other resources are permitted to load. A strict CSP, e.g., disallowing scripts and restricting to, is one of the most effective defenses against XSS based renderer compromise. Electron apps should set a CSP on every loaded page and tighten it as much as the app's needs allow.

context menu
A native popup menu that appears on right click (or equivalent gesture). In Electron, you build the menu with and show it via, typically triggered by a contextmenu event forwarded from the renderer to the main process over IPC.

contextBridge
An Electron API  used inside a preload script to safely expose selected functionality from the privileged preload context into the untrusted renderer context. creates window.api in the renderer, but the bridge enforces that only plain, serializable values and function wrappers cross the boundary, preventing prototype pollution and direct Node.js access.

contextIsolation
A BrowserWindow web preference  that runs the preload script and the renderer page in separate JavaScript contexts, preventing the renderer from accessing or overwriting preload/Node.js globals. This is the default in modern Electron and is a critical security control; disabling it is strongly discouraged and should be treated as a known risk.

crash reporter
Electron's built in mechanism  for capturing native crash dumps (minidumps) from both the main and renderer processes and submitting them to a configurable endpoint. Call early in the main process before anything can crash; the reporter runs out of process so it can survive a renderer or main process crash.

custom protocol
A URL scheme registered with Electron's protocol module (e.g., ) that intercepts navigation and lets the main process serve responses from disk, memory, or generated content instead of making a network request. Custom protocols are commonly used to serve app assets securely without a local HTTP server and to enable deep linking.

D.

deep linking
A technique where an OS level URI (e.g., ) launches or focuses the app and passes parameters to it. On Windows and Linux, this requires registering a custom protocol in the OS and handling or events; on macOS, the event is fired on the app object. Deep links are also used by OAuth flows to deliver auth codes back to the desktop app.

Dock (macOS)
The macOS application launcher bar. Electron exposes app.dock to set a badge count, bounce the icon, change the Dock menu, or hide/show the Dock icon entirely. Matching macOS Dock conventions (showing a badge for notifications, re opening the window on Dock click via the activate event) is important for a polished macOS experience.

E.

electron builder
A popular third party packaging and distribution tool for Electron apps that handles bundling, native dependency rebuild, code signing, notarization, and producing platform specific installers (NSIS, DMG, AppImage, Snap, etc.). It also ships, a cross platform auto update library that extends Electron's built in autoUpdater with Linux support and a richer API.

electron updater
The auto update library bundled with. It supports Windows (Squirrel or NSIS), macOS (Squirrel), and Linux (AppImage), reads a versioned YAML feed from your update server, verifies the download signature before installation, and emits lifecycle events (, ). It is generally preferred over Electron's built in autoUpdater for new projects.

exposeInMainWorld(apiKey, api)
The method on contextBridge that attaches api to in the renderer's world. The name exposeInMainWorld refers to the renderer's "main world" (as opposed to the isolated preload world). Only call this from a preload script; calling it from renderer code throws an error.

F.

frameless window
A BrowserWindow created with, which hides the native OS title bar and window chrome, letting the app render its own custom title bar in HTML/CSS. Frameless windows require the app to implement dragging (via ) and window controls (close, minimize, maximize) itself.

G.

GPU process
A separate process Electron (via Chromium) spawns to handle hardware accelerated rendering and video decoding, isolating GPU driver code from the rest of the app. Crashes in the GPU process show up in crash reports and in the event.

H.

handle (ipcMain.handle)
The main process counterpart to ipcRenderer.invoke. registers an async handler that receives invoke calls and returns (or throws) a value that resolves the renderer's Promise. This is the recommended pattern for request/response IPC because it avoids the manual correlation of reply channels.

I.

installer target
The final artifact produced by for distribution: NSIS (Windows installer), Squirrel (macOS/Windows), DMG (macOS disk image), AppImage (Linux portable), Snap, Flatpak, and others. Choosing the right target depends on distribution channel (direct download, Microsoft Store, Mac App Store), update mechanism, and user expectations per platform.

invoke (ipcRenderer.invoke)
An ipcRenderer method that sends a message to the main process on a named channel and returns a Promise that resolves with the value returned by the corresponding ipcMain.handle handler. is the idiomatic two way IPC pattern for renderer initiated requests because it avoids manual event correlation and propagates errors cleanly.

IPC (Inter Process Communication)
The mechanism by which Electron's main process and renderer processes exchange messages. Because they run in separate OS processes with separate memory, IPC is the only way for a renderer to trigger Node.js or native functionality. Electron provides two complementary IPC APIs: ipcMain (main side) and ipcRenderer (renderer side), used via preload scripts.

ipcMain
The main process IPC endpoint. It listens for messages from renderers with for fire and forget sends, and for request/response invokes. Always validate the shape and origin of incoming messages before acting on them.

ipcRenderer
The renderer process IPC endpoint, accessed only in a preload script or (if contextIsolation is disabled, which is discouraged) directly in renderer code. Exposes for one way messages and for Promise returning calls. Should be wrapped by contextBridge rather than exposed raw to renderer scripts.

L.

least privilege
A security principle applied to Electron architecture: give each process only the permissions it actually needs. Renderer processes should not have; preload scripts should expose only the specific operations the renderer requires (not raw IPC or require); utility processes should not hold OS handles they don't use. Least privilege limits the blast radius of a renderer compromise.

M.

main process
The single privileged Node.js process that Electron starts when the app launches, corresponding to the entry point specified in package.json's main field. It has full access to Node.js APIs, Electron's native modules, and the OS. It is responsible for creating windows, managing the app lifecycle, and brokering privileged operations on behalf of renderer processes. There is exactly one main process per app.

main to renderer push
The pattern of the main process proactively sending a message to a renderer (rather than responding to a renderer request). This is done via on the main side and on the renderer side. Common uses include pushing progress updates, system event notifications, or real time data from the OS.

memory footprint
The total RAM consumed by an Electron app across all its processes (main, renderer(s), GPU, utility). Because each renderer is a full Chromium process and Electron bundles both Chromium and Node.js, the baseline footprint is relatively high compared with native apps. Strategies to reduce footprint include lazy loading windows, using BrowserWindow.addTabbedWindow on macOS, offloading work to utility processes that terminate when done, and auditing renderer side memory leaks with DevTools.

Menu
A class that represents a native application menu or context menu. Menus are built from templates (arrays of MenuItem like plain objects) via and set as the application menu with. On macOS, the app menu always appears in the system menu bar; on Windows and Linux, it typically appears inside the window frame.

menu roles
Predefined string values (e.g., ) that can be assigned to MenuItem objects instead of writing custom click handlers. Using roles lets Electron (and the OS) provide correct localized labels, native behavior, and keyboard shortcuts automatically, with no extra code.

messagePort / MessageChannel
Web standard APIs that Electron extends to enable direct, low overhead communication between arbitrary contexts, renderer to renderer or renderer to utility process, without routing every message through the main process. Ports are transferred via IPC on setup, then used directly for high throughput data exchange.

N.

native dependency rebuild
The process of recompiling Node.js native addons ( files built with C/C++) against the exact Electron version that will load them, because native addons are compiled against a specific Node.js ABI. Tools like or 's built in rebuild step automate this. Forgetting to rebuild is a common source of errors.

native dialog
OS native dialog boxes surfaced through: dialog.showOpenDialog, dialog.showSaveDialog, dialog.showMessageBox, and dialog.showErrorBox. Using native dialogs instead of HTML modals gives users familiar, accessible system UI and correct platform conventions (e.g., macOS sheets attached to a window).

native Notification
Desktop notifications sent via, which wraps the OS notification system (Windows Action Center, macOS Notification Center, Linux libnotify). Notifications can carry a title, body, icon, and action buttons; the user can click them to focus the app window.

nodeIntegration
A BrowserWindow web preference that, when true, gives renderer scripts direct access to Node.js require and built ins. This is disabled by default in modern Electron and should remain disabled for any window that loads remote or untrusted content, because it would allow that content to access the filesystem, spawn processes, and more. Use contextBridge + preload scripts instead.

notarization
An Apple specific process in which a compiled, signed macOS app is uploaded to Apple's servers for automated security scanning, and a notarization ticket is stapled to the binary. Without notarization, macOS Gatekeeper blocks users from opening the app with a warning that it cannot be verified. can automate notarization using notarytool credentials stored in environment variables.

P.

preload script
A JavaScript file specified in BrowserWindow's webPreferences.preload option that runs in the renderer process's context before the page's own scripts, but with access to a limited set of Node.js/Electron APIs (regardless of nodeIntegration and contextIsolation settings). Its purpose is to act as a controlled bridge: it can call Node.js APIs and then expose a safe, narrow API to the renderer via contextBridge. Every renderer that needs main process communication should have a preload.

profiling
The act of measuring where CPU time and memory are spent in an Electron app. Renderer processes can be profiled with Chromium DevTools (CPU flamechart, memory heap snapshots, performance timeline) opened via. The main process can be profiled with Node.js profiling tools  or by attaching the V8 inspector. Identifying hot paths is essential before optimizing startup performance or memory footprint.

R.

ready event
The app event that fires when Electron has finished initializing and is ready to create browser windows and use most APIs. Creating a BrowserWindow before this event is not safe. The idiomatic pattern is.

release channel
A named stream of app updates (e.g., stable, beta, canary) that allows different user groups to receive different versions. supports channels via the channel field in the update feed manifest. Users on beta get pre release builds while stable users only see fully released versions.

remote content
Any HTML, JavaScript, or other resource loaded from an external URL rather than bundled with the app. Loading remote content in a renderer is a significant security boundary, that content could be compromised or injected. Electron's security recommendations strongly advise against enabling nodeIntegration or disabling contextIsolation for windows that load remote content.

remote module (removed in Electron v14+)
A formerly available module that allowed renderer processes to synchronously require main process objects across process boundaries. It was removed because its synchronous nature blocked the renderer and its transparent object proxying created subtle security and performance issues. Modern code uses IPC with contextBridge instead.

renderer compromise
A threat model scenario in which attacker controlled code runs in a renderer process, either through XSS in loaded content or a supply chain attack in renderer side JavaScript. The impact of renderer compromise is bounded by what the preload exposes via contextBridge. If nodeIntegration is disabled and contextIsolation is enabled, attacker code in the renderer cannot directly call Node.js APIs; it can only call whatever the preload has deliberately exposed.

renderer process
A Chromium based process that renders a single BrowserWindow (or WebContentsView). Each renderer runs web content, HTML, CSS, JavaScript, in an isolated V8 context. Renderer processes cannot access Node.js APIs directly unless nodeIntegration is explicitly enabled (not recommended); instead, they communicate with the main process via IPC through a preload script.

restart to update
The user experience pattern where a downloaded update is staged and applied when the user next restarts the app (or when the app calls ). Electron's update model does not hot patch a running binary; the new version replaces the old one on next launch. Apps typically show a banner or notification prompting the user to restart when fires.

rollback
The ability to revert to a previously working version of the app after a bad update. Squirrel on macOS keeps old versions around to enable this; however, rollback support varies by platform and update mechanism. Staged rollouts (shipping to a small percentage of users first) are a more common mitigation strategy than post hoc rollback.

S.

sandbox
A Chromium level process isolation feature that restricts what renderer processes and their child processes can do at the OS level, blocking direct filesystem access, limiting syscalls, and restricting network calls to go through the browser process. In Electron, in webPreferences enables this for a renderer. Sandboxed renderers cannot use Node.js APIs at all, even in the preload (only a limited set of Electron preload APIs remain); contextBridge is the sole communication channel. Enabling the sandbox is the highest security configuration for windows that load remote or untrusted content.

send/on (ipcRenderer.send / ipcMain.on)
The fire and forget IPC pattern: posts a message from renderer to main; handles it on the main side. There is no built in reply mechanism (unlike ), so this pattern is suited for one directional notifications where the renderer does not need a result.

setWindowOpenHandler
A webContents method that intercepts calls and link navigations that would create a new window, letting the app decide whether to allow, deny, or redirect them. This is the recommended replacement for the old event and is important for preventing renderer content from opening arbitrary windows with elevated privileges.

shell.openExternal(url)
An Electron API that opens a URL or file path in the user's default external application (browser, email client, file manager, etc.). It must only be called with URLs that have been validated and sanitized; passing user controlled input without validation can allow an attacker to launch arbitrary executables on some platforms (e.g., via or protocol handlers).

single instance lock
The pattern of ensuring only one copy of the app runs at a time, implemented with. If a second instance is launched (e.g., by the user double clicking the icon or following a deep link), the first instance receives a event with the new instance's arguments and can act on them (e.g., open a new window or navigate to the linked resource).

startup performance
The elapsed time from app launch to a usable first window. Electron apps can have slow startup due to large asar bundles being traversed, synchronous require chains, or blocking main process code before the window is shown. Common mitigations include lazy loading modules, deferring non critical initialization, using app.setPath caching, enabling V8 snapshots (via ), and ensuring the preload script is minimal.

supply chain risk
The threat that a malicious or compromised npm package in the app's dependency tree executes hostile code. In an Electron app this is especially serious because npm packages run in Node.js with filesystem and network access. Mitigations include locking dependencies with a lockfile, auditing with, using 's asar integrity features, and limiting what the preload exposes even to "trusted" renderer code.

T.

taskbar (Windows)
The Windows equivalent of the macOS Dock. Electron apps can integrate with the Windows taskbar to show progress bars, thumbnail toolbars (small buttons on the taskbar thumbnail), jump lists (right click shortcuts to recent files or actions), and overlay icons. These integrations are accessed via BrowserWindow methods like setProgressBar, setThumbarButtons, and app.setJumpList.

threat model
A structured analysis of who might attack the app, what they might want, and which components are exposed. For Electron, the canonical threat model distinguishes between: (1) compromised renderer content attempting to escalate to Node.js access; (2) malicious local files opened by the app; (3) supply chain attacks via npm; (4) update infrastructure being tampered with. The model drives decisions about contextIsolation, CSP, nodeIntegration, code signing, and update verification.

Tray
An Electron class that creates an icon in the system tray (Windows/Linux) or menu bar (macOS). Tray icons can have context menus, tooltip text, and badge counts, and can respond to click events. They are commonly used for apps that run in the background (e.g., a sync client) and need a minimal always visible presence without keeping a window open.

trust boundary
The line between code that is trusted (main process, preload) and code that is untrusted (renderer page content, especially if it loads remote scripts). contextBridge enforces the trust boundary by controlling exactly what crosses it; the preload script sits on the boundary and must be written defensively, validating inputs before forwarding them to the main process.

U.

update feed
A server hosted file (typically YAML for, JSON for Squirrel) that describes the latest available release: version number, download URL, file hash, and signature. The app polls this endpoint periodically or on demand. The feed URL is configured in or in 's publish configuration.

userData directory
The OS specific directory returned by where an app should store user specific data: preferences, databases, logs, cached files. On macOS it is, on Windows, and on Linux. Never store user data in the app's installation directory, which may not be writable.

utility process
A Node.js child process created via Electron's UtilityProcess API (introduced to replace raw child process.fork for Electron aware workers). Utility processes can use Node.js APIs and communicate with the main process via a MessagePort, but they do not run Chromium and cannot create windows. They are ideal for CPU intensive tasks, file I/O, or third party Node.js libraries that you want to isolate from the main process.

V.

V8 (JavaScript engine)
The JavaScript engine embedded in both Node.js and Chromium (and therefore Electron). Both the main process and each renderer share the same V8 version bundled with Electron; this means all modern JavaScript syntax supported by that V8 version is available in both contexts. V8 snapshots can be used to pre compile JavaScript for faster startup.

W.

webContents
The object representing the web page loaded inside a BrowserWindow (accessible as win.webContents). It provides APIs for navigation (loadURL, loadFile, goBack), DevTools (openDevTools), communication (send, executeJavaScript), event interception (, ), and page capture. Many security controls are configured by listening to webContents events.

WebContentsView
The current recommended API for embedding web content as a composable view within a BaseWindow, superseding the older BrowserView. Multiple WebContentsView instances can be layered within one window, each with its own independent webContents, sizing, and Z ordering. Check current Electron docs for the stability status and migration path from BrowserView.

will navigate event
A webContents event that fires before navigation to a new URL begins, allowing the main process to inspect and optionally cancel it. It is a key security hook: apps should listen for and block any navigation to unexpected origins, especially in windows that load local content but should never leave the app's own URL scheme.

window all closed event
An app event fired when all BrowserWindow instances have been closed. On non macOS platforms, the conventional behavior is to quit the app here; on macOS, apps conventionally remain running without any windows. Checking before calling is the standard cross platform pattern.

worker threads
Node.js's worker threads module, available in Electron's main process and utility processes, which allows running JavaScript in separate threads that share memory via SharedArrayBuffer and communicate via postMessage. Worker threads avoid blocking the main process event loop for CPU intensive JavaScript without the overhead of spawning a full child process.

Z.

zero trust renderer
An architectural stance in which the main process treats every message from every renderer as untrusted input, regardless of which URL the renderer loaded. This means validating argument types and ranges, never passing back unsanitized renderer input to the filesystem or shell, and never granting a renderer capabilities based solely on its origin. The zero trust stance is the practical application of the renderer compromise threat model.

Verify all API names, option keys, and event names against the current Electron documentation, APIs evolve across major versions.
