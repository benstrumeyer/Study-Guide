# Assets, CSS, and Static Handling
> **Vite knows where your files live**: imports become hashed, optimized URLs; public/ files pass through untouched; and a query-suffix system gives you precise control over what the browser receives.

**Tier:** Intermediate  ·  **Lesson handle:** Import an image and observe its hashed output URL, drop a file in public/ to see it pass through unhashed, use a CSS Module plus a ?raw and a ?url import, and load a folder of files with import.meta.glob — then explain when to use public/ vs an import.

---

## Intuition

Think of Vite as a smart mail sorter sitting between your source files and the browser.

For every file that passes through the sorter via an `import` statement, Vite opens the envelope, inspects the contents, adds a fingerprint to the address (the hash in `img.2d8efhg.png`), and hands it off through an optimized pipeline. The fingerprint is the key insight: because the filename changes whenever the content changes, you can tell your CDN or browser to cache the file forever. If the image changes, a new fingerprint means a new filename, so caches automatically bust.

But some mail should never be touched. A `robots.txt`, a favicon at an exact path, a PDF you link to from an email — these have names that the outside world depends on. You drop them in the `public/` tray. The sorter copies them straight through to `dist/`, unchanged, un-fingerprinted.

The query-suffix system (`?url`, `?raw`, `?worker`, `?inline`) is like putting a sticky note on an envelope saying "give me just the return address" or "give me the letter as plain text." It overrides the default handling for that single import without affecting anything else.

CSS Modules are a separate idea that happens to travel the same pipeline: Vite rewrites class names at build time so that `.button` in one file can never collide with `.button` in another, and hands your JavaScript a plain object mapping the original name to the scoped one.

Once you internalize these two axes — **where the file lives** (src tree vs public/) and **how you ask for it** (bare import vs query suffix) — every asset decision in a Vite project becomes obvious.

---

## What's Actually Happening

### Imported assets: the pipeline

When Vite's dev server receives a module that contains:

```js
import logoUrl from './logo.svg'
```

it intercepts the import, runs the file through any matching plugins, and returns a resolved URL string. In dev mode this is an absolute path like `/src/logo.svg` — unmodified and fast. During `vite build`, the same file is written to `dist/assets/logo-<hash>.svg` and the import resolves to that hashed path. The hash is a content hash derived from the file's bytes, so it changes if and only if the file changes.

Vite automatically recognizes common image, media, and font extensions as asset types. You can extend this list with the `assetsInclude` config option.

### The inlining threshold

Very small assets — icons, tiny SVGs — are not worth a separate network request. Vite inlines them as base64 data URLs directly in the JS bundle when their size is below the `build.assetsInlineLimit` threshold. Check current docs for the default byte value; it has changed across major versions. You can set this to `0` to disable inlining entirely, or to a large number to inline aggressively. Note that Git LFS placeholder files are always excluded from inlining regardless of size.

The `?inline` and `?no-inline` query suffixes (see below) let you override this threshold per-import.

### The public/ directory

`public/` (configurable via `publicDir`) is a pass-through zone. Files placed here are:

- Served at root path `/` during dev (so `public/favicon.ico` is reachable at `/favicon.ico`)
- Copied as-is to the root of `dist/` during build — no hashing, no transformation

The critical rule: **never import a file from public/ via an ES import statement.** Imports go through the asset pipeline (hashing, inlining). If you import a public/ file you get the wrong path at build time, and you're defeating the whole point. Reference public/ files only with root-absolute strings: `"/favicon.ico"`, `"/fonts/MyFont.woff2"`.

### Query suffixes: overriding the default

Appending a query suffix to an import path is an escape hatch — it tells Vite "don't do the default thing, do this instead."

**`?url`** — Force the import to resolve as a URL string, even for file types Vite would not normally treat as assets. Useful for Houdini Paint Worklets, WASM modules you want to fetch manually, or anything you need to hand to a `fetch()` call.

```js
import workletUrl from './my-paint-worklet.js?url'
CSS.paintWorklet.addModule(workletUrl)
```

**`?raw`** — Import the file's contents as a plain JavaScript string. No URL, no hashing — just bytes as text. Invaluable for GLSL shaders, SVG strings you want to manipulate in JS, or any text you need at runtime without a network round-trip.

```js
import shaderSource from './fragment.glsl?raw'
gl.shaderSource(fragmentShader, shaderSource)
```

**`?inline`** — Force base64 inlining regardless of file size (overrides `assetsInlineLimit`). Pair with `?no-inline` to force a separate file.

**`?worker`** and **`?sharedworker`** — Import a script as a Web Worker or SharedWorker class. Vite bundles the worker code separately and returns a constructor.

```js
import MyWorker from './worker.js?worker'
const worker = new MyWorker()
```

You can also combine: `?worker&inline` gives you an inline base64-encoded worker that needs no separate network request.

### import.meta.glob: bulk imports

`import.meta.glob` is a Vite-specific compile-time transform (not a web standard) that expands a glob pattern into a map of module paths to import functions. By default, modules are **lazy** — each entry is a function returning a dynamic import:

```js
const modules = import.meta.glob('./posts/*.md')
// Vite transforms this to:
// {
//   './posts/hello.md': () => import('./posts/hello.md'),
//   './posts/world.md': () => import('./posts/world.md'),
// }
```

Key options:

- `{ eager: true }` — all modules are imported immediately; entries are the module objects themselves, not thunks.
- `{ import: 'default' }` or `{ import: 'setup' }` — pull out a specific named export rather than the whole module.
- `{ query: '?raw' }` — combine with a query suffix, e.g. get raw text of all `.glsl` files.
- `{ as: 'raw' }` — shorthand for `{ query: '?raw' }`.

Critical constraint: **all arguments to `import.meta.glob` must be string literals.** You cannot pass a variable or a computed expression. Vite needs to analyze the pattern at build time to include the right files in the bundle. Violating this silently produces incorrect results.

Patterns must be relative (starting with `./`) or absolute relative to project root (starting with `/`). Alias paths also work. Negation patterns exclude files: pass an array with `!` prefixes.

```js
const modules = import.meta.glob(['./components/**/*.vue', '!**/node_modules/**'])
```

Pattern matching uses [tinyglobby](https://github.com/SuperchupuDev/tinyglobby) under the hood.

### new URL(path, import.meta.url)

A lesser-known but powerful idiom: construct an asset URL using native ESM semantics.

```js
const imgUrl = new URL('./hero.png', import.meta.url)
```

During development, `import.meta.url` is the module's own URL, so `new URL('./hero.png', import.meta.url)` resolves correctly relative to the file. During build, Vite detects this pattern and transforms it — `hero.png` gets hashed and the URL updated.

This approach works without any Vite-specific syntax, which matters if you want your code to run in non-Vite environments (e.g., bare browser or Deno). The limitation: the path must be a statically analyzable string. Template literals with variables work only if Vite can enumerate all possible values; otherwise Vite cannot know which files to include in the bundle.

```js
// This works — Vite can statically analyze it
const url = new URL('./assets/logo.png', import.meta.url)

// This may not work reliably — dynamic variable
const url = new URL(`./icons/${iconName}.svg`, import.meta.url)
```

If your build target does not support `import.meta.url` natively, Vite will warn you.

### CSS handling

Vite has first-class CSS support with zero configuration required for most use cases.

**Plain CSS imports**: importing a `.css` file injects the styles into the page during dev and extracts them into a chunked file during build. No loader configuration needed.

**CSS Modules**: any file named `*.module.css` is automatically treated as a CSS Module. The import gives you an object mapping original class names to locally-scoped generated names:

```js
import styles from './Button.module.css'
element.className = styles.primary  // → "Button_primary_3jx92" or similar
```

Configure module behavior — including camelCase conversion, local/global scope defaults — via `css.modules` in `vite.config.js`.

**PostCSS**: Vite auto-discovers `postcss.config.js` (or any format supported by `postcss-load-config`) at project root and applies it to all CSS. Install postcss plugins as normal npm packages and configure them in that file. CSS minification runs after PostCSS, using the `build.cssTarget` option.

**Preprocessors**: Sass (`.scss`/`.sass`), Less (`.less`), and Stylus (`.styl`/`.stylus`) work out of the box — install the preprocessor itself (`npm i -D sass`, `npm i -D less`, etc.) and Vite picks it up. No Vite plugin required. Vite also enhances `@import` resolution for Sass and Less so that Vite aliases work inside CSS imports, and all `url()` references are rebased correctly.

**Lightning CSS**: Vite uses Lightning CSS for production CSS minification by default. Experimental support exists for using it as the entire CSS transform pipeline via `css.transformer: 'lightningcss'`. Check current docs for stability status.

**CSS code splitting**: when you use dynamic imports, Vite automatically extracts the CSS belonging to each async chunk into its own `.css` file, injected via `<link>` when the chunk loads. This prevents FOUC. You can disable it with `build.cssCodeSplit: false`.

**`?inline` on CSS**: importing `./styles.css?inline` returns the processed CSS string as the module's default export but does not inject it to the page. Useful when you need to apply styles imperatively (e.g., inside a Shadow DOM).

---

## The Workflow (copy this)

Follow these steps in order on a fresh Vite project (any framework template works; `vanilla` is fine).

**1. Scaffold and verify your starting point**

```bash
npm create vite@latest asset-lab -- --template vanilla
cd asset-lab
npm install
npm run dev
```

Open the browser at `http://localhost:5173` and confirm the page loads.

**2. Import an image and observe hashing**

Drop any `.png` or `.svg` into `src/`. Then in `src/main.js`:

```js
import logoUrl from './logo.svg'

const img = document.createElement('img')
img.src = logoUrl
document.body.appendChild(img)
```

In dev, open DevTools → Network. The image request path is the raw source path. Now run `npm run build` and inspect `dist/assets/`. You will see `logo-<contenthash>.svg`. The JS bundle references that hashed name. This is the content-addressable cache busting in action.

**3. Use the public/ directory and confirm no hashing**

Create `public/manifest.json` with any JSON content. Run `npm run build`. Confirm `dist/manifest.json` exists with exactly that filename, no hash. In dev, fetch it: `fetch('/manifest.json').then(r => r.json()).then(console.log)`. Note you did not import it — you referenced it by root-absolute path.

**4. Wire up a CSS Module**

Create `src/Button.module.css`:

```css
.root {
  background: steelblue;
  color: white;
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
```

In `src/main.js`:

```js
import styles from './Button.module.css'

const btn = document.createElement('button')
btn.className = styles.root
btn.textContent = 'Click me'
document.body.appendChild(btn)
```

Inspect the element in DevTools. The class name is scoped — something like `_root_1a2b3`. Open DevTools → Sources and find the injected `<style>`. Confirm the selector matches.

**5. Use ?raw to import a text file as a string**

Create `src/shader.glsl`:

```glsl
void main() {
  gl_FragColor = vec4(1.0, 0.5, 0.0, 1.0);
}
```

In `src/main.js`:

```js
import shaderSrc from './shader.glsl?raw'
console.log('Shader source:', shaderSrc)
console.log('Type:', typeof shaderSrc)  // → 'string'
```

Confirm in the console that `shaderSrc` is a string containing the GLSL text. No URL, no network request — the bytes are embedded in the JS bundle.

**6. Use ?url for an explicit URL import**

```js
import glslUrl from './shader.glsl?url'
console.log('GLSL asset URL:', glslUrl)
// In dev: '/src/shader.glsl'
// In prod: '/assets/shader-<hash>.glsl'
```

This gives you a URL you could pass to `fetch()` if you prefer lazy-loading large shader files.

**7. Bulk-import with import.meta.glob**

Create a folder `src/posts/` with three Markdown files: `hello.md`, `world.md`, `vite.md`. Each can have any text content.

```js
const posts = import.meta.glob('./posts/*.md', { eager: true, query: '?raw' })

for (const [path, mod] of Object.entries(posts)) {
  console.log(path, '→', mod.default.slice(0, 50))
}
```

Confirm all three files appear. Now change `eager: true` to the default (remove the option) and call one lazily:

```js
const lazyPosts = import.meta.glob('./posts/*.md', { query: '?raw' })
const mod = await lazyPosts['./posts/hello.md']()
console.log(mod.default)
```

**8. Run the production build and inspect the output**

```bash
npm run build
```

Study `dist/assets/`. You will see:
- Your image with a content hash in its name
- An `index-<hash>.js` containing your main bundle
- Possibly `index-<hash>.css` if your CSS was extracted

Open `dist/index.html` in a text editor. Notice the `<script>` and `<link>` tags reference the hashed filenames. The `public/manifest.json` sits at `dist/manifest.json` — no hash.

---

## Produce the Artifact

By the end of this lesson you should be able to produce and explain every line of this file:

```js
// src/main.js — Asset handling showcase

// 1. Hashed image URL via import
import logoUrl from './logo.svg'

// 2. Raw text import (no URL, bytes embedded in bundle)
import shaderSrc from './shader.glsl?raw'

// 3. Explicit URL import (hashed URL as a string)
import shaderUrl from './shader.glsl?url'

// 4. CSS Module (scoped class names)
import styles from './Button.module.css'

// 5. Bulk import — lazy by default
const postModules = import.meta.glob('./posts/*.md', { query: '?raw' })

// 6. new URL pattern (works in non-Vite environments too)
const heroUrl = new URL('./hero.png', import.meta.url)

// --- Demo output ---
const img = document.createElement('img')
img.src = logoUrl                     // hashed in prod, raw path in dev
document.body.appendChild(img)

const btn = document.createElement('button')
btn.className = styles.root           // scoped class name
btn.textContent = 'Styled button'
document.body.appendChild(btn)

console.log('Shader source type:', typeof shaderSrc)   // 'string'
console.log('Shader URL:', shaderUrl)                  // '/assets/shader-xxxx.glsl' in prod
console.log('Hero URL:', heroUrl.href)

// Lazy-load a post on demand
const firstPostPath = Object.keys(postModules)[0]
if (firstPostPath) {
  const mod = await postModules[firstPostPath]()
  console.log('Post content preview:', mod.default.slice(0, 100))
}
```

You should also be able to explain, for each import:
- Whether the file gets hashed in the build output
- Where its bytes end up (bundle, separate asset file, or public/)
- What JavaScript value the import resolves to (URL string, content string, class-map object, constructor)

---

## Decision Guide: public/ vs import

This is the most common question, and the answer is deterministic once you know the rules.

| Situation | Use |
|---|---|
| Image, font, or media referenced in source code | `import` (hashed, cache-busted, optimized) |
| File that must keep its exact filename forever | `public/` (e.g., `robots.txt`, `sitemap.xml`) |
| File referenced from outside your app (emails, external links) | `public/` |
| File you never reference in JS or CSS at all | `public/` |
| Font loaded via CSS `@font-face` inside an imported CSS file | `import` via CSS `url()` — Vite handles it |
| Font loaded via CSS `@font-face` in a `<link>` or external stylesheet | `public/` |
| Large binary you want to `fetch()` by URL | Either — use `public/` for stable paths, import + `?url` for hashed/cache-safe paths |
| Web Worker script | `import` with `?worker` suffix |
| GLSL / shader source code | `import` with `?raw` suffix |
| Folder of files you want to iterate over in JS | `import.meta.glob` |

---

## Pitfalls

**Pitfall 1: Importing from public/ in JS**

```js
// WRONG
import logo from '/public/logo.svg'    // produces incorrect path in build
import logo from '../public/logo.svg'  // same problem

// RIGHT — reference by root-absolute string
const logo = '/logo.svg'
img.src = logo
```

Importing a public/ file routes it through the asset pipeline, which defeats the purpose and may produce a double-copied or mis-pathed file. Use `public/` files only as bare strings.

**Pitfall 2: Expecting ?raw to give you a URL**

`?raw` gives you the file's text content as a JS string — not a URL. If you assign `shaderSrc` to `img.src` you get the raw bytes as the `src` value, which is wrong. Use `?url` when you need a URL.

**Pitfall 3: Dynamic patterns in import.meta.glob**

```js
// WRONG — variable in pattern, Vite cannot analyze this at build time
const dir = './posts'
const modules = import.meta.glob(`${dir}/*.md`)

// RIGHT — literal string only
const modules = import.meta.glob('./posts/*.md')
```

The pattern must be a string literal. Vite performs static analysis at build time; it does not execute your runtime logic.

**Pitfall 4: Forgetting to install the preprocessor**

Vite supports Sass/Less/Stylus without a plugin, but it does not bundle the preprocessor itself. If you use `.scss` files without installing `sass`, you get a clear error. The fix is one command:

```bash
npm install -D sass
```

**Pitfall 5: CSS Module naming — camelCase vs bracket access**

If your CSS class is `.my-button`, JavaScript's dot notation won't work cleanly:

```js
// Awkward
element.className = styles['my-button']

// Better — enable camelCaseModuleClassNames in css.modules config
element.className = styles.myButton
```

Configure this in `vite.config.js`:

```js
export default {
  css: {
    modules: {
      localsConvention: 'camelCaseOnly'
    }
  }
}
```

**Pitfall 6: new URL() with dynamic path segments**

```js
// May work in dev but fail in build — Vite cannot statically enumerate which files to include
const icon = 'home'
const url = new URL(`./icons/${icon}.svg`, import.meta.url)
```

If you need dynamic asset loading by computed name, use `import.meta.glob` with `eager: true` or lazy-load specific files. Check current Vite docs for the exact rules on what dynamic patterns are supported.

**Pitfall 7: Relying on CSS injection order across modules**

When you import multiple CSS files or CSS Modules in JS, the injection order in the browser is determined by import order in the bundle — but this can be non-obvious across dynamic chunks. If you see styles overriding each other unexpectedly, audit your import order and specificity, or use a CSS architecture (BEM, utility-first) that minimizes global ordering sensitivity.

**Pitfall 8: Confusing ?inline (CSS) with ?inline (assets)**

The `?inline` suffix means different things depending on context:

- On a **CSS import**: the processed CSS string is returned as the default export and NOT injected into the page.
- On an **asset import**: the file is forced to inline as a base64 data URL regardless of its size.

Both are useful, but they solve different problems. Read the suffix in context.

---

## Terms Used

**Content hash** — A short string derived from a file's byte content, appended to the output filename (e.g., `logo-2d8efhg.svg`). Ensures cached files are invalidated exactly when — and only when — their content changes.

**assetsInlineLimit** — A `build` config option specifying the byte threshold below which Vite inlines small assets as base64 data URLs instead of emitting separate files. Check current docs for the default value.

**public/ directory** — A special directory (default `<root>/public`, configurable via `publicDir`) whose contents are copied verbatim to the build output root with no hashing or transformation.

**CSS Module** — A CSS file treated with local scope: class names are renamed to unique identifiers at build time, and an object mapping original names to generated names is exported for use in JS.

**PostCSS** — A JS tool that transforms CSS via plugins (autoprefixer, nesting, custom properties polyfills, etc.). Vite auto-applies a `postcss.config.js` if found.

**Lightning CSS** — A fast CSS parser, transformer, and minifier written in Rust. Vite uses it for CSS minification by default, with experimental support for full CSS processing.

**Query suffix** — A string appended to an import path (`?raw`, `?url`, `?worker`, `?inline`, `?no-inline`) that instructs Vite to treat the file in a non-default way for that single import.

**?url** — Query suffix that resolves an import as a URL string (hashed in production). Useful for non-standard assets you need to fetch or pass to a browser API.

**?raw** — Query suffix that resolves an import as the file's raw text content as a JS string. No URL, no network request — bytes are embedded in the bundle.

**?worker / ?sharedworker** — Query suffix that tells Vite to bundle the imported file as a Web Worker or SharedWorker and return a constructor class.

**?inline** — On assets: forces base64 inlining regardless of size. On CSS: returns the processed CSS string without injecting it to the page.

**?no-inline** — Forces a separate asset file regardless of size (overrides `assetsInlineLimit`).

**import.meta.glob** — A Vite-specific compile-time transform that expands a glob pattern into a map of paths to lazy (or eager) module imports. Not a web standard; only works inside a Vite pipeline.

**eager** — An option for `import.meta.glob` that causes all matched modules to be imported synchronously at load time rather than lazily.

**new URL(path, import.meta.url)** — A native ESM pattern for constructing asset URLs relative to the current module. Vite detects and transforms this at build time, hashing the referenced file.

**assetsInclude** — A Vite config option to extend the list of file extensions treated as static assets.

**CSS code splitting** — Vite's automatic extraction of CSS used by async chunks into separate `.css` files, loaded alongside the chunk to prevent unstyled content flash.

---

## Going Deeper

You now understand how Vite handles the boundary between source and output for assets and styles — the "what goes where" of a frontend build. The natural next question is what happens on the other side of the boundary: how does the production bundle get assembled, split, and delivered efficiently?

**Lesson L06 — The Production Build and Code Splitting** answers exactly that. You will learn why Vite bundles at all for production when the dev server deliberately does not, how dynamic imports create chunk boundaries, and how to read and reason about the build output to optimize caching and load performance. The `dist/assets/` folder you inspected in Step 8 will stop looking like magic and start looking like a set of deliberate architectural decisions.

**Supplementary reading:**
- [Vite: Static Asset Handling](https://vite.dev/guide/assets) — the canonical reference for everything in this lesson
- [Vite: Features — CSS](https://vite.dev/guide/features#css) — CSS Modules, PostCSS, preprocessors, code splitting
- [Vite: Features — Glob Import](https://vite.dev/guide/features#glob-import) — full `import.meta.glob` API including all options
- [MDN: import.meta](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import.meta) — the native ESM feature Vite builds on for `new URL(..., import.meta.url)`
