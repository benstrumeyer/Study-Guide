Vite. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/high-level-lesson.md)
5. [Scaffold And Run Your First Vite App](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L01-scaffold-and-run-your-first-vite-app.md)
6. [Why The Dev Server Is Instant Native Esm](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L02-why-the-dev-server-is-instant-native-esm.md)
7. [Dependency Pre Bundling And The Cache](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L03-dependency-pre-bundling-and-the-cache.md)
8. [Config Modes And Environment Variables](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L04-config-modes-and-environment-variables.md)
9. [Assets Css And Static Handling](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L05-assets-css-and-static-handling.md)
10. [The Production Build And Code Splitting](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L06-the-production-build-and-code-splitting.md)
11. [The Plugin Api And Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L07-the-plugin-api-and-lifecycle.md)
12. [Mastering Hmr And The Hot Update Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L08-mastering-hmr-and-the-hot-update-pipeline.md)
13. [Ssr Library Mode And Multi Target Builds](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L09-ssr-library-mode-and-multi-target-builds.md)
14. [Architecting Builds Environment Api And Webpack Migration](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/lessons/L10-architecting-builds-environment-api-and-webpack-migration.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/vite/dictionary.md)


Part 1. Index.

Vite, Frontend Build Tool.
From "I ran npm create vite" to "I configure and extend Vite and know why it is fast."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: scaffold and run your first vite app
L02: why the dev server is instant native esm
L03: dependency pre bundling and the cache
L04: config modes and environment variables
L05: assets css and static handling
L06: the production build and code splitting
L07: the plugin api and lifecycle
L08: mastering hmr and the hot update pipeline
L09: ssr library mode and multi target builds
L10: architecting builds environment api and webpack migration


Part 2. Rubric.

Vite, Frontend Build Tool: 1 10 Self Assessment Rubric.

Vite is a frontend build tool with two distinct jobs: a near instant development server that exploits native ES modules in the browser, and a production bundler (historically Rollup, now Rolldown in Vite 8) that optimises assets for deployment. The levels below are deliberately concrete, each rung names a thing you can do or explain, not a vague feeling of comfort. Read them top to bottom and stop at the last one where every anchor still feels shaky.
Note on Vite 8: Vite 8.0.0 shipped in March 2026 and replaced esbuild (transforms) and Rollup (production bundler) with a unified Rust toolchain: Rolldown (bundler) and Oxc (transformer/linter). The dev server and production build now share the same module resolution and transform paths. All API names below reflect Vite 8 current docs; check vite.dev for exact flag names when in doubt, the Rust based tools still evolve quickly.

Verified against Vite 8.0.x docs and release notes (March 2026). Always cross check exact option names at vite.dev/guide, the Rolldown/Oxc integration is still settling.


Part 3. Concepts.

Vite, Frontend Build Tool: CONCEPTS Ladder.

Vite is a frontend build tool that does two distinct things: it runs an instant dev server powered by native ES modules, and it bundles your code for production using a high performance Rust based bundler. As of Vite 8 (released March 2026), that bundler is Rolldown (replacing Rollup) paired with the Oxc transformer (replacing esbuild's transform step), delivering dramatically faster builds while preserving near full plugin compatibility. The ten rungs below take you from zero to the internals that framework authors need.

Rung 1, Beginner Scaffold and Run Your First Vite App.

Cluster: What Vite is and the two things it does; scaffolding and templates; the dev server vs the production build as two distinct modes; project anatomy (index.html as the entry point, ); the npm scripts dev / build / preview; running and viewing the app in a browser.

Run, pick a framework template (React, Vue, Svelte, Vanilla, etc.), then to see Hot Module Replacement live in the browser. When you're ready to ship, produces an optimized output in, and lets you serve that output locally to verify it before deploying. The key insight to nail early: dev never produces a bundle at all, it serves your source over HTTP and transforms files on demand, while build bundles and minifies everything into a static artifact meant for a CDN.

Handle: Scaffold a project with, pick a framework template, run to see HMR live, then and to serve the built output, and articulate in one sentence why dev and build behave differently.

Rung 2, Beginner Why the Dev Server Is Instant: Native ESM.

Cluster: Why old bundlers (webpack) got slow as apps grew; the native ES modules model the browser supports; serving source files over HTTP as ESM with no upfront bundle; on demand, per request transform of only the modules the browser actually requests; the difference between bundle then serve and serve then transform on demand.

Webpack era tools bundle your entire app before the dev server can respond to a single request, a cost that grows linearly (or worse) with app size. Vite flips the model: it starts the server immediately and lets the browser drive module loading via native and dynamic imports, then intercepts each HTTP request to transform just that one file (TypeScript becomes JS, JSX becomes JS, etc.) before handing it back. Because startup requires transforming zero files upfront, cold start time stays roughly constant no matter how large the codebase gets.

Handle: Open the browser Network tab on a running dev server, watch individual module requests stream in as ESM, navigate to a route and observe new modules load on demand, then explain why startup time stays flat as the codebase grows.

Rung 3, Novice Dependency Pre Bundling and the Cache.

Cluster: Why node modules deps are handled differently from your source; CommonJS to ESM conversion; collapsing packages with hundreds of internal modules into few requests to avoid a request waterfall; the pre bundling step (Rolldown/Oxc in Vite 8) and the cache; optimizeDeps include/exclude; cache invalidation and the flag; reading the optimize step in dev logs.

Third party packages in node modules are special: many still ship CommonJS (which browsers cannot load as ESM), and some packages like consist of hundreds of tiny files that would create a waterfall of HTTP requests. Vite pre bundles these dependencies at first startup, converting CJS to ESM and merging many small modules into one, then caches the results in. When you add a CommonJS only package you'll see the pre bundle step run in the terminal; the optimizeDeps.include and optimizeDeps.exclude config options let you control what gets pulled into that cache, and passing to discards the cache and re runs the step from scratch.

Handle: Add a CommonJS only dependency, observe the pre bundle / optimize step and the cache, then use optimizeDeps.include / exclude (and a forced re optimize) to deliberately control what gets pre bundled and verify the change in the Network tab.

Rung 4, Novice Config, Modes, and Environment Variables.

Cluster: The vite.config.js/ file and defineConfig; conditional config via the function form (command, mode); root, base, publicDir, resolve.alias; modes (development / production / custom) and the flag; file loading order and the VITE prefix rule for client exposure; import.meta.env vs process.env; loadEnv; static replacement of define.

vite.config.ts is where all project level configuration lives; wrapping your config object in defineConfig gives you TypeScript intellisense for free. You can export a function instead of an object to receive and return different config per situation, handy for dev only source maps or prod only CDN base paths. Environment variables are loaded from, and files in priority order; only variables prefixed VITE are statically replaced and exposed on import.meta.env in client code, which is how Vite prevents you from accidentally leaking secrets.

Handle: Write a vite.config.ts with a resolve alias and a custom mode, create / / files, expose a VITE prefixed variable through import.meta.env, and prove that non prefixed secrets never reach the client bundle.

Rung 5, Intermediate Assets, CSS, and Static Handling.

Cluster: Importing assets as URLs; the directory vs imported assets and when each is hashed; the assetsInlineLimit threshold for inlining small files as base64; CSS handling out of the box (PostCSS, CSS Modules via, preprocessors like Sass), and query suffixes; import.meta.glob for bulk imports; for asset references.

Importing an image or font directly in JavaScript  gives you back a hashed URL that Vite manages, your asset is fingerprinted for long lived caching and emitted to the build output. Files dropped in bypass this system entirely: they are copied verbatim without hashing, so use only for assets that must have a fixed URL (favicons, robots.txt). CSS Modules are opt in with a filename; Sass and Less work after installing the preprocessor package with no extra config. Vite's query suffix system (, ) lets you import the same file in different ways for different use cases, and lazy loads an entire directory of modules in one expression.

Handle: Import an image and observe its hashed output URL, drop a file in to see it pass through unhashed, use a CSS Module plus a and a import, and load a folder of files with import.meta.glob, then explain when to use vs an import.

Rung 6, Intermediate The Production Build and Code Splitting.

Cluster: Why production still bundles instead of shipping raw ESM (request waterfalls, compression, tree shaking); the bundler under build (Rolldown in Vite 8); build options (outDir, sourcemap, target, minify); automatic code splitting and for route level chunks; manualChunks / advanced chunk control; the vendor chunk strategy; preload/modulepreload injection; reading the build output and chunk sizes; bundle analysis.

Even though native ESM works in all modern browsers, shipping thousands of unbundled source files to production would mean thousands of HTTP round trips and no cross module tree shaking. The production build, powered by Rolldown in Vite 8, solves this by bundling, minifying (via Oxc), and tree shaking your code into a small set of hashed chunks. Any import call you write becomes an automatic split point, letting each route load only its own chunk on demand; you can further control chunk assignment with build.rollupOptions.output.manualChunks to isolate vendor code into a separately cacheable file. Vite also injects tags so the browser prefetches adjacent chunks before they're needed.

Handle: Convert a route to a to produce a separate chunk, configure chunk splitting (manualChunks or Rolldown's chunk controls) to isolate vendor code, run the build, and read the emitted chunk map to confirm the split and explain why it improves load.

Rung 7, Advanced The Plugin API and Lifecycle.

Cluster: Plugins as a Rollup compatible interface plus Vite specific extensions; the universal build hooks (resolveId, load, transform, buildStart/buildEnd); Vite only hooks (config, configResolved, configureServer, transformIndexHtml); ordering with and; virtual modules and the convention; plugin context utilities; where each hook sits in the dev vs build pipeline.

A Vite plugin is a plain object (or factory function returning one) with hook methods. The universal hooks, resolveId, load, transform, run in both dev and build because Rolldown implements the same interface as Rollup; Vite specific hooks like configureServer (inject dev server middleware) and transformIndexHtml (rewrite index.html) only apply in the context where they make sense. Virtual modules let a plugin synthesize a file that doesn't exist on disk: you intercept a special module ID in resolveId, prefix it with to mark it private, and return synthetic content in load. The and flags control where your plugin sits relative to Vite's own built in transforms, and restricts a plugin to one mode entirely.

Handle: Author a small plugin that resolves and loads a virtual module, transforms a custom file type, injects a tag via transformIndexHtml, and uses enforce + apply to control ordering and phase, then trace each hook to its point in the dev and build pipelines.

Rung 8, Advanced Mastering HMR and the Hot Update Pipeline.

Cluster: How HMR works over the WebSocket channel and the module graph; what makes a module hot updatable vs triggering a full reload; the import.meta.hot client API (accept, accept with deps, dispose, prune, invalidate, data, custom events via on/off/send); framework HMR boundaries (React Fast Refresh, Vue) vs plain modules; the hotUpdate plugin hook to customize update propagation; debugging why an edit forces a full page reload.

When you save a file the Vite dev server re transforms it, walks the module graph to find every importer, and sends a WebSocket message describing what changed. If a module in the chain has called, the update stops there and the module replaces itself in place, preserving the rest of the page. If no module in the chain accepts the update, Vite falls back to a full page reload. The dispose callback lets you clean up side effects (timers, event listeners, WebSocket connections) before the old module instance is discarded, while prune fires when a module is removed from the graph entirely. The hotUpdate plugin hook (introduced in Vite 6, stable in Vite 8) runs per environment and lets plugins intercept the update event, filter affected modules, or emit custom client events via import.meta.hot.send / import.meta.hot.on.

Handle: Add import.meta.hot.accept with a dispose handler to a hand written module so its state survives edits, send a custom HMR event from a plugin's hotUpdate hook and handle it on the client, and diagnose one case where an edit forces a full reload instead of a hot swap.

Rung 9, Expert SSR, Library Mode, and Multi Target Builds.

Cluster: Server side rendering with Vite: middleware mode dev server, the server/client module graphs, transforming server modules, and the move from server.ssrLoadModule toward the ModuleRunner / Environment API (with future.removeSsrLoadModule to surface deprecations); ssr.noExternal / ssr.external; library mode (build.lib) for shipping packages, entry points, formats (es/umd/cjs), externalizing peer deps, and emitting types; choosing app vs library output.

In SSR mode Vite runs the dev server with so you can drop it into an Express or Hono server; it maintains separate module graphs for the client and the server so HMR still works for both. The legacy API is deprecated, replaced by, which is the Environment API's way of loading a module and can run the runner in a separate thread or process. Setting in your config surfaces all remaining usages so you can migrate before the next major breaks them. Library mode (build.lib) is a completely different output target: instead of an HTML driven app bundle it emits es, cjs, or umd files suitable for publishing to npm, with peer dependencies externalized via rollupOptions.external.

Handle: Build the same code two ways: stand up a middleware mode SSR dev server that renders on the server and hydrates on the client, then reconfigure build.lib to ship it as a distributable library with externalized peer deps and multiple output formats.

Rung 10, Master Architecting Builds: Environment API and Webpack Migration.

Cluster: The Environment API as the unified model behind dev, build, SSR, and edge/worker runtimes (multiple named environments, per environment plugins, ModuleRunner running in separate threads/processes), primarily for framework and tooling authors; the Vite 8 consolidation onto Rolldown/Oxc and the gradual migration path plus the auto converting rollupOptions/esbuildOptions compatibility layer; migrating a webpack project to Vite, mapping loaders to plugins/built ins, dev server and proxy config, env conventions, dynamic import globbing in place of require.context, and CommonJS interop pitfalls.

The Environment API is Vite's unified internal model: every runtime target (client, SSR, edge worker, Cloudflare Pages, etc.) is a named Environment instance with its own module graph, plugin list, and associated ModuleRunner. This is primarily a framework author API, if you're building Nuxt, Remix, SolidStart, or a custom SSR framework on top of Vite, the Environment API is how you describe and coordinate multiple runtimes in a single dev session. At the bundler level, Vite 8 completed the consolidation onto Rolldown and Oxc: existing rollupOptions and esbuildOptions config is auto converted by a compatibility layer, and the npm package offers a drop in migration target for teams that want to adopt Rolldown incrementally before upgrading Vite itself. Migrating a webpack project involves mapping loaders to Vite plugins or built in handling (CSS, assets, TypeScript all work without config), replacing require.context with import.meta.glob, porting devServer.proxy to server.proxy, and carefully handling any remaining CommonJS interop that Rolldown's compatibility mode doesn't resolve automatically.

Handle: Migrate a non trivial webpack app to Vite end to end, map loaders/plugins, port dev server proxy and env handling, replace require.context with import.meta.glob, and sketch a multi environment build (e.g. client + SSR/edge) using the Environment API, explaining the Rolldown consolidation and the migration path.


Part 4. High Level Lesson.

Vite: From First Scaffold to Build Architecture, A Complete Mini Course.

Vite is a frontend build tool with two distinct jobs bolted onto one CLI: an instant development server that exploits native browser ES modules instead of bundling, and a production bundler, historically Rollup, now (as of Vite 8, March 2026) the Rust based Rolldown paired with the Rust transformer Oxc, that produces optimized, cache friendly output for deployment. Every confusing thing about Vite traces back to that one seam: dev mode serves source files unbundled and transforms on demand; build mode bundles everything because the constraints of a real network are totally different from localhost.

By the end of this lesson you will be able to: scaffold and run a project and explain why dev/build differ; explain exactly why the dev server is instant; control dependency pre bundling; write conditional config and manage environment variables safely; handle every category of static asset and CSS; configure production bundling and code splitting; write a real plugin; master the HMR pipeline down to the WebSocket message; stand up SSR and ship a library from the same codebase; and reason like a build architect about the Environment API and a webpack to Vite migration.

Note on versioning: this lesson describes Vite 8 (shipped March 2026), which replaced esbuild (dev transforms, dependency pre bundling) and Rollup (production bundling) with a unified Rust toolchain, Rolldown (bundler) + Oxc (transformer/minifier). Rolldown is designed to be API compatible with Rollup's plugin interface, and a compatibility layer auto converts old rollupOptions/esbuildOptions config. Because this toolchain was still settling through early to mid 2026, several exact option names below carry an explicit "verify against current docs" flag, treat those as the shape of the concept, not a guaranteed frozen API surface.

How to use this lesson.

Read top to bottom, each level assumes the previous one. When you hit a "Prove it" line, actually do it if you have five minutes; the concepts compress much better once your hands have touched them. Ask me to go deeper on any concept, run through pitfalls again, or quiz you level by level, that's what the rest of this chat is for.

The 10 Level Map.

Level 1, Scaffold and Run Your First Vite App.

Capability: Run, pick a template, explain in one sentence why Vite exists, and know that dev/build/preview are three distinct modes.

Cluster: what Vite is and the two things it does; scaffolding and templates; dev server vs. production build as distinct modes; project anatomy (index.html as entry point, ); the three npm scripts; running and viewing the app.

Teaching.

The single mental model to nail here: dev never produces a bundle at all. It serves your source over HTTP and transforms files on demand. build bundles and minifies everything into a static artifact meant for a CDN. Think restaurant kitchen: during service, the chef cooks à la minute, fast, fresh, exactly what's ordered, nothing pre made. That's. At close, the same kitchen shifts to meal prep mode for a catering van, every dish assembled, boxed, ready for a venue with no kitchen of its own. That's. is the chef tasting the boxed meal to confirm it survived packaging, it serves the real output locally so you can sanity check before deploying.

is a separate npm package (not bundled inside vite itself) invoked via. It knows a long list of templates (vanilla, vue, react, svelte, solid, qwik, each with a variant) and generates the thinnest possible skeleton: no routing, no state management, no CSS framework, no test harness, just, and a near empty vite.config.js. Everything else is your call.

The other genuinely architectural choice: index.html is the entry point, not a JS file. Older bundlers (webpack, Parcel, classic Rollup) started from a JS entry and discovered HTML downstream. Vite inverts this, it reads index.html, finds, and traces the module graph outward from there. This is why after a build has its script tags rewritten to hashed, bundled assets, while during dev the same file just proxies straight through to your source, transformed live.

The three scripts, and what actually runs:

While runs, Vite watches your files; on save it re transforms only the changed module and pushes an update over WebSocket so the browser swaps it in place with no full reload and no lost state (assuming the module or a framework integration like has registered an HMR boundary, full mechanics in Level 8).

Why does production bundle at all, when the dev server proves ESM works fine unbundled? Because a real network is not a loopback interface. Hundreds of individual HTTP requests for individual modules is slow over real latency; a small number of carefully split, heavily cacheable bundles is fast. The dev server doesn't have that constraint because it's talking to localhost at effectively zero latency, this is the seam the whole rest of the course keeps returning to.

Prove it: Scaffold with, pick a template, run and see HMR live, then and, and say aloud, in one sentence, why dev and build behave differently.

Level 2, Why the Dev Server Is Instant: Native ESM.

Capability: Explain why old bundlers got slower as apps grew, and articulate bundle then serve vs. serve then transform on demand without hand waving.

Cluster: why webpack era tools got slow at scale; the native ES modules model; serving source over HTTP as ESM with zero upfront bundle; on demand per request transform of only requested modules; the difference between the two dev server philosophies.

Teaching.

Picture a library with 50,000 books. A traditional bundler is a librarian who photocopies every book every morning before opening, staples the whole thing into one stack, and hands the entire stack to whoever wants just chapter three of one novel. Add more books, opening time grows. Vite is a librarian who opens the doors immediately and fetches exactly the one book a patron asks for, doing any quick edits needed (TypeScript becomes JS, JSX becomes JS) on the spot.

Mechanically: modern browsers natively understand import/export, the ES Module (ESM) spec, standardized in ES2015, supported since roughly 2018. A tag tells the browser to fetch that file, parse its imports, and fire off further requests recursively, the browser is its own dependency resolver, no bundler required. Vite sits between the browser and the filesystem: every file the browser requests hits Vite's HTTP server (a Connect based middleware stack), runs through the plugin pipeline (resolveId becomes load becomes transform), and comes back as valid plain JavaScript. The browser never sees TypeScript or JSX, but Vite never touches a file that wasn't requested.

The crucial insight: this per request pipeline runs only for files the browser actually asks for. If you have 300 components and the current route mounts 12, Vite transforms 12, the other 288 are never touched. This is why adding 30 empty files to doesn't slow dev server startup at all: nothing is crawled upfront.

Contrast with what webpack had to do at every cold start: read the entry file, recursively crawl every require/import reachable from it, run each through configured loaders, stitch everything into an in memory bundle, write it to a virtual filesystem, then start the HTTP server. Steps 1, 6 happen serially every time, and the crawl touches every module even if you only open one route, cost proportional to graph size. Vite's cold start skips the graph crawl entirely; the ceiling is "bind a port and load plugin config," milliseconds regardless of project size.

Vite historically used esbuild, a Go based compiler, dramatically faster than Babel because it's native compiled and parallelized, to do these per request syntax transforms (stripping TypeScript types, compiling JSX) during dev. In Vite 8 this transform role moves to Oxc, the Rust transformer that underlies Rolldown. Either way: this is a syntax transform, not bundling. Bundling, combining many files into fewer files, is strictly the production build job (Rolldown), never a dev server job.

Native ESM couldn't power a dev server like this before 2018 for two reasons: incomplete browser support, and the request waterfall problem, a deep import tree means many sequential round trips, tolerable at sub millisecond localhost latency but unusable over a real network. That's exactly why Vite scopes the unbundled approach to development only and switches to a real bundler for build.

Prove it: Open DevTools Network tab on a running dev server, hard refresh, and watch a waterfall of individual / requests stream in, each with the plain JS response, TypeScript already stripped. Click into a lazy route and watch a brand new module request appear only at that moment. Then explain why startup time doesn't grow with codebase size.

Level 3, Dependency Pre Bundling and the Cache.

Capability: Explain why node modules is treated differently from your own source, and use optimizeDeps to fix a missing or mis bundled dependency.

Cluster: why deps get different treatment than source; CommonJS to ESM conversion; collapsing packages with hundreds of internal modules to avoid a request waterfall; the pre bundling step (Rolldown/Oxc in Vite 8) and the cache; optimizeDeps.include/exclude; cache invalidation and; reading the optimize log.

Teaching.

Restaurant kitchen again, but now the split is within the kitchen: mise en place (stocks, sauces prepped hours ahead because nobody wants to wait forty minutes mid service) versus à la minute (cooked fresh per ticket). Your own source files are à la minute, that's Level 2. Your dependencies in node modules are mise en place: prepped once at startup, cached to disk, never touched again until something invalidates the cache.

This split exists because node modules has two structural problems native ESM serving can't absorb:
Format mismatch, a large fraction of npm packages still ship CommonJS (require/module.exports), which browsers cannot execute at all.
Request waterfalls from micro modules, even valid ESM packages sometimes split internals across hundreds of tiny files ( has 600+). Loading those directly would mean 600+ sequential HTTP requests to satisfy a single import.

Pre bundling solves both in one pass: Vite does a lightweight static scan of your source (parsing import statements, not executing code) to find bare specifiers resolving into node modules. For each discovered package it resolves the entry point, recursively bundles all internal sub modules into one flat ESM file, wraps any CJS require/module.exports in an ESM adapter, and writes the result to. As of Vite 8 the engine doing this is Rolldown (previously esbuild); the on disk output is served with headers, keyed by a content hash in the query string, safe because the URL changes whenever the underlying content does.

The cache's brain is metadata.json inside. Vite checks a hash derived from your lockfile, any patches, relevant vite.config.js fields, and NODE ENV on every startup. Hash match becomes skip the optimizer entirely and serve straight from cache. Hash mismatch (e.g., you installed a new package, which changes the lockfile) becomes automatic re bundle.

Your own source is never pre bundled, the two worlds never cross (library mode and SSR bend this rule; that's Level 9 territory).

The auto discovery heuristic isn't perfect, and optimizeDeps.include/exclude exist to correct it in both directions:
include forces a package into pre bundling even if Vite's static scan missed it, common when a dependency is imported dynamically inside a conditional or injected by a plugin, so the scanner never sees a static specifier. Symptom without the fix: the page mid session suddenly does a full reload because Vite discovered the dep at runtime, optimized it on the fly, and had to reload to serve the now cached version.
exclude removes a package from pre bundling, appropriate only for packages that are already lean, single file, valid ESM. Excluding a CJS only package breaks it outright, since the browser then receives raw require calls it can't execute.

(as in ) discards the disk cache and reruns the optimizer from scratch, useful when you suspect the cache is stale in a way the hash check didn't catch, or after manually editing a linked local package (packages linked via or workspace symlinks resolving outside node modules are, by default, not pre bundled, they're treated like source, and you must explicitly include them if you want them treated as deps).

Vite 8 keeps optimizeDeps.esbuildOptions working by silently converting it to optimizeDeps.rolldownOptions under the hood, old config doesn't break, it's translated.

Prove it: Install a CommonJS only package, start the dev server, watch the "Pre bundling dependencies" log line and find the converted file in. Then deliberately exclude a lean ESM package, force reoptimize, and watch the Network tab flip from one flattened file to many individual module requests.

Level 4, Config, Modes, and Environment Variables.

Capability: Write a vite.config.ts with defineConfig, branch by command/mode, and prove that only VITE prefixed variables ever reach the browser bundle.

Cluster: vite.config.js/ and defineConfig; conditional config via the function form (command, mode); root, base, publicDir, resolve.alias; modes (development/production/custom) and; loading order and the VITE prefix rule; import.meta.env vs. process.env; loadEnv; static replacement via define.

Teaching.

The mental model here is a customs checkpoint. Everything in your files sits on the server side of a border. A variable without a VITE stamp never crosses into the browser bundle, it's available to build time tooling (your config, plugins, server side logic) but that's it. A variable with the stamp gets baked into the bundle as a literal string and is reachable at runtime via import.meta.env.VITE YOUR KEY. This is a deliberate security boundary, not a naming convention, it's exactly the kind of guardrail that has historically prevented shipping database credentials into production JS.

vite.config.ts is discovered automatically at the project root (///). It runs in Node, so full Node APIs are available. defineConfig is literally an identity function, its only job is giving your editor/TypeScript full type information; it has zero runtime effect.

The function form, is how you get conditional config. command is during and during. mode is the active mode string. This is also the only way to read env vars inside the config file itself, via the exported helper, pass as the prefix to get every variable, including un prefixed secrets, for build tooling use. You cannot reference import.meta.env inside vite.config.ts directly: files load after the config is first evaluated (because the config can change where they live, via envDir/root).

Key options you'll set constantly:
root, the directory Vite treats as project root (defaults to wherever vite.config lives).
base, public URL root for the built output ( for a subpath deploy, or a full CDN URL). Rewrites all asset references at build time.
publicDir, files here (default ) are copied verbatim into, no hashing, no transform, bypass the module pipeline entirely.
resolve.alias, maps import prefixes to filesystem paths, so resolves cleanly. Always use path.resolve, relative string targets are not resolved against the config file location.
define, compile time textual string replacement, not a runtime lookup. gets substituted literally wherever the bare identifier appears in source, even inside dependencies (unlike import.meta.env, which only touches your app code).

Modes are a named slot controlling two things: which files load, and what import.meta.env.MODE reports. Built ins are  and; you can define arbitrary custom modes (staging, qa) via.

loading order, later files winning on conflict:
(always)
(always; gitignored, machine local secrets)
(only for that mode)
(only for that mode; gitignored)

Shell env vars already set when you run vite always win over any file.

import.meta.env always carries MODE, DEV, PROD, SSR, and BASE URL, plus any VITE prefixed vars. These are statically replaced at build time, the bundler finds literal references to import.meta.env.PROD and substitutes true/false directly, which is what makes blocks fully dead code eliminated in production. The flip side: because it's a textual substitution, dynamic access does not work, cannot be resolved; you must write out the full dotted path literally.

One genuine gotcha worth internalizing explicitly: mode is decoupled from DEV/PROD. Running still sets, because PROD/DEV derive from NODE ENV, which the command (build vs dev) controls, not. If staging genuinely needs, you must set explicitly in; otherwise branch your own logic on.

process.env is a Node concept, not polyfilled generally in Vite's browser bundle (except process.env.NODE ENV specifically, shimmed for library compatibility). Use import.meta.env in browser code; process.env remains normal in config/server code.

Prove it: Write a vite.config.ts with a resolve alias and a custom mode, create //, expose a VITE prefixed var through import.meta.env, and grep the built output to prove the non prefixed secret never appears while the prefixed one does.

Level 5, Assets, CSS, and Static Handling.

Capability: Correctly choose between and import for any given asset, and use the query suffix system deliberately.

Cluster: importing assets as URLs; vs. imported assets and hashing; assetsInlineLimit; CSS out of the box (PostCSS, CSS Modules, preprocessors); /// suffixes; import.meta.glob.

Teaching.

Think of Vite as a smart mail sorter between your source and the browser. Anything that passes through via import gets opened, fingerprinted with a content hash, and routed through an optimized pipeline, returns a resolved URL string that, in production, becomes. The hash is derived purely from file bytes: unchanged content becomes unchanged hash becomes the browser's long lived cache entry stays valid; changed content becomes new hash becomes automatic cache bust, no manual versioning needed.

(configurable via publicDir, default ) is a pass through tray: files here are copied verbatim to the root of, no hashing, no transform, referenced by root absolute string paths like. The critical rule: never import a file from, that routes it through the asset pipeline and produces a wrong or duplicated path. Use only for things that must keep an exact, stable filename (robots.txt, favicon.ico, files linked from outside the app entirely).

Very small imported assets get inlined as base64 data URLs below the build.assetsInlineLimit byte threshold, avoiding a separate network request for something tiny; / override this per import regardless of size.

The query suffix system is an escape hatch, a sticky note saying "don't do the default thing for this one import", force resolution as a URL string even for file types Vite wouldn't normally treat as assets (WASM you'll fetch manually, worklets)., import file contents as a plain string, no URL, no network request, bytes embedded directly in the bundle (GLSL shaders, SVG text you'll manipulate in JS).
/, import a script as a Worker/SharedWorker constructor; can combine as.
/, force or forbid base64 inlining.

import.meta.glob is a Vite specific compile time transform (not a web standard) expanding a glob into a map of paths becomes import functions. Lazy by default; imports everything synchronously up front; or refine what each entry resolves to. Hard constraint: all pattern arguments must be string literals, Vite performs static analysis at build time and cannot enumerate a computed/variable pattern. This silently produces wrong (usually empty) results if violated, so it's a common migration trap (see Level 10's webpack require.context mapping).

is a native ESM idiom Vite detects and rewrites at build time (hashing the referenced file), while working unmodified in dev and even outside Vite entirely, valuable when you want code portable to non Vite environments. The limitation mirrors import.meta.glob: the path segment must be statically analyzable; template literals with runtime variables generally won't work reliably.

CSS works with zero config for the common cases: plain imports inject styles during dev and get extracted into chunked files during build. Any file named is automatically a CSS Module, the import returns an object mapping original class names to locally scoped generated ones (styles.primary becomes Button primary 3jx92), configurable via css.modules (including for hyphenated class names). PostCSS is auto discovered from postcss.config.js with zero extra Vite config. Sass/Less/Stylus work after installing just the preprocessor package, no Vite plugin required, and Vite enhances resolution so aliases and url rebasing work correctly inside preprocessed files. Production CSS minification defaults to Lightning CSS (Rust based). CSS code splitting automatically extracts CSS belonging to each async chunk into its own file loaded alongside it, preventing flash of unstyled content; disable via.

Decision rule, compressed: if you reference it in source (JS/CSS), import it and let Vite hash/optimize it. If it must have a fixed name reachable from outside the app (or you never reference it in code at all), put it in.

Prove it: Import an image and watch its hashed output filename appear in; drop a file in and confirm it passes through unhashed; wire up a CSS Module plus a and a import of the same file type; load a folder with import.meta.glob.

Level 6, The Production Build and Code Splitting.

Capability: Configure chunk splitting to isolate vendor code, run a build, and read the chunk size table to confirm and explain the improvement.

Cluster: why production still bundles (waterfalls, tree shaking, compression); the bundler under build (Rolldown in Vite 8); build options (outDir, sourcemap, target, minify); automatic code splitting via dynamic import; manual chunk control; vendor chunk strategy; modulepreload injection; reading build output; bundle analysis.

Teaching.

Even though native ESM works everywhere, shipping thousands of unbundled files to production is a trap for four concrete reasons: (1) request waterfalls, sequential fetches as the browser discovers each import one at a time; (2) no cross file tree shaking without a full graph static analysis, which only a bundler performs; (3) minification requires renaming, safe only when the bundler knows nothing external references a symbol by name; (4) compression is more effective on concatenated code, gzip finds repeated patterns better across one large file than across many fragments.

Through Vite 7 the production bundler was Rollup, well regarded for tree shaking and its plugin API; dependency pre bundling used the separate tool esbuild. Vite 8 consolidates both roles into Rolldown, API compatible with Rollup's plugin interface but reportedly dramatically faster on large codebases. Practical consequence: build.rollupOptions is deprecated in favor of build.rolldownOptions, and the object/function forms of manualChunks are gone, replaced by. (This surface moved quickly through 2025, 2026; always check current Vite/Rolldown docs for exact field names.)

A chunk is one output JS file. Chunks are created two ways:
Automatically, at every import call site, makes the bundler emit About.jsx and its transitive deps into their own chunk, fetched only when that code path executes. No config needed; this is the semantically correct default for route level splitting.
Manually, via chunk grouping config, for caching strategy reasons the bundler can't infer on its own, most classically, a vendor chunk. Your app code changes every deploy; react//your UI library are stable for weeks. If they're mixed into one chunk, every deploy invalidates the browser's cache for stable vendor code too. Isolating vendor code into its own chunk means only the (typically much smaller) app chunk changes hash on deploy.

In Vite 8/Rolldown, vendor isolation looks like:

Each group takes name (chunk filename stem), test (RegExp against module path), priority (higher wins on multi match), and minSize/maxSize (soft target thresholds, not hard limits). The Vite 7 equivalent used build.rollupOptions.output.manualChunks as an object  or function, still auto converted by Vite 8's compatibility layer for most simple cases.

Minification defaults to the Oxc powered minifier in Vite 8, swappable to; CSS minification defaults to Lightning CSS. Source maps: true (separate files), (base64 in the chunk), or (separate files with no comment, the right production choice for error tracking services like Sentry without exposing source to end user DevTools). build.target controls transpilation floor (default, roughly Chrome/Edge 111+, Firefox 114+, Safari 16.4+ as of the 2026 01 01 snapshot, verify current browser list).

Modulepreload injection: Vite automatically adds for statically known chunk dependencies of entry chunks, so the browser fetches them in parallel before it even needs them, eliminating the sequential fetch chain that would otherwise occur even with bundling. For dynamic imports, Vite's generated runtime fires equivalent preload requests for the target chunk's own static dependencies at the moment the dynamic import call executes. A modulepreload polyfill ships by default for browsers lacking native support; disable via only if you're certain of your target browser matrix.

Reading the terminal's chunk map after:

The gzip column is what matters for real world load time. Vite warns (not errors) when an uncompressed chunk exceeds build.chunkSizeWarningLimit (default 500 kB), a signal worth investigating on mobile, not an automatic failure.

Prove it: Convert a route to import, add a codeSplitting.groups vendor entry, build, and confirm in the chunk map that editing app code changes the entry chunk's hash while the vendor chunk's hash stays stable.

Level 7, The Plugin API and Lifecycle.

Capability: Write a plugin that resolves/loads a virtual module, transforms a custom file type, injects HTML via transformIndexHtml, and controls ordering with enforce/apply.

Cluster: plugins as a Rollup compatible interface plus Vite specific extensions; universal hooks (resolveId, load, transform, buildStart/buildEnd); Vite only hooks (config, configResolved, configureServer, transformIndexHtml); ordering via enforce/apply; virtual modules and the convention; plugin context utilities; hook placement in dev vs. build.

Teaching.

Model the plugin system as a chain of tollbooths on a highway that every file travels, whether the dev server or the production bundler is driving. Some booths exist only on the "dev highway" (the WebSocket channel for HMR), some only on the "build highway" (chunk manifest generation), most sit on a shared stretch both use. A plugin adds a new booth. The clever part: Vite's shared hooks are Rollup's hooks, resolveId, load, transform were defined by Rollup long before Vite existed, and Vite wired the same hooks into its dev server module resolution so one plugin serves both highways unmodified.

A plugin is a plain object (or factory returning one) with a name and hook methods, registered under. Vite flattens nested arrays, so a factory can return a suite of plugins at once.

Hook ordering, Vite sorts all plugins into a fixed sequence: alias resolution becomes user plugins with becomes Vite core plugins becomes user plugins with no enforce (default slot) becomes Vite build plugins becomes user plugins with becomes Vite post build plugins (minify, manifest). Within a tier, plugins run in array order. enforce repositions the whole plugin in this stack, it does not reorder hooks within one plugin relative to each other.

apply restricts which pipeline a plugin runs in: (dev only), (build only), or a function for finer conditions. Omitting it means both.

Universal (Rollup compatible) hooks, run on both highways unless restricted by apply:

In dev, resolveId/load/transform fire on demand, per browser HTTP request, this is precisely how the dev server preserves instant startup even with plugins installed. In build, Rolldown drives the same hooks across the full graph eagerly.

Vite only hooks, Rollup ignores these if the plugin is ever reused outside Vite:

Virtual modules are how a plugin synthesizes a module with no corresponding file on disk. The convention: a user facing ID like, resolved internally to, the leading null byte  signals to other plugins and Vite's internals "this is not a real path; skip file watching and sourcemap path logic for it." Always apply the prefix in resolveId and check for it (not the un prefixed form) in load:

transform must return null/undefined (explicit pass through to the next plugin), a plain string (new code, no sourcemap), or. Silently returning undefined after actually mutating code drops it, always return the shape when you genuinely transformed something.

transformIndexHtml can return a rewritten HTML string, an array of tag descriptors, or. Each descriptor. Its ordering is controlled by an property on the hook descriptor itself, a completely separate mechanism from the plugin level enforce, and a very common source of confusion ( on the plugin does not make the HTML injection run first; you need on the transformIndexHtml object).

Inside any Rollup compatible hook, this is the plugin context: resolves the way the bundler itself would; emits an output file; this.error/this.warn report with proper source attribution; inspects a graph node.

Prove it: Author a plugin with resolveId+load for a module, a transform for a custom extension, a transformIndexHtml tag injection, and enforce/apply set deliberately, then trace, for each hook, exactly where it fires in dev vs. build.

Level 8, Mastering HMR and the Hot Update Pipeline.

Capability: Add import.meta.hot.accept with dispose so state survives edits, send a custom HMR event from a plugin, and diagnose a forced full reload.

Cluster: HMR over the WebSocket channel and the module graph; what makes a module hot updatable vs. triggers a full reload; the import.meta.hot client API (accept, dispose, prune, invalidate, data, custom events); framework HMR boundaries (React Fast Refresh, Vue); the hotUpdate plugin hook; debugging forced full reloads.

Teaching.

Picture live theater: when an actor flubs a line, nobody evacuates and rebuilds the set, a stagehand whispers the correction and the show continues. That's HMR. A full page reload is the evacuation: all state gone, browser starts from zero. The catch: the stagehand needs to know which parts of the show can absorb a mid scene correction. Not every module can, if its side effects are baked into the DOM or other modules' closures, silently swapping it would desync everything. The explicit signal a module gives is: "I promise to handle my own replacement cleanly." A module that calls accept is an HMR boundary, the blast radius of any edit stops there.

Mechanically: opens a WebSocket connection per browser tab, maintained by the injected runtime. On save, the file watcher (chokidar) notifies Vite, which: (1) identifies the changed module's node in its in memory module graph, (2) walks the importers edges upward looking for the nearest ancestor that declared itself a boundary, (3) if found, sends with the URLs to re fetch, (4) if no boundary exists before the graph root (your main.js), sends instead. The client then dynamically re imports the changed module fresh via native ESM (bypassing the old in memory copy) and invokes the registered accept callback.

The module graph (each node a ModuleNode, tracking importers, importees, and self accepting status) is what makes propagation precise rather than a guess, Vite doesn't rebuild anything, it just walks edges.

Three calling forms of accept:
Self accept, the module handles its own replacement.
Accept one dependency.
Accept several.

Path strings must match the import specifier exactly as written in source, not the resolved filesystem path, a common silent failure mode.

registers cleanup run before the new version takes over, cancel timers, remove listeners, disconnect sockets. is lighter: fires only when the module is fully removed from the graph (no longer imported by anything), not on every update.

import.meta.hot.data is a plain object persisting across hot swaps of the same module, the mechanism for handing state forward:

Ordering matters: dispose runs before the new module's top level code executes, and before accept fires, data handoff is strictly old instance writes, new instance reads, one direction.

is an action, not a lifecycle callback, call it from inside an accept handler when you discover at runtime that the update can't apply cleanly; Vite propagates the invalidation to the next boundary up, or triggers a full reload if none exists.

The hotUpdate plugin hook (Vite 6+, environment aware, superseding the older handleHotUpdate) lets a plugin intercept every file change event server side:

Returning suppresses the default path (your custom event takes over entirely); returning undefined lets Vite proceed normally; returning a filtered array changes exactly which modules get invalidated. The client receives custom events with, and can send to the server with, received via, a genuine two way channel for developer tooling.

Framework HMR boundaries: you rarely call accept yourself in React or Vue because the framework plugin does it for you. uses React Fast Refresh, it wraps / files exporting only React components with boundary code that preserves hook state across edits without unmounting. The catch: if you add a non component export (a plain constant, utility function) to such a file, Fast Refresh may decide the file no longer qualifies and falls back to a full component remount (state lost, though still not a full page reload). This is the most common "why did my state reset?" surprise in React+Vite projects, the fix is keeping utility code out of component files.

Full reload triggers, in order of frequency: (1) no accept boundary anywhere up the chain to root; (2) a circular dependency in the update path, which Vite can't safely order; (3) a plugin's hotUpdate explicitly returns (Vite itself does this for vite.config.js changes); (4) invalidate called with no boundary above; (5) React Fast Refresh degrading on a non component export; (6) the module isn't tracked in the graph at all (e.g., loaded via into a Worker). Listening to the built in client event is the standard diagnostic tool for tracing which of these fired.

Prove it: Write a hand rolled module with accept+dispose that survives edits, send a custom event from a hotUpdate hook and handle it client side, then remove the accept call and observe, and explain, the resulting full reload.

Level 9, SSR, Library Mode, and Multi Target Builds.

Capability: Stand up a middleware mode SSR dev server that hydrates on the client, then reconfigure the same code as a build.lib distributable with externalized peers.

Cluster: SSR with Vite, middleware mode dev server, separate server/client module graphs, transforming server modules; the move from server.ssrLoadModule to the ModuleRunner/Environment API (with future.removeSsrLoadModule to surface deprecations); ssr.noExternal/ssr.external; library mode (build.lib), entry points, formats, externalizing peer deps, emitting types; choosing app vs. library output.

Teaching.

Every prior level used Vite in default "app mode": index.html entry, dev server serving that HTML, a self contained deployable bundle. This level covers two other first class modes professional engineers reach for constantly.

SSR mode: your own Node server (Express, Fastify, whatever) owns the HTTP lifecycle; Vite steps back to pure module transformer duty, nested inside your server as middleware rather than sitting in front of it. Food truck vs. professional kitchen module analogy: app mode is a food truck handling the whole customer experience end to end; middleware mode is a kitchen module a full restaurant calls on for one task, "render this soup right now."

In SSR, Vite maintains two module graphs simultaneously: a client graph (browser targets, HMR injected) and a server graph (Node targeted transforms, no HMR injection, CJS interop enabled). These are managed through the Environment API, formalized in Vite 6. Each environment (client, ssr, and any custom ones) has its own module graph, its own applicable plugins, and its own ModuleRunner, an object that imports a URL by running it through that environment's transform pipeline, potentially in a separate thread or process.

The legacy still works but is deprecated as of Vite 6, the replacement is. To surface remaining legacy usage without ripping it out yet:

Middleware mode: paired with (critical, without, Vite still tries to serve index.html itself and your catch all route handler never fires). Vite still serves assets, transforms, and the HMR WebSocket, but exposes vite.middlewares, a Connect app you mount into your own server. Your route handler then reads index.html, calls to inject HMR/preload tags, calls to get the server render function, calls it, and splices the resulting HTML into the template before responding. rewrites error stack traces via source maps so dev errors point at your actual source, not compiled output, worth calling in every SSR error handler.

Externalization: for the SSR environment, Vite decides per dependency whether to externalize (let Node's native require/import load it directly, faster, the default for most packages) or internalize (run it through Vite's transform pipeline first). ssr.noExternal forces internalization, necessary for packages shipping raw untranspiled syntax or using Vite specific features like import.meta.glob, which Node can't parse natively. ssr.external forces externalization even for linked workspace packages (which Vite internalizes by default to give them HMR). If a package appears in both, noExternal wins.

A genuine SSR pitfall worth internalizing: module level state is shared across all requests in the same Node process, because Node's module cache keeps one instance alive. Never store per request data in module scope in server rendered code, pass it through function arguments or request scoped context, or one user's data will leak into another's response.

Library mode (build.lib) is a completely different output target: instead of an HTML driven, hashed chunk tree app bundle, Vite emits raw module format files (, ) meant for. Peer dependencies (React, Vue) must be marked external in rollupOptions, never bundled, or consumers get a second copy and often break (classic symptom: "rendered more hooks than during the previous render"). For UMD/IIFE output specifically, every externalized dependency also needs a globals mapping  so the UMD wrapper can rewrite the import into a window global reference, omitting this throws ReferenceError at script tag load time.

build.lib.formats choices:

CSS in library mode is emitted as a standalone rather than auto injected via JS, consumers must explicitly; there's no automatic injection. (community plugin) generates a rolled up alongside the build for proper TypeScript support.

The genuinely striking part of this level: the same source component can be developed via SSR middleware mode and shipped via build.lib, one codebase, environment variable toggled config, two entirely different production artifacts.

Prove it: Stand up a middleware mode SSR dev server rendering server side and hydrating client side, then reconfigure build.lib for the same component with externalized peer deps and multiple output formats.

Level 10, Architecting Builds: Environment API and Webpack Migration.

Capability: Migrate a non trivial webpack app end to end, and sketch a multi environment build using the Environment API.

Cluster: the Environment API as the unified model behind dev, build, SSR, and edge/worker runtimes (named environments, per environment plugins, ModuleRunner in separate threads/processes); the Vite 8 Rolldown/Oxc consolidation and the gradual migration path plus the auto converting compatibility layer; migrating webpack, loaders to plugins/built ins, dev server proxy, env conventions, require.context becomes import.meta.glob, CJS interop pitfalls.

Teaching.

Picture a large city's 1970s water system: functional, but seventeen pipe standards, three pumping stations that don't talk to each other, tribal knowledge per block. That's a mature webpack project. Migrating to Vite is less "swap the engine" and more rebuilding the plumbing around one unified standard, so a junior engineer can read the whole config in ten minutes. The Environment API extends the analogy: now you're supplying not just homes (the browser) but a hospital needing sterile water (SSR/Node) and a field camp on different infrastructure entirely (edge workers), the old model had no concept of differentiated consumers; the Environment API models each explicitly from one control panel.

The Vite 8 consolidation, concretely:

The compatibility layer is the practical unlock: Vite 8 auto converts existing rollupOptions and optimizeDeps.esbuildOptions into Rolldown/Oxc equivalents, so most Vite 7 working projects work on Vite 8 with zero config changes. For large or uncertain migrations, is a stepping stone npm package: it backports Rolldown into Vite 7 without any other Vite 8 change, letting you isolate "did this break because of Rolldown?" from "did this break because of Vite 8?", swap vite becomes, fix Rolldown specific issues, run the full suite green, then swap to real.

The Environment API formalizes what was previously implicit: different consumers need different module graphs. Every project gets client (browser, hashed assets, HMR via ) and ssr (Node resolve conditions, no HMR, externalized packages) by default; you can declare custom environments (edge for Cloudflare Workers, a WebWorker environment, an RSC layer), each configurable with its own resolve.conditions (which package.json exports conditions to honor, e.g. ), resolve.external, build.outDir, and a plugin pipeline scoped via applyToEnvironment. Each environment is backed by a BuildEnvironment (build time) or DevEnvironment (dev time) instance with a fully independent module graph, the same bare specifier can resolve to a browser shim in client and a full Node implementation in ssr with zero collision, because they're different nodes in different graphs entirely. ModuleRunner/RunnableDevEnvironment is the unified successor to ssrLoadModule, capable of running in a separate worker thread or process for true runtime isolation during dev.

The webpack becomes Vite conceptual map, the core of any real migration:

The migration workflow, phase by phase:
Audit every loader/plugin, classify as built in / has a Vite plugin / Rollup compatible as is / needs custom work. Install Vite alongside webpack (don't delete webpack yet). Move index.html to project root, strip HtmlWebpackPlugin template tokens, add the tag explicitly.
Fix the five common breaks:
Env vars: rename /bare vars to, replace every process.env.X reference with import.meta.env.VITE X; shim process.env.NODE ENV via define if a dependency reads it directly.
require.context becomes import.meta.glob: eager loading maps to; lazy loading (the more common webpack pattern) maps to the default lazy form, called with. The path argument must be a string literal in both, a computed directory string throws a build error.
CommonJS interop: require in your own source throws in the browser (no CJS runtime there), convert to import/export. Third party CJS is handled automatically by pre bundling; force include a package if it doesn't pre bundle cleanly.
Static assets: webpack's CopyWebpackPlugin output maps to; everything else imported in JS just works identically to before, hashed automatically, no loader needed.
Aliases: resolve.alias semantics map over directly; add if you don't want to duplicate tsconfig.json path aliases into vite.config.ts.
The Rolldown stepping stone for large projects, as described above.
Wire up the Environment API if you need multiple runtime targets, declare each with their own resolve.conditions/build.outDir/entry point, build per environment with, and swap any dev server SSR loading over to.

Recurring pitfalls worth naming explicitly: bare require in source throwing "require is not defined" in the browser console; import.meta.glob erroring on a non literal path; silent undefined from a forgotten VITE prefix; third party packages assuming a global process object that Vite doesn't polyfill by default (fix with a targeted define shim, or for full Node global needs); asset 404s from base left at default when webpack's output.publicPath pointed at a CDN; and Rolldown plugin compatibility edge cases in less common hooks like renderChunk/generateBundle where the Rollup API compatibility isn't 100% identical.

Prove it: Migrate a real webpack app end to end using the checklist above, and separately sketch a multi environment config (client + SSR or edge) using the Environment API, explaining the Rolldown consolidation and the stepping stone in your own words.

Glossary.

apply (plugin option), Restricts a plugin to, or a conditional function. Omit to run in both.

assetsInlineLimit, Byte threshold below which imported assets get base64 inlined instead of emitted as separate files. Ignored in library mode (everything inlines there).

assetsInclude, Extends the file extensions Vite treats as static assets.

base, Public URL root baked into all asset references in the build output; must end in.

build.cssCodeSplit, Whether async chunk CSS is extracted per chunk (default true) or collected into one file.

build.lib, Config activating library mode: entry, name, formats, fileName, instead of an HTML driven app build.

build.minify / build.target, Minifier choice (Oxc by default in Vite 8) and browser compatibility floor for transpilation.

build.rollupOptions / build.rolldownOptions, Passthrough config merged into the bundler. Vite 8 auto converts the former into the latter via a compatibility layer.

chunk, One output JS file; entry chunks correspond to HTML entries, dynamic chunks to import boundaries, vendor chunks group shared deps.

CJS / CommonJS, Node's require/module.exports format; not browser executable. Pre bundling converts it to ESM.

CommonJS interop, The translation layer (Rolldown/Oxc in Vite 8) making CJS named imports work correctly for ESM consumers.

code splitting, Breaking output into multiple on demand chunks, automatic at import boundaries or manual via codeSplitting.groups.

codeSplitting.groups, Rolldown's replacement for Rollup's manualChunks; array of objects.

configResolved / configureServer / configurePreviewServer, Vite only hooks: read final config; attach dev server middleware; attach preview server middleware.

create vite, Standalone scaffolding CLI, separate from vite itself.

CSS Modules, files auto scoped to locally unique class names, exported as a name mapping object.

define replacement, Static, textual, compile time string substitution of bare identifiers, applied even inside dependencies.

dependency pre bundling, One time startup conversion + flattening of node modules deps into ESM, cached in.

dev server, The vite/ process: native ESM serving, on demand transform, no bundle step, HMR, pre bundling.

dynamic import, a code splitting boundary and lazy load point.

enforce (plugin option), /, repositions a whole plugin in the sorted plugin stack.

Environment API, Vite 6+ formal model of isolated runtime targets (client, ssr, custom), each with its own module graph, plugins, and ModuleRunner.

esbuild, Go based compiler; used pre Vite 8 for dev transforms and pre bundling. Replaced by Oxc/Rolldown in Vite 8.

ES modules (ESM), import/export, standardized ES2015, natively executed by browsers over HTTP.

externalized peer deps, Dependencies marked external in a library build; left as bare imports for the consumer to supply.

Fast Refresh, React's state preserving HMR strategy via; requires component only exports per file.

handleHotUpdate / hotUpdate, Plugin hooks for HMR interception; hotUpdate (Vite 6+, environment aware) supersedes the older, deprecated handleHotUpdate.

HMR (Hot Module Replacement), Swapping only changed modules into a running app via WebSocket, without a full reload.

import.meta.env, Build time populated object with MODE, DEV, PROD, SSR, BASE URL, plus VITE prefixed user vars. Statically replaced; no dynamic key access.

import.meta.glob, Compile time glob to module map transform; pattern must be a string literal.

import.meta.hot, The HMR client API object (accept, dispose, prune, invalidate, data, on/send); undefined in production.

import.meta.url, Native ESM meta property; Vite rewrites it to the correct hashed URL in production builds.

library mode, build.lib config producing distributable package files instead of an app bundle.

load hook, Plugin hook supplying module source after resolveId; essential for virtual modules.

loadEnv, Helper for reading values inside vite.config.ts, before import.meta.env exists.

manualChunks, Vite ≤7's chunk grouping API (object or function); replaced by codeSplitting.groups in Vite 8.

middleware mode, server.middlewareMode starts Vite without its own HTTP port, exporting Connect compatible middlewares to mount in your own server.

mode, String (development/production/custom) controlling which files load and import.meta.env.MODE; decoupled from DEV/PROD.

ModuleRunner, Vite 6+ API executing modules in a target environment's runtime, possibly in a separate thread/process; replaces server.ssrLoadModule.

module graph, Vite's in memory map of served modules and their importer/importee edges; drives HMR propagation.

modulepreload, auto injected for known chunk dependencies to eliminate sequential fetch chains.

native ESM, Browser executed ESM without a bundler; the foundation of the dev server's speed.

node modules/.vite, On disk pre bundle cache; metadata.json tracks a hash of lockfile/config/NODE ENV for invalidation.

on demand transform, Transforming a file only when the browser requests it, never speculatively.

optimizeDeps, Config namespace for pre bundling: include, exclude, force, entries.

output formats, Library mode module formats: es, cjs, umd, iife.

Oxc, Rust based JS/TS parser/transformer/minifier (VoidZero) that replaces esbuild in Vite 8's dev transforms and minification.

plugin API, Vite's extension interface, a superset of Rollup's; universal hooks run both dev and build, Vite only hooks are context specific.

PostCSS, Auto applied CSS post processor via postcss.config.js, zero extra Vite config.

preview server; statically serves for accurate local pre deploy verification.

production build, output: bundled, tree shaken, minified, code split files via Rolldown (Vite 8) or Rollup (≤7).

publicDir, Directory (default ) copied verbatim to root, no hashing.

query suffix, /////, per import overrides of default asset handling.

request waterfall, Sequential fetch performance problem from deep unbundled import chains; mitigated by pre bundling (dev) and modulepreload (prod).

resolve.alias, Import prefix to filesystem path mapping; requires absolute path targets.

resolveId hook, Plugin hook intercepting module resolution; essential for virtual modules and import remapping.

rolldown vite, Transitional package running Vite 7 with Rolldown as bundler; a migration stepping stone before full Vite 8.

Rolldown, Rust based bundler (VoidZero) that is Vite 8's unified engine for both pre bundling and production builds; Rollup plugin API compatible.

rollupOptions compatibility layer, Vite 8's auto translation of rollupOptions/esbuildOptions into Rolldown/Oxc equivalents.

Rollup, The JS bundler Vite ≤7 used for production; influenced Rolldown's plugin API design.

SSR (Server Side Rendering), Rendering app code in Node to produce HTML; Vite maintains separate client/server module graphs for it.

ssr.noExternal / ssr.external, Force a dependency through Vite's transform pipeline, or force it to stay externalized/native required.

ssrLoadModule, Legacy dev time SSR module loader; deprecated in Vite 6 in favor of ModuleRunner.

transform hook, Plugin hook mutating source code after load, chained across plugins.

transformIndexHtml, Vite only hook rewriting HTML entry points; has its own separate from plugin enforce.

tree shaking, Bundler dead code elimination via full static graph analysis; requires ESM syntax.

universal hooks, Rollup standard hooks (resolveId, load, transform, buildStart, etc.) behaving identically in dev and build.

virtual module, A plugin synthesized module with no file on disk; internal ID prefixed with by convention.

vite.config, Auto discovered project config file; may export an object, a defineConfig wrapped object, or a function.

VITE prefix, Required prefix for variables to reach the client bundle via import.meta.env; the core client exposure security boundary.

Vite, Frontend build tool by Evan You: native ESM instant dev server + Rollup/Rolldown production bundler. French for "fast."

webpack migration, Porting a webpack project to Vite: require.context becomes import.meta.glob, loaders becomes built ins/plugins, devServer.proxy becomes server.proxy, resolve.alias carries over directly.


Part 5. Scaffold And Run Your First Vite App.

Scaffold and Run Your First Vite App.
One tool, two hats: Vite is a dev server and a bundler, understanding that distinction is the entire mental model for this lesson.

Tier: Beginner Lesson handle: Scaffold a project with, pick a framework template, run to see HMR live, then and to serve the built output, and articulate in one sentence why dev and build behave differently.

Intuition.

Picture a restaurant kitchen. During service, a skilled chef cooks each dish to order the moment a ticket comes in, fast, fresh, nothing pre made sitting under a lamp. That is your dev server: it responds to exactly what the browser asks for, right now, on demand.

At the end of the night, the same kitchen shifts into meal prep mode for the catering van: every dish is assembled, optimized, vacuum sealed, and boxed for efficient delivery to a venue that has no kitchen of its own. That is your production build: a self contained bundle of optimized files that any static file server can hand to any browser.

Vite is both the chef and the meal prep crew. is dinner service. is the catering run. is the chef tasting the boxed meal to make sure it survived packaging.

The other key intuition: index.html is the entry point, not a JavaScript file. Almost every older bundler (Webpack, Parcel, Rollup) traditionally took a JS file as its starting point and discovered HTML as a downstream artifact. Vite inverts this. It starts from index.html, finds the tags inside it, and traces the module graph outward from there. This feels obvious once you see it, but it is a genuine architectural choice that shapes everything else about how Vite works.

What's actually happening.

Vite 8 and the engine underneath.

As of Vite 8 (released March 2026), Vite ships with Rolldown as its single, unified, Rust based bundler for both dependency pre bundling and the production build. Earlier versions used esbuild for the dev time pre bundling step and Rollup for the production build, two separate engines, two separate configurations to reconcile. Vite 8 consolidates them into Rolldown, which is API compatible with the Rollup plugin ecosystem but significantly faster (benchmark results in the range of 10, 30 no faster builds have been reported; check the official Vite 8 release notes for current figures).

For this lesson, the engine change is background knowledge. The commands, the project structure, and the three npm scripts all look exactly the same as they did in Vite 5 or 6. Rolldown is doing more of the work under the hood, invisibly., the scaffolding tool.

is a standalone npm package (not bundled inside Vite itself) that generates a minimal project skeleton from a named template. Using runs the latest published version of that package through npm's convention, no global install needed.

The templates it knows about (as of the current release): vanilla, vue, react, preact, lit, svelte, solid, qwik. The suffix wires up TypeScript. The variant swaps Babel for SWC for faster JSX transforms. Check (https://www.npmjs.com/package/create vite) for the current full list, new templates appear as frameworks mature.

What the scaffold does not include: routing, state management, a CSS framework, a testing harness, or any opinion about your folder structure beyond and. It is the thinnest possible starting point. Everything else is your call.

The three scripts and what runs them.

After scaffolding, package.json has exactly three scripts (the names and commands are the same across every official template):

vite (with no sub command) defaults to the dev server. and are explicit sub commands. You can pass, and other flags to any of them, but out of the box the defaults are fine.

The dev server's relationship to index.html.

When you hit (Vite's default port, check current docs if this has changed), Vite reads index.html from the project root, finds the (or, etc. depending on template), and responds with a transformed version of that file. The browser then requests each imported module in turn. Vite transforms each file individually, on demand, as the browser asks for it. Nothing is bundled together. The browser's native ES module system does the work of wiring files together.

This is why the dev server starts almost instantly regardless of project size, it does not need to process the whole codebase before it can respond to the first browser request. It only transforms what the browser actually needs, when it needs it.

(Lesson L02 covers this mechanism in depth, including what you can see in the Network tab.)

The production build's relationship to index.html.

reads the same index.html, traces the same module graph, but this time it bundles everything together into a set of output files in. The output has its script tags rewritten to point at the bundled, hashed, minified assets. Third party code from node modules lands in separate chunks; your app code lands in others. Asset files (images, fonts) get copied and potentially inlined.

The reason production uses bundling while dev does not comes down to network realities: in a real browser over a real network, making hundreds of individual HTTP requests for individual modules is slower than fetching a small number of carefully split bundles with aggressive caching. The dev server does not have this constraint because it is talking to localhost over a loopback interface at effectively zero latency.

Hot Module Replacement (HMR).

While is running, Vite watches your source files. When you save a change, Vite re transforms only the changed module and pushes the update to the browser over a WebSocket connection. The browser swaps the new module into the running application without a full page reload, no state is lost (as long as the changed module and its dependants have properly written HMR acceptance code, which framework integrations like provide for you automatically).

For this lesson, you just need to know it exists and feel it working. Lesson L08 goes deep into exactly how the HMR pipeline works.

The workflow (copy this).

Follow these steps in order. You will end up with a working Vite project and a firsthand feel for all three scripts.

Prerequisites: Node.js 20.19+ or 22.12+ installed. Run to confirm. If you are behind, use nvm or fnm to upgrade.

1. Scaffold a new project.
pulls the current published scaffolder. You can pin a version  but latest is correct for learning.
passes to the scaffolder itself (the separator is required by npm 7+). Swap react for any template name from the list above.
The scaffolder creates a directory named. You can name it anything.

If you omit, the scaffolder runs an interactive prompt asking you to choose a framework and variant. Try this the first time to see the full list of options.

2. Enter the project and install dependencies.

is required before anything else. The scaffold does not run it for you.

3. Start the dev server.

You will see output like:

Open in your browser. You should see the default Vite + React (or whichever framework you chose) welcome page with an animated logo.

4. Make a live edit.

Open (or App.tsx / App.svelte / App.vue depending on your template) and change any visible text, say, change to. Save the file. Watch the browser update without a full reload. That is HMR.

5. Stop the dev server with.

6. Run the production build.

Watch the terminal. You will see Rolldown processing your modules, then a summary of output chunks with sizes. When it finishes, inspect the directory:

Note the hashed filenames, the hash is derived from the file's content, so the filename changes only when the content changes. This enables aggressive long term caching in production: a file whose name has not changed can be served from cache forever.

7. Preview the production build.

Output will show a different port (typically 4173, check current docs). Open it. The page looks identical to dev, but now you are being served the contents of exactly as a CDN or static host would serve them. If something works in dev but breaks in preview, you have discovered an environmental difference between the dev server and the production bundler. (This is rarer now that both use Rolldown, but still possible.)

8. Articulate the key distinction.

Close your browser and try to say aloud, in one sentence, why dev and build behave differently. A working answer: "The dev server serves source files as individual native ES modules so it can start instantly and do HMR, while the production build bundles them into hashed chunks so they can be cached and delivered efficiently over a real network."

Produce the artifact.

After following the workflow above, your project should look like this. Use it as a reference checklist:

Key things to verify:
index.html lives at the project root, not inside.
index.html contains. Open it and confirm.
vite.config.js imports defineConfig from and (for the React template) react from. It is a plain JavaScript (or TypeScript) file, not a JSON blob.
does not exist until you run. It is listed in and should never be committed.
The three scripts in package.json are exactly.

Minimal vite.config.js from the React template for reference:

This is the entire config. No entry point to specify (Vite finds index.html automatically at the project root), no output directory to name (defaults to ), no loaders to configure. For a beginner project, you rarely need to add anything here.

Pitfalls.

"I ran and got a prompt, not a project."
That is expected if you omit. The scaffolder is asking you to choose a framework interactively. Use the arrow keys, press Enter, and it will finish. If you want non interactive (for scripts or habit), pass.

"The dev server port is already in use."
Vite will actually auto increment the port if 5173 is taken, check the terminal output for the actual URL it printed. If you want a specific port.

"I changed a file and nothing updated in the browser."
A few possible causes: (a) you saved the wrong file, double check the path; (b) you are editing a file outside the module graph (e.g. a file in does not go through the module graph and will not trigger HMR); (c) your component does not accept HMR, the framework plugin handles this for top level components, but lower level module changes sometimes cause a full reload, which is also fine.

"The build output has no file, where did my styles go?"
For small projects, Vite may inline CSS into the JS bundle. For larger projects it extracts it. If you need a separate CSS file, check the build.cssCodeSplit option. But for a beginner project, do not worry about this, just verify the page looks right in preview.

"I opened directly in my browser (double clicking the file) and it is blank."
The built app uses absolute asset paths by default (starting with ). File system access does not support absolute paths. Always use (which runs a real local HTTP server) to test the build, never open the HTML file directly.

" shows an old version of my app."
preview serves whatever is currently in. If you changed code since your last, the preview is stale. Run again, then.

"I edited index.html and the browser did not hot reload."
HTML changes do cause a full page reload (not a module swap), which is intentional, there is no way to hot swap DOM structure the way you can swap a module. You will see a brief flash and then the updated page. This is correct behavior.

"My framework (React/Vue/Svelte) is not listed as a dependency in package.json."
Yes it is, run or look at package.json under dependencies. The scaffolder installs the framework. vite itself lives in devDependencies because the bundler/dev server is a build time tool, not a runtime dependency.

Terms used.

create vite
The standalone npm scaffolding package  that generates a Vite project skeleton from a named template. Separate from vite itself.

Dev server
The Vite process started by (vite with no sub command). Serves source files as native ES modules over HTTP, watches for changes, and pushes HMR updates over WebSocket. Does not bundle.

Production build
The output of. Bundles, minifies, and hashes your source into files in that any static file server can deliver.

Preview server
The static file server started by. Serves the contents of locally so you can verify the production build before deploying. Not a substitute for the dev server during development.

index.html as entry point
In Vite's model, index.html at the project root is the starting node of the module graph, not a JS file. Vite reads it, finds tags, and traces the dependency graph from there.

HMR (Hot Module Replacement)
The mechanism by which Vite pushes changes to specific modules into the running browser application without a full page reload, preserving application state. Provided by the framework plugin (, etc.).

The output directory for. All files inside it are generated artifacts; it is listed in and should never be committed to version control.

A directory for static assets that should be served as is, bypassing the module system. Files placed here are copied verbatim into and referenced by their path, not via import. Contrast with assets inside, which go through the module graph and can be imported.

Rolldown
The Rust based bundler that Vite 8 uses as its unified engine for both dependency pre bundling and production builds. Replaces the previous two engine setup (esbuild + Rollup). API compatible with the Rollup plugin ecosystem. (See the Vite 8 announcement for current details.)

vite.config.js
The project level Vite configuration file (can also be, etc.). Uses defineConfig for type safe configuration. Nearly empty for a beginner project.

defineConfig
A helper exported from vite that wraps your config object in a way that gives editors and TypeScript full type information about every config option. Functionally equivalent to exporting a plain object, but strongly recommended.

Template
A named project skeleton that knows how to generate. Examples: react, vue, svelte, vanilla. Each sets up the appropriate framework dependencies, a minimal example component, and the correct Vite plugin.

Going deeper.

You now have a running Vite project and a firsthand feel for all three scripts. The natural next question is: why is the dev server so fast? You saw it start in milliseconds even though a React project has hundreds of files in node modules. The answer is not that Vite pre processes all of them before starting, it does something more clever.

What to study next:
Open your browser's DevTools Network tab while is running. Filter by JS. Reload the page. Notice that each file in arrives as a separate network request, with its original filename visible in the URL. This is native ES module serving in action.
Then look at the requests for packages like react and, they come from a path and look different. These are pre bundled. Why the different treatment? That is the question Lesson L02 answers.
Read the Vite Getting Started guide to see the official framing of what you just did.

Bridge to Lesson L02, Why the Dev Server Is Instant: Native ESM:
Lesson L02 takes you into the Network tab to watch Vite serve your source files as individual native ES modules, explains why that makes cold start time independent of project size, and shows why third party packages get pre bundled separately, the first hint of the two tier module strategy that defines Vite's architecture.


Part 6. Why The Dev Server Is Instant Native Esm.

Why the Dev Server Is Instant: Native ESM.
Serve, don't bundle: Vite hands your source files directly to the browser as ES modules, transforming each file only the moment the browser asks for it, so startup time stays flat no matter how large the project grows.

Tier: Beginner Lesson handle: Open the Network tab on a running dev server, watch individual module requests stream in as ESM, navigate to a route and observe new modules load on demand, then explain why startup time stays flat as the codebase grows.

Intuition.

Imagine you run a library. You have 50,000 books on the shelves.

A traditional bundler is like a librarian who, every morning before opening, photocopies every single book, staples the pages together into one enormous stack, and hands that stack to every patron who walks in. When someone just wants chapter three of one novel, they still wait for the whole stack to be assembled first. Add more books and opening time gets longer and longer.

Vite is a librarian who opens the doors immediately. The shelves are the source files, they are already there. When a patron (the browser) asks for a specific book (a module), the librarian fetches just that one, makes any quick edits the patron needs (TypeScript becomes JavaScript, JSX becomes JS), and hands it over. Nobody waits for the other 49,999 books.

That is the entire headline difference:
Old model (webpack, Parcel, Rollup dev mode): bundle everything first, then serve.
Vite model: serve immediately, transform on demand as requests arrive.

Because Vite does zero up front work proportional to project size, the cold start time does not grow as your codebase grows. A 20 file app and a 2,000 file app start at essentially the same speed.

What's actually happening.

Why native ESM makes this possible.

Modern browsers, every evergreen browser shipping today, understand the import / export syntax natively. When they see:

they fetch that file over HTTP, parse its import statements, and fire off additional HTTP requests for each dependency, recursively. The browser is its own dependency resolver. No bundler needed.

This is the ES Module (ESM) specification, standardized in ES2015 and supported natively in browsers since around 2018. The key properties that matter here:
Modules are fetched by URL.
Each module is its own file (or a URL that responds with module code).
The browser discovers what to fetch lazily, as it parses each file.
Dynamic import defers loading until that code path executes.

Vite plants its dev server between the browser and your file system. Every file the browser requests arrives at Vite's HTTP server, gets any necessary transform applied ( becomes, becomes, becomes a JS module that injects a tag, etc.), and is sent back as valid ESM. The browser never sees TypeScript or JSX, it sees clean JavaScript, but Vite never touched a file the browser didn't ask for.

The transform pipeline, one request at a time.

Here is the per request path in plain terms:
Browser requests a file, e.g.
Vite intercepts the request in its Connect based middleware stack.
Plugin pipeline runs, Vite's plugin system applies resolveId, load, and transform hooks. For a file this means esbuild strips TypeScript types and compiles JSX.
Transformed module returned, the browser receives plain JavaScript with import statements rewritten to browser valid paths (e.g., bare react becomes ).
Browser parses imports, fires more requests, for each import in the file, steps 1, 4 repeat for that dependency.

The crucial insight: steps 1, 5 run only for files the browser actually requests. If you have 300 components and the current route mounts 12 of them, Vite transforms 12. The other 288 are never touched.

Each import the browser parses fires a new request, only requested files are ever transformed.

Why this was not viable in 2015.

Native ESM has been in the spec for a decade, but two things blocked this approach for a long time:
Browser support was incomplete until roughly 2018, 2019.
Request waterfalls, a deep dependency tree means many sequential HTTP round trips. This is tolerable in development on localhost (sub millisecond RTT) but would be unusable in production over a real network.

Vite targets the development experience only with the unbundled ESM approach. For production it uses Rolldown (the Rust based bundler introduced in Vite 8) to produce a properly bundled, optimized output. The dev server and the production bundler are two distinct tools with different goals. (More on the production side in L06.)

The esbuild role in the transform.

Vite uses esbuild, a Go based JavaScript/TypeScript compiler, to run per request transforms. esbuild is dramatically faster than Babel based alternatives because it is compiled to native code and processes transforms in parallel. Stripping TypeScript types and compiling JSX from a single file takes single digit milliseconds. That is why the on demand model feels instant even when the transform does real work.

Note that esbuild handles syntax transforms (TypeScript, JSX, modern JS syntax) during development. It is not doing module bundling in the dev server. Bundling, combining many files into fewer files, is the Rolldown/Rollup job at build time.

What "bundle then serve" looked like and why it got slow.

To really appreciate Vite's model, understand what webpack (and friends) had to do:
Read entry.js.
Recursively find every require / import in every file reachable from it.
Run each file through its configured loaders (Babel, ts loader, css loader, etc.).
Stitch all transformed modules into one or more bundles in memory.
Write bundles to a virtual file system.
Start the HTTP server.
Now the browser can load the app.

Steps 1, 6 happen in serial for every cold start, and step 2's crawl touches every module even if you only open one route. With 200 modules this takes a couple of seconds. With 2,000 modules it can take tens of seconds. Webpack added caching and incremental builds to mitigate this, but the ceiling was always "time proportional to graph size."

Vite's cold start skips the graph crawl entirely. Nothing is pre processed. The ceiling is "time to bind a port and load the plugin config," which is measured in milliseconds regardless of project size.

The workflow (copy this).

Do this with the project you scaffolded in L01. If you skipped L01, create one now:

Step 1, Open the browser and DevTools together.

Navigate to (or whatever port Vite printed). Open DevTools (F12 / ). Click the Network tab. Make sure the filter is set to All (or JS). Clear the log (the circle with line icon).

Step 2, Hard refresh to see the full cold start.

Press (Windows/Linux) or (Mac) to force a reload with no cache. Watch the Network tab fill up.

Step 3, Observe individual module requests.

You will see a waterfall of requests with URLs like:

These are separate HTTP requests, one per module. The browser is fetching each file individually. Click on and look at the Response tab. You will see plain JavaScript with import statements, not TypeScript. Vite transformed it on the fly.

Step 4, Observe the type attribute on the script tag.

In DevTools, go to the Elements tab and find the tag Vite injected in. It will read:

The attribute is what tells the browser to treat this as ESM and to follow import statements natively.

Step 5, Simulate lazy loading (route level demand).

Open in your editor and add a dynamic import that fires on a button click:

Create the file:

Add a button that calls loadLazy. Back in the browser, clear the Network tab, then click the button. Watch a single new request appear. That file was never fetched until this moment, exactly the on demand model in action.

Step 6, Time the dev server restart.

Stop the dev server  and restart it. Note the milliseconds printed in the terminal. Then add 30 empty files to (a quick shell loop does it) and restart again. The startup time should be essentially unchanged, because Vite never reads those files until the browser asks.

Restart and compare. The timing barely moves.

Produce the artifact.

After completing the workflow above, fill in this analysis template in a comment block at the top of. This is the artifact that proves you internalized the lesson:

A correct answer to question 5 will mention that Vite does not crawl or process files at startup, only on request. A correct answer to question 6 will mention network round trip waterfalls from deep dependency trees over a real (non localhost) connection.

Pitfalls.

Pitfall 1, Confusing the dev server model with the production model.

Mistake: Assuming "Vite doesn't bundle" means you ship unbundled ESM to users.

Fix: Vite's dev server is unbundled. produces a fully bundled output via Rolldown. The two modes have different goals. Never ship the dev server output to production.

Pitfall 2, Thinking every file is served as is.

Mistake: Believing Vite just does a naive file serve and the browser reads directly.

Fix: Browsers cannot parse TypeScript or JSX. Vite applies a transform chain (via esbuild and the plugin pipeline) to every file before sending it. The result is always valid JavaScript. What Vite skips is bundling, not transforming.

Pitfall 3, Misreading the pre bundled deps as "bundled app".

Mistake: Seeing in the Network tab and concluding Vite did a bundle step at startup.

Fix: Dependencies from node modules are pre bundled by Vite at first start and cached on disk. This is a separate optimization for deps, it collapses packages that ship as many small CommonJS files (a request waterfall) into a single ESM file. Your own source code is never pre bundled. The pre bundling step is covered in detail in L03.

Pitfall 4, Expecting instant HMR to mean instant full page reload.

Mistake: Editing a file and being surprised the whole page doesn't reload, or confused when only part of the UI updates.

Fix: Vite uses Hot Module Replacement (HMR), which pushes a WebSocket message to the browser telling it to re fetch just the changed module (or a small set of related modules). This is a feature, not a bug. The browser does not reload the page; it surgically replaces the changed module in memory. Full reload only happens when no HMR boundary can be found. HMR internals are covered in L08.

Pitfall 5, Forgetting means strict mode and deferred execution.

Mistake: Importing a script that relies on document.write or top level var leaking onto window, then being confused when it breaks.

Fix: All ES modules run in strict mode automatically and have their own scope. Variables declared at the top level of a module are not global. Scripts with are also deferred by default (equivalent to defer). These are ES module semantics, not Vite quirks, keep them in mind when integrating legacy scripts.

Pitfall 6, Looking for a bundle.js in the dev server output.

Mistake: Running, then trying to find a bundled file on disk to inspect.

Fix: There is no bundle file during development. The "output" exists only as HTTP responses served in memory. To see the bundled output, run, that writes real files to.

Terms used.

ES Module (ESM)
The standardized JavaScript module system (import / export syntax) defined in ES2015 (ES6). Natively supported by all modern browsers. Files are fetched by URL; the browser resolves the dependency graph by parsing import statements.

The HTML attribute that tells the browser to treat the script as an ES module. Enables native import parsing, enforces strict mode, and defers execution by default.

Native ESM
ESM handled directly by the browser's built in module loader, without any bundler processing. Vite's dev server exploits this to serve source files without bundling them first.

On demand transform
Vite's pattern of running the plugin/transform pipeline for a module only when the browser requests that module's URL. Transforms are never applied speculatively to files that haven't been requested.

Bundle then serve
The traditional webpack/Parcel dev model: the bundler processes and combines all modules into a bundle file before the dev server can respond to any browser request. Cold start time scales with graph size.

Serve then transform on demand
Vite's dev model: the server starts immediately and transforms each file only when a browser request arrives for it. Cold start time is independent of project size.

Cold start
The time from running (or equivalent) to the browser being able to receive the first response. In bundle then serve this includes bundling time; in Vite it is only server boot time.

esbuild
A JavaScript/TypeScript compiler and bundler written in Go. Vite uses it in the dev server for per request transforms (TypeScript stripping, JSX compilation). It is extremely fast because it runs native compiled code and parallelizes work. Distinct from Rolldown, which handles production bundling.

Rolldown
The Rust based bundler used by Vite for production builds (introduced in Vite 8). It replaced Rollup as the default build engine. Rolldown is not used in the dev server, it appears only in. Check the current Vite docs for the latest specifics.

Waterfall (request waterfall)
A chain of HTTP requests where each request can only start after the previous one finishes (because the import is discovered by parsing the previous response). A deep dependency tree without bundling creates long waterfalls that are acceptable on localhost but costly in production.

Dynamic import (import)
A runtime expression that fetches and evaluates a module lazily, only when that line of code executes. Vite serves dynamically imported modules on demand, they are not fetched at page load.

HMR (Hot Module Replacement)
A mechanism where the dev server pushes only the changed module to the browser over a WebSocket, allowing the app to update without a full page reload. Built on the same ESM model, only changed modules are re fetched. Covered in depth in L08.

Pre bundling
Vite's startup step that converts node modules dependencies from CommonJS to ESM and collapses large packages into single files to prevent request waterfalls from deps. Applied only to deps, not to your source. Covered in L03.

Going deeper.

Immediately relevant, read the official "Why Vite" page. The Vite documentation at spells out the two problems (slow server start, slow HMR) with diagrams that exactly match what you saw in the Network tab. Reading it now will cement the mental model with the Vite team's own framing.

Next rung (L03): Dependency Pre Bundling and the Cache. You noticed that deps came from rather than directly. That path is Vite's pre bundle cache, a separate optimization pass that runs on deps at startup so that source file on demand serving can work cleanly alongside CommonJS packages. L03 explains why deps need different treatment, how to control the pre bundle step, and what changed when Rolldown took over the pre bundler role from esbuild in Vite 8.


Part 7. Dependency Pre Bundling And The Cache.

Dependency Pre Bundling and the Cache.
Two worlds, one server: Vite handles your source and your dependencies completely differently, and for good reason.

Tier: Novice Lesson handle: Add a CommonJS only dependency, observe the pre bundle step and the cache, then use optimizeDeps.include / exclude (and a forced re optimize) to deliberately control what gets pre bundled and verify the change in the Network tab.

Intuition.

Picture a restaurant kitchen on a busy Friday night. The chef has two kinds of prep work:
Mise en place, ingredients that take a long time to prepare (stocks, sauces, brined proteins) are prepped before service. Nobody wants to wait forty minutes for their broth to reduce while hungry customers tap their forks.
À la minute, dishes are cooked fresh, to order, when the ticket arrives.

Vite runs the same split in your dev server. Your source files (the things you write) are cooked à la minute: transformed on demand, as the browser requests each module. That is what L02 was about. But your dependencies, the packages in node modules, are your mise en place. They are prepped once, up front, before any request hits the server. The result is stored in a cache so that every subsequent cold start can skip the prep entirely.

This split is not arbitrary tidiness. It exists because node modules has two structural problems that would destroy dev server performance if left unsolved:
Format mismatch. The browser only speaks native ES modules. A huge fraction of npm packages still ship as CommonJS (require, module.exports). The browser cannot execute them at all. Someone has to convert them.
Request waterfalls. Even packages that are already ESM often split their internals across hundreds of tiny files. A classic example: has over 600 internal modules. If the browser loaded those directly, it would fire 600+ sequential HTTP requests just to satisfy one import. Native ESM in the browser is brilliant for your source code, files you control, few in number, but a disaster for that kind of dependency.

Pre bundling solves both problems in a single pass: convert to ESM, then flatten everything into one (or a few) output files per package.

What's actually happening.

The optimizer and its engine.

When you run for the first time (or after the cache is stale), Vite runs an optimizer before serving any requests. As of Vite 8, that optimizer is Rolldown, a Rust based bundler that also powers the production build. Before Vite 8, esbuild was the optimizer engine. The switch to Rolldown unified the dev and production pipelines and made pre bundling significantly faster; check the Vite 8 announcement for exact benchmark figures.
Compatibility note: optimizeDeps.esbuildOptions still works in Vite 8, it is automatically converted to the equivalent optimizeDeps.rolldownOptions under the hood. Old config does not break; it is just translated. Check the current migration guide for any edge cases.

Dependency discovery.

Vite does a lightweight static scan of your source files to find bare imports, anything that resolves into node modules. It does not execute your code; it just parses import statements. The discovered packages form the initial candidate list for pre bundling.

The pre bundling step.

For each discovered dependency Vite:
Resolves its entry point.
Recursively bundles all internal sub modules into a single flat ESM file.
Wraps any CommonJS require/module.exports in an ESM adapter (Rolldown handles this; previously did the job).
Writes the output to.

The resulting files have hashed query strings appended when served to the browser. Those query strings allow Vite to cache the responses aggressively with HTTP headers. Once your browser has seen, it will not re fetch it until the hash changes.

The cache location.

metadata.json is the brain of the cache. It records what was bundled, from which versions, and under what config. A trimmed real world shape looks like this:

marks a dependency that shipped as CommonJS and required the ESM adapter wrap; false means it was already valid ESM. Vite checks this file on every startup against a hash derived from:
Your package manager lockfile (, yarn.lock, bun.lock)
Any patches in your patches folder
Relevant fields in vite.config.js
The current value of NODE ENV

If the hash matches, Vite skips the optimizer entirely and goes straight to serving. If it does not match, the cache is rebuilt. This is why installing a new package automatically triggers a re bundle on the next, the lockfile changed.

What stays unbundled.

Your own source files are never pre bundled. They are served as native ESM, transformed individually on request by Vite's plugin pipeline. The two worlds never cross: node modules becomes pre bundled; becomes on demand. (Library mode and SSR bend these rules, but that is L09 territory.)

Controlling the optimizer: optimizeDeps.

The auto discovery heuristic is good but not perfect. Two things can go wrong:
A dependency is not statically discoverable (created dynamically, injected by a plugin), Vite misses it and the browser gets a raw CJS file it cannot run.
A package is already a lean, single file ESM module that does not need flattening, pre bundling it wastes time and adds an unnecessary indirection.

optimizeDeps.include and optimizeDeps.exclude let you correct both cases manually.

The workflow (copy this).

Work through these steps in order. Each one produces an observable, verifiable result.

Step 1, Start from the scaffold.

If you have not done L01, scaffold a project now:

Step 2, Install a CommonJS only package.

moment is a classic example: it ships CommonJS. Install it:

Start the dev server and watch the terminal output carefully:

You will see a block like:

That message is the optimizer at work. Open, you will find moment.js sitting there as a converted ESM file. Open it: notice the at the bottom. That was not in the original CommonJS source.

Step 3, Observe the Network tab.

In the browser, open DevTools becomes Network tab, filter by JS. Reload the page. You will see, one request, one file, from the cache. The response headers include.
Your own main.js, served directly from, no hash, no cache headers. A completely different treatment.

Compare what would happen without pre bundling: moment's internals reference many other CJS files. Without conversion, the browser would see calls it cannot handle and throw a runtime error before the first line of your code runs.

Step 4, Install a waterfally ESM package.

Stop and restart the dev server (so Vite detects the lockfile change):

The optimizer runs again. In, find. It is a single file. In the Network tab, refreshing the page shows one request for lodash es, not 600+. That is the waterfall elimination in action.

Step 5, Force exclude a package.

Suppose is already valid ESM and small enough that you want the browser to load it directly (to inspect its real module structure in the Network tab as an experiment). Add this to vite.config.js:

Now force re optimization so Vite does not serve the stale cache:

Open the Network tab again. You will now see individual chunk requests instead of the single flat file. For a small, well written ESM package this is fine. For lodash es specifically, this is an experiment, in production you would want it pre bundled.

Revert the exclude when you are done.

Step 6, Force include a dynamically used package.

Some packages are not statically importable, they are required inside conditional logic, loaded by a plugin, or injected into a virtual module. Vite's scanner misses them. Simulate this by removing the top level import and importing inside a function:

Stop the server, delete the cache manually, restart:

Watch the terminal: moment may not appear in the pre bundle list now, Vite's static scan did not see the import. When you click the button, you might see a moment where the browser requests the raw CommonJS moment and Vite has to do an on the fly conversion and trigger a page reload. This is the "dependency discovered at runtime" edge case.

Fix it by explicitly including it:

Restart with:

Now moment is pre bundled regardless of whether Vite's scanner found the import. The runtime reload disappears.

Step 7, Read the optimizer log deliberately.

Add before starting to see verbose optimizer output:

You will see exactly which packages were scanned, which were already cached, and which triggered a re bundle. This is your primary debugging tool when pre bundling behaves unexpectedly.

Produce the artifact.

By the end of this lesson, your vite.config.js should demonstrate deliberate control over the optimizer:

And you should be able to point to three things in the Network tab:
A pre bundled dependency (one file, immutable cache header).
A source file (no hash, no immutable header, transformed on demand).
The before/after of exclude: individual module files vs. the single flat bundle.

Pitfalls.

"Why does Vite reload my page mid session?".

Cause: A dependency was imported at runtime that Vite had not pre bundled. Vite detects the CommonJS (or multi module ESM) dep, optimizes it on the fly, then reloads the page to serve the cached version.

Fix: Add the package to optimizeDeps.include. This forces pre bundling at startup so the runtime surprise never happens.

"I changed my config but Vite is still using the old pre bundle".

Cause: The cache hash includes the vite config, but only certain fields. If you made a change Vite did not notice, or if you are debugging and want a guaranteed fresh start, the cache may lag.

Fix: Start the server with:

Or delete manually. Both are equivalent; is safer because it also clears the browser side query hash.

"I excluded a CJS package and now I get a runtime error".

Cause: The browser cannot execute CommonJS. If you exclude a CJS only package, Vite stops converting it and the browser receives raw calls.

Fix: Only exclude packages that are already valid ESM. When in doubt, let Vite pre bundle it. The overhead is one time at startup, not per request.

"The esbuildOptions I used in Vite 7 are gone in Vite 8".

Cause: Vite 8 replaced esbuild with Rolldown in the optimizer. esbuildOptions no longer directly applies.

Fix: Vite 8 automatically converts optimizeDeps.esbuildOptions to optimizeDeps.rolldownOptions for common cases. For advanced use, migrate to optimizeDeps.rolldownOptions explicitly. Check the migration guide for the exact mapping.

"Pre bundling is slow on first run in CI".

Cause: CI environments often start from a clean state with no cache.

Fix: Cache the directory in your CI pipeline alongside node modules. Because cache invalidation is tied to the lockfile hash, a cache hit on a unchanged lockfile is safe to restore. Most CI systems (GitHub Actions, etc.) support this with a key derived from the lockfile.

"I have a linked local package that is not pre bundled".

Cause: By default, Vite does not pre bundle packages linked via or workspace symlinks that resolve outside node modules. They are treated like source.

Fix: Add the package to optimizeDeps.include. This forces the optimizer to treat it as a dependency and convert it. After making changes to the linked package, restart the dev server with.

Terms used.

Pre bundling (dependency optimization)
The step Vite runs before serving any requests, converting node modules dependencies into single file ESM modules stored in.

Rolldown
A Rust based bundler that powers both the Vite 8 optimizer (pre bundling) and the production build. Replaced esbuild as the optimizer in Vite 8. Check current docs for the exact version boundary.

CommonJS (CJS)
The module format used by Node.js historically: require and module.exports. Not executable in the browser. Pre bundling converts CJS to ESM so the browser can load it.

ESM (ES Modules)
The native browser module format: import / export. Vite's entire dev server architecture is built on native ESM.

Request waterfall
The performance problem where loading one module triggers cascading HTTP requests for its sub modules, each of which must complete before the next batch starts. Pre bundling eliminates this by flattening many modules into one file.

The on disk cache directory where pre bundled dependencies are stored. Contains the compiled JS files and metadata.json, the cache manifest.

metadata.json
The cache manifest inside. Records what was bundled, which versions, and a hash of the inputs (lockfile, config, NODE ENV). Vite checks this hash on every startup.

optimizeDeps.include
A vite.config.js option that forces specific packages into the pre bundle step, even if Vite's static scanner did not discover them.

optimizeDeps.exclude
A vite.config.js option that removes specific packages from pre bundling, letting the browser load them as is. Only safe for packages that are already valid, single file ESM.

optimizeDeps.rolldownOptions
Vite 8+ option to pass Rolldown specific configuration to the optimizer. Successor to optimizeDeps.esbuildOptions.

flag
CLI flag ( or ) that tells Vite to ignore the disk cache and re run the optimizer from scratch.

The HTTP cache headers Vite sets on pre bundled dependency responses. They tell the browser to cache the file for one year and never revalidate, safe because the URL includes a content hash that changes when the file changes.

Static scan / dependency discovery
Vite's lightweight parse of your source files before startup to find bare specifier imports that resolve into node modules. Not execution, just AST level import detection.

Going deeper.

You now understand Vite's two world model: pre bundled dependencies vs. on demand source. The next rung, L04: Config, Modes, and Environment Variables, takes you deeper into vite.config.js itself. You will branch config by command and mode (development vs. production), alias paths, set the base for non root deployments, and master the VITE prefix as a security boundary that controls which environment variables reach the browser. Understanding that boundary is the direct continuation of understanding what Vite controls about your dependency and source graph.

To go deeper on pre bundling specifically:
Read the official Dependency Pre Bundling guide, the canonical source, always current.
Read Dep Optimization Options, the full optimizeDeps API surface.
If you want to understand Rolldown itself: rolldown.rs and the Vite 8 announcement post explain the architectural motivation for the esbuild becomes Rolldown switch.
For the cache in CI pattern, search your CI provider's docs for caching alongside node modules keyed on the lockfile hash.


Part 8. Config Modes And Environment Variables.

Config, Modes, and Environment Variables.
The VITE prefix is a security boundary, not a convention: only explicitly opted in variables ever reach the browser.

Tier: Novice Lesson handle: Write a vite.config.ts with a resolve alias and a custom mode, create / / files, expose a VITE prefixed variable through import.meta.env, and prove that non prefixed secrets never reach the client bundle.

Intuition.

Imagine your project has two kinds of information: things the browser needs to know (the API base URL your frontend calls, the analytics key for tracking page views) and things the browser must never see (your database password, your payment provider secret key, your internal service credentials).

The naïve approach, put everything in a file and let the build tool decide, is exactly the kind of mistake that has shipped database credentials to production JavaScript bundles. Vite's answer is to draw a hard line and make you opt in deliberately on both sides of it.

Think of the VITE prefix like a customs checkpoint at an international border. Everything in your environment file sits on the server side of the border. If a variable doesn't have a stamp that says VITE, customs will not let it through. The variable will exist for build time tooling (plugins, your config file, server side logic), but it will never be written into the JavaScript bundle that ships to users. If a variable does carry the VITE stamp, it passes through, gets baked into the bundle as a literal string, and is accessible at runtime via import.meta.env.VITE YOUR KEY.

That is the entire mental model. Everything else in this lesson is the machinery that implements it.

What's actually happening.

The config file and defineConfig.

Vite looks for vite.config.ts (or, ) in your project root. Because it's executed by Node before any browser code runs, you can use full Node APIs and imports.

The defineConfig helper is just an identity function, it takes a config object and returns it unchanged. Its only job is to give TypeScript (and your editor) the type information it needs to autocomplete every option. Without it you'd need a JSDoc comment pointing at the UserConfig type. With it you get IntelliSense for free.

The function form: branching on command and mode.

The object form is fine when your config is static, but real projects need different behavior in different situations: maybe you want source maps only during development, or a CDN base path only in production. For this, defineConfig accepts a function instead of an object.

The command parameter is whenever you run vite / /, and when you run. The mode parameter is the currently active mode string. Two additional flags, isSsrBuild and isPreview, let you distinguish SSR builds from regular builds and from.

Crucially, the function form is how you read env variables inside the config itself. The files are loaded after the config is first parsed (because the config can change where env files live via envDir and root), so you cannot simply reference import.meta.env inside vite.config.ts. Instead you use the loadEnv helper, which Vite exports, to manually pull in env values at config time.

Key config options you'll use every day.

root, the directory Vite treats as the project root. Defaults to the directory containing vite.config.ts. Relative paths elsewhere in the config are resolved against this.

base, the public base path for all URLs in the built output. Defaults to. Set it to if your app is served from a subdirectory, or to a full CDN URL like for asset delivery.

publicDir, files placed here are served at the root URL as is during dev and copied verbatim (without hashing) into the build output. Defaults to. Files in publicDir bypass Vite's module pipeline entirely, no imports, no transforms, no content hashing.

resolve.alias, maps import prefixes to real paths. The classic use case is replacing deep relative imports  with clean absolute looking ones.

Always use absolute paths for the alias target. Vite will not resolve relative target values against the filesystem, they'll be treated as is and will likely break.

define, performs compile time string replacement across your source. Before building, Vite does a find and replace: wherever it sees the key as a literal identifier, it substitutes the value. This is how you can expose constants that don't go through the env variable system. The replacement is textual, not semantic, the value string is injected as is into the source, so it needs to be valid JavaScript (wrap strings in JSON.stringify).

envPrefix, the prefix filter that decides which env variables pass through to the client. Defaults to. You can change it to any string, or to an array of strings. Setting it to (empty string) is an error, Vite will throw, because it would expose every env variable including secrets.

Modes.

A mode is a named slot that controls two things simultaneously: which files get loaded, and what import.meta.env.MODE reports at runtime.

Vite ships with two built in modes:
development, activated by. import.meta.env.DEV is true, import.meta.env.PROD is false.
production, activated by. import.meta.env.DEV is false, import.meta.env.PROD is true.

You can define your own modes, staging, qa, canary, anything, and activate them with the flag:

This is not just a naming convention. Running with causes Vite to load and in addition to the base and files. It also sets import.meta.env.MODE to and, by default, keeps import.meta.env.PROD as true (because you're still running a production build command). You can override this by setting NODE ENV in the env file if needed, but the usual approach is to let the command determine DEV/PROD and let the mode name drive your own application logic.

file loading order and precedence.

Vite loads env files in this order (later files win on conflicts), always loaded, always loaded; conventionally gitignored so it holds machine local secrets, loaded only when that mode is active (e.g., ), loaded only for that mode; also gitignored

Shell environment variables (those already set when you run vite) take highest precedence, they are never overwritten by files.

One point that trips people up: files are not loaded when the config file is first evaluated. Vite reads the config first to discover options like root and envDir (which change where the env files live), then loads the env files. This means you cannot reference import.meta.env inside vite.config.ts. Use loadEnv instead (demonstrated in the workflow below).

import.meta.env built ins.

Regardless of what you put in your files, Vite always populates these properties on import.meta.env:

Put together, a typical import.meta.env object looks like this at runtime in a staging build:

Note DATABASE URL and INTERNAL SECRET from the files never appear here, only VITE prefixed keys and the built ins make it into this object.

These are statically replaced at build time, the bundler finds every reference to import.meta.env.PROD in your source and replaces it with the literal true or false. This means dead code elimination works: an block will be completely stripped from production builds.

Consequence of static replacement: dynamic access does not work. You cannot do. The substitution is a text transform, not a runtime lookup, so the full dotted path must be written out literally. If you ever need to reference import.meta.env as a string in source (for example, in a comment or a log message), you can break it with a Unicode zero width space.

process.env vs import.meta.env.

process.env is a Node.js concept. In browser code, process.env is not available natively. Some older tools (Create React App, older Webpack setups) polyfilled it and shim process.env.NODE ENV. Vite does not do this by default. Vite's browser runtime uses import.meta.env exclusively. If you have dependencies that reference process.env.NODE ENV, Vite shims that one specific variable to keep compatibility, but do not rely on process.env for your own code in a Vite project. Use import.meta.env instead.

The workflow (copy this).

Step 1: Scaffold the project (if starting fresh).

Step 2: Write the config file.

Replace vite.config.ts with this:

Step 3: Create your files.

Create these four files in the project root.env, base variables, all environments.env.production, overrides for production builds.env.staging, overrides for staging builds.env.local, machine local secrets (add to ):

Make sure and are in your.

Step 4: Use import.meta.env in source code.

In:

Step 5: Run in different modes and observe.

Step 6: Prove that secrets don't reach the bundle.

After running, search the output for the secret:

Open in a text editor and search for INTERNAL SECRET. You will find it nowhere. Search for MyApp and you will find it as a literal string.

Produce the artifact.

Here is the complete skeleton. Fill in your real values and delete the comments before committing.

vite.config.ts

(gitignored)

(usage)

Pitfalls.

Pitfall 1: Forgetting the VITE prefix and wondering why the variable is undefined.

Symptom: import.meta.env.MY KEY is undefined at runtime even though is in your.

Fix: Rename the variable to VITE MY KEY in the file and update the reference to import.meta.env.VITE MY KEY. If the variable is a secret and should not reach the browser, access it only inside vite.config.ts via loadEnv, do not prefix it.

Pitfall 2: Trying to use import.meta.env inside vite.config.ts.

Symptom: You write import.meta.env.VITE API URL inside defineConfig and get undefined or a syntax error.

Why: The config file runs in Node, not in the browser transform pipeline. The files haven't been loaded yet when the config is first evaluated.

Fix:

Pitfall 3: Dynamic import.meta.env access.

Symptom: You write where key is a variable, and the value is always undefined.

Why: Static replacement is textual. At build time, Vite replaces the literal strings import.meta.env.VITE FOO wherever they appear. It cannot know what key will be at runtime, so it cannot substitute anything.

Fix: Always write out the full property path: import.meta.env.VITE FOO. If you need to select among several env vars, use a plain object:

Pitfall 4: Using a relative path for resolve.alias target.

Symptom: Imports using the alias fail to resolve or resolve to the wrong file.

Fix: Always use or, not. Relative strings in alias targets are not resolved against the config file location, they're treated as is, which is almost never what you want.

Pitfall 5: committed to git.

Symptom: Secrets intended for local development appear in the repository.

Fix: Add this to your:

Vite's project templates do this by default, but if you scaffolded your project another way, check your before committing.

Pitfall 6: Setting envPrefix to an empty string.

Symptom: Vite throws an error.

Why: would match every variable, including DATABASE URL, SECRET KEY, and everything in your shell environment. Vite refuses to let this happen.

Fix: Either leave envPrefix at its default  or set it to a specific non empty prefix. If you need to expose an un prefixed variable, use define in the config:

Pitfall 7: Expecting process.env to work in browser code.

Symptom: process.env.NODE ENV works but process.env.VITE API URL is undefined.

Why: Vite shims process.env.NODE ENV specifically for library compatibility, but it does not polyfill process.env as a general object. Vite is an ES module first tool and uses import.meta.env for the browser context.

Fix: Replace all references in browser code with. In Node side code (config, plugins, server scripts) process.env continues to work normally.

Pitfall 8: Mode does not equal NODE ENV.

Symptom: You run and expect import.meta.env.PROD to be false, but it's true.

Why: The mode name is decoupled from the DEV/PROD boolean. PROD is derived from the NODE ENV environment variable. When you run, NODE ENV defaults to regardless of. The flag controls which files load and what import.meta.env.MODE reports, it does not flip PROD to false.

Fix: If your staging environment truly needs, set in. Otherwise, use in your application logic rather than relying on PROD.

Terms used.

defineConfig, A Vite exported identity function that wraps your config object (or function) solely to enable TypeScript/editor type checking and autocompletion. It has no runtime effect.

Function form, Passing a function (rather than an object) to defineConfig. The function receives and returns a config object. This is the mechanism for conditional configuration.

command, One of (during ) or (during ). Available in the function form of defineConfig.

mode, A string naming the active environment slot. Built in values are and. Custom modes are activated with. Controls which files load and the value of import.meta.env.MODE.

base, The public URL path under which the app's assets are served. Baked into all asset URLs in the build output. Must end with.

publicDir, Directory of static files served verbatim (no transforms, no hashing). Defaults to. Files here are referenced by URL path, not imported in JavaScript.

resolve.alias, A mapping from import prefixes to filesystem paths, allowing short imports like to resolve to.

define, Config option that performs compile time string replacement in source code. Values must be valid JSON serializable JavaScript expressions.

envPrefix, The prefix filter (default ) that controls which variables from files are bundled into client code. Variables not matching the prefix are available in the config but never in the browser bundle.

file, A plaintext key=value file loaded by Vite (via the dotenv library under the hood). Supports four variants per mode., A file that should never be committed. Intended for machine specific overrides and secrets. Should be gitignored.

import.meta.env, The browser side object through which Vite exposes environment variables and built in constants (MODE, DEV, PROD, SSR, BASE URL). Properties are statically replaced at build time.

Static replacement, The mechanism by which Vite (and later Rollup/Rolldown during the build) substitutes literal references to import.meta.env.VITE FOO with their actual values before bundling. Enables dead code elimination but prohibits dynamic key access., A Vite exported helper that manually loads files for a given mode, for use inside vite.config.ts. Pass as the prefix to load all variables including non VITE ones.

process.env, Node.js's environment variable object. Available in vite.config.ts and server side code. Not polyfilled in browser bundles (except process.env.NODE ENV specifically).

Going deeper.

You now control Vite's configuration surface: conditional config by command and mode, alias resolution, the security boundary of the VITE prefix, and compile time replacement with define. Everything from here builds on this foundation.

What to study next:
MDN: ES Modules and import.meta, understanding why import.meta exists at all (it's part of the ES module spec, not a Vite invention) helps you reason about what Vite is doing when it populates import.meta.env.
dotenv library docs, Vite uses dotenv under the hood to parse files; knowing the parsing rules (multiline values, quoting, comments) prevents subtle surprises.
Vite envDir config option, if your files live somewhere other than the project root, envDir is how you tell Vite where to look.

Bridge to rung 5 (Assets, CSS, and Static Handling): Now that you control where files go and what gets exposed, the next rung asks what happens to the files themselves, images, stylesheets, fonts, and arbitrary binary assets. Vite treats these through a query suffix system (, ) and makes placement decisions (imported vs. ) carry semantic weight. Once you understand the config model here, the asset model will feel like a natural extension of the same philosophy: explicit opt in, sensible defaults, and no surprises about what ships to production.


Part 9. Assets Css And Static Handling.

Assets, CSS, and Static Handling.
Vite knows where your files live: imports become hashed, optimized URLs; public/ files pass through untouched; and a query suffix system gives you precise control over what the browser receives.

Tier: Intermediate Lesson handle: Import an image and observe its hashed output URL, drop a file in public/ to see it pass through unhashed, use a CSS Module plus a?raw and a?url import, and load a folder of files with import.meta.glob, then explain when to use public/ vs an import.

Intuition.

Think of Vite as a smart mail sorter sitting between your source files and the browser.

For every file that passes through the sorter via an import statement, Vite opens the envelope, inspects the contents, adds a fingerprint to the address (the hash in img.2d8efhg.png), and hands it off through an optimized pipeline. The fingerprint is the key insight: because the filename changes whenever the content changes, you can tell your CDN or browser to cache the file forever. If the image changes, a new fingerprint means a new filename, so caches automatically bust.

But some mail should never be touched. A robots.txt, a favicon at an exact path, a PDF you link to from an email, these have names that the outside world depends on. You drop them in the tray. The sorter copies them straight through to, unchanged, un fingerprinted.

The query suffix system (, ) is like putting a sticky note on an envelope saying "give me just the return address" or "give me the letter as plain text." It overrides the default handling for that single import without affecting anything else.

CSS Modules are a separate idea that happens to travel the same pipeline: Vite rewrites class names at build time so that in one file can never collide with in another, and hands your JavaScript a plain object mapping the original name to the scoped one.

Once you internalize these two axes, where the file lives (src tree vs public/) and how you ask for it (bare import vs query suffix), every asset decision in a Vite project becomes obvious.

What's Actually Happening.

Imported assets: the pipeline.

When Vite's dev server receives a module that contains:

it intercepts the import, runs the file through any matching plugins, and returns a resolved URL string. In dev mode this is an absolute path like, unmodified and fast. During, the same file is written to and the import resolves to that hashed path. The hash is a content hash derived from the file's bytes, so it changes if and only if the file changes.

Vite automatically recognizes common image, media, and font extensions as asset types. You can extend this list with the assetsInclude config option.

The inlining threshold.

Very small assets, icons, tiny SVGs, are not worth a separate network request. Vite inlines them as base64 data URLs directly in the JS bundle when their size is below the build.assetsInlineLimit threshold. Check current docs for the default byte value; it has changed across major versions. You can set this to to disable inlining entirely, or to a large number to inline aggressively. Note that Git LFS placeholder files are always excluded from inlining regardless of size.

The and query suffixes (see below) let you override this threshold per import.

The public/ directory.

(configurable via publicDir) is a pass through zone. Files placed here are:
Served at root path during dev (so is reachable at )
Copied as is to the root of during build, no hashing, no transformation

The critical rule: never import a file from public/ via an ES import statement. Imports go through the asset pipeline (hashing, inlining). If you import a public/ file you get the wrong path at build time, and you're defeating the whole point. Reference public/ files only with root absolute strings.

Query suffixes: overriding the default.

Appending a query suffix to an import path is an escape hatch, it tells Vite "don't do the default thing, do this instead.", Force the import to resolve as a URL string, even for file types Vite would not normally treat as assets. Useful for Houdini Paint Worklets, WASM modules you want to fetch manually, or anything you need to hand to a fetch call., Import the file's contents as a plain JavaScript string. No URL, no hashing, just bytes as text. Invaluable for GLSL shaders, SVG strings you want to manipulate in JS, or any text you need at runtime without a network round trip., Force base64 inlining regardless of file size (overrides assetsInlineLimit). Pair with to force a separate file.

and, Import a script as a Web Worker or SharedWorker class. Vite bundles the worker code separately and returns a constructor.

You can also combine: gives you an inline base64 encoded worker that needs no separate network request.

import.meta.glob: bulk imports.

import.meta.glob is a Vite specific compile time transform (not a web standard) that expands a glob pattern into a map of module paths to import functions. By default, modules are lazy, each entry is a function returning a dynamic import:

Key options, all modules are imported immediately; entries are the module objects themselves, not thunks.
or, pull out a specific named export rather than the whole module., combine with a query suffix, e.g. get raw text of all files., shorthand for.

Critical constraint: all arguments to import.meta.glob must be string literals. You cannot pass a variable or a computed expression. Vite needs to analyze the pattern at build time to include the right files in the bundle. Violating this silently produces incorrect results.

Patterns must be relative (starting with ) or absolute relative to project root (starting with ). Alias paths also work. Negation patterns exclude files: pass an array with prefixes.

Pattern matching uses tinyglobby under the hood.

new URL(path, import.meta.url).

A lesser known but powerful idiom: construct an asset URL using native ESM semantics.

During development, import.meta.url is the module's own URL, so resolves correctly relative to the file. During build, Vite detects this pattern and transforms it, hero.png gets hashed and the URL updated.

This approach works without any Vite specific syntax, which matters if you want your code to run in non Vite environments (e.g., bare browser or Deno). The limitation: the path must be a statically analyzable string. Template literals with variables work only if Vite can enumerate all possible values; otherwise Vite cannot know which files to include in the bundle.

If your build target does not support import.meta.url natively, Vite will warn you.

CSS handling.

Vite has first class CSS support with zero configuration required for most use cases.

Plain CSS imports: importing a file injects the styles into the page during dev and extracts them into a chunked file during build. No loader configuration needed.

CSS Modules: any file named is automatically treated as a CSS Module. The import gives you an object mapping original class names to locally scoped generated names:

Configure module behavior, including camelCase conversion, local/global scope defaults, via css.modules in vite.config.js.

PostCSS: Vite auto discovers postcss.config.js (or any format supported by ) at project root and applies it to all CSS. Install postcss plugins as normal npm packages and configure them in that file. CSS minification runs after PostCSS, using the build.cssTarget option.

Preprocessors: Sass (/), Less, and Stylus (/) work out of the box, install the preprocessor itself (, etc.) and Vite picks it up. No Vite plugin required. Vite also enhances resolution for Sass and Less so that Vite aliases work inside CSS imports, and all url references are rebased correctly.

Lightning CSS: Vite uses Lightning CSS for production CSS minification by default. Experimental support exists for using it as the entire CSS transform pipeline via. Check current docs for stability status.

CSS code splitting: when you use dynamic imports, Vite automatically extracts the CSS belonging to each async chunk into its own file, injected via when the chunk loads. This prevents FOUC. You can disable it with.

on CSS: importing returns the processed CSS string as the module's default export but does not inject it to the page. Useful when you need to apply styles imperatively (e.g., inside a Shadow DOM).

The Workflow (copy this).

Follow these steps in order on a fresh Vite project (any framework template works; vanilla is fine).

1. Scaffold and verify your starting point

Open the browser at and confirm the page loads.

2. Import an image and observe hashing

Drop any or into. Then in:

In dev, open DevTools becomes Network. The image request path is the raw source path. Now run and inspect. You will see. The JS bundle references that hashed name. This is the content addressable cache busting in action.

3. Use the public/ directory and confirm no hashing

Create with any JSON content. Run. Confirm exists with exactly that filename, no hash. In dev, fetch it. Note you did not import it, you referenced it by root absolute path.

4. Wire up a CSS Module

Create:

In:

Inspect the element in DevTools. The class name is scoped, something like root 1a2b3. Open DevTools becomes Sources and find the injected. Confirm the selector matches.

5. Use?raw to import a text file as a string

Create:

In:

Confirm in the console that shaderSrc is a string containing the GLSL text. No URL, no network request, the bytes are embedded in the JS bundle.

6. Use?url for an explicit URL import

This gives you a URL you could pass to fetch if you prefer lazy loading large shader files.

7. Bulk import with import.meta.glob

Create a folder with three Markdown files: hello.md, world.md, vite.md. Each can have any text content.

Confirm all three files appear. Now change to the default (remove the option) and call one lazily:

8. Run the production build and inspect the output

Study. You will see:
Your image with a content hash in its name
An containing your main bundle
Possibly if your CSS was extracted

Open in a text editor. Notice the and tags reference the hashed filenames. The sits at, no hash.

Produce the Artifact.

By the end of this lesson you should be able to produce and explain every line of this file:

You should also be able to explain, for each import:
Whether the file gets hashed in the build output
Where its bytes end up (bundle, separate asset file, or public/)
What JavaScript value the import resolves to (URL string, content string, class map object, constructor)

Decision Guide: public/ vs import.

This is the most common question, and the answer is deterministic once you know the rules.

Pitfalls.

Pitfall 1: Importing from public/ in JS

Importing a public/ file routes it through the asset pipeline, which defeats the purpose and may produce a double copied or mis pathed file. Use files only as bare strings.

Pitfall 2: Expecting?raw to give you a URL

gives you the file's text content as a JS string, not a URL. If you assign shaderSrc to img.src you get the raw bytes as the src value, which is wrong. Use when you need a URL.

Pitfall 3: Dynamic patterns in import.meta.glob

The pattern must be a string literal. Vite performs static analysis at build time; it does not execute your runtime logic.

Pitfall 4: Forgetting to install the preprocessor

Vite supports Sass/Less/Stylus without a plugin, but it does not bundle the preprocessor itself. If you use files without installing sass, you get a clear error. The fix is one command:

Pitfall 5: CSS Module naming, camelCase vs bracket access

If your CSS class is, JavaScript's dot notation won't work cleanly:

Configure this in vite.config.js:

Pitfall 6: new URL with dynamic path segments

If you need dynamic asset loading by computed name, use import.meta.glob with or lazy load specific files. Check current Vite docs for the exact rules on what dynamic patterns are supported.

Pitfall 7: Relying on CSS injection order across modules

When you import multiple CSS files or CSS Modules in JS, the injection order in the browser is determined by import order in the bundle, but this can be non obvious across dynamic chunks. If you see styles overriding each other unexpectedly, audit your import order and specificity, or use a CSS architecture (BEM, utility first) that minimizes global ordering sensitivity.

Pitfall 8: Confusing?inline (CSS) with?inline (assets)

The suffix means different things depending on context:
On a CSS import: the processed CSS string is returned as the default export and NOT injected into the page.
On an asset import: the file is forced to inline as a base64 data URL regardless of its size.

Both are useful, but they solve different problems. Read the suffix in context.

Terms Used.

Content hash, A short string derived from a file's byte content, appended to the output filename (e.g., ). Ensures cached files are invalidated exactly when, and only when, their content changes.

assetsInlineLimit, A build config option specifying the byte threshold below which Vite inlines small assets as base64 data URLs instead of emitting separate files. Check current docs for the default value.

public/ directory, A special directory (default, configurable via publicDir) whose contents are copied verbatim to the build output root with no hashing or transformation.

CSS Module, A CSS file treated with local scope: class names are renamed to unique identifiers at build time, and an object mapping original names to generated names is exported for use in JS.

PostCSS, A JS tool that transforms CSS via plugins (autoprefixer, nesting, custom properties polyfills, etc.). Vite auto applies a postcss.config.js if found.

Lightning CSS, A fast CSS parser, transformer, and minifier written in Rust. Vite uses it for CSS minification by default, with experimental support for full CSS processing.

Query suffix, A string appended to an import path (, ) that instructs Vite to treat the file in a non default way for that single import.?url, Query suffix that resolves an import as a URL string (hashed in production). Useful for non standard assets you need to fetch or pass to a browser API.?raw, Query suffix that resolves an import as the file's raw text content as a JS string. No URL, no network request, bytes are embedded in the bundle.?worker /?sharedworker, Query suffix that tells Vite to bundle the imported file as a Web Worker or SharedWorker and return a constructor class.?inline, On assets: forces base64 inlining regardless of size. On CSS: returns the processed CSS string without injecting it to the page.?no inline, Forces a separate asset file regardless of size (overrides assetsInlineLimit).

import.meta.glob, A Vite specific compile time transform that expands a glob pattern into a map of paths to lazy (or eager) module imports. Not a web standard; only works inside a Vite pipeline.

eager, An option for import.meta.glob that causes all matched modules to be imported synchronously at load time rather than lazily.

new URL(path, import.meta.url), A native ESM pattern for constructing asset URLs relative to the current module. Vite detects and transforms this at build time, hashing the referenced file.

assetsInclude, A Vite config option to extend the list of file extensions treated as static assets.

CSS code splitting, Vite's automatic extraction of CSS used by async chunks into separate files, loaded alongside the chunk to prevent unstyled content flash.

Going Deeper.

You now understand how Vite handles the boundary between source and output for assets and styles, the "what goes where" of a frontend build. The natural next question is what happens on the other side of the boundary: how does the production bundle get assembled, split, and delivered efficiently?

Lesson L06, The Production Build and Code Splitting answers exactly that. You will learn why Vite bundles at all for production when the dev server deliberately does not, how dynamic imports create chunk boundaries, and how to read and reason about the build output to optimize caching and load performance. The folder you inspected in Step 8 will stop looking like magic and start looking like a set of deliberate architectural decisions.

Supplementary reading:
Vite: Static Asset Handling, the canonical reference for everything in this lesson
Vite: Features, CSS, CSS Modules, PostCSS, preprocessors, code splitting
Vite: Features, Glob Import, full import.meta.glob API including all options
MDN: import.meta, the native ESM feature Vite builds on for


Part 10. The Production Build And Code Splitting.

The Production Build and Code Splitting.
Bundling for the browser: why shipping raw ESM to production is a trap, and how Vite's build pipeline splits your code into cache friendly chunks

Tier: Intermediate Lesson handle: Convert a route to a dynamic import to produce a separate chunk, configure chunk splitting (codeSplitting groups under Rolldown) to isolate vendor code, run the build, and read the emitted chunk map to confirm the split and explain why it improves load.

Intuition.

Picture a shipping warehouse. During the day, workers run around grabbing individual items to fill orders, that is Vite's dev server: one file at a time, served on demand, fast because nothing waits for the whole warehouse to be inventoried first. But when a cargo ship arrives to export goods, no sensible logistics manager loads ten thousand loose items one by one through a narrow gangway. They palletize: group items, shrink wrap the pallets, weigh and label them, and stack them in a hold where a crane can lift whole pallets at once. That is what a production build does.

The dev server's "one file on demand" model works because the browser and the local server are both on your machine, latency is effectively zero and request overhead is negligible. Over a real network, each HTTP/2 request still costs round trip time plus TCP congestion window ramp up, and there is a practical limit on how many parallel requests a browser will actually pipeline before they queue up. A React app with hundreds of source files, each importing two or three others, becomes a waterfall of hundreds of round trips. On a phone on LTE that is several seconds of white screen.

Bundling collapses the waterfall. It also enables two things that are impossible on raw source: tree shaking (dead code elimination across the whole graph, because the bundler sees every import) and minification (rename every variable to one character; the bundler knows nothing external references them by name). A minified, tree shaken, gzipped bundle that takes 400 ms to load beats a beautiful zero config dev experience that takes 4 seconds on a mobile network every time.

So Vite wears two hats on purpose: a native ESM dev server that skips bundling entirely, and a full bundler for production. Understanding that split, and why each choice is correct for its context, is the mental model this lesson builds on.

What's actually happening.

The bundler: Rollup historically, Rolldown in Vite 8.

Vite has always used a real bundler for. In versions through Vite 7, that bundler was Rollup, a mature JavaScript bundler well regarded for tree shaking and its plugin API. Pre bundling of dependencies used esbuild (a separate, fast Rust/Go tool) to handle the CJS to ESM conversion described in L03.

Vite 8 (released March 2026) replaced both Rollup and esbuild with Rolldown, a single Rust based bundler. Rolldown is designed to be API compatible with Rollup's plugin interface while being dramatically faster, real world reports show build times shrinking from tens of seconds to low single digits on large codebases. Rolldown is maintained by the VoidZero team (the same people behind Vite) and powers both the production bundler and the dependency pre bundler in Vite 8.

The practical consequence for you: in Vite 7 and earlier you reached the bundler via build.rollupOptions. In Vite 8 that key is deprecated and you use build.rolldownOptions instead. The manualChunks property inside output (both object and function forms) is gone in Vite 8; the replacement is.

Always verify exact API names and defaults against the current Vite docs and Rolldown docs, these moved quickly through 2025 2026.

Why a production build still exists even though ESM is native.

Modern browsers all support and dynamic import. You could, in principle, ship source. In practice:
Request waterfalls. A deep import graph causes sequential fetches: browser fetches main.js, discovers it imports router.js, fetches that, discovers it imports five more modules, fetches those. each step blocks on the previous. A bundler computes the whole graph ahead of time and flattens it.
No tree shaking on the wire. Without a build step, you ship entire modules even if you use one function from them. Tree shaking requires static analysis of the full import graph, which only the bundler has.
Minification requires renaming. Renaming unusedHelperFormatDate to a is safe only if you know no external code references it by that name. The bundler knows this; the browser does not.
Compression is more effective on concatenated code. gzip finds repeated patterns across a large file more effectively than across many small files, so a bundle compresses better than the same code fragmented.

The chunk model.

A chunk is one output JS file. The bundler produces multiple chunks when:
Dynamic imports  create a natural split point, the bundler will produce a separate chunk for anything only reachable through a dynamic import.
Code splitting configuration tells the bundler to group certain modules together into a named chunk regardless of whether they are statically or dynamically imported.

At runtime, when the browser encounters a dynamic, it triggers a real network fetch for that chunk, the browser only pays for it when it is needed.

Automatic code splitting via dynamic import.

The simplest and most semantically correct way to split your code is to use import at call sites where you actually defer loading:

The bundler sees this, recognizes that About.jsx and its transitive dependencies are only needed when AboutPage is called, and emits them into a separate chunk. No configuration required. This is called automatic or entry point driven code splitting.

Manual chunk grouping with codeSplitting (Vite 8 / Rolldown).

Automatic splitting handles routes perfectly, but it does not know about your caching strategy. Consider: your app's source code changes with every deploy, but react, and your UI library are locked to a specific version for weeks or months. If they all land in one chunk, every deploy invalidates the browser's cache for your vendor libraries too.

The solution is a vendor chunk: a separate output file containing only third party dependencies. Because its content is stable between deploys, browsers can serve it from cache even after you push new app code. Only your app code chunk changes, and it is typically much smaller than the vendor libraries.

In Vite 8 / Rolldown, you achieve this with codeSplitting.groups:

Each group object accepts:
name, the chunk filename stem (e.g. vendor becomes )
test, a RegExp matched against each module's file path
priority, when a module matches multiple groups, higher priority wins
minSize / maxSize, size thresholds; Rolldown will further split a group if the matched content exceeds maxSize (this is a target, not a hard limit, a single large module may still produce a chunk above maxSize)
Note: Always check the Rolldown codeSplitting docs for the current field list. The API was stabilizing through early 2026.

Minification.

In Vite 8, JS minification defaults to Oxc Minifier, which is substantially faster than esbuild or Terser. CSS minification defaults to Lightning CSS. You can override either:

Set to disable minification entirely, useful when you need readable output to debug a build problem.

Source maps.

hidden is the right choice when you want source maps for error tracking services (Sentry, Datadog) without exposing them to end users via the browser DevTools.

build.target.

is computed from the Baseline Widely Available snapshot dated 2026 01 01. Verify current browser list in the Vite docs, the exact browsers may shift between Vite major versions.

Modulepreload injection.

When the bundler emits a chunk that is imported by another chunk, Vite automatically injects tags into index.html for all statically known chunk dependencies. This tells the browser to fetch those chunks eagerly, in parallel, before it has even parsed and executed the entry chunk, eliminating the otherwise inevitable sequential fetch chain.

For dynamic imports (the ones that become lazy chunks), Vite generates a small preload dispatch wrapper: when your code calls, Vite's generated runtime also fires off modulepreload requests for everything About's chunk statically imports, so those arrive before the browser needs them.

A modulepreload polyfill is injected by default into each index.html entry to support browsers that lack the modulepreload attribute. You can disable it:

Only do this if you are confident your target browsers all support modulepreload natively, or if you have measured the polyfill as a problem.

Reading the build output.

When you run, the terminal prints a chunk map:

Each row is one emitted file. Reading this output:
The hash suffix (the random looking string before ) is derived from the chunk's content. If the chunk content does not change between builds, the hash does not change, and the browser's cache entry stays valid.
is typically the entry chunk, your main.js and everything it statically imports that was not pulled into another group.
is your vendor group, stable between deploys.
and are lazy route chunks, loaded only when the user navigates to those routes.
The gzip column matters more than the raw size column: that is what travels over the wire. A 300 kB vendor chunk that gzips to 95 kB is a very different user experience than one that gzips to 200 kB.

Vite emits a warning when any uncompressed chunk exceeds build.chunkSizeWarningLimit (default: 500 kB). This is a signal, not an error, but treat it seriously on mobile.

The workflow (copy this).

Goal: Introduce a lazy route, isolate vendor libraries into a stable chunk, build, and verify the chunk map.
Scaffold or open an existing Vite app with at least two "page" components. If starting fresh:
Create two page components if they do not exist:
Make the router use dynamic imports so each page is a lazy chunk:
Configure chunk splitting in vite.config.js:
Vite 7 users: Use build.rollupOptions.output.manualChunks instead. See the Pitfalls section for the Vite 7 equivalent.
Run the production build:
Read the chunk map printed to the terminal. Confirm you see:
An (entry chunk)
A (vendor group)
A and (lazy route chunks)
Preview the production build and open DevTools becomes Network:

Navigate to, confirm that only, and are fetched. Navigate to, confirm that is fetched on demand, not on initial load.
Simulate a code change: Edit Home.jsx, rebuild, and note that changes hash but does not. That is the caching win.

Produce the artifact.

Below is the complete vite.config.js for this lesson's setup. Fill in the groups array to match your project's actual dependency structure.

And the lazy route wiring:

Expected build output (exact hashes and sizes will differ):

The hash should remain stable across rebuilds as long as you do not update your dependencies.

Pitfalls.

Using rollupOptions in Vite 8.

Symptom: You copy a config from a tutorial that uses build.rollupOptions, and Vite emits a deprecation warning or the option has no effect.

Fix: Replace build.rollupOptions with build.rolldownOptions. In Vite 8, rollupOptions is deprecated and will eventually be removed. The shape of the options object is similar but not identical, output.manualChunks is gone; use output.codeSplitting.groups instead.

Using manualChunks in Vite 8.

Symptom: Your vite.config.js has and Vite 8 throws an error or ignores it.

Fix: The object form of manualChunks was removed in Vite 8. Migrate to codeSplitting.groups:

Vendor chunk invalidating on every deploy.

Symptom: You added a vendor group but its hash changes on every build even when you did not update dependencies.

Cause: Something that changes with every build (a timestamp, a build ID, or a frequently changing module) leaked into the vendor chunk because its import graph touches it.

Fix: Audit what modules your test regex is matching. Use console.log or a build analyzer (see the Going Deeper section) to inspect which modules end up in each chunk. Make your group's test regex more specific so it only captures true third party dependencies.

Dynamic import routes not appearing as separate chunks.

Symptom: You wrote but the build output shows no separate.

Cause 1: The import is inside a function that is itself statically reachable and gets inlined. Check whether the dynamic import is truly dynamic (inside a callback or conditional) versus immediately invoked.

Cause 2: The module is very small and Rolldown's minSize threshold merged it into the entry chunk. Try building with or inspect via a bundle analyzer. You can lower codeSplitting.minSize (or set it to ) to force every dynamic import to produce its own chunk.

Cause 3: You are using a router that pre imports everything as a static import and wraps it in its own abstraction. Verify your router's lazy loading pattern matches the framework's documented approach.

All code ending up in a single chunk.

Symptom: The build output shows only one JS file, no matter what you configure.

Cause: Setting (or ) tells Rolldown to inline all dynamic imports. This is useful for very specific scenarios (certain embedding contexts) but almost never what you want for an app.

Fix: Remove the false override, or set it back to true (the default).

chunkSizeWarningLimit warning but build succeeds.

Symptom: Terminal shows "chunk exceeds the configured limit" but the build output looks fine.

Clarification: This is a warning, not an error. The build succeeds. The warning is telling you that the named chunk, uncompressed, is large enough that it may block the browser's main thread while parsing. For most apps, the gzip size matters more than the raw size. Still, investigate: either increase chunkSizeWarningLimit if you are comfortable with the chunk size, or split the chunk further.

Source maps in the wrong place.

Symptom: You set and users can see your original source in DevTools.

Fix: Use for production builds. Separate files are emitted (upload them to your error tracker), but no comment points to them, so browsers will not load them. Only use in staging or internal builds.

Terms used.

Chunk, One output JavaScript file produced by the bundler. An app can produce many chunks; the browser fetches each chunk at most once per content hash.

Content hash, A short fingerprint of a chunk's content, embedded in the filename (e.g. ). Unchanged content becomes unchanged hash becomes browser cache hit.

Tree shaking, Dead code elimination. The bundler removes exports that are never imported anywhere in the reachable module graph. Only possible with static import/export syntax.

Dynamic import, which returns a Promise. The bundler turns this into a lazy chunk boundary; the browser fetches the chunk on demand.

Code splitting, The bundler's mechanism for producing multiple output chunks, either automatically (from dynamic import boundaries) or manually (from codeSplitting.groups configuration).

Vendor chunk, A chunk containing only third party libraries from node modules. Stable between deploys, enabling long cache TTLs.

codeSplitting.groups, Rolldown's replacement for Rollup's manualChunks. An array of objects that map module paths (via test regex) to named output chunks.

Rolldown, The Rust based bundler that replaced both Rollup and esbuild in Vite 8. It powers both the production build and dependency pre bundling in a single engine.

Rollup, The JavaScript bundler that powered Vite's production builds in versions 1, 7. Its plugin API influenced Rolldown's design.

modulepreload, A rel value that tells the browser to fetch and compile a JS module before it is imported. Vite injects these automatically for statically known chunk dependencies.

Modulepreload polyfill, A small runtime injected by Vite into index.html that implements modulepreload behavior for browsers that do not natively support the attribute. Enabled by default.

build.target, The browser compatibility level the bundler targets when transpiling syntax. Defaults to in Vite 8 (Chrome 111+, Edge 111+, Firefox 114+, Safari 16.4+)., Emit source map files but suppress the in bundle comment that would expose them to browser DevTools. Use for production error tracking without exposing source.

chunkSizeWarningLimit, A threshold (default 500 kB, uncompressed) above which Vite warns that a chunk may be too large for good parse performance.

Going deeper.

Bundle analysis.

Reading the terminal's chunk map gives you sizes and names. For a visual breakdown of which modules live inside which chunk and how much space each takes, use a bundle analyzer. The most popular option for Vite is:

Run and the treemap opens automatically. You will immediately see which node modules dominate, whether there is unexpected duplication across chunks, and where to focus your splitting efforts.

Preloading strategy.

The default modulePreload behavior covers statically known dependencies. For more control, for example, preloading a chunk when the user hovers a link, before they click it, you can programmatically trigger preloading with import wrapped in a hover handler:

This pattern is sometimes called "prefetch on hover" and is well suited to navigation heavy SPAs.

Rolldown's codeSplitting beyond groups.

The codeSplitting field also accepts:
true, the default; Rolldown decides how to split automatically based on dynamic import boundaries.
false, disables all code splitting; everything is inlined into one bundle (rarely useful for apps).
An object with groups, what this lesson used: manual grouping layered on top of automatic splitting.

Check the Rolldown manual code splitting docs for minSize, maxSize, and includeDependenciesRecursively, these give you fine grained control over how large or small each group's output chunk will be.

What comes next.

L07 covers the Plugin API and its lifecycle: how Vite hooks (resolveId, load, transform, buildStart, generateBundle) wire into the shared dev/build pipeline, and how to write a plugin that works correctly in both contexts. The foundation you built here, understanding that the dev server and the production bundler are two different engines running the same plugin hooks, makes the hook ordering in L07 click into place immediately.


Part 11. The Plugin Api And Lifecycle.

The Plugin API and Lifecycle.
Plugins are Vite's extension seam: a thin, Rollup compatible interface plus a handful of Vite only hooks that let you reshape every step of both the dev server and the production build.

Tier: Advanced Lesson handle: Author a small plugin that resolves and loads a virtual module, transforms a custom file type, injects a tag via transformIndexHtml, and uses enforce + apply to control ordering and phase, then trace each hook to its point in the dev and build pipelines.

Intuition.

Think of Vite's plugin system as a pipeline of tollbooths on a highway. Every file that travels through Vite, whether the dev server is serving it or the production bundler is processing it, passes through a chain of booths in a fixed order. Each tollbooth is a plugin. At each booth the plugin has a narrow, well defined decision to make: "Do I recognize this file? If so, what do I do with it?"

Some booths only exist on the "dev highway" (like the WebSocket channel booth for HMR). Others only exist on the "build highway" (like the chunk manifest booth). Most booths sit on a shared stretch of road that both highways use. When you write a plugin, you are adding a new booth to one or more positions on that road.

The clever design is that Vite's shared hooks are Rollup's hooks. Rollup defined resolveId, load, and transform years before Vite existed. Vite adopted them wholesale for its production build (which runs Rollup/Rolldown under the hood), then wired the same hooks into its dev server's module resolution pipeline so that one plugin can serve both highways without being written twice.

On top of Rollup's hooks, Vite adds a small set of its own hooks for things Rollup never needed: mutating the Vite config, attaching middleware to the dev server, rewriting index.html, and reacting to hot module updates. These are the Vite specific hooks.

Understanding the plugin API means understanding three things:
Which hooks exist, and which highway(s) they run on.
The enforce and apply properties, which let you cut into the ordering and phase.
The specific patterns for the two most important use cases: virtual modules and HTML injection.

What's actually happening.

The plugin object shape.

A Vite plugin is a plain JavaScript object (or a factory function that returns one) with a name string and zero or more hook methods:

That object is registered in vite.config.js under. Vite flattens nested arrays, so you can return an array of plugin objects from a single factory, a common pattern for plugin suites.

Hook ordering: the full stack.

When Vite collects all plugins it sorts them into this fixed sequence:
Alias resolution (Vite internal)
User plugins with
Vite core plugins
User plugins with no enforce (the default)
Vite build plugins
User plugins with
Vite post build plugins (minification, manifest, reporting)

Within each tier, plugins run in the order they appear in the plugins array. The enforce property does not change when a hook runs relative to other hooks on the same plugin, it repositions the entire plugin in the sorted stack.

The apply property.

By default every plugin participates in both the dev server and the production build. Setting restricts the plugin to the dev server; restricts it to the build. You can also pass a function for fine grained control:

The universal hooks (Rollup compatible).

These run on both highways unless the plugin is restricted by apply.

In the dev server, resolveId, load, and transform are called on demand, Vite intercepts each browser HTTP request for a module and runs that module through the chain. This is how the dev server achieves its instant startup: it never pre processes the whole graph.

In the build, Rolldown (as of Vite 6+; check the current docs for the exact engine version in your Vite release) drives the same hooks across the full dependency graph.

The Vite specific hooks.

These hooks only exist in Vite's extended plugin interface. Rollup will silently ignore them if the plugin is ever used with plain Rollup.

configureServer is particularly powerful: the server object it receives gives you access to server.middlewares (a Connect app), server.moduleGraph, server.ws (the WebSocket channel), and server.watcher (the chokidar instance).

Virtual modules and the convention.

A virtual module is a module with no corresponding file on disk. The plugin conjures its source code at resolution time. The canonical pattern:
User facing ID, a stable string the application imports.
Internal resolved ID, the same string prefixed with the null byte character.

The prefix is a Rollup ecosystem convention. It signals to other plugins and to Vite's internals that this is not a real file path. Vite will not try to pass it through sourcemap processing or file watching logic, and other plugins that check for valid file paths will skip it. Always apply the prefix in resolveId and check for it in load.

The transform hook and sourcemaps.

When transform returns modified code it should also return a sourcemap so that error stack traces and browser devtools point at the original source, not the compiled output. The minimal return shape is:

If you are doing string replacements and do not want to compute a sourcemap, returning is acceptable for development but degrades the debugging experience. For production plugins, use a proper sourcemap library.

Plugin context (this).

Inside any Rollup compatible hook, this is the plugin context, an object provided by the bundler that gives you utilities, resolve an import the same way Rollup/Rolldown would, but from within a hook., emit a file into the build output.
/, report errors or warnings through Vite's logging system with proper source attribution., inspect a module node in the graph.

Vite specific hooks receive different context objects. configureServer receives the ViteDevServer; transformIndexHtml receives.

The workflow (copy this).
Create the plugin file.

In your project root (or a directory), create. Keep the factory pattern from the start, it makes accepting options easy later.
Scaffold the shape.
Add resolveId + load for a virtual module.

In your application code you can now write:
Add transform for a custom file type.

Suppose you want to handle files, plain text files that you want to expose as a default export string:

Return null (or nothing) from transform when the plugin does not handle the file. Returning null tells Vite to pass the file to the next plugin in the chain.
Add transformIndexHtml to inject a tag.

transformIndexHtml can return:
A string (the full rewritten HTML)
An array of tag descriptor objects
An object with html (string) and tags (array), use this when you want both

Each tag descriptor has:
tag, the HTML element name
attrs, an object of attribute key/value pairs
children, inner HTML string for elements like with inline content
injectTo, one of,

The order property on the hook object (not enforce) controls where this HTML hook runs relative to other transformIndexHtml implementations. means before Vite's default processing; means after.
Register the plugin.
Verify in dev mode.

Run vite. Open the browser and import from, you should see the injected data. Create a file, import it, and confirm you get a string. Inspect the HTML source and confirm the injected and tags appear.
Verify in build mode.

Run. Inspect for the injected tags. Inspect the JS chunks, the virtual module's code should be inlined into the consuming chunk.

Produce the artifact.

Here is the complete plugin file with all four features wired together and annotated:

To consume it in your app:

Pitfalls.

Forgetting the prefix on the resolved virtual module ID.

Symptom: Other plugins or Vite's file watching logic attempt to find the virtual module on disk. You see "file not found" errors, or the virtual module works once then breaks on the next file change.

Fix: Always return from resolveId, and check for that prefixed string in load. The byte is invisible in most terminals but meaningful to the tooling ecosystem, it is the agreed upon signal that this ID is not a real path.

Returning the wrong thing from transform.

Symptom: Your transform hook seems to be called but nothing changes, or subsequent plugins see the original code.

Fix: transform must return either null/undefined (pass through), a string (new code, no sourcemap), or. Returning an object without a code key, or returning undefined after mutating a local variable, silently does nothing. Always return the shape when you have genuinely modified the source.

Confusing enforce with transformIndexHtml's order.

Symptom: You set expecting your HTML injection to run first, but it still runs after Vite's own HTML transforms.

Fix: enforce positions the plugin in the overall plugin stack (for resolveId, load, transform, etc.). transformIndexHtml has its own ordering system via the order property on the hook descriptor object. Set on the transformIndexHtml object to run before Vite's HTML processing; to run after.

Using when you also need build output.

Symptom: Virtual module imports work in dev but produce "module not found" errors in the production build.

Fix: Remove apply (which defaults to both), or add a second plugin instance for the build phase. completely removes the plugin from the build pipeline, including resolveId and load.

Mutating the config in configResolved instead of config.

Symptom: Your config mutations appear to take effect but Vite warns about modification of the resolved config, or changes are ignored.

Fix: Use the config hook (which runs before Vite merges everything) to return a partial config object that Vite deep merges. Use configResolved only to read the final config and store it for later use, not to write to it.

Not returning null from transform for unhandled files.

Symptom: Performance degradation; files your plugin doesn't own seem to be processed slowly or incorrectly.

Fix: Return null (or undefined) explicitly for any file your transform hook does not handle. This is the "pass through" signal. If you forget and return undefined by falling off the end of a code path that does process the file, you will silently drop the code for that module.

Registering configureServer side effects without teardown.

Symptom: During watch mode, file changes that trigger a full server restart accumulate multiple middleware registrations or listeners.

Fix: configureServer is called once per server start. If your plugin attaches event listeners (e.g., to server.watcher), store and remove them in buildEnd or via the return function pattern:

Terms used.

Plugin, A plain JavaScript object (or factory function returning one) with a name and hook methods, registered in vite.config.js under plugins.

Hook, A method on a plugin object that Vite calls at a specific point in the pipeline. Hooks are either Rollup compatible (shared with the bundler) or Vite specific.

enforce, Plugin property  that repositions the entire plugin in Vite's sorted plugin stack. Omitting it places the plugin between Vite's core and build plugins.

apply, Plugin property ( function) that restricts which pipeline the plugin participates in.

resolveId, Rollup compatible hook called for every import statement. Return a non null string to claim ownership of an import; return null to defer to the next plugin.

load, Rollup compatible hook called after resolveId for the winning plugin. Returns source code as a string (or ), generating a module's content without a corresponding file on disk.

transform, Rollup compatible hook called after load for every module in the graph. Receives the source code and module ID; returns modified code or null to pass through.

Virtual module, A module with no file on disk whose source is generated entirely inside a plugin's load hook. User facing IDs use the prefix by convention; internally the resolved ID is prefixed with.

convention, The null byte prefix prepended to a virtual module's internal resolved ID. Signals to other plugins and Vite internals that the ID is not a real file path and should not be subjected to file system lookups.

transformIndexHtml, Vite specific hook that receives the raw HTML string of index.html (and any other HTML entry points) and can return a modified HTML string or an array of tag descriptor objects to inject.

Tag descriptor, The object shape used by transformIndexHtml to specify an HTML element to inject and where to place it.

injectTo, Property on a tag descriptor controlling insertion point, or.

configureServer, Vite specific hook that receives the ViteDevServer instance, used to add Connect middleware or attach listeners to the watcher and WebSocket channel.

configResolved, Vite specific hook that receives the fully merged, resolved Vite config after all config hooks have run. Use it to read, not write, the final config.

Plugin context (this), The object bound to this inside Rollup compatible hooks, providing utilities like, and.

order, The property on a transformIndexHtml hook descriptor (not the same as enforce) that controls when the HTML hook runs relative to other transformIndexHtml implementations: before Vite's transforms, after.

hotUpdate, Vite specific hook introduced in Vite 6 that fires when the file watcher detects a change. It is Environment API aware and supersedes the older handleHotUpdate. Check current Vite docs for deprecation status.

Going deeper.

Now that you can write a plugin, the natural next question is: what happens inside the plugin during a file change? How does Vite decide whether a module edit results in a precise hot swap versus a full page reload, and how do you influence that decision from a plugin?

What to study next:
The hotUpdate hook, this is the plugin's entry point into the HMR pipeline. It gives you the set of affected module nodes and lets you send custom WebSocket messages.
import.meta.hot.accept boundaries, understand how the client side of HMR works so your plugin's server side hotUpdate logic matches what the client expects.
server.moduleGraph, the data structure that represents the live dependency graph during dev. Understanding it is prerequisite to writing meaningful hotUpdate logic.
The Environment API, the newer, multi environment aware plugin API introduced in Vite 6, relevant if you are writing plugins that need to behave differently for SSR versus client environments.

Bridge to rung 8: Rung 7 gave you the plugin API's full surface area. Rung 8 zooms into the HMR machinery that runs on top of it, the WebSocket channel, the module graph traversal that computes the update boundary, and the accept/dispose lifecycle that decides whether your component hot swaps or the page reloads.


Part 12. Mastering Hmr And The Hot Update Pipeline.

Mastering HMR and the Hot Update Pipeline.
Under the hood of instant feedback: how Vite's WebSocket channel, module graph, and accept/dispose boundaries decide hot swap vs. full reload, and how to control all three.

Tier: Advanced Lesson handle: Add import.meta.hot.accept with a dispose handler to a hand written module so its state survives edits, send a custom HMR event from a plugin's hotUpdate hook and handle it on the client, and diagnose one case where an edit forces a full reload instead of a hot swap.

Intuition.

Picture a live stage production. When an actor flubs a line, you don't evacuate the theater, rebuild the set, and seat the audience again from scratch, a stagehand whispers the correct line and the show continues. That is hot module replacement. A full page reload is the evacuation: all state gone, the browser starts from zero. HMR is the whispered correction: only the changed module swaps in, and everything else, scroll position, form input, running timers, component state, stays exactly where it was.

The catch is that the "stagehand" has to know which parts of the show can absorb a correction mid scene. Not every module can. If the module being changed has side effects that are baked into the DOM or into other modules' closures, swapping it silently would produce a desynchronized mess. The stagehand needs an explicit signal: "I, this module, promise to handle my own replacement cleanly." That signal is import.meta.hot.accept. A module that calls accept is an HMR boundary, the blast radius of any edit stops there.

Everything in this lesson follows from that one idea. The WebSocket channel is the stagehand's earpiece. The module graph is the map of every actor's dependencies. accept draws the boundary. dispose is the cleanup instruction. hotUpdate is how you, the plugin author, redirect the stagehand to do something completely custom.

What's actually happening.

The WebSocket channel.

When starts, the dev server opens a WebSocket connection to every browser tab running your app. Vite's client side runtime (, injected automatically into index.html) maintains this socket.

When you save a file, the OS notifies Vite's file watcher (powered by chokidar). Vite then:
Identifies which module(s) in its graph correspond to the changed file.
Walks the importers of that module upward, looking for the nearest ancestor that has declared itself an HMR boundary.
If a boundary is found, sends a message over the WebSocket containing the URLs of the modules that need to be re fetched.
If no boundary is found before the graph root (your main.js), sends instead.

The client runtime receives the message, dynamically re imports the changed modules via native ESM (the browser fetches them fresh from the dev server, bypassing the old in memory copy), and calls the accept callback you registered.

Whether an edit hot swaps or forces a reload depends entirely on finding an accept boundary between the changed file and the graph root.

The module graph.

Vite maintains an in memory directed graph of every module the dev server has served. Each node (ModuleNode) tracks:
The module's URL and resolved ID.
Its importers (who imports this module).
Its importees / dependencies (what this module imports).
Whether the module has declared itself self accepting.

This graph is what makes HMR propagation precise. When changes, Vite doesn't guess, it walks the importers edges until it either hits a self accepting module (boundary found, hot update) or the top of the tree (no boundary, full reload).

Accept boundaries in detail.

There are three calling forms of import.meta.hot.accept:

Self accept, the module handles its own replacement:

Accept a specific dependency, this module handles updates to one of its imports:

Accept multiple dependencies, handle updates to several imports at once:

Only modules that call one of these forms are considered boundaries. Everything else is opaque to HMR, changes propagate through them looking for something upstream that can absorb the update.

dispose and prune.

registers a cleanup callback that runs before the new module version takes over. It is the right place to cancel timers, remove event listeners, disconnect WebSocket connections, or unsubscribe from stores, anything the old module instance set up as a side effect.

is a lighter variant: it runs only when the module is removed from the page entirely (the importer stops importing it), not on every hot update. Use it when the module cleans itself up on updates anyway and only needs to do final teardown when fully ejected.

import.meta.hot.data, persisting state across updates.

The data object on import.meta.hot is a plain object that persists across hot replacements of the same module. When a new version of a module loads, its import.meta.hot.data already contains whatever the dispose handler (or the previous version) wrote into it.

The canonical pattern:

Important: mutate the data object's properties in place, do not re assign data itself ( will not work; the reference is managed by Vite's runtime).

invalidate.

is an action, not a lifecycle hook. Call it inside an accept callback when you realize at runtime that the update cannot be applied cleanly. Vite will invalidate the module and propagate the update upward to the next boundary, or trigger a full reload if there is none.

The hotUpdate plugin hook.

On the server side, plugins can intercept every hot update via the hotUpdate hook (introduced in Vite 6; the older handleHotUpdate hook is deprecated as of Vite 6 and slated for removal, check current docs for exact version). This hook is called for each environment separately.

The hook receives a HotUpdateOptions object:

Returning (empty array) tells Vite no modules need updating via the default path, your custom event has taken over. Returning undefined (or not returning) lets Vite proceed normally. Returning a filtered or expanded array changes which modules are invalidated.

Receiving custom events on the client.

Custom events sent via are received with:

You can also send events from the client to the server with and receive them in the plugin with. This two way channel lets you build rich developer tooling.

Framework HMR boundaries: React Fast Refresh and Vue.

You rarely call import.meta.hot.accept yourself in a React or Vue project because the framework plugins do it for you:
uses React Fast Refresh. Every / file that exports only React components is automatically wrapped with Fast Refresh boundary code. The plugin injects import.meta.hot.accept calls and the Fast Refresh runtime, which can preserve component state (hooks values) across edits without unmounting and remounting.
similarly registers each SFC as a self accepting HMR boundary, and uses Vue's own HMR runtime to patch component definitions in place.

The consequence: if you add a non component export (a plain constant, a class, a utility function) to a file that otherwise only exports components, React Fast Refresh may decide the file is no longer a "pure components" file and fall back to a full component remount (still not a full page reload, but state is lost). This is the most common source of "why did my state reset?" surprises in React+Vite projects.

Why a full reload happens instead of a hot swap.

The most frequent causes of full reloads:
No accept boundary found. The changed module has no accept call, and neither do any of its importers up to the root. Vite falls back to.
Circular dependency in the update path. Vite cannot safely determine execution order through a cycle and forces a reload.
A plugin's hotUpdate explicitly sends. Sometimes a plugin decides the change is too structural to patch (e.g., Vite itself does this for vite.config.js changes).
The module calls and no boundary exists above it.
React Fast Refresh sees a non component export. As described above, it degrades to a remount or reload rather than a state preserving swap.
The module is not in the module graph. Statically unreachable modules (e.g., something only loaded via in a worker) may not be tracked.

Vite fires a event on the client before the reload happens:

Listening here is a useful diagnostic tool, log the payload to see which file triggered the reload and trace back why no boundary was found.

The workflow (copy this).

This workflow has three parts that each map directly to the lesson handle: first you wire up a self accepting module with state persistence, then you send a custom HMR event from a plugin, then you deliberately trigger and diagnose a full reload.

Part A, State preserving module
Create (plain JS, no framework):
Import and call it from:
Run. Click the button three times (count = 3).
Edit counter.js, change the increment logic or add a console.log. Save.
Verify: the button still shows. State survived the hot swap.
Remove the call. Save again. Observe: the browser does a full reload and the counter resets to 0. This confirms that counter.js was no longer a boundary and the update propagated all the way to the root.

Part B, Custom HMR event from a plugin
In vite.config.js, add a plugin:
Create with any valid JSON content.
In, register the custom event listener:
Save with any change. Verify: the console logs the custom event, no module reload occurs, the page does not flicker.

Part C, Diagnose a forced full reload
Restore in counter.js.
Create:
Import it from both counter.js and main.js (creating a two importer situation, not a cycle but a diamond).
Edit shared.js. Observe in the console whether Vite does a hot swap or a full reload. (Both importers may be invalidated, if main.js is not a boundary, you get a reload.)
Add to shared.js itself. Edit it again. Now it self accepts and the reload stops.
Open the browser console and listen to to confirm which path is being taken at each step.

Produce the artifact.

Below is the complete, standalone deliverable for this lesson, three files that together demonstrate all three lesson handle skills. Copy them into a fresh scaffold (vanilla template, no framework).

vite.config.js

(any valid JSON; change it while dev server runs)

Pitfalls.

Pitfall 1: Re assigning import.meta.hot.data instead of mutating it

Wrong:

Right:

The data object is the actual persisted object managed by Vite's runtime. Reassigning the local parameter data does not replace it.

Pitfall 2: Calling outside an guard

In production builds, import.meta.hot is undefined. Accessing on undefined throws at runtime. Always guard:

The guard also helps bundlers tree shake the HMR block entirely from production output, since import.meta.hot evaluates to false in production.

Pitfall 3: Accepting a dependency but not the right path

import.meta.hot.accept path strings must match the import specifier exactly as written, not as resolved on disk.

An unmatched path silently does nothing, the module is not registered as a boundary and edits to that dep will propagate further up the tree.

Pitfall 4: Forgetting that dispose runs before the new module executes

The ordering is: dispose callback becomes new module loads and runs its top level code becomes accept callback. If your dispose callback reads from the new module (which has not loaded yet), you will get undefined. Data handoff only goes one direction: old becomes new via hot.data.

Pitfall 5: Adding non component exports to React Fast Refresh files

If you export a plain constant or utility from a file that also exports React components, may disable Fast Refresh for that file and fall back to a full component remount. The solution: keep utility code in files, keep React component files pure (only export React components and hooks).

Watch for this warning in the dev server console:

Pitfall 6: hotUpdate returning undefined when you mean to suppress

In a plugin, (implicit or explicit) means "proceed normally." To suppress the default update, return (empty array). This is easy to forget:

Pitfall 7: Expecting HMR to work for dynamically loaded modules outside the graph

If a module is loaded via into a Web Worker, or fetched manually with fetch, Vite does not track it in the main module graph. Edits to those files will not trigger HMR for the main thread. You may need a custom plugin that watches those files explicitly and sends a tailored event or invalidates a proxy module.

Terms used.

HMR (Hot Module Replacement): The mechanism by which changed modules are swapped into a running application without a full page reload, preserving application state.

Accept boundary: A module that calls and thus promises to handle its own (or a dependency's) hot replacement. The boundary is where update propagation stops.

Module graph: Vite's in memory directed graph of every module the dev server has served, tracking importers and importees so that HMR propagation can walk the dependency tree precisely.

import.meta.hot.data: A plain object that persists across hot replacements of the same module. Used to hand state from the outgoing module instance to the incoming one.: Registers a cleanup callback that runs just before the current module version is replaced. The callback receives hot.data as its argument.: Like dispose, but runs only when the module is fully removed from the page (no longer imported by anything), not on every update.: An action (not a hook) that forces the current module's importers to be re evaluated. Used inside accept when a hot swap is impossible at runtime.

hotUpdate hook: A Vite plugin hook called for each file change in each environment. It can read the changed file, inspect affected modules, return a custom module list, or send custom WebSocket events. Supersedes the older handleHotUpdate hook (deprecated in Vite 6).

handleHotUpdate hook: The predecessor to hotUpdate, deprecated as of Vite 6. Functioned similarly but was not environment aware. Check current Vite docs for removal timeline.

Custom HMR event: An arbitrary message sent over the HMR WebSocket via from the server and received on the client with.: A built in HMR event fired by Vite's client runtime just before a full page reload occurs. Useful for diagnostic logging.

React Fast Refresh: The HMR strategy used by. It patches React component definitions in place and preserves hook state without unmounting, but requires component files to export only React components.

ModuleNode / EnvironmentModuleNode: The internal data structure representing a module in Vite's module graph. Used by plugin hooks and accessible via server.moduleGraph.

Going deeper.

The natural next step from mastering HMR is understanding the two non app build targets: SSR and library mode. In an SSR setup, there are actually two module graphs, one for the server, one for the client, and HMR must update both correctly. The ModuleRunner / (the newer approach that is replacing ssrLoadModule) is where the hot update pipeline becomes environment aware in a first class way.

Rung 9 (SSR, Library Mode, and Multi Target Builds) starts exactly there: how Vite splits server and client module graphs, how ssrLoadModule works and why it is being replaced by the ModuleRunner/, and how library mode configures the build for package publication rather than app deployment. The mental model you built here, module graph, boundaries, environment awareness, is exactly the foundation rung 9 builds on.

Factual references: Vite HMR API docs Vite Plugin API docs hotUpdate hook migration


Part 13. Ssr Library Mode And Multi Target Builds.

SSR, Library Mode, and Multi Target Builds.
Two non app modes: Stand up a middleware mode SSR dev server, then reconfigure the same code as a distributable library with externalized peers and multiple output formats.

Tier: Expert Lesson handle: Build the same code two ways: stand up a middleware mode SSR dev server that renders on the server and hydrates on the client, then reconfigure build.lib to ship it as a distributable library with externalized peer deps and multiple output formats.

Intuition.

Every lesson up to here used Vite in its default "app mode": you get an index.html entry point, a dev server that serves that HTML, and a production build that outputs a self contained bundle you can deploy to a static host.

But Vite is really a platform. Underneath the app mode experience are two other operating modes that professional engineers reach for constantly:

SSR mode, your Node.js server (Express, Fastify, whatever you prefer) owns the HTTP lifecycle. Vite steps back and acts purely as a module transformer. When a request arrives, your server asks Vite to load the right module, calls its render function, and streams the resulting HTML. Vite's dev server is still running, handling HMR, serving assets, but it is nested inside your server as a piece of middleware, not sitting in front of it.

Think of it like a restaurant kitchen versus a food truck. App mode is a food truck: it handles the whole customer experience end to end. Middleware mode is a professional kitchen module that a full restaurant (your Node server) calls on for specific tasks: "I need the soup rendered right now."

Library mode, instead of shipping an application, you are shipping a reusable package. The output is not an index.html plus chunks but a set of files in multiple module formats (es, cjs, umd) that consumers will install from npm. Vite switches from building a closure wrapped app to building a transparent package with a real public API. Peer dependencies like React or Vue must not be bundled; they are listed as external so the consumer's app provides them.

The fascinating part of this lesson is that the same source code, a React component that renders a widget, can be treated both ways. You can build it as an SSR dev server to develop it, then configure build.lib to ship it to npm. Same component, two configurations, two completely different production artifacts.

What's Actually Happening.

The Two Module Graphs.

In app mode, Vite maintains one module graph: every file your client side code imports. In SSR, there are two graphs that coexist during development:
Client graph, modules the browser will run, transformed with browser targets, HMR injected.
Server graph, modules Node.js will run directly, transformed differently (no HMR injection, CommonJS interop, no browser specific transforms).

These graphs are managed through Vite's Environment API, introduced formally in Vite 6. Every environment (client, ssr, and any custom ones you define) has its own module graph, its own set of plugins that apply to it, and its own ModuleRunner, an object that knows how to import a URL by processing it through that environment's transform pipeline.

When you call in a legacy setup, Vite resolves the module through the ssr environment's graph. This API still works but is deprecated as of Vite 6. The replacement is the ModuleRunner API. You access the SSR runner via server.environments.ssr.runner and call instead.

To surface deprecated ssrLoadModule calls in your codebase without removing them yet, add this to your vite.config.ts:

This flag turns every ssrLoadModule call into a console warning so you can locate and migrate them.

Middleware Mode.

When you set and, Vite:
Does not serve index.html on its own, you own that response.
Still serves assets, transformed source files, and the HMR WebSocket.
Exposes a vite.middlewares Connect app you mount into your own server.

Your server's route handler calls to get the server side render function, calls it with the incoming URL, and sends back the resulting HTML with the appropriate tags for client side hydration.

SSR Externalization: ssr.noExternal and ssr.external.

When Vite processes a module for the SSR environment, it has to decide: should this dependency be externalized (loaded by Node's native require/import directly) or internalized (run through Vite's transform pipeline)?

The default is smart: most npm packages are externalized because Node can handle them natively and it is faster. But some packages ship untranspiled modern syntax or use Vite specific features (like import.meta.glob). These must go through Vite's pipeline.
ssr.noExternal, force these packages through Vite's transform. Examples: component libraries that ship raw TypeScript, packages with CSS imports.
ssr.external, explicitly externalize these, even if they are linked workspace packages (which Vite internalizes by default to give them HMR).

The two options can coexist. If a package appears in both, noExternal wins.

Library Mode: What Changes in the Build.

In library mode (build.lib), Rollup (or Rolldown in Vite 8+, check current docs) receives different instructions:
The entry is a JS/TS file, not index.html. There is no concept of an HTML shell.
The output is one or more module format files (, ), not a hashed chunk tree for caching.
Peer dependencies are marked external, they appear as import statements in the output, pointing at react, vue, etc., which the consumer supplies.
There are no asset inlining thresholds applied the same way; the output is meant to be further processed by the consumer's bundler.
CSS is handled separately, emitted as a standalone file rather than injected via JavaScript.

The build.lib.formats array controls which module formats are emitted. Common choices:

For a modern npm library, is the typical default when you have a single entry. If you also need umd, you must set build.lib.name (the global variable name for non module environments).

The fileName Function.

The fileName option controls output filenames. As a function it receives:

This keeps output predictable and makes the package.json exports map straightforward to write.

The Workflow (Copy This).

Part 1, SSR Middleware Dev Server.

Step 1, Scaffold

Step 2, Split your entry points

Rename becomes and create.

handles hydration:

exports a render function:

Step 3, Create the dev server

Create server.ts at the project root:

Step 4, Update index.html

Add the SSR outlet comment and point the client script at the client entry:

Step 5, Run it

Open. View source, you will see the rendered HTML from the server, not a blank. The React component is hydrated on the client, and HMR still works.

Step 6, Add the future deprecation warning

Add this to vite.config.ts so you'll catch any legacy ssrLoadModule usage:

Step 7, Production SSR build

The server build outputs a Node compatible module at. Your production server swaps for a static import of that file.

Part 2, Library Mode.

Step 1, Create a library entry

Suppose contains a component you want to ship. Create as your library's public API:

Step 2, Configure vite.config.ts for library mode

Step 3, Build

Vite emits three files in:

Step 4, Wire up package.json

Step 5, Emit TypeScript declarations (optional but professional)

Install:

Add it to your config:

After, you get. Add to package.json.

Produce the Artifact.

Below is the complete two file skeleton for a project that supports both SSR dev and library distribution. Use it as your starting point.

vite.config.ts, toggleable via environment variable:

server.ts, the SSR middleware dev server (unchanged from the workflow above).

package.json scripts:

One codebase, three build targets: SSR client bundle, SSR server bundle, and npm library.

Pitfalls.
Forgetting.

Symptom: Vite still serves index.html for unknown routes, so your Express catch all never fires, or you get double rendering.

Fix: Always pair with. The appType option specifically disables Vite's built in HTML serving.
Using ssrLoadModule and not knowing it is deprecated.

Symptom: Works fine but you see runtime warnings in Vite 6+ when is set.

Fix: Migrate to. The old API only works in process and cannot handle custom environments running in worker threads. Check the current Vite docs for the latest ModuleRunner API surface.
Bundling peer dependencies into the library.

Symptom: Your built library is enormous (React is inside the file). Consumers get two copies of React and see hooks errors at runtime ("rendered more hooks than during the previous render").

Fix: Every peer dependency, and their sub imports like, must appear in rollupOptions.external. Also list them in package.json under peerDependencies, not dependencies.
Forgetting globals for UMD output.

Symptom: UMD build throws when loaded via a tag.

Fix: For every externalized dep, provide the global variable name it exposes on window:

Without this, Rollup cannot rewrite the import into a global reference, and the UMD wrapper breaks.
CSS not being consumed by library users.

Symptom: Library users install your package, import the component, and there are no styles. The component renders unstyled.

Fix: Vite emits CSS to a separate. You must document that consumers should import it:

Or, configure CSS in JS or CSS Modules in a way that works without a separate import step. A common pattern is to instruct consumers via README, or to inject styles programmatically. There is no automatic injection in library mode by default.
SSR module leaks state between requests.

Symptom: One user's request data bleeds into another user's rendered output.

Fix: Module level state in server rendered code is shared across all requests in the same process, because Node's module cache keeps the same module instance alive. Never store per request data in module scope. Pass state through function arguments or use request scoped context (like React's server context).
Stack traces pointing at compiled output instead of source.

Symptom: SSR errors show line numbers in dist files, not your source.

Fix: Call in your error handler before passing it to next:

This rewrites the stack trace using source maps so you see the real file and line in development.
ssr.noExternal omitted for packages that use Vite features.

Symptom: A dependency that uses import.meta.glob or ships raw TypeScript throws a syntax error at runtime when Vite externalizes it (because Node cannot parse those constructs natively).

Fix: Add the package to ssr.noExternal so Vite transforms it before Node runs it:

Terms Used.

Middleware mode, A Vite server configuration  where Vite acts as an Express/Connect middleware rather than a standalone HTTP server. Your own server handles routing; Vite handles transforms and HMR., Tells Vite not to serve index.html automatically. Required when using middleware mode so your server's catch all route is reached.

SSR environment, The second module graph Vite maintains in parallel with the client graph. Modules here are transformed for Node.js execution: no HMR injection, CJS interop enabled, different target.

ssrLoadModule, Legacy API on the Vite dev server for loading a URL through the SSR module graph. Deprecated in Vite 6 in favor of the ModuleRunner API. Set to surface usages.

ModuleRunner, The Vite 6+ object associated with each environment that can a module after running it through that environment's transform pipeline. Accessed via.

future.removeSsrLoadModule, A Vite config option that emits deprecation warnings for ssrLoadModule calls. Helps you migrate to ModuleRunner before the API is removed in a future major.

ssr.noExternal, SSR config list of npm packages that must be processed by Vite's transform pipeline before Node runs them (e.g., packages that ship raw TypeScript or use import.meta).

ssr.external, SSR config list of packages to externalize even if they are linked workspace packages (which Vite would otherwise internalize for HMR support).

Library mode, A Vite build configuration (build.lib) that produces a distributable npm package instead of an application. Output is module files (ES/CJS/UMD), not an HTML linked chunk tree.

build.lib, The configuration object that activates library mode. Requires entry (a JS/TS file), accepts name, formats, and fileName.

build.lib.formats, Array controlling which module format files are emitted: (ES modules), (CommonJS), (Universal Module Definition), (Immediately Invoked Function Expression).

rollupOptions.external, Tells Rollup (or Rolldown) which imports to leave as is rather than bundling. Used to externalize peer dependencies in library builds.

rollupOptions.output.globals, Maps externalized module IDs to the global variable name used by UMD and IIFE output when the dependency is loaded via tag., A community plugin that generates TypeScript declaration files  during a library build, making your package properly typed for consumers.

ssrFixStacktrace, A Vite dev server method that rewrites error stack traces using SSR source maps, pointing errors at your source files rather than compiled output.

Environment API, The Vite 6 formal model for multiple named build/runtime environments (client, ssr, and custom ones). Each has its own module graph, plugin pipeline, and ModuleRunner. The foundation for future SSR and edge runtime support. Check current docs for the full API surface.

Going Deeper.

From here, three directions are worth pursuing:

The full Environment API, This lesson scratched the surface of vite.environments. The Environment API lets you define completely custom environments, imagine a worker environment for Cloudflare Workers, or an edge environment targeting Deno Deploy. Each environment can run in a different thread, process, or even a remote runtime. Read and the framework author guide alongside it.

Streaming SSR, This lesson used renderToString, which blocks until the entire tree is rendered. React 18's renderToPipeableStream and renderToReadableStream stream the HTML as it renders, unlocking Suspense boundaries for true streaming SSR. The Vite SSR setup is identical; only the render function body changes.

Monorepo library distribution, In large codebases, library mode is paired with TypeScript project references, changesets for versioning, and a package manager workspace. The flag is especially important here, it collapses all internal type files into one public that ships cleanly.

Rung 10 preview, The next lesson operates at the architectural level: migrating a real webpack project to Vite (mapping loaders to the plugin/asset system, require.context to import.meta.glob) and designing multi target builds with the full Environment API. Where this lesson showed you Vite's non app modes, rung 10 shows you how to reason about them at scale, choosing the right environment per target and understanding the Rolldown/Oxc consolidation that changes the performance profile of every build.


Part 14. Architecting Builds Environment Api And Webpack Migration.

Architecting Builds: Environment API and Webpack Migration.
Think like a build architect: migrate a real webpack project to Vite end to end, then design multi environment builds with the Environment API and the Vite 8 Rolldown/Oxc unified toolchain.

Tier: Master Lesson handle: Migrate a non trivial webpack app to Vite, map loaders/plugins, port dev server proxy and env handling, replace require.context with import.meta.glob, and sketch a multi environment build (client + SSR/edge) using the Environment API.

Intuition.

Picture a large city's water system built in the 1970s. It works, water reaches every tap, but it uses seventeen different pipe standards, three pumping stations that don't talk to each other, and a separate contractor for maintenance on each block. That's a mature webpack project: functional, but held together by a proliferation of loaders, plugins, config overrides, and tribal knowledge.

Migrating to Vite is less like "swapping the engine" and more like rebuilding the city's plumbing around a single unified standard. The pipes are smaller where they need to be, bigger where flow is high, and a single control room monitors everything. When you're done, a junior engineer can read the whole config in ten minutes.

The Environment API takes the analogy further: imagine you now need to supply not just homes (browser) but also a hospital that needs sterile water (SSR, Node.js runtime) and a field camp running on different infrastructure entirely (edge workers, Cloudflare, Deno). The old system had no concept of "different consumers with different constraints." The Environment API gives you a single blueprint that models each consumer explicitly, its own resolution rules, its own module graph, its own runner, while still being managed from one control panel.

And underneath all of it in Vite 8, there is now a single Rust based engine, Rolldown and Oxc, doing the work that used to be split between esbuild (dev transforms, dep pre bundling), Rollup (production bundling), and terser (minification). One engine, one pipeline, consistent behavior between dev and prod.

What's Actually Happening.

The Vite 8 Rolldown/Oxc Consolidation.

Before Vite 8, the build pipeline was a three headed hydra:

Vite 8 (released March 2026) replaced this with:

Rolldown is a Rust native bundler that speaks the Rollup plugin API natively. Because Rolldown and Oxc are built by closely aligned teams, consistent behavior across dev and prod is now guaranteed by design rather than by convention.

The compatibility layer is the migration story's key unlock: Vite 8 automatically converts existing rollupOptions and optimizeDeps.esbuildOptions config into their Rolldown/Oxc equivalents. Most projects that worked on Vite 7 work on Vite 8 without touching the config. optimizeDeps.esbuildOptions is now deprecated but not removed, it silently maps to optimizeDeps.rolldownOptions. Check the current Vite migration guide at for the exact deprecation timeline.

rolldown vite: the stepping stone. For large or complex projects, the Vite team provides a npm package that backports Rolldown into Vite 7 without any other Vite 8 changes. This lets you isolate "did this break because of Rolldown?" from "did this break because of Vite 8?". The two step migration is: swap vite for becomes fix any Rolldown specific issues becomes upgrade to vite 8.

The Environment API.

The Environment API is the architectural centerpiece introduced in Vite 6 and stabilized in Vite 8. It formalizes a concept that was previously implicit: different consumers of your build have different runtime constraints and need different module graphs.

The two environments you get by default in every Vite project:
client: Browser. Modules are transformed for ESM consumption, assets are hashed, HMR is injected via.
ssr: Node.js server. Modules resolve with Node conditions, no HMR injection, external packages are not bundled.

You can add custom environments, for Cloudflare Workers, Deno, a WebWorker, a React Server Components layer, each with its own:
resolve.conditions: What package.json exports conditions to honor (e.g., for Cloudflare).
resolve.external: What to leave unbundled.
build.outDir: Where to emit artifacts.
Plugin pipeline: You can restrict a plugin to run only in specific environments with applyToEnvironment.
ModuleRunner: An object that can execute modules in the target runtime, potentially in a separate thread or Worker process, so dev server behavior matches production as closely as possible.

Under the hood, each environment is a BuildEnvironment instance (for build time) or a DevEnvironment (for dev server), both exposing a module graph that is fully independent of the other environments' graphs. That independence is the key insight: an import that resolves to a browser shim in client can resolve to a full Node.js implementation in ssr, two different nodes in two different graphs, no collision.

ModuleRunner and ssrLoadModule. In earlier Vite versions, SSR module execution went through. That API is now deprecated in favor of ModuleRunner, which can run in a separate Worker thread or even a remote process, giving you true runtime isolation during dev. The RunnableDevEnvironment exposes a method that replaces ssrLoadModule. Check the current docs at for the exact API surface and stability notes.

Webpack to Vite: the Conceptual Mapping.

Webpack's mental model is everything is a module, and loaders transform non JS into JS. Vite's mental model is files are files; the dev server serves them as native ESM, and the bundler handles them at build time via plugins and built in transforms.

The mapping:

The Workflow (Copy This).

This is the procedure for migrating a non trivial webpack application to Vite 8 and then wiring up a second environment for SSR or edge. Work through it in order; each step has a concrete verification.

Phase 1: Audit and Scaffold.

Step 1, Inventory your webpack config.

List every loader and plugin in webpack.config.js. For each one, classify it:
Built in in Vite: CSS, Sass/Less/Stylus, TypeScript, JSON, static assets, web workers.
Has a direct Vite plugin: SVG, GraphQL, Vue, React (via ).
Needs a Rollup compatible plugin: Most Rollup plugins work in Vite unchanged.
Needs a custom Vite plugin or workaround: Webpack specific transforms with no Rollup equivalent.

Step 2, Install Vite alongside webpack (don't delete webpack yet).

Step 3, Move index.html to the project root.

Webpack treats as a template processed by HtmlWebpackPlugin. Vite treats index.html in the root as the true entry point. Move it, remove HtmlWebpackPlugin processing tokens like, and add your script tag explicitly:

Step 4, Write a minimal vite.config.ts.

Step 5, Run and look at the console errors.

Expect a first pass error list. The most common at this stage: bare require calls, missing VITE prefix on env vars, unresolved process.env references. This is your bug list for Phase 2.

Phase 2: Fix the Five Common Breaks.

Fix 1, Environment variables.

Webpack projects typically use (Create React App) or bare process.env.MY VAR. Vite exposes only VITE prefixed vars at.

Rename your variables:

Update every reference in source:

If you have a large codebase, do a search replace: process.env.REACT APP becomes import.meta.env.VITE. For process.env.NODE ENV, use import.meta.env.MODE or add a define shim:

Fix 2, require.context becomes import.meta.glob.

Webpack's require.context is a non standard API for dynamic directory imports. Vite's equivalent is import.meta.glob.

For lazy loaded registrations (the more common pattern):

Note that import.meta.glob paths must be string literals, no dynamic expressions. If webpack code computed the directory path at runtime, you must restructure it to use a static glob pattern.

Fix 3, CommonJS interop.

Webpack handles CJS module.exports / require transparently in application code. Vite's dev server runs native ESM, so require in your own source code will throw. The fix is to convert source files to ESM. For third party dependencies, Vite's pre bundler (now Rolldown) handles CJS becomes ESM conversion automatically.

If you have a specific dep that doesn't pre bundle cleanly, force it:

If a package publishes broken ESM that Rolldown can't handle:

Fix 4, Static assets and the directory.

In webpack, CopyWebpackPlugin copies files from a source dir to. In Vite, files in are copied verbatim, no hashing, no transformation. Anything else imported in JS gets hashed and optimized.

Move files that should not be hashed (robots.txt, favicon.ico, well known paths) into. Move everything else into and import them.

Fix 5, Aliases and path resolution.

Webpack's resolve.alias maps cleanly to Vite's resolve.alias. The only gotcha: Vite aliases are prefix matched, not just exact matched, and you may need to use path.resolve to get absolute paths.

If you use TypeScript path aliases in tsconfig.json, add the plugin, it reads paths from your tsconfig so you don't duplicate them in vite.config.ts.

Phase 3: The Rolldown Migration Path (for Large Projects).

If your project is large enough that you're not sure whether breakage comes from Rolldown or from Vite 8's other changes, use the stepping stone:

Run your full test suite and build. Fix any Rolldown specific issues (these are usually around edge case CJS interop or plugin compatibility). When the build is green:

Fix any remaining issues, which are now clearly Vite 8 (not Rolldown) related.

The compatibility layer in practice: most rollupOptions just work. The auto conversion means:

Phase 4: Wiring Up the Environment API.

Once the baseline migration is working, you can add a second environment for SSR or edge. This is the "multi target build" design exercise.

Step 1, Declare environments in config.

Step 2, Write the entry points.

Step 3, Build all environments.

Step 4, Dev server with SSR using ModuleRunner.

Note: the exact API shape is documented at. Check it, the API evolved between Vite 6 and 8 and the stability annotations matter.

Produce the Artifact.

Here is a complete migration reference you can keep open while migrating. Fill in the right column for your project.

Worked Example: SVG Loader.

One of the most common migration stumbling blocks is SVGs. Webpack teams typically use to import SVGs as React components. Here's the Vite equivalent:

Worked Example: Dynamic Route Auto Registration.

A common webpack pattern uses require.context to auto register route components:

Pitfalls.

Pitfall 1: require in source code.
Symptom: in the browser console.
Cause: Vite's dev server is pure ESM, there is no CommonJS runtime in the browser.
Fix: Convert the file to ESM (import/export). If the require is inside a try/catch for optional loading, use dynamic import instead.

Pitfall 2: import.meta.glob path must be a string literal.
Symptom: Build error "Vite: glob import path must be a string literal."
Cause: You passed a variable or template literal with a runtime computed prefix.
Fix: Hardcode the directory in the glob pattern. If you need to select from multiple directories, write multiple separate import.meta.glob calls and merge the results.

Pitfall 3: Missing VITE prefix causes silent undefined.
Symptom: import.meta.env.MY VAR is undefined at runtime even though defines it.
Cause: Vite strips any env var not prefixed with VITE before injecting them into client code, this is a deliberate security boundary.
Fix: Rename the variable to VITE MY VAR in all files and update all references.

Pitfall 4: process.env is not defined globally.
Symptom: Third party package throws.
Cause: Unlike webpack (which polyfills process via ProvidePlugin or ), Vite does not inject process by default.
Fix: Add a define shim for the specific properties the package reads, or use if the package needs full Node.js globals.

Pitfall 5: Public path confusion.
Symptom: Assets 404 in production because their URLs don't match the CDN path.
Cause: Webpack's output.publicPath was set; Vite's base was left at default.
Fix: Set base in vite.config.ts to match your CDN prefix (e.g., ).

Pitfall 6: SSR with ssrLoadModule deprecation.
Symptom: Deprecation warnings in the console when running dev SSR.
Cause: is deprecated in favor of the ModuleRunner API in the ssr environment.
Fix: Access instead. See for the current stable API shape.

Pitfall 7: Rolldown plugin compatibility.
Symptom: A Rollup plugin throws an error or produces incorrect output under Vite 8.
Cause: Rolldown implements the Rollup plugin API but is not 100% identical, edge cases in hooks like renderChunk, generateBundle, or custom resolveId logic can differ.
Fix: Check if the plugin has a Vite 8 / Rolldown compatible release. If not, use to isolate whether it's a Rolldown issue, then open an issue on the plugin's repo. As a workaround, you can sometimes use the build.rollupOptions.plugins array to scope a problem plugin to build time only, giving you more control.

Pitfall 8: Forgetting on glob imports.
Symptom: Route or module map is empty at runtime.
Cause: import.meta.glob without returns a map of loader functions, not loaded modules. Accessing returns undefined because is a function, not a module.
Fix: Add to get synchronously loaded modules, or to invoke the loader.

Terms Used.

Rolldown, A Rust native bundler that is the sole bundler in Vite 8, replacing both esbuild (for dev transforms and dep pre bundling) and Rollup (for production). Implements the Rollup plugin API, enabling most Rollup plugins to work without changes.

Oxc, A Rust based JavaScript/TypeScript parser and transformer used internally by Rolldown. Replaces esbuild's transform step for JS/TS. Not typically configured directly by end users.

Lightning CSS, A Rust based CSS transformer and minifier, the default CSS minifier in Vite 8, replacing esbuild's CSS handling.

rolldown vite, A separate npm package that ships Vite 7 with Rolldown integrated, without the other Vite 8 changes. Used as a stepping stone for large migrations: isolate Rolldown issues before taking the full Vite 8 upgrade.

Compatibility layer, Vite 8's internal mechanism that auto converts existing rollupOptions and optimizeDeps.esbuildOptions configuration to their Rolldown/Oxc equivalents, allowing most projects to upgrade with zero config changes.

Environment API, The Vite 6+ system that models each build target (browser, Node.js SSR, edge worker) as a first class Environment with its own module graph, resolve conditions, plugin pipeline, and ModuleRunner. Stabilized in Vite 8.

BuildEnvironment, A Vite class representing one build target (e.g., client, ssr, edge). Encapsulates resolve config, plugin container, and output configuration for that target.

DevEnvironment, A Vite class representing one environment during the dev server lifecycle. Has its own module graph and HMR infrastructure.

ModuleRunner / RunnableDevEnvironment, The Vite 8 mechanism for executing modules in the target runtime during dev. Replaces. Can run in a separate Worker thread or remote process.

import.meta.glob, Vite's static import globbing API. Accepts a string literal pattern and returns either a map of lazy loader functions (default) or a map of already loaded modules.

require.context, Webpack's non standard API for dynamic directory imports. Has no equivalent in native ESM; replaced by import.meta.glob in Vite.

base, Vite's equivalent of webpack's output.publicPath. Sets the public URL prefix for all generated assets.

CJS interop, The mechanism by which Vite's pre bundler (Rolldown) converts CommonJS modules to ESM so they can be consumed by the native ESM dev server.

optimizeDeps.esbuildOptions, Deprecated in Vite 8. Previously used to pass options to esbuild during dependency pre bundling. Now auto converted to optimizeDeps.rolldownOptions.

Going Deeper.

What to study next:
Vite's official migration guides: for the v7 becomes v8 changelog, and watch for which esbuildOptions / rollupOptions behaviors diverge in Rolldown edge cases.
Rolldown documentation: rolldown.rs, understanding Rolldown's own plugin API and what it adds beyond Rollup's API helps you write plugins that take advantage of Vite 8 rather than merely tolerating it.
Environment API in depth, four separate pages, each targeting a different audience (app authors, framework authors, runtime providers, plugin authors).
Cloudflare / Deno adapters: See how framework teams like Remix and Nuxt use the Environment API to write adapters for non Node runtimes, these are the canonical real world examples of custom environments in production use.
Vite DevTools: The integrated build analysis (ships with Vite 8) gives you module graphs, chunk maps, plugin timing, and asset reports in the browser, use it during migration to confirm that chunk shapes match or improve on webpack's output.

Bridge to what's beyond this series:

You've reached the top of the Vite ladder. The natural next frontier is framework internals: how does a meta framework like Remix, Nuxt, or SvelteKit implement its Vite plugin? Their plugins are the most sophisticated use of the plugin lifecycle, the Environment API, and the HMR pipeline simultaneously. Reading one framework adapter from source, start with or, is the graduate curriculum. Everything in lessons L7, L10 clicks into place when you see it all used together in anger.


Part 15. Debug.

Vite, Debugging at Staff Level.
How a Vite build layer actually fails, the order you investigate in, and when a staff engineer stops root causing and just stabilizes the build.

Vite sits at a nasty seam: it's the machine that turns your source into what the browser runs, which means when it misbehaves you can't fully trust either your source or the running output, the bug might live in the translation between them. Worse, it's two machines (dev server and production bundler, see concepts) that fail in different ways, and the most demoralizing bugs are the ones that appear in only one of them. This playbook is about navigating that seam with a method instead of by flailing at config keys.

How this layer fails, a taxonomy.

These are the characteristic failure families of a Vite codebase specifically, not generic "the app is broken":
Dev only or build only bugs (the two machines split). The largest category. Dev serves raw ESM, unminified, untree shaken; build minifies via Oxc, tree shakes, and rewrites URLs. Any bug that lives purely in that gap, code shaken away as dead, an env var replaced at build but not dev, an asset the bundler couldn't statically see, will reproduce in exactly one machine and mock you in the other.
Pre bundle cache staleness. The deps cache goes out of sync with reality after a lockfile change, a linked local package, or a version bump. Symptoms: an import resolving to an old copy, a dep that "doesn't exist" that clearly does, or changes to a dependency not taking effect.
Module resolution surprises. An alias, an export condition (import/require/browser), a symlinked/monorepo package, or a dual CJS/ESM package resolves to a different file than you assumed. The code you're editing isn't the code that's running.
HMR boundary failures. An edit forces a full page reload (losing app state) instead of hot swapping, or a hot update applies but leaves a stale side effect (a duplicated event listener, a zombie timer) because a dispose was missing.
Plugin pipeline defects. Wrong plugin order (enforce), a plugin that should only run in build firing in serve or vice versa (apply), or two plugins fighting over the same transform. The output is subtly wrong and no single plugin looks guilty.
Env / define static replacement traps. A variable wasn't VITE prefixed so it's undefined on the client; or a define replacement did a blunt text substitution that landed somewhere you didn't intend.
Asset URL breakage under a non default base. Works at the site root, 404s under a subpath deploy, because an asset was referenced by a runtime string the bundler never rewrote.
Chunking / tree shaking regressions. A route that was lazy loaded got pulled into the main bundle, or a "sideEffects" mislabel caused code to be shaken away or not shaken away.

The triage sequence, the first 15 minutes.

Order matters because each step cuts the largest remaining ambiguity, cheaply, before the expensive steps.
First: which machine? Dev or build. Before anything else, establish whether the bug reproduces in, in on a fresh build, or both. This one question halves your world, it tells you whether you're debugging the on demand transform pipeline or the bundler, and those share almost no failure modes. Never skip it; a huge fraction of wasted Vite time is spent applying dev server reasoning to a build only bug.
Second: is it stale? Prove you're running the code you think you are. Open the failing module in the browser Network tab (dev) or read the emitted chunk (build) and confirm the actual bytes match your source. If dev, this is also the moment to suspect the deps cache: a quick restart eliminates pre bundle staleness as a variable. An astonishing number of "impossible" bugs are just a stale cache or a browser serving from memory.
Third: what did the pipeline actually do to this module? Now that you know the machine and that it's not stale, open vite plugin inspect (dev) or the bundle visualizer (build) and look at the specific module. Read the transform chain or the chunk membership. This is where the real cause usually becomes visible, because you're finally looking at Vite's decision instead of its downstream effect.

The logic of the order: step 1 picks your entire toolset, step 2 rules out the cheapest and most common false cause, step 3 is the first step that actually costs attention, so you earn your way to it. Reversing this order (diving into inspect before confirming the machine and freshness) is how people spend an hour explaining a bug that a cache flush would have erased.

Localizing the fault, cutting the search space in half.
Bisect on the two machines. Reproducing in one machine only is a bisection: it eliminates every failure mode exclusive to the other machine. A build only bug immediately clears HMR, the dev server, and the deps cache from suspicion and points you at tree shaking, minification, or asset rewriting.
Bisect the plugin list. When output is wrong and you suspect a plugin, remove or disable plugins in halves and re run. Because Vite plugins form an ordered pipeline, a binary search over "which half of the plugins, when removed, fixes it" localizes the offending plugin (or the ordering conflict between two) in a handful of restarts. vite plugin inspect shortcuts this by showing the ordered chain directly, but disable in halves works even without it.
Bisect the module graph with a minimal reproduction. Copy the failing import into the smallest possible file that still triggers the bug. If it survives, you've cut away the entire rest of the app; if it vanishes, the bug is an interaction, and you've learned it needs a neighbor, bisect which neighbor by adding imports back in halves.
Bisect on version. For "it broke after an upgrade," the deps/lockfile is your bisection axis: pin the suspect dependency (or Vite itself) back a version and re test. Vite's dev/build determinism makes this a clean signal, a version pin that fixes it names the regression's home.
Bisect config by emptying it. For config shaped mysteries, start from an empty and add your config back in halves. Config interactions (an alias plus a base plus an SSR external) produce emergent bugs that only a bisection over the config object itself will isolate.

The hard bugs.

1. The dev/prod only heisenbug. Everything works in; production is broken (or the reverse). How to corner it: refuse to debug it in the machine where it doesn't reproduce, that's zero information time. Reproduce locally under on a real build so you have a fast loop in the machine that shows the bug. Then narrow to the mechanism: is code being tree shaken away (search the built chunk for the missing symbol, if it's absent, dead code elimination ate it), is an env var unreplaced (a VITE prefix or define issue that only bites the build), or did an asset URL not get rewritten (grep the built output for a raw source path). The fix is almost never "turn off minification", that just hides which of these three it was.

2. The stale pre bundle ghost. You changed a dependency (or a linked local package) and Vite keeps running the old one; or a dep intermittently fails to resolve. How to corner it: treat the deps cache as guilty until proven innocent, restart with to drop and re optimize from scratch. If that fixes it, the bug was cache staleness and you should ask why the cache didn't invalidate (a package that changed without a version bump, common with / workspace packages, these often want an optimizeDeps.exclude or a server.watch inclusion). If doesn't fix it, you've cheaply cleared the single most common suspect and can move on to resolution.

3. The full reload instead of hot swap. An edit that should hot update blows away the whole page and your app state. How to corner it: watch the WS frames in DevTools, Vite prints a message with a reason, naming the module that broke the HMR chain. The cause is almost always a missing accept boundary: some module in the importer chain re exports or mutates in a way no import.meta.hot.accept can absorb, so Vite conservatively falls back to a reload (see L08). Framework files (React Fast Refresh, Vue SFCs) establish their own boundaries; hand written non component modules do not unless you add one. Corner it by walking up from the edited file to the first module that lacks a boundary.

4. The zombie side effect. HMR does hot swap, but stale state accumulates, duplicate event listeners after each save, timers that never die, a WebSocket reconnecting on every edit. How to corner it: this is the mirror of bug 3, the accept worked but the cleanup didn't. The module replaced itself without a dispose callback to tear down its side effects, so the old instance's listeners live on. Reproduce by editing repeatedly and watching the listener/timer count climb, then add the dispose that unwinds exactly what the module set up. This is a heisenbug in the classic sense: it only manifests across edits, so it's invisible to a fresh page load and to your tests.

5. The resolution phantom. You're editing a file, saving, and nothing changes, because the running code is a different file than the one you have open (a dual package CJS/ESM hazard, a wrong export condition, a symlink resolving to a cached copy). How to corner it: stop trusting your assumption about which file runs and get ground truth, on the exact specifier prints the resolution decision. It will show you the real path, and it's frequently not the one you expected. This bug is nasty precisely because every edit you make is to an innocent file, so it feels like Vite is ignoring you.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"My change isn't taking effect" becomes blaming HMR. Usually it's the deps cache (bug 2) or the browser serving from memory cache, not the hot update pipeline. Confirm freshness in the Network tab before you touch anything HMR related.
"It's slow to start" becomes blaming Vite's speed claims. Cold start slowness is almost always the pre bundle/optimize step chewing through a new or heavy dependency, not the dev server itself. The terminal log names it. The fix is optimizeDeps tuning, not abandoning Vite.
"Production is broken, so minification broke my code" becomes disabling minify. Turning off minify sometimes makes the bug vanish, which feels like proof, but it usually just changed timing or naming enough to mask a tree shaking or env replacement bug. You've hidden the cause, not found it. Chase which of the three build only mechanisms it actually was.
"The import is undefined" becomes assuming a bad export. Frequently it's an env var that wasn't VITE prefixed (so it's undefined on the client by design, not by accident) or a define replacement that didn't fire. Check the prefix rule before you go spelunking in the dependency's source.
"404 on assets in production" becomes blaming the CDN. Very often it's a non default base interacting with a runtime string URL the bundler never rewrote. Reproduce under with the production base set, if it 404s there too, the CDN is innocent.
"HMR is flaky" becomes assuming a Vite bug. The overwhelmingly common cause is a missing accept boundary or a missing dispose in your code (bugs 3 and 4), which the WS frame log will reveal as an intentional with a reason.

When to stop debugging.

Root causing is a luxury you spend when the build is stable enough to afford it. It is the wrong instinct during an active incident.

Rollback first triggers. If a production deploy is broken and you have a known good previous artifact, redeploy the previous build now and root cause afterward. Vite builds are deterministic and the output is a static artifact, rolling back is fast, safe, and total. There is almost never a good reason to debug in place a broken prod build while users are hitting it when a clean prior is one deploy away.

Mitigate first triggers. If a build is failing in CI and blocking every merge, the staff move is to unblock the pipeline first: pin the regressed dependency back a version, or temporarily disable the offending plugin behind a flag, so the team keeps shipping while you investigate the real cause on your own branch. A green pipeline for everyone else is worth more than your being right quickly.

Preserving evidence while you stabilize. The discipline that separates a clean rollback from a lost investigation:
Capture the broken artifact and its inputs before you roll back. Save the failing (or its build log), the exact lockfile, and the Vite/plugin versions. A rollback that discards the evidence turns "we fixed it and learned why" into "it went away and we don't know why," and the second one recurs.
Record the reproduction, not just the symptom. Note which machine reproduced it (dev vs preview), whether changed anything, and the minimal repro if you found one. That trio is the entire head start for the post incident root cause.
Leave the mitigation visibly temporary. A pinned version or disabled plugin must carry a tracking note, or your "temporary" mitigation becomes permanent tech debt nobody remembers the reason for. The stabilization bought you time; the ticket is what makes you spend it.

The staff judgment in one line: stabilize on the timescale of the users' pain, root cause on the timescale of preventing recurrence, and never let the first erase the evidence the second needs.

See also./tools.md, the instruments this playbook reaches for, in depth./concepts.md, the ten rung concept ladder these failures map onto./webpack/ index.md, the migration source whose mental model most Vite bugs are inherited from./debugging/ index.md, the general debugging discipline underneath these domain specifics./web performance/ index.md, for the chunking and load time side of build bugs


Part 16. Tools.

Vite, Tools.
The staff engineer's instrument panel for a Vite codebase: what to look at, what each instrument actually tells you, and what to wire up before the build breaks at 2am.

Vite is two machines wearing one CLI, an on demand ESM dev server and a Rolldown/Oxc production bundler (see concepts). Almost every "Vite is broken" report is really a question about one of those two machines: what did the transform pipeline do to this module? or what did the bundler decide to put in which chunk? Good tooling here is mostly about making those two invisible decisions visible. The tutorials teach you and the browser Network tab and stop. This page is about the instruments a staff engineer reaches for once the obvious ones have shrugged.

The toolbox at a glance.

Core tools, deeply.

Browser DevTools, the Network tab in ESM mode.

What it is. In dev, Vite doesn't bundle, it serves your source files individually over HTTP as native ES modules. The Network tab is therefore not a peripheral view of your app; it is the module graph, rendered live. Every, every and import, every pre bundled dep from shows up as its own request.

How a staff engineer actually uses it. Not to confirm "the page loaded", to answer identity and freshness questions. When a change isn't showing up, you open the failing module's request and read the actual bytes the browser received, because the number one dev server illusion is that your editor and the browser disagree about what a file contains. You check the request URL's query suffix ( timestamps mean HMR re fetched it; a missing suffix means the browser served from memory cache). You confirm a dependency came from (pre bundled) rather than being loaded raw (a waterfall of hundreds of tiny requests is the visible symptom of a dep that escaped optimizeDeps).

Power move. Filter Network to WS, click the HMR socket, and watch the frames. Vite narrates every hot update as a JSON message, update with a list of module paths, or with a reason. When someone says "HMR is flaky," the WS frame stream tells you in seconds whether Vite sent the update (your client accept logic is the bug) or decided on a full reload (a boundary problem, see L08).

Blind spot. The Network tab shows you the output of the transform pipeline, never the why. It shows that a module arrived mangled; it can't tell you which of your seven plugins mangled it. For that you need inspect or DEBUG.

The dev server terminal log (and logLevel / customLogger).

What it is. The unglamorous scrolling text where Vite reports startup, the pre bundle/optimize step, HMR events, and errors. Most people alt tab past it.

How a staff engineer actually uses it. As the pre bundling seismograph. The optimize step (Rolldown/Oxc converting CJS deps to ESM and collapsing many file packages) is the single most common source of "why did my server just stall for two seconds mid session?", it re runs when Vite discovers a new dependency at runtime. The terminal is where that re optimize is announced, and where the reason for a full page reload is printed. When reloads feel random, you stop guessing and read the log: it will name the file that triggered it.

Power move. Turn the verbosity up deliberately. Raising logLevel (or dropping in a customLogger) surfaces the optimize decisions and HMR reasoning you normally suppress; do this the moment a dev server behavior gets weird rather than staring at a quiet default log and inferring.

Blind spot. The terminal aggregates. It'll tell you a re optimize happened but not the precise resolve chain that pulled the new dep in, that's a / question., the internal trace.

What it is. Vite is instrumented with the debug library under namespaces like, and. Setting the DEBUG environment variable to a namespace (or for all) turns that instrumentation on.

How a staff engineer actually uses it. Surgically, one namespace at a time. is a firehose; the skill is picking the namespace that matches your hypothesis. Import resolving to the wrong file? prints every id resolution decision so you can see exactly which alias, condition, or node modules hop won. Deps cache misbehaving?. HMR doing something surprising?. You form a hypothesis first, then enable the one namespace that would confirm or kill it.

Power move. Combine a resolve trace with a single reproducing import. Create the smallest file that triggers the bad resolution, run with only, and read the decision line for that exact specifier, you get the ground truth resolution instead of arguing with your mental model of Node resolution rules.

Blind spot. It's a log of Vite's own internals. It will not show you what a third party plugin did inside its transform hook, plugins are opaque to the core trace. That gap is exactly what inspect fills.

vite plugin inspect.

What it is. A dev only plugin (by antfu) that records the input and output of every plugin hook for every module and exposes them at a local inspector UI served alongside your app. It is the single most important non obvious tool in the Vite ecosystem.

How a staff engineer actually uses it. As an X ray of the transform pipeline. You pick a module and see the ordered chain of transforms applied to it, the raw source, then each plugin's output diff, in the order they actually ran. This collapses an entire class of investigations. "Why is my JSX not compiling?" becomes "which plugin in this chain was supposed to touch it, and did it run before or after the one that broke it?" It makes plugin ordering (, see L07) concrete instead of theoretical, and it reveals virtual modules, the prefixed synthetic files, that are otherwise invisible because they never touch disk.

Power move. When you author or debug a plugin, keep inspect open and watch your own hook's before/after on a target module in real time. You stop reasoning about what your transform should emit and start reading what it does emit, which is where the bug always is.

Blind spot. It's a dev server instrument. It shows you the dev pipeline, not the production bundling and chunking decisions, for those you read the build output and a visualizer.

The build output and a bundle visualizer.

What it is. emits hashed chunks to and prints a summary of files and sizes. A visualizer plugin turns that summary into a treemap showing what modules landed in which chunk and how big each is.

How a staff engineer actually uses it. To interrogate two decisions the bundler makes silently: what got tree shaken and where the split points fell. A chunk that's mysteriously huge almost always means a dependency wasn't tree shakeable (a side effectful CJS module, or a barrel file that defeats dead code elimination) or that a you expected to create a split point got hoisted back into the main bundle because it's also imported statically somewhere. The visualizer's treemap answers "who dragged this in", you follow the module up its import parents until you find the offending static import.

Power move. Diff two builds. Capture the chunk map before and after a change (a dependency bump, a lazy loading refactor) and compare, regressions in bundle size are far easier to catch as a delta than as an absolute number nobody has a baseline for. This is the setup that makes bundle size a CI gate rather than a quarterly surprise.

Blind spot. The visualizer shows what ended up where, not why the browser waited. It can't tell you a chunk was on the critical path or that a preload was missing, that's a Lighthouse / web performance question (see./web performance/ index.md)., the dev/prod reality check.

What it is. A tiny static server that serves your actual output, so you experience the built app instead of the dev server app.

How a staff engineer actually uses it. As the first move in any "works in dev, breaks in prod" report, before touching the CDN or the deploy. Dev and build are different machines: dev serves raw ESM with no minification and no tree shaking; build minifies via Oxc, tree shakes, and rewrites asset URLs. Bugs that live only in that gap, a process.env that was never statically replaced, an asset referenced by a string path the bundler couldn't see, a dependency with side effects that got shaken away, reproduce under preview and vanish in dev. Reproducing locally under preview turns a scary prod only incident into an ordinary local bug.

Blind spot. preview is not your real hosting. It won't reproduce CDN header behavior, edge redirects, or a wrong base path interacting with your router, it isolates build vs dev, not your server vs their server.

Choosing under pressure, which tool first.
"My edit isn't showing up in the browser." Network tab first, read the actual bytes the failing module received and check for a fresh timestamp. If the bytes are stale, watch the WS frames to see whether Vite sent an update or a full reload. Only then go to inspect if the content is fresh but wrong.
"A module is transforming to the wrong thing." vite plugin inspect first, the ordered transform chain for that one module almost always names the culprit and its position. Fall back to only if inspect isn't installed.
"An import resolves to the wrong file / a dep won't load." on the smallest reproducing import. If it's a node modules dep specifically, suspect the pre bundle cache and try before anything else (see L03).
"Works in dev, breaks in production." first to reproduce locally, then a bundle visualizer to see whether tree shaking or chunk splitting changed what shipped (see L06). Do not open the CDN dashboard until preview has told you whether the bug is in the artifact or the delivery.

The through line: identify which of the two machines you're in (dev server or build) before you pick an instrument. Half of wasted Vite debugging is someone using a dev server tool to explain a build only bug, or vice versa.

Setup that pays rent.

The incident is not the time to add observability. Wire these up while things are calm.
Install vite plugin inspect in dev now, not during the fire. It has near zero cost in a dev only config and it is the difference between "I can see the transform chain" and "I'm guessing about plugin order" at exactly the moment guessing is most expensive.
Put a bundle size check in CI with a stored baseline. A visualizer or size report that runs on every build and fails the PR when a chunk crosses a threshold turns bundle bloat from an invisible drift into a reviewable diff. The baseline is the whole point, a size number with nothing to compare against is noise.
Pin your optimizeDeps.include for the deps you already know are CJS only or deeply nested. Doing this proactively prevents the mid session re optimize stall, because Vite pre bundles them at cold start instead of discovering them at request time. You're trading a known one time startup cost for the elimination of random pauses later.
Keep a preview step in your deploy pipeline (or at least your pre merge checklist). Serving the real artifact once before it reaches users catches the dev/prod gap class of bugs while they're still cheap.
Know your DEBUG namespaces before you need them. Write the three you'll actually reach for, somewhere in your project's debugging notes, so that during an incident you enable one namespace with intent instead of drowning in.
Commit a logLevel you can dial up. Leaving a comment in vite.config.ts next to the log configuration reminding future you how to raise verbosity means the moment a dev server behavior gets strange, you turn the log up in seconds rather than re learning the config.

See also./concepts.md, the ten rung concept ladder these tools operate on./debug.md, the staff level debugging playbook that puts these instruments to work./webpack/ index.md, the tool most Vite migrations are coming from./web performance/ index.md, where bundle analysis meets real load metrics./debugging/ index.md, the general debugging discipline underneath the domain specifics


Part 17. Dictionary.

Vite, Frontend Build Tool: Dictionary.

Exhaustive, alphabetically sorted glossary of every term of art in the Vite ecosystem. Verified against Vite 6/7/8 docs and the emerging Rolldown/Oxc toolchain as of June 2026. Where exact numbers would drift, behavior is described qualitatively, check the current official docs for precise defaults.

A.

apply (plugin option)
A plugin property that restricts when a plugin runs: (production build only), (dev server only), or a function for conditional logic. Without apply, a plugin runs in both modes.

assetsInlineLimit
A build config option (in bytes) controlling when small static assets get base64 inlined into the output JavaScript instead of emitted as separate files. Assets below the threshold are inlined to reduce round trips; assets at or above it become hashed file references. Ignored in library mode (all assets are always inlined there).

assetsInclude
A config option specifying additional file extensions or patterns that Vite should treat as static assets (returning a URL when imported). Useful for uncommon binary types not in Vite's built in asset list.

B.

base path
The base config option, the public URL root at which the app is served or deployed (e.g. or ). Vite rewrites all asset references and import paths to be relative to this base at build time.

build.cssCodeSplit
When true (default), CSS imported by async JS chunks is extracted into its own file and fetched alongside the chunk. Setting it to false collects all CSS into one file injected via the entry point.

build.lib
See library mode.

build.minify
Controls which minifier is used on production output. Historically accepted or; in Vite 8 with Rolldown the default minifier is Rolldown's built in Oxc powered minifier. false disables minification entirely.

build.rollupOptions
A passthrough of Rollup/Rolldown configuration merged into Vite's internal bundler config. Accepts input, output, external, plugins, manualChunks, and every other Rollup option. In Vite 8 this goes to Rolldown via a compatibility layer.

build.target
The JS/browser targets for the production bundle (e.g., ). Vite (via esbuild or Oxc) transpiles syntax to match; features not natively available in targets are polyfilled or lowered. Does not affect dev server transforms.

C.

chunk
A discrete output file produced by the bundler. Entry chunks correspond to your HTML entry points; dynamic chunks are created from dynamic imports; vendor chunks group shared dependencies (see manualChunks). Each chunk gets a content hash in its filename for cache busting.

CJS / CommonJS
The module format used by Node.js (require / module.exports). Browsers cannot execute CJS natively. During dependency pre bundling, Vite converts CJS packages to ESM so the browser can consume them. See also CommonJS interop.

code splitting
The practice of breaking the output into multiple chunks loaded on demand instead of one monolithic bundle. Vite splits automatically at every import call; additional splits can be forced via build.rollupOptions.output.manualChunks.

CommonJS interop
The translation layer between CJS packages and ES module consumers. During pre bundling, esbuild (Vite ≤7) or Oxc/Rolldown (Vite 8) rewrites CJS exports so named imports like work correctly even though lodash ships as CJS.

configResolved hook
A Vite only plugin hook called after the fully resolved config object is finalized. Plugins use it to read the final config state without being able to change it. Useful for storing config references or emitting warnings.

configurePreviewServer
A Vite plugin hook analogous to configureServer but for the preview server (the command). Lets plugins inject middleware or hooks into the static file serving layer used to preview production builds locally.

configureServer
A Vite plugin hook that receives the ViteDevServer instance. Used to attach custom middleware, tap into the file system watcher, access the WebSocket server, or extend the dev server's HTTP routing. Runs before Vite's own internal middleware.

create vite
The official scaffolding CLI. Prompts for a framework (React, Vue, Svelte, etc.) and variant (TypeScript or plain JS), then generates a starter project with a minimal vite.config and package.json. Equivalent to.

CSS Modules
A scoping mechanism where CSS class names are locally scoped to the importing component. In Vite, any file ending in (or, etc.) is treated as a CSS Module. Importing it returns a JS object mapping original class names to hashed, unique class names. Configurable via css.modules.

D.

define replacement
The define config option performs static string replacement of global identifiers at build time. Keys are bare identifiers (e.g. APP VERSION ); values are JSON serializable strings that get substituted verbatim. Unlike import.meta.env, define replacements also apply to dependencies.

dependency pre bundling
A one time startup step where Vite bundles bare specifier imports from node modules into single ESM files, cached in. This serves two purposes: (1) converting CJS/UMD packages to ESM, and (2) collapsing packages with many internal modules (like ) into one file to avoid request waterfall problems. The output is served with strong HTTP caching.

dev server
The development HTTP server started by vite (or ). It serves files via native ESM with on demand transform, no bundle step runs before the browser can load the first module. It provides HMR, dependency pre bundling, and middleware extensibility. Under the hood it is a Node.js HTTP server (using Connect).

dynamic import
A standard JavaScript expression  that loads a module asynchronously at runtime. Vite treats every dynamic import as a code splitting boundary, emitting a separate chunk for the imported subtree. The returned value is a Promise resolving to the module namespace object.

E.

enforce (plugin option)
A plugin property, or, that shifts its position in the plugin execution order relative to Vite's core plugins. plugins run before Vite's built in transform; plugins run after. Without enforce, a plugin slots in the middle (after, before ).

Environment API
A first class API introduced in Vite 6 that formalises the concept of isolated execution environments (e.g. client, ssr, edge). Each environment has its own module graph, plugin pipeline, and runner. Framework authors use it to provide dev experiences that closely mirror production topology, for example, running the server render in a separate worker from the browser preview. Most single SPA users never interact with it directly.

esbuild
A Go based JS/TS bundler and minifier used by Vite ≤7 for: (1) dependency pre bundling, and (2) transpiling TypeScript and JSX in the dev server. In Vite 8, esbuild is replaced by Oxc (for transforms) and Rolldown (for bundling). esbuild options can still be passed via the esbuild config key to control JSX, target, and other transform settings in Vite 7 and below.

ES modules (ESM)
The standardised JavaScript module system (import / export). Browsers natively execute ESM over HTTP without a bundler. Vite's dev server exploits this: it serves each source file as its own ESM response, transforming only what the browser requests.

externalized peer deps
Dependencies declared as external in rollupOptions (or Vite's internals for SSR) are not bundled, they are left as bare import statements in the output, expecting the host environment to supply them. In library mode you typically externalize react, vue, etc. so consumers don't get a second copy.

F.

Fast Refresh
The React specific HMR strategy implemented by (using ). Unlike plain module replacement, Fast Refresh preserves component local state across edits, it re renders only the changed component subtree without unmounting. It requires components to be in isolated modules (hooks/components not mixed with non React exports).

G.

glob import, see import.meta.glob.

H.

handleHotUpdate / hotUpdate
Plugin hooks for intercepting HMR file change events. handleHotUpdate (Vite ≤5 name) receives a HmrContext with the changed file, the affected modules, the server, and a timestamp. Returning a filtered module array overrides which modules get hot updated. In Vite 6+ the preferred name is hotUpdate, which additionally receives environment context. Used for custom HMR logic such as invalidating a cache or sending custom WebSocket events.

HMR (Hot Module Replacement)
A dev server feature that updates only the changed module (and its dependents) in the browser without a full page reload. Vite's HMR is near instant because it sends a small WebSocket message pointing the browser to the changed file; the browser re imports just that module. Component state can be preserved if the module opts in via import.meta.hot.accept.

hot accept, see import.meta.hot.accept.

hot dispose, see import.meta.hot.dispose.

I.

import.meta.env
A special object injected by Vite at build time containing environment variables. Always includes MODE (the current mode string), BASE URL (the resolved base path), DEV (boolean), and PROD (boolean). User defined variables with a VITE prefix from files are also exposed here. Accessing non VITE prefixed variables returns undefined in the browser bundle for security.

import.meta.glob
A Vite specific static analysis function for bulk importing many modules matching a glob pattern. Example: returns an object of lazy dynamic imports keyed by path. Pass for synchronous import of all matches. Supports query options like.

import.meta.hot
The HMR client API object injected by Vite into every module during development. It provides accept, dispose, prune, invalidate, data, and event listener methods. In production builds, dead code elimination strips all import.meta.hot branches away (they evaluate to undefined).

import.meta.hot.accept
Registers a callback to be called when the module (or a listed dependency) is hot updated. Called with zero args: the module accepts its own updates. Called with a dependency path and callback: the module reacts to changes in that dep without reloading itself. Multiple deps can be listed as an array.

import.meta.hot.data
A plain object that persists across HMR updates of the same module. Plugins and modules write values onto it in dispose callbacks; the next version of the module reads them back on load. Useful for preserving WebSocket connections, timers, or accumulated state across hot swaps. Re assigning data itself is not supported, mutate its properties instead.

import.meta.hot.dispose
Registers a cleanup callback invoked just before the current module version is replaced. Receives the data object so state can be passed forward. Use it to tear down subscriptions, cancel timers, or remove DOM nodes created by the outgoing module.

import.meta.url
A standard ESM meta property holding the fully resolved URL of the current module. Vite passes it through unchanged in dev (the browser resolves it natively) and rewrites it during production builds to the correct hashed asset URL. Commonly used to construct asset URLs.

L.

library mode
A build.lib configuration that makes Vite build a distributable library instead of a web app. You supply an entry point, a global name (for UMD), and output formats. Vite skips HTML processing and emits only JS (and CSS) files. Peer dependencies should be externalized via rollupOptions.external.

load hook
A Rollup/Vite plugin hook called after resolveId to supply module source code programmatically. Return a string (or ) to provide the module; return null to let the next plugin handle it. Essential for virtual modules.

loadEnv
A Vite helper function  that reads files for a given mode and directory. Used inside vite.config when you need env variables during config resolution itself (before import.meta.env exists). Returns a plain object of variable names to string values.

M.

manualChunks
A build.rollupOptions.output.manualChunks option controlling which modules land in which output chunk. Accepts an object mapping chunk names to arrays of module IDs, or a function. Typical use: grouping all node modules into a vendor chunk for long term caching.

middleware mode
A server.middlewareMode config option that starts Vite's dev server without binding to its own HTTP port. Instead, Vite exports vite.middlewares, a Connect compatible middleware stack, for you to mount inside an existing Express/Fastify/Koa server. Essential for SSR setups where the app's own server handles routing.

mode
A string label (, or any custom value) passed via flag or config. Controls which files load (, etc.), the value of import.meta.env.MODE, and whether import.meta.env.DEV / PROD are true. The dev server defaults to; defaults to.

ModuleRunner
An API introduced in Vite 6 (replacing server.ssrLoadModule) for executing modules in a potentially separate process or runtime. A ModuleRunner processes code through Vite's plugin pipeline and evaluates it in its target environment. is the new idiomatic way to server side render a module.

module graph
Vite's in memory map of all modules the dev server has transformed, their inter dependencies, and their HMR boundaries. When a file changes, Vite walks the module graph to find all affected modules and determine the minimal HMR update payload. Accessible in plugins via server.moduleGraph.

modulepreload
An HTML feature  that instructs browsers to fetch and parse JS modules before they are imported, eliminating latency for known dependencies. Vite automatically injects modulepreload link tags for entry chunks and their statically known imports at build time. Controlled via build.modulePreload.

N.

native ESM
ES modules loaded directly by the browser over HTTP without bundling. Vite's dev server exploits native ESM: each source file is an independent HTTP response; the browser drives module discovery by following import statements. No bundle graph is constructed during development, only requested files are transformed.

node modules/.vite
The on disk cache directory for dependency pre bundling output. Contains esbuild optimized (Vite ≤7) or Rolldown optimized (Vite 8) ESM builds of all pre bundled packages, plus a metadata JSON tracking which deps were bundled and with what options. Served with strong HTTP cache headers. Delete it (or run ) to force re bundling.

O.

on demand transform
Vite's dev server strategy of transforming each file only when the browser first requests it, not upfront. TypeScript is compiled, JSX is transformed, and CSS is processed only for modules the browser imports. This makes cold start and file change response times nearly constant regardless of project size.

optimizeDeps
The config namespace governing dependency pre bundling behaviour. Key options: include (force add deps to bundling even if not auto detected), exclude (skip bundling a dep), force (invalidate cache on startup), and entries (override where Vite scans for imports). Useful when a dependency is generated by a plugin transform and not discoverable by static scan.

output formats
The JS module format(s) emitted by a build. In library mode, common choices are (ESM, /), (CommonJS, ), and (Universal Module Definition, works in browsers via global or AMD). is available for standalone browser scripts. Default library formats are for a single entry, or for multiple entries. Regular app builds always emit chunks.

Oxc
A Rust based JavaScript/TypeScript toolchain (parser, resolver, transformer, linter, minifier) developed by VoidZero. In Vite 8, Oxc replaces esbuild for source transforms in the dev server and for minification in production builds. It is significantly faster than esbuild and shares the same team and governance as Rolldown.

P.

plugin API
Vite's extension interface, which is a superset of Rollup's plugin API. A Vite plugin is a plain object (or a factory function returning one) with a name property and optional hook functions. Vite plugins run in both dev and build unless restricted by apply. Universal Rollup hooks work in both contexts; Vite specific hooks (like configureServer, transformIndexHtml) only fire in the appropriate context.

PostCSS
A CSS post processing tool driven by plugins (autoprefixer, nesting, custom media, etc.). Vite automatically picks up any postcss.config.js (or postcss.config.cjs, or a postcss key in package.json) in the project root and runs PostCSS on every CSS file it processes. No additional Vite config is required for basic PostCSS integration.

preview server
The server started by. It statically serves the folder produced by, giving an accurate local preview of the production bundle without a full deployment. Not intended for production use. Configurable via config options; extensible via the configurePreviewServer plugin hook.

production build
The output of. Vite uses Rollup (Vite ≤7) or Rolldown (Vite 8) to bundle all application code into optimised, tree shaken, minified, code split output files in the directory. Unlike the dev server, the production build is a true bundle with full static analysis.

publicDir
A directory (default ) whose contents are copied verbatim into the root at build time, without hashing or transformation. Files here are served at the root URL path during development. Use it for files that must keep exact names (e.g. robots.txt, favicon.ico).

Q.

query suffix
URL query parameters appended to an import path to request a non default representation of an asset, returns the file contents as a plain string., returns the resolved public URL of the asset (useful for files outside the normal asset pipeline)., imports the file as a Web Worker constructor; does the same for SharedWorker., forces a small asset to be base64 inlined regardless of assetsInlineLimit., prevents inlining even if the asset is below the limit.

Example.

R.

request waterfall
The performance problem that occurs when a browser must fetch module A, discover it imports B, fetch B, discover it imports C, and so on, each round trip sequential. Vite mitigates this in dev with dependency pre bundling (collapsing many small dep files into one) and in production by injecting modulepreload hints so the browser fetches the entire import graph in parallel.

resolve.alias
A config option mapping import path prefixes to actual filesystem paths. Example: makes resolve to. Aliases apply in JS imports, CSS, and HTML src attributes. Vite also accepts the Rollup resolve.alias array format for pattern based aliases.

resolveId hook
A Rollup/Vite plugin hook that intercepts module resolution. Given an import specifier and its importer, return a resolved string ID (or null to defer). Essential for virtual modules (returning an id that no real file matches) and for remapping imports to alternative paths.

rolldown vite
A transitional npm package that runs Vite 7's feature set but with Rolldown as the underlying bundler instead of Rollup/esbuild. Intended as an intermediate migration step: swap vite for in package.json to test Rolldown compatibility before upgrading to Vite 8. Rolldown reached Release Candidate status in January 2026.

Rolldown
A Rust based JavaScript bundler developed by VoidZero, designed as a drop in replacement for Rollup with a compatible plugin API. Uses Oxc internally for parsing, transformation, and minification. Rolldown is reported to be substantially faster than Rollup for large projects. Vite 8 ships with Rolldown as the default bundler for both dev (pre bundling) and production builds, replacing the previous esbuild + Rollup split.

rollupOptions compatibility layer
In Vite 8 / rolldown vite, build.rollupOptions is still accepted and its options are translated into the equivalent Rolldown configuration. Most Rollup plugin APIs work without changes through a compatibility shim; advanced plugin features using internal Rollup context APIs may require updates. The goal is near complete Rollup plugin compatibility.

Rollup
A JavaScript bundler that Vite ≤7 uses for production builds. Known for excellent tree shaking and a clean plugin API. Vite's plugin system extends Rollup's, so most Rollup plugins work in Vite. In Vite 8, Rolldown replaces Rollup, but the plugin API remains compatible.

S.

SSR (Server Side Rendering)
A mode where Vite transforms and executes your application code in Node.js (or another server runtime) to render HTML, instead of (or in addition to) shipping it to a browser. Vite has dedicated SSR support: the dev server can load SSR modules on demand, and the production build can emit SSR targeted bundles alongside the client bundle.

ssr.noExternal
An SSR config option listing packages that should be bundled into the SSR build rather than require'd from node modules at runtime. Useful for packages that ship only ESM (which Node.js CJS require cannot load) or that contain Vite specific syntax that needs transformation.

ssrLoadModule
The legacy Vite API  for importing a module through the SSR plugin pipeline during development. Deprecated in Vite 6 in favour of ModuleRunner /. Still works in Vite 6/7 for backward compatibility but will eventually be removed.

T.

transform hook
A Rollup/Vite plugin hook that receives module source code and returns transformed code (and optionally a source map). The return value is chained: each plugin's output becomes the next plugin's input. In Vite's dev server, transforms run lazily on the first browser request for a module.

transformIndexHtml
A Vite specific plugin hook for modifying the HTML entry point(s). Receives the HTML string and can return a modified string or an array of descriptor objects that inject, or other tags at specific positions (e.g., body). Runs in both dev and build. Example use: injecting a Content Security Policy meta tag.

tree shaking
Dead code elimination performed by the bundler at build time. The bundler traces which exports are actually imported across the module graph and drops unused exports. Vite's production build (via Rollup or Rolldown) applies tree shaking automatically. Requires ES module syntax, CJS packages cannot be tree shaken at the consumer level.

U.

universal hooks
Plugin hooks that behave identically in both the Vite dev server and the Rollup/Rolldown production build. These are standard Rollup hooks: resolveId, load, transform, buildStart, buildEnd, moduleParsed, renderChunk, generateBundle, etc. Contrast with Vite specific hooks (configureServer, transformIndexHtml) that only fire in the appropriate context.

V.

virtual module
A module that exists only in a plugin's logic, it has no corresponding file on disk. Convention: name it with a prefix (e.g. ), then in the plugin prefix the resolved id with (the null byte) to prevent other plugins from trying to resolve it as a real file. Example: a plugin that exposes the current git commit hash as.

vite.config
The project's Vite configuration file. Vite auto discovers vite.config.js, vite.config.ts, vite.config.mjs, or vite.config.cjs in the project root. Export a config object, a defineConfig wrapped object, or an async factory function. Receives command ( or ) and mode as arguments when exported as a function.

VITE prefix
The required prefix for environment variable names defined in files to be exposed to client side code via import.meta.env. Variables without this prefix are loaded by Vite internally but are intentionally not forwarded to the browser bundle, preventing accidental secret leakage. Example: becomes import.meta.env.VITE API URL.

Vite
A frontend build tool and dev server created by Evan You (creator of Vue.js). In development, it serves source files as native ESM with on demand transform for near instant startup and sub millisecond HMR. For production, it bundles with Rollup (Vite ≤7) or Rolldown (Vite 8) for optimised, tree shaken output. The name means "fast" in French.

W.

webpack migration
The process of moving a webpack based project to Vite. Common pain points: webpack specific syntax (require.context, process.env injections, loader syntax in imports) does not exist in Vite. require.context is replaced by import.meta.glob. process.env.NODE ENV is typically handled via define or import.meta.env.MODE. Most webpack loaders have equivalent Vite plugins. Aliases defined in webpackConfig.resolve.alias move to resolve.alias.

/, see query suffix.

X / Y / Z.

(No established Vite terms of art begin with X, Y, or Z as of Vite 8.)

Sources: Vite 6.0 release announcement Vite 8 Beta: The Rolldown powered Vite Environment API docs HMR API docs Plugin API docs Dependency Pre Bundling docs Static Asset Handling docs SSR docs Build docs VoidZero January 2026 recap
