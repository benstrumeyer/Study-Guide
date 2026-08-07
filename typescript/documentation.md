# TypeScript — Reference

> Original reference written to mirror the scope of this skill's lesson ladder. Authoritative source: TypeScript Handbook (https://www.typescriptlang.org/docs/handbook/intro.html).

## What TypeScript is

TypeScript is a structurally-typed superset of JavaScript that compiles (erases) to plain JS. Types exist only at build time — there is **no runtime type information**, which is why you validate external data with runtime checks (Zod, manual guards) rather than trusting a cast. "Structural" means compatibility is by shape, not by name: any object with the right members satisfies an interface, regardless of declared lineage (duck typing, enforced).

## The type primitives and annotations

Beyond `string`/`number`/`boolean`/`null`/`undefined`/`symbol`/`bigint`, the key special types are: `any` (opts out of checking — avoid), `unknown` (top type, must be narrowed before use — the safe `any`), `never` (bottom type, for unreachable code and exhaustiveness), and `void` (no useful return). Prefer `unknown` over `any` at boundaries.

```mermaid
flowchart TD
    Q{Why is the type<br/>uncertain or empty?} -->|External data you must inspect| UK["unknown — narrow before use"]
    Q -->|Opting out of checking entirely| AN["any — unchecked, tech debt"]
    Q -->|This code path cannot happen| NV["never — unreachable / exhaustiveness"]
    Q -->|Function returns nothing useful| VD["void"]
```

**Takeaway: reach for `unknown` at boundaries, `never` to prove exhaustiveness — `any` silently disables the compiler.**

Arrays (`T[]` or `Array<T>`), tuples (`[string, number]`), and object literal types form the basics. Use `readonly` and `as const` to lock values and get the narrowest literal types.

## Interfaces vs type aliases

Both describe object shapes. `interface` supports declaration merging and `extends`, and is conventional for public object/class contracts. `type` aliases can name unions, intersections, primitives, tuples, and mapped/conditional types — anything. Modern guidance: use `interface` for objects you might extend, `type` for unions and computed types; don't agonize, they overlap heavily.

## Unions, intersections, and narrowing

Union `A | B` is "one of"; intersection `A & B` is "both at once." The compiler's control-flow analysis **narrows** unions inside branches: `typeof`, `instanceof`, `in`, truthiness, equality, and user-defined type guards (`x is Cat`) all refine the type. Discriminated unions — a shared literal `kind` field — are the workhorse for modeling states; a `switch` over the discriminant plus a `never` default gives compile-time exhaustiveness (add a case, get an error until you handle it).

## Generics

Generics parameterize types over types: `function first<T>(xs: T[]): T | undefined`. Constraints (`<T extends { id: string }>`) limit and inform inference. Default type params and `keyof`/indexed access (`T[K]`) let you write precise utility signatures. The mental model: generics preserve the *relationship* between inputs and outputs that `any` would destroy.

## The utility and type-operator toolkit

Know the built-ins: `Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `Exclude`, `Extract`, `NonNullable`, `ReturnType`, `Parameters`, `Awaited`. Under them sit the operators that build your own: **mapped types** (`{ [K in keyof T]: ... }`), **conditional types** (`T extends U ? X : Y`) with `infer` to capture pieces, and **template literal types** for string-shaped APIs. Distributive conditionals over unions are a common source of both power and surprise.

## Functions and `this`

Parameters can be optional (`?`), defaulted, or rest. Overload signatures declare multiple call shapes above one implementation. Function type compatibility is **bivariant for methods but contravariant in parameters** under `strictFunctionTypes` — a callback accepting a wider type is assignable where a narrower one is expected. You can type `this` as a fake first parameter.

## Classes

TS adds `public`/`private`/`protected`/`readonly` modifiers, parameter properties (declare-and-assign in the constructor), `abstract` members, and `#private` true-private fields (runtime-enforced, from JS). Prefer composition and interfaces over deep inheritance.

## Configuration that matters

`strict: true` is non-negotiable for new code — it turns on `strictNullChecks` (null/undefined are not silently assignable), `noImplicitAny`, `strictFunctionTypes`, and more. Other high-value flags: `noUncheckedIndexedAccess` (array/index access yields `T | undefined`), `exactOptionalPropertyTypes`, `noImplicitReturns`. `module`/`moduleResolution` should match your bundler/runtime (`bundler` or `nodenext`). `isolatedModules` keeps you compatible with single-file transpilers (esbuild/swc).

## Declaration files and module typing

`.d.ts` files describe the types of JS with no implementation; `@types/*` packages from DefinitelyTyped cover untyped libraries. Use `declare module` for ambient modules and module augmentation to extend third-party types.

## Staff-level judgment

Make illegal states unrepresentable (model with unions, not booleans-and-optionals). Push types to the boundary and let inference flow inward — over-annotating internals is noise. Treat `any` as tech debt and `as` casts as assertions you're personally vouching for. Validate untrusted input at runtime; the compiler can't protect you from data it never saw.
