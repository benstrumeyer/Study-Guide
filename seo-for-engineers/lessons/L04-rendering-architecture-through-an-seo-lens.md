# L04 — Rendering Architecture Through an SEO Lens

> CSR, SSR, SSG and incremental regeneration judged by what reaches the first response — plus the concrete Next.js 16 and Astro 7.x surfaces an engineer touches.

**Tier:** Intermediate  ·  **Lesson handle:** A one-page rendering decision record for a real application that assigns every route group a strategy, states the staleness window each accepts, and names the crawler-visible consequence of each choice.

---

## Intuition

Picture four restaurants on the same block, all serving the same dish, and a food inspector who visits each one exactly once, writes down what's on the plate at the moment it's set in front of them, and never comes back.

The first restaurant hands the inspector an empty plate and a small note: "Your food is being cooked, please wait, we'll bring it out in a moment, maybe several moments, we can't say how long." The inspector writes down "empty plate" and leaves. If the food happens to arrive ninety seconds later, nobody official ever tastes it. That's client-side rendering — the browser gets a shell, and the content shows up only after JavaScript runs.

The second restaurant has the entire meal plated and sitting on the counter before the doors even open that morning. Every customer, including the inspector, gets the identical plate, made hours or days ago. If the recipe changes tomorrow, that's fine, but it doesn't affect today's plates — they're already made and stacked. That's static generation: the HTML is complete at build time, and it doesn't change until you build again.

The third restaurant cooks to order, every time, for everyone, including the inspector. Nothing is pre-made. The food is always current — tonight's fish, not last week's — but the kitchen has to actually do the work for every single customer, and if the kitchen gets backed up, everyone waits longer, including the inspector standing there with a clipboard. That's server-side rendering: fresh HTML per request, at the cost of doing the work per request.

The fourth restaurant is cleverer. It keeps a plate ready on the counter, like restaurant two, but it also has a timer. When the timer runs out, the *next* customer who orders that dish triggers the kitchen to quietly cook a new plate in the background — while that customer, and anyone right behind them, still gets served the old plate. Once the new one's ready, it swaps in for everyone after. The inspector, depending on exactly when they walk in, might get a plate that's fresh, or a plate that's a few minutes stale but still being replaced right now. That's incremental regeneration — static economics, with a bounded window where what you're serving is deliberately a little behind.

The inspector, in this whole analogy, is a search engine crawler. It visits your page once, on its own schedule, and it forms its opinion primarily from what it's handed immediately — the initial response — because rendering, when it's needed at all, happens later, separately, and at a pace nobody guarantees. Lesson L03 established that pipeline: crawl, then render, then index, as three distinct stages with three distinct failure modes. This lesson is about the architectural decision that determines how much of your content survives stage one, before rendering ever has to happen at all.

---

## What's actually happening

### The only question that matters

Strip away the framework marketing and the buzzwords, and every rendering strategy answers exactly one question for a search engine: **is the content in the first HTTP response, and if not, what breaks while we wait?**

That's it. That's the whole lens. "First HTTP response" means the bytes Googlebot receives the instant it makes the request — before any JavaScript executes, before any render queue, before any hydration. If your content, your internal links, and your metadata are sitting right there in that response, the crawler has everything it needs at the cheapest, fastest, most reliable stage of the pipeline. If they aren't, you're now depending on a second stage — rendering — that runs later, on a schedule Google does not publish, using a shared and finite resource.

Every rendering strategy is a different answer to where the work happens relative to that first response: before the request is even made (static generation), during the request (server rendering), after the response arrives in the browser (client rendering), or on a schedule that occasionally lands ahead of a request and sometimes doesn't (incremental regeneration). None of these are good or bad in the abstract. They are timing decisions, and timing decisions have costs that show up in different places.

### Client-side rendering: fragile and slow, not invisible

The single most common misconception in this area is that client-side rendering (CSR) makes a page invisible to Google. That's dramatic and it's not accurate. L03 already established that Googlebot does execute JavaScript, in a real headless Chromium, at the rendering stage. A CSR page is not automatically unindexed.

What CSR actually is: fragile, and slow to update. The first response is a near-empty shell — a `<div id="root"></div>` and a bundle of scripts. Content, internal links, and metadata all live downstream of JavaScript execution, which means all three now depend on a stage that happens later and separately, on a queue whose wait time Google does not commit to. If that render fails — a script error, a timeout, a dependency the headless browser doesn't like — the crawler is left with the shell it already parsed, and nothing else. If a link exists only as an `onClick` handler rendered by JavaScript rather than a real `<a href>` in the eventual DOM, discovery of whatever that link points to is delayed by however long rendering takes to catch up, for every single page in the chain.

There's a second fragility that's easy to miss: staleness of the render cache. L03 already flagged that the Web Rendering Service caches aggressively and can ignore your caching headers — so if you ship a new build without fingerprinting your asset filenames, Google may render your page against a stale cached script, and you won't get a clean signal that anything is wrong. CSR doesn't just delay the first render; it also makes every *subsequent* render more exposed to caching mismatches, because there's more for the render stage to get wrong.

None of this means CSR is forbidden. A logged-in dashboard, an internal admin tool, a checkout flow behind authentication — these should probably not be indexed at all, and if they shouldn't be indexed, the render-stage dependency of CSR costs you nothing, because you were never trying to win the first-response game for that route in the first place. The mistake is applying CSR to a route where being found is the entire point — a marketing landing page, a product page, a blog post — and then being surprised that it indexes slowly, indexes incompletely, or reflects a stale build for longer than expected.

### Static generation: cheap and fast, coupled to the build

Static generation (SSG) puts the complete, final HTML in the first byte. There is no render stage in the crawl-render-index pipeline left to wait on — the page that comes back from your CDN edge is already exactly what a user, or a crawler, will see. This is the strongest possible answer to the lens question: the content simply *is* the first response, by construction.

The costs are real, they're just further upstream, at build time rather than crawl time. First, build coupling: the page's content is whatever it was the last time you ran a build. If your data changes and you don't rebuild, the live page and the underlying truth diverge, and they stay diverged until the next build runs. Second, staleness between builds is not a rendering-stage problem anymore — it's a deployment-cadence problem, and it's on you to decide how tolerable that is per route. A page documenting a fixed API version can be stale for months and nobody notices. A page showing today's price cannot. Third, build duration itself becomes a constraint at scale: generating a hundred pages at build time is trivial; generating five hundred thousand product pages at build time, every time any one of them changes, is not, and that constraint alone pushes large catalogs away from pure SSG and toward one of the strategies below.

### Server-side rendering: fresh, but you're now on the clock

Server-side rendering (SSR) generates complete HTML per request, on the server, and returns it. Like SSG, the content is present in the first response — there's no separate render stage for the crawler to wait through. Unlike SSG, that HTML reflects the current state of your data at the moment of the request, not the state at the last build.

The cost of that freshness is that the server now has to do real work, synchronously, before it can respond — which means server time and TTFB (time to first byte) risk become part of your SEO surface, not just your performance surface. A slow database query, a cold cache, a traffic spike that saturates your render workers — any of these delays the first byte, and a delayed first byte is a delayed everything, for the crawler exactly as much as for a human visitor. SSR also hands you a caching-layer design problem you didn't have with SSG: because the HTML is generated per request, you now have to decide, deliberately, what gets cached, for how long, and how it gets invalidated, or you're paying full render cost on every single hit, crawler or human.

SSR is the right answer when the indexable content genuinely needs to be current at request time and personalization isn't the reason it's dynamic — think a search-results page whose results change constantly, or an inventory page reflecting live stock. It's the wrong answer applied reflexively to a page that's actually static in substance (a marketing page that happens to be built with a framework defaulting to SSR) — you'd be paying per-request render cost for content that isn't actually changing per request.

### Incremental regeneration: staleness with a window, and what the crawler sees inside it

Incremental regeneration (often shortened to ISR) tries to get static economics — cheap, cached, no per-request render — while tolerating a bounded amount of staleness instead of requiring a full rebuild for every change. The mechanism: a page is served from a cached, pre-rendered copy; after some configured window, the *next* request triggers a background regeneration, while that request (and any others arriving before the regeneration completes) still gets the old, cached copy. Once the new copy is ready, it replaces the old one for everyone after.

The SEO-relevant question is not "how does ISR work" — it's **what does a crawler see if it happens to hit the page during that window?** The honest answer is: it sees the stale copy, indistinguishable from a fully current one, because nothing in the HTTP response marks it as "this is being replaced right now." That's usually fine — most content tolerates being a few minutes or hours behind — but it means you need to be deliberate about the length of that window per route, the same way you're deliberate about a cache TTL. A route where a five-minute staleness window is invisible to users (a blog index) is a very different decision from a route where it's a real problem (a price that changed and a crawler indexes the old one, which then shows up in a snippet).

```mermaid
stateDiagram-v2
    [*] --> Fresh: Page built or regenerated
    Fresh --> Fresh: Requests served from cache<br/>(crawler sees current content)
    Fresh --> Stale: Regeneration window expires
    Stale --> Stale: Next request still served<br/>the stale cached copy<br/>(crawler sees stale content,<br/>indistinguishable from fresh)
    Stale --> Regenerating: That request triggers<br/>a background rebuild
    Regenerating --> Regenerating: Requests during rebuild<br/>still get the old copy<br/>(crawler still sees stale content)
    Regenerating --> Fresh: Rebuild completes,<br/>new copy swaps in for<br/>all subsequent requests
```

The practical implication: incremental regeneration is a knob, not a free lunch. Tightening the window reduces the staleness a crawler can catch but pushes you closer to SSR's request-time cost profile. Loosening it gets you closer to SSG's cheapness but widens the window during which the indexed copy might lag reality. There is no setting that removes the tradeoff — there's only a setting that's appropriate for a given route's actual rate of change.

### The decision is per route, not per project

The single biggest structural mistake in this space is picking one rendering strategy for an entire application and applying it everywhere. A real application is not one thing that needs one answer — it's a set of route groups, each with a different relationship to indexability, change frequency, and personalization, and each deserving its own answer.

The first question for any route, before any of the strategies above even come up, is **should this be indexed at all?** A logged-in settings page, an internal tool, a one-time password confirmation screen — none of these should be in the search index in the first place, and once that's settled, the rendering-strategy question for that route stops being an SEO question entirely. You're free to pick whatever gets you the best user experience or the simplest codebase, because the crawl-render-index pipeline was never going to touch that route in a way that matters.

For routes that *should* be indexed, the next question is change frequency: content that's fixed or rarely changes, and where you know that at build time, is a strong SSG candidate. Content that changes often enough that a rebuild-per-change is impractical, but where a bounded staleness window is acceptable, points toward incremental regeneration. Content that's either genuinely per-request (live inventory, live search results) or where the indexable content is inseparable from a request-time computation points toward SSR. And if the answer turns out to be "the part that should be indexed is actually static, and only a *personalized* layer on top of it changes per user," the right shape is often a static shell with client-side personalization layered on — the crawler indexes the shell, and the personalization never needed to be part of the indexable surface at all.

```mermaid
flowchart TD
    S["A route needs a<br/>rendering strategy"] --> Q1{"Should it be<br/>indexed at all?"}
    Q1 -->|no| N["Client-render freely.<br/>Add noindex, keep it<br/>out of the sitemap."]
    Q1 -->|yes| Q2{"Content changes<br/>how often?"}
    Q2 -->|"rarely, known at build"| SG["Static generation:<br/>full HTML at first byte"]
    Q2 -->|"often, but staleness<br/>of minutes/hours is fine"| ISR["Incremental regeneration:<br/>bounded staleness window"]
    Q2 -->|"per request, or<br/>personalised"| Q3{"Is the indexable part<br/>the personalised part?"}
    Q3 -->|no| SG2["Static shell +<br/>client-side personalisation"]
    Q3 -->|yes| SSR["Server render.<br/>Watch TTFB, design<br/>the cache layer."]
    SG --> V["Verify with URL Inspection:<br/>is the content in the<br/>first response?"]
    ISR --> V
    SG2 --> V
    SSR --> V
```

Every path in that flowchart still ends at the same checkpoint: verification. Deciding a strategy on paper is not the same as confirming what actually reaches the crawler. URL Inspection in Search Console shows you the rendered HTML and a mobile screenshot for a real request — that's the tool that closes the loop between what you intended to ship and what Google is actually receiving.

### CSR versus SSG, traced side by side

It helps to see the timing difference directly, for the identical route, under two different strategies. The sequence below traces one page — same URL, same content — first as CSR, then as SSG, showing exactly when content becomes something a crawler could actually index.

```mermaid
sequenceDiagram
    participant C as Crawler
    participant Srv as Server / CDN
    participant WRS as Render stage<br/>(headless Chromium)

    Note over C,WRS: Same route, rendered as CSR
    C->>Srv: GET /product/42
    Srv-->>C: 200, near-empty shell<br/>(div#root, script tags)
    Note right of C: First response has no content,<br/>no product links, no metadata.<br/>Indexing cannot proceed from this alone.
    C->>WRS: Queued for rendering<br/>(wait time not published)
    WRS->>WRS: Execute JS, fetch data,<br/>build the DOM
    WRS-->>C: Rendered DOM with content,<br/>links, metadata
    Note right of C: Only NOW is the content<br/>available to the indexing stage.

    Note over C,WRS: Same route, rendered as SSG
    C->>Srv: GET /product/42
    Srv-->>C: 200, complete HTML —<br/>content, links, metadata all present
    Note right of C: Indexing can proceed<br/>immediately. No render-stage<br/>dependency for this route.
```

The diagram is not arguing that CSR always fails — the render stage genuinely does run, and genuinely does produce a DOM Google can index. It's showing the structural difference: SSG's content is eligible for indexing the moment the first response lands; CSR's content is eligible only after an additional, separately-scheduled stage completes successfully. Every additional stage is an additional place for delay, failure, or a stale cache to intervene.

### Framework surfaces: Next.js 16 and Astro 7.x

Understanding the mechanism matters more than memorizing an API surface, because API surfaces version and the mechanism doesn't. Still, if you're working in these frameworks day to day, here's what the current surface actually looks like, treated as version-pinned facts to be checked before you rely on them, not permanent truths.

**Next.js 16** — 16.3.0 is current stable as of August 2026 — gives you a Metadata API for the metadata half of "what reaches the first response." `export const metadata` handles the static case: a plain object exported from a route file, present at build or request time without any async work. `generateMetadata()` handles the dynamic case: an async function that can fetch data before returning the metadata object, receiving `params` and `searchParams` as **Promises** (that's been true since Next.js 15), plus a `parent: ResolvingMetadata` parameter that lets you read and merge against metadata resolved further up the route tree rather than overwriting it outright. For canonicalisation and internationalisation specifically, the metadata object supports `alternates.canonical` and `alternates.languages` — the latter is how you emit hreflang `<link>` tags without hand-writing them, which connects directly to the mandatory-return-link discipline covered in Rung 8. For the two files that describe the whole site rather than one route, Next.js uses file conventions: `sitemap.ts`, which returns a value typed as `MetadataRoute.Sitemap`, and `robots.ts`, which returns `MetadataRoute.Robots` — both generated in code rather than hand-maintained as static files, which matters once your route count is large enough that a hand-maintained sitemap silently drifts from reality.

On the caching side, Next.js 16 unified what used to be several separate mechanisms under **`cacheComponents`**. Partial Prerendering — the ability to serve a static shell instantly while a dynamic part of the same page streams in — is now folded into `cacheComponents` rather than being its own separate opt-in; the older flags `experimental.ppr` and `experimental_ppr` were **removed**, so any guide or codebase still referencing them is describing a prior version. `cacheComponents` is also what enables the `use cache` directive, which you mark on a function or component to say "cache this," paired with `cacheLife` to control how long, and `cacheTag` to control what invalidates it. The older `unstable_cache` API is **superseded** by `use cache` — if you're starting fresh in 16, `use cache` is the current surface, not the legacy one. None of this changes the underlying lens: whatever `cacheComponents` decides to serve from cache versus compute fresh is still just a specific implementation of the SSG/SSR/ISR spectrum above, wearing framework-specific names.

**Astro 7.x** — 7.0 shipped June 22, 2026 — takes a different default stance worth knowing as a contrast, without pinning an exact patch version: Astro's islands architecture defaults every component to static HTML, and JavaScript is something you opt a specific component *into*, rather than something the whole page ships by default. The practical consequence for this lesson's lens is that the "is it in the first response" question tends to already be answered correctly by default in Astro — most of the page simply is static HTML unless you deliberately hydrate a piece of it — whereas in a client-rendering-first framework, you have to deliberately claw content back into the first response. Neither approach is inherently correct; they're different defaults, and knowing which one your framework assumes tells you where the risk of an accidentally-CSR'd, accidentally-unindexable route is most likely to sneak in.

For the cost side of all of this — what hydration actually does to the browser's main thread, and what a slow TTFB does to perceived load time — see [Web Performance](../../web-performance/_index.md), which covers the critical rendering path and the measurement loop these rendering decisions ultimately get graded against.

---

## The workflow (copy this)

Follow these steps against a real application you have access to — your own project, or one you can inspect through dev tools and view-source.

**Step 1: Inventory your route groups, not your individual pages.**
Don't list every URL. List the *kinds* of routes: marketing pages, product/detail pages, search-results pages, category/listing pages, user-generated content pages, logged-in/authenticated pages, internal tools. Most applications have somewhere between four and ten distinct groups, even if they have thousands of individual pages.

**Step 2: For each group, answer "should this be indexed at all?" first.**
Before touching rendering strategy, decide indexability. Be honest — a lot of "we should probably think about how to render this" turns out to be "this route should never have been indexable in the first place," and once you settle that, the rendering question for that group stops being an SEO question.

**Step 3: For each indexable group, name the current rendering strategy.**
CSR, SSR, SSG, or ISR (or a framework-specific variant of one of these). If you don't know, check — view-source on a live URL and compare it to what's rendered in the browser after load. If view-source already contains the content, you're not looking at pure CSR for that route, whatever the framework's marketing claims.

**Step 4: For each group, state the actual change frequency and the tolerable staleness.**
How often does the underlying data actually change? And separately — this is the question people skip — how stale can the *indexed* copy be before it's a real problem, not a theoretical one? A blog post that's edited once a year tolerates a build-triggered SSG cycle fine. A price that changes hourly does not tolerate a staleness window measured in days.

**Step 5: Check the strategy against the frequency, and flag mismatches.**
Compare what you found in Step 3 against what you determined in Step 4. A route rendered as CSR that's actually a stable marketing page is over-engineered risk for no benefit. A route rendered as pure SSG with a data source that changes hourly, and no rebuild trigger tied to that change, is silently serving stale content to every crawler visit between builds. Name every mismatch you find.

**Step 6: Verify what the crawler actually receives.**
For at least one URL per route group, use URL Inspection in Search Console (or, at minimum, a direct fetch with no JavaScript execution, mimicking the first-response stage) to confirm what's actually in the first response versus what only appears after render. Don't trust the intended architecture — trust what's observed.

---

## Produce the artifact

Complete this template for a real application. This is also the lesson's handle — keep it, because Rung 5's canonicalisation work and Rung 8's architecture work both build on knowing what each route group actually renders and when.

```
# Rendering Decision Record — [Application Name]

## Route Group: _______________________________________________
Example URLs: _________________________________________________
Should this be indexed at all?  [ ] Yes   [ ] No
  If No: stop here for this group — rendering strategy is a UX/perf
  decision only, not an SEO one.

Current rendering strategy:  [ ] CSR  [ ] SSR  [ ] SSG  [ ] ISR
Actual data change frequency: _________________________________
Tolerable staleness before it's a real problem: _______________
Staleness window configured today (if ISR): ___________________

Content present in the first HTTP response (checked via
view-source or a no-JS fetch)?
  [ ] Full content   [ ] Partial   [ ] Shell only

Internal links present in the first HTTP response as real
<a href> elements?
  [ ] Yes, all   [ ] Some   [ ] No, JS-driven only

Metadata (title, canonical, meta description) present in the
first HTTP response?
  [ ] Yes   [ ] No — injected client-side

Mismatch found? (strategy doesn't fit the actual change
frequency, or the indexability decision)
  [ ] None   [ ] Yes: _________________________________________

Recommended change (if any), and why:
_______________________________________________________________

## (repeat this block for every route group)

## Summary
Groups audited: _______
Groups with a mismatch: _______
Highest-risk mismatch and why: _________________________________
```

A thorough pass across all of an application's route groups should take under an hour once you know what you're looking for. The value isn't the document itself — it's that "we render everything with the framework default" gets replaced with a specific, per-group, evidence-backed decision.

---

## Pitfalls

**Pitfall 1: Treating "our framework does SSR" as a fact about the whole application.**
The tell: someone says "we're an SSR app, so we're fine" as if that settles every route at once. Most real applications mix strategies across route groups, sometimes without anyone deciding to — a marketing site might be statically generated while its blog is server-rendered per request and its account settings page is pure client-rendered. The framework's *default* is not the same as an audited, deliberate decision for every group.
Fix: Do the per-route-group inventory in Step 1 before accepting any single-sentence summary of "how we render."

**Pitfall 2: Treating CSR as automatically catastrophic and over-migrating.**
The tell: a team proposes rewriting an entire client-rendered application to SSR or SSG the moment someone learns Google renders JavaScript "later." CSR is fragile and slow to update, not invisible — and for routes that shouldn't be indexed at all, or for logged-in experiences, the render-stage dependency costs nothing.
Fix: Apply the "should this be indexed at all" question first, per route group, before proposing any rewrite. Reserve migration effort for indexable routes where the fragility is actually costing something measurable — slow discovery, missed links, late metadata — not as a blanket precaution.

**Pitfall 3: Confusing a static shell with a fully static page.**
The tell: a page is described as "static" because the outer layout, nav, and footer are pre-rendered, while the actual content that matters — the product description, the article body — is fetched client-side after load. From a crawler's perspective, what matters is whether the specific content you want indexed is in the first response, not whether *some* HTML is.
Fix: When auditing a route in Step 6, check the actual content that carries the page's search value, not just whether view-source returns non-trivial HTML at all.

**Pitfall 4: Setting an ISR staleness window by convenience rather than by tolerance.**
The tell: a regeneration window gets set to "whatever the framework's example used" or "whatever felt reasonable," without anyone asking how stale the underlying data is allowed to get before it's actually wrong, not just old.
Fix: Answer Step 4's tolerable-staleness question explicitly, in units that mean something for that specific route's data (minutes, hours, days), before setting the window — and revisit it if the underlying data's change frequency shifts.

**Pitfall 5: Assuming a removed or renamed framework flag still works because an old tutorial says so.**
The tell: a codebase or a guide references `experimental.ppr` or `unstable_cache` in a Next.js 16 context. Both are gone or superseded — Partial Prerendering is folded into `cacheComponents`, and `use cache` supersedes `unstable_cache`. Framework internals move fast in this specific area, faster than most tutorials get updated.
Fix: Before relying on any specific API name in this lesson — or any lesson — check it against the framework's current documentation for the version you're actually running. Treat named APIs as version-pinned claims, not permanent facts.

**Pitfall 6: Deciding a rendering strategy without ever verifying what the crawler actually gets.**
The tell: a team designs a rendering architecture on paper, ships it, and never checks the real first response for a real URL. Intent and outcome diverge more often than people expect — a caching layer, a CDN rule, or a misconfigured render function can silently turn an intended SSG route into something that's actually serving a stale shell.
Fix: Step 6 and the flowchart's terminal "Verify with URL Inspection" node are not optional closing formalities. Confirm the architecture against a real observed response before calling the decision final.

---

## Terms used

- **First HTTP response**: The bytes a crawler receives the instant it requests a URL, before any client-side JavaScript executes. The central object of this lesson's lens — content, links, and metadata present here are fast and reliable; anything requiring a later stage is slower and more fragile.

- **Client-side rendering (CSR)**: A strategy where the server returns a near-empty HTML shell and JavaScript executing in the browser (or, for a crawler, in the render stage) builds the actual content. Not automatically invisible to Google, but fragile and slow to update, since content, links, and metadata all depend on a later, separately-scheduled render stage.

- **Static generation (SSG)**: A strategy where complete HTML is produced at build time and served unchanged until the next build. Puts content directly in the first response with no render-stage dependency; costs are build-time coupling, staleness between builds, and build duration at scale.

- **Server-side rendering (SSR)**: A strategy where complete HTML is generated per request, on the server, at request time. Content is present in the first response and reflects current data, at the cost of server time, TTFB risk, and requiring a deliberately designed caching layer.

- **Incremental regeneration (ISR)**: A strategy that serves a cached static copy and regenerates it in the background after a configured staleness window expires, with requests during regeneration still served the old copy until the new one is ready. Buys static-like economics with a bounded, deliberately-chosen staleness window.

- **Staleness window**: The maximum span of time an incrementally-regenerated page's cached content is allowed to lag the true underlying data before regeneration replaces it. A crawler visiting inside this window sees the stale copy, indistinguishable from a fresh one in the HTTP response itself.

- **TTFB (time to first byte)**: The time between a request being made and the first byte of the response arriving. Directly at risk under SSR, since the server must complete real work before responding; largely unaffected under SSG, since the response is already prepared.

- **Route group**: A category of routes within one application sharing a similar relationship to indexability, change frequency, and rendering needs (for example: marketing pages, product pages, search results, authenticated pages). The unit this lesson insists the rendering decision be made against — per group, not per project.

- **Metadata API** *(Next.js)*: The `export const metadata` (static) and `generateMetadata()` (async, dynamic) surfaces used to emit a route's title, description, canonical, and hreflang information, with `params`/`searchParams` delivered as Promises and a `parent: ResolvingMetadata` argument for merging against ancestor metadata.

- **`cacheComponents`** *(Next.js 16)*: The unified caching system that folds in Partial Prerendering and enables the `use cache` directive along with `cacheLife` and `cacheTag`; replaces the removed `experimental.ppr` / `experimental_ppr` flags and supersedes `unstable_cache`.

- **Islands architecture** *(Astro)*: A default-static rendering model where each component is static HTML unless individually opted into client-side hydration, in contrast to a default where the whole page ships as client-rendered unless individually opted out.

---

## Going deeper

**Read:** Revisit Rung 3's distinction between the crawl, render, and index stages before doing anything else in this lesson — this lesson's entire framing depends on treating rendering as a separately-scheduled stage, not something that happens simultaneously with crawling.

**Practice:** Run the workflow's Step 1 through Step 6 against a real application you have production access to, even a small one. Pay particular attention to Step 6 — most engineers are surprised by at least one route group where the intended architecture and the observed first response don't match.

**Compare frameworks directly:** If you have access to both a Next.js and an Astro project, view-source the same kind of route (say, a blog post) in each. Notice how much of the actual article content is present in the raw HTML by default in each framework, without you having done anything deliberate to put it there. That default is the clearest illustration of the difference between a client-rendering-first framework and an islands-first one.

**Bridge to Rung 5:** Every rendering strategy in this lesson produces HTML that must then answer a second question: is this URL the *one true copy* of this content, or does it collide with other URLs serving the same thing? A statically generated page reachable at both `/product/42` and `/product/42/` is still two URLs from a canonicalisation standpoint, no matter how well you answered the rendering question. Rung 5 picks up exactly there — the signal hierarchy that decides which URL wins when more than one candidate exists.
