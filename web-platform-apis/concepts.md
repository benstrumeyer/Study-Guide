---
title: "Web Platform APIs — Concepts Ladder"
tags: [web-platform-apis, browser, javascript, offline, realtime, study-guide]
---

# Web Platform APIs — Concepts

The browser is already a complete application platform before you install anything. It can build UI, respond to people, remember things across visits, keep time, talk to servers, run more than one thread, act as its own network proxy, survive with no network at all, share raw memory between threads, and open an encrypted channel straight to another machine.

This guide walks that surface in the order the capabilities actually unlock each other. Each rung names its **Cluster** (the APIs that belong together) and a **Handle** (the thing to build that proves you own it). Levels and stuck signals live in [rubric.md](./rubric.md).

## The shape of the climb

The ten lessons are not ten unrelated API tours. They are four arcs, and each arc exists because the previous arc ran into a wall it could not climb from the inside.

```mermaid
flowchart TD
  subgraph A["Arc 1 — one thread, one tab"]
    L1["L01 DOM + fetch + storage"] --> L2["L02 AbortController + Observers"]
  end
  subgraph B["Arc 2 — more than one context"]
    L3["L03 Workers + IndexedDB"] --> L4["L04 Service Worker shell"]
    L4 --> L5["L05 Realtime transports"]
    L5 --> L6["L06 Page lifecycle + BroadcastChannel"]
  end
  subgraph C["Arc 3 — composition under constraint"]
    L7["L07 Offline-first PWA"] --> L8["L08 SharedArrayBuffer + Atomics"]
  end
  subgraph D["Arc 4 — policy and the direct path"]
    L9["L09 Capability strategy"] --> L10["L10 WebRTC data channel"]
  end
  L2 -->|"heavy work still freezes the paint"| L3
  L6 -->|"pieces exist, nothing composes them"| L7
  L8 -->|"works here, unknown everywhere else"| L9
```

The three wall-crossings are the real spine of the order. Arc 1 teaches you to be precise on one thread and then hits a task too expensive for it. Arc 2 hands you a second thread, a proxy, a live wire, and a lifecycle — four separate contexts. Arc 3 forces them into one application and then breaks the copy barrier between threads. Arc 4 stops asking "can I" and starts asking "is this allowed, everywhere, and where does my server stop being in the path."

---

## Rung 1 — DOM + fetch + storage

**Cluster:** `document.createElement` / `append` / `replaceChildren`; `addEventListener` and the capture → target → bubble path; `localStorage` and `sessionStorage` with `JSON.stringify` / `JSON.parse`; `setInterval` / `setTimeout`; `fetch` returning `Promise<Response>` with the body awaited separately; teardown.

Everything else in this guide is a specialization of these five primitives, so they come first and they come without a framework. The DOM is a live object tree — attaching a node is what makes the browser render. Events flow through that tree, which is what later makes delegation possible at all. Storage is where state goes when a variable is not enough: a variable is a thought you forget on reload, `localStorage` is a note on the fridge. And `fetch` hands you a claim ticket immediately and the goods later, which is why you `await` it.

The load-bearing habit introduced here is **teardown**. `mount` returns a cleanup that clears its interval and empties its root. Do that from lesson one and every later rung — observers, workers, channels, peer connections — inherits the discipline for free. Skip it and each subsequent lesson adds a new class of leak.

**Handle:** Build the no-framework persisted list. Add items, reload, watch them survive. Then delete the cleanup function, navigate away and back a few times, and watch the clock tick faster than once per second. That is what a leaked timer looks like, and it is the same failure the rest of the guide keeps guarding against.

Full lesson: [L01 — DOM + fetch + storage](./lessons/L01-dom-fetch-storage.md)

---

## Rung 2 — AbortController + Observers

**Cluster:** `IntersectionObserver` with a sentinel and `disconnect()`; `ResizeObserver` and `entry.contentRect`; `MutationObserver` with `{ childList: true }`; event delegation via a parent listener plus `event.target.closest(selector)`; `AbortController` / `AbortSignal` and the `AbortError` rejection.

Rung 1 leaves you polling. You check whether an element is in view by listening to `scroll` and measuring; you check whether a box changed size by listening to `window.resize`, which never fires for a flex or grid reflow that leaves the viewport alone. The observers invert that: the browser already knows when these things change, so it calls you instead. `IntersectionObserver` is a tripwire, `ResizeObserver` is a tape measure that re-reads itself, `MutationObserver` is a camera on a subtree.

`AbortController` belongs in the same rung because observation creates cancellable work. Infinite scroll starts a fetch you may no longer want by the time it lands. One controller, its `.signal` passed to every consumer, and `.abort()` as the single off-switch — that primitive reappears at long-poll teardown in Rung 5 and anywhere a promise outlives its reason for existing.

Delegation is the third idea and the one that scales: one listener on the container handles rows that do not exist yet, which is exactly what infinite scroll manufactures.

**Handle:** Build the infinite-scroll feed. Attach the observer to a zero-height sentinel, load a page when it intersects, cancel an in-flight load with `.abort()` and confirm you catch `err.name === 'AbortError'`, and call `disconnect()` when the last page lands. Then verify with one delegated listener on the feed that clicking any card — including cards appended after the listener was attached — still resolves to the right `data-post-id`.

Full lesson: [L02 — AbortController + Observers](./lessons/L02-abort-intersection-observer.md)

---

## Rung 3 — Web Workers + IndexedDB

**Cluster:** `new Worker(url)` including `blob:` URLs via `URL.createObjectURL`; `postMessage` / `onmessage` and structured clone; `terminate()` and `revokeObjectURL`; `indexedDB.open(name, version)`; `onupgradeneeded`; `IDBTransaction` in `'readonly'` / `'readwrite'`; request-based `add` / `getAll` / `delete`.

This is the first wall-crossing. Nothing in Rungs 1–2 gives you anywhere to put an expensive loop: JavaScript is single-threaded, so a half-second computation is a half-second of frozen scroll. A Web Worker is a second chef in a back kitchen — you shout the task through a window, they work, they shout the result back, and the dining room keeps running. The spinner is the proof: frozen means blocked, spinning means alive.

The price of that isolation is the boundary. No shared memory means no data races, but it also means no DOM in the worker and every message deep-copied by structured clone. That copy cost is exactly what Rung 8 will eventually refuse to pay.

IndexedDB arrives in the same rung because the same pressure produced it. `localStorage` is synchronous, string-only, and small — reading it blocks the very thread you just worked to free. IndexedDB is the filing cabinet with locks: asynchronous, transactional, megabytes, structured. It is verbose on purpose, and learning it raw here is what makes the offline queue in Rung 7 obvious rather than magic.

```mermaid
flowchart TD
  Q1{"How much data,<br/>and how structured?"}
  Q1 -->|"a few small strings"| LS["localStorage or sessionStorage<br/>sync, string-only, origin-scoped"]
  Q1 -->|"large, structured, or hot"| IDB["IndexedDB<br/>async, transactional, megabytes"]
  Q1 -->|"HTTP responses"| CS["Cache Storage<br/>Request to Response pairs"]
  Q1 -->|"raw bytes shared across threads"| SAB["SharedArrayBuffer<br/>requires cross-origin isolation"]
  IDB --> Note["Shares the origin storage quota<br/>with Cache Storage"]
  CS --> Note
```

**Handle:** Run the identical prime sieve twice — once synchronously on the main thread with a CSS spinner visible, once inside a blob-URL worker. Watch the spinner freeze and then not freeze. Then store notes in an IndexedDB object store with autoincrement keys: `'readwrite'` transaction to `add`, `'readonly'` to `getAll`, and a reload to prove it hit disk. Terminate the worker and revoke the blob URL in cleanup.

Full lesson: [L03 — Web Workers + IndexedDB](./lessons/L03-worker-indexeddb.md)

---

## Rung 4 — Service Worker shell

**Cluster:** `navigator.serviceWorker.register`; the `install` → `waiting` → `activate` lifecycle; `event.waitUntil(cache.addAll([...]))`; `event.respondWith(...)` in `fetch`; Cache Storage (`caches.open`, `caches.match`, `cache.put`, `caches.delete`); cache-first vs network-first; `skipWaiting()` and `clients.claim()`.

Rung 3 gave you a worker that computes. A Service Worker is a worker that **intercepts**: a programmable network proxy sitting between your page and the internet, running off the main thread, surviving page closes. Every `fetch` the page makes fires its `fetch` event, and whatever you pass to `event.respondWith` becomes the response. The page never knows the difference — it called `fetch` and got a `Response`.

The lifecycle is strict for a reason. `install` is your one chance to precache the app shell, and if any resource in `addAll` fails the entire install is discarded — a broken install is deliberately safer than a broken offline experience. `activate` is where old cache versions get pruned. `skipWaiting()` and `clients.claim()` bypass the safety gate that waits for open tabs to close, which is convenient in development and hazardous in production when the new worker expects a different cache format.

The two strategies are just branches in that handler, and the branch you pick is a freshness/availability tradeoff, not a style preference.

```mermaid
sequenceDiagram
  participant P as Page
  participant SW as Service Worker
  participant C as Cache Storage
  participant N as Network
  P->>SW: fetch(request)
  alt cache-first
    SW->>C: caches.match(request)
    C-->>SW: hit
    SW-->>P: cached Response
  else cache-first, miss
    SW->>C: caches.match(request)
    C-->>SW: miss
    SW->>N: fetch(request)
    N-->>SW: Response
    SW-->>P: network Response
  else network-first
    SW->>N: fetch(request)
    N-->>SW: fresh Response
    SW->>C: cache.put(request, res.clone())
    SW-->>P: fresh Response
  else network-first, offline
    SW->>N: fetch(request)
    N--xSW: network failed
    SW->>C: caches.match(request)
    C-->>SW: stale copy
    SW-->>P: stale fallback
  end
```

**Handle:** Step the lifecycle by hand — register, watch install populate the shell cache, use the waiting phase, activate. Then fire the same request under both strategies and read the log: hit, miss then network then hit, and the network-first path falling back to a stale copy when the network fails. Unregister and clear both caches to confirm you can start clean.

Full lesson: [L04 — Service Worker shell](./lessons/L04-service-worker-shell.md)

---

## Rung 5 — Realtime transports

**Cluster:** long-poll over `fetch` plus `AbortController`; `EventSource` and `text/event-stream` with automatic reconnect via `Last-Event-ID`; `WebSocket`, the `Upgrade` handshake and `101 Switching Protocols`, `ws.send`, manual reconnection.

You can now serve bytes from cache. The unanswered question is how bytes arrive *unprompted*. There are three real answers and picking wrong costs you complexity, compatibility, or efficiency.

Long-poll is calling a hotline and waiting on hold: the server just does not respond until it has news, then you hang up and dial again. Every message costs a full HTTP cycle, and it works through every proxy and firewall ever built. SSE is a radio station: one GET, the body held open, newline-delimited `data:` messages forever, reconnect handled for you with the last event id replayed so the server can resume without a gap — one-way only. WebSocket is a walkie-talkie: one handshake, then a message-framed full-duplex channel with a 2–10 byte header per frame, and reconnection that exists only if you write it.

This rung comes after the Service Worker because both are about the wire, and it comes before lifecycle because lifecycle is what tells you when to tear a live connection down and when to rebuild it.

```mermaid
flowchart TD
  Q1{"Does the browser<br/>need to send too?"}
  Q1 -->|yes| WS["WebSocket<br/>full-duplex, tiny frames<br/>you implement reconnect"]
  Q1 -->|"no, server to browser only"| Q2{"Must it survive<br/>hostile proxies?"}
  Q2 -->|"no, plain HTTP is fine"| SSE["EventSource / SSE<br/>auto-reconnect, Last-Event-ID"]
  Q2 -->|"yes, anything must work"| LP["Long-poll<br/>one full HTTP cycle per message"]
  LP --> AC["Pair with AbortController<br/>so teardown cancels the pending poll"]
```

**Handle:** Run all three side by side against the same event rate and watch the counters. Requests and messages track roughly one-to-one for long-poll and diverge sharply for the other two. Force a disconnect and observe the difference: SSE comes back on its own with the last event id already set, WebSocket needs a fresh upgrade handshake that you wrote, long-poll simply succeeds on the next attempt.

Full lesson: [L05 — Realtime transports](./lessons/L05-realtime-transports.md)

---

## Rung 6 — Page lifecycle + BroadcastChannel

**Cluster:** `visibilitychange` and `document.visibilityState`; `pagehide` / `pageshow` and `event.persisted`; BFCache and why `beforeunload` is unsafe; `BroadcastChannel` and `.close()`; `requestAnimationFrame` / `cancelAnimationFrame`; `requestIdleCallback` and `deadline.timeRemaining()`; `DataTransfer.files` and `FileReader`.

Rung 5 leaves you holding a live connection with no idea when the browser is about to put your tab to sleep. The browser is not just a renderer — it is an operating system for the tab, moving it through Active → Hidden → Frozen → Discarded, with a BFCache path back. `pagehide` is your last reliable flush point, and `event.persisted === true` tells you BFCache is taking the page rather than destroying it. `pageshow` with `persisted === true` is a restore: the DOM is exactly as the user left it, but your connections are not — that is where you rebuild the socket and the channel. Adding a `beforeunload` listener disqualifies the page from BFCache in many browsers, which is why `pagehide` is the correct hook.

`BroadcastChannel` is here because it is the same-origin analogue of Rung 5's server push: a named bus that every tab, worker, and iframe on the origin can join, delivering structured-cloned messages to everyone but the sender, with no server involved at all.

The scheduling pair completes the picture of *when* your code runs. `requestAnimationFrame` is "call me right before the next paint" — frame-synchronized, auto-paused on hidden tabs, correct for animation and wrong for background work. `requestIdleCallback` is "call me when nothing urgent is pending," handing you a deadline you loop against and yielding to visual work rather than starving it. Run both at once and the idle callbacks visibly thin out, which is the point.

**Handle:** Open the same page in two tabs and type in one. The other updates through `BroadcastChannel` with no server. Then switch tabs and confirm the badge flips on `visibilitychange`, that the rAF frame counter stops advancing while hidden with no code of your own, and that `pagehide` flushed the textarea to storage before the freeze. Close both channels and cancel both scheduled handles in cleanup.

Full lesson: [L06 — Page lifecycle + BroadcastChannel](./lessons/L06-page-lifecycle-broadcast.md)

---

## Rung 7 — Offline-first PWA

**Cluster:** the IndexedDB outbox pattern; `navigator.onLine` and the `online` / `offline` events; Background Sync (`SyncManager.register` and the `sync` event); cache-first / network-first / stale-while-revalidate as named policies; Workbox; `ReadableStream` with `pull`, `TransformStream` via `pipeThrough`, `WritableStream`, `Response.body`.

This is the second wall-crossing, and it is a composition rung rather than a new-API rung. You already have persistence (Rung 3), a network proxy (Rung 4), connectivity awareness (Rung 5), and lifecycle hooks (Rung 6). Offline-first is what happens when you point all of them at one rule: **never block the user on the network.**

The outbox pattern is the whole idea. A write lands in IndexedDB immediately and unconditionally — that is the whiteboard in the kitchen — and reconciliation happens later, when the `online` event fires or a manual toggle flips. IndexedDB is the right store here for four specific reasons that Rung 3 already taught: async, transactional, large, structured. Background Sync is the platform doing the drain for you even after the page closes; hand-rolling it first is what makes the abstraction legible.

Streams join here because the same "do not wait for the whole thing" instinct applies to reading. A `ReadableStream`'s `pull` is called only when the consumer is ready — that is backpressure, the hose slowing down because your bucket is full rather than flooding the floor. `pipeThrough` a `TransformStream`, read until `done`, and remember a stream is single-use: to run it again you build a new one.

```mermaid
flowchart TD
  W["User writes"] --> Q{"Online?"}
  Q -->|yes| S["POST now, mark synced"]
  Q -->|no| O["Append to IndexedDB outbox<br/>UI shows queued, never blocked"]
  O --> R["Reload the page<br/>queue survives, it is on disk"]
  R --> E{"online event fires"}
  E -->|yes| D["drainOutbox: read all,<br/>send each, clear the store"]
  D --> S
  E -->|"page closed first"| BS["Background Sync in the SW<br/>drains after the page is gone"]
  BS --> S
```

**Handle:** Queue several notes while simulated-offline, reload the page to prove the queue is on disk and not in a variable, then flip online and watch the drain move every amber entry to synced. Separately, run a chunked `ReadableStream` through an upper-casing `TransformStream` and render each chunk as it arrives — the word-by-word effect is the same mechanism a streaming response uses.

Full lesson: [L07 — Offline-first PWA](./lessons/L07-offline-first-pwa.md)

---

## Rung 8 — SharedArrayBuffer + Atomics

**Cluster:** `SharedArrayBuffer` and typed-array views over it; the data race and the lost increment; `Atomics.add` / `load` / `store` / `wait` / `notify`; atomicity, sequential consistency; COOP `same-origin` plus COEP `require-corp`; `crossOriginIsolated`; `performance.now()` measurement.

Rung 3's worker boundary bought safety with a copy. At some data size that copy becomes the bottleneck, and this rung removes it. A `SharedArrayBuffer` is not a photocopy handed to each worker and not a transfer of ownership — it is the whiteboard itself, with every thread holding a live view into the same physical memory.

Which immediately reintroduces the hazard that structured clone was protecting you from. Two workers incrementing the same counter can both read 5, both compute 6, and both write 6 — one increment gone. `Atomics` is the rule that says pick up the marker, change it, put it down, as one uninterruptible step. Beyond atomicity it gives sequential consistency, so operations cannot be reordered past each other, and `wait`/`notify` as a low-overhead coordination primitive.

The gate is a header, not a flag. Shared memory plus a high-resolution timer is a workable side channel, which is why the capability was withdrawn after Spectre and returned only for cross-origin isolated pages: COOP `same-origin` and COEP `require-corp` together, with `crossOriginIsolated` as the single boolean that reports the verdict. That is the first time in this guide where something your JavaScript cannot fix decides what your JavaScript may do — which is precisely the door into Rung 9.

**Handle:** Sum a large integer array twice against identical data. Serial on the main thread first, and notice the UI cannot respond or repaint for the whole run — that is the baseline that justifies everything. Then split the range across N workers over one SAB, report progress with `Atomics.add` into a second shared buffer, poll it from a `requestAnimationFrame` loop with `Atomics.load` (zero copies, zero messages), reduce the partial sums, and print the measured ratio from `performance.now()`. Check `crossOriginIsolated` before you allocate anything.

Full lesson: [L08 — SharedArrayBuffer + Atomics](./lessons/L08-shared-array-buffer.md)

---

## Rung 9 — Platform capability strategy

**Cluster:** feature detection via `'api' in window` / `typeof API`, never UA sniffing; the three-tier native / polyfill / unavailable ladder; Origin Trials; `window.crossOriginIsolated`; the header policy set — COOP, COEP, CSP, `Permissions-Policy`, `Cache-Control: immutable`, `Vary: Accept-Encoding`; `Content-Security-Policy-Report-Only`; `browserslist` driving polyfill injection.

Rung 8 ends with a capability that exists on your machine and might not exist on a user's. This rung generalizes that from an accident into a policy. The platform is a hardware store whose branches stock different aisles; the shopping list that says "take the good one if it is there, substitute if not, skip the feature entirely if neither" is feature detection, and the loading dock rules are the headers.

The detection rule is absolute: probe the object, never the UA string. UA strings are spoofed, stale, and cannot tell you whether *this* version has *this* API. Every capability then lands on one of three rungs — native at zero cost, a polyfill or older API loaded only for those who need it, or omitted with a graceful message and never a crash. Real examples make the tiers concrete: view transitions falling back to an instant swap, the file system picker falling back to a directory input and then to read-only `FileReader`, the navigation API falling back to `history.pushState` with interception lost, `scheduler.postTask` falling back to `queueMicrotask` and `setTimeout` with priority semantics lost, and `CompressionStream` replacing a shipped JS gzip implementation outright.

Origin Trials sit between experimental and stable: register the origin, embed the token as a `<meta>` tag or `Origin-Trial` header, and the feature turns on for that origin in production with no flag.

Headers are the half that JavaScript cannot do. COOP and COEP unlock shared memory. CSP restricts script sources — and `'unsafe-inline'` in the value is the smell. `Permissions-Policy` denies the camera, microphone, and geolocation an app does not use, claiming only what it needs. `Cache-Control: immutable` and `Vary: Accept-Encoding` are the performance-correctness pair. The engineering move is making these CDN defaults that teams opt *out* of with justification rather than opt *in* by remembering — and shipping CSP in report-only first so violations are collected before anything is enforced.

```mermaid
flowchart TD
  D["Probe: 'api' in window<br/>or typeof API"] --> T1{"Present natively?"}
  T1 -->|yes| N["Tier 1 — native<br/>use as-is, zero extra cost"]
  T1 -->|no| T2{"Usable fallback<br/>or polyfill exists?"}
  T2 -->|yes| P["Tier 2 — load the shim<br/>only for clients that need it"]
  T2 -->|no| U["Tier 3 — omit gracefully<br/>never crash the app"]
  H["Header-gated capability?"] --> HC{"crossOriginIsolated"}
  HC -->|false| U
  HC -->|true| N
  H -.->|"COOP + COEP set at the edge,<br/>not in JS"| CDN["Edge defaults<br/>teams opt out with justification"]
```

**Handle:** Build a live capability registry: probe several APIs, render a native / polyfill / unavailable badge computed at runtime rather than hardcoded, and give each one a Run button that actually exercises it — compressing a real string through `CompressionStream` and reporting the true byte delta is the honest version. Alongside it, write the header table your edge config should enforce, marking each row required or recommended, and print `window.crossOriginIsolated` next to it. When that reads `false`, that is the lesson: the header is the gatekeeper, not the JavaScript.

Full lesson: [L09 — Platform capability strategy](./lessons/L09-capability-detection.md)

---

## Rung 10 — WebRTC P2P data channel

**Cluster:** `RTCPeerConnection` and `iceServers`; the SDP offer/answer sequence; the signaling channel as your responsibility; ICE candidates — host, server-reflexive via STUN, relay via TURN; `onicecandidate` and `addIceCandidate`; connectivity checks; DTLS and SCTP-over-DTLS; `createDataChannel` / `ondatachannel` / `send`; `ordered`, `maxRetransmits`, `maxPacketLifeTime`; `chrome://webrtc-internals` and `getStats()`.

Last, because it is the only rung where your server leaves the data path entirely, and because it assumes every earlier idea: a transport you can reason about (Rung 5), a lifecycle that tells you when to tear the connection down (Rung 6), and a capability posture for a feature whose success depends on the network the user happens to be sitting behind (Rung 9).

Two peers want to pass notes directly but do not know each other's address, so they use a mutual friend — the signaling server — to swap addresses once. WebRTC deliberately does not specify that channel: a WebSocket, an HTTP endpoint, anything. What it specifies is the ceremony. `createOffer` produces an SDP blob describing capabilities, `setLocalDescription` starts candidate gathering, the peer answers symmetrically, and both sides end up with a shared description of what they are connecting *as* — but not yet *where*.

ICE answers "where." Each candidate is a possible path: host candidates on the local interface, server-reflexive candidates learned by checking the mirror outside (STUN tells you your own public address behind NAT), and relay candidates through TURN. Both sides run connectivity checks across the candidate pairs in parallel and the best working pair wins. TURN is the fallback where a symmetric NAT or corporate firewall blocks every direct path — it guarantees connectivity by physically carrying every packet, which is why it is a bandwidth line item and not a default.

Then DTLS negotiates keys, the data channel rides SCTP over DTLS, and after `onopen` `channel.send` behaves like a bidirectional socket whose bytes never touch your server.

```mermaid
sequenceDiagram
  participant A as Peer A
  participant S as Signaling channel
  participant B as Peer B
  A->>A: createDataChannel('chat')
  A->>A: createOffer, then setLocalDescription
  A->>S: offer SDP
  S->>B: offer SDP
  B->>B: setRemoteDescription(offer)
  B->>B: createAnswer, then setLocalDescription
  B->>S: answer SDP
  S->>A: answer SDP
  A->>A: setRemoteDescription(answer)
  Note over A,B: onicecandidate fires on both sides<br/>each candidate is forwarded and<br/>fed in with addIceCandidate
  A-->>B: ICE connectivity checks across candidate pairs
  Note over A,B: best working pair wins,<br/>then DTLS handshake
  A->>B: channel.send after onopen — server not in the path
```

**Handle:** Drive both peers in one page with an in-memory signaling bus so the handshake is visible without standing up a server. Log every SDP and every candidate with a timestamp and read the sequence back in order. Then send a message across `RTCDataChannel.send` and confirm it arrives via the other peer's `onmessage`. Close both channels and both peer connections on teardown — the same discipline from Rung 1, now applied to the most expensive resource in the guide.

Full lesson: [L10 — WebRTC P2P data channel](./lessons/L10-webrtc-p2p-datachannel.md)

---

## Where to go next

- [rubric.md](./rubric.md) — the levels and the honest stuck signal between each pair.
- [tools.md](./tools.md) — the API and DevTools surface, gathered.
- [debug.md](./debug.md) — what breaks and how you find it.
- [high-level-lesson.md](./high-level-lesson.md) — the whole arc in one pass.
- Adjacent guides: [../web-workers/_index.md](../web-workers/_index.md), [../webrtc/_index.md](../webrtc/_index.md), [../websockets/_index.md](../websockets/_index.md), [../security-headers/_index.md](../security-headers/_index.md).
