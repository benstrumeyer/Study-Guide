# Change Detection, Zoneless, and Rendering Performance

> Answer "what notified Angular that this component needs re-rendering?" in one sentence — zoneless by default, OnPush by default, `Default` renamed to `Eager`.

**Tier:** Advanced  ·  **Lesson handle:** Take a component that silently stops updating after an in-place array mutation, diagnose why nothing re-rendered using the notification checklist, fix it at the source, then wrap a slow subtree in `@defer` and confirm hydration behavior.

---

## Intuition

For a long time, Angular's pitch was: mutate anything, anywhere, and the screen will catch up. Under the hood, a library called Zone.js monkey-patched almost every async API in the browser — `setTimeout`, `addEventListener`, `Promise.then`, XHR callbacks — so that no matter how a value changed, Angular would find out *something happened* and re-check the whole component tree for differences. It worked like a smoke detector wired into every room of a house: any heat source anywhere, however tiny, and every alarm in the building goes off so someone can go check every room.

That worked, but it was expensive and mysterious. Every keystroke, every resolved promise, every animation frame triggered a full sweep of the entire component tree, comparing old values to new ones, even in components nowhere near the change. And because the mechanism was implicit, the honest question "why did my UI update just now?" often had no better answer than "because *some* zone-patched API fired somewhere."

Modern Angular replaces the smoke-detector-in-every-room model with something closer to a building with individually wired sensors: each component declares, through signals, template bindings, and events, exactly what it's watching. When one of those specific things changes, that component — and only the path down to it — gets marked for re-render. Nothing else in the building even wakes up.

This lesson is about learning to read that wiring. Once you know the short, closed list of things that can mark a component dirty, "my UI didn't update" stops being a mystery and becomes a checklist.

---

## What's actually happening

### The old world: Zone.js patches everything, checks everything

Historically, every Angular app included `zone.js` as a polyfill. It monkey-patched the browser's async primitives so that after literally any asynchronous callback ran — a click handler, a `setTimeout`, an HTTP response, a promise resolution — Angular's `NgZone` would emit an `onMicrotaskEmpty` / stability event, and Angular would respond by running change detection across the **entire component tree**, top to bottom, comparing every bound expression to its previous value. This is why old Angular tutorials never had to explain "how does the screen know to update" — Zone.js made *everything* trigger *everything*, so it always looked like it just worked, at the cost of doing far more comparison work than any single change actually needed and being nearly impossible to reason about precisely.

### The current world: zoneless is the default, no polyfill included

As of Angular 21, **zoneless change detection is the default**, and `zone.js` is **no longer included in a new project's polyfills at all**. There is nothing patching global async APIs. Angular instead relies on an explicit scheduler that is notified directly by specific, known signals: a signal read in a template changed, an `async` pipe received a new emission, a bound host or template event fired, or code called `markForCheck()` directly. Zoneless became stable back in v20.2, but on v20 itself you still had to opt in explicitly by calling `provideZonelessChangeDetection()` in your bootstrap providers. From v21 onward you don't call anything to get zoneless — it's simply what you get. The provider that still exists, `provideZoneChangeDetection()`, is now the **opt-back-in escape hatch**: you'd reach for it only if you have code that genuinely depends on Zone.js's ambient patching (some older third-party libraries assume it), not as something a new app configures by default.

The practical shift: instead of Angular casting a wide net after every possible async event, it responds to a short, closed list of specific triggers, scoped to specific components. That is a categorically different debugging model — and a categorically better performance one, because there's no tree-wide sweep happening dozens of times a second for changes that touch three components.

### OnPush is the default; `Default` doesn't exist under that name anymore

The old `ChangeDetectionStrategy` had two members: `Default` (check this component on every global change-detection pass, unconditionally) and `OnPush` (only check this component when one of its `@Input()` references changes identity, an event originates inside it, or something explicitly marks it dirty). Historically you had to opt into the fast one by hand:

```ts
// The old, explicit way — you had to remember to write this
@Component({
  selector: 'app-widget',
  changeDetection: ChangeDetectionStrategy.OnPush,
  // ...
})
```

In Angular 22, **`OnPush` is the default strategy for every component.** You do not write `changeDetection: ChangeDetectionStrategy.OnPush` — it's implied, and `ng generate component` produces components with no `changeDetection` line at all because the default already gives you OnPush behavior. If you want the old always-check-everything behavior for a specific component, you now write it out, and the enum member for it has a new name: `ChangeDetectionStrategy.Default` has been **renamed to `ChangeDetectionStrategy.Eager`**, with `Default` itself marked deprecated. So the honest current statement is: the default strategy is OnPush, and the non-default strategy you can still opt into is called `Eager`, not `Default`. Any material that calls `Default` the current default, or that shows you writing `OnPush` by hand as if it were a best practice you must remember, is describing an older version of the framework.

Zoneless and OnPush-by-default reinforce each other. Zoneless removes the ambient "check everything, often" mechanism; OnPush-by-default removes the fallback of a component being re-checked just because *some* unrelated part of the tree changed. Together they mean a component is re-rendered *only* because something it is explicitly watching told it to.

### The short, closed list of things that mark a component dirty

This is the list worth memorizing, because it is the entire debugging surface for "why didn't my UI update":

1. **A signal read in the template changed.** If a component's template reads `count()` and the signal `count` was updated via `.set()` or `.update()`, the component is marked dirty.
2. **An `async` pipe received a new emission.** `{{ data$ | async }}` subscribes on your behalf and marks the component dirty on every new value from the observable.
3. **A bound event fired inside the component (or one of its children).** Click handlers, form input events, any `(event)="handler()"` binding — Angular knows a user interaction happened at that point in the tree and schedules a check there.
4. **Something called `markForCheck()` explicitly.** This is the manual escape hatch for cases outside the first three — for example, a third-party callback that isn't itself signal- or observable-based.

That's the whole list. Nothing else marks a component dirty. Not "an object somewhere changed." Not "a property on an object got reassigned." Not "time passed." If none of those four things happened, the component's view will not be re-checked, no matter how correct the new data in memory is.

### The trap: mutating in place touches none of them

Here is the failure mode this lesson exists to prevent. Say a component holds a signal over an array:

```ts
items = signal<Item[]>([{ id: 1, done: false }]);
```

And somewhere, code does this:

```ts
// Looks like it should work. It does not notify anything.
items()[0].done = true;
```

Walk that against the checklist. Did the `items` signal get a new value via `.set()` or `.update()`? No — its reference never changed; you reached *through* the signal's current value and mutated the object it points to. Did an `async` pipe emit? No observable is involved. Did a bound event fire in a way Angular can trace to this state? No — perhaps the mutation happened deep inside a callback, or during idle processing, disconnected from any template event. Was `markForCheck()` called? No.

Every box on the checklist is empty. The `Item` object genuinely changed in memory — `done` really is `true` now — but Angular has no way of knowing, because nothing on its short list of triggers fired. The screen keeps showing the old, "clean" render, and it will keep showing it indefinitely, because there is no polling, no automatic diffing of arbitrary object graphs. This is the "stale" trap: state and screen have quietly diverged, and nothing will reconcile them on its own.

The instinctive fix — sprinkling `detectChanges()` or `markForCheck()` calls near wherever the bug happened to surface — treats the symptom, not the cause, and tends to metastasize: every future mutation in that area needs its own manual nudge, and the codebase slowly fills with defensive re-render calls that mask the real problem (state is being mutated instead of replaced). The correct fix is at the *source of the mutation*: replace the array (and, if needed, the object inside it) rather than mutating in place, so the signal's `.set()`/`.update()` call itself produces the notification:

```ts
// Correct: produces a new reference, which the signal update flow reports
items.update(current =>
  current.map(item => item.id === 1 ? { ...item, done: true } : item)
);
```

Now the signal genuinely changed value (a new array, a new object inside it), the template that reads `items()` is on the dirty list through trigger #1, and the fix lives exactly once, at the point where the data actually changes — not scattered as `detectChanges()` calls wherever the staleness happened to be noticed.

### Migrating an existing app off Zone.js

If you're bringing an app from the zoned world into zoneless, the mechanical steps are:

- **Remove `zone.js` from `polyfills` in `angular.json`**, and uninstall the `zone.js` package from your dependencies, so nothing is patching global async APIs anymore.
- **Replace reliance on `NgZone.onStable`** (a common pattern for "run this after Angular has finished settling," often used around third-party DOM libraries or measuring layout) **with `afterNextRender()` or `afterEveryRender()`**, which are the signal-era equivalents: callbacks that run after Angular has rendered, without needing a Zone-based stability signal to hook into.
- **Run the shipped `onpush_zoneless_migration` schematic**, which analyzes your existing code and produces a migration plan — it is the one schematic name worth knowing by exact name here, since inventing others would be guessing.

The underlying theme is the same as the mutation trap above: anywhere your code was implicitly relying on Zone.js patching *some* async API to trigger a stray change-detection pass, you now need an explicit trigger — a signal update, an async pipe, an event, or a direct render-lifecycle hook.

### `@defer`: deferring both the code and the render

`@defer` is a template block that splits part of a template into a separate, lazily-loaded chunk — the component code inside it isn't even downloaded until its trigger condition is met, and it doesn't render until then either. Instead of manually wiring up a lazy-loaded child component and a loading flag, you write:

```html
@defer (on viewport) {
  <heavy-analytics-widget />
} @placeholder {
  <div class="widget-placeholder">Loading…</div>
} @loading (minimum 200ms) {
  <spinner />
}
```

The trigger inside the parentheses controls *when* the deferred content starts loading and rendering. Common triggers include things like the block entering the viewport, the user hovering or interacting near it, the browser reaching an idle moment, or a timer. Angular 22 adds an **optional timeout argument to the idle trigger**, written as `@defer (on idle(ms))` — letting you say "load this when the browser is idle, but no later than this many milliseconds regardless," rather than leaving idle-triggered content to wait indefinitely for a truly idle moment that might not come soon on a busy page.

`@defer` matters directly to this lesson's subject because it's a second axis of "what causes work to happen": zoneless and OnPush control *whether* an already-loaded component re-renders when data changes; `@defer` controls *whether and when a component's code and initial render happen at all*. Both are about doing only the work that's actually needed, at the moment it's actually needed.

### Hydration: incremental by default

For server-rendered apps, hydration is the process of the client taking over server-rendered HTML rather than throwing it away and re-rendering everything from scratch — which used to cause a visible flash and duplicated work. In Angular 22, **`provideClientHydration()` enables incremental hydration by default**, meaning the client can hydrate parts of the page (in particular, content inside `@defer` blocks) progressively rather than all at once, further aligning with the theme of this lesson: do the minimum necessary work, exactly where and when it's needed, driven by explicit triggers rather than a blanket sweep.

---

## The workflow (copy this)

When a screen doesn't reflect state you know is correct in memory, work this checklist in order rather than guessing:

1. **Confirm the state actually changed.** Log or inspect the signal, observable, or plain value at the point of mutation. If the underlying data itself is wrong, this isn't a change-detection bug at all — fix the data first.
2. **Ask: did a signal read in this component's template change reference/value?** If the component reads `count()` and you called `count.set(...)` or `count.update(...)`, this box is checked. If you instead mutated something *inside* the value a signal already held — pushed to an array, reassigned a property on an object — this box is **not** checked, even though the data changed.
3. **Ask: did an `async` pipe in this template receive a new emission?** If the data flows through an `Observable` bound with `| async`, confirm the observable actually emitted (not just that some upstream source object changed) and that the subscription is still alive.
4. **Ask: did a bound event fire inside this component or a descendant?** Angular can trace a click, input, or other bound `(event)` back to the component tree automatically. A callback that fires from *outside* Angular's binding system — a raw DOM listener added manually, a third-party library's callback, a `setTimeout` with no signal/async-pipe/event involved — will not trip this trigger on its own.
5. **Ask: was `markForCheck()` called anywhere on the path?** This is the deliberate manual override for cases outside the first three triggers.
6. **If none of the four are true, that's the bug — and the fix belongs at the mutation site, not as a `detectChanges()` patch near the symptom.** Change the mutation to go through a signal update (`.set()`/`.update()` with a new value), route the data through an observable/async pipe properly, or call `markForCheck()` deliberately and *once*, at the point where the framework genuinely has no other way to know — not scattered wherever the staleness happened to surface.

---

## Produce the artifact

Reproduce the trap and its fix in a small, runnable slice, and diagnose it using the workflow above rather than by guessing:

1. Create a component whose template reads a signal holding an array of objects (e.g., a todo list rendering `done` state per item).
2. Add a button whose handler mutates an item **in place** (`items()[0].done = true`) without calling `.set()` or `.update()`. Confirm — by actually clicking it — that the screen does not update, even though logging `items()` shows the change took effect in memory.
3. Walk the workflow checklist against this exact case and write down, for each of the four triggers, why it did or didn't fire.
4. Fix it by rewriting the handler to produce a new array/object through `.update()`, and confirm the screen now updates on click with no other change.
5. Wrap an unrelated, deliberately slow child component in `@defer (on viewport)` with a `@placeholder`, and confirm in the browser's network/dev tools that its code doesn't load until it scrolls into view.

---

## Pitfalls

- **Assuming "the data changed, therefore the screen will update."** Angular only reacts to the four specific triggers, never to the fact of a value being different in memory. This is the single most common source of "randomly stale UI" bugs in signal-based and OnPush code.
- **Patching staleness with scattered `detectChanges()` calls.** Each one masks a mutation that should have gone through a signal update instead, and the pattern tends to spread as more places hit the same symptom. Fix the mutation at its source.
- **Calling `Default` the current default strategy.** In Angular 22, `Default` is the deprecated name for what is now `Eager`, and it is not the default — `OnPush` is. Writing `changeDetection: ChangeDetectionStrategy.OnPush` explicitly in new v22 code isn't wrong, just redundant, since it's already the default.
- **Believing `zone.js` is required to make Angular work.** It is no longer included by default from v21 onward. Code or examples that assume its ambient patching (for instance, relying on a raw `setTimeout` to eventually trigger a re-render with no signal, async pipe, or event involved) will not behave the same way in a zoneless app.
- **Treating `@defer`'s triggers as a change-detection mechanism.** `@defer` governs whether and when a chunk of template loads and renders at all — it is orthogonal to whether an already-rendered component re-renders when its data changes.
- **Forgetting that `provideZoneChangeDetection()` is now the exception, not the norm.** Reaching for it should be a deliberate compatibility decision (a library that needs Zone.js's ambient patching), not a default habit carried over from older projects.

---

## Terms used

- **Zone.js** — the library that historically monkey-patched browser async APIs (`setTimeout`, promises, event listeners, XHR) so Angular could detect that *some* asynchronous work happened, anywhere, and respond by running change detection across the whole component tree. No longer included by default from Angular 21 onward.
- **Zoneless change detection** — Angular's current default mode, in which there is no ambient patching of async APIs; a dedicated scheduler is notified directly by specific triggers (signal reads, async pipe emissions, bound events, `markForCheck()`) rather than inferring that something might have changed.
- **`provideZonelessChangeDetection()`** — the provider used on Angular v20 to opt into zoneless behavior before it became the default; not needed from v21 onward since it already is the default.
- **`provideZoneChangeDetection()`** — the provider that opts an app *back into* Zone.js-based change detection, for cases (typically compatibility with libraries that assume Zone.js's ambient patching) where the default zoneless behavior isn't wanted.
- **`ChangeDetectionStrategy.OnPush`** — the change detection strategy that only re-checks a component when one of the specific dirty-marking triggers applies to it; the default strategy in Angular 22, no longer written by hand.
- **`ChangeDetectionStrategy.Eager`** — the renamed successor to what used to be called `Default`: the strategy that checks a component unconditionally on every change-detection pass, not just when a specific trigger applies. `Default` itself is deprecated as a name.
- **`markForCheck()`** — the manual call that marks a component (and its ancestors, so the check can reach it) dirty, for cases where none of the automatic triggers (signal read, async pipe emission, bound event) apply on their own.
- **`afterNextRender()` / `afterEveryRender()`** — render-lifecycle hooks used to run code after Angular has rendered, serving the role that `NgZone.onStable` served in the zoned world, without depending on Zone.js.
- **`onpush_zoneless_migration`** — the schematic Angular ships to analyze an existing codebase and produce a plan for migrating it to zoneless, OnPush-default patterns.
- **`@defer`** — a template block that lazily loads the code for, and defers the render of, the content inside it until a specified trigger condition is met (e.g., viewport entry, idle time, a timer).
- **Incremental hydration** — the server-rendered-to-client-interactive handoff process happening progressively, part by part (in particular for `@defer`-gated content), rather than all at once across the whole page; enabled by default via `provideClientHydration()` in Angular 22.

---

## Going deeper

```mermaid
stateDiagram-v2
    [*] --> Clean
    Clean --> Dirty: "signal read in template changed"
    Clean --> Dirty: "async pipe emitted"
    Clean --> Dirty: "bound event fired"
    Clean --> Dirty: "markForCheck() called"
    Dirty --> Rendering: "scheduler runs change detection"
    Rendering --> Clean: "view updated to match state"
    Clean --> Stale: "in-place mutation<br/>(no trigger fired)"
    Stale --> Stale: "more mutations,<br/>still no trigger"
    Stale --> Dirty: "fix applied:<br/>mutation replaced with<br/>signal .set()/.update()"

    note right of Stale
        State and screen have
        diverged. Memory is
        correct; the DOM is not.
        Nothing here resolves
        on its own.
    end note
```

The "stale" state is the trap this lesson centers on: it's reachable from "clean," it looks identical to "clean" from the outside (nothing crashes, no warning appears), and the only way out is a real trigger firing — not the passage of time, not another unrelated re-render elsewhere in the tree.

```mermaid
flowchart TD
    A["UI didn't update.<br/>Where's the break?"] --> B{"Did a signal read<br/>in the template change<br/>(new value via .set()/.update())?"}
    B -->|"Yes"| Z["That's not the bug —<br/>look elsewhere in the render path"]
    B -->|"No"| C{"Did an async pipe<br/>in the template receive<br/>a new emission?"}
    C -->|"Yes"| Z
    C -->|"No"| D{"Did a bound event fire<br/>inside this component<br/>or a descendant?"}
    D -->|"Yes"| Z
    D -->|"No"| E{"Was markForCheck()<br/>called on the path?"}
    E -->|"Yes"| Z
    E -->|"No"| F["Found it: no trigger fired.<br/>Likely an in-place mutation<br/>(pushed to array, reassigned<br/>a property) that never<br/>touched the signal itself"]
    F --> G["Fix at the source:<br/>replace the value via<br/>.set()/.update(), not<br/>detectChanges() near the symptom"]
```

```mermaid
sequenceDiagram
    participant User
    participant DOM as "Bound DOM event"
    participant Signal as "Signal (count)"
    participant Scheduler as "Change detection scheduler"
    participant Comp as "Component view"
    participant Render as "afterNextRender callback"

    User->>DOM: "click"
    DOM->>Signal: "count.update(n => n + 1)"
    Signal->>Scheduler: "notify, dependent view is dirty"
    Scheduler->>Comp: "check only this dirty component<br/>(not the whole tree)"
    Comp->>Comp: "re-evaluate template bindings<br/>that read count()"
    Comp->>Render: "render committed"
    Render-->>User: "screen reflects new count"
```

Notice what's absent from that sequence: no global tree walk, no Zone.js patch intercepting the click handler to infer that "something async happened somewhere." The click bound the event; the event updated the signal; the signal notified the scheduler; the scheduler checked exactly the component that reads that signal. That's the entire chain, and it's the same chain — signal read, async pipe, bound event, or `markForCheck()` — no matter how large or small the app gets.

Related: [[L03-signals-reactivity-shift]] covers how signals themselves work as the reactive primitive feeding trigger #1 here; [[L01-standalone-components-and-templates]] covers the `@defer`/`@if`/`@for` template block syntax this lesson assumes; [[L10-architecture-testing-migration-judgment]] covers the broader judgment call of when and how to migrate an existing app's change-detection model.
