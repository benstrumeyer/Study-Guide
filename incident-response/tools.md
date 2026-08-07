# Incident Response: Tools

> The staff engineer's instrument panel — the handful of tools that turn a page and a spike of adrenaline into a sized, coordinated, evidence-backed response.

Incident response has no compiler and no test suite. Your "tools" are the instruments that answer questions under pressure: *is this real, how bad, what changed, can I undo it, and who needs to know.* Amateurs collect tools; staff engineers know which question each one answers and reach for the right one first. The instruments below are categories, not brand names — your shop will have a specific product in each slot, but the job each does is the same everywhere.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Alerting / paging system** | "Does a human need to drop everything *right now*?" | Detection; and again to see what *else* is firing |
| **Metrics dashboards (time-series)** | "What is the shape and scale of the harm, and is it spreading?" | First thing after you acknowledge — sizing the fire |
| **Deploy / release history** | "What changed just before this started?" | The instant you suspect a recent change (almost always) |
| **Feature-flag control plane** | "Can I turn the broken thing off without shipping code?" | When you need mitigation faster than a deploy |
| **Distributed tracing** | "Where in the request path is the time or the errors going?" | When *something* is slow/failing but you can't tell which hop |
| **Log aggregation / search** | "What exactly happened to *this* request, at *this* moment?" | When aggregates look green but a specific user is hurting |
| **Status page** | "What do customers see and believe right now?" | The moment external users are affected |
| **War-room channel** | "Where is the single source of truth for this incident?" | On declaration — before anyone starts investigating |
| **Incident tracker / timeline tool** | "What is the factual spine we'll postmortem from?" | From declaration onward — capture as you go, not after |
| **Runbook / playbook library** | "Has someone already solved this exact fire?" | Right after you've sized it and before you improvise |

The order you consult these is not arbitrary — it mirrors the triage loop from [L02](./lessons/L02-triage-loop-acknowledge-assess-act.md): acknowledge (paging), assess (dashboards, deploy history), act (flags, rollback, runbooks), all while the war room and timeline tools capture what's happening.

---

## Core tools, deeply

### Alerting and paging

**What it is.** The system that watches signals and decides a human must be summoned — routing the page to whoever is on call, escalating if they don't answer.

**How a staff engineer actually uses it.** Not just as the thing that woke you — as a *diagnostic surface in its own right.* The tutorial view is "an alert fired, go look at it." The staff view is: the *set* of alerts currently firing, and the *order they fired in*, is a map of the blast radius. One alert on the payments API is a leaf; that same alert followed ninety seconds later by database-connection-pool alerts and then latency alerts on three downstream services is a *dependency cascade*, and the first one to fire is usually nearest the cause. Before touching a dashboard, a staff responder scans everything that's screaming and reads the shape.

**One power move.** Silence the *downstream* alerts you've already explained, deliberately and out loud in the war room ("I'm acking the latency alerts on checkout — they're symptoms of the DB pool exhaustion, not new information"). This stops the channel from drowning in noise so a genuinely *new* alert — a second, unrelated failure — is visible when it appears instead of lost in the storm.

**Blind spot.** Alerting can only tell you about failures someone predicted and instrumented. The incident that hurts most is frequently the one *no alert fired for* — the slow data-corruption, the silently-dropped messages, the thing users noticed before your monitors did. A quiet alerting system is not proof of health; it can equally mean you're blind to the current failure. Never let "but nothing's paging" end an investigation when users are telling you they're hurting.

### Metrics dashboards

**What it is.** Time-series graphs of the golden signals — request rate, error rate, latency, saturation — plus whatever domain metrics matter (checkout success, messages delivered, dollars flowing).

**How a staff engineer actually uses it.** For *sizing and trend*, not for root cause. The dashboard's job during the live phase is to answer the four assess questions: is it real, how bad, how wide, getting-worse-or-better. A staff engineer reads the *derivative* as much as the value — a 5% error rate that's climbing a point a minute is a different incident than a 5% error rate that's flat, and it changes your severity ([L03](./lessons/L03-severity-sizing-the-fire.md)). They also read *what didn't move*: if errors spiked but traffic is flat, it's not a load problem; if latency rose but CPU didn't, it's not compute saturation. The negative space narrows the search before you've opened a single log.

**One power move.** Overlay deploy and config-change annotations directly on the metric graphs, so the moment a line bends you can see whether a release landed at that exact timestamp. When the error curve elbows upward precisely at a deploy marker, you have your mitigation ("roll that back") before you have your diagnosis — which is exactly the order [L04](./lessons/L04-mitigate-first-diagnose-later.md) demands.

**Blind spot.** Aggregates hide minorities. A dashboard averaged across all users, all regions, all tenants will look *fine* while one enterprise customer, one region, or one shard is completely down — their pain is a rounding error in the mean. Dashboards answer "how big" well and "for whom, exactly" terribly. When a customer swears it's broken and the graph is green, believe the customer and drop to per-request tools.

### Deploy and release history

**What it is.** The record of what shipped and when — code deploys, config pushes, feature-flag flips, infra changes, dependency bumps — ideally on one timeline.

**How a staff engineer actually uses it.** This is the single highest-leverage instrument in the whole panel, because the "what changed?" default from [L04](./lessons/L04-mitigate-first-diagnose-later.md) resolves the majority of incidents. The staff move is to open this *early* — often before the dashboards finish loading — and correlate the *start* of the harm (not when you noticed, the actual begin time from the timeline) against the change log. The trap is anchoring on *your team's* deploys; the change that broke you may be a config push from platform, a flag flipped by product, or a dependency that upgraded itself. Widen the aperture to *all* changes across the blast radius, not just the code you own.

**One power move.** Keep a mental (or literal) ranking: for the symptom in front of you, what are the two or three most recent changes that could plausibly cause it, ordered by likelihood — then mitigate the top one *first* without waiting to confirm it's guilty. Undoing a change is cheap and reversible; being right about which change is expensive and slow.

**Blind spot.** It cannot see changes that don't flow through your release tooling — a manual hotfix someone SSH'd in to apply, a cloud provider's own change to their managed service, a certificate that expired on its own schedule, a slow data drift that finally crossed a threshold. "Nothing deployed" narrows the field; it does not exonerate change entirely.

### Feature flags

**What it is.** Runtime switches that turn behavior on or off without a deploy.

**How a staff engineer actually uses it.** As the fastest mitigation lever in the box — often seconds versus the minutes a rollback takes. The staff insight is that a flag flip is *itself* a change, and it belongs in the timeline and the war room the instant you pull it. Flags also let you mitigate *surgically*: disable the one broken feature for the one affected cohort rather than rolling the whole service back to an old version and losing everyone else's fixes.

**One power move.** When a new feature is the suspect, kill it with its flag *before* rolling back the deploy — it's faster, more targeted, and it isolates the variable. If the harm stops when the flag flips, you've both mitigated *and* confirmed the culprit in one move.

**Blind spot.** Flags only protect paths someone wrapped in a flag ahead of time. Mid-incident is far too late to add one. A flag also can't undo damage that's already been *written* — turning off the feature that corrupted data stops the bleeding but doesn't heal the wound.

### Distributed tracing

**What it is.** End-to-end views of a single request as it fans out across services, with timing on each hop.

**How a staff engineer actually uses it.** To localize *where* in a request path the latency or errors originate when the failure crosses service boundaries. Dashboards tell you checkout is slow; a trace tells you checkout is slow *because* the fraud-check call is spending eight seconds waiting on a database that's spending it on lock contention. Staff engineers use tracing to turn a whole-system symptom into a single-hop suspect — cutting the search space dramatically (see [debug.md](./debug.md) on bisection).

**One power move.** Pull traces for the *slow tail* specifically (the p99), not the median — the median request is usually healthy even during an incident, and it's the tail that's dragging users into timeouts. The pathology lives in the exemplars you'd never see by averaging.

**Blind spot.** Tracing is only as complete as your instrumentation and sampling. An un-instrumented service is a black hole in the trace; aggressive sampling means the one request you most want to inspect was probably never captured. Tracing shows you *where* time goes, rarely *why* — you'll still drop to logs or code to explain the hop it fingered.

### Log aggregation and search

**What it is.** Centralized, searchable logs across all services.

**How a staff engineer actually uses it.** As the *high-resolution* instrument for when aggregates fail you — the per-request, per-user, per-moment truth. When a specific customer is down but the dashboard is green, you search *their* requests. When a trace fingers a hop, you read *that hop's* logs at *that timestamp*. The staff discipline is to arrive at logs with a *specific question and a tight time window* already in hand — logs are a firehose, and searching them without a hypothesis is how you lose twenty minutes you didn't have.

**One power move.** Pivot on a correlation ID — grab the request ID from one failing request and follow that single thread across every service it touched, reconstructing one user's exact journey through the failure instead of guessing from aggregates.

**Blind spot.** Logs show what the code *chose* to record — the bug that matters may be in the branch nobody logged, or the exception that got swallowed silently. Absence of an error in the logs is not absence of an error. Logs also lie about causation freely: the scariest-looking stack trace is often a *downstream symptom*, and the real cause logged something mild (or nothing) moments earlier.

### The war room, status page, and timeline tools

**What they are.** The coordination layer: one channel that is the single source of truth ([L06](./lessons/L06-comms-and-the-war-room.md)), the customer-facing status page, and the running timeline that becomes the postmortem's spine ([L07](./lessons/L07-reconstructing-the-timeline.md)).

**How a staff engineer actually uses them.** As instruments of *coordination*, not afterthoughts. The war room is where private panic becomes shared state; the staff move is to narrate actions *as you take them* ("rolling back deploy X now") so the timeline writes itself and no two people make conflicting changes. The status page is a promise-keeping machine — its value is the *next-update-by* time, which converts an anxious audience into a patient one.

**One power move.** Timestamp decisions in the channel *as they happen*, not from memory afterward. Human recollection of a stressful hour is unreliable and self-flattering; a message posted at 14:07 is evidence. The scribe's live log is worth more than an hour of reconstruction later.

**Blind spot.** These tools capture what people *said and did*, not what they *knew and feared but didn't voice*. The war room is also only as truthful as its psychological safety — if people fear blame, the channel fills with cover and the timeline lies. The instrument is only as good as the culture around it ([L08](./lessons/L08-the-blameless-postmortem.md)).

---

## Choosing under pressure

Four situations you'll actually face, and which instrument to grab first:

**"Error rate just spiked."** Dashboard first (size it and confirm it's real and spreading), then deploy history *immediately* — correlate the spike's start against the change log. In the large majority of these, the answer is "a change landed at that timestamp," and your next move is to undo it, not to understand it.

**"A customer swears it's broken but the dashboards are green."** Skip the dashboards — they're averaging away the victim. Go straight to per-request tools: search logs or traces for *that customer's* requests, that region, that tenant. Believe the human over the aggregate; a green graph across a million healthy users cannot see the one who's down.

**"Everything is slow."** Saturation and dependency graphs first — is a shared resource (database, connection pool, a downstream dependency, CPU, memory) pegged? Whole-system slowness usually traces to one contended chokepoint upstream of everything. Then tracing on the slow tail to confirm *which* hop is eating the time.

**"An alert fired but I can't tell if it's real."** This is the *assess* step, not the *act* step — do not start fixing. Dashboard to see if user-facing signals actually moved, then recent-change history to see if anything could have caused it. A flapping alert with flat golden signals and no recent change is probably noise — but note it for tuning, because an alert you can't trust is worse than no alert.

---

## Setup that pays rent

The staff truth: **the incident is not the time to add logging.** Every instrument above is worth ten times more if it exists *before* the page fires. What a staff engineer instruments ahead of the fire:

- **Alerts that ride on symptoms, not causes.** Page on "checkout success dropped" (what users feel), not on "CPU high" (a cause that may or may not matter). Alerts tied to user impact and to your SLOs summon the right response at the right time; see [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md).
- **Deploy and config annotations on every dashboard.** So that when a line bends, the change that bent it is visible at the same X-coordinate. This one piece of setup resolves more incidents faster than any other.
- **A one-click, well-rehearsed rollback.** A rollback that takes twenty minutes and a nervous approval is a rollback you won't reach for when it matters. The mitigation lever from [L04](./lessons/L04-mitigate-first-diagnose-later.md) is only cheap if you *built* it to be cheap, and only trustworthy if you've *practiced* it outside an incident.
- **Feature flags around anything risky**, added at build time — because you cannot wrap a code path in a flag while it's on fire.
- **Correlation IDs threaded through every service**, so tracing and log-pivoting actually work end to end instead of dead-ending at the first un-instrumented hop.
- **A pre-built incident channel + timeline template + status-page draft**, so declaration is one action instead of ten. Fumbling to *set up* the war room is time the fire uses to grow.
- **Runbooks linked directly from the alerts that should trigger them**, so the on-call engineer meets "here's what this alert usually means and the first three things to check" instead of a blank dashboard at 3 a.m.
- **An on-call rotation and escalation path defined in advance**, so "who do I wake up" is answered before you need to wake them.

Each of these is a small investment made in calm that pays out in the one moment you can't afford to make it. That foresight — instrumenting the future incident before it arrives — is the difference between a panel you read and a panel you wish you had.

---

## See also

- [debug.md](./debug.md) — the staff-level debugging playbook these instruments feed
- [concepts.md](./concepts.md) — the ten-rung ladder these tools serve
- [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md) — how to make alerts trustworthy before the fire
- [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) — the reliability program these instruments sit inside
- [../opentelemetry/_index.md](../opentelemetry/_index.md) — instrumenting metrics, traces, and logs so the panel has signal to show
