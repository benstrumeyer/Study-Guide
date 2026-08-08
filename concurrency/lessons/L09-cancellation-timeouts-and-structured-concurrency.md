# L09 — Cancellation, Timeouts, and Structured Concurrency

> **Any fool can spawn a task; the engineer knows how it ends.** Stopping concurrent work correctly is where systems leak, hang, and lie — and structured concurrency is the design pattern that finally makes the lifetime of every task legible.

**Tier:** Expert  ·  **Lesson handle:** Pseudocode for a fan-out-with-deadline operation that calls three slow downstream services, propagates a cancellation token/context to all three, returns when the deadline hits, and documents what each downstream must do to actually stop — plus one sentence on what structured concurrency buys over three fire-and-forget tasks.

---

## Intuition

Picture a project manager who sends three team members off to gather data before a 5 p.m. presentation. At 4:55 she calls out "Stop! Wrap it up!" One team member is at her desk, hears immediately, saves her notes, and returns. A second is in a meeting room with the door closed — he hears nothing, keeps working, and shows up at 5:30 with a complete report nobody will read. The third is deep in a server room with headphones on; he never hears the call at all, keeps the server room door propped open through the night, and a security guard has to come find him at midnight still running queries.

The manager's "stop at 5pm" was a fiction for two of the three workers. She said the words, but the words reached nobody who could act on them. The deadline existed only in her head, not in the plumbing that connected her to the work being done.

This is what a timeout looks like in a system where cancellation hasn't been plumbed through. The outer clock fires — the caller decides the operation has timed out, marks the request as failed, and moves on. But the downstream call that was blocked inside a database driver, or inside a third-party HTTP library that doesn't accept a cancellation signal, keeps running. It holds its connection. It holds whatever lock or buffer it was waiting on. It might produce a result that now has no consumer, or worse, commit a write that the caller assumed was never made. The timeout freed the caller. It freed nothing else.

Fixing this requires two things working together: cancellation plumbing that threads a signal from the outer deadline all the way down to every blocking call in the stack, and structured concurrency that makes it impossible to start a task without also owning its lifetime.

---

## What's actually happening

### You almost never safely kill a running task

The instinct when you want to stop something is to kill it. Pull the thread. Send SIGKILL. Call `Thread.stop()`. This instinct is almost always wrong, and the few languages that ever supported it have long since deprecated it.

Here is why. A running task is not just computing — it is holding things. It holds locks (a mutex it acquired to protect shared state). It holds file descriptors (a file it opened, an HTTP connection it checked out of a pool). It holds invariants (halfway through a data-structure update where the structure is temporarily inconsistent). When you yank the thread from underneath it, all of those things stay in whatever state they were in at the moment of death. The lock is never released, so every other task waiting for it now deadlocks. The file descriptor leaks. The data structure is permanently corrupt.

Killing a task is not "stopping it" — it is snapshotting it mid-flight at an arbitrary instruction and abandoning the snapshot. The only safe moment to stop a task is a moment the task itself has chosen: a point where its invariants are intact, its locks are not held, and it has decided it is safe to unwind.

This is why cancellation must be cooperative.

### Cooperative cancellation: raising a signal at safe points

Cooperative cancellation means the canceller raises a signal — sets a flag, closes a channel, calls `.cancel()` on a context object — and the work checks that signal at well-chosen points and voluntarily unwinds. The work is in control of when it stops. The canceller is only in control of when it asks.

The "well-chosen points" are important. You do not want a task checking the cancel flag every single instruction — that is overhead and noise. You want it checking at the natural seams of its work: at the top of a loop iteration, before making a downstream call, immediately after returning from a blocking I/O operation. The rule of thumb is: check before you start any operation that could block or that produces externally visible effects, and check after you return from anything that could have taken a while.

When the cancel flag is set and the task checks it, the task does not just drop dead. It unwinds cleanly: it releases its locks, closes its file handles, rolls back any partial state it was building, and returns an error (or throws a cancellation exception, or returns a special sentinel value — the mechanism varies by language) that propagates back up the call stack. Cleanup happens through whatever mechanism the language provides: `defer` statements in Go, `finally` blocks in Java and Python, RAII destructors in Rust, `using`/`with` statements. The key is that cleanup runs.

### A timeout is only as honest as the cancellation plumbing beneath it

This is the most common confusion about timeouts and it is worth stating as bluntly as possible: **setting a timeout does not free the resource. It only frees the caller.**

When you say "this operation must complete in 500 milliseconds," you are making a promise to your caller: you will return within 500ms no matter what. You can keep that promise by returning an error after 500ms — that part is easy. What is hard is ensuring that every downstream operation you initiated also stops within 500ms, so that you are not leaking connections, locks, or running goroutines into the background.

If your 500ms operation calls a database query, and that database query uses a driver that does not accept a cancellation signal, the driver will keep the connection busy until its own timeout (which might be minutes) or until the query completes. Your caller got a 500ms response. But your database connection pool is now one connection short, indefinitely. Do this enough times under load and the pool exhausts itself. You have a timeout that looks correct from the outside and is slowly hollowing out your system from the inside.

The fix is that every blocking call in the stack must be cancellation-aware. The database driver must accept your context and abandon the query when the context is cancelled. The HTTP client must abort the in-flight request. The sleep or wait must wake up early when cancelled. Timeouts only work when cancellation is plumbed all the way down.

### The cancellation token / context pattern

The standard solution is a cancellation-bearing object — Go calls it a `context`, other languages use terms like `CancellationToken` (C#), `AbortSignal` (browser JavaScript), or a custom struct — that you create at the top of an operation and pass explicitly as an argument through every function call down the entire call tree.

This object carries two things: a deadline (the absolute point in time after which the operation is considered expired) and a signal mechanism (a channel, a flag, an event) that any layer of the stack can check. When the deadline is exceeded, or when a higher layer calls `.cancel()` explicitly (because it received an error, or because it got a result from a parallel operation and no longer needs the others), the object transitions to a cancelled state. Any code that holds a reference to it can observe this transition.

Every function that does I/O, or that waits, or that calls other functions which do I/O or wait, should accept this object as a parameter and pass it through. The function should:

1. Check the context before starting expensive work.
2. Pass the context to any downstream call.
3. Check the context after returning from any blocking call (the call may have returned a result, but if the context is also cancelled, the result should be discarded and cancellation should propagate up).
4. Ensure cleanup on exit — whether the exit is normal, error, or cancellation.

The discipline of "thread a context through everything" is tedious but it is the only mechanism that makes timeouts honest.

### What must be cleaned up on partial cancellation

Fan-out operations — where you fire off multiple concurrent calls and wait for all or some of them — raise a specific cleanup question: what happens to the calls that were still in flight when the deadline hit?

```mermaid
sequenceDiagram
    participant H as Handler
    participant P as Profile service
    participant Pr as Preferences service
    participant A as Activity service
    H->>P: fetch profile, ctx with deadline
    H->>Pr: fetch preferences, ctx with deadline
    H->>A: fetch activity, ctx with deadline
    P-->>H: profile returned
    Pr-->>H: preferences returned
    Note over H: deadline fires, Activity has not replied yet
    H->>A: ctx cancelled
    A-->>H: cancellation error, connection released
```

*Two of three calls finished in time; the deadline cancels the third instead of abandoning it silently.*

Those in-flight calls need their contexts cancelled. If you fan out to three downstream services and the deadline fires before all three respond, the ones that have not yet returned need to receive a cancellation signal through their contexts. If you simply return to the caller without cancelling them, they continue to run in the background, consuming their connections and any locks they hold, until they finish or their own (possibly much longer) timeouts expire. This is the "lights stay on after everyone leaves" scenario.

Partial results already computed may need to be rolled back, discarded, or clearly marked as partial. If you were building a compound response and only two of three parts arrived before the deadline, you cannot silently return the two-part result as if it were complete. You either return the error and discard everything, or you explicitly document that the result is partial. Either choice is defensible; the dangerous choice is to not make it — to let partial state propagate as if it were authoritative.

Resources allocated before the deadline hit — database connections checked out, files opened, locks acquired — must be released. The cancellation unwind path is not "the code that runs when everything worked." It is a first-class path that must release every resource as carefully as the success path does.

### Structured concurrency: binding task lifetime to scope

All of the above — threaded contexts, cooperative cancellation, explicit cleanup — still leaves a subtle problem: it is very easy to accidentally spawn a task that nobody owns.

```
# fire and forget — nobody owns this
spawn(send_analytics_event(user_id, event))

# do the rest of the request...
return response
```

The `spawn` starts a background task. The parent function does not wait for it. If the analytics call is slow, or if it fails, the parent never knows. If the analytics call holds a resource and crashes without releasing it, the parent never knows. If the server shuts down while the analytics call is mid-flight, the analytics call gets yanked at an arbitrary instruction and the resource leaks. The task is an orphan: it exists in the system but no scope owns its lifetime.

Structured concurrency is the design principle — and increasingly a language-level construct — that says: **a task's lifetime must be bounded by the lexical scope in which it was spawned.** The parent scope cannot exit until all tasks it spawned have either completed or been cancelled. Tasks are not orphans; they are children, and the parent waits for them.

The concrete version looks like a scope object — Python's `asyncio.TaskGroup`, Java's `StructuredTaskScope`, or a nursery in Trio — that you open like a block, spawn tasks inside, and the block does not exit until all tasks inside are done:

```
async with TaskGroup() as tg:
    task_a = tg.create_task(call_service_a(ctx))
    task_b = tg.create_task(call_service_b(ctx))
    task_c = tg.create_task(call_service_c(ctx))
# here, all three are done (or all three are cancelled)
results = [task_a.result(), task_b.result(), task_c.result()]
```

When any task inside the group fails, the group cancels the other tasks and then raises the error to the parent. When the parent is cancelled (because its own context deadline fires), the group cancels all its children. Cancellation and errors flow predictably up the scope tree, just like exceptions flow up a call stack.

This answers the question "what is running right now?" definitively. You can look at any scope and know exactly which tasks are live inside it. There are no orphans. There is no background task graveyard of forgotten work.

### The spectrum from fire-and-forget to structured scope

It helps to see these as a spectrum rather than a binary:

**Fire-and-forget** is at one end. You spawn a task, return immediately, and never look at it again. The task has no owner, no deadline, no error path back to you. This is appropriate almost never in production systems, and "almost never" is generous. The places where it seems safe — logging, analytics, metrics — are exactly the places where resource leaks accumulate unnoticed, because the failures are silent.

**Tracked task with owner and deadline** is in the middle. You hold a handle to the task, you have a deadline context, and you can check the result or cancel it. But the relationship is manual — you, the programmer, are responsible for remembering to cancel it and wait for its result. You can still forget. You can still have error paths that bypass the wait.

**Structured scope** is at the far end. The language or framework enforces the invariant. You cannot exit the scope while tasks are running inside it. Cancellation propagates automatically. Error propagation is defined. There is nothing to forget because the mechanism does not give you a way to forget it.

The trajectory of concurrent programming is steadily toward the structured end of this spectrum.

---

## The workflow (copy this)

Use this sequence every time you build an operation that fans out to multiple concurrent calls under a deadline.

1. **Create the deadline context at the entry point.** Set the absolute deadline — not a relative "five seconds from now" inside a loop where "now" might already be late, but an absolute timestamp derived from when the request arrived. Attach it to a context object. This context is the authoritative clock for the entire operation.

2. **Pass the context as a first argument to every function that does I/O or waits.** Every function signature that touches the network, the filesystem, a database, a lock, or a sleep must accept the context. If a library call doesn't accept a context, treat it as a code smell and consider a wrapper or an alternative library.

3. **Spawn child tasks inside a structured scope.** Open a TaskGroup, nursery, or equivalent. Create all your fan-out tasks inside it. Do not spawn outside and then try to track them manually.

4. **Each child task must check the context before expensive operations and pass it downstream.** If the context is already cancelled when a child starts, the child should return immediately without doing work. If the context cancels while a child is blocked on a downstream call, that blocking call must wake up and return a cancellation error.

5. **When the deadline fires (or an error occurs), cancel the remaining tasks.** A structured scope does this automatically when one task errors or when the scope's own context is cancelled. Verify that your scope is connected to your deadline context — the scope's internal context should be derived from the outer deadline context.

6. **In each child task's cleanup path, release all resources.** Use `defer`, `finally`, `using`, or RAII — whatever the language offers. Explicitly close connections, release locks, and discard partial results. Do not silently swallow the cancellation error; let it propagate so the scope knows the task stopped.

7. **At the scope exit, collect results or propagate the error.** If the scope exited because the deadline expired, you have a deadline-exceeded error. Return it clearly to the caller. If partial results are useful, explicitly label them as partial.

8. **Verify that the deadline is in fact honest.** After building the operation, audit every blocking call inside it. Any call that does not accept your context and is not itself bounded by a shorter timeout is a hole in your cancellation plumbing. Either fix the call, wrap it, or document the leak explicitly.

---

## Produce the artifact

The handle for this lesson: pseudocode for a fan-out-with-deadline operation calling three slow downstream services, showing context propagation, structured scope, and per-downstream cleanup.

```
// Entry point — e.g., an HTTP handler
function handle_request(request):
    // Step 1: create deadline context from request arrival time
    ctx = new_context_with_deadline(request.received_at + 500ms)

    try:
        result = fan_out_with_deadline(ctx, request.user_id)
        return HTTP_200(result)
    catch DeadlineExceeded:
        return HTTP_504("upstream timeout")
    catch PartialFailure as e:
        return HTTP_502("upstream error: " + e.message)


function fan_out_with_deadline(ctx, user_id):
    // Step 3: open a structured scope — all tasks born here, all die here
    with TaskGroup(ctx) as tg:
        task_profile  = tg.spawn(fetch_profile(ctx, user_id))
        task_prefs    = tg.spawn(fetch_preferences(ctx, user_id))
        task_activity = tg.spawn(fetch_recent_activity(ctx, user_id))
    // scope exit blocks until all three complete or all three are cancelled
    // if ctx deadline fires, TaskGroup cancels all three and raises DeadlineExceeded
    // if any task raises, TaskGroup cancels the other two and re-raises

    return combine(task_profile.result,
                   task_prefs.result,
                   task_activity.result)


function fetch_profile(ctx, user_id):
    // Step 2 + 4: check context before doing anything; pass ctx downstream
    ctx.check_cancelled()              // fast exit if already cancelled

    conn = db_pool.acquire(ctx)        // acquire honours ctx deadline
    defer conn.release()               // Step 6: cleanup runs no matter what

    // blocking call — driver must honour ctx cancellation
    row = conn.query_one(ctx,
        "SELECT * FROM profiles WHERE user_id = ?", user_id)

    ctx.check_cancelled()              // check again after blocking call returns
    return parse_profile(row)


function fetch_preferences(ctx, user_id):
    ctx.check_cancelled()

    resp = http_client.get(ctx,
        "https://prefs-service/user/" + user_id)  // http_client honours ctx
    defer resp.body.close()            // Step 6: close body even on cancellation

    ctx.check_cancelled()
    return parse_prefs(resp.body)


function fetch_recent_activity(ctx, user_id):
    ctx.check_cancelled()

    stream = cache_client.scan(ctx, "activity:" + user_id)
    defer stream.close()               // Step 6: close stream

    events = []
    for event in stream:
        ctx.check_cancelled()          // check at each loop iteration
        events.append(parse_event(event))

    return events


// ---- What each downstream must do to actually stop ----
//
// fetch_profile:   the db driver must abort the in-flight SQL query and return
//                  a cancellation error when ctx is cancelled; the defer releases
//                  the connection back to the pool so it is not stranded.
//
// fetch_preferences: the http client must close the TCP connection and stop
//                    reading; the defer closes the response body so the
//                    connection returns to the pool.
//
// fetch_recent_activity: the cache client's scan iterator must stop yielding
//                        and return when ctx is cancelled; the loop's per-
//                        iteration ctx.check_cancelled() catches cancellation
//                        even if the iterator is slow to notice; the defer
//                        closes the stream cursor.
//
// ---- What structured concurrency buys over three fire-and-forget tasks ----
//
// With fire-and-forget spawns, the caller returns as soon as *it* is done and
// the three tasks run as unowned orphans — if the deadline fires, nobody cancels
// them, their connections stay open, their errors vanish, and the system leaks
// resources silently; with a structured scope, the caller cannot return until all
// three tasks have finished or been cancelled, cancellation is automatic when the
// deadline fires, errors propagate back to the caller, and there are no orphans.
```

---

## Pitfalls

**Pitfall 1: "Kill the thread to cancel it"**
The tell: you see `thread.stop()`, `pthread_cancel` with no cleanup handlers, or a process being `SIGKILL`-ed as a cancellation strategy inside application code. You also see occasional deadlocks, corrupted state, or connection pool exhaustion that correlates with high cancellation rates but is hard to reproduce.
Fix: there is no safe way to forcibly kill a thread at an arbitrary point. Replace kill-based cancellation with a cooperative cancel flag or context, ensure every blocking call in the thread checks it, and audit that cleanup (lock releases, file closes) happens through `defer`/`finally`/RAII on the cancellation path.

**Pitfall 2: "Setting a timeout freed the resource"**
The tell: you add a 500ms timeout and the request latency tail improves, but connection pool exhaustion or lock contention still spikes under load at the same rate. When you add metrics on downstream calls, you see calls running well past 500ms even after the caller has received a timeout error.
Fix: audit every blocking library call in the operation's call tree. If the library doesn't accept a context or cancellation token, it is not cancellation-aware. Wrap it with a goroutine + select (Go), run it in a thread with an explicit interrupt, or replace it with a library that is context-aware. An honest timeout requires honest plumbing all the way down.

**Pitfall 3: "Fire-and-forget is fine for logging and analytics"**
The tell: you have `spawn(log_event(...))` calls that never surface errors, and over time you notice connection pool growth that doesn't correlate with request volume, memory that never quite returns to baseline, or sporadic failures in unrelated services that share the same connection pool.
Fix: logging and analytics feel trivial but they are I/O. They use connections. They can block. They can fail. They can accumulate. At minimum, give them a context with a short deadline (shorter than the outer request's deadline). Better, use a bounded background queue with a dedicated worker pool and apply backpressure — drop events if the queue is full rather than unboundedly spawning tasks.

**Pitfall 4: "Cancellation is a rare edge case — I'll add it later"**
The tell: the codebase has timeout values set at the entry point but no context threading below the first layer of function calls. Under normal load everything looks fine. Under high load or during downstream slowdowns, requests queue up, threads exhaust, and the system tips over rather than degrading gracefully.
Fix: cancellation plumbing is not an optimization — it is a correctness property of any system that interacts with external services. It is significantly harder to retrofit than to build in from the start, because it requires changing every function signature in the call chain. Write context-threading into the architecture before the first downstream call, not after the first production incident.

**Pitfall 5: "The timeout at the top of the call is enough; inner calls inherit it"**
The tell: you set a 2-second deadline on the outer operation and assume that because the outer context will cancel at 2 seconds, the inner calls will also stop. But one of the inner calls uses a library that copies the connection configuration at startup and uses its own internal timeout unconnected to any context you pass in.
Fix: "inheritance" only works if every layer in the stack actively participates — checks the context, passes it downstream, and makes blocking calls through APIs that honour it. Context does not propagate by magic; it propagates because every function in the chain explicitly passes it. Add a test that artificially delays a downstream stub and verifies that the overall operation completes within 110% of the stated deadline, not 500% of it.

**Pitfall 6: "I cancelled the parent scope, so all children stopped"**
The tell: you see that your TaskGroup or nursery has been cancelled, but a downstream service shows continued query load for 10-20 seconds afterward. One of the child tasks calls an internal service via a client library that does not support cancellation, and wraps it in a goroutine to make it "look" non-blocking.
Fix: wrapping a non-cancellable call in a goroutine hides it from the structured scope but does not make it cancellable. The goroutine runs to completion regardless. You can stop waiting for it from the outside, but you cannot stop it. Either replace the underlying library, add a hard OS-level timeout at the network socket level, or accept that this specific call is a known cancellation hole and document its maximum duration so you can bound its worst-case resource hold.

---

## Terms used

- **Cancellation** — the act of signalling that an in-progress operation should stop before it reaches its natural completion, because the result is no longer needed or a deadline has passed.

- **Cooperative cancellation** — a cancellation model in which the work itself is responsible for checking for a cancel signal and stopping voluntarily at a safe point; the alternative to forcible thread killing, which is almost never safe.

- **Cancellation token** — a lightweight object passed through a call tree that carries a cancellation signal; any layer that holds the token can check whether cancellation has been requested and respond accordingly.

- **Context (cancellation)** — a language-specific container (Go's `context.Context`, .NET's `CancellationToken`, browser JavaScript's `AbortSignal`) that threads a deadline, a cancel signal, and optionally request-scoped values through the call tree; every I/O function should accept one.

- **Deadline** — an absolute point in time (not a relative duration) by which an operation must complete; when the deadline passes, the context is automatically cancelled.

- **Timeout** — the duration from operation start to deadline; colloquially used interchangeably with deadline, but a timeout only meaningfully constrains elapsed time if cancellation is plumbed through the entire call stack.

- **Structured concurrency** — a concurrency discipline in which every spawned task is a child of a lexical scope and the scope cannot exit until all children have completed or been cancelled; prevents orphaned tasks and makes task lifetime legible.

- **Scope / nursery** — the concrete structured-concurrency construct: a block or object inside which tasks are spawned; the block's exit point waits for all tasks and handles cancellation and error propagation automatically.

- **Orphaned task** — a task that has been spawned but whose lifetime is not tracked by any owning scope; the task runs without supervision, its errors are lost, and its resources may never be freed.

- **Fire-and-forget** — spawning a task with no intent to observe its result or ensure its completion; the least-structured extreme of the task-lifetime spectrum; nearly always wrong for production I/O work.

- **Fan-out** — the pattern of dispatching multiple concurrent operations simultaneously (often to different downstream services) and collecting their results; amplifies both the benefit of parallelism and the cost of cancellation failures if plumbing is incomplete.

- **Propagation** — the act of passing a cancellation signal or error from the layer that receives it down (or up) to every related concurrent operation, so that nothing keeps running uselessly after the triggering event.

- **Cleanup / unwind** — the set of operations a task performs when it exits, whether through success, error, or cancellation: releasing locks, closing file handles, returning connections to pools, rolling back partial state; structured concurrency guarantees this path runs before the scope exits.

- **Task** — a unit of concurrent work with its own execution context (a goroutine, a coroutine, an async task, a thread-pool future); in structured concurrency, always owned by a scope.

- **Blocking** — a call that suspends the caller until the operation completes (or times out or is cancelled); a non-cancellable blocking call is a hole in cancellation plumbing.

- **Invariant** — a property that must be true about data or system state at defined points in the program; forcible thread termination can leave invariants broken mid-update.

---

## Going deeper

**Read:**
If you are using Go, read the standard library's `context` package documentation carefully — not just the API, but the design notes on why context is threaded explicitly rather than stored in goroutine-local storage. The reasoning illuminates the entire cooperative-cancellation design space.
For Python async, explore Trio's documentation on nurseries and the structured-concurrency rationale written by its author — the "notes on structured concurrency" essay is a deep treatment of why fire-and-forget is fundamentally incompatible with reliable error handling.
For JVM users, look at Java 21's `StructuredTaskScope` (in the preview API as of recent releases) and the Project Loom documentation that motivated it.

**Practice:**
Take an existing fan-out operation in a codebase you work on. Trace every blocking call from the entry point to the deepest library call. For each blocking call, answer: does it accept a context or cancellation token? Does the library actually honour it (verify in the library's source, not just its documentation)? Write down every call that does not honour cancellation — you have now produced an honest map of your timeout's actual coverage.

Then write a test that stubs all three downstream services to sleep for longer than the stated deadline, triggers the operation, and asserts that the operation returns within 10% of the deadline. This test will fail if your cancellation plumbing has any holes, because at least one stub will keep sleeping and block the scope exit.

**Bridge to Rung 10:**
This lesson is about making individual operations correct in isolation: plumbing a context through, bounding a scope, cleaning up on cancellation. Rung 10 asks a larger question: given a whole system with I/O-bound work, CPU-bound work, shared state, message-passing components, and deadlines at multiple layers of the call hierarchy, how do you compose all of these into one coherent concurrency strategy? The discipline you have built here — classify work, own its lifetime, make its cancellation honest — is the foundation on which the full architecture rests. Rung 10 is where you zoom out and make those decisions explicitly, at the system level, before you write the first function signature.
