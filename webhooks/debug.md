# Webhooks: Debugging at Staff Level

> Two untrusted parties, one unreliable network, and an acknowledgment that hides half the truth — a field guide to finding where a delivery actually died.

Webhook bugs are hard for a structural reason: the system spans two parties who don't trust each other, over a network that drops and reorders, split by a 2xx **acknowledgment** that deliberately hides everything happening behind it. The provider's "success" and the consumer's "success" are different events with a wall between them. A staff engineer debugs webhooks by knowing exactly where that wall is and refusing to reason across it without evidence.

## How this layer fails

The characteristic failure modes of webhooks, specifically:

- **The raw-body mutation.** Verification fails not because the crypto is wrong but because something between the wire and your HMAC call changed the **raw body** — a proxy re-chunked it, a body-parsing middleware parsed and re-serialized the JSON (reordering keys, changing unicode escapes, dropping a trailing newline). The bytes the provider signed are no longer the bytes you're hashing.
- **The silent post-ack drop.** You return 200 in milliseconds (**fast ack**), then the real work fails — the enqueue never committed, the worker threw, the DLQ ate it — and nothing surfaces, because from the provider's view the delivery *succeeded*. Events vanish behind a wall of green status codes.
- **The self-inflicted outage.** Your endpoint returns 5xx or times out, the provider retries with backoff, the retries pile onto an already-struggling endpoint, and eventually the circuit breaker **disables the endpoint** entirely. Deliveries "stop" — because you knocked yourself offline.
- **The clock-skew false replay.** A host with drifted NTP rejects perfectly fresh events because the **signed timestamp** falls outside its **freshness window**. Legitimate traffic gets refused as a **replay attack** on some hosts and not others.
- **The duplicate that got through.** **At-least-once delivery** sends the same event twice; your dedupe guard isn't atomic (check-then-act), two deliveries **race** through it, and a non-**idempotent** side effect fires twice — a double charge, a double email.
- **The out-of-order clobber.** Events arrive in a different sequence than they occurred (**out-of-order delivery** is normal — retries and parallel workers guarantee it), and a naive last-writer-wins update lets a stale event overwrite newer state.
- **The version drift.** The provider evolved the payload schema (**event versioning**) and your parser, written for the old shape, now silently null-reads a moved field or throws on a new required one.

## The triage sequence — the first fifteen minutes

Order matters because each step tells you which *half* of the system to stop looking at. Don't skip ahead.

1. **Did it arrive? (Receive log / delivery log.)** Look here first, always. If the request never hit your door, nothing in your code matters — you're chasing DNS, TLS, a load balancer, an **SSRF allowlist**, a firewall, or a **subscription** that's disabled or filtered. If it *did* arrive, you've eliminated the entire network-and-config half of the universe. This is the single highest-value split you'll make.
2. **What did we return? (Same logs, outbound side.)** If it arrived, read the status *you* sent back. A 2xx means you accepted it — the bug is now entirely *after the ack*, in async processing, and you should stop reading verification code. A non-2xx means you rejected it, and the next step finds out where.
3. **Where did we reject it? (Stage logs at the door.)** Walk the pre-ack pipeline in order: did verification fail (signature/timestamp), did parsing fail (malformed or new schema), or did a synchronous downstream call fail? Each has a different fix and you now know which one before theorizing.
4. **If it was accepted but nothing happened, cross the wall. (Queue + DLQ + dedupe store.)** Was work enqueued at all? Is it stuck? Did it land in the **dead-letter queue**? Was the event ID recorded in the **dedupe store** and then skipped as a false duplicate? This is where fast-ack systems hide their failures.

The reason for this exact order: **arrival** splits network/config from application, the **ack status** splits pre-ack from post-ack, and only inside the correct half do you spend time on stage-level detail. Reversing the order — diving into signature math before confirming the request even arrived — is how engineers burn an afternoon on code that never ran.

## Localizing the fault

The webhook pipeline has one natural bisection point that no other system gives you for free: **the 2xx acknowledgment**. Everything before it is synchronous request handling — receive, verify, dedupe-check, persist, enqueue. Everything after it is asynchronous — queue, worker, side effect. Your first cut is always: *did the failure happen before or after the ack?* The receive log's outbound status answers it in one glance and eliminates half the code.

Other cuts that halve the search space, specific to this domain:

- **One endpoint or all endpoints?** A bug hitting every endpoint points at shared, global code — the verification routine, the parser, a deploy. A bug hitting *one* endpoint points at that endpoint's specific state: its **per-endpoint secret**, its config, its **subscription** filter, or a circuit breaker that disabled just it.
- **One event type or all event types?** All types failing is a transport, auth, or infrastructure problem. One type failing is almost always a *schema* problem — that event's payload shape changed (**event versioning**) or your handler for it has a bug. This cut instantly separates plumbing from parsing.
- **One delivery or a pattern?** A single failed delivery among thousands of successes is usually transient (a timeout, a blip) and the retry will fix it — don't over-invest. A *sustained* failure rate is systemic and worth a full investigation.
- **Does it verify through a tunnel but fail in prod?** Route the provider at a localhost tunnel that bypasses your load balancer and middleware. If the exact same event verifies there and fails in prod, you've bisected the bug into the infrastructure the tunnel skipped — proxy, TLS terminator, or body parser — without reading a line of your own logic.

## The hard bugs

**The raw-body heisenbug.** Signatures verify locally, verify in staging, then fail for *some* production payloads. The cause is almost always a middleware or proxy that parses and re-serializes the JSON body before your HMAC sees it — and re-serialization only diverges from the original for payloads with certain key orderings, unicode characters, or number formats, so it looks maddeningly nondeterministic. **How to corner it:** stop hashing the parsed-then-restringified body. Capture the exact bytes at the earliest possible point (a capture proxy, or raw-body middleware configured to run before any JSON parser) and byte-diff them against what your HMAC actually receives. The diff *is* the culprit layer. The fix is architectural — read the **raw body** once, before anything can touch it, and hash that.

**The clock-skew replay heisenbug.** Replay rejections that hit intermittently, or only on certain hosts, or only after a host has been up for a while. NTP has drifted on one machine; its **freshness window** now rejects fresh events. **How to corner it:** log the signed-timestamp-minus-server-time delta as a metric. If a whole host's deltas have shifted off zero, it's the clock, not an attacker — a lone outlier far outside the window is a real replay. Fix the clock (NTP) and widen the window only if genuinely justified; a too-tight window is fragile against normal network latency.

**The dedupe race.** Under load, the same event delivered twice gets processed twice despite a dedupe guard. Both deliveries run `SELECT` on the **dedupe store**, both find the ID absent, both proceed — a classic check-then-act **race** that only appears under concurrency, so it never reproduces in a single-threaded test. **How to corner it:** stop trying to reproduce it by hand and reason about atomicity instead. Put a unique constraint on the event ID at the database and let the constraint violation be your duplicate signal, or use an atomic conditional write. The moment the check-and-record is a single atomic operation, the race is structurally impossible — you don't need to catch it, you need to remove the window.

**The silent self-inflicted outage.** Deliveries stop and there are no errors — because nothing is arriving. Your endpoint started returning 5xx or timing out, the provider retried, retries amplified the load, and the circuit breaker **disabled the endpoint**. The absence of traffic *is* the symptom, which is exactly why it's missed — you can't see what isn't there. **How to corner it:** monitor for the *absence* of expected webhooks (a "no events in N minutes" alert) and check the provider's **delivery log** for a wall of 5xx/timeouts followed by disabling. The fix is to get the endpoint healthy, re-enable it, and move real work behind a **fast ack** so a slow dependency can never again drag the endpoint under the **delivery timeout**.

**The out-of-order clobber.** A record shows stale data even though a newer event was clearly delivered. Two events for the same object arrived **out of order** — retries and parallel workers guarantee this — and last-writer-wins let the older one land last. **How to corner it:** reconstruct the true timeline from event timestamps or sequence numbers in your logs, and you'll see the older event's write committing after the newer one. The fix is to make writes order-independent: apply updates conditionally on a version or timestamp the payload carries, so a stale event can't overwrite fresher state. Webhooks never promised ordering; the consumer has to not need it.

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The signature algorithm is broken."** It almost never is. HMAC is decades-stable; the bug is virtually always the **raw body** being mutated before you hash it, or the wrong secret. Suspect the bytes, not the math.
- **"The provider stopped sending events."** Frequently it's *your* endpoint that failed repeatedly and got auto-**disabled** by the provider's circuit breaker. The silence is self-inflicted. Check the delivery log before you blame them.
- **"The provider has a duplicate-delivery bug."** No — **at-least-once delivery** is the stated contract, and duplicates are guaranteed, not a defect. The bug is your non-**idempotent** consumer. Fix the consumer, not the provider.
- **"The queue is delivering things out of order."** Webhooks never guaranteed order in the first place; **out-of-order delivery** is the normal condition. Blaming the queue leads you to "fix" ordering instead of making your writes order-independent, which is the real solution.
- **"The webhook handler is slow because of the network."** Usually it's slow because you're doing real work — a database write, an email, an API call — *synchronously inside the handler* instead of behind a **fast ack**. The network is a scapegoat for a synchronous **worker**-less design.
- **"Verification is blocking us, so the secret must be wrong."** A request that's rejected *before your code runs* — never appearing in your receive log — is a TLS, **SSRF allowlist**, WAF, or firewall block, not a signature problem. Confirm arrival before touching the secret.

## When to stop debugging

There is a moment in a live webhook incident where continuing to root-cause is the wrong call, and a staff engineer recognizes it: **when events are actively being lost or the endpoint is melting down, stabilize first and diagnose from evidence later.** Webhooks are unusually forgiving here — the delivery guarantee is your safety net. Because delivery is **at-least-once** with retries and a **dead-letter queue**, an event you can't process *right now* is usually still recoverable *later*, as long as you don't drop it on the floor.

So the mitigation-first moves are:

- **Stop the bleeding at the door.** If a retry storm is drowning your endpoint, get back to a **fast ack** immediately — accept the POST, durably persist the **raw body** and headers keyed by event ID, return 2xx, and process nothing inline. A dead-simple "buffer everything to durable storage and ack" handler ends the storm and loses zero events, buying you time to fix the real processing offline.
- **Roll back before you debug.** If a deploy broke verification or parsing, revert it rather than debugging forward in production. A verification bug that's rejecting live events is losing data every second; the fastest way to stop the loss is the previous known-good version, and you root-cause the bad one at your leisure.
- **Re-enable, then investigate.** If the endpoint was auto-disabled, get it healthy and re-enabled so new events flow, then work the backlog from the **delivery log** and **dead-letter queue**.

And while you stabilize, **preserve evidence** — this is what separates a clean recovery from a second incident:

- Snapshot the **raw bytes, headers, signature, and receive-time** of the failing deliveries to durable storage *before* you start changing config or secrets. Signatures are computed over exact bytes; mutate the environment and the failure becomes unreproducible forever.
- Note the provider's **delivery IDs and attempt timestamps** for the affected window, so you can later confirm exactly what was and wasn't delivered.
- Snapshot the **dead-letter queue** contents before replaying, so a botched **manual replay** doesn't destroy the record of what failed.

The judgment call: root-cause when the system is stable and events are safe; mitigate when they aren't. The delivery guarantee means you rarely have to trade the two off — stabilize, preserve, *then* find the bug.

## See also

- [Tools](./tools.md) — the instrument panel: which tool answers which question, and its blind spot.
- [Concepts — the route up](./concepts.md) — the 10-rung ladder from receiving your first POST to owning delivery contracts.
- [Rung 6 — Fast-Ack, Async Processing](./lessons/L06-fast-ack-async-processing.md) — the ack wall this whole playbook bisects on.
- [Rung 4 — Rejecting Replays](./lessons/L04-rejecting-replays.md) — freshness windows and the clock-skew failure mode.
- [Message Queues](../message-queues/_index.md) — the back room where post-ack work lives and dies.
- [Resilience & Failure Handling](../resilience-failure-handling/_index.md) — retries, backoff, circuit breakers, and dead-letters as a general discipline.
- [Incident Response](../incident-response/_index.md) — the mitigate-first, preserve-evidence muscle applied to any outage.
