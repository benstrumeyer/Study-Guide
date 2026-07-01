# Realtime transports

> When you need the server to push data to the browser, you have three real choices — WebSocket, SSE, and long-poll — and picking the wrong one costs you either complexity, compatibility, or efficiency.

## Intuition

Imagine a sports scoreboard updating live:

- **Long-poll** is like calling a hotline and waiting on hold: you dial in, the operator says "hold on…", and the moment the score changes they read it to you. Then you hang up and immediately dial again. Every piece of news costs a full phone call.
- **SSE (Server-Sent Events)** is like subscribing to a radio station: you tune in once, and the broadcaster keeps talking. You can't talk back over the same channel, but for one-way news (scores, notifications, feeds) it's beautifully simple.
- **WebSocket** is like a walkie-talkie: one quick handshake and then *both sides* can talk any time, with virtually zero overhead per message. Ideal when you need the browser to send, too — a chat, a collaborative doc, a game.

## What's actually happening

### Long-poll

The browser fires a normal HTTP request. The server deliberately **doesn't respond** until it has something to say (or a timeout hits). The moment the response arrives, the browser immediately fires another request. From the outside it looks like streaming; under the hood it's a treadmill of complete HTTP cycles. Every cycle incurs the full cost: TCP connection overhead (or HTTP/2 connection reuse), headers, status codes. Works with every proxy, CDN, and firewall ever built.

### Server-Sent Events (SSE)

The browser opens **one HTTP GET** with `Accept: text/event-stream`. The server responds with `Content-Type: text/event-stream` and then keeps the response body open, writing newline-delimited messages (`data: ...\n\n`) forever. The `EventSource` browser API handles all of this: parsing, buffering, and — crucially — **automatic reconnection** using the `Last-Event-ID` header (the server stamps each event with an `id:` field; on reconnect the browser sends it back, letting the server resume without a gap). SSE travels over plain HTTP, so CDNs and proxies that understand HTTP/2 handle it natively. **One-way** (server → browser) only.

### WebSocket

WebSocket starts as an HTTP request with an `Upgrade: websocket` header. The server responds `101 Switching Protocols`, and the TCP connection is **repurposed** as a message-framed, binary-capable, full-duplex channel. After the handshake, messages have a tiny 2–10 byte frame header — no HTTP overhead per message. This matters at scale: 1 million messages/second with SSE or long-poll would carry 1 million HTTP round-trips; over WebSocket they're 1 million 10-byte frames on persistent connections. **Bidirectional**: `ws.send()` from the browser reaches the server on the same socket. Reconnection is manual — you implement backoff yourself (or use a library like `socket.io` or `reconnecting-websocket`).

### Reconnection matters

All three transport lose their connection if the network blips. Long-poll is immune by design (the next poll just succeeds). SSE reconnects automatically. WebSocket reconnects only if you implement it — the raw `WebSocket` object does not retry.

## Walkthrough

The demo lets you start and stop all three transports simultaneously so you can **observe their behaviour in parallel**.

**Starting a transport.** Click "Start WebSocket", "Start SSE", or "Start Long-poll". Each panel immediately shows the network-layer events specific to that transport:
- WebSocket logs the Upgrade handshake, then individual frames arriving.
- SSE logs the single GET, then `data:` events arriving on the open stream.
- Long-poll logs each individual request (`GET /poll → 200 OK`) as a separate line — watch the request counter climb much faster than the message counter for the other two.

**Stats row.** Every panel tracks three numbers: `msgs` (payload events delivered), `reqs` (HTTP or WS requests made), and `reconnects`. Run all three at the same speed and compare: WebSocket and SSE each make ~2 requests total (one initial + one after the simulated reconnect), while long-poll's request count grows with every event.

**Simulated disconnect.** After ~5 ticks, WebSocket and SSE both simulate a connection drop. You can see the disconnect in the log (red), then the reconnect (amber). WebSocket needs a fresh Upgrade handshake; SSE reconnects with the `Last-Event-ID` header already set.

**Tradeoff table.** The table below the panels summarises protocol, direction, browser-send ergonomics, per-message overhead, reconnect model, proxy compatibility, and best-fit use case — the axes you'd use to make the call in a real architecture decision.

**Stopping.** Click "Stop" at any time. The teardown cancels all pending timers, exactly as `useEffect` cleanup or an `AbortController` would in a production app.

## Tools

- **`WebSocket` API** — browser's built-in WS client; `ws.onmessage`, `ws.send()`, `ws.close()`; use when you need bidirectional low-overhead messaging (chat, games, collaborative editing).
- **`EventSource` API** — browser's built-in SSE client; handles reconnect and `Last-Event-ID` automatically; use for one-directional server→browser feeds (notifications, live scores, log tails).
- **`fetch` / `XMLHttpRequest`** — the primitives behind long-poll; pair with `AbortController` so you can cancel an in-flight poll on teardown.
- **`AbortController` / `AbortSignal`** — cancel in-flight `fetch` requests; essential for long-poll teardown to avoid firing the next poll after the component unmounts.
- **DevTools → Network tab** — the single best debugging tool for all three transports; filter by "WS" to see WebSocket frames; SSE connections appear as long-lived XHR entries where you can inspect each event; long-poll shows up as many short-lived requests. Watch the "Waterfall" column to see the hold time.
- **DevTools → Network tab → WS → Messages** — drill into a live WebSocket connection to see every frame in real time, including direction (↑ sent, ↓ received), size, and timestamp.
- **`reconnecting-websocket`** — a drop-in `WebSocket` replacement that adds exponential-backoff reconnection; the first thing to reach for in production rather than rolling your own.
- **`socket.io`** — WebSocket with a long-poll fallback, rooms, namespaces, and acknowledgements; worth evaluating when you need those features or maximum compatibility.
- **`@microsoft/fetch-event-source`** — a `fetch`-based `EventSource` replacement that supports POST bodies, custom headers, and proper `AbortController` integration (standard `EventSource` cannot send headers).
