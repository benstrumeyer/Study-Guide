---
title: "L01 — Scaffold and Run Your First Vite App"
series: "Vite — Frontend Build Tool"
rung: 1
tier: Beginner
tags: [vite, build-tools, frontend, beginner]
created: 2026-06-13
---

# Scaffold and Run Your First Vite App

> **One tool, two hats**: Vite is a dev server *and* a bundler — understanding that distinction is the entire mental model for this lesson.

**Tier:** Beginner · **Lesson handle:** Scaffold a project with `npm create vite@latest`, pick a framework template, run `npm run dev` to see HMR live, then `npm run build` and `npm run preview` to serve the built output — and articulate in one sentence why dev and build behave differently.

---

## Intuition

Picture a restaurant kitchen. During service, a skilled chef cooks each dish to order the moment a ticket comes in — fast, fresh, nothing pre-made sitting under a lamp. That is your **dev server**: it responds to exactly what the browser asks for, right now, on demand.

At the end of the night, the same kitchen shifts into **meal-prep mode** for the catering van: every dish is assembled, optimized, vacuum-sealed, and boxed for efficient delivery to a venue that has no kitchen of its own. That is your **production build**: a self-contained bundle of optimized files that any static file server can hand to any browser.

Vite is both the chef *and* the meal-prep crew. `npm run dev` is dinner service. `npm run build` is the catering run. `npm run preview` is the chef tasting the boxed meal to make sure it survived packaging.

The other key intuition: **`index.html` is the entry point, not a JavaScript file.** Almost every older bundler (Webpack, Parcel, Rollup) traditionally took a JS file as its starting point and discovered HTML as a downstream artifact. Vite inverts this. It starts from `index.html`, finds the `<script type="module">` tags inside it, and traces the module graph outward from there. This feels obvious once you see it, but it is a genuine architectural choice that shapes everything else about how Vite works.

---

## What's actually happening

### Vite 8 and the engine underneath

As of **Vite 8** (released March 2026), Vite ships with **Rolldown** as its single, unified, Rust-based bundler for both dependency pre-bundling and the production build. Earlier versions used esbuild for the dev-time pre-bundling step and Rollup for the production build — two separate engines, two separate configurations to reconcile. Vite 8 consolidates them into Rolldown, which is API-compatible with the Rollup plugin ecosystem but significantly faster (benchmark results in the range of 10–30× faster builds have been reported; check the [official Vite 8 release notes](https://vite.dev/blog/announcing-vite8) for current figures).

For this lesson, the engine change is background knowledge. The commands, the project structure, and the three npm scripts all look exactly the same as they did in Vite 5 or 6. Rolldown is doing more of the work under the hood, invisibly.

### `create-vite` — the scaffolding tool

`create-vite` is a standalone npm package (not bundled inside Vite itself) that generates a minimal project skeleton from a named template. Using `npm create vite@latest` runs the latest published version of that package through npm's `create-*` convention — no global install needed.

The templates it knows about (as of the current release): `vanilla`, `vanilla-ts`, `vue`, `vue-ts`, `react`, `react-ts`, `react-swc`, `react-swc-ts`, `preact`, `preact-ts`, `lit`, `lit-ts`, `svelte`, `svelte-ts`, `solid`, `solid-ts`, `qwik`, `qwik-ts`. The `-ts` suffix wires up TypeScript. The `react-swc` variant swaps Babel for SWC for faster JSX transforms. Check [`npmjs.com/package/create-vite`](https://www.npmjs.com/package/create-vite) for the current full list — new templates appear as frameworks mature.

**What the scaffold does not include:** routing, state management, a CSS framework, a testing harness, or any opinion about your folder structure beyond `src/` and `public/`. It is the thinnest possible starting point. Everything else is your call.

### The three scripts and what runs them

After scaffolding, `package.json` has exactly three scripts (the names and commands are the same across every official template):

| Script | Command | What Vite does |
|--------|---------|----------------|
| `dev` | `vite` | Starts the native-ESM dev server with HMR |
| `build` | `vite build` | Runs the Rolldown production bundler, outputs to `dist/` |
| `preview` | `vite preview` | Serves the contents of `dist/` as a static site |

`vite` (with no sub-command) defaults to the dev server. `vite build` and `vite preview` are explicit sub-commands. You can pass `--port`, `--host`, and other flags to any of them, but out of the box the defaults are fine.

### The dev server's relationship to `index.html`

When you hit `http://localhost:5173` (Vite's default port — check current docs if this has changed), Vite reads `index.html` from the project root, finds the `<script type="module" src="/src/main.js">` (or `.ts`, `.tsx`, etc. depending on template), and responds with a transformed version of that file. The browser then requests each imported module in turn. Vite transforms each file individually, on demand, as the browser asks for it. Nothing is bundled together. The browser's native ES module system does the work of wiring files together.

This is why the dev server starts almost instantly regardless of project size — it does not need to process the whole codebase before it can respond to the first browser request. It only transforms what the browser actually needs, when it needs it.

(Lesson L02 covers this mechanism in depth, including what you can see in the Network tab.)

### The production build's relationship to `index.html`

`vite build` reads the same `index.html`, traces the same module graph, but this time it bundles everything together into a set of output files in `dist/`. The output `dist/index.html` has its script tags rewritten to point at the bundled, hashed, minified assets. Third-party code from `node_modules` lands in separate chunks; your app code lands in others. Asset files (images, fonts) get copied and potentially inlined.

The reason production uses bundling while dev does not comes down to network realities: in a real browser over a real network, making hundreds of individual HTTP requests for individual modules is slower than fetching a small number of carefully split bundles with aggressive caching. The dev server does not have this constraint because it is talking to localhost over a loopback interface at effectively zero latency.

### Hot Module Replacement (HMR)

While `npm run dev` is running, Vite watches your source files. When you save a change, Vite re-transforms only the changed module and pushes the update to the browser over a WebSocket connection. The browser swaps the new module into the running application without a full page reload — **no state is lost** (as long as the changed module and its dependants have properly written HMR acceptance code, which framework integrations like `@vitejs/plugin-react` provide for you automatically).

For this lesson, you just need to know it exists and feel it working. Lesson L08 goes deep into exactly how the HMR pipeline works.

---

## The workflow (copy this)

Follow these steps in order. You will end up with a working Vite project and a firsthand feel for all three scripts.

**Prerequisites:** Node.js 20.19+ or 22.12+ installed. Run `node --version` to confirm. If you are behind, use [nvm](https://github.com/nvm-sh/nvm) or [fnm](https://github.com/Schniz/fnm) to upgrade.

**1. Scaffold a new project.**

```bash
npm create vite@latest my-vite-app -- --template react
```

- `vite@latest` pulls the current published scaffolder. You can pin a version (`vite@5.4.0`) but `latest` is correct for learning.
- `-- --template react` passes `--template react` to the scaffolder itself (the `--` separator is required by npm 7+). Swap `react` for any template name from the list above.
- The scaffolder creates a directory named `my-vite-app`. You can name it anything.

If you omit `--template`, the scaffolder runs an interactive prompt asking you to choose a framework and variant. Try this the first time to see the full list of options.

**2. Enter the project and install dependencies.**

```bash
cd my-vite-app
npm install
```

`npm install` is required before anything else. The scaffold does not run it for you.

**3. Start the dev server.**

```bash
npm run dev
```

You will see output like:

```
  VITE v8.x.x  ready in N ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

Open `http://localhost:5173` in your browser. You should see the default Vite + React (or whichever framework you chose) welcome page with an animated logo.

**4. Make a live edit.**

Open `src/App.jsx` (or `App.tsx` / `App.svelte` / `App.vue` depending on your template) and change any visible text — say, change `"count is"` to `"clicked"`. Save the file. Watch the browser update without a full reload. That is HMR.

**5. Stop the dev server** with `Ctrl+C`.

**6. Run the production build.**

```bash
npm run build
```

Watch the terminal. You will see Rolldown processing your modules, then a summary of output chunks with sizes. When it finishes, inspect the `dist/` directory:

```
dist/
  index.html
  assets/
    index-[hash].js
    index-[hash].css
    react-[hash].svg
    ...
```

Note the hashed filenames — the hash is derived from the file's content, so the filename changes only when the content changes. This enables aggressive long-term caching in production: a file whose name has not changed can be served from cache forever.

**7. Preview the production build.**

```bash
npm run preview
```

Output will show a different port (typically 4173 — check current docs). Open it. The page looks identical to dev, but now you are being served the contents of `dist/` exactly as a CDN or static host would serve them. If something works in dev but breaks in preview, you have discovered an environmental difference between the dev server and the production bundler. (This is rarer now that both use Rolldown, but still possible.)

**8. Articulate the key distinction.**

Close your browser and try to say aloud, in one sentence, why dev and build behave differently. A working answer: *"The dev server serves source files as individual native ES modules so it can start instantly and do HMR, while the production build bundles them into hashed chunks so they can be cached and delivered efficiently over a real network."*

---

## Produce the artifact

After following the workflow above, your project should look like this. Use it as a reference checklist:

```
my-vite-app/
├── index.html               ← entry point (not inside src/ or public/)
├── vite.config.js           ← Vite configuration (nearly empty for now)
├── package.json             ← the three scripts: dev, build, preview
├── node_modules/            ← installed after npm install
├── public/                  ← static assets served as-is (e.g. favicon.ico)
│   └── vite.svg
└── src/
    ├── main.jsx             ← JS entry; referenced by index.html's <script>
    ├── App.jsx              ← root component
    ├── App.css
    └── assets/
        └── react.svg
dist/                        ← created by npm run build; not committed to git
    index.html
    assets/
        index-[hash].js
        index-[hash].css
```

Key things to verify:

- `index.html` lives at the **project root**, not inside `src/`.
- `index.html` contains `<script type="module" src="/src/main.jsx">`. Open it and confirm.
- `vite.config.js` imports `defineConfig` from `'vite'` and (for the React template) `react` from `'@vitejs/plugin-react'`. It is a plain JavaScript (or TypeScript) file — not a JSON blob.
- `dist/` does not exist until you run `npm run build`. It is listed in `.gitignore` and should never be committed.
- The three scripts in `package.json` are exactly `"vite"`, `"vite build"`, `"vite preview"`.

Minimal `vite.config.js` from the React template for reference:

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

This is the entire config. No entry point to specify (Vite finds `index.html` automatically at the project root), no output directory to name (defaults to `dist/`), no loaders to configure. For a beginner project, you rarely need to add anything here.

---

## Pitfalls

**"I ran `npm create vite@latest` and got a prompt, not a project."**
That is expected if you omit `--template`. The scaffolder is asking you to choose a framework interactively. Use the arrow keys, press Enter, and it will finish. If you want non-interactive (for scripts or habit), pass `-- --template <name>`.

**"The dev server port is already in use."**
Vite will actually auto-increment the port if 5173 is taken — check the terminal output for the actual URL it printed. If you want a specific port: `npm run dev -- --port 3000`.

**"I changed a file and nothing updated in the browser."**
A few possible causes: (a) you saved the wrong file — double-check the path; (b) you are editing a file outside the `src/` module graph (e.g. a file in `public/` does not go through the module graph and will not trigger HMR); (c) your component does not accept HMR — the framework plugin handles this for top-level components, but lower-level module changes sometimes cause a full reload, which is also fine.

**"The build output has no `.css` file — where did my styles go?"**
For small projects, Vite may inline CSS into the JS bundle. For larger projects it extracts it. If you need a separate CSS file, check the `build.cssCodeSplit` option. But for a beginner project, do not worry about this — just verify the page looks right in `preview`.

**"I opened `dist/index.html` directly in my browser (double-clicking the file) and it is blank."**
The built app uses absolute asset paths by default (starting with `/`). File-system access does not support absolute paths. Always use `npm run preview` (which runs a real local HTTP server) to test the build — never open the HTML file directly.

**"`npm run preview` shows an old version of my app."**
`preview` serves whatever is currently in `dist/`. If you changed code since your last `npm run build`, the preview is stale. Run `npm run build` again, then `npm run preview`.

**"I edited `index.html` and the browser did not hot-reload."**
HTML changes do cause a full page reload (not a module swap), which is intentional — there is no way to hot-swap DOM structure the way you can swap a module. You will see a brief flash and then the updated page. This is correct behavior.

**"My framework (React/Vue/Svelte) is not listed as a dependency in `package.json`."**
Yes it is — run `npm list react` or look at `package.json` under `dependencies`. The scaffolder installs the framework. `vite` itself lives in `devDependencies` because the bundler/dev-server is a build-time tool, not a runtime dependency.

---

## Terms used

**create-vite**
The standalone npm scaffolding package (`npm create vite@latest`) that generates a Vite project skeleton from a named template. Separate from `vite` itself.

**Dev server**
The Vite process started by `npm run dev` (`vite` with no sub-command). Serves source files as native ES modules over HTTP, watches for changes, and pushes HMR updates over WebSocket. Does not bundle.

**Production build**
The output of `npm run build` (`vite build`). Bundles, minifies, and hashes your source into files in `dist/` that any static file server can deliver.

**Preview server**
The static file server started by `npm run preview` (`vite preview`). Serves the contents of `dist/` locally so you can verify the production build before deploying. Not a substitute for the dev server during development.

**`index.html` as entry point**
In Vite's model, `index.html` at the project root is the starting node of the module graph — not a JS file. Vite reads it, finds `<script type="module">` tags, and traces the dependency graph from there.

**HMR (Hot Module Replacement)**
The mechanism by which Vite pushes changes to specific modules into the running browser application without a full page reload, preserving application state. Provided by the framework plugin (`@vitejs/plugin-react`, `@vitejs/plugin-vue`, etc.).

**`dist/`**
The output directory for `vite build`. All files inside it are generated artifacts; it is listed in `.gitignore` and should never be committed to version control.

**`public/`**
A directory for static assets that should be served as-is, bypassing the module system. Files placed here are copied verbatim into `dist/` and referenced by their path, not via `import`. Contrast with assets inside `src/assets/`, which go through the module graph and can be imported.

**Rolldown**
The Rust-based bundler that Vite 8 uses as its unified engine for both dependency pre-bundling and production builds. Replaces the previous two-engine setup (esbuild + Rollup). API-compatible with the Rollup plugin ecosystem. (See the [Vite 8 announcement](https://vite.dev/blog/announcing-vite8) for current details.)

**`vite.config.js`**
The project-level Vite configuration file (can also be `.ts`, `.mjs`, etc.). Uses `defineConfig` for type-safe configuration. Nearly empty for a beginner project.

**`defineConfig`**
A helper exported from `vite` that wraps your config object in a way that gives editors and TypeScript full type information about every config option. Functionally equivalent to exporting a plain object, but strongly recommended.

**Template**
A named project skeleton that `create-vite` knows how to generate. Examples: `react`, `react-ts`, `vue`, `vue-ts`, `svelte`, `vanilla`. Each sets up the appropriate framework dependencies, a minimal example component, and the correct Vite plugin.

---

## Going deeper

You now have a running Vite project and a firsthand feel for all three scripts. The natural next question is: *why* is the dev server so fast? You saw it start in milliseconds even though a React project has hundreds of files in `node_modules`. The answer is not that Vite pre-processes all of them before starting — it does something more clever.

**What to study next:**

- Open your browser's DevTools Network tab while `npm run dev` is running. Filter by JS. Reload the page. Notice that each file in `src/` arrives as a separate network request, with its original filename visible in the URL. This is native ES module serving in action.
- Then look at the requests for packages like `react` and `react-dom` — they come from a `node_modules/.vite/deps/` path and look different. These are pre-bundled. Why the different treatment? That is the question Lesson L02 answers.
- Read the [Vite Getting Started guide](https://vite.dev/guide/) to see the official framing of what you just did.

**Bridge to Lesson L02 — Why the Dev Server Is Instant: Native ESM:**
Lesson L02 takes you into the Network tab to watch Vite serve your source files as individual native ES modules, explains why that makes cold-start time independent of project size, and shows why third-party packages get pre-bundled separately — the first hint of the two-tier module strategy that defines Vite's architecture.
