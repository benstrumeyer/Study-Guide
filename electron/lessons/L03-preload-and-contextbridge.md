# The Preload Script and contextBridge: The Only Safe Door
> **Controlled exposure**: The preload script is the one place where Node and the browser world touch — and contextBridge makes sure that touch is deliberate, narrow, and safe.

**Tier:** Novice  ·  **Lesson handle:** Write a preload script that exposes a deliberately minimal, typed `window.api` (e.g., a single `readConfig()` method) via `contextBridge` — and demonstrate that the renderer cannot reach `require`, `process`, or `ipcRenderer` directly.

---

## Intuition

Picture a government building with classified offices in the back and a public lobby up front. The two spaces are physically separate. You cannot wander from the lobby into the classified wing — there are locked doors, guards, and access logs between them. But the building still functions: a clerk works a window at the front of the lobby. You hand the clerk a form, they disappear into the back, do the privileged work, and return with only the specific information you asked for. You never see the back rooms. You never get a master key. The clerk is the only door.

In Electron, the **main process** is the classified back office: it has full Node.js, it can read files, spawn processes, access the OS. The **renderer process** is the public lobby: it runs your HTML and JavaScript in Chromium, the same way a webpage runs in a browser. These two runtimes are kept strictly separate — they don't share memory, and the renderer deliberately has no Node globals.

The **preload script** is the clerk. It runs in a special in-between context that has controlled access to Node, and it is the only legitimate way to pass capabilities from the main world into the renderer. The `contextBridge` API is the service window — the narrow slot through which you pass exactly what you meant to pass, and nothing else.

The moment you internalize "preload is the only door, and contextBridge is the only slot in that door," the rest of Electron's security model becomes obvious rather than mysterious.

---

## What's Actually Happening

### The three execution contexts

When an Electron app loads a page, three JavaScript contexts exist simultaneously:

1. **Main process context** — Node.js. Has `require`, `process`, `fs`, `ipcMain`, everything. Runs `main.js`. Never touches the DOM.

2. **Preload script context** — A hybrid. Runs before the page's own JavaScript, in the same thread as the renderer, but with access to a curated subset of Node APIs and Electron's `contextBridge` and `ipcRenderer`. Critically, it runs *before* `contextIsolation` seals the world off, which is what lets it install things on `window`.

3. **Renderer context** — Standard browser JavaScript. Has `window`, `document`, the DOM, web APIs. Has *no* Node globals by default when `nodeIntegration: false` and `contextIsolation: true` (the current defaults). This is intentional: a renderer that loads third-party content — ads, user-generated HTML, a malicious iframe — should not be able to call `require('child_process')`.

### What `contextIsolation` actually means

When `contextIsolation` is `true`, the preload script and the renderer page share the same DOM (the same `window` object physically), but their JavaScript contexts are isolated from each other. Code running in the page cannot reach into the preload script's scope and steal `ipcRenderer` out of a closure. They cannot prototype-pollute their way to Node APIs. The only things that cross the boundary are what `contextBridge.exposeInMainWorld()` explicitly installs.

Think of it as a one-way valve: you can push things through from the preload side, but the renderer side cannot pull anything through it didn't receive.

### What `contextBridge.exposeInMainWorld` does

`exposeInMainWorld(apiKey, apiObject)` takes a name and an object, serializes the object's shape through the isolation boundary, and makes it available as `window[apiKey]` in the renderer. The serialization step is the key security property: it clones functions (wrapping them in a safe call membrane), not references. The renderer gets a callable function that triggers something in the preload context — it does not get a reference to the actual function or its closure.

This means:
- You cannot accidentally leak `ipcRenderer` by including it in the exposed object. Even if you tried, `contextBridge` would refuse to serialize it (it rejects non-cloneable or privileged objects and throws an error).
- The renderer cannot walk up the prototype chain of exposed objects to escape the sandbox.
- Arguments and return values are structured-cloned (or proxied through a membrane), meaning only plain data flows back and forth — no live Node objects.

### When the preload script runs

The preload runs after the renderer process is created but before the page's HTML loads. The sequence is:

1. `BrowserWindow` is created in main with a `webPreferences.preload` path.
2. Electron spawns the renderer process.
3. The preload script executes — it can call `contextBridge.exposeInMainWorld(...)`, set up `ipcRenderer` listeners, or do any synchronous setup.
4. The page's HTML starts loading; the page's own JavaScript runs.
5. By the time `DOMContentLoaded` fires in the renderer, `window.api` (or whatever you named it) is already there.

This timing is important: the preload is the *constructor* of the API surface. It runs once, installs what it installs, and then the renderer takes over.

```mermaid
sequenceDiagram
  participant Main as Main process
  participant OS as Electron runtime
  participant Preload as Preload script
  participant Page as Renderer page

  Main->>OS: new BrowserWindow with webPreferences.preload
  OS->>Preload: spawn renderer process, run preload script
  Preload->>Preload: contextBridge.exposeInMainWorld
  OS->>Page: load page HTML and scripts
  Page->>Page: DOMContentLoaded, window.api already present
```

*The preload always finishes installing `window.api` before the page's own script runs.*

### The old dangerous pattern: `nodeIntegration: true`

Before `contextBridge` was introduced, the common pattern was to set `nodeIntegration: true` in `webPreferences`. This made `require`, `process`, and `__dirname` available directly in the renderer's JavaScript — the same as a Node.js script. It was convenient. It was also deeply unsafe.

If your renderer ever loaded any external content — a user-pasted URL, a markdown file with embedded HTML, a third-party script — that content could call `require('child_process').exec('rm -rf ~')`. The attack surface was the entire operating system. Many early Electron apps shipped with `nodeIntegration: true` and had serious vulnerabilities as a result.

The preload + `contextBridge` pattern closes this entirely: the renderer has no Node access at all, and the preload exposes only what you explicitly allowed.

---

## The Workflow (Copy This)

This is the repeatable procedure for wiring up a safe preload API. Do it in this order every time.

**1. Scaffold the project (if starting fresh)**

```
my-app/
  main.js
  preload.js
  renderer/
    index.html
    renderer.js
  package.json
```

**2. Configure `BrowserWindow` in `main.js` to point at the preload**

Open `main.js`. When you create your `BrowserWindow`, add a `webPreferences` block:

```js
// main.js
const { app, BrowserWindow } = require('electron')
const path = require('path')

function createWindow() {
  const win = new BrowserWindow({
    width: 900,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,   // default true; write it explicitly so the intention is visible
      nodeIntegration: false,   // default false; write it explicitly for the same reason
      sandbox: true,            // restricts the renderer even further — covered in rung 5
    },
  })

  win.loadFile('renderer/index.html')
}

app.whenReady().then(createWindow)
```

The `path.join(__dirname, 'preload.js')` pattern is mandatory. Do not use a relative string like `'./preload.js'` — the working directory at runtime is not guaranteed. Always build the absolute path with `__dirname`.

**3. Decide what your API surface will be before writing a single line of preload**

This is the discipline the rung is really teaching. Ask: what does the renderer actually need from the OS or main process? Write it down as a list of named operations with their inputs and outputs.

For this example, we want one operation: `readConfig()`. It returns the app's current configuration object. No arguments. Returns a plain object.

```
window.api
  └── readConfig() → Promise<{ theme: string, language: string }>
```

That's the entire surface. If you haven't written it down, you haven't designed it.

**4. Write the preload script**

```js
// preload.js
const { contextBridge, ipcRenderer } = require('electron')

contextBridge.exposeInMainWorld('api', {
  readConfig: () => ipcRenderer.invoke('config:read'),
})
```

That's it. Four lines that do everything correctly:

- `ipcRenderer` is used inside the preload — the renderer never touches it.
- Only `ipcRenderer.invoke` is called, not the whole `ipcRenderer` object exposed.
- The function is named (`readConfig`) so the renderer has a clear, stable contract.
- The return value of `invoke` is a `Promise` — the renderer gets a promise, not a callback, not a node stream.

**5. Handle the IPC call in `main.js`**

The preload calls `ipcRenderer.invoke('config:read')`. Something in main needs to handle that channel:

```js
// main.js (add to existing file)
const { ipcMain } = require('electron')

ipcMain.handle('config:read', async () => {
  // In a real app this would read from a file or store.
  // For now, return hardcoded data.
  return {
    theme: 'dark',
    language: 'en',
  }
})
```

Notice `ipcMain.handle` mirrors `ipcRenderer.invoke` — they form a matched pair. The `handle` callback's return value becomes the resolved value of the `invoke` promise. This pattern (invoke/handle) is for request-response flows, which is exactly what `readConfig` is.

**6. Call the API from the renderer**

```js
// renderer/renderer.js
async function init() {
  const config = await window.api.readConfig()
  console.log('Config loaded:', config)
  document.getElementById('theme').textContent = config.theme
}

init()
```

The renderer has no `require`. No `ipcRenderer`. No `process`. It just calls `window.api.readConfig()` like any other async function.

**7. Prove the isolation**

Add this to `renderer.js` and open DevTools:

```js
// These should all be undefined or throw — that's the proof
console.log('require:', typeof require)           // "undefined"
console.log('process:', typeof process)           // "undefined"
console.log('ipcRenderer:', typeof ipcRenderer)   // "undefined"
console.log('window.api:', typeof window.api)     // "object" — the only door
```

If `require` is anything other than `undefined`, your `nodeIntegration` is on or `contextIsolation` is off. Fix it before proceeding.

---

## Produce the Artifact

Here is the complete, working skeleton. Fill it in for your own app by replacing the `readConfig` example with your actual operations.

**`main.js`**

```js
const { app, BrowserWindow, ipcMain } = require('electron')
const path = require('path')

function createWindow() {
  const win = new BrowserWindow({
    width: 900,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      nodeIntegration: false,
      sandbox: true,
    },
  })

  win.loadFile('renderer/index.html')
}

// --- IPC Handlers ---
// One handler per channel. Keep each focused on a single operation.

ipcMain.handle('config:read', async (_event) => {
  // _event is the IPC event object — you rarely need it in a handler
  // but receiving and ignoring it explicitly is good practice
  return {
    theme: 'dark',
    language: 'en',
  }
})

// --- App Lifecycle ---

app.whenReady().then(createWindow)

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit()
})

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) createWindow()
})
```

**`preload.js`**

```js
const { contextBridge, ipcRenderer } = require('electron')

// This is your entire API surface.
// Every method here is a deliberate, named capability.
// Nothing else from Node or Electron leaks to the renderer.

contextBridge.exposeInMainWorld('api', {
  readConfig: () => ipcRenderer.invoke('config:read'),
})

// ---- Isolation proof (remove before production) ----
// Uncomment to verify the preload itself still has Node access:
// console.log('[preload] Node version:', process.versions.node)
// This log appears in the MAIN PROCESS console (not DevTools).
```

**`renderer/index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <!-- Content Security Policy — minimal for now, hardened in rung 5 -->
  <meta http-equiv="Content-Security-Policy"
        content="default-src 'self'; script-src 'self'" />
  <title>Electron L03</title>
</head>
<body>
  <h1>Config Loader</h1>
  <p>Theme: <span id="theme">loading…</span></p>
  <p>Language: <span id="language">loading…</span></p>

  <!-- DevTools isolation proof -->
  <script>
    // These run inline only to make the isolation visible in DevTools.
    // In a real app, put all JS in renderer.js and reference it below.
    console.log('require:', typeof require)         // "undefined"
    console.log('process:', typeof process)         // "undefined"
    console.log('window.api:', typeof window.api)   // "object"
  </script>

  <script src="renderer.js"></script>
</body>
</html>
```

**`renderer/renderer.js`**

```js
// Renderer has no Node access. It only knows about window.api.

async function init() {
  try {
    const config = await window.api.readConfig()
    document.getElementById('theme').textContent = config.theme
    document.getElementById('language').textContent = config.language
  } catch (err) {
    console.error('Failed to load config:', err)
  }
}

init()
```

**`package.json` (minimum)**

```json
{
  "name": "electron-l03",
  "version": "0.1.0",
  "main": "main.js",
  "scripts": {
    "start": "electron ."
  },
  "devDependencies": {
    "electron": "^latest"
  }
}
```

Run `npm install` then `npm start`. You should see the window, the config values rendered, and the isolation proof in DevTools console.

---

## Pitfalls

### Pitfall 1: Pointing `preload` at the wrong path

**Symptom:** The app opens, `window.api` is `undefined`, and no error appears in DevTools. Main process console may log `Unable to load preload script`.

**Cause:** The `preload` path in `webPreferences` is wrong. If you use a relative path like `'./preload.js'`, Node resolves it from the *current working directory*, which at runtime is usually the project root — but if you launch from a different directory, it breaks.

**Fix:** Always use `path.join(__dirname, 'preload.js')`. This resolves relative to `main.js`, which is always correct.

```js
// Wrong
preload: './preload.js'

// Right
preload: path.join(__dirname, 'preload.js')
```

---

### Pitfall 2: Exposing `ipcRenderer` directly

**Symptom:** The app works, but your preload looks like:

```js
// BAD — do not do this
contextBridge.exposeInMainWorld('api', {
  ipcRenderer: ipcRenderer,
})
```

**Why it's wrong:** You've handed the renderer a fully-featured IPC object. The renderer can now send to *any* IPC channel — including channels you didn't intend it to reach. In a real app with many handlers, this is the same as handing out a master key. Any bug or XSS in the renderer can abuse it.

**Fix:** Expose named wrapper functions, not the raw object.

```js
// Good — the renderer can only invoke the one channel you meant
contextBridge.exposeInMainWorld('api', {
  readConfig: () => ipcRenderer.invoke('config:read'),
})
```

---

### Pitfall 3: Forgetting `contextIsolation: true` (or setting it to `false`)

**Symptom:** Everything seems to work, but opening DevTools shows that `require`, `process`, or `ipcRenderer` are accessible from the renderer console.

**Cause:** `contextIsolation` defaults to `true` in modern Electron, but if you're working from an old tutorial or copied someone's `webPreferences` block, you might have `contextIsolation: false` explicitly set.

**Fix:** Never set `contextIsolation: false`. Without it, the preload's scope bleeds into the renderer, and `contextBridge` itself has no isolation boundary to enforce. The whole security model collapses.

```js
// Never do this
webPreferences: {
  contextIsolation: false, // ← destroys the security model
}
```

---

### Pitfall 4: Returning non-serializable values from a handler

**Symptom:** `window.api.readConfig()` rejects with a serialization error, or the promise resolves to `undefined` when you expected an object.

**Cause:** `ipcMain.handle` returned something that cannot be structured-cloned: a class instance with methods, a `Map`, a `Set`, a function, a `Buffer` (without conversion), etc.

**Fix:** Return only plain JSON-compatible values from handlers: objects, arrays, strings, numbers, booleans, `null`. If you need to return binary data, convert it to a `Uint8Array` or a base64 string first.

```js
// Wrong — class instance with methods
ipcMain.handle('config:read', () => new Config())

// Right — plain object
ipcMain.handle('config:read', () => ({ theme: 'dark', language: 'en' }))
```

---

### Pitfall 5: Putting logic in the preload that belongs in main

**Symptom:** Your preload script is reading files, hitting the network, or doing computation.

**Why it's wrong:** The preload is *wiring*, not *work*. It should be thin: import `contextBridge` and `ipcRenderer`, call `exposeInMainWorld` once, and exit. If you put real logic there, you're growing the trusted surface area unnecessarily — any bug in preload logic is a bug in privileged code.

**Fix:** Move the logic to `main.js` inside an `ipcMain.handle`. The preload's only job is to dispatch.

```js
// Wrong — logic in preload
contextBridge.exposeInMainWorld('api', {
  readConfig: () => {
    const fs = require('fs')               // ← logic that belongs in main
    return JSON.parse(fs.readFileSync('config.json', 'utf-8'))
  },
})

// Right — preload dispatches, main does the work
contextBridge.exposeInMainWorld('api', {
  readConfig: () => ipcRenderer.invoke('config:read'),
})
```

---

### Pitfall 6: Naming channels with generic strings

**Symptom:** No error, but as the app grows, it becomes hard to know which renderer triggered which handler, and channel name collisions start causing weird behavior.

**Fix:** Adopt a `domain:action` naming convention from day one. Use the same string in both the preload and the handler — consider defining channel names as shared constants.

```js
// channels.js (shared between main and preload via require)
module.exports = {
  CONFIG_READ: 'config:read',
  FILE_OPEN:   'file:open',
}
```

```js
// preload.js
const { CONFIG_READ } = require('./channels')
contextBridge.exposeInMainWorld('api', {
  readConfig: () => ipcRenderer.invoke(CONFIG_READ),
})
```

---

### Pitfall 7: Testing isolation in the wrong console

**Symptom:** You check `typeof require` and it says `"function"` — panic.

**Cause:** You're looking at the *main process* DevTools console (the terminal output from `electron .`), not the renderer DevTools. The main process absolutely has `require` — that's expected. The renderer DevTools are the ones you open with Ctrl+Shift+I (or `win.webContents.openDevTools()` in code).

**Fix:** Open DevTools from inside the app window. Type `typeof require` there. That's the renderer context.

---

## Terms Used

**Preload script**
A JavaScript file that runs in the renderer process before the page loads, with controlled access to Node and Electron APIs. Specified via `webPreferences.preload`. It is the designated setup location for the `contextBridge`.

**`contextBridge`**
An Electron API available only in the preload context. Its primary method, `exposeInMainWorld(key, api)`, installs a safe, serialized copy of `api` onto the renderer's `window` object under the given `key`.

**`exposeInMainWorld(key, api)`**
The single call that defines the renderer's entire API surface. Arguments and return values crossing this boundary are structured-cloned, preventing live references or prototypes from escaping the preload context.

**Context isolation (`contextIsolation: true`)**
A `BrowserWindow` option that places the preload script's JavaScript context and the renderer page's JavaScript context in separate V8 contexts, even though they share the same DOM. Without this, the preload's variables are directly accessible from the renderer, defeating the isolation model.

**`nodeIntegration: false`**
A `BrowserWindow` option (the default) that removes Node.js globals (`require`, `process`, `__dirname`, etc.) from the renderer context entirely. When `false`, the renderer is a plain browser sandbox with no OS access.

**`ipcRenderer.invoke(channel, ...args)`**
An async IPC call from the renderer (or preload) to main. Returns a `Promise` that resolves to whatever `ipcMain.handle` returns. The request-response primitive for preload-initiated calls.

**`ipcMain.handle(channel, handler)`**
The main-process counterpart to `invoke`. Registers an async function that receives IPC requests on `channel` and whose return value becomes the resolved value of the matching `invoke` promise.

**IPC channel**
A named string identifying a communication route between processes. By convention, name channels `domain:action` (e.g., `config:read`, `file:open`) to make routes readable and to avoid collisions.

**Structured clone**
The serialization algorithm used to copy values across the `contextBridge` and IPC boundaries. Supports plain objects, arrays, primitives, `ArrayBuffer`, `Uint8Array`. Does not support class instances with methods, functions (except as wrapped by the bridge membrane), `Map`, `Set`, or circular references in some cases.

**`sandbox: true`**
A `BrowserWindow` option that further restricts the renderer process at the OS level, similar to how Chrome sandboxes its renderer processes. Covered in depth in rung 5.

**Main world**
The JavaScript execution context of the renderer page. `exposeInMainWorld` installs your API into this world, making it available as `window.api` (or whatever key you pass).

**Preload context**
The special JavaScript execution context in which the preload script runs. Isolated from the main world by `contextIsolation`, but able to see both the DOM and a subset of Node/Electron APIs.

---

## Going Deeper

### TypeScript types for your API

The renderer can't `import` the preload's types directly — they're in different bundles. The standard pattern is to declare the `window.api` shape as a global interface in a `.d.ts` file that your renderer TypeScript sees:

```ts
// src/renderer.d.ts
interface Window {
  api: {
    readConfig: () => Promise<{ theme: string; language: string }>
  }
}
```

Add this file to your `tsconfig.json`'s `include` array and the renderer gains full type-checked access to `window.api`. The preload itself should be typed with the same shape as a sanity check.

### Keeping the API flat and small

Resist the urge to build a deep nested API object (`window.api.fs.read`, `window.api.config.user.preferences.get`). Every level of nesting is one more place to accidentally expose something. A flat list of named async functions is easier to audit, easier to type, and easier to reason about. If you have more than a dozen methods, consider whether some of them should be folded into fewer, more intentional calls.

### Validating inputs in main

The preload is trusted, but a compromised renderer could invoke `ipcRenderer.invoke` with unexpected arguments — corrupted data, injection payloads, pathologically large objects. The `ipcMain.handle` callback should validate its inputs the same way a web server validates request bodies. Do not assume the data coming over IPC is well-formed. This is covered fully in rung 5, but start the habit now.

### Multiple windows, one preload

If your app creates multiple `BrowserWindow` instances — settings panel, about dialog, main view — each gets its own renderer process, but they can share the same preload file. The `window.api` each window sees is the same shape. This is the right default. Only diverge if a window genuinely needs a different privilege set (e.g., a sandboxed preview window that should see no API at all).

### What `sandbox: true` adds

In this rung, we set `sandbox: true` but haven't explained it. The preload still runs correctly in sandbox mode — it has access to `contextBridge` and `ipcRenderer` regardless. But sandbox mode removes most of the remaining Node access the preload would otherwise have (raw `require` of arbitrary modules, `fs`, `child_process`, etc.), further narrowing what a compromised preload could do. Rung 5 explains the full picture.

---

### Bridge to Rung 4

Right now, `readConfig` is a one-shot request: the renderer asks, the main responds, done. But real apps need more than that. What if the main process wants to *push* information to the renderer unprompted — a file-system watcher fires, a background download completes, a system event occurs? And what if the renderer needs to fire-and-forget rather than wait for a response?

Rung 4 — *IPC in Practice: invoke/handle, send/on, and Push from Main* — covers the full IPC vocabulary. You'll learn when to use `invoke/handle` (request-response), `send/on` (fire-and-forget), and `webContents.send` (server-push from main to renderer) — and how to keep each channel narrow and contract-driven, building directly on the `window.api` pattern you established here.
