# DOM + fetch + storage

> Before any framework, the browser is already a complete application platform: it can build UI (DOM), respond to people (events), remember things across visits (storage), keep time (timers), and talk to servers (fetch). This PoC uses only those primitives — no React, no Vue.

## Intuition

- **localStorage** is sticky notes on the fridge. Close the kitchen, come back tomorrow — the notes are still there. Plain variables, by contrast, are a thought you forget the moment you leave the room: gone on reload.
- **An event listener** is a doorbell wired once: "when *click* happens, run this."
- **`fetch`** hands you a *claim ticket* (a Promise) immediately and the actual goods later — which is why you `await` it instead of getting the value on the spot.

## What's actually happening

The **DOM** is a live object tree representing the page; `document.createElement` makes nodes and `append`/`replaceChildren` attach them, which is what triggers the browser to render. **Events** flow through that tree (capture → target → bubble); `addEventListener(type, handler)` subscribes, and you must remove listeners / timers on teardown or you leak.

**Storage**: `localStorage` and `sessionStorage` are synchronous, string-only key/value stores scoped to the origin — `localStorage` persists across sessions, `sessionStorage` clears with the tab. Because they store strings, structured data is `JSON.stringify`'d on the way in and `JSON.parse`'d on the way out. (Their async, transactional, large-capacity sibling is IndexedDB — the right tool once you outgrow simple key/value.)

**Timers** (`setInterval`/`setTimeout`) schedule callbacks as macrotasks. **`fetch`** returns a `Promise` that resolves to a `Response`; you await the body (`.json()`, `.text()`) separately because the body streams.

## Walkthrough

The PoC is a no-framework bookmark app mounted via the contract's `mount(el)` hook, with a clean teardown.

**Persisted list (DOM + events + storage).** On mount it reads `localStorage[key]`, `JSON.parse`s it (defaulting to `[]`), and renders. Adding an item (button click or Enter keydown — two listeners, same handler) pushes to the array, `JSON.stringify`s it back to `localStorage`, and re-renders by rebuilding the `<ul>` with `createElement`. Deleting filters the array and persists again. The teaching moment: **add items, reload the page, they're still there** — because the source of truth is on the fridge (localStorage), not in a variable that dies with the page.

**Timer.** A `setInterval` updates a clock element every second, showing live DOM mutation driven by a timer.

**Fetch.** A button calls `fetch` (against a `data:` URL so it works offline), `await`s `.json()`, and writes the result into the DOM — the Promise lifecycle in miniature.

**Teardown.** `mount` returns a cleanup that `clearInterval`s the clock and empties the root. This matters: without it, navigating between PoCs would leak a running timer every visit. It's the manual version of what `useEffect`'s cleanup does for you in React.

## Tools

- **DOM API** (`document.createElement`, `append`, `replaceChildren`) — build and update UI by hand; what every framework's renderer ultimately calls.
- **`addEventListener`** — subscribe to events; remember the matching `removeEventListener`/teardown to avoid leaks.
- **`localStorage`** (+ `JSON.stringify`/`parse`) — synchronous, string-only, origin-scoped persistence across sessions; reach for it for small simple key/value state (use **IndexedDB** when you need async/large/structured).
- **`setInterval` / `setTimeout`** — schedule recurring/deferred work; always pair with `clearInterval`/`clearTimeout` on teardown.
- **`fetch`** — returns a `Promise<Response>`; `await` the body (`.json()`) separately.
- **DevTools → Application tab** — inspect/edit `localStorage` and `sessionStorage` live; the go-to tool for debugging persistence.
- **DevTools → Network tab** — watch `fetch` requests, payloads, timing, and failures.
- **DevTools → Elements tab** — verify your `createElement` output landed in the DOM as expected.

The point is to see what's *yours* versus what a framework automates — every framework's render loop, persistence layer, and effect-cleanup is built on exactly these primitives.
