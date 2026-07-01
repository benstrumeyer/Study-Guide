# Annotations, Inference, and the Structural Mindset
> **Types without ceremony**: TypeScript is a compile-time shape-checker that erases to plain JavaScript — annotate just enough and let inference carry the rest.

**Tier:** Beginner  ·  **Lesson handle:** Take an untyped JS module and add a minimal, correct set of annotations so it compiles under `tsc` with zero `any` and zero errors. Explain why a plain object literal satisfies a function expecting an interface it was never declared to implement.

---

## Intuition

Imagine you run a restaurant kitchen. When a dish comes back from the pass, you don't check the chef's employee ID to know whether it's a valid meal. You check the plate: does it have the right protein, the right sides, the right sauce? If the plate matches the spec, it ships. You don't care which station made it.

TypeScript works exactly the same way. It does not ask *who made this value* or *what class name does it carry*. It asks *does this value have the right shape?* A value with a `name: string` field and an `age: number` field will satisfy any type that requires those fields, regardless of where the value came from — a class instance, an object literal, a factory function, a JSON parse result. This is called **structural typing**, and it is the single most important thing to internalize about TypeScript.

The second pillar: TypeScript is a *compile-time* tool. When `tsc` runs, it checks your types and either reports errors or emits `.js` files. Those `.js` files contain no type information whatsoever — no annotations, no interfaces, no generic brackets. At runtime your program is ordinary JavaScript. This means TypeScript cannot protect you from runtime surprises that the types didn't anticipate, but it can catch an enormous class of bugs — wrong argument orders, misspelled property names, missing branches — before the code ever runs.

The third pillar: you don't need to annotate everything. TypeScript's *inference* engine is sophisticated enough that, in many places, it already knows the type from context. When you write `const count = 0`, TypeScript immediately knows `count` is `number`. When you write a function that adds two numbers and returns the result, TypeScript infers the return type is `number` without you saying so. The idiomatic TypeScript style is to annotate at *boundaries* — function parameters, public API shapes, and places where inference would produce something too broad — and trust inference everywhere else.

Put the three pillars together: TypeScript is a structural, erasable, inference-first type layer. Once that mental model is solid, the rest of the language is just refinement.

---

## What's actually happening

### The compilation pipeline

When you run `tsc`, the TypeScript compiler does two separate jobs. First it *type-checks* your source files: it builds a type graph, resolves every identifier, and reports any mismatch. Then — assuming no fatal errors — it *emits* JavaScript by stripping every type annotation and construct that has no JavaScript equivalent (interfaces, type aliases, angle brackets). What lands in your `dist/` folder is identical to what you would have written if you had typed the whole thing in plain JS, minus the annotations.

This erasure is not a limitation — it is a deliberate design choice. TypeScript types exist only to help you (and your editor, and your CI pipeline) catch mistakes early. They do not carry information at runtime. A function typed as `(x: number) => string` is, at runtime, just `(x) => ...`. There is no runtime check that `x` is a number. If some untyped calling code passes a string, TypeScript won't know, and no exception will be thrown on account of the types. This is why L08 of this series spends a full lesson on runtime boundary narrowing.

### Primitive types

TypeScript's type system starts with JavaScript's primitives. The types map one-to-one:

| JavaScript primitive | TypeScript type |
|---|---|
| `"hello"` | `string` |
| `42` | `number` |
| `true` / `false` | `boolean` |
| `null` | `null` |
| `undefined` | `undefined` |
| `Symbol()` | `symbol` |
| `9007199254740993n` | `bigint` |

Notice that `null` and `undefined` are *types* as well as values. Under strict mode (which you should always enable — more on that in L09), these are not assignable to `string` or `number` without explicit handling. That is intentional: most bugs in JavaScript happen when `null` or `undefined` shows up somewhere a real value was expected.

### Type annotations

An annotation is a colon followed by a type, placed after the identifier being annotated:

```typescript
let username: string = "alice";
let age: number = 30;
let active: boolean = true;
```

For function parameters and return types:

```typescript
function greet(name: string): string {
  return `Hello, ${name}`;
}
```

The return type annotation (`: string` after the closing paren) is optional in most cases because TypeScript can infer it from the `return` statement. However, annotating return types on public functions is a good discipline because it makes the compiler check your implementation against your promise, rather than inferring whatever your implementation happens to return.

### Type inference

Inference is pervasive. In practice, most type annotations in a well-written TypeScript codebase appear only on function parameters. Everything else is usually inferred:

```typescript
// TypeScript infers: const message: string
const message = "Hello, world";

// TypeScript infers: const result: number
const result = 2 + 2;

// TypeScript infers the return type: (x: number, y: number) => number
function add(x: number, y: number) {
  return x + y;
}

// TypeScript infers the array type: number[]
const scores = [90, 85, 92];
```

When you hover over these identifiers in VS Code, you will see TypeScript's inferred type displayed in a tooltip. This is one of the most valuable feedback loops in day-to-day TypeScript work.

### Arrays and tuples

Arrays are written as `T[]` or `Array<T>`:

```typescript
const names: string[] = ["alice", "bob"];
const ids: Array<number> = [1, 2, 3];
```

A *tuple* is a fixed-length array where each position has a known, potentially different type:

```typescript
const pair: [string, number] = ["alice", 30];
const rgb: [number, number, number] = [255, 128, 0];
```

Tuples are useful when you know exactly how many elements a structure has and what type each one is — coordinates, HTTP method/URL pairs, key/value pairs. Don't reach for a tuple when an object with named properties would be more readable.

### Object types

You can describe an object's shape inline:

```typescript
function printUser(user: { name: string; age: number }): void {
  console.log(`${user.name}, ${user.age}`);
}
```

Or via an interface (covered in depth in L03):

```typescript
interface User {
  name: string;
  age: number;
}

function printUser(user: User): void {
  console.log(`${user.name}, ${user.age}`);
}
```

The key structural insight: the two forms above are *interchangeable at the call site*. Any value that has at least `name: string` and `age: number` satisfies both. A value with extra fields — say, `{ name: "alice", age: 30, role: "admin" }` — also satisfies both, because structural typing only requires the declared fields to be present; extra fields are permitted. This is sometimes called *duck typing*: if it walks like a duck and quacks like a duck, TypeScript treats it as a duck.

### The three escape hatches: `any`, `unknown`, and `never`

These three types mark the edges of the type system and are easy to confuse.

**`any`** is the full escape hatch. A value of type `any` satisfies every type assignment in both directions — you can assign anything to `any`, and `any` can be assigned to anything. It turns off type checking for that value entirely. `any` exists for genuine interop situations (untyped JavaScript, legacy code) but is dangerous: once a value is `any`, errors on it are invisible to the compiler. Every time you see `any`, the compiler has stopped helping you. The goal of this lesson is for you to never reach for `any` reflexively.

**`unknown`** is the type-safe counterpart to `any`. Like `any`, you can assign anything to `unknown`. But unlike `any`, you *cannot* do anything with an `unknown` value until you first narrow it to a more specific type — by checking `typeof`, using a type guard, or asserting. `unknown` is the right type for "I have a value but I don't know what it is yet" — the return type of `JSON.parse`, an error caught in a catch block, the payload of an incoming webhook.

**`never`** represents the impossible — a value that can never exist. A function that always throws has return type `never`. The `else` branch after you have exhausted all cases of a discriminated union has type `never`. You will mostly encounter `never` as a signal that you have correctly narrowed down all possibilities, or as a build-time assertion that a case is unreachable. (L02 covers this in depth as exhaustiveness checking.)

A quick mental test: when you reach for `any`, ask yourself — is this truly an interop situation where I have no information? If so, `any` may be right. Does the value have an unknown type that I intend to check before using? Use `unknown`. Does this code path represent something logically impossible? You want `never`, or you want to rethink the model.

### Structural typing: the mechanism

When TypeScript checks whether a value is assignable to a type, it walks the target type's required properties and checks that the value has each one with a compatible type. It does not check whether the value was produced by a particular class, factory, or module. It does not check a nominal tag. It only checks shape.

```typescript
interface Point {
  x: number;
  y: number;
}

function distance(p: Point): number {
  return Math.sqrt(p.x ** 2 + p.y ** 2);
}

// Works — the object literal has the right shape.
distance({ x: 3, y: 4 });

// Also works — extra field `label` is permitted.
distance({ x: 3, y: 4, label: "origin" });

// Also works — a class instance with x and y satisfies Point.
class Vector {
  constructor(public x: number, public y: number) {}
}
distance(new Vector(3, 4));
```

None of these callers declared `implements Point`. TypeScript doesn't care. Shape compatibility is sufficient.

There is one notable exception to "extra fields are permitted": *fresh object literals* passed directly to a function are subject to *excess property checking*, an additional strictness rule TypeScript applies specifically at literal creation sites to catch typos. This is covered in the Pitfalls section below.

---

## The workflow (copy this)

This is the repeatable procedure for typing an existing JavaScript module.

**1. Enable strict mode first.**
Before touching any source file, ensure your `tsconfig.json` includes `"strict": true`. Without it, TypeScript lets `any` slip through silently, `null` and `undefined` are assignable everywhere, and you won't catch real bugs. If you don't have a `tsconfig.json` yet, create one with:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "strict": true,
    "outDir": "dist"
  },
  "include": ["src"]
}
```

Run `tsc --noEmit` to type-check without producing output files during development.

**2. Rename `.js` to `.ts` and run `tsc --noEmit`.**
The compiler will surface every implicit `any` and every shape mismatch. Read the error list before touching anything.

**3. Add annotations only at function parameter boundaries.**
For each function, annotate the parameter types. Let the return type be inferred unless you want to make an explicit promise.

**4. Define shapes with interfaces for objects used in more than one place.**
If an object shape appears in multiple function signatures, extract it to an interface. Single-use inline shapes are fine as-is.

**5. Replace any remaining `any` with `unknown` or a real type.**
If `any` crept in from an untyped library or a JSON parse, replace it with `unknown` and add a narrowing check at the point of use. If you genuinely cannot type something, use `// TODO:` and track it.

**6. Run `tsc --noEmit` again and confirm zero errors.**
Only then is the module done. Do not merge code with `@ts-ignore` or `as any` suppressions unless you have a documented reason.

---

## Produce the artifact

Below is an untyped JavaScript module. Your task: rename it `.ts`, add the minimum correct annotations, and get it to compile under `tsc --strict` with zero errors and zero uses of `any`.

```javascript
// cart.js — untyped starting point

function createCart(ownerId) {
  return {
    ownerId,
    items: [],
    createdAt: new Date(),
  };
}

function addItem(cart, productId, quantity, price) {
  cart.items.push({ productId, quantity, price });
}

function cartTotal(cart) {
  return cart.items.reduce((sum, item) => sum + item.quantity * item.price, 0);
}

function applyDiscount(cart, discountPercent) {
  const total = cartTotal(cart);
  if (discountPercent < 0 || discountPercent > 100) {
    throw new Error("Invalid discount");
  }
  return total * (1 - discountPercent / 100);
}

module.exports = { createCart, addItem, cartTotal, applyDiscount };
```

Here is the typed version, with annotations and explanations inline:

```typescript
// cart.ts — typed, minimal annotations, strict-clean

// Define the shapes once. Both are used in more than one function signature.
interface CartItem {
  productId: string;
  quantity: number;
  price: number;   // price per unit, in cents or smallest currency unit
}

interface Cart {
  ownerId: string;
  items: CartItem[];
  createdAt: Date;
}

// Parameters annotated; return type inferred (TypeScript sees the object literal
// and knows it's Cart — well, almost: inference here gives us the exact shape,
// but explicitly returning Cart makes the promise clear to callers).
function createCart(ownerId: string): Cart {
  return {
    ownerId,
    items: [],
    createdAt: new Date(),
  };
}

// void return: the function mutates cart and returns nothing meaningful.
function addItem(
  cart: Cart,
  productId: string,
  quantity: number,
  price: number
): void {
  cart.items.push({ productId, quantity, price });
}

// Return type number is inferred from the reduce; annotating it anyway
// makes the contract explicit and ensures we didn't accidentally return undefined.
function cartTotal(cart: Cart): number {
  return cart.items.reduce(
    (sum, item) => sum + item.quantity * item.price,
    0
  );
}

// Returns number (the discounted total). Throws on invalid input.
function applyDiscount(cart: Cart, discountPercent: number): number {
  const total = cartTotal(cart);
  if (discountPercent < 0 || discountPercent > 100) {
    throw new Error("Invalid discount");
  }
  return total * (1 - discountPercent / 100);
}

export { createCart, addItem, cartTotal, applyDiscount };
// (If you must stay in CommonJS: module.exports = { ... } still works.)
```

Notice what we did *not* annotate: local variables (`total`, `sum`, `item`), the `items: []` array literal inside `createCart`, the object pushed into `cart.items`. TypeScript infers all of these correctly from context. The annotations we added are only where inference would produce `any` (parameters) or where we want to make an explicit promise (return types on public functions).

**Now, the structural typing explanation you should be able to write in your own words:**

Why does this work at the call site?

```typescript
const myCart = createCart("user-42");
// myCart is inferred as Cart

addItem(myCart, "sku-001", 2, 1499);
console.log(cartTotal(myCart));
```

And why does this *also* work?

```typescript
const snapshot = {
  ownerId: "user-42",
  items: [{ productId: "sku-001", quantity: 2, price: 1499 }],
  createdAt: new Date(),
  sessionId: "abc123",   // extra field
};

console.log(cartTotal(snapshot));   // No error
```

**Answer:** TypeScript checks whether `snapshot` has at least the fields that `Cart` requires — `ownerId: string`, `items: CartItem[]`, `createdAt: Date`. It does. The extra `sessionId` field is not a problem: structural compatibility only requires that required fields are present and correctly typed. `snapshot` was never declared as a `Cart`; it was never passed to any class constructor; it was never tagged. It just has the right shape. That is sufficient.

---

## Pitfalls

### Pitfall 1: Annotating everything, trusting nothing

**The mistake:** Writing explicit types on every local variable, every intermediate result, every loop counter.

```typescript
// Over-annotated — this is noise, not safety
const total: number = cart.items.reduce(
  (sum: number, item: CartItem): number => sum + item.quantity * item.price,
  0
);
```

**The fix:** Annotate boundaries (parameters, explicit return types on public functions). Let inference handle everything else. The `sum` parameter in a `reduce` callback is inferred from the initial accumulator value; writing `: number` on it is redundant. The extra annotations add maintenance burden for zero safety gain.

### Pitfall 2: Reaching for `any` when stuck

**The mistake:** When TypeScript reports an error you don't immediately understand, typing `any` to silence it.

```typescript
function parseConfig(raw: any): Config {  // <-- danger
  return raw;
}
```

**The fix:** Ask what you actually know about the value. If you know nothing yet, `unknown` is always the right starting type. Then add a narrowing check or a validation step before using it. The error TypeScript was reporting probably pointed to a real bug.

```typescript
function parseConfig(raw: unknown): Config {
  if (typeof raw !== "object" || raw === null) {
    throw new Error("Config must be an object");
  }
  // further validation...
  return raw as Config;  // assertion only after validation
}
```

### Pitfall 3: Excess property checking surprises

**The mistake:** Assuming "structural typing means extra fields are always fine."

```typescript
interface Point { x: number; y: number; }

function plot(p: Point): void { /* ... */ }

// Error! Object literal may only specify known properties.
plot({ x: 1, y: 2, z: 3 });
```

**Why:** TypeScript applies *excess property checking* specifically to fresh object literals at the point of assignment. The rationale is that if you're writing an object literal inline and it has a field that the target type doesn't declare, you almost certainly made a typo.

**The fix:** Either remove the extra field, or if you genuinely need to pass an object with extra fields, go through an intermediate variable (which bypasses excess property checking because the variable could have a wider type):

```typescript
const p3d = { x: 1, y: 2, z: 3 };
plot(p3d);   // Fine — p3d is inferred as { x: number; y: number; z: number }
             // which is structurally compatible with Point
```

This is one of the few places where structural compatibility and excess property checking diverge. Know the rule, don't be surprised by it.

### Pitfall 4: Confusing `null` and `undefined` with real values

**The mistake:** Under strict mode, optional fields and nullable values require handling:

```typescript
function greetUser(user: { name: string | null }): string {
  return `Hello, ${user.name.toUpperCase()}`;  // Error: user.name is possibly null
}
```

**The fix:** Check before using:

```typescript
function greetUser(user: { name: string | null }): string {
  if (user.name === null) {
    return "Hello, guest";
  }
  return `Hello, ${user.name.toUpperCase()}`;  // safe now
}
```

This pattern — checking for `null`/`undefined` and then using the value — is called *narrowing*. It's so fundamental that L02 builds an entire lesson around it.

### Pitfall 5: Treating TypeScript types as runtime guarantees

**The mistake:** Assuming that because a parameter is typed `number`, the function can never receive a non-number:

```typescript
// Caller is in untyped JS land, passes a string:
const total = cartTotal(untypedCart);   // runtime crash if untypedCart is malformed
```

**The fix:** Types are compile-time contracts that apply to code TypeScript can see and check. At runtime boundaries — JSON parsing, external APIs, user input, dynamically-imported modules — you must validate the data yourself. TypeScript's types are an inner perimeter, not a firewall around the process. L08 covers this in full.

### Pitfall 6: Forgetting that interfaces and type aliases are erased

**The mistake:** Trying to use an interface at runtime:

```typescript
interface CartItem { productId: string; quantity: number; price: number; }

// This does not work — CartItem does not exist at runtime
if (value instanceof CartItem) { ... }   // Error: 'CartItem' only refers to a type
```

**The fix:** Use a type guard function (a plain function that does runtime checks and returns a type predicate), or use `instanceof` with an actual class. Pure interfaces and type aliases are compile-time only. Fully covered in L08.

---

## Terms used

**Structural typing** — A compatibility model where two types are compatible if they have the same shape (the same required properties with compatible types), regardless of name, origin, or explicit declaration of compatibility. Contrast with *nominal typing*, where two types are compatible only if they are declared to be the same or related type by name.

**Type erasure** — The process by which the TypeScript compiler strips all type annotations from the output JavaScript. The emitted `.js` contains no trace of interfaces, type aliases, or generic parameters.

**Type annotation** — The explicit `: Type` syntax placed after an identifier to tell TypeScript what type a variable, parameter, or return value has.

**Type inference** — TypeScript's ability to determine the type of an expression automatically from context, without an explicit annotation from the developer.

**`any`** — A type that opts out of type checking entirely. Values of type `any` are assignable to any type and can have any operation performed on them without error. Should be a last resort for genuine interop.

**`unknown`** — The type-safe top type. Any value is assignable to `unknown`, but nothing can be done with an `unknown` value until it is first narrowed to a more specific type. The correct type for values whose shape is not yet known.

**`never`** — The bottom type. Represents a value that can never exist — the return type of a function that always throws, or a type position that has been fully exhausted in a union. Used as a build-time unreachability assertion.

**Interface** — A named object shape declaration. Interfaces describe the required properties (and their types) that a value must have to satisfy the type. Erased at compile time.

**Tuple** — A fixed-length array type where each position has a known type, possibly different from the others: `[string, number]` is a two-element array where position 0 is a string and position 1 is a number.

**Excess property checking** — A stricter compatibility check TypeScript applies specifically to fresh object literals at assignment sites. When a literal is assigned directly, extra fields not declared in the target type are reported as errors.

**Narrowing** — Using a conditional check (a `typeof` guard, a `null` check, an `instanceof` check) to refine a broad type to a more specific one inside a branch. Covered extensively in L02.

**Strict mode** — A group of compiler flags enabled by `"strict": true` in `tsconfig.json` that activate the most important safety checks, including `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, and others. You should always write TypeScript with strict mode enabled.

**`tsc`** — The TypeScript compiler, invoked from the command line. `tsc --noEmit` type-checks without producing JavaScript output — useful during development and in CI.

---

## Going deeper

**Solidify the primitives:** Read the official TypeScript Handbook's "Everyday Types" chapter (typescriptlang.org). It covers primitives, objects, arrays, and functions in the canonical TypeScript voice and is the best cross-reference for what you just read here.

**Explore inference interactively:** Open the TypeScript Playground (typescriptlang.org/play) and paste snippets from this lesson. Hover over identifiers to see inferred types. Delete an annotation and see what TypeScript infers in its place. Developing an intuition for what TypeScript infers on its own is one of the fastest ways to write idiomatic TypeScript.

**Practice excess property checking:** Try assigning an object with extra fields both as a literal and as an intermediate variable. Observe the difference. Understanding this edge case now will save you a confusing debugging session later.

**Bridge to L02:** Once you can annotate a value as `string | null`, the next natural question is: what does TypeScript know about the value *inside* an `if (x !== null)` check? The answer is narrowing — and L02 makes it the central subject. Discriminated unions and exhaustiveness checking build directly on the structural mindset you established here: the compiler tracks which *variant* of a union you are in, based on shape evidence it collects from your control flow.
