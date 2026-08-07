# Rejecting Replays
> A valid signature you've already seen is an attack, not a delivery — reject stale timestamps and track seen event IDs.

**Tier:** 4/10 - Rejecting Replays | **Lesson handle:** `rejecting-replays`

## Intuition

Picture a cashier who accepts any check with a real signature on it. Looks solid — until someone photocopies a check you already cashed and hands it back to the same cashier next week. The signature is genuine. The bank's ink is genuine. And the cashier pays out twice for one transaction.

That's the gap left by lesson 3. You verify the HMAC and confirm the sender knows the shared secret — but the HMAC says nothing about *when* this request was made or *whether you've processed it before*. An attacker who intercepts one valid, signed webhook (from a compromised proxy, a leaked log file, a network capture, a malicious browser extension on a shared machine, or simply your own retry logs) can fire that exact same HTTP request at your endpoint again, tomorrow, or a hundred times a second, and your signature check will wave every copy through. This is a **replay attack**, and it's distinct from the delivery-layer duplicates you'll handle in lesson 5. Duplicates come from *your provider* retrying honestly. Replays come from *someone else* resending on purpose. You need two different defenses because they solve two different problems, and this lesson is about the one that matters for security, not just correctness.

The fix has two independent layers, and you need both:

1. **Timestamp freshness** — reject requests whose claimed signing time is too far in the past (or future). This shrinks the window during which a captured request is useful to a replayer.
2. **Event ID tracking** — remember every event ID you've already accepted, and reject exact repeats. This closes the window entirely, for as long as your memory lasts.

Neither one alone is sufficient. Skip ahead and see why.

## What's actually happening

### Why the signature alone doesn't stop replays

An HMAC signature is a function of the payload and the secret: `signature = HMAC(secret, payload)`. That's it. If the payload is byte-identical, the signature is byte-identical, every single time, forever. There's no clock baked into the math. So the very same signed request — headers, body, signature and all — remains "valid" a year from now, exactly as valid as the moment it was first sent. Verifying the signature only proves *the payload wasn't tampered with* and *the sender knew the secret*. It proves nothing about *freshness* or *uniqueness*.

This is why every serious webhook provider — Stripe, GitHub, Slack, Shopify — includes a timestamp in the signed payload, not just the body. The timestamp becomes part of what gets signed, so an attacker can't just swap in a fresher timestamp without breaking the signature (they don't have the secret). Typically the scheme looks like:

```
signed_payload = "{timestamp}.{raw_body}"
signature = HMAC-SHA256(secret, signed_payload)
```

The header sent alongside it carries both pieces, something like `t=1737830400,v1=5257a869...`. Your job as the receiver is to pull the timestamp back out, check it against your own clock, and only then verify the signature over the reconstructed `timestamp.body` string.

### Layer 1 — timestamp freshness

The rule: compute `abs(now - claimed_timestamp)`. If it exceeds your **tolerance window** — a common choice is around 5 minutes — reject with 400, before you even touch the signature.

Order matters here more than it looks like it should. Check the timestamp *before* doing the expensive constant-time HMAC comparison. Why: if you verify the signature first, you leave open a resource path where an attacker floods you with old-but-correctly-signed payloads and forces full crypto work on every one. Timestamp check is a single subtraction and comparison — reject the cheap way first, spend the crypto only on requests that already look fresh. This also fails closed correctly: a payload with a garbled or missing timestamp should be rejected as stale, not treated as "no timestamp = no problem."

Two failure directions to catch, not just one:
- **Too old** — the classic replay case. A request signed two hours ago showing up now.
- **Too far in the future** — a clock-skew smell, or a crafted payload trying to buy itself a long freshness runway before your window is checked again. Reject both directions.

Pick the tolerance window as a genuine tradeoff, not a default you copy-paste:

| Window | Pro | Con |
|---|---|---|
| Very tight (~1 min) | Smallest replay surface | Punishes legitimate clock drift, slow networks, provider-side queuing delays |
| Moderate (~5 min) | Common middle ground; absorbs normal clock skew and queue latency | Still a meaningful window if an event ID leaks and gets replayed within it |
| Loose (~1 hour+) | Very forgiving of misconfigured clocks | Barely narrows the replay window at all — nearly as bad as no check |

There's no universally correct number — it's a judgment call balancing your infrastructure's realistic clock skew against how much replay exposure you're willing to tolerate. What's not a judgment call: you must run NTP or equivalent time sync on your receiving servers, or your own clock drift will start rejecting legitimate webhooks.

> **Common misconception:** "A tight timestamp window makes event ID tracking unnecessary." No — a 5-minute window is still 300 seconds during which a captured request can be replayed freely, and freely means *as many times as the attacker wants*, not once. Timestamp checking narrows the attack window; it does not deduplicate anything inside that window. You still need layer 2.

### Layer 2 — event ID tracking

Every well-designed webhook payload carries a unique event ID (`evt_1a2b3c`, a UUID, whatever the provider mints). Layer 2 is simple to state: before processing, check whether you've already accepted this event ID. If yes, reject or no-op. If no, record it and proceed.

The mechanics:
- Maintain a **seen-events store** — a database table, a Redis set, anything with fast lookups and durability across restarts. An in-memory `Set` in your process is not durable and will forget everything on deploy; don't use it for anything beyond a local dev shortcut.
- On receipt: look up the event ID. Found → this is a replay (or a duplicate — same mechanism, see the note below) → return 200 without reprocessing, or 409, depending on what you want the sender to see. Not found → insert the ID, then proceed to process.
- The insert must happen with real concurrency safety. Two copies of the same request arriving within milliseconds of each other (a replay racing the original, or two workers picking up the same queued job) must not both slip through a "check then insert" gap. Use a unique constraint on the event ID column and let the second insert fail, or use an atomic `SETNX`-style operation in a key-value store. A naive `SELECT ... then INSERT ...` has a race window; a unique index does not.
- **Retention has to be finite.** You cannot keep every event ID forever — that's an unbounded table. Tie retention to something meaningful: your timestamp tolerance window (if a request can't pass the freshness check after 5 minutes anyway, you don't need to remember its ID after, say, 24 hours for safety margin) or a fixed TTL that's comfortably longer than any legitimate retry period your provider uses. A Redis key with `EX 86400` (expire in 24 hours) is a common, simple choice. Whatever you pick, write it down — future-you debugging "why did this event get silently dropped" will want to know the TTL existed.

### Why you need both layers together

Timestamp checking alone: replays inside the window are wide open — an attacker can hammer you as many times as they want as long as they act within the tolerance.

Event ID tracking alone, no timestamp check: this is subtly worse than it sounds. Without a bounded time window, you have no principled way to expire seen-event records — you'd need to store every event ID *forever* to guarantee replay protection, since a captured request could resurface next year. That's an unbounded, ever-growing store, and it's exactly the kind of thing that quietly becomes an operational fire six months in.

Together: timestamp freshness gives you a bounded, honest reason to expire the seen-events store. Event ID tracking closes the gap *inside* that window that timestamp checking leaves open. Neither one is a substitute for the other — they cover different attack shapes, and dropping either one leaves a real hole, not a theoretical one.

```mermaid
flowchart TD
    A[Incoming webhook POST] --> B{Timestamp within<br/>tolerance window?}
    B -- No, too old or too future --> R1[Reject 400<br/>stale timestamp]
    B -- Yes --> C{HMAC signature valid?<br/>constant-time compare}
    C -- No --> R2[Reject 401<br/>bad signature]
    C -- Yes --> D{Event ID already<br/>in seen-events store?}
    D -- Yes --> R3[Reject / no-op<br/>replay or duplicate]
    D -- No --> E[Record event ID]
    E --> F[Accept and process]
```
**Takeaway: cheap, stateless checks run first — timestamp, then signature — before you ever touch the stateful seen-events store, so garbage requests get rejected before they cost you a database round trip.**

Notice the order in the diagram: timestamp before signature before event ID lookup. This is a deliberate defense-in-depth ordering, cheapest and least stateful checks first, so a flood of junk requests gets turned away before it reaches your database at all.

## The workflow (copy this)

1. **Extract the timestamp and signature from the header**, not the body. Providers put these in a header like `X-Signature-Timestamp` and `X-Signature` (naming varies) precisely so you can check freshness before parsing JSON.
2. **Check `abs(now - timestamp) <= tolerance`.** Reject immediately (400) on failure, both directions (too old, too far future). Do this before any crypto work.
3. **Reconstruct the signed string** exactly as the provider signed it — usually `f"{timestamp}.{raw_body}"` — and run your constant-time HMAC verification from lesson 3 against it.
4. **Extract the event ID** from the verified payload.
5. **Atomically check-and-insert the event ID** into your seen-events store (unique constraint or `SETNX`, not check-then-insert).
   - If insert fails because the ID already exists → this is a replay or duplicate. Return 200 (or your provider's expected ack) without reprocessing. Do not error loudly — this is expected traffic, not a bug.
   - If insert succeeds → proceed to process the event.
6. **Set a TTL or cleanup job** on the seen-events store tied to a multiple of your timestamp tolerance (or your provider's documented max retry window, whichever is longer) — never unbounded, never "keep forever."
7. **Log rejections separately from successes**, tagged with the reason (`stale_timestamp` vs `duplicate_event_id` vs `bad_signature`). You will want to tell these apart later when something looks wrong.

## Produce the artifact

Take your webhook receiver from lesson 3 (the one doing HMAC verification) and extend it with both layers. Concretely, produce:

- A modified handler that, in order: pulls `timestamp` and `signature` from headers, checks freshness against a tolerance constant you define at the top of the file (make it a named constant, not a magic number buried in an `if`), then runs the existing signature verification against the reconstructed `timestamp.body` string.
- A seen-events store — a real one, not an in-memory `Set`. If you don't have a database handy, use SQLite with a single table: `event_id TEXT PRIMARY KEY, received_at INTEGER`. The primary key *is* your atomic uniqueness guarantee — let the insert throw on collision and catch that specific error to detect a replay.
- A small cleanup routine (can be a scheduled job, or a `DELETE WHERE received_at < now - retention_seconds` you run manually for now) that proves you thought about retention rather than letting the table grow forever.
- A test harness that fires: (a) one legitimate fresh request → 200, processed once; (b) the exact same request replayed immediately → 200, but *not* reprocessed (prove this with a counter or log line that only increments on real processing); (c) the same request replayed with the timestamp still fresh but a fabricated new event ID → correctly treated as a *new* event, not a replay, since IDs differ (this proves your event-ID check is doing real work, not accidentally deduping on payload hash); (d) a request with a timestamp from six hours ago and an otherwise-valid signature → rejected at the timestamp check, never reaches signature verification (prove this with a log line or a mock that records whether the HMAC function was even called).

That last case (d) is the one worth actually verifying, not assuming. It's easy to write a timestamp check that "looks" like it runs first in the code but doesn't actually short-circuit before the expensive path. Prove it with evidence, not code-reading.

## Pitfalls

- **Checking the signature before the timestamp.** Reverses the cheap-check-first ordering and opens a resource-exhaustion path where attackers force full crypto work with stale, pre-captured payloads.
- **Using check-then-insert instead of an atomic insert for event IDs.** A `SELECT` followed by an `INSERT` has a race window. Two near-simultaneous requests (a real replay attempt, or just two workers) can both pass the `SELECT` before either `INSERT` lands. Use a unique constraint or an atomic primitive.
- **Storing seen-event IDs in process memory.** They vanish on every deploy, crash, or restart — exactly when you need them most, since restarts are also when queued retries tend to surge.
- **No TTL / retention policy at all.** The seen-events table becomes an unbounded, ever-growing liability. Decide the retention rule up front and write it down.
- **Deriving your own "uniqueness" key from a hash of the payload instead of using the provider's event ID.** If the provider legitimately resends the same logical event with a slightly different envelope (rare, but happens with some retry implementations), a payload-hash key silently breaks. Trust the provider's ID field; that's what it's for.
- **A tolerance window so loose it defeats the point** (multi-hour, "just in case"). If your infrastructure has that much realistic clock skew, fix the clock skew — don't launder it through the tolerance window.
- **Conflating replay rejection with error responses.** A replayed or duplicate event is *expected*, not exceptional. Returning a 500, alerting on-call, or logging it as an error will train your team to ignore real duplicate-storm signals, and worse, may cause your provider to interpret the "error" as delivery failure and retry again, generating more of the very "duplicates" you were trying to suppress.
- **Forgetting the future-skew direction.** Teams reflexively check "is this too old" and forget "is this suspiciously far in the future," which is just as valid a rejection case and can indicate a forged timestamp.

## Terms used

- **Replay attack** — resending a previously valid, correctly signed request to trick a receiver into processing it again, without needing to break the signature.
- **Timestamp freshness / tolerance window** — the maximum allowed difference between the current time and a request's claimed signing time before it's rejected as stale.
- **Clock skew** — the natural drift between two systems' clocks; a source of false-positive rejections if your tolerance window is too tight or your servers aren't time-synced.
- **Event ID** — a unique identifier the provider assigns to each logical event, used as the dedup key (distinct from the HTTP request itself, which could theoretically be resent verbatim).
- **Seen-events store** — the durable, queryable record of event IDs you've already accepted, used to detect replays and duplicates.
- **Idempotency key** — a closely related concept from lesson 5; the event ID often *serves as* the idempotency key, but idempotency is about safe reprocessing of downstream side effects, while replay rejection here is about refusing to process at all.
- **Constant-time comparison** — comparing two strings (like signatures) in a way that takes the same amount of time regardless of where they first differ, preventing timing-based signature-guessing attacks. Covered fully in lesson 3; still relevant here because it's the step you must not let attackers force repeatedly with stale payloads.

## Going deeper

The timestamp-plus-signature pattern (`t=...,v1=...`) described here mirrors the shape used by major providers' documented webhook security guides — read your specific provider's docs for their exact header names and tolerance defaults rather than assuming the numbers in this lesson, since providers vary and sometimes change their defaults.

Also worth exploring once this lesson is solid: nonce-based replay protection (used more in API-signing contexts than webhooks) as an alternative to timestamp+ID that some systems use instead; and how idempotency keys in outbound API design (the flip side — *you* calling someone else's API safely) borrow the exact same "seen it before, atomic check-and-insert" pattern you just built here. That symmetry is worth noticing: replay rejection as a receiver and idempotent request design as a caller are the same primitive pointed in opposite directions.

## Check yourself

1. Why doesn't a valid HMAC signature alone prove a request isn't a replay?
2. You set your timestamp tolerance window to 24 hours "to be safe." What did you actually lose by doing that?
3. Why must the event-ID check-and-insert be atomic rather than a `SELECT` followed by an `INSERT`?
4. If you have event ID tracking with a durable store, do you still need the timestamp check? Why?
5. Why check the timestamp before verifying the signature, rather than the other way around?

<details><summary>Answers</summary>

1. An HMAC signature is a deterministic function of the payload and secret only — it contains no notion of time or "have I seen this before." A byte-identical request produces a byte-identical, forever-valid signature, so replaying the exact same signed request passes verification every time.
2. You gutted the entire purpose of the tolerance window. A 24-hour window means a captured request stays replayable for a full day, and it also forces your seen-events retention to be at least that long just to stay consistent — you got almost none of the security benefit while keeping most of the storage cost.
3. Two near-simultaneous requests for the same event ID can both pass a `SELECT` check before either `INSERT` completes, letting both through. An atomic operation (unique constraint, `SETNX`) makes the check-and-claim a single indivisible step so only one can win.
4. Yes. Without a timestamp check, you have no principled, safe way to expire the seen-events store — a captured request could resurface a year later, so you'd need to retain every event ID forever to stay protected. The timestamp check is what lets you bound retention.
5. Timestamp checking is cheap (a subtraction and comparison) and stateless. Signature verification is comparatively expensive constant-time crypto. Checking timestamp first rejects stale garbage before spending crypto cycles on it, closing off a resource-exhaustion angle where attackers flood you with old, correctly-signed payloads.

</details>

## TL;DR

- A valid HMAC signature only proves integrity and sender knowledge — it has no concept of time or repetition, so it does not stop replays on its own.
- Layer 1: check the timestamp embedded in the signed payload against a tolerance window (both too-old and too-future), before doing any signature crypto.
- Layer 2: track seen event IDs in a durable store with atomic check-and-insert (unique constraint or `SETNX`), and reject/no-op on repeats.
- Order matters: timestamp check → signature verification → event ID check, cheapest and stateless first.
- Retention on the seen-events store must be finite, tied to your tolerance window or provider's max retry period — never unbounded.
- Timestamp checking alone leaves the whole tolerance window open to unlimited replays; event-ID tracking alone forces unbounded storage. You need both.
- Treat rejected replays/duplicates as expected traffic (200/409, quiet log), not as errors — don't let them trigger alerts or retries.
- This lesson is about rejecting malicious or leaked-request replays; lesson 5 covers the related but distinct problem of honest at-least-once delivery duplicates.
