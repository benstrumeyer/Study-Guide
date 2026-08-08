# Scripting Lighthouse in CI with LHCI
> **The automation rung**: Wire `@lhci/cli` into a real repo so every PR runs N audits, uploads the report, and posts a status check — the prerequisite for gating.

**Tier:** Advanced  ·  **Lesson handle:** Wire `@lhci/cli` into a real repo's CI so every PR runs N audits, uploads the report, and posts a status — and capture two consecutive runs to show the median is stable enough to trend.

---

## Intuition

Think about how a weather station works. A single thermometer reading tells you almost nothing — the reading might have been taken during a momentary gust from a warm vent. What makes a weather station useful is that it takes many readings on a fixed schedule, stores them in a log, and posts the current summary somewhere the public can see it. Each individual reading is noise; the log is signal; the posting makes it actionable.

Running Lighthouse manually in DevTools is one thermometer reading. `@lhci/cli` is the weather station. It:

1. **Collects** — runs Lighthouse N times against your built site, from a consistent synthetic environment.
2. **Asserts** — checks the results against thresholds you declare, and exits non-zero if they fail.
3. **Uploads** — ships the full JSON reports somewhere persistent so you can browse them, diff them, and trend them over time.

The commands map directly: `lhci collect`, `lhci assert`, `lhci upload`. There is also `lhci autorun`, which runs all three in sequence with sensible defaults — useful for getting started, slightly less transparent once you need fine-grained control.

What you end up with is a pipeline that knows, for every commit, whether the site got meaningfully slower — not because a developer eyeballed a tab, but because a deterministic process ran the same audit the same way and stored proof.

---

## What's actually happening

### The `@lhci/cli` lifecycle

LHCI is a Node CLI package (`@lhci/cli`) that wraps the same Lighthouse engine you run in DevTools, but adds orchestration on top. Its three main subcommands each do one job:

**`lhci collect`**

Spins up a headless Chromium, points it at your URLs, runs `lighthouse` against each URL `numberOfRuns` times (default: 3), and saves the raw JSON results to `.lighthouseci/` in the working directory. No network call goes out yet. The JSON files are the ground truth.

Two modes for serving your site during collection:

- **`staticDistDir`**: LHCI itself serves your pre-built HTML directory with a local file server. Zero configuration — just point it at `dist/` or `build/` and it handles the rest. This is the correct choice for any SPA or static site that builds to a folder.
- **`startServerCommand`**: LHCI runs a shell command to start your server, waits for a port to open, then runs audits, then kills the server. Use this for SSR apps (Next.js in server mode, Express, etc.) that need a real process to serve pages.

**`lhci assert`**

Reads the `.lighthouseci/` results and checks them against assertions you've declared in your config. Each assertion is a predicate on a metric or audit result. You can assert against median, minimum, or individual-run values. Exit code 0 = pass; exit code 1 = at least one assertion failed. This is what gates the build in the next lesson — for this lesson, we're setting it up without failing the build yet.

**`lhci upload`**

Ships the collected JSON to a storage backend. Two backends matter:

- **`temporary-public-storage`**: A Google-hosted cloud bucket. Reports are retained for a short period (currently seven days — check the official docs for the current retention window, as this has changed before). No authentication required. You get a public URL to the report viewer per run. Good for getting started and for public projects where you don't need history beyond a sprint.
- **`lhci` (LHCI Server)**: A self-hosted Node server backed by SQLite, MySQL, or PostgreSQL. Stores reports indefinitely, exposes a dashboard UI at port 9001, supports multi-project and multi-branch tracking, and is the right choice for any team that wants to trend scores over weeks or months. Requires a `LHCI_TOKEN` secret per project.

The LHCI Server can be self-hosted on any Node environment, or run via Docker using the official `patrickhulce/lhci-server` image. For most teams starting out, temporary-public-storage is fine through the first few sprints; migrate to a self-hosted server once you want to plot regressions across a release cycle.

### The config file

LHCI reads configuration from `lighthouserc.js`, `lighthouserc.cjs`, or `lighthouserc.json` in the project root (or wherever you point `--config`). The structure mirrors the three-command lifecycle:

```js
// lighthouserc.js
module.exports = {
  ci: {
    collect: { /* how to collect */ },
    assert:  { /* what to check */ },
    upload:  { /* where to store */ },
  },
};
```

Every CLI flag for a child command can also be set under its key in the config. The `autorun` command reads the same file and executes collect → assert → upload in sequence.

### numberOfRuns and median aggregation

Rung 6 established that a single run is noise. `numberOfRuns` is how you buy stability in CI. The default is 3; the official guidance is to use 3–5 for most pipelines. More than 5 is rarely worth the build time unless your metric is extremely variable.

When you run `lhci assert`, assertions by default apply against the **median** run — not the best, not the worst, not an average. The median is used because it is resistant to outliers. If one of three runs had an unusually slow LCP because the CI runner got CPU-throttled for a second, the median of the other two runs still reflects true performance. Assertions can be configured to apply against `p10`, `p50`, or `median` explicitly.

When you upload to the LHCI Server, the server stores all runs and displays the median in the dashboard. This is the number you track over time.

### GitHub integration: two paths

**Path A: Roll your own workflow with `@lhci/cli` directly**

Install `@lhci/cli` as a dev dependency or install it globally in CI (`npm install -g @lhci/cli@0.15.x`). Run it as a step after your build step. You control the full lifecycle.

For PR status checks, LHCI needs a GitHub App token (stored as a repository secret named `LHCI_GITHUB_APP_TOKEN`). With the token present, `lhci upload` automatically posts a commit status to GitHub for each category — Performance, Accessibility, Best Practices, SEO — showing the score against any assertions you've configured.

One important subtlety: for the status check to be attached to the correct PR, your checkout step must use `ref: ${{ github.event.pull_request.head.sha }}` rather than the default merge commit. Without this, GitHub receives the status but can't connect it to the right PR.

**Path B: `treosh/lighthouse-ci-action`**

A pre-built GitHub Action available on the Marketplace (`treosh/lighthouse-ci-action`, currently v12). It wraps the `@lhci/cli` lifecycle with sensible defaults and handles the GitHub App integration automatically. You provide inputs like `urls`, `uploadArtifacts: true`, `temporaryPublicStorage: true`, and optionally `configPath` pointing at your `lighthouserc.json`. Faster to bootstrap, slightly less transparent about exactly what LHCI commands are running underneath.

For teams that want full control over the lifecycle (different Node versions, custom server startup, GitLab/Jenkins/CircleCI), Path A with `@lhci/cli` directly is the more portable choice.

```mermaid
sequenceDiagram
    participant Dev
    participant GH as GitHub Actions
    participant LHCI as lhci autorun
    participant Chrome as Headless Chrome
    participant Store as Upload target
    participant PR as GitHub PR

    Dev->>GH: push commit to PR branch
    GH->>GH: npm ci and npm run build
    GH->>LHCI: run lhci autorun
    LHCI->>Chrome: launch and audit URL, 3 to 5 times
    Chrome-->>LHCI: Lighthouse result JSON per run
    LHCI->>LHCI: pick median run, evaluate assertions
    LHCI->>Store: upload report JSON
    Store-->>LHCI: report URL
    LHCI->>PR: post status check per category
```
*The LHCI pipeline as a sequence: one push triggers collect, assert, and upload before GitHub sees a status.*

### Reports as pipeline artifacts

Whether you use temporary-public-storage or a self-hosted server, you should also upload the `.lighthouseci/` directory as a CI artifact. This gives you the raw HTML and JSON reports directly in the pipeline run, independent of the upload target. The HTML reports are human-readable and browsable without any server. In GitHub Actions, this is a one-liner with the `upload-artifact` action.

---

## The workflow (copy this)

This procedure assumes a GitHub Actions pipeline and a project with a static build step. Adapt `build` and `staticDistDir` for your stack.

**Prerequisites:**
- Node 18 or later in CI
- A project that has a `build` npm script producing a `dist/` (or equivalent) folder
- A GitHub repository

**Step 1: Install LHCI as a dev dependency**

```bash
npm install --save-dev @lhci/cli
```

Pinning to a specific version (e.g., `@lhci/cli@0.15.x`) is recommended so CI doesn't silently pick up a breaking upgrade.

**Step 2: Create `lighthouserc.js` in the project root**

Start with this skeleton (full template in the next section):

```js
module.exports = {
  ci: {
    collect: {
      staticDistDir: './dist',
      numberOfRuns: 3,
    },
    assert: {
      preset: 'lighthouse:no-pwa',
      assertions: {
        'categories:performance': ['warn', { minScore: 0.8 }],
        'categories:accessibility': ['warn', { minScore: 0.9 }],
      },
    },
    upload: {
      target: 'temporary-public-storage',
    },
  },
};
```

Notice that assertions use `warn` rather than `error` here. This means the pipeline logs the failure clearly but does not exit non-zero. You are measuring and surfacing — not yet gating. Gating is Rung 9. Switching `warn` to `error` is the only change needed when you're ready to enforce.

**Step 3: Add the LHCI workflow to `.github/workflows/lhci.yml`**

See the full example in the next section.

**Step 4: Create a GitHub App for status checks (optional but recommended)**

Follow the official LHCI docs to create a GitHub App with `statuses: write` permission, install it on your repo, and save the private key as `LHCI_GITHUB_APP_TOKEN` in your repository secrets. Without this, audits still run and upload — you just won't see the per-category status checks on PRs.

**Step 5: Open a PR and inspect the output**

After the workflow runs, check:
- The Actions tab: you should see the LHCI step complete with logged scores per run and the median.
- The Artifacts section: you should see a zipped `.lighthouseci/` folder downloadable from the run.
- PR checks: if you set up the GitHub App, you should see lighthouse-ci checks (Performance, Accessibility, etc.) on the PR.
- The uploaded report URL: logged by LHCI at the end of the upload step.

**Step 6: Capture two consecutive runs and compare medians**

Trigger the workflow twice — once on the same commit, or once on two commits with no code changes. Download the `.lighthouseci/` artifacts from both runs and compare the `lhr-*.json` files. The median Performance score across runs should vary by only a few points at most. This gives you the baseline stability confidence you need before you start trending.

---

## Produce the artifact

### `lighthouserc.js` — full annotated template

```js
// lighthouserc.js
// Lighthouse CI configuration. Commit this file to the repo.
module.exports = {
  ci: {
    collect: {
      // === Serving your site ===
      // Option A: LHCI serves a pre-built static directory.
      // Change to match your build output folder.
      staticDistDir: './dist',

      // Option B: LHCI starts your server, waits for port, then audits.
      // Comment out staticDistDir and uncomment these two lines instead:
      // startServerCommand: 'npm run serve:lhci',
      // url: ['http://localhost:3000/', 'http://localhost:3000/about'],

      // Number of Lighthouse runs per URL. Default is 3.
      // 3 is a good starting point; increase to 5 for noisier metrics.
      numberOfRuns: 3,

      // Pass additional Lighthouse flags if needed:
      // settings: {
      //   onlyCategories: ['performance', 'accessibility'],
      // },
    },

    assert: {
      // Preset turns on common audit assertions. Options:
      //   'lighthouse:all'    — all audits (strict, noisy to start)
      //   'lighthouse:no-pwa' — all audits minus PWA (recommended for most)
      preset: 'lighthouse:no-pwa',

      assertions: {
        // 'warn' logs the failure but exits 0 (pipeline keeps running).
        // Change to 'error' when you're ready to gate (Rung 9).

        // Score assertions: minScore is 0–1.
        'categories:performance':   ['warn', { minScore: 0.8 }],
        'categories:accessibility': ['warn', { minScore: 0.9 }],
        'categories:best-practices':['warn', { minScore: 0.9 }],
        'categories:seo':           ['warn', { minScore: 0.9 }],

        // Metric assertions (numeric, in milliseconds or unitless):
        // 'first-contentful-paint': ['warn', { maxNumericValue: 2000 }],
        // 'largest-contentful-paint': ['warn', { maxNumericValue: 3000 }],
        // 'total-blocking-time': ['warn', { maxNumericValue: 300 }],
        // 'cumulative-layout-shift': ['warn', { maxNumericValue: 0.1 }],
      },
    },

    upload: {
      // 'temporary-public-storage': hosted by Google, reports expire.
      // Good for getting started. Check current retention window in LHCI docs.
      target: 'temporary-public-storage',

      // Self-hosted LHCI Server (uncomment when you have one running):
      // target: 'lhci',
      // serverBaseUrl: 'https://your-lhci-server.example.com',
      // token: process.env.LHCI_TOKEN,
    },
  },
};
```

### `.github/workflows/lhci.yml` — full workflow

```yaml
name: Lighthouse CI

on:
  push:
    branches: [main]
  pull_request:
    # Use the PR head SHA so GitHub can attach status checks to the correct PR.
    # Without this, status checks arrive detached from the PR.

jobs:
  lighthouse:
    name: Lighthouse Audit
    runs-on: ubuntu-latest
    steps:
      # 1. Check out the PR head commit (not the synthetic merge commit).
      #    This matters for status check attachment.
      - name: Checkout
        uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          fetch-depth: 0  # Full history; LHCI uses git ancestry for comparisons.

      # 2. Set up Node. Match the version your project targets.
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      # 3. Install dependencies.
      - name: Install dependencies
        run: npm ci

      # 4. Build the site. Produces the staticDistDir LHCI will serve.
      - name: Build
        run: npm run build

      # 5. Install LHCI globally (or use npx — either works).
      - name: Install LHCI
        run: npm install -g @lhci/cli@0.15.x

      # 6. Run collect → assert → upload.
      #    lhci autorun reads lighthouserc.js and runs all three commands.
      - name: Run LHCI
        run: lhci autorun
        env:
          # Attach GitHub App status checks to the PR.
          # Store the key in Settings > Secrets > LHCI_GITHUB_APP_TOKEN.
          LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}

      # 7. Upload the raw .lighthouseci/ folder as a pipeline artifact.
      #    Gives you the HTML + JSON reports even after temporary-public-storage expires.
      - name: Upload LHCI artifacts
        uses: actions/upload-artifact@v4
        if: always()  # Upload even if lhci autorun exits non-zero.
        with:
          name: lighthouse-reports-${{ github.run_id }}
          path: .lighthouseci/
          retention-days: 30
```

### Package.json shortcut (optional)

Add a script so developers can run the full lifecycle locally before pushing:

```json
{
  "scripts": {
    "lhci": "lhci autorun",
    "serve:lhci": "npx serve dist -p 3000"
  }
}
```

### Two-run stability check (shell script)

Run this locally after two CI runs to compare medians:

```bash
#!/usr/bin/env bash
# Assumes you've downloaded run-1/ and run-2/ from GitHub Artifacts.
# Prints the performance score median from each run.

for dir in run-1 run-2; do
  echo "=== $dir ==="
  # LHCI stores a manifest.json listing each run and its computed median.
  cat "$dir/manifest.json" | node -e "
    const runs = JSON.parse(require('fs').readFileSync('/dev/stdin','utf8'));
    const median = runs.find(r => r.isRepresentativeRun);
    if (median) {
      const lhr = JSON.parse(require('fs').readFileSync(median.jsonPath,'utf8'));
      console.log('Performance:', lhr.categories.performance.score);
      console.log('LCP:', lhr.audits['largest-contentful-paint'].numericValue, 'ms');
      console.log('TBT:', lhr.audits['total-blocking-time'].numericValue, 'ms');
    }
  "
done
```

If the median Performance scores differ by more than 5 points across two identical-code runs on the same branch, your CI environment is too noisy. Common fixes: dedicate a runner, increase `numberOfRuns` to 5, or move to a quieter runner tier.

---

## Pitfalls

### Pitfall 1: Auditing the dev server instead of the production build

**Symptom:** Scores in CI look wildly different from production, or vary massively between runs. Source maps are unminified, Hot Module Replacement code is included, network waterfalls look nothing like what users see.

**Fix:** Always run LHCI against a production build. The build step (`npm run build`) must run before `lhci collect`. If you use `startServerCommand`, point it at `npm run preview` or `npx serve dist`, not `npm run dev`.

---

### Pitfall 2: Single run = noise treated as a signal

**Symptom:** You set `numberOfRuns: 1` to save time. A PR shows a 7-point performance drop. The developer rerolls the CI job and it passes. Confusion and distrust ensue.

**Fix:** Never use `numberOfRuns: 1` in a measurement pipeline. The default of 3 is the minimum. If CI time is a concern, optimize elsewhere — parallelize other steps, use faster runners — before cutting runs.

---

### Pitfall 3: Asserting against a moving target (preset too strict too early)

**Symptom:** You use `'lighthouse:all'` preset on a legacy site. The pipeline immediately fails on dozens of PWA audits and `uses-http2` checks that aren't actionable right now. Developers ignore the CI step.

**Fix:** Start with `'lighthouse:no-pwa'` and override individual audits to `off` if they're known non-issues for your project. Add constraints incrementally as you fix the underlying issues. A gate that's always red teaches the team to ignore gates.

---

### Pitfall 4: Using `warn` forever

**Symptom:** LHCI logs warnings on every PR. Nobody reads them. Scores silently regress over six months.

**Fix:** `warn` is scaffolding, not a destination. Set a team calendar reminder for 4–6 weeks after setup to flip critical assertions from `warn` to `error`. If an assertion keeps failing, fix the underlying issue rather than raising the threshold. Rung 9 covers assertion thresholds grounded in variance.

---

### Pitfall 5: Status checks detached from the PR

**Symptom:** You see GitHub status checks in your commit history but not on the PR itself, or they appear on the wrong PR.

**Fix:** In your checkout step, add `ref: ${{ github.event.pull_request.head.sha }}`. By default, `actions/checkout` uses the synthetic merge commit (`refs/pull/N/merge`), not the actual PR head commit. GitHub's status check system associates the status with the `sha` of the commit that triggered the workflow, so if that SHA is the merge commit, the check won't surface correctly on the PR conversation view.

---

### Pitfall 6: Temporary public storage treated as durable storage

**Symptom:** You link to LHCI report URLs in tickets or retros. A week later the links are dead. You have no historical baseline to compare against.

**Fix:** Always upload `.lighthouseci/` as a pipeline artifact (with `if: always()` so it uploads even on failure). Use temporary-public-storage for the share link, but treat the artifact as the source of truth. For teams that need historical trend data, invest in a self-hosted LHCI Server backed by a real database (SQLite is fine for small teams, PostgreSQL for larger ones).

---

### Pitfall 7: `lhci autorun` CLI flag syntax

**Symptom:** You try to override `numberOfRuns` on the command line with `lhci autorun --collect.numberOfRuns 5` and it silently ignores the value.

**Fix:** LHCI requires `=` syntax for child command flags when using `autorun`: `lhci autorun --collect.numberOfRuns=5`. The space-separated form does not work. When in doubt, set values in the config file rather than relying on CLI overrides.

---

### Pitfall 8: Forgetting `fetch-depth: 0` with the LHCI Server

**Symptom:** When uploading to a self-hosted LHCI Server, build comparisons show no ancestor build to diff against, or the "changes since last build" chart is always empty.

**Fix:** LHCI uses git ancestry to find the comparison build on the server. `actions/checkout@v4` defaults to a shallow clone (depth 1), which means git ancestry is truncated. Add `fetch-depth: 0` to the checkout step to give LHCI the full history it needs to walk backwards and find the nearest uploaded ancestor.

---

### Pitfall 9: Running LHCI on push to main without a PR baseline

**Symptom:** Your workflow only runs on `pull_request`, so your `main` branch has no LHCI history. When you open a PR, the server has nothing to compare against.

**Fix:** Run the workflow on both `push` (for `main`) and `pull_request`. The `main` branch runs build history on the server; PR runs compare against it. This is the prerequisite for the "compare to previous build" UI and assertion modes in Rung 9.

---

## Terms used

**`@lhci/cli`**
The Node CLI package that wraps the Lighthouse engine with collect/assert/upload orchestration. Install once globally in CI or as a devDependency.

**`lhci collect`**
The LHCI subcommand that runs Lighthouse N times per URL and writes raw JSON results to the `.lighthouseci/` directory. Nothing is uploaded yet at this stage.

**`lhci assert`**
The LHCI subcommand that reads the collected JSON and checks results against assertions declared in the config. Exits 0 on pass, 1 on failure.

**`lhci upload`**
The LHCI subcommand that ships the collected JSON to a storage backend (temporary-public-storage or a self-hosted LHCI Server).

**`lhci autorun`**
A convenience command that runs collect, assert, and upload in sequence using the same `lighthouserc.js` config. Equivalent to running the three commands individually with the same options.

**`lighthouserc.js` / `lighthouserc.json`**
The configuration file LHCI reads by default. Structured as `ci.collect`, `ci.assert`, `ci.upload`. Can be `.js`, `.cjs`, or `.json`.

**`numberOfRuns`**
A `collect`-section setting that controls how many Lighthouse runs LHCI performs per URL. Default is 3. Assertions apply against the median run unless configured otherwise.

**`staticDistDir`**
A `collect`-section setting that tells LHCI to serve a local directory with a built-in static file server. The correct mode for pre-built SPAs and static sites.

**`startServerCommand`**
A `collect`-section setting that tells LHCI to run a shell command to start a server process before auditing. Use for SSR apps that need a real server.

**Temporary public storage**
A Google-hosted upload target for LHCI reports. Reports are publicly accessible via URL but expire after a short period. No authentication required. Check the current retention window in the official LHCI documentation.

**LHCI Server**
A self-hosted Node server that stores LHCI reports in SQLite, MySQL, or PostgreSQL and exposes a dashboard UI for historical trend analysis and build comparison. The durable alternative to temporary public storage.

**`LHCI_GITHUB_APP_TOKEN`**
A GitHub App private key stored as a repository secret. Enables LHCI to post per-category commit status checks directly to GitHub PRs.

**`treosh/lighthouse-ci-action`**
A third-party GitHub Action on the Marketplace that wraps the LHCI lifecycle with minimal configuration. An alternative to running `@lhci/cli` directly in a workflow.

**`warn` vs `error` (assertion severity)**
In LHCI assertions, `warn` logs the failure but exits 0 (pipeline continues). `error` exits 1 (pipeline fails). Use `warn` while establishing baselines; switch to `error` when ready to gate (covered in Rung 9).

**Representative run**
LHCI's term for the run whose metrics are closest to the median across all runs for a URL. The `manifest.json` file marks one run as `isRepresentativeRun: true`. This is the run whose data is displayed in the LHCI Server dashboard and used in assertions.

**`manifest.json`**
A file written by `lhci collect` in the `.lighthouseci/` directory that lists all collected runs, their local JSON paths, and which one is the representative (median) run.

---

## Going deeper

**Study next:**

- **LHCI Server setup guide**: The official [LHCI Server documentation](https://googlechrome.github.io/lighthouse-ci/docs/server.html) covers the Docker image, database configuration, and the admin API for managing projects and tokens. Run the server locally with SQLite first (`npx @lhci/server --storage.sqlDatabasePath=./lhci.db`) to see the dashboard before committing to infrastructure.

- **`manifest.json` and raw LHR JSON**: The `lhr-*.json` files in `.lighthouseci/` are complete Lighthouse Result objects. Every audit result, every metric, every opportunity estimate is in there. Understanding the schema is the foundation for building custom reporting scripts on top of LHCI output.

- **GitLab CI / CircleCI / Jenkins**: The `@lhci/cli` commands are shell-agnostic. The GitHub Actions workflow shown here translates directly — replace `actions/checkout@v4` with your CI's equivalent checkout step and the rest is the same `lhci autorun` invocation.

- **`treosh/lighthouse-ci-action` inputs**: If you go the Marketplace Action route, read its README for the full input surface: `configPath`, `uploadArtifacts`, `temporaryPublicStorage`, `githubAppToken`, and URL interpolation for multi-URL audits.

**Bridge to Rung 9:**

Now that you have a pipeline producing stable medians per commit and surfacing them to the team, the next question is obvious: at what point do you fail the build? Rung 9 — Budgets and Assertions as Gates — picks up exactly here: how to set thresholds grounded in your project's own variance so the gate catches real regressions without producing flaky build failures on noise. The `warn`-to-`error` flip is one line; choosing the right threshold is the hard part.
