# Template Literal Types and String-Level Programming
> **The type system has a keyboard**: TypeScript can construct, constrain, and parse string types at compile time — no runtime code required.

**Tier:** Advanced  ·  **Lesson handle:** Write a `RouteParams<T extends string>` that extracts a record of param names from a path pattern like `"/users/:id/posts/:postId"` (yielding `{ id: string; postId: string }`) using template-literal `infer` and recursion — then add a sentence on when this kind of type is worth its weight versus a plain typed config.

---

## Intuition

Imagine you are a librarian who catalogs books not just by their content but by the *shape of their titles*. A book titled "On the Nature of X" belongs in one category; "A History of Y, Volume Z" belongs in another. You do not read the books — you only look at the title pattern, extract the blanks, and file accordingly.

Template literal types give TypeScript that same ability over strings. Instead of saying "this parameter must be a `string`," you can say "this parameter must be a string that *looks like a URL path segment*, and while I'm at it, tell me the names of all the `:param` tokens inside it." The compiler becomes a small parser that runs entirely at type-checking time and disappears before your code hits Node or the browser.

This builds directly on conditional types and `infer` from lesson 6. If you think of conditional types as "if the type matches this shape, extract a piece of it," then template literal types are just a richer kind of shape — one that talks about the internal structure of a string rather than its wrapping container.

The practical payoff is real: typed event emitters that know `"click"` takes a `MouseEvent` and `"keydown"` takes a `KeyboardEvent`; route helpers that know `"/users/:id"` must receive `{ id: string }` at call time; CSS-in-JS libraries that accept only valid property names. These are not toys — they appear in React Router, tRPC, Prisma, and most major TypeScript-first libraries written after TypeScript 4.1.

The caution is equally real, and this lesson ends with it: string-level programming can become an unreadable type puzzle that slows the compiler and baffles your teammates. The rule of thumb you should carry out of this lesson is that the cleverness must be *invisible to the caller*. If your types make the call site cleaner, they earn their place. If they require the caller to understand the machinery, they probably do not.

---

## What's Actually Happening

### Template literal types — the basics

In JavaScript, a template literal at *runtime* concatenates strings:

```ts
const name = "world";
const greeting = `Hello, ${name}!`; // "Hello, world!" at runtime
```

In TypeScript, a template literal at *type level* concatenates *types*:

```ts
type Name = "world";
type Greeting = `Hello, ${Name}!`; // type is the literal "Hello, world!"
```

When the interpolated type is a union, TypeScript distributes and produces a union of every combination:

```ts
type Side  = "left" | "right";
type Edge  = "top"  | "bottom";
type Corner = `${Side}-${Edge}`;
// "left-top" | "left-bottom" | "right-top" | "right-bottom"
```

This distribution is mechanical and eager. TypeScript enumerates every member of every union involved and produces the full cross-product. For small unions this is fine; for large unions (dozens of members on each axis) it can cause the compiler to generate hundreds or thousands of string literal members and slow type-checking measurably — more on this in Pitfalls.

### The four intrinsic string utilities

TypeScript ships four built-in types that transform the casing of string literal types. They are implemented in the compiler itself (not expressible in user-land TypeScript), which is why they are called *intrinsic*:

| Type | Effect | Example |
|---|---|---|
| `Uppercase<S>` | ALL CAPS | `Uppercase<"hello">` → `"HELLO"` |
| `Lowercase<S>` | all lower | `Lowercase<"HELLO">` → `"hello"` |
| `Capitalize<S>` | First letter upper | `Capitalize<"hello">` → `"Hello"` |
| `Uncapitalize<S>` | first letter lower | `Uncapitalize<"Hello">` → `"hello"` |

All four distribute over unions:

```ts
type Events = "click" | "focus" | "blur";
type Handlers = `on${Capitalize<Events>}`;
// "onClick" | "onFocus" | "onBlur"
```

This pattern — prefixing a union of event names with `on` and capitalizing — is used throughout React's synthetic event system. TypeScript itself uses it to derive DOM event handler property names from event name strings.

### Pattern matching with `infer` inside template literals

Lesson 6 introduced `infer` inside conditional types to extract a piece of a type. Template literals extend this to string structure. You can match a string against a pattern and capture sub-strings:

```ts
type GetDomain<T extends string> =
  T extends `${infer Protocol}://${infer Rest}`
    ? Protocol
    : never;

type D = GetDomain<"https://example.com">; // "https"
type E = GetDomain<"not-a-url">;           // never
```

The compiler tries to match `T` against the pattern `` `${infer Protocol}://${infer Rest}` ``. If `T` can be split at `"://"`, `Protocol` captures everything before and `Rest` captures everything after. If not, the false branch fires.

This is genuinely parsing at the type level. The compiler does not execute any JavaScript — it pattern-matches the string *type* the same way a regex matches a string *value*.

### Recursion over strings

Because `infer` captures a suffix (`Rest` above), you can recurse by feeding that suffix back through the same type alias. This is how you walk a string token by token at the type level:

```ts
// Collect all slash-separated segments as a union
type Segments<T extends string> =
  T extends `${infer Head}/${infer Tail}`
    ? Head | Segments<Tail>
    : T;

type S = Segments<"a/b/c/d">; // "a" | "b" | "c" | "d"
```

Each recursive call peels off the head and recurses on the tail. This terminates when `T` no longer contains `"/"`, at which point the false branch returns `T` (the final segment).

TypeScript has a recursion depth limit to prevent infinite loops. You will not often hit it in practical code, but deeply nested paths or very long strings can approach it. The compiler will surface an error if you do. Verify the current limit in the TypeScript release notes rather than relying on a specific number here.

### Key remapping with template literals

Mapped types (lesson 5) let you transform both the *values* and the *keys* of a type. Combining key remapping (`as`) with template literals lets you generate entire sets of keys from a base shape:

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface User { id: number; name: string; }
type UserGetters = Getters<User>;
// { getId: () => number; getName: () => string; }
```

The `string & K` intersection is necessary because `keyof T` can include `symbol` and `number` keys, and template literals only accept string-shaped types. Intersecting with `string` narrows the key to just the string members.

---

## The Workflow (copy this)

Use this sequence whenever you reach for a template literal type in a real codebase.

1. **State the runtime convention first.** Write a plain English sentence: "Event names are lower-case strings; handler properties are those names prefixed with `on` and capitalized." That sentence is your spec. The type is just an encoding of it.

2. **Write the simplest type that captures the convention.** For the event case: `` type Handler<E extends string> = `on${Capitalize<E>}` ``. Run it on one or two examples mentally before going further.

3. **Test it at the call site, not the definition.** Write a short snippet that uses the type and check that the compiler accepts the cases you want and rejects the cases you do not. If a simple union literal would work just as well, use that instead — do not reach for generics unless the set of valid strings is open (i.e., caller-defined).

4. **Add `infer` only when you need to extract, not just match.** If you only need to *validate* that a string matches a pattern, a conditional type with no `infer` is sufficient and simpler. Add `infer` when you need to capture a sub-string and use it downstream.

5. **Recurse only when the token count is unbounded.** If the thing you are parsing always has exactly two segments (e.g., `"namespace:action"`), use two `infer` bindings and stop. Recursion is the right tool only when the input length varies at call time.

6. **Name the result type explicitly at the call site.** Instead of letting callers see ``RouteParams<"/users/:id/posts/:postId">``, expose a clean return type annotation in the function that uses it. The cleverness lives inside the library; the caller sees `{ id: string; postId: string }`.

7. **If the type takes more than a few seconds to understand, add a comment.** Template literal types are self-documenting to people who know the feature; they are opaque to people who do not. A one-line comment explaining the convention costs nothing.

---

## Produce the Artifact

### The `RouteParams<T>` type

The goal: given a path string like `"/users/:id/posts/:postId"`, produce a record type `{ id: string; postId: string }` — mapping each `:param` token to `string`.

Build it in three steps.

**Step 1 — extract one param name**

First, write a helper that peels one `:param` token out of the front of a string:

```ts
// If the string starts with "/:something", extract "something" and the rest.
// If the string starts with "/literal", skip the segment and continue.
// Otherwise return never (no params found).
type ExtractFirstParam<T extends string> =
  T extends `/:${infer Param}/${infer Rest}`
    ? [Param, `/${Rest}`]
    : T extends `/:${infer Param}`
      ? [Param, ""]
      : T extends `/${infer _Literal}/${infer Rest}`
        ? [never, `/${Rest}`]
        : T extends `/${infer _Literal}`
          ? [never, ""]
          : [never, ""];
```

This returns a tuple: the first element is the param name (or `never` if the segment is a literal), and the second element is the remaining string to recurse over.

**Step 2 — collect all param names into a union**

```ts
type ParamNames<T extends string> =
  ExtractFirstParam<T> extends [infer Name, infer Rest extends string]
    ? Name extends string
      ? Name | ParamNames<Rest>
      : ParamNames<Rest>
    : never;

type TestNames = ParamNames<"/users/:id/posts/:postId">;
// "id" | "postId"
```

The recursion terminates when `Rest` becomes `""` and `ExtractFirstParam<"">` returns `[never, ""]`, so `ParamNames<"">` resolves to `never`, which collapses out of the union.

**Step 3 — turn the union of names into a record**

```ts
type RouteParams<T extends string> = {
  [K in ParamNames<T>]: string;
};

type Params = RouteParams<"/users/:id/posts/:postId">;
// { id: string; postId: string }
```

The mapped type iterates over the union produced by `ParamNames<T>` and assigns each member the value type `string`. That's it — the full machinery produces a clean, flat record.

**Step 4 — use it in a real function**

```ts
function navigate<T extends string>(
  path: T,
  params: RouteParams<T>
): string {
  return Object.entries(params).reduce(
    (acc, [key, value]) => acc.replace(`:${key}`, value as string),
    path
  );
}

// Correctly typed — compiler knows exactly which params are required
navigate("/users/:id/posts/:postId", { id: "42", postId: "7" }); // OK
navigate("/users/:id/posts/:postId", { id: "42" });               // Error: missing postId
navigate("/users/:id/posts/:postId", { id: "42", postId: "7", extra: "x" }); // Error: excess
```

The caller never sees the template literal machinery. They see a function that demands the right keys, and the compiler enforces it.

**When is this worth it?**

`RouteParams<T>` earns its complexity in a router library or a typed API client where the set of routes is defined by the user at call time — the type must be *generic* because you cannot enumerate the routes in advance. If your routes are a fixed, known set, a hand-written type or a `satisfies` check against a config object is simpler, faster to compile, and easier to read. Use the recursive template literal version when the input is open-ended; use a plain type alias or a const map when it is closed.

---

### Typed event emitters with `Capitalize`

Here is a second self-contained artifact — a typed event emitter base class where handler property names are derived from event names:

```ts
type EventMap = Record<string, unknown>;

type HandlerMap<E extends EventMap> = {
  [K in keyof E as `on${Capitalize<string & K>}`]: (payload: E[K]) => void;
};

// Usage
interface AppEvents {
  click:   MouseEvent;
  keydown: KeyboardEvent;
  resize:  UIEvent;
}

type AppHandlers = HandlerMap<AppEvents>;
// {
//   onClick:   (payload: MouseEvent)    => void;
//   onKeydown: (payload: KeyboardEvent) => void;
//   onResize:  (payload: UIEvent)       => void;
// }
```

The key insight: the handler names are *derived* from the event names, not declared separately. Add a new event to `AppEvents`, and the handler type appears automatically. Forget to handle it, and nothing breaks — but the type is there ready to be used.

---

### CSS property subset with template literals

A third realistic pattern: constraining a function to accept only CSS custom property names (which must start with `--`):

```ts
type CSSCustomProperty = `--${string}`;

function setCustomProperty(name: CSSCustomProperty, value: string): void {
  document.documentElement.style.setProperty(name, value);
}

setCustomProperty("--primary-color", "#3b82f6"); // OK
setCustomProperty("color", "#3b82f6");           // Error: "color" is not `--${string}`
```

This is template literal types at their simplest — a prefix constraint with no extraction, no recursion, no `infer`. It is often the right level of complexity.

---

## Pitfalls

### 1. Union explosion

**What happens:** You write a template literal type that crosses multiple large unions, and the compiler bogs down or surfaces an error like "Expression produces a union type that is too complex to represent."

**Example:**
```ts
// Do not do this
type AllCSSProperties = "color" | "background" | "border" | /* ...50 more... */;
type AllPseudoClasses  = "hover" | "focus" | "active" | /* ...20 more... */;
type CSSRule = `${AllCSSProperties}:${AllPseudoClasses}`; // potentially 1000+ members
```

**Fix:** Narrow your unions to the smallest set that actually appears at a call site, or use a plain `string` with a branded type for runtime validation instead of a 1000-member literal union. If you need all combinations, ask whether they are really needed at the *type level* or just at runtime.

---

### 2. `infer` greediness surprises

**What happens:** A template literal pattern with multiple `infer` positions does not match the way you expect because TypeScript infers the *shortest* possible match for early positions and the *longest* for the last.

**Example:**
```ts
type Split<T extends string> =
  T extends `${infer A}/${infer B}`
    ? [A, B]
    : never;

type S = Split<"a/b/c">; // ["a", "b/c"] — NOT ["a/b", "c"]
```

The first `infer A` takes the minimum (`"a"`), and `infer B` absorbs the rest (`"b/c"`). This is consistent and predictable once you know the rule, but it surprises people who expect the split to be symmetric.

**Fix:** Use this behavior deliberately. For a left-to-right parse (peel from the front), the greedy-tail behavior of the last `infer` is exactly what you want for recursion. Design your patterns to match this directionality rather than fighting it.

---

### 3. Forgetting `string & K` in mapped types

**What happens:** You write `` `on${Capitalize<K>}` `` inside a mapped type and get a type error because `K` might include `symbol` or `number` keys.

**Fix:** Always write `string & K` when remapping keys through a template literal:

```ts
// Wrong — K might be symbol or number
[K in keyof T as `on${Capitalize<K>}`]: ...

// Right
[K in keyof T as `on${Capitalize<string & K>}`]: ...
```

---

### 4. Recursion depth errors

**What happens:** Your recursive template literal type hits TypeScript's internal recursion limit and the compiler surfaces an error or silently resolves the type to `never` or `unknown`.

**Fix:** Keep recursive template literal types shallow. If you find yourself needing to walk a string of arbitrary length, consider whether a runtime Zod/Valibot schema (which validates at runtime) is more appropriate than a compile-time type. Compile-time parsing is powerful but not unbounded.

---

### 5. Clever types that obscure call sites

**What happens:** You write a sophisticated template literal type, and your teammates cannot figure out why a call is failing or what type the parameter expects. The IDE tooltip shows a deeply nested conditional type, not a clean record.

**Example error message (simplified):**
```
Argument of type '{ id: string }' is not assignable to parameter of type
RouteParams<"/users/:id/posts/:postId">
```

If `RouteParams` is opaque to the reader, this error tells them nothing actionable.

**Fix:** When exposing template-literal-powered types in a public API, resolve them explicitly in the function's return type or wrap them in a named alias so tooltips show the expanded form. TypeScript's `Expand<T>` trick (intersecting with `{}` or using a mapped identity type) can force the IDE to display the expanded shape:

```ts
type Expand<T> = T extends infer O ? { [K in keyof O]: O[K] } : never;

// Now RouteParams<"/users/:id/posts/:postId"> displays as { id: string; postId: string }
type Params = Expand<RouteParams<"/users/:id/posts/:postId">>;
```

---

### 6. Using template literal types where a simple union would do

**What happens:** You reach for a template literal type to express a fixed set of strings that could have been written as a plain union literal.

```ts
// Overcomplicated
type Direction = `${"north" | "south"}${"east" | "west" | ""}`;

// Clearer
type Direction = "north" | "south" | "northeast" | "northwest"
               | "southeast" | "southwest";
```

The template literal version is harder to read, harder to search, and produces identical compiled output.

**Fix:** Use template literal types when the strings are *derived from an open-ended generic parameter* or when there is a large combinatorial space that would be tedious to enumerate by hand. For small, fixed sets, write the union out.

---

## Terms Used

**Template literal type**
A type written with backtick syntax (`` `prefix_${T}_suffix` ``) that constructs new string types by embedding and combining other types. Distributes over unions to produce cross-products.

**Intrinsic string manipulation types**
The four compiler-built types — `Uppercase<S>`, `Lowercase<S>`, `Capitalize<S>`, `Uncapitalize<S>` — that transform the casing of a string literal type. They cannot be expressed in user-land TypeScript and are implemented directly in the compiler.

**`infer` in a template literal**
Using the `infer` keyword inside a template literal pattern to capture a matched sub-string as a new type variable. Enables string parsing at the type level.

**Greedy-tail inference**
TypeScript's behavior when multiple `infer` positions appear in a template literal: early positions match the shortest possible string, and the last position absorbs the rest. A predictable rule once internalized.

**Key remapping (`as`)**
The `as` clause inside a mapped type (`[K in keyof T as NewKey<K>]`) that transforms each key before it appears in the output type. Combining `as` with a template literal allows synthesizing new key names from existing ones.

**Recursive template literal type**
A type alias that refers to itself in its own definition, peeling a token from a string on each iteration. Used to walk strings of variable length at the type level. Subject to the compiler's recursion depth limit.

**Union explosion**
The situation where a template literal type combining multiple large unions produces a combinatorial number of string literal members, causing slow type-checking or a compiler error.

**`Expand<T>` idiom**
A mapped identity type (`` T extends infer O ? { [K in keyof O]: O[K] } : never ``) that forces TypeScript to display the *resolved* shape of a complex type in IDE tooltips, rather than the alias name.

---

## Going Deeper

**Immediate next practice:**
- Implement `Split<T extends string, Sep extends string>` — a type that splits a string on any separator into a tuple of segments. This exercises multi-position `infer` and recursion in a reusable way.
- Look at how tRPC or React Router v6's TypeScript types use template literals to derive param types from route strings. Reading production library types is the fastest path to building intuition for when the pattern is warranted.
- Try the `Expand<T>` idiom on your `RouteParams<T>` and compare the IDE tooltip before and after. Understanding how TypeScript displays complex types is practical, not cosmetic.

**TypeScript handbook sections to read:**
- "Template Literal Types" in the official handbook — it covers the distribution behavior and intrinsic types with examples straight from the compiler team.
- The release notes for TypeScript 4.1 (where template literal types shipped) include the original design rationale and the known limitations — worth reading once.

**Bridge to lesson 8:**
All of the type-level elegance in this lesson exists entirely at compile time. The moment your code runs, the type annotations are gone and you are back in untyped JavaScript. Lesson 8 confronts that reality head-on: how do you describe code that *already exists as JavaScript* (declaration files), and how do you safely cross the boundary where types end and runtime values begin (type guards and assertion functions)? The discipline of template literal types — building precise compile-time guarantees — makes the loss of them at runtime feel more acute, which is exactly the right mindset to bring into lesson 8.
