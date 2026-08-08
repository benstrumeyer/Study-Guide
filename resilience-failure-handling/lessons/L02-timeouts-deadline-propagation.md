# L02 — Timeouts and Deadline Propagation

**One-line:** Put a hard ceiling on every cross-process call and carry a shrinking deadline through the whole chain instead of letting each hop invent its own.

## Intuition

Picture a relay race where nobody told the runners when the race started. Each runner, handed the baton, thinks their own leg has an unlimited amount of time — so each one runs at a comfortable pace, checks their phone, ties their shoe. The spectator waiting at the finish line has been standing there for twenty minutes wondering if the race is still happening. Nobody lied. Every runner individually did fine. The race, as a whole, has no relationship to how long the spectator was willing to wait.

That's what a call chain without a shared deadline looks like. Client calls the API gateway, which calls the checkout service, which calls inventory, pricing, and payment, and payment calls out to a card processor. If every one of those six hops independently decides "I'll wait up to 30 seconds for my downstream call," nobody is lying about their own timeout — and the end-to-end request can still take three minutes, because 30 seconds compounds every time it's re-invented. Meanwhile the *caller* — the actual person on a checkout page — gave up and closed the tab after 3 seconds. Every hop downstream of that moment is now doing work for an audience that already left.

The other half of this lesson is the mirror image: **what happens while you're waiting.** A call with no timeout at all doesn't wait "a while" — it waits until the OS decides to give up, which for a TCP connection can be minutes, or until the process that opened it dies. Every one of those waiting calls is holding something: a thread, a database connection, a slot in a connection pool, a file descriptor. Stack up enough unbounded waits during one slow dependency's bad afternoon, and you don't get "requests are slow" — you get every thread in the pool blocked waiting on a dependency that will never respond in time, which means requests that have *nothing to do with that dependency* now can't get served either. The dependency that got sick didn't take you down. Your own unbounded patience did.

Fixing both problems takes two disciplines working together, and this lesson is about both: (1) put a **timeout** — a hard ceiling — on every call that crosses a process boundary, so a stuck dependency can never hold your resources hostage indefinitely, and (2) **propagate a deadline**, not a fresh timeout, through the whole chain, so hop four knows it's already hop four and only has 400ms left, instead of confidently starting its own fresh 30-second clock.

## What's actually happening

A **timeout** is a resource-management decision before it's a correctness decision. Every in-flight call is holding something scarce — a thread, a socket, a connection-pool slot, memory for the pending request. An unbounded wait means that resource is committed for an unbounded amount of time, and the number of "unbounded amounts of time" a service can survive concurrently is exactly the size of its resource pool. Once that pool is exhausted, *every* request — including ones that have nothing to do with the slow dependency — starts queuing behind it. This is why "we forgot to set a timeout on the recommendations service call" can take down checkout: the thread pool serving checkout requests is the same thread pool that got saturated waiting on recommendations. That's a preview of the bulkhead problem ([[L06-bulkheads-blast-radius]]), but the root cause upstream of it is almost always a missing or too-generous timeout.

So every timeout is really answering one question: **how long am I willing to hold this resource hostage for a response that may never come?** The answer is never "forever," even when it feels harmless — "forever" is just a very large, unbounded number waiting to be the thing that saturates your pool on the one day the dependency has a bad afternoon.

A single "timeout" is also usually several different timeouts wearing one name, and most client libraries let you configure them separately:

| Timeout type | Bounds | Commonly forgotten because |
|---|---|---|
| **Connect timeout** | Time to establish the TCP/TLS connection | People assume DNS + handshake is instant; it isn't under load or DNS trouble |
| **Connection-pool acquisition timeout** | Time spent waiting for a free connection out of an already-open pool | This isn't network time at all — it's queueing time, and it's invisible in a simple "did the call succeed" test |
| **Read / response timeout** | Time between sending the request and receiving the (first byte of the) response | This is the one people configure and stop, treating it as "the" timeout |
| **Total call timeout** | End-to-end ceiling across connect + queue + send + read, including retries | Rarely set explicitly; without it, the other three can each individually "succeed" while summing to something far larger than the caller intended |

Setting only the read timeout and calling it done is one of the most common versions of this mistake: the request can still stall for a long time acquiring a connection from an exhausted pool, and that time is completely unbounded by a read timeout that only starts once the connection is already in hand. The **total call timeout** — not any one of the individual phase timeouts — is the number that has to fit inside the deadline budget this lesson builds.

This isn't a hypothetical concern. AWS's own engineering guidance (the Builders' Library piece on timeouts, retries, and backoff) is explicit that a missing or overly generous timeout is one of the most common root causes behind the retry storms and resource-exhaustion cascades it sees across AWS's internal services — and the fix it recommends is exactly this lesson's shape: bound every call, and make the bound aware of how much of the caller's own budget is actually left. The related academic framing is a **metastable failure**: a system that is stable under normal load and stable under pure overload, but which can get trapped in a *self-sustaining* degraded state after a trigger (like a burst of unbounded waits) — even after the original trigger is gone — because the amplification effect (queued-up work, retries, timeouts cascading into more retries) keeps reproducing the conditions that caused it. Timeouts and deadline propagation are the first structural defense against ever entering that state.

That handles a single hop. The harder problem is a **chain** of hops, and this is where **deadline propagation** comes in. There are two fundamentally different ways to set timeouts across a multi-hop call:

| Approach | What each hop does | Failure mode |
|---|---|---|
| **Independent per-hop timeouts** | Each service picks its own timeout for its own downstream call, with no knowledge of how much time the overall request has left. | Timeouts compound. A chain of five hops each willing to wait 5s can legitimately take 25s, even though every individual hop "worked as configured." The caller has usually already given up long before hop five even starts. |
| **Propagated deadline** | The caller computes one absolute deadline for the whole request (e.g., "now + 2.5s") and passes it — not a fresh timeout — to every downstream hop. Each hop computes its own remaining budget as `deadline − now()` and uses that as its ceiling. | The deadline only shrinks as it travels. By the time it reaches hop five, hop five *knows* it only has, say, 80ms left, and can decide whether that's even enough time to bother trying — see the fail-fast step below. |

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Checkout
    participant Payment
    participant Processor

    Client->>Gateway: request, client SLA 2500ms
    Note over Gateway: mint deadline = now + 2350ms
    Gateway->>Checkout: forward request, deadline attached
    Note over Checkout: remaining ~2350ms, ceiling 1500ms for Payment
    Checkout->>Payment: charge, timeout = min(1500, remaining), same deadline forwarded
    Note over Payment: remaining ~1500ms, ceiling 1300ms for Processor
    Payment->>Processor: charge, timeout = min(1300, remaining), same deadline forwarded
    Processor-->>Payment: response
    Payment-->>Checkout: response
    Checkout-->>Gateway: response
    Gateway-->>Client: response
```
*The same deadline travels hop to hop and only shrinks — each hop computes its own remaining budget instead of minting a fresh timeout.*

The distinction matters because independent timeouts don't just risk *exceeding* the client's patience — they also produce **wasted work**. If the client already timed out at 2.5s, but hop three doesn't find out until it finishes its own 5-second call at the 6-second mark, hops four and five are about to do real work — CPU, I/O, maybe a non-idempotent write — on behalf of a response nobody will ever read. Under load, that wasted work is exactly the kind of self-inflicted amplification that turns a single slow dependency into a full outage: the more the top-level timeout is exceeded, the more downstream capacity gets consumed producing answers for callers who are gone, which slows down the *next* wave of legitimate requests, which produces more timeouts. A propagated deadline lets every hop check, cheaply, "is there still a point in doing this?" before spending resources on the answer.

A propagated deadline also has to survive real infrastructure realities:

- **Retries eat into the same budget.** If a hop's own timeout is 2s and it retries twice, that's up to 6s consumed at *one* hop — the retry policy at every hop must be aware of the remaining deadline, not just its own local timeout. (Full treatment in [[L04-retries-backoff-jitter]]; the point here is that a retry budget and a deadline budget are two separate ceilings that both have to hold at once.)
- **Parallel fan-out doesn't sum.** If a service calls two downstream dependencies concurrently, the time that stage consumes is the *max* of the two branches, not the sum — this matters a lot when building the allocation table below, because naively summing every hop in a call graph (instead of walking the critical path) produces a budget that's far too conservative and leaves no room for the hops that actually are sequential.
- **Clock skew is real.** An absolute deadline (a Unix timestamp) assumes clocks roughly agree across hosts. In practice this is fine at the millisecond-of-slack level modern NTP-synced fleets provide, but it's why some systems (gRPC's wire format, for instance) transmit a *relative* remaining duration on the wire and let each host convert it to its own local absolute deadline on receipt, rather than trusting an absolute timestamp minted on a different machine.
- **A deadline that's already expired should short-circuit, not dial out.** If a hop computes `remaining <= 0` (or below some minimum useful amount, like 20ms — not enough time to even complete a TCP handshake), the correct move is to fail immediately with something like `DEADLINE_EXCEEDED`, without ever making the downstream call. This is the fail-fast principle applied specifically to time budgets, and it's the single biggest source of wasted downstream work when it's missing.

## The workflow

Run this once per call chain you own end-to-end (a whole request path, not a single function), and re-run it whenever a new hop is added or a dependency's latency profile changes materially.

1. **Find the client-facing SLA.** This is the number that actually matters — the p99 (or whatever percentile your SLO uses) latency your API contract or SLO doc promises the caller. If none is written down anywhere, that's the actual first problem to fix, not a detail to skip; without it, every downstream timeout is a guess with no anchor.

2. **Subtract the overhead you don't control.** Client-to-edge network time, TLS handshake, load-balancer routing — these consume part of the budget before your own code even starts running, and they're real (measure them, don't assume zero). What's left is the **server-side deadline budget**.

3. **Enumerate every hop on the critical path**, including ones that are easy to forget: DNS resolution, connection-pool acquisition (waiting for a free connection is real elapsed time, distinct from the time the socket spends actually reading a response), and any hop that is itself a fan-out to multiple parallel downstream calls.

4. **Get a real measured p99 for each hop**, not a guess. If you don't have this metric today, that's the actual prerequisite work — a timeout budget built on invented numbers is no better than no budget.

5. **Allocate a local ceiling per hop**, generally 1.3–2x that hop's own measured p99, so ordinary latency jitter doesn't trip a false-positive timeout on a hop that's actually healthy. This ceiling is a *maximum* the hop's caller is willing to wait for that dependency under ideal conditions — it is not yet the timeout that will actually be used at runtime.

6. **Walk the critical path and sum it** — using the *max* of any parallel branches, not their sum — and confirm the total is comfortably under the server-side budget from step 2, with real margin left over (aim for 10–15% of the total budget held back, unallocated, at the root — not distributed down to zero across every hop). That margin absorbs scheduling jitter, GC pauses, and the difference between measured-yesterday and measured-right-now.

7. **Implement propagation, not reinvention.** The caller computes one absolute deadline for the whole request and passes it to every hop (as a header, a context value, gRPC's native deadline mechanism — whatever your stack supports). Every hop computes `timeoutMs = min(localCeiling, remaining)` before making its downstream call, and forwards the *same* deadline onward, not a freshly invented one.

8. **Fail fast on an already-expired budget.** Before making any downstream call, check remaining budget against a minimum-useful threshold. If it's already blown, return `DEADLINE_EXCEEDED` immediately — don't spend resources producing an answer nobody's waiting for.

9. **Instrument how the budget is actually spent.** Log or emit a metric for `deadline_exceeded` events per hop, and for how much of each hop's allocated ceiling actually got consumed at p99/p999. This is what lets you recalibrate the table in step 5 as real traffic patterns — not the original guesses — reveal where the budget really goes.

10. **Treat a timeout as its own category of failure**, not a generic error. A timeout tells you *nothing* about whether the downstream operation completed — it might have succeeded right after you gave up. That ambiguity is exactly why a timed-out call is only safe to retry if the operation is idempotent (see [[L03-idempotency-repetition-safe]]), and why repeated timeouts against the same dependency are the classic trigger condition for a circuit breaker ([[L05-circuit-breakers-fail-fast]]) rather than more retries.

## Produce the artifact

**The chain:** a checkout flow. Client → API Gateway → Checkout Service (orchestrator) → Inventory Service + Pricing Service (called in parallel) → Payment Service → external Payment Processor (nested inside the Payment Service call).

**Client-facing SLA (p99):** 2,500 ms, as published in the checkout API's SLO.

**Step 1 — derive the server-side budget:**

| Component | Time | Running budget |
|---|---|---|
| Published client-facing SLA (p99) | 2,500 ms | 2,500 ms |
| Client → edge network + TLS + gateway auth (measured, not owned by app code) | 150 ms | 2,350 ms remaining |
| **Server-side deadline budget** (what gets propagated as `deadline = now_ms() + budget`) | — | **2,350 ms** |

**Step 2 — allocate the critical path** (parallel stage collapses to its max branch, not a sum):

| # | Hop (edge) | Measured p99 (own work + subtree) | Allocated ceiling | Sequential / Parallel |
|---|---|---|---|---|
| 1 | Checkout → Inventory Service | 95 ms | 400 ms | Parallel branch A |
| 2 | Checkout → Pricing Service | 140 ms | 400 ms | Parallel branch B |
| — | *Parallel stage contribution to critical path* | *max(95, 140) = 140 ms* | **400 ms** *(max of A, B)* | *not 800 ms* |
| 3 | Checkout → Payment Service (includes nested processor call) | 950 ms | 1,500 ms | Sequential |
| 4 | Checkout → order-confirmation DB write | 25 ms | 150 ms | Sequential |
| — | Orchestration overhead (Checkout Service's own CPU/serialization time, not attributable to a downstream hop) | ~20 ms | 30 ms | Sequential |

**Step 3 — the sum-and-margin check (this is the required check the artifact must show):**

```
400 ms  (parallel inventory/pricing stage, max not sum)
+ 1,500 ms  (payment, which itself contains the nested processor call)
+ 150 ms  (order-confirmation write)
+ 30 ms  (orchestration overhead)
-----------------------------------------------------------
= 2,080 ms  allocated on the critical path

Server-side budget:      2,350 ms
Allocated:                2,080 ms
Unallocated margin:         270 ms  (≈ 11.5% of the server-side budget)
```

270ms of deliberately unallocated margin, held at the root rather than divided down into every hop, is what absorbs the gap between "measured p99 yesterday" and "what actually happens under today's load." If this check came out negative — allocated more than the budget — that's the signal to either raise the client-facing SLA, cut a hop, parallelize something that's currently sequential, or push back on a downstream dependency's latency before shipping.

**Step 4 — the nested-budget check** (a child's allocation must fit inside what its parent was allocated, minus the parent's own overhead):

| Level | Allocated ceiling | Own overhead (non-downstream work) | Ceiling given to its own downstream call | Check |
|---|---|---|---|---|
| Checkout → Payment Service | 1,500 ms | ~40 ms | — | — |
| Payment Service → External Processor | — | — | 1,300 ms | 1,300 + 40 = 1,340 ms ≤ 1,500 ms ✓ (160 ms margin at this level) |

This is the part that's easy to get wrong: it's not enough for the *top-level* sum to fit under the SLA — every nested allocation has to independently fit under whatever budget *its own parent* was given, with its own margin, all the way down.

**A note on retries inside this budget:** the 950ms "measured p99" for the Checkout → Payment Service edge already reflects whatever retry behavior Payment Service has in production today — if it retries the external processor once on a timeout, that retry is already baked into the p99 this table is built from. That's precisely why the allocated ceiling (1,500ms) has to stay a genuine multiple of the *measured, retries-included* p99, not the single-attempt latency — allocating as if every call succeeds on the first try, then bolting a retry policy on top later, is how a budget that looked fine on paper gets blown in production the day retries actually fire. If [[L04-retries-backoff-jitter]] changes the retry policy at any hop, this table needs to be re-derived, not assumed to still hold.

**If the check in Step 3 comes out negative** (allocated time exceeds the server-side budget), the options, roughly in order of preference, are: parallelize a currently-sequential hop that doesn't actually depend on the others; renegotiate or cache the slowest dependency (here, the external processor call is over a third of the entire budget — a strong candidate for its own investigation before anything else); cut a hop entirely for the common case (e.g., skip the pricing call when the cart is unchanged from a cached quote); or, last resort, renegotiate the client-facing SLA itself with whoever owns that number. What's not an acceptable option is quietly shrinking the margin to zero to make the arithmetic work — that just moves the failure from "caught in design review" to "discovered in production the first time load or a dependency's latency ticks up."

**Step 5 — implement propagation** (illustrative TypeScript; the pattern is the same in any language with a context/deadline primitive, e.g. Go's `context.WithDeadline` or gRPC's native deadline):

```ts
type DeadlineMs = number; // absolute Unix ms, propagated unchanged hop to hop

const MIN_USEFUL_BUDGET_MS = 20;

function remaining(deadline: DeadlineMs): number {
  return deadline - Date.now();
}

async function callDownstream<T>(
  deadline: DeadlineMs,
  localCeilingMs: number, // this hop's row in the allocation table above
  fn: (opts: { timeoutMs: number; deadline: DeadlineMs }) => Promise<T>,
): Promise<T> {
  const left = remaining(deadline);

  // Fail fast: don't dial out on a budget that's already gone, or too
  // small to do anything useful with (e.g., can't even finish a TCP
  // handshake). This is what prevents wasted downstream work.
  if (left < MIN_USEFUL_BUDGET_MS) {
    throw new DeadlineExceededError({ remainingMs: left });
  }

  // The timeout for THIS call is whichever is smaller: this hop's own
  // configured ceiling for the dependency (Table, Step 2), or whatever
  // is actually left of the caller's budget. Never just localCeilingMs
  // alone — that's the per-hop-reinvents-its-own-timeout bug this
  // lesson exists to prevent.
  const timeoutMs = Math.min(localCeilingMs, left);

  // The SAME deadline is forwarded, not a fresh one minted here.
  return fn({ timeoutMs, deadline });
}

// Checkout Service calling Payment Service (row 3 of the table):
const payment = await callDownstream(deadline, 1500, ({ timeoutMs, deadline }) =>
  paymentClient.charge(order, { timeoutMs, deadline }),
);

// Inside Payment Service, calling the external processor (nested check):
const receipt = await callDownstream(deadline, 1300, ({ timeoutMs }) =>
  processorClient.charge(order.total, { timeoutMs }),
);
```

The artifact for this lesson is the two tables above (allocation + nested check) built for one real call chain you own, plus the arithmetic showing the allocations sum to less than the budget with explicit margin — not zero, not negative.

## Pitfalls

- **No timeout at all.** Many HTTP client libraries default to *no* socket timeout unless you set one explicitly. "It worked in testing" because the dependency was healthy in testing; in production, one hung TCP connection can hold a thread or connection-pool slot until the OS gives up, which can be minutes.
- **Each hop reinventing its own timeout instead of propagating a deadline.** Five hops, each independently willing to wait 5s, can legitimately take 25s end to end — every hop "worked as configured" and the result is still a client-side timeout. This is the single most common version of this bug, and it's invisible in any single service's own tests.
- **Retries silently multiplying a hop's real time budget.** A "2-second timeout" with two retries can consume up to 6 seconds at one hop — the retry loop must check remaining deadline before each attempt, not just apply its own local timeout blindly. (See [[L04-retries-backoff-jitter]] for the retry-budget half of this.)
- **Summing every hop in the call graph instead of walking the critical path.** Counting both branches of a parallel fan-out as if they were sequential produces a budget that looks impossible to hit even though the real critical-path time is much smaller — this either blocks a launch on a fake constraint or, worse, gets "fixed" by giving every hop a dangerously generous ceiling.
- **Timeout set too tight relative to real p99.** If the ceiling is close to or below the dependency's actual p99, ordinary latency variance trips the timeout on a healthy call, which then often triggers a retry — turning normal jitter into avoidable extra load on the dependency, right when it can least afford it.
- **Timeout set as a "just in case" huge number** (30s, 60s) with no relationship to the actual SLA. This technically bounds the wait, so it looks like it satisfies the rule, but it doesn't protect anything in practice — the resource is still held far longer than the client will ever wait for it.
- **Not accounting for connection-pool queueing time.** The timeout people set is often only the read/response timeout on an already-established connection — it doesn't include time spent waiting for a free connection out of a pool under load, which can dominate total latency exactly when the system is under the stress this lesson is meant to protect against.
- **Trusting an absolute deadline across hosts with meaningful clock skew.** Usually fine on an NTP-synced fleet, but worth an explicit note in the design: if clocks can drift more than a few tens of milliseconds, propagate a relative "time remaining" value instead and let each host mint its own local absolute deadline on receipt (this is what gRPC's wire format does).
- **Deadline that doesn't map cleanly onto async work.** A synchronous request/response deadline concept breaks down once a hop hands work to a message queue or a background job — that path needs its own SLA framework (processing-time budgets, dead-letter handling), not a forwarded wall-clock deadline; don't force-fit one onto the other.
- **Allocating 100% of the budget across hops with zero margin held back.** A table that sums to exactly the client SLA looks correct on paper and fails constantly in practice, because it leaves no room for the difference between yesterday's measured p99 and today's actual load.
- **Confusing a local timeout with cancellation.** Giving up on a call locally frees *your* thread and connection, but it doesn't necessarily stop the work on the other end — a database can keep executing a query, a downstream service can keep processing a request, after the caller has already moved on. If the downstream operation isn't cancelled too (via a cancellation signal, a context that's checked mid-operation, or a query timeout on the DB side), the resources on *that* side stay committed to producing an answer nobody will read, which is the same wasted-work problem the deadline was supposed to prevent, just one hop further down.
- **Applying request-scoped deadline machinery to operations that were never request-shaped.** A batch export, a long-poll, or a server-sent-events stream has a legitimately open-ended duration; forcing it through the same "must complete within the propagated deadline" logic either breaks the feature or forces the deadline for everything else to be set unreasonably long to accommodate it. These need their own explicit policy (a heartbeat/keepalive contract, a maximum stream duration with reconnect semantics) rather than being squeezed into the request-deadline model built for synchronous chains.

## Terms used

- **Timeout** — a hard ceiling on how long a caller will wait for a response before giving up and freeing the resource (thread, connection, socket) it was holding.
- **Deadline** — a single point in time (usually an absolute timestamp) by which a whole request chain must complete; the thing that gets propagated, as opposed to a timeout, which is a duration computed fresh at each hop.
- **Deadline propagation** — forwarding one shrinking deadline through every hop of a call chain, so each hop computes its own remaining budget instead of inventing an independent timeout.
- **Per-hop timeout budget** — the local ceiling allocated to one specific call in the chain, derived from that dependency's measured latency and constrained by how much of the overall deadline is left when the call is made.
- **Critical path** — the longest sequential chain of dependent calls in a call graph; parallel branches contribute their *maximum*, not their sum, to the total elapsed time.
- **Resource exhaustion** — the state where a bounded pool (threads, connections, file descriptors) is fully consumed by in-flight calls, most often calls that are waiting far longer than necessary because they had no timeout.
- **Fail-fast (deadline sense)** — refusing to start a downstream call when the remaining budget is already zero or below a useful minimum, rather than doing work whose result nobody will read.
- **`DEADLINE_EXCEEDED`** — the distinct error category for "the budget ran out," which should be handled differently from a generic failure: it tells you nothing about whether the downstream operation actually completed.
- **Clock skew** — disagreement between two hosts' clocks, which matters specifically when an absolute deadline (a timestamp) is trusted across a network boundary rather than converted to a relative duration.
- **Connection-pool queueing time** — time spent waiting for a free connection out of a pool before a call can even begin, distinct from (and often excluded by mistake from) the read/response timeout on the connection itself.
- **Total call timeout** — the end-to-end ceiling covering connect, queue, send, and read (including retries) for one call; the number that actually has to fit inside a hop's allocated deadline budget, as opposed to any single phase timeout measured in isolation.
- **Cancellation** — actively signaling a downstream operation to stop, as distinct from a local timeout, which only frees the *caller's* resources; without cancellation, giving up locally doesn't stop work still running on the other end.
- **Metastable failure** — a self-sustaining degraded state a system falls into after a trigger (e.g., a burst of unbounded waits), which persists even after the original trigger is gone because an amplification effect (retries, queued work, cascading timeouts) keeps reproducing the conditions that caused it.

## Going deeper

- [[L01-assume-failure-mindset]] — the mindset this lesson operationalizes for exactly one failure mode: "what happens when this call never comes back."
- [[L03-idempotency-repetition-safe]] — a timeout tells you nothing about whether the call actually completed; that ambiguity is why retrying a timed-out call safely requires idempotency first.
- [[L04-retries-backoff-jitter]] — retries consume the same deadline budget this lesson allocates; a retry policy that doesn't check remaining deadline can blow the budget on its own.
- [[L05-circuit-breakers-fail-fast]] — repeated timeouts against the same dependency are the canonical trigger condition for opening a circuit breaker instead of continuing to spend budget on doomed calls.
- [[L06-bulkheads-blast-radius]] — unbounded waits are the mechanism by which one slow dependency exhausts a shared resource pool and takes down unrelated traffic; this lesson's timeouts are the first line of defense, bulkheads are the structural backstop.
- [[L07-backpressure-load-shedding]] — a flood of `DEADLINE_EXCEEDED` responses is itself a load signal worth reacting to upstream, not just an error to log.
- [[L09-proving-resilience-chaos-game-days]] — inject artificial latency into one hop and verify the deadline actually propagates and the downstream hop actually fails fast, rather than assuming the table in this lesson matches what the code does.
- [[L10-architect-resilience-standard]] — per-hop timeout and deadline propagation is exactly the kind of default that belongs in a shared client library, not something every team re-derives per service.
- `../networking/_index.md` — the TCP/HTTP mechanics underneath a timeout: what "socket timeout" actually bounds versus what it doesn't (like connection-pool queueing).
- `../distributed-systems/_index.md` — clock skew, causality, and the general hazards of trusting timestamps minted on a different machine.
- `../sre-reliability-engineering/_index.md` and `../slos-and-alerting/_index.md` — the client-facing SLA this lesson's whole budget derives from is an SLO commitment; latency budgets and error budgets are the same discipline applied to two different axes.
- `../backend-performance/_index.md` — measuring the real p99 latency per hop (not guessing it) is a prerequisite for every number in this lesson's artifact.
- `../microservices/_index.md` and `../system-design/_index.md` — the shape of the call graph (how many hops, how much fan-out, what's parallel vs. sequential) is what makes deadline propagation easy or brutal in the first place.
