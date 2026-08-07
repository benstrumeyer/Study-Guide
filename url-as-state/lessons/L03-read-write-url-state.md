# Reading and Writing URL State by Hand
> Read URL state with `window.location` and `URLSearchParams`, write it back without triggering a full page reload, and stop treating raw strings as safe to concatenate.

**Tier:** 3/10 - Reading and Writing URL State by Hand | **Lesson handle:** `read-write-url-state`

## Intuition

You already accepted, from the last two lessons, that the URL is a serialized snapshot of the view and that it has named compartments — path, query, hash — each with a conventional job. This lesson is where you stop treating that as theory and start treating it as an API you call.

Think of the URL bar as a text field that two parties are typing into: the browser (when the user navigates, clicks back, or edits it directly) and your app (when a filter changes, a tab is clicked, a modal opens). Both parties need to *read* the current value reliably and *write* a new value without stepping on each other's toes. `window.location` and `URLSearchParams` are the read side. The History API — which you'll go deep on next lesson — is the write side. This lesson gives you a working, correct round-trip of both, plus the single most common beginner mistake: writing the URL the way you'd write a hyperlink, and accidentally reloading the entire page every time a checkbox is ticked.

## What's actually happening

`window.location` is a live object the browser keeps in sync with the address bar. It's not a snapshot you fetch once — read it again after a navigation and you get the new value automatically. Its properties map directly onto the URL anatomy from lesson 2:

| Property | Example value (for `https://shop.example.com/products/42?color=red&size=m#reviews`) |
|---|---|
| `location.href` | `https://shop.example.com/products/42?color=red&size=m#reviews` |
| `location.origin` | `https://shop.example.com` |
| `location.pathname` | `/products/42` |
| `location.search` | `?color=red&size=m` |
| `location.hash` | `#reviews` |

`location.search` is a string — `?color=red&size=m` — and strings are miserable to parse and mutate correctly by hand. That's what `URLSearchParams` is for: it turns that string into an object with `.get()`, `.set()`, `.has()`, `.delete()`, and `.toString()`. You almost never want to touch `location.search` as raw text.

```js
const params = new URLSearchParams(location.search);
params.get('color');        // "red"
params.has('size');         // true
params.set('color', 'blue');
params.delete('size');
params.toString();          // "color=blue"
```

Two things are easy to miss here. First, `URLSearchParams` handles encoding for you — `params.set('q', 'a & b')` produces `q=a+%26+b`, correctly escaped, without you calling `encodeURIComponent` yourself. Second, `.toString()` never emits a leading `?` — you have to add that back when you reassemble a URL string.

Encoding matters because a query string is a flat sequence of `key=value` pairs joined by `&`, and both keys and values can contain characters that would otherwise be structural (`&`, `=`, `#`, spaces, unicode). `encodeURIComponent` escapes a single component for safe inclusion in a URL; it is not the same tool as `encodeURI` (which is for encoding a whole URL and leaves structural characters like `&` and `=` alone — wrong tool for a query value) and it is not optional "for safety" — it's what makes `params.get()` on the reading end return the *decoded* value you expect. `URLSearchParams` calls the encode/decode functions internally, which is exactly why you should prefer it over manual string building: manual concatenation is where forgotten encoding bugs live.

```js
// Manual — you own every mistake
const url = `/search?q=${query}`; // breaks if query contains "&", "#", "+", spaces...

// URLSearchParams — encoding is not your problem anymore
const params = new URLSearchParams();
params.set('q', query);
const url = `/search?${params.toString()}`;
```

Now the write side, and the trap. If you do this:

```js
location.search = params.toString(); // DON'T
// or
location.href = newUrl;              // DON'T (for same-page state changes)
```

...the browser treats it exactly like typing a new address and hitting Enter: it navigates. That means a full document unload, a fresh HTTP request, your JS runtime torn down and rebuilt, every bit of in-memory state gone, and a visible flash. For a filter checkbox or a tab click, that is catastrophically wrong — you've turned a state update into a page reload. This is "the full-reload trap" named in this lesson's brief, and it's the single most common URL-as-state bug beginners ship.

The fix is the History API, specifically `history.pushState()` and `history.replaceState()`. Both change what's in the address bar and in `location` **without** triggering navigation, a reload, or a network request. The full mechanics and the push-vs-replace decision are next lesson's material — for now, treat them as "the write function that doesn't reload the page," and know that after calling either one, `location.search`, `location.pathname`, etc. all reflect the new URL immediately, because you already established that `location` is live.

```js
const params = new URLSearchParams(location.search);
params.set('color', 'blue');
history.pushState(null, '', `${location.pathname}?${params}`);
// address bar updated, no reload, app keeps running
```

One asymmetry worth internalizing now: `history.pushState`/`replaceState` change the URL but do **not** by themselves update your UI. The browser doesn't re-run your component tree just because the address bar changed — that only happens automatically for the *back/forward* case, via the `popstate` event, which you'll wire up properly next lesson. When *you* call `pushState` from your own code, you're expected to update your own UI state in the same breath (or derive it from the URL right after). Read-and-write are two separate obligations; nothing keeps them synced for you.

```mermaid
sequenceDiagram
    participant User
    participant App as App code
    participant Loc as location / URLSearchParams
    participant Hist as History API
    participant Bar as Address bar

    User->>App: clicks "blue" filter
    App->>Loc: new URLSearchParams(location.search)
    Loc-->>App: current params object
    App->>Loc: params.set('color','blue')
    App->>Hist: history.pushState(null,'', newUrl)
    Hist->>Bar: update address bar
    Note over Hist,Bar: no reload, no network request
    App->>App: update in-memory UI state to match
```

**Reading is passive (the browser keeps `location` current); writing through the History API is silent — you must update your own UI, nothing does it for you.**

> **Common misconception:** "Setting `location.search` or `location.hash` directly is a lightweight way to update the URL." Setting `location.hash` alone historically did *not* reload the page (a quirk many older single-page apps relied on before the History API existed), which is why people generalize the assumption to `location.search` and `location.href` — and get burned. Any direct assignment to `location.href`, `location.search`, `location.pathname`, or calling `location.assign()`/`location.replace()` triggers real navigation. Only `history.pushState()` / `history.replaceState()` change the URL silently.

## The workflow (copy this)

A small, reusable pattern for reading and writing one query param, with encoding handled and no reload:

1. **Read current state from the live URL, not from a stale copy.**
   ```js
   function getFilter() {
     const params = new URLSearchParams(location.search);
     return params.get('color') ?? 'all'; // default when absent
   }
   ```
2. **Mutate a `URLSearchParams` instance, never a raw string.**
   ```js
   function withFilter(color) {
     const params = new URLSearchParams(location.search);
     if (color === 'all') {
       params.delete('color'); // keep the URL canonical — no color=all noise
     } else {
       params.set('color', color);
     }
     return params;
   }
   ```
3. **Reassemble a full URL string, adding back the `?` and preserving the path and hash.**
   ```js
   function buildUrl(params) {
     const query = params.toString();
     return location.pathname + (query ? `?${query}` : '') + location.hash;
   }
   ```
4. **Write with the History API, never with `location.href`/`.search`.**
   ```js
   function setFilter(color) {
     const url = buildUrl(withFilter(color));
     history.pushState(null, '', url);
     render(); // your own re-render, since pushState won't do it for you
   }
   ```
5. **Verify with the paste test:** copy the resulting address-bar URL into a new tab. If the view doesn't reconstruct itself from that URL alone, something in steps 1-3 isn't actually round-tripping.

## Produce the artifact

Build a tiny, dependency-free filter bar that keeps `?color=` in the URL in sync with a set of buttons, with zero page reloads. Save as a standalone HTML file and open it directly in a browser (`file://` works fine for this).

```html
<!doctype html>
<html>
<head><meta charset="utf-8"><title>Color filter</title></head>
<body>
  <div id="buttons"></div>
  <p id="status"></p>

  <script>
    const COLORS = ['all', 'red', 'blue', 'green'];

    function getFilter() {
      const params = new URLSearchParams(location.search);
      return params.get('color') ?? 'all';
    }

    function buildUrl(color) {
      const params = new URLSearchParams(location.search);
      if (color === 'all') {
        params.delete('color');
      } else {
        params.set('color', color);
      }
      const query = params.toString();
      return location.pathname + (query ? `?${query}` : '') + location.hash;
    }

    function setFilter(color) {
      history.pushState(null, '', buildUrl(color));
      render();
    }

    function render() {
      const current = getFilter();
      document.getElementById('status').textContent =
        `Current filter: ${current} — URL: ${location.href}`;
      document.getElementById('buttons').innerHTML = COLORS.map(c =>
        `<button data-color="${c}" ${c === current ? 'disabled' : ''}>${c}</button>`
      ).join(' ');
    }

    document.getElementById('buttons').addEventListener('click', (e) => {
      if (e.target.dataset.color) setFilter(e.target.dataset.color);
    });

    // handle back/forward — covered fully next lesson, included here
    // so the round trip actually works end to end
    window.addEventListener('popstate', render);

    render();
  </script>
</body>
</html>
```

Click through the colors, confirm the address bar updates and the page never flashes/reloads (open devtools Network tab — you should see zero new document requests). Then click the browser's back button and confirm the filter reverts. Then copy a mid-state URL (e.g. ending in `?color=blue`), paste it into a fresh tab, and confirm it opens already showing blue selected — that's the paste test from lesson 1, now passing on real code.

## Pitfalls

- **Reaching for `location.href = ...` or `location.search = ...` for anything other than an actual page change.** This is the full-reload trap. If the user shouldn't see a white flash and a network request, you want `history.pushState`/`replaceState`, not `location`.
- **Building query strings with template literals instead of `URLSearchParams`.** `` `?q=${userInput}` `` silently breaks the moment `userInput` contains `&`, `#`, `+`, or a space. `URLSearchParams` never has this bug because it encodes on `.set()` and decodes on `.get()`.
- **Confusing `encodeURIComponent` with `encodeURI`.** `encodeURI` is for encoding an entire URL (it deliberately leaves `&`, `=`, `?`, `/`, `#` alone because those are structural) — using it on a single query value will under-encode it and corrupt adjacent params. `encodeURIComponent` escapes everything unsafe in one component. When in doubt, let `URLSearchParams` do it instead of calling either by hand.
- **Forgetting the `?`.** `params.toString()` returns `color=blue`, not `?color=blue`. Concatenate the `?` yourself only when there's a non-empty query string, or you'll ship URLs like `/products?` with a dangling separator.
- **Assuming `pushState` re-renders your UI.** It only changes the URL. Read the new state back out and call your own render function; nothing does this automatically except the `popstate` event on back/forward, which fires from browser navigation, not from your own `pushState` call.
- **Reading `location.search` once and caching it in a variable.** Because `location` is live, a cached copy goes stale the instant the URL changes (by your code or by back/forward). Always re-read `new URLSearchParams(location.search)` at the moment you need it, or subscribe to `popstate` to know when to re-read.
- **Writing `color=all` into the URL instead of omitting the param.** Every parameter you don't strictly need degrades shareability and readability (lesson 5 goes deep on canonical serialization) — delete params that represent the default state rather than writing them out.

## Terms used

- **`window.location`** — a live browser object reflecting the current URL; reading it always returns the up-to-date address, including after navigation.
- **`URLSearchParams`** — a built-in JS class that parses a query string into a map-like object (`.get`, `.set`, `.has`, `.delete`, `.toString`) and handles percent-encoding automatically.
- **`encodeURIComponent`** — a function that percent-escapes a single string for safe use as one URL component (a query value, a path segment); the correct low-level tool when you're not using `URLSearchParams`.
- **`encodeURI`** — a sibling function that escapes a *whole URL*, deliberately leaving structural characters (`&`, `=`, `?`, `#`, `/`) unescaped; wrong tool for encoding a single query value.
- **`history.pushState()` / `history.replaceState()`** — History API methods that change the address bar and `location` without a page reload or network request; covered in depth next lesson.
- **The full-reload trap** — the bug of assigning to `location.href`/`.search`/`.pathname` (or calling `.assign()`/`.replace()`) when you meant to silently update app state, causing an unwanted full page navigation.
- **`popstate` event** — fires on the `window` when the user navigates via back/forward (or programmatic `history.back()`/`.forward()`); does *not* fire when your own code calls `pushState`/`replaceState`.
- **The paste test** — from lesson 1: copy the current URL into a new tab; if the view doesn't reconstruct, some state isn't actually living in the URL.

## Going deeper

- MDN's `URLSearchParams` reference documents every method (`getAll`, `append`, `sort`, iteration) beyond the four used here — worth a skim once this lesson's pattern feels automatic.
- MDN's `encodeURIComponent` vs `encodeURI` page is the canonical explanation of which characters each one escapes and why they exist as two separate functions.
- The `URL` constructor (`new URL(location.href)`) is an alternative to reading `location` piecemeal — it gives you `.searchParams` pre-parsed as a `URLSearchParams` instance, and is especially handy when parsing a URL string that *isn't* the current page's (e.g. one coming from an API response or a link you're about to render).
- Next lesson goes deep on `pushState` vs `replaceState` — when each is correct, what their arguments actually do, and how `popstate` closes the loop for back/forward.

## Check yourself

1. What specifically goes wrong if you write `location.search = params.toString()` instead of using `history.pushState`?
2. Why is `URLSearchParams` preferred over building a query string with template literals?
3. After calling `history.pushState(null, '', newUrl)`, does your UI update automatically? Why or why not?
4. What's the difference between `encodeURIComponent` and `encodeURI`, and which one should you reach for when encoding a single query value?
5. Why should `setFilter('all')` delete the `color` param instead of setting it to the literal string `"all"`?

<details><summary>Answers</summary>

1. It triggers a full page navigation — the browser treats it like typing a new address and hitting Enter, causing a document reload, a new network request, loss of all in-memory JS state, and a visible flash. `pushState`/`replaceState` change the URL silently with no reload.
2. Template literals require you to manually and correctly call `encodeURIComponent` on every value, and it's easy to forget or misapply — a value containing `&`, `#`, `+`, or spaces will corrupt the query string. `URLSearchParams` encodes automatically on `.set()` and decodes automatically on `.get()`, so this class of bug can't occur.
3. No. `pushState`/`replaceState` only change the address bar and `location`; they don't re-run your render logic. You must call your own render/update function right after, or read the new URL state on the next tick. Only the browser-driven `popstate` event (fired on back/forward) is something you can subscribe to for automatic reaction — and even then, you supply the handler.
4. `encodeURIComponent` escapes everything unsafe in a single component, including `&`, `=`, and `#`. `encodeURI` escapes a whole URL and deliberately leaves structural characters like `&`, `=`, `?`, `#`, `/` untouched. For a single query value, use `encodeURIComponent` (or better, let `URLSearchParams` do it) — using `encodeURI` on a value would under-encode it and could corrupt the surrounding query string.
5. Writing `color=all` bakes a no-op default into every shared/bookmarked URL, making links longer and noisier than necessary and creating two URLs (`/products` and `/products?color=all`) that represent the same view — bad for canonicalization, caching, and readability. Omitting params that equal the default keeps the URL minimal and unambiguous.

</details>

## TL;DR

- `window.location` is always live — read `location.search`/`.pathname`/`.hash` fresh each time, never cache them.
- Parse and mutate query strings with `URLSearchParams`, not template literals — it handles percent-encoding for you.
- `encodeURIComponent` escapes one component; `encodeURI` escapes a whole URL and leaves `&`/`=`/`#` alone — don't swap them.
- Never assign to `location.href`/`.search`/`.pathname` for a state update — that's the full-reload trap: real navigation, reload, lost state.
- Use `history.pushState()`/`replaceState()` to change the URL silently, with no network request (full mechanics next lesson).
- `pushState` does not re-render your UI — call your own render function right after, and listen for `popstate` to catch back/forward.
- `params.toString()` never includes the leading `?` — add it yourself, and only when the query string is non-empty.
- Omit query params that equal the default state instead of writing them out literally.
- Verify every write with the paste test: copy the URL to a new tab and confirm the view reconstructs itself.
