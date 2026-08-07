# Webhooks — The Route Up

The endpoint every integration needs and most build unsafely. This ladder climbs the **consumer** side first (rungs 1-6: receive, verify, and process events you cannot trust), then crosses over to the **provider** side (rungs 7-10: deliver events reliably and evolve them without breaking anyone). Each rung assumes only the rungs below it.

---

### Rung 1 — Webhooks 101
**Concept cluster:** What a webhook is; event notifications over HTTP POST; push vs poll; the reverse-API mental model; common examples.
**Handle:** *"Don't call us — we'll call you."*
[Lesson →](./lessons/L01-what-is-a-webhook.md)

### Rung 2 — Receiving the POST
**Concept cluster:** Standing up an endpoint; parsing the JSON payload; event type + object; the 2xx acknowledgment and what a non-2xx signals to the sender.
**Handle:** *"It's just a URL that answers the door and says 200."*
[Lesson →](./lessons/L02-receiving-your-first-webhook.md)

### Rung 3 — Verifying the Sender
**Concept cluster:** The open-URL threat; HMAC signatures over the raw body; shared signing secret; constant-time comparison; verifying exact received bytes.
**Handle:** *"Anyone can POST to your URL — make them prove it was them."*
[Lesson →](./lessons/L03-verifying-the-sender.md)

### Rung 4 — Rejecting Replays
**Concept cluster:** Replay attacks; signed timestamps and freshness windows; why a valid signature isn't enough; nonces and seen-ID sets.
**Handle:** *"A valid signature you've already seen is an attack."*
[Lesson →](./lessons/L04-rejecting-replays.md)

### Rung 5 — Handling Duplicates
**Concept cluster:** At-least-once means duplicates; dedupe on event ID; idempotent writes; idempotency vs replay protection.
**Handle:** *"At-least-once means you WILL get it twice — make twice equal once."*
[Lesson →](./lessons/L05-handling-duplicates.md)

### Rung 6 — Fast-Ack, Async Work
**Concept cluster:** Persist-then-ack in milliseconds; offloading real work to a queue and workers; why in-handler work causes timeouts and retry storms; tolerating out-of-order delivery.
**Handle:** *"Answer the door fast, then do the work in the back room."*
[Lesson →](./lessons/L06-fast-ack-async-processing.md)

### Rung 7 — Becoming a Provider
**Concept cluster:** Emitting signed events; subscription and endpoint modeling; per-endpoint secrets; committing to at-least-once on the sending side.
**Handle:** *"Now you're the one making the call."*
[Lesson →](./lessons/L07-becoming-a-provider.md)

### Rung 8 — Retry Budgets
**Concept cluster:** Exponential backoff with jitter; bounded attempt/time budgets; delivery timeouts; auto-disabling dead endpoints; SSRF allowlists.
**Handle:** *"A dead endpoint should cost you a bounded amount and no more."*
[Lesson →](./lessons/L08-retry-budgets-and-backoff.md)

### Rung 9 — Dead-Letter & Replay
**Concept cluster:** Dead-letter store for exhausted deliveries; manual replay tooling; per-delivery logs; delivery observability the consumer can self-serve.
**Handle:** *"Every undelivered event stays recoverable, and every delivery stays visible."*
[Lesson →](./lessons/L09-dead-letter-and-replay.md)

### Rung 10 — Delivery Contracts
**Concept cluster:** Payload as versioned contract; thin (notification) vs fat (event-carried state) payloads; ordering guarantees you will and won't make; end-to-end architecture judgment for both sides.
**Handle:** *"Your payload shape is a promise; delivery order is not."*
[Lesson →](./lessons/L10-versioning-and-delivery-contracts.md)
