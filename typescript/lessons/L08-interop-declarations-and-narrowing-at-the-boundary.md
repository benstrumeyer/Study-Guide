# JS Interop, Declaration Files, and Boundary Narrowing

> **The outside world is untyped**: TypeScript's guarantees end where your code meets raw JavaScript, network I/O, or third-party libraries — declaration files describe the outside, and type guards safely escort values in.

**Tier:** Expert  ·  **Lesson handle:** Author a `.d.ts` that types a small untyped JS library (or augments an existing module), then write a validated boundary: a user-defined type guard `isUser(x: unknown): x is User` plus an assertion function that throws on bad input — and show that downstream code is correctly narrowed without any casts. Note where you'd reach for a runtime validator instead of a hand-written guard.

---

## Intuition

Imagine your TypeScript codebase as a well-lit, climate-controlled building. Inside, the compiler watches everything: it knows which doors lead where, which rooms are occupied, and what lives on every shelf. If you try to put a chair where a table should be, an alarm goes off at compile time — before anyone gets hurt.

Now imagine that building has loading docks. Trucks pull up constantly: a JSON payload from an API, a value from `localStorage`, a response from a fetch call, a function exported from a JavaScript library someone wrote in 2013. Those trucks come from the outside. The building has no idea what's in them. The dock worker (that's you) has two jobs:

1. **Write a manifest** — a `.d.ts` declaration file that tells the building's management system "this truck always delivers goods shaped like X." If you lie on the manifest, the building trusts you, and chaos follows.
2. **Inspect the cargo** — a type guard or assertion function that actually opens the boxes and checks. The compiler trusts your guard function unconditionally once you write it, so if your guard lies, the lie propagates silently through every downstream narrowing.

This lesson is about both jobs: authoring declaration files that describe untyped JS, and writing honest guards that escort `unknown` values into the type-safe interior.

---

## What's actually happening

### Types are erased at runtime

TypeScript compiles to plain JavaScript. Every type annotation, interface, generic, and conditional type disappears. The compiled output has no notion of `User`, `string`, or `Record<string, number>` — it has only values and control flow. This means:

- A `const x: User = JSON.parse(raw)` cast tells the compiler "trust me," but at runtime `x` is whatever the JSON contained. If the JSON is `{"name": 42}` when you expected `{"name": string}`, the compiler will never know, and downstream code blows up with a runtime error.
- Type guards are ordinary functions that return `boolean`. The `x is T` return-type annotation is a **type predicate** — a special syntax that instructs the compiler to narrow the type of `x` to `T` in the truthy branch wherever the guard is called. The compiler has zero ability to verify that your implementation is correct. It trusts the signature.

### Declaration files (`.d.ts`)

A declaration file is a TypeScript file that contains only type-level information — no executable code. It answers the question: "if I were to import this JavaScript module, what shape would its exports have?"

There are three contexts where you author them:

**1. Typing an untyped JS package that has no `@types/` package either.**
You create `<package-name>.d.ts` or use the `typeRoots`/`paths` config to point the compiler at your ambient declarations. The file uses `declare module "package-name" { ... }` syntax to describe the module's API.

**2. Augmenting an existing module** (module augmentation).
You import the module and use `declare module "existing-module" { ... }` to add properties to types that already exist. This is how you tell TypeScript "I attached a `.tenant` property to `express.Request` via middleware."

**3. Adding globals** (global augmentation).
You use `declare global { ... }` inside a module file, or a standalone `.d.ts` with no imports, to add properties to the global scope — `window.analytics`, `process.env.MY_VAR`, and so on.

### How `@types` packages work

Most popular JS libraries have community-maintained type definitions in the `@types` organization on npm (e.g., `@types/lodash`, `@types/node`). When you install one, TypeScript automatically picks it up — no configuration needed — because the compiler searches `node_modules/@types` by default. These packages are exactly what you'd write yourself: `.d.ts` files that describe the JS library's public API. When a library ships its own types in its `types` or `typings` field in `package.json`, `@types` is not needed.

### `declare` keyword

`declare` tells TypeScript "this thing exists at runtime, I'm just describing its type — don't emit any code for it." You use it:

- `declare const`, `declare function`, `declare class` — ambient value declarations
- `declare module "..."` — ambient module declarations
- `declare global { ... }` — ambient global augmentation
- `declare namespace` — ambient namespace (common in older `.d.ts` files)

### Type-only imports and exports

`import type { Foo } from "./foo"` and `export type { Foo }` are erased entirely at compile time — they can never become a runtime import. This matters in three scenarios:

- **Circular dependencies**: a type-only import breaks a runtime circular reference while keeping the type visible.
- **Bundler / transpiler isolation**: tools like esbuild or Babel that strip types without full type-checking need to know which imports are safe to drop. `import type` makes this unambiguous.
- **Verbatim module syntax**: with `"verbatimModuleSyntax": true` in `tsconfig.json`, the compiler enforces that you use `import type` for any import that becomes type-only after erasure.

### User-defined type guards (`x is T`)

```ts
function isUser(x: unknown): x is User {
  return (
    typeof x === "object" &&
    x !== null &&
    typeof (x as any).id === "number" &&
    typeof (x as any).name === "string"
  );
}
```

When you call `if (isUser(value))`, the compiler narrows `value` to `User` inside the true branch. The `x is T` syntax is the **type predicate**. Without it the function just returns a `boolean` and no narrowing happens.

### Assertion functions (`asserts x is T`)

An assertion function is the throwing counterpart to a type guard:

```ts
function assertUser(x: unknown): asserts x is User {
  if (!isUser(x)) {
    throw new TypeError(`Expected User, got ${JSON.stringify(x)}`);
  }
}
```

After calling `assertUser(value)`, the compiler narrows `value` to `User` for the rest of the enclosing scope — no `if` block required. The function either returns normally (and the assertion passed) or throws.

### Why the compiler trusts your guard unconditionally

The compiler has no way to verify that your `isUser` function actually checks every field of `User`. If you write:

```ts
function isUser(x: unknown): x is User {
  return true; // lies
}
```

TypeScript will happily narrow everything to `User`. This is a fundamental property of the system: type predicates are escape hatches that trade compiler verification for expressiveness. Your guard is a contract you sign — the compiler countersigns it without reading the fine print. This is why incorrect guards are silent runtime failures that can propagate far from the call site.

### Type predicates vs. runtime validation libraries

Hand-written guards are appropriate when:
- The shape is small and stable (2–5 fields, rarely changes)
- The boundary is internal (a JSON config file you control)
- You want zero dependencies

Runtime validation libraries (Zod, Valibot, ArkType, io-ts, and others) are appropriate when:
- The shape is large or changes frequently
- You need detailed error messages ("field `email` expected string, got undefined")
- You want the schema to be the single source of truth for both the TypeScript type and the runtime check — no drift possible

With Zod, for example, `z.infer<typeof UserSchema>` derives the TypeScript type from the schema, so the schema and the type are always in sync. Hand-written guards have no such guarantee.

---

## The workflow (copy this)

1. **Identify the boundary.** Ask: "where does `unknown` or untyped JS enter my codebase?" Common answers: `JSON.parse`, `fetch` response bodies, `localStorage.getItem`, third-party JS libraries, environment variables, IPC messages.

2. **For untyped JS libraries: check for `@types/` first.** Run `npm info @types/<package-name>` or search the DefinitelyTyped repository. If a package exists and is well-maintained, install it rather than writing your own `.d.ts`.

3. **If no `@types/` exists: author a `.d.ts`.** Create a file at a path the compiler will find (e.g., `src/types/<package>.d.ts`, or register a path in `tsconfig.json`). Use `declare module "<package-name>" { ... }` and describe only the parts of the API you actually use. You do not need to type the whole library on day one.

4. **For runtime boundaries: define your type first.** Write the TypeScript interface or type alias for the shape you expect. This is the contract.

5. **Write the type guard.** Name it `isFoo` for a type `Foo`. Return type is `x is Foo`. Check every field that matters for correctness. Be conservative: if a field might be missing, check for it.

6. **Write the assertion function** (optional but ergonomic for imperative flows). Name it `assertFoo`. Call the guard; throw a descriptive error on failure.

7. **Use them at every entry point.** Every place data enters from outside should call the guard or assertion before the data is used elsewhere.

8. **Write a test for the guard itself.** A guard is logic. Test it with objects that are missing fields, have the wrong types, are `null`, are arrays, are empty objects. Untested guards are the most dangerous code in a TypeScript codebase.

9. **Evaluate the maintenance cost.** If the shape has more than ~8 fields, or if it will evolve frequently, switch to a validation library. The schema becomes the single source of truth.

---

## Produce the artifact

Below is a complete, runnable example. It covers:
- A fake untyped JS library (`score-calc`) and its `.d.ts`
- Module augmentation of `express.Request`
- A type `User` with a guard and an assertion function
- Downstream usage showing correct narrowing
- `import type` in context

### Step 1: The untyped JS library

Imagine `score-calc` is a small npm package with no types. Its source looks something like this (you don't control it):

```js
// node_modules/score-calc/index.js  (not yours to edit)
exports.calculate = function(items) { /* ... */ return { total: 42, breakdown: [] }; };
exports.formatScore = function(score) { return score.total + " pts"; };
exports.VERSION = "3.1.0";
```

### Step 2: Author the declaration file

Create `src/types/score-calc.d.ts`:

```ts
// src/types/score-calc.d.ts
declare module "score-calc" {
  export interface ScoreItem {
    id: string;
    value: number;
    weight?: number;
  }

  export interface ScoreResult {
    total: number;
    breakdown: Array<{ id: string; contribution: number }>;
  }

  /** Calculates a weighted score from an array of items. */
  export function calculate(items: ScoreItem[]): ScoreResult;

  /** Formats a ScoreResult as a human-readable string. */
  export function formatScore(score: ScoreResult): string;

  /** The library version string. */
  export const VERSION: string;
}
```

Now you can import and use `score-calc` with full type safety:

```ts
import { calculate, formatScore } from "score-calc";

const result = calculate([{ id: "q1", value: 10 }, { id: "q2", value: 8, weight: 2 }]);
console.log(formatScore(result)); // TypeScript knows result is ScoreResult
```

### Step 3: Module augmentation (Express example)

Your middleware attaches a `tenant` property to every request. Without augmentation, `req.tenant` is an error:

```ts
// src/types/express-augment.d.ts
import "express";    // <-- this import makes this a module file, which is required for augmentation

declare module "express-serve-static-core" {
  interface Request {
    tenant?: string;
  }
}
```

Now `req.tenant` is typed everywhere in your Express handlers without any cast.

### Step 4: Define the domain type

```ts
// src/types/user.ts
export interface User {
  id: number;
  name: string;
  email: string;
  role: "admin" | "member" | "viewer";
  createdAt: string; // ISO 8601 date string
}
```

### Step 5: Write the type guard

```ts
// src/guards/isUser.ts
import type { User } from "../types/user";

/**
 * Narrows `x: unknown` to `User`.
 *
 * This guard is a runtime contract. If User gains new required fields,
 * update this function or switch to a schema-validation library.
 */
export function isUser(x: unknown): x is User {
  if (typeof x !== "object" || x === null || Array.isArray(x)) {
    return false;
  }

  const obj = x as Record<string, unknown>;

  return (
    typeof obj["id"] === "number" &&
    typeof obj["name"] === "string" &&
    typeof obj["email"] === "string" &&
    (obj["role"] === "admin" ||
      obj["role"] === "member" ||
      obj["role"] === "viewer") &&
    typeof obj["createdAt"] === "string"
  );
}
```

A few details worth noting:

- We cast to `Record<string, unknown>` (not `any`) after the object check. This lets us index into the object to check field types without losing all safety.
- We check `Array.isArray(x)` because `typeof [] === "object"` — arrays pass the object check.
- We check the literal union for `role` explicitly. A simple `typeof obj.role === "string"` would pass `"superuser"`, which is not a valid role.

### Step 6: Write the assertion function

```ts
// src/guards/assertUser.ts
import type { User } from "../types/user";
import { isUser } from "./isUser";

/**
 * Asserts that `x` is a `User`, throwing a descriptive error if not.
 * After this call, TypeScript narrows `x` to `User` for the rest of the scope.
 */
export function assertUser(x: unknown): asserts x is User {
  if (!isUser(x)) {
    throw new TypeError(
      `Expected a User object, received: ${JSON.stringify(x, null, 2)}`
    );
  }
}
```

### Step 7: Use them at the boundary

```ts
// src/api/userHandler.ts
import type { User } from "../types/user";
import { isUser } from "../guards/isUser";
import { assertUser } from "../guards/assertUser";

// --- Pattern A: type guard in a conditional ---
async function fetchUser(id: number): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  const raw: unknown = await response.json();

  if (!isUser(raw)) {
    throw new TypeError(`API returned unexpected shape for user ${id}`);
  }

  // TypeScript knows `raw` is User here — no cast needed
  return raw;
}

// --- Pattern B: assertion function (throws on bad input) ---
function processUserPayload(payload: unknown): string {
  assertUser(payload); // throws if not a User
  // After this line, `payload` is narrowed to User
  return `Processing ${payload.name} (${payload.role})`;
}

// --- Pattern C: filtering an unknown array ---
function extractUsers(data: unknown[]): User[] {
  return data.filter(isUser); // filter's overload recognizes the type predicate
}

// --- Pattern D: localStorage boundary ---
function loadCachedUser(): User | null {
  const raw = localStorage.getItem("current-user");
  if (raw === null) return null;

  let parsed: unknown;
  try {
    parsed = JSON.parse(raw);
  } catch {
    return null;
  }

  return isUser(parsed) ? parsed : null;
}
```

### Step 8: Type-only imports in context

```ts
// src/api/userService.ts

// This import is erased at runtime — only the type is used here.
// Useful when this file is processed by a transpiler that strips types
// without full type resolution.
import type { User } from "../types/user";

// This import emits actual runtime code (the guard function is called at runtime).
import { isUser } from "../guards/isUser";

export function validateAndStore(data: unknown): User {
  if (!isUser(data)) throw new TypeError("Not a user");
  storeInDatabase(data); // data is User here
  return data;
}

function storeInDatabase(user: User): void {
  // ...
}
```

### Step 9: Tests for the guard (don't skip this)

```ts
// src/guards/isUser.test.ts
import { isUser } from "./isUser";

const validUser = {
  id: 1,
  name: "Alice",
  email: "alice@example.com",
  role: "admin" as const,
  createdAt: "2024-01-01T00:00:00Z",
};

describe("isUser", () => {
  it("returns true for a valid user", () => {
    expect(isUser(validUser)).toBe(true);
  });

  it("returns false for null", () => {
    expect(isUser(null)).toBe(false);
  });

  it("returns false for an array", () => {
    expect(isUser([validUser])).toBe(false);
  });

  it("returns false when id is a string instead of number", () => {
    expect(isUser({ ...validUser, id: "1" })).toBe(false);
  });

  it("returns false when role is an invalid literal", () => {
    expect(isUser({ ...validUser, role: "superuser" })).toBe(false);
  });

  it("returns false when a required field is missing", () => {
    const { email, ...withoutEmail } = validUser;
    expect(isUser(withoutEmail)).toBe(false);
  });

  it("returns false for a primitive", () => {
    expect(isUser(42)).toBe(false);
    expect(isUser("alice")).toBe(false);
  });
});
```

---

## Pitfalls

### Pitfall 1: Using `as` instead of writing a guard

```ts
// BAD — lies to the compiler; no runtime check
const user = JSON.parse(raw) as User;

// GOOD — actually verifies the shape
if (!isUser(JSON.parse(raw))) throw new Error("bad payload");
const user = JSON.parse(raw) as User; // even this cast is now honest, though
// better still: use the narrowed value directly from the guard
```

The `as` cast is a compile-time instruction to stop checking. It does not validate anything at runtime. Every `as SomeType` on an `unknown` value is technical debt unless a guard has already validated the shape just above it.

### Pitfall 2: Forgetting `Array.isArray` in object guards

```ts
// BAD — arrays pass `typeof x === "object"`
function isThing(x: unknown): x is Thing {
  return typeof x === "object" && x !== null && /* ... */;
  // An array will reach the field checks and might accidentally pass
}

// GOOD
function isThing(x: unknown): x is Thing {
  return typeof x === "object" && x !== null && !Array.isArray(x) && /* ... */;
}
```

### Pitfall 3: Weak role/enum checks

```ts
// BAD — passes any string as role
typeof obj["role"] === "string"

// GOOD — checks only the literals that are actually valid
obj["role"] === "admin" || obj["role"] === "member" || obj["role"] === "viewer"
```

Alternatively, define a helper:

```ts
const ROLES = ["admin", "member", "viewer"] as const;
type Role = (typeof ROLES)[number];
const isRole = (x: unknown): x is Role => ROLES.includes(x as Role);
```

### Pitfall 4: Lying declaration files

```ts
// score-calc.d.ts — LYING
declare module "score-calc" {
  export function calculate(items: any[]): any; // gave up and typed as any
}
```

This compiles but defeats the purpose. If you don't know the shape, say `unknown` in the return type rather than `any`. `unknown` forces callers to narrow before use; `any` silently infects the call site.

### Pitfall 5: Module augmentation that silently does nothing

```ts
// WRONG — no import, so this is an ambient module declaration,
// not an augmentation of an existing module
declare module "express-serve-static-core" {
  interface Request { tenant?: string; }
}
```

vs.

```ts
// CORRECT — the import makes this a module file, activating augmentation
import "express";
declare module "express-serve-static-core" {
  interface Request { tenant?: string; }
}
```

Without at least one `import` or `export`, a `.d.ts` file is an "ambient" (script-mode) file, not a module. Module augmentation requires a module context.

### Pitfall 6: Guards that grow stale when the type changes

You add a required field `phoneNumber: string` to `User`, update the interface, and forget to update `isUser`. Now `isUser` happily returns `true` for objects without `phoneNumber`, and your downstream code gets a `User` with `phoneNumber === undefined`. TypeScript does not warn you. This is the most insidious failure mode.

Mitigation: co-locate the guard with the type, write exhaustive tests, and consider a validation library for types that change frequently — the schema and the type stay in sync by construction.

### Pitfall 7: Asserting on nested unknown values

A guard that only checks the top-level shape is not sufficient if nested objects also come from outside:

```ts
// BAD — only checks top-level; nested "address" is unverified
function isUser(x: unknown): x is User {
  return typeof x === "object" && x !== null &&
    typeof (x as any).id === "number" &&
    typeof (x as any).address === "object"; // address could be null, missing fields, etc.
}
```

Validate nested shapes recursively, or use a library that handles nesting automatically.

### Pitfall 8: Missing `import type` with verbatimModuleSyntax

With `"verbatimModuleSyntax": true` in `tsconfig.json`, the compiler errors if a value import is actually type-only. This flag is increasingly common in modern setups. Get in the habit of using `import type` for anything that's only used as a type annotation — it also makes the intent clear to human readers.

---

## Terms used

**Ambient declaration** — A declaration using the `declare` keyword that describes something existing at runtime without emitting any code. Used in `.d.ts` files and in `declare global`/`declare module` blocks.

**`.d.ts` file** — A TypeScript declaration file containing only type information. No executable code. The compiler uses these to understand the shapes of external JavaScript.

**`declare module "..."` (ambient module)** — A block in a `.d.ts` that describes the exports of a JavaScript module the compiler has no source for.

**Module augmentation** — Using `declare module "existing-module" { ... }` inside a module file (one that has at least one `import` or `export`) to add to or modify types already declared by that module.

**Global augmentation** — Using `declare global { ... }` inside a module file (or a top-level ambient `.d.ts`) to add declarations to the global scope.

**`@types/` packages** — Community-maintained declaration files for popular JavaScript libraries, distributed via npm under the `@types` organization and automatically picked up by the TypeScript compiler.

**Type predicate** — The `x is T` syntax used as the return type of a type guard function. Instructs the compiler to narrow `x` to `T` in the truthy branch at call sites.

**Type guard** — A function whose return type is a type predicate (`x is T`). Returns a boolean and causes compiler narrowing when called in a conditional.

**Assertion function** — A function whose return type is `asserts x is T` (or `asserts condition`). Either returns normally (the assertion passed) or throws. The compiler narrows `x` to `T` after a call to the function in the current scope.

**`import type`** — An import statement that is completely erased at runtime. Only the type information is carried into the compilation. Enforced by `"verbatimModuleSyntax": true`.

**`export type`** — Like `import type` but for exports. The exported binding is erased at runtime.

**`unknown`** — The top type in TypeScript. A value of type `unknown` cannot be used in any operation until it has been narrowed. The safe alternative to `any` for values from outside the type system.

**`Record<string, unknown>`** — A common intermediate cast used inside guard implementations to allow property access on an unknown object without fully opening `any`'s unsafe escape hatch.

**Narrowing** — The process by which the compiler reduces the set of possible types for a variable based on control flow: type guards, `typeof` checks, `instanceof`, discriminated union checks, truthiness checks, and so on.

**Runtime validation library** — A library (e.g., Zod, Valibot, ArkType, io-ts) that provides a schema DSL from which both a TypeScript type and a runtime validator are derived, ensuring they can never drift apart.

---

## Going deeper

**What to study next:**

- **Zod (or Valibot/ArkType)**: Pick one runtime validation library and build fluency with it. The `z.infer<typeof Schema>` pattern — where the TypeScript type is derived from the runtime schema — solves the guard-staleness problem permanently for shapes that change. Understand when to hand-roll a guard versus delegating to a schema.

- **`tsconfig.json` in depth**: Declaration files interact with how the compiler resolves modules. `paths`, `typeRoots`, `types`, `baseUrl`, `moduleResolution` all affect whether your `.d.ts` is found. Lesson 9 covers this in full.

- **DefinitelyTyped contribution**: Reading `.d.ts` files from `@types` packages for libraries you use is one of the fastest ways to improve at declaration authoring. The patterns used there — overloads, generics, declaration merging — are the real-world vocabulary.

- **`satisfies` operator**: Introduced to let you validate that a value conforms to a type without widening the inferred type. Useful at boundaries where you want both checking and inference.

- **`noUncheckedIndexedAccess`**: A strictness flag that makes indexed access on arrays and objects return `T | undefined` instead of `T`. Pairs well with runtime validation at boundaries — covered in Lesson 9.

**Bridge to Lesson 9:** Now that you know how to describe and guard the edges of the type system, Lesson 9 zooms out to the build itself — `tsconfig.json`, the strictness flag lattice, and how to own the TypeScript configuration decisions that affect an entire team. Every flag you turn on changes what the compiler enforces; every target/module setting affects what the compiler emits. That's the owner's perspective.
