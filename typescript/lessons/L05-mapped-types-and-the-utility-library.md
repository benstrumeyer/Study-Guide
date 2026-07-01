# Mapped Types and the Built-in Utility Types
> **The library is not magic**: every utility type is a mapped or conditional type you could write yourself.

**Tier:** Intermediate  ·  **Lesson handle:** Reimplement `Partial`, `Pick`, and `Omit` from scratch using mapped types (and `Exclude` for `Omit`), prove your versions are interchangeable with the built-ins on a sample type, then write one original mapped type — a `Mutable<T>` that strips `readonly`, or a key-remapped `Getters<T>`.

---

## Intuition

Picture a **stamp machine** at a factory.

You feed in a sheet of metal — your type `T`. The machine has a set of dies (the mapped type syntax). You can tell it: "punch every slot optional," or "punch only these named slots," or "stamp the word `get` in front of every slot name." Out comes a new sheet with the same underlying structure, transformed according to the die.

The critical insight is that the machine is not a black box provided by TypeScript HQ. The dies are just syntax you write. When TypeScript ships `Partial<T>` in its standard library, it is literally using the same syntax. You could open `lib.es5.d.ts` right now and read it. The goal of this lesson is to make you comfortable doing exactly that, so the utility types go from "magic incantations" to "patterns I recognize on sight."

Mapped types sit at the junction between the structural mindset you learned in L01 and the parametric thinking you developed in L04. You know that types describe shapes. Mapped types let you **derive a new shape from an existing one** without repeating yourself.

---

## What's actually happening

### The core syntax

```ts
type MyMapped<T> = {
  [K in keyof T]: T[K];
};
```

Read this as: "For every key `K` that exists in `T`, create a property named `K` whose type is whatever `T[K]` is." This is a *homomorphic* mapped type — it iterates over the keys of `T` and produces a one-to-one mirror. The result is structurally identical to `T`.

Three moving parts:

1. `[K in keyof T]` — the **iteration clause**. `K` is a type-level variable that ranges over the union of all keys of `T` (which `keyof T` produces — you saw this in L03). The `in` keyword is the mapped type's `for...of`.

2. `: T[K]` — the **value type**. Indexed access `T[K]` says "look up key `K` in `T`." Combined with the iteration, this copies each property's type.

3. The outermost `{ }` — the **result object type**. The whole expression evaluates to a new object type.

### Modifiers: adding and removing `?` and `readonly`

You can apply modifiers to each produced property:

```ts
type AllOptional<T> = {
  [K in keyof T]?: T[K];        // adds '?'
};

type AllReadonly<T> = {
  readonly [K in keyof T]: T[K]; // adds 'readonly'
};
```

TypeScript also lets you *remove* a modifier with the `-` prefix:

```ts
type Mutable<T> = {
  -readonly [K in keyof T]: T[K]; // strips 'readonly'
};

type Required<T> = {
  [K in keyof T]-?: T[K];        // strips '?'  (this IS the built-in)
};
```

The `+` prefix is the explicit "add" form (`+?`, `+readonly`) but it's the default and almost never written.

### Homomorphic vs. non-homomorphic

When you iterate `keyof T` directly (as above), TypeScript automatically carries the source modifiers through unless you override them. This is called a **homomorphic** mapped type. `Partial`, `Required`, `Readonly`, `Pick`, and `Omit` are all homomorphic.

A **non-homomorphic** mapped type iterates over a *manually supplied* union of keys instead of `keyof T`:

```ts
type Record<K extends keyof any, V> = {
  [P in K]: V;
};
```

Here `K` is not derived from a single `T`, so there are no source modifiers to inherit. Every property is plain, non-optional, non-readonly — a blank slate.

### Key remapping with `as`

TypeScript lets you rename keys inside the iteration clause:

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
```

The `as` clause takes the original key `K` and produces a *new* key. If the `as` expression evaluates to `never` for a particular `K`, that key is **filtered out** entirely — a handy way to drop keys you don't want.

### Where conditional types enter

Several utility types (`Exclude`, `Extract`, `NonNullable`, `Parameters`, `ReturnType`, `Awaited`) are *not* mapped types — they use conditional types (`T extends U ? X : Y`). L06 covers conditional types in depth. This lesson treats them as a black box where needed, and you'll understand their internals next rung.

---

## The workflow (copy this)

Use this procedure whenever you encounter an unfamiliar utility type or need to write a custom type transformation.

1. **Identify what you want to transform.** Name the input type (`T`) and describe the output shape in plain English. "Same keys, all optional." "Only these keys." "Remove readonly from every property."

2. **Choose the mechanism.**
   - Transforming *all* properties → homomorphic mapped type over `keyof T`.
   - Selecting a *subset* of keys → mapped type over a constrained union (`K extends keyof T`).
   - Building a fresh object from a known key set → non-homomorphic `Record`-style.
   - Transforming a *type* (not an object shape) → conditional type (L06 territory).

3. **Write the skeleton:**
   ```ts
   type MyUtil<T> = {
     [K in keyof T]: T[K];
   };
   ```
   Then apply the modifier or value transformation you need.

4. **Add a modifier or value change** if needed (`?`, `-?`, `readonly`, `-readonly`, a new value type, a template literal key).

5. **Verify with a concrete type.** Create a sample type, apply your util, and use `type Check = MyUtil<Sample>`. Hover over `Check` in your editor to confirm the shape.

6. **Confirm interchangeability.** Use a compile-time assertion:
   ```ts
   type Assert<A, B extends A> = B; // if B is assignable to A, compiles fine
   ```
   Or simply assign values between your version and the built-in in both directions.

7. **Check edge cases.** What happens with optional properties? With `readonly` ones? With a `never` key? With an empty object `{}`?

---

## Produce the artifact

Work through this file top to bottom. Each section builds on the last.

### Step 1 — Define a sample domain type

```ts
// The type we'll use as our test subject throughout this lesson.
type Product = {
  readonly id: number;
  name: string;
  price: number;
  description?: string;  // already optional
};
```

### Step 2 — Reimplement `Partial`

The built-in:
```ts
// From lib.es5.d.ts (simplified):
type Partial<T> = {
  [P in keyof T]?: T[P];
};
```

Write yours:
```ts
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};
```

Prove interchangeability:

```ts
type BuiltInResult  = Partial<Product>;
type MyResult       = MyPartial<Product>;

// Both should produce:
// {
//   readonly id?: number;
//   name?: string;
//   price?: number;
//   description?: string;
// }

// Compile-time check: each is assignable to the other
declare const a: BuiltInResult;
declare const b: MyResult;

const c: MyResult     = a; // must compile
const d: BuiltInResult = b; // must compile
```

Notice that `readonly` on `id` *survives* — homomorphic mapped types preserve source modifiers unless you explicitly change them.

### Step 3 — Reimplement `Pick`

The built-in:
```ts
type Pick<T, K extends keyof T> = {
  [P in K]: T[P];
};
```

Write yours:
```ts
type MyPick<T, K extends keyof T> = {
  [P in K]: T[P];
};
```

Prove interchangeability:

```ts
type BuiltInPick = Pick<Product, "name" | "price">;
type MyPickResult = MyPick<Product, "name" | "price">;

// Both:
// {
//   name: string;
//   price: number;
// }

declare const e: BuiltInPick;
declare const f: MyPickResult;

const g: MyPickResult  = e; // must compile
const h: BuiltInPick   = f; // must compile
```

Key observation: `K extends keyof T` ensures you can only pick keys that actually exist on `T`. Try `MyPick<Product, "nonexistent">` — it will error.

### Step 4 — Reimplement `Omit`

`Omit` is slightly more interesting because it composes two mechanisms. The built-in:

```ts
type Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;
```

`Exclude<U, V>` is a conditional type (L06) that filters a union: it returns every member of `U` that is *not* assignable to `V`. So `Exclude<keyof Product, "id" | "description">` produces `"name" | "price"`.

Write yours (you may use the built-in `Exclude` for now — you'll implement that in L06):

```ts
type MyOmit<T, K extends keyof any> = {
  [P in Exclude<keyof T, K>]: T[P];
};
```

Or equivalently, using your `MyPick`:

```ts
type MyOmit2<T, K extends keyof any> = MyPick<T, Exclude<keyof T, K>>;
```

Prove interchangeability:

```ts
type BuiltInOmit  = Omit<Product, "id" | "description">;
type MyOmitResult = MyOmit<Product, "id" | "description">;

// Both:
// {
//   name: string;
//   price: number;
// }

declare const i: BuiltInOmit;
declare const j: MyOmitResult;

const k: MyOmitResult = i; // must compile
const l: BuiltInOmit  = j; // must compile
```

### Step 5 — Write an original: `Mutable<T>`

The standard library gives you `Readonly<T>` but not its inverse. Write it:

```ts
type Mutable<T> = {
  -readonly [K in keyof T]: T[K];
};
```

Verify:

```ts
type MutableProduct = Mutable<Product>;

// Should produce:
// {
//   id: number;        // no longer readonly
//   name: string;
//   price: number;
//   description?: string;
// }

const p: MutableProduct = { id: 1, name: "Widget", price: 9.99 };
p.id = 2; // must compile — id is now writable
```

### Step 6 — Bonus: `Getters<T>` with key remapping

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type ProductGetters = Getters<Product>;

// Produces:
// {
//   getId: () => number;
//   getName: () => string;
//   getPrice: () => number;
//   getDescription: () => string | undefined;
// }
```

The `string & K` intersection is needed because `K` is typed as `string | number | symbol`, and `Capitalize` only works on `string`. The intersection narrows it.

### The full standard library — what each type is built from

| Utility type | Mechanism | One-line summary |
|---|---|---|
| `Partial<T>` | Homomorphic mapped, adds `?` | Every property optional |
| `Required<T>` | Homomorphic mapped, removes `?` | Every property required |
| `Readonly<T>` | Homomorphic mapped, adds `readonly` | Every property readonly |
| `Pick<T, K>` | Homomorphic mapped over `K` | Keep only listed keys |
| `Omit<T, K>` | `Pick` + `Exclude` | Drop listed keys |
| `Record<K, V>` | Non-homomorphic mapped | Fresh object from key union + value type |
| `Exclude<T, U>` | Distributive conditional | Remove `U` members from union `T` |
| `Extract<T, U>` | Distributive conditional | Keep only `U` members in union `T` |
| `NonNullable<T>` | Distributive conditional | Remove `null` and `undefined` |
| `Parameters<F>` | Conditional + `infer` | Tuple of a function's parameter types |
| `ReturnType<F>` | Conditional + `infer` | Return type of a function |
| `Awaited<T>` | Recursive conditional | Unwrap nested `Promise<…>` |

`Exclude`, `Extract`, `NonNullable`, `Parameters`, `ReturnType`, and `Awaited` all use conditional types internally — their full mechanics belong to L06. For now, use them fluently without worrying about reimplementing them.

---

## Pitfalls

### Pitfall 1 — Forgetting that homomorphic types preserve modifiers

```ts
// You wanted all properties plain and writable:
type Snapshot<T> = {
  [K in keyof T]: T[K]; // WRONG if T has readonly properties
};

type S = Snapshot<Product>;
// s.id is STILL readonly — inherited from Product
```

Fix: explicitly strip the modifier you don't want.

```ts
type Snapshot<T> = {
  -readonly [K in keyof T]-?: T[K]; // strips both readonly and optional
};
```

Only do this if you genuinely want the stripping. The point is: be deliberate.

### Pitfall 2 — Using `Record` when you mean `Partial`

```ts
// Trying to make a "bag of Product fields":
type Bag = Record<keyof Product, Product[keyof Product]>; // WRONG

// This creates: { id: string | number | undefined; name: string | number | undefined; ... }
// because Product[keyof Product] is the union of ALL value types.
```

Fix: use `Partial<Product>` or `Pick` when you want to preserve individual value types per key.

### Pitfall 3 — `Omit` over a union type produces surprising results

```ts
type A = { kind: "a"; x: number };
type B = { kind: "b"; y: string };
type AB = A | B;

type OmitKind = Omit<AB, "kind">;
// You might expect: { x: number } | { y: string }
// Actual result: {} — Omit distributes over the union in an unhelpful way
```

Fix: distribute manually.

```ts
type DistributiveOmit<T, K extends keyof any> =
  T extends any ? Omit<T, K> : never;

type OmitKind2 = DistributiveOmit<AB, "kind">;
// Now: { x: number } | { y: string }
```

This is a preview of distributive conditional types (L06), but it's worth knowing the gotcha now.

### Pitfall 4 — Iterating over `string | number | symbol` accidentally

```ts
// Key remapping with template literals requires string keys:
type Bad<T> = {
  [K in keyof T as `x_${K}`]: T[K]; // Error: K could be number or symbol
};
```

Fix: intersect with `string`.

```ts
type Good<T> = {
  [K in keyof T as `x_${string & K}`]: T[K];
};
```

### Pitfall 5 — Building utility types that are too clever

Mapped types compose. You *can* nest them, filter keys, remap names, and transform values in a single type expression. Resist the urge. If the definition takes more than a few seconds to parse, split it:

```ts
// Hard to read:
type Nightmare<T> = {
  [K in keyof T as K extends `on${string}` ? K : never]-?:
    T[K] extends (...args: infer A) => infer R ? (...args: A) => Promise<R> : never;
};

// Better:
type EventKeys<T> = keyof T extends infer K
  ? K extends `on${string}` ? K : never
  : never;

type AsyncHandler<F> = F extends (...args: infer A) => infer R
  ? (...args: A) => Promise<R>
  : never;

type AsyncEvents<T> = {
  [K in EventKeys<T> & keyof T]-?: AsyncHandler<T[K]>;
};
```

The second version is longer but each piece has a name and a testable meaning.

### Pitfall 6 — Confusing `Omit` and `Exclude`

These are frequently mixed up:

- `Omit<T, K>` operates on **object types** — it removes *properties* named `K` from `T`.
- `Exclude<T, U>` operates on **union types** — it removes *members* of union `T` that match `U`.

```ts
type WithoutId   = Omit<Product, "id">;       // removes the id property
type WithoutStr  = Exclude<string | number | boolean, string>; // removes string from union → number | boolean
```

---

## Terms used

**Mapped type** — A type expression of the form `{ [K in SomeUnion]: ValueType }` that produces a new object type by iterating over a union of keys.

**Iteration clause** — The `[K in ...]` part of a mapped type, analogous to a `for...of` loop at the type level.

**Indexed access type** — `T[K]` — looks up the type of property `K` in type `T`. Used in the value position of mapped types to copy individual property types.

**Homomorphic mapped type** — A mapped type that iterates directly over `keyof T`, causing TypeScript to automatically copy source modifiers (`readonly`, `?`) unless overridden.

**Non-homomorphic mapped type** — A mapped type that iterates over a manually supplied union (not `keyof T`), producing plain properties with no inherited modifiers. `Record<K, V>` is the canonical example.

**Modifier** — `readonly` and `?` annotations on object properties. Mapped types can add (`+`) or remove (`-`) them.

**`+`/`-` modifier prefix** — Syntax that explicitly adds (`+`) or removes (`-`) a property modifier inside a mapped type. The `+` is the default and usually omitted; `-` is the important one.

**Key remapping (`as`)** — The `as` clause inside a mapped type iteration that transforms or filters key names, optionally using template literal types.

**Distributive** — A quality of conditional types (and some mapped types) whereby they apply independently to each member of a union, rather than to the union as a whole. See L06 for the full story.

**Utility type** — A generic type alias in TypeScript's standard library (`Partial`, `Pick`, `Omit`, etc.) that performs a common type transformation. All are defined using the same mapped and conditional type syntax available to user code.

**`Exclude<T, U>`** — A conditional utility type that removes from union `T` any member assignable to `U`. Used inside `Omit`.

**`Extract<T, U>`** — The complement of `Exclude`: keeps only members of `T` assignable to `U`.

**`NonNullable<T>`** — Removes `null` and `undefined` from a type. Equivalent to `Exclude<T, null | undefined>`.

**`Parameters<F>`** — Extracts a function type's parameter list as a tuple. Uses `infer` internally (L06).

**`ReturnType<F>`** — Extracts a function type's return type. Uses `infer` internally (L06).

**`Awaited<T>`** — Recursively unwraps `Promise<…>` layers. Uses recursive conditional types internally.

---

## Going deeper

**Read the source.** In VS Code, ctrl-click any built-in utility type to jump to `lib.es5.d.ts` (or whichever lib file defines it). You now have enough vocabulary to read every definition there. Make this a habit.

**`Record` is the workhorse for runtime lookups.** The pattern `Record<string, T>` for index signatures and `Record<UnionOfKeys, Value>` for exhaustive maps appears constantly in application code. If you find yourself writing `{ [key: string]: T }` everywhere, reach for `Record`.

**Distributive `Omit` over discriminated unions** comes up the moment you start building state machines. The `DistributiveOmit` pattern shown in the Pitfalls section is the idiomatic fix and worth committing to muscle memory.

**Template literal types** (L07) plug directly into the key remapping (`as`) slot. Once you learn them, the `Getters<T>` pattern becomes genuinely useful — generating event maps, API client shapes, and more from a single source type.

**`infer` unlocks the conditional utility types.** You used `Parameters`, `ReturnType`, and `Awaited` as black boxes today. In L06, you'll implement them yourself and understand exactly how `infer` extracts types from within a structural position — completing the picture of how TypeScript's standard library is authored.

> Next rung (L06): **Conditional Types and `infer`** — you'll learn to branch at the type level and pull types out of positions inside `extends` clauses, which is how `ReturnType`, `Parameters`, `Awaited`, and every other "extractor" utility type is actually built.
