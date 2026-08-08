---
title: "Sentry — Error & Performance Monitoring: CONCEPTS Ladder"
tags: [sentry, observability, error-monitoring, performance, study-guide]
---

# Sentry — Error & Performance Monitoring: CONCEPTS Ladder

Sentry is an application monitoring platform that captures errors, performance data, and session health from your running code and surfaces them as actionable issues. It is not a log aggregator, a metrics time-series database, or an APM you drop in at the infrastructure layer — it is SDK-first and developer-facing. This ladder climbs from wiring up your first captured exception all the way to designing a coherent observability strategy across an entire fleet of services.

---

## 1. [Beginner] Your First Captured Event and the Sentry Mental Model

**Cluster:** What Sentry is and is not; the ingestion path from your code to the Issues dashboard; the DSN as the project's address; events vs. issues; installing the SDK and calling `Sentry.init`; the difference between an automatically-captured unhandled exception and a manual `Sentry.captureException` / `Sentry.captureMessage`.

Every SDK call eventually produces an **event** — a JSON envelope containing the error, stack trace, platform info, and whatever metadata you attach. Sentry's server deduplicates events into **issues** using a grouping algorithm; one issue represents many occurrences of logically the same problem. The **DSN** (Data Source Name) is the URL-shaped credential that tells the SDK which Sentry project to route events to; losing it or using the wrong one is the first thing to check when events go missing. Unhandled exceptions are captured automatically by the SDK's global error hook; caught exceptions you want to track must be forwarded explicitly with `captureException`, and arbitrary messages with `captureMessage`.

**Handle:** Install the SDK in a small app, wire up the DSN via `Sentry.init`, deliberately throw an uncaught error, and watch it land as an Issue. Then manually capture a caught exception so you can articulate, in one sentence, the difference between an event and an issue.

The DSN itself is just a URL-shaped credential — nothing more mysterious than this:

```
https://a1b2c3d4e5f6@o447321.ingest.sentry.io/4506123456789
```

---

## 2. [Novice] Breadcrumbs, Context, and the Scope That Travels With an Error

**Cluster:** Breadcrumbs as the trail of events leading up to a crash; the scope as the bag of metadata attached to outgoing events; `setUser`, `setTag`, `setContext`, `setExtra`; tags (indexed, searchable, filterable) vs. context (rich but not indexed); `configureScope` and `withScope` for global vs. local enrichment; `environment` and `release` as first-class scope fields.

The **scope** is an implicit container that travels alongside every event the SDK emits; anything you write to it — user identity, custom tags, context objects — appears on every subsequent event until you clear or fork the scope. **Breadcrumbs** are the chronological trail of actions and state changes Sentry records leading up to a crash; the SDK auto-captures many (navigation events, XHR calls, console calls depending on SDK config), and you can add manual ones at important steps. **Tags** are the power tool: they are indexed and filterable in the Issues UI, so choose them for fields you will actually search on (e.g., `plan`, `region`, `feature_flag`). Use `withScope` when you want enrichment that applies to a single capture call only, so it does not bleed into other events on the global scope.

**Handle:** Take a reproduced error and enrich it so the issue page answers "who, where, and what just happened" without opening the codebase: attach a user with `setUser`, add two searchable tags, drop a context object, and add a manual breadcrumb at a key step.

---

## 3. [Novice] Grouping and Fingerprinting: One Issue or a Thousand

**Cluster:** The default grouping algorithm (stack trace → exception type → message); new projects ship the latest algorithm version (currently `newstyle:2026-01-20` — verify in project settings, older projects may still use `newstyle:2023-01-11`); why nearly-identical errors split or unrelated ones merge; SDK-side `fingerprint` field including `{{ default }}` variables; server-side fingerprint rules applied after ingest with no redeploy required; first-matching-rule-wins ordering; rules apply to new events only, not retroactively; AI-assisted grouping as an additional layer.

Sentry groups events by computing a **fingerprint** — a hash derived from the stack trace frames, exception type, and message. When two events share a fingerprint, they land in the same issue; diverge on any significant frame and they split. You can override this in two places: in the SDK by setting an event's `fingerprint` array (mix literal strings and `{{ default }}` to extend rather than replace the default), or in the Sentry UI under **Project Settings → Issue Grouping → Fingerprint Rules** using glob-based matchers against error type, message, or URL — no redeploy needed. A critical nuance: rules only affect **new incoming events**; existing issues do not retroactively regroup, which is why a rule that looks correct still leaves the old giant issue untouched until you manually merge or unmerge.

**Handle:** Find a noisy issue that should be many (or many that should be one), fix it two ways — an SDK-side fingerprint for one case and a server-side fingerprint rule for another — then explain in a comment why the pre-existing issue did not retroactively regroup.

A fingerprint is just a list of strings; the special token refines rather than replaces the default:

```js
event.fingerprint = ["{{ default }}", "payments-service"];
```

---

## 4. [Intermediate] Releases, Source Maps, and Debug IDs

**Cluster:** Releases as version identifiers that tie events to a build; why minified/transpiled production stack traces are unreadable without source maps; **Debug IDs** as the modern, deterministic link between a built file and its source map (preferred over fragile release-name matching); uploading via `sentry-cli` or bundler plugins (Webpack, Vite, Rollup, esbuild); injecting and uploading in CI/CD; associating commits for suspect-commit attribution.

When you ship minified JavaScript (or any transpiled language), stack traces in Sentry point to mangled one-liner output — useless for debugging. **Source maps** translate those positions back to original source lines, but only if Sentry can match the right map to the right build artifact. The modern approach is **Debug IDs**: Sentry's bundler plugins (or `sentry-cli`) inject a unique `//# debugId=<UUID>` comment into each output file and embed the same UUID into the corresponding source map; Sentry's ingest layer uses that UUID to make a deterministic match with zero reliance on release names or URL paths. You must inject and upload before deploying — events from files without injected Debug IDs will have unresolvable stack traces. Associating **commits** with a release unlocks suspect-commit attribution (Sentry highlights the commits most likely responsible for a regression).

**Handle:** Take a minified production build with an unreadable stack trace, add the bundler plugin or `sentry-cli` source map upload step with Debug IDs in your CI, deploy, and produce an error whose stack trace resolves to your original source lines.

---

## 5. [Intermediate] Release Health: Crash-Free Sessions and Adoption

**Cluster:** Sessions vs. errors; crash-free sessions and crash-free users as health KPIs; what a session is and how the SDK reports it; release adoption and comparing a new release against the previous one; using `environment` to separate prod from staging; tying release health into deploy decisions and rollback signals.

A **session** is a single interaction between a user and the application — it begins when the app starts (or a user signs in, depending on SDK config) and ends when it terminates, times out, or crashes. Sessions are reported separately from error events, giving Sentry a denominator: **crash-free session rate** = sessions that ended without a crash ÷ total sessions. Most SDKs track sessions automatically once you configure a `release`. The **Release Health** view lets you compare crash-free rates across release versions side-by-side; a new deploy that drops your crash-free rate below your threshold is a data-driven rollback signal. Use the `environment` tag consistently (`production`, `staging`) so health metrics from internal testing do not contaminate your production baseline.

**Handle:** Tag two deploys with distinct release strings, drive sessions through both, and read the Release Health view to state — with the crash-free-sessions percentage — whether the newer release is healthier than its predecessor.

---

## 6. [Advanced] Performance Tracing: Transactions, Spans, and Distributed Traces

**Cluster:** Tracing vs. error monitoring; transactions as the root unit and spans as nested timed operations; the trace as a tree spanning services; enabling tracing in the SDK; automatic instrumentation (HTTP, DB, framework middleware) vs. custom spans; trace propagation headers (`sentry-trace` / `baggage`) that stitch a frontend request to its backend work; reading a waterfall to find where the latency actually is.

Tracing records **where time goes**, not just **what broke**. A **transaction** is the root span representing one meaningful unit of work (a page load, an API request, a background job); child **spans** represent nested operations within it (a SQL query, a cache lookup, a downstream HTTP call). When a frontend browser starts a transaction and makes a fetch to your API, the SDK injects two HTTP headers — `sentry-trace` (carrying the trace ID, parent span ID, and sampling flag) and `baggage` (carrying the Dynamic Sampling Context) — so the backend SDK can continue the same trace rather than starting a new one. The resulting **waterfall** in Sentry's Trace Explorer shows all spans from all services in chronological order; a wide bar that starts late is where you go first. Custom spans let you wrap any operation you care about that isn't auto-instrumented.

**Handle:** Enable tracing on a frontend + backend pair, propagate the trace across the network boundary, add one custom span around a slow operation, and read the resulting waterfall to name the single span responsible for most of a request's latency.

---

## 7. [Advanced] Sampling Strategy: `tracesSampleRate` vs. `tracesSampler`

**Cluster:** Why 100% trace sampling is unaffordable at volume; `tracesSampleRate` as a uniform 0–1 rate; `tracesSampler` as a function returning a per-transaction rate from `samplingContext` (transaction name, request attributes, parent decision); the two being mutually exclusive — `tracesSampler` takes precedence; inheriting the parent sampling decision to keep distributed traces whole; Relay-side dynamic sampling that retains interesting traces; deciding what to over- and under-sample.

At any meaningful scale you cannot afford to record every trace: the quota cost and storage would be prohibitive. `tracesSampleRate` is the blunt instrument — a single float applied uniformly to all transactions. `tracesSampler` is the scalpel: a function you provide that receives a `samplingContext` object (containing the transaction name, parent sampling decision, and request attributes) and returns a rate between 0 and 1. The two options are **mutually exclusive**; if both are set, `tracesSampler` wins. The critical correctness rule is **parent decision inheritance**: if an upstream service already decided to sample (or drop) a trace, your `tracesSampler` must honor that decision and return the same value — otherwise distributed traces arrive at Sentry with missing spans. Common strategy: near-zero for high-volume noise routes (health checks, static asset requests), high rates for business-critical paths (checkout, auth), and 100% for anything that previously errored.

**Handle:** Replace a flat `tracesSampleRate` with a `tracesSampler` that down-samples a noisy health-check route to near-zero while keeping checkout-path transactions at a high rate, and verify the parent decision is honored so cross-service traces stay intact.

The object your `tracesSampler` function receives looks roughly like this:

```json
{ "name": "GET /api/checkout", "parentSampled": undefined, "attributes": { "user.authenticated": true } }
```

---

## 8. [Expert] Alerting That Pages Only on Real Signal

**Cluster:** Issue alerts (a specific issue matched conditions: new, regressed, frequency threshold) vs. metric alerts (an aggregate metric crossed a threshold over a time window — error rate, p95 latency, failure rate, affected users); warning vs. critical thresholds; filtering alert rules by tag, environment, and release; routing to the right channel or team (Slack, PagerDuty, OpsGenie, email, MS Teams); resolution and regression notifications; designing for low false-positive rate so alerts stay trusted.

**Issue alerts** fire when a specific issue instance crosses a condition — it's new, it has regressed from resolved, or it's occurring more than N times in a window. **Metric alerts** fire when an aggregate signal crosses a threshold over a configured time window: error rate in a project, p95 transaction duration, failure rate, or number of impacted users. Metric alerts support two thresholds — **warning** (early signal) and **critical** (page-worthy) — so you get a gradient rather than a binary. Filtering rules to `environment:production` is non-negotiable; without it, a test run or a staging deploy will wake someone at 3am. Routing is explicit: each alert rule names which notification action fires (Slack channel, PagerDuty service, OpsGenie integration, email); get this wrong and the right on-call engineer never hears about it. Resolution notifications tell the team when the metric drops back below the warning threshold — essential for closing the loop without manual checking.

**Handle:** Build one issue alert (page on a brand-new high-frequency error in prod only) and one metric alert (warn then critical as error rate or p95 crosses thresholds), route each to the appropriate destination, and justify in comments why neither will fire on routine noise.

---

## 9. [Expert] Quotas, Noise Control, and PII Scrubbing

**Cluster:** The ingestion pipeline order and where events get dropped — inbound filters (server-side, pre-quota, free), rate limits as hard per-DSN-key caps, spike protection's automatic dynamic throttle, Relay-side dynamic sampling; quota as the budget you defend; PII responsibility — `beforeSend` / `beforeSendTransaction` to scrub in the SDK before data leaves your network; server-side data scrubbing applied at ingest; advanced data scrubbing with custom regex for partial redaction; self-hosted Relay as a scrubbing proxy; `sendDefaultPii` implications. (Exact quota tiers and pricing drift — check current docs.)

Events travel through a gauntlet before they count against your quota. **Inbound filters** (browser extension errors, localhost errors, known bots) are applied server-side before quota and are free. **Rate limits** are hard caps you set per DSN key — events above the limit are dropped. **Spike protection** is an automatic dynamic throttle that kicks in when event volume spikes anomalously, recalculating thresholds hourly; it exists to prevent a single bad deploy from burning your monthly quota in an hour. Relay adds a **dynamic sampling** layer that can selectively retain "interesting" traces even under volume pressure. On the PII side: `beforeSend` (errors) and `beforeSendTransaction` (performance) are SDK-side hooks that run **before data leaves your network** — the right place to scrub or drop anything sensitive. Server-side data scrubbing and advanced scrubbing rules apply regex patterns at ingest, but data has already left your server by then; for strict compliance, scrub at the SDK or deploy a self-hosted **Relay** as a proxy that scrubs before forwarding. `sendDefaultPii: true` opts in to automatic capture of IP addresses, cookies, and request headers — leave it false unless you have explicit consent and retention policies in place.

**Handle:** Audit a project for noise and leakage: add an inbound filter and a rate limit to kill a known junk source, confirm spike protection is enabled, and add a `beforeSend` scrubber plus a server-side scrubbing rule so a known PII field never persists. State which drops are free (pre-quota) and which consume quota.

---

## 10. [Master] Designing Observability Across a Fleet of Services

**Cluster:** Org / team / project topology and naming conventions at scale; a shared SDK-init / instrumentation library so every service reports `release`, `environment`, and standard tags consistently; end-to-end distributed tracing with coherent sampling budgets; ownership routing and alert governance so the right team gets paged; SLO-style metric alerts tied to user-facing reliability; data-residency and PII policy enforced fleet-wide (server-side scrubbing + Relay); cost governance across projects; turning aggregate signal into prioritized engineering action.

At fleet scale, the biggest failure mode is not a missing integration — it's **inconsistency**: one service tags `env: prod`, another uses `environment: production`, a third omits it entirely, and your cross-project queries return garbage. The solution is a **shared instrumentation wrapper** (an internal library or SDK init module) that every service imports; it enforces the standard `release`, `environment`, and taxonomy tags, sets a sane `tracesSampler` baseline, and wires up `beforeSend` with your org's PII rules. Project/team topology in Sentry should mirror your ownership model — one Sentry project per deployable service, teams mapped to on-call rotations, alert rules owned by those teams. Distributed tracing across the fleet requires a **global sampling budget**: decide the baseline rate at the edge (or in Relay), honor parent decisions downstream, and reserve a higher rate for user-facing critical paths. A mature org runs **SLO-style metric alerts** (error-rate or latency thresholds tied to user-facing reliability targets) that trigger the incident process, not raw volume counts that fire on every deploy. Fleet-wide PII policy is best enforced via a self-hosted Relay cluster that scrubs before forwarding, so compliance is structural rather than a per-service checklist.

**Handle:** Produce an observability architecture doc for a multi-service system covering: project/team layout, a standardized instrumentation wrapper, a global sampling and quota budget, fleet-wide PII policy (SDK scrubbing + Relay), alert-routing and triage runbook — defensible to a skeptical staff engineer reviewing it before a compliance audit.
