# Native UI Surfaces: Application Menus, Context Menus, Tray, and Notifications
> **Dress the part**: Give your app the native chrome users expect — menus, tray, and notifications built in main and wired to real actions over IPC.

**Tier:** Advanced  ·  **Lesson handle:** Add a platform-correct application menu (with working accelerators and roles), a right-click context menu, a tray icon with show/quit actions, and a native notification whose click focuses the window — all wired to real app actions over IPC.

---

## Intuition

Think about the difference between a website you pinned to your taskbar and an app that was actually *built* for the desktop. The website has no menu bar, no right-click options that make sense, no tray icon when you minimize it, and no notifications that feel like they belong to the OS. It's a tourist in the wrong country — technically present but not participating in the culture.

A real desktop app speaks the OS's native language. On macOS, there is always an application menu anchored to the left side of the menu bar. On Windows, the menu lives inside the window frame. Right-clicking on a list item opens a menu that knows what you right-clicked on. Closing the window doesn't kill the app — a tray icon sits in the corner of the screen, ready to show you again. A notification appears in the OS notification center and, when clicked, brings your window forward.

Electron gives you the tools to build all of this. But here is the key rule you need to internalize before writing a single line: **menus and tray live in the main process, not in the renderer.** The renderer can *trigger* them via IPC — "the user right-clicked row 42, please show a context menu" — but main is the one who constructs the `Menu` object, calls `popup()`, and handles the result. This keeps the UI surface in the trusted process where it belongs, and it respects the process split you learned in rungs 1 and 2.

The analogy: your renderer is a waiter. It takes orders from the customer (the user) and relays them to the kitchen (main). The kitchen builds the meal. The waiter never touches the stove.

---

## What's Actually Happening

### The Menu API

Electron's `Menu` class lives in the main process. You build a menu by passing an array of `MenuItemConstructorOptions` to `Menu.buildFromTemplate()`. Each item can be a normal clickable item, a separator, a submenu, a checkbox, or a radio button. The result is a `Menu` instance. There are two distinct uses:

- **Application menu** (`Menu.setApplicationMenu(menu)`): Sets the global menu bar. On macOS this appears in the system menu bar. On Windows and Linux it appears inside each `BrowserWindow` that has `autoHideMenuBar` set appropriately.
- **Context menu** (`menu.popup({ window, x, y })`): Pops up a floating menu at a position, typically in response to a `contextmenu` event from the renderer.

### Roles

Menu items can have a `role` string — things like `'quit'`, `'cut'`, `'copy'`, `'paste'`, `'undo'`, `'reload'`, `'toggleDevTools'`, `'about'` (macOS only), etc. When you assign a role, Electron uses the platform's *native* implementation of that action, complete with the correct label in the user's language, the correct keyboard accelerator for the platform, and the correct system behavior. You do not write a click handler for a role item — Electron handles it.

This is important because `'quit'` on macOS (`Cmd+Q`) and `'quit'` on Windows (`Alt+F4`) have different conventional shortcuts, and the native role handles this for you. Using roles wherever possible is the idiomatic Electron way.

### Accelerators

For custom items (not roles), you can specify an `accelerator` string like `'CmdOrCtrl+N'` or `'CmdOrCtrl+Shift+S'`. Electron maps `CmdOrCtrl` to `Cmd` on macOS and `Ctrl` on Windows/Linux, which is almost always what you want. The accelerator is global — it fires even if your `BrowserWindow` doesn't have focus (as long as the app is focused), which is why menu-level shortcuts are handled in main rather than with `addEventListener` in the renderer.

### The macOS App Menu Convention

On macOS, the *first* menu in the application menu template must be the **app menu** — the one named after your application. This menu must contain at minimum the `'about'`, `'services'`, `'hide'`, `'hideOthers'`, `'unhide'`, and `'quit'` roles. If you skip this, your app will look broken to macOS users. On Windows and Linux there is no such structural requirement.

The idiomatic pattern is:

```js
const isMac = process.platform === 'darwin';

const template = [
  // macOS-only app menu
  ...(isMac ? [{
    label: app.name,
    submenu: [
      { role: 'about' },
      { type: 'separator' },
      { role: 'services' },
      { type: 'separator' },
      { role: 'hide' },
      { role: 'hideOthers' },
      { role: 'unhide' },
      { type: 'separator' },
      { role: 'quit' }
    ]
  }] : []),
  // ... rest of template
];
```

The spread with `...(isMac ? [...] : [])` is the canonical way to conditionally include platform-specific menus.

### Context Menus — The IPC Handshake

The renderer cannot call `Menu.popup()` directly (it does not have access to the `Menu` class from the main process module). The flow is:

1. The renderer listens for `contextmenu` events on elements of interest.
2. It sends an IPC message to main with enough context to know what was right-clicked (e.g., a row ID, a file path).
3. Main builds a `Menu` from a template, with click handlers that perform the appropriate action.
4. Main calls `menu.popup({ window: event.sender.getOwnerBrowserWindow() })`.

The menu appears at the cursor position (Electron figures this out automatically from `popup()`'s internal cursor tracking when no `x`/`y` is provided explicitly, or you can pass them from the renderer's `MouseEvent`).

### Tray

`Tray` is a main-process class that creates a system tray icon (Windows/Linux) or a menu bar icon (macOS — note: macOS calls it the "menu extras" area, not a "tray"). You instantiate it with the path to a native image:

```js
const tray = new Tray('/absolute/path/to/icon.png');
```

On macOS, use a template image (a monochrome PNG with a transparent background, following Apple's naming convention with `Template` in the filename) so the icon automatically adapts to dark/light mode. On Windows, use a `.ico` file. Using `nativeImage.createFromPath()` gives you a cross-platform way to load icons.

A `Tray` instance has a context menu (set with `tray.setContextMenu(menu)`) and event handlers like `'click'` and `'double-click'`. On Windows, the canonical UX is that a single click shows/hides the window; on macOS, a click opens the context menu (single click rarely focuses a window in macOS menu bar convention).

The tray **must be stored in a variable** that persists for the app's lifetime (not a local variable that gets garbage collected). A common bug is putting `new Tray(...)` in a function scope without holding the reference — the tray disappears seconds later.

### Notifications

`Notification` is a main-process class (there is also a web `Notification` API available in the renderer, but the Electron main-process version gives you more control and consistent behavior across platforms). You instantiate and show it:

```js
const { Notification } = require('electron');

const n = new Notification({
  title: 'Hello',
  body: 'Something happened.',
  icon: '/path/to/icon.png' // optional
});

n.on('click', () => {
  // bring the window to the front
  mainWindow.show();
  mainWindow.focus();
});

n.show();
```

On macOS, notifications require the app to be signed (or running in development mode) and respect system Do Not Disturb settings. On Windows, notifications come from the Windows Action Center and require an `AppUserModelId` to be set for production apps (this is handled automatically by packaging tools like `electron-builder`). Linux support depends on a running notification daemon (libnotify). Verify current platform requirements in the Electron docs — they shift between versions.

---

## The Workflow (Copy This)

This procedure builds the four native surfaces from scratch in a working Electron project that already has a `main.js`, a preload script, and a renderer. It assumes you have the security baseline from rung 5 in place (`contextIsolation: true`, sandbox, no `nodeIntegration`).

**1. Set up constants and imports at the top of `main.js`**

```js
const { app, BrowserWindow, Menu, Tray, Notification, ipcMain, nativeImage, shell } = require('electron');
const path = require('path');

const isMac = process.platform === 'darwin';
let mainWindow;
let tray; // must be module-level — never let this be garbage collected
```

**2. Build and set the application menu**

Create a `buildAppMenu()` function and call it after `app.whenReady()`:

```js
function buildAppMenu() {
  const template = [
    // macOS: the app menu (must be first, must use app.name as label)
    ...(isMac ? [{
      label: app.name,
      submenu: [
        { role: 'about' },
        { type: 'separator' },
        { role: 'services' },
        { type: 'separator' },
        { role: 'hide' },
        { role: 'hideOthers' },
        { role: 'unhide' },
        { type: 'separator' },
        { role: 'quit' }
      ]
    }] : []),

    // File menu
    {
      label: 'File',
      submenu: [
        {
          label: 'New Note',
          accelerator: 'CmdOrCtrl+N',
          click: () => {
            mainWindow.webContents.send('menu:new-note');
          }
        },
        { type: 'separator' },
        isMac ? { role: 'close' } : { role: 'quit' }
      ]
    },

    // Edit menu — all roles, so Electron handles the implementation
    {
      label: 'Edit',
      submenu: [
        { role: 'undo' },
        { role: 'redo' },
        { type: 'separator' },
        { role: 'cut' },
        { role: 'copy' },
        { role: 'paste' },
        ...(isMac ? [
          { role: 'pasteAndMatchStyle' },
          { role: 'selectAll' },
        ] : [
          { role: 'selectAll' }
        ])
      ]
    },

    // View menu
    {
      label: 'View',
      submenu: [
        { role: 'reload' },
        { role: 'forceReload' },
        { role: 'toggleDevTools' },
        { type: 'separator' },
        { role: 'resetZoom' },
        { role: 'zoomIn' },
        { role: 'zoomOut' },
        { type: 'separator' },
        { role: 'togglefullscreen' }
      ]
    },

    // Window menu — macOS has platform-specific roles here
    {
      label: 'Window',
      submenu: [
        { role: 'minimize' },
        { role: 'zoom' },
        ...(isMac ? [
          { type: 'separator' },
          { role: 'front' },
          { type: 'separator' },
          { role: 'window' }
        ] : [
          { role: 'close' }
        ])
      ]
    }
  ];

  const menu = Menu.buildFromTemplate(template);
  Menu.setApplicationMenu(menu);
}
```

Call it:

```js
app.whenReady().then(() => {
  createWindow();
  buildAppMenu();
  buildTray();
});
```

**3. Expose the context menu trigger in the preload**

Your preload script needs to expose a method the renderer can call when it detects a right-click. Add this to your existing `contextBridge.exposeInMainWorld` call:

```js
// preload.js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('electronAPI', {
  // ... your existing API surface ...
  showContextMenu: (params) => ipcRenderer.send('context-menu:show', params),
  onMenuAction: (callback) => ipcRenderer.on('menu:new-note', (_event) => callback('new-note'))
});
```

**4. Build the context menu handler in main**

```js
ipcMain.on('context-menu:show', (event, params) => {
  // params might be: { type: 'note', id: 42, title: 'My Note' }
  const template = [];

  if (params.type === 'note') {
    template.push(
      {
        label: `Open "${params.title}"`,
        click: () => {
          event.sender.send('context-action:open', params.id);
        }
      },
      {
        label: 'Rename',
        click: () => {
          event.sender.send('context-action:rename', params.id);
        }
      },
      { type: 'separator' },
      {
        label: 'Delete',
        click: () => {
          event.sender.send('context-action:delete', params.id);
        }
      }
    );
  }

  if (template.length === 0) return;

  const menu = Menu.buildFromTemplate(template);
  // popup() without x/y uses current cursor position — usually what you want
  menu.popup({ window: BrowserWindow.fromWebContents(event.sender) });
});
```

**5. Wire up the context menu in the renderer**

```js
// renderer.js
document.addEventListener('contextmenu', (e) => {
  const noteEl = e.target.closest('[data-note-id]');
  if (!noteEl) return; // only intercept right-clicks on note elements

  e.preventDefault(); // suppress the default browser context menu

  window.electronAPI.showContextMenu({
    type: 'note',
    id: Number(noteEl.dataset.noteId),
    title: noteEl.dataset.noteTitle
  });
});

// Listen for context menu actions dispatched back from main
ipcRenderer.on('context-action:delete', (_event, id) => {
  deleteNote(id); // your app logic
});
```

**6. Build the tray**

```js
function buildTray() {
  // Use nativeImage for cross-platform loading
  const iconPath = path.join(__dirname, 'assets', isMac ? 'trayTemplate.png' : 'tray.ico');
  tray = new Tray(iconPath);
  tray.setToolTip(app.name);

  const contextMenu = Menu.buildFromTemplate([
    {
      label: 'Show App',
      click: () => {
        mainWindow.show();
        mainWindow.focus();
      }
    },
    { type: 'separator' },
    {
      label: 'Quit',
      click: () => app.quit()
    }
  ]);

  tray.setContextMenu(contextMenu);

  // Windows convention: single click shows/hides the window
  if (!isMac) {
    tray.on('click', () => {
      if (mainWindow.isVisible()) {
        mainWindow.hide();
      } else {
        mainWindow.show();
        mainWindow.focus();
      }
    });
  }
}
```

**7. Keep the app alive when all windows are closed (tray apps)**

By default, Electron quits when all windows are closed. A tray app should stay alive. Override the `window-all-closed` event:

```js
app.on('window-all-closed', () => {
  // On macOS, quit is handled by Cmd+Q or the tray Quit item
  // On Windows/Linux, stay alive in the tray
  if (isMac) {
    // macOS conventionally quits when Cmd+Q is pressed, not on window close
    // So we do nothing here — the dock icon and tray remain
  } else {
    // Don't quit — hide the window instead, stay in tray
    // (prevent default behavior by simply not calling app.quit())
  }
});

// Override the close button to hide instead of destroy
app.whenReady().then(() => {
  mainWindow.on('close', (event) => {
    if (!app.isQuitting) {
      event.preventDefault(); // prevent the window from being destroyed
      mainWindow.hide();
    }
  });
});

// Set a flag so the tray Quit item can really quit
app.on('before-quit', () => {
  app.isQuitting = true;
});
```

**8. Add a native notification with window-focus on click**

Create a helper in main:

```js
function showNotification(title, body) {
  if (!Notification.isSupported()) return;

  const n = new Notification({
    title,
    body,
    // icon is optional but improves Windows appearance
    icon: path.join(__dirname, 'assets', 'icon.png')
  });

  n.on('click', () => {
    mainWindow.show();
    mainWindow.focus();
  });

  n.show();
}
```

Expose it via an IPC handler so the renderer can trigger notifications:

```js
ipcMain.handle('notification:show', (_event, { title, body }) => {
  showNotification(title, body);
});
```

Add to preload:

```js
showNotification: (title, body) => ipcRenderer.invoke('notification:show', { title, body })
```

Trigger from renderer:

```js
await window.electronAPI.showNotification('Note saved', 'Your note was saved successfully.');
```

---

## Produce the Artifact

Below is the complete `main.js` skeleton incorporating all four surfaces. Drop this into a fresh project (with a preload and renderer already in place) and fill in your app-specific logic:

```js
// main.js
const {
  app, BrowserWindow, Menu, Tray, Notification,
  ipcMain, nativeImage
} = require('electron');
const path = require('path');

const isMac = process.platform === 'darwin';
let mainWindow;
let tray; // module-level — never garbage collected

// ─── Window ────────────────────────────────────────────────────────────────

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 900,
    height: 700,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      sandbox: true,
      nodeIntegration: false
    }
  });

  mainWindow.loadFile('index.html');

  // Hide to tray on close instead of destroying
  mainWindow.on('close', (e) => {
    if (!app.isQuitting) {
      e.preventDefault();
      mainWindow.hide();
    }
  });
}

// ─── Application Menu ──────────────────────────────────────────────────────

function buildAppMenu() {
  const template = [
    ...(isMac ? [{
      label: app.name,
      submenu: [
        { role: 'about' },
        { type: 'separator' },
        { role: 'services' },
        { type: 'separator' },
        { role: 'hide' },
        { role: 'hideOthers' },
        { role: 'unhide' },
        { type: 'separator' },
        { role: 'quit' }
      ]
    }] : []),
    {
      label: 'File',
      submenu: [
        {
          label: 'New Note',
          accelerator: 'CmdOrCtrl+N',
          click: () => mainWindow.webContents.send('menu:new-note')
        },
        { type: 'separator' },
        isMac ? { role: 'close' } : { role: 'quit' }
      ]
    },
    {
      label: 'Edit',
      submenu: [
        { role: 'undo' }, { role: 'redo' },
        { type: 'separator' },
        { role: 'cut' }, { role: 'copy' }, { role: 'paste' },
        { role: 'selectAll' }
      ]
    },
    {
      label: 'View',
      submenu: [
        { role: 'reload' }, { role: 'forceReload' },
        { role: 'toggleDevTools' },
        { type: 'separator' },
        { role: 'resetZoom' }, { role: 'zoomIn' }, { role: 'zoomOut' },
        { type: 'separator' },
        { role: 'togglefullscreen' }
      ]
    },
    {
      label: 'Window',
      submenu: [
        { role: 'minimize' }, { role: 'zoom' },
        ...(isMac
          ? [{ type: 'separator' }, { role: 'front' }]
          : [{ role: 'close' }])
      ]
    }
  ];

  Menu.setApplicationMenu(Menu.buildFromTemplate(template));
}

// ─── Context Menu ──────────────────────────────────────────────────────────

ipcMain.on('context-menu:show', (event, params) => {
  const template = [];

  if (params.type === 'note') {
    template.push(
      { label: `Open "${params.title}"`, click: () => event.sender.send('context-action:open', params.id) },
      { label: 'Rename', click: () => event.sender.send('context-action:rename', params.id) },
      { type: 'separator' },
      { label: 'Delete', click: () => event.sender.send('context-action:delete', params.id) }
    );
  }

  if (!template.length) return;
  Menu.buildFromTemplate(template).popup({
    window: BrowserWindow.fromWebContents(event.sender)
  });
});

// ─── Tray ──────────────────────────────────────────────────────────────────

function buildTray() {
  const iconFile = isMac ? 'trayTemplate.png' : 'tray.ico';
  tray = new Tray(path.join(__dirname, 'assets', iconFile));
  tray.setToolTip(app.name);

  tray.setContextMenu(Menu.buildFromTemplate([
    { label: 'Show', click: () => { mainWindow.show(); mainWindow.focus(); } },
    { type: 'separator' },
    { label: 'Quit', click: () => app.quit() }
  ]));

  if (!isMac) {
    tray.on('click', () => {
      mainWindow.isVisible() ? mainWindow.hide() : (mainWindow.show(), mainWindow.focus());
    });
  }
}

// ─── Notifications ─────────────────────────────────────────────────────────

ipcMain.handle('notification:show', (_event, { title, body }) => {
  if (!Notification.isSupported()) return;
  const n = new Notification({ title, body, icon: path.join(__dirname, 'assets', 'icon.png') });
  n.on('click', () => { mainWindow.show(); mainWindow.focus(); });
  n.show();
});

// ─── Lifecycle ─────────────────────────────────────────────────────────────

app.on('before-quit', () => { app.isQuitting = true; });

app.on('window-all-closed', () => {
  // Stay alive in tray on Windows/Linux; macOS handles this via Cmd+Q
  if (isMac) app.quit();
  // On Windows/Linux: do nothing — the tray keeps the app alive
});

app.on('activate', () => {
  // macOS: clicking the dock icon shows the window
  if (BrowserWindow.getAllWindows().length === 0) {
    createWindow();
  } else {
    mainWindow.show();
    mainWindow.focus();
  }
});

app.whenReady().then(() => {
  createWindow();
  buildAppMenu();
  buildTray();
});
```

And the matching `preload.js` additions:

```js
// preload.js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('electronAPI', {
  // Menu actions pushed from main to renderer
  onMenuNewNote: (cb) => ipcRenderer.on('menu:new-note', () => cb()),

  // Context menu: renderer -> main trigger
  showContextMenu: (params) => ipcRenderer.send('context-menu:show', params),

  // Context menu: actions pushed back from main
  onContextAction: (cb) => {
    ipcRenderer.on('context-action:open',   (_e, id) => cb('open',   id));
    ipcRenderer.on('context-action:rename', (_e, id) => cb('rename', id));
    ipcRenderer.on('context-action:delete', (_e, id) => cb('delete', id));
  },

  // Notifications
  showNotification: (title, body) =>
    ipcRenderer.invoke('notification:show', { title, body })
});
```

---

## Pitfalls

### 1. Storing the Tray in a local variable (the "ghost tray" bug)

**The mistake:**
```js
function buildTray() {
  const tray = new Tray(iconPath); // local variable!
  // tray is garbage collected when buildTray() returns
}
```
The tray icon appears for a moment and then vanishes — V8 collected the object.

**The fix:** Declare `let tray;` at module scope and assign to it inside `buildTray()`. Never store a `Tray` instance in a local variable.

---

### 2. Calling `app.quit()` on `window-all-closed` in a tray app

**The mistake:** Leaving the default `window-all-closed` handler in place (which calls `app.quit()` on Windows/Linux). The user closes the window expecting to go to tray, and the app dies.

**The fix:** Listen for `window-all-closed` and either do nothing (Windows/Linux tray app) or call `app.quit()` only on macOS. Combine this with overriding the window's `close` event to hide instead of destroy:

```js
mainWindow.on('close', (e) => {
  if (!app.isQuitting) { e.preventDefault(); mainWindow.hide(); }
});
app.on('before-quit', () => { app.isQuitting = true; });
app.on('window-all-closed', () => { if (isMac) app.quit(); });
```

---

### 3. Forgetting `e.preventDefault()` on the renderer's `contextmenu` event

**The mistake:** Sending the IPC message but not calling `e.preventDefault()`. The browser's own context menu (with "Inspect Element", etc.) appears on top of or instead of yours.

**The fix:** Always call `e.preventDefault()` before or after sending the IPC:
```js
document.addEventListener('contextmenu', (e) => {
  e.preventDefault(); // must be called synchronously
  window.electronAPI.showContextMenu(/* ... */);
});
```

---

### 4. Building the application menu before `app.whenReady()`

**The mistake:** Calling `Menu.setApplicationMenu()` at the top level of `main.js`, before `app` is ready. This causes errors on some platforms.

**The fix:** Always call `buildAppMenu()` inside `app.whenReady().then(...)`.

---

### 5. Skipping the macOS app menu (first menu must be the app name)

**The mistake:** Starting the template with `{ label: 'File', ... }` on macOS. macOS replaces the first menu's label with your app name anyway, meaning your "File" label becomes the app name, and users lose all the standard macOS quit/hide/services items.

**The fix:** Always conditionally prepend the macOS-specific app menu using `...(isMac ? [{ label: app.name, submenu: [...] }] : [])`.

---

### 6. Using hardcoded `'Ctrl+N'` as an accelerator instead of `'CmdOrCtrl+N'`

**The mistake:** Writing `accelerator: 'Ctrl+N'`. On macOS, users expect `Cmd+N`.

**The fix:** Use `'CmdOrCtrl+N'` (or `'CommandOrControl+N'` — both work). Electron maps this to the correct modifier per platform.

---

### 7. Trying to `require('electron').Menu` in the renderer

**The mistake:** Importing `Menu` in `renderer.js`. The renderer only has access to what you expose through the preload's `contextBridge`. `require('electron')` in the renderer either throws (with `nodeIntegration: false`) or returns a limited subset of APIs.

**The fix:** Keep all `Menu`, `Tray`, and `Notification` code in main. Send IPC from the renderer to trigger them. If you find yourself importing main-process modules in the renderer, that is a sign you need to move the logic to main and wire it via IPC.

---

### 8. Expecting notifications to work without an AppUserModelId on Windows

**The mistake:** Testing notifications in development (where Electron sets a default AppUserModelId automatically) and assuming they will work the same in a production build. In a packaged Windows app, the AppUserModelId must match the one registered by your installer, or notifications silently fail.

**The fix:** Use `electron-builder` or `electron-forge` for packaging — they handle AppUserModelId registration correctly. Verify the current guidance in the Electron and electron-builder docs before shipping; this is an area that has changed across Windows versions.

---

## Terms Used

**Menu (`electron.Menu`)**: The main-process class used to construct both the application menu bar and popup (context) menus. Built from a template array of `MenuItemConstructorOptions`.

**MenuItemConstructorOptions**: The plain JavaScript object describing a single menu item. Key properties: `label`, `role`, `accelerator`, `click`, `type` (`'normal'`, `'separator'`, `'submenu'`, `'checkbox'`, `'radio'`), `submenu`.

**Role**: A string value on a menu item that delegates to Electron's built-in, platform-native implementation of a common action (e.g., `'quit'`, `'copy'`, `'undo'`, `'toggleDevTools'`). Using roles gives you correct labels, shortcuts, and behavior without writing any click handler.

**Accelerator**: A keyboard shortcut string assigned to a custom menu item (e.g., `'CmdOrCtrl+N'`). Fires globally within the focused application, handled by the main process.

**Application menu** (`Menu.setApplicationMenu()`): Sets the global menu bar for the application. Appears in the macOS system menu bar or inside each window on Windows/Linux.

**Context menu** (`menu.popup()`): A floating menu shown at the cursor position in response to a right-click, built in main and triggered via IPC from the renderer.

**Tray (`electron.Tray`)**: A main-process class representing a system tray icon (Windows/Linux) or menu bar icon (macOS). Must be stored at module scope to avoid garbage collection.

**Template image**: A macOS convention for tray/menu-bar icons — a monochrome PNG with transparent background, typically named with `Template` in the filename (e.g., `iconTemplate.png`). macOS automatically inverts it for dark/light mode.

**`app.isQuitting`**: A custom flag (not a built-in Electron property) used to distinguish between "user closed the window" (hide to tray) and "app is actually shutting down" (allow the window to be destroyed). Set in the `before-quit` event.

**`window-all-closed`**: An `app` event that fires when every `BrowserWindow` has been closed. The default handler quits on Windows/Linux but not macOS. Tray apps override this to stay alive.

**`Notification` (`electron.Notification`)**: A main-process class that shows a native OS notification. Supports a `click` event for bringing the app window to focus when the user clicks the notification.

**`nativeImage`**: A main-process module for loading image files as Electron-compatible image objects, used for tray icons, notification icons, dock badges, and window icons.

**Dock (macOS)**: The macOS application launcher bar. Electron exposes `app.dock` for setting badges, bouncing, and setting the dock icon programmatically. Separate from the tray/menu-bar icon.

---

## Going Deeper

With your app now wearing proper native chrome — a menu bar that feels right on every OS, a context menu that knows what you right-clicked, a tray icon that keeps the app alive, and notifications that bring users back — you have closed the gap between "Electron app" and "desktop app." The next challenge is getting that app off your machine and onto everyone else's.

**What to study next:**
- How `electron-builder` turns your source directory into a platform-specific installer (`.dmg`, `.exe`, `.deb`).
- The asar archive format and why it matters for load performance and file access.
- Code signing certificates and why macOS Gatekeeper and Windows SmartScreen will block your unsigned app.
- `electron-builder`'s `publish` configuration as the foundation for the auto-update system in rung 9.

**Bridge to rung 8:** A menu item that says "Check for Updates" wired to an IPC call into main is the canonical UI entry point for the update system — but what `main` does with that call depends entirely on the packaging and signing infrastructure that rung 8 establishes. Build that first.
