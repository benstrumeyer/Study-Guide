# Auto-Update: Channels, Staged Rollouts, and Safe Upgrade UX
> **Push new versions to installed users**: Wire the check-download-apply loop so your app can heal itself without user intervention — and without breaking their trust.

**Tier:** Expert  ·  **Lesson handle:** Wire end-to-end auto-update into the signed app from rung 8: publish an update artifact + metadata to a feed, have the app detect and download it, surface a "restart to update" prompt, and verify a real version upgrade — with signature verification intact.

---

## Intuition

Imagine you ship a physical product — a smart thermostat. Once it leaves your warehouse you can never physically touch it again. But if you built a firmware update mechanism into it, you can silently fix bugs, patch security holes, and add features while the device sits on someone's wall. The firmware updater checks a known server URL, compares the installed version number against what the server advertises, downloads a signed binary if a newer one exists, and swaps it in on the next reboot. The homeowner never opens a browser, never downloads a zip file, never runs an installer.

Auto-update for Electron works exactly like that thermostat firmware mechanism — except you have the additional complexity of three very different operating systems and the trust model of code signing holding the whole thing together.

The loop has exactly three beats:

1. **Check**: The running app periodically asks a URL "is there something newer than me?" The server replies with a manifest (a structured JSON file) describing the latest version.
2. **Download**: If a newer version exists, the updater downloads the installer or delta package in the background, invisibly, while the user keeps working.
3. **Apply**: At a moment the app chooses — usually when the user quits, or after they click a "Restart to Update" button — the installer swaps the old binary for the new one and relaunches.

Everything else — channels, staged rollouts, rollback, UX dialogs — is layering on top of that three-beat loop. Understanding the loop first makes every subsequent concept obvious.

---

## What's Actually Happening

### The Two Layers: `autoUpdater` vs `electron-updater`

Electron ships a built-in `autoUpdater` module in the main process. On macOS it wraps the system-native Squirrel.Mac framework. On Windows it wraps Squirrel.Windows. On Linux there is no native Squirrel binding — the built-in module does essentially nothing useful.

In practice, almost no production Electron app uses the raw `autoUpdater` directly. Instead, teams use **`electron-updater`**, a library that ships as part of the `electron-builder` ecosystem. `electron-updater` wraps the native module on macOS and Windows, provides its own cross-platform download engine, adds Linux support, implements staged rollouts, differential updates, and a richer event API. It is the de facto standard. This lesson focuses on `electron-updater`; be aware the raw `autoUpdater` module exists and understand it is the lower layer.

> Verify the current `electron-updater` API against the electron-builder documentation before shipping. The event names, config keys, and feed formats have evolved across major versions.

### The Feed: What the Server Actually Serves

When `electron-updater` checks for updates, it fetches a **feed** — a structured file at a known URL that describes the latest release. The exact format depends on which provider you configure, but the canonical format for `electron-builder`'s generic provider is a YAML file called `latest.yml` (or `latest-mac.yml`, `latest-linux.yml`) that contains:

- The version string (`version: 2.1.0`)
- The filename of the installer/package (`path: MyApp-2.1.0.exe`)
- The file size in bytes
- A SHA-512 hash of the installer file (this is what verifies integrity)
- A cryptographic signature of the YAML itself (this is what verifies authenticity — and it only exists if you code-sign)

A minimal `latest.yml` for a plain (non-staged) release looks like:

```yaml
version: 2.1.0
files:
  - url: MyApp-2.1.0.exe
    sha512: Z2VuZXJhdGVkLWhhc2gtZ29lcy1oZXJl...
    size: 78643200
path: MyApp-2.1.0.exe
sha512: Z2VuZXJhdGVkLWhhc2gtZ29lcy1oZXJl...
releaseDate: '2026-02-03T09:15:00.000Z'
```

When the running app fetches this YAML and sees a version newer than its own `app.getVersion()`, it proceeds to download. Before it applies the update it verifies the SHA-512 hash of what it downloaded against the hash declared in the YAML. If code signing is configured, it also verifies the YAML's signature. This chain — signed YAML points to hashed binary — is how you know the update you're applying is genuinely from you and has not been tampered with.

**This is why code signing is not optional for auto-update.** Without signing, an attacker who can intercept the YAML response (or who can write to your S3 bucket) can push arbitrary code to every installed user. The signature on the YAML ties the update to your private key. Rung 8 covered signing and notarization; rung 9 depends on it.

### Providers: Where You Host the Feed

`electron-updater` supports several hosting providers out of the box. You configure one in your `electron-builder` configuration:

- **GitHub Releases** — the simplest for open-source or small-team apps. `electron-builder publish` creates a GitHub Release and uploads the installer + YAML. The feed URL is constructed automatically from your repo.
- **Generic (S3 / any static host)** — you specify a base URL; `electron-updater` appends `/latest.yml` to form the feed URL. Works with S3, GCS, Cloudflare R2, Backblaze B2, or any CDN fronting a bucket.
- **Keygen, Nuts, Hazel** — self-hosted or SaaS update servers that add authentication, analytics, and staged-rollout logic on top of a static artifact store.
- **Electron Forge / Update.Electronjs.org** — maintained by the Electron team, free for open-source projects.

For a production commercial app the generic S3 provider is the most common choice: you control the bucket, you control the CDN, the feed URL never changes, and you can implement staged rollouts by overwriting `latest.yml` with a rollout-aware manifest.

> Always consult the current electron-builder provider documentation. Feed URL formats, required bucket permissions, and YAML field names have changed across versions. Do not hardcode format details from tutorials older than six months.

### The Main Process Lifecycle During an Update

Everything in `electron-updater` runs in the **main process**. The renderer never touches the updater directly; it communicates through IPC, exactly as rung 4 established.

When `autoUpdater.checkForUpdatesAndNotify()` runs (or you call `checkForUpdates()` and handle events yourself), the sequence is:

1. `checking-for-update` event fires.
2. The library fetches the feed YAML over HTTPS.
3. If the remote version is newer: `update-available` fires with an `UpdateInfo` object, roughly:
   ```json
   { "version": "2.1.0", "releaseDate": "2026-02-03T09:15:00.000Z", "releaseNotes": "Fixes crash on save" }
   ```
4. Download begins silently in the background. `download-progress` fires periodically with bytes-per-second and percent complete.
5. When the download finishes and passes hash verification: `update-downloaded` fires.
6. At this point the update is staged. Nothing has been installed yet.
7. When you call `autoUpdater.quitAndInstall()` — either immediately on `update-downloaded` or after user confirmation — the app quits, the installer runs, and the app relaunches at the new version.

If no update is available, `update-not-available` fires. If anything goes wrong (network error, hash mismatch, signature failure), `error` fires.

```mermaid
sequenceDiagram
  participant App as Running app
  participant Feed as Update feed
  participant User as User

  App->>Feed: checkForUpdates
  Feed-->>App: update-available with UpdateInfo
  App->>App: downloadUpdate begins in background
  App->>App: download-progress events fire
  App->>App: SHA-512 verification passes
  App->>App: update-downloaded fires
  App->>User: show restart to update prompt
  User->>App: click Restart Now
  App->>App: quitAndInstall relaunches at new version
```

*The check-download-apply loop, with the events each step actually fires.*

### Delta Updates

Downloading a 150 MB installer to deliver a 2 KB bug fix is wasteful. `electron-updater` supports **delta updates** (also called differential updates) on Windows and macOS. When you publish, `electron-builder` computes a binary diff between the previous and current installers and publishes a small `.blockmap` file alongside the full installer. On update, `electron-updater` downloads only the changed blocks. The full installer is a fallback if the delta path fails. You do not need to configure this explicitly — it is automatic when the blockmap files are present in the release.

### Staged Rollouts and Channels

#### Channels

A **channel** is a named stream of releases. Common names are `latest` (stable), `beta`, and `alpha`. The feed file for each channel has a matching name: `latest.yml`, `beta.yml`, `alpha.yml`.

In `electron-builder` config you specify a channel per publish target. In `electron-updater` config in the app you specify which channel the installed copy is subscribed to. A user who opted into beta receives updates from `beta.yml`; everyone else stays on `latest.yml`. Channel selection is stored in the app's user data directory as a small JSON file.

The concrete pattern is: users who want early access run your app, navigate to Settings, toggle "Join Beta Program", which writes the channel preference to disk. From that point forward, `autoUpdater.channel = 'beta'` is set before each `checkForUpdates()` call.

#### Staged Rollouts (Percentage Rollouts)

Rather than shipping a new version to all users at once, you want to expose it to, say, 10% of your user base first, watch your error telemetry, and gradually widen the rollout. `electron-updater` supports staged rollouts natively via the `stagingPercentage` field in the YAML feed:

```yaml
version: 2.1.0
files:
  - url: MyApp-2.1.0.exe
    sha512: <hash>
    size: 54321678
path: MyApp-2.1.0.exe
sha512: <hash>
releaseDate: '2026-01-15T12:00:00.000Z'
stagingPercentage: 10
```

When `electron-updater` reads a `stagingPercentage` field, it generates (or reads from disk) a random number for this installation and compares it against the percentage. Only installations whose stored number falls within the percentage will treat this version as "available." The remaining 90% see `update-not-available` as if the new version does not exist. When you are ready to widen the rollout, overwrite `latest.yml` with a higher `stagingPercentage` (or remove the field to ship to 100%). The random number is stable per installation, so a user who was in the 10% cohort stays in it; they do not randomly flip in and out.

> The `stagingPercentage` mechanism is local client-side randomization, not a server-side feature flag. It is simple and effective for gradual rollouts but does not give you per-user targeting or cohort analytics. For those, use a dedicated feature-flag or update server.

### Code Signing and Update Integrity

The integrity chain is:

```
Your private key
    ↓ signs
latest.yml  (contains sha512 of installer)
    ↓ verifies
installer binary  (sha512 matches)
    ↓ installs
Running app
```

On macOS, Gatekeeper additionally enforces that the installed app bundle is notarized. On Windows, SmartScreen enforces that the installer has a valid Authenticode signature. If either check fails, the OS blocks the installation — not silently, but with a loud warning dialog that will cause most users to abort.

Without signing: `electron-updater` can still check for updates and download, but on macOS the installer will be blocked, and on Windows users will see an "Unknown Publisher" SmartScreen warning. Treat signing as a hard prerequisite. Rung 8 covered obtaining certificates; here we assume they are already configured in `electron-builder`.

---

## The Workflow (Copy This)

This procedure assumes you have already completed rung 8: your app builds with `electron-builder`, it is code-signed and notarized, and you have a publish destination (GitHub Releases or an S3-compatible bucket).

### Step 1: Install `electron-updater`

```bash
npm install electron-updater
```

`electron-updater` is a runtime dependency (not devDependency) because it runs in your packaged app.

### Step 2: Configure the Publish Target in `electron-builder`

In your `electron-builder` config (inside `package.json` or a separate `electron-builder.yml`), add a `publish` section. Example for GitHub:

```json
"build": {
  "appId": "com.yourcompany.yourapp",
  "publish": [
    {
      "provider": "github",
      "owner": "your-org",
      "repo": "your-app"
    }
  ]
}
```

Example for a generic S3-compatible bucket:

```json
"build": {
  "publish": [
    {
      "provider": "generic",
      "url": "https://updates.yourapp.com/releases"
    }
  ]
}
```

> Verify which provider fields are required in the current electron-builder docs. Field names like `channel` and `updaterCacheDirName` have moved between versions.

### Step 3: Wire the Updater in `main.js`

Keep all updater logic in the main process. Do not import `electron-updater` in preload or renderer.

```js
// main.js
const { app, BrowserWindow, ipcMain } = require('electron');
const { autoUpdater } = require('electron-updater');
const log = require('electron-log'); // optional but strongly recommended

// Point electron-updater at electron-log so update activity is persisted
autoUpdater.logger = log;
autoUpdater.logger.transports.file.level = 'info';

// Disable auto-download so you control when the download starts
autoUpdater.autoDownload = false;

// Set channel (read from user settings or hardcode for now)
autoUpdater.channel = 'latest';

function setupUpdater(mainWindow) {
  autoUpdater.on('checking-for-update', () => {
    log.info('Checking for update...');
  });

  autoUpdater.on('update-available', (info) => {
    log.info('Update available:', info.version);
    // Ask the user if they want to download
    mainWindow.webContents.send('update:available', { version: info.version });
  });

  autoUpdater.on('update-not-available', (info) => {
    log.info('Up to date:', info.version);
  });

  autoUpdater.on('download-progress', (progress) => {
    mainWindow.webContents.send('update:progress', {
      percent: Math.round(progress.percent),
      bytesPerSecond: progress.bytesPerSecond,
    });
  });

  autoUpdater.on('update-downloaded', (info) => {
    log.info('Update downloaded:', info.version);
    // Prompt the user to restart
    mainWindow.webContents.send('update:downloaded', { version: info.version });
  });

  autoUpdater.on('error', (err) => {
    log.error('Update error:', err);
    mainWindow.webContents.send('update:error', { message: err.message });
  });

  // IPC: renderer asks "start the download"
  ipcMain.handle('update:start-download', () => {
    autoUpdater.downloadUpdate();
  });

  // IPC: renderer asks "quit and install"
  ipcMain.handle('update:install', () => {
    autoUpdater.quitAndInstall();
  });
}

app.whenReady().then(() => {
  const win = new BrowserWindow({ /* ... */ });

  setupUpdater(win);

  // Check once on launch, then every 4 hours
  autoUpdater.checkForUpdates();
  setInterval(() => autoUpdater.checkForUpdates(), 4 * 60 * 60 * 1000);
});
```

### Step 4: Expose Update Events Through the Preload

Following the pattern established in rung 3, expose only what the renderer needs:

```js
// preload.js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('updater', {
  onAvailable:   (cb) => ipcRenderer.on('update:available',   (_, data) => cb(data)),
  onProgress:    (cb) => ipcRenderer.on('update:progress',    (_, data) => cb(data)),
  onDownloaded:  (cb) => ipcRenderer.on('update:downloaded',  (_, data) => cb(data)),
  onError:       (cb) => ipcRenderer.on('update:error',       (_, data) => cb(data)),
  startDownload: ()   => ipcRenderer.invoke('update:start-download'),
  install:       ()   => ipcRenderer.invoke('update:install'),
});
```

### Step 5: Build the Update UI in the Renderer

A minimal but complete update banner:

```js
// renderer.js
const banner = document.getElementById('update-banner');
const progressEl = document.getElementById('update-progress');
const restartBtn = document.getElementById('restart-btn');

window.updater.onAvailable(({ version }) => {
  banner.textContent = `Version ${version} is available.`;
  banner.querySelector('#download-btn').style.display = 'inline';
});

document.getElementById('download-btn').addEventListener('click', () => {
  window.updater.startDownload();
  banner.textContent = 'Downloading update…';
});

window.updater.onProgress(({ percent }) => {
  progressEl.textContent = `${percent}%`;
});

window.updater.onDownloaded(({ version }) => {
  banner.textContent = `Version ${version} ready.`;
  restartBtn.style.display = 'inline';
  progressEl.textContent = '';
});

restartBtn.addEventListener('click', () => {
  window.updater.install();
});

window.updater.onError(({ message }) => {
  banner.textContent = `Update failed: ${message}`;
});
```

### Step 6: Publish a Release

Build and publish in one command (GitHub example — requires `GH_TOKEN` env var set to a Personal Access Token with `repo` scope):

```bash
GH_TOKEN=ghp_xxxx npm run dist -- --publish always
```

This builds the app, signs it, generates `latest.yml` (with SHA-512 hash), and uploads both the installer and the YAML to a new GitHub Release draft. After inspecting the release, mark it as published.

> For the generic/S3 provider, `electron-builder` uploads files to your bucket. Configure credentials via environment variables (e.g., `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) or a provider-specific config block. Consult the current electron-builder docs for your provider — credential fields vary.

### Step 7: Bump the Version and Publish an Update

Change `version` in `package.json` (e.g., `1.0.0` → `1.1.0`), make any code change, rebuild and publish:

```bash
npm version minor   # bumps package.json, creates git tag
GH_TOKEN=ghp_xxxx npm run dist -- --publish always
```

Now run your installed `1.0.0` app. Within the check interval (or immediately if you call `checkForUpdates()` on app ready), it will discover `1.1.0` in `latest.yml`, download it, and surface the "restart to update" prompt.

### Step 8: Verify the Upgrade

After clicking "Restart to Update":
1. The app quits.
2. The installer runs silently (on Windows, a Squirrel updater; on macOS, a zip extract).
3. The app relaunches.
4. Call `app.getVersion()` in main and confirm it returns `1.1.0`.
5. Check that the signature on the installed binary is still valid (on macOS: `codesign --verify --deep --strict /Applications/YourApp.app`; on Windows: right-click the .exe → Properties → Digital Signatures).

---

## Produce the Artifact

Below is a self-contained update module you can drop into any `electron-builder` project. Save it as `src/main/updater.js` and call `initUpdater(mainWindow)` from `main.js` after the window is created.

```js
// src/main/updater.js
// Auto-update module for electron-updater.
// Assumes: contextBridge API named 'updater' is exposed via preload.
// Verify event names and config options against current electron-updater docs.

const { ipcMain } = require('electron');
const { autoUpdater } = require('electron-updater');

const CHECK_INTERVAL_MS = 4 * 60 * 60 * 1000; // 4 hours

function initUpdater(mainWindow, options = {}) {
  const {
    channel = 'latest',
    autoDownload = false,
    logger = console,
  } = options;

  autoUpdater.logger = logger;
  autoUpdater.autoDownload = autoDownload;
  autoUpdater.channel = channel;

  // --- Event forwarding to renderer ---

  autoUpdater.on('checking-for-update', () => {
    logger.info('[updater] checking-for-update');
  });

  autoUpdater.on('update-available', (info) => {
    logger.info('[updater] update-available', info.version);
    safeSend(mainWindow, 'update:available', { version: info.version, releaseNotes: info.releaseNotes });
  });

  autoUpdater.on('update-not-available', (info) => {
    logger.info('[updater] update-not-available', info.version);
  });

  autoUpdater.on('download-progress', (progress) => {
    safeSend(mainWindow, 'update:progress', {
      percent: Math.round(progress.percent),
      transferred: progress.transferred,
      total: progress.total,
      bytesPerSecond: progress.bytesPerSecond,
    });
  });

  autoUpdater.on('update-downloaded', (info) => {
    logger.info('[updater] update-downloaded', info.version);
    safeSend(mainWindow, 'update:downloaded', { version: info.version });
  });

  autoUpdater.on('error', (err) => {
    logger.error('[updater] error', err.message);
    safeSend(mainWindow, 'update:error', { message: err.message });
  });

  // --- IPC handlers ---

  ipcMain.handle('update:start-download', async () => {
    try {
      await autoUpdater.downloadUpdate();
    } catch (err) {
      logger.error('[updater] download failed', err.message);
      throw err; // surfaces to renderer via rejected promise
    }
  });

  ipcMain.handle('update:install', () => {
    // isSilent: true on Windows = no UAC prompt if possible
    // isForceRunAfter: true = relaunch even if the user did not explicitly ask
    autoUpdater.quitAndInstall(/* isSilent */ false, /* isForceRunAfter */ true);
  });

  ipcMain.handle('update:check', () => {
    return autoUpdater.checkForUpdates();
  });

  // --- Initial check + interval ---

  autoUpdater.checkForUpdates().catch((err) => {
    logger.warn('[updater] initial check failed:', err.message);
  });

  const interval = setInterval(() => {
    autoUpdater.checkForUpdates().catch((err) => {
      logger.warn('[updater] periodic check failed:', err.message);
    });
  }, CHECK_INTERVAL_MS);

  // Clean up on window close
  mainWindow.on('closed', () => clearInterval(interval));
}

function safeSend(win, channel, data) {
  if (win && !win.isDestroyed()) {
    win.webContents.send(channel, data);
  }
}

module.exports = { initUpdater };
```

Companion preload additions (merge into your existing preload):

```js
// In preload.js — merge into your contextBridge.exposeInMainWorld call

updater: {
  onAvailable:   (cb) => ipcRenderer.on('update:available',  (_, d) => cb(d)),
  onProgress:    (cb) => ipcRenderer.on('update:progress',   (_, d) => cb(d)),
  onDownloaded:  (cb) => ipcRenderer.on('update:downloaded', (_, d) => cb(d)),
  onError:       (cb) => ipcRenderer.on('update:error',      (_, d) => cb(d)),
  check:         ()   => ipcRenderer.invoke('update:check'),
  startDownload: ()   => ipcRenderer.invoke('update:start-download'),
  install:       ()   => ipcRenderer.invoke('update:install'),
},
```

---

## Pitfalls

### 1. Testing auto-update on a dev build

**Problem:** `electron-updater` refuses to check for updates when running from `npm start` (i.e., the app is not packaged). It detects `app.isPackaged === false` and no-ops. You call `checkForUpdates()` and nothing happens.

**Fix:** Use `autoUpdater.forceDevUpdateConfig = true` to bypass the packaged check during development. You also need a `dev-app-update.yml` file at the project root that mirrors your production `electron-builder` publish config. This file tells the updater where to look. Never ship this file in production; add it to `.gitignore` if it contains credentials.

```yaml
# dev-app-update.yml
provider: generic
url: https://updates.yourapp.com/releases
```

### 2. Calling `quitAndInstall()` too aggressively

**Problem:** You call `autoUpdater.quitAndInstall()` immediately in the `update-downloaded` handler without asking the user. The app abruptly quits mid-work, destroying unsaved state. Users are angry.

**Fix:** Never auto-quit without user confirmation. Store a flag (`updateReady = true`) when `update-downloaded` fires, surface a non-intrusive banner or badge, and only call `quitAndInstall()` when the user explicitly clicks "Restart Now" — or offer "Update on next launch" and call it in the `before-quit` handler.

```js
app.on('before-quit', () => {
  if (updateReady) {
    autoUpdater.quitAndInstall(false, false);
  }
});
```

### 3. Forgetting to handle errors

**Problem:** The network is down, the bucket is inaccessible, the YAML is malformed. `electron-updater` emits `error` but you have no listener. In some configurations this throws an unhandled rejection that crashes the main process.

**Fix:** Always attach an `error` handler. Log it, notify the renderer with a non-alarming message ("Could not check for updates — will try again later"), and move on. Update failures should be silent degradations, not crashes.

### 4. Publishing without code signing

**Problem:** You publish `latest.yml` and the installer, but your build is unsigned. On macOS, `electron-updater` downloads the update but when it tries to replace the app bundle, Gatekeeper blocks it — or worse, the user sees a quarantine dialog. On Windows, SmartScreen warns "Unknown publisher" on every install.

**Fix:** Never publish an update without a valid, trusted code-signing certificate. macOS requires Developer ID Application signing plus notarization. Windows requires an EV or OV Authenticode certificate. See rung 8. There is no workaround — signing is the integrity anchor for the entire update chain.

### 5. Hardcoding the update URL in the binary

**Problem:** You hardcode `https://updates.myapp.com/releases` in your main process source. A year later you migrate your CDN and the URL changes. All installed copies of the app now fetch from a dead URL and auto-update is permanently broken for every user on the old version.

**Fix:** The update URL is read from the `app-update.yml` file that `electron-builder` embeds in your app's resources directory at build time (generated from your `publish` config). Do not duplicate it in code. If you need runtime URL selection (e.g., different URLs per environment), use `autoUpdater.setFeedURL()` — but do this carefully and document it clearly.

### 6. Staged rollout percentage drift

**Problem:** You set `stagingPercentage: 10`, watch for problems, then update to `50`. A user who was excluded at 10% is now included at 50%, which is correct — but a user who already downloaded (but not installed) the update at 10% may see confusing behavior if you pull the release.

**Fix:** Treat staged rollout as a one-way ratchet: increase the percentage over time, never decrease it once the update is live. If a critical bug is found, publish a new, fixed version at a low percentage rather than withdrawing the current one. "Rolling back" a release by lowering `stagingPercentage` leads to version confusion and is not reliable.

### 7. Not testing the full installed flow

**Problem:** You test auto-update by running from source with `forceDevUpdateConfig`, conclude it works, and ship. The first real users report that clicking "Restart to Update" does nothing, or the app relaunches at the old version.

**Fix:** At least once per release cycle, do a full end-to-end test:
  1. Install version N from a built installer on a clean machine or VM.
  2. Publish version N+1.
  3. Launch the installed N, wait for the update to be detected and downloaded.
  4. Click "Restart to Update."
  5. Confirm the relaunched app reports version N+1.
  6. Verify code-signing on the newly installed binary.

This test cannot be faked with `npm start`.

### 8. Linux: no Squirrel, no auto-apply

**Problem:** On Linux, `electron-updater` can detect and download an update, but there is no equivalent to Squirrel's silent install. Applying an update requires the user to run a new installer (`.deb`, `.rpm`, `.AppImage`) manually — or your code explicitly replaces the AppImage file.

**Fix:** For AppImage targets, `electron-updater` can overwrite the AppImage file in-place before relaunching. This is the closest Linux gets to a seamless update. For `.deb`/`.rpm` packages, defer to the system package manager (`apt`, `dnf`) and use your update check only to notify the user that a new package is available in your repository. Document this difference clearly in your release notes. Do not promise "automatic update" to Linux users running `.deb`/`.rpm` installs.

---

## Terms Used

**`autoUpdater`** — The built-in Electron module (wrapping Squirrel) for checking and applying updates. Typically replaced in production by `electron-updater` for broader platform support and richer API.

**`electron-updater`** — The third-party update library in the `electron-builder` ecosystem. Provides cross-platform update support, delta updates, staged rollouts, and a comprehensive event API.

**Feed** — A structured file (typically YAML) hosted at a known URL that describes the latest available release. `electron-updater` fetches this to determine whether an update is available.

**`latest.yml`** — The default feed filename for the `latest` release channel. Contains version, installer filename, SHA-512 hash, and optionally a cryptographic signature.

**Provider** — The hosting backend for update artifacts. Examples: GitHub Releases, generic S3/CDN, Keygen, Hazel.

**Channel** — A named release stream (e.g., `latest`, `beta`, `alpha`). Each channel has its own feed file. Installed copies subscribe to exactly one channel.

**Staged rollout** — Releasing an update to a percentage of the installed base first, then gradually widening. Controlled via `stagingPercentage` in the feed YAML.

**`stagingPercentage`** — A field in the feed YAML. `electron-updater` generates a stable random number per installation and compares it against this value. Installations outside the percentage see `update-not-available`.

**Delta update** — An update that downloads only the binary diff between the installed and new version, rather than the full installer. Requires `.blockmap` files published alongside the installer.

**`app-update.yml`** — A file embedded in the packaged app's resources directory by `electron-builder`. Contains the publish provider config so the running app knows where to check for updates.

**`dev-app-update.yml`** — A local file used during development to configure the update feed URL when running unpackaged. Required when `forceDevUpdateConfig = true`.

**`quitAndInstall()`** — The method that triggers the update swap: quits the running app, runs the downloaded installer, and (optionally) relaunches.

**`update-downloaded` event** — Fired by `electron-updater` when the downloaded installer has passed SHA-512 hash verification and is ready to be applied.

**Squirrel** — The native update framework on macOS and Windows that Electron's built-in `autoUpdater` wraps. `electron-updater` delegates to Squirrel internally on those platforms.

**Blockmap** — A metadata file published alongside each installer. Enables `electron-updater` to download only changed binary blocks rather than the entire installer.

---

## Going Deeper

**Verify feed format details against current docs** — The exact YAML fields (`sha512`, `releaseDate`, `stagingPercentage`, signature fields) and provider configuration options change between `electron-builder` major versions. Before shipping, read the current `electron-updater` and your chosen provider's documentation line by line. This is not a "probably fine from memory" area — a single wrong field name silently breaks update detection.

**Logging with `electron-log`** — Auto-update failures in production are nearly impossible to diagnose without logs. `electron-log` writes to platform-appropriate log directories (e.g., `~/Library/Logs/YourApp/` on macOS, `%APPDATA%\YourApp\logs\` on Windows). Integrate it from day one and ship the log file path in your support documentation.

**Rollback strategy** — `electron-updater` has no built-in rollback mechanism. Design a rollback story before you need one: keep the previous release's artifacts on your CDN, maintain a `rollback.yml` feed that an operator can swap in for `latest.yml`, and test the rollback path the same way you test the upgrade path.

**Release notes in the prompt** — The `UpdateInfo` object passed to `update-available` includes `releaseNotes` if you populate them in your GitHub Release or YAML. Surface these in your update dialog so users understand what they are getting before they agree to restart.

**Update analytics** — Knowing which version your users are running, how quickly they adopt updates, and where in the update funnel they drop off is critical for a healthy distribution. Instrument `update-available`, `update-downloaded`, and the restart confirmation click. Even a simple counter per version in your analytics pipeline tells you whether staged rollout is working.

**Next rung — Rung 10: Architect Level** — Rung 9 closes the distribution loop. Rung 10 pulls back to the full picture: how does auto-update interact with your security threat model? What happens if the update feed is compromised? How do you reason about main-process memory and IPC performance at scale across a large installed base? Rung 10 is where you stop thinking feature by feature and start thinking about the entire system as a security and performance surface.
