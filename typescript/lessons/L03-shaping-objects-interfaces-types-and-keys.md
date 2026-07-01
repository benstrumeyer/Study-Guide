# Shaping Objects: Interfaces, Type Aliases, and Key Operators

> **Derive, don't re-declare**: query existing structures with `keyof`, `typeof`, and indexed access instead of duplicating shapes by hand.

**Tier:** Novice  ·  **Lesson handle:** Given a `const` config object, derive its type with `typeof`, derive the union of valid keys with `keyof`, and write a `getConfigValue` accessor whose return type is the indexed-access type for whichever key is passed — so the call site gets the exact value type, not a widened one.

---

## Intuition

Imagine you work at a hotel. The front desk has a single laminated card listing every room category and its nightly rate:

```
Suite      → $450
Deluxe     → $220
Standard   → $110
```

Now suppose another department needs to look up rates. The wrong move is to type up a second copy of the card. The moment a rate changes, the two copies drift out of sync, and nobody knows which one is correct.

The right move is to photocopy the original — or better, to write a procedure that says: "go read whatever the front-desk card says for that category." One source of truth, derived access everywhere else.

TypeScript's `typeof`, `keyof`, and indexed-access types (`T[K]`) are exactly that photocopier. Your runtime object is the laminated card. Rather than re-declaring its shape a second time as a type, you derive the type directly from the object. When the object changes, every derived type updates automatically at the next compile.

This lesson is about that shift in habit: from *writing* types to *querying* types.

---

## What's Actually Happening

Before we touch the query operators, we need to understand the two ways TypeScript lets you name a shape, and the mechanics that differ between them.

### Interfaces vs. Type Aliases

Both `interface` and `type` can describe object shapes, and for most everyday use they are interchangeable. The differences are real but narrow.

**`interface`** declares a named object type. It is open — you can add members to it later via *declaration merging*, and it participates in `extends` chains naturally.

```typescript
interface User {
  id: number;
  name: string;
}

// Declaration merging: a second interface with the same name
// merges its members into the first.
interface User {
  email: string;
}

// Result: User now has id, name, AND email.
const u: User = { id: 1, name: "Ada", email: "ada@example.com" };
```

Declaration merging is how library authors add members to built-in types (like `Window` or `Request`) without forking the original declaration. It is a deliberate extension point, not a bug.

**`type`** creates a type alias — a name for any type expression, not just object shapes. Type aliases can express things interfaces cannot: unions, intersections, tuples, mapped types, conditional types, and template literal types. They are closed; once declared, you cannot reopen a type alias and merge members into it.

```typescript
type Point = { x: number; y: number };         // object shape
type ID = string | number;                      // union — impossible with interface
type Pair<T> = [T, T];                          // tuple — impossible with interface
```

**Practical rule:** Use `interface` when you are defining a public-facing contract that other code might need to extend (API response shapes, plugin interfaces, anything in a `.d.ts` file). Use `type` for everything else — especially unions, intersections, and derived types. Most day-to-day application code lands in `type`.

---

### Optional and Readonly Members

Both `interface` and `type` support two modifiers on members.

**`?` — optional.** The property may be absent. Its type becomes `T | undefined`.

```typescript
interface Config {
  host: string;
  port?: number;  // may be omitted; type is number | undefined
}

const c: Config = { host: "localhost" };  // valid — port is optional
```

**`readonly` — immutable after construction.** TypeScript will error if you attempt to reassign the property.

```typescript
interface Point {
  readonly x: number;
  readonly y: number;
}

const p: Point = { x: 3, y: 4 };
p.x = 9;  // Error: Cannot assign to 'x' because it is a read-only property.
```

`readonly` is a compile-time guard only. It does not freeze the object at runtime. If you need deep immutability at runtime, you still need `Object.freeze` or a library. But `readonly` is invaluable for catching accidental mutation in your own code.

---

### Index Signatures

Sometimes you don't know the property names at compile time, only their shape. An index signature covers all possible keys of a given type.

```typescript
interface StringMap {
  [key: string]: string;
}

const headers: StringMap = {
  "Content-Type": "application/json",
  "Authorization": "Bearer abc123",
};
```

Index signatures have a sharp edge: every named property in the same interface must be assignable to the index signature's value type. This often forces the value type to be wider than you want. A common workaround is to use `Record<string, string>` (the built-in utility type, covered in L05) or a `Map`. Use index signatures sparingly and only when the open-ended key space is genuine.

---

### Intersection Types (`&`)

The `&` operator combines two types into one that must satisfy both. It is the type-level equivalent of "AND."

```typescript
type Timestamped = {
  createdAt: Date;
  updatedAt: Date;
};

type Named = {
  name: string;
};

type NamedRecord = Named & Timestamped;
// Equivalent to: { name: string; createdAt: Date; updatedAt: Date }
```

Intersection is commonly used to compose mixins — adding a cross-cutting concern (timestamps, soft-delete markers, audit fields) to an existing domain type without touching its original declaration.

**Where intersections conflict with unions.** Intersection and union interact in ways that surprise newcomers. If you intersect two unions, TypeScript distributes the intersection across the union members. The result is usually correct but can be complex to read. More importantly, if you intersect two primitive types that have no overlap — `string & number` — you get `never`, which is the empty type (the type with no values). This is TypeScript's way of telling you the combination is impossible.

```typescript
type Impossible = string & number;  // never
```

When you see `never` appear unexpectedly in an intersection, it almost always means two types you tried to combine have a property with conflicting, incompatible types. Read the error: TypeScript will point at the colliding member.

---

### Excess Property Checks

TypeScript applies an extra check when you assign an object *literal* directly to a typed variable. If the literal has a property that isn't in the target type, TypeScript errors — even though structurally the object is compatible.

```typescript
interface Options {
  timeout: number;
}

// Error: Object literal may only specify known properties,
// and 'retries' does not exist in type 'Options'.
const opts: Options = { timeout: 3000, retries: 5 };
```

But if you assign through an intermediate variable, the check doesn't apply:

```typescript
const raw = { timeout: 3000, retries: 5 };
const opts: Options = raw;  // No error — structural check only
```

This asymmetry exists because object literals are almost always freshly created and their extra properties are almost always typos or vestigial code. Assigning through a variable suggests intentionality — you built something general-purpose and are narrowing it. The excess property check is TypeScript's way of catching the common mistake without making structurally-sound intermediate use painful.

**Implication for your code:** When you see an excess-property error, don't reach for the intermediate-variable trick as a first instinct. Ask whether the extra property should be in the type, or whether the object literal was a mistake.

---

### The Three Query Operators

This is the core of the lesson. These three operators let you derive types from existing structures rather than restating them.

#### `typeof` — lift a runtime value into a type

In TypeScript, `typeof` has two personalities depending on where it appears.

In a *value* position (a runtime expression), `typeof x` evaluates at runtime and returns a string like `"string"`, `"number"`, `"object"`. You already know this from JavaScript.

In a *type* position — after a `:`, `=`, or the `type` keyword — `typeof x` is a TypeScript operator that produces the *static type* of `x`. It never appears in the emitted JavaScript.

```typescript
const palette = {
  primary: "#3B82F6",
  secondary: "#10B981",
  danger: "#EF4444",
} as const;  // (we'll explain as const shortly)

type Palette = typeof palette;
// Equivalent to:
// {
//   readonly primary: "#3B82F6";
//   readonly secondary: "#10B981";
//   readonly danger: "#EF4444";
// }
```

The `as const` assertion tells TypeScript: "don't widen these string literals to `string`. Lock them to their exact literal types." Without `as const`, `typeof palette` would give you `{ primary: string; secondary: string; danger: string }` — which is broader than what you actually have. With `as const`, you get the precise literal types, which is exactly what you want when you plan to derive further types from the object.

**Mental model for `typeof` in type position:** it is a camera pointed at a runtime value, capturing its static shape as a type.

---

#### `keyof` — the union of a type's keys

`keyof T` produces a union of the string (or number, or symbol) literal types that are the known keys of `T`.

```typescript
type Palette = {
  primary: string;
  secondary: string;
  danger: string;
};

type PaletteKey = keyof Palette;
// "primary" | "secondary" | "danger"
```

`keyof` is commonly chained with `typeof` to get the keys of a runtime object:

```typescript
const palette = { primary: "#3B82F6", secondary: "#10B981", danger: "#EF4444" } as const;

type PaletteKey = keyof typeof palette;
// "primary" | "secondary" | "danger"
```

Read the chain right-to-left: `typeof palette` gives you the type of the object, then `keyof` gives you the union of its keys.

**Why this matters:** Instead of writing `"primary" | "secondary" | "danger"` by hand (and updating it every time the object changes), you derive it. The union stays in sync automatically.

---

#### Indexed Access (`T[K]`) — read a member's type

Given a type `T` and a key `K` that is a valid key of `T`, `T[K]` gives you the type of that member.

```typescript
type Palette = {
  primary: string;
  secondary: string;
  danger: string;
};

type PrimaryColor = Palette["primary"];  // string
```

You can use a union as the key, and indexed access distributes over it:

```typescript
type AnyColor = Palette["primary" | "danger"];  // string | string → string
```

That example is trivial because all values are `string`. The power shows when value types differ:

```typescript
type Config = {
  host: string;
  port: number;
  debug: boolean;
};

type ConfigValues = Config[keyof Config];  // string | number | boolean
```

And the real payoff: when you combine `typeof`, `keyof`, and indexed access in a generic function, the return type is *precise* — the compiler knows exactly which value type corresponds to which key.

---

### Putting It All Together: The `getConfigValue` Accessor

Here is the artifact this lesson builds toward. Read it carefully; every piece has a reason.

```typescript
const config = {
  host: "localhost",
  port: 3000,
  debug: false,
  version: "1.0.0",
} as const;

// Step 1: derive the type from the value
type Config = typeof config;
// { readonly host: "localhost"; readonly port: 3000;
//   readonly debug: false; readonly version: "1.0.0" }

// Step 2: derive the union of valid keys
type ConfigKey = keyof Config;
// "host" | "port" | "debug" | "version"

// Step 3: write an accessor with a precise return type
function getConfigValue<K extends ConfigKey>(key: K): Config[K] {
  return config[key];
}

// Call sites get exact types:
const h = getConfigValue("host");    // type: "localhost"
const p = getConfigValue("port");    // type: 3000
const d = getConfigValue("debug");   // type: false
```

Walk through what TypeScript does at each call site:

1. You call `getConfigValue("host")`.
2. TypeScript infers `K = "host"`.
3. The return type `Config[K]` becomes `Config["host"]`, which is the literal type `"localhost"`.
4. `h` is typed as `"localhost"` — not `string`, not `string | number | boolean`, but exactly `"localhost"`.

Without `as const`, `typeof config` would give widened types (`string`, `number`, `boolean`), and you'd lose the precision. Without the generic `K extends ConfigKey`, the return type would have to be `Config[ConfigKey]` — the union of all value types — and you'd lose the per-key resolution. The three pieces work together.

---

## The Workflow (Copy This)

Follow these steps every time you find yourself about to re-declare a type you could derive.

**1. Identify your source of truth.**
Is there already a runtime object, a class, or an existing type that has the shape you need? If yes, skip the hand-written type declaration.

**2. Apply `as const` to runtime objects you'll query.**
Without it, TypeScript widens string and number literals, and you lose precision in derived types.

```typescript
const STATUS = { active: 1, inactive: 0, pending: 2 } as const;
```

**3. Derive the type with `typeof`.**

```typescript
type Status = typeof STATUS;
// { readonly active: 1; readonly inactive: 0; readonly pending: 2 }
```

**4. Derive valid keys with `keyof`.**

```typescript
type StatusKey = keyof Status;
// "active" | "inactive" | "pending"
```

**5. Write accessors with a generic `K extends <KeyUnion>` and return type `T[K]`.**

```typescript
function getStatus<K extends StatusKey>(key: K): Status[K] {
  return STATUS[key];
}
```

**6. Verify at call sites.**
Hover the return value in your editor. Confirm you see the exact literal type, not a widened union.

**7. When composing shapes, use `&` for intersection.**
Combine narrow, focused types rather than writing one giant shape. Each piece should have a clear single responsibility.

```typescript
type AuditFields = { createdAt: Date; updatedAt: Date };
type SoftDelete  = { deletedAt: Date | null };
type Post        = { id: string; title: string; body: string };
type AuditedPost = Post & AuditFields & SoftDelete;
```

---

## Produce the Artifact

Here is a skeleton. Fill in every `// TODO` so the file compiles with zero errors and the commented-out assertions hold.

```typescript
// ── config.ts ────────────────────────────────────────────────

// 1. Define the config object. Use `as const` so literals are preserved.
const appConfig = {
  apiUrl:      "https://api.example.com",
  timeout:     5000,
  retries:     3,
  featureFlag: true,
} as const;

// 2. Derive the Config type from the object.
type AppConfig = // TODO

// 3. Derive the union of valid keys.
type AppConfigKey = // TODO

// 4. Write the generic accessor.
//    - K must be constrained to AppConfigKey
//    - return type must be AppConfig[K]
function getAppConfigValue</* TODO */>(key: /* TODO */): /* TODO */ {
  // TODO: return the value
}

// ── Verify these compile and produce the exact types shown ───

const url     = getAppConfigValue("apiUrl");      // should be: "https://api.example.com"
const timeout = getAppConfigValue("timeout");     // should be: 5000
const retries = getAppConfigValue("retries");     // should be: 3
const flag    = getAppConfigValue("featureFlag"); // should be: true

// 5. Define two focused types and compose them with &.
type Identifiable = {
  // TODO: id of type string
};

type Timestamped = {
  // TODO: createdAt of type Date, updatedAt of type Date
};

// 6. Compose them into a BaseEntity type using intersection.
type BaseEntity = // TODO

// 7. Extend BaseEntity for a specific domain type.
type Product = BaseEntity & {
  name:     string;
  price:    number;
  inStock:  boolean;
};

// 8. Write a function that accepts a Product and returns just its
//    Identifiable portion. Use indexed access on the return type
//    to make the id field's type precise.
function getProductId(product: Product): Product["id"] {
  return product.id;
}

// ── Bonus: index signature ───────────────────────────────────

// 9. Declare a type HttpHeaders that accepts any string key
//    and maps it to a string value.
type HttpHeaders = // TODO

// Verify:
const headers: HttpHeaders = {
  "Content-Type": "application/json",
  "X-Request-Id": "abc-123",
};
```

**Reference solution** (don't peek until you've tried):

```typescript
type AppConfig    = typeof appConfig;
type AppConfigKey = keyof AppConfig;

function getAppConfigValue<K extends AppConfigKey>(key: K): AppConfig[K] {
  return appConfig[key];
}

type Identifiable = { id: string };
type Timestamped  = { createdAt: Date; updatedAt: Date };
type BaseEntity   = Identifiable & Timestamped;

type HttpHeaders  = { [key: string]: string };
```

---

## Pitfalls

### 1. Forgetting `as const` and losing literal types

**Symptom:** `typeof myObj` gives you `{ host: string; port: number }` instead of `{ host: "localhost"; port: 3000 }`. Your indexed-access return type is too wide.

**Fix:** Add `as const` to the object definition. This narrows every property to its literal type and marks them `readonly`. The trade-off is that the object is now immutable at the type level — which is usually what you want for a config object.

```typescript
// Before — wide types
const config = { host: "localhost", port: 3000 };
type H = (typeof config)["host"];  // string ❌

// After — literal types
const config = { host: "localhost", port: 3000 } as const;
type H = (typeof config)["host"];  // "localhost" ✅
```

---

### 2. Using `typeof` in value position when you meant type position

**Symptom:** You write `const t: typeof config = ...` and it works, but then you write `const k = typeof config` and get the string `"object"` at runtime.

**Fix:** Remember the two modes. In a runtime expression, `typeof x` is JavaScript and returns a string. In a type annotation (after `:` or `=` in a `type` statement), `typeof x` is TypeScript and returns a type. The same keyword, two contexts.

```typescript
// Type position — TypeScript operator:
type Config = typeof config;   // produces a type

// Value position — JavaScript operator:
const s = typeof config;       // produces "object" at runtime
```

---

### 3. Intersection producing `never` for conflicting property types

**Symptom:** You intersect two types and a property's type becomes `never`. TypeScript errors anywhere you try to assign to it.

**Fix:** Check whether both types declare the same property name with incompatible types. `string & number` is `never` because no value can be both a string and a number simultaneously.

```typescript
type A = { id: string };
type B = { id: number };
type C = A & B;   // { id: never } — nothing can satisfy both string and number
```

The solution is to align the types (use the same type for `id` in both), rename one of the properties, or reconsider whether the intersection is the right tool.

---

### 4. Reaching for the intermediate-variable trick to silence excess property checks

**Symptom:** You see "Object literal may only specify known properties" and immediately assign through a variable to make the error go away.

**Fix:** Don't. Read the error. The extra property is almost always a typo or a misunderstanding of the target type. The right fix is either:
- Remove the extra property if it's a typo.
- Add the property to the interface/type if it genuinely belongs there.
- Use a wider type (like a type with an index signature) if the open-ended properties are intentional.

The escape valve (intermediate variable) is occasionally correct but should be the last resort, not the first.

---

### 5. Adding an index signature and discovering that named properties must conform to it

**Symptom:** You write:

```typescript
interface Broken {
  count: number;         // Error!
  [key: string]: string; // index says value is string
}
```

TypeScript errors because `count: number` violates the `[key: string]: string` constraint — every named property must be assignable to the index type.

**Fix:** Widen the index signature's value type to include all your named property types:

```typescript
interface Fixed {
  count: number;
  [key: string]: string | number;
}
```

Or separate the named and dynamic parts using an intersection:

```typescript
type Named   = { count: number };
type Dynamic = { [key: string]: string };
type Combined = Named & Dynamic;
// Note: this still has the same underlying constraint — use with care.
```

The cleanest solution is usually to avoid index signatures on interfaces that also have named properties. Prefer a `Map<string, string>` or `Record<string, string>` for the dynamic portion and a separate type for the fixed portion.

---

### 6. Confusing `interface extends` with intersection (`&`)

**Symptom:** You aren't sure whether to write `interface Child extends Parent { ... }` or `type Child = Parent & { ... }`.

**Fix:** They are semantically very close but differ in two ways:

- `extends` validates that the child's overriding members are assignable to the parent's. `&` does not validate; it just intersects, and conflicts collapse to `never`.
- `extends` only works on object-shaped types. `&` works on any types.

For class-like hierarchies where you expect subtyping and want validation, prefer `extends`. For composing mixins and cross-cutting concerns where the types are peers, prefer `&`.

---

### 7. Hand-writing a key union that drifts from the object

**Symptom:** You define `type ConfigKey = "host" | "port" | "debug"` by hand, then later add `"version"` to the config object but forget to update `ConfigKey`. The accessor now rejects valid keys.

**Fix:** This is exactly the problem `keyof typeof` solves. Delete the hand-written union and derive it:

```typescript
// Before — brittle:
type ConfigKey = "host" | "port" | "debug";

// After — always in sync:
type ConfigKey = keyof typeof config;
```

---

## Terms Used

**Interface** — A named, open object type declared with the `interface` keyword. Supports declaration merging (same name, multiple declarations, merged result) and `extends`.

**Type alias** — A name for any type expression, declared with `type Name = ...`. Cannot be reopened for declaration merging. Supports unions, intersections, tuples, and all advanced type expressions that `interface` cannot express.

**Declaration merging** — TypeScript's behavior of combining two or more interface declarations with the same name into a single merged type. Does not apply to type aliases.

**Optional member (`?`)** — A property or parameter that may be absent. Its type is widened to `T | undefined` by the compiler.

**Readonly member** — A property that cannot be reassigned after object construction. Enforced at compile time only; the runtime object is not frozen.

**Index signature** — A declaration of the form `[key: string]: ValueType` that covers all dynamic string keys on an object. Every named member in the same type must be assignable to the index value type.

**Intersection type (`&`)** — A type that must satisfy all constituent types simultaneously. Equivalent to "A AND B." Conflicting primitive members collapse to `never`.

**Excess property check** — A TypeScript check applied only to object *literals* assigned to a typed location. Errors if the literal has properties not present in the target type. Does not apply to assignments through intermediate variables.

**`typeof` (type position)** — A TypeScript operator that, when used in a type annotation rather than a runtime expression, produces the static type of a value. Erased at compile time; produces no JavaScript.

**`as const`** — A TypeScript assertion that narrows an object or array literal's type from widened base types to exact literal types, and marks all properties `readonly`. Does not change runtime behavior.

**`keyof T`** — A TypeScript operator that produces a union of the string, number, or symbol literal types that are the known keys of `T`.

**Indexed access type (`T[K]`)** — A TypeScript type expression that produces the type of property `K` on type `T`. When `K` is a union, the result is the union of all corresponding member types.

**`never`** — The empty type: a type with no values. The result of impossible intersections (`string & number`), unreachable code paths, and exhaustive checks. A function that throws unconditionally has return type `never`.

---

## Going Deeper

### What to study next

**Generics (L04)** — Now that you can *query* types with `keyof`, `typeof`, and indexed access, the natural next step is to *parameterize* over them. L04 shows how to write functions and types that are generic over their type parameters, with the generic accessor from this lesson (`function getConfigValue<K extends ConfigKey>(key: K): Config[K]`) as the motivating pattern.

**Utility types (L05)** — `Partial<T>`, `Required<T>`, `Readonly<T>`, `Pick<T, K>`, `Omit<T, K>`, and `Record<K, V>` are all built from `keyof`, indexed access, and mapped types. Once you've completed L04, you'll read their implementations and find them unsurprising.

**Declaration files (L08)** — `typeof` in type position is also how you describe the shape of external JavaScript modules that have no types: you write a `.d.ts` file that declares the module's exports, and consumers use `typeof` and indexed access to derive types from those declarations.

### The bridge to L04

Every use of `keyof` and indexed access in this lesson had the key hardcoded: `Config["host"]`, `Config[ConfigKey]`. The moment you want to write a *function* that accepts an arbitrary key and returns the precisely-typed value, you need a type parameter — a placeholder that TypeScript fills in per call site. That is the subject of L04: generics.

The `getConfigValue` function you built here is already a generic. L04 will explain exactly what `<K extends ConfigKey>` means, why the constraint matters, how TypeScript infers `K` at each call site, and when not to reach for a generic at all.

---

*Lesson L03 of "TypeScript — Typing JavaScript at Scale." Builds on L01 (annotations, inference, escape hatches) and L02 (literal types, unions, narrowing). Leads into L04 (generics).*
