# Web Platform APIs

## The ladder

1. [DOM + fetch + storage](./lessons/L01-dom-fetch-storage.md) — Builds a no-framework app on the browser's five primitives — DOM node creation, event listeners, localStorage with JSON round-tripping, timers, and fetch — with a mount/teardown contract that clears its own intervals.
2. [AbortController + Observers](./lessons/L02-abort-intersection-observer.md) — Replaces polling with the three built-in observers (Intersection, Resize, Mutation) plus event delegation, and uses AbortController as the universal off-switch for cancelling an in-flight fetch.
3. [Web Workers + IndexedDB](./lessons/L03-worker-indexeddb.md) — Moves a blocking prime sieve into a blob-URL Web Worker to prove the main thread stays alive, and drives raw IndexedDB open/upgrade/transaction/request flow as the async structured successor to localStorage.
4. [Service Worker Shell](./lessons/L04-service-worker-shell.md) — Registers a Service Worker as a programmable network proxy — precaching an app shell in install, pruning caches in activate, and implementing cache-first and network-first branches inside respondWith.
5. [Realtime transports](./lessons/L05-realtime-transports.md) — Runs long-poll, SSE, and WebSocket side by side and compares them on direction, per-message overhead, reconnect model, and proxy compatibility.
6. [Page Lifecycle + BroadcastChannel](./lessons/L06-page-lifecycle-broadcast.md) — Treats the tab as a managed process — visibilitychange, pagehide/pageshow and BFCache, cross-tab BroadcastChannel, rAF vs rIC scheduling, and client-side file reads via drag-drop and FileReader.
7. [Offline-first PWA](./lessons/L07-offline-first-pwa.md) — Composes the earlier pieces into an IndexedDB outbox that accepts writes with no network and drains on reconnect, alongside a ReadableStream/TransformStream pipeline that demonstrates backpressure.
8. [SharedArrayBuffer + Atomics](./lessons/L08-shared-array-buffer.md) — Removes the structured-clone copy cost with genuinely shared memory across N workers, using Atomics for race-free progress counters, gated on COOP/COEP cross-origin isolation.
9. [Platform Capability Strategy](./lessons/L09-capability-detection.md) — Turns browser support into policy: object-probe feature detection, a native/polyfill/unavailable three-tier ladder, Origin Trials, and a required-vs-recommended edge header table.
10. [WebRTC P2P Data Channel](./lessons/L10-webrtc-p2p-datachannel.md) — Executes the full offer/answer SDP ceremony and ICE candidate exchange over an in-page signaling bus, ending in an encrypted RTCDataChannel whose bytes never touch the server.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
