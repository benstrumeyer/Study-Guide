---
tags: [typescript, study-guide, concepts]
---

# TypeScript — Typing JavaScript at Scale: Concepts Ladder

TypeScript is a superset of JavaScript that adds a static type layer erased at compile time. The concepts below build on each other: each rung assumes the ones before it. Work through them in order, and by the top you will be able to design, defend, and lead type-level decisions on a production codebase.

---

## Rung 1 · [Beginner] Annotations, Inference, and the Structural Mindset

**Cluster:** What TypeScript actually is — a structural, erasable type layer over JavaScript. Type annotations on variables, parameters, and return values. The primitive types (`string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`), arrays, tuples, and the plain `object` type. The difference between `any` (opt out of checking), `unknown` (opt in to checking before use), and `never` (the empty type, reachable by nothing) at an intuitive level. Crucially: types are checked by shape (structural / duck typing), not by name (nominal typing) — if a value has the right members, it fits, regardless of what it was declared as. Type inference means you write fewer annotations than you think; the compiler fills in the rest from context.

**Handle:** Take an untyped JS module — a handful of functions and an object — and add a minimal, correct set of annotations so it compiles under `tsc` with zero `any` and zero errors, letting inference handle everything it can. Then explain in one paragraph why a plain object literal satisfies a function expecting an interface it was never declared to implement.

---

## Rung 2 · [Novice] Literal Types, Unions, and Narrowing

**Cluster:** Literal types — the type `"GET"`, the type `42` — and how values widen from literal to broad (`string`, `number`) or stay literal depending on context. Union types (`A | B | C`) as "one of these." Control-flow analysis: how TypeScript narrows a union inside `if`/`switch`/`&&` using `typeof`, `instanceof`, equality checks, the `in` operator, and truthiness guards. Discriminated (tagged) unions as the workhorse pattern for modeling exclusive states. Exhaustiveness checking: a `never` assertion in the `default` branch that becomes a compile error if you add a new variant without handling it. The truthiness and `null`-narrowing rules, and why `strictNullChecks` makes all of this matter.

**Handle:** Model an async-request state (`idle | loading | success | error`) as a discriminated union and write a render function that handles every case in an exhaustive `switch` whose `default` branch assigns the value to `never` — proving at compile time that every variant is covered, and failing to compile the moment a new variant is added without a matching `case`.

---

## Rung 3 · [Novice] Shaping Objects: Interfaces, Type Aliases, and Key Operators

**Cluster:** Interfaces vs. type aliases — what each can express, where interfaces support declaration merging (and type aliases do not), and when to prefer which. Optional (`?`), `readonly`, and index-signature members. Intersection types (`&`) for composing object shapes, and where they interact differently with unions. The three foundational query operators: `keyof` (the union of a type's own keys), `typeof` (lift a runtime value into a type), and indexed access (`T[K]` to read the type of a specific member). Excess property checks on fresh object literals and why TypeScript applies them selectively.

**Handle:** Given a config object defined with `const`, derive its type with `typeof`, derive the union of valid keys with `keyof`, and write a `getConfigValue` accessor whose return type is `Config[K]` for the key `K` passed in — so every call site gets back the exact value type, not a widened union.

---

## Rung 4 · [Intermediate] Generics: Parameterizing Over Types

**Cluster:** Generic functions, interfaces, classes, and type aliases — what a type parameter is and how it flows. Type parameter inference from call-site arguments so callers rarely need explicit `<T>` syntax. Constraints with `extends` to require capabilities from a type parameter. Default type parameters. Using one parameter to constrain another (`<T, K extends keyof T>`). Common generic mistakes: over-generic signatures that infer `unknown`, constraints that are too loose (lose useful type information) or too tight (reject valid inputs). When a generic is genuinely warranted versus when a union, overload, or plain type is clearer.

**Handle:** Write a fully generic, constrained `pick<T, K extends keyof T>(obj: T, keys: K[]): Pick<T, K>` with type parameters inferred entirely from the call site — no explicit type arguments required anywhere. Then write one sentence identifying a case where adding a generic here would have been over-engineering.

---

## Rung 5 · [Intermediate] Mapped Types and the Built-in Utility Types

**Cluster:** Mapped types — iterating over `keyof T` to transform every property (`{ [K in keyof T]: ... }`). Modifier add/remove with `+`/`-` prefixes on `readonly` and `?`. Key remapping with `as` to rename or filter keys during a map. The standard-library utility types built on these foundations — `Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `Exclude`, `Extract`, `NonNullable`, `Parameters`, `ReturnType`, `Awaited` — what each does and which primitive it's built from. Reading the built-in utility types as source is the fastest way to learn to write your own.

**Handle:** Reimplement `Partial<T>`, `Pick<T, K>`, and `Omit<T, K>` from scratch using mapped types (plus `Exclude` inside `Omit`), prove your versions are interchangeable with the built-ins on a sample type, then write one original mapped type — for example, a `Mutable<T>` that strips `readonly` from every property, or a `Getters<T>` that remaps each key to `getKey`.

---

## Rung 6 · [Advanced] Conditional Types and `infer`

**Cluster:** Conditional types (`T extends U ? X : Y`) as type-level branching. Distributive conditional types: when `T` is a bare type parameter, the condition distributes over each member of a union, which is powerful but often surprising. Turning distribution off with the tuple-wrap trick (`[T] extends [U]`). The `infer` keyword to capture and name a sub-type from within a structure — extracting element types, return types, promise payloads, function parameter tuples. Nested and recursive conditional types. Assignability vs. equality at the type level: `extends` means "is assignable to," not "equals."

**Handle:** Build a small conditional-type toolkit — `UnwrapPromise<T>`, `ElementType<T>` (the element type of an array), and a `DeepReadonly<T>` that recurses through nested objects — each using `infer` and/or recursion. Demonstrate distribution by showing how a naive `IsNever<T>` misbehaves when `T` is a union, then fix it with the tuple-wrap trick.

---

## Rung 7 · [Advanced] Template Literal Types and String-Level Programming

**Cluster:** Template literal types to construct and constrain string types (`` `on${Capitalize<E>}` ``). The intrinsic string-manipulation types: `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize`. Pattern-matching string types with `infer` inside a template literal to parse at the type level — splitting a path, extracting route parameters, parsing a dot-notation key. Combining template literals with mapped-type key remapping to generate derived key sets. Realistic applications (typed event-name maps, typed route params, CSS-property unions) and the readability and maintenance cost when these become too clever.

**Handle:** Write a `RouteParams<T extends string>` that extracts a record of parameter names from a path pattern like `"/users/:id/posts/:postId"`, yielding `{ id: string; postId: string }`, using template-literal `infer` and recursion. Then add one sentence on when this kind of type earns its weight versus when a plain typed config object is the better call.

---

## Rung 8 · [Expert] JS Interop, Declaration Files, and Boundary Narrowing

**Cluster:** Living at the edges of the type system. Declaration files (`.d.ts`), ambient declarations (`declare module`, `declare global`), module augmentation and global augmentation, and how `@types` packages provide types for untyped JS libraries. Typing or wrapping an untyped dependency. User-defined type guards (`function isUser(x: unknown): x is User`) and assertion functions (`function assertUser(x: unknown): asserts x is User`) to safely narrow `unknown` values arriving from I/O — JSON parsing, network responses, `localStorage`. Why the compiler trusts your guard completely — meaning the guard must actually be correct. Type-only imports and exports (`import type`) and `isolatedModules` compatibility.

**Handle:** Author a `.d.ts` that types a small untyped JS library (or augments an existing module's types), then write a validated I/O boundary: a type guard `isUser(x: unknown): x is User` plus an assertion function that throws on bad input, with downstream code correctly narrowed without any casts. Note where you would reach for a runtime validation library (zod, valibot, arktype) instead of a hand-written guard.

---

## Rung 9 · [Expert] tsconfig, Strictness Flags, and Project Architecture

**Cluster:** Owning the compiler configuration. The `strict` family and what each flag buys in practice — `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes` (and why parameter bivariance is unsound), `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, and related options. Flag defaults shift between TypeScript versions, so always verify current documentation rather than relying on memory. Module resolution: `module`, `moduleResolution`, and `target` interplay; ESM vs. CJS interop; path aliases; project references and composite builds for monorepos. `declaration` output for publishing a library. Bundler-driven transpilation and `isolatedModules` / `verbatimModuleSyntax`. Migration strategy: enabling strictness incrementally in a large codebase without a flag day.

**Handle:** Write and comment a `tsconfig.json` for a strict library that emits declaration files, then describe a staged plan to migrate a legacy `any`-heavy codebase to `strict` — naming which flag you would enable first, how you would contain the resulting error fan-out without blocking the team, and what tooling (type-coverage reporters, `@ts-ignore` audits) you would lean on.

---

## Rung 10 · [Master] Type-Level Architecture: Modeling, Limits, and Leadership

**Cluster:** Synthesis and judgment. Domain modeling with the type system: making illegal states unrepresentable, branded/nominal types for validated IDs and domain values, builder and fluent-API typing, and inference-driven library APIs (the `as const` + generic-inference pattern). The hard limits of type-level programming: recursion-depth ceilings, instantiation-explosion and its compile-time and editor-performance costs, error-message legibility, and knowing when a type is too clever to maintain. The central tradeoff the whole ladder circles: inference vs. explicitness — where to let types flow and where to pin them for readable code, stable public APIs, and actionable error messages. Leading TypeScript decisions: setting team conventions, reviewing others' types, and choosing between runtime validation and compile-time guarantees.

**Handle:** Design the public type surface of a small library that makes at least one class of misuse a compile error — for example, branded validated IDs that prevent raw strings from being passed where a `UserId` is expected, or a builder that cannot call `.build()` until all required fields have been set — keeping call-site inference clean. Then write a short architectural decision record covering: one place you deliberately chose explicit types over inference, one place you stopped short of a clever type for maintainability or performance reasons, and your personal rule for when a runtime validator must back a compile-time type.
