# L10 — The Architect: Capacity Forecasting and the Org-Wide Performance Program

## Intuition

Every lesson before this one assumed a single engineer, a single service, a single test run. That's the right scope for learning the craft, and it's the wrong scope for running a company. At the whole-org level, a new failure mode shows up that no amount of per-service rigor fixes: Team A CI-gates every release with k6 and never has a regression (L09). Team B soak-tests quarterly and catches every leak (L06). Team C runs beautiful stress tests and knows exactly where their knee is (L05). And the company still gets paged at 2am during a product-hunt spike, because nobody was asking the one question that spans all three teams: *given how fast we're actually growing, do we have enough infrastructure provisioned six weeks from now, and who is supposed to have noticed that we don't?*

That question isn't a load test. It's a forecast. Load testing tells you where the ceiling is *today*, on *today's* code, against *today's* infrastructure. It says nothing about November, when marketing runs a campaign, sign-ups compound at 12% a month, and the database read replica you'd need to handle it has a six-week provisioning lead time. Individually excellent load-testing habits, scattered across a dozen teams with a dozen different tools, a dozen different cadences, and nobody accountable for the sum, still add up to an org that gets surprised by its own growth curve. This lesson is about the layer above the test: the standing program — one tool, one cadence, one ownership model, one forecast-to-provisioning pipeline — that turns "we load test things around here" into "we know, in writing, how much runway we have and who acts before it runs out."

This is also the lesson where load testing stops being a QA activity and becomes a budget line item, an org chart entry, and a recurring meeting on a VP's calendar. That's not bureaucratic bloat for its own sake — it's what it actually costs to keep a growing system's headroom ahead of its growth, on purpose, instead of by luck.

## What's actually happening

### Capacity forecasting is a different discipline than load testing, even though it consumes load-test output

A load test answers "does the system hold up right now, at this specific load." A **capacity forecast** answers "when will 'right now's' answer stop being true, and how much time do we have before that happens." The forecast takes the knee you found in L05 — the request rate at which some resource saturates — and turns it into a projected calendar date by combining it with a growth rate:

```
current_peak_traffic     = 1,800 req/s   (measured, from production monitoring)
measured_knee            = 4,000 req/s   (from most recent L05 stress test)
current_headroom         = knee / current_peak = 2.22x
target_headroom_floor    = 1.5x          (org policy: never drop below 1.5x peak-to-knee)
monthly_growth_rate      = 8%            (trailing-90-day traffic trend, compounding)
```

Solve for the month `n` where `current_peak_traffic × (1.08)^n × target_headroom_floor > measured_knee`:

```
1,800 × 1.08^n × 1.5 > 4,000
1.08^n > 1.48
n > 5.1 months
```

That's the whole mechanism. Five months from the forecast date, this service crosses below the org's safety floor — not "breaks," crosses below the floor the org decided it never wants to operate past. That five-month number is the actual deliverable of a capacity forecast: a date, derived from a measured ceiling and an observed growth curve, that someone can put a provisioning task against. Everything about the org-wide program exists to make that calculation happen routinely, for every service that matters, instead of once, by accident, for whichever service happened to have an engineer who cared.

Three growth shapes matter and they don't forecast the same way:

| Growth shape | What drives it | How to forecast it | Example |
|---|---|---|---|
| **Organic/compounding** | User base or usage growing steadily | Trailing N-day trend, extrapolated exponentially (as above) | Month-over-month signup growth |
| **Step-change** | A specific, dated event — launch, marketing campaign, integration going live | Not extrapolated from history at all — sized from the event owner's own projected volume, treated as a discrete addition to baseline | A new enterprise customer's contracted peak; a Super Bowl ad airing at a known timestamp |
| **Seasonal/cyclical** | Recurring calendar pattern | Overlay of last year's same-period multiplier on top of the current organic trend, not a flat trend line | Black Friday, tax-season, back-to-school |

A forecasting process that only knows how to extrapolate a trend line (organic growth) will be quietly wrong every time a step-change or seasonal event lands, because those aren't visible in the trailing-90-day curve at all — they don't exist yet in the data. The org-wide program has to source step-changes from sales/product roadmaps and seasonal multipliers from last year's incident/traffic history, not just from a dashboard.

### Not every service gets the same treatment — tiering decides scope

A forty-service org cannot run a full forecast-and-review cycle on every service every quarter — the platform team doesn't have the headcount, and most services don't need it. **Service tiering** decides where the program's limited attention goes:

| Tier | Definition | Program coverage |
|---|---|---|
| **Tier 1** | Directly on the critical revenue path (checkout, auth, core API), or a shared dependency many other services call (the primary database, the message bus) | Full per-release gate + full quarterly forecast, mandatory |
| **Tier 2** | User-facing but not revenue-blocking if degraded (search, recommendations, notifications) | Per-release gate mandatory; quarterly forecast on a lighter, self-reported template |
| **Tier 3** | Internal tooling, batch/offline jobs, anything with a generous SLA or no SLA | Per-release gate optional, at team discretion; no quarterly forecast unless requested |

Tiering isn't a one-time label — it should be revisited whenever a Tier 2 or Tier 3 service takes on a new dependency that makes it load-bearing for something in Tier 1 (a batch job that a checkout flow now blocks on synchronously is no longer Tier 3, whatever its origin story). Getting tiering wrong in either direction breaks the program: too aggressive, and the platform team drowns in forecasts for services nobody's on-call rotation loses sleep over; too conservative, and a quietly-critical Tier 3 dependency saturates with zero forecast coverage and takes Tier 1 down with it.

### The org-wide program is a standardization problem, not a testing problem

At one service, "which load-testing tool" is a team preference (L03). At the org level, tool sprawl has a real cost that has nothing to do with any individual tool's quality: every additional tool in production is another CI runner image to maintain, another dashboard format nobody else can read, another onboarding curve for engineers who move between teams, and — critically — results that can't be compared across services. If Team A reports "p95 340ms" from a closed-model Locust run and Team B reports "p95 340ms" from an open-model k6 arrival-rate run, those two numbers are not the same kind of measurement (L03), and a capacity review that puts them on the same slide is lying by omission.

**Standardizing the tool is what makes org-wide capacity forecasting possible at all**, not a nice-to-have. It buys:

- **One CI template** that every service's pipeline imports, instead of forty bespoke pipeline configs (L09's CI gate becomes a shared, versioned artifact, not tribal knowledge).
- **One dashboard schema**, so a quarterly capacity review can put twelve services' headroom numbers on one chart and trust the axis means the same thing for all of them.
- **One skill to hire and train for**, instead of asking every new senior engineer to already know three load-testing DSLs.
- **Comparable historical trend data** (L09's regression tracking) that rolls up across the whole org instead of living in twelve disconnected dashboards.

Standardization is a federation model, not a monopoly: a central platform/performance-engineering function owns the tool choice, the CI template, and the shared script library; individual service teams own their own scripts, their own thresholds, and the actual decision to run a test. The center doesn't run every team's load test — it makes it cheap and consistent for every team to run their own.

| Decision | Who owns it | Why centralize / decentralize this way |
|---|---|---|
| Which tool is the org standard | Central platform/perf team | Comparability and shared tooling investment only work with one answer |
| CI gate template, shared script scaffolding | Central platform team, versioned like a library | Every team gets L09's discipline without reinventing it |
| Per-endpoint thresholds and traffic mix | Each service team | Only the team that owns the service knows its actual SLOs and traffic shape (L01, L02, L04) |
| Staging/load-gen environment provisioning | Central platform team (shared capacity) | Prod-parity infra is expensive; pooling it is cheaper than forty private copies |
| Capacity forecast model and growth inputs | Central platform team + each service's on-call lead jointly | Growth math is shared methodology; the traffic and event data behind it is service-specific |
| Go/no-go on a specific release's perf gate | Each service team | They ship the code; they own the pass/fail call, same as any other test |

Choosing *which* tool becomes the standard is itself a decision worth doing with a written rubric rather than a hallway debate, precisely because the choice will outlive the person who made it. A simple weighted scoring pass across the org's actual constraints — not a generic "which tool is best" — keeps the decision defensible later:

| Criterion | Weight | k6 | Gatling | Locust |
|---|---|---|---|---|
| Protocol coverage matches our services (HTTP/gRPC/WebSocket, no MQTT/JMS need) | 3 | 3 | 3 | 2 |
| Existing team-language overlap (org is majority TS/Go, minority JVM, minority Python) | 3 | 3 | 1 | 1 |
| CI-native, single-binary, no runtime install in pipeline images | 2 | 3 | 1 | 2 |
| Native open-model/arrival-rate support (avoids L03's closed-model trap by default) | 3 | 3 | 3 | 1 |
| Existing observability integration (Grafana/Prometheus already org-standard) | 1 | 3 | 2 | 2 |
| **Weighted total** | | **36** | **24** | **19** |

The weights and scores are the org's own inputs, not a universal ranking of the tools — a JVM-heavy org with deep Gatling Enterprise investment would score this table completely differently, and that's fine. What matters is that the standardization decision is legible and revisitable against the criteria, not remembered as "we picked k6 because that's what the platform lead already knew."

### The cost of load testing at scale is a real number, and it needs a real owner

At one engineer's laptop, a load test costs nothing anyone tracks — a few minutes of a k6 run against staging. At the scale of a program covering forty services, cost becomes visible and non-trivial, and it splits into four buckets:

1. **Staging/parity infrastructure.** A load test is only trustworthy if the environment under test resembles production (L08's staging-parity discussion) — same instance sizes, same connection pool limits, same cache warm state. Running that at meaningful scale, even part-time, is real cloud spend. A shared, bookable load-testing environment provisioned at, say, 60% of prod scale and scheduled via a calendar is dramatically cheaper than forty teams each maintaining their own private prod-parity staging tier, but it's still a budget line, not a rounding error.
2. **Load-generation compute and egress.** Generating tens of thousands of requests/second from distributed generator nodes costs compute and, in multi-region setups, cross-region network egress — this scales with test frequency and target scale, and it's easy to under-budget because nobody notices the cloud bill line item until finance asks about it in Q3.
3. **Engineering time.** Scripts don't write or maintain themselves (L03's pitfalls list this per-script; multiply by every service). Someone updates the checkout script when the checkout API's contract changes; someone triages the quarterly capacity review's forecast inputs; someone owns the CI template. This is headcount, even if it's fractional headcount spread across a platform team.
4. **Blast-radius risk premium.** Stress and spike tests run at real scale — especially production game days (L08) — carry a non-zero risk of causing exactly the incident they're trying to prevent, if guardrails fail. That risk has a cost too, even if it never materializes: it's the reason blast-radius controls, kill switches, and off-peak scheduling aren't optional overhead, they're the insurance premium that makes the rest of the program defensible to run.

The reason this matters for an architect-level lesson: **the program's own cost is exactly the kind of budget line that gets cut in the first cost-cutting pass**, because unlike an outage, it has no dramatic failure to point to — it just quietly stops happening, and nobody notices until the next incident. The program survives budget review only if someone has already made the ROI case in writing, comparing this cost against the cost of the outages it prevents (SLA credits, incident response hours, the cost of the capacity crunch itself forcing an emergency, unplanned, much-more-expensive infra purchase). That comparison is part of the artifact below, not an afterthought.

A rough, illustrative comparison of the two organizational shapes for bucket #1 (staging/parity infrastructure) makes the centralization argument concrete:

| Model | Shape | Approx. monthly cost driver |
|---|---|---|
| Decentralized | Each of 12 Tier-1 teams provisions and pays for its own prod-parity staging tier, sized for its own peak test | 12 × (one tier's full prod-parity cost), mostly idle outside test windows |
| Centralized, shared, scheduled | One shared load-testing environment at ~60% prod scale, booked via a calendar, teams queue their runs | ~1 tier's cost plus a scheduling/booking layer, utilized far more of the time it's paid for |

The centralized number is smaller in absolute dollars *and* it's the one line item finance can actually see and evaluate as a single decision, instead of twelve invisible slivers hidden inside twelve different teams' cloud bills — which is itself a reason centralization survives budget review better than the same total spend spread thin.

## The workflow

1. **Name a single owner for the program** — a platform/performance-engineering team or a designated DRI (directly responsible individual) if the org isn't large enough for a dedicated team yet. Without a name attached, "the org-wide performance program" is a slide, not a process.
2. **Select and publish the standard tool**, using the decision criteria from the anatomy table in L03 (protocol coverage, team-skill overlap) plus org-level criteria: existing observability integration, licensing/support cost at scale, and whether it supports the shared CI template model. Publish the decision and the reasoning — not just the tool name — so the next team that wants an exception has something concrete to argue against.
3. **Build and version the shared CI template and script scaffolding** referenced in L09, so every service's per-release gate is an import, not a from-scratch build.
4. **Set the cadence**, and make it two-tiered: a **per-release gate** (automated, from L09, runs on every deploy) and a **quarterly capacity review** (human, cross-team, forecasting-focused). These answer different questions — "did this release regress" vs. "are we going to run out of headroom" — and collapsing them into one cadence means neither gets done properly.
5. **Define the org's headroom policy** as an explicit number (the `target_headroom_floor` in the worked example) — e.g., "no critical service operates with less than 1.5x measured-knee-to-peak headroom." Without a stated floor, "the forecast shows we're getting closer to the edge" has no trigger point and never turns into an action.
6. **Gather forecast inputs per service**, every quarter: trailing traffic trend (organic), any dated step-changes from the product/sales roadmap for the coming two quarters, and last year's seasonal multiplier if applicable. This is a coordination task across product, sales, and each service owner — not something the perf team can pull from a dashboard alone.
7. **Run the forecast math** (per the worked example) against each service's most recent measured knee, and produce a runway date per service.
8. **Cross-reference runway dates against infra provisioning lead times** — autoscaling groups (minutes), reserved compute/DB read replicas (days to weeks), new hardware or a new region (months) — and file the provisioning request early enough that lead time doesn't eat the runway.
9. **Report the quarterly review to leadership** as a single roll-up: which services are inside the floor, which are approaching it, which have an open provisioning request already in flight, and what happens if none of that money is approved.
10. **Track forecast accuracy over time** the same way L09 tracks regression trends — compare last quarter's predicted runway date against what actually happened, and use the miss to recalibrate the growth model, not just to shrug.

## Produce the artifact

The artifact is a one-page **org performance-testing program document** — the thing you hand a new VP of Engineering, or point a new senior hire at, so the whole program fits on one screen.

---

### Org Performance Testing Program — One-Pager

**Standard tool: k6**
*Why:* broadest protocol coverage across the org's HTTP/gRPC/WebSocket surface, lowest per-VU resource cost (cheapest to run at the scale of a shared CI fleet), single-binary distribution that drops cleanly into every team's existing CI runner without a JVM or Python environment dependency, and native `constant-arrival-rate` support so every team can express open-model tests correctly by default (L03) instead of accidentally shipping closed-model results that hide degradation. Exception process: a service with a hard protocol requirement k6 doesn't cover (e.g., heavy MQTT) may petition the platform team for a Gatling/Locust exception; the exception still reports results through the shared dashboard schema.

**Cadence**

| Cadence | Trigger | Scope | Owner of the run |
|---|---|---|---|
| Per-release gate | Every deploy to staging/prod | Single service, CI-automated, thresholds from L09 | Service team (automated) |
| Quarterly capacity review | Calendar (first week of each quarter) | All Tier-1/Tier-2 services, forecast-driven | Platform/perf team, with each service's on-call lead |
| Ad hoc pre-event stress test | A known step-change (launch, campaign, integration) is on the roadmap | Affected service(s) only | Service team + platform team jointly |

**Ownership model (RACI)**

| Activity | Platform/Perf team | Service team | SRE/Infra | Eng leadership |
|---|---|---|---|---|
| Tool selection & CI template | R/A | Consulted | Consulted | Informed |
| Per-release perf gate | Accountable for template | R/A for their service | Informed | — |
| Quarterly forecast math | R/A | Provides growth/roadmap inputs | Consulted (capacity data) | Informed |
| Provisioning request | R (files it) | Consulted | A (approves capacity change) | A (approves budget) |
| Shared staging/load-gen environment budget | A (owns line item) | Consulted (usage) | Consulted | A (approves budget) |

**Forecast-to-provisioning process**

```
1. Quarterly review pulls: trailing traffic trend + roadmap step-changes + last measured knee (per service)
2. Forecast math produces: a runway date per service (months until headroom < floor)
3. Runway date compared against infra lead time for the resource that will saturate first
      - Autoscaling-covered resource → no action, monitor
      - Reserved capacity / DB read replica (2-6 wk lead time) → provisioning ticket filed now if runway < 3 months
      - New hardware/region (2-4 mo lead time) → provisioning ticket filed now if runway < 6 months
4. Provisioning ticket enters the normal infra budget approval path, tagged with the forecast date and the L05 knee data as justification
5. Release calendar cross-check: any dated step-change (launch/campaign) inside the runway window gets its own
   ad hoc pre-event stress test scheduled 2-4 weeks before the event, not assumed covered by the quarterly number
6. Next quarter: compare actual traffic against last quarter's forecast; log the delta; adjust growth-rate input
```

**Cost line, stated once, for budget conversations:** shared staging/load-gen environment + platform team time is a fixed quarterly cost; an unplanned capacity incident (SLA credits + emergency infra spend + incident-response hours) has historically cost more than one full year of this program's budget the one time it happened. That comparison, updated with real numbers after every incident, is the standing justification for keeping this line item funded.

---

Fill in the tool, the specific cadence dates, and the real cost/incident numbers for your org — the structure above is the reusable part; the numbers are yours to plug in and defend in front of whoever owns the budget.

## Pitfalls

- **Mandating one tool with zero exception path.** A team with a genuine protocol mismatch (heavy WebSocket, MQTT, a proprietary binary protocol) forced into the standard tool either can't test the real thing or burns weeks contorting a script — carve out a real, lightweight exception process instead of pretending one tool fits every service.
- **Running the quarterly capacity review as a paperwork ritual, disconnected from a re-run knee measurement.** A forecast built on a six-quarter-old L05 stress test is extrapolating from a ceiling that code changes have already moved — the forecast is only as fresh as the measured knee feeding it.
- **Only extrapolating organic growth and missing step-changes.** A trend line that doesn't know about the enterprise contract sales just signed, or the campaign marketing is launching next month, will confidently predict six months of runway that actually evaporates in three weeks.
- **No stated headroom floor.** "We're keeping an eye on it" is not a trigger; without an explicit number (1.5x, 2x, whatever the org picks), the same forecast data produces a different, debate-prone answer every quarter depending on who's in the room.
- **Provisioning lead time forgotten in the runway math.** A five-month runway sounds comfortable until you realize the read replica you need takes six weeks to provision and the request sat in a budget queue for two months before anyone filed it — the forecast has to net out lead time, not just report the raw runway.
- **Centralizing too much and creating a bottleneck.** If every team must file a ticket with the platform team to run a routine per-release test, the platform team becomes a queue and teams route around the program entirely — the per-release gate has to be self-service (a CI template a team pulls and runs itself), with the platform team's direct involvement reserved for the quarterly review and genuine exceptions.
- **Confusing "we run per-release load tests" with "we track capacity headroom."** These are different signals answering different questions (regression vs. runway) — a green CI gate on every release says nothing about whether the org runs out of database capacity in Q4, and reporting the former as evidence for the latter is exactly the gap this lesson exists to close.
- **Letting the program's own cost go unbudgeted and unjustified**, so it's the first thing cut when finance tightens belts — and the cut is invisible until the capacity crunch it would have caught actually happens.
- **No forecast-accuracy feedback loop.** Treating each quarter's forecast as disposable instead of comparing it against what actually happened means the growth model never improves and the same category of miss (usually: missed step-changes) repeats indefinitely.
- **Tiering set once at a service's birth and never revisited.** A Tier 3 batch job that quietly became a synchronous dependency of a Tier 1 checkout flow keeps its original "no forecast needed" label long after it's load-bearing, and it's the one thing nobody thought to stress-test before the traffic that broke it arrived.

## Terms used

- **Capacity forecasting:** Projecting when a service's traffic will exceed a safe fraction of its measured ceiling, expressed as a calendar date, by combining a measured knee (L05) with an observed or projected growth rate.
- **Headroom:** The ratio (or gap) between a system's measured breaking point (the knee) and its current actual peak load — the safety margin available before saturation.
- **Headroom floor:** An org-defined minimum acceptable headroom ratio (e.g., 1.5x) below which a service is considered at capacity risk and requires provisioning action.
- **Organic growth:** Traffic growth driven by steady, compounding increase in usage/user base, forecastable by extrapolating a trailing trend.
- **Step-change growth:** A discrete, dated jump in traffic caused by a specific known event (launch, campaign, new integration), not visible in historical trend data and must be sourced from roadmap inputs instead.
- **Seasonal/cyclical growth:** Recurring calendar-driven traffic multipliers (holidays, tax season) forecast by overlaying last year's same-period pattern on the current trend.
- **Provisioning lead time:** The time between requesting additional infrastructure capacity and having it actually available — ranges from minutes (autoscaling) to months (new hardware/region) and must be netted out of forecasted runway.
- **Tooling standardization:** Selecting a single organization-wide load-testing tool to enable shared CI templates, comparable dashboards, and portable engineering skill, at the cost of some team-level tool-fit flexibility.
- **Federation model (of ownership):** A structure where a central team owns shared infrastructure/tooling/standards while individual teams retain ownership of their own scripts, thresholds, and go/no-go decisions.
- **DRI (directly responsible individual):** A single named person accountable for an outcome or program, used when an org isn't large enough to justify a dedicated team.
- **RACI:** A responsibility-assignment framework (Responsible/Accountable/Consulted/Informed) used here to make an org-wide program's ownership explicit instead of implicit.
- **Quarterly capacity review:** The recurring, human-driven, cross-team cadence where forecast inputs are gathered, runway dates are computed, and provisioning decisions are triggered — distinct from the automated per-release gate.
- **Cost of load testing at scale:** The combined budget line covering staging/parity infrastructure, load-generation compute/egress, engineering maintenance time, and blast-radius risk premium — treated as a real, ownable cost rather than untracked overhead.
- **Forecast accuracy tracking:** Comparing a previous quarter's predicted runway against what traffic actually did, used to recalibrate the growth model over time.

## Going deeper

- [[./L01-load-test-is-a-question.md]] — the hypothesis discipline this program industrializes: every per-release gate and every quarterly forecast still starts from a falsifiable claim.
- [[./L02-percentiles-tails-and-slis.md]] — the percentile/SLI language that both the per-release gate and the org's headroom floor are expressed in.
- [[./L03-scripting-k6-gatling-locust.md]] — the tool-anatomy comparison this lesson's standardization decision is built on; read it before arguing for or against the org's chosen tool.
- [[./L04-traffic-shape-flat-hammer-lies.md]] — why the shared script scaffolding has to encode realistic traffic shape, not just a working request.
- [[./L05-finding-the-knee.md]] — where the "measured knee" number in every forecast calculation actually comes from.
- [[./L06-soak-and-spike.md]] — seasonal and step-change spikes in this lesson are the production analog of the spike tests covered there.
- [[./L07-backpressure-bends-not-breaks.md]] — what should happen in the months between forecast and provisioning, if growth outruns the plan anyway.
- [[./L08-running-tests-without-an-incident.md]] — the blast-radius and staging-parity discipline behind this lesson's cost model and the ad hoc pre-event stress tests.
- [[./L09-continuous-performance-testing.md]] — the per-release gate and regression-trend tracking this program's cadence builds on top of.
- Related corpus guides: `../sre-reliability-engineering/_index.md` for how capacity risk feeds error budgets and on-call load; `../slos-and-alerting/_index.md` for where the headroom floor should be derived from actual SLOs, not an arbitrary number; `../distributed-systems/_index.md` and `../database-internals/_index.md` for why read replicas, sharding, and stateful resources tend to dominate provisioning lead time; `../kubernetes/_index.md` for what autoscaling can and can't absorb without a forecast; `../cicd-pipelines/_index.md` for the mechanics of the shared CI template; `../incident-response/_index.md` for the cost-of-outage numbers this program's budget case depends on.
