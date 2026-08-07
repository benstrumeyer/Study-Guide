# Offline-first PWA

> An offline-first app treats the network as an enhancement, not a requirement — writes land in a local queue first, and sync happens opportunistically when connectivity returns.

## Intuition

Imagine you're writing a grocery list on a whiteboard in your kitchen. You don't *need* Wi-Fi to write. When you get home and your phone reconnects, it automatically sends the list to the shared family app. The whiteboard is your **write queue** (IndexedDB). The moment you walk back into range is the `online` event. The shared app is the server.

Contrast this with the naive approach: "save" disabled while offline, everything lost if you lose signal mid-edit. Offline-first apps never block the user — they accept the write locally, always, and reconcile later.

For the **Streams API**: think of it like a garden hose. The water pressure (data) comes from the server, but you can only use it as fast as your bucket (the consumer) fills. Backpressure means the hose slows down when your bucket is full — the producer waits for the consumer instead of flooding the floor.

## What's actually happening

### Offline write queue (IndexedDB outbox)

The **outbox pattern** is the standard solution: every write that can't immediately reach the server goes into a local store (here, **IndexedDB**) under a key like `outbox`. IndexedDB is the right tool because it's:
- **Asynchronous** — never blocks the main thread (unlike `localStorage`).
- **Transactional** — writes are atomic; a crash mid-write doesn't corrupt your data.
- **Large-capacity** — holds megabytes to gigabytes, not the ~5 MB localStorage limit.
- **Structured** — stores JS objects, not just strings.

On reconnect (the `online` event, or a simulated toggle), the app reads the outbox, sends each item to the server, and on success clears the outbox. This is exactly what **Background Sync** (`SyncManager.register`) does inside a Service Worker — but here we do it by hand so every step is visible.

### Service Worker model (concept)

A **Service Worker** is a JavaScript file the browser installs as a persistent network proxy. It runs off the main thread, survives page closes, and intercepts every `fetch` from your page via the `fetch` event. Two key lifecycle events:
- **`install`** — fired once on first registration; you pre-cache the app shell here.
- **`activate`** — fired after old SW clients are gone; clean up old caches here.

Caching strategies that SWs implement:
- **Cache-first** — serve from cache, update in background. Best for static assets.
- **Network-first** — try network, fall back to cache. Best for dynamic API responses.
- **Stale-while-revalidate** — serve cache immediately, refresh in background.

**Workbox** is Google's library that wraps these strategies into declarative helpers (`registerRoute`, `StaleWhileRevalidate`, `BackgroundSyncPlugin`). Hand-rolling a SW (as in this PoC) teaches the primitives Workbox abstracts.

### Streams API + backpressure

A **`ReadableStream`** models a data source that produces values over time. The `pull` method is called by the runtime when the consumer is ready — this is the backpressure contract. If the consumer isn't reading, `pull` isn't called, so the producer doesn't overwhelm memory.

A **`TransformStream`** sits between a `ReadableStream` and a `WritableStream`. It receives chunks from the readable side and emits transformed chunks to the writable side. You chain them with `readable.pipeThrough(transform)`.

```
ReadableStream → pipeThrough(TransformStream) → ReadableStreamReader
```

The reader calls `reader.read()` in a loop, getting `{ done, value }` each time — exactly like an async iterator. The stream stays paused between `read()` calls, which is how backpressure propagates upstream to the producer.

## Walkthrough

### Status bar and simulated offline toggle

The top bar shows a colored dot (green = online, red = simulated offline) and a toggle button. Because the demo runs in an iframe/sandbox, we don't touch `navigator.onLine` — we maintain our own `simulatedOffline` boolean instead. This cleanly separates the *concept* from the network environment.

### Write queue panel

Type a note and click Save (or press Enter). The note goes to one of two paths:
- **Online path** — jumps straight to the "Synced" list, simulating an immediate successful POST.
- **Offline path** — lands in IndexedDB via `addToOutbox(db, note)`. It appears in the "Queued" list with an amber `⏳ queued` badge.

Flip back online via the toggle. `drainOutbox()` fires: it reads all queued items from IndexedDB, appends them to the synced list, clears the store, and re-renders. The amber badges become green `✓ synced` entries. This is the core loop of every offline-first app.

The queue persists across page reloads because it lives in IndexedDB (not a JS variable). You can verify this: queue a few notes, reload the page, and they still appear in the queued list.

### Streams panel

Click "Start stream". A `ReadableStream` with a `pull` implementation fires a new chunk every 400 ms — six chunks total, simulating a slow chunked HTTP response. Each chunk passes through a `TransformStream` that upper-cases it. The reader calls `reader.read()` in a loop and appends each result to the output `div` incrementally.

The visual effect — text appearing word by word — is exactly how a streaming LLM response or a large file download would render: the browser doesn't wait for the full payload, it processes as chunks arrive.

**Edge cases demonstrated:**
- The stream button is disabled mid-stream to prevent concurrent readers.
- The `ReadableStream` is closed by calling `controller.close()` after the last chunk, which causes `done: true` on the final `reader.read()`, cleanly ending the loop.
- If you click "Run again," a fresh `ReadableStream` is constructed — streams are single-use; you can't rewind one.

### Teardown

`mount` returns a cleanup function that removes the `online`/`offline` event listeners and clears the DOM. Without this, navigating between PoCs would stack up listeners on `window`.

## Tools

- **IndexedDB** (via `indexedDB.open`, `IDBObjectStore`, `IDBCursor`) — async, transactional, origin-scoped storage for structured data; the right persistence layer for offline queues and large datasets. Inspect live in **DevTools → Application → IndexedDB**.
- **`navigator.onLine`** — boolean property reflecting browser network state; paired with `window.addEventListener('online'/'offline')` to react to reconnection.
- **Service Worker** (`navigator.serviceWorker.register`, `self.addEventListener('install'/'activate'/'fetch')`) — a persistent off-thread network proxy; intercepts `fetch`, enables offline caching. Debug in **DevTools → Application → Service Workers**.
- **Background Sync API** (`SyncManager.register`, `self.addEventListener('sync')`) — lets a SW retry a queued write even after the page closes. Requires a registered SW; not available in all browsers.
- **Workbox** (`workbox-routing`, `workbox-strategies`, `workbox-background-sync`) — Google's SW library; wraps caching strategies and the Background Sync plugin declaratively. Use when you want the patterns without hand-rolling the event logic.
- **`ReadableStream`** — models a source that produces data over time; `pull` is called only when the consumer is ready (backpressure). Use for streaming HTTP responses, chunked file reads, or any producer-consumer pipeline.
- **`TransformStream`** — a through-pipe that transforms chunks between a readable and a writable side; chain with `pipeThrough`.
- **`WritableStream`** — the sink end of a stream pipeline; receives chunks and writes them somewhere (to a file, a socket, etc.).
- **`Response.body`** (a `ReadableStream`) — every `fetch` response exposes its body as a stream; you can `pipeThrough` a transform before reading it, enabling streaming JSON parsing, progress tracking, and more.
- **DevTools → Application tab** — inspect the SW lifecycle (install/active/waiting), Cache Storage contents, and IndexedDB data side by side.
- **DevTools → Network tab** — observe chunked transfer encoding on real streaming responses (`Transfer-Encoding: chunked`); compare to a buffered response.
- **`chrome://serviceworker-internals`** — deep SW debugging: view all registered workers, force update, inspect the SW console, and check scope isolation.
