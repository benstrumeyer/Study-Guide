# TypeScript — Typing JavaScript at Scale: Dictionary

> Exhaustive, alphabetically sorted glossary of TypeScript terms of art.
> Definitions are plain-language. Brief inline examples appear where they clarify meaning.
> Version-specific limits (e.g. exact recursion depth) change release-to-release — verify against current TypeScript release notes.

---

## @types / DefinitelyTyped

**@types** packages (e.g. `@types/lodash`) are community-maintained type declaration files published to npm under the `@types` scope and sourced from the **DefinitelyTyped** GitHub repository. Installing one gives TypeScript type information for a JavaScript library that ships without its own `.d.ts` files. TypeScript automatically picks them up from `node_modules/@types` without any extra configuration (unless `types` or `typeRoots` is set in `tsconfig.json`).

---

## Ambient Declaration

An **ambient declaration** describes a type or value that exists at runtime but whose implementation is provided externally (e.g. a global from a CDN script, or a native browser API). Written with the `declare` keyword — `declare const __VERSION__: string;` — it tells the compiler "trust me, this exists" without emitting any JavaScript. Ambient declarations live in `.d.ts` files or in `declare global {}` blocks.

---

## `any`

**`any`** is TypeScript's escape hatch type: a value of type `any` is assignable to and from every other type, and the compiler skips all type checking on it. Using `any` is effectively opting out of TypeScript's safety guarantees for that value. Prefer `unknown` when the shape is genuinely unknown, because `unknown` forces you to narrow before use.

---

## `as const` Assertion

**`as const`** is a type assertion that freezes an expression to its narrowest possible literal types and marks all properties `readonly`. `const palette = ['red', 'green'] as const` produces type `readonly ['red', 'green']` instead of `string[]`. It is the standard way to derive a union of known string literals from an array without a separate `type` declaration.

---

## Assertion Function

An **assertion function** is a function annotated with `asserts condition` (or `asserts value is T`) in its return type. When the function returns normally the compiler treats the assertion as proven; if the condition is false the function is expected to throw. Example: `function assert(v: unknown): asserts v is string { if (typeof v !== 'string') throw new Error(); }`. Unlike a type guard, an assertion function does not return a boolean — it either throws or narrows in-place.

---

## `Awaited<T>`

**`Awaited<T>`** recursively unwraps `Promise`-like types, mirroring what `await` does at runtime. `Awaited<Promise<Promise<number>>>` resolves to `number`. It is the canonical way to express the resolved value type of an async function or to strip promise wrappers in generic utility types.

---

## Branded Type

A **branded type** (also called a nominal brand) is a structural type that has been made nominally distinct by intersecting it with a unique phantom property. Because TypeScript uses structural typing, `type UserId = string` and `type PostId = string` are interchangeable — branding prevents that. See also: *nominal brand*, *make illegal states unrepresentable*.

---

## Composite Build

A **composite build** is a TypeScript project (a `tsconfig.json` with `"composite": true`) that participates in incremental multi-package compilation via `tsc --build`. Composite mode requires `declaration: true` and generates a `.tsbuildinfo` file so the compiler can skip unchanged sub-projects. It is the foundation of *project references*.

---

## Conditional Type

A **conditional type** takes the form `T extends U ? TrueType : FalseType` and selects between two types depending on whether `T` is assignable to `U`. They enable type-level branching and are often combined with `infer` to extract sub-types. When `T` is a bare type parameter the conditional distributes over union members (see *distributive conditional type*).

---

## Control-Flow Analysis

**Control-flow analysis (CFA)** is the compiler's ability to track which types a variable can hold at each point in the code based on the branching structure of `if`, `switch`, `while`, `return`, `throw`, etc. After `if (x === null) return;`, TypeScript knows `x` is non-null for the rest of the block. CFA drives *type narrowing* and makes *type guards* useful.

---

## Declaration File (.d.ts)

A **declaration file** (extension `.d.ts`) contains only type information — interfaces, type aliases, function signatures, class shapes — with no runtime JavaScript. The compiler uses declaration files to understand the public API of compiled TypeScript packages or untyped JavaScript libraries. They are generated automatically when `declaration: true` is set in `tsconfig.json`.

---

## Declaration Merging

**Declaration merging** is TypeScript's rule that multiple declarations of the same name in the same scope are merged into a single entity. Interfaces with the same name merge their members; a `namespace` can merge with a class or function to add static members; a `module` declaration can be augmented from another file. Type aliases and `const`/`let`/`var` do not merge.

---

## Default Type Parameter

A **default type parameter** gives a generic a fallback type when the caller does not supply one: `type Box<T = string> = { value: T }`. `Box` without a type argument becomes `Box<string>`. Defaults follow the same left-to-right ordering rules as function parameter defaults.

---

## DefinitelyTyped

See *@types / DefinitelyTyped*.

---

## Discriminated Union

A **discriminated union** (also called a *tagged union*) is a union of object types where every member shares a common literal-typed property (the *discriminant* or *tag*). TypeScript's control-flow analysis uses the discriminant to narrow the type inside `switch` or `if` branches. Example: `type Shape = { kind: 'circle'; radius: number } | { kind: 'square'; side: number }` — checking `shape.kind === 'circle'` narrows `shape` to the circle variant.

---

## Distributive Conditional Type

A **distributive conditional type** occurs when a bare (unwrapped) type parameter is used in the checked position of a conditional type. TypeScript distributes the conditional over each member of a union: `type ToArray<T> = T extends any ? T[] : never` applied to `string | number` yields `string[] | number[]`. Wrapping the parameter in a tuple — `[T] extends [any]` — disables distribution.

---

## ESM / CJS Interop

**ESM/CJS interop** refers to the set of rules (and TypeScript compiler options like `esModuleInterop` and `allowSyntheticDefaultImports`) that govern how ES Module `import` syntax interacts with CommonJS `require`-style modules. Without `esModuleInterop`, importing a CJS default export requires `import * as foo from 'foo'`. With it, `import foo from 'foo'` works. The correct behavior depends on the runtime and bundler; TypeScript's `moduleResolution` and `module` settings must match the target environment.

---

## Excess Property Check

An **excess property check** is a special rule that fires when an object literal is assigned directly to a typed location (variable, function argument, return value). TypeScript rejects properties not declared in the target type: `const x: { a: number } = { a: 1, b: 2 }` is an error. The check does not apply to variables assigned first and then passed — that distinction catches a common class of typos at the point of construction rather than silently discarding data.

---

## `exactOptionalPropertyTypes`

**`exactOptionalPropertyTypes`** is a strict-mode compiler flag that distinguishes between a property being absent and a property explicitly set to `undefined`. With it enabled, `{ x?: number }` means the key `x` may be missing entirely, but assigning `{ x: undefined }` is a type error. Without the flag (the default), `undefined` and absence are treated identically for optional properties.

---

## `Exclude<T, U>`

**`Exclude<T, U>`** is a built-in utility type that removes from union `T` any member assignable to `U`. `Exclude<'a' | 'b' | 'c', 'a'>` produces `'b' | 'c'`. It is the dual of `Extract`.

---

## `Extract<T, U>`

**`Extract<T, U>`** keeps only the members of union `T` that are assignable to `U`. `Extract<string | number | boolean, number | boolean>` produces `number | boolean`. It is the dual of `Exclude`.

---

## Exhaustiveness Checking

**Exhaustiveness checking** is the practice of ensuring a `switch` or `if-else` chain handles every member of a discriminated union. The idiom is to assign the narrowed remainder to `never` in the default branch: `const _: never = shape;` — if a new variant is added to the union and the branch is not updated, the compiler errors because the new variant is not assignable to `never`.

---

## Generic Constraint

A **generic constraint** limits the set of types a type parameter may be instantiated with, using `extends`: `function first<T extends { length: number }>(arr: T): number`. The constraint lets you safely access `.length` on `T` inside the function. Without a constraint, TypeScript only permits operations valid on every possible type.

---

## Generic Type Parameter

A **generic type parameter** is a placeholder (conventionally `T`, `K`, `V`, etc.) declared in angle brackets on a function, class, interface, or type alias. It is substituted with a concrete type at each call site or instantiation: `function identity<T>(x: T): T { return x; }`. Generics enable writing type-safe code that works across many types without sacrificing precision.

---

## Global Augmentation

**Global augmentation** adds or extends declarations on the global scope from within a module file using `declare global { ... }`. This is the correct way to add a property to `Window`, `Array.prototype`, or other global objects when writing a library that modifies globals. The file must be a module (contain at least one `import` or `export`) for the `declare global` syntax to be available.

---

## Index Signature

An **index signature** declares that an object may have any number of properties with keys of a given type: `{ [key: string]: number }`. It means "for any string key, the value is a number." Index signatures widen property access — TypeScript cannot know which keys exist, so it cannot apply *excess property checks* or catch misspelled keys. `noUncheckedIndexedAccess` tightens this by adding `undefined` to the return type of every indexed read.

---

## Indexed Access Type

An **indexed access type** (lookup type) retrieves the type of a property by key: `type Age = Person['age']`. The key can be a union — `Person['name' | 'age']` — or `keyof T` to get the union of all property value types. It is the type-level equivalent of `obj[key]`.

---

## `infer` Keyword

The **`infer`** keyword appears only inside conditional types and introduces a type variable that TypeScript infers from the matched position. `type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never` captures the return type of a function in `R`. `infer` is what makes conditional types powerful for type introspection.

---

## Instantiation Depth Limit

TypeScript imposes an **instantiation depth limit** on recursive type expansion to prevent infinite loops in the type checker. When a recursive generic or conditional type nests beyond a threshold (the exact number changes across releases — check current docs), the compiler emits "Type instantiation is excessively deep and possibly infinite." This guards compile-time performance but means some deeply recursive types must be restructured or capped.

---

## Interface

An **interface** is a named structural contract describing the shape of an object, class, or function. Interfaces support extension (`extends`), *declaration merging*, and are open for augmentation from any file. They compile away entirely — no runtime footprint. The practical differences between an `interface` and a `type` alias for an object are subtle; the main ones are that interfaces merge and type aliases support more complex type expressions (unions, conditionals, mapped types at the top level).

---

## Intersection Type

An **intersection type** (`A & B`) produces a type that satisfies both `A` and `B` simultaneously — the value must have all members of both. For objects it combines their properties. For primitives, `string & number` is `never` because no value can be both. Intersection is commonly used for *branded types* and for mixing-in multiple interfaces.

---

## Intrinsic String Type

TypeScript provides a set of **intrinsic string manipulation types** — `Uppercase<S>`, `Lowercase<S>`, `Capitalize<S>`, `Uncapitalize<S>` — that operate on string literal types at the type level. They are implemented directly in the compiler (hence "intrinsic") and enable transformations like converting `'hello'` to `'Hello'` in a type expression, most commonly inside *template literal types*.

---

## `isolatedModules`

**`isolatedModules`** is a compiler flag that requires each file to be independently transpilable without cross-file type information. This matches the constraint imposed by single-file transpilers like Babel, esbuild, and SWC. Under `isolatedModules`, re-exporting a type without the `type` modifier is an error because the transpiler cannot tell it is type-only. See also *verbatimModuleSyntax*, which supersedes it in modern configs.

---

## `import type`

**`import type`** is an import that is guaranteed to be erased at runtime — it only carries type information. `import type { Foo } from './foo'` ensures `Foo` is never emitted as a value import. This matters for *isolatedModules* compatibility, circular-dependency avoidance, and clarity about intent. TypeScript also supports `import { type Foo }` (inline `type` modifier on individual named imports).

---

## Key Remapping

**Key remapping** in a mapped type uses the `as` clause to transform the output key: `` type Getters<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] } ``. The remapped key can be any template literal type or conditional expression, and mapping to `never` filters that key out entirely. Key remapping was introduced to enable more expressive transformations without needing intermediate types.

---

## `keyof`

**`keyof T`** produces a union of the known public property keys of type `T`. For `{ a: number; b: string }` it yields `'a' | 'b'`. When combined with *indexed access types* and *generics*, `keyof` is the backbone of most object-transformation utility types like `Pick` and `Record`. `keyof any` is `string | number | symbol`.

---

## Literal Type

A **literal type** is a type that represents exactly one specific value rather than a whole category. `'red'`, `42`, `true`, and `null` are all literal types. Literal types are the building blocks of *discriminated unions* and *branded types*. Without `as const`, variable initializers are widened to their base type (`string` instead of `'red'`) — see *type widening*.

---

## Make Illegal States Unrepresentable

**Make illegal states unrepresentable** is a design principle (borrowed from functional programming, popularized in TypeScript by the phrase's use in talks and blog posts) that says to encode your domain model so that the type system physically cannot represent an invalid combination of state. Instead of `{ isLoading: boolean; data: T | null; error: Error | null }` (nine combinations, most invalid), use a discriminated union `{ status: 'loading' } | { status: 'ok'; data: T } | { status: 'error'; error: Error }`.

---

## Mapped Type

A **mapped type** iterates over the keys of another type to produce a new object type: `` type Readonly<T> = { readonly [K in keyof T]: T[K] } ``. The iteration variable `K` ranges over whatever union is specified after `in`. Mapped types can add or remove `readonly` and `?` modifiers, remap keys, and transform value types, making them the primary building block for most utility types.

---

## Modifier (readonly / optional)

In TypeScript, **modifiers** on object members and mapped types are:
- **`readonly`**: the property cannot be reassigned after initialization.
- **`?`** (optional): the property may be absent (its type is implicitly unioned with `undefined` unless `exactOptionalPropertyTypes` is on).

In a mapped type, `+` adds and `-` removes a modifier: `{ -readonly [K in keyof T]-?: T[K] }` produces a fully required, mutable version of `T` (the shape of `Required<T>`).

---

## Module Augmentation

**Module augmentation** extends an existing module's exported types from another file. The pattern is `declare module 'some-library' { interface Foo { newProp: string } }` inside a module file. This is how libraries like Express allow downstream code to add properties to `Request` without forking the type definitions. The file performing augmentation must itself be a module.

---

## `moduleResolution`

**`moduleResolution`** tells the TypeScript compiler which algorithm to use when resolving `import` paths to files. Key modes include `node` (classic Node.js `require` algorithm, legacy), `node16`/`nodenext` (modern Node.js ESM + CJS dual-mode resolution), and `bundler` (mimics what bundlers like Vite/webpack do). Getting this wrong leads to "cannot find module" errors or shipping the wrong types for dual-package libraries. Always match this setting to your runtime and build tool.

---

## `never`

**`never`** is the bottom type — the type of values that can never exist. A function that always throws or loops forever returns `never`. A union of `never` with anything is that thing (`never | string` is `string`). `never` is what remains after narrowing has eliminated every possibility, making it the basis for *exhaustiveness checking*.

---

## `noImplicitAny`

**`noImplicitAny`** is a compiler flag (included in `strict`) that errors when TypeScript would otherwise silently infer `any` for a parameter, variable, or property because there is insufficient context to infer a specific type. It forces explicit annotations in ambiguous positions and is the single most impactful flag for catching type-safety regressions in lightly annotated codebases.

---

## Nominal Brand

A **nominal brand** is the phantom property used to make a *branded type* distinct. By convention it is often a `unique symbol` or a nested namespace: `type UserId = string & { readonly __brand: 'UserId' }`. The brand property never exists at runtime; it is erased along with all other types. The compiler enforces it at compile time, preventing a raw `string` from being passed where a `UserId` is required.

---

## Nominal Typing

**Nominal typing** is a type compatibility model where two types are only compatible if they share the same name or declaration — as in Java, C#, or Swift. TypeScript does not use nominal typing by default (it uses *structural typing*), but *branded types* simulate it for cases where identity matters more than shape.

---

## `noUncheckedIndexedAccess`

**`noUncheckedIndexedAccess`** is a compiler flag that adds `undefined` to the type returned by any indexed read (`arr[i]`, `obj[key]`). Without it, `string[]` indexed at any position returns `string`, hiding potential out-of-bounds reads. With it, `arr[0]` is `string | undefined`, forcing you to check before use. This flag is not part of `strict` and must be enabled separately.

---

## `Omit<T, K>`

**`Omit<T, K>`** produces a type with all properties of `T` except those in union `K`. `Omit<User, 'password' | 'salt'>` gives a safe public-facing user type. It is the complement of `Pick`. Internally, `Omit` is defined as `Pick<T, Exclude<keyof T, K>>`.

---

## Parameter Bivariance

**Parameter bivariance** is a (now mostly legacy) behavior where TypeScript treated method parameters as both covariant and contravariant simultaneously, allowing unsound assignments for the sake of practical compatibility with common patterns like `Array.prototype.forEach`. With `strictFunctionTypes` enabled, function-typed properties written as arrow functions (`prop: (x: T) => void`) are checked contravariantly (the correct rule). Methods written with shorthand syntax (`method(x: T): void`) retain bivariant checking for backward compatibility.

---

## `Partial<T>`

**`Partial<T>`** produces a type with all properties of `T` made optional. `Partial<User>` is useful for update/patch operations where only some fields are provided. Internally it is `{ [K in keyof T]?: T[K] }`.

---

## `Pick<T, K>`

**`Pick<T, K>`** produces a type containing only the properties of `T` whose keys are in union `K`. `Pick<User, 'id' | 'name'>` is a lightweight identity object. It is the complement of `Omit`.

---

## Project References

**Project references** link multiple `tsconfig.json` files so that `tsc --build` can compile a monorepo or multi-package workspace incrementally, only recompiling projects whose inputs changed. Each referenced project must have `composite: true`. The feature replaces ad-hoc `paths`-based hacks and enables fast, correct incremental builds at scale.

---

## `Record<K, V>`

**`Record<K, V>`** produces an object type whose keys are the members of union `K` and whose values are `V`. `Record<'north' | 'south', number>` is equivalent to `{ north: number; south: number }`. For dynamic string keys, `Record<string, V>` is cleaner than writing an index signature by hand.

---

## Recursive Type

A **recursive type** is a type alias or interface that references itself in its own definition. `type JSONValue = string | number | boolean | null | JSONValue[] | { [key: string]: JSONValue }` is a classic example. TypeScript supports recursive types in most positions; deeply recursive generics can hit the *instantiation depth limit*.

---

## `ReturnType<T>`

**`ReturnType<T>`** extracts the return type of function type `T`. `ReturnType<() => string>` is `string`. It is implemented as `T extends (...args: any) => infer R ? R : any` and is the canonical example of using `infer` in a utility type.

---

## `strictFunctionTypes`

**`strictFunctionTypes`** (part of `strict`) enables contravariant checking of function parameter types for arrow-style function properties, catching a class of unsound assignments that bivariant checking misses. A callback that accepts `Animal` should not be usable where one accepting `Dog` is required, because the caller might pass a `Cat`. This flag enforces that rule.

---

## `strictNullChecks`

**`strictNullChecks`** (part of `strict`) makes `null` and `undefined` their own distinct types rather than assignable to everything. Without it, `null` can be silently assigned to `string`, hiding a billion-dollar class of bugs. With it, you must explicitly include `null` or `undefined` in a union type if a value can be absent, and you must narrow before dereferencing.

---

## Structural Typing

**Structural typing** (also called "duck typing" in the type-system literature) is TypeScript's default compatibility model: two types are compatible if one has at least all the properties of the other, regardless of their names or declarations. A value of type `{ x: number; y: number }` is assignable to `{ x: number }` because it has the required shape. This contrasts with *nominal typing*.

---

## Tagged Union

See *discriminated union*. "Tagged union" emphasizes the discriminant property as a "tag" field.

---

## Template Literal Type

A **template literal type** uses backtick syntax at the type level to construct new string literal types by interpolation: `` type EventName<T extends string> = `on${Capitalize<T>}` ``. Combined with mapped types and `keyof`, template literal types enable generating entire families of event-handler or getter types from a base object type.

---

## Type Alias

A **type alias** (declared with `type`) gives a name to any type expression — primitives, unions, intersections, tuples, mapped types, conditional types. Unlike an interface, a type alias cannot be reopened for declaration merging and can describe non-object types directly. The practical rule of thumb: prefer interfaces for public API shapes (they produce better error messages for objects) and type aliases for everything else.

---

## Type Erasure

**Type erasure** is the process by which TypeScript types are removed when compiling to JavaScript. The emitted `.js` file contains no type annotations, interfaces, or generic parameters — they exist only at compile time. This means types have zero runtime cost but also zero runtime presence; `instanceof` checks against interfaces are impossible, and runtime type discrimination requires *discriminated unions* or explicit runtime tags.

---

## Type Guard

A **type guard** is any expression or function that narrows a type within a conditional block. The built-in guards are `typeof`, `instanceof`, `in`, and equality checks against literal values. Custom logic can be expressed as *user-defined type guards*. TypeScript's *control-flow analysis* recognizes guards and updates the inferred type of a variable in each branch.

---

## Type Inference

**Type inference** is the compiler's ability to determine a type automatically without an explicit annotation. TypeScript infers variable types from their initializers, function return types from `return` statements, and generic type parameters from call-site arguments. Good TypeScript style lets inference do the heavy lifting and adds explicit annotations only where inference would be wrong, overly wide, or unclear.

---

## Type Narrowing

**Type narrowing** is the process by which TypeScript refines a wider type to a narrower one within a particular code path, based on *control-flow analysis* and *type guards*. After `if (typeof x === 'string')`, the type of `x` is `string` inside the block. Narrowing is what makes union types practical — you handle each member in its own branch with full type safety.

---

## Type Predicate

A **type predicate** is the return-type annotation of a *user-defined type guard*: `x is T`. The predicate syntax binds the narrowing result to the parameter named before `is`. Only one parameter may be narrowed per predicate. Example: `function isString(x: unknown): x is string { return typeof x === 'string'; }`.

---

## Type Widening

**Type widening** is the compiler's default behavior of inferring a broader type than the literal value that initialized a variable. `let x = 'hello'` infers `string`, not `'hello'`, because `x` can be reassigned to any string. `const x = 'hello'` infers `'hello'` because `const` cannot be reassigned. `as const` and explicit literal type annotations suppress widening where you need the narrow form.

---

## `typeof` Type Operator

The **`typeof` type operator** (as opposed to the JavaScript runtime `typeof`) queries the TypeScript type of a value-level identifier: `type Config = typeof defaultConfig`. This is distinct from `typeof` in an expression context; in a type position it always refers to the compile-time shape. Commonly used to derive a type from an existing const object, function, or class without manually writing its type out.

---

## Union Type

A **union type** (`A | B`) represents a value that may be of type `A` or type `B`. At the point of use, TypeScript requires you to handle (or narrow to) each constituent before accessing members that are not shared. Union types are the foundation of *discriminated unions* and are how TypeScript models optional values (`string | undefined`), nullable values (`string | null`), and heterogeneous APIs.

---

## `unknown`

**`unknown`** is the type-safe counterpart to `any`. A value of type `unknown` can receive anything, but you cannot perform any operations on it until you narrow it to a specific type via a type guard, assertion, or conditional check. Use `unknown` for values whose shape you genuinely do not know — API responses, parsed JSON, caught `catch` clause bindings — instead of `any`.

---

## User-Defined Type Guard

A **user-defined type guard** is a function that returns a *type predicate* (`param is T`) instead of `boolean`. Returning `true` tells TypeScript to narrow `param` to `T` in the truthy branch at every call site. Example: `function isError(e: unknown): e is Error { return e instanceof Error; }`. The compiler trusts the predicate unconditionally, so correctness is the author's responsibility.

---

## Utility Types

**Utility types** are a set of generic type helpers built into TypeScript's standard library (`lib.es5.d.ts` and related files) that cover the most common type transformations. The full list includes `Partial`, `Required`, `Readonly`, `Record`, `Pick`, `Omit`, `Exclude`, `Extract`, `NonNullable`, `Parameters`, `ConstructorParameters`, `ReturnType`, `InstanceType`, `Awaited`, `ThisParameterType`, `OmitThisParameter`, and `ThisType`. Each is defined using the same mapped/conditional type primitives available to user code.

---

## `verbatimModuleSyntax`

**`verbatimModuleSyntax`** is a modern compiler flag (introduced to supersede `isolatedModules` for most projects) that enforces that `import type` and `export type` be written exactly where the import/export is type-only. Under this flag, the compiler emits module syntax as-is — it does not rewrite imports — which makes output predictable for native ESM and single-file transpilers. Use it instead of `isolatedModules` in new projects unless your setup has a specific reason for the older flag.

---

## `Parameters<T>` *(bonus)*

**`Parameters<T>`** extracts the parameter types of a function type as a tuple. `Parameters<(a: string, b: number) => void>` is `[string, number]`. Useful for wrapping or proxying functions without manually repeating their signature.

---

## `Required<T>` *(bonus)*

**`Required<T>`** is the opposite of `Partial<T>` — it makes every optional property required by removing the `?` modifier: `{ [K in keyof T]-?: T[K] }`. Useful for asserting that a fully-populated object has been constructed from a partially-filled configuration.

---

## `Readonly<T>` *(bonus)*

**`Readonly<T>`** makes every property of `T` read-only at the type level: `{ readonly [K in keyof T]: T[K] }`. It does not deep-freeze nested objects — for deep immutability you need a recursive mapped type or a library like `ts-essentials`. At runtime, the object is still mutable; `Readonly` is a compile-time constraint only.

---

*Last updated: 2026-06-14. Verify version-specific behavior (instantiation depth limits, exact flag names, new utility types) against the official TypeScript release notes and handbook at typescriptlang.org.*
