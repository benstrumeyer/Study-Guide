# Performance budgets & regression CI

> A perf budget is a promise your team makes to users — and a CI gate is how you keep it. Together they turn "we care about performance" from a value into a verifiable constraint.

## Intuition

Think about how a finance team controls spending. They don't wait until the end of the year and then panic about overspend — they set a budget upfront, track every purchase against it, and get an alert the moment someone goes over. A PR that ships a 150 kB unshaken import or a slow third-party script is exactly like an unexpected purchase: if nobody checks at the time, the damage compounds silently until the next audit.

Performance budgets work the same way: you define the numbers that matter (page load speed, bundle size, interactivity), set a threshold for each, and run a check on every PR. A bot posts the scorecard as a comment — green means no regression, red means the PR is blocked until fixed.

## What's actually happening

**Budgets** are just numbers: maximum allowed values for metrics that correlate with user experience and business outcomes.

The metrics that matter most in 2025 align with Google's **Core Web Vitals** — the field metrics that actually move rankings and conversions:

- **LCP (Largest Contentful Paint)** — how quickly the page's biggest visible element loads. Good: ≤ 2500 ms (p75). Poor LCP is usually caused by slow server responses, render-blocking resources, or unoptimized images.
- **INP (Interaction to Next Paint)** — how responsive the page feels to user input. Good: ≤ 200 ms (p75). Poor INP means long tasks on the main thread are delaying visual feedback.
- **CLS (Cumulative Layout Shift)** — how much content moves around unexpectedly. Good: ≤ 0.1. Caused by images/ads without reserved dimensions, late-injected content.
- **TBT (Total Blocking Time)** — a lab proxy for INP; measures how long the main thread is blocked by long tasks (> 50 ms each) between FCP and TTI. Good: ≤ 300 ms.
- **JS bundle size** — a strong leading indicator: every kB you ship is kB the browser must download, parse, and compile before your app can respond to input.

**The CI loop:**

1. When a PR is opened, CI builds both the `main` branch (baseline) and the PR branch (head).
2. Each build is measured — in practice via Lighthouse CI, Playwright + `web-vitals`, or Calibre/SpeedCurve collecting real synthetic runs.
3. A bot script diffs every metric against its budget: if `head > budget * 1.05`, it's a **fail** (the required check blocks merge); if `head > budget * 0.9`, it's a **warn** (comment posted, merge still possible); otherwise it **passes**.
4. The scorecard comment stays updated on every new push so the author always sees the latest numbers.

**Why p75, not median?** Because the median hides the long tail. If your LCP p75 is 2.5 s, half your users are over 2.5 s — that's real users with slow phones or bad connections. Averages and medians let you feel good while your slowest users are suffering.

**Tying to business metrics** is what makes the budget credible. Every 100 ms of LCP improvement correlates with a measurable conversion lift (Amazon's famous ~1% per 100 ms claim, and many others like it). When an eng lead can say "this regression would cost us roughly X transactions/day," the budget stops being an arbitrary tech rule and becomes a business decision.

## Walkthrough

The PoC simulates the bot comment a CI job would post on a GitHub PR. Pick one of four scenarios:

**Clean PR** — head measurements are within 1% of baseline, all well under budget. Every row is green. The PR can merge immediately.

**Perf regression** — the head branch has a ballooned bundle (an unshaken import), elevated LCP, and TBT over budget. The bot posts a red "merge blocked" banner. The LCP row shows `+800ms`, the bundle row shows `+192kB`, both failing their thresholds. The author must fix before merge.

**Perf win** — a lazy-load + font preload pass cut LCP by ~350 ms. The delta column shows green downward-trend arrows. The bot celebrates the improvement, which makes the incentive clear: the bot isn't just a cop, it's also a scoreboard.

**Mixed result** — a new feature improved INP (better interaction chunking) but added a new library that pushed the bundle past its threshold. One fail among otherwise passing metrics produces a warning. The team can choose to raise the bundle budget with a deliberate policy decision, or trim the library — but they have to make that call consciously.

Each run increments the PR number to mimic the CI webhook firing on a new push.

**The budget policy panel** at the bottom shows the org-wide thresholds at a glance. In a real system this config lives in a `perf-budget.json` in the repo root, committed and code-reviewed like any other policy.

**Threshold math:** `head > budget × 1.05` = fail; `head > budget × 0.9` = warn. The 5% overage tolerance prevents noise from synthetic measurement variance triggering false failures. The 90% warn zone flags "you're approaching the limit" before you hit it — useful for trending in the right direction even before you breach.

## Tools

- **React (state)** — drives the scenario selector and bot-comment render; the structured data model (`MetricResult`, `PRRun`) mirrors what a real CI script would produce as JSON.
- **Framer Motion** — row entrance animations and panel transitions make the delta changes easy to see at a glance; use for any UI where you need to direct attention to new values.
- **Lighthouse CI (`lhci`)** — the standard tool for running Lighthouse in CI and asserting budgets; `lhci autorun` collects scores, `lhci assert` applies your `lighthouserc.json` budget file and exits non-zero on failure.
- **`web-vitals` JS library** — reports CWV from real browsers in the field; the RUM counterpart to Lighthouse's lab measurements. Use in your app's entry point to beacon p75 values to your analytics.
- **Calibre / SpeedCurve / Treo** — SaaS perf monitoring that runs synthetic tests on a schedule, tracks trends over time, and can post PR comments natively; use when you want managed infra rather than DIY CI scripts.
- **Bundlewatch / `bundlesize`** — lightweight CI tools that assert JS/CSS asset sizes against a config; the simplest starting point if LCP/INP measurement is too noisy to start with.
- **Chrome DevTools → Performance panel** — flame chart for diagnosing *why* TBT or INP is high; find the long task, identify the culprit function, fix, verify the delta.
- **DevTools → Network panel** — waterfall for diagnosing LCP: look for render-blocking scripts, late-discovered LCP images, and TTFB; use with throttling (Slow 4G) to reproduce real mobile conditions.
- **`performance.mark` / `performance.measure`** — instrument your own code with User Timing marks so they appear in the Performance panel and in Lighthouse traces; use to attribute long tasks to specific features.
- **GitHub Actions required status checks** — in your branch protection rules, mark the `perf-ci` check as required; this enforces the budget as a hard gate with no bypass path (absent an admin override and a paper trail).
