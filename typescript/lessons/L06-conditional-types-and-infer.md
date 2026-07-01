# Conditional Types and `infer`
> **Type-level branching and extraction**: Use `extends` to make types choose their own shape, and `infer` to name what you find inside a structure.

**Tier:** Advanced  ·  **Lesson handle:** Build a small conditional-type toolkit — `UnwrapPromise<T>`, `ElementType<T>`, and `DeepReadonly<T>` — each using `infer` and/or recursion, and fix the classic `IsNever<T>` distribution bug along the way.

---

## Intuition

Imagine you are a customs inspector at an airport. Every bag that arrives on the conveyor belt gets routed based on what is inside it: "if this bag contains liquids, send it to the liquids lane; otherwise, wave it through." You do not know in advance what every bag holds — you open it, look, decide.

Conditional types are TypeScript's customs inspector, operating entirely at the type level. Instead of inspecting bags at runtime, the compiler inspects types at compile time, branching to one type or another based on a structural test. The general form is:

```ts
T extends U ? X : Y
```

Read it as: "If type `T` is assignable to type `U`, resolve to `X`; otherwise resolve to `Y`." The whole expression is itself a type — it evaluates to either `X` or `Y` depending on what `T` turns out to be.

The `infer` keyword extends this by letting you open the bag and give a name to what you find inside. Instead of just asking "is there a liquid in here?", you ask "is there a liquid in here, and if so, let me call it `L` so I can use it on the other side of the branch."

```ts
T extends Promise<infer Payload> ? Payload : never
```

Here you are saying: "If `T` is a `Promise` of something, name that something `Payload` and give it back as the result type."

Together, conditional types and `infer` give you a complete system for type-level computation: you can branch, you can extract, and — as you will see — you can even recurse. Most of what looks like "TypeScript magic" in popular libraries (`Awaited`, `ReturnType`, `Parameters`, `InstanceType`) is this one mechanism applied carefully.

---

## What's actually happening

### The `extends` test is structural assignability, not equality

The word "extends" is doing a lot of work here, and it does not mean what it means in `class Dog extends Animal`. In a conditional type, `T extends U` asks: "Is every value of type `T` also a valid value of type `U`?" That is the structural assignability check from Lesson 1, now embedded in a type expression.

```ts
type IsString<T> = T extends string ? "yes" : "no";

type A = IsString<"hello">;   // "yes"
type B = IsString<42>;        // "no"
type C = IsString<string>;    // "yes"
type D = IsString<string | number>; // "no" — string | number is not assignable to string
```

`string` is assignable to `string` because every string is a string. `string | number` is not assignable to `string` because `number` is not a string. This is not equality — it is a one-way subset relationship.

### Distributive conditional types

Here is where things get interesting, and where most bugs originate.

When `T` in `T extends U ? X : Y` is a **naked type parameter** — meaning `T` appears bare, not wrapped in anything — TypeScript automatically **distributes** the conditional over a union. It applies the conditional to each member of the union separately, then unions the results.

```ts
type IsString<T> = T extends string ? "yes" : "no";

type E = IsString<string | number>;
// Distributed as: IsString<string> | IsString<number>
//               = "yes"           | "no"
//               = "yes" | "no"
```

That might seem surprising. You passed in `string | number` and got back `"yes" | "no"` rather than a single answer. This is distribution in action. The conditional type is applied to each union member individually.

This behavior is intentional and often extremely useful. Consider `NonNullable`:

```ts
type NonNullable<T> = T extends null | undefined ? never : T;

type F = NonNullable<string | null | undefined>;
// = (string extends null|undefined ? never : string)
// | (null extends null|undefined ? never : null)
// | (undefined extends null|undefined ? never : undefined)
// = string | never | never
// = string
```

Distribution is what makes `NonNullable` filter a union automatically, without you having to enumerate its members.

### Turning distribution off

Sometimes you want to ask about the union as a whole, not member by member. The classic case is `IsNever<T>`:

```ts
// Naive — broken
type IsNever<T> = T extends never ? true : false;

type Bad = IsNever<never>; // expected: true, actual: never
```

When `T` is `never`, distribution means "apply to each member of the empty union". There are no members, so the result is `never` — the empty union — not `true`. The fix is to wrap both sides in a one-tuple, which breaks the naked-parameter rule and suppresses distribution:

```ts
// Correct
type IsNever<T> = [T] extends [never] ? true : false;

type Good = IsNever<never>; // true
type Also = IsNever<string>; // false
```

With `[T] extends [never]`, `T` is no longer naked — it lives inside a tuple. Distribution does not kick in, and the check behaves like a plain assignability test on `[T]` vs `[never]`.

The same trick applies any time you want to treat a union as a single unit rather than distributing over it:

```ts
// Does string | number equal string | number exactly?
type Equals<A, B> = [A] extends [B] ? ([B] extends [A] ? true : false) : false;
```

### The `infer` keyword

`infer` only appears inside a conditional type's `extends` clause. It introduces a type variable that the compiler fills in by matching the structure.

```ts
type UnwrapPromise<T> = T extends Promise<infer V> ? V : T;

type G = UnwrapPromise<Promise<string>>;  // string
type H = UnwrapPromise<Promise<number[]>>; // number[]
type I = UnwrapPromise<boolean>;          // boolean (not a Promise, so T passes through)
```

The compiler sees `T extends Promise<infer V>` and says: "Try to match `T` against `Promise<something>`. If it matches, bind that `something` to `V` and make it available in the true branch."

You can use `infer` multiple times in the same clause:

```ts
type FunctionShape<T> =
  T extends (...args: infer Args) => infer Return
    ? { args: Args; return: Return }
    : never;

type Sig = FunctionShape<(x: number, y: string) => boolean>;
// { args: [number, string]; return: boolean }
```

And you can nest conditional types with multiple `infer` bindings to extract deeply buried types.

### Recursive conditional types

TypeScript allows conditional types to reference themselves. This unlocks the ability to unwrap arbitrarily nested structures.

```ts
type DeepUnwrapPromise<T> =
  T extends Promise<infer V> ? DeepUnwrapPromise<V> : T;

type J = DeepUnwrapPromise<Promise<Promise<Promise<string>>>>;
// string
```

The compiler evaluates this recursively until no further `Promise` wrapper is found. There is a depth limit to this recursion (the compiler enforces a cap to prevent infinite loops), but for practical nesting depths it works reliably. The TypeScript team has raised this limit over time, so check current documentation if you hit it in unusual cases.

### Deferred vs. resolved conditional types

When `T` is fully known at the call site, the conditional type resolves immediately. When `T` is still a free type parameter — as it is inside a generic function body — the conditional type remains **deferred** (unevaluated) until the caller provides a concrete type.

```ts
function unwrap<T>(value: T): UnwrapPromise<T> {
  // Inside here, UnwrapPromise<T> is deferred.
  // TypeScript does not know which branch it is in.
  // This creates friction when you try to return a concrete value.
  return value as UnwrapPromise<T>; // cast sometimes necessary
}
```

This is a real limitation. Conditional types over free type parameters are more useful for describing shapes (in type position) than for driving logic inside function bodies. When you need runtime behavior, combine with overloads or type guards rather than leaning on conditional types alone.

---

## The workflow (copy this)

Follow these steps each time you reach for a conditional type:

1. **Write the plain English rule first.** "If `T` is an array, give me the element type; otherwise give me `T`." That sentence is your conditional type waiting to be transcribed.

2. **Write the bare conditional without `infer` first.** Check that the `extends` clause correctly identifies the shape you care about. Run it on two or three concrete types in your editor and verify the branch you expect fires.

3. **Add `infer` to name the piece you want.** Replace the concrete placeholder in the `extends` clause with `infer SomeName`. Use that name in the true branch.

4. **Test the false branch.** Decide what happens when `T` does not match. Common choices: `never` (filter it out), `T` (pass it through unchanged), a specific fallback type.

5. **Test with `never` and with unions.** Type `MyType<never>` — if you get `never` when you expected `true` or `false`, you need the tuple-wrap trick. Type `MyType<A | B>` and verify that distribution is doing what you want (or suppress it if not).

6. **Add recursion if needed.** If you need to handle nesting, have the true branch call the type itself. Test with two, three, and four levels of nesting to confirm it terminates.

7. **Write a table of test cases as type assertions.** Use `type Assert<T extends true> = T` with `Equals` to make your assumptions compile-checkable:

```ts
type Assert<T extends true> = T;
type Equals<A, B> = [A] extends [B] ? ([B] extends [A] ? true : false) : false;

type _Tests = [
  Assert<Equals<UnwrapPromise<Promise<string>>, string>>,
  Assert<Equals<UnwrapPromise<boolean>, boolean>>,
  Assert<Equals<ElementType<number[]>, number>>,
];
```

---

## Produce the artifact

Build this toolkit from scratch. Each type is presented as a skeleton — fill in the blanks, then verify with the test table below each one.

### 1. `UnwrapPromise<T>`

Unwraps one layer of `Promise`. If `T` is not a `Promise`, pass it through unchanged.

```ts
// Skeleton — fill in the blanks
type UnwrapPromise<T> = T extends Promise<infer ___> ? ___ : ___;

// Verify
type _U1 = UnwrapPromise<Promise<string>>;    // should be: string
type _U2 = UnwrapPromise<Promise<number[]>>;  // should be: number[]
type _U3 = UnwrapPromise<boolean>;            // should be: boolean
type _U4 = UnwrapPromise<Promise<Promise<string>>>; // should be: Promise<string>
                                                    // (only one layer unwrapped)
```

Filled in:

```ts
type UnwrapPromise<T> = T extends Promise<infer V> ? V : T;
```

Note that `_U4` gives back `Promise<string>` — only the outermost layer is unwrapped. That is by design here. If you wanted to unwrap all layers, you would add recursion (see `DeepReadonly` below for that pattern).

---

### 2. `ElementType<T>`

Extract the element type of an array or tuple. If `T` is not an array, resolve to `never`.

```ts
// Skeleton
type ElementType<T> = T extends (infer ___)[] ? ___ : ___;

// Verify
type _E1 = ElementType<string[]>;          // string
type _E2 = ElementType<number[]>;          // number
type _E3 = ElementType<Array<boolean>>;    // boolean
type _E4 = ElementType<[string, number]>;  // string | number (tuple distributes)
type _E5 = ElementType<string>;            // never
```

Filled in:

```ts
type ElementType<T> = T extends (infer E)[] ? E : never;
```

A small surprise: `ElementType<[string, number]>` gives `string | number`. When you match a tuple against `(infer E)[]`, TypeScript infers `E` as the union of all element types. That is often what you want. If you need positional access, use indexed access types (`T[0]`, `T[1]`) from Lesson 3 instead.

The same pattern works for readonly arrays:

```ts
type ElementType<T> = T extends readonly (infer E)[] ? E : never;
```

Adding `readonly` makes the constraint more permissive — a mutable array is assignable to a readonly array, so both kinds are accepted.

---

### 3. `IsNever<T>` — and fixing the distribution bug

```ts
// Broken naive version
type IsNeverBroken<T> = T extends never ? true : false;
type _Bad = IsNeverBroken<never>; // never — wrong!

// Fixed with tuple wrap
type IsNever<T> = [T] extends [never] ? true : false;
type _Good = IsNever<never>;    // true
type _Also = IsNever<string>;   // false
type _Union = IsNever<string | never>; // false — string | never = string
```

Walk through why the broken version fails: `never` is the empty union. When TypeScript distributes a conditional over `never`, it iterates over zero members and the result is `never`. The condition never has a chance to evaluate to `true`. The tuple wrap sidesteps this by making `T` non-naked.

---

### 4. `DeepReadonly<T>`

This is the hardest piece. `Readonly<T>` from the standard library only makes the top-level properties non-writable. `DeepReadonly<T>` recurses into nested objects.

The logic:
- If `T` is a primitive (`string`, `number`, `boolean`, etc.), return it as-is — primitives are already immutable.
- If `T` is an array, make it a `readonly` array whose elements are also `DeepReadonly`.
- If `T` is an object, map over its keys and make each value `DeepReadonly`.

```ts
// Skeleton
type DeepReadonly<T> =
  T extends (infer E)[]
    ? ReadonlyArray<DeepReadonly<___>>
    : T extends object
      ? { readonly [K in keyof T]: DeepReadonly<___> }
      : ___;

// Filled in:
type DeepReadonly<T> =
  T extends (infer E)[]
    ? ReadonlyArray<DeepReadonly<E>>
    : T extends object
      ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
      : T;
```

The order of branches matters. Arrays are objects in JavaScript, so `T extends object` would match arrays too. By testing the array branch first, arrays get their specialized treatment before the object branch can grab them.

Let's trace through a concrete example:

```ts
type Config = {
  server: {
    host: string;
    port: number;
  };
  tags: string[];
};

type FrozenConfig = DeepReadonly<Config>;
/*
{
  readonly server: {
    readonly host: string;
    readonly port: number;
  };
  readonly tags: ReadonlyArray<string>;
}
*/
```

Each level is independently frozen. Attempting to write to `frozenConfig.server.host` or `frozenConfig.tags.push(...)` is a compile error.

Verify it:

```ts
declare const cfg: FrozenConfig;

cfg.server = { host: "x", port: 80 };     // Error: Cannot assign to 'server'
cfg.server.host = "newhost";               // Error: Cannot assign to 'host'
cfg.tags.push("newtag");                   // Error: Property 'push' does not exist
                                           //        on type 'ReadonlyArray<string>'
```

---

### Full toolkit with test assertions

```ts
// ── Utilities ────────────────────────────────────────────────────────────────

type UnwrapPromise<T> = T extends Promise<infer V> ? V : T;

type ElementType<T> = T extends readonly (infer E)[] ? E : never;

type IsNever<T> = [T] extends [never] ? true : false;

type DeepReadonly<T> =
  T extends readonly (infer E)[]
    ? ReadonlyArray<DeepReadonly<E>>
    : T extends object
      ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
      : T;

// ── Test harness ─────────────────────────────────────────────────────────────

type Assert<T extends true> = T;
type Equals<A, B> = [A] extends [B] ? ([B] extends [A] ? true : false) : false;

type _Tests = [
  // UnwrapPromise
  Assert<Equals<UnwrapPromise<Promise<string>>, string>>,
  Assert<Equals<UnwrapPromise<boolean>, boolean>>,
  Assert<Equals<UnwrapPromise<Promise<number[]>>, number[]>>,

  // ElementType
  Assert<Equals<ElementType<string[]>, string>>,
  Assert<Equals<ElementType<number[]>, number>>,
  Assert<Equals<ElementType<string>, never>>,

  // IsNever
  Assert<Equals<IsNever<never>, true>>,
  Assert<Equals<IsNever<string>, false>>,
  Assert<Equals<IsNever<string | number>, false>>,

  // DeepReadonly — spot checks via assignability
  // (full structural equality is verbose; use your editor's hover for richer checks)
];
```

---

## Pitfalls

### Pitfall 1: Forgetting that `extends` means assignability, not equality

```ts
type IsExactlyString<T> = T extends string ? true : false;

type A = IsExactlyString<"hello">; // true — "hello" is assignable to string
type B = IsExactlyString<string>;  // true — string is assignable to string
```

`"hello"` is a subtype of `string`, so the check fires for it. If you want to distinguish `"hello"` from the broad `string` type, you need the two-way `Equals` pattern:

```ts
type IsExactlyString<T> = Equals<T, string>;
```

Do not assume `T extends string` pins `T` to exactly `string`. It accepts everything below `string` in the type hierarchy, including all string literals.

---

### Pitfall 2: Distribution surprises with `never` and `any`

`never` distributes to `never` (as shown above with `IsNever`). `any` is special: `any extends U ? X : Y` resolves to `X | Y` — both branches. This is because `any` is simultaneously assignable to everything and a supertype of everything; TypeScript gives both branches because the answer is genuinely unknowable.

```ts
type IsString<T> = T extends string ? "yes" : "no";

type WithAny = IsString<any>; // "yes" | "no"
```

If you see a union appearing where you expected a single type, check whether `any` leaked in somewhere.

---

### Pitfall 3: Ordering branches in `DeepReadonly`-style types

```ts
// Broken — object branch catches arrays first
type DeepReadonlyBroken<T> =
  T extends object
    ? { readonly [K in keyof T]: DeepReadonlyBroken<T[K]> }
    : T;
```

Arrays are objects. If the object branch comes first, array types match it and get mapped with `keyof` — which gives you the array's numeric indices and prototype methods mapped as `readonly`, not a clean `ReadonlyArray`. Always test the more specific shape (array) before the more general shape (object).

---

### Pitfall 4: Using conditional types to drive runtime logic

Conditional types are erased at runtime. You cannot do this:

```ts
function process<T>(value: T): UnwrapPromise<T> {
  if (value instanceof Promise) {
    return value.then(v => v) as UnwrapPromise<T>; // cast required
  }
  return value as UnwrapPromise<T>; // cast required
}
```

The compiler does not narrow the return type based on the runtime `instanceof` check alone, because inside a generic function body, `UnwrapPromise<T>` is deferred. Both branches require a cast. This is not a bug — it reflects the fundamental separation between type-level computation (compile time) and value-level computation (runtime). For cases like this, function overloads often give a cleaner result than a single generic signature with a conditional return type.

---

### Pitfall 5: Infinite recursion in deep recursive types

Recursive conditional types can hit the compiler's recursion depth limit, especially on deeply or mutually recursive structures. If you see an error like "Type instantiation is excessively deep and possibly infinite", the fix is usually one of:

- Adding a depth counter parameter (a tuple of fixed length) to bail out after N levels.
- Restructuring the type to use iteration (mapped types) instead of recursion where possible.
- Rethinking whether the type is doing too much work that should live at runtime.

The compiler's limit is deliberately conservative. Respect it — if you are hitting it, you are probably in territory where a runtime validation library (like Zod or Valibot) would serve you better than increasingly complex type gymnastics.

---

### Pitfall 6: Confusing `infer` placement

`infer` can only appear in the `extends` clause of a conditional type — never in the true or false branch, and never at the top level. The following is a syntax error:

```ts
// Wrong
type Broken<T> = Promise<infer V>; // Error: 'infer' declarations are only permitted
                                   // in the 'extends' clause of a conditional type.
```

`infer` is a declaration that binds a name during the structural match. Without the surrounding `T extends ... ? ... : ...` frame, there is nothing driving the match and no place for the name to be in scope.

---

## Terms used

**Conditional type** — A type of the form `T extends U ? X : Y` that resolves to `X` or `Y` based on whether `T` is assignable to `U`. The result is itself a type.

**Distributive conditional type** — When the type parameter in a conditional type is a naked type parameter, TypeScript automatically applies the conditional to each union member separately and unions the results. This behavior only applies to naked (unwrapped) type parameters.

**Naked type parameter** — A type parameter that appears bare in the `extends` clause, not wrapped in `[]`, `{}`, `Promise<...>`, or any other structure. Naked parameters trigger distribution.

**`infer`** — A keyword that can appear only inside the `extends` clause of a conditional type. It introduces a fresh type variable that the compiler binds by matching the surrounding structure. The bound name is available in the true branch only.

**Deferred conditional type** — A conditional type that cannot be resolved yet because its type parameter is still a free variable (not yet given a concrete argument). Common inside generic function bodies.

**Resolved conditional type** — A conditional type where the type parameter has been given a concrete argument and the compiler can evaluate which branch to take.

**Tuple-wrap trick** — Wrapping both sides of an `extends` clause in single-element tuples (`[T] extends [U]`) to suppress distributive behavior and treat the type as a single unit.

**Recursive conditional type** — A conditional type whose true or false branch references the type itself, enabling structural recursion over nested types. Subject to the compiler's recursion depth limit.

**Assignability** — The relationship where every value of type `A` is also a valid value of type `B`. Written `A extends B` in conditional types. One-directional: `A extends B` does not imply `B extends A`.

---

## Going deeper

The natural next frontier is **Template Literal Types** (Lesson 7), which extend the same type-level programming model into the string domain. Everything you have learned here — branching, `infer`, distribution, recursion — applies directly to template literal types. The only new ingredient is that the "shape" you match against is a string pattern rather than a structural type.

Before moving on, it is worth spending time reading the TypeScript source for `Awaited<T>` — the standard library's production-quality promise unwrapper that handles the edge cases `UnwrapPromise<T>` deliberately ignores (non-`Promise` thenables, deeply nested chains). It is a short type that shows exactly how the patterns from this lesson compose in the real world.

You are also now equipped to read the source of utility libraries like `type-fest` and `ts-toolbelt`. They are built almost entirely from the tools you just learned. Pick any utility from one of those libraries, read its definition, and trace through the branches — it will cement everything from this lesson faster than any exercise.

**Bridge to Lesson 7:** Template literal types let you write `${string}-${string}` as a type, match string patterns with `infer`, and distribute over unions of string literals. The mechanism is identical to what you learned here — the only shift is from structural shapes to textual patterns.
