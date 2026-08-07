# TypeScript — Typing JavaScript at Scale: The Full Ladder

TypeScript is a structural, erasable type layer bolted onto plain JavaScript. Every `.ts` file compiles down to `.js`; every type annotation, interface, generic bracket, and conditional type vanishes at compile time. The type system exists purely to catch mistakes before you run the code — it never changes what the code does once it runs. That single fact underlies everything in this lesson.

By the end of Level 10 you will be able to: annotate and infer types idiomatically; model exclusive states with discriminated unions the compiler checks exhaustively; derive types from runtime values instead of duplicating them; write generics that infer cleanly at call sites; read and reimplement the standard utility types; branch and extract at the type level with conditional types and `infer`; parse and construct string types; safely narrow untyped values at I/O boundaries; own a team's `tsconfig.json` and strictness migration; and design type surfaces that make entire classes of misuse impossible to compile — while knowing exactly when to stop.

The levels build strictly on each other. Level 1 gives you the structural mindset everything else depends on. Levels 2–3 give you the vocabulary for values and shapes. Level 4 parameterizes that vocabulary. Levels 5–7 show you the compiler's real "standard library" tools — mapped types, conditional types, template literals — culminating in the realization that `Partial`, `Pick`, `Omit`, `ReturnType`, and friends are not magic, they're patterns you now know how to write. Levels 8–9 take you to the edges: where types meet the untyped world, and where you own the compiler configuration itself. Level 10 is judgment — knowing when the type system should carry the weight and when it shouldn't.

## How to use this lesson

Read it top to bottom once for the shape of the whole arc, then treat each Level section as a standalone reference you can return to and interrogate out loud — ask "why does this work," "show me the failure case," "what's the pitfall here" for any concept. The Glossary at the end is your quick-lookup layer if a term resurfaces later and you want the crisp definition again.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Annotate and infer; understand structural typing and the `any`/`unknown`/`never` triad |
| 2 | Novice | Model exclusive states with literal types, unions, narrowing, and exhaustive discriminated unions |
| 3 | Novice | Shape objects with interfaces/type aliases; derive types with `keyof`, `typeof`, indexed access |
| 4 | Intermediate | Write generics that infer cleanly, with `extends` constraints tying parameters together |
| 5 | Intermediate | Write mapped types; understand every built-in utility type as one you could write yourself |
| 6 | Advanced | Branch and extract at the type level with conditional types and `infer`; handle distribution |
| 7 | Advanced | Construct and parse strings at the type level with template literal types |
| 8 | Expert | Safely cross the type/JS boundary: declaration files, type guards, assertion functions |
| 9 | Expert | Own `tsconfig.json`: strictness flags, module resolution, project architecture, migration |
| 10 | Master | Architect type surfaces that make misuse a compile error; know the system's hard limits |

---

## Level 1 · Annotations, Inference, and the Structural Mindset

**Capability:** You can type a plain function and explain why a structurally compatible object literal satisfies an interface it never explicitly referenced.

**Cluster:** what TypeScript is (a structural, erasable type layer); type annotations on variables/parameters/returns; primitives (`string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`); arrays, tuples, plain `object`; `any` vs `unknown` vs `never`; structural (duck) typing vs nominal typing; type inference.

### Teaching

Think of TypeScript's compatibility check like a restaurant kitchen inspecting a plate that comes back from the pass: nobody checks which chef made it, they check whether the plate has the right protein, sides, and sauce. TypeScript checks values the same way — it asks "does this have the right shape?", never "what was this declared as?" A value with `name: string` and `age: number` satisfies any type requiring those fields, whether it came from a class instance, an object literal, or a JSON parse. This is **structural typing** (duck typing), and it's the single most load-bearing idea in the language. Contrast this with **nominal typing** (Java, C#, Swift), where two types are compatible only if declared as the same or related type by name — TypeScript doesn't do this by default, though Level 10's branded types simulate it when you need it.

The second pillar is **type erasure**: `tsc` type-checks your code, then strips every annotation, interface, and generic bracket before emitting `.js`. The compiled output is indistinguishable from what you'd get writing plain JS by hand. This means types are a compile-time-only safety net — they catch wrong argument orders, misspelled properties, and missing branches before runtime, but they cannot protect you from data arriving from outside the type system's view (JSON, network responses, user input). That gap is exactly what Level 8 is about.

The third pillar is **inference**. TypeScript infers `const count = 0` as `number`, infers a function's return type from its `return` statement, and infers array element types from their literals. Idiomatic style annotates only at *boundaries* — function parameters and public return types — and trusts inference everywhere else. Over-annotating locals (`const sum: number = ...`) is noise, not safety.

Primitives map one-to-one to JS: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`. Under strict mode (always enable it), `null` and `undefined` are their own distinct types rather than silently assignable everywhere — this single behavior prevents a huge class of runtime crashes. Arrays are `T[]` or `Array<T>`; a **tuple** like `[string, number]` is a fixed-length array where each position has a specific, possibly different, type — useful for coordinates or method/URL pairs, but don't reach for one when a named-property object would read better.

The three escape-hatch types sit at the edges of the system and are easy to conflate:
- **`any`** turns off checking entirely — assignable to and from everything. Every time you see `any`, the compiler has stopped helping. Reserve it for genuine interop with untyped code, never as a reflex when you're stuck.
- **`unknown`** is the type-safe counterpart: anything can be assigned *to* it, but you can't do anything *with* it until you narrow it via a type guard or check. This is the correct type for "I have a value but don't know its shape yet" — `JSON.parse` results, `catch` bindings, webhook payloads.
- **`never`** is the bottom type — the type of values that cannot exist. A function that always throws returns `never`. It's what remains after a discriminated union has been fully narrowed, making it the mechanism behind exhaustiveness checking (Level 2).

One sharp edge worth knowing now: **excess property checking**. TypeScript generally permits extra properties on structurally-compatible values (`distance({x:3, y:4, label:"origin"})` is fine against a `Point` type). But when you assign a *fresh object literal* directly to a typed location, TypeScript additionally checks for properties the target type doesn't declare and errors — almost always because it's catching a typo. Route the same object through an intermediate `const` first and the excess-property check no longer applies, because a variable's inferred type could legitimately be wider. Don't reach for that workaround reflexively, though — read the error first; it's usually telling you something true.

**Prove it:** Take an untyped JS module — a handful of functions and an object — and add a minimal, correct set of annotations so it compiles under `tsc` with zero `any` and zero errors, letting inference handle everything it can. Then explain in one paragraph why a plain object literal satisfies a function expecting an interface it was never declared to implement.

---

## Level 2 · Literal Types, Unions, and Narrowing

**Capability:** You can model a `Result<T>`-style type as a discriminated union and write a function that exhaustively handles every branch, with the compiler statically guaranteeing you didn't miss one.

**Cluster:** literal types and widening; union types; control-flow analysis and narrowing guards (`typeof`, `instanceof`, equality, `in`, truthiness); discriminated (tagged) unions; exhaustiveness checking via `never`; `strictNullChecks`.

### Teaching

Most real-world state is inherently discrete — a network request is idle, loading, succeeded, or failed, never two of those at once. TypeScript's **literal types** let you say "this value is exactly `\"GET\"`, not just any `string`." With `const`, TypeScript infers the literal type automatically, because a `const` can never be reassigned so there's no risk in keeping it narrow; with `let`, TypeScript **widens** to the base type (`string`), because the variable could later hold anything. You can force narrowness on a `let` with an explicit annotation, or lock down a whole structure with **`as const`**, which also marks everything `readonly`.

A **union type** (`A | B`) says "this value is one of these." **Control-flow analysis (CFA)** is the compiler's ability to track, at each point in your code, which member of a union a variable must currently be, based on the checks that already ran. This is what makes narrowing possible: after `typeof x === "string"`, TypeScript knows `x` is `string` for the rest of that branch. The built-in narrowing guards are `typeof` (for primitives), `instanceof` (for class instances), equality checks against literals, the `in` operator (narrows by property presence), and truthiness/nullish checks. `strictNullChecks` is what makes this matter at all — without it, `null`/`undefined` are assignable everywhere and narrowing them away is meaningless; with it on, the compiler genuinely doesn't know if a value is present until you check.

Primitive-level narrowing works fine for scalars, but object unions need a different mechanism: the **discriminated union** (tagged union). Every member shares a property — the discriminant, conventionally `status`, `kind`, `type`, or `tag` — whose type is a distinct literal per member. A `switch` on the discriminant lets TypeScript narrow all the way down to the exact member inside each `case`, so `state.data` is available and typed only inside the `"success"` branch, not leaking into the others. This is the single most useful everyday pattern in typed TypeScript — it appears in React reducers, Redux slices, state machines, and API response modeling.

The workhorse safety net on top of discriminated unions is **exhaustiveness checking**. Write a helper `function assertNever(value: never): never { throw ... }` and call it in the `default` branch. Here's the mechanism: if every union member has been handled by a preceding `case`, the type remaining in `default` is `never` — the empty type — and passing `never` to `assertNever(value: never)` compiles fine. The moment you add a new variant to the union and forget to add its `case`, the type remaining in `default` is that new, unhandled member — not `never` — and the call to `assertNever` fails to compile. You get a hard compile error instead of a silent `undefined` at runtime. Never rely on "no default branch, and I definitely handled everything" — without a default, TypeScript treats the switch's return type as `string | undefined`, and three months later someone silently breaks it.

A subtlety worth carrying forward: TypeScript **widens** literal types by default in `let` declarations, object properties (`{color: "red"}` infers `{color: string}`), and inferred function return types. When a discriminant needs to stay literal — which it always does — either annotate explicitly or use `as const`. The rule of thumb: in union members and discriminant properties, always annotate or `as const`; never rely on bare inference.

Two classic gotchas: truthiness checks exclude `0`, `""`, and `false` along with `null`/`undefined` — if `0` is a valid, meaningful value, use an explicit `!== null` check instead of truthiness. And `typeof null === "object"` in JavaScript (a historical accident TypeScript faithfully models) — so a `typeof x === "object"` check on `string | null` actually narrows to `null`, which surprises people expecting it to mean "an object."

**Prove it:** Model an async-request state (`idle | loading | success | error`) as a discriminated union and write a render function that handles every case in an exhaustive `switch` whose `default` branch assigns the value to `never` — proving at compile time that every variant is covered, and failing to compile the moment a new variant is added without a matching `case`.

---

## Level 3 · Shaping Objects: Interfaces, Type Aliases, and Key Operators

**Capability:** Given a runtime config object, you can derive its key union and member types without duplicating declarations.

**Cluster:** interfaces vs. type aliases (declaration merging, expressive power); optional/`readonly`/index-signature members; intersection types (`&`); `keyof`, `typeof`, indexed access (`T[K]`); excess property checks revisited.

### Teaching

The core habit shift in this level is from *writing* types to *querying* types — deriving structure from something that already exists (a runtime object, another type) instead of restating it by hand and letting the two copies drift.

**Interfaces** are open, named object contracts: they support **declaration merging** (two `interface User {}` declarations with the same name in the same scope merge their members into one), and they participate naturally in `extends` chains. This is a deliberate extension point — it's how libraries let you add properties to `Window` or `Request` without forking the original declaration. **Type aliases** (`type`) name *any* type expression — unions, intersections, tuples, mapped types, conditional types — none of which interfaces can express at the top level. Type aliases are closed: once declared, they can't be reopened for merging. Practical rule: use `interface` for public contracts other code might extend; use `type` for everything else, especially unions and derived types.

Two modifiers apply to members in both: `?` (optional — the type becomes `T | undefined`) and `readonly` (compile-time-only immutability; the runtime object is not frozen unless you also call `Object.freeze`). **Index signatures** (`[key: string]: string`) describe objects with unknown-in-advance keys but a known value shape; the catch is that every *named* property in the same type must be assignable to the index signature's value type, which often forces the value type wider than you want — prefer `Record<string, V>` or a `Map` when the open-ended key space is only part of the shape.

**Intersection (`&`)** composes types so a value must satisfy both simultaneously — the type-level AND. It's how you build mixins (adding `Timestamped`, `SoftDelete`-style cross-cutting fields onto a domain type without touching the original declaration). The sharp edge: intersecting two primitives with no overlap (`string & number`) collapses to `never`, and intersecting two object types that declare the *same property name with incompatible types* also collapses that property to `never` — a strong signal something in your composition is wrong, not a bug to work around.

The three **query operators** are the heart of this level:

- **`typeof`** (in type position, not the JS runtime operator) lifts a runtime value's shape into a type: `type Config = typeof myObject`. Without `as const`, string/number literals in the object widen to `string`/`number`; with `as const`, you get the exact literal shape, `readonly` throughout — essential when you plan to derive further types from the object.
- **`keyof T`** produces the union of `T`'s known keys as literal types. Chained as `keyof typeof someObject`, it derives a key union directly from a runtime value, so it can never drift out of sync the way a hand-written union (`"host" | "port" | "debug"`) can when someone adds a field and forgets to update the union.
- **Indexed access (`T[K]`)** reads the type of a specific member: `Config["host"]`. When `K` is a union, indexed access distributes and gives you the union of the corresponding value types.

These three compose into the level's signature pattern: given `const config = {...} as const`, derive `type Config = typeof config`, derive `type ConfigKey = keyof Config`, then write `function getConfigValue<K extends ConfigKey>(key: K): Config[K]`. At each call site, TypeScript infers `K` from the literal argument, and the return type resolves to the *exact* value type for that key — not a widened union of all possible values. This generic accessor is the direct bridge into Level 4.

Excess property checks reappear here in more detail: they fire only on fresh object literals assigned directly to a typed location, not through an intermediate variable — and the correct response to hitting one is almost always to fix the literal or the type, not to reach for the intermediate-variable escape valve as a first move.

**Prove it:** Given a config object defined with `const`, derive its type with `typeof`, derive the union of valid keys with `keyof`, and write a `getConfigValue` accessor whose return type is `Config[K]` for the key `K` passed in — so every call site gets back the exact value type, not a widened union.

---

## Level 4 · Generics: Parameterizing Over Types

**Capability:** You can implement a type-safe `pick(obj, keys)` function whose return type is precisely `Pick<T, K>`, inferred at the call site.

**Cluster:** generic functions/interfaces/classes/type aliases; type parameter inference; constraints with `extends`; default type parameters; multi-parameter constraints (`<T, K extends keyof T>`); common generic mistakes (over-generic, over/under-constrained); generics vs. unions/overloads.

### Teaching

Generics are a copy shop's single copier that handles any document without needing to know what it says. Before generics, you either wrote a separate function per type (repetition) or reached for `any` (which shreds all structure — something comes out, but it's confetti). A **generic type parameter**, conventionally `T`, is a placeholder the compiler fills in per call site, and — this is the key difference from `any` — every place `T` appears in a signature must agree with every other place it appears. `any` is independently unchecked everywhere; `T` is a specific unknown held fixed across the whole signature.

**Type argument inference** does the mechanical work: `identity("hello")` — TypeScript looks at the argument, determines `T` must be `string` to make the types line up, and substitutes `string` throughout the rest of the signature and the return type. You almost never write `identity<string>("hello")` explicitly.

A bare `T` can be anything. Most useful generics need `T` to guarantee some capability, expressed with `extends`: `function getLength<T extends { length: number }>(value: T): number`. Read `extends` here as "must be *at least* this shape" — not "must equal this shape." The real power shows up when one type parameter constrains another: `function getProperty<T, K extends keyof T>(obj: T, key: K): T[K]`. Walk the inference mechanically: TypeScript infers `T` from the object argument, infers `K` from the key argument, checks `K` is actually in `keyof T`, then computes the return type `T[K]` — the *exact* value type for that specific key on that specific object, not `unknown` and not a union of every possible value type.

**Default type parameters** (`interface Box<T = string>`) supply a fallback when no argument is given and inference can't determine one — most useful on interfaces/type aliases that consumers use without spelling out type arguments; less useful on functions, where inference almost always fills the gap anyway. Generics aren't limited to functions — interfaces, type aliases, and classes all parameterize the same way, and in a generic class, `T` is fixed for the whole instance once constructed (`new Stack<number>()` can never later accept a `string`, which surprises people expecting heterogeneous storage — use `unknown[]` and narrow on the way out instead if you genuinely need that).

The signature artifact of this level is a constrained, fully-inferred `pick`:
```
function pick<T, K extends keyof T>(obj: T, keys: readonly K[]): Pick<T, K> {
  const result = {} as Pick<T, K>;
  for (const key of keys) result[key] = obj[key];
  return result;
}
```
The `{} as Pick<T, K>` cast is one of the rare *legitimate* type assertions — TypeScript can't verify a loop populates every required key via its own flow analysis on a dynamic key set, but the implementation is short and obviously correct, so the assertion isn't hiding a bug. `readonly K[]` on the parameter means callers can pass immutable arrays too, which is always the safer default for inputs.

Common failure modes, in order of how often you'll hit them: (1) an **unconstrained bare `T`** whose return type ends up `T[keyof T][]` — effectively a union of every value type, not the precise per-key type you wanted; the fix is nearly always a second `K extends keyof T` parameter. (2) **Over-constraining** — locking `T` to `Record<string, number>` when you only need "has numeric values," which rejects otherwise-valid mixed-shape callers. (3) **Under-constraining** — a constraint so loose (`T extends object`) that the function body needs an internal cast to do anything useful, which quietly lies to the compiler; the constraint should match exactly what the body needs. (4) Writing **explicit type arguments at every call site** — a signal your parameter order or constraints aren't set up to let inference solve for you; inferrable parameters should generally come first. (5) Reaching for a generic when the **output type is fixed regardless of input** — `function formatId<T extends string|number>(id:T):string` gains nothing over a plain union parameter, because the relationship between input and output type isn't actually being captured.

The over-engineering check for this whole level: if you're writing `pick` once, for one known shape, in a small script, just destructure — `{ name: user.name, role: user.role }` is shorter, immediately readable, and needs zero type machinery. Reach for the generic when you need it across many shapes or the key list is computed at runtime.

**Prove it:** Write a fully generic, constrained `pick<T, K extends keyof T>(obj: T, keys: K[]): Pick<T, K>` with type parameters inferred entirely from the call site — no explicit type arguments required anywhere. Then write one sentence identifying a case where adding a generic here would have been over-engineering.

---

## Level 5 · Mapped Types and the Built-in Utility Types

**Capability:** You can reimplement `Omit<T, K>` from scratch using `Pick` and `Exclude`, and explain every step.

**Cluster:** mapped types (`{ [K in keyof T]: ... }`); modifier add/remove (`+`/`-` on `readonly`/`?`); key remapping with `as`; homomorphic vs. non-homomorphic mapped types; the standard utility library (`Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `Exclude`, `Extract`, `NonNullable`, `Parameters`, `ReturnType`, `Awaited`).

### Teaching

Picture a stamp machine: feed in a type `T`, choose a die (mapped-type syntax), and out comes a transformed sheet with the same underlying keys. The critical realization this level delivers is that TypeScript's own utility types use *exactly* this syntax — nothing in `lib.es5.d.ts` is compiler magic you can't write yourself. This level sits at the junction of the structural mindset (Level 1) and parametric thinking (Level 4): mapped types let you derive a new shape from an existing one without repeating yourself.

The core syntax, `type MyMapped<T> = { [K in keyof T]: T[K] }`, has three moving parts: the **iteration clause** `[K in keyof T]` (`K` ranges over the key union `keyof T` produces — the mapped type's `for...of`), the **value type** `T[K]` (indexed access copying each property's type), and the outer `{}` producing the result object type. You can apply **modifiers** during the map: `?` adds optionality, `readonly` adds immutability, and a `-` prefix *removes* a modifier — `{ -readonly [K in keyof T]-?: T[K] }` strips both, which is precisely the shape of the built-in `Required<T>` with mutability restored. The `+` prefix is the explicit "add" form but is the default and almost never written.

A mapped type that iterates directly over `keyof T` is **homomorphic** — it automatically carries the source's `readonly`/`?` modifiers through unless you override them. `Partial`, `Required`, `Readonly`, `Pick`, and `Omit` are all homomorphic. A **non-homomorphic** mapped type iterates a manually-supplied union instead of `keyof T` — `Record<K, V>` is the canonical example — and produces plain properties with no modifiers inherited, since there's no single source `T` to inherit from.

**Key remapping** with `as` lets you rename the output key entirely: `{ [K in keyof T as \`get${Capitalize<string & K>}\`]: () => T[K] }` produces `getId`, `getName`, etc. Mapping a key to `never` filters it out of the result entirely — a clean way to drop keys during a transformation. The `string & K` intersection is required because `K`'s type is `string | number | symbol`, and template literals (Level 7) only accept string-shaped types.

The standard utility library breaks into two families. **Mapped-type-based**: `Partial<T>` (adds `?` to everything), `Required<T>` (removes `?`), `Readonly<T>` (adds `readonly`), `Pick<T, K>` (`{ [P in K]: T[P] }` — homomorphic over a constrained union), `Omit<T, K>` (defined as `Pick<T, Exclude<keyof T, K>>` — it composes `Pick` with a *conditional* type). **Conditional-type-based** (previewed here, fully explained in Level 6): `Exclude<T, U>`, `Extract<T, U>`, `NonNullable<T>`, `Parameters<F>`, `ReturnType<F>`, `Awaited<T>` — these use `T extends U ? X : Y` branching, not mapped-type iteration, because they operate on *whole types* (often unions or function signatures) rather than iterating object keys.

This level's artifact walks through reimplementing `Partial`, `Pick`, and `Omit` verbatim and proving interchangeability with the built-ins via mutual assignability checks, then writing an original — `Mutable<T>` (strip `readonly`: `{ -readonly [K in keyof T]: T[K] }`) or `Getters<T>` (key-remapped: `{ [K in keyof T as \`get${Capitalize<string & K>}\`]: () => T[K] }`).

The sharpest pitfalls: (1) forgetting that homomorphic mapped types **preserve source modifiers** — if you want an all-writable snapshot and `T` has `readonly` fields, you must explicitly strip them with `-readonly`, or they silently survive. (2) Reaching for `Record<keyof T, T[keyof T]>` when you actually want `Partial<T>` — the former collapses every value to the *union* of all value types, losing per-key precision. (3) `Omit` over a **union type** distributes unhelpfully — `Omit<A|B, "kind">` gives `{}`, not `{x:number}|{y:string}`, because `Omit` isn't itself distributive; the fix is a hand-written `DistributiveOmit<T,K> = T extends any ? Omit<T,K> : never`, a preview of Level 6's distribution mechanics. (4) Iterating `keyof T` inside a template-literal key remap without intersecting `string & K` first is a type error, since `K` may include `symbol`/`number`. (5) `Omit<T,K>` (removes *properties* from an object type) and `Exclude<T,U>` (removes *members* from a union type) are frequently and easily confused — they operate on entirely different kinds of type.

**Prove it:** Reimplement `Partial<T>`, `Pick<T, K>`, and `Omit<T, K>` from scratch using mapped types (plus `Exclude` inside `Omit`), prove your versions are interchangeable with the built-ins on a sample type, then write one original mapped type — for example a `Mutable<T>` that strips `readonly` from every property, or a `Getters<T>` that remaps each key to `getKey`.

---

## Level 6 · Conditional Types and `infer`

**Capability:** You can write `UnwrapPromise<T>` that recursively unwraps nested `Promise<Promise<T>>` to `T`.

**Cluster:** conditional types (`T extends U ? X : Y`); distributive conditional types; the tuple-wrap trick to suppress distribution; `infer` for capturing sub-types; nested/recursive conditional types; assignability (`extends`) vs. equality.

### Teaching

A **conditional type**, `T extends U ? X : Y`, is a customs inspector operating on types instead of luggage: "if `T` is assignable to `U`, resolve to `X`; otherwise `Y`." Crucially, `extends` here is **structural assignability, not equality** and not the class-inheritance keyword — it asks "is every value of type `T` also a valid value of type `U`?" `IsString<"hello">` is `"yes"` because `"hello"` is assignable to `string`; `IsString<string>` is *also* `"yes"`, because `string` is assignable to `string`. This one-directional relationship is the source of Pitfall 1 below.

**Distributive conditional types** are where most surprises and most power both live. When `T` in `T extends U ? X : Y` is a **naked type parameter** — appearing bare, not wrapped in `[]`, `{}`, or any container — TypeScript automatically distributes the conditional over each member of a union and unions the results: `IsString<string | number>` doesn't give one answer, it gives `IsString<string> | IsString<number>` = `"yes" | "no"`. This is exactly the mechanism that makes `NonNullable<T> = T extends null|undefined ? never : T` filter a union automatically without you enumerating its members — each member is tested independently, and `never` results drop out of the resulting union (recall from Level 1/2: `never | X` is just `X`).

Sometimes you want to test the union as a single unit instead. The canonical failure case is `IsNever<T> = T extends never ? true : false` — passing `never` itself distributes over the *empty* union (zero members), and the result is `never`, not `true`. The **tuple-wrap trick** fixes this: `[T] extends [never] ? true : false` — wrapping both sides in a one-element tuple makes `T` non-naked, which suppresses distribution and forces a single assignability test on the tuple as a whole. The same trick underlies a two-way `Equals<A,B>` check (`[A] extends [B] ? [B] extends [A] ? true : false : false`), which is the only reliable way to test type equality rather than one-directional assignability.

`infer` appears **only** inside a conditional type's `extends` clause and introduces a type variable the compiler binds by structurally matching: `T extends Promise<infer V> ? V : T` tries to match `T` against `Promise<something>`, and if it matches, binds that something to `V` for use in the true branch. You can use multiple `infer` positions in one clause (`(...args: infer Args) => infer Return`) to pull out several pieces of a structure at once, and conditional types can be **recursive**, referencing themselves in a branch to unwrap arbitrarily nested structures (`DeepUnwrapPromise<T> = T extends Promise<infer V> ? DeepUnwrapPromise<V> : T`). Recursion is capped by an **instantiation depth limit** the compiler enforces to prevent infinite loops — the exact threshold shifts across TypeScript releases, so verify current docs rather than relying on a specific number, but the practical implication is stable: very deep or mutually recursive types eventually need a depth-counter parameter, restructuring toward iteration, or a decision that the computation belongs at runtime instead.

An important limitation: conditional types over a **free type parameter inside a generic function body** are **deferred** — the compiler doesn't know which branch it's in until the caller supplies a concrete type, so you often need a cast (`value as UnwrapPromise<T>`) even after a correct `instanceof` runtime check, because the type-level and value-level computations are fundamentally separate. When you need runtime behavior driven by this kind of branching, overloads or type guards are usually a cleaner fit than leaning on the conditional type alone.

The level's toolkit artifact: `UnwrapPromise<T> = T extends Promise<infer V> ? V : T` (unwraps one layer only); `ElementType<T> = T extends readonly (infer E)[] ? E : never` (note: matching a *tuple* against this pattern infers the *union* of all its element types, not positional types — use indexed access like `T[0]` for that); the fixed `IsNever<T> = [T] extends [never] ? true : false`; and `DeepReadonly<T>`, which must test the **array branch before the object branch**, since arrays are objects in JS and testing `object` first would catch them and map over numeric indices/prototype methods incorrectly instead of producing a clean `ReadonlyArray`.

Pitfalls to internalize: `any` is special in a conditional — `any extends U ? X : Y` resolves to `X | Y`, both branches simultaneously, because the answer is genuinely unknowable; an unexpected union appearing where you expected one type is a strong hint `any` has leaked in somewhere upstream. And `infer` is syntactically restricted to the `extends` clause only — `type Broken<T> = Promise<infer V>` is a hard syntax error with no surrounding conditional to drive the match.

**Prove it:** Build a small conditional-type toolkit — `UnwrapPromise<T>`, `ElementType<T>` (the element type of an array), and a `DeepReadonly<T>` that recurses through nested objects — each using `infer` and/or recursion. Demonstrate distribution by showing how a naive `IsNever<T>` misbehaves when `T` is a union, then fix it with the tuple-wrap trick.

---

## Level 7 · Template Literal Types and String-Level Programming

**Capability:** Given a union of route strings like `"/users/:id/posts/:postId"`, you can write a type that extracts `{ id: string; postId: string }` as a parameter object.

**Cluster:** template literal types (`` `on${Capitalize<E>}` ``); intrinsic string types (`Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize`); `infer` inside template literals for string-level parsing; combining with mapped-type key remapping; realistic applications and their maintenance cost.

### Teaching

Everything in this level is a direct extension of Level 6's mechanism, applied to string structure instead of object/container structure — same branching, same `infer`, same distribution, same recursion, just matching against text patterns rather than shapes.

A **template literal type** concatenates *types* the way a JS template literal concatenates values at runtime: `` `Hello, ${Name}!` `` where `Name` is a literal type produces the literal type `"Hello, world!"`. When the interpolated type is a union, TypeScript **distributes eagerly** and produces the full cross-product: `` `${"left"|"right"}-${"top"|"bottom"}` `` yields all four combinations. This is mechanical and unconditional — for small unions it's fine; for large unions on multiple axes it can generate hundreds or thousands of literal members and visibly slow the compiler (Pitfall: **union explosion**).

TypeScript ships four **intrinsic string manipulation types** — `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize` — implemented directly in the compiler (not expressible in user-land TypeScript, hence "intrinsic"). They distribute over unions like everything else here: `` `on${Capitalize<"click"|"focus"|"blur">}` `` yields `"onClick"|"onFocus"|"onBlur"`, exactly React's synthetic-event naming convention.

`infer` inside a template literal pattern lets you **parse** a string type: `` T extends `${infer Protocol}://${infer Rest}` ? Protocol : never `` genuinely pattern-matches, at compile time, the same way a regex matches a runtime string. Because `infer` can capture a suffix, you can **recurse over the suffix** to walk a string token by token — the level's motivating pattern for parsing route paths, dot-notation keys, and delimited strings of unknown length. A concrete and important behavioral rule here: when multiple `infer` positions appear in one template literal pattern, TypeScript infers the **shortest possible match for early positions and the longest for the last** — `` `${infer A}/${infer B}` `` on `"a/b/c"` gives `["a", "b/c"]`, not `["a/b","c"]`. This "greedy-tail" behavior is consistent and exactly what you want for left-to-right recursive parsing once you know to expect it.

Combining **key remapping** (`as`, from Level 5) with template literals generates whole families of derived keys from a base type in one expression: `{ [K in keyof T as \`get${Capitalize<string & K>}\`]: () => T[K] }`. The `string & K` intersection is required because `keyof T` can include `symbol`/`number` members and template literals only accept string-shaped types.

The level's artifact, `RouteParams<T extends string>`, builds in three composed steps: (1) `ExtractFirstParam<T>` peels one `:param` token or literal segment off the front of a path string, returning a tuple of `[paramNameOrNever, remainingString]`; (2) `ParamNames<T>` recurses that helper to collect every param name into a union, terminating when the remaining string is empty; (3) `RouteParams<T> = { [K in ParamNames<T>]: string }` maps that union into a flat record. The payoff: `function navigate<T extends string>(path: T, params: RouteParams<T>)` — the compiler enforces at the call site that you supplied exactly the right param keys, with zero runtime schema and the caller never seeing the parsing machinery at all.

The lesson's central caution, restated as a rule: **the cleverness must be invisible to the caller.** If a template-literal type makes the call site cleaner, it earns its place; if the caller has to understand the parsing machinery to interpret an error message, it doesn't. `RouteParams<T>` earns its complexity specifically because routes are *open-ended*, defined by the library's user at call time — you cannot enumerate them in advance. If your set of valid strings is small and fixed, a plain union literal or a `satisfies`-checked config object is simpler, compiles faster, and is easier to read; reach for the recursive template-literal machinery only when the input space is genuinely unbounded.

Pitfalls beyond union explosion and greedy-tail surprises: recursive template literal types can hit the same **recursion depth limit** as Level 6's conditional types — the fix is the same (shallower patterns, or hand the job to a runtime validator like Zod/Valibot when the string length is truly unbounded). And when you expose a template-literal-derived type in a public signature, IDE tooltips will show the unresolved alias name rather than its expanded shape unless you force resolution with the **`Expand<T>` idiom** (`T extends infer O ? { [K in keyof O]: O[K] } : never`), which is worth reaching for anywhere a teammate will hover over the type and need to understand it immediately.

**Prove it:** Write a `RouteParams<T extends string>` that extracts a record of parameter names from a path pattern like `"/users/:id/posts/:postId"`, yielding `{ id: string; postId: string }`, using template-literal `infer` and recursion. Then add one sentence on when this kind of type earns its weight versus when a plain typed config object is the better call.

---

## Level 8 · JS Interop, Declaration Files, and Boundary Narrowing

**Capability:** You can write a correct, minimal type guard for a discriminated-union API response type and explain why the narrowing holds in the consuming code.

**Cluster:** declaration files (`.d.ts`); ambient declarations (`declare module`, `declare global`); module and global augmentation; `@types`/DefinitelyTyped; user-defined type guards (`x is T`); assertion functions (`asserts x is T`); why the compiler trusts guards unconditionally; type-only imports/exports; `isolatedModules`.

### Teaching

Every guarantee from Levels 1–7 is compile-time-only. At runtime your program is plain JavaScript with no memory of any interface, generic, or conditional type that shaped it. This level is about the two jobs you have at every point your code meets the outside world: writing the **manifest** (declaring what shape incoming data has) and actually **inspecting the cargo** (verifying it at runtime before you trust it).

A **declaration file** (`.d.ts`) contains only type information, no executable code — it answers "if I imported this JS module, what would its exports look like?" You author one in three situations: (1) typing an **untyped JS package** with no types at all, using `declare module "package-name" { ... }` to describe just the parts of the API you actually use (you don't need to type the whole library day one); (2) **module augmentation** — `declare module "existing-module" { interface Foo { newProp: string } }` inside a file that is itself a module (has at least one `import`/`export`) — this is how Express-style middleware lets you add `req.tenant` without forking the library's types; a `.d.ts` with no import/export is an *ambient* script-mode file, not a module, and augmentation silently does nothing in that context; (3) **global augmentation** with `declare global { ... }`, for adding properties to `window`, `process.env`, or other globals. The `declare` keyword itself means "trust me, this exists at runtime — emit no code for it." Most popular JS libraries already have community-maintained declarations published under the `@types` scope (sourced from DefinitelyTyped) that TypeScript picks up automatically from `node_modules/@types` — always check for one of these before hand-authoring your own.

The narrowing half of this level is the more dangerous half, because it's where a lie propagates silently. A **user-defined type guard** is a function whose return type is a **type predicate**, `x is T`, instead of plain `boolean`: `function isUser(x: unknown): x is User`. Calling it inside a conditional narrows `x` to `User` in the truthy branch, everywhere that call appears. An **assertion function** is the throwing counterpart: `function assertUser(x: unknown): asserts x is User { if (!isUser(x)) throw ... }` — after a call to it, the compiler narrows the value to `T` for the rest of the enclosing scope, no `if` block needed, because the function either returns normally (assertion held) or throws.

The single fact to hold onto for the rest of your TypeScript career: **the compiler trusts your guard completely.** It has no way to verify your implementation actually checks every field `User` requires. A guard that just `return true`s compiles fine and TypeScript will happily narrow everything downstream to `User` — silently, until a runtime failure surfaces somewhere far from the call site that introduced the lie. This is why guards need to be written conservatively (check every field that matters), tested exhaustively (missing fields, wrong types, `null`, arrays, empty objects — untested guards are some of the most dangerous code in a codebase), and revisited every time the type they guard changes, because TypeScript gives you no warning when a guard has silently gone stale against an updated interface.

Two implementation details separate a correct guard from a subtly broken one: always check `!Array.isArray(x)` alongside `typeof x === "object"`, because arrays pass the plain object check (`typeof [] === "object"` in JS); and for enum-like string fields, check the actual literal values (`obj.role === "admin" || obj.role === "member" || ...`), not just `typeof obj.role === "string"`, which would pass an invalid value like `"superuser"`.

Hand-written guards are the right tool when a shape is small (2–5 fields), stable, and internal, and you want zero dependencies. **Runtime validation libraries** (Zod, Valibot, ArkType, io-ts) earn their weight when the shape is large, changes frequently, you need field-level error messages, or — most importantly — you want the schema to be the single source of truth for *both* the compile-time type and the runtime check, eliminating drift entirely (`z.infer<typeof Schema>` derives the TypeScript type directly from the schema). The rule of thumb from the lesson: past roughly eight fields, or for anything that will evolve often, switch to a validator.

**Type-only imports/exports** (`import type { Foo } from "./foo"`) are guaranteed erased at compile time and matter in three concrete scenarios: breaking circular runtime dependencies while keeping the type visible; letting single-file transpilers (esbuild, Babel, SWC) that strip types file-by-file know unambiguously which imports are safe to drop (this is exactly what **`isolatedModules`** enforces — every file must be independently transpilable without whole-program type information); and satisfying `verbatimModuleSyntax`, a newer flag that requires type-only imports to be spelled `import type` explicitly rather than leaving the compiler to infer intent.

Pitfall to always avoid: `as SomeType` on an `unknown` value is a compile-time instruction to stop checking — it validates *nothing* at runtime. Every such cast on data crossing a boundary is technical debt unless a guard has already validated the shape immediately above it.

**Prove it:** Author a `.d.ts` that types a small untyped JS library (or augments an existing module's types), then write a validated I/O boundary: a type guard `isUser(x: unknown): x is User` plus an assertion function that throws on bad input, with downstream code correctly narrowed without any casts. Note where you would reach for a runtime validation library (zod, valibot, arktype) instead of a hand-written guard.

---

## Level 9 · tsconfig, Strictness Flags, and Project Architecture

**Capability:** You can explain why adding `noUncheckedIndexedAccess` to an existing codebase produces errors in otherwise correct-looking code, and outline an incremental plan to address them.

**Cluster:** the `strict` family and what each flag actually buys (`strictNullChecks`, `noImplicitAny`, `strictFunctionTypes` and parameter bivariance, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`); module resolution (`module`/`moduleResolution`/`target`); ESM/CJS interop; path aliases, project references, composite builds; `declaration` output; `isolatedModules`/`verbatimModuleSyntax`; incremental strictness migration.

### Teaching

`tsc`'s pipeline has four stages — parse, bind, **check**, emit — and the crucial architectural fact is that **checking and emitting are separable**. You can type-check with `noEmit` while a bundler (Vite, esbuild, SWC) does its own fast transpile-only pass and strips types without ever running the real type checker; `tsc` then runs purely as a CI gate. This split is exactly what motivates `isolatedModules` and `verbatimModuleSyntax`.

`"strict": true` is a meta-flag bundling a basket of individual flags whose exact membership grows across releases (verify current docs; don't rely on a memorized list). The highest-impact members: **`strictNullChecks`** makes `null`/`undefined` their own distinct types instead of silently assignable everywhere — the single most impactful flag in the family. **`noImplicitAny`** errors instead of silently inferring `any` when there's insufficient context — the highest-signal flag for finding where type information is actually missing in a legacy codebase. **`strictFunctionTypes`** switches function-parameter-position checking from unsound **bivariance** to correct **contravariance** for arrow-style function-typed properties: without it, a callback typed to accept `Animal` could be replaced by one that only accepts `Dog`, which is unsound because the caller might pass a `Cat`. A genuinely tricky wrinkle: this flag applies to arrow-style function *properties* (`prop: (x: T) => void`) but **not** to method-shorthand declarations (`method(x: T): void`), which retain bivariant checking forever for backward-compatibility reasons — a real source of "why didn't this catch my bug" confusion. Other strict-family members worth knowing: `strictBindCallApply` (type-checks `.bind`/`.call`/`.apply` against the real signature), `strictPropertyInitialization` (class fields must be initialized in the constructor or marked with `!`), `noImplicitThis`, `useUnknownInCatchVariables` (catch bindings are `unknown`, not `any`).

Two high-value flags live **outside** `strict` and must be opted into separately: **`noUncheckedIndexedAccess`** adds `undefined` to the result of any indexed read (`arr[i]`, `obj[key]`) — catching real out-of-bounds and missing-key bugs, at the cost of being very noisy to retrofit onto existing array/object access patterns. **`exactOptionalPropertyTypes`** distinguishes a property being *absent* from one *explicitly set to `undefined`* — without it, `{x?: number}` and assigning `{x: undefined}` are treated identically; with it, they're different, catching bugs where code conflates "I didn't provide this" with "I provided the absence of a value."

The **`module`/`moduleResolution`/`target`** triad is a frequent source of ecosystem confusion because they control genuinely independent things. `target` controls only the *JavaScript syntax version* the emitter produces (arrow functions, optional chaining) — it does **not** determine module format; setting `target: "ES2020"` and expecting ESM output is the classic mistake. `module` controls the actual module system emitted (`CommonJS`, `ESNext`, `NodeNext`, `Preserve`). `moduleResolution` controls the *algorithm* used to resolve import specifiers to files — `node` (legacy CJS-style), `node16`/`nodenext` (modern dual ESM/CJS Node resolution, requiring explicit file extensions), or `bundler` (matches Vite/esbuild/webpack resolution, extensionless imports, respects `package.json` `exports`). The governing rule: **match `moduleResolution` to your actual runtime or bundler** — mismatches produce the "cannot find module" errors that litter TypeScript Stack Overflow. **ESM/CJS interop** (`esModuleInterop`, `allowSyntheticDefaultImports`) governs whether `import fs from 'fs'`-style default imports work against CJS's single `module.exports`; keep this setting consistent across every package in a monorepo, since inconsistency makes the same import statement behave differently depending on which package you're in.

For **publishing a library**, `declaration: true` emits `.d.ts` alongside `.js`; `declarationMap: true` adds source maps so "go to definition" lands in your original `.ts`, not the generated declaration. In a **monorepo**, `composite: true` marks a project as referenceable by others (and implicitly requires `declaration: true`, since a referencing project needs to consume the referenced project's types), writes a `.tsbuildinfo` cache, and enables `tsc --build` to recompile only what changed and in the right dependency order — the foundation that makes TypeScript viable at monorepo scale instead of rebuilding everything on every change. Note that `paths` aliases in `tsconfig.json` are a **compiler-only hint** for type resolution — the emitter never rewrites import paths, so your bundler or Node runtime needs its own, separately-configured alias resolution, or the aliased import will fail at runtime even though it type-checked fine.

`isolatedModules` enforces that every file is independently transpilable without whole-program knowledge — required whenever a bundler strips types file-by-file. `verbatimModuleSyntax` supersedes it in modern setups: it requires `import type` to be written exactly where an import is type-only, and the emitter then removes it verbatim rather than trying to infer intent, which removes an entire class of ambiguity.

The **incremental migration strategy** for a legacy `any`-heavy codebase is the level's practical payoff, and it should never be a "flag day": enabling `strict: true` on 200,000 lines at once and expecting the team to fix thousands of errors before merging anything just doesn't work — the branch diverges, new code keeps landing, morale collapses. Instead: stand up a `tsconfig.strict.json` extending the base config; enable **`noImplicitAny` first** (highest signal, tells you exactly where type information is missing); track the error count as a CI threshold that can only decrease, never a hard zero-error gate on day one; route new files through the strict config immediately via `include`/`exclude`; enable `strictNullChecks` second and expect the highest volume of errors, fixing in layers (shared utilities first, since everything imports them, then feature modules, then integration points); enable remaining `strict` sub-flags one at a time, ordered by estimated error count ascending to preserve morale via small wins; add `noUncheckedIndexedAccess` last, after the team has internalized null-safety habits. Always prefer **`@ts-expect-error`** over `@ts-ignore` for suppressions — the former errors if the underlying issue is ever actually fixed, forcing the suppression's removal; the latter suppresses silently forever, becoming invisible dead weight the moment the real bug disappears.

**Prove it:** Write and comment a `tsconfig.json` for a strict library that emits declaration files, then describe a staged plan to migrate a legacy `any`-heavy codebase to `strict` — naming which flag you would enable first, how you would contain the resulting error fan-out without blocking the team, and what tooling (type-coverage reporters, `@ts-ignore` audits) you would lean on.

---

## Level 10 · Type-Level Architecture: Modeling, Limits, and Leadership

**Capability:** You can design a type-safe event-emitter where `emit("change", payload)` is checked against a user-supplied event map, with payload types inferred at the call site and no `any` in the public API — and you can explain what you gave up to keep the implementation readable.

**Cluster:** making illegal states unrepresentable; branded/nominal types; builder/fluent-API typing; inference-driven library APIs (`as const` + generic inference); hard limits (recursion depth, instantiation explosion, editor performance, error-message legibility); the inference-vs-explicitness tradeoff; leading TypeScript decisions.

### Teaching

Level 10 is judgment, not new mechanics — it fuses everything from Levels 1–9 into decisions about *when* to spend type-system complexity and when to stop.

**Making illegal states unrepresentable** takes discriminated unions (Level 2) from "nice pattern" to "design principle": instead of a request type with independently-optional `data?`/`error?` fields (nine theoretically-representable combinations, most of them nonsensical — `status: "pending"` with both `data` and `error` populated compiles fine and means nothing), model each state as its own union member carrying *exactly* the fields that exist in that state. `data` becomes accessible only after narrowing to the `"success"` variant — not because a guard checks it, but because the compiler refuses to compile any other access path. This translates business invariants into type constraints the compiler enforces continuously, across every future refactor, for free.

**Branded (nominal) types** solve a real production bug class that structural typing otherwise permits: `type UserId = string` and `type OrderId = string` are freely interchangeable, so passing a user ID where an order ID belongs compiles silently. **Branding** intersects the base type with a phantom tag built on a `unique symbol` — `type Brand<Base,Tag> = Base & { readonly [__brand]: Tag }` — making `UserId` and `OrderId` nominally distinct at compile time while remaining plain strings at runtime (the brand property never actually exists on any real value; it's erased along with everything else). The only way to *produce* a branded value is through a `parse*` function containing the single legitimate `as Brand` cast for that type — every downstream consumer receives a value the compiler will never let be confused with its sibling brand, and the validation logic lives in exactly one place.

**Builder patterns typed to completion** use **phantom type parameters** — generic parameters with no runtime representation — to track which required fields have been set. Each required field corresponds to a boolean-like type parameter starting `false`, flipped to `true` by the setter method that supplies it; the terminal method (`.build()`) is gated behind a conditional type that resolves to its real signature only when every tracked parameter is `true`, and to `never` otherwise — making a premature `.build()` call a compile error instead of a runtime throw. This scales to any number of required fields, but the cost is combinatorial: five required fields means 32 phantom states the compiler must reason about at every point in the chain, which can visibly degrade editor responsiveness — the practical fix is consolidating related requirements into a single tag rather than tracking each field independently, or accepting that some validation belongs at runtime instead.

**Inference-driven library APIs** combine `as const` (Level 2 — narrows a literal to its exact type, marking it `readonly`) with generic inference so callers write plain-looking JavaScript and get precise types for free without ever annotating anything themselves. A `const` modifier on a type parameter (`<const T extends string[]>`) tells the compiler to treat the argument as if the caller had written `as const`, without requiring them to. This is the mechanism behind config-object APIs, typed event-name registries, and schema builders where the caller's object literal alone is enough for the library to derive an exact type map — `createEventBus({ userCreated: {} as {id:string}, ... })` yields an `emit` method whose payload type is checked per event name, purely from what the caller wrote.

The level is equally about **hard limits**, and naming them honestly is part of the judgment: **instantiation depth limits** (Level 6/7) cap recursive type expansion to prevent compiler infinite loops; **instantiation explosion** is the broader failure mode where a generic or conditional type causes exponentially many intermediate instantiations, visibly slowing the language server; **editor-performance degradation** shows up as laggy hover tooltips and slow go-to-definition on overly complex call sites; and **error-message legibility** is a real UX surface — an error like `Argument of type 'OrderBuilder<{hasUser:false;hasItems:false}>' is not assignable to parameter of type 'never'` is barely actionable to a teammate seeing it cold, and the fix (a one-line JSDoc explaining the actual requirement) costs nothing compared to the confusion it prevents.

This all cashes out in the ladder's **central tradeoff: inference vs. explicitness.** The default lean, established all the way back in Level 1, is to let inference carry the weight and annotate only at boundaries. But public API surfaces are exactly where that default should sometimes be overridden: an explicit return type on an exported function is the *contract*, and it catches the case where a refactor accidentally widens what the function returns (e.g. a cast slips out of a `parseUserId` and it starts silently returning plain `string`) — without the explicit annotation, that silent widening propagates to every caller with zero compile error at the point of change. The architectural habit to build here is the **ADR (architectural decision record)**: for any nontrivial type-design choice, write down the context, the decision, the reasoning, and — just as important — the alternative you rejected and why. The lesson's worked example models three: choosing explicit types over inference on a public surface (contract clarity beats a few saved keystrokes); deliberately *stopping* before extending phantom-type tracking to optional fields (the combinatorial cost outweighs the invariant's value — a runtime check with a clear message does the same job at zero compile-time cost); and a standing rule that **every branded type must have a corresponding parser** — "compile-time types assert structure; runtime validation proves it," and a brand without a validator is a lie wearing a type signature.

Leading a team through this territory means the pitfalls become team-scale hazards rather than personal ones: a brand cast (`as BrandedType`) appearing anywhere outside its designated `parse*` function breaks the whole system's trust model and is worth a lint rule; phantom-type builders left ungoverned tend to accrete fields until they visibly slow the whole team's editor; thirty-variant discriminated unions eventually need to be reconsidered as two separate domain concerns rather than one sprawling union; and — the pitfall every senior engineer eventually has to say out loud in a review — clever types prevent a *class* of bug but never substitute for tests, because types own structural invariants while tests own behavioral correctness, and conflating the two leaves a codebase with elegant types and no confidence that anything actually works.

**Prove it:** Design the public type surface of a small library that makes at least one class of misuse a compile error — for example, branded validated IDs that prevent raw strings from being passed where a `UserId` is expected, or a builder that cannot call `.build()` until all required fields have been set — keeping call-site inference clean. Then write a short architectural decision record covering: one place you deliberately chose explicit types over inference, one place you stopped short of a clever type for maintainability or performance reasons, and your personal rule for when a runtime validator must back a compile-time type.

---

## Glossary

**@types / DefinitelyTyped** — Community-maintained `.d.ts` packages published under the `@types` npm scope, sourced from the DefinitelyTyped repository, auto-discovered from `node_modules/@types`.

**Ambient Declaration** — A `declare`-keyword statement describing something that exists at runtime without emitting any code for it. Lives in `.d.ts` files or `declare global {}` blocks.

**`any`** — The full escape-hatch type; assignable to and from everything, all checking skipped. Prefer `unknown` when the shape is genuinely unclear.

**`as const` Assertion** — Freezes an expression to its narrowest literal types and marks everything `readonly`. `["red","green"] as const` is `readonly ["red","green"]`, not `string[]`.

**Assertion Function** — A function returning `asserts condition` or `asserts value is T`; narrows in place on normal return, expected to throw otherwise. Unlike a type guard, doesn't return a boolean.

**`Awaited<T>`** — Recursively unwraps nested `Promise` layers, mirroring what `await` does at runtime.

**Branded Type** — A structural type made nominally distinct by intersecting with a unique phantom property, preventing e.g. `UserId` and `PostId` (both structurally `string`) from being interchanged.

**Composite Build** — A `tsconfig.json` with `composite: true` participating in incremental multi-package compilation via `tsc --build`; requires `declaration: true`, generates `.tsbuildinfo`.

**Conditional Type** — `T extends U ? TrueType : FalseType`; type-level branching based on assignability. Distributes over unions when `T` is a bare (naked) type parameter.

**Control-Flow Analysis (CFA)** — The compiler's tracking of which types a variable can hold at each code point based on branching (`if`/`switch`/`while`/`return`/`throw`). Drives narrowing.

**Declaration File (.d.ts)** — Contains only type information, no runtime code. Used by the compiler to understand compiled-package or untyped-JS shapes. Auto-generated when `declaration: true`.

**Declaration Merging** — Multiple declarations of the same name in the same scope combine into one entity. Interfaces merge members; type aliases and `const`/`let`/`var` do not.

**Default Type Parameter** — A fallback type for a generic when the caller doesn't supply one: `Box<T = string>`.

**Discriminated Union (Tagged Union)** — A union of object types sharing a common literal-typed discriminant property, enabling narrowing-safe exhaustive `switch`/`if` handling.

**Distributive Conditional Type** — Occurs when a bare type parameter sits in the checked position of a conditional; TypeScript applies the conditional to each union member separately. Suppressed by wrapping in a tuple (`[T] extends [U]`).

**ESM / CJS Interop** — Rules and flags (`esModuleInterop`, `allowSyntheticDefaultImports`) governing how ESM `import` interacts with CommonJS `require`-style modules.

**Excess Property Check** — Fires when an object *literal* is assigned directly to a typed location; rejects properties not declared on the target type. Doesn't apply through an intermediate variable.

**`exactOptionalPropertyTypes`** — Strict-adjacent flag distinguishing an absent property from one explicitly set to `undefined`.

**`Exclude<T, U>`** — Removes union members of `T` assignable to `U`. Dual of `Extract`.

**`Extract<T, U>`** — Keeps only union members of `T` assignable to `U`. Dual of `Exclude`.

**Exhaustiveness Checking** — Ensuring a `switch`/`if-else` chain handles every discriminated-union member, typically via a `never`-typed `default` assertion that fails to compile if a variant is unhandled.

**Generic Constraint** — Limits a type parameter's legal instantiations via `extends`, e.g. `<T extends {length:number}>`.

**Generic Type Parameter** — A placeholder (`T`, `K`, `V`) substituted with a concrete type at each call site or instantiation.

**Global Augmentation** — `declare global {...}` inside a module file, extending global-scope declarations (`Window`, `Array.prototype`, etc.).

**Index Signature** — `{[key: string]: V}`; describes objects with any number of keys of a given type. Every named property in the same type must be assignable to the index's value type.

**Indexed Access Type** — `T[K]`, the type-level equivalent of `obj[key]`; retrieves a property's type by key.

**`infer` Keyword** — Appears only inside a conditional type's `extends` clause; introduces a type variable bound by structural matching.

**Instantiation Depth Limit** — A compiler cap on recursive type expansion, preventing infinite loops; the exact threshold shifts by release.

**Interface** — A named, open, structural object contract supporting declaration merging and `extends`. Compiles away entirely.

**Intersection Type (`&`)** — Produces a type satisfying both operands simultaneously. `string & number` is `never`; conflicting object properties collapse to `never`.

**Intrinsic String Type** — `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize` — compiler-implemented string-literal transformations.

**`isolatedModules`** — Requires each file to be independently transpilable without cross-file type information, matching single-file transpiler constraints.

**`import type`** — An import guaranteed erased at runtime, carrying only type information.

**Key Remapping** — The `as` clause in a mapped type's iteration, transforming or filtering the output key; mapping to `never` drops that key.

**`keyof`** — Produces the union of a type's known property keys. `keyof any` is `string | number | symbol`.

**Literal Type** — A type representing exactly one specific value (`"red"`, `42`, `true`). Building block of discriminated unions and branded types.

**Make Illegal States Unrepresentable** — Design principle: encode the domain model so the type system cannot represent invalid state combinations, typically via discriminated unions instead of independently-optional fields.

**Mapped Type** — `{[K in keyof T]: ...}`; iterates over a key union to produce a new object type.

**Modifier (readonly / optional)** — `readonly` (no reassignment) and `?` (may be absent, implicitly unioned with `undefined`). `+`/`-` add/remove modifiers inside mapped types.

**Module Augmentation** — `declare module "lib" {...}` inside a module file, extending an existing module's exported types.

**`moduleResolution`** — The algorithm used to resolve `import` paths to files: `node`, `node16`/`nodenext`, or `bundler`.

**`never`** — The bottom type; values that can never exist. Basis of exhaustiveness checking. `never | X` is `X`.

**`noImplicitAny`** — Errors when the compiler would otherwise silently infer `any` from insufficient context.

**Nominal Brand** — The phantom property (often a `unique symbol`) used to make a branded type distinct; erased at runtime along with all types.

**Nominal Typing** — Compatibility model where types match only by declared name/identity (Java, C#, Swift). TypeScript is structural by default; brands simulate nominal typing.

**`noUncheckedIndexedAccess`** — Adds `undefined` to the type returned by any indexed read, surfacing potential out-of-bounds access. Not part of `strict`.

**`Omit<T, K>`** — All properties of `T` except those in `K`. Defined as `Pick<T, Exclude<keyof T, K>>`.

**Parameter Bivariance** — Legacy behavior treating method parameters as both co- and contravariant. `strictFunctionTypes` enforces correct contravariance for arrow-style function properties (not method-shorthand).

**`Partial<T>`** — All properties of `T` made optional: `{[K in keyof T]?: T[K]}`.

**`Pick<T, K>`** — Only the properties of `T` whose keys are in `K`.

**Project References** — Links multiple `tsconfig.json` files so `tsc --build` compiles a monorepo incrementally; each referenced project needs `composite: true`.

**`Record<K, V>`** — An object type with keys from union `K`, all values `V`.

**Recursive Type** — A type alias/interface referencing itself in its own definition; subject to the instantiation depth limit.

**`ReturnType<T>`** — Extracts a function type's return type, canonically implemented via `infer`.

**`strictFunctionTypes`** — Enables contravariant checking of arrow-style function-parameter types, catching unsound substitutability assignments.

**`strictNullChecks`** — Makes `null`/`undefined` distinct types rather than universally assignable.

**Structural Typing** — TypeScript's default compatibility model: types match by having the required shape, regardless of name or declared origin. Contrast nominal typing.

**Tagged Union** — See Discriminated Union.

**Template Literal Type** — Backtick-syntax type construction via interpolation, e.g. `` `on${Capitalize<E>}` ``.

**Type Alias** — A name (via `type`) for any type expression, including unions/intersections/mapped/conditional types the top level of `interface` cannot express. Cannot be reopened for merging.

**Type Erasure** — TypeScript types are fully removed at compile time; emitted `.js` has zero trace of them.

**Type Guard** — Any expression/function narrowing a type within a conditional. Built-ins: `typeof`, `instanceof`, `in`, equality. Custom guards return a type predicate.

**Type Inference** — The compiler determining a type automatically from context, without an explicit annotation.

**Type Narrowing** — Refining a wider type to a narrower one along a code path via control-flow analysis and guards.

**Type Predicate** — The `x is T` return-type annotation of a user-defined type guard.

**Type Widening** — The compiler's default of inferring a broader type than a literal initializer (`let x = "hello"` infers `string`). Suppressed by `const`, `as const`, or explicit literal annotation.

**`typeof` Type Operator** — In type position, queries the compile-time shape of a value-level identifier (distinct from the JS runtime `typeof`).

**Union Type** — `A | B`; a value that may be any one of the listed constituent types.

**`unknown`** — The type-safe counterpart to `any`; anything is assignable to it, but nothing can be done with it until narrowed.

**User-Defined Type Guard** — A function returning a type predicate (`param is T`) instead of `boolean`; the compiler trusts it unconditionally.

**Utility Types** — TypeScript's built-in generic type-transformation library (`Partial`, `Pick`, `Omit`, `Exclude`, `ReturnType`, `Awaited`, etc.), all defined using the same mapped/conditional primitives available to user code.

**`verbatimModuleSyntax`** — Modern flag superseding `isolatedModules` for most projects; enforces `import type`/`export type` be written exactly where type-only, emitting module syntax as-is.

**`Parameters<T>`** — Extracts a function type's parameter types as a tuple.

**`Required<T>`** — Makes every optional property required: `{[K in keyof T]-?: T[K]}`.

**`Readonly<T>`** — Makes every property of `T` read-only at the type level (shallow; does not deep-freeze nested objects or affect runtime mutability).

---

*This lesson consolidates the TypeScript — Typing JavaScript at Scale ladder (concepts.md, rubric.md, dictionary.md, and lessons L01–L10). TypeScript strictness-flag defaults, utility-type internals, and module-resolution behavior shift between releases — verify specifics against the current TypeScript handbook and release notes before relying on them in production.*
