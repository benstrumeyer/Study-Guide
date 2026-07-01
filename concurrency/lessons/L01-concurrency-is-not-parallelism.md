# Lesson 1 — Concurrency Is Not Parallelism

> **Two words, two ideas**: "concurrent" and "parallel" mean different things, solve different problems, and sending you to the wrong one is the most common mistake in concurrent programming.

**Tier:** Beginner  ·  **Lesson handle:** A half-page note naming one concurrent-but-not-parallel system and one parallel system you have used, the goal each serves, and a one-sentence definition of each word that doesn't use the other word.

---

## Intuition

Picture a coffee shop on a busy Saturday morning.

There is one barista. She takes an order from the customer at the front of the line, writes the name on a cup, and starts the espresso machine. While it runs, she turns to the next customer, takes their order, writes a second name on a second cup. The espresso finishes, she steams milk, caps it, calls the name. Then back to the second cup. She weaves back and forth between half-finished drinks, making progress on several of them during the same stretch of time. No two drinks are being physically made at the exact same instant — she only has two hands — but multiple orders are *in progress* at once.

That is **concurrency**. It is a structure, a way of organizing work. The barista is the single CPU core. Each drink order is a task. The interleaving — finishing one step of one task, then one step of another, then back — is what concurrency looks like on the inside.

Now the shop hires a second barista. Both are behind the bar at the same time. The two of them are each making a drink *right now*, simultaneously, in the physical sense. Two separate humans, two separate pairs of hands, two separate things genuinely happening at once.

That is **parallelism**. It is execution, a fact about hardware. Two cores, two baristas, two things literally in flight at the same moment.

The shop could have one barista (concurrent, not parallel). It could have two baristas who each refuse to switch tasks mid-drink and only handle one order from start to finish before taking the next (parallel, but less concurrent structure). It could have two baristas who also interleave their own sub-tasks (parallel *and* concurrent). Or it could have one barista who does every drink start-to-finish before touching the next (neither — fully sequential).

These four combinations are the whole map. The key insight is that **concurrency and parallelism are orthogonal axes**, not a single dial. You can have one without the other, both, or neither.

---

## What's actually happening

### Concurrency: a structural idea

Concurrency is a property of how a program is *written and organized*. A system is concurrent when it is composed of independently-progressing tasks — pieces of work that each have their own state, their own notion of what comes next, and that are in progress during overlapping windows of time.

"Overlapping windows of time" does not require two tasks to literally execute at the same nanosecond. It only requires that task A has started but not finished when task B starts. The two tasks are alive at the same time, even if a single processor switches between them in tiny slices.

A good working definition: **concurrency is the composition of independently-progressing tasks**.

Note what that definition says nothing about: it says nothing about how many processors are involved. It is a statement about *program structure*, not about *hardware*. The moment you decide "this system will have a request handler, a background refresh job, and a heartbeat timer, all making progress without any of them having to wait for the others to finish," you have made a concurrency decision. Whether the machine has one core or a hundred is a separate question.

Concurrency exists to solve the problem of **tasks that spend most of their time waiting**. When a web server handles an incoming request, it asks the database for some data. The database takes fifteen milliseconds to respond. That is an eternity in CPU time. A purely sequential server would sit idle for those fifteen milliseconds, burning nothing, accomplishing nothing, making the next user wait in line for no reason. A concurrent server says: while we wait on the database, go do something else. Handle the next request. Check the cache. Write a log. Come back when the database responds.

The motivation for concurrency is **latency hiding** — keeping useful work happening while inherently slow operations (disk I/O, network, timers) are in flight.

### Parallelism: an execution fact

Parallelism is a property of *what is happening right now on the hardware*. A computation is parallel when two or more pieces of work are executing simultaneously on two or more physical cores (or physical processors, or physical machines, but the principle is the same).

A good working definition: **parallelism is simultaneous execution on multiple physical cores**.

Parallelism is fundamentally about *throughput on CPU-heavy work*. If you have one billion floating-point multiplications to perform and a machine with eight cores, you can divide the billion multiplications into eight groups of ~125 million and run all eight groups at once. The wall-clock time drops close to an eighth of what a single core would need. You have achieved parallelism.

Parallelism exists to solve the problem of **a large CPU-bound workload and idle cores**. It does not help you hide latency on a single database call — that call is still going to take fifteen milliseconds no matter how many cores you have available.

### The orthogonality grid

These two ideas sit on independent axes, and seeing all four combinations clearly is worth the time:

**Concurrent, not parallel (single-core interleaving).**
A JavaScript program running in a browser on a single CPU core. It has a fetch request in flight, a timer ticking down, and a user-input handler ready to fire. All three are "in progress" at the same time — the event loop interleaves them. But at any given nanosecond, only one instruction is executing. There is no physical simultaneity. The program is concurrent; it is not parallel.

**Parallel, with little concurrency structure (data decomposition).**
A program that sums a large array by splitting it into four equal chunks, handing each chunk to a separate thread, waiting for all four to finish, and adding the four sub-totals. Each thread does its work from start to finish with no interleaving of sub-tasks — it is just running the same straight-line computation on a quarter of the data simultaneously with the others. Four threads, four cores, four things happening at once: that is parallelism. The structure of the program is not particularly concurrent; there is no interleaving of different kinds of tasks.

**Both: parallel and richly concurrent.**
A web server running on a multi-core machine, with a thread pool processing many requests simultaneously, each thread itself doing async I/O so it can handle multiple open connections without blocking. The system is parallel (multiple cores serving different requests at the same moment) and concurrent (within each thread, tasks interleave around I/O waits).

**Neither: sequential.**
A simple script that reads a file, processes every line one at a time, writes the output, and exits. No interleaving, no simultaneity. One thing after another.

### The single-core reality

At any real instant, a single CPU core is executing exactly one instruction. This is physics. If you have one core and two threads, the operating system (or your runtime) switches between them — running some instructions from thread A, then some from thread B, then back to A — fast enough that from the outside it looks like they're both progressing. But they are not. They are interleaved. The fact that they appear to be simultaneously making progress is an illusion constructed by fast switching.

This means: **on a single core, you can have concurrency but you can never have parallelism**. The switching gives you the benefits of concurrent structure (hiding latency, responding to multiple things) but not the benefits of parallel execution (more total CPU throughput per unit of time). Adding more concurrent tasks to a single-core machine does not make the CPU work faster; it just lets you use the waiting time more productively.

True parallelism requires multiple physical cores. This seems obvious, but it has a non-obvious corollary: on a machine where your language runtime prevents multiple threads from running at once — see the Python Global Interpreter Lock — adding threads does not give you parallelism for CPU-bound work. You get concurrency structure (and can hide I/O latency just fine) but the runtime serializes actual execution, so the second core stays idle. The tool you need for CPU parallelism in that environment is multiple *processes*, not multiple threads.

### Why the goals differ

Concurrency is the answer to: "How do I keep making progress when many tasks are mostly waiting?"

Parallelism is the answer to: "How do I finish a large computation faster by using idle cores?"

These are different questions. Reaching for parallelism when you have an I/O-latency problem will not help — the latency is in the network, not the CPU, and running sixteen threads does not make the database answer faster. Reaching for concurrency structure when you have a pure CPU-bound throughput problem gives you the machinery to switch between tasks but does not add any processing power.

The wrong tool does not just fail to help — it actively costs you. Threads and processes are not free. They have startup cost, memory cost, and switching cost. A server that spawns a new OS thread for every incoming request, hoping parallelism will help, will spend an increasing fraction of its time on thread bookkeeping rather than on requests. A program that tries to parallelize a truly sequential algorithm will discover that coordinating the parallel pieces costs more than the work itself.

### Spectrums, not binaries

Treat both concepts as spectrums rather than yes/no flags.

**Degree of parallelism** is measured in cores — or more precisely, in the number of independent work units that can execute simultaneously. Going from one core to two is a big jump. Going from 32 to 33 cores is a small one. The return on more cores diminishes as soon as any part of the work must be done sequentially (this is what Amdahl's Law formalizes, which you will meet in detail later).

**Richness of concurrent structure** varies from zero (fully sequential) through simple (two tasks, one waits on the other) through complex (dozens of tasks, varied dependencies, multiple waiting points per task). More concurrent structure is not always better — it adds mental overhead and coordination complexity. The right amount is the minimum needed to keep the system responsive and to hide the latencies you actually have.

---

## The workflow (copy this)

Use this four-step process to classify any system you are about to reason about or build.

**Step 1 — Name the tasks.**
Write down every distinct piece of work the system does. Be concrete. "Handle a web request" is a task. "Query the database" is a sub-task. "Compress an image" is a task. "Process row N of the CSV" is a task.

**Step 2 — Ask: are any tasks mostly waiting?**
For each task, estimate what fraction of its time is spent waiting on something external — network, disk, a timer, another system. If any task spends a significant fraction of its time waiting, you have an I/O-bound latency-hiding opportunity. Concurrency structure is your tool.

**Step 3 — Ask: is there a large computation that could run on multiple cores at once?**
Is there work that is purely CPU-intensive (no waiting involved), large enough that the wall-clock time matters, and decomposable into independent sub-problems? If yes, you have a parallelism opportunity. Multiple cores are your tool.

**Step 4 — Classify.**
Based on steps 2 and 3, put your system in one of the four quadrants:
- Mostly waiting → concurrency structure, probably single-threaded async or a small thread pool
- Mostly computing, decomposable → parallelism, thread or process pool splitting the work
- Both → concurrent structure *and* parallel execution, e.g. async worker pool on multi-core
- Neither (or truly sequential constraints) → sequential may be the correct answer; don't add complexity without a reason

Write down your classification and the reasoning. This is the first half of your artifact.

---

## Produce the artifact

Your deliverable for this lesson is a half-page note. It should have exactly this structure:

```
CONCURRENCY vs. PARALLELISM — MY EXAMPLES

CONCURRENT-BUT-NOT-PARALLEL SYSTEM:
  System: [name a real system you have used or built]
  What it does: [one sentence]
  How it is concurrent: [where does the interleaving happen?]
  How it is NOT parallel: [why is there no simultaneous execution?]
  Goal it serves: [what latency or responsiveness problem does this structure solve?]

PARALLEL SYSTEM:
  System: [name a real system you have used or built]
  What it does: [one sentence]
  How it is parallel: [what executes simultaneously on multiple cores?]
  Goal it serves: [what throughput or speed problem does this solve?]

MY DEFINITIONS (without using the other word):
  Concurrency: [your definition in one sentence — do not use the word "parallel"]
  Parallelism: [your definition in one sentence — do not use the word "concurrent"]
```

**Example fill-in** (do not copy verbatim — use systems you actually know):

```
CONCURRENT-BUT-NOT-PARALLEL SYSTEM:
  System: Node.js HTTP server on a single-core VPS
  What it does: Handles incoming web requests and serves API responses
  How it is concurrent: The event loop interleaves request handling,
    database callbacks, and timer events on a single thread
  How it is NOT parallel: Only one thread runs; at any moment
    only one piece of JavaScript is executing
  Goal it serves: Keeps the server responsive to new requests while
    waiting on database and network I/O

PARALLEL SYSTEM:
  System: Image thumbnail generator using a worker pool
  What it does: Resizes thousands of uploaded images to several sizes
  How it is parallel: Spawns N worker processes, each resizing a
    different image on a separate CPU core at the same time
  Goal it serves: Uses all available cores to finish the batch faster

MY DEFINITIONS:
  Concurrency: A program is concurrent when it is structured as multiple
    independently-progressing tasks that overlap in time, regardless of
    how many processors are available.
  Parallelism: A computation is parallel when two or more of its pieces
    are executing at the same physical instant on separate cores.
```

If you cannot think of a parallel system you have personally used, use one you have read about — a map-reduce job, a video encoder, a scientific simulation. The point is to connect the vocabulary to real shapes of software.

---

## Pitfalls

**Pitfall 1: "More threads equals more parallelism."**
The tell: someone adds threads to a Python CPU-bound program expecting a speed-up and sees none — or worse, a slow-down.
Fix: Parallelism requires threads to *actually execute simultaneously*. Under a Global Interpreter Lock (Python's CPython runtime, for instance), only one thread runs Python bytecode at a time. More threads give you concurrent *structure* — useful for hiding I/O latency — but they do not give you parallel CPU execution. For true CPU parallelism in such environments you need separate *processes*.

**Pitfall 2: "Async/await makes my code parallel."**
The tell: a developer rewrites a CPU-heavy loop with `async` keywords expecting it to run faster, and it does not.
Fix: Async/await is a concurrency *structure* — it lets you write code that can suspend while waiting for I/O and resume later. It does not conjure extra CPU cores. A single-threaded async runtime still runs one piece of code at a time. The speed-up from async comes from better use of *waiting time*, not from doing more computation per second.

**Pitfall 3: "Parallel is always faster."**
The tell: someone parallelizes a five-millisecond task across eight cores and the result takes longer than the single-threaded version.
Fix: Parallel execution has overhead: spawning threads or processes, dividing work, combining results, cache misses from splitting data across cores. For small or heavily sequential workloads, the coordination cost exceeds the saved time. Parallelism pays off when the task is large enough and independent enough that the overhead is a small fraction of the total work.

**Pitfall 4: "Concurrency is just threads."**
The tell: when asked how a Node.js server handles thousands of simultaneous connections, someone says "it must use thousands of threads."
Fix: Threads are one mechanism for concurrency, but not the only one. A single-threaded event loop achieves concurrency through interleaving on one thread — no threads required beyond the main one. Coroutines, fibers, and async state machines are all concurrency structures that may involve very few actual OS threads.

**Pitfall 5: "Single-threaded means slow."**
The tell: someone dismisses a single-threaded server as obviously unable to handle load.
Fix: A single-threaded event-driven server can handle enormous numbers of concurrent connections because most of those connections are waiting — for the network, for the database. The thread is almost never blocked; it is always doing *something*. What single-threaded means is: no parallelism for CPU work. For I/O-dominated workloads, single-threaded concurrency is often faster *and* simpler than multi-threaded alternatives because it avoids all thread-coordination overhead.

**Pitfall 6: "I can ignore this distinction until performance matters."**
The tell: an architect picks "threads" or "async" based on what feels familiar rather than which problem they actually have.
Fix: The concurrency-vs-parallelism distinction shapes the entire architecture of a system — its error handling, its resource model, its debugging approach. Picking the wrong primitive early means rewriting later. Classify your workload first (mostly I/O-bound? mostly CPU-bound?) before choosing the tool.

---

## Terms used

- **Concurrency** — A property of program structure: the system is composed of multiple tasks that are in progress during overlapping windows of time, interleaving their execution. Does not imply simultaneous execution.

- **Parallelism** — A property of execution: two or more computations are running at the same physical instant on separate CPU cores. Requires multiple cores.

- **Core** — A physical processing unit inside a CPU capable of independently executing instructions. A modern CPU chip typically contains multiple cores.

- **Interleaving** — The pattern of execution where a single processor switches between multiple tasks, doing some work on each in turn, so that all tasks appear to progress over time even though only one runs at any instant.

- **Task** — A unit of work with its own progression — a thing the system is trying to get done. Tasks may be long-lived (a web request handler) or short (computing a hash).

- **Sequential execution** — Running one task completely from start to finish before starting the next. No interleaving, no simultaneity.

- **Throughput** — The amount of work a system completes per unit of time. Parallelism typically aims to increase throughput on CPU-bound work.

- **Latency** — The time elapsed from when a task starts until it finishes (or from when a request is made until a response arrives). Concurrency typically aims to reduce *perceived* latency by hiding waiting time.

---

## Going deeper

**Qualitative reference.**
Rob Pike gave a talk titled "Concurrency is not Parallelism" (the slides and recording are findable by that title). It uses a different analogy — sorting a pile of books — but arrives at the same orthogonality point with characteristic clarity. The ideas in that talk directly inspired how Go's concurrency model is described. Reading or watching it will reinforce everything in this lesson from a different angle.

**A useful mental test.**
Whenever you hear someone say a system is "highly concurrent," ask yourself: concurrent on how many cores? And whenever someone says "I parallelized it," ask: what is the concurrent structure that manages those parallel workers? The two questions pull in different directions and together they map out what a system actually does.

**Bridge to Rung 2 — Blocking, Non-Blocking, and Why We Bother.**
You now know what concurrency *is* (structure) and what parallelism *is* (simultaneous execution). The next natural question is: *why do we need concurrency at all?* The answer is that most programs spend the majority of their time doing nothing — waiting for a disk, a network socket, a timer. Rung 2 examines the two modes a task can be in while it waits (blocking vs. non-blocking), what it costs to block, and why concurrency exists specifically to reclaim that dead time. Once you understand the cost of blocking, the motivation for every concurrency mechanism in the ladder will follow naturally.
