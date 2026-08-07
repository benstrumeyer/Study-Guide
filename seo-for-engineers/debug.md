---
title: "SEO for Engineers — Debugging: Why Won't It Index / Rank / Render"
tags: [seo, crawling, indexing, rendering, debugging, study-guide]
---

# SEO for Engineers: Debugging at Staff Level

> The playbook for "why isn't this page indexed / ranking / rendering right" — how this layer fails, the triage sequence, how to bisect crawl vs. render vs. index, the genuinely hard bugs, the false trails, and when to stop debugging and accept you're out of the mechanical layer.

SEO debugging has a shape that trips up engineers used to stack traces: there is no exception, no failing test, and often no error message at all. A page can return 200, render fine in your browser, and still never appear in search — and the reason lives in a system you can't attach a debugger to. Google will not tell you *why* it chose a different canonical, or *why* a page sat in the render queue for a week, or *why* it ranks below a competitor's thinner page. What it *will* tell you, if you ask the right tool the right question, is the mechanical state of your URL at each pipeline stage — crawled or not, rendered or not, indexed or not, and what signals it saw along the way. That mechanical state is the entire debuggable surface. This playbook is about working that surface systematically instead of guessing.

## How this layer fails

The characteristic failure modes, grouped by which pipeline stage actually broke:

- **Never crawled.** Googlebot never fetched the URL at all. Usually a `robots.txt` `Disallow` catching more than intended (remember: longest matching rule wins, and ties go to the *least* restrictive rule — an easy source of surprises), or the URL simply isn't linked from anywhere Google has already discovered, and isn't in a submitted sitemap either.
- **Crawled, not rendered (or rendered stale).** Googlebot fetched the HTML fine, but the content that matters lives behind JavaScript that either hasn't executed yet (render queue wait times are undocumented and vary) or executed against a **stale cached asset** — the Web Rendering Service caches aggressively and may ignore your cache-control headers, so a JS bundle you shipped an hour ago can still be the one Google's renderer is running against days later.
- **Rendered, not indexed.** Google saw the fully rendered page and chose not to index it — commonly a `noindex` that made it into the raw HTML (which short-circuits rendering entirely per Google's own docs), thin/duplicate content, or a soft 404 (a 2xx status wrapping error-like content).
- **Indexed under the wrong URL.** The page you care about is fine, but Google is indexing a *different* URL as canonical — a near-duplicate, an http vs. https variant, a paginated or parameterized copy — because your canonicalisation signals (redirects, `rel="canonical"`, sitemap membership) didn't converge on the URL you intended.
- **Indexed, then dropped.** A URL that used to rank stops appearing. Look first at status-code history: sustained 5xx or 429 causes Google to reduce crawl rate and eventually drop the URL even though it tries to preserve indexed URLs through short outages; a 404/410/403 is a much faster, more deliberate removal.
- **hreflang cluster silently broken.** International variants exist and are linked, but the wrong language/region version shows in search, or `x-default` never triggers — almost always a missing return link, which causes Google to ignore the annotation on *both* pages with no warning surfaced anywhere obvious.
- **CWV field regression with a clean lab score.** PageSpeed Insights or Lighthouse look fine, but the Core Web Vitals report (built on real-user CrUX field data) shows LCP, INP, or CLS failing at the 75th percentile. Lab and field are different measurements of different things, and only field data is what's tied to ranking systems.

## The triage sequence

In order, and why the order matters — each step either narrows which pipeline stage is broken, or tells you the next tool to reach for:

1. **Ask URL Inspection what Google actually saw, before touching anything.** Search Console's URL Inspection tool separates "the page as currently on the web" from "the last version Google indexed," and shows the crawled/rendered/indexed status distinctly. This one query tells you which of the three stages to investigate — don't guess.
2. **Check whether `robots.txt` is blocking the URL at all.** If it's disallowed, stop — nothing downstream (rendering, `noindex`, canonical) is even reachable by Googlebot, and none of it matters until the block is lifted. This is the single highest-value first check because it's the cheapest to rule out and the most common self-inflicted wound.
3. **Diff raw HTML against rendered DOM.** Fetch the URL with something that doesn't execute JavaScript (curl, view-source) and compare it to what a real browser or a JS-executing tool shows. A directive or a content block that's only present in one of the two tells you immediately whether you have a crawl-stage problem (content not in raw HTML, dependent on JS) or a render-stage problem (JS never ran / ran against stale assets).
4. **Read the status code and walk the redirect chain.** Confirm the final status, count the hops (Google stops following after 10), and check whether each hop is a 301/308 (strong signal) or a 302/303/307 (weak — Google may not treat it as a permanent move at all). A wrong redirect type is a very common reason a migration "worked" for users but not for indexing.
5. **Compare your declared canonical to Google's selected canonical.** URL Inspection reports both. If they differ, you have a signal-strength problem, not a syntax problem — the `rel="canonical"` tag is a hint, and redirects beat it, and sitemap inclusion is weaker than both. Fix the signal that's actually authoritative, not just the tag.
6. **Only then, if the complaint is about speed, split lab from field.** Pull the Core Web Vitals report (field, CrUX-based) before touching a Lighthouse trace (lab-only). Optimizing against a lab number that doesn't correspond to the real-user regression wastes the rest of the session.

Skipping to step 6 because "it's slow," or to step 3 because "the JS looks fine in devtools," without first confirming crawl and indexing status, is the signature mistake — you end up optimizing a page Google was never going to look at in the first place.

## Localizing the fault

Every cut below is meant to halve the search space in one move.

```mermaid
flowchart TD
    A["Page not indexed / not ranking"] --> B{"URL Inspection:<br/>was it crawled?"}
    B -->|"No"| C{"robots.txt<br/>disallows it?"}
    C -->|"Yes"| C1["Fix robots.txt rule<br/>(check longest-match + tie rule)"]
    C -->|"No"| C2["Not linked / not in sitemap —<br/>discovery problem, not a block"]

    B -->|"Yes"| D{"Is it in the<br/>rendered DOM?"}
    D -->|"No, missing from raw HTML too"| D1["Content genuinely absent —<br/>fix the template/response"]
    D -->|"No, present only after JS"| D2["Render-stage issue:<br/>check render queue status,<br/>check for stale cached assets"]
    D -->|"Yes, content is there"| E{"Status code /<br/>redirect chain clean?"}

    E -->|"No"| E1["Fix status code or<br/>redirect type (301/308 vs 302/307)"]
    E -->|"Yes"| F{"Declared canonical ==<br/>Google-selected canonical?"}

    F -->|"No"| F1["Strengthen canonical signal:<br/>redirect > rel=canonical > sitemap"]
    F -->|"Yes"| G["Mechanically clean —<br/>this is now a content/relevance/<br/>authority question, not a bug"]

    classDef fix fill:#e8f5e9,stroke:#2e7d32
    classDef stop fill:#fff3e0,stroke:#e65100
    class C1,D2,E1,F1 fix
    class G stop
```

- **Crawl vs. render vs. index.** This is the master cut, and step 1 of triage gives it to you directly. Everything below assumes you've already placed the fault in one of these three buckets.
- **Blocked vs. discovered-but-ignored.** A `robots.txt` block and "Google saw it and chose not to index it" produce the same visible symptom (not in search) but need opposite fixes — one is a permissions problem, the other is a content or duplication problem. Don't fix one when you have the other; check the block first because it's cheaper to rule out.
- **First-party markup vs. third-party injection.** If `noindex` or a canonical tag shows up somewhere unexpected, check whether a tag manager, A/B testing snippet, or CMS plugin is injecting it client-side. Reproduce with that script disabled — if the problem disappears, you've localized it to code you don't own outright and the fix is a config change in that tool, not in your templates.
- **Signal-strength bisection for canonical conflicts.** When Google picks a different canonical than you declared, walk the signal stack from strongest to weakest — redirects, then `rel="canonical"`/header, then sitemap, then implicit signals like HTTPS preference and hreflang cluster membership — and check each one for internal consistency. The conflict is almost always that a weaker signal (say, the sitemap) still points at the URL you *don't* want canonical, undercutting the strong signal you set correctly elsewhere.
- **Time-bisect against the robots.txt cache and deploy history.** `robots.txt` is cached for up to 24 hours, and Search Console performance drops have a date axis. Line the drop up against deploy timestamps *and* remember Google may still be running on a robots.txt from up to a day old — a fix you shipped an hour ago may not be in effect yet, and testing before the cache clears will look like the fix didn't work.
- **Cluster-bisect for hreflang.** If one locale is misbehaving, don't inspect it alone — check whether *every* page in that language cluster has a return link back to the URL in question. One missing return link anywhere in the cluster silently invalidates the whole set for that pair, so the fault is often on a page far from the one that's visibly wrong.

## The hard bugs

The ones that eat real time, and why each is hard:

- **The `noindex` that only exists on first paint.** Someone builds a page shell with `noindex` in the meta tag by default, then removes it via JavaScript once the "real" content loads (a common pattern for staging-flagged or personalized content). Google's docs are explicit that `noindex` seen in the initial HTML can cause it to skip rendering/JS execution entirely — so the removal never happens from Google's point of view, even though every human visitor with a browser sees the tag disappear instantly. It's hard because it works perfectly for every human tester and fails invisibly for the one crawler that matters. Corner it by diffing raw HTML against rendered DOM (triage step 3) specifically for this tag, not just for content.
- **"Indexed, though blocked by robots.txt."** A URL is disallowed in `robots.txt`, so you assume it's deindexed — but Google can still index the URL (with no snippet, just the bare URL) if enough external links point at it, because a crawl block doesn't remove the URL from consideration the way `noindex` does, and the block itself prevents Google from ever seeing an on-page `noindex` you may have also added. This is counterintuitive to most engineers' mental model (block = gone) and the fix requires the opposite instinct: to actually deindex it, you often need to *allow* the crawl so Google can see the `noindex`, then re-block once it's processed.
- **Stale render from asset caching.** The Web Rendering Service can hold onto old JS/CSS well past what your cache-control headers say, so a bug you fixed and shipped keeps reproducing in Google's rendered view for an extended, unpredictable window. It's hard because it's not reproducible in your own environment at all — your browser respects your cache headers; Google's renderer, per its own documentation, may not. The documented mitigation is content-hash fingerprinting in filenames so the URL itself changes, forcing a fresh fetch instead of relying on the renderer to notice a cache header changed.
- **The canonical Google overrode and won't explain.** You set a clean, self-referencing, consistent canonical, and Google still indexes a different URL. Because `rel="canonical"` is a hint, not a directive, there's no error to chase — just a mismatch between "canonical" and "Google-selected canonical" in URL Inspection. It's hard because the fix isn't a syntax correction, it's an audit of every other signal (redirects, sitemap, hreflang cluster, HTTPS variants) for one that quietly disagrees, and Google gives no indication of which one it weighted.
- **The migration-window robots.txt inconsistency.** During a domain or path migration, a broken or 5xx-ing `robots.txt` doesn't fail cleanly — Google pauses crawling for roughly 12 hours, then falls back to a cached copy that can be **up to 30 days old**. This means the *effective* robots.txt governing your migration can be a version from a month ago, silently different from what's live, and different crawl attempts during the cutover window may be operating on different rules. It's hard because "what does Google currently think my robots.txt says" is not observable in real time from your side.
- **hreflang that "works" for the pages you checked and fails for the ones you didn't.** Because return links are mandatory and unforgiving — one missing link invalidates the pair — a cluster can be 90% correctly annotated and still fail entirely for the one locale someone forgot to update after adding a tenth market. There's no error; the annotation is just silently ignored for that pair. It's hard because the failure is combinatorial (every page must reference every other page) and grows harder to audit by hand as the cluster grows.

## False trails

Symptoms that reliably send people chasing the wrong cause:

- **"It renders fine in my browser, so rendering isn't the problem."** Your browser isn't restricted by `robots.txt` and doesn't run Google's caching behavior. A page can look perfect in devtools while Googlebot never got past the crawl stage, or is rendering against a stale asset your browser never sees because your browser always fetches fresh. Devtools rendering is not evidence about Googlebot rendering.
- **A bad Lighthouse score treated as a ranking problem.** Lighthouse is a lab measurement; ranking systems draw on field data (CrUX, at p75). A poor Lighthouse score with clean field Core Web Vitals is not the regression to chase, and a perfect Lighthouse score doesn't clear a team whose field p75 is actually failing.
- **Blaming the redirect type when the real issue is hop count or destination.** Engineers fixate on "is it a 301," but a clean 301 that's the *fourth* hop in a chain, or that lands on a URL with its own canonical pointing elsewhere, is still a broken signal. Walk the whole chain to its final resolved URL, not just the status code on your one link.
- **Assuming a robots.txt fix took effect immediately.** It's cached for up to 24 hours. Re-testing five minutes after a fix and seeing no change is not evidence the fix failed.
- **Reaching for the Indexing API as a general "index this now" fix.** It is documented as effective only for `JobPosting` and `BroadcastEvent`-in-`VideoObject` content; for anything else it will accept the URL and return success while doing nothing, which looks like it worked and didn't.
- **Assuming `IndexNow` will speed up Google indexing.** Google doesn't support IndexNow — Bing, Yandex, Naver, Seznam, and Yep do. Pinging it is not wasted in general, but it will not move the needle on the search engine most teams actually care about.
- **Reaching for FAQ or HowTo structured data to "win" a rich result.** Both were removed from Google's search features (HowTo in 2023, FAQ in mid-2026). The markup is harmless but produces zero visual benefit now; time spent implementing it for that purpose is time misspent.
- **Adding `llms.txt` expecting it to affect Search visibility.** Google has stated directly that it is not required for Search visibility or ranking. Whatever it's useful for elsewhere, it is not a lever for this pipeline.
- **Treating `Google-Extended` in `robots.txt` as a Search crawler control.** It's a training/grounding token for Gemini, not a crawler, and it does not govern eligibility for AI Overviews or AI Mode — those are served from the regular index via Googlebot. Toggling it will not change what happens in Search.
- **Blaming "the algorithm" before confirming the mechanics are clean.** If crawl, render, index, canonical, and status code all check out and the page still doesn't rank where expected, that's not a bug in the pipeline — see "when to stop debugging" below.

## When to stop debugging

Most of this pipeline is genuinely debuggable — you can prove crawl status, prove render status, prove which canonical won, prove a redirect chain's length and type. Know where that provability ends:

- **Stop once URL Inspection, robots.txt, the raw/rendered diff, the status code, and the canonical all check out clean.** At that point you have exhausted the mechanical layer. If the page still isn't ranking where you expect, you are no longer debugging a defect — you're evaluating content quality, relevance, and authority signals, which is a different discipline with no config flag to flip. Continuing to poke at technical SEO controls past this point is a false trail in itself.
- **Don't loop-retest a page sitting in the render queue.** Render queue wait times are undocumented and vary; hourly re-checks of a "Discovered — not indexed" status don't accelerate anything and just burn time. If you've confirmed the raw HTML is correct and there's no `noindex` blocking rendering in the first place, this stage is a wait, not an investigation.
- **Don't keep pushing on a signal Google has already told you it disagrees with.** If URL Inspection consistently shows a different Google-selected canonical after you've corrected the obvious signal, the remaining fix is systemic (redirect strategy, sitemap consistency, hreflang cluster integrity) rather than a single-page tweak — treat it as an audit task, not a one-off bug, and stop re-testing the single URL in isolation.
- **Escalate 5xx/429-driven drops as an infrastructure incident, not an SEO bug.** If indexed URLs are disappearing because your origin is erroring or rate-limiting Googlebot, the fix is capacity or reliability work outside this layer entirely — chasing it with SEO tooling can't succeed because the cause isn't in this pipeline.
- **Close the loop with the field, not the fix.** A canonical, redirect, or robots.txt change isn't "done" when it's deployed — it's done when URL Inspection or the Coverage/Indexing report confirms Google actually re-evaluated and picked up the new state, which can take real time. Confirm before moving on, or the same "fixed" bug reappears in a status meeting a month later.

## See also
- [Concepts ladder — the mechanisms beneath the pipeline](./concepts.md)
- [Rubric — what staff-level SEO judgment looks like](./rubric.md)
- [L02 — URLs, Status Codes, and Redirects](./lessons/L02-urls-status-codes-and-redirects.md)
- [L03 — What the Crawler Sees: Source vs. Rendered DOM](./lessons/L03-what-the-crawler-sees.md)
- [L05 — Canonicalisation and Duplicate URLs](./lessons/L05-canonicalisation-and-duplicate-urls.md)
- [L06 — robots.txt, Sitemaps, and Robots Directives](./lessons/L06-robots-sitemaps-and-directives.md)
- [L09 — Measurement, and Core Web Vitals in Proportion](./lessons/L09-measurement-and-core-web-vitals-in-proportion.md)
- [L10 — Migrations, Risk, and Knowing What Not to Do](./lessons/L10-migrations-risk-and-knowing-what-not-to-do.md)
- [Web performance debugging](../web-performance/debug.md) — the sibling playbook for when the complaint is speed, not visibility
