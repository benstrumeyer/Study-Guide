# nextTick and Node Microtask Interleaving

> Node has the same microtask machinery as the browser plus one extra ultra-priority queue — `process.nextTick` — that drains before promises, between every single callback.

**Tier:** 7/10 - nextTick & Node Microtask Interleaving | **Lesson handle:** `nexttick-and-node-microtasks`

## Intuition

By Rung 3 you know the browser rule: after every callback, before the loop touches anything else, it drains the microtask queue to empty. Promise reactions and `queueMicrotask` callbacks live there.

Node keeps that entire mechanism — and staples one more queue on top of it.

Recall the guide's kitchen: microtasks are the chef's sticky notes, cleared before he looks at the ticket rail again. `process.nextTick` is *a sticky note stapled on top of the sticky notes*. When the chef finishes any single action, he first peels off every stapled note — including new stapled notes he writes while peeling — and only then reads the ordinary sticky notes, and only then goes back to the rail (the libuv phases from Rung 6).

So Node has **two intra-phase queues**, drained in strict priority order between callbacks:

1. The **nextTick queue** — everything registered with `process.nextTick`.
2. The **microtask queue** — promise reactions, `queueMicrotask`, `await` continuations.

Both drain to empty, nextTick first, and the pair of them drains between *every* callback the event loop runs — not just between libuv phases. If a nextTick callback queues another nextTick, it runs in the same drain, before any promise callback gets a turn. That "jumps even the microtask queue" property is exactly why nextTick is both essential (Node's own APIs rely on it for correctness) and dangerous (it can starve literally everything else, which Rung 8 dissects in full).

The name, famously, is backwards. `process.nextTick` does **not** run on the next tick of the event loop — it runs *before* the loop is allowed to continue at all, immediately after the current operation. `setImmediate` (Rung 6's check-phase citizen) is the one that actually runs on a later loop turn. Node's own docs concede the names should arguably be swapped, but they're permanent for compatibility. Fix the names in your head once: **nextTick = "before anything else", setImmediate = "on a coming loop turn."**

## What's actually happening

### Where the queues live

Neither queue belongs to libuv. Rung 6's phase carousel — timers → pending → idle/prepare → poll → check → close — is C code inside libuv, and libuv knows nothing about promises or nextTick. Both queues live on the JavaScript side, maintained by Node's runtime layer:

- The **microtask queue** is V8's. Promise reactions, `queueMicrotask`, and `await` resumptions are enqueued by the engine itself, same as in the browser.
- The **nextTick queue** is Node's own, implemented in Node's internal JS (you can read it in `lib/internal/process/task_queues.js` in the Node source). V8 has no concept of nextTick.

Node wires them together at every point where control returns from a JS callback to the C++/libuv side. Each time a callback invoked by the event loop finishes, Node runs a drain routine that:

1. Runs every callback in the nextTick queue, in FIFO order, including ones added during the drain.
2. Asks V8 to perform a microtask checkpoint — drain the promise/microtask queue to empty, including microtasks added during the drain.
3. Interleaves correctly: if a microtask calls `process.nextTick`, the nextTick queue is checked again before the drain routine returns. The invariant on exit is: **both queues empty.** Only then does control return to libuv to continue the current phase or advance to the next one.

So the precise statement is not "nextTick runs before promises" as an absolute — it's "the nextTick queue drains before the microtask queue *at each checkpoint*, and checkpoints happen after every event-loop callback and after the main script." Once you're inside a drain, the two queues take turns per the interleaving rule above; nextTick always gets first refusal.

### The Node ≥ 11 change

This "between every callback" behavior is how modern Node works, and it matches browser semantics. It was not always so.

Before Node 11, Node drained the nextTick and microtask queues only **between phases** of the libuv loop (more precisely, after the C++/JS boundary crossing that processed a whole batch of callbacks), not between individual callbacks within a phase. Concretely: if two `setTimeout(fn, 0)` timers were both due, pre-11 Node ran *both* timer callbacks back-to-back and only then drained microtasks; the browser (and Node ≥ 11) runs timer 1, drains microtasks, runs timer 2, drains microtasks.

```js
setTimeout(() => {
  console.log('timeout 1');
  Promise.resolve().then(() => console.log('promise 1'));
});
setTimeout(() => {
  console.log('timeout 2');
  Promise.resolve().then(() => console.log('promise 2'));
});
```

- **Node ≥ 11 and every browser:** `timeout 1, promise 1, timeout 2, promise 2`
- **Node ≤ 10:** `timeout 1, timeout 2, promise 1, promise 2`

Node 11 (2018) aligned the semantics deliberately, so JavaScript ordering intuition transfers between browser and server. You will still find old blog posts and Stack Overflow answers describing the pre-11 behavior as current; date-check anything you read about Node ordering. Everything in this lesson describes modern Node.

### The drain, as a picture

```mermaid
flowchart TD
    A[Event-loop callback finishes\ntimer / poll / check / close] --> B{nextTick queue\nnon-empty?}
    B -- yes --> C[Run next nextTick callback\nnew nextTicks join same drain]
    C --> B
    B -- no --> D{Microtask queue\nnon-empty?}
    D -- yes --> E[Run next microtask\npromise reaction / queueMicrotask]
    E --> B
    D -- no --> F[Both queues empty:\nreturn control to libuv,\ncontinue or advance phase]
```

**Bold takeaway: after every callback, Node loops "drain all nextTicks, then take microtasks — re-checking nextTick each time — until both queues are empty" before libuv is allowed to move.**

Note the arrow from E back to B, not to D: a microtask that schedules a nextTick hands priority straight back to the nextTick queue. nextTick doesn't just go first once; it preempts at every step of the drain.

### One worked example, end to end

One thorough trace beats ten shallow ones. Predict the output, then walk it.

```js
const fs = require('fs');

console.log('1: script start');

setTimeout(() => {
  console.log('2: timeout');
  process.nextTick(() => console.log('3: nextTick inside timeout'));
  Promise.resolve().then(() => console.log('4: promise inside timeout'));
}, 0);

setImmediate(() => {
  console.log('5: immediate');
});

fs.readFile(__filename, () => {
  console.log('6: readFile callback');
  setImmediate(() => console.log('7: immediate after I/O'));
  setTimeout(() => console.log('8: timeout after I/O'), 0);
});

process.nextTick(() => {
  console.log('9: nextTick 1');
  process.nextTick(() => console.log('10: nextTick 2 (nested)'));
});

Promise.resolve().then(() => {
  console.log('11: promise 1');
  process.nextTick(() => console.log('12: nextTick from promise'));
});

console.log('13: script end');
```

Walk it with the Rung 4 method, extended with the nextTick rule:

**Beat 1 — synchronous script to completion.**
`1: script start`, then registrations (a timer, an immediate, a file read, a nextTick, a promise reaction), then `13: script end`. The main script counts as a "callback" for drain purposes — when it ends, the drain routine runs before libuv starts its first phase.

**Beat 2 — drain: nextTick queue first.**
- `9: nextTick 1` runs; it queues nextTick 2, which joins **this same drain**.
- `10: nextTick 2 (nested)` runs. nextTick queue empty.

**Beat 3 — same drain: microtasks.**
- `11: promise 1` runs; it calls `process.nextTick`, so the nextTick queue is non-empty again.
- Drain re-checks nextTick first: `12: nextTick from promise` runs — *before* any further microtask would, and before the loop proceeds. Both queues now empty.

**Beat 4 — libuv phases begin.** Timers phase: the 0ms timer is due. `2: timeout` runs. Callback finished → drain: nextTick first, so `3: nextTick inside timeout`, then microtasks: `4: promise inside timeout`.

**Beat 5 — poll and check.** The file read may or may not have completed this early; assume it hasn't yet (typical). Poll has nothing ready; there's a pending immediate, so poll doesn't block and the loop advances to check: `5: immediate`. Drain (empty).

**Beat 6 — later iteration, poll delivers the file.** `6: readFile callback` runs, registering an immediate and a timer. Drain (empty). Now the Rung 6 classic applies: we are *inside the poll phase*, so check comes before the next timers pass — `7: immediate after I/O` is **deterministically** before `8: timeout after I/O`.

Full output:

```
1, 13, 9, 10, 11, 12, 2, 3, 4, 5, 6, 7, 8
```

Two things deserve a highlight. First, line 12: a nextTick scheduled *from a microtask* still beat the loop's next move — the drain kept re-checking the nextTick queue. Second, lines 9–12 all ran before *any* timer, immediate, or I/O: the entire two-queue drain completes before libuv gets a single phase in.

```mermaid
sequenceDiagram
    participant S as Main script
    participant NT as nextTick queue
    participant MT as Microtask queue
    participant LU as libuv phases

    S->>S: log 1 ... log 13 (run to completion)
    Note over NT,MT: drain checkpoint (script done)
    NT->>NT: 9, then nested 10
    MT->>MT: 11 (queues a nextTick)
    NT->>NT: 12 — preempts remaining microtasks
    Note over LU: both queues empty → phases may run
    LU->>LU: timers: 2 → drain: 3 (NT), 4 (MT)
    LU->>LU: check: 5
    LU->>LU: poll: 6 → check: 7 → timers: 8
```

**Bold takeaway: the whole nextTick + microtask drain — including cross-queue preemption — completes between the main script and the first libuv phase, and again after every single callback.**

### Why nextTick exists at all

If nextTick is so dangerous, why did Node build it? Because Node's own APIs need a way to say *"call this after the current operation completes, but before anything else — including I/O — happens."* Two canonical uses:

**1. Emitting events after construction.** Consider a class that emits an event in its constructor:

```js
const EventEmitter = require('events');

class MyResource extends EventEmitter {
  constructor() {
    super();
    // WRONG: emitted synchronously — no listener can exist yet
    // this.emit('ready');

    // RIGHT: emit after the caller has had a chance to attach listeners
    process.nextTick(() => this.emit('ready'));
  }
}

const r = new MyResource();
r.on('ready', () => console.log('got ready')); // this now fires
```

Emitting synchronously inside the constructor is useless — the caller hasn't gotten the object back yet, so `r.on('ready', ...)` hasn't run. `process.nextTick` defers the emit to just after the current synchronous code (which includes the `.on()` call) finishes, but before any I/O or timer can interleave. The event is guaranteed to fire before anything else the loop does. Node's own streams and net modules use this pattern internally.

**2. Making APIs consistently asynchronous.** An API that calls its callback synchronously on one path and asynchronously on another is a footgun (Zalgo, in the community's coinage): callers can't reason about whether variables initialized after the call exist when the callback runs. Wrapping the synchronous path's callback in `process.nextTick` makes the API *always* asynchronous — while still guaranteeing it runs before any unrelated I/O sneaks in between. Node's docs explicitly recommend this for API design.

Could a promise microtask do these jobs? Almost — and in application code, it usually should (more below). But nextTick's stronger guarantee ("before even the microtasks that were already queued") matters for runtime internals: Node can guarantee, for example, that error events from an operation are processed before user promise callbacks scheduled earlier observe inconsistent state. For code *you* write, that extra priority is rarely load-bearing, and `queueMicrotask` is the modern default recommendation in Node's own docs for deferring work — it keeps you in standard, browser-portable territory.

### The footgun

Because the nextTick queue drains to empty *and* new entries join the current drain, a recursive nextTick never lets the drain finish:

```js
function spin() {
  process.nextTick(spin);
}
spin();
// Timers never fire. I/O callbacks never fire. setImmediate never fires.
// The process is alive but the event loop never advances.
```

This is strictly worse than a recursive microtask loop in the browser — there, at least, you're only starving one runtime's tasks and rendering; here you starve *all I/O*, meaning a server stops accepting connections, in-flight reads never complete, and timers never fire, while the process looks healthy. Recursive `setImmediate`, by contrast, is safe: each callback runs in the check phase of a *new* loop iteration, so poll and timers get their turn between iterations. That contrast — nextTick starves, setImmediate cooperates — is the seed of Rung 8's whole starvation taxonomy; here, just fix the mechanic: **nextTick and microtasks refill the queue the loop is currently draining; setImmediate refills a queue the loop won't revisit until the next trip around the carousel.**

### Mapping it onto the browser model

Here is the payoff of doing browsers first. The two runtimes share a skeleton:

| | Browser | Node |
|---|---|---|
| Outer loop | HTML event loop: pick one task, run it | libuv: phase carousel, drain each phase's queue |
| "Task"-grade work | setTimeout/DOM events/network tasks | timers, poll (I/O), check (setImmediate), close callbacks |
| Microtask queue | promise reactions, queueMicrotask, MutationObserver | promise reactions, queueMicrotask (same V8 machinery) |
| Extra ultra-priority queue | — (none) | `process.nextTick` |
| Drain point | after every callback / when stack empties | after every callback / when stack empties (Node ≥ 11) |
| Rendering pipeline | yes (rendering opportunities, rAF) | no such thing |

Same skeleton, two differences: Node bolts one extra queue in *front* of the microtask queue, and Node has no rendering pipeline to starve. Everything you learned in Rungs 3–4 about drain-to-empty, microtask-queues-microtask, and the three-beat ordering drum transfers verbatim — you just add "…and before the microtasks, drain the nextTicks" as beat 1.5.

> **Common misconception:** "`process.nextTick` runs on the next tick of the event loop, and `setImmediate` runs immediately." Both names lie, in opposite directions. `process.nextTick` runs *before the loop proceeds at all* — it doesn't even wait for the current phase to finish, let alone a next tick. `setImmediate` runs *not* immediately but in the check phase, a genuinely later stop on the carousel. If you remember one thing from this lesson's naming trap: nextTick is the most-immediate thing in Node, setImmediate is the "next tick" thing.

## The workflow (copy this)

When you need to solve a Node ordering puzzle — or decide which deferral primitive to use — run this checklist.

**A. Tracing order (extend the Rung 4 drum):**

1. Run the current script or callback synchronously to the bottom. Write down logs; write down what got *registered* (nextTick / promise / timer / immediate / I/O) without running any of it.
2. Drain the **nextTick queue** FIFO to empty. Anything a nextTick callback registers with nextTick joins this drain; anything else waits its turn.
3. Drain the **microtask queue** to empty — but after *each* microtask, re-check the nextTick queue and go back to step 2 if it's non-empty.
4. Only when both are empty, advance libuv: apply the Rung 6 phase rules (timers → poll → check → close; "after I/O, immediate beats timeout").
5. After *every* callback libuv runs, go back to step 2.

**B. Choosing a deferral primitive (decision rule):**

```mermaid
flowchart TD
    Q[I need to defer some work] --> P{Must it run before\nANY other queued work,\nincluding existing microtasks?}
    P -- yes, and I'm writing\nlibrary/runtime-ish code --> NT[process.nextTick\nuse sparingly, never recursively]
    P -- no --> M{Just needs to be async,\nafter current sync code?}
    M -- yes --> QM["queueMicrotask or\nPromise.resolve().then\nportable, browser-identical"]
    M -- no --> T{Should I/O and timers\nget a turn first?}
    T -- yes --> SI[setImmediate\nruns next check phase,\nloop keeps breathing]
    T -- needs a minimum delay --> ST[setTimeout]
```

**Bold takeaway: default to `queueMicrotask` for "just make it async", `setImmediate` for "yield the loop"; reach for `process.nextTick` only when the before-everything guarantee is the point.**

**C. Verify, don't trust.** For any nontrivial ordering, write a ten-line script with numbered `console.log`s and run it with the Node you actually deploy on. It costs thirty seconds and beats every blog post — including this one — because it tests *your* runtime.

## Produce the artifact

Build a **prediction-then-verification worksheet**: one runnable file, `nexttick-lab.js`, containing four numbered experiments. For each: write your predicted output as a comment *before* running, then run `node nexttick-lab.js` (comment experiments in/out one at a time) and reconcile every mismatch against the workflow above.

1. **Baseline priority:** one `setTimeout(0)`, one `setImmediate`, one `Promise.resolve().then`, one `process.nextTick`, one `queueMicrotask`, logs in registration order. Predict the full output. (Verifies: nextTick > microtasks > phases.)
2. **Cross-queue preemption:** a promise `.then` that calls `process.nextTick`, alongside a second `.then` registered earlier. Does the nextTick beat the second microtask? Predict, run, explain using the drain-loop diagram.
3. **Per-callback drain:** two due timers, each queueing a nextTick and a promise. Confirm the interleaved (Node ≥ 11 / browser-style) order, and write one sentence on what pre-11 Node would have printed instead.
4. **The ready-event pattern:** implement the `MyResource` EventEmitter example three ways — synchronous emit, nextTick emit, `setImmediate` emit — and attach a listener after construction plus a `fs.readFile` callback that logs. Observe which emits the listener catches and where the I/O lands relative to each.

Done when: all four predictions were written before running, every mismatch has a one-line explanation in a comment, and you can rerun the file and narrate the output cold.

## Pitfalls

- **Trusting the names.** nextTick is not "next tick"; setImmediate is not "immediate." Covered above; it bites everyone once. Let it bite you in the lab, not in production.
- **Recursive or high-volume `process.nextTick`.** Even non-recursive, a burst of thousands of nextTicks (e.g., one per item of a large array) blocks all I/O until the burst drains. Chunk with `setImmediate` instead.
- **Reading pre-Node-11 material as current.** The "microtasks only drain between phases" behavior is dead, but articles describing it are immortal. Check dates; when in doubt, run the code.
- **Using nextTick in application code out of habit.** It's non-portable (browsers don't have it), it out-prioritizes promise reactions you may not have thought about, and `queueMicrotask` almost always suffices. Node's docs themselves point new code at `queueMicrotask`.
- **Assuming promise handlers can't be preempted by "later" code.** A `.then` registered *first* can still observe effects of a nextTick registered *later* (from inside another microtask), because nextTick re-preempts mid-drain. If your invariant depends on strict registration order across the two queues, restructure so it doesn't.
- **Deferring with nextTick to "wait for I/O."** nextTick runs *before* the poll phase; it cannot see I/O that hasn't been delivered yet. If you want "after pending I/O has had a chance," that's `setImmediate`.

## Terms used

- **nextTick queue** — Node-specific FIFO queue drained to empty before the microtask queue at every checkpoint; fed by `process.nextTick`.
- **Microtask queue** — V8's queue of promise reactions, `await` continuations, and `queueMicrotask` callbacks; identical machinery to the browser's (Rung 3).
- **Checkpoint / drain** — the point after each callback (and after the main script) where Node empties both queues, nextTick-first with re-preemption, before returning control to libuv.
- **Phase** — one fixed stop on libuv's carousel: timers, pending, idle/prepare, poll, check, close (Rung 6).
- **`setImmediate`** — schedules a callback for the check phase; a *phase-grade* deferral that lets the loop breathe, unlike nextTick.
- **Zalgo (sync/async inconsistency)** — an API that sometimes calls back synchronously and sometimes asynchronously; fixed by deferring the sync path (classically with nextTick).
- **Starvation** — a queue refilling itself so the loop never reaches other queues; nextTick is Node's sharpest instance (Rung 8 goes deep).
- **EventEmitter** — Node's pub/sub base class; the emit-after-construction pattern is nextTick's canonical legitimate use.

## Going deeper

- Node.js docs: *"The Node.js Event Loop"* and *"Understanding process.nextTick"* guides (nodejs.org/en/learn) — the official statement of drain order and the design rationale, including the naming apology.
- Node.js API docs: `process.nextTick` and `queueMicrotask` sections — includes the "when to use which" guidance and the deprecation-in-spirit steer toward `queueMicrotask`.
- Node source: `lib/internal/process/task_queues.js` — the actual nextTick queue and its interlock with V8's microtask checkpoint; surprisingly readable.
- Jake Archibald, *"Tasks, microtasks, queues & schedules"* — the browser half of the mapping table; re-read it after this lesson and notice Node is that article plus one queue.
- libuv design overview (docs.libuv.org) — confirms what libuv does *not* know about: no promises, no nextTick; useful for cementing where the boundary sits.

## Check yourself

1. In what order do Node's two intra-phase queues drain, and exactly when do these drains happen relative to event-loop callbacks in modern Node?
2. A microtask calls `process.nextTick(fn)` while other microtasks are still queued. When does `fn` run relative to those remaining microtasks, and why?
3. Why does the emit-in-constructor pattern need `process.nextTick` rather than a synchronous emit? Would `setImmediate` also work, and what would differ?
4. Recursive `process.nextTick` freezes all I/O but recursive `setImmediate` doesn't. Explain the mechanical difference in one or two sentences.
5. What changed in Node 11 about microtask timing, and what output difference does it produce for two back-to-back due timers that each queue a promise reaction?

<details><summary>Answers</summary>

1. nextTick queue first (FIFO, to empty), then the microtask queue (to empty) — with the nextTick queue re-checked after every microtask. In Node ≥ 11 this drain runs after *every* callback the event loop executes and after the main script, not just between libuv phases.
2. `fn` runs *before* the remaining microtasks. At each step of the drain, the nextTick queue gets first refusal; a newly added nextTick preempts whatever is left in the microtask queue.
3. A synchronous emit fires before the caller has the object back, so no listener can be attached yet — the event is lost. `process.nextTick` defers the emit until the current synchronous code (including the caller's `.on(...)`) finishes, while still guaranteeing it fires before any I/O or timers. `setImmediate` would also let the listener attach, but the event would fire a whole loop-turn later, after pending I/O/poll work could interleave — a weaker ordering guarantee.
4. nextTick callbacks join the *currently draining* queue, so the drain never reaches empty and control never returns to libuv. setImmediate callbacks are scheduled for the check phase of the *next* loop iteration, so poll (I/O) and timers run between each recursion.
5. Node 11 moved the nextTick/microtask drain from "between phases (per batch)" to "after every individual callback," matching browsers. Two due timers each queueing a promise: modern Node prints `timeout1, promise1, timeout2, promise2`; Node ≤ 10 printed `timeout1, timeout2, promise1, promise2`.

</details>

## TL;DR

- Node = browser model + one extra queue: `process.nextTick` drains **before** the microtask queue, at every checkpoint.
- Checkpoints happen after every event-loop callback and after the main script (Node ≥ 11; before that, only between phases — distrust old articles).
- Both queues drain to empty, and nextTick re-preempts mid-drain: a nextTick queued *by a microtask* still beats the remaining microtasks.
- Neither queue is libuv's — microtasks are V8's, nextTick is Node's JS layer; libuv only sees the phase carousel.
- The names are backwards: nextTick = before everything; setImmediate = a later loop turn (check phase).
- Legitimate nextTick uses: emit-after-construction, making sync/async-inconsistent APIs uniformly async — mostly library/runtime territory.
- In application code, default to `queueMicrotask` ("just make it async") or `setImmediate` ("let the loop breathe"); reach for nextTick only when before-everything is the point.
- Recursive nextTick (or a huge nextTick burst) starves all I/O and timers while the process looks alive; recursive setImmediate is safe.
- Ordering drum, Node edition: sync to the bottom → drain nextTicks → drain microtasks (re-checking nextTicks) → one libuv step → repeat.
- When unsure, write a ten-line numbered-logs script and run it on your deploy version of Node.
