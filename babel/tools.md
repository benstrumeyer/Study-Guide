# Babel: Tools

> The staff engineer's instrument panel for the JavaScript compile layer — what each tool tells you, when to reach for it, and what to wire up before the build breaks.

Babel's "tools" are not one CLI with a hundred flags. They are a small constellation of inspectors, each of which answers a different question about a different phase of the parse → transform → generate pipeline. The amateur reaches for `console.log` in a plugin and squints at generated output. The staff engineer knows *which* instrument isolates *which* phase, so a "my transform isn't firing" question becomes a two-minute answer instead of a two-hour bisection. This page is that instrument panel. It assumes you already hold the vocabulary from [the concepts ladder](./concepts.md) — AST, path, visitor, preset ordering, targets, source maps.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **AST Explorer** (astexplorer.net) | "What is the exact node shape I need to match?" | Before writing any visitor — always start here |
| **Babel REPL** (babeljs.io/repl) | "What does this config produce for this input, right now?" | Reproducing a bug in isolation; sharing a minimal repro |
| **`@babel/cli`** | "What does the real, on-disk build emit?" | Verifying the actual project config, not a browser approximation |
| **`transformSync` / `transform` (`@babel/core`)** | "What does *my exact options object* produce, programmatically?" | Plugin unit tests; scripting a diff between two configs |
| **`browserslist` CLI** | "Which concrete browser/version pairs does my query resolve to?" | Any time `preset-env` output surprises you |
| **`babel --verbose` / config debug env var** | "Which config files and which plugins actually applied to this file?" | Config-resolution mysteries in monorepos |
| **Source-map inspectors** (browser devtools, source-map-visualization) | "Does generated position X map back to the right original line?" | Breakpoints drifting; stack traces pointing at wrong lines |
| **`@babel/parser` (direct)** | "Does the parser even accept this syntax, and with which plugins?" | Isolating parse errors from transform errors |

The mental model: the top three tools inspect **output**, the middle tools inspect **resolution and targets**, and the bottom tools inspect **the AST and the map**. Match the tool to the phase you suspect, not to the phase that's convenient.

---

## Core tools, deeply

### AST Explorer — the visitor's blueprint

**What it is.** A live web tool that parses a snippet and shows you the tree. Select the Babel parser (not acorn or the default) so the node names match exactly what your visitor keys against.

**How a staff engineer actually uses it.** Not to "learn what an AST is" — to *write the visitor key before writing the visitor*. You paste both the code you want to match **and** a near-miss you want to *skip*, then diff the two subtrees to find the discriminating property. If you're transforming `foo.bar()` but must not touch `foo.bar` (member access without a call), AST Explorer shows you that the first is a `CallExpression` whose `callee` is a `MemberExpression`, and the second is a bare `MemberExpression`. That distinction *is* your visitor design. Writing the plugin without this step is how you ship a transform that mangles the wrong nodes.

**One power move.** Turn on the transform pane and paste your plugin source directly into AST Explorer. It runs your visitor against the tree live, so you edit the plugin and watch the output update keystroke-by-keystroke — a tighter loop than any local test-watch setup, with the tree visible the whole time.

**Blind spot.** It shows you *one snippet in isolation*. It cannot tell you how your plugin behaves across a real file's scope, how it interacts with *other* plugins in the pipeline, or whether preset ordering will feed it already-transformed input. It is a microscope, not a system view.

### Babel REPL — the shareable minimal repro

**What it is.** The official web REPL: left pane source, right pane output, with a config panel for presets, plugins, and target options.

**How a staff engineer actually uses it.** As the *reduction target* when triaging a bug. When someone says "preset-env is emitting a helper we don't want," you don't debug it in their 2,000-file app. You reproduce it in the REPL with the smallest input that still misbehaves, then flip config options one at a time until the output changes. The REPL's value is that the config is a URL — you paste a link into the issue and the maintainer sees exactly what you see, no `node_modules` state to reconcile.

**One power move.** Use it to prove **ordering** bugs. Put two plugins in the config, observe the output, swap their order, observe again. Because the REPL has no caching or filesystem state, the only variable is the order — which makes it the cleanest possible demonstration of the plugin-before-preset and first-to-last rules that bite everyone.

**Blind spot.** It runs a pinned Babel version with a curated plugin set — it is *not your project*. It won't reflect your installed `core-js` version, your `.browserslistrc`, your local plugins, or version skew between `@babel/core` and a preset. Treat a REPL result as "this is how Babel behaves in principle," never as "this is what my build does."

### `@babel/cli` and `transformSync` — ground truth

**What they are.** `@babel/cli` runs your real, on-disk config against real files. `transformSync` (and its async sibling `transform`) from `@babel/core` runs Babel programmatically with an options object you control completely.

**How a staff engineer actually uses them.** The CLI is how you escape the "works in the REPL, breaks in the build" trap — it consumes your actual config resolution, so it's the arbiter when a browser tool and your build disagree. `transformSync` is the workhorse of plugin testing: you feed it an input string and an explicit `plugins`/`presets` array and assert on the returned `code`. This is the difference between a plugin you *believe* works and one you have *evidence* works. The concepts ladder's L08 handle uses exactly this pattern — fixture in, generated string out, asserted — because a plugin without fixture tests is a liability that silently rots as Babel versions move.

**One power move.** Script a two-config diff. Call `transformSync` on the *same* source twice — once per config — and diff the two `code` strings. This is how you answer "what does bumping the target / flipping `useBuiltIns` / adding this plugin actually change in the output?" with a concrete artifact instead of a hunch. It's the mechanical core of the L05 and L06 handles.

**Blind spot.** Both tell you what Babel emits — neither tells you whether the emitted code *runs correctly* in the target engine. A transform can produce syntactically valid ES5 that's semantically wrong (a botched `this` capture, a broken helper). You still need to execute the output in the real target, or a matching test environment, to close that gap.

### `browserslist` CLI — resolving the target mystery

**What it is.** The standalone resolver (`npx browserslist "<query>"`) that turns a query string into the concrete list of browser/version pairs it selects.

**How a staff engineer actually uses it.** Whenever `preset-env` output is surprising — too many transforms, too few, a polyfill you didn't expect — the first question is "what does my query actually resolve to?" People *think* `"last 2 versions"` means "recent browsers"; it also drags in the last two versions of long-dead browsers unless a `not dead` clause excludes them. Running the query against the resolver turns an abstract argument about intent into a concrete list you can point at. It also surfaces the resolution-precedence bug: a stray `.browserslistrc`, a `browserslist` field in `package.json`, and a `targets` option in the Babel config can all be in play, and the CLI tells you which one won.

**One power move.** Run it with your config's environment (`--env production`) and inside CI to catch the "my laptop resolves a different browser set than the CI box" drift — the caniuse data table updates over time, so the same query can resolve differently as the underlying `caniuse-lite` data ages. Pinning and periodically refreshing that data is a real maintenance concern, and this CLI is how you see it.

**Blind spot.** It resolves *targets*, not *transforms*. It tells you which browsers you're compiling for; it does not tell you which specific plugins `preset-env` will therefore include. For that you cross-reference with the actual generated output or the preset's debug output.

### The config-resolution debugger — "which config even applied?"

**What it is.** Babel can log its own config resolution and the ordered list of plugins/presets it applied to a given file — surfaced through the CLI's verbose output and Babel's debug environment variable for config resolution. (Check current docs for the exact env var name and flag; the *capability* is stable even as the surface syntax shifts.)

**How a staff engineer actually uses it.** In a monorepo, the single hardest Babel question is not "what does my transform do" but "did my config even reach this file?" `babel.config.json` is project-root and global; `.babelrc` is package-local; `overrides` and `ignore`/`only` further gate things. When a transform mysteriously doesn't fire for files under `node_modules` or a sibling package, you turn on config debugging and read which config files Babel loaded and which plugins it stacked, *in order*, for that specific file. Nine times out of ten the answer is "the config you edited isn't the config that applies here" — a resolution-boundary problem, not a transform problem.

**One power move.** Diff the applied-plugin list between a file that works and a file that doesn't. The delta is your bug — a missing `overrides` match, a `.babelrc` boundary you forgot, or a preset that's present in one tree and absent in the other.

**Blind spot.** It tells you *what* applied, not *why the output is wrong once it applied*. Once you've confirmed the right plugins ran in the right order, you're back to AST-level debugging.

### Source-map inspectors — keeping compiled code debuggable

**What they are.** Your browser/Node devtools consuming the `.map` file, plus visualizers that render the raw `mappings` VLQ string as a position-to-position grid.

**How a staff engineer actually uses them.** Source maps are the tool you *use* and the artifact you *debug*. You use them constantly — breakpoints in original source only work because the map is correct. You debug them when breakpoints drift: a breakpoint that lands one function too low almost always means a plugin built replacement nodes without copying `loc` from the originals, zeroing out those `mappings` entries. The staff move is to think in terms of *map composition* — Babel emits a map, the bundler consumes and re-emits, the minifier does it again — so "the breakpoint is wrong" becomes "which stage dropped or corrupted the map," which you bisect stage by stage.

**One power move.** When a map is suspect, inspect the raw `mappings` field with a visualizer rather than trusting the devtools overlay. The overlay hides gaps; the raw grid shows you exactly which generated columns have no origin, which points straight at the transform that forgot its location metadata.

**Blind spot.** A source map only maps *positions*. It cannot explain *why* a value is wrong at runtime — it'll faithfully map you to the right original line where the logic is broken, but the logic bug itself is yours to find. And a map that's internally consistent but points at the wrong `sources` root will send you confidently to a file that isn't the real origin.

---

## Choosing under pressure

The four situations you'll actually be in, and the tool to reach for **first**:

- **"My plugin isn't transforming the node I expected."** Start in **AST Explorer**, not your plugin. Confirm the node's real type and shape — nine times out of ten your visitor key or your predicate is wrong, and the tree tells you instantly. Only after the shape checks out do you move to `transformSync` with a fixture.

- **"`preset-env` is emitting more/less than I expect."** Start with the **`browserslist` CLI** to resolve your query to concrete browsers. Targets drive everything downstream; if the target set is wrong, chasing individual transforms is wasted motion. Then diff output with `transformSync` between the surprising config and a known-good one.

- **"The transform works in the REPL but not in my build."** Start with the **config-resolution debugger** via the CLI. A REPL/build disagreement is almost never a transform bug — it's a config-resolution or version-skew bug. Find out which config files and plugins actually applied to the failing file before touching any visitor code.

- **"Breakpoints land on the wrong line / stack traces are off."** Start in the **source-map inspector**. Set `sourceMaps` and confirm whether the map itself is wrong (a Babel/plugin `loc` problem) or whether a *later* stage (bundler, minifier) broke the composition. Bisect the pipeline stage by stage; don't rewrite the plugin until you've proven Babel's own map is the culprit.

The through-line: **isolate the phase before you touch the code.** Parse, resolve, transform, generate, map — each has its own instrument. Reaching for a plugin edit before you've localized the phase is the single most common way engineers waste an afternoon here.

---

## Setup that pays rent

The incident is not the time to add instrumentation. These are the things a staff engineer wires up *before* the build breaks, so that when it does the answer is already on screen.

- **Fixture tests for every custom plugin, from line one.** Any plugin your project owns gets `transformSync`-based input/output fixtures in the test suite (the L08 pattern). Babel and preset versions move underneath you; a plugin without fixtures is a silent regression waiting for a `dependabot` bump. This is the highest-leverage rent-payer on the list — it turns "did that version bump change our output?" from an investigation into a red test.

- **Source maps on in every environment that matters — including production error reporting.** Decide *deliberately* where maps go. Turn them on in dev for debuggability, and emit them for production too but serve them privately to your error-monitoring tool rather than the public CDN. If you wait until a production incident to wonder whether you have maps, your stack traces are already useless minified soup and the incident just got twice as long.

- **Pin `core-js` and the `corejs` config version together, and pin `caniuse-lite`.** The concepts ladder is explicit that a `corejs` version mismatch causes *silent* polyfill injection gaps — the worst failure class, because nothing errors. Pin both, and schedule periodic `caniuse-lite` refreshes so your target resolution doesn't silently drift as the data ages. Wiring this up front means "why is this polyfill missing in prod but not dev" never becomes a live question.

- **A one-command config-debug recipe in your README.** Document the exact command that dumps applied config and plugin order for a given file. In a monorepo this is the first thing you'll want during an incident and the last thing you'll want to be googling under pressure. Make it a `package.json` script so anyone on the team can run it without re-deriving the invocation.

- **A committed `.browserslistrc` (or explicit `targets`), never an implicit default.** An unstated target set means every engineer's build depends on a default that can shift with a dependency update. Make the target explicit and version-controlled so "what are we compiling for" has a single, reviewable answer — and so a change to it shows up in a diff where someone can question it.

- **A build-output artifact in CI you can diff across commits.** Emit and store the generated output (or a hash/summary of it) so a PR that unexpectedly changes compiled output is visible in review. Compile-layer regressions are invisible in source diffs by definition — the source looks fine, the *output* changed. Making the output diffable is how you catch a preset or target change before it ships.

---

## See also

- [Concepts ladder](./concepts.md) — the vocabulary and the rung-by-rung route up
- [Debugging at staff level](./debug.md) — the playbook these tools feed into
- [Dictionary](./dictionary.md) — every term, defined
- Sibling guides: [webpack](../webpack/_index.md) · [vite](../vite/_index.md) · [typescript](../typescript/_index.md) · [compilers, interpreters & JIT](../compilers-interpreters-jit/_index.md)
