Web Platform Apis. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/high-level-lesson.md)
5. [Dom Fetch Storage](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L01-dom-fetch-storage.md)
6. [Abort Intersection Observer](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L02-abort-intersection-observer.md)
7. [Worker Indexeddb](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L03-worker-indexeddb.md)
8. [Service Worker Shell](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L04-service-worker-shell.md)
9. [Realtime Transports](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L05-realtime-transports.md)
10. [Page Lifecycle Broadcast](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L06-page-lifecycle-broadcast.md)
11. [Offline First Pwa](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L07-offline-first-pwa.md)
12. [Shared Array Buffer](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L08-shared-array-buffer.md)
13. [Capability Detection](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L09-capability-detection.md)
14. [Webrtc P2p Datachannel](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/lessons/L10-webrtc-p2p-datachannel.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/web-platform-apis/dictionary.md)


Part 1. Index.

Web Platform APIs.

The ladder.
DOM + fetch + storage, Builds a no framework app on the browser's five primitives, DOM node creation, event listeners, localStorage with JSON round tripping, timers, and fetch, with a mount/teardown contract that clears its own intervals.
AbortController + Observers, Replaces polling with the three built in observers (Intersection, Resize, Mutation) plus event delegation, and uses AbortController as the universal off switch for cancelling an in flight fetch.
Web Workers + IndexedDB, Moves a blocking prime sieve into a blob URL Web Worker to prove the main thread stays alive, and drives raw IndexedDB open/upgrade/transaction/request flow as the async structured successor to localStorage.
Service Worker Shell, Registers a Service Worker as a programmable network proxy, precaching an app shell in install, pruning caches in activate, and implementing cache first and network first branches inside respondWith.
Realtime transports, Runs long poll, SSE, and WebSocket side by side and compares them on direction, per message overhead, reconnect model, and proxy compatibility.
Page Lifecycle + BroadcastChannel, Treats the tab as a managed process, visibilitychange, pagehide/pageshow and BFCache, cross tab BroadcastChannel, rAF vs rIC scheduling, and client side file reads via drag drop and FileReader.
Offline first PWA, Composes the earlier pieces into an IndexedDB outbox that accepts writes with no network and drains on reconnect, alongside a ReadableStream/TransformStream pipeline that demonstrates backpressure.
SharedArrayBuffer + Atomics, Removes the structured clone copy cost with genuinely shared memory across N workers, using Atomics for race free progress counters, gated on COOP/COEP cross origin isolation.
Platform Capability Strategy, Turns browser support into policy: object probe feature detection, a native/polyfill/unavailable three tier ladder, Origin Trials, and a required vs recommended edge header table.
WebRTC P2P Data Channel, Executes the full offer/answer SDP ceremony and ICE candidate exchange over an in page signaling bus, ending in an encrypted RTCDataChannel whose bytes never touch the server.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

Web Platform APIs, Rubric.

Rate yourself by what you can actually do on demand, not by what you have read. Each level below maps to one lesson in this guide, in ladder order. If you would need to look up the API shape before writing working code, you are not yet at that level. A calibrated level 4 is far more useful than an inflated level 9.

Every level carries a stuck signal, the honest symptom of sitting between that level and the next one.

How to Use This Rubric.
Read top to bottom. Stop at the first level you could not perform right now, without reference material. Your honest level is the one just below it.
The stuck signals are the real navigation aid: each one names the specific limitation that the next lesson exists to remove. If a stuck signal describes your current frustration, you have found your rung.
The gaps are not uniform. Levels 1 becomes 2 is a change of technique; 2 becomes 3 is a change of execution context; 7 becomes 8 is a change of memory model; 8 becomes 9 is a change of scope from your code to your organization's policy.
The route between rungs, and why the order is what it is, lives in concepts.md. The per API surface lives in tools.md, the failure modes in debug.md, and the whole arc in one pass in high level lesson.md.
Browser support for the newer surfaces here changes. Verify current compatibility before shipping anything gated on capability detection.


Part 3. Concepts.

Web Platform APIs, Concepts.

The browser is already a complete application platform before you install anything. It can build UI, respond to people, remember things across visits, keep time, talk to servers, run more than one thread, act as its own network proxy, survive with no network at all, share raw memory between threads, and open an encrypted channel straight to another machine.

This guide walks that surface in the order the capabilities actually unlock each other. Each rung names its Cluster (the APIs that belong together) and a Handle (the thing to build that proves you own it). Levels and stuck signals live in rubric.md.

The shape of the climb.

The ten lessons are not ten unrelated API tours. They are four arcs, and each arc exists because the previous arc ran into a wall it could not climb from the inside.

The three wall crossings are the real spine of the order. Arc 1 teaches you to be precise on one thread and then hits a task too expensive for it. Arc 2 hands you a second thread, a proxy, a live wire, and a lifecycle, four separate contexts. Arc 3 forces them into one application and then breaks the copy barrier between threads. Arc 4 stops asking "can I" and starts asking "is this allowed, everywhere, and where does my server stop being in the path."

Rung 1, DOM + fetch + storage.

Cluster: document.createElement / append / replaceChildren; addEventListener and the capture becomes target becomes bubble path; localStorage and sessionStorage with JSON.stringify / JSON.parse; setInterval / setTimeout; fetch returning with the body awaited separately; teardown.

Everything else in this guide is a specialization of these five primitives, so they come first and they come without a framework. The DOM is a live object tree, attaching a node is what makes the browser render. Events flow through that tree, which is what later makes delegation possible at all. Storage is where state goes when a variable is not enough: a variable is a thought you forget on reload, localStorage is a note on the fridge. And fetch hands you a claim ticket immediately and the goods later, which is why you await it.

The load bearing habit introduced here is teardown. mount returns a cleanup that clears its interval and empties its root. Do that from lesson one and every later rung, observers, workers, channels, peer connections, inherits the discipline for free. Skip it and each subsequent lesson adds a new class of leak.

Handle: Build the no framework persisted list. Add items, reload, watch them survive. Then delete the cleanup function, navigate away and back a few times, and watch the clock tick faster than once per second. That is what a leaked timer looks like, and it is the same failure the rest of the guide keeps guarding against.

Full lesson: L01, DOM + fetch + storage

Rung 2, AbortController + Observers.

Cluster: IntersectionObserver with a sentinel and disconnect; ResizeObserver and entry.contentRect; MutationObserver with; event delegation via a parent listener plus; AbortController / AbortSignal and the AbortError rejection.

Rung 1 leaves you polling. You check whether an element is in view by listening to scroll and measuring; you check whether a box changed size by listening to window.resize, which never fires for a flex or grid reflow that leaves the viewport alone. The observers invert that: the browser already knows when these things change, so it calls you instead. IntersectionObserver is a tripwire, ResizeObserver is a tape measure that re reads itself, MutationObserver is a camera on a subtree.

AbortController belongs in the same rung because observation creates cancellable work. Infinite scroll starts a fetch you may no longer want by the time it lands. One controller, its passed to every consumer, and as the single off switch, that primitive reappears at long poll teardown in Rung 5 and anywhere a promise outlives its reason for existing.

Delegation is the third idea and the one that scales: one listener on the container handles rows that do not exist yet, which is exactly what infinite scroll manufactures.

Handle: Build the infinite scroll feed. Attach the observer to a zero height sentinel, load a page when it intersects, cancel an in flight load with and confirm you catch, and call disconnect when the last page lands. Then verify with one delegated listener on the feed that clicking any card, including cards appended after the listener was attached, still resolves to the right.

Full lesson: L02, AbortController + Observers

Rung 3, Web Workers + IndexedDB.

Cluster: including URLs via URL.createObjectURL; postMessage / onmessage and structured clone; terminate and revokeObjectURL; onupgradeneeded; IDBTransaction in /; request based add / getAll / delete.

This is the first wall crossing. Nothing in Rungs 1, 2 gives you anywhere to put an expensive loop: JavaScript is single threaded, so a half second computation is a half second of frozen scroll. A Web Worker is a second chef in a back kitchen, you shout the task through a window, they work, they shout the result back, and the dining room keeps running. The spinner is the proof: frozen means blocked, spinning means alive.

The price of that isolation is the boundary. No shared memory means no data races, but it also means no DOM in the worker and every message deep copied by structured clone. That copy cost is exactly what Rung 8 will eventually refuse to pay.

IndexedDB arrives in the same rung because the same pressure produced it. localStorage is synchronous, string only, and small, reading it blocks the very thread you just worked to free. IndexedDB is the filing cabinet with locks: asynchronous, transactional, megabytes, structured. It is verbose on purpose, and learning it raw here is what makes the offline queue in Rung 7 obvious rather than magic.

Handle: Run the identical prime sieve twice, once synchronously on the main thread with a CSS spinner visible, once inside a blob URL worker. Watch the spinner freeze and then not freeze. Then store notes in an IndexedDB object store with autoincrement keys: transaction to add, to getAll, and a reload to prove it hit disk. Terminate the worker and revoke the blob URL in cleanup.

Full lesson: L03, Web Workers + IndexedDB

Rung 4, Service Worker shell.

Cluster: navigator.serviceWorker.register; the install becomes waiting becomes activate lifecycle; in fetch; Cache Storage (caches.open, caches.match, cache.put, caches.delete); cache first vs network first; skipWaiting and.

Rung 3 gave you a worker that computes. A Service Worker is a worker that intercepts: a programmable network proxy sitting between your page and the internet, running off the main thread, surviving page closes. Every fetch the page makes fires its fetch event, and whatever you pass to event.respondWith becomes the response. The page never knows the difference, it called fetch and got a Response.

The lifecycle is strict for a reason. install is your one chance to precache the app shell, and if any resource in addAll fails the entire install is discarded, a broken install is deliberately safer than a broken offline experience. activate is where old cache versions get pruned. skipWaiting and bypass the safety gate that waits for open tabs to close, which is convenient in development and hazardous in production when the new worker expects a different cache format.

The two strategies are just branches in that handler, and the branch you pick is a freshness/availability tradeoff, not a style preference.

Handle: Step the lifecycle by hand, register, watch install populate the shell cache, use the waiting phase, activate. Then fire the same request under both strategies and read the log: hit, miss then network then hit, and the network first path falling back to a stale copy when the network fails. Unregister and clear both caches to confirm you can start clean.

Full lesson: L04, Service Worker shell

Rung 5, Realtime transports.

Cluster: long poll over fetch plus AbortController; EventSource and with automatic reconnect via; WebSocket, the Upgrade handshake and, ws.send, manual reconnection.

You can now serve bytes from cache. The unanswered question is how bytes arrive unprompted. There are three real answers and picking wrong costs you complexity, compatibility, or efficiency.

Long poll is calling a hotline and waiting on hold: the server just does not respond until it has news, then you hang up and dial again. Every message costs a full HTTP cycle, and it works through every proxy and firewall ever built. SSE is a radio station: one GET, the body held open, newline delimited messages forever, reconnect handled for you with the last event id replayed so the server can resume without a gap, one way only. WebSocket is a walkie talkie: one handshake, then a message framed full duplex channel with a 2, 10 byte header per frame, and reconnection that exists only if you write it.

This rung comes after the Service Worker because both are about the wire, and it comes before lifecycle because lifecycle is what tells you when to tear a live connection down and when to rebuild it.

Handle: Run all three side by side against the same event rate and watch the counters. Requests and messages track roughly one to one for long poll and diverge sharply for the other two. Force a disconnect and observe the difference: SSE comes back on its own with the last event id already set, WebSocket needs a fresh upgrade handshake that you wrote, long poll simply succeeds on the next attempt.

Full lesson: L05, Realtime transports

Rung 6, Page lifecycle + BroadcastChannel.

Cluster: visibilitychange and document.visibilityState; pagehide / pageshow and event.persisted; BFCache and why beforeunload is unsafe; BroadcastChannel and; requestAnimationFrame / cancelAnimationFrame; requestIdleCallback and; DataTransfer.files and FileReader.

Rung 5 leaves you holding a live connection with no idea when the browser is about to put your tab to sleep. The browser is not just a renderer, it is an operating system for the tab, moving it through Active becomes Hidden becomes Frozen becomes Discarded, with a BFCache path back. pagehide is your last reliable flush point, and tells you BFCache is taking the page rather than destroying it. pageshow with is a restore: the DOM is exactly as the user left it, but your connections are not, that is where you rebuild the socket and the channel. Adding a beforeunload listener disqualifies the page from BFCache in many browsers, which is why pagehide is the correct hook.

BroadcastChannel is here because it is the same origin analogue of Rung 5's server push: a named bus that every tab, worker, and iframe on the origin can join, delivering structured cloned messages to everyone but the sender, with no server involved at all.

The scheduling pair completes the picture of when your code runs. requestAnimationFrame is "call me right before the next paint", frame synchronized, auto paused on hidden tabs, correct for animation and wrong for background work. requestIdleCallback is "call me when nothing urgent is pending," handing you a deadline you loop against and yielding to visual work rather than starving it. Run both at once and the idle callbacks visibly thin out, which is the point.

Handle: Open the same page in two tabs and type in one. The other updates through BroadcastChannel with no server. Then switch tabs and confirm the badge flips on visibilitychange, that the rAF frame counter stops advancing while hidden with no code of your own, and that pagehide flushed the textarea to storage before the freeze. Close both channels and cancel both scheduled handles in cleanup.

Full lesson: L06, Page lifecycle + BroadcastChannel

Rung 7, Offline first PWA.

Cluster: the IndexedDB outbox pattern; navigator.onLine and the online / offline events; Background Sync (SyncManager.register and the sync event); cache first / network first / stale while revalidate as named policies; Workbox; ReadableStream with pull, TransformStream via pipeThrough, WritableStream, Response.body.

This is the second wall crossing, and it is a composition rung rather than a new API rung. You already have persistence (Rung 3), a network proxy (Rung 4), connectivity awareness (Rung 5), and lifecycle hooks (Rung 6). Offline first is what happens when you point all of them at one rule: never block the user on the network.

The outbox pattern is the whole idea. A write lands in IndexedDB immediately and unconditionally, that is the whiteboard in the kitchen, and reconciliation happens later, when the online event fires or a manual toggle flips. IndexedDB is the right store here for four specific reasons that Rung 3 already taught: async, transactional, large, structured. Background Sync is the platform doing the drain for you even after the page closes; hand rolling it first is what makes the abstraction legible.

Streams join here because the same "do not wait for the whole thing" instinct applies to reading. A ReadableStream's pull is called only when the consumer is ready, that is backpressure, the hose slowing down because your bucket is full rather than flooding the floor. pipeThrough a TransformStream, read until done, and remember a stream is single use: to run it again you build a new one.

Handle: Queue several notes while simulated offline, reload the page to prove the queue is on disk and not in a variable, then flip online and watch the drain move every amber entry to synced. Separately, run a chunked ReadableStream through an upper casing TransformStream and render each chunk as it arrives, the word by word effect is the same mechanism a streaming response uses.

Full lesson: L07, Offline first PWA

Rung 8, SharedArrayBuffer + Atomics.

Cluster: SharedArrayBuffer and typed array views over it; the data race and the lost increment; Atomics.add / load / store / wait / notify; atomicity, sequential consistency; COOP plus COEP; crossOriginIsolated; measurement.

Rung 3's worker boundary bought safety with a copy. At some data size that copy becomes the bottleneck, and this rung removes it. A SharedArrayBuffer is not a photocopy handed to each worker and not a transfer of ownership, it is the whiteboard itself, with every thread holding a live view into the same physical memory.

Which immediately reintroduces the hazard that structured clone was protecting you from. Two workers incrementing the same counter can both read 5, both compute 6, and both write 6, one increment gone. Atomics is the rule that says pick up the marker, change it, put it down, as one uninterruptible step. Beyond atomicity it gives sequential consistency, so operations cannot be reordered past each other, and wait/notify as a low overhead coordination primitive.

The gate is a header, not a flag. Shared memory plus a high resolution timer is a workable side channel, which is why the capability was withdrawn after Spectre and returned only for cross origin isolated pages: COOP and COEP together, with crossOriginIsolated as the single boolean that reports the verdict. That is the first time in this guide where something your JavaScript cannot fix decides what your JavaScript may do, which is precisely the door into Rung 9.

Handle: Sum a large integer array twice against identical data. Serial on the main thread first, and notice the UI cannot respond or repaint for the whole run, that is the baseline that justifies everything. Then split the range across N workers over one SAB, report progress with Atomics.add into a second shared buffer, poll it from a requestAnimationFrame loop with Atomics.load (zero copies, zero messages), reduce the partial sums, and print the measured ratio from. Check crossOriginIsolated before you allocate anything.

Full lesson: L08, SharedArrayBuffer + Atomics

Rung 9, Platform capability strategy.

Cluster: feature detection via /, never UA sniffing; the three tier native / polyfill / unavailable ladder; Origin Trials; window.crossOriginIsolated; the header policy set, COOP, COEP, CSP; browserslist driving polyfill injection.

Rung 8 ends with a capability that exists on your machine and might not exist on a user's. This rung generalizes that from an accident into a policy. The platform is a hardware store whose branches stock different aisles; the shopping list that says "take the good one if it is there, substitute if not, skip the feature entirely if neither" is feature detection, and the loading dock rules are the headers.

The detection rule is absolute: probe the object, never the UA string. UA strings are spoofed, stale, and cannot tell you whether this version has this API. Every capability then lands on one of three rungs, native at zero cost, a polyfill or older API loaded only for those who need it, or omitted with a graceful message and never a crash. Real examples make the tiers concrete: view transitions falling back to an instant swap, the file system picker falling back to a directory input and then to read only FileReader, the navigation API falling back to history.pushState with interception lost, scheduler.postTask falling back to queueMicrotask and setTimeout with priority semantics lost, and CompressionStream replacing a shipped JS gzip implementation outright.

Origin Trials sit between experimental and stable: register the origin, embed the token as a tag or header, and the feature turns on for that origin in production with no flag.

Headers are the half that JavaScript cannot do. COOP and COEP unlock shared memory. CSP restricts script sources, and in the value is the smell. denies the camera, microphone, and geolocation an app does not use, claiming only what it needs. and are the performance correctness pair. The engineering move is making these CDN defaults that teams opt out of with justification rather than opt in by remembering, and shipping CSP in report only first so violations are collected before anything is enforced.

Handle: Build a live capability registry: probe several APIs, render a native / polyfill / unavailable badge computed at runtime rather than hardcoded, and give each one a Run button that actually exercises it, compressing a real string through CompressionStream and reporting the true byte delta is the honest version. Alongside it, write the header table your edge config should enforce, marking each row required or recommended, and print window.crossOriginIsolated next to it. When that reads false, that is the lesson: the header is the gatekeeper, not the JavaScript.

Full lesson: L09, Platform capability strategy

Rung 10, WebRTC P2P data channel.

Cluster: RTCPeerConnection and iceServers; the SDP offer/answer sequence; the signaling channel as your responsibility; ICE candidates, host, server reflexive via STUN, relay via TURN; onicecandidate and addIceCandidate; connectivity checks; DTLS and SCTP over DTLS; createDataChannel / ondatachannel / send; ordered, maxRetransmits, maxPacketLifeTime; and getStats.

Last, because it is the only rung where your server leaves the data path entirely, and because it assumes every earlier idea: a transport you can reason about (Rung 5), a lifecycle that tells you when to tear the connection down (Rung 6), and a capability posture for a feature whose success depends on the network the user happens to be sitting behind (Rung 9).

Two peers want to pass notes directly but do not know each other's address, so they use a mutual friend, the signaling server, to swap addresses once. WebRTC deliberately does not specify that channel: a WebSocket, an HTTP endpoint, anything. What it specifies is the ceremony. createOffer produces an SDP blob describing capabilities, setLocalDescription starts candidate gathering, the peer answers symmetrically, and both sides end up with a shared description of what they are connecting as, but not yet where.

ICE answers "where." Each candidate is a possible path: host candidates on the local interface, server reflexive candidates learned by checking the mirror outside (STUN tells you your own public address behind NAT), and relay candidates through TURN. Both sides run connectivity checks across the candidate pairs in parallel and the best working pair wins. TURN is the fallback where a symmetric NAT or corporate firewall blocks every direct path, it guarantees connectivity by physically carrying every packet, which is why it is a bandwidth line item and not a default.

Then DTLS negotiates keys, the data channel rides SCTP over DTLS, and after onopen channel.send behaves like a bidirectional socket whose bytes never touch your server.

Handle: Drive both peers in one page with an in memory signaling bus so the handshake is visible without standing up a server. Log every SDP and every candidate with a timestamp and read the sequence back in order. Then send a message across RTCDataChannel.send and confirm it arrives via the other peer's onmessage. Close both channels and both peer connections on teardown, the same discipline from Rung 1, now applied to the most expensive resource in the guide.

Full lesson: L10, WebRTC P2P data channel

Where to go next.
rubric.md, the levels and the honest stuck signal between each pair.
tools.md, the API and DevTools surface, gathered.
debug.md, what breaks and how you find it.
high level lesson.md, the whole arc in one pass.
Adjacent guides./web workers/ index.md./webrtc/ index.md./websockets/ index.md./security headers/ index.md.


Part 4. High Level Lesson.

Web Platform APIs: A Standalone Mini Course.

This lesson consolidates a 10 part study guide on browser native platform APIs, everything the browser gives you before you reach for a framework or library. Each part below was originally its own hands on proof of concept; here they're taught together as one arc, from "the browser is already an application platform" (Part 1) all the way to "the browser is an OS grade multi threaded, offline capable, peer to peer runtime" (Part 10).

Why this matters: every framework you use, React, Vue, Socket.io, Workbox, is a convenience layer over exactly these primitives. Knowing the primitives means you can debug when the abstraction leaks, choose the right tool without cargo culting, and build things frameworks don't cover (a Service Worker, a WebRTC connection, a Web Worker).

How to use this lesson: read a Part, then try to explain its "what's actually happening" section out loud before moving on. Each Part ends with a Try it / ask yourself prompt, use those as springboards for spoken Q&A. Nothing here depends on any other file.

The Map.

Part 1, DOM + fetch + storage.

The big idea: before any framework, the browser already gives you everything needed to build UI (the DOM), respond to people (events), remember things across visits (storage), keep time (timers), and talk to servers (fetch).

Intuition anchors:
localStorage is a sticky note on the fridge, close the kitchen, come back tomorrow, the note's still there. A plain JS variable is a thought you forget the second you leave the room: gone on reload.
An event listener is a doorbell wired once: "when click happens, run this."
fetch hands you a claim ticket (a Promise) immediately; the actual goods (the data) arrive later, which is why you await it rather than getting a value on the spot.

What's actually happening:

The DOM is a live object tree representing the page. document.createElement builds nodes; append/replaceChildren attach them, which is what triggers the browser to render. Events flow through that tree in three phases, capture down, target, then bubble back up, and subscribes to them. You must remove listeners and timers on teardown or you leak memory (every framework's cleanup hook, React's useEffect return function included, exists to formalize this discipline).

Storage: localStorage and sessionStorage are synchronous, string only key/value stores scoped to the origin. localStorage persists across browser sessions; sessionStorage clears when the tab closes. Because they only store strings, structured data has to be JSON.stringify'd going in and JSON.parse'd coming out. Their async, transactional, large capacity sibling is IndexedDB, reach for it once you outgrow simple key/value pairs (covered in Part 3).

Timers (setInterval/setTimeout) schedule callbacks as macrotasks on the event loop. fetch returns a Promise that resolves to a Response object; you await the body separately  because response bodies stream in rather than arriving all at once.

The teaching pattern: a no framework bookmark app. It reads localStorage, parses it (defaulting to an empty array), and renders a list. Adding an item, via button click or Enter keydown, both wired to the same handler, pushes to the array, re stringifies it back to storage, and rebuilds the list with createElement. The payoff moment: reload the page and the items are still there, because the source of truth lives on the fridge, not in a variable that dies with the page. A setInterval clock demonstrates live DOM mutation driven by a timer. A fetch button (against a URL so it works with no network) shows the Promise lifecycle end to end. And critically, the mount function returns a teardown that clears the interval and empties the root, without it, navigating away would leave a ticking clock running forever, invisible and leaking.

Try it / ask yourself: Why does fetch return a Promise instead of the data directly? What breaks if you forget to clearInterval on teardown?

Part 2, AbortController + Observers.

The big idea: the browser ships three built in observer types that let you react to structural change instead of polling for it, plus a universal cancellation primitive for async work that outlives its usefulness.

Intuition anchors:
IntersectionObserver is a tripwire on a sentinel element: it tells you the instant that element enters the viewport, no scroll listeners, no manual getBoundingClientRect polling loop.
ResizeObserver is a tape measure that re reads itself the moment a box changes shape, catching CSS grid/flex changes that window.resize (which only fires on viewport resize) would completely miss.
MutationObserver is a security camera aimed at a DOM node: "tell me every time a child is added, removed, or an attribute/text changes."
AbortController is a plug you create before starting cancellable work; you hand its to anything that accepts one, and calling yanks the plug for everyone holding a reference.

What's actually happening:

gives you a controller (call on it) and controller.signal (a read only AbortSignal you pass to fetch, addEventListener, or your own async code). Calling flips the signal to, fires an event, and any fetch holding that signal rejects with. This is the correct way to cancel an in flight request, it closes the race between "user navigated away" and "the response finally arrives."

Event delegation is a related pattern, not an observer, but solves the same class of problem: instead of one listener per list item, attach a single click listener to the parent container. Because events bubble, a click on any child bubbles up; inside the handler, finds which specific item was actually clicked. One listener now handles arbitrarily many children, including ones added after the listener was attached, which is exactly what infinite scroll needs.

IntersectionObserver: watches whether an element intersects the viewport (or a scroll container). The callback receives entries with isIntersecting (boolean) and intersectionRatio (0, 1). Attach it to a zero height sentinel at the bottom of a list; when it becomes visible, load the next page; call once there's nothing left to load.

ResizeObserver: fires whenever an observed element's content box changes size, for any reason, CSS, flex reflow, JS driven change. The callback gets; gives you the numbers. Always on teardown, because a live observer holds a reference to the element and blocks garbage collection.

MutationObserver: watches a DOM subtree per a config object, for add/remove, for attribute changes, for text changes. Each MutationRecord carries addedNodes/removedNodes NodeLists. stops it.

The teaching pattern: an infinite scroll feed (left column) paired with three observer demo panels (right column). The sentinel div triggers loadPage, which creates a fresh AbortController, fires a fake delayed fetch, and shows a cancel button. Hitting cancel fires, the fetch rejects with AbortError, and the UI reflects it, then scrolling again spins up a brand new controller (the old, aborted one is simply discarded, never reused). Meanwhile a single delegated click listener on the feed container proves you don't need per card listeners. The resize panel proves window.resize would miss a manually dragged box. The mutation panel logs every addedNodes/removedNodes event as nodes are added and removed by button clicks. Teardown disconnects all three observers and aborts any in flight fetch, otherwise navigating away leaves live observers watching detached elements.

Try it / ask yourself: Why is event delegation essential for lists whose items are added dynamically? What's the actual mechanism by which causes a fetch promise to reject?

Part 3, Web Workers + IndexedDB.

The big idea: the browser gives you a second thread (Web Workers) and a real async, transactional database (IndexedDB), both built in, no install required, and together they let an app stay responsive while working with real data, even offline.

Intuition anchors:
A Web Worker is a second chef in a back kitchen: you shout the order through a window (postMessage), they work independently, and shout the result back. The dining room (your UI) never stops running.
localStorage vs IndexedDB: localStorage is a sticky note, grab it fast, but tiny, string only, and it blocks the whole browser to read/write. IndexedDB is a filing cabinet with locked drawers (transactions), holds megabytes of structured data, reads/writes are async so the UI thread never stalls, and a transaction either fully commits or fully rolls back, no half written state.

What's actually happening:

Web Workers run in a genuinely separate OS thread. The main thread and worker share no memory by default, data crossing the boundary is deep copied via structured clone (handles anything JSON serializable, plus typed arrays, Blobs, etc.). No shared memory means no race conditions, but it also means a worker has zero DOM access, it can only compute and message back. boots it; sends a clone to the worker's self.onmessage; the worker replies via, received on worker.onmessage. For raw speed, you can transfer ownership of typed arrays (zero copy) instead of cloning them.

IndexedDB's full flow: opens or creates a database, and onupgradeneeded fires when the schema needs to change (this is where object stores get created/altered). Every read/write happens inside a transaction (, mode or ). The object store  exposes request based methods, each returning an IDBRequest you listen to via /. The transaction auto commits once every request has settled and none are pending. The raw API is intentionally low level and notoriously verbose; wrapper libraries like Dexie.js exist specifically to hide this boilerplate in production.

The teaching pattern: two independent panels. Left: a continuously spinning animation proves the UI thread is alive. Running a 500,000 number prime sieve synchronously on the main thread freezes the spinner dead, visible, undeniable proof that JS is single threaded and a long loop blocks everything, including rendering. Running the identical computation inside a Worker (inlined via a Blob URL, so no separate file is needed) keeps the spinner alive; postMessage fires the work, the main thread returns to event loop duty immediately, and onmessage delivers the result seconds later with zero freeze. Right: an IndexedDB backed notes app, adding a note opens a transaction, s it, waits for oncomplete, then re reads everything with a transaction. Reload the page: notes survive, because IndexedDB persists to disk. Teardown terminates any live worker, revokes the Blob URL, and closes the DB connection.

Try it / ask yourself: Why can't a Web Worker touch the DOM? Why does IndexedDB use transactions instead of just writing directly to the store?

Part 4, Service Worker Shell.

The big idea: a Service Worker is a programmable network proxy that sits between your page and the internet, intercepting every fetch and deciding whether to serve from cache, hit the network, or return something else entirely.

Intuition anchor: a diligent assistant stationed at your building's mailroom, every package (request) passes through them. On day one (install), they stock a backroom shelf (Cache Storage) with the essentials. After that: Cache First checks the shelf before ever going to the post office; Network First tries the post office first (freshest version) but falls back to the shelf if it's closed (offline). Critically: the page never knows the difference, it just calls fetch and gets a Response back.

What's actually happening:

Registration happens from page JS. The browser downloads and runs sw.js in a separate thread, no DOM access, no shared memory with the page.

The install event fires first, your one chance to pre cache the app shell (the minimum HTML/CSS/JS needed to render anything at all). You call; if any single resource fails to cache, the entire install fails and the SW is discarded, deliberately, because a broken install is safer than a broken offline experience.

The activate event fires when the SW is ready to take over. Here you prune old cache versions  and call so the SW controls already open tabs without requiring a reload.

The fetch event fires for every request the page makes., whatever that promise resolves to becomes the response. Skip calling it, and the request just goes to the network normally. Caching strategies are literally decision trees inside this handler: Cache First (, return if found, else fetch) suits immutable, content hashed assets; Network First (try fetch, cache.put on success, fall back to caches.match on failure) suits API responses where freshness matters but an offline fallback is acceptable.

skipWaiting forces a waiting SW to activate immediately, bypassing the safety gate that normally waits for all tabs to close, useful in dev, risky in production if the new SW expects a different cache format than the old one left behind. Cache Storage is a wholly separate API from localStorage, async, keyed by, storing pairs; you version it manually by bumping the cache name, populating fresh copies in install, and deleting old names in activate.

The teaching pattern: a lifecycle panel steps through install becomes waiting becomes active with live indicators, letting you trigger skipWaiting mid flight or unregister to reset. A Cache Storage inspector shows (fills during install) and (grows lazily as routes are fetched, the network first dynamic cache in action) live. A fetch interceptor fires simulated requests and logs the exact decision path: cache lookup becomes hit/miss verdict becomes network round trip becomes cache.put. Toggling Cache First vs Network First and firing the same URL shows the behavioral difference directly, including a simulated 30% network fail rate that demonstrates the offline fallback path for network first. The core teaching moment: reload is no longer required for a cache hit, the SW serves from cache silently on every subsequent request.

Try it / ask yourself: Why does a single failed resource fail the entire install? When would you choose Network First over Cache First for a given resource?

Part 5, Realtime transports.

The big idea: when the server needs to push data to the browser, there are three real choices, long poll, SSE, and WebSocket, and picking wrong costs you complexity, compatibility, or efficiency.

Intuition anchors (a live scoreboard):
Long poll is calling a hotline and waiting on hold, dial in, the operator says "hold on," reads you the score the instant it changes, you hang up, and immediately dial again. Every piece of news costs a full phone call.
SSE (Server Sent Events) is subscribing to a radio station, tune in once, the broadcaster keeps talking. You can't talk back over the same channel, but for one way news it's beautifully simple.
WebSocket is a walkie talkie, one quick handshake, then both sides can talk any time with near zero overhead per message. Ideal when the browser needs to send too (chat, collaborative docs, games).

What's actually happening:

Long poll: the browser fires a normal HTTP request; the server deliberately doesn't respond until it has something to say (or hits a timeout). The instant a response lands, the browser fires another request immediately. It looks like streaming from the outside, but under the hood it's a treadmill of complete HTTP cycles, every cycle pays the full cost (connection overhead, headers, status codes). Its one virtue: it works with literally every proxy, CDN, and firewall ever built.

SSE: the browser opens one HTTP GET with; the server responds and keeps the body open, writing newline delimited messages forever. The EventSource browser API handles parsing, buffering, and, crucially, automatic reconnection using the header: the server stamps each event with an, and on reconnect the browser sends that ID back so the server can resume without a gap. SSE rides plain HTTP, so CDNs/proxies handle it natively. It is one way only (server becomes browser).

WebSocket: starts as an HTTP request carrying; the server replies and the TCP connection is repurposed as a message framed, binary capable, full duplex channel. After the handshake, each message costs only a tiny 2, 10 byte frame header, no HTTP overhead per message, which matters enormously at scale (a million messages/sec as a million HTTP round trips vs. a million 10 byte frames on persistent connections). It's fully bidirectional, from the browser reaches the server on the same socket. But reconnection is entirely manual; the raw WebSocket object never retries on its own (libraries like or socket.io add that).

Reconnection behavior differs by design: long poll is immune by construction (the next poll just succeeds); SSE reconnects automatically; WebSocket reconnects only if you implement it.

The teaching pattern: all three transports run simultaneously so you can compare behavior directly. Each panel logs its transport specific network events (WebSocket: Upgrade handshake then frames; SSE: single GET then events; long poll: a separate line per event). A stats row tracks messages delivered, requests made, and reconnects, running all three at the same rate shows WebSocket and SSE making roughly two total requests each (initial + post reconnect), while long poll's request count climbs with every single event. A simulated disconnect after several ticks shows WebSocket needing a fresh Upgrade handshake, while SSE reconnects with already primed. A tradeoff table sums up protocol, direction, send ergonomics, per message overhead, reconnect model, and proxy compatibility, the actual axes for a real architecture decision.

Try it / ask yourself: Why does long poll's request count scale with the number of events while the other two don't? Why is SSE one way by design rather than a limitation someone forgot to fix?

Part 6, Page Lifecycle + BroadcastChannel.

The big idea: the browser is not just a renderer, it's an operating system for your tab, managing visibility, freezing, caching, and inter tab communication, all without any server involved.

Intuition anchors:
BroadcastChannel is a walkie talkie network for every same origin tab, say something on channel "myapp" and every other tab tuned in hears it instantly, no WebSocket, no server, no polling.
Page lifecycle is the browser telling your code "we're putting you to sleep" (hidden, possibly frozen for BFCache) or "you're back" (pageshow restored). Miss the signal and you lose your last chance to save unsaved state before a silent freeze.
requestAnimationFrame (rAF) asks the browser "call me right before your next paint", frame synchronized, perfect for animation, wrong for background work.
requestIdleCallback (rIC) asks "call me when you have nothing urgent to do," handing you a deadline object, perfect for analytics, prefetch, or low priority processing.
File API / drag drop reads a dropped file's bytes directly from disk into JS, no upload involved; FileReader is the bridge.

What's actually happening:

BroadcastChannel: opens a named message bus scoped to the origin (scheme + host + port). Any tab, worker, or iframe on the same origin opening a channel with that same name participates. sends structured cloned data to every other subscriber, never yourself. unsubscribes; skip it on teardown and the channel stays open, leaking.

Page lifecycle: the Page Lifecycle API codifies the states a page moves through, Active becomes Hidden becomes Frozen becomes Discarded, with a BFCache path (Frozen becomes Resumed). Three events matter: visibilitychange fires on tab visible/hidden transitions (check document.visibilityState), use it to pause expensive work when hidden. pagehide fires right before unload or before BFCache freeze; means BFCache is taking the page, this is your last reliable flush point to write unsaved data. pageshow fires both on initial load  and on BFCache restore, on restore the DOM is exactly as the user left it, so reinitialize connections (WebSocket, BroadcastChannel) here. beforeunload is explicitly not BFCache safe, adding that listener disqualifies the page from BFCache in many browsers; prefer pagehide.

rAF vs rIC: calls cb with a high res timestamp on the next vsync aligned frame ( 16ms at 60Hz), running during the browser's render steps in sync with painting, use for animation and canvas work, never for heavy computation that would block the frame. calls cb with an IdleDeadline when the browser has spare capacity at frame's end; tells you how much time is left, so you loop while positive and re schedule; the timeout is a hard cap forcing the callback to fire even if idle time never arrives. Not universally available (notably missing pre Safari 16), feature detect or polyfill with setTimeout.

File API: e.dataTransfer.files in a drop handler gives a FileList; create a FileReader, call readAsText/readAsArrayBuffer/readAsDataURL, and listen for reader.onload, the result lands in reader.result. Entirely client side, no network.

The teaching pattern: left column combines a lifecycle panel (badge flips "hidden"/"visible" on tab switch; pagehide flushes a textarea to localStorage synchronously, so a BFCache frozen then restored page doesn't show stale storage) with a shared note textarea that both writes to localStorage and broadcasts a message on a BroadcastChannel, open two tabs and typing in one live updates the other. Right column: a rAF driven bouncing ball on canvas (frame count visibly stops incrementing when the tab is hidden, the browser auto pauses rAF, no code required); an rIC panel that runs a loop, visibly getting fewer idle callbacks when the rAF animation competes for frame time (which is exactly the point, rIC yields to important visual work); and a file drop target that reads dropped / files client side via FileReader. Teardown cancels both rafHandle and ricHandle, calls, and removes the lifecycle listeners.

Try it / ask yourself: Why is beforeunload a worse choice than pagehide for a final save? Why does rIC intentionally get starved when rAF work is happening?

Part 7, Offline first PWA.

The big idea: an offline first app treats the network as an enhancement, not a requirement, writes land in a local queue first, and sync happens opportunistically whenever connectivity returns.

Intuition anchors: writing a grocery list on a kitchen whiteboard doesn't need Wi Fi; when your phone reconnects at home, it automatically sends the list to the shared family app. The whiteboard is your write queue (IndexedDB); the moment you're back in range is the online event; the shared app is the server. Contrast with the naive approach, "Save" disabled while offline, work lost the instant signal drops. Offline first apps never block the user: they accept the write locally, always, and reconcile later. For the Streams API: think of a garden hose, the water (data) comes from the server, but you only use it as fast as your bucket (the consumer) fills; backpressure means the hose slows when the bucket is full, so the producer waits instead of flooding the floor.

What's actually happening:

The outbox pattern: every write that can't reach the server immediately goes into a local store, IndexedDB, under a key like outbox. IndexedDB is the right tool because it's asynchronous (never blocks the main thread, unlike localStorage), transactional (a crash mid write doesn't corrupt data), large capacity (megabytes to gigabytes vs. localStorage's 5MB ceiling), and structured (stores real JS objects, not just strings). On reconnect (the online event, or a manual toggle), the app reads the outbox, sends each item, and clears the store on success. This is precisely what the Background Sync API (SyncManager.register) automates inside a Service Worker, doing it by hand makes every step visible.

Service Worker model recap (see Part 4 for the full mechanism): install pre caches the app shell; activate cleans up stale caches. The three named strategies: cache first (static assets), network first (dynamic API responses), and stale while revalidate (serve cache immediately, refresh in the background, new here). Workbox wraps all three into declarative helpers (registerRoute, StaleWhileRevalidate, BackgroundSyncPlugin).

Streams + backpressure: a ReadableStream models a data source producing values over time. Its pull method is called by the runtime only when the consumer is ready, that's the backpressure contract itself; if nothing is reading, pull never fires, so the producer can't overwhelm memory. A TransformStream sits between a readable and writable side, receiving chunks and emitting transformed ones, chained via. The reader calls in a loop, getting each time, just like an async iterator; the stream stays paused between reads, which is exactly how backpressure propagates back up to the producer.

The teaching pattern: a status bar toggles a simulated offline state (kept separate from real navigator.onLine so the concept is isolated from environment quirks). A write queue panel: online writes jump straight to a "Synced" list; offline writes land in IndexedDB and show an amber "queued" badge. Flipping back online triggers drainOutbox, reads the queue, appends to synced, clears the store; the queue persists across reloads because it's genuinely on disk, not in a JS variable. A separate streams panel starts a ReadableStream that emits a chunk every 400ms (simulating a slow chunked HTTP response), pipes it through an upper casing TransformStream, and appends each result incrementally, visually identical to how a streaming LLM response or large file download renders progressively rather than waiting for the full payload. Streams are explicitly single use: clicking "Run again" must construct a fresh ReadableStream, because a finished one can't be rewound.

Try it / ask yourself: Why must IndexedDB (not localStorage) back the outbox pattern? What does it mean concretely that pull is "called only when the consumer is ready"?

Part 8, SharedArrayBuffer + Atomics.

The big idea: SharedArrayBuffer lets multiple Web Workers share the same memory region simultaneously, turning the browser into a genuinely multi threaded runtime, and Atomics provides the thread safe operations that make that shared memory safe to touch.

Intuition anchor: a whiteboard in the middle of a conference room. Normally each Worker gets its own photocopy of the data (that's postMessage with structured clone, safe, but slow for big datasets). SharedArrayBuffer is the whiteboard: every worker reads and writes the same physical surface at once. The hazard: two people writing to the same spot at once produces gibberish. Atomics is the rule "pick up the marker, make your change, put it down, as one uninterruptible step." Without it, two workers could both read, both compute, and both write, silently losing one increment. That's a data race.

What's actually happening:

A SharedArrayBuffer (SAB) is a fixed length raw byte buffer transferable to any Worker, but unlike a regular ArrayBuffer transfer (which moves ownership), an SAB is truly shared: main thread and every worker hold live views into the same physical memory. Workers map typed array views (Int32Array, Float64Array, etc.) over the SAB to read/write typed values; because memory is genuinely shared, one thread's write is immediately visible to all others, the power and the hazard in one sentence.

Atomics provides three guarantees fixing the hazard: (1) atomicity, reads, adds, and writes as one indivisible CPU level instruction, so no thread ever observes an in between state; (2) sequential consistency, Atomics operations form a global happens before ordering the CPU/compiler cannot reorder past; (3) wait/notify, Atomics.wait (Workers only) and Atomics.notify provide a low overhead mutex/semaphore for coordinating threads.

COOP + COEP headers: after the Spectre CPU vulnerability (2018), browsers disabled SharedArrayBuffer entirely, because a high resolution timer plus shared memory is a reliable side channel attack. It was re enabled (2020) only inside a cross origin isolated context, requiring two response headers: (prevents embedding in an attacker's opener frame) and (blocks any sub resource that hasn't explicitly opted in via ). window.crossOriginIsolated tells you at runtime whether both are active, check it before ever touching SharedArrayBuffer.

The teaching pattern: summing 10 million integers two ways to show the real wall clock difference. A COOP/COEP badge checks on mount, red if headers are missing (parallel controls disabled), green if present. The serial run allocates a SAB (for identical data across both paths), fills it, and sums it in a plain for loop on the main thread, which blocks the main thread entirely for the run's duration, visibly freezing the UI, demonstrating exactly why offloading CPU heavy work to Workers matters. The parallel run spawns N Workers (1/2/4/8), each given a slice of the shared data buffer plus a shared progress buffer; each Worker accumulates a local sum and periodically calls Atomics.add on its progress slot. The main thread runs an rAF loop calling Atomics.load on each slot to drive a live progress bar, zero copy polling, no message overhead. Partial sums are postMessage'd back and reduced; the final total is always exactly 10,000,000, easy to verify. A speedup display shows the real ratio, typically 2, 3 no on a 4 core laptop once worker creation cost is amortized by a large enough array.

Try it / ask yourself: Why does Atomics.add need to be a single indivisible instruction rather than a plain? Why does COOP/COEP exist as an HTTP header gate rather than a JS level permission?

Part 9, Platform Capability Strategy.

The big idea: the web platform is not a monolith, it's a negotiation between what you need, what browsers support today, and what you can enforce at the edge. Turning that negotiation into a durable, org wide policy is a principal engineer level skill.

Intuition anchor: the web platform is a hardware store with different stock at different branches. The flagship downtown store (Chrome Canary) carries everything; the suburban branch (Safari 16) is missing a few aisles; the rural outpost (older Firefox) has only the basics. A good architect doesn't design a store that only works downtown, they write a shopping list: "get the good stuff if it's there, substitute X if not, skip the feature entirely if neither is available." That list is feature detection. The loading dock policy, what's allowed through the back door, is the security header layer.

What's actually happening:

Feature detection, never browser sniffing. The correct pattern is always (or ), never. UA strings are unreliable, spoofable, and tell you nothing about whether this specific version actually has the feature. Probing the object directly tells you the truth, right now, in the tab that's actually running.

Three tier degradation. Every capability sits on one of three rungs: Native (the API exists, use as is, zero extra cost), Polyfill/vendor prefix (a partial implementation exists, an older API shape, a vendor prefix, or a JS shim, loaded only for browsers that need it, not everyone), or Unavailable (nothing works, you omit the feature or show a graceful message; you never crash the app).

Origin Trials. Between "experimental" and "stable," browsers ship features behind an Origin Trial: you register your origin and get a token embedded as a tag or header. The feature activates for that origin only, in production, with no browser flag needed, this is how teams run real world experiments on cutting edge APIs before general availability.

Security/perf headers as policy, not opt in JS. Some advanced APIs are gated at the HTTP header layer, not the JavaScript layer, SharedArrayBuffer (Part 8) is the running example: without both COOP and COEP, window.crossOriginIsolated is false and the constructor throws, no matter what your JS says. The mature move is encoding these headers as CDN defaults, so teams opt out with justification rather than remembering to opt in.

The teaching pattern: a capability registry probes five real APIs live, View Transitions (, Chrome 111+, fallback: instant swap), Compression Streams (, available in Chromium/Firefox, the demo actually compresses a string and reports real gzip savings), File System Access (, Chromium only, falling back first to then to read only FileReader), Navigation API (, Chrome 102+, falling back to history.pushState which can't intercept external links or back/forward), and Scheduler/postTask (Chrome 94+, falling back to queueMicrotask for high priority and for background, neither carries real priority semantics). Each shows a live badge (native/polyfill/unavailable). A policy header table lists six headers every org's edge config should carry, COOP/COEP (unlocks SharedArrayBuffer), CSP (blocks XSS; watch for as a smell), Permissions Policy (explicitly deny camera/mic/geolocation you don't use, claim only what you need), (hashed static assets cached a year, no revalidation), and (stops compressed/uncompressed responses being served interchangeably by intermediate caches), each marked required or recommended. A live readout of window.crossOriginIsolated and drives home the point: the header, not the JS, is the actual gatekeeper.

Try it / ask yourself: Why is UA sniffing always the wrong approach even when it "works" in testing? Why would an org bake COOP/COEP into CDN defaults rather than let each team decide?

Part 10, WebRTC P2P Data Channel.

The big idea: WebRTC is the only browser API that creates a direct, encrypted, peer to peer channel between two devices, once established, no server relays the data at all.

Intuition anchor: two people who want to pass notes directly, but are in separate rooms and don't know each other's address. They use a mutual friend (the signaling server) to swap addresses just once, "I'm at table 4, you're at table 12", and from then on walk notes directly to each other. But offices have reception desks that won't let strangers through (NAT and firewalls): a STUN server is like checking a mirror outside to read your own visitor badge (your public IP); if the building is on full lockdown (symmetric NAT), a TURN server physically carries every note between the two people, a fallback, not the plan. The WebRTC handshake is the address swap ceremony; the data channel is the direct note passing that follows.

What's actually happening:

RTCPeerConnection is the core object managing everything, ICE negotiation, DTLS encryption, SRTP media transport, and the data channel multiplexed on top.

The offer/answer dance (SDP): Peer A calls createOffer, producing an SDP blob listing A's capabilities (codecs, ICE credentials, DTLS fingerprint). A calls, which starts ICE candidate gathering, then sends the offer over any signaling channel (WebSocket, HTTP, WebRTC doesn't specify; the guide jokes "carrier pigeon" would work too). B receives it, calls, then createAnswer +, and sends the answer back; A calls. Now both peers share an SDP, they know what they're connecting as, but not yet where each other is.

ICE (Interactive Connectivity Establishment) gathers candidates, each a possible network path: host candidates (local interfaces, e.g. ), srflx (server reflexive, public IP discovered via STUN), and relay (a TURN server address, used only when direct paths fail). Each candidate is sent to the peer via signaling as it's discovered (onicecandidate); both sides run STUN connectivity checks across all candidate pairs in parallel, and the best working pair wins.

Once a working ICE pair is found, a DTLS handshake negotiates encryption keys (TLS's cousin, but for UDP); data channels ride on top of SCTP over DTLS.

RTCDataChannel: created by the initiator via; the other peer receives it via pc.ondatachannel. Once onopen fires, behaves like a bidirectional socket, text or binary, ordered or unordered, reliability configurable, and critically, the message never touches your server.

TURN fallback: corporate firewalls and symmetric NATs block direct peer to peer UDP; a TURN server relays every packet instead, costly in bandwidth, but guarantees connectivity. TURN is configured in iceServers alongside STUN; ICE always tries direct paths first, using the relay only as a last resort.

The teaching pattern: two RTCPeerConnection objects simulated within a single tab, with a tiny in page signaling bus standing in for a real WebSocket server, the full handshake plays out with no actual network setup required. An ICE server config panel shows the real production iceServers shape (one STUN, one TURN with credentials) even though the loopback demo finds host candidates instantly. Clicking "Connect peers" runs the entire sequence live: A creates the data channel and offer, the bus hands it to B, B answers, both sides exchange ICE candidates via onicecandidate/addIceCandidate, checks complete, DTLS handshakes, and the data channel opens, both status badges turn green. A signaling log timestamps every SDP/ICE exchange; an ICE candidate log shows each gathered candidate's type/IP/port as it arrives. Once connected, typing in either panel sends over with zero server involvement, arriving in the other panel via onmessage. Reset cleanly closes both channels and connections and re enables the Connect button.

Try it / ask yourself: Why does WebRTC need a signaling channel at all if the whole point is a direct connection? What's the practical cost difference between a candidate that resolves as srflx versus one that has to fall back to relay?

Glossary.
DOM, the live object tree representing a page; the substrate every rendering framework builds on.
Event bubbling / delegation, events propagate up the tree from target to ancestors; one listener on a parent can handle events from all (including future) children via.
localStorage / sessionStorage, synchronous, string only, origin scoped key/value storage; persists across sessions (localStorage) or clears with the tab (sessionStorage).
IndexedDB, async, transactional, structured, large capacity origin scoped database; the right tool once you outgrow simple key/value storage.
AbortController / AbortSignal, universal cancellation primitive; fires an event and rejects any fetch holding that signal with AbortError.
IntersectionObserver / ResizeObserver / MutationObserver, built in observer APIs reacting to viewport intersection, element resize, and DOM subtree mutation respectively, without polling.
Web Worker, a genuinely separate thread with no shared memory (data crosses via structured clone); no DOM access.
Structured clone, the deep copy mechanism moving data between main thread and Worker (or across postMessage generally).
Service Worker, an off thread, persistent JS proxy that intercepts every fetch from a page; enables offline caching, background sync, and push.
Cache Storage, the async store a Service Worker reads/writes; versioned manually by cache name.
Cache First / Network First / Stale While Revalidate, the three canonical Service Worker caching strategies, trading off freshness against offline resilience.
Outbox pattern, queue writes locally (typically IndexedDB) when offline; drain and sync the queue on reconnect.
ReadableStream / WritableStream / TransformStream, the Streams API's producer/consumer/transform primitives; backpressure is enforced because pull only fires when the consumer is ready.
WebSocket, a full duplex, low per message overhead channel established via an HTTP Upgrade handshake; reconnection is manual.
SSE (EventSource), a one way (server becomes browser) stream over plain HTTP with automatic reconnection via.
Long polling, a treadmill of full HTTP request/response cycles simulating push; maximally compatible, least efficient.
BroadcastChannel, same origin, cross tab/worker/iframe messaging bus with no server involved.
Page Lifecycle (visibilitychange, pagehide, pageshow), the browser's states/signals for tab visibility, freezing, and BFCache restore; pagehide is the safe last flush point, not beforeunload.
BFCache (back/forward cache), a frozen, instantly restorable page snapshot; disqualified by beforeunload listeners.
requestAnimationFrame (rAF), schedules work synchronized to the next paint; auto pauses on hidden tabs.
requestIdleCallback (rIC), schedules low priority work during browser idle time, yielding to rAF and other urgent work.
SharedArrayBuffer (SAB), a byte buffer genuinely shared (not cloned) across threads/Workers.
Atomics, atomic, sequentially consistent operations (plus wait/notify) that make shared memory safe to mutate from multiple threads without data races.
COOP / COEP, and headers required to enter a cross origin isolated context, which is required to use SharedArrayBuffer.
crossOriginIsolated, the runtime boolean confirming COOP+COEP are both active.
Feature detection, probing / directly, never sniffing the user agent string.
Origin Trials, a token gated mechanism to enable pre GA browser features on a specific production origin without a browser flag.
RTCPeerConnection, the core WebRTC object managing ICE, DTLS, media, and data channels.
SDP (Session Description Protocol), the offer/answer blob describing a peer's codecs, ICE credentials, and DTLS fingerprint.
ICE (Interactive Connectivity Establishment), the candidate gathering and connectivity check process (host / srflx / relay candidates) that finds a working network path between two peers.
STUN, a server that tells a peer its own public IP/port behind NAT.
TURN, a relay server that carries all traffic between peers when a direct path can't be established.
RTCDataChannel, the bidirectional, server free data channel opened over an established RTCPeerConnection.


Part 5. Dom Fetch Storage.

DOM + fetch + storage.
Before any framework, the browser is already a complete application platform: it can build UI (DOM), respond to people (events), remember things across visits (storage), keep time (timers), and talk to servers (fetch). This PoC uses only those primitives, no React, no Vue.

Intuition.
localStorage is sticky notes on the fridge. Close the kitchen, come back tomorrow, the notes are still there. Plain variables, by contrast, are a thought you forget the moment you leave the room: gone on reload.
An event listener is a doorbell wired once: "when click happens, run this."
fetch hands you a claim ticket (a Promise) immediately and the actual goods later, which is why you await it instead of getting the value on the spot.

What's actually happening.

The DOM is a live object tree representing the page; document.createElement makes nodes and append/replaceChildren attach them, which is what triggers the browser to render. Events flow through that tree (capture becomes target becomes bubble); subscribes, and you must remove listeners / timers on teardown or you leak.

Storage: localStorage and sessionStorage are synchronous, string only key/value stores scoped to the origin, localStorage persists across sessions, sessionStorage clears with the tab. Because they store strings, structured data is JSON.stringify'd on the way in and JSON.parse'd on the way out. (Their async, transactional, large capacity sibling is IndexedDB, the right tool once you outgrow simple key/value.)

Timers (setInterval/setTimeout) schedule callbacks as macrotasks. fetch returns a Promise that resolves to a Response; you await the body  separately because the body streams.

Walkthrough.

The PoC is a no framework bookmark app mounted via the contract's hook, with a clean teardown.

Persisted list (DOM + events + storage). On mount it reads, JSON.parses it (defaulting to ), and renders. Adding an item (button click or Enter keydown, two listeners, same handler) pushes to the array, JSON.stringifys it back to localStorage, and re renders by rebuilding the with createElement. Deleting filters the array and persists again. The teaching moment: add items, reload the page, they're still there, because the source of truth is on the fridge (localStorage), not in a variable that dies with the page.

Timer. A setInterval updates a clock element every second, showing live DOM mutation driven by a timer.

Fetch. A button calls fetch (against a URL so it works offline), awaits, and writes the result into the DOM, the Promise lifecycle in miniature.

Teardown. mount returns a cleanup that clearIntervals the clock and empties the root. This matters: without it, navigating between PoCs would leak a running timer every visit. It's the manual version of what useEffect's cleanup does for you in React.

Tools.
DOM API (document.createElement, append, replaceChildren), build and update UI by hand; what every framework's renderer ultimately calls.
addEventListener, subscribe to events; remember the matching removeEventListener/teardown to avoid leaks.
localStorage (+ JSON.stringify/parse), synchronous, string only, origin scoped persistence across sessions; reach for it for small simple key/value state (use IndexedDB when you need async/large/structured).
setInterval / setTimeout, schedule recurring/deferred work; always pair with clearInterval/clearTimeout on teardown.
fetch, returns a; await the body  separately.
DevTools becomes Application tab, inspect/edit localStorage and sessionStorage live; the go to tool for debugging persistence.
DevTools becomes Network tab, watch fetch requests, payloads, timing, and failures.
DevTools becomes Elements tab, verify your createElement output landed in the DOM as expected.

The point is to see what's yours versus what a framework automates, every framework's render loop, persistence layer, and effect cleanup is built on exactly these primitives.


Part 6. Abort Intersection Observer.

AbortController + Observers.
The browser ships three built in observer types that let you react to structural change instead of polling, and AbortController is the universal off switch for any async operation that takes too long or is no longer needed.

Intuition.
IntersectionObserver is a tripwire: you attach it to a sentinel element at the bottom of a list and it calls you the moment that element enters the viewport. No scroll listeners, no getBoundingClientRect in a loop, no requestAnimationFrame throttling, just "tell me when this crosses into view."
ResizeObserver is a tape measure that re reads itself whenever the box changes shape. The old approach, listening to window.resize, only fires when the window changes, which misses every CSS grid, flex, or JS driven resize that changes one element but not the viewport.
MutationObserver is a security camera aimed at a DOM node: "tell me every time a child is added or removed" (or attributes change, or text changes).
AbortController is the plug. You create one before starting any long or cancellable work, pass its wherever the API accepts a signal, and call when you want everything stopped. The signal fires an event that propagates to every consumer holding a reference.

What's actually happening.

AbortController.

returns an object with two things: a controller (the handle you call on) and a controller.signal (a read only AbortSignal that you hand to fetch, addEventListener, or your own code). When you call, the signal transitions to, fires an event, and every fetch holding that signal rejects with a. This is the correct way to cancel an in flight fetch, closing the race between "user navigates away" and "response arrives".

Event delegation.

Instead of attaching a click listener to every card, you attach one listener to the parent container. Events bubble up the DOM tree, so a click on any child card bubbles up to the container. Inside the handler you use to find the card that was actually clicked. One listener handles arbitrarily many children and works for elements added after the listener was attached, which is exactly what infinite scroll creates.

IntersectionObserver.

watches whether an element intersects the viewport (or a parent scroll container). callback fires with an array of IntersectionObserverEntry objects; each has isIntersecting (a boolean) and intersectionRatio (0, 1). Attach it to a sentinel at the bottom of your list and in the callback call your load function when isIntersecting is true. Call when there are no more pages to load.

ResizeObserver.

fires whenever an observed element's content box changes size. The callback receives; use entry.contentRect.width and for the dimensions. Always call on teardown, like all observers, it holds a reference to the element.

MutationObserver.

fires when the DOM subtree you're observing changes. The config object controls what you're watching: fires on child add/remove, fires on attribute change, fires on text change. Each MutationRecord in the callback has addedNodes and removedNodes NodeLists. Call to stop watching.

Walkthrough.

The PoC has a left column (infinite scroll feed) and a right column (three observer demo panels).

Infinite scroll feed. On mount an IntersectionObserver is attached to a zero height sentinel placed after the feed list. The first time it enters the viewport the observer calls loadPage, which creates a fresh AbortController, passes its signal to fakeFetch, and starts a 700ms fake delay. The spinner shows and the "Cancel fetch" button fades in. After 700ms (or immediately on cancel) the posts are rendered via renderCard and appended. Scrolling past the bottom triggers the next page. When all 60 posts are loaded, is called, the sentinel never triggers again.

Canceling a fetch. The "Cancel fetch" button calls. This fires the event on the signal, which our fakeFetch listens for: it clears the pending timeout and rejects with AbortError. The catch block checks and updates the spinner text. Scrolling down again creates a new AbortController and retries, the old aborted controller is discarded.

Event delegation. One click listener sits on the feed container. Each card has set. Clicking anywhere inside a card causes the click to bubble to the feed; the handler calls to find the card, increments a counter, and toggles a highlight ring. This is how frameworks like React implement synthetic events, and why you don't need N listeners for N items.

ResizeObserver panel. The resizable box ( via ) is observed by a ResizeObserver. Drag its right edge: the size label updates in real time via. This fires even if you resize the box programmatically via JS, window.resize would never catch that.

MutationObserver panel. The "Add node" button appends a small to the target; "Remove node" removes the last one. A MutationObserver (configured ) logs every mutation in a small history list, showing the addedNodes and removedNodes counts. At most four recent mutations are kept in the log.

Teardown. The returned cleanup disconnects all three observers, aborts any in flight fetch, and empties the root. Without this, navigating between PoCs would leak live observers observing detached elements.

Tools.
AbortController / AbortSignal, universal cancellation primitive; pass to fetch, addEventListener, or any custom async code; call to fire the abort event and reject pending promises.
IntersectionObserver, fires when an element enters/exits the viewport or a scroll container; use for infinite scroll, lazy loading images, analytics visibility tracking. Pass to fire at 10% visibility.
ResizeObserver, fires on element content box resize regardless of cause (CSS, flex, JS); more precise than window.resize for component level sizing.
MutationObserver, watches a DOM subtree for child additions/removals, attribute changes, or text changes; use when you need to react to third party DOM mutations you can't control directly.
Event delegation (element.addEventListener on a parent + ), one listener handles all current and future children; essential for dynamically generated lists., always call on teardown for all observer types; a live observer holds a reference to the observed element and prevents GC.
DevTools becomes Elements tab, step through the DOM to verify sentinel placement, card attributes, and MutationObserver target structure.
DevTools becomes Network tab, watch the fake fetch in the timeline (it uses a Promise, not a real request, but real world cancellation shows up as a canceled request row).
DevTools becomes Performance tab, record a scroll session and look for IntersectionObserver callbacks in the flame chart; verify they are short and don't cause layout.
DevTools becomes Sources becomes Event Listeners, inspect which elements have active listeners attached; useful for confirming delegation (one listener on the parent) vs. per item listeners.


Part 7. Worker Indexeddb.

Web Workers + IndexedDB.
The browser gives you a second (and third, and fourth.) thread via Web Workers, and a real async database via IndexedDB, both APIs are already there, no install required, and together they let you build apps that stay responsive and work offline.

Intuition.

Web Worker, imagine your main chef (the UI thread) is taking an order and plating food at the same time. One complicated dish blocks everything else. A Web Worker is a second chef in a back kitchen: you shout the task through a window (postMessage), they work independently, and shout the result back when done. The dining room (your UI) keeps running the whole time.

IndexedDB vs localStorage, localStorage is a sticky note on your monitor: fast to grab, but tiny, string only, and it blocks the whole browser to read/write. IndexedDB is a filing cabinet with labeled drawers and locks (transactions): it holds megabytes of structured data, reads/writes happen asynchronously (so the UI thread never stalls), and a transaction either fully commits or fully rolls back, no half written state.

What's actually happening.

Web Workers run in a separate OS thread. The main thread and the worker share no memory by default, data crosses the boundary via structured clone, which deep copies anything JSON serializable (plus typed arrays, Blobs, etc.). Because there's no shared memory, there are no race conditions, but there's also no DOM access from inside a worker, it can only compute and message back.

boots the worker. sends a clone of data to the worker's self.onmessage. The worker calls to reply, and the main thread receives it via worker.onmessage. You can transfer ownership of typed arrays (zero copy) with the transfer argument if you need raw speed.

IndexedDB is an in browser object store. The full flow, opens (or creates) the database; the onupgradeneeded callback runs if the schema needs changing.
Every read/write happens inside a transaction. Mode is or.
The object store  exposes request based methods, etc. Each returns an IDBRequest, you listen for /.
The transaction commits automatically when all its requests have settled and no new ones are opened.

The API is intentionally low level (and notoriously verbose, libraries like Dexie.js wrap it). The PoC uses raw IDBDatabase so you can see every layer.

Walkthrough.

The demo has two panels that teach independently.

Left, Worker vs main thread. A spinner animation runs continuously to prove the UI thread is alive. Clicking "Run on main thread" executes a trial division prime sieve for 500,000 numbers synchronously, the spinner freezes because JavaScript is single threaded and nothing else can run while that loop occupies the call stack. Clicking "Run in Worker" does the identical computation but inside a Blob URL Worker: fires the work, the main thread returns to event loop duty (spinner keeps spinning), and worker.onmessage delivers the result seconds later with no freeze. The spinner is your visual proof, frozen means blocked, spinning means alive.

The worker source is inlined as a Blob URL (URL.createObjectURL) so no separate file is needed. This is a common pattern for self contained workers in a bundled app.

Right, IndexedDB notes. Notes are stored in an IndexedDB object store with autoIncrement keys. On mount, openDb fires asynchronously, the UI renders immediately and the status line updates when the DB is ready. Adding a note opens a transaction, calls, waits for oncomplete, then re reads all notes with a transaction and rebuilds the list. Deleting a note does the same pattern. Reload the page, notes survive because IndexedDB persists to disk, not just memory. The DevTools becomes Application becomes IndexedDB panel lets you inspect the object store directly.

Teardown. The cleanup function terminates any live worker, revokes the Blob URL (freeing memory), closes the DB connection, and clears the DOM, matching the same discipline shown in L01.

Tools., spawns an isolated thread; pass a script URL or a URL for inlined workers.
/ onmessage, the only channel between threads; data is deep cloned via structured clone (no shared references).
/, inline a worker script without a separate file; always revoke on teardown to free memory., forcibly stops the worker; call this in cleanup to prevent orphaned threads., opens or creates a database; onupgradeneeded is where you create/alter object stores.
IDBTransaction, wraps a set of reads/writes; either fully commits or fully aborts; always use mode for writes, for reads (allows parallelism).
/ /, the core CRUD surface; each is request based and non blocking.
DevTools becomes Performance tab, record a trace; the main thread flame chart will show the blocking prime sieve as a single red long task vs the worker version that barely touches the main thread.
DevTools becomes Application becomes Web Workers, lists running workers; inspect their scope and send test messages.
DevTools becomes Application becomes IndexedDB, browse object stores, inspect records, manually delete entries; essential for debugging persistence issues.
DevTools becomes Application becomes Storage becomes Quota, see how much origin storage is used; IndexedDB shares the quota with Cache Storage and OPFS.
Dexie.js, a promise based wrapper over IndexedDB that eliminates the request callback boilerplate; use it in production unless you need the lowest level control.


Part 8. Service Worker Shell.

Service Worker Shell.
A Service Worker is a programmable network proxy living between your page and the internet, it intercepts every fetch call and decides whether to serve from cache, hit the network, or return something else entirely.

Intuition.

Think of a Service Worker like a diligent assistant stationed at your building's mailroom. Every package (network request) that leaves or enters goes through them. On their first day (install), they stock a backroom shelf (Cache Storage) with the essentials, the HTML, CSS, and JS your app needs to open. After that, any time your app asks for something:
Cache First: the assistant checks the shelf first. If it's there, the delivery happens instantly, no trip to the post office. Only when the shelf is empty do they go to the network.
Network First: the assistant tries the post office first, they want the freshest version. But if the post office is closed (offline), they fall back to whatever's on the shelf.

The key insight: the page never knows the difference. It just calls fetch and gets a Response back. The SW intercepts silently.

What's actually happening.

Registration happens in JavaScript on the page. The browser downloads and runs it in a separate thread, no DOM access, no shared memory with the page.

The install event fires first. This is your chance to pre cache the app shell (the minimum HTML/CSS/JS to render anything). You call, if any resource fails to cache, the entire install fails and the SW is discarded. This is deliberate: a broken install is safer than a broken offline experience.

The activate event fires when the SW is ready to take control. Here you prune old cache versions  and call so the SW controls already open tabs without a reload.

The fetch event fires for every request the page makes. Inside, you call, whatever that promise resolves to becomes the response. If you don't call respondWith, the request goes to the network normally.

Caching strategies are just decision trees inside the fetch handler:
Cache First, great for immutable assets (CSS, JS with content hashes).
Network First, great for API responses where freshness matters but offline fallback is acceptable.

skipWaiting forces a waiting SW to activate immediately, bypassing the "wait until all tabs are closed" safety gate. Useful in development; risky in production if the new SW expects a different cache format.

Cache Storage is a separate API from localStorage, async, keyed by, storing pairs. You manage versioning manually: bump the cache name, populate fresh copies in install, delete old names in activate.

Walkthrough.

The demo has three panels, all connected.

Lifecycle panel. Click Register SW to step through install becomes waiting becomes active. The four phase indicators light up in sequence. During install you can watch the app shell resources populate the cache in real time. The skipWaiting button becomes available during the waiting phase, clicking it forces immediate activation. Unregister tears everything down and clears both caches, letting you start over.

Cache Storage inspector. Two panes show and live. fills during install with the three precached shell files. populates lazily as API routes are fetched for the first time, this is the stale while revalidate / network first dynamic cache growing at runtime.

Fetch interceptor. Once the SW is active, the URL buttons fire simulated fetch calls. Toggle between Cache First and Network First before firing to see the log change. For cache first: a shell resource hits immediately (green "HIT"); an API route misses on first fetch (amber), goes to network, and then hits on subsequent fetches. For network first: the demo has a 30% random network fail rate to show the offline fallback path, you'll see the log show "network failed becomes stale fallback" when that triggers.

The log shows every step: the cache lookup, the hit/miss verdict, the network round trip, and the cache.put that stores runtime responses. This is the exact decision tree that runs inside a real fetch event handler.

The teaching moment: reload is no longer required for a cache hit. The SW is installed once and then silently serves from cache on every subsequent request, making the app load instantly and work offline.

Tools.
Service Worker API (navigator.serviceWorker.register, install/activate/fetch events, event.waitUntil, event.respondWith), the hook points for every SW feature; use when you need offline support, push notifications, or background sync.
Cache Storage API (caches.open, cache.addAll, cache.match, cache.put, cache.delete), the persistent store the SW reads from; versioned by name, managed entirely by your code.
skipWaiting +, lifecycle escape hatches; skipWaiting forces immediate activation, clients.claim takes control of open tabs; use both during development, be careful in production.
DevTools becomes Application becomes Service Workers, inspect registration state, force update, send skipWaiting, trigger push/sync events; the primary debugging panel.
DevTools becomes Application becomes Cache Storage, browse every cached pair by cache name; essential for verifying what got precached and what's stale.
DevTools becomes Network tab becomes "Offline" checkbox, simulate going offline to verify your fallback strategy actually works end to end.
DevTools becomes Network tab becomes "Service Worker" column, shows in the initiator when a response came from the SW, vs a direct network hit.
Workbox (Google), a production library that wraps the raw SW APIs with strategy objects (CacheFirst, NetworkFirst, StaleWhileRevalidate), precache manifests, and expiration plugins; reach for it instead of hand rolling once the PoC patterns are understood.


Part 9. Realtime Transports.

Realtime transports.
When you need the server to push data to the browser, you have three real choices, WebSocket, SSE, and long poll, and picking the wrong one costs you either complexity, compatibility, or efficiency.

Intuition.

Imagine a sports scoreboard updating live:
Long poll is like calling a hotline and waiting on hold: you dial in, the operator says "hold on.", and the moment the score changes they read it to you. Then you hang up and immediately dial again. Every piece of news costs a full phone call.
SSE (Server Sent Events) is like subscribing to a radio station: you tune in once, and the broadcaster keeps talking. You can't talk back over the same channel, but for one way news (scores, notifications, feeds) it's beautifully simple.
WebSocket is like a walkie talkie: one quick handshake and then both sides can talk any time, with virtually zero overhead per message. Ideal when you need the browser to send, too, a chat, a collaborative doc, a game.

What's actually happening.

Long poll.

The browser fires a normal HTTP request. The server deliberately doesn't respond until it has something to say (or a timeout hits). The moment the response arrives, the browser immediately fires another request. From the outside it looks like streaming; under the hood it's a treadmill of complete HTTP cycles. Every cycle incurs the full cost: TCP connection overhead (or HTTP/2 connection reuse), headers, status codes. Works with every proxy, CDN, and firewall ever built.

Server Sent Events (SSE).

The browser opens one HTTP GET with. The server responds with and then keeps the response body open, writing newline delimited messages  forever. The EventSource browser API handles all of this: parsing, buffering, and, crucially, automatic reconnection using the header (the server stamps each event with an field; on reconnect the browser sends it back, letting the server resume without a gap). SSE travels over plain HTTP, so CDNs and proxies that understand HTTP/2 handle it natively. One way (server becomes browser) only.

WebSocket.

WebSocket starts as an HTTP request with an header. The server responds, and the TCP connection is repurposed as a message framed, binary capable, full duplex channel. After the handshake, messages have a tiny 2, 10 byte frame header, no HTTP overhead per message. This matters at scale: 1 million messages/second with SSE or long poll would carry 1 million HTTP round trips; over WebSocket they're 1 million 10 byte frames on persistent connections. Bidirectional: from the browser reaches the server on the same socket. Reconnection is manual, you implement backoff yourself (or use a library like socket.io or ).

Reconnection matters.

All three transport lose their connection if the network blips. Long poll is immune by design (the next poll just succeeds). SSE reconnects automatically. WebSocket reconnects only if you implement it, the raw WebSocket object does not retry.

Walkthrough.

The demo lets you start and stop all three transports simultaneously so you can observe their behaviour in parallel.

Starting a transport. Click "Start WebSocket", "Start SSE", or "Start Long poll". Each panel immediately shows the network layer events specific to that transport:
WebSocket logs the Upgrade handshake, then individual frames arriving.
SSE logs the single GET, then events arriving on the open stream.
Long poll logs each individual request  as a separate line, watch the request counter climb much faster than the message counter for the other two.

Stats row. Every panel tracks three numbers: msgs (payload events delivered), reqs (HTTP or WS requests made), and reconnects. Run all three at the same speed and compare: WebSocket and SSE each make 2 requests total (one initial + one after the simulated reconnect), while long poll's request count grows with every event.

Simulated disconnect. After 5 ticks, WebSocket and SSE both simulate a connection drop. You can see the disconnect in the log (red), then the reconnect (amber). WebSocket needs a fresh Upgrade handshake; SSE reconnects with the header already set.

Tradeoff table. The table below the panels summarises protocol, direction, browser send ergonomics, per message overhead, reconnect model, proxy compatibility, and best fit use case, the axes you'd use to make the call in a real architecture decision.

Stopping. Click "Stop" at any time. The teardown cancels all pending timers, exactly as useEffect cleanup or an AbortController would in a production app.

Tools.
WebSocket API, browser's built in WS client; ws.onmessage; use when you need bidirectional low overhead messaging (chat, games, collaborative editing).
EventSource API, browser's built in SSE client; handles reconnect and automatically; use for one directional server becomes browser feeds (notifications, live scores, log tails).
fetch / XMLHttpRequest, the primitives behind long poll; pair with AbortController so you can cancel an in flight poll on teardown.
AbortController / AbortSignal, cancel in flight fetch requests; essential for long poll teardown to avoid firing the next poll after the component unmounts.
DevTools becomes Network tab, the single best debugging tool for all three transports; filter by "WS" to see WebSocket frames; SSE connections appear as long lived XHR entries where you can inspect each event; long poll shows up as many short lived requests. Watch the "Waterfall" column to see the hold time.
DevTools becomes Network tab becomes WS becomes Messages, drill into a live WebSocket connection to see every frame in real time, including direction (↑ sent, ↓ received), size, and timestamp., a drop in WebSocket replacement that adds exponential backoff reconnection; the first thing to reach for in production rather than rolling your own.
socket.io, WebSocket with a long poll fallback, rooms, namespaces, and acknowledgements; worth evaluating when you need those features or maximum compatibility., a fetch based EventSource replacement that supports POST bodies, custom headers, and proper AbortController integration (standard EventSource cannot send headers).


Part 10. Page Lifecycle Broadcast.

Page Lifecycle + BroadcastChannel.
The browser is not just a renderer, it is an operating system for your tab, managing visibility, freezing, caching, and inter tab communication, all without a server.

Intuition.
BroadcastChannel is a walkie talkie network for every tab open on the same origin. You say something on channel "myapp" and every other tab tuned to that channel hears it instantly, no WebSocket, no server, no polling.
Page lifecycle is the browser telling your code "we're putting you to sleep" (page hidden, possibly frozen for BFCache) or "you're back" (pageshow restored). If you don't listen, you'll miss the last chance to save unsaved state before the page is silently frozen.
requestAnimationFrame (rAF) is asking the browser: "call me right before your next paint." It is frame synchronized, perfect for animation, wrong for background work.
requestIdleCallback (rIC) is asking: "call me when you have nothing urgent to do." The browser passes a deadline object; you stop when time runs out. Perfect for analytics, prefetch, or low priority processing.
File API / drag drop lets you read a file the user drags in, the file bytes go directly from disk to your JavaScript without any upload. FileReader is the bridge.

What's actually happening.

BroadcastChannel.

opens a named message bus scoped to the origin. Any tab, worker, or iframe on the same origin that also opens a channel with the same name participates. sends structured cloned data to every other subscriber, not yourself. unsubscribes; always call it on teardown or the channel stays open and leaks.

Page lifecycle.

The Page Lifecycle API is a W3C spec codifying states a page moves through: Active becomes Hidden becomes Frozen becomes Discarded, plus a BFCache path (Frozen becomes Resumed). Key events, fires when the tab becomes visible/hidden (switching tabs, minimizing). Check document.visibilityState for or. Use this to pause expensive work when hidden., fires just before the page is unloaded or before it is frozen for BFCache. means "BFCache is taking this". This is your last reliable flush point: write unsaved data to localStorage here., fires on initial load (persisted=false) and on BFCache restore (persisted=true). On BFCache restore the DOM is exactly as the user left it, reinitialize connections (WebSocket, BroadcastChannel) here.

beforeunload is not BFCache safe: adding a listener disqualifies the page from BFCache in many browsers. Prefer pagehide.

rAF vs rIC.

calls cb with a high resolution timestamp on the next vsync aligned frame (≈16 ms at 60 Hz). The callback runs in the "render steps" of the event loop, synchronized with painting. Use it for animations and canvas drawing, work that must be visible this frame. Never block the frame with heavy computation here.

calls cb with an IdleDeadline when the browser has spare capacity at the end of a frame. tells you how many milliseconds are left; loop while it is positive, then re schedule. timeout is a hard cap, if idle time never comes, the callback fires after that many ms. Not available in every browser (notably missing in Safari pre 16); feature detect or polyfill with a setTimeout fallback.

File API.

e.dataTransfer.files in a drop handler gives you a FileList. Create a FileReader, call (or readAsArrayBuffer for binary, readAsDataURL for embedding), and listen for reader.onload, the result is in reader.result. This is entirely client side; no network involved.

Walkthrough.

This PoC is split into two columns, each demonstrating a different cluster of APIs.

Left column, BroadcastChannel + lifecycle:

Lifecycle panel. As soon as the demo mounts, it registers visibilitychange, pagehide, and pageshow listeners. Switch tabs and the badge updates to "hidden"; come back and it flips to "visible". Every event is logged in the scrollable box with a timestamp. The pagehide handler does the critical thing: it flushes the textarea to localStorage synchronously before the page might be frozen. Without this flush, a BFCache frozen page would restore with the correct UI but the storage would be stale.

Shared note textarea. Any keystroke calls saveNote, which writes to localStorage and broadcasts on the BroadcastChannel. Any other tab with this PoC open receives the message in bc.onmessage; because the sender's tabId is included, the receiving tab can skip self updates (the browser already does this, but being explicit documents intent). Open two browser tabs side by side and type in one, the other updates live.

Right column, rAF, rIC, File drop:

rAF panel. Pressing "Start animation" kicks off a requestAnimationFrame loop that draws a bouncing ball on a each frame. rafFrame increments visibly so you can see the per frame cadence. Stopping the animation calls cancelAnimationFrame, critical, or the loop outlives the demo. The frame count does not increment when the tab is hidden, because rAF pauses automatically on hidden tabs (a platform behavior, no code needed).

rIC panel. Pressing "Start idle tasks" schedules requestIdleCallback. The callback runs a tight loop, incrementing a task counter and displaying remaining milliseconds. A progress bar fills as tasks accumulate. With the rAF animation running simultaneously you can see rIC get fewer idle callbacks, it yields to the animation. That is exactly the point: rIC does not starve important visual work.

File drop. Drag any or file onto the drop target. dragover + enables the drop (without preventDefault the browser navigates to the file). The drop handler reads, creates a FileReader, and calls readAsText. reader.onload puts the first 500 characters into a preview box. No server, no upload, no round trip.

Cleanup. The returned function cancels both rafHandle and ricHandle, calls, and removes all three lifecycle listeners. Without this, navigating away would leave a live BroadcastChannel subscriber, a running rAF loop, and dangling event listeners on document, each a memory and correctness leak.

Tools.
BroadcastChannel, same origin cross tab messaging; use for shared app state (carts, auth, notifications) without a server. Always call on teardown.
document.visibilityState + visibilitychange, detect hidden/visible; pause video, analytics, polling when hidden to save CPU/battery.
pagehide event (event.persisted), the safe flush point before unload or BFCache freeze. Prefer over beforeunload to stay BFCache eligible.
pageshow event (event.persisted), detect BFCache restores; reinitialize WebSockets, BroadcastChannels, and timers after restore.
requestAnimationFrame, schedule visual work (animations, canvas) frame by frame. Cancel with cancelAnimationFrame. Auto pauses on hidden tabs.
requestIdleCallback, schedule low priority work during browser idle time. Use to stay within budget; set timeout as a fallback. Cancel with cancelIdleCallback.
FileReader, read user dropped or selected files client side. Methods: readAsText, readAsArrayBuffer, readAsDataURL. Result in reader.result on onload.
DataTransfer.files, access files from a drop event; always call on dragover to enable dropping.
DevTools becomes Application becomes Background Services becomes Background Fetch/Sync, inspect BroadcastChannel activity and service worker lifecycle.
DevTools becomes Performance panel, record a session to see rAF callbacks aligning with vsync frames and rIC firing in idle periods between frames.
DevTools becomes Performance becomes "Enable advanced paint instrumentation", verify canvas redraws trigger GPU compositing, not layout.
DevTools becomes Memory tab, take heap snapshots before/after teardown to confirm no leaked BroadcastChannel or FileReader instances remain.


Part 11. Offline First Pwa.

Offline first PWA.
An offline first app treats the network as an enhancement, not a requirement, writes land in a local queue first, and sync happens opportunistically when connectivity returns.

Intuition.

Imagine you're writing a grocery list on a whiteboard in your kitchen. You don't need Wi Fi to write. When you get home and your phone reconnects, it automatically sends the list to the shared family app. The whiteboard is your write queue (IndexedDB). The moment you walk back into range is the online event. The shared app is the server.

Contrast this with the naive approach: "save" disabled while offline, everything lost if you lose signal mid edit. Offline first apps never block the user, they accept the write locally, always, and reconcile later.

For the Streams API: think of it like a garden hose. The water pressure (data) comes from the server, but you can only use it as fast as your bucket (the consumer) fills. Backpressure means the hose slows down when your bucket is full, the producer waits for the consumer instead of flooding the floor.

What's actually happening.

Offline write queue (IndexedDB outbox).

The outbox pattern is the standard solution: every write that can't immediately reach the server goes into a local store (here, IndexedDB) under a key like outbox. IndexedDB is the right tool because it's:
Asynchronous, never blocks the main thread (unlike localStorage).
Transactional, writes are atomic; a crash mid write doesn't corrupt your data.
Large capacity, holds megabytes to gigabytes, not the 5 MB localStorage limit.
Structured, stores JS objects, not just strings.

On reconnect (the online event, or a simulated toggle), the app reads the outbox, sends each item to the server, and on success clears the outbox. This is exactly what Background Sync (SyncManager.register) does inside a Service Worker, but here we do it by hand so every step is visible.

Service Worker model (concept).

A Service Worker is a JavaScript file the browser installs as a persistent network proxy. It runs off the main thread, survives page closes, and intercepts every fetch from your page via the fetch event. Two key lifecycle events:
install, fired once on first registration; you pre cache the app shell here.
activate, fired after old SW clients are gone; clean up old caches here.

Caching strategies that SWs implement:
Cache first, serve from cache, update in background. Best for static assets.
Network first, try network, fall back to cache. Best for dynamic API responses.
Stale while revalidate, serve cache immediately, refresh in background.

Workbox is Google's library that wraps these strategies into declarative helpers (registerRoute, StaleWhileRevalidate, BackgroundSyncPlugin). Hand rolling a SW (as in this PoC) teaches the primitives Workbox abstracts.

Streams API + backpressure.

A ReadableStream models a data source that produces values over time. The pull method is called by the runtime when the consumer is ready, this is the backpressure contract. If the consumer isn't reading, pull isn't called, so the producer doesn't overwhelm memory.

A TransformStream sits between a ReadableStream and a WritableStream. It receives chunks from the readable side and emits transformed chunks to the writable side. You chain them with.

The reader calls in a loop, getting each time, exactly like an async iterator. The stream stays paused between read calls, which is how backpressure propagates upstream to the producer.

Walkthrough.

Status bar and simulated offline toggle.

The top bar shows a colored dot (green = online, red = simulated offline) and a toggle button. Because the demo runs in an iframe/sandbox, we don't touch navigator.onLine, we maintain our own simulatedOffline boolean instead. This cleanly separates the concept from the network environment.

Write queue panel.

Type a note and click Save (or press Enter). The note goes to one of two paths:
Online path, jumps straight to the "Synced" list, simulating an immediate successful POST.
Offline path, lands in IndexedDB via. It appears in the "Queued" list with an amber badge.

Flip back online via the toggle. drainOutbox fires: it reads all queued items from IndexedDB, appends them to the synced list, clears the store, and re renders. The amber badges become green entries. This is the core loop of every offline first app.

The queue persists across page reloads because it lives in IndexedDB (not a JS variable). You can verify this: queue a few notes, reload the page, and they still appear in the queued list.

Streams panel.

Click "Start stream". A ReadableStream with a pull implementation fires a new chunk every 400 ms, six chunks total, simulating a slow chunked HTTP response. Each chunk passes through a TransformStream that upper cases it. The reader calls in a loop and appends each result to the output div incrementally.

The visual effect, text appearing word by word, is exactly how a streaming LLM response or a large file download would render: the browser doesn't wait for the full payload, it processes as chunks arrive.

Edge cases demonstrated:
The stream button is disabled mid stream to prevent concurrent readers.
The ReadableStream is closed by calling after the last chunk, which causes on the final, cleanly ending the loop.
If you click "Run again," a fresh ReadableStream is constructed, streams are single use; you can't rewind one.

Teardown.

mount returns a cleanup function that removes the online/offline event listeners and clears the DOM. Without this, navigating between PoCs would stack up listeners on window.

Tools.
IndexedDB (via indexedDB.open, IDBObjectStore, IDBCursor), async, transactional, origin scoped storage for structured data; the right persistence layer for offline queues and large datasets. Inspect live in DevTools becomes Application becomes IndexedDB.
navigator.onLine, boolean property reflecting browser network state; paired with to react to reconnection.
Service Worker (navigator.serviceWorker.register, ), a persistent off thread network proxy; intercepts fetch, enables offline caching. Debug in DevTools becomes Application becomes Service Workers.
Background Sync API (SyncManager.register, ), lets a SW retry a queued write even after the page closes. Requires a registered SW; not available in all browsers.
Workbox (, ), Google's SW library; wraps caching strategies and the Background Sync plugin declaratively. Use when you want the patterns without hand rolling the event logic.
ReadableStream, models a source that produces data over time; pull is called only when the consumer is ready (backpressure). Use for streaming HTTP responses, chunked file reads, or any producer consumer pipeline.
TransformStream, a through pipe that transforms chunks between a readable and a writable side; chain with pipeThrough.
WritableStream, the sink end of a stream pipeline; receives chunks and writes them somewhere (to a file, a socket, etc.).
Response.body (a ReadableStream), every fetch response exposes its body as a stream; you can pipeThrough a transform before reading it, enabling streaming JSON parsing, progress tracking, and more.
DevTools becomes Application tab, inspect the SW lifecycle (install/active/waiting), Cache Storage contents, and IndexedDB data side by side.
DevTools becomes Network tab, observe chunked transfer encoding on real streaming responses; compare to a buffered response., deep SW debugging: view all registered workers, force update, inspect the SW console, and check scope isolation.


Part 12. Shared Array Buffer.

SharedArrayBuffer + Atomics.
SharedArrayBuffer lets multiple Web Workers share the same memory region simultaneously, turning the browser into a genuine multi threaded runtime, while Atomics provides the thread safe operations that make shared memory safe to use.

Intuition.

Imagine a whiteboard in the middle of a conference room. Normally, each Worker gets its own photocopy of the data (that's postMessage with structured clone, safe, but slow for big datasets). SharedArrayBuffer is the whiteboard itself: every worker in the room reads and writes the same surface at the same time.

The problem with a shared whiteboard: two people writing to the same spot at once produces gibberish. Atomics is the rule that says "pick up the marker, make your change, put it down, as one uninterruptible step." Without Atomics, two workers adding to the same counter could both read, both compute, and both write, losing one increment entirely. That's a data race.

What's actually happening.

SharedArrayBuffer (SAB) is a fixed length raw byte buffer that can be transferred to any Worker, but unlike a regular ArrayBuffer transfer (which moves ownership), an SAB is truly shared: the main thread and every worker hold a live view into the same physical memory.

Workers map typed array views (Int32Array, Float64Array, etc.) over the SAB to read and write typed values. Because the memory is shared, writes from one thread are immediately visible to all others, which is both the power and the hazard.

Atomics provides three guarantees that fix the hazard:
Atomicity, reads, adds, and writes as a single CPU level instruction; no thread can observe an intermediate state.
Sequential consistency, Atomics operations are ordered; they form a global "happens before" chain that prevents the CPU and compiler from reordering them past each other.
Wait/notify, Atomics.wait (Workers only) and Atomics.notify provide a low overhead mutex/semaphore for coordinating threads.

COOP + COEP headers, After the Spectre CPU vulnerability (2018), browsers disabled SharedArrayBuffer entirely: a high resolution timer + shared memory is a reliable side channel attack. It was re enabled (2020) only for pages in a cross origin isolated context, which requires two HTTP response headers, prevents the page from being embedded in an attacker's opener frame., blocks all sub resources that don't explicitly opt in to being embedded.

The crossOriginIsolated property (true/false) tells you whether the page meets the bar. In this PoC, is the runtime check.

Walkthrough.

The demo computes the sum of 10 million integers two ways, so you can compare the real wall clock difference.

COOP/COEP badge. On mount, the PoC checks. If the dev server doesn't serve the isolation headers, you see a red badge; all the parallel controls are effectively disabled. If headers are present, you see a green badge and can proceed.

Serial run. Clicking "Run Serial" allocates a SharedArrayBuffer (even for the serial path, so both runs use identical data), fills it with s, and sums it on the main thread with a plain for loop. Crucially, this blocks the main thread for the entire duration, the UI cannot respond to input or repaint. The amber warning appears after the run completes. This is the baseline: it shows exactly why offloading to Workers matters for CPU heavy work.

Parallel run. Clicking "Run Parallel" creates the same SAB, then spawns N Workers (1 / 2 / 4 / 8, pick from the dropdown). Each Worker receives:
dataBuffer, the shared SAB with the input data
progressBuffer, a second SAB used as a progress counter array
start / end, its slice of the array
workerId, its slot index in the progress array

Each Worker iterates its slice, accumulates a local sum, and every 50,000 items calls to record progress. The main thread runs a requestAnimationFrame loop that calls Atomics.load on each slot and sums them to drive the progress bar width, this is live, zero copy polling with no message overhead.

When a Worker finishes, it postMessages its partial sum back. The main thread collects all partial sums and reduces them. The final total always equals 10,000,000 (one per integer), easy to verify.

Speedup display. After both runs complete, the PoC shows the exact speedup ratio. With 4 real hardware threads and a large enough array to amortize worker creation cost, you typically see 2, 3 no on a 4 core laptop.

Teardown. On unmount, all Workers are terminated, the rAF loop is cancelled, and the Worker blob URL is revoked to release memory.

Tools.
SharedArrayBuffer, zero copy shared memory between threads; reach for it when the data is large enough that postMessage copy cost dominates.
Atomics (add, load, store, wait, notify), thread safe operations on typed arrays over a SAB; the only safe way to mutate shared memory from multiple threads.
crossOriginIsolated, boolean property on window and WorkerGlobalScope; the runtime guard before allocating a SAB.
Worker + blob URL, inline worker code via so the PoC needs no extra file; always URL.revokeObjectURL on teardown.
requestAnimationFrame, main thread polling loop at 60fps; call Atomics.load here to read shared progress without blocking., high resolution wall clock timer; use it to measure both the serial and parallel runs for an apples to apples comparison.
DevTools becomes Performance tab, record the serial run and you will see a long yellow "Long Task" block on the main thread flame chart; the parallel run shows a nearly empty main thread with Worker activity on separate rows.
DevTools becomes Application becomes Service Workers, when debugging COOP/COEP issues, check whether a Service Worker is intercepting fetch and stripping the required headers; a "bypass for network" checkbox lets you verify.
DevTools becomes Console, is the fastest check that headers are applied correctly., useful for testing SAB on localhost without headers during early development.


Part 13. Capability Detection.

Platform Capability Strategy.
The browser platform is not a monolith, it is a negotiation between what you need, what browsers support today, and what you can enforce at the edge; a principal engineer turns that negotiation into a durable org wide policy.

Intuition.

Think of the Web Platform as a hardware store that stocks different items in different branches. The flagship downtown store (Chrome Canary) carries everything. The suburban branch (Safari 16) is missing a few aisles. The rural outpost (older Firefox) only has the basics. A good architect doesn't design a store that only works downtown, they write a shopping list that says "get the good stuff if it's there, substitute X if not, and skip the feature entirely if neither is available." That shopping list is feature detection. The loading dock policy, what's allowed through the back door, is the security header layer.

What's actually happening.

Feature detection, not browser sniffing. The correct pattern is always (or ), never. UA strings are unreliable, spoofed, and don't tell you whether a specific version has the feature. Probing the object directly tells you the truth, right now, in the tab that's running.

Three tier degradation. Every capability sits on one of three rungs:
Native, the API exists and can be used as is. Zero extra cost.
Polyfill / vendor prefix, a partial implementation exists (an older API, a vendor prefixed form, or a JS shim). You load the polyfill only when needed, not for everyone.
Unavailable, nothing works. You either omit the feature or show a graceful message. You never crash the app.

Origin Trials. Between "experimental" and "stable" the browser ships features behind an Origin Trial, you register your origin at developer.chrome.com/origintrials and get a token you embed as a tag or header. The feature turns on for that origin only, in production, without a flag. It's how you run real world experiments on cutting edge APIs before they're GA.

Security / perf headers as policy. Some advanced APIs are gated behind HTTP headers the server must send, they are not opt in at the JS level. SharedArrayBuffer (and thus multi threaded Atomics) requires both and. Without these, window.crossOriginIsolated is false and the SAB constructor throws. A principal engineer encodes these as CDN defaults, teams opt out with justification, not opt in by remembering.

window.crossOriginIsolated is the single boolean that tells you whether COOP + COEP are both active. Always check it before reaching for SharedArrayBuffer or high resolution timers.

Walkthrough.

The demo has two panels: a capability registry and a policy header table.

Capability registry. Five APIs are probed in order:
View Transitions API. Native in Chrome 111+, absent in Firefox and older Safari. Fallback: instant swap. Polyfill.
Compression Streams. Available natively in Chromium and Firefox. The demo actually compresses a 1 250 byte string via a WritableStream + ReadableStream pipeline and reports the gzip savings, you see a real byte count delta.
File System Access API. Only Chromium based browsers. First fallback. Second fallback: FileReader only (no save back).
Navigation API. Chrome 102+. Fallback: history.pushState, which lacks interception of external links and back/forward navigations.
Scheduler API (postTask). Chrome 94+. Fallback: queueMicrotask for high priority, for background, neither carries priority semantics.

Each card shows the badge (native / polyfill / unavailable) computed live by detect and detectFallback, then a Run button that executes the demo closure and streams log lines into the card's console area. The Compression Streams demo is genuinely async, it pipelines through the Streams API and reports real numbers.

Policy header table. Lists six headers that belong in every org's edge config:
COOP and COEP, the isolation pair that unlocks SharedArrayBuffer.
CSP, blocks XSS by restricting script sources. The key smell is in the value., explicitly denies camera, microphone, and geolocation that this app doesn't use. The principle: claim only what you need., hashed static assets can be cached for a year with no revalidation cost., ensures compressed and uncompressed responses aren't served interchangeably by intermediate caches.

Each row in the table is marked required (green) or recommended (amber), matching real policy tiers used in security programs.

Live isolation check. Below the table, the demo reads window.crossOriginIsolated and from the current page context and displays them in a monospace readout. If the PoC shell doesn't set COOP/COEP headers, you'll see false, which is itself the teaching moment: the header, not the JS, is the gatekeeper.

Tools.
/, the only correct feature detection idiom; UA sniffing is always wrong.
window.crossOriginIsolated, the definitive check for whether COOP + COEP are active; look here before using SharedArrayBuffer or high resolution.
Origin Trials (developer.chrome.com/origintrials), register your origin to test pre GA APIs in production without a browser flag; embed the token in a or response header.
CompressionStream / DecompressionStream, native gzip/deflate in the browser via the Streams API; replaces pako or WASM zlib in modern targets., animated in page transitions; check before calling, polyfill or instant swap otherwise., priority aware async task scheduling; fall back to queueMicrotask + setTimeout.
window.navigation, modern SPA navigation intercept; fall back to history.pushState.
DevTools becomes Application becomes Frames, inspect which COOP/COEP/CSP headers are active and whether the frame is cross origin isolated.
DevTools becomes Network becomes Response Headers, verify that your CDN/edge is actually sending the policy headers you configured.
DevTools becomes Security panel, shows origin isolation status and certificate chain; the fastest way to confirm COOP + COEP are in effect.
/, ship CSP in report only mode first to collect violations before enforcing; use a reporting endpoint (e.g. Sentry) to triage.
Bundler browserslist, source of truth for which browsers you target; drives polyfill injection via / so you only ship shims where actually needed.


Part 14. Webrtc P2p Datachannel.

WebRTC P2P Data Channel.
WebRTC is the only browser API that creates a direct, encrypted, peer to peer channel between two devices, no server relaying the data once the connection is established.

Intuition.

Imagine two people who want to pass notes directly, but they're in separate rooms and don't know each other's home address. So they use a mutual friend (the signaling server) to swap addresses just once, "I'm at table 4, you're at table 12", and from that point on they walk notes directly to each other.

But offices have reception desks that won't let strangers through (NAT and firewalls). A STUN server is like checking a mirror outside to read your own visitor badge (your public IP). If the building has a full lockdown (symmetric NAT), a TURN server acts as a post room that physically carries every note between the two people, a fallback, not the plan.

The WebRTC handshake is the "address swap" ceremony. The data channel is the direct note passing that follows.

What's actually happening.

RTCPeerConnection is the core object. It manages everything: ICE negotiation, DTLS (encryption), SRTP (media transport), and the data channel multiplexed on top.

The offer/answer dance (SDP):
Peer A calls createOffer, this produces an SDP (Session Description Protocol) blob listing A's capabilities: codecs, ICE credentials, DTLS fingerprint.
A calls, which starts ICE candidate gathering.
A sends the offer over the signaling channel (WebSocket, HTTP, carrier pigeon, anything; WebRTC doesn't specify).
B receives it, calls, then createAnswer +.
B sends the answer back; A calls.

Now both peers have a shared SDP. They know what they're connecting as, but not yet where each other is.

ICE (Interactive Connectivity Establishment):
ICE gathers candidates, each a possible network path:
host candidates: local network interfaces (192.168.x.x).
srflx (server reflexive): public IP discovered via a STUN server.
relay: a TURN server relay address, used when all direct paths fail.

Each candidate is sent to the peer via the signaling channel (onicecandidate event). Both sides run STUN connectivity checks in parallel across all candidate pairs. The best working pair wins.

DTLS handshake: Once a working ICE pair is found, DTLS negotiates encryption keys (it's like TLS but for UDP). Data channels ride on top of SCTP over DTLS.

RTCDataChannel: Created by the caller via. The callee receives it through pc.ondatachannel. After the channel fires onopen, works like a bidirectional socket, text or binary, ordered or unordered (you pick), with optional reliability config. Unlike WebSockets, the message never touches your server.

TURN fallback: Corporate firewalls and symmetric NATs block peer to peer UDP. A TURN server  relays every packet. This costs bandwidth but guarantees connectivity. You configure TURN in iceServers alongside STUN; WebRTC's ICE engine tries direct paths first and only uses the relay if nothing else works.

Walkthrough.

The PoC simulates two RTCPeerConnection objects in a single browser tab. A tiny in page signaling bus replaces the WebSocket server, it just calls the right handler with the right message, no network involved, so you can see the full handshake without any server setup.

ICE server config panel. The top panel shows the iceServers array you'd pass to RTCPeerConnection in production, one STUN server and one TURN server with credentials. In the loopback demo the peers find each other via host candidates instantly, but the API shape is real.

Click "Connect peers". The code executes the full offer/answer cycle:
Peer A calls, then createOffer + setLocalDescription.
The offer SDP is handed to the bus, which calls B's handler synchronously.
B calls setRemoteDescription, createAnswer, setLocalDescription, and sends the answer back.
A calls.
Both peers' onicecandidate fires as host candidates are gathered; each candidate is forwarded through the bus and added via addIceCandidate.
ICE checks complete, DTLS handshakes, data channel opens, both stateBadge elements turn green.

Signaling log. Every SDP and ICE candidate exchange is logged with a timestamp so you can read the handshake sequence in real time.

ICE candidate log. Below each peer's status badge you see each gathered candidate line, type, IP, port, as they arrive.

Sending messages. Once connected, type in either panel and hit Send or Enter. The message goes over, zero server involvement. It appears as an incoming message in the other panel via onmessage.

Reset. Closes both channels and both peer connections cleanly, resets all state, and re enables the Connect button.

Teardown. mount returns a cleanup that closes everything and clears the DOM, so navigating away doesn't leave dangling connections or listeners.

Tools.
RTCPeerConnection, the master object; manages ICE, DTLS, media, and data channels. Pass an iceServers config here. Use to inspect its internal state machine.
createOffer / createAnswer / setLocalDescription / setRemoteDescription, the four calls that execute the SDP negotiation; always called in that exact sequence.
onicecandidate, fires once per gathered candidate; forward each one to the remote peer via your signaling channel; null candidate signals gathering complete., feeds a remote candidate into the local ICE engine so it can run connectivity checks against it., called by the initiator before createOffer; the remote gets it via ondatachannel. Options include ordered, maxRetransmits, maxPacketLifeTime., send text or ArrayBuffer/Blob directly to the peer; works after onopen fires.
STUN server, tells a peer its public IP/port behind NAT. Google's is commonly used in dev; use your own in production.
TURN server, relays traffic when all direct paths fail; requires credentials (username/credential in iceServers). Budget bandwidth: every byte goes through it., Chrome's built in WebRTC debugger; shows ICE candidate pairs, DTLS state, data channel stats, and packet graphs. The single most useful tool for diagnosing connection failures.
getStats on RTCPeerConnection, programmatic access to the same stats: round trip time, bytes sent/received, ICE candidate pair used. Use for RUM and health dashboards.
DevTools becomes Network tab, watch WebSocket frames if your signaling channel uses WebSockets; inspect every offer/answer/candidate message.
Wireshark (with DTLS keys exported), decrypt and inspect the actual SRTP/SCTP payload on the wire; the gold standard for debugging encryption handshake failures.
adapter.js (webrtc adapter), thin shim normalising vendor prefixes and API differences across browsers; a production must have.


Part 15. Debug.

Web Platform APIs: Debugging at Staff Level.
This layer fails in ways that don't look like your code. The bug lives off the main thread, in a cache tier you can't see, on a socket that silently died, or in a lifecycle event that fired while the tab was hidden. Debugging here is less about reading a stack trace and more about making an invisible subsystem confess, and knowing the handful of failure shapes this platform produces over and over, so you recognize them on sight.

The unifying fact of this domain (see the overview) is that the browser is an OS: threads, a database, a network proxy, a cache, peer connections, a page lifecycle. Every one of those subsystems runs outside the linear script you wrote, which is why the disciplines from systematic debugging still apply but the symptoms are domain specific. This guide catalogs those symptoms.

How this layer fails.

The characteristic failure modes of browser native APIs, specifically:
Stale serve from a Service Worker. The deploy went out, the server has the new bytes, and users still see the old app, because a Service Worker is serving cache first from a cache version nobody bumped. The most common serious bug in this domain. It's worse than a normal cache bug because the SW persists across sessions and updates only on its own lifecycle schedule.
Missed teardown becomes leak. A forgotten clearInterval, removeEventListener, or. The symptom is not a crash but a slow degradation: memory climbs, ghost timers keep firing, detached DOM piles up, "the app gets sluggish after a while."
Main thread blocking. A synchronous loop, a sieve, a big sum, a JSON parse of a huge payload, freezes rendering, input, everything. The UI "hangs." L03 and L08 exist to teach the fix (offload to a Worker), but the diagnosis is a distinct skill: recognizing that a freeze is a blocked thread, not a slow network.
Silent socket death. A WebSocket connection drops and, because the raw WebSocket never reconnects on its own, the feed just stops. No error, no exception, the last message is simply the last message forever. SSE would have auto reconnected; WebSocket won't unless you wrote the retry.
Lifecycle driven data loss. The tab was hidden, frozen for BFCache, or discarded, and unsaved state vanished because the flush was on beforeunload (which is BFCache hostile) instead of pagehide. Or a WebSocket/BroadcastChannel wasn't re established on pageshow after a BFCache restore, so a restored page looks alive but is deaf.
Storage races and quota. Two tabs write the same IndexedDB store; a transaction is left open and blocks the next onupgradeneeded; or the origin hits its storage quota and writes start rejecting. These surface as intermittent, environment dependent failures.
Header gated capability throwing. SharedArrayBuffer is undefined or its constructor throws not because of your JS but because COOP/COEP got dropped somewhere in the edge/CDN chain and crossOriginIsolated flipped to false. The code didn't change; the environment did.
Cross origin / signaling failures in WebRTC. ICE gathers no usable candidate (STUN unreachable) or gathers one that can't traverse the NAT (needs TURN), or the signaling channel dropped a message so one peer never got the answer. The connection just never opens.

The triage sequence.

The first fifteen minutes have an order, and the order is chosen to eliminate the widest, cheapest hypotheses first.
Reproduce in a clean profile / incognito first. This is move zero and it's diagnostic, not hygienic. Your dev profile has a warm Service Worker, warm caches, and existing storage. A bug that reproduces clean is a code bug; a bug that only reproduces in your warm profile is a stale state bug (old SW, old cache, leftover IndexedDB). You've just bisected the entire problem space in one step.
Ask "is this off the main thread?" If the UI is frozen (unresponsive to input, spinner stopped), you have main thread blocking, go straight to Performance and find the Long Task. If the UI is responsive but wrong, it's logic or state, not blocking, and you proceed. This fork matters because the two halves have completely different tools.
Check who's controlling the page. Open Application becomes Service Workers. Is a SW active? Which version? This is third because a controlling SW sits underneath everything else, network, caching, offline, and can invalidate any hypothesis you form downstream. Toggle Bypass for network: if the bug disappears, the SW is your suspect and you can stop looking elsewhere.
Read the network ledger. Open Network and look at the Size column annotations (ServiceWorker / / real bytes). This tells you whether responses came from where you think. For a realtime bug, open the socket's Messages tab and confirm frames are still flowing.
Only now read your own code. By this point you know: clean vs. warm, blocked vs. logic, SW involved vs. not, network real vs. cached. That's four bisections before you've read a line of application logic, which is the whole point.

Localizing the fault.

Bisection strategies specific to this domain, how you cut the search space in half:
The Service Worker bypass cut. Bypass for network is the cleanest bisection in the whole domain: it splits "bug is in my SW/caching layer" from "bug is underneath it" in one toggle, without unregistering and destroying your repro state. Always the first cut for any staleness or offline symptom.
The Worker offload cut. Suspect main thread blocking? Comment the heavy call out (or stub it) and see if the freeze goes. If the UI un freezes, you've localized to that computation and the fix is a Worker; if it still freezes, the block is elsewhere. Conversely, moving work into a Worker and watching the main thread track go quiet in Performance confirms the offload took.
The two tab cut for storage/broadcast bugs. Many storage and lifecycle bugs are actually inter tab bugs. Open a second tab and watch whether the symptom depends on tab count, focus, or ordering. A bug that only appears with two tabs open is a BroadcastChannel or IndexedDB contention bug, not a single page logic bug, that halves your search immediately.
The candidate type cut for WebRTC. In, the candidate list bisects the failure: no srflx candidate means STUN never answered (network/config), so the problem is upstream of ICE entirely; srflx present but no selected pair means the paths don't traverse the NAT and you need relay/TURN. Two very different fixes, separated by reading one list.
The header cut for isolation gated APIs. If SharedArrayBuffer misbehaves, log crossOriginIsolated and at boot. false/undefined means the fault is in the header/edge layer, not your allocation or Atomics code, you've moved the whole investigation from JavaScript to CDN config in one line.
The lifecycle event cut. If state loss is intermittent, instrument visibilitychange, pagehide (log event.persisted), and pageshow (log event.persisted). The presence or absence of a pageshow tells you whether BFCache is involved, which splits "my save logic is wrong" from "my save fired at a BFCache hostile moment."

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each.

1. The zombie Service Worker (stale serve that survives redeploys). A new SW deploys but the old one keeps controlling open tabs because the new one is stuck in waiting, the lifecycle deliberately won't hand over until all controlled tabs close, unless you called skipWaiting +. Users on long lived tabs see old code for days. How you corner it: Application becomes Service Workers shows the waiting worker plainly, with its version. Confirm the stale bytes in Cache Storage. The trap is "fixing" it with a hard refresh (which fixes your tab and hides the fleet wide problem). The real corner is understanding whether your update strategy is intentional (safe, gradual handover) or accidental (nobody bumped the cache name), and instrumenting the lifecycle so you can see the handover rather than guess. skipWaiting is a real fix but a dangerous one if the new SW expects a different cache format than the old left behind.

2. The heisenbug that only leaks in production. Memory climbs in the wild but not in your quick local test, because the leak is one missed teardown that only bites after many mount/unmount cycles, exactly what a real user session does and your ten second test doesn't. How you corner it: the three snapshot Memory technique, but the key insight is reproducing the cycle count, you have to mount and tear down many times to make the staircase visible. Filter for Detached DOM nodes and for the specific constructor (IntersectionObserver, Worker, RTCPeerConnection) you suspect. The retained count versus the count you believe is alive is the whole bug.

3. The socket that died an hour ago. A WebSocket dropped during a network blip; raw WebSocket never retries, so the feed silently froze with no error thrown. It "works" all through your testing because you never leave it idle long enough to hit a drop. How you corner it: Network becomes the socket's Messages tab shows frames simply stopping, and the connection state shows closed. The corner is recognizing this is a design gap, not a bug in the last message handler, the reconnection layer WebSocket doesn't provide (and SSE does, via ) was never built. You fix it by adding backoff based reconnection and a heartbeat/liveness check, not by staring at the message parser.

4. The BFCache ghost. A user navigates away and back; the page restores instantly from BFCache looking perfectly alive, but its WebSocket and BroadcastChannel were torn down when it froze and never re opened, so it renders fine and receives nothing. Or unsaved input vanished because the flush was on beforeunload, which BFCache eligible pages may never fire (and whose mere presence can disqualify the page from BFCache). How you corner it: instrument pageshow and check event.persisted. A restore that isn't followed by your reconnection code is the bug. The fix is moving the final flush to pagehide and re establishing all connections on a persisted pageshow, this is a lifecycle contract bug, invisible to any tool that only looks at a single fresh load (including Lighthouse).

5. The clock/isolation trap around SharedArrayBuffer. SharedArrayBuffer is undefined in production but fine locally, because your local dev server sends COOP/COEP and the production edge doesn't (or a third party embed broke isolation). Because the running example ties SAB to high resolution timing and Spectre mitigations, the failure looks like a JS bug but is a header bug. How you corner it: log crossOriginIsolated at boot in both environments and compare. false in prod localizes it to the edge/header layer instantly. The trap is debugging your Atomics code when the constructor never even ran, the environment, not the algorithm, changed.

False trails.

Symptoms that reliably point people at the wrong cause:
"The API is broken" becomes it's actually cached. A fix that "doesn't take" after deploy sends people rewriting correct code. The real cause is a Service Worker serving the old version. Always suspect the cache/SW before your logic when a known good change appears to have no effect. The tell: it works in incognito.
"The network is slow" becomes the main thread is blocked. A frozen UI feels like a slow request, so people optimize fetches and add spinners. But if input is dead and animation stopped, nothing is waiting on the network, a synchronous loop is holding the thread. The tell: the spinner itself stops spinning (a real network wait leaves animations running).
"IndexedDB is unreliable" becomes a transaction was left open. IndexedDB has a reputation for flakiness that is almost always a misused transaction: it auto commits when its requests settle, so holding a reference and doing async work mid transaction lets it close underneath you, and a still open transaction blocks the next onupgradeneeded (a version change bug that looks random). The API is verbose but deterministic; the flakiness is transaction lifecycle misuse.
"WebRTC doesn't work on this network" becomes you never gathered a relay candidate. Blaming "corporate firewalls" is half right and unactionable. shows whether you even have a TURN/relay candidate to fall back to. Symmetric NAT blocking direct paths is expected; the fix is TURN, and the bug is usually that TURN wasn't configured, not that the network is uniquely hostile.
"BroadcastChannel dropped my message" becomes you're listening on your own send. postMessage delivers to every other subscriber, never the sender. People expect to hear their own broadcast, don't, and conclude the channel is lossy. It's by design.
"UA sniffing says the browser supports it" becomes it doesn't. Feature presence inferred from the user agent string is a false trail by construction (L09). The browser reporting "Chrome" tells you nothing about whether this version has the API. The only truth is.

When to stop debugging.

A staff engineer knows that root cause and stabilization are different jobs, and that during a live stale serve or a broken deploy you stabilize first:
Rollback beats root cause when users are stuck on broken cached code. If a bad Service Worker is serving broken bytes to the fleet, the priority is shipping a corrected SW (or a kill switch SW that unregisters itself and clears caches) so users recover, then you investigate why the cache version wasn't bumped. Debugging a stale serve while users are locked out of the fix is the wrong order.
Mitigate the transport, then find the drop. If a realtime feed is dead in production, ship the reconnection/heartbeat mitigation to get feeds flowing before you chase the exact network condition that caused the original drop. Users need the feed back more than you need the root cause today.
Preserve evidence while you stabilize. Before you unregister a wedged SW or clear storage to unstick a user, capture the state: screenshot the Application becomes Service Workers panel (version, status), export the Cache Storage contents you care about, save the dump, take a heap snapshot. The instant you clear state to recover, the evidence is gone, and a stale state bug you "fixed" by clearing storage will recur, because you never learned why the state got bad. The discipline is: capture, then clear.
Know when it's the environment, not the code. If crossOriginIsolated is false in prod, if TURN isn't configured, if a header got dropped at the edge, these are config/ops fixes, and continuing to debug JavaScript is wasted effort. The tell is always the same: it works locally and fails in prod with no code difference. Stop reading code; go read headers and infra.

See also.
tools.md, the instrument panel these debugging moves rely on
high level lesson.md, the concepts overview and 10 part arc (this domain's index; there is no separate concepts.md)
Lesson L04, Service Worker Shell, L06, Page Lifecycle + BroadcastChannel, L10, WebRTC P2P Data Channel, the lessons behind the hardest bugs above
Sibling guides: web workers, websockets, webrtc, browser rendering pipeline, web performance


Part 16. Tools.

Web Platform APIs: Tools.
The instrument panel for browser native APIs. Almost every one of these primitives, Service Workers, IndexedDB, WebSockets, SharedArrayBuffer, WebRTC, is invisible from the outside: it lives off the main thread, in a separate storage layer, or on a socket you can't see with a console.log. Your leverage as a staff engineer is knowing which panel makes each invisible thing visible, and instrumenting it before the incident, not during.

The recurring theme of this domain (see the overview) is that the browser is already an OS: threads, a database, a network proxy, a cache tier, peer connections. Debugging an OS with console.log alone is malpractice. The browser ships a genuinely good set of instruments, most of them in DevTools, a few as internal pages, one or two as APIs you call from your own code. This guide is about using them the way someone who has been burned uses them, not the way the tutorial shows them.

The toolbox at a glance.

Core tools, deeply.

DevTools becomes Application.

What it is. The single most important panel in this domain and the one tutorials undersell. It is the window into every stateful browser subsystem: Local/Session Storage, IndexedDB, Cache Storage, Cookies, the Service Worker registration, the Web App Manifest, and Background Services.

How a staff engineer actually uses it. You don't open Application to "look at localStorage." You open it to answer a control flow question: which Service Worker is controlling this exact page, and is it the one I think I deployed? The Service Workers sub panel shows you the registration's status (installing / waiting / active / redundant), the script URL with its exact byte source, and the "Update on reload" and "Bypass for network" toggles. On the storage side you treat IndexedDB and Cache Storage as first class databases, you expand object stores and read the actual records, and you read Cache Storage as the map it really is, confirming that holds what install was supposed to precache. When your app's source of truth lives "on the fridge" (as L01 puts it), this is how you read the fridge without trusting your own code.

One power move. Toggle "Bypass for network" in the Service Workers sub panel. It leaves the SW registered and running but makes the page fetch straight from the network, ignoring the SW's fetch handler entirely. This instantly answers the single most common Service Worker question, "is the bug in my SW, or underneath it?", without unregistering anything and losing your state. If the bug vanishes with bypass on, your caching logic is the culprit; if it persists, look past the SW.

Its blind spot. Application shows you state, not timing. It cannot tell you the order in which install/activate/fetch fired, whether a race happened between two tabs claiming control, or that a cache.put landed 200ms after the response the user already saw. For sequence you need the Console logs you planted or the Background Services recorder, the panel is a snapshot, not a trace.

DevTools becomes Network.

What it is. The ledger of everything that crossed the tab's boundary, every fetch, every WebSocket, every SSE stream, every long poll cycle, every SW served response.

How a staff engineer actually uses it. The naive read is "did the request 200?" The real read is the Size column showing or / instead of a byte count, that is the platform telling you the response never touched the network, which is either exactly what you wanted (cache hit) or exactly your bug (stale serve). For the realtime transports in L05, you click the WebSocket request and read the Messages tab to watch frames flow in both directions, and you watch an SSE stream as a single long lived GET that never "finishes" while events tick in. You use the initiator column to prove what fired a request when you suspect a rogue retry loop, and you throttle to "Offline" to force the outbox path in an offline first app rather than physically pulling your ethernet.

One power move. Filter the request list to (or sort by the Size column and scan for the ServiceWorker/cache annotations) to see, at a glance, exactly which resources are being served locally versus fetched. A caching regression usually shows up here as one resource that should say but shows a real byte count, the SW quietly stopped matching that route.

Its blind spot. Network shows you the request/response envelope, not the decision that produced it. It cannot tell you why your Service Worker chose network first over cache first for a given URL, or why respondWith resolved to the value it did. That logic lives inside your fetch handler; Network only shows the outcome. It also cannot see WebRTC data channel traffic at all, that never appears here (see ).

DevTools becomes Performance.

What it is. A sampling profiler and timeline of the main thread (and worker threads), showing exactly where frame budget went.

How a staff engineer actually uses it. This is the tool that turns L03 and L08's central claim, a long synchronous loop freezes everything, from a lecture into a picture. You record, reproduce the jank, and look for the fat red flagged Long Task bars on the main thread. If your prime sieve or your 10 million integer sum is running on the main thread, it shows up as one unbroken block during which no frame painted. Move the same work to a Worker and the main thread track goes quiet while a worker track lights up, visible, undeniable proof the offload worked. You also read the Frames track to see rAF cadence and confirm the browser auto paused rAF on a hidden tab (L06).

One power move. Record, then use the bottom up / call tree view to find the self time hotspot rather than the total time top of the stack. The function with the most total time is usually just a parent; the function with the most self time is the one actually burning the thread, that's your Worker candidate.

Its blind spot. The profiler perturbs what it measures, recording adds overhead, so absolute numbers drift, and micro optimizing against profiler numbers is a trap. It's superb for relative comparisons ("before vs after moving to a Worker") and for spotting structural blocking, poor for "is this function 3% or 5% of runtime."

DevTools becomes Memory.

What it is. The heap snapshot and allocation timeline tool, the only instrument that can prove a leak rather than suspect one.

How a staff engineer actually uses it. Every part of this domain has a matching teardown obligation: clearInterval, removeEventListener, URL.revokeObjectURL. The classic bug is forgetting one, and the classic symptom is a page that gets heavier every navigation. The staff move is the three snapshot technique: snapshot, perform the mount becomes teardown cycle several times, snapshot again, and compare, a healthy teardown returns to baseline, a leak climbs a staircase. You then filter the comparison for Detached DOM nodes (elements removed from the tree but still referenced by a live listener or observer), that's the fingerprint of a missed disconnect or removeEventListener.

One power move. Filter a heap snapshot by the constructor name of the thing you suspect, IntersectionObserver, Worker, BroadcastChannel, RTCPeerConnection, and check the retained count against how many you think are alive. Finding eight RTCPeerConnections when the UI shows one call is the whole bug, found in ten seconds.

Its blind spot. It tells you what is retained and how much, but the retainer chain can be cryptic, and it says nothing about why your code held the reference, that's a reading the source exercise. It also can't see memory inside a SharedArrayBuffer as leaked (it's shared and deliberately long lived), so SAB sizing bugs won't show up as leaks here.

DevTools becomes Sources (worker & SW debugging).

What it is. A full breakpoint debugger that, crucially, attaches to off main thread contexts: Web Workers and Service Workers, each appearing as its own thread/context with its own scope and call stack.

How a staff engineer actually uses it. The reason people postMessage log their way through Worker bugs is that they don't realize the debugger reaches inside. It does. You select the worker context from the threads list, set a breakpoint in the worker script, and step through the exact same way you would on the main thread, inspecting the structured cloned message that arrived, watching an IndexedDB transaction settle, or pausing inside a Service Worker's fetch handler to see which branch of the cache first/network first tree it took this time. For a Service Worker specifically, this is the only way to actually watch event.respondWith decide.

One power move. Set a breakpoint inside the SW fetch handler and inspect event.request.url and the result of caches.match live, you see the cache decision as it happens rather than reconstructing it from a stale Network row. Pair it with "Update on reload" so each refresh runs your latest SW source under the breakpoint.

Its blind spot. Pausing a Service Worker changes its lifecycle timing, a SW held at a breakpoint can be considered unresponsive and the browser's lifecycle timers keep running underneath you, so activate/claim races you're chasing may not reproduce faithfully while paused. Breakpoints are great for logic bugs, treacherous for timing bugs.

The internals pages.

What they are. Browser internal diagnostic pages that expose subsystem state DevTools doesn't surface. The two that matter here are the Service Worker inspector (reachable via becomes Service Workers, and ) and.

How a staff engineer actually uses them. For WebRTC (L10), is not optional, it is the only place the ICE negotiation is fully visible. You open it before you click "connect," because it records the entire session: every gathered candidate with its type (host / srflx / relay), every state transition, the selected candidate pair, and live stats graphs for the data channel. When a call won't connect, this page tells you instantly whether you never gathered a srflx candidate (STUN unreachable) or gathered one but the pair check failed (firewall), a distinction you cannot make from application logs. For Service Workers, the internals page lets you hard unregister a registration that's wedged in a bad state when the Application panel's own controls aren't enough.

One power move. Open in a second tab first, then start your WebRTC flow, it only captures sessions that begin while it's open. Half of all "WebRTC won't connect" tickets are solved by reading the candidate list it recorded and noticing there's no srflx line at all.

Its blind spot. These pages are read mostly diagnostic dumps, browser specific, and unstyled, they show you the browser's internal truth but give you no way to correlate it with your application's intent. And they're Chromium specific; Firefox's equivalents  exist but present differently, so a cross browser bug needs both.

Lighthouse & the Manifest view.

What it is. An auditing tool (in DevTools and standalone) that checks a page against the platform's own rules for installability, offline capability, and performance. See the sibling web performance guide for the performance side.

How a staff engineer actually uses it. For the offline first PWA work in L07, Lighthouse is your regression gate: it mechanically verifies the things humans forget, that a Service Worker is registered and controls the start URL, that the manifest has the required fields, that the app responds with a 200 when offline. You don't chase the score; you read the specific failed audits, because each maps to a concrete platform requirement you violated.

One power move. Run the PWA/installability audit against a fresh profile or incognito window, because your dev profile already has the SW and caches warm, the audit passing "for you" while failing for a first time visitor is exactly the bug Lighthouse's clean slate run catches.

Its blind spot. Lighthouse is a checklist, not a debugger. It tells you that offline is broken, never why, for the why you go back to Application and Network. And it audits one page load in one environment; it can't see intermittent races or multi tab interactions.

Choosing under pressure.
"It's serving stale/old content." Application becomes Service Workers first (which SW is active, what version), then toggle Bypass for network to bisect above/below the SW, then Cache Storage to read what's actually cached. Network's Size column confirms whether the stale bytes came from cache or the SW.
"The UI froze / it's janky." Performance first, record and look for a Long Task blocking the main thread. The fix is almost always "move that work to a Worker" (L03/L08); the profiler both diagnoses it and proves the fix.
"The realtime feed stopped updating." Network first, open the WebSocket's Messages tab or the SSE stream and confirm whether frames/events are still arriving. If the socket is dead, you're in reconnection logic (which WebSocket never does for you); if frames arrive but the UI is stale, you're in your own handler.
"The WebRTC call won't connect." first, opened before you dial. Read the candidate list: no srflx becomes STUN/network problem; srflx present but no selected pair becomes firewall/NAT, you need TURN. Application logs will never tell you this.
"Memory grows every time I navigate." Memory panel, three snapshot technique, filter for Detached nodes and for the constructor of whatever you suspect you forgot to tear down.

Setup that pays rent.

The staff move is that the incident is not the time to add logging. Instrument these before you need them:
Log the Service Worker lifecycle explicitly. Add a one line console.log (or a postMessage to the page) in install, activate, and on each cache decision, including the cache name and version. During an incident you'll be desperate to know which SW version is live and what it decided; a snapshot panel can't reconstruct a sequence you never recorded.
Version your caches in a single constant, and log it on activate. Because Cache Storage is versioned only by the name you choose, a that's logged on activation turns "why is it stale" from a mystery into a glance.
Wire a teardown registry now. Keep every cancellable thing, intervals, listeners, observers, workers, channels, peer connections, in one place with one teardown that undoes all of them, so the Memory panel's three snapshot test returns to baseline by construction rather than by luck.
Set the COOP/COEP headers before you need SharedArrayBuffer, and log crossOriginIsolated on boot. The header, not your JS, is the gatekeeper (L08/L09). A boot time log of window.crossOriginIsolated and means the day the constructor throws, you already know whether the environment lost its isolation rather than debugging your allocation code.
Keep in your muscle memory, not your bookmarks. It only captures sessions that start while it's open, so the habit, open it first, is the instrumentation. There is no after the fact capture.
Feature detect at the boundary and record the verdict. Following L09, probe where you decide native vs. polyfill vs. unavailable, and log which rung each capability landed on. When a user on some browser reports a missing feature, the recorded verdict tells you instantly whether detection ran and what it decided, no UA sniffing guesswork.

See also.
debug.md, the staff level debugging playbook for this domain
high level lesson.md, the concepts overview and 10 part arc these tools serve
Lesson L03, Web Workers + IndexedDB and L04, Service Worker Shell, the off main thread contexts most of these tools exist to make visible
Sibling guides: web workers, websockets, webrtc, web performance


Part 17. Dictionary.

Web Platform APIs, Dictionary.

Every term used across the ten rung ladder, defined in plain English, look something up here when a lesson uses it and you want the precise meaning without hunting through prose. Grouped by the rung it belongs to; alphabetical within each group.

DOM, events & storage, L01.
bubble: The phase of DOM event flow after the target phase, where the event travels back up from the target element through its ancestors to the root. Event delegation relies on bubbling, a click on a child bubbles up to a listener on the parent container.
capture: The first phase of DOM event flow, where the event travels down from the root to the target element before the target phase fires. Most listeners don't opt into capture; the default addEventListener behavior listens on the bubble phase.
DOM: The Document Object Model, a live object tree representing the page. Calling document.createElement makes nodes and append/replaceChildren attaches them, which is what actually triggers the browser to render.
event delegation: Attaching one listener to a parent container instead of one listener per child, then using inside the handler to find which child was actually interacted with. Because events bubble, one listener handles arbitrarily many children, including ones added after the listener was attached.
fetch: The browser API for making HTTP requests. It returns a Promise that resolves to a Response immediately; the body  is awaited separately because it streams in.
localStorage: A synchronous, string only key/value store scoped to the origin that persists across sessions, closing the tab and coming back tomorrow, the data is still there. Structured data has to be JSON.stringify'd going in and JSON.parse'd coming out.
Promise: The object fetch (and other async APIs) return immediately, representing a value that will arrive later. You await it (or chain ) to get the eventual result instead of blocking at the call site.
sessionStorage: The same synchronous, string only, origin scoped API as localStorage, except it clears when the tab closes rather than persisting across sessions.
target: The phase of DOM event flow where the event fires on the element it actually happened on, sitting between the capture and bubble phases.

Observers & cancellation, L02.
AbortController: The universal cancellation handle. You create one before starting cancellable async work, hand its to fetch or any signal aware API, and call to cancel everything holding that signal in one shot.
AbortError: The DOMException  that a fetch promise rejects with when its AbortSignal fires. Catch blocks check to distinguish a deliberate cancellation from a real network failure.
AbortSignal: The read only object exposed as controller.signal. You pass it to fetch, addEventListener, or your own async code; when the paired controller calls, the signal transitions to and fires an event to every consumer holding it.
disconnect: The method every observer type (IntersectionObserver, ResizeObserver, MutationObserver) exposes to stop watching. A live observer holds a reference to the observed element and prevents garbage collection, so calling disconnect on teardown is mandatory, not optional.
IntersectionObserver: Watches whether an element intersects the viewport (or a scroll container) and calls back with isIntersecting and intersectionRatio, instead of you polling scroll events and measuring getBoundingClientRect yourself. The classic use is attaching it to a sentinel element to trigger infinite scroll loads.
MutationObserver: Watches a DOM subtree for child additions/removals, attribute changes, or text changes, configured via. Each callback delivers MutationRecords with addedNodes/removedNodes, useful for reacting to DOM changes you don't control directly.
ResizeObserver: Fires whenever an observed element's content box changes size, for any reason, CSS, flex/grid reflow, or JS driven resize, unlike window.resize, which only fires on viewport changes and misses all of those.
sentinel element: A zero height placeholder element (typically at the bottom of a list) that an IntersectionObserver watches. When the sentinel enters the viewport, the callback fires and triggers the next page load; no scroll math required.

Workers & IndexedDB, L03.
blob URL: A URL created with that lets you inline a Worker's source code as a Blob instead of loading it from a separate file. Always pair it with on teardown to free the memory.
IDBTransaction: The wrapper every IndexedDB read or write happens inside, opened via with mode or. It either fully commits or fully aborts, there's no half written state, and commits automatically once all its requests have settled.
IndexedDB: An asynchronous, transactional, origin scoped object database built into the browser, holding megabytes of structured data without blocking the main thread. It's the right tool once you outgrow localStorage's synchronous, string only, 5MB limits.
onupgradeneeded: The callback that fires during when the database's schema needs creating or altering, it's the only place you're allowed to create or modify object stores.
origin storage quota: The shared disk space budget an origin gets from the browser, split between IndexedDB, Cache Storage, and other origin scoped storage. DevTools becomes Application becomes Storage shows how much of it is used.
postMessage: The only channel between a main thread and a Web Worker (or between tabs via BroadcastChannel). Data passed to it is deep copied via structured clone, not shared by reference.
structured clone: The deep copy algorithm the browser uses to move data across a postMessage boundary, it serializes anything JSON serializable plus typed arrays, Blobs, and similar, so the sender and receiver never share the same object in memory.
terminate: The method that forcibly stops a Worker. Call it during cleanup so navigating away doesn't leave an orphaned thread running.
Web Worker: A JavaScript execution context that runs in a separate OS thread from the page, with no shared memory and no DOM access. It communicates with the main thread only via postMessage, which is what keeps the UI thread free to keep painting while expensive work runs elsewhere.

Service Worker & caching, L04.
activate event: Fires on a Service Worker once it's ready to take control, the place to prune old cache versions  and, if you want it to control already open tabs without a reload, call.
app shell: The minimum set of HTML/CSS/JS a Service Worker precaches during the install event so the app can render something even before the network responds.
Cache Storage: A separate, asynchronous API from localStorage, keyed by, that stores pairs. Versioning is manual, you bump the cache name, populate it fresh in install, and delete old names in activate.
cache first: A fetch handling strategy that checks the cache first and only goes to the network on a miss. Best for immutable, content hashed assets like CSS and JS bundles.
clients.claim: Called during activate to make the Service Worker take control of already open tabs immediately, instead of waiting for them to be reloaded.
fetch event: Fires on the Service Worker for every request the page makes. Calling inside it makes whatever the promise resolves to become the response; skip the call and the request just goes to the network normally.
install event: The first Service Worker lifecycle event, and your one chance to precache the app shell via. If any resource fails to cache, the entire install fails and the worker is discarded, deliberately, since a broken install is safer than a broken offline experience.
network first: A fetch handling strategy that tries the network first and falls back to the cache on failure, good for API responses where freshness matters but an offline fallback is acceptable.
respondWith: The method called inside a Service Worker's fetch handler  that supplies the Response the page actually receives, letting the worker substitute a cached response for a network one transparently.
Service Worker: A JavaScript file the browser installs as a persistent, off main thread network proxy sitting between the page and the internet. It intercepts every fetch the page makes and survives page closes, which is what makes offline support and background sync possible.
skipWaiting: Forces a waiting Service Worker to activate immediately, bypassing the safety gate that normally waits for all open tabs to close. Convenient in development, risky in production if the new worker expects a different cache format than tabs still running the old one.
waitUntil: The method  that extends a Service Worker lifecycle event's lifetime until the given promise settles, used in install to make sure precaching finishes before the install is considered done.
Workbox: Google's production library that wraps the raw Service Worker APIs into declarative strategy objects (CacheFirst, NetworkFirst, StaleWhileRevalidate), precache manifests, and expiration plugins, the thing to reach for once the hand rolled patterns make sense.

Realtime transports, L05.
101 Switching Protocols: The HTTP status the server responds with to accept a WebSocket Upgrade request, at which point the underlying TCP connection is repurposed into a message framed channel instead of a normal HTTP response.
EventSource: The browser's built in Server Sent Events client. It handles opening the connection, parsing incoming messages, and, crucially, automatic reconnection using.
full duplex: A channel where both sides can send at any time independently, which is what a WebSocket becomes after its handshake, as opposed to SSE, which is one way (server becomes browser) only.
Last Event ID: A header the browser automatically sends back to the server when an EventSource reconnects, echoing the field the server stamped on the last event it successfully delivered, letting the server resume the stream without a gap.
long poll: A realtime pattern where the browser fires a normal HTTP request and the server deliberately doesn't respond until it has something to say (or a timeout hits), then the browser immediately fires another request. It looks like streaming from the outside but is really a treadmill of complete HTTP cycles, works through every proxy and firewall, at the cost of a full request per message.
Server Sent Events: A one way, server to browser push mechanism built on a single long lived HTTP GET with, consumed via the EventSource API.
text/event stream: The MIME type an SSE server responds with, keeping the response body open and writing newline delimited messages over it indefinitely.
Upgrade handshake: The initial HTTP request carrying an header that kicks off a WebSocket connection. The server's response accepts it and repurposes the TCP connection.
WebSocket: A full duplex, message framed protocol that starts as an HTTP Upgrade handshake and then leaves both sides free to send at any time with only a 2, 10 byte header per frame, no HTTP overhead per message. Reconnection is manual; the raw WebSocket object does not retry on its own.

Page lifecycle & cross tab, L06.
beforeunload: An event that fires before the page unloads, but adding a listener for it disqualifies the page from BFCache in many browsers, pagehide is the safer, BFCache compatible alternative for flushing unsaved state.
BFCache: The back/forward cache, a browser optimization where a page being navigated away from is frozen in memory rather than destroyed, so navigating back restores it instantly with the DOM exactly as the user left it.
BroadcastChannel: A named message bus scoped to the origin. Any tab, worker, or iframe on the same origin that opens a channel with the same name receives structured cloned messages posted by any other participant, same origin cross tab communication with no server involved. Always it on teardown.
DataTransfer.files: The FileList available on a drop event's dataTransfer property, giving you the files a user dragged onto the page. Requires calling on dragover first, or the browser navigates to the file instead of letting you handle the drop.
event.persisted: A boolean on pagehide and pageshow events. On pagehide, true means BFCache is taking the page rather than destroying it; on pageshow, true means the page is being restored from BFCache rather than freshly loaded.
FileReader: The API that reads a File object's contents client side, readAsText, readAsArrayBuffer, or readAsDataURL, with the result landing in reader.result once reader.onload fires. No network round trip involved.
IdleDeadline: The object passed to a requestIdleCallback callback, exposing so the callback can loop while there's spare time left and re schedule itself once the budget runs out.
Page Lifecycle API: The W3C spec codifying the states a page moves through, Active becomes Hidden becomes Frozen becomes Discarded, with a BFCache path back from Frozen to Resumed, via the visibilitychange, pagehide, and pageshow events.
pagehide: Fires just before the page is unloaded or before it's frozen for BFCache, the last reliable point to flush unsaved state to storage, since a BFCache frozen page can be silently discarded from that moment on.
pageshow: Fires on initial page load  and on BFCache restore. On a BFCache restore, this is where you reinitialize live connections like WebSockets and BroadcastChannels, since the DOM survived but those did not.
requestAnimationFrame: Schedules a callback to run right before the browser's next paint, synchronized with the display refresh ( 16ms at 60Hz). Correct for animation and canvas drawing; auto pauses on hidden tabs with no code required.
requestIdleCallback: Schedules a callback to run when the browser has spare capacity at the end of a frame, handing it an IdleDeadline to budget against. Good for low priority work like analytics or prefetch; not available in every browser (notably missing pre Safari 16), so feature detect or fall back to setTimeout.
visibilityState: The document property read alongside visibilitychange events, holding or depending on whether the tab is currently in view.
visibilitychange: Fires on document when the tab becomes visible or hidden, switching tabs, minimizing the window, and is the hook for pausing expensive work while the tab isn't being looked at.

Offline first & streams, L07.
backpressure: The mechanism by which a ReadableStream's consumer controls the pace of production, pull is only called when the consumer is ready to receive more, so a slow reader doesn't get flooded with data it can't process yet.
Background Sync: A Service Worker API (SyncManager.register plus a sync event handler) that lets a queued write get retried even after the page that queued it has closed, the platform doing the outbox drain for you instead of you doing it by hand.
navigator.onLine: A boolean reflecting the browser's current network state, paired with to react when connectivity changes.
offline first: A design stance where the network is treated as an enhancement rather than a requirement, writes are accepted locally and immediately, always, and reconciled with the server opportunistically when connectivity returns.
outbox pattern: The core mechanism of offline first apps, every write that can't reach the server immediately lands in a local, durable store (IndexedDB) and gets drained to the server later, on reconnect or via Background Sync.
pipeThrough: The method that chains a ReadableStream through a TransformStream, producing a new ReadableStream of the transformed output.
ReadableStream: Models a data source that produces chunks of data over time rather than all at once. Its pull method is called by the runtime only when the consumer is ready for more, which is the mechanism behind backpressure.
Response.body: The ReadableStream every fetch Response exposes as its body, letting you pipeThrough a transform or process chunks as they arrive instead of waiting for the entire payload to buffer.
stale while revalidate: A caching strategy that serves the cached response immediately while refreshing the cache in the background for next time, trading a possibly stale response now for zero wait, with freshness catching up on the following request.
SyncManager: The interface used from inside a Service Worker (self.registration.sync) to register a background sync request, which the browser will fire even after the page that made it has closed.
TransformStream: Sits between a ReadableStream and a WritableStream, receiving chunks from the readable side and emitting transformed chunks to the writable side, chained onto a readable via pipeThrough.
WritableStream: The sink end of a stream pipeline; it receives chunks written to it and does something with them, such as writing to a file or a socket.

Shared memory & threads, L08.
Atomics: The API of thread safe operations (add, load, store, wait, notify) on typed arrays over a SharedArrayBuffer, the only safe way to mutate memory that multiple threads can see at once.
Atomics.wait / notify: The mutex/semaphore primitive pair in Atomics, wait (Workers only) blocks a thread until notify is called on the same memory location by another thread, giving low overhead thread coordination without message passing overhead.
atomicity: The guarantee that an operation like reads, modifies, and writes as a single, uninterruptible step, so no other thread can observe an intermediate state.
cross origin isolation: The security posture a page enters when it serves both and. It's the prerequisite for using SharedArrayBuffer and high resolution timers, re enabled after being withdrawn entirely following the Spectre CPU vulnerability.
Cross Origin Embedder Policy: The response header  that, paired with COOP, unlocks cross origin isolation. It blocks any sub resource that doesn't explicitly opt in to being embedded via.
Cross Origin Opener Policy: The response header  that, paired with COEP, unlocks cross origin isolation by preventing the page from being embedded in an attacker controlled opener frame.
Cross Origin Resource Policy: The header  a sub resource must send to opt in to being loaded by a page that has set.
crossOriginIsolated: The boolean property on window (and worker global scope) that reports whether COOP and COEP are both active, the runtime check to make before allocating a SharedArrayBuffer or relying on high resolution.
data race: The hazard of unsynchronized concurrent access to shared memory, two threads can both read the same value, both compute an update, and both write it back, silently losing one of the updates. Atomics exists to prevent exactly this.
performance.now: A high resolution wall clock timer used to measure elapsed time, such as comparing a serial computation's runtime against a parallel one across multiple Workers.
sequential consistency: The guarantee Atomics operations provide that they form a global "happens before" order, the CPU and compiler cannot reorder them past each other, so all threads agree on the order in which atomic operations occurred.
SharedArrayBuffer: A fixed length raw byte buffer that multiple Web Workers can hold live views into simultaneously, unlike a regular postMessage transfer, which copies (or moves) the data, an SAB is genuinely shared physical memory across threads.

Capability strategy & security headers, L09.
browserslist: The bundler config that names which browsers a project targets, driving which polyfills tools like / inject, the source of truth for "how old a browser do we still support."
Cache Control: immutable: A response header telling caches a hashed, versioned static asset will never change, so it can be cached for a long time with no revalidation cost.
CompressionStream: A native browser API for gzip/deflate compression built on the Streams API, usable as a drop in replacement for a shipped JS compression library on browsers that support it.
Content Security Policy: A response header that restricts which script sources a page is allowed to load from, mitigating XSS. appearing in its value is a common smell indicating the policy isn't actually restricting inline scripts.
Content Security Policy Report Only: A variant of CSP that reports policy violations to a collection endpoint without actually blocking anything, the recommended way to roll out a new policy, collecting real violations before switching to enforcement.
feature detection: Checking whether a specific API is present on the current object ( or ) before using it, rather than inferring browser capability from the user agent string.
Navigation API: A modern API  for intercepting and controlling SPA navigation, including back/forward and external links, where unsupported, the fallback is history.pushState, which lacks that interception.
Origin Trial: A mechanism for testing a pre GA browser feature in production on a specific origin, without a browser flag, you register the origin, get a token, and embed it as a tag or header to turn the feature on for that origin only.
Permissions Policy: A response header that explicitly denies browser capabilities (camera, microphone, geolocation, etc.) an app doesn't use, the principle being to claim only what's actually needed.
polyfill: A JS shim or older API/vendor prefixed form that reproduces a missing native capability, loaded only for the clients that actually lack the feature rather than shipped to everyone.
scheduler.postTask: A priority aware task scheduling API; where unsupported, the fallback is queueMicrotask for high priority and for background work, neither of which carries real priority semantics.
showOpenFilePicker: The entry point to the File System Access API, available only in Chromium browsers; falls back first to and, failing that, to FileReader only with no save back capability.
startViewTransition: The entry point to the View Transitions API  for animated in page transitions; where unsupported, the fallback is an instant swap with no animation.
UA sniffing: Inferring browser identity or capability from navigator.userAgent, unreliable because UA strings are spoofable, stale, and don't reveal whether a specific version actually has a given feature. Feature detection is always the correct alternative.
Vary: Accept Encoding: A response header ensuring compressed and uncompressed versions of a resource aren't served interchangeably by intermediate caches that don't know the difference.

WebRTC, L10.
addIceCandidate: The RTCPeerConnection method that feeds a remote peer's gathered ICE candidate into the local ICE engine, so it can run connectivity checks against it.
DTLS: The encryption handshake that runs once a working ICE candidate pair is found, like TLS, but for UDP. Data channels ride on top of it via SCTP over DTLS.
getStats: A method on RTCPeerConnection giving programmatic access to connection statistics, round trip time, bytes sent/received, which ICE candidate pair is in use, useful for real user monitoring and health dashboards.
host candidate: An ICE candidate representing a peer's local network interface address (e.g. ), the simplest possible connection path, viable only when both peers are on the same local network.
ICE: Interactive Connectivity Establishment, the process by which two WebRTC peers gather and test candidate network paths (host, server reflexive, relay) in parallel and settle on the best working pair.
ICE candidate: A single possible network path a peer could be reached at, host, server reflexive (via STUN), or relay (via TURN), sent to the other peer over the signaling channel via onicecandidate.
NAT traversal: The general problem WebRTC's ICE/STUN/TURN machinery solves, getting two peers, each potentially behind a router doing network address translation, to establish a direct connection despite neither having a directly reachable public address.
offer/answer: The SDP negotiation exchange, Peer A calls createOffer describing its capabilities, Peer B responds with createAnswer, and both sides call setLocalDescription/setRemoteDescription to agree on what they're connecting as.
relay candidate: An ICE candidate routed through a TURN server, used only when no direct path (host or server reflexive) works, every byte physically passes through the TURN server, making it a bandwidth cost, not a default.
RTCDataChannel: The bidirectional data channel created via on the initiating peer and received via pc.ondatachannel on the other side. Once onopen fires, moves text or binary data directly between peers with no server in the path.
RTCPeerConnection: The core WebRTC object managing ICE negotiation, DTLS encryption, media transport, and the data channel all together, the object every other WebRTC term hangs off of.
SCTP over DTLS: The transport RTCDataChannel messages actually ride on, SCTP framing running on top of the DTLS encrypted connection, giving configurable ordering and reliability per channel.
SDP: Session Description Protocol, the blob format produced by createOffer/createAnswer describing a peer's capabilities: codecs, ICE credentials, DTLS fingerprint. Exchanging SDP is how both peers agree on what they're connecting as.
server reflexive candidate: An ICE candidate representing a peer's public IP/port as seen from outside its NAT, discovered by asking a STUN server, like checking a mirror outside to read your own visitor badge.
setLocalDescription: The RTCPeerConnection call that applies a peer's own offer or answer and starts ICE candidate gathering.
setRemoteDescription: The RTCPeerConnection call that applies the description received from the other peer, after which each side knows what the other is connecting as.
signaling server: The out of band channel two WebRTC peers use to exchange SDP offers/answers and ICE candidates before a direct connection exists. WebRTC deliberately doesn't specify what this is, a WebSocket, plain HTTP, anything works, since it's only needed for the initial address swap.
STUN: A server that tells a peer its own public IP and port as seen from outside its NAT, enabling server reflexive candidates, checking the mirror outside to read your own visitor badge.
TURN: A relay server that physically forwards every packet between two peers when no direct path works (symmetric NAT, restrictive firewall), a guaranteed connectivity fallback that costs bandwidth, configured in iceServers alongside STUN.
WebRTC: The browser API that establishes a direct, encrypted, peer to peer channel between two devices, so that once the connection is up, no server relays the actual data, only the initial signaling exchange needs an intermediary.
