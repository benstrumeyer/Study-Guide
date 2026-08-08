# The Security Baseline: contextIsolation, Sandbox, nodeIntegration, and CSP
> **Lock the doors before you open them**: every production Electron app must hold a specific security posture by default — learn not just which switches to flip, but what attack each one stops.

**Tier:** Intermediate  ·  **Lesson handle:** Audit and harden the app from rungs 1–4: enforce contextIsolation/sandbox/no-nodeIntegration, add a restrictive CSP, block unexpected navigation and new-window requests, and add input validation to every ipcMain.handle so untrusted renderer input can't drive privileged actions.

---

## Intuition

Picture a bank branch. The teller's window is a small slot of bulletproof glass — you can slide documents back and forth, but you cannot reach through it, and the teller cannot hand you the vault keys. The branch itself is a locked building: visitors can only enter through the front door, not through the fire exit or a window they pried open.

That is exactly what a secure Electron app looks like:

- **The vault** = the main process, where Node.js runs and your OS privileges live.
- **The bulletproof window** = the preload script / contextBridge API (rung 3).
- **The visitor lobby** = the renderer, running your web UI in a Chromium sandbox.
- **The fire exit** = `nodeIntegration: true` — a door you must keep bolted.
- **The broken window** = an insecure `Content-Security-Policy`, letting attackers inject scripts through XSS.

When you first scaffold an Electron app the defaults are not always safe. In older versions `nodeIntegration` was on by default. In current Electron `contextIsolation` defaults to on and `nodeIntegration` defaults to off, but you need to **verify** your `WebPreferences` explicitly — relying on defaults is fragile. This lesson is about making every security property an *intentional decision* that survives a code review.

Why does this matter more in Electron than in a normal web app? Because your renderer is a browser tab with Node.js one careless flag away. If an attacker exploits an XSS vulnerability in your renderer and `nodeIntegration` is true, they have a shell on the user's machine — `require('child_process').exec('rm -rf ~')`. The blast radius of a renderer compromise is the entire OS user account.

---

## What's actually happening

### contextIsolation

When `contextIsolation: true` (the default in modern Electron), the preload script and the web page run in **separate JavaScript worlds** inside the same Chromium renderer process. They share the same DOM, but their JavaScript heaps are completely isolated — the page cannot reach into the preload's scope, and the preload cannot accidentally pollute the page's globals.

Under the hood Electron uses Chromium's "isolated world" mechanism (the same one Chrome extensions use). Each world has its own copy of JavaScript built-ins (`Object`, `Array`, `Promise`, etc.). When your preload does:

```js
contextBridge.exposeInMainWorld('api', { ping: () => ipcRenderer.invoke('ping') });
```

Electron creates a **proxy clone** of the `{ ping }` object that crosses the world boundary. The page receives a proxy — not the real object — so it cannot walk prototype chains back into the preload's Node-capable world.

**What does contextIsolation prevent?**  
Without it, a clever XSS payload could do something like `Object.prototype.toString = () => require('fs').readFileSync('/etc/passwd')` and corrupt built-ins that the preload uses. With it, that attack is defeated because the page and preload have entirely separate `Object` prototypes.

### nodeIntegration

When `nodeIntegration: false` (the default), `require`, `process`, and `__dirname` are not available inside the renderer's main world. The renderer is just a browser. Period.

When `nodeIntegration: true`, the renderer's main world *is* a Node.js environment. Any script that runs in the renderer — including third-party libraries you loaded, and any XSS — has full Node.js access. This is the single most dangerous flag in Electron.

**Rule:** `nodeIntegration` must be `false`. If you need Node access in the renderer, that is what the preload + contextBridge is for.

### sandbox

Chromium's renderer process sandbox is a powerful OS-level constraint: it uses OS primitives (seccomp-BPF on Linux, a Job Object on Windows, sandbox on macOS) to prevent the renderer process from making most system calls directly — even if the JavaScript inside it asks. File I/O, network sockets, spawning processes — all blocked at the OS level.

In Electron, `sandbox: true` on a `BrowserWindow` ensures the renderer process is fully sandboxed. In recent Electron versions this is the default for most situations, but explicit opt-in is still the right practice. When the sandbox is on, the preload script also runs sandboxed — which means the preload itself cannot call `require('fs')` directly. Instead, it uses Electron's sandboxed preload APIs (`ipcRenderer`, `contextBridge`) which are safe cross-process thin wrappers.

**A common stumbling block:** developers who upgrade from older Electron or who set `sandbox: false` to use Node in the preload are trading real OS-level protection for convenience. The correct fix is to move the Node work into the main process and expose it through a narrow IPC handler.

### Content Security Policy (CSP)

CSP is an HTTP response header (or `<meta>` tag) that tells Chromium which sources are allowed to load scripts, styles, images, and other resources. It is the web's primary defense against cross-site scripting.

In an Electron app, you control both the "server" and the page, so you can set an extremely restrictive policy — far tighter than a public website can afford. A strict baseline for a local-file Electron app looks like:

```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'
```

Key directives:
- `default-src 'self'` — only load resources from the same origin (your app bundle) unless a more specific directive overrides.
- `script-src 'self'` — no inline scripts, no eval, no CDN scripts. Only bundled JS files.
- `object-src 'none'` — blocks Flash and other plugins entirely.
- `base-uri 'self'` — prevents an injected `<base>` tag from redirecting all relative URLs.

You set this in the main process via a `session.defaultSession.webRequest.onHeadersReceived` hook or (for `file://` apps) directly as a `<meta>` tag in your HTML. The `<meta>` approach is simpler but covers only document-level requests; the `onHeadersReceived` hook is more complete.

### Restricting navigation (will-navigate, setWindowOpenHandler)

A compromised renderer might try to navigate itself to `file:///etc/passwd` or to a phishing page that looks like your app. Two interception points stop this:

1. **`webContents.on('will-navigate', ...)`** — fires before the renderer navigates to any new URL. You can inspect the URL and call `event.preventDefault()` if it's not on your allowlist.

2. **`webContents.setWindowOpenHandler(...)`** — fires when the renderer tries to open a new window (via `window.open()`, a link with `target="_blank"`, etc.). You return `{ action: 'deny' }` by default and only allow specific cases.

Without these guards, an XSS payload could open a `file://` URL in a new window and read the user's filesystem through the renderer — even with `nodeIntegration` off — because `file://` pages load without any of the same-origin restrictions that apply to `https://` pages.

### IPC input validation

Every `ipcMain.handle('channel', async (event, ...args) => { ... })` must treat `args` as hostile. The renderer — and therefore the IPC payload — is untrusted. Attackers can:

- Pass a path like `../../etc/passwd` to a handler that reads files.
- Pass `{ __proto__: { isAdmin: true } }` to exploit prototype pollution in your handler.
- Send a command string that a naive handler passes directly to `exec()`.

The fix is simple: validate before you act. Check types, enforce a whitelist of allowed values, and never pass renderer-supplied strings directly to shell commands or filesystem paths without sanitization.

```mermaid
flowchart TD
  A["ipcMain.handle receives filePath"] --> B{"typeof filePath === 'string'?"}
  B -->|No| C[throw invalid argument error]
  B -->|Yes| D["path.resolve against allowed directory"]
  D --> E{"Resolved path starts with allowed dir + sep?"}
  E -->|No| F[throw path traversal blocked error]
  E -->|Yes| G[fs.promises.readFile and return]
```

*Every renderer-supplied path takes this gate before it ever reaches the filesystem.*

---

## The workflow (copy this)

This workflow assumes you have the app from rungs 1–4 and want to harden it. Work through each step in order.

**1. Audit your BrowserWindow constructor.**

Open every place you call `new BrowserWindow(...)` and inspect the `webPreferences` object. Write down the current value of `contextIsolation`, `nodeIntegration`, `sandbox`, and `preload`. If any are missing, the current Electron default applies — look up the default for your Electron version, do not assume.

**2. Enforce the three flags explicitly.**

```js
// main.js
const win = new BrowserWindow({
  width: 900,
  height: 600,
  webPreferences: {
    preload: path.join(__dirname, 'preload.js'),
    contextIsolation: true,   // JS worlds are isolated — page cannot reach preload scope
    nodeIntegration: false,   // no Node.js in the renderer's main world
    sandbox: true,            // OS-level sandbox on the renderer process
  },
});
```

**3. Verify contextBridge is your only bridge.**

Search your preload for any direct assignment to `window.*` outside of `contextBridge.exposeInMainWorld`. If you find any, migrate them into the bridge. Direct `window.myFunc = ...` assignments bypass isolation.

**4. Add a Content Security Policy via onHeadersReceived.**

```js
// main.js — after app.whenReady()
const { session } = require('electron');

session.defaultSession.webRequest.onHeadersReceived((details, callback) => {
  callback({
    responseHeaders: {
      ...details.responseHeaders,
      'Content-Security-Policy': [
        "default-src 'self'; " +
        "script-src 'self'; " +
        "style-src 'self' 'unsafe-inline'; " +
        "img-src 'self' data:; " +
        "connect-src 'self'; " +
        "object-src 'none'; " +
        "base-uri 'self'; " +
        "form-action 'self'"
      ],
    },
  });
});
```

If your renderer loads nothing external (typical for bundled apps), this policy is safe to use as-is. If you load fonts from Google Fonts or images from your own API, add those origins to the relevant directive — but be specific, not `*`.

**5. Block unexpected navigation.**

```js
// main.js — after creating win
const ALLOWED_ORIGINS = new Set(['file://', 'app://']);

win.webContents.on('will-navigate', (event, navigationUrl) => {
  const parsed = new URL(navigationUrl);
  const isAllowed = ALLOWED_ORIGINS.has(parsed.origin) ||
                    navigationUrl.startsWith('file://');
  if (!isAllowed) {
    event.preventDefault();
    console.warn('[security] blocked navigation to', navigationUrl);
  }
});
```

Adapt `ALLOWED_ORIGINS` to match how your app loads content. An app using a `file://` protocol for its pages blocks everything else; an app using a custom `app://` protocol blocks all `https://` navigations.

**6. Block unexpected new windows.**

```js
// main.js
win.webContents.setWindowOpenHandler(({ url }) => {
  // Allow nothing by default. Open external links in the system browser if needed:
  if (url.startsWith('https://') || url.startsWith('http://')) {
    shell.openExternal(url); // opens in OS default browser — safe
  }
  return { action: 'deny' }; // never open a new Electron window
});
```

**7. Validate every IPC handler input.**

Review each `ipcMain.handle` you wrote in rung 4. For each one:

- Define the expected type and shape of each argument.
- Reject anything that doesn't match.
- Never pass string arguments directly to shell commands or `fs` calls without sanitization.

```js
// main.js
ipcMain.handle('read-file', async (event, filePath) => {
  // Step 1: type check
  if (typeof filePath !== 'string') {
    throw new Error('filePath must be a string');
  }

  // Step 2: normalize and check it stays inside the allowed directory
  const allowedDir = path.join(app.getPath('userData'), 'documents');
  const resolved = path.resolve(allowedDir, filePath);
  if (!resolved.startsWith(allowedDir + path.sep)) {
    throw new Error('path traversal attempt blocked');
  }

  // Step 3: read only now
  return fs.promises.readFile(resolved, 'utf8');
});
```

**8. Test your hardening.**

Open DevTools in the renderer (Ctrl+Shift+I / Cmd+Option+I). In the console:

- Try `window.require` — should be `undefined`.
- Try `window.process` — should be `undefined` (or a stripped, safe subset if Electron exposes `process.platform` for you).
- Try `window.api` — should show only the functions you explicitly bridged.
- Trigger the CSP by typing `eval('1+1')` — should throw a CSP violation.
- Try a navigation: `location.href = 'https://evil.com'` — should be blocked.

---

## Produce the artifact

Below is a complete, hardened `main.js` skeleton that replaces whatever you had from rungs 1–4. Drop it in, then layer your IPC handlers back on top.

```js
// main.js — hardened baseline
const { app, BrowserWindow, ipcMain, shell, session } = require('electron');
const path = require('path');
const fs = require('fs');

// ─── Security: set CSP before any window loads ────────────────────────────────
function applyCSP() {
  session.defaultSession.webRequest.onHeadersReceived((details, callback) => {
    callback({
      responseHeaders: {
        ...details.responseHeaders,
        'Content-Security-Policy': [
          "default-src 'self'; " +
          "script-src 'self'; " +
          "style-src 'self' 'unsafe-inline'; " +
          "img-src 'self' data:; " +
          "connect-src 'self'; " +
          "object-src 'none'; " +
          "base-uri 'self'; " +
          "form-action 'self'"
        ],
      },
    });
  });
}

// ─── Window creation ──────────────────────────────────────────────────────────
function createWindow() {
  const win = new BrowserWindow({
    width: 900,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,   // isolated JS worlds — mandatory
      nodeIntegration: false,   // no Node in renderer main world — mandatory
      sandbox: true,            // OS-level sandbox — mandatory
    },
  });

  // ─── Block unexpected navigation ─────────────────────────────────────────
  win.webContents.on('will-navigate', (event, url) => {
    // Only allow navigating within our own file:// app
    const appRoot = new URL(win.webContents.getURL()).origin;
    if (!url.startsWith(appRoot) && !url.startsWith('file://')) {
      event.preventDefault();
      console.warn('[security] navigation blocked:', url);
    }
  });

  // ─── Block unexpected new windows ────────────────────────────────────────
  win.webContents.setWindowOpenHandler(({ url }) => {
    // Open external http(s) links in the system browser; deny everything else
    if (/^https?:\/\//.test(url)) {
      shell.openExternal(url);
    }
    return { action: 'deny' };
  });

  win.loadFile('index.html');
}

// ─── App lifecycle ────────────────────────────────────────────────────────────
app.whenReady().then(() => {
  applyCSP();
  createWindow();

  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) createWindow();
  });
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});

// ─── IPC handlers — validate every argument ───────────────────────────────────
const ALLOWED_READ_DIR = path.join(app.getPath('userData'), 'documents');

ipcMain.handle('read-user-file', async (_event, relativePath) => {
  // Type gate
  if (typeof relativePath !== 'string' || relativePath.length === 0) {
    throw new Error('invalid argument: relativePath must be a non-empty string');
  }

  // Path traversal guard
  const resolved = path.resolve(ALLOWED_READ_DIR, relativePath);
  if (!resolved.startsWith(ALLOWED_READ_DIR + path.sep)) {
    throw new Error('access denied: path outside allowed directory');
  }

  return fs.promises.readFile(resolved, 'utf8');
});

ipcMain.handle('get-app-version', async () => {
  // No renderer input — safe to return directly
  return app.getVersion();
});
```

And the matching preload:

```js
// preload.js — only what the renderer actually needs
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('api', {
  readUserFile: (relativePath) => ipcRenderer.invoke('read-user-file', relativePath),
  getAppVersion: () => ipcRenderer.invoke('get-app-version'),
});

// Nothing else. No ipcRenderer exposed directly. No require. No process.
```

---

## Pitfalls

### Pitfall 1: Setting webPreferences on some windows but not others

You hardened your main window but then created a secondary `BrowserWindow` (for a settings panel, or a print preview) and forgot to copy the `webPreferences` block.

**Fix:** Extract `webPreferences` into a shared constant or factory function:

```js
const SECURE_WEB_PREFS = (preloadFile) => ({
  preload: path.join(__dirname, preloadFile),
  contextIsolation: true,
  nodeIntegration: false,
  sandbox: true,
});

new BrowserWindow({ webPreferences: SECURE_WEB_PREFS('preload.js') });
new BrowserWindow({ webPreferences: SECURE_WEB_PREFS('settings-preload.js') });
```

### Pitfall 2: Using sandbox: false to get require() in the preload

Some tutorials show `sandbox: false` as a quick fix for using `require('fs')` or `require('path')` directly in the preload. This kills the OS-level sandbox protecting the renderer process.

**Fix:** Move all Node work into `ipcMain.handle` in the main process. The preload only passes the call through `ipcRenderer.invoke`. This is the entire point of the preload/IPC architecture from rungs 3 and 4.

### Pitfall 3: CSP written as a <meta> tag only

The `<meta http-equiv="Content-Security-Policy">` approach works for document-level requests but is **not enforced** for worker scripts, service workers, or some resource types in older Chromium versions.

**Fix:** Use `session.defaultSession.webRequest.onHeadersReceived` (as shown above) so the header is applied at the network layer and covers all request types.

### Pitfall 4: eval() in your own code breaking under CSP

You add `script-src 'self'` and suddenly your bundler's hot-reload, your template engine, or a third-party library stops working because they use `eval()` or `new Function()`.

**Fix:** In development you can temporarily allow `'unsafe-eval'` in `script-src`. But in production, audit the library — any library that requires `eval` to function is a red flag. Webpack can be configured with `devtool: false` (or a source map mode that avoids eval) to remove eval from your bundle.

### Pitfall 5: Forgetting will-navigate after loadURL

The `will-navigate` event fires for in-page navigations triggered by the renderer. But if you later call `win.loadURL(...)` from the main process, that goes through `did-navigate`, not `will-navigate`. Confusingly, `will-navigate` does *not* fire for `loadURL` calls from main — those are trusted calls you initiated. The event is specifically to intercept renderer-initiated navigations.

**Fix:** Understand the distinction: trust your own `loadURL` calls; distrust renderer-initiated navigation. Your `will-navigate` handler is still the right guard for renderer-originated navigation.

### Pitfall 6: Path traversal in IPC handlers

A handler that does `fs.readFile(path.join(baseDir, userInput))` looks safe, but `path.join('/safe/dir', '../../etc/passwd')` resolves to `/etc/passwd`.

**Fix:** Always `path.resolve()` the final path, then check that it `startsWith(baseDir + path.sep)`. The trailing `path.sep` is critical — without it, `/safe/dir-evil` would pass the `startsWith('/safe/dir')` check.

### Pitfall 7: Exposing ipcRenderer directly through contextBridge

Some code examples do this:

```js
// WRONG
contextBridge.exposeInMainWorld('ipc', ipcRenderer);
```

This gives the page direct access to *all* IPC channels, including ones you didn't intend to expose, and lets the page call `ipcRenderer.send` to any channel name it wants.

**Fix:** Expose only named functions that call specific channels, never the `ipcRenderer` object itself.

---

## Terms used

**contextIsolation** — A Chromium isolated-world mechanism that places the preload script and the page's JavaScript in separate heaps with separate built-in prototypes, preventing the page from reaching into the preload's Node-capable scope.

**nodeIntegration** — A `BrowserWindow` webPreference flag. When true, the renderer's main world is a full Node.js environment; when false (required baseline), it is a standard browser context.

**sandbox** — The OS-level process sandbox applied to the renderer process (seccomp-BPF, Windows Job Object, macOS sandbox). Prevents the renderer process from making privileged system calls even if its JavaScript is compromised.

**Content Security Policy (CSP)** — An HTTP header (or `<meta>` tag) that instructs the browser which sources are allowed to load scripts, styles, images, and other resources, and whether inline scripts and `eval` are permitted. The primary defense against XSS escalation.

**will-navigate** — A `webContents` event that fires when the renderer initiates a navigation to a new URL, giving the main process a chance to inspect and cancel it via `event.preventDefault()`.

**setWindowOpenHandler** — A `webContents` method that registers a callback to approve or deny renderer-initiated new window opens (via `window.open()` or `target="_blank"` links). Returns `{ action: 'allow' | 'deny' }`.

**path traversal** — An attack where a renderer-supplied path like `../../etc/passwd` is joined to a trusted base directory and the result escapes the intended directory. Prevented by resolving the full path and asserting it remains under the base directory.

**isolated world** — Chromium's internal mechanism for running multiple JavaScript contexts inside one renderer process that share a DOM but have completely separate JavaScript heaps and prototype chains.

**webRequest.onHeadersReceived** — An Electron `session` hook that intercepts HTTP response headers before they reach the renderer, used here to inject the CSP header for all responses (including `file://` responses).

**shell.openExternal** — An Electron API in the main process that opens a URL in the user's default system application (browser, mail client, etc.) — the safe way to handle external links without opening a new Electron window.

---

## Going deeper

**Electron's official security checklist** — The Electron documentation has a security checklist page that enumerates every known configuration risk. Cross-reference your app against it each time you bump your Electron version; the recommendations evolve as the framework and Chromium change.

**Chromium sandbox deep dive** — Understanding *exactly* what the OS sandbox does and does not prevent requires reading the Chromium sandbox documentation. In particular, understand that the sandbox blocks OS calls but not JavaScript-level attacks — which is why contextIsolation and nodeIntegration are still necessary even with the sandbox on.

**CSP Level 3 — nonces and hashes** — If your app uses inline scripts that you cannot eliminate (for example, a small inline bootstrap), CSP nonces (a random per-load token) or hashes (a SHA-256 of the script content) let you allow specific inline scripts without the blanket `'unsafe-inline'`. This is more advanced but eliminates the last loophole in `style-src`.

**Prototype pollution defense** — The `path traversal` pitfall is one form of input attack. Another is prototype pollution via deeply nested object arguments passed over IPC. Research `Object.freeze`, JSON schema validation (via libraries like `ajv`), and structured cloning behavior in IPC to understand how to close that gap.

**Bridge to rung 6:** Now that the security posture is locked in, you can safely do the *interesting* OS work — opening files, showing dialogs, and launching shell operations — knowing that every IPC handler is validated, every new-window attempt is intercepted, and a compromised renderer cannot escalate to the main process. Rung 6 covers the filesystem and OS integration APIs that make Electron feel like a real desktop app rather than a browser tab.
