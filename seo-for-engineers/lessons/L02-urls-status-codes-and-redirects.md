# URLs, Status Codes, and Redirects

> The HTTP response as the crawler-facing API: what every status code does to indexing, the 10-hop redirect limit, soft 404s, and URL design as a stability contract.

**Tier:** Novice
**Lesson handle:** L02-urls-status-codes-and-redirects

## Intuition

You already know that an HTTP status code is a contract between your server and whatever is asking it a question. A browser asks "give me this page," gets a `200`, and renders it. A load balancer asks "are you healthy," gets a `200` or a `503`, and routes traffic accordingly. Status codes are the API your server exposes to every client that speaks HTTP — and that includes Googlebot.

The thing that trips engineers up is that they've spent years treating status codes as a machine-to-machine concern — retries, circuit breakers, cache invalidation — and never had to think about them as carrying long-term, cumulative *meaning* to a client that remembers. Your load balancer doesn't build a mental model of your site over months of `200`s and `301`s. A browser doesn't either. Googlebot does. Every status code you return is a data point that gets folded into an evolving belief about whether a URL exists, where it lives now, and whether it's safe to keep showing to people. Return `200` for a broken page a hundred times and Google doesn't shrug it off as "well, the API said 200" — it builds a model of your site as flaky and error-prone, and that model has consequences for how often it bothers to come back.

So this lesson is not "here is a table of status codes," which you can get from any HTTP reference. It's "here is what each status code trains Google to believe about a URL, and how long that belief takes to unlearn."

## What's actually happening

### The three states a crawled URL can end up in

Recall from L01 that crawling and indexing are separate stages. A status code is the very first signal Google gets about a URL, before rendering, before content evaluation, before anything else. Based on that single number, a URL heads toward roughly one of three outcomes:

- **Eligible** — the URL is a live candidate for the index. This is `200`.
- **Redirected** — the URL isn't the final destination; Google should look elsewhere, and *how* strongly it should trust that pointer depends on which redirect code you used.
- **Removed or suppressed** — the URL should not be, or should stop being, in the index.

Here's the per-code breakdown, each with its documented consequence:

**`200 OK`** — the page is eligible and gets queued for rendering (the render step covered in depth in L04). This is the only status code that leads to fresh content actually being evaluated for indexing. Everything else is either a pointer to a different `200`, or a reason to not index this URL at all.

**`301 Moved Permanently` and `308 Permanent Redirect`** — these are the strongest consolidation signal Google has short of a canonical tag choosing itself. A `301`/`308` tells Google "this URL is gone, permanently, replaced by that one" — and Google acts on it, transferring indexing signals toward the target. This is your primary tool for URL migrations.

**`302 Found`, `303 See Other`, `307 Temporary Redirect`** — the temporary family. These say "the content is over there *right now*, but this URL might come back to serving it directly." Google treats them as weak signals: it will still follow the redirect to find content, but it's far more reluctant to fold the *identity* of the old URL into the new one. The original URL can stick around in the index behaving like its own thing. Do not use this article to guess a magic number of days after which Google flips its treatment — Google's documentation does not publish one, and the specific figures floating around in blog posts are folklore, not documented behavior.

**`304 Not Modified`** — this only appears in conditional requests (when Googlebot sends an `If-Modified-Since` or `If-None-Match` header and your server confirms nothing changed). It has no indexing effect beyond letting Google recalculate its existing signals for that URL — it's an efficiency mechanism, not a state change. Nothing about "should this be indexed" is decided here; that was already decided the last time Google saw a fresh body.

**`404 Not Found`, `410 Gone`, `400 Bad Request`, `403 Forbidden`** — all four cause the URL to be removed from the index, and repeated occurrences reduce how often Google bothers to recrawl that URL going forward. `410` is the most explicit version of this ("gone, and I mean it") but Google's documented handling of `404` and `410` converges on the same outcome: removal. `400` and `403` are less commonly discussed but are grouped with the same "clearly not retrievable" consequence.

**`429 Too Many Requests` and `5xx` server errors** — these are read as *your server's* problem, not the URL's. Google responds by temporarily reducing crawl rate — backing off, the same way any well-behaved client should when it's told to slow down or hits a wall. Critically, an already-indexed URL is **preserved** through a transient `5xx` blip — Google doesn't nuke your index entry because your server hiccuped for ten minutes during a deploy. But if the `5xx`s persist, the URL is **eventually dropped**. There is a difference between "my server had a bad afternoon" and "my server has been broken for two weeks," and Google's crawl-rate backoff plus eventual removal is exactly that distinction, encoded in behavior.

The table version, if you want it as a lookup:

| Code | Meaning to Google | Indexing consequence |
|---|---|---|
| 200 | Content is here | Eligible, queued for rendering |
| 301 / 308 | Moved, permanently | Strongest consolidation signal — folds old into new |
| 302 / 303 / 307 | Moved, temporarily | Weak signal — content followed, identity not merged |
| 304 | Unchanged since you last asked | No effect beyond signal recalculation |
| 404 / 410 / 400 / 403 | Not retrievable | Removed from index, reduced crawl frequency |
| 429 / 5xx | Server-side problem | Crawl rate reduced; URL preserved short-term, dropped if persistent |

### The redirect chain, and its ceiling

A single redirect is easy to reason about. The trouble is that production systems rarely emit one redirect — they emit *stacks* of them, because different layers of your infrastructure each have their own opinion about what the "correct" URL looks like, and each opinion gets enforced with its own hop.

Picture a request for `http://example.com/blog/post`. In a system with a CDN, a locale layer, and a canonical-host policy, that single click can turn into:

1. CDN edge rule: `http://` → `https://` (a redirect purely for the scheme)
2. Locale middleware: `https://example.com/blog/post` → `https://example.com/en-us/blog/post` (a redirect to inject a locale segment nobody typed)
3. Canonical host rule: `https://example.com/en-us/blog/post` → `https://www.example.com/en-us/blog/post` (a redirect to enforce the `www` you decided was canonical, or vice versa)
4. Trailing-slash normalization: `https://www.example.com/en-us/blog/post` → `https://www.example.com/en-us/blog/post/` (a redirect because your framework insists all directory-style URLs end in `/`)

That's four hops to serve one piece of content, and none of the four teams that built those layers necessarily knew about the other three. This is extremely common — it's what happens when scheme enforcement, i18n routing, canonical-host policy, and framework defaults are each implemented independently, correctly, and in isolation.

Google will follow up to **10 redirect hops**. Four is nowhere near that ceiling, so the chain above still resolves fine — but it's not hard to see how a legacy migration (old CMS → new CMS domain → rebrand domain → HTTPS enforcement → trailing-slash cleanup → locale restructuring, each added at a different point over the years and never cleaned up) stacks up toward the limit. Past 10 hops, Google stops following and the URL effectively fails to resolve for crawling purposes — which, per the table above, tends toward removal, not toward "it just takes Google slightly longer."

There's also a cost that has nothing to do with the 10-hop ceiling: every hop is a fetch. Every fetch spends part of Google's crawl budget and adds latency before content is even reached. A chain that resolves in 3 hops but adds real round-trip time on every single crawl is not a compliance problem — it's a "you're spending your limited crawl attention on redirect bookkeeping instead of on your content" problem.

```mermaid
sequenceDiagram
    participant G as Googlebot
    participant CDN as CDN edge, http to https
    participant Locale as Locale middleware
    participant Host as Canonical host rule
    participant Origin as Origin server, final 200

    G->>CDN: GET http, example.com/blog/post
    CDN-->>G: 301, https, example.com/blog/post
    Note over G: hop 1

    G->>Locale: GET https, example.com/blog/post
    Locale-->>G: 301, https, example.com/en-us/blog/post
    Note over G: hop 2

    G->>Host: GET https, example.com/en-us/blog/post
    Host-->>G: 301, https, www.example.com/en-us/blog/post
    Note over G: hop 3

    G->>Origin: GET https, www.example.com/en-us/blog/post
    Origin-->>G: 200 OK, page content
    Note over G: content reached at hop 3, well under the 10-hop ceiling
```

Each of those arrows is a full round trip before Googlebot even sees a byte of your actual content. Multiply that by every URL on your site, every time it's recrawled, and the redirect chain stops being a correctness question and starts being a crawl-efficiency question.

### The status-code decision tree

Here's the same logic as a flowchart — a fetch coming in, and where it routes depending on what your server returns, including what happens if a chain runs past the hop ceiling.

```mermaid
flowchart TD
    Start["Googlebot fetches a URL"] --> Code{"What status code<br/>comes back?"}

    Code -->|200| Render["Eligible, queued for rendering"]
    Code -->|301 or 308| Redirect1["Follow redirect,<br/>strong consolidation signal"]
    Code -->|302, 303, or 307| Redirect2["Follow redirect,<br/>weak signal, identity not merged"]
    Code -->|304| Recalc["No new content,<br/>recalculate existing signals only"]
    Code -->|404, 410, 400, or 403| Remove["Removed from index,<br/>reduced crawl frequency"]
    Code -->|429 or 5xx| Backoff{"Persistent?"}

    Backoff -->|"No, transient blip"| Preserve["URL preserved,<br/>crawl rate temporarily reduced"]
    Backoff -->|"Yes, keeps happening"| Drop["Eventually dropped from index"]

    Redirect1 --> HopCheck{"Hop count<br/>under 10?"}
    Redirect2 --> HopCheck
    HopCheck -->|Yes, another redirect| Code
    HopCheck -->|"No, 10th hop reached"| Abandon["Google stops following,<br/>URL effectively fails to resolve"]

    Render --> IndexEval["Content evaluated<br/>for indexing, see L04"]

    style Remove fill:#4a1a1a,stroke:#b33
    style Drop fill:#4a1a1a,stroke:#b33
    style Abandon fill:#4a1a1a,stroke:#b33
    style IndexEval fill:#1a3a1a,stroke:#3a3
```

### Soft 404s: the honest lie's dishonest cousin

A "soft 404" is a page that returns `200 OK` — the HTTP layer swears everything is fine — while the *content* of the page says "not found," "no longer available," or shows an empty search-results screen with no results. Google detects this mismatch between transport-layer claim and content-layer reality and classifies the page as a soft 404, treating it roughly like a real `404` for indexing purposes, but *without* the benefit of an honest, fast, structurally clean signal.

The single most common way engineers accidentally produce this: a client-rendered single-page app where routing happens entirely in JavaScript. The server has no idea whether `/products/discontinued-item-4471` is a real product or garbage — it doesn't do route matching, it just serves the same `index.html` shell for every path and lets client-side JavaScript figure out what to render. That shell response is a `200`. Then the JS router runs, looks up the product, doesn't find it, and renders a "Sorry, we couldn't find that page" component — inside a document that already told the network layer "everything's fine, 200 OK."

Recall from L01 that Googlebot fetches HTML first, and only renders JS-dependent content in a later, separate stage with queueing and delay. That means the gap between "server said 200" and "content actually says not found" isn't even resolved immediately — Google has to get through the render queue before it can discover the mismatch at all, which is slower and less certain than reading a status code off the initial response.

Why is this worse than an honest `404`? Because of what it costs on both ends of the relationship:

- **It's slower to detect.** An honest `404` is known at fetch time, before rendering. A soft 404 requires Google to render the page and evaluate the content before it can conclude anything is wrong — an entire extra pipeline stage, with its own queue and delay, just to arrive at the same "this isn't real" conclusion an honest `404` would have given for free.
- **It wastes render budget.** Every soft 404 that gets rendered to *discover* it's a soft 404 is a render-queue slot spent confirming there's nothing there — a slot that could have gone to a real page.
- **It's a worse signal about your site as a whole.** A `404` says "this specific thing doesn't exist," cleanly. A soft 404 says "my server can't be trusted to tell you honestly whether something exists" — and that's a belief about your *whole domain's* HTTP layer, not just one URL. It corrodes exactly the kind of trust that makes Google more willing to recrawl and re-render your site promptly.

The fix, conceptually, is straightforward even though the implementation depends on your stack: when your application-layer routing determines that a resource doesn't exist, the *server response* — not just the rendered content — needs to reflect that. In a server-rendered or hybrid architecture this usually means the route handler returns an actual `404` status alongside the "not found" content. In a fully client-rendered app it typically requires either server-side knowledge of valid routes (so the initial HTML response itself can carry the right status) or a documented mechanism for signaling status from client code back to the server layer — the specifics belong to your framework, not to this lesson, and this guide won't invent a config key or API name to paper over that gap.

```mermaid
flowchart TD
    Fetch["Google fetches a URL"] --> Status{"What HTTP status<br/>came back?"}

    Status -->|"404 / 410"| Honest["Honest error response.<br/>Fast, clean removal signal."]
    Status -->|200| Body{"Does the rendered<br/>content match a<br/>found-something template?"}

    Body -->|"Yes, real content"| Real["Genuinely a 200.<br/>Eligible for indexing."]
    Body -->|"No, error-like content:<br/>'not found', empty results,<br/>generic error component"| Soft["Classified as soft 404.<br/>Treated like removal,<br/>but discovered late<br/>via the render pipeline."]

    Soft --> FixChoice{"What should<br/>this URL actually be?"}
    FixChoice -->|"Gone for good"| Fix410["Return a real 410"]
    FixChoice -->|"Never existed / bad path"| Fix404["Return a real 404"]
    FixChoice -->|"Actually has content now"| FixContent["Fix the routing/data bug<br/>so 200 serves real content"]

    style Soft fill:#4a1a1a,stroke:#b33
    style Honest fill:#1a3a1a,stroke:#3a3
    style Real fill:#1a3a1a,stroke:#3a3
```

### URLs as a stability contract

Step back from individual status codes for a moment. What is a URL, structurally? It's not a file path, even though it often looks like one. It's an *identifier* — the thing every inbound link, every bookmark, every index entry, every social share points at. The moment you publish a URL and let it get linked to or indexed, you've made an implicit promise: "this identifier will keep meaning this thing."

Changing a URL without a `301` doesn't just "move" the content — it deletes the *identity* the old URL had, and starts a brand-new one from nothing. Every inbound link that pointed at the old URL now points at a `404`. Every bit of indexing signal Google had accumulated on that identifier — trust, crawl priority, ranking signal — doesn't automatically transfer, because nothing told Google it *should* transfer. From Google's side, the old URL simply stopped resolving, and per the table above, that's a removal event, full stop.

A `301` is the mechanism that turns "I changed my mind about this URL" into "this is still the same thing, just at a new address" — it's the only thing in this lesson's toolkit that preserves identity across a change. That's why it's the strongest consolidation signal: it's the one explicit, unambiguous way to tell Google "don't treat this as new, treat this as continuous."

This reframes URL design entirely. A URL scheme isn't a cosmetic decision made once at launch and then left alone — it's a long-term promise made to every system, human and machine, that will ever reference it. Design it thinking about what happens when you inevitably need to change it later, because you will, and the difference between "planned migration with `301`s" and "URL just changed" is the difference between preserving years of accumulated signal and starting over from a `404`.

## The workflow (copy this)

When you're touching anything that affects a URL's status code — a migration, a redirect rule, a routing change, a deploy — run this checklist:

1. **Identify every URL that's changing identity.** Not "what did I rename" — what did I rename *that had inbound links, indexed status, or bookmarkable value*.
2. **For each one, ask: is this permanent or temporary?** If the content has genuinely and permanently moved, that's a `301`/`308`. If it's a temporary state — A/B test, maintenance page, seasonal redirect — that's `302`/`303`/`307`. Don't default to `302` out of caution; that caution costs you the consolidation signal.
3. **Trace the full chain, not just your one new redirect.** Add your redirect rule, then actually follow it end to end through every layer — CDN, framework, locale middleware, canonical-host enforcement — and count the hops. If you're stacking a new hop onto an existing chain that was already 3-4 deep from historical migrations, that's a sign to collapse the chain, not extend it.
4. **Check every `200` route for the soft-404 pattern.** Specifically: any route where "content might not exist" is a possible outcome — search results, user-generated content pages, anything ID-driven. Confirm the *server* response code changes when the content doesn't exist, not just the rendered template.
5. **Never let `404`/`410`/`400`/`403` fire for content that actually exists.** This sounds obvious, but it's the single most common self-inflicted deindexing bug: a routing regression, an auth check misfiring for the crawler's user agent, a typo'd path match — any of these can make real content start returning an error code, and Google will start removing it, quietly, one crawl at a time.
6. **For `429`/`5xx`, treat it as a monitoring problem, not an SEO problem.** The fix isn't SEO-specific config — it's making sure your server doesn't return these for legitimate requests, and that any that do happen are transient, not a symptom of persistent capacity or deploy issues.

## Produce the artifact

Pick one real property you control (or a project you're building) and produce a **redirect and status-code map**: a short document, one row per URL pattern that isn't a stable, healthy `200`.

For each row, capture:
- The URL pattern (e.g., `/blog/*` old scheme vs. new)
- The status code it currently returns
- Whether that's the *correct* code for its situation (permanent move → 301? temporary → 302? actually gone → 410?)
- The full hop count if it's part of a chain, and what each hop is doing
- Whether you've verified, by actually checking the response body against the response code, that no `200` route in this pattern can serve error-like content (i.e., you've ruled out soft 404s)

This is a small artifact, but doing it once for real forces you to actually trace chains and check status codes instead of assuming your framework or CDN is doing the right thing by default. Most engineers have never actually looked.

## Pitfalls

- **Defaulting to `302` for everything because it "feels safer."** It doesn't consolidate signal. If the move is permanent, a `302` actively withholds the thing you want (identity transfer) out of an unfounded worry that a `301` is somehow riskier or harder to undo. It isn't — you can always change a `301`'s target later if you need to.
- **Assuming a client-rendered "not found" screen is fine because a `404` component displays for users.** The user sees the right thing. Google, at the HTTP layer, sees a `200`. The mismatch is invisible from inside the browser and only shows up when you check what the raw response actually said.
- **Believing a `302` "becomes permanent" after some number of days or requests.** Google's own documentation does not specify a threshold, and the numbers repeated around the web for this are not sourced from Google. If you need permanent treatment, use a `301`.
- **Letting redirect chains grow unmanaged over successive migrations.** Nobody sets out to build a 6-hop chain — it accumulates one migration at a time, each one reasonable in isolation, none of them ever cleaned up. Periodically flatten chains to point directly at the final destination.
- **Treating a transient `5xx` spike (a bad deploy, a database blip) as catastrophic for indexing.** It isn't — Google preserves the URL through short outages. The actual risk is *persistent* `5xx`, which is a much higher bar and usually means something is structurally broken, not that you had one rough hour.
- **Confusing "blocked by robots.txt" with "removed via status code."** This lesson is entirely about status codes returned by URLs Google is *allowed* to fetch. A URL blocked in robots.txt never gets far enough to return any of these codes to Google at all — that's a different mechanism, covered in L06.
- **Forgetting that a redirect's *target* also needs to be a healthy, final `200`.** A `301` that points at another `301` is a chain, not a fix. Point redirects at the actual final destination directly wherever possible.

## Terms used

- **Status code** — the three-digit number an HTTP response opens with, declaring the outcome of the request (`200` success, `301` permanent redirect, `404` not found, and so on).
- **Redirect chain** — a sequence of redirects where following one lands on another, before eventually reaching a final non-redirect response.
- **Redirect hop** — one link in a redirect chain: one request that receives a redirect status and one follow-up request to the new location.
- **Consolidation signal** — the strength with which Google folds one URL's indexing signals (link equity, crawl history, trust) into another URL, used when deciding what a redirect or canonical means.
- **Soft 404** — a response with a success-range status code (typically `200`) whose actual content indicates the resource doesn't exist or has no results.
- **Crawl rate / crawl frequency** — how often and how many requests per unit time Google is willing to make against a given site or URL, adjusted based on server responsiveness and error rates.
- **URL identity** — the concept that a URL is not just a network address but a persistent identifier that accumulates trust, links, and indexing signal over time.

## Going deeper

- L01 (./L01-what-a-search-engine-actually-does.md) covers the crawl → render → index pipeline this lesson's status codes feed into — read it first if the "queued for rendering" language above wasn't already familiar.
- L03 (./L03-what-the-crawler-sees.md) picks up right where the soft-404 discussion left off: what Googlebot sees in the initial HTML fetch versus what only appears after JavaScript runs, which is exactly the gap that produces soft 404s in client-rendered apps.
- L04 (./L04-rendering-architecture-through-an-seo-lens.md) goes deep on the render queue that a `200` response gets handed off to, and why render timing varies.
- L05 (./L05-canonicalisation-and-duplicate-urls.md) picks up the consolidation-signal thread from this lesson and extends it: redirects are the strongest canonicalization signal, but not the only one — `rel="canonical"` and sitemaps are weaker layers of the same idea.
- For the authoritative, current status-code-by-status-code breakdown straight from Google, see Google's crawling and indexing documentation on HTTP network errors — search-engine documentation changes over time, so treat this lesson's specifics as a snapshot and the primary source as the ground truth.
