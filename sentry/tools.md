---
title: "Sentry — Error & Performance Monitoring: TOOLS"
tags: [sentry, observability, error-monitoring, performance, study-guide, tools]
---

# Sentry: Tools

> The staff engineer's instrument panel — which surface answers which question when an app is misbehaving, and what to wire up before you ever need it.

Sentry is not one tool; it's a rack of them sharing one ingestion pipe. The Issues stream, the Trace Explorer, Release Health, alert rules, the SDK's own hooks — each answers a different question, and the fastest way to look junior is to stare at the wrong one during an incident. This page is about knowing, in the first thirty seconds, which instrument to reach for and why.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Issues stream** | "What is broken, how often, and to whom?" | The default landing pad. Any report of "the app is throwing errors." |
| **Issue detail (event page)** | "What exactly happened on one occurrence — stack, breadcrumbs, tags, user?" | You have an issue; you need the story of a single crash. |
| **Trace Explorer / waterfall** | "Where did the time go across services?" | Latency complaints, timeouts, "it feels slow" — anything about *duration*, not *errors*. |
| **Release Health** | "Is this deploy healthier or sicker than the last one?" | Right after a deploy; deciding whether to roll back. |
| **Discover / search + tags** | "How many, filtered by which dimension?" | Scoping blast radius: which region, plan, release, browser. |
| **Alerts (issue + metric)** | "Tell me when this crosses a line, without me watching." | Set up in calm; they page you in the storm. |
| **SDK hooks (`beforeSend`, scope, breadcrumbs)** | "What data leaves the app, enriched or scrubbed how?" | Configured in code, before deploy — the shape of every event downstream. |
| **`sentry-cli` / bundler plugins** | "Are builds tied to readable stack traces and the right release?" | CI/CD wiring for source maps, Debug IDs, release + commit association. |
| **Inbound filters / rate limits / spike protection** | "What noise never counts against quota?" | Project settings, defended proactively — the budget layer. |

---

## Core tools, deeply

### The Issues stream

**What it is:** the deduplicated list of problems. Sentry has already collapsed thousands of raw events into a handful of issues via the grouping algorithm, so each row is a *class* of failure, not a single crash.

**How a staff engineer actually uses it:** not by scrolling top-to-bottom. You sort and filter. The tutorial teaches you to open the newest red thing; the staff move is to sort by **users affected** or **events in the last hour**, scoped to `environment:production` and the release you just shipped. A single error hitting ten thousand users outranks a dramatic-looking stack trace that hit one intern's laptop. You read the stream as a triage queue ordered by blast radius, and you lean on the "first seen / last seen / regressed" signals to separate a brand-new regression from ancient background noise everyone already agreed to ignore.

**Power move:** filter to `is:unresolved firstSeen:-1h release:<the-release-you-just-deployed>`. That one query turns the whole stream into "what did my deploy just break," which is the only question that matters in the first minutes after shipping.

**Blind spot:** the stream tells you *what broke and how widely* — it says nothing about *why it's slow* or whether the error is a symptom of upstream latency. An error stream with zero new issues does not mean the system is healthy; it means nothing is *throwing*. Timeouts, degraded p95, and silent data corruption don't necessarily surface here.

### The issue detail / event page

**What it is:** the full dossier for occurrences of one issue — the stack trace, the breadcrumb trail, the attached tags, the user, the context objects, and (if wired) the linked trace.

**How a staff engineer actually uses it:** you read it bottom-up and outside-in. First the **breadcrumbs**, because the crash is rarely the cause — the trail of the last few actions before it usually is. Then the **tags** to see if the failure clusters on one dimension (one `release`, one `browser`, one `region`, one `plan`), because a failure that only happens on `release:2.4.1` is a regression and a failure only on Safari is a compat bug — same stack trace, completely different investigation. Only then the stack frames. Juniors start at the exception message; the message is the *last* thing that happened.

**Power move:** jump straight from the event to its **suspect commit** (populated when you associate commits with releases). If Sentry can point at "these three commits touched this file in this release," you've compressed the search space before reading a single frame.

**Blind spot:** one event is an anecdote. The event page can seduce you into deep-diving a single weird occurrence that is not representative. Always glance back at the issue-level aggregate — frequency, tag distribution — before you commit an hour to one JSON envelope.

### The Trace Explorer / waterfall

**What it is:** the performance side of the house. A transaction is the root span for one unit of work; its child spans are the nested operations (a query, a cache hit, a downstream call). The waterfall lays them out in time across every service the trace touched.

**How a staff engineer actually uses it:** you don't read spans left to right; you look for the **widest bar that starts late**, then ask whether its width is *self time* or *waiting on a child*. A fat parent span that's fat only because one child is fat means the parent is innocent — the child is the crime scene. You follow the trace across the `sentry-trace` / `baggage` propagation boundary from frontend into backend, because "the API is slow" and "the frontend is slow rendering the API's response" look identical from the browser and opposite in the waterfall.

**Power move:** compare a slow trace against a fast one for the *same* transaction name. The span that's present or wide in the slow one and absent or thin in the fast one is your answer, without any theorizing about what *should* be slow.

**Blind spot:** the waterfall only shows what you instrumented and what got sampled. An un-instrumented operation (a synchronous file read, a third-party SDK doing work off-span) shows up as unexplained gap time inside a parent — time you can *see* but not *attribute*. And a trace that got sampled out simply isn't there; absence of a slow trace is not proof of speed.

### Release Health

**What it is:** the sessions view. A session is one user-app interaction; crash-free session rate is sessions that ended cleanly divided by total. It gives errors a denominator.

**How a staff engineer actually uses it:** as the rollback instrument. Raw error counts always go up after a deploy because traffic goes up — the honest question is "did the crash-free *rate* drop." You put the new release next to its predecessor and read the delta. A release whose crash-free-sessions percentage falls below your agreed threshold is a data-backed rollback decision you can defend to anyone, versus "it feels worse."

**Power move:** watch **adoption** alongside crash-free rate. Early in a rollout the new release has few sessions, so its rate is statistically noisy — one crash swings it wildly. Waiting for adoption to climb before trusting the number keeps you from rolling back on a phantom.

**Blind spot:** sessions require a configured `release` and SDK session tracking; if those aren't set, this whole view is dark, and it'll be dark exactly when you're mid-incident wishing you had it. It also measures *crashes*, not *correctness* — a release can be 100% crash-free while silently returning wrong data.

### The SDK hooks: scope, breadcrumbs, `beforeSend`

**What it is:** the code-side controls that decide what every event *contains* before it leaves the process — the scope (user, tags, context that ride along), auto- and manual breadcrumbs, and the `beforeSend` / `beforeSendTransaction` hooks that get last look at each event.

**How a staff engineer actually uses it:** as the lever that makes every *other* tool useful. The Issues stream can only filter by `region` if you set `region` as a tag. The event page can only answer "who" if you called `setUser`. `beforeSend` is where you scrub PII *before data leaves your network* — the only place that's true, because server-side scrubbing runs after the data already arrived. Staff engineers treat the SDK config as the schema for their entire observability story, not an afterthought.

**Power move:** use `beforeSend` to both *scrub* and *drop*. Returning `null` from it discards the event entirely — the cleanest way to kill a known-noise error client-side before it ever costs quota, and to guarantee a sensitive field never transits the wire.

**Blind spot:** hooks only shape events the SDK actually captures. They can't retroactively fix already-ingested data, and a bug *inside* `beforeSend` can silently swallow real errors — the hook that's supposed to protect your pipeline becomes an invisible drain. It also can't see what the SDK never instrumented in the first place.

### `sentry-cli` and the bundler plugins

**What it is:** the CI/CD-side tooling that injects Debug IDs, uploads source maps, and stamps builds with a `release` plus associated commits.

**How a staff engineer actually uses it:** as a non-negotiable build step, not a manual chore. Minified production stack traces are unreadable garbage without source maps, and the modern link is the **Debug ID** — a UUID injected into both the built file and its map so Sentry matches them deterministically, with no fragile dependence on release names or URLs. The staff move is to make this fail the build if it fails to upload, so you never discover on the night of the incident that this release's traces don't resolve.

**Power move:** associate commits with the release in the same CI step. That's what lights up **suspect-commit** attribution later — an investment of two lines of CI config that pays out as "here's who probably broke it" during every future regression.

**Blind spot:** it can only tie *future* builds to readable traces. A release that shipped without Debug-ID injection is permanently unreadable in Sentry — you can't retrofit it. This is a "set it up before you need it or lose the data forever" tool.

---

## Choosing under pressure

**"The app is throwing errors / users are reporting crashes."** Issues stream first, scoped to production and sorted by users-affected. Confirm it's real and size the blast radius before touching anything else. Then the event page for the story, then Release Health to check if a deploy caused it.

**"It's slow / timing out."** Skip the error stream — this is a duration problem, not a throw. Go straight to the Trace Explorer, find a representative slow trace, and read the waterfall for the widest late-starting span. Errors may be a *downstream symptom* of the slowness, so lead with tracing.

**"We just deployed and something feels off."** Release Health, comparing the new release to the previous one on crash-free rate, plus the Issues stream filtered to `firstSeen:-1h release:<new>`. You're answering one question: did this deploy regress us, yes or no, with a number.

**"Is this incident hitting everyone or just a segment?"** Discover/search on tags. Filter the failing issue by `region`, `plan`, `browser`, `release` — whichever tags you set. A failure that clusters on one dimension tells you both the blast radius and, often, the cause. If you never set the tag, you can't ask the question — which is the whole argument for the next section.

---

## Setup that pays rent

The incident is not the time to add logging. Every one of these is worthless if you configure it *after* the outage starts, because it only shapes events going forward — you can't backfill the crash that already happened. Wire these up in the calm:

- **Consistent `environment` and `release` on every service, from day one.** Without `environment`, staging noise contaminates your production baseline and metric alerts fire on test runs. Without `release`, Release Health is dark and you have no rollback signal and no suspect-commit attribution. These two fields underpin half the platform; set them in a shared init module so no service can forget.
- **Debug IDs + source map upload in CI, as a build-failing step.** The single highest-leverage setup task. It's the difference between a production stack trace that names your function and original line versus a mangled one-liner you can't act on. Retrofitting is impossible, so the cost of skipping it is paid at the worst possible moment.
- **A deliberate tag taxonomy.** Decide *now* which dimensions you'll want to slice by — `plan`, `region`, `feature_flag`, `tenant` — and set them as indexed tags via the scope. Tags are searchable; context objects are not. Every "is it everyone or a segment?" question during an incident is answerable only if the tag already exists.
- **`beforeSend` scrubbing + `sendDefaultPii` set intentionally.** Leave `sendDefaultPii` false unless you have explicit consent and a retention policy, because true opts you into capturing IPs, cookies, and headers. Put your PII scrubber in `beforeSend` so sensitive fields are stripped *before data leaves your network* — the only layer where that's guaranteed. Compliance designed in is structural; bolted on after a leak is a breach report.
- **Alerts built while calm, filtered to production, routed explicitly.** An issue alert for brand-new high-frequency errors and a metric alert with warning-then-critical thresholds on error rate or p95, each `environment:production`-scoped and routed to the actual on-call destination. Built during an incident, they either don't exist yet or page the wrong person; built beforehand, they're the reason you find out before your customers tweet.
- **Spike protection on, rate limits and inbound filters set.** So one bad deploy can't torch a month of quota in an hour, and known junk (browser-extension errors, bots, localhost) never counts against you. These drops are free and pre-quota — the cheapest defense there is, and invisible until the day a runaway loop would have bankrupted your event budget.

---

## See also

- [Debugging at Staff Level](./debug.md) — how to actually corner the bugs these tools surface.
- [Concepts ladder](./concepts.md) — the vocabulary and mental model these tools operate on.
- [SLOs and alerting](../slos-and-alerting/_index.md) — turning Sentry's metric alerts into reliability targets.
- [OpenTelemetry](../opentelemetry/_index.md) — the open standard behind trace propagation.
- [Incident response](../incident-response/_index.md) — the playbook these tools feed into during an outage.
