---
tags: [typescript, study-guide, debugging]
---

# TypeScript: Debugging at Staff Level

> Debugging TypeScript is not debugging a running program — it is debugging a *proof*. The compiler is trying to convince itself your program's types hold together, and when it fails, the error is the last domino in a chain that started somewhere you are not looking. Staff-level skill here is refusing to fix the domino and instead walking the chain back to the type that lied first.

The trap that swallows everyone is treating the location of the *error message* as the location of the *bug*. In a structural, inference-driven type system they are routinely far apart: a widened literal three files away, a too-loose generic constraint, a mistyped `.d.ts` in a dependency, a discriminant that stopped discriminating. This playbook is about closing that distance fast. It assumes the vocabulary in [./concepts.md](./concepts.md).

---

## How this layer fails

The type layer has its own distinct pathologies. Naming them is half the battle, because each one has a characteristic signature once you have seen it.

- **The error cascade.** One genuine mistake — a missing property, a wrong return type — poisons everything downstream that depended on the inferred type, producing dozens of errors that are all *symptoms* of a single cause. The count is terrifying; the fix is one line. The failure mode is reading the errors top to bottom and trying to fix each, when only the *first* one (usually the earliest in the dependency order) is real.

- **Silent `any` propagation.** An `any` — from an untyped dependency, an unchecked `as`, an implicit parameter under loose config — spreads outward, and everywhere it touches, checking silently switches *off*. There is no error. The code looks typed. It is a hole in the floor painted to look like floor, and the first sign is a runtime crash on a line the compiler swore was safe.

- **Structural surprise.** Because types are checked by *shape*, not name, a value fits a type it was never meant to fit (an object that happens to have the right members) or fails to fit one you expected it to (a missing optional, an extra property caught by excess-property checks on a fresh literal). The error reads as nonsense until you remember the compiler only ever cared about members.

- **Inference drift.** The compiler infers a type that is subtly wider or narrower than you assumed — a literal widened to `string`, a union collapsed, a return type inferred as `undefined` because one branch fell through. Nothing is *wrong*; the compiler did exactly what the rules dictate. Your mental model of the rules is the bug.

- **Distribution surprise.** A conditional type over a bare type parameter *distributes* across a union when you expected it to act on the union as a whole, so `IsNever`, `Extract`-like helpers, and hand-rolled conditionals misbehave *only* when handed a union input. It passes every test with a single-member input and breaks in production types.

- **The boundary lie.** A `.d.ts`, an `as`, or a hand-written type guard promised the compiler something false about a value crossing an I/O edge (JSON, network, `localStorage`). The compiler trusted it completely and narrowed accordingly, so the wrongness is invisible at compile time and detonates at runtime, far from the guard.

- **Config-shaped failures.** "Cannot find module," a `.d.ts` that isn't picked up, a flag that behaves differently than you remember — these are not type bugs at all. They are module-resolution and `tsconfig` bugs wearing a type error's clothing.

---

## The triage sequence

The first fifteen minutes have an order, and the order is chosen to spend the least effort ruling out the cheapest explanations first.

**First: reconcile the environment.** Before you read a single type, confirm you and the compiler are even looking at the same thing. Run `tsc --noEmit` from the CLI — the editor's incremental service can lie in both directions. Confirm the TypeScript *version* is the one you think (editor-bundled vs. workspace vs. CI can all differ, and behavior changes between versions). Restart the TS server to flush stale state. A startling fraction of "impossible" type bugs evaporate here, because the bug was never in the types — it was a version or cache skew. Skipping this step means you might spend an hour debugging a type that is already correct on a clean checkout.

**Second: find the *first* error, not the loudest.** In a cascade, sort by dependency order and fix the earliest real error, then re-run. Do not triage the whole list — most of it is downstream noise that vanishes the instant the root is fixed. The discipline is to fix *one* and recompile, resisting the urge to batch, because you cannot yet tell symptom from cause.

**Third: read the error literally, innermost outward.** TypeScript errors nest: "Type X is not assignable to type Y" wraps "because property `p` is incompatible" wraps "because `string` is not assignable to `"GET"`." The *innermost* clause is the actual mismatch; the outer layers are just the path to it. People bounce off the intimidating outer sentence and miss that the last line names the exact primitive that doesn't fit. If it truncates, turn on `noErrorTruncation` and read the whole thing.

Only after these three do you start reasoning about the *design* of the types. The order matters because each step is cheaper than the next and rules out a whole class of cause: environment (seconds), root-error identification (one recompile), literal reading (no tools) — and only then the expensive work of understanding *why* the type is what it is.

---

## Localizing the fault

The core move is bisection, and TypeScript gives you a uniquely precise scalpel for it: the language service can tell you the type of *any* expression, so you can cut the pipeline in half and ask the compiler which half is wrong.

- **Bisect the inference pipeline.** When a value ends up with the wrong type, hover it, then hover the expression that produced it, and the one before that, walking backward. At each step the type is either still-correct or already-wrong; the operator where correct becomes wrong is your bug. This turns "somewhere in this 40-line chain the type went bad" into a logarithmic search with a definite answer at each step — no guessing, because the compiler *tells* you the type at every node.

- **Bisect the program.** For "why is this file even here" or a phantom dependency, `tsc --explainFiles` prints the inclusion reason for every file, and `--traceResolution` narrates every module-resolution attempt. You do not reason about resolution rules from memory — you read the compiler's own log of what it tried and where it looked.

- **Bisect with deliberate assertions.** Drop a temporary `const _check: Expected = value` (or a type-level equality assertion) at a suspect point. If it errors, the type was already wrong *before* that point; if it passes, the corruption is downstream. Each probe halves the suspect region. Remove the probes when done.

- **Bisect the config.** When a flag-shaped bug appears, `tsc --showConfig` prints the fully resolved effective configuration after all `extends` merging. Half of "this flag isn't doing what I set" turns out to be a base config or a different `tsconfig` overriding you, visible instantly in the resolved output.

- **Bisect performance.** For a slow check, `--extendedDiagnostics` splits time by phase so you can cut to the guilty one, then `--generateTrace` plus `@typescript/analyze-trace` names the specific type instantiation eating the clock (see [./tools.md](./tools.md)).

---

## The hard bugs

Every domain has its nightmares. These are TypeScript's, with the move that corners each.

- **The `any` leak.** A value is secretly `any`, so downstream "checks" check nothing and a runtime crash lands on a line the compiler called safe. The nightmare is that there is no error to chase — the tool is *silence*. Corner it with `type-coverage`, which reports the aggregate and can point at the uncovered spots, and by hardening the boundary where `any` enters: an untyped dependency, an `as any`, or an implicit parameter. Once you find the entry wound, one honest type or guard seals the whole downstream spread.

- **The distributive conditional.** A conditional type behaves correctly on single values and wrongly on unions, because a bare type parameter distributes. The signature: passes every unit test, breaks on real-world union inputs. Corner it by testing your helper *with a union argument specifically* — the input people forget — and fix it with the tuple-wrap trick (`[T] extends [U]`) to suppress distribution when you meant to treat the union whole (see [./lessons/L06-conditional-types-and-infer.md](./lessons/L06-conditional-types-and-infer.md)).

- **The lying guard.** A hand-written type guard or assertion function narrows `unknown` to `User`, but its logic is subtly incomplete — it checks two of three required fields, or accepts the wrong shape. The compiler trusts it *absolutely*, so the type layer is green while production throws. Corner it by treating every guard as security-critical code that deserves its own runtime tests, and by asking, at every I/O boundary, whether a runtime validation library (zod, valibot, arktype) should back the compile-time type instead of a fragile hand-rolled predicate (see [./lessons/L08-interop-declarations-and-narrowing-at-the-boundary.md](./lessons/L08-interop-declarations-and-narrowing-at-the-boundary.md)).

- **The editor/CI divergence.** It compiles in the editor and fails in CI, or the reverse — the same code, two verdicts. This is a heisenbug of *environment*: version skew, a stale in-memory program, a file loaded into the wrong project, or `skipLibCheck` set one place and not the other. Corner it by making headless `tsc --noEmit` on a clean tree the sole arbiter and reconciling versions until both environments agree with it. Never "fix" a divergence by editing types until you know which verdict is the true one.

- **The instantiation explosion.** A clever recursive or deeply-nested type compiles correctly but makes the checker crawl and the editor stutter, sometimes only past a certain input size, sometimes tripping the recursion-depth ceiling with a cryptic "type instantiation is excessively deep" error. Corner it with `--extendedDiagnostics` and a trace to confirm it is the culprit, then make the staff call the tools cannot make for you: simplify the type, cap its recursion, or accept a less precise type that a human and the compiler can both afford (Rung 10's central tradeoff).

---

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves the hour you would spend down the wrong hole.

- **The error count.** A hundred errors feels like a catastrophe and pulls you toward triaging the list. It is almost always one root error cascading. Fix the first, recompile, watch ninety-nine vanish. The count is a symptom of *dependency fan-out*, not of how broken things are.

- **The error's *location*.** The line the compiler flags is where the contradiction became undeniable, not where the wrong type was born. An error on a function call is frequently caused by the type of an argument defined far upstream. Chasing the flagged line directly is the single most common wasted effort.

- **"It must be a compiler bug."** It essentially never is. This thought is a reliable signal that your mental model of a rule — widening, distribution, structural assignability, excess-property timing — is incomplete. Treat the surprise as a gap in your understanding to close, not a defect to report; the rule is usually doing exactly what it should for a reason you haven't seen yet.

- **The green checkmark.** A passing typecheck feels like "the code is correct." It certifies only that the types are internally *consistent* — over erased types, trusting every cast and guard. It says nothing about runtime correctness. Mistaking type-safety for correctness is how the lying-guard and `any`-leak bugs reach production wearing a clean bill of health.

- **"Cannot find module."** Reads like a missing dependency; is usually a *resolution* config mismatch — `moduleResolution`, `paths`, an ESM/CJS boundary, a package whose types resolve differently than its runtime. `--traceResolution` shows the truth in seconds and stops you from reinstalling packages that were never the problem.

---

## When to stop debugging

Root-causing a type bug is intellectually satisfying, which makes it a trap: there is a point where the responsible move is to *stabilize first and understand later*.

Stop root-causing and mitigate when the type problem is blocking the team or a release and a **surgical, honest containment** exists. A single, well-commented `// @ts-expect-error` — or a narrowly-scoped explicit type at the exact boundary — that unblocks the build while you investigate is legitimate, *provided* it is visibly temporary and traceable. The distinction that separates a staff engineer from a corner-cutter: `@ts-expect-error` (self-invalidating, forces its own cleanup when the real fix lands) over `@ts-ignore` (rots silently), and *never* a blanket `as any`, which does not contain the problem — it detonates the `any` leak you were trying to avoid across everything downstream.

If the failure is in a **build or publish** — CI red, a broken `.d.ts` shipped, a resolution regression — favor rollback of the offending change over debugging forward while `main` stays broken. A red pipeline is a tax on everyone; get it green by reverting, then reproduce and fix in isolation.

Preserve evidence while you stabilize. The value of a type bug is that it is *deterministic* — unlike a race, it reproduces exactly. Capture the minimal failing case before you paper over it: the smallest type or snippet that reproduces the error, the exact error text (with `noErrorTruncation` on), the TypeScript version, and the resolved config from `tsc --showConfig`. A ten-line reproduction and a version number are worth more than a paragraph of description, because someone — likely future you — can paste it and *see* the failure rather than argue about it. The mitigation buys time; the preserved reproduction is what turns that time into an actual fix instead of a permanent suppression.

---

## See also

- [./tools.md](./tools.md) — the instruments that produce every reading this playbook interprets
- [./concepts.md](./concepts.md) — the concepts ladder these failure modes map onto
- [../javascript/_index.md](../javascript/_index.md) — the runtime the types erase to; every TypeScript bug ultimately lands here
- [../debugging/_index.md](../debugging/_index.md) — general debugging discipline and bisection technique
- [../error-handling-discipline/_index.md](../error-handling-discipline/_index.md) — designing the I/O boundaries where the lying-guard bugs live
