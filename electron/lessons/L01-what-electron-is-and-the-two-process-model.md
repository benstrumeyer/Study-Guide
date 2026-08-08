# What Electron Actually Is: Chromium + Node, and the Two-Process Mental Model
> **Two runtimes, one app**: Electron bundles a full browser engine and a full Node.js runtime — and they run in separate processes that can never directly touch each other.

**Tier:** Beginner  ·  **Lesson handle:** Build and run a minimal Electron app from scratch — a `main.js` that creates a `BrowserWindow` loading an HTML file — and correctly handle quit-on-all-windows-closed on Windows/Linux while keeping the app alive on macOS.

---

## Intuition

Imagine you are building a restaurant. You need two completely separate teams who never swap jobs:

- **The dining room** is what customers see — tables, menus, lights, music. It looks beautiful but it has no access to the kitchen's gas line, the walk-in refrigerator, or the cash register software.
- **The kitchen** runs the real machinery — ovens, cold storage, the POS system, the delivery door. Staff back here have keys the dining room staff never get.

Electron's architecture is exactly this split. **Chromium is your dining room** — it renders HTML, CSS, and JavaScript, runs your React or vanilla UI, and handles everything the user sees and clicks. **Node.js is your kitchen** — it can read and write files, spawn child processes, open TCP sockets, query the operating system, and do everything a privileged backend can do.

Here is the critical insight the rest of this entire guide depends on: **these two environments run in separate OS processes**. They do not share memory. A variable you declare in your UI code is completely invisible to the Node.js side, and vice versa. The only way they can communicate is through a carefully controlled message-passing channel — and that channel exists precisely so neither side can accidentally (or maliciously) break into the other.

If you have ever built a web app, you already know the dining-room half. The Node.js half is the part that makes this a *desktop app* rather than a website.

---

## What's Actually Happening

### The two processes

When you launch an Electron app, the operating system starts (at minimum) two distinct processes:

**The main process** is a standard Node.js environment. It is the entry point your `package.json`'s `"main"` field points to — typically `main.js`. This process:

- Has full access to the Node.js standard library (`fs`, `path`, `net`, `child_process`, everything).
- Has access to Electron's main-process APIs (`app`, `BrowserWindow`, `ipcMain`, `Menu`, `Tray`, `dialog`, `shell`, and more).
- Is responsible for creating and managing windows.
- Is the only process that can perform privileged OS operations.
- There is exactly **one** main process per running app instance.

**The renderer process** is a Chromium browser context. It runs inside a `BrowserWindow`. This process:

- Runs HTML + CSS + JavaScript exactly like a browser tab does.
- Has access to the full web platform (DOM, Fetch, Web Workers, Canvas, WebGL, etc.).
- Has access to a limited set of Electron renderer-process APIs (`ipcRenderer`, and some others).
- By default and by strong convention, it does **not** have direct access to Node.js APIs — that access is deliberately withheld for security reasons you will study in depth in rung 5.
- There can be **many** renderer processes — one per `BrowserWindow`, plus any additional hidden windows or `BrowserView`s your app creates.

Under the hood, Electron is essentially the Chromium multi-process architecture (which already separates browser process from renderer processes) fused with Node.js. The Chromium "browser process" role is taken over by Electron's main process, which also gains Node.js capabilities.

### The app lifecycle

The `app` object (imported from `electron` in the main process) is an event emitter that fires events as the application moves through its lifecycle. The three you must internalize for this lesson are:

**`app.whenReady()`** (or the equivalent `app` `'ready'` event) fires once Chromium's initialization is complete and it is safe to create windows. You must not call `new BrowserWindow()` before this — doing so will throw. In modern Electron, `app.whenReady()` returns a Promise, making it clean to use with `async/await` or `.then()`.

**`app` `'window-all-closed'`** fires when every open window has been closed. On Windows and Linux, the conventional behavior is to quit the app here. On macOS, apps conventionally stay alive even with no open windows (the menu bar and dock icon remain) — the user quits explicitly via Cmd+Q or the application menu. The standard handling pattern checks `process.platform` to implement this convention:

```js
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit()
  }
})
```

**`app` `'activate'`** fires on macOS when the user clicks the dock icon and no windows are currently open. The convention is to re-create the main window at this point. This event does not fire on Windows or Linux.

```mermaid
flowchart TD
  A["app.whenReady() resolves"] --> B[createWindow]
  B --> C{All windows closed?}
  C -->|Yes| D{"process.platform !== 'darwin'?"}
  D -->|Yes| E[app.quit]
  D -->|No| F[Stay alive, dock icon remains]
  F --> G["'activate' fires<br/>(dock icon clicked)"]
  G -->|"BrowserWindow.getAllWindows().length === 0"| B
```

*The platform-dependent quit decision that the `window-all-closed` and `activate` handlers implement together.*

### BrowserWindow

`BrowserWindow` is the class you instantiate to create a native OS window containing a Chromium renderer. Every window you create spawns a new renderer process (or reuses one in some configurations, but treat it as one process per window). The constructor accepts an options object that controls:

- Physical dimensions and whether they are resizable.
- Whether the native title bar is shown or hidden (for custom chrome).
- Security options like `contextIsolation` and `sandbox` (covered in depth in rung 5 — for now, know they exist and should never be carelessly disabled).
- A `webPreferences.preload` path pointing to a script that runs in a special middle-ground context before the renderer's page loads (covered in depth in rung 3).

After creating a `BrowserWindow`, you load content into it with one of two methods:

- `win.loadFile('index.html')` — loads a local HTML file relative to the project root. This is what you use in development and in a packaged app for static UI.
- `win.loadURL('http://localhost:3000')` — loads a URL, used in development when you have a dev server (Vite, webpack-dev-server, etc.) serving your renderer code with hot reload.

In a packaged/production app, you always serve files locally. The dev-server pattern is purely a development convenience.

### Dev vs packaged

In development, your source files live in a directory on disk and Electron loads them directly with `loadFile` or via a local dev server with `loadURL`. When you package the app for distribution (covered in rung 8), Electron Builder or Forge bundles your files into an `.asar` archive — a read-only virtual filesystem that Electron knows how to read. The paths your app uses internally still work because Electron maps the `.asar` paths transparently, but you cannot write into it at runtime. This is why user data (config files, downloads, caches) must always go in `app.getPath('userData')` or other OS-appropriate locations, never adjacent to the app bundle.

---

## The Workflow (copy this)

This is the exact sequence to get a window on screen from nothing. Do this now, in a real terminal.

**1. Create a new directory and enter it.**

```bash
mkdir my-electron-app
cd my-electron-app
```

**2. Initialize a Node.js project.**

```bash
npm init -y
```

This creates `package.json`. The `-y` flag accepts all defaults.

**3. Install Electron as a dev dependency.**

```bash
npm install --save-dev electron
```

Electron is large (it bundles Chromium). The install will take a minute. This is normal. Always install as `devDependency` — Electron itself is never shipped in a production Node module; it becomes the container for your packaged app.

**4. Set the `"main"` field in `package.json`.**

Open `package.json` and make sure the `"main"` field points to your entry file:

```json
{
  "main": "main.js",
  "scripts": {
    "start": "electron ."
  }
}
```

The `electron .` start script tells Electron to look in the current directory for the `"main"` field and run that file.

**5. Create `main.js`.**

See the "Produce the artifact" section below for the full file.

**6. Create `index.html`.**

See the "Produce the artifact" section below for the full file.

**7. Run the app.**

```bash
npm start
```

A native OS window should appear showing your HTML content.

**8. Verify platform quit behavior.**

- On Windows or Linux: close the window. The process should exit.
- On macOS: close the window. The app should remain in the dock. Click the dock icon. The window should reappear. Then use Cmd+Q to fully quit.

---

## Produce the Artifact

### `main.js`

```js
const { app, BrowserWindow } = require('electron')
const path = require('path')

function createWindow() {
  const win = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      // We are not adding a preload script yet (that is rung 3),
      // but contextIsolation defaults to true in modern Electron — leave it alone.
    }
  })

  win.loadFile('index.html')
}

// Wait for Electron to finish initializing before creating a window.
app.whenReady().then(() => {
  createWindow()

  // macOS: re-create the window when the dock icon is clicked and no windows exist.
  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) {
      createWindow()
    }
  })
})

// Windows / Linux: quit the app when all windows are closed.
// macOS: do NOT quit — the app stays alive in the dock.
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit()
  }
})
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <!-- A minimal Content Security Policy. You will harden this in rung 5. -->
  <meta http-equiv="Content-Security-Policy" content="default-src 'self'" />
  <title>Hello Electron</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      margin: 0;
      background: #1a1a2e;
      color: #eee;
    }
    h1 { font-size: 2rem; margin-bottom: 0.5rem; }
    p  { opacity: 0.6; }
  </style>
</head>
<body>
  <h1>Hello from Electron</h1>
  <p>This is the renderer process — a Chromium browser context.</p>
  <p>The main process (Node.js) is running in the background.</p>
</body>
</html>
```

### What you should see

A native OS window, 800 × 600, with a dark background and two lines of text. There is no console output in your terminal beyond Electron's startup messages. The window has the native title bar with "Hello Electron" as the title (pulled from the `<title>` tag). On macOS, the traffic-light buttons appear in the top-left. On Windows, the minimize/maximize/close buttons appear in the top-right.

### The file layout at this point

```
my-electron-app/
├── main.js         ← main process (Node.js, runs Electron APIs)
├── index.html      ← renderer content (Chromium loads this)
├── package.json
└── node_modules/
    └── electron/   ← the Chromium + Node binary (~300 MB)
```

This is the entire skeleton. Every Electron app, no matter how complex, traces back to this structure. More complex apps add a `preload.js`, a `src/` directory for renderer JavaScript, and a build system — but the fundamental shape does not change.

---

## Pitfalls

### Pitfall 1: Calling `new BrowserWindow()` before `app.whenReady()`

**Symptom:** `Error: app.getGPUInfo is not a function` or a crash on launch, or a cryptic `Cannot read properties of undefined` error.

**Why:** Chromium's initialization is asynchronous. `BrowserWindow` requires a fully initialized GPU/display context that is not ready until the `'ready'` event fires.

**Fix:** Always create windows inside `app.whenReady().then(...)` or inside a handler for the `'ready'` event. Never call `new BrowserWindow()` at module top-level.

---

### Pitfall 2: Not handling `window-all-closed` on macOS

**Symptom:** On macOS, closing the window quits the app entirely, which feels wrong to Mac users and fails the macOS Human Interface Guidelines.

**Why:** If you omit the `window-all-closed` handler (or omit the `process.platform !== 'darwin'` check), `app.quit()` runs on all platforms when the last window closes. On Mac, that kills the process even though the app should stay alive.

**Fix:** Always guard `app.quit()` with `process.platform !== 'darwin'` in that handler.

---

### Pitfall 3: Not handling `activate` on macOS

**Symptom:** The app stays in the dock after the window is closed (correct), but clicking the dock icon does nothing (incorrect).

**Why:** The `'activate'` event fires when the dock icon is clicked and there are no open windows, but it is your responsibility to create a new window. Electron does not do this automatically.

**Fix:** Add the `'activate'` listener that checks `BrowserWindow.getAllWindows().length === 0` and calls `createWindow()` if so.

---

### Pitfall 4: Using `loadURL` with a `file://` path constructed manually

**Symptom:** Works on one OS but breaks on another, or works in dev but breaks in packaged builds due to path separators.

**Why:** On Windows, `path.join(__dirname, 'index.html')` produces backslashes, and `file://` URLs require forward slashes. Manual string construction is fragile.

**Fix:** Use `win.loadFile('index.html')` for local files. Electron handles the path-to-URL conversion correctly on all platforms. Reserve `loadURL` for actual HTTP URLs (dev servers).

---

### Pitfall 5: Expecting `require('electron')` to work in the renderer

**Symptom:** `Uncaught ReferenceError: require is not defined` in the renderer's DevTools console.

**Why:** The renderer process is a browser context. Browsers do not have `require`. Even though Node.js is part of Electron, the renderer deliberately does not expose it by default (and you should not enable it — rung 5 explains why this is a security requirement, not just a style choice).

**Fix:** Accept that the renderer is a browser. Do not try to `require` anything there. In rung 3, you will learn the correct and secure way to expose specific Node capabilities to the renderer via a preload script and `contextBridge`.

---

### Pitfall 6: Hardcoding `__dirname` assumptions that break in packaged apps

**Symptom:** App works in development (`npm start`) but crashes after packaging because `loadFile` cannot find the HTML file.

**Why:** In development, `__dirname` is your project root. In a packaged `.asar`, paths are different. Electron's `loadFile` is smart about this when given a relative path — but if you manually build a path like `path.join(__dirname, '..', 'renderer', 'index.html')`, you may land outside the `.asar`.

**Fix:** For now, keep your HTML file at the project root alongside `main.js` and use `win.loadFile('index.html')`. When your project grows (rung 8 covers packaging), use `path.join(__dirname, 'renderer', 'index.html')` consistently — and test a packaged build before shipping.

---

### Pitfall 7: Ignoring the Content Security Policy warning in DevTools

**Symptom:** Electron's DevTools console warns: `"Electron Security Warning (Insecure Content-Security-Policy)"`.

**Why:** Without a CSP header, a renderer that loads remote content could execute injected scripts — a serious attack vector. Electron surfaces this as a dev warning.

**Fix:** Add a `<meta http-equiv="Content-Security-Policy">` tag to your HTML as shown in the artifact above. Start with `default-src 'self'` (allows only same-origin resources) and relax it deliberately when you need to load external fonts, images, or scripts. Rung 5 covers CSP in detail.

---

## Terms Used

**Main process**
The single Node.js process that is the entry point for an Electron app. It has full Node.js and OS access, is responsible for managing windows, and runs the `app`, `BrowserWindow`, `ipcMain`, and other main-process Electron APIs.

**Renderer process**
A Chromium browser context associated with one `BrowserWindow`. It renders HTML/CSS/JS like a browser tab and has no direct access to Node.js or the OS by default. Multiple renderer processes can exist simultaneously — one per window.

**`app`**
The global Electron object (main-process only) that represents the application lifecycle. It is an event emitter; the events `'ready'`/`whenReady()`, `'window-all-closed'`, and `'activate'` are the core lifecycle hooks.

**`app.whenReady()`**
A method on `app` that returns a Promise resolving once Electron has fully initialized (equivalent to listening for the `'ready'` event). You must wait for this before creating any `BrowserWindow`.

**`BrowserWindow`**
The class used in the main process to create and control a native OS window containing a Chromium renderer. Each instance spawns a renderer process.

**`win.loadFile(path)`**
A `BrowserWindow` method that loads a local HTML file into the window. Handles OS path differences automatically. Preferred over manual `file://` URL construction.

**`win.loadURL(url)`**
A `BrowserWindow` method that loads a URL into the window. Used in development with local dev servers; in production, prefer `loadFile`.

**`webPreferences`**
An options object passed to `BrowserWindow` that controls the security and capability settings of the renderer process. Key properties include `contextIsolation`, `sandbox`, and `preload`.

**`contextIsolation`**
A `webPreferences` flag (default `true` in modern Electron) that isolates the preload script's context from the renderer page's context. Never disable this. Covered in depth in rungs 3 and 5.

**`process.platform`**
A Node.js global string that identifies the host operating system: `'darwin'` for macOS, `'win32'` for Windows (regardless of 32/64 bit), `'linux'` for Linux. Used to apply platform-specific behavior.

**`.asar`**
An archive format used by Electron's packaging tools to bundle app source files into a single read-only file for distribution. Electron reads it transparently using a virtual filesystem layer. Covered in depth in rung 8.

**`app.getPath('userData')`**
A main-process method that returns the OS-appropriate directory for storing user-specific app data (settings, caches, databases). Always write user data here, never into the app bundle.

**Content Security Policy (CSP)**
An HTTP header (or equivalent `<meta>` tag) that restricts what resources a web page can load and execute. Essential for preventing script injection attacks in Electron's renderer. Covered in depth in rung 5.

---

## Going Deeper

### The mental shift to make right now

Before you move on, sit with this sentence until it is obvious: **the renderer is an untrusted UI layer**. It is not your app's brain. It cannot access the filesystem. It cannot open a dialog. It cannot read environment variables. It renders pixels and responds to user input — that is all. The main process is your app's brain.

Every Electron bug that seems mysterious usually traces back to one of two root mistakes: either someone tried to do privileged work in the renderer, or someone tried to render UI from the main process. Keep the two sides clean.

### What to study next

**Rung 2 — Main vs Renderer: Who Owns What, and Why the Split Exists** takes the mental model you built here and makes it precise and actionable. You will map every major Electron API to the process that owns it, learn why the split is an architectural requirement and not an arbitrary limitation, and practice making the reflexive judgment: *"which process does this belong in?"* — the judgment that will save you hours of confusion on every feature you build from this point forward.

The bridge: now that you have a window on screen and understand the two-process model abstractly, you are ready to zoom in and understand the boundary in detail — who owns what, what happens if you try to cross it naively, and how the mental habit of asking *"main or renderer?"* before writing any line of Electron code makes everything click into place.
