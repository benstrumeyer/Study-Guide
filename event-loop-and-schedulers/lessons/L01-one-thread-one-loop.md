# One Thread, One Loop
> JavaScript runs your code on a single thread, one job at a time, to completion — and the event loop is the simple machine that feeds it the next job.

**Tier:** 1/10 - One Thread, One Loop | **Lesson handle:** `one-thread-one-loop`

## Intuition

JavaScript is one chef in one kitchen. The event loop is the ticket rail he pulls orders from, one at a time, and he never abandons a dish halfway.

Take that seriously for a second, because everything in this guide falls out of it:

- **One chef.** There is exactly one cook. Two orders never get cooked simultaneously. If the chef is searing a steak, the soup order sits on the rail untouched.
- **One ticket at a time.** The chef pulls a ticket, cooks the *entire* dish, plates it, and only then looks at the rail again. He does not get halfway through the steak, wander over to start the soup, and come back. Ever.
- **The rail never interrupts him.** New tickets can arrive while he's cooking — a waiter clips them to the rail — but nothing yanks the pan out of his hands. The tickets wait.

This is the whole model at rung 1: **a loop that takes a job, runs it to completion, and repeats.** No queues-of-queues yet, no microtasks, no rendering, no Node phases. Those are all refinements of *which ticket gets pulled next*. The chef himself never changes.

Why does JavaScript work this way when nearly every other mainstream runtime hands you threads? Because the language was born inside a document — a web page — where dozens of independent scripts poke at one shared mutable structure (the DOM). If two threads could touch the DOM at once, every web page would need locks, and every web developer would need to understand data races. Instead, the designers made a harder-to-misuse bargain: *you only ever run alone, but you must finish quickly and give the thread back.* Concurrency in JavaScript is not "many things running at once" — it is "many things *waiting* at once, while one thing runs."

The rest of this lesson makes that bargain precise: what the single thread actually is, what the call stack does, what "run to completion" guarantees you, the crucial difference between *blocking* and *waiting*, and where the engine ends and the host begins.

## What's actually happening

### The call stack: where "now" lives

When JavaScript runs code, it tracks *where it is* with a **call stack** — a plain last-in-first-out stack of frames, one frame per function invocation currently in progress.

```js
function toppings() {
  return ["cheese"];
}
function makePizza() {
  const t = toppings();   // push toppings() on top of makePizza()
  return { crust: "thin", t };
}
makePizza();               // push makePizza()
```

When `makePizza()` is called, a frame for it is pushed. When it calls `toppings()`, a frame for `toppings` is pushed *on top*. When `toppings` returns, its frame pops; when `makePizza` returns, its frame pops. When the stack is empty, the current job is finished.

Two consequences matter enormously:

1. **The stack is the definition of "busy."** As long as any frame is on the stack, JavaScript is mid-job and nothing else can run. Not a click handler, not a timer callback, not a network response handler. They all wait for the stack to hit empty.
2. **The stack is finite.** Recurse without a base case and you get the famous `RangeError: Maximum call stack size exceeded` — the stack literally ran out of room for frames. (That's a *stack overflow*, a different failure from an infinite `while` loop, which never grows the stack but never empties it either. Both freeze you; only one throws.)

### Run-to-completion: the guarantee you build on

**Run-to-completion** means: once a job starts executing, it runs until the stack is empty. No other JavaScript in the same realm preempts it partway.

This is a *guarantee*, and it's worth stating what it buys you, because developers coming from threaded languages underrate it:

```js
let balance = 100;

function withdraw(amount) {
  if (balance >= amount) {     // check...
    balance = balance - amount; // ...then act
  }
}
```

In a preemptively threaded world, this is a classic data race: two threads can both pass the `if` check before either performs the subtraction, and you've double-spent. In JavaScript, `withdraw` cannot be interrupted between the check and the act by any other JavaScript. Within one synchronous job, **your view of memory is private and consistent**. You never need a mutex to protect a plain variable from another callback. Whole categories of bugs — torn reads, check-then-act races within a function, lock ordering deadlocks — simply do not exist at this level.

(The races JavaScript *does* have live between jobs, not within them: two async operations completing in an unexpected order. That's rung 4+ territory. The point here is the atomicity of one synchronous job.)

The price of the guarantee is its mirror image: **if your job takes 3 seconds, the thread is unavailable for 3 seconds.** No clicks are handled. No animations advance. In a browser, the page is frozen — this is exactly why an accidental infinite loop hangs the tab, and why the browser eventually offers to kill the "unresponsive" page. The loop isn't broken; it's dutifully waiting for your one job to finish, as promised, forever.

### The loop itself

Strip away every refinement and the event loop is honestly this:

```
loop forever:
  wait until a job is available
  take one job
  run it to completion (stack fills, stack empties)
```

Jobs come from somewhere — a script tag finishing parsing, a user clicking, a timer firing, data arriving on a socket. At this rung, don't worry about how those jobs are ordered or prioritized (that's rungs 2–7). Just internalize the shape: **jobs are queued from the outside; the loop consumes them one at a time from the inside.**

```mermaid
flowchart TD
    A[Wait: is a job available?] -->|yes| B[Take ONE job]
    B --> C[Run it: frames push and pop on the call stack]
    C --> D{Call stack empty?}
    D -->|no - still executing| C
    D -->|yes - job complete| A
    E[Click / timer fires / data arrives] -.->|host queues a job, never interrupts| A
```

**The loop only ever picks up new work when the call stack is empty — outside events queue jobs, they never preempt the running one.**

### Engine vs host: who does what

Here's the division of labor people get wrong constantly. **JavaScript, the language, has no event loop.** Open the ECMAScript spec and you'll find the call stack (as "execution contexts") and, in modern editions, a bare notion of job queues — but no `setTimeout`, no DOM events, no file I/O, no loop implementation. All of that belongs to the **host**.

- The **engine** (V8 in Chrome and Node, SpiderMonkey in Firefox, JavaScriptCore in Safari) executes JavaScript: parses it, compiles it, manages the stack and the heap, runs your functions.
- The **host** (the browser, or Node.js) embeds the engine and surrounds it with everything else: the event loop implementation, timers, networking, the DOM or the filesystem, and the machinery that says *when* to hand the engine a job.

The chef metaphor extends cleanly: the engine is the chef's hands and knife skills. The host is the entire rest of the restaurant — the waiters taking orders, the ticket rail, the kitchen timers, the phone for delivery orders. The chef never answers the phone. A waiter (host) does, writes a ticket, and clips it to the rail. The chef just cooks whatever ticket he pulls next.

This is why the same engine (V8) can sit inside two hosts with different loops: the browser's loop is specified by the WHATWG HTML spec; Node's loop is implemented by a C library called libuv (rung 6). Same chef, different restaurants, different ticket-rail rules.

```mermaid
flowchart TD
    subgraph HOST["Host (browser or Node.js)"]
        LOOP[Event loop - pulls next job]
        TIMERS[Timers]
        NET[Network / IO]
        UI[DOM events / OS events]
        subgraph ENGINE["Engine (e.g. V8)"]
            STACK[Call stack]
            HEAP[Heap - objects and closures]
        end
    end
    TIMERS -->|job ready| LOOP
    NET -->|job ready| LOOP
    UI -->|job ready| LOOP
    LOOP -->|run this job| STACK
```

**The engine only knows how to run JavaScript; the host owns the loop, the timers, and the I/O, and decides which job the engine runs next.**

### Blocking vs waiting: the distinction the whole platform is built on

This is the deepest idea at this rung. Two superficially similar sentences:

1. "This code takes 2 seconds because it's *computing* for 2 seconds."
2. "This code takes 2 seconds because it's *waiting* for something for 2 seconds."

In a naive synchronous world, both occupy the thread for 2 seconds. But they are fundamentally different, and the event-loop architecture exists to exploit the difference.

**Blocking** is the thread doing work (or synchronously refusing to yield): a huge loop, parsing a giant JSON string, a synchronous `while (Date.now() < deadline) {}` spin. The chef's hands are genuinely full. Nothing can make this cheaper; the only fixes are doing less work, doing it in chunks (rung 8), or doing it on another thread entirely (rung 10).

**Waiting** is the passage of time or the pendency of I/O: a timer that hasn't fired, a network response in flight, a user who hasn't clicked yet. Crucially, *waiting requires zero JavaScript execution.* The network card and the OS handle bytes arriving. The clock ticks by itself. The user's finger needs no CPU.

The event-loop model's entire trick is: **never spend the thread on waiting.** Instead of "call the server and stand there until it answers," you say "here's a function — hand it to me as a job when the answer arrives" and *return*, emptying the stack, letting the loop serve other jobs. The chef doesn't stand at the oven watching the bread; he sets the kitchen timer (host!), cooks other tickets, and the timer's ring becomes a new ticket on the rail.

This is how one thread juggles a thousand simultaneous network connections: at any instant it's *running* at most one callback, while the other 999 connections are just entries in the host's bookkeeping, costing no thread at all. Many things waiting at once; one thing running.

The classic demonstration that JavaScript's `setTimeout` waits *without* blocking — and that a synchronous loop blocks *everything*, including timers:

```js
console.log("A");

setTimeout(() => console.log("C"), 100); // host starts a 100ms clock; we do NOT wait here

const start = Date.now();
while (Date.now() - start < 2000) {}     // block the one thread for 2 full seconds

console.log("B");
// Output: A, B (after ~2s), then C — immediately after B, ~1.9s "late"
```

The timer *expired* at the 100ms mark — the host's clock kept ticking while we blocked — but its callback is a job, and jobs only run when the stack empties. The loop couldn't serve it until our 2-second job finished. This one example contains the whole rung: run-to-completion (the `while` loop can't be interrupted), blocking vs waiting (the timer waited for free; the loop blocked expensively), and host vs engine (the host tracked the clock while the engine was busy).

```mermaid
sequenceDiagram
    participant S as Script (job 1)
    participant L as Event loop
    participant H as Host timer
    S->>S: log "A"
    S->>H: setTimeout(cb, 100) - start clock, return immediately
    Note over H: clock ticks on its own,<br/>no thread needed
    S->>S: while-loop blocks the thread ~2000ms
    H-->>L: (at ~100ms) timer expired, cb queued as a job
    Note over L: job waits - stack is not empty
    S->>S: log "B"
    S-->>L: job 1 complete, stack empty
    L->>L: run queued job: log "C"
```

**The host's clock ran concurrently with your code for free, but the callback — being JavaScript — had to wait its turn for the one thread.**

> **Common misconception:** "JavaScript is single-threaded, so nothing happens concurrently." False — *your JavaScript* runs on one thread, but the host is furiously concurrent underneath: browsers and Node use OS facilities and internal threads for network I/O, timers, DNS, and (in browsers) parsing, rendering and compositing. The single-threaded part is only the execution of your callbacks. That's why ten `fetch`es genuinely proceed in parallel even though their `.then` handlers will run strictly one at a time. "Single-threaded" describes the chef, not the restaurant.

### Why an infinite loop freezes the page

Now the opening question answers itself mechanically. `while (true) {}` in a browser:

1. The running job never empties the stack — run-to-completion means the loop must let it finish, and it never finishes.
2. Every click, scroll, and keypress gets queued as a job by the host... behind a job that will never end.
3. In many browsers, rendering work for that page is also driven from the same thread as its JavaScript, so the page can't even repaint — frozen pixels, spinning cursor.
4. Eventually the browser's *separate* browser-process UI (which is not on your page's thread — the tab froze, not the whole browser) offers to kill the page.

Same reasoning explains the subtler production version: not `while(true)`, but a 900ms JSON parse, which makes every click feel sticky. Blocking is a spectrum; the freeze is just its far end. Rung 8 is entirely about the middle of that spectrum.

## The workflow (copy this)

When you hit "the page/process is frozen or janky" or "my callback runs later than I expected," walk this ladder:

1. **Ask: is the thread blocking or waiting?** Frozen UI + CPU pegged = blocking (a job won't finish). Frozen-ish UI + CPU idle = you're waiting on something that hasn't queued a job yet (network, timer, user). The fix strategies are completely different — this fork is step one, always.
2. **Find the job that owns the stack.** In the browser: DevTools → Performance → record → look for one long solid block on the main-thread flame chart; the widest frame at the bottom is the job, the frames above it tell you what it's doing. In Node: if the process ignores signals/requests but burns CPU, the loop is stuck inside one job.
3. **Read the code as jobs, not as lines.** Take the suspect file and mentally split it: "this synchronous run is one job; this callback is a separate future job." Any `while`/`for` whose bound depends on input size is a blocking risk inside its job.
4. **Verify the model with a probe.** Drop in a heartbeat: `setInterval(() => console.log("beat", Date.now()), 250)`. Smooth beats = loop is healthy, your problem is waiting-shaped. Beats that stall for seconds = something is blocking; the stall duration is the length of the offending job.
5. **State the fix in loop vocabulary.** "This job is too long → shrink it / split it (rung 8) / move it off-thread (rung 10)" or "this job runs later than expected → its queue position is the issue (rungs 2–4)." If you can't phrase the fix this way, you haven't found the problem yet.

## Produce the artifact

Build a tiny HTML page that makes the single thread *visible*. Keep it; you'll reuse it in rungs 2, 3, 5, and 8 as a test bench.

Create `loop-lab.html`:

```html
<!doctype html>
<meta charset="utf-8">
<title>loop lab</title>
<button id="click">Click me</button>
<button id="block">Block 3s</button>
<button id="wait">Wait 3s (timer)</button>
<pre id="log"></pre>
<script>
  const log = (msg) =>
    (document.getElementById("log").textContent +=
      `${(performance.now() / 1000).toFixed(2)}s  ${msg}\n`);

  document.getElementById("click").onclick = () => log("clicked!");

  document.getElementById("block").onclick = () => {
    log("blocking start");
    const end = performance.now() + 3000;
    while (performance.now() < end) {} // one job, 3s, owns the thread
    log("blocking end");
  };

  document.getElementById("wait").onclick = () => {
    log("waiting start");
    setTimeout(() => log("waiting end"), 3000); // host clock; thread is free
  };

  // heartbeat: proves whether the loop is alive
  setInterval(() => log("beat"), 500);
</script>
```

Run the experiments and predict each outcome *before* clicking:

1. **Baseline:** watch the heartbeat tick every ~0.5s. That's the loop serving small jobs promptly.
2. **Wait 3s:** click it, then spam "Click me." Clicks log instantly, beats continue, and "waiting end" arrives ~3s later. Waiting costs the thread nothing.
3. **Block 3s:** click it, then spam "Click me." Nothing logs, beats stop, button doesn't even show its pressed style. After 3s: "blocking end", then a burst — all your queued clicks and overdue beats flood in at nearly the same timestamp. The host queued every event faithfully; the loop just couldn't get to them.
4. **Explain the burst** out loud in the lesson's vocabulary: one job held the stack; the host kept queuing jobs; run-to-completion forbade preemption; on stack-empty the loop drained the backlog.

You're done when the burst pattern in step 3 is *boring* to you — when you can narrate exactly why every line appears when it does.

## Pitfalls

- **Treating "single-threaded" as "slow" or "can't do concurrency."** The model handles enormous I/O concurrency precisely *because* waiting is free. What it cannot do is CPU-parallelism in one thread. Diagnose which of the two your problem actually is before reaching for workers.
- **Sprinkling `setTimeout(fn, 0)` to "fix" a freeze caused by one long synchronous job.** Deferring *when the job starts* does nothing about *how long it runs*. A 3-second job freezes the page whether it starts now or a turn later. You have to split the work itself (rung 8).
- **Assuming a callback can interrupt running code.** Nothing written in JavaScript preempts your job — not timers, not events, not "high priority" anything. If you're mid-function, you are alone. (Corollary: the running job always sees a consistent world; no other callback mutated your variables mid-function.)
- **Confusing stack overflow with an infinite loop.** Unbounded recursion throws `RangeError` and the loop *recovers* — the job died, the stack emptied, the next job runs. `while (true)` never throws and never yields; that's the true freeze. Different symptom, different fix.
- **Blaming the engine for host behavior.** "V8's setTimeout is inaccurate" is a category error — V8 has no setTimeout. Timer behavior, clamping, event ordering: all host-defined, and browser vs Node differ. When output differs across environments, suspect the host's loop rules, not the engine.
- **Forgetting that the page's rendering shares your thread's fate (browser).** A long job doesn't just delay callbacks — the page can't repaint under it either. That's why blocking *looks* worse in a browser than in a terminal Node script doing the same computation.

## Terms used

- **Call stack** — the LIFO stack of function frames representing what's currently executing; empty stack = job finished.
- **Frame** — one entry on the call stack, corresponding to one in-progress function invocation.
- **Job** (informal here; "task" from rung 2 on) — one unit of work the loop runs to completion: a script's initial run, or one callback invocation.
- **Run-to-completion** — the guarantee that a started job executes until the stack empties, with no preemption by other JavaScript.
- **Blocking** — occupying the thread with execution so no other job can run.
- **Waiting** — pending time or I/O that consumes no thread; the host turns its completion into a queued job.
- **Event loop** — the host's cycle: when the stack is empty, take the next queued job and run it.
- **Engine** — the JavaScript executor (V8, SpiderMonkey, JavaScriptCore): stack, heap, language semantics. No loop, no timers.
- **Host** — the embedder (browser, Node.js) providing the loop, timers, I/O, and APIs like `setTimeout` and the DOM.
- **Stack overflow** — `RangeError` from exceeding the call stack's depth via unbounded recursion; kills the job, not the loop.

## Going deeper

- **WHATWG HTML spec, "Event loops"** (html.spec.whatwg.org, section 8.1.7) — the normative browser processing model. Skim it now just to see that the loop is *specified*, not folklore; you'll return to it seriously at rungs 2–5.
- **Jake Archibald, "Tasks, microtasks, queues & schedules"** — the canonical visual walkthrough. Read the first third now (tasks and the loop); the rest is rung 3–4 material.
- **Jake Archibald, "In The Loop" (JSConf.Asia talk)** — the best animated treatment of this rung plus rung 5; worth 35 minutes even now.
- **libuv design overview** (docs.libuv.org, "Design overview") — Node's host-side loop. Just read the opening paragraphs on the loop and thread pool; the phase detail is rung 6.
- **ECMAScript spec, "Jobs and Host Operations"** — see for yourself how little the *language* says about scheduling, and how much is delegated to the host. Cements the engine/host split.
- Try reading any "how does async work in JS" blog post *critically* after this lesson: most conflate engine and host within the first three paragraphs. Spotting it is good exercise.

## Check yourself

1. In the `setTimeout(…, 100)` + 2-second-blocking-loop example, the callback ran ~1.9s "late." Walk through exactly where the 100ms clock ran, where the callback sat, and what event finally allowed it to execute.
2. What does run-to-completion guarantee about shared variables within one synchronous job — and what class of race condition does JavaScript still have despite it?
3. Your Node service stops answering requests. CPU is at 100%. Blocking or waiting? What's the first tool-level step from the workflow? Now same question, but CPU is near 0%.
4. A colleague says "V8 clamps setTimeout delays." What's wrong with the sentence itself, regardless of clamping details?
5. Why does unbounded recursion produce a recoverable error while `while (true) {}` freezes the page permanently, when both "never finish"?

<details><summary>Answers</summary>

1. `setTimeout` handed the callback and delay to the **host**, whose clock ran concurrently while the engine executed the blocking loop (waiting is free). At ~100ms the host queued the callback as a job — but the loop only takes a job when the **call stack is empty**, and the blocking job held the stack for ~2s. The moment the script's job completed (stack emptied), the loop pulled the queued job and ran it. It wasn't the timer that was late; it was the loop's turn-taking.
2. Within one synchronous job, no other JavaScript runs, so all reads/writes of shared variables are effectively atomic as a block — no torn reads, no check-then-act interleaving *within the job*, no locks needed. What remains: **races between jobs** — two async completions arriving in an unexpected order and each job acting on stale assumptions made before the other ran.
3. CPU pegged = **blocking**: one job won't finish. First step: identify the job owning the stack (profiler / flame chart; in Node, a CPU profile or inspecting what the process is executing). CPU idle = **waiting**: the loop is healthy but the job you expect was never queued — investigate the pending I/O, timer, or upstream dependency that should have produced it, not the loop.
4. It assigns host behavior to the engine. V8 implements the language — it has no `setTimeout` at all. Timers, their queuing, and any clamping are defined and implemented by the host (browser per the HTML spec, or Node), which is why timer behavior differs across environments running the same engine.
5. Unbounded recursion grows the **stack** until the engine throws `RangeError`; the exception unwinds the stack, the job ends, the stack empties, and the loop resumes serving jobs — recoverable. `while (true)` never grows the stack and never throws; the job simply never completes, run-to-completion forbids preemption, and the stack never empties — so the loop can never take another job.

</details>

## TL;DR

- Your JavaScript runs on **one thread**: one call stack, one job executing at any moment.
- **Run-to-completion:** a started job runs until the stack is empty; no other JavaScript preempts it — that's a guarantee (atomic synchronous jobs) and a debt (long jobs freeze everything).
- The **event loop** is just: stack empty → take next queued job → run it → repeat.
- **Engine vs host:** V8/SpiderMonkey execute JavaScript; the browser/Node own the loop, timers, and I/O. `setTimeout` is the host, not the language.
- **Blocking** spends the thread; **waiting** is free — the host watches clocks and sockets concurrently and queues callbacks as jobs when they're ready.
- Callbacks whose moment has arrived still wait for the stack to empty — "late" timers are usually a busy loop, not a broken clock.
- Infinite loop = a job that never ends = a loop that can never serve another job = frozen page.
- Concurrency in JS: many things **waiting** at once, one thing **running**.
- Debug fork, always: CPU busy → find the blocking job; CPU idle → find the missing queued job.
