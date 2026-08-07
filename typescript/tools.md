---
tags: [typescript, study-guide, tools]
---

# TypeScript: Tools — The Staff Engineer's Instrument Panel

> The type system is invisible until it lies to you or grinds to a halt. These are the instruments that make it visible — the compiler's own diagnostics, the language service, and the small ecosystem of tools that tell you what your types *actually are*, why a build is slow, and whether your published `.d.ts` will survive contact with someone else's bundler.

Most TypeScript problems are not runtime problems — they are *knowledge* problems. You believe a value is a `User`; the compiler believes it is `unknown`. You believe a build should take four seconds; it takes ninety. The instruments below all do the same job from different angles: they collapse the gap between what you assume the type system is doing and what it is actually doing. Read [./concepts.md](./concepts.md) for the vocabulary; this doc is about the panel you watch while flying.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `tsc --noEmit` | "Does the whole project typecheck, headless, exactly as CI sees it?" | Every commit; the source of truth when the editor and CI disagree |
| The language service (tsserver) | "What does the compiler think *this expression* is, right here?" | Constantly — hover, go-to-definition, quick-info are your primary debugger |
| The `satisfies` operator | "Does this value conform to a type *without* widening it away?" | When you want a shape checked but the precise literal type preserved |
| `// @ts-expect-error` | "Is this line still an error — and will I be told when it stops being one?" | Pinning known-bad lines so a future fix doesn't rot silently |
| `tsc --extendedDiagnostics` | "Where is compile time actually going — parse, bind, check, emit?" | First move on any slow build or slow editor |
| `tsc --generateTrace` + analyze-trace | "Which type instantiation is exploding and eating my check time?" | When extendedDiagnostics says *check* time is the problem |
| `tsc --explainFiles` / `--traceResolution` | "Why is this file in my program / why did this import resolve *there*?" | Phantom files, wrong `.d.ts` picked up, module-not-found lies |
| `type-coverage` | "What fraction of my codebase is actually typed vs. secretly `any`?" | Migrations; guarding against `any` creeping back in over time |
| `attw` (are-the-types-wrong) | "Will my *published* types resolve under ESM, CJS, node16, bundler?" | Before shipping any library to npm |
| `tsd` / `expect-type` / twoslash | "Does this type *equal* the type I claim — as a test that fails on drift?" | Testing the public type surface of a library |

---

## Core tools, deeply

### `tsc` — the compiler as your ground truth

**What it is.** The TypeScript compiler. But the tutorial framing ("it turns `.ts` into `.js`") buries the instrument you actually care about: run it with `--noEmit` and it becomes a pure, deterministic typechecker that answers one question with total authority — *does this program's type layer hold together, yes or no.*

**How a staff engineer actually uses it.** You stop trusting the editor's red squiggles as the final word and make headless `tsc --noEmit` the arbiter. The editor runs an *incremental, memory-resident* service that can drift from a cold, full-program check — different open files, stale caches, a different TypeScript version resolved from a different `node_modules`. When someone says "it compiles on my machine," the resolution is never a conversation; it is `tsc --noEmit` on a clean checkout. For monorepos you graduate to `tsc --build` (project references), which typechecks packages in dependency order and caches results in `.tsbuildinfo` so untouched packages are skipped. The staff move is treating the build graph as a first-class artifact: `tsc --build --dry` shows you what *would* rebuild without doing it, which is how you catch a reference edge that silently invalidates half the repo.

**One power move.** When an error message truncates the type into `...` right where you need to read it, turn on the `noErrorTruncation` compiler option. The compiler stops eliding and prints the whole monstrous type. Ugly, but it is the difference between guessing and knowing which member of a 30-way union is the odd one out.

**Its blind spot.** `tsc` tells you nothing about runtime. A program that passes `--noEmit` with zero errors can still throw immediately, because the types are *erased* and every assertion, cast, `any`, and hand-written type guard is a promise the compiler took on faith. `tsc` cannot tell you whether your `isUser` guard is actually correct — only that you *declared* it to be. The green checkmark certifies internal consistency, not correspondence with reality.

### The language service (tsserver) — the compiler you converse with

**What it is.** The long-running process behind your editor's IntelliSense, hovers, refactors, and go-to-definition. It is the same type engine as `tsc`, exposed interactively instead of batch.

**How a staff engineer actually uses it.** As a *debugger for types*. When inference produces something you didn't expect, you don't reason about it in your head — you hover the expression and read what the compiler computed, then hover one step earlier in the pipeline, and one step earlier, bisecting until you find the exact operator where the type you wanted became the type you got. "Go to Type Definition" (distinct from Go to Definition — it jumps to the *type's* declaration, not the value's) is how you chase a mystery type back to the `.d.ts` that minted it. When the editor and CI disagree, your first two reflexes are: restart the TS server (it clears a stale in-memory program), and confirm the editor is using the *workspace* TypeScript version rather than the one bundled with the editor — a version skew here explains a huge share of "works in the editor, fails in CI" reports.

**One power move.** Turn on verbose TS server logging (in VS Code, the `typescript.tsserver.log` setting; the log then opens via the "TypeScript: Open TS Server Log" command). It records what the service resolved, which project it loaded a file into, and where it spent time — indispensable when the editor is slow or is quietly loading a file into the wrong `tsconfig`.

**Its blind spot.** It is optimized for *responsiveness*, not completeness, so it can lag reality — showing a stale error after you fixed it, or missing one until you touch the file. It also silently caps its own memory and can degrade under a huge program without telling you plainly. Never let the editor's word overrule a clean headless `tsc`.

### `satisfies` and the assertion family — steering inference by hand

**What it is.** `satisfies` checks a value against a type *without* changing the value's inferred type. Contrast the three tools people confuse: a type annotation (`const x: T = ...`) widens the value to `T`; `as` (a type assertion) overrides the compiler by force and is unchecked; `satisfies` verifies conformance while *keeping* the narrow, literal-rich type the compiler inferred.

**How a staff engineer actually uses it.** As the antidote to the reflex to reach for `as`. Every `as` is a place you told the compiler to stop checking — a future bug with a note attached saying "trust me." The staff habit is: whenever you catch yourself writing `as`, ask whether `satisfies` (validate but keep the precise type) or a proper type guard (validate at runtime *and* narrow) does the job without the lie. You reserve `as` for the genuinely irreducible cases — bridging an `unknown` you have already validated by other means, or a const assertion (`as const`) which is a different, safe beast.

**One power move.** Pair `as const` with `satisfies`: `as const` freezes an object into its narrowest literal type, and `satisfies SomeShape` proves that frozen literal still fits the contract — you get exhaustive key checking *and* the exact literal types flow to every call site. This is the backbone of the inference-driven library pattern from Rung 10.

**Its blind spot.** None of these operators touch runtime. `satisfies` is still a compile-time-only check over erased types; it validates shape against your *declared* types, and if those declarations are already wrong (a mistyped `.d.ts`, a lying guard upstream) it faithfully validates against the wrong thing.

### `// @ts-expect-error` — the self-invalidating suppression

**What it is.** A comment that suppresses the error on the next line *and* itself becomes an error if that line ever stops erroring.

**How a staff engineer actually uses it.** As the strictly better replacement for `// @ts-ignore`. `@ts-ignore` suppresses forever and rots — the underlying bug gets fixed, the suppression lingers, and now it is hiding a *new* error that crept onto that line. `@ts-expect-error` is load-bearing debt: the day the error is genuinely gone, the compiler flags the now-pointless suppression and forces you to delete it. In migrations you use it to fence off known-bad regions with a comment explaining *why*, turning an undifferentiated sea of red into a countable, auditable backlog.

**One power move.** Grep your codebase for `@ts-ignore` and mechanically convert each to `@ts-expect-error`. The ones that immediately light up as errors were already stale — they were suppressing nothing, or suppressing something that had silently changed underneath them. That single sweep surfaces bugs that had been invisible for months.

**Its blind spot.** It suppresses whatever error lands on that line, not a *specific* error — so an unrelated new error on the same line gets swallowed. Keep suppressed lines to a single tight expression so the suppression can only mask the thing you meant it to.

### The performance instruments — `--extendedDiagnostics`, `--generateTrace`, `--explainFiles`

**What they are.** The compiler's self-observability suite. `--extendedDiagnostics` prints a timing and memory breakdown (parse, bind, check, emit, plus type-instantiation and memory counts). `--generateTrace <dir>` emits a machine-readable trace of the checker's work that `@typescript/analyze-trace` distills into "these specific types cost the most." `--explainFiles` prints, for every file in the program, *why* it was included; `--traceResolution` narrates each module-resolution attempt step by step.

**How a staff engineer actually uses them.** In sequence, as a funnel. Slow build or slow editor → `--extendedDiagnostics` first, because it tells you *which phase* is the problem, and the fix is completely different for each: dominant *check* time means a pathological type (chase it with a trace); dominant *parse* or huge *file count* means your program is pulling in far more than you think (chase it with `--explainFiles`); slow module resolution means a config problem (chase it with `--traceResolution`). Skipping the triage and guessing is how you spend a day speeding up the wrong thing.

**One power move.** When `--explainFiles` reveals your program is compiling thousands of files from `node_modules` you never meant to include, the usual culprit is an `include`/`exclude` that is too broad or a missing `skipLibCheck`. Turning on `skipLibCheck` stops the compiler from deep-checking every dependency's `.d.ts` and often halves a cold check — at the cost of trusting your dependencies' published types, which is usually the right trade.

**Their blind spot.** They measure the compiler, not your design. They will faithfully tell you a `DeepReadonly` over a 200-key recursive type is what is melting the check — but they cannot tell you the type was too clever to justify its cost. That judgment is yours (see Rung 10).

### The library-author instruments — `attw`, `type-coverage`, and type-level tests

**What they are.** `attw` (`@arethetypeswrong/cli`) simulates how your *published* package's types resolve across the module-resolution modes real consumers use (ESM, CommonJS, `node16`, bundler) and flags the mismatches that make types silently vanish for downstream users. `type-coverage` reports the percentage of your codebase that is genuinely typed rather than implicitly `any`. Type-testing tools (`tsd`, `expect-type`, and twoslash-style inline assertions) let you write tests that assert a type *equals* an expected type and fail the build when it drifts.

**How a staff engineer actually uses them.** As guardrails wired into CI, not one-off checks. `type-coverage` with a ratcheting threshold means `any` can never creep back in without a red build — the number is only allowed to go up. `attw` runs before every publish because "the types are wrong for CJS consumers" is a class of bug you will otherwise learn about from a stranger's furious issue. Type tests protect a library's *public* surface: the whole point of the library is the shape it exposes, so that shape gets tests exactly like behavior does.

**Their blind spot.** They cover the edges — the published boundary and the aggregate `any` count — but say nothing about whether your internal types *model the domain well*. A codebase can be 100% type-covered and still let illegal states be representable everywhere.

---

## Choosing under pressure

- **"The editor is green but CI is red (or vice versa)."** Do not debug the type. Debug the *environment* first: run `tsc --noEmit` from the CLI on a clean tree, confirm the editor is using the workspace TypeScript version and not its bundled one, and restart the TS server to dump stale in-memory state. Nine times out of ten the type was never the problem — a version or config skew was.

- **"The build / editor got slow."** `--extendedDiagnostics` before anything else, to learn *which phase*. Only then pick your deeper tool: a trace for check-time explosions, `--explainFiles` for a bloated program, `--traceResolution` for slow resolution. Guessing here is the single most common way to waste an afternoon.

- **"A type is not what I expect it to be."** Reach for the language service, not your intuition. Hover the final expression, then bisect backward through the pipeline one operator at a time until the type you wanted becomes the type you got. That operator is your bug.

- **"I'm about to publish a library."** `attw` for cross-mode resolution, type-level tests for the public surface, and a `type-coverage` gate so no `any` rides along. The consumer's bundler is the environment you cannot see and cannot patch after the fact.

---

## Setup that pays rent

The staff move is that the incident is not the time to start instrumenting. You configure these *before* the pressure arrives, so that when it does the instrument is already reading.

- **Make headless `tsc --noEmit` the CI gate on day one.** If the arbiter only exists in someone's editor, every disagreement becomes an argument instead of a command you run. This is the cheapest, highest-leverage thing on the list.

- **Turn on strictness deliberately and record why.** The `strict` family is your standing instrumentation — every flag is a class of bug the compiler will now surface for free. Because flag *defaults shift between TypeScript versions*, pin your intent explicitly in `tsconfig` and verify against current documentation rather than memory (see [./lessons/L09-tsconfig-strictness-modules-and-project-architecture.md](./lessons/L09-tsconfig-strictness-modules-and-project-architecture.md)). `noUncheckedIndexedAccess` in particular buys you a whole category of "it was `undefined` at runtime" bugs caught at compile time.

- **Wire `type-coverage` into CI with a ratchet before you need it.** Adding it mid-migration tells you the damage; adding it early *prevents* the damage. The threshold only moves up.

- **Adopt `@ts-expect-error` as house style now, not during the fire.** A codebase that already forbids `@ts-ignore` never accumulates the silent-rot suppressions that make a future migration miserable.

- **Enable verbose TS server logging in your team's recommended editor settings.** When someone hits a slow or wrong-project editor bug, "turn on the log" should already be one setting away, not a research project.

- **For monorepos, set up project references up front.** Retrofitting `tsc --build` and `.tsbuildinfo` caching onto a repo that grew without them is painful; starting with the build graph explicit keeps cold checks from becoming the thing everyone quietly waits on.

For turning these readings into a *diagnosis*, continue to [./debug.md](./debug.md).
