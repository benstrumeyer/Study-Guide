# SLOs, Error Budgets & Alerting: Tools

> The staff engineer's instrument panel for this domain — every tool here exists to answer one question only: *is the number moving, how fast, and does a human need to care?*

The tools of this discipline are not a pile of dashboards. They are a chain that runs from raw event to woken human, and each link answers a different question. If you can name which link you're standing on, you already know which instrument to reach for. This page is that map, plus the honest limits of each tool — because the fastest way to look foolish in an incident is to trust an instrument past the edge of what it can actually see.

Everything below assumes the vocabulary from [concepts.md](./concepts.md): the SLI is the measurement, the SLO is the target, the error budget is the gap you're allowed to spend, and burn rate is the speed you're spending it. If those words aren't reflexes yet, start there.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| Time-series metrics store (Prometheus, Cloud Monitoring, Datadog) | "What fraction of events were good, right now and over the window?" | Always on. This is where the SLI *lives* — the raw good/valid ratio. |
| Recording rules / precomputed ratios | "What is the SLI and the burn rate, cheaply, without re-querying raw data every time?" | The moment an SLI query gets slow or an alert depends on it. |
| Alerting engine (Alertmanager, monitor policies) | "Has the burn rate crossed a line that warrants paging a human?" | Wiring a symptom-based or burn-rate page. |
| SLO dashboard (budget-remaining + burn) | "How much budget is left, and is it draining?" | Daily glance; first thing you open when a page fires. |
| Diagnostic dashboard (cause layer) | "The users are hurting — *where* in the system?" | Only *after* a symptom alert. Never as a page source. |
| Distributed tracing (OpenTelemetry, Jaeger, Tempo) | "For the slow/failing requests specifically, where did the time or error go?" | Localizing a latency or error-rate symptom to a service or dependency. |
| Real-user monitoring (RUM) | "What did the human in the browser actually feel?" | When load-balancer numbers look fine but users complain. |
| Structured logs + log aggregation | "For this exact failing request, what happened, line by line?" | The last mile of diagnosis, after tracing narrows the suspect. |
| Runbook (per-alert doc) | "This alert fired — what does it mean and what do I do?" | Attached to every page, read at 3 a.m. |
| Synthetic / probe checks | "Is the critical path working even when no real user is on it?" | Low-traffic services, or catching total-outage blind spots. |

---

## Core tools, deeply

### The time-series metrics store — where the SLI actually lives

**What it is.** A database built for numbers-over-time: counters that only go up (total requests, failed requests), and histograms that bucket observations (request durations). Your SLI is *not* a stored field somewhere — it's a query you run against these counters: good events divided by valid events over the window. A latency SLO is a query against a duration histogram asking "what fraction of observations fell under the threshold bucket."

**How a staff engineer actually uses it.** The tutorial teaches you to graph a metric. The staff move is to treat the metric store as the single source of truth for the *ratio*, and to be ruthless about what counts as "valid." You spend your real effort not on the graph but on the label surgery underneath it — excluding health-check paths, excluding client-cancelled requests, splitting by the user journey that actually matters — because a beautiful availability graph that quietly includes load-balancer pings is lying to you in both directions (Rung 3, [L03](./lessons/L03-writing-a-good-sli.md)). You also insist that latency SLIs come off histograms as percentiles, never as a stored average, because the mean is the one number guaranteed to hide the suffering tail.

**One power move.** Precompute the SLI and the burn rate as **recording rules** — a cheap, always-fresh derived series updated on a fixed interval. Now your dashboard and your alert read the *same* precomputed number instead of two hand-written queries that drift apart. The subtle failure this kills: a dashboard says "budget fine" while the alert says "burning fast," because someone edited one query and not the other. Make them read one source.

**Its blind spot.** The metric store knows the *rate* of badness but almost nothing about *why*. It can tell you 4% of requests failed; it cannot tell you which deploy, which shard, which downstream. It also can't see anything you didn't instrument — a whole failure class that emits no metric is simply invisible here, and looks exactly like health.

### The alerting engine — the thing that decides to wake a human

**What it is.** The component that continuously evaluates alert conditions against the metric store and, when one holds, routes a notification — page, ticket, or Slack — to the right destination with the right urgency.

**How a staff engineer actually uses it.** Not as a place to catch every anomaly, but as a place to enforce the four-property test from Rung 7 ([L07](./lessons/L07-symptoms-not-causes.md)): every rule that *pages* must be urgent, actionable, judgment-requiring, and tied to real user impact. Everything else is a ticket route or a dashboard panel, not a page. The staff engineer treats the alert config as a curated, shrinking set — the instinct is to *delete and merge*, not add. They also wire **multi-window, multi-burn-rate** rules here (Rung 8, [L08](./lessons/L08-burn-rate-alerting.md)): a fast-burn rule on a short window for the catastrophic spike, a slow-burn rule on a long window for the quiet leak, with the short window used to confirm before paging so you get speed without crying wolf.

**One power move.** Route by *consequence, not by severity label.* A symptom that's burning budget fast pages a human; the same underlying cause, when the SLI is still fine, routes to a ticket queue for daylight. The engine's routing tree — not the alert's name — is where you encode "does this deserve to ruin someone's sleep."

**Its blind spot.** The alerting engine only knows what its rules ask about. It cannot tell you about the failure mode nobody wrote a rule for, and it will page confidently on a metric that itself broke (a scrape gap can read as zero traffic, which can read as either perfect health or total outage depending on your query). It has no idea whether the human it woke could actually *do* anything.

### The SLO / budget-burn dashboard — the daily instrument

**What it is.** The one screen that shows, per SLO: current SLI, budget remaining as a countable quantity and as a percentage, and the burn-rate trend. Built top-down (Rung 9, [L09](./lessons/L09-oncall-runbooks-dashboards.md)): user-facing health at the top, likely causes one layer down.

**How a staff engineer actually uses it.** As a decision surface, not a wall of art. The question it must answer in three seconds is "are users in trouble, and is the budget draining?" A staff engineer prunes it hard — if a panel doesn't change a decision, it's noise that hides the panel that does. They also use budget-remaining as the *permission signal* from Rung 5/6: full budget means ship the risky migration; near-empty means the policy's freeze tier is close ([L06](./lessons/L06-error-budget-policy.md)).

**One power move.** Put the **error-budget policy tier** right on the dashboard — a literal "HEALTHY / LOW / FROZEN" state derived from budget-remaining. Now the policy isn't a document nobody reads; it's a live status everyone sees, and the freeze conversation is settled by the screen instead of by whoever's loudest in the incident.

**Its blind spot.** A dashboard shows you what you already thought to plot. Its very cleanliness can breed false calm: the metrics look green because the broken thing isn't on the board. Treat a too-quiet dashboard during a user complaint as a signal that your instrumentation has a hole, not that the users are wrong.

### Distributed tracing — the localizer

**What it is.** Per-request breadcrumbs stitched across services, so one slow or failing request shows you exactly where its time and its error went — which hop, which dependency, which retry storm.

**How a staff engineer actually uses it.** Strictly as a *diagnosis* tool downstream of a symptom, never as an alert source. The metric store tells you "p99 latency blew past the SLO"; tracing tells you "because the auth service's call to the token cache went from 5 ms to 900 ms." The staff instinct is to sample deliberately — keep enough of the slow and failing traces (tail-based sampling) that the interesting ones survive, rather than uniformly sampling and losing exactly the rare pathology you needed.

**One power move.** Correlate the trace with the burn: when a fast-burn alert fires, pivot straight from the burning SLI into the traces *for the failing events in that window*. The alert gives you the "when and how bad"; the trace gives you the "where," and the two together collapse most of the diagnostic search in one jump.

**Its blind spot.** Tracing shows the path of requests that *made it into the system*. It's weak on things that never became a request — DNS failures, TLS handshake deaths, connections dropped at the edge — and on failures below your instrumentation. If sampling threw away the trace you needed, it's simply not there.

### The runbook — the tool that makes a page survivable

**What it is.** A short document attached to a specific alert: what this alert means, how to confirm real user impact, the first few diagnostic steps, the known mitigations, and the exact escalation trigger (Rung 9, [L09](./lessons/L09-oncall-runbooks-dashboards.md)).

**How a staff engineer actually uses it.** They treat "alert without a runbook" as a half-finished alert and refuse to ship it. The runbook is written for the responder's *worst* moment — jolted awake, low context — so it opens with confirm-impact (is this real?) before any deep diagnosis, and it lists mitigations that stabilize *before* they explain root cause. The best runbooks are edited in the calm *after* each incident, folding in what the postmortem learned, so the document gets smarter every time it's used.

**One power move.** Link the runbook *from the alert payload itself*, so the responder lands on it with one tap instead of hunting a wiki at 3 a.m. The friction you remove there is measured in minutes of budget burned.

**Its blind spot.** A runbook is only as current as its last edit. A stale runbook is worse than none — it sends a half-awake responder confidently down a path that no longer exists. It also can't cover the novel failure; runbooks handle the known, and the genuinely new incident is exactly the one where judgment (not the doc) has to carry.

---

## Choosing under pressure

**"A page just fired — where do I look first?"**
Open the **SLO/budget dashboard**, not the logs. Confirm real user impact and read the burn rate: this tells you whether you're in a fast-burn emergency or a slow leak, which sets your entire tempo. Only once impact is confirmed do you drop to the cause layer. Reaching for logs first is how you spend fifteen minutes diagnosing something that wasn't hurting anyone.

**"Users are complaining but every graph is green."**
Trust the users; suspect your instruments. Reach for **real-user monitoring** and **synthetic probes** — the discrepancy almost always means your vantage point is wrong (you're measuring at the load balancer and missing the network, the CDN, or the client). The green graph isn't proof of health; it's proof of where you happen to be looking.

**"The SLI blew its threshold — now localize it."**
Go metric store → **tracing** → **logs**, in that order, halving the search each step. The metric store says *how bad and since when*; tracing says *which hop*; logs say *which exact request and why*. Skipping straight to logs means grepping a haystack you haven't yet narrowed.

**"Is this even page-worthy, or am I about to add noise?"**
Run it through the four-property test in the **alerting engine's** design, not your gut: urgent, actionable, human-judgment, real user impact. If it fails any one, it's a ticket or a dashboard panel — routing it to the pager just trains the next responder to swipe away the page that *will* matter (Rung 7, [L07](./lessons/L07-symptoms-not-causes.md)).

---

## Setup that pays rent

The staff move is that **the incident is not the time to add logging.** Every instrument below has to exist *before* the number moves, or it's useless exactly when you need it. Configure these in the calm:

- **Instrument the SLI at the right vantage point first.** Decide deliberately where you measure — load balancer, service, or real browser — knowing what each hides, and get the good/valid label surgery right *before* you ever set a target. An SLI you bolt on mid-incident measures the incident, not the baseline.
- **Precompute the SLI and burn rate as recording rules.** So the dashboard and the alert read one number, and so the query is fast enough to alert on. Doing this live during a spike, on a slow raw query, is how alerts arrive late.
- **Ship every alert with a linked runbook and a routing decision.** No page without a runbook; no rule without an explicit page-vs-ticket route. The rule you add "temporarily, we'll document it later" becomes the 3 a.m. mystery.
- **Wire the budget-policy tier onto the dashboard.** So "are we frozen?" is a glance, not a debate held during the outage it should have prevented ([L06](./lessons/L06-error-budget-policy.md)).
- **Turn on tracing with tail-based sampling ahead of time.** You cannot retroactively trace an incident that already happened. Keep the slow and failing traces by policy, so the pathological request is still there when you go looking.
- **Add synthetic probes to low-traffic critical paths.** With little organic traffic, your SLI is statistically blind between real requests; a probe gives you a heartbeat so a total outage doesn't hide inside "no data."
- **Confirm alert delivery actually works.** Test that a fired page reaches a phone. The cruelest failure mode in this whole domain is a perfect alert that no one ever received.

---

## See also

- [debug.md](./debug.md) — the debugging playbook that uses these instruments in anger.
- [concepts.md](./concepts.md) — the ten-rung ladder these tools serve.
- [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) — the broader discipline this domain lives inside.
- [../incident-response/_index.md](../incident-response/_index.md) — what happens after the page, in depth.
- [../opentelemetry/_index.md](../opentelemetry/_index.md) — the instrumentation layer feeding your SLIs and traces.
