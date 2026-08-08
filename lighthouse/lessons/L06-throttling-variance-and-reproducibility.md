# Throttling, Variance, and Reproducibility
> **A single run is noise**: the only honest Lighthouse number is the median of several runs under a known throttling mode.

**Tier:** Intermediate  ·  **Lesson handle:** Run the same URL 5 times under simulated throttling, compute the median and spread, then run once with applied throttling and write up which is more reproducible and why simulated is the default.

---

## Intuition

Imagine you want to time how long it takes to drive from your house to the airport. You do one drive and record 38 minutes. Is that number reliable? Probably not — there was a green light at the big intersection, you hit no school traffic, and your car happened to be warmed up. The next day you do the same drive and get 51 minutes. Which number should you report to a friend who needs to catch a flight?

Neither alone. You'd want to drive it several times — at the same time of day, with the same passenger load, using the same route — and take the middle result. You'd also want to be explicit about *conditions*: "38 minutes on a Sunday morning" is a different claim than "44 minutes on a Tuesday at 8 a.m."

Lighthouse numbers work exactly the same way. The score you see on a single run is a sample from a distribution, not a fixed truth. The throttling mode is the "time of day and route" you need to declare. And if you don't take a median of multiple runs, you are reporting the performance equivalent of your lucky Sunday-morning drive.

This lesson turns that instinct into a concrete, repeatable practice.

---

## What's Actually Happening

### The three throttling modes

Lighthouse offers three distinct approaches to simulating a slower network and device, and choosing between them is not cosmetic — it changes both the numbers you get and how stable those numbers are.

#### 1. Simulated throttling (the default)

When you run Lighthouse from the CLI without flags, from DevTools with the "Simulated" checkbox ticked, or from PageSpeed Insights, you are using simulated throttling. Here is what actually happens:

1. Chrome loads the page at full speed — no artificial network cap, no CPU slowdown — while Lighthouse records a detailed network and execution trace.
2. Lighthouse hands that trace to an internal model called **Lantern**. Lantern replays the dependency graph of every network request and every CPU task, then mathematically re-times each one as if the network had the target RTT and throughput, and as if the CPU were running at the throttled speed.
3. The metrics (LCP, TBT, etc.) are computed from this re-timed simulation, not from the real browser timeline.

The default throttling targets emulate a mid-tier mobile device on a slow 4G connection. The exact parameters are documented in the Lighthouse source (`docs/throttling.md`) and include target values for request latency, download throughput, upload throughput, and a CPU slowdown multiplier — the same settings object Lantern reads when it re-times the trace:

```javascript
// Lighthouse config: the throttling settings simulated mode reads
throttling: {
  rttMs: 150,
  throughputKbps: 1638.4,
  cpuSlowdownMultiplier: 4,
  requestLatencyMs: 562.5,
  downloadThroughputKbps: 1474.6,
  uploadThroughputKbps: 675
}
```

**Check current docs for exact figures** — they have been revised between major versions, and PageSpeed Insights adjusted its own defaults in December 2024 (the PSI CPU multiplier was lowered from 4x to approximately 1.2x to better reflect the real-world CPU performance of the machines PSI runs on; Lighthouse CLI itself still defaults to 4x as of this writing). The important point is that the multiplier is applied *to the duration of CPU task nodes in the trace*, not by throttling the OS scheduler.

Because the real page load runs at full speed, simulated throttling is fast (typically 15–20 seconds total versus 45+ for a fully throttled run) and **highly deterministic** — the same trace, put through the same model, produces the same answer. That determinism is why it's the default. The cost is modeling error: Lantern cannot perfectly replicate every browser behavior under real network pressure, so the absolute numbers diverge from a true slow-network experience.

#### 2. Applied throttling (also called DevTools throttling)

When you uncheck "Simulated" in the DevTools Audits panel, or pass `--throttling-method=devtools` on the CLI, Lighthouse switches to applied throttling. Now:

1. Chrome actually applies network conditions through DevTools Protocol — packets are delayed, bandwidth is capped — and the CPU is actually slowed using Chrome's profiling hooks.
2. The page load plays out under those real constraints. The recorded timeline reflects the true slow experience.
3. Metrics are read directly from the real timeline, not from a model.

Applied throttling gives you numbers that are closer to what a real device on a real slow network would see. However, it introduces every source of real-world noise: OS scheduler jitter, garbage collection timing, background process interference, DNS lookup variance, TCP slow start randomness. The result is higher run-to-run variance. A single applied-throttling run is *more realistic in character* but *less reproducible in practice* than a simulated run.

#### 3. No throttling (packet sniffers, internal tools)

Passing `--throttling-method=provided` tells Lighthouse to take the throttling parameters from whatever DevTools session is already active — including no throttling at all. This mode is primarily for specialized tooling (like WebPageTest's custom integrations) where the caller manages the network condition externally. For everyday auditing it should be avoided; the numbers are only meaningful if you know exactly what network state the browser was in.

### CPU and network multipliers as first-class variables

Think of the CPU multiplier and the network target as *axes on a graph*, not incidental configuration. When you change the multiplier from 4x to 1x, you are not tweaking a dial — you are measuring a completely different device class. A score of 72 at 4x and 91 at 1x are both correct, for different targets.

This is why every Lighthouse number you share needs a throttling declaration attached. "Our performance score is 80" is incomplete. "Our performance score is 80 under simulated throttling targeting a mid-tier mobile device with a 4x CPU multiplier" is a measurement.

### Sources of run-to-run variance

Even under simulated throttling — the most deterministic mode — you will see variation between runs. Understanding *why* lets you know what to control and what to accept.

**Server-side non-determinism.** If your server returns different HTML payloads between requests (A/B tests, ad campaigns, personalization logic, session-dependent content), Lighthouse will trace different pages. The variance is real and intentional — the page genuinely varies. Lighthouse cannot fix this; you can only decide whether to measure the variant-averaged experience or lock the test to a specific variant.

**Third-party timing.** Analytics scripts, chat widgets, social embeds, and ad networks are fetched from external servers with their own latency distributions. Even under simulated throttling, the initial fast-load trace includes these requests arriving at different times. A third-party that happens to be slow during one run will delay a parser-blocking or render-blocking moment, shifting LCP or TBT.

**JavaScript non-determinism.** Timers, `Math.random()`, `Date.now()` in JS code, requestAnimationFrame callbacks, and microtask scheduling all have wall-clock dependence. A long task that runs 48 ms in one trace might run 52 ms in the next because a timer fired at a slightly different moment. TBT is particularly sensitive to this, since it sums the "over 50 ms" portions of all long tasks.

**Chrome browser state.** Even with a clean profile, Chrome's V8 engine uses tiered compilation — a function can run interpreted on the first call and JIT-compiled on the second. Across multiple Lighthouse runs in the same process, you may catch a page's JS being compiled for the first time in one run and executed from the JIT cache in a later one. Lighthouse mitigates this with a fresh browser context per run, but it cannot eliminate all compiler state effects.

**Machine contention.** Anything else running on the machine competes for CPU time, I/O bandwidth, and memory. A brief antivirus scan, a background software update, a Slack notification that triggers a JS repaint in another tab — all of these inject noise. On a developer laptop this is chronic; on a CI runner it can be dramatic and unpredictable because CI machines are typically shared (multi-tenant) and your job may run on the same hardware core as a dozen other tenants' jobs.

**Warm vs. cold cache.** Lighthouse always starts with a cold cache — it clears storage before the first load — and then does a second navigation to populate the browser cache before the measured run. This means you are measuring the *first visit experience*, but the HTTP caches on your origin server may themselves be warm or cold. If your CDN needs to re-fetch from origin during your test window, that request is slower. On the next run the CDN might already be warm.

### Why CI amplifies variance

A local developer machine is noisy, but it is at least *consistently noisy* in a known environment. A CI runner introduces additional sources of unpredictability:

- **Variable hardware**: cloud CI pools often assign different physical cores with different thermal states across jobs.
- **Shared tenancy**: your Lighthouse run competes with unrelated workloads on the same host.
- **Network path variability**: the path from the CI runner to your staging server changes between jobs.
- **Cold starts**: a fresh CI container has no warm OS caches, no warm DNS resolver, and often no warm anything.

The practical consequence is that variance in CI tends to be *wider* than variance on a developer machine, even though you might expect the opposite. This is why the Lighthouse CI project (LHCI) runs each URL multiple times by default and reports the median — and why naive CI pipelines that run Lighthouse once and gate on the result generate false failures.

### Median-of-N as the honest measurement

Given all of the above, the correct mitigation is statistical rather than technical: **collect multiple samples and report the middle one**.

The median — not the mean — is the right statistic because Lighthouse distributions are not Gaussian. They have long right tails: most runs cluster near the "normal" value, but occasional bad runs (a GC pause, a third-party timeout) produce outlier values that drag the mean upward without reflecting the typical experience. The median ignores these outliers without discarding data.

The official Lighthouse documentation notes that the median of 5 runs is approximately twice as stable as a single run. Three runs is a reasonable minimum; five is the standard recommendation for CI; more than five has diminishing returns under simulated throttling (the variance contribution from modeling is already small compared to run-to-run noise).

"Twice as stable" means: if your standard deviation on a single run is ±8 score points, the median of 5 runs will typically have a standard deviation closer to ±4 score points. That is still not zero, which is why the next lesson covers how to set CI gates that account for the residual variance rather than treating any change as a regression.

---

## The Workflow (copy this)

This procedure gives you a concrete data table showing throttling-mode comparison and spread.

**Prerequisites:** Node.js installed, Lighthouse installed globally (`npm install -g lighthouse`), a URL that is publicly reachable or accessible from your machine.

### Step 1 — Identify your URL

Pick a specific, stable page. Avoid pages with aggressive A/B testing or login walls. A marketing homepage or a product detail page works well. Call it `$URL` in the commands below.

### Step 2 — Run simulated throttling 5 times

Open a terminal. Create a directory for your results:

```bash
mkdir lh-variance-experiment
cd lh-variance-experiment
```

Run Lighthouse 5 times with simulated throttling (the default), outputting JSON so you can extract the score:

```bash
for i in 1 2 3 4 5; do
  lighthouse "$URL" \
    --output=json \
    --output-path="./sim-run-$i.json" \
    --quiet \
    --chrome-flags="--headless"
  echo "Simulated run $i complete"
done
```

If you are on Windows PowerShell:

```powershell
1..5 | ForEach-Object {
  $i = $_
  lighthouse $URL `
    --output=json `
    --output-path="./sim-run-$i.json" `
    --quiet `
    --chrome-flags="--headless"
  Write-Host "Simulated run $i complete"
}
```

Wait for all five runs to finish (roughly 1–2 minutes total under simulated throttling).

### Step 3 — Extract the performance score from each run

Each JSON file contains the performance score at `categories.performance.score` (a value from 0 to 1; multiply by 100 for the displayed score). Extract it:

```bash
for i in 1 2 3 4 5; do
  score=$(node -e "
    const r = require('./sim-run-$i.json');
    console.log(Math.round(r.categories.performance.score * 100));
  ")
  echo "Run $i: $score"
done
```

Also extract TBT and LCP from each run for a fuller picture:

```bash
for i in 1 2 3 4 5; do
  node -e "
    const r = require('./sim-run-$i.json');
    const score = Math.round(r.categories.performance.score * 100);
    const lcp = r.audits['largest-contentful-paint'].numericValue.toFixed(0);
    const tbt = r.audits['total-blocking-time'].numericValue.toFixed(0);
    console.log('Run $i | Score:', score, '| LCP:', lcp + 'ms', '| TBT:', tbt + 'ms');
  "
done
```

### Step 4 — Compute the median and spread

Sort the five performance scores. The median is the 3rd value. The spread is max minus min.

Example data table (fill in your own values):

| Run | Score | LCP (ms) | TBT (ms) |
|-----|-------|-----------|----------|
| 1   | _     | _         | _        |
| 2   | _     | _         | _        |
| 3   | _     | _         | _        |
| 4   | _     | _         | _        |
| 5   | _     | _         | _        |
| **Median** | _ | _ | _ |
| **Spread (max − min)** | _ | _ | _ |

### Step 5 — Run applied throttling once

```bash
lighthouse "$URL" \
  --output=json \
  --output-path="./applied-run-1.json" \
  --throttling-method=devtools \
  --quiet \
  --chrome-flags="--headless"
```

This run will take noticeably longer — typically 3x the duration of a simulated run. Extract the score and metrics the same way as Step 3. Note the value.

### Step 6 — Run applied throttling four more times

```bash
for i in 2 3 4 5; do
  lighthouse "$URL" \
    --output=json \
    --output-path="./applied-run-$i.json" \
    --throttling-method=devtools \
    --quiet \
    --chrome-flags="--headless"
  echo "Applied run $i complete"
done
```

Build a second data table with the applied-throttling results.

### Step 7 — Compare the two tables

Compute the median and spread for both sets. You will almost certainly observe:

- The simulated median and applied median land at different absolute values — they are measuring a different model of the slow-network experience.
- The spread (max − min) under simulated throttling is narrower than under applied throttling.

That is the core finding: simulated throttling is more reproducible even though it is less realistic in character. Record both observations in your write-up.

### Step 8 — Write your one-page comparison

Produce a short document (markdown, a Notion page, or a Google Doc) covering:

1. **The URL and date tested** — without this, numbers are orphaned.
2. **The throttling mode for each set** — simulated vs. applied, with CLI flags used.
3. **Both data tables** — all raw values, not just the median.
4. **Median and spread for each mode.**
5. **One-paragraph explanation** of why the spreads differ and what this implies for how you would use each mode in practice.

That document is your artifact.

---

## Produce the Artifact

Below is a skeleton for your comparison write-up. Fill in the blanks with your real numbers.

```markdown
# Lighthouse Throttling Comparison — [Your URL] — [Date]

## Setup
- URL: https://example.com/
- Lighthouse version: (run `lighthouse --version`)
- Machine: [e.g., MacBook Pro M2, 16 GB RAM]
- Browser: Chrome [version]

## Simulated Throttling Runs (default, --throttling-method=simulate)

| Run | Score | LCP (ms) | TBT (ms) |
|-----|-------|-----------|----------|
| 1   |       |           |          |
| 2   |       |           |          |
| 3   |       |           |          |
| 4   |       |           |          |
| 5   |       |           |          |
| Median |    |           |          |
| Spread  |   |           |          |

## Applied Throttling Runs (--throttling-method=devtools)

| Run | Score | LCP (ms) | TBT (ms) |
|-----|-------|-----------|----------|
| 1   |       |           |          |
| 2   |       |           |          |
| 3   |       |           |          |
| 4   |       |           |          |
| 5   |       |           |          |
| Median |    |           |          |
| Spread  |   |           |          |

## Observations

**Absolute difference between medians:** [X points / Y ms]
This difference exists because simulated and applied throttling model different aspects of
slow-network behavior. They are not directly comparable; each is internally consistent
when measured against itself over time.

**Spread comparison:**
Simulated spread: [X] points. Applied spread: [Y] points.
Applied throttling shows [more/less] variance because [real network jitter / CPU scheduling
noise / third-party timing] is present in the actual browser execution timeline.

**Conclusion:**
For trending and regression detection, simulated throttling's narrower spread makes it
the better choice — small code changes are visible above the noise floor. Applied throttling
is better when you need to verify that the absolute timing on a slow device matches
expectations, or when you suspect the simulation model is giving misleading results for
a specific type of page behavior.
```

---

## Pitfalls

### Pitfall 1: Reporting a single run as "our score"

**The mistake:** Someone runs Lighthouse once, screenshots the result, and pastes it into a status update: "We're at 74."

**The problem:** That 74 might have been a 68 or an 81 on consecutive runs. The number is real but not representative.

**The fix:** Always collect at least 3 runs and report the median. Annotate it: "Median of 5 runs, simulated throttling, 2026-06-13." If you cannot run 5 times for some reason, report "single run, treat as approximate" — at least the uncertainty is declared.

---

### Pitfall 2: Comparing numbers across different throttling modes

**The mistake:** Your developer runs Lighthouse locally with the DevTools "no throttling" mode (perhaps they unchecked everything by accident) and gets 95. The CI pipeline runs simulated throttling and reports 67. The developer argues the CI number is wrong.

**The problem:** Both numbers are correct — for their respective throttling conditions. They are measuring fundamentally different things. Comparing them is like comparing a 100m sprint time to a 100m swim time.

**The fix:** Establish one canonical throttling mode for your project and enforce it everywhere. The CLI flag to enforce simulated throttling explicitly is `--throttling-method=simulate`. Document this in your project's LHCI configuration so no one accidentally changes it.

---

### Pitfall 3: Running multiple Lighthouse instances simultaneously to "save time"

**The mistake:** A developer writes a script that fans out 5 parallel Lighthouse runs to get the median faster.

**The problem:** The official Lighthouse documentation explicitly warns against this. Multiple Chrome instances on the same machine compete for CPU, memory, and network bandwidth, inflating variance dramatically. The median of 5 contended runs can be less reliable than a single clean run.

**The fix:** Run instances sequentially. If you need speed, use LHCI's built-in multi-run support (covered in the next lesson), which manages sequencing and mediation automatically.

---

### Pitfall 4: Attributing all variance to Lighthouse when the page itself varies

**The mistake:** You notice a ±15-point spread across 5 runs and conclude Lighthouse is "broken" or "unreliable."

**The problem:** A spread that large almost always means the *page* is varying — different A/B test buckets, different ads, different personalized content sections, or a third-party script that occasionally takes 2 seconds to respond.

**The fix:** Before blaming the tool, check: is your server returning identical HTML across all 5 runs? Use `curl -s "$URL" | sha256sum` before each run to fingerprint the response body. If the hashes differ, the page varies and the spread is real. Lock the test to a stable variant before trying to reduce variance further.

---

### Pitfall 5: Treating the applied-throttling number as "the real score"

**The mistake:** Because applied throttling actually slows the network and CPU down, it feels more "honest" than simulated throttling. So a developer decides to switch their CI pipeline to applied throttling for maximum realism.

**The problem:** Applied throttling's higher variance makes it a worse regression detector. You need more runs to achieve the same confidence interval, and CI machines amplify network and CPU jitter further. The benefit of "more realistic" numbers does not outweigh the cost of a noisier signal in an automated pipeline.

**The fix:** Use simulated throttling for CI regression detection. Use applied throttling for one-off deep investigations when you suspect the simulation model is giving you a misleading picture of a specific interaction (for example, a very large streaming response or a complex WebGL initialization sequence that Lantern cannot model accurately).

---

### Pitfall 6: Ignoring warm vs. cold cache distinctions

**The mistake:** Someone runs Lighthouse 5 times in a row and notices that runs 2–5 are consistently faster than run 1. They average all 5 and wonder why the average seems slow.

**The problem:** Lighthouse clears the browser cache before each measured load, so every run is a cold-cache first visit. But your server-side caches (CDN, edge nodes, application cache) may be cold on run 1 and warm on subsequent runs if your CDN was not pre-warmed. The apparent "improvement" in runs 2–5 is a CDN warm-up artifact, not a real improvement in first-visit experience.

**The fix:** Discard run 1 if you suspect CDN warm-up effects, or make a throwaway warm-up request before the 5 measured runs. LHCI does this with its `--collect.numberOfRuns` option: the first navigation is a "warm-up" that is not included in the median calculation.

---

### Pitfall 7: Assuming a narrower spread means the number is accurate

**The mistake:** After discovering that simulated throttling gives a ±3-point spread versus ±9 points for applied, a developer concludes that simulated throttling is "more accurate."

**The problem:** Reproducibility and accuracy are different things. Simulated throttling is reproducible because it applies a deterministic model to the same trace. But the model makes assumptions that may not hold for your page. The result is precise but could be systematically biased in one direction — always 8 points higher than real-device performance, for instance.

**The fix:** Calibrate periodically. Compare your simulated median against CrUX field data (covered in L05 and L10) to check for systematic bias. If your simulated score consistently reads 20 points higher than your CrUX p75 performance scores, the simulation is systematically optimistic for your page, and you should discount it accordingly.

---

## Terms Used

**Simulated throttling (Lantern)**
The default Lighthouse throttling mode. Loads the page at full speed, records a network and CPU execution trace, then mathematically re-times that trace under target slow-network and slow-CPU parameters. Fast, deterministic, and the standard for automated pipelines.

**Applied throttling (DevTools throttling)**
Throttling mode where Chrome actually receives network delays and CPU slowdowns via the DevTools Protocol during the page load. Slower, more variable, and more realistic in character. Useful for targeted investigations; less suitable for CI regression detection.

**CPU slowdown multiplier**
A scalar (e.g., 4x) by which Lighthouse multiplies the observed duration of each CPU task when computing simulated metrics. Represents the performance gap between the test machine and the target device class. Lighthouse CLI defaults to 4x mobile; check current docs for the exact value used by PageSpeed Insights, which was adjusted in December 2024.

**Lantern**
The internal Lighthouse simulation engine that implements simulated throttling. Takes the raw trace from an unthrottled page load and constructs a dependency graph of network requests and CPU tasks, then re-times them under the target throttling parameters.

**Run-to-run variance**
The natural spread in Lighthouse metric values across repeated measurements of the same page. Caused by server non-determinism, third-party timing, JS non-determinism, browser state, and machine contention. Cannot be eliminated entirely; can only be characterized and mitigated.

**Median-of-N**
The practice of running Lighthouse N times and using the middle value of the sorted results as the representative measurement. Recommended N for CI is 5. Preferred over the mean because Lighthouse distributions have long right tails from occasional outlier runs.

**Spread (max − min)**
The simplest measure of run-to-run variance for a small sample: the difference between the highest and lowest values across N runs. A spread larger than ±5 score points on a simulated run suggests the page is varying significantly or machine contention is high.

**Warm cache / cold cache**
Lighthouse always audits a cold-cache first visit (storage is cleared before the measured load). Server-side caches (CDN, origin) may be warm or cold independently — a CDN cache miss adds real latency to the trace that will not appear in later runs once the edge node is populated.

**Machine contention**
Competition between the Lighthouse process and other OS processes for CPU time, memory bandwidth, and network I/O. Particularly pronounced on multi-tenant CI runners where unrelated jobs share the same physical host. Increases variance and can produce outlier runs that look like genuine regressions.

**Throttling mode**
A first-class variable in any Lighthouse measurement. The combination of throttling method (simulated vs. applied vs. none) and throttling parameters (CPU multiplier, network RTT, throughput) defines the device-and-network target being emulated. Numbers are not comparable across throttling modes.

---

## Going Deeper

**The official Lighthouse variability documentation** (`docs/variability.md` in the Lighthouse GitHub repository) catalogues every known source of variance and the team's recommended mitigations. It is the authoritative reference and worth reading in full.

**The official throttling documentation** (`docs/throttling.md`) explains how Lantern's simulation works in detail, including the specific network parameters for each preset. If you want to understand why simulated and applied numbers differ for a specific page, start there.

**WebPageTest** offers a different approach to applied throttling: it runs tests on real devices in real data centers, giving you applied-throttling reproducibility without your local machine's noise. The tradeoff is latency and cost. For understanding the "absolute realism" end of the spectrum, WebPageTest and CrUX field data together give you what no lab tool can fully replicate.

**The next rung — L07: Reading Insights and Diagnostics** — takes the reproducible measurement you have just learned to produce and asks: now that the number is trustworthy, how do you diagnose *why* it is what it is? It moves from the score down into the waterfall, the trace, and the audit list to identify root causes — and teaches you to verify that the estimated savings in the report are real before you spend engineering time on them.

---

*Sources consulted for factual grounding: [Simulated Throttling In Lighthouse — DebugBear](https://www.debugbear.com/blog/simulated-throttling), [CPU Throttling In Chrome DevTools and Lighthouse — DebugBear](https://www.debugbear.com/blog/cpu-throttling-in-chrome-devtools-and-lighthouse), [Lighthouse throttling.md — GitHub](https://github.com/GoogleChrome/lighthouse/blob/main/docs/throttling.md), [Lighthouse variability.md — GitHub](https://github.com/GoogleChrome/lighthouse/blob/main/docs/variability.md), [How does Lighthouse simulated throttling work? — Web Performance Calendar](https://calendar.perfplanet.com/2021/how-does-lighthouse-simulated-throttling-work/), [PageSpeed Insights Release Notes December 2024 — Google](https://developers.google.com/speed/docs/insights/release_notes), [Reduce Lighthouse variance — DebugBear docs](https://www.debugbear.com/docs/reduce-lighthouse-variance).*
