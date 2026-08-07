# The Access-Control Layer — robots.txt, Sitemaps, and Robots Directives

> The three mechanisms that decide fetching, indexing and discovery — and the Disallow-hides-noindex trap that is the defining engineer error in this field.

**Tier:** Advanced  ·  **Lesson handle:** A single table auditing a real site's robots.txt, sitemap and directive layer together, columns crawlable / indexable / in-sitemap, with every disagreeing row flagged.

---

## Intuition

Picture a building with three completely separate systems, run by three separate departments, that everyone on the outside assumes is one system.

There is a **security desk at the front door**. It decides who is allowed to physically enter the lobby. It has a clipboard with rules like "deliveries allowed, solicitors not allowed." That is robots.txt. It controls **whether the crawler is permitted to walk in and fetch a page at all**.

There is a **sign on each office door**, posted by the occupant of that specific office, that says things like "do not list this office in the building directory" or "list this office, but don't photograph the whiteboard." That is the robots meta tag / `X-Robots-Tag`. It controls **what happens to a page after someone has already gotten inside and looked at it** — specifically, whether it gets filed into the public index and how.

And there is a **building directory in the lobby**, a printed list someone in facilities maintains, suggesting "these are the offices worth visiting, and here's roughly when each one was last renovated." That is the sitemap. It is a **suggestion for where to look**, not a guarantee of entry and not a command to file anything.

Now here is the disaster scenario that gives this lesson its reason for existing. Someone decides Office 4B needs to disappear from the directory. They walk down to the front desk and tell security: "Don't let anyone into 4B anymore." Security complies. But the sign that says "do not list this office" is *taped to the inside of 4B's door*. Nobody can get in to read it, because security is now turning people away at the lobby. The office is still fully renovated, still fully staffed, still in the directory from last month's print run, and the building's records still list it as active — because the one instruction that would have gotten it removed from the directory can never be delivered. Blocking the door did not delete the office. It just made the "please delete me" note unreachable.

That is exactly what happens when an engineer adds a `Disallow` rule for a page they want gone. Google can no longer fetch the page, which means Google can no longer see the `noindex` tag sitting in that page's `<head>`. The page can persist in the index indefinitely, because the removal instruction is locked behind the very block that was supposed to help.

Three separate systems. Three separate departments. Confuse them and you get exactly this kind of quiet, expensive mistake.

---

## What's actually happening

### The hard separation, stated as a rule you can recite

Memorize this sentence, because the rest of the lesson is elaboration on it:

**robots.txt controls fetching. Robots directives control indexing. Sitemaps suggest discovery.**

Nothing in that sentence is optional and nothing overlaps. robots.txt never touches whether a URL is indexed — it only ever decides whether the crawler is allowed to make the HTTP request in the first place. The robots meta tag and `X-Robots-Tag` header never touch whether the crawler can reach a URL — they only ever apply once a page has already been successfully fetched, and they instruct what to do with it afterward. Sitemaps never force anything — they are a hint about which URLs exist and roughly how important or recent they are, and Google is free to ignore, deprioritize, or never get around to any URL in one.

If you keep those three lanes distinct in your head, the trap in the next section becomes obvious rather than surprising.

### robots.txt: RFC 9309 and what Google actually enforces

robots.txt is not folklore anymore — it is a standardized protocol, **RFC 9309**. That matters because it means the rules below are not "how Google happens to behave," they are documented, specified behavior, and you can hold a deploy accountable to them.

**The fields.** Google's robots.txt parser supports exactly four fields: `user-agent`, `allow`, `disallow`, and `sitemap`. That is the complete list. Anything else you put in the file — a `crawl-delay` line, a comment-only directive, a made-up field a blog post told you about — is simply not something Google's supported field list includes. Phrase that precisely to yourself: it is not that Google actively "ignores" `crawl-delay` with some punitive intent, it is that the field is not among the ones the parser recognizes at all. Don't rely on it to throttle Googlebot.

**The size limit.** Google enforces a **500 KiB** limit on the file. Content past that point is simply not read. If your robots.txt is auto-generated from a large exclusion list — a CMS that appends one `Disallow` line per deprecated URL, say — and it silently grows past 500 KiB, everything after the cutoff stops applying and you will not get an error telling you so.

**The caching window.** Google caches a fetched robots.txt for **up to 24 hours**. If you push an emergency change to unblock a page, do not expect it to take effect instantly — there can be a window of up to a day where the crawler is still obeying the old file.

**Wildcards.** Two wildcard characters are supported: `*` matches any sequence of characters, and `$` anchors a match to the end of the URL. `Disallow: /search*` blocks anything starting with `/search`; `Disallow: /*.pdf$` blocks any URL ending in `.pdf` regardless of what comes before it.

**Conflict resolution.** When multiple rules could apply to the same URL, Google resolves the conflict by **longest matching path** — the more specific rule wins, regardless of whether it's an `allow` or a `disallow`. If two rules of exactly equal path length conflict, **the least restrictive rule wins the tie** — meaning `allow` beats `disallow` when they're the same length. This is worth internalizing precisely, because it is easy to assume `disallow` always wins ties, and that assumption is backwards.

**Failure behavior — this is the part that bites during incidents.** robots.txt fetch failures are not all treated the same:

- A **4xx response (except 429)** — most commonly a **404** — is treated as **"no robots.txt exists at all."** That means everything is implicitly allowed. This sounds harmless until you realize the inverse failure mode: a misconfigured deploy that makes your robots.txt return 404 does not "fail closed," it fails wide open. Everything you thought was blocked becomes crawlable.
- A **5xx response** is treated far more cautiously. Google **pauses crawling of the site for roughly 12 hours**, then, if the file is still unreachable, it falls back to using the **last successfully cached copy for up to 30 days**. Only after that extended grace period does Google treat the absence as a real problem.

Notice the asymmetry: a 404 opens the gates immediately, a 5xx keeps the last known rules in effect for weeks. That is a deliberate conservative design on Google's part — a transient server error shouldn't suddenly expose everything — but it means you cannot use "the robots.txt endpoint is down" as an assumption that nothing gets crawled. It's closer to the opposite in the 404 case.

**What robots.txt cannot do.** `noindex` inside robots.txt is **not supported**. There is no field for it. If you want a URL out of the index, robots.txt is architecturally the wrong tool — which leads directly into the trap.

### The trap: Disallow hides noindex

Here is the mechanism, stated without a metaphor this time, because you need to be able to say it flatly in a design review.

Google can only read the directives on a page — the `<meta name="robots">` tag, the `X-Robots-Tag` header — if it is permitted to fetch that page. A `Disallow` rule in robots.txt prevents the fetch. If the fetch never happens, the crawler never sees the HTML, never sees the response headers, and therefore never sees the `noindex` instruction you so carefully added. The page can remain indexed with whatever content and metadata Google last successfully captured — potentially indefinitely, since there is no longer any mechanism for Google to learn it should be removed.

This produces the exact opposite of the intended outcome. An engineer wanting a page gone adds a `Disallow` rule as the first, seemingly obvious move. The page does not go anywhere. It sits in the index, un-updatable, because the removal instruction is now unreachable. Worse, because the crawler can't refetch it, Google has no way to learn the page was deleted, moved, or changed in any way — the index entry is frozen at whatever the last successful crawl captured.

**The correct removal sequence** is the reverse of instinct:

1. **Allow** the crawler to reach the page. Do not block it.
2. Serve **`noindex`** via the meta robots tag or the `X-Robots-Tag` header.
3. **Wait.** Google needs to recrawl the page to see the directive, then process the removal. This is not instant.
4. Once you've confirmed via Search Console that the page has actually dropped from the index, **only then**, if you also want to save crawl budget going forward, consider adding a `Disallow`.

Blocking first and asking questions later is the single most common and most expensive mistake in this entire domain. If you remember nothing else from this lesson, remember that blocking is not de-indexing, and doing it in the wrong order actively preserves the exact page you wanted gone.

### Sitemaps: what they're for and what Google actually reads from them

A sitemap is a suggestion, not a summons. Its entire job is to make discovery easier by handing the crawler a structured list of URLs you believe are worth visiting, rather than making it rely purely on finding links organically.

**Size limits.** A single sitemap file is capped at **50 MB uncompressed or 50,000 URLs**, whichever comes first. Above either limit, you split into multiple sitemap files and list them in a **sitemap index** file. (Don't assume a specific limit on how many sitemap files a sitemap index itself can reference — that particular ceiling isn't something to assert with confidence.)

**What fields Google actually uses.** Of the fields the sitemap protocol defines, Google uses exactly two: **`<loc>`** — the URL itself, obviously required — and **`<lastmod>`**, but only conditionally. `<lastmod>` is useful *only if it is consistently and verifiably accurate*. A build pipeline that stamps every single URL with today's date on every deploy, regardless of whether the content actually changed, is providing worse-than-nothing information: it looks like a freshness signal but carries no signal at all, and a crawler that learns your `<lastmod>` values are meaningless has every reason to stop trusting them for anything, including URLs where they were accurate. If you can't guarantee `<lastmod>` reflects a real content change, it is better to omit it than to fake it.

The two remaining sitemap fields, **`<priority>` and `<changefreq>`**, are **explicitly ignored** by Google. This surprises engineers who inherited a sitemap generator that carefully computes a priority score per page — that computation is producing a number nobody on the other end reads. It's not deprecated exactly, it's part of the sitemap protocol as a general standard, but Google's own crawler discards it.

**Submission channels.** There are four legitimate ways to tell Google a sitemap exists:

- Upload it directly in **Search Console**
- Submit it via the **Search Console API**
- Reference it with a **`Sitemap:` line in robots.txt** (this is the one mechanism where sitemaps and robots.txt intersect — robots.txt can point at a sitemap even though it has no other authority over indexing)
- **WebSub** for near-real-time discovery of new/changed content

What is **not** a legitimate channel anymore is the old sitemap ping endpoint (hitting a URL like `.../ping?sitemap=...` to nudge Google). That was deprecated in 2023 and does not appear in current documentation. If you find a tutorial recommending it, that tutorial is stale — treat it as a small tell that the rest of the tutorial's advice may be too.

### Robots meta and X-Robots-Tag: the current directive set

This is the "sign on the office door" layer — instructions attached to an individual page, read only once the crawler has successfully fetched it, delivered either as a `<meta name="robots" content="...">` tag in the HTML `<head>` or as an `X-Robots-Tag` HTTP response header (which has the advantage of working on non-HTML resources like PDFs, where there's no `<head>` to put a meta tag in).

**Currently supported directives:**

- `all` — no restrictions (the default; rarely needs to be stated explicitly)
- `noindex` — do not include this page in the index
- `nofollow` — do not follow the links on this page for discovery purposes
- `none` — shorthand for `noindex, nofollow` together
- `nosnippet` — do not show a text snippet or video preview for this page in results
- `notranslate` — do not offer a translated version of this page in results
- `noimageindex` — do not index images on this page
- `indexifembedded` — allows indexing of content when the page is embedded via iframe on another page, even if the embedding page is otherwise noindexed
- `unavailable_after:` — stop showing this page in results after a specified date/time
- `max-snippet:[n]` — cap the text snippet length shown
- `max-image-preview:[none|standard|large]` — cap the size of image previews shown
- `max-video-preview:[n]` — cap the video preview duration shown

Alongside those, there's an HTML attribute rather than a meta directive: **`data-nosnippet`**, applied directly to a `<span>`, `<div>`, or `<section>` element, which lets you mark specific regions of a page as excluded from snippets without blocking the whole page from having one.

**What is no longer used:** `noarchive` (the cached-page-link feature it controlled was removed from Search entirely, so the directive has nothing left to do), `nocache` (an older alias for the same dead feature), and `nositelinkssearchbox` (controlled a sitelinks search box feature that is likewise no longer part of how results render). If you find these in a page's markup today, they are inert — not harmful, just doing nothing.

### Google-Extended: a token, not a crawler, and not an AI-visibility switch

One piece of vocabulary worth being exact about, because it gets misunderstood in a specific and consequential way. **Google-Extended is a robots.txt control token — it is not a crawler.** Nothing ever arrives at your server identifying itself as "Google-Extended." There's no user-agent string to look for in your logs, because it never makes a fetch under that name at all.

What it actually is: a named directive you can add to robots.txt (under a `user-agent: Google-Extended` block) that governs whether your content can be used for **Gemini training and grounding**. That's its entire scope.

Here is the mistake this leads to: an engineer, worried about their content appearing in AI-generated answers, blocks `Google-Extended` in robots.txt and assumes this keeps them out of **AI Overviews** and **AI Mode**. It does not. AI Overviews and AI Mode are generated **from the regular Search index, fetched by regular Googlebot** — they are downstream of ordinary indexing, not a separate opt-in surface gated by Google-Extended. Blocking Google-Extended has zero effect on AI Overviews or AI Mode eligibility. The only way to affect *those* is the same lever you'd use to affect ordinary Search visibility: whether Googlebot can crawl and index the page at all. Block Googlebot broadly enough to escape AI Overviews, and you've also escaped Search results entirely — there's no narrower knob available.

---

## The workflow (copy this)

**Step 1: Fetch and read the raw robots.txt.**

Request `https://<yoursite>/robots.txt` directly (a plain browser tab or `curl` is fine). Confirm it returns **200**, not a 4xx or 5xx — remember a 4xx (other than 429) makes Google treat the whole file as absent, opening everything. Note the file size; if it's approaching 500 KiB, flag that immediately.

**Step 2: List every rule and identify the fields used.**

Go line by line. Confirm every field present is one of the four Google supports: `user-agent`, `allow`, `disallow`, `sitemap`. Flag anything else (a `crawl-delay`, a stray comment someone thought was functional) as inert.

**Step 3: For each `Disallow` rule, ask "is this page also carrying a noindex or canonical instruction?"**

This is the step that catches the trap. For every blocked path pattern, check whether pages matching it also have `noindex`, `nofollow`, or a `rel="canonical"` pointing elsewhere baked into their markup. If they do, that directive is currently unreachable and dead — Google cannot see it. Flag every one of these as a defect, regardless of whether the current index state looks fine; it's a landmine for the next person who "fixes" the block without knowing why it was there.

**Step 4: Locate and validate the sitemap(s).**

Follow the `Sitemap:` line(s) in robots.txt (or check Search Console directly) to find the actual sitemap file(s). Confirm each is under 50 MB / 50,000 URLs, or is correctly split via a sitemap index if not. Spot-check a handful of `<lastmod>` values against actual content change history — are they real, or is every single URL stamped with today's date regardless of whether anything changed?

**Step 5: Sample real pages and inspect their directive headers/tags.**

Pick a representative sample of URLs across the site — a mix of what should be indexed and what shouldn't. For each, check: does the response include an `X-Robots-Tag` header? Does the HTML `<head>` include a `<meta name="robots">` tag? Do those directives match what you'd expect given the page's purpose (e.g., an internal search-results page probably should carry `noindex`; a product page should not)?

**Step 6: Cross-reference all three layers into one table.**

For every distinct URL pattern on the site, record three columns: **crawlable** (per robots.txt), **indexable** (per the directive layer, assuming it's ever reached), and **in sitemap** (yes/no). Any row where these three disagree in a way that doesn't make sense — blocked-but-in-sitemap, indexable-but-not-in-sitemap for an important page, or the Disallow-plus-noindex trap itself — is a finding.

---

## Produce the artifact

Copy this template and fill it in against a real site:

```
ACCESS-CONTROL AUDIT
=====================
Site: <domain>
Date: <date>

ROBOTS.TXT
----------
Fetch status: <200 / 4xx / 5xx>
File size: <KB, flag if approaching 500 KiB>
Fields used: <list — flag anything outside user-agent/allow/disallow/sitemap>
Sitemap line(s) present: <yes/no, list URLs>

SITEMAP(S)
----------
File(s): <list>
Size / URL count per file: <numbers, flag if over 50MB / 50,000 URLs and not indexed>
<lastmod> present: <yes/no>
<lastmod> spot-check: <accurate / suspicious — e.g. every URL stamped same date>
Submission channel(s) in use: <Search Console / API / robots.txt line / WebSub>

URL PATTERN TABLE
-----------------
| URL pattern | Crawlable (robots.txt) | Indexable (directive) | In sitemap | Flag |
|---|---|---|---|---|
| /example/*   | yes/no | noindex/none/all | yes/no | <note if disagreement> |
| ...          |        |                   |        |                        |

DISALLOW+NOINDEX TRAP CHECK
----------------------------
Blocked patterns also carrying noindex/canonical directives that are now unreachable:
<list each, or "none found">

FINDINGS
--------
1. <finding, with which layer(s) disagree and the fix>
2. ...
```

A well-executed audit on a mid-sized site typically surfaces at least one disagreement — most often a blocked path that's still listed in the sitemap, or a `noindex`-carrying page that was later blocked "for cleanliness" without anyone checking whether it had actually dropped from the index first.

---

## Pitfalls

**Pitfall 1: Blocking a page in robots.txt to remove it from the index**

The tell: someone wants a page gone and their first instinct is "let's just block it in robots.txt."

Fix: A `Disallow` prevents Google from ever fetching the page again, which means it can never see a `noindex` you add later, and it can never learn the page changed or was deleted. The page can persist in the index indefinitely. The correct order is allow → noindex → wait for confirmed removal → optionally block afterward for crawl-budget reasons only.

**Pitfall 2: Assuming a robots.txt 404 means "block everything" as a safe default**

The tell: "our robots.txt endpoint went down during the deploy, so at least nothing got crawled."

Fix: The opposite happens. A 4xx status (other than 429) on robots.txt is treated by Google as "no robots.txt exists," which means everything is implicitly allowed. A broken deploy that 404s your robots.txt doesn't fail safe, it fails wide open. A 5xx is the one that's conservative — it pauses crawling and falls back to the last cached copy for up to 30 days.

**Pitfall 3: Relying on `crawl-delay` to throttle Googlebot**

The tell: a robots.txt file with a `crawl-delay: 10` line, inherited from a template written for a different search engine, assumed to be slowing Google down.

Fix: `crawl-delay` is not among the fields Google's robots.txt parser supports. It isn't being actively overridden or punished — it's simply not read. If you need to manage Google's crawl rate, that's a Search Console setting, not a robots.txt field.

**Pitfall 4: Treating `<priority>` and `<changefreq>` in sitemaps as levers**

The tell: a sitemap generator carefully computing a `<priority>` value per URL based on some internal importance score, under the belief this steers crawl frequency.

Fix: Google explicitly ignores both `<priority>` and `<changefreq>`. Time spent computing them is producing a signal nobody reads. `<lastmod>` is the one date-adjacent field that matters, and only when it's accurate.

**Pitfall 5: Stamping every sitemap URL with today's date**

The tell: a build script that regenerates the sitemap on every deploy and sets `<lastmod>` to the current timestamp for every single URL, whether or not the underlying content changed.

Fix: `<lastmod>` is useful to Google only if it's consistently and verifiably accurate. A blanket "everything changed today" pattern is indistinguishable from noise, and a crawler that learns to distrust your `<lastmod>` values has no reason to trust them selectively. Either compute real per-URL change timestamps or omit the field.

**Pitfall 6: Using the deprecated sitemap ping endpoint**

The tell: documentation, possibly inherited from an old internal wiki page, instructing someone to hit a `ping?sitemap=` style URL after every deploy to "notify Google of the new sitemap."

Fix: That endpoint was deprecated in 2023 and doesn't appear in current documentation. Use Search Console, the Search Console API, a `Sitemap:` line in robots.txt, or WebSub instead.

**Pitfall 7: Blocking Google-Extended and expecting to disappear from AI Overviews**

The tell: "we added a Google-Extended disallow rule so we won't show up in AI-generated answers anymore."

Fix: Google-Extended is a token that governs Gemini training and grounding only. AI Overviews and AI Mode are drawn from the regular Search index via ordinary Googlebot crawling. Blocking Google-Extended has no effect on either. The only lever that affects AI-surface eligibility is the same one that affects ordinary Search visibility — and pulling it hard enough to escape AI surfaces also removes you from Search itself.

**Pitfall 8: Assuming `noarchive`, `nocache`, or `nositelinkssearchbox` still do something**

The tell: legacy markup still carrying `noarchive` because "it can't hurt to leave it."

Fix: It genuinely can't hurt, but it also does nothing. The features these directives controlled — cached page links, the sitelinks search box — no longer exist in current Search. They're inert. Fine to leave, pointless to add new.

---

## Terms used

- **robots.txt** — A file at the site root, standardized by RFC 9309, that tells crawlers which paths they are permitted to fetch. Controls fetching only, never indexing.

- **RFC 9309** — The IETF standard that formalizes the robots.txt protocol's syntax and semantics.

- **`Disallow` / `Allow`** — robots.txt directives that block or permit crawler fetches of matching paths. Conflict resolution uses longest-matching-path, with least-restrictive winning exact-length ties.

- **Longest matching path** — The conflict-resolution rule Google uses when multiple robots.txt rules could apply to the same URL: the more specific (longer) path pattern wins.

- **Robots meta tag** — A `<meta name="robots" content="...">` tag in a page's `<head>` carrying indexing directives, read only if the page was successfully fetched (i.e., not blocked by robots.txt).

- **`X-Robots-Tag`** — An HTTP response header carrying the same directive vocabulary as the robots meta tag, usable on any response type including non-HTML files like PDFs.

- **`noindex`** — A directive meaning "do not include this page in the index." Unsupported inside robots.txt; only valid via the meta tag or `X-Robots-Tag`.

- **The Disallow-hides-noindex trap** — The failure mode where a blocked page's `noindex` directive can never be seen by the crawler, because the block prevents the fetch that would reveal it. The defining engineer error in this domain.

- **`data-nosnippet`** — An HTML attribute (valid on `span`, `div`, `section`) marking a specific region of a page as excluded from search snippets, without affecting the rest of the page.

- **Sitemap** — An XML file listing URLs a site wants crawled, optionally with `<lastmod>`. A discovery suggestion, not a fetch or index directive. Capped at 50 MB uncompressed or 50,000 URLs per file.

- **Sitemap index** — A sitemap file whose entries are themselves sitemap files, used to exceed the single-file size/URL limits.

- **`<lastmod>`** — The one sitemap field besides `<loc>` that Google actually uses, and only when it reliably reflects real content changes.

- **`<priority>` / `<changefreq>`** — Sitemap fields Google explicitly ignores.

- **WebSub** — A protocol usable to notify Google of new or changed sitemap content in near-real-time, one of the four legitimate sitemap submission channels.

- **Google-Extended** — A robots.txt control token (not a crawler; nothing fetches under this name) governing whether content may be used for Gemini training and grounding. Has no effect on AI Overviews or AI Mode eligibility.

- **AI Overviews / AI Mode** — Google Search features generated from the regular Search index via ordinary Googlebot crawling, not gated by Google-Extended.

---

## Going deeper

You now have the complete access-control picture: robots.txt decides who gets in the door, robots directives decide what happens once they're inside, and sitemaps politely suggest where to look. You also have the one trap in this layer that costs the most real-world index hygiene — blocking before you've let a `noindex` do its job.

But none of these three mechanisms exist in isolation from the rest of the pipeline. A page's directives are only one input into what Google actually treats as the canonical, indexable version of a URL — and a sitemap's weak discovery signal is only one input into how Google resolves duplicates. Rung 7 picks up where the directive layer leaves off: once a page is fetchable and indexable, what does Google actually *understand* it to be? That's the machine-readable description layer — titles, Open Graph, and structured data via schema.org — and it's where you stop controlling access and start controlling meaning.

**Read:** Pull up a real site's robots.txt right now and run it against the audit table in this lesson. Specifically hunt for any `Disallow` pattern whose matching pages also carry a `noindex` or canonical tag — that single check catches the most expensive mistake this lesson covers.

**Practice:** Find a sitemap in the wild (any public site's `/sitemap.xml`) and check whether its `<lastmod>` values look real or look like every URL was stamped on the same build date. That single spot-check tells you a lot about whether the field is trustworthy signal or decoration.

**Bridge to rung 7:** Once you're confident a page is both crawlable and indexable, the next question is what Google understands the page to *be* — its title, its social preview, its structured-data entities — which is exactly the machine-readable layer rung 7 covers, including which structured-data types still earn anything in the current rich-result gallery and which (FAQ, HowTo) quietly stopped mattering.
