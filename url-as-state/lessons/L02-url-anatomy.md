# Anatomy of a URL: Path, Query, and Hash
> A URL is a small, ordered filing system — origin, path, query, and hash each hold a different kind of state, by convention rather than by force.

**Tier:** 2/10 - Anatomy of a URL: Path, Query, and Hash | **Lesson handle:** `url-anatomy`

## Intuition

Picture a mailing address. The country and city get you to the right building — that's the **origin**. The street and unit number get you to the right door — that's the **path**. A note taped to the door saying "leave with the doorman, ring twice" is extra instruction that doesn't change which door you're at — that's the **query**. And a sticky note you leave for yourself on your own doorknob, one nobody at the post office ever reads, is the **hash**.

Nobody enforces this layout. A URL is just a string with delimiter characters (`://`, `/`, `?`, `&`, `#`) that browsers, servers, and routers have all agreed to interpret the same way. The moment you understand which piece of the address does what — and, just as important, which pieces a server ever gets to see — you stop treating "I'll just shove it in the URL somewhere" as one decision and start treating it as four different decisions with four different consequences.

This lesson is purely about the map. You're not writing state to the URL yet (that's Lesson 3) and you're not weighing query-vs-path tradeoffs yet (that's Lesson 5). Right now the goal is narrower: given any URL, be able to point at each substring and say what it's for and who reads it.

## What's actually happening

A URL (technically a URI in the "locator" flavor) breaks down into five parts, in this order, left to right:

```
https://shop.example.com:8443/products/42?color=red&size=m#reviews
└─┬──┘   └────────┬────────┘└──┬──┘ └──────┬───────┘└──────┬──────┘ └───┬───┘
scheme          host        port    path            query           fragment
        └──────────────────────────┘
                  origin
```

- **Scheme** (`https`) — the protocol. Almost always `http`/`https` for web apps; occasionally `mailto`, `tel`, or a custom app scheme.
- **Host** (`shop.example.com`) — the domain. Combined with scheme (and port, if non-default) this trio is the **origin** — the unit the browser uses for security boundaries like CORS and cookies. You basically never touch the origin for state; it identifies *which app*, not *which screen*.
- **Path** (`/products/42`) — a sequence of segments, conventionally naming a *resource* or *place in a hierarchy*. Think of it as "which page/thing."
- **Query** (`?color=red&size=m`) — a flat-ish set of key-value pairs, conventionally naming *modifiers or filters on that resource*. Think of it as "how do you want that thing sliced."
- **Fragment / hash** (`#reviews`) — a client-only pointer, conventionally naming *a location within the already-loaded page*, or (in older single-page apps) an entire client-side route.

The load-bearing fact that makes this more than pedantry: **the fragment never leaves the browser.** When your browser sends an HTTP request, it sends scheme-implied port, host, path, and query — the fragment is stripped before the request ever hits the wire. Servers cannot see it, server logs never contain it, and analytics tools that read from server logs are blind to it. This single fact is why the hash historically became the hiding place for "client-only" state, and why hash-based routing was the original trick single-page apps used before the History API existed (you'll meet the History API properly in Lesson 4).

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    Note over B: URL: /products/42?color=red#reviews
    B->>S: GET /products/42?color=red HTTP/1.1
    Note over S: Server sees path + query only
    S-->>B: 200 OK (HTML/JSON)
    Note over B: Browser applies #reviews itself<br/>(scroll to element, or SPA route)
```
**The fragment is a browser-only instruction — it's never transmitted, so servers can't log it, redirect on it, or render from it.**

A second load-bearing fact: query parameters have **no guaranteed order or uniqueness**. `?a=1&b=2` and `?b=2&a=1` are the same information in different encodings, and `?tag=x&tag=y` is technically legal (a repeated key — how you interpret that as "array" or "last one wins" is entirely up to your own parsing code, not a URL rule). The query string is not a data structure with a schema; it's a flat text convention. Contrast that with the path, where order is everything — `/products/42` and `/42/products` are different addresses, full stop.

A third fact worth internalizing early: everything after `?` and `#` is *conventionally* structured but not *actually* enforced by any browser. You could put `?abc123xyz` with no `=` sign in it, or put `/products/red/m/42` and parse it as filters yourself. The browser does not care. The structure exists because HTTP frameworks, routers, and other developers expect it — it's a social contract, not physics. That's exactly why Lesson 5 exists: someone has to decide the contract for your app.

> **Common misconception:** "The hash is for anchor links, so it's basically dead weight for URL-as-state work." Anchor scrolling (`#reviews` jumping to an element with `id="reviews"`) is the *original* use, but it's not the *only* one. Because it's invisible to the server and doesn't trigger a page reload when changed via JavaScript, older SPA routers (and some embed/widget use cases today) deliberately repurpose it to store client-side route state — you'll see `#/dashboard/settings` in the wild. It's a legitimate, if now less common, compartment — not dead weight, just a different owner (client-only) than path or query (server-visible).

## The workflow (copy this)

A repeatable way to read *any* URL you encounter, in order:

1. **Find the origin.** Everything up through the host (and port, if present) — stop there mentally. This is "which application," not state you'll ever manipulate for view state.
2. **Split off the fragment first.** Find the first `#` (if any). Everything after it, to the end of the string, is the fragment — and it's the one chunk guaranteed invisible to the server. Strip it off and set it aside.
3. **Split off the query next.** In what remains, find the first `?` (if any). Everything after it is the query string. Split that on `&` to get individual `key=value` pairs (or bare flags with no `=`).
4. **What's left is the path.** Split it on `/` to get ordered segments. Note whether any segment looks like an identifier (numeric ID, slug) versus a literal route word (`products`, `settings`).
5. **Ask "who's the reader?" for each compartment** — path and query are sent to the server on every navigation and every fetch that reuses the URL; the fragment is read only by the browser/JS. This single question is the practical payoff of the whole exercise, and it's the question you'll lean on constantly in later lessons when deciding where new state should live.
6. **Ask "is this identity or is this a modifier?"** for path vs. query specifically — segments that name *what thing* you're looking at belong in the path; parameters that say *how to view/filter/sort* that thing belong in the query. This is a rule of thumb here, not a hard boundary — Lesson 5 covers the real decision procedure.

```mermaid
flowchart TD
    A["Full URL string"] --> B{"Contains '#'?"}
    B -->|yes| C["Fragment = everything after first #<br/>(browser-only, never sent to server)"]
    B -->|no| D["No fragment"]
    C --> E["Remainder = URL minus fragment"]
    D --> E
    E --> F{"Contains '?'?"}
    F -->|yes| G["Query = everything after first ?<br/>split on & then ="]
    F -->|no| H["No query"]
    G --> I["Remainder = URL minus query"]
    H --> I
    I --> J["Path = segments split on '/'<br/>(after scheme://host:port)"]
```
**Parse right-to-left mentally — fragment out, then query out, and whatever's left is the path.**

## Produce the artifact

Take this one real-feeling URL and decompose it completely, by hand, no library:

```
https://app.example.com/workspaces/acme/reports/quarterly?range=90d&compare=true&tag=eu&tag=us#section-revenue
```

Write out, for yourself, a table like this before reading the answer:

| Compartment | Value | Sent to server? |
|---|---|---|
| Scheme | ? | ? |
| Origin | ? | ? |
| Path segments | ? | ? |
| Query pairs | ? | ? |
| Fragment | ? | ? |

<details><summary>Worked answer</summary>

| Compartment | Value | Sent to server? |
|---|---|---|
| Scheme | `https` | n/a (protocol) |
| Origin | `https://app.example.com` | Yes — determines which server/app handles it |
| Path segments | `workspaces`, `acme`, `reports`, `quarterly` | Yes — sent on every request |
| Query pairs | `range=90d`, `compare=true`, `tag=eu`, `tag=us` (repeated key `tag`) | Yes — sent on every request |
| Fragment | `section-revenue` | **No** — stripped before the request leaves the browser |

Reading the path as a sentence: "in workspace `acme`, show the `quarterly` report" — two identifiers (`acme`, `quarterly`) sitting inside two literal route words (`workspaces`, `reports`). Reading the query: "with a 90-day range, comparison mode on, filtered to tags `eu` and `us`" — all modifiers on the report you already identified via the path. The fragment says "and once you're there, scroll to the revenue section" — purely a browser instruction, something a client-rendered report page might use to jump straight to a chart.

Notice the repeated `tag=eu&tag=us` — your app has to *decide* that repeated keys mean "array," because the URL spec doesn't decide that for you. That decision point is exactly what Lesson 5 covers.
</details>

Now do the same decomposition on a URL from an app you actually use daily (your calendar, your email client, a shopping site) and check: does the path look like *identity* and the query like *modifiers*, or has the app blurred the line? Blurred lines aren't wrong — GitHub, for instance, puts pagination in the query but branch names in the path — but you should be able to say *why* for each one.

## Pitfalls

- **Assuming the fragment reaches the server.** If you build a "shareable link" feature and stash state in the hash, a server-rendered page (SSR, email link previews, server-side analytics) will never see it. Fine for pure client state; broken if you needed the server to know.
- **Treating query key order as meaningful.** Some hand-rolled parsers accidentally depend on `a` coming before `b`. Don't build logic that assumes an order the spec doesn't guarantee.
- **Forgetting repeated keys are legal.** `?tag=eu&tag=us` will silently become just `"us"` if you naively do `params.get('tag')` instead of `params.getAll('tag')` (you'll use these APIs concretely in Lesson 3) — a common source of "why did my filter lose half its values" bugs.
- **Confusing "port" with "path."** `:8443` right after the host is the port, not the start of the path — easy to misread when scanning quickly, especially since some URLs (default ports 80/443) never show a port at all, making it feel unfamiliar when one appears.
- **Assuming case-insensitivity everywhere.** The host is case-insensitive; the path and query generally are *not* (`/Products` and `/products` can be different routes, `?Color=red` and `?color=red` are different keys) — this depends on server/router configuration, not the URL spec, but don't assume free case-insensitivity.
- **Thinking the four compartments are the only structure.** There's also `user:pass@host` (userinfo, essentially obsolete/dangerous for web apps) and the port. You won't use these for state, but seeing `user:pass@host` in a URL should register as a red flag, not a mystery.

## Terms used

- **Origin** — scheme + host + port combined; the unit browsers use for security boundaries (same-origin policy, cookies, CORS). Not typically state you manipulate.
- **Path** — the `/`-delimited segments between the origin and the `?` or `#`; conventionally identifies *what resource* you're looking at.
- **Query string** — the `key=value&key=value` text after `?`; conventionally holds *modifiers* on the resource. Individually, each `key=value` is a **query parameter**.
- **Fragment / hash** — the text after `#`; browser-only, never sent in HTTP requests. Historically used for in-page anchors and, separately, for client-side-only routing.
- **URI vs. URL** — a URI is the general concept of "a string that identifies a resource"; a URL is a URI that also tells you *how to locate/access* it (via scheme). In everyday web dev conversation people say "URL" for both; you don't need to police this distinction, just recognize the terms are related, not opposites.
- **Segment** — one `/`-delimited piece of the path (e.g., `products` and `42` are two segments in `/products/42`).

## Going deeper

- The formal grammar lives in [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986) if you ever want the exact, pedantic rules for what characters are legal where — useful the day you hit a genuinely weird encoding bug, not required reading otherwise.
- MDN's "What is a URL?" is the practical, browser-focused version of the same material and a good place to double check any specific character-encoding question as it comes up.
- Worth noticing in the wild: some routers use a `:` prefix for path parameters in their own config syntax (e.g., `/products/:id`) — that colon is a *routing library's* notation for "this segment is a variable," not part of the actual URL a browser sends. Don't confuse the two.

## Check yourself

1. Given `https://site.com/a/b?x=1#y`, which parts does the server receive when the browser makes its request?
2. Why can't a server-side analytics pipeline that only reads access logs ever tell you what fragment a visitor had in their URL?
3. Is `/blog/2024/my-post` "identity" or "modifier" state, conventionally? What about `?sort=newest` on a listing page?
4. What happens if you call a naive `params.get('color')` on a query string containing `?color=red&color=blue`?
5. True or false: query parameter order is guaranteed and meaningful, the same way path segment order is.

<details><summary>Answers</summary>

1. Everything except the fragment: scheme `https`, host `site.com`, path `/a/b`, and query `x=1`. The `#y` fragment is stripped by the browser before the request is sent.
2. Because the fragment is never transmitted in the HTTP request — it's purely a browser/JS-side concept, so it can't appear in any server access log, no matter how detailed that log is.
3. `/blog/2024/my-post` is identity — it names *which post*. `?sort=newest` is a modifier — it says how to arrange a listing, not which listing.
4. It returns only the first match, `"red"` — silently dropping `"blue"`. `getAll('color')` is needed to retrieve both.
5. False. Path segment order is meaningful and fixed (`/a/b` ≠ `/b/a`); query parameter order is not guaranteed or semantically meaningful by spec, even though most parsers happen to preserve insertion order in practice.
</details>

## TL;DR

- A URL splits into **origin** (scheme + host + port — app identity, not view state), **path** (ordered segments, conventionally *what thing*), **query** (key-value pairs, conventionally *how to view it*), and **fragment** (client-only pointer after `#`).
- The single most important fact: **the fragment never leaves the browser** — servers, access logs, and server-side analytics never see it.
- Path order is meaningful and fixed; query parameter order and uniqueness are *not* guaranteed by the spec — repeated keys like `?tag=eu&tag=us` are legal and up to your code to interpret.
- The path/query split ("identity vs. modifier") is a convention, not a browser-enforced rule — nothing stops you from breaking it, but breaking it without a reason confuses everyone who reads your URLs later.
- Read any URL by peeling from the right: fragment off first, then query, then whatever remains is the path (after origin).
- This lesson is the map only — actually reading/writing this state in JS is Lesson 3; deciding path-vs-query for *your* app's data is Lesson 5.
