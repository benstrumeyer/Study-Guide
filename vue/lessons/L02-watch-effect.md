# Watch vs watchEffect

> Vue gives you three ways to react to change — `watch`, `watchEffect`, and lifecycle hooks — and knowing which to reach for (and why they fire at different times) is the difference between code that makes sense and code that fights you.

## Intuition

Think of a household thermostat. `watch` is a thermostat you program explicitly: "when temperature changes, run the heat". You know exactly which sensor it watches, you see the old value and the new value, and it does nothing until a change actually happens.

`watchEffect` is a smart assistant who reads over your shoulder: you give it a job description ("keep the room comfortable"), it figures out which sensors it needs to read to do that job, and it runs the job *immediately* on day one and again whenever any of those sensors change.

Lifecycle hooks (`onMounted`, `onUpdated`, `onUnmounted`) are the building's shift schedule — they fire at specific moments in the component's life regardless of data.

## What's actually happening

All three are scheduled through **Vue's reactive scheduler** — a microtask queue that batches updates so a burst of synchronous writes causes only one re-render.

**`watch(source, callback, options?)`**

- *Lazy by default*: the callback does not run when the component first sets up; it only fires when `source` actually changes.
- *Explicit source*: you declare what to watch — a `ref`, a getter, a `reactive` object, or an array of those. Vue sets up a dependency edge from that source to your callback.
- *Old + new value*: the callback receives `(newVal, oldVal)`, making it the right choice for "compare before and after" logic like diffing, animations, or sending API calls.
- `{ immediate: true }` overrides laziness and fires once on setup with `oldVal = undefined`.
- `{ deep: true }` recursively tracks nested properties of an object (expensive — prefer targeting a specific getter instead).

**`watchEffect(fn)`**

- *Eager*: runs immediately on setup — the first run is how Vue discovers which reactive values `fn` reads (by intercepting the proxy reads during execution). This means you never list sources manually.
- *Auto-tracks*: every reactive read inside `fn` is a dependency. Add a new `ref` read inside the function and it gets tracked automatically, no wiring needed.
- *No old value*: your callback gets no arguments. Use `watch` if you need to compare before and after.
- Returns a `stop()` function you can call to cancel the effect manually.

**`reactive` vs `ref`**

- `ref(value)` wraps a *single* value; you access it via `.value`. It can hold anything.
- `reactive(object)` wraps a *plain object* recursively; properties are accessed directly, no `.value`. It cannot wrap primitives, and you must not destructure it (destructuring breaks the proxy).
- Both participate in the same track/trigger system. Pick `ref` for scalars and values you'll pass around; pick `reactive` for an object whose shape you want to address directly.

**Lifecycle hooks** run in the same microtask queue slot, but at pre-determined moments: `onMounted` fires after the first real DOM commit, `onUpdated` fires after every subsequent DOM patch, `onUnmounted` fires just before teardown. They pair with `watchEffect` and `watch` cleanly — cancel subscriptions and release resources in `onUnmounted`.

## Walkthrough

The demo has two columns: controls on the left, an event log on the right.

**State**

Three pieces of reactive state are set up:
- `count` — a `ref<number>`. Increment/decrement with the buttons.
- `text` — a `ref<string>`. Type in the input box.
- `box` — a `reactive({ x, y })` object. Mutate with the x++ / y++ buttons.

**Watchers (the interesting part)**

```
watch(count, (newVal, oldVal) => { … })
```
This fires only when `count` changes. Watch it carefully: incrementing `text` does *not* trigger this watcher. The log entry always shows `oldVal → newVal`.

```
watchEffect(() => {
  push(…, `count=${count.value} text="${text.value}"`)
})
```
Because this function *reads* both `count.value` and `text.value`, Vue tracks both. Change either one and the watchEffect runs. It also fires immediately on setup — you'll see the first log entry before you've clicked anything.

**Immediate toggle**

Enable "immediate" and click "Restart watchers" to see `watch` behave like `watchEffect` on initialization — the callback fires once right away with `oldVal = undefined`. Disable it and restart to return to lazy behavior. This is the most common footgun: developers expect `watch` to run on mount and forget to pass `{ immediate: true }`.

**Lifecycle hook entries**

`onMounted` fires once when the component first mounts — you'll see it at the top of the log. Every state change that causes a re-render fires `onUpdated` — it appears after each button click, demonstrating that lifecycle hooks and watchers share the same scheduler.

**`reactive` vs `ref` in practice**

Clicking x++ or y++ mutates `box.x` / `box.y` directly on the reactive object. If `watchEffect` read `box.x` it would track it — but in this demo it doesn't, so the log stays quiet. That's intentional: it shows that `reactive` properties are only tracked if actually read during the effect.

**Cleanup**

`onUnmounted` calls `stopWatch()` and `stopEffect()`. If you navigate away from the PoC, Vue tears down the component and the watchers are properly cancelled — no memory leaks, no phantom callbacks firing after the DOM is gone.

## Tools

- **`watch(source, cb, options)`** — explicit, lazy, gives old+new; use when you need to compare values or delay running until after first render; the `{ immediate, deep, once }` options are all here.
- **`watchEffect(fn)`** — auto-tracks, eager; use when you want something to "just stay in sync" without listing sources; returns a `stop` fn for manual cleanup.
- **`ref(value)`** — single-value reactive wrapper; access via `.value`; the default choice for state.
- **`reactive(object)`** — deep reactive object; properties accessed directly; don't destructure (breaks proxy tracking).
- **`onMounted / onUpdated / onUnmounted`** — lifecycle hooks that share the Vue scheduler; cancel watchers and subscriptions in `onUnmounted`.
- **Vue DevTools (browser extension)** — open the Components panel, select this component, and watch the `count`, `text`, `box` reactive values update live; the Timeline tab shows exactly when watchers and renders were triggered and in what order.
- **`console.log` inside watchEffect** — the simplest way to confirm which reactive values a `watchEffect` is actually tracking during development; if you log an unexpected value, it's because the function read it.
- **Vite HMR** — hot-module replacement restarts the component on save; watchers are torn down and re-created, which is why `onUnmounted` cleanup matters even in development.
