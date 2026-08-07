# Batch endpoints & long-running operations

> Send N items in one request, get back N independent outcomes — and when the work is too slow for a synchronous response, accept the job immediately and poll for the result.

## Intuition

**Batch:** Think of a bank teller processing a stack of deposit slips. She doesn't refuse the whole stack if one slip has an illegible amount. She works through each slip, stamps it "OK" or "REJECTED," and hands the whole set back to you at once — a per-item outcome, not an all-or-nothing verdict.

**Long-running operation (LRO):** Think of ordering a custom piece of furniture. The shop doesn't make you stand at the counter for six weeks waiting. They hand you a ticket with a job number and say "come back later, or call us." You poll periodically. When it's ready you get the result; if something went wrong you get a clear error — not a timeout.

## What's actually happening

### Batch + partial failure

A naive batch endpoint returns 200 if the request was valid, or 400 if the whole payload was malformed — but what do you return when *some* items succeed and others fail? Three designs exist:

1. **All-or-nothing (transactional):** fail the whole request if any item fails. Simple, but often wrong — you'd lose five good items because of one bad one.
2. **First-failure abort:** process in order, stop at the first error. Predictable but wasteful.
3. **Best-effort (partial failure):** process every item independently, return a result *per item*. The HTTP status code signals the aggregate outcome: `200` (all ok), `207 Multi-Status` (mixed), `422` (all failed).

HTTP 207 is the right tool for mixed outcomes. Each item in the `results` array carries its own status. Errors use **RFC 7807** ("Problem Details for HTTP APIs") — a standard JSON shape with `type` (a URI), `title`, and `detail` — so clients can machine-read errors without string-matching messages.

### Long-running operations (LRO)

Some work simply can't finish in the 30-second HTTP timeout: report generation, video transcoding, large exports, machine learning inference. The pattern:

1. **`POST /resource` → `202 Accepted`** — the server acknowledges the request, creates a job record, kicks off async work, and immediately returns a `jobId` and a `pollUrl`. Nothing blocks.
2. **`GET /jobs/:id` → job state** — the client polls this endpoint. The response includes `status` (`pending → running → done | failed`), a `progress` percentage, and eventually either a `result` or an `error`.
3. **Client backs off** — well-behaved clients use exponential backoff or server-sent `Retry-After` headers rather than hammering at 10 req/s.

The `202` status code is the key signal: "I got your request, I'm working on it, come back later." It's not an error; it's a deliberate handoff.

## Walkthrough

The PoC is split into two tabs.

### Batch tab

The textarea holds items in `id,amount` CSV format. The server's `POST /batch` route:

1. Validates the whole body (must have 1–20 items) with Zod — a malformed body returns `400` with RFC 7807 shape before any item is processed.
2. Maps over each item independently. Two failure conditions are demonstrated:
   - **Negative amount** → RFC 7807 error `negative-amount`
   - **ID starts with `fail`** → RFC 7807 error `blocked-id` (simulating a fraud filter)
3. Returns `207` if there's a mix, `200` if all succeed, `422` if all fail.

The UI surfaces the HTTP status code prominently — noticing `207` vs `200` is the whole lesson. Failed items expand into their RFC 7807 `type` and `detail` fields in the collapsible "RFC 7807 error details" section. The default textarea starts with a mix of good items, one `fail_` id, and one negative amount so you see `207` right away.

Retry semantics: in a real system, the client would re-submit only the failed item IDs in a follow-up batch. The successful items are already committed — re-sending them would require idempotency keys (see L04).

### LRO tab

`POST /export` starts a simulated export job. The server returns `202` with a `pollUrl` instantly. In the background, `runJob()` fires five `setTimeout` ticks 400 ms apart, advancing `progress` from 0 → 100 and flipping `status` to `done` (or `failed` — ~20% chance, to show the error path).

The client polls `GET /jobs` every 600 ms (via `setInterval`) and re-renders the job list. Each job card shows a live progress bar while running, then the file URL and size when done, or the error message when failed. You can launch multiple export jobs simultaneously and watch them race to completion.

The `GET /jobs/:jobId` endpoint is the canonical poll target — the `pollUrl` in the `202` response points here. The `GET /jobs` list endpoint is a convenience for the UI to show history.

## Tools

- **Fastify** — HTTP server; routes are `POST /batch`, `POST /export`, `GET /jobs/:jobId`, `GET /jobs`, `POST /reset`. Each route is isolated — no shared mutable state between batch and LRO paths.
- **Zod** — validates and types both `BatchBody` (array of `{id, amount}`) and `ExportBody` (`{format, rows}`); rejects bad payloads at the boundary before any business logic runs.
- **`setTimeout` (simulated async work)** — stands in for a real job queue (BullMQ, AWS SQS, etc.). In production, replace `runJob` with an enqueue to a durable worker; the poll API stays identical.
- **`Map<jobId, Job>` (in-process state)** — stores job records for the demo; in production this would be a DB table (Postgres, Redis) so jobs survive restarts and can be queried across instances.
- **Chrome DevTools → Network tab** — watch the `POST /export` return `202` in under 1 ms, then observe the stream of `GET /jobs` poll requests; confirm `content-type: application/json` and inspect the growing `progress` field across responses.
- **curl / HTTPie** — reproduce the LRO flow from the terminal: `curl -X POST .../export -d '{"format":"csv","rows":100}'` → grab `jobId` → `curl .../jobs/<id>` until `status === "done"`.
- **Postman / `.http` files** — save the batch payload with mixed items to re-run partial-failure scenarios during development; also useful for verifying the RFC 7807 error shapes match your client's parser.
- **RFC 7807 spec** — `application/problem+json` — the standard the error objects follow. Every error has a `type` (URI), `title` (human-readable), and `detail` (instance-specific). Machine-readable without brittle string matching.
