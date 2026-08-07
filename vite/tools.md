---
title: "Vite — Frontend Build Tool: TOOLS"
tags: [vite, frontend, build-tools, tooling, staff]
---

# Vite — Tools

> The staff engineer's instrument panel for a Vite codebase: what to look at, what each instrument actually tells you, and what to wire up before the build breaks at 2am.

Vite is two machines wearing one CLI — an on-demand ESM dev server and a Rolldown/Oxc production bundler (see [concepts](./concepts.md)). Almost every "Vite is broken" report is really a question about one of those two machines: *what did the transform pipeline do to this module?* or *what did the bundler decide to put in which chunk?* Good tooling here is mostly about making those two invisible decisions visible. The tutorials teach you `npm run dev` and the browser Network tab and stop. This page is about the instruments a staff engineer reaches for once the obvious ones have shrugged.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Browser DevTools — Network + `type=module` | "Is the browser even loading this module, and as what?" | First 30 seconds of any dev-server oddity: blank page, stale code, MIME errors |
| Browser DevTools — WS frames | "Is HMR actually delivering updates, and which ones?" | Edits not showing up, full reloads where you expected a hot swap |
| Dev-server terminal log + `logLevel` | "What did Vite decide to pre-bundle / re-optimize / reload?" | Cold-start slowness, surprise re-optimize, mysterious full reloads |
| `DEBUG=vite:*` namespaces | "*Why* did resolve/transform/hmr/deps do that?" | When the terminal log is too quiet and you need the internal trace |
| vite-plugin-inspect | "What is the exact input→output of every plugin for this module?" | Any transform mystery: wrong output, plugin ordering, virtual modules |
| The `dist/` output + build report | "What did the bundler actually emit, and how big?" | Every production build; bundle bloat; wrong chunk boundaries |
| A bundle visualizer (treemap of the build) | "What is *inside* each chunk and who dragged it in?" | Chunk larger than expected; a dep you thought you excluded |
| `vite preview` | "Does the built artifact behave like dev did?" | Any dev-works/prod-breaks split before you blame the CDN |
| `--force` (drop the deps cache) | "Is this a stale pre-bundle cache?" | Weird dep resolution after a lockfile or version change |
| CPU profile of startup (`--profile`) | "What is eating my cold-start / which plugin is slow?" | Startup regressed from fast to sluggish |

---

## Core tools, deeply

### Browser DevTools — the Network tab in ESM mode

**What it is.** In dev, Vite doesn't bundle — it serves your source files individually over HTTP as native ES modules. The Network tab is therefore not a peripheral view of your app; it *is* the module graph, rendered live. Every `.ts`, `.vue`, `.jsx`, every `?url` and `?worker` import, every pre-bundled dep from `node_modules/.vite` shows up as its own request.

**How a staff engineer actually uses it.** Not to confirm "the page loaded" — to answer *identity and freshness* questions. When a change isn't showing up, you open the failing module's request and read the actual bytes the browser received, because the number-one dev-server illusion is that your editor and the browser disagree about what a file contains. You check the request URL's query suffix (`?t=...` timestamps mean HMR re-fetched it; a missing suffix means the browser served from memory cache). You confirm a dependency came from `.vite/deps` (pre-bundled) rather than being loaded raw (a waterfall of hundreds of tiny requests is the visible symptom of a dep that escaped `optimizeDeps`).

**Power move.** Filter Network to `WS`, click the HMR socket, and watch the frames. Vite narrates every hot update as a JSON message — `update` with a list of module paths, or `full-reload` with a reason. When someone says "HMR is flaky," the WS frame stream tells you in seconds whether Vite *sent* the update (your client accept logic is the bug) or *decided on a full reload* (a boundary problem — see [L08](./lessons/L08-mastering-hmr-and-the-hot-update-pipeline.md)).

**Blind spot.** The Network tab shows you the *output* of the transform pipeline, never the *why*. It shows that a module arrived mangled; it can't tell you which of your seven plugins mangled it. For that you need inspect or `DEBUG`.

### The dev-server terminal log (and `logLevel` / `customLogger`)

**What it is.** The unglamorous scrolling text where Vite reports startup, the pre-bundle/optimize step, HMR events, and errors. Most people alt-tab past it.

**How a staff engineer actually uses it.** As the pre-bundling seismograph. The optimize step (Rolldown/Oxc converting CJS deps to ESM and collapsing many-file packages) is the single most common source of "why did my server just stall for two seconds mid-session?" — it re-runs when Vite discovers a new dependency at runtime. The terminal is where that re-optimize is announced, and where the *reason* for a full page reload is printed. When reloads feel random, you stop guessing and read the log: it will name the file that triggered it.

**Power move.** Turn the verbosity up deliberately. Raising `logLevel` (or dropping in a `customLogger`) surfaces the optimize decisions and HMR reasoning you normally suppress; do this the moment a dev-server behavior gets weird rather than staring at a quiet default log and inferring.

**Blind spot.** The terminal aggregates. It'll tell you a re-optimize happened but not the precise resolve chain that pulled the new dep in — that's a `DEBUG=vite:deps` / `vite:resolve` question.

### `DEBUG=vite:*` — the internal trace

**What it is.** Vite is instrumented with the `debug` library under namespaces like `vite:resolve`, `vite:load`, `vite:transform`, `vite:hmr`, `vite:deps`, and `vite:cache`. Setting the `DEBUG` environment variable to a namespace (or `vite:*` for all) turns that instrumentation on.

**How a staff engineer actually uses it.** Surgically, one namespace at a time. `vite:*` is a firehose; the skill is picking the namespace that matches your hypothesis. Import resolving to the wrong file? `DEBUG=vite:resolve` prints every id-resolution decision so you can see exactly which alias, condition, or `node_modules` hop won. Deps cache misbehaving? `vite:deps`. HMR doing something surprising? `vite:hmr`. You form a hypothesis first, then enable the one namespace that would confirm or kill it.

**Power move.** Combine a resolve trace with a single reproducing import. Create the smallest file that triggers the bad resolution, run with only `DEBUG=vite:resolve`, and read the decision line for that exact specifier — you get the ground-truth resolution instead of arguing with your mental model of Node resolution rules.

**Blind spot.** It's a log of Vite's *own* internals. It will not show you what a third-party plugin did inside its `transform` hook — plugins are opaque to the core trace. That gap is exactly what inspect fills.

### vite-plugin-inspect

**What it is.** A dev-only plugin (by antfu) that records the input and output of every plugin hook for every module and exposes them at a local inspector UI served alongside your app. It is the single most important non-obvious tool in the Vite ecosystem.

**How a staff engineer actually uses it.** As an X-ray of the transform pipeline. You pick a module and see the *ordered chain* of transforms applied to it — the raw source, then each plugin's output diff, in the order they actually ran. This collapses an entire class of investigations. "Why is my JSX not compiling?" becomes "which plugin in this chain was supposed to touch it, and did it run before or after the one that broke it?" It makes plugin *ordering* (`enforce: 'pre' | 'post'`, see [L07](./lessons/L07-the-plugin-api-and-lifecycle.md)) concrete instead of theoretical, and it reveals virtual modules — the `\0`-prefixed synthetic files — that are otherwise invisible because they never touch disk.

**Power move.** When you author or debug a plugin, keep inspect open and watch your own hook's before/after on a target module in real time. You stop reasoning about what your `transform` *should* emit and start reading what it *does* emit, which is where the bug always is.

**Blind spot.** It's a dev-server instrument. It shows you the dev pipeline, not the production bundling and chunking decisions — for those you read the build output and a visualizer.

### The build output and a bundle visualizer

**What it is.** `npm run build` emits hashed chunks to `dist/` and prints a summary of files and sizes. A visualizer plugin turns that summary into a treemap showing what modules landed in which chunk and how big each is.

**How a staff engineer actually uses it.** To interrogate two decisions the bundler makes silently: *what got tree-shaken* and *where the split points fell*. A chunk that's mysteriously huge almost always means a dependency wasn't tree-shakeable (a side-effectful CJS module, or a barrel file that defeats dead-code elimination) or that a `dynamic import()` you expected to create a split point got hoisted back into the main bundle because it's also imported statically somewhere. The visualizer's treemap answers "who dragged this in" — you follow the module up its import parents until you find the offending static import.

**Power move.** Diff two builds. Capture the chunk map before and after a change (a dependency bump, a lazy-loading refactor) and compare — regressions in bundle size are far easier to catch as a delta than as an absolute number nobody has a baseline for. This is the setup that makes bundle-size a CI gate rather than a quarterly surprise.

**Blind spot.** The visualizer shows *what* ended up where, not *why the browser waited*. It can't tell you a chunk was on the critical path or that a preload was missing — that's a Lighthouse / web-performance question (see [../web-performance/_index.md](../web-performance/_index.md)).

### `vite preview` — the dev/prod reality check

**What it is.** A tiny static server that serves your actual `dist/` output, so you experience the built app instead of the dev-server app.

**How a staff engineer actually uses it.** As the first move in any "works in dev, breaks in prod" report, *before* touching the CDN or the deploy. Dev and build are different machines: dev serves raw ESM with no minification and no tree-shaking; build minifies via Oxc, tree-shakes, and rewrites asset URLs. Bugs that live only in that gap — a `process.env` that was never statically replaced, an asset referenced by a string path the bundler couldn't see, a dependency with side effects that got shaken away — reproduce under `preview` and vanish in `dev`. Reproducing locally under preview turns a scary prod-only incident into an ordinary local bug.

**Blind spot.** `preview` is not your real hosting. It won't reproduce CDN header behavior, edge redirects, or a wrong `base` path interacting with your router — it isolates *build-vs-dev*, not *your-server-vs-their-server*.

---

## Choosing under pressure — which tool first

- **"My edit isn't showing up in the browser."** Network tab first — read the actual bytes the failing module received and check for a fresh `?t=` timestamp. If the bytes are stale, watch the WS frames to see whether Vite sent an update or a full-reload. Only then go to inspect if the content is fresh but *wrong*.
- **"A module is transforming to the wrong thing."** vite-plugin-inspect first — the ordered transform chain for that one module almost always names the culprit and its position. Fall back to `DEBUG=vite:transform` only if inspect isn't installed.
- **"An import resolves to the wrong file / a dep won't load."** `DEBUG=vite:resolve` on the smallest reproducing import. If it's a `node_modules` dep specifically, suspect the pre-bundle cache and try `--force` before anything else (see [L03](./lessons/L03-dependency-pre-bundling-and-the-cache.md)).
- **"Works in dev, breaks in production."** `vite preview` first to reproduce locally, then a bundle visualizer to see whether tree-shaking or chunk-splitting changed what shipped (see [L06](./lessons/L06-the-production-build-and-code-splitting.md)). Do not open the CDN dashboard until preview has told you whether the bug is in the artifact or the delivery.

The through-line: **identify which of the two machines you're in (dev server or build) before you pick an instrument.** Half of wasted Vite debugging is someone using a dev-server tool to explain a build-only bug, or vice versa.

---

## Setup that pays rent

The incident is not the time to add observability. Wire these up while things are calm.

- **Install vite-plugin-inspect in dev now, not during the fire.** It has near-zero cost in a dev-only config and it is the difference between "I can see the transform chain" and "I'm guessing about plugin order" at exactly the moment guessing is most expensive.
- **Put a bundle-size check in CI with a stored baseline.** A visualizer or size report that runs on every build and fails the PR when a chunk crosses a threshold turns bundle bloat from an invisible drift into a reviewable diff. The baseline is the whole point — a size number with nothing to compare against is noise.
- **Pin your `optimizeDeps.include` for the deps you already know are CJS-only or deeply nested.** Doing this proactively prevents the mid-session re-optimize stall, because Vite pre-bundles them at cold start instead of discovering them at request time. You're trading a known one-time startup cost for the elimination of random pauses later.
- **Keep a `preview` step in your deploy pipeline (or at least your pre-merge checklist).** Serving the real artifact once before it reaches users catches the dev/prod-gap class of bugs while they're still cheap.
- **Know your `DEBUG` namespaces before you need them.** Write the three you'll actually reach for — `vite:resolve`, `vite:deps`, `vite:hmr` — somewhere in your project's debugging notes, so that during an incident you enable one namespace with intent instead of drowning in `vite:*`.
- **Commit a `logLevel` you can dial up.** Leaving a comment in `vite.config.ts` next to the log configuration reminding future-you how to raise verbosity means the moment a dev-server behavior gets strange, you turn the log up in seconds rather than re-learning the config.

---

## See also

- [./concepts.md](./concepts.md) — the ten-rung concept ladder these tools operate on
- [./debug.md](./debug.md) — the staff-level debugging playbook that puts these instruments to work
- [../webpack/_index.md](../webpack/_index.md) — the tool most Vite migrations are coming from
- [../web-performance/_index.md](../web-performance/_index.md) — where bundle analysis meets real load metrics
- [../debugging/_index.md](../debugging/_index.md) — the general debugging discipline underneath the domain specifics
