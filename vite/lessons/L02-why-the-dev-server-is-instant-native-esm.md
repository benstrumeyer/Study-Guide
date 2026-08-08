# Why the Dev Server Is Instant: Native ESM

> **Serve, don't bundle**: Vite hands your source files directly to the browser as ES modules, transforming each file only the moment the browser asks for it — so startup time stays flat no matter how large the project grows.

**Tier:** Beginner  ·  **Lesson handle:** Open the Network tab on a running dev server, watch individual module requests stream in as ESM, navigate to a route and observe new modules load on demand — then explain why startup time stays flat as the codebase grows.

---

## Intuition

Imagine you run a library. You have 50,000 books on the shelves.

A traditional bundler is like a librarian who, every morning before opening, photocopies every single book, staples the pages together into one enormous stack, and hands that stack to every patron who walks in. When someone just wants chapter three of one novel, they still wait for the whole stack to be assembled first. Add more books and opening time gets longer and longer.

Vite is a librarian who opens the doors immediately. The shelves are the source files — they are already there. When a patron (the browser) asks for a specific book (a module), the librarian fetches just that one, makes any quick edits the patron needs (TypeScript → JavaScript, JSX → JS), and hands it over. Nobody waits for the other 49,999 books.

That is the entire headline difference:

- **Old model (webpack, Parcel, Rollup dev mode):** bundle everything first, then serve.
- **Vite model:** serve immediately, transform on demand as requests arrive.

Because Vite does zero up-front work proportional to project size, the cold-start time does not grow as your codebase grows. A 20-file app and a 2,000-file app start at essentially the same speed.

---

## What's actually happening

### Why native ESM makes this possible

Modern browsers — every evergreen browser shipping today — understand the `import` / `export` syntax natively. When they see:

```html
<script type="module" src="/src/main.tsx"></script>
```

they fetch that file over HTTP, parse its `import` statements, and fire off additional HTTP requests for each dependency, recursively. The browser is its own dependency resolver. No bundler needed.

This is the **ES Module (ESM)** specification, standardized in ES2015 and supported natively in browsers since around 2018. The key properties that matter here:

- Modules are fetched by URL.
- Each module is its own file (or a URL that responds with module code).
- The browser discovers what to fetch lazily, as it parses each file.
- Dynamic `import()` defers loading until that code path executes.

Vite plants its dev server between the browser and your file system. Every file the browser requests arrives at Vite's HTTP server, gets any necessary transform applied (`.ts` → `.js`, `.jsx` → `.js`, `.css` → a JS module that injects a `<style>` tag, etc.), and is sent back as valid ESM. The browser never sees TypeScript or JSX — it sees clean JavaScript — but Vite never touched a file the browser didn't ask for.

### The transform pipeline, one request at a time

Here is the per-request path in plain terms:

1. **Browser requests a file** — e.g., `GET /src/components/Button.tsx`.
2. **Vite intercepts** the request in its Connect-based middleware stack.
3. **Plugin pipeline runs** — Vite's plugin system applies `resolveId`, `load`, and `transform` hooks. For a `.tsx` file this means esbuild strips TypeScript types and compiles JSX.
4. **Transformed module returned** — the browser receives plain JavaScript with `import` statements rewritten to browser-valid paths (e.g., bare `react` becomes `/node_modules/.vite/deps/react.js`).
5. **Browser parses imports, fires more requests** — for each `import` in the file, steps 1–4 repeat for that dependency.

The crucial insight: steps 1–5 run *only for files the browser actually requests*. If you have 300 components and the current route mounts 12 of them, Vite transforms 12. The other 288 are never touched.

```mermaid
sequenceDiagram
    participant Browser
    participant Vite as Vite Dev Server
    participant Plugins as Plugin Pipeline<br/>(resolveId, load, transform)

    Browser->>Vite: GET /src/components/Button.tsx
    Vite->>Plugins: run resolveId, load, transform
    Plugins-->>Vite: plain JS, imports rewritten
    Vite-->>Browser: transformed module
    Browser->>Vite: GET /src/utils/format.ts (discovered import)
    Vite->>Plugins: run resolveId, load, transform
    Plugins-->>Vite: plain JS
    Vite-->>Browser: transformed module
```
*Each import the browser parses fires a new request — only requested files are ever transformed.*

### Why this was not viable in 2015

Native ESM has been in the spec for a decade, but two things blocked this approach for a long time:

1. **Browser support** was incomplete until roughly 2018–2019.
2. **Request waterfalls** — a deep dependency tree means many sequential HTTP round-trips. This is tolerable in development on localhost (sub-millisecond RTT) but would be unusable in production over a real network.

Vite targets the **development experience only** with the unbundled ESM approach. For production it uses Rolldown (the Rust-based bundler introduced in Vite 8) to produce a properly bundled, optimized output. The dev server and the production bundler are two distinct tools with different goals. (More on the production side in L06.)

### The esbuild role in the transform

Vite uses **esbuild** — a Go-based JavaScript/TypeScript compiler — to run per-request transforms. esbuild is dramatically faster than Babel-based alternatives because it is compiled to native code and processes transforms in parallel. Stripping TypeScript types and compiling JSX from a single file takes single-digit milliseconds. That is why the on-demand model feels instant even when the transform does real work.

Note that esbuild handles *syntax transforms* (TypeScript, JSX, modern JS syntax) during development. It is not doing module bundling in the dev server. Bundling — combining many files into fewer files — is the Rolldown/Rollup job at build time.

### What "bundle-then-serve" looked like and why it got slow

To really appreciate Vite's model, understand what webpack (and friends) had to do:

1. Read `entry.js`.
2. Recursively find every `require()` / `import` in every file reachable from it.
3. Run each file through its configured loaders (Babel, ts-loader, css-loader, etc.).
4. Stitch all transformed modules into one or more bundles in memory.
5. Write bundles to a virtual file system.
6. Start the HTTP server.
7. *Now* the browser can load the app.

Steps 1–6 happen in serial for every cold start, and step 2's crawl touches every module even if you only open one route. With 200 modules this takes a couple of seconds. With 2,000 modules it can take tens of seconds. Webpack added caching and incremental builds to mitigate this, but the ceiling was always "time proportional to graph size."

Vite's cold start skips the graph crawl entirely. Nothing is pre-processed. The ceiling is "time to bind a port and load the plugin config," which is measured in milliseconds regardless of project size.

---

## The workflow (copy this)

Do this with the project you scaffolded in L01. If you skipped L01, create one now:

```bash
npm create vite@latest my-esm-lab -- --template react-ts
cd my-esm-lab
npm install
npm run dev
```

**Step 1 — Open the browser and DevTools together.**

Navigate to `http://localhost:5173` (or whatever port Vite printed). Open DevTools (`F12` / `Cmd+Option+I`). Click the **Network** tab. Make sure the filter is set to **All** (or **JS**). Clear the log (the circle-with-line icon).

**Step 2 — Hard-refresh to see the full cold start.**

Press `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac) to force a reload with no cache. Watch the Network tab fill up.

**Step 3 — Observe individual module requests.**

You will see a waterfall of requests with URLs like:

```
/src/main.tsx
/src/App.tsx
/src/App.css?direct
/@react-refresh
/node_modules/.vite/deps/react.js
/node_modules/.vite/deps/react-dom_client.js
```

These are separate HTTP requests — one per module. The browser is fetching each file individually. Click on `/src/main.tsx` and look at the **Response** tab. You will see plain JavaScript with `import` statements, not TypeScript. Vite transformed it on the fly.

**Step 4 — Observe the type attribute on the script tag.**

In DevTools, go to the **Elements** tab and find the `<script>` tag Vite injected in `<head>`. It will read:

```html
<script type="module" src="/@vite/client"></script>
```

The `type="module"` attribute is what tells the browser to treat this as ESM and to follow `import` statements natively.

**Step 5 — Simulate lazy loading (route-level demand).**

Open `src/App.tsx` in your editor and add a dynamic import that fires on a button click:

```tsx
// src/App.tsx — add this inside the component
const [BigThing, setBigThing] = React.useState<React.FC | null>(null);

async function loadLazy() {
  const mod = await import('./LazyComponent');
  setBigThing(() => mod.default);
}
```

Create the file:

```tsx
// src/LazyComponent.tsx
export default function LazyComponent() {
  return <p>I was loaded on demand.</p>;
}
```

Add a button that calls `loadLazy()`. Back in the browser, clear the Network tab, then click the button. Watch a single new request appear: `/src/LazyComponent.tsx`. That file was never fetched until this moment — exactly the on-demand model in action.

**Step 6 — Time the dev server restart.**

Stop the dev server (`Ctrl+C`) and restart it (`npm run dev`). Note the milliseconds printed in the terminal. Then add 30 empty `.ts` files to `src/` (a quick shell loop does it) and restart again. The startup time should be essentially unchanged, because Vite never reads those files until the browser asks.

```bash
# PowerShell
1..30 | ForEach-Object { New-Item "src/dummy$_.ts" -ItemType File }
```

Restart and compare. The timing barely moves.

---

## Produce the artifact

After completing the workflow above, fill in this analysis template in a comment block at the top of `src/main.tsx`. This is the artifact that proves you internalized the lesson:

```ts
/*
 * NATIVE ESM OBSERVATION LOG
 *
 * 1. Number of separate HTTP requests on cold load:  ___
 *
 * 2. URL of the main entry module:  ___
 *
 * 3. What does Vite return when I request /src/App.tsx?
 *    (TypeScript? Plain JS? Something else?)  ___
 *
 * 4. When did /src/LazyComponent.tsx appear in the Network tab?
 *    (On page load? On button click?)  ___
 *
 * 5. In my own words: why does adding 30 empty .ts files not
 *    slow down Vite's startup?
 *
 *    ___________________________________________________
 *    ___________________________________________________
 *
 * 6. Why can't this unbundled approach be used in production?
 *
 *    ___________________________________________________
 *    ___________________________________________________
 */
```

A correct answer to question 5 will mention that Vite does not crawl or process files at startup, only on request. A correct answer to question 6 will mention network round-trip waterfalls from deep dependency trees over a real (non-localhost) connection.

---

## Pitfalls

### Pitfall 1 — Confusing the dev server model with the production model

**Mistake:** Assuming "Vite doesn't bundle" means you ship unbundled ESM to users.

**Fix:** Vite's dev server is unbundled. `npm run build` produces a fully bundled output via Rolldown. The two modes have different goals. Never ship the dev server output to production.

### Pitfall 2 — Thinking every file is served as-is

**Mistake:** Believing Vite just does a naive file serve and the browser reads `.tsx` directly.

**Fix:** Browsers cannot parse TypeScript or JSX. Vite applies a transform chain (via esbuild and the plugin pipeline) to every file before sending it. The result is always valid JavaScript. What Vite skips is *bundling*, not *transforming*.

### Pitfall 3 — Misreading the pre-bundled deps as "bundled app"

**Mistake:** Seeing `/node_modules/.vite/deps/react.js` in the Network tab and concluding Vite did a bundle step at startup.

**Fix:** Dependencies from `node_modules` are pre-bundled by Vite at first start and cached on disk. This is a separate optimization for deps — it collapses packages that ship as many small CommonJS files (a request waterfall) into a single ESM file. Your own source code is never pre-bundled. The pre-bundling step is covered in detail in L03.

### Pitfall 4 — Expecting instant HMR to mean instant full-page reload

**Mistake:** Editing a file and being surprised the whole page doesn't reload — or confused when only part of the UI updates.

**Fix:** Vite uses Hot Module Replacement (HMR), which pushes a WebSocket message to the browser telling it to re-fetch just the changed module (or a small set of related modules). This is a feature, not a bug. The browser does not reload the page; it surgically replaces the changed module in memory. Full-reload only happens when no HMR boundary can be found. HMR internals are covered in L08.

### Pitfall 5 — Forgetting `type="module"` means strict mode and deferred execution

**Mistake:** Importing a script that relies on `document.write` or top-level `var` leaking onto `window`, then being confused when it breaks.

**Fix:** All ES modules run in strict mode automatically and have their own scope. Variables declared at the top level of a module are not global. Scripts with `type="module"` are also deferred by default (equivalent to `defer`). These are ES module semantics, not Vite quirks — keep them in mind when integrating legacy scripts.

### Pitfall 6 — Looking for a `bundle.js` in the dev server output

**Mistake:** Running `npm run dev`, then trying to find a bundled file on disk to inspect.

**Fix:** There is no bundle file during development. The "output" exists only as HTTP responses served in memory. To see the bundled output, run `npm run build` — that writes real files to `dist/`.

---

## Terms used

**ES Module (ESM)**
The standardized JavaScript module system (`import` / `export` syntax) defined in ES2015 (ES6). Natively supported by all modern browsers. Files are fetched by URL; the browser resolves the dependency graph by parsing `import` statements.

**`type="module"`**
The HTML `<script>` attribute that tells the browser to treat the script as an ES module. Enables native `import` parsing, enforces strict mode, and defers execution by default.

**Native ESM**
ESM handled directly by the browser's built-in module loader, without any bundler processing. Vite's dev server exploits this to serve source files without bundling them first.

**On-demand transform**
Vite's pattern of running the plugin/transform pipeline for a module only when the browser requests that module's URL. Transforms are never applied speculatively to files that haven't been requested.

**Bundle-then-serve**
The traditional webpack/Parcel dev model: the bundler processes and combines all modules into a bundle file before the dev server can respond to any browser request. Cold-start time scales with graph size.

**Serve-then-transform-on-demand**
Vite's dev model: the server starts immediately and transforms each file only when a browser request arrives for it. Cold-start time is independent of project size.

**Cold start**
The time from running `npm run dev` (or equivalent) to the browser being able to receive the first response. In bundle-then-serve this includes bundling time; in Vite it is only server boot time.

**esbuild**
A JavaScript/TypeScript compiler and bundler written in Go. Vite uses it in the dev server for per-request transforms (TypeScript stripping, JSX compilation). It is extremely fast because it runs native compiled code and parallelizes work. Distinct from Rolldown, which handles production bundling.

**Rolldown**
The Rust-based bundler used by Vite for production builds (introduced in Vite 8). It replaced Rollup as the default build engine. Rolldown is not used in the dev server — it appears only in `npm run build`. Check the current Vite docs for the latest specifics.

**Waterfall (request waterfall)**
A chain of HTTP requests where each request can only start after the previous one finishes (because the import is discovered by parsing the previous response). A deep dependency tree without bundling creates long waterfalls that are acceptable on localhost but costly in production.

**Dynamic import (`import()`)**
A runtime expression that fetches and evaluates a module lazily, only when that line of code executes. Vite serves dynamically imported modules on demand — they are not fetched at page load.

**HMR (Hot Module Replacement)**
A mechanism where the dev server pushes only the changed module to the browser over a WebSocket, allowing the app to update without a full page reload. Built on the same ESM model — only changed modules are re-fetched. Covered in depth in L08.

**Pre-bundling**
Vite's startup step that converts `node_modules` dependencies from CommonJS to ESM and collapses large packages into single files to prevent request waterfalls from deps. Applied only to deps, not to your source. Covered in L03.

---

## Going deeper

**Immediately relevant — read the official "Why Vite" page.** The Vite documentation at `vite.dev/guide/why` spells out the two problems (slow server start, slow HMR) with diagrams that exactly match what you saw in the Network tab. Reading it now will cement the mental model with the Vite team's own framing.

**Next rung (L03): Dependency Pre-Bundling and the Cache.** You noticed that deps came from `/node_modules/.vite/deps/` rather than `/node_modules/` directly. That path is Vite's pre-bundle cache — a separate optimization pass that runs on deps at startup so that source-file on-demand serving can work cleanly alongside CommonJS packages. L03 explains why deps need different treatment, how to control the pre-bundle step, and what changed when Rolldown took over the pre-bundler role from esbuild in Vite 8.
