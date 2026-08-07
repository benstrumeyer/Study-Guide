# TC39 Proposal Pipeline

> JavaScript's future features don't appear from nowhere — they move through a public committee process, and architects who understand that process can safely use tomorrow's syntax today via a transform + a runtime shim.

## Intuition

Think of TC39 like a food safety board for new JavaScript syntax. A chef (a language champion) proposes a new ingredient (a feature). The board runs it through five numbered checkpoints — is it useful? Is the design solid? Do browser vendors agree? Only at checkpoint 4 ("finished") does the ingredient ship everywhere. Before that, you can still taste it in your own kitchen, but you need your own prep work: you write the recipe yourself (a *runtime shim*) and you teach your oven to understand the new notation (a *transform*).

That's all this PoC is:

- **Shim:** A hand-rolled `Observable` class that gives the browser the runtime behaviour of a stage-1 proposal.
- **Transform:** A tiny parse → AST → generate pipeline that desugars the `|>` pipe operator (stage-2 proposal) into normal nested function calls — exactly what Babel does with `@babel/plugin-proposal-pipeline-operator`.
- **Strategy table:** A per-stage policy for when your org ships a shim, when it relies on a community polyfill, and when it safely deletes all of that because the native engine caught up.

## What's actually happening

**TC39 stages (0–4).** A proposal at stage 0 is just an idea. Stage 1 means the committee accepted it as worth exploring and a champion owns it. Stage 2 means the spec text is being written. Stage 3 means browser vendors are implementing it and filing bugs against the spec. Stage 4 means two independent implementations passed the conformance suite — the feature is frozen and will appear in the next ECMAScript edition.

**Runtime shim.** When a proposal defines a new *built-in* (like `Observable`, `Temporal`, or `Record`), the shim is a class or function you install globally (or import explicitly) that matches the spec's interface. It runs in every engine today because it's just ordinary JavaScript. The risk: you're implementing a spec that isn't final, so you may need to update the shim as the spec evolves.

**Transform (transpiler plugin).** When a proposal introduces new *syntax* (like `|>`, optional chaining before it was stage 4, decorators), the engine's parser won't even lex the file without crashing. A Babel plugin (or a SWC/esbuild plugin) is a *visitor* over the AST: it matches certain node shapes and rewrites them into equivalent nodes the engine already understands. The pipeline here is deliberately simplified but structurally identical: `source → parse → AstNode tree → generate → output`.

**Org polyfill strategy.** The policy an org writes determines when each of these is safe to use:
- Stage 0–1: experimental only, never in production (spec will change).
- Stage 2–3: allowed behind a feature flag with a hand-rolled shim + a build transform; review every TC39 meeting's notes for breaking changes.
- Stage 4: the shim becomes dead code — delete it and rely on the engine. Use a browserslist + core-js for the transition window.

## Walkthrough

**Observable tab** — The `Observable` class in `pipeline.ts` implements the stage-1 TC39 Observable spec precisely: a subscriber function, a guarded `Observer` (drops calls after `complete`/`error`/`unsubscribe`), and three operators (`map`, `filter`, `take`) that each return a new `Observable` without running anything yet (lazy). Two live demos:

- *Sync (filter + map + take)*: `Observable.from([1..8])` emits synchronously; `.filter(even).map(n²).take(3)` chains lazily; `.toArray()` pulls the values. Watch the log — only three `next` lines appear and then `complete`, proving `take` stopped the chain early.
- *Async (interval)*: `Observable.interval(300)` wraps `setInterval` — nothing ticks until `.subscribe()`. The "unsubscribe" button calls `clearInterval` via the teardown function returned from the subscriber, proving the subscription lifecycle contract. The `complete` event fires automatically after 5 values because `.take(5)` closes the chain.

**Transform tab** — Type or click an example with `|>` syntax. Three panels update live:

1. *Source* — your raw input string.
2. *AST (JSON)* — the recursive `{ kind: 'Pipe', left, right }` tree the `parse()` function built. The tree always nests left-to-right: `a |> b |> c` parses as `Pipe(Pipe(a, b), c)`.
3. *Generated* — `generate()` folds the tree: `Pipe(l, r)` → `r(l)` recursively, so the pipe chain collapses into `c(b(a))`. That's exactly the output a Babel plugin emits; the only difference is Babel operates on a real Babel AST with `path.replaceWith()`.

Edge cases: changing the input in the textarea re-runs the pipeline on every keystroke. If you type malformed syntax (no identifiers), the catch block surfaces "parse error" in the Generated panel instead of crashing.

**Polyfill strategy tab** — A reference table mapping five real proposals to their current TC39 stage and the org action each stage implies. The colour-coded stage badges (orange = early, green = finished) give the policy at a glance. The note row for `Temporal` calls out using the community polyfill (`@js-temporal/polyfill`) rather than hand-rolling — because that proposal has a reference implementation that tracks the spec.

**Source tab** — The full `pipeline.ts` side-by-side, so the shim and the transform sit next to each other. Notice that both fit in one file: the Observable runtime prototype is ~80 lines; the parse/generate pipeline is ~30. Real Babel plugins are more elaborate but structurally the same — a visitor over a tree, emitting new nodes.

## Tools

- **TC39 proposals repo (github.com/tc39/proposals)** — the canonical list of every proposal at every stage, with champion names and links to spec text; use it to audit what your org is relying on and whether the spec has moved.
- **Babel plugin handbook** — documents `path`, `types`, `scope`, `state` — the four objects you touch inside every Babel visitor; use when writing or debugging a custom transform.
- **`@babel/parser` + `@babel/generator`** — parse real JS/TS to a full Babel AST and print it back; use `babel/parser` + `AST Explorer (astexplorer.net)` together to inspect the exact node shapes your plugin must match.
- **AST Explorer (astexplorer.net)** — paste any JS snippet, select your parser (babel, acorn, swc), and see the live AST; the fastest way to figure out what node type to target in a visitor.
- **core-js + browserslist** — the production polyfill pipeline; `browserslist` declares your browser targets, `core-js` maps that to the exact set of polyfills needed; use `babel-preset-env` or `@swc/core` to wire them together automatically.
- **Chrome DevTools → Sources panel** — load a page that uses a shim and set a breakpoint inside your Observable's `subscribe`; the call stack reveals each lazy operator's closure chain and teardown path.
- **Chrome DevTools → Performance panel** — record a sequence of interval subscriptions and unsubscriptions; a missing `clearInterval` teardown appears as a `setInterval` fire after you expected silence — catch subscription leaks before they reach production.
- **`console.log` of the AST** — the simplest way to debug a transform: `console.log(JSON.stringify(ast, null, 2))` from inside `parse()` or a Babel visitor's `enter` hook; confirms you matched the right node before you start rewriting it.
