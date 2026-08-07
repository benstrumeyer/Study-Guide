# Microtasks and Promises

> There is a second, higher-priority queue hiding inside the loop — promise callbacks land there, and it drains to empty before the loop touches anything else.

**Tier:** 3/10 - Microtasks & Promises | **Lesson handle:** `microtasks-and-promises`

## Intuition

Picture the chef from Rung 1 again. He pulls a ticket off the rail (a task), cooks it start to finish, and only then looks at the rail again. That was the whole story until now.

Here's the missing piece: the chef also keeps a stack of sticky notes on the counter. Sticky notes are tiny follow-ups — "taste the sauce", "plate this before it cools" — things that must happen *immediately after the current dish*, not after every other ticket already on the rail. His rule is strict:

**Before I even glance at the ticket rail, I clear every sticky note on the counter — including any new sticky notes I write while clearing the old ones.**

That sticky-note stack is the **microtask queue**. The tickets on the rail are tasks (Rung 2). And the strict clearing rule is the single most important fact in this lesson: microtasks don't just run "soon" — they run *before the next task, all of them, to exhaustion*, even the ones spawned mid-drain.

Why does the kitchen need two queues at all? Because some follow-ups are only correct if nothing else happens in between. If the chef plated the dish, then handled three unrelated tickets, then came back to garnish it, the dish would be cold and the garnish would be wrong. Promises have exactly this problem: when a promise settles, its `.then` callbacks need to run at a moment when the world hasn't shifted under them — after the current code finishes (so they're predictably asynchronous), but before arbitrary other work (timers, clicks, network callbacks) gets a chance to mutate everything. The microtask queue is that moment, manufactured on purpose.

So from this rung onward, "asynchronous" is not one thing. There are (at least) two flavors:

- **Task-flavored async** (`setTimeout`, DOM events, message events): back of the rail. Other work — potentially lots of it — may run first.
- **Microtask-flavored async** (`.then`/`.catch`/`.finally`, `queueMicrotask`, `MutationObserver`): sticky note. Runs as soon as the current run-to-completion finishes, before any task.

Almost every ordering puzzle you'll ever see is testing whether you know which flavor each line of code is.

## What's actually happening

### Two queues, one loop

The event loop you built in Rungs 1–2 gets one amendment. The loop still pulls one task at a time and runs it to completion. But the moment the call stack empties, the loop performs a **microtask checkpoint**: it drains the microtask queue completely before doing anything else — before the next task, and (previewing Rung 5) before the browser considers rendering.

"Drains completely" is doing heavy lifting there. The task queue is served *one item per loop turn*. The microtask queue is served *to empty*, and "empty" is evaluated live: if microtask A enqueues microtask B, B runs in the same drain, right after A. The loop does not go back to the task queue until the microtask queue has nothing left — no matter how many generations of microtasks that takes.

This asymmetry is the design, not an accident:

| | Task queue | Microtask queue |
|---|---|---|
| Served | One per loop turn | Drained to empty at each checkpoint |
| Items queued during processing | Wait for a future turn | Run in the *same* drain |
| Rendering can happen in between | Yes (between tasks) | Never (drain completes first) |
| Typical producers | `setTimeout`, DOM events, network, `postMessage` | Promise reactions, `queueMicrotask`, `MutationObserver` |
| Failure mode if abused | Sluggish but alive (other tasks interleave) | Total starvation (nothing else ever runs) |

**The load-bearing asymmetry: tasks share the loop, microtasks monopolize it until they're gone.**

### What lands in the microtask queue

Three producers matter in the browser:

1. **Promise reactions.** Every `.then`, `.catch`, and `.finally` callback runs as a microtask. Crucially, this is true *even if the promise is already settled* when you attach the callback. `Promise.resolve(42).then(cb)` never calls `cb` synchronously — the spec forbids it. The callback is enqueued as a microtask and runs at the next checkpoint. This guarantee — a promise callback is *always* asynchronous, never sometimes-sync-sometimes-async — is one of the main reasons promises were designed this way. (The old name for the alternative is "releasing Zalgo": an API that calls back synchronously on some code paths and asynchronously on others is a reliable source of heisenbugs, because caller code observes two different worlds.)

2. **`queueMicrotask(fn)`.** The direct tap. It puts your function on the microtask queue with no promise ceremony. Before this existed, people wrote `Promise.resolve().then(fn)` to get the same effect; `queueMicrotask` is the honest spelling and doesn't allocate a promise chain.

3. **`MutationObserver`.** When observed DOM changes happen, the observer's callback is delivered as a microtask, with all the accumulated mutation records batched into one call. This is *why* it's a microtask: if you make ten DOM mutations in one synchronous block, you want one callback with ten records after your code finishes — not ten interleaved callbacks stabbing into the middle of your function. The microtask checkpoint is the natural "your code just finished, here's everything that happened" delivery slot. (Historical footnote: `MutationObserver` shipped before promises were standard, and it's the workhorse Jake Archibald's classic "Tasks, microtasks, queues & schedules" post uses to demonstrate microtask timing.)

One clarification that saves grief later: **the promise *executor* is not a microtask.** In `new Promise((resolve) => { console.log('executor'); resolve(); })`, the executor function runs synchronously, right now, during the `new Promise` call. Only the *reactions* (`.then` and friends) are deferred. Rung 4 milks this distinction hard; for now, just tattoo it on: *creating* a promise is synchronous, *reacting* to one never is.

### When checkpoints happen

The HTML spec's rule, compressed: a microtask checkpoint runs **whenever the JavaScript call stack empties** — provided a checkpoint isn't already in progress. In practice that means:

- After the main script finishes running to completion.
- After each task's callback finishes.
- After *each individual callback* the host invokes — not just "task-sized" ones. If two separate event listeners fire for one click, microtasks queued by the first listener drain *before* the second listener runs (when the click is a real user click and the listeners are invoked as separate callbacks from the host). This surprises almost everyone the first time.
- During a microtask drain itself, newly queued microtasks simply join the current drain (no nested checkpoint needed — the drain-to-empty rule already covers them).

The compact mental model: **microtasks run at every "stack just hit zero" moment.** You don't need to enumerate the cases; the stack-empties rule generates all of them.

### One worked example, traced honestly

One example, fully traced, beats ten shallow ones. Predict the output before reading the trace:

```js
console.log('A');

setTimeout(() => console.log('B'), 0);

Promise.resolve()
  .then(() => {
    console.log('C');
    queueMicrotask(() => console.log('D'));
  })
  .then(() => console.log('E'));

queueMicrotask(() => console.log('F'));

console.log('G');
```

The trace:

1. **Synchronous pass (the current task — the script itself):**
   - `A` logs.
   - `setTimeout` registers a timer; its callback will become a **task** later. Nothing logs.
   - `Promise.resolve()` produces an already-settled promise. `.then(C-callback)` sees a settled promise, so it enqueues the C-callback as a **microtask** immediately. The second `.then(E-callback)` attaches to the promise *returned by the first `.then`* — that promise is still pending (its fate depends on the C-callback running), so E-callback just waits, queued nowhere yet.
   - `queueMicrotask(F)` enqueues F as a microtask. Microtask queue is now: `[C-callback, F]`.
   - `G` logs. Stack empties.
2. **Microtask checkpoint — drain to empty:**
   - C-callback runs: logs `C`, enqueues D. The first `.then`'s returned promise now settles, which enqueues E-callback. Queue: `[F, D-callback, E-callback]`.
   - F runs: logs `F`.
   - D runs: logs `D`.
   - E runs: logs `E`. Queue empty — drain over.
3. **Next loop turn:** the timer task is ready. Its callback runs: logs `B`.

Output: `A G C F D E B`.

```mermaid
sequenceDiagram
    participant S as Script (current task)
    participant M as Microtask queue
    participant T as Task queue
    S->>S: log A
    S->>T: setTimeout cb (B)
    S->>M: enqueue C-callback (promise already settled)
    S->>M: enqueue F (queueMicrotask)
    S->>S: log G — stack empties
    Note over M: CHECKPOINT — drain to empty
    M->>M: run C → log C, enqueue D, settle then-promise → enqueue E
    M->>M: run F → log F
    M->>M: run D → log D
    M->>M: run E → log E
    Note over T: queue now gets a turn
    T->>T: run timer cb → log B
```

**Everything queued as a microtask — even D and E, queued mid-drain — runs before the timer task ever gets a turn.**

Two details in that trace repay attention:

- **Chained `.then`s are not one microtask.** Each link in the chain is its own microtask, and a link is only enqueued when the *previous* link's promise settles. That's why E ran after D and F, not immediately after C: E-callback wasn't even in the queue until C-callback finished. Rung 4 turns this into a full accounting method; here you just need the shape.
- **FIFO within the queue.** C was enqueued before F, so C ran before F. Microtasks are a plain first-in-first-out queue — the drama is all in *when the queue gets drained*, not in exotic ordering within it.

### Why microtasks exist at all

It's worth stating the design rationale plainly, because it explains every property above.

The platform needed a way to run follow-up code with two guarantees:

1. **Never synchronously** during the triggering call (kill Zalgo — callers must be able to rely on "my code after `.then()` runs first").
2. **Before anything else observes the world** — no interleaved tasks, no rendering, no user input handling between "the operation completed" and "your reaction ran".

Tasks give you (1) but not (2): a `setTimeout(0)` follow-up can have arbitrary other tasks — and paints — wedged in front of it. Running synchronously gives you (2) but not (1). The microtask queue is the precise instrument that delivers both: deferred until the stack empties, but ahead of all other work. That's also why the drain-to-empty rule exists: if microtask-spawned microtasks were pushed to the *next* checkpoint, a promise chain would leak tasks and paints between its links, breaking guarantee (2) mid-chain.

The cost of those guarantees is the failure mode: because nothing can preempt a drain, a microtask that always enqueues another microtask starves the entire runtime — no tasks, no rendering, no input. Forever. That's Rung 8's territory; for now, just notice that the same rule that makes promises trustworthy makes them capable of freezing a page as thoroughly as `while (true)`.

### Naming note

You'll see "macrotask" all over blog posts. The HTML spec never uses that word — spec-land says **task** and **microtask**. "Macrotask" is community slang for plain tasks, invented so the two words sound parallel. Use "task" when you want to sound like you've read the spec; understand "macrotask" when you read Stack Overflow.

## The workflow (copy this)

When you need to classify and predict async ordering in any snippet — code review, debugging, interview whiteboard — run this routine:

**Step 1 — Label every callback registration with its queue.** Go line by line through the synchronous code and tag each deferred callback: `setTimeout`/`setInterval`/event/`postMessage` → TASK. `.then`/`.catch`/`.finally`/`queueMicrotask`/`MutationObserver` → MICROTASK. Plain function calls and promise executors → SYNC (they run now).

```mermaid
flowchart TD
    A[Callback in hand — when does it run?] --> B{Is it invoked directly,\nor a promise executor?}
    B -- yes --> C[SYNC — runs now,\npart of the current run-to-completion]
    B -- no --> D{.then / .catch / .finally,\nqueueMicrotask, MutationObserver?}
    D -- yes --> E[MICROTASK — runs at the next\ncheckpoint, before any task]
    D -- no --> F{setTimeout / setInterval,\nevent listener, postMessage, I/O?}
    F -- yes --> G[TASK — waits for a future\nloop turn, one per turn]
    F -- no --> H[Unknown API — test it with\nthe probe from the artifact section]
```

**Every callback in a snippet gets exactly one of three labels — sync, microtask, or task — and the label decides everything.**

**Step 2 — Run the sync pass.** Execute the code mentally, top to bottom, logging sync output and building two lists: the microtask queue and the task queue, in registration order. Remember: a `.then` on an *already-settled* promise enqueues immediately; a `.then` on a *pending* promise enqueues nothing yet — write it in the margin as "waiting on X".

**Step 3 — Drain microtasks, honoring mid-drain additions.** Pop the microtask list front-to-back. When a microtask enqueues another microtask (directly, or by settling a promise something is waiting on), append it to the *same* list and keep going until the list is empty.

**Step 4 — Take one task, then go back to Step 3.** Pop one task, run it (its body may enqueue more of both kinds), then drain microtasks again. Repeat.

**Step 5 — Sanity-check with the two invariants.** (a) No task output ever appears between the end of the sync pass and the end of the first drain. (b) Within each queue, first-registered runs first. If your predicted output violates either, you mis-labeled something in Step 1 — go back.

This is deliberately mechanical. Rung 4 extends it to handle `await` and multi-link chains precisely; the five steps above are the chassis it bolts onto.

## Produce the artifact

Build a **queue probe** — a tiny self-contained HTML file that empirically demonstrates every claim in this lesson. You'll reuse it whenever you meet an unfamiliar API and need to know which queue it uses.

Create `microtask-probe.html`:

```html
<!DOCTYPE html>
<meta charset="utf-8">
<title>Microtask probe</title>
<div id="target"></div>
<pre id="out"></pre>
<script>
  const log = (m) => (out.textContent += m + '\n');

  // --- Experiment 1: the basic race ---
  log('--- experiment 1: task vs microtask vs sync ---');
  setTimeout(() => log('task (setTimeout 0)'));
  Promise.resolve().then(() => log('microtask (.then)'));
  queueMicrotask(() => log('microtask (queueMicrotask)'));
  log('sync');

  // --- Experiment 2: MutationObserver is a microtask ---
  setTimeout(() => {
    log('--- experiment 2: MutationObserver ---');
    new MutationObserver((records) =>
      log(`MutationObserver: ${records.length} record(s), one callback`)
    ).observe(target, { attributes: true });
    target.setAttribute('a', '1');
    target.setAttribute('b', '2');
    target.setAttribute('c', '3');
    setTimeout(() => log('task queued after the mutations'));
    log('sync: 3 mutations made');
  }, 10);

  // --- Experiment 3: drain-to-empty (bounded!) ---
  setTimeout(() => {
    log('--- experiment 3: drain-to-empty ---');
    setTimeout(() => log('task: I ran after ALL 5 generations'));
    let gen = 0;
    const spawn = () => {
      log(`microtask generation ${++gen}`);
      if (gen < 5) queueMicrotask(spawn); // each generation queued mid-drain
    };
    queueMicrotask(spawn);
  }, 20);

  // --- Experiment 4: classify a mystery API ---
  // Swap in any API you're unsure about and read its position in the output.
  setTimeout(() => {
    log('--- experiment 4: probe harness ---');
    const probe = (name, schedule) => {
      setTimeout(() => log(`${name}: AFTER the task fence -> task-flavored`));
      const fence = () =>
        log(`${name}: BEFORE the task fence -> microtask-flavored`);
      schedule(fence);
    };
    probe('queueMicrotask (known answer)', (f) => queueMicrotask(f));
    // probe('MessageChannel', f => { const c = new MessageChannel(); c.port1.onmessage = f; c.port2.postMessage(0); });
  }, 30);
</script>
```

Open it in a browser and verify, in the output:

1. **Experiment 1** prints `sync`, then both microtasks (in registration order — `.then` before `queueMicrotask`), then the task. Three flavors, correctly ranked.
2. **Experiment 2** prints the sync line, then **one** MutationObserver callback carrying **three** records, then the task. That's the batching-at-the-checkpoint behavior — proof the observer is microtask-flavored.
3. **Experiment 3** prints five microtask generations, then the task — even though the task was queued *before* any generation existed. Drain-to-empty, demonstrated with a bounded chain (five generations, not infinite — the unbounded version is the Rung 8 starvation demo, and it will freeze the tab).
4. **Experiment 4** is the reusable part: hand `probe` any scheduling API, and its callback's position relative to the fence tells you its flavor. Uncomment the `MessageChannel` line and predict its label before you look. Keep this file; you'll feed it new APIs for years.

Done means: all four experiments produce the predicted output, and you can explain each line's position using only the vocabulary of this lesson.

## Pitfalls

- **Assuming `.then` on a settled promise runs synchronously.** `Promise.resolve(v).then(cb)` — `cb` is *always* a microtask, never a synchronous call. Code that does `let x; p.then(v => x = v); use(x)` reads `undefined` every time, even when `p` was settled long ago. The fix is structural: consume the value *inside* the reaction, not after it.
- **Confusing the executor with the reactions.** The function you pass to `new Promise(...)` runs synchronously during construction. People see `Promise` and assume everything nearby is deferred; only the `.then`-side is.
- **Treating `setTimeout(fn, 0)` and `queueMicrotask(fn)` as interchangeable "run soon" spellings.** They are different queues with different guarantees. The microtask runs before any other task and before rendering; the timeout can have unbounded other work (and paints, and user input) in front of it. Pick by required guarantee, not by habit.
- **Forgetting that mid-drain microtasks join the current drain.** If your `.then` handler queues more microtasks (or extends a chain), no task will run until the entire cascade finishes. A "small" per-item `.then` over a large array processed recursively via microtasks blocks the loop exactly like a synchronous `for` loop.
- **Expecting one `MutationObserver` callback per mutation.** You get one callback per checkpoint with all records batched. Code that assumes `records.length === 1` breaks the first time two mutations happen in the same synchronous block.
- **Saying "macrotask" in spec discussions and then looking for it in the spec.** It isn't there. The spec's words are *task* and *microtask*; knowing that saves you from misreading spec text (and flubbing a pedantic interview follow-up).
- **Believing microtasks can be preempted "if they take too long".** Nothing preempts a drain. Not rendering, not input, not timers. The runtime has no escape hatch; only your code returning control ends the drain.

> **Common misconception:** "Promises are just a nicer syntax for callbacks — same timing, better ergonomics." No. Wrapping a callback API in a promise *changes when the callback runs*: promise reactions are always deferred to a microtask checkpoint, even if the underlying operation completed synchronously. This is a deliberate semantic upgrade (predictable asynchrony), and it means promisifying code can change observable ordering — occasionally breaking code that accidentally depended on synchronous callback timing.

## Terms used

- **Microtask** — a unit of work on the microtask queue; runs at the next microtask checkpoint, before any task.
- **Microtask queue** — FIFO queue drained *to empty* whenever the call stack empties; fed by promise reactions, `queueMicrotask`, and `MutationObserver`.
- **Microtask checkpoint** — the spec's name for the "drain the microtask queue now" step; performed whenever the stack empties, unless a checkpoint is already running.
- **Drain-to-empty rule** — microtasks enqueued during a drain run in that same drain; the loop proceeds only when the queue is truly empty.
- **Promise reaction** — a callback registered with `.then`/`.catch`/`.finally`; enqueued as a microtask when (and only when) its promise settles.
- **Executor** — the function passed to `new Promise(...)`; runs synchronously during construction (not a microtask).
- **Settled** — a promise that is either fulfilled or rejected; attaching a reaction to a settled promise enqueues the reaction immediately (as a microtask).
- **`queueMicrotask(fn)`** — platform API that enqueues `fn` directly on the microtask queue.
- **`MutationObserver`** — API that batches DOM mutation records and delivers them in a single microtask-flavored callback.
- **Zalgo (releasing Zalgo)** — community name for the bug class caused by APIs that call back synchronously on some paths and asynchronously on others; the always-async rule for promise reactions exists to prevent it.
- **Task / "macrotask"** — Rung 2's queue items; "macrotask" is community slang, not spec vocabulary.
- **Starvation** — one queue refilling itself so the loop never serves anything else; microtasks are the sharpest instrument for causing it (detailed in Rung 8).

## Going deeper

- **WHATWG HTML spec — event loop processing model and "perform a microtask checkpoint"**: the normative definition of everything in this lesson. Read the checkpoint algorithm itself; it's short, and seeing "while the microtask queue is not empty" in spec text makes the drain-to-empty rule feel inevitable rather than arbitrary.
- **Jake Archibald, "Tasks, microtasks, queues & schedules"**: the canonical interactive walkthrough, including the famous two-listeners-one-click example and animated queue diagrams. If one resource in this guide is unskippable, it's this one.
- **ECMAScript spec — jobs and `HostEnqueuePromiseJob`**: the JS-language side of the story. The ES spec defines promise "jobs" abstractly and delegates *when they run* to the host; HTML's answer is "the microtask queue". Reading the seam between the two specs explains why promise timing lives in the HTML spec at all.
- **Rung 4 of this guide** is the direct continuation: `await` desugaring, per-link chain accounting, and the full paper method for arbitrary ordering puzzles.
- **Rung 8** picks up the starvation thread: what happens when a drain never ends, how to see it in profilers, and how to fix it.

## Check yourself

1. State the drain-to-empty rule precisely, including what happens to microtasks enqueued *during* a drain — and contrast it with how the task queue is served.
2. What does this print, and why? `Promise.resolve().then(() => console.log(1)); setTimeout(() => console.log(2)); queueMicrotask(() => console.log(3)); console.log(4);`
3. You call `p.then(cb)` on a promise that settled five minutes ago. When does `cb` run, and what design principle does that timing protect?
4. You make three DOM mutations in one synchronous block under a `MutationObserver`. How many callbacks fire, when, and why is that delivery slot the right one?
5. Name the three main microtask producers in the browser, and one API from Rung 2 that is task-flavored and often mistaken for "the same thing" as `queueMicrotask`.

<details><summary>Answers</summary>

1. At a microtask checkpoint (whenever the call stack empties), the loop pops microtasks front-to-back until the queue is empty; microtasks enqueued during the drain join the same drain and run before it ends. The task queue, by contrast, yields **one** item per loop turn — items added while a task runs wait for future turns.
2. `4 1 3 2`. The sync pass logs 4 and enqueues: microtasks `[1, 3]` (registration order — the `.then` on a settled promise enqueues immediately, before `queueMicrotask(3)` executes) and task `[2]`. The checkpoint drains 1 then 3; the next loop turn runs the timer task, logging 2.
3. `cb` is enqueued as a microtask the moment `.then` is called (the promise is already settled) and runs at the next checkpoint — never synchronously during the `.then` call. This protects the always-async guarantee: a promise reaction has exactly one observable timing, eliminating the sync-sometimes/async-sometimes bug class ("releasing Zalgo").
4. One callback, delivered as a microtask at the next checkpoint after your synchronous block finishes, carrying all three mutation records batched. It's the right slot because your code has fully finished mutating (so the records are complete and consistent) but no other task or rendering has intervened yet.
5. Producers: promise reactions (`.then`/`.catch`/`.finally`), `queueMicrotask`, and `MutationObserver`. The task-flavored impostor: `setTimeout(fn, 0)` — it defers, but to the back of the task line, with no before-other-tasks guarantee.

</details>

## TL;DR

- The loop has **two queues**: tasks (one per turn) and microtasks (drained **to empty** at every checkpoint).
- A **microtask checkpoint** happens whenever the call stack empties — after the script, after every task, after every individual callback.
- **Drain-to-empty**: microtasks queued mid-drain run in the same drain; no task runs until the queue is truly empty.
- **Microtask producers**: promise reactions, `queueMicrotask`, `MutationObserver`. Task producers: timers, events, messages.
- Promise reactions are **always asynchronous** — even on already-settled promises — killing the sync/async ambiguity bug class.
- The **executor** in `new Promise(...)` runs synchronously; only the reactions are deferred.
- Each `.then` link is its **own microtask**, enqueued only when the previous link's promise settles.
- Microtasks exist to deliver both guarantees at once: deferred past the current code, but ahead of all other work and rendering.
- The price: nothing preempts a drain — self-refilling microtasks starve tasks, rendering, and input completely (Rung 8).
- "Macrotask" is slang; the spec says **task** and **microtask**.
