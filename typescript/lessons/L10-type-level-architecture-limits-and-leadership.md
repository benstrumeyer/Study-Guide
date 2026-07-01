# Type-Level Architecture: Modeling, Limits, and Leadership

> **The capstone judgment**: Design the type surface that makes misuse a compile error, then know exactly when to stop.

**Tier:** Master  ·  **Lesson handle:** Design the public type surface of a small library that makes at least one class of misuse a compile error, then write an architectural decision record documenting where you chose explicitness over inference and where you deliberately stopped short of a clever type.

---

## Intuition

Imagine you are an architect designing a building's entrance. You can make the door so wide that anyone and anything can walk through — fast to install, zero friction, total chaos inside. Or you can install a turnstile: it guides traffic, prevents tailgating, and makes misuse physically impossible. But you would never install a turnstile that requires a 12-step ritual to pass through, because your colleagues will prop it open with a brick.

TypeScript's type system is your architectural material. At the master level the question is never "can I express this?" — you have enough tools to express almost anything. The question is "should I express this, and how will my team maintain it six months from now?"

This lesson is the capstone. We fuse:

- **Domain modeling** — making illegal states unrepresentable so the compiler, not your tests and not your discipline, catches entire classes of bug.
- **Branded and nominal types** — giving structurally-identical values different identities so you cannot accidentally swap a `UserId` for an `OrderId`.
- **Builder patterns typed to completion** — designing APIs where calling `.build()` before all required fields are set is a type error, not a runtime crash.
- **Inference-driven library APIs** — using `as const` + generic inference so callers get narrow types for free without annotating.
- **Hard limits** — recursion depth ceilings, instantiation explosion, editor-performance costs, and error-message legibility.
- **The central tradeoff** — inference vs. explicitness, and a decision framework for resolving it.
- **Leading a team** — setting conventions, reviewing types, and deciding where compile-time guarantees must be backed by runtime validation.

---

## What's Actually Happening

### Domain modeling: making illegal states unrepresentable

The phrase "make illegal states unrepresentable" comes from functional programming but applies directly to TypeScript. The idea is that if your types can only ever hold values that satisfy your domain's invariants, an entire category of defensive code disappears.

Consider a network request lifecycle. A naïve model uses a single object with optional fields:

```typescript
// Bad: every field is simultaneously present or absent
type Request = {
  url: string;
  status: "pending" | "loading" | "success" | "error";
  data?: unknown;
  error?: Error;
};
```

Nothing prevents `status: "pending"` coexisting with `data` and `error` both populated. The compiler cannot help you. You write guards everywhere.

The correct model uses a discriminated union where each variant carries exactly the fields that exist in that state:

```typescript
type Request<T> =
  | { status: "pending" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error };
```

Now `data` is only accessible when you have narrowed to the `"success"` variant. The impossible states do not exist in the type space. They cannot be constructed. You cannot read `data` off a `"loading"` request — not because you wrote a guard, but because the compiler refuses to compile it.

This is domain modeling: translating business invariants into type constraints so the compiler enforces them continuously, for free, across every refactor.

### Branded / nominal types

TypeScript's structural type system means two types with the same shape are interchangeable:

```typescript
type UserId = string;
type OrderId = string;

function cancelOrder(orderId: OrderId) { /* ... */ }

const userId: UserId = "usr_123";
cancelOrder(userId); // No error! Both are `string`.
```

This is a real production bug class. You pass a user ID where an order ID belongs, and the compiler shrugs.

**Branding** injects a phantom type tag that makes the types nominally distinct without changing the runtime representation:

```typescript
declare const __brand: unique symbol;
type Brand<Base, Tag> = Base & { readonly [__brand]: Tag };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;
```

`UserId` and `OrderId` are both strings at runtime. At compile time they are different types. You cannot pass one where the other is expected. The `unique symbol` key ensures the brand cannot be accidentally satisfied by any other type — it is a property that literally cannot be spelled in user code.

To create a branded value you need a cast, and that cast is your validation boundary:

```typescript
function parseUserId(raw: string): UserId {
  if (!raw.startsWith("usr_")) throw new Error("Invalid UserId");
  return raw as UserId;
}
```

The one `as` cast lives in one place. Every downstream consumer gets a `UserId` that was validated at the point of construction. The compiler enforces that the validated form is required everywhere the type is used.

### Builder patterns typed to completion

A builder API accumulates configuration and produces a final object. The danger is calling `.build()` before required fields are set. Most implementations throw at runtime. A typed builder makes the method unavailable at compile time until all required fields are present.

The mechanism uses **phantom type parameters** on the builder class. Each required field corresponds to a boolean-like type parameter that starts as `false` and flips to `true` when the field is set. The `.build()` method is only available when all parameters are `true`.

```typescript
declare const _fields: unique symbol;
type HasField<T, K extends string> = T & { [_fields]: K };

class QueryBuilder<
  HasTable extends boolean = false,
  HasColumns extends boolean = false
> {
  private _table?: string;
  private _columns?: string[];

  table(name: string): QueryBuilder<true, HasColumns> {
    const next = new QueryBuilder<true, HasColumns>();
    next._table = name;
    next._columns = this._columns;
    return next;
  }

  columns(...cols: string[]): QueryBuilder<HasTable, true> {
    const next = new QueryBuilder<HasTable, true>();
    next._table = this._table;
    next._columns = cols;
    return next;
  }
}

// .build() only exists when both flags are `true`
interface QueryBuilder<
  HasTable extends boolean,
  HasColumns extends boolean
> {
  build: HasTable extends true
    ? HasColumns extends true
      ? () => string
      : never
    : never;
}
```

The conditional type on `build` makes it `never` — effectively invisible to callers — until both `HasTable` and `HasColumns` are `true`. Calling `.build()` on an incomplete builder is a type error, not a runtime crash. The compiler tells you exactly what is missing.

This pattern scales to any number of required fields. The tradeoff (more on this below) is that each additional required field multiplies the phantom parameter count and can make error messages verbose. Stay pragmatic: this technique is worth it for public APIs with hard requirements; it is overkill for internal helpers.

### Inference-driven library APIs: `as const` + generic inference

When you design a library, you want callers to get narrow, precise types without annotating anything themselves. The two tools that make this work together are `as const` and generic inference.

`as const` tells the compiler to infer the narrowest possible type for a literal:

```typescript
const routes = ["home", "about", "contact"] as const;
// type: readonly ["home", "about", "contact"]
// without as const: string[]
```

Generic inference lets a function capture that narrow type:

```typescript
function defineRoutes<const T extends string[]>(routes: T): T {
  return routes;
}

const r = defineRoutes(["home", "about", "contact"]);
// r: ["home", "about", "contact"]
// typeof r[number]: "home" | "about" | "contact"
```

The `const` modifier on the type parameter (introduced in a recent TypeScript version — verify current docs) tells the compiler to treat the argument as if `as const` were applied. Callers do not need to write `as const`; the library handles it.

This pattern powers configuration objects, event-name registries, route definitions, and schema builders. The caller writes plain JavaScript-looking code; the library's types extract a precise union from the literal values.

```typescript
function createEventBus<const Events extends Record<string, unknown>>(
  schema: Events
): EventBus<Events> { /* ... */ }

const bus = createEventBus({
  userCreated: {} as { id: string },
  orderPlaced: {} as { orderId: string; amount: number },
});

// bus.emit("userCreated", { id: "u1" });      // OK
// bus.emit("userCreated", { orderId: "o1" });  // Error: wrong payload
// bus.emit("nonexistent", {});                 // Error: unknown event
```

The caller wrote a plain object literal. The library's generic machinery turned it into a precise type map. The emit method is typed to the exact payload for each event name.

---

## The Workflow (copy this)

This is the architectural process for designing a typed surface. Work through it in order.

**1. Identify the invariants.**
Before writing any types, write down in plain English: "It should be impossible to ___." For each blank, you have a domain rule. Examples: "pass a validated ID that was never validated," "call `.build()` without setting the required table," "subscribe to an event that was never registered."

**2. Model state as a discriminated union.**
For any entity that transitions through states, enumerate the states explicitly. Each state variant carries only the fields that exist in that state. No optional fields that "depend on the status."

**3. Brand your identity types.**
Every ID type that flows across a boundary — function parameters, database calls, API responses — gets a brand. Write one `parse*` function per ID type that performs validation and contains the single `as Brand` cast. Every consumer receives a branded type and never touches raw strings.

**4. Design the builder or fluent API with phantom types.**
For APIs with required sequential steps, implement phantom boolean parameters on the builder class. Gate the terminal method (`.build()`, `.execute()`, `.send()`) behind a conditional type that checks all required fields are `true`.

**5. Write the inference-driven call sites.**
Sketch what a caller's code looks like. Does it need type annotations? If yes, consider whether the library can absorb those annotations via generics + inference. Aim for zero required annotations at call sites.

**6. Write the architectural decision record (ADR).**
Document three things:
  - One place you chose **explicit types over inference** and why (public API surface, stable contract, error message quality).
  - One place you **stopped short of a clever type** for maintainability or performance and what you did instead (runtime validation, a simpler type + a comment, a test).
  - Your **rule for when runtime validation must back a compile-time type** (crossing I/O boundaries, receiving data from external sources, user input).

**7. Measure editor performance.**
Open your types in your editor and hover over complex call sites. If go-to-definition lags noticeably, or if hover tooltips time out, you have a performance problem. Simplify: break a large conditional type into named intermediates, add explicit return types on recursive helpers, reduce generic parameter counts.

**8. Review the error messages.**
Trigger each error your types are designed to produce. Read them from the perspective of a colleague seeing them for the first time. If an error message is a wall of expanded type aliases, your types are too clever. Simplify until the error is a sentence a junior developer can act on.

---

## Produce the Artifact

Below is a complete, runnable example of a small typed library that enforces three invariants at compile time. Read through it, then extend it with your own domain.

```typescript
// ─────────────────────────────────────────────────────
// 1. Brand infrastructure
// ─────────────────────────────────────────────────────

declare const __brand: unique symbol;
type Brand<Base, Tag> = Base & { readonly [__brand]: Tag };

// ─────────────────────────────────────────────────────
// 2. Domain: a simple order system
// ─────────────────────────────────────────────────────

type UserId  = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;
type Money   = Brand<number, "Money">;  // always in cents; never a float

// Validated constructors — the only `as` casts in the codebase
function parseUserId(raw: string): UserId {
  if (!/^usr_[a-z0-9]+$/.test(raw)) throw new Error(`Invalid UserId: ${raw}`);
  return raw as UserId;
}

function parseOrderId(raw: string): OrderId {
  if (!/^ord_[a-z0-9]+$/.test(raw)) throw new Error(`Invalid OrderId: ${raw}`);
  return raw as OrderId;
}

function parseMoney(cents: number): Money {
  if (!Number.isInteger(cents) || cents < 0)
    throw new Error(`Money must be a non-negative integer number of cents`);
  return cents as Money;
}

// ─────────────────────────────────────────────────────
// 3. Domain state: discriminated union for order lifecycle
// ─────────────────────────────────────────────────────

type Order =
  | { status: "draft";     userId: UserId; lineItems: LineItem[] }
  | { status: "placed";    userId: UserId; lineItems: LineItem[]; orderId: OrderId; placedAt: Date }
  | { status: "shipped";   userId: UserId; lineItems: LineItem[]; orderId: OrderId; placedAt: Date; trackingCode: string }
  | { status: "cancelled"; userId: UserId; lineItems: LineItem[]; orderId: OrderId; cancelledAt: Date; reason: string };

type LineItem = { sku: string; quantity: number; unitPrice: Money };

// ─────────────────────────────────────────────────────
// 4. Builder with phantom types: all required fields
//    must be set before .build() is available
// ─────────────────────────────────────────────────────

type BuilderState = {
  hasUser: boolean;
  hasItems: boolean;
};

class OrderBuilder<S extends BuilderState = { hasUser: false; hasItems: false }> {
  private _userId?: UserId;
  private _items: LineItem[] = [];

  forUser(userId: UserId): OrderBuilder<{ hasUser: true; hasItems: S["hasItems"] }> {
    const next = new OrderBuilder<{ hasUser: true; hasItems: S["hasItems"] }>();
    (next as any)._userId = userId;
    (next as any)._items = this._items;
    return next;
  }

  addItem(item: LineItem): OrderBuilder<{ hasUser: S["hasUser"]; hasItems: true }> {
    const next = new OrderBuilder<{ hasUser: S["hasUser"]; hasItems: true }>();
    (next as any)._userId = this._userId;
    (next as any)._items = [...this._items, item];
    return next;
  }

  // build() is ONLY callable when both flags are `true`.
  // When either is `false`, the return type is `never`, making the call a type error.
  build(
    this: S extends { hasUser: true; hasItems: true } ? this : never
  ): Extract<Order, { status: "draft" }> {
    return {
      status: "draft",
      userId: this._userId!,
      lineItems: this._items,
    };
  }
}

// ─────────────────────────────────────────────────────
// 5. Inference-driven event bus
// ─────────────────────────────────────────────────────

type EventSchema = Record<string, unknown>;

type EventBus<Schema extends EventSchema> = {
  emit<K extends keyof Schema>(event: K, payload: Schema[K]): void;
  on<K extends keyof Schema>(event: K, handler: (payload: Schema[K]) => void): () => void;
};

function createEventBus<const Schema extends EventSchema>(
  _schema: Schema
): EventBus<Schema> {
  const listeners = new Map<keyof Schema, Set<(p: any) => void>>();

  return {
    emit(event, payload) {
      listeners.get(event)?.forEach(h => h(payload));
    },
    on(event, handler) {
      if (!listeners.has(event)) listeners.set(event, new Set());
      listeners.get(event)!.add(handler);
      return () => listeners.get(event)?.delete(handler);
    },
  };
}

// ─────────────────────────────────────────────────────
// 6. Usage — notice: zero type annotations at call sites
// ─────────────────────────────────────────────────────

const userId  = parseUserId("usr_abc123");
const orderId = parseOrderId("ord_xyz789");

// Builder: must call .forUser() AND .addItem() before .build()
const draft = new OrderBuilder()
  .forUser(userId)
  .addItem({ sku: "WIDGET-1", quantity: 2, unitPrice: parseMoney(499) })
  .build(); // ✓ compiles

// const broken = new OrderBuilder().build();
//   Error: Argument of type 'OrderBuilder<{ hasUser: false; hasItems: false }>'
//   is not assignable to parameter of type 'never'.
//   ✓ This is the compile error we designed for.

// Event bus: typed to the schema literal, no annotations needed
const bus = createEventBus({
  orderPlaced:   {} as { orderId: OrderId; userId: UserId },
  orderShipped:  {} as { orderId: OrderId; trackingCode: string },
  orderCancelled:{} as { orderId: OrderId; reason: string },
});

bus.emit("orderPlaced", { orderId, userId }); // ✓
// bus.emit("orderPlaced", { trackingCode: "TRK1" }); // Error: missing orderId/userId
// bus.emit("payment", {});                            // Error: not in schema

bus.on("orderShipped", ({ orderId, trackingCode }) => {
  // orderId is OrderId, trackingCode is string — inferred, not annotated
  console.log(orderId, trackingCode);
});
```

---

## The Architectural Decision Record

An ADR is a short document that captures a decision, the context that drove it, and the alternatives considered. Here is a template populated for the library above. Write your own version when you build something real — future-you and your teammates will thank present-you.

---

**ADR-001: Explicit return types on public API functions**

*Context.* The library exports `parseUserId`, `parseOrderId`, `parseMoney`, and the `OrderBuilder` class. TypeScript can infer the return types of all of these from implementation.

*Decision.* We write explicit return types on all exported functions and the builder's method chain.

*Reasoning.* Inference couples the public API type to the implementation. If a refactor accidentally widens a return type — say, `parseUserId` returns `string` instead of `UserId` because someone removed the cast — the change silently propagates to every caller with no error at the boundary. An explicit annotation catches it immediately. For public API surfaces, explicit types are the contract; inference is an implementation detail.

*Alternative rejected.* Relying on inference. Saves a few keystrokes per function, breaks the contract-vs-implementation separation.

---

**ADR-002: Deliberate limit — no phantom-type tracking for optional fields**

*Context.* The `OrderBuilder` tracks two required fields (`hasUser`, `hasItems`) via phantom booleans. The `LineItem` has three optional fields (`discount`, `note`, `warehouseId`). We considered extending the phantom system to enforce optional field combinations.

*Decision.* We stop at two required fields. Optional fields are validated at runtime in `.build()`, not encoded in the type.

*Reasoning.* Each additional phantom parameter doubles the number of builder states the compiler must reason about. With two booleans that is four states. With five parameters it is 32. Type-checking slows noticeably; error messages balloon; hover tooltips become unreadable walls of intersected types. The optional fields do not represent invariants worth this cost — they are truly optional. A runtime check in `.build()` with a clear error message serves the same purpose with none of the complexity.

*Tradeoff accepted.* A caller can set contradictory optional fields and the compiler will not catch it. The runtime check will. We document this in the JSDoc on `.build()`.

---

**ADR-003: Rule for runtime validation**

*Decision.* Every value that crosses an I/O boundary — HTTP request bodies, database rows, environment variables, file reads, `localStorage` — is treated as `unknown` and parsed through a validated constructor or a schema library (e.g. Zod, Valibot) before it receives a branded or domain type.

*Reasoning.* The compiler can only verify types of values it can see at compile time. A `UserId` that arrives in a request body is a string at runtime. If we cast it without validation, we have a brand without an invariant — the type says "this was validated" but nothing actually validated it. The brand becomes a lie, and the downstream code that trusts it will fail in ways the compiler cannot catch.

*Rule.* Compile-time types assert structure. Runtime validation proves it. Every branded type must have a corresponding parser. If you cannot write a parser, you do not have an invariant — you have a wish.

---

## Pitfalls

**Pitfall 1: Brands without validators**

The pattern is `parse*` + brand, not just brand. If you write `const x = rawString as UserId` anywhere outside a designated validator, you have broken the contract. The compiler trusts the brand. You lied to it. Establish a convention: the `as BrandedType` cast is only permitted inside `parse*` functions. Lint for it with ESLint's `no-explicit-any` cousin, or write a custom rule.

**Pitfall 2: Builder phantom types that explode in size**

Five required fields = 32 phantom states. The compiler has to evaluate every possible combination when type-checking the chain. This is not hypothetical: with enough parameters, TypeScript's language server will visibly lag or time out hover tooltips. The fix is to consolidate requirements. Group multiple related requirements into a single phantom tag ("hasIdentity" instead of "hasUserId" + "hasOrgId"), or accept that some validation belongs at runtime.

**Pitfall 3: Discriminated unions with too many variants**

Thirty-variant discriminated unions are legal but create large exhaustiveness checks and slow narrowing. If your union has grown unwieldy, consider whether some variants share structure and can be collapsed, or whether the domain really has two separate concerns that should be modeled as separate types.

**Pitfall 4: `as const` on mutable values**

`as const` makes the entire object readonly at the type level. If your library accepts a schema object and then mutates it internally, the caller's `as const` (or the `const` generic modifier) will cause a type error. Either accept `Readonly<T>` in your library and make a copy internally, or document that the object must not be mutated.

**Pitfall 5: Unreadable error messages**

Every type-level restriction you add will eventually produce an error message someone has to read. The error for calling `.build()` too early reads, at worst, something like: "Argument of type 'OrderBuilder<{ hasUser: false; hasItems: false }>' is not assignable to parameter of type 'never'." That is barely actionable. Improve it by adding a JSDoc on `.build()` that says "Requires `.forUser()` and at least one `.addItem()` call first." Error messages from types are a UX problem. Design for them.

**Pitfall 6: Forgetting that types are erased**

Everything in this lesson — brands, phantom parameters, conditional types — exists only at compile time. At runtime, a `UserId` is a plain string. A `QueryBuilder<true, true>` is the same object as `QueryBuilder<false, false>`. The compiler's guarantees end at the module boundary. Any value from outside — a network response, a database row, an environment variable — is `unknown` until you validate it. Do not let the sophistication of your type layer create false confidence about runtime safety.

**Pitfall 7: Treating clever types as a substitute for tests**

Complex types can prevent a category of bug. They cannot verify behavior. A branded ID system prevents accidentally swapping a `UserId` for an `OrderId`, but it does not test that your order placement logic is correct. Type-level guarantees and behavioral tests are complementary, not alternatives. The right split: types own structural invariants; tests own behavioral correctness.

---

## Terms Used

**Brand / Branded type** — A type that adds a phantom tag to a base type (e.g. `string`) to create a nominally distinct type that cannot be confused with the unbranded base or other brands. Implemented via intersection with an object type containing a `unique symbol` key.

**Nominal typing** — A type system where two types are compatible only if they have the same declared name, not merely the same structure. TypeScript is structurally typed by default; branding simulates nominal typing within the structural system.

**Phantom type parameter** — A generic type parameter that appears in the type signature but has no runtime representation. Used on builder classes to track accumulated state at the type level without storing it in any field.

**Discriminated union** — A union of object types where each member has a common literal-typed field (the discriminant, typically `status` or `type`) that uniquely identifies the variant. Enables exhaustive narrowing.

**Illegal state** — A combination of field values that is logically impossible in the domain but expressible in the type. Making illegal states unrepresentable means designing types so those combinations cannot be constructed.

**`as const`** — A TypeScript assertion that tells the compiler to infer the narrowest possible type for a literal expression, making all values `readonly` and preventing widening to `string`, `number`, etc.

**`const` type parameter** — A modifier on a generic type parameter (e.g. `<const T extends string[]>`) that applies const-like narrowing to the inferred type argument, equivalent to the caller writing `as const`.

**Instantiation explosion** — A compile-time performance failure where a generic or conditional type causes the compiler to generate exponentially many intermediate type instantiations, slowing the language server or hitting internal limits.

**ADR (Architectural Decision Record)** — A short document that records a significant design decision: the context, the decision itself, the reasoning, and alternatives rejected. Part of a team's technical memory.

**Runtime validation** — Code that checks, at runtime, that a value satisfies an expected shape or constraint — as opposed to compile-time type checking, which is erased before execution.

**Public API surface** — The exported types and functions of a module or library that consumers depend on. Changes to the public surface are breaking changes; extra care is warranted when choosing whether to use inference or explicit types here.

**Exhaustiveness check** — A pattern (typically `const _: never = value`) that causes a compile error if a `switch` or `if-else` chain over a discriminated union fails to handle every variant.

---

## Going Deeper

You have now walked the full arc: from "what is a type annotation" in L01 to "how do I architect a type surface for a team" in L10. The curriculum is complete, but the practice never is.

**Domain modeling.** Richard Feldman's talks on making illegal states unrepresentable (originally Elm-focused, fully applicable to TypeScript) are the canonical deep dive. The principle transfers directly.

**Type-level programming limits.** The TypeScript performance wiki (maintained in the TypeScript GitHub repository) documents the practical ceilings: recursion depth, instantiation counts, and the techniques — named intermediates, explicit return types, conditional type factoring — that bring a slow codebase back to speed. Verify current guidance there; it is updated with each release.

**Runtime validation libraries.** Zod, Valibot, and ArkType each represent a different philosophy of pairing runtime parsing with compile-time types. Study at least one in depth to understand how a well-designed library bridges the I/O boundary.

**Production codebases.** Read the type-level source of a library you use daily — tRPC, Prisma, React Query, TanStack Router. The patterns from L04 through L10 are all there: conditional types, template literals, infer, builder-style inference, exhaustive unions. Reading them cold, and being able to name what each piece does, is the difference between a practitioner and an architect.

**Team conventions.** Sit in on (or lead) a TypeScript RFC or type-design review. The soft skill of this lesson — writing an ADR, choosing inference vs. explicitness, setting a lint rule for brand casts — only sharpens with practice against real disagreement.

The type system is a tool in service of correctness, maintainability, and the humans who read the code. The master's judgment is knowing when to use it fully, when to pull back, and how to bring a team along for both decisions.
