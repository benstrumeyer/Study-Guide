# IPC in Practice: invoke/handle, send/on, and Push from Main
> **The wire between worlds**: Three IPC patterns cover every interaction — pick the right one and your bridge stays narrow, typed, and honest.

**Tier:** Novice  ·  **Lesson handle:** Implement a round-trip feature end to end: renderer calls `window.api.doThing(args)` → preload → `ipcRenderer.invoke` → `ipcMain.handle` returns a result; plus one main-initiated push event the renderer subscribes to — with errors surfaced cleanly on both paths.

---

## Intuition

Picture a drive-through window at a fast-food restaurant.

You (the renderer) pull up and speak your order into the intercom. The kitchen (main process) hears it, prepares the food, and hands it back through the window. That exchange — you ask, they answer — is `ipcRenderer.invoke` paired with `ipcMain.handle`. It is a **request/response** loop. You wait. You get a result. You move on.

Now imagine the restaurant has a loudspeaker that blasts "Order 42 is ready!" to the whole parking lot. Nobody asked for the announcement; the kitchen decided to push it out. That is `webContents.send` — **main pushing to the renderer** without the renderer asking first. Progress updates, download completions, background sync results — anything the main process discovers on its own — come through this channel.

Finally, imagine you shout your order and drive away before the food is ready. You are not waiting at the window. That is `ipcRenderer.send` paired with `ipcMain.on` — **fire-and-forget**. Useful when you genuinely do not need to know if the thing worked.

Three patterns. Three different shapes of conversation. The single most important skill in Electron IPC is recognising which shape fits the interaction you are building, then using *only* that shape — not reaching for the most powerful one by default.

---

## What's Actually Happening

### The channel system

Electron IPC is built on named string channels. Every message travels on a channel. Both sides must agree on the channel name — it is the contract identifier. There is no type enforcement at runtime; the channel name is the only thing that routes the message to the right handler. This is why naming discipline matters: sloppy channel names produce spaghetti that is nearly impossible to audit.

### Pattern 1 — Request/response: `ipcRenderer.invoke` / `ipcMain.handle`

When the renderer calls `ipcRenderer.invoke('channel-name', ...args)`, Electron sends a message to the main process and returns a **Promise**. The main process must have registered a handler with `ipcMain.handle('channel-name', async (event, ...args) => { ... })`. Whatever the handler returns (or resolves to) is serialised, sent back, and becomes the resolved value of the renderer's Promise.

If the handler throws — or returns a rejected Promise — Electron serialises the error and the renderer's Promise rejects with it. This round-trip error propagation is the most important reason to prefer `invoke/handle` over `send/on` for anything that can fail.

Under the hood, Electron assigns an internal reply channel for each invocation so responses cannot be confused across concurrent calls. You do not manage this yourself; it is automatic. The practical implication is that `invoke/handle` is safe to call concurrently — each in-flight call gets its own reply envelope.

One handler per channel is enforced: calling `ipcMain.handle` twice for the same channel name throws. If you need to replace a handler (for testing, say), call `ipcMain.removeHandler('channel-name')` first.

### Pattern 2 — Fire-and-forget: `ipcRenderer.send` / `ipcMain.on`

`ipcRenderer.send('channel-name', ...args)` sends a message to the main process and returns `undefined`. There is no Promise. There is no reply. The main process registers `ipcMain.on('channel-name', (event, ...args) => { ... })` and handles it whenever it arrives.

This is the right pattern for things like "log this event", "user changed a preference", or "start this background task and I'll hear about progress separately." If you find yourself wanting to reply to a `send`, switch to `invoke/handle` — you are reinventing the wheel.

`ipcMain.on` registers a persistent listener. If you call it multiple times for the same channel, you get multiple listeners — a common source of duplicate handler bugs. Use `ipcMain.once` when you only want to hear the message one time.

### Pattern 3 — Server push: `webContents.send`

The main process can push a message to a renderer at any time by calling `win.webContents.send('channel-name', ...payload)`, where `win` is a `BrowserWindow` reference. The renderer listens with `ipcRenderer.on('channel-name', (event, ...payload) => { ... })`.

This is the only direction that originates in main. The renderer cannot initiate a push — it can only ask (invoke/send) or listen. Push is the right tool for: download progress, background sync events, OS-level notifications (battery, network), or any state change that happens in main and must be reflected in the UI.

Because the renderer is listening with `ipcRenderer.on`, cleanup matters. If a component mounts, registers a listener, and unmounts without removing it, each remount adds another listener — memory leaks and ghost callbacks result. Always return a cleanup function from your effect, or call `ipcRenderer.removeListener` explicitly.

```mermaid
sequenceDiagram
  participant R as Renderer
  participant M as Main

  R->>M: invoke do-thing
  M-->>R: resolve with result

  R->>M: send log-event
  Note right of M: no reply sent back

  M->>R: push sync-update via webContents.send
```

*The three shapes of conversation — ask-and-wait, tell-and-forget, and unsolicited push — side by side.*

### The preload contract

As established in rung 3, you never expose `ipcRenderer` itself to the renderer page. You wrap each channel in a named function in the preload script and expose only that function through `contextBridge`. This is important here because it means:

1. The renderer cannot invent new channel names at runtime — it can only call the functions you explicitly exposed.
2. Every IPC call is documented in one place (the preload's `contextBridge.exposeInMainWorld` call).
3. You can validate and sanitise arguments in the preload before they ever leave the renderer world.

The shape of a healthy preload for this lesson looks like:

```js
contextBridge.exposeInMainWorld('api', {
  doThing:      (args)    => ipcRenderer.invoke('do-thing', args),
  logEvent:     (name)    => ipcRenderer.send('log-event', name),
  onSyncUpdate: (handler) => {
    ipcRenderer.on('sync-update', (_event, data) => handler(data));
  },
});
```

That is the entire public surface area. The renderer sees `window.api` and nothing else.

### Serialisation and the structured clone algorithm

IPC payloads are serialised using the structured clone algorithm — the same one used by `postMessage` and `IndexedDB`. This means:

- Primitives, plain objects, arrays, `Date`, `Map`, `Set`, `ArrayBuffer` — all fine.
- Functions, DOM nodes, class instances with prototype methods — **not cloneable**. They arrive as plain objects stripped of their prototype chain.
- `Error` objects serialise partially: `message` survives, but custom properties may not. This affects error propagation; see Pitfalls.

The practical rule: design IPC payloads as **plain data**. If you need to pass a rich object, serialise it to JSON-compatible structure first.

---

## The Workflow (copy this)

Follow this sequence every time you add a new IPC channel to an Electron app.

**1. Name the channel.**
Use a consistent naming convention. A good format is `noun:verb` or `domain/verb` — for example `file:read`, `window/minimize`, `sync:status-update`. Whatever you choose, be consistent across the whole app. Write it down in a constants file so both main and preload import the same string literal.

```js
// src/ipc-channels.js  (imported by both main and preload)
export const IPC = {
  DO_THING:        'file:do-thing',
  LOG_EVENT:       'app:log-event',
  SYNC_UPDATE:     'sync:status-update',
};
```

**2. Register the handler in main.**
For `invoke/handle`, register inside `app.whenReady()` so the app is in a stable state. For `send/on`, same rule.

```js
// main.js
import { ipcMain } from 'electron';
import { IPC } from './ipc-channels.js';

app.whenReady().then(() => {
  ipcMain.handle(IPC.DO_THING, async (event, args) => {
    // validate args here
    // do the work
    return result;
  });

  ipcMain.on(IPC.LOG_EVENT, (event, name) => {
    console.log('[log]', name);
  });
});
```

**3. Wrap the channel in the preload.**
One function per channel. No naked `ipcRenderer` calls in the renderer.

```js
// preload.js
import { contextBridge, ipcRenderer } from 'electron';
import { IPC } from './ipc-channels.js';

contextBridge.exposeInMainWorld('api', {
  doThing:      (args)    => ipcRenderer.invoke(IPC.DO_THING, args),
  logEvent:     (name)    => ipcRenderer.send(IPC.LOG_EVENT, name),
  onSyncUpdate: (handler) => {
    const listener = (_event, data) => handler(data);
    ipcRenderer.on(IPC.SYNC_UPDATE, listener);
    // Return a cleanup function
    return () => ipcRenderer.removeListener(IPC.SYNC_UPDATE, listener);
  },
});
```

**4. Call the API from renderer code.**
The renderer only ever touches `window.api`. It never imports from `electron`.

```js
// renderer.js
async function runThing() {
  try {
    const result = await window.api.doThing({ foo: 'bar' });
    console.log('got result:', result);
  } catch (err) {
    console.error('doThing failed:', err.message);
  }
}

// Subscribe to push events
const unsubscribe = window.api.onSyncUpdate((data) => {
  console.log('sync update:', data);
});

// Clean up when done (e.g. component unmount)
// unsubscribe();
```

**5. Push from main when needed.**
Store the `BrowserWindow` reference where the push originates, then call `webContents.send`.

```js
// main.js
let mainWindow;

app.whenReady().then(() => {
  mainWindow = new BrowserWindow({ /* ... */ });

  // Example: push a sync update every 5 seconds
  setInterval(() => {
    if (mainWindow && !mainWindow.isDestroyed()) {
      mainWindow.webContents.send(IPC.SYNC_UPDATE, {
        status: 'ok',
        timestamp: Date.now(),
      });
    }
  }, 5000);
});
```

**6. Verify the round-trip.**
Open DevTools in the renderer, run your function, confirm the result. If anything is undefined, the most common causes are: channel name mismatch, handler not registered yet (race with `whenReady`), or payload not serialisable.

---

## Produce the Artifact

Below is a complete, minimal Electron app that demonstrates all three patterns. It is intentionally small — every line is load-bearing. Read it top to bottom before building anything on top of it.

### File layout

```
my-app/
  package.json
  src/
    ipc-channels.js
    main.js
    preload.js
    renderer.js
    index.html
```

### `src/ipc-channels.js`

```js
// Single source of truth for all channel names.
// Both main and preload import from here — no magic strings.
export const IPC = {
  READ_APP_VERSION: 'app:read-version',   // invoke/handle
  LOG_UI_EVENT:     'app:log-ui-event',   // send/on
  TICK:             'app:tick',           // push from main
};
```

### `src/main.js`

```js
import { app, BrowserWindow, ipcMain } from 'electron';
import { fileURLToPath } from 'url';
import path from 'path';
import { IPC } from './ipc-channels.js';

const __dirname = path.dirname(fileURLToPath(import.meta.url));

let mainWindow;

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      nodeIntegration: false,
      sandbox: true,
    },
  });

  mainWindow.loadFile(path.join(__dirname, 'index.html'));
}

app.whenReady().then(() => {
  // Pattern 1: request/response
  ipcMain.handle(IPC.READ_APP_VERSION, async (_event) => {
    // In a real app you might read from package.json or a build artifact.
    // Errors thrown here propagate as rejections to the renderer's invoke call.
    return { version: app.getVersion(), platform: process.platform };
  });

  // Pattern 2: fire-and-forget
  ipcMain.on(IPC.LOG_UI_EVENT, (_event, name) => {
    // No reply — we just record it.
    console.log(`[ui-event] ${name} at ${new Date().toISOString()}`);
  });

  createWindow();

  // Pattern 3: push from main — a heartbeat tick every 3 seconds
  const tickInterval = setInterval(() => {
    if (mainWindow && !mainWindow.isDestroyed()) {
      mainWindow.webContents.send(IPC.TICK, { ts: Date.now() });
    }
  }, 3000);

  mainWindow.on('closed', () => {
    clearInterval(tickInterval);
    mainWindow = null;
  });
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) createWindow();
});
```

### `src/preload.js`

```js
import { contextBridge, ipcRenderer } from 'electron';
import { IPC } from './ipc-channels.js';

contextBridge.exposeInMainWorld('api', {
  // Pattern 1: wraps invoke — returns a Promise the renderer can await
  readAppVersion: () => ipcRenderer.invoke(IPC.READ_APP_VERSION),

  // Pattern 2: wraps send — returns nothing, no Promise
  logUIEvent: (name) => {
    if (typeof name !== 'string') throw new TypeError('name must be a string');
    ipcRenderer.send(IPC.LOG_UI_EVENT, name);
  },

  // Pattern 3: subscribes to push events — returns a cleanup function
  onTick: (handler) => {
    if (typeof handler !== 'function') throw new TypeError('handler must be a function');
    const listener = (_event, data) => handler(data);
    ipcRenderer.on(IPC.TICK, listener);
    return () => ipcRenderer.removeListener(IPC.TICK, listener);
  },
});
```

### `src/renderer.js`

```js
// All interaction goes through window.api — never import from 'electron' here.

document.addEventListener('DOMContentLoaded', async () => {
  const versionEl  = document.getElementById('version');
  const statusEl   = document.getElementById('status');
  const tickEl     = document.getElementById('tick');
  const button     = document.getElementById('load-version');

  // Pattern 1: invoke — awaitable, error-catchable
  button.addEventListener('click', async () => {
    try {
      const info = await window.api.readAppVersion();
      versionEl.textContent = `v${info.version} on ${info.platform}`;
    } catch (err) {
      versionEl.textContent = `Error: ${err.message}`;
    }
  });

  // Pattern 2: fire-and-forget — no await, no catch needed
  button.addEventListener('click', () => {
    window.api.logUIEvent('load-version-clicked');
  });

  // Pattern 3: subscribe to push — store cleanup for later
  const unsubscribe = window.api.onTick((data) => {
    tickEl.textContent = `Last tick: ${new Date(data.ts).toLocaleTimeString()}`;
  });

  // In a real framework component you'd call unsubscribe() on unmount.
  // For this demo, attach to an unload event instead:
  window.addEventListener('unload', unsubscribe);

  statusEl.textContent = 'Ready.';
});
```

### `src/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta http-equiv="Content-Security-Policy"
        content="default-src 'self'; script-src 'self'" />
  <title>IPC Demo</title>
</head>
<body>
  <h1>IPC Patterns Demo</h1>
  <p id="status">Loading…</p>
  <button id="load-version">Read app version</button>
  <p id="version">(not loaded)</p>
  <p id="tick">(waiting for tick…)</p>
  <script src="renderer.js"></script>
</body>
</html>
```

### `package.json` (minimum viable)

```json
{
  "name": "ipc-demo",
  "version": "1.0.0",
  "main": "src/main.js",
  "type": "module",
  "scripts": {
    "start": "electron ."
  },
  "devDependencies": {
    "electron": "*"
  }
}
```

> Note: ESM (`"type": "module"`) requires a recent version of Electron. If you are on an older version, convert to CommonJS (`require`/`module.exports`) — the IPC patterns are identical, only the module syntax differs. Check the Electron docs for the minimum version that supports ESM in the main process.

---

## Pitfalls

### 1. Using `send/on` when you need the result

**Symptom:** You send a message and then poll a variable, or you fire a second "reply" channel manually, or you just never get the result.

**Fix:** If you need a result, use `invoke/handle`. That is exactly what it exists for. The `send/on` pair has no built-in reply mechanism. Do not build one yourself.

---

### 2. Forgetting to guard `webContents.send` against destroyed windows

**Symptom:** `Error: Object has been destroyed` in the main process log, usually when the window was closed while a timer or async operation was still running.

**Fix:** Always check before pushing:

```js
if (win && !win.isDestroyed()) {
  win.webContents.send(channel, payload);
}
```

Store the interval or async reference somewhere you can clean it up in the `'closed'` event handler.

---

### 3. Registering `ipcMain.on` multiple times

**Symptom:** The handler runs two, four, eight times per message — doubling each time a module is re-evaluated or a setup function is called again.

**Fix:** Register handlers once, in `app.whenReady()`, not inside `createWindow()` or any function that might be called repeatedly. If you need to replace a handler, remove it first. For `handle`, Electron will throw on the second registration; for `on`, it will silently stack — the silent version is harder to debug.

---

### 4. Leaking `ipcRenderer` listeners in the renderer

**Symptom:** Push event fires once, twice, four times, more — and the count grows with each page navigation or component remount.

**Fix:** Always return (and call) a cleanup function from any `onXxx` subscription:

```js
// preload
onTick: (handler) => {
  const listener = (_event, data) => handler(data);
  ipcRenderer.on(IPC.TICK, listener);
  return () => ipcRenderer.removeListener(IPC.TICK, listener);
},

// renderer (React-style)
useEffect(() => {
  const cleanup = window.api.onTick(handleTick);
  return cleanup;
}, []);
```

---

### 5. Error objects losing their properties across the boundary

**Symptom:** You throw `new MyCustomError('something', { code: 42 })` in a handler, but in the renderer the caught error only has `message` — `code` is gone.

**Fix:** The structured clone algorithm does not preserve custom class prototypes or non-standard properties reliably on thrown errors. Normalise errors before throwing:

```js
// In main handler
try {
  // ...
} catch (err) {
  throw Object.assign(new Error(err.message), { code: err.code });
}
```

Or return an explicit error-shaped plain object and check it in the renderer:

```js
// handler returns { ok: false, error: { message: '...', code: 42 } }
// renderer checks result.ok before using result.data
```

Decide on one convention and use it throughout the app.

---

### 6. Magic string channel names in both files

**Symptom:** A channel works locally but silently does nothing after a refactor. The handler is on `'file:read'` but the preload is calling `'file:get'`.

**Fix:** Use a shared constants module (as shown in the workflow). Both main and preload import the same string. A typo becomes a module error, not a silent miss.

---

### 7. Calling `ipcRenderer` directly in the renderer

**Symptom:** `Uncaught ReferenceError: require is not defined` or `ipcRenderer is undefined` in the renderer console.

**Fix:** This is the correct behaviour. `nodeIntegration` is off and `contextIsolation` is on. `ipcRenderer` must never appear in renderer code. It lives in the preload only, and the renderer calls `window.api.xxx`. If you find yourself wanting to `require('electron')` in a renderer file, you are in the wrong file.

---

### 8. Passing non-serialisable values as IPC payloads

**Symptom:** A function you passed as part of a payload arrives as `undefined` or an empty object on the other side.

**Fix:** IPC payloads are plain data. If you need to pass a callback, design the channel differently — for example, have the renderer subscribe to a push channel and pass a channel identifier, not a function. Keep payloads as simple objects, arrays, strings, and numbers.

---

## Terms Used

**channel** — A named string that routes IPC messages to the correct handler. Both sender and receiver must use the same string. Treat channel names as part of your public API contract.

**ipcRenderer.invoke(channel, ...args)** — Renderer-side call that sends a message and returns a Promise resolving to the handler's return value, or rejecting with the handler's thrown error. Use for any request that needs a result or could fail.

**ipcMain.handle(channel, handler)** — Main-side registration of an async handler for an `invoke` call. One handler per channel. The return value (or resolved Promise value) is sent back to the renderer.

**ipcRenderer.send(channel, ...args)** — Renderer-side fire-and-forget. Sends a message to main with no reply. Returns `undefined`.

**ipcMain.on(channel, listener)** — Main-side persistent listener for `send` messages. Stays registered until explicitly removed. Multiple calls add multiple listeners.

**ipcMain.once(channel, listener)** — Like `ipcMain.on` but auto-removes after the first message.

**webContents.send(channel, ...args)** — Main-side push to a specific renderer. Requires a live `BrowserWindow` reference. The renderer listens with `ipcRenderer.on`.

**ipcRenderer.on(channel, listener)** — Renderer-side listener for main-pushed events. Must be cleaned up with `ipcRenderer.removeListener` to avoid listener leaks.

**ipcRenderer.removeListener(channel, listener)** — Removes a specific listener registered with `ipcRenderer.on`. The listener reference must be the same function — do not create a new arrow function inline when removing.

**structured clone** — The serialisation algorithm used for IPC payloads. Handles plain objects, arrays, primitives, Date, Map, Set, ArrayBuffer. Does not handle functions, DOM nodes, or class prototypes.

**contextBridge** — The Electron API that safely exposes a named surface from the preload's isolated world to the renderer's page. The only legitimate way to give the renderer access to IPC channels.

**channel contract** — The implicit or explicit agreement about what arguments a channel accepts and what it returns. Keeping this narrow and documented is the single biggest maintainability lever in a multi-channel Electron app.

**fire-and-forget** — A messaging pattern where the sender does not wait for a reply and does not handle errors from the recipient. Appropriate only when the outcome genuinely does not matter to the sender.

**server push** — In Electron, any message originating in the main process and delivered to the renderer without the renderer having asked for it. Implemented via `webContents.send`.

---

## Going Deeper

**Practice extension:** Add a second invoke channel that can fail on purpose — for example, `window.api.readFile(path)` where main throws if the path does not exist. Observe how the rejection propagates across the boundary, then apply the error normalisation pattern from Pitfall 5 and confirm the code field survives.

**Next reading:** The Electron documentation pages for `ipcMain`, `ipcRenderer`, and `webContents` are short and worth reading in full now that you have the mental model. Pay particular attention to the notes on `handle` versus `handleOnce`, and the `removeHandler` method.

**Cross-reference rung 3:** If the preload patterns here felt unfamiliar, revisit L03 (The Preload Script and contextBridge) before moving forward. Everything in this lesson depends on the isolated-worlds architecture that rung established.

**Rung 5 preview:** Now that you know how to talk across the boundary, the next question is: how hostile is the boundary? Rung 5 (The Security Baseline) codifies the settings — `contextIsolation`, `sandbox`, `nodeIntegration`, CSP — that determine what an attacker can do if they compromise your renderer, and why you must treat every IPC payload as untrusted input even when it came from your own page.
