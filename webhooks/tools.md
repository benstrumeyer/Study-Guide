# Webhooks: Tools

> The staff engineer's instrument panel for events you can't trust and deliveries you can't guarantee — what each instrument tells you, and the one thing it never can.

Webhooks are two hard problems wearing one word: on the consumer side you receive requests from a party you don't control and can't trust, and on the provider side you push requests to endpoints you don't control and can't rely on. Almost every webhook instrument exists to answer one of two questions — *"what exactly crossed the wire?"* and *"where in the pipeline did this delivery die?"* The tutorials show you these tools once, happy-path. This page is how a staff engineer actually reaches for them when a delivery is on fire.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Delivery log** (provider-side) | Was the event *sent*, what status came back, how many attempts? | First move on any "missing event" or "why did it retry" report — provider side |
| **Receive log** (your own, at the door) | Did the POST *arrive*, and what did *we* return to it? | First move on any consumer-side "webhook not working" — before you touch code |
| **Tunnel to localhost** (ngrok-style) | What does the *real* provider send to *my laptop*? | Reproducing a verification or parsing bug against genuine provider bytes |
| **Capture proxy / request inspector** (mitmproxy, request-bin style) | What are the *exact raw bytes and headers* on the wire? | Any signature mismatch — the crypto is almost never the bug, the bytes are |
| **Signature recompute harness** (curl + HMAC script) | Given this raw body + secret, is *my* signature math right? | Isolating "wrong secret / wrong bytes" from "wrong algorithm" |
| **Dedupe store** (as a read surface) | Have we seen this event ID before, and what did we do with it? | Duplicate-processing reports; "it ran twice" |
| **Queue + DLQ** (as a read surface) | Did work get enqueued, is it stuck, did it die after retries? | Anything that fails *after* the 2xx ack |
| **Clock / NTP check** | How far is this host's clock from real time and from the signed timestamp? | Replay rejections that hit some hosts/regions and not others |

## Core tools, deeply

### The delivery log (provider side)

**What it is.** Every serious webhook provider keeps a per-delivery record: the event ID, the target endpoint, each delivery attempt with its timestamp, the HTTP status you returned (or the timeout), and often the response body you sent back. It is the provider's ground truth about what left their system and what came back.

**How a staff engineer uses it.** Not to confirm "it was sent" — to *read the shape of the failure*. One attempt with a 2xx means the provider believes it succeeded; if you didn't process it, the bug is entirely on your side of the ack. A cluster of attempts climbing through a backoff curve (1s, 2s, 4s…) with 5xx or timeout responses tells you your endpoint was reachable but unhealthy — and warns you an **endpoint disabling** circuit breaker is about to trip. Zero attempts means the event never matched a subscription, or the endpoint was already disabled. You read the log to decide *which side owns the bug* before you write a single line of code.

**Power move.** When a consumer swears "you never sent it," pull the delivery log, read them the attempt timestamps and the exact status codes *their* server returned. Nine times out of ten the log shows your attempts hitting a wall of 500s or timeouts — which means their endpoint failed and their provider (you) correctly retried, then disabled. The log converts a finger-pointing call into a five-minute fix.

**Blind spot.** The delivery log records *what the provider saw* — the status code came back, the connection closed. It cannot tell you what the consumer *did* with the payload after returning 200. Every fast-ack architecture deliberately returns 2xx before doing the real work, so a wall of green 200s in the delivery log is fully consistent with the consumer silently dropping every event on the floor after the ack. The log's green does not mean the work happened.

### The receive log at the door (consumer side)

**What it is.** Your own structured log line written the instant a request hits your endpoint — *before* verification, before parsing, before any business logic. It records that a POST arrived, from where, with which signature and timestamp headers, and — on the way out — exactly what status you returned.

**How a staff engineer uses it.** This is the tool that separates "the provider isn't sending" from "we're rejecting silently." If a request never appears here, the problem is upstream of your code entirely: DNS, TLS, a load balancer, an **SSRF allowlist**, a firewall, or a disabled subscription. If it appears but you returned a non-2xx, the problem is yours and the log tells you which stage rejected it. The discipline that pays off: log at the *door*, before the body parser can throw and bury the evidence in a framework 400 you never see.

**Power move.** Capture and durably persist the **raw body** and the signature headers at the door on every request, keyed by event ID — *especially* on failures. When a verification bug surfaces, you replay against the exact bytes that failed instead of trying to reproduce them. This single habit turns most "impossible, works-on-my-machine" signature bugs into a two-minute recompute.

**Blind spot.** The door log sees the request as your application received it — which is *after* any proxy, TLS terminator, or body-parsing middleware in front of you has had its hands on the bytes. If a reverse proxy re-chunked the body or a middleware parsed and re-serialized the JSON, the "raw" body you log may already differ from what the provider signed. The door is early, but it is not the wire.

### The tunnel to localhost

**What it is.** A tool like ngrok that gives your laptop a public HTTPS URL and forwards real inbound requests to a local port, so a real provider can deliver a real, real-signed event straight to code running under your debugger.

**How a staff engineer uses it.** To close the gap between synthetic test payloads and reality. Hand-rolled test fixtures are exactly where raw-body and encoding bugs *hide*, because you serialize them the way your code expects. A genuine delivery through a tunnel carries the provider's real byte ordering, real unicode escaping, real headers, and a real signature over all of it. You use it to reproduce the one thing fixtures can't: the provider's actual serialization.

**Power move.** Set a breakpoint *before* verification and inspect the request object live while a real signed event is paused mid-flight. You can compare the bytes you're about to hash against the signature header in the same debugger frame — the fastest way to catch a middleware that mutated the body before you got it.

**Blind spot.** The tunnel is not your production ingress. It bypasses your real load balancer, TLS terminator, WAF, and body-parsing middleware stack — the exact machinery most likely to be corrupting the raw body in prod. A signature that verifies perfectly through the tunnel and fails in production is *diagnostic*, not contradictory: it just proved the bug lives in the infrastructure the tunnel skipped.

### The capture proxy / request inspector

**What it is.** A man-in-the-middle capture (mitmproxy) or a hosted request-inspection endpoint that records the *complete* HTTP request — every header and the body's exact bytes — as it appeared on the wire, independent of your application.

**How a staff engineer uses it.** As the arbiter when your code and the provider disagree about what was sent. Because HMAC signatures are computed over the exact **raw body**, a single re-ordered JSON key, a changed unicode escape, or a stripped trailing newline breaks verification while the payload still looks "the same" to human eyes. The inspector shows you the bytes your own stack may already have mangled by the time your handler runs. You point the provider's subscription at the inspector, trigger the event, and read the ground truth.

**Power move.** Byte-diff the inspector's captured body against the body your handler logged at the door. Where they diverge is precisely the layer that broke your signature — proxy, terminator, or middleware — and you've localized an infuriating bug to one hop without touching crypto at all.

**Blind spot.** An inspector proves what was *received at that URL*. It cannot verify the signature *is valid* — only your secret can do that — and it cannot tell you whether the provider signed the pre-TLS or post-TLS bytes if a terminator sits between them. It shows you the bytes; it does not adjudicate the math.

### The dedupe store as a read surface

**What it is.** The **dedupe store** — the table or cache of seen event IDs and idempotency keys — read as an investigative surface rather than written to as a guard.

**How a staff engineer uses it.** When something "ran twice," you query the store for that event ID. Present with an earlier timestamp means your dedupe guard *saw* the duplicate and something processed it anyway — a **race**, or a check-then-act that isn't atomic. Absent means the guard never recorded the first delivery — you're writing to the store *after* the side effect instead of before, so a crash between them loses the record. Which of the two you see points at completely different fixes.

**Power move.** Add a unique constraint on the event ID at the database level and let a constraint violation *be* your duplicate detector, instead of a `SELECT` then `INSERT`. The store stops being a thing you can lose a race against — the database serializes it for you — and the read surface now shows you real collisions instead of phantom ones.

**Blind spot.** The dedupe store knows an ID was seen; it does not know whether the *downstream side effect* actually completed **idempotently**. An event marked "seen" whose worker died mid-write leaves the store confidently claiming "handled" over a half-finished job. Dedupe protects against repeats, not against partial failure.

### The queue and dead-letter store as read surfaces

**What it is.** Your **message queue**, its worker lag, and the **dead-letter queue** — inspected to trace what happened to work *after* the fast ack.

**How a staff engineer uses it.** The 2xx ack is a wall: everything before it is request handling, everything after is asynchronous processing, and these surfaces are your only window into the second half. Growing queue depth means workers can't keep up. Items in the DLQ mean processing failed repeatedly and gave up — and if nothing is watching the DLQ, those are events you've silently lost. You read depth, age, and DLQ arrivals to know whether the "back room" is keeping up with the "front door."

**Power move.** Alert on DLQ *arrival rate* and on the *age of the oldest un-acked message*, not just on queue depth. Depth is noisy and self-corrects; a nonzero DLQ arrival rate is always a real, silent failure that no one is otherwise going to notice until a customer does.

**Blind spot.** These surfaces see work that was *successfully enqueued*. If your fast-ack handler returned 200 but crashed before the `enqueue` committed — or enqueued to the wrong topic — the event vanishes into the gap between ack and queue, and the queue has no idea it ever existed. The queue can't report on messages it never received.

### The clock / NTP check

**What it is.** A plain check of how far the receiving host's clock has drifted from real time, and the delta between "now" and the **signed timestamp** in the payload.

**How a staff engineer uses it.** Replay rejection leans on a **freshness window**: a signed timestamp older than N minutes is refused as a possible **replay attack**. That logic silently assumes both clocks agree. When legitimate traffic gets rejected on *some* hosts, or *intermittently*, you check clock skew before you touch the verification code — a host whose NTP has drifted a few minutes will reject perfectly fresh events, and it'll look like a signature or provider bug.

**Power move.** Log the signed-timestamp-minus-server-time delta on every request as a metric. A histogram of that delta instantly separates a clock problem (a whole host's deltas shifted off zero) from an actual replay (a lone outlier far outside the window) — and it's the first graph you'll wish you had when replay rejections spike.

**Blind spot.** The clock check confirms *time* agrees; it says nothing about whether the timestamp was *signed* — an attacker who can forge the timestamp but not the signature is caught by the HMAC, not the clock, and vice versa. Freshness and authenticity are two different guarantees; this tool only speaks to one.

## Choosing under pressure

- **"A webhook isn't working" (consumer side).** Receive log *first* — did it even arrive? Arrival vs. no-arrival splits the entire problem space in half before you form a single theory. Only then look at the status you returned.
- **"Signature verification is failing."** Capture proxy or door-logged raw body *first*, not the crypto. In the overwhelming majority of cases the HMAC math is fine and something mutated the **raw body**. Recompute against the exact captured bytes before you suspect the algorithm or the secret.
- **"We processed the event twice."** Dedupe store first — was the duplicate seen-and-ignored, or never recorded? That single query tells you whether you're fighting a **race** (make the write atomic) or a missing guard (record before the side effect, not after).
- **"The provider stopped sending" (as a consumer) / "deliveries dried up" (as a provider).** Delivery log first. Either you'll see attempts hammering a wall of 5xx (your endpoint failed and got auto-disabled by the circuit breaker — your fault) or zero attempts (subscription, allowlist, or filter problem). Don't assume silence means the other side is broken.

## Setup that pays rent

The incident is not the time to add logging. Instrument these *before* you need them, because every one of them is something you cannot reconstruct after the fact:

- **Durably capture the raw body, headers, signature, and receive-time of every inbound webhook, keyed by event ID — including and especially failures.** This is the single highest-leverage investment. Signatures are computed over exact bytes; if you didn't save the bytes, a verification bug is unreproducible. Save them and it's a two-minute recompute.
- **Log the signed-timestamp-vs-server-clock delta as a metric on every request.** Costs nothing at steady state, and it's the graph that turns a baffling intermittent replay-rejection into an obvious NTP problem.
- **Alert on DLQ arrival rate and oldest-message age, not just queue depth.** A silent dead-letter is the classic way to lose events for weeks. Make arrivals page someone.
- **Emit and log the event ID and event type at the door**, so every downstream log line — verification, dedupe, enqueue, worker — can be grepped by event ID into a single timeline. Correlating a delivery across the ack boundary is nearly impossible without a shared key threaded through from the first millisecond.
- **On the provider side, keep the per-delivery log queryable by both endpoint and event ID, and expose it to consumers.** The **delivery observability** you give consumers is the difference between "open a support ticket" and "they self-serve the diagnosis" — and it's the same log *you'll* need during an outage.
- **Know your provider's delivery timeout and put a hard latency budget on your handler well under it.** If in-handler work can approach the **delivery timeout**, you're one slow dependency away from a retry storm. Decide the budget in calm times; you won't get to during the storm.

For the failure modes these instruments help you corner, see [the debugging playbook](./debug.md). For the vocabulary — **raw body**, **freshness window**, **fast ack**, **dead-letter queue** — see [the dictionary](./dictionary.md) and [the concepts ladder](./concepts.md).
