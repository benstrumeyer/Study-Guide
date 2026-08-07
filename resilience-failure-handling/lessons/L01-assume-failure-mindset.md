# L01 — Everything Fails: The Assume-Failure Mindset

## Intuition

A network call is not a function call. A function call is a promise your own runtime keeps: same process, same memory, same clock. A network call is a request you hand to strangers — routers you don't own, a load balancer someone else configured, a service that got redeployed an hour ago, a database having a bad day, a cable a backhoe found. The moment your code crosses a process boundary, you've left the world of "it works" and entered the world of "it works until it doesn't, and you don't get to pick when."

Think about dialing a phone number instead of reading a note someone handed you. A note is either in your hand or it isn't — no ambiguity. A phone call has a dozen ways to go sideways: no answer, busy signal, wrong number, they pick up and the call drops mid-sentence, they pick up and answer completely but you never hear the "goodbye" so you don't know if they hung up cleanly or their battery died. Every one of those is a distinct failure with a distinct correct response — and "assume it worked" is the wrong response to all of them.

The assume-failure mindset is the discipline of treating that phone call, not the note, as the default mental model for every network call you write. Before you write the line that sends the request, you write down — even just in your head, ideally on paper — what happens when this specific call fails. Not "if," when. The senior engineer's first draft of any integration has failure branches already sketched in; the junior engineer's first draft is the happy path, and the failure branches get bolted on after the first incident forces the question. This lesson is about closing that gap: building the reflex so failure-handling is authored alongside the happy path, not autopsied into existence afterward.

This isn't pessimism for its own sake. It's a contract. Every dependency you call — a payment gateway, a database, a DNS resolver, a message queue, a colleague's microservice — is, in effect, a contract with chaos: it will usually behave, and it will occasionally not, and the terms of "occasionally" are outside your control. Your job is to write code that has already read the fine print.

## What's actually happening

When a call fails, the *what* matters less than the *shape* of the failure — because the shape determines what response is even legal. There are three independent axes worth classifying every failure along, and conflating them is where most naive error handling goes wrong.

**Axis 1 — Transient vs. permanent.** Will this exact call succeed if you just try it again, unchanged, a moment later? A dropped TCP packet, a momentary DNS resolver hiccup, a load balancer routing you to an instance that's mid-restart — these are transient. The world will likely be different in 200ms. A malformed request body, an expired API credential, a resource that was deleted, a 400 because you sent the wrong content-type — these are permanent. No amount of retrying fixes a bug in your own request. Treating a permanent failure as transient wastes time and load on both ends; treating a transient failure as permanent gives up on work that would have succeeded.

**Axis 2 — Partial vs. total.** Did *nothing* happen, or did *something* happen? A connection-refused before any bytes went out is total — clean, nothing to reconcile. A batch insert of 500 rows that dies after row 340 is partial — the world is now in a state your code didn't ask for and doesn't know about. A message that got published to two of three queue partitions before the client crashed is partial. Partial failures are the dangerous ones because "did it work?" no longer has a yes/no answer; it has a "how much" answer, and most code isn't written to ask that question.

**Axis 3 — Fail-fast vs. silent.** Does the failure announce itself immediately and loudly, or does it hide? A thrown exception that propagates to a 500 response is fail-fast — ugly, but visible, and someone gets paged. A `try/catch` with an empty body, or a catch block that logs at `DEBUG` to a log stream nobody tails, is silent — the call failed, the code kept going as if it hadn't, and the first anyone learns about it is when a customer notices missing data three weeks later. Silent failure is the axis that turns a five-minute bug into a data-integrity incident, because the gap between "it broke" and "someone noticed" is where the damage compounds.

These three axes are independent — you need all three to know what to do:

| Failure mode | Transient / Permanent | Partial / Total | Fail-fast / Silent (as commonly coded) |
|---|---|---|---|
| Connection timeout | Transient (usually) | Total | Often silent if the timeout isn't set and the caller just hangs |
| `503 Service Unavailable` | Transient | Total | Fail-fast if surfaced, silent if swallowed |
| `400 Bad Request` (malformed payload) | Permanent | Total | Fail-fast |
| DNS resolution failure | Usually transient (resolver blip); permanent if the domain is wrong | Total | Fail-fast, but often mis-logged as "network error" with no distinguishing detail |
| Expired TLS certificate | Permanent until rotated | Total | Fail-fast |
| Batch write, connection drops mid-batch | Transient (the connection); the partial state is permanent until reconciled | Partial | Silent unless the caller explicitly checks row counts |
| Poison-pill message on a queue | Permanent for that message | Total for that message, but it can block the partition behind it | Silent — it just keeps getting redelivered and failing, quietly, forever |
| Downstream returns `200` with an empty/error-shaped body | Ambiguous — looks like success | Depends | Silent — nobody checks response *content* if the status code says OK |

Two of these deserve a second look because they're the ones that actually cause outages, not just bugs.

The **poison-pill / silent-retry-forever** pattern: a consumer pulls a message, fails to process it, and the queue redelivers it. If nothing distinguishes "failed once" from "failed the tenth time," the message loops forever, quietly consuming throughput and possibly blocking everything behind it in an ordered partition. Nobody wrote code that's "wrong" here — every individual retry decision looked reasonable. The system-level failure only exists in aggregate, invisible to the code that produces it.

The **cascading failure** pattern (this lesson only previews it — L05 Circuit Breakers and L06 Bulkheads go deep): a downstream dependency slows down, not down. Every caller that didn't set a timeout now blocks waiting for it. Those blocked callers hold connections, threads, or memory. The pool of available workers for the *caller* — a service that was otherwise completely healthy — drains to zero, and now *it* is unavailable to *its* callers, who repeat the pattern one hop further out. One slow dependency, unhandled, becomes an outage of everything upstream of it. The assume-failure mindset is the first and cheapest line of defense against this, because a system where every call site has already asked "what happens when this fails" is a system where slowness gets bounded before it propagates — the actual bounding mechanisms (timeouts, circuit breakers, bulkheads) are later lessons, but the reflex that makes you reach for them starts here.

## The workflow

This is a practice you run at the point you write (or review) any call that crosses a process boundary — HTTP call, database query, queue publish, cache read, gRPC call, even a call to a well-behaved internal service.

1. **Before writing the call, write the question.** Literally type a comment or scratch note: "what happens when this fails?" Do this before the happy-path code, not after. If you can't answer it in one sentence, that's the signal you're about to ship an accidental silent failure.

2. **Enumerate the failure modes specific to this call — not generic ones.** "The network could fail" is useless. "This is a `POST` to Stripe's charge endpoint over HTTPS with a 10s client timeout; it can time out, return a 5xx, return a 4xx for a declined card, return a 429 for rate limiting, or the response can be lost after the charge actually succeeded on Stripe's side" is a real list you can act on. Read the client library's documented exceptions. Check whether the protocol is idempotent by default (GET is; a raw POST usually isn't — more on this in L03).

3. **Classify each mode along the three axes.** Transient or permanent? Partial or total? And — critically — is the *current* code's behavior fail-fast or silent? This third question is about the code as it exists today, not as it should be; you're auditing, not yet fixing.

4. **Decide on purpose whether the current behavior is the intended one.** A lot of "silent" failure isn't a deliberate design choice — it's a language or framework default nobody revisited. A `catch (Exception e) { log.debug(e) }` block that someone wrote to stop a stack trace from being noisy in local dev, that's still there in production two years later. Flag every place where the current fail-fast/silent status was never actually decided.

5. **Write it down even when the answer is "it crashes" or "we don't know."** The inventory (below) is only useful if it's honest. "This call has no timeout, so a hung TCP connection blocks this thread indefinitely and we've never tested what happens" is a completely valid — and extremely useful — row in the table.

A quick before/after to make "silent vs. fail-fast" concrete. This is the same call, annotated with the assume-failure questions a reviewer should be asking — the actual fixes (timeouts, retries, circuit breakers) are the subject of L02–L06; here we're only diagnosing.

```python
# BEFORE — happy path only, failure mode undecided
def charge_card(order_id, amount_cents):
    resp = payment_client.post("/charges", json={
        "order_id": order_id,
        "amount": amount_cents,
    })
    return resp.json()["charge_id"]
    # Unasked questions:
    #  - No timeout set on payment_client — what happens if Stripe hangs?
    #  - If resp.json() raises (non-JSON error body), this throws an
    #    unhandled exception all the way up. Is that OK here, or does
    #    it need to be caught and turned into a user-facing message?
    #  - If the TCP connection drops AFTER Stripe processes the charge
    #    but BEFORE the response arrives, this function will raise —
    #    and the caller has no way to know the charge actually happened.
    #    That's a partial failure wearing a total-failure costume.
```

```python
# AFTER asking the questions — same call, failure modes now visible
# in the code even before we've built the mechanisms to handle them.
def charge_card(order_id, amount_cents):
    try:
        resp = payment_client.post(
            "/charges",
            json={"order_id": order_id, "amount": amount_cents},
            timeout=10,  # bounds the "hangs forever" mode — see L02
        )
    except TimeoutError:
        # Transient, but ambiguous: did the charge happen or not?
        # This is a PARTIAL failure disguised as a total one.
        # TODO(L03): idempotency key so a retry here is safe.
        raise ChargeStatusUnknown(order_id)
    except ConnectionError:
        # Transient, total — nothing was sent. Safe to retry as-is.
        raise ChargeTransientFailure(order_id)

    if resp.status_code == 402:
        # Permanent for this attempt — card was declined. Do NOT retry.
        raise ChargeDeclined(order_id, resp.json().get("decline_code"))
    if resp.status_code >= 500:
        raise ChargeTransientFailure(order_id)
    resp.raise_for_status()  # anything else 4xx: permanent, our bug
    return resp.json()["charge_id"]
```

Nothing here implements retries, circuit breakers, or idempotency yet — that's deliberate; those are separate lessons with their own tradeoffs. What changed is that every failure mode is now *named* and *classified*, and the silent one (timeout after the charge may have already succeeded) is now visibly a `ChargeStatusUnknown`, not an exception that looks identical to "nothing happened."

## Produce the artifact

Pick **one real call chain you own** — the sequence of dependencies a single request walks through in production. A checkout flow, a signup flow, a report-generation job, whatever you actually run. For every hop in that chain, fill in one row of this table:

| Dependency | Call | Failure modes (specific) | Transient / Permanent | Partial / Total | Current on-failure behavior | Fail-fast or Silent | Risk / notes |
|---|---|---|---|---|---|---|---|
| Payment gateway (Stripe) | `POST /charges` | timeout, 5xx, 402 decline, 429 rate limit, response lost after success | Timeout+lost-response: ambiguous. 5xx/429: transient. 402: permanent. | Total, except timeout-after-success which is partial | Uncaught exception on timeout; 402 mapped to user message; 5xx currently retried blindly with no cap | Fail-fast for 402; **silent** for timeout — logged at INFO, request just fails, no distinction from "never sent" | No idempotency key in use — a retry after ambiguous timeout risks double-charging (flag for L03) |
| Inventory service (internal gRPC) | `ReserveStock` | deadline exceeded, `UNAVAILABLE`, `FAILED_PRECONDITION` (out of stock) | Deadline/UNAVAILABLE: transient. Out-of-stock: permanent. | Total | No deadline set on the client — falls back to library default of no timeout | **Silent** — caught, logged, and the order proceeds without confirmed stock | Highest risk row: can oversell inventory with zero visible error |
| Order DB write (Postgres) | `INSERT INTO orders ... ; INSERT INTO order_items ...` (not in one transaction) | connection drop between the two inserts | Transient (the connection) | **Partial** — order row exists, items don't | Second insert failure is caught, logged as WARN, order is left in that state | Fail-fast at the log level, but nothing alerts, and no reconciliation job exists | Should be one transaction; until then this is a known data-integrity gap |
| Email confirmation service | `POST /send` (fire-and-forget from a background worker) | timeout, 5xx, queue full | Transient | Total | Exception caught, swallowed, worker moves to next job | **Silent** by design — acceptable, since a missing confirmation email is low-severity and there's a nightly reconciliation report | Deliberately silent and that's fine — the point is it was a *decision*, not an accident |
| Analytics event bus (Kafka) | `producer.send("order_placed", ...)` | broker unavailable, buffer full | Transient | Total | `send()` is async; the callback that would surface an error is never registered | **Silent**, and nobody decided this — default library behavior | Analytics gaps go unnoticed; low severity but should still be a deliberate choice, not a default |

To build your own version:

1. **Draw the chain.** List every outbound call your request makes, in order, including "invisible" ones — the ORM's DB round-trip, the SDK's implicit retry inside a client library, the cache lookup before the DB fallback.
2. **For each hop, name the specific failure modes** — pull them from the client library's docs or exception hierarchy, not from general knowledge. If you don't know what a dependency can throw, that's itself a finding: write "unknown — needs investigation."
3. **Classify transient/permanent and partial/total** based on what you actually know about that dependency today, not best-case assumptions.
4. **Read the current code and record what it actually does on failure** — not what you assume it does. Most engineers are surprised by at least one row in their own chain (usually the silent one).
5. **Mark fail-fast vs. silent, and flag every silent row that was never a deliberate decision.** Those are your highest-priority findings — not because silent failure is always wrong (see the email row above), but because *undecided* silent failure is where incidents come from.

You don't need to fix anything yet. The inventory itself is the deliverable — it's the map the rest of this guide's lessons (timeouts, idempotency, retries, circuit breakers, bulkheads) will use to decide what mechanism goes where.

## Pitfalls

- **Treating every failure as retriable.** Retrying a permanent failure (bad credentials, malformed request, business-rule rejection) doesn't just waste time — it can hammer a dependency that's already struggling for an unrelated reason, or in the case of a declined card, retry into a fraud flag. Classification comes before reaction.
- **Confusing "no exception thrown" with "it worked."** A `200` with an empty body, a Kafka `send()` whose callback was never checked, a batch job that logs "processed 500 records" without checking whether all 500 actually wrote — these all look like success at the call site and aren't. Success has to be verified, not inferred from the absence of an error.
- **The empty catch block.** `try { ... } catch (e) {}` — or its slightly-less-honest cousin, `catch (e) { log.debug(e) }` to a stream nobody reads. This is silent failure by accident, usually introduced to suppress noise during development and never revisited. Every catch block should be a deliberate choice about visibility, not a reflex to stop a stack trace from printing.
- **Designing for the demo, not the incident.** The happy path is what gets shown in the sprint review. Failure handling doesn't demo well, so it's the first thing cut under deadline pressure — and then it gets built anyway, after the first outage, under much worse conditions (an incident, at 2am, with a customer on the phone) instead of at a whiteboard in daylight.
- **Classifying a failure mode once and never revisiting it.** A third-party API that used to be flaky can stabilize; a database that used to be reliable can start timing out under new load. The transient/permanent classification is a snapshot, not a law of physics — stale classifications lead to code that retries things that will never succeed, or gives up on things that would.
- **Conflating "fail fast" with "crash the whole request."** Fail-fast means the *specific failure* surfaces immediately and visibly at the point it happens — not that the entire user-facing operation must abort. A checkout can fail fast on "email confirmation didn't send" by logging it loudly and alerting, while still completing the order. Fail-fast is about visibility, not blast radius.
- **Trusting a dependency's published SLA as a behavior guarantee.** "99.9% uptime" is roughly 8.7 hours of downtime per year — and it says nothing about partial degradation, elevated latency, or the specific failure shapes you'll actually see. An SLA is a billing term, not a design input.
- **Skipping the inventory because "I already know this system."** Tribal knowledge doesn't survive a team member leaving, doesn't scale past one person's memory, and — per the worked table above — is usually wrong about at least one row once someone actually reads the current code instead of recalling it.

## Terms used

- **Assume-failure mindset** — treating every network call as a contract with chaos rather than a guarantee; asking "what happens when this fails" before writing the happy path.
- **Failure taxonomy** — classifying a failure along transient/permanent, partial/total, and fail-fast/silent, because the correct response depends on which combination you're facing.
- **Transient failure** — a failure likely to resolve on its own if the same call is retried unchanged (dropped packet, momentary overload, brief network partition).
- **Permanent failure** — a failure that will recur identically on retry because the request itself, the credentials, or the target state is wrong (malformed payload, expired token, deleted resource).
- **Partial failure** — a failure where some but not all of the intended work completed, leaving the system in a state that wasn't fully "before" or fully "after" (a batch write that dies halfway through).
- **Total failure** — a failure where none of the intended work took effect; the world is unchanged from before the call.
- **Fail-fast** — a failure that surfaces immediately and visibly at the point it occurs, rather than being absorbed or delayed.
- **Silent failure** — a failure that is caught, ignored, or under-logged such that the system continues as though it succeeded, and the failure is discovered later (if at all) by someone else, in a different context.
- **Cascading failure** — an unhandled or slow failure in one dependency propagating outward and degrading callers that were otherwise healthy, eventually threatening the whole call chain (previewed here, covered in depth in L05 and L06).
- **Blast radius** — the scope of a system affected by a given failure; a design goal of this whole guide is shrinking it.
- **Idempotency key** — a value that lets a retried request be recognized as "the same attempt" rather than a new one, so an ambiguous partial failure (like the payment timeout above) can be safely retried without double-effect (full treatment in L03).

## Going deeper

**Within this guide** — this lesson is the reflex; the rest of the guide is the toolbox that reflex reaches for:

- [L02 Timeouts and Deadline Propagation](./L02-timeouts-deadline-propagation.md) — the first concrete fix for the "hangs forever" failure mode surfaced above.
- [L03 Idempotency: Making Repetition Safe](./L03-idempotency-repetition-safe.md) — the precondition that makes the ambiguous-timeout-after-payment case above safe to retry.
- [L04 Retries With Exponential Backoff and Jitter](./L04-retries-backoff-jitter.md) — how to act on the transient/permanent classification without making things worse.
- [L05 Circuit Breakers: Fail Fast, Let It Heal](./L05-circuit-breakers-fail-fast.md) and [L06 Bulkheads: Containing the Blast Radius](./L06-bulkheads-blast-radius.md) — the mechanisms that stop the cascading-failure preview from this lesson becoming a real outage.
- [L07 Backpressure and Load Shedding](./L07-backpressure-load-shedding.md) — flips this lesson's lens: what happens when *your* service is the one that's failing its callers.
- [L08 Fail Safe vs. Fail Open](./L08-fail-safe-vs-fail-open.md) — turns "fail-fast vs. silent" into a deliberate choice about what a degraded path should default to.
- [L09 Proving Resilience: Chaos, Game Days, and Watching the Mechanisms](./L09-proving-resilience-chaos-game-days.md) — how you verify the classifications in your inventory are actually correct, on purpose, instead of finding out during a real incident.
- [L10 The Architect: Resilience as an Organizational Standard](./L10-architect-resilience-standard.md) — how "one engineer's inventory" becomes a team-wide default.

**Adjacent corpus guides:**

- `../sre-reliability-engineering/_index.md` — the operational discipline this mindset feeds into: error budgets, SLOs, and what "acceptable failure" means at an org level.
- `../distributed-systems/_index.md` — why these failure modes exist in the first place (network partitions, the CAP tradeoffs, partial-order delivery).
- `../incident-response/_index.md` — what happens downstream when a silent failure finally surfaces; the inventory in this lesson is preventive work for what that guide treats as reactive.
- `../threat-modeling/_index.md` — a structurally similar discipline: enumerate what can go wrong before it does, just aimed at adversaries instead of chaos.
- `../system-design/_index.md` — where failure classification informs the tradeoffs made at design time, before a single line of handling code exists.
