Event Loop And Schedulers. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/high-level-lesson.md)
5. [One Thread One Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L01-one-thread-one-loop.md)
6. [Tasks And The Task Queue](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L02-tasks-and-the-task-queue.md)
7. [Microtasks And Promises](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L03-microtasks-and-promises.md)
8. [The Ordering Algorithm](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L04-the-ordering-algorithm.md)
9. [Rendering And Raf](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L05-rendering-and-raf.md)
10. [Node And Libuv Phases](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L06-node-and-libuv-phases.md)
11. [Nexttick And Node Microtasks](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L07-nexttick-and-node-microtasks.md)
12. [Starvation And Long Tasks](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L08-starvation-and-long-tasks.md)
13. [Modern Schedulers](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L09-modern-schedulers.md)
14. [One Unified Mental Model](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/lessons/L10-one-unified-mental-model.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/event-loop-and-schedulers/dictionary.md)


Part 1. Index.

The Event Loop & Schedulers.
From "JavaScript is single threaded" to drawing the whole machine, tasks, microtasks, rendering, libuv phases, and modern schedulers, as one unified mental model.
Rubric
Concepts
Dictionary
High Level Lesson

Lessons.


Part 2. Rubric.

The Event Loop & Schedulers, Rate Yourself 1 10.
Read each level top to bottom. Your level is the highest one where every descriptor is true of you without looking anything up. Be honest, the ladder only works if you start on the rung you're actually standing on.

Level 1, One Thread, One Loop.
You can explain why freezes a web page but a pending fetch doesn't.
You know JavaScript runs your code on a single thread, and can say in one sentence what "the event loop" is for.
You can describe the call stack well enough to explain a stack overflow error.

Level 2, Tasks & the Task Queue.
You can predict that runs after all the synchronous code below it, and explain why.
You know that timers, DOM events, and network callbacks arrive as tasks on queues, and the loop takes one task at a time.
You know a timer's delay is a minimum, not a guarantee, and can name one reason it fires late.

Level 3, Microtasks & Promises.
You can say where callbacks, queueMicrotask, and MutationObserver callbacks run, and that it's a different queue from setTimeout.
You can state the drain rule: the microtask queue is emptied completely before anything else happens, including microtasks queued by microtasks.
You correctly predict the classic setTimeout vs ordering puzzle, every time.

Level 4, The Ordering Algorithm.
Given a snippet mixing sync code, promises, await, and timers, you can write down the exact console output before running it.
You can explain what await desugars to and precisely where the function "pauses" and what gets queued.
You know that and an already settled promise still go through the microtask queue, nothing promise y ever runs synchronously after.

Level 5, Rendering & requestAnimationFrame.
You can sketch the HTML spec's processing model: task becomes microtask drain becomes (maybe) rendering steps, and know rendering is an opportunity, not a guarantee per task.
You know when requestAnimationFrame callbacks fire relative to style/layout/paint, and why rAF beats setTimeout for animation.
You can explain why two synchronous style writes never cause two paints, and what forced synchronous layout is.

Level 6, Node.js & libuv Phases.
You can name the libuv phases in order (timers becomes pending becomes idle/prepare becomes poll becomes check becomes close) and say what each is for.
You can explain what setImmediate is, which phase runs it, and why setImmediate vs ordering is nondeterministic at top level but deterministic inside an I/O callback.
You know the poll phase is where Node blocks waiting for I/O, and roughly how it decides how long to wait.

Level 7, nextTick & Node Microtask Interleaving.
You can explain process.nextTick vs promise microtasks: both drain between operations, nextTick queue first.
You know microtasks drain between each callback in Node (since Node 11), matching browser behavior, and can say why that change mattered.
You can articulate when process.nextTick is legitimately the right tool and when it's a footgun, without hedging.

Level 8, Starvation & Long Tasks.
You can construct (and spot in review) a microtask or nextTick loop that starves I/O, timers, or rendering, and explain mechanically why it starves.
You can chunk a long computation so the page stays responsive, and justify your choice of yield primitive.
You use long task / event loop delay tooling (Performance panel, PerformanceObserver longtask, Node's perf hooks.monitorEventLoopDelay) to find loop stalls rather than guessing.

Level 9, Modern Schedulers.
You can explain scheduler.postTask priorities (, background) and what fixes about the old yield pattern (continuation ordering).
You know the historical yield hacks (MessageChannel, setTimeout clamping after nesting) and why frameworks like React used them.
You can decide, for a given piece of work, whether it belongs in a microtask, a task, rAF, postTask at some priority, or a worker, and defend the choice.

Level 10, One Unified Mental Model.
You hold one model that covers browser and Node: a loop pulling from prioritized queues, with environment specific queues and insertion rules, and you can map any new API onto it in seconds.
You can debug a real production ordering bug (a race between a promise and an event, a starved health check, jank from a misplaced computation) from a trace, not from folklore.
You can design the scheduling architecture for a latency sensitive app, what runs where, on which queue, at which priority, and what gets moved off the main thread, and explain the failure modes of the alternatives.
Colleagues bring you ordering puzzles; you answer by reasoning from the processing model, and you're right.


Part 3. Concepts.

The Event Loop & Schedulers, The Route Up.
Ten rungs from "why did my page freeze?" to designing the scheduling architecture of a latency sensitive app. Each rung assumes only the rungs below it. Canon: the WHATWG HTML spec's event loop processing model, Jake Archibald's "Tasks, microtasks, queues & schedules", and the libuv design docs, unified into one mental model that covers both browser and Node.

Rate yourself first in rubric.md, then start one rung below where you placed.

Rung 1, One Thread, One Loop.

Concepts: JavaScript's single thread; the call stack; run to completion; blocking vs waiting; why an infinite loop freezes the page; the host (browser/Node) vs the engine (V8); the loop as "take a job, run it to completion, repeat".

Handle: JavaScript is one chef in one kitchen, the event loop is the ticket rail he pulls orders from, one at a time, and he never abandons a dish halfway.

Lesson: L01, One Thread, One Loop

Rung 2, Tasks & the Task Queue.

Concepts: What a task (macrotask) is; task queues and task sources (timers, DOM events, network, message events); setTimeout/setInterval semantics, delay as a minimum; one task per loop turn; why still waits for the current script to finish; timer clamping.

Handle: doesn't mean "now", it means "put a ticket at the back of the rail, stamped: not before 0ms from now."

Lesson: L02, Tasks and the Task Queue

Rung 3, Microtasks & Promises.

Concepts: The microtask queue; where promise reactions (//) land; queueMicrotask; MutationObserver; the drain to empty rule (microtasks queued by microtasks run in the same drain); microtask checkpoints, after each callback, whenever the stack empties; why microtasks exist (consistency without yielding).

Handle: Microtasks are the chef's sticky notes: before he even looks at the ticket rail again, he clears every sticky note, including the ones he writes while clearing them.

Lesson: L03, Microtasks and Promises

Rung 4, The Ordering Algorithm.

Concepts: The full ordering recipe: run script to completion becomes drain microtasks becomes next task becomes drain again; what await desugars to and exactly what resumes where; already settled promises still queue microtasks; Promise.resolve vs executor timing (executor is synchronous, reactions are not); chained = one microtask per link; a repeatable method for solving any ordering puzzle on paper.

Handle: Every ordering puzzle is the same three beat drum: sync to the bottom, drain the microtasks, take one task, repeat.

Lesson: L04, The Ordering Algorithm

Rung 5, Rendering & requestAnimationFrame.

Concepts: The HTML spec processing model in full: rendering as an opportunity after tasks, not a per task guarantee; the rendering steps pipeline (rAF callbacks becomes style becomes layout becomes paint becomes composite); requestAnimationFrame timing and why it beats timers for animation; frames and vsync ( 16.7ms at 60Hz); why multiple synchronous style writes cause one paint; forced synchronous layout (layout thrash); IntersectionObserver/ResizeObserver as rendering adjacent callbacks.

Handle: The browser is a flipbook artist: it finishes the whole page of your instructions, then decides whether this turn deserves a new page, rAF is the sticky note that's guaranteed to be read right before drawing.

Lesson: L05, Rendering and requestAnimationFrame

Rung 6, Node.js & libuv Phases.

Concepts: Node's loop lives in libuv, not V8; the phase carousel, timers becomes pending callbacks becomes idle/prepare becomes poll becomes check becomes close callbacks; what each phase drains; the poll phase as the place Node blocks on I/O, and how the poll timeout is computed from timer deadlines; setImmediate (check phase) and why setImmediate vs is nondeterministic at top level but deterministic after I/O; the thread pool (fs, dns, crypto) vs OS async I/O (sockets); handles and requests keeping the loop alive.

Handle: Node's loop is a carousel with fixed stops, timers, poll, check, close, and the poll stop is where it parks and naps until I/O knocks or a timer alarm is about to ring.

Lesson: L06, Node.js and libuv Phases

Rung 7, nextTick & Node Microtask Interleaving.

Concepts: Node's two intra phase queues: the process.nextTick queue and the promise microtask queue; drain order, nextTick queue first, then microtasks, between every callback (Node ≥ 11 matches browser semantics; before that, only between phases); why nextTick exists (run "immediately after the current operation", e.g. emitting events after construction); nextTick as a footgun (recursive nextTick starves everything); mapping Node's queues onto the browser model, same skeleton, one extra ultra priority queue.

Handle: process.nextTick is a sticky note stapled on top of the sticky notes, it jumps even the microtask queue, which is exactly why it's both essential and dangerous.

Lesson: L07, nextTick and Node Microtask Interleaving

Rung 8, Starvation & Long Tasks.

Concepts: Starvation patterns and their mechanics: recursive microtasks starving tasks and rendering; recursive process.nextTick starving I/O; a synchronous loop starving everything; long tasks ( 50ms) and input latency; chunking work, batch size, deadline based slicing; choosing a yield primitive (task vs rAF vs idle); detecting stalls, DevTools Performance panel long tasks, PerformanceObserver (longtask), Node's perf hooks.monitorEventLoopDelay and event loop utilization; backpressure as scheduling.

Handle: Starvation is always the same crime: a queue that refills itself before the loop can reach anyone else, find who's cutting the line, make them yield.

Lesson: L08, Starvation and Long Tasks

Rung 9, Modern Schedulers.

Concepts: The Prioritized Task Scheduling API: scheduler.postTask with / / background priorities, TaskController/TaskSignal for abort and priority change, yielding with a continuation that resumes ahead of same priority work, fixing the back of the line problem; the historical yield hacks, setTimeout nesting clamp ( 4ms), MessageChannel as an unclamped task, requestIdleCallback and its deadline; why React built its own scheduler on these primitives; isInputPending; feature detection and fallbacks.

Handle: sends you to the back of the whole line; is a deli counter ticket, you step aside for the VIPs but keep your place.

Lesson: L09, Modern Schedulers

Rung 10, One Unified Mental Model.

Concepts: The single model: a loop pulling from prioritized queues, with host specific queues and insertion rules, browser (tasks + microtasks + rendering pipeline + postTask priorities) and Node (phases + nextTick + microtasks) as two configurations of it; mapping any new API onto the model in seconds; moving work off the loop entirely, Web Workers, worker threads, when threads beat scheduling; debugging real ordering bugs from traces (promise/event races, starved health checks, jank regressions); designing the scheduling architecture of a latency sensitive app, what runs on which queue at which priority, and the failure modes of each alternative; when the loop model is the wrong lens (CPU bound work, true parallelism).

Handle: There is only one event loop story, a loop, some queues, and rules about who gets served first; every runtime is just a different seating chart.

Lesson: L10, One Unified Mental Model

Every term used above is defined in dictionary.md.


Part 4. High Level Lesson.

The Event Loop & Schedulers, One Loop, Many Queues: The Full Course.

Every piece of JavaScript you have ever run, every click handler, every promise chain, every Node server, was executed by a single thread pulling jobs off queues, one at a time, according to rules you can learn in an afternoon and then use for the rest of your career. This lesson is the whole ladder in one file: ten parts, from "why did my page freeze?" up to designing the scheduling architecture of a latency sensitive application. The canon underneath it is the WHATWG HTML spec's event loop processing model, Jake Archibald's "Tasks, microtasks, queues & schedules," and the libuv design docs, unified into one mental model that covers both the browser and Node, because they are the same story with different seating charts.

By the end you will be able to: explain run to completion and why an infinite loop kills a page; predict the output order of any task/microtask puzzle on paper, including await and chained; place rendering and requestAnimationFrame correctly inside the loop; walk Node's libuv phase carousel and resolve the setImmediate versus setTimeout question completely; interleave process.nextTick and promises correctly; diagnose and fix every starvation pattern; use scheduler.postTask and scheduler.yield where the old hacks used to go; and collapse any new runtime or API into the one unified model in seconds.

How to use this lesson: Read top to bottom, or have it read to you, every part is written to work aloud, and code is always narrated in prose alongside the snippet. Each part opens with its Handle (the image to keep), teaches the mechanism, walks one worked example, and closes with two or three self quiz questions with compact answers. Later parts assume earlier vocabulary without re explaining it.

The 10 Part Map.

Part 1, One Thread, One Loop.

Handle: JavaScript is one chef in one kitchen, the event loop is the ticket rail he pulls orders from, one at a time, and he never abandons a dish halfway.

Start with the division of labor, because almost every event loop misconception traces back to blurring it. The engine, V8 in Chrome and Node, JavaScriptCore in Safari, SpiderMonkey in Firefox, parses and executes JavaScript, manages the heap, and runs the call stack: the pile of function frames for whatever is executing right now. The engine has no event loop. It doesn't know what a timer is, or a click, or a socket. The host, the browser, or Node, provides all of that: the loop, the queues, the I/O, the timers. When people say "the JavaScript event loop," they mean the host's loop, into which the engine is plugged as the thing that actually runs each job.

The loop's entire life is three words repeated forever: take, run, repeat. Take one job from a queue. Run it, and here is the law of the land, to completion. Nothing preempts a running JavaScript job. There is no interrupt, no time slice, no "the engine noticed you were taking too long and paused you." If your click handler takes three seconds, the thread is yours for three seconds and everyone else, other handlers, rendering, the browser's ability to even notice a click, waits. Then the loop takes the next job. That's it. Every refinement in the next nine parts is just detail about which queue gets served when; the take run repeat skeleton never changes.

Run to completion is a trade, not a limitation. Because no job can be interrupted mid flight, no job can observe another job's half finished state. You never lock a variable in JavaScript; you never worry that another callback mutated your object between two of your own lines. An entire class of concurrency bugs, the class that makes multithreaded C++ hard, is simply absent. The price is discipline: the thread is shared, and holding it too long punishes everyone.

Now the crucial distinction: blocking versus waiting. When you call fetch, your JavaScript is not sitting there while bytes cross the network. The host takes the request, does the networking on its own machinery (other threads, the OS), and your script continues immediately, the response comes back later as a new job on the queue. That's waiting: the thread is free, work is pending elsewhere. Blocking is when JavaScript itself churns, a giant synchronous loop, a huge JSON.parse, a regex catastrophically backtracking. Waiting is free. Blocking is the only sin. Asynchrony in JavaScript is not about doing two things at once, it never does two JS things at once, it's about never making the one thread stand idle while the outside world works.

Worked example. A page has a CSS spinner animating and a button whose handler runs a synchronous loop summing a billion numbers, say. Click it. The spinner does not stutter, it stops dead, because the compositor may keep some animations alive but anything needing the main thread is frozen; buttons don't depress, text can't be selected, the tab may show "page unresponsive." Walk it with the model: the click event was a job; the loop took the job and must run it to completion; the billion iterations are all one job; rendering and input handling are other jobs, or loop steps, that cannot happen until this job returns. Now wrap the identical loop in an async function without any await inside. Nothing changes, async is scheduling sugar (Part 4), not a second thread. The only fixes are: chunk the work so the job ends and resumes later (Part 8), or move it off the thread entirely to a worker (Part 10).

Self quiz:
Why can an infinite freeze a whole page when the browser itself is heavily multithreaded?, Because all JavaScript for that page, plus its rendering coordination steps, funnel through one event loop on one thread, and run to completion means the loop can never take another job until the current one returns. The browser's other threads can't help; the page's thread is captive.
What's the difference between blocking and waiting, and which one does fetch do?, Blocking is JavaScript itself occupying the thread; waiting is work pending in the host/OS while the thread is free to run other jobs. fetch waits: the request is handed to the host and the script continues; the response arrives later as a new job.
What guarantee does run to completion buy you, and what does it cost?, No job ever observes another job's half finished state, no data races between callbacks, no locks. The cost: one slow job delays everything, so responsiveness is a discipline problem, not something the runtime enforces.

Part 2, Tasks & the Task Queue.

Handle: doesn't mean "now", it means "put a ticket at the back of the rail, stamped: not before 0ms from now."

The jobs from Part 1 have a formal name: tasks (you'll also hear "macrotasks," an informal term the spec doesn't use). A task is one unit of work the loop runs to completion: the initial execution of a script is a task; a timer callback is a task; a click handler dispatch is a task; a message event is a task; the callback for a completed network response is a task.

Tasks come from task sources, categories the spec defines so the browser can keep related things ordered while prioritizing across categories. Timer callbacks are one source; user interaction (clicks, keys) another; networking another; message events (postMessage) another. The spec's actual rule is subtle and worth stating precisely: an event loop can have multiple task queues, each queue can hold tasks from one or more sources, and each turn the browser picks a queue, with freedom to prioritize, and browsers do, favoring input, then takes the oldest task from that queue. Within one source, order is guaranteed FIFO: two calls run in the order queued. Across sources, the browser may interleave in its own favor. For everyday reasoning "the task queue," singular, is an adequate simplification, just remember the plural exists when you see a browser prioritize a click between your timers.

Now setTimeout semantics, precisely, because this is where folk understanding is wrong. asks the host to enqueue a task running fn no sooner than delay milliseconds from now. Two independent gaps make the delay a floor, never a promise. Gap one: the timer can't even be considered until it expires. Gap two: once expired, the task still waits in the queue behind whatever is running and whatever is queued ahead of it. If the thread is blocked for 300ms by some synchronous job, your 100ms timer fires around 300ms, the loop simply couldn't get to the timers any earlier. setInterval inherits the same truth: under load it does not fire every N milliseconds, it fires no sooner than each N millisecond boundary the loop manages to reach, and browsers may skip beats rather than queue a backlog.

So what does actually mean? "Run this after the current job finishes and the queue ahead of it clears", a way of saying later, but soon; let everyone currently in line go first. It's how you deliberately break work out of the current task. It is never "run this now," and, foreshadowing Part 3, it doesn't even mean "run this next."

Two clamps to know. Browsers clamp nested timers, a timeout scheduled from inside a timeout, about five levels deep, to a minimum of roughly 4ms, a historical throttle against hot timer loops (and a reason Part 9's alternatives exist). Background tabs get clamped far harder, to a second or more. Node clamps every to a minimum of 1ms, a small fact that becomes the punchline of a famous ambiguity in Part 6.

Worked example. Narrate this script: log "A"; call setTimeout with a callback logging "C" and delay zero; run a synchronous busy loop for 500 milliseconds; log "B". Output: A, B, C, and C appears at roughly 500ms, not zero. The trace: the whole script is one task. "A" logs. The timer is handed to the host, which starts the zero millisecond countdown immediately, the timer expires almost instantly, and the task is queued. But the current task still owns the thread through the busy loop and "B". Only when the script task returns can the loop take the next task: the timer's, printing "C" about half a second after it was "due." Both truths in one example: delays are floors, and nothing, not even an expired timer, interrupts a running task.

Self quiz:
A consistently fires at 350ms. Name the two possible gaps and which one is likely at fault., Gap one is the countdown itself (fixed, 100ms); gap two is queue wait: after expiry the task sits behind the running job and prior tasks. A consistent 250ms overshoot means the loop is regularly busy 250ms at a time, look for long tasks, not timer bugs.
Do two calls made back to back run in order? What about a timer versus a click that happens in between?, Same source, so yes, FIFO within the timer source. A click is a different task source in a different queue, and the browser may legally (and usually does) serve input first.
Why does not give you a reliable animation tick?, The interval is a floor per beat, subject to queue delay and clamping, and it has no relationship to when the browser renders frames. The correct tool is requestAnimationFrame (Part 5), which is tied to the rendering opportunity itself.

Part 3, Microtasks & Promises.

Handle: Microtasks are the chef's sticky notes: before he even looks at the ticket rail again, he clears every sticky note, including the ones he writes while clearing them.

There is a second queue, and it outranks the first. The microtask queue holds small deferred jobs that run between tasks, more precisely, at microtask checkpoints, which occur whenever the call stack empties: after each task, and in fact after each callback the host runs. What lands there: promise reactions, every, callback, and every continuation of an await (Part 4); callbacks passed to queueMicrotask, the direct API for "put this on the microtask queue"; and MutationObserver deliveries, the DOM change notifications that batch mutations and report them asynchronously but immediately.

The defining rule is drain to empty: when a checkpoint begins, the loop runs microtasks until the queue is empty, and microtasks queued during the drain run in the same drain. Contrast with tasks: one task per turn, then everyone else gets a look in. Microtasks: all of them, now, including the ones just born. A microtask that queues a microtask that queues a microtask keeps the drain alive indefinitely, which makes the microtask queue capable of starving the entire world, the crime scene of Part 8. Tasks can never jump the drain. A task queued an hour ago still waits while microtasks spawned milliseconds ago run first.

Why does this second queue exist at all? Consistency without yielding. Consider what promises are for: must call cb after the current synchronous code finishes, always. Suppose instead on an already settled promise called its callback synchronously, and on a pending promise called it later. Then the same line of code would have two different behaviors depending on a race outcome: sometimes your callback runs before the line after, sometimes after. JavaScript folklore calls a sometimes sync sometimes async API "releasing Zalgo", it's a proven generator of heisenbugs, because callers can't know whether their subsequent lines run before or after the callback. Promises fixed it by fiat: reactions are always asynchronous. But scheduling them as full tasks would be too coarse, other tasks, even rendering, could interleave between every link of a promise chain, making chains slow and their intermediate states observable. The microtask queue is the third option: asynchronous, never on the current stack, yet running before anything else in the world gets a turn. Deferred, but not delayed. The same logic drives MutationObserver: DOM mutation notifications shouldn't fire synchronously in the middle of your mutating code (reentrancy hell), but they should arrive before the browser moves on, so observers see a settled, current view of the document.

Get the vocabulary firm, because Part 4 builds a machine out of it: attaching to an already settled promise queues cb as a microtask immediately, not runs it, queues it. Attaching to a pending promise stores cb, and settlement later queues it. In no case does a reaction ever run synchronously from the call. The code after your line always runs before the callback does.

Worked example. The four line classic. Log "one"; setTimeout a callback logging "four" with delay zero; a callback logging "three"; log "two". Output: one, two, three, four. Trace it: the script is a task. "one" prints. The timeout queues a task. The on a settled promise queues a microtask. "two" prints; the script task ends; the stack is empty, microtask checkpoint. The drain runs "three." Only when the microtask queue is empty does the loop take the next task: "four." Now the escalation that proves drain to empty: replace the single with a chain of a thousand, or a queueMicrotask callback that re queues itself a thousand times. All one thousand run before "four," because every one of them joins the same drain. Replace "a thousand times" with "forever" and "four" never runs at all: the task queue is starved by a queue that refills itself. Same experiment with a thousand nested calls behaves completely differently, each is one task, one per turn, everyone else interleaving between them. That asymmetry, drain to empty versus one per turn, is the single most consequential fact in this entire guide.

Self quiz:
Name the three things that land on the microtask queue in a browser, and the rule that governs how the queue drains., Promise reactions (including await continuations), queueMicrotask callbacks, and MutationObserver deliveries. Drain to empty: at each checkpoint, run microtasks until none remain, including ones queued during the drain itself.
Why did the language designers make on an already settled promise still go through the queue?, Consistency, the Zalgo rule. If reactions were sometimes synchronous, the ordering of your own code relative to the callback would depend on race outcomes. Always async means code after on the current stack always runs before the callback, no exceptions.
A task was queued one full second ago. The currently running task queues a microtask, which queues another. What order do the three run in after the current task ends?, Both microtasks first, the first, then the one it spawned, same drain, then the old task. Task queue age never beats the microtask checkpoint.

Part 4, The Ordering Algorithm.

Handle: Every ordering puzzle is the same three beat drum: sync to the bottom, drain the microtasks, take one task, repeat.

You now hold all the parts; this rung assembles them into a mechanical procedure that solves any ordering puzzle, interview or production trace, without guessing. The loop's algorithm, at this rung's resolution: take one task (the initial script run is itself a task); run it to completion; perform a microtask checkpoint, drain to empty, newly spawned microtasks included; repeat. Sync to the bottom, drain, one task. That's the drum.

Executing the drum requires four facts, each a place intuition reliably fails.

Fact one: what await desugars to. async/await is syntax over promises, no new machinery. When an async function hits: first, expr is evaluated synchronously, right now, if it's a function call, that entire call runs on the current stack before anything pauses. Second, the value is wrapped as if by Promise.resolve, plain values become already resolved promises; promises are adopted. Third, the function suspends, and everything after the await is attached as a reaction to that promise, exactly as if written in a. Fourth, the step everyone forgets, control returns synchronously to the caller, whose next line runs immediately. Fifth, when the promise settles, the continuation is queued as a microtask, and the function resumes there. Corollaries: an async function runs synchronously up to its first await, calling one is not "scheduling it for later"; and still suspends and still costs a microtask tick, await is a scheduling point, not just an unwrapper.

Fact two: already settled promises still queue microtasks. never runs cb synchronously, settled state means the microtask is queued immediately rather than upon later settlement, and that is the entire difference. Part 3's Zalgo rule, applied.

Fact three: the executor is synchronous. The function passed to runs immediately, on the current stack, before the constructor returns. People conflate "promise" with "asynchronous"; only reactions are deferred. And resolve inside the executor runs nothing, it settles the promise, which queues any attached reactions.

Fact four: one microtask per link. Each returns a new promise that settles only after its callback runs. So link two of a chain can't even be queued until link one's microtask executes. Two chains set up back to back therefore interleave link by link, a1, b1, a2, b2, like two zippers meshing, never chain A then chain B as blocks. (Refinement: returning a promise from a callback, or awaiting a non native thenable, costs extra "adoption" ticks as the machinery attaches handlers to the inner promise. Know the delay exists; don't bet on the exact count without verifying, the reliable orderings, sync before micro before task, never wobble.)

The bookkeeping method: three columns, MICRO, TASK, OUT, plus your finger as program counter. Walk the script line by line applying the facts: logs go to OUT; setTimeout callbacks to TASK; reactions on settled promises to MICRO; reactions on pending promises get noted "waiting"; step into executors and async functions (synchronous!); at each await, queue or note the continuation, then physically move your finger back to the call site. When the script ends: drain MICRO to empty, running each with the same rules; pop ONE task; repeat.

Worked example. Log "1". setTimeout logging "2" at zero. Async function foo: logs "3", logs "4". Call foo. Then whose executor logs "5" and resolves, with a logging "6" chained to a logging "7". Finally log "8". Run the ledger. Script task: "1" out; timer to TASK; foo, step in, "3" out, plain value, queue continuation "c4" to MICRO, return to caller, step into executor, "5" out, resolve settles it (no reactions attached yet); first on a now settled promise queues "c6"; second attaches to link one's pending promise, waiting; "8" out. Script done: OUT reads 1, 3, 5, 8. Checkpoint: pop c4, "4" out; pop c6, "6" out, settling link one's promise, which queues "c7" into the same drain; pop c7, "7" out. MICRO empty. Take one task: "2". Final: 1, 3, 5, 8, 4, 6, 7, 2. Every trap fired: foo ran synchronously to its first await (3 before 5); still suspended (4 after 8); the executor was synchronous (5 before 8); the chain went link by link (6, then 7 queued mid drain); the timer, queued second line of the program, ran dead last. Verify any such trace in a bare or a fresh blank tab, never a busy DevTools page where other tasks interleave; if your ledger and the runtime disagree, the divergent row is your personal misconception, named.

Self quiz:
In "async function f: log x, await 1, log y" followed by calling f and logging "z", what's the order and why?, x, z, y. f runs synchronously to the await (x), suspends and returns to the caller (z), and the continuation runs at the microtask checkpoint (y).
Two chains, and, both on resolved promises. Order?, a, c, b, d. One microtask per link; link two is only queued when link one runs and settles the intermediate promise, so the chains zipper.
Which parts of run synchronously, and which never do?, The executor runs synchronously inside the constructor. cb never runs synchronously, settled or pending, reactions always go through the microtask queue.

Part 5, Rendering & requestAnimationFrame.

Handle: The browser is a flipbook artist: it finishes the whole page of your instructions, then decides whether this turn deserves a new page, rAF is the sticky note that's guaranteed to be read right before drawing.

Time to place pixels in the model. The HTML spec's processing model says: take a task, run it, drain microtasks, and then, if this is a good moment, update the rendering. Rendering is an opportunity, not a step of every turn. The browser may run several quick tasks between paints, and it will never paint mid task, run to completion guarantees the artist finishes the whole page of instructions first. What decides "a good moment" is mostly the display's refresh cycle, vsync. At 60Hz a new frame is wanted every 16.7 milliseconds (a 120Hz display halves that); painting more often is wasted work the screen can't show, so the browser aims to align rendering opportunities with vsync and skips them otherwise.

When a rendering opportunity is taken, a fixed pipeline runs. First, requestAnimationFrame callbacks, every callback registered since the last frame fires now, exactly once, with a shared timestamp. Then style recalculation: which CSS rules apply, what the computed values are. Then layout: geometry, where every box sits, how big. Then paint and composite: rasterizing and layering onto the screen (compositing typically on a separate thread, which is why pure transform/opacity animations can survive a busy main thread). This ordering explains why rAF beats timers for animation completely: a rAF callback runs inside the frame, immediately before style layout paint, once per frame, timestamped. A animation drifts against vsync, sometimes two timer ticks land in one frame (wasted double work), sometimes zero (a visible stutter), because timers know nothing about frames. rAF also gives free throttling: callbacks pause in background tabs.

Two consequences of "rendering happens after the task, not during." First, the good one: multiple synchronous style writes cost one paint. Set an element's width, then its color, then its transform, all in one task, the browser renders once, seeing only the final state. Intermediate states are never visible; you cannot make an element flash red then blue by writing both colors in one task. Batching is free and automatic. Second, the trap: forced synchronous layout. Layout normally waits for the pipeline, but if, after dirtying styles, you read a geometry property like offsetWidth or call getBoundingClientRect, the browser must compute layout right now, mid task, to give a correct answer. Do that in a loop, write, read, write, read, and you force a fresh layout every iteration: layout thrashing, a purely self inflicted performance disaster. The cure is phase separation: batch all reads, then all writes.

Rounding out the frame's cast: IntersectionObserver and ResizeObserver are rendering adjacent callbacks, the browser delivers them around the rendering steps, after layout has determined visibility and sizes, rather than as ordinary tasks. They exist precisely so you never need to poll geometry from timers (which would force layout; see trap above). And note where microtasks sit: a checkpoint follows every callback, so each individual rAF callback's promise work drains before the next rAF callback, all before style and layout.

Worked example. An element must slide 300 pixels right over one second. The timer version, every 16 milliseconds, increment x and write the transform, judders: timer ticks drift against vsync, beats double up or vanish, and a busy main thread delays ticks arbitrarily. The rAF version: a callback that computes progress from the timestamp the browser passes in, elapsed time since start divided by duration, writes the transform once, and re registers itself via rAF until progress reaches one. Every frame the screen shows gets exactly one update, computed from real elapsed time, so a dropped frame under load produces a slightly larger step, position stays time correct rather than falling behind. The deeper lesson: animate by timestamp, never by counting ticks; ticks lie, the clock doesn't.

Self quiz:
Why is rendering described as an "opportunity," and what governs when the browser takes it?, The loop may render between tasks but isn't obliged to every turn; it aims to align with the display's vsync ( 16.7ms at 60Hz) and skips opportunities that would outpace the screen or that follow no visual change.
Recite the frame pipeline in order, and say where rAF callbacks run., rAF callbacks, then style recalculation, then layout, then paint, then composite. rAF runs inside the frame, just before style, the last JavaScript word before pixels.
What is layout thrashing and what's the fix?, Interleaving style writes with geometry reads (offsetWidth, getBoundingClientRect) forces the browser to compute layout synchronously on every read. Fix: separate phases, batch all reads first, then all writes, or lift reads out of the loop entirely.

Part 6, Node.js & libuv Phases.

Handle: Node's loop is a carousel with fixed stops, timers, poll, check, close, and the poll stop is where it parks and naps until I/O knocks or a timer alarm is about to ring.

Everything so far holds in Node, one thread, run to completion, tasks, microtasks. What changes is the shape of the rail. Node has no DOM, no frames, no rendering pipeline; what it has is I/O at scale, thousands of sockets, files, DNS lookups, and its loop is implemented not by V8 (which, remember, has no loop) but by libuv, a C library purpose built to multiplex I/O. libuv provides the loop itself, cross platform async I/O (epoll on Linux, kqueue on macOS, IOCP on Windows), a timer heap, and a thread pool.

Instead of "take one task, maybe render," Node's loop is a carousel with fixed stops, visited in the same order every revolution: timers, run callbacks of every expired setTimeout/setInterval (delays still floors: a slow callback elsewhere makes timers late); pending callbacks, obscure deferred system callbacks, know it exists, move on; idle/prepare, libuv internal; poll, the heart, below; check, home of setImmediate, all of them queued so far; close callbacks, events for abruptly destroyed handles.

Poll is where Node differs most visibly from the browser: it parks. Entering poll, libuv computes how long it may block, asks the OS for I/O events, and sleeps up to that long. The timeout logic: if setImmediate callbacks are queued, timeout zero, we must reach check promptly. Else if timers exist, block until the soonest deadline, nap, but wake for the alarm. Else if active handles or pending requests exist, block indefinitely until the OS reports something. Else, nothing to wait for, the loop exits and the process ends. This one flowchart explains two everyday facts: an idle server burns 0% CPU (parked in the OS with infinite timeout), and a finished script just exits (nothing keeping the loop alive). The bookkeeping behind "keeping alive": libuv handles (long lived: a listening server, an open socket, an interval) versus requests (one shot: a read, a lookup). Any referenced active handle or pending request keeps the loop turning, that's why means your process never exits. unref opts a handle out of that accounting (a metrics flush interval that shouldn't hold a CLI open); when a process "won't exit," the question is always which referenced handle remains, enumerate with.

Two roads into poll. Network I/O, sockets, pipes, rides the OS's native readiness notification; no threads, one thread watches tens of thousands of sockets. But file I/O, dns.lookup, and async crypto/zlib calls ride libuv's thread pool, default four workers, adjustable via UV THREADPOOL SIZE, because portable non blocking file APIs are historically unreliable and hashing is CPU work with no OS event to await. Either road, completion is delivered back to the main thread and your callback runs there, from the poll phase, the pool never runs your JavaScript. Hence the precise correction of "Node is single threaded": your JS is single threaded; the process is not. And a genuine production gotcha: fire five slow pbkdf2 calls concurrently and the fifth doesn't start until a pool thread frees, event loop delay metrics stay clean because the loop is fine; the pool is saturated. Different disease, different cure (raise the pool size, batch, or worker threads).

Worked example. The famous ambiguity, solved by geography. At top level, versus is nondeterministic: Node clamps that timeout to 1ms, so when the first revolution reaches the timers stop, whether the timer is "due" depends on whether process startup consumed a millisecond, a machine speed coin flip; run it twenty times, see both orders. Now schedule the same pair inside an fs.readFile callback. Deterministic, always: immediate first, then timeout. Why: your callback is running in the poll phase. Walk the carousel forward: from poll, the next stop is check, setImmediate's home, while timers must wait for the next revolution. Position on the carousel determines order; no clocks involved. That's the general move for every Node phase puzzle: ask "which stop am I standing at?" and walk forward, never backward.

Self quiz:
Name the carousel stops in order and what the three everyday ones drain., Timers becomes pending callbacks becomes idle/prepare becomes poll becomes check becomes close callbacks. Timers drains expired setTimeout/setInterval; poll drains completed I/O callbacks and is where the loop blocks when idle; check drains setImmediate.
How does libuv decide how long to sleep in poll?, Immediates queued: zero. Else soonest timer deadline caps the nap. Else, with active handles or pending requests, indefinitely until the OS reports I/O. None of the above: the loop exits.
pbkdf2 calls take ten times longer to begin under load, yet event loop delay looks healthy. Diagnosis?, Thread pool saturation: crypto rides the default 4 pool, so the fifth concurrent call queues for a free thread while the loop itself idles. Raise UV THREADPOOL SIZE, batch the work, or move it to worker threads.

Part 7, nextTick & Node Microtask Interleaving.

Handle: process.nextTick is a sticky note stapled on top of the sticky notes, it jumps even the microtask queue, which is exactly why it's both essential and dangerous.

Part 6 deliberately left two queues off the carousel diagram, because they aren't phases at all: the process.nextTick queue and the promise microtask queue. They drain between callbacks, wherever the carousel happens to be standing. Since Node 11, the rule matches browser semantics: after every callback the loop runs, a timer callback, one poll I/O callback, one immediate, Node performs the intra callback drain. (Before Node 11 these queues drained only between phases, so old blog posts show different orderings; if an article's output disagrees with your machine, check its date.)

The drain order is the part to burn in: nextTick queue first, drained to empty; then the microtask queue, drained to empty, and a nextTick queued during the microtask drain forces a return to the nextTick queue before the microtask drain continues. The nextTick queue outranks promises, always. So Node's full priority ladder between any two callbacks: current callback's synchronous code to the bottom becomes all nextTicks becomes all microtasks becomes next carousel callback. Map it onto the browser model and it's the same skeleton with one extra ultra priority queue stapled on top: browser = tasks + microtasks; Node = phase callbacks + nextTicks + microtasks.

Why does nextTick exist? The honest answer: it predates promises, and its niche is "run this immediately after the current operation completes, before absolutely anything else, including I/O that's already ready." The canonical legitimate use is API contract repair. Suppose a constructor wants to emit an event, say a stream emitting on creation. Emit synchronously inside the constructor and the caller cannot possibly have attached a listener yet, the constructor hasn't returned, the line hasn't run. Emit via setImmediate and unrelated I/O might interleave first. process.nextTick threads the needle: the event fires after the current synchronous code finishes (listeners attached) but before anything else runs. It's also the classic fix for Zalgo in callback style APIs, an API that sometimes calls back synchronously and sometimes asynchronously gets its sync path wrapped in nextTick so callers see one consistent contract.

The danger is the same property. NextTick's queue drains to empty and outranks everything, so a nextTick callback that schedules another nextTick starves the entire process: no timers, no I/O, no immediates, forever, while the loop shovels an endlessly refilling top priority queue. Recursive promise chains do the same in browsers (Part 3), but nextTick starvation is nastier in Node because it blocks the poll phase, the server stops accepting data entirely while CPU pins at 100%. Node's own docs recommend preferring queueMicrotask or promises for new code, reserving nextTick for the API contract cases that genuinely need front of everything placement.

Worked example. One script, five schedulers. At top level: setTimeout logging "timeout" at zero; setImmediate logging "immediate"; logging "promise"; process.nextTick logging "tick"; then a synchronous log "sync". Trace with the ladder. The main script is the current callback: "sync" prints first, synchronous code to the bottom. Script ends; intra callback drain: nextTick queue first, "tick"; then microtasks, "promise". Now the carousel starts revolving: timers versus check is the Part 6 top level coin flip, so "timeout" and "immediate" land in either order across runs. Guaranteed prefix, always: sync, tick, promise. Now enrich it: inside the, queue a process.nextTick logging "late tick" and a second logging "promise 2". When the first runs, it enqueues one entry in each queue, and the nextTick wins: "late tick" precedes "promise 2," because between microtasks the loop re checks the nextTick queue and finds it non empty. The staple holds even mid drain.

Self quiz:
Between two poll phase I/O callbacks, what runs, in what order?, After the first callback: the entire nextTick queue to empty, then the entire microtask queue to empty (with any newly queued nextTicks jumping back in first), then the second I/O callback. Since Node 11 this drain happens between every individual callback, not between phases.
Why does a constructor emit events via process.nextTick instead of emitting synchronously or via setImmediate?, Synchronous emission fires before the caller can attach listeners, the constructor hasn't returned. setImmediate lets unrelated I/O interleave first. nextTick fires after the current synchronous code (listeners attached) but before anything else, the exact contract wanted.
What does recursive process.nextTick do to a Node server, and how does it differ from a recursive promise chain in a browser?, Both starve their host, a top priority queue that refills itself blocks everything below. In Node it's especially severe: the loop never reaches the poll phase, so all I/O, every socket, goes dark while CPU pins. Same crime as Part 3, higher court.

Part 8, Starvation & Long Tasks.

Handle: Starvation is always the same crime: a queue that refills itself before the loop can reach anyone else, find who's cutting the line, make them yield.

Every pathology in this guide is one crime with several signatures. Signature one, the synchronous hog: a single task that runs too long. No queue tricks, just a callback doing 800ms of work; everything waits because run to completion is the law. Signature two, the recursive microtask: a promise chain or queueMicrotask loop that reschedules itself; drain to empty means the drain never ends; tasks and rendering starve (Part 3's experiment weaponized). Signature three, recursive nextTick: Node's top priority variant; poll starves; the server goes deaf (Part 7). Signature four, the greedy task source: a setInterval whose callback takes longer than its interval, or a socket flooding data faster than its handler processes it, each callback finishes, but the source refills faster than the loop drains, and lower priority work waits indefinitely. That last one has a grown up name: a backpressure failure, and the deep insight is that backpressure is scheduling: a system stays healthy only when every producer can be told to slow down, whether that's pausing a stream, disabling a button while work is in flight, or bounding a queue and shedding load.

The browser quantifies the hog signature: a long task is any task over 50 milliseconds. The number comes from perception research via the RAIL model, respond to input within 100ms and interaction feels instant; a task under 50ms leaves headroom for the response itself inside that budget. Long tasks are the primary driver of poor INP (Interaction to Next Paint, the responsiveness Core Web Vital): input arriving mid task waits for the task, the handlers, and the next frame.

The universal cure is chunking: convert one long task into many short ones with yields in between, so input, rendering, and other tasks interleave. Two strategies. Batch size chunking, process N items, yield, repeat, is simple, but N is a guess: item costs vary, and the right N differs per device. Deadline based chunking is strictly better: process items while elapsed time this slice is under a budget (well under 50ms, a common practical figure is a handful of milliseconds when animations must stay smooth), then yield; each slice adapts automatically to item cost and machine speed. Choosing the yield primitive matters and previews Part 9: yield with and you go to the back of the task line (correct for letting everything interleave, but see Part 2's nested timer 4ms clamp, which taxes tight loops); yield to requestAnimationFrame when the work must sync with frames; requestIdleCallback runs you only when the browser is otherwise idle, with a deadline argument, fine for truly optional work, but starvable on busy pages. Never yield to a microtask, re enters the same drain; it feels like yielding and yields nothing. That trap catches experienced engineers: an async chunked loop whose only await is on an immediately resolved promise is still one long monopoly of the thread.

Detection, because production stalls arrive as vague reports. Browser: the DevTools Performance panel flags long tasks with red triangles; programmatically, PerformanceObserver with the longtask entry type reports every 50ms plus task with duration and rough attribution, the standard telemetry feed. Node: perf hooks.monitorEventLoopDelay gives a histogram of how late timers fire versus schedule, the canonical "is the loop blocked" metric (healthy: low single digit milliseconds); event loop utilization (performance.eventLoopUtilization) gives the fraction of time the loop spent busy versus parked in poll, a utilization near 1.0 means saturation even when delay looks acceptable. And remember Part 6's confound: pool saturation shows healthy loop metrics with slow to start async calls, always determine which resource is actually exhausted before "fixing" the wrong one.

Worked example. A search page filters 200,000 records on keystroke; typing freezes. Trace: each keystroke's input task runs a 400ms synchronous filter; the next keystroke's task waits behind it, rendering waits, INP craters. Fix in layers. First, chunk with a deadline: an async function loops over records, and whenever elapsed time for the current slice passes 10ms, it awaits a real task yield, a promisified (or Part 9's scheduler.yield), then continues; the filter now takes marginally longer in wall clock total but the page stays alive, keystrokes land between slices, frames paint. Second, add backpressure: a new keystroke cancels the in flight filter (a generation counter or AbortSignal checked each slice), no point finishing a filter for a query the user already abandoned; this is producer control, the essence of backpressure. Third, verify with numbers, not vibes: the longtask observer before and after, before, one 400ms entry per keystroke; after, none over 50ms. If this were Node, say, JSON parsing a giant payload per request, the same medicine applies with monitorEventLoopDelay as the meter, or the work moves off thread entirely (Part 10).

Self quiz:
Name the four starvation signatures and the one line description of the shared crime., Synchronous hog (one over long task), recursive microtask (drain never empties), recursive nextTick (Node's top queue refills), greedy source/backpressure failure (producer outpaces consumer). The crime: a queue refilling itself before the loop can serve anyone else.
Why is deadline based chunking better than fixed batch size, and what's the one primitive you must never yield with?, Deadlines adapt to per item cost and device speed automatically; batch sizes are guesses that go stale. Never "yield" with a microtask (await Promise.resolve), it rejoins the same drain and releases nothing.
Which metric distinguishes a blocked Node event loop from a saturated thread pool?, monitorEventLoopDelay: high delay means the loop itself is blocked; healthy delay with slow starting fs/dns/crypto calls points at pool exhaustion instead. Event loop utilization adds the busy versus parked fraction.

Part 9, Modern Schedulers.

Handle: sends you to the back of the whole line; is a deli counter ticket, you step aside for the VIPs but keep your place.

For twenty years the platform gave you exactly one lever for "run this later": append a task to the back of the line. Everything else was hacks. Know the hacks first, they explain the APIs that replaced them, and they're still the fallbacks. Hack one, back of the line plus the nested timer 4ms clamp after a few levels, a real tax when a chunked loop yields hundreds of times. Hack two: MessageChannel, post a message to yourself and the message event arrives as a task with no clamp; this became the standard unclamped yield trick, and it's what React's scheduler actually uses under the hood. Hack three: requestIdleCallback, run me only when the browser is idle, with a deadline argument saying how much idle time remains; right for truly optional work (analytics flushes, speculative prefetch), wrong for anything that must eventually run, since busy pages may never go idle (a timeout option exists as a backstop). React's team, needing priority lanes, time slicing, and preemption for concurrent rendering, built a userland scheduler out of these very pieces, the strongest possible evidence the platform primitive was missing.

The platform's answer is the Prioritized Task Scheduling API. schedules a callback with a priority, the user is waiting on this right now (processing the click they just made, painting what they asked for), the user will notice but isn't blocked (rendering below the fold content, non critical updates); the default; and background, the user shouldn't notice (logging, indexing, prefetch). The scheduler serves higher priorities first, interleaving sensibly with the browser's own input and rendering work, the coordination the hacks could never achieve, because the browser can't reason about the priority of an anonymous timeout. postTask returns a promise (resolving with the callback's return value, rejecting on abort), and control flows through TaskController, pass its signal: abort scheduled but unstarted work, or change its priority mid flight via setPriority, for the classic pattern where speculative background prefetching becomes the instant the user actually clicks the thing.

The subtler gem is. The problem it solves: chunked loops (Part 8) yielding via setTimeout go to the back of the whole task queue, on a busy page, other work (including a second chunked loop's slices) interleaves into your gaps, and your loop finishes arbitrarily late; fairness where you wanted responsiveness plus progress. returns a promise; awaiting it yields to input and rendering, but the resumption is queued as a continuation, which resumes ahead of other same or lower priority tasks. You step aside for the VIPs, input, paint, but keep your place in line. That's precisely the semantics a chunked loop wants: stay responsive without surrendering your position. The await also composes perfectly with async function chunking, the loop body reads as straight line code with at slice boundaries.

Completing the toolkit: isInputPending (Chromium) asks "is user input waiting right now?", letting a loop run until input actually arrives rather than yielding on a fixed cadence, trading fewer yields for the risk of a stale answer; treat it as an optimization over deadlines, not a replacement. And because this is the newest corner of the guide, Chromium has long shipped postTask, with yield newer, and other engines have been implementing, feature detect, never assume: test for the existence of the scheduler global and each method, and degrade gracefully, yield falls back to a promisified (correct, merely clampable and fair queued), postTask to timeout plus your own priority bookkeeping or the MessageChannel trick. Verify current support tables when you build on this; this space moves.

Worked example. Part 8's search filter, upgraded. The chunked loop's yield becomes: keystrokes and frames still land between slices, but competing page work no longer cuts ahead of the resumption, the filter finishes sooner on busy pages, same responsiveness, better throughput. Next, the page also builds a search index at startup, clearly background, sliced internally with yields; it now runs only when nothing more important is pending. When the user opens the search panel, a signal they're about to need the index, promotes the remaining work mid flight. And the moment the user types, the filter path itself runs. One page, three priorities, cancellation and promotion wired through signals, this is scheduling as architecture, not trickery, and it's Part 10's opening argument.

Self quiz:
What exact problem does solve that cannot?, setTimeout resumption goes to the back of the entire task line (plus the nested clamp), so competing work interleaves ahead of your loop. yield queues a continuation that resumes ahead of same priority tasks, yielding to input and rendering without losing your place.
Name the three postTask priorities and file: processing a just clicked action; prefetching a likely next page; rendering an off screen chart., user blocking, user visible, background. The click: user blocking. The prefetch: background (promotable via setPriority when intent firms up). The off screen chart: user visible.
Why did React build a userland scheduler, and on which primitive does it actually yield?, The platform offered no priorities, no time slicing, no preemption, just back of line. React built lanes and slicing in userland, using MessageChannel for unclamped task yields. postTask/yield are the platform absorbing that lesson.

Part 10, One Unified Mental Model.

Handle: There is only one event loop story, a loop, some queues, and rules about who gets served first; every runtime is just a different seating chart.

Compress nine parts into one sentence: a single thread runs a loop that pulls jobs from a set of prioritized queues, runs each to completion, and consults insertion rules to decide who's next. Every runtime is a configuration of that sentence. The browser: one job class called tasks, fed by multiple sources with input favored; a microtask queue drained to empty after every callback; rendering opportunities between turns, vsync aligned, with the rAF style layout paint pipeline inside; postTask priorities layered across it. Node: the task queue replaced by libuv's fixed phase carousel, timers, poll (which parks), check, close; the same microtask queue; one extra ultra priority nextTick queue stapled on top; no rendering. Same loop, same run to completion, same drain to empty microtasks, different seating charts. This is why the model transfers: Deno and Bun are variations on the same skeleton (verify their specifics when it matters); a game engine's frame loop, an OS's interrupt priorities, even a message broker's consumer are the same shape.

The model earns its keep three ways. First, classifying any new API in seconds. Ask three questions: Which queue does my callback land on? What are that queue's drain rules, one per turn, or drain to empty? What can starve it, and what can it starve? WebSocket message events, tasks, network source: can be flooded (backpressure, Part 8). An IndexedDB result, task; its promise wrapper's, microtask riding on it. A MessageChannel port, task, unclamped (Part 9's hack, explained by the model rather than memorized). Three questions, any API, done.

Second, debugging real ordering bugs from traces. The discipline: reconstruct the queue timeline instead of staring at code. A promise/event race, "my state update landed after the fetch handler read it", is Part 4's ledger applied to a trace: identify which callback ran as which job, in which drain, and the "race" becomes deterministic sequence. A starved Node health check, the load balancer kills healthy looking instances, is Part 8: the timer callback fired hundreds of milliseconds late because request handlers hog the loop; monitorEventLoopDelay confirms; chunk or offload the hog. A jank regression is Part 5: find the long task straddling the frame budget in the Performance panel, then the forced layout or unchunked loop inside it.

Third, the mastery move, designing the scheduling architecture of a latency sensitive app, which means writing down, before building: what work exists, which queue each kind runs on, at what priority, and how each is prevented from starving the others. And knowing when the loop is the wrong lens entirely: scheduling shares one thread fairly, it doesn't add capacity. CPU bound work, parsing megabytes, encoding, crypto, ML inference, doesn't want a clever queue, it wants another thread: Web Workers in the browser, worker threads in Node, message passing at the boundary, keeping the loop thread as a coordinator that schedules its own remaining work well. Chunking a 30 second computation into slices still spends 30 seconds of the one thread's life; a worker spends someone else's.

Worked example. Design pass for a collaborative document editor, latency sensitive by definition. Inventory the work: local keystroke handling and echo; remote edit application (operational transforms arriving over a socket); spell/grammar checking; full document search indexing; autosave; presence cursors. Assign seats. Keystroke to glyph is sacred: input handler does minimal synchronous work, apply the local edit to the model, schedule everything else, and paint rides the next frame; anything heavy in this path is a bug by policy, budget 10ms. Remote ops arrive as socket tasks; applying a burst of them is chunked with scheduler.yield at, remote edits should appear promptly but never delay local typing, with backpressure if bursts outrun application speed. Spellcheck is CPU ish and deferrable: a worker, results return as tasks, applied as decorations at. Search indexing: also the worker, coordinated at background priority, promoted when the user opens search (Part 9's promotion pattern). Autosave: background serialization, chunked or worker serialized if the document is large, on an unref style cadence, never in the keystroke path. Presence cursors: rAF aligned, because they're pure rendering. Now the failure mode audit, which is where the model shows its teeth: what starves typing? Remote op bursts, bounded by yield chunking. What starves saves? Permanent background demotion under constant activity, so autosave gets a deadline escalation: unsaved for 30 seconds promotes it. What floods? The socket, backpressure. Each answer is a Part of this guide applied as a design constraint rather than a debugging technique, which is the whole point of the ladder.

Self quiz:
State the unified model in one sentence, then configure it for browser and Node., One thread, one loop, prioritized queues, run to completion, insertion rules deciding who's next. Browser: tasks (multi source, input favored) + microtasks (drain to empty per callback) + vsync aligned rendering + postTask priorities. Node: phase carousel (timers/poll/check/close, poll parks) + nextTick queue above + microtasks below + no rendering.
What three questions classify any new async API into the model?, Which queue does the callback land on? What are that queue's drain rules? What can starve it, and what can it starve?
When is the event loop lens the wrong tool, and what replaces it?, When the work is CPU bound: scheduling divides one thread fairly but adds no capacity. Move the computation to Web Workers or worker threads and let the loop thread coordinate, chunking a 30 second job still costs the main thread 30 seconds; a worker costs it nothing.

The Ladder, Looking Down.

One thread runs everything, to completion, always, that was Part 1, and it never stopped being true. Tasks queue the outside world's callbacks; delays are floors (Part 2). Microtasks, promise reactions, queueMicrotask, MutationObserver, drain to empty between callbacks, deferred but never delayed (Part 3). The three beat drum, sync to the bottom, drain, one task, plus await's desugaring solves any ordering puzzle on paper (Part 4). Rendering is an opportunity between turns: rAF, style, layout, paint, vsync aligned; batch reads and writes (Part 5). Node swaps the rail for libuv's carousel, timers, poll (which parks), check, close, with two I/O roads and handles keeping the loop alive (Part 6). nextTick staples an ultra priority queue above the microtasks, essential for API contracts, lethal when recursive (Part 7). Starvation is always a self refilling queue; chunk by deadline, apply backpressure, measure with longtask observers and loop delay histograms (Part 8). postTask gives priorities and scheduler.yield keeps your place in line, retiring the timeout and MessageChannel hacks (Part 9). And all of it is one story, a loop, some queues, rules about who's served first, that you can now impose on any runtime you'll ever meet (Part 10).


Part 5. One Thread One Loop.

One Thread, One Loop.
JavaScript runs your code on a single thread, one job at a time, to completion, and the event loop is the simple machine that feeds it the next job.

Tier: 1/10 One Thread, One Loop Lesson handle:

Intuition.

JavaScript is one chef in one kitchen. The event loop is the ticket rail he pulls orders from, one at a time, and he never abandons a dish halfway.

Take that seriously for a second, because everything in this guide falls out of it:
One chef. There is exactly one cook. Two orders never get cooked simultaneously. If the chef is searing a steak, the soup order sits on the rail untouched.
One ticket at a time. The chef pulls a ticket, cooks the entire dish, plates it, and only then looks at the rail again. He does not get halfway through the steak, wander over to start the soup, and come back. Ever.
The rail never interrupts him. New tickets can arrive while he's cooking, a waiter clips them to the rail, but nothing yanks the pan out of his hands. The tickets wait.

This is the whole model at rung 1: a loop that takes a job, runs it to completion, and repeats. No queues of queues yet, no microtasks, no rendering, no Node phases. Those are all refinements of which ticket gets pulled next. The chef himself never changes.

Why does JavaScript work this way when nearly every other mainstream runtime hands you threads? Because the language was born inside a document, a web page, where dozens of independent scripts poke at one shared mutable structure (the DOM). If two threads could touch the DOM at once, every web page would need locks, and every web developer would need to understand data races. Instead, the designers made a harder to misuse bargain: you only ever run alone, but you must finish quickly and give the thread back. Concurrency in JavaScript is not "many things running at once", it is "many things waiting at once, while one thing runs."

The rest of this lesson makes that bargain precise: what the single thread actually is, what the call stack does, what "run to completion" guarantees you, the crucial difference between blocking and waiting, and where the engine ends and the host begins.

What's actually happening.

The call stack: where "now" lives.

When JavaScript runs code, it tracks where it is with a call stack, a plain last in first out stack of frames, one frame per function invocation currently in progress.

When makePizza is called, a frame for it is pushed. When it calls toppings, a frame for toppings is pushed on top. When toppings returns, its frame pops; when makePizza returns, its frame pops. When the stack is empty, the current job is finished.

Two consequences matter enormously:
The stack is the definition of "busy." As long as any frame is on the stack, JavaScript is mid job and nothing else can run. Not a click handler, not a timer callback, not a network response handler. They all wait for the stack to hit empty.
The stack is finite. Recurse without a base case and you get the famous, the stack literally ran out of room for frames. (That's a stack overflow, a different failure from an infinite while loop, which never grows the stack but never empties it either. Both freeze you; only one throws.)

Run to completion: the guarantee you build on.

Run to completion means: once a job starts executing, it runs until the stack is empty. No other JavaScript in the same realm preempts it partway.

This is a guarantee, and it's worth stating what it buys you, because developers coming from threaded languages underrate it:

In a preemptively threaded world, this is a classic data race: two threads can both pass the if check before either performs the subtraction, and you've double spent. In JavaScript, withdraw cannot be interrupted between the check and the act by any other JavaScript. Within one synchronous job, your view of memory is private and consistent. You never need a mutex to protect a plain variable from another callback. Whole categories of bugs, torn reads, check then act races within a function, lock ordering deadlocks, simply do not exist at this level.

(The races JavaScript does have live between jobs, not within them: two async operations completing in an unexpected order. That's rung 4+ territory. The point here is the atomicity of one synchronous job.)

The price of the guarantee is its mirror image: if your job takes 3 seconds, the thread is unavailable for 3 seconds. No clicks are handled. No animations advance. In a browser, the page is frozen, this is exactly why an accidental infinite loop hangs the tab, and why the browser eventually offers to kill the "unresponsive" page. The loop isn't broken; it's dutifully waiting for your one job to finish, as promised, forever.

The loop itself.

Strip away every refinement and the event loop is honestly this:

Jobs come from somewhere, a script tag finishing parsing, a user clicking, a timer firing, data arriving on a socket. At this rung, don't worry about how those jobs are ordered or prioritized (that's rungs 2, 7). Just internalize the shape: jobs are queued from the outside; the loop consumes them one at a time from the inside.

The loop only ever picks up new work when the call stack is empty, outside events queue jobs, they never preempt the running one.

Engine vs host: who does what.

Here's the division of labor people get wrong constantly. JavaScript, the language, has no event loop. Open the ECMAScript spec and you'll find the call stack (as "execution contexts") and, in modern editions, a bare notion of job queues, but no setTimeout, no DOM events, no file I/O, no loop implementation. All of that belongs to the host.
The engine (V8 in Chrome and Node, SpiderMonkey in Firefox, JavaScriptCore in Safari) executes JavaScript: parses it, compiles it, manages the stack and the heap, runs your functions.
The host (the browser, or Node.js) embeds the engine and surrounds it with everything else: the event loop implementation, timers, networking, the DOM or the filesystem, and the machinery that says when to hand the engine a job.

The chef metaphor extends cleanly: the engine is the chef's hands and knife skills. The host is the entire rest of the restaurant, the waiters taking orders, the ticket rail, the kitchen timers, the phone for delivery orders. The chef never answers the phone. A waiter (host) does, writes a ticket, and clips it to the rail. The chef just cooks whatever ticket he pulls next.

This is why the same engine (V8) can sit inside two hosts with different loops: the browser's loop is specified by the WHATWG HTML spec; Node's loop is implemented by a C library called libuv (rung 6). Same chef, different restaurants, different ticket rail rules.

The engine only knows how to run JavaScript; the host owns the loop, the timers, and the I/O, and decides which job the engine runs next.

Blocking vs waiting: the distinction the whole platform is built on.

This is the deepest idea at this rung. Two superficially similar sentences:
"This code takes 2 seconds because it's computing for 2 seconds."
"This code takes 2 seconds because it's waiting for something for 2 seconds."

In a naive synchronous world, both occupy the thread for 2 seconds. But they are fundamentally different, and the event loop architecture exists to exploit the difference.

Blocking is the thread doing work (or synchronously refusing to yield): a huge loop, parsing a giant JSON string, a synchronous spin. The chef's hands are genuinely full. Nothing can make this cheaper; the only fixes are doing less work, doing it in chunks (rung 8), or doing it on another thread entirely (rung 10).

Waiting is the passage of time or the pendency of I/O: a timer that hasn't fired, a network response in flight, a user who hasn't clicked yet. Crucially, waiting requires zero JavaScript execution. The network card and the OS handle bytes arriving. The clock ticks by itself. The user's finger needs no CPU.

The event loop model's entire trick is: never spend the thread on waiting. Instead of "call the server and stand there until it answers," you say "here's a function, hand it to me as a job when the answer arrives" and return, emptying the stack, letting the loop serve other jobs. The chef doesn't stand at the oven watching the bread; he sets the kitchen timer (host!), cooks other tickets, and the timer's ring becomes a new ticket on the rail.

This is how one thread juggles a thousand simultaneous network connections: at any instant it's running at most one callback, while the other 999 connections are just entries in the host's bookkeeping, costing no thread at all. Many things waiting at once; one thing running.

The classic demonstration that JavaScript's setTimeout waits without blocking, and that a synchronous loop blocks everything, including timers:

The timer expired at the 100ms mark, the host's clock kept ticking while we blocked, but its callback is a job, and jobs only run when the stack empties. The loop couldn't serve it until our 2 second job finished. This one example contains the whole rung: run to completion (the while loop can't be interrupted), blocking vs waiting (the timer waited for free; the loop blocked expensively), and host vs engine (the host tracked the clock while the engine was busy).

The host's clock ran concurrently with your code for free, but the callback, being JavaScript, had to wait its turn for the one thread.
Common misconception: "JavaScript is single threaded, so nothing happens concurrently." False, your JavaScript runs on one thread, but the host is furiously concurrent underneath: browsers and Node use OS facilities and internal threads for network I/O, timers, DNS, and (in browsers) parsing, rendering and compositing. The single threaded part is only the execution of your callbacks. That's why ten fetches genuinely proceed in parallel even though their handlers will run strictly one at a time. "Single threaded" describes the chef, not the restaurant.

Why an infinite loop freezes the page.

Now the opening question answers itself mechanically. in a browser:
The running job never empties the stack, run to completion means the loop must let it finish, and it never finishes.
Every click, scroll, and keypress gets queued as a job by the host. behind a job that will never end.
In many browsers, rendering work for that page is also driven from the same thread as its JavaScript, so the page can't even repaint, frozen pixels, spinning cursor.
Eventually the browser's separate browser process UI (which is not on your page's thread, the tab froze, not the whole browser) offers to kill the page.

Same reasoning explains the subtler production version: not, but a 900ms JSON parse, which makes every click feel sticky. Blocking is a spectrum; the freeze is just its far end. Rung 8 is entirely about the middle of that spectrum.

The workflow (copy this).

When you hit "the page/process is frozen or janky" or "my callback runs later than I expected," walk this ladder:
Ask: is the thread blocking or waiting? Frozen UI + CPU pegged = blocking (a job won't finish). Frozen ish UI + CPU idle = you're waiting on something that hasn't queued a job yet (network, timer, user). The fix strategies are completely different, this fork is step one, always.
Find the job that owns the stack. In the browser: DevTools becomes Performance becomes record becomes look for one long solid block on the main thread flame chart; the widest frame at the bottom is the job, the frames above it tell you what it's doing. In Node: if the process ignores signals/requests but burns CPU, the loop is stuck inside one job.
Read the code as jobs, not as lines. Take the suspect file and mentally split it: "this synchronous run is one job; this callback is a separate future job." Any while/for whose bound depends on input size is a blocking risk inside its job.
Verify the model with a probe. Drop in a heartbeat. Smooth beats = loop is healthy, your problem is waiting shaped. Beats that stall for seconds = something is blocking; the stall duration is the length of the offending job.
State the fix in loop vocabulary. "This job is too long becomes shrink it / split it (rung 8) / move it off thread (rung 10)" or "this job runs later than expected becomes its queue position is the issue (rungs 2, 4)." If you can't phrase the fix this way, you haven't found the problem yet.

Produce the artifact.

Build a tiny HTML page that makes the single thread visible. Keep it; you'll reuse it in rungs 2, 3, 5, and 8 as a test bench.

Create:

Run the experiments and predict each outcome before clicking:
Baseline: watch the heartbeat tick every 0.5s. That's the loop serving small jobs promptly.
Wait 3s: click it, then spam "Click me." Clicks log instantly, beats continue, and "waiting end" arrives 3s later. Waiting costs the thread nothing.
Block 3s: click it, then spam "Click me." Nothing logs, beats stop, button doesn't even show its pressed style. After 3s: "blocking end", then a burst, all your queued clicks and overdue beats flood in at nearly the same timestamp. The host queued every event faithfully; the loop just couldn't get to them.
Explain the burst out loud in the lesson's vocabulary: one job held the stack; the host kept queuing jobs; run to completion forbade preemption; on stack empty the loop drained the backlog.

You're done when the burst pattern in step 3 is boring to you, when you can narrate exactly why every line appears when it does.

Pitfalls.
Treating "single threaded" as "slow" or "can't do concurrency." The model handles enormous I/O concurrency precisely because waiting is free. What it cannot do is CPU parallelism in one thread. Diagnose which of the two your problem actually is before reaching for workers.
Sprinkling to "fix" a freeze caused by one long synchronous job. Deferring when the job starts does nothing about how long it runs. A 3 second job freezes the page whether it starts now or a turn later. You have to split the work itself (rung 8).
Assuming a callback can interrupt running code. Nothing written in JavaScript preempts your job, not timers, not events, not "high priority" anything. If you're mid function, you are alone. (Corollary: the running job always sees a consistent world; no other callback mutated your variables mid function.)
Confusing stack overflow with an infinite loop. Unbounded recursion throws RangeError and the loop recovers, the job died, the stack emptied, the next job runs. never throws and never yields; that's the true freeze. Different symptom, different fix.
Blaming the engine for host behavior. "V8's setTimeout is inaccurate" is a category error, V8 has no setTimeout. Timer behavior, clamping, event ordering: all host defined, and browser vs Node differ. When output differs across environments, suspect the host's loop rules, not the engine.
Forgetting that the page's rendering shares your thread's fate (browser). A long job doesn't just delay callbacks, the page can't repaint under it either. That's why blocking looks worse in a browser than in a terminal Node script doing the same computation.

Terms used.
Call stack, the LIFO stack of function frames representing what's currently executing; empty stack = job finished.
Frame, one entry on the call stack, corresponding to one in progress function invocation.
Job (informal here; "task" from rung 2 on), one unit of work the loop runs to completion: a script's initial run, or one callback invocation.
Run to completion, the guarantee that a started job executes until the stack empties, with no preemption by other JavaScript.
Blocking, occupying the thread with execution so no other job can run.
Waiting, pending time or I/O that consumes no thread; the host turns its completion into a queued job.
Event loop, the host's cycle: when the stack is empty, take the next queued job and run it.
Engine, the JavaScript executor (V8, SpiderMonkey, JavaScriptCore): stack, heap, language semantics. No loop, no timers.
Host, the embedder (browser, Node.js) providing the loop, timers, I/O, and APIs like setTimeout and the DOM.
Stack overflow, RangeError from exceeding the call stack's depth via unbounded recursion; kills the job, not the loop.

Going deeper.
WHATWG HTML spec, "Event loops" (html.spec.whatwg.org, section 8.1.7), the normative browser processing model. Skim it now just to see that the loop is specified, not folklore; you'll return to it seriously at rungs 2, 5.
Jake Archibald, "Tasks, microtasks, queues & schedules", the canonical visual walkthrough. Read the first third now (tasks and the loop); the rest is rung 3, 4 material.
Jake Archibald, "In The Loop" (JSConf.Asia talk), the best animated treatment of this rung plus rung 5; worth 35 minutes even now.
libuv design overview (docs.libuv.org, "Design overview"), Node's host side loop. Just read the opening paragraphs on the loop and thread pool; the phase detail is rung 6.
ECMAScript spec, "Jobs and Host Operations", see for yourself how little the language says about scheduling, and how much is delegated to the host. Cements the engine/host split.
Try reading any "how does async work in JS" blog post critically after this lesson: most conflate engine and host within the first three paragraphs. Spotting it is good exercise.

Check yourself.
In the + 2 second blocking loop example, the callback ran 1.9s "late." Walk through exactly where the 100ms clock ran, where the callback sat, and what event finally allowed it to execute.
What does run to completion guarantee about shared variables within one synchronous job, and what class of race condition does JavaScript still have despite it?
Your Node service stops answering requests. CPU is at 100%. Blocking or waiting? What's the first tool level step from the workflow? Now same question, but CPU is near 0%.
A colleague says "V8 clamps setTimeout delays." What's wrong with the sentence itself, regardless of clamping details?
Why does unbounded recursion produce a recoverable error while freezes the page permanently, when both "never finish"?

Answers
setTimeout handed the callback and delay to the host, whose clock ran concurrently while the engine executed the blocking loop (waiting is free). At 100ms the host queued the callback as a job, but the loop only takes a job when the call stack is empty, and the blocking job held the stack for 2s. The moment the script's job completed (stack emptied), the loop pulled the queued job and ran it. It wasn't the timer that was late; it was the loop's turn taking.
Within one synchronous job, no other JavaScript runs, so all reads/writes of shared variables are effectively atomic as a block, no torn reads, no check then act interleaving within the job, no locks needed. What remains: races between jobs, two async completions arriving in an unexpected order and each job acting on stale assumptions made before the other ran.
CPU pegged = blocking: one job won't finish. First step: identify the job owning the stack (profiler / flame chart; in Node, a CPU profile or inspecting what the process is executing). CPU idle = waiting: the loop is healthy but the job you expect was never queued, investigate the pending I/O, timer, or upstream dependency that should have produced it, not the loop.
It assigns host behavior to the engine. V8 implements the language, it has no setTimeout at all. Timers, their queuing, and any clamping are defined and implemented by the host (browser per the HTML spec, or Node), which is why timer behavior differs across environments running the same engine.
Unbounded recursion grows the stack until the engine throws RangeError; the exception unwinds the stack, the job ends, the stack empties, and the loop resumes serving jobs, recoverable. never grows the stack and never throws; the job simply never completes, run to completion forbids preemption, and the stack never empties, so the loop can never take another job.

TL;DR.
Your JavaScript runs on one thread: one call stack, one job executing at any moment.
Run to completion: a started job runs until the stack is empty; no other JavaScript preempts it, that's a guarantee (atomic synchronous jobs) and a debt (long jobs freeze everything).
The event loop is just: stack empty becomes take next queued job becomes run it becomes repeat.
Engine vs host: V8/SpiderMonkey execute JavaScript; the browser/Node own the loop, timers, and I/O. setTimeout is the host, not the language.
Blocking spends the thread; waiting is free, the host watches clocks and sockets concurrently and queues callbacks as jobs when they're ready.
Callbacks whose moment has arrived still wait for the stack to empty, "late" timers are usually a busy loop, not a broken clock.
Infinite loop = a job that never ends = a loop that can never serve another job = frozen page.
Concurrency in JS: many things waiting at once, one thing running.
Debug fork, always: CPU busy becomes find the blocking job; CPU idle becomes find the missing queued job.


Part 6. Tasks And The Task Queue.

Tasks and the Task Queue.
A task is one ticket on the loop's rail; setTimeout doesn't schedule a time, it schedules a ticket with an earliest allowed pickup time.

Tier: 2/10 Tasks & the Task Queue Lesson handle:

Intuition.

Rung 1 gave you the chef: one thread, pulling one job at a time from a rail, always running the current job to completion. This rung is about the rail itself, what exactly hangs on it, who's allowed to hang things there, and what the rules of pickup are.

The jobs on the rail are called tasks (you'll also hear the older, unofficial name macrotasks, same thing). A task is a chunk of work the host has decided JavaScript should run: "the user clicked this button, run its handlers," "this timer's deadline passed, run its callback," "this script tag finished loading, execute it." Each of those is one ticket. The loop's whole life is: take the ticket at the front, run it to completion, take the next.

The single most clarifying idea at this rung is that timers do not run code. does not mean "run fn in 500 milliseconds." It means: "host, after at least 500ms have passed, you may hang a ticket for fn on the rail." When the ticket actually gets picked up depends on everything else on the rail and whatever job is currently monopolizing the chef. The delay is a minimum, never a promise.

Once you internalize "delay is when the ticket becomes eligible, not when it runs," a whole family of confusions evaporates: why still runs after the rest of your script, why timers drift under load, why setInterval can't be trusted for precise rhythm, and why "just add a small timeout" is a scheduling decision, not a timing decision.

What's actually happening.

What counts as a task.

The HTML spec defines a task as a unit of work with a few pieces of bookkeeping attached: the steps to run, the document/context it belongs to, and, importantly, the task source it came from. Concretely, tasks are created for things like:
Running a script, the top to bottom execution of a classic is itself one task. This matters: your "main" code isn't outside the system looking in; it's a task like any other.
Timer callbacks, setTimeout / setInterval firings.
Events driven by the outside world, a click, a keypress, a scroll handler firing, a message event from postMessage, a WebSocket message arriving.
Network activity, pieces of the fetch/XHR lifecycle that must call back into your code.
Other host chores, parsing HTML, some DOM related callbacks, history traversal, and so on.

The unifying trait: a task is the host saying "here is a fresh entry point into JavaScript." Every task starts with an empty call stack and runs to completion (rung 1's rule). Between tasks, control belongs to the host.

Task sources and multiple queues.

Here's a detail most explanations flatten away: the spec doesn't define one task queue. An event loop has one or more task queues, and every task is tagged with a task source, timers are one source, user interaction is another, networking another, postMessage another, and so on.

The rules are:
Within a single task source, order is preserved. Two timer callbacks that become eligible in a certain order run in that order. Two clicks run in the order they happened. No exceptions.
Across different sources, the browser chooses. The spec deliberately lets the host pick which queue to service next. A browser is allowed to, and real browsers do, prefer user interaction tasks over, say, a backlog of timer tasks, because responsiveness to input matters more than a timer firing punctually.

So the honest picture is not "one FIFO queue" but "several FIFO queues, and each turn of the loop the host picks one queue and takes its front task." For most day to day reasoning, "one queue" is a fine simplification, but when you see input handlers jumping ahead of a pile of pending timers, that's not a violation of the model; that's the model.

Bold takeaway: order is guaranteed within a source's queue, but the loop picks which queue to serve each turn, browsers legally favor user input over stale timers.

One task per turn.

Each iteration ("turn") of the event loop processes exactly one task. It does not batch five timer callbacks into one turn; it takes one ticket, runs it fully, and only then returns to pick again. (What else happens between tasks, microtask drains, rendering opportunities, is rungs 3 and 5. For now: one ticket per turn, host gets control between tickets.)

This one per turn rule is what makes tasks the natural "yield point" of the platform. If you split a big job into ten tasks, the host gets nine chances to do something else in between, service a click, or decide to update the screen. If you do the whole job in one task, it holds the chef hostage the entire time.

setTimeout semantics, precisely.

Walk through what actually does:
Synchronously, right now: the host registers a timer, "at earliest now+500ms, enqueue a task (on the timer task source) that calls fn." It hands you back a timer ID and returns immediately. Nothing about fn runs.
Your current task keeps running to completion. The timer counts down in the host's world, not in JavaScript.
When the deadline passes, the host enqueues the task. Eligible is the right word for this moment, the ticket is now on the rail.
Some time later, after the current task finishes, and after anything ahead of it in line, the loop picks the ticket and calls fn.

Steps 3 and 4 are separated by an unknowable gap. That gap is why fn runs at least 500ms later, and possibly much later. If a task ahead of it takes 3 seconds, your "500ms" timer fires at 3.5 seconds, and nothing went wrong, the system did exactly what it promised, which was less than you assumed.

Now the famous special case:

B last, every time, guaranteed. Not because zero milliseconds "isn't enough time," but structurally: the currently running script is a task, and run to completion means the loop cannot pick up the timer's ticket until the current ticket is finished. is not "run now" and not even "run very soon", it's "run in a future turn, after the current task and anything already ahead in line." It's a scheduling primitive dressed up as a timing function.

Bold takeaway: the timer ticket became eligible while the script was still running, but the loop could not touch it until the current task finished.

setInterval and why rhythm drifts.

re arms itself: each firing schedules the next eligibility deadline. But the same eligible vs runs gap applies to every single firing, with two compounding consequences:
Drift: if a firing gets delayed 30ms by other work, that lateness doesn't get "made up." Over time, actual firing times wander away from the ideal 100ms grid.
No pile up (mostly): browsers avoid letting interval callbacks stack into a backlog, if the loop is so busy that a firing is still pending when the next deadline passes, firings get coalesced/skipped rather than queued infinitely. The practical upshot: under load, setInterval silently drops beats.

So setInterval guarantees neither when each call happens nor how many calls happen. For anything that needs a steady visual rhythm, the right tool is requestAnimationFrame (rung 5). For "repeat with at least X gap between runs," the sturdier pattern is a recursive setTimeout, schedule the next run at the end of the current one, so a slow run naturally pushes the next one back instead of drifting into it:

Timer clamping: the floor under your delays.

Even the "at least" part of the delay has fine print. Hosts clamp timer delays in a few well known ways:
Nested timer clamping: per the HTML spec, once setTimeout/setInterval calls are nested more than a handful of levels deep (the spec uses a nesting level greater than 5), the delay is clamped to a minimum of 4ms. So a recursive loop does not spin as fast as the machine allows, after the first few iterations it settles to roughly 4ms per hop. Historically this clamp exists because pages used zero delay timer loops as busy loops and burned CPU/battery.
Background tab throttling: browsers heavily throttle timers in tabs that aren't visible, to once per second, and under stricter conditions far less often than that. If your app "stops working" when the user switches tabs, this is usually why. Exact policies vary by browser and evolve, so treat the specifics as "aggressive and getting more aggressive," not as fixed numbers.
General fuzz: hosts may add small amounts of jitter or align timers to internal wakeups (e.g., for power efficiency or side channel mitigation). Another reason a delay is a floor, not a schedule.

The consequence for design: timers are unsuitable as clocks. If you need to know how much time actually passed, measure it  inside the callback rather than assuming the delay you asked for is the delay you got.

Where tasks come from besides timers.

It's worth dwelling on non timer tasks, because timers give people a skewed picture (they're the only tasks you explicitly create at this rung).
Events: when a real user clicks, the host creates a task that dispatches the event, running all the listeners for that event within that one task. (Programmatic dispatch like is different: it runs synchronously inside your current task, like a function call. The task machinery is for events that originate outside JavaScript.)
postMessage: sending a message to your own window is a classic way to enqueue a task without timer clamping, the message task source has no 4ms floor. This is the ancestor of the modern yielding tools you'll meet at rung 9.
Network callbacks: data arriving triggers tasks that eventually call back into your code.

Different origins, same contract: each becomes one ticket, each ticket runs alone, with the stack starting empty.
Common misconception: " runs fn as soon as the current function returns." No, it runs after the current task completes, which is the entire top to bottom script or the entire event dispatch, not just the enclosing function. And even then it waits behind every task already in line, plus any clamping. means "later, at the back of the line," and the line can be long. (At rung 3 you'll meet a second misconception layered on this one, things that jump ahead of every task, but the fix is the same discipline: reason in queues, not in milliseconds.)

Reading the delay parameter as a scheduling statement.

Recasting common idioms with the ticket model:

Bold takeaway: every delay parameter is a not before constraint on a queue insertion, never a run time.

The workflow (copy this).

When you need to reason about (or debug) anything timer or task related, run this checklist:
Name the tickets. List every task in play: the currently running script/handler (itself a task), each timer registration, each event that will fire. One entry point = one ticket.
Mark eligibility, not execution. For each timer, write down when its ticket joins the queue (registration time + delay, adjusted for clamping if nested or backgrounded). Resist writing down "when it runs", you don't know that yet.
Replay the loop by hand. Start with the current task; run it to completion (all its synchronous code, including any synchronous loops). Then: pick the front eligible ticket, run it fully, repeat. Within one source, respect FIFO. If sources compete, note that the browser may prefer user input.
Find the gap. For any "why is this late/out of order?" question, the answer is almost always in the gap between eligibility and pickup: what task was running, or what was ahead in the queue?
Verify empirically. Log at registration and at execution. The difference is your real delay; compare it to the requested delay. In DevTools' Performance panel, you can literally see each task as a block on the main thread track, long blocks ahead of your timer are your gap, made visible.
Choose the right primitive. Need a repeat with a guaranteed gap becomes recursive setTimeout. Need to yield between work chunks becomes a zero delay task (knowing the 4ms clamp kicks in when nested; better primitives arrive at rung 9). Need real elapsed time becomes measure it. Need smooth animation becomes wait for rung 5; don't use timers.

Produce the artifact.

Build a timer honesty report: a small page that empirically demonstrates the three core claims of this lesson, delay is a minimum, the current task blocks everything, and nested zero delay timers get clamped.

Create:

Run it and check your predictions against reality:
Exp 1 should report slightly over 100ms (loop overhead), possibly much more if the machine is busy.
Exp 2 should report roughly 300ms for a 0ms timer, the ticket was eligible almost immediately, but the registering task ran a 300ms busy loop before yielding, and run to completion did the rest.
Exp 3 should show early hops near 0 1ms and later hops settling near a 4ms floor once the nesting clamp engages (exact values vary by browser and machine, the shape is the point).

Then extend it: switch to another tab for 10 seconds mid run and watch Exp 3's gaps balloon (background throttling). Write one sentence per experiment stating which claim it proves. If you can predict all three outputs before running, this rung is yours.

Pitfalls.
Treating the delay as elapsed time. Any logic of the form "the 500ms timer fired, therefore 500ms of game time passed" accumulates error. Measure real time inside the callback.
Using setInterval for work that can outlast the interval. If the callback sometimes takes longer than the period, you get drift and dropped beats with no error anywhere. Recursive setTimeout makes the gap explicit.
Assuming a single global FIFO. Cross source ordering is host chosen. Don't build logic that depends on a timer task running before an event task just because the timer was registered first.
"Fixing" race conditions with. Sometimes it genuinely works (it defers past the current task, letting the host finish something). But it encodes an ordering assumption you haven't named. Ask what you're waiting for; there's usually an event or callback that says so explicitly.
Forgetting that timers don't fire in a loop's dead time only, they wait for the whole task. A synchronous while loop of 2 seconds delays every timer by up to 2 seconds, regardless of their delays. No timer preempts running code, ever.
Zero delay chains as a "fast loop." After a few nested hops the 4ms clamp turns your "free" yield into a real per iteration cost. Fine for coarse chunking; wrong for anything hot.
Expecting timers to run in background tabs. Polling loops, countdowns, and heartbeats built on timers slow to a crawl when the tab hides. If it must keep accurate time across visibility changes, recompute from wall clock time when the tab returns.

Terms used.
Task (macrotask): one unit of work the event loop runs to completion, a script execution, a timer callback, an event dispatch. One task per loop turn.
Task queue: a FIFO holding eligible tasks. An event loop has one or more of them.
Task source: the category a task came from (timers, user interaction, networking, messaging.). Ordering is guaranteed within a source; the host picks between sources.
Turn: one iteration of the event loop, pick a task, run it to completion.
Eligible: the moment a timer's ticket actually joins the queue (registration time + delay, post clamping). Distinct from when it runs.
Timer clamping: host imposed minimums on timer delays, notably the 4ms floor for deeply nested timers and aggressive throttling in background tabs.
Run to completion: rung 1's law, a task, once started, runs until its stack is empty; nothing preempts it.
Drift: accumulated deviation of setInterval firings from their ideal schedule, caused by the eligibility to pickup gap.
postMessage: an API for sending a message that arrives as a task on the message task source, historically notable as an unclamped way to enqueue a task.

Going deeper.
WHATWG HTML spec, "Event loops" (html.spec.whatwg.org, section 8.1.7): the processing model itself. Read the definitions of task, task queue, and task source; skim the processing model steps and notice how little of it is about timers.
WHATWG HTML spec, "Timers": the actual setTimeout/setInterval algorithm, including the nesting level clamp. Shorter than you'd expect.
Jake Archibald, "Tasks, microtasks, queues & schedules": the canonical visual walkthrough. At this rung, read the task queue portions; the microtask half is rung 3's homework.
MDN, "The event loop" and the setTimeout reference page (the "reasons for delays longer than specified" section is a compact catalog of every clamp and throttle).
Poke at your own apps: open DevTools becomes Performance, record a few seconds of interaction, and identify individual tasks on the main thread flame chart. Matching real blocks to the ticket model is the fastest way to make this rung permanent.

Check yourself.
is registered, and immediately afterward the same task runs a synchronous loop for 900ms. Approximately when does fn run, and, precisely, why?
What ordering does the spec guarantee between two tasks from the same task source? Between tasks from different sources?
Explain the difference between a timer's ticket becoming eligible and the callback running. Which one does the delay parameter control?
Why does a recursive chain settle to roughly 4ms per hop instead of running flat out, and what is one historical reason hosts do this?
You need something to run every 100ms, and the work itself sometimes takes 150ms. What goes wrong with setInterval, and what pattern handles it better?

Answers
Around the 900ms mark (just after the busy loop ends), not at 200ms. The timer's ticket became eligible at 200ms, but no task can be picked up while another task is running, run to completion means the loop only returns to the queue when the current task's stack empties at 900ms.
Same source: strict FIFO, the order they became eligible is the order they run. Different sources: no guaranteed order; the host chooses which queue to service each turn and may prefer, e.g., user interaction tasks over timer tasks.
Eligibility is when the ticket joins the queue, registration time plus (clamped) delay. Running is when the loop actually picks the ticket, which is eligibility plus an unknowable wait behind the current task and anything ahead in line. The delay parameter controls only eligibility; it is a not before constraint.
The HTML spec clamps deeply nested timers (nesting level past a small threshold) to a minimum 4ms delay. Historically this was added because pages used zero delay timer loops as busy loops, wasting CPU and battery.
setInterval firings drift, and when the loop is congested beats get coalesced or dropped silently, the 150ms runs guarantee congestion. A recursive setTimeout that schedules the next run at the end of the current one gives a guaranteed gap instead of a pretend rate: slow runs push the schedule back explicitly rather than piling up.

TL;DR.
A task is one entry point into JS, a script run, an event dispatch, a timer callback. One task per loop turn, always to completion.
There are multiple task queues, keyed by task source; FIFO within a source, host's choice between sources (input can legally jump timers).
means "ticket becomes eligible after ≥ d ms", it schedules a queue insertion, never a run time.
= "back of the line, next available turn", it always runs after the current task finishes.
The gap between eligible and runs is where every timer surprise lives: look at the current task and the queue ahead.
Clamping puts floors under delays: 4ms for deeply nested timers, aggressive throttling in background tabs.
setInterval drifts and drops beats under load; recursive setTimeout gives a guaranteed gap instead.
Timers are not clocks, measure elapsed time with inside the callback.
Splitting work across tasks is how you yield the thread; that's a scheduling decision, and better primitives for it arrive at rung 9.


Part 7. Microtasks And Promises.

Microtasks and Promises.
There is a second, higher priority queue hiding inside the loop, promise callbacks land there, and it drains to empty before the loop touches anything else.

Tier: 3/10 Microtasks & Promises Lesson handle:

Intuition.

Picture the chef from Rung 1 again. He pulls a ticket off the rail (a task), cooks it start to finish, and only then looks at the rail again. That was the whole story until now.

Here's the missing piece: the chef also keeps a stack of sticky notes on the counter. Sticky notes are tiny follow ups, "taste the sauce", "plate this before it cools", things that must happen immediately after the current dish, not after every other ticket already on the rail. His rule is strict:

Before I even glance at the ticket rail, I clear every sticky note on the counter, including any new sticky notes I write while clearing the old ones.

That sticky note stack is the microtask queue. The tickets on the rail are tasks (Rung 2). And the strict clearing rule is the single most important fact in this lesson: microtasks don't just run "soon", they run before the next task, all of them, to exhaustion, even the ones spawned mid drain.

Why does the kitchen need two queues at all? Because some follow ups are only correct if nothing else happens in between. If the chef plated the dish, then handled three unrelated tickets, then came back to garnish it, the dish would be cold and the garnish would be wrong. Promises have exactly this problem: when a promise settles, its callbacks need to run at a moment when the world hasn't shifted under them, after the current code finishes (so they're predictably asynchronous), but before arbitrary other work (timers, clicks, network callbacks) gets a chance to mutate everything. The microtask queue is that moment, manufactured on purpose.

So from this rung onward, "asynchronous" is not one thing. There are (at least) two flavors:
Task flavored async (setTimeout, DOM events, message events): back of the rail. Other work, potentially lots of it, may run first.
Microtask flavored async (//, queueMicrotask, MutationObserver): sticky note. Runs as soon as the current run to completion finishes, before any task.

Almost every ordering puzzle you'll ever see is testing whether you know which flavor each line of code is.

What's actually happening.

Two queues, one loop.

The event loop you built in Rungs 1, 2 gets one amendment. The loop still pulls one task at a time and runs it to completion. But the moment the call stack empties, the loop performs a microtask checkpoint: it drains the microtask queue completely before doing anything else, before the next task, and (previewing Rung 5) before the browser considers rendering.

"Drains completely" is doing heavy lifting there. The task queue is served one item per loop turn. The microtask queue is served to empty, and "empty" is evaluated live: if microtask A enqueues microtask B, B runs in the same drain, right after A. The loop does not go back to the task queue until the microtask queue has nothing left, no matter how many generations of microtasks that takes.

This asymmetry is the design, not an accident:

The load bearing asymmetry: tasks share the loop, microtasks monopolize it until they're gone.

What lands in the microtask queue.

Three producers matter in the browser:
Promise reactions. Every, and callback runs as a microtask. Crucially, this is true even if the promise is already settled when you attach the callback. never calls cb synchronously, the spec forbids it. The callback is enqueued as a microtask and runs at the next checkpoint. This guarantee, a promise callback is always asynchronous, never sometimes sync sometimes async, is one of the main reasons promises were designed this way. (The old name for the alternative is "releasing Zalgo": an API that calls back synchronously on some code paths and asynchronously on others is a reliable source of heisenbugs, because caller code observes two different worlds.). The direct tap. It puts your function on the microtask queue with no promise ceremony. Before this existed, people wrote to get the same effect; queueMicrotask is the honest spelling and doesn't allocate a promise chain.
MutationObserver. When observed DOM changes happen, the observer's callback is delivered as a microtask, with all the accumulated mutation records batched into one call. This is why it's a microtask: if you make ten DOM mutations in one synchronous block, you want one callback with ten records after your code finishes, not ten interleaved callbacks stabbing into the middle of your function. The microtask checkpoint is the natural "your code just finished, here's everything that happened" delivery slot. (Historical footnote: MutationObserver shipped before promises were standard, and it's the workhorse Jake Archibald's classic "Tasks, microtasks, queues & schedules" post uses to demonstrate microtask timing.)

One clarification that saves grief later: the promise executor is not a microtask. In, the executor function runs synchronously, right now, during the call. Only the reactions ( and friends) are deferred. Rung 4 milks this distinction hard; for now, just tattoo it on: creating a promise is synchronous, reacting to one never is.

When checkpoints happen.

The HTML spec's rule, compressed: a microtask checkpoint runs whenever the JavaScript call stack empties, provided a checkpoint isn't already in progress. In practice that means:
After the main script finishes running to completion.
After each task's callback finishes.
After each individual callback the host invokes, not just "task sized" ones. If two separate event listeners fire for one click, microtasks queued by the first listener drain before the second listener runs (when the click is a real user click and the listeners are invoked as separate callbacks from the host). This surprises almost everyone the first time.
During a microtask drain itself, newly queued microtasks simply join the current drain (no nested checkpoint needed, the drain to empty rule already covers them).

The compact mental model: microtasks run at every "stack just hit zero" moment. You don't need to enumerate the cases; the stack empties rule generates all of them.

One worked example, traced honestly.

One example, fully traced, beats ten shallow ones. Predict the output before reading the trace:

The trace:
Synchronous pass (the current task, the script itself):
A logs.
setTimeout registers a timer; its callback will become a task later. Nothing logs.
produces an already settled promise. sees a settled promise, so it enqueues the C callback as a microtask immediately. The second attaches to the promise returned by the first, that promise is still pending (its fate depends on the C callback running), so E callback just waits, queued nowhere yet.
enqueues F as a microtask. Microtask queue is now.
G logs. Stack empties.
Microtask checkpoint, drain to empty:
C callback runs: logs C, enqueues D. The first 's returned promise now settles, which enqueues E callback. Queue.
F runs: logs F.
D runs: logs D.
E runs: logs E. Queue empty, drain over.
Next loop turn: the timer task is ready. Its callback runs: logs B.

Output.

Everything queued as a microtask, even D and E, queued mid drain, runs before the timer task ever gets a turn.

Two details in that trace repay attention:
Chained s are not one microtask. Each link in the chain is its own microtask, and a link is only enqueued when the previous link's promise settles. That's why E ran after D and F, not immediately after C: E callback wasn't even in the queue until C callback finished. Rung 4 turns this into a full accounting method; here you just need the shape.
FIFO within the queue. C was enqueued before F, so C ran before F. Microtasks are a plain first in first out queue, the drama is all in when the queue gets drained, not in exotic ordering within it.

Why microtasks exist at all.

It's worth stating the design rationale plainly, because it explains every property above.

The platform needed a way to run follow up code with two guarantees:
Never synchronously during the triggering call (kill Zalgo, callers must be able to rely on "my code after runs first").
Before anything else observes the world, no interleaved tasks, no rendering, no user input handling between "the operation completed" and "your reaction ran".

Tasks give you (1) but not (2): a follow up can have arbitrary other tasks, and paints, wedged in front of it. Running synchronously gives you (2) but not (1). The microtask queue is the precise instrument that delivers both: deferred until the stack empties, but ahead of all other work. That's also why the drain to empty rule exists: if microtask spawned microtasks were pushed to the next checkpoint, a promise chain would leak tasks and paints between its links, breaking guarantee (2) mid chain.

The cost of those guarantees is the failure mode: because nothing can preempt a drain, a microtask that always enqueues another microtask starves the entire runtime, no tasks, no rendering, no input. Forever. That's Rung 8's territory; for now, just notice that the same rule that makes promises trustworthy makes them capable of freezing a page as thoroughly as.

Naming note.

You'll see "macrotask" all over blog posts. The HTML spec never uses that word, spec land says task and microtask. "Macrotask" is community slang for plain tasks, invented so the two words sound parallel. Use "task" when you want to sound like you've read the spec; understand "macrotask" when you read Stack Overflow.

The workflow (copy this).

When you need to classify and predict async ordering in any snippet, code review, debugging, interview whiteboard, run this routine:

Step 1, Label every callback registration with its queue. Go line by line through the synchronous code and tag each deferred callback: setTimeout/setInterval/event/postMessage becomes TASK. ///queueMicrotask/MutationObserver becomes MICROTASK. Plain function calls and promise executors becomes SYNC (they run now).

Every callback in a snippet gets exactly one of three labels, sync, microtask, or task, and the label decides everything.

Step 2, Run the sync pass. Execute the code mentally, top to bottom, logging sync output and building two lists: the microtask queue and the task queue, in registration order. Remember: a on an already settled promise enqueues immediately; a on a pending promise enqueues nothing yet, write it in the margin as "waiting on X".

Step 3, Drain microtasks, honoring mid drain additions. Pop the microtask list front to back. When a microtask enqueues another microtask (directly, or by settling a promise something is waiting on), append it to the same list and keep going until the list is empty.

Step 4, Take one task, then go back to Step 3. Pop one task, run it (its body may enqueue more of both kinds), then drain microtasks again. Repeat.

Step 5, Sanity check with the two invariants. (a) No task output ever appears between the end of the sync pass and the end of the first drain. (b) Within each queue, first registered runs first. If your predicted output violates either, you mis labeled something in Step 1, go back.

This is deliberately mechanical. Rung 4 extends it to handle await and multi link chains precisely; the five steps above are the chassis it bolts onto.

Produce the artifact.

Build a queue probe, a tiny self contained HTML file that empirically demonstrates every claim in this lesson. You'll reuse it whenever you meet an unfamiliar API and need to know which queue it uses.

Create:

Open it in a browser and verify, in the output:
Experiment 1 prints sync, then both microtasks (in registration order, before queueMicrotask), then the task. Three flavors, correctly ranked.
Experiment 2 prints the sync line, then one MutationObserver callback carrying three records, then the task. That's the batching at the checkpoint behavior, proof the observer is microtask flavored.
Experiment 3 prints five microtask generations, then the task, even though the task was queued before any generation existed. Drain to empty, demonstrated with a bounded chain (five generations, not infinite, the unbounded version is the Rung 8 starvation demo, and it will freeze the tab).
Experiment 4 is the reusable part: hand probe any scheduling API, and its callback's position relative to the fence tells you its flavor. Uncomment the MessageChannel line and predict its label before you look. Keep this file; you'll feed it new APIs for years.

Done means: all four experiments produce the predicted output, and you can explain each line's position using only the vocabulary of this lesson.

Pitfalls.
Assuming on a settled promise runs synchronously., cb is always a microtask, never a synchronous call. Code that does reads undefined every time, even when p was settled long ago. The fix is structural: consume the value inside the reaction, not after it.
Confusing the executor with the reactions. The function you pass to runs synchronously during construction. People see Promise and assume everything nearby is deferred; only the side is.
Treating and as interchangeable "run soon" spellings. They are different queues with different guarantees. The microtask runs before any other task and before rendering; the timeout can have unbounded other work (and paints, and user input) in front of it. Pick by required guarantee, not by habit.
Forgetting that mid drain microtasks join the current drain. If your handler queues more microtasks (or extends a chain), no task will run until the entire cascade finishes. A "small" per item over a large array processed recursively via microtasks blocks the loop exactly like a synchronous for loop.
Expecting one MutationObserver callback per mutation. You get one callback per checkpoint with all records batched. Code that assumes breaks the first time two mutations happen in the same synchronous block.
Saying "macrotask" in spec discussions and then looking for it in the spec. It isn't there. The spec's words are task and microtask; knowing that saves you from misreading spec text (and flubbing a pedantic interview follow up).
Believing microtasks can be preempted "if they take too long". Nothing preempts a drain. Not rendering, not input, not timers. The runtime has no escape hatch; only your code returning control ends the drain.
Common misconception: "Promises are just a nicer syntax for callbacks, same timing, better ergonomics." No. Wrapping a callback API in a promise changes when the callback runs: promise reactions are always deferred to a microtask checkpoint, even if the underlying operation completed synchronously. This is a deliberate semantic upgrade (predictable asynchrony), and it means promisifying code can change observable ordering, occasionally breaking code that accidentally depended on synchronous callback timing.

Terms used.
Microtask, a unit of work on the microtask queue; runs at the next microtask checkpoint, before any task.
Microtask queue, FIFO queue drained to empty whenever the call stack empties; fed by promise reactions, queueMicrotask, and MutationObserver.
Microtask checkpoint, the spec's name for the "drain the microtask queue now" step; performed whenever the stack empties, unless a checkpoint is already running.
Drain to empty rule, microtasks enqueued during a drain run in that same drain; the loop proceeds only when the queue is truly empty.
Promise reaction, a callback registered with //; enqueued as a microtask when (and only when) its promise settles.
Executor, the function passed to; runs synchronously during construction (not a microtask).
Settled, a promise that is either fulfilled or rejected; attaching a reaction to a settled promise enqueues the reaction immediately (as a microtask)., platform API that enqueues fn directly on the microtask queue.
MutationObserver, API that batches DOM mutation records and delivers them in a single microtask flavored callback.
Zalgo (releasing Zalgo), community name for the bug class caused by APIs that call back synchronously on some paths and asynchronously on others; the always async rule for promise reactions exists to prevent it.
Task / "macrotask", Rung 2's queue items; "macrotask" is community slang, not spec vocabulary.
Starvation, one queue refilling itself so the loop never serves anything else; microtasks are the sharpest instrument for causing it (detailed in Rung 8).

Going deeper.
WHATWG HTML spec, event loop processing model and "perform a microtask checkpoint": the normative definition of everything in this lesson. Read the checkpoint algorithm itself; it's short, and seeing "while the microtask queue is not empty" in spec text makes the drain to empty rule feel inevitable rather than arbitrary.
Jake Archibald, "Tasks, microtasks, queues & schedules": the canonical interactive walkthrough, including the famous two listeners one click example and animated queue diagrams. If one resource in this guide is unskippable, it's this one.
ECMAScript spec, jobs and HostEnqueuePromiseJob: the JS language side of the story. The ES spec defines promise "jobs" abstractly and delegates when they run to the host; HTML's answer is "the microtask queue". Reading the seam between the two specs explains why promise timing lives in the HTML spec at all.
Rung 4 of this guide is the direct continuation: await desugaring, per link chain accounting, and the full paper method for arbitrary ordering puzzles.
Rung 8 picks up the starvation thread: what happens when a drain never ends, how to see it in profilers, and how to fix it.

Check yourself.
State the drain to empty rule precisely, including what happens to microtasks enqueued during a drain, and contrast it with how the task queue is served.
What does this print, and why?
You call on a promise that settled five minutes ago. When does cb run, and what design principle does that timing protect?
You make three DOM mutations in one synchronous block under a MutationObserver. How many callbacks fire, when, and why is that delivery slot the right one?
Name the three main microtask producers in the browser, and one API from Rung 2 that is task flavored and often mistaken for "the same thing" as queueMicrotask.

Answers
At a microtask checkpoint (whenever the call stack empties), the loop pops microtasks front to back until the queue is empty; microtasks enqueued during the drain join the same drain and run before it ends. The task queue, by contrast, yields one item per loop turn, items added while a task runs wait for future turns. The sync pass logs 4 and enqueues: microtasks (registration order, the on a settled promise enqueues immediately, before executes) and task. The checkpoint drains 1 then 3; the next loop turn runs the timer task, logging 2.
cb is enqueued as a microtask the moment is called (the promise is already settled) and runs at the next checkpoint, never synchronously during the call. This protects the always async guarantee: a promise reaction has exactly one observable timing, eliminating the sync sometimes/async sometimes bug class ("releasing Zalgo").
One callback, delivered as a microtask at the next checkpoint after your synchronous block finishes, carrying all three mutation records batched. It's the right slot because your code has fully finished mutating (so the records are complete and consistent) but no other task or rendering has intervened yet.
Producers: promise reactions (//), queueMicrotask, and MutationObserver. The task flavored impostor, it defers, but to the back of the task line, with no before other tasks guarantee.

TL;DR.
The loop has two queues: tasks (one per turn) and microtasks (drained to empty at every checkpoint).
A microtask checkpoint happens whenever the call stack empties, after the script, after every task, after every individual callback.
Drain to empty: microtasks queued mid drain run in the same drain; no task runs until the queue is truly empty.
Microtask producers: promise reactions, queueMicrotask, MutationObserver. Task producers: timers, events, messages.
Promise reactions are always asynchronous, even on already settled promises, killing the sync/async ambiguity bug class.
The executor in runs synchronously; only the reactions are deferred.
Each link is its own microtask, enqueued only when the previous link's promise settles.
Microtasks exist to deliver both guarantees at once: deferred past the current code, but ahead of all other work and rendering.
The price: nothing preempts a drain, self refilling microtasks starve tasks, rendering, and input completely (Rung 8).
"Macrotask" is slang; the spec says task and microtask.


Part 8. The Ordering Algorithm.

The Ordering Algorithm.
A repeatable paper and pencil method that solves any task/microtask ordering puzzle, including await, chained, and already settled promises, without guessing.

Tier: 4/10 The Ordering Algorithm Lesson handle:

Intuition.

You already have the three ingredients from the rungs below: one thread that runs each job to completion (Rung 1), a task queue that timers and events feed (Rung 2), and a microtask queue that drains to empty before the loop moves on (Rung 3). This rung is where the ingredients become a recipe, a fixed, mechanical procedure that produces the output order of any snippet, every time.

The handle: every ordering puzzle is the same three beat drum, sync to the bottom, drain the microtasks, take one task, repeat.

Why does this deserve its own rung? Because knowing the pieces is not the same as being able to execute them under pressure. Ordering puzzles are a staple of interviews and, far more importantly, of real debugging sessions ("why did my state update land after the fetch handler read it?"). People who "kind of know" the model still get these wrong, and they get them wrong in predictable places:
await looks like magic. It isn't. It desugars into promise reactions with exact, spec defined placement. Once you know what await compiles down to, an async function is just another promise chain you can trace.
Already settled promises feel like they should run "immediately." They never do. Settled or not, attaching a reaction always queues a microtask. The promise's state affects when the microtask gets queued, never whether the queue is bypassed.
Chained calls look like one unit. They aren't. Each link in the chain is its own microtask, and the links interleave with other chains link by link, like two zippers meshing.
looks async. The executor runs synchronously, right now, on the current stack. Only the reactions are deferred.

If you internalize those four facts plus the three beat drum, there is no JavaScript ordering puzzle you cannot solve on paper. That's a strong claim, and this lesson earns it by giving you a bookkeeping method, three columns and a program counter, that you execute like a CPU executes instructions. No intuition required at solve time; the intuition is baked into the method.

One scoping note: this rung is browser flavored and rendering free. Node's phase carousel (Rung 6), process.nextTick (Rung 7), and where rendering slots in (Rung 5) each add refinements, but they add queues and stops, they never change the drum pattern. Master the pattern here and the later rungs are configuration, not re learning.

What's actually happening.

The recipe, precisely.

Here is the event loop's inner algorithm at the resolution this rung needs, a simplification of the WHATWG HTML spec's "event loop processing model," with rendering deliberately omitted until Rung 5:
Take one task from the task queue. (The initial script execution is itself a task.)
Run it to completion. Nothing interrupts it. Synchronous code runs to the bottom; anything it schedules just gets queued.
Perform a microtask checkpoint: drain the microtask queue to empty. Microtasks queued during the drain also run in this same drain (Rung 3's drain to empty rule).
Go to 1.

The loop's whole life: one task, then drain every microtask (including newly spawned ones), then, and only then, the next task.

Two consequences that fall straight out of this recipe:
Microtasks queued during a task run before the next task, no matter how long ago that next task was queued. A queued a full second ago still waits for every microtask spawned by the currently running task.
A microtask can delay tasks indefinitely by queueing more microtasks (that's the starvation story of Rung 8), but a task can never jump the microtask drain.

Fact 1: what await desugars to.

async/await is syntax over promises. When an async function hits:
expr is evaluated synchronously, right now. If expr is a function call, that whole call runs on the current stack before anything pauses.
The awaited value is wrapped as if by, a plain value becomes an already resolved promise; a promise (technically, any thenable) is adopted.
The async function suspends, and the rest of the function body, everything after the await, is attached as a reaction to that promise, exactly as if you'd written it inside a callback.
Control returns synchronously to the caller of the async function. This is the step people forget: the caller's code after the call site keeps running immediately.
When the awaited promise settles, the continuation is queued as a microtask. When that microtask runs, the function resumes where it left off.

So this:

behaves like this:

Key corollary: still yields. suspends the function and queues the continuation as a microtask, even though 42 was never pending anything. await is a scheduling point, not just an unwrapping operator. (In modern engines, per the ECMAScript spec's streamlined await semantics, awaiting an already resolved native promise or plain value costs one microtask "tick." Awaiting a thenable that isn't a native promise costs extra ticks because the adoption machinery itself runs through microtasks, a corner worth knowing exists, though puzzles rarely hinge on it.)

Also: an async function always returns a promise, and it runs synchronously up to the first await. Calling an async function is not "scheduling it for later", its top section runs on your stack right now, like any function call.

Fact 2: already settled promises still queue microtasks., the promise is born settled. Does cb run right away? Never. Attaching a reaction to a settled promise queues the reaction as a microtask immediately; attaching to a pending promise stores the reaction, and it's queued as a microtask when the promise later settles. In both cases the callback runs from the microtask queue, never synchronously from.

Why the spec insists on this: consistency. If sometimes ran synchronously (settled) and sometimes asynchronously (pending), the same line of code would have two different reentrancy behaviors depending on race outcomes, a classic source of heisenbugs. The rule "reactions are always asynchronous, always microtasks" means code after on the current stack always runs before the callback. (This is the "Zalgo" problem in JavaScript folklore: an API that's sometimes sync, sometimes async is a footgun. Promises fixed it by fiat.)

Fact 3: the executor is synchronous.

The function you pass to, the executor, is invoked synchronously by the constructor, before even returns. People conflate "promise" with "asynchronous" and assume the whole construct is deferred. Only the reactions (// callbacks, and post await continuations) are deferred. The executor, and any code inside it before you call resolve, is plain synchronous code. Calling resolve inside it doesn't run reactions either, it just settles the promise, which queues any attached reactions as microtasks.

Fact 4: one microtask per link.

Each returns a new promise that settles only when its callback has run (and, if the callback returned a value, with that value). So link 2 can't even be queued until link 1's microtask has executed and settled the intermediate promise. Two chains therefore interleave link by link: a1 runs (settling chain A's intermediate promise, queueing a2), then b1 (queueing b2), then a2, then b2. Chains are zippers, not blocks.

The await translation of this: each await in an async function is one suspension = (at least) one microtask, so two async functions with multiple awaits interleave the same way, one segment at a time.

One more chain rule worth having: if a callback returns a promise, the chain's next link waits for that inner promise, and the adoption process itself consumes additional microtask ticks (the outer promise machinery attaches handlers to the returned promise). The practical takeaway: inside a delays the next link by more than one tick relative to returning a plain value. You rarely need to count those extra ticks precisely, flag it as "this chain falls behind by a couple of ticks here" and rank accordingly.
Common misconception: "await pauses everything until the promise settles." No, await pauses only that async function, and it returns control to the caller synchronously. The rest of the program keeps running. An async function is a resumable bookmark, not a blocking wait. Corollary misconception: " on an already resolved promise runs synchronously." Also no, reactions are always microtasks. There is no code path where a callback runs on the same stack that attached it.

The bookkeeping model.

To execute the recipe on paper you track exactly three lists and a cursor:

That's the whole machine. Everything else is discipline in applying it.

The workflow (copy this).

Here is the method. Follow it literally, the entire point is that it works when your intuition doesn't.

Step 0, Draw three columns: MICRO, TASK, OUT. The current position in the code is your program counter.

Step 1, Run the script top to bottom, synchronously. As you walk each line:
becomes append x to OUT.
becomes append fn to TASK (annotate the delay if delays differ; equal delays keep queue order).
on an already settled promise becomes append cb to MICRO. On a pending promise becomes note it as "attached, waiting" next to whatever settles it.
becomes step into the executor and keep walking; it's synchronous. settles the promise: any already attached reactions go to MICRO now; future s on it behave as already settled.
Calling an async function becomes step into it and keep walking synchronously until the first await.
becomes evaluate expr synchronously (step into calls!). Then mark the rest of the function as a continuation: if the awaited value is a plain value or settled promise, append the continuation to MICRO; if pending, mark it "waiting on P". Then jump back to the caller and keep walking the caller's next line.

Step 2, Drain MICRO. Pop the front microtask, run it to completion with the same rules (it may append to MICRO or TASK). Repeat until MICRO is empty. New microtasks added during the drain run in this drain.

Step 3, Pop ONE task from TASK. Run it to completion with the same rules.

Step 4, Go to Step 2. Alternate drain MICRO / one task until both queues are empty. OUT is your answer.

Sanity checks before you commit to an answer:
Did every await produce a suspension? (Even.)
Did you return to the caller at each await, rather than continuing inside the async function?
Did chained s go in one link at a time, not as a block?
Did all microtasks, including ones queued by microtasks, run before the next task?

Produce the artifact.

Now execute the workflow on a puzzle that exercises all four facts. Predict before reading the trace, write your answer down, honestly, then check.

Run the ledger:

Task 1: the script itself.

Microtask checkpoint (drain to empty):

MICRO empty. Take one task: t2 becomes. Both queues empty; done.

Final output.

Every trap in one puzzle: foo ran synchronously to its first await (3 before 7); still suspended (4 came after 10, not after 3); the executor was synchronous (7 before 10); bar's body ran synchronously inside a microtask (6 right after 4, evaluating the awaited expression doesn't wait for anything); the two chains interleaved link by link (4/6, 8, 5, 9, not 4 6 5 then 8 9); and the timeout, queued on line 3 of the whole program, ran dead last, because a task never outranks pending microtasks. (Note the exact 5 vs 8 vs 9 interleaving here relies on bar returning a native promise with the modern one tick await; the method still gives you the answer, you just have to be honest about which tick each continuation gets queued on. When a puzzle hinges on adoption tick counts, real interviewers accept "these land within a tick or two of each other, here's why", and the reliable orderings, sync before micro before task, never wobble.)

The sequence view of the same run:

One task, then the whole microtask cascade, including microtasks born mid drain, and only then does the year old timeout get its turn.

Your artifact for this rung: take this puzzle (or any ordering puzzle you've been burned by), and produce the full three column ledger by hand, every row, no skipped steps. Then verify by pasting the code into a browser console or node. If your ledger and the runtime disagree, find the exact row where they diverge; that row is your personal misconception, named and fixed. Repeat with one puzzle you write yourself that specifically targets that row.

Pitfalls.
Treating an async call as "scheduled for later." foo runs synchronously to its first await. If its top section throws, it throws. into a rejected promise, but the side effects before the await happened on your stack, in order.
Forgetting to return to the caller at await. The single most common trace error: people keep walking the async function's body. At every await, physically move your finger back to the call site.
Running on a settled promise synchronously. Reactions are always microtasks. Code after the line always beats the callback.
Collapsing a chain into one microtask. One link = one microtask, and each link is only queued when the previous link's promise settles. Chains interleave.
Forgetting that await's operand is evaluated eagerly. In, bar's synchronous body runs before any suspension. The suspension is on the result, not the call.
Assuming order by queue time, globally. Queue time only orders tasks against other tasks. Against microtasks it always loses the current turn.
Counting adoption ticks with false precision. and awaiting non native thenables add extra microtask ticks. Know that the delay exists; don't bet an answer on the exact count unless you've verified the engine behavior.
Trusting console experiments run in DevTools mid page. A live page has other tasks (rendering adjacent work, extension scripts) interleaving. For clean verification use a bare or a fresh about:blank tab.

Terms used.
Task (macrotask): a unit of work from a task source (timer, event, message); one runs per loop turn. (Rung 2)
Microtask: promise reaction, await continuation, queueMicrotask callback, or MutationObserver delivery; drained to empty after each task. (Rung 3)
Microtask checkpoint: the spec's name for the drain to empty step.
Executor: the function passed to; runs synchronously in the constructor.
Reaction: a callback attached via //; always runs as a microtask.
Continuation: the remainder of an async function after an await; queued as a microtask when the awaited promise settles.
Settled: a promise that is either fulfilled or rejected (no longer pending).
Thenable: any object with a method; promises adopt thenables, which costs extra microtask ticks.
Desugar: rewriting syntax (like await) into the more primitive constructs (promise reactions) it's defined in terms of.
Run to completion: no job (task or microtask) can be preempted mid execution. (Rung 1)

Going deeper.
Jake Archibald, "Tasks, microtasks, queues & schedules", the canonical animated walkthrough of exactly this rung's material; do its interactive quizzes with your three column ledger.
WHATWG HTML spec, "Event loops" section (8.1.7), read "perform a microtask checkpoint" and the processing model steps; it's shorter than its reputation.
ECMAScript spec: Await abstract operation and PerformPromiseThen, where "one microtask per link" and await's desugaring are actually defined.
V8 blog, "Faster async functions and promises", the history of how many ticks await costs and why modern engines settled on the streamlined semantics.
Write five puzzles for a friend (or your cousin) and grade their answers with your ledger, generating puzzles teaches the edge cases faster than solving them.
Preview of the next rungs: Rung 5 inserts rendering opportunities between loop turns of this exact algorithm; Rungs 6, 7 swap the single task queue for Node's phase carousel and add the nextTick queue ahead of MICRO. The drum pattern survives both.

Check yourself.
What are the three beats of the ordering recipe, and which beat runs to exhaustion vs. exactly once?
In, what's the output order, and why does y land where it does?
and are set up back to back. What order do a/b/c/d run in, and what mechanism forces that order?
Does the executor of run synchronously or asynchronously? What about the callback passed to on a promise that is already settled?
A was queued 500ms ago. The currently running task queues a microtask, which queues another microtask. What runs first once the current task ends, and why?

Answers
(a) Run the current task's synchronous code to the bottom; (b) drain the microtask queue to empty, including microtasks queued during the drain; (c) take exactly one task from the task queue. Then repeat from (b). i.e., the drain runs to exhaustion, the task beat takes one item per turn. f runs synchronously to its first await (printing x). wraps via the equivalent of Promise.resolve and suspends f, queueing the rest as a microtask, and returns control to the caller, so z prints next. When the stack empties, the microtask checkpoint runs the continuation: y. Each link is a separate microtask, and link 2 of each chain can only be queued after link 1's microtask runs and settles the intermediate promise. So the chains interleave link by link: a runs (queueing b), c runs (queueing d), then b, then d.
The executor runs synchronously, inside the constructor, before returns. A callback never runs synchronously, even on an already settled promise it is queued as a microtask; the promise being settled only means the microtask is queued immediately rather than later.
Both microtasks run first, the first one, then the one it queued (same drain, drain to empty rule), and only then does the timeout's task run. Task queue age is irrelevant: the microtask checkpoint after the current task always completes before the next task is taken.

TL;DR.
The whole algorithm: run sync code to the bottom becomes drain microtasks to empty becomes take ONE task becomes repeat.
An async function runs synchronously until its first await, then returns control to its caller immediately.
= wrap x with Promise.resolve, suspend, queue the rest of the function as a microtask when it settles, even for plain values like.
The operand of await is evaluated eagerly and synchronously, runs all of bar's sync body before suspending.
callbacks are always microtasks, an already settled promise just queues the microtask immediately; nothing ever runs reactions synchronously.
The executor is synchronous; only reactions are deferred. resolve settles, it doesn't run anything.
Each link = one microtask, queued only when the previous link settles, so parallel chains interleave link by link.
Returning a promise from (or awaiting a non native thenable) costs extra adoption ticks, know it exists, don't over count.
Tasks never jump the microtask drain, no matter how long they've been waiting.
Solve puzzles with the three column ledger (MICRO / TASK / OUT + program counter), then verify in a clean runtime and hunt the exact row where you diverged.


Part 9. Rendering And Raf.

Rendering and requestAnimationFrame.
Rendering is not something the browser does after every task, it's an opportunity the loop may take between tasks, and requestAnimationFrame is your only callback guaranteed to run inside that rendering turn, right before the pixels change.

Tier: 5/10 Rendering & requestAnimationFrame Lesson handle:

Intuition.

Through rung 4, the loop had two kinds of work: tasks (the ticket rail) and microtasks (the sticky notes). That model explains every console.log ordering puzzle, but it says nothing about when the user actually sees anything. Pixels have to get onto the screen somehow, and the loop is the only thread available to do it (for the style/layout part, at least). So where does painting fit?

Here's the handle from the ladder: the browser is a flipbook artist. You hand it instructions, "make this div red, move that box left", and it does not redraw the page after every instruction. It finishes your whole page of instructions (the current task, plus every microtask that follows), and only then steps back and asks: does this turn of the loop deserve a new page in the flipbook? Most turns of the loop, the answer is no, nothing visible changed, or the screen isn't ready for a new frame yet. When the answer is yes, the browser runs a fixed pipeline: it reads your sticky note marked "before you draw" (requestAnimationFrame callbacks), recalculates styles, figures out where every box goes (layout), paints, and composites the result to the screen.

Two enormous practical consequences fall out of this picture:
You can mutate the DOM a thousand times in one task and pay for one render. The flipbook artist doesn't draw intermediate pages. Set el.style.width fifty times synchronously; the user sees only the final value. DOM writes are cheap notes to self; rendering is the expensive part, and it's batched.
If you want to run code once per frame, right before the frame is drawn, there is exactly one correct tool: requestAnimationFrame. Timers (setTimeout) are tasks, they have no relationship with the frame cadence, so they drift, double fire between frames, or miss frames entirely. rAF callbacks are stapled to the rendering steps themselves.

And one trap: the artist normally defers the expensive measuring work (layout) until the rendering steps. But if you ask a measurement question mid task, "how tall is this element right now?" via offsetHeight after you just dirtied styles, the browser is forced to stop and do layout immediately, synchronously, inside your task so it can answer honestly. Do that in a loop, alternating writes and reads, and you force a fresh layout on every iteration. That's layout thrashing, and it's one of the most common self inflicted performance wounds in front end code.

This rung is about making the rendering half of the loop as mechanical as the microtask half became in rungs 3 4.

What's actually happening.

Rendering is a step in the loop, not a separate system.

The WHATWG HTML spec defines the event loop's processing model as, roughly, a forever loop:
Pick one task from one of the task queues (the browser chooses which queue, task sources let it prioritize input over, say, timers).
Run that task to completion.
Perform a microtask checkpoint, drain the microtask queue to empty (rung 3's drain to empty rule).
Update the rendering, if this is a rendering opportunity.
Go to 1.

Step 4 is the new material, and the load bearing phrase is rendering opportunity. The spec deliberately does not say "render after every task." It says the browser decides, per loop turn, whether now is a good moment to produce a frame. The decision is driven mostly by:
Display refresh / vsync. A 60Hz display can only show a new frame roughly every 16.7ms (1000ms / 60). Producing frames faster than the display can show them is wasted work, so the browser aligns rendering opportunities with the display's refresh signal. On a 120Hz display, opportunities come roughly every 8.3ms. (Numbers here are the arithmetic of refresh rates, not measured claims, real timing wobbles with load.)
Whether there's anything to show. Hidden tabs, offscreen iframes, and documents with no visual changes typically get no rendering opportunities at all, which is exactly why requestAnimationFrame callbacks generally don't fire in background tabs.
Throttling policy. The browser may reduce frame rate for low battery, occluded windows, etc.

So between two consecutive frames at 60Hz, the loop might run dozens of tasks (a few timer callbacks, some network fetch completions, an input event) and take the rendering opportunity only once. Conversely, if one task takes 200ms, the loop can't reach step 4 at all during that time, about twelve 60Hz frame slots go by with nothing drawn. That's jank, and it's a direct corollary of run to completion (rung 1): rendering shares the thread with your code and can't preempt it.

The loop only sometimes branches into rendering, one frame can span many tasks, and one slow task can starve many frames.

The rendering steps, in order.

When the browser takes a rendering opportunity, "update the rendering" is itself a fixed sequence. Simplified to the parts you can observe from JavaScript:
Flush autonomous callbacks that belong to the frame. This includes running resize and scroll event steps, evaluating media queries, and, critically, running the animation frame callbacks: everything registered with requestAnimationFrame since the last frame runs now, in registration order, all in one go. Each rAF callback is followed by a microtask checkpoint like any other callback (rung 3: checkpoints happen whenever the stack empties after a callback), so promises resolved inside a rAF callback run before the next rAF callback.
Run IntersectionObserver and (per spec ordering) ResizeObserver style observation steps. These are "rendering adjacent": they're not tasks you queue, they're delivered as part of the frame production process, after layout information is fresh. More on them below.
Style recalculation. Figure out the computed style of every element whose style inputs changed.
Layout (reflow). Compute the geometry, position and size of every box affected by the changes.
Paint. Record/rasterize the visual output of the boxes into layers.
Composite. Combine the layers, apply transforms/opacity, and hand the final frame to the display pipeline.

Two properties of this pipeline matter enormously:

rAF runs before style/layout/paint, not after. A common mental slip is "rAF fires when the frame is painted." No, it fires at the start of the frame's production, precisely so that whatever you mutate inside it gets included in this frame. The browser is saying: "I'm about to draw. Last chance to change anything." That's what makes rAF the right place for animation: mutate in rAF, and your change is picked up by the immediately following style becomes layout becomes paint, with zero chance of landing mid frame or being drawn twice.

Later stages are skipped when possible. Change transform or opacity on a composited layer and the browser can often skip layout and paint entirely, redoing only composite, which is why those two properties are the cheap ones for animation. Change width and you dirty layout, which dirties paint, which dirties composite: the whole pipeline reruns for the affected subtree. This is the mechanical basis for the standard advice "animate transform/opacity, not top/left/width/height."

Why rAF beats timers for animation.

Suppose you animate with. Three problems, all structural:
Timers are tasks with a minimum delay (rung 2), not an exact one. Your 16ms timer fires at 16ms + (whatever else was on the rail) + clamping. The callback cadence drifts against the display's fixed cadence, so you alternate between missing frames (visible stutter) and firing twice between frames (wasted work, the first mutation is never seen, because rendering batches).
Timers keep firing when nothing can be shown. Background tab? Your setTimeout chain keeps burning CPU (browsers clamp background timers heavily, but the model is still "runs regardless of display"). rAF simply stops when there are no rendering opportunities and resumes when the tab is visible, pause for free.
Timers don't know the refresh rate. Hard coding 16 assumes 60Hz. On a 120Hz display you animate at half the possible smoothness; on a throttled 30Hz situation you fire callbacks that go nowhere.

fixes all three by contract: cb runs once, at the next rendering opportunity, before that frame is produced. To animate, you re register inside the callback:

The timestamp argument is the frame's reference time and is the same value for every rAF callback in the same frame, so multiple independent animations that read the argument (instead of calling themselves) stay perfectly in sync. Always compute animation state from elapsed time, never from "pixels per callback": rAF's rate varies with the display, and time based math is what keeps one second of animation equal to one second on every machine.

One ordering fact worth pinning: rAF callbacks registered during a task run after that task and its microtasks, but they are not ordinary tasks, they're stapled to the rendering steps. So in a single turn: task code becomes microtask drain becomes (if rendering opportunity) rAF callbacks becomes style/layout/paint. A and a registered in the same task can run in either order relative to each other depending on when the next rendering opportunity falls, which is a nice puzzle check that you've absorbed "rendering is an opportunity, not a queue position."
Common misconception: "The browser repaints after every DOM change", and its cousin, "reading offsetHeight is just reading a property." Both are wrong in the same direction. DOM writes never paint synchronously; they mark things dirty and rendering happens later, batched, at the next rendering opportunity. But reads of layout dependent properties (, getBoundingClientRect, getComputedStyle for layout affected values, scrollTop.) can force the browser to run style + layout synchronously, right now, inside your task if styles are dirty, that's forced synchronous layout. Writes are lazy; reads are eager. The bug pattern is interleaving them.

Layout thrash: the write/read ping pong.

Forced synchronous layout once per task is usually invisible. The disaster is the loop:

Iteration 1 reads offsetHeight, layout runs. Then it writes height, layout is dirty again. Iteration 2 reads, layout must rerun for the whole dirtied scope, because the browser can't answer the measurement question from stale geometry. With n items you pay for n synchronous layouts inside one task, when one would have sufficed. The fix is always the same shape, separate the phases: read everything, then write everything:

All reads happen against one consistent layout; all writes dirty it once; the rendering steps clean it up once. Libraries and patterns like "measure in rAF, mutate after" are just this discipline institutionalized. (If you need a read and a write phase per frame, a common arrangement is: reads at the top of your rAF callback, layout is typically clean at frame start, writes at the bottom.)

Interleaved write becomes read forces one synchronous layout per pair; read all then write all pays for at most one.

IntersectionObserver and ResizeObserver: rendering adjacent callbacks.

Before these APIs, answering "is this element on screen?" or "did this element change size?" meant polling with layout forcing reads inside scroll handlers, thrash by design. The observers invert the model: the browser already computes geometry during the rendering steps, so it delivers the answers as part of frame production, when the information is fresh and free.
IntersectionObserver tells you when a target's intersection with a root (viewport by default) crosses thresholds. Deliveries are asynchronous and batched around the rendering steps, you get entries computed from real, post layout geometry, without ever forcing layout yourself. This is the correct primitive for lazy loading images, infinite scroll sentinels, and visibility analytics.
ResizeObserver tells you when an element's box changes size, delivered during the rendering steps after layout and before paint, so you can react to the new size in the same frame. Because your reaction might change layout again, the spec reruns observation delivery in a loop within the frame, with a depth limit rule (each iteration may only deliver for elements deeper in the tree) and reports an error ("ResizeObserver loop.", you may have seen it in consoles) rather than allowing an infinite same frame cycle.

The classification worth remembering: event listeners are task driven; rAF, IntersectionObserver, and ResizeObserver are frame driven. A scroll event can fire more often than frames are produced (and its handler runs as ordinary task work); an IntersectionObserver fires with the frames, exactly as often as makes visual sense.

The workflow (copy this).

When the question is "how do I run code relative to rendering?" or "why is this animation/measurement slow?", walk this decision path:
Classify the work.
Visual change every frame (animation, drag feedback, canvas draw) becomes requestAnimationFrame, re registered each frame, state computed from the timestamp argument.
"Tell me when it's visible" becomes IntersectionObserver.
"Tell me when it changes size" becomes ResizeObserver.
Work with no visual deadline becomes an ordinary task (or, ahead: scheduler.postTask, rung 9); don't put it in rAF, where it competes with frame production.
Pick cheap properties when animating. Prefer transform and opacity (composite only on the happy path). Treat animating as a deliberate choice that reruns layout every frame.
Audit read/write interleaving. In any code that touches many elements: list the layout reads (, getBoundingClientRect, scrollTop, computed layout styles) and the style/DOM writes. If they alternate, refactor to read phase then write phase.
Predict the frame. For ordering questions, extend rung 4's three beat drum with the rendering branch: sync to the bottom becomes drain microtasks becomes rendering opportunity? becomes rAF callbacks (each followed by a microtask checkpoint) becomes style becomes layout becomes paint becomes next task. Remember: the rendering branch is conditional; the microtask drain is not.
Verify with the profiler, not vibes. DevTools Performance panel: record, look for purple "Layout" blocks inside your scripting blocks (forced sync layout, the panel flags these with a warning) versus one layout in the frame's rendering section. Count frames; look for long tasks pushing frames past their slots.

Produce the artifact.

Build a single self contained HTML file, that makes this rung's claims observable on your own machine. It should contain:
An ordering probe. One button whose click handler runs: a, a, a, and a. Click it repeatedly. Confirm: task becomes microtask always, in that order; raf vs timeout order can vary between clicks (rendering is an opportunity, not a queue position). Write down the orderings you actually observe.
A batching demo. A button that sets a box's background color 1,000 times in a synchronous loop, ending on a different color than it started. Confirm you never see intermediate colors, one paint per task, no matter how many writes.
Two racing animations. The same 300px translate, one driven by and one by rAF with time based math. Watch them under load (add a button that busy loops for 100ms on an interval) and in a background tab (switch away, come back, which one kept "running"?).
A thrash meter. Two buttons over 500 generated rows: one does interleaved write/read per row, the other reads all then writes all. Wrap each in timing and print the delta. Then record both in the DevTools Performance panel and find the forced reflow warnings on the interleaved version.
One IntersectionObserver. A sentinel div at the bottom of a long scrollable list that logs when it enters the viewport, confirm you wrote zero scroll handlers and forced zero layouts to get it.

Done = you have the file, plus a short note (5 10 lines, in the file as an HTML comment) recording what you observed for probes 1, 3, and 4 on your machine. The numbers themselves don't matter; the shape (interleaved ≫ batched; rAF smooth and pausing in background, timeout drifting) is the artifact.

Pitfalls.
Doing per frame work with timers. is not "once per frame"; it's "a task, not before 16ms, unrelated to vsync." It drifts, double fires, misses frames, and keeps running when nothing is shown. If the work is visual and per frame, it goes in rAF. Period.
Believing rAF runs after paint. It runs before style/layout/paint, at the top of the rendering steps. Mutations you make in rAF land in the frame being produced. (Historically people chained style hacks to get "after paint"; treat "after paint" as a special need to look up, not the default mental model.)
Forgetting to re register. rAF is one shot. An "animation" that runs one frame and stops usually forgot inside the callback.
Animating with per callback increments instead of elapsed time. per callback ties animation speed to refresh rate, twice as fast on a 120Hz display. Always derive state from the timestamp.
Interleaved layout reads and writes, the thrash pattern. It hides in innocent places: a loop calling a helper that both measures and styles; a framework component reading getBoundingClientRect in the same pass that sets inline styles.
Heavy non visual work inside rAF callbacks. rAF runs on the frame's critical path; every millisecond you spend there is a millisecond stolen from style/layout/paint in the same frame slot. Fetch parsing, state reduction, analytics, none of it belongs in rAF.
Expecting rAF to fire in hidden tabs and building game/physics logic on it. rAF stops with rendering opportunities. If simulation must continue while hidden, drive it from timers/worker messages and use rAF only to draw.
Assuming every task ends with a paint. Multiple tasks typically run per frame; and observers/rAF deliveries are per frame, not per task. Ordering puzzles that put "render" after each task are wrong before they start.

Terms used.
Rendering opportunity, a moment, chosen by the browser (typically vsync aligned, only for visible documents), at which a loop turn branches into the rendering steps. Not guaranteed per task.
Rendering steps / update the rendering, the spec defined per frame sequence: frame callbacks (rAF) and observer deliveries, then style recalc, layout, paint, composite.
Vsync / refresh rate, the display's fixed cadence for accepting new frames; 60Hz becomes a frame slot roughly every 16.7ms, 120Hz becomes 8.3ms.
requestAnimationFrame (rAF), registers a one shot callback to run at the start of the next rendering steps, receiving the frame's shared high resolution timestamp.
Style recalculation, computing elements' final computed styles after changes.
Layout (reflow), computing box geometry (positions, sizes) from computed styles and content.
Paint, rasterizing boxes' visuals into layers.
Composite, combining painted layers (applying transform/opacity) into the final frame.
Forced synchronous layout, a layout run inside your task because script read a layout dependent value while layout was dirty.
Layout thrashing, repeated forced synchronous layouts caused by interleaving DOM writes and layout reads in a loop.
IntersectionObserver, frame driven, batched notifications when a target's visibility relative to a root crosses thresholds.
ResizeObserver, frame driven notifications of element box size changes, delivered after layout (with a same frame loop limit rule).
Jank, user visible stutter from frames missing their slots, usually because a long task held the thread past a rendering opportunity.

Going deeper.
WHATWG HTML spec, "Event loops" becomes the processing model and "update the rendering", the canonical ordered list this lesson simplifies; worth reading once slowly to see exactly which steps surround rAF.
Jake Archibald, "Tasks, microtasks, queues & schedules", the canon for rungs 3 5; its animated visualizations include where rendering slots between tasks.
Jake Archibald's talk "In the Loop" (JSConf.Asia), the best visual walkthrough of tasks vs rAF vs rendering steps ever recorded; covers the setTimeout vs rAF race directly.
Paul Irish's gist "What forces layout / reflow", a maintained list of every property and method that can trigger forced synchronous layout.
web.dev rendering performance guides (pixel pipeline, "stick to compositor only properties"), the applied version of the style becomes layout becomes paint becomes composite cost model.
Rung 8 builds directly on this lesson: long tasks are jank because they starve rendering opportunities; rung 9's exists to give frames back their slots.

Check yourself.
The spec says rendering happens at a "rendering opportunity." What determines whether a given loop turn gets one, and why can many tasks run between two frames?
In one loop turn where a rendering opportunity occurs, put these in order: microtask drain, task code, rAF callbacks, layout, style recalc, paint. Where would a microtask queued inside a rAF callback run?
Why does produce worse animation than? Name at least two structural reasons.
This code is slow for large lists, name the pattern and the fix: where each write invalidates the parent's layout.
Why is IntersectionObserver fundamentally cheaper than a scroll listener that calls getBoundingClientRect?

Answers
The browser grants one roughly when the display can accept a new frame (vsync aligned; 16.7ms apart at 60Hz), the document is visible, and there's a reason to render; it may throttle further. Since tasks are usually far shorter than a frame slot, the loop completes many task+microtask turns between consecutive opportunities, rendering is per frame, not per task.
Task code becomes microtask drain becomes rAF callbacks (all registered ones, in registration order) becomes style recalc becomes layout becomes paint (then composite). A microtask queued inside a rAF callback runs at the checkpoint right after that callback returns, before the next rAF callback and before style/layout.
(a) Timers are tasks with a minimum delay, unsynchronized with vsync, the cadence drifts, so callbacks miss frames or double fire between them (the extra mutation is never painted). (b) Timers keep firing without rendering opportunities (hidden tabs), wasting work, while rAF pauses free. (c) A hard coded 16ms assumes 60Hz; rAF automatically matches the actual refresh rate, and time based math keeps speed constant.
Layout thrashing via forced synchronous layout: each iteration reads offsetWidth (forcing layout, since the previous write dirtied it) then writes, re dirtying it, n layouts in one task. Fix: split phases, read all widths first into an array, then do all writes; at most one layout results.
The scroll listener runs as task work potentially more often than frames and its getBoundingClientRect can force synchronous layout each time. IntersectionObserver is delivered as part of the rendering steps using geometry the browser already computed for the frame, batched, at most frame rate, forcing nothing.

TL;DR.
The loop's real shape: task becomes drain microtasks becomes maybe update rendering becomes repeat. Rendering is an opportunity (roughly vsync aligned, visible documents only), not a per task step.
The rendering steps run in fixed order: rAF callbacks becomes style recalc becomes layout becomes paint becomes composite. rAF runs before pixels change, so its mutations land in the current frame.
DOM writes are lazy (batched to the next frame, 1,000 writes, one paint); layout reads are eager (can force synchronous layout if styles are dirty).
Interleaving writes and layout reads in a loop = layout thrashing. Fix: read everything, then write everything.
Animate with rAF, re registered each frame, state derived from the frame timestamp, never.
Prefer transform/opacity (often composite only) over layout dirtying properties for animation.
rAF stops in hidden tabs (no rendering opportunities), draw with rAF, but don't run must continue logic on it.
IntersectionObserver/ResizeObserver are frame driven observers delivered with the rendering steps, the no thrash replacements for polling geometry in event handlers.
A long task blocks step "update the rendering" entirely, jank is starvation of rendering opportunities (rung 8's subject).


Part 10. Node And Libuv Phases.

Node.js and libuv Phases.
Node's event loop is a fixed carousel of phases run by libuv, and the poll phase is where it parks and sleeps until I/O arrives or a timer is about to fire.

Tier: 6/10 Node.js & libuv Phases Lesson handle:

Intuition.

Everything you've learned so far, one thread, a task queue, run to completion (rungs 1 4), still holds in Node. What changes is the shape of the rail. The browser has, conceptually, one big rail of tasks plus rendering opportunities. Node has no rendering, no DOM, no frames to hit. What Node has instead is I/O, thousands of sockets, files, DNS lookups, timers, and its loop is built by a C library called libuv, which was written specifically to multiplex I/O efficiently.

So instead of "take one task from the queue, maybe render, repeat," Node's loop is a carousel with fixed stops. Every revolution, it visits the same stops in the same order: expired timers first, then some internal housekeeping, then the big one, poll, where it asks the operating system "did anything happen on any of my sockets or files?", then a special stop called check (home of setImmediate), then close callbacks. Then it goes around again.

The single most important stop to internalize is poll, because poll is where Node does something the browser loop never visibly does: it parks. If there are no callbacks ready and no work pending, Node doesn't spin in a hot loop burning CPU. It tells the OS "wake me when a socket has data, or in at most N milliseconds", where N is computed from the nearest timer deadline, and the process goes to sleep. This is why a Node server handling zero requests uses roughly zero CPU, and it's the heart of why the phase model exists at all.

Keep the carousel image: timers becomes poll becomes check becomes close, around and around; poll is where it naps until I/O knocks or a timer alarm is about to ring.

One scoping note before we start: Node also has process.nextTick and the promise microtask queue, which interleave between callbacks inside these phases. That interleaving is rung 7's whole subject. This rung is about the carousel itself, the phases and what each one drains.

What's actually happening.

The loop lives in libuv, not V8.

V8 is the JavaScript engine: it parses and executes your JS, manages the heap, runs the call stack. V8 has no event loop. It knows nothing about sockets, files, or timers. Node embeds V8 and pairs it with libuv, a C library that provides:
the event loop itself (uv run),
cross platform async I/O (epoll on Linux, kqueue on macOS, IOCP on Windows),
a timer heap,
a thread pool for operations that can't be done asynchronously at the OS level.

When you call fs.readFile, JavaScript hands the request to Node's C++ bindings, which hand it to libuv. Your JS callback is stored, the request is dispatched, and control returns to your script immediately. Later, when the work completes, libuv invokes the callback, from the appropriate phase of the loop. This is the same division of labor as the browser (engine runs JS; host provides the loop and the I/O), just with different machinery. Same skeleton, different host.

The phase carousel.

Each iteration of the loop (libuv calls one full revolution a "tick" of uv run) visits these phases in order:

Caption: one loop revolution visits fixed stops in a fixed order, and only exits when nothing (no handle, no request, no timer) is keeping it alive.

What each phase actually drains:
Timers. libuv keeps timers in a min heap keyed by due time. This phase runs the callbacks of every timer whose deadline has passed. Note the rung 2 rule still applies: the delay is a minimum. A fires in the first timers phase that occurs at or after 100ms, if the loop was stuck in a slow poll callback for 300ms, your timer is 200ms late.
Pending callbacks. Runs certain system level callbacks deferred from the previous iteration, mostly obscure cases like some TCP error callbacks. You will almost never reason about this phase; know it exists so the list is complete.
Idle / prepare. Internal to libuv. Not addressable from JS.
Poll. The heart. Two jobs: (1) compute how long it may block, then ask the OS for I/O events (via epoll/kqueue/IOCP), sleeping up to that long; (2) run the callbacks for whatever I/O completed, incoming socket data, completed file reads handed back from the thread pool, accepted connections. Poll callbacks run until the poll queue is exhausted (subject to internal caps so one flood can't monopolize forever).
Check. Runs all setImmediate callbacks queued so far. This phase exists precisely so you can say "run this right after poll finishes, before the loop goes around again."
Close callbacks. Runs events for handles torn down abruptly, e.g.

The poll timeout, how Node decides how long to nap.

Before blocking in poll, libuv computes a timeout. The logic, simplified:
If there are setImmediate callbacks queued becomes timeout is 0 (don't sleep; we must reach the check phase promptly).
Else if there are timers becomes timeout is time until the soonest timer deadline (sleep, but wake up in time to run it).
Else if there are pending I/O requests or active handles becomes timeout is infinite (sleep until the OS reports an event).
Else becomes there is nothing left; the loop exits and the process ends.

Caption: the poll timeout is derived from what else is waiting, immediates force a zero timeout, timers cap the nap, and nothing at all ends the process.

This flowchart quietly explains two everyday observations. First, why an idle server costs 0% CPU: it's blocked in the OS poll call with an infinite timeout. Second, why a plain script exits when it's done: no handles, no requests, no timers becomes the loop's alive check fails and uv run returns.

Handles and requests, what keeps the loop alive.

libuv distinguishes handles (long lived objects: a listening TCP server, an open socket, an interval timer) from requests (one shot operations: a file read, a DNS lookup, a write). The loop keeps spinning as long as there is at least one active handle or pending request. creates an active handle, that's the entire reason your HTTP server process doesn't exit after the last line of your script runs.

You can opt a handle out of this accounting with unref: an unref'd timer or socket still works, but it no longer keeps the process alive by itself. Classic use: a periodic metrics flush that shouldn't stop your CLI tool from exiting. ref reverses it. When you see a process that "won't exit," the question is always: which active handle is still referenced? (Tools: in modern Node.)

The thread pool vs OS async I/O.

A crucial subtlety: not all async work travels the same road.
Network I/O (sockets, TCP/UDP, pipes) uses the OS's native async notification mechanism, epoll, kqueue, IOCP. No threads involved; one thread can watch tens of thousands of sockets. This is libuv's home turf.
File I/O, DNS lookups via dns.lookup, and CPU heavy crypto/zlib functions (e.g. crypto.pbkdf2, zlib.gzip async forms) run on libuv's thread pool, a small pool of worker threads (default size 4, adjustable via the UV THREADPOOL SIZE environment variable), because portable non blocking file APIs are historically unreliable across operating systems, and because hashing is just CPU work with no OS event to wait on.

Either way, completion is delivered back to the main thread and your JS callback runs on the main thread, from the poll phase. The thread pool never runs your JavaScript.

Caption: two roads into the poll phase, sockets ride OS event notification, file/DNS/crypto work rides a small thread pool whose default size of 4 is a real bottleneck.

That "concurrency limit" row is a genuine production gotcha: fire off five slow crypto.pbkdf2 calls concurrently and the fifth doesn't even start until one of the first four finishes, because the pool has only 4 threads by default. People misdiagnose this as "the event loop is blocked" when the loop is actually fine, the pool is saturated.
Common misconception: "Node is single threaded." The JavaScript is single threaded, your callbacks never run concurrently with each other. But the process is not: libuv's thread pool (and V8's own GC helpers) are real threads doing real work in parallel. The correct sentence is: Node runs your JS on one thread and farms out certain I/O and CPU work to helper threads, delivering completions back to that one thread.

setImmediate vs setTimeout(0): the famous ambiguity.

Now the classic interview question, which the phase model answers completely.

At top level (in the main script, not inside an I/O callback):

Why? is clamped to a minimum of 1ms in Node. When the main script finishes and the loop starts its first revolution, it enters the timers phase and asks: "has at least 1ms elapsed since that timer was scheduled?" If the process startup work happened to take ≥1ms (it often does, but not always), the timer is due and runs first. If the machine was fast and less than 1ms has passed, the timers phase finds nothing due, the loop proceeds to poll (empty) and then check, and immediate wins. The outcome depends on machine speed and load. Nondeterministic by construction.

Inside an I/O callback, the ambiguity vanishes:

Why? Your callback is running in the poll phase. From poll, the next stop on the carousel is check, where setImmediate lives. The timers phase doesn't come around until the next revolution. So immediate always fires first. Position on the carousel determines order; no clock races involved.

This is the general reasoning move for all Node ordering questions at the phase level: ask "which phase am I standing in right now?" and then walk the carousel forward.

One request, end to end.

Here's an HTTP server that reads a file for each request, the whole model in one trace:

Caption: the main thread never blocks on the file, it parks in poll, a pool thread does the blocking read, and the completion wakes the loop, which runs your callback on the main thread.

Trace the two roads: the socket event arrives via OS async I/O; the file read takes the thread pool road; both completions funnel back into the poll phase on the single JS thread. Meanwhile, if a timer had been due, the timers phase would have gotten its turn each revolution, the file read can't delay a timer except by however long its callback runs, because callbacks still run to completion (rung 1 never stops applying).

The workflow (copy this).

When you need to predict or debug ordering/liveness in Node at the phase level:
Locate yourself on the carousel. Which phase is the currently running callback executing in? Main script = "before the first revolution." setTimeout callback = timers. I/O callback = poll. setImmediate callback = check. handler = close.
Walk forward, never backward. From poll, check comes before next revolution timers. From timers, poll comes before check of this revolution. Write the phase sequence out if the puzzle has more than two callbacks.
Classify each async call by destination phase. setTimeout/setInterval becomes timers (min 1ms clamp). I/O completions becomes poll. setImmediate becomes check. events becomes close callbacks. (Promises and nextTick interleave between callbacks, park that until rung 7.)
Classify each I/O by road. Socket becomes OS async, effectively unlimited concurrency. fs/dns.lookup/async crypto/zlib becomes thread pool, default 4 lanes. If a "why is this async call slow to start" mystery involves the second group, suspect pool saturation before loop blockage.
For liveness questions ("why won't it exit" / "why did it exit"), audit handles. List active handles and pending requests; anything referenced keeps the loop alive; unref what shouldn't.
Verify empirically. Node ordering claims are cheap to test: write a 10 line script, run it 20 times, look at the distribution. If an ordering is nondeterministic, you'll see both orders; if the phase model says it's fixed, you'll see one.

Produce the artifact.

Write and run, a single script that demonstrates the three signature behaviors of this rung. Predict every line of output before running it, using the workflow above.

Your prediction should be: A/B in either order across runs; C always before D and E; E always before D (poll becomes check becomes next revolution timers); F usually never prints, because once A E are done no referenced handle remains and the loop exits before the 500ms deadline. Then confirm: run it in a loop ( in bash) and check that A/B flips between runs while E before D never does. Finally, comment out and observe F appear and the process live for the extra half second. If all three observations match your predictions, you own this rung's model.

Pitfalls.
Treating setImmediate as "sooner" than universally. It's guaranteed sooner only when scheduled from the poll phase (I/O callbacks). At top level it's a coin flip. Never build logic on the top level order.
"Node is single threaded" as an absolute. Your JS is; the process isn't. Thread pool saturation (default 4 threads) is a distinct failure mode from a blocked event loop, with different fixes (raise UV THREADPOOL SIZE, batch the work, or move it to worker threads), diagnose which one you actually have.
Assuming fs is "async like sockets." File I/O is thread pool work: a blocking read on a helper thread. Heavy parallel file traffic queues behind the pool, and the delay shows up as "async call took ages to even start."
Forgetting timers are minimums here too. A long running poll callback delays the next timers phase; setInterval under load doesn't fire every N ms, it fires no sooner than each N ms boundary the loop can reach.
Zombie processes from forgotten handles. An open server, a live setInterval, an un destroyed socket, any referenced handle keeps the process alive. Audit with; unref deliberately, not reflexively.
Misfiling process.nextTick and promises into a phase. They are not phases and don't belong on the carousel diagram; they drain between callbacks. Using this rung's model to predict their order will give wrong answers, that's rung 7.
Blocking in a poll callback and blaming libuv. If a request handler does 200ms of synchronous JSON parsing, everything, timers, other sockets, immediates, waits. Run to completion is still the law; the carousel only turns between callbacks.

Terms used.
libuv, the C library providing Node's event loop, async I/O abstraction, timers, and thread pool.
Phase, one fixed stop in a loop revolution (timers, pending callbacks, idle/prepare, poll, check, close callbacks), each draining its own queue.
Poll phase, the phase that waits for and processes I/O events; where the loop blocks (naps) when idle.
Poll timeout, the computed maximum time poll may block, derived from queued immediates (0), the soonest timer deadline, or infinity.
Check phase, the phase that runs setImmediate callbacks, immediately after poll.
setImmediate, schedules a callback for the check phase of the current or next revolution.
Handle, a long lived libuv object (server, socket, interval); active referenced handles keep the loop alive.
Request, a one shot libuv operation (file read, DNS lookup) that keeps the loop alive until it completes.
unref / ref, opt a handle out of / back into the "keeps the process alive" accounting.
Thread pool, libuv's worker threads (default 4) for file I/O, dns.lookup, and async crypto/zlib; never runs your JS.
epoll / kqueue / IOCP, the OS native async I/O notification mechanisms libuv wraps (Linux / macOS / Windows respectively).
Timer clamp, Node clamps to a minimum of 1ms, which is what makes the top level race possible.

Going deeper.
libuv design overview (docs.libuv.org becomes "Design overview"), the canonical description of handles, requests, the loop's alive check, and the I/O loop structure. Short and precise; read it once.
Node.js official guide: "The Node.js Event Loop, Timers, and process.nextTick" (nodejs.org docs), the source of the phase diagram this lesson is built on, including the setImmediate/setTimeout discussion.
Node.js guide: "Don't Block the Event Loop (or the Worker Pool)", the production oriented sequel: which core APIs use the pool, and how to think about both kinds of saturation. Bridges directly into rung 8.
uv run source in the libuv repo ( / ), the loop is a surprisingly readable 40 line while loop calling each phase in order; seeing it demystifies everything.
Experiment: set, fire four concurrent crypto.pbkdf2 calls, and time them, watch them serialize. Then set it to 8 and watch them parallelize. Nothing teaches the pool like starving it.

Check yourself.
Name the loop phases in order, and state which queue each of the three you'll use daily (timers, poll, check) drains.
A script calls and at top level. Why is the order nondeterministic, and what single change to where they're scheduled makes it deterministic, and why?
How does libuv decide how long to block in the poll phase? Give the three main cases.
Your server's crypto.pbkdf2 calls sometimes take 10x longer to begin executing under load, yet event loop delay metrics look healthy. What's the likely cause and two possible fixes?
A CLI tool finishes its work but the process won't exit. What is the loop waiting on, mechanically, and what two tools/APIs help you find and fix it?

Answers
Timers becomes pending callbacks becomes idle/prepare becomes poll becomes check becomes close callbacks. Timers drains expired setTimeout/setInterval callbacks; poll drains completed I/O callbacks (and is where the loop blocks when idle); check drains setImmediate callbacks.
is clamped to 1ms, so when the first revolution reaches the timers phase, whether the timer is "due" depends on whether ≥1ms of process startup has elapsed, a machine speed race. Scheduling both from inside an I/O callback makes it deterministic (setImmediate first): the callback runs in the poll phase, and check comes next on the carousel, while timers must wait for the next revolution.
If any setImmediate callbacks are queued: timeout 0. Else if timers exist: block until the soonest timer's deadline. Else if active handles/pending requests exist: block indefinitely until the OS reports I/O. (If none of these: the loop exits.)
Thread pool saturation: pbkdf2 runs on libuv's pool (default 4 threads), so a fifth concurrent call queues until a thread frees, the event loop itself is idle, so loop delay metrics stay clean. Fixes: raise UV THREADPOOL SIZE, or move the hashing to worker threads (or reduce concurrency/batch it).
A referenced active handle or pending request is keeping uv run's alive check true, e.g. a live interval, an open server or socket. Use to enumerate active resources, then close the handle or unref it if it shouldn't hold the process open.

TL;DR.
Node's loop lives in libuv, not V8, V8 runs JS, libuv runs the carousel and the I/O.
Each revolution: timers becomes pending becomes idle/prepare becomes poll becomes check becomes close, in fixed order.
Poll is where the loop parks: it blocks in the OS with a timeout computed from queued immediates (0), the nearest timer deadline, or forever if only I/O is pending.
The loop exits when no referenced active handle or pending request remains; unref opts a handle out of that accounting.
setImmediate = check phase. From inside an I/O (poll) callback it always beats; at top level the order is a 1ms clamp coin flip.
Two I/O roads: sockets ride OS async notification (epoll/kqueue/IOCP, unlimited); fs/dns.lookup/async crypto/zlib ride the thread pool (default 4 threads, a real bottleneck).
The thread pool never runs your JavaScript; all callbacks run on the one main thread, mostly from the poll phase.
Run to completion still rules: a slow callback in any phase stalls the whole carousel.
To solve any phase ordering puzzle: locate your current phase, walk the carousel forward.
process.nextTick and promises are not phases, they interleave between callbacks (next rung).


Part 11. Nexttick And Node Microtasks.

nextTick and Node Microtask Interleaving.
Node has the same microtask machinery as the browser plus one extra ultra priority queue, process.nextTick, that drains before promises, between every single callback.

Tier: 7/10 nextTick & Node Microtask Interleaving Lesson handle:

Intuition.

By Rung 3 you know the browser rule: after every callback, before the loop touches anything else, it drains the microtask queue to empty. Promise reactions and queueMicrotask callbacks live there.

Node keeps that entire mechanism, and staples one more queue on top of it.

Recall the guide's kitchen: microtasks are the chef's sticky notes, cleared before he looks at the ticket rail again. process.nextTick is a sticky note stapled on top of the sticky notes. When the chef finishes any single action, he first peels off every stapled note, including new stapled notes he writes while peeling, and only then reads the ordinary sticky notes, and only then goes back to the rail (the libuv phases from Rung 6).

So Node has two intra phase queues, drained in strict priority order between callbacks:
The nextTick queue, everything registered with process.nextTick.
The microtask queue, promise reactions, queueMicrotask, await continuations.

Both drain to empty, nextTick first, and the pair of them drains between every callback the event loop runs, not just between libuv phases. If a nextTick callback queues another nextTick, it runs in the same drain, before any promise callback gets a turn. That "jumps even the microtask queue" property is exactly why nextTick is both essential (Node's own APIs rely on it for correctness) and dangerous (it can starve literally everything else, which Rung 8 dissects in full).

The name, famously, is backwards. process.nextTick does not run on the next tick of the event loop, it runs before the loop is allowed to continue at all, immediately after the current operation. setImmediate (Rung 6's check phase citizen) is the one that actually runs on a later loop turn. Node's own docs concede the names should arguably be swapped, but they're permanent for compatibility. Fix the names in your head once: nextTick = "before anything else", setImmediate = "on a coming loop turn."

What's actually happening.

Where the queues live.

Neither queue belongs to libuv. Rung 6's phase carousel, timers becomes pending becomes idle/prepare becomes poll becomes check becomes close, is C code inside libuv, and libuv knows nothing about promises or nextTick. Both queues live on the JavaScript side, maintained by Node's runtime layer:
The microtask queue is V8's. Promise reactions, queueMicrotask, and await resumptions are enqueued by the engine itself, same as in the browser.
The nextTick queue is Node's own, implemented in Node's internal JS (you can read it in in the Node source). V8 has no concept of nextTick.

Node wires them together at every point where control returns from a JS callback to the C++/libuv side. Each time a callback invoked by the event loop finishes, Node runs a drain routine that:
Runs every callback in the nextTick queue, in FIFO order, including ones added during the drain.
Asks V8 to perform a microtask checkpoint, drain the promise/microtask queue to empty, including microtasks added during the drain.
Interleaves correctly: if a microtask calls process.nextTick, the nextTick queue is checked again before the drain routine returns. The invariant on exit is: both queues empty. Only then does control return to libuv to continue the current phase or advance to the next one.

So the precise statement is not "nextTick runs before promises" as an absolute, it's "the nextTick queue drains before the microtask queue at each checkpoint, and checkpoints happen after every event loop callback and after the main script." Once you're inside a drain, the two queues take turns per the interleaving rule above; nextTick always gets first refusal.

The Node ≥ 11 change.

This "between every callback" behavior is how modern Node works, and it matches browser semantics. It was not always so.

Before Node 11, Node drained the nextTick and microtask queues only between phases of the libuv loop (more precisely, after the C++/JS boundary crossing that processed a whole batch of callbacks), not between individual callbacks within a phase. Concretely: if two timers were both due, pre 11 Node ran both timer callbacks back to back and only then drained microtasks; the browser (and Node ≥ 11) runs timer 1, drains microtasks, runs timer 2, drains microtasks.
Node ≥ 11 and every browser:
Node ≤ 10:

Node 11 (2018) aligned the semantics deliberately, so JavaScript ordering intuition transfers between browser and server. You will still find old blog posts and Stack Overflow answers describing the pre 11 behavior as current; date check anything you read about Node ordering. Everything in this lesson describes modern Node.

The drain, as a picture.

Bold takeaway: after every callback, Node loops "drain all nextTicks, then take microtasks, re checking nextTick each time, until both queues are empty" before libuv is allowed to move.

Note the arrow from E back to B, not to D: a microtask that schedules a nextTick hands priority straight back to the nextTick queue. nextTick doesn't just go first once; it preempts at every step of the drain.

One worked example, end to end.

One thorough trace beats ten shallow ones. Predict the output, then walk it.

Walk it with the Rung 4 method, extended with the nextTick rule:

Beat 1, synchronous script to completion., then registrations (a timer, an immediate, a file read, a nextTick, a promise reaction), then. The main script counts as a "callback" for drain purposes, when it ends, the drain routine runs before libuv starts its first phase.

Beat 2, drain: nextTick queue first.
runs; it queues nextTick 2, which joins this same drain.
runs. nextTick queue empty.

Beat 3, same drain: microtasks.
runs; it calls process.nextTick, so the nextTick queue is non empty again.
Drain re checks nextTick first: runs, before any further microtask would, and before the loop proceeds. Both queues now empty.

Beat 4, libuv phases begin. Timers phase: the 0ms timer is due. runs. Callback finished becomes drain: nextTick first, so, then microtasks.

Beat 5, poll and check. The file read may or may not have completed this early; assume it hasn't yet (typical). Poll has nothing ready; there's a pending immediate, so poll doesn't block and the loop advances to check. Drain (empty).

Beat 6, later iteration, poll delivers the file. runs, registering an immediate and a timer. Drain (empty). Now the Rung 6 classic applies: we are inside the poll phase, so check comes before the next timers pass, is deterministically before.

Full output:

Two things deserve a highlight. First, line 12: a nextTick scheduled from a microtask still beat the loop's next move, the drain kept re checking the nextTick queue. Second, lines 9, 12 all ran before any timer, immediate, or I/O: the entire two queue drain completes before libuv gets a single phase in.

Bold takeaway: the whole nextTick + microtask drain, including cross queue preemption, completes between the main script and the first libuv phase, and again after every single callback.

Why nextTick exists at all.

If nextTick is so dangerous, why did Node build it? Because Node's own APIs need a way to say "call this after the current operation completes, but before anything else, including I/O, happens." Two canonical uses:

1. Emitting events after construction. Consider a class that emits an event in its constructor:

Emitting synchronously inside the constructor is useless, the caller hasn't gotten the object back yet, so hasn't run. process.nextTick defers the emit to just after the current synchronous code (which includes the call) finishes, but before any I/O or timer can interleave. The event is guaranteed to fire before anything else the loop does. Node's own streams and net modules use this pattern internally.

2. Making APIs consistently asynchronous. An API that calls its callback synchronously on one path and asynchronously on another is a footgun (Zalgo, in the community's coinage): callers can't reason about whether variables initialized after the call exist when the callback runs. Wrapping the synchronous path's callback in process.nextTick makes the API always asynchronous, while still guaranteeing it runs before any unrelated I/O sneaks in between. Node's docs explicitly recommend this for API design.

Could a promise microtask do these jobs? Almost, and in application code, it usually should (more below). But nextTick's stronger guarantee ("before even the microtasks that were already queued") matters for runtime internals: Node can guarantee, for example, that error events from an operation are processed before user promise callbacks scheduled earlier observe inconsistent state. For code you write, that extra priority is rarely load bearing, and queueMicrotask is the modern default recommendation in Node's own docs for deferring work, it keeps you in standard, browser portable territory.

The footgun.

Because the nextTick queue drains to empty and new entries join the current drain, a recursive nextTick never lets the drain finish:

This is strictly worse than a recursive microtask loop in the browser, there, at least, you're only starving one runtime's tasks and rendering; here you starve all I/O, meaning a server stops accepting connections, in flight reads never complete, and timers never fire, while the process looks healthy. Recursive setImmediate, by contrast, is safe: each callback runs in the check phase of a new loop iteration, so poll and timers get their turn between iterations. That contrast, nextTick starves, setImmediate cooperates, is the seed of Rung 8's whole starvation taxonomy; here, just fix the mechanic: nextTick and microtasks refill the queue the loop is currently draining; setImmediate refills a queue the loop won't revisit until the next trip around the carousel.

Mapping it onto the browser model.

Here is the payoff of doing browsers first. The two runtimes share a skeleton:

Same skeleton, two differences: Node bolts one extra queue in front of the microtask queue, and Node has no rendering pipeline to starve. Everything you learned in Rungs 3, 4 about drain to empty, microtask queues microtask, and the three beat ordering drum transfers verbatim, you just add ".and before the microtasks, drain the nextTicks" as beat 1.5.
Common misconception: "process.nextTick runs on the next tick of the event loop, and setImmediate runs immediately." Both names lie, in opposite directions. process.nextTick runs before the loop proceeds at all, it doesn't even wait for the current phase to finish, let alone a next tick. setImmediate runs not immediately but in the check phase, a genuinely later stop on the carousel. If you remember one thing from this lesson's naming trap: nextTick is the most immediate thing in Node, setImmediate is the "next tick" thing.

The workflow (copy this).

When you need to solve a Node ordering puzzle, or decide which deferral primitive to use, run this checklist.

A. Tracing order (extend the Rung 4 drum):
Run the current script or callback synchronously to the bottom. Write down logs; write down what got registered (nextTick / promise / timer / immediate / I/O) without running any of it.
Drain the nextTick queue FIFO to empty. Anything a nextTick callback registers with nextTick joins this drain; anything else waits its turn.
Drain the microtask queue to empty, but after each microtask, re check the nextTick queue and go back to step 2 if it's non empty.
Only when both are empty, advance libuv: apply the Rung 6 phase rules (timers becomes poll becomes check becomes close; "after I/O, immediate beats timeout").
After every callback libuv runs, go back to step 2.

B. Choosing a deferral primitive (decision rule):

Bold takeaway: default to queueMicrotask for "just make it async", setImmediate for "yield the loop"; reach for process.nextTick only when the before everything guarantee is the point.

C. Verify, don't trust. For any nontrivial ordering, write a ten line script with numbered console.logs and run it with the Node you actually deploy on. It costs thirty seconds and beats every blog post, including this one, because it tests your runtime.

Produce the artifact.

Build a prediction then verification worksheet: one runnable file, containing four numbered experiments. For each: write your predicted output as a comment before running, then run (comment experiments in/out one at a time) and reconcile every mismatch against the workflow above.
Baseline priority: one, one setImmediate, one, one process.nextTick, one queueMicrotask, logs in registration order. Predict the full output. (Verifies: nextTick microtasks phases.)
Cross queue preemption: a promise that calls process.nextTick, alongside a second registered earlier. Does the nextTick beat the second microtask? Predict, run, explain using the drain loop diagram.
Per callback drain: two due timers, each queueing a nextTick and a promise. Confirm the interleaved (Node ≥ 11 / browser style) order, and write one sentence on what pre 11 Node would have printed instead.
The ready event pattern: implement the MyResource EventEmitter example three ways, synchronous emit, nextTick emit, setImmediate emit, and attach a listener after construction plus a fs.readFile callback that logs. Observe which emits the listener catches and where the I/O lands relative to each.

Done when: all four predictions were written before running, every mismatch has a one line explanation in a comment, and you can rerun the file and narrate the output cold.

Pitfalls.
Trusting the names. nextTick is not "next tick"; setImmediate is not "immediate." Covered above; it bites everyone once. Let it bite you in the lab, not in production.
Recursive or high volume process.nextTick. Even non recursive, a burst of thousands of nextTicks (e.g., one per item of a large array) blocks all I/O until the burst drains. Chunk with setImmediate instead.
Reading pre Node 11 material as current. The "microtasks only drain between phases" behavior is dead, but articles describing it are immortal. Check dates; when in doubt, run the code.
Using nextTick in application code out of habit. It's non portable (browsers don't have it), it out prioritizes promise reactions you may not have thought about, and queueMicrotask almost always suffices. Node's docs themselves point new code at queueMicrotask.
Assuming promise handlers can't be preempted by "later" code. A registered first can still observe effects of a nextTick registered later (from inside another microtask), because nextTick re preempts mid drain. If your invariant depends on strict registration order across the two queues, restructure so it doesn't.
Deferring with nextTick to "wait for I/O." nextTick runs before the poll phase; it cannot see I/O that hasn't been delivered yet. If you want "after pending I/O has had a chance," that's setImmediate.

Terms used.
nextTick queue, Node specific FIFO queue drained to empty before the microtask queue at every checkpoint; fed by process.nextTick.
Microtask queue, V8's queue of promise reactions, await continuations, and queueMicrotask callbacks; identical machinery to the browser's (Rung 3).
Checkpoint / drain, the point after each callback (and after the main script) where Node empties both queues, nextTick first with re preemption, before returning control to libuv.
Phase, one fixed stop on libuv's carousel: timers, pending, idle/prepare, poll, check, close (Rung 6).
setImmediate, schedules a callback for the check phase; a phase grade deferral that lets the loop breathe, unlike nextTick.
Zalgo (sync/async inconsistency), an API that sometimes calls back synchronously and sometimes asynchronously; fixed by deferring the sync path (classically with nextTick).
Starvation, a queue refilling itself so the loop never reaches other queues; nextTick is Node's sharpest instance (Rung 8 goes deep).
EventEmitter, Node's pub/sub base class; the emit after construction pattern is nextTick's canonical legitimate use.

Going deeper.
Node.js docs: "The Node.js Event Loop" and "Understanding process.nextTick" guides (nodejs.org/en/learn), the official statement of drain order and the design rationale, including the naming apology.
Node.js API docs: process.nextTick and queueMicrotask sections, includes the "when to use which" guidance and the deprecation in spirit steer toward queueMicrotask.
Node source, the actual nextTick queue and its interlock with V8's microtask checkpoint; surprisingly readable.
Jake Archibald, "Tasks, microtasks, queues & schedules", the browser half of the mapping table; re read it after this lesson and notice Node is that article plus one queue.
libuv design overview (docs.libuv.org), confirms what libuv does not know about: no promises, no nextTick; useful for cementing where the boundary sits.

Check yourself.
In what order do Node's two intra phase queues drain, and exactly when do these drains happen relative to event loop callbacks in modern Node?
A microtask calls while other microtasks are still queued. When does fn run relative to those remaining microtasks, and why?
Why does the emit in constructor pattern need process.nextTick rather than a synchronous emit? Would setImmediate also work, and what would differ?
Recursive process.nextTick freezes all I/O but recursive setImmediate doesn't. Explain the mechanical difference in one or two sentences.
What changed in Node 11 about microtask timing, and what output difference does it produce for two back to back due timers that each queue a promise reaction?

Answers
nextTick queue first (FIFO, to empty), then the microtask queue (to empty), with the nextTick queue re checked after every microtask. In Node ≥ 11 this drain runs after every callback the event loop executes and after the main script, not just between libuv phases.
fn runs before the remaining microtasks. At each step of the drain, the nextTick queue gets first refusal; a newly added nextTick preempts whatever is left in the microtask queue.
A synchronous emit fires before the caller has the object back, so no listener can be attached yet, the event is lost. process.nextTick defers the emit until the current synchronous code (including the caller's ) finishes, while still guaranteeing it fires before any I/O or timers. setImmediate would also let the listener attach, but the event would fire a whole loop turn later, after pending I/O/poll work could interleave, a weaker ordering guarantee.
nextTick callbacks join the currently draining queue, so the drain never reaches empty and control never returns to libuv. setImmediate callbacks are scheduled for the check phase of the next loop iteration, so poll (I/O) and timers run between each recursion.
Node 11 moved the nextTick/microtask drain from "between phases (per batch)" to "after every individual callback," matching browsers. Two due timers each queueing a promise: modern Node prints; Node ≤ 10 printed.

TL;DR.
Node = browser model + one extra queue: process.nextTick drains before the microtask queue, at every checkpoint.
Checkpoints happen after every event loop callback and after the main script (Node ≥ 11; before that, only between phases, distrust old articles).
Both queues drain to empty, and nextTick re preempts mid drain: a nextTick queued by a microtask still beats the remaining microtasks.
Neither queue is libuv's, microtasks are V8's, nextTick is Node's JS layer; libuv only sees the phase carousel.
The names are backwards: nextTick = before everything; setImmediate = a later loop turn (check phase).
Legitimate nextTick uses: emit after construction, making sync/async inconsistent APIs uniformly async, mostly library/runtime territory.
In application code, default to queueMicrotask ("just make it async") or setImmediate ("let the loop breathe"); reach for nextTick only when before everything is the point.
Recursive nextTick (or a huge nextTick burst) starves all I/O and timers while the process looks alive; recursive setImmediate is safe.
Ordering drum, Node edition: sync to the bottom becomes drain nextTicks becomes drain microtasks (re checking nextTicks) becomes one libuv step becomes repeat.
When unsure, write a ten line numbered logs script and run it on your deploy version of Node.


Part 12. Starvation And Long Tasks.

Starvation and Long Tasks.
Every freeze, jank spike, and starved health check is the same crime, one piece of work refusing to give the loop back, and this lesson teaches you to identify the culprit, measure the damage, and make it yield.

Tier: 8/10 Starvation & Long Tasks Lesson handle:

Intuition.

Picture the loop as a single cashier serving a line. Rungs 1 7 taught you the seating chart: tasks in the main line, microtasks as sticky notes cleared between customers, rendering as an opportunity between customers, Node's phase carousel with nextTick stapled on top. Everything so far assumed each customer transacts briefly and leaves.

Starvation is what happens when someone doesn't leave.

There are exactly two ways to hog a single threaded loop, and every real world freeze is one of them:
Hold the thread. One synchronous callback runs too long. The loop can't do anything, not tasks, not microtasks, not rendering, not I/O, because the loop only acts between callbacks, and you never gave it a "between."
Refill a high priority queue. You yield technically, your callback returns, but you enqueue new work into a queue that drains before the queue everyone else is waiting in. Recursive microtasks starve tasks and rendering in the browser. Recursive process.nextTick starves I/O in Node. The loop is spinning furiously and getting nowhere, like a cashier who keeps finding new sticky notes on the register and never calls the next customer.

The Handle for this rung: starvation is always the same crime, a queue that refills itself before the loop can reach anyone else. Find who's cutting the line, make them yield.

The second half of the rung is the repair kit: how to chop long work into slices, which yield primitive to pick, and how to detect stalls in production instead of waiting for users to complain.

What's actually happening.

Starvation pattern 1: the synchronous hog.

From Rung 1: run to completion. From Rung 5: rendering is an opportunity between tasks. So for 900ms there is no between, no clicks processed, no scroll, no paint, no rAF, no promise resolution from network responses that already arrived (their reaction microtasks can't run until the stack empties). The browser may show the "page unresponsive" dialog; the user sees a frozen tab.

The threshold that matters here is 50ms. That number comes from the RAIL performance model and is baked into the browser's own instrumentation: any task longer than 50ms is a long task, flagged in the DevTools Performance panel with a red hatched triangle and reported to PerformanceObserver via the longtask entry type. Why 50? The RAIL model wants input handled within roughly 100ms of the user's action for the response to feel instant; if a task can run up to 50ms, then in the worst case an input event arrives the moment a task starts, waits 50ms for it to finish, and still leaves 50ms of budget to actually handle the input. Tasks under 50ms keep worst case input latency inside the "feels instant" window; tasks over 50ms eat into it directly.

This is also the mechanic behind the Core Web Vitals responsiveness metric, INP (Interaction to Next Paint): the elapsed time from a user interaction to the next frame that visually reflects it. A long task sitting between the input event and the paint inflates INP for every interaction unlucky enough to land during it.

Starvation pattern 2: the self refilling microtask queue.

From Rung 3: the microtask checkpoint drains to empty, including microtasks queued by microtasks. That drain to empty rule is what makes promises predictable, and it is exactly the mechanism this pattern abuses:

Each microtask enqueues its successor before the queue can empty. The checkpoint never completes. The loop never advances to the next task, never reaches a rendering opportunity. The stack is empty the whole time, this is not a stack overflow, and no single callback is long. Your profiler shows thousands of tiny microtasks instead of one big yellow block, which is why this pattern is sneakier than pattern 1. queueMicrotask in a loop with itself does the identical thing.

Contrast the task queue version:

This is (comparatively) harmless: each iteration is a separate task, so between iterations the loop can run other tasks, drain microtasks, and take rendering opportunities. Priority is the whole difference. Tasks queue behind everyone; microtasks queue ahead of everyone. Recursion in a queue that outranks yours is starvation; recursion in a queue at the back of the line is just a busy loop that shares.

Starvation pattern 3: recursive nextTick in Node.

From Rung 7: the nextTick queue drains before even the microtask queue, between every callback. So this:

starves everything, promises, timers, and crucially I/O: the loop can never reach the poll phase, so incoming socket data sits unread, an HTTP server stops accepting connections, and health check endpoints time out while the process looks "alive." The Node docs themselves call this restriction out: nextTick recursion will prevent the loop from reaching the poll phase. Recursive setImmediate is the Node side safe counterpart, each callback runs on a fresh check phase pass, so timers and poll get their turns between iterations.

One subtlety worth knowing: a microtask only spin in Node  starves the phase carousel just as badly, because the microtask drain happens between callbacks within phases, the carousel can't advance while the drain never finishes.

The decision: which yield primitive?.

Once you've found the hog, the fix is always some form of yield, end this callback, schedule a continuation, let the loop breathe. The primitives differ in where the continuation lands:
Common misconception: " inside my loop yields to the browser." It does not, await schedules a microtask continuation (Rung 4), and microtasks run before the loop takes another task or renders. A loop that awaits an already resolved promise each iteration is still starving rendering; it's pattern 2 wearing async syntax. To actually yield you must get your continuation into a task (or use ): the classic idiom is.

The core technique: deadline based slicing.

Fixed batch sizes ("process 500 rows, then yield") are guesses, 500 rows might take 3ms on a desktop and 90ms on a low end phone. The robust pattern slices by time:

Each slice runs as many items as fit in the budget, then genuinely yields (task, not microtask). Input events, rendering, and other tasks interleave between slices. The tradeoff is real and worth stating: total wall clock time goes up, you're inserting queue waits, in exchange for responsiveness during the work. That trade is almost always correct on the main thread; when it isn't (the work is huge and truly CPU bound), the answer is a worker thread, which is Rung 10's territory.

The repair always follows the diagnosis: identify which of the three patterns you have, then route the work to a queue that can't cut the line.

Detection: how you find this in the wild.

You will rarely see these patterns in a code review, they emerge from composition (a library queues microtasks, your code reacts, the reaction queues more). You find them with instruments:

Browser, in the lab: DevTools Performance panel. Record, interact, stop. Long tasks show red hatching in the main thread track; click one and the bottom up view names the functions inside it. A microtask spin shows as a dense wall of slivers with no Task boundaries or frame markers between them.

Browser, in production:

Every task over 50ms fires an entry with its duration and a coarse attribution. This is how RUM (real user monitoring) tools compute metrics like Total Blocking Time in the field. The newer Long Animation Frames API ( entries) extends this with better attribution, script URLs and function names, where supported; check availability before relying on it.

Node, in production: two built in gauges in perf hooks:

monitorEventLoopDelay samples how late the loop's timers fire, a histogram of scheduling delay. Rising p99 means something is holding the loop. Event loop utilization (ELU) is the complementary gauge: the fraction of time the loop spent active versus idle (parked in poll, Rung 6). Healthy I/O bound services idle most of the time; ELU pinned near 1.0 means the loop has no slack, and latency cliffs are imminent even if CPU looks fine (one hot loop thread on a 16 core box reads as 6% CPU). Loop delay tells you someone is hogging; ELU tells you how close to saturation you are.

Backpressure is scheduling.

The last conceptual piece: starvation isn't always a bug in a hot loop, sometimes it's arrival rate exceeding service rate. A Node stream producer that ignores write returning false and keeps writing is starving the loop's ability to drain the destination; the memory balloons and the loop spends its life shoveling buffers. Respecting backpressure, pause on false, resume on, or just use pipeline which does it for you, is a scheduling decision: you are yielding production until the consumer's queue has room. The same shape appears in the browser when a WebSocket firehose enqueues DOM updates faster than frames can render: batch per frame (coalesce updates, flush once in rAF) instead of per message. In both cases the fix is the rung's Handle again, inverted: don't let your queue refill faster than the loop can serve everyone else's.

Slicing trades a little total throughput for the loop's ability to serve input and frames between slices, that trade is what "responsive" means.

The workflow (copy this).

When an app stalls or a Node service's latency spikes, run this sequence:
Reproduce with instruments on. Browser: DevTools Performance recording while triggering the stall. Node: confirm monitorEventLoopDelay p99 and ELU spike during the incident window (add them now if you don't have them, they're a few lines).
Classify the pattern. One long block in the profile becomes synchronous hog. A wall of microtask slivers with no task boundaries becomes microtask/nextTick spin. Neither, but delay grows over minutes becomes backpressure/arrival rate problem.
Name the queue. For spins: is the refilling queue promises/queueMicrotask (drains before tasks and rendering) or process.nextTick (drains before even promises)? The fix is the same shape, move the recursive step down a priority tier, but you need to know which tier you're escaping.
Pick the yield primitive by destination, using the table above: general chunking becomes task queue yield (, MessageChannel, or where available; setImmediate in Node); per frame visual work becomes rAF; deferrable work becomes idle callback/background priority; too big for any of this becomes worker.
Convert fixed batches to deadline slices. Budget 30 40ms per slice on the main thread (headroom under 50), re check against the deadline inside the loop, and make the yield a task, never a bare.
Verify with the same instruments. The long task entries should disappear (or drop under 50ms), frames should appear between slices in the profile, Node loop delay p99 should return to single digit milliseconds. If you didn't re measure, you didn't fix it.
Leave the detector in place. The longtask observer or the perf hooks gauges become permanent telemetry so the next regression pages you instead of your users.

Produce the artifact.

Build a one file starvation lab, and keep it, it makes every pattern in this lesson visible in under a minute.

Requirements:
A CSS animation that never stops unless the main thread stalls (a spinning square is perfect, hardware accelerated transform animations can survive some stalls, so also include a JS driven counter updated via requestAnimationFrame; the rAF counter is your honest stall meter).
Four buttons:
Sync hog, a while loop that spins for 2 seconds on.
Microtask spin, the recursive pattern, with a kill switch (a flag the recursion checks) so you can recover without killing the tab.
Task spin, the recursive pattern, same kill switch.
Chunked work, process a 5 million iteration fake workload with deadline based slicing at a 40ms budget.
A PerformanceObserver on longtask that appends each entry's duration to a visible log.
Predict before you click, then verify: sync hog freezes both animations and logs one giant long task. Microtask spin freezes the rAF counter (and likely the page) but logs no long task the way you might expect while it spins, observe what actually appears and explain it from the drain to empty rule. Task spin leaves the page responsive. Chunked work keeps the counter ticking and logs zero long tasks.

Then port the lab to Node: a script with an HTTP server on a port, plus the same four modes triggered by CLI flag; use curl in a second terminal as your "rAF counter." Add monitorEventLoopDelay and print p99 every second. Watch nextTick spin take the server off the air while the process runs at 100% CPU, and watch setImmediate spin leave it serving.

You're done when you can predict, for each of the eight modes across the two labs, (a) whether the UI/server stays responsive, (b) what the detector reports, and (c) which queue is the culprit, before running it.

Pitfalls.
Yielding into the wrong queue. between chunks feels like yielding but lands in the microtask queue, rendering and input still wait. The single most common "I chunked it but it still janks" bug. Yield into a task.
rAF as a general chunking primitive. rAF is frame locked ( 16.7ms cadence at 60Hz at best) and throttled or paused in background tabs, your "background" job silently freezes when the tab is hidden. Use rAF only for work that must land with a frame.
Fixed batch sizes tuned on a dev machine. Your M series laptop does 500 items in 4ms; the median Android phone takes 60ms and janks. Slice by deadline, not count.
Confusing microtask starvation with stack overflow. The microtask spin has a flat stack, no RangeError will save you. If you're waiting for an exception to break the loop, you'll wait forever.
Reading CPU% instead of loop metrics in Node. A single starved loop thread on a many core box shows a few percent total CPU while every request times out. monitorEventLoopDelay and ELU are the truth; CPU% is not.
Chunking work that should leave the thread entirely. If the sliced version takes many seconds of foreground compute, you've built a responsive but slow experience. Past a point, the answer is a Worker (Rung 10), not finer slicing.
Forgetting Node's dual audience. In a server, "rendering" doesn't exist but I/O readiness plays its role: the poll phase is what starves. A chunking strategy that only yields via process.nextTick or promises keeps poll starved exactly like microtask spin keeps paint starved.

Terms used.
Starvation, a queue or pipeline stage never getting served because higher priority work perpetually precedes it.
Long task, a task occupying the main thread for more than 50ms; the browser's unit of "too long," surfaced via DevTools and the longtask performance entry.
RAIL, Google's user centric performance model (Response, Animation, Idle, Load); source of the 100ms input response budget that yields the 50ms task threshold.
INP (Interaction to Next Paint), Core Web Vitals responsiveness metric: time from user interaction to the next frame reflecting it.
Total Blocking Time (TBT), lab metric summing each long task's time beyond 50ms.
Deadline based slicing, chunking work by elapsed time budget (checked via ) rather than item count.
Yield primitive, any API used to end the current callback and schedule a continuation: setTimeout, MessageChannel, setImmediate, rAF, requestIdleCallback.
PerformanceObserver, browser API for subscribing to performance entries (longtask, etc.) in lab or field code.
monitorEventLoopDelay, Node perf hooks histogram of event loop scheduling delay (how late timers fire).
Event loop utilization (ELU), Node metric: fraction of time the loop is active vs idle in poll; near 1.0 means no slack.
Backpressure, a consumer signaling a producer to slow down so queues don't grow unboundedly; in streams, write returning false and the event.
Kill switch, a checked flag that lets deliberately runaway demo code terminate; good lab hygiene.

Going deeper.
WHATWG HTML spec, event loop processing model, the normative definition of the microtask checkpoint's drain to empty behavior that makes pattern 2 possible.
Jake Archibald, "Tasks, microtasks, queues & schedules", the canonical visual walkthrough; its animated demos include the microtask starvation case.
Node.js docs: "The Node.js Event Loop" guide and the process.nextTick section, includes the official warning about recursive nextTick starving the poll phase.
web.dev: "Optimize long tasks", Chrome team's current guidance on chunking and yielding, including the transition story (bridges directly into Rung 9).
Node.js perf hooks documentation, monitorEventLoopDelay and reference.
Long Animation Frames API explainer (web.dev / WICG), the successor to longtask with real attribution.
Node.js streams docs, "Backpressuring in Streams", the full producer/consumer scheduling story sketched at the end of this lesson.

Check yourself.
Recursive freezes a page but recursive doesn't. Explain the mechanical difference using the drain rules from Rungs 3 and 4.
Why is the long task threshold 50ms and not, say, 200ms? Derive it from the input response budget.
A teammate "fixed" jank by inserting every 1000 iterations. The profiler still shows one giant task. Why, and what's the two character conceptual fix?
Your Node service shows 4% CPU but every request times out. Name the two perf hooks gauges you'd check and what each one tells you that CPU% can't.
When is chunking the wrong fix for a long task, and what replaces it?

Answers
The microtask checkpoint drains to empty, including microtasks queued during the drain, so a microtask that re queues itself makes the checkpoint infinite, and the loop never advances to the next task or a rendering opportunity. setTimeout enqueues a task: each iteration is a separate loop turn, so other tasks, microtask drains, and rendering interleave between iterations. Recursion above your victim's priority starves; recursion at the back of the line shares.
RAIL budgets 100ms from user input to visible response for it to feel instant. Worst case, input arrives just as a task begins: it waits the full task duration, then needs handling time. Capping tasks at 50ms means even worst case queuing leaves 50ms to process the input inside the 100ms budget.
resumes in a microtask, which runs before the loop takes another task or reaches a rendering opportunity, so the work never actually leaves the current task from the scheduler's perspective. Fix: yield into the task queue (, a MessageChannel hop, or ).
monitorEventLoopDelay, histogram of how late the loop fires timers; rising p99 means something holds the loop between turns. eventLoopUtilization, active vs idle fraction; near 1.0 means the loop has no idle slack. Both measure the single loop thread directly, whereas CPU% averages across all cores and hides one saturated thread.
When the total compute is so large that even a responsive sliced version takes many seconds in the foreground, slicing preserves responsiveness but not throughput. Move the work off the loop entirely (Web Worker / worker threads) and post results back.

TL;DR.
Two ways to starve a loop: hold the thread (one long synchronous callback), or refill a queue that outranks everyone else's (microtask spin, nextTick spin).
A task over 50ms is a long task; the threshold derives from RAIL's 100ms input response budget and drives INP.
Recursion priority rule: recursing in a higher priority queue starves lower ones; recursing via the task queue (or setImmediate) shares the loop.
is NOT a yield, microtask continuations run before tasks and rendering. Yield into a task.
Chunk by deadline ( against a 40ms budget), not by fixed batch size.
Pick yield primitives by destination: task queue for chunking, rAF only for per frame visuals, idle callbacks for deferrable work, workers for genuinely heavy compute.
Detect in browsers with DevTools long task hatching (lab) and PerformanceObserver longtask (field).
Detect in Node with monitorEventLoopDelay (how late) and event loop utilization (how saturated), never trust CPU% for a single threaded loop.
Backpressure is scheduling: pausing a producer (write false /, per frame coalescing) is yielding production so consumers' queues can drain.
In Node, the poll phase is the "rendering" that starves, a starved loop means dead I/O, not just dropped frames.


Part 13. Modern Schedulers.

Modern Schedulers.
The platform finally gave you what React had to build by hand: named priorities, abortable scheduled work, and a way to yield without losing your place in line.

Tier: 9/10 Modern Schedulers Lesson handle:

Intuition.

By Rung 8 you know the disease: any callback that runs longer than 50ms makes input laggy, and the cure is to chop work into chunks and yield between them. But yielding has always been where the platform let you down.

The classic yield is. Think of the task queue as the line at a deli. doesn't just let other people go ahead of you, it sends you to the back of the entire line. Every task that was already queued, plus every task that arrives while you're walking to the back, runs before your continuation. If a chatty third party script is queuing tasks, your chunked work crawls. Worse, browsers clamp deeply nested timeouts to a minimum delay of roughly 4ms, so a loop that yields via setTimeout between 1ms chunks spends most of its wall clock time waiting, not working.

So for fifteen odd years, people invented hacks: MessageChannel ports as an unclamped "post me a task right now" trick, requestIdleCallback for "only when you're bored" work, and entire userland schedulers (React's being the most famous) built on top of these primitives with hand rolled priority queues.

The Prioritized Task Scheduling API is the platform absorbing all of that. Two ideas carry the whole thing, enqueue work with a named priority (, background), abortable and re prioritizable via a controller, returning a promise of the result., yield to the loop, but resume as a continuation that goes ahead of other same priority work. The deli counter finally hands out tickets: you step aside so the VIP with the click event gets served, but you keep your place. You do not walk to the back.

That second idea is the emotional core of this rung. = back of the whole line. = step aside, keep your ticket.

What's actually happening.

The problem, stated precisely.

Recall the loop's contract from Rungs 2 5: one task per turn, drain microtasks, maybe render. The browser's task selection was historically opaque, the HTML spec says the browser may pick from any task queue with runnable tasks, using implementation defined heuristics (it does prioritize some sources, e.g. input, internally). But your code had exactly one knob: which queue ish primitive you used to schedule. There was no way to say "this work matters less than that work" and have the browser sequence them accordingly.

scheduler.postTask.

postTask gives the page explicit, spec defined priority levels. Signature shape:

Semantics worth internalizing:
It returns a promise that resolves with the callback's return value, or rejects if the callback throws or the task is aborted. This alone beats setTimeout, which returns an id and swallows your return value.
Three priorities, spec defined ordering. All pending tasks run before ones, which run before background ones. Within one priority, order is first in first out. This is your task ordering being made explicit, it doesn't reorder unrelated browser work like parsing or rendering.
is intended for work that blocks a user's interaction from completing, e.g. rendering the direct response to a click. It runs with very high urgency.
(the default) is ordinary "the user will see the result, but isn't frozen waiting" work, roughly the moral equivalent of a normal task.
background is deferrable work: logging, analytics beacons prep, cache warming, non urgent indexing. Lower urgency than normal tasks; unlike requestIdleCallback it will run without requiring true idleness, just later than everything more important.
delay composes priority with timer behavior: after the delay elapses, the task is enqueued at its priority.

TaskController and TaskSignal.

postTask plugs into the abort ecosystem you already know from fetch, and extends it:
TaskController extends AbortController. Its signal is a TaskSignal, which extends AbortSignal with a priority property and a prioritychange event.
Dynamic re prioritization is the headline: moves every task listening to that signal to the new priority queue while it waits. Userland schedulers had to implement this with heaps and sentinel flags; here it's one method call.
If you pass a signal and an explicit priority option, the priority option wins for priority, and the signal is used only for abort, a useful decoupling.
Aborting a task that hasn't run yet means it never runs, and its promise rejects. Aborting one that's mid flight doesn't magically stop your synchronous code, same rule as always: nothing preempts a running callback., the continuation.

What makes yield different from:
It returns a promise; awaiting it suspends your function and returns control to the event loop, so pending input can be handled and a rendering opportunity can occur.
The resumption is queued as a continuation, which the scheduler runs ahead of other tasks of the same priority, including tasks that were already queued via postTask at that priority. Higher priority work (like input handling) still goes first, which is the entire point of yielding. But you don't lose your turn to the queue of ordinary peers behind you.
Continuations inherit priority from context: a yield inside a callback resumes as a background priority continuation (still ahead of other background tasks).

This fixes the historically nasty tradeoff of chunking: with, yielding often made your work take dramatically longer wall clock time (clamping + back of line), so developers under yielded and shipped jank. yield makes yielding cheap enough to do liberally.

The takeaway: both yields let urgent input through, but only resumes you before the crowd of same priority tasks that queued behind you.

The historical hacks (know them, you'll read them in real codebases).: back of the line, and the HTML spec mandates a minimum delay clamp (around 4ms) once setTimeout calls are nested beyond a small depth, a throttle originally added to tame runaway polling loops. Fine for a single coarse yield; terrible as a chunking primitive.
MessageChannel: queues a task with no nesting clamp. For years this was the way to get a genuinely prompt "next task", React's scheduler used a MessageChannel loop for exactly this reason. Still the best broadly supported fallback where postTask is missing.: runs your callback during idle periods, handing it a deadline object; you do slivers of work until the deadline says stop. Great in spirit; in practice its callbacks can be delayed a long time (there's a timeout option to force one), and Safari notably did not ship it for many years, so it never became a universal foundation. postTask at background priority covers most of its use cases with better ergonomics.
requestAnimationFrame: sometimes abused as a scheduler ("run before next paint"), but it doesn't run at all when the page isn't rendering (hidden tabs), so it's a rendering hook, not a work scheduler, Rung 5's lesson stands.

isInputPending.

(a Chromium API, originally driven by work with Facebook's engineers) answers: is there an input event waiting that my currently running code is blocking? It lets you invert the chunking pattern, instead of yielding every N items unconditionally, run until input actually arrives:

This gets you the best of both: long uninterrupted runs when the user is idle, immediate responsiveness the moment they interact. Two cautions: it's not available everywhere (feature detect, as above), and it's an optimization on top of a deadline based yield, not a replacement, you should still yield periodically (say, every 50ms of work) so rendering and other tasks aren't starved on pages where the user never touches anything.

Why React built its own scheduler.

React's concurrent rendering needed, years before the platform provided them: (1) priority levels, a click's state update must beat a background data refresh; (2) interruptible work, rendering split into units with yields between; (3) prompt continuations, hence MessageChannel instead of clamped timeouts; (4) re prioritization when something urgent supersedes in flight work. That is, near verbatim, the postTask/yield/TaskController feature list. The lineage runs the other way too, the Chrome scheduling team designed the API with input from framework authors precisely because userland schedulers had proven the demand. When you see React's scheduler package, read it as "polyfill for a platform gap that is now closing."

Support and fallback reality.

As of when this guide was written: postTask and yield are shipped in Chromium based browsers; Firefox has shipped postTask family support more recently; Safari lags. Treat exact status as something you check on MDN/caniuse the week you need it, and write feature detected code regardless:

(The postTask fallback approximates a continuation by posting an empty task at high priority; the MessageChannel fallback is a plain unclamped task, back of the line, but no 4ms tax.)
Common misconception: " preempts whatever is currently running." Nothing preempts running JavaScript, run to completion (Rung 1) is still the law. Priorities only decide which pending task the scheduler picks next once the current callback finishes and its microtasks drain. If a 400ms synchronous function is executing, your user blocking task waits 400ms like everyone else. Priority is a queue ordering tool, not an interrupt.
Common misconception: " is just sugar for." No, the continuation semantics are the substance. After, every queued same priority task runs before you resume; after yield, you resume ahead of them. On a busy page these produce wildly different completion times for chunked work.

The workflow (copy this).

When you have main thread work that's too big to run in one gulp, walk this ladder:
First ask: does this belong on the main thread at all? Pure CPU crunching with no DOM access becomes Web Worker (Rung 10 territory). Scheduling is for work that must touch the DOM or is only occasionally big.
Classify the work's priority honestly.
Directly completes a user interaction becomes.
User will see the result soon but isn't frozen becomes (default).
Nobody's waiting becomes background.
Pick the primitive with this decision rule:

The takeaway: "yield mid work" and "schedule future work" are different questions, yield answers the first, postTask the second, and everything else is fallback.
Inside long loops, yield on a deadline, not a count. Item counts lie (items vary in cost); time doesn't:
Layer isInputPending on top (feature detected) to yield early when input arrives, keeping the deadline as the backstop.
Wire abort paths. Any scheduled work tied to a view should take a TaskSignal/AbortSignal and be aborted on unmount/navigation, scheduled but stale work is a memory leak with a priority label.
Verify with the tools from Rung 8: the Performance panel should show your former long task shattered into sub 50ms slices, with input events and paints interleaved between them.

Priority cheat sheet:

Produce the artifact.

Build a self contained HTML page, that makes the vs difference visible. Requirements:
A button that starts a chunked job: process 200,000 items (e.g. sum hashes of numbers), yielding every 40ms of work.
A radio group selecting the yield strategy, MessageChannel, (feature detected; disable the option if absent).
A "noise" toggle that, while on, floods the task queue via repeated re arming itself, simulating a chatty third party script.
A CSS animation (spinner) plus a text input, so you can feel rendering and input responsiveness during the run.
Report total wall clock time for the job under each strategy, with and without noise.
Stretch: add a variant of the whole job and a button that calls mid run; watch completion time change.

Success criteria: with noise ON, the run's wall clock time visibly balloons relative to, while the spinner stays smooth in both, you have empirically reproduced the back of line vs continuation distinction. Keep the numbers you measure for yourself; they're machine specific by nature.

Pitfalls.
Treating priority as an interrupt. Restated because it's the big one: nothing preempts running code. If responsiveness is bad, the fix is yielding more, not raising priority.
Yielding by item count. "Yield every 100 items" is wrong twice, too rarely when items are heavy (jank), too often when they're light (overhead). Use a deadline.
Marking everything. Priority inflation returns you to a single queue, exactly the world you were escaping. If everything is urgent, nothing is.
Using background for must happen before unload work. Background tasks run late; a navigation can kill them. Pair with visibilitychange/pagehide flushing (e.g. sendBeacon) for anything you can't lose.
Forgetting that yield continuations still queue behind higher priorities. Inside a background task, yield resumes ahead of other background work but behind pending and tasks. Under sustained higher priority load, background chunked work can proceed very slowly, that's by design, but budget for it.
isInputPending without a deadline backstop. If the user never touches the page, a loop gated only on isInputPending never yields, starving rendering and other tasks. Deadline first, isInputPending as an accelerator.
Assuming availability. Feature detect scheduler, scheduler.yield, and navigator.scheduling.isInputPending individually; they shipped at different times in different engines.
Leaking scheduled work. postTask without a signal on component scoped work means the callback runs after the component is gone. Thread a signal through, abort on teardown.

Terms used.
Prioritized Task Scheduling API, the web API (scheduler.postTask, scheduler.yield, TaskController, TaskSignal) for scheduling main thread tasks with explicit priorities.
Continuation, the resumed remainder of a function after a yield point; under, queued ahead of same priority tasks.
TaskController / TaskSignal, AbortController/AbortSignal subclasses adding a live, changeable priority (with a prioritychange event).
Timeout nesting clamp, the spec mandated minimum delay ( 4ms) applied to setTimeout/setInterval once calls nest beyond a small depth.
MessageChannel yield hack, posting a message to yourself to enqueue an unclamped task; the pre postTask workhorse (used by React's scheduler).
requestIdleCallback, runs a callback during browser idle time with a timeRemaining deadline; deferrable work predecessor to background priority.
isInputPending, Chromium API reporting whether an input event is waiting behind the currently running code.
Long task, a task occupying the main thread beyond 50ms (Rung 8), the threshold these tools exist to keep you under.
Starvation, a queue monopolizing the loop so others never run (Rung 8); priorities redistribute, but misuse can reintroduce it.

Going deeper.
WICG Prioritized Task Scheduling spec, the normative source for priority ordering and continuation semantics.
MDN: Prioritized Task Scheduling API overview, TaskController, current syntax and support tables.
web.dev: Optimize long tasks, the practical chunk and yield playbook this lesson's workflow condenses.
Chrome developers blog posts introducing and isInputPending, design rationale straight from the team.
React's scheduler package source, read a production userland scheduler and map each mechanism (MessageChannel loop, expiration times, priority lanes) to its platform successor.
Rung 5 (rendering opportunities) and Rung 8 (long tasks, starvation) are the load bearing prerequisites if any of this felt shaky.

Check yourself.
A click handler is queued while your chunked job is mid chunk. Compare exactly what happens next if the job yields with versus.
Your background priority search index build suddenly matters because the user opened the search box. What one call fixes this, and what object did you need to have kept around?
Why was MessageChannel preferred over by userland schedulers like React's?
Your loop yields only when isInputPending returns true. The page janks badly during the loop even though the user isn't interacting. Why?
True or false: posting a task will interrupt a currently running 300ms synchronous function so the task can run sooner. Justify.

Answers
Both let the click handler run before the job resumes (input is effectively higher urgency). With, the job's continuation went to the back of the task queue, every other already queued task (third party timers, etc.) also runs before it resumes, plus a possible 4ms nesting clamp. With, the continuation resumes ahead of other same priority tasks: click handled, then your job continues immediately.
(or ), dynamic re prioritization. You needed to have kept the TaskController whose TaskSignal you passed as signal when calling postTask.
enqueues a task with no nesting clamp, so a scheduler yielding thousands of times isn't taxed 4ms per yield the way nested is. It was the fastest broadly available "give me the next task" primitive.
isInputPending only detects pending input; with no interaction it stays false forever, so the loop never yields, starving rendering (animations, paints) and all other tasks. Yield on a time deadline as the backstop, and use isInputPending only to yield earlier.
False. Run to completion still holds: no task preempts running JavaScript. Priority only affects which pending task is selected next once the current callback and its microtask drain finish.

TL;DR.
The Prioritized Task Scheduling API replaces a decade of yield hacks: returns a promise and runs work at (default) background.
TaskController extends AbortController with setPriority, scheduled work becomes abortable and re prioritizable while it waits.
yields to the loop but resumes as a continuation ahead of same priority tasks, unlike, which sends you to the back of the whole line and pays a 4ms nesting clamp.
Priority is queue ordering, never preemption: run to completion still rules; responsiveness comes from yielding, not from priority labels.
Yield on a time deadline ( 40 50ms of work), and layer feature detected isInputPending on top to yield early when input actually arrives.
The legacy toolkit, MessageChannel (unclamped task; React's old workhorse), requestIdleCallback (idle work with a deadline), survives as fallbacks; feature detect and degrade gracefully.
React built its scheduler because the platform lacked priorities, interruption, and prompt continuations; postTask/yield are the platform version of that exact feature list.
Honest priorities or bust: mark everything and you've rebuilt the single queue world you were escaping.


Part 14. One Unified Mental Model.

One Unified Mental Model.
Browser and Node are two configurations of the same machine, a loop pulling from prioritized queues, and once you can draw that machine, you can place any API, debug any ordering bug, and design a scheduling architecture on purpose.

Tier: 10/10 One Unified Mental Model Lesson handle:

Intuition.

You've climbed nine rungs. Each one added a piece: the single thread and run to completion (rung 1), tasks (rung 2), microtasks (rung 3), the ordering drumbeat (rung 4), rendering opportunities and rAF (rung 5), libuv's phase carousel (rung 6), process.nextTick (rung 7), starvation (rung 8), and modern priority schedulers (rung 9). Held separately, those are nine facts. Held together, they are one sentence:

There is only one event loop story, a loop, some queues, and rules about who gets served first; every runtime is just a different seating chart.

Think of a restaurant chain with one operations manual. Every location has the same core rule: one chef, one kitchen, orders run to completion, sticky notes cleared before the next ticket. But each franchise arranges its dining room differently. The browser franchise has a ticket rail, sticky notes, and a flipbook artist who occasionally redraws the window display. The Node franchise has a carousel of stations and an extra stack of ultra priority sticky notes stapled on top. Neither invented a new kind of restaurant. They configured the same one.

This lesson does four things with that unification:
Draws the one machine explicitly, and shows browser and Node as parameter settings of it.
Gives you a repeatable procedure for placing any new API onto the machine in seconds, because APIs will keep arriving and your model must absorb them without a rewrite.
Shows when the machine is the wrong tool, when work must leave the loop entirely (workers, threads), and how to reason about that boundary.
Walks a realistic debugging and design workflow: reading an ordering bug out of a trace, and designing the scheduling architecture of a latency sensitive app queue by queue.

If rungs 1, 9 taught you the parts, this rung is the assembly diagram you keep for the rest of your career.

What's actually happening.

The one machine.

Strip away every host specific detail and here is what remains, in pseudocode:

Four moving parts, and only four:
A loop, single threaded, sequential, never abandons a job mid flight.
Queues, more than one, each fed by different sources.
Insertion rules, which API enqueues where.
Service rules, which queue gets drained when, and whether it drains one item or drains to empty.

Every question you've ever answered in this guide is a question about one of those four parts. "Why does beat setTimeout?", service rules (microtask queue drains to empty before the next task). "Why does recursive nextTick freeze a server?", service rules again (a drain to empty queue that refills itself never empties). "Why doesn't the page repaint during my loop?", the loop part (run to completion means housekeeping waits). "Where does postMessage land?", insertion rules.

Browser and Node as two configurations.

Now instantiate the machine twice.

Browser configuration:
Queues: multiple task queues (one or more per task source, timers, user interaction, networking, posted messages), the microtask queue, the rAF callback list, postTask priority queues (which are themselves task sources), and the idle callback list.
Service rules: pick one task from one task queue (the spec lets the browser choose which queue, which is how input can jump ahead of timers); after it, drain microtasks to empty; then decide whether this turn is a rendering opportunity, if yes, run rAF callbacks, then style, layout, paint; if the loop is idle, consider idle callbacks.
Special inserts: continuations go ahead of same priority queued work; postTask priorities reorder task selection.

Node configuration:
Queues: the phase queues (timers, pending callbacks, poll, check via setImmediate, close callbacks), the process.nextTick queue, and the microtask queue.
Service rules: advance around the phase carousel, draining each phase's queue; between every callback (Node ≥ 11), drain the nextTick queue to empty, then the microtask queue to empty; in the poll phase, park and wait for I/O with a timeout computed from the nearest timer deadline.
Special inserts: nextTick outranks even microtasks; setImmediate deterministically follows poll phase I/O callbacks.

Same skeleton. Different seating chart.

Both runtimes are the same four part machine; only the queues and the service order differ.

Notice what this buys you. The microtask queue is literally the same component in both configurations, same insertion rule (promise reactions, queueMicrotask), same service rule (drain to empty after every callback), same starvation failure mode. You learned it once, in rung 3, and it transferred to Node for free in rung 7. That's the test of a good model: components transfer.

The placement procedure: absorbing any new API.

New async APIs ship every year. The model absorbs them all with the same three questions:
Which queue does it enqueue into? (Insertion rule.)
When is that queue serviced, and one at a time or drain to empty? (Service rule.)
Can it starve, or be starved? (Consequence of 2.)

Run the procedure on APIs you already know, to see it produce the right answers, the network response arrives as a task (networking task source); cb itself runs as a microtask when the promise settles. Two queues involved, and now you know why a fetch callback can never interleave into the middle of a running function but can jump ahead of a pending setTimeout handler once the response task has run.
MutationObserver callback, microtask queue. Drains to empty, so it observes a batch of mutations after the current callback finishes, not one callback per mutation.
requestAnimationFrame, not a task queue at all; a callback list run during the rendering steps. That's why it can't fire more often than frames are produced, and why it's the only place you're guaranteed to run just before paint.
setImmediate (Node), check phase queue. Serviced right after poll, which is why it deterministically beats a scheduled inside an I/O callback: the carousel reaches check before it swings back around to timers., inserts a continuation ahead of same priority queued tasks. Question 3: it cannot be starved by same priority work the way can.

Now run it on something you may never have touched, say a WebSocket message event, or port.onmessage from a worker. Question 1: message task source, so a task queue. Question 2: one task per turn, competing with other task sources. Question 3: a flood of messages can't starve microtasks (each message task gets its microtask drain after it), but it can crowd out rendering if each handler is long, which is rung 8's chunking discussion arriving on schedule.

Three questions, and any API, past or future, snaps into the frame.

Any API is fully characterized by which queue it lands in and how that queue is serviced, three questions and you're done.

When the loop model is the wrong lens.

The machine schedules waiting beautifully and computing terribly. Everything in this guide, tasks, microtasks, priorities, yielding, is about ordering work on one thread. Two situations break that frame:

CPU bound work. If the job itself takes 400ms of pure computation, no scheduling trick shortens it. Chunking (rung 8) and (rung 9) keep the loop responsive around the work by slicing it, but the total compute is unchanged and the slicing adds overhead and code complexity. Scheduling reorders the line; it does not make any customer's order cook faster.

True parallelism. One loop can interleave a thousand waits, but it can only run one thing at a time. When you need two computations genuinely simultaneous, you need a second thread, which means a second loop.

The escape hatches are the same shape in both hosts:
Browser: Web Workers. A worker is a separate thread with its own event loop, the same machine, instantiated again, minus the DOM and the rendering pipeline. Communication is by message passing (postMessage), which arrives, run the placement procedure, as a task on the receiving loop. No shared mutable state by default (SharedArrayBuffer is the deliberate, opt in exception), so no data races; the cost is that messages are copied (structured clone) or explicitly transferred.
Node: worker threads. Same idea: each worker has its own libuv loop and its own V8 isolate, message passing via MessagePort. (Node's libuv thread pool, rung 6, is different: it's how the runtime itself offloads fs/dns/crypto behind the scenes, not a place you run your JavaScript.)

The decision rule is worth stating precisely, because "just throw it on a worker" is as much a cargo cult as "just add a setTimeout":
Yield/chunk on the main loop when the work is CPU light per item, needs the DOM or must touch loop local state, and your only problem is responsiveness between items.
Move to a worker when the work is CPU heavy in total, doesn't need the DOM, and the cost of copying/transferring its inputs and outputs is small next to the compute. A worker converts "long task jank" into "message latency", which is nearly always a better problem to have.
Neither when the work is I/O bound: the loop already handles a thousand concurrent waits on one thread, that's its whole job. Putting waiting on a worker buys nothing and adds messaging overhead.
Common misconception: "Async/promises make JavaScript concurrent, so CPU heavy work in a promise won't block." No. Promises schedule callbacks; they don't create threads. A promise chain doing heavy synchronous math inside a blocks the loop exactly as badly as the same math at top level, the microtask just moves when the blocking starts. Concurrency in JS is concurrency of waiting. For concurrency of computing, you need another loop on another thread: a worker.

Debugging from traces: ordering bugs are queue bugs.

With the machine in hand, real world ordering bugs stop being spooky and become queue identification exercises. Three archetypes cover most of what you'll meet:

The promise/event race. Symptom: code that awaits something and then attaches a listener occasionally misses the event. Model reading: the event arrived as a task; your listener attachment was deferred behind an await (a microtask after some task boundary); if the event's task ran in between, the notification is gone. The fix is an insertion rule fix: attach the listener synchronously, before anything can yield to the task queue. The general lemma: anything that must not miss a task delivered signal must be installed before you return to the loop.

The starved health check (Node). Symptom: a service's liveness probe times out under load though the process is alive. Model reading: the probe's socket data is delivered in the poll phase; something is preventing the carousel from reaching poll or is monopolizing turns between poll visits, a synchronous hot loop, a recursive nextTick, or an unbounded microtask cascade. Instrument with perf hooks.monitorEventLoopDelay (rung 8): sustained high loop delay confirms the loop isn't turning. Then find the queue that refills itself and make it yield to a phase queue (setImmediate) instead of an intra phase queue.

The jank regression (browser). Symptom: a release makes scrolling stutter. Model reading: rendering opportunities are being skipped or delayed, so either individual tasks got longer (long tasks in the Performance panel, PerformanceObserver with the longtask entry type) or the microtask drain after some task grew. In the trace, look at what sits between "task starts" and "next paint": a wide solid block is one long task (chunk it or move it to a worker); a comb of many small same source tasks is a task source flood (batch or debounce at the insertion point); heavy purple layout inside the block interleaved with your JS is forced synchronous layout (rung 5, separate reads from writes).

The shared discipline: a trace tells you when code ran; the model tells you which queue it ran from; the bug is always in the gap between the queue something is on and the queue you assumed it was on.

Designing a scheduling architecture on purpose.

The final skill of the ladder: for a latency sensitive app, decide, in advance, on paper, what runs on which queue at which priority, and know the failure mode of each alternative you rejected. Here is the worked example; the workflow section below generalizes it.

The app: a collaborative text editor in the browser. Concurrent demands: (a) keystrokes must echo locally with imperceptible latency; (b) remote edits stream in over a WebSocket, sometimes in bursts of hundreds when a peer reconnects; (c) syntax highlighting and spell check recompute as text changes; (d) a full document reindex for search runs occasionally; (e) autosave serializes state periodically.

Queue by queue assignment, with rejected alternatives:
Keystroke echo, input task + rAF for the visual write. The input event handler (input task source, browsers prioritize it) updates the model synchronously and requests a frame; the DOM write happens in rAF, coalescing multiple keystrokes in one frame into one paint. Rejected: doing the DOM write directly in the handler, correct but forfeits coalescing; deferring model update to a microtask, pointless, same turn anyway.
Remote edit bursts, batch in a buffer, apply with postTask at, yield inside. Each WebSocket message task just appends to a buffer (cheap, never long); a scheduled applier drains the buffer in slices with between slices. Rejected: applying each edit in its message handler, a reconnect burst becomes hundreds of back to back tasks crowding out rendering (the comb shaped trace); applying via microtasks, a burst becomes one giant drain that blocks paint entirely; priority, competes with the user's own typing, inverting your actual priorities.
Highlighting, postTask at, chunked, TaskController to cancel. It should feel prompt but must lose to typing; each new keystroke aborts the in flight pass via and schedules a fresh one. Rejected: recomputing synchronously per keystroke, the classic typing jank bug; a debounced setTimeout, workable fallback, but no priority semantics and no cancellation of a pass already running.
Reindexing, a Web Worker, full stop. CPU heavy, needs no DOM, tolerates message latency. Send the document (or better, incremental deltas) over postMessage; results come back as tasks. Rejected: background postTask on the main thread, even chunked, minutes of accumulated compute keep stealing turns from a busy loop; background priority means it may also barely ever run. This is the "wrong lens" boundary from earlier, met in the wild.
Autosave, idle time trigger with a deadline fallback. requestIdleCallback (or background postTask) to serialize when the loop is quiet, plus a hard timer so saves can't be postponed forever on a never idle machine, the known failure mode of purely idle scheduled work.

The takeaway isn't this specific table, it's that every row names its queue, its priority, and the failure mode of the alternative. That's what "designing the scheduling architecture" means. Latency classes map to queues: must not miss becomes synchronous or microtask; this frame becomes rAF; soon but yielding becomes prioritized tasks; whenever becomes idle with a deadline; heavy becomes another thread.

The workflow (copy this).

When you face a new runtime, API, bug, or design, one procedure, four branches:

Branch A, New runtime or environment (Deno, Bun, an embedded JS engine, service workers.):
Ask: what are its queues? (Read its docs looking only for queue vocabulary: tasks, microtasks, phases, priorities.)
Ask: what are its service rules? (One per turn or drain to empty? What order between queues? When does rendering/housekeeping happen?)
Sanity check with a probe script: log from a timer, a promise, and the host's "immediate" primitive; confirm the order matches your drawn model.
You now have a configuration of the machine. File it next to browser and Node.

Branch B, New API: run the three placement questions (which queue becomes how serviced becomes starvation behavior). Verify with a five line ordering probe against a known reference point ( and bracket most things).

Branch C, Ordering bug from a trace:
Reproduce and capture (DevTools Performance / perf hooks + logging with queue revealing markers).
For each participant in the race, write down which queue it was on, from the code, not from assumption.
Find the gap: the callback that was on a later serviced queue than the author believed.
Fix at the insertion rule (enqueue elsewhere / earlier / synchronously), not by sprinkling delays until it passes, a timing fix without a queue diagnosis is a bug with a snooze button.
Verify: the failing interleaving is now impossible by service rule argument, not just unobserved.

Branch D, Scheduling design for a feature or app:
List every workload with its latency class (must not miss / this frame / prompt but yielding / eventual / heavy compute).
Assign each to a queue + priority using the class to queue map from the design section.
For each assignment, write one sentence: "if I'd put this on X instead, the failure would be Y." If you can't name Y, you don't understand the assignment yet.
Identify anything CPU heavy and DOM free, that's worker territory; design its message protocol.
Instrument from day one: longtask observer or loop delay monitor, so starvation regressions are caught by numbers, not by user complaints.

Produce the artifact.

Build your own one page unified model sheet, the single artifact this whole guide has been assembling toward. On one page (markdown file, whiteboard photo, whatever you'll actually retrieve):
Draw the machine from memory: loop, queues, insertion rules, service rules. No peeking at this lesson.
Instantiate it twice: the browser column and the Node column, each listing its queues in service order, with the drain to empty queues marked distinctly from one per turn queues.
Place fifteen APIs on it, from memory, then verify each with a tiny probe script where you're unsure: setTimeout, setInterval, await resumption, queueMicrotask, MutationObserver, requestAnimationFrame, requestIdleCallback, postMessage, fetch completion, scheduler.postTask, scheduler.yield, setImmediate, process.nextTick, an fs callback.
Write the three placement questions at the bottom as your absorption procedure for future APIs.
Add the boundary note: two sentences on when to leave the loop (CPU heavy + DOM free becomes worker), so the sheet also says what it is not for.

Then stress test it: take one ordering puzzle you found hard back at rung 4, and solve it using only your sheet. If the sheet wasn't sufficient, the sheet is missing a rule, fix the sheet, not the answer. That feedback loop is the artifact doing its job.

Pitfalls.
Keeping two separate models. If browser and Node live in different mental drawers, every cross environment ordering question (SSR code, isomorphic libraries, tests running in Node against code written for the browser) requires re derivation. Force yourself to answer Node questions in browser vocabulary ("check phase is a task queue serviced after poll") until the merge is real.
Model without verification. The unified model makes predictions; predictions can be checked in five lines. People who skip the probe script end up with a confidently held wrong model, worse than no model, because it survives contact with bugs longer.
Treating workers as a scheduling tier. A worker is not "the lowest priority queue", it's a different machine. It doesn't participate in your loop's ordering at all; it converts ordering questions into message protocol questions. Choosing between background postTask and a worker is choosing between sharing the thread politely and leaving the thread; they fail differently (starved turns vs. copy/transfer latency and state synchronization).
Fixing races with delays. making a race "go away" means you've made the losing interleaving rarer, not impossible. If your fix doesn't change which queue something is on or when it's inserted, the race is still in the code.
Over scheduling. Not every app needs the collaborative editor treatment. A form with a submit button does not need postTask priorities. The design workflow is for genuinely contended loops, many workloads, real latency requirements. Applying it everywhere is complexity without payoff; the skill includes knowing when the default (just write the code, tasks and microtasks as they come) is fine.
Forgetting the loop is per thread, not per program. Each worker, each iframe (potentially), each Node worker thread has its own loop, own microtask queue, own everything. "The event loop" in a multi worker program is a family of loops connected by message passing tasks, draw them as separate machines or cross thread ordering reasoning will silently go wrong.

Terms used.
Configuration (of the model): a specific host's choice of queues, insertion rules, and service rules layered on the universal loop, e.g., "the browser configuration", "the Node configuration".
Insertion rule: which queue a given API enqueues its callback into.
Service rule: when and how a queue is drained, one item per loop turn (task queues, phases) vs. drain to empty (microtasks, nextTick), and the priority order among queues.
Latency class: the responsiveness requirement of a workload (must not miss, this frame, prompt but yielding, eventual, heavy compute), used to pick its queue.
Web Worker / worker threads: host mechanisms for running JavaScript on another thread with its own event loop, communicating by message passing.
Structured clone: the copying algorithm used when values are sent via postMessage; the reason worker messages don't share mutable state (transferables and SharedArrayBuffer are the explicit exceptions).
Message passing: cross loop communication where a sent value arrives as a task on the receiving loop's queue.
Forced synchronous layout: making the browser compute layout mid task by reading geometry after writing styles (from rung 5); shows up in traces as layout work interleaved inside a long task.
Loop delay monitoring: measuring how late the loop services its queues (perf hooks.monitorEventLoopDelay in Node, long task observation in browsers) as a proxy for starvation.

Going deeper.
WHATWG HTML spec, "Event loops" processing model, read it end to end once now that you have the model; it will read as a formalization of your sheet rather than as spec ese.
Jake Archibald, "Tasks, microtasks, queues & schedules", revisit the interactive visualizations and predict every step before revealing; at rung 10 you should score perfectly and, more importantly, be able to explain each step with a service rule.
libuv design documentation, the phases and the handle/request lifecycle from the loop's own perspective; useful for seeing exactly where "between every callback" nextTick/microtask draining is spliced in by Node above libuv.
The Prioritized Task Scheduling spec (scheduler.postTask / scheduler.yield), read with an eye to how it's specified as task sources within the existing model, which is itself a demonstration of this lesson's thesis.
Source of a userland scheduler (React's scheduler package is the famous one): watch a production system build priority lanes, deadlines, and yielding out of nothing but the primitives from rungs 2, 9.
Sideways: event loops outside JavaScript, Python's asyncio, Rust's tokio. The vocabulary transfers (a reactor parking on I/O readiness, ready queues, run to completion callbacks/futures), which is the final proof that what you've learned is a systems architecture pattern, not a JavaScript quirk.

Check yourself.
Name the four parts of the universal machine, and for each, give one browser vs Node difference that lives in that part.
A new API is announced. What three questions fully characterize its scheduling behavior, and what five line experiment brackets it against known reference points?
Your teammate fixes a flaky "missed event" bug by wrapping the listener attachment in and the test goes green. Using queue vocabulary, explain what the actual bug likely was and why the fix is wrong even though the test passes.
You have a 3 second CPU bound computation. Compare handling it with (a) chunking + on the main thread vs (b) a Web Worker: what does each fix, what does each cost, and what property of the work decides between them?
In the collaborative editor design, why were remote edit bursts buffered and applied via postTask slices instead of applied directly inside each WebSocket message handler, and what would the trace of the rejected design look like?

Answers
Loop (single thread, run to completion, same everywhere; difference: the browser's turn may end in rendering steps, Node's turn advances a phase carousel and may park in poll). Queues (browser: per source task queues, microtasks, rAF list, postTask priorities; Node: phase queues, nextTick, microtasks). Insertion rules (e.g., setImmediate becomes check phase exists only in Node; rAF list exists only where there's rendering). Service rules (browser may pick among task queues by priority and renders between turns; Node drains nextTick before microtasks between every callback).
Which queue does it enqueue into? How is that queue serviced (one per turn vs drain to empty, and in what order relative to other queues)? Can it starve or be starved? Experiment: call it alongside and (and setImmediate/nextTick in Node), log the order, and see where the callback lands relative to those brackets.
The event is delivered as a task; the listener was being attached after an await/deferral, so a task carrying the event could run before the attachment, a lost signal race. The delay makes the attachment usually win, but nothing in the service rules prevents the bad interleaving; it's rarer, not impossible. Correct fix: attach the listener synchronously before returning to the loop (fix the insertion point, not the timing).
(a) fixes responsiveness between slices: input and rendering get turns; costs slicing overhead, code complexity, and the total compute still occupies the main thread's timeline. (b) removes the compute from the loop entirely, converting jank into message latency; costs copy/transfer of inputs/outputs and a message protocol, and forfeits DOM access during the work. Decider: total CPU weight and DOM dependence, heavy + DOM free becomes worker; light per item or DOM coupled becomes chunk and yield.
Applying directly means a reconnect burst becomes hundreds of consecutive message tasks, each with its own handler work, the loop services them back to back and rendering opportunities are crowded out, freezing the UI for the burst duration. Buffering makes each message task trivially cheap, and the postTask applier slices the real work with yields so paint and input interleave. The rejected design's trace: a dense comb of many small same source tasks with no paints between them.

TL;DR.
One machine: a loop + queues + insertion rules + service rules. Browser and Node are two configurations of it, not two models.
The microtask queue is the identical component in both hosts, drain to empty after every callback; Node adds nextTick above it, the browser adds rendering steps after tasks.
Any API is characterized by three questions: which queue becomes how serviced becomes can it starve or be starved.
Verify placements with five line probe scripts bracketed by and; never trust an unverified model.
Ordering bugs are queue identification bugs: the callback was on a later queue than the author assumed. Fix the insertion point; delay based fixes just make races rarer.
The loop schedules waiting, not computing: CPU heavy + DOM free work belongs on a worker, a separate thread with its own loop, connected by message passing tasks.
Design scheduling architecture by latency class: must not miss becomes sync/microtask; this frame becomes rAF; prompt but yielding becomes prioritized tasks with yields; eventual becomes idle + deadline; heavy becomes worker.
Every queue assignment should come with the failure mode of its rejected alternative, if you can't name it, you don't understand the assignment.
Each thread has its own complete loop; multi worker programs are families of machines linked by message tasks.
Instrument for starvation from day one (longtask, loop delay monitoring) so regressions surface as numbers.


Part 15. Debug.

The Event Loop & Schedulers: Debugging at Staff Level.
The playbook for when the loop misbehaves, every freeze, jank spike, starved health check, and "why did that fire in that order" is one of a small, knowable set of failure modes, and this is the ordered, evidence first way a staff engineer corners each one without flailing.

The loop debugs badly with intuition because it fails silently and by omission: nothing throws, nothing logs, the thread just quietly makes everyone wait. So the discipline here is the opposite of "read the stack trace." It's: name the failure class first, look at the cheapest gauge that distinguishes classes, and only then descend. The concepts.md model is your map; tools.md is your instrument panel; this is the route you walk with both in hand.

How this layer fails.

The loop has a small vocabulary of failure, and almost every real incident is one of these. Learn the taxonomy and half your debugging is just classification.
The synchronous hog. One callback runs too long, a big parse, a catastrophic backtracking regex, a giant synchronous loop, an accidental readFileSync in a request path. Run to completion means the loop can't do anything until it returns: no tasks, no microtasks, no rendering, no I/O. In the browser this is a frozen tab and dropped frames; in Node it's spiking p99 and timed out health checks. This is the most common failure and the easiest to locate once you accept it exists.
The self refilling queue (microtask / nextTick starvation). You technically yield, your callback returns, but you enqueue new work into a queue that drains before everyone else's. A recursive or queueMicrotask chain starves tasks and rendering in the browser; recursive process.nextTick starves I/O in Node. The tell that distinguishes this from the hog: the call stack is empty the whole time, no single callback is long, and the profiler shows thousands of tiny slivers instead of one fat block. The loop is spinning furiously and reaching no one.
Death by a thousand small tasks. No single task crosses the 50ms long task line, but they arrive so densely the loop never gets a rendering opportunity or never drains the input queue. Invisible to the Long Tasks API (each one is "fine"), lethal to responsiveness in aggregate. Common with chatty observers, per item timers, or an over eager scheduler.
Timer and interval drift under load. setTimeout/setInterval delays are floors, not promises. Under a busy loop your "every 1s" poll fires late and bunches; a naive setInterval doing more work than fits in its period silently overlaps or backs up. Presents as "the timer is wrong" when the real cause is the loop couldn't reach it.
Phase ordering surprises (Node). setImmediate vs flips depending on whether you're at top level or inside an I/O callback; a callback lands a phase later than you expected; process.nextTick jumps ahead of a promise you thought would win. These are correctness bugs that hide until a specific scheduling context triggers them, the classic "works in tests, wrong in the I/O path."
Ordering / promise races. Two async chains resolve in an order you didn't intend, a cache write that lands after the read that should have seen it, an event emitted before its listener attaches, an await that reorders work you assumed was sequential. Not a performance failure at all; a causality failure that the loop's queue rules make deterministic but unintuitive.
Starved specific work amid a healthy looking loop. The loop is busy and utilization looks reasonable, but one particular job, a health check, a heartbeat, a low priority render, never gets served because higher priority work keeps arriving. The system reports "healthy" on every gauge except the one that's dying.

The triage sequence.

The first fifteen minutes are about classification, cheapest gauge first, not root cause. You are trying to place the incident in the taxonomy above, because the class dictates every later move.
First: which runtime, and is the loop itself the victim? Browser or Node changes the whole toolset. In Node, your very first gauge is event loop delay p99, is the loop actually lagging, or is the pain downstream (slow DB, exhausted pool) with a perfectly healthy loop? In the browser, your first gauge is a tight Performance recording around the one reproducing interaction. You look here first because it's the cheapest signal that splits "the loop is stalled" from "the loop is fine and something else is slow", and those two lead opposite directions. Chasing a profiler before this split is how people burn an hour profiling a healthy loop.
Second: hog or refill? If the loop is stalled, the single most valuable distinction is one long block versus a swarm of slivers. Look at the flame chart / profile shape. One fat block = synchronous hog becomes find the function. Empty stack, thousands of tiny entries, no single long task = self refilling queue becomes find who's re enqueuing. You do this second because it's a binary that eliminates half the taxonomy in one glance, and the two halves need completely different tools (a CPU profile for the hog; queue/scheduling reasoning for the refill).
Third: is it CPU or waiting? In Node, read event loop utilization. Pegged near 1.0 = CPU bound, the fix is off loop work or fewer cycles. Low utilization but bad latency = you're waiting on something downstream and scaling Node is the wrong lever. You defer this to third because it only matters once you know the loop is involved, but it's the check that prevents the most expensive wrong decision (scaling the wrong tier).

The ordering logic in one line: runtime becomes is the loop the victim becomes hog vs refill becomes cpu vs wait. Each step is cheaper than the next and eliminates whole branches, so you never pay for a profile or a trace until the coarse gauges have earned it.

Localizing the fault.

Once classified, the game is bisection, cutting the search space in half, and the loop offers some domain specific scissors.
Bisect by disabling scheduled work, not by reading code. The loop's culprits are usually scheduled, so silence schedulers in halves: disable half your timers/intervals/observers/animation callbacks and see if the stall survives. A janky dashboard with twelve widgets: cut six, is it smooth? The offending widget is in the half that still janks. This finds the culprit far faster than reading twelve useEffects.
Bisect the deploy, then the profile. Loop regressions are overwhelmingly "it got slow after Tuesday." Before you read a single flame graph, diff a good deploy profile against the bad one, the frame that grew is the regression. This collapses "which of 40 merged PRs did it" into "this function's self time tripled," which usually points straight at the PR.
For the self refilling queue: instrument the enqueue, not the drain. You can't easily catch a microtask mid drain, but you can count how often the suspected scheduler re arms itself. A recursive nextTick/microtask/postTask that fires thousands of times per second with the stack empty is your smoking gun. Wrap the suspect scheduling call to increment a counter; a runaway counter localizes the crime without a trace.
For phase ordering bugs: reproduce the context, not just the code. The bug lives in where the code runs (top level vs inside an I/O callback vs inside a timer), so the localization move is to reproduce the exact scheduling context in isolation, pull the ordering sensitive snippet into a tiny script and run it both at top level and inside an fs/socket callback. The order flips, and you've reproduced the bug deterministically in ten lines.
For ordering/promise races: walk it on paper before you touch a tool. The ordering algorithm from L04, sync to the bottom, drain microtasks, take one task, repeat, resolves most "wrong order" bugs faster than any debugger, because the loop is deterministic and the answer is derivable. Reach for async stack traces only when paper says the code should be right but reality disagrees, which usually means a callback is scheduled somewhere you didn't expect.

The hard bugs.

These are the nightmares, the ones that survive a first pass, and the specific way a staff engineer corners each.
The heisenberg regex / catastrophic backtracking. A synchronous hog that only fires on specific inputs, so it's absent from every test and reproduces once a day in prod on a user string you never see. It presents as a random multi hundred millisecond loop delay spike with no pattern. How you corner it: capture the input, not just the profile, a continuous CPU profile of the bad window will show the time inside the regex engine, and the fix is logging the offending string so you can reproduce deterministically. The tell is a wide flame frame inside regex matching with zero allocation; it's pure CPU on one input.
The accidental synchronous I/O in a hot path. Someone adds readFileSync "just for config," or a logging library flushes synchronously, and now every request blocks the loop for a few milliseconds, invisible per request, devastating at p99 under load. How you corner it: it hides from profilers because each hit is short; the move is the sync I/O detection trace flag Node offers, which flags synchronous I/O after the first tick. Loop delay p99 climbing with utilization not pegged (the loop is blocked waiting on the disk, not burning CPU) is the fingerprint.
The microtask starvation heisenbug. A recursive promise/microtask loop that only arms under a race, a retry that re schedules itself, an observer that reacts to its own mutation. It wedges the loop with an empty stack, so it reads as "not much CPU" and profilers under count it. How you corner it: stop trusting the CPU number and look at the shape, thousands of identical tiny microtasks with an empty stack is unmistakable once you know to look. Instrument the suspected self scheduling call with a counter; a runaway count with the stack empty confirms it.
The prod only phase race (setImmediate/setTimeout/nextTick). Works in every test because tests run the snippet at top level; wrong in prod because prod runs it inside an I/O callback where the phase ordering differs. How you corner it: don't debug it in place, extract the ordering sensitive code and run it in both contexts as described in Localizing. Once you can flip the order on demand, the fix (pin the ordering with the right primitive, or stop depending on cross phase ordering at all) is obvious.
The starved health check / heartbeat. The service is busy and every dashboard is green, but the liveness probe times out and the orchestrator kills a healthy process, causing a restart storm that looks like a crash loop. How you corner it: correlate the probe's timeout timestamps against loop delay p99, they'll align on the spikes. The insight is that the loop was never dead, just fully booked; the fix is scheduling priority (the probe must be able to cut the line) or moving the probe off the busy loop entirely, not "fixing the crash" that never happened.

False trails.

These symptoms reliably point people at the wrong cause. Knowing them saves hours.
"The setTimeout is firing late, so the timer is broken." The timer is fine; the loop couldn't reach it. Late timers are a symptom of a blocked loop, not a bug in timing. Chasing the timer wastes time you should spend finding the hog holding the thread.
"CPU is low, so it's not a CPU problem." A self refilling microtask/nextTick loop wedges the loop while showing modest CPU, because the work is a swarm of tiny samples the profiler under represents. Low CPU with a stalled loop points toward a starvation loop, not away from a compute problem, the opposite of the naive read.
"It's smooth on my machine, so the report is wrong." Your hardware is 3 5x faster than the p75 user's phone on a congested network. Local smoothness proves nothing about the field; dismissing the report sends you looking for a bug that only exists where you refuse to measure.
"async/await made it asynchronous, so it can't be blocking." async is scheduling sugar, not a second thread. A synchronous hog wrapped in an async function with no await inside blocks exactly as hard as it did before. The async keyword lures people away from the real synchronous culprit.
"High event loop utilization means the server is unhealthy." A busy async server legitimately handling load also shows high ELU. Utilization is only damning when it's high and latency is suffering; treating high ELU alone as the bug sends you optimizing a server that's fine.
"The stack overflow is the bug." A from deep recursion is a different failure from microtask starvation, which keeps the stack empty. Confusing the two sends you looking for recursion depth when the problem is queue re arming, or vice versa.

When to stop debugging.

Root causing is a luxury an active incident often can't afford. The staff judgment is knowing when to switch from "why" to "make it stop," and doing it without destroying the evidence you'll need later.

Stop and stabilize when the loop stall is actively burning users or dropping requests and you have a known safe lever: roll back the suspect deploy first, argue about root cause after. If a bisected deploy is the likely cause, reverting it is faster, safer, and more certain than diagnosing forward, and a healthy system buys you unlimited time to root cause in a calm environment. The same logic applies to feature flagging off the suspect feature, or shedding load / routing away from a pegged box: mitigation restores the SLO; diagnosis restores your understanding, and only one of those is on fire.

Preserve evidence while you stabilize. The failure mode of rollback first is that you fix it and can never reproduce it, so the bug returns next quarter with no leads. Before you roll back: grab a CPU profile of the bad process, snapshot the loop delay/utilization histograms, and capture the offending inputs (the request that triggered the regex, the payload that armed the starvation loop) if your logging can. A rolled back deploy plus a saved plus the trigger input is a bug you can kill at leisure; a rolled back deploy with nothing saved is a bug you merely postponed.

Keep root causing when the impact is bounded (jank on a non critical path, a rare spike well inside SLO) and stopping would destroy a hard to reproduce signal. A once a day heisenberg regex spike that isn't breaching SLO is worth catching live with a profile, because you may never get another clean shot. The trade is always: mitigation cost vs. the value of the evidence you're standing in. When users are hurting, stabilize; when they're safe and the evidence is fleeting, stay in it.

See also.
tools.md, the instrument panel these moves drive
concepts.md, the loop model this playbook debugs against
L08, Starvation and Long Tasks, the failure mode mechanics in depth
L04, The Ordering Algorithm, the paper method for ordering/race bugs
L06, Node.js and libuv Phases, the phase model behind Node ordering surprises
Browser Rendering Pipeline, where dropped frames and jank become pixels
Profiling & Benchmarking, general profiler technique beyond the loop
Web Performance, INP, RAIL, and field responsiveness in the wider context


Part 16. Tools.

The Event Loop & Schedulers: Tools.
The staff engineer's instrument panel for the loop, the handful of instruments that turn "the page feels janky" and "the server stalls under load" from vibes into measured, located facts, plus what to wire in before the incident so you're reading gauges instead of guessing.

You already have the mental model from concepts.md: one thread, a loop pulling from prioritized queues, run to completion, microtasks draining to empty, Node's phase carousel. Tools are how you observe that machine from the outside, because the loop gives you almost nothing for free. It doesn't log. It doesn't warn you when a task runs 400ms. It just quietly makes everyone wait. The whole job of tooling here is to make the invisible "between", the moment the loop can't reach, visible and measurable.

The toolbox at a glance.

Core tools, deeply.

Chrome DevTools Performance panel.

What it is. A timeline recorder that shows the main thread as a horizontal track of stacked, colored blocks, each block a task, each sub block a function frame, time flowing left to right. Rendering work (style, layout, paint, composite) shows on its own rows, so you can see the whole loop turn: task, microtask drain, then the rendering opportunity, or the absence of one.

How a staff engineer actually uses it. The tutorial teaches you to hit record and stare at flame charts. That's not the move. The move is to record around a specific interaction, start recording, do the one click that janks, stop, so the trace is seconds long, not minutes. Then you ignore the flames at first and go straight to the long task markers: the red hatched triangle in the corner of any task over 50ms. That triangle is the loop telling you exactly where it couldn't reach a "between." You click that one task, read its self time breakdown, and only then descend into the flame chart. You're also reading the gaps: a long stretch of main thread block with no green paint bars means every frame in that window was dropped. The number that matters is the task's total duration against your frame budget ( 16.7ms at 60Hz), not the prettiness of the chart.

One power move. Sprinkle and (the User Timing API) into suspect code paths before recording. Your named measures appear as labeled bands in the Timings track, turning an anonymous yellow blob of "Scripting" into "this band is parseCsv, that band is hydrate." You stop guessing which function the flame frame belongs to because you labeled it yourself.

Its blind spot. It shows you that a task was long and what ran inside it, but not why the task was scheduled when it was, nor the queue it came from. It won't tell you a microtask starved rendering versus a single long task, a self refilling microtask loop shows up as thousands of tiny slivers, not one honest block, and it's easy to misread as "lots of small work" instead of "one queue eating the loop." And it can't see the field: your machine is faster than your users' machines, so a trace that looks clean locally proves nothing about the p75 phone.

The Long Tasks API (PerformanceObserver + longtask).

What it is. A browser API that fires an observer callback every time a task exceeds 50ms, the same 50ms RAIL threshold the concepts guide anchors on. You register a PerformanceObserver for the longtask entry type and get entries with a start time and duration.

How a staff engineer actually uses it. Not in DevTools, in production, streaming to your telemetry. The staff insight is that jank is a field problem: it happens on a mid tier Android on a congested network, never on your M series laptop. You wire a long task observer into real sessions, count long tasks per page load and total blocking time, and alert on regressions. It converts "a user said it felt slow" into "long task count on the checkout route jumped 3x after the Tuesday deploy."

One power move. Correlate long task timestamps against your own route/interaction marks so a long task is attributable to a feature, not just a URL. A long task with no name is noise; a long task stamped "fired during add to cart" is a ticket.

Its blind spot. Bare longtask is nearly anonymous: the entry attributes the task to a coarse container (often just the top level document), not the function or script that caused it. It also can't see anything under 50ms, death by a thousand 40ms tasks slips right past it, and it says nothing about microtask starvation, which never registers as a single long task at all. That anonymity is exactly what the next tool fixes.

The Long Animation Frames API.

What it is. A newer, sharper successor observed the same way (PerformanceObserver, entry type ). Instead of measuring one task in isolation, it measures a whole slow frame, all the work between two rendering opportunities, and, crucially, hands you attribution: which scripts ran, roughly where they came from, and how the frame's time split between script, style, and layout.

How a staff engineer actually uses it. As the production upgrade over longtask when you can rely on it. You keep the same field monitoring posture but now your alerts carry a suspect. "Slow frame, 180ms, dominated by a script from " is a directly actionable finding, you can go argue with the third party or defer their script, instead of re profiling locally hoping to reproduce.

One power move. Use the script attribution to catch third party regressions you didn't ship, the tag manager, the chat widget, the A/B tool. These are the janks that survive every internal review because the offending code isn't in your repo, and LoAF is the only field instrument that reliably fingerprints them.

Its blind spot. Availability and resolution: it's a relatively recent Chromium family API, so your Safari and Firefox users aren't covered, and attribution is best effort, it points at a script, not always the exact line. Treat it as a lead, then confirm with a profiler.

Node: perf hooks.monitorEventLoopDelay.

What it is. A Node core API  that samples how late the loop is running relative to when it should have ticked, and accumulates the samples into a histogram, so you get percentiles (mean, p50, p99, max), not just a single lagging number.

How a staff engineer actually uses it. The naive version of this metric is the classic "measure setTimeout drift" trick, schedule a timer for N ms, see how much later than N it actually fires, and call the difference lag. It works and it's fine for a quick check, but it's a single coarse sample. monitorEventLoopDelay is the grown up version because it gives you the tail. Loop health is a p99 story: a mean lag of 2ms with a p99 of 800ms is a server that feels fine on dashboards and drops requests during GC pauses or a hot sync loop. You export the histogram percentiles to your metrics system and alert on p99, not mean.

One power move. Put loop delay p99 on the same dashboard as request latency p99 and GC pause time. When they spike together, you've localized the cause without a single profile: the loop is being held, and now you go hunting for the synchronous hog or the self refilling nextTick queue from the starvation rung.

Its blind spot. It tells you the loop is lagging but never why, it can't distinguish "one 900ms synchronous JSON parse" from "the thread pool is saturated and callbacks are backed up" from "GC stop the world." It's a smoke detector, not a map. High delay is your signal to reach for a CPU profile or a trace, not your diagnosis.

Node: eventLoopUtilization.

What it is. A companion in perf hooks  that returns the fraction of time the loop spent active (running your JS and callbacks) versus idle (parked in the poll phase waiting on I/O), between two readings.

How a staff engineer actually uses it. To answer the single most important scaling question before you spend money: is this box loop bound or I/O bound? ELU near 1.0 means the loop is pegged running JavaScript, you're CPU bound, and adding concurrency or bigger I/O timeouts won't help; you need to move work off the loop (worker threads, offload, chunking) or add processes. ELU low while latency is still bad means the loop is mostly waiting, the bottleneck is downstream (a slow database, an exhausted connection pool), and scaling the Node tier is the wrong fix. This one ratio kills more bad scaling decisions than any profiler.

One power move. Sample ELU per request handling window in a worker and shed load or route away when it climbs, utilization as a live backpressure signal, not just a dashboard metric.

Its blind spot. It's a ratio of busy to idle; it says nothing about what the busy time was spent on, and a healthy async server that's simply handling lots of legitimate traffic also shows high ELU. High utilization isn't automatically bad, it's only bad when it's high and latency is suffering.

CPU profilers (DevTools, clinic flame).

What it is. Sampling profilers that periodically snapshot the call stack and aggregate the samples into a flame graph, wide frames burned the most CPU. In the browser it's built into the Performance panel; in Node you can capture a with the startup flag (or via the inspector) and open it in DevTools, or use flame graph tools like and the Clinic Flame view.

How a staff engineer actually uses it. Only after a coarse instrument (long task, loop delay p99) has already told you a specific window is hot. Profiling blind, recording everything and hoping, buries the signal. You profile the known bad window, read the flame graph for the widest frame you can actually change (ignore the wide framework frames you can't), and you look for the two classic shapes: one wide plateau (a single expensive function, optimize or move off thread) versus a broad even spread (death by a thousand cuts, usually an algorithmic or allocation problem, not one hot line).

One power move. Diff two profiles, one from a good deploy, one from the regression, instead of reading one in a vacuum. The frame that grew is your regression; you stop debating whether a function is "normally that expensive."

Its blind spot. Sampling profilers under represent very short, very frequent calls and can miss the scheduling nature of a bug entirely: a microtask starvation loop shows up as a modest amount of CPU spread across zillions of tiny samples, which reads as "not that hot" even though the loop is completely wedged. Profilers answer "where did CPU go," not "why did the loop never advance."

Async stack traces & AsyncLocalStorage.

What it is. Async stack traces (in DevTools and Node's inspector) stitch the synchronous stack together with the stack that scheduled the current callback across await, and timer boundaries. AsyncLocalStorage (Node) carries a context value through an entire async causal chain so every downstream callback can see where it came from.

How a staff engineer actually uses it. To answer "who scheduled this?", the question that ordering bugs and orphaned callbacks always reduce to. When a promise reaction fires at a surprising time, the async stack shows you the await it resumed from. When a request's work fans out across dozens of callbacks and one of them misbehaves, AsyncLocalStorage lets you tag the whole chain with a request ID so logs from any depth are attributable to the originating request.

One power move. Establish a request scoped context at the top of every inbound handler and read it in your logger, so every log line, no matter how many awaits deep, automatically carries the request ID. Causality across the loop becomes greppable.

Its blind spot. Async context and deep async stacks have real overhead, so they're a development and targeted production tool, not something you leave maxed out everywhere. And they trace causal scheduling, not timing, they'll tell you who queued a callback, never how long it waited in the queue.

Tracing (Perfetto /, Node ).

What it is. The lowest level view: a firehose of timestamped events from the runtime itself, viewed on a zoomable timeline. The browser writes traces you open in Perfetto; Node exposes trace event categories you enable at startup and various targeted diagnostics.

How a staff engineer actually uses it. As the tool of last resort for genuine nondeterminism, the phase ordering puzzles from the libuv rung, the "setImmediate vs setTimeout flipped after we added an I/O call" mysteries, the once in a thousand race. You don't trace to browse; you trace to answer one specific ordering question you've already framed, because the output volume is punishing.

One power move. When you suspect accidental synchronous I/O sneaking into a hot path (the quiet killer of Node loop latency), Node can surface synchronous I/O that happens after the first tick, a targeted trace flag exists for exactly this. It catches the fs.readFileSync someone added "just for config" that's now blocking every request.

Its blind spot. Volume and interpretation cost. A trace answers a precise question expensively; it's a terrible way to discover that you have a problem. Everything above this row exists so that you rarely have to come down here.

Choosing under pressure.

"The page froze / feels janky" (browser, in front of you). Performance panel, recorded tightly around the one interaction. Go to the long task triangle first, then the flame chart, then confirm with the paint bars that frames were actually dropped. If you can't reproduce it locally, you're in the wrong environment, pivot to field data.

"Users report jank but it's fine on my machine" (browser, in the field). Long Tasks / Long Animation Frames from real sessions, correlated to route and deploy. The regression is real; your hardware is lying to you. LoAF's script attribution is your fastest path to a named culprit, especially a third party one.

"The Node service stalls / p99 latency spikes / health checks time out." monitorEventLoopDelay p99 first, confirm the loop itself is lagging and not a downstream dependency. Then eventLoopUtilization to split CPU bound from I/O bound. Then, and only then, a CPU profile of the bad window. Reaching for the profiler first is the rookie move; the two cheap perf hooks gauges tell you whether profiling is even the right tool.

"The output order is wrong / a callback fires at the wrong time." This is a reasoning problem before it's a tooling problem, walk it on paper with the ordering algorithm from L04. If paper doesn't resolve it, async stack traces to see what scheduled the surprising callback, and tracing only if genuine phase nondeterminism is on the table.

Setup that pays rent.

The staff move is the boring one: the incident is not the time to add logging. The loop is a machine that stalls silently, so the entire game is being able to read gauges you installed on a calm Tuesday. Wire these in before you need them:
Ship a field long task / LoAF observer in your real user monitoring from day one, tagged with route and deploy version. When jank lands, you already have the before/after; you're comparing, not scrambling to instrument a live incident.
Put event loop delay p99 and event loop utilization on the Node service dashboard, next to request latency p99 and GC pause time, with an alert on loop delay p99. These three lines moving together is the diagnosis for most server stalls, but only if they're already being recorded when the stall happens.
Name your hot paths with User Timing marks (performance.mark / performance.measure) in the code you already suspect will matter, the parse, the hydrate, the render, the serialize. A trace with your own labels in it is worth ten anonymous flame charts, and you can't add the labels once you're staring at a frozen prod.
Establish request scoped async context (AsyncLocalStorage) at every inbound boundary and thread it into your logger, so causality across await boundaries is greppable by request ID before you ever need to trace one.
Keep continuous CPU profiling capturable in production, the ability to grab a of a live process on demand. The bug that only happens in prod under real load is the one you most need a profile of and least often can reproduce to get one.
Set an event loop delay budget and fail CI against it. A synthetic load test that asserts loop delay p99 stays under a threshold catches the sync hog regression at the pull request, which is the only place it's cheap to fix.

The through line: every one of these makes the loop's invisible "between" visible ahead of time. When the page freezes or the server stalls, you want to be reading instruments, not installing them.

See also: debug.md for the playbook that drives these instruments, and concepts.md for the model they're observing.


Part 17. Dictionary.

The Event Loop & Schedulers, Dictionary.

Every technical term the ladder uses, defined plainly. Alphabetized.

await, Syntax that pauses an async function at that point and resumes it later as a microtask once the awaited value settles. Everything after the await in that function is effectively a promise reaction; the code before it runs synchronously.

backpressure, Slowing down a producer when a consumer can't keep up, so queues don't grow without bound. In event loop terms it's a scheduling decision: stop enqueuing work faster than the loop can drain it.

blocking, Occupying the single JavaScript thread with synchronous work so that no other task, callback, or render can run until it finishes. Distinct from waiting, where the thread is free while an operation completes elsewhere.

call stack, The engine's record of which function is currently running and which functions called it. The event loop only pulls the next job when the stack is empty; run to completion means the stack drains fully before anything else runs.

check phase, The libuv phase that runs immediately after poll, where setImmediate callbacks execute. Its position right after poll is why setImmediate deterministically beats when both are scheduled inside an I/O callback.

close callbacks phase, The final libuv phase, where close type callbacks run, e.g. the event after.

composite, The last stage of the rendering pipeline, where the browser combines already painted layers into the final frame on screen, typically on the GPU.

drain to empty rule, The microtask queue is processed until it is completely empty, including microtasks enqueued during the drain. This is why a microtask that queues another microtask (recursively) can starve tasks and rendering forever.

event loop, The host provided loop that repeatedly picks the next piece of work (a task), runs it to completion, drains microtasks, and possibly renders. It is the mechanism by which single threaded JavaScript handles many concurrent activities.

event loop utilization (ELU), A Node metric  giving the fraction of time the loop spent actively working vs idle. High ELU means the loop rarely gets to rest and latency is suffering.

forced synchronous layout (layout thrash), Reading a layout dependent property (like offsetHeight) after writing styles, forcing the browser to compute layout immediately mid task instead of once at render time. Alternating reads and writes in a loop multiplies this cost.

frame, One complete rendered picture of the page. At a 60Hz display the browser aims to produce a frame roughly every 16.7ms; missing that deadline shows up as jank.

handles and requests, libuv's two kinds of loop references: long lived objects (servers, sockets, timers, handles) and one shot operations (a pending fs read, requests). The Node process stays alive as long as active handles or requests remain, unless they are unrefed.

host, The environment embedding the JavaScript engine, a browser or Node.js. The host, not the engine, owns the event loop, the queues, and APIs like setTimeout and fetch.

idle/prepare phase, Internal libuv phases that run before poll each iteration. Used by libuv itself; not directly exposed to JavaScript, but part of the full phase carousel.

isInputPending, A Chromium API letting long running code ask "is a user input event waiting?" so it can yield only when it actually needs to, instead of yielding on a fixed cadence.

IntersectionObserver, A browser API that reports asynchronously when an element enters or leaves the viewport (or another element). Its callbacks are delivered as part of rendering adjacent scheduling rather than as ordinary tasks you queue yourself.

jank, Visible stutter caused by frames being delayed or dropped, usually because a long task held the loop past the frame deadline.

libuv, The C library that provides Node.js with its event loop, phase model, thread pool, and cross platform async I/O. Node's loop lives in libuv; V8 only executes the JavaScript.

long task, Any task occupying the loop for more than 50ms. During it, input can't be handled and frames can't be produced, so long tasks are the standard unit of "why does the page feel laggy". Observable via PerformanceObserver with the longtask entry type.

macrotask, Common informal name for a task (see task), used to distinguish it from a microtask. The HTML spec itself only says "task".

MessageChannel, A browser API creating a pair of message ports; posting a message queues a task with no timer clamping. Historically used as a faster than way to yield to the loop.

microtask, A small unit of work run from the microtask queue, which is drained to empty at each microtask checkpoint, before the loop takes another task. Promise reactions, queueMicrotask callbacks, and MutationObserver deliveries are microtasks.

microtask checkpoint, The spec defined moment when the microtask queue is drained: whenever the call stack empties, including after each individual callback runs, not just between tasks.

MutationObserver, A browser API that batches DOM change notifications and delivers them as a microtask, so you see a consistent snapshot of changes after the current code finishes rather than one callback per mutation.

pending callbacks phase, The libuv phase that runs certain system level callbacks deferred from the previous loop iteration (e.g. some TCP error callbacks).

phases (libuv), The fixed stops in Node's loop carousel, in order: timers becomes pending callbacks becomes idle/prepare becomes poll becomes check becomes close callbacks. Each phase drains its own queue of callbacks before the loop moves on.

poll phase, The libuv phase where Node blocks waiting for I/O events (sockets becoming readable, etc.) and runs their callbacks. Its blocking timeout is computed from the nearest timer deadline, so the loop wakes up in time to fire timers.

Prioritized Task Scheduling API, The web standard (scheduler.postTask, scheduler.yield, TaskController) that adds explicit priorities and controllable scheduling on top of the plain task queue.

process.nextTick, Node's ultra priority queue: its callbacks run after the current operation completes, before promise microtasks, between every callback. Useful for "emit after construction" patterns; dangerous because recursive nextTick starves I/O entirely.

promise reaction, The callback attached with // (or the resumption of an await). Reactions always run as microtasks, even when the promise is already settled at attach time. Each link in a chain is one microtask.

queueMicrotask, The standard function for putting a plain callback directly on the microtask queue, without creating a promise.

requestAnimationFrame (rAF), Registers a callback to run inside the rendering steps, right before style/layout/paint of the next frame. The correct primitive for animation because it fires exactly once per frame, aligned with vsync, unlike timers.

requestIdleCallback, Schedules low priority work to run when the browser is idle, passing a deadline object saying how much idle time remains. The predecessor idea to postTask's background priority.

rendering opportunity, The spec's term for the moment after a task (plus microtask drain) when the browser may update the screen. Rendering is not guaranteed after every task, the browser skips it when nothing changed or when the display isn't due for a frame.

rendering steps, The pipeline the browser runs when it takes a rendering opportunity: run rAF callbacks, then recalculate style, layout, paint, and composite. Multiple synchronous style writes within one task still produce only one trip through this pipeline.

ResizeObserver, A browser API delivering element size change notifications during the rendering steps, after layout, so observed sizes are consistent with what will be painted.

run to completion, The guarantee that once a job starts, it runs until its synchronous code finishes; nothing preempts it mid function. This is why one infinite loop freezes the whole page., Queues a callback as a prioritized task (, or background), returning a promise for its result. Accepts a TaskSignal for abortion and dynamic priority change., Awaitable yield point that gives the loop a chance to run higher priority work, then resumes your code as a continuation that goes ahead of other same priority tasks, fixing 's back of the line problem.

setImmediate, Node API that queues a callback for the check phase, i.e. immediately after the current poll phase. Inside an I/O callback it always beats; at top level the winner is nondeterministic.

setInterval, Schedules a callback as a repeating timer task at (at least) the given interval. Like all timers, delays are minimums, not guarantees.

setTimeout, Schedules a callback as a task not before the given delay. The delay is a minimum: the callback still waits for the current script, earlier tasks, and microtask drains.

single threaded, JavaScript executes on one thread per realm: one call stack, one job at a time. Concurrency comes from the event loop interleaving jobs, not from parallel execution.

starvation, When one queue keeps refilling itself so the loop never reaches other work: recursive microtasks starve tasks and rendering; recursive process.nextTick starves I/O; a synchronous loop starves everything.

task, The event loop's basic unit of work: a script run, a timer callback, an event handler, a message. The loop takes one task per turn, runs it to completion, then drains microtasks before taking the next.

task queue, A queue holding tasks from one or more task sources. The spec allows multiple task queues and lets the browser choose which to service next (e.g. prioritizing input), as long as order within a source is preserved.

task source, The origin category of a task, timers, DOM events (user interaction), networking, message events. Tasks from the same source run in FIFO order; across sources, the browser may prioritize.

TaskController / TaskSignal, The controller/signal pair for postTask tasks: the controller can abort a scheduled task or change its priority after scheduling; the signal is what you pass into postTask.

thread pool (libuv), A small pool of worker threads (default 4) libuv uses for operations without good OS async APIs, file system, DNS lookup (getaddrinfo), some crypto. Network sockets do not use it; they use the OS's async I/O (epoll/kqueue/IOCP).

timer clamping, Browser rules that round timer delays up: nested setTimeout chains deeper than 5 levels are clamped to a minimum of 4ms, and background tabs get throttled far more aggressively.

timers phase, The first libuv phase, where callbacks of expired setTimeout/setInterval timers run. Whether a timer has "expired" is checked against the phase's start time, which is why timer firing is best effort.

vsync, The display's fixed refresh signal ( every 16.7ms at 60Hz) that the browser aligns frame production to. rAF callbacks fire in step with it.

waiting, Having an operation (network, disk, timer) in flight while the JavaScript thread is free to run other work. The loop's whole purpose is to turn waiting into concurrency without threads.

Web Worker / worker threads, Mechanisms for running JavaScript on genuinely separate threads with their own event loops, communicating by message passing. The escape hatch when work is CPU bound and no amount of scheduling on the main loop will help.

yield (to the event loop), Deliberately ending your current task and scheduling the rest of your work later, so input, rendering, and other tasks can run in between. The yield primitive you pick (task, rAF, idle callback, scheduler.yield) decides where your continuation lands in line.
