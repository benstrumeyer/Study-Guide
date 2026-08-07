# Web Platform APIs: A Standalone Mini-Course

This lesson consolidates a 10-part study guide on browser-native platform APIs — everything the browser gives you *before* you reach for a framework or library. Each part below was originally its own hands-on proof-of-concept; here they're taught together as one arc, from "the browser is already an application platform" (Part 1) all the way to "the browser is an OS-grade multi-threaded, offline-capable, peer-to-peer runtime" (Part 10).

**Why this matters:** every framework you use — React, Vue, Socket.io, Workbox — is a convenience layer over exactly these primitives. Knowing the primitives means you can debug when the abstraction leaks, choose the right tool without cargo-culting, and build things frameworks don't cover (a Service Worker, a WebRTC connection, a Web Worker).

**How to use this lesson:** read a Part, then try to explain its "what's actually happening" section out loud before moving on. Each Part ends with a **Try it / ask yourself** prompt — use those as springboards for spoken Q&A. Nothing here depends on any other file.

## The Map

| Part | Title | Core Question It Answers |
|---|---|---|
| 1 | DOM + fetch + storage | How does a page render, remember, and talk to a server with zero frameworks? |
| 2 | AbortController + Observers | How do you react to structural change and cancel async work without polling? |
| 3 | Web Workers + IndexedDB | How do you get a second thread and a real async database, both built in? |
| 4 | Service Worker Shell | How does a page work offline and load instantly on repeat visits? |
| 5 | Realtime transports | When the server needs to push data, which of three transports do you pick? |
| 6 | Page Lifecycle + BroadcastChannel | How does the browser manage a backgrounded tab, and how do tabs talk to each other? |
| 7 | Offline-first PWA | How do writes survive being offline, and how do you stream data as it arrives? |
| 8 | SharedArrayBuffer + Atomics | How do multiple threads share the same memory safely? |
| 9 | Platform Capability Strategy | How do you ship features that not every browser supports yet, safely? |
| 10 | WebRTC P2P Data Channel | How do two browsers talk directly, with no server in the middle? |

---

## Part 1 — DOM + fetch + storage

**The big idea:** before any framework, the browser already gives you everything needed to build UI (the DOM), respond to people (events), remember things across visits (storage), keep time (timers), and talk to servers (`fetch`).

**Intuition anchors:**
- `localStorage` is a sticky note on the fridge — close the kitchen, come back tomorrow, the note's still there. A plain JS variable is a thought you forget the second you leave the room: gone on reload.
- An event listener is a doorbell wired once: "when *click* happens, run this."
- `fetch` hands you a claim ticket (a `Promise`) immediately; the actual goods (the data) arrive later — which is why you `await` it rather than getting a value on the spot.

**What's actually happening:**

The **DOM** is a live object tree representing the page. `document.createElement` builds nodes; `append`/`replaceChildren` attach them, which is what triggers the browser to render. **Events** flow through that tree in three phases — capture down, target, then bubble back up — and `addEventListener(type, handler)` subscribes to them. You must remove listeners and timers on teardown or you leak memory (every framework's cleanup hook — React's `useEffect` return function included — exists to formalize this discipline).

**Storage**: `localStorage` and `sessionStorage` are synchronous, string-only key/value stores scoped to the origin. `localStorage` persists across browser sessions; `sessionStorage` clears when the tab closes. Because they only store strings, structured data has to be `JSON.stringify`'d going in and `JSON.parse`'d coming out. Their async, transactional, large-capacity sibling is **IndexedDB** — reach for it once you outgrow simple key/value pairs (covered in Part 3).

**Timers** (`setInterval`/`setTimeout`) schedule callbacks as macrotasks on the event loop. **`fetch`** returns a `Promise` that resolves to a `Response` object; you `await` the *body* separately (`.json()`, `.text()`) because response bodies stream in rather than arriving all at once.

**The teaching pattern:** a no-framework bookmark app. It reads `localStorage`, parses it (defaulting to an empty array), and renders a list. Adding an item — via button click or Enter keydown, both wired to the same handler — pushes to the array, re-stringifies it back to storage, and rebuilds the list with `createElement`. The payoff moment: **reload the page and the items are still there**, because the source of truth lives on the fridge, not in a variable that dies with the page. A `setInterval` clock demonstrates live DOM mutation driven by a timer. A `fetch` button (against a `data:` URL so it works with no network) shows the Promise lifecycle end to end. And critically, the mount function returns a **teardown** that clears the interval and empties the root — without it, navigating away would leave a ticking clock running forever, invisible and leaking.

**Try it / ask yourself:** Why does `fetch` return a Promise instead of the data directly? What breaks if you forget to `clearInterval` on teardown?

---

## Part 2 — AbortController + Observers

**The big idea:** the browser ships three built-in observer types that let you react to structural change instead of polling for it, plus a universal cancellation primitive for async work that outlives its usefulness.

**Intuition anchors:**
- **IntersectionObserver** is a tripwire on a sentinel element: it tells you the instant that element enters the viewport — no `scroll` listeners, no manual `getBoundingClientRect()` polling loop.
- **ResizeObserver** is a tape measure that re-reads itself the moment a box changes shape — catching CSS grid/flex changes that `window.resize` (which only fires on *viewport* resize) would completely miss.
- **MutationObserver** is a security camera aimed at a DOM node: "tell me every time a child is added, removed, or an attribute/text changes."
- **AbortController** is a plug you create before starting cancellable work; you hand its `.signal` to anything that accepts one, and calling `.abort()` yanks the plug for everyone holding a reference.

**What's actually happening:**

`new AbortController()` gives you a `controller` (call `.abort()` on it) and `controller.signal` (a read-only `AbortSignal` you pass to `fetch`, `addEventListener`, or your own async code). Calling `.abort()` flips the signal to `aborted: true`, fires an `'abort'` event, and any `fetch` holding that signal rejects with `DOMException { name: 'AbortError' }`. This is the correct way to cancel an in-flight request — it closes the race between "user navigated away" and "the response finally arrives."

**Event delegation** is a related pattern, not an observer, but solves the same class of problem: instead of one listener per list item, attach a single `click` listener to the parent container. Because events bubble, a click on any child bubbles up; inside the handler, `event.target.closest('[data-post-id]')` finds which specific item was actually clicked. One listener now handles arbitrarily many children — including ones added *after* the listener was attached, which is exactly what infinite scroll needs.

**IntersectionObserver**: `new IntersectionObserver(callback, options)` watches whether an element intersects the viewport (or a scroll container). The callback receives entries with `isIntersecting` (boolean) and `intersectionRatio` (0–1). Attach it to a zero-height sentinel at the bottom of a list; when it becomes visible, load the next page; call `observer.disconnect()` once there's nothing left to load.

**ResizeObserver**: `new ResizeObserver(callback)` fires whenever an observed element's content box changes size, for *any* reason — CSS, flex reflow, JS-driven change. The callback gets `ResizeObserverEntry[]`; `entry.contentRect.width/height` gives you the numbers. Always `.disconnect()` on teardown, because a live observer holds a reference to the element and blocks garbage collection.

**MutationObserver**: `new MutationObserver(callback)` watches a DOM subtree per a config object — `{ childList: true }` for add/remove, `{ attributes: true }` for attribute changes, `{ characterData: true }` for text changes. Each `MutationRecord` carries `addedNodes`/`removedNodes` NodeLists. `.disconnect()` stops it.

**The teaching pattern:** an infinite-scroll feed (left column) paired with three observer demo panels (right column). The sentinel div triggers `loadPage()`, which creates a fresh `AbortController`, fires a fake-delayed fetch, and shows a cancel button. Hitting cancel fires `.abort()`, the fetch rejects with `AbortError`, and the UI reflects it — then scrolling again spins up a brand-new controller (the old, aborted one is simply discarded, never reused). Meanwhile a single delegated click listener on the feed container proves you don't need per-card listeners. The resize panel proves `window.resize` would miss a manually-dragged box. The mutation panel logs every `addedNodes`/`removedNodes` event as nodes are added and removed by button clicks. Teardown disconnects all three observers and aborts any in-flight fetch — otherwise navigating away leaves live observers watching detached elements.

**Try it / ask yourself:** Why is event delegation essential for lists whose items are added dynamically? What's the actual mechanism by which `.abort()` causes a `fetch` promise to reject?

---

## Part 3 — Web Workers + IndexedDB

**The big idea:** the browser gives you a second thread (Web Workers) and a real async, transactional database (IndexedDB) — both built in, no install required — and together they let an app stay responsive while working with real data, even offline.

**Intuition anchors:**
- A Web Worker is a second chef in a back kitchen: you shout the order through a window (`postMessage`), they work independently, and shout the result back. The dining room (your UI) never stops running.
- `localStorage` vs IndexedDB: localStorage is a sticky note — grab it fast, but tiny, string-only, and it blocks the whole browser to read/write. IndexedDB is a filing cabinet with locked drawers (transactions) — holds megabytes of *structured* data, reads/writes are async so the UI thread never stalls, and a transaction either fully commits or fully rolls back, no half-written state.

**What's actually happening:**

**Web Workers** run in a genuinely separate OS thread. The main thread and worker share *no memory by default* — data crossing the boundary is deep-copied via **structured clone** (handles anything JSON-serializable, plus typed arrays, Blobs, etc.). No shared memory means no race conditions, but it also means a worker has zero DOM access — it can only compute and message back. `new Worker(url)` boots it; `worker.postMessage(data)` sends a clone to the worker's `self.onmessage`; the worker replies via `self.postMessage(result)`, received on `worker.onmessage`. For raw speed, you can `transfer` ownership of typed arrays (zero-copy) instead of cloning them.

**IndexedDB**'s full flow: `indexedDB.open(name, version)` opens or creates a database, and `onupgradeneeded` fires when the schema needs to change (this is where object stores get created/altered). Every read/write happens inside a **transaction** (`db.transaction(store, mode)`, mode `'readonly'` or `'readwrite'`). The object store (`tx.objectStore(name)`) exposes request-based methods — `.add()`, `.put()`, `.delete()`, `.getAll()` — each returning an `IDBRequest` you listen to via `.onsuccess`/`.onerror`. The transaction auto-commits once every request has settled and none are pending. The raw API is intentionally low-level and notoriously verbose; wrapper libraries like Dexie.js exist specifically to hide this boilerplate in production.

**The teaching pattern:** two independent panels. Left: a continuously-spinning animation proves the UI thread is alive. Running a 500,000-number prime sieve **synchronously on the main thread** freezes the spinner dead — visible, undeniable proof that JS is single-threaded and a long loop blocks everything, including rendering. Running the *identical* computation inside a Worker (inlined via a Blob URL, so no separate file is needed) keeps the spinner alive; `postMessage` fires the work, the main thread returns to event-loop duty immediately, and `onmessage` delivers the result seconds later with zero freeze. Right: an IndexedDB-backed notes app — adding a note opens a `'readwrite'` transaction, `.add()`s it, waits for `oncomplete`, then re-reads everything with a `'readonly'` transaction. Reload the page: notes survive, because IndexedDB persists to disk. Teardown terminates any live worker, revokes the Blob URL, and closes the DB connection.

**Try it / ask yourself:** Why can't a Web Worker touch the DOM? Why does IndexedDB use transactions instead of just writing directly to the store?

---

## Part 4 — Service Worker Shell

**The big idea:** a Service Worker is a programmable network proxy that sits between your page and the internet, intercepting every `fetch` and deciding whether to serve from cache, hit the network, or return something else entirely.

**Intuition anchor:** a diligent assistant stationed at your building's mailroom — every package (request) passes through them. On day one (install), they stock a backroom shelf (Cache Storage) with the essentials. After that: **Cache-First** checks the shelf before ever going to the post office; **Network-First** tries the post office first (freshest version) but falls back to the shelf if it's closed (offline). Critically: **the page never knows the difference** — it just calls `fetch()` and gets a `Response` back.

**What's actually happening:**

**Registration** happens from page JS: `navigator.serviceWorker.register('/sw.js')`. The browser downloads and runs `sw.js` in a separate thread — no DOM access, no shared memory with the page.

The **install** event fires first — your one chance to pre-cache the *app shell* (the minimum HTML/CSS/JS needed to render anything at all). You call `event.waitUntil(cache.addAll([...]))`; if any single resource fails to cache, the *entire install fails* and the SW is discarded — deliberately, because a broken install is safer than a broken offline experience.

The **activate** event fires when the SW is ready to take over. Here you prune old cache versions (`caches.delete(oldKey)`) and call `clients.claim()` so the SW controls already-open tabs without requiring a reload.

The **fetch** event fires for every request the page makes. `event.respondWith(promise)` — whatever that promise resolves to *becomes the response*. Skip calling it, and the request just goes to the network normally. Caching strategies are literally decision trees inside this handler: **Cache-First** (`caches.match(req)`, return if found, else `fetch`) suits immutable, content-hashed assets; **Network-First** (try `fetch`, `cache.put` on success, fall back to `caches.match` on failure) suits API responses where freshness matters but an offline fallback is acceptable.

**`skipWaiting()`** forces a waiting SW to activate immediately, bypassing the safety gate that normally waits for all tabs to close — useful in dev, risky in production if the new SW expects a different cache format than the old one left behind. **Cache Storage** is a wholly separate API from `localStorage` — async, keyed by `CacheStorage.open(name)`, storing `Request → Response` pairs; you version it manually by bumping the cache name, populating fresh copies in `install`, and deleting old names in `activate`.

**The teaching pattern:** a lifecycle panel steps through install → waiting → active with live indicators, letting you trigger `skipWaiting()` mid-flight or unregister to reset. A Cache Storage inspector shows `app-shell-v1` (fills during install) and `runtime-v1` (grows lazily as routes are fetched — the network-first dynamic cache in action) live. A fetch interceptor fires simulated requests and logs the exact decision path: cache lookup → hit/miss verdict → network round-trip → `cache.put`. Toggling Cache-First vs Network-First and firing the same URL shows the behavioral difference directly — including a simulated ~30% network-fail rate that demonstrates the offline fallback path for network-first. The core teaching moment: **reload is no longer required for a cache hit** — the SW serves from cache silently on every subsequent request.

**Try it / ask yourself:** Why does a single failed resource fail the *entire* install? When would you choose Network-First over Cache-First for a given resource?

---

## Part 5 — Realtime transports

**The big idea:** when the server needs to push data to the browser, there are three real choices — long-poll, SSE, and WebSocket — and picking wrong costs you complexity, compatibility, or efficiency.

**Intuition anchors (a live scoreboard):**
- **Long-poll** is calling a hotline and waiting on hold — dial in, the operator says "hold on," reads you the score the instant it changes, you hang up, and immediately dial again. Every piece of news costs a full phone call.
- **SSE (Server-Sent Events)** is subscribing to a radio station — tune in once, the broadcaster keeps talking. You can't talk back over the same channel, but for one-way news it's beautifully simple.
- **WebSocket** is a walkie-talkie — one quick handshake, then both sides can talk any time with near-zero overhead per message. Ideal when the browser needs to send too (chat, collaborative docs, games).

**What's actually happening:**

**Long-poll**: the browser fires a normal HTTP request; the server deliberately *doesn't respond* until it has something to say (or hits a timeout). The instant a response lands, the browser fires another request immediately. It looks like streaming from the outside, but under the hood it's a treadmill of complete HTTP cycles — every cycle pays the full cost (connection overhead, headers, status codes). Its one virtue: it works with literally every proxy, CDN, and firewall ever built.

**SSE**: the browser opens one HTTP GET with `Accept: text/event-stream`; the server responds `Content-Type: text/event-stream` and keeps the body open, writing newline-delimited `data: ...\n\n` messages forever. The `EventSource` browser API handles parsing, buffering, and — crucially — **automatic reconnection** using the `Last-Event-ID` header: the server stamps each event with an `id:`, and on reconnect the browser sends that ID back so the server can resume without a gap. SSE rides plain HTTP, so CDNs/proxies handle it natively. It is **one-way only** (server → browser).

**WebSocket**: starts as an HTTP request carrying `Upgrade: websocket`; the server replies `101 Switching Protocols` and the TCP connection is *repurposed* as a message-framed, binary-capable, full-duplex channel. After the handshake, each message costs only a tiny 2–10 byte frame header — no HTTP overhead per message, which matters enormously at scale (a million messages/sec as a million HTTP round-trips vs. a million 10-byte frames on persistent connections). It's fully **bidirectional** — `ws.send()` from the browser reaches the server on the same socket. But reconnection is entirely manual; the raw `WebSocket` object never retries on its own (libraries like `reconnecting-websocket` or `socket.io` add that).

**Reconnection behavior differs by design**: long-poll is immune by construction (the next poll just succeeds); SSE reconnects automatically; WebSocket reconnects only if *you* implement it.

**The teaching pattern:** all three transports run simultaneously so you can compare behavior directly. Each panel logs its transport-specific network events (WebSocket: Upgrade handshake then frames; SSE: single GET then `data:` events; long-poll: a separate `GET /poll → 200 OK` line per event). A stats row tracks messages delivered, requests made, and reconnects — running all three at the same rate shows WebSocket and SSE making roughly two total requests each (initial + post-reconnect), while long-poll's request count climbs with *every single event*. A simulated disconnect after several ticks shows WebSocket needing a fresh Upgrade handshake, while SSE reconnects with `Last-Event-ID` already primed. A tradeoff table sums up protocol, direction, send ergonomics, per-message overhead, reconnect model, and proxy compatibility — the actual axes for a real architecture decision.

**Try it / ask yourself:** Why does long-poll's request count scale with the number of events while the other two don't? Why is SSE one-way by design rather than a limitation someone forgot to fix?

---

## Part 6 — Page Lifecycle + BroadcastChannel

**The big idea:** the browser is not just a renderer — it's an operating system for your tab, managing visibility, freezing, caching, and inter-tab communication, all without any server involved.

**Intuition anchors:**
- **BroadcastChannel** is a walkie-talkie network for every same-origin tab — say something on channel "myapp" and every other tab tuned in hears it instantly, no WebSocket, no server, no polling.
- **Page lifecycle** is the browser telling your code "we're putting you to sleep" (hidden, possibly frozen for BFCache) or "you're back" (pageshow restored). Miss the signal and you lose your last chance to save unsaved state before a silent freeze.
- **requestAnimationFrame (rAF)** asks the browser "call me right before your next paint" — frame-synchronized, perfect for animation, wrong for background work.
- **requestIdleCallback (rIC)** asks "call me when you have nothing urgent to do," handing you a deadline object — perfect for analytics, prefetch, or low-priority processing.
- **File API / drag-drop** reads a dropped file's bytes directly from disk into JS, no upload involved; `FileReader` is the bridge.

**What's actually happening:**

**BroadcastChannel**: `new BroadcastChannel(name)` opens a named message bus scoped to the origin (scheme + host + port). Any tab, worker, or iframe on the same origin opening a channel with that same name participates. `postMessage(data)` sends structured-cloned data to every *other* subscriber — never yourself. `bc.close()` unsubscribes; skip it on teardown and the channel stays open, leaking.

**Page lifecycle**: the Page Lifecycle API codifies the states a page moves through — Active → Hidden → Frozen → Discarded, with a BFCache path (Frozen → Resumed). Three events matter: `visibilitychange` fires on tab visible/hidden transitions (check `document.visibilityState`) — use it to pause expensive work when hidden. `pagehide` fires right before unload *or* before BFCache freeze; `event.persisted === true` means BFCache is taking the page — this is your **last reliable flush point** to write unsaved data. `pageshow` fires both on initial load (`persisted: false`) and on BFCache restore (`persisted: true`) — on restore the DOM is exactly as the user left it, so reinitialize connections (WebSocket, BroadcastChannel) here. `beforeunload` is explicitly **not BFCache safe** — adding that listener disqualifies the page from BFCache in many browsers; prefer `pagehide`.

**rAF vs rIC**: `requestAnimationFrame(cb)` calls `cb` with a high-res timestamp on the next vsync-aligned frame (~16ms at 60Hz), running during the browser's render steps in sync with painting — use for animation and canvas work, never for heavy computation that would block the frame. `requestIdleCallback(cb, { timeout })` calls `cb` with an `IdleDeadline` when the browser has spare capacity at frame's end; `deadline.timeRemaining()` tells you how much time is left, so you loop while positive and re-schedule; the `timeout` is a hard cap forcing the callback to fire even if idle time never arrives. Not universally available (notably missing pre-Safari 16) — feature-detect or polyfill with `setTimeout`.

**File API**: `e.dataTransfer.files` in a `drop` handler gives a `FileList`; create a `FileReader`, call `readAsText`/`readAsArrayBuffer`/`readAsDataURL`, and listen for `reader.onload` — the result lands in `reader.result`. Entirely client-side, no network.

**The teaching pattern:** left column combines a lifecycle panel (badge flips "hidden"/"visible" on tab switch; `pagehide` flushes a textarea to `localStorage` synchronously, so a BFCache-frozen-then-restored page doesn't show stale storage) with a shared-note textarea that both writes to `localStorage` *and* broadcasts a `note-update` message on a BroadcastChannel — open two tabs and typing in one live-updates the other. Right column: a rAF-driven bouncing ball on canvas (frame count visibly stops incrementing when the tab is hidden — the browser auto-pauses rAF, no code required); an rIC panel that runs a `while (deadline.timeRemaining() > 0)` loop, visibly getting fewer idle callbacks when the rAF animation competes for frame time (which is exactly the point — rIC yields to important visual work); and a file-drop target that reads dropped `.txt`/`.json` files client-side via `FileReader`. Teardown cancels both `rafHandle` and `ricHandle`, calls `bc.close()`, and removes the lifecycle listeners.

**Try it / ask yourself:** Why is `beforeunload` a worse choice than `pagehide` for a final save? Why does rIC intentionally get starved when rAF work is happening?

---

## Part 7 — Offline-first PWA

**The big idea:** an offline-first app treats the network as an enhancement, not a requirement — writes land in a local queue first, and sync happens opportunistically whenever connectivity returns.

**Intuition anchors:** writing a grocery list on a kitchen whiteboard doesn't need Wi-Fi; when your phone reconnects at home, it automatically sends the list to the shared family app. The whiteboard is your **write queue** (IndexedDB); the moment you're back in range is the `online` event; the shared app is the server. Contrast with the naive approach — "Save" disabled while offline, work lost the instant signal drops. Offline-first apps never block the user: they accept the write locally, always, and reconcile later. For the **Streams API**: think of a garden hose — the water (data) comes from the server, but you only use it as fast as your bucket (the consumer) fills; **backpressure** means the hose slows when the bucket is full, so the producer waits instead of flooding the floor.

**What's actually happening:**

The **outbox pattern**: every write that can't reach the server immediately goes into a local store — IndexedDB, under a key like `outbox`. IndexedDB is the right tool because it's asynchronous (never blocks the main thread, unlike `localStorage`), transactional (a crash mid-write doesn't corrupt data), large-capacity (megabytes-to-gigabytes vs. localStorage's ~5MB ceiling), and structured (stores real JS objects, not just strings). On reconnect (the `online` event, or a manual toggle), the app reads the outbox, sends each item, and clears the store on success. This is precisely what the **Background Sync API** (`SyncManager.register`) automates inside a Service Worker — doing it by hand makes every step visible.

**Service Worker model recap** (see Part 4 for the full mechanism): `install` pre-caches the app shell; `activate` cleans up stale caches. The three named strategies: cache-first (static assets), network-first (dynamic API responses), and **stale-while-revalidate** (serve cache immediately, refresh in the background — new here). **Workbox** wraps all three into declarative helpers (`registerRoute`, `StaleWhileRevalidate`, `BackgroundSyncPlugin`).

**Streams + backpressure**: a `ReadableStream` models a data source producing values over time. Its `pull` method is called by the runtime *only when the consumer is ready* — that's the backpressure contract itself; if nothing is reading, `pull` never fires, so the producer can't overwhelm memory. A `TransformStream` sits between a readable and writable side, receiving chunks and emitting transformed ones — chained via `readable.pipeThrough(transform)`. The reader calls `reader.read()` in a loop, getting `{ done, value }` each time, just like an async iterator; the stream stays paused between reads, which is exactly how backpressure propagates back up to the producer.

**The teaching pattern:** a status bar toggles a simulated offline state (kept separate from real `navigator.onLine` so the concept is isolated from environment quirks). A write-queue panel: online writes jump straight to a "Synced" list; offline writes land in IndexedDB and show an amber "queued" badge. Flipping back online triggers `drainOutbox()` — reads the queue, appends to synced, clears the store; the queue persists across reloads because it's genuinely on disk, not in a JS variable. A separate streams panel starts a `ReadableStream` that emits a chunk every 400ms (simulating a slow chunked HTTP response), pipes it through an upper-casing `TransformStream`, and appends each result incrementally — visually identical to how a streaming LLM response or large file download renders progressively rather than waiting for the full payload. Streams are explicitly single-use: clicking "Run again" must construct a fresh `ReadableStream`, because a finished one can't be rewound.

**Try it / ask yourself:** Why must IndexedDB (not localStorage) back the outbox pattern? What does it mean concretely that `pull` is "called only when the consumer is ready"?

---

## Part 8 — SharedArrayBuffer + Atomics

**The big idea:** `SharedArrayBuffer` lets multiple Web Workers share the *same* memory region simultaneously, turning the browser into a genuinely multi-threaded runtime — and `Atomics` provides the thread-safe operations that make that shared memory safe to touch.

**Intuition anchor:** a whiteboard in the middle of a conference room. Normally each Worker gets its own photocopy of the data (that's `postMessage` with structured clone — safe, but slow for big datasets). `SharedArrayBuffer` *is* the whiteboard: every worker reads and writes the same physical surface at once. The hazard: two people writing to the same spot at once produces gibberish. **Atomics** is the rule "pick up the marker, make your change, put it down — as one uninterruptible step." Without it, two workers could both read `5`, both compute `6`, and both write `6` — silently losing one increment. That's a **data race**.

**What's actually happening:**

A **SharedArrayBuffer (SAB)** is a fixed-length raw byte buffer transferable to any Worker — but unlike a regular `ArrayBuffer` transfer (which *moves* ownership), an SAB is truly shared: main thread and every worker hold live views into the same physical memory. Workers map typed array views (`Int32Array`, `Float64Array`, etc.) over the SAB to read/write typed values; because memory is genuinely shared, one thread's write is immediately visible to all others — the power and the hazard in one sentence.

**Atomics** provides three guarantees fixing the hazard: (1) **atomicity** — `Atomics.add(arr, i, n)` reads, adds, and writes as one indivisible CPU-level instruction, so no thread ever observes an in-between state; (2) **sequential consistency** — Atomics operations form a global happens-before ordering the CPU/compiler cannot reorder past; (3) **wait/notify** — `Atomics.wait` (Workers only) and `Atomics.notify` provide a low-overhead mutex/semaphore for coordinating threads.

**COOP + COEP headers**: after the Spectre CPU vulnerability (2018), browsers disabled `SharedArrayBuffer` entirely, because a high-resolution timer plus shared memory is a reliable side-channel attack. It was re-enabled (2020) only inside a **cross-origin isolated** context, requiring two response headers: `Cross-Origin-Opener-Policy: same-origin` (prevents embedding in an attacker's opener frame) and `Cross-Origin-Embedder-Policy: require-corp` (blocks any sub-resource that hasn't explicitly opted in via `Cross-Origin-Resource-Policy: cross-origin`). `window.crossOriginIsolated` tells you at runtime whether both are active — check it before ever touching `SharedArrayBuffer`.

**The teaching pattern:** summing 10 million integers two ways to show the real wall-clock difference. A COOP/COEP badge checks `typeof SharedArrayBuffer` on mount — red if headers are missing (parallel controls disabled), green if present. The serial run allocates a SAB (for identical data across both paths), fills it, and sums it in a plain `for` loop on the main thread — which **blocks the main thread entirely** for the run's duration, visibly freezing the UI, demonstrating exactly why offloading CPU-heavy work to Workers matters. The parallel run spawns N Workers (1/2/4/8), each given a slice of the shared data buffer plus a shared *progress* buffer; each Worker accumulates a local sum and periodically calls `Atomics.add` on its progress slot. The main thread runs an rAF loop calling `Atomics.load` on each slot to drive a live progress bar — zero-copy polling, no message overhead. Partial sums are `postMessage`'d back and reduced; the final total is always exactly 10,000,000, easy to verify. A speedup display shows the real ratio — typically 2–3× on a 4-core laptop once worker-creation cost is amortized by a large enough array.

**Try it / ask yourself:** Why does `Atomics.add` need to be a single indivisible instruction rather than a plain `arr[i] += n`? Why does COOP/COEP exist as an HTTP-header gate rather than a JS-level permission?

---

## Part 9 — Platform Capability Strategy

**The big idea:** the web platform is not a monolith — it's a negotiation between what you need, what browsers support *today*, and what you can enforce at the edge. Turning that negotiation into a durable, org-wide policy is a principal-engineer-level skill.

**Intuition anchor:** the web platform is a hardware store with different stock at different branches. The flagship downtown store (Chrome Canary) carries everything; the suburban branch (Safari 16) is missing a few aisles; the rural outpost (older Firefox) has only the basics. A good architect doesn't design a store that only works downtown — they write a shopping list: "get the good stuff if it's there, substitute X if not, skip the feature entirely if neither is available." That list is **feature detection**. The loading-dock policy — what's allowed through the back door — is the **security header layer**.

**What's actually happening:**

**Feature detection, never browser sniffing.** The correct pattern is always `'api' in window` (or `typeof API !== 'undefined'`) — never `navigator.userAgent.includes('Chrome')`. UA strings are unreliable, spoofable, and tell you nothing about whether *this specific version* actually has the feature. Probing the object directly tells you the truth, right now, in the tab that's actually running.

**Three-tier degradation.** Every capability sits on one of three rungs: **Native** (the API exists, use as-is, zero extra cost), **Polyfill/vendor-prefix** (a partial implementation exists — an older API shape, a vendor prefix, or a JS shim — loaded only for browsers that need it, not everyone), or **Unavailable** (nothing works — you omit the feature or show a graceful message; you never crash the app).

**Origin Trials.** Between "experimental" and "stable," browsers ship features behind an Origin Trial: you register your origin and get a token embedded as a `<meta>` tag or `Origin-Trial` header. The feature activates for that origin only, in production, with no browser flag needed — this is how teams run real-world experiments on cutting-edge APIs before general availability.

**Security/perf headers as policy, not opt-in JS.** Some advanced APIs are gated at the HTTP-header layer, not the JavaScript layer — `SharedArrayBuffer` (Part 8) is the running example: without both COOP and COEP, `window.crossOriginIsolated` is `false` and the constructor throws, no matter what your JS says. The mature move is encoding these headers as CDN *defaults*, so teams opt *out* with justification rather than remembering to opt *in*.

**The teaching pattern:** a capability registry probes five real APIs live — View Transitions (`'startViewTransition' in document`, Chrome 111+, fallback: instant swap), Compression Streams (`typeof CompressionStream`, available in Chromium/Firefox — the demo actually compresses a string and reports real gzip savings), File System Access (`'showOpenFilePicker' in window`, Chromium-only, falling back first to `<input webkitdirectory>` then to read-only `FileReader`), Navigation API (`'navigation' in window`, Chrome 102+, falling back to `history.pushState` which can't intercept external links or back/forward), and Scheduler/`postTask` (Chrome 94+, falling back to `queueMicrotask` for high-priority and `setTimeout(fn, 0)` for background — neither carries real priority semantics). Each shows a live badge (native/polyfill/unavailable). A policy header table lists six headers every org's edge config should carry — COOP/COEP (unlocks SharedArrayBuffer), CSP (blocks XSS; watch for `'unsafe-inline'` as a smell), Permissions-Policy (explicitly deny camera/mic/geolocation you don't use — claim only what you need), `Cache-Control: immutable` (hashed static assets cached a year, no revalidation), and `Vary: Accept-Encoding` (stops compressed/uncompressed responses being served interchangeably by intermediate caches) — each marked required or recommended. A live readout of `window.crossOriginIsolated` and `typeof SharedArrayBuffer` drives home the point: **the header, not the JS, is the actual gatekeeper.**

**Try it / ask yourself:** Why is UA sniffing always the wrong approach even when it "works" in testing? Why would an org bake COOP/COEP into CDN defaults rather than let each team decide?

---

## Part 10 — WebRTC P2P Data Channel

**The big idea:** WebRTC is the only browser API that creates a direct, encrypted, peer-to-peer channel between two devices — once established, no server relays the data at all.

**Intuition anchor:** two people who want to pass notes directly, but are in separate rooms and don't know each other's address. They use a mutual friend (the **signaling server**) to swap addresses just once — "I'm at table 4, you're at table 12" — and from then on walk notes directly to each other. But offices have reception desks that won't let strangers through (**NAT and firewalls**): a **STUN server** is like checking a mirror outside to read your own visitor badge (your public IP); if the building is on full lockdown (symmetric NAT), a **TURN server** physically carries every note between the two people — a fallback, not the plan. The WebRTC handshake is the address-swap ceremony; the data channel is the direct note-passing that follows.

**What's actually happening:**

**`RTCPeerConnection`** is the core object managing everything — ICE negotiation, DTLS encryption, SRTP media transport, and the data channel multiplexed on top.

**The offer/answer dance (SDP)**: Peer A calls `createOffer()`, producing an SDP blob listing A's capabilities (codecs, ICE credentials, DTLS fingerprint). A calls `setLocalDescription(offer)`, which starts ICE candidate gathering, then sends the offer over any **signaling channel** (WebSocket, HTTP — WebRTC doesn't specify; the guide jokes "carrier pigeon" would work too). B receives it, calls `setRemoteDescription(offer)`, then `createAnswer()` + `setLocalDescription(answer)`, and sends the answer back; A calls `setRemoteDescription(answer)`. Now both peers share an SDP — they know what they're connecting *as*, but not yet *where* each other is.

**ICE (Interactive Connectivity Establishment)** gathers candidates, each a possible network path: **host** candidates (local interfaces, e.g. `192.168.x.x`), **srflx** (server-reflexive — public IP discovered via STUN), and **relay** (a TURN-server address, used only when direct paths fail). Each candidate is sent to the peer via signaling as it's discovered (`onicecandidate`); both sides run STUN connectivity checks across all candidate pairs in parallel, and the best working pair wins.

Once a working ICE pair is found, a **DTLS handshake** negotiates encryption keys (TLS's cousin, but for UDP); data channels ride on top of SCTP-over-DTLS.

**`RTCDataChannel`**: created by the initiator via `pc.createDataChannel('name', { ordered: true })`; the other peer receives it via `pc.ondatachannel`. Once `onopen` fires, `channel.send(msg)` behaves like a bidirectional socket — text or binary, ordered or unordered, reliability configurable — and critically, **the message never touches your server.**

**TURN fallback**: corporate firewalls and symmetric NATs block direct peer-to-peer UDP; a TURN server relays every packet instead — costly in bandwidth, but guarantees connectivity. TURN is configured in `iceServers` alongside STUN; ICE always tries direct paths first, using the relay only as a last resort.

**The teaching pattern:** two `RTCPeerConnection` objects simulated within a single tab, with a tiny in-page signaling bus standing in for a real WebSocket server — the full handshake plays out with no actual network setup required. An ICE server config panel shows the real production `iceServers` shape (one STUN, one TURN with credentials) even though the loopback demo finds host candidates instantly. Clicking "Connect peers" runs the entire sequence live: A creates the data channel and offer, the bus hands it to B, B answers, both sides exchange ICE candidates via `onicecandidate`/`addIceCandidate`, checks complete, DTLS handshakes, and the data channel opens — both status badges turn green. A signaling log timestamps every SDP/ICE exchange; an ICE candidate log shows each gathered candidate's type/IP/port as it arrives. Once connected, typing in either panel sends over `RTCDataChannel.send()` with zero server involvement, arriving in the other panel via `onmessage`. Reset cleanly closes both channels and connections and re-enables the Connect button.

**Try it / ask yourself:** Why does WebRTC need a signaling channel at all if the whole point is a direct connection? What's the practical cost difference between a candidate that resolves as `srflx` versus one that has to fall back to `relay`?

---

## Glossary

- **DOM** — the live object tree representing a page; the substrate every rendering framework builds on.
- **Event bubbling / delegation** — events propagate up the tree from target to ancestors; one listener on a parent can handle events from all (including future) children via `event.target.closest(selector)`.
- **`localStorage` / `sessionStorage`** — synchronous, string-only, origin-scoped key/value storage; persists across sessions (`localStorage`) or clears with the tab (`sessionStorage`).
- **IndexedDB** — async, transactional, structured, large-capacity origin-scoped database; the right tool once you outgrow simple key/value storage.
- **`AbortController` / `AbortSignal`** — universal cancellation primitive; `.abort()` fires an `'abort'` event and rejects any `fetch` holding that signal with `AbortError`.
- **IntersectionObserver / ResizeObserver / MutationObserver** — built-in observer APIs reacting to viewport intersection, element resize, and DOM subtree mutation respectively, without polling.
- **Web Worker** — a genuinely separate thread with no shared memory (data crosses via structured clone); no DOM access.
- **Structured clone** — the deep-copy mechanism moving data between main thread and Worker (or across `postMessage` generally).
- **Service Worker** — an off-thread, persistent JS proxy that intercepts every `fetch` from a page; enables offline caching, background sync, and push.
- **Cache Storage** — the async `Request → Response` store a Service Worker reads/writes; versioned manually by cache name.
- **Cache-First / Network-First / Stale-While-Revalidate** — the three canonical Service Worker caching strategies, trading off freshness against offline resilience.
- **Outbox pattern** — queue writes locally (typically IndexedDB) when offline; drain and sync the queue on reconnect.
- **`ReadableStream` / `WritableStream` / `TransformStream`** — the Streams API's producer/consumer/transform primitives; backpressure is enforced because `pull` only fires when the consumer is ready.
- **WebSocket** — a full-duplex, low-per-message-overhead channel established via an HTTP `Upgrade` handshake; reconnection is manual.
- **SSE (`EventSource`)** — a one-way (server→browser) stream over plain HTTP with automatic reconnection via `Last-Event-ID`.
- **Long-polling** — a treadmill of full HTTP request/response cycles simulating push; maximally compatible, least efficient.
- **BroadcastChannel** — same-origin, cross-tab/worker/iframe messaging bus with no server involved.
- **Page Lifecycle (`visibilitychange`, `pagehide`, `pageshow`)** — the browser's states/signals for tab visibility, freezing, and BFCache restore; `pagehide` is the safe last-flush point, not `beforeunload`.
- **BFCache (back/forward cache)** — a frozen, instantly-restorable page snapshot; disqualified by `beforeunload` listeners.
- **`requestAnimationFrame` (rAF)** — schedules work synchronized to the next paint; auto-pauses on hidden tabs.
- **`requestIdleCallback` (rIC)** — schedules low-priority work during browser idle time, yielding to rAF and other urgent work.
- **`SharedArrayBuffer` (SAB)** — a byte buffer genuinely shared (not cloned) across threads/Workers.
- **`Atomics`** — atomic, sequentially-consistent operations (plus `wait`/`notify`) that make shared memory safe to mutate from multiple threads without data races.
- **COOP / COEP** — `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers required to enter a cross-origin-isolated context, which is required to use `SharedArrayBuffer`.
- **`crossOriginIsolated`** — the runtime boolean confirming COOP+COEP are both active.
- **Feature detection** — probing `'api' in window` / `typeof API` directly, never sniffing the user-agent string.
- **Origin Trials** — a token-gated mechanism to enable pre-GA browser features on a specific production origin without a browser flag.
- **`RTCPeerConnection`** — the core WebRTC object managing ICE, DTLS, media, and data channels.
- **SDP (Session Description Protocol)** — the offer/answer blob describing a peer's codecs, ICE credentials, and DTLS fingerprint.
- **ICE (Interactive Connectivity Establishment)** — the candidate-gathering and connectivity-check process (host / srflx / relay candidates) that finds a working network path between two peers.
- **STUN** — a server that tells a peer its own public IP/port behind NAT.
- **TURN** — a relay server that carries all traffic between peers when a direct path can't be established.
- **`RTCDataChannel`** — the bidirectional, server-free data channel opened over an established `RTCPeerConnection`.
