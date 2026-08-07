# Tasks and the Task Queue
> A task is one ticket on the loop's rail; `setTimeout` doesn't schedule a *time*, it schedules a *ticket* with an earliest-allowed pickup time.

**Tier:** 2/10 - Tasks & the Task Queue | **Lesson handle:** `tasks-and-the-task-queue`

## Intuition

Rung 1 gave you the chef: one thread, pulling one job at a time from a rail, always running the current job to completion. This rung is about the rail itself — what exactly hangs on it, who's allowed to hang things there, and what the rules of pickup are.

The jobs on the rail are called **tasks** (you'll also hear the older, unofficial name **macrotasks** — same thing). A task is a chunk of work the host has decided JavaScript should run: "the user clicked this button, run its handlers," "this timer's deadline passed, run its callback," "this script tag finished loading, execute it." Each of those is one ticket. The loop's whole life is: take the ticket at the front, run it to completion, take the next.

The single most clarifying idea at this rung is that **timers do not run code**. `setTimeout(fn, 500)` does not mean "run `fn` in 500 milliseconds." It means: "host, after at least 500ms have passed, you may hang a ticket for `fn` on the rail." When the ticket actually gets picked up depends on everything else on the rail and whatever job is currently monopolizing the chef. The delay is a *minimum*, never a promise.

Once you internalize "delay is when the ticket becomes *eligible*, not when it *runs*," a whole family of confusions evaporates: why `setTimeout(fn, 0)` still runs after the rest of your script, why timers drift under load, why `setInterval` can't be trusted for precise rhythm, and why "just add a small timeout" is a scheduling decision, not a timing decision.

## What's actually happening

### What counts as a task

The HTML spec defines a task as a unit of work with a few pieces of bookkeeping attached: the steps to run, the document/context it belongs to, and — importantly — the **task source** it came from. Concretely, tasks are created for things like:

- **Running a script** — the top-to-bottom execution of a classic `<script>` is itself one task. This matters: your "main" code isn't outside the system looking in; it's a task like any other.
- **Timer callbacks** — `setTimeout` / `setInterval` firings.
- **Events driven by the outside world** — a click, a keypress, a scroll handler firing, a `message` event from `postMessage`, a WebSocket message arriving.
- **Network activity** — pieces of the fetch/XHR lifecycle that must call back into your code.
- **Other host chores** — parsing HTML, some DOM-related callbacks, history traversal, and so on.

The unifying trait: a task is the host saying "here is a fresh entry point into JavaScript." Every task starts with an empty call stack and runs to completion (rung 1's rule). Between tasks, control belongs to the host.

### Task sources and multiple queues

Here's a detail most explanations flatten away: the spec doesn't define *one* task queue. An event loop has **one or more task queues**, and every task is tagged with a **task source** — timers are one source, user interaction is another, networking another, `postMessage` another, and so on.

The rules are:

1. **Within a single task source, order is preserved.** Two timer callbacks that become eligible in a certain order run in that order. Two clicks run in the order they happened. No exceptions.
2. **Across different sources, the browser chooses.** The spec deliberately lets the host pick *which* queue to service next. A browser is allowed to — and real browsers do — prefer user-interaction tasks over, say, a backlog of timer tasks, because responsiveness to input matters more than a timer firing punctually.

So the honest picture is not "one FIFO queue" but "several FIFO queues, and each turn of the loop the host picks one queue and takes its front task." For most day-to-day reasoning, "one queue" is a fine simplification — but when you see input handlers jumping ahead of a pile of pending timers, that's not a violation of the model; that's the model.

```mermaid
graph TD
    subgraph sources["Task sources (who may hang tickets)"]
        T[Timers<br/>setTimeout / setInterval]
        U[User interaction<br/>click, keypress, input]
        N[Networking<br/>fetch / XHR / WebSocket]
        M[Messaging<br/>postMessage, MessageChannel]
    end
    T --> QT[Timer queue]
    U --> QU[Interaction queue]
    N --> QN[Network queue]
    M --> QM[Message queue]
    QT --> P{Event loop:<br/>pick ONE queue,<br/>take its FRONT task}
    QU --> P
    QN --> P
    QM --> P
    P --> R[Run that task<br/>to completion]
    R --> P
```

**Bold takeaway: order is guaranteed within a source's queue, but the loop picks *which* queue to serve each turn — browsers legally favor user input over stale timers.**

### One task per turn

Each iteration ("turn") of the event loop processes exactly **one** task. It does not batch five timer callbacks into one turn; it takes one ticket, runs it fully, and only then returns to pick again. (What else happens between tasks — microtask drains, rendering opportunities — is rungs 3 and 5. For now: one ticket per turn, host gets control between tickets.)

This one-per-turn rule is what makes tasks the natural "yield point" of the platform. If you split a big job into ten tasks, the host gets nine chances to do something else in between — service a click, or decide to update the screen. If you do the whole job in one task, it holds the chef hostage the entire time.

### `setTimeout` semantics, precisely

Walk through what `setTimeout(fn, 500)` actually does:

1. **Synchronously, right now:** the host registers a timer — "at earliest now+500ms, enqueue a task (on the timer task source) that calls `fn`." It hands you back a timer ID and returns immediately. Nothing about `fn` runs.
2. **Your current task keeps running** to completion. The timer counts down in the host's world, not in JavaScript.
3. **When the deadline passes**, the host enqueues the task. *Eligible* is the right word for this moment — the ticket is now on the rail.
4. **Some time later** — after the current task finishes, and after anything ahead of it in line — the loop picks the ticket and calls `fn`.

Steps 3 and 4 are separated by an unknowable gap. That gap is why `fn` runs *at least* 500ms later, and possibly much later. If a task ahead of it takes 3 seconds, your "500ms" timer fires at 3.5 seconds, and nothing went wrong — the system did exactly what it promised, which was less than you assumed.

Now the famous special case:

```js
console.log("A");
setTimeout(() => console.log("B"), 0);
console.log("C");
// A, C, B — always.
```

`B` last, every time, guaranteed. Not because zero milliseconds "isn't enough time," but structurally: the currently running script *is a task*, and run-to-completion means the loop cannot pick up the timer's ticket until the current ticket is finished. `setTimeout(fn, 0)` is not "run now" and not even "run very soon" — it's **"run in a future turn, after the current task and anything already ahead in line."** It's a scheduling primitive dressed up as a timing function.

```mermaid
sequenceDiagram
    participant S as Current task (your script)
    participant H as Host (timer machinery)
    participant Q as Timer task queue
    participant L as Event loop

    S->>S: console.log("A")
    S->>H: setTimeout(fn, 0) — register timer, return ID
    Note over H: deadline (now+0ms) passes almost immediately
    H->>Q: enqueue task for fn (ticket is now ELIGIBLE)
    S->>S: console.log("C")
    S->>L: current task finishes, stack empty
    L->>Q: pick front ticket
    Q->>L: task for fn
    L->>S: run fn → console.log("B")
```

**Bold takeaway: the timer ticket became eligible while the script was still running — but the loop could not touch it until the current task finished.**

### `setInterval` and why rhythm drifts

`setInterval(fn, 100)` re-arms itself: each firing schedules the next eligibility deadline. But the same eligible-vs-runs gap applies to every single firing, with two compounding consequences:

- **Drift:** if a firing gets delayed 30ms by other work, that lateness doesn't get "made up." Over time, actual firing times wander away from the ideal 100ms grid.
- **No pile-up (mostly):** browsers avoid letting interval callbacks stack into a backlog — if the loop is so busy that a firing is still pending when the next deadline passes, firings get coalesced/skipped rather than queued infinitely. The practical upshot: under load, `setInterval` silently drops beats.

So `setInterval` guarantees neither *when* each call happens nor *how many* calls happen. For anything that needs a steady visual rhythm, the right tool is `requestAnimationFrame` (rung 5). For "repeat with at least X gap between runs," the sturdier pattern is a **recursive `setTimeout`** — schedule the next run at the *end* of the current one, so a slow run naturally pushes the next one back instead of drifting into it:

```js
function tick() {
  doWork();
  setTimeout(tick, 100); // next eligibility: 100ms after THIS run ends
}
setTimeout(tick, 100);
```

### Timer clamping: the floor under your delays

Even the "at least" part of the delay has fine print. Hosts clamp timer delays in a few well-known ways:

- **Nested-timer clamping:** per the HTML spec, once `setTimeout`/`setInterval` calls are nested more than a handful of levels deep (the spec uses a nesting level greater than 5), the delay is clamped to a minimum of 4ms. So a recursive `setTimeout(fn, 0)` loop does not spin as fast as the machine allows — after the first few iterations it settles to roughly 4ms per hop. Historically this clamp exists because pages used zero-delay timer loops as busy-loops and burned CPU/battery.
- **Background-tab throttling:** browsers heavily throttle timers in tabs that aren't visible — to once per second, and under stricter conditions far less often than that. If your app "stops working" when the user switches tabs, this is usually why. Exact policies vary by browser and evolve, so treat the specifics as "aggressive and getting more aggressive," not as fixed numbers.
- **General fuzz:** hosts may add small amounts of jitter or align timers to internal wakeups (e.g., for power efficiency or side-channel mitigation). Another reason a delay is a floor, not a schedule.

The consequence for design: **timers are unsuitable as clocks.** If you need to know how much time actually passed, measure it (`performance.now()`, `Date.now()`) inside the callback rather than assuming the delay you asked for is the delay you got.

### Where tasks come from besides timers

It's worth dwelling on non-timer tasks, because timers give people a skewed picture (they're the only tasks *you* explicitly create at this rung).

- **Events:** when a real user clicks, the host creates a task that dispatches the event — running *all* the listeners for that event within that one task. (Programmatic dispatch like `el.click()` is different: it runs synchronously inside your current task, like a function call. The task machinery is for events that originate outside JavaScript.)
- **`postMessage`:** sending a message to your own window is a classic way to enqueue a task without timer clamping — the message task source has no 4ms floor. This is the ancestor of the modern yielding tools you'll meet at rung 9.
- **Network callbacks:** data arriving triggers tasks that eventually call back into your code.

Different origins, same contract: each becomes one ticket, each ticket runs alone, with the stack starting empty.

> **Common misconception:** "`setTimeout(fn, 0)` runs `fn` as soon as the current *function* returns." No — it runs after the current **task** completes, which is the entire top-to-bottom script or the entire event-dispatch, not just the enclosing function. And even then it waits behind every task already in line, plus any clamping. `setTimeout(fn, 0)` means "later, at the back of the line," and the line can be long. (At rung 3 you'll meet a second misconception layered on this one — things that jump ahead of *every* task — but the fix is the same discipline: reason in queues, not in milliseconds.)

### Reading the delay parameter as a scheduling statement

Recasting common idioms with the ticket model:

| Idiom | What people think it means | What it actually means |
|---|---|---|
| `setTimeout(fn, 0)` | "run immediately-ish" | "new ticket, back of the line, next available turn" |
| `setTimeout(fn, 100)` | "run in 100ms" | "ticket becomes eligible in ≥100ms; runs whenever the loop gets to it after that" |
| `setInterval(fn, 100)` | "run every 100ms" | "eligibility roughly every 100ms; runs drift, and beats drop under load" |
| Splitting work with `setTimeout(step, 0)` | "adds pointless delay" | "yields the thread between chunks so input/other tasks can interleave" (but nested-clamp costs ~4ms per hop after the first few) |
| Timer as a clock ("500ms passed, so...") | "elapsed == delay" | "elapsed ≥ delay; measure real time if you need it" |

**Bold takeaway: every delay parameter is a *not-before* constraint on a queue insertion — never a run time.**

## The workflow (copy this)

When you need to reason about (or debug) anything timer- or task-related, run this checklist:

1. **Name the tickets.** List every task in play: the currently running script/handler (itself a task), each timer registration, each event that will fire. One entry point = one ticket.
2. **Mark eligibility, not execution.** For each timer, write down when its ticket *joins the queue* (registration time + delay, adjusted for clamping if nested or backgrounded). Resist writing down "when it runs" — you don't know that yet.
3. **Replay the loop by hand.** Start with the current task; run it to completion (all its synchronous code, including any synchronous loops). Then: pick the front eligible ticket, run it fully, repeat. Within one source, respect FIFO. If sources compete, note that the browser may prefer user input.
4. **Find the gap.** For any "why is this late/out of order?" question, the answer is almost always in the gap between eligibility and pickup: what task was running, or what was ahead in the queue?
5. **Verify empirically.** Log `performance.now()` at registration and at execution. The difference is your real delay; compare it to the requested delay. In DevTools' Performance panel, you can literally see each task as a block on the main-thread track — long blocks ahead of your timer are your gap, made visible.
6. **Choose the right primitive.** Need a repeat with a guaranteed gap → recursive `setTimeout`. Need to yield between work chunks → a zero-delay task (knowing the ~4ms clamp kicks in when nested; better primitives arrive at rung 9). Need real elapsed time → measure it. Need smooth animation → wait for rung 5; don't use timers.

## Produce the artifact

Build a **timer honesty report**: a small page that empirically demonstrates the three core claims of this lesson — delay is a minimum, the current task blocks everything, and nested zero-delay timers get clamped.

Create `timer-honesty.html`:

```html
<script>
const log = (msg) => {
  document.body.insertAdjacentHTML("beforeend", `<pre>${msg}</pre>`);
};

// Experiment 1: delay is a minimum, not a schedule
const t0 = performance.now();
setTimeout(() => {
  log(`Exp 1 — asked 100ms, got ${(performance.now() - t0).toFixed(1)}ms`);
}, 100);

// Experiment 2: a busy current task delays an "already due" timer
const t1 = performance.now();
setTimeout(() => {
  log(`Exp 2 — asked 0ms, got ${(performance.now() - t1).toFixed(1)}ms ` +
      `(a 300ms busy-loop in the registering task held it hostage)`);
}, 0);
while (performance.now() - t1 < 300) { /* burn the current task */ }

// Experiment 3: nested zero-delay timers hit the clamp
let hops = 0, prev = performance.now(), gaps = [];
function hop() {
  const now = performance.now();
  gaps.push(now - prev);
  prev = now;
  if (++hops < 20) return setTimeout(hop, 0);
  log(`Exp 3 — 20 nested setTimeout(0) hops, per-hop gaps (ms): ` +
      gaps.map(g => g.toFixed(1)).join(", "));
  log(`Notice the first few hops are fast, then a ~4ms floor appears.`);
}
setTimeout(hop, 0);
</script>
```

Run it and check your predictions against reality:

- Exp 1 should report slightly over 100ms (loop overhead), possibly much more if the machine is busy.
- Exp 2 should report roughly 300ms for a 0ms timer — the ticket was eligible almost immediately, but the registering task ran a 300ms busy-loop before yielding, and run-to-completion did the rest.
- Exp 3 should show early hops near 0-1ms and later hops settling near a 4ms floor once the nesting clamp engages (exact values vary by browser and machine — the *shape* is the point).

Then extend it: switch to another tab for ~10 seconds mid-run and watch Exp 3's gaps balloon (background throttling). Write one sentence per experiment stating which claim it proves. If you can predict all three outputs before running, this rung is yours.

## Pitfalls

- **Treating the delay as elapsed time.** Any logic of the form "the 500ms timer fired, therefore 500ms of game time passed" accumulates error. Measure real time inside the callback.
- **Using `setInterval` for work that can outlast the interval.** If the callback sometimes takes longer than the period, you get drift and dropped beats with no error anywhere. Recursive `setTimeout` makes the gap explicit.
- **Assuming a single global FIFO.** Cross-source ordering is host-chosen. Don't build logic that depends on a timer task running before an event task just because the timer was registered first.
- **"Fixing" race conditions with `setTimeout(fn, 0)`.** Sometimes it genuinely works (it defers past the current task, letting the host finish something). But it encodes an ordering assumption you haven't named. Ask *what* you're waiting for; there's usually an event or callback that says so explicitly.
- **Forgetting that timers don't fire in a loop's dead time only — they wait for the whole task.** A synchronous `while` loop of 2 seconds delays every timer by up to 2 seconds, regardless of their delays. No timer preempts running code, ever.
- **Zero-delay chains as a "fast loop."** After a few nested hops the ~4ms clamp turns your "free" yield into a real per-iteration cost. Fine for coarse chunking; wrong for anything hot.
- **Expecting timers to run in background tabs.** Polling loops, countdowns, and heartbeats built on timers slow to a crawl when the tab hides. If it must keep accurate time across visibility changes, recompute from wall-clock time when the tab returns.

## Terms used

- **Task (macrotask):** one unit of work the event loop runs to completion — a script execution, a timer callback, an event dispatch. One task per loop turn.
- **Task queue:** a FIFO holding eligible tasks. An event loop has one or more of them.
- **Task source:** the category a task came from (timers, user interaction, networking, messaging…). Ordering is guaranteed within a source; the host picks between sources.
- **Turn:** one iteration of the event loop — pick a task, run it to completion.
- **Eligible:** the moment a timer's ticket actually joins the queue (registration time + delay, post-clamping). Distinct from when it runs.
- **Timer clamping:** host-imposed minimums on timer delays — notably the ~4ms floor for deeply nested timers and aggressive throttling in background tabs.
- **Run-to-completion:** rung 1's law — a task, once started, runs until its stack is empty; nothing preempts it.
- **Drift:** accumulated deviation of `setInterval` firings from their ideal schedule, caused by the eligibility-to-pickup gap.
- **`postMessage`:** an API for sending a message that arrives as a task on the message task source — historically notable as an unclamped way to enqueue a task.

## Going deeper

- **WHATWG HTML spec — "Event loops"** (`html.spec.whatwg.org`, section 8.1.7): the processing model itself. Read the definitions of task, task queue, and task source; skim the processing-model steps and notice how little of it is about timers.
- **WHATWG HTML spec — "Timers"**: the actual `setTimeout`/`setInterval` algorithm, including the nesting-level clamp. Shorter than you'd expect.
- **Jake Archibald — "Tasks, microtasks, queues & schedules"**: the canonical visual walkthrough. At this rung, read the task-queue portions; the microtask half is rung 3's homework.
- **MDN — "The event loop"** and the `setTimeout` reference page (the "reasons for delays longer than specified" section is a compact catalog of every clamp and throttle).
- Poke at your own apps: open DevTools → Performance, record a few seconds of interaction, and identify individual tasks on the main-thread flame chart. Matching real blocks to the ticket model is the fastest way to make this rung permanent.

## Check yourself

1. `setTimeout(fn, 200)` is registered, and immediately afterward the same task runs a synchronous loop for 900ms. Approximately when does `fn` run, and — precisely — why?
2. What ordering does the spec guarantee between two tasks from the *same* task source? Between tasks from *different* sources?
3. Explain the difference between a timer's ticket becoming *eligible* and the callback *running*. Which one does the delay parameter control?
4. Why does a recursive `setTimeout(fn, 0)` chain settle to roughly 4ms per hop instead of running flat-out, and what is one historical reason hosts do this?
5. You need something to run every 100ms, and the work itself sometimes takes 150ms. What goes wrong with `setInterval`, and what pattern handles it better?

<details><summary>Answers</summary>

1. Around the 900ms mark (just after the busy loop ends), not at 200ms. The timer's ticket became eligible at ~200ms, but no task can be picked up while another task is running — run-to-completion means the loop only returns to the queue when the current task's stack empties at ~900ms.
2. Same source: strict FIFO — the order they became eligible is the order they run. Different sources: no guaranteed order; the host chooses which queue to service each turn and may prefer, e.g., user-interaction tasks over timer tasks.
3. Eligibility is when the ticket joins the queue — registration time plus (clamped) delay. Running is when the loop actually picks the ticket, which is eligibility plus an unknowable wait behind the current task and anything ahead in line. The delay parameter controls only eligibility; it is a not-before constraint.
4. The HTML spec clamps deeply nested timers (nesting level past a small threshold) to a minimum ~4ms delay. Historically this was added because pages used zero-delay timer loops as busy-loops, wasting CPU and battery.
5. `setInterval` firings drift, and when the loop is congested beats get coalesced or dropped silently — the 150ms runs guarantee congestion. A recursive `setTimeout` that schedules the next run at the end of the current one gives a guaranteed *gap* instead of a pretend *rate*: slow runs push the schedule back explicitly rather than piling up.

</details>

## TL;DR

- A **task** is one entry point into JS — a script run, an event dispatch, a timer callback. One task per loop turn, always to completion.
- There are **multiple task queues**, keyed by **task source**; FIFO within a source, host's choice between sources (input can legally jump timers).
- `setTimeout(fn, d)` means "ticket becomes **eligible** after ≥ d ms" — it schedules a queue insertion, never a run time.
- `setTimeout(fn, 0)` = "back of the line, next available turn" — it always runs after the current task finishes.
- The gap between *eligible* and *runs* is where every timer surprise lives: look at the current task and the queue ahead.
- **Clamping** puts floors under delays: ~4ms for deeply nested timers, aggressive throttling in background tabs.
- `setInterval` drifts and drops beats under load; recursive `setTimeout` gives a guaranteed gap instead.
- Timers are not clocks — measure elapsed time with `performance.now()` inside the callback.
- Splitting work across tasks is how you yield the thread; that's a scheduling decision, and better primitives for it arrive at rung 9.
