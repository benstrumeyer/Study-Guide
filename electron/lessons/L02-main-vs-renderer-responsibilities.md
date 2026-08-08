# Main vs Renderer: Who Owns What, and Why the Split Exists
> **Ask "which process owns this?" before writing a single line**: the architectural split is not a convention — it is the load-bearing wall every Electron app is built on.

**Tier:** Beginner  ·  **Lesson handle:** Take a feature spec (e.g., "open a file and show its contents") and produce a written responsibility map assigning each step to main or renderer, justifying the boundary — then stub both sides without yet wiring them together.

---

## Intuition

Imagine a restaurant. The dining room is beautiful: soft lighting, white tablecloths, attentive servers who carry plates, refill water, and respond to every guest request. None of them have a key to the walk-in freezer, and none of them know the vendor's delivery schedule. That knowledge lives in the kitchen, with the chef.

The chef does not walk into the dining room and seat guests. The servers do not walk into the kitchen and operate the ovens. There is a pass-through window — a small, intentional gap in the wall where plates move from kitchen to table and special requests move back the other way.

This is the Electron process model.

- The **renderer process** is the dining room. It runs Chromium. It owns the DOM, handles user interaction, renders HTML and CSS, and runs the JavaScript your web-page code is written in. It is where your React components live, where your buttons get clicked, where your text fields get typed into. It is visible, friendly, and — by design — it has no keys to the freezer.

- The **main process** is the kitchen. It runs Node.js. It owns the filesystem, spawns and manages windows, talks to the operating system, handles application-wide state, and has full access to every privileged API Electron exposes. It is invisible to the user, but nothing significant happens without it.

- The **pass-through window** is IPC — Inter-Process Communication. We will build it properly in lesson 4. For now, the important thing is that it is *narrow* and *intentional*. You decide exactly what passes through.

The question to tattoo on your wrist: **"Which process owns this?"**

Ask it for every function you write, every npm module you reach for, every API you call. The answer is almost always obvious once you internalize the model. It becomes instinctive fast — but only if you practice it explicitly at first.

---

## What's Actually Happening

### Two separate OS processes

When you launch an Electron app, the operating system starts at least two processes:

1. **The main process** — one, exactly one, for the lifetime of the application. It is the entry point: the file you point `"main"` at in `package.json`. It runs Node.js with full system access. It creates and manages `BrowserWindow` instances. It controls the application lifecycle (the `app` module). It handles native UI surfaces like menus, the system tray, and dock integration.

2. **One renderer process per `BrowserWindow`** — potentially many. Each browser window is an isolated Chromium renderer. It loads an HTML file (your UI) and runs the JavaScript in that page's context. By default, it does not have access to Node.js modules. It does not know the filesystem exists. It cannot create other windows.

These processes do not share memory. Variables declared in main are invisible to the renderer, and vice versa. If you set `app.someVar = 42` in main, the renderer cannot read it. They are siblings managed by the OS, communicating only through the channels Electron provides.

This is not an accident or a limitation. It is a deliberate architectural choice, and understanding *why* it was made is what separates engineers who fight Electron from engineers who use it fluently.

### Why renderers are sandboxed and untrusted

A renderer loads and executes web content. Web content — even your own — is the most hostile code-execution surface on a modern computer. It runs third-party scripts, fetches remote data, handles user-supplied input, and in many real apps loads content from URLs you do not fully control (markdown previews, embedded webviews, user-pasted links).

If that renderer had direct access to Node.js, a single cross-site scripting flaw, a malicious npm dependency, or a compromised CDN script could `require('child_process')` and run arbitrary commands on the user's machine with the user's permissions. The renderer would be a browser tab with root access.

Electron's answer is to treat every renderer as potentially compromised. The renderer is untrusted by design. Privileged operations must be explicitly delegated from main, over a narrow IPC channel, with validation on the main side. This is the security posture you will harden in lesson 5. For now, internalize the principle: **the renderer asks, main decides**.

### The Electron API surface is split along the same boundary

Electron exports a large API. Most modules are available only in the process they belong to. A partial map:

| Available in **main** only | Available in **renderer** only | Available in **both** |
|---|---|---|
| `app` | `ipcRenderer` | `shell` (limited) |
| `BrowserWindow` | `desktopCapturer` | `clipboard` |
| `Menu`, `MenuItem` | — | `nativeImage` |
| `Tray` | — | — |
| `dialog` | — | — |
| `globalShortcut` | — | — |
| `ipcMain` | — | — |
| `protocol` | — | — |
| `session` | — | — |
| `powerMonitor` | — | — |
| `autoUpdater` | — | — |

If you try to call `dialog.showOpenDialog()` from a renderer, Electron either throws or silently does nothing depending on the version and context. The API surface enforces the model. When in doubt, check the Electron docs — each module's page says which process context it belongs to.

### One main process, many renderer processes

There is always exactly one main process. There can be zero, one, or many renderer processes — one per `BrowserWindow`. This matters for state:

- **App-wide state** belongs in main. If two windows need to share data (a settings object, the currently open file path, a user session), main owns it and dispatches updates to renderers via IPC.
- **Per-window UI state** belongs in the renderer. Which accordion panel is expanded, what text is in the search box, which row is selected in a table — that is renderer territory.

Getting this wrong is the source of a whole class of Electron bugs where two windows go out of sync, or where state mysteriously resets when a window closes and reopens.

### The cost of putting heavy logic in the wrong process

The main process runs the application event loop. It processes window events, IPC messages, OS signals, and the app lifecycle. It is single-threaded.

If you do heavy synchronous work in main — reading a large file synchronously, running a CPU-intensive computation, doing a blocking network call — you block the event loop. The application freezes. Windows stop responding. The OS marks the app as unresponsive.

The renderer, being a separate process running Chromium's V8, has its own event loop. CPU-heavy work in the renderer freezes *that window* but does not freeze other windows and does not block main. This is one reason some heavy computation intentionally lives in renderer processes or dedicated worker threads spawned from them — but this is an advanced topic. The beginner rule is: **do not block main's event loop with synchronous heavy work**.

Conversely, putting too much logic in the renderer increases the attack surface. A renderer doing filesystem work, spawning child processes, or touching raw OS APIs is a renderer that an attacker could exploit to do those same things.

---

## The Workflow (copy this)

Use this process every time you sit down to add a feature to an Electron app.

**1. Write the feature as a user story.**

Do not touch code. Write one sentence: "The user clicks a button and the app reads a local file, then displays its contents in the window."

**2. Identify every discrete action in that story.**

Break the story into atomic steps. For the file-reading example:

- User clicks a button
- App opens a file-picker dialog
- User selects a file
- App reads the file from disk
- App sends the file contents to the window
- Window displays the contents in a `<pre>` element

**3. Assign each step to main or renderer using these rules.**

| Step involves... | Assign to |
|---|---|
| DOM manipulation, event listeners, UI state | **renderer** |
| `BrowserWindow`, `Menu`, `Tray`, `dialog` | **main** |
| Filesystem, `path`, `os`, native modules | **main** |
| Sending/receiving a request across the boundary | **both** (renderer sends, main handles) |
| Displaying data received from main | **renderer** |

Running the example:

| Step | Owner | Reason |
|---|---|---|
| User clicks a button | renderer | Button is a DOM element |
| Open a file-picker dialog | main | `dialog` is a main-only API |
| User selects a file | main | `dialog` returns the path to main |
| Read the file from disk | main | Filesystem access belongs in main |
| Send contents to the window | main → renderer | IPC push from main |
| Display in a `<pre>` element | renderer | DOM manipulation |

**4. Draw the boundary explicitly.**

Mark the IPC crossing. What message does the renderer send? What does main return? What does the renderer do with the response? You do not need to write IPC code yet — just name the crossing.

For the example:
- Renderer sends: `"open-file"` (no payload)
- Main returns: `{ content: string, path: string } | null`
- Renderer does: render `content` into a `<pre>`, show `path` in a header

```mermaid
sequenceDiagram
  participant R as Renderer
  participant M as Main

  R->>M: send open-file-request
  M->>M: run dialog.showOpenDialog
  M->>M: read file with fs.promises.readFile
  M-->>R: reply with content and path
  R->>R: render content into pre element
```

*The temporal order behind the responsibility map above — who asks, who acts, who receives.*

**5. Stub both sides without wiring them together.**

Write the skeletons. Empty function bodies, `TODO` comments for the IPC channel, no actual calls across the boundary yet. The goal is to force yourself to think through the interface before implementing it.

**6. Review: does any renderer code touch a main-only API?**

Scan your stubs. If a renderer file imports `dialog`, `app`, `BrowserWindow`, or any Node built-in like `fs` or `path`, stop. Move that logic to main or flag it as a TODO to wire through IPC.

---

## Produce the Artifact

Below is the responsibility map and stub scaffold for the "open a file and show its contents" feature. This is the deliverable you produce at the end of this lesson for any new feature.

### Responsibility Map

```
Feature: Open a local file and display its contents in the window

┌─────────────────────────────────────────────────────┐
│  RENDERER PROCESS                                   │
│                                                     │
│  [button: "Open File"]                              │
│    └─ onclick → send IPC: "open-file-request"       │
│                                                     │
│  [IPC listener: "open-file-response"]               │
│    └─ receives { content, path } | null             │
│    └─ renders content into <pre>                    │
│    └─ renders path into <header>                    │
│    └─ shows error state if null                     │
│                                                     │
│  Owns: DOM, user interaction, display state         │
│  Does NOT own: filesystem, dialog, window creation  │
└─────────────────┬───────────────────────────────────┘
                  │  IPC boundary
                  │  ↑ "open-file-request" (no payload)
                  │  ↓ "open-file-response" ({ content, path } | null)
                  │
┌─────────────────┴───────────────────────────────────┐
│  MAIN PROCESS                                       │
│                                                     │
│  [IPC handler: "open-file-request"]                 │
│    └─ calls dialog.showOpenDialog()                 │
│    └─ if cancelled → reply null                     │
│    └─ reads file with fs.promises.readFile()        │
│    └─ replies { content, path }                     │
│                                                     │
│  Owns: dialog, filesystem, path resolution          │
│  Does NOT own: DOM, per-window UI state             │
└─────────────────────────────────────────────────────┘
```

### main.js stub

```js
const { app, BrowserWindow, ipcMain, dialog } = require('electron')
const fs = require('fs')
const path = require('path')

// --- Window creation (main owns all BrowserWindow instances) ---
function createWindow() {
  const win = new BrowserWindow({
    width: 900,
    height: 650,
    webPreferences: {
      // We will add a preload script in lesson 3.
      // For now this is a bare window.
      preload: path.join(__dirname, 'preload.js'),
    },
  })
  win.loadFile('index.html')
}

app.whenReady().then(createWindow)

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit()
})

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) createWindow()
})

// --- IPC handler: open-file-request ---
// Main owns: dialog API, filesystem, path resolution.
// It returns the result to the renderer; it does not touch the DOM.
ipcMain.handle('open-file-request', async () => {
  // TODO (lesson 4): implement fully
  // Step 1: open a dialog to pick a file
  // Step 2: read the selected file from disk
  // Step 3: return { content, path } to renderer, or null if cancelled
})
```

### renderer.js stub

```js
// renderer.js runs inside the BrowserWindow's web page.
// It owns the DOM and user interaction.
// It does NOT touch the filesystem, dialog, or any Node APIs.

document.addEventListener('DOMContentLoaded', () => {
  const openButton = document.getElementById('open-btn')
  const contentPane = document.getElementById('content-pane')
  const pathHeader = document.getElementById('path-header')

  openButton.addEventListener('click', async () => {
    // TODO (lesson 4): send IPC message "open-file-request" to main
    // and await the response { content, path } | null
    const result = null // placeholder until IPC is wired

    if (!result) {
      contentPane.textContent = '(no file selected)'
      pathHeader.textContent = ''
      return
    }

    pathHeader.textContent = result.path
    contentPane.textContent = result.content
  })
})
```

### preload.js stub

```js
// The preload script runs before the renderer's web content loads.
// It has access to both the renderer context and (carefully) Node/Electron APIs.
// We will build this out fully in lesson 3.
// For now, it exists as an empty placeholder so the webPreferences
// configuration above has something to point at.

// Nothing here yet — lesson 3 fills this in.
```

### index.html stub

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>File Viewer</title>
  <!-- A Content Security Policy will be added in lesson 5 -->
</head>
<body>
  <header>
    <button id="open-btn">Open File</button>
    <span id="path-header"></span>
  </header>
  <main>
    <pre id="content-pane">(no file loaded)</pre>
  </main>
  <script src="renderer.js"></script>
</body>
</html>
```

Read these stubs carefully. Notice what is absent:

- `renderer.js` imports nothing from `electron` or Node. It cannot; nothing has been exposed to it yet.
- `main.js` never touches the DOM. It does not know what a `<pre>` element is.
- The IPC channel is named but empty — that is intentional. The names `"open-file-request"` and `"open-file-response"` form a contract. Both sides agree on them before the plumbing is connected.

This stub pattern — responsibility map first, stubs second, wiring third — is the discipline that keeps Electron apps from becoming tangled messes where filesystem calls appear in button click handlers and DOM manipulation leaks into main.

---

## Pitfalls

### Pitfall 1: Calling main-only APIs from the renderer

**Symptom:** `dialog is not defined`, `app.quit is not a function`, or — worse — silent failures where nothing happens and no error is thrown.

**Why it happens:** You wrote something like `const { dialog } = require('electron')` in a renderer file, expecting it to work the way it does in main.

**Fix:** Move the call to main and expose the result or action via IPC. The renderer never calls `dialog.showOpenDialog()` directly. It sends a message to main and main does the dialog work. We build this bridge properly in lessons 3 and 4.

---

### Pitfall 2: Putting all your app logic in main because "Node is available there"

**Symptom:** A main.js that is thousands of lines long, containing business logic, data transformation, string parsing, and UI-state management. The renderer is a thin shell that forwards everything to main.

**Why it happens:** New Electron developers discover that main has Node, and they write all their logic there to avoid the renderer's constraints. This seems safe. It is not.

**Consequences:** You are blocking main's event loop with synchronous logic. Your app freezes during computation. You are also making the code harder to test (main logic is not unit-testable without spinning up an Electron environment) and harder to reason about.

**Fix:** Move data transformation, parsing, and business logic to the renderer or to utility modules that can be shared. Main should be an orchestrator — thin glue between the OS and the renderer — not a monolith.

---

### Pitfall 3: Sharing state via global variables in main

**Symptom:** You store the "current open file" in a module-level variable in main.js, and then you try to access it from a renderer.

```js
// main.js — WRONG PATTERN
let currentFilePath = null

ipcMain.handle('get-current-file', () => currentFilePath) // this is fine
// But then in renderer.js, you try to do:
// const { currentFilePath } = require('./main') // this does NOT work
```

**Why it happens:** People coming from web development are used to a single JavaScript runtime. The concept that two `.js` files in the same project live in completely isolated processes — with no shared memory, no shared module cache — takes a moment to land.

**Fix:** All cross-process state access must go through IPC. Main holds the state; main exposes it through handlers; renderers request it. There is no shortcut.

---

### Pitfall 4: nodeIntegration: true as a quick fix

**Symptom:** You are frustrated that the renderer cannot use `require()` or access Node APIs, so you add `nodeIntegration: true` to `webPreferences` and everything suddenly works.

**Why it happens:** It does solve the immediate problem. The renderer can now call `require('fs')` and `require('electron')`.

**Consequences:** You have removed the security boundary that protects your users. Any malicious script that runs in that renderer — a compromised dependency, an XSS vulnerability, a script injected via a `webview` — now has full Node.js access on the user's machine. This is a known critical vulnerability class in Electron apps. Lesson 5 covers this in depth. For now: do not do this. The correct path is the preload script, covered in lesson 3.

---

### Pitfall 5: Blocking the main event loop with synchronous I/O

**Symptom:** The application hangs when reading large files. Window controls become unresponsive. The OS spins the beach ball / shows "not responding."

**Why it happens:** Using synchronous Node APIs (`fs.readFileSync`, `fs.readdirSync`) in main-process code that runs in a hot path — inside an IPC handler that gets called frequently, or during app startup for large operations.

**Fix:** Use async APIs (`fs.promises.readFile`, `fs.promises.readdir`). IPC handlers registered with `ipcMain.handle()` accept async functions and will await them. Make every I/O call in main use promises or async/await. Reserve synchronous I/O for truly one-time startup configuration reads of tiny files.

---

### Pitfall 6: Forgetting that there can be multiple renderer processes

**Symptom:** An app with two windows behaves unexpectedly — closing one window clears state that the other window was displaying, or sending a message to "the renderer" ends up going to the wrong window.

**Why it happens:** You mentally modeled the app as one main + one renderer, and that model breaks the moment a second window opens.

**Fix:** Main tracks `BrowserWindow` instances explicitly. When pushing data to a renderer, target a specific window via `win.webContents.send(...)`. When accepting requests from a renderer, the IPC event carries a `sender` reference (`event.sender`) that identifies exactly which window sent the message. Build window management into main from the start, not as an afterthought.

---

## Terms Used

**main process**
The single Node.js process that serves as the entry point of an Electron application. It manages application lifecycle, creates and controls `BrowserWindow` instances, and owns all privileged OS APIs. There is exactly one per running app.

**renderer process**
A Chromium-based process associated with a single `BrowserWindow`. It runs the web content (HTML, CSS, JavaScript) that the user sees. Each window has its own isolated renderer. By default, renderers do not have access to Node.js.

**process isolation**
The operating system separation between the main process and renderer processes. They do not share memory or module scope. All communication must be explicit and intentional.

**IPC (Inter-Process Communication)**
The mechanism Electron provides for main and renderer processes to exchange messages. The primary APIs are `ipcMain` (in main) and `ipcRenderer` (in renderer). Covered fully in lesson 4.

**sandboxed renderer**
A renderer running without Node.js integration, isolated from the host OS. This is the desired default security posture. A sandboxed renderer can only do what its web-page JavaScript can normally do — plus whatever the preload script explicitly exposes.

**nodeIntegration**
A `webPreferences` option that, when `true`, gives the renderer full Node.js access. This is a security risk and should be left `false` (the default) in all production apps.

**app module**
The main-process-only Electron module that controls the application lifecycle: `app.whenReady()`, `app.quit()`, `app.on('window-all-closed', ...)`. Inaccessible from renderers.

**BrowserWindow**
The main-process class that creates and manages application windows. Each `BrowserWindow` spawns a renderer process to display its content.

**ipcMain**
The main-process side of IPC. Registers handlers (`ipcMain.handle`) for request/response patterns and listeners (`ipcMain.on`) for fire-and-forget messages from renderers.

**ipcRenderer**
The renderer-process side of IPC. Sends messages to main (`ipcRenderer.invoke`, `ipcRenderer.send`) and listens for pushes from main (`ipcRenderer.on`). Not directly accessible in renderer code — it must be exposed through the preload script (lesson 3).

**responsibility map**
The deliverable from this lesson: a written diagram or table assigning each step of a feature to main or renderer, with the IPC boundary named explicitly.

**webPreferences**
The configuration object passed to `BrowserWindow` at creation time. Controls security settings (`nodeIntegration`, `contextIsolation`, `sandbox`) and specifies the preload script path.

**preload script**
A special script that runs before the renderer's web content loads, with controlled access to both renderer context and Electron/Node APIs. The correct mechanism for exposing capabilities to the renderer. Covered in depth in lesson 3.

---

## Going Deeper

You now have the architectural model and the discipline of the responsibility map. Two directions from here:

**Solidify the model:** Pick any existing Electron app you have worked with or can inspect (VS Code is open-source and is built on Electron). Read its main process entry point and identify: how many `BrowserWindow`s does it create? What IPC channels does it register? What OS APIs does it use? Then look at one renderer file and confirm: it never touches main-only APIs directly. Seeing the pattern in a production codebase cements it.

**Go to lesson 3 — The Preload Script and contextBridge:** The responsibility map you produced in this lesson has a gap: the renderer's stubs say `// TODO: send IPC message` but the renderer has no access to `ipcRenderer`. How does the renderer side of the IPC channel get wired up without enabling `nodeIntegration`? The answer is the preload script — a thin, carefully controlled script that runs in a privileged context and uses `contextBridge.exposeInMainWorld()` to hand exactly the right capabilities to the renderer's web content. Lesson 3 builds that bridge and explains why its smallness is a feature, not a limitation.
