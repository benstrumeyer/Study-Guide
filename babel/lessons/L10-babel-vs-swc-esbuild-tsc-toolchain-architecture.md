# Babel vs swc / esbuild / tsc: Toolchain Architecture Decisions
> **Right-size your compiler stack**: No single tool does everything well — the expert move is composing them deliberately.

**Tier:** Master  ·  **Lesson handle:** Write a decision record for a realistic codebase that picks a compile/type-check strategy across Babel, swc-or-esbuild, and tsc — justifying each tool's role on the speed/ecosystem/type-safety/customizability axes, naming the specific Babel plugins (if any) that would block a clean migration, and stating what you'd verify before committing.

---

## Intuition

Think of building a house. You do not hire one contractor who does foundations, framing, plumbing, and electrical equally well. You hire specialists: a foundation crew, a framer, a plumber, an electrician. The architect's job is to compose them correctly — making sure the framer does not start before the foundation is poured, and that the plumber and electrician do not fight over the same wall cavity.

A modern JavaScript/TypeScript toolchain works the same way. You have at least four distinct jobs that need doing:

1. **Transform syntax** — turn JSX, TypeScript syntax, optional chaining, decorators, and so on into something older environments can execute.
2. **Check types** — statically verify that every value is used consistently according to its declared type.
3. **Bundle** — resolve module graphs, tree-shake dead code, and produce one (or a few) output files the browser or Node can load.
4. **Emit declarations** — produce `.d.ts` files so downstream consumers get type information.

Babel is the specialist for job 1 — and it is a very deep specialist, with a plugin ecosystem built over many years. TypeScript's compiler (`tsc`) is the specialist for jobs 2 and 4. esbuild and swc are newer entrants that can do job 1 (and job 3 for esbuild) at dramatically higher throughput — but with narrower plugin stories and, historically, subtler behavioral gaps on edge cases.

The architect's job — your job, at this tier — is to wire these specialists together into a pipeline that is fast, correct, safe, and maintainable. The failure mode is not picking the wrong tool; it is picking tools by tribal preference ("Babel is old, swc is fast, done") rather than on explicit axes.

---

## What's Actually Happening

### The Four Axes

Every toolchain decision lives on four axes. Write them on the whiteboard before you open a browser tab.

**Speed** refers to wall-clock time to transform (or type-check, or bundle) your source. Speed matters most in two places: developer inner loops (save-to-reload latency), and CI wall time. Babel is written in JavaScript and runs on Node; each file goes through a full parse-transform-generate cycle in JS. swc is written in Rust; esbuild is written in Go. Both native tools typically transform an order of magnitude faster than Babel on the same machine — the gap is largest on cold starts and large codebases. Check current benchmarks for your actual file counts; do not rely on numbers from a blog post written two years ago.

**Ecosystem** refers to the breadth and maturity of plugins, presets, macros, and integrations already written for a tool. Babel's ecosystem is the oldest and deepest. If you use `babel-plugin-macros`, `babel-plugin-styled-components`, `@babel/plugin-transform-runtime`, custom AST codemods baked into your build, or a legacy preset that encodes assumptions about your output format, that depth is a hard dependency. swc has a growing plugin story (via Wasm), but plugin parity with Babel is incomplete. esbuild's plugin API is intentionally minimal — it is designed for bundling, not fine-grained AST transforms. Verify current plugin support before assuming parity.

**Type safety** refers to whether the tool actually type-checks your code. This is the axis that trips most people up. Babel does not type-check — it strips TypeScript syntax and moves on. swc does not type-check. esbuild does not type-check. Only `tsc` type-checks. This means that in any multi-tool chain, `tsc` must appear somewhere, or your TypeScript is decoration: it looks typed in the editor but nothing enforces it at build time. The common pattern is `tsc --noEmit` in CI (or as a parallel step in your build script) while a faster tool handles actual emit.

**Customizability** refers to how deeply you can reach into the transform process and change its behavior for your codebase's specific needs. Babel's visitor-pattern plugin API (covered in L8) gives you full AST access with scope, binding, and path utilities. You can write a plugin that rewrites how your design system's component macros compile, or strips all test-only imports, or inlines environment variables in a structured way. swc's Wasm plugin API reaches similar AST-level power but requires Rust knowledge and the interface is less mature. esbuild exposes a transform/load plugin API but does not hand you an AST — you get text in, text out, which is far less expressive. If your build relies on custom AST-level transforms, that is a hard dependency on Babel (or swc with a Rust plugin).

### The Three Tools, Honestly

**Babel** is the most expressive transformer. It is slower than native tools and has startup overhead in CI, but it is the only JavaScript-accessible, mature, AST-level transform pipeline. It does not bundle, does not type-check, and does not produce `.d.ts` files. Its strength is the huge ecosystem of battle-tested plugins and the ability to write custom transforms in TypeScript/JavaScript without learning Rust or Go.

**swc** is a Rust-based transform and bundler. Its `@swc/core` package can be dropped into many Babel-like positions (Jest via `@swc/jest`, webpack via `swc-loader`, Next.js uses it internally). It supports most of the common transforms — JSX, TypeScript stripping, most preset-env targets, decorators — at native speed. Its plugin story is growing but not fully Babel-equivalent. Behavioral parity gaps exist for decorators (especially legacy decorator semantics), `const enum` in TypeScript, some namespace edge cases, and plugins that have no swc equivalent. Verify parity against your specific plugin list before migrating.

**esbuild** is a Go-based bundler that also transforms. It is extraordinarily fast and handles TypeScript syntax stripping and JSX out of the box. Its focus is bundling: module resolution, tree-shaking, code splitting, and fast output. It is not designed for fine-grained AST transforms — you cannot write a plugin that, say, renames all JSX element types matching a pattern. It does not respect all TypeScript features (no `const enum` across files, limited decorator support). It shines as the underlying transform engine for dev servers (Vite, for example, uses it for dependency pre-bundling) and for fast production builds when you do not need Babel-level customization.

**tsc** is the TypeScript compiler. It is the only tool in this space that actually type-checks your code and the only one that can produce `.d.ts` declaration files. It is also the slowest at emit — its parser and checker are written in TypeScript running on Node. The key insight: you do not have to use `tsc` to emit JavaScript. You can use `tsc --noEmit` purely for type checking while another tool handles emit. This is the standard modern pattern: faster tool emits, tsc guards.

### The Common Compositions

**Pattern A: Babel + tsc (classic)**
```
Source → Babel (emit JS) → dist/
Source → tsc --noEmit (type check) → CI gate
```
This is the oldest viable multi-tool pattern. You get Babel's full plugin ecosystem. Type checking is a separate step. Build times depend on your Babel pipeline size — tolerable for most codebases, sluggish for very large ones.

**Pattern B: swc/esbuild + tsc (modern speed-first)**
```
Source → swc or esbuild (fast emit) → dist/
Source → tsc --noEmit (type check) → CI gate
```
Much faster emit. Type checking is still solid. The cost: you lose Babel's plugin ecosystem. Before adopting this pattern, you must enumerate every Babel plugin you use and verify each one has a supported equivalent in swc/esbuild or is simply not needed.

**Pattern C: Hybrid (Babel where needed, fast tool elsewhere)**
```
Dev server → swc/esbuild (fast HMR, no custom transforms)
Production build → Babel (full plugin chain, correct output)
CI type check → tsc --noEmit
```
This is actually a reasonable intermediate state during migrations or when your production build needs Babel plugins but your dev loop is suffering. The risk is behavioral divergence between dev and prod — if swc and Babel disagree on how a transform works, you get bugs that only appear in production.

**Pattern D: tsc emit (library publishing)**
```
Source → tsc (emit JS + .d.ts) → dist/
```
For libraries that publish to npm and need consumers to get full type information, tsc emit is often the right call — it handles `.d.ts` generation correctly and the slower build time is acceptable (libraries build once, not on every dev save). You can pair with esbuild for a faster bundled output if needed.

### What Would Block a Migration Off Babel

This is the core architectural question. Before you can migrate a Babel codebase to swc or esbuild, you must audit your plugin list. The blockers fall into three categories:

**Category 1: No equivalent exists in the target tool.**
Examples: `babel-plugin-macros` (compile-time macro expansion), custom in-house plugins written as Babel visitors, `babel-plugin-transform-imports` (import path rewriting with regex), `babel-plugin-module-resolver` (alias-based import resolution beyond what bundlers natively support), various styled-components or emotion plugins that do AST-level class name injection. If your build depends on these, you cannot cleanly migrate to esbuild. swc may have partial equivalents — verify.

**Category 2: Behavioral parity gaps.**
TypeScript decorators are the classic example. The TypeScript decorator spec changed substantially (legacy vs. stage-3 decorators), and different tools implement different semantics. If your codebase uses legacy decorators with metadata reflection (`reflect-metadata`, Angular-style, NestJS-style), you must verify that swc or esbuild produces identical runtime behavior — do not assume. `const enum` inlining across file boundaries is another gap; TypeScript's `const enum` is a cross-file compile-time feature that esbuild explicitly does not support across module boundaries. If your codebase uses `const enum` in shared types, this blocks esbuild (you can work around it by using regular `enum` or isolating `const enum` usage, but this requires code changes).

**Category 3: Configuration surface you depend on.**
If you have a Babel config that threads through Webpack, Jest, Storybook, and a custom script, each of those integration points needs a verified equivalent in the new tool. swc integrations exist for most major tools but check version support and known issues before committing.

```mermaid
flowchart TD
    A["Choosing a compile tool for a job"] --> B{"AST-level custom transform<br/>with no swc/esbuild equivalent?"}
    B -->|Yes| C["Keep Babel for that transform"]
    B -->|No| D{"Need maximum transform<br/>speed at scale?"}
    D -->|Yes| E["Use swc or esbuild"]
    D -->|No| F["Babel is fine"]
    C --> G{"Need type checking<br/>or .d.ts emit?"}
    E --> G
    F --> G
    G -->|Yes| H["Add tsc --noEmit as a<br/>separate, non-negotiable step"]
    G -->|No| I["No tsc step needed<br/>(rare for a TypeScript project)"]
```
*The architectural decision path this lesson walks through: plugin dependency and speed decide the emitter; type safety always routes through tsc separately.*

---

## The Workflow (Copy This)

This is a decision-record workflow. Run through it when adopting a new project, migrating an existing one, or reviewing a colleague's toolchain proposal.

**Step 1: Enumerate your Babel plugin list.**
Open your `.babelrc`, `babel.config.js`, or wherever your config lives. List every plugin and preset — including those pulled in transitively by preset-env. You cannot evaluate migration risk without this list.

```bash
# Quick enumeration
cat babel.config.js
# Or if using preset-env, also note your browserslist targets
cat .browserslistrc
```

**Step 2: Classify each plugin by migration risk.**
For each plugin, answer: does swc support it natively? Does esbuild? Is there a workaround? Is there no equivalent? Build a table:

| Plugin | Babel role | swc equivalent? | esbuild equivalent? | Blocker? |
|---|---|---|---|---|
| @babel/preset-env | Syntax downlevel | Yes (built-in targets) | Yes (target option) | No |
| @babel/preset-typescript | TS strip | Yes | Yes | No |
| @babel/preset-react | JSX | Yes | Yes | No |
| babel-plugin-macros | Macro expansion | Partial / Wasm | No | Maybe |
| babel-plugin-styled-components | CSS-in-JS class names | Partial | No | Yes |
| custom-ast-plugin.js | Internal transform | No | No | Yes |

**Step 3: Decide your type-check posture.**
Regardless of which emit tool you choose, you need a tsc step. Decide: will it run in CI only, or also as a local pre-commit hook? Will it run on every file or use project references for incremental checks? Document this explicitly.

```bash
# In package.json scripts
"type-check": "tsc --noEmit",
"type-check:watch": "tsc --noEmit --watch"
```

**Step 4: Run a pilot on a contained subtree.**
Do not migrate your entire build at once. Pick a package (in a monorepo) or a directory (in a single-repo) and wire the new tool in parallel with Babel. Run both. Diff the outputs. Look for:
- Different class field initialization order
- Different decorator metadata
- Different async/generator output (if you're targeting old environments)
- Different source map offsets (relevant for error tracking)

**Step 5: Run your test suite against the new tool's output.**
This is non-negotiable. Unit tests will catch most behavioral divergence. Pay extra attention to:
- Tests for code that uses decorators
- Tests for code that imports `const enum` values
- Tests that inspect emitted class shapes
- Integration tests that rely on specific stack trace formats

**Step 6: Measure the actual speed delta in your environment.**
Do not trust benchmarks from other projects. Run your build with each tool on your actual codebase on your actual hardware. Measure cold-start and warm (incremental) times. If the speedup is small (say, under 30%), that changes the cost-benefit calculus for a migration that requires code changes.

**Step 7: Write the decision record.**
Document what you chose, why, what you gave up, and what would cause you to revisit the decision. This is the artifact produced by this lesson.

---

## Produce the Artifact

Below is a decision record template. Fill it in for a real or realistic codebase. The worked example that follows shows a completed version.

### Template

```markdown
# Toolchain Decision Record: [Project Name]
**Date:** [YYYY-MM-DD]  
**Deciders:** [names or roles]  
**Status:** [Proposed / Accepted / Superseded]

## Context
[Describe the codebase: monorepo or single repo, size, target environments,
existing tool versions, pain points that prompted this decision.]

## Decision Axes

| Axis | Weight for this project | Why |
|---|---|---|
| Speed | High / Medium / Low | [reason] |
| Ecosystem (plugins) | High / Medium / Low | [reason] |
| Type safety | High / Medium / Low | [reason] |
| Customizability | High / Medium / Low | [reason] |

## Tool Assignments

| Job | Tool | Justification |
|---|---|---|
| Syntax transform (dev) | [tool] | [reason] |
| Syntax transform (prod) | [tool] | [reason] |
| Type checking | [tool] | [reason] |
| Bundling | [tool] | [reason] |
| .d.ts emit | [tool] | [reason] |

## Babel Plugins Audit

| Plugin | Kept? | Replacement / Notes |
|---|---|---|
| [plugin] | Yes / No | [replacement or "no equivalent needed"] |

## Migration Blockers
[List anything that would prevent a full migration off Babel, if applicable.]

## What We'd Verify Before Committing
- [ ] [verification item]
- [ ] [verification item]
- [ ] [verification item]

## Consequences
[What does this toolchain give us? What does it cost us?]

## Revisit Triggers
[What would cause us to reopen this decision?]
```

---

### Worked Example: A TypeScript React Application

Imagine a mid-sized TypeScript React application: a single repository, roughly 400 source files, targeting modern browsers (last 2 versions of Chrome, Firefox, Safari, Edge), with a Jest test suite, Storybook, and a custom Babel plugin that strips `data-testid` attributes from JSX in production builds.

```markdown
# Toolchain Decision Record: Acme Dashboard
**Date:** 2025-03-15  
**Deciders:** Platform team  
**Status:** Accepted

## Context
Single TypeScript + React repo, ~400 source files. Currently uses Babel
(preset-env, preset-typescript, preset-react) via webpack for production builds
and via babel-jest for tests. Dev server uses webpack-dev-server with Babel
transform, resulting in ~8s cold HMR startup and ~2.5s hot reloads on an M2
MacBook Pro. CI type-check + build takes ~4 minutes, of which Babel transform
accounts for roughly 1.5 minutes. No monorepo structure. No published library
surface — all internal application.

The team is evaluating swc and esbuild to reduce inner-loop latency. We also
have one custom Babel plugin: `babel-plugin-remove-test-attrs`, which strips
`data-testid` props from JSX in production.

## Decision Axes

| Axis | Weight | Why |
|---|---|---|
| Speed | High | Dev HMR latency is a daily pain point; CI time affects deploy cadence |
| Ecosystem | Medium | We have one custom plugin — a real constraint but not massive |
| Type safety | High | TypeScript is load-bearing; type regressions have caused production bugs |
| Customizability | Medium | One custom transform needed; no complex macro system |

## Tool Assignments

| Job | Tool | Justification |
|---|---|---|
| Syntax transform (dev) | swc via swc-loader | Order-of-magnitude faster HMR; supports TS + JSX + preset-env targets natively |
| Syntax transform (prod) | Babel | babel-plugin-remove-test-attrs has no swc equivalent; production build frequency is tolerable |
| Type checking | tsc --noEmit | Only tool that actually type-checks; run in CI as a parallel step |
| Bundling | webpack (unchanged) | Module federation is already wired; not in scope for this decision |
| .d.ts emit | N/A | Internal application; no declaration files needed |

## Babel Plugins Audit

| Plugin | Kept? | Notes |
|---|---|---|
| @babel/preset-env | Prod only | swc handles this in dev via jsc.env targets |
| @babel/preset-typescript | Prod only | swc strips TS natively |
| @babel/preset-react | Prod only | swc handles JSX via jsc.transform.react |
| babel-plugin-remove-test-attrs | Prod only | No swc equivalent; keeping Babel in prod pipeline specifically for this |

## Migration Blockers
- `babel-plugin-remove-test-attrs` has no swc equivalent. Options:
  (a) Keep Babel in prod, swc in dev — current decision.
  (b) Rewrite as swc Wasm plugin — requires Rust knowledge; deferred.
  (c) Replace with a post-build HTML/bundle text pass — fragile, not recommended.
  (d) Remove the plugin and accept testid attrs in production — acceptable
      risk; reconsider if bundle size becomes a concern.

## What We'd Verify Before Committing
- [ ] Run Jest test suite with @swc/jest replacing babel-jest — confirm no
      behavioral differences in class fields, async transforms, or decorator
      output. Our codebase does not use decorators, so that risk is low.
- [ ] Measure actual HMR latency with swc-loader on a dev branch — confirm
      the improvement is material before committing to the dual-pipeline
      complexity.
- [ ] Verify that swc's JSX output is semantically identical to Babel's for
      our component tree — run Storybook and visually spot-check 20 components.
- [ ] Confirm tsc --noEmit passes cleanly on the current codebase before
      making it a CI gate (it does; we already run it informally).
- [ ] Check swc-loader compatibility with our current webpack version — review
      the swc-loader changelog for known issues.
- [ ] Ensure source maps from swc round-trip correctly through our error
      tracking tool (Sentry) — upload a source map and verify a test error
      shows the correct original line.

## Consequences
Gives us: faster dev HMR (~1-2s target vs ~8s current), maintained type safety
via tsc, maintained production correctness via Babel.
Costs us: two transform pipelines to maintain (swc in dev, Babel in prod),
risk of dev/prod behavioral divergence on future plugin additions.

## Revisit Triggers
- If swc gains a Wasm plugin equivalent for babel-plugin-remove-test-attrs,
  migrate prod to swc and retire Babel entirely.
- If the dual-pipeline divergence causes a production bug, revert dev to Babel
  and accept the HMR penalty until a single-tool solution exists.
- If the codebase grows to >1000 files and CI becomes the bottleneck, revisit
  whether to adopt esbuild-based bundling (e.g., migrate from webpack to Vite).
```

---

## Pitfalls

**Pitfall 1: Assuming swc/esbuild are drop-in replacements.**
The marketing is that you "just swap" the transform tool. In practice, behavioral gaps exist — especially around decorators, `const enum`, async generator edge cases, and how class properties are initialized relative to super() calls. Always run your test suite against the new tool's output before declaring success. Do not assume correctness; verify it.

*Fix:* Treat the migration as a behavioral correctness audit, not a config swap. Build the audit table (Step 2 above) before writing a line of config.

**Pitfall 2: Removing tsc from the pipeline because "the new tool handles TypeScript."**
swc and esbuild handle TypeScript syntax — they strip it. They do not type-check it. Removing `tsc --noEmit` from CI means your TypeScript types are checked nowhere. You will ship type errors to production.

*Fix:* Make `tsc --noEmit` a non-negotiable CI gate, regardless of which emit tool you use. Add it as a parallel step to keep it from blocking your build time.

**Pitfall 3: Benchmarking on a toy project.**
A hundred-file codebase transforms quickly with any tool. The performance difference between Babel and swc may be under 200ms — irrelevant. On ten thousand files with complex presets, the difference is many seconds per build. Conversely, if you have a 50-file utility library, the migration cost may exceed years of accumulated time savings.

*Fix:* Benchmark on your actual codebase before committing. If the speedup does not justify the migration cost plus ongoing dual-pipeline maintenance, stay on Babel.

**Pitfall 4: Running different tools in dev and prod without verifying behavioral parity.**
The hybrid pattern (swc in dev, Babel in prod, or vice versa) is a legitimate strategy, but it creates a surface area where bugs can hide. If Babel and swc disagree on how a specific transform works, you get failures that only appear after deployment.

*Fix:* If you use a hybrid, define an explicit parity test. Run your integration test suite against both pipelines in CI — not just in local dev.

**Pitfall 5: Treating "Babel is slow" as automatically true for your case.**
Babel's performance has improved substantially over its history, and much of the perceived slowness is in specific configurations (large preset-env target lists, many sequential plugins, no caching). `@babel/register`'s lack of caching, or a mis-configured Jest transform that recompiles the same file multiple times, may be the actual bottleneck.

*Fix:* Profile before migrating. Run Babel with `BABEL_SHOW_CONFIG_FOR` and a proper cache configuration. If the bottleneck is a specific plugin rather than Babel itself, fix that plugin's configuration first.

**Pitfall 6: Forgetting about Jest.**
Your application build and your test transform are often separate pipelines. You might switch your application to swc-loader or esbuild while your Jest configuration still runs Babel via `babel-jest`. This can cause subtle divergence — or the opposite: you switch Jest to `@swc/jest` but keep Babel in the app build, and now your application has a bug that your tests (running through swc) don't catch because swc handles the edge case differently.

*Fix:* Treat your Jest transform as a first-class part of the toolchain audit. Decide deliberately whether it should match your application pipeline and document why.

**Pitfall 7: Migrating without a rollback plan.**
Toolchain migrations can uncover subtle correctness issues weeks after deployment — in code paths that tests don't cover, or edge cases that only appear under production data patterns.

*Fix:* Keep your old Babel configuration in version control (even if disabled) and document how to re-enable it. Keep the migration behind a feature branch that can be reverted cleanly.

---

## Terms Used

**Behavioral parity** — The property of two tools producing outputs that, when executed, behave identically for all inputs. A necessary (but not sufficient) condition for treating one tool as a drop-in replacement for another.

**`tsc --noEmit`** — A TypeScript compiler invocation that performs full type checking but writes no output files. Used to add type-safety gates to pipelines where another tool handles emit.

**swc** — Speedy Web Compiler. A Rust-based JavaScript/TypeScript transform tool (and bundler via `@swc/wasm-web` and related packages) that aims for Babel behavioral compatibility at native-code speed.

**esbuild** — A Go-based JavaScript/TypeScript bundler and transformer. Prioritizes extreme throughput and intentionally minimal plugin API. Does not support fine-grained AST-level transforms.

**Declaration file (`.d.ts`)** — A TypeScript file containing only type information (no runtime code). Published alongside library output so consumers get editor and compiler type information. Only `tsc` produces these correctly from source.

**`const enum`** — A TypeScript feature that inlines enum member values at compile time. Requires cross-file analysis that esbuild (and Babel) do not perform, making `const enum` a known portability hazard across tools.

**Legacy decorators** — The pre-stage-3 TypeScript decorator semantics, enabled by `experimentalDecorators: true` in `tsconfig.json`. Widely used in Angular, NestJS, and MobX. Different from the stage-3 decorator spec that modern tools may implement instead; parity must be verified per tool.

**HMR (Hot Module Replacement)** — A dev-server feature that pushes module updates to the browser without a full page reload. Transform latency is a direct input to HMR latency.

**Decision record** — A lightweight architectural document that captures a toolchain or architectural choice, the context that drove it, the alternatives considered, and the conditions that would cause it to be revisited. Also called an Architecture Decision Record (ADR).

**Hybrid pipeline** — A configuration where different tools handle the same logical transform job in different contexts (dev vs. prod, app vs. tests). Faster inner loops at the cost of divergence risk.

**Plugin parity** — The completeness with which a target tool (e.g., swc) can replicate the behavior of every Babel plugin in a given configuration. A migration is only as clean as its plugin parity.

---

## Going Deeper

This lesson completes the guide by situating Babel in a larger architectural landscape. To deepen your toolchain fluency:

**Understand how your bundler interacts with your transformer.** Webpack, Rollup, Vite, and Turbopack all have their own opinions about how transforms are wired in. Reading the webpack loader resolution docs, or Vite's plugin pipeline docs, will clarify where your Babel (or swc) config actually takes effect.

**Study the TypeScript project references system** (`composite: true`, `references: []` in `tsconfig.json`). For large monorepos, project references let `tsc --noEmit` run incrementally — only checking files that changed since the last run. This closes the performance gap between tsc and faster tools for the type-check step.

**Read the swc compatibility page and the esbuild FAQ** regarding TypeScript support. Both tools document their known deviations from TypeScript compiler behavior. These pages are the ground truth for your plugin-parity audit; your training data is not.

**Write an ADR for a real decision you have made or are making.** The template in this lesson is deliberately lightweight. The value is in the habit of forcing explicit justification — on paper, not in a Slack thread that disappears.

**Revisit L8 (Writing a Plugin)** through the lens of migration cost. Every custom plugin you write is a soft lock-in to Babel. That is sometimes the right call — but now you can make it knowingly, and you can evaluate whether the transform logic could live somewhere else (a build script, a bundler plugin, a lint rule) if you ever need to move off Babel.

The through-line from L1 to L10 is the same idea at increasing resolution: Babel reads code and writes code, and understanding exactly what it does — and does not do — at each level of the stack lets you compose tools with precision rather than superstition. That precision is the mark of the architect.
