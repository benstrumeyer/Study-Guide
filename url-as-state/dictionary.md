# URL as State — Dictionary

## A

**back/forward navigation** — Using the browser's Back and Forward buttons (or equivalent gestures) to move through the history stack. If app state is derived from the URL, back/forward "just works" for free; if state lives only in memory, back/forward does nothing useful or breaks the UI.

**base64 / JSON blob encoding** — Serializing a whole state object to JSON, then base64-encoding it into a single query param (e.g. `?state=eyJmaWx0ZXJzIjp...`). Compact to implement but opaque, hard to read/edit by hand, and not very compressible for long URLs.

**boolean-as-presence param** — Encoding a true/false flag by whether a query key is present at all rather than by its value, e.g. `?archived` means true, absence means false. Saves characters but makes "explicitly false" indistinguishable from "unset" unless you special-case it.

## C

**canonical URL** — The one "correct" URL for a given piece of content or state, used so search engines and links converge on a single address even when multiple URLs could render the same page (e.g. with vs. without trailing params).

**canonicalization** — The process of normalizing a URL into its canonical form — sorting query params, stripping defaults, fixing casing — so equivalent states always produce byte-identical URLs.

**client-side router** — The in-app library (e.g. React Router, Next.js router) that intercepts navigation, matches the URL to a view, and updates the DOM without a full page reload.

**comma-separated values** — Encoding a list inside a single query param by joining items with commas, e.g. `?tags=red,blue,green`. Compact but requires escaping if list items can themselves contain commas.

## D

**debounced URL write** — Delaying a `history.pushState`/`replaceState` call until user input (typing, dragging a slider) pauses briefly, so the URL updates once per "settled" value instead of on every keystroke — avoids flooding the history stack or triggering excessive re-renders.

**deep link** — A URL that points directly into a specific state of an app (a particular tab, filter, or record) rather than just its root — landing there should reproduce that exact view without extra clicks.

**derived state** — State that is computed from the URL (or other source of truth) rather than stored independently — e.g. a filtered list computed from `location.search` on every render, instead of kept in its own variable that could drift out of sync.

**deserialization** — Parsing URL strings (query params, path segments, hash) back into typed application state — the reverse of serialization.

**default value / fallback** — The value a piece of state takes when its URL param is absent. Good practice is to omit params matching the default from the URL, keeping links shorter and canonical.

## E

**encodeURIComponent** — The JavaScript built-in function that percent-encodes a string so it's safe to embed as a single query param or path segment value (escaping characters like `&`, `=`, `/`, spaces).

**ephemeral state** — State that's fine to lose on refresh or when navigating away — hover states, an open dropdown mid-interaction, unsaved draft text — and therefore deliberately kept out of the URL.

## F

**feedback loop (URL↔state↔URL)** — The hazard where component state writes to the URL, which triggers a listener that writes back to component state, which writes to the URL again — potentially looping or causing redundant renders/history entries if not guarded (e.g. by comparing before writing).

**fragment / hash** — The part of a URL after `#`, originally meant for in-page anchors but commonly repurposed by SPAs to store client-only state (e.g. `#/tab=settings`) because changing it doesn't trigger a server request.

**full-page reload trap** — The bug where a link or form submission that should update state via the client-side router instead causes the browser to do a real network navigation, losing in-memory state and re-downloading the whole app.

## H

**hashchange event** — The browser event fired when the URL fragment (`location.hash`) changes, used by hash-based routers to react to navigation.

**history API** — The set of browser APIs (`pushState`, `replaceState`, `history.state`, `popstate`) that let JavaScript manipulate the URL and navigation history without a full page load.

**history.pushState** — A History API call that adds a new entry to the browser's history stack and changes the URL, without reloading the page — used when the change represents a genuinely new, back-button-worthy state (e.g. navigating to a new record).

**history.replaceState** — A History API call that overwrites the current history entry's URL in place, without adding a new one — used for state changes that shouldn't clutter the back stack (e.g. syncing a debounced search box).

**history stack / entry** — The browser's ordered list of visited URLs (each an "entry") within the current tab, which Back/Forward step through; `pushState` adds an entry, `replaceState` mutates the current one.

**history state object** — The arbitrary JS object attached to a history entry via `pushState`/`replaceState`'s second argument (or `history.state`), retrievable on `popstate` — lets you stash extra state alongside the URL that doesn't need to appear in it.

**host** — The domain name or IP address portion of a URL (e.g. `example.com`), identifying which server to connect to.

**hydration** — The client-side process, in server-rendered apps, of attaching JavaScript event handlers and reactive state to HTML that was already rendered on the server, making the static markup interactive.

**hydration mismatch** — An error/warning that occurs when the HTML the server rendered doesn't match what the client would render on hydration — a common cause is state derived differently on server vs. client from the same URL (e.g. a param parsed with different defaults).

## L

**loader (Remix / React Router)** — A route-level function that runs before a route renders, typically reading the URL's params/search params and fetching the data needed to render that state — ties data-fetching directly to URL-derived state.

**location.hash** — The `window.location` property holding the URL's fragment, including the leading `#`.

**location.href** — The `window.location` property holding the entire current URL as a string.

**location.pathname** — The `window.location` property holding just the path portion of the URL (e.g. `/jobs/42`), without domain, query, or hash.

**location.search** — The `window.location` property holding the query string portion of the URL, including the leading `?`.

## M

**merge vs. clobber params** — The choice, when updating one query param, between preserving all other existing params (merge) or replacing the entire query string (clobber). Merging is usually correct — otherwise updating a filter can silently wipe an unrelated sort or page param.

**modal-as-param** — Representing an open modal/dialog as a query param on the current route (e.g. `?modal=confirm-delete`) rather than a distinct route — keeps the underlying page's URL structure while still making the modal state linkable/back-button-able.

**modal-as-route** — Representing an open modal/dialog as its own route (e.g. `/photos/42` overlaying `/photos`) so it has a dedicated, shareable URL and closing it is a real back-navigation.

## N

**not-found / stale-link handling** — The behavior when a URL encodes state that no longer exists or never existed (a deleted record's id, an invalid filter value) — deciding whether to show a 404/empty state, fall back to a default, or redirect, rather than crashing or silently misrendering.

**nuqs** — A popular React library ("Next useSearchParams") providing typed, serialization-aware hooks for reading and writing URL query-string state, with built-in debouncing, history mode (push vs. replace) and framework adapters.

## O

**origin** — The combination of scheme, host, and port that defines a security/isolation boundary for a URL (e.g. `https://example.com:443`); two URLs share an origin only if all three match.

## P

**pagination params** — Query params encoding which "page" or offset/cursor of a list is being viewed (e.g. `?page=3` or `?cursor=abc`), so a specific page of results is directly linkable.

**param versioning / migration** — Handling the fact that a URL's param shape can change between app releases — old bookmarked/shared links may use an outdated schema, so the app needs to detect and migrate (or gracefully degrade) old param formats.

**path segment** — One `/`-delimited piece of a URL's pathname (e.g. in `/jobs/42/edit`, the segments are `jobs`, `42`, `edit`); often used to encode structural/required state like resource type and id.

**pathname** — See location.pathname; the path portion of a URL used for routing to a specific page/resource.

**percent-encoding** — The scheme (also called URL encoding) for representing reserved or non-ASCII characters in a URL as `%` followed by two hex digits (e.g. a space becomes `%20`), so values can safely travel inside a URL's structure.

**popstate event** — The browser event fired when the active history entry changes due to user navigation (Back/Forward, or a script calling `history.back()`/`forward()`/`go()`) — note it does NOT fire for `pushState`/`replaceState` calls themselves.

**port** — The numeric endpoint on the host a URL connects to (e.g. `:8080`); omitted when using the scheme's default (80 for http, 443 for https).

**pushState** — See history.pushState.

## Q

**query parameter** — A single key/value pair within a URL's query string (e.g. `sort` in `?sort=price&page=2`), typically used for optional, non-hierarchical state like filters, sorting, and pagination.

**query string / search** — The part of a URL after `?`, holding a sequence of key/value query parameters; also called "search" in browser APIs (`location.search`).

## R

**repeated-key array param** — Encoding a list by repeating the same query key multiple times (e.g. `?tag=red&tag=blue&tag=green`), which most frameworks and `URLSearchParams.getAll()` parse naturally into an array.

**restorable state** — State captured well enough (in the URL, or URL + minimal server lookup) that reloading the page or opening the link fresh reconstructs the same view the user was looking at.

## S

**saved-view id indirection** — Storing a complex state object server-side (or in local storage) under a short id, and putting only that id in the URL (e.g. `?view=abc123`) — sidesteps URL length limits and lets a "view" be named/shared, at the cost of the URL no longer being self-describing.

**schema validation (zod)** — Using a validation library like Zod to define the expected shape/types of URL-derived state and safely parse untrusted query/param strings into it, rejecting or coercing malformed values instead of trusting them blindly.

**scheme / protocol** — The first part of a URL specifying how to access the resource (e.g. `https`, `http`, `mailto`), followed by `://`.

**scroll restoration** — Returning the page to the scroll position the user was at when they left a view (e.g. via Back navigation), which browsers can do automatically for full navigations but SPAs often must implement manually.

**serialization** — Converting in-memory application state (objects, arrays, dates) into a string form suitable for a URL — the reverse of deserialization.

**shareable URL** — A URL that, when sent to someone else (or opened in an incognito window), reproduces the same meaningful view — implies state isn't hidden in memory, cookies, or local storage that only the original user has.

**single source of truth** — The design principle, central to "URL as state," of picking one place (the URL) as authoritative for a piece of state, with everything else (component state, UI) derived from it — avoiding two places that can silently disagree.

**sort param** — A query param encoding the current sort field/direction of a list (e.g. `?sort=-price`), making a specific ordering linkable.

**SSR (server-side rendering)** — Rendering a page's HTML on the server (often reading the request URL to determine initial state) before sending it to the browser, rather than rendering an empty shell and building the DOM client-side.

**state compression** — Shrinking serialized state before putting it in a URL (e.g. shorter key names, binary packing, or a compression algorithm) to stay under length limits or keep links tidy, at the cost of readability.

**stale-link handling** — See not-found / stale-link handling.

## T

**tab state** — Which tab of a tabbed interface is active, represented as a URL param or path segment so a specific tab is directly linkable and survives refresh.

**tracking parameters (utm)** — Query params like `utm_source`, `utm_campaign` appended by marketing tools to track link origin; not application state, but something URL-as-state code must tolerate/ignore rather than choke on or strip incorrectly.

**two-way binding hazard** — The general risk category of syncing two pieces of state bidirectionally (URL and component state) without care — updates from either side can fight, loop, or drop each other's changes if not carefully ordered/guarded.

## U

**URL (Uniform Resource Locator)** — The full address string identifying a resource and how to retrieve it, composed of scheme, host, optional port, pathname, optional query string, and optional fragment.

**URLSearchParams** — The built-in JavaScript API for parsing, reading, and constructing a URL's query string as key/value pairs, without manual string splitting or encoding.

**useSearchParams** — A React hook (from React Router, Next.js, or similar) that exposes the current URL's query parameters as reactive state and provides a setter that updates the URL, typically wrapping `history.pushState`/`replaceState`.

## W

**window.location** — The browser object representing the current document's URL, exposing properties like `pathname`, `search`, `hash`, `href`, and methods to navigate.

**wizard step state** — Which step of a multi-step flow (signup wizard, checkout) is active, encoded in the URL (path segment or param) so a specific step is directly linkable, resumable, and back-button-navigable.

## U (cont.)

**URL length limit** — The practical ceiling (browser- and server-dependent, commonly cited around 2000 characters for broad compatibility) on how long a URL can be before it's truncated or rejected — a constraint on how much state can live directly in the URL versus needing indirection like a saved-view id.
