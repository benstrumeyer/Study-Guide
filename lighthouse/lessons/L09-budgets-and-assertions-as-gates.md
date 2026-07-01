# Budgets and Assertions as Gates

> **Measurement becomes enforcement**: two distinct gating mechanisms — budget.json for resource sizes/counts and LHCI assertions for audit scores — let you fail CI on regressions you can actually defend.

**Tier:** Expert  ·  **Lesson handle:** Define a `budget.json` + assertions config for one repo that fails CI on a defensible regression (e.g. LCP sub-score below your baseline-minus-variance, or JS bundle over budget), then prove it by pushing a deliberately regressing commit and watching CI go red.

---

## Intuition

Think of performance gating like a manufacturing quality line. A quality line has two kinds of checks. The first kind is a **go/no-go gauge**: a physical tool that tests whether a part fits within a dimensional tolerance. Either the part passes through the gauge or it does not. No score, no gradient — binary. The second kind is a **process control chart**: it plots measurements over time and flags the line when a reading falls outside the statistically derived control limits, which are set from *that line's own historical variance*, not from some generic engineering handbook.

`budget.json` is the go/no-go gauge. It checks whether resources fit inside size and count limits. If your JavaScript bundle exceeds 200 KB, the part fails. There is no score, no weighting, no nuance.

LHCI assertions are the process control chart. They check any Lighthouse audit — a score, a numeric value, a count of flagged items — against a threshold. Critically, the right threshold is not "90" because that sounds good. It is your baseline minus your measured variance, because that is the number below which you know something real has changed.

Most teams get gating wrong by doing one of three things: they set thresholds from gut feel, they use only one mechanism when the other would be more appropriate, or they mix up the units between the two systems. This lesson fixes all three.

---

## What's Actually Happening

### The Two Mechanisms Are Architecturally Separate

Lighthouse CI (LHCI) has two distinct gating paths, and they are **mutually exclusive in a single config block** — you cannot combine `budgetPath` and `assertions` under the same `collect`/`assert` pair.

**Path 1 — `budget.json` via `budgetPath`:**  
Lighthouse's core engine reads a `budget.json` file during the audit run and emits a "performance-budget" audit with pass/fail for each line item. LHCI then promotes that audit's result to a CI status. The budget file operates on **resource sizes (in kilobytes)** and **resource counts (integers)**. It can also constrain timing metrics (FCP, TTI, etc.) in milliseconds. The path property in budget.json uses glob-like robots.txt syntax to target specific URL patterns, so you can set different size limits for `/`, `/blog/*`, and `/app/*`.

**Path 2 — `assertions` in `lighthouserc.js` (or `.yml`):**  
LHCI evaluates post-run. It reads the saved Lighthouse result JSON, applies your assertion rules against each audit's `score`, `numericValue`, or `details.items.length`, and then passes or fails the CI step. This path can gate on **anything** in the Lighthouse report: category scores, individual audit scores, CWV metric values, or counts of flagged items.

The critical unit difference: **budget.json uses kilobytes for sizes; LHCI assertions use bytes.** Getting this wrong by a factor of 1,000 is one of the most common config bugs on this topic.

### Assertion Anatomy

An assertion entry looks like:

```js
'largest-contentful-paint': ['error', { maxNumericValue: 2500 }]
```

The tuple has two elements:
1. The **severity level**: `'warn'` (build continues, advisory output) or `'error'` (build fails).
2. The **options object**: one of `minScore`, `maxNumericValue`, or `maxLength`.

| Property | What it checks | Typical use |
|---|---|---|
| `minScore` | `audit.score` (0–1 float) | Category scores, individual audit pass/fail |
| `maxNumericValue` | `audit.numericValue` | Metric values: LCP in ms, TBT in ms, bundle size in bytes |
| `maxLength` | `audit.details.items.length` | Count of render-blocking resources, unused JS entries, etc. |

### Presets

LHCI ships three built-in assertion presets you reference as the `preset` key:

- **`lighthouse:all`** — every audit must score 1.0. Extremely strict; useful only for highly controlled environments or as a starting point you immediately override.
- **`lighthouse:recommended`** — every non-performance audit must score 1.0; performance metrics warn below 0.9. This is the practical starting point for most teams.
- **`lighthouse:no-pwa`** — same as `lighthouse:recommended` but drops all PWA audits. Use this when you are not building a PWA and do not want PWA failures blocking CI.

Presets are additive baselines. You declare a preset and then override specific audits in the `assertions` block. The override replaces the preset's rule for that audit ID.

### Aggregation Across Runs

L08 established that you run Lighthouse N times per commit and take the median. LHCI has a matching concept: `aggregationMethod`.

- **`optimistic`** (default) — uses the best (highest score / lowest numeric value) across runs. This is the most lenient interpretation and means you pass if *any* run was good. For gating, this is usually wrong.
- **`median-run`** — selects the single run whose aggregate performance score is closest to the median, then uses all metrics from that run. This preserves metric correlation (all metrics came from one real page load) but your gate depends on which run got selected.
- **`pessimistic`** — uses the worst run. This is the strictest interpretation. It fails the build if *any* run was bad, which means it catches real regressions but can also flag noise if variance is high.

For a production gate, `median-run` is the most defensible choice: it matches how you'd communicate the result to a stakeholder ("the median run had LCP of 2.1s") and is robust to the occasional bad run without being flaky.

### Per-Page Assertions with `matchingUrlPattern`

Different routes have different performance characteristics. A marketing home page should have a lean critical path; an authenticated dashboard can accept a heavier initial bundle because it runs behind auth and is cached aggressively. LHCI supports per-route overrides via `matchingUrlPattern`, a regex against the audited URL:

```js
assertMatrix: [
  {
    matchingUrlPattern: '.*/',          // home page
    assertions: { 'largest-contentful-paint': ['error', { maxNumericValue: 2000 }] }
  },
  {
    matchingUrlPattern: '.*/dashboard', // app shell
    assertions: { 'largest-contentful-paint': ['error', { maxNumericValue: 3500 }] }
  }
]
```

This is the right way to avoid having the home page's aggressive budget silently pass for a slower dashboard route, or vice versa.

---

## The Workflow (Copy This)

These steps assume you already have LHCI running in CI from L08 and producing medianed results.

### Step 1: Establish Your Baseline

Before you set any threshold, you need real numbers from your real codebase on the CI infrastructure you actually use. Run LHCI five times on the current main branch (the median-of-five approach from L08) and record:

- LCP `numericValue` (milliseconds)
- TBT `numericValue` (milliseconds)
- CLS `numericValue` (unitless × 1000 for precision; check what Lighthouse actually stores)
- Performance `score` (0–1)
- Total JS transfer size (bytes) from the `resource-summary:script:size` audit

Write these down. These are your anchors. Every gate threshold you set will be derived from them.

### Step 2: Measure Your Variance

Run five more independent LHCI runs on the same commit. Calculate the standard deviation for each metric across your ten runs. A rough practical shortcut: note the spread between the best and worst run.

If LCP ranges from 1,800 ms to 2,400 ms (a 600 ms spread), your gate threshold needs to sit below 1,800 ms — otherwise a bad-luck run will fail builds that represent no real regression. A defensible LCP gate on this baseline is roughly median minus one standard deviation (or median minus half the observed spread as a simpler estimate). If your median LCP is 2,100 ms and the spread is 600 ms, your gate might be `maxNumericValue: 2700` (median + one spread unit), above which you are confident something real broke.

Wait — that direction matters. For `maxNumericValue` you are setting a *ceiling*. You want CI to fail when LCP gets *worse* (higher). So the ceiling should sit just above your worst legitimate run, not at your ideal. The ceiling catches regressions, not room-for-improvement.

```
ceiling = observed_max_on_green_commits + small_buffer
```

### Step 3: Write `budget.json`

Create `budget.json` at the project root. Decide which resource types matter for your app. For most apps, script size is the highest-leverage budget because JS is both the largest resource type and the most CPU-expensive to parse.

```json
[
  {
    "path": "/*",
    "resourceSizes": [
      { "resourceType": "script", "budget": 200 },
      { "resourceType": "total",  "budget": 600 }
    ],
    "resourceCounts": [
      { "resourceType": "third-party", "budget": 15 }
    ]
  },
  {
    "path": "/blog/*",
    "resourceSizes": [
      { "resourceType": "image",  "budget": 500 },
      { "resourceType": "script", "budget": 200 }
    ]
  }
]
```

Sizes are in **kilobytes** (transfer size, not uncompressed). Third-party count is number of requests.

### Step 4: Write `lighthouserc.js` Assertions

```js
// lighthouserc.js
module.exports = {
  ci: {
    collect: {
      numberOfRuns: 5,
      // ...your existing collect config
    },
    assert: {
      preset: 'lighthouse:no-pwa',

      // Override specific audits based on your Step 1–2 baseline
      assertions: {
        // --- Scores (0–1, warn at 0.85, error at 0.75) ---
        'categories:performance': ['error', {
          minScore: 0.75,
          aggregationMethod: 'median-run',
        }],

        // --- Metric numeric values (milliseconds) ---
        // Ceiling set at observed_max + buffer from Step 2
        'largest-contentful-paint': ['error', {
          maxNumericValue: 2700,  // ms — replace with YOUR ceiling
          aggregationMethod: 'median-run',
        }],
        'total-blocking-time': ['warn', {
          maxNumericValue: 350,   // ms
          aggregationMethod: 'median-run',
        }],
        'cumulative-layout-shift': ['error', {
          maxNumericValue: 0.15,  // unitless
          aggregationMethod: 'median-run',
        }],

        // --- Resource sizes (bytes — NOT kilobytes!) ---
        'resource-summary:script:size': ['error', {
          maxNumericValue: 204800,  // 200 KB in bytes
          aggregationMethod: 'median-run',
        }],

        // --- Item counts ---
        'render-blocking-resources': ['warn', {
          maxLength: 2,
        }],

        // --- Audits that don't apply — turn off rather than fight them ---
        'uses-http2': 'off',
      },
    },
    upload: {
      target: 'temporary-public-storage',
    },
  },
};
```

### Step 5: Validate Locally Before Merging

Run `lhci autorun` on your local build and confirm the gate passes on current main before you merge this config. A gate that fails on main from day one destroys trust immediately.

```bash
npm run build
lhci autorun
```

Green on main is your proof of baseline correctness.

### Step 6: Prove It With a Deliberate Regression

Create a branch. Introduce a known regression — add a large unnecessary script, deliberately delay LCP with a CSS `animation-delay`, or import a heavy library you do not need. Push. Watch CI go red.

This step is not optional. Until you have seen the gate fire on a real (if artificial) regression, you do not know your config is wired up correctly. Teams that skip this step discover six months later that their gate was silently passing everything because `budgetPath` was pointing to a nonexistent file.

A simple JS bundle regression:

```js
// src/utils/bloat.js  (new file on the regression branch)
// Importing a large library purely to test the gate
import _ from 'lodash'; // ~70 KB gzipped
export const noop = () => _.noop();
```

Import it in your entry point, build, push. If `resource-summary:script:size` is configured correctly, CI fails. Delete the branch.

---

## Produce the Artifact

Here is the complete skeleton for a typical React/Vite SPA with two route types. Fill in the bracketed values from your own Step 1–2 measurements.

**`budget.json`** (project root):

```json
[
  {
    "path": "/",
    "resourceSizes": [
      { "resourceType": "script", "budget": [YOUR_JS_BUDGET_KB] },
      { "resourceType": "total",  "budget": [YOUR_TOTAL_BUDGET_KB] }
    ],
    "resourceCounts": [
      { "resourceType": "third-party", "budget": [YOUR_3P_COUNT] }
    ]
  },
  {
    "path": "/app/*",
    "resourceSizes": [
      { "resourceType": "script", "budget": [YOUR_APP_JS_BUDGET_KB] }
    ]
  }
]
```

**`lighthouserc.js`** (project root):

```js
module.exports = {
  ci: {
    collect: {
      staticDistDir: './dist',
      url: [
        'http://localhost/',
        'http://localhost/app/dashboard',
      ],
      numberOfRuns: 5,
    },
    assert: {
      preset: 'lighthouse:no-pwa',
      assertions: {
        'categories:performance': ['error', {
          minScore: [YOUR_PERF_FLOOR],           // e.g. 0.72
          aggregationMethod: 'median-run',
        }],
        'largest-contentful-paint': ['error', {
          maxNumericValue: [YOUR_LCP_CEILING_MS], // e.g. 2800
          aggregationMethod: 'median-run',
        }],
        'total-blocking-time': ['warn', {
          maxNumericValue: [YOUR_TBT_CEILING_MS], // e.g. 400
          aggregationMethod: 'median-run',
        }],
        'cumulative-layout-shift': ['error', {
          maxNumericValue: [YOUR_CLS_CEILING],    // e.g. 0.12
          aggregationMethod: 'median-run',
        }],
        'resource-summary:script:size': ['error', {
          maxNumericValue: [YOUR_JS_BUDGET_KB * 1024], // convert to bytes!
          aggregationMethod: 'median-run',
        }],
      },
    },
    upload: {
      target: 'temporary-public-storage',
    },
  },
};
```

**GitHub Actions integration** (`.github/workflows/lhci.yml`):

```yaml
- name: Run Lighthouse CI
  run: lhci autorun
  env:
    LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}
```

The `LHCI_GITHUB_APP_TOKEN` enables LHCI to post status checks directly to the PR. Without it, the step still fails the workflow, but you lose the inline annotation on the PR diff.

---

## Pitfalls

### Pitfall 1: Mixing up budget.json KB vs assertion bytes

**Symptom:** Your JS budget is 200 and your builds never fail even when the bundle grows to 300 KB.

**Cause:** In `budget.json` the unit is kilobytes; in LHCI assertions the `maxNumericValue` for `resource-summary:script:size` is bytes. If you write `maxNumericValue: 200` in an assertion, you are gating at 200 bytes — a threshold that is always exceeded, so LHCI may suppress it or always error. If you write `budget: 200000` in budget.json, you are setting a 200 MB budget that is never exceeded.

**Fix:** Keep the units straight. Budget.json: KB. Assertions: bytes. `200 KB = 204800 bytes`. Write the conversion as a comment in the file.

### Pitfall 2: Using `optimistic` aggregation as the default and wondering why regressions slip through

**Symptom:** A 400 ms LCP regression lands in production. LHCI showed green. Post-mortem reveals one of the five runs happened to be fast.

**Cause:** `aggregationMethod` defaults to `optimistic`, meaning LHCI evaluates assertions against the best run.

**Fix:** Always set `aggregationMethod: 'median-run'` for gating assertions. Reserve `optimistic` only for aspirational warning-level audits where you want to celebrate good runs.

### Pitfall 3: Setting thresholds from arbitrary "good" values instead of your actual baseline

**Symptom:** CI fails on day one for perfectly normal builds because you set `minScore: 0.9` before measuring that your app currently scores 0.78.

**Cause:** Teams reach for round numbers. 90 sounds like an A. But if your current real-world score is 78 and you gate at 90, you have not created a regression gate — you have created a gate that fails every build until someone fixes the app.

**Fix:** Gate at baseline-minus-variance. A gate at `minScore: 0.70` on a codebase that currently scores 0.78 will catch a real regression (someone dropped it to 0.65) without failing normal builds. The aspiration to reach 0.90 belongs in your roadmap, not your gate.

### Pitfall 4: Combining `budgetPath` and `assertions` in one config block

**Symptom:** LHCI ignores one or the other, or throws a configuration error.

**Cause:** `budgetPath` and `assertions` are mutually exclusive in a single `assert` config object. The LHCI documentation is clear on this: you cannot use both in the same block.

**Fix:** Pick one mechanism per `assert` block. If you need both budget-style resource gating and score gating, use assertions for everything — LHCI assertions can check `resource-summary:script:size` (bytes) as `maxNumericValue`, which covers the resource budget case without requiring a separate `budget.json`.

Alternatively, keep `budget.json` for the resource constraints and point `budgetPath` at it, then use a separate assert block (if your LHCI version supports multiple assert blocks) or accept that only one mechanism is active. Check current LHCI documentation for your installed version. (Verify at the [LHCI configuration docs](https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md) for the exact behavior of your version.)

### Pitfall 5: Never actually seeing the gate fire

**Symptom:** You have a gate. It shows green. Six months later someone ships a 2× bundle increase and CI still shows green.

**Cause:** A misconfigured `staticDistDir`, a `budgetPath` pointing to a file that does not exist, or an assertion targeting an audit ID that does not appear in the report (e.g. a typo in `'largest-contentful-paint'`). LHCI does not always error loudly when an assertion ID matches nothing — it may silently skip it.

**Fix:** Run the deliberate regression test (Step 6) before you trust the gate. Also run `lhci assert --verbose` locally to see which assertions were evaluated, which were skipped, and why.

### Pitfall 6: Per-page thresholds that are too coarse

**Symptom:** Your home page has excellent performance but your dashboard has always been slow. The single shared gate is set to the dashboard's ceiling. When someone regresses the home page, the gate passes because the dashboard's permissive ceiling applies everywhere.

**Fix:** Use `matchingUrlPattern` to set separate assertion thresholds per URL pattern. Tighter for the marketing/acquisition path, looser for the authenticated app shell. A single catchall pattern misses route-specific regressions.

### Pitfall 7: Gating on PWA audits when you are not building a PWA

**Symptom:** The gate fails every run because `installable-manifest` or `service-worker` audits are not applicable.

**Fix:** Use `lighthouse:no-pwa` as your preset instead of `lighthouse:recommended`. Or explicitly set the inapplicable audits to `'off'` in your assertions block.

---

## Terms Used

**`budget.json`**  
A JSON array file consumed by Lighthouse's core engine at audit time. Each entry targets a URL path pattern and specifies `resourceSizes` (KB), `resourceCounts` (integers), and optionally `timings` (ms) that pages must stay within. Produces the `performance-budget` audit in the Lighthouse report.

**LHCI assertions**  
Rules defined in `lighthouserc.js` (or equivalent YAML) under the `assert.assertions` key. Evaluated post-run by the LHCI CLI against saved report JSON. Can check any audit's `score`, `numericValue`, or item `length`.

**`minScore`**  
Assertion property that checks `audit.score` (a 0–1 float). Fails if the score falls below this value.

**`maxNumericValue`**  
Assertion property that checks `audit.numericValue`. Units depend on the audit: milliseconds for timing metrics, bytes for size audits. The most common source of unit confusion in LHCI configs.

**`maxLength`**  
Assertion property that checks `audit.details.items.length` — the count of flagged items in a list-type audit (e.g. number of render-blocking resources).

**`preset`**  
A named base configuration that LHCI provides (`lighthouse:all`, `lighthouse:recommended`, `lighthouse:no-pwa`). Provides a full default assertion ruleset that you then selectively override.

**`lighthouse:recommended`**  
Preset: requires perfect scores on all non-performance audits, warns on performance metrics below 0.9. Practical starting point for most projects.

**`lighthouse:no-pwa`**  
Preset: same as `lighthouse:recommended` minus all PWA audits. Use when you are not targeting PWA capabilities.

**`aggregationMethod`**  
Controls how LHCI combines multiple runs before evaluating an assertion. `optimistic` uses the best run (most lenient), `pessimistic` uses the worst (strictest), `median-run` uses the run closest to the median performance score (most representative).

**`median-run`**  
The LHCI aggregation method that selects a single representative run (whose performance score is nearest the median across all runs) and evaluates assertions against all metrics from that one run. Preserves metric correlation and is the recommended setting for gating.

**`matchingUrlPattern`**  
A regex string in an `assertMatrix` entry that scopes an assertion block to URLs matching the pattern. Enables per-route performance gates.

**`assertMatrix`**  
An alternative to `assertions` in the LHCI config that accepts an array of objects, each with a `matchingUrlPattern` and its own `assertions` block. Enables different thresholds for different pages.

**`budgetPath`**  
The `assert` config key that points LHCI to a `budget.json` file. Mutually exclusive with `assertions` in the same assert block.

**`warn` vs `error`**  
The two severity levels for LHCI assertions. `warn` emits advisory output but lets CI pass; `error` fails the CI step. Use `warn` for metrics you are tracking but not yet enforcing, `error` for regressions you cannot ship.

**Baseline-minus-variance threshold**  
The principled method for setting gate thresholds: measure your current real values, measure your run-to-run variance, set the gate ceiling at your observed maximum on green commits plus a small buffer. This ensures the gate catches genuine regressions without failing on noise.

---

## Going Deeper

The enforcement mechanism you have now built is only as good as the numbers feeding it. Read the LHCI source for assertion evaluation to understand exactly how `median-run` selection works, especially the edge case where all five runs cluster at one value — the selected run may not intuitively feel like a "median." More importantly: everything in this lesson gates on **lab** data. A gate that passes is not a guarantee that real users are having a good experience. The next rung, L10, treats Lighthouse as one instrument in a full quality program — where lab data drives the gate and field data from CrUX drives the verdict on whether the gate is calibrated correctly. A green gate on a bad CrUX distribution is the sign that your thresholds are too loose; L10 shows you how to close that loop.

To go deeper on assertions API specifics, the canonical reference is the LHCI configuration documentation at [https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md](https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md). For budget.json schema, see [https://web.dev/use-lighthouse-for-performance-budgets](https://web.dev/use-lighthouse-for-performance-budgets) and [https://github.com/GoogleChrome/lighthouse/issues/15203](https://github.com/GoogleChrome/lighthouse/issues/15203) for ongoing discussion about the future of budgets in Lighthouse core. Both surfaces are actively maintained; always verify exact field names against your installed versions.
