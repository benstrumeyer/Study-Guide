# Generics: Parameterizing Over Types

> **One definition, infinite precision**: generics let a single function or type serve every shape without sacrificing what the compiler knows about each one.

**Tier:** Intermediate  ·  **Lesson handle:** Write a fully generic, constrained `pick<T, K extends keyof T>(obj, keys)` whose return type is exactly `Pick<T, K>`, with type parameters inferred entirely from the call site.

---

## Intuition

Imagine you run a copy shop. A customer hands you a document — a tax return, a birthday card, a legal brief — and you make a copy. You do not need to know what the document says. You do not need a separate machine for tax returns and a different one for birthday cards. One copier, every shape of document, and the copy comes out exactly matching the original.

Generics are that copier.

Before generics, you had two bad options. You could write a separate function for every type you cared about — `copyString`, `copyNumber`, `copyUser` — which is just repetition. Or you could use `any`, which is like accepting a document, feeding it through a shredder, and handing back a pile of confetti: technically something came out, but all the structure is gone.

A generic function instead says: "I don't know the exact type yet, but I'll give it a name — call it `T` — and I promise that whatever comes in as `T`, the same `T` comes back out." The name `T` travels through the function signature like a variable, carrying the caller's actual type alongside it. By the time the caller gets the result, the compiler has substituted the real type back in and knows exactly what they have.

The key insight that separates generics from `any` is that `T` is *a specific unknown* — the compiler picks it once per call and holds it fixed. With `any`, every hole in the type system is independent and unchecked. With `T`, every place `T` appears in a signature must agree.

---

## What's actually happening

### Type parameters: variables at the type level

A type parameter is declared in angle brackets immediately after the function name (or before the parameter list in a type alias or interface). It is a placeholder that the compiler fills in when it sees actual arguments:

```typescript
function identity<T>(value: T): T {
  return value;
}

const s = identity("hello"); // T inferred as string; return type is string
const n = identity(42);      // T inferred as number; return type is number
```

The compiler performs *type argument inference*: it looks at what you passed, determines what `T` must be to make the types match, and substitutes that throughout the rest of the signature. You rarely write `identity<string>("hello")` explicitly — you let inference do the work.

### Constraints with `extends`

A bare `T` can be anything — `string`, `null`, a class instance, an array. That flexibility is fine for `identity`, but most useful generic functions need `T` to have certain capabilities. You express that with `extends`:

```typescript
function getLength<T extends { length: number }>(value: T): number {
  return value.length;
}

getLength("hello");        // fine: string has .length
getLength([1, 2, 3]);      // fine: array has .length
getLength({ length: 5 });  // fine: object has .length
getLength(42);             // error: number has no .length
```

`T extends { length: number }` does not mean `T` *is* `{ length: number }`. It means `T` must be *at least* that shape — it can carry more properties, but it must carry at least those. The constraint narrows the space of legal callers without collapsing `T` into a fixed type.

### Using one type parameter to constrain another

This is where generics become genuinely powerful. A second type parameter can reference the first:

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```

`K extends keyof T` says: "`K` must be one of the known keys of `T`." And `T[K]` is the *indexed access type* — the type of `T` at property `K`. Put together, the return type is not `any` or `unknown`; it is exactly the type of that specific property on that specific object. The compiler tracks the whole chain.

```typescript
const user = { name: "Ada", age: 35 };

const name = getProperty(user, "name"); // type: string
const age  = getProperty(user, "age");  // type: number
getProperty(user, "email");             // error: "email" not in keyof typeof user
```

### How inference works at call sites

When you call `getProperty(user, "name")`, the compiler:

1. Looks at the first argument `user` and infers `T = { name: string; age: number }`.
2. Looks at the second argument `"name"` and infers `K = "name"`.
3. Checks the constraint: is `"name"` in `keyof { name: string; age: number }`? Yes.
4. Computes the return type `T[K]` = `{ name: string; age: number }["name"]` = `string`.

Every step is mechanical substitution. Understanding this chain is the key to writing constraints that cooperate with inference rather than fighting it.

### Default type parameters

Type parameters can have defaults, which kick in when no argument is provided and inference cannot determine a value:

```typescript
interface Box<T = string> {
  value: T;
}

const a: Box = { value: "hello" };      // T defaults to string
const b: Box<number> = { value: 42 };   // T explicitly number
```

Defaults are most useful in interfaces and type aliases that consumers will use without always needing to spell out the type argument. In functions, inference almost always fills the gap, so defaults are less common there.

### Generic interfaces and type aliases

Generics are not limited to functions. Any shape that needs to be reused across types can be parameterized:

```typescript
interface Result<T> {
  data: T;
  error: string | null;
}

type Pair<A, B> = { first: A; second: B };
```

And generic classes follow the same pattern — the type parameter is declared on the class and shared across all its methods and properties. Every instance is tied to the specific `T` chosen at construction time.

---

## The workflow (copy this)

Follow these steps when you suspect a generic is warranted:

1. **Write the concrete version first.** Before reaching for `<T>`, implement the function for one specific type. Get it working. Understand what actually needs to vary.

2. **Identify what changes across call sites.** Look at every place you'd call this function with a different type. What is structurally different? That is your type parameter.

3. **Name the parameter and replace the concrete type.** Swap the specific type for `T` (or a more descriptive name — `TItem`, `TKey`, `TValue` are all fine when they clarify intent). Add `<T>` to the function signature.

4. **Add constraints only for capabilities you actually use.** If the body accesses `.length`, add `T extends { length: number }`. If you index with a key, add `K extends keyof T`. Do not constrain preemptively.

5. **Check that inference works at every call site.** Try calling the function without explicit type arguments. If inference fails — if you get `unknown` where you expected a real type — your constraints or return type may need adjustment.

6. **Ask: is the generic earning its complexity?** If the function only ever gets called with two or three known types, a union or overload may be simpler. If the generic body requires multiple casts or workarounds to satisfy the compiler, reconsider the design.

7. **Verify the return type.** The whole point is precision. Check that the inferred return type at each call site is exactly what the caller needs, not a widened approximation.

---

## Produce the artifact

The deliverable for this lesson is a `pick` function — a constrained generic that extracts a subset of properties from an object and returns a new object whose type is exactly the selected properties, nothing wider.

### Step 1: understand the goal

`pick(user, ["name", "age"])` should return `{ name: string; age: number }` when `user` is `{ name: string; age: number; role: string }`. The return type should not be `object`, not `Partial<typeof user>`, not `any` — it should be the precise intersection of the input type and the requested keys.

TypeScript's built-in `Pick<T, K>` utility type gives us exactly that type. Our job is to implement the *function* that produces a value with that type.

### Step 2: the signature

```typescript
function pick<T, K extends keyof T>(obj: T, keys: readonly K[]): Pick<T, K> {
  // implementation goes here
}
```

Breaking this down:

- `T` — the type of the source object. Inferred from the first argument.
- `K extends keyof T` — the keys to pick. Must be actual keys of `T`. Inferred from the second argument.
- `keys: readonly K[]` — an array of those keys. Using `readonly` means the caller can pass a `const` array without issue.
- `Pick<T, K>` — the return type. This is the built-in utility type that constructs `{ [P in K]: T[P] }`. We get it for free; we just have to produce a value that matches it.

### Step 3: the implementation

```typescript
function pick<T, K extends keyof T>(obj: T, keys: readonly K[]): Pick<T, K> {
  const result = {} as Pick<T, K>;
  for (const key of keys) {
    result[key] = obj[key];
  }
  return result;
}
```

The cast `{} as Pick<T, K>` is one of the rare legitimate uses of a type assertion. We are building the object incrementally, and TypeScript cannot verify that the loop populates every required key — it does not do that kind of flow analysis on dynamic key sets. The assertion tells the compiler: "I know what I am doing here; the runtime behavior guarantees this is correct." Because the implementation is short and obviously correct, this is acceptable. We are not hiding a bug behind the cast.

### Step 4: verify inference at call sites

```typescript
const user = {
  name: "Grace Hopper",
  age: 85,
  role: "engineer",
  department: "navy",
};

// No explicit type arguments anywhere — inference handles everything.
const preview = pick(user, ["name", "role"]);
//    ^? { name: string; role: string }

const summary = pick(user, ["age"]);
//    ^? { age: number }

// Type error — "email" is not a key of user:
const bad = pick(user, ["name", "email"]);
//                             ^^^^^^^^ error
```

Hover over `preview` in your editor. The type should read exactly `{ name: string; role: string }` — not `Pick<typeof user, "name" | "role">` (though that is equivalent), not `Partial<typeof user>`. The precision is the point.

### Step 5: the over-engineering note

> If you find yourself writing `pick` once, for one known object shape, in a small script — just write `const preview = { name: user.name, role: user.role }`. The destructured object literal is three tokens shorter, immediately readable, and needs no type machinery at all. Reach for the generic `pick` when you genuinely need it to work across many object shapes, or when the key list is computed at runtime.

---

## Pitfalls

### Pitfall 1: the bare-`T` trap — inferring `unknown`

If you declare a type parameter but do not constrain it usefully, and your return type depends on it, you can end up with `unknown` everywhere:

```typescript
// Bad: T is unconstrained and the return type is T[keyof T], which is unknown
function badPick<T>(obj: T, keys: (keyof T)[]): T[keyof T][] {
  return keys.map(k => obj[k]);
}

const result = badPick(user, ["name"]); // type: (string | number)[] — not what we wanted
```

The fix is to introduce a second parameter `K extends keyof T` so the compiler can track the specific keys and their specific value types, not just the union of all value types.

### Pitfall 2: over-constraining — locking out valid callers

```typescript
// Too tight: forces T to be exactly Record<string, number>
function sumValues<T extends Record<string, number>>(obj: T): number {
  return Object.values(obj).reduce((a, b) => a + b, 0);
}

sumValues({ x: 1, y: 2 });         // fine
sumValues({ x: 1, label: "hi" });  // error — label is a string, not a number
```

If `sumValues` only needs values that are numbers, the constraint is correct. But if you later want to pass objects with mixed values and only sum the numeric ones, you need a different approach. Constraint tightness and API flexibility are in tension; choose deliberately.

### Pitfall 3: under-constraining — compiling lies

The opposite extreme: a constraint so loose it lets through values the body cannot actually handle:

```typescript
// Too loose: T extends object means any object, including ones with no numeric values
function sumValues<T extends object>(obj: T): number {
  // Object.values(obj) is any[], so TypeScript allows this, but it lies at runtime
  return (Object.values(obj) as number[]).reduce((a, b) => a + b, 0);
}
```

The cast hides the problem from the compiler. At runtime, passing `{ name: "Ada" }` produces `NaN`. The constraint should have been `T extends Record<string, number>`. Constraints should reflect what the body actually requires.

### Pitfall 4: explicit type arguments at every call site

```typescript
// Verbose and unnecessary — inference handles this
const result = pick<typeof user, "name" | "age">(user, ["name", "age"]);
```

If you find yourself writing type arguments explicitly at every call site, your signature is probably not set up to enable inference. Revisit the parameter order (inferrable parameters should usually come first) and whether your constraints are allowing the compiler to solve for `T` and `K` from the arguments.

### Pitfall 5: reaching for generic when a union is cleaner

```typescript
// Generic — technically correct, but is it simpler?
function formatId<T extends string | number>(id: T): string {
  return String(id);
}

// Union — obviously correct, no type machinery needed
function formatId(id: string | number): string {
  return String(id);
}
```

The generic version adds zero value here. `String(id)` works on both types; the return type is always `string` regardless of what `T` is. The union version is strictly clearer. Use a generic when the relationship between input type and output type is what you need to capture. When the output type is fixed regardless of input, a union is almost always right.

### Pitfall 6: generic classes with surprising instance typing

```typescript
class Stack<T> {
  private items: T[] = [];

  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
}

const stack = new Stack<number>();
stack.push(1);
stack.push("two"); // error — T was fixed to number at construction
```

Once a generic class is instantiated with a concrete type argument, `T` is fixed for that instance. This is usually what you want, but it surprises developers who expect to push different types into the same stack later. If you need heterogeneous storage, use `unknown[]` and narrow on the way out — not a generic class.

### Pitfall 7: the `as` escape hatch inside generic implementations

As with `pick` above, sometimes you genuinely need a type assertion inside a generic body because TypeScript cannot verify the invariant dynamically. This is acceptable in small, obviously-correct implementations. It becomes a smell when:

- The assertion is on a large complex object
- You cannot immediately explain why the assertion is safe
- The function is called in many places and a wrong type assertion would be hard to debug

When that happens, reconsider whether the generic signature is the right boundary, or whether the function needs to be restructured.

---

## Terms used

**Type parameter** — a placeholder declared in angle brackets (`<T>`) that represents an unknown-but-specific type, filled in by inference or explicit argument at each call site. Analogous to a function parameter, but operating at the type level.

**Type argument** — the concrete type substituted for a type parameter. At `pick(user, ["name"])`, TypeScript infers the type arguments `T = typeof user` and `K = "name"` automatically.

**Type argument inference** — the compiler's process of determining type arguments by examining actual value arguments. It works left-to-right through the parameter list and solves type equations to match parameters against argument types.

**Constraint** — a restriction on a type parameter expressed with `extends`, meaning "this type must be assignable to the constraint shape." Constraints narrow the domain of legal callers and unlock specific capabilities inside the function body.

**`keyof T`** — a type-level operator that produces the union of all keys of `T` as literal string (or number, or symbol) types. If `T = { name: string; age: number }`, then `keyof T = "name" | "age"`.

**Indexed access type** (`T[K]`) — the type of property `K` on type `T`, computed at the type level. `{ name: string; age: number }["name"]` resolves to `string`.

**`Pick<T, K>`** — a built-in utility type that constructs a new object type containing only the keys in `K` from `T`. Implemented as `{ [P in K]: T[P] }`. The lesson returns to this in L05 when you build it yourself.

**Default type parameter** — a fallback type used for a type parameter when no argument is supplied and inference cannot determine it. Declared as `<T = DefaultType>`.

**Generic function** — a function with one or more type parameters, allowing it to operate on a range of types while preserving the specific type relationships between its parameters and return type.

**Generic interface / type alias** — an interface or `type` declaration with type parameters, allowing the shape to be reused across many concrete types.

**`readonly` array** — `readonly T[]` or `ReadonlyArray<T>`. Prevents mutation of the array. Accepting `readonly K[]` as a parameter means the function works with both mutable and immutable arrays, which is always safer for input parameters.

---

## Going deeper

**Immediately next:** L05 (Mapped Types and the Built-in Utility Types) shows you that `Pick`, `Partial`, `Required`, and `Readonly` are not compiler magic — they are mapped types you can write yourself using `{ [P in K]: T[P] }`. Understanding generics is the prerequisite, because every mapped type uses type parameters internally. After L05, `Pick<T, K>` stops being a black box and becomes a one-liner you know by heart.

**To deepen your understanding of generics specifically:**

- **Variance** — why a `Box<Dog>` is not automatically assignable to `Box<Animal>` even when `Dog extends Animal`. This becomes important when building generic containers and callbacks. TypeScript infers variance automatically in most cases, but understanding it prevents subtle assignability bugs.

- **Conditional return types** — combining generics with conditional types (`T extends Foo ? A : B`) is covered in L06. This is how you write functions whose return type varies by more than just a type parameter substitution.

- **Overloads vs. generics** — for functions with a small, finite number of type shapes, overload signatures can be clearer than a single generic. The tradeoff is that overloads do not infer relationships between parameters, while generics do. Learn to recognize which tool is right for a given shape.

- **The `infer` keyword** — previewed in L06, this lets you extract type information *out* of other types inside a conditional, extending what constraints alone can express.

**Practice exercise:** Extend the `pick` function into a `omit<T, K extends keyof T>(obj: T, keys: readonly K[]): Omit<T, K>` — the complement that drops the listed keys and returns everything else. The runtime implementation is slightly trickier (you need `Object.keys` and a set check), but the generic signature follows the exact same pattern. Writing both cements the pattern.
