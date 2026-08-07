# Nuxt hydration model

> Nuxt renders your Vue component to HTML on the server, ships that HTML to the browser for an instant first paint, then Vue "wakes up" the static markup by attaching its reactivity — and if the server's HTML and Vue's first client render don't match exactly, you get hydration warnings, flashes, or silent corruption.

## Intuition

Picture a film prop: a stage crew builds a fake door out of cardboard (server HTML — looks real, ships fast). When the actor arrives (Vue runtime), they swap in a real, working door hinge-by-hinge without anyone in the audience noticing. That swap is **hydration**.

It works perfectly as long as the real door's blueprint matches the cardboard one. If the blueprints differ — one door has three panels, the other has two — the crew has to tear down the cardboard and rebuild from scratch. That's a hydration mismatch: the fallback is a full client-side re-render, losing the performance benefit entirely.

## What's actually happening

**Server-side render (SSR):** Nuxt runs your Vue component in a Node.js environment, calls `useFetch` to hit your `/api/*` server routes, and serializes the result into both HTML and a JSON payload (`__NUXT_DATA__`). The HTML arrives in the browser before any JavaScript runs — the page is immediately visible.

**Hydration:** Once Vue's runtime loads, it reads `__NUXT_DATA__` (so it does *not* re-fetch) and calls `hydrate()` instead of `mount()`. The hydrator walks the existing DOM node-by-node, comparing each node against Vue's virtual-DOM tree. For every matching node it simply attaches event listeners and reactive bindings. No DOM is created — it's adopted.

**Mismatches:** If any node in the server HTML doesn't match what Vue would render on the client, Vue emits a `[Vue warn] Hydration … mismatch` and patches or replaces that subtree. Two canonical causes:

1. **Time-dependent values** — `Date.now()`, `Math.random()`, `new Date()` — produce one value on the server and a different value milliseconds later on the client.
2. **Environment branches** — code that checks `process.client` / `typeof window !== 'undefined'` renders extra nodes on the client that the server never emitted.

**The fix for environment branches** is `<ClientOnly>` (Nuxt built-in) or an `isMounted` guard. The server renders nothing inside `<ClientOnly>`; the client inserts the content *after* hydration completes, so it never participates in the node-by-node comparison.

**`useFetch` vs `$fetch`:** In Nuxt, `useFetch('/api/posts')` runs on the server during SSR, serializes the result into the page payload, and on the client reads from that payload — no second network request. `$fetch` (or raw `fetch`) always runs a real HTTP call and therefore always client-fetches, making SSR data unavailable.

## Walkthrough

The demo simulates the two Nuxt phases — SSR then hydration — so you can observe what happens in each scenario without a real server.

**Scenario selector:** Four buttons, each representing one common pattern. The highlighted button's scenario runs immediately; the left panel shows the HTML the server would emit, the right panel shows what Vue renders on the client.

**Correct SSR + useFetch (no mismatch):** Both panels render the same list. Vue walks the DOM, finds a match at every node, attaches events silently. A green confirmation appears — no warnings. This is the happy path every Nuxt app aims for.

**Mismatch — Date.now() in template:** The server bakes a fixed timestamp into each `<li>`. By the time Vue hydrates (even 42 ms later), `Date.now()` is different. The right panel shows the live timestamp; the warning box shows the exact `[Vue warn]` message you'd see in the browser console, including the server value vs client value. Vue patches those text nodes — a flash you can sometimes see.

**Mismatch — client-only branch:** The server emits 3 `<li>` nodes. The client renders 3 `<li>` nodes *plus* an extra banner `<li>` for a client-only UI element. Vue detects the structural mismatch (node count differs), warns that it's falling back to client render, and then inserts the banner. The entire `<ul>` is re-rendered from scratch — zero benefit from SSR for that subtree.

**Fixed — `<ClientOnly>` wrapper:** Same client-only banner, but now it's deferred until `nextTick` after hydration (what `<ClientOnly>` does internally). The server HTML has 3 `<li>` nodes; Vue hydrates against exactly 3 nodes — match. Then, after hydration is complete, the banner is inserted as a normal reactive update. No warning. The banner appears with a green label confirming it's safe.

**Re-run button:** Re-triggers the SSR→hydration animation for the current scenario, so you can watch the phase transitions.

## Tools

- **Nuxt 3** (`nuxt`, `defineNuxtConfig`) — the full-stack Vue framework; file-based routing, server routes in `server/api/`, `useFetch` for isomorphic data fetching, and the hydration infrastructure.
- **`useFetch(url)`** — Nuxt's isomorphic fetch composable; runs on the server during SSR and reads cached payload on the client. Use this for any data a page needs at first render.
- **`$fetch(url)`** — thin wrapper around `ofetch`; always performs a real HTTP call. Use for mutations or data needed only after user interaction, not for SSR page data.
- **`<ClientOnly>`** — Nuxt built-in component; server renders nothing inside it, client renders after hydration. The canonical fix for any DOM that can only exist in the browser (maps, canvas, third-party widgets).
- **`useNuxtApp().isHydrating`** — boolean flag true during the hydration pass; lets you guard code that would otherwise mismatch.
- **Vue DevTools (browser extension)** — the Components panel shows hydration state; the Timeline panel records when hydration fires and how long it takes.
- **Browser console** — `[Vue warn] Hydration node mismatch` and `[Vue warn] Hydration text content mismatch` are the two messages to watch for; they appear in development mode only.
- **Nuxt DevTools** (`npx nuxt devtools enable`) — the Payload tab shows the `__NUXT_DATA__` object the server embedded in the HTML, so you can verify the server fetched what you expected.
- **Chrome Network panel** — with SSR + `useFetch`, you should see *no* second XHR to `/api/posts` on page load; if you do, the data is being client-fetched instead.
