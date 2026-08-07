# Serverless Architecture: Debugging at Staff Level

> Debugging a system you can't attach to and can't re-run — where the failing invocation is already dead, the environment is a clone you'll never see again, and half your bugs only exist under a concurrency the platform reached and your laptop can't. The skill is reading exhaust and cutting the search space, not stepping through code.

Everything about serverless debugging bends around one fact: **you cannot reproduce the moment of failure.** There is no process to attach to, the environment that ran the bad invocation was reaped seconds later, and the next invocation is a different clone with a different memory state. So the classic debugging loop — reproduce, instrument, step, fix — mostly doesn't apply. What replaces it is *reconstruction from evidence you had the foresight to capture* (see [tools](./tools.md)) and *aggressive bisection of a search space* that spans functions, event sources, IAM, concurrency limits, and downstream state.

This playbook assumes the concepts ladder — cold starts, statelessness, concurrency, throttling, the connection problem, orchestration ([the route up](./concepts.md)). The failure modes below are the ones *specific to this execution model*, not generic backend bugs.

## How this layer fails

The characteristic failures here don't look like exceptions in your code. They look like the platform doing exactly what it was built to do, colliding with an assumption you didn't know you were making.

- **Cold-start-tail failures.** Everything works, p50 is great, and yet a slice of requests time out, error, or blow their latency budget — because those specific invocations paid the init tax on a fresh environment. The bug is real but only visible in the tail, and only under traffic patterns that force fresh environments (bursts, low steady traffic that lets environments get reaped, deploys that discard the whole warm fleet).

- **Statelessness violations.** Code that quietly assumed something survives between invocations — an in-memory cache, a counter, a file on the scratch disk, a "finish this after we return" background task. It works in dev (warm, single environment, low concurrency) and corrupts or loses data in prod (cold clones, high concurrency, frozen-on-return). This is Rung 4's forced statelessness biting the people who didn't believe it.

- **Concurrency-limit and throttling failures.** Requests rejected or lagged not because the code is slow but because the function hit a concurrency ceiling — its own, or the shared account pool a noisy neighbor is eating. The function looks perfectly healthy; the platform is refusing to run it.

- **The connection-exhaustion failure.** A high-fan-out function in front of a relational database. Under load, hundreds of concurrent environments each grab a connection, the pool is exhausted, and you get connection errors and cascading timeouts — from a database that is barely using its CPU (Rung 6). The database isn't overloaded; it's *out of connection slots*.

- **Retry and idempotency failures.** Async and poll-based sources retry on failure by design. A handler that isn't idempotent double-charges, double-sends, or double-writes. Worse: a *partial* success (wrote the row, failed before acking) triggers a retry that re-does the whole thing. This couples tightly to [event-driven-architecture](../event-driven-architecture/_index.md).

- **Permission failures that only exist in the cloud.** The handler is correct; the IAM role is missing a permission, so the call to the data store or the next function fails with an access error that *never appears locally* because the emulator doesn't enforce IAM.

- **Poison-message / batch-failure loops.** A poll-based source (queue or stream) hands the function a batch; one bad record makes the whole batch fail; the source redelivers the whole batch; the bad record fails it again — an infinite loop that also blocks every good record behind it, especially on an ordered stream.

- **Silent event loss.** An async invocation exhausts its retries and, with no dead-letter destination configured, the event simply evaporates. No error you'll see, no log — just data that should exist and doesn't.

## The triage sequence — the first fifteen minutes

Order matters because each step tells you *which tool to reach for next* and rules out a whole class of cause. Resist the urge to open logs first; logs are a scalpel and you don't yet know where to cut.

1. **Metrics dashboard, for shape and blast radius.** *Why first:* it's pre-aggregated and instant, and it answers the questions that redirect everything else — one function or the whole fleet? A step change (points at a deploy or a config flip) or a ramp (points at load or a leaking dependency)? Are errors correlated with a *throttle* spike (a limit story) or a *duration* climb (a downstream-slowness story)? Thirty seconds here saves you from reading the logs of the wrong function.

2. **Correlate against the deploy timeline.** *Why second:* the single most common cause of "it broke at 2:14" is "something shipped at 2:13." Before any deep diagnosis, line the error onset up against deploys, config changes, and feature-flag flips. If it correlates, your fastest path is very likely rollback (see the last section), not root-cause.

3. **Throttle and concurrency view.** *Why third:* throttling is the failure that leaves *no application logs* — the rejected invocations never ran — so if you skip this you'll waste the incident hunting a bug in code that executed fine. Check whether this function hit its ceiling, and whether a neighbor is eating the shared pool.

4. **Now, and only now, the logs — filtered by correlation ID or by the cold-start marker.** *Why here:* by this point you know the function and the failure class, so you open logs with a *query*, not a scroll. Are the failing invocations disproportionately cold-started? Do they share a downstream error (connection refused → Rung 6; access denied → IAM; timeout → dependency)?

5. **Trace one failing request end to end.** *Why last in triage:* the trace waterfall localizes *where* on the critical path the time or the failure lives — your code, the network, the data store, or a waiting hop — which is the handoff into real diagnosis.

The through-line: **aggregate-to-specific.** Metrics and the deploy timeline localize; throttle view rules out the invisible failure class; logs and traces diagnose the specific one.

## Localizing the fault — cutting the search space

The search space here is unusually wide — it spans code, config, IAM, event sources, concurrency, and downstream state — so bisection strategy is everything.

- **Bisect by warm vs. cold.** Your logs mark which invocations paid the init cost. Split the failures on that line. If failures cluster on cold starts, the bug lives in init-phase code or is a pure latency/timeout-on-init story — a completely different investigation than a bug that hits warm and cold alike. This one cut often halves the problem instantly.

- **Bisect by concurrency level.** Does the failure appear only above some concurrency? Then you're looking at a *scaling-shaped* bug — connection exhaustion, a shared-limit collision, or a race between clones — not a logic bug, because logic bugs don't wait for a concurrency threshold. Reproduce by driving load up, not by re-running one invocation.

- **Bisect the invocation graph by trace.** In a multi-function flow, the trace tells you which hop the request died at or lost time in. Cutting a six-function chain down to "it's the third hop, at the data-store segment" is the difference between an afternoon and ten minutes.

- **Bisect sync vs. async boundary.** If the request is fine up to a queue or event hop and then vanishes or misbehaves, the fault is in the async delivery — retries, batching, a missing dead-letter target, a permission on the consumer — not in the producer. The boundary itself is the prime suspect.

- **Bisect code vs. config vs. permission by moving environments.** If it fails in prod but passes in a mirrored dev account, the delta is almost never the code (same artifact) — it's the config, the IAM role, or the event wiring. Diff the templates. This is why a deployed staging account that mirrors prod's wiring is worth more than any amount of local testing.

- **Bisect "my code vs. the platform" with the report line.** The platform's own per-invocation report (duration, billed duration, memory used, timeout/OOM markers) tells you whether the environment was *killed* (timeout, out of memory) versus your code *throwing*. A killed environment often leaves no `catch` log — the report line is the only witness.

## The hard bugs

These are the ones that eat days. Each has a signature and a way a staff engineer corners it.

- **The cold-start heisenbug.** Fails intermittently, never in dev, worse right after a deploy (fresh fleet) and during low-traffic troughs (environments got reaped). Attaching a debugger changes the timing and it "goes away." *Cornering it:* stop trying to reproduce a single failure and instead **quantify** — segment your latency/error metrics by the cold-start marker until the tail is unambiguously the init path. Then attack init cost (smaller package, lazier init, lighter runtime) or buy it away with pre-warmed/provisioned concurrency, trading cost for the tail (Rung 9). You corner it with statistics, not a breakpoint.

- **The concurrency race between clones.** Two invocations that *assume* they're alone — sharing an external resource, a non-idempotent counter, a "check-then-act" against a store without a conditional write — corrupt each other only when the platform runs them simultaneously, which only happens above some load. *Cornering it:* it will *never* show up single-threaded, so reproduce by driving concurrency up, and read the fix through the lens of "every invocation is alone and there may be a thousand of them" — atomic/conditional operations, not read-modify-write.

- **The prod-only permission bug.** Handler is correct, passes locally, fails in the cloud with an access-denied on a downstream call — because the emulator doesn't enforce IAM and your local credentials are broader than the function's role. *Cornering it:* recognize the *shape* — "works locally, access-denied in cloud" is IAM until proven otherwise — and diff the function's actual role against what the code calls. Validate in a deployed account with the real role, never on the laptop.

- **The retry storm / poison-message loop.** One bad record fails a batch; the source redelivers the batch; it fails again — an infinite loop that also wedges every healthy record behind it and can quietly 10x your invocation bill. *Cornering it:* look for the invocation-count explosion with a flat *success* count (lots of tries, no progress) and a single record ID recurring in the failure logs. The fix is structural — dead-letter the poison record so the batch can drain, and make the handler idempotent so redelivery is safe (ties to [message-queues](../message-queues/_index.md)).

- **The connection-exhaustion cascade.** Under a load spike, a fan-out function fronting a relational database throws connection errors while the database's CPU sits near idle — because it ran out of *connection slots*, not compute (Rung 6). *Cornering it:* the tell is "database errors + low database CPU + high function concurrency, all at once." You corner it by capping the function's reserved concurrency (a fuse), putting a connection pooler/proxy in front, or moving to a store that speaks HTTP per-request instead of holding connections. Raising the function's limit makes it *worse*.

## False trails

Serverless has a set of symptoms that reliably point people at the wrong cause. Knowing them saves whole incidents:

- **"Latency spiked, so a dependency must be slow."** Often it's cold starts, not the dependency — a burst or a post-deploy fleet reset forced fresh environments. Check the cold-start segment of your p99 *before* you go blame the database.

- **"Errors, so the code has a bug."** Frequently it's throttling — invocations the platform *refused to run*. The code is innocent; you hit a concurrency wall. The throttle metric, not the logs, is the witness, because throttled invocations leave no application log.

- **"The database is overloaded — scale it up."** If CPU is low and connection errors are high, more compute won't help; you've exhausted *connections*, not capacity. Scaling the database vertically is money spent on the wrong axis.

- **"Function B is broken — B changed."** In a shared concurrency pool, B can be throttled because *A* is bursting. The function that's erroring is often the *victim*, not the culprit. Look at what else is running.

- **"It works locally, so the logic is fine — must be a platform glitch."** The emulator omits exactly the things that break in prod: IAM, real event-source semantics, concurrency, and limits. A green local run is near-zero evidence about cloud behavior.

- **"The event failed once and retried, so the retry is the bug."** Retries are *designed* behavior on async and poll sources. The bug is almost always your handler's lack of idempotency, not the platform for retrying.

## When to stop debugging

The serverless instinct that separates staff from senior: **you almost never root-cause in the live incident.** Because you can't reproduce the failing invocation anyway, and because the platform gives you fast, clean rollback and traffic levers, the disciplined path is *stabilize first, diagnose after.*

Stop root-causing and stabilize when:

- **The error onset lines up with a deploy or config change.** Roll back the version or flip the flag *now*. Don't debug forward through a bad deploy when the previous artifact is one command away. Root-cause the bad version afterward, off the critical path.

- **You're throttled or exhausting a downstream.** Mitigate with the levers, not the debugger — raise or *lower* concurrency deliberately (lower, if you're stampeding a fragile database; a reserved-concurrency fuse trades some availability for the survival of the dependency behind it), shed load, or fail fast. The root cause can wait; the cascade cannot.

- **A poison-message loop is running.** Cut it immediately — redirect the poison record to a dead-letter target so the queue or stream drains — *before* you diagnose why the record was bad. Every minute it loops costs money and blocks healthy work.

- **Silent event loss is in progress.** If events are evaporating for lack of a dead-letter destination, the first move is to attach one so you *stop losing evidence*, then investigate the captured records.

**Preserving evidence while you stabilize** is the part juniors skip. Because the invocations are ephemeral, mitigation can destroy the only record of the bug. So as you stabilize: note the exact time window and the correlation IDs of failing requests *before* rolling back; make sure the dead-letter target is capturing the failed events (that's your reproduction corpus — the actual payloads that broke you); snapshot the relevant metric graphs, since dashboards re-scope and the visual story fades. A clean rollback plus a dead-letter queue full of the exact events that failed is the ideal end state: the fire is out, and you're holding the evidence to root-cause at leisure. The goal was never to solve it live — it was to make it stop while keeping everything you need to solve it right.

## See also

- [Tools](./tools.md) — the instruments this playbook drives, and the setup that makes evidence exist before the incident.
- [The route up (concepts)](./concepts.md) — the 10-rung ladder these failures map onto.
- [L04 — Statelessness, Duration, Memory, and Disk](./lessons/L04-statelessness-and-limits.md) · [L05 — Concurrency, Scaling, and Throttling](./lessons/L05-concurrency-and-scaling.md) · [L06 — Serverless Data Stores and the Connection Problem](./lessons/L06-serverless-data-and-connections.md) — the three rungs behind most hard bugs here.
- Sibling guides: [event-driven-architecture](../event-driven-architecture/_index.md) (async correctness, idempotency) · [message-queues](../message-queues/_index.md) (retries, poison messages, dead-letter) · [incident-response](../incident-response/_index.md) (the stabilize-first discipline in general)
