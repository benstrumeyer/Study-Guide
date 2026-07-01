---
title: "Sentry — Error & Performance Monitoring: Dictionary"
tags: [sentry, monitoring, observability, glossary]
created: 2026-06-13
---

# Sentry — Error & Performance Monitoring: Dictionary

Exhaustive, alphabetically sorted glossary of Sentry terms of art. Every entry is grounded in official Sentry documentation. Where precise limits or pricing figures change frequently, the entry says "check current docs" rather than risk staleness.

---

## A

**Advanced data scrubbing**
A rule-based PII-removal system configurable in the Sentry project settings (or in a Relay static-mode config file) that applies regex and selector patterns to strip sensitive fields before events are stored. It extends the basic "safe fields" list with arbitrary selectors such as `$http.headers.Authorization` or `**.password`. Relay applies these rules in-process before forwarding events to Sentry's ingest, keeping PII from ever leaving your infrastructure when used in static mode.

**AI-assisted grouping (Seer)**
An optional Sentry feature (branded "Seer") that uses a machine-learning model to compare a new incoming event against existing issues and suggests or auto-applies a merge when the events are semantically similar even if their stack traces differ. It only acts on new events and never splits issues that were already grouped by fingerprint. Enable it per-project in Settings → Issue Grouping.

**Alert**
A configured rule that fires a notification when a condition is met. Sentry has two primary alert types: Issue Alerts (trigger on event conditions) and Metric Alerts (trigger on aggregate measurements). Alerts can notify via email, Slack, PagerDuty, webhooks, and other integrations.

**Alert rule**
The saved configuration object for an alert, specifying the condition (e.g., "error count > 100 in 5 minutes"), the environment, the notification channels, and the resolution threshold. Alert rules live under Alerts → Alert Rules in the Sentry UI.

**Attachment**
Binary or text data (e.g., log files, screenshots, minidumps) uploaded alongside an event. Attachments are stored with the event and visible on the Issue Details page. Minidump files for native crash reports are a common attachment type.

---

## B

**baggage header**
An HTTP request header (`baggage`) used alongside `sentry-trace` to propagate Sentry's Dynamic Sampling Context (DSC) across service boundaries. It carries key-value pairs such as `sentry-trace_id`, `sentry-sample_rate`, `sentry-release`, and `sentry-environment`, letting downstream services make consistent sampling decisions. Sentry SDKs inject and extract this header automatically when distributed tracing is enabled.

**beforeSend**
An SDK callback option passed to `Sentry.init` that is invoked just before an error event is sent to Sentry. Returning `null` drops the event; returning the (optionally modified) event sends it. Use it to scrub PII, filter noise, or enrich events client-side. Example: `beforeSend: (event) => event.user?.email ? { ...event, user: { id: event.user.id } } : event`.

**beforeSendTransaction**
The equivalent of `beforeSend` for performance transaction events. It receives the transaction envelope before transmission and can be used to drop or modify transactions, for example to filter out health-check routes. Return `null` to discard the transaction.

**Breadcrumb**
A structured log entry recorded in the SDK's in-memory buffer that describes an action or event leading up to an error. Breadcrumbs are not sent individually; they are bundled into the next event the SDK transmits. Common automatic breadcrumbs include HTTP requests, console logs, UI clicks, and navigation events. The buffer is capped (check current docs for the per-SDK limit, typically 100 entries).

**Bundler plugin**
An official Sentry package (e.g., `@sentry/webpack-plugin`, `@sentry/vite-plugin`, `@sentry/rollup-plugin`, `@sentry/esbuild-plugin`) that automates source-map upload, Debug ID injection, and release creation as part of a build step. Using a bundler plugin is the recommended approach over manual `sentry-cli` invocations for most JavaScript projects.

---

## C

**captureException**
An SDK method (`Sentry.captureException(error)`) that manually sends an exception event to Sentry. It captures the error object, attaches the current scope's context (user, tags, breadcrumbs), and generates a stack trace. Use it inside `catch` blocks or error boundaries when you want explicit control over what gets reported.

**captureMessage**
An SDK method (`Sentry.captureMessage(message, level?)`) that sends a plain-text event to Sentry without an attached exception. Useful for reporting non-exception anomalies (e.g., a business-logic invariant violation). The second argument sets the severity level (`'fatal'`, `'error'`, `'warning'`, `'info'`, `'debug'`).

**Crash**
An unhandled error or exception that terminates a session or causes an application to stop functioning. Sentry distinguishes crashes from handled errors; crashes drive the crash-free rate metrics in Release Health.

**Crash-free sessions**
The percentage of sessions in a given time range and release that did not end in a crash. Calculated as `(sessions without crash / total sessions) × 100`. A key Release Health metric; a declining crash-free session rate signals a regression.

**Crash-free users**
The percentage of distinct users (identified by Sentry's user identity) in a given time range and release who did not experience a crash. Complements crash-free sessions by weighting the metric by affected people rather than session count.

**Custom instrumentation**
Manually added SDK calls to create transactions and spans beyond what auto-instrumentation provides. For example, wrapping a database call in `Sentry.startSpan({ name: 'db.query' }, () => db.query(...))` lets you see its duration in the Waterfall view. Required for code paths not covered by Sentry's automatic integrations.

---

## D

**Data scrubbing**
The process of removing or masking sensitive information from events before they are stored in Sentry. Occurs at three layers: SDK-side (via `beforeSend`/`beforeSendTransaction`), Relay-side (Advanced Data Scrubbing rules applied in-process), and server-side (Sentry's built-in scrubbers for common PII patterns like credit card numbers and social security numbers).

**Debug ID**
A unique identifier injected by the Sentry bundler plugin (or `sentry-cli inject`) into each JavaScript bundle at build time, and also embedded in the corresponding uploaded source map. Sentry uses the Debug ID to reliably match a deployed bundle to its source map even when filenames change across releases. It supersedes the older URL-based source-map matching strategy and is now the default approach.

**DSN (Data Source Name)**
A URL-like string that tells the Sentry SDK where to send events. It encodes the protocol, public key, Sentry host, and project ID. Example: `https://<public-key>@o<org-id>.ingest.sentry.io/<project-id>`. If the DSN is absent or invalid, the SDK silently drops all events. Treat it as semi-public (it only allows event ingestion, not data reads), but avoid committing it in public repos if you want to limit ingestion abuse.

**Distributed trace**
A single logical request's journey recorded across multiple services, each contributing one or more spans linked by a shared trace ID. Sentry stitches spans from different services (and different SDKs) into a unified Waterfall view, making cross-service latency and error propagation visible. Requires trace propagation headers (`sentry-trace` and `baggage`) to be forwarded between services.

**Dynamic sampling**
A server-side mechanism in Sentry (and configurable in Relay) that adjusts effective sampling rates for transactions based on real-time quota usage, release, environment, and other attributes, ensuring representative coverage without exceeding plan limits. The Dynamic Sampling Context (DSC) carried in the `baggage` header gives downstream services the data needed to make consistent keep/drop decisions.

---

## E

**Enriching events**
The practice of attaching additional metadata to events — user identity, custom tags, extra context, breadcrumbs — so that issues are easier to diagnose. Done via the Scope API (`setUser`, `setTag`, `setContext`) before an event is captured.

**Environment**
A string value (e.g., `production`, `staging`, `development`) attached to every event via `Sentry.init({ environment: '...' })`. Environments partition data in the Sentry UI, letting you filter issues, alerts, and performance data by deployment tier. An issue in `staging` can be tracked separately from the same error in `production`.

**Event**
The atomic unit of data sent to Sentry. An event represents a single occurrence — an error, a message, or a transaction — and contains a timestamp, platform info, SDK metadata, the current scope's context, breadcrumbs, and the primary payload (exception or message). Each event gets a unique event ID (UUID).

**Event ID**
A UUID assigned to each event at capture time. It appears in the Sentry UI and can be shown to end-users (e.g., `Sentry.lastEventId()`) as a reference number for support tickets.

---

## F

**Fingerprint**
An array of strings that uniquely identifies how an event should be grouped. Sentry computes a fingerprint for every event; events with identical fingerprints are merged into the same Issue. You can override the default fingerprint client-side (`scope.fingerprint = ['my-group']`), via server-side fingerprinting rules in the UI, or via `{{ default }}` composition. Example: `['DatabaseError', '{{ default }}']` groups all database errors together while still distinguishing sub-types by their default stack-trace component.

**`{{ default }}`**
A template variable used in fingerprint rules that expands to the fingerprint Sentry's built-in grouping algorithm would have produced. Combining it with custom values lets you refine grouping without discarding stack-trace information entirely. Example rule: matchers on `error.type` = `TimeoutError` → fingerprint `['timeout', '{{ default }}']`.

---

## G

**Global scope**
The top-level Sentry scope that persists for the lifetime of the SDK. Data set on the global scope (e.g., `Sentry.setUser(...)` called at app startup) is attached to every subsequent event. Contrast with isolation scope and span scope, which are narrower and short-lived.

**Grouping algorithm**
The versioned server-side logic Sentry uses to compute a default fingerprint from an event's stack trace, exception type, and message. Sentry periodically releases new algorithm versions (e.g., `newstyle:2023-01-11`); projects can be migrated to newer versions in Settings → Issue Grouping. Changing the algorithm version may re-group existing issues.

---

## H

**Head-based sampling**
A sampling strategy where the keep/drop decision for a trace is made at its origin (the "head" service) before any downstream spans are created. The decision propagates via the `sentry-trace` header's `sampled` flag. All services in the trace inherit this decision, ensuring a trace is either fully sampled or fully dropped across services.

---

## I

**Inbound filter**
A server-side rule (configured per-project in Sentry Settings → Inbound Filters) that drops matching events before they consume quota. Built-in filters include "browser extensions," "localhost," "known legacy browsers," and specific error messages. Custom filters can match on error message substrings. Filtered events count against a separate filtered-events quota, not the main error quota (check current docs for specifics).

**Issue**
A deduplicated group of Events that share the same fingerprint. An Issue has a single title, status (unresolved/resolved/ignored/archived), assignee, first-seen/last-seen timestamps, and an event count. When a new event arrives with a matching fingerprint, it increments the existing Issue rather than creating a new one. Resolving an Issue and then seeing the same fingerprint again triggers a regression notification.

**Issue alert**
An alert type that fires based on conditions evaluated per event or per issue, such as "a new issue is created," "the event count exceeds N in M minutes," or "an issue is seen for the first time in an environment." Issue alerts operate on raw event streams rather than aggregated metrics.

**Isolation scope**
A scope that is cloned from the current scope at the start of a request or async context, isolating mutations within that request from other concurrent requests. In server environments (Node.js, Python), the SDK uses isolation scopes to prevent user A's context from leaking into user B's event. `Sentry.withIsolationScope(callback)` creates one explicitly.

---

## M

**Metric alert**
An alert type that fires when an aggregated metric (e.g., error rate, p95 latency, Apdex) crosses a threshold over a rolling time window. Metric alerts have two thresholds: a **warning** threshold that triggers a lower-severity notification and a **critical** threshold that triggers the high-severity action. Both thresholds are optional; you can configure one or both.

**Minidump**
A compact crash report format (used on Windows via WER, and by Breakpad/Crashpad on cross-platform native apps) that Sentry's native SDKs upload as an attachment. Sentry processes the minidump server-side to produce a symbolicated stack trace.

---

## O

**Organization**
The top-level container in Sentry that holds multiple projects, members, teams, and billing settings. Organization-level settings (SSO, relay keys, global rate limits) apply across all projects within it.

---

## P

**p95 latency**
The 95th percentile of transaction durations — the duration below which 95% of requests complete. A standard performance SLI. In Sentry's Performance views, p50, p75, p95, and p99 are all surfaced. p95 is commonly used because it captures tail latency without being as noisy as p99.

**Parent sampling decision**
When a service receives an inbound request that already carries a `sentry-trace` header with a `sampled` bit, that bit is the parent sampling decision. In head-based sampling, the child service inherits this decision (the SDK's `tracesSampler` receives it as `parentSampled` in `samplingContext`). This ensures the entire distributed trace is kept or dropped consistently.

**Performance monitoring**
Sentry's capability to track the speed and health of transactions and spans. It provides Waterfall views, aggregate latency distributions, Apdex scores, and throughput charts. Performance monitoring is distinct from error monitoring and requires setting `tracesSampleRate > 0` (or a `tracesSampler`).

**PII (Personally Identifiable Information)**
Data that can identify a specific individual — names, email addresses, IP addresses, user IDs, etc. Sentry's default behavior does **not** attach PII like IP addresses unless `sendDefaultPii: true` is set. PII scrubbing rules (server-side, Relay-side, and SDK-side) strip known PII patterns from events.

**Platform**
The language/framework identifier that tells Sentry how to render an event's stack trace and which integrations to apply (e.g., `javascript`, `python`, `java`, `native`). Set automatically by the SDK; used server-side to choose the correct symbolicator and UI renderer.

**Project**
A Sentry entity that corresponds to a single deployable service or app, identified by a DSN. Projects live inside an Organization, belong to one or more Teams, and have independent settings for alert rules, inbound filters, grouping, and quotas.

---

## Q

**Quota**
The maximum number of billable events (errors, transactions, replays, etc.) your Sentry plan allows per month. Events beyond the quota are either dropped or stored depending on plan configuration. Spike Protection and rate limits help prevent a single incident from exhausting the monthly quota. Check current Sentry pricing docs for plan-specific limits.

---

## R

**Rate limit**
A cap on the number of events Sentry (or Relay) will accept per unit of time. Rate limits can be set at the project, DSN, or organization level. When a rate limit is hit, the SDK receives a 429 response and the server returns a `Retry-After` header; the SDK backs off automatically. Rate limits complement Spike Protection.

**Relay**
A Sentry-maintained open-source service (written in Rust) that acts as a data pipeline between your SDKs and Sentry's ingest infrastructure. Relay handles envelope parsing, PII scrubbing, rate limiting, Dynamic Sampling, and event normalization locally — before forwarding to Sentry. Available in three modes: **managed** (config pulled from Sentry), **static** (config stored locally, no outbound config calls), and **proxy** (pass-through with no processing). Self-hosted Relay is common in enterprise environments with strict data residency requirements.

**Release**
A string (typically a version number, Git SHA, or semantic version tag) that identifies a specific deployment of your code. Set via `Sentry.init({ release: '...' })`. Releases unlock source-map association, Release Health tracking, Suspect Commits, and deployment tracking. Format recommendation: `<project-name>@<version>+<build>` (e.g., `my-app@1.4.2+abc1234`).

**Release adoption**
A Release Health metric showing what fraction of your user base or session base has upgraded to a given release. Sentry plots adoption curves over time so you can see whether a new release is rolling out normally or is stalling.

**Release health**
The set of metrics Sentry tracks per release to assess its stability: crash-free session rate, crash-free user rate, session volume, and adoption percentage. Visible in Releases → Release Details. Requires the SDK to be configured to track sessions (automatic in most SDKs when `release` is set).

---

## S

**samplingContext**
The object passed to a `tracesSampler` function containing information about the transaction being started. In JavaScript SDKs it typically includes `name` (transaction name), `attributes` (span attributes), `parentSampled` (the parent trace's sampling decision), and `parentSampleRate`. Use it to make context-aware sampling decisions (e.g., sample health checks at 1%, checkout flows at 100%).

**Scope**
A container of contextual metadata (user, tags, extra context, fingerprint, breadcrumbs, level) that is automatically attached to every event captured while that scope is active. Scopes form a hierarchy: global → isolation → span. `Sentry.withScope(callback)` creates a temporary child scope for one-off context mutations without polluting the global scope.

**SDK fingerprinting**
Setting a custom fingerprint on an event client-side before it is sent. Done by mutating `event.fingerprint` inside `beforeSend`, or by calling `scope.setFingerprint([...])` before `captureException`. SDK fingerprinting takes precedence over server-side fingerprint rules.

**Self-hosted Relay**
A deployment of the Relay service on infrastructure you control, typically in front of Sentry Cloud. Events flow: SDK → your Relay → Sentry ingest. This keeps raw event data (including PII that hasn't yet been scrubbed) within your network perimeter until after scrubbing is applied.

**`sendDefaultPii`**
An SDK init option (`sendDefaultPii: true`) that instructs the SDK to include data that is considered PII by default — such as the user's IP address, cookies, and request headers. Disabled by default to comply with privacy regulations. When enabled, the server-side scrubber still applies to the stored event.

**sentry-cli**
Sentry's official command-line tool for tasks that don't belong in the SDK: uploading source maps, creating releases, associating commits, injecting Debug IDs, and managing Sentry projects and organizations. Installable via npm (`npm i -D @sentry/cli`) or as a standalone binary. Used directly or invoked internally by bundler plugins.

**`sentry-trace` header**
An HTTP request header (`sentry-trace: <trace-id>-<span-id>-<sampled>`) that propagates trace identity and the head-based sampling decision across service boundaries. The SDK injects it on outgoing HTTP calls and extracts it from incoming requests. Together with the `baggage` header, it enables end-to-end distributed tracing.

**Sentry.init**
The SDK initialization function called once at application startup. It accepts a configuration object with at minimum a `dsn`, plus optional settings for `environment`, `release`, `tracesSampleRate`, `integrations`, `beforeSend`, and many others. Until `Sentry.init` completes, no events are captured.

**Server-side fingerprint rule**
A fingerprinting rule configured in the Sentry UI (Settings → Issue Grouping → Fingerprint Rules) that is evaluated server-side when an event arrives. Rules use a matcher (e.g., `error.type`, `message`, `logger`) and a replacement fingerprint. They take precedence over the default algorithm but are overridden by SDK-set fingerprints.

**Session**
A period of user activity tracked by the Sentry SDK, bounded by app start/resume (session start) and app background/close/crash (session end). Sessions power Release Health metrics. Each session is either "healthy" (ended cleanly), "crashed" (ended with an unhandled error), "errored" (had a handled error but didn't crash), or "abnormal" (ended without a proper close, e.g., OOM kill).

**setContext**
An SDK method (`Sentry.setContext(name, object)`) that attaches an arbitrary key-value object to the current scope under a named context key. Contexts appear in the "Additional Data" section of the Issue Details page. Example: `Sentry.setContext('cart', { itemCount: 3, total: 49.99 })`.

**setTag**
An SDK method (`Sentry.setTag(key, value)`) that attaches a searchable string tag to the current scope. Tags are indexed by Sentry and appear as filterable facets in the issue search and performance views. Keep tag cardinality low (avoid UUIDs or timestamps as tag values) to avoid performance degradation.

**setUser**
An SDK method (`Sentry.setUser({ id, email, username, ... })`) that records who was logged in when the event occurred. The user object is attached to all subsequent events on the current scope. Setting `sendDefaultPii: true` is not required to send a user object; you can explicitly set whatever user fields you consider non-PII.

**SLO (Service Level Objective)**
A target reliability goal expressed as a percentage of successful interactions over a time window (e.g., "99.9% of requests respond under 200 ms over 30 days"). Sentry's Metric Alerts and performance dashboards are often configured to track and alert against SLOs, though Sentry does not have a built-in SLO management feature as of mid-2026 — teams typically model SLOs via custom metric alerts and dashboards.

**Source map**
A JSON file that maps minified/transpiled JavaScript back to the original source. Sentry uses source maps to display readable stack traces instead of minified line:column references. Source maps must be uploaded to Sentry (via `sentry-cli` or a bundler plugin) and linked to the release via Debug IDs or URL patterns.

**Span**
A single timed operation within a transaction, representing a discrete unit of work (e.g., an HTTP call, a database query, a cache lookup). Spans have a name, start timestamp, duration, status, and optional attributes. Spans nest hierarchically; the root span of a transaction is the transaction itself.

**Spike protection**
An automatic safeguard that temporarily limits event ingestion when the event volume for an organization exceeds a threshold significantly above its recent baseline. Spike protection prevents a sudden error storm from consuming the entire monthly quota in minutes. It can be configured or disabled in project settings; events dropped by spike protection are not billed.

**Suspect commits**
A Sentry feature that identifies the Git commit(s) most likely to have introduced an error, based on the files in the error's stack trace and the diff of recent commits to those files. Requires connecting a source code integration (GitHub, GitLab, Bitbucket) and associating commits with releases. Displayed prominently on the Issue Details page to speed up root-cause investigation.

---

## T

**Tag**
A key-value string pair indexed by Sentry and searchable across issues and performance data. Tags are set via `Sentry.setTag(key, value)` or attached in `beforeSend`. Common built-in tags include `environment`, `release`, `browser`, `os`, `url`, and `server_name`. Custom tags let you filter issues by application-specific dimensions (e.g., `plan: enterprise`).

**`tracesSampleRate`**
An SDK init option (a number between `0.0` and `1.0`) that sets the uniform probability that any given transaction will be sampled and sent to Sentry. `0.0` disables performance monitoring; `1.0` samples everything. For production, values like `0.1`–`0.2` are common. Mutually exclusive with `tracesSampler` in practice (if both are set, `tracesSampler` takes precedence and can fall back to `tracesSampleRate` by returning `null`/`undefined`).

**`tracesSampler`**
An SDK init option accepting a function that receives a `samplingContext` object and returns a sample rate (0–1) or `null`/`undefined` to fall back to `tracesSampleRate`. Enables per-transaction sampling logic: health checks at 0%, critical user flows at 100%, everything else at 10%. Takes precedence over `tracesSampleRate` when a non-null value is returned.

**Transaction**
The root span of a distributed trace segment, representing a single unit of work in your application (e.g., one HTTP request, one background job). In older SDK versions, transactions were a distinct concept; in newer SDK versions they are modeled as the root span. Transactions appear in the Performance views and are the unit on which tracing quota is consumed.

**Trace propagation**
The mechanism by which trace context (trace ID, span ID, sampling decision, DSC) is forwarded from one service to the next so that Sentry can stitch spans into a single distributed trace. SDKs propagate context automatically via HTTP headers (`sentry-trace`, `baggage`) for known HTTP clients; `tracePropagationTargets` controls which outgoing URLs get headers injected.

**`tracePropagationTargets`**
An SDK init option (array of strings or regexes) that controls which outgoing HTTP request URLs receive the `sentry-trace` and `baggage` headers. Only URLs matching a target get trace context injected. Prevents unintentional cross-origin header leakage. Default behavior varies by SDK — check current docs.

---

## U

**Unhandled exception**
An error that propagates to the top of the call stack without being caught by a `try/catch` block (or equivalent). Sentry SDKs register global error handlers (e.g., `window.onerror`, `process.on('uncaughtException')`) to automatically capture unhandled exceptions as events. These events typically produce a crash and terminate a session.

---

## W

**Warning vs. critical threshold**
In Metric Alerts, two independently configurable thresholds. The **warning** threshold triggers a lower-severity notification (yellow in the UI) when the metric approaches a danger zone. The **critical** threshold triggers the high-severity action (red in the UI) when the metric clearly violates the SLO. An alert returns to "OK" when the metric drops back below the warning threshold (for "above" alerts) or rises above it (for "below" alerts). You can configure one or both thresholds; at least one is required.

**Waterfall view**
A visual representation of a distributed trace in which each span is drawn as a horizontal bar on a timeline, indented to reflect parent-child relationships. The waterfall shows where time is spent (database, HTTP, rendering, etc.) and makes serial vs. parallel execution visible. Accessed via a transaction's event detail page in Sentry's Performance section.

**withScope**
An SDK method (`Sentry.withScope(callback)`) that creates a temporary child scope, executes the callback synchronously, and then discards the scope. Any tags, context, or fingerprints set inside the callback apply only to events captured within it. The canonical pattern for adding one-off context to a single `captureException` call without polluting the global scope.

---

## Appendix: Quick-reference table

| Term | Where configured | Scope of effect |
|---|---|---|
| DSN | `Sentry.init` | All events from that SDK instance |
| Environment | `Sentry.init` | All events from that SDK instance |
| Release | `Sentry.init` | All events from that SDK instance |
| `beforeSend` | `Sentry.init` | All error events |
| `beforeSendTransaction` | `Sentry.init` | All transaction events |
| `tracesSampleRate` | `Sentry.init` | All transactions |
| `tracesSampler` | `Sentry.init` | Per-transaction |
| `setUser` | Scope API | Current scope onwards |
| `setTag` | Scope API | Current scope onwards |
| `setContext` | Scope API | Current scope onwards |
| `withScope` | Scope API | Inside callback only |
| Fingerprint (SDK) | `scope.fingerprint` / `beforeSend` | Single event |
| Fingerprint rule | Sentry UI (server-side) | Matching events project-wide |
| Inbound filter | Sentry UI (server-side) | Matching events project-wide |
| Data scrubbing | Sentry UI / Relay config | All events project-wide / before ingest |
| Rate limit | Sentry UI / Relay config | Events above threshold |
| Spike protection | Sentry UI | Sudden volume spikes |
