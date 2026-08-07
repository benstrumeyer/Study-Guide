---
title: "URL as State — Every Screen a Pasteable Link: CONCEPTS Ladder"
tags: [url-as-state, routing, state-management, frontend, ssr, study-guide]
---

# URL as State — Every Screen a Pasteable Link

Most apps keep the interesting state in memory: which tab is open, which filters are applied, how the list is sorted, which modal is showing, what page of results you are on. Reload the page and it all vanishes. Send a teammate a link and they see the default view, not the one you were looking at. This ladder is about the opposite discipline — treating the **URL as the source of truth for view state**, so that every meaningful screen the user can reach has an address. The paste test governs the whole climb: if you copy the URL, open it in a fresh tab, and do not land on the exact same view, the state was in the wrong place. We start from what a URL even is and end at architecting an entire app where every screen is a shareable, bookmarkable, back-button-correct, server-restorable link.

---

## Rung 1 — [Beginner] Why the URL Is State

**Cluster: The reframe (URL as a serializable snapshot of the view); the paste test; ephemeral in-memory state vs. addressable state; what belongs in the URL vs. what does not; shareable, bookmarkable, restorable**

The default habit is to store view state in component memory — a `useState`, a class field, a store. That state is invisible, unshareable, and gone on reload. The reframe at the heart of this whole topic: the URL is itself a piece of application state — a short, serializable string that fully describes *what the user is looking at*. When the view is derived from the URL, three properties come for free. **Shareable:** copy the address, send it, the recipient sees your exact view. **Bookmarkable:** save it, return next week, land in the same place. **Restorable:** reload, and nothing is lost because the state was never only in memory.

The governing question at every later rung is a sorting decision: *does this piece of state define what the user is looking at?* Filters, the active tab, sort order, the current page, the open item — yes, those define the view and belong in the URL. A half-typed value in a text input, a hover state, a transient "toast is showing" flag, a password — no, those are ephemeral or secret and stay in memory. The test that never lies: copy the URL, paste it into a fresh incognito tab. Whatever survives *should* survive; whatever is lost *should not have mattered*.

**Handle:** The URL is the one piece of state you can paste into a chat window. If a view can't survive being pasted, its state is in the wrong place.

---

## Rung 2 — [Beginner] Anatomy of a URL: Path, Query, and Hash

**Cluster: origin (scheme + host + port); pathname and path segments; the query string (`?key=value&...`); the fragment/hash (`#...`); `URLSearchParams`; what each part is conventionally for**

Before you can put state into a URL you need to know the URL's compartments. A full address like `https://shop.example.com:443/products/shoes?color=red&size=10#reviews` breaks into: the **origin** (`https://shop.example.com:443` — scheme, host, and port; the security boundary), the **pathname** (`/products/shoes` — a hierarchy of slash-separated **segments**), the **query string** (`?color=red&size=10` — an unordered bag of key/value pairs, the "search"), and the **fragment** or **hash** (`#reviews` — a pointer within the page, never sent to the server).

Each compartment has a conventional job. The **path** names *what resource you are looking at* — it reads like a folder hierarchy and is the canonical identity of the page. The **query** carries *modifiers to that view* — filters, sort, pagination — orthogonal knobs that do not change which resource you are on. The **hash** historically scrolls to an anchor and, uniquely, is client-only. The `URLSearchParams` object is the standard tool for reading and building the query string without hand-parsing `&` and `=`: `new URLSearchParams('color=red&size=10').get('color')` returns `'red'`. Knowing which compartment a given piece of state belongs in is the design skill Rung 5 formalizes.

**Handle:** Origin = *who and where*, path = *what*, query = *how you're viewing it*, hash = *where on the page*. Four compartments, four jobs.

---

## Rung 3 — [Novice] Reading and Writing URL State by Hand

**Cluster: `window.location` (`.pathname`, `.search`, `.hash`, `.href`); `URLSearchParams` parse/stringify; `encodeURIComponent` / percent-encoding; reading a param on load; writing a param without a full page reload; the naive `location.search = ...` reload trap**

Strip away the framework and work with the platform directly. `window.location` exposes the live current URL: `location.pathname`, `location.search` (the `?...` part, including the `?`), `location.hash`, and `location.href` (the whole thing). To *read* a filter on page load you parse the search string: `new URLSearchParams(location.search).get('sort')`. To *build* a new query you mutate a `URLSearchParams` instance and call `.toString()`.

Two traps appear immediately. First, **encoding**: values placed in a URL must be percent-encoded so that spaces, `&`, `=`, `#`, and non-ASCII characters do not corrupt the structure — `encodeURIComponent('a&b')` yields `a%26b`. `URLSearchParams` encodes for you when you use `.set()`/`.toString()`, which is exactly why you should prefer it over string concatenation. Second, **the reload trap**: assigning to `location.search` or `location.href` triggers a full-page navigation and reload — fine for a hard link, fatal for a filter toggle that should update in place. Updating the URL *without* reloading is the job of the History API, which is Rung 4. This rung is the manual foundation every router is built on top of.

**Handle:** `URLSearchParams` is your read/write head for the query; `encodeURIComponent` is the seatbelt. Touch `location.href =` and the page reloads out from under you.

---

## Rung 4 — [Novice] pushState vs. replaceState and the Back Button

**Cluster: the History API; `history.pushState(state, '', url)` adds an entry; `history.replaceState(...)` mutates the current entry; the `popstate` event; the history state object; when a change deserves a new entry vs. an in-place edit; back/forward correctness**

The History API is how you change the address bar without a reload. `history.pushState(stateObj, '', newUrl)` **adds a new entry** to the browser's history stack and updates the URL — the page does not reload, but the back button will now step back to the previous URL. `history.replaceState(stateObj, '', newUrl)` **overwrites the current entry** instead — the URL changes but no new back-stack entry is created, so the back button skips over it. Neither fires a navigation; both just edit history.

Choosing between them *is* back-button design. A change the user would expect to "undo" with the back button deserves a `pushState`: navigating to a new item, opening a modal they'd want to dismiss with Back, moving to the next wizard step. A change that is a minor refinement of the current view should `replaceState`: every keystroke of a search-as-you-type filter (you do not want 12 back-presses to escape a search box), toggling a checkbox, normalizing a param. Get this wrong and the back button either does nothing useful (everything replaced) or becomes a swamp (every keystroke pushed). The **`popstate` event** fires when the user hits back/forward, handing you the `state` object you stored — that is your cue to re-render the view to match the URL the browser just restored.

**Handle:** `pushState` = a new footprint the back button can retrace; `replaceState` = wipe the current footprint and stamp a new one. One history entry per thing the user would want to *undo*.

---

## Rung 5 — [Intermediate] Serialization: Query Params vs. Path Segments

**Cluster: where state goes (path for canonical resource identity, query for orthogonal view modifiers); serializing arrays, booleans, and nested objects; repeated keys vs. comma-separated vs. encoded blob; flat readable keys vs. opaque base64; presence-as-true boolean convention; ordering and canonical form**

Now the central design decision: given a piece of state, *which compartment and what encoding?* The heuristic from Rung 2, sharpened: put state in the **path** when it identifies the resource and is hierarchical and canonical — `/orgs/acme/projects/42`. Put state in the **query** when it is an orthogonal modifier that can combine freely with others and has a sensible default — `?status=open&sort=due&page=3`. A filter is not a resource; it is a lens on one, so it is a query param.

Then: how do you encode non-string state? A **boolean** is cleanest as presence (`?archived` or `?archived=1`) rather than the ambiguous string `"false"`, which is truthy. An **array** has three common encodings — repeated keys (`?tag=a&tag=b`, which `URLSearchParams.getAll()` reads natively), comma-joined (`?tags=a,b`, compact and readable), or a JSON-plus-encode blob for anything nested. Prefer flat, human-readable keys whenever the state is simple — a readable URL is a debuggable, hand-editable, trustworthy URL. Reach for an opaque **base64/JSON blob** only when the state is genuinely complex (a whole saved-view config) and readability is a lost cause anyway. Finally, decide a **canonical form**: consistent key order and omitting params equal to their default keeps URLs stable, cache-friendly, and comparable — two identical views should produce two identical URLs.

**Handle:** Path names the *thing*; query tunes the *view*. Readable flat keys until the state is too gnarly to read — then and only then, a blob.

---

## Rung 6 — [Intermediate] Syncing URL and Component State Without Loops

**Cluster: the two-way binding hazard; the URL→state→URL feedback loop; single source of truth (derive-from-URL vs. mirror-into-URL); `useSearchParams` and router hooks; effect discipline; debouncing high-frequency writes; avoiding redundant history entries**

The moment you try to keep a component's state and the URL in sync, you meet the signature bug of this whole topic: the **feedback loop**. A naive wiring reads the URL into state, and separately writes state back to the URL on change; the write updates the URL, which triggers the read, which updates the state, which triggers the write — an infinite ping-pong, or at minimum a flood of junk history entries. The cure is to pick **one source of truth** and stop treating the two as peers.

The cleanest model is **derive-from-URL**: the URL is the single source of truth, and component state is just a *read* of it (via a hook like React Router / Next.js `useSearchParams`, or your own `popstate` subscription). User actions do not `setState`; they push a new URL, and the view re-derives. There is no loop because state never writes back to the URL — it only reads. When you genuinely must mirror local state into the URL (for example, a text input that owns its value for responsiveness), you break the loop with guards: write to the URL only when the value *actually differs* from what the URL already holds, and **debounce** high-frequency writes so a fast typist does not spawn a hundred `replaceState` calls. Effect discipline matters — an effect that writes the URL must not also be the thing that fires on the URL changing, or you have rebuilt the loop by hand.

**Handle:** Don't marry two sources of truth — crown one. Let the URL rule and the component merely read it, and the infinite loop has nowhere to start.

---

## Rung 7 — [Advanced] The Full Vocabulary of Screen State in the URL

**Cluster: systematically encoding tabs, sort, pagination, selected item, expanded rows, drawers, and wizard steps; modal-as-route vs. modal-as-param; which interactions push a history entry vs. replace; composing many independent state slices in one query; the "every meaningful state is a link" standard**

With the mechanics solid, this rung is about *coverage* — auditing every interactive surface and giving each an address. The working vocabulary: the **active tab** (`?tab=activity`), **sort** (`?sort=-created`), **pagination** (`?page=3` or cursor), the **selected item** (path segment `/inbox/msg-88` or param), **expanded/collapsed rows**, an open **drawer or panel**, and the current **step of a wizard**. And the one people most often leave out of the URL — **modals**. A modal is a view state like any other: an "edit user" dialog deep-linkable as `/users/42/edit` (modal-as-route, better when it has its own canonical content) or as `?modal=edit-user&id=42` (modal-as-param, lighter for ephemeral dialogs). Either way, a shared link should open straight into the modal, and Back should close it.

Coverage forces two judgment calls per surface, both drawing on Rung 4. **Push or replace?** Opening a modal, switching to a genuinely different item, or advancing a wizard step is `pushState` (Back should reverse it). Re-sorting, paginating, or refining a filter is usually `replaceState` (Back should leave the whole list view, not step through every sort you tried). **One slice or many?** Several independent controls coexist in one query string, so every writer must *merge* into the existing params, never clobber them — toggling the sort must not wipe the active filters. The standard you are holding the app to: there is no meaningful screen a user can reach that they cannot also reach by pasting a link.

**Handle:** Every knob, tab, page, and modal gets an address. Ask two questions per knob — *does Back undo it?* (push vs. replace) and *did I preserve the other knobs?* (merge, never clobber).

---

## Rung 8 — [Advanced] Deep Linking and Restoring Application State

**Cluster: cold-load from a pasted URL; parsing the full state, then fetching what the view needs; validating and applying defaults for missing/partial params; coordinating multiple independent state slices on restore; graceful handling of stale or nonsensical links; loading and empty states during restore**

Putting state *into* the URL is only half the contract; the other half is faithfully rebuilding the view *from* a URL that arrives cold — pasted by a stranger, restored from a bookmark six months old, opened on a different device. **Deep linking** is that restore path. On a cold load there is no prior in-memory state to lean on: you read the entire view specification out of the URL, then *act on it* — fetch the item the path names, apply the filters the query encodes, open the modal the param requests, jump to the right page of results. The view is reconstructed from the address alone.

Robust restore has to survive imperfect input, because URLs are edited by hand, truncated by chat apps, and outlive the data they point to. Every param needs a **default** for when it is absent (`?page` missing → page 1) and a **fallback** for when it is present but invalid (`?sort=banana` → default sort, not a crash). A path pointing at a now-deleted record should land on a clean "not found," not a white screen. When multiple slices restore together — a filtered, sorted, paginated list with one row expanded and a drawer open — they must compose without racing, and the UI needs honest **loading and empty states** while the data the URL implies is still in flight. Done well, a link is a durable, self-contained description of a view that any client can honor.

**Handle:** A pasted link is a set of instructions to a stranger's browser. Read the whole view out of it, fetch what it implies, and default-or-fallback everything that's missing or garbage.

---

## Rung 9 — [Expert] SSR, Hydration, and the URL as the Server's Only Input

**Cluster: on the server the URL is the sole state you have; reading params server-side to render the first paint; framework data loaders (Next.js `searchParams`, Remix / React Router loaders); hydration and the client/server mismatch hazard; canonical URLs and SEO; caching keyed on the URL**

Server-side rendering makes the URL's primacy literal: **on the server there is no `window`, no memory, no prior interaction — the incoming request URL is the entire input.** Everything the first render needs must be readable from the path and query. Frameworks expose exactly that: Next.js hands a route its `params` and `searchParams`; Remix and React Router run a **loader** that receives the request URL and fetches the data the view requires *before* rendering. Because your view state already lives in the URL (Rungs 5–8), SSR becomes almost free — the server reads the same params the client would and produces the correct first paint, filters, sort, page, and all.

The sharp edge is **hydration**. The server renders HTML from the URL; the client then boots and must produce an *identical* first render before attaching interactivity. If the client derives state any differently — reads a param with a different default, consults `localStorage` the server could not see, or uses a value like `Date.now()` — the two renders disagree and React throws a **hydration mismatch**, discarding the server HTML. The discipline that prevents it is the same single-source-of-truth from Rung 6: derive the initial state purely from the URL on *both* sides, so both arrive at the same answer. Two more payoffs of URL-as-state fall out here: **canonical URLs** (one address per view) make pages indexable and de-duplicated for SEO and crawlers, and server/CDN **caching keyed on the full URL** works precisely because the URL fully determines the response.

**Handle:** On the server the URL is *all you get* — so derive the first render from it on both server and client, identically, or hydration tears.

---

## Rung 10 — [Master] Robustness, Validation, and URL-State Architecture

**Cluster: the URL as an untrusted public API; schema validation (e.g. zod) with typed parse-or-default; param versioning and migration; canonicalization and redirect-to-canonical; URL length limits and state compression; tracking-param hygiene (utm) and separating them from view state; build-vs-buy a state-in-URL library (nuqs and peers); architecting an app where every meaningful state is a pasteable link**

At mastery you treat the URL as what it actually is: a **public, user-editable, untrusted API to your view layer**. Anyone can type anything into it, so params get **schema-validated** at the boundary — a zod (or equivalent) schema that parses a raw query into a typed, defaulted, sanitized state object, turning "malformed input" from a runtime crash into a well-defined fallback. Because URLs live forever in bookmarks and shared messages, you plan for **evolution**: version or migrate param shapes so a two-year-old link still resolves (redirect the old form to the new), and **canonicalize** aggressively — strip defaults, order keys, 301/redirect near-duplicates to one true form so caches, analytics, and the back button all see a single address per view.

The remaining judgment is scale and tooling. URLs have practical **length limits** (browsers and servers cap them well below infinity), so genuinely large state (a complex saved dashboard) argues for compression, a short-code indirection, or a saved-view record referenced by id rather than a monster query string. Keep **tracking parameters** (`utm_*`, click ids) rigorously separate from view state — they are analytics noise that must not feed your state model or leak into canonical URLs. And make the **build-vs-buy** call deliberately: hand-rolled `URLSearchParams` plumbing is fine for a few params, but a typed library (nuqs and its peers) earns its keep once you have many slices, want type-safe parsers/serializers, debounced writes, and push/replace control without reinventing Rung 6's loop guards. The capstone is architectural: an app designed so that *every* meaningful screen — filtered, sorted, paginated, modal open, wizard mid-step, server-rendered, back-button-correct — is a single URL you can validate, cache, share, and paste. That is the whole ladder, standing up at once.

**Handle:** The URL is a public API strangers will fuzz — validate it like one, version it like one, canonicalize it like one. When the plumbing outgrows hand-rolled params, buy the typed library and design every screen to be one pasteable, trustworthy link.

---

## The Route Up

| Rung | Name | Lesson |
|------|------|--------|
| 1 | Why the URL Is State | [L01](./lessons/L01-url-is-state.md) |
| 2 | Anatomy of a URL: Path, Query, and Hash | [L02](./lessons/L02-url-anatomy.md) |
| 3 | Reading and Writing URL State by Hand | [L03](./lessons/L03-read-write-url-state.md) |
| 4 | pushState vs. replaceState and the Back Button | [L04](./lessons/L04-pushstate-vs-replacestate.md) |
| 5 | Serialization: Query Params vs. Path Segments | [L05](./lessons/L05-serialization-query-vs-path.md) |
| 6 | Syncing URL and Component State Without Loops | [L06](./lessons/L06-sync-without-loops.md) |
| 7 | The Full Vocabulary of Screen State in the URL | [L07](./lessons/L07-screen-state-vocabulary.md) |
| 8 | Deep Linking and Restoring Application State | [L08](./lessons/L08-deep-linking-restore.md) |
| 9 | SSR, Hydration, and the URL as the Server's Only Input | [L09](./lessons/L09-ssr-hydration-url.md) |
| 10 | Robustness, Validation, and URL-State Architecture | [L10](./lessons/L10-url-state-architecture.md) |

---

*Sources consulted for factual grounding:*
- [MDN: URL](https://developer.mozilla.org/en-US/docs/Web/API/URL)
- [MDN: URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
- [MDN: History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API)
- [MDN: History.pushState()](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState)
- [MDN: Window: popstate event](https://developer.mozilla.org/en-US/docs/Web/API/Window/popstate_event)
- [MDN: encodeURIComponent()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)
- [React Router: useSearchParams](https://reactrouter.com/en/main/hooks/use-search-params)
- [Next.js: searchParams (Pages and App Router docs)](https://nextjs.org/docs/app/api-reference/file-conventions/page)
- [nuqs — type-safe search params state manager](https://nuqs.47ng.com/)
