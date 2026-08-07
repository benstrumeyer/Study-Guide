---
title: "Web Platform APIs — Dictionary"
tags: [web-platform-apis, browser, javascript, study-guide]
---

# Web Platform APIs — Dictionary

Every term used across the ten-rung ladder, defined in plain English — look something up here when a lesson uses it and you want the precise meaning without hunting through prose. Grouped by the rung it belongs to; alphabetical within each group.

---

## DOM, events & storage — [L01](./lessons/L01-dom-fetch-storage.md)

- **bubble**: The phase of DOM event flow after the target phase, where the event travels back up from the target element through its ancestors to the root. Event delegation relies on bubbling — a click on a child bubbles up to a listener on the parent container.

- **capture**: The first phase of DOM event flow, where the event travels down from the root to the target element before the target phase fires. Most listeners don't opt into capture; the default `addEventListener` behavior listens on the bubble phase.

- **DOM**: The Document Object Model — a live object tree representing the page. Calling `document.createElement` makes nodes and `append`/`replaceChildren` attaches them, which is what actually triggers the browser to render.

- **event delegation**: Attaching one listener to a parent container instead of one listener per child, then using `event.target.closest(selector)` inside the handler to find which child was actually interacted with. Because events bubble, one listener handles arbitrarily many children — including ones added after the listener was attached.

- **fetch**: The browser API for making HTTP requests. It returns a `Promise` that resolves to a `Response` immediately; the body (`.json()`, `.text()`) is awaited separately because it streams in.

- **localStorage**: A synchronous, string-only key/value store scoped to the origin that persists across sessions — closing the tab and coming back tomorrow, the data is still there. Structured data has to be `JSON.stringify`'d going in and `JSON.parse`'d coming out.

- **Promise**: The object `fetch` (and other async APIs) return immediately, representing a value that will arrive later. You `await` it (or chain `.then`) to get the eventual result instead of blocking at the call site.

- **sessionStorage**: The same synchronous, string-only, origin-scoped API as `localStorage`, except it clears when the tab closes rather than persisting across sessions.

- **target**: The phase of DOM event flow where the event fires on the element it actually happened on, sitting between the capture and bubble phases.

---

## Observers & cancellation — [L02](./lessons/L02-abort-intersection-observer.md)

- **AbortController**: The universal cancellation handle. You create one before starting cancellable async work, hand its `.signal` to `fetch` or any signal-aware API, and call `.abort()` to cancel everything holding that signal in one shot.

- **AbortError**: The `DOMException` (`name: 'AbortError'`) that a `fetch` promise rejects with when its `AbortSignal` fires. Catch blocks check `err.name === 'AbortError'` to distinguish a deliberate cancellation from a real network failure.

- **AbortSignal**: The read-only object exposed as `controller.signal`. You pass it to `fetch`, `addEventListener`, or your own async code; when the paired controller calls `.abort()`, the signal transitions to `aborted: true` and fires an `'abort'` event to every consumer holding it.

- **disconnect()**: The method every observer type (`IntersectionObserver`, `ResizeObserver`, `MutationObserver`) exposes to stop watching. A live observer holds a reference to the observed element and prevents garbage collection, so calling `disconnect()` on teardown is mandatory, not optional.

- **IntersectionObserver**: Watches whether an element intersects the viewport (or a scroll container) and calls back with `isIntersecting` and `intersectionRatio`, instead of you polling `scroll` events and measuring `getBoundingClientRect()` yourself. The classic use is attaching it to a sentinel element to trigger infinite-scroll loads.

- **MutationObserver**: Watches a DOM subtree for child additions/removals, attribute changes, or text changes, configured via `{ childList, attributes, characterData }`. Each callback delivers `MutationRecord`s with `addedNodes`/`removedNodes`, useful for reacting to DOM changes you don't control directly.

- **ResizeObserver**: Fires whenever an observed element's content box changes size, for any reason — CSS, flex/grid reflow, or JS-driven resize — unlike `window.resize`, which only fires on viewport changes and misses all of those.

- **sentinel element**: A zero-height placeholder element (typically at the bottom of a list) that an `IntersectionObserver` watches. When the sentinel enters the viewport, the callback fires and triggers the next page load; no scroll math required.

---

## Workers & IndexedDB — [L03](./lessons/L03-worker-indexeddb.md)

- **blob URL**: A URL created with `URL.createObjectURL(blob)` that lets you inline a Worker's source code as a `Blob` instead of loading it from a separate file. Always pair it with `URL.revokeObjectURL()` on teardown to free the memory.

- **IDBTransaction**: The wrapper every IndexedDB read or write happens inside, opened via `db.transaction(store, mode)` with mode `'readonly'` or `'readwrite'`. It either fully commits or fully aborts — there's no half-written state — and commits automatically once all its requests have settled.

- **IndexedDB**: An asynchronous, transactional, origin-scoped object database built into the browser, holding megabytes of structured data without blocking the main thread. It's the right tool once you outgrow `localStorage`'s synchronous, string-only, ~5MB limits.

- **onupgradeneeded**: The callback that fires during `indexedDB.open(name, version)` when the database's schema needs creating or altering — it's the only place you're allowed to create or modify object stores.

- **origin storage quota**: The shared disk-space budget an origin gets from the browser, split between IndexedDB, Cache Storage, and other origin-scoped storage. DevTools → Application → Storage shows how much of it is used.

- **postMessage**: The only channel between a main thread and a Web Worker (or between tabs via `BroadcastChannel`). Data passed to it is deep-copied via structured clone, not shared by reference.

- **structured clone**: The deep-copy algorithm the browser uses to move data across a `postMessage` boundary — it serializes anything JSON-serializable plus typed arrays, Blobs, and similar, so the sender and receiver never share the same object in memory.

- **terminate()**: The method that forcibly stops a `Worker`. Call it during cleanup so navigating away doesn't leave an orphaned thread running.

- **Web Worker**: A JavaScript execution context that runs in a separate OS thread from the page, with no shared memory and no DOM access. It communicates with the main thread only via `postMessage`, which is what keeps the UI thread free to keep painting while expensive work runs elsewhere.

---

## Service Worker & caching — [L04](./lessons/L04-service-worker-shell.md)

- **activate event**: Fires on a Service Worker once it's ready to take control — the place to prune old cache versions (`caches.delete(oldKey)`) and, if you want it to control already-open tabs without a reload, call `clients.claim()`.

- **app shell**: The minimum set of HTML/CSS/JS a Service Worker precaches during the `install` event so the app can render something even before the network responds.

- **Cache Storage**: A separate, asynchronous API from `localStorage`, keyed by `CacheStorage.open(name)`, that stores `Request → Response` pairs. Versioning is manual — you bump the cache name, populate it fresh in `install`, and delete old names in `activate`.

- **cache-first**: A fetch-handling strategy that checks the cache first and only goes to the network on a miss (`caches.match(req) ?? fetch(req)`). Best for immutable, content-hashed assets like CSS and JS bundles.

- **clients.claim()**: Called during `activate` to make the Service Worker take control of already-open tabs immediately, instead of waiting for them to be reloaded.

- **fetch event**: Fires on the Service Worker for every request the page makes. Calling `event.respondWith(promise)` inside it makes whatever the promise resolves to become the response; skip the call and the request just goes to the network normally.

- **install event**: The first Service Worker lifecycle event, and your one chance to precache the app shell via `event.waitUntil(cache.addAll([...]))`. If any resource fails to cache, the entire install fails and the worker is discarded — deliberately, since a broken install is safer than a broken offline experience.

- **network-first**: A fetch-handling strategy that tries the network first and falls back to the cache on failure — good for API responses where freshness matters but an offline fallback is acceptable.

- **respondWith**: The method called inside a Service Worker's `fetch` handler (`event.respondWith(promise)`) that supplies the `Response` the page actually receives, letting the worker substitute a cached response for a network one transparently.

- **Service Worker**: A JavaScript file the browser installs as a persistent, off-main-thread network proxy sitting between the page and the internet. It intercepts every `fetch` the page makes and survives page closes, which is what makes offline support and background sync possible.

- **skipWaiting()**: Forces a waiting Service Worker to activate immediately, bypassing the safety gate that normally waits for all open tabs to close. Convenient in development, risky in production if the new worker expects a different cache format than tabs still running the old one.

- **waitUntil**: The method (`event.waitUntil(promise)`) that extends a Service Worker lifecycle event's lifetime until the given promise settles — used in `install` to make sure precaching finishes before the install is considered done.

- **Workbox**: Google's production library that wraps the raw Service Worker APIs into declarative strategy objects (`CacheFirst`, `NetworkFirst`, `StaleWhileRevalidate`), precache manifests, and expiration plugins — the thing to reach for once the hand-rolled patterns make sense.

---

## Realtime transports — [L05](./lessons/L05-realtime-transports.md)

- **101 Switching Protocols**: The HTTP status the server responds with to accept a WebSocket `Upgrade` request, at which point the underlying TCP connection is repurposed into a message-framed channel instead of a normal HTTP response.

- **EventSource**: The browser's built-in Server-Sent Events client. It handles opening the `text/event-stream` connection, parsing incoming messages, and — crucially — automatic reconnection using `Last-Event-ID`.

- **full-duplex**: A channel where both sides can send at any time independently, which is what a WebSocket becomes after its handshake — as opposed to SSE, which is one-way (server → browser) only.

- **Last-Event-ID**: A header the browser automatically sends back to the server when an `EventSource` reconnects, echoing the `id:` field the server stamped on the last event it successfully delivered — letting the server resume the stream without a gap.

- **long-poll**: A realtime pattern where the browser fires a normal HTTP request and the server deliberately doesn't respond until it has something to say (or a timeout hits), then the browser immediately fires another request. It looks like streaming from the outside but is really a treadmill of complete HTTP cycles — works through every proxy and firewall, at the cost of a full request per message.

- **Server-Sent Events**: A one-way, server-to-browser push mechanism built on a single long-lived HTTP GET with `Content-Type: text/event-stream`, consumed via the `EventSource` API.

- **text/event-stream**: The MIME type an SSE server responds with, keeping the response body open and writing newline-delimited `data: ...\n\n` messages over it indefinitely.

- **Upgrade handshake**: The initial HTTP request carrying an `Upgrade: websocket` header that kicks off a WebSocket connection. The server's `101 Switching Protocols` response accepts it and repurposes the TCP connection.

- **WebSocket**: A full-duplex, message-framed protocol that starts as an HTTP `Upgrade` handshake and then leaves both sides free to send at any time with only a 2–10 byte header per frame — no HTTP overhead per message. Reconnection is manual; the raw `WebSocket` object does not retry on its own.

---

## Page lifecycle & cross-tab — [L06](./lessons/L06-page-lifecycle-broadcast.md)

- **beforeunload**: An event that fires before the page unloads, but adding a listener for it disqualifies the page from BFCache in many browsers — `pagehide` is the safer, BFCache-compatible alternative for flushing unsaved state.

- **BFCache**: The back/forward cache — a browser optimization where a page being navigated away from is frozen in memory rather than destroyed, so navigating back restores it instantly with the DOM exactly as the user left it.

- **BroadcastChannel**: A named message bus scoped to the origin. Any tab, worker, or iframe on the same origin that opens a channel with the same name receives structured-cloned messages posted by any other participant — same-origin cross-tab communication with no server involved. Always `.close()` it on teardown.

- **DataTransfer.files**: The `FileList` available on a `drop` event's `dataTransfer` property, giving you the files a user dragged onto the page. Requires calling `e.preventDefault()` on `dragover` first, or the browser navigates to the file instead of letting you handle the drop.

- **event.persisted**: A boolean on `pagehide` and `pageshow` events. On `pagehide`, `true` means BFCache is taking the page rather than destroying it; on `pageshow`, `true` means the page is being restored from BFCache rather than freshly loaded.

- **FileReader**: The API that reads a `File` object's contents client-side — `readAsText`, `readAsArrayBuffer`, or `readAsDataURL` — with the result landing in `reader.result` once `reader.onload` fires. No network round trip involved.

- **IdleDeadline**: The object passed to a `requestIdleCallback` callback, exposing `deadline.timeRemaining()` so the callback can loop while there's spare time left and re-schedule itself once the budget runs out.

- **Page Lifecycle API**: The W3C spec codifying the states a page moves through — Active → Hidden → Frozen → Discarded, with a BFCache path back from Frozen to Resumed — via the `visibilitychange`, `pagehide`, and `pageshow` events.

- **pagehide**: Fires just before the page is unloaded or before it's frozen for BFCache — the last reliable point to flush unsaved state to storage, since a BFCache-frozen page can be silently discarded from that moment on.

- **pageshow**: Fires on initial page load (`persisted: false`) and on BFCache restore (`persisted: true`). On a BFCache restore, this is where you reinitialize live connections like WebSockets and BroadcastChannels, since the DOM survived but those did not.

- **requestAnimationFrame**: Schedules a callback to run right before the browser's next paint, synchronized with the display refresh (~16ms at 60Hz). Correct for animation and canvas drawing; auto-pauses on hidden tabs with no code required.

- **requestIdleCallback**: Schedules a callback to run when the browser has spare capacity at the end of a frame, handing it an `IdleDeadline` to budget against. Good for low-priority work like analytics or prefetch; not available in every browser (notably missing pre-Safari 16), so feature-detect or fall back to `setTimeout`.

- **visibilityState**: The `document` property read alongside `visibilitychange` events, holding `"visible"` or `"hidden"` depending on whether the tab is currently in view.

- **visibilitychange**: Fires on `document` when the tab becomes visible or hidden — switching tabs, minimizing the window — and is the hook for pausing expensive work while the tab isn't being looked at.

---

## Offline-first & streams — [L07](./lessons/L07-offline-first-pwa.md)

- **backpressure**: The mechanism by which a `ReadableStream`'s consumer controls the pace of production — `pull` is only called when the consumer is ready to receive more, so a slow reader doesn't get flooded with data it can't process yet.

- **Background Sync**: A Service Worker API (`SyncManager.register` plus a `sync` event handler) that lets a queued write get retried even after the page that queued it has closed — the platform doing the outbox drain for you instead of you doing it by hand.

- **navigator.onLine**: A boolean reflecting the browser's current network state, paired with `window.addEventListener('online'/'offline')` to react when connectivity changes.

- **offline-first**: A design stance where the network is treated as an enhancement rather than a requirement — writes are accepted locally and immediately, always, and reconciled with the server opportunistically when connectivity returns.

- **outbox pattern**: The core mechanism of offline-first apps — every write that can't reach the server immediately lands in a local, durable store (IndexedDB) and gets drained to the server later, on reconnect or via Background Sync.

- **pipeThrough**: The method that chains a `ReadableStream` through a `TransformStream`, producing a new `ReadableStream` of the transformed output — `readable.pipeThrough(transform)`.

- **ReadableStream**: Models a data source that produces chunks of data over time rather than all at once. Its `pull` method is called by the runtime only when the consumer is ready for more, which is the mechanism behind backpressure.

- **Response.body**: The `ReadableStream` every `fetch` `Response` exposes as its body, letting you `pipeThrough` a transform or process chunks as they arrive instead of waiting for the entire payload to buffer.

- **stale-while-revalidate**: A caching strategy that serves the cached response immediately while refreshing the cache in the background for next time — trading a possibly-stale response now for zero wait, with freshness catching up on the following request.

- **SyncManager**: The interface used from inside a Service Worker (`self.registration.sync`) to register a background sync request, which the browser will fire even after the page that made it has closed.

- **TransformStream**: Sits between a `ReadableStream` and a `WritableStream`, receiving chunks from the readable side and emitting transformed chunks to the writable side — chained onto a readable via `pipeThrough`.

- **WritableStream**: The sink end of a stream pipeline; it receives chunks written to it and does something with them, such as writing to a file or a socket.

---

## Shared memory & threads — [L08](./lessons/L08-shared-array-buffer.md)

- **Atomics**: The API of thread-safe operations (`add`, `load`, `store`, `wait`, `notify`) on typed arrays over a `SharedArrayBuffer` — the only safe way to mutate memory that multiple threads can see at once.

- **Atomics.wait / notify**: The mutex/semaphore primitive pair in `Atomics` — `wait` (Workers only) blocks a thread until `notify` is called on the same memory location by another thread, giving low-overhead thread coordination without message-passing overhead.

- **atomicity**: The guarantee that an operation like `Atomics.add(arr, i, n)` reads, modifies, and writes as a single, uninterruptible step, so no other thread can observe an intermediate state.

- **cross-origin isolation**: The security posture a page enters when it serves both `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`. It's the prerequisite for using `SharedArrayBuffer` and high-resolution timers, re-enabled after being withdrawn entirely following the Spectre CPU vulnerability.

- **Cross-Origin-Embedder-Policy**: The response header (`require-corp`) that, paired with COOP, unlocks cross-origin isolation. It blocks any sub-resource that doesn't explicitly opt in to being embedded via `Cross-Origin-Resource-Policy`.

- **Cross-Origin-Opener-Policy**: The response header (`same-origin`) that, paired with COEP, unlocks cross-origin isolation by preventing the page from being embedded in an attacker-controlled opener frame.

- **Cross-Origin-Resource-Policy**: The header (`cross-origin`) a sub-resource must send to opt in to being loaded by a page that has set `Cross-Origin-Embedder-Policy: require-corp`.

- **crossOriginIsolated**: The boolean property on `window` (and worker global scope) that reports whether COOP and COEP are both active — the runtime check to make before allocating a `SharedArrayBuffer` or relying on high-resolution `performance.now()`.

- **data race**: The hazard of unsynchronized concurrent access to shared memory — two threads can both read the same value, both compute an update, and both write it back, silently losing one of the updates. `Atomics` exists to prevent exactly this.

- **performance.now()**: A high-resolution wall-clock timer used to measure elapsed time, such as comparing a serial computation's runtime against a parallel one across multiple Workers.

- **sequential consistency**: The guarantee `Atomics` operations provide that they form a global "happens-before" order — the CPU and compiler cannot reorder them past each other, so all threads agree on the order in which atomic operations occurred.

- **SharedArrayBuffer**: A fixed-length raw byte buffer that multiple Web Workers can hold live views into simultaneously — unlike a regular `postMessage` transfer, which copies (or moves) the data, an SAB is genuinely shared physical memory across threads.

---

## Capability strategy & security headers — [L09](./lessons/L09-capability-detection.md)

- **browserslist**: The bundler config that names which browsers a project targets, driving which polyfills tools like `core-js`/`babel-preset-env` inject — the source of truth for "how old a browser do we still support."

- **Cache-Control: immutable**: A response header telling caches a hashed, versioned static asset will never change, so it can be cached for a long time with no revalidation cost.

- **CompressionStream**: A native browser API for gzip/deflate compression built on the Streams API, usable as a drop-in replacement for a shipped JS compression library on browsers that support it.

- **Content-Security-Policy**: A response header that restricts which script sources a page is allowed to load from, mitigating XSS. `'unsafe-inline'` appearing in its value is a common smell indicating the policy isn't actually restricting inline scripts.

- **Content-Security-Policy-Report-Only**: A variant of CSP that reports policy violations to a collection endpoint without actually blocking anything — the recommended way to roll out a new policy, collecting real violations before switching to enforcement.

- **feature detection**: Checking whether a specific API is present on the current object (`'api' in window` or `typeof API !== 'undefined'`) before using it, rather than inferring browser capability from the user agent string.

- **Navigation API**: A modern API (`'navigation' in window`) for intercepting and controlling SPA navigation, including back/forward and external links — where unsupported, the fallback is `history.pushState`, which lacks that interception.

- **Origin Trial**: A mechanism for testing a pre-GA browser feature in production on a specific origin, without a browser flag — you register the origin, get a token, and embed it as a `<meta>` tag or `Origin-Trial` header to turn the feature on for that origin only.

- **Permissions-Policy**: A response header that explicitly denies browser capabilities (camera, microphone, geolocation, etc.) an app doesn't use — the principle being to claim only what's actually needed.

- **polyfill**: A JS shim or older API/vendor-prefixed form that reproduces a missing native capability, loaded only for the clients that actually lack the feature rather than shipped to everyone.

- **scheduler.postTask**: A priority-aware task scheduling API (`'scheduler' in window && typeof scheduler.postTask === 'function'`); where unsupported, the fallback is `queueMicrotask` for high priority and `setTimeout(fn, 0)` for background work, neither of which carries real priority semantics.

- **showOpenFilePicker**: The entry point to the File System Access API (`'showOpenFilePicker' in window`), available only in Chromium browsers; falls back first to `<input webkitdirectory>` and, failing that, to `FileReader`-only with no save-back capability.

- **startViewTransition**: The entry point to the View Transitions API (`'startViewTransition' in document`) for animated in-page transitions; where unsupported, the fallback is an instant swap with no animation.

- **UA sniffing**: Inferring browser identity or capability from `navigator.userAgent` — unreliable because UA strings are spoofable, stale, and don't reveal whether a specific version actually has a given feature. Feature detection is always the correct alternative.

- **Vary: Accept-Encoding**: A response header ensuring compressed and uncompressed versions of a resource aren't served interchangeably by intermediate caches that don't know the difference.

---

## WebRTC — [L10](./lessons/L10-webrtc-p2p-datachannel.md)

- **addIceCandidate**: The `RTCPeerConnection` method that feeds a remote peer's gathered ICE candidate into the local ICE engine, so it can run connectivity checks against it.

- **DTLS**: The encryption handshake that runs once a working ICE candidate pair is found — like TLS, but for UDP. Data channels ride on top of it via SCTP-over-DTLS.

- **getStats()**: A method on `RTCPeerConnection` giving programmatic access to connection statistics — round-trip time, bytes sent/received, which ICE candidate pair is in use — useful for real-user monitoring and health dashboards.

- **host candidate**: An ICE candidate representing a peer's local network interface address (e.g. `192.168.x.x`) — the simplest possible connection path, viable only when both peers are on the same local network.

- **ICE**: Interactive Connectivity Establishment — the process by which two WebRTC peers gather and test candidate network paths (host, server-reflexive, relay) in parallel and settle on the best working pair.

- **ICE candidate**: A single possible network path a peer could be reached at — host, server-reflexive (via STUN), or relay (via TURN) — sent to the other peer over the signaling channel via `onicecandidate`.

- **NAT traversal**: The general problem WebRTC's ICE/STUN/TURN machinery solves — getting two peers, each potentially behind a router doing network address translation, to establish a direct connection despite neither having a directly reachable public address.

- **offer/answer**: The SDP negotiation exchange — Peer A calls `createOffer()` describing its capabilities, Peer B responds with `createAnswer()`, and both sides call `setLocalDescription`/`setRemoteDescription` to agree on what they're connecting as.

- **relay candidate**: An ICE candidate routed through a TURN server, used only when no direct path (host or server-reflexive) works — every byte physically passes through the TURN server, making it a bandwidth cost, not a default.

- **RTCDataChannel**: The bidirectional data channel created via `pc.createDataChannel(label, options)` on the initiating peer and received via `pc.ondatachannel` on the other side. Once `onopen` fires, `channel.send()` moves text or binary data directly between peers with no server in the path.

- **RTCPeerConnection**: The core WebRTC object managing ICE negotiation, DTLS encryption, media transport, and the data channel all together — the object every other WebRTC term hangs off of.

- **SCTP-over-DTLS**: The transport `RTCDataChannel` messages actually ride on — SCTP framing running on top of the DTLS-encrypted connection, giving configurable ordering and reliability per channel.

- **SDP**: Session Description Protocol — the blob format produced by `createOffer()`/`createAnswer()` describing a peer's capabilities: codecs, ICE credentials, DTLS fingerprint. Exchanging SDP is how both peers agree on what they're connecting as.

- **server-reflexive candidate**: An ICE candidate representing a peer's public IP/port as seen from outside its NAT, discovered by asking a STUN server — like checking a mirror outside to read your own visitor badge.

- **setLocalDescription**: The `RTCPeerConnection` call that applies a peer's own offer or answer and starts ICE candidate gathering.

- **setRemoteDescription**: The `RTCPeerConnection` call that applies the description received from the other peer, after which each side knows what the other is connecting as.

- **signaling server**: The out-of-band channel two WebRTC peers use to exchange SDP offers/answers and ICE candidates before a direct connection exists. WebRTC deliberately doesn't specify what this is — a WebSocket, plain HTTP, anything works, since it's only needed for the initial address swap.

- **STUN**: A server that tells a peer its own public IP and port as seen from outside its NAT, enabling server-reflexive candidates — checking the mirror outside to read your own visitor badge.

- **TURN**: A relay server that physically forwards every packet between two peers when no direct path works (symmetric NAT, restrictive firewall) — a guaranteed-connectivity fallback that costs bandwidth, configured in `iceServers` alongside STUN.

- **WebRTC**: The browser API that establishes a direct, encrypted, peer-to-peer channel between two devices, so that once the connection is up, no server relays the actual data — only the initial signaling exchange needs an intermediary.
