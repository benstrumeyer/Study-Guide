# Objects & prototypes

> Every JavaScript object has a secret pointer to another object — its prototype — and property lookup follows that chain until the property is found or the chain ends at `null`.

## Intuition

Think of prototype inheritance like a company org chart, but for looking up information. When you ask Rex the dog "can you speak?", Rex first checks his own pockets (own properties). Nothing there. So he asks his manager, DogProto — who has a `speak` method. Found it.

If DogProto didn't have it either, the search would keep climbing: AnimalProto, then Object.prototype, then dead end (`null`). This chain of managers is the **prototype chain**. Objects don't copy methods — they *delegate* the lookup upward. That's the whole model.

`call`, `apply`, and `bind` are tools for controlling *who plays the role of `this`* when a function runs. The function doesn't change; only the context it sees as `this` is swapped in.

## What's actually happening

Every object stores an internal slot, `[[Prototype]]`, which points to another object (or `null`). Property access (`obj.method`) triggers a lookup: check `obj`'s own properties first, then follow `[[Prototype]]` to the next object and repeat — recursively — until found or `null` is reached. This is specified behavior, not a runtime quirk.

`Object.create(proto)` creates a new object whose `[[Prototype]]` is set to `proto` directly, giving you the prototype chain without any constructor ceremony. This is the primitive operation that `class` desugars to.

`this` is determined at call time, not definition time (for regular functions). Three built-ins let you override the default:

- **`fn.call(ctx, ...args)`** — calls `fn` immediately with `this = ctx`.
- **`fn.apply(ctx, args)`** — same, but accepts args as an array.
- **`fn.bind(ctx, ...partial)`** — returns a *new* function with `this` and leading args permanently locked in (a closure wrapping the original).

`bind` is the most interesting: the returned function is itself a closure — it closes over the original function reference and the locked `this`, so every later call picks up those captured values without re-specifying them.

## Walkthrough

The PoC builds a two-level inheritance hierarchy (`Animal → Dog`) entirely with `Object.create`, implements `myBind` from scratch, and provides an interactive chain visualizer.

**Chain visualizer** — click "dog (Rex)", "animal (Leo)", or `{}` to see that object's prototype chain rendered as a left-to-right node sequence. Green is the instance itself; violet nodes are the prototype links the engine follows on every property access. The chain always terminates at `null`.

**`createAnimal` / `createDog` (proto-utils.ts)** — `AnimalProto` is a plain object with a `speak` method. `DogProto` is created via `Object.create(AnimalProto)`, then given its own `speak` (overriding Animal's) and a `fetch` method. `createDog` calls `Object.create(DogProto)` and stamps own properties (`name`, `breed`) onto the result. The instance has *zero* methods of its own; every method call walks the chain at runtime.

**Method lookup** — click "animal.speak()" to see AnimalProto's generic version run. Click "dog.speak()" to see DogProto's override win (the engine finds it on DogProto before reaching AnimalProto). Click "own vs inherited" to see `Object.keys(dog)` list only `name` and `breed` — the methods are not own properties, they're inherited, which is why `hasOwnProperty` doesn't find them.

**`myBind(greet, ctx, "Hello")`** — the implementation closes over `original` (the function) and `partial` (pre-filled args), returns a `bound` function. When called later with `("!")`, `bound` prepends the partial args and calls `original.apply(ctx, ["Hello", "!"])`. Click the bind button to see the locked `this.user = "Alice"` and pre-filled `"Hello"` in action. `myCall` and `myApply` are thin wrappers demonstrating the immediate-invocation variants.

The right-hand `CodeViewer` shows the complete `proto-utils.ts` so you can read the mechanics and the running demo at the same time.

## Tools

- **`Object.create(proto)`** — the lowest-level way to set up a prototype chain; use it when you need explicit prototype control without a `class` declaration.
- **`Object.getPrototypeOf(obj)`** — reads the `[[Prototype]]` slot at runtime; use it in debugging to confirm an object's chain is what you think.
- **`Object.keys(obj)` / `hasOwnProperty`** — enumerate only *own* properties (not inherited ones); reach for these whenever you need to tell own from inherited.
- **`Function.prototype.bind`** — the production version of `myBind`; use it to lock `this` for callbacks, event handlers, and partial application.
- **`Function.prototype.call` / `apply`** — use `call` for a known arg list, `apply` when args arrive as an array (e.g., forwarding a `arguments` object or a spread).
- **Chrome DevTools → Sources, "Scope" pane** — pause inside any method; the **Closure** and **Local** sections show the exact `this` and captured variables the engine sees.
- **DevTools → Console, `__proto__` / `Object.getPrototypeOf`** — inspect a live object's chain interactively; `obj.__proto__` is non-standard but universally supported for quick console inspection.
- **DevTools → Memory → heap snapshot** — prototype chains are cheap (shared objects), but if you accidentally stamp methods directly onto instances (breaking the shared-prototype model) the snapshot reveals the bloat.
