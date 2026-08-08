# Releases, Source Maps, and Debug IDs
> **Make the stack trace readable**: Wire your build pipeline so production errors resolve to real source lines, not minified gibberish.

**Tier:** Intermediate  ·  **Lesson handle:** Take a minified production build with an unreadable stack trace, set up source map upload with Debug IDs via the bundler plugin or sentry-cli in your build step, and produce a deployed error whose stack trace resolves to your original source lines.

---

## Intuition

Imagine a library where every book has had its chapters scrambled, the table of contents removed, and every character's name replaced with a three-letter code. A librarian could technically hand you the right book, but you still could not read it.

That is exactly what a production JavaScript bundle does to your source code. The bundler (Vite, webpack, esbuild, whatever you use) takes your beautifully named functions and turns them into something like:

```
at n (a.min.js:1:24850)
at r.default (a.min.js:1:31204)
at Object.exports.run (a.min.js:1:8917)
```

Three frames. Three useless addresses. The error happened, Sentry captured it faithfully, and you still have no idea what broke.

Source maps are the Rosetta Stone for this problem. A source map is a JSON file that records the exact correspondence between every character in the minified output and its original location in your source. If you have the source map, you can reverse the transformation and see:

```
at parseUserInput (src/utils/validation.ts:42:8)
at UserForm.handleSubmit (src/components/UserForm.tsx:87:12)
at Object.exports.run (src/app.ts:15:3)
```

Now you know where to look.

The remaining question is: **how does Sentry know which source map goes with which minified file?** That pairing problem is what this lesson is actually about, and it is harder than it sounds. The answer has evolved: Sentry now uses **Debug IDs**, a deterministic unique identifier embedded in both the built file and its companion source map, so the pairing happens by identity rather than by naming convention or release version. That shift — from fragile name-matching to deterministic ID-matching — is the core idea of this rung.

---

## What's actually happening

### The pipeline from source to resolved stack trace

Understanding the full chain makes every configuration decision obvious.

**Step 1: Your bundler transforms source → bundle + source map.**
When you run `npm run build`, your bundler processes your TypeScript/JSX/modern-JS source files and emits:
- One or more minified bundle files (e.g., `assets/index-BxK92jPQ.js`)
- Companion source map files (e.g., `assets/index-BxK92jPQ.js.map`)

Each source map contains a `mappings` field — a VLQ-encoded string that maps every generated character position back to a line and column in the original file, plus a `sources` array listing the original filenames and optionally their full content.

**Step 2: An error fires in the browser/server.**
The Sentry SDK captures the exception. The stack trace it captures is the raw JavaScript engine stack — minified addresses like `a.min.js:1:24850`. Sentry ships this event to your project.

**Step 3: Sentry attempts to resolve the stack trace.**
When Sentry receives the event, it looks up its stored artifacts to find a source map that corresponds to each stack frame. This lookup is the crux of the pairing problem.

**Step 4 (old way): Release + URL matching.**
The traditional approach: when you upload source maps, you tag them with a release name and the URL path at which the bundle will be served (e.g., `~/static/js/main.abc123.js`). When an error arrives tagged with the same release name, Sentry matches frame URLs against the stored artifact URLs.

This breaks constantly because:
- The URL you upload under must exactly match the URL in the stack frame, including protocol, host, and path.
- If your CDN URL, `publicPath`, or asset hash changes, nothing matches.
- If you forget to pass `release` consistently in the SDK init, events and artifacts live in different namespaces.
- Silent failures: if matching fails, Sentry shows the minified trace with no error — you only discover the problem when you go looking.

**Step 5 (new way): Debug ID matching.**
Debug IDs eliminate the URL dependency entirely. Here is how they work:

1. During the build, a plugin (or `sentry-cli`) generates a globally unique, deterministic identifier — a UUID — for each output bundle file. "Deterministic" means the same source content produces the same ID across machines and build runs, which matters for reproducible builds.

2. The plugin injects a special comment into the bundle file:
   ```js
   //# debugId=6a8d3c2e-4f1b-4a9c-8e7d-1b2c3d4e5f6a
   ```

3. The plugin also writes the same UUID into the source map file as a top-level `debugId` field:
   ```json
   { "version": 3, "debugId": "6a8d3c2e-4f1b-4a9c-8e7d-1b2c3d4e5f6a", ... }
   ```

4. When an error fires in the browser, the Sentry SDK reads the `//# debugId=` comment from the loaded script and includes the Debug ID in the event payload.

5. When Sentry processes the event, it looks up its artifact store by Debug ID instead of by URL. The match is exact and unambiguous.

No URL alignment needed. No release name synchronization. The map and the bundle are paired by a shared identity that was baked in at build time.

```mermaid
sequenceDiagram
    participant Bundler as Bundler + Sentry Plugin
    participant Files as dist/ output
    participant Sentry as Sentry (Artifact Bundles)
    participant Browser as Browser (SDK)

    Bundler->>Files: Emit bundle.js and bundle.js.map
    Bundler->>Files: Inject the same debugId UUID into both
    Bundler->>Sentry: Upload artifact bundle, keyed by debugId
    Browser->>Browser: Error thrown, SDK reads the debugId comment
    Browser->>Sentry: Event includes the debugId
    Sentry-->>Browser: Match debugId to stored source map, resolve stack trace
```
*Pairing happens by shared identity baked in at build time, not by matching URLs or release names.*

### Releases still matter — for a different job

With Debug IDs handling the pairing problem, you might wonder whether releases are still needed. They are, for two separate jobs:

1. **Release Health (rung 5):** Crash-free session rates, adoption curves, and deploy gating all require the concept of a release version. You cannot say "this version made things worse" without a version identifier.

2. **Suspect Commits:** When Sentry knows a release was built from a specific range of commits, it can identify which commit likely introduced a newly appearing issue. This is called suspect-commit attribution, and it is one of the most practically valuable features in Sentry. For it to work, you must associate commits with the release at deploy time.

Debug IDs and releases are not alternatives to each other — they are complementary. Debug IDs handle source map pairing; releases handle version context.

### Artifact Bundles

When you upload source maps via a bundler plugin or `sentry-cli sourcemaps upload`, Sentry stores them as **Artifact Bundles** — zip archives keyed by their contained Debug IDs. You can see these bundles in your project under **Settings → Source Maps → Artifact Bundles**. Sentry retains artifact bundles as long as the Debug IDs they contain are actively being used for event processing; IDs that have gone unused for approximately 90 days become eligible for expiry (check current docs for the exact retention policy, as it can vary by plan).

---

## The workflow (copy this)

This procedure covers a Vite project. Webpack and Rollup follow the same pattern with their respective plugins — differences are noted inline.

### Prerequisites

- A Sentry project with an auth token that has **Project: Read & Write** and **Release: Admin** scopes (or an Organization-level token)
- `sentry-cli` installed globally or as a dev dependency: `npm install --save-dev @sentry/cli`
- Your Sentry `org` slug and `project` slug (visible in your project's DSN URL)

---

### 1. Install the bundler plugin

**Vite:**
```bash
npm install --save-dev @sentry/vite-plugin
```

**Webpack:**
```bash
npm install --save-dev @sentry/webpack-plugin
```

**Rollup / esbuild / Next.js / SvelteKit / Remix:** Sentry publishes first-party plugins for all of these under the `@sentry/` npm scope. Check the Sentry docs for your specific framework.

---

### 2. Configure your bundler to emit source maps

The plugin uploads source maps, but your bundler has to generate them first.

**Vite (`vite.config.ts`):**
```ts
export default defineConfig({
  build: {
    sourcemap: true,   // emit .map files alongside bundles
  },
  // ... plugins added next
});
```

**Webpack (`webpack.config.js`):**
```js
module.exports = {
  devtool: 'source-map',   // full, separate source maps
  // ...
};
```

Avoid `inline-source-map` or `eval-source-map` for production — these embed the map in the bundle (bloating it) and are not what Sentry's upload tooling expects.

---

### 3. Add the Sentry plugin to your build config

**Vite (`vite.config.ts`):**
```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { sentryVitePlugin } from '@sentry/vite-plugin';

export default defineConfig({
  build: {
    sourcemap: true,
  },
  plugins: [
    react(),
    // Sentry plugin must come LAST
    sentryVitePlugin({
      org: process.env.SENTRY_ORG,          // your org slug
      project: process.env.SENTRY_PROJECT,  // your project slug
      authToken: process.env.SENTRY_AUTH_TOKEN,
      // Optional: attach a release version for release health + suspect commits
      release: {
        name: process.env.SENTRY_RELEASE,   // e.g., your git SHA or semver
        setCommits: {
          auto: true,   // auto-detect commits from the local git tree
        },
        deploy: {
          env: process.env.DEPLOY_ENV ?? 'production',
        },
      },
      // sourcemaps block is optional — defaults handle most cases
      sourcemaps: {
        // filesToDeleteAfterUpload: ['./dist/**/*.map'],  // delete maps post-upload
      },
    }),
  ],
});
```

**Critical:** Place the Sentry plugin **after** all other plugins. Vite processes plugins in order; if another plugin runs after Sentry it may regenerate bundles without the injected Debug ID comments.

**Webpack (`webpack.config.js`):**
```js
const { sentryWebpackPlugin } = require('@sentry/webpack-plugin');

module.exports = {
  devtool: 'source-map',
  plugins: [
    sentryWebpackPlugin({
      org: process.env.SENTRY_ORG,
      project: process.env.SENTRY_PROJECT,
      authToken: process.env.SENTRY_AUTH_TOKEN,
      release: {
        name: process.env.SENTRY_RELEASE,
        setCommits: { auto: true },
      },
    }),
  ],
};
```

---

### 4. Set up environment variables

Never hardcode the auth token. For local development, create a `.env.sentry-build-plugin` file in your project root (the plugin reads this automatically):

```
SENTRY_AUTH_TOKEN=sntrys_your_token_here
SENTRY_ORG=your-org-slug
SENTRY_PROJECT=your-project-slug
SENTRY_RELEASE=1.0.0
```

Add `.env.sentry-build-plugin` to `.gitignore` — it contains a secret.

For CI/CD (GitHub Actions, CircleCI, etc.), inject these as environment secrets instead.

---

### 5. Initialize the SDK with a matching release name

In your application code, pass the same release identifier to the Sentry SDK:

```ts
import * as Sentry from '@sentry/browser';   // or @sentry/react, @sentry/node, etc.

Sentry.init({
  dsn: 'https://your-dsn@o0.ingest.sentry.io/0',
  release: import.meta.env.SENTRY_RELEASE,   // must match what the plugin uses
  environment: import.meta.env.DEPLOY_ENV ?? 'production',
});
```

The release name in SDK init ties events to the release record. Debug IDs handle source map pairing independently, but the release name is what makes release health and suspect commits work.

---

### 6. Run a production build and verify

```bash
npm run build
```

You should see output from the Sentry plugin similar to:

```
[Sentry] Injecting debug IDs into source maps...
[Sentry] Uploading source maps to Sentry...
[Sentry] Successfully uploaded source maps for release 1.0.0
```

Open any `.js` file in your `dist/` folder and search for `debugId` — you should find the injected comment. Open the companion `.map` file and verify it contains a `"debugId"` field at the top level.

---

### 7. (Optional) Delete source maps after upload

You do not want your `.map` files served publicly — they expose your original source. The plugin's `filesToDeleteAfterUpload` option handles this:

```ts
sourcemaps: {
  filesToDeleteAfterUpload: ['./dist/**/*.map'],
},
```

Alternatively, configure your CDN/web server to block `*.map` requests. Do one or the other — Sentry has already received the maps via the upload; your users do not need them.

---

### 8. Trigger an error and confirm resolution

Deploy, then deliberately trigger an error (or use the test error from rung 1). Open the issue in Sentry. The stack frames should now show:

- Original file paths (`src/components/UserForm.tsx`)
- Real line and column numbers
- The surrounding source lines in the code viewer

If you still see minified frames, jump to the Pitfalls section below.

---

### The sentry-cli alternative path (no bundler plugin)

Some setups — TypeScript compiled with `tsc`, legacy build pipelines, server-side Node bundles — do not use a bundler plugin. For these, use `sentry-cli` directly in three explicit steps:

**Step A — Inject Debug IDs:**
```bash
sentry-cli sourcemaps inject ./dist
```
This walks every `.js` file in `./dist`, generates a Debug ID for each, injects the `//# debugId=` comment, and updates the companion `.map` file with the matching `debugId` field. Run this **before** deploying.

**Step B — Upload the artifacts:**
```bash
sentry-cli sourcemaps upload \
  --org $SENTRY_ORG \
  --project $SENTRY_PROJECT \
  --release $SENTRY_RELEASE \
  ./dist
```

**Step C — (Optional) Create/finalize the release and associate commits:**
```bash
# Create the release record
sentry-cli releases new $SENTRY_RELEASE \
  --org $SENTRY_ORG \
  --project $SENTRY_PROJECT

# Associate commits
sentry-cli releases set-commits $SENTRY_RELEASE \
  --org $SENTRY_ORG \
  --auto

# Mark it deployed
sentry-cli releases deploys $SENTRY_RELEASE new \
  --env production \
  --org $SENTRY_ORG
```

The bundler plugins do all of this automatically. Prefer the plugin path when you have one.

---

## Produce the artifact

Below is a minimal, complete Vite + React setup you can drop into a fresh project. Fill in your values where marked.

**Project layout:**
```
my-app/
├── .env.sentry-build-plugin        ← your secret, gitignored
├── vite.config.ts
├── src/
│   └── main.tsx
└── package.json
```

**`.env.sentry-build-plugin`** (fill in your values):
```
SENTRY_AUTH_TOKEN=sntrys_YOUR_TOKEN_HERE
SENTRY_ORG=YOUR_ORG_SLUG
SENTRY_PROJECT=YOUR_PROJECT_SLUG
SENTRY_RELEASE=1.0.0
```

**`vite.config.ts`** (complete, working):
```ts
import { defineConfig, loadEnv } from 'vite';
import react from '@vitejs/plugin-react';
import { sentryVitePlugin } from '@sentry/vite-plugin';

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '');

  return {
    build: {
      sourcemap: true,
    },
    plugins: [
      react(),
      sentryVitePlugin({
        org: env.SENTRY_ORG,
        project: env.SENTRY_PROJECT,
        authToken: env.SENTRY_AUTH_TOKEN,
        release: {
          name: env.SENTRY_RELEASE,
          setCommits: { auto: true },
          deploy: { env: 'production' },
        },
        sourcemaps: {
          filesToDeleteAfterUpload: ['./dist/**/*.map'],
        },
      }),
    ],
  };
});
```

**`src/main.tsx`** (SDK init with matching release):
```tsx
import * as Sentry from '@sentry/react';

Sentry.init({
  dsn: 'https://YOUR_DSN@o0.ingest.sentry.io/YOUR_PROJECT_ID',
  release: import.meta.env.VITE_SENTRY_RELEASE,
  environment: 'production',
});

// Trigger a test error to verify resolution
setTimeout(() => {
  throw new Error('L04 source map verification error');
}, 2000);
```

Note: Vite exposes env vars to client code only with the `VITE_` prefix. Add `VITE_SENTRY_RELEASE=1.0.0` to your `.env` (not the `.env.sentry-build-plugin` file, which is build-tool-only). The plugin reads from `SENTRY_RELEASE`; the runtime code reads from `VITE_SENTRY_RELEASE`. Both should have the same value.

**GitHub Actions CI job** (shows the full CI/CD pattern):
```yaml
name: Build and upload source maps

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      SENTRY_AUTH_TOKEN: ${{ secrets.SENTRY_AUTH_TOKEN }}
      SENTRY_ORG: ${{ secrets.SENTRY_ORG }}
      SENTRY_PROJECT: ${{ secrets.SENTRY_PROJECT }}
      SENTRY_RELEASE: ${{ github.sha }}
      VITE_SENTRY_RELEASE: ${{ github.sha }}

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0    # full history required for set-commits --auto

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm ci
      - run: npm run build   # plugin runs during build, uploads source maps
      - run: npx @sentry/cli releases deploys $SENTRY_RELEASE new --env production
```

`fetch-depth: 0` is required for `set-commits --auto` to walk commit history. A shallow clone (`fetch-depth: 1`) causes the commit association step to fail silently.

---

## Pitfalls

### Pitfall 1: Source maps uploaded, frames still minified

**What you see:** The Artifact Bundles page shows a successful upload, but the issue detail still shows `a.min.js:1:24850`.

**Most common cause:** The Sentry SDK is not including a Debug ID in the event. This happens when:
- The bundler plugin did not run (e.g., you ran `vite dev` instead of `vite build`, or the plugin was skipped in CI)
- The plugin ran but was positioned before another plugin that re-emitted the bundle without the injected comment

**Fix:** Confirm the plugin ran during the build (look for its log output). Open any bundle in `dist/` and grep for `debugId` — it must be present. Re-order plugins so Sentry's plugin is last.

---

### Pitfall 2: Plugin runs in development mode, uploads nothing

**What you see:** Running the dev server triggers Sentry plugin warnings or errors.

**The reality:** The Sentry bundler plugins intentionally do nothing in watch/dev mode. They only activate during a production build. This is correct behavior. You should never see uploads during `vite dev`.

**Fix:** No fix needed — this is by design. Only run production builds to test source map upload.

---

### Pitfall 3: Auth token committed to source control

**How it happens:** Setting `authToken: 'sntrys_...'` directly in `vite.config.ts` instead of reading from an environment variable.

**Fix:** Always read from `process.env.SENTRY_AUTH_TOKEN` or use the `.env.sentry-build-plugin` file (which the plugin reads automatically). Add `.env.sentry-build-plugin` to `.gitignore`. Rotate the token immediately if it has been committed.

---

### Pitfall 4: Source maps served publicly

**What you see:** Users (or attackers) can fetch `https://yourapp.com/assets/index-BxK92jPQ.js.map` and read your original source.

**Fix:** Either use `filesToDeleteAfterUpload` in the plugin config (deletes maps from the build output after upload), or configure your web server / CDN to return 404 for `*.map` requests. Do not skip this step in production.

---

### Pitfall 5: Release name mismatch between SDK and plugin

**What you see:** Release health and suspect commits do not work. Events appear without a release association, or appear under a different release than the one with source maps.

**How it happens:** `SENTRY_RELEASE` in the build env is `abc1234` but the runtime SDK reads `VITE_SENTRY_RELEASE` which was not set, defaulting to `undefined`.

**Fix:** Ensure both the build-time plugin and the runtime SDK receive the same release string. A reliable pattern is to set `release: process.env.npm_package_version` in both places (reads from `package.json`), or to use the git SHA and ensure it is available at both build time and runtime (baked in as a `VITE_` env var during the build).

---

### Pitfall 6: Shallow git clone breaks commit association

**What you see:** `sentry-cli releases set-commits --auto` exits with an error about no commits found, or associates zero commits.

**How it happens:** CI runs `actions/checkout` with its default `fetch-depth: 1`, giving only the tip commit.

**Fix:** Set `fetch-depth: 0` in your checkout action to get full history. This is required for `--auto` to find the commit range since the previous release.

---

### Pitfall 7: Using the old `//# sourceMappingURL=` approach and expecting Debug ID behavior

**What you see:** Stack traces resolve inconsistently — sometimes correctly, sometimes not, depending on whether release names happen to match.

**How it happens:** You uploaded source maps using the legacy `sentry-cli releases files` command (the old approach), not `sentry-cli sourcemaps upload`. The old upload path does not inject or use Debug IDs.

**Fix:** Switch to the current bundler plugin or the two-step `sentry-cli sourcemaps inject && sentry-cli sourcemaps upload` workflow. The Sentry docs label the old approach "Legacy Uploading Methods" — treat this label as a warning sign. If you see `releases files` in your pipeline, it is time to migrate.

---

### Pitfall 8: Forgetting that Debug ID injection must happen before deploy

The `sentry-cli sourcemaps inject` step mutates the actual `.js` files you deploy. If you inject after deploying (or after the files are baked into a Docker image), the running code will not contain the `//# debugId=` comment, and Sentry will not include a Debug ID in captured events.

**Fix:** Inject → upload → deploy, in that order. With the bundler plugin, injection happens automatically during the build step, so this is only an issue with the manual `sentry-cli` path.

---

## Terms used

**Source map**
A JSON file that records the character-by-character mapping between transformed/minified output and the original source code. Enables Sentry (and browser DevTools) to reverse the minification transformation.

**Debug ID**
A globally unique UUID embedded in both a minified bundle file (as a `//# debugId=` comment) and its companion source map (as a `debugId` top-level field). Sentry uses this shared identifier to pair events with the correct source map, replacing the older URL-based matching approach.

**Artifact Bundle**
The zip archive format Sentry uses to store uploaded source maps. An artifact bundle is indexed by the Debug IDs of the files it contains, enabling O(1) lookup at event-processing time. Visible in Sentry under Settings → Source Maps → Artifact Bundles.

**Release**
A named version identifier (e.g., a git SHA, semver string, or build number) that associates a set of events, source maps, and commits with a specific deployment. Required for release health tracking and suspect-commit attribution, but now decoupled from source map pairing (Debug IDs handle that).

**Release Health**
Sentry's tracking of crash-free session and user rates per release — covered in depth in rung 5. Requires the `release` field to be set consistently in the SDK.

**Suspect Commits**
When commits are associated with a release, Sentry performs a diff analysis to identify which commit likely introduced a new issue, based on which files appear in both the stack trace and the changed files list. Requires commit association via `sentry-cli releases set-commits` or the plugin's `setCommits` option.

**Artifact Bundle retention**
Sentry retains uploaded artifact bundles as long as their Debug IDs are actively processing events; after a period of inactivity (check current docs for the exact window) they become eligible for expiry. This means very old releases stop being resolvable, which is generally acceptable.

**`sentry-cli sourcemaps inject`**
The `sentry-cli` subcommand that walks a directory of built files, generates a Debug ID for each `.js` file, injects the `//# debugId=` comment into the JS, and updates the companion `.map` file. Must be run before deployment.

**`sentry-cli sourcemaps upload`**
The `sentry-cli` subcommand that bundles and ships the inject-ed source files and source maps to Sentry as an artifact bundle. Separate from `inject` so you can run them at different stages of a pipeline.

**Weak release association**
The mechanism by which artifact bundles uploaded with Debug IDs can be optionally associated with a release name without requiring it for pairing. This gives you release context (useful for dashboards and suspect commits) without making the source map lookup depend on the release string being correct.

**`publicPath`**
The URL prefix your web server uses to serve built assets (e.g., `https://cdn.example.com/assets/`). With the old URL-matching approach, this had to be set exactly in both the bundler and the upload command. Debug IDs eliminate this dependency.

---

## Going deeper

**Verify your upload:** In Sentry, navigate to Settings → Projects → your project → Source Maps → Artifact Bundles. Each entry shows the bundle hash, the upload time, and which releases it is weakly associated with. Click into a bundle to see the individual files and their Debug IDs. Cross-reference these IDs with the comments in your built `.js` files to confirm the chain is intact.

**Multi-dist builds:** If you build separate bundles for different targets (e.g., modern/legacy, or multiple deployment regions), each bundle gets its own Debug ID. Upload each output directory separately. The `dist` option (`--dist` in `sentry-cli`, `release.dist` in the plugin) lets you label them so Sentry can differentiate events from each.

**Framework-specific guides:** Sentry publishes dedicated source-map documentation for Next.js (`@sentry/nextjs` handles upload automatically via `withSentryConfig`), SvelteKit, Remix, and others. If you are using a framework wrapper, start with the framework guide — the wrapping SDK often handles source map upload with less manual configuration than a bare Vite/webpack setup.

**What comes next:** Once your stack traces resolve to real source lines, you can start asking a more interesting question: not just *what* broke, but *which release broke it*, and *whether this version is making your users' experience better or worse overall*. That is the domain of **Release Health** — rung 5 picks up exactly here, turning Sentry from a graveyard of stack traces into a deploy-gating signal.
