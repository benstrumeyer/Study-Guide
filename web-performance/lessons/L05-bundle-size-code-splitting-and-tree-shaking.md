# L05 — Bundle Size, Code-Splitting, and Tree-Shaking

> **JavaScript is not luggage — it's a passenger**: every kilobyte of JS demands a seat on the main thread, a meal during parse and compile, and keeps talking through execution. Shrink the headcount before you worry about the seating chart.

**Tier:** Intermediate  ·  **Lesson handle:** A ranked top-weight-contributors list from your app's bundle analyzer, one specific remedy per item (replace / tree-shake / split / remove), plus one route split out of the initial bundle with before-and-after initial-bundle sizes noted.

---

## Intuition

Picture an airline loading a plane. Images are checked luggage — they go in the hold, and baggage handlers (the browser's image decoder, running off the main thread) deal with them while passengers are already seated and comfortable. JavaScript is different. JavaScript is a ticketed passenger. Every byte of it must board, find a seat, buckle in, and then — during execute — get up and walk the aisle demanding snacks from the flight attendants (main thread tasks) who are also the only people allowed to respond to the call button (user input).

The analogy has teeth. A 200 KB JPEG and a 200 KB JavaScript file weigh the same on the wire after compression. But the JPEG is offloaded to the baggage carousel and unpacked elsewhere. The JavaScript file has to be parsed, compiled by the JIT engine, and then executed — all in the same queue that handles every tap, scroll, and keyboard event. So a bloated bundle does not just slow the load; it colonises the main thread and makes the page feel frozen even after it has visually appeared.

This lesson is about earning back that main-thread headroom. The tactics are three: eliminate dead code (tree-shaking), defer code the current view does not need (code-splitting), and shrink the unavoidable code by choosing lighter dependencies. Everything else is refinement.

---

## What's actually happening

### The four costs of JavaScript

JavaScript carries four distinct costs, and it is important to separate them because they respond to different interventions.

**Download.** The raw network cost. This is the one developers think about most because it shows up immediately in Lighthouse or the network waterfall. Compression (gzip, Brotli) helps, as does reducing the bytes in the first place. A CDN helps. But network latency is only the first tax.

**Parse.** The browser must read the source text and build an internal representation (an Abstract Syntax Tree). Parsing is proportional to file size, and on a mid-range Android phone it is meaningfully slower than on your MacBook Pro. A JavaScript file that parses in 10 ms on your development machine may take 60–80 ms on a median phone. Parse happens on the main thread.

**Compile.** Modern engines use Just-In-Time compilation: they start with a fast, unoptimised interpretation, then upgrade "hot" code paths to native machine code as they observe execution patterns. The initial compilation pass happens during parse; re-compilation of hot paths happens during execution. This is largely transparent to you, but large amounts of rarely-executed code still pay a first-pass compile cost on every load.

**Execute.** The actual running of your application code — framework bootstrap, store initialisation, router setup, component mounting. This is where long tasks appear, where input handlers queue up and wait, and where INP latency starts before the user has done anything interactive. Execute runs on the main thread.

The important implication: compressing a file reduces the download cost. It does nothing for parse, compile, or execute. Those costs scale with the uncompressed, parsed byte count of your JavaScript. This is why the gzip size shown in your build output is not the full picture.

```mermaid
flowchart LR
    A["Download<br/>(network)"] --> B["Parse<br/>(build AST)"]
    B --> C["Compile<br/>(JIT, first pass)"]
    C --> D["Execute<br/>(run app code)"]
    subgraph MT["Main thread"]
        B
        C
        D
    end
```

*Compression only shrinks the download step — parse, compile, and execute all still run on the main thread, unaffected by Brotli or gzip.*

### Why JavaScript is more expensive than images, byte-for-byte

It is worth stating this directly rather than assuming it is obvious. When a browser encounters a large image, it fetches it and hands it to the image decoder, which runs on a background thread. The main thread is free. The user can tap buttons, the page can scroll, INP starts accruing normally.

When a browser encounters JavaScript, it fetches it, then parses and compiles it on the main thread (the initial pass), then executes it on the main thread. Everything else pauses. A 200 KB uncompressed JavaScript file running a slow parse on a budget phone can hold the main thread for hundreds of milliseconds. During that time every user interaction — every tap, every swipe — goes into a queue and waits.

This means that a performance budget treating all asset types equally by byte count is misleading. A kilobyte of JavaScript is more expensive than a kilobyte of image or CSS, in terms of its impact on responsiveness. The implication for bundling strategy is that JavaScript byte reduction has compounding returns: smaller parse time, shorter execute, lower total blocking time, better INP.

### Reading the bundle treemap

Modern bundlers can emit a treemap visualisation. In this visualisation, every module is a rectangle; the rectangle's area is proportional to the module's weight (typically the parsed, uncompressed size). The rectangles are nested: a chunk contains its modules, a module may contain imported sub-modules.

When you open a treemap for the first time on a real application, you are looking for four patterns.

**The heavyweight monolith.** A single library occupying a large rectangle — often a date library, a utility library, or a component library imported wholesale. The tell is a large solid rectangle with a familiar name. The question to ask: are you using more than a fraction of its surface area? Many date libraries, for instance, include locale data for dozens of languages even if your application serves one.

**The lighter alternative ignored.** Next to the large rectangle for your chosen library, mentally ask: does a smaller library exist that covers the same use case? Many heavyweight date libraries have smaller modern alternatives that cover 80% of the common API. Many utility libraries are partially or fully covered by native platform APIs that shipped in recent browser versions.

**The entire icon library imported for three icons.** This is extremely common. An icon library ships hundreds of SVG-derived components as individual exports. If you import them through a barrel file — `import { ArrowLeft, CheckCircle, Spinner } from 'some-icon-library'` — and tree-shaking fails (see below), you may be shipping the entire icon set even though the page renders three icons.

**The duplicated dependency.** Two versions of the same library appearing in the bundle, often because different packages in your dependency tree resolved different semver ranges. You ship React twice, or lodash twice, at different versions. Deduplication is a bundler/package-manager concern, but the treemap is how you catch it.

### Initial chunk vs total bundle

The treemap also reveals the split between what ships in the entry (initial) chunk — loaded on every page visit, blocking interactivity — and what ships in lazy chunks loaded on demand. This distinction matters enormously.

Your initial chunk is the most expensive JavaScript in your application. It runs on every page, including pages that bounce immediately, on the slowest devices accessing the lightest route. Every kilobyte of route-specific or feature-specific code you keep out of the initial chunk is a kilobyte that never runs for a visitor who never reaches that feature.

Lazy chunks carry a different cost profile: they load only when the user reaches the route or interaction that needs them. They are still JavaScript that must be downloaded, parsed, compiled, and executed — just deferred. The treemap should show you both, and your first goal is to minimise the initial chunk specifically.

### Tree-shaking: dead-export elimination

Tree-shaking is the bundler's ability to remove exports that nothing in your application actually imports. The name is evocative: shake the dependency tree, and unused code falls out like dead leaves.

It works through static analysis of the import graph. The bundler traces which exports are imported by which modules, marks everything reachable from the entry point, and removes the rest before emitting the bundle. If you import only `format` from a date library and the library properly exposes its exports as individual ES modules, the bundler can prove that `parse`, `differenceInDays`, and the rest are unreachable and drop them.

The critical dependency is **static analysis**. Tree-shaking only works when the bundler can determine the complete import graph at build time, before any code runs.

### What tree-shaking needs to work

Three conditions must hold for tree-shaking to succeed on a dependency.

**ES modules (not CommonJS).** ES modules use `import` and `export` statements, which are syntactically static: the names being imported and exported are fixed in the source text and do not change at runtime. CommonJS uses `require()` and `module.exports`, which are just function calls and object mutations — the bundler cannot know what you will require until the code runs. Most modern libraries ship an ESM build, but many still ship only CommonJS, or ship both and the bundler picks the wrong one.

**Honest `sideEffects` metadata in package.json.** Even if a module's export is unused, the bundler must be conservative: what if the module has side effects at the top level? A module that registers a global polyfill, adds a property to `Array.prototype`, or calls `document.write` on import cannot be safely dropped even if none of its exports are referenced, because dropping it would change the program's behaviour. The `sideEffects` field in `package.json` is the library author's declaration: `"sideEffects": false` tells the bundler "no module in this package has import-time side effects; you may drop any unused module entirely." Without this declaration, the bundler must assume every module might have side effects and keep them all. Many older packages lack this field.

**Named imports of specific members, not namespace imports.** `import { format } from 'date-fns'` is tree-shakeable if the library is properly structured; `import * as dateFns from 'date-fns'` is not, because you are binding the entire namespace and the bundler cannot know at build time which properties you will actually access on the `dateFns` object.

### What defeats tree-shaking

Understanding the failure modes is as important as understanding the mechanism.

**CommonJS require.** If a library uses `require()` internally, or if your bundler resolves to the CommonJS build of a dual-format package, tree-shaking for that library is largely disabled. Check your build output: if a library you thought was tree-shakeable appears in full, check which build the bundler is resolving.

**Barrel files that pull the world.** A barrel file is an `index.js` that re-exports everything from a directory: `export * from './Button'; export * from './Modal'; export * from './DataTable'; ...` for every component in a library. When you import one component through this barrel, you nominally ask for one thing, but the static analysis has to trace through the barrel into every module it re-exports. If any of those modules have side effects, or if the `sideEffects` field is absent, the bundler keeps all of them. Large component libraries with a single top-level barrel are a common source of the "imported three icons, shipped the whole library" failure pattern.

The fix when you control the library is to either set `"sideEffects": false` accurately, or to restructure exports so the bundler can isolate them. When you are consuming a library, the fix is often to import from the specific file path rather than the barrel: `import { Button } from 'ui-library/components/Button'` rather than `import { Button } from 'ui-library'`.

**Dynamic property access the bundler cannot trace.** `const icon = icons[iconName]` — where `iconName` is a runtime variable — forces the bundler to keep all of `icons` because it cannot know at build time which property you will read. This is a legitimate pattern sometimes, but if you use it carelessly on a large set of imports it prevents all tree-shaking of that set.

**Side-effectful module top-levels.** Any module that does real work on import — modifying globals, registering services, initiating network requests — cannot be safely dropped. This is correct behaviour from the bundler's perspective. The fix is to wrap such initialisations in exported functions that are called explicitly, rather than running them on import.

### Code-splitting via dynamic import

Tree-shaking removes dead exports. Code-splitting goes further: it physically separates your bundle into multiple chunks, so code for one route or feature is not shipped to users who never visit it.

The mechanism is dynamic `import()`. Where a static `import` at the top of a file is resolved at build time and merged into the current chunk, a dynamic `import()` call tells the bundler: "produce a separate chunk for this module and its dependencies, and load it at runtime when this call is reached."

```js
// Before: all of /checkout is in the initial bundle
import CheckoutPage from './CheckoutPage';

// After: /checkout is a separate lazy chunk
const CheckoutPage = React.lazy(() => import('./CheckoutPage'));
```

The bundler sees the dynamic import, creates a new chunk file containing `CheckoutPage` and everything it imports that is not already in the shared chunks, and replaces the call site with code that fetches that chunk file on demand.

```mermaid
sequenceDiagram
    participant Browser
    participant Server
    Note over Browser: Static import, CheckoutPage bundled into initial chunk
    Browser->>Server: request initial bundle (includes CheckoutPage)
    Server-->>Browser: initial bundle
    Note over Browser: Dynamic import, CheckoutPage in its own chunk
    Browser->>Server: request initial bundle (without CheckoutPage)
    Server-->>Browser: initial bundle
    Note over Browser: user navigates to /checkout
    Browser->>Server: request CheckoutPage.chunk.js
    Server-->>Browser: CheckoutPage chunk
```

*The dynamic import defers the request for CheckoutPage's chunk until the call site actually runs, instead of bundling it in at build time.*

**Route-level splitting** is the highest-leverage split. A modern single-page application often contains the code for ten, twenty, or fifty routes in a single bundle. A user visiting the homepage has no need for the admin dashboard, the settings panel, or the checkout flow. Splitting at route boundaries means each page loads only the code its own route requires, plus shared infrastructure.

**Component-level splitting** targets individual heavy widgets that appear below the fold or behind user interaction: a rich text editor, a data visualisation library, a map component. These are candidates for dynamic import wrapped in a loading boundary. The rule of thumb: if a component would not be visible on a fresh page load without scrolling, it is a candidate.

**Vendor and runtime chunk separation** is a caching strategy as much as a performance one. If all your vendor dependencies — React, the router, utilities — live in a single `vendor` chunk that changes only when you upgrade a dependency, users who revisit your site after a deployment will find that chunk already cached. They re-download only the application code chunk that changed. Without this separation, every deployment invalidates the entire bundle, and returning visitors pay the full download cost each time.

### The bytes-vs-requests tradeoff

Code-splitting is not monotonically beneficial. Each lazy chunk is an additional HTTP request. On a page that code-splits aggressively into dozens of small chunks, the round-trip latency cost of requesting each chunk can exceed the bytes saved by not shipping them in the initial bundle — especially on high-latency connections.

The inflection point depends on connection conditions, but a useful mental model: splitting a large chunk (hundreds of kilobytes) into a smaller initial bundle and a deferred lazy chunk is almost always a win. Splitting a small chunk (a few kilobytes) into two even smaller chunks to save a handful of bytes on first load is almost always a loss, because the round-trip cost of the extra request outweighs the benefit.

Bundlers offer configuration to set a minimum chunk size below which chunks are merged together. This guard prevents excessive splitting. The heuristic to apply manually: if a proposed split saves less than about 20–30 KB from the initial bundle, verify that the round-trip cost does not negate it by measuring before and after.

### The deferred-cost trap

This is the most important conceptual point in the lesson, and the one most often missed by engineers proud of a small initial bundle.

**A small initial bundle is not a small total cost.**

Suppose you split a 500 KB initial bundle into a 200 KB initial chunk and a 300 KB lazy chunk for the checkout route. Your homepage is now meaningfully faster. But a user who adds items to their cart and proceeds to checkout still downloads, parses, compiles, and executes those 300 KB. They still pay the full cost. You have not deleted the code; you have deferred it.

This matters because the two wins from code-splitting are different:

- **Win 1:** Users who never reach checkout never pay for its code. If 70% of your users never enter the checkout flow, you have saved those users 300 KB of wasted JavaScript.
- **Win 2:** Users who do reach checkout pay for that code later in their session, after the page is already interactive. They experience a brief loading state when they navigate to checkout, but they were not blocked on it during initial load.

Both wins are real. But Win 2 does not make the checkout experience free — it just moves the cost to a moment where it is less harmful. If your checkout page uses a 200 KB charting library and a 150 KB form validation library and 50 KB of its own code, that page is slow regardless of when those bytes arrive. Splitting does not substitute for making the code itself smaller.

```mermaid
flowchart TD
    A["User visits app"] --> B{"Reaches checkout?"}
    B -->|"No, ~70% of users"| C["Never downloads checkout chunk<br/>Win 1, cost avoided"]
    B -->|"Yes"| D["Downloads, parses, compiles,<br/>executes checkout chunk"]
    D --> E["Cost paid later, after page is interactive<br/>Win 2, cost deferred not deleted"]
```

*Splitting changes when the cost is paid, not whether it is paid, for the users who do reach checkout.*

The practical takeaway: measure both initial bundle size and the per-route bundle size of your most critical routes. A route that lazy-loads 400 KB of JavaScript will have a slow first interactive on a median device, even if the homepage looks great.

---

## The workflow (copy this)

This is the five-step loop you run whenever you suspect bundle bloat or want to establish a baseline.

**Step 1: Instrument the analyzer.**

Add the bundle analyzer plugin to your build tool. For webpack-based setups this is `webpack-bundle-analyzer`; for Vite-based setups there is `rollup-plugin-visualizer`. Run a production build (`NODE_ENV=production`) with the plugin active. Open the treemap.

Note the overall initial (entry) chunk size and total bundle size. Record them somewhere — these are your before numbers.

**Step 2: Identify the top five weight contributors in the initial chunk.**

Look at the largest rectangles that are children of the initial/entry chunk. Do not look at lazy chunks yet. For each large rectangle, write down: the library name, its size in the treemap (uncompressed), and what you are using it for in the application. Five culprits is a manageable starting list.

**Step 3: Assign a remedy to each culprit.**

For each item, assign exactly one of four remedies:

- **Replace:** a smaller library covers the same need; swap it.
- **Tree-shake:** you are importing more than you use; fix the import to be named and specific, verify `sideEffects` metadata, check that you are resolving the ESM build.
- **Split:** this library is needed by one route, not all routes; move the import into a dynamic import on that route's component.
- **Remove:** the feature using this library is not worth the cost, or the library duplicates platform functionality; delete it.

If you are unsure which remedy applies, the tie-breaker questions are: (a) is this library used on every page, or only some pages? (b) are you using more than half of the library's API surface?

**Step 4: Execute the highest-impact remedy first.**

Pick the largest culprit with a clear remedy. Implement it. Run a fresh production build. Note the new initial chunk size. Did it improve? By how much?

If you are splitting a route: wrap the route's page component in a dynamic import and a loading boundary, confirm the build output shows a new separate chunk file, and confirm the entry chunk is smaller.

**Step 5: Record before and after; update the tracker.**

Your artifact for this lesson is a ranked list with a remedy and a result per item. Keep it as a living document. Each time you run this cycle, you close the loop with a measurement.

---

## Produce the artifact

Copy this template and fill it in against your actual build output. The goal is one completed line per culprit and one concrete split executed.

```
Bundle Analysis — <App Name> — <Date>
Build: production, Brotli-compressed sizes in parentheses

INITIAL CHUNK SIZE (before): ___ KB uncompressed / ___ KB Brotli

TOP WEIGHT CONTRIBUTORS — INITIAL CHUNK
Rank | Module/Library     | Size (uncompressed) | Usage              | Remedy        | Result
-----|--------------------|--------------------|---------------------|---------------|-------
  1  | <library-name>     | ___ KB             | <what you use it for>| replace       | → replaced with <lighter-lib>, saved ___ KB
  2  | <library-name>     | ___ KB             | <what you use it for>| tree-shake    | → fixed import, saved ___ KB
  3  | <library-name>     | ___ KB             | <what you use it for>| split         | → moved to /route lazy chunk, saved ___ KB initial
  4  | <library-name>     | ___ KB             | <what you use it for>| remove        | → deleted, saved ___ KB
  5  | <library-name>     | ___ KB             | <what you use it for>| <remedy>      | → <result>

INITIAL CHUNK SIZE (after): ___ KB uncompressed / ___ KB Brotli
TOTAL BUNDLE SIZE (unchanged / changed): ___ KB (note: total cost for users who reach all routes is still ___)

ROUTE SPLIT EXECUTED
Route: <e.g. /dashboard/analytics>
Before: included in initial chunk (___ KB contribution estimated)
After:  separate lazy chunk (___ KB), initial chunk reduced by ___ KB
Loading boundary: <component name and file path>
Verification: build output shows chunk file <chunk-filename>.js at ___ KB
```

Fill every cell with real numbers from your analyzer. Leave a cell blank only if you genuinely cannot determine the value — not because you skipped the measurement.

---

## Pitfalls

**Pitfall 1: Importing from a barrel and killing tree-shaking.**

The tell: you import three icons or two utility functions from a large library, but the treemap shows the entire library in your bundle.

Fix: import from the specific sub-path of the module rather than from the package root. Check whether the library ships individual module files (it often does, documented in its README). Verify that the `sideEffects` field in the library's `package.json` is set to `false` or to an accurate allowlist. If the library has neither a sub-path import strategy nor accurate `sideEffects` metadata, consider whether a different library is worth the switch.

**Pitfall 2: Over-splitting into a request storm.**

The tell: Lighthouse shows a dramatically longer load time after you added aggressive code-splitting, even though the total bytes are similar. The network waterfall shows a cascade of many small chunk requests, each waiting for the previous to complete or all firing simultaneously and competing for bandwidth.

Fix: set a minimum chunk size in your bundler configuration so tiny modules are merged rather than emitted as separate files. Audit your dynamic imports: if a module is under roughly 20 KB uncompressed and is needed within the first few seconds of interaction, it probably belongs in a shared chunk rather than a lazy one. Code-splitting is a tool with diminishing returns past a certain granularity.

**Pitfall 3: Treating lazy as free.**

The tell: your initial bundle is small and Lighthouse scores look great, but users who navigate to the checkout or the data grid or the settings panel notice a visible loading delay and the app feels slow on those pages.

Fix: measure per-route bundle sizes, not only the initial chunk. For your most business-critical routes (signup, checkout, core workflow), treat the lazy chunk size with the same seriousness you treat the initial chunk. A user spending most of their session on the analytics dashboard should not be paying 400 KB of JS every time they land on it just because it is technically "deferred."

**Pitfall 4: Shipping two versions of the same library.**

The tell: in the treemap you see two rectangles for React, or two for lodash, or two for a date library — at different version numbers. The bundle is paying twice for the same functionality.

Fix: run your package manager's deduplication command. Check whether conflicting version ranges in your `package.json` and your dependency tree's `package.json` files can be resolved to a single version. Lock the shared dependency to a compatible version in your root manifest using the package manager's `resolutions` or `overrides` field if necessary. Be cautious with this override approach: it can cause subtle bugs if the library has breaking changes between versions.

**Pitfall 5: Measuring gzipped network size and ignoring parse and execute cost.**

The tell: you compare two library options by their gzipped transfer size, pick the smaller one, and are surprised that the page is not meaningfully faster. Or you report a "bundle size win" based on Brotli-compressed sizes but see no improvement in Total Blocking Time.

Fix: measure the uncompressed (parsed) size of the bundle, not only the compressed transfer size. The uncompressed size is what the parser and JIT compiler see. A library that compresses well from 80 KB to 20 KB still costs 80 KB of parse work. Additionally, use the DevTools Performance panel or Lighthouse's Total Blocking Time to confirm that a bundle size reduction actually reduced main-thread pressure, not just transfer time.

**Pitfall 6: Assuming CommonJS dependencies are tree-shakeable because you import them with ES module syntax.**

The tell: your import statement uses `import { x } from 'lib'`, which looks like a tree-shakeable named import, but the treemap still shows the entire library.

Fix: check what the bundler is actually resolving. Many packages list an ESM entry point in the `module` or `exports` field of `package.json`, but the actual files are CommonJS. Check the library's source files: if they use `require` and `module.exports`, the ESM wrapper is cosmetic and tree-shaking will fail. The solution is either to find the library's genuine ESM build (some ship both under different entry points), use a different library that is genuinely ESM, or accept that this dependency will ship in full and treat it as a fixed cost to minimise through other means.

---

## Terms used

- **Bundle** — the bundler's combined JavaScript output; the entry/initial bundle ships on every page load while lazy chunks load on demand.
- **Bundle analyzer / treemap** — a visualisation where rectangle area equals module weight, turning a vague "large bundle" into a ranked list of specific culprits with names and sizes.
- **Tree-shaking** — dead-code elimination that removes exports nobody imports; works only when the bundler can statically prove they are unreachable.
- **sideEffects** — a `package.json` field declaring which modules have import-time side effects; `"sideEffects": false` tells the bundler it may safely drop any unused module from this package.
- **Barrel file** — an index module that re-exports many sub-modules; importing through it can pull the entire set into the bundle and defeat tree-shaking.
- **CommonJS** — the `require`/`module.exports` module system; its dynamic nature prevents the static analysis tree-shaking depends on, unlike ES modules.
- **Code-splitting** — breaking one bundle into chunks loaded on demand, typically via dynamic `import()`, so the initial load ships only what the first view needs.
- **Dynamic import()** — the runtime syntax that loads a module on demand, producing a separate chunk; the primary mechanism for route- and component-level code-splitting.
- **Deferred cost** — the trap that code moved to a lazy chunk is not deleted; a user who reaches that route still pays the full parse, compile, and execute cost.
- **Main thread** — the single browser queue that handles script, style, layout, paint, and user input; JS parse, compile, and execute all compete here.
- **Long task** — any task occupying the main thread for more than roughly 50 milliseconds, during which the browser cannot respond to user input.
- **Total Blocking Time (TBT)** — a lab metric summing main-thread blockage beyond 50 ms between FCP and interactivity; a useful lab proxy for responsiveness pressure and a direct consequence of heavy JS execution.

---

## Going deeper

**Read:**
- Your bundler's documentation on the `sideEffects` field and tree-shaking configuration — the specific mechanisms differ between webpack, Rollup, and Vite, and the defaults are not always conservative.
- The package.json `exports` field documentation, which governs which build of a library (CJS or ESM) the bundler resolves; understanding this is the key to diagnosing tree-shaking failures.
- The Coverage panel in Chrome DevTools, which shows what percentage of each JavaScript file you loaded was actually executed during the session. A file with 80% unused coverage is a candidate for splitting or replacement.

**Practice:**
- Run your bundle analyzer on a real application and fill in the artifact template completely before making any changes. The ranked list before any remediation is the foundation. Then apply one remedy, measure, and record the delta.
- Introduce a deliberate barrel file in a test project and observe in the treemap that the entire barrel is included; then switch to a direct sub-path import and observe the tree-shaking succeed. Seeing the failure mode firsthand makes it intuitive in future audits.
- Split one route out of your initial bundle and use the DevTools Network panel in incognito to confirm: (a) the entry chunk is smaller, (b) the lazy chunk file appears only when you navigate to that route, and (c) a fresh load of the homepage no longer downloads the lazy chunk at all.

**Bridge to Rung 6:** Shrinking the bundle tells you what code the page needs. Rung 6 asks the complementary question: among the code it does need, what should it load first? The resource-hint family — `preload`, `prefetch`, `modulepreload` — and the Fetch Priority API let you express intent about ordering. The risk in Rung 6 mirrors the risk in this lesson: just as over-splitting creates request storms, over-preloading demotes the one resource that mattered. Priority is zero-sum, and bandwidth is finite. The next lesson is about using that budget with precision.
