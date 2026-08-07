# Webpack: Tools

> The staff engineer's instrument panel — the small set of instruments that turn "the build feels slow / the bundle feels fat / it broke in prod" into a number you can point at.

A webpack build is a black box that swallows a few hundred files and emits a `dist/`. The whole game of operating one at scale is refusing to reason about that box by intuition. Every claim you make about it — "this dependency is huge," "this loader is the bottleneck," "only that chunk changed" — should come from an instrument, not a hunch. The tools below are how you make webpack *observable*. Learn what each one can and, just as important, *cannot* tell you.

If you have not yet internalized the concepts these tools measure, read the [concepts ladder](./concepts.md) first — the instruments assume you know what a chunk, a module ID, and a contenthash are.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **webpack-bundle-analyzer** | "What is *in* my bundles, and which modules dominate the bytes?" | Bundle too big; hunting duplicate deps; deciding what to split |
| **Stats output (`--json` / `--profile`)** | "What did webpack actually do — every module, chunk, size, and reason?" | The ground-truth data behind every other question; diffs, CI budgets |
| **speed-measure-webpack-plugin** | "*Where does my build time go* — which loaders and plugins are slow?" | Build takes minutes; deciding what to cache or narrow |
| **DevTools Network + Coverage** | "What actually loads in the browser, when, and how much is unused?" | Verifying code-splitting works; measuring real-world payload |
| **Source maps (`devtool`)** | "This minified stack trace / breakpoint — where is it in *my* source?" | Debugging bundled or minified code; wiring prod errors to Sentry |
| **Build logging (ProgressPlugin, `stats`, `infrastructureLogging`)** | "What is webpack doing *right now*, and why did it decide that?" | Hangs, silent failures, resolution mysteries, cache behavior |
| **`performance.hints` budgets** | "Did this change blow past our size budget?" | Standing CI guardrail against slow bloat creep |

---

## Core tools, deeply

### webpack-bundle-analyzer — the treemap that ends arguments

**What it is.** A plugin (and CLI) that renders your output as an interactive treemap: every chunk is a region, every module inside it a nested rectangle sized by bytes. It also distinguishes *stat* size (raw), *parsed* size (after minification), and *gzipped* size — which matters, because what the user downloads is the gzipped number, not the raw one.

**How a staff engineer actually uses it.** The tutorial move is "open it and look at the big rectangles." The staff move is *comparative*: you generate the treemap on `main` and again on your branch, and you look for **regions that appeared, doubled, or duplicated**. The three things you are really hunting are (1) a dependency that shipped twice because two versions resolved (two Reacts, two lodashes), (2) a "small" import that dragged a whole library in because it wasn't tree-shakeable (the classic `import { debounce } from 'lodash'` pulling all of lodash), and (3) a heavyweight you forgot was there (moment.js with every locale, an icon set imported whole). The analyzer turns "the bundle feels big" into "these 340KB are one duplicated copy of `date-fns`" — a sentence you can act on.

**One power move.** Run it against a `stats.json` you captured earlier (analyzer mode `static`/from-stats) instead of only during a live build. Now you can archive a stats file per release and diff *last month's* bundle against today's — regression archaeology without a time machine.

**Blind spot.** It shows you *size*, never *cost*. A 200KB rectangle that is fetched lazily on a route 1% of users visit is cheaper than a 40KB rectangle in your entry chunk that every user parses on first paint. The treemap cannot see *when* or *how often* a chunk loads — for that you need the Network panel. It also flattens time: it says nothing about *build* time, only *output* size.

### Stats output — the ground truth webpack already knows

**What it is.** Webpack knows everything about its own build — every module, its size, which chunk it landed in, and *why* it was included (the import chain that reached it). `webpack --json > stats.json` dumps that whole graph as machine-readable data; `--profile` adds per-module build timing. Nearly every other tool in this list is just a nicer face on this data.

**How a staff engineer actually uses it.** Two ways. First, as the **diffable source of truth**: capture `stats.json` before and after a change and diff the `assets` sizes and the `outputPath` filenames — this is how you *prove* (not assert) that only the chunk you touched changed its hash, the exact verification the [caching lesson](./lessons/L08-caching-hashing-long-term.md) demands. Second, to answer *"why on earth is this module in my bundle?"* — the stats carry each module's reason chain, so you can trace an unexpected 90KB library back through the barrel file that re-exported it. Tune the `stats` config preset (`minimal`, `normal`, `detailed`, `errors-only`) so CI logs show what you need without drowning in noise.

**One power move.** Wire a checked-in npm script that emits `stats.json` on demand and commit a tiny node script that diffs two of them into a human-readable "these assets grew, these shrank" table. Run it in CI on every PR. Bloat now shows up in review as a number, before it ships.

**Blind spot.** Stats describe the *build's* view of the world — bytes and graph structure. They say nothing about runtime behavior: whether a chunk is ever fetched, how long parse/execute takes on a real device, or whether the user felt the difference. Big in stats ≠ slow for the user.

### speed-measure-webpack-plugin — where the wall-clock goes

**What it is.** A plugin that wraps your loaders and plugins and prints a timing breakdown after each build: total time, and time attributed to each loader and each plugin. It answers the *build-speed* question that the analyzer and stats sizes cannot.

**How a staff engineer actually uses it.** When a build is slow, the untrained reaction is "webpack is slow" or "add more caching." The staff move is to *measure first*, because build time is almost never evenly spread — it's one or two culprits. The usual findings: a transpile loader (`babel-loader`, `ts-loader`) running over `node_modules` because an `exclude` is missing or wrong; a source-map setting far heavier than development needs; or type-checking happening inline on the critical path when it could run in parallel. You measure, find the fat loader, narrow its `test`/`include`/`exclude` or move the expensive work off the hot path, then measure again. Never optimize a build you haven't timed.

**One power move.** Gate it behind an env var (e.g. only when `MEASURE=true`) so it never runs in normal builds — SMP adds overhead and can interfere with some plugins, so you want it as an *on-demand probe*, not a permanent fixture.

**Blind spot.** It measures *cold* work poorly once the filesystem cache is warm — a cached rebuild skips modules entirely, so SMP's numbers on a warm build don't reflect a cold CI build. Measure the scenario you actually care about (cold CI vs. warm local), and know which one SMP is showing you. It also can't attribute time inside a single monolithic loader's internals — it stops at the loader boundary.

### DevTools Network + Coverage — the only tool that sees the user

**What it is.** Not a webpack tool at all — the browser's own instruments. The **Network** panel shows every chunk request: when it fired, its size over the wire, whether it was cache-hit. The **Coverage** tab records how much of each loaded file's code actually *executed* versus shipped-but-unused.

**How a staff engineer actually uses it.** This is where you *verify the build's promises against reality*. The [code-splitting lesson](./lessons/L06-code-splitting-dynamic-imports.md) claims a heavy route loads lazily — you confirm it by watching the Network panel and seeing that chunk *not* appear until you navigate. The [caching lesson](./lessons/L08-caching-hashing-long-term.md) claims vendor chunks stay cached — you confirm it by reloading and seeing `304`/`from disk cache` on the vendor request. Coverage is your dead-weight detector: high unused percentage on an eagerly-loaded chunk is a splitting opportunity the analyzer's size view alone would never surface.

**One power move.** Use Network throttling (Slow 3G) plus the "disable cache" toggle to experience the *first* visit on a mid-tier connection — the exact scenario your fast laptop hides. Most "the app feels fine" bundle problems only become visible here.

**Blind spot.** It sees only what this particular session loaded on this device. It cannot tell you what's *in* a chunk (that's the analyzer) or *why* webpack built it that way (that's stats). It's the outer verification loop, not the diagnosis.

### Source maps (`devtool`) — the translator between shipped and source

**What it is.** A source map is a sidecar (or inlined) file that maps positions in the emitted bundle back to your original source. The `devtool` option selects *which kind* — a spectrum from fast-but-approximate (`eval`-family) to slow-but-faithful (`source-map`, a separate `.map` file with full fidelity). Names and exact tradeoffs shift between webpack majors, so confirm the current option list in the docs rather than trusting memory.

**How a staff engineer actually uses it.** Two different jobs with two different settings. In **development** you want fast rebuilds and good-enough mapping, so you pick a cheap `eval`-based variant and accept that line mapping is approximate. In **production** you almost never ship maps to the public; instead you emit *hidden* maps — full-fidelity `.map` files that are *not* referenced by a comment in the bundle — and upload them to your error tracker (see the [Sentry guide](../sentry/_index.md)) so a minified prod stack trace de-minifies in your dashboard without exposing source to every visitor. The [dev-server lesson](./lessons/L09-devserver-hmr-source-maps.md) walks the full spectrum.

**One power move.** Decouple map *generation* from map *serving*: generate full maps in the prod build, upload them to the error tracker, and then either don't deploy the `.map` files publicly or serve them only to authenticated internal users. You get perfect prod stack traces and zero public source exposure.

**Blind spot.** A source map can be *wrong* and still load silently — if an upstream loader (Babel, a CSS transform) doesn't emit or forward its own map correctly, webpack's final map points at the wrong lines and you debug a phantom. The map tells you nothing about that broken link in the chain; you find it by noticing the breakpoints land in the wrong place.

### Build logging — ProgressPlugin, `stats`, `infrastructureLogging`

**What it is.** Webpack's own voice. `ProgressPlugin` streams live "compiling module X of Y" progress. The `stats` preset controls how much the build prints about *the compilation* (modules, warnings, errors). `infrastructureLogging` controls messages *about webpack itself* — notably the filesystem cache (whether it hit, restored, or invalidated).

**How a staff engineer actually uses it.** When a build *hangs* or *silently misbehaves*, this is your first light in the dark. `ProgressPlugin` tells you whether webpack is stuck resolving, building, or sealing. Turning `infrastructureLogging.level` up to `verbose` is how you catch a filesystem cache that's silently serving stale results or re-doing work it should have skipped — the invisible failure mode behind "why is my config change being ignored?" (the `buildDependencies` trap from the caching lesson). Dial the `stats` preset to `errors-warnings` in CI so real problems aren't buried under thousands of "module built" lines.

**One power move.** When resolution is the mystery ("`Module not found` but the file is *right there*"), crank stats and infrastructure logging to verbose and read what webpack says it *tried* — the extensions it tested, the `node_modules` directories it walked. The resolver is not magic; it will tell you its exact search path if you ask, which collapses most resolution bugs instantly (see the [module resolution lesson](./lessons/L04-module-resolution-algorithm.md)).

**Blind spot.** Logging shows *process*, never *outcome quality*. A build can log a clean, fast, cache-hitting success and still emit a bloated, mis-split bundle. Logs prove webpack ran; they don't prove it built the right thing.

---

## Choosing under pressure — which instrument first

- **"The bundle is too big."** Bundle analyzer first — you need the treemap to know *what*, and specifically to spot duplicates and accidental whole-library imports. Only then go to DevTools Coverage/Network to weigh each region by *when it loads*. Size without load-timing leads you to optimize the wrong rectangle.
- **"The build is too slow."** speed-measure-webpack-plugin first — never guess at build time. Find the fat loader or plugin, then check whether the filesystem cache is even engaging (`infrastructureLogging` verbose). Adding caching before you've measured is cargo-culting.
- **"It broke, and only in production."** Source maps first — you cannot debug a minified prod stack trace without them, so your very first act is making the failure *legible*. Then reach for mode/optimization bisection (see [debug.md](./debug.md)). Chasing a prod bug through un-mapped minified code is self-inflicted.
- **"Did my caching / splitting change actually work?"** Stats diff for the build-side proof (which hashes moved), DevTools Network for the runtime proof (what the browser re-fetched). You want *both*: stats proves the intent, Network proves the reality.

---

## Setup that pays rent

The staff move is that the incident is not the time to start adding instrumentation. You wire the panel *before* you need it, so that when something breaks you're reading gauges, not installing them.

- **A committed `stats.json` script and a size-diff step in CI.** The single highest-leverage setup. When every PR reports "these assets grew by N KB," bundle bloat dies in review instead of accumulating invisibly across a hundred merges. You cannot bisect a regression you never measured; capturing stats per build gives you the history to bisect against.
- **Bundle analyzer wired but gated.** Add the plugin behind an env flag (e.g. `ANALYZE=true`) so any engineer can render the treemap on demand without it slowing normal builds. The tool being one command away is the difference between someone actually checking and everyone guessing.
- **`performance.hints` budgets turned on.** Set asset/entrypoint size thresholds so webpack *warns* (or in CI, fails) when a chunk crosses a line you chose deliberately. A budget is a tripwire; it converts slow creep into a loud, dated event tied to the commit that caused it.
- **Production source maps generated and shipped to your error tracker — before the first incident.** If maps aren't wired to Sentry when prod breaks at 2am, you're debugging mangled variable names under pressure. Wire hidden maps + upload during your calm afternoon, once.
- **Filesystem cache with correct `buildDependencies` from day one.** Declare `config: [__filename]` (and any `.env` the config reads) so the cache invalidates when it should. A mis-configured cache doesn't fail loudly — it silently serves stale builds, and that debugging session is far more expensive than the five lines of setup.
- **Deterministic module/chunk IDs.** Beyond their caching benefit, deterministic IDs make two builds *diffable* — a prerequisite for every "what actually changed?" investigation. Non-deterministic output means every debugging diff is drowned in noise.

Configure these six once, and most future webpack incidents become a matter of reading a gauge you already installed rather than instrumenting a fire while it burns.

---

## See also

- [debug.md](./debug.md) — the staff-level debugging playbook that uses these instruments
- [concepts.md](./concepts.md) — the ladder that defines chunks, IDs, hashes, and the terms these tools measure
- [Vite](../vite/_index.md) — the tooling-choice counterweight; when the answer is "stop debugging webpack and switch"
- [web-performance](../web-performance/_index.md) — turning bundle numbers into user-felt speed
- [Lighthouse](../lighthouse/_index.md) — the outer performance-scoring loop your bundle work feeds
