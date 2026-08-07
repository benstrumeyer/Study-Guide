# Signals: The Reactivity Shift

> Relocate React/Vue reactivity instincts onto Angular's signal graph: signal, computed, effect, linkedSignal — and the rule "derive with computed, don't sync with effect."

**Tier:** Novice  ·  **Lesson handle:** Build a small cart total that uses `signal` for state, `computed` for a derived total, `linkedSignal` for a quantity field that resets when the product changes, and exactly one `effect` for a side effect that does not write back into the graph — then explain, out loud, why each choice belongs where it is.

---

## Intuition

If you have written React or Vue, you already have a mental model for reactive state, and that model is about to actively mislead you.

In React, `useState` gives you a snapshot. When state changes, React re-runs your whole component function from top to bottom, produces a brand-new snapshot of "what the UI should look like right now," and diffs it against the last one. Every render is a fresh photograph of the entire scene. The component function is a camera that takes the picture again, in full, every single time something might have changed.

Angular signals are not a camera. They are a **spreadsheet**.

Think about a spreadsheet with three cells: `A1` holds a price, `A2` holds a quantity, and `A3` contains the formula `=A1*A2`. When you change `A1`, Excel does not immediately recompute `A3`. It marks `A3` as "needs recalculation" and waits. The recalculation only actually happens the moment something asks to *look at* `A3` — when you scroll to that cell, or another formula that depends on it gets evaluated. Until then, `A3` just sits there, flagged dirty, holding its stale-but-not-yet-discarded last value.

That is exactly how Angular's signal graph behaves:

- A `signal()` is a cell you can write into directly — like `A1` or `A2`.
- A `computed()` is a formula cell — like `A3`. It does not run when its inputs change. It runs **when someone reads it, and only if it's currently marked stale.**
- Nothing re-runs "the whole component." There is no full re-render sweep to reason about. There is a graph of cells, and a lazy, memoized recalculation rule.

This is a **pull-based** system, not a **push-based** one. When you write to a signal, nothing computes immediately — a notification ripples outward marking dependents as stale, but the actual work of recomputing is deferred until something pulls on that value by reading it. React's model pushes a full re-render eagerly on every state change (with the diff as an optimization layered on top). Angular's signal graph does the opposite: writes are cheap notifications, and computation only happens lazily, on demand, at the exact moment of read.

Once this distinction is load-bearing in your head, most of what looks unfamiliar about `computed`, `effect`, and `linkedSignal` becomes obvious, because they are just different roles in a spreadsheet: formula cells, an "export to printer" step, and a cell that resets when a different cell changes.

---

## What's actually happening

### The graph, not the render

A signal-based Angular application is, structurally, a directed graph:

- **Writable roots** — plain `signal()` values. These are the only nodes anyone can write into directly.
- **Computed derivations** — `computed()` nodes. Each one is a pure function of whatever signals it reads. It cannot be written to directly; it has no `.set()`.
- **Consumers** — the places that actually *read* a signal's value and thereby pull work out of the graph: template bindings (via change detection) and `effect()`.

The critical thing to internalize is that a `computed` is not "subscribed" to specific signals the way you might wire up an event listener. It has no predeclared dependency list. Angular discovers the dependencies of a `computed` by watching **which signals get read during the one execution of its function body**. Whatever `.value` reads actually happen during that run become edges in the graph. Nothing else does.

This has a sharp, useful consequence: **an untaken branch creates no edge.**

```ts
const useDiscount = signal(false);
const price = signal(100);
const discountRate = signal(0.1);

const finalPrice = computed(() => {
  if (useDiscount()) {
    return price() * (1 - discountRate()); // only read when useDiscount is true
  }
  return price();
});
```

If `useDiscount()` is `false` the first time `finalPrice` is evaluated, `discountRate` is never read during that execution — so `finalPrice` has no dependency edge to `discountRate` at all, right now. If you flip `discountRate` from `0.1` to `0.2` while `useDiscount` is still `false`, `finalPrice` will not be marked stale, because as far as the graph is concerned, `finalPrice` currently doesn't care about `discountRate`. The moment `useDiscount()` flips to `true` and `finalPrice` is re-evaluated, it reads `discountRate()`, and *now* that edge exists — going forward, changes to `discountRate` will invalidate `finalPrice` again. The dependency graph is not static; it is rebuilt, precisely, on every recomputation, from exactly what was actually touched.

This is fundamentally different from a `useMemo` dependency array in React, where you hand-write the list of things that should trigger recomputation, and it is on you to keep that list honest. Angular's tracking is automatic and exact, derived from real reads, not from a list you maintain by hand.

### `computed(fn, options?)` — a memoized, lazy formula cell

```ts
const total = computed(() => quantity() * price());
```

Three properties define `computed`:

1. **Lazy.** The function body does not run when you declare the `computed`, and it does not run again just because a dependency changed. It runs on read.
2. **Memoized.** If nothing it depends on has changed since the last time it was read, reading it again returns the cached value without re-running the function at all.
3. **Pure.** A `computed` function should only read signals and derive a value — no writes, no side effects, no reaching outside the graph. It exists purely to answer the question "given the current inputs, what should this value be?"

The `options?` parameter lets you customize equality checking — by default, Angular uses referential/value equality (via `===` for primitives) to decide whether a recomputed value actually counts as "changed" for the purposes of notifying anything downstream. If your `computed` returns an object and you want structural comparison instead of reference comparison, you supply a custom equality function there. The exact shape of that options object is an implementation detail you'll encounter in the API docs rather than something worth memorizing here — the concept that matters is: equality checking is configurable, and it is what determines whether a "recompute" actually counts as a "change" that propagates further.

### `effect()` — the deliberate exit from the graph

Everything so far — `signal`, `computed` — lives *inside* the graph. Nothing outside your application has been touched yet; you have just been describing relationships between values.

At some point, something has to actually happen in the world: a `console.log`, a write to `localStorage`, initializing a third-party chart library, imperatively focusing a DOM element, syncing to a WebSocket. That is what `effect()` is for. An effect is a function that runs (on creation, and then again whenever any signal it read during its last run changes), specifically to push a value *out* of the reactive graph and into some outside system.

```ts
effect(() => {
  console.log(`Cart total is now $${total()}`);
  localStorage.setItem('cartTotal', String(total()));
});
```

Like `computed`, an effect's dependencies are tracked automatically by what it reads during execution — same rule, same "untaken branch creates no edge" behavior. The difference is what it's *for*. A `computed` answers "what is this value?" for consumption inside the graph. An `effect` says "when this value changes, go do something to the outside world." One stays inside the spreadsheet; the other is the fax machine bolted to the side of it that prints a page every time a cell changes.

### The cardinal sin: writing a signal from inside an effect

Here is the mistake this lesson exists to prevent. Suppose you want a "total with tax" value:

```ts
// DO NOT DO THIS
const subtotal = signal(100);
const taxRate = signal(0.08);
const totalWithTax = signal(0);

effect(() => {
  totalWithTax.set(subtotal() * (1 + taxRate())); // writing a signal from an effect
});
```

This looks like it works. It even runs. But you have just created an **invisible edge** in your dependency graph — one that lives outside the graph's own bookkeeping. `totalWithTax` is a plain writable signal from the graph's point of view; nothing marks it as "derived from `subtotal` and `taxRate`." The relationship exists only as a side effect of an effect's body, and effects run asynchronously relative to signal writes and change detection — not synchronously inside the same write.

The practical symptom is a UI that is **late by one frame** (or one microtask): you set `subtotal`, the template re-renders using the *old* `totalWithTax` because the effect that would update it hasn't run yet, and then a moment later the effect fires, updates `totalWithTax`, and *another* change-detection pass has to happen to catch the UI up. Instead of one clean update, you get a visible flicker, or state that's transiently inconsistent when read by anything else at the same instant.

Compare that to just deriving it properly:

```ts
// DO THIS
const subtotal = signal(100);
const taxRate = signal(0.08);
const totalWithTax = computed(() => subtotal() * (1 + taxRate()));
```

Now `totalWithTax` is not a separate node with a mysterious update lag — it *is* the formula, evaluated lazily and synchronously (from the caller's point of view) the moment anything reads it. There is no gap where it can be wrong, because it has no independent existence to be wrong in. The rule is: **if a value can be expressed as a pure function of other signals, it must be a `computed`, never a signal that an `effect` keeps in sync.** Reach for `effect` only when you are leaving the graph entirely — logging, DOM imperatives, third-party widgets, persistence — not when you are trying to keep two pieces of internal state consistent with each other.

### `linkedSignal({ source, computation, equal?, debugName? })` — writable, but source-tracking

There is a real, common case that `computed` cannot handle and a plain `signal` handles badly: a value that is normally *writable* by the user, but that should **reset** whenever some other signal changes.

The canonical example: a product picker with a quantity field. The quantity should default to `1` whenever the selected product changes, but the user should still be able to type a different quantity while that product stays selected.

A plain `signal` can't do this — it has no idea a "product changed" event should reset it; you'd have to wire that up by hand, probably with an effect that writes into it (the anti-pattern above). A `computed` can't do this either — a `computed` is *read-only*; the user can't type into it.

`linkedSignal` is built exactly for this shape:

```ts
const selectedProduct = signal(products[0]);

const quantity = linkedSignal({
  source: selectedProduct,
  computation: () => 1, // reset value whenever `source` changes
});
```

- `source` is the signal (or computed) to watch.
- `computation` produces the value to reset to whenever `source` changes. It receives the new source value so the reset can depend on it if needed (for example, clamping quantity to a per-product maximum).
- `quantity` behaves like a normal writable signal the rest of the time — `quantity.set(5)` works fine — but the instant `selectedProduct` changes, `quantity` snaps back to whatever `computation` returns.
- `equal?` lets you customize the equality check used to decide whether the source has "really" changed, same idea as `computed`'s equality option.
- `debugName?` is a plain label attached for debugging tools, purely diagnostic — it has no effect on behavior.

The mental shortcut: `computed` is *always* derived, never writable. `linkedSignal` is *writable*, but has a reset relationship to some other signal. `signal` is writable with no relationship to anything else at all.

### `debounced()` (v22)

Angular v22 added `debounced()` as a signal-graph-native way to debounce a signal or a resource — producing a derived value that only updates after the source has been stable for some interval, instead of on every write. It exists to cover a case that used to require reaching for RxJS's `debounceTime` and bridging it back into signals by hand (`toSignal(sourceObservable.pipe(debounceTime(300)))`). The exact call signature is newer and worth checking against the current API reference when you use it, but the concept fits squarely into the graph model already built here: it is another way of producing a value from a source, on a schedule other than "every write" or "every read."

### Two exits, one graph

Here is the shape of the whole system as a diagram. Writable roots feed computed derivations, which feed other computed derivations, and the graph has exactly two legitimate ways for a value to leave it: being read by a template (through change detection) and being read inside an `effect`. The dotted red line is the mistake — an effect writing back into a signal, which creates a cycle the graph's own bookkeeping doesn't see.

```mermaid
flowchart LR
    subgraph Roots["Writable roots"]
        S1["signal: subtotal"]
        S2["signal: taxRate"]
        S3["signal: selectedProduct"]
    end

    subgraph Derived["Computed derivations"]
        C1["computed: totalWithTax"]
    end

    subgraph Linked["linkedSignal"]
        L1["linkedSignal: quantity<br/>(source: selectedProduct)"]
    end

    S1 --> C1
    S2 --> C1
    S3 -.->|"resets on change"| L1

    C1 --> T["Template render<br/>(change detection reads it)"]
    C1 --> E["effect: log / persist / DOM"]

    E -.->|"ANTI-PATTERN:<br/>write-back into a signal"| S1

    classDef bad stroke:#c0392b,stroke-width:2px,stroke-dasharray: 4 3;
    class E bad
```

### A computed's lifecycle: clean, stale, recomputed

The second piece worth seeing as a diagram is the lifecycle of a single `computed` node over time — because "lazy and memoized" is easy to say and easy to misunderstand until you watch it as states rather than as a sentence.

```mermaid
stateDiagram-v2
    [*] --> Clean: first read evaluates and caches

    Clean --> Stale: a tracked dependency writes a new value
    Stale --> Stale: more dependencies write<br/>(still marked dirty, not yet recomputed)

    Stale --> Recomputing: something reads this computed
    Recomputing --> Clean: value cached,<br/>dependency edges rebuilt from what was read

    Clean --> Clean: read again with no dependency changes<br/>(returns cached value, no re-execution)
```

The detail worth sitting with: moving from **Stale** to **Recomputing** only happens on a *read*. A `computed` can sit in the Stale state indefinitely — its dependencies can change five more times — and the function body will not run again until something actually asks for the value. That's the pull-based, lazy part made concrete. And notice the loop back into `Recomputing` rebuilding "dependency edges from what was read" — that's the untaken-branch behavior from earlier, shown as part of the lifecycle rather than as a rule to memorize.

---

## The workflow (copy this)

Use this decision procedure every time you're about to declare a new reactive value in an Angular component or service.

1. **Ask: can this value be computed purely from other signals I already have?** If yes, it's a `computed`. Full stop — do not reach for `effect` or a manually-synced `signal`, even if `computed` feels like more setup for something "simple."

2. **Ask: does this value need to be user-writable, but reset whenever some other signal changes?** If yes, it's a `linkedSignal`, with `source` pointing at the thing that should trigger the reset and `computation` producing the reset value.

3. **Ask: is this genuinely new state, with no derivation relationship to anything else — the actual source of truth?** If yes, it's a plain `signal`.

4. **Ask: am I trying to make something happen outside the graph** — a log line, a DOM mutation, initializing a non-Angular widget, persisting to storage, telemetry? If yes, that's the one legitimate use of `effect`. If you find yourself calling `.set()` on a signal from inside that effect, stop — go back to step 1, because you're almost certainly trying to derive a value and reaching for the wrong tool.

5. **Before finalizing a `computed`, check what it reads.** If it has conditional branches, make sure you're comfortable that a dependency read inside an untaken branch will not create an edge yet — and that this is actually what you want (usually it is; occasionally you need to read a signal unconditionally near the top of the function specifically to force the edge to always exist).

6. **Name things for what they are, not for how they're stored.** `totalWithTax`, not `totalWithTaxSignal` — the point of signals is that consumers mostly don't need to know or care whether something is a root, a computed, or a linkedSignal; they just read it.

This diagram is the same decision procedure, drawn as a tree:

```mermaid
flowchart TD
    Q0["New reactive value needed"] --> Q1{"Is it purely derivable<br/>from other signals?"}
    Q1 -->|Yes| A1["computed(() => ...)"]
    Q1 -->|No| Q2{"Writable by the user,<br/>but should reset when<br/>some other signal changes?"}
    Q2 -->|Yes| A2["linkedSignal({ source, computation })"]
    Q2 -->|No| Q3{"Is this genuinely new,<br/>independent state?"}
    Q3 -->|Yes| A3["signal(initialValue)"]
    Q3 -->|No| Q4{"Is the goal to push<br/>something OUT of the graph<br/>(log, DOM, storage, widget)?"}
    Q4 -->|Yes| A4["effect(() => ...)"]
    Q4 -->|"No / it writes<br/>another signal"| WARN["Stop — this is the<br/>write-back anti-pattern.<br/>Go back to Q1."]
```

---

## Produce the artifact

Build a small cart panel that exercises all four constructs. No HTTP, no routing — just the graph.

```ts
import { Component, signal, computed, linkedSignal, effect } from '@angular/core';

interface Product {
  id: string;
  name: string;
  price: number;
  maxQuantity: number;
}

const PRODUCTS: Product[] = [
  { id: 'mug', name: 'Coffee Mug', price: 12, maxQuantity: 10 },
  { id: 'shirt', name: 'T-Shirt', price: 25, maxQuantity: 5 },
  { id: 'poster', name: 'Poster', price: 8, maxQuantity: 20 },
];

@Component({
  selector: 'app-cart-panel',
  template: `
    <label>
      Product:
      <select (change)="onProductChange($event)">
        @for (p of products; track p.id) {
          <option [value]="p.id">{{ p.name }} — {{ '$' + p.price }}</option>
        }
      </select>
    </label>

    <label>
      Quantity:
      <input
        type="number"
        [value]="quantity()"
        (input)="onQuantityInput($event)"
        [max]="selectedProduct().maxQuantity"
        min="1"
      />
    </label>

    <p>Total: {{ '$' + total() }}</p>
  `,
})
export class CartPanelComponent {
  products = PRODUCTS;

  // 1. Root writable state — the actual source of truth.
  selectedProduct = signal<Product>(PRODUCTS[0]);

  // 2. linkedSignal — writable by the user, but resets to 1
  //    every time selectedProduct changes.
  quantity = linkedSignal({
    source: this.selectedProduct,
    computation: () => 1,
  });

  // 3. computed — pure derivation, recomputed lazily on read,
  //    memoized until selectedProduct or quantity actually changes.
  total = computed(() => this.selectedProduct().price * this.quantity());

  constructor() {
    // 4. effect — the one legitimate exit from the graph in this example.
    //    It reads total() and quantity() and pushes a value OUT
    //    (here, just logging) — it never writes back into a signal.
    effect(() => {
      console.log(
        `Cart: ${this.quantity()} x ${this.selectedProduct().name} = $${this.total()}`,
      );
    });
  }

  onProductChange(event: Event) {
    const id = (event.target as HTMLSelectElement).value;
    const found = this.products.find((p) => p.id === id);
    if (found) this.selectedProduct.set(found);
  }

  onQuantityInput(event: Event) {
    const value = Number((event.target as HTMLInputElement).value);
    if (Number.isFinite(value) && value > 0) this.quantity.set(value);
  }
}
```

**Verify your understanding by answering these, in order:**

1. Type a quantity of `7`, then switch the selected product. What does `quantity()` become, and which construct is responsible?
2. `total` reads both `selectedProduct()` and `quantity()`. Is `total` a dependency edge of `quantity`, or is `quantity` a dependency edge of `total`? Which direction does the graph actually point?
3. Delete the `effect` entirely and the app still computes totals correctly on screen. Why does the template not need the effect to function? What is the effect actually contributing that the template alone would not?
4. Deliberately break the rule: move the `console.log` logic into a version that also does `this.quantity.set(this.total() > 100 ? 5 : this.quantity())` inside the effect. Predict, before running it, what symptom you'll see, then run it and see if you were right.
5. Add a discount toggle (`signal(false)`) and a discount computation inside `total` that only reads a `discountRate` signal when the toggle is on. Confirm — by logging inside the effect — that changing `discountRate` while the toggle is off does not trigger a recompute.

---

## Pitfalls

### 1. Treating signals like `useState` and expecting a render sweep

```ts
// WRONG MENTAL MODEL: "every signal write causes the whole component to re-run"
const count = signal(0);
// (there is no re-run of a component function the way React re-runs on setState —
// only the specific template bindings that read count() are affected,
// and even that is mediated by change detection, not a full function re-execution)
```

There is no equivalent of React re-invoking your component function top-to-bottom. Signals track fine-grained read sites. Writing a signal marks its dependents stale; it does not "re-render a component" in the React sense. Don't hunt for a re-render lifecycle hook that doesn't exist here.

### 2. Writing to a signal inside an `effect` to "keep it in sync"

```ts
// BUG: creates an invisible edge, causes late-by-one-frame UI
effect(() => {
  derivedTotal.set(price() * quantity());
});

// FIX: derive it — no lag, no invisible edge, no possibility of drift
const derivedTotal = computed(() => price() * quantity());
```

If you ever type `.set(` inside an `effect` body and the value you're setting could instead be expressed as a function of the signals you just read, stop and convert it to a `computed`.

### 3. Assuming a `computed`'s dependencies are fixed at declaration time

```ts
const showDetails = signal(false);
const details = signal('secret info');

const label = computed(() => {
  if (showDetails()) return details(); // only tracked once this branch actually runs
  return 'hidden';
});
```

Until `showDetails()` is `true` at least once during a recomputation, `label` has no edge to `details` — changing `details` while `showDetails` is `false` will not invalidate `label`. This is correct and desired behavior, not a bug, but it surprises people who expect dependency tracking to work like a static analysis of the source code rather than a runtime record of what was actually read.

### 4. Using `linkedSignal` where a plain `computed` would do

```ts
// SUSPECT: if the user never needs to override this value, computed is simpler
const displayName = linkedSignal({
  source: user,
  computation: (u) => u.name,
});

// BETTER, if displayName is never independently writable:
const displayName = computed(() => user().name);
```

Reach for `linkedSignal` only when the value genuinely needs to be independently writable *and* reset on some other signal's change. If nothing ever calls `.set()` on it, it isn't earning its keep over a plain `computed`.

### 5. Using `signal` where the value is actually derived

```ts
// SUSPECT: two signals holding a relationship that has to be maintained by hand somewhere
const items = signal<Item[]>([]);
const itemCount = signal(0); // now something, somewhere, has to keep this in sync

// BETTER: one source of truth, one derivation
const items = signal<Item[]>([]);
const itemCount = computed(() => items().length);
```

Every extra writable signal that mirrors another value is a place where the two can drift out of sync. If a value's only reason to exist is "I need `X`'s length/sum/formatted form," it should be a `computed`, not a second signal someone has to remember to update.

### 6. Putting expensive, non-pure work inside a `computed`

A `computed` can be re-evaluated any time its dependencies change and something reads it — including, potentially, more than once if multiple readers pull on it before the memoized cache settles, depending on how your code structures reads. Treat the function body as something that should be cheap and free of side effects: no network calls, no mutation of external state, no `console.log` (that belongs in an `effect`). If a derivation is genuinely expensive, that's a signal you may need caching, debouncing, or to reconsider whether it should be computed on every read at all.

---

## Terms used

**Signal graph** — The set of `signal`, `computed`, and `linkedSignal` nodes in an application and the dependency edges between them, discovered automatically by tracking which signals are actually read during each node's evaluation.

**Pull-based / lazy evaluation** — A model where writing a value does not immediately trigger recomputation of things that depend on it; recomputation happens only when something later reads the dependent value. Contrast with a push-based model, where a write immediately propagates work outward (closer to React's render-on-setState behavior).

**Memoization** — Caching a computed result so that reading it again, when nothing it depends on has changed, returns the cached value instead of re-running the derivation function.

**`signal(initialValue)`** — A writable reactive root. Read by calling it as a function (`mySignal()`); written with `.set(value)` or `.update(fn)`.

**`computed(fn, options?)`** — A read-only, lazily-evaluated, memoized derivation. Its dependencies are whatever signals `fn` actually reads during execution, not a hand-declared list. Has no `.set()`.

**`effect(fn)`** — A function that re-runs whenever a signal it read during its last run changes, intended for side effects that leave the reactive graph (logging, DOM work, persistence, third-party integrations). Should not write to signals that could instead be expressed as a `computed`.

**Write-back anti-pattern** — Calling `.set()` on a signal from inside an `effect` in order to keep it "in sync" with other signals, instead of expressing the relationship as a `computed`. Creates an edge invisible to the graph's own dependency tracking and produces UI that lags by a frame or microtask behind the source change.

**`linkedSignal({ source, computation, equal?, debugName? })`** — A writable signal that tracks a `source` signal and resets to the value produced by `computation` whenever `source` changes, while remaining independently writable (via `.set()`) in between resets. `equal?` customizes change comparison; `debugName?` is a diagnostic-only label.

**Dependency edge** — The link recorded between a reactive node (a `computed` or `effect`) and a signal it read during its most recent execution. Rebuilt fresh on every execution — reads inside untaken branches create no edge.

**`debounced()`** (v22) — A signal-graph-native helper for producing a value that updates only after its source has been stable for some interval, rather than on every write.

---

## Going deeper

- Read the official Angular signals documentation for the exact, current API surface of `signal`, `computed`, and `effect` — options objects and equality semantics are worth confirming against the live docs rather than memorizing from any single lesson, since they are exactly the kind of detail that shifts release to release.
- Read the `linkedSignal` documentation specifically for the difference between the simple `source`-plus-`computation` form and any richer form that also exposes the *previous* value to the computation function — that distinction matters once you need a reset that depends on both the new source and what the value used to be.
- Look up `debounced()` in the current API reference before using it in real code — it is new as of v22 and this lesson deliberately did not fabricate its call signature.

**Bridge to Lesson 4 (Dependency Injection and the Injector Tree):** Everything in this lesson lived inside a single component's reactive graph. The next lesson steps outward to how Angular actually gets instances of services *to* that component in the first place — `inject()`, the injector tree, and how DI decisions interact with the signals you just learned to build with.
