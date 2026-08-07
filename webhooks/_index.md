# Webhooks

> Event notifications between systems, BOTH directions.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What Is a Webhook](./lessons/L01-what-is-a-webhook.md) | An event notification one system POSTs to another over HTTP — push instead of poll, the reverse API. |
| 2 | [Receiving Your First Webhook](./lessons/L02-receiving-your-first-webhook.md) | Stand up an endpoint that accepts the POST, parses the payload, and returns 200 — and know what a non-2xx signals. |
| 3 | [Verifying the Sender](./lessons/L03-verifying-the-sender.md) | An open URL is a hole; verify an HMAC signature over the raw body with a shared secret, in constant time. |
| 4 | [Rejecting Replays](./lessons/L04-rejecting-replays.md) | A valid signature you've already seen is an attack; reject stale timestamps and track seen event IDs. |
| 5 | [Handling Duplicates](./lessons/L05-handling-duplicates.md) | At-least-once delivery guarantees duplicates; dedupe on event ID and make downstream writes idempotent. |
| 6 | [Fast-Ack, Async Processing](./lessons/L06-fast-ack-async-processing.md) | Persist and acknowledge in milliseconds, then process off a queue, tolerating retries and out-of-order arrival. |
| 7 | [Becoming a Provider](./lessons/L07-becoming-a-provider.md) | Emit signed events to subscriber endpoints at-least-once, modeling subscriptions and per-endpoint secrets. |
| 8 | [Retry Budgets and Backoff](./lessons/L08-retry-budgets-and-backoff.md) | Retry failed deliveries with exponential backoff and jitter under a bounded budget, disabling chronically dead endpoints. |
| 9 | [Dead-Letter and Manual Replay](./lessons/L09-dead-letter-and-replay.md) | Route exhausted deliveries to a dead-letter store, build a manual replay tool, and expose per-delivery observability. |
| 10 | [Versioning and Delivery Contracts](./lessons/L10-versioning-and-delivery-contracts.md) | Treat the payload as a versioned contract, choose thin vs fat deliberately, and architect both sides end-to-end. |
