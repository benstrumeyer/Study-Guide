# Packaging and Distribution: electron-builder, Installers, and Signing
> **From source to shelf**: Turn your working Electron app into a signed installer a real user can download and run.

**Tier:** Advanced  ·  **Lesson handle:** Configure electron-builder to produce a signed installer for at least one platform from a clean checkout — correct app id and metadata, asar packaging, and a documented signing step — and verify the installed app launches outside the dev environment.

---

## Intuition

Imagine you have baked the world's best cake in your home kitchen. It tastes perfect when you eat it right there, surrounded by all your familiar equipment, the right ambient temperature, your own oven calibrated just so. Now a friend asks you to ship it across the country. That is an entirely different problem. The cake needs to be boxed, sealed, labeled, inspected by food safety regulators, and wrapped in packaging that survives a courier truck.

Distributing an Electron app is exactly that transition. `npm start` is eating the cake at home. Packaging is boxing it. Code signing and notarization are the food-safety inspection. An installer is the shipping container.

Each step in the chain exists for a reason. The packaging step bundles your source, Node modules, and Electron's own Chromium+Node binary into a self-contained directory that runs without any development tools installed. The asar archive compresses that source into a single file so users do not see thousands of raw `.js` files on their filesystem. The code signature tells the operating system that a real, identified developer built this binary and that it has not been tampered with since. The installer takes that signed, packaged directory and writes it to the user's machine in the correct platform-native way — a `.dmg` drag-to-Applications on macOS, an NSIS or Squirrel `.exe` on Windows, a `.deb` or `.AppImage` on Linux.

Skip any step and something breaks: unsigned macOS apps are quarantined by Gatekeeper; unsigned Windows apps trigger SmartScreen warnings that most users abort on; unpackaged source leaks implementation details and loads slowly. The whole chain is mandatory for a trustworthy, installable app.

---

## What's actually happening

### electron-builder's job

`electron-builder` is the community standard tool for this pipeline. It does several distinct things in sequence when you run `electron-builder build`:

1. **Compiles/transpiles** (optional, if you've set up a `beforeBuild` hook or a separate build step).
2. **Installs production dependencies only** into a temporary staging area, rebuilding any native addons for the target platform and architecture.
3. **Packs source into an `.asar` archive** (by default). This archive is a tar-like, read-only virtual filesystem that Electron can open natively — it is not a real directory on disk.
4. **Copies Electron's pre-built binaries** (downloaded and cached from GitHub releases) into the output directory, embedding your app.
5. **Signs** the resulting binary and all bundled helpers (on macOS and Windows) using your certificates.
6. **Wraps everything in a platform installer** — `.dmg` + `.zip` for macOS, NSIS `.exe` for Windows, `.deb`/`.rpm`/`.AppImage` for Linux.
7. **Notarizes** (macOS only, as a separate async step) by uploading the signed app to Apple's servers and stapling the ticket.

The configuration lives in `package.json` under a `"build"` key, or in a standalone `electron-builder.yml` / `electron-builder.json5` file. Both are equivalent; the `package.json` approach is more common for smaller projects.

```mermaid
flowchart TD
  A["Install production deps<br/>rebuild native addons"] --> B["Pack source into .asar archive"]
  B --> C["Copy Electron's prebuilt binaries"]
  C --> D["Sign binary and helpers"]
  D --> E["Wrap in platform installer<br/>(dmg, NSIS exe, deb/AppImage)"]
  E --> F["Notarize (macOS only)"]
```

*What one `electron-builder build` invocation does, in order.*

### The asar archive

`.asar` files deserve their own paragraph because they cause the single most common packaging bug.

An `.asar` is a flat virtual filesystem. Electron's `fs` module can read files inside it transparently — `fs.readFileSync('resources/app.asar/main.js')` just works. But native modules that call into actual OS filesystem APIs cannot. Any native `.node` addon, any file that needs to be written at runtime, any file that a child process executes directly — all of these must be **excluded from asar** and placed in an `app.asar.unpacked` directory alongside it. electron-builder handles this via the `asarUnpack` config key.

Similarly, if your app reads its own source to do something clever (self-patching, dynamic `require` of arbitrary paths), that will break inside asar. Design around it.

### Native dependency rebuilds

If your app uses a native Node addon (sqlite3, better-sqlite3, sharp, canvas, etc.), the `.node` binary compiled during `npm install` targets your development machine's Node version and architecture. Inside an Electron app, the native addon must target Electron's embedded Node ABI — a different version. electron-builder uses `@electron/rebuild` (formerly `electron-rebuild`) to recompile native addons against the correct headers before packaging. This happens automatically if you have configured electron-builder correctly, but it requires the native build toolchain (`Xcode` on macOS, `Visual Studio Build Tools` on Windows, `build-essential` on Linux) to be present.

### Code signing: why the OS enforces it

Modern operating systems treat unsigned executables as presumptively hostile:

- **macOS Gatekeeper** blocks any app that is not signed by an Apple-registered Developer ID certificate. Even if the user clicks through the warning, on Apple Silicon, unsigned apps may simply not run. Notarization — submitting the signed app to Apple's servers for malware scanning and receiving a ticket stapled to the binary — is an additional requirement for distribution outside the Mac App Store.
- **Windows SmartScreen** shows a full-screen blue warning for unsigned `.exe` installers. The warning disappears only after enough users have run the same signed binary to build reputation with Microsoft. Without a signature, this warning is permanent and most users will not proceed.
- **Linux** distributions do not enforce signing at the OS level in the same way, but package repositories (`.deb` for apt, `.rpm` for dnf) sign their repository metadata, and AppImage supports optional signing.

A code signing certificate is not the same as a TLS certificate. On macOS you need an **Apple Developer ID Application** certificate (requires a paid Apple Developer Program membership). On Windows you need a **Code Signing Certificate** from a CA in Microsoft's trusted list — traditionally OV (Organization Validation) or EV (Extended Validation) certificates; EV certificates skip the SmartScreen reputation-building period. The exact requirements, costs, and enrollment steps change; **verify the current requirements in Apple's and Microsoft's developer documentation before you start**.

### Notarization on macOS

Notarization is a two-phase process:
1. You submit the signed `.dmg` or `.zip` to Apple's notary service (via `notarytool` or electron-builder's built-in support) using your Apple ID credentials or an App Store Connect API key.
2. Apple's servers scan the submission and, if it passes, return a notarization ticket.
3. You staple that ticket to the `.dmg` so users can verify notarization offline.

electron-builder can do steps 1–3 automatically if you supply the right credentials. The submission is asynchronous — it can take anywhere from under a minute to several minutes. **Treat notarization time as part of your release pipeline's wall-clock cost.**

---

## The workflow (copy this)

These steps assume a project that already runs under `npm start`. Adjust paths to match your structure.

### 1. Install electron-builder

```bash
npm install --save-dev electron-builder
```

Add convenience scripts to `package.json`:

```json
"scripts": {
  "start": "electron .",
  "build": "electron-builder build --publish never"
}
```

`--publish never` prevents accidental uploads during local builds. You will override this in CI.

### 2. Add the build configuration

In `package.json`, add a `"build"` key (or create `electron-builder.yml`):

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "main": "src/main.js",
  "build": {
    "appId": "com.yourcompany.myapp",
    "productName": "My App",
    "copyright": "Copyright © 2025 Your Name",
    "files": [
      "src/**/*",
      "assets/**/*",
      "node_modules/**/*",
      "package.json"
    ],
    "asar": true,
    "asarUnpack": [
      "node_modules/sharp/**/*",
      "node_modules/better-sqlite3/**/*"
    ],
    "mac": {
      "target": [{ "target": "dmg", "arch": ["arm64", "x64"] }],
      "category": "public.app-category.productivity",
      "hardenedRuntime": true,
      "gatekeeperAssess": false,
      "entitlements": "build/entitlements.mac.plist",
      "entitlementsInherit": "build/entitlements.mac.plist"
    },
    "win": {
      "target": [{ "target": "nsis", "arch": ["x64"] }],
      "signingHashAlgorithms": ["sha256"]
    },
    "linux": {
      "target": ["AppImage", "deb"],
      "category": "Utility"
    },
    "nsis": {
      "oneClick": false,
      "allowToChangeInstallationDirectory": true
    }
  }
}
```

Key fields to get right:
- `appId` — reverse-domain format, unique, used by auto-updater and OS for app identity. **Do not change this after shipping.**
- `productName` — what users see in Finder, taskbar, etc.
- `files` — glob patterns for what to include. Be deliberate: excluding test files and dev-only assets reduces installer size.
- `asar: true` — almost always what you want.
- `asarUnpack` — list native addons and runtime-written files here.

### 3. Create the macOS entitlements file

macOS requires an entitlements plist when using hardened runtime. Create `build/entitlements.mac.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>com.apple.security.cs.allow-jit</key>
    <true/>
    <key>com.apple.security.cs.allow-unsigned-executable-memory</key>
    <true/>
    <key>com.apple.security.cs.disable-library-validation</key>
    <true/>
  </dict>
</plist>
```

Chromium's JIT compiler requires `allow-jit`. The exact set of entitlements you need depends on your app's capabilities — check Apple's current documentation for the full list and what each enables.

### 4. Set up signing credentials as environment variables

**Never commit credentials to version control.** electron-builder reads signing configuration from environment variables:

**macOS:**
```bash
# Export the Developer ID Application certificate from Keychain as a .p12
# Then base64-encode it:
base64 -i DeveloperID.p12 | pbcopy

export CSC_LINK="data:application/x-pkcs12;base64,<paste>"
export CSC_KEY_PASSWORD="your-p12-password"
export APPLE_ID="you@example.com"
export APPLE_APP_SPECIFIC_PASSWORD="xxxx-xxxx-xxxx-xxxx"
export APPLE_TEAM_ID="XXXXXXXXXX"
```

**Windows (on a Windows machine or CI):**
```bash
# Similarly export the .pfx certificate:
export CSC_LINK="path/to/cert.pfx"   # or base64 data URI
export CSC_KEY_PASSWORD="your-pfx-password"
```

In CI (GitHub Actions, etc.), store these as encrypted repository secrets.

### 5. Run a build

```bash
npm run build
```

Output lands in `dist/`. Inspect it:

```
dist/
  My App-1.0.0.dmg          ← macOS installer
  My App-1.0.0-arm64.dmg    ← macOS Apple Silicon installer
  My App Setup 1.0.0.exe    ← Windows NSIS installer
  my-app-1.0.0.AppImage     ← Linux portable
  my-app_1.0.0_amd64.deb   ← Linux deb package
  mac-arm64/
    My App.app/             ← the actual .app bundle (also present)
  win-unpacked/             ← unpacked Windows build (useful for testing)
```

### 6. Verify the installed app launches outside dev

Do not test by double-clicking `dist/mac-arm64/My App.app` from Finder while in your project directory. That still has access to your local `node_modules`. Instead:

1. Install from the `.dmg` — drag to `/Applications`.
2. Open from `/Applications`.
3. Confirm it launches and the core features work.
4. On Windows, run the NSIS installer, then launch from Start Menu.
5. On Linux, `chmod +x` the `.AppImage` and run it from a different directory.

If the app fails to launch from the installed location, the most common culprits are:
- A path computed relative to `__dirname` that breaks inside asar.
- A native module not listed in `asarUnpack`.
- A missing file that was excluded from the `files` glob.

### 7. Document the signing step in your repo

Add a `RELEASING.md` or a section in your existing docs that describes:
- Which certificate type is required for each platform.
- Which environment variables must be set before `npm run build`.
- How to export the certificate from Keychain / Windows Certificate Store.
- The notarization step and expected turnaround time.

This documentation is the difference between "only one person can ship" and "any team member can ship."

---

## Produce the artifact

Here is a minimal but complete `electron-builder.yml` (equivalent to the JSON above, preferred by many teams for readability) and accompanying CI snippet. Fill in your values where indicated.

**`electron-builder.yml`:**

```yaml
appId: com.yourcompany.myapp
productName: My App
copyright: "Copyright © 2025 Your Name"

files:
  - src/**/*
  - assets/**/*
  - node_modules/**/*
  - package.json

asar: true
asarUnpack:
  - "node_modules/better-sqlite3/**/*"

mac:
  target:
    - target: dmg
      arch:
        - arm64
        - x64
  category: public.app-category.productivity
  hardenedRuntime: true
  gatekeeperAssess: false
  entitlements: build/entitlements.mac.plist
  entitlementsInherit: build/entitlements.mac.plist
  notarize:
    teamId: ${APPLE_TEAM_ID}

win:
  target:
    - target: nsis
      arch:
        - x64

linux:
  target:
    - AppImage
    - deb
  category: Utility

nsis:
  oneClick: false
  allowToChangeInstallationDirectory: true

publish:
  provider: github
  releaseType: release
```

**`.github/workflows/release.yml` (abbreviated):**

```yaml
name: Release

on:
  push:
    tags:
      - "v*"

jobs:
  build:
    strategy:
      matrix:
        os: [macos-latest, windows-latest, ubuntu-latest]
    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: "20"

      - run: npm ci

      - name: Build and publish
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          CSC_LINK: ${{ secrets.CSC_LINK }}
          CSC_KEY_PASSWORD: ${{ secrets.CSC_KEY_PASSWORD }}
          APPLE_ID: ${{ secrets.APPLE_ID }}
          APPLE_APP_SPECIFIC_PASSWORD: ${{ secrets.APPLE_APP_SPECIFIC_PASSWORD }}
          APPLE_TEAM_ID: ${{ secrets.APPLE_TEAM_ID }}
        run: npm run build -- --publish always
```

What this does: on every tag push matching `v*`, build the app on all three platforms in parallel, sign and notarize, and upload the artifacts to a GitHub Release. The `publish: github` config in `electron-builder.yml` tells it where to upload; `GH_TOKEN` authorizes the upload.

**`build/entitlements.mac.plist`** — see the file in step 3 above. Commit this to version control; it is not a secret.

---

## Pitfalls

### 1. Wrong `appId` or `productName` after shipping

The `appId` is baked into the OS's understanding of your app's identity. On macOS it ends up in the bundle's `Info.plist`. On Windows it is used by the installer to find the previous installation. If you change it between versions, the update system will not recognize the old installation, and users may end up with two copies. **Set it once, set it correctly, never change it.**

Fix: treat `appId` like a database schema — migration is painful. Choose the reverse-domain form of a domain you own before your first release.

### 2. Native module not in `asarUnpack`, app crashes on launch

Symptom: the app starts fine in development, but immediately crashes or shows an error about a missing native binding after installing from the `.dmg` or `.exe`.

Fix: add the native module's directory to `asarUnpack`. For example:
```yaml
asarUnpack:
  - "node_modules/sharp/**/*"
```
electron-builder will place these files in `app.asar.unpacked/` next to `app.asar`, and Electron knows to look there.

### 3. `__dirname` paths break inside asar

Code like `path.join(__dirname, '../assets/icon.png')` works in development. Inside asar, `__dirname` resolves to a path *within* the asar archive. If you then pass that path to a native API that tries to `open()` the file on the real filesystem, it fails — the file is inside a virtual archive, not on disk.

Fix: for files that need to be accessible to native APIs, place them in `resources/` via the `extraResources` config key and access them via `process.resourcesPath`:
```js
const iconPath = path.join(process.resourcesPath, 'icon.png');
```
Or exclude them from asar via `asarUnpack`.

### 4. Signing credentials not set, build silently skips signing

electron-builder will complete the build without signing if credentials are not present, unless you explicitly enable `"forceCodeSigning": true`. An unsigned build looks fine locally but will be blocked on the user's machine.

Fix: add `"forceCodeSigning": true` to your build config. This makes the build fail loudly rather than produce an unsigned artifact. In local development where you do not have certs, you can override with `--config.mac.identity=null` to explicitly opt out.

### 5. Notarization times out in CI

The notarization submission is an HTTP call to Apple's servers with an asynchronous polling loop. If Apple's servers are slow, the CI job may hit its timeout.

Fix: configure a longer timeout in your CI job. electron-builder's `notarize` config has a `timeout` option — check current docs for the parameter name and unit. Alternatively, structure your pipeline so that notarization is a separate job that can retry independently.

### 6. Windows build on macOS cross-compilation fails for native modules

electron-builder can produce a Windows `.exe` from a macOS machine for pure-JS apps. As soon as you have a native addon, cross-compilation breaks — the native build toolchain needs to target the correct OS.

Fix: build Windows targets on a Windows runner (GitHub Actions `windows-latest`). The matrix strategy in the CI snippet above handles this correctly.

### 7. `files` glob includes dev-only files, installer is gigantic

If you use a wildcard like `**/*` without exclusions, your installer will include `node_modules/.cache`, test fixtures, large dev assets, etc.

Fix: be explicit. List only the directories your production app actually needs. Use electron-builder's `ignore` patterns or adjust `files` globs. Measure installer size before and after each dependency you add — it is easy for installers to balloon to hundreds of MB.

### 8. Forgetting to update `version` in `package.json` before building

The installer filename, the auto-updater feed, and the About dialog all derive from `package.json`'s `version`. Shipping two releases with the same version breaks the auto-updater.

Fix: automate version bumping as part of your release process (`npm version patch/minor/major` or a release tool like `standard-version` / `release-it`). Tie your CI trigger to a git tag that matches the version.

---

## Terms used

**asar** — Electron's proprietary archive format (similar conceptually to a `.tar` but with fast random-access). Your app's source is packed into `app.asar` at build time and read transparently at runtime. Native files that cannot live inside it go into `app.asar.unpacked/`.

**asarUnpack** — An electron-builder config key listing glob patterns of files that should be extracted from the asar archive and placed in `app.asar.unpacked/` so native code can access them on the real filesystem.

**appId** — The unique reverse-domain identifier for your app (e.g., `com.acme.myapp`). Used by the OS, the installer, and the auto-updater to identify your application across versions. Do not change after shipping.

**productName** — The human-readable name displayed in Finder, taskbar, Start Menu, etc. Can be changed between versions; does not break updater identity.

**code signing** — Attaching a cryptographic signature (backed by a CA-issued certificate) to a binary so the OS and the user can verify the publisher's identity and confirm the binary has not been modified.

**Developer ID Application certificate** — The Apple-issued certificate required to sign macOS apps for distribution outside the Mac App Store. Requires a paid Apple Developer Program membership.

**Code Signing Certificate (Windows)** — A certificate from a Microsoft-trusted CA that allows you to sign Windows executables and installers. OV or EV type; EV skips SmartScreen reputation building.

**Gatekeeper** — macOS's mechanism that checks the signature and notarization status of downloaded apps before allowing them to run.

**notarization** — Apple's additional requirement beyond code signing: you submit the signed `.dmg` or `.zip` to Apple's servers, they scan it, and return a ticket you staple to the binary. Required for macOS distribution since macOS Catalina.

**stapling** — Embedding the notarization ticket into the `.dmg` so users can verify notarization offline without querying Apple's servers.

**SmartScreen** — Windows Defender's mechanism that warns users about unsigned or low-reputation executables.

**hardened runtime** — A macOS security mode that restricts an app from using potentially dangerous runtime behaviors (JIT compilation, loading unsigned libraries, etc.) unless explicitly granted via entitlements. Required for notarization.

**entitlements** — A macOS plist file listing the capabilities your app needs that would otherwise be blocked by hardened runtime (e.g., `com.apple.security.cs.allow-jit` for Chromium's JIT).

**NSIS** — Nullsoft Scriptable Install System. The most common Windows installer format used by electron-builder. Produces a single `.exe` that installs the app into Program Files.

**AppImage** — A Linux distribution format that packages the app and all its dependencies into a single executable file that runs on most Linux distributions without installation.

**@electron/rebuild** — A tool (formerly `electron-rebuild`) that recompiles native Node addons against Electron's embedded Node ABI headers. electron-builder invokes it automatically during packaging when native modules are present.

**forceCodeSigning** — An electron-builder config flag that causes the build to fail if signing credentials are not present, rather than silently producing an unsigned binary.

**CSC_LINK / CSC_KEY_PASSWORD** — Environment variables electron-builder reads for the code signing certificate path/data and its password. Never commit these values.

**publish provider** — electron-builder's mechanism for uploading release artifacts. `github` uploads to GitHub Releases and generates the update feed consumed by the auto-updater in rung 9.

---

## Going deeper

Now that your app can be installed by a real user, the logical next problem is keeping that installed app up to date without asking users to manually download a new installer every time you ship a fix. That is what rung 9 covers.

**What to study next:**

- The electron-builder documentation for your target platform's signing options — certificate types, the `mac.identity` vs `mac.notarize` config split, and Windows EV certificate hardware token requirements. These details change; always read the current docs rather than tutorials.
- `electron-updater`, the companion package to electron-builder that reads the update feed generated by `--publish always`. Understanding the `latest.yml` / `latest-mac.yml` files that electron-builder produces will make rung 9 much clearer.
- The concept of **universal macOS binaries** — a single `.dmg` containing both `arm64` and `x64` slices — and when to prefer separate per-arch builds versus a universal binary. electron-builder supports both via the `universal` target.
- **Delta updates**: electron-updater can produce binary diffs so users only download what changed, not the full installer. This is configured at publish time and has implications for how you structure your asar output.

**Bridge to rung 9:** The `publish` key in your `electron-builder.yml` does two jobs — it uploads the installer *and* generates a feed file (`latest.yml`) that the running app polls to discover new versions. Rung 9 picks up exactly there: how the installed app reads that feed, downloads the update in the background, and presents a safe restart-to-upgrade flow to the user without destroying their trust.
