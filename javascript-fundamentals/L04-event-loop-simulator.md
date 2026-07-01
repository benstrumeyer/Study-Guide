# Event-loop simulator

> How JavaScript — a single-threaded language — runs timers, promises, and your code without ever doing two things at once, and why that produces output orders that surprise almost everyone.

## Intuition

Picture a chef working alone at a pass (the **call stack** — the one thing actually executing). Orders pile up on two trays. The **microtask tray** holds little follow-ups from the dish just finished — "plate the garnish" — the kind of thing born from a `Promise` resolving. The **macrotask tray** holds whole new order tickets dropped off by the kitchen's timers and the outside world — `setTimeout`, a click, network data.

The chef follows one unbreakable rule: **never pick up a new order ticket while any follow-up remains on the microtask tray.** Finish every follow-up first, *then* take exactly one new ticket, *then* drain follow-ups again. That single rule is the entire event loop.

## What's actually happening

JavaScript runs on one thread with one **call stack**. Synchronous code runs to completion on that stack — nothing else can interleave. Asynchronous work is handed off (to Web APIs / the runtime) and its callbacks are queued, not run immediately.

There are two queues with different priority:

- **Microtask queue** — `Promise.then/catch/finally`, `queueMicrotask`, `await` continuations. After the stack empties, the loop drains the microtask queue **completely**, including any microtasks those microtasks schedule.
- **Macrotask (task) queue** — `setTimeout`/`setInterval`, I/O, UI events, `MessageChannel`. The loop takes **one** macrotask per iteration.

The cycle: run sync code → stack empties → **drain all microtasks** → take **one** macrotask → drain all microtasks again → … `setTimeout(fn, 0)` does not mean "run now"; it means "queue `fn` as a macrotask," which always sits behind every pending microtask.

## Walkthrough

The PoC steps through one canonical program as a sequence of exact snapshots — call stack, microtask queue, macrotask queue, and console output — so you watch each transition rather than guess it.

```js
console.log('A');                        // sync
setTimeout(() => console.log('D'), 0);   // macrotask
Promise.resolve().then(() => log('C'));  // microtask
console.log('B');                        // sync
```

Snapshot by snapshot:

1. **`main()` pushed** onto the stack and begins.
2. **`log('A')`** runs synchronously → output: **A**. The stack is the only place execution happens, so this is immediate.
3. **`setTimeout(…, 0)`** hands its callback to the timer subsystem. Even at `0ms` the callback is *queued as a macrotask* — it cannot jump the line.
4. **`Promise.resolve().then(…)`** queues its callback as a *microtask*.
5. **`log('B')`** runs synchronously → output: **B**.
6. **`main()` returns** — the stack is now empty. Only now may the event loop act.
7. **Microtasks drain first, and fully** → the `then` callback runs → output: **C**.
8. **Now one macrotask** is taken → the `setTimeout` callback runs → output: **D**.
9. Stack empty, both queues empty. Final output: **A · B · C · D**.

The surprise this kills: people expect `A B D C` because the `setTimeout` was written *before* the promise. The PoC makes the real reason visible — the promise callback is a microtask and microtasks always beat the next macrotask, regardless of source order.

The "Step" button advances one snapshot so you can predict the next state; "Play" auto-advances; the queue columns animate items in and out so you see the stack drain trigger the microtask drain, which only then yields to a macrotask.

## Tools

- **React (state)** — drives the snapshot stepper; modeling the loop explicitly (vs running real timers) is what lets you freeze and inspect each transition.
- **`queueMicrotask` / `Promise` / `setTimeout`** — the actual scheduling primitives the lesson models; reach for them when you need to defer work to "after the current stack" (microtask) vs "a future task" (macrotask).
- **Chrome DevTools → Performance panel** — record a profile to *see* real tasks vs microtasks on the main thread; use it when something feels janky and you suspect the loop is blocked.
- **DevTools → Performance Monitor** — live "JS heap / DOM nodes / layouts per sec"; use it to catch a microtask flood starving rendering.
- **`console.trace()` / breakpoints in Sources** — step a real async program and watch the call stack unwind into queued callbacks; use when output order surprises you.
- **Node `--inspect` / `perf_hooks`** — same loop, server side: measure timer/microtask timing when diagnosing event-loop lag.

The same priority governs real frameworks: a state update flushed in a microtask lands before a `setTimeout`, and a loop that floods `queueMicrotask` can starve rendering and input — both predictable once you can see the two queues.
