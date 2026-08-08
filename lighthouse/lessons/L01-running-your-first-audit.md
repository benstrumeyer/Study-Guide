---
title: "L01 — Running Your First Audit"
series: Lighthouse — Web Quality Auditing
rung: 1
tier: Beginner
tags: [lighthouse, web-performance, auditing, devtools, pagespeed-insights, cli]
---

# L01 — Running Your First Audit
> **The engine has four dials**: Lighthouse is an auditing engine with four scored categories that you can run from several front-ends — and the tool, environment, and form factor all move the number before you ever touch the code.

**Tier:** Beginner  ·  **Lesson handle:** Audit a real public page three ways — DevTools, the CLI (`npx lighthouse <url> --view`), and PageSpeed Insights — and produce a one-paragraph written comparison of why the same URL yields three slightly different scores.

---

## Intuition

Imagine you hire three home inspectors to evaluate the same house. They all use the same checklist, they all follow the same professional standard, and they'll all flag the cracked foundation. But one inspector arrived at 9 a.m. on a sunny day, another came at dusk in the rain, and the third works for a regional agency that drives a standardized fleet vehicle and measures square footage with a calibrated laser instead of a tape measure. Their final summary scores will be close — but not identical. The differences do not mean one inspector is lying. They mean the *measurement context* is part of the result.

Lighthouse works exactly this way.

Lighthouse is an open-source auditing engine maintained by Google's Chrome team. It loads a page, instruments it, collects timing data and DOM snapshots, evaluates hundreds of sub-checks, and rolls everything up into category scores from 0 to 100. You, the developer, never interact with the engine directly — you interact with one of its *front-ends*: the panel baked into Chrome DevTools, the `lighthouse` npm package you run from a terminal, or PageSpeed Insights (PSI), the web app Google hosts at `pagespeed.web.dev`.

All three front-ends use the same underlying Lighthouse engine. They will agree on the big picture: if your page has a 12 MB uncompressed hero image and zero lazy-loading, every front-end will tell you that. But they run in different environments, against different hardware models, with different versions of Chrome, and some add extra data sources that others cannot access. That produces score differences of five to twenty points on the Performance category alone — routinely, on the same URL, on the same day.

Learning to run all three, and to articulate why the numbers differ, is the first thing a competent auditor can do that a confused one cannot.

---

## What's actually happening

### The four current categories

As of Lighthouse 12 (released May 2024, current as of this writing), Lighthouse scores four categories. The PWA (Progressive Web App) category was retired in v12 — you may see it mentioned in older tutorials or blog posts, but it is gone from current tooling.

**Performance** — The one everyone fixates on. This is a weighted sum of several page-timing metrics. The score is computed from a log-normal distribution curve calibrated against real-world site data; a raw metric value is converted to a sub-score, the sub-scores are weighted and summed, and the result is scaled to 0–100. Because of the log-normal curve, the score is deliberately non-linear: the effort required to move from 50 to 60 is different from the effort to move from 85 to 95. (Rung 2 — "Scores as Distributions, Not Grades" — covers this in full. For now, just note that the number is not a percentage of some maximum.)

**Accessibility** — How navigable the page is for users with disabilities, evaluated against WCAG guidelines. Things like color contrast ratios, presence of `alt` text, ARIA roles, keyboard navigability. This score is also 0–100, but unlike Performance it is not weighted by a continuous distribution — it is a weighted sum of pass/fail binary checks. Note the important caveat baked into the report itself: automated tools can catch only a subset of accessibility issues. A score of 100 does not mean the page is fully accessible to all users.

**Best Practices** — A catch-all for security and modern-web hygiene: HTTPS enforcement, no use of deprecated APIs, absence of browser console errors, correct image aspect ratios, and similar concerns. Each check is binary.

**SEO** — Whether the page is structured in ways that make it indexable by search engines. Things like a valid `<meta name="description">`, legible font sizes, crawlable links, and the presence of a viewport meta tag. Again, binary checks, 0–100.

### The three front-ends

**Chrome DevTools panel** — Accessed via the "Lighthouse" tab in Chrome DevTools (F12 or Cmd+Option+I on Mac). Runs entirely on your local machine, using whatever version of Chrome is installed. This matters: the Lighthouse version in DevTools is tied to Chrome's release cycle, so it may lag behind the CLI by a few weeks. The audit opens an incognito-like controlled session, loads the target URL, runs the full lifecycle, and renders the interactive HTML report inline. You can audit `localhost` URLs, staging servers, and anything your machine's network can reach.

**The `lighthouse` CLI** — Installed via npm: `npm install -g lighthouse`, or used without installation via `npx lighthouse <url>`. Runs on your local machine via a separately-launched Chrome instance. The CLI exposes every configuration option as a flag — throttling mode, form factor, output format, categories to run, custom Chrome flags. This is the front-end used for automation and CI pipelines, which are covered in rungs 8 and 9.

**PageSpeed Insights (PSI)** — Google's hosted web app at `pagespeed.web.dev`. You paste a URL and PSI runs Lighthouse on Google's server infrastructure, then overlays it with *CrUX* (Chrome User Experience Report) field data — real measurements from real Chrome users who have visited your page in the past 28 days. This means PSI shows two distinct things side by side: the lab result (from the Lighthouse run) and the field result (from CrUX). No other front-end provides the CrUX overlay. The tradeoff is that PSI can only audit publicly reachable URLs — no localhost, no staging behind authentication.

### The lifecycle of a Lighthouse run

When any front-end triggers an audit, the same lifecycle plays out:

1. Chrome launches (or a tab is controlled) in a clean state with throttling applied.
2. Lighthouse navigates to the URL and waits for the page to reach a "load complete" signal.
3. Artifacts are collected: network requests, CPU traces, DOM snapshots, accessibility trees, coverage data.
4. Auditors run against the collected artifacts — this is CPU work done after page load is finished.
5. Audit results are rolled up into category scores.
6. A report is generated in the requested output format.

Steps 1–3 are environment-sensitive: your machine's CPU speed, available RAM, actual network latency, and DNS resolution time all feed into the timing artifacts. Lighthouse applies simulated throttling (slowing the modeled network and CPU mathematically) to reduce — but not eliminate — this variance. PSI runs steps 1–3 on Google's standardized server hardware, which is why its numbers often differ from yours even when both use simulated throttling.

### The Insights and Diagnostics distinction (current report format)

As of recent Lighthouse updates, the Performance section of a report is organized into distinct sub-sections:

- **Metrics strip** — The six (or so) named metrics with their values and color-coded status (green/amber/red). These are the inputs to the weighted score.
- **Insights** — A newer addition. This section groups related problems around their user-visible symptom. Instead of separate audits for each contributing issue, an Insight like "CLS Culprits" surfaces layout shift sources together, showing the relationship between them. Think of Insights as the "what is hurting the user and why" section.
- **Diagnostics** — More traditional, isolated technical checks: cache TTL settings, image format recommendations, render-blocking resources, etc. Each diagnostic shows an estimated saving if fixed.
- **Passed audits** (collapsed by default) — The full list of checks that were green. Always worth opening once to confirm the things you believe are in place actually are.

Everything on screen is a view over one JSON object. The category score circles read `categories.<name>.score`; the metrics strip reads the `numericValue` on each metric's own audit entry:

```json
{
  "categories": {
    "performance": { "score": 0.73 },
    "accessibility": { "score": 0.96 }
  },
  "audits": {
    "largest-contentful-paint": { "numericValue": 2734, "score": 0.61 },
    "total-blocking-time": { "numericValue": 180, "score": 0.88 }
  }
}
```

Save a report with `--output json` (shown in Step 2 below) and you can grep this structure directly instead of reading it off the rendered page.

The non-Performance categories (Accessibility, Best Practices, SEO) follow a similar structure: failing checks at the top, passing checks collapsed at the bottom.

---

## The workflow (copy this)

Work through this in order. Use a real, public URL you care about — `https://web.dev` is a clean reference target if you need one.

**Step 1 — DevTools audit**

1. Open Chrome (not Firefox, not Safari — Lighthouse is Chrome-only across all three front-ends).
2. Navigate to your target URL in a normal tab. Let it fully load so you're certain it's reachable.
3. Open DevTools: F12 on Windows/Linux, Cmd+Option+I on Mac.
4. Find the "Lighthouse" tab. It may be hidden behind the `>>` overflow arrow in the tab bar.
5. Under "Mode", select "Navigation" (this is the default — it runs a fresh page load).
6. Under "Device", select "Mobile" for your first run. Mobile is Lighthouse's default form factor and what PSI uses; it applies more aggressive CPU and network throttling than the Desktop preset.
7. Leave all four categories checked.
8. Click "Analyze page load".
9. Wait. A full audit takes 30–90 seconds. The tab will navigate away and back; this is normal.
10. When the report renders, screenshot or note the four category scores, the six metric values, and the top three Diagnostics items by estimated savings.
11. Re-run in "Desktop" mode and note how the scores shift.

**Step 2 — CLI audit**

You need Node.js installed (v18 or later; check `node --version`). You do not need to install anything permanently.

```bash
npx lighthouse https://your-target-url.com --view
```

The `--view` flag tells Lighthouse to open the HTML report in a browser tab automatically when the run finishes. Run this once, then run it a second time immediately and compare the two Performance scores. You will likely see a small difference — this is normal variance from your local environment. (Rung 6 — "Throttling, Variance, and Reproducibility" — addresses this formally.)

If you want to save the report:

```bash
npx lighthouse https://your-target-url.com \
  --output html \
  --output-path ./audit-report.html \
  --view
```

By default, the CLI uses mobile form factor and simulated throttling, matching the DevTools defaults. You can switch to desktop:

```bash
npx lighthouse https://your-target-url.com \
  --preset desktop \
  --view
```

Note the Lighthouse version printed in the terminal when the run starts. Compare it to what DevTools reports (shown in the report footer). If they differ, that is one reason scores differ even when everything else is identical.

**Step 3 — PSI audit**

1. Go to `https://pagespeed.web.dev`.
2. Enter your target URL and click "Analyze".
3. Wait for the report.
4. Notice the layout: PSI shows a "Field Data" section at the top (if CrUX data is available for your URL — it requires sufficient real user traffic) and a "Lab Data" section below. The Lab Data section is the Lighthouse run. The Field Data section is CrUX.
5. Scroll past the field/lab divide and you'll see the same Insights, Diagnostics, and Passed Audits structure as the local report.
6. Note the Performance score from the Lab Data section specifically. This is the Lighthouse number. The field scores in the Field Data section are not Lighthouse scores — they are CrUX percentiles.
7. Toggle between "Mobile" and "Desktop" using the tab at the top of the report.

**Step 4 — Write your comparison paragraph**

Open a text file or your notes app. Write one paragraph (roughly 100–150 words) that answers:

- What were the three Performance scores (DevTools mobile, CLI, PSI mobile)?
- Were they the same? If not, by how much did they differ?
- Name at least two concrete reasons for any difference you observed.

Use only vocabulary you genuinely understand. "PSI scored lower because it runs on different hardware" is a valid, honest answer. "The algorithm was different" is not — the algorithm is the same; the inputs are different.

---

## Produce the artifact

After completing the workflow above, your artifact is the written comparison paragraph. Here is a skeleton to fill in:

---

**My three-front-end audit of `[your URL]` — [today's date]**

Running Lighthouse against `[URL]` today produced three different Performance scores: DevTools mobile returned `[N]`, the CLI returned approximately `[N]` (averaged across two runs, which varied by `[±N]` points), and PageSpeed Insights returned `[N]`. The gap between DevTools/CLI and PSI is likely explained by `[reason 1 — e.g., PSI runs on Google's standardized server hardware rather than my laptop, which has [describe relevant condition — e.g., other tabs and processes running]]` and `[reason 2 — e.g., the Chrome version in DevTools is X.X.X while PSI was running Lighthouse 12.X, a slightly different engine version]`. The mobile and desktop scores differed by roughly `[N]` points because `[explain — e.g., the mobile preset applies 4x CPU slowdown and slow-4G throttling, exposing render-blocking scripts that the desktop preset penalizes less heavily]`. The top diagnostics item across all three runs was `[item]`, suggesting `[one-sentence interpretation]`.

---

Fill every bracketed field with your actual observed values. If a field is unknown (e.g., your machine had no other processes running), say so. The exercise is to practice grounding observations in mechanism, not to write a polished report.

---

## Pitfalls

**Running in a regular tab with extensions active**

Browser extensions can inject scripts, make network requests, or add DOM nodes that Lighthouse measures as your site's work. The DevTools Lighthouse panel opens a special controlled context that suppresses most extensions, but if you're ever getting anomalously bad scores, try running in an actual incognito window with extensions disabled, or use the CLI (which always launches a fresh, isolated Chrome instance).

The fix: Use the DevTools Lighthouse panel (not the "Generate report" button in the Performance panel, which does not apply the same controls), or use `npx lighthouse` from the terminal.

**Treating a single run as a real number**

A single Lighthouse Performance run on your local machine is a single data point from a noisy distribution. Your CPU's thermal state, background processes, DNS cache, and dozens of other variables shift the timing artifacts. A single run tells you "the page is probably in this range." It does not tell you "the page scores exactly 73."

The fix: Run at least three times and take the median. Rung 6 covers this formally; for now, just run twice and notice whether the scores match.

**Comparing mobile and desktop scores as if they measure the same thing**

Mobile applies much more aggressive throttling — a simulated slow 4G network and a 4x CPU slowdown multiplier. Desktop applies lighter throttling and uses a larger viewport. Comparing "my desktop score is 92 but my mobile score is 61" is not an apples-to-apples comparison. They are testing different conditions and different rendering paths.

The fix: Always specify the form factor when reporting a score. "Our mobile Lighthouse score is 61" is a meaningful statement. "Our Lighthouse score is 61" is ambiguous and invites confusion.

**Confusing PSI's field data with PSI's lab data**

The PSI report shows two distinct sections. The field data (CrUX) shows real user experience percentiles. The lab data shows the Lighthouse run. These numbers will often not match, sometimes by a wide margin, and that is expected — they are measuring different things. Beginners frequently take the field data Core Web Vitals scores and report them as "our Lighthouse score," or vice versa.

The fix: When citing PSI, always specify which section you are citing. "PSI lab data shows Performance 68; PSI field data shows LCP at 3.2 seconds for the 75th percentile." Rung 5 — "Lab vs Field — The CrUX Divergence" — covers this distinction in depth.

**Auditing the wrong page**

Lighthouse audits a single URL. If your site has different performance characteristics on different page types (landing page vs. product detail page vs. checkout), auditing only the homepage gives you a partial picture.

The fix: Choose the URL that represents the most important user journey, or the one you are actively optimizing. Be explicit in your notes about which URL you audited.

**Confusing the PWA category with the other four**

You may find older tutorials, blog posts, or even some third-party tools still referencing a PWA score. In Lighthouse 12 (May 2024), the PWA category was retired. If you see a five-category score sheet anywhere, it is either from a pre-v12 tool or from a third-party tool that has not updated its reporting.

The fix: Expect four categories. If tooling shows five, check the Lighthouse version in the report footer.

---

## Terms used

**Lighthouse** — Google's open-source web auditing engine. Takes a URL, loads it in a controlled Chrome session, and produces scored reports across four categories.

**Front-end (Lighthouse context)** — One of the interfaces through which you trigger a Lighthouse run: Chrome DevTools, the `lighthouse` CLI, or PageSpeed Insights. All three use the same underlying engine.

**Category score** — A 0–100 number summarizing one of the four audit categories (Performance, Accessibility, Best Practices, SEO). The score for Performance is computed from a weighted sum of metric sub-scores on a log-normal curve; the others are weighted sums of binary pass/fail checks.

**Metrics strip** — The section near the top of a Lighthouse Performance report showing the individual named metrics (like LCP, TBT, CLS, Speed Index) with their raw measured values and color-coded status.

**Insights** — A newer section in Lighthouse reports that groups related performance problems by their user-visible symptom, showing the connection between multiple contributing audits.

**Diagnostics** — The section of a Lighthouse report listing individual technical checks that failed or have room for improvement, each with an estimated savings if addressed.

**Passed audits** — The collapsed list of checks that your page passed. These are worth reviewing to confirm expected behaviors are in place.

**Form factor** — The device simulation mode used for a run: Mobile or Desktop. These differ in viewport size, CPU throttle multiplier, and network throttle parameters.

**Simulated throttling** — Lighthouse's default throttling mode. Rather than literally slowing the network connection, it collects data at full speed and then mathematically models what the timing would have been on a slower connection and CPU. This makes runs faster and reduces hardware-to-hardware variance, but it is a model — not a measurement of real-device behavior.

**PageSpeed Insights (PSI)** — Google's hosted Lighthouse front-end at `pagespeed.web.dev`. Runs Lighthouse on Google's server infrastructure and adds CrUX field data. Only audits publicly reachable URLs.

**CrUX** — Chrome User Experience Report. A dataset of real performance measurements from opted-in Chrome users, aggregated by URL and origin. PSI uses CrUX to show field data alongside lab data. CrUX data requires sufficient real traffic to appear; low-traffic URLs may show no field data.

**Lab data** — Performance measurements made in a controlled, instrumented test environment (like a Lighthouse run). Reproducible and diagnosable, but reflects a synthetic scenario, not real users.

**Field data** — Performance measurements from real users in real conditions, aggregated at scale. In PSI's context, this is CrUX data.

---

## Going deeper

The most immediate next thing to study is what the Performance score number actually means — why moving from 50 to 60 might require wildly different effort than moving from 85 to 90, and why a five-point drop can represent a minor regression while a five-point gain sometimes represents nothing at all.

That is Rung 2: **"Scores as Distributions, Not Grades"** — which demystifies the number by showing you the log-normal curve underneath it, so you stop treating the score as a grade and start treating it as a position on a calibrated distribution.
