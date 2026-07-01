# Realtime delivery

> Four ways to get server events to a client — polling, SSE, WebSockets, and webhooks — each with a different tradeoff, plus a rate limiter to protect the server and a contract-test gate to keep a 5-year-old API alive.

## Intuition

Imagine a stock ticker on the wall of a trading floor. You have four ways to know when the price changes:

1. **Polling** — you walk up to the board every 30 seconds and read the number. Simple, but you're late by up to 30 s and you're doing the walking even when nothing changed.
2. **SSE (Server-Sent Events)** — you plug in a radio receiver. The board broadcasts every change over your single channel; you just listen. One direction only, but no wasted trips.
3. **WebSockets** — you and the board both get a telephone handset on a persistent two-way line. Either side can speak at any time. More overhead to set up, necessary when the client also needs to send high-frequency data.
4. **Webhooks** — instead of listening yourself, you leave the board your home address. It mails you a letter when the price changes. Works across the internet, fire-and-forget, but delivery isn't guaranteed without retries.

The rate limiter is the bouncer at the door: you get 10 free entries per second; show up an 11th time and you wait.

The contract test is the photo you took of the board on day one. Before every deployment, a CI job holds up the photo and compares it to the current board. If a column has been renamed or removed, the build fails — you can't ship something that will break every client who is already listening.

## What's actually happening

### Transport mechanics

**Polling (`GET /poll?after=<seq>`)** — the client keeps a cursor (`lastSeq`). Each request asks "give me everything after seq N." The server returns a slice of its ring buffer. The client updates its cursor and waits a fixed interval. Simple to implement behind any HTTP load balancer. Latency is bounded by the interval, not by the speed of events.

**SSE (`GET /sse`)** — HTTP/1.1 response that never ends. The server sets `Content-Type: text/event-stream` and flushes headers immediately. After that, it writes `data: <json>\n\n` lines whenever a new event arrives. The browser's `EventSource` API parses these lines and fires `message` events. The connection is unidirectional (server → client) and works through most corporate firewalls because it is standard HTTP. On reconnect the browser sends `Last-Event-ID` so the server can replay missed events.

**WebSockets** — a protocol upgrade over TCP. After the HTTP handshake (`Upgrade: websocket`), both sides get a framed, bidirectional, full-duplex channel. Lower overhead per message than SSE (no HTTP headers per event), required when clients send frequent messages back (chat, multiplayer games). Needs careful proxy/load-balancer configuration (`Connection: upgrade`). This PoC notes the WS endpoint but the shell does not guarantee the `@fastify/websocket` plugin is loaded — it degrades gracefully to a `/ws-info` explanation endpoint.

**Webhooks** — the server makes an outbound HTTP POST to the client's URL on each event. Reverses the client/server relationship; the consumer registers an endpoint. Reliable cross-network delivery requires retries with exponential backoff and signature verification (shared secret in `X-Webhook-Signature`). Not demoed here as a live transport (it would need a public ingress), but the concept applies to all event-driven integrations.

### Rate limiting — token bucket

The server gives each IP a bucket of 10 tokens. Each request consumes one token. The bucket refills at 10 tokens per second. If a request arrives when the bucket is empty, the server returns `429 Too Many Requests` with a `Retry-After: 1` header. This is more bursty-friendly than a rigid "10 req per second window" — a client that was idle for 5 s has 10 tokens ready to spend at once. In production you'd use Redis so the bucket is shared across server instances.

### Contract testing — breaking vs safe changes

An API contract is the promise your server makes to all consumers. Once clients depend on it, you can only change it safely by following Postel's Law extended over time: **be liberal in what you accept, be conservative in what you remove.**

Rules for the event schema `{seq, ts, type, payload}`:

| Change | Breaking? | Why |
|---|---|---|
| Remove a required field | Yes | Consumers crash on undefined |
| Rename a field | Yes | Same as remove + add |
| Narrow a type (`object → {price:number}`) | Yes | Alert payloads no longer validate |
| Add a required field | Yes | Old producers don't send it |
| Add an optional field | No | Consumers ignore unknown keys |
| Widen a type (`enum → string`) | No | Existing values still valid |

A contract test snapshot-tests the schema before a deploy. If the diff contains any breaking rule, the CI gate fails and the deploy is blocked. This is the "5-year evolution" skill: ship changes without breaking anything that worked last year.

## Walkthrough

A Fastify server (`server.ts`) runs a background ticker that emits a simulated price event every 2 seconds into an in-process ring buffer (max 200 events). A `Set<listener>` holds all active SSE/WS callbacks; publishing an event calls every listener synchronously.

**SSE.** `GET /sse` — the handler writes response headers (`text/event-stream`) and flushes. It replays the last 5 events from the ring buffer so a freshly connecting client isn't blank. It then adds `send` to the listener set. When the request closes (tab closed, Stop button), the `close` event fires and removes the listener. The handler `await`s the close event so Fastify doesn't close the response early.

**Polling.** `GET /poll?after=<seq>` — validates `after` with Zod, returns `bus.filter(e => e.seq > after)`. The client stores the last `seq` it saw in a ref and increments it. A `setInterval` at 1.5 s drives the poll loop. You can watch the log fill in chunks rather than one event at a time — that's the latency gap.

**Publish alert.** `POST /publish {message}` — validates with Zod, calls `publishEvent('alert', {message})`. SSE listeners receive it immediately; the polling client picks it up on the next tick. Publish an alert while both transports are compared side-by-side and you see the latency difference concretely.

**Rate limiter.** Every call to `/sse` and `/poll` runs through `checkRateLimit(ip)`. The token bucket is in-process (a `Map<ip, bucket>`). Try hammering the poll button repeatedly to see the 429 response surface in the network panel.

**Contract test gate (UI).** The right panel lists five proposed schema changes. Click any row and the panel shows whether a CI gate would pass or fail, with a plain-English reason. This makes the abstract rule — "don't remove fields" — concrete and immediate.

**`GET /contract`** — returns the current schema shape and the breaking-change rules as a JSON document. In a real pipeline, CI runs `GET /contract`, diffs it against `contract.snapshot.json` in the repo, and fails the build on any breaking rule violation. `GET /rate-status` returns your current token count so you can watch the bucket drain in real time.

## Tools

- **Fastify** — the HTTP server; routes for SSE, polling, publish, contract snapshot, and rate-status. Its `reply.raw` node stream is what lets you write the never-ending SSE response.
- **Zod** — validates `?after` query param and POST bodies at the edge; `safeParse` keeps handlers clean.
- **`EventSource` (browser API)** — the browser's built-in SSE client; fires `message` events for each `data:` line. No library needed. Check the Network panel → EventStream tab to see each frame arrive.
- **`setInterval` (client polling)** — the simplest possible polling loop; replace with `setTimeout` for adaptive back-off in production.
- **Token bucket (in-process `Map`)** — the rate-limiter state store; swap for **ioredis** with `SET key tokens NX EX` in production so all server instances share one bucket.
- **Chrome DevTools → Network → EventStream** — filter by "EventStream" to see each SSE frame arrive with its timestamp; indispensable for verifying push latency.
- **Chrome DevTools → Network → WS** — shows WebSocket frames in real time when the WS transport is active.
- **curl** — `curl -N http://localhost:3000/api/pocs/api-design.L08/sse` streams SSE events to your terminal; `-N` disables output buffering so frames appear immediately.
- **HTTPie** — `http GET :3000/api/pocs/api-design.L08/poll after==0` — readable HTTP testing with named query params.
- **Postman / `.http` files** — save a rate-limit test scenario (fire 11 requests in 1 s) to reproduce 429s on demand.
- **`@fastify/websocket`** — the Fastify plugin that adds WebSocket support via `ws` under the hood; register it once and any route can opt into WS with `websocket: true`.
- **Redis (`ioredis`)** — production replacement for both the in-process bus (pub/sub channels) and the rate-limit bucket (atomic `INCRBY` + `EXPIRE`); keeps state consistent across multiple server instances.
