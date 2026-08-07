# Cloud Design Patterns & Well-Architected: Tools

> The staff engineer's instrument panel for choosing, composing, and defending cloud patterns — and for seeing whether the pattern you shipped is actually earning its keep.

This domain's "tools" are rarely a CLI. The instruments are frameworks, catalogs, diagrams, dashboards, and experiments — the things that turn a vague "it feels fragile" into a defended decision. A pattern is a bet about a failure mode; these instruments are how you price the bet before you place it and how you read the ticker after. The [concepts guide](./concepts.md) teaches the ten rungs — the Fallacies, the pillars, the quartet, the async trio, the data pair. This page is about *what you pick up* to work each rung under real pressure.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Well-Architected Review** | "Is this design a *defended balance*, or did we max one pillar and ignore the others?" | Before a launch, after an incident, on any quarterly re-check of a system that has drifted. |
| **The pattern catalog** (Azure Cloud Design Patterns / AWS guidance) | "Is there a named answer to this problem-in-context, and what tradeoff does it carry?" | The moment you feel yourself inventing a mechanism that surely someone has named. |
| **The C4 / architecture diagram** | "What actually calls what, and where are the trust and failure boundaries?" | Before you can reason about blast radius, bulkheads, or where a facade goes. |
| **Health & readiness dashboard** | "Which instances say they can take traffic, and is that signal telling the truth?" | Continuously — this is the dial tone (Rung 3) everything else rides on. |
| **Distributed tracing** | "Which hop in this call chain is the one that's slow, retrying, or tripping?" | Any latency or partial-failure investigation across more than one service. |
| **Load / soak / spike test** | "Does the queue actually absorb the burst, and where does throughput fall off a cliff?" | Before trusting queue-based load leveling, competing consumers, or throttling in prod. |
| **Chaos / fault injection** | "When I break the dependency on purpose, does the circuit breaker and bulkhead behave as designed?" | To validate the resilience quartet — because untested resilience is a hypothesis, not a property. |
| **Cost / pricing calculator + cost dashboard** | "What does this pattern cost per month, and is the cache/queue/replica paying for itself?" | Every design review — in the cloud every box is also a line item (Rung 1). |
| **ADR (Architecture Decision Record)** | "Why did we choose this pattern, what did we reject, and what would make us revisit?" | At the moment of the decision, while the alternatives are still fresh and honest. |

---

## Core tools, deeply

### The Well-Architected Review

**What it is.** A structured walk of a workload against the pillars — operational excellence, security, reliability, performance efficiency, cost optimization, and sustainability (AWS names six; Azure names five and treats sustainability as cross-cutting). Both vendors ship a review as a guided questionnaire that produces a list of risks ranked by pillar. Verify the current pillar set and question bank against vendor docs before you run one — the frameworks drift.

**How a staff engineer actually uses it.** The tutorial framing is "answer the questions, collect the green checks." That is not the job. The pillars *pull against each other* — hardening security adds latency, driving down cost removes redundancy, maxing reliability inflates the bill. So you don't run the review to score well; you run it to *surface the tension* and force it into the open. The real output of a good review isn't a report, it's a sentence: "For this workload we are deliberately trading X to buy Y, and here's who agreed." You use the questionnaire as a pretext to get SRE, security, and finance arguing in the same room while there's still time to change the design.

**One power move.** Run the review *twice* with two different declared priorities — once as if this were a revenue-critical tier-1 service, once as if it were an internal batch job — and watch which risks flip from "accept" to "must fix." The delta between the two runs *is* your workload's true priority profile, and it makes the tradeoff impossible to hand-wave.

**Blind spot.** The review scores the design you *describe*, not the system you *run*. It cannot see the readiness check that's secretly shallow, the retry that has no jitter, or the "async" path that's synchronous under the hood. It rewards a well-told story. Pair it with tracing and a load test or it becomes architecture theater.

### The pattern catalog

**What it is.** The named set — retry, circuit breaker, bulkhead, cache-aside, queue-based load leveling, competing consumers, throttling, sidecar, ambassador, strangler fig, saga, CQRS, health endpoint monitoring — each documented as a problem, a context, a solution, and its tradeoffs.

**How a staff engineer actually uses it.** Juniors reach for the catalog to find a pattern to *add*. Staff engineers reach for it to find the *name of the tradeoff they're already making* and the anti-pattern they're about to become. The catalog's most valuable field is not "solution" — it's "when not to use this." You read the catalog backwards: start from the failure you're afraid of, find the pattern whose whole reason for existing is that failure, and then read hard for the new failure it introduces (cache-aside buys latency and hands you staleness; a saga buys availability and hands you a partially-completed business transaction).

**One power move.** When someone proposes a pattern, make them name the anti-pattern it *becomes* when misapplied — CQRS on symmetric reads/writes is just two databases to keep in sync; a circuit breaker with a bad threshold is a self-inflicted outage. If they can't name the failure mode, they haven't earned the pattern yet.

**Blind spot.** The catalog is context-free by design. It will happily describe a saga for a problem that a single ACID transaction inside one service would solve for free. It cannot tell you that you *don't have the problem yet* — that judgment (Rung 10) is entirely on you.

### The architecture diagram (C4 or equivalent)

**What it is.** A leveled map — system context, containers, components — showing what calls what, across which trust boundaries, over which network hops.

**How a staff engineer actually uses it.** Not as documentation, as a *reasoning surface*. You cannot argue about bulkheads until you can see which pools are shared, cannot place a strangler facade until you can see every inbound path to the legacy system, cannot reason about blast radius until the synchronous edges are visibly distinct from the async ones. The staff move is to annotate every *edge* with its failure semantics: is this call bounded by a timeout? Does it retry? Is it on the critical path for a health check? A diagram whose edges are just arrows is decoration; a diagram whose edges carry their resilience contract is a design tool.

**One power move.** Draw the diagram, then delete one node and trace out loud what breaks. The nodes whose deletion cascades are your missing bulkheads; the nodes whose deletion is invisible are candidates you may not need at all.

**Blind spot.** Diagrams lie by omission and never age well. They show the topology someone *intended*, not the retry loop someone added at 2am or the shared connection pool nobody drew. Treat every diagram as a hypothesis to confirm against traces, not as ground truth.

### Distributed tracing

**What it is.** End-to-end request timelines stitched across services by a propagated trace context, so one user action becomes one visible waterfall of spans.

**How a staff engineer actually uses it.** In this domain, tracing is how you catch patterns *misbehaving in composition*. A retry with backoff looks fine in one service; across three layers that each retry, one blip becomes a retry storm you can only see as a fan-out in the trace. A circuit breaker that's flapping shows up as alternating fast-fails and slow-timeouts on the same edge. You use tracing to answer "which hop" before you touch "why" — because in a distributed call chain the slow service is very often not the one users are blaming.

**One power move.** Trace a *failed* or throttled request, not a happy-path one. The happy path tells you the system works; the failed trace shows you whether your timeout/retry/circuit-breaker composition degrades the way you designed or amplifies the way you feared.

**Blind spot.** Tracing shows you *where* time went and *that* a call failed; it does not show you *why the dependency was sick*. It also has blind spots exactly where instrumentation is missing — and the un-instrumented hop is disproportionately the one that's broken. See [opentelemetry](../opentelemetry/_index.md) for the substrate.

### Load, soak, and chaos testing

**What it is.** Deliberately applied stress — steady load, sustained soak, sharp spike (load testing), and deliberately injected faults (chaos): killed instances, added latency, severed dependencies.

**How a staff engineer actually uses it.** These are the *only* instruments that turn a resilience claim into a fact. Queue-based load leveling is a promise until a spike test proves the queue absorbs the burst and drains without unbounded growth; throttling is a hope until you push past the knee and confirm the system sheds load gracefully instead of collapsing. Chaos is how you audit the quartet: kill the dependency and watch whether the circuit breaker trips at the threshold you set, whether the bulkhead contains the damage, whether the timeout fires before the caller's caller gives up. Untested resilience is not resilience; it's a comment in the code.

**One power move.** Run the spike test with the resilience patterns *disabled*, capture the ugly failure, then re-run with them enabled. The before/after is both your proof the pattern works and the single most persuasive slide in any review.

**Blind spot.** A load test reproduces the load you *imagined*. Real incidents are correlated in ways synthetic tests rarely are — the traffic spike that coincides with a deploy that coincides with a dependency's own bad day. Passing a load test lowers risk; it does not retire it.

### The cost calculator and cost dashboard

**What it is.** The vendor pricing estimator (design-time) and the billing/cost-explorer view (run-time) that attribute spend to services and patterns.

**How a staff engineer actually uses it.** In the cloud, every pattern is also a bill (Rung 1), so cost is a first-class design input, not an afterthought for finance. You use the calculator at design time to price the *pattern*, not just the box: a read replica for CQRS, the cache tier for cache-aside, the queue and its idle consumers for load leveling. You use the cost dashboard at run time to check whether the pattern is *earning out* — a cache with a low hit rate is paying for latency it isn't delivering; an over-provisioned consumer pool is burning money to drain a queue that never fills.

**One power move.** Put a dollar figure next to every pattern in the design review. "Cache-aside here saves ~40ms and $X/month in origin load for $Y/month in cache" reframes the whole argument from taste to arithmetic — and sometimes the arithmetic quietly kills the pattern. Deep-dive: [cloud-cost-finops](../cloud-cost-finops/_index.md).

**Blind spot.** Calculators price the steady state you model; they miss the burst charges, egress, and cross-AZ traffic that patterns quietly generate, and they cannot see the *operational* cost — the on-call load and cognitive weight — of the complexity you're adding.

### The ADR (Architecture Decision Record)

**What it is.** A short, dated record of one decision: the context, the options, the choice, and the consequences accepted.

**How a staff engineer actually uses it.** The ADR is where pattern selection stops being folklore. Six months on, nobody remembers why you chose orchestration over choreography for the saga, and the absence of that memory is how good decisions get "cleaned up" by someone who doesn't know what they'll break. You write the ADR *at the moment of choosing*, while the rejected options are still honest, and you explicitly record the *revisit trigger* — "reconsider CQRS if read and write shapes converge" — so the decision has an expiry instead of ossifying into a load-bearing assumption nobody dares touch. Deep-dive: [design-docs-adrs](../design-docs-adrs/_index.md).

**One power move.** Write the ADR for the pattern you *rejected*, too — one paragraph on why you did *not* add the queue. Future-you, staring at a synchronous bottleneck, needs to know whether it was an oversight or a considered call.

**Blind spot.** An ADR records intent, not reality. It cannot tell you the decision quietly stopped being true; only your dashboards and traces can. An ADR nobody revisits is an archaeology exhibit.

---

## Choosing under pressure

**"Prod is slow and I don't know where."** Trace first, always. Pull a slow request's waterfall and find the hop that owns the latency before you theorize. Only once tracing names the hop do you reach for that service's own dashboard. Reaching for dashboards first means guessing which service to open — and in a call chain, the blamed service is usually innocent.

**"We're about to get a traffic spike (launch, sale, migration)."** Load and spike test *before* the event, against the real async path. You are validating that queue-based load leveling and throttling behave — that the buffer absorbs the burst and the bouncer sheds load gracefully at the knee. The dashboard during the event is for confirmation, not discovery; discovery on the day is how spikes become outages.

**"A dependency is flaky and it's taking us down with it."** Reach for the resilience quartet and validate it with fault injection, not hope. In the moment: confirm the timeout is bounded and the circuit breaker's threshold matches reality (a breaker that never trips is decorative; one that trips too eagerly is the outage). Longer term: chaos-test the composition so the next flap is a non-event.

**"Leadership wants to know if this design is sound."** Run a Well-Architected Review, but bring traces and a cost figure to it. The review surfaces the pillar tension; the evidence keeps it honest. Walk out with one defended sentence naming the tradeoff and who signed off — that sentence is the actual deliverable (Rung 10).

---

## Setup that pays rent

The staff move is that the incident is *not* the time to add instrumentation. Everything below is configured before you need it, so that when you need it the data is already there.

- **Health and readiness endpoints, correctly split.** Liveness and readiness must be distinct signals, and readiness must be deep enough to tell the truth about dependencies without being so deep that one sick dependency fails the whole fleet (Rung 3). Wire them to the load balancer and orchestrator *before* the first auto-heal, because a fleet that can't say "I'm ready" honestly can't be deployed safely.

- **Trace context propagated end to end, from day one.** Instrumentation you add mid-incident has a blind spot exactly where the fire is. Propagate context across every hop, sample thoughtfully, and make sure the async boundaries — the queue, the sidecar — carry the trace through, or your waterfall will have a cliff right where the interesting failure lives.

- **Cost attribution by service/pattern, tagged before spend grows.** Retro-fitting cost tags onto a sprawling account is misery. Tag resources so the cost dashboard can answer "what does the cache tier cost" without a forensic exercise. You want the pattern's bill visible the moment it exists.

- **Golden signals and SLO-linked alerts on every tier.** Latency, traffic, errors, saturation — wired to alerts that mean something, so the circuit breaker tripping or the queue depth climbing pages *before* users notice, not after. See [slos-and-alerting](../slos-and-alerting/_index.md).

- **A load/chaos harness that runs on a schedule, not just before launch.** Resilience rots. The bulkhead someone shared, the retry someone added, the readiness check someone made shallow — these creep in between launches. A periodic fault-injection run catches the drift while it's cheap.

- **Living diagrams and dated ADRs, kept close to the code.** A diagram in a slide deck is dead on arrival; one in the repo, reviewed when the topology changes, stays honest. ADRs with revisit triggers keep your pattern choices from calcifying into folklore nobody can defend.

Configure these on a calm Tuesday. The whole point is that when the pager goes off, the instrument panel is already lit — you're reading it, not building it.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when these patterns fail in production.
- [The route up (concepts)](./concepts.md) — the ten rungs this instrument panel serves.
- [resilience-failure-handling](../resilience-failure-handling/_index.md) — the deep dive on the quartet (Rung 4) and the patterns these tools validate.
- [sre-reliability-engineering](../sre-reliability-engineering/_index.md) — SLOs, error budgets, and the operational discipline around this instrumentation.
- [cloud-cost-finops](../cloud-cost-finops/_index.md) — pricing the patterns and reading whether they earn out.
