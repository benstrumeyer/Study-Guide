# tsconfig, Strictness Flags, and Project Architecture
> **Own the compiler**: The configuration decisions a TypeScript lead is accountable for.

**Tier:** Expert  ·  **Lesson handle:** Write (and defend in comments) a `tsconfig.json` for a strict library that emits declarations, then describe a concrete, staged plan to migrate a legacy `any`-heavy codebase to `strict` — naming which flag you'd enable first and how you'd contain the resulting error fan-out without blocking the team.

---

## Intuition

Imagine you are a building inspector. You have a checklist of things you can scrutinize: load-bearing walls, electrical grounding, fire egress, plumbing grade. You can run through the full checklist on every building, or you can skip sections for older structures that predate certain codes.

TypeScript's compiler is that inspector. The checklist is `tsconfig.json`. Every flag you enable is one more thing the inspector is authorized to flag. Turn them all on and the inspector is thorough but loud — on a legacy building that was never built to code, it will find hundreds of violations at once. Turn none on and the inspector waves everything through with a smile and a rubber stamp, which is fine right up until something collapses.

The art of owning a TypeScript configuration is knowing which items to add to the checklist, in which order, for which codebase — and having a plan for handling the violations that surface without shutting down construction entirely.

Most developers have only ever consumed a `tsconfig.json` that someone else wrote. At the Expert tier, you write it, defend every line, and design a migration path for codebases that aren't there yet.

---

## What's Actually Happening

### The compiler pipeline

Before touching any flag, understand what `tsc` actually does:

1. **Parse** — reads `.ts`/`.tsx` source into an AST.
2. **Bind** — resolves names, builds symbol tables.
3. **Check** — runs type inference and type checking against the bound AST. This is where every strictness flag lives.
4. **Emit** — produces `.js`, `.d.ts`, and `.js.map` output.

Crucially, **checking and emitting are separable**. You can type-check without emitting (`noEmit: true`) and in bundler-driven setups you often do exactly that — the bundler strips types via its own transpile-only pass, and `tsc` runs as a pure checker in CI. This distinction matters enormously in large codebases and is what `isolatedModules` and `verbatimModuleSyntax` are about.

### The strict family

`"strict": true` is a meta-flag — it enables a basket of individual flags. The exact set grows across TypeScript versions, so always verify what the current release includes in the official docs. As of broadly-available releases, the family includes at minimum:

| Flag | What it actually changes |
|---|---|
| `strictNullChecks` | `null` and `undefined` are no longer assignable to every type. A `string` is just a string; `string \| null` is a different type. This is the single most impactful flag in the family. |
| `noImplicitAny` | Variables and parameters whose types cannot be inferred are an error instead of silently becoming `any`. Forces you to annotate at boundaries. |
| `strictFunctionTypes` | Function parameter positions are checked **contravariantly** rather than bivariantly. This catches real substitutability bugs — a function expecting `Animal` cannot replace one expecting `Dog` when the parameter moves from the call site into the function body. |
| `strictBindCallApply` | `bind`, `call`, and `apply` are type-checked properly against the function signature instead of returning `any`. |
| `strictPropertyInitialization` | Class properties declared without a definite assignment assertion (`!`) must be initialized in the constructor. Catches the "I'll set this in `ngOnInit`" class of bugs. |
| `noImplicitThis` | `this` typed as `any` inside functions is an error. |
| `useUnknownInCatchVariables` | Catch clause variables are `unknown` instead of `any`, forcing you to narrow before use. |
| `alwaysStrict` | Emits `"use strict"` into every output file. |

**Beyond `strict`** — flags that `strict: true` does NOT enable but are worth knowing:

- **`noUncheckedIndexedAccess`** — Array index access and object index signatures return `T | undefined` instead of just `T`. Enormously useful for catching off-by-one reads; also enormously noisy to introduce to existing code.
- **`exactOptionalPropertyTypes`** — Distinguishes between `{ x?: number }` (property absent or `number`) and `{ x: number | undefined }` (property present but possibly `undefined`). Catches bugs where code assigns `undefined` to an optional field thinking that is the same as omitting it.
- **`noImplicitOverride`** — Subclass methods that override a base must use the `override` keyword. Catches silent shadowing when the base method is renamed.
- **`noPropertyAccessFromIndexSignature`** — Forces bracket notation for index-signature access, distinguishing it from named-property access.
- **`noFallthroughCasesInSwitch`**, **`noImplicitReturns`**, **`forceConsistentCasingInFileNames`** — Control flow and filesystem hygiene.

Each flag costs something: noise now (errors to fix) in exchange for signal forever (fewer runtime surprises). The decision to enable one is a trade you are making on behalf of every engineer on the team, so understand what you are buying before you buy it.

### Parameter bivariance and `strictFunctionTypes`

This one trips up most engineers. Without `strictFunctionTypes`, TypeScript allows a function parameter to be checked both covariantly and contravariantly — "bivariantly" — for historical compatibility. Consider:

```typescript
type Handler = (e: MouseEvent) => void;
const h: Handler = (e: Event) => {};  // Event is a supertype of MouseEvent
```

With bivariance this is allowed in both directions. With `strictFunctionTypes` enabled, **parameters** are checked contravariantly (you can widen, not narrow) and **return types** covariantly (you can narrow, not widen). Method syntax (`method(): void` vs `method: () => void`) retains bivariance for backward compatibility reasons that are unfortunate but real. This means `strictFunctionTypes` applies to function-type properties but not to method declarations — a subtlety worth knowing when debugging why a callback mismatch slips through.

### Module resolution: the three-way tangle

`module`, `moduleResolution`, and `target` are three distinct knobs that interact in ways that have caused enormous ecosystem confusion.

**`target`** controls what JavaScript syntax the emitter produces (`ES5`, `ES2020`, `ESNext`, etc.). It does not control module format. A common misconception is setting `target: "ES2020"` and expecting ESM output — that is not what this flag does.

**`module`** controls the module system the emitter writes: `CommonJS`, `ESNext`, `NodeNext`, `Preserve`, etc. Setting `module: "NodeNext"` means TypeScript emits files with `import`/`export` (or `require`/`module.exports`) based on the `.mjs`/`.cjs` extension and the `"type"` field in `package.json`. `Preserve` (introduced more recently) leaves the module syntax as-written in source, relying on a downstream bundler to handle it.

**`moduleResolution`** controls how the compiler resolves module specifiers to files. The classic option is `node` (mimics Node's old `require` algorithm). `node16`/`nodenext` adds proper ESM resolution semantics including mandatory file extensions in imports. `bundler` is a newer option that matches how Vite/esbuild/webpack resolve modules — extensionless imports work, `exports` fields in `package.json` are respected, but you can't emit directly to run in Node ESM without a bundler.

The key rule: **match `moduleResolution` to your actual runtime or bundler**. A Next.js app should use `moduleResolution: "bundler"`. A Node.js ESM package should use `module: "NodeNext"` with `moduleResolution: "NodeNext"`. A legacy CommonJS Node server likely uses `module: "CommonJS"` and `moduleResolution: "node"`. Mismatches between these settings produce the mysterious "cannot find module" errors that litter TypeScript Stack Overflow answers.

**ESM and CJS interop** is its own chapter. The short version: CJS modules have a single default export (`module.exports`); ESM modules have named exports and a distinct default. When a CJS module is consumed from ESM, the `module.exports` object is available as the default import. `esModuleInterop: true` (enabled by default in many starters) injects synthetic helpers so `import fs from 'fs'` works as expected. `allowSyntheticDefaultImports` lets you write the import without emitting the helpers (useful when a bundler handles it). Know what your bundler does before relying on either.

### `isolatedModules` and `verbatimModuleSyntax`

In bundler-driven setups (Vite, esbuild, SWC), TypeScript is often used purely for type checking while the bundler strips types file-by-file. This means the bundler never sees the full program — it cannot resolve `import type` erasure across files. `isolatedModules: true` enforces that each file is safe to transpile in isolation: no `const enum`, no namespace re-exports, type imports must be `import type`. This catches a class of errors early.

`verbatimModuleSyntax` (a newer flag — verify current docs) takes this further: it requires that any import used only for types is written as `import type`, and any import used for values is left as a regular import. The emitter then removes `import type` verbatim and keeps regular imports. This removes the ambiguity entirely and is the cleaner design.

### Declaration output and library publishing

When you publish a TypeScript library, consumers need type information. The `declaration: true` flag makes the compiler emit `.d.ts` files alongside the JavaScript output. `declarationMap: true` adds source maps for declarations so "go to definition" in the editor jumps to your `.ts` source instead of the generated `.d.ts`.

`declarationDir` lets you emit `.d.ts` files to a separate directory (common in monorepos). The `types` field in `package.json` points consumers to your entry `.d.ts`.

If you are shipping a dual CJS/ESM package, you typically emit twice — once per format — and point `package.json` `exports` at each. Tools like `tsup` and `unbuild` handle the mechanical parts, but you still need to understand the underlying compiler flags they configure.

### Project references and composite builds

In a monorepo, running `tsc` over the entire source graph at once is slow and produces confusing errors. **Project references** let you express dependency relationships between TypeScript projects so the compiler can build incrementally and in the right order.

`composite: true` marks a project as referenceable. It enables `declaration: true` implicitly (a referenced project must emit declarations so the referencing project can consume them), and forces the compiler to emit a `.tsbuildinfo` file that caches the last successful build state.

A root `tsconfig.json` can reference sub-projects:

```json
{
  "references": [
    { "path": "./packages/core" },
    { "path": "./packages/api" },
    { "path": "./packages/ui" }
  ]
}
```

Running `tsc --build` (or `tsc -b`) respects these references, rebuilds only what changed, and parallelizes where the dependency graph allows. This is what makes TypeScript viable in large monorepos. Without it, you rebuild everything on every change.

---

## The Workflow (Copy This)

**For a new strict library:**

1. Start with `tsc --init` to generate a baseline `tsconfig.json`, then delete the generated comments and rebuild from intention.
2. Set `strict: true`. This is non-negotiable for new code. Handle every error it surfaces before continuing.
3. Add `noUncheckedIndexedAccess: true`. Fix the errors. If there are hundreds, consider using a `// @ts-expect-error` or type assertion at array access sites as temporary scaffolding, but track every one.
4. Add `exactOptionalPropertyTypes: true` only if your codebase consistently distinguishes absent vs. `undefined`. It is high-value but high-noise.
5. Set `module` and `moduleResolution` to match your actual runtime. For a Node library: `"NodeNext"` for both. For a bundled app: `"ESNext"` + `"bundler"`.
6. Set `target` to the minimum runtime your consumers support. For a library: consult your stated support matrix.
7. Enable `declaration: true` and `declarationMap: true`.
8. Set `sourceMap: true` for runtime debugging.
9. Add `isolatedModules: true` if a bundler is involved.
10. Set `outDir` and `rootDir` explicitly. Never let the emitter scatter output into your source tree.

**For a legacy migration:**

1. Add `tsconfig.strict.json` that extends the main config and adds one flag. This is your "goal state" — used in CI as an aspirational check.
2. Enable `noImplicitAny` first. This is the highest-signal flag and its errors tell you exactly where the type information is missing.
3. Use `// @ts-ignore` sparingly, `// @ts-expect-error` preferably (it errors if the suppression is no longer needed), and `/* eslint-disable */` never for type errors.
4. Open a long-lived "strict migration" PR or branch. Route new files through the strict config using path-specific `include`/`exclude` settings or a separate `tsconfig` that covers only new code.
5. Enable `strictNullChecks` second. Prepare for volume. Fix errors in layers: utilities first (since everything imports them), then feature modules, then integration points.
6. Enable the remaining `strict` sub-flags one at a time. Order by estimated error count ascending — small wins maintain team morale.
7. Add `noUncheckedIndexedAccess` last, after the team has internalized the null-safety mindset.
8. Delete `// @ts-expect-error` suppressions as the underlying code is cleaned up.

---

## Produce the Artifact

Here is a `tsconfig.json` for a strict TypeScript library that emits declarations. Read the inline comments — they are the defense of each choice.

```json
{
  "compilerOptions": {
    // ── Language and Output ──────────────────────────────────────────────────

    // Target the JS version your minimum supported Node/browser can run natively.
    // Verify what your support matrix actually requires; this is not a safe default.
    "target": "ES2020",

    // NodeNext matches the module format and resolution algorithm of modern Node ESM.
    // If shipping to a bundler instead, use "ESNext" + "bundler" for moduleResolution.
    "module": "NodeNext",
    "moduleResolution": "NodeNext",

    // ── Emit ────────────────────────────────────────────────────────────────

    // Emit .d.ts files alongside JS — required for library consumers.
    "declaration": true,

    // Source maps for .d.ts files so "go to definition" lands in .ts, not .d.ts.
    "declarationMap": true,

    // Source maps for runtime debugging.
    "sourceMap": true,

    // Keep source and output strictly separated.
    "rootDir": "./src",
    "outDir": "./dist",

    // Mark as referenceable from other projects in a monorepo.
    // Implies declaration: true and writes .tsbuildinfo for incremental builds.
    "composite": true,

    // ── Strictness ───────────────────────────────────────────────────────────

    // Enable the entire strict family: strictNullChecks, noImplicitAny,
    // strictFunctionTypes, strictBindCallApply, strictPropertyInitialization,
    // noImplicitThis, useUnknownInCatchVariables, alwaysStrict.
    // The exact set evolves with TypeScript versions — verify current docs.
    "strict": true,

    // Not in the strict bundle but high-value for a library:
    // array[i] and index-signature reads return T | undefined, not just T.
    // Requires callers to handle the undefined case explicitly.
    "noUncheckedIndexedAccess": true,

    // Distinguishes { x?: number } (absent) from { x: number | undefined } (present).
    // High signal when your API surface uses optional vs. undefined deliberately.
    "exactOptionalPropertyTypes": true,

    // Subclass methods that override a base must say so.
    // Catches silent breakage when a base method is renamed.
    "noImplicitOverride": true,

    // ── Module hygiene ───────────────────────────────────────────────────────

    // Each file must be safe to transpile in isolation.
    // Required when a bundler (esbuild, SWC) strips types without a full program.
    // Also prevents const enum and ambient namespace re-exports.
    "isolatedModules": true,

    // ── Interop ──────────────────────────────────────────────────────────────

    // Allow "import x from 'cjs-module'" for CJS packages that export module.exports.
    // Pairs with esModuleInterop to synthesize a default import.
    "esModuleInterop": true,

    // Respect package.json "exports" fields when resolving modules.
    "resolvePackageJsonExports": true,

    // ── Editor / tooling hygiene ─────────────────────────────────────────────

    // Case-sensitive file names prevent bugs on case-insensitive macOS/Windows
    // that would silently break on Linux CI.
    "forceConsistentCasingInFileNames": true,

    // Catch unreachable code and unused labels.
    "allowUnreachableCode": false,
    "allowUnusedLabels": false,

    // Fail if there are type errors. Makes tsc useful as a CI gate.
    "noEmitOnError": true
  },

  "include": ["src"],
  "exclude": ["node_modules", "dist", "**/*.test.ts", "**/*.spec.ts"]
}
```

And here is the staged migration plan written out as a concrete sequence — the kind you would present to a team:

```
Migration Plan: legacy-api (est. ~4,000 .ts files, heavy any usage)

Week 1 — Audit and baseline
  - Run tsc with current config, confirm zero errors (it likely suppresses everything).
  - Add tsconfig.strict.json extending base with "noImplicitAny": true only.
  - Run tsc -p tsconfig.strict.json --noEmit. Count errors. Categorize by file/module.
  - This number is your starting point. Track it in CI as a failing check with
    an expected-error threshold that decrements as engineers fix things.

Week 2–3 — noImplicitAny
  - File a ticket per top-level module. Assign owners.
  - Engineers annotate parameters and return types. Any that truly cannot be typed
    yet gets "as unknown as any" with a // TODO(strict): comment — tracked, not hidden.
  - CI fails if the error count INCREASES. It may not yet reach zero.

Week 4–6 — strictNullChecks
  - Add "strictNullChecks": true to tsconfig.strict.json.
  - This is the high-volume phase. Common patterns:
      · foo.bar where foo might be null → add null checks or use optional chaining
      · function returns string implicitly sometimes → annotate return type
      · array access without bounds check → add guard or use noUncheckedIndexedAccess later
  - Use ts-migrate or codemod tooling to insert "!" assertions as placeholders,
    then systematically replace them with real checks module by module.
  - Track "!" count as a separate metric — it should only go down.

Week 7 — Remaining strict sub-flags
  - Enable strictFunctionTypes, strictBindCallApply, strictPropertyInitialization,
    noImplicitThis, useUnknownInCatchVariables one at a time.
  - Each typically surfaces a small, addressable batch of errors.

Week 8 — Merge tsconfig.strict.json into tsconfig.json
  - The aspirational config becomes the real config.
  - Delete the separate file. Update CI to use the main config.
  - Celebrate. Then immediately file tickets for noUncheckedIndexedAccess.
```

---

## Pitfalls

**Pitfall: Setting `"target"` and expecting it to control module format.**

`target` only controls syntax output (arrow functions, optional chaining, etc.). It does not affect whether the emitter writes `import`/`export` or `require`. Set `module` for that. A common mistake is `target: "ESNext"` with `module: "CommonJS"` — the emitter writes CJS modules using ES2023+ syntax, which is unusual but valid. More commonly, developers set `target: "ES2020"` assuming they get ESM and are confused when the output still has `require`.

Fix: set `module` and `moduleResolution` explicitly and independently of `target`.

---

**Pitfall: Enabling all strict flags at once on a large legacy codebase.**

A "flag day" — enabling `strict: true` on a 200,000-line codebase and expecting the team to fix 8,000 errors before merging anything — never works. The branch diverges from main, the error count grows as new code lands, morale collapses.

Fix: use the incremental approach above. One flag at a time, tracked as a CI threshold that decrements. New files live under stricter rules from day one.

---

**Pitfall: Using `// @ts-ignore` instead of `// @ts-expect-error`.**

`@ts-ignore` suppresses the next line's errors silently. If the underlying error is fixed (because someone cleaned up the code), the suppression stays silently in place — now it suppresses nothing, and future errors on that line will also be suppressed.

`@ts-expect-error` errors if the suppressed line no longer has a type error, effectively forcing you to remove the suppression when it is no longer needed.

Fix: always use `@ts-expect-error` with a comment explaining why. Never use `@ts-ignore` in production code.

---

**Pitfall: Forgetting `rootDir` and letting the emitter mirror your entire source tree into `outDir`.**

Without `rootDir`, the compiler infers a root from the union of all included files. If your tests are in `tests/` and your source is in `src/`, the emitted output might be `dist/src/` and `dist/tests/` instead of `dist/`. This breaks `package.json` `main`/`exports` pointing.

Fix: set `rootDir: "./src"` explicitly and exclude test files from the compilation that emits.

---

**Pitfall: `composite: true` without a consistent `declaration: true`.**

If you reference a project that does not emit declarations, TypeScript cannot use its types. You will get confusing "could not find declaration file" errors even though the source exists.

Fix: `composite: true` implies `declaration: true`, but be explicit anyway. Any project meant to be referenced must emit declarations.

---

**Pitfall: `esModuleInterop` inconsistency across packages in a monorepo.**

If some packages set `esModuleInterop: true` and others do not, the behavior of `import x from 'some-cjs-lib'` differs across your codebase. The compiler may accept the import in one package and reject it in another.

Fix: set `esModuleInterop` in a shared base `tsconfig.base.json` that all packages extend. Never let it vary.

---

**Pitfall: Assuming `paths` aliases in `tsconfig.json` work at runtime.**

`paths` (for `@myapp/utils` -> `../../packages/utils`) is a compiler hint for type resolution only. The emitter does not rewrite import paths. At runtime, Node or your bundler still needs to resolve `@myapp/utils`. For Node, you need `module-alias` or equivalent. For bundlers, you configure the alias separately.

Fix: configure path aliases in both `tsconfig.json` (for type checking) and your bundler/runtime config (for resolution). They must stay in sync manually.

---

## Terms Used

**`strict`** — A meta-flag in `tsconfig.json` that enables a basket of individual strictness flags. The exact set is documented per TypeScript release.

**`strictNullChecks`** — When enabled, `null` and `undefined` are not assignable to other types, making nullable values explicit in the type system.

**`noImplicitAny`** — Prevents the compiler from silently inferring `any` when a type cannot be determined. Requires explicit annotation at ambiguous boundaries.

**`strictFunctionTypes`** — Enables contravariant checking for function parameters, catching substitutability violations in callback and handler types.

**`noUncheckedIndexedAccess`** — Makes array index access and index-signature reads return `T | undefined`, forcing explicit handling of out-of-bounds reads.

**`exactOptionalPropertyTypes`** — Distinguishes a missing optional property from a property explicitly set to `undefined`.

**`target`** — Controls the JavaScript syntax version the emitter produces. Does not control module format.

**`module`** — Controls the module system the emitter writes (CommonJS, ESNext, NodeNext, etc.).

**`moduleResolution`** — Controls how the compiler resolves module specifiers to files (`node`, `node16`, `nodenext`, `bundler`).

**`isolatedModules`** — Enforces that each file is safe to transpile without whole-program knowledge, required for bundler-driven transpilation.

**`verbatimModuleSyntax`** — Requires explicit `import type` for type-only imports; the emitter removes them verbatim.

**`declaration`** — Emits `.d.ts` type declaration files alongside JavaScript output, required for library publishing.

**`declarationMap`** — Emits source maps for `.d.ts` files so editor "go to definition" navigates to original TypeScript source.

**`composite`** — Marks a project as referenceable from other TypeScript projects; enables incremental builds via `.tsbuildinfo`.

**Project references** — A `tsconfig.json` mechanism for expressing inter-project dependencies in a monorepo, enabling incremental and parallel builds.

**`noEmit`** — Runs the type checker without producing any output files. Used when a bundler handles transpilation.

**`esModuleInterop`** — Emits helpers that make CJS default imports work with `import x from 'module'` syntax.

**`paths`** — A `tsconfig.json` field that maps import aliases to file paths for the compiler. Does not affect runtime resolution.

**`.tsbuildinfo`** — A JSON file the compiler writes when `composite: true` is set, caching the last build state for incremental compilation.

**Bivariance / contravariance** — Parameter type checking modes. Bivariant allows parameters to be narrowed or widened (unsound but historically permissive). Contravariant (used by `strictFunctionTypes`) allows only widening, matching substitutability semantics.

**`// @ts-expect-error`** — A suppression directive that errors if the next line does not actually have a type error, ensuring suppressions are self-cleaning.

---

## Going Deeper

- Read the TypeScript Handbook's "tsconfig reference" page end to end. It is the authoritative list of all compiler options with their current defaults — defaults shift between releases, so always check rather than assume.
- Study the TypeScript release notes for recent versions. Flags like `verbatimModuleSyntax`, `moduleResolution: "bundler"`, and `resolvePackageJsonExports` are relatively recent additions and the docs reflect the current state of play better than any tutorial.
- Look at how mature TypeScript libraries (TypeORM, Zod, tRPC) structure their `tsconfig.json` files. Real-world tradeoffs are visible in the diff between what they enable and what they deliberately leave off.
- Study `tsc --build` and project references deeply if you work in a monorepo. The incremental build semantics and the interaction with package managers are subtle.
- Explore the `ts-migrate` codemod tool for large-scale `any` suppression insertion — useful as a starting scaffold for a migration, not as an endpoint.

**Bridge to L10:** You now control the compiler configuration. The final rung asks: even with the strictest config, which problems does TypeScript's type system fundamentally cannot solve — and how does a senior architect decide where compile-time guarantees end and runtime validation (Zod, io-ts, effect) must begin? That is the territory of type-level architecture and team leadership.
