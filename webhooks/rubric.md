# Webhooks — Rate Yourself 1-10

Event notifications between systems, in **both** directions: as a **consumer** receiving them safely, and as a **provider** delivering them reliably. Read each level's descriptors and find the highest one where every line is honestly true of you without looking it up.

---

### Level 1 — Webhooks 101
- You can explain what a webhook is: an HTTP POST one system sends another when an event happens.
- You can contrast push (webhook) vs poll (you repeatedly asking "anything new?") and say why push is cheaper and fresher.
- You can name three real-world webhooks (a payment succeeded, a PR was opened, a message was sent).

### Level 2 — Receiving the POST
- You can stand up an HTTP endpoint that accepts a POST, parses the JSON body, and returns 200.
- You know that returning a non-2xx tells the sender "I failed — retry me," and you don't do that by accident.
- You can read a payload and pull out the event type and the relevant object from it.

### Level 3 — Verifying the Sender
- You can explain why an unauthenticated webhook URL is a hole: anyone who learns it can POST forged events.
- You can verify an HMAC signature over the **raw** request body using a shared signing secret.
- You know to compare signatures in constant time and to verify against the exact bytes received, not a re-serialized object.

### Level 4 — Rejecting Replays
- You can explain a replay attack: a valid, correctly-signed request captured and re-sent.
- You verify a signed timestamp and reject deliveries outside a freshness window (e.g. 5 minutes).
- You understand why signature verification alone does not stop replay, and what a nonce / seen-ID set adds.

### Level 5 — Handling Duplicates
- You can explain why "at-least-once" delivery means you **will** eventually receive the same event twice.
- You dedupe on a stable event ID and make the downstream write idempotent, so processing twice equals processing once.
- You don't confuse replay protection (security) with idempotency (correctness) — you know you need both.

### Level 6 — Fast-Ack, Async Work
- You return 2xx within milliseconds by persisting the raw event and acknowledging, then doing the real work off a queue.
- You can explain why doing slow work inside the handler causes timeouts, spurious retries, and duplicate storms.
- You design processing that tolerates events arriving out of order and never trusts delivery order for correctness.

### Level 7 — Becoming a Provider
- You can emit signed webhooks to subscriber endpoints when events occur, with the same signature scheme you'd want to consume.
- You can model subscriptions: which endpoint wants which event types, with per-endpoint secrets.
- You commit to at-least-once from the sending side and know that means your consumers must dedupe.

### Level 8 — Retry Budgets
- You retry failed deliveries with exponential backoff plus jitter, not a tight loop.
- You cap effort with a bounded attempt/time budget so one dead endpoint can't consume your delivery capacity forever.
- You auto-disable chronically failing endpoints and can defend timeout, attempt-count, and SSRF-allowlist choices.

### Level 9 — Dead-Letter & Replay
- You route exhausted deliveries to a dead-letter store instead of dropping them, so nothing is silently lost.
- You have (or can build) a manual replay tool that re-sends a specific event or a range to a specific endpoint.
- You expose per-delivery observability — attempts, response codes, latency, next-retry — that a consumer can self-serve to debug.

### Level 10 — Delivery Contracts
- You treat the payload shape as a versioned public contract and can evolve it (new version, dual-ship, deprecate) without breaking consumers.
- You decide deliberately between thin payloads (notification + fetch) and fat payloads (event-carried state), and can defend the tradeoff.
- You can architect a webhook system end-to-end for both sides — signing, retries, ordering guarantees you will and won't make, DLQ, versioning — and explain every choice.
