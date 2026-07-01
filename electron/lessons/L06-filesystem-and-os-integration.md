# Filesystem and OS Integration: Dialogs, Paths, Shell, and Protocols
> **The OS payoff**: This is where your Electron app stops being a website and starts being software.

**Tier:** Intermediate  ·  **Lesson handle:** Build a working open-edit-save flow: a native file-open dialog in main, file read/write against the proper userData location, an 'open in browser' link routed safely through shell.openExternal, and registration of a custom protocol with single-instance handling.

---

## Intuition

Think about what separates a native desktop app from a browser tab. The browser tab can render beautiful UI and talk to servers, but it cannot open a Save File dialog, it cannot write to `~/Documents`, it cannot intercept a `myapp://` deep link, and it cannot prevent two copies of itself from running at once. These capabilities are not cosmetic — they are the entire reason users install software instead of just bookmarking a URL.

Electron gives you access to all of them. But because the renderer is essentially a browser tab (Chromium, sandboxed, untrusted), every one of these OS operations lives in the **main process**. The renderer asks; main does the work; main returns the result. You already learned this protocol in rungs 3 and 4. Now you are filling in the most important category of "work main can do."

A useful analogy: imagine a hotel. The renderer is a guest — they can call the front desk and make requests. Main is the concierge — they have the keys, the contacts, and the authority. The guest never goes behind the desk themselves. They say "I need a file opened" and the concierge uses the right tool and reports back. The guest does not care whether the concierge called the bellhop or went personally; they just get the result.

This lesson covers five distinct OS capabilities:

1. **Native dialogs** — `dialog.showOpenDialog`, `dialog.showSaveDialog`: let the OS draw the file picker so you don't have to.
2. **Canonical paths** — `app.getPath()`: never hardcode `~/Desktop` or `C:\Users`; ask Electron where things actually live on the current machine and OS.
3. **File I/O off the UI thread** — using Node's `fs/promises` from main and returning results over IPC.
4. **Shell integration** — `shell.openExternal` and `shell.openPath`: hand URLs and files back to the OS respectfully, with mandatory validation.
5. **Custom protocols and single-instance locking** — register `myapp://` deep links and prevent two app windows from fighting over them.

---

## What's Actually Happening

### The Dialog APIs

`dialog.showOpenDialog(browserWindow, options)` is an async call into the OS's native file-picker machinery. On macOS it summons an NSOpenPanel; on Windows it triggers IFileOpenDialog (the modern COM shell dialog); on Linux it calls GTK or Qt depending on the desktop environment. You get back a Promise that resolves to `{ canceled: boolean, filePaths: string[] }`. The path strings are absolute, native-format paths — backslashes on Windows, forward slashes on macOS/Linux.

`dialog.showSaveDialog` works identically but returns `{ canceled: boolean, filePath: string | undefined }`. Note the singular: you get one path or nothing.

Both dialogs are **modal when given a BrowserWindow argument**. Pass `null` or omit the window to get a floating dialog — fine for quick tools, wrong for most apps because the user can interact with the window behind it.

The `filters` option accepts an array of `{ name, extensions }` objects. Extensions are strings without the dot: `{ name: 'Text Files', extensions: ['txt', 'md'] }`. The OS uses this to pre-filter the file picker.

### app.getPath() — The Only Safe Way to Locate Directories

Electron exposes `app.getPath(name)` where `name` is a semantic key. The important ones:

| Key | What it resolves to (roughly) |
|-----|-------------------------------|
| `userData` | Per-user, per-app data directory. Write config files and local databases here. |
| `documents` | The user's Documents folder. |
| `downloads` | The user's Downloads folder. |
| `desktop` | The Desktop. |
| `temp` | OS temporary directory. |
| `exe` | The path to the running executable. |
| `logs` | A logs subdirectory inside userData (since Electron 7). |

**Never hardcode paths.** `C:\Users\Alice\AppData\Roaming` is wrong on a machine where the user profile lives on a network share, on a non-English Windows, or on any non-Windows OS. `app.getPath('userData')` always returns the right location. Check the current Electron docs to confirm the exact resolution per platform for any key you rely on.

The `userData` directory is especially important. Its path is derived from `app.getName()`, which reads from your `package.json`. If you change your app's name after shipping, existing users' data will be in the old location. Ship the name you intend to keep.

### File I/O: fs/promises in Main, Results Over IPC

The renderer cannot use `fs` directly (and should not, even with `nodeIntegration: true` — that was rung 5). Main reads and writes files using Node's `fs/promises` module, then returns results over IPC channels established through the preload.

The important pattern is that `ipcMain.handle` is async, so you can `await` `fs.readFile` and `fs.writeFile` directly inside the handler. Errors bubble back to the renderer as rejected promises on the `invoke` side — wrap them in try/catch in both main and renderer.

Encoding matters. `fs.readFile(path, 'utf-8')` returns a string. Without the encoding argument it returns a `Buffer`. For text files you almost always want the string. For binary files (images, PDFs), keep the Buffer and convert or write it as-is.

### shell.openExternal and shell.openPath

`shell.openExternal(url)` hands a URL string to the OS's default handler. For `https://` URLs that means the default browser. For `mailto:` that means the default email client. For `file://` it opens in the default file viewer. **It is the correct way to open links in the user's browser from within your app.**

`shell.openPath(path)` opens a file or directory in whatever the OS considers appropriate — Finder on macOS, Explorer on Windows, Nautilus on GNOME, etc.

Both are powerful and both are dangerous. A renderer-controlled string that flows into `shell.openExternal` without validation is a one-line exploit: an attacker who can run JavaScript in the renderer can open `shell://` or `file://` URLs that exfiltrate data or run code. The fix is mandatory allowlist validation in main before every call. You will see the pattern in the workflow below.

### Custom Protocols (Deep Links)

Registering a custom scheme — for example `myapp://` — lets the OS route URLs with that prefix to your app. When a user clicks `myapp://open/document/42` in a browser, email client, or Slack message, the OS launches (or focuses) your app and passes the URL to it.

Protocol registration has two parts:

**Privileged scheme registration** (before `app` is ready):
```js
// In main.js, before app.whenReady()
protocol.registerSchemesAsPrivileged([
  { scheme: 'myapp', privileges: { standard: true, secure: true } }
]);
```

**Handler registration** (after `app` is ready):
```js
app.whenReady().then(() => {
  protocol.handle('myapp', (request) => {
    // Parse request.url, serve content or trigger app behavior
    const url = new URL(request.url);
    // return a Response object
  });
});
```

On macOS, deep links arrive via the `open-url` event on `app`. On Windows and Linux they arrive as command-line arguments — the URL is `process.argv[process.argv.length - 1]` when the app is launched cold. Both paths need handling.

### Single-Instance Locking

If the OS launches your app a second time to handle a deep link, you don't want two windows. `app.requestSingleInstanceLock()` returns `true` if this instance is the primary, `false` if another instance is already running. When it returns `false`, quit immediately. The primary instance receives the `second-instance` event with the command-line arguments from the attempted second launch — use those arguments to handle the deep link in the already-running window.

```js
const gotLock = app.requestSingleInstanceLock();
if (!gotLock) {
  app.quit();
} else {
  app.on('second-instance', (event, commandLine) => {
    // Focus existing window, handle commandLine for deep link
    if (mainWindow) {
      if (mainWindow.isMinimized()) mainWindow.restore();
      mainWindow.focus();
    }
    const url = commandLine.find(arg => arg.startsWith('myapp://'));
    if (url) handleDeepLink(url);
  });
}
```

---

## The Workflow (Copy This)

This workflow builds a complete open-edit-save flow from scratch. It assumes you have a working app from rungs 1–5: a main process, a preload script that exposes an `api` object via `contextBridge`, and a renderer that talks to main via `window.api`.

**1. Add IPC channels to the preload**

```js
// preload.js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('api', {
  // File operations
  openFile: () => ipcRenderer.invoke('dialog:openFile'),
  saveFile: (defaultPath, content) =>
    ipcRenderer.invoke('dialog:saveFile', defaultPath, content),
  readUserData: (filename) =>
    ipcRenderer.invoke('fs:readUserData', filename),
  writeUserData: (filename, content) =>
    ipcRenderer.invoke('fs:writeUserData', filename, content),

  // Shell
  openExternal: (url) => ipcRenderer.invoke('shell:openExternal', url),

  // Deep link notifications pushed from main
  onDeepLink: (callback) => {
    ipcRenderer.on('app:deepLink', (_event, url) => callback(url));
    return () => ipcRenderer.removeAllListeners('app:deepLink');
  },
});
```

Notice that `openExternal` goes through IPC rather than calling `shell` in the preload directly. This is deliberate: the URL is validated in main before any OS action is taken. Never call `shell.openExternal` from the preload.

**2. Set up single-instance lock and protocol registration in main (top of file, before app ready)**

```js
// main.js
const { app, BrowserWindow, ipcMain, dialog, shell, protocol } = require('electron');
const path = require('path');
const fs = require('fs/promises');

// Register the custom scheme BEFORE app is ready
protocol.registerSchemesAsPrivileged([
  { scheme: 'myapp', privileges: { standard: true, secure: true } },
]);

// Single-instance lock
const gotLock = app.requestSingleInstanceLock();
if (!gotLock) {
  app.quit();
}
```

**3. Create the window and register IPC handlers after app is ready**

```js
let mainWindow = null;

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 900,
    height: 640,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      sandbox: true,
      nodeIntegration: false,
    },
  });
  mainWindow.loadFile('index.html');
}

app.whenReady().then(() => {
  createWindow();

  // Register the protocol handler
  protocol.handle('myapp', (request) => {
    const url = new URL(request.url);
    // Example: myapp://open?path=foo becomes a navigate in the renderer
    mainWindow?.webContents.send('app:deepLink', url.toString());
    // Return a minimal OK response so the OS is satisfied
    return new Response('', { status: 200 });
  });
});

// On macOS, deep links arrive here
app.on('open-url', (event, url) => {
  event.preventDefault();
  mainWindow?.webContents.send('app:deepLink', url);
});

// Second-instance handler (Windows/Linux deep links via argv)
app.on('second-instance', (event, commandLine) => {
  if (mainWindow) {
    if (mainWindow.isMinimized()) mainWindow.restore();
    mainWindow.focus();
  }
  const deepLink = commandLine.find((arg) => arg.startsWith('myapp://'));
  if (deepLink) {
    mainWindow?.webContents.send('app:deepLink', deepLink);
  }
});
```

**4. Register the IPC handlers**

```js
// --- Dialog: Open File ---
ipcMain.handle('dialog:openFile', async () => {
  const result = await dialog.showOpenDialog(mainWindow, {
    properties: ['openFile'],
    filters: [
      { name: 'Text Files', extensions: ['txt', 'md'] },
      { name: 'All Files', extensions: ['*'] },
    ],
  });
  if (result.canceled || result.filePaths.length === 0) return null;

  const filePath = result.filePaths[0];
  const content = await fs.readFile(filePath, 'utf-8');
  return { filePath, content };
});

// --- Dialog: Save File ---
ipcMain.handle('dialog:saveFile', async (_event, defaultPath, content) => {
  // Validate inputs before touching the filesystem
  if (typeof content !== 'string') throw new Error('Invalid content');

  const result = await dialog.showSaveDialog(mainWindow, {
    defaultPath: defaultPath || app.getPath('documents'),
    filters: [{ name: 'Text Files', extensions: ['txt', 'md'] }],
  });
  if (result.canceled || !result.filePath) return { saved: false };

  await fs.writeFile(result.filePath, content, 'utf-8');
  return { saved: true, filePath: result.filePath };
});

// --- userData read/write ---
ipcMain.handle('fs:readUserData', async (_event, filename) => {
  // Validate: no path traversal
  if (!isValidFilename(filename)) throw new Error('Invalid filename');
  const fullPath = path.join(app.getPath('userData'), filename);
  try {
    return await fs.readFile(fullPath, 'utf-8');
  } catch (err) {
    if (err.code === 'ENOENT') return null; // File doesn't exist yet — that's fine
    throw err;
  }
});

ipcMain.handle('fs:writeUserData', async (_event, filename, content) => {
  if (!isValidFilename(filename)) throw new Error('Invalid filename');
  if (typeof content !== 'string') throw new Error('Invalid content');
  const fullPath = path.join(app.getPath('userData'), filename);
  // Ensure directory exists (it almost always does, but be safe)
  await fs.mkdir(path.dirname(fullPath), { recursive: true });
  await fs.writeFile(fullPath, content, 'utf-8');
  return true;
});

// --- Shell: openExternal with allowlist ---
const ALLOWED_PROTOCOLS = new Set(['https:', 'mailto:']);

ipcMain.handle('shell:openExternal', async (_event, url) => {
  let parsed;
  try {
    parsed = new URL(url);
  } catch {
    throw new Error('Invalid URL');
  }
  if (!ALLOWED_PROTOCOLS.has(parsed.protocol)) {
    throw new Error(`Protocol not allowed: ${parsed.protocol}`);
  }
  await shell.openExternal(url);
  return true;
});

// --- Helper ---
function isValidFilename(name) {
  // Allow simple filenames with extension; reject anything with path separators
  return typeof name === 'string' && /^[\w\-. ]+\.\w+$/.test(name);
}
```

**5. Wire up the renderer**

```js
// renderer.js
const editor = document.getElementById('editor');
const statusBar = document.getElementById('status');

document.getElementById('btn-open').addEventListener('click', async () => {
  const result = await window.api.openFile();
  if (result) {
    editor.value = result.content;
    statusBar.textContent = `Opened: ${result.filePath}`;
  }
});

document.getElementById('btn-save').addEventListener('click', async () => {
  const { saved, filePath } = await window.api.saveFile(null, editor.value);
  if (saved) statusBar.textContent = `Saved: ${filePath}`;
});

document.getElementById('btn-save-config').addEventListener('click', async () => {
  await window.api.writeUserData('notes.txt', editor.value);
  statusBar.textContent = 'Saved to app data';
});

document.getElementById('link-docs').addEventListener('click', async (e) => {
  e.preventDefault();
  await window.api.openExternal('https://www.electronjs.org/docs');
});

// Listen for deep links pushed from main
const removeLinkListener = window.api.onDeepLink((url) => {
  statusBar.textContent = `Deep link received: ${url}`;
  // Parse and act on the URL here
});
```

---

## Produce the Artifact

Below is the complete `main.js` that composes everything above. This is your reference implementation — copy it, strip the parts you don't need, and build from here.

```js
// main.js — Rung 6 reference implementation
'use strict';

const { app, BrowserWindow, ipcMain, dialog, shell, protocol } = require('electron');
const path = require('path');
const fs = require('fs/promises');

// ── 1. Custom protocol registration (must be before app ready) ───────────────
protocol.registerSchemesAsPrivileged([
  { scheme: 'myapp', privileges: { standard: true, secure: true } },
]);

// ── 2. Single-instance lock ──────────────────────────────────────────────────
const gotLock = app.requestSingleInstanceLock();
if (!gotLock) {
  app.quit();
}

// ── 3. Window ────────────────────────────────────────────────────────────────
let mainWindow = null;

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 900,
    height: 640,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      sandbox: true,
      nodeIntegration: false,
    },
  });
  mainWindow.loadFile('index.html');
}

// ── 4. Helpers ───────────────────────────────────────────────────────────────
function isValidFilename(name) {
  return typeof name === 'string' && /^[\w\-. ]+\.\w+$/.test(name);
}

const ALLOWED_PROTOCOLS = new Set(['https:', 'mailto:']);

// ── 5. IPC Handlers ──────────────────────────────────────────────────────────
function registerHandlers() {
  ipcMain.handle('dialog:openFile', async () => {
    const { canceled, filePaths } = await dialog.showOpenDialog(mainWindow, {
      properties: ['openFile'],
      filters: [
        { name: 'Text', extensions: ['txt', 'md'] },
        { name: 'All Files', extensions: ['*'] },
      ],
    });
    if (canceled || !filePaths.length) return null;
    const content = await fs.readFile(filePaths[0], 'utf-8');
    return { filePath: filePaths[0], content };
  });

  ipcMain.handle('dialog:saveFile', async (_e, defaultPath, content) => {
    if (typeof content !== 'string') throw new Error('Invalid content');
    const { canceled, filePath } = await dialog.showSaveDialog(mainWindow, {
      defaultPath: defaultPath || app.getPath('documents'),
      filters: [{ name: 'Text', extensions: ['txt', 'md'] }],
    });
    if (canceled || !filePath) return { saved: false };
    await fs.writeFile(filePath, content, 'utf-8');
    return { saved: true, filePath };
  });

  ipcMain.handle('fs:readUserData', async (_e, filename) => {
    if (!isValidFilename(filename)) throw new Error('Invalid filename');
    try {
      return await fs.readFile(path.join(app.getPath('userData'), filename), 'utf-8');
    } catch (err) {
      if (err.code === 'ENOENT') return null;
      throw err;
    }
  });

  ipcMain.handle('fs:writeUserData', async (_e, filename, content) => {
    if (!isValidFilename(filename)) throw new Error('Invalid filename');
    if (typeof content !== 'string') throw new Error('Invalid content');
    const dest = path.join(app.getPath('userData'), filename);
    await fs.mkdir(path.dirname(dest), { recursive: true });
    await fs.writeFile(dest, content, 'utf-8');
    return true;
  });

  ipcMain.handle('shell:openExternal', async (_e, url) => {
    let parsed;
    try { parsed = new URL(url); } catch { throw new Error('Invalid URL'); }
    if (!ALLOWED_PROTOCOLS.has(parsed.protocol)) {
      throw new Error(`Blocked protocol: ${parsed.protocol}`);
    }
    await shell.openExternal(url);
    return true;
  });
}

// ── 6. App lifecycle ─────────────────────────────────────────────────────────
app.whenReady().then(() => {
  registerHandlers();
  createWindow();

  protocol.handle('myapp', (request) => {
    mainWindow?.webContents.send('app:deepLink', request.url);
    return new Response('', { status: 200 });
  });
});

app.on('open-url', (event, url) => {
  event.preventDefault();
  mainWindow?.webContents.send('app:deepLink', url);
});

app.on('second-instance', (_event, commandLine) => {
  if (mainWindow) {
    if (mainWindow.isMinimized()) mainWindow.restore();
    mainWindow.focus();
  }
  const deepLink = commandLine.find((a) => a.startsWith('myapp://'));
  if (deepLink) mainWindow?.webContents.send('app:deepLink', deepLink);
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) createWindow();
});
```

---

## Pitfalls

### 1. Calling dialog or shell from the renderer

**Mistake:** Importing `electron` in the renderer or preload and calling `dialog.showOpenDialog` or `shell.openExternal` directly.

**Fix:** These APIs only work in the main process. The renderer has no access to them even if it tries to import them — `require('electron')` in a sandboxed renderer returns an empty object. Always route through IPC. If you are confused about where something runs, re-read rung 2.

---

### 2. Forgetting to validate IPC arguments before filesystem access

**Mistake:**
```js
ipcMain.handle('fs:write', async (_e, filename, content) => {
  await fs.writeFile(filename, content); // filename is 100% renderer-controlled!
});
```

**Fix:** Always validate. A renderer-supplied filename of `../../.ssh/authorized_keys` would write to the user's SSH authorized keys. Use `isValidFilename` (or your own equivalently strict check) and resolve the path relative to a fixed root like `app.getPath('userData')`. Never trust renderer-supplied absolute paths for writes.

---

### 3. Passing a BrowserWindow that might be null to dialog

**Mistake:**
```js
dialog.showOpenDialog(mainWindow, options); // mainWindow could be null on macOS after all windows close
```

**Fix:** Guard before calling:
```js
const win = BrowserWindow.getFocusedWindow() || mainWindow;
dialog.showOpenDialog(win ?? null, options);
```
On macOS, `app` stays alive after all windows close. Your IPC handler might be invoked when no window exists. A null window means a floating dialog — usually acceptable, but be aware of it.

---

### 4. Using shell.openExternal without protocol validation

**Mistake:**
```js
ipcMain.handle('shell:openExternal', async (_e, url) => {
  await shell.openExternal(url); // opens whatever the renderer asks, including file:// and shell://
});
```

**Fix:** Parse the URL and validate the protocol against an allowlist before calling `openExternal`. This is not paranoia — any XSS in the renderer, any injected content, any compromised dependency that reaches this handler can exploit an unvalidated `openExternal`. The allowlist should contain only the protocols your app legitimately needs, typically just `https:` and maybe `mailto:`.

---

### 5. Hardcoding paths

**Mistake:**
```js
const configPath = path.join(os.homedir(), '.config', 'myapp', 'settings.json');
```

**Fix:** Use `app.getPath('userData')`. This is portable across Windows, macOS, and Linux, respects the XDG base directory specification on Linux, and places files where the OS expects per-user app data to live. The path above breaks on Windows (different conventions), might break on systems where `XDG_CONFIG_HOME` is customized, and can cause confusion with system administrators.

---

### 6. Skipping single-instance lock when using custom protocols

**Mistake:** Registering a custom protocol but forgetting `app.requestSingleInstanceLock()`. On Windows/Linux, the OS launches a new app instance to handle the deep link. Without the lock, the user ends up with two windows; both handle the link; neither focuses correctly.

**Fix:** Always pair custom protocol registration with single-instance locking. They are a mandatory pair on Windows and Linux. On macOS, the `open-url` event fires on the existing instance automatically, but the lock is still good practice for the general case.

---

### 7. Registering the protocol handler before app is ready (wrong API)

Electron has two different protocol APIs and they are not interchangeable:

- `protocol.registerSchemesAsPrivileged` must be called **before** `app.whenReady()`. It registers the scheme with Chromium at startup.
- `protocol.handle` (or `protocol.registerFileProtocol` in older versions) must be called **after** `app.whenReady()`. It registers the Node-side handler.

**Mistake:** Calling `protocol.handle` at the top level, before app is ready. You will get a runtime error.

**Fix:** Follow the pattern in the workflow: `registerSchemesAsPrivileged` at module scope, `protocol.handle` inside the `whenReady` callback.

---

### 8. Assuming file read/write errors are always ENOENT

**Mistake:** Catching all filesystem errors as "file not found":
```js
} catch (err) {
  return null; // swallows permission errors, disk full, etc.
}
```

**Fix:** Distinguish error codes. `ENOENT` (no such file) is expected and often fine — return null or a default. `EACCES` (permission denied) and `ENOSPC` (disk full) should surface to the user. Other errors should be logged and re-thrown. At minimum:
```js
} catch (err) {
  if (err.code === 'ENOENT') return null;
  throw err; // let the IPC reject propagate to the renderer
}
```

---

### 9. Cross-platform path separator assumptions

**Mistake:**
```js
const parts = filePath.split('/'); // breaks on Windows
```

**Fix:** Always use `path.join`, `path.dirname`, `path.basename`, `path.extname`, and related utilities from Node's `path` module. Never split or join paths with string operations. On Windows, `path.sep` is `\`; on POSIX it is `/`. `path.join` handles both.

---

### 10. Writing to app.getPath('userData') without ensuring the directory exists

**Mistake:** Calling `fs.writeFile` to a path inside `userData` that includes a subdirectory you created conceptually but never actually made. The write fails with `ENOENT` even though you specified `getPath('userData')`.

**Fix:** Call `fs.mkdir(path.dirname(dest), { recursive: true })` before writing. `recursive: true` is idempotent — it succeeds whether or not the directory already exists.

---

## Terms Used

**`dialog.showOpenDialog(window, options)`**
An async Electron API that invokes the OS's native file-open picker and returns a promise resolving to `{ canceled, filePaths }`.

**`dialog.showSaveDialog(window, options)`**
Invokes the native file-save picker. Returns `{ canceled, filePath }`.

**`app.getPath(name)`**
Returns the platform-appropriate absolute path for a semantic location (`userData`, `documents`, `temp`, etc.). The only correct way to locate OS-standard directories in Electron.

**`userData`**
The per-user, per-application data directory. The safe place to write config files, local databases, and cached state. Its path includes the app name.

**`shell.openExternal(url)`**
Passes a URL to the OS's default handler. For `https://` URLs, opens the default browser. Must be called from main with validated input.

**`shell.openPath(filePath)`**
Opens a file or directory in the OS's default application (Finder, Explorer, etc.).

**`protocol.registerSchemesAsPrivileged(schemes)`**
Called before `app` is ready. Registers custom URI schemes with Chromium's internal security model so they are treated as secure standard schemes.

**`protocol.handle(scheme, handler)`**
Called after `app` is ready. Registers a Node-side handler function for a custom URI scheme. The handler receives a `Request` object and must return a `Response`.

**`app.requestSingleInstanceLock()`**
Returns `true` if this is the first instance of the app. If another instance is already running, returns `false` and that other instance receives the `second-instance` event. The correct response to `false` is `app.quit()`.

**`second-instance` event**
Fired on the primary app instance when a second launch is attempted. The event receives the command-line arguments of the attempted second instance — used to handle deep links passed via argv on Windows/Linux.

**`open-url` event (macOS)**
Fired on the app when the OS routes a custom-protocol URL to it. The URL is the first argument. Must call `event.preventDefault()` to consume it.

**Path traversal**
An attack where a renderer-supplied filename like `../../etc/passwd` escapes the intended directory. Prevented by validating filenames before joining them to a base path.

**Protocol allowlist**
A set of allowed URI schemes (e.g., `https:`, `mailto:`) used to validate URLs before passing them to `shell.openExternal`. Blocks attempts to open `file://`, `shell://`, or other dangerous schemes.

**`ENOENT`**
Node.js filesystem error code meaning "no such file or directory." The only filesystem error that should routinely be swallowed and converted to a null/default-value response.

**`fs/promises`**
Node's built-in promise-based filesystem module. The modern replacement for callback-style `fs`. Imported as `const fs = require('fs/promises')` or `import fs from 'fs/promises'`.

---

## Going Deeper

This lesson gave you the OS primitives that make desktop apps feel real. The next layer is native *UI*: application menus, context menus, system tray icons, and desktop notifications. Those surfaces also live in main and are triggered via IPC from the renderer — the same architecture you practiced here, applied to native chrome instead of native file operations.

**Rung 7 preview:** You will build a real application menu (with platform-aware roles like `quit` and `hide`), a tray icon that persists when the window is closed, and a right-click context menu triggered from the renderer. The payoff is an app that feels genuinely native on each platform rather than like a web page in a frame.

Before moving on, verify the following:

- [ ] Opening a file via `dialog.showOpenDialog` works and displays content in the renderer.
- [ ] Saving a file via `dialog.showSaveDialog` writes to disk and confirms the path back.
- [ ] Writing and reading via `fs:readUserData` / `fs:writeUserData` lands in `app.getPath('userData')`.
- [ ] Clicking a link triggers `shell:openExternal` in main, which opens the browser.
- [ ] A non-`https:` URL is rejected by the allowlist with a thrown error.
- [ ] Launching the app a second time (while it's already running) does not open a second window.
- [ ] On macOS, a `myapp://` URL clicked in Safari focuses the existing window.
