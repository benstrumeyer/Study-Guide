Lighthouse. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/high-level-lesson.md)
5. [Running Your First Audit](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L01-running-your-first-audit.md)
6. [Scores As Distributions Not Grades](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L02-scores-as-distributions-not-grades.md)
7. [The Performance Weighting Model](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L03-the-performance-weighting-model.md)
8. [Core Web Vitals And The Metric Set](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L04-core-web-vitals-and-the-metric-set.md)
9. [Lab Versus Field The Crux Divergence](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L05-lab-versus-field-the-crux-divergence.md)
10. [Throttling Variance And Reproducibility](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L06-throttling-variance-and-reproducibility.md)
11. [Reading Insights And Diagnostics](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L07-reading-insights-and-diagnostics.md)
12. [Scripting Lighthouse Ci With Lhci](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L08-scripting-lighthouse-ci-with-lhci.md)
13. [Budgets And Assertions As Gates](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L09-budgets-and-assertions-as-gates.md)
14. [A Quality Program That Ships](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/lessons/L10-a-quality-program-that-ships.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/lighthouse/dictionary.md)


Part 1. Index.

Lighthouse, Web Quality Auditing.
From "I ran an audit" to "I drive real quality improvements and gate CI on them."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: running your first audit
L02: scores as distributions not grades
L03: the performance weighting model
L04: core web vitals and the metric set
L05: lab versus field the crux divergence
L06: throttling variance and reproducibility
L07: reading insights and diagnostics
L08: scripting lighthouse ci with lhci
L09: budgets and assertions as gates
L10: a quality program that ships


Part 2. Rubric.

Lighthouse, Web Quality Auditing: Self Assessment Rubric (1, 10).

Lighthouse is one of those tools where you can get a green score in an hour and spend the next year learning why it is not the whole story. The numbers are seductive, a single 0, 100 grade per category feels decisive, but the tool is a lab simulation of a single synthetic user on a single machine. Real users are noisier, more diverse, and more interesting than any simulated run. Use this rubric as an honest mirror. Mark the highest rung where every sentence feels like second nature, not just recognizable.


Part 3. Concepts.

Lighthouse, Web Quality Auditing: CONCEPTS Ladder.

Lighthouse is Google's open source automated tool for measuring and improving the quality of web pages. It produces audits across Performance, Accessibility, Best Practices, and SEO, and the results feed directly into how engineers prioritize work, how CI pipelines gate deploys, and how product teams track real user outcomes. This ladder takes you from "I've never opened the panel" to "I can design and defend a quality program for an engineering org." Each rung names its concept cluster, explains the core ideas in 2, 4 sentences, and ends with a hands on handle that makes the concept stick.

Rung 1, Beginner Running Your First Audit.

Cluster: What Lighthouse is and is not; the four current categories; three ways to run it; anatomy of a report; form factor choice.

Lighthouse audits a single URL and scores it across four categories: Performance, Accessibility, Best Practices, and SEO. The PWA category was retired in v12 (released April 22, 2024) after Chrome updated its installability criteria, so any documentation or tutorial that still shows five tabs is out of date. You can run an audit three ways: the Chrome DevTools Lighthouse panel (F12 becomes Lighthouse tab), the CLI via (no global install needed), and PageSpeed Insights (PSI) at pagespeed.web.dev, which is Google's hosted wrapper. Each run produces a report whose anatomy is: category score circles at the top, a metrics strip showing the six performance sub values, an Insights/Diagnostics section with grouped findings, and a Passed Audits accordion at the bottom, and every run lets you choose mobile (the default, with CPU and network throttling applied) or desktop (lighter throttling, wider viewport).

Handle: Audit one real public page all three ways, DevTools, and PSI, then write a paragraph explaining why the same URL produced three slightly different scores (hint: throttling presets, Chrome version, and whether the page is behind auth all play a role).

Rung 2, Beginner Scores as Distributions, Not Grades.

Cluster: 0, 100 scoring and color bands; log normal curve calibration; weighted sum aggregation; why two high scores can be equivalent; metric vs diagnostic.

Each category score is 0, 100, color coded red (0, 49), orange (50, 89), and green (90, 100), but these are not letter grades. For the Performance category specifically, each metric's raw millisecond value is mapped through a log normal curve calibrated against real site data from the HTTP Archive: the curve is tuned so that the 25th percentile HTTPArchive value maps to a sub score of 50, and the 8th percentile value maps to roughly 90. That means the relationship between raw time and sub score is roughly linear in the middle of the range but flattens sharply near the top, shaving 200 ms from an already fast LCP barely moves the needle, while the same 200 ms saved on a slow site can jump a score by many points. Audits in the report that show a numeric value and contribute to the score are called metric audits; findings that surface useful information but do not affect the score are called diagnostics (or, in v12+, grouped under Insights).

Handle: Open a real Lighthouse JSON report, find the raw millisecond value for one metric (e.g. LCP), look up its log normal curve parameters from the scoring calculator, hand trace the conversion to a 0, 1 sub score, then write one paragraph explaining why a 200 ms improvement at that value produced less score movement than you expected.

Rung 3, Novice The Performance Weighting Model.

Cluster: Five metrics and their weights; why TBT and LCP dominate; the scoring calculator as a what if tool; identifying the drag metric; weight no sub score optimization.

As of Lighthouse v12 (the current major line as of mid 2025), the five Performance metrics and their weights are: Total Blocking Time (TBT) 30%, Largest Contentful Paint (LCP) 25%, Cumulative Layout Shift (CLS) 25%, First Contentful Paint (FCP) 10%, Speed Index (SI) 10%, confirm exact figures against the current scoring docs before acting on them, as weights have shifted between major versions and may shift again. TBT and LCP together account for 55% of the score, making them the dominant levers; a poor sub score on either costs more than a perfect sub score on FCP or SI can recover. The Lighthouse Scoring Calculator lets you plug in hypothetical metric values and watch the overall score move in real time, which is the fastest way to find which single metric improvement is worth the most points on a given page. The general optimization principle: rank metrics by; whichever product is largest is the metric where improvement buys the most score.

Handle: Load a target site's Lighthouse report into the scoring calculator, then write a ranked list of which two metrics, if improved to "good", would buy the most score points, with the arithmetic shown.

Rung 4, Novice Core Web Vitals and the Full Metric Set.

Cluster: What each metric measures and its root causes; lab only vs field eligible; CWV thresholds; TBT as a lab proxy for INP; CWV as a subset of Lighthouse.

Lighthouse reports six performance metrics, three of which overlap with Google's Core Web Vitals (CWV) program. LCP (Largest Contentful Paint) measures when the largest image or text block in the viewport finishes rendering, caused most often by slow server response, render blocking resources, or unoptimized images. CLS (Cumulative Layout Shift) measures unexpected visual movement during load, caused by images without explicit dimensions, late injected content, or web fonts swapping. INP (Interaction to Next Paint, which replaced FID in March 2024) measures the latency of the worst discrete interaction on the page, caused by long JavaScript tasks on the main thread. In Lighthouse, INP does not appear directly; instead, TBT (Total Blocking Time) serves as its lab proxy, measuring the total time the main thread was blocked beyond 50 ms between FCP and TTI. FCP (First Contentful Paint) and Speed Index round out the lab set but are not part of CWV. The published CWV thresholds (verify against web.dev/vitals before use): LCP good ≤ 2.5 s / poor 4.0 s; INP good ≤ 200 ms / poor 500 ms; CLS good ≤ 0.1 / poor 0.25. These thresholds apply to the 75th percentile of real user field data, not lab results.

Handle: Produce a one page reference table mapping each of the six Lighthouse metrics to: (a) what it measures, (b) its current good/poor thresholds (from current docs, note that lab only metrics like TBT and Speed Index do not have CWV thresholds), (c) the top two root causes, and (d) whether it appears in lab data, field data, or both.

Rung 5, Intermediate Lab vs Field, The CrUX Divergence.

Cluster: Lab vs field data definitions; why a green lab score can coexist with failing CWV; what the lab can't see; where each surfaces; origin vs URL level CrUX.

A lab run is a single synthetic request from a controlled environment, one device emulation, one network throttle, a cold cache, no user interaction. Field data comes from real Chrome users, aggregated by the Chrome UX Report (CrUX) into a rolling 28 day window at the 75th percentile. A page can score green in Lighthouse and still fail CWV in CrUX because the lab cannot observe device diversity (mid tier Android phones common in real populations are slower than emulation implies), variable network conditions, warm cache return visits, or interaction patterns that trigger INP. PSI shows both lab and field data side by side on the same page, the CLI and DevTools panel are lab only. CrUX data is available at two granularities: origin level (aggregated across all pages on a domain, more likely to have sufficient data) and URL level (per page, only available when a URL has enough Chrome traffic to clear the statistical eligibility threshold, the exact minimum is not publicly documented; check the CrUX methodology docs for current guidance).

Handle: Pick a moderately trafficked site, pull its CrUX field CWV via PSI or the CrUX dashboard, run a fresh lab audit, then write a diagnosis of the single biggest lab vs field gap and its most likely cause (e.g. a real user INP problem invisible to TBT because it requires actual interaction).

Rung 6, Intermediate Throttling, Variance, and Reproducibility.

Cluster: Simulated vs applied (DevTools) vs no throttling; CPU and network multipliers; sources of run to run variance; median of N runs; warm vs cold cache; CI amplification.

Lighthouse's default throttling mode is simulated: it performs an unthrottled collection pass, then uses a network simulation model (called Lantern) and a CPU slowdown multiplier to project what the metrics would have been on a slower device, currently a 4 no CPU slowdown and a slow 4G network profile for the mobile preset. This is fast and produces lower variance than applying throttling directly, but it is a model, not a measurement. Applied (DevTools) throttling actually slows the connection at request level during the run, which is more intuitive but introduces more variance because real network timing is noisier. Sources of run to run variance include server response jitter, third party script timing, JavaScript non determinism, and CPU contention on the host machine, all of which are amplified on shared CI runners. The standard mitigation is to run 3, 5 times and take the median; outliers from a single unlucky run are discarded automatically. Warm cache (page visited before) vs cold cache (storage cleared) also shifts metrics, particularly FCP and LCP, so consistency requires explicitly controlling this state.

Handle: Run the same URL 5 times under simulated throttling (the default), record each LCP, compute the median and the range, then run once under applied  and write up which method is more reproducible run to run and why simulated throttling is the default despite being a model.

Rung 7, Advanced Reading Insights and Diagnostics.

Cluster: The v12.7/v13 Insights migration; Insights vs Diagnostics sections; estimated savings as upper bound models; mapping an insight to a specific resource or element; using the trace to confirm.

In 2025, Lighthouse reorganized its findings from flat audit lists into grouped Insights: root cause clusters that consolidate previously separate audits into one actionable unit. Key Insights introduced or renamed include and (LCP root cause breakdown), (consolidates layout shifts, unsized images, and non composited animations), (INP root causes), (redirects + TTFB + compression), (format, sizing, efficiency), and. The new format became the default in Lighthouse 12.7 (June 2025); the old audit structure was removed in Lighthouse 13 (October 2025). The Diagnostics section remains and surfaces findings that don't map neatly to a single metric. Critically, estimated savings in Insights are upper bound model outputs, not guarantees, they assume best case conditions and should be treated as triage signal, not precise predictions. To validate an insight before investing engineering time, open the DevTools Performance panel, record a trace, and find the specific LCP element, layout shift source, or long task that Lighthouse flagged.

Handle: Take a failing report in Lighthouse 12.7+, identify the top Insight by estimated savings, trace it to the specific resource or element using the Performance panel trace, then write a before/after hypothesis stating: the root cause, the fix, the metric that should move, and the expected magnitude, with "estimated savings" treated as an upper bound, not a promise.

Rung 8, Advanced Scripting Lighthouse in CI with LHCI.

Cluster: The lifecycle; lighthouserc config; numberOfRuns and median aggregation; running against a build or server; GitHub Action integration; storage options; reports as artifacts without failing the build.

wraps Lighthouse into a three phase CI lifecycle: collect (run Lighthouse N times against a URL or static build), assert (check results against configured thresholds), and upload (push reports to temporary public storage or a self hosted LHCI server for historical trending). Configuration lives in lighthouserc.js or lighthouserc.json at the repo root; the key setting is numberOfRuns (typically 3, 5) which lets LHCI automatically take the median across runs, smoothing out CI variance. You can collect against a static build directory (LHCI spins up a local server) or a running server URL. The GitHub Action approach is straightforward, install, run, upload the directory as an artifact, and optionally post a PR status via the LHCI GitHub App. Temporary public storage  is zero config but reports expire quickly and are publicly accessible; a self hosted LHCI server is required for durable historical trend data. A practical early configuration posts reports and a status check but does not yet fail the build, you gather baseline data for several weeks before tightening thresholds to gates.

Handle: Wire into a real repo's CI so every PR runs at least 3 audits, uploads the report as an artifact, and posts a GitHub status check, then capture two consecutive PR runs to demonstrate the median is stable enough to trend on.

Rung 9, Expert Budgets and Assertions as Gates.

Cluster: budget.json (resource size/count) vs LHCI assertions (metric scores, numeric values); assertion presets; warn vs error levels; minScore / maxNumericValue / maxLength; realistic thresholds from baseline ± variance; per page assertions; failing CI defensibly.

Lighthouse supports two complementary budget mechanisms. Resource budgets (budget.json) set limits on the size (in KB) or count of network requests by resource type, they gate on what ships over the wire. LHCI assertions are more powerful: they let you assert on any audit result using minScore (0, 1 float), maxNumericValue (bytes, milliseconds, note units vary by audit; check current docs before assuming), or maxLength (for array type audits), at either warn (non blocking) or error (build failing) severity. Preset configurations like give you a starting baseline, and is the appropriate preset post v12 since the PWA category no longer exists. The most common mistake is setting arbitrary thresholds (e.g. score ≥ 90) without grounding them in your actual measured baseline and run variance, this produces either false failures or gates that never catch real regressions. The right approach: measure your current median and spread across N runs, set the error threshold at, so only genuine regressions trigger failure. Per page configurations are critical for sites with distinct route types (e.g. a homepage vs a product page vs a checkout flow) because their performance profiles differ enough to warrant separate budgets.

Handle: Define a budget.json plus an LHCI assertions config for one repo that would fail CI on a defensible regression, derive the threshold from an actual measured baseline, not a round number, then prove it by pushing a deliberately regressing commit (e.g. adding a large synchronous script) and watching CI go red.

Rung 10, Master A Quality Program That Ships.

Cluster: Closing the lab becomes field loop; prioritizing by impact no reach no effort; org wide budgets and regression policy; third party handling; multi route auditing at scale; communicating quality to non engineers; knowing Lighthouse's limits; version drift.

A mature quality program treats lab gates and field monitoring as two halves of a closed loop: lab budgets in CI catch regressions before they ship; CrUX monitoring (via PSI, the CrUX BigQuery dataset, or a RUM tool) confirms whether the fix produced a real user outcome. Prioritization should be driven by a formula, not gut feel, something like, so engineering time flows to fixes that actually move the 75th percentile CWV for real users, not just the lab number on a route few people visit. Third party scripts are a recurring challenge: they appear in diagnostics but your team doesn't own them, so your regression policy needs an explicit carve out (e.g. third party audits assert at warn, not error) and a periodic review cadence rather than a blanket exemption. At scale, you'll need to audit across all meaningful route types, homepage, category page, product page, checkout, not just one URL; tools like Unlighthouse or custom LHCI url arrays make this tractable. When communicating to non engineers, anchor on user outcomes ("75% of real visitors see the page's main content in under 2.5 seconds") not tool scores ("we got a 94"); scores are an internal diagnostic, not a business metric. Finally, know when Lighthouse is the wrong tool: for server side performance, availability, or API latency you need server side monitoring; for nuanced real user interaction patterns you need a RUM solution (e.g. web vitals.js + your analytics pipeline). And budget for periodic recalibration, Lighthouse scoring weights, metric definitions, and audit groupings shift between major versions, which can move scores without any change to your code.

Handle: Author a one page web quality program document for a team covering: (1) which LHCI assertions gate CI and how thresholds were derived, (2) which CrUX metrics define field success and at what p75 targets, (3) the fix prioritization formula, (4) the regression and third party exception policy, and (5) how lab gates and field monitoring are reconciled quarterly, written to be defensible to both an engineer reviewing a failing build and a PM asking why the score went down after a deploy.


Part 4. High Level Lesson.

Lighthouse, Web Quality Auditing: A Complete Mini Course.

Lighthouse is Google's open source tool for auditing the quality of a web page. Point it at a URL and it hands back four 0, 100 scores, Performance, Accessibility, Best Practices, SEO, plus a pile of diagnostic detail explaining why. Those numbers quietly run the show behind the scenes of modern web engineering: they gate CI pipelines, they feed Google's search ranking signals via Core Web Vitals, and they're the first thing a PM screenshots when a page "feels slow." This course takes you from never having opened the panel to being able to design and defend a full web quality program for an engineering org.

By the end you will be able to: run an audit three different ways and explain why the numbers differ; read a Performance score as a position on a statistical curve rather than a grade; identify which single metric improvement buys the most score for the least effort; name every metric Lighthouse reports and what user harm each one detects; distinguish lab data from real user field data and know which to trust for which question; produce a reproducible, low noise measurement instead of a single noisy run; verify a diagnostic finding against a real trace before spending engineering time on it; wire Lighthouse into CI so every pull request is audited automatically; set defensible pass/fail gates instead of arbitrary round numbers; and finally, run the whole thing as an organizational program that closes the loop between lab measurement and real user outcomes.

The ten levels build strictly on each other. Levels 1, 2 give you the vocabulary and the correct mental model for the score itself. Levels 3, 4 turn the metric list into a prioritization tool. Levels 5, 6 introduce the two axes of doubt, is this measurement even representative of real users, and is it even reproducible in the lab? Levels 7, 9 turn diagnosis into automated enforcement. Level 10 assembles everything into a program a real team can run.

How to use this lesson.

Read it top to bottom once, it's built to be read in order, each level assumes the last. Then use it as a reference: ask to go deeper on any single level, or ask me to quiz you against the "Prove it" tasks. Numbers and version details here are correct as of mid 2026 per the source material, but Lighthouse's weights and thresholds shift between major versions, treat cited numbers as "as of now, verify before betting a CI gate on them."

The 10 Level Map.

Level 1, Running Your First Audit.

Capability: You can explain what Lighthouse is and isn't, name its four categories, run it three different ways, and read the anatomy of a report.

Concepts in this level's cluster: what Lighthouse is and is not; the four current categories; three ways to run it; anatomy of a report; form factor choice (mobile vs desktop).

Teaching.

Lighthouse is an open source auditing engine maintained by Google's Chrome team, you never talk to the engine directly, you always go through a front end. There are three: the Chrome DevTools Lighthouse panel (F12 becomes Lighthouse tab, runs on your machine against whatever Chrome version you have installed), the CLI (, no permanent install needed, exposes every configuration flag, and is the front end used for automation), and PageSpeed Insights (PSI, at pagespeed.web.dev, Google's hosted wrapper that runs Lighthouse on Google's own servers and, uniquely, overlays real user field data from CrUX alongside the synthetic lab result). All three front ends run the same underlying engine, so they agree on the big picture, but they run on different hardware, potentially different Chrome/Lighthouse versions, and with different network paths, producing score differences of 5, 20 points on Performance alone, routinely, for the same URL on the same day. This is the first mental model to internalize: the measurement context, hardware, throttling, version, is part of the result, not noise to be dismissed.

As of Lighthouse v12 (released May 2024), there are exactly four scored categories: Performance (a weighted sum score built from timing metrics, the subject of Levels 2, 4), Accessibility (WCAG style automated checks, largely powered by axe core, alt text, ARIA roles, contrast, keyboard order; note the tool explicitly warns that a 100 catches only a subset of real accessibility issues), Best Practices (security/modern web hygiene: HTTPS, no deprecated APIs, no console errors), and SEO (crawlability, meta descriptions, legible mobile font sizes). A fifth category, PWA, existed before v12 and was retired, if you see five tabs, the tool is stale or pre v12.

Every run walks the same lifecycle regardless of front end: Chrome launches in a clean, throttled state becomes navigates and waits for "load complete" becomes collects artifacts (network requests, CPU traces, DOM snapshots) becomes runs auditors against those artifacts becomes rolls audits into category scores becomes renders a report. Steps 1, 3 are environment sensitive (your CPU speed, RAM, network jitter all leak into the timing artifacts); Lighthouse's simulated throttling (Level 6) reduces but never eliminates this.

Every report has the same anatomy: category score circles at top, a metrics strip (the timing metrics with color coded status), an Insights and Diagnostics section (grouped, actionable findings, see Level 7 for how this evolved in 2025), and a collapsed Passed Audits accordion worth opening once to confirm expected things actually pass. Every run also forces a form factor choice: Mobile (the default, narrow viewport, 4 no CPU slowdown, slow 4G network throttle) or Desktop (wider viewport, lighter throttling). These are not comparable numbers, "our score is 61" is ambiguous; "our mobile score is 61" is a measurement.

Prove it.

Audit one real public page all three ways, DevTools, and PSI, then write a paragraph explaining why the same URL produced three slightly different scores (hint: throttling presets, Chrome/Lighthouse version, and hardware all play a role).

Level 2, Scores as Distributions, Not Grades.

Capability: You understand that the 0, 100 score is a position on a calibrated real world distribution, not a percentage of "correctness," and you know why identical looking score gaps can mean wildly different things.

Concepts in this level's cluster: 0, 100 scoring and color bands; log normal curve calibration; weighted sum aggregation; why two high scores can be equivalent; metric vs. diagnostic audits.

Teaching.

Imagine a school that grades on a curve built from every student who has ever taken the exam nationally. A 90 doesn't mean "90% correct", it means you beat roughly 90% of the historical population. Lighthouse's Performance score works exactly like this. Each of the five (as of v12) Performance metrics is measured in its natural unit (mostly milliseconds), and that raw value is passed through a log normal scoring curve, a mathematical function whose two control points are calibrated against real crawl data from the HTTP Archive (hundreds of thousands of real sites). Roughly the 25th percentile of that real world data maps to a sub score of 50; roughly the 8th percentile maps to a sub score of 90. Because the underlying distribution is log normal, the curve is steep in the middle and flat at both extremes. Concretely: moving your LCP from a bad value to a middling one crosses the steep part of the curve and buys many points cheaply; shaving the same 200 ms off an already fast LCP happens on the flat top of the curve and buys almost nothing. This is why a 99 and a 92 are functionally near identical in practice, while a 55 and a 65 represent a real, felt difference, the curve does not scale linearly with effort, it scales with your position in the world population of sites.

Once every metric has a 0, 100 sub score, Lighthouse combines them via weighted sum aggregation: multiply each sub score by its fixed weight, sum the products, multiply by 100, round, that integer is the score you see. The result gets bucketed into color bands: red 0, 49 (poor), orange 50, 89 (needs improvement), green 90, 100 (good), purely cosmetic labels on top of the continuous scale, applied to both the overall score and individual sub scores.

The other essential distinction in this level is metric audits vs. diagnostics (also called opportunities, or in v12+, folded under "Insights", see Level 7). Metric audits are the handful of scored quantities that feed the weighted sum directly. Diagnostics/opportunities are informational findings ("Eliminate render blocking resources," estimated savings: 900 ms) that do not directly move the score. This trips up nearly everyone: fixing a diagnostic item that "estimates 900ms saved" and then seeing the score barely move is expected, not broken, the estimate is a model of a hypothetical fix, and the actual metric movement depends on whether that resource was truly on the critical path, whether other bottlenecks absorb the freed time, and how much of the savings lands on the flat vs. steep part of that metric's curve.

Prove it.

Open a real Lighthouse JSON report, find the raw millisecond value for one metric (e.g. LCP), look up its log normal curve parameters from the scoring calculator, hand trace the conversion to a 0, 1 sub score, then explain why a 200 ms improvement at that value produced less score movement than expected.

Level 3, The Performance Weighting Model.

Capability: You can rank Lighthouse's five Performance metrics by leverage and tell someone exactly which single fix buys the most score.

Concepts in this level's cluster: five metrics and their weights; why TBT and LCP dominate; the scoring calculator as a what if tool; identifying the drag metric; weight no sub score gap optimization.

Teaching.

Think of your Performance score like a course grade built from unequally weighted assignments: bombing the 30% weighted final and spending your remaining study time perfecting a 10% weighted quiz is a bad trade, even though the syllabus was public the whole time. Lighthouse's "syllabus," as of v12, is: Total Blocking Time (TBT) 30%, Largest Contentful Paint (LCP) 25%, Cumulative Layout Shift (CLS) 25%, First Contentful Paint (FCP) 10%, Speed Index (SI) 10%, always verify current weights at the official scoring docs, since these have shifted at major version boundaries before (TTI used to dominate pre v8) and may shift again. TBT and LCP alone account for 55% of the score; add CLS and you're at 80%. FCP and SI split the remaining 20% and, while never wrong to improve, are the "hood ornament on a car with a flat tire" if TBT is a disaster.

TBT dominates because it's the lab proxy for real world interactivity (see Level 4) and because JavaScript heavy pages commonly land in the steep part of its curve, where improvements pay disproportionately well. LCP is equally weighted but usually harder to move in large single increments (it depends on server response, network waterfalls, image weight). CLS improvements tend to be near binary, either the shifting element now reserves space, or it doesn't.

The practical tool here is the scoring calculator, which runs the exact same math Lighthouse itself uses. Enter your current raw metric values, then drag one slider at a time to see the composite move, this is a real time what if sandbox, not a toy. The prioritization heuristic taught here (informal, not an official Lighthouse term) is:

Higher priority = more room for improvement, weighted by how much that room matters. Worked example: TBT weight 30, sub score 22 becomes priority 30 no 78=2,340; LCP weight 25, sub score 48 becomes priority 25 no 52=1,300; CLS weight 25, sub score 71 becomes priority 25 no 29=725; FCP weight 10, sub score 55 becomes priority 450; SI weight 10, sub score 60 becomes priority 400. TBT wins clearly, LCP is second, that's where engineering time goes first. Then set a realistic target raw value (not "what score do I want", "what raw value is achievable," using the metric's published "good" threshold as an optimistic ceiling and roughly half the improvement distance as a conservative first target), plug it back into the calculator, and read off the projected score delta.

Common failure modes: treating sub score gaps as linearly interpolable from raw value gaps (they aren't, the curve is nonlinear, always use the calculator with actual raw values); using a stale calculator version against a newer Lighthouse report; chasing FCP/SI because they're "easy" while TBT sits at a 20; reading the metric's green/amber/red color (a user experience threshold) as if it were the same thing as its score contribution (a distribution position), a metric can be "green" in absolute terms while still dragging the composite because its sub score is only 70 at a 25% weight.

Prove it.

Load a target site's Lighthouse report into the scoring calculator, then write a ranked list of which two metrics, if improved to "good", would buy the most score points, with the arithmetic shown.

Level 4, Core Web Vitals and the Full Metric Set.

Capability: You can name what every Lighthouse metric measures, its root causes, its thresholds, and whether it's a lab metric, a field metric, or both, and you know Core Web Vitals is a curated three metric subset of the six Lighthouse reports.

Concepts in this level's cluster: what each metric measures and its root causes; lab only vs. field eligible; CWV thresholds; TBT as a lab proxy for INP; CWV as a subset of Lighthouse.

Teaching.

Think of a movie screening ruined three distinct ways: a black screen for thirty seconds (loading), a mid scene four second freeze (responsiveness), a title card that jumps two inches mid word (visual stability). A single score can't distinguish these; you need names for each harm before you can fix the right one. As of mid 2026, Core Web Vitals (CWV), the metric subset Google uses as a page experience/ranking signal, is exactly three metrics: LCP, CLS, INP. Lighthouse reports three more (FCP, Speed Index, TBT, plus the largely de emphasized TTI) that are genuinely useful diagnostically but are not ranking signals.

LCP (Largest Contentful Paint), time until the largest visible image/text block finishes rendering; answers "when did the main content arrive?" Both lab and field. Good ≤2,500 ms / poor 4,000 ms. Top causes: slow TTFB/unprimed CDN; render blocking resources or an unpreloaded LCP image (especially when the image URL only lives inside CSS, invisible to the browser's preload scanner).

CLS (Cumulative Layout Shift), sum of unexpected layout shift events (each = impact fraction no distance fraction) across the page's life, excluding shifts within 500ms of real user input. Unitless, not milliseconds. Both lab and field, though field CLS covers the whole session while lab only covers load, so field CLS often surfaces shifts (accordion clicks, late ad injection) the lab never sees. Good ≤0.1 / poor 0.25. Top causes: images/iframes missing explicit width/height (browser can't reserve space, collapses then reflows); late injected above the fold content (ads, cookie banners).

INP (Interaction to Next Paint), replaced FID as the responsiveness CWV in March 2024. Measures the latency of the worst interaction across an entire visit (not just the first, which was FID's flaw), from user action to next painted frame. Field only, you cannot synthetically replay a meaningful distribution of real user gestures, so Lighthouse can't measure it directly. Good ≤200 ms / poor 500 ms. Top causes: long main thread JS tasks in event handlers; forced synchronous layout (reading offsetHeight right after a DOM mutation, which forces a synchronous reflow before paint).

FCP (First Contentful Paint), time to first pixel of anything, not necessarily meaningful content, the earliest "something is happening" signal. Not a CWV. Good ≤1,800 ms. Causes: render blocking resources; slow TTFB.

Speed Index, how quickly the visible area fills in during load, derived from filmstrip/video frame analysis; rewards progressive rendering over "blank then snap complete." Lab only, not a CWV. Good ≤3,400 ms.

TBT (Total Blocking Time), sum of the blocking portions (time beyond 50 ms) of every long main thread task between FCP and TTI. Lab only; it is Lighthouse's proxy for INP because both reflect main thread congestion. Critical nuance: TBT and INP correlate but are not the same measurement, a page can hydrate fast (low TBT) yet have expensive post load re renders triggered by real clicks (bad INP), invisible to a lab run that never clicks anything. Never treat a green TBT as proof of a healthy INP; verify field INP separately.

TTI (Time to Interactive), time until visually complete AND 5 continuous seconds without a long task. Lab only, de emphasized since INP replaced FID, noisy (a single stray post load task can spike it dramatically), still contributes to the score but rarely the first thing to chase.

The organizing rule: CWV membership requires real user facing harm, reliable field measurability via CrUX, and enough developer tooling to diagnose it. Think of CWV as the health checkup metrics your doctor bills for, and the Lighthouse only metrics as the supplementary bloodwork explaining why a CWV result came back abnormal.

Prove it.

Produce a one page reference table mapping each of the six Lighthouse metrics to: what it measures, its current good/poor thresholds, its top two root causes, and whether it appears in lab data, field data, or both.

Level 5, Lab vs. Field: The CrUX Divergence.

Capability: You can explain why a green Lighthouse score can coexist with a failing real world Core Web Vitals assessment, and you know which data source answers which question.

Concepts in this level's cluster: lab vs. field data definitions; why a green lab score can coexist with failing CWV; what the lab can't see; where each surfaces; origin level vs. URL level CrUX.

Teaching.

Picture a chef perfecting a recipe alone in their own kitchen, controlled conditions, hand picked ingredients, the dish comes out perfect. Then it ships to a hundred households with broken ovens, substituted spices, exhausted midnight cooks. Lighthouse is the home kitchen. CrUX (Chrome UX Report) is the hundred households, Google's dataset of real, aggregated, opted in Chrome user measurements, over a rolling 28 day window, assessed at the 75th percentile. A page "passes" CWV only when at least 75% of real sessions hit the "good" threshold on all three CWV metrics simultaneously; failing even one fails the whole assessment.

A lab run, device emulation (not a real device), empty/cold cache (models worst case first visit, but many real users are warm returning visitors), zero real interaction (so INP literally cannot be measured, TBT is the best available proxy, imperfect as shown in Level 4), and a single data point from a single controlled context. It is reproducible and superb for diagnosis; it is not evidence of user experience.

The gap between lab and field has concrete structural causes, each pointing at a different kind of fix: device diversity (your emulated mid tier profile is faster than the low end phones a real population actually uses); network variance (one fixed simulated throttle vs. the full real spread of 4G/3G/wifi/corporate proxy); cache state (lab is always cold; real returning visitors have warm caches, field LCP can actually be better than lab LCP for well cached sites, or worse for CDN miss prone rarely visited pages); real interactions (INP requires clicks the lab never performs, a heavy click handler on a dropdown that only real users open is invisible to Lighthouse); personalization/A/B tests (the lab sees the unauthenticated default variant, not what logged in or bucketed users see); third party behavior (ad/analytics scripts sometimes detect bot like synthetic traffic and behave differently, occasionally making the lab run faster than reality); geography (one CI/lab location vs. a distributed real population, especially painful if CDN coverage is uneven).

Research on HTTP Archive data has found roughly half of pages with a perfect Lighthouse score fail the real world CWV assessment, this is not a hypothetical edge case, it is common. The correct posture: trust CrUX to answer "are real users hurting right now?" and trust the lab to answer "why, and what should I change?" Never claim "we fixed performance" from a lab score alone, confirm it moved the field number.

Data surfaces differently by tool: PSI shows CrUX field data and Lighthouse lab data side by side, the fastest way to spot a divergence. The CrUX API lets you query field data programmatically (rate limited, needs a Google Cloud key). CrUX Vis (cruxvis.withgoogle.com, successor to the retired CrUX Dashboard) shows weekly granularity trend visualization. Search Console aggregates CrUX across your whole property, grouped by pass/fail status. The CLI and LHCI are lab only, they never touch CrUX. Data also comes at two granularities: origin level (all pages on a domain, larger sample, more likely to exist, but can mask a catastrophic single page like checkout behind a fast homepage average) and URL level (a specific page, but only available if that specific URL clears an undisclosed Google traffic eligibility threshold, low traffic pages fall back to origin level, or show "no field data available" entirely, which does not mean the page is fast, it means Google can't tell you).

Also remember the 28 day lag: deploying a fix and checking CrUX the next day shows almost no movement, because roughly 1/28th of the rolling window reflects post fix visits. Wait 7, 14 days for a directional signal, 28 for full confirmation.

Prove it.

Pick a moderately trafficked site, pull its CrUX field CWV via PSI, run a fresh lab audit, then diagnose the single biggest lab vs field gap and its most likely cause.

Level 6, Throttling, Variance, and Reproducibility.

Capability: You know the three throttling modes and their tradeoffs, and you never trust a single Lighthouse run again.

Concepts in this level's cluster: simulated vs. applied (DevTools) vs. no throttling; CPU and network multipliers; sources of run to run variance; median of N runs; warm vs. cold cache; CI amplification.

Teaching.

Timing a single drive to the airport and reporting "38 minutes" to a friend catching a flight is misleading, that run happened to hit a green light. You'd drive it a few times, take the middle result, and be explicit about conditions ("38 minutes on a quiet Sunday" is a different claim than "44 minutes at Tuesday rush hour"). Lighthouse numbers work exactly this way, and the throttling mode is the "time of day and route" you must declare alongside any number you report.

Simulated throttling is the default everywhere (CLI, DevTools default, PSI). Chrome loads the page at full, unthrottled speed while recording a detailed trace; an internal model called Lantern then mathematically re times that trace as if network and CPU had been throttled to target parameters (roughly a 4 no CPU slowdown and a slow 4G network profile for mobile, exact figures shift between versions and PSI itself lowered its CPU multiplier around December 2024; always check current docs). Because the real load runs at full speed, this mode is fast ( 15, 20s) and highly deterministic, same trace through the same model produces the same answer. The tradeoff is modeling error: Lantern can't perfectly replicate real network pressure for every page pattern.

Applied (DevTools) throttling actually engages network delays and CPU slowdown during the real page load via the DevTools Protocol, the recorded numbers reflect a genuinely throttled experience, more realistic in character, but now every source of real world noise (OS scheduler jitter, GC pauses, DNS variance, TCP slow start randomness) leaks directly into the timing. More realistic, less reproducible.

No throttling  inherits whatever throttling state an external caller already set, niche tooling use, avoid for everyday auditing since the numbers are meaningless without knowing the exact network state.

Treat the CPU multiplier and network target as axes on a graph, not a dial: changing from 4 no to 1 no measures a completely different device class. "Our score is 80" is incomplete; "our score is 80 under simulated throttling at 4 no CPU" is a measurement.

Even under the most deterministic mode, run to run variance persists from: server side non determinism (A/B tests, personalization returning different HTML); third party timing (external ad/analytics/chat scripts with their own latency distributions); JavaScript non determinism (timers, requestAnimationFrame, TBT is especially sensitive since it sums "over 50ms" portions); Chrome's tiered JIT compilation (a function interpreted on first call, compiled on a later run); machine contention (anything else competing for CPU/IO, chronic on shared CI runners); warm vs. cold cache, Lighthouse itself always cold starts the browser cache, but your server side caches (CDN, origin) may be warm or cold independently of that, and a CDN cache miss on run 1 followed by warm runs 2, 5 is a CDN warmup artifact, not a real improvement.

CI amplifies all of this: variable hardware/thermal state per job, shared multi tenant hosts, variable network paths, cold starts with no warm DNS/OS caches. The mitigation is statistical, not technical: run 3, 5 times and report the median (not the mean, Lighthouse distributions have long right tails from occasional bad run outliers, and the median ignores them without discarding data). The official docs note the median of 5 runs is roughly twice as stable as a single run, a single run standard deviation of ±8 points typically shrinks to roughly ±4 for the median of 5. This is why LHCI (Level 8) runs multiple times by default and why naive single run CI pipelines produce false failures.

Do not fan out parallel Lighthouse runs to "save time", multiple simultaneous Chrome instances compete for the same machine's resources and inflate variance dramatically; run sequentially. And don't confuse reproducibility with accuracy, simulated throttling's narrow spread is precise, not necessarily unbiased; periodically calibrate your simulated median against CrUX field p75 to check for systematic optimism.

Prove it.

Run the same URL 5 times under simulated throttling, record the median and range, then run once under applied throttling and write up which method is more reproducible and why simulated is nonetheless the default.

Level 7, Reading Insights and Diagnostics.

Capability: You treat every estimated savings figure as an upper bound hypothesis to be confirmed in a real trace, not a promise to be committed to a roadmap.

Concepts in this level's cluster: the v12.7/v13 Insights migration; Insights vs. Diagnostics; estimated savings as upper bound models; mapping an insight to a resource/element; using the trace to confirm.

Teaching.

Imagine a triage nurse handing you a list of conditions ranked by estimated life years saved if treated, a good doctor still orders a confirmatory scan before surgery, because the estimate assumed a generic patient weight that might not be yours. Lighthouse Insights are exactly this triage list, and the DevTools Performance panel trace is your confirmatory scan.

Through 2025, Lighthouse reorganized its report structure in three stages: Lighthouse 12.6 (May/June 2025) added a preview toggle for the new grouped format; Lighthouse 12.7 (June 2025) made it the default; Lighthouse 13 (October 2025) retired the legacy flat audit list structure entirely. The old format was a flat list, every individual check its own row, easy to fix surface items without understanding which metric they actually moved. The new Insights section groups multiple related low level checks into a single root cause finding explicitly tied to the Core Web Vital it governs, e.g. and (LCP root cause breakdown by phase: TTFB, resource load delay, resource load duration, element render delay), (layout shift sources, though and ended up staying as separate Diagnostics rather than folding in, despite the original announcement, always check the actual shipped grouping, not the plan), among others. The Diagnostics section remains for checks that don't map cleanly to one metric (Accessibility, SEO, Best Practices, and residual performance items like ).

Every Insight's estimated savings comes from Lantern, the same network simulation engine from Level 6, replaying your recorded artifacts through a modeled dependency graph of "what if this resource were removed/deferred/compressed." Three reasons these are upper bound estimates, not guarantees: Lantern simulates one fixed network topology, not your CDN's real edge latency distribution; Lantern assumes the fix is complete and clean (your real implementation might defer instead of remove, adding overhead, so the realized gain is almost always smaller than modeled); and Lantern's simulation carries roughly 6, 13% inaccuracy versus real DevTools throttled measurement for absolute values, trust the rank order of problems, be skeptical of the exact millisecond figure.

Since Chrome 137, the DevTools Performance panel itself gained an Insights sidebar sharing the same taxonomy (LCP by phase, render blocking requests, layout shift culprits) directly alongside a real recorded trace, this is the deliberate bridge: Lighthouse tells you what to look for, the Performance panel trace shows you where it lives in real execution. The correct workflow: run a mediated (median of 5) audit becomes open the top Insight by estimated savings and note the specific flagged resource/element becomes cross reference the Diagnostics section for supplementary detail becomes record a fresh trace in an incognito window with cache disabled (critical, a warm cache trace will falsely look clean even when the Insight is real) becomes verify the same problem appears in the trace's Insights sidebar or manually in the waterfall/main thread track becomes write a structured before/after hypothesis naming the exact offending resource, the fix, the expected metric movement discounted for Lantern optimism (a common rule of thumb: discount the estimate by 20, 35%), and a specific pass/fail criterion becomes implement becomes re run the same median of 5 protocol and compare medians, not single runs.

Pitfalls worth internalizing: treating a savings figure as a stakeholder facing commitment (discount before quoting, and only quote measured staging results as the real number); fixing an Insight without trace verification (a stale or cache mismatched Insight produces zero metric movement); stacking multiple Insights' savings additively (they're not additive, fixing one changes the critical path, invalidating the other's estimate; fix one at a time and re audit); acting on a lab Insight without checking whether the corresponding field CrUX metric is already "good" (fixing a lab only problem invisible to real users wastes effort, always cross check Level 5's field data first); and forgetting that Insight IDs changed entirely in v13, so CI assertions still targeting old audit IDs  will silently stop firing rather than erroring, a gate with a hole in it.

Prove it.

Take a failing report, identify the top Insight by estimated savings, trace it to the specific resource/element using the Performance panel, then write a before/after hypothesis: root cause, fix, metric expected to move, and magnitude, with "estimated savings" explicitly treated as an upper bound.

Level 8, Scripting Lighthouse in CI with LHCI.

Capability: You can wire into a real repository so every PR is audited automatically, without yet failing the build.

Concepts in this level's cluster: the lifecycle; lighthouserc config; numberOfRuns and median aggregation; running against a build or server; GitHub Action integration; storage options; reports as artifacts without failing the build.

Teaching.

A single thermometer reading tells you almost nothing about the climate, what makes a weather station useful is repeated readings on a fixed schedule, logged, and posted somewhere visible. is that weather station for Lighthouse. It wraps three commands into a lifecycle: (spins up headless Chromium, runs Lighthouse numberOfRuns times per URL, default 3, saves raw JSON to, nothing uploaded yet), (checks the collected results against config declared thresholds, exit 0 pass / 1 fail, the gating mechanism, covered properly in Level 9), and (ships JSON to a storage backend for historical trending). runs all three in sequence and is the fast start path.

Config lives in at the repo root, mirroring the three phase structure under ci.collect / ci.assert / ci.upload. Two ways to serve your site during collection: staticDistDir (LHCI serves a pre built folder with its own file server, zero config, correct for any SPA/static build), or startServerCommand (LHCI runs a shell command to start a real server process, waits for the port, audits, then kills it, correct for SSR apps).

numberOfRuns (default 3, recommended 3, 5) is Level 6's median of N practice made automatic: LHCI runs your set N times and assertions apply against the median by default (specifically LHCI's "representative run", the run whose aggregate score is closest to the median, recorded in manifest.json as ). Two upload targets matter: (a Google hosted bucket, zero auth, reports expire in roughly a week, good for bootstrapping) and a self hosted LHCI Server (SQLite/MySQL/Postgres backed, a dashboard, durable history across weeks/months, the right choice once you want trend charts).

GitHub integration has two paths: rolling your own workflow calling directly (full control, portable to any CI system, GitLab, CircleCI, Jenkins all work the same way, lhci is shell agnostic), or the pre built Marketplace action (faster bootstrap, wraps the same lifecycle with defaults). For either, PR status checks require a GitHub App token (LHCI GITHUB APP TOKEN secret), and critically, the checkout step must use rather than the default synthetic merge commit, or the status check will not attach to the visible PR conversation. Also upload the raw directory as a plain CI artifact (, so it survives even a failed step), temporary storage links expire, but the artifact is durable proof independent of any upload target.

The practical early stage posture: configure assertions at warn (advisory, non blocking) rather than error, you are establishing what "normal" looks like for several weeks before tightening to a real gate. Setting the preset to avoids failing on the retired PWA audit category.

Common mistakes: auditing a dev server instead of a production build (unminified source maps, HMR overhead, unrepresentative scores, always run the real build step first); setting to save time (reintroduces exactly the single run noise problem this whole apparatus exists to solve); using an overly strict preset  on day one, which fails on dozens of non actionable checks and teaches the team to ignore the pipeline; leaving assertions at warn forever with no calendar reminder to promote critical ones to error; forgetting on checkout when uploading to a self hosted LHCI Server (a shallow clone truncates the git ancestry LHCI needs to find the comparison build, breaking the "changes since last build" chart); and running LHCI only on pull request with no push to main runs, leaving the server with nothing to compare PRs against.

Prove it.

Wire into a real repo's CI so every PR runs at least 3 audits, uploads the report as an artifact, and posts a GitHub status check, then capture two consecutive PR runs to demonstrate the median is stable enough to trend on.

Level 9, Budgets and Assertions as Gates.

Capability: You can turn measurement into enforcement, defensible CI gates derived from your own baseline and variance, not arbitrary round numbers.

Concepts in this level's cluster: budget.json (resource size/count) vs. LHCI assertions (metric scores, numeric values); assertion presets; warn vs. error levels; minScore/maxNumericValue/maxLength; realistic thresholds from baseline ± variance; per page assertions; failing CI defensibly.

Teaching.

A manufacturing quality line has two kinds of checks: a go/no go gauge (a part either physically fits the tolerance or it doesn't, binary, no nuance) and a process control chart (measurements plotted over time, flagged only when a reading falls outside control limits derived from that line's own historical variance, never from a generic handbook). budget.json is the go/no go gauge, it checks resource sizes (in KB) and counts by resource type against fixed limits, using robots.txt style path globs to scope different budgets to different route types. LHCI assertions are the process control chart, they can check any audit's score (0, 1 float, via minScore), numericValue (via maxNumericValue, note the units vary: milliseconds for timing metrics, but bytes for size audits, while budget.json uses kilobytes, this unit mismatch is the single most common config bug in this whole topic), or details.items.length (via maxLength, e.g. counting render blocking resources). The two mechanisms are architecturally separate and mutually exclusive within a single assert config block, pick one, or if you need both resource level and score level gating, do it all through assertions ( as maxNumericValue in bytes covers the resource budget case without a separate file).

Three built in presets: (every audit must score 1.0, extremely strict, rarely usable as is), (non performance audits must be perfect, performance warns below 0.9, the practical starting point), (same, minus retired PWA audits, the right choice post v12). Presets are additive baselines you then selectively override.

Because you're running N runs per commit (Level 8), assertions need an aggregationMethod: optimistic (default, uses the best run, meaning you pass if any run was good; usually the wrong choice for gating, since it lets a real regression hide behind one lucky run), pessimistic (worst run, strictest, catches real regressions but can flag pure noise if variance is high), or (selects the single run whose performance score is closest to the median and uses all its metrics together, preserves metric correlation since they all come from one real page load, and is the recommended, defensible choice for gating).

The core discipline of this level is setting the threshold from your own measured baseline plus your own measured variance, never from a round number. Run 5+ times, record the median and the spread (max−min) for each metric you plan to gate. A defensible ceiling for a maxNumericValue gate (remember: you're setting a ceiling that catches worsening, not a floor of aspiration) sits at roughly, e.g. if median LCP is 2,100 ms with a 600 ms spread, a ceiling around 2,700 ms catches genuine regressions without failing on ordinary noise. Setting when your real current score is 0.78 doesn't create a regression gate, it creates a gate that fails every single build until someone fixes the whole app, which teaches engineers to ignore or route around it.

matchingUrlPattern (inside an assertMatrix array) lets you set per route thresholds, a marketing homepage's aggressive LCP ceiling shouldn't silently apply to (or be silently satisfied by) an authenticated dashboard with legitimately different performance characteristics.

The step that separates a real gate from theater: prove it fires. Introduce a deliberate regression (import an unnecessary large library, delay LCP with a CSS animation delay), push, and watch CI actually go red. Teams that skip this step routinely discover months later that a budgetPath pointed at a nonexistent file, or an assertion targeted a typo'd audit ID that LHCI silently skipped, the gate looked green because it was never evaluating anything.

Other pitfalls: mixing budget.json's KB with an assertion's bytes (a factor of 1000 error that silently neuters the gate in one direction or the other, write the conversion as a code comment); gating on the overall composite rather than individual metrics (a TBT regression can be masked by a simultaneous CLS improvement, producing an unchanged composite despite a real user facing regression, gate on individual metrics, use the composite only for trending/communication); PWA preset audits failing on a non PWA app (use ); and per page thresholds too coarse to catch route specific regressions (a shared ceiling calibrated to your slowest route lets a regression on your fastest route pass silently).

Prove it.

Define a budget.json plus an LHCI assertions config that would fail CI on a defensible regression, threshold derived from an actual measured baseline, not a round number, then prove it by pushing a deliberately regressing commit and watching CI go red.

Level 10, A Quality Program That Ships.

Capability: You can design and defend a full organizational web quality program: lab gates and field monitoring as one closed loop, impact driven prioritization, an explicit regression/exception policy, and honest communication to non engineers.

Concepts in this level's cluster: closing the lab becomes field loop; prioritizing by impact no reach no effort; org wide budgets and regression policy; third party handling; multi route auditing at scale; communicating quality to non engineers; knowing Lighthouse's limits; version drift.

Teaching.

A hospital that perfectly tracks every admitted patient's vitals but has zero outpatient follow up doesn't actually know whether patients recover, they just know the paperwork inside the building was clean. A Lighthouse only program is that hospital: CI is green, but green lab scores from a mid tier emulated phone on one throttled connection say nothing about the iPhone on fast wifi in Tokyo user or the four year old Android on 3G in rural Brazil user. The inverse failure is just as common: teams that stare at a bad CrUX p75 number, feel appropriately concerned, and have no mechanism to identify which commit caused it or block the next one like it.

A mature program wires both instruments together deliberately: lab (LHCI) is the gate, runs every PR, blocks regressions before shipping, gives engineers a fast feedback loop; field (CrUX/RUM) is the scoreboard, the only honest answer to "is our product actually fast for users," and the confirmation that a lab fix produced a real outcome. As of the source data (May 2026 CrUX release), roughly 55.9% of tracked origins pass all three CWV, with individual pass rates around 68.6% LCP, 81.3% CLS, 86.6% INP, LCP remains the most commonly failed metric industry wide, so it's a reasonable default first suspect when triaging an unfamiliar site.

Prioritization is a formula, not gut feel or "biggest estimated savings number":

Weighted score impact leans on Level 3's weighting (a TBT fix moves more score than the same wall clock saving on FCP). User reach is the fraction of real sessions that benefit, a checkout page fix reaching 2% of traffic ranks below a homepage fix reaching everyone, sourced from real analytics, not intuition. Effort is realistic engineer days, adjusted upward for anything touching shared infrastructure ("remove unused CSS" sounds cheap until it's entangled with 12 product teams). The formula's real value is as a forcing function for explicit reasoning between engineers who disagree, not a precise decimal ranking.

Third party scripts, analytics, chat widgets, ad SDKs, routinely account for 30, 60% of total JS weight and cause problems you don't own. The honest policy has two halves: track third party payload separately in budgets (/), with a named, quarterly reviewed exception list for business critical contractually locked scripts (an unreviewed exception list rots, a script critical two years ago is often orphaned); and monitor field metrics partitioned by URL pattern so a heavy third party marketing page's bad INP doesn't get silently averaged against a clean product page. A practical mitigation: load third parties async/defer or behind a facade pattern, shifting their cost from load time metrics toward interaction time metrics, usually the better tradeoff.

Auditing at scale: LHCI gates on whatever URLs you list, fine for a handful of routes, impractical for hundreds. Unlighthouse crawls a sitemap and runs Lighthouse against every discovered URL in parallel with a dashboard, right for a quarterly full site sweep, too slow/broad for per PR gating. The practical split: gate CI on 3, 5 representative sampled URLs (critical path landing page, one authenticated interior route, one content heavy page, one conversion page) and run a full Unlighthouse sweep on a schedule to catch regressions on un sampled routes; mitigate the sampling gap by monitoring CrUX at URL level (not just origin) for your highest traffic pages.

Communicating to non engineers: never say "our score is 94" as if it were a user experience claim, say "our lab score is 94, meaning our CI gate is healthy; our field LCP is 2.1s at p75, meaning 75% of real users see the main content in under 2.1s", two separate sentences, because they are two separate facts. A 90 on a page with a 500ms LCP and a 90 on a page with a 2.4s LCP are not equally good real experiences; the score is a relative distribution position (Level 2), not an absolute grade.

Know when Lighthouse is the wrong tool entirely: server side performance, database query time, cold start latency need APM/OpenTelemetry, not Lighthouse; sustained interaction performance over a long session (memory growth, frame rate decay) needs browser profiling and RUM; real device diversity at segment granularity needs a proprietary RUM tool, since CrUX only approximates it in aggregate; and the link from a performance fix to a business outcome (conversion rate, revenue) is an inference from A/B testing or before/after analysis, never a direct Lighthouse output.

Version drift is a program level risk, not just a metric level curiosity: a major Lighthouse version bump (weight changes, metric retirements like FID becomes INP, the whole Insights migration) can shift scores by several points with zero code change. The defense is to pin the Lighthouse version in CI config and treat upgrades as a planned, calendared event, a sprint where you bump, re baseline every budget, and explicitly communicate the resulting score shift to stakeholders as "infrastructure change," never let it read as a silent regression or a mysterious improvement.

Put together, a working regression and exception policy needs named severity tiers (e.g. under 1 standard deviation over threshold becomes warn, merge allowed, fix within a sprint; 1, 3 SD over becomes build fails, fix or file a time boxed exception request naming the metric, the change, the business justification, expected field impact, and a max 30 day remediation deadline, approved by an engineering lead and a PM; over 3 SD becomes build blocked outright, requires senior sign off) and a quarterly reconciliation cadence: review every open exception, check whether field CrUX actually moved in the direction lab changes predicted, re run the full site Unlighthouse sweep, and decide whether a version bump is due. An exception that's been silently renewed three times without remediation is itself a signal, usually that the budget is miscalibrated or the fix is blocked by something organizational, and that should be surfaced explicitly rather than quietly re extended.

Prove it.

Author a one page web quality program document covering: which LHCI assertions gate CI and how thresholds were derived; which CrUX metrics define field success and at what p75 targets; the fix prioritization formula; the regression and third party exception policy; and how lab gates and field monitoring are reconciled quarterly, written to be defensible to both an engineer reviewing a failing build and a PM asking why the score dropped after a deploy.

Glossary.

@lhci/cli, The official npm package exposing Lighthouse CI as a command line tool (, or for all three in sequence).

Accessibility audit, One of Lighthouse's four categories; automated WCAG style checks (largely via axe core) covering alt text, ARIA, contrast, keyboard order. A 100 catches only a subset of real accessibility issues.

Aggregation method, How LHCI combines multiple runs before evaluating an assertion: optimistic (best run, default, usually wrong for gating), pessimistic (worst run), (run closest to median, recommended for gates).

Applied (DevTools) throttling, Throttling mode where the network/CPU are genuinely slowed during the run via the DevTools Protocol. More realistic, more variance.

Assertion / assertion preset, An LHCI rule (lighthouserc.js) checking a minimum/maximum value for any audit, score, or category. Presets (, ) bundle defaults you override.

Audit, A single atomic Lighthouse check with a result (pass/fail/informational) and optionally a numeric score.

Best Practices audit, Lighthouse category checking security/modern web hygiene (HTTPS, deprecated APIs, console errors).

budget.json, A JSON file defining resource size (KB) and count budgets by resource type and URL path pattern, consumed via.

CLS (Cumulative Layout Shift), Core Web Vital measuring unexpected visual movement (impact fraction no distance fraction, summed). Good ≤0.1 / poor 0.25. Unitless.

Cold vs. warm cache, Lighthouse's browser cache is always cleared before a measured run (cold). Server side/CDN caches may independently be warm or cold, adding a separate source of variance.

Color bands, Red (0, 49) / orange (50, 89) / green (90, 100), applied to overall and per metric scores. Cosmetic bucketing on the continuous scale.

Core Web Vitals (CWV), The three metric subset (LCP, CLS, INP) Google uses as a page experience ranking signal, assessed at p75 of real field sessions.

CPU throttling multiplier, The scalar (e.g. 4 no ) simulated throttling applies to CPU task durations to emulate a slower device.

CrUX (Chrome UX Report), Google's real user field dataset, aggregated at origin or URL level over a rolling 28 day window, assessed at p75.

Diagnostics, Report section for informational/non metric mapped audits; does not directly contribute to score.

Estimated savings, Lantern modeled figure attached to an Insight/opportunity showing potential time/byte savings if fixed. An upper bound model output, not a guarantee.

Field data, Performance measurements from real users in real conditions (CrUX, RUM). The ground truth of user experience.

Form factor, Mobile (default, narrow viewport, 4 no CPU slowdown, slow network) vs. Desktop (wide viewport, light throttling).

HTTP Archive, The real world site crawl dataset used to calibrate Lighthouse's log normal scoring curves.

Insight, A grouped, root cause finding (Lighthouse 12.7+ default, only format in v13+) bundling multiple prior audits into one metric tied unit with estimated savings.

Lab data, Measurements from a single controlled synthetic run (Lighthouse). Reproducible, diagnostic, not a user experience guarantee.

Lantern, Lighthouse's internal simulation engine powering simulated throttling and Insight savings estimates.

Largest Contentful Paint (LCP), Time until the largest visible element renders. 25% weight, a Core Web Vital. Good ≤2,500 ms / poor 4,000 ms.

LHCI (Lighthouse CI), The driven collect becomes assert becomes upload pipeline for automated, repeated, gated auditing.

LHCI Server, Self hosted persistent storage/dashboard for LHCI report history, as opposed to temporary public storage.

Log normal scoring curve, The function converting a raw metric value into a 0, 100 sub score, calibrated so 25th percentile HTTP Archive data becomes 50 and 8th percentile becomes 90. Steep in the middle, flat at the extremes.

Long task, Any main thread task exceeding 50 ms; contributes to TBT.

maxNumericValue / minScore / maxLength, LHCI assertion properties checking an audit's raw value (units vary!), 0, 1 score, or item array length respectively.

Median of N runs, The practice of running Lighthouse repeatedly (3, 5 no ) and using the middle value to suppress single run noise; foundational to both manual auditing (L6) and LHCI's default behavior (L8, 9).

numberOfRuns, LHCI collect setting controlling runs per URL before median aggregation; default 3.

Origin level vs. URL level (CrUX), Domain wide aggregate data vs. single page data; URL level requires sufficient traffic and can be unavailable for low traffic pages.

PageSpeed Insights (PSI), Google's hosted tool showing both Lighthouse lab data and CrUX field data side by side for a URL.

Performance score, The weighted sum 0, 100 category score: TBT 30%, LCP 25%, CLS 25%, FCP 10%, Speed Index 10% (Lighthouse v12 weights, verify current).

PWA category (retired), Former fifth Lighthouse category, removed in v12 (2024).

Regression gate, A CI mechanism where a failing assertion/budget causes a non zero exit, blocking merge/deploy.

RUM (Real User Monitoring), First party instrumentation collecting field performance data from actual sessions at higher resolution than CrUX.

Simulated throttling, Default Lighthouse mode: unthrottled full speed load, then Lantern mathematically re times the trace under target throttle parameters. Fast, deterministic, modeled.

Speed Index, Lab only metric of how quickly visible content fills in, derived from filmstrip analysis.

TBT (Total Blocking Time), Sum of blocking ( 50ms) portions of long tasks between FCP and TTI. 30% weight, lab only, the proxy for INP.

TTI (Time to Interactive), Time until visually complete plus 5s of main thread quiet. Lab only, de emphasized, noisy.

75th percentile (p75), The CrUX assessment threshold: a metric "passes" only if 75% of real sessions meet the "good" bar.

28 day rolling window, CrUX's aggregation period; a fix takes up to 28 days to fully surface in the field data.

Unlighthouse, Open source site wide crawl tool running Lighthouse against every discovered URL in parallel; used for periodic full site sweeps, not per PR gating.

warn vs. error, LHCI assertion severities: warn logs but exits 0 (build continues); error exits 1 (build fails).

Weighted sum aggregation, The algorithm combining metric sub scores (each no its fixed weight) into the final Performance score.


Part 5. Running Your First Audit.

L01, Running Your First Audit.
The engine has four dials: Lighthouse is an auditing engine with four scored categories that you can run from several front ends, and the tool, environment, and form factor all move the number before you ever touch the code.

Tier: Beginner Lesson handle: Audit a real public page three ways, DevTools, the CLI, and PageSpeed Insights, and produce a one paragraph written comparison of why the same URL yields three slightly different scores.

Intuition.

Imagine you hire three home inspectors to evaluate the same house. They all use the same checklist, they all follow the same professional standard, and they'll all flag the cracked foundation. But one inspector arrived at 9 a.m. on a sunny day, another came at dusk in the rain, and the third works for a regional agency that drives a standardized fleet vehicle and measures square footage with a calibrated laser instead of a tape measure. Their final summary scores will be close, but not identical. The differences do not mean one inspector is lying. They mean the measurement context is part of the result.

Lighthouse works exactly this way.

Lighthouse is an open source auditing engine maintained by Google's Chrome team. It loads a page, instruments it, collects timing data and DOM snapshots, evaluates hundreds of sub checks, and rolls everything up into category scores from 0 to 100. You, the developer, never interact with the engine directly, you interact with one of its front ends: the panel baked into Chrome DevTools, the lighthouse npm package you run from a terminal, or PageSpeed Insights (PSI), the web app Google hosts at pagespeed.web.dev.

All three front ends use the same underlying Lighthouse engine. They will agree on the big picture: if your page has a 12 MB uncompressed hero image and zero lazy loading, every front end will tell you that. But they run in different environments, against different hardware models, with different versions of Chrome, and some add extra data sources that others cannot access. That produces score differences of five to twenty points on the Performance category alone, routinely, on the same URL, on the same day.

Learning to run all three, and to articulate why the numbers differ, is the first thing a competent auditor can do that a confused one cannot.

What's actually happening.

The four current categories.

As of Lighthouse 12 (released May 2024, current as of this writing), Lighthouse scores four categories. The PWA (Progressive Web App) category was retired in v12, you may see it mentioned in older tutorials or blog posts, but it is gone from current tooling.

Performance, The one everyone fixates on. This is a weighted sum of several page timing metrics. The score is computed from a log normal distribution curve calibrated against real world site data; a raw metric value is converted to a sub score, the sub scores are weighted and summed, and the result is scaled to 0, 100. Because of the log normal curve, the score is deliberately non linear: the effort required to move from 50 to 60 is different from the effort to move from 85 to 95. (Rung 2, "Scores as Distributions, Not Grades", covers this in full. For now, just note that the number is not a percentage of some maximum.)

Accessibility, How navigable the page is for users with disabilities, evaluated against WCAG guidelines. Things like color contrast ratios, presence of alt text, ARIA roles, keyboard navigability. This score is also 0, 100, but unlike Performance it is not weighted by a continuous distribution, it is a weighted sum of pass/fail binary checks. Note the important caveat baked into the report itself: automated tools can catch only a subset of accessibility issues. A score of 100 does not mean the page is fully accessible to all users.

Best Practices, A catch all for security and modern web hygiene: HTTPS enforcement, no use of deprecated APIs, absence of browser console errors, correct image aspect ratios, and similar concerns. Each check is binary.

SEO, Whether the page is structured in ways that make it indexable by search engines. Things like a valid, legible font sizes, crawlable links, and the presence of a viewport meta tag. Again, binary checks, 0, 100.

The three front ends.

Chrome DevTools panel, Accessed via the "Lighthouse" tab in Chrome DevTools (F12 or Cmd+Option+I on Mac). Runs entirely on your local machine, using whatever version of Chrome is installed. This matters: the Lighthouse version in DevTools is tied to Chrome's release cycle, so it may lag behind the CLI by a few weeks. The audit opens an incognito like controlled session, loads the target URL, runs the full lifecycle, and renders the interactive HTML report inline. You can audit localhost URLs, staging servers, and anything your machine's network can reach.

The lighthouse CLI, Installed via npm, or used without installation via. Runs on your local machine via a separately launched Chrome instance. The CLI exposes every configuration option as a flag, throttling mode, form factor, output format, categories to run, custom Chrome flags. This is the front end used for automation and CI pipelines, which are covered in rungs 8 and 9.

PageSpeed Insights (PSI), Google's hosted web app at pagespeed.web.dev. You paste a URL and PSI runs Lighthouse on Google's server infrastructure, then overlays it with CrUX (Chrome User Experience Report) field data, real measurements from real Chrome users who have visited your page in the past 28 days. This means PSI shows two distinct things side by side: the lab result (from the Lighthouse run) and the field result (from CrUX). No other front end provides the CrUX overlay. The tradeoff is that PSI can only audit publicly reachable URLs, no localhost, no staging behind authentication.

The lifecycle of a Lighthouse run.

When any front end triggers an audit, the same lifecycle plays out:
Chrome launches (or a tab is controlled) in a clean state with throttling applied.
Lighthouse navigates to the URL and waits for the page to reach a "load complete" signal.
Artifacts are collected: network requests, CPU traces, DOM snapshots, accessibility trees, coverage data.
Auditors run against the collected artifacts, this is CPU work done after page load is finished.
Audit results are rolled up into category scores.
A report is generated in the requested output format.

Steps 1, 3 are environment sensitive: your machine's CPU speed, available RAM, actual network latency, and DNS resolution time all feed into the timing artifacts. Lighthouse applies simulated throttling (slowing the modeled network and CPU mathematically) to reduce, but not eliminate, this variance. PSI runs steps 1, 3 on Google's standardized server hardware, which is why its numbers often differ from yours even when both use simulated throttling.

The Insights and Diagnostics distinction (current report format).

As of recent Lighthouse updates, the Performance section of a report is organized into distinct sub sections:
Metrics strip, The six (or so) named metrics with their values and color coded status (green/amber/red). These are the inputs to the weighted score.
Insights, A newer addition. This section groups related problems around their user visible symptom. Instead of separate audits for each contributing issue, an Insight like "CLS Culprits" surfaces layout shift sources together, showing the relationship between them. Think of Insights as the "what is hurting the user and why" section.
Diagnostics, More traditional, isolated technical checks: cache TTL settings, image format recommendations, render blocking resources, etc. Each diagnostic shows an estimated saving if fixed.
Passed audits (collapsed by default), The full list of checks that were green. Always worth opening once to confirm the things you believe are in place actually are.

Everything on screen is a view over one JSON object. The category score circles read; the metrics strip reads the numericValue on each metric's own audit entry:

Save a report with (shown in Step 2 below) and you can grep this structure directly instead of reading it off the rendered page.

The non Performance categories (Accessibility, Best Practices, SEO) follow a similar structure: failing checks at the top, passing checks collapsed at the bottom.

The workflow (copy this).

Work through this in order. Use a real, public URL you care about, is a clean reference target if you need one.

Step 1, DevTools audit
Open Chrome (not Firefox, not Safari, Lighthouse is Chrome only across all three front ends).
Navigate to your target URL in a normal tab. Let it fully load so you're certain it's reachable.
Open DevTools: F12 on Windows/Linux, Cmd+Option+I on Mac.
Find the "Lighthouse" tab. It may be hidden behind the overflow arrow in the tab bar.
Under "Mode", select "Navigation" (this is the default, it runs a fresh page load).
Under "Device", select "Mobile" for your first run. Mobile is Lighthouse's default form factor and what PSI uses; it applies more aggressive CPU and network throttling than the Desktop preset.
Leave all four categories checked.
Click "Analyze page load".
Wait. A full audit takes 30, 90 seconds. The tab will navigate away and back; this is normal.
When the report renders, screenshot or note the four category scores, the six metric values, and the top three Diagnostics items by estimated savings.
Re run in "Desktop" mode and note how the scores shift.

Step 2, CLI audit

You need Node.js installed (v18 or later; check ). You do not need to install anything permanently.

The flag tells Lighthouse to open the HTML report in a browser tab automatically when the run finishes. Run this once, then run it a second time immediately and compare the two Performance scores. You will likely see a small difference, this is normal variance from your local environment. (Rung 6, "Throttling, Variance, and Reproducibility", addresses this formally.)

If you want to save the report:

By default, the CLI uses mobile form factor and simulated throttling, matching the DevTools defaults. You can switch to desktop:

Note the Lighthouse version printed in the terminal when the run starts. Compare it to what DevTools reports (shown in the report footer). If they differ, that is one reason scores differ even when everything else is identical.

Step 3, PSI audit
Go to.
Enter your target URL and click "Analyze".
Wait for the report.
Notice the layout: PSI shows a "Field Data" section at the top (if CrUX data is available for your URL, it requires sufficient real user traffic) and a "Lab Data" section below. The Lab Data section is the Lighthouse run. The Field Data section is CrUX.
Scroll past the field/lab divide and you'll see the same Insights, Diagnostics, and Passed Audits structure as the local report.
Note the Performance score from the Lab Data section specifically. This is the Lighthouse number. The field scores in the Field Data section are not Lighthouse scores, they are CrUX percentiles.
Toggle between "Mobile" and "Desktop" using the tab at the top of the report.

Step 4, Write your comparison paragraph

Open a text file or your notes app. Write one paragraph (roughly 100, 150 words) that answers:
What were the three Performance scores (DevTools mobile, CLI, PSI mobile)?
Were they the same? If not, by how much did they differ?
Name at least two concrete reasons for any difference you observed.

Use only vocabulary you genuinely understand. "PSI scored lower because it runs on different hardware" is a valid, honest answer. "The algorithm was different" is not, the algorithm is the same; the inputs are different.

Produce the artifact.

After completing the workflow above, your artifact is the written comparison paragraph. Here is a skeleton to fill in:

My three front end audit of, today's date

Running Lighthouse against today produced three different Performance scores: DevTools mobile returned, the CLI returned approximately (averaged across two runs, which varied by points), and PageSpeed Insights returned. The gap between DevTools/CLI and PSI is likely explained by and. The mobile and desktop scores differed by roughly points because. The top diagnostics item across all three runs was, suggesting.

Fill every bracketed field with your actual observed values. If a field is unknown (e.g., your machine had no other processes running), say so. The exercise is to practice grounding observations in mechanism, not to write a polished report.

Pitfalls.

Running in a regular tab with extensions active

Browser extensions can inject scripts, make network requests, or add DOM nodes that Lighthouse measures as your site's work. The DevTools Lighthouse panel opens a special controlled context that suppresses most extensions, but if you're ever getting anomalously bad scores, try running in an actual incognito window with extensions disabled, or use the CLI (which always launches a fresh, isolated Chrome instance).

The fix: Use the DevTools Lighthouse panel (not the "Generate report" button in the Performance panel, which does not apply the same controls), or use from the terminal.

Treating a single run as a real number

A single Lighthouse Performance run on your local machine is a single data point from a noisy distribution. Your CPU's thermal state, background processes, DNS cache, and dozens of other variables shift the timing artifacts. A single run tells you "the page is probably in this range." It does not tell you "the page scores exactly 73."

The fix: Run at least three times and take the median. Rung 6 covers this formally; for now, just run twice and notice whether the scores match.

Comparing mobile and desktop scores as if they measure the same thing

Mobile applies much more aggressive throttling, a simulated slow 4G network and a 4x CPU slowdown multiplier. Desktop applies lighter throttling and uses a larger viewport. Comparing "my desktop score is 92 but my mobile score is 61" is not an apples to apples comparison. They are testing different conditions and different rendering paths.

The fix: Always specify the form factor when reporting a score. "Our mobile Lighthouse score is 61" is a meaningful statement. "Our Lighthouse score is 61" is ambiguous and invites confusion.

Confusing PSI's field data with PSI's lab data

The PSI report shows two distinct sections. The field data (CrUX) shows real user experience percentiles. The lab data shows the Lighthouse run. These numbers will often not match, sometimes by a wide margin, and that is expected, they are measuring different things. Beginners frequently take the field data Core Web Vitals scores and report them as "our Lighthouse score," or vice versa.

The fix: When citing PSI, always specify which section you are citing. "PSI lab data shows Performance 68; PSI field data shows LCP at 3.2 seconds for the 75th percentile." Rung 5, "Lab vs Field, The CrUX Divergence", covers this distinction in depth.

Auditing the wrong page

Lighthouse audits a single URL. If your site has different performance characteristics on different page types (landing page vs. product detail page vs. checkout), auditing only the homepage gives you a partial picture.

The fix: Choose the URL that represents the most important user journey, or the one you are actively optimizing. Be explicit in your notes about which URL you audited.

Confusing the PWA category with the other four

You may find older tutorials, blog posts, or even some third party tools still referencing a PWA score. In Lighthouse 12 (May 2024), the PWA category was retired. If you see a five category score sheet anywhere, it is either from a pre v12 tool or from a third party tool that has not updated its reporting.

The fix: Expect four categories. If tooling shows five, check the Lighthouse version in the report footer.

Terms used.

Lighthouse, Google's open source web auditing engine. Takes a URL, loads it in a controlled Chrome session, and produces scored reports across four categories.

Front end (Lighthouse context), One of the interfaces through which you trigger a Lighthouse run: Chrome DevTools, the lighthouse CLI, or PageSpeed Insights. All three use the same underlying engine.

Category score, A 0, 100 number summarizing one of the four audit categories (Performance, Accessibility, Best Practices, SEO). The score for Performance is computed from a weighted sum of metric sub scores on a log normal curve; the others are weighted sums of binary pass/fail checks.

Metrics strip, The section near the top of a Lighthouse Performance report showing the individual named metrics (like LCP, TBT, CLS, Speed Index) with their raw measured values and color coded status.

Insights, A newer section in Lighthouse reports that groups related performance problems by their user visible symptom, showing the connection between multiple contributing audits.

Diagnostics, The section of a Lighthouse report listing individual technical checks that failed or have room for improvement, each with an estimated savings if addressed.

Passed audits, The collapsed list of checks that your page passed. These are worth reviewing to confirm expected behaviors are in place.

Form factor, The device simulation mode used for a run: Mobile or Desktop. These differ in viewport size, CPU throttle multiplier, and network throttle parameters.

Simulated throttling, Lighthouse's default throttling mode. Rather than literally slowing the network connection, it collects data at full speed and then mathematically models what the timing would have been on a slower connection and CPU. This makes runs faster and reduces hardware to hardware variance, but it is a model, not a measurement of real device behavior.

PageSpeed Insights (PSI), Google's hosted Lighthouse front end at pagespeed.web.dev. Runs Lighthouse on Google's server infrastructure and adds CrUX field data. Only audits publicly reachable URLs.

CrUX, Chrome User Experience Report. A dataset of real performance measurements from opted in Chrome users, aggregated by URL and origin. PSI uses CrUX to show field data alongside lab data. CrUX data requires sufficient real traffic to appear; low traffic URLs may show no field data.

Lab data, Performance measurements made in a controlled, instrumented test environment (like a Lighthouse run). Reproducible and diagnosable, but reflects a synthetic scenario, not real users.

Field data, Performance measurements from real users in real conditions, aggregated at scale. In PSI's context, this is CrUX data.

Going deeper.

The most immediate next thing to study is what the Performance score number actually means, why moving from 50 to 60 might require wildly different effort than moving from 85 to 90, and why a five point drop can represent a minor regression while a five point gain sometimes represents nothing at all.

That is Rung 2: "Scores as Distributions, Not Grades", which demystifies the number by showing you the log normal curve underneath it, so you stop treating the score as a grade and start treating it as a position on a calibrated distribution.


Part 6. Scores As Distributions Not Grades.

Scores as Distributions, Not Grades.
The number is a position on a curve, not a letter grade: understanding this single idea explains every counterintuitive thing Lighthouse ever does to you.

Tier: Beginner Lesson handle: Take one real report and hand trace how a single metric's raw value (e.g. an LCP in milliseconds) becomes its 0, 1 sub score using the published scoring curve, then explain in writing why shaving 200ms barely moved the score.

Intuition.

Imagine a school that grades on a strict curve calibrated against every student who has ever taken the exam in the country. Getting a 90 does not mean you answered 90% of questions correctly. It means you performed better than roughly the bottom 90% of all test takers historically. The distance between a 70 and an 80 is completely different from the distance between a 90 and a 95, the top of the curve is incredibly crowded, and tiny improvements there require enormous effort.

Lighthouse works exactly like that school.

The performance score is not a percentage of work completed. It is a position on a statistical curve built from real world data, specifically from the HTTP Archive, a periodic crawl of hundreds of thousands of real websites. The Lighthouse team looked at how fast (or slow) real pages load across a range of performance metrics, fit a log normal distribution to that population, and then drew a curve that maps your raw millisecond measurements to a 0, 100 position on that curve.

A 65 does not mean "you're 65% of the way there." It means your page is slower than roughly 50, 65% of pages that have ever been measured. A 95 means you are faster than almost every page in the corpus, and to get from 95 to 98, you are fighting for fractions of a percentile point against the world's best optimized sites.

That is the fundamental mental model. Everything else in this lesson is a precise description of how it works mechanically.

What's Actually Happening.

Step 1, Lighthouse collects raw metric values.

When Lighthouse runs a performance audit, it loads your page in a controlled browser environment and measures five quantities (as of Lighthouse v12, released August 2024):

These weights change with major Lighthouse versions as the team gathers new evidence about what correlates with user experience. Always verify the current weights against the official scoring calculator at or the file in the Lighthouse GitHub repository, do not rely on memorized numbers.

Step 2, Each raw value is mapped to a 0, 1 sub score via a log normal curve.

This is the most important step, and the one almost nobody reads carefully.

Lighthouse does not linearly interpolate your millisecond value between "worst" and "best." It runs your value through a log normal cumulative distribution function whose parameters were fit to real HTTP Archive data.

The shape of the curve is defined by two control points chosen from the HTTP Archive data set:
The median control point, set at approximately the 25th percentile of real world sites. A metric value at this point earns a score of roughly 50. (The curve is parameterized so that the median of the distribution maps to 50.)
The good control point, set at approximately the 8th percentile of real world sites, i.e., you are faster than about 92% of sites. This earns a score of roughly 90.

Because the underlying distribution is log normal (not linear), the curve has a characteristic shape:

The curve is steep in the middle (where most sites live) and flat at both extremes. This has two consequences:
Mediocre to decent improvements pay well. Moving from a bad LCP to a reasonable LCP crosses the steep part of the curve and can buy many score points per millisecond saved.
Good to great improvements pay poorly. Once you are in the top 10, 15% of sites, you are on the flat top of the curve. Shaving 200ms off an already fast LCP might move the score by 0 to 2 points. The improvement is real and matters to users; the score just stops reflecting it proportionally.

A concrete illustration: the official Lighthouse documentation notes that top performing sites render LCP in roughly 1,220ms, and that value maps to a score of approximately 99. Getting from a 1,400ms LCP (score 97) to a 1,200ms LCP (score 99) is two points of effort. Getting from a 3,000ms LCP (score 50) to a 2,600ms LCP (score 60) might also be "two points" of engineering effort, but those two score points are earned at completely different absolute levels of improvement. The curve does not care about your effort; it cares about your position in the global distribution.

Step 3, Weighted sum aggregation.

After each metric has a 0, 1 sub score, Lighthouse multiplies each sub score by its weight and sums the results:

The result is a 0, 1 value that Lighthouse then multiplies by 100 and rounds to the nearest integer. This integer is what you see in the report.

Step 4, Color banding.

The integer score is bucketed into one of three color bands:

These bands apply to the overall category score and to individual metric sub scores within the report. The bands are purely cosmetic, they do not change the underlying math.

The scored vs. informational distinction.

Not every item in a Lighthouse report feeds the score. There are two fundamentally different kinds of audit result:
Metric audits (scored): The five metrics above. These are the only things that contribute points to the Performance category score. Each has a log normal curve, produces a sub score, and participates in the weighted sum.
Opportunities and Diagnostics (informational): These are findings like "Eliminate render blocking resources" or "Serve images in next gen formats." They appear in the report with estimated savings in milliseconds or kilobytes, but they do not directly add or subtract from the Performance score. They are hypotheses about what is causing your metric values to be slow. Fixing an opportunity will eventually move a metric, which will move the score, but the opportunity itself has no direct score weight.

This distinction trips up almost everyone. "The report says I could save 1.2 seconds by fixing render blocking resources, why didn't fixing it move my score?" Because the estimated saving is a model, not a guarantee, and because the actual metric that captures render blocking (likely FCP or LCP) may have moved less than the model predicted, or may have moved entirely on the flat part of the scoring curve. The score reflects the metric value; the metric value reflects user experience; opportunities are guesses about causes.

The Workflow (copy this).

This is a concrete procedure for hand tracing a single metric from raw value to final score contribution. Do this once for every new site you audit. It makes the score legible.
Run a Lighthouse report in Chrome DevTools (Lighthouse tab) or via. Use the default Simulated Throttling preset.
Open the report and locate the five metric rows at the top of the Performance section. Write down the raw value for each one. For time based metrics this is in milliseconds. For CLS it is a dimensionless number.
For one metric (start with LCP), visit the official scoring calculator at. Enter your raw LCP value. Read off the sub score the calculator shows for LCP.
Read the sub score color. Is it red, orange, or green? This tells you where on the distribution curve your page sits for that one metric.
Compute the weight contribution by hand. Multiply the displayed 0, 100 LCP sub score by 0.25. That decimal is LCP's contribution to your final performance score. Write it down.
Repeat for all five metrics. Sum the five weighted contributions. Confirm the total matches (within rounding) the score shown in the report header.
Now run a thought experiment using the calculator. Pick your worst performing metric. Dial it to a 10% better value and observe how much the sub score changes. Then dial it to a 30% better value. Notice whether you are on the steep or flat part of the curve. This is your prioritization signal.
Write a one paragraph explanation (see artifact below) of why a specific improvement did or did not move the score significantly. This forces clarity and catches misunderstandings before they drive real engineering decisions.

Produce the Artifact.

After running through the workflow, write the following short analysis. Fill in the bracketed sections with your real numbers:

Site: URL or name
LH version: e.g. 12.x
Throttling preset: Simulated 4G / Applied / None

Raw metric values:

Curve position analysis:
My LCP is X ms, which maps to a sub score of Y. This means my page's LCP is faster than roughly Z % of the real world pages in the HTTP Archive corpus that Lighthouse's curve was calibrated against. The curve at this point is steep / near its inflection / on the flat top, which means a 200ms improvement to LCP would change the sub score by approximately estimated delta points and move the overall Performance score by approximately delta no 0.25 points.

The 200ms experiment:
Dialing LCP from X ms to X − 200 ms in the scoring calculator changes the LCP sub score from before to after, a delta of Δ. Multiplied by the LCP weight (0.25), this moves the overall score by Δ no 0.25 points. This is barely perceptible / this is significant because I am on the flat top of the curve / crossing the steep middle of the curve.

This artifact is the core deliverable for L02. Keep it. You will reference it in L06 (variance) when you learn that a single run's number is already noise at this scale.

Pitfalls.

Pitfall 1, Treating the score as a percentage complete.

Mistake: "My score is 72 so I'm 72% of the way to a perfect page."

Why it's wrong: 72 means your page is roughly in the middle of the real world distribution. Getting to 90 requires leapfrogging a large swath of the world's websites. Getting from 90 to 100 requires competing with the best optimized pages on the internet. The denominator is not "perfect behavior", it is the HTTP Archive population.

Fix: Reframe 90 as "I am faster than 92% of real sites" and 72 as "I am roughly average." Ask whether "average" or "top 8%" is the right target for your product, then resource accordingly.

Pitfall 2, Celebrating or panicking over single point swings.

Mistake: "The score went from 87 to 86! Something broke!" or "We shipped the image optimization and went from 78 to 79. Disappointing."

Why it's wrong: At this level you are looking at the flat part of the curve for some metrics and the rounding behavior of integer display. A one point move can be pure noise from a single run's variance (covered in depth in L06). It can also reflect a genuine but small metric improvement that the weighted sum correctly reports as minor.

Fix: Never draw conclusions from a single point change on a single run. Establish a median of N baseline first (L06), then compare medians. Single point moves below the noise floor are invisible to the methodology.

Pitfall 3, Optimizing an Opportunity instead of a Metric.

Mistake: "The report says eliminating render blocking resources saves 900ms, so let's fix that and expect a big score gain."

Why it's wrong: The 900ms is a model estimated saving on a synthetic waterfall. After you fix the audit, the actual metric movement depends on whether that resource was truly on the critical path for LCP or FCP, whether the throttling environment modeled the dependency correctly, and whether other bottlenecks absorb the freed time. Opportunities are ranked hypotheses, not committed transactions.

Fix: After fixing an opportunity, re run the audit and look at metric values, not the opportunity list. Ask "did the metric move?" and "did it move proportionally to the estimated saving?" If not, investigate the trace. The opportunity row disappearing from the report is not evidence of improvement; the metric moving is.

Pitfall 4, Mixing Lighthouse versions.

Mistake: Comparing a score from last quarter (Lighthouse v11) with a score from today (v12) and attributing the delta to engineering work.

Why it's wrong: Between major versions, the Lighthouse team recalibrates metric weights (as happened between v10 and v12) and sometimes adjusts the scoring curves as the HTTP Archive dataset grows. A score change across a version boundary reflects the recalibration of the measuring instrument, not necessarily a change in your page's behavior.

Fix: Always record the Lighthouse version alongside every score. When comparing over time, confirm both measurements used the same version. The official changelog notes weight changes for every major release.

Pitfall 5, Confusing the color bands with user experience thresholds.

Mistake: "We hit green (90+) so we're done."

Why it's wrong: The green band is calibrated to the top 10% of HTTP Archive sites. Hitting green means your page is genuinely fast, but "done" depends on your product context. A media heavy site where users make purchase decisions based on perceived speed may need to maintain a score well above 90 to match competitors. A server rendered internal tool accessed only on fast corporate Wi Fi may be "done" at 75. The color bands are a communication shorthand, not a product requirement.

Fix: Establish a target score based on competitive benchmarks and your actual CrUX data (covered in L05). Let the target drive the decision, not the band color.

Pitfall 6, Ignoring CLS because it has no milliseconds.

Mistake: Focusing exclusively on time based metrics (LCP, TBT, FCP, SI) because those are in milliseconds and feel concrete.

Why it's wrong: CLS carries 25% of the Performance score weight, equal to LCP. A CLS score of 0.25 (visually jarring layout shifts that users notice immediately) maps to a very low sub score and drags the overall score significantly. Because CLS has no millisecond unit, it is easy to overlook.

Fix: Convert CLS to a sub score in the scoring calculator and weight it explicitly in your artifact table. Treat it as a first class metric when reading reports.

Terms Used.

Log normal distribution
A probability distribution where the logarithm of the variable is normally distributed. Used by Lighthouse because real world page load times cluster around a geometric mean with a long right tail, a few very slow pages skew the distribution. The log transformation makes this workable as a smooth scoring curve.

Sub score
The 0, 100 score for a single metric after mapping through its log normal curve. Distinct from the overall Performance category score, which is a weighted average of sub scores.

Weighted sum aggregation
The formula that combines metric sub scores into the final Performance score: each sub score is multiplied by its weight (e.g., TBT no 0.30) and the products are summed. The result is multiplied by 100 and rounded.

HTTP Archive
A periodic crawl of hundreds of thousands of real websites that records page load timing data. Lighthouse's scoring curves are calibrated against this corpus, making the score a position in a real world distribution rather than an arbitrary scale.

Control points
The two (metric value, score) pairs that parameterize each metric's log normal curve. Approximately: (25th percentile HTTP Archive value becomes score 50) and (8th percentile HTTP Archive value becomes score 90). These are recalibrated as the HTTP Archive dataset updates.

Color bands
The three display ranges, red (0, 49), orange (50, 89), green (90, 100), applied to both the overall Performance score and individual metric sub scores. Cosmetic bucketing on top of the continuous 0, 100 scale.

Metric audit
An audit that produces a quantitative sub score that feeds into the weighted sum Performance calculation. As of Lighthouse v12: LCP, TBT, CLS, FCP, SI.

Opportunity
An audit that estimates how much time a specific change could save. Displayed separately from metrics with an estimated saving in milliseconds or kilobytes. Does not directly contribute points to the Performance score.

Diagnostic
An audit that flags a potential problem (e.g., "Avoid enormous network payloads") without a direct estimated saving tied to a specific metric. Informational only; does not contribute to the score.

Point of diminishing returns (PoDR)
The region at the top of the scoring curve (approximately score 96+) where the curve flattens sharply. Above PoDR, large raw value improvements produce very small score gains. The Lighthouse documentation uses this term to explain why "chasing 100" is rarely worth the engineering investment.

Scoring calculator
The interactive tool at that lets you input raw metric values and see the resulting sub scores and overall score. The canonical reference for hand tracing your numbers.

Going Deeper.

Source code: The exact curve parameters for every metric live in the Lighthouse source at, each metric file exports a p10 and median value that parameterize the log normal curve. Reading these directly tells you the exact control points in force for your Lighthouse version.

The scoring.md explainer: is the authoritative prose explanation of the math. Read it once in full. It is short and precise.

Scoring calculator deep dive: Spend twenty minutes with dragging metric sliders. Notice at what raw values the sub score changes fastest (steep) vs. barely at all (flat). Build the curve shape into muscle memory before you look at another report.

What to study next, L03: The Performance Weighting Model: Now that you understand how raw values become sub scores, the next rung turns the weighted sum formula into a prioritization tool. You will learn to look at a report and immediately identify which metric gives you the most score per engineering hour, replacing "optimize everything" with "optimize the high weight, low sub score metric first." That lesson treats the score as a lever map, and the lever positions only make sense once you have the curve intuition from this lesson.


Part 7. The Performance Weighting Model.

The Performance Weighting Model.
Optimize the lever, not the list: knowing which metric carries the most weight turns "fix everything" into a ranked action plan.

Tier: Novice Lesson handle: Use the Lighthouse Scoring Calculator to reverse engineer a target site's score, then write a ranked list of which two metrics, if improved, would buy the most points, with the math shown.

Intuition.

Imagine you are a student whose final grade is calculated from five assignments, but the assignments are not worth equal credit. The final exam is worth 30 percent of the grade, the midterm 25 percent, the lab project 25 percent, and the two short quizzes only 10 percent each. If you bombed the final and the midterm, spending your study time re doing quiz one will not save you. The grade math is not hidden, it is on the syllabus, but most students never read the syllabus carefully, so they grind on tasks that barely move the needle.

Lighthouse works exactly the same way. Your Performance score is not an average of five equal metrics. Each metric carries a specific weight, and the two heaviest metrics together account for more than half your score. If those two are in bad shape, no amount of heroic work on the lighter metrics will get you past 70.

The syllabus is public. The official Scoring Calculator at will show you the math live, as you drag sliders. This lesson teaches you to read that syllabus, plug in your own site's numbers, and produce a concrete ranked list: "If I improve X from Y ms to Z ms, the score moves by N points, and that beats improving anything else."

That is the whole skill. Everything else is detail.

What's actually happening.

The five metrics and their current weights.

As of Lighthouse v12 (current as of mid 2026, always verify at the Chrome for Developers docs page linked in Going Deeper, because weights have shifted at major releases):

TBT and LCP together account for 55 percent. Add CLS and you are at 80 percent. FCP and Speed Index share the remaining 20 percent equally.
Version note: Before Lighthouse v8, Time to Interactive (TTI) held a large share of the weight and TBT was absent. The current table replaced that model. If you find older blog posts quoting TTI as a major factor, they are describing a scoring version that is no longer in use. Always check current docs for the exact figures before making decisions.

Two stage scoring: raw value becomes sub score becomes weighted sum.

The calculation happens in two stages, and understanding both stages is what separates "I know the weights" from "I can actually predict point movements."

Stage 1, raw value to sub score (0, 100)

Each metric is measured in its natural unit (milliseconds for TBT, LCP, FCP, SI; unitless ratio for CLS). That raw value is then converted into a sub score between 0 and 100 using a log normal distribution curve. The curve shape is calibrated against real world HTTP Archive data: roughly, the 8th percentile of real site performance maps to a sub score of 90, and the 25th percentile maps to a sub score of 50.

The practical consequence is that the curve is not linear. At the very fast end (sub scores in the 90s), squeezing out a few more milliseconds barely moves the sub score needle, you are fighting for fractions on the flat top of the curve. At the slow end (sub scores in the 20s and 30s), the same number of milliseconds of improvement maps to a much larger jump in sub score because you are climbing the steep part of the curve. This is why a site with a 25 LCP sub score can gain 15 sub score points by shaving 800 ms off LCP, while a site with a 75 LCP sub score might only gain 4 points for the same effort.

Stage 2, weighted sum

Once every metric has a sub score, the Performance score is:

The result is multiplied by 100 and rounded to the nearest integer.

Why TBT dominates.

TBT is the lab proxy for interactivity. It measures the total duration of all long tasks (tasks over 50 ms) on the main thread during page load, minus the 50 ms "budget" that each task is allowed without penalty. A single 300 ms long task contributes 250 ms of TBT. Because long tasks are common on JavaScript heavy pages, and because TBT's curve is steep in the range where most sites actually land, TBT improvements almost always produce the biggest score jumps. It is the most reliably high leverage metric in the set.

LCP (how long until the largest image or text block appears) is equally weighted at 25 percent but is usually harder to move in large increments, it depends on network waterfalls, server response times, and image optimization, so it tends to require more effort per point gained than TBT. However, when LCP is catastrophically bad (sub score below 20), fixing it is just as critical.

CLS (the fraction of the viewport that shifts unexpectedly during load) is also 25 percent. CLS improvements are often binary: either an element that was shifting is now reserved, or it is not. This makes CLS either easy or maddening depending on the root cause.

FCP and Speed Index are 10 percent each. They matter, and improving them is never wrong, but chasing them while TBT is a disaster is like polishing the hood ornament on a car with a flat tire.

The Scoring Calculator as a what if sandbox.

The official Lighthouse Scoring Calculator  is not just a curiosity, it is the primary tool for the workflow in this lesson. You can:
Select the Lighthouse version to ensure you are using the correct weight table.
Enter your current raw metric values in the input boxes.
Watch the composite score update instantly.
Drag a single slider to see how improving just that metric moves the number.
Run a "what if" comparison: what score would you reach if TBT dropped from 1,800 ms to 400 ms, while everything else stayed fixed?

The calculator performs the same log normal math that Lighthouse itself uses, so its predictions are reliable. DebugBear and Unlighthouse both offer similar calculators if you want a second opinion, but the canonical one is the Chrome team's own.

The workflow (copy this).

This is the procedure to run every time you are handed a site and asked "where should we focus?"

Step 1, Run a baseline audit and collect raw metric values.

Open DevTools becomes Lighthouse panel (or run ). Run the audit in incognito, throttled, with no extensions. Record the five raw metric values:
TBT: ms
LCP: ms
CLS: (unitless, e.g. 0.24)
FCP: ms
SI: ms

Also record the five sub scores Lighthouse reports for each metric (shown in the report alongside the raw values). You will use these in Step 3.

Step 2, Open the Scoring Calculator and reproduce the current score.

Go to. Select the Lighthouse version that matches the version in your report header (visible at the top of the report, e.g. "Lighthouse 12.x"). Enter your raw values. Confirm the composite score shown in the calculator matches the score in your report within ±1 point. If it does not match, check the version selector, this is almost always the cause.

Step 3, Identify the two highest weight, lowest sub score metrics.

Sort your five metrics by a simple priority formula:

Higher Priority = more room for score improvement per percentage point of weight. For example:
TBT: weight 30, sub score 22 becomes Priority = 30 no 78 = 2,340
LCP: weight 25, sub score 48 becomes Priority = 25 no 52 = 1,300
CLS: weight 25, sub score 71 becomes Priority = 25 no 29 = 725
FCP: weight 10, sub score 55 becomes Priority = 10 no 45 = 450
SI: weight 10, sub score 60 becomes Priority = 10 no 40 = 400

In this example, TBT is the clear leader and LCP is second. That is where you focus.

Step 4, Set a realistic target value for your top two metrics.

This is not the same as asking "what score do I want?" It is asking "what raw value is actually achievable?" Consult the Chrome for Developers documentation for the "good" threshold of each metric (these are the green cutoffs on the Lighthouse report). Use the green threshold as an optimistic ceiling, and 50 percent of the improvement distance as a conservative first target.

For example, if your current LCP is 4,800 ms and the "good" threshold is 2,500 ms, a conservative first target is somewhere around 3,600 ms.

Step 5, Run the what if calculation in the calculator.

Go back to the Scoring Calculator. Change only the top priority metric to your target value. Note the new composite score. Then reset it and change only the second priority metric. Note that score. Finally, change both simultaneously.

Write down the deltas:
"Improving TBT alone from X to Y becomes score moves from A to B (gain: C points)"
"Improving LCP alone from X to Y becomes score moves from A to B (gain: C points)"
"Improving both simultaneously becomes total gain: D points"

Step 6, Write the ranked list as your deliverable.

The output is a short memo, not a slides deck. Two or three paragraphs with the numbers shown. The math must be visible so a colleague or manager can sanity check it without trusting you blindly. This is the artifact you produce at the end of this lesson.

Produce the artifact.

Below is an example artifact for a hypothetical site. Fill in your own numbers by replacing the placeholders.

Performance Score Lever Analysis, Site Name
Lighthouse v12 Date Mobile Throttled

Baseline

Current composite score: 31

What if analysis (Scoring Calculator)

Scenario A, TBT reduced to 300 ms (realistic with long task elimination):
TBT sub score moves from 19 becomes 91. New composite score: 52. Gain: +21 points.

Scenario B, LCP reduced to 2,500 ms (realistic with preload + image optimization):
LCP sub score moves from 14 becomes 70. New composite score: 48. Gain: +17 points.

Scenario C, Both improved simultaneously:
New composite score: 69. Gain: +38 points.

Recommendation

Focus first on TBT, which has the highest Priority Score (2,430) and delivers the largest single metric gain (+21 points). The main thread profiler in the Performance panel will identify which long tasks are responsible, likely third party scripts and large JS bundles. Target TBT 300 ms (the Lighthouse "good" threshold).

Pursue LCP in parallel if engineering capacity allows. The primary levers are server response time (TTFB), preloading the hero image with, and serving a next gen format at an appropriate size.

CLS, FCP, and Speed Index are already at acceptable levels or have low Priority Scores. Revisit after the first two are addressed.

Pitfalls.

Pitfall 1: Treating sub scores as linear

A common mistake is thinking "my TBT sub score is 40, I need to get it to 80, so I need to improve TBT by 40 percentage points of its current raw value." That is not how the log normal curve works. The raw value change needed to move from sub score 40 to sub score 80 is very different from the change needed to move from sub score 70 to sub score 90, even though both are 40 sub score points. Always use the calculator with actual raw values. Do not interpolate sub scores arithmetically.

Pitfall 2: Ignoring the version selector in the calculator

The weights changed significantly between Lighthouse versions. If you run a v12 audit and use the v8 calculator, your predictions will be wrong. Always match the calculator version to the version in the audit report. The version is shown in the Lighthouse report header.

Pitfall 3: Optimizing FCP and Speed Index first because they are "easy"

FCP and Speed Index often improve as side effects of other work (faster server, optimized images). This can feel productive. But if TBT is 2,000 ms, fixing FCP from a sub score of 55 to 85 buys you 30 no 0.10 = 3 composite points. The same time spent on TBT could buy 20+ points. Do not mistake "easy to fix" for "high leverage."

Pitfall 4: Conflating sub score with the raw metric threshold colors

In the Lighthouse report, each metric shows a colored dot (green/amber/red) based on its raw value against a fixed threshold (e.g., LCP is green below 2,500 ms). That coloring reflects user experience thresholds, not contribution to the composite score. A metric can be in the green band (raw value is fine) while still dragging the score because its sub score is only 70 and it carries 25% weight. Read the sub score number, not just the color.

Pitfall 5: Using the score prediction to make commitments

The Scoring Calculator shows you what the score would be if the raw metric improved to your target, all else equal. In practice, engineering changes rarely move exactly one metric. Preloading the LCP image might also reduce FCP. Removing a blocking script will reduce TBT and often FCP. The predicted gain is a planning tool, not a contract. Commit to the engineering work, not the exact score delta.

Pitfall 6: Anchoring on 100 as the goal

A score of 100 requires all five metrics to land in the absolute top percentiles of real world HTTP Archive data. That is not a reasonable goal for most commercial sites, and obsessing over the gap between 92 and 100 consumes engineering effort that should go toward features. Use the Priority Score framework to find the highest leverage improvements and stop when the returns diminish. The lesson coming up on Lab vs Field will show you how to tell when a score improvement is actually reaching real users.

Terms used.

Sub score
The 0, 100 score Lighthouse assigns to a single metric after mapping its raw value through the log normal distribution curve. Not the same as the raw value or the color coded threshold indicator.

Weight
The fixed fraction assigned to each metric in the weighted sum formula. Weights are set by the Lighthouse team based on research and can change between major Lighthouse versions. As of v12: TBT 30%, LCP 25%, CLS 25%, FCP 10%, SI 10%.

Composite score (Performance score)
The final 0, 100 score shown at the top of a Lighthouse Performance report. Computed as the weighted sum of all five metric sub scores.

Log normal distribution
The mathematical curve used to convert a raw metric value into a sub score. Calibrated against HTTP Archive data so that top percentile real world performance maps to a sub score of 90+. Causes the curve to be steep in the middle and flat at the extremes, meaning identical raw value improvements yield different sub score gains depending on where on the curve you currently sit.

Priority Score (informal)
The shorthand formula used in this lesson to rank which metric improvement will deliver the most composite score gain. Higher is higher leverage. Not an official Lighthouse term, it is a planning heuristic.

Scoring Calculator
The official interactive tool at that lets you enter raw metric values and see the resulting composite score in real time, using the same math as Lighthouse itself.

HTTP Archive
A public dataset of crawled web page metrics, maintained by the Web Performance Working Group. Lighthouse uses it to calibrate the log normal curves and define what "fast" looks like relative to real world pages.

Long task
A JavaScript task on the main thread that takes longer than 50 ms. Each long task contributes to TBT. Eliminating long tasks is the primary engineering lever for improving TBT.

TBT (Total Blocking Time)
The sum of the "blocking" portions of all long tasks between First Contentful Paint and Time to Interactive. The highest weighted metric in the current Lighthouse scoring model (30%).

LCP (Largest Contentful Paint)
The time at which the largest image or text block visible in the viewport has finished rendering. Second highest weight (25%) and a Core Web Vital with a field measurement equivalent.

CLS (Cumulative Layout Shift)
A measure of visual instability: how much visible content unexpectedly shifts during load. Third highest weight (25%), measured as a unitless score rather than in milliseconds.

FCP (First Contentful Paint)
The time at which the first text or image is rendered. Weight: 10%.

Speed Index
A visual completeness metric: how quickly the page's visible content populates over time, derived from a video analysis model. Weight: 10%.

Going deeper.

Verify the current weights. Before making engineering decisions based on this lesson, visit the authoritative source: Lighthouse performance scoring, Chrome for Developers. The weights table there is updated whenever the Lighthouse team ships a major version.

Play with the calculator. Spend twenty minutes at dragging sliders on a real site you have access to. Intuition about the curve shape comes from hands on experimentation, not reading.

Understand what the metrics actually measure. The next rung, L04: Core Web Vitals and the Metric Set, connects each metric name to the physical page behavior it captures and explains why TBT is a lab proxy for INP (the real field signal for interactivity) rather than a direct measurement. Knowing what each metric is measuring is the prerequisite for knowing how to engineer its improvement.

DebugBear's metric documentation. DebugBear's Lighthouse performance score page includes a breakdown of how each metric's scoring curve behaves at different raw values, which is useful when you are trying to estimate how much raw value improvement is needed to reach a target sub score.

The HTTP Archive. If you are curious about the calibration data behind the curves, httparchive.org publishes the crawl data that Lighthouse uses to set the 50th and 90th percentile control points. Useful context, not required for day to day auditing.

Next lesson becomes L04: Core Web Vitals and the Metric Set, what each metric is actually measuring, which ones are lab proxies versus real field signals, and why that distinction will matter when you reach the Lab vs Field rung.


Part 8. Core Web Vitals And The Metric Set.

Core Web Vitals and the Metric Set.
Names map to harms: every metric name is shorthand for a specific moment where a real user can feel the page failing them.

Tier: Novice Lesson handle: Produce a one page reference table mapping each metric to (a) what it measures, (b) its current good/poor thresholds, (c) the top two root causes, and (d) whether it is lab, field, or both.

Intuition.

Imagine you are sitting in a movie theater waiting for a film to start. Several distinct bad experiences could ruin the evening, and they are not the same experience:
The screen stays black for thirty seconds before anything appears. (loading)
The film starts, then freezes for four seconds while the projector catches up. (responsiveness)
The opening title card shifts two inches to the left mid sentence because the projector recalibrated. (visual stability)

A performance score summarizes all of these into one number, but the underlying problems are completely different. Optimizing the projector's warm up speed does nothing if the freeze is caused by reel loading lag. You need names for each distinct problem before you can fix the right one.

That is exactly what the Lighthouse metric set gives you. Each metric is a precisely scoped measurement of one category of user facing harm. Some of those measurements are taken in a controlled lab environment (Lighthouse itself), some are gathered from real browsers in the field (the Chrome User Experience Report, CrUX), and some appear in both contexts under different names.

The subset of metrics that Google has designated as ranking signals, and which form the foundation of the "page experience" assessment, is called Core Web Vitals. As of mid 2026, Core Web Vitals consists of exactly three metrics: LCP, CLS, and INP. Lighthouse reports additional metrics (FCP, Speed Index, TBT, TTI) that matter for diagnosis but are not Core Web Vitals.

Understanding which metric is which, and what each one actually measures, is the prerequisite for every debugging and optimization conversation that follows.

What's actually happening.

The two measurement contexts.

Before walking through each metric, fix this distinction firmly in mind. It will appear again in L05, but you need a preview now because it determines how to read the table below.

Lab measurement is what Lighthouse does: a single synthetic page load, in a controlled environment, with a simulated network and CPU. The result is perfectly reproducible given the same inputs, but it is one hypothetical user under one set of conditions.

Field measurement is what CrUX does: aggregate real page loads from actual Chrome users, collected over a rolling 28 day window. It reflects the true distribution of conditions your users experience, but it only exists for pages with enough traffic, and you cannot control or replay the conditions.

Some metrics only make sense in the lab (you cannot define "total blocking time" meaningfully across millions of varied user sessions in aggregate). Some only make sense in the field (you cannot simulate the full distribution of interaction patterns in a synthetic load). A few are reported in both contexts but under different names, and the lab proxy is an approximation of the field truth, not the same thing.

The Core Web Vitals.

LCP, Largest Contentful Paint.

What it measures: The time from when the page navigation starts until the largest image or text block visible in the viewport is fully rendered. "Largest" is determined by element surface area at the moment it renders. Common candidates: hero images, above the fold blocks, video poster frames, background images loaded via CSS.

LCP answers the question: When did the main content arrive? It is the closest proxy the browser can compute for "the user can see what they came for."

Why it matters: A user who sees a blank or spinner only page for three seconds has a fundamentally different experience than one who sees the hero content in one second. LCP captures the moment the page stops feeling empty.

Measurement context: Both lab and field. Lighthouse measures it in a single synthetic run. CrUX aggregates it across real users.

Thresholds (check web.dev for the authoritative current values):
Good: ≤ 2,500 ms (2.5 s)
Needs improvement: 2,500 ms, 4,000 ms
Poor: 4,000 ms (4.0 s)

The "good" threshold at the 75th percentile means: at least 75% of your real users must load the LCP element within 2.5 seconds for the page to pass.

Top root causes:
Slow server or unprimed CDN. The HTML itself arrives late (high Time to First Byte), so the LCP element cannot even start loading. Fix: reduce TTFB via caching, CDN, or server side rendering.
Render blocking resources or unpreloaded LCP image. The browser discovers the LCP image late because a stylesheet or script is blocking the parser, or because the image URL is in CSS rather than HTML and therefore not discoverable during preload scanning. Fix: add for the LCP image; eliminate render blocking scripts above the fold.

CLS, Cumulative Layout Shift.

What it measures: The sum of all unexpected layout shift scores that occur during the entire lifespan of a page. A single shift score is computed as: impact fraction (how much of the viewport the element moved through) no distance fraction (how far it moved relative to the viewport). CLS accumulates these across all shifts that are not triggered by user input within 500 ms of the interaction.

CLS answers the question: Did the page move under the user's cursor? It is the only metric that measures visual stability rather than timing.

Why it matters: Layout shifts cause mis clicks, the user aims for a button, the page jumps, they tap an ad. They also cause reading interruption and a general feeling that the page is not in control of itself. The user harm is physical: they take the wrong action or lose their place.

Measurement context: Both lab and field. Lighthouse simulates a page load and captures shifts during load. CrUX captures shifts across the full session (not just load), which is why field CLS often differs from lab CLS.

Thresholds:
Good: ≤ 0.1
Needs improvement: 0.1, 0.25
Poor: 0.25

CLS is unitless, it is a score, not a duration.

Top root causes:
Images and iframes without explicit width/height attributes. The browser does not know how much space to reserve, so it collapses to zero, renders the image, then reflows. Fix: always set width and height attributes (or CSS ) on every image and iframe.

The browser now reserves a 1600 no 900 box the instant the tag is parsed, before the image bytes ever arrive, so nothing shifts when it loads.
Late injected content above existing content. Ads, cookie banners, and dynamically injected components that appear above the fold after the page has painted push existing content downward. Fix: reserve space with a fixed height placeholder before the content loads, or inject below the fold.

INP, Interaction to Next Paint.

What it measures: The latency of all user interactions during a page visit, clicks, taps, and keyboard input, measured from the moment the user acts to the moment the browser paints the next frame in response. INP takes the worst interaction (or near worst, with an outlier allowance for very long sessions) and reports that as the page's INP.

This is not a load time metric. It measures responsiveness throughout the entire page visit: a user clicking a filter button thirty seconds after load, opening a modal, submitting a form. INP captures all of it.

INP answers: When the user did something, how long did they wait to see anything change?

Why it matters: FID, the metric INP replaced in March 2024, measured only the input delay of the first interaction. A page could pass FID with a good first click but then freeze for a second every time the user opened a dropdown. INP closes that gap by aggregating all interactions, making it impossible to game with a fast first paint alone.

Measurement context: Field only (for Core Web Vitals purposes). INP requires real user interactions, you cannot synthetically replay a meaningful distribution of user gestures. Lighthouse reports a related lab metric (TBT) as a proxy; see the TBT section below for why they are correlated but not identical.

Thresholds:
Good: ≤ 200 ms
Needs improvement: 200 ms, 500 ms
Poor: 500 ms

Top root causes:
Long tasks on the main thread during interaction. JavaScript event handlers that run for more than 50 ms block the browser from painting. Fix: break up long tasks with or chunking; defer non critical work.
Excessive DOM size or forced synchronous layout in event handlers. Reading layout properties (e.g., offsetHeight) after a DOM mutation forces the browser to synchronously reflow before it can paint, adding hundreds of milliseconds. Fix: batch DOM reads before writes; use CSS transitions instead of JS driven layout reads.

The Lighthouse only metrics.

These metrics appear in Lighthouse's performance report and contribute to the overall score (see L03 for the weighted sum model), but they are not Core Web Vitals. They do not appear in CrUX, they are not ranking signals in their own right, and they are best understood as diagnostic instruments rather than outcome measurements.

FCP, First Contentful Paint.

What it measures: The time from navigation start until the browser renders the first pixel of text, image, canvas, or SVG. It is the earliest signal that something has appeared, not necessarily the main content.

Why it matters: A long FCP means the user is staring at a blank white screen. It is a leading indicator of a slow server or render blocking resources. FCP is earlier and cheaper to measure than LCP, and it often points at the same underlying problems.

Measurement context: Both lab (Lighthouse) and field (CrUX reports FCP as an additional metric, but it is not a Core Web Vital).

Thresholds (Lighthouse):
Good: ≤ 1,800 ms
Needs improvement: 1,800 ms, 3,000 ms
Poor: 3,000 ms

Top root causes:
Render blocking stylesheets and synchronous scripts in.
Slow TTFB (server response time), which delays the HTML from arriving at all.

Speed Index.

What it measures: How quickly the visible area of the page fills in during load, expressed in milliseconds. It is computed by analyzing a video of the page loading (Lighthouse literally captures frames) and integrating the area between a "fully loaded" line and the actual visual completeness curve. A page that fills in linearly gets a lower (better) score than one that shows nothing and then snaps complete all at once.

Why it matters: Speed Index rewards pages that progressively render, showing something useful early, rather than pages that batch everything and render at once. It is sensitive to above the fold loading strategy.

Measurement context: Lab only. The video frame analysis requires a controlled synthetic load; it has no field equivalent.

Thresholds (Lighthouse):
Good: ≤ 3,400 ms
Needs improvement: 3,400 ms, 5,800 ms
Poor: 5,800 ms

Top root causes:
Server side rendering disabled or deferred, the browser must execute JS before anything renders.
Large render blocking CSS that delays all paint until fully downloaded and parsed.

TBT, Total Blocking Time.

What it measures: The sum of the blocking portions of all long tasks that occur between FCP and TTI. A task is "long" if it exceeds 50 ms. The blocking portion is everything beyond the 50 ms threshold, so a 200 ms task contributes 150 ms to TBT, while a 40 ms task contributes 0 ms.

TBT is the most important lab metric for diagnosing main thread congestion. It answers: How much time during load was the main thread so busy that it could not respond to input?

The TBT, INP relationship (critical): TBT and INP are correlated because both reflect main thread load. A page with high TBT tends to have high INP, because the same long tasks that block input during load are usually symptoms of the same JavaScript architecture that blocks input during interaction. But they are not the same measurement. TBT is a load phase lab metric; INP is a session long field metric. You can improve TBT without moving INP (if your interactions have different hot paths than your load), and you can have good TBT but poor INP (if your long tasks occur after TTI, outside the TBT measurement window). Always verify INP in CrUX before claiming the problem is fixed.

Measurement context: Lab only. TBT is Lighthouse's proxy for the responsiveness dimension that INP covers in the field.

Thresholds (Lighthouse):
Good: ≤ 200 ms
Needs improvement: 200 ms, 600 ms
Poor: 600 ms

Top root causes:
Large JavaScript bundles parsed and executed synchronously on load.
Third party scripts (analytics, chat widgets, ad loaders) running on the main thread during page initialization.

TTI, Time to Interactive.

What it measures: The time from navigation start until the page is both visually complete (no more significant paints) and the main thread is quiet (no long tasks for at least 5 seconds). It is designed to mark the moment the page is "reliably interactive."

Why it matters (and why it's less prominent now): TTI was important when FID was the responsiveness Core Web Vital, because TBT and TTI together predicted FID well. Now that INP is the field signal, TTI is less central. It still matters in Lighthouse's weighted scoring (it contributes to the score calculation) and as a coarse sanity check, but it is rarely the first metric to optimize.

TTI is also known for being sensitive to noise, a single stray long task in the post load window can push it dramatically. This makes it less useful for trending and comparison.

Measurement context: Lab only.

Thresholds (Lighthouse):
Good: ≤ 3,800 ms
Needs improvement: 3,800 ms, 7,300 ms
Poor: 7,300 ms

Top root causes:
Heavy JavaScript that executes long after the visible content has loaded.
Third party scripts with deferred but still synchronous execution patterns.

The CWV subset relationship.

Core Web Vitals is a curated subset. Google has said publicly that it will evolve CWV over time, FID was replaced by INP in March 2024 as a more comprehensive responsiveness measure, and future metrics may be added or substituted. The criteria for inclusion are: the metric must reflect a real user facing harm, have reliable field measurement via CrUX, and have enough tooling support for developers to diagnose and fix issues.

Lighthouse reports more than just CWV because the additional metrics (FCP, Speed Index, TBT, TTI) are genuinely useful for diagnosis even if they are not ranking signals. Think of CWV as the health checkup your doctor bills you for, and the Lighthouse only metrics as the additional bloodwork that helps explain why a result came back abnormal.

The workflow (copy this).

Use this procedure when you open a Lighthouse report for the first time on any page:
Identify the CWV trio first. Find LCP, CLS, and INP in the report. Note which are red or orange. These are the ones that affect field rankings, prioritize understanding them before anything else.
Map each failing CWV to its harm category. LCP = loading. CLS = visual stability. INP = interaction responsiveness. Name the harm aloud: "Users are waiting too long for the main content to appear." This keeps you grounded in user experience rather than metric abstraction.
Check whether the CWV score is from lab or field. In Lighthouse alone, INP may not appear (it requires real interactions). PageSpeed Insights shows both lab and field data on the same page, the field data comes from CrUX. If they disagree significantly, trust field for "is this a real problem?" and lab for "where do I look?"
Read TBT as a proxy for INP trouble. If TBT is high (orange or red), that is a strong signal that main thread congestion is the INP culprit. Confirm in CrUX or with a real device interaction trace before committing to a fix.
Use FCP and Speed Index for load phase diagnosis. A slow FCP almost always means TTFB or render blocking resources. A high Speed Index with an acceptable FCP often means all content is loaded in a single burst rather than progressively.
Do not optimize TTI in isolation. TTI is noisy and no longer directly tied to a CWV. If TTI is high, check TBT and INP first, fixing those will typically improve TTI as a side effect.

Produce the artifact.

Fill in this reference table and keep it. The values below reflect the thresholds as documented on web.dev as of mid 2026; always verify against the current official docs before citing them formally.

Note on the 75th percentile rule for CWV: For a page to pass a Core Web Vital in field data, at least 75% of real user sessions must record a "good" score for that metric. All three CWV (LCP, CLS, INP) must pass for the page to receive an overall "good" CWV assessment.

Pitfalls.

Pitfall 1: Treating TBT as INP.

The mistake: "My TBT is green, so my INP is fine."

The fix: TBT measures main thread blocking during load, specifically between FCP and TTI. INP measures all interactions across the full session. A React app that hydrates quickly (low TBT) but runs expensive re renders on every state update can have excellent TBT and terrible INP. Always check INP in CrUX or via the library before closing the responsiveness investigation.

Pitfall 2: Conflating FCP and LCP.

The mistake: "FCP is fast, so loading is fine."

The fix: FCP fires on the first pixel of anything, it could be a one word navigation link rendered before the hero image. LCP is the largest element, which is typically the thing the user came to see. A page can have FCP at 0.8 s and LCP at 5 s if a large unoptimized hero image loads late. Both metrics matter, but LCP is the one that reflects "did the main content arrive?"

Pitfall 3: Using lab LCP as a field claim.

The mistake: "Lighthouse shows LCP at 1.8 s, so our LCP is 1.8 s."

The fix: Lighthouse runs on one simulated device under one throttling condition. Real users have different devices, network conditions, geographic distances from your servers, and browser extensions. The field 75th percentile LCP from CrUX is the number that matters for rankings and for actual user experience. Lab LCP is a diagnostic hypothesis. The distinction is the full subject of L05.

Pitfall 4: Ignoring CLS during interaction.

The mistake: Running Lighthouse and seeing CLS = 0.0, concluding visual stability is fine.

The fix: Lighthouse captures layout shifts during the synthetic page load. Shifts triggered by user interaction, opening an accordion, clicking a filter that reflows content, happen after load and may not appear in the lab score. CrUX CLS covers the full session, which is why field CLS sometimes surfaces problems that lab misses entirely. If users are complaining about content jumping, check field CLS and reproduce with real interaction.

Pitfall 5: Optimizing a non CWV metric thinking it affects rankings.

The mistake: "We need to fix our Speed Index to improve SEO."

The fix: Speed Index is a Lighthouse internal diagnostic metric. It affects the Lighthouse performance score, but it is not a Google Search ranking signal. Core Web Vitals (LCP, CLS, INP) are the ranking signals. Speed Index is useful for understanding why LCP might be slow, but optimizing Speed Index in isolation, without moving LCP, CLS, or INP in the field, will not change your search ranking.

Pitfall 6: Misreading the CLS unit.

The mistake: "Our CLS is 0.15 ms" (or other time unit confusion).

The fix: CLS is dimensionless. It is a score derived from geometric proportions of the viewport, not a time measurement. The "good" threshold of 0.1 is just 0.1, no unit. A CLS of 0.25 means roughly 25% of the viewport area shifted through 100% of the viewport height (or some equivalent combination). Treating it as milliseconds leads to misinterpretation of severity.

Terms used.

Core Web Vitals (CWV): The subset of web performance metrics that Google designates as ranking signals and page experience indicators. As of 2024 onward: LCP, CLS, INP.

LCP (Largest Contentful Paint): The render time of the largest visible image or text block in the viewport, measured from navigation start.

CLS (Cumulative Layout Shift): The sum of all unexpected layout shift scores during the page's lifetime. Each shift score = impact fraction no distance fraction.

INP (Interaction to Next Paint): The latency of the worst (or near worst) user interaction during a page visit, measured from input to next paint. Replaced FID as a CWV in March 2024.

FID (First Input Delay): INP's predecessor metric. Measured only the input delay of the first user interaction. Deprecated March 2024.

FCP (First Contentful Paint): Time until the browser renders the first pixel of text, image, canvas, or SVG. Not a CWV, but a Lighthouse score component and CrUX diagnostic metric.

Speed Index: A Lighthouse internal metric computed from video frame analysis of how quickly the visible area fills in during load. Lab only.

TBT (Total Blocking Time): The sum of blocking portions (beyond 50 ms) of all long tasks between FCP and TTI. Lab only. The closest lab proxy for INP.

TTI (Time to Interactive): The time until the page is visually stable and the main thread is quiet for at least 5 consecutive seconds. Lab only.

Long task: Any main thread task that takes longer than 50 ms. Long tasks block the browser from responding to input.

75th percentile rule: CWV pass/fail is assessed at the 75th percentile of field sessions. Passing means 75% of real users experience a "good" score.

CrUX (Chrome User Experience Report): Google's dataset of real world performance metrics aggregated from opted in Chrome users. The source of field data in PageSpeed Insights and the basis for CWV ranking assessments.

Impact fraction: In CLS calculation, the percentage of the viewport area that a shifted element occupied in its combined before and after positions.

Distance fraction: In CLS calculation, the maximum distance any shifted element moved, expressed as a proportion of the viewport dimension.

Going deeper.

Verify thresholds against the source. The numbers in this lesson reflect web.dev documentation as of mid 2026, but Google has updated thresholds before (INP replaced FID in March 2024; threshold definitions have been refined). Before citing any threshold in a technical report or CI gate, read the current web.dev articles for each metric directly.

Study the INP anatomy in detail. INP has three internal phases: input delay (time from interaction until the event handler starts), processing time (the event handler itself), and presentation delay (time from handler completion to next paint). Understanding which phase is dominant in your INP breakdown determines the fix, they have completely different root causes and solutions.

Next rung, L05: Lab vs Field, The CrUX Divergence. This lesson introduced the lab/field distinction as a property of each metric. L05 makes it the central subject: why lab and field numbers routinely disagree, which one to trust for which decision, and how to use CrUX data to confirm or refute what Lighthouse is telling you. The single most important professional habit in web performance work lives in that lesson.


Part 9. Lab Versus Field The Crux Divergence.

Lab vs Field, The CrUX Divergence.
The pivotal distinction: lab is a controlled hypothesis about performance; field is ground truth about what real users experienced.

Tier: Intermediate Lesson handle: Pull CrUX field CWV alongside a lab run for a real site, diagnose the single biggest gap, and name its likely cause.

Intuition.

Imagine you are a chef testing a new recipe. You cook it in your own kitchen, at home, with your own equipment, at your own pace, with ingredients you personally selected. The dish is perfect. You declare it ready.

Then the recipe goes out to a hundred households. Some have broken ovens. Some misread the instructions. Some are cooking at altitude. Some ran out of the right spice and substituted something similar. Some started cooking exhausted at midnight. A handful get the dish exactly as you intended. Most get something different, better or worse, but different. The dish your testers describe bears only a passing resemblance to what the hundred households actually ate.

Lighthouse is your home kitchen. CrUX is the hundred households.

The lab test, a single synthetic page load run on a controlled machine, with a known network throttle, a cold empty cache, and zero real user interaction, is the most honest instrument you have for understanding what is happening mechanically on your page. It isolates variables. It is reproducible (within a run; more on variance in L06). It tells you why.

But it cannot tell you whether real users are hurting. For that, you need the Chrome UX Report, CrUX, which aggregates the actual Core Web Vitals measurements from real Chrome users visiting real pages, across real device diversity, real network conditions, and real interaction patterns, over a rolling 28 day window. CrUX is the ground truth of user experience.

The divergence between these two sources is not a bug. It is the entire point. Understanding the gap, and knowing which source to trust for which question, is what separates a performance engineer from a score chaser.

What's actually happening.

The lab run: a controlled hypothesis.

When Lighthouse runs, whether from the Chrome DevTools panel, PageSpeed Insights, the CLI, or LHCI, it loads your page exactly once in a known, reproducible context:
Device emulation, not a real device. A mid range mobile profile is simulated via CPU throttling (slowing the main thread) and network throttling (capping bandwidth and adding latency). The emulation is calibrated to approximate real world median mobile hardware as of a given Lighthouse version, but it is a mathematical approximation, not a physical device.
Empty cache. The browser starts with no cached assets, no cookies (unless you pre configure them), and no service worker state. This models a first visit, which is the worst case, but many of your real users are returning visitors with warm caches.
No real interaction. Lighthouse loads the page and observes what happens during load. It does not click, scroll, or type. This means INP, Interaction to Next Paint, the Core Web Vital that measures responsiveness to real user input, cannot be measured in the lab. Lighthouse instead reports Total Blocking Time (TBT) as a lab proxy: TBT measures the total time the main thread is blocked during load, which correlates with INP because a blocked thread cannot respond to clicks. But TBT is a proxy, not the real signal.
One URL, one run, one data point. The result is a single observation. A single observation is not a distribution.

What the lab gives you is an extraordinarily useful, deeply detailed snapshot of a single controlled load. It surfaces the waterfall, the render blocking resources, the image decode costs, the script parse times. It tells you where the waste is and gives you estimated savings. It is indispensable for diagnosis. It is not evidence about user experience.

Field data: what actually happened.

The Chrome UX Report (CrUX) is a dataset maintained by Google that aggregates real performance measurements from Chrome users who have opted into syncing their browser history and usage statistics. When a real Chrome user on a real device visits your page, Chrome may record the Core Web Vitals for that visit and contribute it (anonymized and aggregated) to CrUX.

Key structural facts about CrUX:

Rolling 28 day window. CrUX data is not instantaneous. At any moment, the dataset represents the last 28 days of Chrome user visits to your page. A fix you deployed today will not fully appear in CrUX for up to 28 days, because old visits dilute the new signal. (The window is rolling: new data enters daily and old data drops off, so improvements become visible gradually, roughly a quarter of the window reflects post fix data by day 7, and half by day 14.)

75th percentile assessment. CrUX does not report the average or the median. Google assesses whether a page passes Core Web Vitals at the 75th percentile, meaning 75% of real Chrome user visits must meet the "Good" threshold for a metric to be considered passing. This is a deliberately conservative choice: you are not just optimizing for your best users, you are being held accountable to near worst case experiences.

Three Core Web Vitals, all must pass. LCP must be under 2.5 seconds, INP must be under 200 milliseconds, and CLS must be under 0.1, all at the 75th percentile. One failing metric fails the entire CWV assessment, regardless of how well the others score.

Origin level vs. URL level data. CrUX can report data at two granularities. Origin level data aggregates all visits to an entire domain  into a single distribution. URL level data isolates a specific page. URL level data requires that individual page to receive enough Chrome traffic to meet CrUX's popularity threshold, the exact threshold is not publicly disclosed by Google, but URL level data tends to become available only for pages with meaningful traffic (on the order of thousands of monthly visits; check current CrUX documentation for the official guidance). Low traffic pages typically only have origin level data, which can mask severe per page problems.

Eligibility criteria. A page or origin is included in CrUX only if it is publicly discoverable (indexable) and meets the traffic threshold. Private pages, pages behind authentication walls, and low traffic pages are excluded entirely. If PSI shows "no field data available," this is why.

Where you access each type.

PageSpeed Insights (PSI) is the one surface that shows you both side by side. The top of a PSI report shows the CrUX field data for that URL (or origin, if URL data is unavailable). Below it is the Lighthouse lab report with the full diagnostic suite. This juxtaposition is intentional, Google wants you to compare them. PSI is the fastest way to spot a divergence.

The CrUX API  lets you query field data programmatically for any URL or origin, at both granularities, and returns the full distribution across "good," "needs improvement," and "poor" bands. It is rate limited and requires a Google Cloud API key; check current documentation for the precise rate limits. A response for a single metric looks like this:

CrUX Vis (cruxvis.withgoogle.com) is Google's newer experimental visualization tool built on the CrUX History API. It replaced the older CrUX Dashboard (which Google retired in late 2025). CrUX Vis lets you visualize a URL or origin's Core Web Vitals trend over time with weekly granularity, which is useful for confirming that a fix is moving the field metric in the right direction.

Search Console shows CrUX data aggregated across your entire property and groups URLs by status (Good / Needs Improvement / Poor) so you can triage which page clusters are failing CWV in the field.

The Lighthouse CLI and LHCI are lab only. They do not query CrUX and have no visibility into field data. Always remember: a green CI pipeline is a green lab hypothesis, not a user experience guarantee.

Why the gap exists.

The lab field gap has several distinct structural causes, each worth understanding because each points to a different type of fix:

1. Device diversity. Your lab run uses one simulated device profile, typically modeled on a mid range Android phone. Your real users are on a spectrum from low end Android phones with 1 GB of RAM and a weak CPU to modern iPhones to desktop machines. CrUX captures all of them. A page that loads well on a mid range emulated device can fail catastrophically on a low end phone because the CPU throttle in the lab is a mathematical approximation, not the worst case your users actually face.

2. Network variance. Lighthouse throttles to a fixed simulated network profile. Real users are on 4G, 3G, WiFi, corporate proxies, satellite connections, and everything in between, and their networks vary moment to moment. CrUX reflects that full distribution. A page that loads in 1.8 s on simulated 4G may load in 5 s on a 3G connection that 20% of your users are actually on.

3. Cache state. The lab always runs cold, empty cache, no cached assets. Many of your real users are returning visitors. They already have your fonts, your framework JS, and your hero image cached. Their LCP fires faster than your cold cache lab run would ever suggest. This causes a counterintuitive situation: field LCP can be better than lab LCP, especially for sites with effective caching and a large base of returning users. The inverse is also possible, a CDN miss on a rarely visited URL can make field data worse than lab data.

4. Real interactions (INP). The lab never clicks, taps, or scrolls. INP, which replaced FID as a Core Web Vital in March 2024, measures the latency from a real user interaction (click, keypress, or tap) to the next visual frame. Lab tools literally cannot measure it, because there are no real interactions. TBT is the best available lab proxy for INP, but the correlation is imperfect. A page can have low TBT and still have a terrible INP if, for example, a heavy event handler fires synchronously during a click on a dropdown that opens after page load, an interaction pattern Lighthouse never runs.

5. Content personalization and A/B testing. Lighthouse loads the page as an unauthenticated first time visitor and may see a different variant of the page than your real users do. Authenticated content, A/B test branches, geolocation dependent content, and session dependent JavaScript can all cause the page your users see to be structurally different from the page Lighthouse audits.

6. Third party behavior. Third party scripts, ad networks, chat widgets, analytics, A/B testing platforms, often behave differently in synthetic environments than in production. They may detect the bot like access pattern and serve a stripped down response, or they may fail entirely (which can paradoxically make the lab run faster than real user experience). CrUX captures the full cost of every third party that fires in a real user session.

7. Geographic distribution. Lighthouse runs from one location (or wherever your CI runner is). Your real users are distributed geographically. If your CDN has poor coverage in a region where 30% of your users are located, their experience will degrade, and CrUX will capture it. The lab, running from a US data center, will not.

The correct epistemic posture.

Trust CrUX to answer: Are real users hurting right now?

Trust lab data to answer: Why is the page slow, and what should I change?

Never use a lab score to make a claim about user experience. Never say "we fixed performance" based on a Lighthouse score improvement unless field data confirms it. The lab score is a leading indicator at best, and a misleading one at worst. A site can have a Lighthouse Performance score of 100 and fail all three Core Web Vitals in CrUX. This is not hypothetical, research on HTTP Archive data has found roughly half of pages with a perfect Lighthouse score fail the real world CWV assessment. The lab and the field are measuring different things.

The workflow (copy this).

This is the step by step procedure for performing a lab vs field diagnosis on a real page.

Step 1, Choose your target page.
Pick a moderately trafficked public page on a site you control or can access. Homepage is fine. A product detail page or landing page is even better because they tend to have divergent metrics (more third party load, more personalization). Make sure the page is publicly indexable.

Step 2, Pull field data from PSI.
Open and enter the URL. Wait for the report to load. If CrUX field data is available, you will see it at the top under "Discover what your real users are experiencing." Record:
The overall CWV assessment (Pass / Fail)
The 75th percentile value for each of LCP, INP, and CLS
Whether you are seeing URL level or origin level data (PSI labels this)
The device split (mobile vs. desktop, PSI defaults to mobile; always check both)

If PSI shows no field data for the URL, it may fall back to origin level. Note which you got.

Step 3, Run a fresh lab audit from PSI.
On the same PSI page, scroll past the field data section to the Lighthouse lab results. Record:
The Performance score
The lab values for LCP, TBT (lab proxy for INP), and CLS
Any "Opportunities" flagged (the estimated savings section)

Step 4, Identify the biggest gap.
Compare each metric's lab value against its field value. Look for the largest absolute or proportional divergence. Common patterns:
Field LCP Lab LCP becomes suspect real device CPU/network conditions, cache variance, or a third party blocking the LCP element in real sessions
Field INP is failing, TBT is fine becomes suspect a post load interaction pattern the lab never runs; look for heavy click handlers, synchronous layout recalculation during interactions, or third party script contention
Field CLS Lab CLS becomes suspect dynamically injected content (ad slots, cookie banners, font swap FOIT) that only appears in real sessions
Lab LCP Field LCP becomes field data may reflect a warm cache population of returning users; or the lab throttle is more aggressive than your median user's actual network

Decision path for diagnosing the biggest lab vs field gap (Step 4).

Step 5, Form a hypothesis.
Based on the gap pattern, write one sentence naming the most likely structural cause. (Example: "Field INP is failing at 340 ms despite a low TBT of 180 ms, suggesting a heavy click handler fires on an accordion element that only appears after the hero section resolves, the lab never clicks it.") Do not fix anything yet. You are diagnosing.

Step 6, Optionally corroborate with CrUX Vis.
Open cruxvis.withgoogle.com, enter the same URL, and look at the 28 day trend for the failing metric. This tells you whether the gap is new (a regression) or chronic (a structural issue). A sudden worsening that correlates with a deploy date is a regression. A persistent gap is a design problem.

Step 7, Document your diagnosis.
Fill in the artifact template below. This is the deliverable.

Produce the artifact.

The output of this lesson is a written lab vs field diagnosis. Here is the skeleton; fill it in with real data from your chosen site.

Work through this template honestly. The most valuable output is a specific, nameable hypothesis, not a vague "performance is slow on mobile."

Pitfalls.

Pitfall 1: Treating the lab score as the user experience claim.

The mistake: "We pushed optimizations and our Lighthouse score went from 67 to 89, performance is fixed."

Why it is wrong: The Lighthouse score is a weighted composite of six lab metrics run in a simulated environment. It has no direct relationship to whether the 75th percentile of your real users' experiences improved. A score jump of 22 points might correspond to zero improvement in CrUX (if the bottleneck is post load interaction, for example), or it might even hide a regression (if the optimized path is the lab only first visit path but you made caching worse for returning users).

The fix: Every performance claim must be grounded in field data. Use the lab to diagnose and to build hypotheses. Use CrUX (via PSI, CrUX Vis, or Search Console) to confirm whether real users improved.

Pitfall 2: Comparing PSI runs on different devices.

The mistake: Running PSI with the Mobile tab active, noticing the field data shows a big CLS, then switching to Desktop and claiming "the CLS is fine."

Why it is wrong: CrUX separates phone and desktop experiences into distinct populations. A CLS problem on mobile is a mobile user problem. Switching to the desktop view does not fix the mobile user's experience; it shows you a different population. Most real world CWV failures are on mobile, because that is where device and network conditions diverge most from the lab's simulated profile.

The fix: Always audit both device types separately and track them separately. If mobile traffic is 60% of your sessions, mobile field data is your primary signal.

Pitfall 3: Assuming origin level data represents the page you care about.

The mistake: A marketing team runs PSI on and sees a CWV Pass at the origin level. They conclude all pages are fine. The checkout page, is actually failing INP at 600 ms.

Why it is wrong: Origin level CrUX aggregates every visit across every page on the domain into one distribution. A fast homepage can mask a catastrophic checkout experience. URL level data is far more actionable for diagnosing specific pages, but it requires enough traffic to appear.

The fix: Always try to get URL level data for the pages that matter most to your business (checkout, product pages, lead capture forms). If URL level data is unavailable, use lab tools to audit those pages directly and treat the lab results as your only available signal for that URL, knowing they are not field data.

Pitfall 4: Diagnosing INP with only lab tools.

The mistake: "Our TBT is 180 ms, which is under 200 ms, our INP should be fine."

Why it is wrong: TBT and INP measure different things. TBT is the total main thread blocking time during page load, which is a reasonable proxy for INP during load. But INP captures every interaction throughout the entire page lifetime, clicks after hydration, interactions with dynamically loaded components, keystrokes in search boxes that appear after a user scrolls. A page can have excellent TBT and terrible INP if the heavy work happens in event handlers that fire after load.

The fix: INP is a field only metric. Check the CrUX INP value in PSI or the CrUX API directly. If field INP is poor despite good TBT, the problem is a post load interaction. Use browser profiling tools (the Performance panel in Chrome DevTools, with real interactions recorded in a real session) to find the long task triggered by the problematic click or keystroke, not a lab run.

Pitfall 5: Forgetting the 28 day lag.

The mistake: Deploying a fix on Monday and checking PSI on Tuesday, seeing no improvement in field data, concluding the fix did not work.

Why it is wrong: CrUX operates on a rolling 28 day window. One day after a fix, roughly 1/28th of the window reflects post fix visits. The distribution barely moves. You will not see meaningful signal in field data for 7, 14 days, and the full picture takes 28 days.

The fix: After deploying a fix, check CrUX Vis (which has weekly granularity) 7 days later for a directional signal, and treat the 28 day mark as the authoritative confirmation. Use the lab in the immediate post deploy window to confirm the fix did what you expected mechanically.

Pitfall 6: Comparing field data to a competitor's lab score.

The mistake: "Their Lighthouse score is 95 and ours is 72, we are underperforming them."

Why it is wrong: You are comparing their controlled single run lab result to your own, while both of you have real user experiences that may look entirely different from the lab run. Competitor lab scores are meaningless as competitive benchmarks because you do not know their device emulation settings, their caching state, their server location relative to the CI runner, or whether they have a wildly different user population.

The fix: Compare field data to field data. If you want to benchmark against a competitor, pull their CrUX data via PSI (if their pages are publicly indexed) and compare the 75th percentile field values. That is an apples to apples comparison. Lab vs lab is tolerable if you use identical run conditions, but it is still a hypothesis, not a user experience claim.

Pitfall 7: Ignoring the "no field data available" case.

The mistake: PSI returns "no field data available" for a URL, and the team decides there is no performance problem because "there is nothing to see."

Why it is wrong: "No field data" means CrUX has insufficient data for that URL, either because the page is too new, too low traffic, or not publicly indexable. It does not mean the page is fast. It means Google cannot tell you whether real users are hurting, because there are not enough data points. For a brand new product page, this is the normal state before launch.

The fix: For low traffic or new pages, fall back to lab data as your primary signal, while acknowledging explicitly that you do not have field confirmation. Set up monitoring (via the CrUX API or an RUM tool) so you will capture field data as traffic grows.

A worked example: diagnosing a real divergence.

To make this concrete, here is a representative diagnosis using a pattern that appears frequently in the wild (not a live audit, but reflecting real behaviors you will encounter).

Site: A media publisher with a moderate traffic volume.

PSI mobile, URL level data available:

Overall CWV: Fail (both LCP and INP are failing in the field).

Gap analysis:

LCP shows the largest absolute gap, 5.2 s in the field vs 2.7 s in the lab, a 2.5 second divergence. For a media publisher, the most common causes of a field LCP that is far worse than lab LCP are:
Third party ad slots blocking the LCP element. The hero image or article thumbnail is the LCP candidate, but a synchronous ad script (loaded before the image) blocks the render thread in real sessions. In the lab, the ad network either does not respond (because it detects synthetic traffic) or is simulated away, so the lab LCP reflects the clean load without ad contention.
Network conditions on real devices. A mobile user on a congested 4G network in a rural area will experience significantly slower image loads than the simulated network profile.
A large, un optimized hero image served to real users that the lab happens to load quickly due to server location. The lab runner may be geographically close to the origin server; real users may be distributed across regions with inconsistent CDN coverage.

The INP divergence is also significant. A TBT of 190 ms suggests the main thread is not severely blocked during load. The field INP of 430 ms suggests a post load interaction is the problem. For a media publisher, the culprit is often a comment section component or a social sharing widget that registers heavy synchronous event listeners and fires them on the first user click, an interaction that never happens in the lab.

Hypothesis:

"Field LCP is 2.5 s worse than lab LCP, most likely due to a third party ad script that fires synchronously in real sessions but is suppressed in synthetic traffic, delaying the hero image. Field INP is failing at 430 ms while TBT suggests the load phase is acceptable; the likely cause is a post load click handler (comment toggle or share widget) that blocks the main thread for 400+ ms, never triggered by the lab."

What to do next:
For the LCP gap: Load the page in Chrome DevTools with the Network panel filtered to third party origins. Identify which requests fire before the LCP image request and are on the critical path. Look specifically for ad scripts with document.write or synchronous XHR.
For the INP gap: Open DevTools Performance panel, start a recording, interact with the most common first click targets (article body, share button, comment section), and look for long tasks triggered by those clicks. The main thread flame chart will show exactly which function is blocking the response.
In the field: After deploying fixes, check CrUX Vis in 7 days for a directional improvement, and in 28 days for confirmation.

Terms used.

CrUX (Chrome UX Report)
Google's dataset of real Core Web Vitals measurements collected from opted in Chrome users. Aggregated at the origin or URL level over a rolling 28 day window, assessed at the 75th percentile. The authoritative source for field data.

Field data
Performance measurements collected from real users in real conditions, variable devices, networks, cache states, and interaction patterns. CrUX is the primary public source of field data for the web.

Lab data
Performance measurements collected from a single controlled synthetic page load, fixed emulated device, fixed throttled network, empty cache, no real user interaction. Lighthouse produces lab data. Useful for diagnosis; not a substitute for field data.

75th percentile
The value at or below which 75% of the measured sessions fall. CrUX uses the 75th percentile for CWV assessment, meaning a metric only "passes" if 75% of real users meet the "Good" threshold, not just the average user.

Rolling 28 day window
CrUX aggregates the last 28 days of Chrome user visits at any given moment. New data enters daily; old data drops off daily. A fix deployed today will take up to 28 days to fully appear in the CrUX distribution.

Origin level data
CrUX data aggregated across all pages of a domain (e.g., all of ). Available for any domain with sufficient traffic. Masks per page variation.

URL level data
CrUX data for a specific page URL. Requires that individual URL to meet the traffic eligibility threshold (not publicly specified; check current CrUX documentation). More actionable than origin level for diagnosing specific page issues.

INP (Interaction to Next Paint)
The Core Web Vital that measures the latency from a real user interaction (click, keypress, or tap) to the next visual update. A field only metric, cannot be measured in the lab because there are no real interactions. "Good" threshold is under 200 ms.

TBT (Total Blocking Time)
A lab metric that measures the total time the main thread is blocked during page load. Used as the closest available lab proxy for INP. Does not capture post load interaction latency. Accounts for 30% of the Lighthouse Performance score.

PSI (PageSpeed Insights)
Google's web tool at pagespeed.web.dev that shows both CrUX field data and Lighthouse lab data for a given URL, the primary surface for side by side lab vs field comparison.

CrUX Vis
Google's experimental visualization tool at cruxvis.withgoogle.com that displays CrUX History API data (weekly granularity) for a URL or origin over time. Replaced the deprecated CrUX Dashboard (retired late 2025).

CrUX API
Google's programmatic API for querying CrUX field data for any URL or origin. Requires a Google Cloud API key. Check current documentation for rate limits and pricing.

Popularity threshold
The minimum traffic level a URL or origin must receive to be included in CrUX. Google does not publish the exact threshold. Pages below it appear as "no field data available" in PSI.

Going deeper.

The next rung, L06: Throttling, Variance, and Reproducibility, stays inside the lab but addresses a different trust problem: even within a single controlled environment, two runs of the same page can produce meaningfully different scores. The lesson that a single run is noise is the natural complement to this one: once you understand that lab results are hypotheses about controlled conditions (L05), you need to also understand that those hypotheses require multiple observations to be reliable (L06).

To go deeper on the field side:
CrUX methodology docs, the authoritative source for eligibility criteria, data collection details, and dimension breakdowns.
web.dev/articles/vitals, the canonical descriptions of each Core Web Vital with current thresholds.
Search Console Core Web Vitals report, the best surface for understanding which clusters of pages on your site are failing in the field, before diving into per URL PSI audits.
RUM (Real User Monitoring), if you need field data at higher resolution than CrUX provides (per session, per segment, authenticated users), a RUM tool (web vitals.js + your own analytics pipeline, or a commercial RUM product) is the next step. CrUX is a sampled public dataset; RUM is your private first party telemetry.

The key habit to form now: every time you open a Lighthouse report, also open PSI and check whether field data is available. If it is, look at the field numbers first, they are the answer to "are users hurting?", and treat the lab as the explanation of why.


Part 10. Throttling Variance And Reproducibility.

Throttling, Variance, and Reproducibility.
A single run is noise: the only honest Lighthouse number is the median of several runs under a known throttling mode.

Tier: Intermediate Lesson handle: Run the same URL 5 times under simulated throttling, compute the median and spread, then run once with applied throttling and write up which is more reproducible and why simulated is the default.

Intuition.

Imagine you want to time how long it takes to drive from your house to the airport. You do one drive and record 38 minutes. Is that number reliable? Probably not, there was a green light at the big intersection, you hit no school traffic, and your car happened to be warmed up. The next day you do the same drive and get 51 minutes. Which number should you report to a friend who needs to catch a flight?

Neither alone. You'd want to drive it several times, at the same time of day, with the same passenger load, using the same route, and take the middle result. You'd also want to be explicit about conditions: "38 minutes on a Sunday morning" is a different claim than "44 minutes on a Tuesday at 8 a.m."

Lighthouse numbers work exactly the same way. The score you see on a single run is a sample from a distribution, not a fixed truth. The throttling mode is the "time of day and route" you need to declare. And if you don't take a median of multiple runs, you are reporting the performance equivalent of your lucky Sunday morning drive.

This lesson turns that instinct into a concrete, repeatable practice.

What's Actually Happening.

The three throttling modes.

Lighthouse offers three distinct approaches to simulating a slower network and device, and choosing between them is not cosmetic, it changes both the numbers you get and how stable those numbers are.
Simulated throttling (the default).

When you run Lighthouse from the CLI without flags, from DevTools with the "Simulated" checkbox ticked, or from PageSpeed Insights, you are using simulated throttling. Here is what actually happens:
Chrome loads the page at full speed, no artificial network cap, no CPU slowdown, while Lighthouse records a detailed network and execution trace.
Lighthouse hands that trace to an internal model called Lantern. Lantern replays the dependency graph of every network request and every CPU task, then mathematically re times each one as if the network had the target RTT and throughput, and as if the CPU were running at the throttled speed.
The metrics (LCP, TBT, etc.) are computed from this re timed simulation, not from the real browser timeline.

The default throttling targets emulate a mid tier mobile device on a slow 4G connection. The exact parameters are documented in the Lighthouse source  and include target values for request latency, download throughput, upload throughput, and a CPU slowdown multiplier, the same settings object Lantern reads when it re times the trace:

Check current docs for exact figures, they have been revised between major versions, and PageSpeed Insights adjusted its own defaults in December 2024 (the PSI CPU multiplier was lowered from 4x to approximately 1.2x to better reflect the real world CPU performance of the machines PSI runs on; Lighthouse CLI itself still defaults to 4x as of this writing). The important point is that the multiplier is applied to the duration of CPU task nodes in the trace, not by throttling the OS scheduler.

Because the real page load runs at full speed, simulated throttling is fast (typically 15, 20 seconds total versus 45+ for a fully throttled run) and highly deterministic, the same trace, put through the same model, produces the same answer. That determinism is why it's the default. The cost is modeling error: Lantern cannot perfectly replicate every browser behavior under real network pressure, so the absolute numbers diverge from a true slow network experience.
Applied throttling (also called DevTools throttling).

When you uncheck "Simulated" in the DevTools Audits panel, or pass on the CLI, Lighthouse switches to applied throttling. Now:
Chrome actually applies network conditions through DevTools Protocol, packets are delayed, bandwidth is capped, and the CPU is actually slowed using Chrome's profiling hooks.
The page load plays out under those real constraints. The recorded timeline reflects the true slow experience.
Metrics are read directly from the real timeline, not from a model.

Applied throttling gives you numbers that are closer to what a real device on a real slow network would see. However, it introduces every source of real world noise: OS scheduler jitter, garbage collection timing, background process interference, DNS lookup variance, TCP slow start randomness. The result is higher run to run variance. A single applied throttling run is more realistic in character but less reproducible in practice than a simulated run.
No throttling (packet sniffers, internal tools).

Passing tells Lighthouse to take the throttling parameters from whatever DevTools session is already active, including no throttling at all. This mode is primarily for specialized tooling (like WebPageTest's custom integrations) where the caller manages the network condition externally. For everyday auditing it should be avoided; the numbers are only meaningful if you know exactly what network state the browser was in.

CPU and network multipliers as first class variables.

Think of the CPU multiplier and the network target as axes on a graph, not incidental configuration. When you change the multiplier from 4x to 1x, you are not tweaking a dial, you are measuring a completely different device class. A score of 72 at 4x and 91 at 1x are both correct, for different targets.

This is why every Lighthouse number you share needs a throttling declaration attached. "Our performance score is 80" is incomplete. "Our performance score is 80 under simulated throttling targeting a mid tier mobile device with a 4x CPU multiplier" is a measurement.

Sources of run to run variance.

Even under simulated throttling, the most deterministic mode, you will see variation between runs. Understanding why lets you know what to control and what to accept.

Server side non determinism. If your server returns different HTML payloads between requests (A/B tests, ad campaigns, personalization logic, session dependent content), Lighthouse will trace different pages. The variance is real and intentional, the page genuinely varies. Lighthouse cannot fix this; you can only decide whether to measure the variant averaged experience or lock the test to a specific variant.

Third party timing. Analytics scripts, chat widgets, social embeds, and ad networks are fetched from external servers with their own latency distributions. Even under simulated throttling, the initial fast load trace includes these requests arriving at different times. A third party that happens to be slow during one run will delay a parser blocking or render blocking moment, shifting LCP or TBT.

JavaScript non determinism. Timers, in JS code, requestAnimationFrame callbacks, and microtask scheduling all have wall clock dependence. A long task that runs 48 ms in one trace might run 52 ms in the next because a timer fired at a slightly different moment. TBT is particularly sensitive to this, since it sums the "over 50 ms" portions of all long tasks.

Chrome browser state. Even with a clean profile, Chrome's V8 engine uses tiered compilation, a function can run interpreted on the first call and JIT compiled on the second. Across multiple Lighthouse runs in the same process, you may catch a page's JS being compiled for the first time in one run and executed from the JIT cache in a later one. Lighthouse mitigates this with a fresh browser context per run, but it cannot eliminate all compiler state effects.

Machine contention. Anything else running on the machine competes for CPU time, I/O bandwidth, and memory. A brief antivirus scan, a background software update, a Slack notification that triggers a JS repaint in another tab, all of these inject noise. On a developer laptop this is chronic; on a CI runner it can be dramatic and unpredictable because CI machines are typically shared (multi tenant) and your job may run on the same hardware core as a dozen other tenants' jobs.

Warm vs. cold cache. Lighthouse always starts with a cold cache, it clears storage before the first load, and then does a second navigation to populate the browser cache before the measured run. This means you are measuring the first visit experience, but the HTTP caches on your origin server may themselves be warm or cold. If your CDN needs to re fetch from origin during your test window, that request is slower. On the next run the CDN might already be warm.

Why CI amplifies variance.

A local developer machine is noisy, but it is at least consistently noisy in a known environment. A CI runner introduces additional sources of unpredictability:
Variable hardware: cloud CI pools often assign different physical cores with different thermal states across jobs.
Shared tenancy: your Lighthouse run competes with unrelated workloads on the same host.
Network path variability: the path from the CI runner to your staging server changes between jobs.
Cold starts: a fresh CI container has no warm OS caches, no warm DNS resolver, and often no warm anything.

The practical consequence is that variance in CI tends to be wider than variance on a developer machine, even though you might expect the opposite. This is why the Lighthouse CI project (LHCI) runs each URL multiple times by default and reports the median, and why naive CI pipelines that run Lighthouse once and gate on the result generate false failures.

Median of N as the honest measurement.

Given all of the above, the correct mitigation is statistical rather than technical: collect multiple samples and report the middle one.

The median, not the mean, is the right statistic because Lighthouse distributions are not Gaussian. They have long right tails: most runs cluster near the "normal" value, but occasional bad runs (a GC pause, a third party timeout) produce outlier values that drag the mean upward without reflecting the typical experience. The median ignores these outliers without discarding data.

The official Lighthouse documentation notes that the median of 5 runs is approximately twice as stable as a single run. Three runs is a reasonable minimum; five is the standard recommendation for CI; more than five has diminishing returns under simulated throttling (the variance contribution from modeling is already small compared to run to run noise).

"Twice as stable" means: if your standard deviation on a single run is ±8 score points, the median of 5 runs will typically have a standard deviation closer to ±4 score points. That is still not zero, which is why the next lesson covers how to set CI gates that account for the residual variance rather than treating any change as a regression.

The Workflow (copy this).

This procedure gives you a concrete data table showing throttling mode comparison and spread.

Prerequisites: Node.js installed, Lighthouse installed globally, a URL that is publicly reachable or accessible from your machine.

Step 1, Identify your URL.

Pick a specific, stable page. Avoid pages with aggressive A/B testing or login walls. A marketing homepage or a product detail page works well. Call it $URL in the commands below.

Step 2, Run simulated throttling 5 times.

Open a terminal. Create a directory for your results:

Run Lighthouse 5 times with simulated throttling (the default), outputting JSON so you can extract the score:

If you are on Windows PowerShell:

Wait for all five runs to finish (roughly 1, 2 minutes total under simulated throttling).

Step 3, Extract the performance score from each run.

Each JSON file contains the performance score at categories.performance.score (a value from 0 to 1; multiply by 100 for the displayed score). Extract it:

Also extract TBT and LCP from each run for a fuller picture:

Step 4, Compute the median and spread.

Sort the five performance scores. The median is the 3rd value. The spread is max minus min.

Example data table (fill in your own values):

Step 5, Run applied throttling once.

This run will take noticeably longer, typically 3x the duration of a simulated run. Extract the score and metrics the same way as Step 3. Note the value.

Step 6, Run applied throttling four more times.

Build a second data table with the applied throttling results.

Step 7, Compare the two tables.

Compute the median and spread for both sets. You will almost certainly observe:
The simulated median and applied median land at different absolute values, they are measuring a different model of the slow network experience.
The spread (max − min) under simulated throttling is narrower than under applied throttling.

That is the core finding: simulated throttling is more reproducible even though it is less realistic in character. Record both observations in your write up.

Step 8, Write your one page comparison.

Produce a short document (markdown, a Notion page, or a Google Doc) covering:
The URL and date tested, without this, numbers are orphaned.
The throttling mode for each set, simulated vs. applied, with CLI flags used.
Both data tables, all raw values, not just the median.
Median and spread for each mode.
One paragraph explanation of why the spreads differ and what this implies for how you would use each mode in practice.

That document is your artifact.

Produce the Artifact.

Below is a skeleton for your comparison write up. Fill in the blanks with your real numbers.

Pitfalls.

Pitfall 1: Reporting a single run as "our score".

The mistake: Someone runs Lighthouse once, screenshots the result, and pastes it into a status update: "We're at 74."

The problem: That 74 might have been a 68 or an 81 on consecutive runs. The number is real but not representative.

The fix: Always collect at least 3 runs and report the median. Annotate it: "Median of 5 runs, simulated throttling, 2026 06 13." If you cannot run 5 times for some reason, report "single run, treat as approximate", at least the uncertainty is declared.

Pitfall 2: Comparing numbers across different throttling modes.

The mistake: Your developer runs Lighthouse locally with the DevTools "no throttling" mode (perhaps they unchecked everything by accident) and gets 95. The CI pipeline runs simulated throttling and reports 67. The developer argues the CI number is wrong.

The problem: Both numbers are correct, for their respective throttling conditions. They are measuring fundamentally different things. Comparing them is like comparing a 100m sprint time to a 100m swim time.

The fix: Establish one canonical throttling mode for your project and enforce it everywhere. The CLI flag to enforce simulated throttling explicitly is. Document this in your project's LHCI configuration so no one accidentally changes it.

Pitfall 3: Running multiple Lighthouse instances simultaneously to "save time".

The mistake: A developer writes a script that fans out 5 parallel Lighthouse runs to get the median faster.

The problem: The official Lighthouse documentation explicitly warns against this. Multiple Chrome instances on the same machine compete for CPU, memory, and network bandwidth, inflating variance dramatically. The median of 5 contended runs can be less reliable than a single clean run.

The fix: Run instances sequentially. If you need speed, use LHCI's built in multi run support (covered in the next lesson), which manages sequencing and mediation automatically.

Pitfall 4: Attributing all variance to Lighthouse when the page itself varies.

The mistake: You notice a ±15 point spread across 5 runs and conclude Lighthouse is "broken" or "unreliable."

The problem: A spread that large almost always means the page is varying, different A/B test buckets, different ads, different personalized content sections, or a third party script that occasionally takes 2 seconds to respond.

The fix: Before blaming the tool, check: is your server returning identical HTML across all 5 runs? Use before each run to fingerprint the response body. If the hashes differ, the page varies and the spread is real. Lock the test to a stable variant before trying to reduce variance further.

Pitfall 5: Treating the applied throttling number as "the real score".

The mistake: Because applied throttling actually slows the network and CPU down, it feels more "honest" than simulated throttling. So a developer decides to switch their CI pipeline to applied throttling for maximum realism.

The problem: Applied throttling's higher variance makes it a worse regression detector. You need more runs to achieve the same confidence interval, and CI machines amplify network and CPU jitter further. The benefit of "more realistic" numbers does not outweigh the cost of a noisier signal in an automated pipeline.

The fix: Use simulated throttling for CI regression detection. Use applied throttling for one off deep investigations when you suspect the simulation model is giving you a misleading picture of a specific interaction (for example, a very large streaming response or a complex WebGL initialization sequence that Lantern cannot model accurately).

Pitfall 6: Ignoring warm vs. cold cache distinctions.

The mistake: Someone runs Lighthouse 5 times in a row and notices that runs 2, 5 are consistently faster than run 1. They average all 5 and wonder why the average seems slow.

The problem: Lighthouse clears the browser cache before each measured load, so every run is a cold cache first visit. But your server side caches (CDN, edge nodes, application cache) may be cold on run 1 and warm on subsequent runs if your CDN was not pre warmed. The apparent "improvement" in runs 2, 5 is a CDN warm up artifact, not a real improvement in first visit experience.

The fix: Discard run 1 if you suspect CDN warm up effects, or make a throwaway warm up request before the 5 measured runs. LHCI does this with its option: the first navigation is a "warm up" that is not included in the median calculation.

Pitfall 7: Assuming a narrower spread means the number is accurate.

The mistake: After discovering that simulated throttling gives a ±3 point spread versus ±9 points for applied, a developer concludes that simulated throttling is "more accurate."

The problem: Reproducibility and accuracy are different things. Simulated throttling is reproducible because it applies a deterministic model to the same trace. But the model makes assumptions that may not hold for your page. The result is precise but could be systematically biased in one direction, always 8 points higher than real device performance, for instance.

The fix: Calibrate periodically. Compare your simulated median against CrUX field data (covered in L05 and L10) to check for systematic bias. If your simulated score consistently reads 20 points higher than your CrUX p75 performance scores, the simulation is systematically optimistic for your page, and you should discount it accordingly.

Terms Used.

Simulated throttling (Lantern)
The default Lighthouse throttling mode. Loads the page at full speed, records a network and CPU execution trace, then mathematically re times that trace under target slow network and slow CPU parameters. Fast, deterministic, and the standard for automated pipelines.

Applied throttling (DevTools throttling)
Throttling mode where Chrome actually receives network delays and CPU slowdowns via the DevTools Protocol during the page load. Slower, more variable, and more realistic in character. Useful for targeted investigations; less suitable for CI regression detection.

CPU slowdown multiplier
A scalar (e.g., 4x) by which Lighthouse multiplies the observed duration of each CPU task when computing simulated metrics. Represents the performance gap between the test machine and the target device class. Lighthouse CLI defaults to 4x mobile; check current docs for the exact value used by PageSpeed Insights, which was adjusted in December 2024.

Lantern
The internal Lighthouse simulation engine that implements simulated throttling. Takes the raw trace from an unthrottled page load and constructs a dependency graph of network requests and CPU tasks, then re times them under the target throttling parameters.

Run to run variance
The natural spread in Lighthouse metric values across repeated measurements of the same page. Caused by server non determinism, third party timing, JS non determinism, browser state, and machine contention. Cannot be eliminated entirely; can only be characterized and mitigated.

Median of N
The practice of running Lighthouse N times and using the middle value of the sorted results as the representative measurement. Recommended N for CI is 5. Preferred over the mean because Lighthouse distributions have long right tails from occasional outlier runs.

Spread (max − min)
The simplest measure of run to run variance for a small sample: the difference between the highest and lowest values across N runs. A spread larger than ±5 score points on a simulated run suggests the page is varying significantly or machine contention is high.

Warm cache / cold cache
Lighthouse always audits a cold cache first visit (storage is cleared before the measured load). Server side caches (CDN, origin) may be warm or cold independently, a CDN cache miss adds real latency to the trace that will not appear in later runs once the edge node is populated.

Machine contention
Competition between the Lighthouse process and other OS processes for CPU time, memory bandwidth, and network I/O. Particularly pronounced on multi tenant CI runners where unrelated jobs share the same physical host. Increases variance and can produce outlier runs that look like genuine regressions.

Throttling mode
A first class variable in any Lighthouse measurement. The combination of throttling method (simulated vs. applied vs. none) and throttling parameters (CPU multiplier, network RTT, throughput) defines the device and network target being emulated. Numbers are not comparable across throttling modes.

Going Deeper.

The official Lighthouse variability documentation ( in the Lighthouse GitHub repository) catalogues every known source of variance and the team's recommended mitigations. It is the authoritative reference and worth reading in full.

The official throttling documentation  explains how Lantern's simulation works in detail, including the specific network parameters for each preset. If you want to understand why simulated and applied numbers differ for a specific page, start there.

WebPageTest offers a different approach to applied throttling: it runs tests on real devices in real data centers, giving you applied throttling reproducibility without your local machine's noise. The tradeoff is latency and cost. For understanding the "absolute realism" end of the spectrum, WebPageTest and CrUX field data together give you what no lab tool can fully replicate.

The next rung, L07: Reading Insights and Diagnostics, takes the reproducible measurement you have just learned to produce and asks: now that the number is trustworthy, how do you diagnose why it is what it is? It moves from the score down into the waterfall, the trace, and the audit list to identify root causes, and teaches you to verify that the estimated savings in the report are real before you spend engineering time on them.

Sources consulted for factual grounding: Simulated Throttling In Lighthouse, DebugBear, CPU Throttling In Chrome DevTools and Lighthouse, DebugBear, Lighthouse throttling.md, GitHub, Lighthouse variability.md, GitHub, How does Lighthouse simulated throttling work?, Web Performance Calendar, PageSpeed Insights Release Notes December 2024, Google, Reduce Lighthouse variance, DebugBear docs.


Part 11. Reading Insights And Diagnostics.

Reading Insights and Diagnostics.
The report is a hypothesis list, not a fix list: treat every estimated saving as a ranked guess to be confirmed in the trace before you write a single line of code.

Tier: Advanced Lesson handle: Take a failing report, pick the top Insight by estimated savings, trace it to the specific resource/element causing it using the trace or Performance panel, and write a before/after hypothesis with the expected metric movement.

Intuition.

Imagine you walk into a hospital and a triage nurse hands you a ranked list of conditions to treat, sorted by how many life years each fix might save. The numbers look authoritative, "treating condition A saves an estimated 4.2 years." But a good doctor does not wheel the patient into surgery on the strength of that estimate alone. They order a confirmatory scan. If the scan shows the condition is already resolving on its own, or that the estimate assumed a different patient weight, they update the plan.

Lighthouse Insights work exactly the same way. The engine runs your page through a simulated browser (Project Lantern), observes what happens in the network waterfall and the rendering pipeline, and then applies a set of models to estimate how much time each detected problem is costing you. The estimates are sorted by impact so you know where to look first. But they are upper bound projections from a simulation. The real cost depends on your actual network topology, your CDN's cache hit rate, how your server responds under real traffic, and dozens of other factors the simulation cannot observe.

The discipline this lesson teaches is the confirmatory scan: pick the top ranked Insight, locate the specific resource or element it is pointing at, open the DevTools Performance panel, record a trace, and verify that the problem the Insight described is actually visible in real execution, before you spend a sprint fixing it.

What's Actually Happening.

The 2025 audit to Insights migration.

Lighthouse has reorganized how it surfaces performance findings. The shift began rolling out through 2025 and reached its current steady state across two versions:
Lighthouse 12.6 (shipped in Chrome 137, May/June 2025): added a "Try insights" toggle in the DevTools Lighthouse panel so teams could preview the new layout while the old format was still the default.
Lighthouse 12.7 (Chrome 139, June 2025): made the new Insights format the default for the Performance category. PageSpeed Insights and the DevTools Lighthouse panel both switched simultaneously.
Lighthouse 13 (October 2025): retired the legacy audit data permanently. Teams whose CI pipelines parse the old audit IDs by name (e.g., ) need to migrate to the new audit IDs.

The old Performance audits were a flat list. Every individual check (image sizing, render blocking resources, unused JavaScript, cache lifetimes.) appeared as its own row, making it easy to fix surface level items without understanding which metric they actually affected.

The new structure has two named sections:

Insights, Root cause groupings. Each Insight bundles evidence from what were previously several separate audits and presents it as a single named finding tied explicitly to the metric it affects (LCP, CLS, INP, FCP). Insights show an estimated savings in seconds or milliseconds for the specific metric they govern. As of Lighthouse 13, the canonical Insight audit IDs are:

Note: and ended up remaining as separate Diagnostic audits rather than being folded into as originally announced. Always check the current report for the actual grouping, the announced plan and the shipped plan differed slightly.

Each Insight is just another entry in the same audits object described in L01, with a details payload shaped for its Insight type rather than a flat table:

Diagnostics, Unchanged technical audits. These are the audits from Accessibility, SEO, Best Practices, and a residual set of performance checks that did not migrate into Insights. They are still individually listed, still actionable, but they do not carry the consolidated root cause framing that Insights do.

How estimated savings are computed.

Every savings figure in an Insight comes from Lantern, Lighthouse's network simulation engine. Lantern replays the page load using the real artifact data (resource timings, script execution durations, network payloads) but through a modeled graph that simulates what would happen if a given resource were removed, deferred, compressed, or cached differently.

Three things make these numbers upper bound estimates rather than guarantees:
Lantern simulates a single network topology. It does not know your CDN's actual edge latency distribution, your server's response time variance under load, or that your font is served from a third party domain that sometimes adds 400 ms. The model assumes a consistent simulated connection that corresponds to the throttling preset you ran with (default: Moto G Power on a 4G connection under simulated throttling).
Lantern assumes the fix is complete and clean. If the savings estimate for says "remove this script to save 1.2 s," Lantern modeled the world in which that script simply does not exist. In practice your implementation may defer it (adding async dispatch overhead), move it (changing its position in the dependency graph), or partially inline it (reducing but not eliminating the block). The real gain is almost always smaller than the modeled gain.
Lantern's simulation has 6, 13% inaccuracy versus DevTools throttling for absolute metric values. For ranking purposes (is problem A worse than problem B?) it is much more reliable. Trust the rank order. Be skeptical of the exact millisecond figure.

The practical implication: a savings estimate is a triage signal. It answers "which problem is probably costing me the most?" not "if I fix this I will gain exactly X ms."

Insights vs. the Performance panel.

The DevTools Performance panel records a real trace, not a simulation. It captures actual main thread task scheduling, actual network waterfall timings, actual paint and layout events. When a Lighthouse Insight points at a problem, the Performance panel is the confirmatory instrument that lets you see whether the same problem appears in a real recording.

Since Chrome 137, the Performance panel's Insights sidebar surfaces many of the same insight types (LCP by phase, render blocking requests, layout shift culprits, duplicated JavaScript, legacy JavaScript) directly alongside the trace, with visual highlighting in the network and main thread tracks. This shared codebase between Lighthouse Insights and DevTools Insights means there is a clear conceptual bridge: Lighthouse tells you what to look for, DevTools shows you where it lives in the timeline.

The Workflow (copy this).

This is a repeatable procedure for a single Insight. Run it for the top one or two Insights before touching any code.

Step 1: Run a mediated Lighthouse audit

Do not use a single run. As L06 established, one run is noise. Take the median of at least five runs in the same environment (CLI with or LHCI), then open that median report. If you are using the DevTools Lighthouse panel, run three times and pick the middle score.

Step 2: Open the Insights section; pick the top item by estimated savings

Ignore the score for now. Look at the Insights section. Find the Insight with the largest estimated savings figure for the metric you care about most (usually LCP or INP for real user impact). Note:
The Insight ID (e.g., )
The estimated savings figure (e.g., "Potential savings of 1.8 s on LCP")
The specific resources or elements listed inside the Insight (file names, URLs, element selectors, script names)

Write these down. You are about to verify them.

Step 3: Cross reference with the Diagnostics section

Before going to the trace, check whether there are Diagnostic audits that overlap. For example, if your top Insight is, the Diagnostics section may still list or separately. These give you additional signal about the specific resource URL and its discovery latency.

Step 4: Open DevTools becomes Performance becomes record a fresh trace

Navigate to the page in an incognito window (to exclude extensions and warm caches). Open DevTools, switch to the Performance tab, enable Screenshots and Web Vitals in the toolbar. Click Record, let the page fully load (wait for the LCP candidate to paint and all fonts/images to settle), then stop.

Alternatively, if you want throttled conditions comparable to what Lighthouse used: enable CPU throttling (4x or 6x slowdown) and Network throttling (Slow 4G) in the Performance panel before recording.

Step 5: Verify the Insight in the trace

With the trace recorded, open the Insights sidebar in the Performance panel. Look for the same insight type Lighthouse flagged (e.g., "Render blocking requests," "LCP by phase," "Layout shift culprits"). The sidebar will highlight the offending events directly in the timeline track.

If the Insight sidebar does not show the problem at the same severity Lighthouse did, you have your first signal that the Lighthouse estimate may not reflect real world execution (perhaps because the resource is served from cache in the DevTools trace but not in the Lighthouse cold start simulation).

To inspect manually:
For render blocking resources: look for the network waterfall row for the flagged resource. Render blocking requests are marked with a red triangle in the upper right corner of their bar. Check that the resource's download bar occupies time before the FCP marker on the timeline.
For LCP discovery: find the LCP marker in the Timings row. Expand the network track and locate the LCP image or text resource. The gap between navigation start and when this resource's request begins is the discovery delay. If it is large, the Insight is real.
For CLS culprits: click the Layout Shift events in the Experience row. The summary panel will name the elements that shifted, their before/after rectangles, and the contributing animations or injected content.
For INP: find the Interaction events in the main thread track. Expand to see input delay, processing time, and presentation delay phases. Match these against the details.

Step 6: Identify the specific offender at the resource/element level

By the end of Step 5 you should be able to name:
The exact URL of the offending resource (e.g., )
The size, type, and priority of that resource
The phase where time is lost (discovery delay, TTFB, download, execution)
The element being affected (e.g., )

If you cannot name these, go back to Step 5. The whole point of this verification step is to end up with a specific accusation: "Resource X is blocking the render path and causing Y ms of delay before FCP."

Step 7: Write a before/after hypothesis

Before writing code, write the hypothesis in one structured paragraph:

This document is your contract. It forces you to discount the modeled savings (Step 7 above discounts 30% as a rule of thumb to account for Lantern optimism), and it gives you a clear pass/fail criterion before you ship.

Step 8: Implement, re run, compare

Deploy to staging. Run the same median of 5 Lighthouse protocol. Compare medians, not single runs. If the metric improved by at least the discounted floor estimate, the Insight was real and the fix worked. If it did not, go back to the trace: either the fix was incomplete or you were looking at the wrong bottleneck.

The insight to verified fix loop: an unconfirmed insight sends you back to re audit, not to code.

Produce the Artifact.

Here is a filled in example hypothesis document for a realistic scenario. Use this as a template.

Insight investigation log, E commerce product page
Date: 2025 08 14 Environment: CLI + simulated throttling Runs: 5 Median run: run 3

Baseline metrics (median)
LCP: 4.3 s
CLS: 0.08
TBT: 410 ms
Score: 51

Top Insight:
Estimated savings: 2.1 s on LCP
Flagged resource:
Lighthouse finding: LCP image is not in the initial HTML; it is injected by a JavaScript carousel component that loads after the main bundle. Discovery is delayed by 1,400 ms from navigation start.

Trace verification
Recorded Performance panel trace (6x CPU, Slow 4G). LCP marker appears at 4.1 s. Network track shows the hero image request begins at 1,380 ms after navigation, consistent with Lighthouse finding. The image is fetched at default priority (not high), meaning the browser did not know about it during the preload scanner pass.

Insight sidebar ("LCP by phase") shows:
Time to first byte: 120 ms (acceptable)
Resource load delay: 1,350 ms (critical, this is the discovery gap)
Resource load duration: 780 ms (moderate, image is 430 KB uncompressed WebP)
Element render delay: 50 ms (negligible)

Root cause confirmed: The LCP element is a dynamically inserted tag inside a React carousel component. The preload scanner cannot see it. There is no for the hero image.

Proposed fix
Add to for the above the fold hero slot.
Expose the hero image as a static in server rendered HTML and let the carousel progressively enhance it, rather than replacing it.

Expected outcome
Lighthouse estimated saving: 2.1 s. Discounted floor (, 30%): ≥ 1.5 s improvement.
Expected LCP after fix: ≤ 2.8 s (from 4.3 s baseline).
CLS and TBT not expected to change.

Pass criterion: Median LCP ≤ 2.8 s across 5 Lighthouse runs on staging after deploy.

(Your template starts here, replace every bracketed field)

Insight investigation log, Page name
Date: YYYY MM DD Environment: CLI/DevTools/LHCI Runs: N Median run: N

Baseline metrics (median)
LCP: X s
CLS: X
TBT: X ms
Score: N

Top Insight:
Estimated savings: X s/ms on metric
Flagged resource/element: URL or selector
Lighthouse finding: one sentence summary of what the Insight says

Trace verification
What you observed in the Performance panel trace. Does it confirm the Insight? What phases show the delay?

Root cause confirmed / not confirmed: one sentence verdict

Proposed fix
Numbered list of specific code or config changes

Expected outcome
Lighthouse estimated saving: X. Discounted floor (, N %): ≥ Y improvement.
Expected metric after fix: ≤ Z from baseline.

Pass criterion: Specific measurable test

Pitfalls.

Pitfall 1: Treating estimated savings as a binding contract

The most common mistake is reading "Potential savings of 2.4 s" and communicating it to stakeholders as a deliverable. Lantern's simulation has 6, 13% absolute inaccuracy, and its savings estimates assume a clean, complete version of the fix. Real fixes are messy. Always discount before quoting a number, and always restate it as a range, not a point estimate.

Fix: Use the Insight's savings figure only for prioritization (which problem to attack first). Quote results to stakeholders only after measuring the real improvement on staging.

Pitfall 2: Fixing the Insight without verifying it appears in the trace

If a Lighthouse Insight says "render blocking resource: analytics.js" but a Performance panel trace shows analytics.js loading asynchronously without blocking the render path, the Insight may be a stale artifact from a previous test run, a cached version mismatch, or a quirk of how Lantern models async scripts. Fixing it produces no metric movement.

Fix: Always run Step 5 (trace verification) before Step 7 (hypothesis) and Step 8 (implementation). If you cannot see the problem in the trace, treat the Insight as unconfirmed and re audit before acting.

Pitfall 3: Stacking savings estimates additively

If claims 1.2 s and claims 2.1 s, it is tempting to conclude "fixing both saves 3.3 s." Lighthouse savings are not additive. Removing a render blocking resource changes the critical path, which changes what the LCP image discovery time is relative to. Savings overlap, compound, or cancel in ways the simulation does not model when you fix multiple things simultaneously.

Fix: Fix one thing at a time, re audit, then re read the updated Insights list. The second pass Insights will be recalculated against the new baseline.

Pitfall 4: Confusing Insights section with Diagnostics section

Diagnostic audits still appear in v13 reports. They are not deprecated, they just cover things that do not map cleanly to a single Core Web Vital (Accessibility, SEO, Best Practices, and miscellaneous Performance checks). It is easy to spend time on a Diagnostic item like while ignoring the that is actually driving your low score.

Fix: Work top to bottom through Insights first (these directly affect your Performance score and real user metrics). Treat Diagnostics as a secondary pass after Insights are addressed, or as complementary evidence when investigating an Insight.

Pitfall 5: Using a warm cache DevTools trace to verify a cold start Lighthouse Insight

Lighthouse always runs cold start. If you record a Performance trace after having visited the page several times, your browser's disk cache will serve many resources instantly. The trace will look clean even when the Insight is real. You will incorrectly conclude the Insight is a false positive.

Fix: Always record the verification trace in an Incognito window with cache disabled (Network panel becomes right click becomes "Disable cache" checkbox, or use DevTools Settings becomes Preferences becomes "Disable cache (while DevTools is open)").

Pitfall 6: Acting on Insights without checking CrUX field data

Lighthouse Insights describe lab behavior. A flagging a layout shift caused by a banner ad may be real in the lab, but if your field CLS (from CrUX or PageSpeed Insights field data) is 0.02, well within the "Good" threshold, then real users are not experiencing the shift. Perhaps the ad slot is lazy loaded and users scroll past it before it fires. Fixing a lab Insight that does not manifest in field is wasted effort.

Fix: Before committing to fix an Insight, check the corresponding field metric in CrUX (via PageSpeed Insights or Search Console's Core Web Vitals report). If the field metric is already "Good," deprioritize the lab Insight and look for where the lab/field gap originates (L05 covers this in detail).

Pitfall 7: Forgetting that Insight IDs changed in v13

CI pipelines that assert on specific audit IDs (e.g., checking that is empty) will silently pass after the migration because the old audit no longer exists in v13. The check is never triggered, so it never fails, even when the page has render blocking resources. The gate has a hole in it.

Fix: After upgrading to Lighthouse 13, audit your assertions list and replace every retired audit ID with the corresponding new Insight ID. The mapping is not always one to one; consolidates what were previously and a subset of.

Terms Used.

Insight, A named finding in the Lighthouse Performance report that bundles evidence from multiple underlying checks into a single root cause grouping, tied to a specific Core Web Vital. Introduced as default in Lighthouse 12.7; the only format in Lighthouse 13+.

Diagnostic, An audit that appears in the second section of the Lighthouse report and covers checks that do not map cleanly to a single Core Web Vital: Accessibility, SEO, Best Practices, and residual performance checks (e.g., ).

Estimated savings, The millisecond or second figure Lighthouse attaches to an Insight indicating how much the flagged metric might improve if the issue were fully resolved. Produced by Lantern's simulation model. Upper bound; not a guarantee.

Lantern, Lighthouse's internal network simulation engine. It replays the page load using recorded artifact data through a modeled dependency graph to compute metric estimates and savings without needing to re load the page on different network conditions.

Upper bound estimate, A savings figure that assumes the fix is complete, clean, and applied in isolation. Real implementations are rarely all three, so the realized gain is typically smaller.

LCP by phase, A breakdown of Largest Contentful Paint into four sub phases: Time to First Byte (TTFB), resource load delay (discovery gap), resource load duration (download), and element render delay. Surfaced in both and the DevTools Performance panel Insights sidebar.

Discovery delay / resource load delay, The gap between navigation start and when the browser first issues the request for the LCP resource. A large discovery delay usually means the LCP element is not visible to the preload scanner (e.g., it is dynamically inserted by JavaScript).

Trace, The raw timeline of events recorded by the DevTools Performance panel: network waterfall, main thread task scheduler, paint/layout/composite events, and user interaction timing. The ground truth instrument for confirming Lighthouse Insights.

Insights sidebar, A panel within the DevTools Performance tab (introduced as it reached parity in Chrome 137 and later) that surfaces the same Insight types as Lighthouse directly alongside the recorded trace, with visual highlighting of offending events in the timeline.

Hypothesis document, The written before/after artifact this lesson teaches you to produce: a structured record of which Insight you are investigating, what the trace confirmed, what fix you are proposing, the discounted expected savings, and the specific pass/fail criterion for validation.

Discounted floor estimate, A conservative version of the Lighthouse savings figure, reduced by a percentage (a common rule of thumb is 20, 35%) to account for Lantern's simulation optimism and the typical gap between modeled and implemented fixes.

Cold start audit, A Lighthouse run in which the browser has no cached resources from prior visits to the page. Lighthouse always runs cold start. Verification traces must also be cold start to be comparable.

Going Deeper.

The natural next question after "I confirmed the Insight is real and I know the fix" is: "How do I make sure no future commit reintroduces this problem?" That is the topic of L08, Scripting Lighthouse in CI with LHCI, which covers how to stand up a pipeline that runs the same median of N protocol on every commit, stores the results, and surfaces regressions to the team automatically.

For deeper reading on Insights specifically:
The Chrome Developers blog post "Lighthouse is moving to performance insight audits" (developer.chrome.com) is the canonical reference for the audit ID migration table and the v12.6/12.7/13 rollout timeline.
The "What's new in Lighthouse 13" post documents the small deviations from the originally announced audit groupings (notably that and remained as separate Diagnostics rather than merging into ).
The Lantern documentation at in the GoogleChrome/lighthouse GitHub repository explains the simulation graph model in detail and provides the accuracy figures ( 6, 13% inaccuracy vs. DevTools throttling) cited in this lesson.
The DevTools Performance panel reference (developer.chrome.com/docs/devtools/performance/reference) explains how to read each track in the trace, how render blocking requests are visually marked, and how to use the Insights sidebar for verification.


Part 12. Scripting Lighthouse Ci With Lhci.

Scripting Lighthouse in CI with LHCI.
The automation rung: Wire into a real repo so every PR runs N audits, uploads the report, and posts a status check, the prerequisite for gating.

Tier: Advanced Lesson handle: Wire into a real repo's CI so every PR runs N audits, uploads the report, and posts a status, and capture two consecutive runs to show the median is stable enough to trend.

Intuition.

Think about how a weather station works. A single thermometer reading tells you almost nothing, the reading might have been taken during a momentary gust from a warm vent. What makes a weather station useful is that it takes many readings on a fixed schedule, stores them in a log, and posts the current summary somewhere the public can see it. Each individual reading is noise; the log is signal; the posting makes it actionable.

Running Lighthouse manually in DevTools is one thermometer reading. is the weather station. It:
Collects, runs Lighthouse N times against your built site, from a consistent synthetic environment.
Asserts, checks the results against thresholds you declare, and exits non zero if they fail.
Uploads, ships the full JSON reports somewhere persistent so you can browse them, diff them, and trend them over time.

The commands map directly. There is also, which runs all three in sequence with sensible defaults, useful for getting started, slightly less transparent once you need fine grained control.

What you end up with is a pipeline that knows, for every commit, whether the site got meaningfully slower, not because a developer eyeballed a tab, but because a deterministic process ran the same audit the same way and stored proof.

What's actually happening.

The lifecycle.

LHCI is a Node CLI package  that wraps the same Lighthouse engine you run in DevTools, but adds orchestration on top. Its three main subcommands each do one job:

Spins up a headless Chromium, points it at your URLs, runs lighthouse against each URL numberOfRuns times (default: 3), and saves the raw JSON results to in the working directory. No network call goes out yet. The JSON files are the ground truth.

Two modes for serving your site during collection:
staticDistDir: LHCI itself serves your pre built HTML directory with a local file server. Zero configuration, just point it at or and it handles the rest. This is the correct choice for any SPA or static site that builds to a folder.
startServerCommand: LHCI runs a shell command to start your server, waits for a port to open, then runs audits, then kills the server. Use this for SSR apps (Next.js in server mode, Express, etc.) that need a real process to serve pages.

Reads the results and checks them against assertions you've declared in your config. Each assertion is a predicate on a metric or audit result. You can assert against median, minimum, or individual run values. Exit code 0 = pass; exit code 1 = at least one assertion failed. This is what gates the build in the next lesson, for this lesson, we're setting it up without failing the build yet.

Ships the collected JSON to a storage backend. Two backends matter: A Google hosted cloud bucket. Reports are retained for a short period (currently seven days, check the official docs for the current retention window, as this has changed before). No authentication required. You get a public URL to the report viewer per run. Good for getting started and for public projects where you don't need history beyond a sprint.
lhci (LHCI Server): A self hosted Node server backed by SQLite, MySQL, or PostgreSQL. Stores reports indefinitely, exposes a dashboard UI at port 9001, supports multi project and multi branch tracking, and is the right choice for any team that wants to trend scores over weeks or months. Requires a LHCI TOKEN secret per project.

The LHCI Server can be self hosted on any Node environment, or run via Docker using the official image. For most teams starting out, temporary public storage is fine through the first few sprints; migrate to a self hosted server once you want to plot regressions across a release cycle.

The config file.

LHCI reads configuration from lighthouserc.js, lighthouserc.cjs, or lighthouserc.json in the project root (or wherever you point ). The structure mirrors the three command lifecycle:

Every CLI flag for a child command can also be set under its key in the config. The autorun command reads the same file and executes collect becomes assert becomes upload in sequence.

numberOfRuns and median aggregation.

Rung 6 established that a single run is noise. numberOfRuns is how you buy stability in CI. The default is 3; the official guidance is to use 3, 5 for most pipelines. More than 5 is rarely worth the build time unless your metric is extremely variable.

When you run, assertions by default apply against the median run, not the best, not the worst, not an average. The median is used because it is resistant to outliers. If one of three runs had an unusually slow LCP because the CI runner got CPU throttled for a second, the median of the other two runs still reflects true performance. Assertions can be configured to apply against p10, p50, or median explicitly.

When you upload to the LHCI Server, the server stores all runs and displays the median in the dashboard. This is the number you track over time.

GitHub integration: two paths.

Path A: Roll your own workflow with directly

Install as a dev dependency or install it globally in CI. Run it as a step after your build step. You control the full lifecycle.

For PR status checks, LHCI needs a GitHub App token (stored as a repository secret named LHCI GITHUB APP TOKEN). With the token present, automatically posts a commit status to GitHub for each category, Performance, Accessibility, Best Practices, SEO, showing the score against any assertions you've configured.

One important subtlety: for the status check to be attached to the correct PR, your checkout step must use rather than the default merge commit. Without this, GitHub receives the status but can't connect it to the right PR.

Path B:

A pre built GitHub Action available on the Marketplace (, currently v12). It wraps the lifecycle with sensible defaults and handles the GitHub App integration automatically. You provide inputs like urls, and optionally configPath pointing at your lighthouserc.json. Faster to bootstrap, slightly less transparent about exactly what LHCI commands are running underneath.

For teams that want full control over the lifecycle (different Node versions, custom server startup, GitLab/Jenkins/CircleCI), Path A with directly is the more portable choice.

The LHCI pipeline as a sequence: one push triggers collect, assert, and upload before GitHub sees a status.

Reports as pipeline artifacts.

Whether you use temporary public storage or a self hosted server, you should also upload the directory as a CI artifact. This gives you the raw HTML and JSON reports directly in the pipeline run, independent of the upload target. The HTML reports are human readable and browsable without any server. In GitHub Actions, this is a one liner with the action.

The workflow (copy this).

This procedure assumes a GitHub Actions pipeline and a project with a static build step. Adapt build and staticDistDir for your stack.

Prerequisites:
Node 18 or later in CI
A project that has a build npm script producing a (or equivalent) folder
A GitHub repository

Step 1: Install LHCI as a dev dependency

Pinning to a specific version (e.g., ) is recommended so CI doesn't silently pick up a breaking upgrade.

Step 2: Create lighthouserc.js in the project root

Start with this skeleton (full template in the next section):

Notice that assertions use warn rather than error here. This means the pipeline logs the failure clearly but does not exit non zero. You are measuring and surfacing, not yet gating. Gating is Rung 9. Switching warn to error is the only change needed when you're ready to enforce.

Step 3: Add the LHCI workflow to

See the full example in the next section.

Step 4: Create a GitHub App for status checks (optional but recommended)

Follow the official LHCI docs to create a GitHub App with permission, install it on your repo, and save the private key as LHCI GITHUB APP TOKEN in your repository secrets. Without this, audits still run and upload, you just won't see the per category status checks on PRs.

Step 5: Open a PR and inspect the output

After the workflow runs, check:
The Actions tab: you should see the LHCI step complete with logged scores per run and the median.
The Artifacts section: you should see a zipped folder downloadable from the run.
PR checks: if you set up the GitHub App, you should see lighthouse ci checks (Performance, Accessibility, etc.) on the PR.
The uploaded report URL: logged by LHCI at the end of the upload step.

Step 6: Capture two consecutive runs and compare medians

Trigger the workflow twice, once on the same commit, or once on two commits with no code changes. Download the artifacts from both runs and compare the files. The median Performance score across runs should vary by only a few points at most. This gives you the baseline stability confidence you need before you start trending.

Produce the artifact.

lighthouserc.js, full annotated template., full workflow.

Package.json shortcut (optional).

Add a script so developers can run the full lifecycle locally before pushing:

Two run stability check (shell script).

Run this locally after two CI runs to compare medians:

If the median Performance scores differ by more than 5 points across two identical code runs on the same branch, your CI environment is too noisy. Common fixes: dedicate a runner, increase numberOfRuns to 5, or move to a quieter runner tier.

Pitfalls.

Pitfall 1: Auditing the dev server instead of the production build.

Symptom: Scores in CI look wildly different from production, or vary massively between runs. Source maps are unminified, Hot Module Replacement code is included, network waterfalls look nothing like what users see.

Fix: Always run LHCI against a production build. The build step  must run before. If you use startServerCommand, point it at or, not.

Pitfall 2: Single run = noise treated as a signal.

Symptom: You set to save time. A PR shows a 7 point performance drop. The developer rerolls the CI job and it passes. Confusion and distrust ensue.

Fix: Never use in a measurement pipeline. The default of 3 is the minimum. If CI time is a concern, optimize elsewhere, parallelize other steps, use faster runners, before cutting runs.

Pitfall 3: Asserting against a moving target (preset too strict too early).

Symptom: You use preset on a legacy site. The pipeline immediately fails on dozens of PWA audits and checks that aren't actionable right now. Developers ignore the CI step.

Fix: Start with and override individual audits to off if they're known non issues for your project. Add constraints incrementally as you fix the underlying issues. A gate that's always red teaches the team to ignore gates.

Pitfall 4: Using warn forever.

Symptom: LHCI logs warnings on every PR. Nobody reads them. Scores silently regress over six months.

Fix: warn is scaffolding, not a destination. Set a team calendar reminder for 4, 6 weeks after setup to flip critical assertions from warn to error. If an assertion keeps failing, fix the underlying issue rather than raising the threshold. Rung 9 covers assertion thresholds grounded in variance.

Pitfall 5: Status checks detached from the PR.

Symptom: You see GitHub status checks in your commit history but not on the PR itself, or they appear on the wrong PR.

Fix: In your checkout step, add. By default, uses the synthetic merge commit, not the actual PR head commit. GitHub's status check system associates the status with the sha of the commit that triggered the workflow, so if that SHA is the merge commit, the check won't surface correctly on the PR conversation view.

Pitfall 6: Temporary public storage treated as durable storage.

Symptom: You link to LHCI report URLs in tickets or retros. A week later the links are dead. You have no historical baseline to compare against.

Fix: Always upload as a pipeline artifact (with so it uploads even on failure). Use temporary public storage for the share link, but treat the artifact as the source of truth. For teams that need historical trend data, invest in a self hosted LHCI Server backed by a real database (SQLite is fine for small teams, PostgreSQL for larger ones).

Pitfall 7: CLI flag syntax.

Symptom: You try to override numberOfRuns on the command line with and it silently ignores the value.

Fix: LHCI requires syntax for child command flags when using autorun. The space separated form does not work. When in doubt, set values in the config file rather than relying on CLI overrides.

Pitfall 8: Forgetting with the LHCI Server.

Symptom: When uploading to a self hosted LHCI Server, build comparisons show no ancestor build to diff against, or the "changes since last build" chart is always empty.

Fix: LHCI uses git ancestry to find the comparison build on the server. defaults to a shallow clone (depth 1), which means git ancestry is truncated. Add to the checkout step to give LHCI the full history it needs to walk backwards and find the nearest uploaded ancestor.

Pitfall 9: Running LHCI on push to main without a PR baseline.

Symptom: Your workflow only runs on pull request, so your main branch has no LHCI history. When you open a PR, the server has nothing to compare against.

Fix: Run the workflow on both push (for main) and pull request. The main branch runs build history on the server; PR runs compare against it. This is the prerequisite for the "compare to previous build" UI and assertion modes in Rung 9.

Terms used.

The Node CLI package that wraps the Lighthouse engine with collect/assert/upload orchestration. Install once globally in CI or as a devDependency.

The LHCI subcommand that runs Lighthouse N times per URL and writes raw JSON results to the directory. Nothing is uploaded yet at this stage.

The LHCI subcommand that reads the collected JSON and checks results against assertions declared in the config. Exits 0 on pass, 1 on failure.

The LHCI subcommand that ships the collected JSON to a storage backend (temporary public storage or a self hosted LHCI Server).

A convenience command that runs collect, assert, and upload in sequence using the same lighthouserc.js config. Equivalent to running the three commands individually with the same options.

lighthouserc.js / lighthouserc.json
The configuration file LHCI reads by default. Structured as ci.collect, ci.assert, ci.upload. Can be, or.

numberOfRuns
A collect section setting that controls how many Lighthouse runs LHCI performs per URL. Default is 3. Assertions apply against the median run unless configured otherwise.

staticDistDir
A collect section setting that tells LHCI to serve a local directory with a built in static file server. The correct mode for pre built SPAs and static sites.

startServerCommand
A collect section setting that tells LHCI to run a shell command to start a server process before auditing. Use for SSR apps that need a real server.

Temporary public storage
A Google hosted upload target for LHCI reports. Reports are publicly accessible via URL but expire after a short period. No authentication required. Check the current retention window in the official LHCI documentation.

LHCI Server
A self hosted Node server that stores LHCI reports in SQLite, MySQL, or PostgreSQL and exposes a dashboard UI for historical trend analysis and build comparison. The durable alternative to temporary public storage.

LHCI GITHUB APP TOKEN
A GitHub App private key stored as a repository secret. Enables LHCI to post per category commit status checks directly to GitHub PRs.

A third party GitHub Action on the Marketplace that wraps the LHCI lifecycle with minimal configuration. An alternative to running directly in a workflow.

warn vs error (assertion severity)
In LHCI assertions, warn logs the failure but exits 0 (pipeline continues). error exits 1 (pipeline fails). Use warn while establishing baselines; switch to error when ready to gate (covered in Rung 9).

Representative run
LHCI's term for the run whose metrics are closest to the median across all runs for a URL. The manifest.json file marks one run as. This is the run whose data is displayed in the LHCI Server dashboard and used in assertions.

manifest.json
A file written by in the directory that lists all collected runs, their local JSON paths, and which one is the representative (median) run.

Going deeper.

Study next:
LHCI Server setup guide: The official LHCI Server documentation covers the Docker image, database configuration, and the admin API for managing projects and tokens. Run the server locally with SQLite first  to see the dashboard before committing to infrastructure.
manifest.json and raw LHR JSON: The files in are complete Lighthouse Result objects. Every audit result, every metric, every opportunity estimate is in there. Understanding the schema is the foundation for building custom reporting scripts on top of LHCI output.
GitLab CI / CircleCI / Jenkins: The commands are shell agnostic. The GitHub Actions workflow shown here translates directly, replace with your CI's equivalent checkout step and the rest is the same invocation.
inputs: If you go the Marketplace Action route, read its README for the full input surface: configPath, uploadArtifacts, temporaryPublicStorage, githubAppToken, and URL interpolation for multi URL audits.

Bridge to Rung 9:

Now that you have a pipeline producing stable medians per commit and surfacing them to the team, the next question is obvious: at what point do you fail the build? Rung 9, Budgets and Assertions as Gates, picks up exactly here: how to set thresholds grounded in your project's own variance so the gate catches real regressions without producing flaky build failures on noise. The warn to error flip is one line; choosing the right threshold is the hard part.


Part 13. Budgets And Assertions As Gates.

Budgets and Assertions as Gates.
Measurement becomes enforcement: two distinct gating mechanisms, budget.json for resource sizes/counts and LHCI assertions for audit scores, let you fail CI on regressions you can actually defend.

Tier: Expert Lesson handle: Define a budget.json + assertions config for one repo that fails CI on a defensible regression (e.g. LCP sub score below your baseline minus variance, or JS bundle over budget), then prove it by pushing a deliberately regressing commit and watching CI go red.

Intuition.

Think of performance gating like a manufacturing quality line. A quality line has two kinds of checks. The first kind is a go/no go gauge: a physical tool that tests whether a part fits within a dimensional tolerance. Either the part passes through the gauge or it does not. No score, no gradient, binary. The second kind is a process control chart: it plots measurements over time and flags the line when a reading falls outside the statistically derived control limits, which are set from that line's own historical variance, not from some generic engineering handbook.

budget.json is the go/no go gauge. It checks whether resources fit inside size and count limits. If your JavaScript bundle exceeds 200 KB, the part fails. There is no score, no weighting, no nuance.

LHCI assertions are the process control chart. They check any Lighthouse audit, a score, a numeric value, a count of flagged items, against a threshold. Critically, the right threshold is not "90" because that sounds good. It is your baseline minus your measured variance, because that is the number below which you know something real has changed.

Most teams get gating wrong by doing one of three things: they set thresholds from gut feel, they use only one mechanism when the other would be more appropriate, or they mix up the units between the two systems. This lesson fixes all three.

What's Actually Happening.

The Two Mechanisms Are Architecturally Separate.

Lighthouse CI (LHCI) has two distinct gating paths, and they are mutually exclusive in a single config block, you cannot combine budgetPath and assertions under the same collect/assert pair.

Path 1, budget.json via budgetPath:
Lighthouse's core engine reads a budget.json file during the audit run and emits a "performance budget" audit with pass/fail for each line item. LHCI then promotes that audit's result to a CI status. The budget file operates on resource sizes (in kilobytes) and resource counts (integers). It can also constrain timing metrics (FCP, TTI, etc.) in milliseconds. The path property in budget.json uses glob like robots.txt syntax to target specific URL patterns, so you can set different size limits for, and.

Path 2, assertions in lighthouserc.js (or ):
LHCI evaluates post run. It reads the saved Lighthouse result JSON, applies your assertion rules against each audit's score, numericValue, or details.items.length, and then passes or fails the CI step. This path can gate on anything in the Lighthouse report: category scores, individual audit scores, CWV metric values, or counts of flagged items.

The critical unit difference: budget.json uses kilobytes for sizes; LHCI assertions use bytes. Getting this wrong by a factor of 1,000 is one of the most common config bugs on this topic.

Assertion Anatomy.

An assertion entry looks like:

The tuple has two elements:
The severity level: (build continues, advisory output) or (build fails).
The options object: one of minScore, maxNumericValue, or maxLength.

Presets.

LHCI ships three built in assertion presets you reference as the preset key, every audit must score 1.0. Extremely strict; useful only for highly controlled environments or as a starting point you immediately override., every non performance audit must score 1.0; performance metrics warn below 0.9. This is the practical starting point for most teams., same as but drops all PWA audits. Use this when you are not building a PWA and do not want PWA failures blocking CI.

Presets are additive baselines. You declare a preset and then override specific audits in the assertions block. The override replaces the preset's rule for that audit ID.

Aggregation Across Runs.

L08 established that you run Lighthouse N times per commit and take the median. LHCI has a matching concept: aggregationMethod.
optimistic (default), uses the best (highest score / lowest numeric value) across runs. This is the most lenient interpretation and means you pass if any run was good. For gating, this is usually wrong., selects the single run whose aggregate performance score is closest to the median, then uses all metrics from that run. This preserves metric correlation (all metrics came from one real page load) but your gate depends on which run got selected.
pessimistic, uses the worst run. This is the strictest interpretation. It fails the build if any run was bad, which means it catches real regressions but can also flag noise if variance is high.

For a production gate, is the most defensible choice: it matches how you'd communicate the result to a stakeholder ("the median run had LCP of 2.1s") and is robust to the occasional bad run without being flaky.

Per Page Assertions with matchingUrlPattern.

Different routes have different performance characteristics. A marketing home page should have a lean critical path; an authenticated dashboard can accept a heavier initial bundle because it runs behind auth and is cached aggressively. LHCI supports per route overrides via matchingUrlPattern, a regex against the audited URL:

This is the right way to avoid having the home page's aggressive budget silently pass for a slower dashboard route, or vice versa.

The Workflow (Copy This).

These steps assume you already have LHCI running in CI from L08 and producing medianed results.

Step 1: Establish Your Baseline.

Before you set any threshold, you need real numbers from your real codebase on the CI infrastructure you actually use. Run LHCI five times on the current main branch (the median of five approach from L08) and record:
LCP numericValue (milliseconds)
TBT numericValue (milliseconds)
CLS numericValue (unitless no 1000 for precision; check what Lighthouse actually stores)
Performance score (0, 1)
Total JS transfer size (bytes) from the audit

Write these down. These are your anchors. Every gate threshold you set will be derived from them.

Step 2: Measure Your Variance.

Run five more independent LHCI runs on the same commit. Calculate the standard deviation for each metric across your ten runs. A rough practical shortcut: note the spread between the best and worst run.

If LCP ranges from 1,800 ms to 2,400 ms (a 600 ms spread), your gate threshold needs to sit below 1,800 ms, otherwise a bad luck run will fail builds that represent no real regression. A defensible LCP gate on this baseline is roughly median minus one standard deviation (or median minus half the observed spread as a simpler estimate). If your median LCP is 2,100 ms and the spread is 600 ms, your gate might be (median + one spread unit), above which you are confident something real broke.

Wait, that direction matters. For maxNumericValue you are setting a ceiling. You want CI to fail when LCP gets worse (higher). So the ceiling should sit just above your worst legitimate run, not at your ideal. The ceiling catches regressions, not room for improvement.

Step 3: Write budget.json.

Create budget.json at the project root. Decide which resource types matter for your app. For most apps, script size is the highest leverage budget because JS is both the largest resource type and the most CPU expensive to parse.

Sizes are in kilobytes (transfer size, not uncompressed). Third party count is number of requests.

Step 4: Write lighthouserc.js Assertions.

Step 5: Validate Locally Before Merging.

Run on your local build and confirm the gate passes on current main before you merge this config. A gate that fails on main from day one destroys trust immediately.

Green on main is your proof of baseline correctness.

Step 6: Prove It With a Deliberate Regression.

Create a branch. Introduce a known regression, add a large unnecessary script, deliberately delay LCP with a CSS, or import a heavy library you do not need. Push. Watch CI go red.

This step is not optional. Until you have seen the gate fire on a real (if artificial) regression, you do not know your config is wired up correctly. Teams that skip this step discover six months later that their gate was silently passing everything because budgetPath was pointing to a nonexistent file.

A simple JS bundle regression:

Import it in your entry point, build, push. If is configured correctly, CI fails. Delete the branch.

Produce the Artifact.

Here is the complete skeleton for a typical React/Vite SPA with two route types. Fill in the bracketed values from your own Step 1, 2 measurements.

budget.json (project root):

lighthouserc.js (project root):

GitHub Actions integration:

The LHCI GITHUB APP TOKEN enables LHCI to post status checks directly to the PR. Without it, the step still fails the workflow, but you lose the inline annotation on the PR diff.

Pitfalls.

Pitfall 1: Mixing up budget.json KB vs assertion bytes.

Symptom: Your JS budget is 200 and your builds never fail even when the bundle grows to 300 KB.

Cause: In budget.json the unit is kilobytes; in LHCI assertions the maxNumericValue for is bytes. If you write in an assertion, you are gating at 200 bytes, a threshold that is always exceeded, so LHCI may suppress it or always error. If you write in budget.json, you are setting a 200 MB budget that is never exceeded.

Fix: Keep the units straight. Budget.json: KB. Assertions: bytes. Write the conversion as a comment in the file.

Pitfall 2: Using optimistic aggregation as the default and wondering why regressions slip through.

Symptom: A 400 ms LCP regression lands in production. LHCI showed green. Post mortem reveals one of the five runs happened to be fast.

Cause: aggregationMethod defaults to optimistic, meaning LHCI evaluates assertions against the best run.

Fix: Always set for gating assertions. Reserve optimistic only for aspirational warning level audits where you want to celebrate good runs.

Pitfall 3: Setting thresholds from arbitrary "good" values instead of your actual baseline.

Symptom: CI fails on day one for perfectly normal builds because you set before measuring that your app currently scores 0.78.

Cause: Teams reach for round numbers. 90 sounds like an A. But if your current real world score is 78 and you gate at 90, you have not created a regression gate, you have created a gate that fails every build until someone fixes the app.

Fix: Gate at baseline minus variance. A gate at on a codebase that currently scores 0.78 will catch a real regression (someone dropped it to 0.65) without failing normal builds. The aspiration to reach 0.90 belongs in your roadmap, not your gate.

Pitfall 4: Combining budgetPath and assertions in one config block.

Symptom: LHCI ignores one or the other, or throws a configuration error.

Cause: budgetPath and assertions are mutually exclusive in a single assert config object. The LHCI documentation is clear on this: you cannot use both in the same block.

Fix: Pick one mechanism per assert block. If you need both budget style resource gating and score gating, use assertions for everything, LHCI assertions can check (bytes) as maxNumericValue, which covers the resource budget case without requiring a separate budget.json.

Alternatively, keep budget.json for the resource constraints and point budgetPath at it, then use a separate assert block (if your LHCI version supports multiple assert blocks) or accept that only one mechanism is active. Check current LHCI documentation for your installed version. (Verify at the LHCI configuration docs for the exact behavior of your version.)

Pitfall 5: Never actually seeing the gate fire.

Symptom: You have a gate. It shows green. Six months later someone ships a 2 no bundle increase and CI still shows green.

Cause: A misconfigured staticDistDir, a budgetPath pointing to a file that does not exist, or an assertion targeting an audit ID that does not appear in the report (e.g. a typo in ). LHCI does not always error loudly when an assertion ID matches nothing, it may silently skip it.

Fix: Run the deliberate regression test (Step 6) before you trust the gate. Also run locally to see which assertions were evaluated, which were skipped, and why.

Pitfall 6: Per page thresholds that are too coarse.

Symptom: Your home page has excellent performance but your dashboard has always been slow. The single shared gate is set to the dashboard's ceiling. When someone regresses the home page, the gate passes because the dashboard's permissive ceiling applies everywhere.

Fix: Use matchingUrlPattern to set separate assertion thresholds per URL pattern. Tighter for the marketing/acquisition path, looser for the authenticated app shell. A single catchall pattern misses route specific regressions.

Pitfall 7: Gating on PWA audits when you are not building a PWA.

Symptom: The gate fails every run because or audits are not applicable.

Fix: Use as your preset instead of. Or explicitly set the inapplicable audits to in your assertions block.

Terms Used.

budget.json
A JSON array file consumed by Lighthouse's core engine at audit time. Each entry targets a URL path pattern and specifies resourceSizes (KB), resourceCounts (integers), and optionally timings (ms) that pages must stay within. Produces the audit in the Lighthouse report.

LHCI assertions
Rules defined in lighthouserc.js (or equivalent YAML) under the assert.assertions key. Evaluated post run by the LHCI CLI against saved report JSON. Can check any audit's score, numericValue, or item length.

minScore
Assertion property that checks audit.score (a 0, 1 float). Fails if the score falls below this value.

maxNumericValue
Assertion property that checks audit.numericValue. Units depend on the audit: milliseconds for timing metrics, bytes for size audits. The most common source of unit confusion in LHCI configs.

maxLength
Assertion property that checks audit.details.items.length, the count of flagged items in a list type audit (e.g. number of render blocking resources).

preset
A named base configuration that LHCI provides (, ). Provides a full default assertion ruleset that you then selectively override.

Preset: requires perfect scores on all non performance audits, warns on performance metrics below 0.9. Practical starting point for most projects.

Preset: same as minus all PWA audits. Use when you are not targeting PWA capabilities.

aggregationMethod
Controls how LHCI combines multiple runs before evaluating an assertion. optimistic uses the best run (most lenient), pessimistic uses the worst (strictest), uses the run closest to the median performance score (most representative).

The LHCI aggregation method that selects a single representative run (whose performance score is nearest the median across all runs) and evaluates assertions against all metrics from that one run. Preserves metric correlation and is the recommended setting for gating.

matchingUrlPattern
A regex string in an assertMatrix entry that scopes an assertion block to URLs matching the pattern. Enables per route performance gates.

assertMatrix
An alternative to assertions in the LHCI config that accepts an array of objects, each with a matchingUrlPattern and its own assertions block. Enables different thresholds for different pages.

budgetPath
The assert config key that points LHCI to a budget.json file. Mutually exclusive with assertions in the same assert block.

warn vs error
The two severity levels for LHCI assertions. warn emits advisory output but lets CI pass; error fails the CI step. Use warn for metrics you are tracking but not yet enforcing, error for regressions you cannot ship.

Baseline minus variance threshold
The principled method for setting gate thresholds: measure your current real values, measure your run to run variance, set the gate ceiling at your observed maximum on green commits plus a small buffer. This ensures the gate catches genuine regressions without failing on noise.

Going Deeper.

The enforcement mechanism you have now built is only as good as the numbers feeding it. Read the LHCI source for assertion evaluation to understand exactly how selection works, especially the edge case where all five runs cluster at one value, the selected run may not intuitively feel like a "median." More importantly: everything in this lesson gates on lab data. A gate that passes is not a guarantee that real users are having a good experience. The next rung, L10, treats Lighthouse as one instrument in a full quality program, where lab data drives the gate and field data from CrUX drives the verdict on whether the gate is calibrated correctly. A green gate on a bad CrUX distribution is the sign that your thresholds are too loose; L10 shows you how to close that loop.

To go deeper on assertions API specifics, the canonical reference is the LHCI configuration documentation at https://github.com/GoogleChrome/lighthouse ci/blob/main/docs/configuration.md. For budget.json schema, see https://web.dev/use lighthouse for performance budgets and https://github.com/GoogleChrome/lighthouse/issues/15203 for ongoing discussion about the future of budgets in Lighthouse core. Both surfaces are actively maintained; always verify exact field names against your installed versions.


Part 14. A Quality Program That Ships.

A Quality Program That Ships.
A green score is not a goal: a quality program gates on lab, judges success by field, and prioritizes by impact, not by audit count.

Tier: Master Lesson handle: Author a one page web quality program doc for a team: which budgets gate CI, which CrUX metrics define success, the fix prioritization formula, the regression/exception policy, and how lab gates and field monitoring reconcile, defensible to both an engineer and a PM.

Intuition.

Imagine a hospital that measures patient health only inside its own building. The nurses track every patient's vitals perfectly while they are admitted. The discharge paperwork is immaculate. But the hospital has no outpatient follow up, no readmission tracking, no community health data. Patients walk out the front door and nobody knows whether they recovered or collapsed on the way home.

That is a Lighthouse only performance program. The lab scores are clean. CI is green. But the score is a measurement taken in a controlled room under artificial conditions, a mid tier Android phone, a throttled 4G connection, an empty browser cache, a datacenter in one geography. The moment real users, on an iPhone 16 Pro over fast wifi in Tokyo, or on a four year old Galaxy on 3G in rural Brazil, actually load the page, your lab score stops being evidence of anything.

The inverse failure is equally common: teams that read CrUX data, see that p75 LCP is 3.8 s, feel bad about it, and have no mechanism for stopping the next regression from shipping. Field data tells you whether users are hurting. It does not tell you which commit hurt them, or which PR to block.

A quality program that ships wires both instruments together:
Lab (LHCI) is the gate: it runs on every PR, blocks regressions before they reach production, and gives engineers a fast, actionable feedback loop.
Field (CrUX / RUM) is the scoreboard: it tells you whether your interventions moved the needle for real users, and it is the only honest answer to the PM question "is our product fast?"

Everything else in this lesson, prioritization, exception policy, third party budgets, multi page auditing, communicating to stakeholders, is scaffolding around that central distinction.

What's Actually Happening.

The lab, field reconciliation loop.

Lighthouse runs in a controlled synthetic environment. Every variable that makes real performance hard to measure, device heterogeneity, network variance, geographic CDN spread, browser version diversity, ad and chat scripts that load differently per session, is held constant or simulated. That is its power for catching regressions. It is also why you cannot claim a lab number as a user experience outcome.

The Chrome UX Report (CrUX) is the complementary instrument. It is an opt in dataset aggregated from real Chrome sessions, reported at the 75th percentile over a rolling 28 day window. The three Core Web Vitals it tracks, Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS), are the metrics Google uses for Search ranking signals. Their "good" thresholds are:

As of the May 2026 CrUX release, approximately 55.9% of tracked origins pass all three Core Web Vitals. Individual metric pass rates were roughly 68.6% for LCP, 81.3% for CLS, and 86.6% for INP, confirming that LCP remains the most commonly failed metric at scale. (Always verify current figures at developer.chrome.com/docs/crux since the rolling window updates monthly.)

CrUX has a coverage requirement: a URL or origin must have enough traffic to appear in the dataset. Low traffic pages, pages behind authentication, and newly launched routes may have no CrUX data at all. For those, lab is not a fallback, it is the only instrument you have, and you should say so clearly to stakeholders.

The closed loop: lab gates block regressions before merge; field data confirms whether the gates actually protect users.

The Lighthouse v12 scoring landscape.

Lighthouse 12 (released April 2024, now shipping in PageSpeed Insights and LHCI 0.15.x) made two structural changes worth internalizing:
PWA category removed. The Progressive Web App category no longer exists. If your LHCI configuration asserts on it, it will fail or silently no op depending on how you wrote the assertion. Remove those assertions.
Performance metric weights (v12): FCP 10%, Speed Index 10%, LCP 25%, Total Blocking Time 30%, CLS 25%. TTI is no longer scored. TBT remains the lab proxy for INP, it measures main thread blocking, which is the root cause of slow interactions, but its relationship to real INP values is correlational, not causal. Verify current weights at developer.chrome.com/docs/lighthouse/performance/performance scoring before setting assertion thresholds, because weights shift between major versions and each shift moves scores non linearly.

A version upgrade to Lighthouse itself can move your score by several points with no code change on your part. This is the "scoring change out from under you" problem. The program level defense: pin the Lighthouse version in your LHCI config ( or a fixed package version in CI), and establish a deliberate upgrade window, a sprint where you bump the version, re baseline all budgets, and communicate the score change to stakeholders as infrastructure rather than regression.

Fix prioritization: the impact weighted ROI formula.

Every audit report gives you a list of "opportunities" with estimated savings. Resist the instinct to work top to bottom by estimated saving. The right prioritization formula asks three questions in sequence:

Weighted score impact is a function of which metric improves and by how much. Because TBT and LCP together account for 55% of the performance score, an improvement that shaves 200 ms from TBT moves the score more than the same wall clock saving on FCP (10%). Use the scoring calculator at unlighthouse.dev/tools/lighthouse score calculator to model this before committing sprint capacity.

User reach is the fraction of real sessions that will benefit. A fix that helps only Chrome on desktop helps 30, 40% of your traffic on a typical site; a fix that helps all browsers on all devices helps 100%. A fix to a checkout page that only 2% of users reach is lower reach than a fix to the homepage. Source this from your analytics, not intuition.

Effort is estimated engineer days to implement, review, and ship safely. "Remove unused CSS" sounds cheap until you discover 40,000 lines of a legacy CSS framework are entangled with 12 product teams. Adjust effort estimates upward for any change that touches shared infrastructure.

The formula is not meant to produce a precise decimal ranking, it is a forcing function for explicit reasoning. When two engineers disagree on what to do next, fill in the formula together. The conversation it generates is more valuable than the number.

Third party scripts and unownable code.

Third party scripts, analytics, chat widgets, A/B testing platforms, advertising SDKs, social embeds, are the most politically charged topic in any web quality program. They often account for 30, 60% of total JavaScript bytes and can introduce layout shifts, long tasks, and render blocking behavior that you cannot fix in your own codebase.

The honest policy has two parts:

In your budget: Track third party payload separately. The budget.json format supports a resource type for both size and count. LHCI assertions can gate on and. Set these budgets to reflect what you have negotiated, not aspirational minimums that will be ignored, and include a named exception list for scripts that are business critical and contractually locked. The exception list must be reviewed on a schedule (quarterly is a reasonable default); scripts that were business critical two years ago are often orphaned or redundant.

In your field monitoring: Use CrUX or a RUM tool that can partition by URL pattern to separate pages with heavy third party load from pages without. If your marketing team homepage has an INP of 450 ms because of an ad bidding script that cannot be removed, document that separately from your product's INP, and report them separately to stakeholders. Combining them gives a misleading average that satisfies no one and guides no decision.

One practical technique: load third party scripts using async or defer, or via a facade pattern (render a static placeholder until the user interacts). This shifts the impact from load time metrics (LCP) toward interaction time metrics (INP), which is usually a better tradeoff. Lighthouse's "Reduce third party usage" diagnostic identifies the specific culprits and their main thread cost.

Auditing at scale: multi page programs.

LHCI audits the URLs listed in your lighthouserc.js urls array. For a small site, manually maintaining that list is fine. For a large site with hundreds of routes, e commerce product pages, CMS driven articles, user generated content pages, it is not.

Two tools address this:

Unlighthouse (unlighthouse.dev) is an open source CLI that crawls your sitemap or internal links and runs Lighthouse against every discovered URL in parallel. It surfaces aggregated results in a real time dashboard and can be integrated into CI. For a large site audit (quarterly health check, pre launch sweep), Unlighthouse is the right tool. For PR level gating, it is usually too slow and too broad, you gate on representative sample URLs, not all URLs.

Sampling strategy for CI gating: Pick three to five representative URLs that cover the performance spectrum of your product: the critical path landing page (highest traffic), one authenticated interior route (logged in users), one content heavy page (article or product detail), and one conversion page (checkout or sign up). Gate CI on those. Run a full Unlighthouse sweep on a schedule (weekly or pre release) to catch route specific regressions outside the CI sample.

The risk of sampling is that a regression on an un sampled route ships undetected. Mitigate this by monitoring CrUX at the URL level (not just origin level) for your highest traffic pages, and by expanding your CI URL sample when a new route type is introduced.

When Lighthouse is the wrong tool.

Lighthouse measures a specific thing: the load time and interaction readiness of a page as experienced by a simulated client on first visit. It cannot measure:
Server side performance: database query time, API latency, cold start behavior on serverless functions. Use APM tools (Datadog, New Relic, OpenTelemetry traces) for these.
Sustained interaction performance: what happens after 30 minutes of use, memory growth, frame rate degradation on scroll, WebGL rendering stalls. Use browser profiling tools and RUM for these.
Real device diversity: Lighthouse simulates one device profile. A RUM tool that collects from actual user sessions captures iPhone SE, low end Android, older Macs, high latency connections. CrUX approximates this at aggregate level; a proprietary RUM tool gives you segmented breakdowns.
Business outcomes: Lighthouse cannot tell you whether a 200 ms LCP improvement increased conversion rate. That requires an A/B test or a before/after analysis with business metrics. The performance becomes business outcome link is real, Google's research and case studies on web.dev document it, but it is an inference, not a direct Lighthouse output.

When someone asks "is our product fast?", the honest answer requires CrUX or RUM data, not a Lighthouse score. The score is evidence of process quality (you have a gating mechanism, regressions are caught), not evidence of user experience quality.

The Workflow (Copy This).

This is a sequenced plan for standing up a quality program from scratch. Execute in order; each step produces an artifact the next step depends on.

Step 1: Baseline your current state (Week 1)

Run five LHCI median runs (from L9: never use a single run) against your representative URL sample. Record the p50 value for each metric and the numeric audit values for LCP, TBT, and CLS. Also pull your CrUX origin level p75 for LCP, INP, and CLS from PageSpeed Insights or the CrUX API. You now have two baselines: lab and field. Document them in a shared location your team can reference.

Step 2: Set CI budgets grounded in variance (Week 1)

Apply the L9 variance rule: your assertion thresholds should be set at. This makes a single noisy run non fatal while making a true regression (a shift in the distribution) a build failure. For metrics where you are already failing the "good" threshold in field data, set the lab threshold at the level you need to reach in lab to have a reasonable chance of moving field data, typically the "good" boundary minus a margin of 15, 20% to account for lab to field divergence.

Step 3: Write the one page quality program doc (Week 2)

This is the lesson's deliverable. See "Produce the Artifact" below for the full template.

Step 4: Instrument field monitoring (Week 2)

Set up CrUX monitoring on a schedule. The simplest approach is a weekly script that calls the CrUX API and logs origin level and URL level p75 values to a spreadsheet or dashboard. Google Search Console's Core Web Vitals report gives the same data with a visual interface and groups failing URLs by issue type. For teams that need segment level data (by device type, geography, or user cohort), evaluate a paid RUM tool, DataDog, New Relic Browser, SpeedCurve, or Calibre are common choices. Check current pricing directly with each vendor.

Step 5: Define the regression policy and exception process (Week 2)

A regression policy answers: when a CI gate fails, who decides whether to (a) fix it before merging, (b) merge with a temporary exception, or (c) update the budget? Write this down. A policy without a decision owner is decoration. A suggested starting policy:
Category A (metric exceeds threshold by 1 SD): Automatic warning, merge allowed, engineering lead notified, fix required within one sprint.
Category B (metric exceeds threshold by 1, 3 SD): Build fails. Engineer must either fix or open a budget exception request.
Budget exception request: A short doc naming the metric, the regressing change, the business justification, the expected field impact, and the timeline for remediation. Approved by engineering lead + PM. Tracked in your issue tracker. Maximum 30 day expiry.
Category C (metric exceeds threshold by 3 SD): Build fails, merge blocked without exception. Requires VP level sign off.

The exception process is not a loophole, it is a paper trail. Every exception that expires without remediation is a data point for your quarterly review.

Step 6: Establish the quarterly review cadence (Ongoing)

Every quarter: review all open exceptions, check whether field CrUX data moved in the direction lab changes predicted, re run Unlighthouse on the full site, and evaluate whether the Lighthouse version should be bumped. The version bump should be treated as a planned event (budget re baselining takes a full day), not an ad hoc dependency update.

Produce the Artifact.

Below is the one page quality program template. Fill in the bracketed sections with your project's values. Keep it to one page, if it grows beyond that, you have a design document, not a program policy. The one page constraint forces prioritization and makes it legible to non engineers.

Pitfalls.

Pitfall 1: Reporting the lab score as user experience

The fix: Never say "our performance is 94" to a PM or executive. Say "our lab score is 94, which means our CI gate is healthy; our field LCP is 2.1 s at p75, which means 75% of real users load the main content in under 2.1 s." The lab score is a process metric. Field p75 is the user experience metric. Keep them in separate sentences.

Pitfall 2: Setting thresholds at "good" boundaries from day one

If your current LCP is 3.8 s and you set the CI threshold at 2.5 s, every PR fails immediately. Nothing ships. Engineers circumvent the gate. The fix: set thresholds at to catch regressions from your actual state, and use the fix prioritization formula to make a roadmap toward the "good" boundary. A gate that is never red is useless; a gate that is always red is also useless.

Pitfall 3: Gating on the overall performance score

The overall score is a composite of five weighted metrics. A regression in TBT can be masked by an improvement in CLS, producing the same score despite a real user facing regression. Gate on individual metric thresholds (, ), not on. The composite score is for trending and communication, not gating.

Pitfall 4: Ignoring the Lighthouse version as a variable

A major Lighthouse version bump can shift scores by 5, 10 points with no code change. If you treat this as a regression, you create panic and erode trust in the gate. The fix: pin the version, plan an upgrade window, re baseline, communicate it explicitly as "infrastructure change, not regression." See L9 for the mechanics of pinning.

Pitfall 5: Treating third party script budgets as aspirational

Setting a third party byte budget that the marketing team's tag manager immediately violates, then quietly ignoring the failure, is worse than having no budget. It signals that the gate is negotiable. The fix: negotiate the budget before writing it, get PM buy in on the limit, and enforce exceptions through the documented exception process, not through silently raising the threshold.

Pitfall 6: Conflating CrUX origin level and URL level data

A high traffic homepage can pull the origin level LCP into "good" territory while an equally important (but lower traffic) checkout page is in "poor." The fix: monitor URL level CrUX data for your top ten to twenty highest traffic and highest conversion URLs separately. If a URL falls below the CrUX traffic threshold and drops out of the dataset, escalate it to your lab sample.

Pitfall 7: Forgetting that INP is not in Lighthouse's scored metrics

Lighthouse scores TBT as a proxy for INP (main thread blocking correlates with slow interactions), but TBT and INP are not the same thing. A page can have low TBT and high real world INP if the interaction overhead comes from JavaScript execution triggered after load (React re renders, complex event handlers, synchronous XHR on click). Gate on TBT in lab, monitor INP in field, and use the browser's Performance panel or a RUM tool to diagnose INP specific issues that lab cannot surface.

Pitfall 8: Letting the exception list accumulate indefinitely

If exceptions never expire, the exception list becomes the real budget. Set a 30 day maximum, track them in your issue tracker, and review them at every sprint demo. An exception that has renewed three times without remediation is a signal that the budget is wrong or the fix is blocked by something organizational, surface that explicitly.

Terms Used.

CrUX (Chrome UX Report): Google's public dataset of real world web performance data, aggregated from opted in Chrome sessions and reported at the 75th percentile over a rolling 28 day window. Covers LCP, INP, CLS, FCP, and TTFB at origin and URL level.

p75 (75th percentile): The value below which 75% of measured sessions fall. CrUX reports p75 because Google's "good" thresholds are evaluated at p75: a page "passes" a Core Web Vital only if the 75th percentile of real sessions meets the threshold.

Lab data: Performance measurements taken in a controlled synthetic environment (Lighthouse, WebPageTest). Variables like device, network, and cache state are held constant. Used for catching regressions and diagnosing causes.

Field data: Performance measurements collected from real user sessions in the wild (CrUX, RUM tools). Reflects actual device diversity, network conditions, and geography. Used for assessing true user experience.

RUM (Real User Monitoring): A category of tools that instrument the browser's performance APIs inside real user sessions and stream the data to a collection endpoint. Provides segment level data (by device, geography, cohort) that CrUX aggregates away.

INP (Interaction to Next Paint): The Core Web Vital measuring the delay between a user interaction and the next frame painted in response. Replaced FID in March 2024. The "good" threshold is ≤ 200 ms at p75.

TBT (Total Blocking Time): Lighthouse's lab proxy for INP. Measures the total duration of long tasks (tasks exceeding 50 ms) on the main thread between FCP and TTI. Correlates with slow interactions but is not equivalent to INP.

Fix prioritization formula. A framework for ordering fixes by expected ROI rather than by estimated saving size.

Regression policy: A documented decision tree specifying who decides whether a CI gate failure is fixed, excepted, or grounds for a budget update.

Exception request: A short structured document justifying why a regressing change may merge despite a CI gate failure. Must include a remediation timeline and expiry date.

Unlighthouse: An open source tool that crawls a site's full URL set and runs Lighthouse against every discovered page in parallel, surfacing aggregated results in a dashboard. Used for site wide audits; not a replacement for PR level LHCI gating.

Sampling strategy: The practice of selecting a small representative subset of URLs for CI gating, because running Lighthouse on every page of a large site per PR is impractical. Balanced with periodic full site sweeps via Unlighthouse.

Version pinning: Fixing the Lighthouse version in CI configuration so that upstream version bumps do not silently change baseline scores. Requires a planned upgrade window when bumped.

Going Deeper.

Lighthouse version changelog: github.com/GoogleChrome/lighthouse/blob/main/changelog.md, read before every major version bump.

CrUX API guide: developer.chrome.com/docs/crux/guides/chrome ux report api, covers URL level and origin level queries, the response shape, and how to automate monitoring.

web.dev, The most effective ways to improve Core Web Vitals: web.dev/articles/top cwv, a prioritized fix list from Google's own research, updated periodically. Start here when the prioritization formula points at LCP or INP and you need concrete implementation options.

web.dev, Business impact of Core Web Vitals: web.dev/case studies/vitals business impact, documented case studies (Vodafone, iCook, others) mapping CWV improvements to conversion rate, revenue, and ad revenue. Essential for the PM conversation.

LHCI configuration reference: googlechrome.github.io/lighthouse ci/docs/configuration.html, authoritative source for assertion syntax, budget.json format, and the urls sampling config.

Unlighthouse: unlighthouse.dev, for multi page auditing and bulk Lighthouse testing documentation.

SpeedCurve / Calibre / DebugBear: Three commercial tools that combine synthetic monitoring (Lighthouse based) with RUM and CrUX integration in a single dashboard. Evaluate when the manual CrUX API + LHCI combination becomes operationally expensive to maintain.

This is lesson 10 of 10 in the Lighthouse, Web Quality Auditing guide. There is no next rung. The program you have built by this point, gating on lab, judging by field, prioritizing by ROI, enforcing with policy, is the complete instrument. The work now is maintaining it: quarterly reviews, version upgrades, budget renegotiations, and the ongoing practice of translating metric movement into language that engineers and PMs can both act on.


Part 15. Debug.

Lighthouse, Web Quality Auditing: Debugging at Staff Level.
When the score is wrong, the gate is flaky, or the fix didn't move the field, the staff level playbook for debugging the measurement as rigorously as you'd debug the code.

Most Lighthouse "bugs" are not bugs in the page. They are bugs in how you measured it, or a genuine gap between what the lab saw and what real users lived. The staff skill in this domain is refusing to trust a number until you know which number it is, lab or field, single run or median, this machine or Google's, this version or last version. This doc is the playbook for when quality signals go sideways: the failure taxonomy, the triage order, how to cut the search space, the nightmare bugs, the false trails that fool everyone, and when to stop root causing and stabilize.

Ground yourself in the vocabulary first in./concepts.md; know the instruments in./tools.md.

How this layer fails.

Lighthouse debugging is unusual because the "system under test" is a measurement pipeline sitting on top of a browser sitting on top of your page. Failures cluster into distinct families:
Variance failures. The score changed but the page didn't. Run to run noise from server jitter, third party timing, JavaScript non determinism, and CPU contention on the host, especially brutal on shared CI runners, makes a single run meaningless. The failure mode is treating one number as signal and chasing a "regression" that is pure noise.
Lab vs field divergence. The lab is green and the field is red, or the reverse. This is not a malfunction, it's the two datasets correctly reporting different realities. The failure is interpreting it wrong: "fixing" the lab number when the real user problem lives somewhere the lab structurally cannot see (device diversity, warm caches, real interactions, network variability).
Configuration drift. Two people, two machines, two numbers, different form factor, throttling method, Chrome version, extensions, or cache state. The report is "correct" for its conditions; the conditions just weren't the same. Most "Lighthouse is inconsistent" complaints are actually this.
Version boundary shifts. A score moved with zero code change because Lighthouse itself changed, a weight was re tuned, a metric redefined, audits regrouped into Insights, a category removed. The pipeline moved the goalposts under a stationary page.
Throttling model failures. The default simulated throttling (Lantern) is a projection, not a measurement. When a page defeats the model's assumptions, heavy long tail third party requests, unusual main thread patterns, the projected metrics diverge from what real throttling would produce, and you're debugging a model artifact, not the page.
Reachability / measurement integrity failures. Lighthouse audited something other than what you think, a login wall, a bot detection page, a geo redirect, a consent banner blocking render, a cold cache when users have warm ones. The score is real; it's just measuring the wrong page state.
Insight misattribution. The estimated savings number sent you down the wrong hole. Insight savings are upper bound model outputs, not guarantees, treating them as precise predictions leads to fixes that don't pay off. See./lessons/L07 reading insights and diagnostics.md.

The triage sequence.

The first fifteen minutes have a fixed order, and the order exists to eliminate the cheap, common explanations before the expensive, rare ones. Do not skip ahead, most of the time you stop at step 2 or 3.

First: establish which number you're even holding. Before anything else, name the dataset. Is this lab or field? A single run or a median? From your machine, CI, or PSI/Google's hardware? Which Lighthouse version? A staff engineer will not debug a number they can't classify, because half the "regressions" evaporate the moment you realize you compared a local single run to a Google hosted PSI run. This costs thirty seconds and resolves the plurality of incidents.

Second: rule out variance. Run it again, three to five times, take the median, look at the spread. If the "regression" is inside the run to run range, there is no regression; there is noise, and you're done. This is step two because variance is the single most common false alarm and it's nearly free to test. Only once the median is stable is a movement real. (./lessons/L06 throttling variance and reproducibility.md.)

Third: rule out configuration and version drift. If the median genuinely moved, ask what else changed besides the code. Different Chrome/Lighthouse version? Different throttling method or form factor? Extensions on? A CI runner change? Diff the conditions before you diff the page. A version bump that re weighted the score is a five minute lookup that saves a day of hunting for a code cause that doesn't exist.

Fourth: confirm you measured the right page. Open the report's final screenshot and the requests list. Did it capture your actual page, or a consent wall / login / error / bot page? Is the cache state what you intended? Only after this do you trust the audit content.

Fifth: now read the findings, and confirm them in a trace. With a stable, correctly configured, right page median in hand, read the top Insight by estimated savings, then validate it in the Performance panel trace before committing engineering time. The savings number is an upper bound; the trace is the truth.

The logic of the order: each step is cheaper and more common than the one after it. You spend your expensive attention (reading traces, planning fixes) only on numbers that survived the cheap filters.

Localizing the fault.

The domain's central question is always where is the real cost, and there are specific ways to halve the search space:
Bisect lab vs field first, it's the biggest cut. The very first split is "is this a lab problem or a field problem?" PSI answers it in one screen. If the lab is fine and only the field is bad, you've eliminated everything the lab can measure and localized to the field only causes, device diversity, warm cache, real interaction (INP), network variability. That single split removes half the possibility space instantly.
Bisect the metric, not the page. A performance score is a weighted sum of six metrics. Read which metric is red before touching anything, a bad TBT and a bad CLS have entirely disjoint root cause sets (main thread JavaScript vs layout instability). Identifying the drag metric via the scoring calculator cuts you from "the page is slow" to "the main thread is blocked," which is a different investigation with different tools.
Bisect the resource set. Once you know the metric, the Insight points at a cluster of resources or elements. For LCP, the / Insights split the LCP time into phases (time to first byte, resource load delay, load time, render delay), that phase breakdown is the bisection, telling you whether the problem is the server, the resource discovery, the download, or the render. For CLS, the culprits Insight names the specific shifting elements. Let the Insight partition the page for you.
Bisect across routes to find shared vs local causes. If one route is slow, the cause is likely on that route. If many routes regressed together, the cause is almost certainly shared, a common header, a global script, a layout component, a new third party tag. A multi route sweep (Unlighthouse / LHCI url arrays) that shows a cluster of routes failing identically localizes you straight to shared code.
Bisect the throttling model. When you suspect a Lantern (simulated) artifact, run the same URL under (applied throttling). If simulated and applied disagree sharply, the fault is in how the model projects this page, not in a broad page problem, and the delta itself tells you the page has characteristics the simulation mishandles.
Bisect time with report archives. When "it used to be fast," pull the archived JSON reports and binary search the history for the run where the metric jumped, then align that date with your deploy log. The report before the jump and the report after it, diffed at the per audit level, name the change.

The hard bugs.

The CI heisenbug, green locally, red in CI, and never the same twice. Your gate fails intermittently and no one can reproduce it on their laptop. The cause is almost always variance amplified by a shared CI runner: noisy neighbors steal CPU mid run, inflating TBT and LCP unpredictably. A staff engineer corners it by raising the sample (numberOfRuns 5+, median), loosening the gate to reality (threshold at, derived from measured CI variance, not a round 90), and pointing collection at a static build so a slow staging server can't be the variable. If it still flakes, the runner itself is the bug, pin resources or move to a dedicated runner. You do not fix a heisenbug by tightening the gate; you fix it by measuring the noise floor and setting the gate above it.

The invisible INP regression, field only, lab blind. Interaction latency degrades for real users but every lab run stays green, because Lighthouse never clicks anything and only proxies INP through TBT. TBT and INP can diverge completely: a page with low blocking time during load can still have a catastrophic click handler. A staff engineer corners this by refusing to rely on the lab for interaction, RUM with web vitals.js measuring real INP, tagged by release, so the regression is visible and attributable in production days before CrUX would show it. The lesson is structural: when the metric requires interaction, no synthetic run will ever catch it.

The phantom regression from a version bump. The score drops, everyone hunts the diff, and there is no code cause, Lighthouse itself changed the weights, redefined a metric, or regrouped audits. This is a prod only of the toolchain bug: it only appears when the version floats. Corner it by pinning the Lighthouse/Chrome version in CI, treating upgrades as deliberate reviewed events with an explicit re baseline, and always checking the version delta in triage step three before spelunking the code.

The warm cache mirage. The lab (cold cache, first visit) shows a slow FCP/LCP that real users, mostly returning visitors with warm caches, never experience, so you burn effort optimizing a first load path that a small fraction of traffic hits. The inverse also bites: users on cold caches suffer a path your warm local runs never show. Corner it by deciding and controlling cache state deliberately for each question, and by weighting the fix against the CrUX/RUM split of new vs returning visitors, optimize the load state your actual traffic experiences.

The third party time bomb. A vendor script you don't own regresses overnight, their CDN got slower, they shipped a heavier bundle, and your scores fall with no change on your side. It's maddening because you can't fix their code. A staff engineer corners it by isolating the third party in a trace to prove the cost is theirs, quantifying it, and then applying the levers you do own: defer/async loading, facade patterns, or a warn not error assertion carve out for third party audits so their volatility doesn't red your builds while you negotiate or replace the vendor.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The score dropped, so we regressed the code." Not until you've ruled out variance and version drift. The plurality of "regressions" are one run noise or a Lighthouse upgrade. Chasing the code first is the domain's single most common wasted day.
"Estimated savings says 1.2s, so this fix gives us 1.2s." Insight savings are upper bounds under best case assumptions, not predictions. Teams commit a sprint to a fix promising a big number and land a fraction of it. Treat savings as ranking signal, confirm the real cost in a trace, and set expectations at "up to," never "will."
"Lab is green, so users are fine." The lab cannot see device diversity, warm caches, network variability, or real interaction. A green lab score coexisting with failing field CWV is normal, not contradictory. Believing the lab over CrUX is how teams ship a "fast" site users experience as slow. (./lessons/L05 lab versus field the crux divergence.md.)
"TBT is fine, so interactivity is fine." TBT is a load phase proxy for INP, not INP itself. A page can have great TBT and terrible real INP from a heavy handler on a specific interaction. Only field INP tells you the truth about interactivity.
"Our field CWV got worse, so our latest deploy broke it." CrUX is a 28 day rolling p75 window, it lags and smooths. A movement today reflects weeks of traffic, possibly a seasonal device mix shift or a change from before your deploy. Correlating a CrUX move to a single recent release without RUM to pinpoint it is a classic misattribution.
"PSI's lab score doesn't match our CI, so one is broken." They run on different hardware and networks by design. The absolute numbers are supposed to differ; only the trend within each surface is comparable. Chasing that gap is chasing nothing.
"The homepage scores great, so the site is fast." One URL is not the site. The homepage is often the most optimized page and the least representative of checkout, search, or product routes where the money and the real cost live.

When to stop debugging.

Root causing is a luxury of a stable system. When quality is actively harming users or blocking the team, a staff engineer stops hunting the cause and stabilizes first, then investigates from safety.

Mitigate or roll back first when:
A real user CWV regression is live and worsening (confirmed in RUM, not just a wobbly lab number). If a bad deploy is degrading field INP or LCP for real traffic, roll it back now. The field harm is accruing every minute; the root cause will still be there to study once users are safe. Do not root cause a live regression on the users' time.
A flaky quality gate is blocking every PR. If LHCI is red from variance and nothing can merge, the pipeline is the incident. Drop the gate to warn, or widen the threshold to the measured noise floor, so the team unblocks, then fix the variance properly (more runs, static build, dedicated runner) as a separate, non urgent task. A gate that blocks good code is worse than no gate.
A third party regression you don't control is failing builds. Carve it to warn, unblock, and pursue the vendor fix or replacement on a normal cadence. Don't let code you can't touch hold the pipeline hostage.
The cost of continued investigation exceeds the cost of the symptom. A two point score wobble on a low traffic route is not worth a day. Mitigate (accept, widen the gate, note it) and move on.

Preserve evidence while you stabilize, the discipline that separates a rollback from a cover up:
Archive the failing report's full JSON before you roll back, not just the score. The per audit detail is what lets you diff the bad state against the good one later; the number alone is useless for post hoc analysis.
Snapshot a Performance panel trace of the bad state if you can capture one, so the specific resource/task cost survives the rollback.
Record the exact conditions, version, form factor, throttling, run count, cache state, timestamp, commit SHA, so the post incident repro is deterministic.
Note the RUM/CrUX field readings at the moment of mitigation so you can later confirm the rollback actually helped real users, closing the loop the mature quality program (L10) is built around.

The staff judgment: stabilize on the users' behalf immediately, but never destroy the evidence that lets you prevent the next occurrence. A rollback that discards the failing report is a bug you'll ship again.

See also./tools.md, the instruments this playbook wields./concepts.md, the ten rung ladder and every underlying idea./web performance/ index.md, the wider performance discipline./debugging/ index.md, general systematic debugging method this specializes./incident response/ index.md, mitigate first, preserve evidence discipline at org scale


Part 16. Tools.

Lighthouse, Web Quality Auditing: Tools.
The staff engineer's instrument panel, every Lighthouse adjacent tool, what question it actually answers, and the one you reach for when the page is already on fire.

Lighthouse is not a single tool; it is a family of surfaces that all wrap the same audit engine but expose it under wildly different conditions, different throttling, different data sources, different blast radius. The junior mistake is treating "run Lighthouse" as one action. The staff move is knowing that the DevTools panel, the CLI, PageSpeed Insights, and LHCI can all report on the same URL and legitimately disagree, because each answers a different question. This doc is the map of which instrument answers which question, and how to have them configured before the incident that needs them.

If the vocabulary here is unfamiliar, lab vs field, TBT, CrUX, simulated throttling, read./concepts.md first. This page assumes it.

The toolbox at a glance.

Core tools, deeply.

DevTools Lighthouse panel.

What it is: The audit engine embedded in Chrome DevTools (F12 becomes Lighthouse tab). One click produces the four category scores, the six metric performance strip, and the grouped Insights.

How a staff engineer actually uses it: Not for the score. The score from a DevTools run is the least trustworthy number Lighthouse produces, because it inherits everything wrong with your local machine, background tabs, extensions eating CPU, your fast dev laptop that no real user owns. A staff engineer uses the panel as a fast qualitative diff: run it before a change, run it after, and read whether the same Insights appear, disappear, or change rank. You are looking at the shape of the findings, not the digits. Always run it in an incognito window with extensions disabled, because ad blockers and password managers inject into the page and silently move your numbers.

One power move: Use the panel to generate the report, then click into the DevTools Performance panel on the same load, the Lighthouse trace and a manual trace are the same underlying data, so you can go from "Lighthouse says LCP is slow" to "here is the exact network request and the exact main thread task that caused it" without leaving the browser.

Blind spot: It cannot tell you anything about real users. It is a single synthetic run on one machine with a cold cache and no interaction. A green DevTools score is fully compatible with failing Core Web Vitals in the field, see./lessons/L05 lab versus field the crux divergence.md. It also can't give you a stable number: run it three times and watch it wobble.

Lighthouse CLI.

What it is: The same engine as a command line program. runs an audit and opens the HTML report; no global install needed.

How a staff engineer actually uses it: As the reproducible Lighthouse. The CLI is where you control the variables the DevTools panel hides, you pin the throttling method, choose the form factor, restrict to the categories you care about, and emit machine readable JSON you can store and diff across time. The staff habit is to never trust a single CLI run either: you run the same URL several times and take the median, because run to run variance is real and a single number is noise (this is exactly what./lessons/L06 throttling variance and reproducibility.md drills). Output JSON with and archive it; the JSON is the ground truth that the pretty HTML is rendered from.

One power move: When you suspect the default simulated throttling model (Lantern) is misleading you, re run with to apply real request level throttling instead of a projection. When the two methods disagree sharply, that gap is itself the finding, it usually means something in the page defeats the simulation's assumptions (long tail third party requests, non deterministic JS). Describe the flag's job in your own runbook rather than memorizing every option; check for the exact spelling, since flags shift between majors.

Blind spot: Like the DevTools panel, it is lab only, no field data, ever. It also cannot audit anything it can't reach: pages behind auth need explicit header or cookie injection, and single run CLI numbers are just as noisy as the panel's. The CLI gives you control and reproducibility, not realism.

PageSpeed Insights (PSI).

What it is: Google's hosted wrapper at pagespeed.web.dev. You paste a URL; Google runs a fresh lab audit on its own infrastructure and pulls the page's CrUX field data, showing both on one screen.

How a staff engineer actually uses it: As the lab vs field reconciliation surface, the single most important diagnostic in the whole toolbox, because it is the only place both datasets sit side by side. When someone says "our Lighthouse score is 95 but users complain the site is slow," PSI is where you prove or disprove it in thirty seconds: the lab column shows the synthetic score, the field column (labeled as CrUX) shows what real users at p75 actually got over the trailing 28 days. The gap between those two columns is the investigation.

One power move: PSI exposes CrUX at two granularities, URL level (this exact page) and origin level (the whole domain averaged). When URL level data is missing (the page lacks enough Chrome traffic to clear CrUX's eligibility threshold), PSI falls back to origin level. Reading which one you're looking at prevents the classic error of attributing the whole domain's field numbers to the one page you're staring at.

Blind spot: Its lab run happens on Google's hardware under Google's network, so its lab score will not match your DevTools or CI numbers, don't chase that difference, it's expected. And its field data is CrUX: aggregated, 28 day lagged, p75 only, Chrome only. It cannot tell you what happened this morning, cannot segment by your user cohorts, and shows nothing for low traffic pages. For fresh, segmented field truth you need your own RUM.

CrUX (Chrome UX Report).

What it is: Google's public dataset of real user metrics from opted in Chrome users, aggregated into a rolling 28 day window at the 75th percentile. Reachable through PSI, the CrUX Looker Studio dashboard, and the CrUX BigQuery tables.

How a staff engineer actually uses it: As the definition of "did it matter." Lab scores are a proxy; CrUX is the outcome. A staff engineer wires CrUX into the quality loop so that every lab fix has a field consequence you can point to weeks later. For trend analysis you go past PSI's single snapshot view into the BigQuery dataset, where you can chart your origin's p75 LCP/INP/CLS month over month and correlate movements with your release timeline.

One power move: Query the CrUX BigQuery history tables to build a month over month p75 trend for your origin, then overlay your deploy dates. This turns "we think the November optimization helped" into "p75 LCP dropped from 3.1s to 2.4s in the two CrUX windows following the Nov 12 deploy", the difference between an opinion and evidence in a leadership review.

Blind spot: CrUX is lagged (up to 28 days of smoothing), coarse (p75 only, no arbitrary percentiles), Chrome desktop and Android only (no Safari, no iOS WebViews), and absent entirely for low traffic pages. It cannot attribute a regression to a specific user action, and it will never be your real time alarm. It answers "how are real users doing overall," not "what broke at 2pm."

Lighthouse CI.

What it is: The automation harness. runs the three phase lifecycle, collect (audit N times), assert (check against thresholds), upload (store reports), driven by a lighthouserc.js/lighthouserc.json config.

How a staff engineer actually uses it: As the gate, but rolled out in the right order. The staff sequence is: first make LHCI run and report on every PR without failing anything, collect several weeks of baseline data to learn your real median and spread, and only then tighten assert thresholds into build failing gates derived from that measured baseline. Setting numberOfRuns to 3, 5 lets LHCI take the median automatically, which is the single most important knob for taming CI variance on shared runners. This whole progression is./lessons/L08 scripting lighthouse ci with lhci.md and the gating half is./lessons/L09 budgets and assertions as gates.md.

One power move: Point collect at a static build directory instead of a deployed URL, LHCI spins up its own local server, so your quality gate runs against the exact artifact the PR produced, with zero dependency on a staging environment being up. This removes an entire class of flaky "staging was slow today" failures.

Blind spot: LHCI runs Lighthouse, so it inherits every lab limitation, it will never catch a field only INP regression, because TBT is only a proxy for INP and CI never interacts with the page. It also amplifies variance: shared CI runners have noisy neighbors, so a gate set too tight fails on infrastructure jitter, not code. LHCI tells you "the lab number moved," never "users were harmed."

The Scoring Calculator.

What it is: A hosted what if tool. You enter hypothetical metric values (or load a real report's values) and it shows the resulting performance score in real time, using the current log normal curves and metric weights.

How a staff engineer actually uses it: As the prioritization instrument. Before touching code, you load the current metric values and ask: which single metric, moved to "good," buys the most points? Because the score is a weighted sum through non linear curves, the answer is rarely obvious, a metric that's already near good returns almost nothing, while the same effort on a metric sitting in the steep part of its curve can jump the score double digits. The mental model from./lessons/L03 the performance weighting model.md, rank by, is exactly what the calculator lets you verify visually.

One power move: Use it to kill low value work. When a PM demands "get LCP from 2.4s to 2.0s," plug it in and show that the already good LCP is on the flat part of its curve so the change buys 0 points, then show that fixing the red TBT metric buys 15. You've redirected the whole sprint with one screenshot.

Blind spot: It models the score, not reality. Its "if you improve X" is arithmetic on the curve, not a prediction that you can improve X or that doing so is cheap. And it says nothing about field data, a score you engineered up in the calculator can still fail CWV if the lab metric was never the real user problem.

Unlighthouse and multi route auditing.

What it is: Tooling (Unlighthouse, or LHCI configured with an array of URLs) that crawls or enumerates many pages and audits each, so you see quality across route types rather than one cherry picked URL.

How a staff engineer actually uses it: To defeat the single URL lie. Auditing only the homepage is how teams ship a beautiful homepage and a catastrophic checkout. A staff engineer audits one representative URL per route archetype, home, category, product, search, checkout, because their performance profiles differ enough that one budget can't cover them. When a shared component (a bloated header, a new analytics tag) regresses, a multi route sweep shows it hitting every page at once, which instantly localizes it to shared code.

One power move: Run a full site sweep and sort by score ascending, the worst routes bubble up, and a cluster of similar routes all failing the same way points straight at the shared layout or component they have in common, not at any one page.

Blind spot: Still lab. Auditing 500 URLs synthetically tells you nothing about which of those 500 real users actually visit, you can burn a sprint fixing a route nobody loads. Cross reference with CrUX/RUM traffic before acting, so effort flows to routes with real reach.

web vitals.js + RUM.

What it is: Google's JavaScript library, which measures the Core Web Vitals (including INP) in real users' browsers and reports them to an analytics pipeline you own.

How a staff engineer actually uses it: As the field instrument Lighthouse can't be. Lighthouse never interacts with the page, so it can only proxy INP via TBT. Real INP requires real clicks, so you instrument production with web vitals.js and stream the values to your analytics store. This is what gives you fresh (not 28 day lagged), segmentable (by device, geo, cohort, release) field data, and it's the only way to catch an interaction latency regression that the lab is structurally blind to.

One power move: Tag every web vitals beacon with your current release/build ID. Now a field regression is attributable to a specific deploy in your own dashboards, days before it would surface in CrUX, you close the lab becomes field loop from both ends.

Blind spot: It only measures browsers that load and run your JS, so it misses hard bounce and JS error sessions, and it needs an analytics backend and enough traffic for the numbers to be stable. It's continuous monitoring, not a pre merge gate, it tells you what already shipped is doing, never what a PR would do.

Choosing under pressure.

"The page feels slow and I need to know why, now." Start in the DevTools Lighthouse panel (incognito, extensions off) for the top Insights, then immediately jump to the Performance panel trace to confirm the specific resource or task. Two tools, five minutes, root cause in hand. Do not start in CI, it's too slow and too far from the actual load.

"Lab is green but users complain." Go straight to PSI. It's the only surface with lab and field side by side. If field is bad and lab is good, you have an INP problem the lab can't see, or a device/network/cache reality the synthetic run doesn't model, pivot to RUM to segment it.

"A PR might have regressed performance." LHCI against the PR's static build, median of 3, 5 runs, compared to your baseline. If it's red, pull the uploaded report artifact and read the Insight that moved, don't re argue the threshold in the PR, argue the finding.

"I have budget for exactly one fix, which one?" Scoring Calculator to find the highest leverage metric by score, cross checked against CrUX/RUM to confirm that metric is a real user problem on a high traffic route. Score leverage no user reach, not gut feel.

Setup that pays rent.

The incident is not the time to add instrumentation. Configure these before you need them, so that when quality goes sideways you're reading dials instead of installing them.
RUM with web vitals.js in production, tagged by release ID, set this up first. Field data is the one thing you cannot retroactively collect; if it wasn't recording when the regression shipped, that window is gone forever. This is the highest value pre wiring in the entire domain.
LHCI in report only mode on every PR from day one. Even before you gate on anything, you want the baseline history accumulating. When you're finally ready to set thresholds (L09), you'll have weeks of real median and spread data to derive them from instead of guessing a round number.
A pinned Lighthouse/Chrome version in CI. Scoring weights, metric definitions, and audit groupings change between majors, the PWA category was removed, findings were reorganized into Insights, weights have shifted. An unpinned version means your "regression" might just be a Lighthouse upgrade moving the goalposts. Pin it, and treat version bumps as deliberate, reviewed changes with a re baseline.
Archived JSON reports, not just scores. Store the full (or LHCI's uploaded reports) as artifacts. When you need to answer "what exactly changed between the March run and now," the numeric only history is useless, you need the per audit detail to see which resource got heavier.
A documented run recipe. Write down the exact conditions, form factor, throttling method, number of runs, cache state, incognito, that your team treats as canonical. Half of all "Lighthouse is inconsistent" complaints are two people running under silently different conditions and comparing the results.
CrUX BigQuery access provisioned. The trend query that turns "we think it helped" into a p75 chart takes an account and a saved query. Set it up calm, so that in a review you can pull the trend in a minute instead of requesting access under pressure.

See also./concepts.md, the ten rung ladder these tools serve./debug.md, the debugging playbook that puts these instruments to work./web performance/ index.md, the broader performance discipline Lighthouse measures./browser rendering pipeline/ index.md, what actually happens during the load Lighthouse scores./cicd pipelines/ index.md, where LHCI gates live


Part 17. Dictionary.

Lighthouse, Web Quality Auditing: Dictionary.

Exhaustive, alphabetically sorted glossary of every term of art in Google Lighthouse and its surrounding ecosystem. Each entry is plain English, 1, 3 sentences, with brief examples where they add clarity. Numbers and thresholds are current as of June 2026; check official docs for any changes.

A.

@lhci/cli
The official npm package that exposes Lighthouse CI as a command line tool. Install it globally  or as a dev dependency, then invoke it with, and. It orchestrates the full CI pipeline, running Lighthouse, evaluating assertions, and optionally pushing results to an LHCI server or external storage.

Accessibility audit
One of Lighthouse's four scored categories (as of v12+). It runs a suite of automated checks, powered largely by the axe core library, covering things like image alt text, ARIA roles, color contrast ratios, keyboard focus order, and form labels. Scores range 0, 100; a score of 100 means all automated checks passed, but Lighthouse explicitly notes that automated testing catches only a subset of real accessibility issues.

Applied throttling
A throttling mode in which the browser's DevTools network and CPU shaping are actually engaged during the page load, so the network requests themselves are slowed in real time. Contrast with simulated throttling. Applied throttling is more realistic for complex pages that rely on streaming or time sensitive network behavior, but it introduces more run to run variance because small OS and network jitter directly affects timing.

Assertion
In Lighthouse CI, a rule that specifies a minimum acceptable value for any Lighthouse metric, audit score, or category score. Assertions are declared in under the assert.assertions key and evaluated after. Each assertion can be set to warn (logs a warning, exit 0) or error (fails the CI step, exit 1).

Assertion preset
A bundled set of assertion defaults shipped with LHCI. The most common is, which turns on warn level assertions for every Lighthouse audit. You can extend a preset and then override individual assertions to tighten or relax them for your project's needs.

Audit
A single, atomic check that Lighthouse runs against a URL. An audit has a title, a description, a result (pass/fail/not applicable/informational), and optionally a numeric score and a list of failing items. Audits are grouped into categories (Performance, Accessibility, Best Practices, SEO) and, within Performance, further organized into metric sub scores, Insights, and Diagnostics.

Audit category
A named collection of audits whose scores are combined into a single 0, 100 category score displayed in the Lighthouse report. The four active categories in Lighthouse 12+ are Performance, Accessibility, Best Practices, and SEO. Each category has its own weighting scheme; within Performance, only the six metric audits contribute to the weighted score.

B.

Best Practices audit
A Lighthouse category that checks for security hygiene and modern web conventions, HTTPS usage, absence of deprecated APIs, valid JavaScript libraries without known vulnerabilities, correct use of doctype, absence of browser errors in the console, and similar housekeeping items. It is scored 0, 100 as a simple ratio of passing checks. It does not influence the Performance score.

budget.json
A JSON file that defines resource size and resource count budgets for a page. When consumed by the Lighthouse CLI via, Lighthouse adds budget related audit items to the report that flag any resource type (scripts, images, fonts, etc.) that exceeds the specified size (in KiB) or count. It complements LHCI assertions but operates at the resource level rather than the metric level.

C.

Chrome DevTools panel
The built in Lighthouse runner embedded in the Lighthouse tab of Chrome DevTools (accessed via F12 becomes "Lighthouse"). It runs Lighthouse against whatever page is currently loaded in the active tab, using the browser's real network connection and a user configurable throttling mode. Results appear as an HTML report inline in DevTools and can be exported as JSON or HTML.

Chrome UX Report (CrUX)
Google's real user measurement dataset, collected from opted in Chrome users across the public web. CrUX stores aggregated field data for Core Web Vitals and other metrics at both the origin level and the URL level, updated roughly monthly on a 28 day rolling window. It is the source of the "Field Data" section in PageSpeed Insights and is also queryable directly via the CrUX API and BigQuery.

CLS culprits insight (also )
An Insight audit introduced in Lighthouse 13 that consolidates several previously separate audits, layout shifts, non composited animations, and unsized images, into a single actionable entry. It identifies the specific DOM elements responsible for layout shifts and explains which shift events contributed most to the CLS score, making root cause analysis faster.

cls culprits insight
See CLS culprits insight.

Cold vs warm cache
Lighthouse always runs pages in a cold cache state by default: it clears browser storage, service worker registrations, and cookies between runs so that every audit reflects a fresh first visit. A "warm cache" run (using ) allows service workers and cached assets to persist, measuring the repeat visit experience. Most Lighthouse tooling defaults to cold cache because first visit performance is the most impactful and comparable baseline.

collect
The first phase of the LHCI workflow, invoked as. It spins up a Chrome instance (or connects to an existing one), runs Lighthouse against one or more URLs a configurable number of times (numberOfRuns), and writes the resulting JSON reports to a local directory for the subsequent assert and upload phases.

Core Web Vitals (CWV)
The subset of web performance metrics that Google has designated as its primary user experience health signal, used as a ranking factor in Search. As of 2026, the three CWV metrics are Largest Contentful Paint (LCP), Cumulative Layout Shift (CLS), and Interaction to Next Paint (INP). Each has a "good," "needs improvement," and "poor" threshold; a URL "passes" CWV when at least 75% of its real user sessions hit the "good" threshold on all three metrics.

CPU throttling multiplier
A numeric factor applied to slow down the CPU during a Lighthouse run, simulating a mid range mobile device. In simulated throttling mode the multiplier is applied to the trace data mathematically after an unthrottled run; in DevTools/applied throttling mode the CPU is actually throttled during the load. The default Lighthouse mobile configuration uses a 4 no CPU slowdown to approximate a typical mid range Android phone (historically described as a Moto G4 class device).

Cumulative Layout Shift (CLS)
A Core Web Vital that measures the total amount of unexpected visual movement of page content during the entire lifespan of the page load. It is expressed as a unitless score: the product of the fraction of the viewport that shifted and the distance fraction it moved, summed across all layout shift events that are not caused by user interaction. A CLS of 0.1 or less is "good"; above 0.25 is "poor." Common causes include images without explicit dimensions, late loading ads or embeds, and dynamically injected content.

D.

Diagnostics
A section of the Lighthouse Performance report that contains non scored informational audits, things like total byte weight, DOM size, server response time, and main thread task durations. Diagnostics do not directly affect the Performance score but provide actionable context for understanding why metric scores are low.

E.

Estimated savings
A label Lighthouse attaches to opportunity audits (e.g., "Eliminate render blocking resources," "Properly size images") to show approximately how many seconds or kilobytes could be saved if the recommendation were implemented. These are rough estimates derived from the simulated load model and should be treated as directional guidance rather than precise predictions.

F.

Field data
Performance data collected from real users in the browser as pages are loaded on real devices and networks, as opposed to synthetic lab measurements. In the Lighthouse ecosystem, field data comes from the Chrome UX Report (CrUX). Field data reflects actual user diversity, varying devices, network conditions, geographies, and is what Google Search uses for its CWV ranking signal.

First Contentful Paint (FCP)
A performance metric that measures the time from page navigation start until the browser renders the first piece of DOM content (text, image, canvas, SVG, etc.). It marks the first visual feedback to the user that the page is loading. In the Lighthouse Performance score (v12+), FCP carries a 10% weight. A "good" FCP is 1.8 seconds or under (check current docs for exact thresholds).

First Input Delay (FID) (deprecated)
A former Core Web Vital that measured the time from a user's first interaction (click, tap, key press) to the moment the browser could begin processing the event handler. FID was retired as a Core Web Vital in March 2024 and replaced by Interaction to Next Paint (INP), which measures all interactions throughout the page's lifetime rather than only the first. FID is no longer included in Lighthouse scoring.

First Meaningful Paint (removed)
A legacy Lighthouse metric that attempted to measure when the primary content of a page was visible. It was notoriously difficult to define reliably across sites and was removed in Lighthouse 13 as part of the audit overhaul.

Form factor (mobile / desktop)
The device profile Lighthouse uses when emulating the user agent and viewport for a test run. "Mobile" uses a narrow viewport (360 no 800 px by default), a 4 no CPU slowdown, and slower network throttling. "Desktop" uses a full width viewport, minimal CPU throttling, and faster network settings. The Lighthouse CLI defaults to mobile; PSI runs both and displays both sets of scores.

G.

Good / needs improvement / poor
The three rating bands used by Google for Core Web Vitals and Lighthouse metric scores. For CWV, thresholds are defined per metric (e.g., LCP ≤ 2.5 s is "good," 4 s is "poor"). For the Lighthouse Performance category score, 90, 100 is green (good), 50, 89 is orange (needs improvement), and 0, 49 is red (poor). The same three band color scheme appears throughout the Lighthouse report UI.

I.

Insight (audit grouping)
A higher level audit unit introduced in Lighthouse 12, 13 that groups multiple related low level audits into a single, user facing finding with a clear explanation and fix guidance. Examples include and. Insights replaced many of the older scattered "opportunity" audits to reduce report noise.

Interaction to Next Paint (INP)
A Core Web Vital (official since March 2024) that measures the latency of the slowest interaction, click, tap, or keyboard input, across the entire page visit, expressed in milliseconds. Unlike FID, which measured only the first interaction's delay, INP captures the worst interaction throughout the session, making it a more comprehensive measure of runtime responsiveness. A "good" INP is 200 ms or under; above 500 ms is "poor."

interaction to next paint insight
An Insight audit in Lighthouse 12+ that surfaces the specific JavaScript tasks, event handlers, or rendering work responsible for slow INP. It replaces several older, scattered long task and event handler audits and gives a consolidated view of what to optimize to improve INP.

L.

Lab data
Performance measurements captured in a controlled, synthetic environment, a headless or automated Chrome instance with fixed network and CPU throttling settings. Lab data is reproducible and useful for CI regression detection, but it may not match real user field data because it simulates a single device/network combination. Lighthouse is fundamentally a lab data tool.

Largest Contentful Paint (LCP)
A Core Web Vital and the most heavily weighted Lighthouse Performance metric (25% weight in v12+). It measures the render time of the largest image or text block visible in the viewport, from the start of page load. A "good" LCP is 2.5 seconds or under; above 4 seconds is "poor." Common causes of poor LCP include slow server response, render blocking resources, slow resource load times, and client side rendering delays.

LHCI GitHub Action
An official GitHub Actions workflow step ( or the official GitHub Action) that runs Lighthouse CI as part of a pull request check. It typically runs, and optionally, surfacing performance regressions as PR status checks before code merges.

LHCI server
An optional, self hosted web application that stores and visualizes Lighthouse CI run history over time. Teams upload reports to it via. The server provides a dashboard for comparing builds, spotting regressions, and sharing performance history across team members. It is distinct from the package itself.

lighthouserc config
The configuration file consumed by the lhci CLI, typically named lighthouserc.js, lighthouserc.json, or lighthouserc.yaml and placed at the project root. It has four top level sections: ci.collect (what URLs to audit, how many runs), ci.assert (assertion rules), ci.upload (where to send results), and ci.server (LHCI server settings). Settings can also be provided via LHCI prefixed environment variables.

Lighthouse
An open source, automated web quality auditing tool built by Google. Given a URL, it runs a set of audits in a controlled Chrome browser session and produces a scored report covering Performance, Accessibility, Best Practices, and SEO. Lighthouse is available as a Chrome DevTools panel, a CLI (lighthouse npm package), a Node module, and as the engine behind PageSpeed Insights.

Lighthouse CI (LHCI)
The continuous integration companion to Lighthouse, implemented in the npm package. It adds the pipeline that lets teams enforce performance budgets and catch regressions on every pull request or deployment. LHCI is distinct from Lighthouse itself, it orchestrates repeated Lighthouse runs and applies configurable pass/fail rules.

Lighthouse trace
The raw Chrome DevTools Protocol (CDP) performance trace that Lighthouse records during a page load. The trace captures every browser event (network requests, paint events, JavaScript tasks, layout, etc.) at millisecond granularity. Lighthouse derives metric values from the trace; engineers can open the same trace in the Chrome DevTools Performance panel for deeper inspection.

log normal scoring curve
The mathematical function Lighthouse uses to convert a raw metric value (in milliseconds, score units, etc.) into a 0, 100 sub score for that metric. The curve is shaped using two control points derived from HTTP Archive data: roughly the 25th percentile of real world sites maps to a score of 50, and approximately the 8th percentile maps to a score of 90. The relationship is approximately linear between scores of 50 and 92, with diminishing returns at the high end.

M.

maxNumericValue
An assertion property in LHCI that sets the maximum allowed raw numeric value for a metric or audit (e.g., to enforce an LCP under 2.5 s). Exceeding it triggers the assertion at the configured warn or error level.

Median of N runs
The LHCI collect strategy of running Lighthouse multiple times per URL (controlled by numberOfRuns) and taking the median result to reduce run to run variance. Because Lighthouse scores can vary between runs due to CPU jitter, timing noise, and simulated throttling differences, the median of 3 or 5 runs is more stable than a single run.

Metric sub score
The per metric 0, 100 score computed via the log normal curve for each of the five scored Performance metrics (FCP, Speed Index, LCP, TBT, CLS). Each sub score is multiplied by the metric's weight and summed to produce the overall Performance category score.

minScore
An assertion property in LHCI that sets the minimum acceptable score (0, 1 scale) for a category or audit. For example, fails the build if the Performance score drops below 90.

N.

Network throttling
The simulation or enforcement of a slower network connection during a Lighthouse run, to approximate a mobile user on a cellular network rather than the fast connection of a CI server. In simulated throttling (the default), network timing is adjusted post hoc from the trace. In applied (DevTools) throttling, Chrome's network layer actually delays packets. The default Lighthouse mobile profile targets a "slow 4G" equivalent (approximately 150 ms TCP RTT, 1.6 Mbps throughput).

numberOfRuns
The LHCI collect configuration field specifying how many times Lighthouse should audit each URL before taking the median. Higher values (e.g., 5) reduce variance but increase CI time. The default is typically 3.

O.

Origin level vs URL level data
CrUX (and by extension PSI) can report field data either for a single URL or aggregated across an entire origin (all pages under ). Origin level data has a larger sample and is available for more sites, but it averages across all page types. URL level data is more precise but may be unavailable if a specific URL has insufficient traffic. PSI falls back from URL level to origin level automatically when URL data is sparse.

P.

PageSpeed Insights (PSI)
Google's public web tool (pagespeed.web.dev) and REST API that combines Lighthouse lab data with CrUX field data for a given URL. PSI runs Lighthouse for both mobile and desktop form factors and displays CrUX field data for Core Web Vitals alongside the synthetic scores. As of October 2025, PSI is powered by Lighthouse 13. The CrUX field data in PSI covers the trailing 28 day rolling window at the 75th percentile.

Performance budget
A set of constraints, on metric values, resource sizes, or resource counts, that a page must stay within to be considered production ready. Lighthouse supports performance budgets via budget.json (resource budgets) and via LHCI assertions (metric budgets). Exceeding a budget in CI acts as a regression gate that blocks a deploy or PR merge.

Performance panel
The Chrome DevTools "Performance" tab, separate from the Lighthouse tab. It records a detailed flame chart trace of JavaScript, rendering, and network activity. Lighthouse's own trace can be loaded into the Performance panel (via "View Trace" in the Lighthouse report) for deeper investigation of long tasks and rendering bottlenecks.

Performance score
The single 0, 100 number produced for the Lighthouse Performance category. It is a weighted sum of five metric sub scores: FCP (10%), Speed Index (10%), LCP (25%), Total Blocking Time (30%), and CLS (25%). Each sub score is derived from the metric's raw value via a log normal curve. A score of 90, 100 is "good" (green), 50, 89 is "needs improvement" (orange), and 0, 49 is "poor" (red).

PWA category (retired)
A former fifth Lighthouse category that checked for Progressive Web App requirements, HTTPS, a service worker, a Web App Manifest, offline capability, and similar criteria. It was removed in Lighthouse 12 (May 2024) as part of Chrome's updated PWA installability criteria. Teams that need PWA auditing should consult the current Chrome PWA documentation and tooling directly.

R.

Regression gate
A CI enforcement mechanism in which a failing LHCI assertion (or budget violation) causes the CI pipeline to exit with a non zero code, blocking a pull request or deployment from proceeding. The intent is to prevent performance regressions from shipping to production unnoticed.

Render blocking resources
Scripts or stylesheets that must be downloaded and processed before the browser can render any content, delaying FCP and LCP. Lighthouse flags these in a "Eliminate render blocking resources" opportunity audit, estimating the potential time savings if they were deferred, async loaded, or inlined. Common culprits are in and synchronous tags.

Resource size/count budget
A budget.json budget type that limits either the total byte size (in KiB) or the number of requests for a resource category (scripts, images, fonts, third party, etc.) on a page. Lighthouse surface these violations as informational audit items rather than failing CI directly, enforcement requires pairing budget.json with LHCI or a custom assertion.

RUM (Real User Monitoring)
The practice of instrumenting a production site to collect performance metrics from actual user sessions, typically via JavaScript APIs like PerformanceObserver. RUM data is field data, it reflects real device/network diversity. Tools like the Chrome UX Report represent aggregated RUM at scale. Lighthouse is a lab tool and complements but does not replace RUM.

Run to run variance
The natural variation in Lighthouse scores between repeated runs of the same URL, caused by CPU scheduling jitter, garbage collection pauses, network timing noise, and differences in how simulated throttling approximates real conditions. Variance is reduced by taking the median of multiple runs ( or ) rather than relying on a single measurement.

S.

SEO audit
A Lighthouse category that checks whether a page is configured for search engine discoverability, presence of a meta description, valid robots.txt, canonical links, legible font sizes on mobile, crawlability, and structured data validity. Like Accessibility, it is scored 0, 100 as a ratio of passing checks. A perfect SEO Lighthouse score does not guarantee strong search rankings; it checks a defined checklist, not Google's full ranking algorithm.

Simulated throttling
The default Lighthouse throttling mode. Lighthouse runs the page load without any actual network or CPU constraints, capturing a full unthrottled trace. It then applies a mathematical model to that trace, adjusting timing based on the target device's CPU multiplier and network parameters, to estimate what the load would have looked like under throttled conditions. This approach is fast and deterministic (low variance) but less accurate for pages with complex streaming or adaptive behavior.

Speed Index
A Lighthouse metric that measures how quickly the visible page content is visually populated during page load, expressed in milliseconds. It is computed from a filmstrip of screenshots by measuring the "visual completeness" at each frame. In the Lighthouse Performance score (v12+), Speed Index carries a 10% weight. A lower Speed Index means the page renders content progressively rather than all at once at the end of load.

T.

Time to First Byte (TTFB)
The time from a browser initiating a network request to receiving the first byte of the server's response. While not directly a scored Lighthouse metric (it does not contribute to the weighted Performance score), TTFB is surfaced as a diagnostic ("Server response times are low (TTFB)") and is a leading indicator for LCP because slow server response delays all downstream content loading.

Time to Interactive (TTI)
A Lighthouse metric that estimates when the main thread is quiet enough for the page to reliably respond to user input, specifically, when there is a five second window with no long tasks ( 50 ms) after FCP and the network is mostly idle. TTI was formerly a scored metric but was dropped from the Performance score weighting in Lighthouse 10 (it carries 0% weight as of v12+), though it may still appear in report output as an informational metric. TBT is now the primary proxy for interactivity.

Total Blocking Time (TBT)
The scored Lighthouse metric (30% weight, the largest single weight in v12+) that measures the total duration of all "blocking portions" of long tasks on the main thread between FCP and TTI. A long task is any main thread task exceeding 50 ms; the blocking portion is the time beyond 50 ms. TBT is Lighthouse's lab data proxy for INP (which only exists in field data). Reducing JavaScript execution time, splitting long tasks, and deferring non critical scripts all reduce TBT.

75th percentile
The CrUX aggregation threshold Google uses to evaluate whether a URL or origin "passes" a Core Web Vital. Rather than requiring all users to have a good experience, Google defines "good" as the 75th percentile of real user sessions being at or below the "good" threshold. This means 75% of visits must be "good" for the metric to pass.

28 day rolling window
The time range over which CrUX aggregates real user field data. Each CrUX dataset update includes data from the trailing 28 days, not a fixed calendar month. The dataset is refreshed roughly monthly. This means CrUX reflects recent trends but lags real time changes by up to a month.

U.

upload
The third phase of the LHCI workflow, invoked as. It sends the collected Lighthouse JSON reports to a storage target: the LHCI server, Google Cloud Storage, or a file system path. Uploading enables historical comparison and team visibility beyond local CI logs.

W.

warn vs error level
The two severity levels available for LHCI assertions. warn causes to print a warning message but exit with code 0, so the CI step does not fail. error causes to exit with code 1, failing the CI step and (if configured) blocking the pull request. Teams typically start with warn on new assertions and promote to error once baselines are established.

Weighted sum scoring
The algorithm Lighthouse uses to combine metric sub scores into the single Performance category score. Each of the five scored metrics has a fixed weight (TBT 30%, LCP 25%, CLS 25%, FCP 10%, Speed Index 10%); Lighthouse multiplies each metric's 0, 100 sub score by its weight, sums the products, and reports the result as the Performance score (0, 100, rounded). The weights reflect the relative impact of each metric on perceived user experience, as calibrated against HTTP Archive data and user research.

Appendix: Metric Weights at a Glance (Lighthouse 12+).
Weights may change across major Lighthouse versions. Always verify at developer.chrome.com/docs/lighthouse/performance/performance scoring or the scoring calculator.

Appendix: Core Web Vitals Thresholds (as of June 2026).
Evaluated at the 75th percentile of real user sessions. Thresholds unchanged as of June 2026; check web.dev/vitals for updates.

Sources used in writing this dictionary:
Lighthouse performance scoring, Chrome for Developers
What's new in Lighthouse 13, Chrome for Developers
Lighthouse is moving to performance insight audits, Chrome for Developers
LHCI configuration docs, GoogleChrome/lighthouse ci
Core Web Vitals, web.dev/vitals
CrUX on PageSpeed Insights, Chrome for Developers
Simulated throttling, DebugBear
Lighthouse throttling docs, GoogleChrome/lighthouse
