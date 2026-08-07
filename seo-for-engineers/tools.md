# SEO for Engineers: Tools

> The staff engineer's instrument panel for a system you can't step through with a debugger — what each instrument actually tells you, and the one question it can never answer.

The core difficulty of this field is that the system under test is not yours. You cannot attach a debugger to Googlebot, single-step the render queue, or `console.log` inside the Web Rendering Service. Every tool on this page exists to compensate for that — each one is a window into a *different stage* of a pipeline you can only observe from the outside: crawling, rendering, indexing, and the search result itself. The recurring mistake this page is built to prevent is reaching for the wrong window — checking whether a page *looks* fine in a browser when the actual question is whether the crawler ever saw it, or squinting at rankings when the actual question is a 500 in your access logs. Match the tool to the pipeline stage, and most "SEO problems" resolve into ordinary engineering ones.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Raw HTTP client** (curl or equivalent) | What status code, headers, and redirect chain does this URL *actually* return, with no browser politeness applied? | First move on any "it's not indexing" or "redirect isn't working" report |
| **URL Inspection** (Search Console) | Is this specific URL indexed, what did Google render, and which canonical did it choose? | The single URL is the unit of the complaint — "why isn't *this* page showing up" |
| **Browser devtools, view-source vs rendered DOM** | What's in the initial HTML versus what only shows up after JavaScript runs? | Diagnosing whether content, links, or metadata depend on client-side rendering |
| **Bulk site crawler** | Across the *whole site*, which URLs return what status, what's their canonical, how deep are they linked? | Any audit at the scale of "how many," not "why does this one" |
| **Coverage / Index report** (Search Console) | Of everything Google knows about, what's indexed, what's excluded, and *why* was each exclusion made? | The complaint is about volume or pattern, not one URL — "half our product pages vanished" |
| **Rich Results Test** | Is this page's structured data valid, and does it currently qualify for a rich result type Google still supports? | Before shipping any JSON-LD, and whenever a rich result stops appearing |
| **PageSpeed Insights** | What does a real Chrome user experience (CrUX field data) versus what does a synthetic lab run measure (Lighthouse)? | Any Core Web Vitals question — and telling those two numbers apart is most of the job |
| **Server access logs** | What did crawlers *actually request*, when, how often, and what did your server return? | Ground truth for crawl behavior — the only tool Google doesn't mediate |

## Core tools, deeply

### The raw HTTP client

**What it is.** curl, or any tool that sends a bare HTTP request and shows you the unprocessed response — status line, headers, body — with none of a browser's helpful-but-concealing behavior: no following redirects silently, no executing JavaScript, no normalizing anything.

**How a staff engineer uses it.** This is the instrument for the layer everything else is built on. Before you reason about canonicals, rendering, or rankings, you confirm what the response line actually says, because a browser will cheerfully hide a redirect chain, a wrong status code, or a missing header behind a page that *looks* correct. You use it to walk a redirect by hand, one hop at a time, and count them — relevant the moment a chain approaches the documented 10-hop limit Google will follow before giving up. You use it to check whether a canonical is emitted via the `Link:` HTTP header on a non-HTML response, which no browser view will show you. And you use it to fetch `robots.txt` exactly as a crawler would, since a browser extension or ad-blocker can quietly alter what you think you're seeing.

**Power move.** Curl the URL *without* following redirects, one hop at a time, and write down every status code in the chain. A "the redirect doesn't work" report is, more often than a staff engineer would like to admit, a chain that's secretly five hops long with a 302 buried in the middle — which is weak canonicalization signal, not the strong 301 everyone assumed was there. You cannot see that in a browser tab, which follows and hides it in one smooth motion.

**Blind spot.** curl fetches with no JavaScript execution and no cookies unless you supply them, so it shows you the *initial HTML* — exactly what the crawl stage sees, and nothing about what rendering later adds or removes. If the actual defect lives in post-render content, curl will show you a perfectly reasonable-looking response while the real problem is invisible to it entirely. It answers "what did the server send," never "what did Google see after rendering."

### URL Inspection (Search Console)

**What it is.** A per-URL tool in Search Console that reports Google's actual, current relationship with one specific URL: whether it's indexed, the last crawl date, the rendered HTML and a mobile screenshot from the Web Rendering Service, which canonical Google chose versus the one the page declared, and — if excluded — the specific reason.

**How a staff engineer uses it.** This is the only tool that shows you Google's *own rendered output*, not your best guess at reproducing it. When a page depends on JavaScript, the question "did the crawler see the content" is not answerable by opening the page in a browser and eyeballing it — you have to ask Google what Google actually rendered, because the render happens on Google's schedule, using Google's evergreen Chromium, against Google's cached view of your assets. It's also the fastest way to catch the classic mismatch: you declared one canonical, Google silently chose another, and now you know exactly where to start looking, because `rel="canonical"` is a hint the tool will show you being overridden.

**Power move.** Pull the rendered HTML from URL Inspection and diff it against your own view-source. Anything present in one and missing from the other is not a hypothesis anymore — it's a confirmed, dated fact about what Google's renderer actually produced for that URL, on the last crawl it performed. That converts "I think this might be a rendering issue" into "here is the exact tag that's missing from Google's copy."

**Blind spot.** The rendered snapshot reflects the *last time Google crawled and rendered that URL*, which could be days or weeks old — Google publishes no figure for render-queue timing, so never assume the tool shows you "right now." A fix you shipped an hour ago will not appear here until Google gets around to it again, and there is no button that forces an immediate re-render on demand for ordinary pages.

### Browser devtools: view-source vs rendered DOM

**What it is.** The comparison between two views your own browser already gives you for free — `view-source:` (or a plain fetch), showing the initial HTML exactly as the server sent it, against the Elements/Inspector panel, showing the live DOM after all JavaScript has executed.

**How a staff engineer uses it.** This is the fastest local approximation of the crawl-then-render split, and it's the tool you reach for *before* burning a URL Inspection request, because you can iterate on it instantly while Google's version updates on Google's schedule. You use it to answer the load-bearing question from the rendering rung directly: is this content, this link, this piece of metadata present in the initial response, or does it only exist after the page has run? Anything only in the rendered DOM is on the slower, more fragile path — queued for a later, separate render stage rather than parsed immediately alongside the links Google harvests from raw HTML.

**Power move.** Check whether your primary navigation is real `<a href>` markup in view-source, or only appears once devtools shows you the rendered tree. Navigation built from `onClick` handlers or non-anchor elements is invisible to the link-harvesting pass that happens *before* rendering — which means whole sections of your site can be functionally undiscoverable no matter how well any individual page is optimized. This is usually the single highest-leverage five-minute check available on an unfamiliar codebase.

**Blind spot.** Your own browser's renderer is not Google's Web Rendering Service. It's the right *category* of check — initial HTML versus post-JS DOM — but not a guarantee of identical behavior, because the WRS is documented to cache assets aggressively and may ignore the caching headers you'd expect it to respect. A page that renders perfectly in your browser, freshly loaded with a warm network, is not proof of what a crawler holding a stale cached asset will produce. Treat this as a fast local signal, and confirm anything load-bearing against URL Inspection.

### The bulk site crawler

**What it is.** A tool (Screaming-Frog-style, or a scripted equivalent) that walks a whole site the way Googlebot walks it — following links, recording every URL's status code, canonical, redirect target, and outbound links — and hands you the results as one big table instead of one URL at a time.

**How a staff engineer uses it.** This is the instrument for questions of *pattern and scale*, which URL Inspection cannot answer because it only ever looks at one URL. You use it to find every redirect chain on the site in one pass, every page whose declared canonical doesn't match its actual URL, every orphan page nothing links to, and every soft 404 — a 200 response whose body reads like an error page, which no status-code check alone will catch. It's also the tool that turns "I think our pagination might be creating duplicates" into an actual count of how many near-duplicate URLs a faceted filter combination is generating.

**Power move.** Crawl the site and sort by click depth from the homepage. A page can be technically live, fully indexable, and completely correct, and still be effectively invisible to a crawler if nothing links to it — click depth is the practical lever for discovery, and no per-page inspection tool will ever surface "this page exists but nothing points at it" the way a full-site crawl does.

**Blind spot.** A bulk crawler follows links the same way a crawler *without JavaScript execution* would, unless it's specifically configured to render — and even then it's approximating Google's WRS, not reproducing it. It's also blind to anything gated behind authentication, and it can't tell you what's actually indexed versus merely crawlable by your own tool; a URL your crawler happily reaches may still be excluded on Google's side for reasons only the Coverage report knows.

### The Coverage / Index report (Search Console)

**What it is.** A site-wide report in Search Console listing every URL Google knows about, grouped by whether it's indexed, and — for everything excluded — the specific documented reason: blocked by robots.txt, marked `noindex`, a duplicate where Google chose a different canonical, a soft 404, a crawl anomaly, and others.

**How a staff engineer uses it.** This is the answer key for volume-shaped questions that a single-URL tool can't address — "why did our indexed count drop," "how many pages does Google think are duplicates of something else." It is also the tool that catches the single most expensive class of self-inflicted bug in this field: a `Disallow` in robots.txt prevents Google from ever fetching a page at all, which means it can never see a `noindex` tag, a canonical, or anything else on that page — blocking is not the same operation as de-indexing, and this report is where that confusion becomes visible as a specific, named exclusion reason rather than a mystery.

**Power move.** Filter the excluded list for "duplicate, Google chose different canonical than user" and read it against your actual canonical declarations. Every row is a place where your strongest available signal — a `rel="canonical"` hint — lost to something else, whether that's a redirect pointing elsewhere, a sitemap disagreement, or an implicit signal like an HTTPS/HTTP mismatch. That list is a direct, dated record of where your canonicalization strategy is actually failing, not where you assume it might be.

**Blind spot.** The report tells you Google's *current classification*, not the history of how a URL got there, and not a live count — it reflects Google's own processing schedule, so a fix shipped today will surface here on Google's timeline, not yours. It also can't distinguish "we did this on purpose" from "we did this by accident" — a `noindex` you meant to remove months ago and a `noindex` you're shipping deliberately today look identical in this report.

### The Rich Results Test

**What it is.** A validator that parses a page's structured data (typically JSON-LD), checks it against schema.org's vocabulary, and reports whether it's valid and whether it currently qualifies for one of the rich result types Google's Search actually supports today.

**How a staff engineer uses it.** The discipline this tool enforces is separating "valid schema.org markup" from "markup that currently earns anything in Search," because those are not the same claim and the gap between them changes over time as Google's supported gallery shrinks and grows. You run it before shipping any new structured data, and you run it again periodically against markup that's already live, because a type can silently stop qualifying for a rich result while the underlying schema.org type remains perfectly valid and the tool keeps validating it without complaint.

**Power move.** Re-run the test against structured data you shipped in a previous year, not just new work. This is how you catch a type that's quietly gone from decoration to dead weight — FAQ markup is the standing example, since `FAQPage` remains valid schema.org and will still pass validation, while the rich result it used to earn stopped appearing in Search. A page can carry markup that's technically correct and functionally worthless, and the only way to catch that is to periodically ask the question again rather than trusting a validation you ran once.

**Blind spot.** A pass here means the markup is well-formed and matches a type Google currently supports — it does not mean the rich result will actually appear. Eligibility for a rich result type is necessary, not sufficient; Google can still choose not to display it for a given page for reasons the validator has no visibility into.

### PageSpeed Insights (CrUX field data vs Lighthouse lab)

**What it is.** A tool that reports two genuinely different measurements side by side under one roof: CrUX field data, aggregated from real Chrome users who actually visited the page, and a Lighthouse lab run, a single synthetic page load on Google's infrastructure.

**How a staff engineer uses it.** The entire value of this tool is refusing to let those two numbers get conflated, because they answer different questions and only one of them is the ranking-relevant signal. Core Web Vitals thresholds — LCP, INP, CLS — are assessed on field data at the 75th percentile over a rolling window of real users; a Lighthouse score is one synthetic run on one connection profile and can disagree with field data by a wide margin. You reach for field data to know what's actually happening to real users and where you stand relative to the documented thresholds. You reach for the lab run to get a reproducible, debuggable trace of *why* — because field data gives you a percentile, not a waterfall.

**Power move.** When field and lab data disagree sharply, treat the gap itself as the finding. A page that passes comfortably in the lab but fails in the field usually means real users are on slower networks, older devices, or hitting a code path your synthetic run never exercises — and chasing the lab number in isolation will make you optimize for a user who doesn't exist while the real 75th percentile stays broken.

**Blind spot.** CrUX field data requires enough real traffic to a URL to report at all — low-traffic pages simply won't have it, and you're left with only the lab number, which is a single run and not a percentile of anything. Neither number, by itself, tells you how much passing or failing actually moves rankings; that relationship is real but is not a figure either tool will hand you, and quantitative lift claims you'll see quoted elsewhere are not something either tool substantiates.

### Server access logs

**What it is.** Your own web server or CDN's raw request logs, read for crawler traffic specifically — user-agent, URL requested, timestamp, status code returned, and how often each pattern recurs.

**How a staff engineer uses it.** This is the one instrument on this page that Google doesn't mediate at all — every other tool shows you Google's summary, Google's classification, or Google's rendered snapshot, all on Google's schedule. Logs show you the actual HTTP requests as they happened, in your own infrastructure, in real time. You use them to see whether a crawler is hitting a URL pattern at all, how often, and what your server actually returned on those specific requests — which is the ground truth Search Console's reports are themselves built from, one layer removed.

**Power move.** Filter logs for crawler user-agents against URLs that recently changed status code — a redirect you just shipped, a page you just marked `noindex`. Watching the crawler's actual re-fetch behavior against a real change is the closest thing available to watching the pipeline work in real time, rather than waiting for a report to catch up and summarize it for you days later.

**Blind spot.** A user-agent string is a claim, not a credential — logs alone don't verify that a request claiming to be a legitimate crawler actually came from one, and treating every self-identified crawler hit as gospel can mislead you if you're trying to reason precisely about real crawl behavior. Logs also only show you requests that reached your server; anything stopped upstream by a CDN, WAF, or edge rule never appears here at all, which makes logs blind to exactly the kind of infrastructure-layer block that's easy to introduce by accident.

## Choosing under pressure

```mermaid
flowchart TD
    Start["Something is wrong.<br/>Which instrument first?"] --> Q1{"Complaint about<br/>one URL, or a pattern<br/>across many?"}
    Q1 -->|"one URL"| Q2{"Is the question<br/>'what did Google see'<br/>or 'what did we send'?"}
    Q2 -->|"what did Google see"| URLI["URL Inspection —<br/>rendered HTML,<br/>chosen canonical"]
    Q2 -->|"what did we send"| CURL["Raw HTTP client —<br/>status, headers,<br/>redirect chain"]
    Q1 -->|"pattern, many URLs"| Q3{"Is it about what's<br/>indexed, or about<br/>what's crawlable?"}
    Q3 -->|"indexed / excluded"| COV["Coverage report —<br/>exclusion reasons<br/>at scale"]
    Q3 -->|"crawlable / linked"| CRAWL["Bulk crawler —<br/>status, canonical,<br/>click depth site-wide"]
    Start --> Q4{"Complaint is about<br/>speed or Core<br/>Web Vitals?"}
    Q4 -->|yes| PSI["PageSpeed Insights —<br/>separate field data<br/>from lab data first"]
    Start --> Q5{"Rich result<br/>stopped appearing?"}
    Q5 -->|yes| RRT["Rich Results Test —<br/>still valid? still<br/>a supported type?"]
    Start --> Q6{"Need ground truth<br/>on actual crawler<br/>requests, unmediated?"}
    Q6 -->|yes| LOGS["Server access logs —<br/>the only tool<br/>Google doesn't summarize"]
```

- **"This one page isn't ranking / isn't showing up."** URL Inspection first — indexed or not, and if not, the exact documented reason. Resist the urge to start with rankings; indexing is the precondition, and there's no point reasoning about rank for a URL that was never in the index to begin with.
- **"A redirect / canonical isn't working."** Raw HTTP client first, by hand, one hop at a time. A browser will silently follow and hide a chain; curl will show you every status code in it, including the weak 302 buried in the middle that everyone assumed was a clean 301.
- **"Our indexed count dropped" / "a whole section disappeared."** Coverage report first, filtered to the affected URL pattern, read for the specific exclusion reason. This is a volume question, and a single-URL tool cannot answer it — you need the report built for scale.
- **"It works in my browser but Google doesn't seem to see it."** View-source vs rendered DOM, then confirm against URL Inspection's rendered snapshot. Your browser's render is a fast local approximation, not proof; treat a clean local render as a hypothesis to confirm, not a conclusion.
- **"Core Web Vitals look bad" / "Lighthouse says X but users complain."** PageSpeed Insights, and explicitly separate the CrUX field number from the Lighthouse lab number before drawing any conclusion — they routinely disagree, and only the field number is what the documented thresholds are assessed against.
- **"A rich result vanished."** Rich Results Test first. Confirm the markup is still valid, then separately confirm the *type* is still in Google's current supported gallery — a type can stay valid schema.org while quietly losing its rich result eligibility.

## Setup that pays rent

None of these tools are useful if you only open them during an incident. The ones worth wiring in before you need them:

- **Verify Search Console on the property before you need it, not during the incident.** URL Inspection and the Coverage report are worthless the day something breaks if nobody set up verified access months earlier — this is a five-minute task with a long shelf life, and it's the one piece of setup every other item on this list assumes already exists.
- **Keep server access logs retained and filterable by crawler user-agent for longer than your default log rotation.** The logs are the one instrument Google doesn't mediate, and they're also the first thing rotated away by a default retention policy that was never tuned with this use case in mind. Decide the retention window before an investigation needs three-week-old data that's already gone.
- **Run the bulk crawler on a schedule, not just when something feels wrong.** A scheduled crawl turns "how many redirect chains do we have" from a multi-hour audit into a diff against last week's run — new orphans, new soft 404s, and new canonical mismatches show up as a delta instead of requiring a full re-audit from zero.
- **Re-run the Rich Results Test against markup that's already live, on a recurring basis, not only against new markup before shipping it.** Structured data doesn't announce when it stops earning anything; the schema stays valid while the rich result quietly disappears, and the only way to catch that drift is to keep re-asking the question.
- **Instrument the deploy pipeline to fingerprint asset filenames on every build.** This is the documented mitigation for the Web Rendering Service's aggressive caching — if a new build reuses old filenames, you're relying on the renderer to respect cache headers it may simply ignore, and there's no tool on this page that will surface a stale-asset bug faster than not having this in place in the first place.
- **Before touching a `Disallow` rule, check the Coverage report for what's currently indexed under that path.** This is the setup step that prevents the classic mistake: blocking a path you want de-indexed instead of serving `noindex` and letting Google fetch it long enough to see the instruction. A thirty-second check against a report you already have beats discovering, weeks later, that the block preserved exactly what you were trying to remove.

For the concept-by-concept build-up these instruments plug into, see [the concepts ladder](./concepts.md). To self-assess where you actually stand, see [the rubric](./rubric.md).
