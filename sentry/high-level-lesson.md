# Sentry — Error & Performance Monitoring: The Complete Mental Model

Sentry is a hosted application-monitoring platform, SDK-first and developer-facing. It is not a log aggregator, not a metrics time-series database, and not an infrastructure-layer APM you bolt on from outside — you install an SDK inside your running code, and that SDK watches your application from within. It does two related but distinct jobs: **error monitoring** (capturing, grouping, and triaging exceptions) and **performance monitoring** (tracing where time goes through a distributed system). The first eight levels of this lesson are mostly about errors; performance enters at level 6 and the two threads converge by level 10 into a single coherent observability strategy for an entire fleet of services.

By the end of this lesson you will be able to: get your first error into Sentry and understand the pipeline that got it there; enrich every error with the story of what led up to it; control exactly how errors are grouped into issues; make production stack traces readable; use session data to judge whether a release is healthy; trace latency across a whole distributed request; sample traces intelligently instead of either drowning in data or flying blind; build alerts that page only on real signal; defend your quota and your users' privacy; and design the whole thing as an organizational system rather than fifty independent `Sentry.init()` calls.

**How to use this lesson:** it is arranged as ten levels, each building on the concepts before it — read in order the first time. Each level names its cluster of concepts, teaches them together as connected material, and ends with a "Prove it" hands-on artifact you could actually go build. Ask me to go deeper on any concept, quiz you, or role-play a "what would you check first" debugging scenario at any level.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain the ingestion pipeline; install an SDK; capture events automatically and manually |
| 2 | Novice | Enrich events with scope, tags, context, and breadcrumbs so an issue explains itself |
| 3 | Novice | Control grouping with fingerprints so noise collapses into signal |
| 4 | Intermediate | Make production stack traces readable via releases, source maps, and Debug IDs |
| 5 | Intermediate | Use session data (crash-free rate, adoption) as a deploy gate |
| 6 | Advanced | Trace latency across services with transactions, spans, and distributed traces |
| 7 | Advanced | Design a sampling strategy that spends trace budget where it matters |
| 8 | Expert | Build alerts (issue + metric) that page only on real signal |
| 9 | Expert | Defend quota and scrub PII across the ingestion pipeline |
| 10 | Master | Design observability governance across a fleet of services |

---

## Level 1 — [Beginner] Your First Captured Event and the Sentry Mental Model

**Concepts:** what Sentry is/isn't; the ingestion pipeline from code to Issues dashboard; the DSN as project address; events vs. issues; installing the SDK and `Sentry.init`; automatic vs. manual capture (`captureException` / `captureMessage`).

**Teaching**

Think of Sentry as a hotel's front desk plus work-order system plus maintenance log, combined. Something breaks in your application — a thrown exception, a network failure, a deliberate "this shouldn't happen" log line — and your app files a report. Sentry's front desk recognizes that the third instance of the same underlying problem this week is the same work order as the first two, and staples them together rather than opening a new ticket every time. The twist versus a real hotel: you don't rely on guests to complain. The SDK you install is an invisible concierge standing behind every door, automatically noticing breakage and filing the report for you. You can also file reports yourself.

That's the whole mental model: **events flow in, get grouped into issues, you investigate the issues.** Everything else in Sentry is built on top of it.

Mechanically, when you call `Sentry.init({ dsn: "..." })`, several things happen in sequence. First, the SDK wires itself into the runtime — attaching to `window.onerror` / `window.onunhandledrejection` in browsers, or `process.on('uncaughtException')` / `process.on('unhandledRejection')` in Node — before you've written a line of your own code. This is how "automatic" capture works: the SDK is already listening. Second, when an error is caught (automatically, or via your explicit call), the SDK builds a structured JSON **event**: exception type, message, full stack trace, platform/SDK metadata, whatever context you've attached, a timestamp, and a unique event UUID. Third, the event is serialized and POSTed over HTTPS to an endpoint derived from your **DSN**. The transport layer buffers and retries so a brief network hiccup doesn't lose the event; browsers also have a `sendBeacon` fallback for events fired right before page unload. Fourth, Sentry's ingestion layer — **Relay** — receives, validates, and applies server-side filters (rate limits, inbound filters) before forwarding eligible events downstream; the event is persisted at this point, so it survives even if later processing is slow. Fifth, Sentry computes a **fingerprint** for the event — by default derived from stack trace, exception type, and message — and groups it into an **Issue**: a new issue if the fingerprint is new, or an increment to an existing issue's count if it matches. Sixth, the Issue appears on your dashboard and any configured alerts evaluate.

The **DSN** (Data Source Name) looks like a URL: `https://PUBLIC_KEY@o<ORG_ID>.ingest.sentry.io/<PROJECT_ID>`. It encodes a public key (not secret — safe to ship client-side), an org ID, and a project ID. One project gets one DSN; a frontend and a backend typically get separate projects and separate DSNs so their errors don't mix. Without a valid DSN, the SDK silently discards all events — no error, no warning to your users, just silence. This is the single most common "why don't I see anything" trap.

The **event vs. issue** distinction, precisely: an event is a single, immutable occurrence with its own UUID — the raw incident report. An issue is the grouping: it has a title, a status (unresolved/resolved/ignored), an assignee, first-seen/last-seen timestamps, and an event count — the work-order folder that collects all reports about the same underlying problem. One sentence: *an event is the raw incident report; an issue is the folder that collects all reports about the same problem.*

**Automatic capture** fires when an exception propagates uncaught to the top of the call stack and the SDK's global handler intercepts it — the error still crashes, the event is sent *instead of* propagating cleanly. **Manual capture** is you calling `Sentry.captureException(err)` inside a `catch` block — this sends the event *in addition to* whatever recovery you've written; `captureException` never suppresses or re-throws, it only reports. `Sentry.captureMessage(msg, level)` reports a non-exception condition (a business-logic anomaly, a sentinel checkpoint) with a severity level of `fatal`/`error`/`warning`/`info`/`debug`.

A distinct credential type worth knowing now: the DSN authenticates the SDK for *sending* events; a separate **Sentry Auth Token** authenticates CLI/API calls for *management* tasks like uploading source maps (level 4) — never confuse the two, and never put an auth token in client-side code.

**Prove it:** Install the SDK in a small app, wire up the DSN via `Sentry.init`, deliberately throw an uncaught error and watch it land as an Issue. Then wrap a caught exception in `captureException` and fire a `captureMessage`, and state in one sentence the difference between an event and an issue.

---

## Level 2 — [Novice] Breadcrumbs, Context, and the Scope That Travels With an Error

**Concepts:** the scope as metadata container; `setUser`, `setTag`, `setContext`, `setExtra`; tags (indexed/searchable) vs. context (rich/unindexed); `configureScope`/`withScope` for global vs. local enrichment; `environment` and `release` as first-class scope fields; breadcrumbs.

**Teaching**

A raw stack trace tells you *what* broke, not *who* was affected or *what led up to it*. The mechanism that fixes this is the **scope** — an implicit container of metadata that Sentry merges into every outgoing event. You fill it; Sentry reads it at capture time.

The SDK maintains a hierarchy of scopes that merge in order: **global scope** (set once at startup — `release`, `environment`, server name), **isolation scope** (tied to one request in a server, or one page view in a browser — prevents user A's data bleeding into user B's event), and **current scope** (the narrowest, created temporarily by `withScope` for one-off enrichment). Top-level convenience methods (`Sentry.setUser()`, `setTag()`, `setContext()`, `addBreadcrumb()`) write to the isolation scope by default — almost always what you want, since it's session-scoped rather than process-lifetime-scoped.

**`setUser`** accepts `id`, `email`, `username`, `ip_address` (set to `"{{auto}}"` to infer). Call `setUser(null)` on logout to avoid misattributing a new session's errors to the previous user — a classic SPA bug.

**`setTag`** attaches indexed, searchable key-value string pairs. This indexing is the whole point: tags power issue-list filtering, alert-rule conditions, and per-issue distribution histograms ("this crash occurs on `currency:JPY` 94% of the time"). Because tags are indexed, **cardinality matters**: keep tag values to a small bounded set (plan names, regions, feature-flag states) — never unique identifiers like order IDs or UUIDs, which bloat the index and provide zero filtering value. Put unique identifiers in context instead.

**`setContext(name, object)`** attaches an arbitrary JSON blob under a named, collapsible panel on the issue page. It is *not* indexed or searchable — purely for human reading once you're already inside an issue. Good candidates: a cart snapshot, a payment provider's response body, an account object. Calling `setContext` twice with the same name **replaces** the whole object — there's no deep merge, so assemble the object fully before setting it once.

**Breadcrumbs** are the chronological trail leading up to a crash, stored in a fixed-size ring buffer (roughly 100 entries by default, check current docs) — when full, the oldest entry drops. Many are auto-captured: DOM clicks, XHR/fetch calls, console calls, navigation events in browsers; HTTP requests and console calls in Node. You add manual ones for business-logic steps the SDK can't infer, using exactly six valid keys — `type`, `category`, `message`, `level`, `timestamp`, `data`. Any other top-level key you add is silently dropped at ingest; put extra fields inside `data`.

**`withScope(callback)`** creates a temporary current scope, runs your callback, then discards it — the correct tool when enrichment should apply to exactly one capture call and not bleed into subsequent events (e.g., tagging each item's error inside a loop over many items without the tag persisting to the next iteration). The classic mistake is inverted: wrapping `setUser()` inside `withScope` when you meant it to persist for the whole session — the user vanishes the instant the callback returns, and all subsequent auto-captured errors lose that attribution. Rule of thumb: top-level calls for session-level data that should persist; `withScope` for single-capture-only enrichment. The older `configureScope` API still works but is deprecated in favor of direct top-level calls.

**`environment`** and **`release`** are first-class scope fields, typically set once at `Sentry.init` time rather than per-event, because they describe the runtime context rather than a single user's session. `environment` (`production`/`staging`/etc.) partitions everything in the Sentry UI — issues, alerts, performance data — so a staging deploy never contaminates your production view. `release` links events to a specific code version, unlocking regression detection and (as covered at level 4) suspect-commit attribution.

A parallel pitfall worth internalizing now, because it recurs at level 9: never log PII (SSNs, card numbers, passwords) into any context field — Sentry is a third-party service, and once data is there it's hard to purge.

**Prove it:** Take a reproduced error and enrich it so the issue page answers "who, where, and what just happened" without opening the codebase — attach a user with `setUser`, add two searchable tags, drop a context object, and add a manual breadcrumb at a key step.

---

## Level 3 — [Novice] Grouping and Fingerprinting: One Issue or a Thousand

**Concepts:** default grouping algorithm (stack trace → exception type → message, versioned e.g. `newstyle:2026-01-20`); why near-identical errors split or unrelated ones merge; SDK-side `fingerprint` with `{{ default }}`; server-side fingerprint rules (no redeploy, first-match-wins); retroactivity (rules apply to new events only); AI-assisted grouping as an additional layer.

**Teaching**

Grouping is the single biggest lever you have over your project's noise level, and it is entirely controllable. The mechanism: every event gets a **fingerprint** — a list of strings. Events with identical fingerprint lists land in the same issue; events differing on any string split into different issues. Everything about grouping reduces to: *what strings end up in this event's fingerprint?*

The default algorithm (versioned — current default for new projects is `newstyle:2026-01-20`, older projects may run `newstyle:2023-01-11`; check Project Settings → Issue Grouping) inspects the event in strict priority order, stopping at the first signal found: (1) an SDK-supplied fingerprint wins immediately; (2) server-side fingerprint rules, applied post-ingest; (3) chained exceptions, each processed individually then combined; (4) the crashing thread's significant (non-library) stack frames hashed with the exception type — this is the dominant case for most errors; (5) template errors grouped by file+line; (6) CSP/security reports grouped by type and blocked URI; (7) when no stack trace exists at all, a normalized message with variable-looking tokens (numbers, UUIDs) collapsed out.

Step 4 explains the two classic failure modes. **Under-grouping**: the same logical problem thrown from a dozen call sites produces a dozen issues because the stack frames differ — even though the message is identical. **Over-grouping**: a catch-all exception handler that always re-raises from the same line merges genuinely different problems (a DB failure, a rate limit, a missing config key) into one issue, because the stack trace always points at the same catch block. Both degrade signal, in opposite directions.

You control fingerprinting in two places. **SDK-side**, you set `scope.fingerprint = [...]` — a list of strings you fully control. The token `{{ default }}` expands to whatever the default algorithm would have produced, letting you *refine* rather than *replace*: `["payment-error"]` fully overrides (all payment errors become one issue regardless of stack trace), while `["payment-error", "{{ default }}"]` adds a dimension while preserving natural stack-based separation. Use SDK fingerprints when you need runtime context (the actual exception object, request data) to decide the grouping — e.g., fingerprinting a catch-all middleware handler on `[type(e).__name__, "unhandled-middleware"]` so a `DatabaseError` and a `ValidationError` caught in the same place still split.

**Server-side fingerprint rules** live in Project Settings → Issue Grouping → Fingerprint Rules, syntax `matcher:expression -> fingerprint-values`, using matchers like `error.type`, `message`, `logger`, `path`, `function`, `url`, `tag` with glob wildcards. **First matching rule wins** — order matters, put specific rules above broad ones, or a catch-all like `error.type:*` will shadow everything below it. No redeploy needed; use these for pattern-matchable cases that don't need code-level context (e.g., collapsing six scattered `NetworkError: upstream timeout` issues from six call sites into one).

The single most common misconception: **neither SDK fingerprints nor server-side rules regroup existing issues — ever.** They only affect events arriving *after* the change is saved. A noisy issue with 5,000 accumulated events will not retroactively split or merge; it simply stops growing while new events route correctly, and it sits there until it ages out of retention. You can manually **merge** or **unmerge** issues in the UI as a one-time surgical fix, but that's not a rule — future events still follow whatever rule you wrote regardless.

One more layering rule: if both an SDK fingerprint and a matching server-side rule exist for the same event, **the server-side rule wins**. Pick one layer per case; don't fight yourself across both.

**AI-assisted grouping** (branded Seer) is a transformer-embedding layer on top of fingerprinting, available since early 2025 — it compares new events against existing issue embeddings and merges semantically similar ones even when raw fingerprints differ. It's a catch-net, not a replacement: explicit SDK fingerprints and server-side rules always take priority over AI suggestions, and it only acts on new events, never retroactively splitting an existing fingerprint-based group.

**Prove it:** Find a noisy issue that should be many (or many that should be one). Fix one case with an SDK-side fingerprint, the other with a server-side fingerprint rule, then explain in a comment why the pre-existing issue did not retroactively regroup.

---

## Level 4 — [Intermediate] Releases, Source Maps, and Debug IDs

**Concepts:** releases as version identifiers; why minified/transpiled stack traces are unreadable; Debug IDs as the modern deterministic link (vs. fragile release-name/URL matching); uploading via `sentry-cli` or bundler plugins; CI/CD integration; commit association for suspect-commit attribution.

**Teaching**

A production JavaScript bundle scrambles your source the way a library would if every book's chapters were reordered and every character renamed to a three-letter code — Sentry faithfully captures the error, but the stack trace reads `at n (a.min.js:1:24850)` and tells you nothing. **Source maps** are the Rosetta Stone: a JSON file recording the exact character-by-character correspondence between minified output and original source, letting Sentry reverse the transformation and show `at parseUserInput (src/utils/validation.ts:42:8)` instead.

The hard part was never generating source maps — it's *pairing* the right map with the right deployed file. The old approach matched by **release name + URL path**: you tagged uploaded maps with a release string and the exact serving URL, and Sentry matched incoming stack-frame URLs against stored artifact URLs. This broke constantly — CDN URL changes, `publicPath` drift, inconsistent `release` values across SDK init and upload — and failed *silently*, showing the minified trace with no error to alert you.

The modern approach is **Debug IDs**: a bundler plugin (or `sentry-cli`) generates a globally unique, deterministic UUID per output file during the build, injects it as a comment (`//# debugId=<UUID>`) into the bundle, and writes the same UUID into the source map's top-level `debugId` field. When an error fires, the SDK reads the comment from the loaded script and includes the Debug ID in the event payload; Sentry looks up its artifact store by that ID — an exact, unambiguous match with zero dependency on URLs or release-name synchronization. Sentry stores uploaded maps as **Artifact Bundles** (zip archives keyed by Debug ID), retained roughly as long as the IDs are actively processing events (expiry window varies by plan — verify current docs).

Releases don't disappear with Debug IDs — they do a different job now. They're required for **Release Health** (level 5: crash-free rates need a version to compare) and for **suspect-commit attribution**: when you associate commits with a release (via `sentry-cli releases set-commits` or the plugin's `setCommits: { auto: true }`), Sentry diffs the changed files against the stack-trace files to surface the commit most likely responsible for a regression — one of the most practically valuable features once wired up. Debug IDs and releases are complementary, not alternatives: Debug IDs solve pairing, releases solve version context.

The build pipeline, concretely: configure your bundler to emit source maps (`sourcemap: true` in Vite, `devtool: 'source-map'` in webpack — avoid inline maps in production), add the Sentry bundler plugin (`@sentry/vite-plugin`, `@sentry/webpack-plugin`, etc. — **must be positioned last** among plugins, or a later plugin may regenerate the bundle without the injected comment), pass org/project/authToken via environment variables (never hardcode — the token is a secret), and initialize the runtime SDK with a release string that **matches exactly** what the build-time plugin used. In CI, use `fetch-depth: 0` on checkout — a shallow clone breaks `set-commits --auto`, which needs full git history to find the commit range since the previous release. For pipelines without a bundler plugin (bare `tsc`, legacy builds), the manual path is three `sentry-cli` steps: `sourcemaps inject` (mutates the actual `.js` files — must run **before** deploy), `sourcemaps upload`, and optionally `releases new` / `set-commits` / `deploys new` to complete the release record.

Once uploaded, either configure `filesToDeleteAfterUpload` in the plugin or block `*.map` requests at your CDN — Sentry already has the maps; the public internet doesn't need them, since they expose your original source.

**Prove it:** Take a minified production build with an unreadable stack trace, wire the bundler plugin (or `sentry-cli`) with Debug ID injection into CI, deploy, and produce an error whose stack trace resolves to your original source lines.

---

## Level 5 — [Intermediate] Release Health: Crash-Free Sessions and Adoption

**Concepts:** sessions vs. errors; crash-free sessions/users as health KPIs; what a session is and how the SDK reports it; release adoption; `environment` separating prod from staging; release health as deploy gate/rollback signal.

**Teaching**

"We got 40 errors on the v1.2 deploy" tells you nothing without a denominator — like reporting five restaurant complaints without knowing whether you served eight tables or five hundred. **Release health** supplies that denominator by tracking **sessions**: single continuous interactions between one user and your app, bounded by a start and a terminal status. Every session carries a start timestamp, a link to the current `release` and `environment`, an optional distinct user ID, and one of four terminal statuses: `exited` (clean), `crashed` (unhandled fatal error terminated it), `errored` (had a handled/unhandled error but didn't terminate), or `abnormal` (unknown fate — OOM kill, battery death, force-quit).

From this: **crash-free sessions rate** = (sessions NOT crashed) ÷ (total sessions) × 100. **Crash-free users rate** = (distinct users with zero crashes) ÷ (distinct users with any session) × 100 — requires `setUser` to be wired so Sentry can dedupe by identity. Critically, `errored` sessions do **not** count against the crash-free rate the way a hard `crashed` status does — they're tracked separately in the UI, so a healthy-looking crash-free number can coexist with real user pain from handled errors; check the Issues view too.

Most SDKs handle session lifecycle automatically once `release` is set, but the mechanism differs by platform: browsers use the `BrowserSession` integration (session per page load, resumed if the user returns within ~30 seconds); Node's `httpIntegration` creates one session per incoming HTTP request (disable via `trackIncomingRequestsAsSessions: false`); mobile SDKs track app-foreground periods; desktop/.NET/Python use `autoSessionTracking: true`. Sessions are batched into aggregates and flushed periodically — you generally don't call a session API directly.

A **release** is just a version string Sentry creates a Release record for the first time it sees. **Release adoption** shows what fraction of your total session traffic in the last 24 hours is running a given release — useful for watching a phased rollout spread (or stall). The Releases list surfaces adoption %, crash-free sessions, crash-free users, new issues introduced, regressed issues, and total sessions per release; the Release Detail view adds a time series and a side-by-side comparison to the previous release.

`environment` is the load-bearing filter here: without consistent tagging, a staging deploy with intentional error injection tanks your "production" crash-free number, or an untagged deploy defaults to an empty-string environment that pollutes your baseline. Filter to `production` exclusively for deploy-gating decisions.

The practical **deploy-gate workflow**: before promoting a canary or percentage rollout, compare the new release's crash-free rate to the previous release's, in the same environment, at a similar adoption level or elapsed time (comparing a 2-week-old release with 500K sessions to a 2-hour-old release with 800 sessions is not a fair comparison — wait for statistical confidence, several hundred sessions minimum). A meaningfully lower crash-free rate (rule of thumb: more than 0.5–1 percentage point, with real volume behind it) is a rollback signal; equal-or-better plus healthy adoption is a promote signal. **Crash rate monitors** (under Monitors & Alerts, formalized at level 8) automate this so you don't have to eyeball a dashboard.

Session data is **not retroactive** — the same retroactivity limit as fingerprinting at level 3. If you add `release` to an existing app, historical events show "unknown release" and crash-free history starts from today; you cannot backfill.

**Prove it:** Tag two deploys with distinct release strings, drive real sessions through both, and read the Release Health view to state — with the actual crash-free-sessions percentage — whether the newer release is healthier than its predecessor.

---

## Level 6 — [Advanced] Performance Tracing: Transactions, Spans, and Distributed Traces

**Concepts:** tracing vs. error monitoring; transactions (root span) and spans (nested timed operations); the trace as a cross-service tree; enabling tracing; automatic vs. custom spans; trace propagation headers (`sentry-trace` / `baggage`); reading a waterfall.

**Teaching**

Error monitoring tells you *that* something broke. Tracing tells you *where time went* — the difference between reviewing an incident report and having a stopwatch on every person in the chain. A **trace** is that stopwatch record for one request as it crosses every service: a tree of timed operations. The root of the tree is the **transaction** (in Sentry's v8+ SDK, unified conceptually with spans as the "root span") — one complete unit of work from the user's perspective: a page load, an HTTP request, a background job. Every other node is a **span**: a named, timed chunk of work with start/end timestamps and attributes, nesting by **parent-child work relationship, not by service** — a frontend page-load span can have a child HTTP-request span, which has a child server-middleware span, which has a child DB-query span, regardless of which service each one runs in.

Sampling happens at the root: `tracesSampleRate` decides what fraction of root spans get recorded, and child spans are only captured when their root is sampled — you cannot independently sample a child.

**Automatic instrumentation** covers the common case with zero manual code: `browserTracingIntegration()` auto-creates root spans for page loads/navigation and child spans for fetch/XHR calls; Node's `httpIntegration()`, `expressIntegration()`, and ORM integrations (Prisma, Postgres) cover incoming HTTP, outgoing HTTP, DB queries, and middleware. **Custom spans**, via `Sentry.startSpan({ name, attributes }, callback)`, cover what auto-instrumentation misses — a third-party API call, an expensive computation, a cache lookup. The callback pattern is deliberate: the span starts when `startSpan` is called and ends automatically when the callback returns or throws, so you can never forget to close it (this replaced the old v7 `startTransaction()` / manual `.finish()` API, which has been removed in v8). The SDK maintains an implicit "active span" on the current async context (via `AsyncLocalStorage` in Node), so a span you start inside an `await` chain is automatically parented correctly without you threading references manually.

**Trace propagation** is what stitches a browser request to its backend work into one tree. The browser SDK injects two headers on outgoing fetch calls: **`sentry-trace`** (format `{traceId}-{spanId}-{sampled}` — carries trace identity and the head sampling decision) and **`baggage`** (carries the Dynamic Sampling Context — environment, release, sample rate — per the W3C Baggage spec, for consistent downstream sampling). The receiving server SDK reads these automatically and creates its root span as a **child** of the browser span — both sides now share a trace ID and appear in one waterfall. This only happens for origins listed in `tracePropagationTargets`; leaving it too broad injects trace headers onto third-party requests, leaking trace IDs and triggering CORS failures; leaving it unset means your own API calls aren't connected at all, and the waterfall silently splits into two disconnected traces.

The **waterfall view** renders every span as a horizontal bar on a shared time axis, indented by parent-child depth — read it like a Gantt chart. Horizontal position is start time relative to trace start; bar width is duration; nesting depth is the parent-child relationship; gaps between siblings are uninstrumented idle time; overlapping siblings mean parallel work (a win), while sequential siblings that *could* run in parallel are an easy optimization target. The diagnostic method: find the root span's total duration, identify the widest direct child (usually 80%+ of the total), descend into its widest child, repeat until you hit a leaf span with unexplained duration — that's the bottleneck (a missing DB index, an N+1 pattern, a blocking third-party call).

Sentry's v8 SDK is built on the **OpenTelemetry** data model — spans have `attributes` (not the old "data" field) following OTel semantic conventions, and if your stack already emits OTel traces you can route them to Sentry via OTLP without the Sentry SDK at all.

**Prove it:** Enable tracing on a frontend + backend pair, propagate the trace across the network boundary, add one custom span around a slow operation, and read the resulting waterfall to name the single span responsible for most of the request's latency.

---

## Level 7 — [Advanced] Sampling Strategy: `tracesSampleRate` vs. `tracesSampler`

**Concepts:** why 100% sampling is unaffordable at volume; `tracesSampleRate` (uniform 0–1); `tracesSampler` (function returning per-transaction rate from `samplingContext`); mutual exclusivity (`tracesSampler` wins); parent-decision inheritance; Relay dynamic sampling; over/under-sampling strategy.

**Teaching**

At real traffic volume you cannot afford to record every trace — the quota and storage cost is prohibitive. The naive fix, flipping a uniform coin per transaction, wastes your budget on the boring majority (health checks, static requests) while barely capturing the rare complicated cases that actually matter.

**`tracesSampleRate`** is that uniform coin: a single float 0.0–1.0 applied identically to every transaction — simple, blunt, treats a `/healthz` ping the same as `/checkout/complete`. **`tracesSampler`** is the scalpel: a function the SDK calls once per transaction at start time, receiving a `samplingContext` object (`name` — the transaction name; `attributes` — initial span attributes; `parentSampled` — the upstream decision, `undefined` if none; `parentSampleRate`; and in JS, a helper `inheritOrSampleWith(fallback)`), and returning a per-transaction rate (or a boolean shorthand in JS). **The two are mutually exclusive — `tracesSampler` takes full precedence** if both are set; `tracesSampleRate` becomes silently dead configuration, so remove it the moment you add a sampler.

The exact SDK precedence chain: (1) an explicit decision passed directly to span creation wins outright; (2) if `tracesSampler` is defined, its return value is used — it *can* read and override `parentSampled`, but its return is final; (3) absent a sampler but present a `parentSampled` value, the SDK inherits it automatically; (4) otherwise fall back to `tracesSampleRate`; (5) absent everything, nothing is sent.

The single most important correctness rule: Sentry uses **head-based sampling** — the keep/drop decision is made once at the root/head service and propagated downstream via `sentry-trace`'s sampled bit. If a downstream service's `tracesSampler` ignores `parentSampled` and re-rolls its own dice, you get **trace fragmentation**: some services captured, others dropped, and the waterfall shows a broken chain with orphaned spans and no way to reconstruct the full path. The fix is one line at the top of every sampler: `if (parentSampled !== undefined) return parentSampled;` — honor the parent first, apply your own policy only when you're the trace head.

A practical sampling policy layers several rules, checked in order: honor the parent decision first; drop noisy/low-signal routes (health checks, readiness probes) to near-zero (e.g., 0.5%, enough to confirm reachability without burning budget); elevate business-critical paths (checkout, payment, auth) to a high rate (e.g., 50%); optionally boost authenticated-user traffic over anonymous; apply a conservative default (1–5%) to everything else, checked against actual Usage & Stats data rather than guesses — a default set too high is the most common way teams blow their quota within days of shipping a sampler.

**Relay dynamic sampling** is a separate, server-side layer at Sentry's ingest — it can retain "interesting" traces (ones containing errors, or unusually slow ones) even when your SDK-level sampling would have dropped them, giving you statistical coverage on the boring majority plus full retention on the anomalies. It operates *after* your SDK's decision and cannot recover a trace your SDK never sent — dropping at the SDK is always cheaper, since events that never leave your process never touch quota or bandwidth. Treat SDK sampling as the primary cost lever and Relay sampling as a secondary, plan-gated retention layer, not a substitute for getting the SDK-level policy right.

One more orthogonality worth remembering: `tracesSampler` and `tracesSampleRate` control **performance traces only**. Error events flow through a completely separate capture pipeline (`sampleRate`, not `tracesSampleRate`) — setting tracing to zero does not suppress error capture, and this is intentional, not a bug to work around.

**Prove it:** Replace a flat `tracesSampleRate` with a `tracesSampler` that down-samples a noisy health-check route to near-zero while keeping checkout-path transactions at a high rate, and verify the parent decision is honored so cross-service traces stay intact.

---

## Level 8 — [Expert] Alerting That Pages Only on Real Signal

**Concepts:** issue alerts vs. metric alerts; warning vs. critical thresholds; filtering by tag/environment/release; routing to Slack/PagerDuty/OpsGenie/email; resolution/regression notifications; designing for low false-positive rate.

**Teaching**

An alert that fires on noise gets muted, and a muted alert is worse than none — the alarm blaring for every routine blood-pressure reading trains the nurses to ignore it, right up until the one time it matters.

**Issue alerts** are the per-patient alarm: they fire when a specific, individual issue matches a condition. Under the hood, every incoming event gets fingerprinted into an issue (level 3's machinery), and every active issue-alert rule evaluates against it in three parts: **When** (the trigger — a state change or count threshold: *a new issue is created*, *seen more than N times in interval*, *seen by more than N users*, *state changes* such as resolved→unresolved regression, or *priority changes*), **If** (filters narrowing which events qualify — issue age, cumulative count floor, tag match like `environment:production`, assignee), and **Take these actions** (Slack, PagerDuty, email, webhook, ticket creation, with AND/OR logic across filters). A per-issue **cooldown** (roughly an hour by default) prevents one noisy issue from re-firing every minute — this can look like a broken rule if you test it twice in a row without knowing the cooldown exists.

**Metric alerts** are the ward-level alarm: they don't care about individual issues at all. They aggregate raw events (or a filtered subset) into a function over a rolling **time window** and compare continuously against a threshold. The anatomy: a **metric** (error count, unique affected users, failure rate, p50/p75/p95/p99 latency, Apdex, or custom metrics), a **function** (`count()`, `count_unique(user)`, `p95(transaction.duration)`, `failure_rate()`), an optional **filter** (tag/transaction scoping), a **time window** (1m/5m/15m/1h/1d/1w/30d — shorter reacts faster but noisier, longer is smoother but slower), and **two independently-configurable thresholds** — **warning** (early signal, lower urgency) and **critical** (page-worthy) — with **resolution** notifications firing automatically when the metric drops back below threshold. Metric alerts also cover performance monitoring entirely on their own — there's no "issue" concept for "p95 latency across all checkout transactions doubled"; that's purely aggregate.

The core design tension: issue alerts are *issue-scoped* (you care about one specific problem), metric alerts are *project-scoped* (you care about the system's overall health regardless of which of fifteen issues is responsible).

Building a trustworthy issue alert: never leave the trigger as "a new issue is created" — this is the single biggest source of alert fatigue, since it fires for every trivial, first-time error including dev noise and bot probes. Replace it with a frequency threshold ("seen more than N times in 5 minutes") gated to roughly 1% of normal request volume as a starting heuristic. Layer two filters: `environment:production` (the single most important filter — without it, staging and local dev traffic pages on-call for nothing) and "issue is newer than 7 days" (prevents a known, deliberately-unfixed old issue from re-paging during a traffic spike — for genuinely new *regressions*, use the "issue changes state" trigger instead). Route to PagerDuty + a dedicated incident Slack channel for true pages.

Building a trustworthy metric alert: derive thresholds from **observed baselines**, not intuition — pull two to four weeks of your error-count chart, find peak-normal, set warning at roughly 2× that and critical at roughly 4×. Use a 5-minute window for error rate (fast enough to catch a bad deploy within one monitoring cycle, smooth enough to ignore a single cron-job blip) and a longer 15-minute window for p95 latency (latency distributions are noisier). Route warning and critical to **separate channels** — conflating them teaches engineers that the critical channel isn't always critical, which recreates the exact alert-fatigue problem you were trying to avoid.

Validate both before trusting them: deliberately trigger the condition (or use the "Send Test Notification" option for wiring checks), confirm the right destination receives it, and confirm the resolution notification arrives when the condition clears — engineers otherwise can't tell whether an incident is ongoing or long over.

**Prove it:** Build one issue alert (page on a brand-new high-frequency error in prod only) and one metric alert (warn then critical as error rate or p95 crosses thresholds), route each to the appropriate destination, and justify in comments why neither will fire on routine noise.

---

## Level 9 — [Expert] Quotas, Noise Control, and PII Scrubbing

**Concepts:** ingestion pipeline order and where events get dropped (inbound filters, rate limits, spike protection, dynamic sampling); quota as budget; PII responsibility (`beforeSend`/`beforeSendTransaction` vs. server-side scrubbing vs. self-hosted Relay); `sendDefaultPii` implications.

**Teaching**

Think of Sentry as a postal service billed by the letter, and your app, left unattended, will mail every bot-scan error, every browser-extension crash, every health-check ping, and occasionally a stack trace containing a user's home address — all at full postage. There are two separate axes to reason about here: **cost** (where in the pipeline does an event stop counting against quota) and **data residency** (at what point does PII stop being visible to a third party).

The ingestion pipeline, in strict order: your SDK's `beforeSend`/`beforeSendTransaction` (drop or mutate before anything leaves your process — the only point that guarantees data never crosses the network) → the network wire → an optional self-hosted Relay (applies Advanced Data Scrubbing before forwarding, if deployed) → Sentry's ingest endpoint, which then runs: (1) **inbound filters** — free, pre-quota; (2) **per-key rate limits** — a hard cap you set per DSN; (3) **spike protection** — automatic, reactive dynamic throttling; (4) **quota check** — 429 if exhausted; (5) metrics extraction; (6) Relay dynamic sampling; (7) **server-side data scrubbing** — after the event has already arrived and (partially) counted.

**Inbound filters** (Project Settings → Inbound Filters) are the only gate that is *explicitly quota-free* — matching events never appear in usage reports. Built-ins include browser-extension errors, localhost traffic, legacy browsers, known crawlers, health-check pings, ChunkLoadErrors, and React hydration noise; you can also add discarded-release identifiers, IP blocks, or message-substring filters (some require Business plan or above). This is always your first move for known junk sources: free, permanent, no code change.

**Per-key rate limits** (Project Settings → Client Keys, per DSN) cap events per time window per category (errors, transactions, replays independently). Exceeding the cap returns HTTP 429 with `Retry-After`; the SDK backs off automatically; events generated during the cooldown are **permanently lost**, not queued. Size limits at 3–5× a service's typical peak so you get observation headroom without letting a runaway loop through — and remember limits are per-DSN-key, not per-project, so a staging key needs its own configuration.

**Spike protection** is Sentry's automatic, *reactive* throttle — it computes a rolling multi-day baseline and dynamically rate-limits when incoming volume spikes far above it, covering errors, spans, and attachments. It is your 2 AM runaway-deployment backstop, not a substitute for proactive rate limits, because it only kicks in *after* the spike has already started burning quota.

**Quota** itself should never be treated as a noise-control mechanism — by the time you hit it, you've already paid for everything that preceded it, and worse, real user-impacting errors get silently dropped alongside the noise exactly when you need signal most. The correct priority order is: kill known junk at inbound filters (free) → cap unpredictable spikes with rate limits + spike protection (protects budget) → prevent PII from leaving your network via `beforeSend` (privacy) → server-side scrubbing as a backstop (defense-in-depth, not primary).

On PII specifically: it can hide in the user object (`email`, `ip_address` — populated by `sendDefaultPii: true` or explicit `setUser`), the request object (URL query strings, POST body, cookies, headers — the SDK denylists common auth header names by default but custom header names slip through), extra/context data, breadcrumb `data` payloads, and — on server-side SDKs — captured stack-frame local variables. Tags deserve special mention: putting PII in a tag is *worse* than the user object, because tags are indexed and appear in org-wide search autocomplete.

**`beforeSend`** / **`beforeSendTransaction`** are SDK callbacks that fire synchronously inside your process before any network call — data removed here has the strongest possible guarantee, since it never exists outside your process at all: no race condition, no misconfigured server rule, no data-residency ambiguity. Return the (optionally mutated) event, or `null` to drop it entirely. Use it to strip known-sensitive request-body fields, delete PII from the user object, strip query-string tokens, and scrub breadcrumb payloads.

**Server-side data scrubbing** runs at ingest on Sentry's own infrastructure — a backstop, not a primary defense, because the data has already transited the public internet by the time it's cleaned. A basic tier auto-redacts values whose *key* matches a built-in denylist (`password`, `secret`, `token`, `ssn`, etc.) unconditionally; **Advanced Data Scrubbing** (executed by Relay) gives you a rules engine combining **selectors** (`$string`, `$http.headers.Authorization`, `**.email` recursive wildcard, `$frame.vars`) with **methods** (`remove`, `mask`, `hash` — one-way, but correlatable across events from the same source, useful for counting distinct affected users without storing identity — and `replace`), plus predefined aliases (`@email`, `@creditcard`, `@ip`, `@userpath`, `@anything`). Both tiers apply to **new events only** — never retroactively; a discovered leak requires adding the rule *and* separately filing a data-deletion request with Sentry support for the historical window.

For strict data-residency requirements (HIPAA, GDPR Article 25, contractual "PII never leaves our network"), the answer is a **self-hosted Relay** instance: every service's DSN points at your Relay rather than sentry.io directly, Relay applies Advanced Data Scrubbing rules locally (fetching project config from Sentry in Managed mode, or using a manually-provided config in Static mode — note Static mode was deprecated in Relay 25.9.0, so Managed mode is now the recommended default), and forwards only cleaned events upstream. This is structural compliance rather than a per-service checklist — no individual team's `beforeSend` diligence is load-bearing.

Finally: `sendDefaultPii: true` (being superseded by the finer-grained `dataCollection` API in recent JS SDK versions) opts into automatically capturing IP address, cookies, email/username, and full request headers — many teams enable it from a tutorial and forget it's on. Leave it off unless you have explicit consent and scrubbing already in place, and audit every project for it.

**Prove it:** Audit a project for noise and leakage — add an inbound filter and a rate limit to kill a known junk source, confirm spike protection is enabled, and add a `beforeSend` scrubber plus a server-side scrubbing rule so a known PII field never persists. State which drops are free (pre-quota) and which consume quota.

---

## Level 10 — [Master] Designing Observability Across a Fleet of Services

**Concepts:** org/team/project topology and naming; shared SDK-init/instrumentation library; end-to-end distributed tracing with coherent sampling budgets; ownership routing and alert governance; SLO-style metric alerts; fleet-wide PII policy (SDK + Relay); cost governance; turning signal into prioritized action.

**Teaching**

At fleet scale, the dominant failure mode isn't a missing integration — it's **inconsistency**. One service tags `env: prod`, another uses `environment: production`, a third omits it; your org-wide dashboards silently split one population into two. A critical alert pages the wrong team because a CODEOWNERS update was never re-imported. One runaway service exhausts the whole org's monthly quota by the third of the month, leaving every other team dark. A trace breaks at service three because that team independently decided `tracesSampleRate: 0`. Legal finds an email address sitting in a breadcrumb. Every one of these is a **design failure**, not a configuration mistake — and this level is about preventing them structurally, before any service writes its first event.

Sentry's data model at org scale is **Organization → Teams → Projects → DSNs**. The **Organization** is the billing and quota-pool boundary — a badly instrumented service in one team can starve another team's quota, because quota is org-wide, not per-project. **Teams** are the ownership primitive: they own projects, and project ownership is what determines who gets paged and whose on-call queue an issue lands in — map teams to product/infra squads, not individual engineers or individual microservices. **Projects** are the signal-grouping primitive: the firm rule is *one project per deployment artifact* — don't merge multiple services into one project (grouping becomes meaningless) and don't split one service across multiple projects (traces fragment, alert rules must be duplicated). **DSNs** route events to a project and carry independent per-key rate limits — the cheapest safety valve, since it drops at the SDK boundary before quota is touched.

**Environment and release consistency** is not a nicety at this scale — it is the dimension your entire cross-project query surface depends on. If half the fleet says `production` and the other half says `prod`, org dashboards silently show two disjoint populations of what is actually one thing. The only durable fix is a **shared instrumentation wrapper** — an internal package (`@acme/observability` or equivalent, one per language your fleet uses) that every service imports instead of calling `Sentry.init()` directly. The wrapper enforces canonical environment/release values (read from a specific env var your deployment platform sets, not left to individual teams), applies a fleet-wide `tracesSampler` baseline, wires `beforeSend` PII rules, and stamps standard tags (`service`, `region`, `team`). It is versioned — when the sampling budget or PII policy changes, you bump the wrapper version and services upgrade, rather than hunting through fifty repos.

**Distributed tracing at fleet scale** is where head-based sampling (level 7) becomes an architectural requirement rather than a per-service nicety: every service must implement `tracesSampler`, not `tracesSampleRate`, and every sampler must check `parentSampled` first — a single service setting `tracesSampleRate: 0` independently breaks every trace that passes through it, with the Trace Explorer showing spans up to that service and silence beyond it. The sampling budget itself (per-service rates for high-value vs. noisy routes) belongs in the shared wrapper's lookup table as the one source of truth, not scattered across service-local overrides.

**Ownership and alert routing** work on two mechanisms: per-project **Ownership Rules** (path/module/URL/tag pattern matching to teams) and **Code Owners** import from your GitHub/GitLab CODEOWNERS file, which keeps the source-of-truth in your repo rather than duplicated in Sentry — but this import must be automated (a CI action triggered on CODEOWNERS changes) or it silently goes stale, routing alerts to a team that hasn't owned that code in months. One current limitation: code ownership can be an alert *action target* but not an alert *condition* — you can't natively express "only alert if owner=team X AND error rate > Y" without a webhook layer. Standard alert rule sets applied uniformly across every project should include: new-issue/regression routing to the issue owner; an error-rate SLO metric alert (warning + critical, derived from baseline); a crash-free-session-rate alert tied to release health; and a latency SLO for API services — all tied to **user-facing reliability targets**, not raw volume counts that fire on every routine deploy.

**Cost governance** requires a named **quota owner** (person or rotation) who reviews the Stats → Usage dashboard on a cadence (monthly is typical), with an escalation trigger (e.g., any project hitting 80% of its monthly share by the 20th pages the quota owner). DSN-level rate limits and org-wide spike protection are the hard backstops beneath this — without them, one bug loop can consume a month's shared budget in an hour, going dark for every other team.

**Fleet-wide PII policy** is enforced structurally, in two layers: SDK-level `beforeSend` scrubbing baked into the shared wrapper (so no team's diligence is load-bearing) as defense-in-depth, plus a self-hosted **Relay** cluster (Managed mode is now standard — Static mode was deprecated) running in front of Sentry's ingest, applying the same Advanced Data Scrubbing rules at the network boundary. This should be backed by an explicit **data classification table** — which fields are permitted in Sentry at all (opaque user IDs: yes; email, IP, auth tokens, free-text user input: no, scrubbed at both layers) — reviewed on a quarterly cadence alongside data-residency configuration (EU vs. US region, GDPR deletion-request handling).

The final piece is turning aggregate signal into **prioritized engineering action** rather than a graveyard of dashboards: a documented **triage runbook** linked from every alert (identify blast radius → check the trace for cross-service scope → confirm ownership → assess whether a new release is responsible and whether rollback is warranted → route or resolve, with a defined escalation path by elapsed time), a weekly or monthly quota review, a quarterly alert-fatigue audit (any alert firing repeatedly without producing action gets tuned or removed within 30 days), and treating the observability architecture document itself as a living artifact with a governance review schedule — not a one-time deliverable that silently rots as services are added and teams reorganize.

**Prove it:** Produce an observability architecture doc for a multi-service system covering project/team layout, a standardized instrumentation wrapper, a global sampling and quota budget, fleet-wide PII policy (SDK scrubbing + Relay), and an alert-routing and triage runbook — defensible to a skeptical staff engineer reviewing it before a compliance audit.

---

## Glossary

**Advanced data scrubbing** — Rule-based PII removal (selector + method) configurable in project settings or Relay static config; extends the basic safe-fields list with arbitrary selectors like `$http.headers.Authorization` or `**.password`.

**AI-assisted grouping (Seer)** — ML-based feature that merges semantically similar new events into existing issues even when fingerprints differ; only acts on new events, never overrides explicit fingerprint rules.

**Alert / Alert rule** — A configured rule (Issue Alert or Metric Alert) that fires a notification when its condition is met; the alert rule is the saved configuration object specifying condition, environment, channels, and resolution behavior.

**Attachment** — Binary/text data (logs, screenshots, minidumps) uploaded alongside an event, visible on the Issue Details page.

**baggage header** — HTTP header propagating the Dynamic Sampling Context (trace ID, sample rate, release, environment) alongside `sentry-trace`, per the W3C Baggage spec.

**beforeSend / beforeSendTransaction** — SDK callbacks firing before an error/transaction event leaves your process; return the (optionally mutated) event or `null` to drop it. The only PII control that guarantees data never leaves your infrastructure.

**Breadcrumb** — A structured log entry in the SDK's ring buffer describing an action leading up to an error; bundled into the next event sent, not transmitted individually.

**Bundler plugin** — Official Sentry package (`@sentry/vite-plugin`, `@sentry/webpack-plugin`, etc.) automating source-map upload, Debug ID injection, and release creation during build.

**captureException / captureMessage** — SDK methods for manually sending a caught exception or a plain message as an event; neither suppresses nor re-throws the underlying error.

**Crash / Crash-free sessions / Crash-free users** — A crash is an unhandled error terminating a session. Crash-free sessions % = non-crashed sessions ÷ total sessions. Crash-free users % = non-crashed distinct users ÷ total distinct users.

**Custom instrumentation / Custom span** — Manually added spans (`Sentry.startSpan`) for operations auto-instrumentation doesn't cover.

**Data scrubbing** — Removing/masking sensitive data at three possible layers: SDK (`beforeSend`), Relay (Advanced Data Scrubbing), server-side (built-in denylist scrubbing).

**Debug ID** — A UUID injected into both a built file (`//# debugId=`) and its source map (`debugId` field), letting Sentry pair them deterministically without relying on release names or URLs.

**DSN (Data Source Name)** — URL-shaped credential (`https://<key>@o<org>.ingest.sentry.io/<project>`) telling the SDK where to send events. Safe to ship client-side; not a secret.

**Distributed trace** — A single request's journey recorded across multiple services, unified via a shared trace ID and propagated `sentry-trace`/`baggage` headers.

**Dynamic sampling** — Server-side (Relay) mechanism adjusting effective sampling rates post-SDK-decision based on quota usage, release, or environment.

**Enriching events** — Attaching user identity, tags, context, and breadcrumbs via the Scope API before capture.

**Environment** — First-class SDK field (`Sentry.init({ environment: '...' })`) partitioning all Sentry data — issues, alerts, performance, release health — by deployment tier.

**Event / Event ID** — The atomic unit sent to Sentry: one occurrence with a unique UUID, timestamp, and payload. Immutable once received.

**Fingerprint / `{{ default }}`** — A list of strings determining issue grouping; identical fingerprints merge into one issue. `{{ default }}` expands to what the built-in algorithm would have produced, letting you refine rather than replace.

**Global scope / Isolation scope / Current scope** — The three-layer scope hierarchy: global (process lifetime), isolation (per-request/page, where top-level setters write by default), current (temporary, via `withScope`).

**Grouping algorithm / config** — The versioned server-side logic computing default fingerprints; new algorithm versions may re-group existing issues if you opt in.

**Head-based sampling** — Sampling decision made once at the trace's root/head service and propagated downstream via the `sampled` bit in `sentry-trace`; all services should inherit it.

**Inbound filter** — Server-side, pre-quota, free rule dropping matching events (bots, localhost, legacy browsers, health checks) before they count against your budget.

**Issue / Issue alert** — Issue: a deduplicated group of events sharing a fingerprint, with status/assignee/counts. Issue alert: fires on a specific issue's conditions (new, regressed, frequency threshold).

**Isolation scope** — See Global scope above.

**Metric alert** — Fires when an aggregate metric (error rate, p95 latency, crash-free rate) crosses a warning/critical threshold over a rolling time window.

**Minidump** — Compact native crash-report format uploaded as an attachment; Sentry symbolicates it server-side.

**Organization / Team / Project** — Sentry's hierarchy: org is the billing/quota/SSO boundary; teams own projects and receive alert routing; projects correspond to one deployable service with its own DSN(s), alert rules, and grouping config.

**p95 latency** — The 95th-percentile transaction duration; a standard tail-latency SLI.

**Parent sampling decision (`parentSampled`)** — The upstream service's sample/drop decision, read from the `sentry-trace` header; downstream `tracesSampler` should return it verbatim to avoid trace fragmentation.

**Performance monitoring** — Sentry's tracing capability (Waterfall views, latency distributions, Apdex); requires `tracesSampleRate > 0` or a `tracesSampler`.

**PII (Personally Identifiable Information)** — Data identifying an individual (name, email, IP, user ID); not attached by default unless `sendDefaultPii`/`dataCollection` opts in.

**Platform** — Language/framework identifier set automatically by the SDK, used to pick the right symbolicator and UI renderer.

**Quota** — Your plan's monthly billable-event budget across categories (errors, spans, replays, attachments); exhaustion drops new events until the next cycle.

**Rate limit** — A hard per-DSN-key or per-org cap on ingestion rate; triggers a 429 with `Retry-After`; dropped events are permanently lost, not queued.

**Relay** — Sentry's Rust-based ingest proxy; self-hostable for PII scrubbing and data residency. Modes: Managed (current default; fetches config from Sentry), Proxy (pass-through); Static mode was deprecated in Relay 25.9.0.

**Release / Release adoption / Release health** — Release: a version string tying events to a build, enabling source-map association (via Debug IDs), suspect commits, and health tracking. Adoption: % of session traffic on a release in the last 24h. Health: the aggregate of crash-free rates + adoption for a release.

**samplingContext** — The object passed to `tracesSampler`, carrying `name`, `attributes`, `parentSampled`, `parentSampleRate`.

**Scope** — The container of metadata (user, tags, context, breadcrumbs, fingerprint) merged into every outgoing event; hierarchical (global → isolation → current).

**SDK fingerprinting** — Setting `scope.fingerprint` in code; takes precedence over the default algorithm but is overridden by a matching server-side rule.

**Self-hosted Relay** — A Relay deployment on your own infrastructure, keeping PII within your network perimeter until scrubbed.

**sendDefaultPii / dataCollection** — Init options opting into automatic PII capture (IP, cookies, headers); off by default; `dataCollection` is the newer, finer-grained JS SDK replacement.

**sentry-cli** — Sentry's CLI for source-map upload, Debug ID injection, release/commit management — tasks that don't belong in the runtime SDK.

**sentry-trace header** — HTTP header (`traceId-spanId-sampled`) propagating trace identity and the head sampling decision across service boundaries.

**Sentry.init** — The SDK bootstrap call; must run before anything else patches-needing loads, with at minimum a DSN.

**Server-side fingerprint rule** — UI-configured (Project Settings → Issue Grouping → Fingerprint Rules) grouping override, evaluated post-ingest, no redeploy needed, first-match-wins, affects new events only.

**Session / Session status** — A tracked user-app interaction with a terminal status: `exited`, `crashed`, `errored`, or `abnormal`. Powers release health metrics.

**SLO (Service Level Objective)** — A target reliability percentage over a time window; Sentry has no built-in SLO feature — teams model it via metric alerts and dashboards.

**Source map** — JSON file mapping minified/transpiled output back to original source; requires upload + Debug ID pairing to resolve stack traces.

**Span** — A named, timed unit of work within a trace, nested by parent-child relationship; the root span is historically called a "transaction."

**Spike protection** — Automatic, reactive dynamic throttle activating when event volume anomalously spikes above a rolling baseline; a backstop, not a substitute for proactive rate limits.

**Suspect commits** — Feature identifying the commit(s) most likely responsible for an error, based on stack-trace files vs. commits associated with a release.

**Tag / Tag cardinality** — Indexed, searchable key-value pair; keep cardinality low (a handful of values) — high-cardinality values (order IDs, UUIDs) belong in context instead.

**tracesSampleRate / tracesSampler** — Mutually exclusive sampling controls: a uniform float, or a function returning a per-transaction rate from `samplingContext`; the sampler always wins if both are set.

**Trace / Trace propagation / tracePropagationTargets** — Trace: the full tree of spans for one request, sharing a trace ID. Propagation: forwarding trace context via headers across service boundaries. `tracePropagationTargets`: the allowlist of origins that receive those headers.

**Transaction** — The root span of a trace, representing one complete unit of work (page load, API request, background job); unified with the general span model in SDK v8+.

**Unhandled exception** — An error reaching the top of the call stack uncaught; captured automatically by the SDK's global error hooks.

**Warning / Critical threshold** — The two independently configurable severity levels in a metric alert; warning is informational, critical pages.

**Waterfall view** — The Gantt-chart-style visualization of a trace's spans, indented by parent-child depth, used to locate the bottleneck.

**withScope** — Creates a temporary scope for one capture call only, discarded after the callback returns; the correct tool for enrichment that must not persist.
