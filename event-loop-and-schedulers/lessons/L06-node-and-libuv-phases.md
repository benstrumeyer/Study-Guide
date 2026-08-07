# Node.js and libuv Phases

> Node's event loop is a fixed carousel of phases run by libuv — and the poll phase is where it parks and sleeps until I/O arrives or a timer is about to fire.

**Tier:** 6/10 - Node.js & libuv Phases | **Lesson handle:** `node-and-libuv-phases`

## Intuition

Everything you've learned so far — one thread, a task queue, run-to-completion (rungs 1-4) — still holds in Node. What changes is the *shape of the rail*. The browser has, conceptually, one big rail of tasks plus rendering opportunities. Node has no rendering, no DOM, no frames to hit. What Node has instead is *I/O* — thousands of sockets, files, DNS lookups, timers — and its loop is built by a C library called **libuv**, which was written specifically to multiplex I/O efficiently.

So instead of "take one task from the queue, maybe render, repeat," Node's loop is a **carousel with fixed stops**. Every revolution, it visits the same stops in the same order: expired timers first, then some internal housekeeping, then the big one — **poll**, where it asks the operating system "did anything happen on any of my sockets or files?" — then a special stop called **check** (home of `setImmediate`), then close callbacks. Then it goes around again.

The single most important stop to internalize is **poll**, because poll is where Node does something the browser loop never visibly does: it *parks*. If there are no callbacks ready and no work pending, Node doesn't spin in a hot loop burning CPU. It tells the OS "wake me when a socket has data, or in at most N milliseconds" — where N is computed from the nearest timer deadline — and the process goes to sleep. This is why a Node server handling zero requests uses roughly zero CPU, and it's the heart of why the phase model exists at all.

Keep the carousel image: *timers → poll → check → close, around and around; poll is where it naps until I/O knocks or a timer alarm is about to ring.*

One scoping note before we start: Node also has `process.nextTick` and the promise microtask queue, which interleave *between* callbacks inside these phases. That interleaving is rung 7's whole subject. This rung is about the carousel itself — the phases and what each one drains.

## What's actually happening

### The loop lives in libuv, not V8

V8 is the JavaScript engine: it parses and executes your JS, manages the heap, runs the call stack. V8 has **no event loop**. It knows nothing about sockets, files, or timers. Node embeds V8 and pairs it with **libuv**, a C library that provides:

- the event loop itself (`uv_run`),
- cross-platform async I/O (epoll on Linux, kqueue on macOS, IOCP on Windows),
- a timer heap,
- a **thread pool** for operations that can't be done asynchronously at the OS level.

When you call `fs.readFile`, JavaScript hands the request to Node's C++ bindings, which hand it to libuv. Your JS callback is stored, the request is dispatched, and control returns to your script immediately. Later, when the work completes, libuv invokes the callback — from the appropriate *phase* of the loop. This is the same division of labor as the browser (engine runs JS; host provides the loop and the I/O), just with different machinery. Same skeleton, different host.

### The phase carousel

Each iteration of the loop (libuv calls one full revolution a "tick" of `uv_run`) visits these phases in order:

```mermaid
stateDiagram-v2
    [*] --> Timers
    Timers --> PendingCallbacks
    PendingCallbacks --> IdlePrepare
    IdlePrepare --> Poll
    Poll --> Check
    Check --> CloseCallbacks
    CloseCallbacks --> Timers : loop still has work
    CloseCallbacks --> [*] : nothing keeping loop alive
    Timers : Timers — run callbacks of expired setTimeout / setInterval
    PendingCallbacks : Pending callbacks — deferred system-level callbacks (e.g. some TCP errors)
    IdlePrepare : Idle / prepare — libuv-internal bookkeeping
    Poll : Poll — pull new I/O events, run their callbacks, PARK here when idle
    Check : Check — run setImmediate callbacks
    CloseCallbacks : Close callbacks — e.g. socket.on('close')
```

**Caption: one loop revolution visits fixed stops in a fixed order — and only exits when nothing (no handle, no request, no timer) is keeping it alive.**

What each phase actually drains:

- **Timers.** libuv keeps timers in a min-heap keyed by due time. This phase runs the callbacks of every timer whose deadline has passed. Note the rung-2 rule still applies: the delay is a *minimum*. A `setTimeout(fn, 100)` fires in the first timers phase that occurs at-or-after 100ms — if the loop was stuck in a slow poll callback for 300ms, your timer is 200ms late.
- **Pending callbacks.** Runs certain system-level callbacks deferred from the previous iteration — mostly obscure cases like some TCP error callbacks. You will almost never reason about this phase; know it exists so the list is complete.
- **Idle / prepare.** Internal to libuv. Not addressable from JS.
- **Poll.** The heart. Two jobs: (1) compute how long it may block, then ask the OS for I/O events (via epoll/kqueue/IOCP), sleeping up to that long; (2) run the callbacks for whatever I/O completed — incoming socket data, completed file reads handed back from the thread pool, accepted connections. Poll callbacks run until the poll queue is exhausted (subject to internal caps so one flood can't monopolize forever).
- **Check.** Runs all `setImmediate` callbacks queued so far. This phase exists precisely so you can say "run this right after poll finishes, before the loop goes around again."
- **Close callbacks.** Runs `'close'` events for handles torn down abruptly, e.g. `socket.destroy()`.

### The poll timeout — how Node decides how long to nap

Before blocking in poll, libuv computes a timeout. The logic, simplified:

- If there are `setImmediate` callbacks queued → timeout is **0** (don't sleep; we must reach the check phase promptly).
- Else if there are timers → timeout is **time until the soonest timer deadline** (sleep, but wake up in time to run it).
- Else if there are pending I/O requests or active handles → timeout is **infinite** (sleep until the OS reports an event).
- Else → there is nothing left; the loop exits and the process ends.

```mermaid
flowchart TD
    A[Entering poll phase] --> B{setImmediate queued?}
    B -- yes --> C[Poll with timeout 0 - grab any ready I/O, then move on to check]
    B -- no --> D{Any active timers?}
    D -- yes --> E[Block up to: soonest timer deadline - now]
    D -- no --> F{Active handles or pending requests?}
    F -- yes --> G[Block indefinitely until OS reports I/O]
    F -- no --> H[Nothing to wait for - loop exits, process ends]
```

**Caption: the poll timeout is derived from what else is waiting — immediates force a zero timeout, timers cap the nap, and nothing-at-all ends the process.**

This flowchart quietly explains two everyday observations. First, why an idle server costs ~0% CPU: it's blocked in the OS poll call with an infinite timeout. Second, why a plain script exits when it's done: no handles, no requests, no timers → the loop's alive-check fails and `uv_run` returns.

### Handles and requests — what keeps the loop alive

libuv distinguishes **handles** (long-lived objects: a listening TCP server, an open socket, an interval timer) from **requests** (one-shot operations: a file read, a DNS lookup, a write). The loop keeps spinning as long as there is at least one *active* handle or pending request. `server.listen()` creates an active handle — that's the entire reason your HTTP server process doesn't exit after the last line of your script runs.

You can opt a handle out of this accounting with **`unref()`**: an unref'd timer or socket still works, but it no longer *keeps the process alive by itself*. Classic use: a periodic metrics flush that shouldn't stop your CLI tool from exiting. `ref()` reverses it. When you see a process that "won't exit," the question is always: *which active handle is still referenced?* (Tools: `process.getActiveResourcesInfo()` in modern Node.)

### The thread pool vs OS async I/O

A crucial subtlety: **not all async work travels the same road.**

- **Network I/O** (sockets, TCP/UDP, pipes) uses the OS's native async notification mechanism — epoll, kqueue, IOCP. No threads involved; one thread can watch tens of thousands of sockets. This is libuv's home turf.
- **File I/O, DNS lookups via `dns.lookup`, and CPU-heavy crypto/zlib functions** (e.g. `crypto.pbkdf2`, `zlib.gzip` async forms) run on libuv's **thread pool** — a small pool of worker threads (default size 4, adjustable via the `UV_THREADPOOL_SIZE` environment variable) — because portable non-blocking file APIs are historically unreliable across operating systems, and because hashing is just CPU work with no OS event to wait on.

Either way, *completion* is delivered back to the main thread and your JS callback runs on the main thread, from the poll phase. The thread pool never runs your JavaScript.

| | OS async I/O | libuv thread pool |
|---|---|---|
| Used for | sockets, TCP/UDP, pipes | `fs.*`, `dns.lookup`, async `crypto`/`zlib` |
| Mechanism | epoll / kqueue / IOCP readiness events | worker thread does blocking call, signals main thread |
| Concurrency limit | effectively "as many fds as the OS allows" | pool size (default 4) |
| Failure mode | slow callbacks stall the loop | pool exhaustion: 4 slow `pbkdf2` calls queue the 5th behind them |
| Runs your JS? | no — callback runs on main thread | no — callback runs on main thread |

**Caption: two roads into the poll phase — sockets ride OS event notification, file/DNS/crypto work rides a small thread pool whose default size of 4 is a real bottleneck.**

That "concurrency limit" row is a genuine production gotcha: fire off five slow `crypto.pbkdf2` calls concurrently and the fifth doesn't even *start* until one of the first four finishes, because the pool has only 4 threads by default. People misdiagnose this as "the event loop is blocked" when the loop is actually fine — the *pool* is saturated.

> **Common misconception:** "Node is single-threaded." The *JavaScript* is single-threaded — your callbacks never run concurrently with each other. But the process is not: libuv's thread pool (and V8's own GC helpers) are real threads doing real work in parallel. The correct sentence is: *Node runs your JS on one thread and farms out certain I/O and CPU work to helper threads, delivering completions back to that one thread.*

### setImmediate vs setTimeout(0): the famous ambiguity

Now the classic interview question, which the phase model answers completely.

**At top level** (in the main script, not inside an I/O callback):

```js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
// order is NONDETERMINISTIC — run it repeatedly and both orders appear
```

Why? `setTimeout(fn, 0)` is clamped to a minimum of 1ms in Node. When the main script finishes and the loop starts its first revolution, it enters the **timers** phase and asks: "has at least 1ms elapsed since that timer was scheduled?" If the process startup work happened to take ≥1ms (it often does, but not always), the timer is due and runs first. If the machine was fast and less than 1ms has passed, the timers phase finds nothing due, the loop proceeds to poll (empty) and then check — and `immediate` wins. The outcome depends on machine speed and load. Nondeterministic by construction.

**Inside an I/O callback**, the ambiguity vanishes:

```js
const fs = require('fs');
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
// ALWAYS: immediate, then timeout
```

Why? Your callback is running *in the poll phase*. From poll, the next stop on the carousel is **check** — where `setImmediate` lives. The timers phase doesn't come around until the *next* revolution. So `immediate` always fires first. Position on the carousel determines order; no clock races involved.

This is the general reasoning move for all Node ordering questions at the phase level: **ask "which phase am I standing in right now?" and then walk the carousel forward.**

### One request, end to end

Here's an HTTP server that reads a file for each request — the whole model in one trace:

```mermaid
sequenceDiagram
    participant OS as OS (epoll/kqueue)
    participant MainLoop as Main thread (libuv loop + V8)
    participant Pool as Thread pool worker

    Note over MainLoop: poll phase — parked, blocked in OS wait
    OS->>MainLoop: socket readable (HTTP request arrived)
    MainLoop->>MainLoop: run request handler (JS, run-to-completion)
    MainLoop->>Pool: fs.readFile dispatched to pool
    Note over MainLoop: handler returns — loop continues: check, close, timers, back to poll (parked again)
    Pool->>Pool: blocking read() on worker thread
    Pool-->>MainLoop: read complete — wake the poll phase
    MainLoop->>MainLoop: run readFile callback (JS) — res.end(data)
    MainLoop->>OS: async socket write of the response
    Note over MainLoop: back to parked in poll — ~0% CPU until the next event
```

**Caption: the main thread never blocks on the file — it parks in poll, a pool thread does the blocking read, and the completion wakes the loop, which runs your callback on the main thread.**

Trace the two roads: the socket event arrives via OS async I/O; the file read takes the thread-pool road; both completions funnel back into the poll phase on the single JS thread. Meanwhile, if a timer had been due, the timers phase would have gotten its turn each revolution — the file read can't delay a timer *except* by however long its callback runs, because callbacks still run to completion (rung 1 never stops applying).

## The workflow (copy this)

When you need to predict or debug ordering/liveness in Node at the phase level:

1. **Locate yourself on the carousel.** Which phase is the currently-running callback executing in? Main script = "before the first revolution." `setTimeout` callback = timers. I/O callback = poll. `setImmediate` callback = check. `'close'` handler = close.
2. **Walk forward, never backward.** From poll, check comes before next-revolution timers. From timers, poll comes before check of *this* revolution. Write the phase sequence out if the puzzle has more than two callbacks.
3. **Classify each async call by destination phase.** `setTimeout`/`setInterval` → timers (min 1ms clamp). I/O completions → poll. `setImmediate` → check. `'close'` events → close callbacks. (Promises and `nextTick` interleave between callbacks — park that until rung 7.)
4. **Classify each I/O by road.** Socket → OS async, effectively unlimited concurrency. `fs`/`dns.lookup`/async `crypto`/`zlib` → thread pool, default 4 lanes. If a "why is this async call slow to start" mystery involves the second group, suspect pool saturation before loop blockage.
5. **For liveness questions ("why won't it exit" / "why did it exit"), audit handles.** List active handles and pending requests (`process.getActiveResourcesInfo()`); anything referenced keeps the loop alive; `unref()` what shouldn't.
6. **Verify empirically.** Node ordering claims are cheap to test: write a 10-line script, run it 20 times, look at the distribution. If an ordering is nondeterministic, you'll see both orders; if the phase model says it's fixed, you'll see one.

## Produce the artifact

Write and run `phases-lab.js` — a single script that demonstrates the three signature behaviors of this rung. Predict every line of output *before* running it, using the workflow above.

```js
// phases-lab.js — run with: node phases-lab.js (run it at least 10 times)
const fs = require('fs');

// (1) Top-level race: nondeterministic order
setTimeout(() => console.log('A: top-level setTimeout(0)'), 0);
setImmediate(() => console.log('B: top-level setImmediate'));

// (2) Inside an I/O (poll-phase) callback: deterministic order
fs.readFile(__filename, () => {
  console.log('C: poll phase — readFile callback');
  setTimeout(() => console.log('D: setTimeout(0) from poll'), 0);
  setImmediate(() => console.log('E: setImmediate from poll'));
});

// (3) unref: this timer works only if something else keeps the loop alive
const t = setTimeout(() => console.log('F: unref-ed timer (you may never see me)'), 500);
t.unref();
```

Your prediction should be: A/B in either order across runs; C always before D and E; **E always before D** (poll → check → next-revolution timers); F usually never prints, because once A-E are done no *referenced* handle remains and the loop exits before the 500ms deadline. Then confirm: run it in a loop (`for i in $(seq 1 20); do node phases-lab.js; echo ---; done` in bash) and check that A/B flips between runs while E-before-D never does. Finally, comment out `t.unref()` and observe F appear and the process live for the extra half second. If all three observations match your predictions, you own this rung's model.

## Pitfalls

- **Treating `setImmediate` as "sooner" than `setTimeout(0)` universally.** It's guaranteed sooner only when scheduled from the poll phase (I/O callbacks). At top level it's a coin flip. Never build logic on the top-level order.
- **"Node is single-threaded" as an absolute.** Your JS is; the process isn't. Thread-pool saturation (default 4 threads) is a distinct failure mode from a blocked event loop, with different fixes (raise `UV_THREADPOOL_SIZE`, batch the work, or move it to `worker_threads`) — diagnose which one you actually have.
- **Assuming `fs` is "async like sockets."** File I/O is thread-pool work: a blocking read on a helper thread. Heavy parallel file traffic queues behind the pool, and the delay shows up as "async call took ages to even start."
- **Forgetting timers are minimums here too.** A long-running poll callback delays the next timers phase; `setInterval` under load doesn't fire every N ms, it fires *no sooner than* each N ms boundary the loop can reach.
- **Zombie processes from forgotten handles.** An open server, a live `setInterval`, an un-destroyed socket — any referenced handle keeps the process alive. Audit with `process.getActiveResourcesInfo()`; `unref()` deliberately, not reflexively.
- **Misfiling `process.nextTick` and promises into a phase.** They are not phases and don't belong on the carousel diagram; they drain between callbacks. Using this rung's model to predict their order will give wrong answers — that's rung 7.
- **Blocking in a poll callback and blaming libuv.** If a request handler does 200ms of synchronous JSON parsing, everything — timers, other sockets, immediates — waits. Run-to-completion is still the law; the carousel only turns between callbacks.

## Terms used

- **libuv** — the C library providing Node's event loop, async I/O abstraction, timers, and thread pool.
- **Phase** — one fixed stop in a loop revolution (timers, pending callbacks, idle/prepare, poll, check, close callbacks), each draining its own queue.
- **Poll phase** — the phase that waits for and processes I/O events; where the loop blocks (naps) when idle.
- **Poll timeout** — the computed maximum time poll may block, derived from queued immediates (0), the soonest timer deadline, or infinity.
- **Check phase** — the phase that runs `setImmediate` callbacks, immediately after poll.
- **`setImmediate`** — schedules a callback for the check phase of the current or next revolution.
- **Handle** — a long-lived libuv object (server, socket, interval); active referenced handles keep the loop alive.
- **Request** — a one-shot libuv operation (file read, DNS lookup) that keeps the loop alive until it completes.
- **`unref()` / `ref()`** — opt a handle out of / back into the "keeps the process alive" accounting.
- **Thread pool** — libuv's worker threads (default 4) for file I/O, `dns.lookup`, and async crypto/zlib; never runs your JS.
- **epoll / kqueue / IOCP** — the OS-native async I/O notification mechanisms libuv wraps (Linux / macOS / Windows respectively).
- **Timer clamp** — Node clamps `setTimeout(fn, 0)` to a minimum of 1ms, which is what makes the top-level race possible.

## Going deeper

- **libuv design overview** (docs.libuv.org → "Design overview") — the canonical description of handles, requests, the loop's alive-check, and the I/O loop structure. Short and precise; read it once.
- **Node.js official guide: "The Node.js Event Loop, Timers, and process.nextTick()"** (nodejs.org docs) — the source of the phase diagram this lesson is built on, including the setImmediate/setTimeout discussion.
- **Node.js guide: "Don't Block the Event Loop (or the Worker Pool)"** — the production-oriented sequel: which core APIs use the pool, and how to think about both kinds of saturation. Bridges directly into rung 8.
- `uv_run` source in the libuv repo (`src/unix/core.c` / `src/win/core.c`) — the loop is a surprisingly readable ~40-line while-loop calling each phase in order; seeing it demystifies everything.
- Experiment: set `UV_THREADPOOL_SIZE=1`, fire four concurrent `crypto.pbkdf2` calls, and time them — watch them serialize. Then set it to 8 and watch them parallelize. Nothing teaches the pool like starving it.

## Check yourself

1. Name the loop phases in order, and state which queue each of the three you'll use daily (timers, poll, check) drains.
2. A script calls `setTimeout(fn, 0)` and `setImmediate(gn)` at top level. Why is the order nondeterministic — and what single change to *where* they're scheduled makes it deterministic, and why?
3. How does libuv decide how long to block in the poll phase? Give the three main cases.
4. Your server's `crypto.pbkdf2` calls sometimes take 10x longer to *begin* executing under load, yet event-loop delay metrics look healthy. What's the likely cause and two possible fixes?
5. A CLI tool finishes its work but the process won't exit. What is the loop waiting on, mechanically, and what two tools/APIs help you find and fix it?

<details><summary>Answers</summary>

1. Timers → pending callbacks → idle/prepare → poll → check → close callbacks. Timers drains expired `setTimeout`/`setInterval` callbacks; poll drains completed I/O callbacks (and is where the loop blocks when idle); check drains `setImmediate` callbacks.
2. `setTimeout(0)` is clamped to 1ms, so when the first revolution reaches the timers phase, whether the timer is "due" depends on whether ≥1ms of process startup has elapsed — a machine-speed race. Scheduling both from inside an I/O callback makes it deterministic (`setImmediate` first): the callback runs in the poll phase, and check comes next on the carousel, while timers must wait for the next revolution.
3. If any `setImmediate` callbacks are queued: timeout 0. Else if timers exist: block until the soonest timer's deadline. Else if active handles/pending requests exist: block indefinitely until the OS reports I/O. (If none of these: the loop exits.)
4. Thread-pool saturation: `pbkdf2` runs on libuv's pool (default 4 threads), so a fifth concurrent call queues until a thread frees — the event loop itself is idle, so loop-delay metrics stay clean. Fixes: raise `UV_THREADPOOL_SIZE`, or move the hashing to `worker_threads` (or reduce concurrency/batch it).
5. A referenced active handle or pending request is keeping `uv_run`'s alive-check true — e.g. a live interval, an open server or socket. Use `process.getActiveResourcesInfo()` to enumerate active resources, then close the handle or `unref()` it if it shouldn't hold the process open.

</details>

## TL;DR

- Node's loop lives in **libuv**, not V8 — V8 runs JS, libuv runs the carousel and the I/O.
- Each revolution: **timers → pending → idle/prepare → poll → check → close**, in fixed order.
- **Poll** is where the loop parks: it blocks in the OS with a timeout computed from queued immediates (0), the nearest timer deadline, or forever if only I/O is pending.
- The loop exits when no **referenced active handle or pending request** remains; `unref()` opts a handle out of that accounting.
- **`setImmediate` = check phase.** From inside an I/O (poll) callback it always beats `setTimeout(0)`; at top level the order is a 1ms-clamp coin flip.
- Two I/O roads: sockets ride **OS async notification** (epoll/kqueue/IOCP, ~unlimited); `fs`/`dns.lookup`/async crypto/zlib ride the **thread pool** (default 4 threads — a real bottleneck).
- The thread pool never runs your JavaScript; all callbacks run on the one main thread, mostly from the poll phase.
- Run-to-completion still rules: a slow callback in any phase stalls the whole carousel.
- To solve any phase-ordering puzzle: locate your current phase, walk the carousel forward.
- `process.nextTick` and promises are **not phases** — they interleave between callbacks (next rung).
