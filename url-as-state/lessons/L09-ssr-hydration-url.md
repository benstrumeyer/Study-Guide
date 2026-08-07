# SSR, Hydration, and the URL as the Server's Only Input
> When a request lands on the server, the URL is the entire universe — no cookies of app state, no memory, no click history. Render from it alone, or you'll ship a page that flickers, mismatches, or lies to search engines.

**Tier:** 9/10 - SSR, Hydration, and the URL as the Server's Only Input | **Lesson handle:** `ssr-hydration-url`

## Intuition

Picture two employees at a help desk. The first one has been sitting at the desk all day — they remember the last customer, what was on the whiteboard, what got discussed five minutes ago. The second employee just clocked in this second, cold, and the *only* thing they have is the sticky note the customer handed them at the window. No memory of prior conversations. No whiteboard context. Just the note.

Client-side routing is the first employee. Your React app has been running in the browser, state has accumulated in memory, and a URL change is just one more instruction layered onto everything it already knows.

Server-side rendering is the second employee. Every request is a stranger walking up to a cold, stateless process that will be thrown away the moment it responds. It has no `useState`, no closures carried over from the last request, no memory of the click that got the user here. It has exactly one artifact: the request URL (plus headers, cookies, and body — but for the purposes of *which view to render*, overwhelmingly the URL). If the sticky note doesn't say "medium latte, oat milk," the second employee cannot guess. They can only render what the note says, or render nothing.

This is why the first eight lessons in this guide matter so much for SSR. Everything you did to make state legible in the URL — tabs, filters, page numbers, sort order — was quietly also an SSR spec. You didn't know it, but you were writing the server's input contract the whole time. A URL design that can't be *read cold* by a stranger with no memory can't be server-rendered correctly either.

## What's actually happening

There are three separate problems bundled into "SSR and the URL," and conflating them is where most confusion starts.

**Problem 1: The server has no client state.** On the server, there is no `window`, no `localStorage`, no in-memory Redux store from five minutes ago (unless you've built out session-backed server state, which is a much bigger and different thing). The server process handling `GET /search?q=shoes&page=2` has never seen this user before and never will again. Its entire knowledge of "what should I render" comes from the URL (and cookies/headers for things like auth or locale). If `page=2` isn't in the URL, the server cannot render page 2. There is no fallback.

**Problem 2: Hydration requires the client to reproduce the server's math exactly.** After the server sends down HTML, the browser downloads the JS bundle and "hydrates" — it re-runs your component tree on the client, and instead of throwing away the server HTML and repainting, React (or Vue, or Svelte) tries to *attach* to the existing DOM, assuming what it would have rendered matches what's already there. If the client's initial render produces different markup than the server's — different text, different attributes, different element order — you get a hydration mismatch: a console warning at best, visibly wrong content or a full remount at worst.

The way you cause a hydration mismatch, almost every time, is state divergence: the server derived its view from the URL one way, and the client derived its *initial* view a different way — reading `localStorage`, checking `window.innerWidth`, defaulting to different fallback values, or (subtly) parsing the URL with different logic on each side. The URL itself isn't the bug. Reading anything *other than* the URL to decide the first paint is the bug.

**Problem 3: Canonical URLs are a promise to search engines and caches, and broken promises cost you twice.** Search engines crawl URLs, not app state. If `/products?sort=price&color=red` and `/products?color=red&sort=price` render identical content, a crawler that doesn't know they're the same page may split ranking signal across both, or index one arbitrarily. A CDN or HTTP cache keys on the URL (and sometimes headers) — if your app can render the same content behind ten differently-ordered query strings, you get ten cache entries for one page, which is both a cache-efficiency loss and, if any of the ten renders build a slightly different serialization, a correctness risk. "Canonical" means: for a given piece of content, there is one true URL, and every equivalent request either serves that URL's content or redirects/points to it via `<link rel="canonical">`.

All three problems have the same root fix: **treat the URL as the single, deterministic function input for the initial render, on both server and client, and make that function pure.**

```mermaid
sequenceDiagram
    participant Browser
    participant Server
    participant App as Render Function
    Browser->>Server: GET /search?q=shoes&page=2
    Server->>App: render(url) — URL is the ONLY input
    App-->>Server: HTML (page 2 of results, already reflecting q & page)
    Server-->>Browser: HTML + serialized initial state
    Note over Browser: Paint — user sees page 2 instantly
    Browser->>Browser: JS bundle loads
    Browser->>App: hydrate(url) — same URL, same pure function
    App-->>Browser: Same tree the server produced — DOM reused, no flicker
    Note over Browser: If client had used localStorage/window instead of URL here → MISMATCH
```
**Takeaway: server and client must call the exact same pure function of the URL, or hydration silently diverges.**

The mental model that keeps this straight: your top-level render function should have the signature `render(url) -> view`, full stop. Not `render(url, localStorage, previousState) -> view`. Any input besides the URL (and truly server-only things like auth cookies that don't affect the *shape* of markup, just its content in a way both sides agree on) is a seam where the server and the client can disagree.

### Deriving state identically on both sides

"Identically" is doing a lot of work in that sentence, and it's worth being concrete about what breaks it:

- **Different parsing logic.** If your server uses one query-string parser and the client uses `URLSearchParams` with slightly different defaulting behavior (e.g., one trims whitespace, the other doesn't; one treats `?flag` as `true` and the other as `""`), you'll get different initial state from the identical URL string. Fix: use one parsing/serialization module, imported by both server and client code (isomorphic code — this is precisely why frameworks push "universal" utilities).
- **Environment-dependent branching during the *first* render.** `typeof window !== 'undefined'`, `navigator.userAgent`, `Date.now()`, `Math.random()` used to decide *what* to render (not just cosmetic timestamps) will differ between server and client by construction. If your initial view depends on viewport width, that's a hydration mismatch waiting to happen — the server doesn't know the viewport. The fix is usually: render a URL-driven default on both sides, then let a `useEffect` (client-only, post-hydration) upgrade the view based on viewport, with a class or conditional that's inert during SSR.
- **Reading `localStorage`/cookies for view-shaping state during the pure render.** A "remember my last filter" feature that reads `localStorage` synchronously during render will produce different output server-side (no `localStorage`) than client-side (has it) — guaranteed mismatch on first load. If a preference needs to survive without being in the URL, apply it *after* hydration, or better, redirect/rewrite it into the URL server-side so both sides see the same input.
- **Non-deterministic serialization order.** If the server writes state to the page as `JSON.stringify({page: 2, sort: 'price'})` and rehydration re-derives it via `{sort: parseFn(), page: parseFn()}` in a different order, that's usually fine for objects (key order in JS objects is preserved but doesn't affect equality) — but it *does* matter if you're building strings for display, like a canonical URL to show in a share box. Be deliberate about a single canonical key order.

### Where the derived state actually lives

There are two different-but-related payloads a server sends alongside HTML, and it's worth distinguishing them because "SSR" conversations often blur them:

1. **The HTML itself** — already reflects the URL-derived state (the product list is already filtered, the tab is already selected, the page is already numbered). This is what makes SSR valuable for humans: no loading spinner, no flash of empty content.
2. **Serialized initial data** — a `<script>window.__INITIAL_STATE__ = {...}</script>` (or a framework-specific equivalent) that lets the client *skip re-fetching* what the server already fetched. This is an optimization, not a requirement — you could have the client re-derive everything from the URL by re-fetching on mount, but that means two network round trips for the same data (one on the server to build the HTML, one on the client to hydrate the store) and, worse, a visible "flash" where the SSR'd content briefly shows stale/default data before the client's fetch resolves and overwrites it. Passing the data down avoids the double-fetch and the flash.

Either way — HTML or serialized state — both are *outputs* of the same pure function of the URL. The URL is upstream of both.

```mermaid
flowchart TD
    A["Request arrives: GET /articles/42?tab=comments"] --> B{Can the URL alone\ndetermine the view?}
    B -- No, needs a fallback/default not in URL --> C["Bug: define an explicit\ndefault, encode it or\ndocument it — never guess\nfrom client-only state"]
    B -- Yes --> D["Parse URL with ONE shared\nparsing module (server + client)"]
    D --> E["Fetch data implied by URL\n(articleId=42, tab=comments)"]
    E --> F["Render HTML server-side"]
    F --> G["Serialize fetched data as\ninitial state payload"]
    G --> H["Send HTML + state to browser"]
    H --> I["Client hydrates using the\nSAME parsing module + SAME\ninitial state, not a re-fetch\nor localStorage read"]
    I --> J{Markup matches\nserver output?}
    J -- Yes --> K["Clean hydration,\nno flicker"]
    J -- No --> L["Hydration mismatch:\nwarning, remount, or\nvisible flash"]
```
**Takeaway: every branch that isn't "derive purely from the URL" is where mismatches are born.**

### Canonical URLs: one content, one address

Canonicalization is the SEO/caching payoff of everything you've built in this guide, but it's also a discipline you have to actively enforce, because query strings are trivially reorderable and semantically-equivalent in ways your app's logic might not care about but a crawler or cache absolutely does.

Two complementary tools:

- **Redirect or rewrite non-canonical forms to the canonical one.** If your app treats `?sort=price&color=red` and `?color=red&sort=price` as the same view, pick one key order as canonical (alphabetical is a common, boring, defensible choice) and either 301-redirect the non-canonical form, or at minimum emit a `<link rel="canonical" href="...">` tag pointing at the sorted version. The `<link rel="canonical">` approach doesn't stop both URLs from being individually cacheable, but it tells search engines which one to credit.
- **Strip parameters that don't affect content.** Tracking params (`utm_source`, `ref`, session ids accidentally leaked into query strings) should never be part of what you consider "the URL" for canonicalization or cache-key purposes. If your SSR render function ignores them (correctly), make sure your canonical-URL-emitting code also ignores them — otherwise you'll declare `/product/9?utm_source=newsletter` as its own canonical URL, which defeats the purpose.

> **Common misconception:** "SSR means the server has some awareness of app state that the client doesn't." It's the reverse. The server has *less* — no memory across requests, no client-only globals — which is exactly why it can *only* work if the URL alone is sufficient to reconstruct the view. SSR doesn't add capability to derive state; it removes every source of state except the URL and forces you to prove the URL was enough all along.

## The workflow (copy this)

1. **Identify the render function's true inputs.** Write down every piece of data your top-level page component reads to decide its *initial* output: URL, cookies (auth/locale), and nothing else. If you find `localStorage`, `window`, or module-level mutable variables in that list, that's the mismatch source you need to fix first.
2. **Extract URL parsing into one shared, isomorphic module.** One function, `parseUrlState(url) -> viewState`, imported by both your server entry and your client entry. Never let the server use a Node query-string library with different edge-case behavior than the client's `URLSearchParams` usage.
3. **On the server: parse -> fetch -> render -> serialize.** Parse the incoming request URL with the shared module, fetch whatever data that state implies, render the HTML with that data, and embed the fetched data (not just the parsed URL state — the actual fetch results) in the response so the client doesn't need a second round trip.
4. **On the client: hydrate from serialized state, not from a fresh parse-and-fetch.** The client's first render should consume the embedded initial data directly. Only *after* hydration completes should the client start treating URL changes as live things to re-fetch on (e.g., wiring up your history listener from Lesson 4, or the sync logic from Lesson 6).
5. **Push every "default" into the parsing module, not into the render tree.** If `page` is missing from the URL, decide `page = 1` inside `parseUrlState`, so both server and client compute the same default the same way — never let the component itself silently assume a default that only one side happens to reach.
6. **Quarantine genuinely client-only concerns behind post-hydration effects.** Viewport size, timezone-from-browser, `prefers-color-scheme` when not URL-driven — render a URL-safe default for these on both sides, then adjust client-side inside a `useEffect`/`onMounted` hook that runs strictly after hydration, typically behind a check like "hasMounted" state to avoid a second mismatch from the adjustment itself.
7. **Decide and enforce one canonical parameter order and casing.** Write a `toCanonicalUrl(viewState) -> string` function (the mirror image of `parseUrlState`) that always emits keys in the same order. Use it both for `<link rel="canonical">` and for any "copy link" / share feature — those two use cases should never disagree.
8. **Verify with the disable-JS test and the view-source test.** Load the page with JavaScript disabled — if the URL-derived content isn't there, your SSR isn't actually using the URL as intended. Then view-source the initial HTML and confirm the state embedded in it matches what the URL implies, with no placeholder/loading content that only resolves client-side.

## Produce the artifact

Build a tiny two-file sketch (pseudo-framework, but concrete enough to run the logic by hand) for a URL `/search?q=lamp&page=2`.

`urlState.js` — the shared, isomorphic module used by both sides:

```js
// urlState.js — imported by BOTH server.js and client.js
export function parseUrlState(url) {
  const params = new URL(url, 'http://placeholder').searchParams;
  return {
    query: params.get('q') ?? '',
    page: Math.max(1, parseInt(params.get('page') ?? '1', 10) || 1),
  };
}

export function toCanonicalUrl(state) {
  const params = new URLSearchParams();
  // fixed key order: q, then page — always, regardless of input order
  if (state.query) params.set('q', state.query);
  if (state.page > 1) params.set('page', String(state.page));
  const qs = params.toString();
  return qs ? `/search?${qs}` : '/search';
}
```

`server.js` — the request handler:

```js
import { parseUrlState, toCanonicalUrl } from './urlState.js';

async function handleRequest(req, res) {
  const state = parseUrlState(req.url);
  const results = await fetchSearchResults(state.query, state.page);

  const html = renderSearchPage(state, results); // pure function of (state, results)
  const canonical = toCanonicalUrl(state);

  res.send(`
    <html>
      <head><link rel="canonical" href="${canonical}"></head>
      <body>
        <div id="root">${html}</div>
        <script>
          window.__INITIAL_STATE__ = ${JSON.stringify({ state, results })};
        </script>
        <script src="/client.js"></script>
      </body>
    </html>
  `);
}
```

`client.js` — hydration entry:

```js
import { parseUrlState } from './urlState.js';

// Hydrate from the payload the server already computed — no re-fetch, no flash.
const { state, results } = window.__INITIAL_STATE__;
hydrate(renderSearchPage(state, results), document.getElementById('root'));

// Sanity check in dev: does re-parsing the current URL match what the server sent?
if (process.env.NODE_ENV !== 'production') {
  const reparsed = parseUrlState(window.location.href);
  if (JSON.stringify(reparsed) !== JSON.stringify(state)) {
    console.warn('URL state mismatch between server and client parse:', reparsed, state);
  }
}

// Only AFTER hydration do we start listening for further URL changes (Lesson 4/6 territory).
window.addEventListener('popstate', () => {
  const newState = parseUrlState(window.location.href);
  fetchSearchResults(newState.query, newState.page).then((r) =>
    render(renderSearchPage(newState, r), document.getElementById('root'))
  );
});
```

Trace it by hand: `GET /search?page=2&q=lamp` arrives (note the reversed key order in the request). `parseUrlState` gives `{query: 'lamp', page: 2}` regardless of the order the params arrived in. The server renders page 2 of lamp results and embeds them. `toCanonicalUrl` emits `/search?q=lamp&page=2` — the fixed order — as the canonical link, even though the *actual requested URL* had the params reversed. The client hydrates from the embedded state, does zero fetching on load, and the dev-mode sanity check confirms its own re-parse of `window.location.href` agrees with what the server sent. That agreement is the entire ballgame.

## Pitfalls

- **Fetching on the client during hydration "just to be safe."** If you already embedded the data, re-fetching on mount both wastes a round trip and risks a flash if the client's fetch briefly shows a different (e.g., staler or newly-changed) result than what's rendered from the server payload.
- **Two query-string parsers.** Node's built-in `querystring`/`url` modules and the browser's `URLSearchParams` have different rules for repeated keys, plus-vs-percent-encoding of spaces, and empty values. Standardize on one library/module for both environments, don't let "the server uses what Express gives it and the client uses what the browser gives it" slide by unexamined.
- **Reading cookies or headers to shape markup without matching logic client-side.** Auth-gated content is a legitimate server-only input, but if it changes the *shape* of the DOM (not just data inside it), the client needs an equivalent signal (e.g., a flag embedded in initial state) or it will mismatch trying to reproduce a decision it has no data for.
- **Non-deterministic first render.** `Date.now()`, `Math.random()`, iterating a `Map`/`Set` whose insertion order differs, or anything time-zone-dependent used to decide *content* (not just a `title` attribute) will differ by definition between the server's clock/locale and the client's. Push these behind post-hydration effects or pass the server's computed value down as part of initial state.
- **Ignoring case and encoding in canonicalization.** `%20` vs `+` for spaces, uppercase vs lowercase percent-encoding hex digits (`%2C` vs `%2c`), and trailing slashes are all "same resource, different string" traps. Decide a normalization rule once, in the canonical-URL function, and apply it everywhere you emit a shareable/canonical link.
- **Treating `<link rel="canonical">` as a substitute for actually deduplicating cache entries.** The canonical tag helps search engines; it does nothing for your CDN or reverse proxy, which will still cache each distinct query string separately unless you normalize the URL (via redirect or edge rewrite) before it hits your cache layer.
- **Assuming SSR "handles" state sync so client-side sync logic (Lesson 6) is unnecessary.** SSR only covers the *first* paint. The moment the user clicks a filter or hits back/forward, you're back in client-land, and everything from Lesson 6 about single-source-of-truth and avoiding write-back loops applies exactly as before.

## Terms used

- **Server-side rendering (SSR):** generating the initial HTML for a page on the server, per-request, rather than sending an empty shell for JavaScript to fill in.
- **Hydration:** the client-side process of attaching interactive JavaScript behavior to server-rendered HTML, typically by re-running the same component tree and matching it against existing DOM nodes rather than rebuilding them.
- **Hydration mismatch:** when the client's initial render produces different markup than what the server sent, causing warnings, visible flicker, or a forced remount.
- **Isomorphic / universal code:** code (especially parsing/serialization logic) written to run identically in both a Node/server environment and a browser environment, with no environment-specific branches affecting its output.
- **Initial state payload:** data embedded in the server-rendered HTML (commonly via a `<script>` tag setting a global) that lets the client skip re-fetching what the server already computed.
- **Canonical URL:** the single, designated "true" address for a given piece of content, used to consolidate ranking/cache signal when multiple URLs could otherwise represent the same view.
- **`<link rel="canonical">`:** an HTML tag in `<head>` that tells search engines which URL should be credited/indexed when the current page is a duplicate or near-duplicate of another.
- **Pure function of the URL:** a render function whose output depends only on its URL input (and explicitly-passed server data), with no reliance on client-only globals like `window`, `localStorage`, or wall-clock time to decide *what* to render.

## Going deeper

- Read your framework's specific hydration documentation (React's `hydrateRoot`, Vue's `hydrate`, or your meta-framework's SSR data-loading conventions) — the general principle here (URL in, deterministic view out) is universal, but the exact API for embedding and consuming initial state payload varies and is worth knowing precisely for whichever stack you use.
- Look up "streaming SSR" and "selective/progressive hydration" once this lesson's fundamentals are solid — they relax the all-at-once render/hydrate model but keep the same core contract: the URL (plus explicitly passed data) is still the only legitimate input to the parts that must match between server and client.
- Read up on HTTP caching headers (`Cache-Control`, `Vary`) alongside canonicalization — canonical URLs solve the search-engine duplicate-content problem, but cache correctness at the CDN layer is a related, separate mechanism that also wants a normalized URL as its cache key.

## Check yourself

<details>
<summary>Answers</summary>

1. **Why can't the server "just check localStorage" to decide what to render?**
   Because the server process handling the request has no access to the browser's `localStorage` — it's a client-only API. The server's only input is the request (URL, headers, cookies), so any state that needs to shape the initial render must be encoded there.

2. **You have a page that renders differently depending on `window.innerWidth`. What happens when this runs through SSR, and how do you fix it?**
   The server has no `window`, so it can't evaluate the same branch the client will — the two sides will produce different markup, causing a hydration mismatch. Fix: render a single URL-driven (or otherwise SSR-safe) default on both sides, then adjust the layout client-side inside a post-hydration effect, not during the initial pure render.

3. **What's the difference between the HTML a server sends and the "initial state payload" it also often sends? Why bother with both?**
   The HTML is the already-rendered view (so the user sees content immediately, no spinner). The initial state payload is the raw data behind that view, embedded so the client can hydrate without re-fetching. Skipping the payload forces a redundant client-side fetch, which wastes a round trip and can cause a visible flash if the refetched data differs even slightly from what was server-rendered.

4. **Two URLs, `?sort=price&color=red` and `?color=red&sort=price`, render the same content. What two problems does that create if left unaddressed, and what's the fix for each?**
   Problem 1: search engines may split ranking signal across both as if they were different pages — fix with a `<link rel="canonical">` pointing to one normalized form (and/or a redirect). Problem 2: a CDN/cache will store them as separate cache entries for identical content — fix by normalizing the URL (e.g., sorting query keys) before it reaches the cache layer, typically via a redirect or edge rewrite.

5. **Name two things that would make a "pure function of the URL" not actually pure, and explain why each breaks hydration.**
   Any of: reading `localStorage`/cookies for view-shaping logic during the initial render (server has no access, so it produces different output than the client); using `Date.now()`/`Math.random()`/viewport width to decide *content* during first render (server and client evaluate these at different times/environments and get different values); using two different URL-parsing libraries on server vs. client (identical URL string parses to different state objects, so server and client render different things from what should be the same input).

</details>

## TL;DR

- The server has no memory and no client-only globals — the URL (plus cookies/headers) is its *only* input, so every meaningful screen state must already be legible from the URL by the time SSR runs.
- Hydration requires the client's first render to exactly match the server's output; any divergence — different parsing logic, `localStorage`/`window` reads, non-deterministic values — during that first render causes a hydration mismatch.
- Extract URL parsing (and its inverse, canonical-URL building) into one isomorphic module shared by server and client — never let two different parsers interpret the same URL string differently.
- Server flow: parse URL -> fetch implied data -> render HTML -> embed the fetched data as an initial state payload, so the client hydrates instead of re-fetching.
- Quarantine genuinely client-only concerns (viewport, browser timezone) behind post-hydration effects that render a URL-safe default first and adjust after.
- Canonicalize: pick one fixed query-param order/casing and enforce it everywhere you emit a shareable or `<link rel="canonical">` URL, and strip content-irrelevant params (tracking params) from what counts as canonical.
- `<link rel="canonical">` helps search engines; it doesn't dedupe your CDN cache — normalize the URL before your cache layer sees it if you want that benefit too.
- SSR only governs the first paint — once the page is live, all the client-side URL-sync discipline from earlier lessons (single source of truth, guarded write-back) still applies unchanged.
- Verify with the JS-disabled test (URL-derived content should still appear) and the view-source test (embedded state should match what the URL implies, with no placeholder content).
