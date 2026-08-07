# The Ordering Algorithm
> A repeatable paper-and-pencil method that solves any task/microtask ordering puzzle — including `await`, chained `.then`, and already-settled promises — without guessing.

**Tier:** 4/10 - The Ordering Algorithm | **Lesson handle:** `the-ordering-algorithm`

## Intuition

You already have the three ingredients from the rungs below: one thread that runs each job to completion (Rung 1), a task queue that timers and events feed (Rung 2), and a microtask queue that drains to empty before the loop moves on (Rung 3). This rung is where the ingredients become a *recipe* — a fixed, mechanical procedure that produces the output order of any snippet, every time.

The handle: **every ordering puzzle is the same three-beat drum — sync to the bottom, drain the microtasks, take one task — repeat.**

Why does this deserve its own rung? Because knowing the pieces is not the same as being able to execute them under pressure. Ordering puzzles are a staple of interviews and — far more importantly — of real debugging sessions ("why did my state update land *after* the fetch handler read it?"). People who "kind of know" the model still get these wrong, and they get them wrong in predictable places:

1. **`await` looks like magic.** It isn't. It desugars into promise reactions with exact, spec-defined placement. Once you know what `await` compiles down to, an async function is just another promise chain you can trace.
2. **Already-settled promises feel like they should run "immediately."** They never do. Settled or not, attaching a reaction *always* queues a microtask. The promise's state affects *when the microtask gets queued*, never *whether the queue is bypassed*.
3. **Chained `.then` calls look like one unit.** They aren't. Each link in the chain is its own microtask, and the links interleave with other chains link-by-link, like two zippers meshing.
4. **`new Promise(executor)` looks async.** The executor runs synchronously, right now, on the current stack. Only the *reactions* are deferred.

If you internalize those four facts plus the three-beat drum, there is no JavaScript ordering puzzle you cannot solve on paper. That's a strong claim, and this lesson earns it by giving you a bookkeeping method — three columns and a program counter — that you execute like a CPU executes instructions. No intuition required at solve time; the intuition is baked into the method.

One scoping note: this rung is browser-flavored and rendering-free. Node's phase carousel (Rung 6), `process.nextTick` (Rung 7), and where rendering slots in (Rung 5) each add refinements — but they add queues and stops, they never change the drum pattern. Master the pattern here and the later rungs are configuration, not re-learning.

## What's actually happening

### The recipe, precisely

Here is the event loop's inner algorithm at the resolution this rung needs — a simplification of the WHATWG HTML spec's "event loop processing model," with rendering deliberately omitted until Rung 5:

1. **Take one task** from the task queue. (The initial script execution is itself a task.)
2. **Run it to completion.** Nothing interrupts it. Synchronous code runs to the bottom; anything it schedules just gets queued.
3. **Perform a microtask checkpoint:** drain the microtask queue to empty. Microtasks queued *during* the drain also run in this same drain (Rung 3's drain-to-empty rule).
4. Go to 1.

```mermaid
flowchart TD
    A[Take ONE task from the task queue] --> B[Run it to completion - synchronous code to the bottom]
    B --> C{Microtask queue empty?}
    C -- No --> D[Run oldest microtask to completion]
    D --> C
    C -- Yes --> E{Any tasks waiting?}
    E -- Yes --> A
    E -- No --> F[Sleep until a task arrives]
    F --> A
```

**The loop's whole life: one task, then drain every microtask (including newly-spawned ones), then — and only then — the next task.**

Two consequences that fall straight out of this recipe:

- **Microtasks queued during a task run before the *next* task, no matter how long ago that next task was queued.** A `setTimeout(fn, 0)` queued a full second ago still waits for every microtask spawned by the currently-running task.
- **A microtask can delay tasks indefinitely** by queueing more microtasks (that's the starvation story of Rung 8), but a task can never jump the microtask drain.

### Fact 1: what `await` desugars to

`async`/`await` is syntax over promises. When an async function hits `await expr`:

1. `expr` is evaluated **synchronously**, right now. If `expr` is a function call, that whole call runs on the current stack before anything pauses.
2. The awaited value is wrapped as if by `Promise.resolve(value)` — a plain value becomes an already-resolved promise; a promise (technically, any thenable) is adopted.
3. The async function **suspends**, and the rest of the function body — everything after the `await` — is attached as a reaction to that promise, exactly as if you'd written it inside a `.then(...)` callback.
4. Control **returns synchronously to the caller** of the async function. This is the step people forget: the caller's code after the call site keeps running immediately.
5. When the awaited promise settles, the continuation is queued as a **microtask**. When that microtask runs, the function resumes where it left off.

So this:

```js
async function f() {
  console.log('A');
  await g();
  console.log('B');
}
```

behaves like this:

```js
function f() {
  console.log('A');
  return Promise.resolve(g()).then(() => {
    console.log('B');
  });
}
```

Key corollary: **`await somePlainValue` still yields.** `await 42` suspends the function and queues the continuation as a microtask, even though 42 was never pending anything. `await` is a scheduling point, not just an unwrapping operator. (In modern engines, per the ECMAScript spec's streamlined await semantics, awaiting an already-resolved native promise or plain value costs one microtask "tick." Awaiting a *thenable* that isn't a native promise costs extra ticks because the adoption machinery itself runs through microtasks — a corner worth knowing exists, though puzzles rarely hinge on it.)

Also: an async function **always returns a promise**, and it runs **synchronously up to the first `await`**. Calling an async function is not "scheduling it for later" — its top section runs on your stack right now, like any function call.

### Fact 2: already-settled promises still queue microtasks

`Promise.resolve(1).then(cb)` — the promise is born settled. Does `cb` run right away? **Never.** Attaching a reaction to a settled promise queues the reaction as a microtask immediately; attaching to a pending promise stores the reaction, and it's queued as a microtask when the promise later settles. In both cases the callback runs from the microtask queue, never synchronously from `.then()`.

Why the spec insists on this: **consistency**. If `.then` sometimes ran synchronously (settled) and sometimes asynchronously (pending), the same line of code would have two different reentrancy behaviors depending on race outcomes — a classic source of heisenbugs. The rule "reactions are always asynchronous, always microtasks" means code after `.then(...)` on the current stack *always* runs before the callback. (This is the "Zalgo" problem in JavaScript folklore: an API that's sometimes-sync, sometimes-async is a footgun. Promises fixed it by fiat.)

### Fact 3: the executor is synchronous

```js
console.log('before');
new Promise((resolve) => {
  console.log('executor');   // runs NOW, on this stack
  resolve();
});
console.log('after');
// before, executor, after
```

The function you pass to `new Promise(...)` — the executor — is invoked synchronously by the constructor, before `new Promise` even returns. People conflate "promise" with "asynchronous" and assume the whole construct is deferred. Only the **reactions** (`.then`/`.catch`/`.finally` callbacks, and post-`await` continuations) are deferred. The executor, and any code inside it before you call `resolve`, is plain synchronous code. Calling `resolve()` inside it doesn't run reactions either — it just settles the promise, which *queues* any attached reactions as microtasks.

### Fact 4: one microtask per `.then` link

```js
Promise.resolve()
  .then(() => console.log('a1'))   // link 1
  .then(() => console.log('a2'));  // link 2

Promise.resolve()
  .then(() => console.log('b1'))   // link 1
  .then(() => console.log('b2'));  // link 2
// a1, b1, a2, b2  — NOT a1, a2, b1, b2
```

Each `.then` returns a *new* promise that settles only when its callback has run (and, if the callback returned a value, with that value). So link 2 can't even be *queued* until link 1's microtask has executed and settled the intermediate promise. Two chains therefore interleave link-by-link: `a1` runs (settling chain A's intermediate promise, queueing `a2`), then `b1` (queueing `b2`), then `a2`, then `b2`. Chains are zippers, not blocks.

The `await` translation of this: each `await` in an async function is one suspension = (at least) one microtask, so two async functions with multiple awaits interleave the same way, one segment at a time.

One more chain rule worth having: if a `.then` callback **returns a promise**, the chain's next link waits for that inner promise, and the adoption process itself consumes additional microtask ticks (the outer promise machinery attaches handlers to the returned promise). The practical takeaway: `return somePromise` inside a `.then` delays the next link by more than one tick relative to returning a plain value. You rarely need to count those extra ticks precisely — flag it as "this chain falls behind by a couple of ticks here" and rank accordingly.

> **Common misconception:** "`await` pauses everything until the promise settles." No — `await` pauses **only that async function**, and it returns control to the caller *synchronously*. The rest of the program keeps running. An async function is a resumable bookmark, not a blocking wait. Corollary misconception: "`.then` on an already-resolved promise runs synchronously." Also no — reactions are *always* microtasks. There is no code path where a `.then` callback runs on the same stack that attached it.

### The bookkeeping model

To execute the recipe on paper you track exactly three lists and a cursor:

| Ledger | What goes in it | When it drains |
|---|---|---|
| **Stack** (cursor) | The line currently executing | Runs to completion, always |
| **Microtask queue** | Promise reactions, `await` continuations, `queueMicrotask`, `MutationObserver` | To empty, after every task (and newly-added ones join the same drain) |
| **Task queue** | `setTimeout`/`setInterval` callbacks, events, message callbacks | ONE per loop turn |
| **Output** | Every `console.log` in order | — |

That's the whole machine. Everything else is discipline in applying it.

## The workflow (copy this)

Here is the method. Follow it literally — the entire point is that it works when your intuition doesn't.

**Step 0 — Draw three columns:** `MICRO`, `TASK`, `OUT`. The current position in the code is your program counter.

**Step 1 — Run the script top to bottom, synchronously.** As you walk each line:
- `console.log(x)` → append `x` to OUT.
- `setTimeout(fn, d)` → append `fn` to TASK (annotate the delay if delays differ; equal delays keep queue order).
- `.then(cb)` on an **already-settled** promise → append `cb` to MICRO. On a **pending** promise → note it as "attached, waiting" next to whatever settles it.
- `new Promise(executor)` → step *into* the executor and keep walking; it's synchronous. `resolve(v)` settles the promise: any already-attached reactions go to MICRO now; future `.then`s on it behave as already-settled.
- Calling an async function → step *into* it and keep walking synchronously until the first `await`.
- `await expr` → evaluate `expr` synchronously (step into calls!). Then mark the rest of the function as a continuation: if the awaited value is a plain value or settled promise, append the continuation to MICRO; if pending, mark it "waiting on P". Then **jump back to the caller** and keep walking the caller's next line.

**Step 2 — Drain MICRO.** Pop the front microtask, run it to completion with the same rules (it may append to MICRO or TASK). Repeat until MICRO is empty. New microtasks added during the drain run in this drain.

**Step 3 — Pop ONE task from TASK.** Run it to completion with the same rules.

**Step 4 — Go to Step 2.** Alternate drain-MICRO / one-task until both queues are empty. OUT is your answer.

Sanity checks before you commit to an answer:
- Did every `await` produce a suspension? (Even `await 5`.)
- Did you return to the caller at each `await`, rather than continuing inside the async function?
- Did chained `.then`s go in one link at a time, not as a block?
- Did all microtasks — including ones queued *by* microtasks — run before the next task?

### Produce the artifact

Now execute the workflow on a puzzle that exercises all four facts. Predict before reading the trace — write your answer down, honestly, then check.

```js
console.log('1');

setTimeout(() => console.log('2'), 0);

async function foo() {
  console.log('3');
  await null;
  console.log('4');
  await bar();
  console.log('5');
}

async function bar() {
  console.log('6');
}

foo();

new Promise((resolve) => {
  console.log('7');
  resolve();
}).then(() => {
  console.log('8');
}).then(() => {
  console.log('9');
});

console.log('10');
```

Run the ledger:

**Task 1: the script itself.**

| PC | Action | MICRO | TASK | OUT |
|---|---|---|---|---|
| `log('1')` | output | — | — | 1 |
| `setTimeout` | queue task | — | t2 | 1 |
| `foo()` | step in, sync | — | t2 | 1 |
| → `log('3')` | output | — | t2 | 1 3 |
| → `await null` | plain value ⇒ queue continuation **c4** (= "log 4, then await bar()…"); return to caller | c4 | t2 | 1 3 |
| `new Promise` | step into executor, sync | c4 | t2 | 1 3 |
| → `log('7')`, `resolve()` | output; promise settled, no reactions attached yet | c4 | t2 | 1 3 7 |
| `.then(log 8)` | settled ⇒ queue **c8**; `.then(log 9)` attaches to link-2 promise: pending, waiting on c8 | c4 c8 | t2 | 1 3 7 |
| `log('10')` | output; **script done** | c4 c8 | t2 | 1 3 7 10 |

**Microtask checkpoint (drain to empty):**

| Pop | Action | MICRO after | OUT |
|---|---|---|---|
| **c4** | `log('4')` → then `await bar()`: call `bar()` **synchronously** → `log('6')`; bar returns a (resolved) promise; queue continuation **c5** | c8 c5 | 1 3 7 10 4 6 |
| **c8** | `log('8')`; link-2 promise settles ⇒ queue **c9** | c5 c9 | … 8 |
| **c5** | `log('5')` (foo finishes) | c9 | … 5 |
| **c9** | `log('9')` | — | … 9 |

MICRO empty. **Take one task:** t2 → `log('2')`. Both queues empty; done.

**Final output: `1 3 7 10 4 6 8 5 9 2`.**

Every trap in one puzzle: `foo()` ran synchronously to its first `await` (3 before 7); `await null` still suspended (4 came after 10, not after 3); the executor was synchronous (7 before 10); `bar()`'s body ran synchronously *inside* a microtask (6 right after 4 — evaluating the awaited expression doesn't wait for anything); the two chains interleaved link-by-link (4/6, 8, 5, 9 — not 4 6 5 then 8 9); and the timeout, queued on line 3 of the whole program, ran dead last, because a task never outranks pending microtasks. (Note the exact 5-vs-8-vs-9 interleaving here relies on `bar()` returning a native promise with the modern one-tick await; the method still gives you the answer — you just have to be honest about which tick each continuation gets queued on. When a puzzle hinges on adoption tick-counts, real interviewers accept "these land within a tick or two of each other, here's why" — and the *reliable* orderings, sync-before-micro-before-task, never wobble.)

The sequence view of the same run:

```mermaid
sequenceDiagram
    participant S as Call stack
    participant M as Microtask queue
    participant T as Task queue
    S->>S: script runs: 1, 3, 7, 10
    S->>T: setTimeout cb queued (t2)
    S->>M: await null continuation (c4)
    S->>M: .then log8 (c8, promise already settled)
    Note over S: script (task 1) complete
    M->>S: c4 runs: 4, calls bar() sync: 6
    S->>M: continuation after await bar() (c5)
    M->>S: c8 runs: 8
    S->>M: next chain link (c9)
    M->>S: c5 runs: 5
    M->>S: c9 runs: 9
    Note over M: microtask queue empty - checkpoint over
    T->>S: t2 runs: 2
```

**One task, then the whole microtask cascade — including microtasks born mid-drain — and only then does the year-old timeout get its turn.**

Your artifact for this rung: take this puzzle (or any ordering puzzle you've been burned by), and produce the full three-column ledger by hand — every row, no skipped steps. Then verify by pasting the code into a browser console or `node`. If your ledger and the runtime disagree, find the exact row where they diverge; that row is *your* personal misconception, named and fixed. Repeat with one puzzle you write yourself that specifically targets that row.

## Pitfalls

- **Treating an async call as "scheduled for later."** `foo()` runs synchronously to its first `await`. If its top section throws, it throws… into a rejected promise, but the side effects before the `await` happened on your stack, in order.
- **Forgetting to return to the caller at `await`.** The single most common trace error: people keep walking the async function's body. At every `await`, physically move your finger back to the call site.
- **Running `.then` on a settled promise synchronously.** Reactions are always microtasks. Code after the `.then(...)` line always beats the callback.
- **Collapsing a `.then` chain into one microtask.** One link = one microtask, and each link is only *queued* when the previous link's promise settles. Chains interleave.
- **Forgetting that `await`'s operand is evaluated eagerly.** In `await bar()`, `bar()`'s synchronous body runs before any suspension. The suspension is on the *result*, not the call.
- **Assuming `setTimeout(fn, 0)` order by queue-time, globally.** Queue time only orders tasks against other *tasks*. Against microtasks it always loses the current turn.
- **Counting adoption ticks with false precision.** `return promiseFromThen` and awaiting non-native thenables add extra microtask ticks. Know that the delay exists; don't bet an answer on the exact count unless you've verified the engine behavior.
- **Trusting console experiments run in DevTools mid-page.** A live page has other tasks (rendering-adjacent work, extension scripts) interleaving. For clean verification use a bare `node script.js` or a fresh about:blank tab.

## Terms used

- **Task (macrotask):** a unit of work from a task source (timer, event, message); one runs per loop turn. (Rung 2)
- **Microtask:** promise reaction, `await` continuation, `queueMicrotask` callback, or `MutationObserver` delivery; drained to empty after each task. (Rung 3)
- **Microtask checkpoint:** the spec's name for the drain-to-empty step.
- **Executor:** the function passed to `new Promise(...)`; runs synchronously in the constructor.
- **Reaction:** a callback attached via `.then`/`.catch`/`.finally`; always runs as a microtask.
- **Continuation:** the remainder of an async function after an `await`; queued as a microtask when the awaited promise settles.
- **Settled:** a promise that is either fulfilled or rejected (no longer pending).
- **Thenable:** any object with a `.then` method; promises *adopt* thenables, which costs extra microtask ticks.
- **Desugar:** rewriting syntax (like `await`) into the more primitive constructs (promise reactions) it's defined in terms of.
- **Run-to-completion:** no job (task or microtask) can be preempted mid-execution. (Rung 1)

## Going deeper

- Jake Archibald, **"Tasks, microtasks, queues & schedules"** — the canonical animated walkthrough of exactly this rung's material; do its interactive quizzes with your three-column ledger.
- WHATWG HTML spec, **"Event loops"** section (8.1.7) — read "perform a microtask checkpoint" and the processing-model steps; it's shorter than its reputation.
- ECMAScript spec: **`Await`** abstract operation and **`PerformPromiseThen`** — where "one microtask per link" and await's desugaring are actually defined.
- V8 blog, **"Faster async functions and promises"** — the history of how many ticks `await` costs and why modern engines settled on the streamlined semantics.
- Write five puzzles for a friend (or your cousin) and grade their answers with your ledger — generating puzzles teaches the edge cases faster than solving them.
- Preview of the next rungs: Rung 5 inserts rendering opportunities *between* loop turns of this exact algorithm; Rungs 6–7 swap the single task queue for Node's phase carousel and add the nextTick queue *ahead of* MICRO. The drum pattern survives both.

## Check yourself

1. What are the three beats of the ordering recipe, and which beat runs to exhaustion vs. exactly once?
2. In `async function f() { console.log('x'); await 1; console.log('y'); } f(); console.log('z');` — what's the output order, and why does `y` land where it does?
3. `Promise.resolve().then(a).then(b)` and `Promise.resolve().then(c).then(d)` are set up back-to-back. What order do a/b/c/d run in, and what mechanism forces that order?
4. Does the executor of `new Promise(...)` run synchronously or asynchronously? What about the callback passed to `.then` on a promise that is *already* settled?
5. A `setTimeout(fn, 0)` was queued 500ms ago. The currently-running task queues a microtask, which queues another microtask. What runs first once the current task ends, and why?

<details><summary>Answers</summary>

1. (a) Run the current task's synchronous code to the bottom; (b) drain the microtask queue **to empty** — including microtasks queued during the drain; (c) take **exactly one** task from the task queue. Then repeat from (b)... i.e., the drain runs to exhaustion, the task beat takes one item per turn.
2. `x z y`. `f()` runs synchronously to its first `await` (printing `x`). `await 1` wraps `1` via the equivalent of `Promise.resolve` and suspends `f`, queueing the rest as a microtask, and returns control to the caller — so `z` prints next. When the stack empties, the microtask checkpoint runs the continuation: `y`.
3. `a c b d`. Each `.then` link is a separate microtask, and link 2 of each chain can only be queued after link 1's microtask runs and settles the intermediate promise. So the chains interleave link-by-link: `a` runs (queueing `b`), `c` runs (queueing `d`), then `b`, then `d`.
4. The executor runs **synchronously**, inside the constructor, before `new Promise` returns. A `.then` callback **never** runs synchronously — even on an already-settled promise it is queued as a microtask; the promise being settled only means the microtask is queued immediately rather than later.
5. Both microtasks run first — the first one, then the one it queued (same drain, drain-to-empty rule) — and only then does the timeout's task run. Task-queue age is irrelevant: the microtask checkpoint after the current task always completes before the next task is taken.

</details>

## TL;DR

- The whole algorithm: **run sync code to the bottom → drain microtasks to empty → take ONE task → repeat.**
- An async function runs **synchronously until its first `await`**, then returns control to its caller immediately.
- `await x` = wrap `x` with `Promise.resolve`, suspend, queue the rest of the function as a **microtask** when it settles — even for plain values like `await 42`.
- The operand of `await` is evaluated **eagerly and synchronously** — `await bar()` runs all of `bar()`'s sync body before suspending.
- `.then` callbacks are **always** microtasks — an already-settled promise just queues the microtask immediately; nothing ever runs reactions synchronously.
- The `new Promise` executor is **synchronous**; only reactions are deferred. `resolve()` settles — it doesn't run anything.
- Each `.then` link = **one microtask**, queued only when the previous link settles — so parallel chains interleave link-by-link.
- Returning a promise from `.then` (or awaiting a non-native thenable) costs **extra adoption ticks** — know it exists, don't over-count.
- Tasks never jump the microtask drain, no matter how long they've been waiting.
- Solve puzzles with the three-column ledger (MICRO / TASK / OUT + program counter), then verify in a clean runtime and hunt the exact row where you diverged.
