# Web Platform APIs: Tools

> The instrument panel for browser-native APIs. Almost every one of these primitives — Service Workers, IndexedDB, WebSockets, SharedArrayBuffer, WebRTC — is invisible from the outside: it lives off the main thread, in a separate storage layer, or on a socket you can't see with a `console.log`. Your leverage as a staff engineer is knowing which panel makes each invisible thing visible, and instrumenting it *before* the incident, not during.

The recurring theme of this domain (see the [overview](./high-level-lesson.md)) is that the browser is already an OS: threads, a database, a network proxy, a cache tier, peer connections. Debugging an OS with `console.log` alone is malpractice. The browser ships a genuinely good set of instruments — most of them in DevTools, a few as `chrome://` internal pages, one or two as APIs you call from your own code. This guide is about using them the way someone who has been burned uses them, not the way the tutorial shows them.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **DevTools → Application** | What's actually persisted, and which Service Worker controls this page right now? | Storage bugs, SW lifecycle confusion, "why is it serving stale content" |
| **DevTools → Network** | What actually left the tab, what came back, and how long did it wait? | Fetch failures, transport selection, cache hits/misses, SW interception |
| **DevTools → Performance** | Where did the frame budget go — and did the main thread block? | Jank, frozen UI, long tasks, rAF/rIC starvation |
| **DevTools → Memory** | What's still alive that shouldn't be? | Leaked listeners, observers, workers, detached DOM |
| **DevTools → Sources** | What is this off-main-thread code actually doing? | Debugging a Worker or Service Worker with real breakpoints |
| **DevTools → Console** | What does the platform think its own state is, right now? | Live feature detection, reading `crossOriginIsolated`, poking APIs by hand |
| **`chrome://inspect` / SW panel** | Which SWs are registered, redundant, or stuck waiting? | Unregistering a wedged SW, forcing skip-waiting, killing zombies |
| **`chrome://webrtc-internals`** | What did ICE actually gather and which candidate pair won? | Any WebRTC connection that won't establish or drops |
| **Lighthouse / Application → Manifest** | Is this actually installable and offline-capable, per the platform's own rules? | PWA regressions, "it works for me but won't install" |

## Core tools, deeply

### DevTools → Application

**What it is.** The single most important panel in this domain and the one tutorials undersell. It is the window into every *stateful* browser subsystem: Local/Session Storage, IndexedDB, Cache Storage, Cookies, the Service Worker registration, the Web App Manifest, and Background Services.

**How a staff engineer actually uses it.** You don't open Application to "look at localStorage." You open it to answer a control-flow question: *which Service Worker is controlling this exact page, and is it the one I think I deployed?* The Service Workers sub-panel shows you the registration's status (installing / waiting / active / redundant), the script URL with its exact byte source, and the "Update on reload" and "Bypass for network" toggles. On the storage side you treat IndexedDB and Cache Storage as first-class databases — you expand object stores and read the actual records, and you read Cache Storage as the `Request → Response` map it really is, confirming that `app-shell-v1` holds what `install` was supposed to precache. When your app's source of truth lives "on the fridge" (as L01 puts it), this is how you read the fridge without trusting your own code.

**One power move.** Toggle **"Bypass for network"** in the Service Workers sub-panel. It leaves the SW registered and running but makes the page fetch straight from the network, ignoring the SW's fetch handler entirely. This instantly answers the single most common Service Worker question — *"is the bug in my SW, or underneath it?"* — without unregistering anything and losing your state. If the bug vanishes with bypass on, your caching logic is the culprit; if it persists, look past the SW.

**Its blind spot.** Application shows you *state*, not *timing*. It cannot tell you the order in which install/activate/fetch fired, whether a race happened between two tabs claiming control, or that a `cache.put` landed 200ms after the response the user already saw. For sequence you need the Console logs you planted or the Background Services recorder — the panel is a snapshot, not a trace.

### DevTools → Network

**What it is.** The ledger of everything that crossed the tab's boundary — every `fetch`, every WebSocket, every SSE stream, every long-poll cycle, every SW-served response.

**How a staff engineer actually uses it.** The naive read is "did the request 200?" The real read is the **Size column showing `(ServiceWorker)` or `(disk cache)` / `(memory cache)`** instead of a byte count — that is the platform telling you the response never touched the network, which is either exactly what you wanted (cache hit) or exactly your bug (stale serve). For the realtime transports in L05, you click the WebSocket request and read the **Messages** tab to watch frames flow in both directions, and you watch an SSE stream as a single long-lived GET that never "finishes" while `data:` events tick in. You use the **initiator** column to prove *what* fired a request when you suspect a rogue retry loop, and you throttle to "Offline" to force the outbox path in an offline-first app rather than physically pulling your ethernet.

**One power move.** Filter the request list to `is:from-cache` (or sort by the Size column and scan for the `ServiceWorker`/`cache` annotations) to see, at a glance, exactly which resources are being served locally versus fetched. A caching regression usually shows up here as one resource that *should* say `(ServiceWorker)` but shows a real byte count — the SW quietly stopped matching that route.

**Its blind spot.** Network shows you the request/response envelope, not the *decision* that produced it. It cannot tell you *why* your Service Worker chose network-first over cache-first for a given URL, or why `respondWith` resolved to the value it did. That logic lives inside your fetch handler; Network only shows the outcome. It also cannot see WebRTC data-channel traffic at all — that never appears here (see `chrome://webrtc-internals`).

### DevTools → Performance

**What it is.** A sampling profiler and timeline of the main thread (and worker threads), showing exactly where frame budget went.

**How a staff engineer actually uses it.** This is the tool that turns L03 and L08's central claim — *a long synchronous loop freezes everything* — from a lecture into a picture. You record, reproduce the jank, and look for the fat red-flagged **Long Task** bars on the main thread. If your prime sieve or your 10-million-integer sum is running on the main thread, it shows up as one unbroken block during which no frame painted. Move the same work to a Worker and the main-thread track goes quiet while a worker track lights up — visible, undeniable proof the offload worked. You also read the **Frames** track to see rAF cadence and confirm the browser auto-paused rAF on a hidden tab (L06).

**One power move.** Record, then use the bottom-up / call-tree view to find the *self-time* hotspot rather than the total-time top of the stack. The function with the most total time is usually just a parent; the function with the most self time is the one actually burning the thread — that's your Worker candidate.

**Its blind spot.** The profiler perturbs what it measures — recording adds overhead, so absolute numbers drift, and micro-optimizing against profiler numbers is a trap. It's superb for *relative* comparisons ("before vs after moving to a Worker") and for spotting structural blocking, poor for "is this function 3% or 5% of runtime."

### DevTools → Memory

**What it is.** The heap snapshot and allocation-timeline tool — the only instrument that can prove a leak rather than suspect one.

**How a staff engineer actually uses it.** Every part of this domain has a matching teardown obligation: `clearInterval`, `removeEventListener`, `observer.disconnect()`, `worker.terminate()`, `URL.revokeObjectURL`, `bc.close()`, `pc.close()`. The classic bug is forgetting one, and the classic symptom is a page that gets heavier every navigation. The staff move is the **three-snapshot technique**: snapshot, perform the mount→teardown cycle several times, snapshot again, and compare — a healthy teardown returns to baseline, a leak climbs a staircase. You then filter the comparison for **Detached** DOM nodes (elements removed from the tree but still referenced by a live listener or observer) — that's the fingerprint of a missed `disconnect()` or `removeEventListener`.

**One power move.** Filter a heap snapshot by the constructor name of the thing you suspect — `IntersectionObserver`, `Worker`, `BroadcastChannel`, `RTCPeerConnection` — and check the retained count against how many you *think* are alive. Finding eight `RTCPeerConnection`s when the UI shows one call is the whole bug, found in ten seconds.

**Its blind spot.** It tells you *what* is retained and *how much*, but the retainer chain can be cryptic, and it says nothing about *why your code* held the reference — that's a reading-the-source exercise. It also can't see memory inside a `SharedArrayBuffer` as leaked (it's shared and deliberately long-lived), so SAB sizing bugs won't show up as leaks here.

### DevTools → Sources (worker & SW debugging)

**What it is.** A full breakpoint debugger that — crucially — attaches to off-main-thread contexts: Web Workers and Service Workers, each appearing as its own thread/context with its own scope and call stack.

**How a staff engineer actually uses it.** The reason people `postMessage`-log their way through Worker bugs is that they don't realize the debugger reaches inside. It does. You select the worker context from the threads list, set a breakpoint in the worker script, and step through the exact same way you would on the main thread — inspecting the structured-cloned message that arrived, watching an IndexedDB transaction settle, or pausing inside a Service Worker's `fetch` handler to see which branch of the cache-first/network-first tree it took *this* time. For a Service Worker specifically, this is the only way to actually watch `event.respondWith` decide.

**One power move.** Set a breakpoint inside the SW `fetch` handler and inspect `event.request.url` and the result of `caches.match` live — you see the cache decision as it happens rather than reconstructing it from a stale Network row. Pair it with "Update on reload" so each refresh runs your latest SW source under the breakpoint.

**Its blind spot.** Pausing a Service Worker changes its lifecycle timing — a SW held at a breakpoint can be considered unresponsive and the browser's lifecycle timers keep running underneath you, so activate/claim races you're chasing may not reproduce faithfully while paused. Breakpoints are great for logic bugs, treacherous for timing bugs.

### The `chrome://` internals pages

**What they are.** Browser-internal diagnostic pages that expose subsystem state DevTools doesn't surface. The two that matter here are the Service Worker inspector (reachable via `chrome://inspect` → Service Workers, and `chrome://serviceworker-internals`) and **`chrome://webrtc-internals`**.

**How a staff engineer actually uses them.** For WebRTC (L10), `chrome://webrtc-internals` is not optional — it is the *only* place the ICE negotiation is fully visible. You open it *before* you click "connect," because it records the entire session: every gathered candidate with its type (host / srflx / relay), every state transition, the selected candidate pair, and live stats graphs for the data channel. When a call won't connect, this page tells you instantly whether you never gathered a srflx candidate (STUN unreachable) or gathered one but the pair check failed (firewall) — a distinction you cannot make from application logs. For Service Workers, the internals page lets you hard-unregister a registration that's wedged in a bad state when the Application panel's own controls aren't enough.

**One power move.** Open `chrome://webrtc-internals` in a second tab *first*, then start your WebRTC flow — it only captures sessions that begin while it's open. Half of all "WebRTC won't connect" tickets are solved by reading the candidate list it recorded and noticing there's no srflx line at all.

**Its blind spot.** These pages are read-mostly diagnostic dumps, browser-specific, and unstyled — they show you the browser's internal truth but give you no way to correlate it with *your* application's intent. And they're Chromium-specific; Firefox's equivalents (`about:webrtc`, `about:serviceworkers`) exist but present differently, so a cross-browser bug needs both.

### Lighthouse & the Manifest view

**What it is.** An auditing tool (in DevTools and standalone) that checks a page against the platform's own rules for installability, offline capability, and performance. See the sibling [web-performance](../web-performance/_index.md) guide for the performance side.

**How a staff engineer actually uses it.** For the offline-first PWA work in L07, Lighthouse is your regression gate: it mechanically verifies the things humans forget — that a Service Worker is registered and controls the start URL, that the manifest has the required fields, that the app responds with a 200 when offline. You don't chase the score; you read the specific failed audits, because each maps to a concrete platform requirement you violated.

**One power move.** Run the PWA/installability audit against a *fresh* profile or incognito window, because your dev profile already has the SW and caches warm — the audit passing "for you" while failing for a first-time visitor is exactly the bug Lighthouse's clean-slate run catches.

**Its blind spot.** Lighthouse is a checklist, not a debugger. It tells you *that* offline is broken, never *why* — for the why you go back to Application and Network. And it audits one page load in one environment; it can't see intermittent races or multi-tab interactions.

## Choosing under pressure

- **"It's serving stale/old content."** Application → Service Workers first (which SW is active, what version), then toggle **Bypass for network** to bisect above/below the SW, then Cache Storage to read what's actually cached. Network's Size column confirms whether the stale bytes came from cache or the SW.
- **"The UI froze / it's janky."** Performance first — record and look for a Long Task blocking the main thread. The fix is almost always "move that work to a Worker" (L03/L08); the profiler both diagnoses it and proves the fix.
- **"The realtime feed stopped updating."** Network first — open the WebSocket's Messages tab or the SSE stream and confirm whether frames/events are still arriving. If the socket is dead, you're in reconnection logic (which WebSocket never does for you); if frames arrive but the UI is stale, you're in your own handler.
- **"The WebRTC call won't connect."** `chrome://webrtc-internals` first, opened *before* you dial. Read the candidate list: no srflx → STUN/network problem; srflx present but no selected pair → firewall/NAT, you need TURN. Application logs will never tell you this.
- **"Memory grows every time I navigate."** Memory panel, three-snapshot technique, filter for Detached nodes and for the constructor of whatever you suspect you forgot to tear down.

## Setup that pays rent

The staff move is that **the incident is not the time to add logging.** Instrument these before you need them:

- **Log the Service Worker lifecycle explicitly.** Add a one-line `console.log` (or a `postMessage` to the page) in `install`, `activate`, and on each cache decision, including the cache name and version. During an incident you'll be desperate to know *which* SW version is live and *what* it decided; a snapshot panel can't reconstruct a sequence you never recorded.
- **Version your caches in a single constant, and log it on activate.** Because Cache Storage is versioned only by the name you choose, a `const CACHE_VERSION` that's logged on activation turns "why is it stale" from a mystery into a glance.
- **Wire a teardown registry now.** Keep every cancellable thing — intervals, listeners, observers, workers, channels, peer connections — in one place with one teardown that undoes all of them, so the Memory panel's three-snapshot test returns to baseline by construction rather than by luck.
- **Set the COOP/COEP headers before you need `SharedArrayBuffer`, and log `crossOriginIsolated` on boot.** The header, not your JS, is the gatekeeper (L08/L09). A boot-time log of `window.crossOriginIsolated` and `typeof SharedArrayBuffer` means the day the constructor throws, you already know whether the environment lost its isolation rather than debugging your allocation code.
- **Keep `chrome://webrtc-internals` in your muscle memory, not your bookmarks.** It only captures sessions that start while it's open, so the habit — open it *first* — is the instrumentation. There is no after-the-fact capture.
- **Feature-detect at the boundary and record the verdict.** Following L09, probe `'api' in window` where you decide native vs. polyfill vs. unavailable, and log which rung each capability landed on. When a user on some browser reports a missing feature, the recorded verdict tells you instantly whether detection ran and what it decided — no UA-sniffing guesswork.

## See also

- [debug.md](./debug.md) — the staff-level debugging playbook for this domain
- [high-level-lesson.md](./high-level-lesson.md) — the concepts overview and 10-part arc these tools serve
- [Lesson L03 — Web Workers + IndexedDB](./lessons/L03-worker-indexeddb.md) and [L04 — Service Worker Shell](./lessons/L04-service-worker-shell.md) — the off-main-thread contexts most of these tools exist to make visible
- Sibling guides: [web-workers](../web-workers/_index.md), [websockets](../websockets/_index.md), [webrtc](../webrtc/_index.md), [web-performance](../web-performance/_index.md)
