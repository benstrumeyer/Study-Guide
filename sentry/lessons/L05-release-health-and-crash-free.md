# Release Health: Crash-Free Sessions and Adoption
> **Errors need a denominator**: crash-free rates turn a raw error count into a verdict on whether your release made things better or worse.

**Tier:** Intermediate  ·  **Lesson handle:** Tag two deploys with distinct releases, drive sessions through both, and read the Release Health view to state — with the crash-free-sessions number — whether the newer release is healthier than the one before it.

---

## Intuition

Imagine you run a restaurant. One Tuesday you get five complaints. Is that bad? You have no idea until you know how many diners walked through the door. If you served 500 tables, five complaints is 1% — fine. If you served eight tables, five complaints is 63% — a catastrophe.

Errors-per-day is the same problem. "We got 40 errors on the v1.2 deploy" tells you nothing on its own. Were those 40 errors spread across 40,000 user sessions? Or did 40 users each crash once and no one could use the app at all?

Release health answers that question by tracking *sessions* — individual interactions between a user and your app — and counting what fraction of them ended without a crash. That fraction, the crash-free rate, is a normalized score you can compare across releases regardless of traffic volume.

Think of it like a surgeon's mortality rate instead of a raw body count. A surgeon who performed two operations and lost one patient has a 50% mortality rate. A surgeon who performed 10,000 operations and lost two has a 0.02% rate. Volume matters. Release health gives you the denominator.

The practical upshot: when you ship v1.3, you don't ask "did we get any errors?" (you always do). You ask "is the crash-free rate for v1.3 better or worse than v1.2 at the same point in its adoption curve?" That question has a crisp, comparable answer, and it's the right question for deploy gating and rollback decisions.

---

## What's actually happening

### Sessions: the unit of measurement

A **session** is a single continuous interaction between one user and your application. The SDK starts a session when the application starts (or, in browser/mobile contexts, when the user opens or returns to the app) and ends it when the user leaves or the app shuts down.

Every session carries:
- A start timestamp
- A link to the current **release** (whatever string you passed as `release` in `Sentry.init`)
- A link to the current **environment** (e.g. `production`, `staging`)
- An optional **distinct user ID** — used for crash-free *users* calculations
- A terminal **status**

The terminal status is the most important field. It must be one of four values:

| Status | Meaning |
|---|---|
| `exited` | The session ended cleanly — user closed the tab, app shut down gracefully, HTTP request completed. |
| `crashed` | An unhandled error terminated the session. In a browser this is an unhandled exception. In a mobile app, a hard crash. |
| `errored` | The session had at least one error (handled or unhandled) but the process did not terminate. Sometimes called "error-rate" sessions. |
| `abnormal` | The session fate is unknown — device ran out of battery, browser was killed by the OS, the app timed out and was force-quit. |

For the purposes of the crash-free rate, Sentry counts a session as "crashed" if its status is `crashed`. Sessions with `errored` status are tracked separately in the UI (they are included in the "errored" row) but they do not hurt the crash-free sessions number the way a hard crash does.

```mermaid
stateDiagram-v2
    [*] --> Active: session starts
    Active --> Exited: app closes cleanly
    Active --> Crashed: unhandled fatal error
    Active --> Errored: handled error, session continues
    Errored --> Exited: app closes cleanly
    Errored --> Crashed: later fatal error
    Active --> Abnormal: killed by OS, battery, timeout
    Exited --> [*]
    Crashed --> [*]
    Abnormal --> [*]
```
*Every session ends in exactly one of four terminal states — only `Crashed` counts against the crash-free rate.*

**Crash-free sessions rate** = (sessions that did NOT crash) ÷ (total sessions) × 100

**Crash-free users rate** = (distinct users who did NOT crash) ÷ (distinct users who had at least one session) × 100

Both metrics are scoped to a time range and a release. The user rate requires that you set `Sentry.setUser({ id: '...' })` (or equivalent) so Sentry can count distinct users across sessions.

### How the SDK sends sessions

Most SDKs handle session lifecycle automatically once `release` is configured. The exact mechanism depends on platform:

- **Browser JavaScript**: The `BrowserSession` integration (enabled by default) starts a session on page load and closes it when the page unloads. If the user navigates back within 30 seconds of closing, the old session is resumed rather than a new one started. You can disable this by removing the `BrowserSession` integration from the `integrations` array.

- **Node.js / server SDKs**: The `httpIntegration` creates one session per incoming HTTP request. Each request is its own session. To disable: `httpIntegration({ trackIncomingRequestsAsSessions: false })`.

- **Mobile (React Native, Android, iOS)**: Sessions correspond to app foreground periods. The SDK tracks background/foreground transitions and reports a new session each time the app comes to foreground after being backgrounded for longer than a configurable threshold (typically 30 seconds).

- **Desktop / .NET / Python**: `autoSessionTracking: true` (or the equivalent flag for the platform) starts a session on app startup and ends it on shutdown.

The SDK batches and sends session aggregates to Sentry's ingest endpoint on a regular flush interval. You do not need to call any session API explicitly in most cases.

### Releases and adoption

A **release** in Sentry is just a string — a version identifier you supply. Sentry creates a Release object the first time it sees a session or event tagged with a release string it hasn't seen before (you can also pre-create releases via the API or CLI, which is what L04 covered for source maps).

**Release adoption** is the percentage of your total session traffic that is running a given release over the last 24 hours. If v1.2 had 10,000 sessions yesterday and v1.3 has had 3,000 sessions in the last 24 hours of a phased rollout, v1.3's adoption is shown as a fraction of total traffic. This lets you see whether a new release is spreading through your user base or stuck at a low adoption level.

The Releases list view shows each release with:
- Adoption percentage (and a sparkline chart of adoption over time)
- Crash-free sessions rate
- Crash-free users rate
- New issues introduced by this release
- Regressed issues (issues that were resolved in a previous release but reappeared)
- Total sessions

The Release Detail view (click into a release) shows you a deeper time series of crash-free rate, a breakdown by environment, and side-by-side comparison to the previous release.

### Environments: separating prod from staging

Sentry's **environment** tag (`environment: 'production'` in your init config) is a first-class filter everywhere in the UI, including Release Health. This matters enormously: a staging deploy with intentional error injection would tank your crash-free numbers if staging sessions counted alongside production sessions. They don't, as long as you tag your environments correctly.

In the Release Health view you can switch the environment filter at the top of the page. Most teams look at `production` exclusively for deploy-gating decisions, and use `staging` or `preview` data only to check that the release even starts sessions correctly before it hits prod.

### Using release health as a deploy gate and rollback signal

The release health workflow looks like this in practice:

1. **Before you promote a canary or percentage rollout**, check the crash-free sessions rate for the new release against the previous one in the same environment.
2. If the new release shows a *lower* crash-free rate and the difference is statistically significant (rule of thumb: at least several hundred sessions, and the drop is more than 0.5–1 percentage point), that is a rollback signal.
3. If the new release shows equal or improved crash-free rate AND adoption is growing normally (no sudden drop-off suggesting users are bouncing), promote it.
4. Use Sentry's **crash rate monitors** (under Monitors & Alerts) to get paged automatically if crash-free sessions for a release drops below a threshold you define — e.g., alert if crash-free sessions drops below 99% in production.

This transforms Sentry from a passive error archive into an active deploy-gating signal.

---

## The workflow (copy this)

This workflow uses a simple Node.js Express app as the vehicle. The same steps apply to any platform — swap in your SDK's init pattern.

### Step 1 — Install dependencies

```bash
npm install @sentry/node express
```

### Step 2 — Create two "releases" with distinct version strings

In a real project these would come from your build system (e.g., `git describe --tags`). For this exercise, use literal strings so they're easy to identify in the UI.

Create two files: `app-v1.js` and `app-v2.js`. They share the same structure but use different `release` values and intentionally behave differently.

### Step 3 — Write app-v1.js (the "worse" release)

```js
// app-v1.js  — release: "my-app@1.0.0"
const Sentry = require('@sentry/node');
const express = require('express');

Sentry.init({
  dsn: 'YOUR_DSN_HERE',
  release: 'my-app@1.0.0',
  environment: 'production',
  // Session tracking is on by default for Node httpIntegration.
  // Each incoming request = one session.
});

const app = express();

// This route works fine — sessions will exit cleanly.
app.get('/ok', (req, res) => {
  res.send('all good');
});

// This route crashes 50% of the time — intentionally hurts crash-free rate.
app.get('/risky', (req, res) => {
  if (Math.random() < 0.5) {
    throw new Error('Simulated crash in v1.0.0');
  }
  res.send('got lucky');
});

// Sentry error handler must come after routes.
Sentry.setupExpressErrorHandler(app);

app.listen(3001, () => console.log('v1.0.0 running on :3001'));
```

### Step 4 — Write app-v2.js (the "better" release)

```js
// app-v2.js  — release: "my-app@2.0.0"
const Sentry = require('@sentry/node');
const express = require('express');

Sentry.init({
  dsn: 'YOUR_DSN_HERE',          // same DSN, same project
  release: 'my-app@2.0.0',
  environment: 'production',
});

const app = express();

app.get('/ok', (req, res) => {
  res.send('all good');
});

// Fixed: the risky route no longer crashes.
app.get('/risky', (req, res) => {
  res.send('fixed in v2.0.0');
});

Sentry.setupExpressErrorHandler(app);

app.listen(3002, () => console.log('v2.0.0 running on :3002'));
```

### Step 5 — Drive sessions through v1.0.0

Run `node app-v1.js` in one terminal. In another terminal, hammer both routes many times so Sentry gets enough session volume to compute a meaningful crash-free rate:

```bash
# Send 40 requests to /ok (these will exit cleanly)
for i in $(seq 1 40); do curl -s http://localhost:3001/ok > /dev/null; done

# Send 20 requests to /risky (roughly half will crash)
for i in $(seq 1 20); do curl -s http://localhost:3001/risky > /dev/null; done
```

Wait about 60 seconds for sessions to flush (the SDK batches session aggregates). Then stop the server.

### Step 6 — Drive sessions through v2.0.0

Run `node app-v2.js`. Send a similar volume of requests:

```bash
for i in $(seq 1 60); do curl -s http://localhost:3002/ok > /dev/null; done
for i in $(seq 1 20); do curl -s http://localhost:3002/risky > /dev/null; done
```

All 80 requests should succeed (no crashes). Wait for flush, then stop.

### Step 7 — Read the Release Health view in Sentry

1. Navigate to **Releases** in the left sidebar.
2. Filter by your project and set environment to `production`.
3. You should see both `my-app@1.0.0` and `my-app@2.0.0` listed.
4. Compare their **Crash-free Sessions** column.
   - v1.0.0 should show something around 85–90% (the /risky endpoint crashed roughly half of those 20 sessions).
   - v2.0.0 should show 100% (no crashes at all).
5. Click into v2.0.0 and look at the **Compare to previous release** panel. It will show v2.0.0 as healthier than v1.0.0.

### Step 8 — (Optional) Add user identity to see crash-free users

Modify the init to also set a user on each request if you want to exercise the crash-free *users* metric:

```js
app.use((req, res, next) => {
  Sentry.setUser({ id: req.headers['x-user-id'] || 'anonymous' });
  next();
});
```

Pass a distinct `x-user-id` header per simulated user to see multiple distinct users tracked.

---

## Produce the artifact

At the end of this exercise you should be able to fill in this statement from the Sentry UI:

> "Between `my-app@1.0.0` and `my-app@2.0.0` in the `production` environment, the crash-free sessions rate improved from **____%** to **____%**, based on **____** total sessions across both releases. The newer release is [healthier / less healthy] than the previous one."

That sentence — a concrete claim backed by Sentry's session data — is the artifact this lesson produces. It is the same format a team lead or SRE would use in a deploy review.

Here is the skeleton of a release health evaluation memo:

```
Release health comparison
=========================
Project:         <your project>
Environment:     production
Time window:     last 24 hours

Previous release: my-app@1.0.0
  Sessions:              ____
  Crash-free sessions:   ____%
  Crash-free users:      ____%
  New issues:            ____

Current release:  my-app@2.0.0
  Sessions:              ____
  Crash-free sessions:   ____%
  Crash-free users:      ____%
  New issues:            ____

Verdict: [PROMOTE / HOLD / ROLLBACK]
Rationale: ______________________________
```

Fill this in from the Releases UI. Use it as your sign-off checklist before promoting a canary to 100%.

---

## Pitfalls

### Pitfall 1: Forgetting to set `release` — sessions flow in but are unversioned

**Symptom:** You see session data in Sentry but the Releases page is empty or shows an unnamed/unknown release.

**Fix:** `release` must be set in `Sentry.init`. It must be the same string on every instance of the same deploy. A common pattern is to inject it from your CI pipeline:

```js
Sentry.init({
  release: process.env.SENTRY_RELEASE || 'local',
  // ...
});
```

If `process.env.SENTRY_RELEASE` is undefined in production, all your sessions land on `'local'` and your release history is meaningless. Verify the value is non-empty at startup.

### Pitfall 2: Mixing environments — staging sessions polluting production health

**Symptom:** Your production crash-free rate looks terrible even though real users aren't complaining. Investigation reveals that a dev or staging deploy is running against the same DSN with `environment: 'production'` (or no environment set, which defaults to an empty string treated as its own environment).

**Fix:** Always set `environment` explicitly. Use `'production'`, `'staging'`, `'preview'`, etc. Filter the Release Health view by environment before making any judgment. Consider using a separate Sentry project for staging entirely if you want hard isolation.

### Pitfall 3: Low session volume making rates meaningless

**Symptom:** Release v2.0.0 shows "100% crash-free" but only has 3 sessions. That's not a health verdict — it's noise.

**Fix:** Do not gate on crash-free rates with very low session counts. Wait until the new release has at least a few hundred sessions before treating the number as a signal. Sentry's UI itself shows session counts alongside rates — always read them together. If you're running a phased rollout (10% of traffic), you may need to wait longer for statistical confidence before comparing.

### Pitfall 4: Crashed vs. errored confusion — "errored" sessions don't tank crash-free rate

**Symptom:** Your crash-free sessions rate looks healthy but users are complaining. You investigate and find many "errored" sessions.

**Fix:** Understand the distinction. An errored session had a caught/handled Sentry.captureException call but the session kept running (no hard crash). These show up in the "errored" row in the Releases UI, but they do not reduce crash-free sessions. If errored session rates are high, look at the Issues view — those handled errors may still represent real user pain even though the app didn't crash.

### Pitfall 5: Comparing releases at different adoption levels

**Symptom:** v1.0.0 has been running for 2 weeks and has 500,000 sessions. v2.0.0 was just deployed 2 hours ago and has 800 sessions. v2.0.0 "looks better" but it's too early to tell.

**Fix:** Compare releases at similar adoption percentages or similar elapsed time post-deploy, not just raw numbers. The Release Detail view shows crash-free rate over time since deploy, which makes this comparison more honest. Some teams wait for the first 5% adoption milestone before making a promote/rollback call.

### Pitfall 6: Server-side apps not tracking sessions because httpIntegration isn't set up

**Symptom:** The JavaScript SDK is initialized but no sessions appear in the Releases view.

**Fix:** For Node.js, the `httpIntegration` is what generates sessions from requests. Ensure you are using `Sentry.setupExpressErrorHandler(app)` (or the equivalent for your framework) and that the integration is included in your SDK setup. Without it, errors may still be captured but sessions will not be reported. Check the Sentry SDK changelog for your version — session tracking was added at specific minor versions and the integration requirements differ between `@sentry/node` v7 and v8.

### Pitfall 7: Expecting retroactive session data after adding `release` late

**Symptom:** You add `release` to an existing app. Old errors show up under "unknown release" and the crash-free rate history only starts from today.

**Fix:** Session data is not retroactive. Sentry records the release value at the time a session is started. You cannot backfill release tags on historical sessions. This is the same retroactivity limit covered in L03 for fingerprinting — Sentry works with the data it received, not with what you wish it had received.

---

## Terms used

**Session**
A single interaction between a user and your application, tracked from start to terminal status. In browser apps, roughly one page visit. In server apps, one HTTP request. In mobile, one foreground period. Always linked to a release and environment.

**Session status**
The terminal outcome of a session: `exited` (clean), `crashed` (unhandled fatal error), `errored` (had errors but did not crash), or `abnormal` (fate unknown — killed by OS, battery died, etc.).

**Crash-free sessions rate**
The percentage of sessions whose status was NOT `crashed`, out of all sessions in the specified time window and release. The primary health KPI in the Release Health view.

**Crash-free users rate**
The percentage of distinct users who did not experience a crash, out of all distinct users who had any session in the time window. Requires user identity to be set via `Sentry.setUser`.

**Release adoption**
The percentage of total session traffic (or distinct users) that is running a specific release in the last 24 hours. Indicates how widely a release has spread through your user base.

**autoSessionTracking**
The SDK-level configuration flag (named slightly differently per platform) that enables automatic session start/end tracking. On by default in most SDKs. In Node.js the equivalent is `trackIncomingRequestsAsSessions` on `httpIntegration`.

**BrowserSession integration**
The Sentry JavaScript browser integration (enabled by default) that creates and manages browser-side sessions keyed to page visits. Remove it from the `integrations` array to disable browser session tracking.

**Crash rate monitor**
A Sentry monitor (under Monitors & Alerts) that pages you when crash-free sessions or crash-free users for a release drops below a threshold you define. The alert mechanism that makes release health actionable without manual dashboard-watching.

**Environment**
A tag (`environment` in Sentry.init) that segments all Sentry data — errors, sessions, releases — by deployment context. Production and staging data live in separate buckets when environments are configured correctly.

**Release Detail view**
The Sentry UI page for a single release, showing crash-free rate over time, a comparison to the previous release, new issues, regressed issues, and per-environment breakdown.

**Session aggregate**
The batched payload the SDK sends to Sentry's ingest endpoint, containing counts of sessions in each terminal status for a given (release, environment, time bucket) combination. Individual sessions are usually not sent raw; aggregates are more efficient and privacy-preserving.

---

## Going deeper

### Crash rate monitors and automated alerting
The logical next step for release health is automation: don't wait for a human to look at the dashboard, get paged when the crash-free rate drops. Sentry's crash rate monitors let you define a threshold (e.g., "alert if crash-free sessions drops below 99%") scoped to a specific release and environment. This is covered in full in L08 (Alerting That Pages Only on Real Signal), where you'll build an on-call setup that correlates with real user pain rather than raw error volume.

### Performance tracing as the other half of "is this release healthy?"
Crash-free rate tells you whether users are experiencing crashes. It says nothing about whether the app is slow. A release that went from 500ms average response time to 2000ms may be crash-free but is still a regression your users feel. The next rung — L06, Performance Tracing: Transactions, Spans, and Distributed Traces — shows you how to instrument transactions and read waterfall views so that "the app feels slow" becomes "this one database span is 800ms on the new release."

Release health and performance tracing together give you a complete deploy verdict: crash-free rate is the safety check, transaction duration is the quality check. Most mature teams gate deploys on both.

---

*Sources consulted for factual accuracy: [Sentry Release Health docs](https://docs.sentry.io/product/releases/health/), [Sessions — Sentry Developer Documentation](https://develop.sentry.dev/sdk/telemetry/sessions/), [Releases & Health for JavaScript](https://docs.sentry.io/platforms/javascript/configuration/releases/), [Release Details](https://docs.sentry.io/product/releases/release-details/). Verify current SDK defaults and exact option names against the docs for your SDK version, as they evolve across major SDK releases.*
