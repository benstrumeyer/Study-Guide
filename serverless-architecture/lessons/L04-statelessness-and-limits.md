# Statelessness, Duration, Memory, and Disk
> Nothing in memory or on local disk survives to the next call, and duration, memory-coupled CPU, and scratch disk are capped — so design every handler as if the machine dies on return.

**Tier:** 4/10 - Statelessness by Force | **Lesson handle:** `statelessness-and-limits`

## Intuition

Picture a hotel room that gets wiped back to factory-default the moment you check out — bed remade, minibar restocked, your notes on the desk shredded. You can leave things in the room *during* your stay and reuse them freely. But the instant you walk out the door, assume the next guest (who might be you, five seconds later, or might never come) gets a room with none of your fingerprints on it. If you wrote something down on hotel stationery and *need* it tomorrow, you'd better have mailed it somewhere durable before checkout, not left it on the nightstand.

That's a Lambda invocation. The room is the execution environment. Checkout is "your handler returned a response." The nightstand is process memory and `/tmp`. And "mailed it somewhere durable" is a database, an object store, or a queue — anything outside the function's own walls.

This lesson is about the four hard edges of that room: it forgets everything (statelessness), you're evicted after a fixed number of minutes (duration limit), the room's engine power is tied to its square footage (memory-coupled CPU), and the nightstand drawer only holds so much (scratch disk cap). Lesson 3 explained why the room sometimes has to be built from scratch (cold starts). This lesson is about what you're allowed to do — and not do — while you're standing in it.

## What's actually happening

### Statelessness is a policy, not just an accident of scale

It would be technically possible for a FaaS provider to guarantee your next invocation lands on the exact same environment as your last one. They don't guarantee it, on purpose. Per AWS Lambda's documentation, Lambda **may** reuse an execution environment for a subsequent invocation of the same function, but this is an optimization detail, not a contract — a function's code should not assume any state is preserved between invocations, and the platform explicitly reserves the right to spin up a new environment for any invocation, at any time, for any reason (scaling out, an unhealthy instance, an idle timeout, a deployment).

That "may reuse, but never assume" clause is the load-bearing sentence of this entire lesson. It means two things at once:

1. **You will observe reuse.** If you write to a global variable, a module-level cache, or `/tmp`, and then invoke your function twice in quick succession, you will often see that data survive. This is real — it's the same mechanism Lesson 3 covered for warm starts, and it's the reason you initialize expensive clients once at module scope.
2. **You cannot design around it.** The moment your correctness depends on that survival — a counter that must be exact, a lock that must be held, a session that must persist — you have a bug that will surface unpredictably in production, exactly when the platform decides to scale you out, recycle an unhealthy environment, or simply let you go idle.

The mental model: *anything you leave in memory or on local disk is a cache, never a source of truth.* A cache can be empty on any given call and your code must be correct either way. If you can't tolerate "this value might not be here," it doesn't belong in module-level memory — it belongs in a data store designed for exactly this access pattern (Lesson 6 covers that store).

### The corollary: idempotency and re-invocation

Statelessness compounds with something else FaaS platforms do: at-least-once delivery for asynchronous invocations, and retries on error. Because there's no persistent in-memory state to say "I already processed message #482," your handler can be invoked more than once for what the caller thinks of as a single logical event — a queue message redelivered after a visibility timeout, a retry after a transient failure that actually succeeded before failing to acknowledge. If your handler's side effect isn't idempotent (safe to run twice), forced statelessness plus retries can quietly double-charge a customer or double-send an email. The fix isn't in this lesson's scope mechanically (it's a data-modeling concern — dedupe keys, conditional writes) but the *reason* it's a live risk is exactly the topic here: no environment remembers what it already did.

### Duration: the clock that always wins

Every FaaS invocation has a configured maximum execution duration, and when the clock runs out, the platform terminates the invocation — mid-network-call, mid-loop, wherever it happens to be — and returns a timeout error to the caller. There is no graceful shutdown hook that reliably gets meaningful wall-clock time to finish work after that timer fires. Per AWS Lambda's documentation, functions have a configurable timeout with a hard ceiling that's high relative to a typical HTTP request-response cycle but is nowhere near "run forever" — Lambda is explicitly documented as intended for jobs that complete within that bounded window, not for long-running background processes or daemons.

The design consequence: any workload with unpredictable or open-ended duration — training a model, transcoding a large video, waiting on a slow human-in-the-loop step — doesn't fit *directly* inside one invocation. You either chunk it into pieces that each fit under the ceiling and hand off between them (this is exactly what Lesson 7's orchestration layer is for — a state machine can wait, checkpoint, and resume across many bounded invocations), or you conclude the workload doesn't belong in FaaS at all (Lesson 10 will give you that decision framework). The timeout isn't a performance target to shave — it's a wall you're not allowed to lean against.

### Memory and CPU: one knob, not two

In most container or VM environments, you provision CPU and memory as separate dials. FaaS platforms often collapse them into one. Per AWS Lambda's documentation, you configure a single memory setting for a function, and CPU power (along with other proportional resources) scales up as you increase memory — you cannot buy more CPU without also buying more memory, and vice versa.

This has a non-obvious practical effect: a CPU-bound function (heavy JSON parsing, image resizing, compression) that looks "memory light" by its actual data footprint can still benefit from raising the memory setting, because you're really buying CPU cycles, and the wall-clock duration of the invocation can drop enough that the *total* cost (which is memory × duration, per Lesson 8) goes down even though the per-millisecond rate went up. This is the single most common serverless cost-tuning move, and it only makes sense once you internalize that memory and CPU aren't independent dials here — bumping memory is sometimes the correct fix for "this function is slow," not just "this function runs out of RAM."

### Disk: scratch space, not storage

The local filesystem available to a function (commonly exposed as a writable temp directory) is real, but it's scratch space with two properties that matter: it's capped at a fairly small size, and per AWS Lambda's documentation, it isn't guaranteed to persist beyond the current invocation's environment lifecycle — it's part of the same "may survive a warm reuse, may vanish" bucket as in-memory global state. Some platforms offer an *optional* attachable, larger, more persistent filesystem as a separate add-on precisely because the default scratch disk doesn't fill that role. Using local disk as a download-then-process buffer within a single invocation is fine and common (e.g., stream a file in, transform it, stream it out). Using local disk as a handoff mechanism *between* invocations, or as a place to accumulate data across calls, is the same category of mistake as relying on in-memory state — it will work in dev, on a warm environment, and then silently fail the first time the platform hands you a fresh one.

### The unifying design rule

All four constraints point at the same practice: **treat every invocation as a fresh process that must reconstruct everything it needs from durable inputs, do its bounded-time work, emit its output to a durable destination, and expect to be discarded.** Nothing about the environment between "handler starts" and "handler returns" is a promise. This is genuinely a mental shift from long-running-server thinking, where a background thread, an in-memory cache warmed over days, or an open connection held for the process lifetime are all normal tools — in FaaS, all three of those instincts are latent bugs.

```mermaid
flowchart TD
    A["Invocation starts:\nnew or reused environment"] --> B["Handler runs:\nread durable state in"]
    B --> C{"Work fits in\ntime/memory/disk\nbudget?"}
    C -->|No| D["Redesign: chunk work,\nhand off via queue/state\nmachine (Lesson 7),\nor don't use FaaS (Lesson 10)"]
    C -->|Yes| E["Handler computes,\nmay use RAM + /tmp\nas scratch only"]
    E --> F["Handler writes result\nto durable store\n(Lesson 6)"]
    F --> G["Handler returns"]
    G --> H["Environment MAY be frozen\nand reused, MAY be destroyed —\nnever assume either"]
    H -.next invocation may hit a fresh box.-> A
```
**Every invocation must read its state in and write its result out — nothing in between is guaranteed to still be there next time.**

> **Common misconception:** "My function reused its warm environment ten times in a row in testing, so caching a value in a global variable is safe in production." Reuse is an observed optimization, not a guarantee — the same AWS Lambda documentation that describes environment reuse is explicit that code must not depend on it. Scale-out events, unhealthy environment recycling, deployments, and idle timeouts all force fresh environments, and you don't control when.

## The workflow (copy this)

A repeatable checklist for writing any handler under these constraints:

1. **Classify every piece of state your handler touches.** For each variable, cache, file, or connection: is it (a) safe to lose between calls (pure cache/optimization) or (b) something correctness depends on? Anything in bucket (b) must live in a durable store, not in memory or `/tmp`.
2. **Bound the work to fit inside the timeout with margin.** If a task's duration is unpredictable or can exceed the ceiling, don't try to squeeze it in — split it into steps small enough to each finish comfortably, and hand off progress between them via a queue or state machine (Lesson 7).
3. **Size memory for CPU, not just for data.** If the function is slow and CPU-bound, try raising the memory setting before you try to optimize the code — you may be buying proportional CPU that fixes the bottleneck directly.
4. **Use `/tmp` (or equivalent) only as a same-invocation scratch buffer.** Download → process → upload, all within one handler execution. Never write something in one invocation expecting to read it in a later one.
5. **Make side effects idempotent.** Because retries and at-least-once delivery exist precisely because there's no durable in-process state to dedupe with, assume your handler can run twice for the same logical event and design the write (conditional put, dedupe key, upsert) so a repeat is harmless.
6. **Design for total environment loss on every call.** Before shipping, ask: "if this handler got a brand-new, empty environment right now, would it still produce a correct result?" If the honest answer is no, something in bucket (b) above hasn't been externalized yet.

## Produce the artifact

Take a handler you've written (or sketch a real one — e.g., "resize an uploaded image and record that it was processed") and produce a short state-and-limits audit:

- **State inventory**: list every variable/file/connection the handler touches outside its own call stack. Mark each as *cache-safe* or *correctness-critical*. Move anything correctness-critical to a durable store on paper.
- **Duration budget**: estimate the handler's worst-case runtime (not average). If it can exceed the platform's ceiling under any realistic input (large file, slow downstream API, cold start added on top), write down the chunking or hand-off strategy you'd use instead of hoping it stays fast.
- **Memory/CPU note**: state whether the workload is CPU-bound, memory-bound, or I/O-bound, and what that implies for the memory setting.
- **Disk note**: confirm nothing is written to local disk with the expectation of surviving to a different invocation.

This four-line audit is the artifact — it's the exact set of questions a senior reviewer asks about any Lambda-shaped function before approving it.

## Pitfalls

- **Treating a warm start's surviving cache as guaranteed.** It's an optimization you get to benefit from, not a contract you get to depend on — see the misconception box above.
- **Storing a mutex, lock, or "in-progress" flag in memory.** Under concurrent invocations (Lesson 5) there are multiple environments running simultaneously anyway, so an in-memory lock never protected you against concurrent execution in the first place — it only ever worked by accident on a single warm environment.
- **Writing large intermediate files to `/tmp` without checking the size cap.** Failing partway through a big download because scratch disk filled up is a duration-limit-shaped failure with a disk-limit cause — check both.
- **Assuming a timeout means "my code is slow" rather than "my workload doesn't fit this shape."** Repeatedly raising the timeout config to the ceiling is a smell that the task should be chunked or moved out of FaaS (Lesson 10), not tuned harder.
- **Ignoring idempotency because "it worked in my manual test."** Manual tests rarely trigger the retry/redelivery paths that make non-idempotent side effects visible; they show up under real traffic and real transient failures.
- **Reflexively raising memory without checking if the bottleneck is actually CPU.** If the handler is I/O-bound (waiting on a network call), more memory buys idle CPU you're not using — profile before tuning.

## Terms used

- **Execution environment** — the sandboxed runtime instance (process + filesystem) that runs your handler; may be reused across invocations or destroyed, per Lesson 3.
- **Cold start / warm start** — see Lesson 3; relevant here because *what* a warm start preserves (globals, `/tmp` contents) is exactly what this lesson says never to depend on.
- **Scratch disk / `/tmp`** — the small, non-durable local filesystem available to a function during an invocation.
- **At-least-once delivery** — a delivery guarantee (common for async/queue-triggered invocations, Lesson 2) meaning an event may be delivered — and a handler invoked — more than once for the same logical event.
- **Idempotency** — a side effect that produces the same end state whether performed once or multiple times for the same input; the mitigation for at-least-once delivery combined with forced statelessness.
- **Memory-coupled CPU** — a pricing/provisioning model where CPU allocation scales automatically with the configured memory setting, rather than being set independently.
- **Timeout / duration limit** — the maximum wall-clock time a single invocation is allowed to run before the platform forcibly terminates it.

## Going deeper

- AWS Lambda's documentation on the execution environment lifecycle and its explicit "do not assume state persists" guidance is the primary source for the statelessness claims in this lesson — read it alongside Lesson 3's cold-start material, since they describe the same lifecycle from two angles.
- AWS Lambda's documentation on configuring function memory explains the memory-to-CPU coupling in detail, including how proportional resources scale — useful reading before doing the memory-tuning pass described in this lesson's workflow.
- AWS Lambda's documentation on the `/tmp` ephemeral storage feature covers its default size, its configurable range, and explicitly states its contents are not guaranteed to persist across invocations.
- For idempotency patterns specifically (conditional writes, dedupe tables), that's a data-modeling topic best explored once you've read Lesson 6 on serverless data stores — the same store that solves the connection-limit problem is usually where you'd implement a dedupe key.

## Check yourself

1. Your function caches a parsed config file in a module-level variable so it doesn't re-parse on every call. Is this safe? Under what condition does it stop being safe?
2. A handler processes a queue message by incrementing a counter in a database, but does the increment as "read current value, add one, write it back" rather than an atomic operation. What two facts from this lesson combine to make this risky?
3. Why can raising a function's memory setting sometimes make a CPU-bound function both faster *and* cheaper, even though the per-millisecond rate goes up?
4. A handler downloads a 2GB file to `/tmp`, processes it, and uploads the result — all within one invocation. Is this a violation of the statelessness principle? Why or why not?
5. Your function occasionally times out on a small fraction of unusually large inputs. What are the two structurally different responses available to you, and how do you decide between them?

<details>
<summary>Answers</summary>

1. Safe as a performance optimization — it's a cache, and re-parsing on a cold or newly-provisioned environment is harmless, just slightly slower. It stops being safe the moment correctness depends on it being there (e.g., if the config can change between invocations and staleness would produce a wrong result) — then it needs a durable check, not just a memory cache.
2. (a) Statelessness plus concurrent execution means multiple environments can run this read-modify-write sequence at the same time with no shared lock preventing interleaving, and (b) at-least-once delivery / retries mean the same message can trigger the sequence more than once — together these produce classic lost-update and double-count bugs. The fix is an atomic increment or a conditional/idempotent write, not more careful in-memory bookkeeping.
3. Because memory and CPU are coupled — raising memory buys proportional CPU, which can shrink wall-clock duration substantially. Total cost is (roughly) memory × duration, so a large enough duration drop at a higher per-ms rate can still net a lower total cost, while also finishing faster.
4. No — that's exactly the sanctioned use of scratch disk: download, process, upload, all inside a single invocation's lifecycle. It becomes a violation only if a later, separate invocation is expected to find that file still there.
5. Either (a) chunk the work so each piece reliably fits under the timeout with margin, handing off progress via a queue or state machine, or (b) conclude this workload's duration profile doesn't fit FaaS at all and move it to a longer-running compute option. Decide based on whether the large-input case is a bounded, splittable amount of work (chunk it) or an open-ended/unpredictable one (move it out).

</details>

## TL;DR

An execution environment may be reused, but never assume it will be — anything in memory or on local scratch disk is a cache, not a source of truth, and correctness-critical state belongs in a durable store outside the function. Duration is hard-capped, so open-ended work must be chunked and handed off rather than squeezed in. Memory and CPU are one coupled knob, not two, so raising memory is a legitimate fix for CPU-bound slowness. Local disk is scratch space for use *within* one invocation only. And because retries and at-least-once delivery exist precisely because nothing durable tracks "did I already do this," every side effect should be written to survive being run twice.
