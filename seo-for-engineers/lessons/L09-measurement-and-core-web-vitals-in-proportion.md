# Measurement, and Core Web Vitals in Proportion

> Search Console as the pipeline's source of truth, server logs for crawler behaviour, CrUX field data vs Lighthouse lab — and an honest account of how small the CWV ranking input really is.

**Tier:** Expert
**Lesson handle:** measurement-and-core-web-vitals-in-proportion

## Intuition

Every lesson before this one has been about the pipeline: crawling, rendering, indexing, canonicalisation, the access-control layer, metadata, architecture. That pipeline is mostly invisible to you while it runs. You ship a page, and somewhere between minutes and weeks later a decision gets made about it — crawled or not, rendered or not, indexed or not, this URL or that one chosen as canonical — and you were not in the room.

Search Console is the instrument panel for a process you don't otherwise get to watch. It doesn't run the pipeline; it reports what the pipeline already decided, per URL, with a reason attached. That's the whole value proposition: not "is my site doing well" in some vague aggregate sense, but "this specific URL — indexed or excluded, and if excluded, which of a fixed list of reasons."

Core Web Vitals measurement is a narrower instrument, and it has its own intuition worth getting right up front, because it's the part of this lesson most likely to arrive already miscalibrated: performance work is real, worth doing, and useful independent of SEO — pages that load fast and respond to input keep the humans who read them. But treating Core Web Vitals as a lever you pull to move rankings is treating a smoke detector as a thermostat. It measures something real. It does not control the thing you're trying to control, at anywhere near the magnitude people assume.

Think of it this way. If the crawl/render/index pipeline is the postal system deciding whether your letter gets delivered at all, Core Web Vitals is a note about how legible your handwriting was — genuinely worth improving, and it will occasionally be the deciding factor in a photo finish between two otherwise-identical letters, but it is not why your letter did or didn't arrive.

## What's actually happening

### Search Console as the evidence layer

Search Console exposes, per URL, the state the indexing pipeline landed on. The core report for this is coverage/indexing status, which buckets every URL Google has seen into **Indexed** or **Not indexed**, and for the not-indexed bucket, into one of a fixed set of exclusion reasons — things like the URL being blocked by robots.txt, returning a non-200 status, carrying a `noindex` directive, being a duplicate where Google chose a different canonical, or being crawled but not yet indexed. Each exclusion reason maps back to a mechanism you already have vocabulary for from earlier lessons: a `Disallow` rule, a status code Google treated as a removal signal, a robots meta tag, a canonicalisation decision.

The canonicalisation piece deserves its own callout because it's the one most engineers get wrong when reading the report for the first time. Search Console distinguishes between the **declared canonical** — the one you specified, whether via `rel="canonical"`, a redirect, or a sitemap entry — and the **chosen canonical** — the URL Google actually selected as canonical after weighing all the signals it saw (recall from Lesson 5 that redirects are the strongest signal, `rel="canonical"` a strong hint rather than a directive, and sitemap inclusion a weak signal). When these two disagree, that disagreement is itself diagnostic. It tells you Google either didn't trust your declared signal, or saw a stronger competing signal you didn't account for — duplicate content on another URL, a redirect chain pointing elsewhere, or an HTTPS/HTTP split where the wrong side accumulated the authority.

URL Inspection is the per-URL microscope. Point it at a single URL and it will show you the last crawl's status, the declared vs chosen canonical for that URL specifically, and — this is the part that matters most for the rendering questions from Lesson 3 and 4 — the **rendered HTML**, meaning the DOM after Google's headless Chromium executed your JavaScript, not just what your server sent over the wire. It also shows a screenshot of how the page rendered on a mobile viewport, which is your practical substitute now that the standalone Mobile-Friendly Test has been retired (mobile-first indexing has been universal since July 2024, so the mobile render is the only render that matters). If content you know exists in the rendered DOM isn't showing up in the URL Inspection rendered HTML, you've found a rendering-stage problem, not an indexing-stage problem — different fix, different lesson (back to Lesson 4).

Sitemap processing is reported separately: which sitemaps Google has fetched, when, how many URLs each contained, and how many of those were indexed versus excluded. This is where you catch a sitemap silently going stale — new content added to the site but never reflected in the sitemap, or a sitemap still listing URLs that have since 404'd.

Per-type enhancement reports cover the structured-data types you're eligible for and any markup errors Google's parser found — but check Lesson 7's grounding facts before trusting an enhancement report's framing: some previously-covered enhancement types (FAQ, HowTo) no longer exist as reports because the features themselves were retired, not because your markup broke.

### What Search Console cannot tell you

Search Console reports *decisions*, not *visits*. It cannot tell you how often Googlebot is hitting your server, what times of day, which user-agent string, or whether a given crawl attempt failed at the network layer before Google's systems ever logged a decision about it. For that you need **server logs** — the actual access log entries where Googlebot's requests appear as rows with a timestamp, a URL, a status code, and (if you verify it, since user-agent strings can be spoofed) a reverse-DNS-confirmed source IP.

Log analysis answers a different class of question than Search Console: crawl frequency and crawl budget questions. Is Googlebot visiting your new pages at all, and how quickly after publish? Is it re-crawling high-value pages often enough to catch updates? Is a large chunk of your crawl budget being burned on parameterised duplicate URLs, faceted-navigation combinations, or infinite calendar pages nobody asked it to visit? Search Console will tell you the *outcome* for URLs it decided about; it will not tell you *how often it showed up* or *what it requested that never resulted in a decision at all* (a request that times out, or that Googlebot abandons mid-crawl, doesn't necessarily surface in the coverage report the way a completed 404 does). If someone asks "is Google crawling us enough," the honest answer is "check the logs" — Search Console was not built to answer that question and guessing from it is a common and avoidable mistake.

### Search Generative AI performance reports

Search Console gained a new report surface, announced June 3, 2026, covering **impressions in AI Overviews and AI Mode**, plus generative AI features inside Discover. Use those two product names deliberately — **AI Overviews** and **AI Mode** — not "SGE," which was the name of the 2023–24 experimental product these evolved from and is no longer the current terminology.

The report gives you impressions broken down by page, country, device, and date. It does not give you click data — impressions only. That's a meaningful limitation if you're used to the standard Performance report's clicks/impressions/CTR/position quartet; for this surface you only get the exposure half of the picture, not the conversion half.

Two things this guide will not tell you, because the sourcing doesn't support it: who currently has access to see this report (rollout scope claims are unconfirmed), and whether there is any generally-available toggle to opt pages out of AI Overviews/AI Mode surfacing — if you've heard of such a control, treat it as unverified until you find it documented as shipped, not tested. Don't build a workflow around either claim.

### Core Web Vitals: the three metrics

Three metrics, each measuring a different kind of "did this feel fast":

- **LCP (Largest Contentful Paint)** — how long until the largest visible content element renders. Good: ≤ 2.5 seconds. Poor: > 4 seconds.
- **INP (Interaction to Next Paint)** — how long the page takes to visually respond to a user interaction, sampled across all interactions during the page's lifetime, not just the first one. Good: ≤ 200 ms. Poor: > 500 ms.
- **CLS (Cumulative Layout Shift)** — how much visible content unexpectedly moves around during load. Good: ≤ 0.1. Poor: > 0.25.

Assessment for all three happens at the **75th percentile** of real-user data — meaning a page is only "good" if three-quarters of the real visits it received met the threshold, not just the median or the best case. A page that's blazing fast for most users but chokes badly for one in five is not a "good" page under this framework, by design — the 75th-percentile bar exists specifically to catch pages that are fast in aggregate but bad for a meaningful slice of real traffic.

INP is worth flagging explicitly for anyone whose knowledge here is a couple years stale: it **fully replaced FID (First Input Delay)** as the responsiveness metric in March 2024. If you're reading a guide, a blog post, or an old internal doc that lists FID as one of the three Core Web Vitals, that document predates the change and should not be trusted for anything else it says about this topic either.

### Field data vs lab data — and which one counts

This is the distinction that trips up more engineers than any other part of Core Web Vitals, so it's worth being precise.

**Field data** (also called real-user monitoring, or RUM) comes from actual visits by actual Chrome users, aggregated by Google into **CrUX** — the Chrome User Experience Report. CrUX data is a **28-day rolling window**: at any given moment, the numbers you see represent real visits from real people over the trailing 28 days, continuously updating as new visits come in and old ones age out.

**Lab data** comes from a synthetic tool — most commonly Lighthouse — running your page once, on one simulated device/network profile, in a controlled environment with no real user attached. It's reproducible, it's fast to get, and it's useful for debugging *why* a page is slow, because it gives you a waterfall and a trace you can dig into. But it is not a measurement of what real visitors experienced, and it is not what feeds ranking systems.

**The ranking-relevant data is CrUX field data, not Lighthouse lab scores.** This is the single most important sentence in this lesson. **PageSpeed Insights** is the tool that shows you both side by side — a field-data summary sourced from CrUX where enough real-user data exists for the URL, plus a Lighthouse lab run underneath it — which makes it the right tool to reach for, but only if you're reading the field-data section and treating the lab section as a debugging aid rather than a ranking proxy.

Lighthouse itself has changed shape somewhat: its **Performance category has moved to what Google calls insight audits** — a restructuring of how performance findings are organized and presented — while the **SEO, Accessibility, and Best Practices categories were not affected** by that change and continue to work as they did. No specific Lighthouse version is asserted here; sources on the current version number conflict, and the exact number doesn't change anything about how you should use the tool.

### The proportion: how much this actually matters

Here is the part that requires resisting the instinct to over-correct once you've internalized "field data matters, lab data doesn't."

**Page Experience is no longer a named Google ranking system.** It was a named signal bundle in Google's own ranking-systems documentation for a period, and it was deprecated from that documentation in 2023. Consistent with that, the **Page Experience report was removed from Search Console** — but the **Core Web Vitals report and the HTTPS report remain**, because those two underlying signals are still tracked and still matter individually; they were simply un-bundled from the "Page Experience" packaging.

What that leaves you with: Core Web Vitals is a real ranking input, but by Google's own framing, other aspects of page experience beyond Core Web Vitals "don't directly help you rank higher." The realistic mental model is that Core Web Vitals functions closer to a tiebreaker among otherwise comparable pages than a lever with independent pulling power — it will not rescue a page that's thin, poorly matched to the query, or badly linked, and it will not sink a page that's an excellent match for the query just because it's a few hundred milliseconds slow at the 75th percentile.

Do not repeat specific traffic-lift numbers for passing Core Web Vitals, and do not repeat statistics about what percentage of sites currently fail a given threshold. Those figures circulate widely in marketing content and they are not sourced to anything Google has published. If you want to argue for prioritizing performance work, argue it on the terms that are actually verifiable and durable — real users convert less, bounce more, and trust a slow interface less, independent of any ranking effect — rather than a ranking-lift percentage that will not survive scrutiny.

## The workflow (copy this)

A four-question diagnostic routine, aimed at the tool that actually answers each question:

1. **Is a specific URL missing from search results?** Search Console → URL Inspection on that URL. Read the indexing status and the exclusion reason if it's excluded. If it's excluded for a canonicalisation reason, check declared vs chosen canonical next.
2. **Is Google choosing the wrong canonical?** Search Console → URL Inspection, declared-vs-chosen-canonical field on the affected URL, then the site-wide Indexing/Pages report filtered to the "duplicate, Google chose different canonical" exclusion category to see if it's a pattern or a one-off. Cross-reference against Lesson 5's signal-strength ordering to figure out which competing signal is winning.
3. **Did traffic drop?** Search Console → Performance report, filtered by page/query/date to isolate what changed, cross-checked against the Indexing report for the same date range in case a batch of URLs dropped out of the index around the same time. If neither report shows a change matching the drop, that's a sign to check server logs for a crawl-access problem (blocked robots.txt deploy, server errors, a bad redirect rule) that Search Console's own crawl-stats view might also surface.
4. **Is the page slow for real users?** PageSpeed Insights on the URL, reading the CrUX field-data section (28-day real-user p75) as the primary signal, and the Lighthouse lab section only to debug *why*, not to judge pass/fail. For crawler-specific behavior questions ("is Googlebot itself experiencing this slowness, how often is it visiting") switch to server logs — Search Console's field data describes real Chrome users, not crawler behavior.

## Produce the artifact

```mermaid
flowchart TD
    Start(["What's the symptom?"])
    Start --> Q1["Page missing from search results"]
    Start --> Q2["Wrong canonical chosen"]
    Start --> Q3["Traffic dropped"]
    Start --> Q4["Slow for real users"]

    Q1 --> A1["Search Console:<br/>URL Inspection<br/>-> indexing status +<br/>exclusion reason"]
    A1 --> A1b{"Exclusion reason?"}
    A1b -->|"Duplicate, canonical mismatch"| Q2
    A1b -->|"Blocked, 4xx/5xx, noindex"| A1c["Check robots.txt,<br/>status code, meta robots<br/>-Lesson 6/L02-"]

    Q2 --> A2["Search Console:<br/>declared vs chosen canonical<br/>on URL Inspection, then<br/>site-wide Indexing report<br/>filtered to duplicate-canonical"]

    Q3 --> A3["Search Console:<br/>Performance report<br/>filtered by page/query/date"]
    A3 --> A3b{"Matches an<br/>indexing change?"}
    A3b -->|Yes| A1
    A3b -->|"No signal found"| A3c["Server logs:<br/>crawl frequency,<br/>access failures,<br/>status-code trend"]

    Q4 --> A4["PageSpeed Insights:<br/>CrUX field p75<br/>-LCP / INP / CLS-"]
    A4 --> A4b{"Question is about<br/>crawler experience,<br/>not real users?"}
    A4b -->|Yes| A4c["Server logs:<br/>Googlebot request timing<br/>-not a CWV question at all-"]
    A4b -->|No| A4d["Lighthouse lab run:<br/>debug the *why*,<br/>not the ranking signal"]
```

```mermaid
sequenceDiagram
    participant User as Real Chrome user
    participant CrUX as CrUX (28-day window)
    participant PSI as PageSpeed Insights
    participant Eng as Engineer

    User->>User: Visits page, day 1
    User->>CrUX: Anonymized timing data reported
    Note over CrUX: Field data accumulates<br/>continuously over 28 days
    User->>User: Visits page, day 2
    User->>CrUX: More timing data reported
    Note over User,CrUX: ...hundreds/thousands of<br/>real visits over the window

    Eng->>PSI: Requests report for URL (day 28)
    PSI->>CrUX: Pull aggregated p75, trailing 28 days
    CrUX-->>PSI: LCP / INP / CLS at p75, real users
    PSI->>PSI: Also run one Lighthouse lab pass,<br/>single simulated device/network
    PSI-->>Eng: Field data (ranking-relevant) +<br/>lab data (debugging aid)

    Note over Eng: Field p75 might say "Poor LCP"<br/>while lab run says "Good LCP" -<br/>lab tested one profile once,<br/>field reflects real variance -<br/>slow connections, low-end devices,<br/>cache-cold visits, etc.
```

```mermaid
flowchart LR
    subgraph Lab["Lab data"]
        L1["Lighthouse"]
        L2["One synthetic run"]
        L3["Simulated device + network"]
        L4["Reproducible, good for debugging *why*"]
        L1 --> L2 --> L3 --> L4
    end

    subgraph Field["Field data"]
        F1["CrUX"]
        F2["Real Chrome users"]
        F3["28-day rolling window, p75"]
        F4["Reflects real variance across<br/>devices, networks, connection states"]
        F1 --> F2 --> F3 --> F4
    end

    F4 -.->|"Feeds ranking systems"| Rank(["Google ranking systems"])
    L4 -.->|"Does NOT feed ranking directly<br/>-debugging tool only-"| NoRank(["No direct ranking input"])

    style Rank fill:#2d5,stroke:#141,color:#000
    style NoRank fill:#999,stroke:#444,color:#000
```

## Pitfalls

**Treating Search Console's absence of a signal as proof of absence.** If URL Inspection shows "URL is not on Google" and gives no exclusion reason at all, that can mean Google hasn't gotten to it yet, not that it was actively rejected. Coverage states have a "discovered, not yet crawled" and "crawled, not yet indexed" character to them that's easy to misread as a hard failure.

**Reading crawl-frequency questions out of Search Console instead of logs.** Search Console tells you what Google decided about URLs it processed. It is not a log viewer. "How often is Googlebot hitting us" is a server-log question every time.

**Confusing the declared canonical with the chosen canonical and assuming your `rel="canonical"` is being obeyed.** It's a strong hint, not a directive (Lesson 5). URL Inspection will show you plainly when Google disagreed with you — read that field before assuming a bug in your tag.

**Calling the new AI report "SGE."** SGE was the 2023–24 experimental product name. The shipped surfaces are AI Overviews and AI Mode, and the June 2026 report is named for those. Using the old name in documentation or in conversation with anyone who works with the current product reads as out of date.

**Asserting who can see the Search Generative AI performance report, or that there's a shipped AI opt-out toggle.** Neither is confirmed. If you need to know either of these for a real decision, verify directly against current Google documentation rather than repeating something read secondhand.

**Chasing a perfect Lighthouse lab score as the goal.** A 100 in Lighthouse's lab run tells you almost nothing about what real users experienced, because it's one run, one simulated profile, no real network or device variance. The number that matters is the CrUX field p75 in PageSpeed Insights. A team that ships a green Lighthouse score and never checks the field-data tab can genuinely have a "poor" CWV assessment in Search Console's eyes while their local reports look perfect.

**Citing FID.** It was fully replaced by INP in March 2024. Any current CWV discussion that still lists FID as one of the three metrics is working from stale material — treat it as a signal to distrust the rest of that source too.

**Treating "Page Experience" as a still-current, named ranking system with its own Search Console report.** It isn't, and it doesn't. CWV and HTTPS reports survived the deprecation; the bundled "Page Experience" framing and its dedicated report did not.

**Repeating a specific traffic-lift percentage for passing Core Web Vitals, or a specific percentage of sites failing a threshold.** These numbers circulate constantly and are not traceable to Google. If a stakeholder asks for the ROI case on performance work, make it on conversion and user-trust grounds, which are actually defensible, rather than a ranking-lift number that isn't.

**Over-indexing performance work as an SEO project when it's really a product-quality project that happens to have a small SEO tailwind.** This isn't a reason to skip performance work — it's a reason to fund it, staff it, and message it correctly, rather than promising a ranking outcome it was never sized to deliver.

## Terms used

- **Search Console** — Google's free tool for site owners showing indexing status, search performance, and diagnostic reports per property and per URL.
- **Indexed / Not indexed** — the two top-level buckets Search Console's coverage report sorts every known URL into, with a specific exclusion reason attached to each not-indexed URL.
- **Declared canonical** — the canonical URL you specified for a page, via `rel="canonical"`, a redirect, or a sitemap entry.
- **Chosen canonical** — the canonical URL Google actually selected after weighing all available signals; may differ from the declared canonical.
- **URL Inspection** — the per-URL Search Console tool showing crawl status, canonical status, rendered HTML, and a mobile render screenshot.
- **Server logs** — raw access-log records of every request to your server, including Googlebot's, used for crawl-frequency and crawl-budget analysis that Search Console cannot provide.
- **AI Overviews** — the current Google Search feature surfacing AI-generated summaries directly in search results, drawing on the regular Search index.
- **AI Mode** — the current Google Search conversational/AI-driven search experience, distinct from AI Overviews, also index-backed.
- **SGE** — retired name (2023–24) for the experimental precursor to AI Overviews; avoid using it for current features.
- **CWV / Core Web Vitals** — the three user-experience metrics Google measures for ranking-relevant purposes: LCP, INP, CLS.
- **LCP (Largest Contentful Paint)** — time until the largest visible content element finishes rendering. Good ≤ 2.5s, poor > 4s.
- **INP (Interaction to Next Paint)** — responsiveness metric measuring visual response time across a page's interactions. Good ≤ 200ms, poor > 500ms. Replaced FID in March 2024.
- **CLS (Cumulative Layout Shift)** — measure of unexpected visual layout movement during page load. Good ≤ 0.1, poor > 0.25.
- **75th percentile (p75)** — the assessment threshold used for CWV: a page passes a metric only if 75% of measured real-user experiences met the "good" threshold.
- **CrUX (Chrome User Experience Report)** — Google's aggregation of real-user field performance data from actual Chrome visits, updated on a 28-day rolling window.
- **Field data** — performance data collected from real users in real conditions (i.e., CrUX). This is what's ranking-relevant.
- **Lab data** — performance data from a synthetic, single-run tool (i.e., Lighthouse) in a controlled environment. Useful for debugging, not ranking-relevant.
- **PageSpeed Insights** — Google's tool showing both CrUX field data and a Lighthouse lab run for a given URL.
- **Lighthouse** — Google's synthetic auditing tool; its Performance category moved to "insight audits," while SEO, Accessibility, and Best Practices categories were unaffected by that change.
- **Page Experience** — a formerly-named Google ranking-signal bundle, deprecated from Google's ranking-systems documentation in 2023; its dedicated Search Console report was removed, though the underlying Core Web Vitals and HTTPS reports remain.

## Going deeper

- [./L03-what-the-crawler-sees.md](./L03-what-the-crawler-sees.md) — for what "rendered HTML" in URL Inspection is actually showing you, and why it can differ from view-source.
- [./L04-rendering-architecture-through-an-seo-lens.md](./L04-rendering-architecture-through-an-seo-lens.md) — for web-performance framing at the architecture level: why rendering strategy (SSR/SSG/ISR) affects both what gets indexed and how fast it arrives for real users.
- [./L05-canonicalisation-and-duplicate-urls.md](./L05-canonicalisation-and-duplicate-urls.md) — for the signal-strength ordering behind why Search Console's declared-vs-chosen canonical fields disagree.
- [./L06-robots-sitemaps-and-directives.md](./L06-robots-sitemaps-and-directives.md) — for the mechanisms behind most of Search Console's exclusion reasons (blocked by robots.txt, noindex, sitemap issues).
- [./L10-migrations-risk-and-knowing-what-not-to-do.md](./L10-migrations-risk-and-knowing-what-not-to-do.md) — for how to read Search Console and logs together during a migration, when both indexing state and crawl behavior are in flux at once.
