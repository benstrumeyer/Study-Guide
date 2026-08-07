# L10 — Migrations, Risk, and Knowing What Not to Do

> Moving a site without losing rankings, holding the ownership boundary against requests markup cannot fix, and auditing your own beliefs for expiry dates.

**Tier:** Master
**Lesson handle:** A complete migration runbook for a real system — inventory, single-hop redirect map, signals carried across, launch-day checklist including staging-block removal, a monitoring window with named metrics, and an explicit rollback trigger — plus a triage of three live "SEO requests" into engineering tickets or documented hand-backs, and a dated list of three of your own beliefs you have not re-verified this year.

---

## Intuition

Picture a family moving house. Not renting a moving truck and driving boxes across town — moving house in the sense that matters here: every piece of mail addressed to the old place has to find them at the new one, every friend who has the old address in their phone has to be told the new one, and the post office has to be informed with a proper forwarding order, not a note taped to the mailbox that says "gone, try somewhere else."

Now imagine they do it badly. They tell some friends but not others. The forwarding order only covers packages, not letters. Three different pieces of mail get redirected to three different intermediate addresses before finally reaching the new one, and each hop adds a week. And on the follow-up call to confirm everything worked, they say "yeah, we told everyone to just send stuff to the front door" — meaning every letter for every family member, from every sender, for every purpose, gets forwarded to the same single door and it's now up to the door to sort it out. Six months later, half the mail from before the move is just gone. Nobody can say exactly when it stopped arriving, only that at some point it did, and nobody was watching.

That is what a bad site migration looks like from a search engine's point of view. Every URL is an address in someone else's address book — Google's index, other sites' links, users' bookmarks — and moving them without forwarding, or forwarding badly, does not delete the old address so much as sever it from everything that used to arrive there. The ranking value that took years to accumulate at `/old-path` does not automatically follow you to `/new-path`. It follows only if you build the bridge precisely, and it degrades in exact proportion to how sloppy that bridge is: chained hops lose a little, temporary redirects lose a lot, and a blanket redirect to the home page — the SEO equivalent of "just send it all to the front door" — loses almost everything, because the door has no idea what a piece of mail addressed to a now-nonexistent product page was supposed to be, and doesn't try to find out.

The second half of this lesson is a different kind of intuition, but it rhymes. Imagine that same family, now settled at the new address, starts fielding requests from relatives: "can you make the mail arrive faster," "can you make people like us more," "can you get invited to more parties." Some of these are things you can actually engineer — a bigger mailbox, a clearer house number, a working doorbell. Others are not engineering problems at all; they are questions about whether people find you interesting, and no amount of doorbell hardware fixes that. The senior skill in this lesson's second half is telling the two apart quickly, kindly, and correctly — every time, not just when it's convenient.

---

## What's actually happening

### Migration is not a launch event, it is a data-continuity problem

The instinct that gets engineers into trouble is treating a migration as a deployment: cut over, watch the dashboards for an hour, declare victory. A search migration does not fail in an hour. It fails over weeks, because the crawl-render-index pipeline you learned about in L01 and L03 is slow and asynchronous by design, and every stage in it has to independently discover, process and re-evaluate the new reality before the old rankings can transfer. Treat the migration as what it structurally is: an exercise in preserving a dataset — your accumulated URL-level ranking value — across a discontinuity, where the dataset is not yours to directly edit. You can only leave the correct trail of evidence and wait for the index to follow it.

That reframing changes what the first step looks like. The first step is not "build the new site." It is **inventory**: crawl the current site and produce a complete, frozen list of every URL that is live, indexed, or receiving traffic — before anything changes. For each URL, attach what you know about its value: organic traffic over some trailing window, ranking positions for its top queries if you have that data, and whether it is linked to from elsewhere on the web (external backlinks are the hardest thing to reconstruct after the fact, so URLs carrying them deserve the most protection). This inventory is your ledger. Everything that follows is judged against it: did every URL on this ledger get an entry in the redirect map? If a URL on the ledger has no destination in the new site, that is a decision someone needs to make on purpose — redirect it to the nearest genuine equivalent, or accept the loss and say so — not a gap that gets discovered three months later when a support ticket asks why traffic to some old category page fell off a cliff.

### The redirect map: single-hop, exhaustive, no blanket catch-all

With the inventory in hand, the actual mechanism is the one you already know from L02 and L05: **301 (or 308) redirects are the strongest canonicalisation signal Google recognises**, stronger than a `rel="canonical"` tag, stronger than sitemap inclusion. A migration is the single highest-leverage place that fact applies, because you are asking the index to transfer accumulated signal from one URL to another wholesale, and the redirect is the only mechanism strong enough to carry that request.

Three disciplines make the difference between a redirect map that works and one that quietly bleeds value:

**Exhaustive.** Every URL on the frozen inventory gets a mapped destination. Not "the ones we remembered." Not "the ones in the primary sitemap." Every URL that was live, indexed, or received a session in the trailing period you chose for the freeze. This is tedious, mechanical work, and it is exactly the kind of work that gets shortcut under launch-date pressure — which is precisely why it is the thing that goes wrong most often.

**Single-hop.** The old URL redirects directly to its new equivalent in one 301, not to an intermediate URL that then redirects again. Chains happen by accretion: a URL restructure two years ago left a redirect in place, then this migration adds a second redirect on top of it, and now a crawler (and a real user) is following two or three hops to reach content that could have been one hop away. Chains cost latency for users and — while Google follows up to 10 hops — they dilute the signal and are simply unnecessary risk stacked on unnecessary risk. Collapse every chain to a single hop from the original, oldest URL directly to the final destination before launch, not after someone notices.

**No blanket catch-all to the home page.** This is the single most common and most damaging migration mistake, and it deserves to be named explicitly because it is so tempting: someone runs out of time mapping the long tail of old URLs, and instead of leaving those unmapped for a deliberate decision, they add one rule — "anything unmatched, redirect to `/`." This feels safe. It is not. From the index's point of view it is functionally a mass 404 with better manners: the specific page a user or a crawler was looking for is gone, replaced by content with no relationship to what was requested. It satisfies the letter of "we redirected everything" while destroying the substance of what a redirect is supposed to do — send the old signal to its genuine new home. If a URL genuinely has no direct replacement, redirect it to the closest topical equivalent (a category page, a parent page) or let it 404/410 on purpose, as a decision, not to the home page by default.

### Update the links, don't lean on the redirects

A redirect map is the safety net, not the primary mechanism. Once the new site is live, go back through the new site's own internal links — navigation, footers, related-content modules, sitemaps, canonical tags — and point them at the new URLs directly. Leaning on redirects forever means every internal link on your own site costs an extra hop for every crawl and every click, forever, for no reason: you control these links, so fix them at the source. The redirect map exists to catch the things you do not control — external backlinks, old bookmarks, stale search results still pointing at old URLs — not to substitute for updating what you do control.

### Carry signals across intact, don't let them get rebuilt from scratch

A migration is disproportionately likely to be executed by rebuilding templates from scratch on a new stack, and the signals covered in L05 through L08 are exactly the kind of thing that gets silently dropped in a rebuild because nobody put them on the requirements list — they are invisible in a visual QA pass. Explicitly carry across:

- **Canonical tags.** Every page's `rel="canonical"` needs to resolve on the new site to the new URL, self-referencing correctly, not defaulted or omitted because the new templating system didn't have a field for it.
- **hreflang clusters.** If the site has international variants (L08), the entire cluster has to migrate together and stay internally consistent — every version listing itself plus every sibling, with valid return links — because a hreflang cluster that partially migrates is a hreflang cluster that is silently ignored in its entirety, and it re-surfaces later as a duplicate-content problem that is much harder to diagnose after the fact than to prevent now.
- **Structured data.** JSON-LD for whatever types are currently earning rich results (L07) needs an equivalent on the new templates, using the current schema.org vocabulary rather than whatever markup pattern got copy-pasted from an old, possibly outdated reference.

None of these are hard to carry across individually. What makes them a risk is that they are easy to forget collectively, because a rebuild's success criteria are usually visual and functional ("does the page look right, does the button work"), and none of these three things are visible on the page at all.

### Staging, and the one runbook step that causes the most damage when skipped

While the new site is being built and QA'd, it needs to be reachable for testing without being reachable — or indexable — by the outside world. The standard mechanism is authentication in front of the staging environment, sometimes paired with a `Disallow: /` in staging's robots.txt as defense in depth. That pairing is fine during build. What causes real damage is what happens at launch: the exact same codebase that had `Disallow: /` in staging gets deployed to production, and if the removal of that block is not an explicit, checked step in the launch runbook, it does not happen automatically — and the new site goes live completely blocked from crawling. Given that robots.txt is cached for up to 24 hours (L06), this is not even always caught immediately; it silently starves the freshly-launched site of crawl activity while the team is busy watching other dashboards, and by the time someone notices "crawl requests to the new domain are near zero," meaningful time has already been lost.

Put "remove the staging `Disallow` (or environment-wide noindex header) and verify with a live fetch, not a config diff" on the runbook as its own numbered, checked-off step. Verify it by actually fetching the production robots.txt and the production HTML after launch — not by trusting that "we set an environment variable so staging config doesn't ship to prod," because that variable is exactly the kind of thing that fails silently when a deploy pipeline is rebuilt for the migration itself.

### Domain moves: Change of Address, for every subdomain

If the migration includes a genuine domain change — not just a path restructure on the same domain — Google provides the **Change of Address tool** in Search Console as the explicit signal that a domain move is intentional and permanent, on top of (not instead of) the 301 redirect map. As of guidance updated **17 June 2026**, this needs to be run **for every subdomain variant** involved in the move, not just the primary `www` or apex domain. A site that serves `www.example.com`, a `blog.example.com` and an `app.example.com` moving to a new domain needs Change of Address submitted separately for each of those verified properties in Search Console — running it once for the main domain and assuming it covers the subdomains is a documented, specific gap in this June 2026 guidance, not a guess.

```mermaid
sequenceDiagram
    participant E as Engineer
    participant O as Old site
    participant N as New site
    participant G as Googlebot
    participant SC as Search Console

    E->>O: Crawl and freeze the full URL inventory
    O-->>E: URLs with traffic and ranking value attached
    E->>E: Build the old-to-new redirect map, single-hop only
    E->>N: Stage behind auth, carry over canonicals, hreflang, JSON-LD
    E->>N: Launch, remove the staging Disallow as an explicit step
    G->>O: Requests an old URL
    O-->>G: 301, one hop, to the new URL
    G->>N: Requests the new URL
    N-->>G: 200 with complete HTML
    E->>SC: Submit new sitemaps, run Change of Address per subdomain
    loop Weeks after launch
        G->>N: Recrawls and reindexes
        SC-->>E: Crawl activity, coverage, canonical choice, impressions
        E->>E: Compare against the pre-agreed rollback trigger
    end
```

### Monitor for weeks, against a trigger you agreed on before launch

The pipeline you learned in L01, L03 and L09 is why migrations cannot be evaluated on launch day: crawling, rendering and indexing are separate, asynchronous stages, and a URL has to pass through all three again — as a "new" URL from the index's point of view, even though it is really the continuation of an old one via a 301 — before its ranking can be reassessed. Expect the transition to take weeks, not hours, and instrument accordingly using the Search Console surfaces from L09: crawl activity (are the new URLs being fetched at all, and are the old URLs returning 301s rather than errors), coverage states (are new URLs moving into the indexed set, and is Google's chosen canonical agreeing with your declared one), and impressions (is visibility for the site's known queries returning toward its pre-migration baseline, even if rankings themselves take longer to settle).

The part of this that separates disciplined migrations from panicked ones is deciding the **rollback trigger before launch**, not during the incident. Agree, in writing, on the specific, measurable condition that would cause the team to revert — for example, a defined percentage drop in impressions sustained over a defined number of days, or a defined share of the redirect map returning errors instead of 301s — and agree who has the authority to pull that trigger. Deciding this in the calm of a planning meeting produces a clear-headed threshold. Deciding it three weeks into a launch, with impressions down and everyone anxious, produces either a panicked overreaction to normal post-migration noise or a stubborn refusal to admit a real problem — and a pre-agreed number prevents both failure modes at once.

### Quiet failure modes worth naming specifically

A few of the ways migrations degrade are not obvious from a spot-check, because a spot-check on launch day looks fine and the degradation only shows up under scale or under time:

- **CDN or edge rules silently downgrading 301s to 302s.** A redirect rule authored correctly at the origin can be rewritten by a CDN's edge configuration, a load balancer default, or a framework's redirect helper that defaults to a temporary status code unless a permanent one is explicitly requested. The response looks like a redirect in a casual browser check — the user still lands on the right page — but the *code* is the entire signal strength, and a 302 tells Google to keep the old URL as canonical, exactly backwards from what a migration needs. Verify actual status codes with a tool that shows you the raw response, for a meaningful sample of the redirect map, not just "it redirects when I click it."
- **Redirect maps that were correct at launch and rot afterward.** A follow-up content change, a further URL restructure, or a second migration six months later can silently break entries in the original map if nobody re-validates it — turning a single-hop 301 into a chain, or a working redirect into a 404, without anyone touching it directly.
- **Sampling bias in "it looks fine."** Checking the twenty highest-traffic URLs and declaring the migration clean misses systematic problems that live in the long tail — an entire URL pattern that got missed in the map, a whole subdirectory that never made it into the inventory freeze in the first place. The inventory from step one is what protects against this: if the map's coverage is checked against the full frozen list rather than against memory, gaps surface as gaps rather than as mysteries months later.

### Refusal is a senior skill, not an evasion

Everything above this point is engineering you can execute directly. The second half of this rung is different: it is the discipline of recognizing requests that arrive dressed as SEO problems but are not solvable with the levers in this guide, and saying so clearly instead of either quietly attempting something that cannot work or quietly doing nothing and hoping the request goes away.

The recurring pattern is a request phrased as a technical ask — "can we improve our ranking for this term," "can we get more organic traffic to this section" — that decomposes, on inspection, into a question about whether the content is worth ranking, whether anyone is searching for it in the first place, or whether other sites consider it worth linking to. None of those are things markup, redirects, or rendering strategy touch. Fetchability, correct status codes, clean canonicalisation, valid structured data and a well-shaped site graph are all *preconditions* for ranking — L01 said this on the very first rung, and it is worth restating here because it is the thing people forget under launch pressure. A page that is perfectly crawlable, perfectly canonical, and beautifully marked up, about a topic nobody is searching for or that nothing else on the web considers authoritative, ranks for nothing, and no engineering change fixes that. The competent response to a ranking request is not to attempt an engineering fix anyway to seem responsive — it is to name precisely what would move the needle (usually: better content, more search demand, more external recognition) and to say clearly that those levers sit outside this discipline.

```mermaid
flowchart TD
    A["Incoming request:<br/>'help us with SEO for X'"] --> B{"What kind of<br/>problem is this?"}
    B -->|"Can Google fetch<br/>the page at all?"| C1["Fetchability<br/>(status codes, robots.txt,<br/>redirects)"]
    B -->|"Is it indexed,<br/>or indexed correctly?"| C2["Indexing<br/>(noindex, canonical,<br/>Disallow trap)"]
    B -->|"Is the markup<br/>right or missing?"| C3["Markup<br/>(metadata, structured data)"]
    B -->|"Is the site graph<br/>or URL structure wrong?"| C4["Architecture<br/>(linking, pagination,<br/>hreflang, migration)"]
    B -->|"Is it about topic,<br/>writing, demand, or links?"| C5["Content / authority / brand"]

    C1 --> T["Open an engineering ticket.<br/>This is yours to fix."]
    C2 --> T
    C3 --> T
    C4 --> T
    C5 --> H["Documented hand-back:<br/>name what would actually move it,<br/>and that it isn't engineering."]
```

### The specific shortcuts people will ask for, and their actual limits

A few concrete requests recur often enough, and are misunderstood widely enough, that they deserve a documented, precise answer rather than a vague one.

**"Can we use the Indexing API to get this page indexed faster?"** The Indexing API is **officially limited to `JobPosting` pages and `BroadcastEvent` markup embedded in `VideoObject`.** It will accept a submission for any arbitrary URL and return a 200 response — which is exactly what makes this shortcut so persistently tempting, because the API appears to work. It does not extend indexing priority to ordinary content pages; the accepted submission for anything outside its two supported types is simply ignored. Building a pipeline that pings the Indexing API for general pages is wasted engineering effort dressed up as a solution that was never going to apply.

**"Should we implement IndexNow?"** IndexNow is a real, working protocol — but **Google does not support it.** It is supported by Bing, Yandex, Naver, Seznam and Yep. Implementing it is a legitimate, low-cost engineering decision, but frame it accurately: it is a decision about improving discovery speed on non-Google search engines, not a Google indexing lever. Whether it is worth the (small) implementation cost depends entirely on how much traffic those other engines contribute to the property in question — that is the actual tradeoff, not "does it help SEO" in the generic sense.

**"Should we add an `llms.txt` file?"** This has become a common request as AI-assisted search and AI answer surfaces have grown more visible, on the reasonable-sounding theory that it must matter the way robots.txt matters. **It does not, for Google specifically: Google's own documentation, published 15 June 2026, states that `llms.txt` is not required for Google Search visibility or ranking.** You can decline this request without hedging or apologizing for declining it. If there is a case for adding it anyway — signaling intent to other AI tools that may consume it, a low-cost gesture of goodwill — that is a legitimate but separate conversation from "does Google need this," and the two should not be conflated when someone asks.

### Belief hygiene: your knowledge has an expiry date, and you are responsible for checking it

The single fact that makes this entire guide unusual, and that the grounding section above it exists specifically to demonstrate, is that this field changes its own ground truth on a rolling basis, quietly, without a single dramatic announcement most engineers would notice. A fact that was rock-solid, well-documented, widely-repeated advice two years ago can be flatly wrong today, and the only way to know the difference is to have checked recently — not to have checked once, ever.

This guide's own grounding section is full of examples that make the point concrete, and they are worth holding as a standing checklist rather than a piece of trivia to remember once: **FID** was the metric everyone optimized before it was fully replaced by INP in March 2024. **FAQ rich results** were a reliable SERP-real-estate tactic until they stopped appearing in Search on 7 May 2026 and had their supporting documentation removed weeks later. **HowTo rich results** were removed earlier still, in 2023, and tutorials still recommending them are a visible tell that the source has not been maintained. The **sitemap ping endpoint** was standard advice until Google deprecated it in 2023, and it no longer appears in current documentation at all. **`noarchive`** was a meaningful directive until the cached-page feature it controlled was removed, at which point the directive stopped doing anything. The **Mobile-Friendly Test** was the standard verification tool until it was retired in December 2023, with its URL removed in 2024 — meaning any internal runbook still linking to it is pointing at nothing. And **"Page Experience"** was treated, reasonably at the time, as a named ranking system worth optimizing for as a unit, until it was quietly dropped from Google's own ranking-systems guide in 2023 and its dedicated Search Console report removed with it.

None of these were ever bad advice when they were current. Every one of them was correct, well-sourced, standard practice at the time it was written down. What makes the master-tier discipline here is not accumulating more facts than the list above — it is treating every fact in your own head the way you would treat a dependency version: dated, and due for a check before you let it drive a decision that costs real time. The practice this lesson asks for is a literal one: keep a dated list of the specific, falsifiable claims you operate on, and before spending a meaningful chunk of engineering time — a quarter, a sprint, a migration — on advice grounded in one of them, re-verify it against current documentation rather than against your memory of when you first learned it.

---

## The workflow (copy this)

Use this for any migration of meaningful size — a replatform, a domain move, or an information-architecture restructure that changes a nontrivial share of URLs.

**Step 1: Freeze the inventory.**
Crawl the current site completely. Produce a list of every live URL with, where available: trailing-period organic traffic, ranking data for its top queries, and whether it carries external backlinks. This is the ledger everything else is checked against. Freeze it — do not let it silently drift as the migration project runs.

**Step 2: Build the exhaustive, single-hop redirect map.**
Map every URL on the frozen inventory to its new destination. No entry left for "later." Collapse any existing chains so the map is always old-URL-to-final-destination in one hop. For any URL with no genuine new equivalent, make an explicit decision — redirect to the nearest topical parent, or let it 404/410 — and record which decision was made and why. No unmapped URL defaults to the home page.

**Step 3: Update internal links to point at new targets.**
Go through the new site's own navigation, footers, related-content modules, canonical tags and sitemaps, and point them directly at new URLs. Do not leave the new site's own internal links dependent on the redirect map you built for external and legacy references.

**Step 4: Carry signals across intact.**
Verify, template by template, that canonical tags resolve correctly on the new URLs, hreflang clusters migrate as complete, internally consistent sets (self-reference plus bidirectional return links, per L08), and structured data for every currently-earning type is present using current schema.org vocabulary. Treat this as a checklist item with sign-off, not an assumption that "the new templates handle it."

**Step 5: Stage behind auth, and make the un-block an explicit runbook step.**
Build and QA behind authentication (and, if used, a staging `Disallow`). Add "remove the staging block and verify with a live fetch against production" as its own numbered, checked step in the launch runbook — not folded into "deploy to production."

**Step 6: Run Change of Address for every subdomain, on a domain move.**
If the domain itself is changing, submit Change of Address in Search Console separately for every verified subdomain property involved — not only the primary one.

**Step 7: Launch, and immediately verify the mechanism, not the appearance.**
After launch, sample the redirect map and confirm actual response codes (301/308, not 302/303/307) with a tool that shows raw headers — not a browser click-through, which cannot distinguish a permanent redirect from a temporary one. Confirm the un-block from Step 5 actually took effect in production.

**Step 8: Monitor against the pre-agreed rollback trigger for weeks.**
Track crawl activity, coverage states and canonical agreement, and impressions in Search Console over a period of weeks, not days. Compare against the specific, measurable rollback trigger and decision-owner agreed before launch — not against gut feeling mid-incident.

**Step 9: Triage every incoming "SEO request" before touching anything.**
For each new request that arrives framed as an SEO ask, identify which category it actually belongs to: fetchability, indexing, markup, architecture (all engineering, all yours), or content/authority/brand (not engineering-fixable). Route accordingly — a ticket for the former, a clear, precise hand-back for the latter.

**Step 10: Re-verify one belief before spending a quarter on it.**
Before committing meaningful engineering time to any SEO-motivated project, pick the specific factual claim it rests on and check it against current documentation. Add it, dated, to your running belief list either way.

---

## Produce the artifact

The artifact for this lesson has two parts: the migration runbook, and the belief-hygiene log. Both are meant to be living documents, not one-time write-ups.

```
MIGRATION RUNBOOK — [Project Name]
=====================================================

SCOPE
  [What is moving: path restructure / replatform / domain change /
   subdomain consolidation. Old domain(s) and new domain(s), or old
   and new path patterns.]

1. INVENTORY (frozen as of: [date])
   Source: [crawl tool / log analysis / analytics export]
   Total URLs: [N]
   Fields captured per URL: [traffic window, top queries if known,
   known external backlinks y/n]
   Location of frozen file: [path / link]

2. REDIRECT MAP
   Total mapped: [N] of [N inventory URLs] — [must equal 100%,
   or list the explicit decision for every unmapped URL below]
   Unmapped URLs and their explicit decision:
     - [URL]: [redirect to nearest parent / 404 on purpose — reason]
   Chain check: [confirmed zero multi-hop chains, or list remaining
   chains and why they're accepted]
   Blanket catch-all to homepage: [NONE — confirm explicitly]

3. INTERNAL LINKS UPDATED
   [Navigation / footer / related-content / sitemap / canonical tags
   — confirm each points at new URLs directly, not via redirect]

4. SIGNALS CARRIED ACROSS
   Canonical tags:      [verified per template — list templates checked]
   hreflang clusters:   [verified self-reference + bidirectional
                          return links per cluster, or N/A]
   Structured data:     [types verified present on new templates,
                          against current schema.org vocabulary]

5. STAGING → PRODUCTION
   Staging protection:  [auth / Disallow / both]
   Un-block step owner: [name]
   Un-block verified via: [live fetch of production robots.txt +
                            rendered HTML, timestamp: ______]

6. DOMAIN MOVE (if applicable)
   Change of Address submitted for:
     - [subdomain 1] — [date]
     - [subdomain 2] — [date]
     - [subdomain N] — [date]

7. LAUNCH-DAY VERIFICATION
   Redirect sample checked (raw status codes, not browser clicks):
     [N URLs sampled] — [301/308 confirmed: Y/N, exceptions listed]
   Staging block confirmed removed in production: [Y/N, timestamp]

8. MONITORING WINDOW
   Duration: [N weeks]
   Metrics tracked: [crawl activity, coverage states, canonical
                      agreement, impressions]
   Cadence: [daily / weekly check-in, owner: ______]

9. ROLLBACK TRIGGER (agreed BEFORE launch)
   Trigger condition: [e.g., "impressions down >X% sustained
                        over Y days" / "redirect map error rate
                        above X%"]
   Decision owner: [name/role]
   Rollback mechanism: [what actually happens if triggered]

=====================================================
BELIEF HYGIENE LOG
=====================================================
  Claim                          | Verified on  | Source
  --------------------------------|--------------|------------------
  [e.g., "Indexing API covers    | [date]       | [doc URL]
   general pages"]                |              |
  [claim 2]                       | [date]       | [source]
  [claim 3]                       | [date]       | [source]

  Rule: before spending a quarter of engineering time on advice
  resting on one of these, re-check it against current docs —
  do not run on the verification date alone.
```

Fill every field for a real migration or a real running list. A migration runbook with a blank rollback-trigger field is not a plan — it is a hope.

---

## Pitfalls

**Pitfall 1: The blanket redirect to the home page.**

The tell: the redirect map has a catch-all rule at the bottom — "anything not explicitly matched, redirect to `/`" — added because the long tail of old URLs ran out of time to map individually before launch.

Fix: treat every unmapped URL as a decision, not a default. Redirect it to the nearest genuine topical equivalent, or let it return a 404/410 on purpose. A blanket redirect to the home page satisfies "we redirected everything" on paper while functioning as a mass 404 in practice — the accumulated value of every one of those URLs is destroyed, not transferred.

**Pitfall 2: Treating launch day as the finish line.**

The tell: the team watches dashboards for the first few hours after cutover, sees nothing alarming, and moves on to the next project. Three weeks later someone notices organic traffic has been declining and nobody has been watching Search Console coverage states since launch day.

Fix: the crawl-render-index pipeline is slow and asynchronous by design (L01, L03, L09) — a migration cannot be evaluated on launch-day data. Build the multi-week monitoring window and the rollback trigger into the plan before launch, with a named owner checking on a defined cadence, not as an afterthought once something looks wrong.

**Pitfall 3: Shipping the staging `Disallow` to production.**

The tell: the new site launches, and crawl activity for the new domain stays near zero for days while everyone is busy watching other things. Eventually someone checks the live robots.txt and finds `Disallow: /` still in production, copied over from the staging environment along with everything else.

Fix: make removing the staging block, and verifying that removal with a live production fetch, its own explicit, checked step on the launch runbook — separate from "deploy to production," which is where it silently gets assumed to have happened.

**Pitfall 4: A redirect map that's correct at the origin but downgraded at the edge.**

The tell: a spot-check by clicking through a few old URLs in a browser looks fine — the user lands on the right new page. A raw-header check later reveals the CDN or load balancer is serving 302s where the origin config specified 301s.

Fix: verify actual status codes with a tool that shows raw response headers, for a meaningful sample of the map, both immediately after launch and periodically afterward — not by clicking links and trusting that the destination being correct means the signal strength is correct.

**Pitfall 5: Rebuilding templates and silently dropping canonical, hreflang or structured data.**

The tell: the new site looks and functions correctly in QA, because QA checked what's visible on the page. Weeks after launch, structured-data reports in Search Console show enhancement types that used to be present are now empty, or a previously working hreflang cluster starts surfacing as a duplicate-content issue.

Fix: put these three signals on the migration's explicit sign-off checklist, verified per template, because none of them are visible in a normal visual or functional QA pass — they require someone to deliberately go looking.

**Pitfall 6: Deciding the rollback trigger during the incident instead of before launch.**

The tell: three weeks post-launch, impressions are down, and the team spends a meeting arguing about whether the drop is "normal migration noise" or "a real problem," with no pre-agreed number to settle the argument either way.

Fix: agree on the specific, measurable trigger and the person with authority to pull it, in writing, before launch — while everyone is calm and can reason about it clearly, not while everyone is anxious and motivated to interpret ambiguous data in whichever direction is more comfortable.

**Pitfall 7: Attempting an engineering fix for a content or authority problem to seem responsive.**

The tell: someone asks "can we improve rankings for this competitive term," and instead of naming that this is a content-and-authority question, the request gets quietly routed into a markup or technical change that was never going to move the metric — a schema tweak, a title rewrite, a re-crawl request — because it feels better to do *something* engineering-shaped than to say the honest thing.

Fix: name the request's actual category precisely (fetchability, indexing, markup, architecture, versus content, authority, brand) and say so plainly. A clear, well-reasoned hand-back protects credibility better than a token technical change that predictably fails to move the number, and then gets blamed on "SEO not working."

**Pitfall 8: Reaching for the Indexing API, IndexNow, or `llms.txt` as a general fix without knowing their actual scope.**

The tell: a team builds a pipeline pinging the Indexing API for ordinary content pages, expecting faster indexing, because the API accepts the submission and returns 200 — with nobody having checked what the API is actually scoped to. Or a team implements IndexNow expecting it to help Google indexing. Or a team adds `llms.txt` believing it is required for Google visibility.

Fix: know the actual, documented scope of each before reaching for it. The Indexing API covers only `JobPosting` and `BroadcastEvent`-in-`VideoObject` — everything else it accepts is silently ignored. IndexNow is not supported by Google at all (only Bing, Yandex, Naver, Seznam, Yep), so implementing it is a decision about non-Google traffic specifically. `llms.txt` is explicitly not required for Google Search visibility or ranking per Google's own June 2026 documentation. Decline or scope each request based on what it actually does, not on what its name suggests it might do.

**Pitfall 9: Running on a fact that expired without noticing.**

The tell: a runbook, an onboarding doc, or a team's working assumptions still reference FID as a Core Web Vital, recommend FAQ or HowTo markup for rich results, mention pinging a sitemap URL, or link to the retired Mobile-Friendly Test — because that's what was true when the document was written, and nobody has revisited it since.

Fix: keep a dated list of the specific claims your decisions rest on, and re-verify the relevant one against current documentation before committing meaningful time to a project built on it — treat your own knowledge the way you'd treat a pinned dependency version, not as a fact that, once learned, stays true forever.

---

## Terms used

- **Inventory freeze** — A complete, point-in-time snapshot of every live URL on a site before a migration begins, with traffic and ranking value attached where available. The ledger every later step of the migration is checked against.

- **Single-hop redirect** — A 301/308 redirect from the original old URL directly to its final new destination, with no intermediate redirect in between. The opposite of a redirect chain.

- **Redirect chain** — Multiple sequential redirects a request must follow before reaching a final destination. Costs latency, dilutes signal, and typically accumulates when new redirects are stacked on old ones rather than collapsed.

- **Blanket catch-all redirect** — An unmapped URL redirected to a generic destination (most commonly the home page) instead of a specific new equivalent. Functionally equivalent to a mass 404 for ranking-value purposes, despite technically being a 301.

- **Change of Address tool** — A Search Console feature used to signal a permanent domain move to Google, submitted per verified property. Must be run separately for every subdomain variant involved in a domain move, per June 2026 guidance — not only the primary domain.

- **Rollback trigger** — A specific, measurable condition (e.g., a defined drop in impressions sustained over a defined period) and a named decision-owner, agreed upon before a migration launches, used to decide objectively whether to revert.

- **Staging block** — Authentication and/or a `Disallow` rule used to keep a pre-launch environment unreachable or uncrawlable. Must be explicitly removed and verified at launch — shipping it to production is a specific, well-documented failure mode.

- **Ownership boundary** — The line between what engineering can fix (fetchability, indexing mechanics, markup, site architecture, migration safety) and what it cannot (content quality, search demand, external authority and links). Central to this rung's refusal discipline.

- **Indexing API scope** — The Indexing API is documented as supporting only `JobPosting` pages and `BroadcastEvent` markup within `VideoObject`. It accepts and returns 200 for other URL types without indexing them any faster — a documented limitation, not a bug.

- **Belief hygiene** — The practice of keeping a dated record of the specific factual claims underlying your working decisions, and re-verifying them against current documentation before committing significant time to work that depends on them.

---

## Going deeper

**Read:**

- Google's own documentation on site moves and the Change of Address tool is the primary source for the subdomain requirement covered in this lesson — read it directly rather than through a summary, since migration guidance is exactly the kind of content that gets updated on a rolling basis.
- The canonicalisation-signal-strength documentation referenced in L05 is worth re-reading specifically through a migration lens: a migration is the scenario where the gap between "redirect" and "hint" (canonical tag) matters most, because you are asking for maximum signal transfer, not routine deduplication.
- For the refusal half of this lesson, there is no single authoritative source to point to — it is a professional judgment developed by encountering enough requests to recognize the pattern. Keep your own running list of requests you've triaged and how, and revisit it periodically; it becomes more accurate with volume, not with more reading.

**Practice:**

- Take a real site (yours, or one you have crawl access to) and build the inventory-freeze step for real: crawl it, export the URL list, and attach whatever traffic or ranking data you can access. Notice how much effort even this first step takes at real scale — that effort is exactly what a rushed migration skips.
- Pick a completed migration you have access to the history of — your own team's or a public case study — and audit its redirect map for chains and blanket catch-alls after the fact. Even a "successful" migration usually has at least a few of both hiding in its long tail.
- Write your own belief-hygiene log right now, before touching another migration project. List three specific SEO claims you currently operate on. For each, find the current documentation and check whether it's still accurate. Date the check. Repeat this exercise on a fixed schedule rather than only when something breaks.

**You've reached the top of the ladder.**

Rung 1 gave you the pipeline and the ownership boundary. Rungs 2 through 9 gave you every mechanism inside that boundary: status codes and redirects, the crawl/render/index split, rendering architecture, canonicalisation, the access-control layer, metadata and structured data, site architecture and hreflang, and measurement in honest proportion. This rung asked you to compose all of it under real stakes — a migration that can erase years of value in an afternoon — and then asked something harder than composing mechanisms: knowing precisely where your competence ends, saying so without apology, and treating your own knowledge as something that expires and needs checking, not something you finish learning once. That combination — mechanism plus boundary plus humility about your own facts — is what separates an engineer who executes SEO tasks from one who can be trusted to own SEO risk.
