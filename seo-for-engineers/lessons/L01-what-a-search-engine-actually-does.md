# What a Search Engine Actually Does

> Search is a five-stage pipeline — discovery, crawling, rendering, indexing, ranking — and the first engineering reflex worth building is asking which stage failed before proposing any fix.

**Tier:** Beginner | **Lesson handle:** `what-a-search-engine-actually-does`

## Intuition

Picture a library that never stops growing. Someone has to find out a new book exists, walk over and physically retrieve a copy, read it well enough to know what it's about, file it onto the right shelf under the right subject heading, and only then can a librarian recommend it to a patron who walks up and asks a question. Five separate jobs, done by different people, at different times, and each one can go wrong without the others even noticing. The person who finds new books can fail to notice one exists. The retriever can show up and find the door locked. The reader might not be able to make sense of a book written in an unfamiliar script. The filer can misfile a perfectly good book into an aisle nobody browses. And even a flawlessly filed, perfectly summarized book on a subject nobody asks about will never get recommended — not because anything went wrong, but because there was never a "right" answer to give.

That library is Google Search, and the five jobs are discovery, crawling, rendering, indexing, and ranking. Most engineers new to this domain treat "SEO" as one undifferentiated thing — the page either "does SEO" or it doesn't, it either "ranks" or it's "invisible." That framing is the single biggest source of wasted effort in this field, because it collapses five independently-failing systems into one imaginary dial. A page can fail at any one of these five stages for entirely different, non-overlapping reasons, and the fix for a discovery failure looks nothing like the fix for a ranking failure. Learning to tell them apart — quickly, from evidence, before touching any code — is the actual skill this whole guide is teaching. Everything else in this guide is detail underneath this one shape.

There's a second thing bound up in the library metaphor that's easy to miss: filing a book correctly (indexing it) is not the same act as recommending it (ranking it). A librarian doesn't recommend every book on the shelf to every visitor — they recommend the one that best answers what the visitor asked. Filing is bookkeeping; recommending is judgment. A book can be perfectly filed and never recommended to anyone, forever, and that's not a filing failure. Confusing "it's in the index" with "it should rank" is the second biggest source of wasted engineering time in this field, and this lesson exists mostly to prevent both confusions before you go build anything.

## What's actually happening

### The pipeline, stage by stage

A URL's life, from the moment it's created to the moment (if ever) it answers someone's search, moves through five distinct stages. None of them is optional and none of them is guaranteed.

**1. Discovery.** Before Google can do anything with a URL, it has to find out the URL exists. This happens through links (Google follows `<a href>` links it finds on pages it already knows about), through a submitted sitemap, or through a redirect that points at a new location. A URL that nothing links to and that appears in no sitemap is, to Google, invisible — not blocked, not penalized, just never found. This is the stage most engineers forget is a stage at all, because in their own mental model the page obviously exists — they built it. Google has no such privilege. It only knows what it has been shown a path to.

**2. Crawling.** Once a URL is known, Google has to actually fetch it — send an HTTP request and get a response, exactly the way any HTTP client does. This is where `robots.txt` decides whether Googlebot is even allowed to ask, and where the response's status code determines what happens next: a `200` moves the URL forward, a `404` or `410` gets it dropped, a `301` sends Google chasing the redirect target instead. Crawling is a network operation with all the ordinary network failure modes — timeouts, wrong status codes, servers that are down, servers that are slow. None of that has anything to do with content quality; it's plumbing.

**3. Rendering.** If the page's real content depends on JavaScript running in a browser, the initial HTML fetched during crawling is not the whole story — Google has to separately execute that JavaScript to see what a user's browser would see. Google does this with a **headless evergreen Chromium** browser it calls the Web Rendering Service (WRS), and — this is the detail that trips people up — rendering happens **later and separately** from crawling, not at the same moment. A page can be crawled successfully (server returned `200`, content fetched fine) and then fail or lag at rendering, because rendering is a distinct queued step with its own resource budget. Static pages that don't depend on client-side JavaScript for their content effectively skip this stage's risk entirely — there's nothing extra for the renderer to add.

**4. Indexing.** Once Google has the final content — whether that came straight from the initial HTML or required rendering to produce — it decides whether and how to store the page. This is where duplicate URLs get consolidated against each other, where a canonical gets chosen, where the page's content gets understood well enough to be matched against future queries. A URL can be crawled and rendered successfully and still not get indexed, most often because Google decided it's a duplicate of something else already in the index, or judged the content too thin to be worth storing separately.

**5. Ranking.** Only indexed pages are even eligible to be shown for a search query, and being indexed does not mean being shown. Ranking is the moment-by-moment judgment of which indexed pages, out of everything that could plausibly answer a given query, get shown and in what order. This stage is where topic relevance, writing quality, user intent match, freshness, and the site's accumulated authority (things like external links pointing at it) all get weighed against each other and against every other page competing for the same query.

```mermaid
flowchart TD
    A["URL discovered<br/>(link, sitemap, redirect)"] --> B{"robots.txt<br/>allows fetch?"}
    B -->|no| B1["Not crawled.<br/>Directives on the page<br/>are never seen."]
    B -->|yes| C["Crawl: HTTP fetch"]
    C --> D{"Status code?"}
    D -->|"3xx"| D1["Follow redirect<br/>(up to 10 hops)"]
    D1 --> C
    D -->|"4xx / 410"| D2["Dropped from index,<br/>crawl frequency falls"]
    D -->|"429 / 5xx"| D3["Crawl rate cut, URL kept —<br/>eventually dropped if persistent"]
    D -->|"200"| E["Parse initial HTML:<br/>links, metadata, directives"]
    E --> F["Render queue"]
    F --> G["Render: headless<br/>evergreen Chromium"]
    G --> H["Index: dedupe, canonicalise,<br/>understand"]
    H --> I["Eligible for ranking"]
    E -.->|"links found here<br/>are crawled sooner"| A
```

Notice the dashed feedback edge in that diagram. Discovery isn't a one-time event that happens before crawling starts — every page Google successfully crawls and parses is itself a source of new links, which feeds new discoveries back into the front of the pipeline. This is why internal linking (Rung 8's subject) matters so much: a page linked from nowhere never gets this feedback loop working in its favor, no matter how good the page is.

### Why "which stage failed" is the load-bearing question

Here's the reflex this lesson is really trying to install. "Google cannot fetch this" and "we rank ninth for this" sound like they're both in the category of "SEO problems," and they are — in the sense that a general contractor and a electrician both work on houses. But they share essentially no diagnostic tools and no remedies. If a page is failing to be *fetched*, the fix lives in `robots.txt`, DNS, server uptime, or a firewall rule — nowhere near the words on the page. If a page is ranking ninth, the page is already indexed, already eligible, already competing — and the fix, if there even is an engineering fix, lives in a completely different place, if it exists in engineering at all.

Treat every "this isn't doing well in search" report as an unopened box with five possible contents, and open it in order: was it ever discovered? Was it successfully crawled? Did it need rendering, and did rendering succeed? Did it get indexed, or did it get folded into a duplicate? Only once you've confirmed a page cleared all four of those does "why doesn't it rank better" become a meaningful, answerable question — and even then, the honest answer is often "that's not an engineering question anymore," which the next section makes precise.

```mermaid
stateDiagram-v2
    [*] --> Undiscovered
    Undiscovered --> Discovered: found via link,<br/>sitemap, or redirect
    Discovered --> Crawled: robots.txt allows,<br/>HTTP fetch succeeds (200)
    Discovered --> Undiscovered: never fetched —<br/>discovery alone changes nothing
    Crawled --> Rendered: needs JS,<br/>WRS executes it
    Crawled --> Indexed: static content,<br/>renders trivially
    Rendered --> Indexed: rendered content<br/>captured
    Indexed --> Canonical: chosen as the<br/>representative URL
    Indexed --> Duplicate: consolidated into<br/>another URL's signals
    Canonical --> Dropped: 404/410, persistent<br/>5xx, or deindex request
    Duplicate --> Dropped: canonical target<br/>itself gets dropped
    Dropped --> [*]
    Canonical --> [*]: eligible for ranking —<br/>ranking is a separate,<br/>ongoing judgment, not<br/>a state a URL "reaches"
```

That last transition out of `Canonical` is deliberately drawn as an exit rather than a box labeled "Ranked." Ranking isn't a state a URL settles into the way it settles into "Indexed" — it's re-evaluated continuously, per query, against every other page in contention. A URL doesn't "become ranked" the way it "becomes indexed." It becomes *eligible*, and then the ranking systems decide, query by query, whether and where to show it.

### Indexing is a precondition, never a cause

This is worth stating as bluntly as possible because the intuition fights it: **being indexed makes ranking possible, but it does not make ranking likely, and it never makes ranking happen.** A page that is flawlessly discovered, cleanly crawled, correctly rendered, and properly indexed — every engineering box checked — can still rank for nothing at all, if nobody is searching for what it's about, or if a hundred other pages already answer that query better. That's not a bug in the pipeline. That's the pipeline working exactly as designed: it filed the book perfectly, and the librarian simply had no reason to hand it to anyone.

This distinction is the reason the ownership boundary in the next section exists at all. If indexing guaranteed ranking, there would be no boundary to draw — engineering would own the whole outcome. It doesn't, and so engineering doesn't.

### The ownership boundary

Given five stages, here is a fairly clean split of who is actually equipped to move each lever.

**Engineers own:** fetchability (is the server up, is `robots.txt` correctly configured, does DNS resolve); status codes and redirects (does a moved page correctly say so); URL design (are URLs stable, are they duplicated by accident); what's present in the first HTTP response versus what depends on client-side rendering; the choice of rendering strategy for a given route; markup and structured data; the shape of the site's internal link graph; and migration safety — the discipline of moving or restructuring a site without silently breaking the four stages before ranking.

**Content and marketing own:** topic selection (is this something people search for at all); search intent match (does the page actually answer what the query implies the searcher wants); writing quality; freshness (does the content get updated as the subject changes); and the external links and brand recognition that accumulate over time and feed into ranking systems no markup change can substitute for.

```mermaid
flowchart LR
    subgraph EngLevers["Engineer-owned levers"]
        E1["Fetchability &<br/>server uptime"]
        E2["Status codes &<br/>redirects"]
        E3["URL design &<br/>stability"]
        E4["First-response<br/>content"]
        E5["Rendering<br/>strategy"]
        E6["Markup &<br/>structured data"]
        E7["Site graph<br/>shape"]
        E8["Migration<br/>safety"]
    end
    subgraph ContentLevers["Content/marketing-owned levers"]
        C1["Topic<br/>selection"]
        C2["Search intent<br/>match"]
        C3["Writing<br/>quality"]
        C4["Freshness"]
        C5["External links<br/>& brand"]
    end
    EngLevers --> IDX["Indexed<br/>(precondition)"]
    ContentLevers --> IDX
    IDX --> RANK["Ranked<br/>(never guaranteed by<br/>the precondition alone)"]
```

Both columns feed into the same "Indexed" node, and that node feeds into "Ranked" — but notice the arrow only goes one direction and the label says *precondition*, not *cause*. A site with a broken engineering column never gets indexed no matter how good the content is. A site with a flawless engineering column and a weak content column gets indexed easily and still doesn't rank. Neither column alone is sufficient; the engineering column alone is not even close to sufficient, and knowing that up front will save you from ever promising a ranking outcome as a deliverable of a code change.

Being precise about this boundary isn't about staying in your lane defensively — it's that handing back a request that isn't actually an engineering problem, clearly and with the reasoning attached, is a more useful response than quietly trying to solve it with markup and failing. "We rank ninth for this competitive term" is very often a request that no code change will satisfy, and knowing that immediately, rather than after a sprint, is the entire value of understanding this boundary.

### Mobile-first indexing: the mobile rendering IS the page

One structural fact from Google's own infrastructure changes what "the page" even means for indexing purposes. **Google has indexed mobile-first universally since July 2024** — meaning the version of your page that Google's crawler and renderer use to evaluate and index content is the *mobile* version, not the desktop version, for every site, unconditionally.

The practical consequence lands hardest on responsive sites that hide content on small screens for space or UX reasons — a common pattern being a desktop sidebar, a secondary table, or supplementary text that's collapsed or removed entirely below some breakpoint. If that content doesn't exist in the mobile rendering, it may not exist to Google at all, regardless of how complete and rich the desktop version is. The desktop version is no longer the reference copy; the mobile version is. If you've ever built a component that renders conditionally based on viewport width and stripped content out entirely (rather than just visually collapsing it, say behind an expandable section that's still in the DOM) for the mobile case, that's exactly the pattern to go check.

This also retires a once-standard verification tool: the **Mobile-Friendly Test was retired in December 2023** and its dedicated URL removed in 2024, so any workflow, blog post, or internal wiki page still pointing engineers at it is out of date. The current verification path is **URL Inspection** inside Search Console, which shows you the actual rendered result — including a mobile screenshot — that Google produced for a given URL, and **PageSpeed Insights** for the performance side of the same question.

> **Common misconception:** "Mobile-first indexing means Google prefers mobile-optimized sites in rankings." That's not what the term means. Mobile-first indexing is about which *version* of your page Google uses as the source of truth for crawling, rendering, and indexing — not a ranking preference for mobile-friendly design. A site with no separate mobile experience at all (a single responsive layout, or even a desktop-only layout that happens to still function on a phone) is still evaluated using what Googlebot's mobile-equivalent rendering produces. The risk isn't "not being mobile-friendly enough to rank" — it's "silently deleting content from the only version of the page Google actually looks at."

### A brief, careful note on AI-powered search surfaces

It's worth saying plainly, because it's a common source of new confusion: features like AI Overviews and AI Mode in Google Search draw on the regular Search index, reached via the same Googlebot crawler this whole pipeline describes. There is no separate discovery, crawling, or indexing pipeline feeding those surfaces that bypasses the one described above — a page has to clear the same discovery-crawl-render-index stages to be eligible to be drawn on there as anywhere else in Search. Beyond that — exactly how those surfaces select or weight what to draw on and cite — is not something to assert confidently, and this guide won't.

## The workflow (copy this)

The goal here isn't to memorize the five stages — it's to build the habit of actually walking through them, in order, before doing anything else, whenever a page "isn't showing up" the way someone expected.

**1. Confirm discovery.** Search `site:yourdomain.com/the/specific/path` in Google. No results for that exact URL is your first real signal — it might never have been discovered, or it was discovered and then dropped. This doesn't yet tell you which; it tells you to look further left in the pipeline before anything else.

**2. Confirm crawlability and status code.** Check whether `robots.txt` blocks the path (fetch it directly and read it — don't guess), and separately confirm what status code the URL itself actually returns. A `curl -I` against the URL (or an equivalent tool) tells you in seconds whether it's a `200`, a redirect, or an error — and if it's a redirect, whether it resolves cleanly or bounces through a chain.

**3. Confirm what's in the initial response versus what needs rendering.** View the page's raw HTML source (not the browser's inspected, post-JavaScript DOM) and check whether the content you care about — the text, the links, the metadata — is actually present there, or whether it only appears after JavaScript runs. This is the exact question Rung 3 spends a full lesson on; for now, just get in the habit of checking view-source before assuming.

**4. Check indexing status directly, don't guess.** Use URL Inspection in Search Console on the specific URL. It will tell you, in Google's own words, whether the URL is indexed, and if not, the specific documented reason — discovered-but-not-indexed, crawled-but-not-indexed, duplicate without a user-selected canonical, and so on. This single tool answers stages 1 through 4 more reliably than any amount of external guessing.

**5. Only now, ask about ranking.** If the URL Inspection tool confirms the page is indexed and eligible, and it still isn't appearing for a query you expected it to, that's the point where the question genuinely shifts away from "did the pipeline work" toward "is this actually the best answer to this query, compared to everything else competing for it" — which is a content and relevance question, not a plumbing one.

Do these five checks, in this order, before writing a line of code or opening a ticket titled "fix SEO for this page." Most of the time the answer turns out to live in step 1, 2, or 3, and it's a fast, mechanical fix. Occasionally it turns out to live in step 5, and the honest answer is that there's no engineering fix to make.

## Produce the artifact

Pick one real page — from a site you work on, or any live site if you don't have one handy — and write a one-paragraph diagnosis for it using this lesson's framework, structured exactly like this:

1. **The stage.** Name the single pipeline stage (discovery, crawling, rendering, indexing, or ranking) where you believe the page currently stands, or the stage where it's failing if it's not appearing the way you'd expect.
2. **The evidence.** State the specific check from the workflow above that supports naming that stage — a `site:` search result, a status code, a view-source diff, or a Search Console URL Inspection result. Not a guess; an observation.
3. **The ownership call.** State plainly whether the fix, if there is one, belongs to engineering or to content/marketing, using the boundary drawn above.

Three sentences, evidence-backed, ending in an ownership call. This is the exact discipline the rest of this guide builds on — every later rung assumes you can do this diagnosis reflexively before reaching for its specific tools.

## Pitfalls

- **Treating "SEO" as one dial.** The most common and most expensive mistake in this field is reaching for a generic fix — "let's improve our SEO" — without first identifying which of the five stages is actually broken. A metadata change does nothing for a discovery failure; a redirect fix does nothing for a ranking problem.
- **Assuming indexed means ranking-eligible-and-competitive.** Indexed only means "in the index, technically eligible to be shown." It says nothing about whether the page will actually be selected for any given query. Don't report "we got it indexed" as if the job is done when the actual ask was "we want this to rank."
- **Assuming ranking problems have engineering fixes.** Once a page clears discovery, crawling, rendering, and indexing, most remaining shortfalls are about relevance, quality, and authority — categories engineering markup cannot manufacture. Recognizing this and saying so is more valuable than quietly trying anyway and producing nothing.
- **Building or auditing only the desktop version.** Because indexing is mobile-first universally, checking that content exists on desktop tells you nothing about whether Google can see it. Always check the mobile rendering specifically — the desktop version's completeness is no longer evidence of anything for indexing purposes.
- **Reaching for the Mobile-Friendly Test.** It's retired. Reaching for URL Inspection and PageSpeed Insights instead isn't a minor tooling preference — the old tool's URL is gone, so following outdated instructions here will simply fail with no useful signal.
- **Skipping straight to step 5 of the workflow.** It's tempting to jump straight to "is this good content" when a page underperforms, because that's the intuitive, human-legible question. Discipline yourself to rule out the four mechanical stages first — they're faster to check and far more often the actual answer.

## Terms used

- **Discovery** — the stage at which Google becomes aware a URL exists, via a link, a submitted sitemap, or a redirect target. A URL nothing points to is never discovered.
- **Crawling** — Googlebot's HTTP fetch of a URL: the request, the response, the status code. Governed by `robots.txt` and ordinary network conditions.
- **Rendering** — the later, separate step in which Google's headless evergreen Chromium (the Web Rendering Service, WRS) executes a page's JavaScript to see what a browser would ultimately show.
- **Indexing** — storing a page's understood content, deduplicating it against other URLs, and choosing a canonical representative, making the page technically eligible to be shown for future queries.
- **Ranking** — the ongoing, per-query judgment of which indexed pages best answer a given search, and in what order — never a fixed state a page permanently reaches.
- **Web Rendering Service (WRS)** — Google's name for the headless evergreen Chromium browser that performs the rendering stage.
- **Mobile-first indexing** — Google's practice, universal since July 2024, of using the mobile rendering of a page as the version it crawls, renders, and indexes, for every site.
- **URL Inspection** — the Search Console tool that reports a specific URL's actual crawl, render, and index status, including the rendered mobile screenshot — the current replacement for the retired Mobile-Friendly Test.
- **AI Overviews / AI Mode** — Google Search features that draw on the regular Search index via Googlebot; not a separate crawling or indexing pipeline.

## Going deeper

- **Google Search Central's crawling, indexing, and rendering documentation** (developers.google.com/search/docs/crawling-indexing) — the authoritative, current source for every stage described in this lesson; check it directly rather than trusting any secondary summary, including this one, once details start to matter.
- **URL Inspection in Search Console** — the single most useful tool for turning "I think this page isn't indexed" into an actual, evidenced answer. Worth opening on a real property and inspecting a handful of URLs just to see the range of statuses it reports.
- **Rung 2 of this guide** picks up exactly where crawling's status-code branch leaves off here, and goes deep on what each code does to a URL's standing.
- **Rung 3 of this guide** takes the crawling-versus-rendering distinction introduced here and drills into exactly what the crawler sees versus what a browser sees, with a concrete side-by-side workflow.
