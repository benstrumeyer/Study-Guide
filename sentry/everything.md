Sentry. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/high-level-lesson.md)
5. [First Event And The Mental Model](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L01-first-event-and-the-mental-model.md)
6. [Breadcrumbs Context And Scope](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L02-breadcrumbs-context-and-scope.md)
7. [Grouping And Fingerprinting](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L03-grouping-and-fingerprinting.md)
8. [Releases Source Maps Debug Ids](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L04-releases-source-maps-debug-ids.md)
9. [Release Health And Crash Free](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L05-release-health-and-crash-free.md)
10. [Performance Tracing And Spans](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L06-performance-tracing-and-spans.md)
11. [Sampling Strategy](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L07-sampling-strategy.md)
12. [Alerting That Pages Only On Signal](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L08-alerting-that-pages-only-on-signal.md)
13. [Quota Noise And Pii](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L09-quota-noise-and-pii.md)
14. [Observability Architecture At Scale](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/lessons/L10-observability-architecture-at-scale.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/sentry/dictionary.md)


Part 1. Index.

Sentry, Error & Performance Monitoring.
From "I see errors in a dashboard" to "I instrument apps for actionable error and performance signal."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: first event and the mental model
L02: breadcrumbs context and scope
L03: grouping and fingerprinting
L04: releases source maps debug ids
L05: release health and crash free
L06: performance tracing and spans
L07: sampling strategy
L08: alerting that pages only on signal
L09: quota noise and pii
L10: observability architecture at scale


Part 2. Rubric.

Sentry, Error & Performance Monitoring.

Self Assessment Rubric (1, 10).

Sentry spans two distinct domains, error monitoring (capturing, grouping, and triaging exceptions) and performance monitoring (tracing latency through your system). The early rungs are almost entirely about errors; performance enters at rung 6 and the two converge by rung 10 into a coherent observability strategy. Score yourself honestly: the rungs compound, and a gap at rung 3 quietly undermines everything above it.
Factual note: Sentry's SDK APIs, grouping algorithm versions, quota mechanics, and pricing change regularly. Specific version identifiers and exact numeric limits are noted qualitatively here with a "check current docs" callout. Always verify against docs.sentry.io before relying on exact figures.

Rubric.

Sources verified against docs.sentry.io, grouping algorithm, debug IDs, tracing, sampling, quotas, spike protection, PII scrubbing, and alerting, June 2026. Exact version strings, quota limits, and pricing figures change; always confirm with current documentation before acting on specific numbers.


Part 3. Concepts.

Sentry, Error & Performance Monitoring: CONCEPTS Ladder.

Sentry is an application monitoring platform that captures errors, performance data, and session health from your running code and surfaces them as actionable issues. It is not a log aggregator, a metrics time series database, or an APM you drop in at the infrastructure layer, it is SDK first and developer facing. This ladder climbs from wiring up your first captured exception all the way to designing a coherent observability strategy across an entire fleet of services.
Beginner Your First Captured Event and the Sentry Mental Model.

Cluster: What Sentry is and is not; the ingestion path from your code to the Issues dashboard; the DSN as the project's address; events vs. issues; installing the SDK and calling Sentry.init; the difference between an automatically captured unhandled exception and a manual Sentry.captureException / Sentry.captureMessage.

Every SDK call eventually produces an event, a JSON envelope containing the error, stack trace, platform info, and whatever metadata you attach. Sentry's server deduplicates events into issues using a grouping algorithm; one issue represents many occurrences of logically the same problem. The DSN (Data Source Name) is the URL shaped credential that tells the SDK which Sentry project to route events to; losing it or using the wrong one is the first thing to check when events go missing. Unhandled exceptions are captured automatically by the SDK's global error hook; caught exceptions you want to track must be forwarded explicitly with captureException, and arbitrary messages with captureMessage.

Handle: Install the SDK in a small app, wire up the DSN via Sentry.init, deliberately throw an uncaught error, and watch it land as an Issue. Then manually capture a caught exception so you can articulate, in one sentence, the difference between an event and an issue.

The DSN itself is just a URL shaped credential, nothing more mysterious than this:
Novice Breadcrumbs, Context, and the Scope That Travels With an Error.

Cluster: Breadcrumbs as the trail of events leading up to a crash; the scope as the bag of metadata attached to outgoing events; setUser, setTag, setContext, setExtra; tags (indexed, searchable, filterable) vs. context (rich but not indexed); configureScope and withScope for global vs. local enrichment; environment and release as first class scope fields.

The scope is an implicit container that travels alongside every event the SDK emits; anything you write to it, user identity, custom tags, context objects, appears on every subsequent event until you clear or fork the scope. Breadcrumbs are the chronological trail of actions and state changes Sentry records leading up to a crash; the SDK auto captures many (navigation events, XHR calls, console calls depending on SDK config), and you can add manual ones at important steps. Tags are the power tool: they are indexed and filterable in the Issues UI, so choose them for fields you will actually search on (e.g., plan, region, feature flag). Use withScope when you want enrichment that applies to a single capture call only, so it does not bleed into other events on the global scope.

Handle: Take a reproduced error and enrich it so the issue page answers "who, where, and what just happened" without opening the codebase: attach a user with setUser, add two searchable tags, drop a context object, and add a manual breadcrumb at a key step.
Novice Grouping and Fingerprinting: One Issue or a Thousand.

Cluster: The default grouping algorithm (stack trace becomes exception type becomes message); new projects ship the latest algorithm version (currently, verify in project settings, older projects may still use ); why nearly identical errors split or unrelated ones merge; SDK side fingerprint field including variables; server side fingerprint rules applied after ingest with no redeploy required; first matching rule wins ordering; rules apply to new events only, not retroactively; AI assisted grouping as an additional layer.

Sentry groups events by computing a fingerprint, a hash derived from the stack trace frames, exception type, and message. When two events share a fingerprint, they land in the same issue; diverge on any significant frame and they split. You can override this in two places: in the SDK by setting an event's fingerprint array (mix literal strings and to extend rather than replace the default), or in the Sentry UI under Project Settings becomes Issue Grouping becomes Fingerprint Rules using glob based matchers against error type, message, or URL, no redeploy needed. A critical nuance: rules only affect new incoming events; existing issues do not retroactively regroup, which is why a rule that looks correct still leaves the old giant issue untouched until you manually merge or unmerge.

Handle: Find a noisy issue that should be many (or many that should be one), fix it two ways, an SDK side fingerprint for one case and a server side fingerprint rule for another, then explain in a comment why the pre existing issue did not retroactively regroup.

A fingerprint is just a list of strings; the special token refines rather than replaces the default:
Intermediate Releases, Source Maps, and Debug IDs.

Cluster: Releases as version identifiers that tie events to a build; why minified/transpiled production stack traces are unreadable without source maps; Debug IDs as the modern, deterministic link between a built file and its source map (preferred over fragile release name matching); uploading via or bundler plugins (Webpack, Vite, Rollup, esbuild); injecting and uploading in CI/CD; associating commits for suspect commit attribution.

When you ship minified JavaScript (or any transpiled language), stack traces in Sentry point to mangled one liner output, useless for debugging. Source maps translate those positions back to original source lines, but only if Sentry can match the right map to the right build artifact. The modern approach is Debug IDs: Sentry's bundler plugins (or ) inject a unique comment into each output file and embed the same UUID into the corresponding source map; Sentry's ingest layer uses that UUID to make a deterministic match with zero reliance on release names or URL paths. You must inject and upload before deploying, events from files without injected Debug IDs will have unresolvable stack traces. Associating commits with a release unlocks suspect commit attribution (Sentry highlights the commits most likely responsible for a regression).

Handle: Take a minified production build with an unreadable stack trace, add the bundler plugin or source map upload step with Debug IDs in your CI, deploy, and produce an error whose stack trace resolves to your original source lines.
Intermediate Release Health: Crash Free Sessions and Adoption.

Cluster: Sessions vs. errors; crash free sessions and crash free users as health KPIs; what a session is and how the SDK reports it; release adoption and comparing a new release against the previous one; using environment to separate prod from staging; tying release health into deploy decisions and rollback signals.

A session is a single interaction between a user and the application, it begins when the app starts (or a user signs in, depending on SDK config) and ends when it terminates, times out, or crashes. Sessions are reported separately from error events, giving Sentry a denominator: crash free session rate = sessions that ended without a crash ÷ total sessions. Most SDKs track sessions automatically once you configure a release. The Release Health view lets you compare crash free rates across release versions side by side; a new deploy that drops your crash free rate below your threshold is a data driven rollback signal. Use the environment tag consistently (production, staging) so health metrics from internal testing do not contaminate your production baseline.

Handle: Tag two deploys with distinct release strings, drive sessions through both, and read the Release Health view to state, with the crash free sessions percentage, whether the newer release is healthier than its predecessor.
Advanced Performance Tracing: Transactions, Spans, and Distributed Traces.

Cluster: Tracing vs. error monitoring; transactions as the root unit and spans as nested timed operations; the trace as a tree spanning services; enabling tracing in the SDK; automatic instrumentation (HTTP, DB, framework middleware) vs. custom spans; trace propagation headers ( / baggage) that stitch a frontend request to its backend work; reading a waterfall to find where the latency actually is.

Tracing records where time goes, not just what broke. A transaction is the root span representing one meaningful unit of work (a page load, an API request, a background job); child spans represent nested operations within it (a SQL query, a cache lookup, a downstream HTTP call). When a frontend browser starts a transaction and makes a fetch to your API, the SDK injects two HTTP headers, (carrying the trace ID, parent span ID, and sampling flag) and baggage (carrying the Dynamic Sampling Context), so the backend SDK can continue the same trace rather than starting a new one. The resulting waterfall in Sentry's Trace Explorer shows all spans from all services in chronological order; a wide bar that starts late is where you go first. Custom spans let you wrap any operation you care about that isn't auto instrumented.

Handle: Enable tracing on a frontend + backend pair, propagate the trace across the network boundary, add one custom span around a slow operation, and read the resulting waterfall to name the single span responsible for most of a request's latency.
Advanced Sampling Strategy: tracesSampleRate vs. tracesSampler.

Cluster: Why 100% trace sampling is unaffordable at volume; tracesSampleRate as a uniform 0, 1 rate; tracesSampler as a function returning a per transaction rate from samplingContext (transaction name, request attributes, parent decision); the two being mutually exclusive, tracesSampler takes precedence; inheriting the parent sampling decision to keep distributed traces whole; Relay side dynamic sampling that retains interesting traces; deciding what to over and under sample.

At any meaningful scale you cannot afford to record every trace: the quota cost and storage would be prohibitive. tracesSampleRate is the blunt instrument, a single float applied uniformly to all transactions. tracesSampler is the scalpel: a function you provide that receives a samplingContext object (containing the transaction name, parent sampling decision, and request attributes) and returns a rate between 0 and 1. The two options are mutually exclusive; if both are set, tracesSampler wins. The critical correctness rule is parent decision inheritance: if an upstream service already decided to sample (or drop) a trace, your tracesSampler must honor that decision and return the same value, otherwise distributed traces arrive at Sentry with missing spans. Common strategy: near zero for high volume noise routes (health checks, static asset requests), high rates for business critical paths (checkout, auth), and 100% for anything that previously errored.

Handle: Replace a flat tracesSampleRate with a tracesSampler that down samples a noisy health check route to near zero while keeping checkout path transactions at a high rate, and verify the parent decision is honored so cross service traces stay intact.

The object your tracesSampler function receives looks roughly like this:
Expert Alerting That Pages Only on Real Signal.

Cluster: Issue alerts (a specific issue matched conditions: new, regressed, frequency threshold) vs. metric alerts (an aggregate metric crossed a threshold over a time window, error rate, p95 latency, failure rate, affected users); warning vs. critical thresholds; filtering alert rules by tag, environment, and release; routing to the right channel or team (Slack, PagerDuty, OpsGenie, email, MS Teams); resolution and regression notifications; designing for low false positive rate so alerts stay trusted.

Issue alerts fire when a specific issue instance crosses a condition, it's new, it has regressed from resolved, or it's occurring more than N times in a window. Metric alerts fire when an aggregate signal crosses a threshold over a configured time window: error rate in a project, p95 transaction duration, failure rate, or number of impacted users. Metric alerts support two thresholds, warning (early signal) and critical (page worthy), so you get a gradient rather than a binary. Filtering rules to is non negotiable; without it, a test run or a staging deploy will wake someone at 3am. Routing is explicit: each alert rule names which notification action fires (Slack channel, PagerDuty service, OpsGenie integration, email); get this wrong and the right on call engineer never hears about it. Resolution notifications tell the team when the metric drops back below the warning threshold, essential for closing the loop without manual checking.

Handle: Build one issue alert (page on a brand new high frequency error in prod only) and one metric alert (warn then critical as error rate or p95 crosses thresholds), route each to the appropriate destination, and justify in comments why neither will fire on routine noise.
Expert Quotas, Noise Control, and PII Scrubbing.

Cluster: The ingestion pipeline order and where events get dropped, inbound filters (server side, pre quota, free), rate limits as hard per DSN key caps, spike protection's automatic dynamic throttle, Relay side dynamic sampling; quota as the budget you defend; PII responsibility, beforeSend / beforeSendTransaction to scrub in the SDK before data leaves your network; server side data scrubbing applied at ingest; advanced data scrubbing with custom regex for partial redaction; self hosted Relay as a scrubbing proxy; sendDefaultPii implications. (Exact quota tiers and pricing drift, check current docs.)

Events travel through a gauntlet before they count against your quota. Inbound filters (browser extension errors, localhost errors, known bots) are applied server side before quota and are free. Rate limits are hard caps you set per DSN key, events above the limit are dropped. Spike protection is an automatic dynamic throttle that kicks in when event volume spikes anomalously, recalculating thresholds hourly; it exists to prevent a single bad deploy from burning your monthly quota in an hour. Relay adds a dynamic sampling layer that can selectively retain "interesting" traces even under volume pressure. On the PII side: beforeSend (errors) and beforeSendTransaction (performance) are SDK side hooks that run before data leaves your network, the right place to scrub or drop anything sensitive. Server side data scrubbing and advanced scrubbing rules apply regex patterns at ingest, but data has already left your server by then; for strict compliance, scrub at the SDK or deploy a self hosted Relay as a proxy that scrubs before forwarding. opts in to automatic capture of IP addresses, cookies, and request headers, leave it false unless you have explicit consent and retention policies in place.

Handle: Audit a project for noise and leakage: add an inbound filter and a rate limit to kill a known junk source, confirm spike protection is enabled, and add a beforeSend scrubber plus a server side scrubbing rule so a known PII field never persists. State which drops are free (pre quota) and which consume quota.
Master Designing Observability Across a Fleet of Services.

Cluster: Org / team / project topology and naming conventions at scale; a shared SDK init / instrumentation library so every service reports release, environment, and standard tags consistently; end to end distributed tracing with coherent sampling budgets; ownership routing and alert governance so the right team gets paged; SLO style metric alerts tied to user facing reliability; data residency and PII policy enforced fleet wide (server side scrubbing + Relay); cost governance across projects; turning aggregate signal into prioritized engineering action.

At fleet scale, the biggest failure mode is not a missing integration, it's inconsistency: one service tags, another uses, a third omits it entirely, and your cross project queries return garbage. The solution is a shared instrumentation wrapper (an internal library or SDK init module) that every service imports; it enforces the standard release, environment, and taxonomy tags, sets a sane tracesSampler baseline, and wires up beforeSend with your org's PII rules. Project/team topology in Sentry should mirror your ownership model, one Sentry project per deployable service, teams mapped to on call rotations, alert rules owned by those teams. Distributed tracing across the fleet requires a global sampling budget: decide the baseline rate at the edge (or in Relay), honor parent decisions downstream, and reserve a higher rate for user facing critical paths. A mature org runs SLO style metric alerts (error rate or latency thresholds tied to user facing reliability targets) that trigger the incident process, not raw volume counts that fire on every deploy. Fleet wide PII policy is best enforced via a self hosted Relay cluster that scrubs before forwarding, so compliance is structural rather than a per service checklist.

Handle: Produce an observability architecture doc for a multi service system covering: project/team layout, a standardized instrumentation wrapper, a global sampling and quota budget, fleet wide PII policy (SDK scrubbing + Relay), alert routing and triage runbook, defensible to a skeptical staff engineer reviewing it before a compliance audit.


Part 4. High Level Lesson.

Sentry, Error & Performance Monitoring: The Complete Mental Model.

Sentry is a hosted application monitoring platform, SDK first and developer facing. It is not a log aggregator, not a metrics time series database, and not an infrastructure layer APM you bolt on from outside, you install an SDK inside your running code, and that SDK watches your application from within. It does two related but distinct jobs: error monitoring (capturing, grouping, and triaging exceptions) and performance monitoring (tracing where time goes through a distributed system). The first eight levels of this lesson are mostly about errors; performance enters at level 6 and the two threads converge by level 10 into a single coherent observability strategy for an entire fleet of services.

By the end of this lesson you will be able to: get your first error into Sentry and understand the pipeline that got it there; enrich every error with the story of what led up to it; control exactly how errors are grouped into issues; make production stack traces readable; use session data to judge whether a release is healthy; trace latency across a whole distributed request; sample traces intelligently instead of either drowning in data or flying blind; build alerts that page only on real signal; defend your quota and your users' privacy; and design the whole thing as an organizational system rather than fifty independent calls.

How to use this lesson: it is arranged as ten levels, each building on the concepts before it, read in order the first time. Each level names its cluster of concepts, teaches them together as connected material, and ends with a "Prove it" hands on artifact you could actually go build. Ask me to go deeper on any concept, quiz you, or role play a "what would you check first" debugging scenario at any level.

The 10 Level Map.

Level 1, Beginner Your First Captured Event and the Sentry Mental Model.

Concepts: what Sentry is/isn't; the ingestion pipeline from code to Issues dashboard; the DSN as project address; events vs. issues; installing the SDK and Sentry.init; automatic vs. manual capture (captureException / captureMessage).

Teaching

Think of Sentry as a hotel's front desk plus work order system plus maintenance log, combined. Something breaks in your application, a thrown exception, a network failure, a deliberate "this shouldn't happen" log line, and your app files a report. Sentry's front desk recognizes that the third instance of the same underlying problem this week is the same work order as the first two, and staples them together rather than opening a new ticket every time. The twist versus a real hotel: you don't rely on guests to complain. The SDK you install is an invisible concierge standing behind every door, automatically noticing breakage and filing the report for you. You can also file reports yourself.

That's the whole mental model: events flow in, get grouped into issues, you investigate the issues. Everything else in Sentry is built on top of it.

Mechanically, when you call, several things happen in sequence. First, the SDK wires itself into the runtime, attaching to window.onerror / window.onunhandledrejection in browsers, or / in Node, before you've written a line of your own code. This is how "automatic" capture works: the SDK is already listening. Second, when an error is caught (automatically, or via your explicit call), the SDK builds a structured JSON event: exception type, message, full stack trace, platform/SDK metadata, whatever context you've attached, a timestamp, and a unique event UUID. Third, the event is serialized and POSTed over HTTPS to an endpoint derived from your DSN. The transport layer buffers and retries so a brief network hiccup doesn't lose the event; browsers also have a sendBeacon fallback for events fired right before page unload. Fourth, Sentry's ingestion layer, Relay, receives, validates, and applies server side filters (rate limits, inbound filters) before forwarding eligible events downstream; the event is persisted at this point, so it survives even if later processing is slow. Fifth, Sentry computes a fingerprint for the event, by default derived from stack trace, exception type, and message, and groups it into an Issue: a new issue if the fingerprint is new, or an increment to an existing issue's count if it matches. Sixth, the Issue appears on your dashboard and any configured alerts evaluate.

The DSN (Data Source Name) looks like a URL. It encodes a public key (not secret, safe to ship client side), an org ID, and a project ID. One project gets one DSN; a frontend and a backend typically get separate projects and separate DSNs so their errors don't mix. Without a valid DSN, the SDK silently discards all events, no error, no warning to your users, just silence. This is the single most common "why don't I see anything" trap.

The event vs. issue distinction, precisely: an event is a single, immutable occurrence with its own UUID, the raw incident report. An issue is the grouping: it has a title, a status (unresolved/resolved/ignored), an assignee, first seen/last seen timestamps, and an event count, the work order folder that collects all reports about the same underlying problem. One sentence: an event is the raw incident report; an issue is the folder that collects all reports about the same problem.

Automatic capture fires when an exception propagates uncaught to the top of the call stack and the SDK's global handler intercepts it, the error still crashes, the event is sent instead of propagating cleanly. Manual capture is you calling inside a catch block, this sends the event in addition to whatever recovery you've written; captureException never suppresses or re throws, it only reports. reports a non exception condition (a business logic anomaly, a sentinel checkpoint) with a severity level of fatal/error/warning/info/debug.

A distinct credential type worth knowing now: the DSN authenticates the SDK for sending events; a separate Sentry Auth Token authenticates CLI/API calls for management tasks like uploading source maps (level 4), never confuse the two, and never put an auth token in client side code.

Prove it: Install the SDK in a small app, wire up the DSN via Sentry.init, deliberately throw an uncaught error and watch it land as an Issue. Then wrap a caught exception in captureException and fire a captureMessage, and state in one sentence the difference between an event and an issue.

Level 2, Novice Breadcrumbs, Context, and the Scope That Travels With an Error.

Concepts: the scope as metadata container; setUser, setTag, setContext, setExtra; tags (indexed/searchable) vs. context (rich/unindexed); configureScope/withScope for global vs. local enrichment; environment and release as first class scope fields; breadcrumbs.

Teaching

A raw stack trace tells you what broke, not who was affected or what led up to it. The mechanism that fixes this is the scope, an implicit container of metadata that Sentry merges into every outgoing event. You fill it; Sentry reads it at capture time.

The SDK maintains a hierarchy of scopes that merge in order: global scope (set once at startup, release, environment, server name), isolation scope (tied to one request in a server, or one page view in a browser, prevents user A's data bleeding into user B's event), and current scope (the narrowest, created temporarily by withScope for one off enrichment). Top level convenience methods (, setTag, setContext, addBreadcrumb) write to the isolation scope by default, almost always what you want, since it's session scoped rather than process lifetime scoped.

setUser accepts id, email, username, ip address (set to to infer). Call on logout to avoid misattributing a new session's errors to the previous user, a classic SPA bug.

setTag attaches indexed, searchable key value string pairs. This indexing is the whole point: tags power issue list filtering, alert rule conditions, and per issue distribution histograms ("this crash occurs on 94% of the time"). Because tags are indexed, cardinality matters: keep tag values to a small bounded set (plan names, regions, feature flag states), never unique identifiers like order IDs or UUIDs, which bloat the index and provide zero filtering value. Put unique identifiers in context instead.

attaches an arbitrary JSON blob under a named, collapsible panel on the issue page. It is not indexed or searchable, purely for human reading once you're already inside an issue. Good candidates: a cart snapshot, a payment provider's response body, an account object. Calling setContext twice with the same name replaces the whole object, there's no deep merge, so assemble the object fully before setting it once.

Breadcrumbs are the chronological trail leading up to a crash, stored in a fixed size ring buffer (roughly 100 entries by default, check current docs), when full, the oldest entry drops. Many are auto captured: DOM clicks, XHR/fetch calls, console calls, navigation events in browsers; HTTP requests and console calls in Node. You add manual ones for business logic steps the SDK can't infer, using exactly six valid keys, type, category, message, level, timestamp, data. Any other top level key you add is silently dropped at ingest; put extra fields inside data.

creates a temporary current scope, runs your callback, then discards it, the correct tool when enrichment should apply to exactly one capture call and not bleed into subsequent events (e.g., tagging each item's error inside a loop over many items without the tag persisting to the next iteration). The classic mistake is inverted: wrapping setUser inside withScope when you meant it to persist for the whole session, the user vanishes the instant the callback returns, and all subsequent auto captured errors lose that attribution. Rule of thumb: top level calls for session level data that should persist; withScope for single capture only enrichment. The older configureScope API still works but is deprecated in favor of direct top level calls.

environment and release are first class scope fields, typically set once at Sentry.init time rather than per event, because they describe the runtime context rather than a single user's session. environment (production/staging/etc.) partitions everything in the Sentry UI, issues, alerts, performance data, so a staging deploy never contaminates your production view. release links events to a specific code version, unlocking regression detection and (as covered at level 4) suspect commit attribution.

A parallel pitfall worth internalizing now, because it recurs at level 9: never log PII (SSNs, card numbers, passwords) into any context field, Sentry is a third party service, and once data is there it's hard to purge.

Prove it: Take a reproduced error and enrich it so the issue page answers "who, where, and what just happened" without opening the codebase, attach a user with setUser, add two searchable tags, drop a context object, and add a manual breadcrumb at a key step.

Level 3, Novice Grouping and Fingerprinting: One Issue or a Thousand.

Concepts: default grouping algorithm (stack trace becomes exception type becomes message, versioned e.g. ); why near identical errors split or unrelated ones merge; SDK side fingerprint with; server side fingerprint rules (no redeploy, first match wins); retroactivity (rules apply to new events only); AI assisted grouping as an additional layer.

Teaching

Grouping is the single biggest lever you have over your project's noise level, and it is entirely controllable. The mechanism: every event gets a fingerprint, a list of strings. Events with identical fingerprint lists land in the same issue; events differing on any string split into different issues. Everything about grouping reduces to: what strings end up in this event's fingerprint?

The default algorithm (versioned, current default for new projects is, older projects may run; check Project Settings becomes Issue Grouping) inspects the event in strict priority order, stopping at the first signal found: (1) an SDK supplied fingerprint wins immediately; (2) server side fingerprint rules, applied post ingest; (3) chained exceptions, each processed individually then combined; (4) the crashing thread's significant (non library) stack frames hashed with the exception type, this is the dominant case for most errors; (5) template errors grouped by file+line; (6) CSP/security reports grouped by type and blocked URI; (7) when no stack trace exists at all, a normalized message with variable looking tokens (numbers, UUIDs) collapsed out.

Step 4 explains the two classic failure modes. Under grouping: the same logical problem thrown from a dozen call sites produces a dozen issues because the stack frames differ, even though the message is identical. Over grouping: a catch all exception handler that always re raises from the same line merges genuinely different problems (a DB failure, a rate limit, a missing config key) into one issue, because the stack trace always points at the same catch block. Both degrade signal, in opposite directions.

You control fingerprinting in two places. SDK side, you set, a list of strings you fully control. The token expands to whatever the default algorithm would have produced, letting you refine rather than replace: fully overrides (all payment errors become one issue regardless of stack trace), while adds a dimension while preserving natural stack based separation. Use SDK fingerprints when you need runtime context (the actual exception object, request data) to decide the grouping, e.g., fingerprinting a catch all middleware handler on so a DatabaseError and a ValidationError caught in the same place still split.

Server side fingerprint rules live in Project Settings becomes Issue Grouping becomes Fingerprint Rules, syntax, using matchers like error.type, message, logger, path, function, url, tag with glob wildcards. First matching rule wins, order matters, put specific rules above broad ones, or a catch all like will shadow everything below it. No redeploy needed; use these for pattern matchable cases that don't need code level context (e.g., collapsing six scattered issues from six call sites into one).

The single most common misconception: neither SDK fingerprints nor server side rules regroup existing issues, ever. They only affect events arriving after the change is saved. A noisy issue with 5,000 accumulated events will not retroactively split or merge; it simply stops growing while new events route correctly, and it sits there until it ages out of retention. You can manually merge or unmerge issues in the UI as a one time surgical fix, but that's not a rule, future events still follow whatever rule you wrote regardless.

One more layering rule: if both an SDK fingerprint and a matching server side rule exist for the same event, the server side rule wins. Pick one layer per case; don't fight yourself across both.

AI assisted grouping (branded Seer) is a transformer embedding layer on top of fingerprinting, available since early 2025, it compares new events against existing issue embeddings and merges semantically similar ones even when raw fingerprints differ. It's a catch net, not a replacement: explicit SDK fingerprints and server side rules always take priority over AI suggestions, and it only acts on new events, never retroactively splitting an existing fingerprint based group.

Prove it: Find a noisy issue that should be many (or many that should be one). Fix one case with an SDK side fingerprint, the other with a server side fingerprint rule, then explain in a comment why the pre existing issue did not retroactively regroup.

Level 4, Intermediate Releases, Source Maps, and Debug IDs.

Concepts: releases as version identifiers; why minified/transpiled stack traces are unreadable; Debug IDs as the modern deterministic link (vs. fragile release name/URL matching); uploading via or bundler plugins; CI/CD integration; commit association for suspect commit attribution.

Teaching

A production JavaScript bundle scrambles your source the way a library would if every book's chapters were reordered and every character renamed to a three letter code, Sentry faithfully captures the error, but the stack trace reads and tells you nothing. Source maps are the Rosetta Stone: a JSON file recording the exact character by character correspondence between minified output and original source, letting Sentry reverse the transformation and show instead.

The hard part was never generating source maps, it's pairing the right map with the right deployed file. The old approach matched by release name + URL path: you tagged uploaded maps with a release string and the exact serving URL, and Sentry matched incoming stack frame URLs against stored artifact URLs. This broke constantly, CDN URL changes, publicPath drift, inconsistent release values across SDK init and upload, and failed silently, showing the minified trace with no error to alert you.

The modern approach is Debug IDs: a bundler plugin (or ) generates a globally unique, deterministic UUID per output file during the build, injects it as a comment  into the bundle, and writes the same UUID into the source map's top level debugId field. When an error fires, the SDK reads the comment from the loaded script and includes the Debug ID in the event payload; Sentry looks up its artifact store by that ID, an exact, unambiguous match with zero dependency on URLs or release name synchronization. Sentry stores uploaded maps as Artifact Bundles (zip archives keyed by Debug ID), retained roughly as long as the IDs are actively processing events (expiry window varies by plan, verify current docs).

Releases don't disappear with Debug IDs, they do a different job now. They're required for Release Health (level 5: crash free rates need a version to compare) and for suspect commit attribution: when you associate commits with a release (via or the plugin's ), Sentry diffs the changed files against the stack trace files to surface the commit most likely responsible for a regression, one of the most practically valuable features once wired up. Debug IDs and releases are complementary, not alternatives: Debug IDs solve pairing, releases solve version context.

The build pipeline, concretely: configure your bundler to emit source maps ( in Vite, in webpack, avoid inline maps in production), add the Sentry bundler plugin (, etc., must be positioned last among plugins, or a later plugin may regenerate the bundle without the injected comment), pass org/project/authToken via environment variables (never hardcode, the token is a secret), and initialize the runtime SDK with a release string that matches exactly what the build time plugin used. In CI, use on checkout, a shallow clone breaks, which needs full git history to find the commit range since the previous release. For pipelines without a bundler plugin (bare tsc, legacy builds), the manual path is three steps: (mutates the actual files, must run before deploy), and optionally / / to complete the release record.

Once uploaded, either configure filesToDeleteAfterUpload in the plugin or block requests at your CDN, Sentry already has the maps; the public internet doesn't need them, since they expose your original source.

Prove it: Take a minified production build with an unreadable stack trace, wire the bundler plugin (or ) with Debug ID injection into CI, deploy, and produce an error whose stack trace resolves to your original source lines.

Level 5, Intermediate Release Health: Crash Free Sessions and Adoption.

Concepts: sessions vs. errors; crash free sessions/users as health KPIs; what a session is and how the SDK reports it; release adoption; environment separating prod from staging; release health as deploy gate/rollback signal.

Teaching

"We got 40 errors on the v1.2 deploy" tells you nothing without a denominator, like reporting five restaurant complaints without knowing whether you served eight tables or five hundred. Release health supplies that denominator by tracking sessions: single continuous interactions between one user and your app, bounded by a start and a terminal status. Every session carries a start timestamp, a link to the current release and environment, an optional distinct user ID, and one of four terminal statuses: exited (clean), crashed (unhandled fatal error terminated it), errored (had a handled/unhandled error but didn't terminate), or abnormal (unknown fate, OOM kill, battery death, force quit).

From this: crash free sessions rate = (sessions NOT crashed) ÷ (total sessions) no 100. Crash free users rate = (distinct users with zero crashes) ÷ (distinct users with any session) no 100, requires setUser to be wired so Sentry can dedupe by identity. Critically, errored sessions do not count against the crash free rate the way a hard crashed status does, they're tracked separately in the UI, so a healthy looking crash free number can coexist with real user pain from handled errors; check the Issues view too.

Most SDKs handle session lifecycle automatically once release is set, but the mechanism differs by platform: browsers use the BrowserSession integration (session per page load, resumed if the user returns within 30 seconds); Node's httpIntegration creates one session per incoming HTTP request (disable via ); mobile SDKs track app foreground periods; desktop/.NET/Python use. Sessions are batched into aggregates and flushed periodically, you generally don't call a session API directly.

A release is just a version string Sentry creates a Release record for the first time it sees. Release adoption shows what fraction of your total session traffic in the last 24 hours is running a given release, useful for watching a phased rollout spread (or stall). The Releases list surfaces adoption %, crash free sessions, crash free users, new issues introduced, regressed issues, and total sessions per release; the Release Detail view adds a time series and a side by side comparison to the previous release.

environment is the load bearing filter here: without consistent tagging, a staging deploy with intentional error injection tanks your "production" crash free number, or an untagged deploy defaults to an empty string environment that pollutes your baseline. Filter to production exclusively for deploy gating decisions.

The practical deploy gate workflow: before promoting a canary or percentage rollout, compare the new release's crash free rate to the previous release's, in the same environment, at a similar adoption level or elapsed time (comparing a 2 week old release with 500K sessions to a 2 hour old release with 800 sessions is not a fair comparison, wait for statistical confidence, several hundred sessions minimum). A meaningfully lower crash free rate (rule of thumb: more than 0.5, 1 percentage point, with real volume behind it) is a rollback signal; equal or better plus healthy adoption is a promote signal. Crash rate monitors (under Monitors & Alerts, formalized at level 8) automate this so you don't have to eyeball a dashboard.

Session data is not retroactive, the same retroactivity limit as fingerprinting at level 3. If you add release to an existing app, historical events show "unknown release" and crash free history starts from today; you cannot backfill.

Prove it: Tag two deploys with distinct release strings, drive real sessions through both, and read the Release Health view to state, with the actual crash free sessions percentage, whether the newer release is healthier than its predecessor.

Level 6, Advanced Performance Tracing: Transactions, Spans, and Distributed Traces.

Concepts: tracing vs. error monitoring; transactions (root span) and spans (nested timed operations); the trace as a cross service tree; enabling tracing; automatic vs. custom spans; trace propagation headers ( / baggage); reading a waterfall.

Teaching

Error monitoring tells you that something broke. Tracing tells you where time went, the difference between reviewing an incident report and having a stopwatch on every person in the chain. A trace is that stopwatch record for one request as it crosses every service: a tree of timed operations. The root of the tree is the transaction (in Sentry's v8+ SDK, unified conceptually with spans as the "root span"), one complete unit of work from the user's perspective: a page load, an HTTP request, a background job. Every other node is a span: a named, timed chunk of work with start/end timestamps and attributes, nesting by parent child work relationship, not by service, a frontend page load span can have a child HTTP request span, which has a child server middleware span, which has a child DB query span, regardless of which service each one runs in.

Sampling happens at the root: tracesSampleRate decides what fraction of root spans get recorded, and child spans are only captured when their root is sampled, you cannot independently sample a child.

Automatic instrumentation covers the common case with zero manual code: auto creates root spans for page loads/navigation and child spans for fetch/XHR calls; Node's httpIntegration, expressIntegration, and ORM integrations (Prisma, Postgres) cover incoming HTTP, outgoing HTTP, DB queries, and middleware. Custom spans, via, cover what auto instrumentation misses, a third party API call, an expensive computation, a cache lookup. The callback pattern is deliberate: the span starts when startSpan is called and ends automatically when the callback returns or throws, so you can never forget to close it (this replaced the old v7 startTransaction / manual API, which has been removed in v8). The SDK maintains an implicit "active span" on the current async context (via AsyncLocalStorage in Node), so a span you start inside an await chain is automatically parented correctly without you threading references manually.

Trace propagation is what stitches a browser request to its backend work into one tree. The browser SDK injects two headers on outgoing fetch calls: (format, carries trace identity and the head sampling decision) and baggage (carries the Dynamic Sampling Context, environment, release, sample rate, per the W3C Baggage spec, for consistent downstream sampling). The receiving server SDK reads these automatically and creates its root span as a child of the browser span, both sides now share a trace ID and appear in one waterfall. This only happens for origins listed in tracePropagationTargets; leaving it too broad injects trace headers onto third party requests, leaking trace IDs and triggering CORS failures; leaving it unset means your own API calls aren't connected at all, and the waterfall silently splits into two disconnected traces.

The waterfall view renders every span as a horizontal bar on a shared time axis, indented by parent child depth, read it like a Gantt chart. Horizontal position is start time relative to trace start; bar width is duration; nesting depth is the parent child relationship; gaps between siblings are uninstrumented idle time; overlapping siblings mean parallel work (a win), while sequential siblings that could run in parallel are an easy optimization target. The diagnostic method: find the root span's total duration, identify the widest direct child (usually 80%+ of the total), descend into its widest child, repeat until you hit a leaf span with unexplained duration, that's the bottleneck (a missing DB index, an N+1 pattern, a blocking third party call).

Sentry's v8 SDK is built on the OpenTelemetry data model, spans have attributes (not the old "data" field) following OTel semantic conventions, and if your stack already emits OTel traces you can route them to Sentry via OTLP without the Sentry SDK at all.

Prove it: Enable tracing on a frontend + backend pair, propagate the trace across the network boundary, add one custom span around a slow operation, and read the resulting waterfall to name the single span responsible for most of the request's latency.

Level 7, Advanced Sampling Strategy: tracesSampleRate vs. tracesSampler.

Concepts: why 100% sampling is unaffordable at volume; tracesSampleRate (uniform 0, 1); tracesSampler (function returning per transaction rate from samplingContext); mutual exclusivity (tracesSampler wins); parent decision inheritance; Relay dynamic sampling; over/under sampling strategy.

Teaching

At real traffic volume you cannot afford to record every trace, the quota and storage cost is prohibitive. The naive fix, flipping a uniform coin per transaction, wastes your budget on the boring majority (health checks, static requests) while barely capturing the rare complicated cases that actually matter.

tracesSampleRate is that uniform coin: a single float 0.0, 1.0 applied identically to every transaction, simple, blunt, treats a ping the same as. tracesSampler is the scalpel: a function the SDK calls once per transaction at start time, receiving a samplingContext object (name, the transaction name; attributes, initial span attributes; parentSampled, the upstream decision, undefined if none; parentSampleRate; and in JS, a helper ), and returning a per transaction rate (or a boolean shorthand in JS). The two are mutually exclusive, tracesSampler takes full precedence if both are set; tracesSampleRate becomes silently dead configuration, so remove it the moment you add a sampler.

The exact SDK precedence chain: (1) an explicit decision passed directly to span creation wins outright; (2) if tracesSampler is defined, its return value is used, it can read and override parentSampled, but its return is final; (3) absent a sampler but present a parentSampled value, the SDK inherits it automatically; (4) otherwise fall back to tracesSampleRate; (5) absent everything, nothing is sent.

The single most important correctness rule: Sentry uses head based sampling, the keep/drop decision is made once at the root/head service and propagated downstream via 's sampled bit. If a downstream service's tracesSampler ignores parentSampled and re rolls its own dice, you get trace fragmentation: some services captured, others dropped, and the waterfall shows a broken chain with orphaned spans and no way to reconstruct the full path. The fix is one line at the top of every sampler, honor the parent first, apply your own policy only when you're the trace head.

A practical sampling policy layers several rules, checked in order: honor the parent decision first; drop noisy/low signal routes (health checks, readiness probes) to near zero (e.g., 0.5%, enough to confirm reachability without burning budget); elevate business critical paths (checkout, payment, auth) to a high rate (e.g., 50%); optionally boost authenticated user traffic over anonymous; apply a conservative default (1, 5%) to everything else, checked against actual Usage & Stats data rather than guesses, a default set too high is the most common way teams blow their quota within days of shipping a sampler.

Relay dynamic sampling is a separate, server side layer at Sentry's ingest, it can retain "interesting" traces (ones containing errors, or unusually slow ones) even when your SDK level sampling would have dropped them, giving you statistical coverage on the boring majority plus full retention on the anomalies. It operates after your SDK's decision and cannot recover a trace your SDK never sent, dropping at the SDK is always cheaper, since events that never leave your process never touch quota or bandwidth. Treat SDK sampling as the primary cost lever and Relay sampling as a secondary, plan gated retention layer, not a substitute for getting the SDK level policy right.

One more orthogonality worth remembering: tracesSampler and tracesSampleRate control performance traces only. Error events flow through a completely separate capture pipeline (sampleRate, not tracesSampleRate), setting tracing to zero does not suppress error capture, and this is intentional, not a bug to work around.

Prove it: Replace a flat tracesSampleRate with a tracesSampler that down samples a noisy health check route to near zero while keeping checkout path transactions at a high rate, and verify the parent decision is honored so cross service traces stay intact.

Level 8, Expert Alerting That Pages Only on Real Signal.

Concepts: issue alerts vs. metric alerts; warning vs. critical thresholds; filtering by tag/environment/release; routing to Slack/PagerDuty/OpsGenie/email; resolution/regression notifications; designing for low false positive rate.

Teaching

An alert that fires on noise gets muted, and a muted alert is worse than none, the alarm blaring for every routine blood pressure reading trains the nurses to ignore it, right up until the one time it matters.

Issue alerts are the per patient alarm: they fire when a specific, individual issue matches a condition. Under the hood, every incoming event gets fingerprinted into an issue (level 3's machinery), and every active issue alert rule evaluates against it in three parts: When (the trigger, a state change or count threshold: a new issue is created, seen more than N times in interval, seen by more than N users, state changes such as resolved becomes unresolved regression, or priority changes), If (filters narrowing which events qualify, issue age, cumulative count floor, tag match like, assignee), and Take these actions (Slack, PagerDuty, email, webhook, ticket creation, with AND/OR logic across filters). A per issue cooldown (roughly an hour by default) prevents one noisy issue from re firing every minute, this can look like a broken rule if you test it twice in a row without knowing the cooldown exists.

Metric alerts are the ward level alarm: they don't care about individual issues at all. They aggregate raw events (or a filtered subset) into a function over a rolling time window and compare continuously against a threshold. The anatomy: a metric (error count, unique affected users, failure rate, p50/p75/p95/p99 latency, Apdex, or custom metrics), a function (count, failure rate), an optional filter (tag/transaction scoping), a time window (1m/5m/15m/1h/1d/1w/30d, shorter reacts faster but noisier, longer is smoother but slower), and two independently configurable thresholds, warning (early signal, lower urgency) and critical (page worthy), with resolution notifications firing automatically when the metric drops back below threshold. Metric alerts also cover performance monitoring entirely on their own, there's no "issue" concept for "p95 latency across all checkout transactions doubled"; that's purely aggregate.

The core design tension: issue alerts are issue scoped (you care about one specific problem), metric alerts are project scoped (you care about the system's overall health regardless of which of fifteen issues is responsible).

Building a trustworthy issue alert: never leave the trigger as "a new issue is created", this is the single biggest source of alert fatigue, since it fires for every trivial, first time error including dev noise and bot probes. Replace it with a frequency threshold ("seen more than N times in 5 minutes") gated to roughly 1% of normal request volume as a starting heuristic. Layer two filters: (the single most important filter, without it, staging and local dev traffic pages on call for nothing) and "issue is newer than 7 days" (prevents a known, deliberately unfixed old issue from re paging during a traffic spike, for genuinely new regressions, use the "issue changes state" trigger instead). Route to PagerDuty + a dedicated incident Slack channel for true pages.

Building a trustworthy metric alert: derive thresholds from observed baselines, not intuition, pull two to four weeks of your error count chart, find peak normal, set warning at roughly 2 no that and critical at roughly 4 no. Use a 5 minute window for error rate (fast enough to catch a bad deploy within one monitoring cycle, smooth enough to ignore a single cron job blip) and a longer 15 minute window for p95 latency (latency distributions are noisier). Route warning and critical to separate channels, conflating them teaches engineers that the critical channel isn't always critical, which recreates the exact alert fatigue problem you were trying to avoid.

Validate both before trusting them: deliberately trigger the condition (or use the "Send Test Notification" option for wiring checks), confirm the right destination receives it, and confirm the resolution notification arrives when the condition clears, engineers otherwise can't tell whether an incident is ongoing or long over.

Prove it: Build one issue alert (page on a brand new high frequency error in prod only) and one metric alert (warn then critical as error rate or p95 crosses thresholds), route each to the appropriate destination, and justify in comments why neither will fire on routine noise.

Level 9, Expert Quotas, Noise Control, and PII Scrubbing.

Concepts: ingestion pipeline order and where events get dropped (inbound filters, rate limits, spike protection, dynamic sampling); quota as budget; PII responsibility (beforeSend/beforeSendTransaction vs. server side scrubbing vs. self hosted Relay); sendDefaultPii implications.

Teaching

Think of Sentry as a postal service billed by the letter, and your app, left unattended, will mail every bot scan error, every browser extension crash, every health check ping, and occasionally a stack trace containing a user's home address, all at full postage. There are two separate axes to reason about here: cost (where in the pipeline does an event stop counting against quota) and data residency (at what point does PII stop being visible to a third party).

The ingestion pipeline, in strict order: your SDK's beforeSend/beforeSendTransaction (drop or mutate before anything leaves your process, the only point that guarantees data never crosses the network) becomes the network wire becomes an optional self hosted Relay (applies Advanced Data Scrubbing before forwarding, if deployed) becomes Sentry's ingest endpoint, which then runs: (1) inbound filters, free, pre quota; (2) per key rate limits, a hard cap you set per DSN; (3) spike protection, automatic, reactive dynamic throttling; (4) quota check, 429 if exhausted; (5) metrics extraction; (6) Relay dynamic sampling; (7) server side data scrubbing, after the event has already arrived and (partially) counted.

Inbound filters (Project Settings becomes Inbound Filters) are the only gate that is explicitly quota free, matching events never appear in usage reports. Built ins include browser extension errors, localhost traffic, legacy browsers, known crawlers, health check pings, ChunkLoadErrors, and React hydration noise; you can also add discarded release identifiers, IP blocks, or message substring filters (some require Business plan or above). This is always your first move for known junk sources: free, permanent, no code change.

Per key rate limits (Project Settings becomes Client Keys, per DSN) cap events per time window per category (errors, transactions, replays independently). Exceeding the cap returns HTTP 429 with; the SDK backs off automatically; events generated during the cooldown are permanently lost, not queued. Size limits at 3, 5 no a service's typical peak so you get observation headroom without letting a runaway loop through, and remember limits are per DSN key, not per project, so a staging key needs its own configuration.

Spike protection is Sentry's automatic, reactive throttle, it computes a rolling multi day baseline and dynamically rate limits when incoming volume spikes far above it, covering errors, spans, and attachments. It is your 2 AM runaway deployment backstop, not a substitute for proactive rate limits, because it only kicks in after the spike has already started burning quota.

Quota itself should never be treated as a noise control mechanism, by the time you hit it, you've already paid for everything that preceded it, and worse, real user impacting errors get silently dropped alongside the noise exactly when you need signal most. The correct priority order is: kill known junk at inbound filters (free) becomes cap unpredictable spikes with rate limits + spike protection (protects budget) becomes prevent PII from leaving your network via beforeSend (privacy) becomes server side scrubbing as a backstop (defense in depth, not primary).

On PII specifically: it can hide in the user object (email, ip address, populated by or explicit setUser), the request object (URL query strings, POST body, cookies, headers, the SDK denylists common auth header names by default but custom header names slip through), extra/context data, breadcrumb data payloads, and, on server side SDKs, captured stack frame local variables. Tags deserve special mention: putting PII in a tag is worse than the user object, because tags are indexed and appear in org wide search autocomplete.

beforeSend / beforeSendTransaction are SDK callbacks that fire synchronously inside your process before any network call, data removed here has the strongest possible guarantee, since it never exists outside your process at all: no race condition, no misconfigured server rule, no data residency ambiguity. Return the (optionally mutated) event, or null to drop it entirely. Use it to strip known sensitive request body fields, delete PII from the user object, strip query string tokens, and scrub breadcrumb payloads.

Server side data scrubbing runs at ingest on Sentry's own infrastructure, a backstop, not a primary defense, because the data has already transited the public internet by the time it's cleaned. A basic tier auto redacts values whose key matches a built in denylist (password, secret, token, ssn, etc.) unconditionally; Advanced Data Scrubbing (executed by Relay) gives you a rules engine combining selectors ($string, $http.headers.Authorization, recursive wildcard, $frame.vars) with methods (remove, mask, hash, one way, but correlatable across events from the same source, useful for counting distinct affected users without storing identity, and replace), plus predefined aliases (, ). Both tiers apply to new events only, never retroactively; a discovered leak requires adding the rule and separately filing a data deletion request with Sentry support for the historical window.

For strict data residency requirements (HIPAA, GDPR Article 25, contractual "PII never leaves our network"), the answer is a self hosted Relay instance: every service's DSN points at your Relay rather than sentry.io directly, Relay applies Advanced Data Scrubbing rules locally (fetching project config from Sentry in Managed mode, or using a manually provided config in Static mode, note Static mode was deprecated in Relay 25.9.0, so Managed mode is now the recommended default), and forwards only cleaned events upstream. This is structural compliance rather than a per service checklist, no individual team's beforeSend diligence is load bearing.

Finally: (being superseded by the finer grained dataCollection API in recent JS SDK versions) opts into automatically capturing IP address, cookies, email/username, and full request headers, many teams enable it from a tutorial and forget it's on. Leave it off unless you have explicit consent and scrubbing already in place, and audit every project for it.

Prove it: Audit a project for noise and leakage, add an inbound filter and a rate limit to kill a known junk source, confirm spike protection is enabled, and add a beforeSend scrubber plus a server side scrubbing rule so a known PII field never persists. State which drops are free (pre quota) and which consume quota.

Level 10, Master Designing Observability Across a Fleet of Services.

Concepts: org/team/project topology and naming; shared SDK init/instrumentation library; end to end distributed tracing with coherent sampling budgets; ownership routing and alert governance; SLO style metric alerts; fleet wide PII policy (SDK + Relay); cost governance; turning signal into prioritized action.

Teaching

At fleet scale, the dominant failure mode isn't a missing integration, it's inconsistency. One service tags, another uses, a third omits it; your org wide dashboards silently split one population into two. A critical alert pages the wrong team because a CODEOWNERS update was never re imported. One runaway service exhausts the whole org's monthly quota by the third of the month, leaving every other team dark. A trace breaks at service three because that team independently decided. Legal finds an email address sitting in a breadcrumb. Every one of these is a design failure, not a configuration mistake, and this level is about preventing them structurally, before any service writes its first event.

Sentry's data model at org scale is Organization becomes Teams becomes Projects becomes DSNs. The Organization is the billing and quota pool boundary, a badly instrumented service in one team can starve another team's quota, because quota is org wide, not per project. Teams are the ownership primitive: they own projects, and project ownership is what determines who gets paged and whose on call queue an issue lands in, map teams to product/infra squads, not individual engineers or individual microservices. Projects are the signal grouping primitive: the firm rule is one project per deployment artifact, don't merge multiple services into one project (grouping becomes meaningless) and don't split one service across multiple projects (traces fragment, alert rules must be duplicated). DSNs route events to a project and carry independent per key rate limits, the cheapest safety valve, since it drops at the SDK boundary before quota is touched.

Environment and release consistency is not a nicety at this scale, it is the dimension your entire cross project query surface depends on. If half the fleet says production and the other half says prod, org dashboards silently show two disjoint populations of what is actually one thing. The only durable fix is a shared instrumentation wrapper, an internal package ( or equivalent, one per language your fleet uses) that every service imports instead of calling directly. The wrapper enforces canonical environment/release values (read from a specific env var your deployment platform sets, not left to individual teams), applies a fleet wide tracesSampler baseline, wires beforeSend PII rules, and stamps standard tags (service, region, team). It is versioned, when the sampling budget or PII policy changes, you bump the wrapper version and services upgrade, rather than hunting through fifty repos.

Distributed tracing at fleet scale is where head based sampling (level 7) becomes an architectural requirement rather than a per service nicety: every service must implement tracesSampler, not tracesSampleRate, and every sampler must check parentSampled first, a single service setting independently breaks every trace that passes through it, with the Trace Explorer showing spans up to that service and silence beyond it. The sampling budget itself (per service rates for high value vs. noisy routes) belongs in the shared wrapper's lookup table as the one source of truth, not scattered across service local overrides.

Ownership and alert routing work on two mechanisms: per project Ownership Rules (path/module/URL/tag pattern matching to teams) and Code Owners import from your GitHub/GitLab CODEOWNERS file, which keeps the source of truth in your repo rather than duplicated in Sentry, but this import must be automated (a CI action triggered on CODEOWNERS changes) or it silently goes stale, routing alerts to a team that hasn't owned that code in months. One current limitation: code ownership can be an alert action target but not an alert condition, you can't natively express "only alert if owner=team X AND error rate Y" without a webhook layer. Standard alert rule sets applied uniformly across every project should include: new issue/regression routing to the issue owner; an error rate SLO metric alert (warning + critical, derived from baseline); a crash free session rate alert tied to release health; and a latency SLO for API services, all tied to user facing reliability targets, not raw volume counts that fire on every routine deploy.

Cost governance requires a named quota owner (person or rotation) who reviews the Stats becomes Usage dashboard on a cadence (monthly is typical), with an escalation trigger (e.g., any project hitting 80% of its monthly share by the 20th pages the quota owner). DSN level rate limits and org wide spike protection are the hard backstops beneath this, without them, one bug loop can consume a month's shared budget in an hour, going dark for every other team.

Fleet wide PII policy is enforced structurally, in two layers: SDK level beforeSend scrubbing baked into the shared wrapper (so no team's diligence is load bearing) as defense in depth, plus a self hosted Relay cluster (Managed mode is now standard, Static mode was deprecated) running in front of Sentry's ingest, applying the same Advanced Data Scrubbing rules at the network boundary. This should be backed by an explicit data classification table, which fields are permitted in Sentry at all (opaque user IDs: yes; email, IP, auth tokens, free text user input: no, scrubbed at both layers), reviewed on a quarterly cadence alongside data residency configuration (EU vs. US region, GDPR deletion request handling).

The final piece is turning aggregate signal into prioritized engineering action rather than a graveyard of dashboards: a documented triage runbook linked from every alert (identify blast radius becomes check the trace for cross service scope becomes confirm ownership becomes assess whether a new release is responsible and whether rollback is warranted becomes route or resolve, with a defined escalation path by elapsed time), a weekly or monthly quota review, a quarterly alert fatigue audit (any alert firing repeatedly without producing action gets tuned or removed within 30 days), and treating the observability architecture document itself as a living artifact with a governance review schedule, not a one time deliverable that silently rots as services are added and teams reorganize.

Prove it: Produce an observability architecture doc for a multi service system covering project/team layout, a standardized instrumentation wrapper, a global sampling and quota budget, fleet wide PII policy (SDK scrubbing + Relay), and an alert routing and triage runbook, defensible to a skeptical staff engineer reviewing it before a compliance audit.

Glossary.

Advanced data scrubbing, Rule based PII removal (selector + method) configurable in project settings or Relay static config; extends the basic safe fields list with arbitrary selectors like $http.headers.Authorization or.

AI assisted grouping (Seer), ML based feature that merges semantically similar new events into existing issues even when fingerprints differ; only acts on new events, never overrides explicit fingerprint rules.

Alert / Alert rule, A configured rule (Issue Alert or Metric Alert) that fires a notification when its condition is met; the alert rule is the saved configuration object specifying condition, environment, channels, and resolution behavior.

Attachment, Binary/text data (logs, screenshots, minidumps) uploaded alongside an event, visible on the Issue Details page.

baggage header, HTTP header propagating the Dynamic Sampling Context (trace ID, sample rate, release, environment) alongside, per the W3C Baggage spec.

beforeSend / beforeSendTransaction, SDK callbacks firing before an error/transaction event leaves your process; return the (optionally mutated) event or null to drop it. The only PII control that guarantees data never leaves your infrastructure.

Breadcrumb, A structured log entry in the SDK's ring buffer describing an action leading up to an error; bundled into the next event sent, not transmitted individually.

Bundler plugin, Official Sentry package (, etc.) automating source map upload, Debug ID injection, and release creation during build.

captureException / captureMessage, SDK methods for manually sending a caught exception or a plain message as an event; neither suppresses nor re throws the underlying error.

Crash / Crash free sessions / Crash free users, A crash is an unhandled error terminating a session. Crash free sessions % = non crashed sessions ÷ total sessions. Crash free users % = non crashed distinct users ÷ total distinct users.

Custom instrumentation / Custom span, Manually added spans (Sentry.startSpan) for operations auto instrumentation doesn't cover.

Data scrubbing, Removing/masking sensitive data at three possible layers: SDK (beforeSend), Relay (Advanced Data Scrubbing), server side (built in denylist scrubbing).

Debug ID, A UUID injected into both a built file  and its source map (debugId field), letting Sentry pair them deterministically without relying on release names or URLs.

DSN (Data Source Name), URL shaped credential  telling the SDK where to send events. Safe to ship client side; not a secret.

Distributed trace, A single request's journey recorded across multiple services, unified via a shared trace ID and propagated /baggage headers.

Dynamic sampling, Server side (Relay) mechanism adjusting effective sampling rates post SDK decision based on quota usage, release, or environment.

Enriching events, Attaching user identity, tags, context, and breadcrumbs via the Scope API before capture.

Environment, First class SDK field  partitioning all Sentry data, issues, alerts, performance, release health, by deployment tier.

Event / Event ID, The atomic unit sent to Sentry: one occurrence with a unique UUID, timestamp, and payload. Immutable once received.

Fingerprint /, A list of strings determining issue grouping; identical fingerprints merge into one issue. expands to what the built in algorithm would have produced, letting you refine rather than replace.

Global scope / Isolation scope / Current scope, The three layer scope hierarchy: global (process lifetime), isolation (per request/page, where top level setters write by default), current (temporary, via withScope).

Grouping algorithm / config, The versioned server side logic computing default fingerprints; new algorithm versions may re group existing issues if you opt in.

Head based sampling, Sampling decision made once at the trace's root/head service and propagated downstream via the sampled bit in; all services should inherit it.

Inbound filter, Server side, pre quota, free rule dropping matching events (bots, localhost, legacy browsers, health checks) before they count against your budget.

Issue / Issue alert, Issue: a deduplicated group of events sharing a fingerprint, with status/assignee/counts. Issue alert: fires on a specific issue's conditions (new, regressed, frequency threshold).

Isolation scope, See Global scope above.

Metric alert, Fires when an aggregate metric (error rate, p95 latency, crash free rate) crosses a warning/critical threshold over a rolling time window.

Minidump, Compact native crash report format uploaded as an attachment; Sentry symbolicates it server side.

Organization / Team / Project, Sentry's hierarchy: org is the billing/quota/SSO boundary; teams own projects and receive alert routing; projects correspond to one deployable service with its own DSN(s), alert rules, and grouping config.

p95 latency, The 95th percentile transaction duration; a standard tail latency SLI.

Parent sampling decision (parentSampled), The upstream service's sample/drop decision, read from the header; downstream tracesSampler should return it verbatim to avoid trace fragmentation.

Performance monitoring, Sentry's tracing capability (Waterfall views, latency distributions, Apdex); requires or a tracesSampler.

PII (Personally Identifiable Information), Data identifying an individual (name, email, IP, user ID); not attached by default unless sendDefaultPii/dataCollection opts in.

Platform, Language/framework identifier set automatically by the SDK, used to pick the right symbolicator and UI renderer.

Quota, Your plan's monthly billable event budget across categories (errors, spans, replays, attachments); exhaustion drops new events until the next cycle.

Rate limit, A hard per DSN key or per org cap on ingestion rate; triggers a 429 with; dropped events are permanently lost, not queued.

Relay, Sentry's Rust based ingest proxy; self hostable for PII scrubbing and data residency. Modes: Managed (current default; fetches config from Sentry), Proxy (pass through); Static mode was deprecated in Relay 25.9.0.

Release / Release adoption / Release health, Release: a version string tying events to a build, enabling source map association (via Debug IDs), suspect commits, and health tracking. Adoption: % of session traffic on a release in the last 24h. Health: the aggregate of crash free rates + adoption for a release.

samplingContext, The object passed to tracesSampler, carrying name, attributes, parentSampled, parentSampleRate.

Scope, The container of metadata (user, tags, context, breadcrumbs, fingerprint) merged into every outgoing event; hierarchical (global becomes isolation becomes current).

SDK fingerprinting, Setting scope.fingerprint in code; takes precedence over the default algorithm but is overridden by a matching server side rule.

Self hosted Relay, A Relay deployment on your own infrastructure, keeping PII within your network perimeter until scrubbed.

sendDefaultPii / dataCollection, Init options opting into automatic PII capture (IP, cookies, headers); off by default; dataCollection is the newer, finer grained JS SDK replacement.

sentry cli, Sentry's CLI for source map upload, Debug ID injection, release/commit management, tasks that don't belong in the runtime SDK.

sentry trace header, HTTP header  propagating trace identity and the head sampling decision across service boundaries.

Sentry.init, The SDK bootstrap call; must run before anything else patches needing loads, with at minimum a DSN.

Server side fingerprint rule, UI configured (Project Settings becomes Issue Grouping becomes Fingerprint Rules) grouping override, evaluated post ingest, no redeploy needed, first match wins, affects new events only.

Session / Session status, A tracked user app interaction with a terminal status: exited, crashed, errored, or abnormal. Powers release health metrics.

SLO (Service Level Objective), A target reliability percentage over a time window; Sentry has no built in SLO feature, teams model it via metric alerts and dashboards.

Source map, JSON file mapping minified/transpiled output back to original source; requires upload + Debug ID pairing to resolve stack traces.

Span, A named, timed unit of work within a trace, nested by parent child relationship; the root span is historically called a "transaction."

Spike protection, Automatic, reactive dynamic throttle activating when event volume anomalously spikes above a rolling baseline; a backstop, not a substitute for proactive rate limits.

Suspect commits, Feature identifying the commit(s) most likely responsible for an error, based on stack trace files vs. commits associated with a release.

Tag / Tag cardinality, Indexed, searchable key value pair; keep cardinality low (a handful of values), high cardinality values (order IDs, UUIDs) belong in context instead.

tracesSampleRate / tracesSampler, Mutually exclusive sampling controls: a uniform float, or a function returning a per transaction rate from samplingContext; the sampler always wins if both are set.

Trace / Trace propagation / tracePropagationTargets, Trace: the full tree of spans for one request, sharing a trace ID. Propagation: forwarding trace context via headers across service boundaries. tracePropagationTargets: the allowlist of origins that receive those headers.

Transaction, The root span of a trace, representing one complete unit of work (page load, API request, background job); unified with the general span model in SDK v8+.

Unhandled exception, An error reaching the top of the call stack uncaught; captured automatically by the SDK's global error hooks.

Warning / Critical threshold, The two independently configurable severity levels in a metric alert; warning is informational, critical pages.

Waterfall view, The Gantt chart style visualization of a trace's spans, indented by parent child depth, used to locate the bottleneck.

withScope, Creates a temporary scope for one capture call only, discarded after the callback returns; the correct tool for enrichment that must not persist.


Part 5. First Event And The Mental Model.

Your First Captured Event and the Sentry Mental Model.
Stop treating Sentry as a magic dashboard: learn the actual pipeline, SDK captures an event, ships it to a project addressed by a DSN, and Sentry groups events into issues.

Tier: Beginner Lesson handle: Install the SDK in a small app, wire up the DSN via Sentry.init, deliberately throw an uncaught error, and watch it land as an Issue. Then manually capture a caught exception so you can articulate, in one sentence, the difference between an event and an issue.

Intuition.

Imagine you run a hotel with a thousand rooms. Something goes wrong in the building every day, a broken lightbulb, a leaking tap, a door that won't close. You want one place where every incident is logged, similar incidents are grouped together (all leaking taps become a single open work order), and nothing falls through the cracks even if a guest doesn't bother calling the front desk.

Sentry is the front desk, the work order system, and the maintenance log rolled into one. Your application is the hotel. Every time something goes wrong, a thrown exception, a network failure, even a deliberate log message you decide is important enough to track, your application sends a report (an event) to the front desk. The front desk knows that the third leaking tap this week is the same underlying problem as the first two, so it staples all three reports into a single work order (an issue) rather than creating three separate tickets.

The analogy breaks down in one important way: you do not rely on guests to report problems. The SDK you install is an invisible concierge standing behind every door, automatically noticing when something breaks and filing the report on your behalf. You can also file reports manually, which is useful when you catch an exception yourself and decide "I handled it, but I still want to know this happened."

That is the entire mental model. Everything else in Sentry, breadcrumbs, releases, performance tracing, quotas, is built on top of this foundation: events flow in, get grouped into issues, and you investigate the issues.

What's actually happening.

The ingestion pipeline, step by step.

When you call and your app runs, the following machinery is set in motion:

1. The SDK wires itself into the JavaScript runtime.
Default integrations attach to window.onerror and window.onunhandledrejection in browsers, and to and in Node. This is how "automatic" error capture works, the SDK is already listening before you write a single line of your own code.

2. An event is constructed.
When an error is caught (automatically or via your call to Sentry.captureException), the SDK builds a structured JSON payload called an event. This payload contains:
The exception type, message, and full stack trace
The platform, SDK version, and environment
Any context you've attached (user identity, tags, extra data), more on that in L02
A timestamp and a unique event ID (a UUID)

The exact shape of this payload is defined by the Sentry Event Payload spec, which is stable and documented at develop.sentry.dev. It is not opaque, you can inspect it.

3. The event is transported to Sentry over HTTPS.
The SDK serializes the event to JSON and POSTs it to an endpoint derived from your DSN (Data Source Name). The transport layer handles retries and buffering so that a brief network hiccup doesn't lose the event. In browser environments there is also a sendBeacon based fallback for events that fire right before the page unloads.

4. Sentry's ingestion layer (Relay) receives the event.
Relay is Sentry's ingest proxy. It validates the event, applies any server side filters you've configured (rate limits, inbound data filters), and forwards eligible events into the processing pipeline. At this stage the event is already persisted, it will not be lost even if downstream processing is slow.

5. The event is grouped into an Issue.
Sentry computes a fingerprint for the event, a hash that represents "what kind of problem is this." By default the fingerprint is derived from the stack trace, the exception type, and the error message. Events that share a fingerprint are collapsed into the same Issue. This is how ten thousand from the same line of code become one Issue rather than ten thousand separate tickets. (How to control fingerprinting is the subject of L03.)

6. The Issue appears in your dashboard.
If this fingerprint has never been seen before, a new Issue is created. If the fingerprint already exists, the event is added to the existing Issue's event count. Either way, any configured alerts fire at this point.

The six step path from a thrown error to a dashboard issue, each stage can transform or drop the event.

The DSN: your project's address.

The DSN (Data Source Name) looks like a URL:

It encodes three things:
Public key, authenticates your SDK to Sentry (not a secret; it ships in client side JS)
Organization ID, which Sentry organization owns this project
Project ID, which specific project the events belong to

One project gets one DSN. If you have a frontend app and a backend API, you typically create two Sentry projects and use two different DSNs, so errors are separated by service. The DSN is the address you hand to Sentry.init. Without a valid DSN, the SDK initializes but discards all events silently, this is a common trap when you forget to set an environment variable.

Events vs. Issues: the precise distinction.

An event is a single occurrence, one error, one message, captured at one point in time. It has a unique UUID. It is immutable once it reaches Sentry.

An issue is a grouping of related events. It has a title (derived from the first event), a count (how many times it has occurred), a first seen and last seen timestamp, a status (unresolved, resolved, ignored), and an assignee. Issues are the unit of work you triage and fix.

One sentence version: an event is the raw incident report; an issue is the work order folder that collects all reports about the same underlying problem.

Automatic vs. manual capture.

Automatic capture happens when the SDK's default integrations intercept an unhandled exception. The error propagated all the way to the top of the call stack without being caught; the runtime's global error handler fired; the SDK was already listening.

Manual capture happens when you catch an exception yourself but still want to record it:

You can also capture a plain message (not an exception) with Sentry.captureMessage:

captureMessage is useful for sentinel events that are not errors per se but that you want tracked and searchable. The second argument is a severity level, or. Note that messages do not have a stack trace by default, though the SDK may attach one depending on SDK version and platform.

The behavioral difference between automatic and manual is consequential: automatic capture sends the event instead of propagating the exception (the error still crashes), while manual capture sends the event in addition to whatever error handling you've written. You remain in control of the user facing behavior.

The workflow (copy this).

This is a complete walkthrough you can execute right now against a free Sentry account (sentry.io has a generous free tier, check current docs for exact event quotas).

Prerequisites: Node.js installed, a free Sentry account, a new project created in the Sentry UI (choose "Node.js" as the platform for this walkthrough).

Step 1, Create a fresh project directory.

Step 2, Install the Sentry Node SDK.

As of SDK v8 (the current major version), the package is. Earlier tutorials may reference combined with, in v8 tracing is built in and the separate package is no longer needed.

Step 3, Create an instrumentation file.

Create instrument.js (a separate file, not your app entry point, this ordering matters in Node v8+):

Replace the DSN value with the one from your Sentry project settings (Settings becomes Projects becomes your project becomes Client Keys (DSN)).

Why a separate file? In Node.js, Sentry.init must run before any other require or import so that the SDK can patch built in modules. If you put Sentry.init at the top of app.js but below other imports, some auto instrumentation will miss those already loaded modules. Keeping instrumentation in its own file and loading it first with is the pattern Sentry recommends for Node v8+.

Step 4, Create your app file.

Step 5, Run it with the instrumentation file loaded first.

The process will crash (because the error is unhandled). That is expected and intentional. Check your Sentry dashboard, within a few seconds you should see a new Issue titled "Error: Deliberate uncaught error, L01 test" appear in your project's Issues list.

Step 6, Verify automatic capture worked.

Open the Issue in Sentry. You will see:
The full stack trace pointing at the line in app.js where you threw
The environment tag development
A timestamp and an event ID

Click "Events" on the Issue page to confirm there is exactly one event underneath this Issue.

Step 7, Add manual capture.

Update app.js to demonstrate manual capture alongside automatic:

Run again:

Check Sentry. You should now see:
A new Issue for the SyntaxError from JSON.parse (manual capture via captureException)
A new Issue for the info level message (from captureMessage)
Another event on the existing uncaught error Issue (or a new Issue if the message changed)

The SyntaxError Issue and the info message Issue are the proof of manual capture. Notice that despite the SyntaxError, the app continued running and printed to the console, you handled the error gracefully, but Sentry still received the report.

Produce the artifact.

Here is the complete working skeleton. Fill in your real DSN and run it:

instrument.js (copy, then substitute your DSN):

app.js (complete working demo):

Run command:

What you should see in Sentry:

Three issues from one run. You've exercised the full capture surface.

Pitfalls.

Pitfall 1: DSN in the wrong format or left as placeholder.

Symptom: No events appear in Sentry; the app runs without errors.
Why: If the DSN is malformed, Sentry.init may silently no op (depending on SDK version) or log a warning to stderr. Sentry will never surface a "your DSN is wrong" error to your end users.
Fix: Copy the DSN verbatim from the Sentry UI (Settings becomes Projects becomes your project becomes Client Keys). It starts with and ends with a numeric project ID. Check process.env.SENTRY DSN if you're loading it from an environment variable and verify the variable is actually set.

Pitfall 2: Calling Sentry.init after other imports in Node.

Symptom: Some auto instrumentation works but HTTP client errors or database errors are not captured automatically.
Why: In Node, once a module is required, the SDK can no longer patch it. Sentry.init patches modules as they load; if they've already loaded, they're invisible to the SDK.
Fix: Use the flag so Node loads instrument.js before app.js, ensuring Sentry.init runs before anything else.

Pitfall 3: Expecting captureException to swallow the error.

Symptom: You wrap a throw in captureException and are surprised the app still crashes.
Why: captureException records the event, it does not suppress or re throw the exception. If you call captureException outside a try/catch, the exception continues propagating normally.
Fix: captureException belongs inside a catch block (or in a middleware that has already caught the error). It sends the report; your code handles the recovery.

Pitfall 4: Duplicate issues from rerunning the same error.

Symptom: You run the app ten times and see ten Issues instead of one.
Why: If you vary the error message (e.g., appending a timestamp or user ID to the message string), Sentry sees each as a different fingerprint and creates separate Issues.
Fix: Keep error messages static. Vary context (tags, extra data), not the message. This becomes the core subject of L02 (context) and L03 (fingerprinting).

Pitfall 5: Events not flushing before process exit.

Symptom: The automatic capture event never appears, even though the crash definitely happened.
Why: The SDK buffers events and sends them asynchronously. When the process exits immediately after the crash, the in flight HTTP request can be killed before it completes.
Fix: In scripts and short lived processes, call before, or wrap the exit in a beforeExit handler. In long running servers (Express, Fastify) this is not an issue because the process stays alive.

The SDK's Node integrations handle this automatically for uncaught exceptions, flush is built into the uncaughtException handler, but it is worth knowing for cases where you call yourself.

Pitfall 6: Confusing the project DSN with the auth token.

Symptom: You try to use a Sentry auth token as the DSN (or vice versa) and get authentication errors.
Why: Sentry has two credential types. The DSN (public key + project ID) is used by the SDK at runtime to submit events, it is safe to ship in client side bundles. A Sentry Auth Token is a personal or CI secret used to call the Sentry API (for uploading source maps, creating releases, etc.), it must never be in client side code.
Fix: For Sentry.init, use the DSN. Auth tokens are only needed for the Sentry CLI and the Management API (covered in L04).

Terms used.

DSN (Data Source Name)
A URL shaped string that encodes your public API key, organization ID, and project ID. It is the "address" you hand to Sentry.init so the SDK knows where to send events. One project = one DSN. Safe to include in client side bundles (it is not a secret).

Event
A single JSON payload sent to Sentry representing one occurrence of one problem. It has a unique UUID, a timestamp, a stack trace (for exceptions), and any context you've attached. Events are immutable once received. Every call to captureException or captureMessage produces exactly one event.

Issue
A grouping of related events. Sentry creates a new Issue the first time it sees a given fingerprint, and adds subsequent matching events to the existing Issue. Issues have status (unresolved, resolved, ignored), an assignee, a first seen and last seen date, and an occurrence count. Issues are the unit of work you triage.

Fingerprint
A hash Sentry computes for each event to determine which Issue it belongs to. By default derived from the stack trace, exception type, and message. Can be overridden, the subject of L03.

Sentry.init
The SDK's bootstrapping function. Must be called once, before anything else in your app, with at minimum a valid DSN. Sets up default integrations (auto error capture, breadcrumbs, etc.) and establishes the global scope that travels with every subsequent event.

Sentry.captureException(error)
Manually sends a caught exception to Sentry as an event. Does not suppress or re throw the exception. Belongs inside a catch block.

Sentry.captureMessage(message, level)
Manually sends a plain text message to Sentry as an event. Useful for sentinel checkpoints and non error conditions you want tracked. Second argument is severity, or.

Automatic capture
The SDK's default integrations listen for unhandled exceptions and unhandled promise rejections at the process or window level and send them as events without any code from you. Requires Sentry.init to have run first.

Manual capture
Explicitly calling captureException or captureMessage in your own code. Used when you catch an exception but still want to record it, or when you want to track a non exception condition.

Relay
Sentry's ingestion proxy, the first server side component to receive your events. It validates payloads, applies rate limits and inbound filters, and forwards eligible events to the Sentry backend. You generally do not interact with Relay directly unless you self host Sentry or deploy a local Relay for PII scrubbing (covered in L09).

Integration (SDK)
A plugin bundled into or registered with the Sentry SDK that adds automatic behavior, attaching breadcrumbs, capturing unhandled errors, instrumenting HTTP clients, etc. Many are enabled by default. You can disable or configure them in Sentry.init.

Event payload
The raw JSON object the SDK constructs and POSTs to Sentry. Its schema is publicly documented at. Understanding the payload helps when debugging why an event looks wrong in the dashboard.

Severity level
A string tag on a captureMessage event (or on breadcrumbs). Affects how the event is styled in the dashboard and can be used in alert rules.

Going deeper.

What to study next, L02: Breadcrumbs, Context, and the Scope That Travels With an Error

You now know how to get events into Sentry. But a raw stack trace only tells you what broke, not who was affected or what led up to it. In L02 you'll learn to attach user identity, searchable tags, structured extra context, and a breadcrumb trail so every Issue is self explanatory the moment you open it, turning "TypeError on line 42" into "this specific user triggered this flow in this state and here is the last ten things that happened before it blew up."

The bridge: Sentry.init establishes a global scope. Everything in L02 is about what you put onto that scope before an event fires. Understand the scope and you understand why context travels with errors automatically rather than requiring you to pass it everywhere explicitly.

Supplementary reading (verify URLs are current):
Sentry docs: Capturing Errors, JavaScript
Sentry docs: Capturing Errors, Node.js
Sentry help center: What's an Event? What's an Issue?
Sentry developer docs: Event Payloads
Sentry docs: Configuration Options, JavaScript


Part 6. Breadcrumbs Context And Scope.

Breadcrumbs, Context, and the Scope That Travels With an Error.
The story behind the stack trace: Attach identity, searchable tags, structured context, and a breadcrumb trail so an issue is self explanatory the moment you open it.

Tier: Novice Lesson handle: Take a reproduced error and enrich it so the issue page answers "who, where, and what just happened" without you opening the codebase.

Intuition.

Imagine you're an on call engineer at 2 AM and Sentry pings you. You open the issue. The stack trace says in checkout.js. That's it. No user. No context. No trail of what the user was doing. You now have to:
Guess which user triggered it.
Guess which part of checkout they were in.
Reconstruct their session from server logs, if those even exist.

Now imagine the same alert, but this time the issue page shows:
User: alice@example.com (id: 8823), on plan: pro
Tags,
Context, Cart:
Breadcrumbs:
User landed on /checkout
Applied promo code SAVE10
POST /api/validate promo becomes 200
Clicked "Place Order"
POST /api/orders becomes 500
"Promo object missing id field"
CRASH here

Now you know exactly what happened and why, without touching a single log. That is the full power of this lesson: you are going to learn to attach that story to every error before it leaves your application.

The central mechanism is the scope, a bag of metadata that Sentry keeps attached to the current execution context and merges into every outgoing event. You fill the scope, Sentry reads it at the moment of capture.

What's Actually Happening.

The Scope: A Bag That Travels With an Event.

When the Sentry SDK initializes, it creates a hierarchy of scopes. As of the modern JavaScript SDK (v8+), there are three scope layers that merge in order:
Global scope, Set once at startup. Good for things that never change: release, environment, serverName.
Isolation scope, Represents one request or one page view. In a Node server, each incoming HTTP request gets its own isolation scope so user A's data doesn't bleed into user B's event. In a browser, it's the lifetime of the page.
Current scope, The narrowest scope, meant for short lived enrichment specific to one operation. withScope creates a new current scope that exists only for the duration of a callback.

When an event fires, Sentry merges all three layers, global overridden by isolation, isolation overridden by current, and ships the result.

The top level convenience methods (, ) write to the isolation scope by default. This is almost always what you want: data that belongs to this user's session, not to every event for the entire process lifetime.

setUser: Identity on the Event.

accepts an object with well known fields:
id, your internal identifier (string or number)
email, Sentry recognizes email addresses and can render Gravatars
username, a human readable label, often shown in the UI instead of the numeric id
ip address, set to to let Sentry infer it from the connection

All other keys you pass are stored as extra user data. Only id, email, username, and ip address have first class treatment in the UI.

Call to clear the user, important on logout, so you don't misattribute subsequent errors to the previous user.

setTag: Indexed, Searchable Key Value Pairs.

Tags are string key/value pairs. The critical property: Sentry indexes every tag. That means:
You can filter issues by tag in the Issues view.
You can write alert rules conditioned on a tag value.
You can use syntax in search.
You can see tag distribution histograms on the issue detail page, for example, "this crash occurs on 94% of the time."

Tag values must be strings. Tag keys should be short, stable identifiers, think plan, feature flag, region, checkout.step. Because tags are indexed, there is a practical limit on tag cardinality: Sentry handles low to medium cardinality well (e.g., a few dozen distinct values per key), but high cardinality tags like user IDs or order IDs will create index bloat and are better stored as context. Check the current docs for exact cardinality limits on your plan.

setContext: Rich Structured Data, Not Indexed.

attaches an arbitrary JSON object under a named section. The context appears in its own collapsible panel on the issue page. It is not indexed, you cannot search or filter by context values. Context is purely for human reading at debug time.

Use context for things that are deeply useful once you're in the issue but not things you need to query across issues. A cart's full item list, a payment provider's response body, a feature flag map, these are all great candidates for context.

The first argument is the panel name that will appear in the UI. Keep it short and human readable. You can call setContext multiple times with different names to create multiple panels.

addBreadcrumb: The Trail of Events Before the Crash.

Breadcrumbs are a chronological list of events leading up to an error. The SDK automatically records many event types for you:
Browser: DOM clicks, XHR/fetch requests and responses, calls, navigation (URL changes), and history state changes.
Node: HTTP requests, console calls, database queries (depending on the integration).

When an error fires, the SDK takes the most recent N breadcrumbs from the current scope and attaches them to the event. The default limit is around 100 breadcrumbs (check current docs for your SDK version, this has varied across SDK generations). The buffer is a ring buffer: when it's full, the oldest breadcrumb falls off.

You can add breadcrumbs manually for business logic steps that the SDK cannot auto detect:

The six valid keys on a breadcrumb are:

Any keys outside these six are silently dropped by Sentry's ingest pipeline, don't add custom top level keys.

configureScope vs withScope: Global vs Local Enrichment.

This is where engineers routinely trip up. There are two main patterns for mutating scope:

Top level methods (write to isolation scope, persistent for this session):

This is the default and usually what you want. The data persists for all subsequent events in this request/page lifetime.

withScope (creates a temporary current scope, scoped to a callback):

Use withScope when you need enrichment for one specific capture call and you do not want that data leaking into other events. A classic use case: a background job that processes many items, you want to tag each captured error with the specific item ID without that tag persisting to the next item's errors.

gives you direct access to the current scope object if you need to call methods on it imperatively. However, the Sentry docs advise caution: scope forking can happen under the hood, so getCurrentScope may not always return what you expect across async boundaries. Prefer top level methods or withScope in most cases.

The older configureScope API was deprecated in recent SDK versions in favor of direct top level calls. If you see in a codebase, it still works but can be flattened to.

environment and release as First Class Scope Fields.

Two fields deserve special mention because Sentry gives them first class UI treatment:
environment, Typically set in and filters issue views in the sidebar. You can have the same issue exist in both staging and production and Sentry tracks them separately. Alert rules can be scoped to specific environments.
release, Links an error to a specific code version. Covered deeply in L04, but set it now. It enables "first seen in release" and "regression in release" features.

Both are typically set at init time, not per event, because they describe the runtime environment rather than any one user session.

The Workflow (Copy This).

Here is the exact procedure to enrich your errors. Work through this after you have a Sentry project set up from L01.

1. Identify your enrichment points

Open the file where you initialize Sentry (often sentry.js, instrumentation.ts, or the root of your app). Identify:
Where users authenticate (set user here)
What global properties apply to all events (set tags at init or immediately after login)
What per request or per feature context would help debugging

2. Set the user on login / session start

And on logout:

3. Set searchable tags for dimensions you'll filter by

Think about what dimensions you'll actually filter on when debugging:

4. Attach a context object for rich structured data

Pick the most useful runtime state blob. For a checkout flow:

For a SaaS app, an "account" context is often golden:

5. Drop manual breadcrumbs at key business logic steps

Auto captured breadcrumbs cover network and console. Add manual ones for state machine transitions:

6. Use withScope for one off enrichment

When handling errors in a loop or in a context where you do not want the enrichment to persist:

7. Trigger a test error and verify

Open Sentry, find the issue. Verify you see:
The user section populated with your test user
The tag in the Tags panel
A test cart context section
Your manual breadcrumb in the breadcrumb trail
Auto captured breadcrumbs above it (console, navigation, etc.)

Produce the Artifact.

Copy this snippet and fill it in for your real application. This is the enrichment bootstrap that should run at session start:

Usage throughout your app:

Pitfalls.
High cardinality tags.

Mistake, setting a unique identifier as a tag.

Why it's bad: Tags are indexed. One unique value per event means your tag index grows unboundedly and provides no filtering value (every value appears once). Sentry may also begin dropping or truncating high cardinality tag data after a certain threshold.

Fix: Put unique identifiers in setContext, not setTag. Tags should have a small, bounded set of values: plan names, region names, feature flag states, checkout step names. If you genuinely need to find a specific order's error, search by user instead and filter from there.
Forgetting to clear user on logout.

Mistake: Never calling on session end.

Why it's bad: In a browser SPA, if user A logs out and user B logs in on the same page, user B's errors are misattributed to user A until a hard reload.

Fix: Call in your logout handler, before or as part of clearing local session state.
Using withScope when you meant a persistent set, or vice versa.

Mistake: Wrapping in withScope, so the user is only set for one capture call and then vanishes.

Why it's bad: All subsequent auto captured errors in the same request/session will have no user attached.

Fix: Use top level for session level data. Use withScope only for data that is specific to a single capture call and should not persist.
Adding custom keys to breadcrumbs.

Mistake:

Why it's bad: Only type, category, message, level, timestamp, and data are in the Sentry breadcrumb interface. Any other top level key is silently dropped at ingest. You'll see the breadcrumb but order id will be missing.

Fix: Put extra data inside the data object:
Logging sensitive PII into context.

Mistake.

Why it's bad: Sentry is a third party service. Sending PII you are not legally or contractually allowed to send is a compliance violation, and once data is in Sentry's cloud it is hard to purge.

Fix: Scrub PII before it enters Sentry. For truly sensitive fields, omit them. For moderately sensitive fields, mask or hash them. L09 covers PII scrubbing systematically. For now, apply common sense: never log passwords, payment card numbers, SSNs, or government IDs into any context field.
Calling setContext with the same name twice (last write wins).

Mistake: Setting in one middleware and then later, expecting them to merge.

Why it's bad: setContext replaces the entire context object under that name. The second call overwrites the first completely, there is no deep merge.

Fix: If you need to build a context object from multiple places, assemble it first and set it once, or use distinct names for distinct panels.
Assuming breadcrumbs persist across page navigations.

Mistake: Expecting a user's breadcrumbs from page 1 to appear in an error on page 2.

Why it's bad: In a traditional MPA (multi page app), each navigation creates a fresh page context. The SDK reinitializes and the breadcrumb buffer resets. In a SPA, navigation breadcrumbs are auto captured as navigation type events, but the buffer itself is maintained across route changes.

Fix: If you need cross page session context in an MPA, persist key state to sessionStorage and re set it on each page load via your Sentry initialization bootstrap.

Terms Used.

Scope
The container of metadata (user, tags, context, breadcrumbs, fingerprint overrides) that Sentry merges into an outgoing event. The SDK maintains a hierarchy of global, isolation, and current scopes that merge in that order.

Isolation scope
The scope layer tied to one request (Node) or one page view (browser). Top level methods like write here by default. Prevents data from one user's request from bleeding into another's.

Current scope
The narrowest scope layer. creates a temporary current scope that exists only for the duration of the callback, then is discarded. Useful for one off enrichment on a single capture call.

setUser
SDK method that attaches identity to the scope. Accepts id, email, username, ip address as well known fields. Call with null to clear.

setTag / setTags
SDK methods that attach indexed, searchable key value string pairs to the scope. Powers filtering, alert conditions, and distribution histograms in the Sentry UI.

setContext
SDK method that attaches an arbitrary JSON object under a named panel. Visible on the issue page but not indexed, cannot be searched or filtered across issues.

addBreadcrumb
SDK method that appends one entry to the breadcrumb ring buffer. Valid keys: type, category, message, level, timestamp, data. Auto captured by the SDK for DOM events, XHR/fetch, console calls, and navigations.

withScope
Function that creates a temporary current scope, passes it to a callback, executes the callback, then discards the scope. Used for enrichment that should not persist beyond one capture call.

Tag cardinality
The number of distinct values a tag key takes across all events. Low cardinality tags (e.g., plan: three possible values) are healthy. High cardinality tags (e.g., order.id: millions of unique values) bloat the tag index and should be moved to context.

Ring buffer
The data structure used to store breadcrumbs on the scope. Fixed size: when full, adding a new breadcrumb drops the oldest. Controlled by the maxBreadcrumbs SDK option.

environment
A first class SDK field (set at Sentry.init time) that scopes issues and alerts to a deployment environment like production, staging, or development. Issues are tracked per environment in the UI.

release
A first class SDK field (set at Sentry.init time) that links events to a specific code version. Enables "first seen in release" and regression detection. Covered deeply in L04.

Going Deeper.

Extend your skills:
Breadcrumb filtering: You can intercept and modify or drop breadcrumbs before they are stored using the beforeBreadcrumb init option. This is useful for filtering out noise (e.g., polling XHRs) and for masking sensitive values in auto captured network breadcrumbs.
User feedback: Once you have setUser wired up, Sentry's user feedback widget can prompt the authenticated user for a comment immediately after a crash, the user identity you set is automatically attached.
Context7 / Sentry docs: The official enriching events pages for your platform break down every field: docs.sentry.io/platforms/javascript/enriching events/

Bridge to the next rung:

In L03, Grouping and Fingerprinting, you will learn how Sentry decides whether two events are "the same problem" and groups them into one issue. The tags and context you set here become essential: once you understand grouping, you will use tags to spot when one "issue" is actually three different problems happening in different regions or on different plans, a distinction only visible because you attached those tags in this lesson.

Sources consulted for factual accuracy:
Sentry Scopes, JavaScript
Sentry Breadcrumbs, JavaScript
Sentry Tags, JavaScript
Sentry Context, JavaScript
Sentry Identify User, JavaScript
Sentry Breadcrumbs Interface, Developer Docs


Part 7. Grouping And Fingerprinting.

Grouping and Fingerprinting: One Issue or a Thousand.
Signal quality starts here: Grouping is the single biggest lever you have over the noise level in your Sentry project, and it is entirely controllable.

Tier: Novice Lesson handle: Find a noisy issue that should be many (or many that should be one), fix it two ways: an SDK side fingerprint in code for one case, and a server side fingerprint rule in the UI for another. Explain why the existing issue did not retroactively regroup.

Intuition.

Imagine you run a customer support desk. Every complaint that comes in gets sorted into a ticket. Now imagine two workers sorting those tickets.

Worker A has no rules. Every complaint becomes its own ticket. By end of week you have 4,000 tickets, most of which are "the website was slow on Tuesday" worded slightly differently. You can't triage. You don't know if Tuesday's slowness was one bug or forty.

Worker B has one rule: "anything that mentions the checkout page and a timeout goes in the Checkout Timeout pile." Now 3,800 of those 4,000 tickets collapse into a single pile with a clear label. You can prioritize it, assign an owner, and watch the count tick down as the fix ships.

Sentry is Worker A by default. Your job in this lesson is to teach it Worker B's rules.

The specific mechanism Sentry uses is called a fingerprint, a list of strings assigned to every event. Events that produce identical fingerprint lists land in the same issue. Events that differ on any string land in different issues. Everything about grouping boils down to: what strings end up in this event's fingerprint?

What's actually happening.

The default grouping algorithm.

When an event arrives at Sentry's ingest pipeline, the server computes a fingerprint by inspecting the event in a strict priority order. The current default algorithm (as of early 2026) is called. New projects are created with this version automatically; older projects may still run and can upgrade in Project Settings becomes Issue Grouping.

The algorithm inspects the event in this order, stopping at the first signal it finds:
SDK supplied fingerprint, if your code set event.fingerprint explicitly, that wins immediately. The algorithm stops here.
Server side fingerprint rules, rules you write in the UI are applied after ingest. If a rule matches, it overrides everything else. (More on the interaction between SDK and server side rules below.)
Chained exceptions, if the event has a chain of exceptions (a cause chain), each is processed with the single exception strategy below, then the results are combined.
Crashing thread's stack trace, the significant frames (non library, non framework frames) are hashed together with the exception type.
Template errors, grouped by template file path and line number.
CSP / security reports, grouped by report type and blocked URI.
Normalized message, when no stack trace exists at all, Sentry hashes a normalized version of the error message, collapsing variable looking tokens (numbers, UUIDs, hex strings) so and become the same fingerprint.

The key insight is step 4. Two errors that have the same exception type and the same in app stack frames become the same issue, regardless of the exception message. Two errors that have the same message but different frames become different issues. This is why your code can throw from five different call sites and produce five separate issues, the stack traces differ.

First matching signal wins, SDK fingerprint beats server rule beats stack trace beats bare message.

Why grouping goes wrong.

Under grouping (too many issues): A generic network timeout thrown from a dozen different places in your codebase creates a dozen issues that should all be one. The stack traces differ, so Sentry splits them. You end up with twelve low event count issues that are harder to prioritize than one high count issue.

Over grouping (issues that should be separate): A single catch all exception handler that wraps everything and re raises from the same line creates one giant issue that conflates a database connection failure, a rate limit response, and a missing configuration key. The stack trace always points at the same catch block, so Sentry merges everything.

Both failure modes degrade signal quality, just in opposite directions.

Fingerprints are lists, not hashes.

When you set a fingerprint in the SDK, you provide a list of strings. Sentry concatenates and hashes them internally, but you control the inputs. This means:

The special token expands to whatever fingerprint the default algorithm would have produced. Using it lets you refine grouping rather than replace it entirely.

Server side fingerprint rules.

Rules written in Project Settings becomes Issue Grouping becomes Fingerprint Rules are evaluated after the event arrives, before it is stored. You do not need to redeploy your application to change them. The rule language looks like this:

Each rule has two parts separated by:
Left side: one or more matchers. All must match for the rule to apply.
Right side: the fingerprint to assign, as a space separated list of values.

Available matchers include error.type, message, logger, path (stack frame file path), function (frame function name), module, url, and tag. You can use as a wildcard.

First matching rule wins. Order matters. Put the most specific rules at the top.

The retroactivity trap.

This is the single most common misconception about Sentry grouping. Neither SDK fingerprints nor server side rules regroup existing issues. They only affect new incoming events.

Here is exactly what happens when you add a rule today:
Events arriving after the rule was saved becomes evaluated against the rule becomes may land in a new or different issue.
Events that already exist in Sentry becomes untouched. Their fingerprints were computed at ingest time and are frozen.

The practical consequence: if you have a noisy issue with 5,000 events accumulated over three months, adding a rule will not split that issue. Incoming events will start landing in the new, correctly fingerpinted issue(s), and the old giant issue will stop growing, but it will sit there with its 5,000 events until it ages out of your retention window.

You can manually merge or unmerge issues in the Sentry UI after the fact, but that is a one time surgical fix, not a retroactive rule application. If you unmerge, future events still follow the new rule, but the already stored events are re bucketed at the cost of some manual work.

AI assisted grouping.

As of early 2025, Sentry made AI powered issue grouping generally available for error issues. The system generates an embedding of the error message and in app stack frames and compares it against existing embeddings for the project. If a sufficiently similar issue exists, the new event is merged into it even if the raw fingerprints differ.

This is a layer on top of the fingerprinting mechanism, not a replacement. Explicit SDK fingerprints and server side rules still take priority over AI suggestions. Think of AI grouping as a catch net for cases where your rules haven't been written yet. It is configurable per project (you can opt out) and its threshold can be tuned. Check current project settings for the exact controls available.

The workflow (copy this).

Scenario.

You have a Node.js/Python API. Two problems exist simultaneously:
Over grouping: Every unhandled exception from your catch all middleware lands in one issue called. Database errors, validation errors, and third party API failures all merge because the middleware's stack frame is always the same.
Under grouping: Your payments service throws from six different endpoint handlers. Each handler has a different call stack, so Sentry creates six separate issues that are all really the same infrastructure problem.

You will fix problem 1 with an SDK side fingerprint (because it requires code level context to distinguish error types) and problem 2 with a server side rule (because it is pattern matchable without code changes).

Step 1, Reproduce and observe.
Open your Sentry project and find the bloated issue (problem 1) and the scattered issues (problem 2).
Click into one event of the catch all issue. Note the fingerprint hash shown in the event details sidebar under Event ID. There is no explicit fingerprint listed, the SDK did not set one, so the default algorithm ran.
Click into one of the scattered timeout issues. Note that the exception type is the same (NetworkError) but the stack frames differ between the six issues.

Step 2, Fix over grouping with an SDK fingerprint.

In your catch all middleware, you have code like this:

Add a with scope block that sets the fingerprint based on the exception type:

In JavaScript (React/Node, using ):

What this does: Instead of letting the default algorithm hash the middleware's stack frame (always the same), you explicitly say "this error's identity is its type + the string 'unhandled middleware'." A DatabaseError and a ValidationError caught here now produce different fingerprints and land in different issues.

Why not use? In this case you want to override the default. The default hash is dominated by the middleware frame, which is exactly the problem. Omitting means you're fully replacing the fingerprint.

If you wanted to add a dimension without losing the natural grouping, for example, tagging errors by service name while still separating them by stack trace, you would do:

Step 3, Fix under grouping with a server side rule.

The six scattered timeout issues don't need a code change. You can fix them entirely in the Sentry UI, and the fix takes effect for all future events the moment you save.
Go to Project Settings becomes Issue Grouping becomes Fingerprint Rules.
Add the following rule:

Or, if you want to keep some differentiation by endpoint:
Click Save.
Trigger a test request that causes the timeout. Confirm in Sentry that the new event lands in a single consolidated issue (a new one, since the old six won't merge retroactively).

Step 4, Verify retroactivity does not apply.

After saving the rule:
Open the six old timeout issues. They still exist, unchanged.
Open the newly created consolidated issue (the one created by the first event that matched the rule after you saved it).
Observe the fingerprint in the event details sidebar, it now shows (or whatever you set), rather than the default hash.

The old six issues will stop growing. New events all flow to the consolidated one. After your retention period elapses, the old issues will disappear naturally.

If you want to clean up immediately, you can merge the six old issues manually: select them all in the issue list and choose Merge. This is a one time manual action, not a rule.

Produce the artifact.

Below is a fingerprinting reference card. Fill in the placeholders for your actual project, then keep it somewhere your team can reference before opening the Sentry UI every time grouping misbehaves.

MOST SPECIFIC FIRST.

Upstream timeouts in payments.

error.type:NetworkError message:upstream timeout payments upstream timeout

Database connection failures (any service).

error.type:DatabaseError message:connection refused db connection refused

YOUR RULES BELOW.

Pitfalls.

Pitfall 1: Setting the fingerprint to a static string with no variation.

Fix: Always include at least the exception type or unless you explicitly want everything merged.

Pitfall 2: Putting broad rules before specific ones.

Fix: Most specific matchers go at the top. First match wins.

Pitfall 3: Expecting rules to regroup existing issues.

You add a fingerprint rule, open the issue list, and see the old noisy issue is unchanged. You assume the rule isn't working. It is working, for new events. The old issue is frozen.

Fix: After adding a rule, trigger a fresh test event to confirm it routes correctly. Do not judge rule effectiveness by looking at the old issue count.

Pitfall 4: Conflating server side rules with SDK fingerprints and being surprised when server rules win.

Sentry's documentation notes that server side fingerprint rules override client side SDK fingerprinting when both are set. If you set scope.fingerprint in the SDK and also have a matching server side rule, the server side rule wins.

Fix: Decide which layer owns each fingerprint. As a general rule of thumb: use SDK fingerprints for logic that requires runtime context (the actual exception object, request data). Use server side rules for pattern matching on static fields (type name, message text, logger name). Don't write rules for the same case in both layers.

Pitfall 5: Using when you mean to fully override, or omitting it when you mean to refine., fully replaces the default hash. All payment errors become one issue, regardless of stack trace., refines the default. Payment errors are still separated by stack trace, but they're additionally separated from non payment errors.

Fix: Ask yourself: "Do I want these to still split by stack trace?" If yes, include. If no, omit it.

Pitfall 6: Forgetting that the grouping algorithm version matters.

A project created last year may run. The same event may be fingerprinted slightly differently than in a new project running. If you're debugging why two projects group the same error differently, check Project Settings becomes Issue Grouping becomes Grouping Config.

Fix: Upgrade older projects to the latest algorithm version when the grouping quality is poor. The upgrade only affects new events.

Terms used.

Fingerprint, A list of strings assigned to every Sentry event at ingest time. Events with identical fingerprints are grouped into the same issue. You can think of it as the event's "identity label" for grouping purposes.

Issue, A group of events that share the same fingerprint. An issue accumulates events over time; its first seen date, event count, and status are properties of the group, not any individual event., A special token you can include in a fingerprint list (either in the SDK or in server side rules) that expands to the hash the default algorithm would have produced. Using it lets you add a grouping dimension without discarding natural stack trace based separation.

Grouping algorithm / Grouping config, The versioned algorithm Sentry uses to compute the default fingerprint when no override is set. The current version for new projects is. Configurable in Project Settings becomes Issue Grouping.

SDK side fingerprint, A fingerprint you set directly in application code using (or the platform equivalent). It is embedded in the event payload before the event is sent to Sentry. It takes effect immediately for the event being captured.

Server side fingerprint rules (Fingerprint Rules), Rules written in the Sentry UI under Project Settings becomes Issue Grouping becomes Fingerprint Rules. Applied by the Sentry server after the event arrives. No redeploy required. Only affect new incoming events.

Retroactivity, Whether a grouping change affects events that have already been stored. Sentry fingerprint changes are never retroactive: they only apply to events that arrive after the change is saved.

First matching rule wins, The evaluation order for server side fingerprint rules. Sentry evaluates rules from top to bottom and applies the first one that matches all its matchers. Rules below the matching rule are not evaluated.

Over grouping, When Sentry places events from genuinely different problems into the same issue, reducing your ability to distinguish and prioritize them.

Under grouping, When Sentry places events from the same problem into many different issues, fragmenting the signal and making it hard to see the true impact of one problem.

AI assisted grouping, A layer on top of fingerprinting (available since early 2025) that uses embeddings to merge semantically similar events that have different fingerprints. It does not replace explicit fingerprint rules; explicit rules take priority.

Merge / Unmerge, Manual UI actions to combine separate issues into one (merge) or split events back out of an issue (unmerge). These are one time surgical fixes for past events; they do not alter fingerprinting rules for future events.

Going deeper.

Stack trace rules, Fingerprint rules control what the fingerprint is. Stack trace rules control which frames the default algorithm considers significant. If the default algorithm keeps using a noisy framework frame to differentiate issues, stack trace rules let you mark that frame as "in app = false" or "contributes to grouping = false" without changing the fingerprint directly. Study these once your fingerprint rules feel solid.

What comes next (L04, Releases, Source Maps, and Debug IDs): Now that you can control which events group together, you need to be able to actually read the stack traces those events produce. Right now a production stack trace says. The next lesson wires releases and Debug ID source maps into your build so every frame resolves to real, readable code.


Part 8. Releases Source Maps Debug Ids.

Releases, Source Maps, and Debug IDs.
Make the stack trace readable: Wire your build pipeline so production errors resolve to real source lines, not minified gibberish.

Tier: Intermediate Lesson handle: Take a minified production build with an unreadable stack trace, set up source map upload with Debug IDs via the bundler plugin or sentry cli in your build step, and produce a deployed error whose stack trace resolves to your original source lines.

Intuition.

Imagine a library where every book has had its chapters scrambled, the table of contents removed, and every character's name replaced with a three letter code. A librarian could technically hand you the right book, but you still could not read it.

That is exactly what a production JavaScript bundle does to your source code. The bundler (Vite, webpack, esbuild, whatever you use) takes your beautifully named functions and turns them into something like:

Three frames. Three useless addresses. The error happened, Sentry captured it faithfully, and you still have no idea what broke.

Source maps are the Rosetta Stone for this problem. A source map is a JSON file that records the exact correspondence between every character in the minified output and its original location in your source. If you have the source map, you can reverse the transformation and see:

Now you know where to look.

The remaining question is: how does Sentry know which source map goes with which minified file? That pairing problem is what this lesson is actually about, and it is harder than it sounds. The answer has evolved: Sentry now uses Debug IDs, a deterministic unique identifier embedded in both the built file and its companion source map, so the pairing happens by identity rather than by naming convention or release version. That shift, from fragile name matching to deterministic ID matching, is the core idea of this rung.

What's actually happening.

The pipeline from source to resolved stack trace.

Understanding the full chain makes every configuration decision obvious.

Step 1: Your bundler transforms source becomes bundle + source map.
When you run, your bundler processes your TypeScript/JSX/modern JS source files and emits:
One or more minified bundle files (e.g., )
Companion source map files (e.g., )

Each source map contains a mappings field, a VLQ encoded string that maps every generated character position back to a line and column in the original file, plus a sources array listing the original filenames and optionally their full content.

Step 2: An error fires in the browser/server.
The Sentry SDK captures the exception. The stack trace it captures is the raw JavaScript engine stack, minified addresses like. Sentry ships this event to your project.

Step 3: Sentry attempts to resolve the stack trace.
When Sentry receives the event, it looks up its stored artifacts to find a source map that corresponds to each stack frame. This lookup is the crux of the pairing problem.

Step 4 (old way): Release + URL matching.
The traditional approach: when you upload source maps, you tag them with a release name and the URL path at which the bundle will be served (e.g., ). When an error arrives tagged with the same release name, Sentry matches frame URLs against the stored artifact URLs.

This breaks constantly because:
The URL you upload under must exactly match the URL in the stack frame, including protocol, host, and path.
If your CDN URL, publicPath, or asset hash changes, nothing matches.
If you forget to pass release consistently in the SDK init, events and artifacts live in different namespaces.
Silent failures: if matching fails, Sentry shows the minified trace with no error, you only discover the problem when you go looking.

Step 5 (new way): Debug ID matching.
Debug IDs eliminate the URL dependency entirely. Here is how they work:
During the build, a plugin (or ) generates a globally unique, deterministic identifier, a UUID, for each output bundle file. "Deterministic" means the same source content produces the same ID across machines and build runs, which matters for reproducible builds.
The plugin injects a special comment into the bundle file:
The plugin also writes the same UUID into the source map file as a top level debugId field:
When an error fires in the browser, the Sentry SDK reads the comment from the loaded script and includes the Debug ID in the event payload.
When Sentry processes the event, it looks up its artifact store by Debug ID instead of by URL. The match is exact and unambiguous.

No URL alignment needed. No release name synchronization. The map and the bundle are paired by a shared identity that was baked in at build time.

Pairing happens by shared identity baked in at build time, not by matching URLs or release names.

Releases still matter, for a different job.

With Debug IDs handling the pairing problem, you might wonder whether releases are still needed. They are, for two separate jobs:
Release Health (rung 5): Crash free session rates, adoption curves, and deploy gating all require the concept of a release version. You cannot say "this version made things worse" without a version identifier.
Suspect Commits: When Sentry knows a release was built from a specific range of commits, it can identify which commit likely introduced a newly appearing issue. This is called suspect commit attribution, and it is one of the most practically valuable features in Sentry. For it to work, you must associate commits with the release at deploy time.

Debug IDs and releases are not alternatives to each other, they are complementary. Debug IDs handle source map pairing; releases handle version context.

Artifact Bundles.

When you upload source maps via a bundler plugin or, Sentry stores them as Artifact Bundles, zip archives keyed by their contained Debug IDs. You can see these bundles in your project under Settings becomes Source Maps becomes Artifact Bundles. Sentry retains artifact bundles as long as the Debug IDs they contain are actively being used for event processing; IDs that have gone unused for approximately 90 days become eligible for expiry (check current docs for the exact retention policy, as it can vary by plan).

The workflow (copy this).

This procedure covers a Vite project. Webpack and Rollup follow the same pattern with their respective plugins, differences are noted inline.

Prerequisites.
A Sentry project with an auth token that has Project: Read & Write and Release: Admin scopes (or an Organization level token)
installed globally or as a dev dependency:
Your Sentry org slug and project slug (visible in your project's DSN URL)
Install the bundler plugin.

Vite:

Webpack:

Rollup / esbuild / Next.js / SvelteKit / Remix: Sentry publishes first party plugins for all of these under the npm scope. Check the Sentry docs for your specific framework.
Configure your bundler to emit source maps.

The plugin uploads source maps, but your bundler has to generate them first.

Vite (vite.config.ts):

Webpack (webpack.config.js):

Avoid or for production, these embed the map in the bundle (bloating it) and are not what Sentry's upload tooling expects.
Add the Sentry plugin to your build config.

Vite (vite.config.ts):

Critical: Place the Sentry plugin after all other plugins. Vite processes plugins in order; if another plugin runs after Sentry it may regenerate bundles without the injected Debug ID comments.

Webpack (webpack.config.js):
Set up environment variables.

Never hardcode the auth token. For local development, create a file in your project root (the plugin reads this automatically):

Add to, it contains a secret.

For CI/CD (GitHub Actions, CircleCI, etc.), inject these as environment secrets instead.
Initialize the SDK with a matching release name.

In your application code, pass the same release identifier to the Sentry SDK:

The release name in SDK init ties events to the release record. Debug IDs handle source map pairing independently, but the release name is what makes release health and suspect commits work.
Run a production build and verify.

You should see output from the Sentry plugin similar to:

Open any file in your folder and search for debugId, you should find the injected comment. Open the companion file and verify it contains a field at the top level.
(Optional) Delete source maps after upload.

You do not want your files served publicly, they expose your original source. The plugin's filesToDeleteAfterUpload option handles this:

Alternatively, configure your CDN/web server to block requests. Do one or the other, Sentry has already received the maps via the upload; your users do not need them.
Trigger an error and confirm resolution.

Deploy, then deliberately trigger an error (or use the test error from rung 1). Open the issue in Sentry. The stack frames should now show:
Original file paths
Real line and column numbers
The surrounding source lines in the code viewer

If you still see minified frames, jump to the Pitfalls section below.

The sentry cli alternative path (no bundler plugin).

Some setups, TypeScript compiled with tsc, legacy build pipelines, server side Node bundles, do not use a bundler plugin. For these, use directly in three explicit steps:

Step A, Inject Debug IDs:

This walks every file in, generates a Debug ID for each, injects the comment, and updates the companion file with the matching debugId field. Run this before deploying.

Step B, Upload the artifacts:

Step C, (Optional) Create/finalize the release and associate commits:

The bundler plugins do all of this automatically. Prefer the plugin path when you have one.

Produce the artifact.

Below is a minimal, complete Vite + React setup you can drop into a fresh project. Fill in your values where marked.

Project layout:

(fill in your values):

vite.config.ts (complete, working):

(SDK init with matching release):

Note: Vite exposes env vars to client code only with the VITE prefix. Add to your (not the file, which is build tool only). The plugin reads from SENTRY RELEASE; the runtime code reads from VITE SENTRY RELEASE. Both should have the same value.

GitHub Actions CI job (shows the full CI/CD pattern):

is required for to walk commit history. A shallow clone  causes the commit association step to fail silently.

Pitfalls.

Pitfall 1: Source maps uploaded, frames still minified.

What you see: The Artifact Bundles page shows a successful upload, but the issue detail still shows.

Most common cause: The Sentry SDK is not including a Debug ID in the event. This happens when:
The bundler plugin did not run (e.g., you ran instead of, or the plugin was skipped in CI)
The plugin ran but was positioned before another plugin that re emitted the bundle without the injected comment

Fix: Confirm the plugin ran during the build (look for its log output). Open any bundle in and grep for debugId, it must be present. Re order plugins so Sentry's plugin is last.

Pitfall 2: Plugin runs in development mode, uploads nothing.

What you see: Running the dev server triggers Sentry plugin warnings or errors.

The reality: The Sentry bundler plugins intentionally do nothing in watch/dev mode. They only activate during a production build. This is correct behavior. You should never see uploads during.

Fix: No fix needed, this is by design. Only run production builds to test source map upload.

Pitfall 3: Auth token committed to source control.

How it happens: Setting directly in vite.config.ts instead of reading from an environment variable.

Fix: Always read from process.env.SENTRY AUTH TOKEN or use the file (which the plugin reads automatically). Add to. Rotate the token immediately if it has been committed.

Pitfall 4: Source maps served publicly.

What you see: Users (or attackers) can fetch and read your original source.

Fix: Either use filesToDeleteAfterUpload in the plugin config (deletes maps from the build output after upload), or configure your web server / CDN to return 404 for requests. Do not skip this step in production.

Pitfall 5: Release name mismatch between SDK and plugin.

What you see: Release health and suspect commits do not work. Events appear without a release association, or appear under a different release than the one with source maps.

How it happens: SENTRY RELEASE in the build env is abc1234 but the runtime SDK reads VITE SENTRY RELEASE which was not set, defaulting to undefined.

Fix: Ensure both the build time plugin and the runtime SDK receive the same release string. A reliable pattern is to set in both places (reads from package.json), or to use the git SHA and ensure it is available at both build time and runtime (baked in as a VITE env var during the build).

Pitfall 6: Shallow git clone breaks commit association.

What you see: exits with an error about no commits found, or associates zero commits.

How it happens: CI runs with its default, giving only the tip commit.

Fix: Set in your checkout action to get full history. This is required for to find the commit range since the previous release.

Pitfall 7: Using the old approach and expecting Debug ID behavior.

What you see: Stack traces resolve inconsistently, sometimes correctly, sometimes not, depending on whether release names happen to match.

How it happens: You uploaded source maps using the legacy command (the old approach), not. The old upload path does not inject or use Debug IDs.

Fix: Switch to the current bundler plugin or the two step workflow. The Sentry docs label the old approach "Legacy Uploading Methods", treat this label as a warning sign. If you see in your pipeline, it is time to migrate.

Pitfall 8: Forgetting that Debug ID injection must happen before deploy.

The step mutates the actual files you deploy. If you inject after deploying (or after the files are baked into a Docker image), the running code will not contain the comment, and Sentry will not include a Debug ID in captured events.

Fix: Inject becomes upload becomes deploy, in that order. With the bundler plugin, injection happens automatically during the build step, so this is only an issue with the manual path.

Terms used.

Source map
A JSON file that records the character by character mapping between transformed/minified output and the original source code. Enables Sentry (and browser DevTools) to reverse the minification transformation.

Debug ID
A globally unique UUID embedded in both a minified bundle file (as a comment) and its companion source map (as a debugId top level field). Sentry uses this shared identifier to pair events with the correct source map, replacing the older URL based matching approach.

Artifact Bundle
The zip archive format Sentry uses to store uploaded source maps. An artifact bundle is indexed by the Debug IDs of the files it contains, enabling O(1) lookup at event processing time. Visible in Sentry under Settings becomes Source Maps becomes Artifact Bundles.

Release
A named version identifier (e.g., a git SHA, semver string, or build number) that associates a set of events, source maps, and commits with a specific deployment. Required for release health tracking and suspect commit attribution, but now decoupled from source map pairing (Debug IDs handle that).

Release Health
Sentry's tracking of crash free session and user rates per release, covered in depth in rung 5. Requires the release field to be set consistently in the SDK.

Suspect Commits
When commits are associated with a release, Sentry performs a diff analysis to identify which commit likely introduced a new issue, based on which files appear in both the stack trace and the changed files list. Requires commit association via or the plugin's setCommits option.

Artifact Bundle retention
Sentry retains uploaded artifact bundles as long as their Debug IDs are actively processing events; after a period of inactivity (check current docs for the exact window) they become eligible for expiry. This means very old releases stop being resolvable, which is generally acceptable.

The subcommand that walks a directory of built files, generates a Debug ID for each file, injects the comment into the JS, and updates the companion file. Must be run before deployment.

The subcommand that bundles and ships the inject ed source files and source maps to Sentry as an artifact bundle. Separate from inject so you can run them at different stages of a pipeline.

Weak release association
The mechanism by which artifact bundles uploaded with Debug IDs can be optionally associated with a release name without requiring it for pairing. This gives you release context (useful for dashboards and suspect commits) without making the source map lookup depend on the release string being correct.

publicPath
The URL prefix your web server uses to serve built assets (e.g., ). With the old URL matching approach, this had to be set exactly in both the bundler and the upload command. Debug IDs eliminate this dependency.

Going deeper.

Verify your upload: In Sentry, navigate to Settings becomes Projects becomes your project becomes Source Maps becomes Artifact Bundles. Each entry shows the bundle hash, the upload time, and which releases it is weakly associated with. Click into a bundle to see the individual files and their Debug IDs. Cross reference these IDs with the comments in your built files to confirm the chain is intact.

Multi dist builds: If you build separate bundles for different targets (e.g., modern/legacy, or multiple deployment regions), each bundle gets its own Debug ID. Upload each output directory separately. The dist option ( in, release.dist in the plugin) lets you label them so Sentry can differentiate events from each.

Framework specific guides: Sentry publishes dedicated source map documentation for Next.js ( handles upload automatically via withSentryConfig), SvelteKit, Remix, and others. If you are using a framework wrapper, start with the framework guide, the wrapping SDK often handles source map upload with less manual configuration than a bare Vite/webpack setup.

What comes next: Once your stack traces resolve to real source lines, you can start asking a more interesting question: not just what broke, but which release broke it, and whether this version is making your users' experience better or worse overall. That is the domain of Release Health, rung 5 picks up exactly here, turning Sentry from a graveyard of stack traces into a deploy gating signal.


Part 9. Release Health And Crash Free.

Release Health: Crash Free Sessions and Adoption.
Errors need a denominator: crash free rates turn a raw error count into a verdict on whether your release made things better or worse.

Tier: Intermediate Lesson handle: Tag two deploys with distinct releases, drive sessions through both, and read the Release Health view to state, with the crash free sessions number, whether the newer release is healthier than the one before it.

Intuition.

Imagine you run a restaurant. One Tuesday you get five complaints. Is that bad? You have no idea until you know how many diners walked through the door. If you served 500 tables, five complaints is 1%, fine. If you served eight tables, five complaints is 63%, a catastrophe.

Errors per day is the same problem. "We got 40 errors on the v1.2 deploy" tells you nothing on its own. Were those 40 errors spread across 40,000 user sessions? Or did 40 users each crash once and no one could use the app at all?

Release health answers that question by tracking sessions, individual interactions between a user and your app, and counting what fraction of them ended without a crash. That fraction, the crash free rate, is a normalized score you can compare across releases regardless of traffic volume.

Think of it like a surgeon's mortality rate instead of a raw body count. A surgeon who performed two operations and lost one patient has a 50% mortality rate. A surgeon who performed 10,000 operations and lost two has a 0.02% rate. Volume matters. Release health gives you the denominator.

The practical upshot: when you ship v1.3, you don't ask "did we get any errors?" (you always do). You ask "is the crash free rate for v1.3 better or worse than v1.2 at the same point in its adoption curve?" That question has a crisp, comparable answer, and it's the right question for deploy gating and rollback decisions.

What's actually happening.

Sessions: the unit of measurement.

A session is a single continuous interaction between one user and your application. The SDK starts a session when the application starts (or, in browser/mobile contexts, when the user opens or returns to the app) and ends it when the user leaves or the app shuts down.

Every session carries:
A start timestamp
A link to the current release (whatever string you passed as release in Sentry.init)
A link to the current environment (e.g. production, staging)
An optional distinct user ID, used for crash free users calculations
A terminal status

The terminal status is the most important field. It must be one of four values:

For the purposes of the crash free rate, Sentry counts a session as "crashed" if its status is crashed. Sessions with errored status are tracked separately in the UI (they are included in the "errored" row) but they do not hurt the crash free sessions number the way a hard crash does.

Every session ends in exactly one of four terminal states, only Crashed counts against the crash free rate.

Crash free sessions rate = (sessions that did NOT crash) ÷ (total sessions) no 100

Crash free users rate = (distinct users who did NOT crash) ÷ (distinct users who had at least one session) no 100

Both metrics are scoped to a time range and a release. The user rate requires that you set (or equivalent) so Sentry can count distinct users across sessions.

How the SDK sends sessions.

Most SDKs handle session lifecycle automatically once release is configured. The exact mechanism depends on platform:
Browser JavaScript: The BrowserSession integration (enabled by default) starts a session on page load and closes it when the page unloads. If the user navigates back within 30 seconds of closing, the old session is resumed rather than a new one started. You can disable this by removing the BrowserSession integration from the integrations array.
Node.js / server SDKs: The httpIntegration creates one session per incoming HTTP request. Each request is its own session. To disable.
Mobile (React Native, Android, iOS): Sessions correspond to app foreground periods. The SDK tracks background/foreground transitions and reports a new session each time the app comes to foreground after being backgrounded for longer than a configurable threshold (typically 30 seconds).
Desktop /.NET / Python: (or the equivalent flag for the platform) starts a session on app startup and ends it on shutdown.

The SDK batches and sends session aggregates to Sentry's ingest endpoint on a regular flush interval. You do not need to call any session API explicitly in most cases.

Releases and adoption.

A release in Sentry is just a string, a version identifier you supply. Sentry creates a Release object the first time it sees a session or event tagged with a release string it hasn't seen before (you can also pre create releases via the API or CLI, which is what L04 covered for source maps).

Release adoption is the percentage of your total session traffic that is running a given release over the last 24 hours. If v1.2 had 10,000 sessions yesterday and v1.3 has had 3,000 sessions in the last 24 hours of a phased rollout, v1.3's adoption is shown as a fraction of total traffic. This lets you see whether a new release is spreading through your user base or stuck at a low adoption level.

The Releases list view shows each release with:
Adoption percentage (and a sparkline chart of adoption over time)
Crash free sessions rate
Crash free users rate
New issues introduced by this release
Regressed issues (issues that were resolved in a previous release but reappeared)
Total sessions

The Release Detail view (click into a release) shows you a deeper time series of crash free rate, a breakdown by environment, and side by side comparison to the previous release.

Environments: separating prod from staging.

Sentry's environment tag ( in your init config) is a first class filter everywhere in the UI, including Release Health. This matters enormously: a staging deploy with intentional error injection would tank your crash free numbers if staging sessions counted alongside production sessions. They don't, as long as you tag your environments correctly.

In the Release Health view you can switch the environment filter at the top of the page. Most teams look at production exclusively for deploy gating decisions, and use staging or preview data only to check that the release even starts sessions correctly before it hits prod.

Using release health as a deploy gate and rollback signal.

The release health workflow looks like this in practice:
Before you promote a canary or percentage rollout, check the crash free sessions rate for the new release against the previous one in the same environment.
If the new release shows a lower crash free rate and the difference is statistically significant (rule of thumb: at least several hundred sessions, and the drop is more than 0.5, 1 percentage point), that is a rollback signal.
If the new release shows equal or improved crash free rate AND adoption is growing normally (no sudden drop off suggesting users are bouncing), promote it.
Use Sentry's crash rate monitors (under Monitors & Alerts) to get paged automatically if crash free sessions for a release drops below a threshold you define, e.g., alert if crash free sessions drops below 99% in production.

This transforms Sentry from a passive error archive into an active deploy gating signal.

The workflow (copy this).

This workflow uses a simple Node.js Express app as the vehicle. The same steps apply to any platform, swap in your SDK's init pattern.

Step 1, Install dependencies.

Step 2, Create two "releases" with distinct version strings.

In a real project these would come from your build system (e.g., ). For this exercise, use literal strings so they're easy to identify in the UI.

Create two files: and. They share the same structure but use different release values and intentionally behave differently.

Step 3, Write app v1.js (the "worse" release).

Step 4, Write app v2.js (the "better" release).

Step 5, Drive sessions through v1.0.0.

Run in one terminal. In another terminal, hammer both routes many times so Sentry gets enough session volume to compute a meaningful crash free rate:

Wait about 60 seconds for sessions to flush (the SDK batches session aggregates). Then stop the server.

Step 6, Drive sessions through v2.0.0.

Run. Send a similar volume of requests:

All 80 requests should succeed (no crashes). Wait for flush, then stop.

Step 7, Read the Release Health view in Sentry.
Navigate to Releases in the left sidebar.
Filter by your project and set environment to production.
You should see both and listed.
Compare their Crash free Sessions column.
v1.0.0 should show something around 85, 90% (the /risky endpoint crashed roughly half of those 20 sessions).
v2.0.0 should show 100% (no crashes at all).
Click into v2.0.0 and look at the Compare to previous release panel. It will show v2.0.0 as healthier than v1.0.0.

Step 8, (Optional) Add user identity to see crash free users.

Modify the init to also set a user on each request if you want to exercise the crash free users metric:

Pass a distinct header per simulated user to see multiple distinct users tracked.

Produce the artifact.

At the end of this exercise you should be able to fill in this statement from the Sentry UI:
"Between and in the production environment, the crash free sessions rate improved from % to %, based on total sessions across both releases. The newer release is healthier / less healthy than the previous one."

That sentence, a concrete claim backed by Sentry's session data, is the artifact this lesson produces. It is the same format a team lead or SRE would use in a deploy review.

Here is the skeleton of a release health evaluation memo:

Fill this in from the Releases UI. Use it as your sign off checklist before promoting a canary to 100%.

Pitfalls.

Pitfall 1: Forgetting to set release, sessions flow in but are unversioned.

Symptom: You see session data in Sentry but the Releases page is empty or shows an unnamed/unknown release.

Fix: release must be set in Sentry.init. It must be the same string on every instance of the same deploy. A common pattern is to inject it from your CI pipeline:

If process.env.SENTRY RELEASE is undefined in production, all your sessions land on and your release history is meaningless. Verify the value is non empty at startup.

Pitfall 2: Mixing environments, staging sessions polluting production health.

Symptom: Your production crash free rate looks terrible even though real users aren't complaining. Investigation reveals that a dev or staging deploy is running against the same DSN with (or no environment set, which defaults to an empty string treated as its own environment).

Fix: Always set environment explicitly. Use, etc. Filter the Release Health view by environment before making any judgment. Consider using a separate Sentry project for staging entirely if you want hard isolation.

Pitfall 3: Low session volume making rates meaningless.

Symptom: Release v2.0.0 shows "100% crash free" but only has 3 sessions. That's not a health verdict, it's noise.

Fix: Do not gate on crash free rates with very low session counts. Wait until the new release has at least a few hundred sessions before treating the number as a signal. Sentry's UI itself shows session counts alongside rates, always read them together. If you're running a phased rollout (10% of traffic), you may need to wait longer for statistical confidence before comparing.

Pitfall 4: Crashed vs. errored confusion, "errored" sessions don't tank crash free rate.

Symptom: Your crash free sessions rate looks healthy but users are complaining. You investigate and find many "errored" sessions.

Fix: Understand the distinction. An errored session had a caught/handled Sentry.captureException call but the session kept running (no hard crash). These show up in the "errored" row in the Releases UI, but they do not reduce crash free sessions. If errored session rates are high, look at the Issues view, those handled errors may still represent real user pain even though the app didn't crash.

Pitfall 5: Comparing releases at different adoption levels.

Symptom: v1.0.0 has been running for 2 weeks and has 500,000 sessions. v2.0.0 was just deployed 2 hours ago and has 800 sessions. v2.0.0 "looks better" but it's too early to tell.

Fix: Compare releases at similar adoption percentages or similar elapsed time post deploy, not just raw numbers. The Release Detail view shows crash free rate over time since deploy, which makes this comparison more honest. Some teams wait for the first 5% adoption milestone before making a promote/rollback call.

Pitfall 6: Server side apps not tracking sessions because httpIntegration isn't set up.

Symptom: The JavaScript SDK is initialized but no sessions appear in the Releases view.

Fix: For Node.js, the httpIntegration is what generates sessions from requests. Ensure you are using (or the equivalent for your framework) and that the integration is included in your SDK setup. Without it, errors may still be captured but sessions will not be reported. Check the Sentry SDK changelog for your version, session tracking was added at specific minor versions and the integration requirements differ between v7 and v8.

Pitfall 7: Expecting retroactive session data after adding release late.

Symptom: You add release to an existing app. Old errors show up under "unknown release" and the crash free rate history only starts from today.

Fix: Session data is not retroactive. Sentry records the release value at the time a session is started. You cannot backfill release tags on historical sessions. This is the same retroactivity limit covered in L03 for fingerprinting, Sentry works with the data it received, not with what you wish it had received.

Terms used.

Session
A single interaction between a user and your application, tracked from start to terminal status. In browser apps, roughly one page visit. In server apps, one HTTP request. In mobile, one foreground period. Always linked to a release and environment.

Session status
The terminal outcome of a session: exited (clean), crashed (unhandled fatal error), errored (had errors but did not crash), or abnormal (fate unknown, killed by OS, battery died, etc.).

Crash free sessions rate
The percentage of sessions whose status was NOT crashed, out of all sessions in the specified time window and release. The primary health KPI in the Release Health view.

Crash free users rate
The percentage of distinct users who did not experience a crash, out of all distinct users who had any session in the time window. Requires user identity to be set via Sentry.setUser.

Release adoption
The percentage of total session traffic (or distinct users) that is running a specific release in the last 24 hours. Indicates how widely a release has spread through your user base.

autoSessionTracking
The SDK level configuration flag (named slightly differently per platform) that enables automatic session start/end tracking. On by default in most SDKs. In Node.js the equivalent is trackIncomingRequestsAsSessions on httpIntegration.

BrowserSession integration
The Sentry JavaScript browser integration (enabled by default) that creates and manages browser side sessions keyed to page visits. Remove it from the integrations array to disable browser session tracking.

Crash rate monitor
A Sentry monitor (under Monitors & Alerts) that pages you when crash free sessions or crash free users for a release drops below a threshold you define. The alert mechanism that makes release health actionable without manual dashboard watching.

Environment
A tag (environment in Sentry.init) that segments all Sentry data, errors, sessions, releases, by deployment context. Production and staging data live in separate buckets when environments are configured correctly.

Release Detail view
The Sentry UI page for a single release, showing crash free rate over time, a comparison to the previous release, new issues, regressed issues, and per environment breakdown.

Session aggregate
The batched payload the SDK sends to Sentry's ingest endpoint, containing counts of sessions in each terminal status for a given (release, environment, time bucket) combination. Individual sessions are usually not sent raw; aggregates are more efficient and privacy preserving.

Going deeper.

Crash rate monitors and automated alerting.

The logical next step for release health is automation: don't wait for a human to look at the dashboard, get paged when the crash free rate drops. Sentry's crash rate monitors let you define a threshold (e.g., "alert if crash free sessions drops below 99%") scoped to a specific release and environment. This is covered in full in L08 (Alerting That Pages Only on Real Signal), where you'll build an on call setup that correlates with real user pain rather than raw error volume.

Performance tracing as the other half of "is this release healthy?".

Crash free rate tells you whether users are experiencing crashes. It says nothing about whether the app is slow. A release that went from 500ms average response time to 2000ms may be crash free but is still a regression your users feel. The next rung, L06, Performance Tracing: Transactions, Spans, and Distributed Traces, shows you how to instrument transactions and read waterfall views so that "the app feels slow" becomes "this one database span is 800ms on the new release."

Release health and performance tracing together give you a complete deploy verdict: crash free rate is the safety check, transaction duration is the quality check. Most mature teams gate deploys on both.

Sources consulted for factual accuracy: Sentry Release Health docs, Sessions, Sentry Developer Documentation, Releases & Health for JavaScript, Release Details. Verify current SDK defaults and exact option names against the docs for your SDK version, as they evolve across major SDK releases.


Part 10. Performance Tracing And Spans.

Performance Tracing: Transactions, Spans, and Distributed Traces.
Tracing turns "the app feels slow" into "this one DB span is 800ms": Instrument a frontend+backend pair, propagate the trace across the network boundary, add a custom span around a slow operation, and read the resulting waterfall to name the culprit.

Tier: Advanced Lesson handle: Enable tracing on a frontend+backend pair, propagate the trace across the network boundary, add one custom span around a slow operation, and read the resulting waterfall to name the single span responsible for most of a request's latency.

Intuition.

Imagine you run a restaurant and a table complains the food arrived cold after forty five minutes. You know something went wrong, but you have no idea where the time was lost. Was it the host seating the table late? The server forgetting to submit the order? The kitchen queue backed up? The runner leaving plates under the heat lamp?

Error monitoring is like reviewing the incident report: you know the final outcome was bad. Tracing is like having a stopwatch on every person in that chain, you can reconstruct the exact sequence and see that the kitchen queue was 38 of those 45 minutes.

In software, a trace is that stopwatch record for a single request as it crosses every service. It is a tree of timed operations. The root of the tree is called a transaction (or root span, in modern Sentry). Each branch and leaf is a span, a named, timed chunk of work with a start time, an end time, and whatever attributes you attached to it. When the request crosses a network boundary, say, a React app calling a Node.js API, the trace tree extends across that boundary as long as you pass the right headers. Both sides end up as branches of the same tree, so the waterfall shows the full story end to end.

The key insight: spans nest by parent child relationship, not by service. A frontend page load span can have a child HTTP request span, which has a child server middleware span, which has a child database query span. The nesting is hierarchical work, not deployment topology.

What's Actually Happening.

The transaction as root span.

In Sentry's current SDK (v8 and later), the concept of a "transaction" and the concept of a "span" are unified. Every trace begins with a root span, historically called a transaction, that represents one complete unit of work from the user's perspective: a page load, an HTTP request handled by a server, a background job execution, or a user interaction. The root span is what shows up as a row in Sentry's Performance view. All other spans are descendants of this root.

When you set tracesSampleRate, you are deciding what fraction of root spans to record. Child spans are only captured when their root span is sampled, you can't sample a child span independently of its root.

Automatic vs. custom spans.

The Sentry SDK ships automatic instrumentation for common operations. For browser JavaScript (browserTracingIntegration), the SDK auto creates root spans for page loads and navigation events, and child spans for fetch/XHR calls, resource loads, and (in some frameworks) component renders. For Node.js, auto instrumentation covers incoming HTTP requests, outgoing HTTP calls, database queries (via ORM or driver integrations), and framework middleware. You get useful traces just by enabling tracing, no manual code needed.

Custom spans are what you add when auto instrumentation doesn't cover a specific operation you care about: a third party API call, an expensive in memory computation, a cache lookup, a file system operation. You wrap the code you want to measure in and everything inside becomes a child span of whatever span is currently active.

The active span and implicit context.

The SDK maintains an implicit "currently active span" on the current async context (using Node.js's AsyncLocalStorage, or a browser equivalent). When you call startSpan, the new span automatically becomes a child of the current active span. You don't need to thread parent references through your call stack, the SDK does this for you. This means any span you start inside an await chain is correctly parented.

Trace propagation across services.

When the browser SDK makes a fetch call, it injects two HTTP headers onto the outgoing request: carries the trace ID, the parent span ID, and the sampling decision. Format.
baggage: carries dynamic sampling context (DSC), metadata like the environment, release, and public key needed to make consistent sampling decisions downstream. This follows the W3C Baggage spec.

On the receiving server, the Sentry SDK reads these headers automatically. If they are present, the server side root span is created as a child of the browser span that made the request. The result: both sides share the same trace ID and appear in the same waterfall. This is distributed tracing, the trace tree spans service boundaries.

If you use server side rendering (SSR), Sentry supports injecting the server's trace context as tags into the initial HTML, which the browser SDK picks up on load, connecting the SSR pass and the client side hydration into one trace.

The headers are what let a browser span and a server span be drawn as one tree instead of two unrelated traces.

How the waterfall works.

The waterfall visualization in Sentry's Trace View displays every span in a trace as a horizontal bar on a shared time axis. The bars are indented by parent child depth. You read it like a Gantt chart:
Horizontal position tells you when the span started relative to the trace start.
Bar width tells you the span's duration.
Vertical nesting tells you the parent child relationship.
Sequential gaps between sibling spans show idle time, the request is waiting for something that isn't instrumented.
Overlapping siblings indicate parallel work.

The largest bar in the waterfall is almost always the root span (it encompasses everything). The diagnostic question is: which direct child of the root consumes the most wall clock time? Then descend: which grandchild consumes the most of that time? Keep drilling until you find the leaf span with the largest unexplained duration, that is the bottleneck.

OpenTelemetry alignment.

Sentry's v8 SDK is built on OpenTelemetry's data model. Spans have attributes (key value pairs attached at creation or any time before the span ends) instead of the old "data" field. Span names follow the OTel semantic conventions for common operations (e.g., http.client.request, db.query). If your stack already emits OpenTelemetry traces, you can route them to Sentry via the OTLP endpoint rather than the Sentry SDK. The waterfall rendering is the same either way.

The Workflow (copy this).

Step 1: Enable tracing in your SDK configuration.

Frontend (React / vanilla browser JS):

tracePropagationTargets controls which outgoing requests get the and baggage headers injected. Only add origins you control, injecting trace headers onto third party APIs leaks your trace IDs and can trigger CORS errors.

Backend (Node.js / Express):

Important: must be the first line of your server entry point. Sentry patches Node.js's HTTP module on init; importing your app logic before Sentry runs means some auto instrumentation will be missed.

Step 2: Verify automatic instrumentation is working.
Run both services locally.
Navigate in the browser, trigger an API call.
In Sentry, go to Performance becomes look for a transaction named after your page route (e.g., ) or your API endpoint (e.g., ).
Click the transaction row becomes open the Trace View becomes verify you see spans from both the browser and the server in the same waterfall. If both sides share a trace ID, propagation is working.

Step 3: Add a custom span around a slow operation.

Use Sentry.startSpan to wrap the operation. The callback pattern guarantees the span ends even if the operation throws.

Synchronous operation:

Asynchronous operation:

The span's start time is when startSpan is called; its end time is when the callback returns (or throws). Duration is computed automatically.

Adding attributes after the span starts (when you don't know the value up front):

Step 4: Add a custom span on the frontend.

The same API works in the browser:

Because fetchProfile and fetchMetrics both call fetch, and browserTracingIntegration auto instruments fetch, those HTTP calls will become child spans of dashboard.load. The waterfall will show them as two parallel bars nested under your custom span.

Step 5: Read the waterfall.

Open Performance becomes click a slow transaction becomes Trace View tab.
Find the root span at the top, its total duration is the wall clock time the user experienced.
Look for the widest child spans directly under the root. One or two of these usually account for 80%+ of the total.
Expand the widest child and look at its children. Common findings:
A single db.query span that is 800ms, the query is missing an index.
Ten http.client.request spans to the same endpoint, sequential, an N+1 pattern.
A large gap between spans with nothing underneath, a code path that isn't instrumented yet.
Hover a span to see its attributes: the SQL text, the HTTP URL, the number of rows returned, whatever you attached.
Note sequential vs. parallel siblings. Sequential siblings that could be parallelized (two independent API calls made one after the other) are easy wins.

Step 6: Confirm the trace is distributed.

In the Trace View, you should see spans labeled with their origin: browser spans and server spans appear together in the same tree. Look for:
A pageload or navigation root span at the top (browser origin).
Under it, an http.client.request span for your API call (browser origin, auto instrumented).
As a child of that: (server origin), this is where the headers were received and the server side trace was stitched in.
Under the server span: any DB, cache, or outgoing HTTP spans the server auto instrumented.

If you only see browser spans or only see server spans, propagation failed, see the Pitfalls section.

Produce the Artifact.

Here is a minimal working frontend+backend pair with one custom span each. Fill in your DSN, your API origin, and the operation you want to time.

(first import in entry point)

What you should see in the waterfall after wiring this up:

The culprit is obvious: 760ms in a single DB query. Fix the query, reload, see the waterfall change.

Pitfalls.

Forgetting tracePropagationTargets on the frontend

By default, the browser SDK does not inject and baggage headers onto any outgoing request. You must explicitly allow your API origin. If you forget, every API call appears as an isolated server side transaction, you see the server span but it is not connected to the browser span that triggered it, and the waterfall is split across two unrelated traces.

Fix: add your API origin (or a regex matching it) to tracePropagationTargets. Test by checking the header in browser DevTools becomes Network tab on any API call.

Importing your app before instrument.js on the server

Node.js patches need to run at process startup before any modules that use the patched APIs are loaded. If you before, the HTTP instrumentation may not fire for some requests.

Fix: instrument.js must be the first import. In ESM projects, use the Node flag to force it to load before anything else.

CORS errors caused by trace headers on third party requests

If your tracePropagationTargets is too broad (e.g., ), Sentry will inject and baggage onto every outgoing fetch, including calls to third party APIs. Those APIs will reject the request with a CORS preflight failure because the headers are unknown.

Fix: be specific. List only the origins you control.

startTransaction (v7 API) vs. startSpan (v8 API)

In Sentry SDK v7, the custom instrumentation API was and you called manually. In v8, this API was removed. The replacement is, which uses a callback and always ends the span, you can never forget to call. If you are copying code from older blog posts or Stack Overflow answers, check whether they use startTransaction; that code will not compile against v8.

Sampling the frontend at 1.0 but the backend at 0.1

If you sample 100% of browser spans but only 10% of server spans, Sentry cannot always stitch the two sides together. The browser span lands in Sentry, but the server transaction was dropped. The trace appears broken, you see the browser side but not the server work.

Fix for a connected frontend+backend: use the same tracesSampleRate on both sides, or implement a tracesSampler function (covered in L07) that honors the incoming sampling decision from the header instead of re rolling the dice. The sampled flag in the header tells the downstream service whether the upstream already decided to record this trace.

"I added custom spans but they don't show up"

The most common cause: there is no active root span on the current async context when your custom span runs. This happens when code runs outside any request handler, for example, in a startup script, a cron job, or a module level await. There is no parent to attach to, so the span has no trace and is dropped.

Fix: ensure your custom span runs inside an existing transaction. For background jobs, use Sentry.startSpan with as a top level call to create both the root span and your child span in one go. Or check whether returns something before you call startSpan in library code.

Reading the waterfall wrong: mistaking sequential for parallel

In the waterfall, two spans that share the same vertical depth are siblings, but they may be sequential (one starts after the other ends) or parallel (they overlap). Parallel work is a win; sequential work that could be parallel is a fix opportunity. Before concluding that a span "caused" the latency, check whether it was actually on the critical path or whether it ran concurrently with something else.

Terms Used.

Trace
The complete record of a single request's journey through your system. A tree of spans sharing a common trace ID. Begins when the first root span is created and ends when the last span in the tree ends.

Root span (transaction)
The top level span in a trace. Represents one end to end unit of work from the system's perspective, a page load, an HTTP request handled by a server, or a background job. Historically called a "transaction" in Sentry v7 and earlier; in v8 it is unified with the span model. The sampling decision is made at the root span level.

Span
A named, timed unit of work within a trace. Has a name, a start timestamp, an end timestamp, a span id, a parent span id, and a set of attributes. Spans nest by parent child relationship to form the trace tree.

Automatic instrumentation
Spans the SDK creates without any code changes from you, HTTP request/response cycles, database queries, framework middleware transitions. Enabled by adding the relevant integration (e.g., browserTracingIntegration, httpIntegration, prismaIntegration).

Custom span
A span you add explicitly by calling around code you want to time. Use this to measure business logic operations that auto instrumentation doesn't know about.

The primary v8 API for creating a custom span. Starts a span, runs the callback (sync or async) with the span as the active context, ends the span when the callback returns or throws, and returns the callback's return value. Never requires a manual call.

Attaches a key value pair to a span after it has been started. Values can be strings, numbers, or booleans. Attributes make spans searchable and add context visible in the waterfall detail pane.

Distributed trace
A trace that spans multiple services or processes. The trace tree extends across network boundaries via HTTP headers ( and baggage), allowing you to see frontend work and backend work in the same waterfall.

header
HTTP header injected by the browser (or upstream service) SDK onto outgoing requests. Contains the trace ID, parent span ID, and sampling decision. The downstream SDK reads this to attach its spans as children of the upstream span.

baggage header
HTTP header carrying Dynamic Sampling Context (DSC), metadata needed for consistent sampling decisions across services. Follows the W3C Baggage spec. Travels alongside.

tracePropagationTargets
SDK configuration option that controls which outgoing HTTP request URLs receive the and baggage headers. Accepts strings (matched as substrings) or RegExps. Only set origins you control.

tracesSampleRate
A number from 0.0 to 1.0 controlling what fraction of root spans are recorded and sent to Sentry. A value of means 10% of traces are recorded. Applies to root spans only; child spans follow the decision made by their root.

Waterfall view
Sentry's visualization of a trace. A horizontal bar chart where each bar is a span, aligned to a shared time axis, indented by parent child depth. Reading the waterfall reveals which spans are on the critical path and which child is responsible for most of the root span's duration.

Sampling decision propagation
The mechanism by which the upstream service's sampling decision is communicated downstream via the header's sampled flag (1 = record, 0 = drop). Downstream SDKs should honor this rather than re rolling the dice, keeping distributed traces whole.

Dynamic Sampling Context (DSC)
Metadata attached to a trace at its origin, environment, release, public key, etc., and propagated in the baggage header. Sentry uses DSC to apply consistent server side sampling rules and to associate trace data with the correct release.

OpenTelemetry (OTel)
A vendor neutral observability standard that Sentry's v8 SDK is built on. Sentry spans follow OTel's span data model. If you already emit OTel traces, you can send them to Sentry via OTLP without the Sentry SDK.

Going Deeper.

Read next:
Sentry: Set Up Distributed Tracing (JavaScript)
Sentry: Custom Instrumentation
Sentry: New Tracing APIs (v7 becomes v8 migration)
Sentry: Trace View
W3C Baggage spec, for understanding what baggage carries

Experiment: Find the slowest span in a real waterfall in your app. Add one span.setAttribute to it so that the next time it's slow, you have the data you need to diagnose it (e.g., the query SQL, the number of results, the user ID).

Bridge to L07, Sampling Strategy:
You now know how to capture traces. The next question is which traces to capture. At any real traffic volume, is unaffordable, you will exhaust your quota on uninteresting requests while missing the slow ones. L07 teaches you to design a sampling policy that spends your trace budget where it matters: high value endpoints get higher rates, health checks get zero, and the sampled flag in ensures downstream services stay in sync with the upstream decision rather than fragmenting traces mid flight.


Part 11. Sampling Strategy.

Sampling Strategy: tracesSampleRate vs. tracesSampler.
Spend your trace budget where it matters: Uniform random sampling wastes quota on noise; a sampler function lets you over sample what's important and nearly ignore what isn't, while keeping distributed traces whole.

Tier: Advanced Lesson handle: Replace a flat tracesSampleRate with a tracesSampler that down samples a noisy health check route to near zero while keeping checkout path transactions at a high rate, and verify the parent decision is honored so cross service traces stay intact.

Intuition.

Imagine you run a coffee shop with ten baristas, and you want to record every customer interaction to study service quality. If the shop serves 10 customers a day, recording everything is easy. If it serves 50,000 customers a day, you physically cannot watch every transaction, you have to sample.

The naive approach: flip a coin for every customer. One in ten gets recorded. Simple, but now you've recorded a thousand people ordering drip coffee and only two people who had a complicated bespoke order that later went wrong. You burned your recording budget on the boring majority and have almost nothing on the edge cases that matter.

The smart approach: you station a recorder at the espresso bar full time, ignore the self serve drip station almost entirely, and always keep recording whenever a manager steps in, because that signals something unusual is happening.

That's what tracesSampler lets you do. Instead of one number for the whole shop, you write a function that looks at each incoming customer (transaction) and returns the probability of recording it. You make the decision per transaction, and you can read anything you know about the transaction at the moment it starts, the route name, a custom attribute someone stamped on it, or whether the upstream service already decided to record.

The critical extra rule: if a customer arrived as part of a group (a distributed trace), the group must either all be recorded or all be dropped. Half a group is useless, you'd have a receipt from the front of the shop with no record of what happened in the kitchen. So when the upstream service has already made a sampling decision, you inherit it rather than re rolling the dice.

What's actually happening.

The two knobs.

Sentry's performance SDK exposes two mutually exclusive configuration options for controlling trace volume:

tracesSampleRate, a single float between and applied uniformly to every transaction. Set it to and roughly one in ten transactions is sent. This is a probability, not a quota: you will not get exactly 10% every minute, but the long run average converges there. It is fast to configure and easy to reason about, but it treats a ping identically to a mutation.

tracesSampler, a function you provide that receives a samplingContext object and must return a number between and (or a boolean true/false as shorthand for 1.0/0.0). The SDK calls this function once per transaction, at the moment the transaction is started. The return value is the probability that this specific transaction will be sampled.

These two options are mutually exclusive. If you provide tracesSampler, the SDK ignores tracesSampleRate entirely. tracesSampler takes precedence in all cases. Do not set both; pick one.

The samplingContext object.

When the SDK calls your tracesSampler, it passes a single argument, samplingContext, which carries everything the SDK knows about the transaction at start time. The key fields (JavaScript SDK, but other SDKs mirror this shape):

Other SDKs expose the same concepts under slightly different names, Python uses, Java uses, but the shape is the same. Verify against your SDK's docs for exact field names.

Precedence: the exact order the SDK evaluates.
If a sampling decision was passed directly to startTransaction (or the span creation API), that decision wins and nothing else is consulted.
If tracesSampler is defined, the SDK calls it and uses its return value. The sampler can read parentSampled and choose to honor or override it, but the sampler's return value is final.
If tracesSampler is not defined but there is a parentSampled value, the SDK inherits the parent decision automatically.
If none of the above apply, the SDK falls back to tracesSampleRate.
If tracesSampleRate is also not set, no transactions are sent at all.

This precedence chain means tracesSampler is the most powerful knob, and skipping it causes you to fall through to parent inheritance, then rate, then zero.

Five checks, in order, each one that matches short circuits the rest.

Head based sampling and why distributed traces can fragment.

Sentry uses head based sampling: the sampling decision is made once, at the root span of a trace (the "head"), and then propagated to every downstream service via trace headers ( and baggage). Every SDK that receives those headers can read parentSampled from them.

If your downstream service re rolls the dice independently, ignoring parentSampled, you get trace fragmentation: the front end captured the transaction, the API service didn't, the database service did. You have orphaned spans with no root. The waterfall view in Sentry becomes useless because the connective tissue is missing.

The fix is simple: whenever parentSampled is defined (meaning you're mid trace, not the head), return it verbatim from your tracesSampler. Let the head service control the budget; everyone else follows.

Relay dynamic sampling (server side).

What the SDK does is client side head based sampling: the decision is made before the event leaves the application. Sentry also operates Relay dynamic sampling at ingest. Relay can apply additional rules, boosting error traces, retaining traces from new releases, or applying organization level rate limits, after the SDK has already made its decision. Relay's rules only affect events that reach it; they cannot recover traces you dropped in the SDK.

For most teams, getting SDK level sampling right is the primary lever. Relay dynamic sampling is a secondary layer available on Team plans and above (check current pricing, this changes). The key conceptual difference: SDK sampling is deterministic and free, Relay sampling is server side and plan gated.

The workflow (copy this).

Goal: Replace a flat tracesSampleRate with a tracesSampler that:
Drops health check routes to near zero (say, 0.5% / 1 in 200)
Keeps checkout path transactions at a high rate (say, 50%)
Applies a reasonable default (say, 5%) to everything else
Always inherits the parent sampling decision when mid trace

Step 1, Identify your noisy and important routes.

Before writing code, pull up Sentry's Performance view or your server access logs and find:
Routes that fire constantly but carry no signal (health checks, liveness probes, static asset fetches)
Routes where finding a problem early is worth the cost (checkout, payment, auth, data mutations)
Everything else (the long tail)

Write these down. You need real route names, not guesses.

Step 2, Remove tracesSampleRate from your Sentry init.

Find your call. Remove or comment out tracesSampleRate. Leaving both set will silently discard your tracesSampleRate anyway (the sampler wins), but having dead config is confusing.

Step 3, Add tracesSampler to your Sentry init.

See the artifact section below for the full implementation. The essential pattern is:

Step 4, Deploy to a staging environment.

Verify two things before production:
Noisy routes are generating far fewer traces (check Sentry's Performance tab, filter by transaction name)
Checkout path traces are appearing at the expected rate
A cross service trace (trigger a real checkout flow end to end) shows all services in the waterfall

Step 5, Verify parent decision inheritance across services.

You need at least two services instrumented with Sentry. Start a transaction in Service A at your high rate route. In Service B (called by A), confirm that even if Service B's tracesSampler would normally return a low rate, the trace still appears in Sentry intact because parentSampled was true and was returned verbatim. The practical check: look at the Sentry trace detail view and confirm all service spans are present under one trace ID.

Step 6, Tune rates based on data.

After a few days, check your Sentry quota consumption vs. your transaction counts. Adjust the rates. The goal is: enough traces to answer "is the checkout path healthy?" and "why is this endpoint slow?", not completeness.

Produce the artifact.

This is a production ready tracesSampler for a Node.js/Express backend. Adapt the route names and rates to match your actual application. The pattern is identical for Python, Java, and other SDKs, only the field names in samplingContext differ slightly.

Python equivalent (for a Django/Flask service that calls or is called by the Node service):

What to adjust for your situation:

Pitfalls.

Pitfall 1: Setting both tracesSampleRate and tracesSampler.

Symptom: You set and add tracesSampler, but the rate seems off and you're confused which is active. Cause: tracesSampler silently wins, making tracesSampleRate dead config. Fix: Remove tracesSampleRate the moment you add tracesSampler. One or the other.

Pitfall 2: Ignoring parentSampled in a downstream service.

Symptom: Your trace waterfall in Sentry shows spans from Service A and Service C but a gap where Service B should be, a broken chain. Cause: Service B's tracesSampler returned its own low rate and happened to drop a trace that Service A had already decided to keep. Fix: Always check first and return it verbatim. This is the single most important rule for distributed systems. The helper is a clean idiom for this if your SDK provides it.

Pitfall 3: Returning true or false instead of a number where a number is expected.

Symptom: Unexpected sampling behavior; some SDKs accept booleans, others require a float. Cause: The JavaScript SDK accepts true (= 1.0) and false (= 0.0) as convenience shorthand, but Python's traces sampler expects a float between 0 and 1. Fix: Prefer returning numeric rates (e.g., ) for consistency across languages. Reserve booleans for the JS SDK only.

Pitfall 4: Using route names that don't match what the SDK actually sets as the transaction name.

Symptom: Your health check rule never fires; health check traces keep flooding in. Cause: The SDK may set the transaction name to, or something else depending on your framework integration and configuration. Fix: Add a temporary log inside tracesSampler to print samplingContext.name for a few minutes in development, then match your rules against what you actually see.

Pitfall 5: Thinking tracesSampler applies to error events.

Symptom: You set everything to to disable tracing, but errors still appear. Cause: Error events (exceptions, crashes) are captured through a completely separate pipeline from performance traces. tracesSampler only controls whether a performance trace/transaction is recorded. Error capture is controlled by sampleRate (not tracesSampleRate). Fix: This is actually the intended behavior, understand that tracing and error capture are orthogonal. Don't set tracesSampler to 0 expecting it to suppress errors.

Pitfall 6: Setting the default too high and blowing quota.

Symptom: Your bill spikes or Sentry starts rate limiting you within days of shipping tracesSampler. Cause: The "default for everything else" case is catching far more traffic than expected, maybe a new route was added, maybe traffic grew. Fix: Start conservative (1, 5% default). Specific high value routes can go higher. Also: check Sentry's Usage & Stats page to see which transaction names are generating the most volume before writing rules.

Pitfall 7: Assuming Relay dynamic sampling replaces SDK sampling.

Symptom: You skip SDK sampling, relying on Relay to handle it. Cause: Relay dynamic sampling operates after events arrive at the Sentry ingest pipeline. Events you never send don't consume your SDK's outbound bandwidth, but they do count toward your plan quota once they arrive at Relay. Dropping at the SDK is always cheaper than dropping at Relay. Fix: Do both, SDK sampling for cost, Relay rules for intelligent retention of error bearing traces that would otherwise be dropped.

Terms used.

tracesSampleRate, A single float (0.0, 1.0) that sets a uniform random probability for sampling every transaction. Simple, blunt, no per route control.

tracesSampler, A user provided function that receives samplingContext and returns a per transaction sampling rate. Mutually exclusive with tracesSampleRate; takes precedence when both are present.

samplingContext, The object passed to tracesSampler at transaction start. Contains the transaction name (name), initial span attributes (attributes), and the upstream sampling decision (parentSampled). Exact field names vary slightly by SDK, verify in your platform's docs.

parentSampled, A boolean (or undefined if there is no incoming trace) indicating whether the upstream service decided to sample the current trace. Returning this value verbatim from your sampler is how you keep distributed traces whole.

Head based sampling, The architectural pattern where the sampling decision is made once, at the root/head span of a trace, and then propagated downstream via trace headers. All services in the trace should respect the head's decision.

Trace fragmentation, What happens when a downstream service makes an independent sampling decision that conflicts with the head's decision, producing a trace where some services are captured and others are dropped. The waterfall view becomes unusable.

Relay dynamic sampling, A server side sampling layer inside Sentry's ingest pipeline (via the Relay proxy) that can apply additional retention rules after events arrive, for example, always keeping traces that contain errors even if the sampling rate would drop them. This operates after SDK level sampling, not instead of it.

Trace budget, Informal term for the finite volume of traces an organization can afford to send and store, constrained by cost (plan quota) and signal to noise ratio. Good sampling strategy = spending the budget where it buys the most insight., A utility method on samplingContext (JavaScript SDK) that returns parentSampled if defined, otherwise returns the fallback number. A clean idiom for the "honor parent, else use default" pattern.

Going deeper.

Read next in this series: L08, Alerting That Pages Only on Real Signal. Now that you're keeping only the traces that matter, the next step is ensuring your alert rules are scoped tightly enough that the alerts those traces trigger are worth waking someone up for. The sampling strategy you built here is the prerequisite: alerts on noisy, unsampled data produce alert fatigue; alerts on a curated trace set can be trusted.

Official references (verify for your SDK version):
JavaScript: Configure Sampling, Sentry for JavaScript
Python: Sampling, Sentry for Python
Node.js: Sampling, Sentry for Node.js
Developer docs (SDK internals): Sampling, Sentry Developer Documentation
Dynamic Sampling Context: DSC, Sentry Developer Documentation

Practical exercises:
Observe before tuning. For one week, run with and export a breakdown of transaction names by volume from Sentry's Performance tab. Then write your tracesSampler rules against real numbers, not guesses.
Test the parent decision. Set up a contrived scenario: configure Service B with a tracesSampler that would normally return for all requests. Trigger a trace from Service A (which samples at 1.0). Confirm Service B's spans still appear in the waterfall. Then break it: comment out the parentSampled check in Service B and repeat. Observe the fragmentation. This makes the rule visceral.
Simulate a traffic surge. In a load test, send 10x normal health check traffic and confirm the health check rule absorbs the volume without pushing trace counts up proportionally. This validates your near zero rate actually works.


Part 12. Alerting That Pages Only On Signal.

Alerting That Pages Only on Real Signal.
An alert that fires on noise gets muted, and a muted alert is worse than none: You learn the two alert families and when each fits, then build alerts scoped by environment and threshold so paging correlates with real user pain, the core of an on call setup people actually trust.

Tier: Expert Lesson handle: Build one issue alert (page on a brand new high frequency error in prod only) and one metric alert (warn then critical as error rate or p95 crosses thresholds), route each to the right place, and justify why neither will fire on routine noise.

Intuition.

Imagine a hospital with two kinds of alarms. The first kind fires whenever a specific patient's heart monitor crosses a threshold, that patient, that device, that condition. The second kind fires when the aggregate stats for the whole ward deteriorate, average O2 saturation is falling, or the number of patients in distress has climbed above three. Both alarms are valid. But if you wired them badly, the per patient alarm blaring for every routine blood pressure reading, the ward alarm muted because nurses silenced it two years ago after too many false positives, neither would save lives.

Sentry alerting works the same way. There are exactly two families:

Issue alerts fire on a specific issue matching specific conditions, the equivalent of the per patient alarm. They ask: "Did this one grouped problem just cross a threshold I care about?" They are event driven: every time Sentry receives an event, it checks whether the issue that event belongs to now satisfies your rule's conditions.

Metric alerts fire when an aggregate measurement across all events in a project crosses a threshold over a rolling time window, the ward level alarm. They ask: "Is the overall health of this project degrading right now?" They are time series, driven: Sentry computes the metric continuously and fires when the value exceeds your critical or warning threshold.

The alert that wakes you at 3 AM had better be the patient whose heart stopped, not a nurse clicking a call button. That means you must know which family to reach for, how to scope the rule tightly, and how to set thresholds that separate real pain from routine variance.

What's actually happening.

Issue alerts under the hood.

When Sentry receives an incoming event it:
Fingerprints the event and routes it into an issue (the grouping machinery from L03).
Evaluates every active issue alert rule for that project, in order.
For each rule it checks the When condition (the trigger), then the If conditions (the filters), then fires the Take these actions block if both match.

The three part structure is important to understand precisely:

When (trigger), what change in the issue's state or count causes evaluation:
A new issue is created, fires exactly once, the moment Sentry first sees an issue. This is the most common source of alert fatigue; unconstrained, it fires for every trivial error.
The issue is seen more than N times in interval, fires when the per issue event count crosses a threshold within a window (1m, 5m, 15m, 1h, 1d, 1w, 30d).
The issue is seen by more than N users in interval, same shape but counts affected users rather than raw events.
The issue changes state, fires on transitions like resolved becomes unresolved (regression) or when an issue is first seen again after resolution.
Issue priority changes, a newer addition; Sentry's AI powered priority system can change an issue's priority automatically, and this trigger lets you act on that.

If (filters), predicates that narrow which events qualify:
Issue is older/newer than N days, exclude ancient issues from frequency alerts.
The issue has happened N or more times, a cumulative floor, separate from the windowed trigger.
The event's tags match, e.g., or any custom tag from your SDK.
The event's attribute matches, e.g., error message contains a string.
The issue is assigned / unassigned, useful for routing to the owning team.

Take these actions, what happens when the rule fires:
Notify a Slack channel, PagerDuty service, email, webhook, or an owner defined by code ownership rules.
Create a ticket in Jira, Linear, or similar.
You can configure whether ANY one condition or ALL conditions must be met (AND vs. OR logic across filters).

An important subtlety: Issue alert rules have a per issue cooldown. After firing for a given issue, the rule will not fire again for that same issue until the cooldown expires (by default around one hour for frequency based rules, though this can vary). This prevents a single noisy issue from spamming you every minute. The cooldown is tied to the issue, not to the rule globally.

Metric alerts under the hood.

Metric alerts are architecturally different. They do not care about individual issues at all. They aggregate raw events across your project, or a filtered subset, and compute a function over a rolling time window. The result is compared against your threshold continuously.

The anatomy of a metric alert rule:
Metric, what to measure. Options include:
Number of errors, raw event count.
Number of unique users affected, distinct user identities.
Failure rate, the fraction of transactions that end with an error status.
p50 / p75 / p95 / p99 / p100 latency, percentile transaction duration.
Apdex, a normalized score of user satisfaction based on a target latency.
Custom metrics, if you emit numeric metrics via the Sentry SDK's metrics API.
Function, the aggregation applied: count, failure rate, etc. For some alert types the function is fixed; for others you choose it.
Filter, optional tag or attribute filters that narrow which events feed the metric. For example, isolates one endpoint; restricts to prod.
Time window, the rolling window over which the aggregation runs. Valid values as of the time of writing: 1m, 5m, 15m, 1h, 1d, 1w, 30d. Shorter windows react faster but are noisier; longer windows are smoother but slower to detect.
Triggers, one critical threshold and optionally one warning threshold. Warning fires first; critical fires if the metric deteriorates further. Recovery happens when the metric falls back below the threshold.
Actions, per trigger. Warning and critical can route to different places (e.g., warning becomes Slack channel, critical becomes PagerDuty).

Resolution: When the metric drops back below the threshold, Sentry sends a resolution notification automatically. For PagerDuty, if you only set a critical trigger (no warning), the incident auto resolves in PagerDuty when Sentry resolves. If you have a warning trigger as well, the PagerDuty incident may need manual resolution because the warning state does not map cleanly to PagerDuty's resolved state, check current Sentry docs for the exact behavior, since this integration detail has changed across versions.

The default filter: When you create a new metric alert, Sentry adds by default, meaning archived or resolved issues do not feed the metric. This is almost always what you want, but it is removable if you need to track total event volume regardless of issue state.

Why the two families exist.

The key tension is: issue alerts are issue scoped, metric alerts are project scoped.

If you want to be paged when a specific, newly introduced bug appears and is hitting users rapidly, use an issue alert, you care about that individual problem.

If you want to be paged when the overall error rate of your checkout flow doubles, regardless of which issues are responsible, use a metric alert. You may not care that there are 15 distinct issues; you care that something systemic has gone wrong.

Metric alerts also handle performance monitoring, which has no analog in issue alerts. There is no "issue" for "p95 latency went from 180ms to 900ms across all checkout transactions." That is purely a metric alert use case.

The workflow (copy this).

Phase 1: Build the issue alert, new high frequency error in prod only.

Step 1: Navigate to alert creation.

Go to Alerts in the left sidebar of your Sentry project, then Create Alert Rule. Select Issues as the alert type.

Step 2: Set the trigger (When).

Choose: The issue is seen more than N times in interval

Set a threshold that separates signal from noise for your project. For a low traffic service, "more than 10 times in 5 minutes" may be meaningful. For a high traffic API, "more than 100 times in 1 minute" may be more appropriate. Start with a threshold that corresponds to roughly 1% of your normal request volume as a rough heuristic, then tune it. Do not leave the trigger as A new issue is created, that fires for everything, including development noise.

Step 3: Set the filters (If).

Add two filters:
The event's tags match: environment equals production, this is the single most important filter. Staging and development errors should not page anyone.
The issue is newer than, prevents old, already known issues from re firing the alert when they have a traffic spike. You want this alert to surface newly introduced bugs, not archaeology.

Optionally: if you have code ownership rules configured, add a filter by assignee or team to narrow the alert to the owning team rather than all project members.

Step 4: Set the action (Take these actions).

For a critical new high frequency error in production, route to your incident response channel immediately:
Add action: PagerDuty becomes select your on call service (appropriate for high severity pages).
Add action: Notify a Slack channel becomes your or channel.

Step 5: Set the environment.

At the top of the rule form there is an Environment dropdown (separate from the tag filter). Set it to production. This scopes the entire rule's event evaluation to the production environment, as a belt and suspenders complement to the tag filter.

Step 6: Name and save.

Give it a name that includes context. Turn it on. Note the rule ID for your records.

Phase 2: Build the metric alert, warn then critical on error rate.

Step 1: Navigate to alert creation.

In Alerts, click Create Alert Rule, then select Metrics (or Number of Errors as the metric type, depending on your Sentry plan and UI version).

Step 2: Choose your metric and function.

Select Number of Errors with the count function, or for a rate based alert, select Error rate (which Sentry computes as errors divided by total transactions in the window, check current docs for exact availability since the UI labels change across versions).

If you want a latency alert instead, choose Throughput / Performance becomes p95(transaction.duration) and specify a transaction filter like.

Step 3: Set the time window.

For error rate: 5 minutes is a reasonable starting point. It reacts fast enough to catch a bad deploy within one deploy monitoring cycle, but smooths over brief spikes from cron jobs or batch operations.

For p95 latency: 15 minutes is often better, latency distributions are noisier, and a 15 minute p95 is a more stable indicator of real degradation than a 1 minute p95.

Step 4: Set the filter.

Add. Optionally add a transaction filter if this alert is for a specific critical path.

Step 5: Set warning and critical thresholds.

This is the most consequential decision in the alert. Think in terms of baselines:
Establish your normal error count over a representative 5 minute window during peak traffic. Call this your baseline B.
Set Warning at 2 no B, something is going wrong, but it might be transient.
Set Critical at 4 no B, this is clearly bad and needs immediate response.

For p95 latency:
If your normal p95 is 200ms, Warning at 500ms, Critical at 1000ms is a reasonable starting structure. Adjust to your SLO.

The exact numbers depend on your traffic pattern. The point is to establish them from data, not intuition, and to revisit them after your first few real incidents to calibrate.

Step 6: Set actions per threshold.
Warning trigger becomes Slack channel. This is informational, an engineer should look, but no one needs to be woken up.
Critical trigger becomes Slack channel  AND PagerDuty on call service. This is the page.

This two channel split is the key architectural decision: it preserves the value of both signals. If warning and critical go to the same channel, engineers eventually learn to ignore all of them because most are recoverable without action.

Step 7: Name and save.

Something like. This name encodes enough information that an on call engineer can understand the rule's intent without opening it.

Phase 3: Validate both alerts before you rely on them.

Test the issue alert:
Deliberately trigger a high frequency error in production (or a staging environment that mirrors your alert rule's filter). Watch the issue appear in Sentry and confirm the alert fires. If you cannot trigger a real error safely, use the Sentry API to send test events. Confirm the notification arrives in the correct Slack channel and PagerDuty service.

Test the metric alert:
Metric alerts can be harder to fire on demand. Sentry provides a Send Test Notification option in the alert rule detail view, use it to confirm the routing is wired correctly, even if it does not exercise the threshold logic. For full threshold testing, coordinate a controlled load test or deploy a deliberate error injection for a short window.

Check resolution:
Confirm that when the error rate drops, Sentry sends a resolution notification to the same channels. Resolution notifications are as important as firing notifications, without them, engineers do not know when an incident is over.

Produce the artifact.

Below are two reference configurations. Treat these as specifications to fill in with your actual project values.

Issue alert, new high frequency error in production.

Why this does not fire on noise:
The frequency threshold filters out one off errors and low volume issues.
The "newer than 7 days" filter prevents known issues from re paging.
The environment filter prevents dev/staging noise from reaching on call.
The per issue cooldown prevents a single noisy issue from generating repeated pages within an hour.

Metric alert, error rate warn then critical.

Why this does not fire on noise:
Both thresholds are derived from observed baselines, not guesses.
The 5 minute window smooths single event spikes (a one off error does not move the needle).
Warning and critical are separated by a significant margin, giving engineers time to investigate before critical fires.
Resolution is automatic, so the channel does not accumulate stale firing notifications.

Pitfalls.

Pitfall 1: Using "A new issue is created" as your primary trigger.

This is the default trigger in the issue alert UI and the single biggest source of alert fatigue. Every new fingerprinted error fires it, including development noise that slipped past your environment filter, third party SDKs throwing warnings, and bots probing your app. Unless you apply extremely tight filters (environment + assignee + specific tag values), this trigger will erode trust in your alerting within days.

Fix: Replace with "is seen more than N times in interval." The threshold gates out one off and low volume errors. Reserve "new issue created" for manual review workflows, not paging.

Pitfall 2: Not scoping to environment.

An issue alert rule without an environment scope evaluates events from all environments. A developer running the app locally, a CI pipeline running integration tests, and a staging deployment all feed into the same alert rule. You will page on call for a test error.

Fix: Set the Environment dropdown at the top of the issue alert rule form, AND add an environment tag filter in the If block. Two layers of defense, because the dropdown and the filter behave slightly differently in edge cases (particularly when events are sent without an environment tag).

Pitfall 3: Metric alert thresholds set by intuition rather than baseline.

Setting critical at "more than 100 errors in 5 minutes" without knowing your normal rate means either the alert never fires (threshold too high) or fires constantly during normal traffic spikes (threshold too low). Either outcome destroys trust.

Fix: Before creating the alert, look at your error count charts in Sentry for the past two to four weeks. Identify your peak normal value. Set warning at roughly twice that, critical at roughly four times. Revisit after your first real incident: did the alert fire at the right moment? Too early? Too late?

Pitfall 4: Warning and critical routing to the same channel.

If warning fires to, engineers learn that messages in are not always critical. Attention drifts. When a real critical fires, it is in a channel already full of warnings that resolved on their own.

Fix: Separate channels (or separate PagerDuty escalation policies) per severity. Warning is informational; critical is a page. The moment you conflate them, you have rebuilt the alert fatigue problem in a new location.

Pitfall 5: No resolution notification configured or noticed.

Engineers sometimes treat alert channels as append only logs. An incident fires, gets handled, and then the alert channel still shows the firing notification at the top of their screen the next morning. Without a resolution notification, it is unclear whether the incident is ongoing.

Fix: Confirm that resolution notifications are enabled (they are by default for metric alerts). For issue alerts, check whether "Resolve" notifications are enabled under the action configuration. Build a habit of looking for the resolved message before declaring an incident closed.

Pitfall 6: Forgetting the per issue cooldown on issue alerts.

Issue alert rules do not fire for the same issue every time a new event comes in, they observe a cooldown period after firing. This is good for noise control, but it can surprise you: if you test your alert rule and then immediately try to trigger it again, it will silently not fire. Engineers sometimes conclude the rule is broken and start debugging the wrong thing.

Fix: Know the cooldown exists. After testing, wait for the cooldown to expire before testing again, or create a new issue (different fingerprint) for the second test.

Pitfall 7: Issue alerts on old, known issues.

A long standing issue that has always been present at low volume might spike during a traffic event, a product launch, a sale, a viral moment. Without the "issue is newer than N days" filter, your "new high frequency error" alert fires for an error your team already knows about and has deliberately decided not to fix yet. You wake someone up for a known acceptable issue.

Fix: Add "issue is newer than 7 days" (or a threshold appropriate to your team's triage SLA) to any issue alert meant to surface newly introduced bugs. For regression alerting specifically (re detecting issues that were marked resolved), use the "issue changes state" trigger instead.

Pitfall 8: Routing all alerts to one person.

If you configure the action as "email the project owner," you have created a single point of failure and a very tired project owner. Alerts during off hours will be missed.

Fix: Route to a Slack channel that the whole team monitors, and for critical alerts route to a PagerDuty service with an escalation policy, if the primary on call does not acknowledge within N minutes, it escalates to a secondary. This is the core of a real on call rotation.

Terms used.

Issue alert, An alert rule that fires when a specific Sentry issue (a group of related events) matches configured trigger conditions and optional filters. Operates on individual issues, not aggregate project metrics.

Metric alert, An alert rule that fires when an aggregate metric computed across all events in a project (or a filtered subset) crosses a threshold over a rolling time window. Operates on project wide measurements, not individual issues.

Trigger (issue alert), The "When" condition of an issue alert: the state change or count threshold that initiates evaluation. Examples: "a new issue is created," "the issue is seen more than N times in interval," "issue changes state."

Filter (issue alert), The "If" conditions of an issue alert: predicates applied to the issue or its events that must also be true before the alert fires. Examples: environment tag matches, issue is newer than N days, issue is assigned to a specific team.

Action, The notification step that fires when an alert's conditions are met. Actions include notifying Slack channels, PagerDuty services, email addresses, webhooks, and code ownership, based routing.

Warning threshold, The first, less severe threshold in a metric alert. When the metric crosses this, a lower urgency notification fires (typically Slack only). Signals "pay attention" without requiring immediate response.

Critical threshold, The higher, more severe threshold in a metric alert. When crossed, the highest urgency notifications fire, including PagerDuty. Signals "respond now."

Time window, The rolling interval over which a metric alert aggregates data. Valid values include 1m, 5m, 15m, 1h, 1d, and others (check current docs for the full list). Shorter windows are more reactive but noisier; longer windows are smoother but slower.

Resolution notification, An automatic notification sent when a metric alert's metric drops back below its threshold, signaling the incident has ended.

Per issue cooldown, The period after an issue alert fires during which it will not fire again for the same issue. Prevents a single noisy issue from generating repeated pages in rapid succession.

Environment scope, The environment setting on an alert rule (separate from tag filters) that limits which events feed into the rule's evaluation. Setting this to production is the primary defense against dev/staging noise.

Failure rate, The fraction of transactions that end with an error status, computed as. A core metric alert measurement for API health.

Apdex, Application Performance Index. A standardized score (0, 1) that measures what fraction of transactions satisfy a target latency threshold, partially satisfy it (within 4 no the target), or are frustrating (beyond 4 no ). Higher is better.

p95 latency, The 95th percentile transaction duration: the value such that 95% of transactions complete faster. A common performance SLO target because it captures tail latency without being dominated by rare extreme outliers.

Code ownership routing, Sentry's ability to route alert actions to the team or individual assigned to the affected code based on CODEOWNERS style rules. Ensures alerts go to the team responsible for the breaking code without manual assignment.

Going deeper.

Study next:
Sentry Alert Rules API, The UI exposes most options, but understanding the API schema reveals capabilities the UI does not surface, and enables infrastructure as code alert management. Read and in the Sentry API docs.
Ownership Rules and Code Ownership, Alert routing is only as good as your ownership mapping. Read the Sentry docs on CODEOWNERS integration and ownership rules to make alert routing automatic rather than manual.
Sentry Workflow and Escalation, Sentry has a workflow feature (separate from alerts) for issue triage and escalation. Understanding how issues move through states (new becomes in progress becomes resolved becomes regressed) and how that interacts with alert triggers unlocks more sophisticated on call designs.
On call practices (external), The alerting tooling is only one third of an on call setup. Read Google's SRE book chapters on on call and alerting philosophy ("My Philosophy on Alerting" by Rob Ewaschuk in particular) to understand how to set thresholds that correlate with SLO burn rate rather than raw counts.

Bridge to L09:

You now have alerts that fire reliably and only on real signal. The next problem is upstream: even with perfect alerting, Sentry can burn through your monthly event quota on noise, a single bug loop can ingest millions of events before an alert even fires. L09 (Quotas, Noise Control, and PII Scrubbing) covers the exact order of Sentry's ingestion pipeline so you can drop noise at the cheapest stage, defend your quota budget, and scrub PII before it ever leaves your infrastructure, the complement to alert tuning that keeps the whole system sustainable.


Part 13. Quota Noise And Pii.

Quotas, Noise Control, and PII Scrubbing.
Defend your budget and your users' privacy: Learn the exact order of the ingestion pipeline so you drop noise at the cheapest stage, protect quota with filters and limits, and scrub PII at the right layer before data leaves your network or reaches Sentry's servers.

Tier: Expert Lesson handle: Audit a project for noise and leakage: add an inbound filter and a rate limit to kill a known junk source, confirm spike protection is on, and add a beforeSend scrubber plus a server side scrubbing rule so a known PII field never persists. State which drops cost quota and which are free.

Intuition.

Imagine Sentry as a postal service you pay by the letter. Every event is a letter. Your app, left unattended, will gleefully mail every error from every bot scan, every browser extension crash, every health check ping, and the occasional stack trace that includes a user's home address, all at full postage, billed to you.

The postal service offers a few defenses. First, there is a free triage clerk at the door who can throw away known junk before it even enters the sorting facility, that is the inbound filter. Then there is a hard cap meter on your DSN key, your per project rate limit, that cuts delivery off once you exceed a threshold, regardless of what the letters contain. On top of that, there is an automatic spike guard that activates when the mail volume suddenly triples: it starts dropping overflow letters dynamically to protect your monthly budget. Finally, deep in the pipeline, a privacy team inspects letters before archiving and redacts any sensitive content it recognizes.

The lesson here is not just "use all the defenses." It is: understand where in the pipeline each defense lives, because only the very first one, the inbound filter, is entirely free. Everything else sits after events have already touched Sentry's infrastructure, which means they may already have counted against your quota or already left your network with raw PII attached.

A second axis matters just as much: where in the pipeline does PII get removed? Scrubbing in your SDK's beforeSend callback means sensitive data never leaves your process. Scrubbing in Relay means it never reaches sentry.io. Scrubbing at ingest on Sentry's servers means it arrived over the wire, touched their infrastructure, and was cleaned before storage, legally a very different situation from "data never left our network."

These two axes, cost and data residency, are the expert level framing for everything in this lesson.

What's actually happening.

The ingestion pipeline in order.

When an event leaves your SDK it travels through a deterministic sequence of gates. Understanding the sequence tells you exactly which tool to reach for when you want to drop something cheaply, and which tool to reach for when the damage is already done.

The critical insight: inbound filters are the only gate that is explicitly quota free. Events rejected by an inbound filter are not counted against your monthly budget. Every event that passes through inbound filters starts potentially burning quota, even if it is later dropped by rate limiting or spike protection. The exact accounting for rate limit and spike protection drops relative to your quota depends on your plan, check current Sentry pricing docs for specifics, as this has changed across plan generations.

This means your noise reduction strategy should follow a priority order:
Kill known junk sources at inbound filters (free, permanent, no SDK changes needed).
Cap unpredictable spikes with per key rate limits and spike protection (protects budget).
Use beforeSend to prevent PII from ever leaving your network (highest privacy guarantee).
Use server side scrubbing as a backstop for PII that slips past the SDK.

Inbound filters, gate 1, the free gate.

Inbound filters live in Project Settings becomes Inbound Filters. They are evaluated at ingest time, before quota accounting, and events dropped here do not appear in your usage reports. This is the cheapest possible place to eliminate noise.

Built in filters Sentry ships today (confirm availability in your project settings, as Sentry adds new ones periodically):

Beyond these toggles, you can also filter by:
Release version: add a release identifier to the "Discarded Releases" list to block all events from a deprecated or known bad version.
IP address: block events from known internal IPs (e.g., your own monitoring infrastructure) or known bad actors.
Error message substring: block events whose error message matches a literal string, useful for silencing a noisy third party library error you cannot fix.

Plan note: Some filter controls (custom error message filters, custom IP filters) require Business plan or above on sentry.io. Verify which filters your plan supports before designing a strategy that depends on them.

Per key rate limits, gate 2.

Each DSN key has an independently configurable rate limit. Navigate to Project Settings becomes Client Keys (DSN), find the key, and click Configure. The limit is expressed as a count of events per time window (for example, 500 errors per hour). When the threshold is reached, Sentry returns HTTP with a header. The Sentry SDK reads this header and stops sending events until the cooldown expires. Events generated during the cooldown are permanently lost, they are not queued or buffered.

Rate limits can be set per event category, errors, transactions/spans, replays, etc., independently. This matters if your trace volume is exploding while your error volume is fine.

When to use this: You have a noisy microservice that occasionally enters a tight exception loop. A per key rate limit on that service's DSN key prevents it from consuming the quota budget that your user facing front end needs. Each service gets its own DSN key with its own limit tuned to that service's expected volume.

Sizing guidance: Set limits to 3, 5 no the service's typical peak volume. This gives you a meaningful observation window during anomalies while preventing truly runaway storms. Document the limit and the rationale in your runbook, future engineers will wonder why the limit is there.

Spike protection, gate 3.

Spike protection is an automatic, reactive throttle that Sentry applies when it detects that a project's incoming event rate has jumped far above its recent baseline. The detection algorithm computes a rolling baseline using hourly ingestion rates over the past several days (Sentry updated the algorithm in 2023 to use multi day baselines rather than single day, making it less prone to false activation after normal weekly traffic patterns). When incoming volume exceeds the baseline by a significant multiple, Sentry flags a spike and begins dynamically rate limiting that project.

Key properties:
Auto enabled on Team and Business plans. Check Organization Settings becomes Spike Protection to confirm it is active for each of your projects.
Reactive, not predictive: it activates after the spike has already started. A burst of events will have already counted against your quota before protection kicks in. This is why it does not replace proactive per key rate limits, it backs them up.
Per project: a spike in one project does not affect other projects in your organization.
Temporary: once volume returns near the baseline, the dynamic rate limit releases automatically.
Applies to multiple event categories: not just errors, transactions and attachments are also covered.

Spike protection is your 2 AM runaway deployment backstop. It is not a substitute for the deliberate rate limits you set during normal engineering.

Quota, gate 4, the budget.

Sentry bills across multiple event categories. As of recent plan structures these include errors, spans (performance traces), replays, log items, and attachments, each drawing from their own monthly budget. When a category's budget is exhausted, Sentry returns for new events in that category; the SDK backs off; events generated while over quota are permanently dropped.

Do not treat quota exhaustion as a noise control mechanism. By the time quota is hit, you have already paid for all the noise that preceded it. Worse, during quota exhaustion, real user impacting errors are being silently dropped alongside the noise, you lose signal exactly when you most need it.

Treat quota exhaustion as a lagging indicator that inbound filters and rate limits are misconfigured. The goal is to never hit the quota cap in a healthy system.

Exact pricing numbers, overage rates, and per event costs change with plan revisions. Always verify in the current Sentry pricing documentation rather than relying on any value written in a guide.

PII and where it hides in a Sentry event.

Before you can scrub PII, you need to know the specific locations within a Sentry event where it can appear. Sentry events are structured JSON objects, and sensitive data can end up in several places at once:

User object (event.user): Fields id, email, username, ip address. Populated automatically when (or its modern replacement, the dataCollection option in recent JS SDK versions) is enabled, or when you explicitly call.

Request object (event.request): URL including query string parameters, POST body, cookies, and HTTP headers. The SDK applies a built in denylist for header values (keys matching Authorization, Cookie, and similar are redacted by default), but custom authentication header names that do not match the denylist will be sent in full.

Extra and context data (event.extra, event.contexts): Anything attached via, or passed in the extra key of a manual capture call. Engineers often attach request body payloads here for debugging context, inadvertently capturing form submissions.

Breadcrumbs (event.breadcrumbs.values): If you log API calls, form submissions, or DOM events as breadcrumbs, the associated data objects can contain response bodies or user input.

Exception values and stack frame locals: On server side SDKs (Python, Ruby, Node in some configurations), the SDK can capture local variable values from stack frames at the moment of the exception. This is powerful for debugging but can capture in memory objects that contain PII, user session data, database query results, etc.

Tags (event.tags): Indexed, searchable key value pairs. Do not put PII in tags. Tags appear in Sentry's search autocomplete and are visible across your organization. This was covered as a best practice in L02; here it has direct legal consequences.

The sendDefaultPii / dataCollection distinction.

By default, Sentry SDKs do not send PII heavy fields. The JS SDK option (being phased out in favor of the finer grained dataCollection API in recent versions) opts the SDK into sending:
User IP address
User email, username
Cookies (where not already scrubbed by the built in denylist)
All HTTP request/response headers (without the sensitive key filtering applied by default)

Many teams enable this option because a tutorial mentioned it for better user context, then forget it is on. Before enabling it, understand exactly which additional fields it sends on your platform. The SDK's "Data Collected" reference page (available per platform in Sentry's docs) lists exactly what each flag enables, read it before toggling.

SDK layer scrubbing: beforeSend and beforeSendTransaction.

beforeSend fires inside your process, before any network call. Data you remove here never leaves your infrastructure. This is the highest value PII control because it provides a complete guarantee, there is no race condition, no Relay misconfiguration, no server side rule that might pattern match incorrectly, no data residency ambiguity. The data simply does not exist outside your process.

beforeSend returns either the (optionally mutated) event object or null. Returning null drops the event entirely.

Debugging tip: During local testing, temporarily log the event before returning it to inspect what would be sent:

Remove the console log before deploying.

beforeSend is synchronous (return the event or null) in most SDKs. Some server side SDKs support async variants, check your platform's SDK docs. The hint argument contains the original error or message object that triggered the event, useful for inspecting the raw error before deciding whether to drop.

Server side data scrubbing, gate 7, the backstop.

Server side scrubbing runs at ingest on Sentry's infrastructure, after the event has already transited the network. It is a backstop, not a primary PII defense, the event has already left your network by this point.

Two tiers:

Default (automatic) scrubbing: Sentry automatically scrubs values whose field key matches a built in sensitive field denylist. Keys like password, passwd, secret, auth, token, api key, credit card, ssn, and similar are matched, and their values are replaced with. This runs unconditionally on all events on all projects.

Additional Sensitive Fields (Project Settings becomes Security & Privacy becomes Data Privacy becomes Additional Sensitive Fields): Add field name tokens here and Sentry will apply the same treatment to any event field whose key matches. This is coarse, it matches on key name across the entire event structure, regardless of nesting level.

Advanced Data Scrubbing, the precision instrument.

Advanced Data Scrubbing (Project Settings becomes Security & Privacy becomes Advanced Data Scrubbing, exact UI path may vary across Sentry versions) gives you a rules engine combining a selector (which fields to target) with a method (what to do to matched values). The engine is actually Relay, Relay executes these rules at ingest time using the project configuration it fetches from sentry.io.

Methods:

Hashing is particularly useful for user identifiers: you cannot recover the original value, but two events from the same user will have the same hash, preserving the ability to count distinct affected users without storing their actual identity.

Selectors:

Pre defined rule aliases (used in place of a regex when the pattern is a known PII type):

Example rules written in the UI syntax:

Critical caveats:
Rules are applied at ingest time to new events only. Events already stored retain their original data, there is no retroactive bulk scrub. If you discover a PII leak that has been active for days, you need to file a data deletion request with Sentry for the historical window, and separately add the rule to stop new leakage.
Advanced rules take precedence over the basic "Additional Sensitive Fields" list.
Fields listed in "Safe Fields" (the default scrubbing exemption list) are not exempt from Advanced scrubbing rules, an advanced rule overrides them.
Rules are project scoped. If you have 12 services in 12 projects, you need to configure the same rules 12 times, unless you use the Sentry API or a Terraform/IaC provider to provision them programmatically.

Relay as a scrubbing proxy, the architecture level control.

If you operate under strict data residency requirements, HIPAA, GDPR Article 25 (data protection by design), or a private policy that PII may not leave your own data center, the standard flow (SDK becomes sentry.io) creates a problem even with beforeSend, because:
Third party SDKs or integrations may not honor your beforeSend.
You want a centralized, auditable scrubbing point that all services route through, rather than trusting each team to maintain their own hook.
Your compliance requirement is specifically that data never transits the public internet unredacted.

Self hosted Relay solves this. You run Relay on your own infrastructure (Docker image ). Every service's DSN is configured to point at your Relay instance rather than directly to sentry.io. Relay fetches project configurations (including Advanced Data Scrubbing rules) from sentry.io, applies the rules locally, and forwards only the cleaned events upstream.

Relay operates in one of three modes. For the scrubbing proxy use case, static mode is most relevant, in static mode, Relay operates with a manually provided project config rather than fetching it dynamically, which works when you want maximum control and are willing to redeploy Relay when rules change.

The Relay deployment involves:
Running the Docker container with your config.yml pointed at as upstream.
Providing your organization's auth token so Relay can fetch project configs.
Updating your SDKs' DSN host to your Relay's URL (e.g., ).
Configuring firewall rules so services cannot bypass Relay and reach sentry.io directly.

See the Relay PII and Data Scrubbing in Static Mode documentation for the current deployment walkthrough.

The workflow (copy this).

This is a structured project audit. Run through it when onboarding a new project, after a production incident that burned quota, or as part of a quarterly privacy review.

Step 1: Identify noise sources
Open the project in Sentry.
Go to Issues and sort by Events (highest volume first). Look for issues with very high event counts but low user impact scores, these are noise candidates.
Specifically look for:
Issues with no stack frames in your code (all frames external, unknown, or from browser extensions).
Issues from localhost or.
Issues from browser extension paths.
Repeated ChunkLoadError, or React hydration warnings.
Transaction names that look like health check endpoints (, ).
Note each noise source and categorize it: can it be killed with an inbound filter (free), or does it require a beforeSend drop?

Step 2: Enable inbound filters
Go to Project Settings becomes Inbound Filters.
Enable: Browser Extension Errors, Localhost, Web Crawlers, Health Checks/Pings, React Hydration Errors, ChunkLoadErrors (based on your noise list).
If deprecated releases are still generating events, add their identifiers to the Discarded Releases list.
Save. Verify in the project stats page (the "Filtered" section) that events matching these filters begin showing up as filtered rather than accepted.

Step 3: Set a per key rate limit
Go to Project Settings becomes Client Keys (DSN).
For each DSN key corresponding to a known high volume or untrusted source (a batch job, a backend service with a history of error storms), click Configure.
Set an error rate limit appropriate to the service's expected volume. If the service normally produces 100 errors/hour at peak, 500/hour gives you observation headroom while preventing runaway consumption.
Save. Document the limit, the DSN key name, and the rationale in your runbook.

Step 4: Verify spike protection
Go to Organization Settings becomes Spike Protection (exact navigation varies by plan; check current docs).
Confirm spike protection is enabled for the project. If not, enable it.
Understand that spike protection is reactive, it does not replace proactive rate limits.

Step 5: Audit for PII
Open a recent issue in Sentry that originates from an authenticated user action (a form submission, an API call from a logged in user).
Review each section of the event:
Exception tab: check exception values and message text for embedded user data.
Breadcrumbs tab: check data objects for API response bodies, form values, or logged payloads.
Context/Extra tab: check everything attached via setContext or setExtra.
User tab: is email or ip address populated? Was that intentional?
Request tab: check headers (look for Authorization, Cookie, custom auth headers), query string, and body fields.
List every field that should not be stored. For each, decide: scrub in beforeSend (data never leaves network) or add a server side rule (backstop).

Step 6: Add a beforeSend scrubber
In your SDK initialization, add or update beforeSend and beforeSendTransaction to remove or replace every PII field identified in Step 5.
Return null for entire event classes that are pure noise with no diagnostic value.
Test locally: trigger the relevant error path and inspect the event before it is sent using the console log pattern above. Confirm the PII field is absent from the logged event object.
Remove the console log. Deploy.

Step 7: Add a server side scrubbing rule
Go to Project Settings becomes Security & Privacy becomes Advanced Data Scrubbing.
Add a rule for the highest priority PII field (the one you would be most embarrassed about if stored). Example for user email in the request body:
Method: remove
Selector: $http.data.email
Add a second rule for a pattern expressible as a regex, for example, SSN format across all strings:
Regex:
Method: mask
Selector: $string
Save. Trigger a test event containing the PII field and verify the stored event shows, or the masked/hashed equivalent.

Step 8: Verify and document
Confirm in the project stats that inbound filter drops are registering.
Confirm the server side scrubbing rules are applying (trigger a test event and check the stored result).
Fill in the audit artifact below and add it to your team's runbook.

Produce the artifact.

Fill this in for every project. Keep it in your runbook.

Pitfalls.

Pitfall 1: Relying on server side scrubbing as your only PII defense.

Server side scrubbing runs after the event has already transited the public internet and arrived at Sentry's servers. If your compliance posture requires that PII never leave your infrastructure, server side scrubbing does not satisfy that requirement, the data left your network before it was cleaned. beforeSend in the SDK is the only control that guarantees data never leaves your process. Server side scrubbing is a backstop for fields that slip through the SDK hook, not a primary privacy control. Treat the layers as defense in depth, not as alternatives.

Pitfall 2: Treating quota exhaustion as a safety net.

Some teams disable rate limits intentionally, thinking "we'll just let the quota cap stop us." This is backwards. Quota exhaustion means you already paid for all the noise that preceded it. Worse, during exhaustion, real user impacting errors are silently dropped alongside the noise, you lose signal exactly when you need it most. The quota cap is the failure mode, not the design.

Pitfall 3: Putting PII in tags.

Tags are indexed and searchable, and they appear in Sentry's search autocomplete across your organization. is not equivalent to attaching the email to the user object, it is worse, because it is searchable and indexed. Use the user object for identity (and scrub what you don't need), or context for non indexed structured data. This distinction was introduced in L02 as a performance tradeoff; here it is a legal exposure.

Pitfall 4: Assuming server side scrubbing rules apply retroactively.

They do not. Rules are applied at ingest time to new incoming events. Events stored before you added the rule retain the original data. If you discover a PII leak that has been active for weeks, you need to: (a) add the rule immediately to stop new leakage, and (b) file a data deletion request with Sentry's support team for the historical window. These are separate actions, adding the rule does not clean up existing stored events.

Pitfall 5: Enabling without auditing what it sends.

This flag (or its dataCollection successor) enables user IP address, user email/username, and potentially cookies and full request headers. Many teams enable it because a tutorial mentioned it for better user context and then forget it is on. Audit every project for this setting. If it is on, either have a deliberate beforeSend that removes the fields you do not actually need stored, or switch to the dataCollection API to opt in only to the specific fields your debugging workflow requires.

Pitfall 6: Using an inbound filter when you need beforeSend.

Inbound filters drop entire events. They cannot remove a single field from an otherwise valid event. If a known PII field (like a form field value) appears in events that are still diagnostically useful, you cannot solve it with an inbound filter. You need beforeSend to scrub the field while keeping the event. A common mistake is to discover that a request body is being captured and to look for an inbound filter rule for it, there is no such filter. The fix is always beforeSend or server side scrubbing.

Pitfall 7: Rate limits are per key, not per project by default.

If you have multiple DSN keys for the same project (one per environment, or one per service deployment), each key has its own independent rate limit. Setting a limit on the production key does not apply to the staging key on the same project. Review and configure all keys, not just the primary one.

Pitfall 8: Ignoring in custom transports.

When a rate limit or quota exhaustion triggers a, the Sentry SDK automatically backs off based on the response header. If you have built a custom event pipeline, wrapper transport, or proxy that forwards events to Sentry, it must also respect this header. Ignoring it and retrying immediately does not recover dropped events, the events are gone, and hammering a rate limited endpoint may trigger additional penalization.

Pitfall 9: One Relay for all projects with mismatched scrubbing rules.

If you run a self hosted Relay that routes events from multiple projects, be aware that Relay applies the scrubbing rules fetched from each project's configuration independently. A rule you added to Project A does not apply to events from Project B. If your data residency policy covers all projects, you need scrubbing rules configured on each project, or write a centralized Relay config that applies organization wide PII rules at the Relay layer independent of per project settings. See the Relay static mode docs for how to configure rules outside of the Sentry UI.

Terms used.

Inbound filter, A server side rule evaluated at ingest time, before quota accounting, that drops matching events at zero quota cost. Configured in Project Settings becomes Inbound Filters.

Per key rate limit, A hard cap (event count per time window) set on a specific DSN key. Events exceeding the cap receive a response; the Sentry SDK backs off based on the header. Events generated during the backoff window are permanently lost. Configured per DSN key in Project Settings becomes Client Keys.

Spike protection, An automatic, reactive throttle Sentry applies when a project's incoming event rate significantly exceeds its rolling baseline. Auto enabled on paid plans. Protects against runaway error storms depleting the monthly quota in minutes.

Quota, The monthly budget of events (errors, spans, replays, logs, attachments) included in your Sentry plan. When exhausted in a category, new events in that category are dropped until the next billing cycle. Exact counts and pricing are plan specific, verify in current Sentry docs.

beforeSend, An SDK callback that fires synchronously inside your process before an event is transmitted. Return the (optionally mutated) event to send it, or null to drop it. Data removed here never crosses the network.

beforeSendTransaction, The equivalent of beforeSend for transaction and trace events.

sendDefaultPii, An SDK init option controlling whether the SDK automatically includes user identity fields (IP address, email) and other PII adjacent fields. Defaults to false. Being phased out in favor of the dataCollection API in recent Sentry JS SDK versions.

dataCollection, A finer grained API introduced in recent Sentry JS SDK versions that replaces sendDefaultPii, allowing per category opt in to PII collection rather than a single boolean flag.

Server side data scrubbing, Sentry's ingest time automatic redaction of values matching a built in sensitive field key denylist. Runs on all events unconditionally. Augmented by the "Additional Sensitive Fields" list in project settings.

Advanced Data Scrubbing, A rules engine (executed by Relay at ingest) allowing custom selectors, regex patterns, and scrubbing methods (remove, mask, hash, replace) for fine grained control over what fields are stored. Configured in Project Settings becomes Security & Privacy becomes Advanced Data Scrubbing.

Selector, In Advanced Data Scrubbing, a path expression targeting specific fields in the event structure (e.g., $http.data.email, $string, $frame.vars).

Method, In Advanced Data Scrubbing, the action applied to a matched field: remove (delete the field), mask (replace characters with ), hash (replace with HMAC hash), or replace (replace with ).

Rule alias, A predefined pattern in Advanced Data Scrubbing representing a known PII type.

Relay, Sentry's open source event proxy ( Docker image). Can be self hosted to apply PII scrubbing rules before data is forwarded to sentry.io, enabling data residency compliance by ensuring PII never leaves your infrastructure.

Static mode, A Relay operating mode where project configuration is provided manually via config file rather than fetched dynamically from sentry.io. Used for maximum isolation in strict compliance environments.

DSN (Data Source Name), The unique endpoint URL identifying where an SDK sends events. Each project can have multiple DSN keys with independent rate limits and configurations.

Dynamic sampling, Relay applied sampling rules that reduce the volume of stored transactions/traces based on configurable conditions. Runs after quota is potentially charged. Covered in depth in L07.

Going deeper.

Study next:
Sentry docs: Manage Your Error Quota, walkthrough of the quota management UI and all the controls available.
Sentry docs: Inbound Filters, current filter types, configuration options, and plan availability.
Sentry docs: Spike Protection, how the baseline is computed, what the algorithm looks at, and what happens during a spike.
Sentry docs: Scrubbing Sensitive Data (JavaScript), SDK layer scrubbing reference for JS, including the dataCollection API.
Sentry docs: Advanced Data Scrubbing, the full selector syntax and method reference.
Sentry docs: Relay PII and Data Scrubbing in Static Mode, for self hosted Relay PII configuration and the static mode deployment pattern.

Bridge to L10: You now know how to control cost and privacy for a single project. The final rung scales these decisions across a fleet, where the hard problems become consistent policy enforcement, shared Relay infrastructure for centralized scrubbing, org level quota budgeting, and triage routing so that signal from every service turns into prioritized action rather than alert fatigue across a distributed system.


Part 14. Observability Architecture At Scale.

Designing Observability Across a Fleet of Services.
The architect's deliverable: Signal only becomes actionable at scale when every service speaks the same language, costs are governed, and alerts route to the person who can actually fix the problem.

Tier: Master Lesson handle: Produce an observability architecture doc for a multi service system: project/team layout, a standardized instrumentation wrapper, a global sampling and quota budget, fleet wide PII policy, and an alert routing + triage runbook, defensible to a skeptical staff engineer.

Intuition.

Imagine a hospital with fifty departments. Each department keeps patient records in a different format, uses different terminology for the same conditions, and files incident reports to whichever supervisor happens to be nearby. A patient passes through cardiology, radiology, and surgery in a single visit, but no one can reconstruct the full picture because the handoffs are invisible.

Now imagine that hospital hires a chief medical officer whose job is not to treat any individual patient, but to design the system: standardized record formats, shared terminology, clear department ownership, triage protocols, and cost controls for expensive equipment.

That is your job at rung 10. You are not writing another call. You are designing the system that makes fifty calls collectively useful. The hard problems at fleet scale are not SDK mechanics, they are consistency, ownership, cost, and governance.

The concrete symptoms of a poorly designed system look like this:
Engineers search for an error and find it in three different projects with three different names for the same environment.
A critical alert fires at 2 AM for a team that doesn't own the service.
The monthly quota runs out by the 20th because one runaway service is emitting thousands of duplicate events.
Legal finds a GDPR audit trail that includes user email addresses stored in Sentry breadcrumbs.
An SRE tries to trace a slow request across five services and the trace breaks at service three because that team set independently.

Each of those is a design failure, not a configuration mistake. This lesson is about preventing all of them before any single service writes its first event.

What's actually happening.

The Sentry data model at org scale.

Sentry's hierarchy is: Organization becomes Teams becomes Projects becomes DSNs. Understanding how these map to your fleet determines almost everything else.

Organization is the billing and governance boundary. One organization gets one quota pool. All projects inside it share that quota. This means quota is a cross cutting concern, a badly instrumented service in team A can starve team B's quota. The organization is also the boundary for user management, SSO, and data residency decisions.

Teams are the ownership primitive. A team owns projects, and project ownership determines who gets paged, who sees the issue in their queue, and whose on call rotation an alert routes to. Teams map most naturally to product or infrastructure squads, not to individual engineers and not to individual microservices.

Projects are the signal grouping primitive. All events in a project share grouping logic, rate limits, and alert rules. A project should correspond to a single deployable unit: one service, one app, one worker process. Do not put multiple services in one project (grouping becomes meaningless) and do not split one service across multiple projects (traces fragment). The rule: one project per deployment artifact.

DSNs (Data Source Names) are credentials that route events to a project. A project can have multiple DSNs, one per environment is a common pattern, and each DSN can carry its own rate limit. The DSN rate limit is the cheapest safety valve you have: it drops at the SDK level before events ever hit your quota.

Environments and releases as first class dimensions.

Every event in Sentry carries an environment tag and optionally a release identifier. At fleet scale these are not optional niceties, they are the dimensions that separate signal from noise. If your production alert fires on a staging error, someone gets paged for nothing. If your crash free rate chart includes test traffic, your SLO is meaningless.

The environment value must be consistent across every service. If half your fleet says production and the other half says prod, your org level dashboards will show two separate populations that are actually the same thing. This is why you need a shared initialization wrapper rather than letting each team set their own strings.

Distributed tracing and head based sampling.

Sentry uses head based sampling: the decision to sample a trace is made at the originating service (the head of the trace) and propagated to every downstream service via the and baggage HTTP headers. When a downstream service receives these headers, it inherits the sampling decision from the parent rather than making a new one.

This is critical for fleet design. If service A decides to sample a trace and passes the decision to service B, but service B has, service B will ignore the parent decision and drop its spans. The trace is now broken, you can see service A's spans but not service B's. The fix is that every service must respect the parent sampling decision, which means every service must implement tracesSampler (not just tracesSampleRate) and check whether a parent sampling decision was passed in before applying its own rate. The Sentry SDKs provide a samplingContext object inside tracesSampler that includes the parent's decision; the canonical pattern is to inherit when a parent decision exists and apply your own rate only for trace heads.

The ingestion pipeline and where quota is spent.

Understanding where Sentry counts against quota tells you where to drop noise cheaply:
SDK filtering (beforeSend, beforeSendTransaction, ignoreErrors), drops before any network call. Free. No quota spent.
DSN rate limits, enforced server side at ingestion, but events are dropped before quota counting. Effectively free for quota purposes, though the event is still sent over the wire.
Inbound filters (server side, in Project Settings becomes Ingest Filters), Sentry drops the event at ingest before counting it against quota. Includes filters for known bot traffic, localhost events, legacy browser events, and custom glob patterns.
Spike Protection, a per project automatic ceiling that activates when event volume spikes significantly above a baseline. Sentry drops events above the threshold for the remainder of the protection window. As of current documentation this applies to errors, transactions/spans, and attachments.
Event quotas and pay as you go limits, once past the above, events consume quota. This is the expensive layer.

The design principle: drop noise at the earliest, cheapest stage. SDK filtering costs nothing. Quota spending costs money and can starve other projects.

Ownership rules and alert routing.

Sentry's ownership system works on two levels:

Ownership Rules (configured per project under Settings becomes Ownership Rules) match incoming events to teams or users using path patterns, module patterns, URL patterns, or tag patterns. Example: routes any error whose stack trace touches to the payments team.

Code Owners extends this by importing your GitHub or GitLab CODEOWNERS file directly. Sentry maps file paths in error stack traces against the CODEOWNERS entries and assigns the issue to the matching team. This keeps ownership definitions in your source repository as the source of truth, with Sentry consuming them automatically after each import.

Ownership assignment feeds into Issue Alerts: you can configure an alert action to "notify the issue owner" rather than hardcoding a specific team, so as CODEOWNERS evolves, alert routing evolves with it without reconfiguring alert rules.

One current limitation worth knowing: as of mid 2025, Sentry does not support using code ownership as a condition in Issue Alerts (only as an action target). This means you cannot say "alert only when the owner is team X and the error rate is above Y" purely through the UI, that routing logic still requires separate per project alert rules or a webhook based middleware layer.

Relay for data residency and PII enforcement.

Sentry Relay is a standalone proxy process that sits between your services and Sentry's ingest endpoint. In Managed mode (the default and current recommended mode, Static mode was deprecated in Relay 25.9.0), Relay fetches project configs from Sentry and applies PII scrubbing rules before forwarding events onward. This means scrubbing happens inside your network perimeter: sensitive fields are stripped before they ever leave your infrastructure.

For organizations with strict data residency requirements (GDPR, HIPAA, regional data sovereignty), Relay is the enforcement point. You configure PII scrubbing rules in the Sentry UI (or via Relay's config file), and Relay applies them at ingest. Running at least two Relay instances behind a load balancer is the production grade pattern for availability.

Additionally, Sentry offers an EU data region (check current docs for regional availability). If your organization is EU based and needs data stored in Europe, you configure this at the organization level and use the EU specific DSN endpoints.

The workflow (copy this).

This is the end to end design procedure for establishing observability governance across a fleet.

1. Audit your existing landscape (day 1)
List every service that currently sends events to Sentry or should.
Document the current project names, team assignments, environment strings, and release values for each.
Identify inconsistencies: mismatched environment names, projects containing multiple services, services sharing a project, traces that break at service boundaries.

2. Design the project/team topology (day 2, 3)
Map each deployable artifact to exactly one project. Name projects with a consistent convention: e.g.
Assign each project to exactly one owning team. If ownership is contested, resolve it before proceeding, contested ownership means no one gets paged or everyone does.
Standardize environment strings across the org: production, staging, development. Pick these once. Document them. Treat violations as bugs.

3. Build the shared instrumentation wrapper (day 3, 5)
Write a thin internal package (e.g. ) that wraps for each language your fleet uses.
The wrapper accepts service specific parameters (DSN, service name, version) and applies org wide defaults (environment detection logic, standard tags, release format, tracesSampler that respects parent decisions).
Publish the package to your internal registry. Every service installs it; no service calls directly.
The wrapper must be versioned. When you update the global sampling budget, you bump the wrapper version and services upgrade, no hunting through fifty repos.

4. Set the sampling budget (day 4, 6)
Define your total acceptable trace volume per billing period across the org.
Allocate per service budgets based on traffic share and criticality. High traffic, low criticality services (health check endpoints, batch jobs) get low rates; low traffic, high criticality services (payment processing, auth) get higher rates.
Encode these budgets in the shared tracesSampler, not in per service config, so the budget is enforceable.
Set DSN level rate limits as a hard backstop per project. The limit should be above normal operating volume but below the level that would cause a quota blowout. Check current Sentry docs for the exact rate limit syntax for your plan.

5. Configure spike protection and quota governance (day 5, 6)
Enable Spike Protection for every project (Settings becomes Spike Protection at the org level, or per project).
Set per project DSN rate limits as an additional layer.
Assign a quota owner role, a person or rotation responsible for reviewing the Stats becomes Usage dashboard monthly and adjusting budgets when a service's share drifts.
Define an escalation path: if a project hits 80% of its monthly quota by the 20th, the quota owner is paged.

6. Implement fleet wide PII policy (day 6, 8)
Deploy Relay in Managed mode in front of Sentry's ingest endpoint.
Define scrubbing rules for your known PII fields: email addresses, phone numbers, credit card patterns, IP addresses, auth tokens. Use Sentry's, built in rules plus custom regex for your domain specific formats.
Encode these rules in the shared wrapper's beforeSend hook as a defense in depth layer (SDK level) and also in the Relay/server side config (network level).
Document which fields are permitted in context vs. which must be scrubbed. Treat this as a data classification policy, not a configuration choice.

7. Build ownership rules and alert governance (day 8, 10)
For each project, import the relevant section of your CODEOWNERS file.
Write path based ownership rules for any paths not covered by CODEOWNERS.
Create a standard alert rule template: Issue Alert firing on new issues and regressions, targeting the issue owner, with a minimum 10 minute threshold to suppress transient spikes.
Create Metric Alerts for user facing SLOs: error rate above N% over a 5 minute window, p95 latency above threshold, crash free session rate below target. These alert to the owning team's incident channel, not to individual engineers.
Document the triage runbook (see the artifact section below) and link it from every alert action.

8. Validate end to end tracing (day 10, 12)
Generate a synthetic request that traverses the full critical path of your system.
Confirm the trace is visible in its entirety in Sentry's Trace Explorer with all services' spans present.
Confirm the sampling decision propagated correctly: either all services sampled the trace or none did.
If a trace breaks, identify which service is not propagating the and baggage headers and fix the shared wrapper.

9. Document and socialize (day 12, 15)
Write the architecture document (the artifact below).
Present it in an engineering all hands or architecture review.
Establish a quarterly governance review: topology changes, sampling budget adjustments, PII rule updates, CODEOWNERS drift.

Produce the artifact.

The deliverable is an Observability Architecture Document for your multi service system. Below is the skeleton with guidance for each section. Fill in the bracketed placeholders.

typescript
// @acme/observability/src/init.ts
import as Sentry from '@sentry/node';

interface AcmeObservabilityOptions
dsn: string;
serviceName: string;
teamName: string;
// Optional overrides, prefer not to use
sampleRateOverride?: number;
additionalIntegrations?: Sentry.Integration;

// Sampling budget table (source of truth; update here, not in services)
const SAMPLE BUDGET: Record =
'auth api': 0.20, // high criticality, moderate traffic
'payments api': 0.30, // high criticality, lower traffic
'payments worker': 0.05, // low criticality, very high volume
'frontend web': 0.10, // high traffic, captured client side
'data pipeline': 0.02, // very high volume, low urgency
// default for unregistered services:
' default': 0.05;

export function initSentry(options: AcmeObservabilityOptions): void
const environment = process.env.SENTRY ENVIRONMENT?? process.env.NODE ENV?? 'development';
const release = process.env.SENTRY RELEASE; // set by CI

Sentry.init(
dsn: options.dsn,
environment,
release,
integrations:
// standard integrations for all Node services
Sentry.httpIntegration,
Sentry.nativeNodeFetchIntegration.(options.additionalIntegrations?? ),

tracesSampler(samplingContext)
// RULE 1: Always inherit the parent's decision to keep distributed traces whole.
if (samplingContext.parentSampled!== undefined)
return samplingContext.parentSampled;

// RULE 2: Never sample health check or readiness endpoints.
const url = samplingContext.request?.url?? '';
if (url.includes('/health') url.includes('/readiness'))
return 0;

// RULE 3: Apply per service budget for trace heads.
if (options.sampleRateOverride!== undefined)
return options.sampleRateOverride;

return SAMPLE BUDGET options.serviceName?? SAMPLE BUDGET ' default',

beforeSend(event)
return scrubPii(event); // see §5 PII policy,

initialScope:
tags:
service: options.serviceName,
team: options.teamName,
region: process.env.DEPLOY REGION?? 'unknown',
);

python

acme observability/init.py (Python equivalent).

import os
import sentry sdk
from sentry sdk.integrations.logging import LoggingIntegration
from sentry sdk.integrations.sqlalchemy import SqlalchemyIntegration

SAMPLE BUDGET =
"auth api": 0.20,
"payments api": 0.30,
"payments worker": 0.05,
"data pipeline": 0.02,
" default": 0.05,

def init sentry(, dsn: str, service name: str, team name: str,
additional integrations=None):
environment = os.getenv("SENTRY ENVIRONMENT", os.getenv("ENV", "development"))
release = os.getenv("SENTRY RELEASE")

def traces sampler(sampling context):
parent sampled = sampling context.get("parent sampled")
if parent sampled is not None:
return parent sampled
wsgi env = sampling context.get("wsgi environ", )
path = wsgi env.get("PATH INFO", "")
if "/health" in path or "/readiness" in path:
return 0
return SAMPLE BUDGET.get(service name, SAMPLE BUDGET " default" )

sentry sdk.init(
dsn=dsn,
environment=environment,
release=release,
integrations=
LoggingIntegration(level=None, event level="ERROR"),
SqlalchemyIntegration,
(additional integrations or ),
traces sampler=traces sampler,
before send=scrub pii, see §5 PII policy
initial scope=dict(tags=
"service": service name,
"team": team name,
"region": os.getenv("DEPLOY REGION", "unknown"),
),
)

Pitfalls.

Pitfall 1: Inconsistent environment strings
Symptom: Org level dashboards show production and prod as separate environments with half the traffic each. Alerts that filter to production miss half of prod errors.
Fix: Enforce environment values in the shared wrapper. The wrapper reads from a specific env var (SENTRY ENVIRONMENT) that your deployment platform sets to a canonical value. Individual services cannot override it. Treat any non canonical value as a deploy pipeline bug.

Pitfall 2: Services overriding tracesSampleRate to 0
Symptom: Traces break at the service boundary. The Trace Explorer shows spans up to service B then nothing, even though service C received the request.
Fix: Remove tracesSampleRate from per service config entirely. All services use tracesSampler from the shared wrapper, which always checks parentSampled first. The sampling budget table in the wrapper is the only place rates are set.

Pitfall 3: One project per environment
Symptom: Teams create, as separate projects. Alert rules, ownership rules, and quota budgets must be maintained three times. Release health comparison across environments is impossible.
Fix: One project per service, with environment distinguished by the environment tag. Use alert rule environment filters  to ensure prod only alerts don't fire on staging events.

Pitfall 4: No quota backstop per project
Symptom: One service encounters a bug that emits 50,000 events in an hour. The org's monthly quota is consumed by the 3rd of the month. All other projects are effectively dark for the rest of the month.
Fix: Every project's DSN has a rate limit. Spike Protection is enabled org wide. The quota owner has a weekly alert when any project reaches 40% of its monthly share in the first half of the month.

Pitfall 5: PII in breadcrumbs
Symptom: An engineer manually adds. Email addresses are now stored in Sentry events and flow to your US data center, violating your GDPR data processing agreement.
Fix: SDK level beforeSend in the shared wrapper runs a regex scrubber over all breadcrumb messages before the event is sent. Relay applies the same rules at the network level as defense in depth. Document the data classification policy (§5 above) so engineers know not to put free text user input into breadcrumbs or context.

Pitfall 6: Alert routing to the wrong team because CODEOWNERS is stale
Symptom: A module was moved from team A to team B three months ago. The CODEOWNERS file was updated in GitHub, but Sentry's import was never refreshed. Alerts still go to team A.
Fix: Automate CODEOWNERS import via a GitHub Action that triggers on changes to the CODEOWNERS file and calls the Sentry API to re import. The Sentry API endpoint for this is documented in the integrations section of Sentry docs. Check current docs for the exact endpoint, as it may change between API versions.

Pitfall 7: Treating this architecture document as a one time deliverable
Symptom: The document is written once, approved, and then diverges from reality as services are added, quotas change, and teams reorganize. After six months it is misleading rather than helpful.
Fix: Encode the governance review schedule in §8 above as recurring calendar events. Require that any new service launch includes a PR to the architecture document to add its row to the topology table. Treat documentation drift as a technical debt item with a quarterly deadline.

Pitfall 8: Relay deployed but not tested for scrubbing
Symptom: Relay is running in Managed mode, PII rules are configured, but no one has verified that the rules actually fire. An email address in a custom tag passes through untouched because the rule selector was misconfigured.
Fix: Maintain a scrubbing test fixture: a synthetic event with known PII fields, sent through Relay, verified to arrive at Sentry with those fields replaced. Run this test after any change to scrubbing rules. Check Sentry's Data Scrubbing preview tool (available in the UI) to validate rule selectors before applying them.

Terms used.

Organization (Sentry): The top level billing and governance boundary in Sentry. All projects, teams, users, and quota pools live within one organization. Data residency and SSO are configured at this level.

Team (Sentry): A group of users that owns one or more projects. Teams are the target for alert routing and the unit of ownership assignment.

Project (Sentry): The unit of signal grouping in Sentry. One project receives events from one deployable artifact, shares one quota allocation, and has its own alert rules, ownership rules, and DSNs.

DSN (Data Source Name): A URL format credential that routes SDK events to a specific Sentry project. Can carry per key rate limits.

Ownership Rules: Per project rules in Sentry that match incoming events (by stack trace path, module, URL, or tag) to teams or users, enabling automatic issue assignment and alert routing.

Code Owners: A Sentry feature that imports a GitHub/GitLab CODEOWNERS file and maps file paths in stack traces to the defined owners, keeping Sentry's ownership model synchronized with the repository's.

Head based sampling: A distributed tracing strategy where the sampling decision is made at the first (head) service in a trace and propagated to all downstream services via trace headers, ensuring a trace is either complete or absent, never fragmented.

tracesSampler: An SDK callback function that receives the sampling context (including the parent service's sampling decision) and returns a sample rate between 0 and 1. Preferred over tracesSampleRate for any fleet with distributed tracing because it can honor parent decisions.

parentSampled: A field in the samplingContext object passed to tracesSampler, reflecting the upstream service's sampling decision. When defined, the downstream service should return this value to keep the trace whole.

Relay: Sentry's open source proxy process, run within your own infrastructure, that can apply PII scrubbing, rate limiting, and event normalization before forwarding events to Sentry's ingest. Runs in Managed mode (default) or Proxy mode. Static mode was deprecated in Relay 25.9.0.

Spike Protection: A per project Sentry feature that automatically detects and rate limits event volume when it spikes significantly above the project's baseline, protecting monthly quota from sudden runaway events.

Inbound Filters: Server side filters configured in Sentry's project settings that drop events before they are counted against quota. Includes pre built filters for bots, legacy browsers, and localhost events, plus custom glob patterns.

Quota owner: A designated person or rotation responsible for monitoring org wide event consumption, adjusting per project budgets, and escalating when a project approaches its quota limit.

Metric Alert: A Sentry alert type that triggers on aggregate metrics (error count, transaction duration, crash free rate) rather than on individual event patterns. The primary tool for SLO style alerting.

Issue Alert: A Sentry alert type that triggers on individual issue lifecycle events (new issue, regression, first seen in environment). Best for routing ownership and triggering immediate triage.

Data residency: The contractual and technical guarantee that event data is stored in a specific geographic region (e.g., EU). Configured at the Sentry organization level; enforced via region specific DSN endpoints and, on premises, via Relay.

PII scrubbing: The process of detecting and removing or replacing personally identifiable information in Sentry events before they are stored. Applied at the SDK level (beforeSend), at the Relay layer, and via server side scrubbing rules in the Sentry UI.

Going deeper.

You have now completed the full ten rung Sentry curriculum. The architect level move from here is to operationalize what you've designed: wire the CODEOWNERS import into CI, build the shared wrapper package and ship it to your internal registry, and schedule the first quarterly governance review before you forget.

The adjacent discipline that extends this work is OpenTelemetry interoperability. Sentry's SDKs increasingly support the OpenTelemetry protocol (OTLP), which means your shared instrumentation wrapper can emit to Sentry and to other backends (Grafana, Honeycomb, Datadog) from a single trace context. If your organization has heterogeneous observability tooling, Sentry for error monitoring, a separate platform for infrastructure metrics, OpenTelemetry is the unifying layer that lets distributed traces span both worlds without duplicating instrumentation code.

The final rung beyond this course is incident post mortem culture: the practices, tooling, and organizational norms that turn the signal Sentry surfaces into durable improvements in system reliability. Observability is only valuable if it changes what engineers build next.


Part 15. Debug.

Sentry: Debugging at Staff Level.
When the platform meant to explain your outage is itself confusing you, missing events, split issues, unreadable traces, alerts that never fired, this is how a staff engineer works the problem.

There are two debugging jobs here, and it's worth naming them apart. One is debugging your app with Sentry, using the signal to find the real bug. The other is debugging Sentry itself, figuring out why the signal is wrong, absent, or lying. This page covers both, because at staff level the second failure mode is the more dangerous one: an observability layer you can't trust turns every incident into a fight on two fronts.

How this layer fails.

The characteristic failures of a Sentry instrumented system are rarely "the SDK crashed." They're subtler, and each has a signature:
The silent drop failure. Events never arrive. Wrong DSN, an ahead of quota rate limit, spike protection throttling mid surge, an inbound filter matching more than intended, a beforeSend returning null too broadly, or an ad blocker eating the browser SDK's requests. Symptom: an eerily quiet Issues stream during an outage everyone can feel. The most dangerous failure, because absence reads as health.
The grouping failure. One logical bug shatters into a thousand issues (the message contains a unique ID or timestamp, so every occurrence fingerprints differently), or a thousand distinct bugs merge into one mega issue (a shared wrapper frame collapses the stack). Symptom: frequency numbers you can't trust and a triage queue that's either flooded or misleadingly calm.
The unresolved trace failure. Stack traces point at minified a.b.c gibberish because Debug IDs weren't injected or source maps didn't upload for this release. Symptom: the error is captured but unactionable, you know it broke, not where.
The broken trace failure. Distributed traces arrive with missing spans because a downstream tracesSampler didn't honor the parent sampling decision, or the / baggage headers got stripped by a proxy or CORS. Symptom: a waterfall that dead ends at a service boundary, latency hiding in the gap.
The stale config failure. A fingerprint rule or alert filter looks correct but the old giant issue never regroups (rules apply to new events only) or the alert never fires (filtered to the wrong environment or release). Symptom: "I fixed it in settings but nothing changed."
The enrichment gap. The issue can't answer "who / where / which segment" because the relevant tag was never set. Symptom: you can see the failure but can't scope its blast radius.

The triage sequence, the first fifteen minutes.

Order matters here, and the order is chosen to fail fast on the cheapest checks and to avoid deep diving a symptom before confirming the signal is even trustworthy.

First: confirm the signal is real and trustworthy. Before you believe anything Sentry shows you, sanity check that events are flowing. Is the Issues stream's event volume for this project normal for this time of day, or suspiciously flat? A flat stream during a reported outage means you may be in a silent drop failure, debug that first, because everything downstream is built on data you might not have. This is the check juniors skip and staff engineers make reflexively: never trust an empty dashboard until you've proven it's empty because the system is healthy, not because the pipe is clogged.

Second: scope the blast radius. Filter to, sort by users affected, and read the top of the stream. You're answering "how big and how new." A regression that's new in the last hour and hitting thousands of users is a different incident than a long standing issue someone just noticed. This step decides whether you're mitigating an active outage or investigating a chronic annoyance, and those call for opposite tempos.

Third: separate error from latency. Ask what kind of failure this is. If users say "errors / crashes," you stay in the Issues stream. If they say "slow / hanging / timing out," you pivot immediately to the Trace Explorer, because a duration problem barely registers in the error stream and you'll waste the window reading stack traces for a bug that isn't a throw. Getting this fork right in minute three saves you ten.

Fourth: read the story, not the exception. On the chosen issue, read breadcrumbs before stack frames and check the tag distribution before theorizing. The crash line is where it surfaced; the breadcrumbs and the tag clustering are where it came from. If the failure clusters on one release, you have a regression and a suspect commit. If it clusters on one browser or region, you have a compat or infra story. The stack trace is confirmation, not discovery.

Only after those four do you go deep. The sequence is: is the signal real becomes how bad becomes what type becomes what's the story, and each step is cheap and rules out a whole class of wasted effort.

Localizing the fault, cutting the search space in half.

The core question in this domain is always "which change or which dimension owns this?", and Sentry's structure gives you clean bisection axes:
Bisect by release. The single sharpest cut. Filter the issue by release and find the first version where firstSeen lands. Everything before that release is innocent; the diff between that release and its predecessor is your search space. With commits associated, suspect commit attribution narrows it further to specific files. This turns "somewhere in the codebase" into "these commits in this deploy" in one filter.
Bisect by environment. Does it reproduce in staging or only production? Production only points at data, scale, config, or third party integrations, things staging lacks, and immediately rules out pure logic bugs that would fire everywhere.
Bisect by tag dimension. Split the failing issue across your indexed tags. If it's 100% on one region, the fault is regional infra, not application logic. If it's on one plan tier, it's an entitlement or feature flag path. Each tag that concentrates the failure halves (or better) the space.
Bisect the trace at the service boundary. For latency, walk the waterfall span by span, always descending into the widest child. Is the time self time in this span or waiting on a downstream call? That single question halves the trace each level down until you're standing on the one span that owns the latency, the performance analog of a stack trace bisection.
Bisect the pipeline for missing events. When events are dropping, walk the ingestion gauntlet in order: DSN correct becomes not caught by an inbound filter becomes under the rate limit becomes spike protection not throttling becomes beforeSend not returning null becomes the network request actually leaving the client. Each stage either passes the event or eats it; checking them in pipeline order finds the culprit without guessing.

The hard bugs.

The heisenbug that vanishes when sampled. A latency problem is real, but the slow traces keep getting sampled out, so the waterfall you can open always looks fine. You're debugging by absence. The staff move: temporarily raise the sample rate for that specific transaction (via tracesSampler returning a high rate for the matching transaction name), or lean on Relay's dynamic sampling to retain interesting traces, until you catch a slow one in the act. Never conclude "it's fast" from sampled data, absence of a slow trace is not evidence of speed, it's evidence of sampling.

The split brain issue. A single bug is fragmenting into hundreds of issues because the exception message embeds a unique value, an ID, a timestamp, a user email, so every occurrence fingerprints differently. Frequency looks tiny per issue and you dismiss a widespread bug as rare. Corner it by fixing the fingerprint: an SDK side fingerprint array that pins the group by a stable key (mixing with a literal to extend rather than replace), or a server side fingerprint rule matching the message pattern. Remember rules apply to new events only, the old shards won't regroup until you merge them manually.

The prod only ghost. It fires in production, never in staging, and never on your machine. This is almost always data or scale or config the lower environments don't have, a null field only real customers produce, a race that only appears under production concurrency, a secret or feature flag set differently. Corner it with enrichment: attach the inputs (scrubbed) and the relevant config as context, add breadcrumbs at the branch points, ship, and let production hand you the reproduction it's been hiding. You debug prod only bugs by making prod tell you more, not by trying to reproduce locally.

The broken distributed trace. Latency clearly crosses services but the waterfall dead ends, spans from the downstream service are missing. The usual cause is a tracesSampler downstream that ignored the parent's sampling decision, so one service sampled the trace in and the next sampled it out, leaving a hole. Or a proxy/CORS layer stripped the / baggage headers. Corner it by verifying parent decision inheritance in every service's sampler and confirming the propagation headers survive each hop. The fix is correctness in the sampler, not more sampling.

The clock and order illusion. Breadcrumbs or spans appear out of order, or an event's timestamp disagrees with your logs, because a client's clock is skewed or async operations completed in non obvious order. You build a false causal story from a misleading timeline. Corner it by trusting server side receipt ordering and trace parent/child relationships over raw client timestamps, and treat any single client's wall clock as approximate. The span tree's parent child structure is the reliable causal record; the timestamps are not.

False trails.
The empty stream that "means we're fine." The most expensive false trail in this domain. No new issues can mean healthy, or can mean events are being dropped, the DSN is wrong, or an ad blocker is eating the browser SDK. Always verify the pipe before trusting the silence.
The dramatic stack trace that hit one person. A gnarly, deep exception is magnetic, but if the issue's affected users count is 1, it's probably a corrupted local state or a single flaky device, not your outage. The boring error with ten thousand users is the incident. Rank by blast radius, not by how scary the trace looks.
The error that's a symptom of latency. A flood of timeout exceptions in the error stream looks like an error bug, but the cause is upstream slowness. If you debug the exception you'll chase the messenger. When errors and slowness appear together, the trace usually owns the root cause and the errors are downstream fallout.
The "I changed the setting but nothing happened" trap. A fingerprint rule or alert edit that looks correct but seems ignored. It's almost never broken, it's that rules apply to new events only (the old issue won't regroup) or the filter is scoped to the wrong environment/release. The config is fine; your expectation of retroactive effect is the bug.
The regression blamed on the newest deploy. firstSeen on the current release feels like proof the latest deploy caused it, but a latent bug can be newly triggered by a data change, a third party outage, or a traffic pattern with no code change at all. Confirm the suspect commit actually touches the failing path before you roll back the wrong release.

When to stop debugging.

Root causing is a luxury purchased with time your users may not have. The staff level judgment is knowing when to stop understanding and start stabilizing, and Sentry gives you an unusually clean instrument for that call: crash free session rate. When Release Health shows the crash free rate for the current release below your agreed threshold, the decision is made for you, you roll back or mitigate first and root cause from the restored calm. You are not being lazy; you're refusing to debug a live wire.

Mitigate first when: the crash free rate crossed the line, the blast radius is large and growing, and a clean rollback target exists (the previous release was healthy). Root cause first when: the blast radius is small and stable, no clean rollback exists, or rolling back risks losing the only reproduction you have.

The discipline that separates staff from senior is preserving evidence while you stabilize. Before you roll back:
Note the release strings on both sides of the rollback so you can diff them afterward, the healthy predecessor and the sick current version.
Capture a representative issue and trace ID, or a saved search that isolates the failure, so the evidence survives even as new events pour in and bury it.
Screenshot or export the Release Health comparison at the moment of decision, the crash free delta that justified the rollback, because it'll shift the instant you deploy the fix and you'll want it for the postmortem.
Leave a comment on the issue stating the mitigation and the time, so the timeline is reconstructable and the next engineer doesn't re investigate a bug you already cornered.

Rolling back with the evidence preserved means you've stopped the bleeding and kept the autopsy possible. Rolling back in a panic, losing the release strings and the reproducing trace, means you've traded a live incident for a mystery you'll relive next deploy. Stabilize first, but never at the cost of the evidence, that's the whole move.

See also.
Tools, the instrument panel these debugging moves operate on.
Concepts ladder, the mental model and vocabulary underneath.
Debugging, general systematic debugging discipline, provider agnostic.
Incident response, the mitigate first playbook this section feeds into.
SRE reliability engineering, where crash free rate becomes an SLO.


Part 16. Tools.

Sentry: Tools.
The staff engineer's instrument panel, which surface answers which question when an app is misbehaving, and what to wire up before you ever need it.

Sentry is not one tool; it's a rack of them sharing one ingestion pipe. The Issues stream, the Trace Explorer, Release Health, alert rules, the SDK's own hooks, each answers a different question, and the fastest way to look junior is to stare at the wrong one during an incident. This page is about knowing, in the first thirty seconds, which instrument to reach for and why.

The toolbox at a glance.

Core tools, deeply.

The Issues stream.

What it is: the deduplicated list of problems. Sentry has already collapsed thousands of raw events into a handful of issues via the grouping algorithm, so each row is a class of failure, not a single crash.

How a staff engineer actually uses it: not by scrolling top to bottom. You sort and filter. The tutorial teaches you to open the newest red thing; the staff move is to sort by users affected or events in the last hour, scoped to and the release you just shipped. A single error hitting ten thousand users outranks a dramatic looking stack trace that hit one intern's laptop. You read the stream as a triage queue ordered by blast radius, and you lean on the "first seen / last seen / regressed" signals to separate a brand new regression from ancient background noise everyone already agreed to ignore.

Power move: filter to. That one query turns the whole stream into "what did my deploy just break," which is the only question that matters in the first minutes after shipping.

Blind spot: the stream tells you what broke and how widely, it says nothing about why it's slow or whether the error is a symptom of upstream latency. An error stream with zero new issues does not mean the system is healthy; it means nothing is throwing. Timeouts, degraded p95, and silent data corruption don't necessarily surface here.

The issue detail / event page.

What it is: the full dossier for occurrences of one issue, the stack trace, the breadcrumb trail, the attached tags, the user, the context objects, and (if wired) the linked trace.

How a staff engineer actually uses it: you read it bottom up and outside in. First the breadcrumbs, because the crash is rarely the cause, the trail of the last few actions before it usually is. Then the tags to see if the failure clusters on one dimension (one release, one browser, one region, one plan), because a failure that only happens on is a regression and a failure only on Safari is a compat bug, same stack trace, completely different investigation. Only then the stack frames. Juniors start at the exception message; the message is the last thing that happened.

Power move: jump straight from the event to its suspect commit (populated when you associate commits with releases). If Sentry can point at "these three commits touched this file in this release," you've compressed the search space before reading a single frame.

Blind spot: one event is an anecdote. The event page can seduce you into deep diving a single weird occurrence that is not representative. Always glance back at the issue level aggregate, frequency, tag distribution, before you commit an hour to one JSON envelope.

The Trace Explorer / waterfall.

What it is: the performance side of the house. A transaction is the root span for one unit of work; its child spans are the nested operations (a query, a cache hit, a downstream call). The waterfall lays them out in time across every service the trace touched.

How a staff engineer actually uses it: you don't read spans left to right; you look for the widest bar that starts late, then ask whether its width is self time or waiting on a child. A fat parent span that's fat only because one child is fat means the parent is innocent, the child is the crime scene. You follow the trace across the / baggage propagation boundary from frontend into backend, because "the API is slow" and "the frontend is slow rendering the API's response" look identical from the browser and opposite in the waterfall.

Power move: compare a slow trace against a fast one for the same transaction name. The span that's present or wide in the slow one and absent or thin in the fast one is your answer, without any theorizing about what should be slow.

Blind spot: the waterfall only shows what you instrumented and what got sampled. An un instrumented operation (a synchronous file read, a third party SDK doing work off span) shows up as unexplained gap time inside a parent, time you can see but not attribute. And a trace that got sampled out simply isn't there; absence of a slow trace is not proof of speed.

Release Health.

What it is: the sessions view. A session is one user app interaction; crash free session rate is sessions that ended cleanly divided by total. It gives errors a denominator.

How a staff engineer actually uses it: as the rollback instrument. Raw error counts always go up after a deploy because traffic goes up, the honest question is "did the crash free rate drop." You put the new release next to its predecessor and read the delta. A release whose crash free sessions percentage falls below your agreed threshold is a data backed rollback decision you can defend to anyone, versus "it feels worse."

Power move: watch adoption alongside crash free rate. Early in a rollout the new release has few sessions, so its rate is statistically noisy, one crash swings it wildly. Waiting for adoption to climb before trusting the number keeps you from rolling back on a phantom.

Blind spot: sessions require a configured release and SDK session tracking; if those aren't set, this whole view is dark, and it'll be dark exactly when you're mid incident wishing you had it. It also measures crashes, not correctness, a release can be 100% crash free while silently returning wrong data.

The SDK hooks: scope, breadcrumbs, beforeSend.

What it is: the code side controls that decide what every event contains before it leaves the process, the scope (user, tags, context that ride along), auto and manual breadcrumbs, and the beforeSend / beforeSendTransaction hooks that get last look at each event.

How a staff engineer actually uses it: as the lever that makes every other tool useful. The Issues stream can only filter by region if you set region as a tag. The event page can only answer "who" if you called setUser. beforeSend is where you scrub PII before data leaves your network, the only place that's true, because server side scrubbing runs after the data already arrived. Staff engineers treat the SDK config as the schema for their entire observability story, not an afterthought.

Power move: use beforeSend to both scrub and drop. Returning null from it discards the event entirely, the cleanest way to kill a known noise error client side before it ever costs quota, and to guarantee a sensitive field never transits the wire.

Blind spot: hooks only shape events the SDK actually captures. They can't retroactively fix already ingested data, and a bug inside beforeSend can silently swallow real errors, the hook that's supposed to protect your pipeline becomes an invisible drain. It also can't see what the SDK never instrumented in the first place.

and the bundler plugins.

What it is: the CI/CD side tooling that injects Debug IDs, uploads source maps, and stamps builds with a release plus associated commits.

How a staff engineer actually uses it: as a non negotiable build step, not a manual chore. Minified production stack traces are unreadable garbage without source maps, and the modern link is the Debug ID, a UUID injected into both the built file and its map so Sentry matches them deterministically, with no fragile dependence on release names or URLs. The staff move is to make this fail the build if it fails to upload, so you never discover on the night of the incident that this release's traces don't resolve.

Power move: associate commits with the release in the same CI step. That's what lights up suspect commit attribution later, an investment of two lines of CI config that pays out as "here's who probably broke it" during every future regression.

Blind spot: it can only tie future builds to readable traces. A release that shipped without Debug ID injection is permanently unreadable in Sentry, you can't retrofit it. This is a "set it up before you need it or lose the data forever" tool.

Choosing under pressure.

"The app is throwing errors / users are reporting crashes." Issues stream first, scoped to production and sorted by users affected. Confirm it's real and size the blast radius before touching anything else. Then the event page for the story, then Release Health to check if a deploy caused it.

"It's slow / timing out." Skip the error stream, this is a duration problem, not a throw. Go straight to the Trace Explorer, find a representative slow trace, and read the waterfall for the widest late starting span. Errors may be a downstream symptom of the slowness, so lead with tracing.

"We just deployed and something feels off." Release Health, comparing the new release to the previous one on crash free rate, plus the Issues stream filtered to. You're answering one question: did this deploy regress us, yes or no, with a number.

"Is this incident hitting everyone or just a segment?" Discover/search on tags. Filter the failing issue by region, plan, browser, release, whichever tags you set. A failure that clusters on one dimension tells you both the blast radius and, often, the cause. If you never set the tag, you can't ask the question, which is the whole argument for the next section.

Setup that pays rent.

The incident is not the time to add logging. Every one of these is worthless if you configure it after the outage starts, because it only shapes events going forward, you can't backfill the crash that already happened. Wire these up in the calm:
Consistent environment and release on every service, from day one. Without environment, staging noise contaminates your production baseline and metric alerts fire on test runs. Without release, Release Health is dark and you have no rollback signal and no suspect commit attribution. These two fields underpin half the platform; set them in a shared init module so no service can forget.
Debug IDs + source map upload in CI, as a build failing step. The single highest leverage setup task. It's the difference between a production stack trace that names your function and original line versus a mangled one liner you can't act on. Retrofitting is impossible, so the cost of skipping it is paid at the worst possible moment.
A deliberate tag taxonomy. Decide now which dimensions you'll want to slice by, plan, region, feature flag, tenant, and set them as indexed tags via the scope. Tags are searchable; context objects are not. Every "is it everyone or a segment?" question during an incident is answerable only if the tag already exists.
beforeSend scrubbing + sendDefaultPii set intentionally. Leave sendDefaultPii false unless you have explicit consent and a retention policy, because true opts you into capturing IPs, cookies, and headers. Put your PII scrubber in beforeSend so sensitive fields are stripped before data leaves your network, the only layer where that's guaranteed. Compliance designed in is structural; bolted on after a leak is a breach report.
Alerts built while calm, filtered to production, routed explicitly. An issue alert for brand new high frequency errors and a metric alert with warning then critical thresholds on error rate or p95, each scoped and routed to the actual on call destination. Built during an incident, they either don't exist yet or page the wrong person; built beforehand, they're the reason you find out before your customers tweet.
Spike protection on, rate limits and inbound filters set. So one bad deploy can't torch a month of quota in an hour, and known junk (browser extension errors, bots, localhost) never counts against you. These drops are free and pre quota, the cheapest defense there is, and invisible until the day a runaway loop would have bankrupted your event budget.

See also.
Debugging at Staff Level, how to actually corner the bugs these tools surface.
Concepts ladder, the vocabulary and mental model these tools operate on.
SLOs and alerting, turning Sentry's metric alerts into reliability targets.
OpenTelemetry, the open standard behind trace propagation.
Incident response, the playbook these tools feed into during an outage.


Part 17. Dictionary.

Sentry, Error & Performance Monitoring: Dictionary.

Exhaustive, alphabetically sorted glossary of Sentry terms of art. Every entry is grounded in official Sentry documentation. Where precise limits or pricing figures change frequently, the entry says "check current docs" rather than risk staleness.

A.

Advanced data scrubbing
A rule based PII removal system configurable in the Sentry project settings (or in a Relay static mode config file) that applies regex and selector patterns to strip sensitive fields before events are stored. It extends the basic "safe fields" list with arbitrary selectors such as $http.headers.Authorization or. Relay applies these rules in process before forwarding events to Sentry's ingest, keeping PII from ever leaving your infrastructure when used in static mode.

AI assisted grouping (Seer)
An optional Sentry feature (branded "Seer") that uses a machine learning model to compare a new incoming event against existing issues and suggests or auto applies a merge when the events are semantically similar even if their stack traces differ. It only acts on new events and never splits issues that were already grouped by fingerprint. Enable it per project in Settings becomes Issue Grouping.

Alert
A configured rule that fires a notification when a condition is met. Sentry has two primary alert types: Issue Alerts (trigger on event conditions) and Metric Alerts (trigger on aggregate measurements). Alerts can notify via email, Slack, PagerDuty, webhooks, and other integrations.

Alert rule
The saved configuration object for an alert, specifying the condition (e.g., "error count 100 in 5 minutes"), the environment, the notification channels, and the resolution threshold. Alert rules live under Alerts becomes Alert Rules in the Sentry UI.

Attachment
Binary or text data (e.g., log files, screenshots, minidumps) uploaded alongside an event. Attachments are stored with the event and visible on the Issue Details page. Minidump files for native crash reports are a common attachment type.

B.

baggage header
An HTTP request header (baggage) used alongside to propagate Sentry's Dynamic Sampling Context (DSC) across service boundaries. It carries key value pairs such as, and, letting downstream services make consistent sampling decisions. Sentry SDKs inject and extract this header automatically when distributed tracing is enabled.

beforeSend
An SDK callback option passed to Sentry.init that is invoked just before an error event is sent to Sentry. Returning null drops the event; returning the (optionally modified) event sends it. Use it to scrub PII, filter noise, or enrich events client side. Example.

beforeSendTransaction
The equivalent of beforeSend for performance transaction events. It receives the transaction envelope before transmission and can be used to drop or modify transactions, for example to filter out health check routes. Return null to discard the transaction.

Breadcrumb
A structured log entry recorded in the SDK's in memory buffer that describes an action or event leading up to an error. Breadcrumbs are not sent individually; they are bundled into the next event the SDK transmits. Common automatic breadcrumbs include HTTP requests, console logs, UI clicks, and navigation events. The buffer is capped (check current docs for the per SDK limit, typically 100 entries).

Bundler plugin
An official Sentry package (e.g., ) that automates source map upload, Debug ID injection, and release creation as part of a build step. Using a bundler plugin is the recommended approach over manual invocations for most JavaScript projects.

C.

captureException
An SDK method  that manually sends an exception event to Sentry. It captures the error object, attaches the current scope's context (user, tags, breadcrumbs), and generates a stack trace. Use it inside catch blocks or error boundaries when you want explicit control over what gets reported.

captureMessage
An SDK method  that sends a plain text event to Sentry without an attached exception. Useful for reporting non exception anomalies (e.g., a business logic invariant violation). The second argument sets the severity level (, ).

Crash
An unhandled error or exception that terminates a session or causes an application to stop functioning. Sentry distinguishes crashes from handled errors; crashes drive the crash free rate metrics in Release Health.

Crash free sessions
The percentage of sessions in a given time range and release that did not end in a crash. Calculated as. A key Release Health metric; a declining crash free session rate signals a regression.

Crash free users
The percentage of distinct users (identified by Sentry's user identity) in a given time range and release who did not experience a crash. Complements crash free sessions by weighting the metric by affected people rather than session count.

Custom instrumentation
Manually added SDK calls to create transactions and spans beyond what auto instrumentation provides. For example, wrapping a database call in lets you see its duration in the Waterfall view. Required for code paths not covered by Sentry's automatic integrations.

D.

Data scrubbing
The process of removing or masking sensitive information from events before they are stored in Sentry. Occurs at three layers: SDK side (via beforeSend/beforeSendTransaction), Relay side (Advanced Data Scrubbing rules applied in process), and server side (Sentry's built in scrubbers for common PII patterns like credit card numbers and social security numbers).

Debug ID
A unique identifier injected by the Sentry bundler plugin (or ) into each JavaScript bundle at build time, and also embedded in the corresponding uploaded source map. Sentry uses the Debug ID to reliably match a deployed bundle to its source map even when filenames change across releases. It supersedes the older URL based source map matching strategy and is now the default approach.

DSN (Data Source Name)
A URL like string that tells the Sentry SDK where to send events. It encodes the protocol, public key, Sentry host, and project ID. Example. If the DSN is absent or invalid, the SDK silently drops all events. Treat it as semi public (it only allows event ingestion, not data reads), but avoid committing it in public repos if you want to limit ingestion abuse.

Distributed trace
A single logical request's journey recorded across multiple services, each contributing one or more spans linked by a shared trace ID. Sentry stitches spans from different services (and different SDKs) into a unified Waterfall view, making cross service latency and error propagation visible. Requires trace propagation headers ( and baggage) to be forwarded between services.

Dynamic sampling
A server side mechanism in Sentry (and configurable in Relay) that adjusts effective sampling rates for transactions based on real time quota usage, release, environment, and other attributes, ensuring representative coverage without exceeding plan limits. The Dynamic Sampling Context (DSC) carried in the baggage header gives downstream services the data needed to make consistent keep/drop decisions.

E.

Enriching events
The practice of attaching additional metadata to events, user identity, custom tags, extra context, breadcrumbs, so that issues are easier to diagnose. Done via the Scope API (setUser, setTag, setContext) before an event is captured.

Environment
A string value (e.g., production, staging, development) attached to every event via. Environments partition data in the Sentry UI, letting you filter issues, alerts, and performance data by deployment tier. An issue in staging can be tracked separately from the same error in production.

Event
The atomic unit of data sent to Sentry. An event represents a single occurrence, an error, a message, or a transaction, and contains a timestamp, platform info, SDK metadata, the current scope's context, breadcrumbs, and the primary payload (exception or message). Each event gets a unique event ID (UUID).

Event ID
A UUID assigned to each event at capture time. It appears in the Sentry UI and can be shown to end users (e.g., ) as a reference number for support tickets.

F.

Fingerprint
An array of strings that uniquely identifies how an event should be grouped. Sentry computes a fingerprint for every event; events with identical fingerprints are merged into the same Issue. You can override the default fingerprint client side, via server side fingerprinting rules in the UI, or via composition. Example: groups all database errors together while still distinguishing sub types by their default stack trace component.

A template variable used in fingerprint rules that expands to the fingerprint Sentry's built in grouping algorithm would have produced. Combining it with custom values lets you refine grouping without discarding stack trace information entirely. Example rule: matchers on error.type = TimeoutError becomes fingerprint.

G.

Global scope
The top level Sentry scope that persists for the lifetime of the SDK. Data set on the global scope (e.g., called at app startup) is attached to every subsequent event. Contrast with isolation scope and span scope, which are narrower and short lived.

Grouping algorithm
The versioned server side logic Sentry uses to compute a default fingerprint from an event's stack trace, exception type, and message. Sentry periodically releases new algorithm versions (e.g., ); projects can be migrated to newer versions in Settings becomes Issue Grouping. Changing the algorithm version may re group existing issues.

H.

Head based sampling
A sampling strategy where the keep/drop decision for a trace is made at its origin (the "head" service) before any downstream spans are created. The decision propagates via the header's sampled flag. All services in the trace inherit this decision, ensuring a trace is either fully sampled or fully dropped across services.

I.

Inbound filter
A server side rule (configured per project in Sentry Settings becomes Inbound Filters) that drops matching events before they consume quota. Built in filters include "browser extensions," "localhost," "known legacy browsers," and specific error messages. Custom filters can match on error message substrings. Filtered events count against a separate filtered events quota, not the main error quota (check current docs for specifics).

Issue
A deduplicated group of Events that share the same fingerprint. An Issue has a single title, status (unresolved/resolved/ignored/archived), assignee, first seen/last seen timestamps, and an event count. When a new event arrives with a matching fingerprint, it increments the existing Issue rather than creating a new one. Resolving an Issue and then seeing the same fingerprint again triggers a regression notification.

Issue alert
An alert type that fires based on conditions evaluated per event or per issue, such as "a new issue is created," "the event count exceeds N in M minutes," or "an issue is seen for the first time in an environment." Issue alerts operate on raw event streams rather than aggregated metrics.

Isolation scope
A scope that is cloned from the current scope at the start of a request or async context, isolating mutations within that request from other concurrent requests. In server environments (Node.js, Python), the SDK uses isolation scopes to prevent user A's context from leaking into user B's event. creates one explicitly.

M.

Metric alert
An alert type that fires when an aggregated metric (e.g., error rate, p95 latency, Apdex) crosses a threshold over a rolling time window. Metric alerts have two thresholds: a warning threshold that triggers a lower severity notification and a critical threshold that triggers the high severity action. Both thresholds are optional; you can configure one or both.

Minidump
A compact crash report format (used on Windows via WER, and by Breakpad/Crashpad on cross platform native apps) that Sentry's native SDKs upload as an attachment. Sentry processes the minidump server side to produce a symbolicated stack trace.

O.

Organization
The top level container in Sentry that holds multiple projects, members, teams, and billing settings. Organization level settings (SSO, relay keys, global rate limits) apply across all projects within it.

P.

p95 latency
The 95th percentile of transaction durations, the duration below which 95% of requests complete. A standard performance SLI. In Sentry's Performance views, p50, p75, p95, and p99 are all surfaced. p95 is commonly used because it captures tail latency without being as noisy as p99.

Parent sampling decision
When a service receives an inbound request that already carries a header with a sampled bit, that bit is the parent sampling decision. In head based sampling, the child service inherits this decision (the SDK's tracesSampler receives it as parentSampled in samplingContext). This ensures the entire distributed trace is kept or dropped consistently.

Performance monitoring
Sentry's capability to track the speed and health of transactions and spans. It provides Waterfall views, aggregate latency distributions, Apdex scores, and throughput charts. Performance monitoring is distinct from error monitoring and requires setting (or a tracesSampler).

PII (Personally Identifiable Information)
Data that can identify a specific individual, names, email addresses, IP addresses, user IDs, etc. Sentry's default behavior does not attach PII like IP addresses unless is set. PII scrubbing rules (server side, Relay side, and SDK side) strip known PII patterns from events.

Platform
The language/framework identifier that tells Sentry how to render an event's stack trace and which integrations to apply (e.g., javascript, python, java, native). Set automatically by the SDK; used server side to choose the correct symbolicator and UI renderer.

Project
A Sentry entity that corresponds to a single deployable service or app, identified by a DSN. Projects live inside an Organization, belong to one or more Teams, and have independent settings for alert rules, inbound filters, grouping, and quotas.

Q.

Quota
The maximum number of billable events (errors, transactions, replays, etc.) your Sentry plan allows per month. Events beyond the quota are either dropped or stored depending on plan configuration. Spike Protection and rate limits help prevent a single incident from exhausting the monthly quota. Check current Sentry pricing docs for plan specific limits.

R.

Rate limit
A cap on the number of events Sentry (or Relay) will accept per unit of time. Rate limits can be set at the project, DSN, or organization level. When a rate limit is hit, the SDK receives a 429 response and the server returns a header; the SDK backs off automatically. Rate limits complement Spike Protection.

Relay
A Sentry maintained open source service (written in Rust) that acts as a data pipeline between your SDKs and Sentry's ingest infrastructure. Relay handles envelope parsing, PII scrubbing, rate limiting, Dynamic Sampling, and event normalization locally, before forwarding to Sentry. Available in three modes: managed (config pulled from Sentry), static (config stored locally, no outbound config calls), and proxy (pass through with no processing). Self hosted Relay is common in enterprise environments with strict data residency requirements.

Release
A string (typically a version number, Git SHA, or semantic version tag) that identifies a specific deployment of your code. Set via. Releases unlock source map association, Release Health tracking, Suspect Commits, and deployment tracking. Format recommendation: (e.g., ).

Release adoption
A Release Health metric showing what fraction of your user base or session base has upgraded to a given release. Sentry plots adoption curves over time so you can see whether a new release is rolling out normally or is stalling.

Release health
The set of metrics Sentry tracks per release to assess its stability: crash free session rate, crash free user rate, session volume, and adoption percentage. Visible in Releases becomes Release Details. Requires the SDK to be configured to track sessions (automatic in most SDKs when release is set).

S.

samplingContext
The object passed to a tracesSampler function containing information about the transaction being started. In JavaScript SDKs it typically includes name (transaction name), attributes (span attributes), parentSampled (the parent trace's sampling decision), and parentSampleRate. Use it to make context aware sampling decisions (e.g., sample health checks at 1%, checkout flows at 100%).

Scope
A container of contextual metadata (user, tags, extra context, fingerprint, breadcrumbs, level) that is automatically attached to every event captured while that scope is active. Scopes form a hierarchy: global becomes isolation becomes span. creates a temporary child scope for one off context mutations without polluting the global scope.

SDK fingerprinting
Setting a custom fingerprint on an event client side before it is sent. Done by mutating event.fingerprint inside beforeSend, or by calling before captureException. SDK fingerprinting takes precedence over server side fingerprint rules.

Self hosted Relay
A deployment of the Relay service on infrastructure you control, typically in front of Sentry Cloud. Events flow: SDK becomes your Relay becomes Sentry ingest. This keeps raw event data (including PII that hasn't yet been scrubbed) within your network perimeter until after scrubbing is applied.

sendDefaultPii
An SDK init option  that instructs the SDK to include data that is considered PII by default, such as the user's IP address, cookies, and request headers. Disabled by default to comply with privacy regulations. When enabled, the server side scrubber still applies to the stored event.

sentry cli
Sentry's official command line tool for tasks that don't belong in the SDK: uploading source maps, creating releases, associating commits, injecting Debug IDs, and managing Sentry projects and organizations. Installable via npm  or as a standalone binary. Used directly or invoked internally by bundler plugins.

header
An HTTP request header  that propagates trace identity and the head based sampling decision across service boundaries. The SDK injects it on outgoing HTTP calls and extracts it from incoming requests. Together with the baggage header, it enables end to end distributed tracing.

Sentry.init
The SDK initialization function called once at application startup. It accepts a configuration object with at minimum a dsn, plus optional settings for environment, release, tracesSampleRate, integrations, beforeSend, and many others. Until Sentry.init completes, no events are captured.

Server side fingerprint rule
A fingerprinting rule configured in the Sentry UI (Settings becomes Issue Grouping becomes Fingerprint Rules) that is evaluated server side when an event arrives. Rules use a matcher (e.g., error.type, message, logger) and a replacement fingerprint. They take precedence over the default algorithm but are overridden by SDK set fingerprints.

Session
A period of user activity tracked by the Sentry SDK, bounded by app start/resume (session start) and app background/close/crash (session end). Sessions power Release Health metrics. Each session is either "healthy" (ended cleanly), "crashed" (ended with an unhandled error), "errored" (had a handled error but didn't crash), or "abnormal" (ended without a proper close, e.g., OOM kill).

setContext
An SDK method  that attaches an arbitrary key value object to the current scope under a named context key. Contexts appear in the "Additional Data" section of the Issue Details page. Example.

setTag
An SDK method  that attaches a searchable string tag to the current scope. Tags are indexed by Sentry and appear as filterable facets in the issue search and performance views. Keep tag cardinality low (avoid UUIDs or timestamps as tag values) to avoid performance degradation.

setUser
An SDK method  that records who was logged in when the event occurred. The user object is attached to all subsequent events on the current scope. Setting is not required to send a user object; you can explicitly set whatever user fields you consider non PII.

SLO (Service Level Objective)
A target reliability goal expressed as a percentage of successful interactions over a time window (e.g., "99.9% of requests respond under 200 ms over 30 days"). Sentry's Metric Alerts and performance dashboards are often configured to track and alert against SLOs, though Sentry does not have a built in SLO management feature as of mid 2026, teams typically model SLOs via custom metric alerts and dashboards.

Source map
A JSON file that maps minified/transpiled JavaScript back to the original source. Sentry uses source maps to display readable stack traces instead of minified line:column references. Source maps must be uploaded to Sentry (via or a bundler plugin) and linked to the release via Debug IDs or URL patterns.

Span
A single timed operation within a transaction, representing a discrete unit of work (e.g., an HTTP call, a database query, a cache lookup). Spans have a name, start timestamp, duration, status, and optional attributes. Spans nest hierarchically; the root span of a transaction is the transaction itself.

Spike protection
An automatic safeguard that temporarily limits event ingestion when the event volume for an organization exceeds a threshold significantly above its recent baseline. Spike protection prevents a sudden error storm from consuming the entire monthly quota in minutes. It can be configured or disabled in project settings; events dropped by spike protection are not billed.

Suspect commits
A Sentry feature that identifies the Git commit(s) most likely to have introduced an error, based on the files in the error's stack trace and the diff of recent commits to those files. Requires connecting a source code integration (GitHub, GitLab, Bitbucket) and associating commits with releases. Displayed prominently on the Issue Details page to speed up root cause investigation.

T.

Tag
A key value string pair indexed by Sentry and searchable across issues and performance data. Tags are set via or attached in beforeSend. Common built in tags include environment, release, browser, os, url, and server name. Custom tags let you filter issues by application specific dimensions (e.g., ).

tracesSampleRate
An SDK init option (a number between and ) that sets the uniform probability that any given transaction will be sampled and sent to Sentry. disables performance monitoring; samples everything. For production, values like, are common. Mutually exclusive with tracesSampler in practice (if both are set, tracesSampler takes precedence and can fall back to tracesSampleRate by returning null/undefined).

tracesSampler
An SDK init option accepting a function that receives a samplingContext object and returns a sample rate (0, 1) or null/undefined to fall back to tracesSampleRate. Enables per transaction sampling logic: health checks at 0%, critical user flows at 100%, everything else at 10%. Takes precedence over tracesSampleRate when a non null value is returned.

Transaction
The root span of a distributed trace segment, representing a single unit of work in your application (e.g., one HTTP request, one background job). In older SDK versions, transactions were a distinct concept; in newer SDK versions they are modeled as the root span. Transactions appear in the Performance views and are the unit on which tracing quota is consumed.

Trace propagation
The mechanism by which trace context (trace ID, span ID, sampling decision, DSC) is forwarded from one service to the next so that Sentry can stitch spans into a single distributed trace. SDKs propagate context automatically via HTTP headers (, baggage) for known HTTP clients; tracePropagationTargets controls which outgoing URLs get headers injected.

tracePropagationTargets
An SDK init option (array of strings or regexes) that controls which outgoing HTTP request URLs receive the and baggage headers. Only URLs matching a target get trace context injected. Prevents unintentional cross origin header leakage. Default behavior varies by SDK, check current docs.

U.

Unhandled exception
An error that propagates to the top of the call stack without being caught by a block (or equivalent). Sentry SDKs register global error handlers (e.g., window.onerror, ) to automatically capture unhandled exceptions as events. These events typically produce a crash and terminate a session.

W.

Warning vs. critical threshold
In Metric Alerts, two independently configurable thresholds. The warning threshold triggers a lower severity notification (yellow in the UI) when the metric approaches a danger zone. The critical threshold triggers the high severity action (red in the UI) when the metric clearly violates the SLO. An alert returns to "OK" when the metric drops back below the warning threshold (for "above" alerts) or rises above it (for "below" alerts). You can configure one or both thresholds; at least one is required.

Waterfall view
A visual representation of a distributed trace in which each span is drawn as a horizontal bar on a timeline, indented to reflect parent child relationships. The waterfall shows where time is spent (database, HTTP, rendering, etc.) and makes serial vs. parallel execution visible. Accessed via a transaction's event detail page in Sentry's Performance section.

withScope
An SDK method  that creates a temporary child scope, executes the callback synchronously, and then discards the scope. Any tags, context, or fingerprints set inside the callback apply only to events captured within it. The canonical pattern for adding one off context to a single captureException call without polluting the global scope.

Appendix: Quick reference table.
