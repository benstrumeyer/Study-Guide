# AbortController + Observers

> The browser ships three built-in observer types that let you *react to structural change* instead of polling — and `AbortController` is the universal off-switch for any async operation that takes too long or is no longer needed.

## Intuition

- **IntersectionObserver** is a tripwire: you attach it to a sentinel element at the bottom of a list and it calls you the moment that element enters the viewport. No `scroll` listeners, no `getBoundingClientRect()` in a loop, no `requestAnimationFrame` throttling — just "tell me when this crosses into view."
- **ResizeObserver** is a tape measure that re-reads itself whenever the box changes shape. The old approach — listening to `window.resize` — only fires when the *window* changes, which misses every CSS grid, flex, or JS-driven resize that changes one element but not the viewport.
- **MutationObserver** is a security camera aimed at a DOM node: "tell me every time a child is added or removed" (or attributes change, or text changes).
- **AbortController** is the plug. You create one before starting any long or cancellable work, pass its `.signal` wherever the API accepts a signal, and call `.abort()` when you want everything stopped. The signal fires an `'abort'` event that propagates to every consumer holding a reference.

## What's actually happening

### AbortController
`new AbortController()` returns an object with two things: a `controller` (the handle you call `.abort()` on) and a `controller.signal` (a read-only `AbortSignal` that you hand to `fetch`, `addEventListener`, or your own code). When you call `.abort()`, the signal transitions to `aborted: true`, fires an `'abort'` event, and every `fetch` holding that signal rejects with a `DOMException { name: 'AbortError' }`. This is the correct way to cancel an in-flight fetch — closing the race between "user navigates away" and "response arrives".

### Event delegation
Instead of attaching a `click` listener to every card, you attach one listener to the parent container. Events bubble up the DOM tree, so a click on any child card bubbles up to the container. Inside the handler you use `event.target.closest('[data-post-id]')` to find the card that was actually clicked. One listener handles arbitrarily many children and works for elements added *after* the listener was attached — which is exactly what infinite scroll creates.

### IntersectionObserver
`new IntersectionObserver(callback, options)` watches whether an element intersects the viewport (or a parent scroll container). `callback` fires with an array of `IntersectionObserverEntry` objects; each has `isIntersecting` (a boolean) and `intersectionRatio` (0–1). Attach it to a sentinel `<div>` at the bottom of your list and in the callback call your load function when `isIntersecting` is true. Call `observer.disconnect()` when there are no more pages to load.

### ResizeObserver
`new ResizeObserver(callback)` fires whenever an observed element's content box changes size. The callback receives `ResizeObserverEntry[]`; use `entry.contentRect.width` and `.height` for the dimensions. Always call `ro.disconnect()` on teardown — like all observers, it holds a reference to the element.

### MutationObserver
`new MutationObserver(callback)` fires when the DOM subtree you're observing changes. The config object controls what you're watching: `{ childList: true }` fires on child add/remove, `{ attributes: true }` fires on attribute change, `{ characterData: true }` fires on text change. Each `MutationRecord` in the callback has `addedNodes` and `removedNodes` NodeLists. Call `mo.disconnect()` to stop watching.

## Walkthrough

The PoC has a left column (infinite scroll feed) and a right column (three observer demo panels).

**Infinite scroll feed.** On mount an `IntersectionObserver` is attached to a zero-height sentinel `<div>` placed after the feed list. The first time it enters the viewport the observer calls `loadPage()`, which creates a fresh `AbortController`, passes its signal to `fakeFetch`, and starts a 700ms fake delay. The spinner shows and the "Cancel fetch" button fades in. After 700ms (or immediately on cancel) the posts are rendered via `renderCard()` and appended. Scrolling past the bottom triggers the next page. When all 60 posts are loaded, `observer.disconnect()` is called — the sentinel never triggers again.

**Canceling a fetch.** The "Cancel fetch" button calls `currentAbort?.abort()`. This fires the `'abort'` event on the signal, which our `fakeFetch` listens for: it clears the pending timeout and rejects with `AbortError`. The `catch` block checks `err.name === 'AbortError'` and updates the spinner text. Scrolling down again creates a new `AbortController` and retries — the old aborted controller is discarded.

**Event delegation.** One `click` listener sits on the feed container. Each card has `data-post-id` set. Clicking anywhere inside a card causes the click to bubble to the feed; the handler calls `e.target.closest('[data-post-id]')` to find the card, increments a counter, and toggles a highlight ring. This is how frameworks like React implement synthetic events — and why you don't need `N` listeners for `N` items.

**ResizeObserver panel.** The resizable box (`resize: horizontal` via `resize-x`) is observed by a `ResizeObserver`. Drag its right edge: the size label updates in real time via `contentRect.width / height`. This fires even if you resize the box programmatically via JS — `window.resize` would never catch that.

**MutationObserver panel.** The "Add node" button appends a small `<span>` to the target `<div>`; "Remove node" removes the last one. A `MutationObserver` (configured `{ childList: true }`) logs every mutation in a small history list, showing the `addedNodes` and `removedNodes` counts. At most four recent mutations are kept in the log.

**Teardown.** The returned cleanup disconnects all three observers, aborts any in-flight fetch, and empties the root. Without this, navigating between PoCs would leak live observers observing detached elements.

## Tools

- **`AbortController` / `AbortSignal`** — universal cancellation primitive; pass `.signal` to `fetch`, `addEventListener`, or any custom async code; call `.abort()` to fire the abort event and reject pending promises.
- **`IntersectionObserver`** — fires when an element enters/exits the viewport or a scroll container; use for infinite scroll, lazy-loading images, analytics visibility tracking. Pass `{ threshold: 0.1 }` to fire at 10% visibility.
- **`ResizeObserver`** — fires on element content-box resize regardless of cause (CSS, flex, JS); more precise than `window.resize` for component-level sizing.
- **`MutationObserver`** — watches a DOM subtree for child additions/removals, attribute changes, or text changes; use when you need to react to third-party DOM mutations you can't control directly.
- **Event delegation** (`element.addEventListener` on a parent + `event.target.closest(selector)`) — one listener handles all current and future children; essential for dynamically-generated lists.
- **`observer.disconnect()`** — always call on teardown for all observer types; a live observer holds a reference to the observed element and prevents GC.
- **DevTools → Elements tab** — step through the DOM to verify sentinel placement, card `data-*` attributes, and MutationObserver target structure.
- **DevTools → Network tab** — watch the fake fetch in the timeline (it uses a Promise, not a real request, but real-world cancellation shows up as a canceled request row).
- **DevTools → Performance tab** — record a scroll session and look for `IntersectionObserver` callbacks in the flame chart; verify they are short and don't cause layout.
- **DevTools → Sources → Event Listeners** — inspect which elements have active listeners attached; useful for confirming delegation (one listener on the parent) vs. per-item listeners.
