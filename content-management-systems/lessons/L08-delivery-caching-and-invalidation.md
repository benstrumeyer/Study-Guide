# Delivery, Caching, and Invalidation

> Fast without stale: the invalidation chain a publish must traverse, cache keys that match real variance, and where personalisation breaks the cache deal.

**Tier:** Advanced
**Lesson handle:** content-management-systems/L08-delivery-caching-and-invalidation

## Intuition

Picture a restaurant with a printed menu board out front, updated by hand each morning, and a kitchen that actually decides what's available. Most days the board and the kitchen agree, and the board is genuinely useful — customers glance at it instead of walking in and asking the chef directly, which would grind the kitchen to a halt if everyone did it for every order. The board is a cache: a cheap copy of an answer, held somewhere fast to reach, so the expensive source doesn't get hit for every single question.

Now picture the day the kitchen runs out of the salmon. Someone has to walk outside and cross it off the board. If they forget, or if they cross it off the wrong board (there's one by the door and one on the sidewalk, and only the door one gets updated), a customer orders salmon, sits down, and waits for a dish that is never coming. The board isn't wrong because caching is a bad idea — it's wrong because *updating the board* is a separate, fallible step from *updating the kitchen*, and nobody built a reliable way to make the second thing always trigger the first.

That is caching and invalidation in one sentence: caching is easy, staying honest about staleness is the entire discipline. A CMS makes this sharper than almost any other system, because the thing that changes — content — changes at the hands of a person clicking "publish," not at the hands of a deploy pipeline you control end to end. The publish is the moment the kitchen changed. Everything after that is a chain of boards that need updating, and the chain is only as good as its worst-maintained board.

The second piece of intuition is about *who* the board says the dish is for. A generic "today's specials" board can be one board for everyone. But if the restaurant has a loyalty program that shows different specials to gold members, one board can no longer answer the question — you need either a board per membership tier, or a board that says "specials, personalised at your table," which means someone has to do that work fresh for every table, which is the opposite of caching. That tension — one shared cheap answer versus many correct expensive answers — is where personalisation and caching go to war, and reconciling it is the real architecture decision at this rung, not which vendor's purge API you call.

## What's actually happening

### Why CMS traffic is a caching dream, until it isn't

Content-managed sites have a traffic shape that makes caching look almost free: a handful of editors write, thousands or millions of anonymous visitors read, and the same page gets requested over and over with no per-request variation for most of those visitors. That read-heavy, low-write, high-repeat-request pattern is exactly what caching is built for. It's why CMS-backed sites are, by default, fast — you're rarely computing the same page twice for the same visitor population, you're computing it once and handing out copies.

The mechanics of *how* a cache works — TTLs, LRU eviction, cache-aside versus write-through, the general vocabulary — belong to caching as a subject on its own, not to CMS work specifically; see [../caching/_index.md](../../caching/_index.md) for that foundation. What's specific to a CMS is the shape of the *invalidation problem*, because a CMS doesn't invalidate on a schedule or on a TTL alone — it invalidates on an event: someone clicked publish, and every copy of the old truth downstream of that click is now wrong until something tells it so.

### The invalidation chain, and why it's a chain

A single publish click can touch several distinct caching layers before a byte reaches a browser, and each layer is a separate system with its own state, its own trigger mechanism, and its own failure mode.

```mermaid
sequenceDiagram
    participant E as Editor
    participant CMS as CMS (authoring)
    participant DB as Content store
    participant EV as Event / webhook bus
    participant IDX as Search index / Graph sync
    participant APP as Delivery app cache
    participant CDN as CDN / edge
    participant U as End user
    E->>CMS: Publish page
    CMS->>DB: Promote version to published
    CMS->>EV: Raise published event
    EV->>IDX: Reindex or sync content
    EV->>APP: Evict object and output cache entries
    EV->>CDN: Purge affected URLs or tags
    Note over EV,CDN: Every arrow here can fail silently,<br/>and a silent failure looks exactly like<br/>"the CMS didn't save my change"
    U->>CDN: Request page
    CDN->>APP: Miss, fetch origin
    APP->>DB: Read published version
    APP-->>U: Fresh HTML
```

Walk that diagram from left to right and notice what kind of thing each arrow is. `CMS->>DB` is a database write — durable, transactional, the part everyone tests. Everything after `CMS->>EV` is a *notification* fanning out to systems that were never in the same transaction as the publish. A search index has to be told to reindex. A delivery application's in-memory or distributed object cache has to be told which keys are now stale. A CDN has to be told which URLs — or which tag, if the CDN supports tag-based purging — no longer represent current content. None of those three downstream systems know the publish happened unless something tells them, on purpose, and that "something" is usually an event, a webhook, or a queue message that can be dropped, delayed, retried into duplication, or delivered to a listener that's temporarily down.

This is why the invalidation chain is worse than the sum of its parts. A cache with a five-minute TTL and *no* explicit invalidation is honestly bad, but it's honest about being bad — you know staleness tops out at five minutes. A cache with explicit invalidation that silently fails one time in a thousand is worse in practice, because nobody is watching for it, editors have been told "publish updates the site immediately," and the one time in a thousand it doesn't, an editor spends an hour convinced the CMS ate their change, files a ticket, and the ticket says "CMS is broken" when the actual defect is three systems downstream in a purge call that timed out and nobody logged it.

**Diagnostic instinct worth building now:** when a publish "didn't take," the content store almost always has the right answer already — the promotion in the database succeeded. The bug lives in the chain of arrows after it. Trace the chain, don't re-interrogate the editor about whether they really clicked publish.

### Cache keys must match real variance

A cache is a lookup table: some key maps to some stored response. The entire correctness of a cache rests on the key describing every dimension the response actually varies along. Get this wrong in either direction and you have a bug — just two very differently-shaped bugs.

Under-key it — say, cache by URL alone when the response also depends on locale — and you'll serve German copy to a French visitor the first time both requests land on the same cache entry. Under-key it around *authentication state* or *personalisation segment*, and you serve one logged-in user's personalised or entitled content to a completely different visitor. That second case isn't a performance bug, it's a privacy incident, and it's the single most consequential mistake to avoid at this rung: when in doubt about whether a dimension belongs in the key, put it in the key. A slightly diluted cache hit rate costs money. A cross-user data leak costs trust, and sometimes costs a breach disclosure.

Over-key it, and the failure is milder but still real: you add a dimension to the key that doesn't actually change the response — say, keying by a session ID that has no bearing on a public marketing page — and you've silently multiplied your cache population by however many distinct values that dimension takes. Your hit rate collapses, your origin load climbs back toward what caching was supposed to remove, and the cache becomes, in effect, decoration.

```mermaid
flowchart TD
    R["Incoming request"] --> Q1{"Does the response vary<br/>by this dimension?"}
    Q1 -- "URL / path" --> K1["Always in the key"]
    Q1 -- "Locale" --> K2{"Locale-aware content?"}
    K2 -- Yes --> K2y["In the key"]
    K2 -- No --> K2n["Leave out"]
    Q1 -- "Device class" --> K3{"Server-rendered<br/>responsive differences?"}
    K3 -- Yes --> K3y["In the key"]
    K3 -- No --> K3n["Leave out<br/>(let CSS handle it)"]
    Q1 -- "Auth / entitlement state" --> K4{"Any content gated<br/>or personalised by it?"}
    K4 -- "Yes, or unsure" --> K4y["In the key,<br/>err toward including"]
    K4 -- "Definitely no" --> K4n["Leave out"]
    Q1 -- "Personalisation segment" --> K5["See the personalisation<br/>section below — this one<br/>usually breaks the cache deal"]
```

The practical discipline: before a page or endpoint goes behind a cache, list every input that can change its output — not every input you *intend* to vary it by, every input that *actually can*. Query parameters that toggle experiments, cookies that carry a segment, an `Accept-Language` header, a feature flag evaluated server-side — each one either has to be in the key, stripped before the cache layer ever sees it, or deliberately and knowingly excluded because the response genuinely doesn't depend on it. "We didn't think about it" is how the leak happens, not "we made the wrong call after thinking about it."

### Dependency-aware invalidation is the hard part

Purging by URL is the easy 80% of invalidation: a page publishes, you purge that page's URL, done. The hard 20% — which causes most of the real incidents — is that content in a CMS is rarely self-contained. A shared block referenced by forty pages, an author record referenced by every article they've written, a navigation component rendered on every page of the site: publishing any one of these should invalidate everything that *composes* or *references* it, not just the item itself.

Naive per-URL purging cannot express that relationship at all, because it only knows about the thing that was published, not the graph of things that depend on it. There are, broadly, three ways real systems handle this, and they trade off differently:

- **A dependency graph**, tracked explicitly, that records "page A includes block B" and walks that graph on publish to compute the full purge set. Precise, but it's infrastructure you have to build and keep correct as the content model evolves — a missed edge in the graph is a silent stale page.
- **Tagging or surrogate keys**, where every cached response is tagged with the identifiers of everything that went into rendering it, and a purge targets a tag rather than a URL — "purge everything tagged with block B's ID," and every page that used it falls out of cache regardless of URL. This is the closest thing to a real solution when the CDN or cache layer supports it, but **support and exact semantics vary by vendor and by product tier, and must be verified against current documentation rather than assumed** — do not design an invalidation strategy around a tagging mechanism you have not confirmed exists and works the way you think for your specific stack.
- **A short TTL**, which sidesteps the problem by simply not trusting the cache for very long. It's honest, it's simple, and it costs you hit rate and origin load in direct proportion to how short you set it. It's a legitimate choice when the dependency graph is too costly to build, not a lesser choice dressed up as a compromise — sometimes it's the right engineering call.

Most real systems end up as a blend: aggressive caching with dependency-aware purging for the content that's expensive to compute and widely shared (navigation, shared blocks, anything referenced from many places), and shorter TTLs as a safety net for whatever the purge logic didn't anticipate. The safety net matters because dependency graphs and tag sets are code, and code has bugs — a TTL is the thing that bounds how long a bug in your invalidation logic can serve stale content before it self-corrects.

### Where personalisation breaks the cache deal

Everything above assumes a page has one correct rendered form that many visitors share. Personalisation and experimentation break that assumption on purpose — the entire point is that different visitors should see different things. A cache, at its core, is a bet that the same request will produce the same response often enough to be worth storing. Personalisation is a direct attack on that bet.

There isn't a universally correct answer here, because the right placement depends on how much personalisation actually varies and how much fidelity the business needs. There are three broad places the variance can live, and the choice of where is the actual architecture decision — not which personalisation vendor gets purchased.

```mermaid
flowchart LR
    subgraph Opt1["Cache whole page, hydrate client-side"]
        A1["CDN serves cached shell"] --> A2["Browser fetches<br/>personalised region separately"] --> A3["Region renders in"]
    end
    subgraph Opt2["Compute variants at the edge"]
        B1["Edge evaluates segment"] --> B2["Serve cached variant<br/>for that segment"]
    end
    subgraph Opt3["Bypass cache for personalised routes"]
        C1["Request hits origin<br/>every time"] --> C2["Fully personalised<br/>render, no cache"]
    end
```

**Cache the shell, hydrate the personalised region client-side.** The page itself — everything but the personalised slot — stays a single cached artefact with an excellent hit rate. The personalised region is fetched separately, after the shell loads, usually by client-side JavaScript calling an API that knows who the visitor is. This gets you the best cache economics by far, at the cost of a visible or layout-shifting delay while the personalised piece fills in — and on a slow connection or with JavaScript disabled, that region may not fill in convincingly at all.

**Compute variants at the edge, keyed on segment.** Instead of one cached page, you cache one page *per segment* — gold members get one cached variant, everyone else gets another. Fidelity is much better than client-side hydration (the whole page, personalised region included, arrives in the first response), but your cache population is now multiplied by the number of segments, and every new segment the marketing team invents is a new multiplier on cache storage and on how often each individual variant gets a cache hit at all.

**Bypass the cache entirely for personalised routes.** The honest option when personalisation is deep enough that variants would explode: don't cache, compute fresh every time. Perfect fidelity, and it puts the full weight of every request back on the origin — which is fine if personalised traffic is a small slice of total traffic, and a real capacity problem if it isn't.

Experimentation (A/B and multivariate testing) layers one more requirement on top of whichever placement you choose: **variant assignment must be stable per visitor, and that assignment has to be part of whatever key or logic decides what gets served.** If a returning visitor can get bucketed into a different experiment arm on their second visit because the cache (or the edge logic) didn't preserve their assignment, you are no longer measuring how each variant performs — you're measuring cache behaviour and calling it a controlled experiment. Sticky assignment, usually via a cookie or a deterministic hash of a stable visitor identifier, has to survive whichever caching layer sits between the visitor and the origin, or the experiment's data is not trustworthy no matter how sound its statistics look afterward.

### Scheduling is where the lifecycle and the cache finally meet

Rung 4 drew the content lifecycle as a state machine and noted, almost in passing, that scheduling collides with caching. Here is exactly how. A page scheduled to go live at 09:00 becomes `Published` in the content store the instant the scheduler fires — the database is correct at 09:00:00. But if a cached copy of the *old* version has a TTL that extends past 09:00, and nothing in the system explicitly triggers a purge at the scheduled time (as opposed to at the *original* publish-click time, which already happened, possibly days earlier when the schedule was set), the public sees the old page until that TTL naturally expires. The lifecycle's promise — "this page will be live at 09:00" — is a promise the delivery path has to actively honour, not something that falls out of the state machine automatically. A scheduled publish needs its own invalidation trigger, fired at the scheduled time, not just at the moment an editor clicked a button.

## The workflow (copy this)

1. **Pick one real page** on a site you have access to — ideally one that includes at least one shared component (a nav bar, a shared block, a widget pulled from another content item).
2. **Trace the full request path from the CDN backward to the content store.** Identify every distinct caching layer in between: CDN/edge, any application-level output cache, any object/data cache the delivery app uses to avoid re-querying the content store, and the content store itself. Write each one down by name, even if the name is just "whatever Redis instance the app uses."
3. **For each layer, answer three questions in writing:** What invalidates it? Who or what triggers that invalidation — a webhook, a queue consumer, a scheduled job, a human? And what happens, concretely, if that trigger silently fails — does the layer eventually self-correct via a TTL, or does it stay wrong indefinitely until someone notices and manually intervenes?
4. **Publish a real change to that page** — a copy change is enough — and time how long it takes to appear at each layer, if you can observe each layer independently (dev tools cache headers for the CDN, an admin panel or logs for the application cache).
5. **Now trace the shared component specifically.** If it's referenced by more than one page, publish a change to *it* rather than to the page, and check whether every page that includes it actually updates, or only the one you happened to test. This is where dependency-aware invalidation either exists or doesn't, and you'll usually find out the hard way if nobody has verified it before.
6. **Write down the cache key for the page**, as best you can determine it (headers, cookies, query parameters that appear to be excluded via CDN configuration versus included). Ask explicitly: does this page vary by locale, device, auth state or personalisation segment — and if so, is that dimension actually in the key?

## Produce the artifact

Trace one publish end to end, in writing. For a specific page, produce a short document listing every cache layer between the editor's click and the byte a user receives — CDN, application cache, search/graph sync if one exists, anything else you found in step 2 above — and for each layer, record what invalidates it, who or what triggers that trigger, and what the failure mode looks like if that trigger silently fails.

A strong artifact does two things a weak one won't. First, it distinguishes the *database write* (the publish, which almost never fails) from the *fan-out* (the notifications to downstream caches, which is where real incidents live) — if your trace treats "the CMS" as one undifferentiated black box, go back and separate the layers. Second, it includes at least one honest answer to "what happens if this specific trigger fails silently" that isn't "it would get fixed eventually" — name the actual blast radius: how long would a stale page persist, who would notice first, and would they know to look at this layer or would they file it as "the CMS is broken."

If you can also state, for the same page, whether its cache key correctly captures every dimension it actually varies by — and name one dimension you'd have missed if you hadn't been asked — you've internalized both halves of this rung: the invalidation chain, and the key.

## Pitfalls

**Treating "the CMS didn't save my change" as a content-store bug.** The overwhelming majority of the time, the publish succeeded and the content store is correct; the bug is somewhere in the invalidation chain downstream — a webhook that didn't fire, a purge call that timed out, a search index that fell behind. Debugging time is wasted re-checking the publish instead of tracing the chain.

**Designing around a tagging or surrogate-key mechanism you haven't confirmed exists.** Purge and tagging capabilities vary by CDN, by product tier, and change over time. An invalidation strategy built on an assumed capability that turns out not to be available (or behaves differently than assumed) fails exactly when it matters most — at scale, in production, during an incident.

**Leaving a personalisation or entitlement dimension out of the cache key "because it's rare."** A dimension that only affects 1% of traffic still has to be in the key if it changes the response for that 1% — otherwise the other 99% occasionally gets served that 1%'s personalised or entitled content. Rare doesn't mean safe to omit; it means the bug is rare to notice, which is worse.

**Assuming a shared block's invalidation "just works" without ever testing it.** Publishing a page you're looking at and seeing it update proves the direct path works. It proves nothing about whether every *other* page that references the same shared block also gets invalidated — that's a different code path (or the total absence of one), and it's usually untested until an editor notices a promo banner is stale on some pages and not others.

**Treating a short TTL as an inferior stopgap instead of a legitimate safety net.** A short TTL alongside explicit invalidation isn't an admission of failure — it's the bound on how long a bug in the explicit invalidation logic can serve stale content before self-correcting. Removing it because "we have proper invalidation now" removes the one thing that limits the blast radius when that proper invalidation has a bug, which it eventually will.

**Forgetting that a scheduled publish needs its own invalidation trigger.** The database promotion at the scheduled time is not the same event as the original publish click, and if only the click triggers a purge, a scheduled page can go live in the content store and stay invisible behind a stale cached copy until its TTL happens to expire.

**Measuring an experiment without verifying assignment stickiness survives the cache.** If variant assignment isn't part of what the caching or edge layer keys on, a visitor can flip between experiment arms across requests, and the resulting data describes cache behaviour, not user behaviour — a subtle bug that produces confident-looking, wrong conclusions.

## Terms used

- **Cache** — a stored copy of a response, kept somewhere faster or cheaper to reach than the original computation, on the bet that the same request will recur often enough to make storing the answer worthwhile.
- **Invalidation** — the act of marking a cached entry as no longer trustworthy, so a subsequent request recomputes it instead of serving the stale copy.
- **Invalidation chain** — the sequence of distinct caching layers a single publish must propagate through before every downstream copy of the content reflects the new version.
- **Cache key** — the set of request dimensions (URL, locale, device class, auth state, segment, and so on) used to look up a stored response; must include every dimension the response actually varies by.
- **Purge** — an explicit, on-demand invalidation of specific cached entries, typically triggered by an event (a publish) rather than by a TTL expiring.
- **TTL (time to live)** — the maximum duration a cached entry is trusted before it's treated as stale regardless of whether anything explicitly invalidated it; acts as a safety net when explicit invalidation fails.
- **Surrogate key / cache tag** — a label attached to a cached response identifying the content (or content dependencies) that went into rendering it, allowing a purge to target everything sharing that label rather than a single URL.
- **Dependency-aware invalidation** — invalidation logic that accounts for content composed of or referencing other content, so publishing a shared item invalidates everything that depends on it, not just the item itself.
- **Personalisation segment** — a grouping of visitors (by behaviour, membership tier, declared preference, and so on) used to vary content; a segment that affects rendered output must be reflected in the cache strategy, one way or another.
- **Edge** — the layer of infrastructure geographically or logically closest to the visitor, typically a CDN, where cached content is served from before a request ever reaches the origin application.
- **Origin** — the application (and, behind it, the content store) that a cache falls back to when it has no valid cached copy of the requested response.

## Going deeper

This rung took the CMS-specific shape of a general subject — the mechanics of caching itself belong to [../caching/_index.md](../../caching/_index.md), and are worth studying on their own terms once the invalidation-chain intuition here is solid. Two threads from earlier rungs converge here: rung 4's content lifecycle only means anything if the delivery path honours it, which is exactly what a broken invalidation chain fails to do; and rung 6's coupled-versus-headless choice determines how many independently-owned systems sit in that chain — a coupled CMS often has fewer hops between publish and cache, while a headless setup routes the same event through more independently-versioned systems, each a place the chain can break.

- [The Content Lifecycle](./L04-the-content-lifecycle.md) is where the state machine this rung's scheduling section leans on gets its full treatment — revisit it if the publish-versus-scheduled-time distinction wasn't already load-bearing in your mental model.
- [Headless and the Delivery Contract](./L06-headless-and-the-delivery-contract.md) is where the systems this rung's invalidation chain runs through — content API, front end, CDN — were first laid out as separately-owned pieces.
- [Extending the Platform Without Fighting It](./L09-extending-without-fighting-the-platform.md) picks up the seams a platform gives you for hooking into publish events, and the cost of building that plumbing off-seam instead.
- For the guide's full route and how these ten rungs fit together, see [../_index.md](../_index.md) and [../concepts.md](../concepts.md).
