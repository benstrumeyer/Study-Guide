# Service Worker Shell

> A Service Worker is a programmable network proxy living between your page and the internet — it intercepts every `fetch` call and decides whether to serve from cache, hit the network, or return something else entirely.

## Intuition

Think of a Service Worker like a **diligent assistant** stationed at your building's mailroom. Every package (network request) that leaves or enters goes through them. On their first day (install), they stock a backroom shelf (Cache Storage) with the essentials — the HTML, CSS, and JS your app needs to open. After that, any time your app asks for something:

- **Cache-First**: the assistant checks the shelf first. If it's there, the delivery happens instantly, no trip to the post office. Only when the shelf is empty do they go to the network.
- **Network-First**: the assistant tries the post office first — they want the freshest version. But if the post office is closed (offline), they fall back to whatever's on the shelf.

The key insight: **the page never knows the difference**. It just calls `fetch()` and gets a `Response` back. The SW intercepts silently.

## What's actually happening

**Registration** happens in JavaScript on the page: `navigator.serviceWorker.register('/sw.js')`. The browser downloads `/sw.js` and runs it in a separate thread — no DOM access, no shared memory with the page.

**The install event** fires first. This is your chance to pre-cache the *app shell* (the minimum HTML/CSS/JS to render anything). You call `event.waitUntil(cache.addAll([...]))` — if any resource fails to cache, the entire install fails and the SW is discarded. This is deliberate: a broken install is safer than a broken offline experience.

**The activate event** fires when the SW is ready to take control. Here you prune old cache versions (`caches.delete(oldKey)`) and call `clients.claim()` so the SW controls already-open tabs without a reload.

**The fetch event** fires for *every* request the page makes. Inside, you call `event.respondWith(promise)` — whatever that promise resolves to becomes the response. If you don't call `respondWith`, the request goes to the network normally.

**Caching strategies** are just decision trees inside the fetch handler:

- *Cache-First*: `const cached = await caches.match(req); if (cached) return cached; return fetch(req)` — great for immutable assets (CSS, JS with content hashes).
- *Network-First*: `try { const res = await fetch(req); cache.put(req, res.clone()); return res; } catch { return caches.match(req); }` — great for API responses where freshness matters but offline fallback is acceptable.

**`skipWaiting()`** forces a waiting SW to activate immediately, bypassing the "wait until all tabs are closed" safety gate. Useful in development; risky in production if the new SW expects a different cache format.

**Cache Storage** is a separate API from `localStorage` — async, keyed by `CacheStorage.open(name)`, storing `Request → Response` pairs. You manage versioning manually: bump the cache name, populate fresh copies in `install`, delete old names in `activate`.

## Walkthrough

The demo has three panels, all connected.

**Lifecycle panel.** Click *Register SW* to step through install → waiting → active. The four phase indicators light up in sequence. During install you can watch the app shell resources populate the cache in real time. The *skipWaiting()* button becomes available during the waiting phase — clicking it forces immediate activation. *Unregister* tears everything down and clears both caches, letting you start over.

**Cache Storage inspector.** Two panes show `app-shell-v1` and `runtime-v1` live. `app-shell-v1` fills during install with the three precached shell files. `runtime-v1` populates lazily as API routes are fetched for the first time — this is the *stale-while-revalidate / network-first* dynamic cache growing at runtime.

**Fetch interceptor.** Once the SW is active, the URL buttons fire simulated `fetch()` calls. Toggle between *Cache-First* and *Network-First* before firing to see the log change. For cache-first: a shell resource hits immediately (green "HIT"); an API route misses on first fetch (amber), goes to network, and then hits on subsequent fetches. For network-first: the demo has a ~30% random network-fail rate to show the offline fallback path — you'll see the log show "network failed → stale fallback" when that triggers.

**The log** shows every step: the cache lookup, the hit/miss verdict, the network round-trip, and the `cache.put` that stores runtime responses. This is the exact decision tree that runs inside a real `fetch` event handler.

The teaching moment: **reload is no longer required for a cache hit**. The SW is installed once and then silently serves from cache on every subsequent request, making the app load instantly and work offline.

## Tools

- **Service Worker API** (`navigator.serviceWorker.register`, `install`/`activate`/`fetch` events, `event.waitUntil`, `event.respondWith`) — the hook points for every SW feature; use when you need offline support, push notifications, or background sync.
- **Cache Storage API** (`caches.open`, `cache.addAll`, `cache.match`, `cache.put`, `cache.delete`) — the persistent `Request → Response` store the SW reads from; versioned by name, managed entirely by your code.
- **`skipWaiting()` + `clients.claim()`** — lifecycle escape hatches; `skipWaiting` forces immediate activation, `clients.claim` takes control of open tabs; use both during development, be careful in production.
- **DevTools → Application → Service Workers** — inspect registration state, force update, send `skipWaiting`, trigger push/sync events; the primary debugging panel.
- **DevTools → Application → Cache Storage** — browse every cached `Request → Response` pair by cache name; essential for verifying what got precached and what's stale.
- **DevTools → Network tab → "Offline" checkbox** — simulate going offline to verify your fallback strategy actually works end-to-end.
- **DevTools → Network tab → "Service Worker" column** — shows `(ServiceWorker)` in the initiator when a response came from the SW, vs a direct network hit.
- **Workbox** (Google) — a production library that wraps the raw SW APIs with strategy objects (`CacheFirst`, `NetworkFirst`, `StaleWhileRevalidate`), precache manifests, and expiration plugins; reach for it instead of hand-rolling once the PoC patterns are understood.
