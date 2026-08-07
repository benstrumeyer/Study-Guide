# One Unified Mental Model
> Browser and Node are two configurations of the same machine — a loop pulling from prioritized queues — and once you can draw that machine, you can place any API, debug any ordering bug, and design a scheduling architecture on purpose.

**Tier:** 10/10 - One Unified Mental Model | **Lesson handle:** `one-unified-mental-model`

## Intuition

You've climbed nine rungs. Each one added a piece: the single thread and run-to-completion (rung 1), tasks (rung 2), microtasks (rung 3), the ordering drumbeat (rung 4), rendering opportunities and rAF (rung 5), libuv's phase carousel (rung 6), `process.nextTick` (rung 7), starvation (rung 8), and modern priority schedulers (rung 9). Held separately, those are nine facts. Held together, they are one sentence:

*There is only one event loop story — a loop, some queues, and rules about who gets served first; every runtime is just a different seating chart.*

Think of a restaurant chain with one operations manual. Every location has the same core rule: one chef, one kitchen, orders run to completion, sticky notes cleared before the next ticket. But each franchise arranges its dining room differently. The browser franchise has a ticket rail, sticky notes, and a flipbook artist who occasionally redraws the window display. The Node franchise has a carousel of stations and an extra stack of ultra-priority sticky notes stapled on top. Neither invented a new kind of restaurant. They configured the same one.

This lesson does four things with that unification:

1. Draws the one machine explicitly, and shows browser and Node as parameter settings of it.
2. Gives you a repeatable procedure for placing any *new* API onto the machine in seconds — because APIs will keep arriving and your model must absorb them without a rewrite.
3. Shows when the machine is the *wrong* tool — when work must leave the loop entirely (workers, threads) — and how to reason about that boundary.
4. Walks a realistic debugging-and-design workflow: reading an ordering bug out of a trace, and designing the scheduling architecture of a latency-sensitive app queue-by-queue.

If rungs 1–9 taught you the parts, this rung is the assembly diagram you keep for the rest of your career.

## What's actually happening

### The one machine

Strip away every host-specific detail and here is what remains, in pseudocode:

```
loop forever:
    job = pick the next runnable job according to the host's priority rules
    run job to completion                      // nothing preempts it
    drain the high-priority side queues        // to empty, including self-refills
    maybe do host-specific housekeeping        // rendering, phase advance, poll/park
```

Four moving parts, and only four:

- **A loop** — single-threaded, sequential, never abandons a job mid-flight.
- **Queues** — more than one, each fed by different sources.
- **Insertion rules** — which API enqueues where.
- **Service rules** — which queue gets drained when, and whether it drains one item or drains to empty.

Every question you've ever answered in this guide is a question about one of those four parts. "Why does `.then` beat `setTimeout`?" — service rules (microtask queue drains to empty before the next task). "Why does recursive `nextTick` freeze a server?" — service rules again (a drain-to-empty queue that refills itself never empties). "Why doesn't the page repaint during my loop?" — the loop part (run-to-completion means housekeeping waits). "Where does `postMessage` land?" — insertion rules.

### Browser and Node as two configurations

Now instantiate the machine twice.

**Browser configuration:**

- Queues: multiple task queues (one or more per task source — timers, user interaction, networking, posted messages), the microtask queue, the rAF callback list, `postTask` priority queues (which are themselves task sources), and the idle callback list.
- Service rules: pick one task from one task queue (the spec lets the browser *choose* which queue, which is how input can jump ahead of timers); after it, drain microtasks to empty; then decide whether this turn is a rendering opportunity — if yes, run rAF callbacks, then style, layout, paint; if the loop is idle, consider idle callbacks.
- Special inserts: `scheduler.yield()` continuations go ahead of same-priority queued work; `postTask` priorities reorder task selection.

**Node configuration:**

- Queues: the phase queues (timers, pending callbacks, poll, check via `setImmediate`, close callbacks), the `process.nextTick` queue, and the microtask queue.
- Service rules: advance around the phase carousel, draining each phase's queue; between *every* callback (Node ≥ 11), drain the nextTick queue to empty, then the microtask queue to empty; in the poll phase, park and wait for I/O with a timeout computed from the nearest timer deadline.
- Special inserts: `nextTick` outranks even microtasks; `setImmediate` deterministically follows poll-phase I/O callbacks.

Same skeleton. Different seating chart.

```mermaid
graph TD
    M["THE MACHINE<br/>loop + queues + insertion rules + service rules"]
    M --> B["Browser configuration"]
    M --> N["Node configuration"]

    B --> B1["Task queues per source<br/>(timers, input, network, messages)"]
    B --> B2["Microtask queue<br/>(drain to empty after each task/callback)"]
    B --> B3["Rendering pipeline<br/>(rAF list, style, layout, paint — an opportunity, not a guarantee)"]
    B --> B4["postTask priority queues + yield continuations"]

    N --> N1["Phase carousel<br/>(timers, pending, poll, check, close)"]
    N --> N2["nextTick queue<br/>(drains before microtasks, between every callback)"]
    N --> N3["Microtask queue<br/>(same drain-to-empty rule as browser)"]
    N --> N4["Poll phase parks on I/O<br/>(timeout = nearest timer deadline)"]
```

**Both runtimes are the same four-part machine; only the queues and the service order differ.**

Notice what this buys you. The microtask queue is *literally the same component* in both configurations — same insertion rule (promise reactions, `queueMicrotask`), same service rule (drain to empty after every callback), same starvation failure mode. You learned it once, in rung 3, and it transferred to Node for free in rung 7. That's the test of a good model: components transfer.

### The placement procedure: absorbing any new API

New async APIs ship every year. The model absorbs them all with the same three questions:

1. **Which queue does it enqueue into?** (Insertion rule.)
2. **When is that queue serviced, and one-at-a-time or drain-to-empty?** (Service rule.)
3. **Can it starve, or be starved?** (Consequence of 2.)

Run the procedure on APIs you already know, to see it produce the right answers:

- `fetch(...).then(cb)` — the network response arrives as a *task* (networking task source); `cb` itself runs as a *microtask* when the promise settles. Two queues involved, and now you know why a `fetch` callback can never interleave into the middle of a running function but can jump ahead of a pending `setTimeout` handler once the response task has run.
- `MutationObserver` callback — microtask queue. Drains to empty, so it observes a *batch* of mutations after the current callback finishes, not one callback per mutation.
- `requestAnimationFrame` — not a task queue at all; a callback list run during the rendering steps. That's why it can't fire more often than frames are produced, and why it's the only place you're guaranteed to run just before paint.
- `setImmediate` (Node) — check-phase queue. Serviced right after poll, which is why it deterministically beats a `setTimeout(fn, 0)` scheduled *inside* an I/O callback: the carousel reaches check before it swings back around to timers.
- `scheduler.yield()` — inserts a *continuation* ahead of same-priority queued tasks. Question 3: it cannot be starved by same-priority work the way `setTimeout(0)` can.

Now run it on something you may never have touched — say a WebSocket `message` event, or `port.onmessage` from a worker. Question 1: message task source, so a task queue. Question 2: one task per turn, competing with other task sources. Question 3: a flood of messages can't starve microtasks (each message task gets its microtask drain after it), but it *can* crowd out rendering if each handler is long — which is rung 8's chunking discussion arriving on schedule.

Three questions, and any API — past or future — snaps into the frame.

```mermaid
flowchart TD
    A["New async API encountered"] --> Q1{"Which queue does it<br/>enqueue into?"}
    Q1 -->|"task source"| T["Task queue:<br/>one per loop turn,<br/>competes with other sources,<br/>rendering can happen between"]
    Q1 -->|"promise reaction /<br/>queueMicrotask /<br/>MutationObserver"| MT["Microtask queue:<br/>drains to empty after every callback,<br/>runs before next task and before paint"]
    Q1 -->|"rAF / rendering-adjacent"| R["Rendering steps:<br/>per rendering opportunity,<br/>just before style/layout/paint"]
    Q1 -->|"Node phase API<br/>(setImmediate, close, timers)"| P["Phase queue:<br/>serviced at its carousel stop"]
    Q1 -->|"nextTick"| NT["nextTick queue:<br/>before even microtasks"]
    T --> Q3{"Can it starve or be starved?"}
    MT --> Q3
    R --> Q3
    P --> Q3
    NT --> Q3
    Q3 --> DONE["You now know its ordering,<br/>its latency class,<br/>and its failure mode"]
```

**Any API is fully characterized by which queue it lands in and how that queue is serviced — three questions and you're done.**

### When the loop model is the wrong lens

The machine schedules *waiting* beautifully and *computing* terribly. Everything in this guide — tasks, microtasks, priorities, yielding — is about ordering work on **one thread**. Two situations break that frame:

**CPU-bound work.** If the job itself takes 400ms of pure computation, no scheduling trick shortens it. Chunking (rung 8) and `scheduler.yield()` (rung 9) keep the *loop responsive around* the work by slicing it, but the total compute is unchanged and the slicing adds overhead and code complexity. Scheduling reorders the line; it does not make any customer's order cook faster.

**True parallelism.** One loop can interleave a thousand waits, but it can only *run* one thing at a time. When you need two computations genuinely simultaneous, you need a second thread — which means a second loop.

The escape hatches are the same shape in both hosts:

- **Browser: Web Workers.** A worker is a separate thread with *its own event loop* — the same machine, instantiated again, minus the DOM and the rendering pipeline. Communication is by message passing (`postMessage`), which arrives — run the placement procedure — as a task on the receiving loop. No shared mutable state by default (`SharedArrayBuffer` is the deliberate, opt-in exception), so no data races; the cost is that messages are copied (structured clone) or explicitly transferred.
- **Node: `worker_threads`.** Same idea: each worker has its own libuv loop and its own V8 isolate, message passing via `MessagePort`. (Node's libuv *thread pool* — rung 6 — is different: it's how the runtime itself offloads fs/dns/crypto behind the scenes, not a place you run your JavaScript.)

The decision rule is worth stating precisely, because "just throw it on a worker" is as much a cargo cult as "just add a setTimeout":

- **Yield/chunk on the main loop** when the work is CPU-light per item, needs the DOM or must touch loop-local state, and your only problem is responsiveness between items.
- **Move to a worker** when the work is CPU-heavy in total, doesn't need the DOM, and the cost of copying/transferring its inputs and outputs is small next to the compute. A worker converts "long task jank" into "message latency", which is nearly always a better problem to have.
- **Neither** when the work is I/O-bound: the loop already handles a thousand concurrent waits on one thread — that's its whole job. Putting waiting on a worker buys nothing and adds messaging overhead.

> **Common misconception:** "Async/promises make JavaScript concurrent, so CPU-heavy work in a promise won't block." No. Promises schedule *callbacks*; they don't create threads. A promise chain doing heavy synchronous math inside a `.then` blocks the loop exactly as badly as the same math at top level — the microtask just moves *when* the blocking starts. Concurrency in JS is concurrency of *waiting*. For concurrency of *computing*, you need another loop on another thread: a worker.

### Debugging from traces: ordering bugs are queue bugs

With the machine in hand, real-world ordering bugs stop being spooky and become queue-identification exercises. Three archetypes cover most of what you'll meet:

**The promise/event race.** Symptom: code that awaits something and *then* attaches a listener occasionally misses the event. Model reading: the event arrived as a task; your listener attachment was deferred behind an `await` (a microtask *after* some task boundary); if the event's task ran in between, the notification is gone. The fix is an insertion-rule fix: attach the listener synchronously, before anything can yield to the task queue. The general lemma: *anything that must not miss a task-delivered signal must be installed before you return to the loop.*

**The starved health check (Node).** Symptom: a service's liveness probe times out under load though the process is alive. Model reading: the probe's socket data is delivered in the poll phase; something is preventing the carousel from reaching poll or is monopolizing turns between poll visits — a synchronous hot loop, a recursive `nextTick`, or an unbounded microtask cascade. Instrument with `perf_hooks.monitorEventLoopDelay` (rung 8): sustained high loop delay confirms the loop isn't turning. Then find the queue that refills itself and make it yield to a phase queue (`setImmediate`) instead of an intra-phase queue.

**The jank regression (browser).** Symptom: a release makes scrolling stutter. Model reading: rendering opportunities are being skipped or delayed, so either individual tasks got longer (long tasks in the Performance panel, `PerformanceObserver` with the `longtask` entry type) or the microtask drain after some task grew. In the trace, look at what sits between "task starts" and "next paint": a wide solid block is one long task (chunk it or move it to a worker); a comb of many small same-source tasks is a task-source flood (batch or debounce at the insertion point); heavy purple layout inside the block interleaved with your JS is forced synchronous layout (rung 5 — separate reads from writes).

The shared discipline: a trace tells you *when* code ran; the model tells you *which queue* it ran from; the bug is always in the gap between the queue something is on and the queue you assumed it was on.

### Designing a scheduling architecture on purpose

The final skill of the ladder: for a latency-sensitive app, decide — in advance, on paper — what runs on which queue at which priority, and know the failure mode of each alternative you rejected. Here is the worked example; the workflow section below generalizes it.

**The app:** a collaborative text editor in the browser. Concurrent demands: (a) keystrokes must echo locally with imperceptible latency; (b) remote edits stream in over a WebSocket, sometimes in bursts of hundreds when a peer reconnects; (c) syntax highlighting and spell-check recompute as text changes; (d) a full-document reindex for search runs occasionally; (e) autosave serializes state periodically.

Queue-by-queue assignment, with rejected alternatives:

- **Keystroke echo — input task + rAF for the visual write.** The input event handler (input task source — browsers prioritize it) updates the model synchronously and requests a frame; the DOM write happens in rAF, coalescing multiple keystrokes in one frame into one paint. *Rejected:* doing the DOM write directly in the handler — correct but forfeits coalescing; deferring model update to a microtask — pointless, same turn anyway.
- **Remote-edit bursts — batch in a buffer, apply with `postTask` at `user-visible`, yield inside.** Each WebSocket message task just appends to a buffer (cheap, never long); a scheduled applier drains the buffer in slices with `scheduler.yield()` between slices. *Rejected:* applying each edit in its message handler — a reconnect burst becomes hundreds of back-to-back tasks crowding out rendering (the comb-shaped trace); applying via microtasks — a burst becomes one giant drain that blocks paint entirely; `user-blocking` priority — competes with the user's own typing, inverting your actual priorities.
- **Highlighting — `postTask` at `user-visible`, chunked, `TaskController` to cancel.** It should feel prompt but must lose to typing; each new keystroke aborts the in-flight pass via `TaskController.abort()` and schedules a fresh one. *Rejected:* recomputing synchronously per keystroke — the classic typing-jank bug; a debounced `setTimeout` — workable fallback, but no priority semantics and no cancellation of a pass already running.
- **Reindexing — a Web Worker, full stop.** CPU-heavy, needs no DOM, tolerates message latency. Send the document (or better, incremental deltas) over `postMessage`; results come back as tasks. *Rejected:* `background` postTask on the main thread — even chunked, minutes of accumulated compute keep stealing turns from a busy loop; background priority means it may also barely ever run. This is the "wrong lens" boundary from earlier, met in the wild.
- **Autosave — idle-time trigger with a deadline fallback.** `requestIdleCallback` (or `background` postTask) to serialize when the loop is quiet, plus a hard timer so saves can't be postponed forever on a never-idle machine — the known failure mode of purely idle-scheduled work.

The takeaway isn't this specific table — it's that *every row names its queue, its priority, and the failure mode of the alternative*. That's what "designing the scheduling architecture" means. Latency classes map to queues: must-not-miss → synchronous or microtask; this-frame → rAF; soon-but-yielding → prioritized tasks; whenever → idle with a deadline; heavy → another thread.

## The workflow (copy this)

When you face a new runtime, API, bug, or design — one procedure, four branches:

**Branch A — New runtime or environment** (Deno, Bun, an embedded JS engine, service workers…):
1. Ask: what are its queues? (Read its docs looking *only* for queue vocabulary: tasks, microtasks, phases, priorities.)
2. Ask: what are its service rules? (One-per-turn or drain-to-empty? What order between queues? When does rendering/housekeeping happen?)
3. Sanity-check with a probe script: log from a timer, a promise, and the host's "immediate" primitive; confirm the order matches your drawn model.
4. You now have a configuration of the machine. File it next to browser and Node.

**Branch B — New API**: run the three placement questions (which queue → how serviced → starvation behavior). Verify with a five-line ordering probe against a known reference point (`Promise.resolve().then` and `setTimeout(0)` bracket most things).

**Branch C — Ordering bug from a trace**:
1. Reproduce and capture (DevTools Performance / `perf_hooks` + logging with queue-revealing markers).
2. For each participant in the race, write down which queue it was on — *from the code, not from assumption*.
3. Find the gap: the callback that was on a later-serviced queue than the author believed.
4. Fix at the insertion rule (enqueue elsewhere / earlier / synchronously), not by sprinkling delays until it passes — a timing fix without a queue diagnosis is a bug with a snooze button.
5. Verify: the failing interleaving is now impossible *by service-rule argument*, not just unobserved.

**Branch D — Scheduling design for a feature or app**:
1. List every workload with its latency class (must-not-miss / this-frame / prompt-but-yielding / eventual / heavy-compute).
2. Assign each to a queue + priority using the class-to-queue map from the design section.
3. For each assignment, write one sentence: "if I'd put this on X instead, the failure would be Y." If you can't name Y, you don't understand the assignment yet.
4. Identify anything CPU-heavy and DOM-free — that's worker territory; design its message protocol.
5. Instrument from day one: `longtask` observer or loop-delay monitor, so starvation regressions are caught by numbers, not by user complaints.

## Produce the artifact

Build your own **one-page unified model sheet** — the single artifact this whole guide has been assembling toward. On one page (markdown file, whiteboard photo, whatever you'll actually retrieve):

1. **Draw the machine** from memory: loop, queues, insertion rules, service rules. No peeking at this lesson.
2. **Instantiate it twice**: the browser column and the Node column, each listing its queues in service order, with the drain-to-empty queues marked distinctly from one-per-turn queues.
3. **Place fifteen APIs** on it, from memory, then verify each with a tiny probe script where you're unsure: `setTimeout`, `setInterval`, `.then`, `await` resumption, `queueMicrotask`, `MutationObserver`, `requestAnimationFrame`, `requestIdleCallback`, `postMessage`, `fetch` completion, `scheduler.postTask`, `scheduler.yield`, `setImmediate`, `process.nextTick`, an `fs` callback.
4. **Write the three placement questions** at the bottom as your absorption procedure for future APIs.
5. **Add the boundary note**: two sentences on when to leave the loop (CPU-heavy + DOM-free → worker) — so the sheet also says what it is *not* for.

Then stress-test it: take one ordering puzzle you found hard back at rung 4, and solve it using only your sheet. If the sheet wasn't sufficient, the sheet is missing a rule — fix the sheet, not the answer. That feedback loop is the artifact doing its job.

## Pitfalls

- **Keeping two separate models.** If browser and Node live in different mental drawers, every cross-environment ordering question (SSR code, isomorphic libraries, tests running in Node against code written for the browser) requires re-derivation. Force yourself to answer Node questions in browser vocabulary ("check phase is a task queue serviced after poll") until the merge is real.
- **Model without verification.** The unified model makes *predictions*; predictions can be checked in five lines. People who skip the probe script end up with a confidently-held wrong model — worse than no model, because it survives contact with bugs longer.
- **Treating workers as a scheduling tier.** A worker is not "the lowest priority queue" — it's a different machine. It doesn't participate in your loop's ordering at all; it converts ordering questions into message-protocol questions. Choosing between `background` postTask and a worker is choosing between *sharing the thread politely* and *leaving the thread*; they fail differently (starved turns vs. copy/transfer latency and state synchronization).
- **Fixing races with delays.** `setTimeout(fn, 50)` making a race "go away" means you've made the losing interleaving rarer, not impossible. If your fix doesn't change which queue something is on or when it's inserted, the race is still in the code.
- **Over-scheduling.** Not every app needs the collaborative-editor treatment. A form with a submit button does not need `postTask` priorities. The design workflow is for genuinely contended loops — many workloads, real latency requirements. Applying it everywhere is complexity without payoff; the skill includes knowing when the default (just write the code, tasks and microtasks as they come) is fine.
- **Forgetting the loop is per-thread, not per-program.** Each worker, each iframe (potentially), each Node worker thread has its *own* loop, own microtask queue, own everything. "The event loop" in a multi-worker program is a family of loops connected by message-passing tasks — draw them as separate machines or cross-thread ordering reasoning will silently go wrong.

## Terms used

- **Configuration (of the model):** a specific host's choice of queues, insertion rules, and service rules layered on the universal loop — e.g., "the browser configuration", "the Node configuration".
- **Insertion rule:** which queue a given API enqueues its callback into.
- **Service rule:** when and how a queue is drained — one item per loop turn (task queues, phases) vs. drain-to-empty (microtasks, nextTick), and the priority order among queues.
- **Latency class:** the responsiveness requirement of a workload (must-not-miss, this-frame, prompt-but-yielding, eventual, heavy-compute), used to pick its queue.
- **Web Worker / `worker_threads`:** host mechanisms for running JavaScript on another thread with its own event loop, communicating by message passing.
- **Structured clone:** the copying algorithm used when values are sent via `postMessage`; the reason worker messages don't share mutable state (transferables and `SharedArrayBuffer` are the explicit exceptions).
- **Message passing:** cross-loop communication where a sent value arrives as a task on the receiving loop's queue.
- **Forced synchronous layout:** making the browser compute layout mid-task by reading geometry after writing styles (from rung 5); shows up in traces as layout work interleaved inside a long task.
- **Loop delay monitoring:** measuring how late the loop services its queues (`perf_hooks.monitorEventLoopDelay` in Node, long-task observation in browsers) as a proxy for starvation.

## Going deeper

- **WHATWG HTML spec, "Event loops" processing model** — read it end-to-end once now that you have the model; it will read as a formalization of your sheet rather than as spec-ese.
- **Jake Archibald, "Tasks, microtasks, queues & schedules"** — revisit the interactive visualizations and predict every step before revealing; at rung 10 you should score perfectly and, more importantly, be able to *explain* each step with a service rule.
- **libuv design documentation** — the phases and the handle/request lifecycle from the loop's own perspective; useful for seeing exactly where "between every callback" nextTick/microtask draining is spliced in by Node above libuv.
- **The Prioritized Task Scheduling spec** (`scheduler.postTask` / `scheduler.yield`) — read with an eye to how it's specified *as task sources within the existing model*, which is itself a demonstration of this lesson's thesis.
- **Source of a userland scheduler** (React's scheduler package is the famous one): watch a production system build priority lanes, deadlines, and yielding out of nothing but the primitives from rungs 2–9.
- Sideways: **event loops outside JavaScript** — Python's `asyncio`, Rust's tokio. The vocabulary transfers (a reactor parking on I/O readiness, ready queues, run-to-completion callbacks/futures), which is the final proof that what you've learned is a systems-architecture pattern, not a JavaScript quirk.

## Check yourself

1. Name the four parts of the universal machine, and for each, give one browser-vs-Node difference that lives in that part.
2. A new API `thing.onReady(cb)` is announced. What three questions fully characterize its scheduling behavior, and what five-line experiment brackets it against known reference points?
3. Your teammate fixes a flaky "missed event" bug by wrapping the listener attachment in `setTimeout(fn, 100)` and the test goes green. Using queue vocabulary, explain what the actual bug likely was and why the fix is wrong even though the test passes.
4. You have a 3-second CPU-bound computation. Compare handling it with (a) chunking + `scheduler.yield()` on the main thread vs (b) a Web Worker: what does each fix, what does each cost, and what property of the work decides between them?
5. In the collaborative-editor design, why were remote-edit bursts buffered and applied via `postTask` slices instead of applied directly inside each WebSocket message handler — and what would the trace of the rejected design look like?

<details><summary>Answers</summary>

1. **Loop** (single thread, run-to-completion — same everywhere; difference: the browser's turn may end in rendering steps, Node's turn advances a phase carousel and may park in poll). **Queues** (browser: per-source task queues, microtasks, rAF list, postTask priorities; Node: phase queues, nextTick, microtasks). **Insertion rules** (e.g., `setImmediate` → check phase exists only in Node; rAF list exists only where there's rendering). **Service rules** (browser may pick among task queues by priority and renders between turns; Node drains nextTick *before* microtasks between every callback).
2. Which queue does it enqueue into? How is that queue serviced (one-per-turn vs drain-to-empty, and in what order relative to other queues)? Can it starve or be starved? Experiment: call it alongside `Promise.resolve().then(...)` and `setTimeout(..., 0)` (and `setImmediate`/`nextTick` in Node), log the order, and see where the callback lands relative to those brackets.
3. The event is delivered as a task; the listener was being attached after an `await`/deferral, so a task carrying the event could run before the attachment — a lost-signal race. The delay makes the attachment *usually* win, but nothing in the service rules prevents the bad interleaving; it's rarer, not impossible. Correct fix: attach the listener synchronously before returning to the loop (fix the insertion point, not the timing).
4. (a) fixes responsiveness *between* slices: input and rendering get turns; costs slicing overhead, code complexity, and the total compute still occupies the main thread's timeline. (b) removes the compute from the loop entirely, converting jank into message latency; costs copy/transfer of inputs/outputs and a message protocol, and forfeits DOM access during the work. Decider: total CPU weight and DOM dependence — heavy + DOM-free → worker; light-per-item or DOM-coupled → chunk and yield.
5. Applying directly means a reconnect burst becomes hundreds of consecutive message tasks, each with its own handler work — the loop services them back-to-back and rendering opportunities are crowded out, freezing the UI for the burst duration. Buffering makes each message task trivially cheap, and the postTask applier slices the real work with yields so paint and input interleave. The rejected design's trace: a dense comb of many small same-source tasks with no paints between them.

</details>

## TL;DR

- One machine: a loop + queues + insertion rules + service rules. Browser and Node are two *configurations* of it, not two models.
- The microtask queue is the identical component in both hosts — drain-to-empty after every callback; Node adds nextTick above it, the browser adds rendering steps after tasks.
- Any API is characterized by three questions: which queue → how serviced → can it starve or be starved.
- Verify placements with five-line probe scripts bracketed by `Promise.resolve().then` and `setTimeout(0)`; never trust an unverified model.
- Ordering bugs are queue-identification bugs: the callback was on a later queue than the author assumed. Fix the insertion point; delay-based fixes just make races rarer.
- The loop schedules *waiting*, not *computing*: CPU-heavy + DOM-free work belongs on a worker — a separate thread with its own loop, connected by message-passing tasks.
- Design scheduling architecture by latency class: must-not-miss → sync/microtask; this-frame → rAF; prompt-but-yielding → prioritized tasks with yields; eventual → idle + deadline; heavy → worker.
- Every queue assignment should come with the failure mode of its rejected alternative — if you can't name it, you don't understand the assignment.
- Each thread has its own complete loop; multi-worker programs are families of machines linked by message tasks.
- Instrument for starvation from day one (`longtask`, loop-delay monitoring) so regressions surface as numbers.
