# SRE & Reliability Engineering — The Full Ladder

Site Reliability Engineering (SRE) is the practice of treating operations as a software-engineering problem: reliability is not a mood or a hope, it's a **measured, budgeted, engineered property** of a system, exactly like latency or correctness. You decide how reliable something needs to be from the *user's* perspective, you measure whether you're hitting that, and you spend the gap between perfect and target as a budget that buys you the freedom to ship. Everything below is downstream of that one reframe.

By the end of Level 10 you'll be able to: define an SLI/SLO and error budget for a real service and defend the number; build observability (metrics, logs, traces) that lets you answer questions you didn't anticipate; write alerts that page rarely and always mean something; run an incident calmly and turn it into a blameless postmortem with real action items; measure and cap toil instead of drowning in it; find your system's breaking point before your users do; design dependencies so failure degrades instead of cascades; prove resilience by injecting failure on purpose; and run reliability as an agreed policy that governs the permanent tension between shipping fast and staying up — including how to stand all of this up from zero as the only engineer.

**How the levels build:** Rungs 1–2 establish the contract (what reliability means, and the SLI/SLO/error-budget machine that makes it a number). Rungs 3–5 operate the live system day to day (see it, get told about it correctly, respond to it calmly). Rungs 6–7 scale the operation (cap manual toil, get ahead of demand). Rungs 8–9 earn resilience (design for failure, then prove it by breaking things on purpose). Rung 10 is the policy and org layer — reliability as a deliberate, agreed tradeoff, including how to bootstrap all of this alone.

## How to use this lesson

Read it top to bottom once, then use it as a sparring partner: pick one real system you've built and narrate it through each level out loud — its SLO, its observability, its toil, its failure modes, what you'd chaos-test. The gaps you can't fill are exactly your growth edge. Ask me to quiz you, drill into any level, or challenge your framing on a specific concept.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Foundation | You notice the system is down when someone tells you — reliability = reacting to breakage |
| 2 | Foundation | You have dashboards but only look after an incident |
| 3 | Foundation | Ad hoc logging/alerts; alerts are noisy and often ignored |
| 4 | Foundation | You can debug a live incident, but there's no defined target for "how reliable" |
| 5 | Foundation | You measure uptime/latency as vanity metrics, not tied to user experience or a budget |
| 6 | Operate | You can define an SLI/SLO and alert on symptoms users actually feel |
| 7 | Operate | You run error budgets — reliability work vs. feature work is a deliberate tradeoff |
| 8 | Scale/Resilience | You design for failure by default and measure + automate down toil |
| 9 | Resilience | You prove resilience (load tests, chaos, tested restores) instead of assuming it, and run blameless postmortems that change the system |
| 10 | Mastery | You run reliability as a function and policy — capacity planned, on-call healthy, error-budget policy agreed — and can stand it up from zero as the first engineer |

---

## Level 1–5 — The Foundation: naming what "reliable" even means

Most product-strong engineers sit here: they ship, they can debug, but they can't state an SLO, don't think in error budgets, and treat reliability as firefighting instead of a discipline. The foundational cluster (formalized in Lesson 1) is what separates *fighting fires* from *running a fire department*.

**Concept: reliability is a feature, not a mood.** A product that's down has zero of every other feature. The slick onboarding, the clever search — none of it exists for a user staring at a spinner. Reliability isn't competing for roadmap space; it's the floor the whole building stands on.

**Concept: availability vs. reliability vs. correctness.** Keep these three distinct — interviewers and good engineers listen for whether you conflate them.
- **Availability** — is the system up and responding? A ratio: successful responses / total requests. Says nothing about correctness or speed.
- **Reliability** — the umbrella: does the system do what the user needs, *when* they need it? Folds in availability, latency (late is a felt failure), durability, and correctness over time.
- **Correctness** — is the answer *right*? A service can be 100% available and 100% wrong — 200 OK with garbage in the body. Correctness failures are the sneakiest because your uptime dashboard stays green while users quietly lose trust.

A payment API that returns `200 OK` but double-charges is *available*, *not correct*, and *catastrophically unreliable*. A search endpoint that's up 99.99% of the time but takes 8 seconds is available and correct and still unreliable — for the user, slow is broken.

**Concept: failure is partial, not binary.** Real failure is almost never "up" vs. "down." It's the checkout button that fails silently for users on slow mobile connections, or search that's fast for most queries and 12 seconds for the ones that matter. Reliability is measured at the edge where your system meets one specific human trying to do one specific thing — not at the level of a host-up/host-down check.

**Concept: why 100% is the wrong target.** Three reasons, and being able to explain them is itself a signal of maturity:
1. **The user can't tell the difference.** Their own network path already fails more than a well-run service does; the gap between 99.9% and 99.999% is often invisible to them.
2. **The cost curve is brutal.** Each additional nine costs roughly an order of magnitude more — more redundancy, more gates, more on-call load, slower releases. 99%→99.9% might be a weekend; 99.9%→99.99% might be a quarter.
3. **Chasing 100% blocks shipping.** If your goal is zero failures, the safest move is to never deploy — and a product that never changes loses. A team worshipping 100% grinds to a halt.

The mature target is "reliable enough that the user is happy, with everything left over spent on moving fast." That leftover has a name: the **error budget** (built fully in Level 6). The mindset starts here: reliability is a dial you set on purpose, not a maximum you chase.

**Concept: the honest-gap move.** You don't need to have run a planet-scale SRE org to speak this language credibly. What earns trust is calm specificity about failure — "here's the SLI I'd pick, here's what would page me, here's what I'd load-test first." If you're light on a pillar, name it plainly, reach for the boring proven tool, and name who you'd pull in. That's a senior instinct, not a confession of weakness.

**Prove it (the Level-1 handle):** Write a four-line reliability framing note for one real service: the service, the critical user journey, what "working" means in plain words, what you can measure today (honest gap included), and a reasonable target with a one-line justification. This note is the seed every later level turns into a real, measured, budgeted practice.

---

## Level 6 — SLIs, SLOs & Error Budgets: the contract

**Capability:** you can define an SLI/SLO for a service and alert on symptoms users actually feel.

**Cluster of concepts:**

**SLI (Service Level Indicator).** A measured number, almost always a ratio of good events to total events, defined from the user's perspective. Examples: availability SLI = successful requests / total requests; latency SLI = requests served under Xms / total requests (a ratio, not "the average latency" — see pitfalls); quality SLI = responses without a degraded fallback / total. The discipline: it's *measured continuously from real traffic*, never estimated.

**SLO (Service Level Objective).** A target for an SLI over a **window** — e.g., "99.9% of requests succeed over a rolling 28 days." Both halves matter: the threshold and the window. A target with no window is meaningless — 99.9% over an hour and over a quarter are wildly different promises. The SLO is your internal engineering commitment.

**SLA (Service Level Agreement).** A *contractual* promise to a customer, with consequences (refunds, penalties) if missed. Rule of thumb: your SLA must be looser than your SLO, so you trip your own alarms before you breach the contract. Most internal services have no SLA at all, only SLOs.

**Error budget.** The arithmetic complement: `1 − SLO`. At 99.9% SLO, you have 0.1% of events to "spend." Translated to downtime over 30 days: 99% ≈ 7.2 hours, 99.9% ≈ 43 minutes, 99.95% ≈ 21 minutes, 99.99% ≈ 4.3 minutes. The conceptual leap: **the budget is a resource you're supposed to spend, not hoard.** Unspent budget isn't a gold star — it means you're shipping too cautiously. You only have a problem when you *overspend*.

**Burn rate.** How fast you're consuming the budget relative to "even" consumption. Burn rate 1 = you'll use exactly 100% by window's end (sustainable). Burn rate 14 = you'll exhaust a 30-day budget in about two days (a real fire). This is what turns a budget into an alerting signal: rate, not level, is what you page on.

**Golden signals as your SLI menu.** Latency, traffic, errors, saturation. For a user-facing SLO you almost always land on errors and/or latency — those are what the user *feels*. Saturation and traffic are cause/context signals, more useful for capacity than for a user-facing SLO.

**The workflow discipline:** name the user and journey first (never pick the SLI before understanding what success means to them); define "good" with an exact numerator/denominator and *where* you measure (closer to the user is more honest); set the SLO as a cost decision ("99.9%, because below that users file tickets and above that we'd slow shipping for reliability nobody asked for"), never an aspiration; compute the budget and burn-rate thresholds; and write the **error-budget policy** — the pre-agreed rule for what happens at healthy / low / exhausted (this is the bridge to Level 10).

**Prove it:** Write a one-page reliability contract for a real system: SLI(s) with exact good/total definitions and where measured, the SLO target and window with a defended "why this number," the computed error budget, and a one-line policy for healthy/low/exhausted.

---

## Level 7 — Running Error Budgets: the deliberate tradeoff

**Capability:** reliability work vs. feature work is a defensible, budget-driven tradeoff rather than an argument decided by whoever's more senior or more recently burned.

This level is where the Level 6 machine starts actually *governing behavior*. The core discipline: **the error budget's balance is the decision.** Budget healthy → ship freely, take risks, unspent budget means you're being too conservative. Budget low → slow down, add scrutiny, prioritize reliability tickets. Budget exhausted → feature freeze, redirect effort to reliability until it recovers. This three-state shape is a preview of the full **error-budget policy** you formalize at Level 10 — the point being introduced here is that once you have a number, "should we ship this risky thing" stops being a status fight and becomes arithmetic. Practicing this level means actually *using* the budget you built at Level 6: checking it before a risky deploy, and letting the policy — not your gut, not who's louder in the room — make the call.

**Prove it:** Same artifact as Level 6, but exercised — pick one week or one proposed risky change, and write down what the budget's current state says you should do about it, defending the call with the number rather than a feeling.

---

## Operate the Live System — Observability, Alerting, Incident Response

These three lessons (L03–L05 in the source ladder) are the daily-reality layer: you can't manage what you can't see, you can't respond to what doesn't page you correctly, and when it breaks you need a calm, blameless lifecycle. They underpin Levels 6–10 as much as they stand on their own.

### Observability — Metrics, Logs, Traces

**The core distinction:** monitoring answers questions you already knew to ask (the dashboard you built last quarter); **observability** lets you ask questions you didn't anticipate — the "unknown unknowns." The interesting outages are almost never the ones you anticipated ("checkout is slow but only for Brazilian users paying with a saved card" — no pre-built dashboard has that panel). Observability lets you interrogate live data by any slice, without shipping new code.

**The three pillars — each a different shape of data with a different cost curve:**

- **Metrics** — cheap aggregate numbers over time (requests/sec, p99 latency, error rate). Good at "is something wrong, roughly where" — trends, thresholds, dashboards. Bad at "why" — a metric shows error rate jumped to 5% but not which requests or what they had in common. **The cardinality trap:** metrics are cheap because they're low-dimensionality. Attach a high-cardinality label (`user_id`, `request_id`) and you no longer have one time series — you have one per unique value, and a million users becomes a million time series. This is the classic way teams blow up their observability bill. Rule: metric labels stay bounded (region, endpoint, status code); identifiers belong in logs and traces.
- **Logs** — detailed discrete events ("order 8821 failed validation: missing shipping zip"). Good at forensics once metrics have narrowed *where*. Bad at aggregate trends and cost at scale. **Structured logging is the unlock:** emit key/value JSON fields instead of free text, so your backend can filter, group, and aggregate by any field. This is most of the way to observability on its own — the boring tool you reach for first.
- **Traces** — follow a single request across services, recording how long each hop (**span**) took. Good at distributed latency and causality: "checkout took 4 seconds — which service ate the time?" Bad at being free or simple — requires instrumentation everywhere and usually **sampling** at scale. Only works if a **trace ID** is generated at the edge and **propagated on every hop**; if one service doesn't forward it, the trace breaks there. Tracing is an adoption problem as much as a technical one.

**Correlation IDs tie it together.** Generate a request/trace ID at the edge, propagate it through every service, stamp it on every log line and span. Now: metric alerts you something spiked → you find a slow trace → grab its trace ID → pull every log line tagged with that ID across services. Three disconnected data piles become one navigable system.

**The Golden Signals are the default answer to "what should I even measure?"** Latency (p50/p95/p99, split success from failure — a fast error is still an error), traffic (demand), errors (failure rate), saturation (how full — your leading indicator of "about to fall over").

**The honest founding-engineer playbook (in order):** structured logs first (highest leverage, lowest cost) → an off-the-shelf error tracker (Sentry-class, catches most of "what's broken" for free) → basic metrics + one dashboard of the Golden Signals (hosted over self-hosted when small) → correlation IDs → tracing only once you have a multi-service latency problem the above can't solve → and when you hit the edge of your competence, name the gap, name the boring proven fix, and name who you'd pull in, out loud.

**Prove it:** For a system you operate, name three questions you most need answered and which pillar answers each — if a question has no pillar, you've found an instrumentation gap.

### Alerting That Doesn't Lie

**The core problem:** alerting systems lie two ways at once — they page for things that don't matter and stay quiet for the thing that does. The fix: alert on **symptoms your users actually feel**, not on causes.

**Symptom-based vs. cause-based alerting.** A cause (CPU, memory, disk, queue depth) has many signals, most fine most of the time — CPU spikes to 95% and recovers constantly. Every cause-based alert is a near-certain future false alarm, and causes are unbounded (you'll never enumerate them all). A symptom (slow, erroring, unavailable, wrong data) has few signals but high meaning, and every cause that matters eventually shows up as a symptom.

**This connects directly to the SLO.** Your SLI already *is* a symptom measured from the user's side. So the most honest alert is: "we're burning the error budget fast enough to miss the SLO" — a **burn-rate alert**. Use **multiple windows at multiple rates**: fast burn (e.g., 14× over the last hour → page now, real fire) and slow burn (e.g., 2× over 6 hours → a ticket, a leak that matters by next week but doesn't need someone out of bed). Short windows fire and clear fast so blips don't ruin your night; long windows catch the slow bleed.

**The severity ladder** — sort every alert onto exactly one rung:
1. **Page now** — a symptom is actively hurting users, won't self-fix, and a human must act. Keep this list short enough to recite from memory.
2. **Ticket** — wrong or trending wrong but has slack; handled in business hours.
3. **Dashboard-only** — context for investigating *after* a page (CPU, cache hit rate); never notifies anyone alone.

**Alert fatigue is the actual risk** — not gaps in coverage. When pages are mostly noise, the rational human response is to ignore them; the system is technically alerting and effectively silent. A noisy alert set is *worse* than a sparse one because it trains the responder to disregard the signal you most need caught.

**On-call health is itself a reliability metric:** sustainable page volume (rough sanity line: more than ~2 pages/shift or pages that break sleep means the alert set is broken), actionability (every page has something to *do*), every page has a linked current runbook, and a tracked false-positive rate.

**As a solo pager**, this isn't polish, it's survival — there's no rotation to absorb noise and no backup to catch what you sleep through. Keep rung 1 to the 2–3 things that genuinely justify waking you, push everything else to a daytime queue, write runbooks now because 3am-you won't remember.

**Prove it:** Write three symptom-based, page-tier alerts for a real service, each with a one-line runbook — none of the three may be a raw resource threshold (no "CPU > X").

### Incident Response & Blameless Postmortems

**The mental flip:** during an incident, restoring service and diagnosing the cause are two separate jobs, and the first one wins. **Mitigate-first** — users don't care why checkout is down, they care that it's down. The most common rookie mistake is debugging while users are down; instead roll back, fail over, flip the flag, scale up — reversible, fast, aimed at symptoms — *then* investigate.

**The incident lifecycle:** Detect (MTTD clock starts) → Triage (confirm real, assess blast radius, assign severity — SEV1/2/3) → Mitigate first (stop the bleeding) → Resolve (metrics back in normal band and *staying* there — MTTR clock ends) → Learn (the postmortem; skip it and you paid the cost of the incident and bought nothing).

**Roles, even solo** — name them so you know which job you're doing right now: Incident Commander (decides, delegates, keeps the timeline — doesn't debug), Operations/responder (executes mitigations), Communications (steady cadence to stakeholders), Scribe (captures the live timeline — a pinned timestamped thread works). Solo, you consciously switch hats: "right now I'm the IC deciding to roll back," then "now I'm the engineer executing it."

**Calm, steady communication** is a regular cadence of short, honest, jargon-free updates — even "no change yet." Each update covers exactly three things: impact (what's broken, who's affected, plain language), status (what you're doing now), and next update (when). Don't speculate about root cause to stakeholders and don't promise a resolution time you can't keep — you're trading certainty-about-cause for certainty-about-cadence.

**MTTD and MTTR** are the two metrics that matter. MTTD (mean time to detect) points at your monitoring/alerting; MTTR (mean time to recover) points at your runbooks, tooling, and decision speed. Track as trends, never as a personal scorecard — the instant they judge people, the honesty that makes them measurable disappears.

**Blameless postmortems** examine *systems and contributing factors*, not people. This is mechanical, not sentimental: every serious incident has multiple contributing factors (the bad change, *and* the missing test, *and* the alert that didn't fire). Stop at "Dana pushed bad config" and you fix nothing — the next person can do the same. Ask "how was it *possible*" and you find a fix that protects everyone. Blameless cultures also get the embarrassing detail volunteered ("I'd skipped that check before and it was fine") that's often the most important fact. The deliverable's value is its **action items** — specific, owned, dated changes. A postmortem with beautiful narrative and no action items is a diary entry.

**Solo adaptation:** lean harder on mitigation-first (no second pair of hands to debug in parallel), keep a running notes file open from minute one (you're your own scribe and will forget the order), set a literal timer for stakeholder updates, and still write the postmortem — for yourself, by yourself, because nobody else will catch the systemic gaps.

**Prove it:** Write a one-page blameless postmortem (real or realistic hypothetical) with: summary, impact, timeline (with MTTD/MTTR computed), contributing factors framed as "the system allowed X" never "X did Y," what went well, and dated/owned action items.

---

## Level 8 — Scale the Operation & Design for Failure

**Capability:** you design for failure by default (timeouts, retries, circuit breakers, graceful degradation) and you measure toil and automate it down.

### Toil and its elimination

**Toil, defined precisely** — not "work I don't like," but work that is all five of: **manual** (a human does it), **repetitive** (again and again), **automatable** (a machine could do it, no real judgment required), **without lasting value** (when done, the system is merely back to where it was, not improved), and **scaling** with the system (twice the traffic, twice the restarts). That last property is the dangerous one — a minor annoyance today becomes a full-time job at 5x.

**What toil is not:** valuable engineering (designing a schema, building the automation that kills toil — leaves a durable improvement) and one-off work (a rare migration is *overhead*, not toil — automating it usually costs more than it saves). The clean test: "if this task came back every week for a year, would I have built anything?" If no, it's toil.

**The toil cap (~50% rule):** classic SRE practice caps toil at roughly half an engineer's time; the rest is reserved for engineering, including engineering that *reduces future toil* — a flywheel when it works, a death spiral when toil creeps over the cap and eats the time you'd use to fight it. As the only engineer, you don't get a 50/50 split with a separate dev team — you are both halves, so your effective cap is more aggressive: toil is the tax you pay to stay alive, and automating it is how you buy back the runway to actually build.

**Why toil is existential solo:** on a team it's absorbed by a rotation and hidden; alone, every manual restart is *you*, right now, not building — and it interrupts unpredictably, fragmenting the deep-work blocks you need.

**The workflow:** automate the second time, not the first (the first time you don't know if it'll recur — take notes; the second time is your signal it's real and you understand its shape). The bridge is **runbooks before full automation** — cheap to write from your notes, gets most of the benefit immediately (fast, repeatable, delegable), and de-risks the eventual automation since a script is just a runbook a machine executes. Prioritize by frequency × time × risk. **Infrastructure as Code** — codifying provisioning/config/environments so they're created by `apply` instead of by hand — is the single biggest category of toil elimination.

**Prove it:** Run a toil audit — every recurring manual task with frequency, time-per-occurrence, risk, what it scales with, and the intervention (leave / runbook / automate / IaC). Pick the top task and defend the pick with the heuristic.

### Designing for Failure

**The mental shift:** a junior engineer reads `await fetchUser(id)` as "get the user." A senior engineer reads it as "open a connection across a network I don't control, to a machine that might be overloaded or on fire, and block until it answers — or gives up." The senior engineer's job is deciding, in advance, what happens at "or gives up," because that branch *will* execute, probably at your highest traffic.

**The failure modes amplify each other:**
- **Shared fate** — two things that should fail independently are wired so one drags the other down (two features sharing one connection pool).
- **Cascading failure** — failure propagates along dependencies: C slows, B (calling C) piles up waiting, A (calling B) piles up waiting, A's threads exhaust and A — the thing users touch — goes down.
- **Retry storm / thundering herd** — the failure mode you cause yourself: a dependency hiccups, every caller's retry logic fires at once, the already-struggling dependency now gets 3x the traffic at the worst moment. Naive retries add a self-inflicted DDoS, not resilience.

**The resilience toolkit** — some patterns keep a *single call* from hanging badly, others keep failure from *spreading*:

- **Timeouts** — an upper bound on how long you'll wait for a dependency. Use on every call crossing a process boundary, no exceptions. Misuse: no timeout at all (infinite wait exhausts your pool) or too long ("30s to be safe" on a request the user abandoned at 3s — a resource leak with a clock on it).
- **Retries with exponential backoff + jitter** — retry transient failures on idempotent operations, waiting longer each time (100ms, 200ms, 400ms…) with randomness added so callers don't synchronize. Jitter is the part people skip and the part that matters most — backoff alone still synchronizes clients onto the same schedule. Never retry a non-idempotent write or a failure that will never succeed (a 400).
- **Circuit breakers** — wrap a dependency, watch its failure rate. Healthy = **closed** (calls pass). Too many failures = **trips open** (rejects instantly without trying, for a cooldown). After cooldown = **half-open** (a trickle of test calls; closes again on success). Misuse: too sensitive (trips on normal noise, a self-inflicted outage) or too lax (never trips, decoration) — and a tripped breaker with no fallback just converts "slow" into "instant error" without solving the user's problem.
- **Bulkheads** — isolate resource pools (connections, threads) per dependency so one exhausting its pool can't starve others. Named for ship compartments. Misuse: forgetting to bulkhead (shared fate) or over-partitioning (pools too small to absorb a normal spike, causing false rejections).
- **Graceful degradation** — serve a reduced-but-real experience (stale cache, read-only mode, a default) instead of a hard error when a non-critical dependency is down. Misuse: no degraded path at all (every dependency implicitly load-bearing) or degrading *silently* in a way that hides a real problem from your monitoring. Degrade loudly to monitoring, quietly to the user.
- **Idempotency** — an operation is idempotent if doing it twice equals doing it once (`GET`, `setStatus(id,"paid")`); `chargeCard($50)` is not. Non-idempotent writes need an **idempotency key** so retries/redeliveries are recognized and de-duplicated. This is the foundation the entire rest of the toolkit stands on — add retries without it and you've traded an availability problem for a data-corruption problem.

**The workflow:** list every dependency crossing a process boundary → classify critical vs. non-critical (be ruthless — most things feel more critical than they are) → for non-critical, design the degraded path explicitly and write it down (the single highest-leverage, most-skipped step) → for critical, harden the call (tight timeout, bounded idempotent retries, circuit breaker if needed, bulkhead if it shares a pool) → hunt for shared fate → trace one likely cascade out loud.

**Prove it:** Write a failure-mode table for a real feature — one row per dependency: what breaks if it's down, the on-purpose degraded behavior, and whether it's critical.

---

## Level 9 — Prove It: Capacity Planning, Load Testing & Chaos Engineering

**Capability:** you prove resilience (load tests, chaos/failure injection, tested restores) instead of assuming it.

### Capacity Planning & Load

Most outages a founding engineer causes aren't logic bugs — they're a system that worked fine at 50 req/s falling over at 500: a connection pool ran dry, a queue backed up faster than it drained. The code was correct; there just wasn't enough room.

**Headroom** — the gap between current usage and what the system can absorb before degrading. The dangerous part: near the limit, systems stop behaving linearly.

**Saturation is the golden signal this whole lesson lives in** — how full your most-constrained resource is (CPU, memory, DB connections, disk IOPS — whichever gives out *first*). Step one is always: find the bottleneck resource; watching the wrong one (calm CPU while the connection pool is pinned) is the classic trap.

**The knee** — plot latency (Y) against offered load (X). Latency is flat for a long stretch, then bends sharply upward. That bend is the knee — a queue starts growing faster than it drains and small load increases cause large latency increases. **Your usable capacity is the load at the knee, not the load at which the system finally crashes.** Provision so peak expected traffic sits comfortably left of the knee.

**Forecasting demand** has two components: **organic growth** (the steady trend, extrapolated from history — 8%/month compounds to roughly doubling in nine months) and **known spikes** (dated events — launches, campaigns, seasonal peaks — that don't show up in the trend line because they haven't happened yet; you know about them from the calendar, not the metrics). Being caught flat by your *own* launch is an unforced error.

**Provisioning ahead of demand** — close the gap before it lands, since capacity changes aren't instant and scaling under live load is exactly when things break.

**Autoscaling is useful, not magic**, for four reasons: **cold starts** (new instances aren't instantly useful — booting, warming caches — so a spike faster than scale-up serves errors in the gap); **downstream bottlenecks** (scaling your stateless tier from 5 to 50 does nothing if all 50 hammer the same DB — autoscaling only helps the resource that scales); **hard floors** (a primary DB or rate-limited third-party API doesn't autoscale — your real ceiling is the least-scalable thing in the path); **cost** (a runaway retry storm can scale your bill as fast as your capacity — set max bounds and alert on them).

**Load testing** — deliberately driving synthetic traffic to find limits before users do. Four flavors: **load test** (sustained at expected peak — can we handle predicted load?), **stress test** (ramp past peak until something breaks — where's the knee and how does it fail?), **soak test** (moderate load held for hours — catches leaks and drift), **spike test** (sudden sharp jump — tests cold-start and autoscaling-lag failure modes). Watch latency percentiles (the tail is where pain lives), error rate, throughput, and the saturation of your hypothesized bottleneck. Use realistic traffic shape — real auth, real payload sizes, real think-time; a tight loop of identical cached requests reports fantasy capacity.

**Prove it:** A short capacity note — the critical path, the likely first bottleneck and why, and a load-test design (test type, ramp, realistic traffic, the four metrics watched, and the number you're trying to learn: load at the knee).

### Chaos Engineering & Resilience Testing

Every system has resilience features nobody has seen fire — the retry, the circuit breaker, the cache-fallback branch. Belief that they work is not knowledge. **Chaos engineering moves the discovery of a broken fallback from 2am-in-production to 2pm-on-a-Tuesday-when-you're-watching** — a controlled experiment with a hypothesis, not "randomly breaking things to see what happens."

**Five moving parts, and the rigor lives in all five:**

1. **The hypothesis** — a claim stated so it can be proven false: "If the cache layer dies, the service degrades to reading from the DB and stays available, latency rising but error rate flat." Usually maps directly onto a resilience feature from Level 8 — you're testing that the graceful-degradation path actually executes.
2. **The steady-state metric** — what "fine" looks like as a number you're already collecting, measured before/during/after (usually a Golden Signal — error rate, checkout success rate, p99 latency). Without it you're back to "see what happens," not an experiment.
3. **The injection** — the smallest failure that tests the hypothesis, one variable at a time: kill an instance/pod (tests redundancy — the original Chaos Monkey move), add latency (tests timeouts/retries against *slow*, which is more common and insidious than dead), drop a dependency (the purest fallback test), exhaust a resource (tests saturation behavior).
4. **The blast radius** — how much the experiment can affect, kept as small as possible while meaningful: one instance, test accounts, 1% of traffic. Always have an **abort switch** — a way to stop and restore in seconds. An experiment you can't instantly call off isn't controlled.
5. **Observe and fix** — the hypothesis holds (you now have *evidence*, not faith) or it fails (you found a real weakness in a controlled window instead of during a real outage — that's the entire value). Fix, then re-run to confirm.

**Non-negotiable prerequisites, in order:** (1) **real observability** — the whole experiment is "inject, watch the metric"; no panel, no flying. (2) **tested restores** — chaos will eventually break something worse than expected, and an untested backup is a hope, not a backup. Only *performing a restore and verifying it* proves recoverability. Tested restore first, chaos second.

**The founding-engineer version, no platform required:** manually kill your own dependencies in staging with the dashboard up — stop the cache, block the third-party API — and verify the Level-8 fallbacks actually execute. If they don't, better to find out on a Tuesday than have a customer find out at 2am. This manual habit is the on-ramp; an automated chaos program is what you graduate to once it and the observability are solid.

**Prove it:** Design one small chaos experiment: hypothesis, steady-state metric, injection, blast radius + abort — plus one sentence on what would make you abort early and one on what a failed hypothesis would teach you.

---

## Level 10 — Reliability as Policy: the Capstone

**Capability:** you run reliability as a function and a policy — capacity planned, on-call healthy, error-budget policy agreed with stakeholders — and can stand it up from zero as the first engineer.

**The tension is real and permanent.** Velocity and reliability genuinely trade off — every deploy is risk, every feature is more surface area to break. You cannot ship maximally fast *and* be maximally reliable; anyone claiming the tradeoff is a false dichotomy is selling something. SRE doesn't eliminate the tension — it gives you a governing mechanism for it.

**The error budget converts a values fight into an arithmetic fact.** "Are we being too risky?" is a status question. "Have we spent more than 0.1% of requests on failure this month?" is a data question. The exec who wants to ship and the person who wants to slow down now point at the same dashboard, and the dashboard has no rank.

**The error-budget policy gives the number teeth.** A three-state shape, negotiated **before** the crisis:
- **Budget healthy (>~50% remaining):** ship freely, take reasonable risks. Consistently ending with unused budget means your SLO is too loose or you're shipping too cautiously — a finding either way.
- **Budget low (<~25%):** slow down deliberately — more review, no optional migrations, reliability tickets jump the queue.
- **Budget exhausted (SLO breached for the window):** feature freeze until recovery — the teeth, and it only works because it was agreed in advance.

The critical property is that this is negotiated in peacetime with the exec (who owns the roadmap and must agree to freezes) and the Director of Systems (who owns the infra). When the budget runs out mid-quarter with a launch looming, you're not asking permission to slow down — you're executing a policy already approved. That's the difference between "the engineer is being a blocker" and "the policy is doing its job." A workable policy also carries an **exemption process** (the exec explicitly chooses to spend into the red and owns that choice) — never quietly override the policy for convenience, or it's dead.

**Standing up "just enough" reliability from zero (the only-engineer minimum) — do roughly in order, adding the next layer only when a specific plausible failure would hurt and isn't covered:**
1. One SLO on the money path — the single user journey the business notices if it breaks.
2. Structured logs + an off-the-shelf error tracker — highest-leverage hour you'll spend.
3. Symptom-based alerts with runbooks on the money path.
4. Tested backups — one real restore drill; partner with whoever owns infra rather than reinventing it.
5. Safe deploys + a rollback you've actually rehearsed — worth more than elaborate pre-deploy gating.
6. A lightweight incident habit — even solo, a blameless note plus one follow-up action.

That's the floor. Chaos engineering, multi-region failover, distributed tracing, and full capacity modeling are real (Levels 8–9) but added *when the business has earned them* — adding them on day 30 with three users is gold-plating, reliability nobody asked for, paid for in velocity you didn't have to spare. Conversely, shipping fast with none of the floor in place isn't velocity, it's a loan against trust at a brutal interest rate — the first unrecoverable incident costs the exec's confidence permanently.

**Prove it:** Write a Minimum Viable Reliability plan for a hypothetical first 90 days — context (money path, who owns infra, who approves freezes), days 0–30 (SLO, logs/tracker, tested backup), days 30–60 (symptom alerts + runbooks, safe rollback, draft policy), days 60–90 (glanceable dashboard, policy negotiated and signed, exemption path, incident habit) — plus an explicit "not doing yet, and the signal that changes that" section and an honest list of gaps you'd name out loud and who you'd partner with.

---

## Glossary

**SRE (Site Reliability Engineering)** — treating operations as a software-engineering problem: reliability is measured, budgeted, and engineered rather than hoped for.

**Reliability** — whether the system does what users need when they need it, measured from the user's experience, not server-side uptime alone.

**SLI (Service Level Indicator)** — a measured signal of user-visible health, expressed as good events / total events.

**SLO (Service Level Objective)** — the target for an SLI over a window (e.g., 99.9% over 28 days). The internal goal you manage to.

**SLA (Service Level Agreement)** — a contractual promise to a customer with consequences if missed; usually looser than your SLO.

**Error budget** — the allowed amount of unreliability (1 − SLO); a resource you spend on failures, risky deploys, and experiments.

**Error-budget policy** — the agreed rule for what happens when the budget runs out (e.g., feature freeze), pre-negotiated so it's not a fight every time.

**Observability** — the property that you can ask new questions about a system's internal state from its outputs, without shipping new code.

**The three pillars** — metrics (cheap aggregate numbers over time), logs (discrete events with detail), traces (the path of one request across services).

**Cardinality** — the number of distinct label/tag combinations on a metric; high cardinality is powerful but expensive.

**Golden signals** — latency, traffic, errors, saturation: the four metrics that characterize most services' health.

**Alerting** — automated notification when a signal crosses a threshold. Good alerts page on symptoms users feel; bad ones page on causes that may not matter.

**Symptom-based vs. cause-based alerting** — alert on "users see errors" rather than "CPU is 90%."

**Alert fatigue** — desensitization from too many/noisy alerts; the most common reason real incidents get missed.

**Toil** — manual, repetitive, automatable operational work that scales with the system and produces no lasting value. Capped (classically ~50%) and automated down.

**On-call** — the rotation responsible for responding to pages; on-call health (sustainable load, fair rotation, good runbooks) is itself a reliability metric.

**Runbook** — a documented procedure for handling a specific alert or operation, so response doesn't depend on one person's memory.

**Incident** — an unplanned disruption or degradation requiring response, with a lifecycle: detect → triage → mitigate → resolve → learn.

**Mitigate-first** — restore service before diagnosing root cause; users care about being back up, not your investigation.

**MTTR / MTTD** — mean time to recover / to detect.

**Blameless postmortem** — a write-up examining systems and contributing factors, not individual fault.

**Capacity planning** — forecasting demand and provisioning headroom ahead of it.

**Load testing** — deliberately driving synthetic traffic to find limits and validate headroom before real users do.

**Headroom** — the gap between current usage and capacity; your buffer against spikes.

**Designing for failure** — assuming every dependency will fail and building so the system degrades rather than collapses.

**Timeout** — a cap on how long you wait for a dependency, so one slow call doesn't hang everything.

**Retry (with backoff + jitter)** — re-attempting a failed call, spacing attempts out and randomizing, to recover from transient faults without causing a stampede.

**Circuit breaker** — stopping calls to a failing dependency for a cooldown so it can recover and you fail fast instead of piling on.

**Bulkhead** — isolating resources (pools, threads) so one overloaded component can't sink the whole system.

**Graceful degradation** — serving a reduced-but-useful experience when a dependency is down instead of a hard error.

**Idempotency** — designing operations so repeating them is safe, which makes retries and recovery sound.

**Chaos engineering** — deliberately injecting failure in a controlled way to prove resilience and find weaknesses before they find you.

**Disaster recovery (DR)** — the plan and capability to restore after major loss; measured by RPO (data loss tolerance) and RTO (time-to-restore tolerance).

**Tested restore** — actually restoring from a backup on a schedule, because an untested backup is a hope, not a backup.

**Velocity-vs-reliability tradeoff** — the central tension SRE manages; the error budget is the tool that makes it a number instead of a fight.
