# Page Lifecycle + BroadcastChannel

> The browser is not just a renderer — it is an operating system for your tab, managing visibility, freezing, caching, and inter-tab communication, all without a server.

## Intuition

- **BroadcastChannel** is a walkie-talkie network for every tab open on the same origin. You say something on channel "myapp" and every other tab tuned to that channel hears it instantly — no WebSocket, no server, no polling.
- **Page lifecycle** is the browser telling your code "we're putting you to sleep" (page hidden, possibly frozen for BFCache) or "you're back" (pageshow restored). If you don't listen, you'll miss the last chance to save unsaved state before the page is silently frozen.
- **requestAnimationFrame (rAF)** is asking the browser: "call me right before your next paint." It is frame-synchronized — perfect for animation, wrong for background work.
- **requestIdleCallback (rIC)** is asking: "call me when you have nothing urgent to do." The browser passes a deadline object; you stop when time runs out. Perfect for analytics, prefetch, or low-priority processing.
- **File API / drag-drop** lets you read a file the user drags in — the file bytes go directly from disk to your JavaScript without any upload. `FileReader` is the bridge.

## What's actually happening

### BroadcastChannel

`new BroadcastChannel(name)` opens a named message bus scoped to the origin (`scheme + host + port`). Any tab, worker, or iframe on the same origin that also opens a channel with the same name participates. `postMessage(data)` sends structured-cloned data to every *other* subscriber — **not yourself**. `bc.close()` unsubscribes; always call it on teardown or the channel stays open and leaks.

### Page lifecycle

The **Page Lifecycle API** is a W3C spec codifying states a page moves through: Active → Hidden → Frozen → Discarded, plus a BFCache path (Frozen → Resumed). Key events:

- `document: visibilitychange` — fires when the tab becomes visible/hidden (switching tabs, minimizing). Check `document.visibilityState` for `"visible"` or `"hidden"`. Use this to pause expensive work when hidden.
- `window: pagehide` — fires just before the page is unloaded **or** before it is frozen for BFCache. `event.persisted === true` means "BFCache is taking this". This is your **last reliable flush point**: write unsaved data to localStorage here.
- `window: pageshow` — fires on initial load (persisted=false) and on BFCache restore (persisted=true). On BFCache restore the DOM is exactly as the user left it — reinitialize connections (WebSocket, BroadcastChannel) here.

`beforeunload` is **not BFCache safe**: adding a listener disqualifies the page from BFCache in many browsers. Prefer `pagehide`.

### rAF vs rIC

`requestAnimationFrame(cb)` calls `cb` with a high-resolution timestamp on the next vsync-aligned frame (≈16 ms at 60 Hz). The callback runs in the "render steps" of the event loop, synchronized with painting. Use it for animations and canvas drawing — work that must be visible this frame. Never block the frame with heavy computation here.

`requestIdleCallback(cb, { timeout })` calls `cb` with an `IdleDeadline` when the browser has spare capacity at the end of a frame. `deadline.timeRemaining()` tells you how many milliseconds are left; loop while it is positive, then re-schedule. `timeout` is a hard cap — if idle time never comes, the callback fires after that many ms. Not available in every browser (notably missing in Safari pre-16); feature-detect or polyfill with a `setTimeout` fallback.

### File API

`e.dataTransfer.files` in a `drop` handler gives you a `FileList`. Create a `FileReader`, call `reader.readAsText(file)` (or `readAsArrayBuffer` for binary, `readAsDataURL` for embedding), and listen for `reader.onload` — the result is in `reader.result`. This is entirely client-side; no network involved.

## Walkthrough

This PoC is split into two columns, each demonstrating a different cluster of APIs.

**Left column — BroadcastChannel + lifecycle:**

*Lifecycle panel.* As soon as the demo mounts, it registers `visibilitychange`, `pagehide`, and `pageshow` listeners. Switch tabs and the badge updates to "hidden"; come back and it flips to "visible". Every event is logged in the scrollable box with a timestamp. The `pagehide` handler does the critical thing: it flushes the textarea to `localStorage` synchronously before the page might be frozen. Without this flush, a BFCache-frozen page would restore with the correct UI but the storage would be stale.

*Shared note textarea.* Any keystroke calls `saveNote`, which writes to `localStorage` **and** broadcasts `{ type: 'note-update', note, tabId }` on the `BroadcastChannel`. Any other tab with this PoC open receives the message in `bc.onmessage`; because the sender's `tabId` is included, the receiving tab can skip self-updates (the browser already does this, but being explicit documents intent). Open two browser tabs side-by-side and type in one — the other updates live.

**Right column — rAF, rIC, File drop:**

*rAF panel.* Pressing "Start animation" kicks off a `requestAnimationFrame` loop that draws a bouncing ball on a `<canvas>` each frame. `rafFrame` increments visibly so you can see the per-frame cadence. Stopping the animation calls `cancelAnimationFrame` — critical, or the loop outlives the demo. The frame count does not increment when the tab is hidden, because `rAF` pauses automatically on hidden tabs (a platform behavior, no code needed).

*rIC panel.* Pressing "Start idle tasks" schedules `requestIdleCallback`. The callback runs a tight loop `while (deadline.timeRemaining() > 0)`, incrementing a task counter and displaying remaining milliseconds. A progress bar fills as tasks accumulate. With the rAF animation running simultaneously you can see rIC get fewer idle callbacks — it yields to the animation. That is exactly the point: rIC does not starve important visual work.

*File drop.* Drag any `.txt` or `.json` file onto the drop target. `dragover` + `e.preventDefault()` enables the drop (without `preventDefault` the browser navigates to the file). The `drop` handler reads `e.dataTransfer.files[0]`, creates a `FileReader`, and calls `readAsText`. `reader.onload` puts the first 500 characters into a preview box. No server, no upload, no round trip.

**Cleanup.** The returned function cancels both `rafHandle` and `ricHandle`, calls `bc.close()`, and removes all three lifecycle listeners. Without this, navigating away would leave a live BroadcastChannel subscriber, a running rAF loop, and dangling event listeners on `document` — each a memory and correctness leak.

## Tools

- **`BroadcastChannel`** — same-origin cross-tab messaging; use for shared app state (carts, auth, notifications) without a server. Always call `.close()` on teardown.
- **`document.visibilityState` + `visibilitychange`** — detect hidden/visible; pause video, analytics, polling when hidden to save CPU/battery.
- **`pagehide` event** (`event.persisted`) — the safe flush point before unload or BFCache freeze. Prefer over `beforeunload` to stay BFCache-eligible.
- **`pageshow` event** (`event.persisted`) — detect BFCache restores; reinitialize WebSockets, BroadcastChannels, and timers after restore.
- **`requestAnimationFrame`** — schedule visual work (animations, canvas) frame-by-frame. Cancel with `cancelAnimationFrame`. Auto-pauses on hidden tabs.
- **`requestIdleCallback`** — schedule low-priority work during browser idle time. Use `deadline.timeRemaining()` to stay within budget; set `timeout` as a fallback. Cancel with `cancelIdleCallback`.
- **`FileReader`** — read user-dropped or selected files client-side. Methods: `readAsText`, `readAsArrayBuffer`, `readAsDataURL`. Result in `reader.result` on `onload`.
- **`DataTransfer.files`** — access files from a `drop` event; always call `e.preventDefault()` on `dragover` to enable dropping.
- **DevTools → Application → Background Services → Background Fetch/Sync** — inspect BroadcastChannel activity and service worker lifecycle.
- **DevTools → Performance panel** — record a session to see rAF callbacks aligning with vsync frames and rIC firing in idle periods between frames.
- **DevTools → Performance → "Enable advanced paint instrumentation"** — verify canvas redraws trigger GPU compositing, not layout.
- **DevTools → Memory tab** — take heap snapshots before/after teardown to confirm no leaked `BroadcastChannel` or `FileReader` instances remain.
