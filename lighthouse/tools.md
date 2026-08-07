# Lighthouse — Web Quality Auditing: Tools

> The staff engineer's instrument panel — every Lighthouse-adjacent tool, what question it actually answers, and the one you reach for when the page is already on fire.

Lighthouse is not a single tool; it is a family of surfaces that all wrap the same audit engine but expose it under wildly different conditions — different throttling, different data sources, different blast radius. The junior mistake is treating "run Lighthouse" as one action. The staff move is knowing that the DevTools panel, the CLI, PageSpeed Insights, and LHCI can all report on the same URL and legitimately disagree, because each answers a *different* question. This doc is the map of which instrument answers which question, and how to have them configured before the incident that needs them.

If the vocabulary here is unfamiliar — lab vs field, TBT, CrUX, simulated throttling — read [./concepts.md](./concepts.md) first. This page assumes it.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **DevTools Lighthouse panel** | "What does this page score right now, on my machine, and what are the top findings?" | First look, local dev, ad-hoc "is this better than before?" |
| **DevTools Performance panel (trace)** | "*Where* in the actual timeline did the slow thing happen, on which resource or task?" | Confirming an Insight before you spend engineering time on it |
| **Lighthouse CLI (`npx lighthouse`)** | "What is the reproducible, scriptable score — as JSON I can diff and store?" | Automation, median-of-N runs, saving reports as artifacts |
| **PageSpeed Insights (PSI)** | "How does the lab score compare to what real users actually experience?" | Any time lab and field might diverge — the only surface showing both |
| **CrUX (dashboard / BigQuery / PSI)** | "What are real Chrome users at the 75th percentile getting, over 28 days?" | Field truth; deciding whether a lab win mattered to humans |
| **Lighthouse CI (`@lhci/cli`)** | "Did this PR regress quality below our gate?" | CI pipelines, trend history, PR status checks |
| **Scoring Calculator** | "If I improved metric X to Y, how many points would I gain?" | Prioritizing which single fix buys the most score |
| **Unlighthouse / LHCI url arrays** | "How does quality look across *all* our route types, not one URL?" | Site-wide audits, catching a bad shared component |
| **web-vitals.js + RUM** | "What is field CWV for *my* traffic, right now, per-interaction?" | Continuous field monitoring; catching INP the lab can't see |

---

## Core tools, deeply

### DevTools Lighthouse panel

**What it is:** The audit engine embedded in Chrome DevTools (F12 → Lighthouse tab). One click produces the four category scores, the six-metric performance strip, and the grouped Insights.

**How a staff engineer actually uses it:** Not for the score. The score from a DevTools run is the *least* trustworthy number Lighthouse produces, because it inherits everything wrong with your local machine — background tabs, extensions eating CPU, your fast dev laptop that no real user owns. A staff engineer uses the panel as a *fast qualitative diff*: run it before a change, run it after, and read whether the same Insights appear, disappear, or change rank. You are looking at the *shape* of the findings, not the digits. Always run it in an **incognito window with extensions disabled**, because ad blockers and password managers inject into the page and silently move your numbers.

**One power move:** Use the panel to generate the report, then click into the DevTools **Performance panel** on the same load — the Lighthouse trace and a manual trace are the same underlying data, so you can go from "Lighthouse says LCP is slow" to "here is the exact network request and the exact main-thread task that caused it" without leaving the browser.

**Blind spot:** It cannot tell you anything about *real users*. It is a single synthetic run on one machine with a cold cache and no interaction. A green DevTools score is fully compatible with failing Core Web Vitals in the field — see [./lessons/L05-lab-versus-field-the-crux-divergence.md](./lessons/L05-lab-versus-field-the-crux-divergence.md). It also can't give you a stable number: run it three times and watch it wobble.

### Lighthouse CLI (`npx lighthouse`)

**What it is:** The same engine as a command-line program. `npx lighthouse <url> --view` runs an audit and opens the HTML report; no global install needed.

**How a staff engineer actually uses it:** As the *reproducible* Lighthouse. The CLI is where you control the variables the DevTools panel hides — you pin the throttling method, choose the form factor, restrict to the categories you care about, and emit machine-readable JSON you can store and diff across time. The staff habit is to never trust a single CLI run either: you run the same URL several times and take the median, because run-to-run variance is real and a single number is noise (this is exactly what [./lessons/L06-throttling-variance-and-reproducibility.md](./lessons/L06-throttling-variance-and-reproducibility.md) drills). Output JSON with `--output=json` and archive it; the JSON is the ground truth that the pretty HTML is rendered from.

**One power move:** When you suspect the default *simulated* throttling model (Lantern) is misleading you, re-run with `--throttling-method=devtools` to apply real request-level throttling instead of a projection. When the two methods disagree sharply, that gap is itself the finding — it usually means something in the page defeats the simulation's assumptions (long-tail third-party requests, non-deterministic JS). Describe the flag's job in your own runbook rather than memorizing every option; check `npx lighthouse --help` for the exact spelling, since flags shift between majors.

**Blind spot:** Like the DevTools panel, it is lab-only — no field data, ever. It also cannot audit anything it can't reach: pages behind auth need explicit header or cookie injection, and single-run CLI numbers are just as noisy as the panel's. The CLI gives you *control and reproducibility*, not *realism*.

### PageSpeed Insights (PSI)

**What it is:** Google's hosted wrapper at pagespeed.web.dev. You paste a URL; Google runs a fresh lab audit on its own infrastructure *and* pulls the page's CrUX field data, showing both on one screen.

**How a staff engineer actually uses it:** As the **lab-vs-field reconciliation surface** — the single most important diagnostic in the whole toolbox, because it is the only place both datasets sit side by side. When someone says "our Lighthouse score is 95 but users complain the site is slow," PSI is where you prove or disprove it in thirty seconds: the lab column shows the synthetic score, the field column (labeled as CrUX) shows what real users at p75 actually got over the trailing 28 days. The gap between those two columns *is the investigation*.

**One power move:** PSI exposes CrUX at two granularities — **URL-level** (this exact page) and **origin-level** (the whole domain averaged). When URL-level data is missing (the page lacks enough Chrome traffic to clear CrUX's eligibility threshold), PSI falls back to origin-level. Reading *which* one you're looking at prevents the classic error of attributing the whole domain's field numbers to the one page you're staring at.

**Blind spot:** Its lab run happens on Google's hardware under Google's network, so its lab score will not match your DevTools or CI numbers — don't chase that difference, it's expected. And its field data is CrUX: aggregated, 28-day-lagged, p75-only, Chrome-only. It cannot tell you what happened *this morning*, cannot segment by your user cohorts, and shows nothing for low-traffic pages. For fresh, segmented field truth you need your own RUM.

### CrUX (Chrome UX Report)

**What it is:** Google's public dataset of real-user metrics from opted-in Chrome users, aggregated into a rolling 28-day window at the 75th percentile. Reachable through PSI, the CrUX Looker Studio dashboard, and the CrUX BigQuery tables.

**How a staff engineer actually uses it:** As the **definition of "did it matter."** Lab scores are a proxy; CrUX is the outcome. A staff engineer wires CrUX into the quality loop so that every lab fix has a field consequence you can point to weeks later. For trend analysis you go past PSI's single-snapshot view into the BigQuery dataset, where you can chart your origin's p75 LCP/INP/CLS month over month and correlate movements with your release timeline.

**One power move:** Query the CrUX BigQuery history tables to build a month-over-month p75 trend for your origin, then overlay your deploy dates. This turns "we think the November optimization helped" into "p75 LCP dropped from 3.1s to 2.4s in the two CrUX windows following the Nov 12 deploy" — the difference between an opinion and evidence in a leadership review.

**Blind spot:** CrUX is lagged (up to ~28 days of smoothing), coarse (p75 only, no arbitrary percentiles), Chrome-desktop-and-Android only (no Safari, no iOS WebViews), and absent entirely for low-traffic pages. It cannot attribute a regression to a specific user action, and it will never be your real-time alarm. It answers "how are real users doing overall," not "what broke at 2pm."

### Lighthouse CI (`@lhci/cli`)

**What it is:** The automation harness. `lhci autorun` runs the three-phase lifecycle — **collect** (audit N times), **assert** (check against thresholds), **upload** (store reports) — driven by a `lighthouserc.js`/`lighthouserc.json` config.

**How a staff engineer actually uses it:** As the *gate*, but rolled out in the right order. The staff sequence is: first make LHCI run and *report* on every PR without failing anything, collect several weeks of baseline data to learn your real median and spread, and *only then* tighten `assert` thresholds into build-failing gates derived from that measured baseline. Setting `numberOfRuns` to 3–5 lets LHCI take the median automatically, which is the single most important knob for taming CI variance on shared runners. This whole progression is [./lessons/L08-scripting-lighthouse-ci-with-lhci.md](./lessons/L08-scripting-lighthouse-ci-with-lhci.md) and the gating half is [./lessons/L09-budgets-and-assertions-as-gates.md](./lessons/L09-budgets-and-assertions-as-gates.md).

**One power move:** Point `collect` at a static build directory instead of a deployed URL — LHCI spins up its own local server — so your quality gate runs against the exact artifact the PR produced, with zero dependency on a staging environment being up. This removes an entire class of flaky "staging was slow today" failures.

**Blind spot:** LHCI runs Lighthouse, so it inherits every lab limitation — it will never catch a field-only INP regression, because TBT is only a proxy for INP and CI never interacts with the page. It also amplifies variance: shared CI runners have noisy neighbors, so a gate set too tight fails on infrastructure jitter, not code. LHCI tells you "the lab number moved," never "users were harmed."

### The Scoring Calculator

**What it is:** A hosted what-if tool. You enter hypothetical metric values (or load a real report's values) and it shows the resulting performance score in real time, using the current log-normal curves and metric weights.

**How a staff engineer actually uses it:** As the **prioritization instrument.** Before touching code, you load the current metric values and ask: which *single* metric, moved to "good," buys the most points? Because the score is a weighted sum through non-linear curves, the answer is rarely obvious — a metric that's already near-good returns almost nothing, while the same effort on a metric sitting in the steep part of its curve can jump the score double digits. The mental model from [./lessons/L03-the-performance-weighting-model.md](./lessons/L03-the-performance-weighting-model.md) — rank by `(1 − sub_score) × weight` — is exactly what the calculator lets you verify visually.

**One power move:** Use it to *kill* low-value work. When a PM demands "get LCP from 2.4s to 2.0s," plug it in and show that the already-good LCP is on the flat part of its curve so the change buys ~0 points, then show that fixing the red TBT metric buys 15. You've redirected the whole sprint with one screenshot.

**Blind spot:** It models the *score*, not reality. Its "if you improve X" is arithmetic on the curve, not a prediction that you *can* improve X or that doing so is cheap. And it says nothing about field data — a score you engineered up in the calculator can still fail CWV if the lab metric was never the real-user problem.

### Unlighthouse and multi-route auditing

**What it is:** Tooling (Unlighthouse, or LHCI configured with an array of URLs) that crawls or enumerates many pages and audits each, so you see quality across route *types* rather than one cherry-picked URL.

**How a staff engineer actually uses it:** To defeat the single-URL lie. Auditing only the homepage is how teams ship a beautiful homepage and a catastrophic checkout. A staff engineer audits one representative URL *per route archetype* — home, category, product, search, checkout — because their performance profiles differ enough that one budget can't cover them. When a shared component (a bloated header, a new analytics tag) regresses, a multi-route sweep shows it hitting *every* page at once, which instantly localizes it to shared code.

**One power move:** Run a full-site sweep and sort by score ascending — the worst routes bubble up, and a *cluster* of similar routes all failing the same way points straight at the shared layout or component they have in common, not at any one page.

**Blind spot:** Still lab. Auditing 500 URLs synthetically tells you nothing about which of those 500 real users actually visit — you can burn a sprint fixing a route nobody loads. Cross-reference with CrUX/RUM traffic before acting, so effort flows to routes with real reach.

### web-vitals.js + RUM

**What it is:** Google's `web-vitals` JavaScript library, which measures the Core Web Vitals (including INP) in real users' browsers and reports them to an analytics pipeline you own.

**How a staff engineer actually uses it:** As the **field instrument Lighthouse can't be.** Lighthouse never interacts with the page, so it can only *proxy* INP via TBT. Real INP requires real clicks — so you instrument production with web-vitals.js and stream the values to your analytics store. This is what gives you fresh (not 28-day-lagged), segmentable (by device, geo, cohort, release) field data, and it's the only way to catch an interaction-latency regression that the lab is structurally blind to.

**One power move:** Tag every web-vitals beacon with your current release/build ID. Now a field regression is attributable to a specific deploy in your own dashboards, days before it would surface in CrUX — you close the lab→field loop from *both* ends.

**Blind spot:** It only measures browsers that load and run your JS, so it misses hard-bounce and JS-error sessions, and it needs an analytics backend and enough traffic for the numbers to be stable. It's continuous monitoring, not a pre-merge gate — it tells you what already shipped is doing, never what a PR *would* do.

---

## Choosing under pressure

**"The page feels slow and I need to know why, now."** Start in the **DevTools Lighthouse panel** (incognito, extensions off) for the top Insights, then immediately jump to the **Performance panel trace** to confirm the specific resource or task. Two tools, five minutes, root cause in hand. Do not start in CI — it's too slow and too far from the actual load.

**"Lab is green but users complain."** Go straight to **PSI**. It's the only surface with lab and field side by side. If field is bad and lab is good, you have an INP problem the lab can't see, or a device/network/cache reality the synthetic run doesn't model — pivot to **RUM** to segment it.

**"A PR might have regressed performance."** **LHCI** against the PR's static build, median of 3–5 runs, compared to your baseline. If it's red, pull the uploaded report artifact and read the Insight that moved — don't re-argue the threshold in the PR, argue the finding.

**"I have budget for exactly one fix — which one?"** **Scoring Calculator** to find the highest-leverage metric by score, cross-checked against **CrUX/RUM** to confirm that metric is a *real-user* problem on a *high-traffic* route. Score leverage × user reach, not gut feel.

---

## Setup that pays rent

The incident is not the time to add instrumentation. Configure these *before* you need them, so that when quality goes sideways you're reading dials instead of installing them.

- **RUM with web-vitals.js in production, tagged by release ID — set this up first.** Field data is the one thing you cannot retroactively collect; if it wasn't recording when the regression shipped, that window is gone forever. This is the highest-value pre-wiring in the entire domain.

- **LHCI in report-only mode on every PR from day one.** Even before you gate on anything, you want the baseline history accumulating. When you're finally ready to set thresholds (L09), you'll have weeks of real median-and-spread data to derive them from instead of guessing a round number.

- **A pinned Lighthouse/Chrome version in CI.** Scoring weights, metric definitions, and audit groupings change between majors — the PWA category was removed, findings were reorganized into Insights, weights have shifted. An unpinned version means your "regression" might just be a Lighthouse upgrade moving the goalposts. Pin it, and treat version bumps as deliberate, reviewed changes with a re-baseline.

- **Archived JSON reports, not just scores.** Store the full `--output=json` (or LHCI's uploaded reports) as artifacts. When you need to answer "what exactly changed between the March run and now," the numeric-only history is useless — you need the per-audit detail to see *which* resource got heavier.

- **A documented run recipe.** Write down the exact conditions — form factor, throttling method, number of runs, cache state, incognito — that your team treats as canonical. Half of all "Lighthouse is inconsistent" complaints are two people running under silently different conditions and comparing the results.

- **CrUX BigQuery access provisioned.** The trend query that turns "we think it helped" into a p75 chart takes an account and a saved query. Set it up calm, so that in a review you can pull the trend in a minute instead of requesting access under pressure.

---

## See also

- [./concepts.md](./concepts.md) — the ten-rung ladder these tools serve
- [./debug.md](./debug.md) — the debugging playbook that puts these instruments to work
- [../web-performance/_index.md](../web-performance/_index.md) — the broader performance discipline Lighthouse measures
- [../browser-rendering-pipeline/_index.md](../browser-rendering-pipeline/_index.md) — what actually happens during the load Lighthouse scores
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md) — where LHCI gates live
