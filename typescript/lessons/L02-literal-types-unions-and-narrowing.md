# Literal Types, Unions, and Narrowing
> **Model state precisely**: Use unions and literals to say exactly "this OR that", then let the compiler track which case you're in.

**Tier:** Novice  ·  **Lesson handle:** Model an async-request state (`idle | loading | success | error`) as a discriminated union and write a render function that handles every case with an exhaustive `switch` whose default branch is statically guaranteed to be unreachable.

---

## Intuition

Picture a traffic light. At any given moment it is not "a light" in some vague sense — it is specifically **red**, or **green**, or **yellow**. Those three words are not just labels painted on a sign; they carry meaning. When you see red you stop. When you see green you go. When you see yellow you decide. The light can never be "purple" or "both red and green at the same time", and if you ever tried to code a traffic-light simulator where those were possible, bugs would follow immediately.

TypeScript's literal types and union types let you describe exactly that kind of constraint at the type level. Instead of saying "this value is a `string`", you say "this value is exactly `"red"` or `"green"` or `"yellow"`". The compiler then enforces the constraint, tracks which case you're in after a check, and yells at you the moment you forget to handle one of them.

The deeper insight is that **most real-world state is inherently discrete**. A network request is either idle, loading, succeeded, or failed — never simultaneously idle and loading. A form field is either pristine, dirty, or submitted. A user session is either authenticated or anonymous. TypeScript's type system is good at representing this kind of "exactly one of these" constraint, and when you lean into it the compiler becomes your spellchecker for entire categories of logic errors.

The specific pattern you'll build in this lesson — a **discriminated union** with an **exhaustive switch** — is the bread-and-butter of well-typed TypeScript. It appears in React reducers, state machines, API response modeling, CLI command dispatching, and dozens of other everyday contexts. Learn it once and you'll reach for it constantly.

---

## What's actually happening

### Literal types: the type that is exactly one value

In L01 you learned that TypeScript assigns types like `string` or `number` to variables. But there's a more precise layer: **literal types**, where the type *is* the exact value.

```typescript
const method = "GET";
//    ^? const method: "GET"
```

When you use `const`, TypeScript infers the **literal type** `"GET"` instead of the broader type `string`. The reasoning: a `const` can never be reassigned, so there is no chance it ever becomes `"POST"`, so why widen it?

With `let`, TypeScript widens:

```typescript
let method = "GET";
//  ^? let method: string
```

Because `method` could be reassigned to any string, TypeScript plays it safe and infers `string`.

You can force a literal type on a `let` by annotating explicitly:

```typescript
let method: "GET" = "GET";
// Now TypeScript knows method is always "GET"
```

Or, more idiomatically, you can use a **const assertion** to lock a whole structure down to its literal types:

```typescript
const config = {
  method: "GET",
  timeout: 3000,
} as const;
// config.method is "GET", not string
// config.timeout is 3000, not number
```

### Union types: one of these

A union type is written with `|` and means "this value is one of these types":

```typescript
type Direction = "north" | "south" | "east" | "west";
type IdOrName = number | string;
type MaybeString = string | null;
```

Unions can combine literal types, primitive types, object types, or any mix. The value at runtime will be exactly one of the listed alternatives.

### Control-flow analysis: the compiler tracks which case you're in

This is where TypeScript gets interesting. When you write an `if` check, the compiler narrows the type of a variable inside each branch:

```typescript
function describe(x: string | number) {
  if (typeof x === "string") {
    // TypeScript knows x is string here
    console.log(x.toUpperCase());
  } else {
    // TypeScript knows x is number here
    console.log(x.toFixed(2));
  }
}
```

The compiler performs **control-flow analysis** — it walks your code's execution paths and, at each point, records what type a variable *must* be given the checks that have already run. The narrowing is per-branch, per-variable, and it survives through nested `if`s, early returns, and logical operators.

TypeScript understands several kinds of narrowing guards:

**`typeof` checks** — narrows primitives:
```typescript
typeof x === "string"   // narrows to string
typeof x === "number"   // narrows to number
typeof x === "boolean"  // narrows to boolean
typeof x === "function" // narrows to Function
```

**`instanceof` checks** — narrows class instances:
```typescript
if (err instanceof TypeError) { /* err is TypeError */ }
```

**Equality checks** — narrows to the specific literal:
```typescript
if (direction === "north") { /* direction is "north" */ }
```

**The `in` operator** — narrows by property presence:
```typescript
if ("fly" in animal) { /* animal has a fly property */ }
```

**Truthiness / nullish checks** — narrows away `null` and `undefined`:
```typescript
if (value != null) { /* value is not null or undefined */ }
if (value) { /* value is truthy (excludes null, undefined, 0, "", false) */ }
```

### `strictNullChecks` makes narrowing matter

Without `strictNullChecks` (the old default), `null` and `undefined` are assignable to every type, so narrowing away `null` doesn't mean much. With `strictNullChecks` on (which is included in `strict: true` and strongly recommended), `null` and `undefined` are their own types. Now the compiler genuinely does not know if `user.name` is a `string` or `null` until you check, and it forces you to handle both cases. This transforms narrowing from a nice-to-have into a load-bearing feature.

### Discriminated unions: narrowing at scale

Individual `typeof` checks work for primitive unions. But when your union members are **objects**, you need a different strategy. The answer is a **discriminant**: a shared property with a distinct literal type on each member.

```typescript
type RequestState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };
```

The `status` property is the discriminant. Every member has it, and each member's `status` is a different literal type. Now TypeScript can use a `switch` on `status` to narrow cleanly:

```typescript
function render(state: RequestState): string {
  switch (state.status) {
    case "idle":
      return "Waiting to start...";
    case "loading":
      return "Loading...";
    case "success":
      return state.data.join(", "); // data is available here
    case "error":
      return `Error: ${state.message}`; // message is available here
  }
}
```

Inside `case "success"`, TypeScript knows the state is `{ status: "success"; data: string[] }`, so `state.data` is available and typed as `string[]`. Inside `case "error"`, `state.message` is `string`. The compiler has narrowed all the way down to the exact member of the union.

### Exhaustiveness checking: making the compiler prove you handled everything

What happens if you add a new member to the union but forget to handle it in the switch? Without extra effort, TypeScript will simply fall through to `undefined`, which is a runtime bug waiting to happen.

The fix is an **exhaustiveness check** in the `default` branch using `never`:

```typescript
function assertNever(value: never): never {
  throw new Error(`Unhandled case: ${JSON.stringify(value)}`);
}

function render(state: RequestState): string {
  switch (state.status) {
    case "idle":    return "Waiting...";
    case "loading": return "Loading...";
    case "success": return state.data.join(", ");
    case "error":   return `Error: ${state.message}`;
    default:
      return assertNever(state); // compile error if any case is missing
  }
}
```

Here is why this works: after all four `case` branches, if every member of the union has been handled, the type of `state` in the `default` branch is `never` — the empty type, the type with no values. Passing a `never` to `assertNever(value: never)` is valid. But if you add a fifth member to `RequestState` and forget to add a `case` for it, TypeScript infers `state` in the `default` branch as that new member type — not `never` — and the call to `assertNever` produces a **compile error**. The new variant literally cannot compile without being handled.

This is the key insight: `never` is TypeScript's way of saying "this code path cannot be reached if the types are right." When you assign to `never` and it fails, the types are wrong — meaning you have an unhandled case.

### Type widening: when TypeScript broadens literal types

One subtlety worth naming: TypeScript widens literal types in certain situations to avoid excessive friction. The main cases are:

- `let` declarations (as shown above) — widen to the primitive.
- Object properties — `{ color: "red" }` infers `{ color: string }` unless you use `as const`.
- Function return types — inferred from the return value, which follows the same widening rules.

When you need to preserve literal types (as you do for discriminated unions), either annotate explicitly or use `as const`. The rule of thumb: **in union members and discriminant properties, always annotate, never rely on inference.**

---

## The workflow (copy this)

Follow these steps whenever you need to model a piece of state that can be in multiple exclusive conditions:

1. **Enumerate the cases.** Write down every state the system can be in, in plain English. For a network request: idle, loading, success, error.

2. **Choose a discriminant property name.** A short, consistent name works best. `status`, `kind`, `type`, and `tag` are all common. Avoid names that conflict with existing object properties.

3. **Write one union member per case.** Give each member the discriminant property with its own literal type. Add the case-specific data to that member only — don't put `data` on the `idle` member just because `success` needs it.

4. **Collect the members into a union type alias.** Use `type Name = A | B | C | D`. Prefer `type` over `interface` for unions (interfaces cannot be unioned with `|` cleanly).

5. **Write the consuming function with a `switch` on the discriminant.** Let the compiler's narrowing show you what properties are available in each case.

6. **Add an exhaustiveness check in the `default` branch.** Either call your `assertNever` helper or assign `state` to a `const _: never = state` variable. If it compiles, you've handled everything.

7. **Add a new variant.** Intentionally add a fifth member to the union and watch the compiler refuse to compile the switch until you add the missing case. This proves the safety net works.

8. **Repeat for every stateful concept in the codebase.** Form state, auth state, modal state, command dispatch — all benefit from this pattern.

---

## Produce the artifact

Here is the skeleton. Fill in each `TODO` — the compiler will guide you.

```typescript
// ─── 1. Model the state ───────────────────────────────────────────────────────

type RequestState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };

// ─── 2. The exhaustiveness helper ────────────────────────────────────────────

/**
 * Pass the `default` branch value here.
 * If TypeScript accepts this call, every union member has been handled.
 * If TypeScript rejects it, you have an unhandled case — fix the switch, not this function.
 */
function assertNever(value: never): never {
  throw new Error(`Unhandled RequestState: ${JSON.stringify(value)}`);
}

// ─── 3. The render function ───────────────────────────────────────────────────

function renderRequest(state: RequestState): string {
  switch (state.status) {
    case "idle":
      return "TODO: idle message";

    case "loading":
      return "TODO: loading message";

    case "success":
      // TODO: use state.data here (it's string[])
      return "TODO: success message";

    case "error":
      // TODO: use state.message here (it's string)
      return "TODO: error message";

    default:
      return assertNever(state);
  }
}

// ─── 4. Drive it ─────────────────────────────────────────────────────────────

const states: RequestState[] = [
  { status: "idle" },
  { status: "loading" },
  { status: "success", data: ["Alice", "Bob", "Carol"] },
  { status: "error", message: "Network timeout" },
];

for (const s of states) {
  console.log(renderRequest(s));
}
```

**Completed reference solution** (read only after you've filled in the TODOs):

```typescript
type RequestState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };

function assertNever(value: never): never {
  throw new Error(`Unhandled RequestState: ${JSON.stringify(value)}`);
}

function renderRequest(state: RequestState): string {
  switch (state.status) {
    case "idle":
      return "Waiting to start…";
    case "loading":
      return "Loading, please wait…";
    case "success":
      return `Loaded ${state.data.length} item(s): ${state.data.join(", ")}`;
    case "error":
      return `Something went wrong: ${state.message}`;
    default:
      return assertNever(state);
  }
}

// Add a new variant and watch the compiler break until you add case "cancelled":
// | { status: "cancelled"; reason: string }
```

**Challenge:** Add `| { status: "cancelled"; reason: string }` to `RequestState`. Save the file. Observe the compile error in `renderRequest`. Handle the new case. The compile error disappears. That is the feedback loop you will rely on forever.

---

## Pitfalls

### Pitfall 1: Putting all data on every union member

```typescript
// Wrong — data and message are optional on every member
type RequestState = {
  status: "idle" | "loading" | "success" | "error";
  data?: string[];
  message?: string;
};
```

This compiles but destroys the safety. In the `"success"` case, `state.data` is `string[] | undefined` — the compiler can't tell you it's always present. You have to null-check it everywhere. The discriminated union exists precisely to make optional fields impossible — `data` is only present on the member where it is guaranteed.

**Fix:** One union member per state, each with only the data it actually has.

---

### Pitfall 2: Using a string union as the discriminant without annotating

```typescript
// Wrong — TypeScript widens status to string
const makeIdle = () => ({ status: "idle" });
type RequestState = ReturnType<typeof makeIdle> | ...; // status: string, not "idle"
```

If the factory function's return type is inferred, `status` widens to `string` and the discriminant breaks.

**Fix:** Annotate the return type or use `as const`:

```typescript
const makeIdle = (): { status: "idle" } => ({ status: "idle" });
// or
const idle = { status: "idle" } as const;
```

---

### Pitfall 3: Forgetting `assertNever` and trusting the switch to be "obviously complete"

```typescript
function render(state: RequestState): string {
  switch (state.status) {
    case "idle": return "...";
    case "loading": return "...";
    case "success": return "...";
    case "error": return "...";
    // No default — "it's fine, I handled everything"
  }
}
```

TypeScript will infer the return type as `string | undefined` because, without the `default` branch, the compiler treats the switch as potentially non-exhaustive. Worse, three months from now someone adds a `"cancelled"` state and this function silently returns `undefined`.

**Fix:** Always include `default: return assertNever(state)`. It costs one line and buys a permanent compile-time guarantee.

---

### Pitfall 4: Narrowing doesn't survive mutable object properties across async boundaries

```typescript
function process(value: string | null) {
  if (value !== null) {
    // value is string here
    setTimeout(() => {
      console.log(value.toUpperCase()); // still string — fine for local params
    }, 0);
  }
}
```

For local parameters this is fine — `value` can't change. But with mutable object properties the story differs:

```typescript
const obj: { name: string | null } = { name: "Alice" };
if (obj.name !== null) {
  setTimeout(() => {
    console.log(obj.name.toUpperCase()); // Error! obj.name could be null by now
  }, 0);
}
```

The compiler is right: `obj.name` could be set to `null` before the timeout fires. Capture the narrowed value in a local `const`:

```typescript
if (obj.name !== null) {
  const name = obj.name; // name: string, never changes
  setTimeout(() => console.log(name.toUpperCase()), 0);
}
```

---

### Pitfall 5: Using truthiness to narrow when `0` or `""` are valid values

```typescript
function double(n: number | null): number {
  if (n) { // Wrong! This excludes n === 0
    return n * 2;
  }
  return 0;
}
double(0); // Returns 0 but for the wrong reason — n === 0 was never doubled
```

Truthiness narrows away `null`, `undefined`, `0`, `""`, and `false`. When `0` is a valid, meaningful value, use an explicit null check:

```typescript
if (n !== null) { // Correct — only excludes null
  return n * 2;
}
```

---

### Pitfall 6: Checking `typeof null === "object"` — the classic JS footgun

```typescript
function process(value: string | null) {
  if (typeof value === "object") {
    // TypeScript narrows to null here — not an object!
    // typeof null is "object" in JavaScript
  }
}
```

`typeof null` returns `"object"` in JavaScript — a historical accident that TypeScript faithfully models. TypeScript's narrowing is accurate: it will tell you that after `typeof value === "object"`, `value` is `null` (given the union `string | null`). This is correct but surprising. Always check `value !== null` before relying on `typeof` if `null` is in the union.

---

## Terms used

**Literal type**
A type that represents exactly one specific value, such as the type `"GET"`, the type `42`, or the type `true`. Narrower than the primitive types `string`, `number`, or `boolean`.

**Type widening**
The process by which TypeScript broadens a literal type to its primitive base type. Happens automatically with `let` declarations and object properties. Prevented by `as const` or explicit type annotations.

**Union type**
A type formed with `|` that means "one of these types". Written as `A | B | C`. The value at runtime is exactly one of the listed alternatives.

**Control-flow analysis**
TypeScript's ability to track the type of a variable at each point in the code based on checks (guards) that have already run. Narrows the type inside `if`, `switch`, `&&`, and similar constructs.

**Type guard**
An expression that narrows a type within a branch. Built-in guards include `typeof`, `instanceof`, equality checks, the `in` operator, and truthiness checks. Custom type guards are covered in L08.

**Narrowing**
The act of refining a type from broader to more specific based on a type guard. After `typeof x === "string"`, `x` is narrowed from `string | number` to `string`.

**Discriminated union** (also: tagged union, algebraic data type)
A union of object types where each member has a shared property — the **discriminant** — with a distinct literal type. Enables exhaustive, narrowing-safe `switch` statements.

**Discriminant**
The shared property in a discriminated union whose literal type identifies which member of the union a value is. Conventionally named `status`, `kind`, `type`, or `tag`.

**Exhaustiveness checking**
A technique that uses a `never`-typed assertion in the `default` branch of a switch to guarantee at compile time that every union member has been handled. If a new member is added and the switch is not updated, the code fails to compile.

**`never`**
The bottom type in TypeScript — the type with no values. A variable can only be of type `never` when the type system has determined the code path is unreachable. Used as the parameter type of `assertNever` to enforce exhaustiveness.

**`strictNullChecks`**
A compiler flag (included in `strict`) that makes `null` and `undefined` their own types rather than assignable to everything. Required for narrowing away `null` to be meaningful.

**`as const`**
A const assertion that locks an expression's type to its narrowest literal form. `{ status: "idle" } as const` has type `{ readonly status: "idle" }` rather than `{ status: string }`.

---

## Going deeper

You now know how to model values that are "one of these" and let the compiler track which case you're in. The natural next question is: how do you compose and query object shapes — not just individual values? That's the subject of **L03: Shaping Objects: Interfaces, Type Aliases, and Key Operators**, which shows you how to build complex object types from pieces and derive new types from existing ones using `keyof`, `typeof`, and indexed access — so you never re-declare the same shape twice.

Before moving on, a few threads worth pulling:

**Explore `never` more deliberately.** Try creating a union with no members: `type Empty = string & number`. Hover over it — it resolves to `never`. The intersection of two incompatible types is `never`, same as the type after you've handled every case. Understanding `never` as the empty type (not just a "control-flow trick") pays dividends in L06 when you use it for type-level computation.

**Practice narrowing without a switch.** Rewrite `renderRequest` using a series of `if (state.status === "idle")` checks and an `assertNever` at the end. Notice that the compiler narrows just as well. The `switch` is stylistic preference plus readability — both patterns are equivalent.

**Understand why `else if` order matters.** Write a union `type T = "a" | "b" | "c"` and a chain of `if/else if` checks. Then intentionally omit the final `else` branch. TypeScript may or may not infer an implicit `never` depending on the return type annotation. Adding an explicit return type forces the exhaustiveness requirement.

**Read the TypeScript handbook sections on Narrowing and Literal Types.** They are short, accurate, and contain several edge cases (assignment narrowing, type predicates) that this lesson deferred. The handbook is free at typescriptlang.org/docs.

**Look at Redux Toolkit's `PayloadAction` and the slice pattern.** It's a discriminated union where the discriminant is `type` (the action type string). Every `case` in a Redux reducer is exactly the exhaustiveness pattern from this lesson, at industrial scale.

The move from "modeling values" to "modeling object shapes and relationships" is the subject of L03. You have the tools to reason about any discrete state machine now — L03 gives you the tools to describe the shapes those states carry.
