# L06 — Rendering and Delivery Strategy
> **Pick the right delivery mode, not the default one**: Map your app's content volatility and audience onto the rendering spectrum, score the options with the method, and document the perf and cost consequences of each position on the dial.

**Tier:** Intermediate  ·  **Lesson handle:** A decision record selecting a rendering strategy for a concrete app profile, scored against criteria, with the ship-faster default and the hardened variant both named and their perf/cost/operational consequences spelled out.

---

## Intuition

Imagine a newspaper. Not a website — an actual physical newspaper. The editors set the type the night before, print ten thousand copies, and truck them to doorsteps by 6 AM. Every reader gets the exact same page. The cost of production is paid once; distribution is nearly free. The limitation is obvious: if something changes after the trucks leave, you can't update the copy sitting on someone's kitchen table.

Now imagine a diner that prints menus fresh each morning. More work per day, but last night's sold-out special is already gone. Now imagine a waiter who describes today's specials verbally at your table — fully dynamic, fully personalised, but the waiter has to do work for every single diner.

Rendering strategy is that same spectrum. At one end you pay the production cost once, at build time, and hand out identical pre-made responses forever. At the other end you compute a fresh, personalised response for every request. Every point on the spectrum makes a different deal: less per-request work vs. fresher content vs. personalisation vs. how fast the first byte reaches the user's browser.

The mistake teams make is not choosing a position deliberately — they just use whatever their framework defaulted to, or whatever they used on the last project. This lesson is about making the choice consciously.

---

## What's Actually Happening

### The rendering spectrum, named precisely

**Client-Side Rendering (CSR)**
The server sends a near-empty HTML shell and a JavaScript bundle. The browser downloads the bundle, executes it, calls APIs, and constructs the DOM entirely in the client. First Contentful Paint (FCP) is late because nothing meaningful is in the initial HTML. Time to Interactive (TTI) is also late. SEO is hard unless you bolt on a separate prerender layer. The upside: the server is nearly stateless — you can serve the shell from a CDN forever. Subsequent navigation is fast because only data travels over the wire, not markup.

*When it fits:* authenticated dashboards and internal tools where SEO is irrelevant and users have already paid the load cost once per session.

**Server-Side Rendering (SSR)**
Every request triggers a server-side render. The server fetches data, runs your framework's render function, produces a complete HTML string, and sends it down. The browser gets meaningful HTML immediately — FCP is early. Then the JavaScript bundle arrives and "hydrates" the server-rendered HTML, attaching event listeners without re-rendering. TTI depends on how large the hydration payload is.

*When it fits:* pages where content changes frequently (feeds, search results, live scores) or where per-request personalisation is required.

**Static Site Generation (SSG)**
At build time, the framework pre-renders every page to static HTML files. Those files are uploaded to a CDN. Every user receives the same file from the edge. TTFB is as low as it can go — you're literally serving a file. There is no server to slow things down or scale up. The cost is that content is frozen until the next build, and build times grow with the number of pages.

*When it fits:* marketing sites, documentation, blogs — anything where content changes on a publishing cadence rather than user-driven real-time updates.

**Incremental Static Regeneration (ISR)**
A middle position between SSG and SSR, pioneered by Next.js. Pages are pre-rendered statically, but individual pages can be re-validated and re-generated in the background after a configured time window (or on-demand via a webhook). The user gets a static, CDN-cached response most of the time, but stale pages are quietly regenerated without a full site rebuild.

*When it fits:* e-commerce product pages, news articles, profile pages — high-volume pages that change occasionally but don't need per-request freshness.

```javascript
// pages/recipes/[slug].js
export async function getStaticProps({ params }) {
  const recipe = await fetchRecipe(params.slug);
  return {
    props: { recipe },
    revalidate: 3600, // regenerate this page in the background at most once an hour
  };
}

export async function getStaticPaths() {
  return { paths: [], fallback: 'blocking' }; // build unseen pages on first request
}
```
*The `revalidate` value is the staleness window from the rendering strategy decision record — not a magic number.*

**Streaming SSR**
A refinement of SSR: instead of waiting for all data to be ready before sending any HTML, the server streams HTML in chunks. The browser can start rendering and parsing resources while the slow parts of the page are still being computed. React 18's Suspense-based streaming and HTTP chunked transfer encoding power this. The user sees something on screen sooner; perceived performance improves even when raw data latency does not.

*When it fits:* any SSR page where some data is fast (the shell, navigation) and some is slow (user-specific feed, personalized recommendations). Streaming lets you not block the fast parts on the slow ones.

**Islands Architecture**
The page is server-rendered as mostly-static HTML. Only specific interactive regions — "islands" — are hydrated with JavaScript. Everything else is inert HTML with zero JS overhead. Astro pioneered this explicitly; Qwik takes it further with resumability (serializing component state into the HTML so hydration is deferred until the exact moment of interaction). The win is dramatic: a mostly-static page pays almost no hydration cost.

*When it fits:* content-heavy sites with isolated interactive widgets — a marketing page with a pricing calculator, a documentation site with a copy-button, a blog with a comment section.

### The hydration cost you cannot ignore

Every SSR or SSG page that ships JavaScript pays a hydration cost. Hydration is the process of the browser re-running your component tree on top of the server-rendered HTML to attach event listeners. It is redundant work — you are essentially rendering twice. For small apps this is negligible. For large apps it is a serious TTI tax.

The hydration cost scales with:
- Bundle size (larger bundle = more parse and execute time)
- Component tree depth (more components = more reconciliation work)
- Data payload (larger serialized state = more deserialization)

Partial hydration (islands) addresses this by only hydrating what actually needs it. Progressive hydration addresses it by deferring hydration of below-the-fold components until they scroll into view.

### The edge vs. the origin

Where your rendering runs matters as much as how. An origin server in us-east-1 adds 150–250 ms of network latency for a user in Tokyo before a single byte is sent. Edge compute (Cloudflare Workers, Vercel Edge Functions, Deno Deploy) runs your render logic in a datacenter close to the user — often under 30 ms of network overhead. The tradeoff: edge runtimes are constrained. You cannot run arbitrary Node.js (no native modules, limited filesystem access, shorter CPU budgets). Database connections at the edge are expensive because most databases don't replicate to every PoP — you end up with a fast edge-to-user leg and a slow edge-to-database leg that eats your gains.

The decision matrix:
- Static assets and pre-rendered HTML: always serve from CDN edge. No debate.
- SSR with a regional database: probably better at the origin, close to your data.
- SSR with edge-compatible data (KV stores, distributed databases, or caching layers): edge runtime can win.
- Streaming with personalization headers (A/B test, geo, auth): edge is natural because you can modify the stream without touching the origin.

### Content volatility and audience: the two master inputs

Before touching any framework, answer two questions:

**1. How often does this content change?**

| Volatility | Example | Natural mode |
|---|---|---|
| Never / rarely | Legal pages, FAQs | SSG |
| On a publishing schedule | Blog posts, product catalog | SSG or ISR |
| Continuously but not per-user | Live sports scores, trending feed | SSR or ISR with short TTL |
| Per-request, per-user | Inbox, account dashboard | SSR or CSR |

**2. Who is the audience and what do they care about?**

| Audience signal | Implication |
|---|---|
| Public, unauthenticated, Google-indexed | SEO matters → SSR or SSG |
| Authenticated SPA users | SEO irrelevant → CSR acceptable |
| Mobile-first, low-bandwidth markets | Minimize JS payload → SSG + islands |
| Power users on fast connections, high interactivity | Hydration cost is tolerable → SSR or CSR |

These two inputs together — volatility and audience — almost always point to a region of the rendering spectrum. The rest of the decision is about confirming the fit with the criteria you extracted in L02 and applying the dial from L05.

```mermaid
flowchart TD
    A["How often does content change?"] -->|"Never / rarely"| SSG["SSG"]
    A -->|"On a publishing schedule"| B{"Public and SEO-sensitive?"}
    A -->|"Continuously, not per-user"| SSR1["SSR or ISR with short TTL"]
    A -->|"Per-request, per-user"| C{"SEO required?"}
    B -->|"Yes"| ISR["SSG or ISR"]
    B -->|"No"| SSR2["SSR"]
    C -->|"Yes"| SSR3["SSR"]
    C -->|"No"| CSR["CSR"]
```

*Content volatility is the first fork; audience and SEO needs narrow the remaining branches down to a rendering mode.*

---

## The Workflow (copy this)

Run this every time you face a rendering strategy decision. The steps map directly to the method from L03 and the dial from L05.

**Step 1: Classify every major page or view by content volatility.**

List the distinct page types in your app (home, product detail, search results, user dashboard, checkout, etc.) and assign each a volatility label: `static`, `scheduled`, `continuous`, or `per-user`. If a single page mixes volatility levels (e.g., a product page with a static description but a live inventory count), note that too — it is a candidate for islands or streaming.

**Step 2: State your audience constraints.**

Write one sentence each on: (a) whether SEO matters and why, (b) the performance profile of your target user (device class, connection speed, geography), (c) whether personalisation is required and at what granularity (none / cohort-level / per-user).

**Step 3: Translate constraints into measurable criteria.**

Pull the criteria framework from L02. For rendering decisions, the typical criteria are:

- **TTFB** (time to first byte): target a number, e.g., p75 < 200 ms
- **FCP** (first contentful paint): target a number, e.g., p75 < 1.5 s on 4G mobile
- **TTI** (time to interactive): target a number, e.g., p75 < 3.5 s
- **SEO crawlability**: binary (is full HTML present in the initial response?)
- **Infra cost**: CDN-only vs. compute-per-request, quantified if possible
- **Operational complexity**: number of moving pieces to deploy, monitor, and debug
- **Build time / deploy latency**: how long between "content changes" and "user sees it"

Weight these. For a marketing site, TTFB and SEO dominate. For a SaaS dashboard, TTI and operational simplicity dominate.

**Step 4: Generate your candidate options.**

Based on steps 1–3, name two to four realistic rendering strategies for the app. Don't list all six modes for the sake of it — name only the ones that plausibly fit. Common candidates for a given profile:

- Public content site: SSG vs. ISR vs. SSR
- Mixed public/auth app: SSG for marketing + CSR for app shell vs. SSR throughout vs. hybrid per-route
- High-volume e-commerce: SSG+ISR vs. edge SSR

**Step 5: Score each candidate against each criterion.**

Use a simple 1–3 scale (1 = poor fit, 2 = acceptable, 3 = strong fit) or a quantitative estimate where you have data. For criteria you are uncertain about, note the uncertainty rather than guessing. A table works well.

**Step 6: Apply the dial.**

For each serious candidate, name the "ship faster" version and the "hardened" version explicitly:

- *Ship faster*: what is the simplest implementation of this strategy — fewest moving parts, lowest ops burden, fastest to production?
- *Hardened*: what does the robust, production-tuned version look like — edge delivery, cache invalidation strategy, monitoring, fallbacks?

Name the debt the fast version incurs. Name the operational burden the hardened version adds.

**Step 7: State your decision and record it.**

Pick the strategy. Write the decision record (see "Produce the Artifact" below). The record captures not just what you chose but why the alternatives lost, what assumptions the choice rests on, and under what conditions you should revisit.

---

## Produce the Artifact

Below is a worked example. The scenario: a mid-size recipe and meal-planning app. It has a public recipe catalog (~50,000 recipes), a personalised meal planner (authenticated users), and a weekly "featured recipes" editorial section updated by a small content team. SEO on the catalog is a primary acquisition channel.

---

### Rendering Strategy Decision Record — RecipePlan App

**Date:** 2026-06-13
**Author:** [your name]
**Status:** Proposed

---

#### App profile

| Page type | Volatility | Audience | Personalised? |
|---|---|---|---|
| Recipe detail pages (~50k) | Low (content team edits ~20/day) | Public, Google-indexed | No |
| Recipe search / browse | Continuous (faceted, real-time filters) | Public | No (cohort-level A/B) |
| Weekly featured section | Scheduled (updated Mon 9 AM) | Public | No |
| Meal planner / dashboard | Per-user | Authenticated only | Yes |
| Auth pages (login, signup) | Static | Public | No |

#### Criteria and weights

| Criterion | Weight | Why |
|---|---|---|
| SEO crawlability | High | Catalog is primary organic acquisition channel |
| FCP on recipe detail (p75 4G mobile) | High | 60% of users are mobile; bounce rate sensitive to load time |
| TTFB on recipe detail (p75) | High | Correlates directly with Core Web Vitals ranking signal |
| Personalisation support | Medium | Required for planner; irrelevant for catalog |
| Infra cost per request | Medium | 50k pages * ~10k daily views = scale matters |
| Operational complexity | Medium | Team of 4 engineers, no dedicated infra |
| Build/publish latency | Low | Editors accept up to 30-minute propagation delay |

#### Candidate strategies

**Option A — SSG for catalog + CSR for planner**
Pre-render all recipe pages at build time. Serve from CDN. The planner is a separate authenticated SPA shell, full CSR.

**Option B — ISR for catalog + SSR for planner**
Render recipe pages on first request then cache at edge with a 1-hour TTL. Re-render on demand via webhook when content changes. SSR the planner per-request.

**Option C — SSR throughout**
Full server-render for every route. Single deployment target. No static phase.

**Option D — SSG for catalog + SSR for planner (hybrid per-route)**
Pre-render the catalog at build time. SSR only the authenticated routes. Same framework handles both; the CDN serves static pages directly and routes auth requests to the server.

#### Scoring

| Criterion | Option A | Option B | Option C | Option D |
|---|---|---|---|---|
| SEO crawlability | 3 | 3 | 3 | 3 |
| FCP (4G mobile, catalog) | 3 | 3 | 2 | 3 |
| TTFB (catalog p75) | 3 | 3 | 1* | 3 |
| Personalisation support | 3 | 3 | 3 | 3 |
| Infra cost | 3 | 2 | 1 | 2 |
| Operational complexity | 2 | 2 | 1 | 2 |
| Build/publish latency | 1** | 3 | 3 | 1** |
| **Total** | **18** | **19** | **14** | **17** |

*Option C's TTFB on catalog assumes origin server in us-east-1; 150+ ms baseline for non-US users before rendering begins.
**Option A and D: with 50k pages and ~20 edits/day, a full rebuild takes 12–18 minutes on current CI. This is within the stated 30-minute tolerance but approaching it.

#### Decision: Option B — ISR for catalog + SSR for planner

ISR wins over pure SSG because it solves the build latency risk without sacrificing CDN delivery. Recipe pages are served from edge cache (TTFB < 50 ms at CDN PoPs) and are freshened within 1 hour of any content edit, with an on-demand revalidation webhook for urgent corrections. The planner is SSR per-request; it's authenticated and personalised so caching at the CDN layer would require per-user cache keys, which eliminates the cost benefit.

Option C was eliminated primarily on infra cost and TTFB. Serving 50k recipes from an origin server means paying compute for every catalog view and incurring network latency for non-local users — both unnecessary given the low content volatility.

Option A was close, but the build latency ceiling is already being approached. If the content team grows or the catalog expands to 200k pages, the build time crosses the 30-minute tolerance. ISR avoids that ceiling.

---

#### The dial: ship-faster default vs. hardened variant

**Ship-faster default (ship in week 1)**
- Deploy Next.js with `getStaticProps` + `revalidate: 3600` on all recipe routes
- SSR the `/planner` route segment with `getServerSideProps`
- Host on Vercel or similar PaaS that handles ISR out of the box
- No custom CDN config; the platform CDN is good enough to start
- No on-demand revalidation webhook yet — rely on time-based TTL

*Debt incurred:*
- Content changes take up to 1 hour to propagate (acceptable per current SLA, but no escape hatch for urgent corrections)
- No explicit cache monitoring; you won't know if ISR revalidation is silently failing
- SSR planner has no fallback if the data layer is slow; a slow query blocks the response

**Hardened variant (sprint 3–4)**
- Add an on-demand revalidation webhook triggered by the CMS on publish; urgent corrections propagate in < 5 minutes
- Instrument TTFB and cache-hit ratio per route segment (Vercel Analytics or custom header logging)
- Add Suspense streaming boundaries to the planner so slow personalization data doesn't block the shell render
- Configure stale-while-revalidate behavior explicitly; add a `Cache-Control: s-maxage=3600, stale-while-revalidate=86400` header for the catalog routes to control CDN behavior across providers
- Add a fallback UI for the planner when SSR data fetch exceeds 2 seconds (skeleton + deferred hydration)

*Operational burden added:*
- CMS webhook endpoint to build, secure, and monitor
- Cache invalidation observability (you need to know when it breaks)
- Streaming boundaries require careful data dependency mapping

---

#### Assumptions and revisit triggers

| Assumption | Revisit trigger |
|---|---|
| Build latency stays under 30 min | Catalog exceeds 150k pages OR content team doubles edit velocity |
| ISR revalidation is reliable on chosen platform | > 2 incidents of stale content going undetected per quarter |
| Planner SSR latency is acceptable | p75 SSR response time exceeds 800 ms consistently |
| SEO remains primary catalog acquisition | If paid acquisition overtakes organic, SEO weight drops and SSG/ISR advantage shrinks |

---

*(End of worked example)*

---

## Pitfalls

**Pitfall 1: Choosing the rendering strategy based on the framework you already know.**

The symptom: "We're a Next.js shop, so we'll use SSR." The fix: run the method first. The framework is a constraint you apply after you know the target strategy, not before. If your analysis lands on SSG-heavy with islands, a framework that treats SSR as the default path will fight you. Let the strategy drive the framework choice, not the reverse.

**Pitfall 2: Treating ISR as a free lunch.**

ISR is genuinely useful but it introduces a distributed caching problem. Pages can be stale for the full TTL window. Different CDN PoPs can serve different versions of the same page simultaneously during revalidation. If your content has correctness requirements (pricing, availability, legal text), ISR's stale window is a bug, not a tradeoff. Either use a short TTL (which increases revalidation load) or add on-demand invalidation. Document the staleness window explicitly in your decision record.

**Pitfall 3: Ignoring hydration cost on "SSR" pages.**

Teams add SSR to improve FCP and are baffled when their Lighthouse TTI score is still terrible. FCP improved — the user sees content sooner. But TTI didn't because the 400 KB JavaScript bundle takes 4 seconds to parse and execute on a mid-range Android phone, and hydration blocks interactivity. SSR improves FCP; it does nothing for TTI unless you also reduce the JS payload. If you care about TTI, measure it separately and use bundle analysis, code splitting, and partial hydration to address it.

**Pitfall 4: SSG on large catalogs without a build time strategy.**

A 100,000-page site with a 5-second average build time per page takes 138 hours to build. Obviously nobody waits for that, but the degraded version is still painful: a 10-minute full rebuild blocks deployments and frustrates the content team. The fix is not "don't use SSG" but "use ISR for the long tail and SSG only for the high-traffic head, and/or use incremental builds that only rebuild changed pages."

**Pitfall 5: Serving SSR from a single-region origin for a global audience.**

You added SSR, FCP improved in your local testing, you shipped — and your European users still see 2-second TTFBs because your server is in Ohio. TTFB is a network-and-compute problem; SSR solves the compute-per-request part but adds nothing to the network part. The network part is solved by edge delivery. If your SSR renders can run at the edge (no native Node.js modules, edge-compatible data access), move them there. If they can't, put a CDN in front and cache aggressively where personalisation allows.

**Pitfall 6: Mixing rendering modes without documenting the routing contract.**

Many apps end up with SSG for marketing, SSR for authenticated routes, and CSR for the in-app shell — which is a legitimate and good pattern. The pitfall is not documenting which routes use which mode, so the next engineer adds a `getServerSideProps` to a statically-generated marketing page (now it's silently SSR and serving from origin instead of CDN) or adds client-side navigation that jumps from a hydrated CSR app into a server-rendered page and creates a jarring full-page reload. Document the routing contract: which path prefixes are static, which are server-rendered, which are client-rendered.

**Pitfall 7: Conflating "we use React" with "we have to hydrate everything."**

The islands architecture and partial hydration approaches exist in the React ecosystem (via Astro, or via manual lazy-loading of interactive components). You do not have to hydrate the entire page just because the page was built with React components. If 80% of your page is inert content and 20% is interactive, only 20% needs hydration JS. Audit your interactivity budget before defaulting to full hydration.

---

## Terms Used

**CSR (Client-Side Rendering):** The server sends a minimal HTML shell; the browser executes JavaScript to fetch data and construct the full DOM. FCP is late; SEO requires additional tooling.

**SSR (Server-Side Rendering):** The server renders a complete HTML document on each request. FCP is early; TTI depends on hydration cost.

**SSG (Static Site Generation):** Pages are pre-rendered at build time and served as static files from a CDN. TTFB is minimal; content is frozen until the next build.

**ISR (Incremental Static Regeneration):** Pre-rendered static pages that are re-generated in the background after a configured TTL expires or on an explicit revalidation signal. Combines CDN delivery with eventual freshness.

**Streaming SSR:** Server sends HTML in chunks over a persistent HTTP connection as data becomes available, rather than buffering the full render. Improves perceived performance for pages with heterogeneous data latency.

**Islands Architecture:** A page rendering approach where the majority of the page is inert server-rendered HTML and only explicitly designated interactive regions ("islands") are hydrated with JavaScript.

**Hydration:** The browser-side process of attaching JavaScript event listeners and state to server-rendered HTML, making it interactive. Hydration is redundant rendering work — it re-runs component logic the server already ran.

**Partial Hydration:** Only hydrating the interactive components on a page rather than the entire component tree. Reduces TTI on content-heavy pages.

**Progressive Hydration:** Deferring hydration of off-screen components until they enter the viewport, spreading the hydration cost over time.

**TTFB (Time to First Byte):** How long from the request being sent until the first byte of the response arrives. Affected by server location, compute time, and network latency.

**FCP (First Contentful Paint):** How long until the browser renders the first non-empty content (text, image). Affected by TTFB and how much meaningful content is in the initial HTML.

**TTI (Time to Interactive):** How long until the page is reliably responsive to user input. Affected by JavaScript bundle size and hydration cost.

**Edge compute:** Running server-side logic in a CDN provider's network close to the user, rather than a centralised origin server. Low network latency; constrained runtime environment.

**Stale-while-revalidate:** A caching pattern where a stale (expired) cached response is served immediately while a fresh version is fetched in the background, trading correctness for perceived speed.

**Content volatility:** How frequently the content on a given page changes relative to how frequently users request it. The primary input to rendering mode selection.

**Revalidation webhook:** A server endpoint that, when called (typically by a CMS on content publish), triggers immediate cache invalidation and re-generation of affected pages in an ISR setup.

---

## Going Deeper

**Measure before you commit.** Before finalising a rendering strategy, run a Lighthouse audit or WebPageTest on a representative prototype of your heaviest page type in each candidate mode. Synthetic numbers in your scoring table are useful; real measurements from a staging environment are better.

**Read on hydration cost specifically:**
- Miško Hevery's writing on Qwik and resumability is the clearest articulation of why traditional hydration is wasteful and what an alternative looks like.
- The Astro docs section on the islands architecture explains partial hydration concretely with before/after JS payload numbers.
- Ryan Carniato's "Why Efficient Hydration in JavaScript Frameworks is so Challenging" (dev.to) walks through the mechanics of reconciliation during hydration.

**Practice the drill:**
Take an app you know well — a side project, a past employer's product, anything you can reason about concretely. Apply steps 1–7 of the workflow above. The goal is not to produce a perfect record; it's to practice translating "I know this app" into "I have explicit criteria and I can score options against them." The discomfort you feel when you try to put a number on "infra cost" or "operational complexity" is the point — that discomfort surfaces the assumptions you normally leave implicit.

**Bridge to L07:**
Rendering strategy sets the outer shape: where HTML is produced and when. But the framework you use to produce it, the state model that populates it, and the data layer that feeds that state all have to be compatible with the rendering strategy you just chose. SSR constraints the data fetching pattern (you must be able to fetch on the server, often without browser-only APIs). ISR constrains how you think about per-user state (it cannot live in the static layer). Streaming constrains how you compose Suspense boundaries. L07 treats framework, state, and data as a coupled system and shows how a mismatch between any two of them surfaces as bugs, performance problems, or architectural regret.
