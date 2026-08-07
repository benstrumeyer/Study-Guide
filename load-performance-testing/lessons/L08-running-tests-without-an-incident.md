# L08 — Running Load Tests Without Causing an Incident

## Intuition

Here's the sentence nobody says out loud in the planning meeting: a stress test is a self-inflicted incident, on purpose, with a stopwatch running. That's not a metaphor — L05 taught you to ramp load until something breaks, and L07 taught you to prove degradation is graceful instead of catastrophic. Both of those require *actually reaching the breaking point*. You are, by design, going to overload something. The only question is whether "something" is the isolated system you meant to overload, or the shared database three hops away that six other teams also depend on, at 2pm on a Tuesday, with no one told in advance.

Teams that get burned by this usually don't get burned by the load test finding a bug. They get burned by the load test working exactly as intended — finding the knee, proving the system falls off a cliff past it — except the cliff turned out to be a shared connection pool, a shared cache, or a shared message broker that three unrelated services also needed at that exact moment. The load test was correct. The blast radius was wrong. Now there's a real incident, a real page to the real on-call, and a Slack thread starting with "is anyone else seeing 500s on checkout" from a team that has never heard of your test plan.

The fix isn't "be more careful" as a vibe. It's four concrete disciplines, each of which closes one specific way this goes wrong: pick an environment where the blast radius is contained by construction (not by hope); make sure that environment is close enough to production that a passing result actually means something (staging parity); explicitly scope and cap what the test is allowed to touch (blast-radius control); and when you do need production-grade signal, run it as a scheduled, announced, reversible event with a designated human holding a kill switch (a game day), not a script someone ran from their laptop because staging "wasn't behaving like prod anyway."

This lesson is the seatbelt lesson. Everything in L01–L07 taught you how to ask a real question and get a real answer under real pressure. This lesson is about surviving the asking.

## What's actually happening

**A load test is deliberately induced failure — treat the request like a change request, not a script run.** Every other type of testing in your CI pipeline is designed to *not* affect anything outside itself: unit tests run in an isolated process, integration tests run against ephemeral containers, even most E2E tests target a disposable environment. A load test — especially a stress test per L05, or a soak test per L06 — is explicitly designed to consume real resources (CPU, connections, memory, queue depth) up to and past the point of failure. That's not a side effect; that's the entire value of the exercise. Which means the standard "just run the tool" mental model is wrong from the first step. The right mental model is: this is a controlled experiment that will consume shared resources and may cause visible failures, and it needs the same rigor as a production change — a plan, a reviewer, a rollback path, and someone accountable while it runs.

**Blast radius is not "which environment" — it's "which resources are shared with something that matters."** This is the single most common mistake, and it survives even when teams *think* they've solved it by "running it in staging." The mistake: environment name is not the same thing as resource isolation. A "staging" environment that shares a Postgres RDS instance, a Redis cluster, a Kafka broker, or a rate-limited third-party API (Stripe, Twilio, SendGrid) with production, or with five other teams' staging environments, is not isolated — it's a shared blast radius wearing a staging label. Ask the concrete question for every dependency in the request path: *if I saturate this resource, who else notices?*

| Resource type | Isolated example | Shared-and-dangerous example |
|---|---|---|
| Compute (app servers) | Dedicated staging ASG/pod pool, scaled independently | Prod-adjacent pods on a shared node pool with prod, subject to the same noisy-neighbor CPU steal |
| Database | Dedicated staging RDS/Cloud SQL instance with its own connection limit | A "staging" schema on the same physical Postgres instance as prod, same `max_connections` ceiling |
| Cache | Dedicated Redis instance | Shared Redis cluster where a stress test evicts prod's hot keys via LRU pressure |
| Message queue / broker | Dedicated Kafka topic + dedicated consumer group, isolated partitions | Shared broker where your synthetic backlog delays prod consumer lag past its SLO |
| Third-party API | Sandbox/test API key with its own rate limit (Stripe test mode, Twilio test creds) | Same production API key and rate limit bucket as live traffic — you can trip prod's actual rate limiter |
| DNS / load balancer | Dedicated test hostname behind a test target group | Same production ALB target group, same health-check pool, same connection draining budget |

The artifact in this lesson (below) exists specifically to force this table to get filled in, per-dependency, before anyone presses start — because "it's staging" is not an answer to "is this isolated," and everyone who's been burned by this learned it the hard way exactly once.

**Staging parity is the tension that makes environment choice hard, not easy.** The safest environment (fully isolated, synthetic, disposable) is also the least representative one. A staging environment sized at 1/10th of prod, seeded with 1,000 rows instead of 100 million, running on t3.medium instead of the m5.4xlarge fleet prod runs on, will produce a knee (L05) at a load level that means nothing — you'll find *a* bottleneck, but it may be the staging environment's own undersized database, not anything that will ever be true of production. This is the staging-parity trap: an environment safe enough to hammer freely is often unsafe to trust the results of.

What actually needs to match, roughly in order of how much it distorts results when it doesn't:

1. **Data volume and shape.** Query planners choose different execution plans at 10K rows vs. 100M rows — an index that's unused at small scale gets hit hard at real scale, and a seq scan that's invisible at small scale becomes the bottleneck at real scale (see `../query-optimization/_index.md`). A load test against a thin staging dataset routinely finds the wrong knee entirely.
2. **Instance sizing and topology.** Same instance types, same replica count, same autoscaling policy as prod — or the ramped-load knee you find (L05) is the knee of a differently-shaped system.
3. **Network topology.** Same number of hops, same cross-AZ or cross-region latency if prod has it. A staging stack collapsed into one AZ will show artificially low latency baselines.
4. **Config parity.** Connection pool sizes, timeout values, circuit breaker thresholds, rate limits — these are exactly the knobs L07's backpressure mechanisms depend on. Test them misconfigured and you'll "prove" backpressure works when it's actually just never engaging, or "prove" it fails when it's mistuned for a config prod doesn't run.
5. **Dependency behavior.** If prod calls a real payment gateway with real latency variance and staging calls a mock that always returns in 5ms, your test never exercises the actual tail-latency source.

None of this means "always test in production." It means: know exactly which gaps exist between your test environment and production, and discount your results by exactly those gaps — out loud, in the report, not silently.

**The environment ladder — pick the lowest rung that still answers the question.** Four real options, ordered from safest/least-representative to riskiest/most-representative:

| Rung | What it is | Blast radius | Parity | When it's the right call |
|---|---|---|---|---|
| **Dedicated performance environment** | A standing environment sized and configured to match prod, fully isolated dependencies, seeded with realistic (anonymized/synthetic) data volume | None outside itself — this is the whole point of building it | High, if maintained | The default for any recurring load/stress/soak test; the investment pays for itself after 2-3 uses |
| **Shadow / mirrored traffic against a prod-parity replica** | Prod traffic duplicated (shadowed) onto a replica stack that mirrors prod exactly, results observed without affecting real users | None — replica absorbs it, real traffic untouched | Very high (it's a live mirror) | Validating a change against real traffic shape before it's trusted to run live; expensive to build and keep in sync |
| **Canary / percentage-of-production** | A small, real slice of production traffic (1-5%) routed to the path under test, everyone else on the known-good path | Contained to the canary slice, but it IS production — real users, real data, real consequences if it goes wrong | Perfect by definition — it's not a simulation | Final validation step before a capacity-relevant change goes to 100%, always paired with a fast rollback |
| **Production game day** | A scheduled, announced, live production exercise — deliberately inducing load or failure conditions against the real system, with a coordinating team, kill switch, and rollback plan (see below) | Full production blast radius, accepted deliberately and prepared for | Perfect — it IS production | Validating capacity assumptions or failure recovery that literally cannot be proven any other way (e.g., "does autoscaling actually engage fast enough on the real ASG with real cold-start times") |

Most load and stress tests belong on rung one. Rung four — the game day — is reserved for the small set of questions where no lower rung can give you a trustworthy answer, and it's always run with more ceremony than any of the others, which is the next section.

**Blast-radius control is an explicit, written scope — not a hope that things stay contained.** Concretely, before any test that touches a shared or production-adjacent environment, the request needs to answer, in writing:

- **What's in scope** — the specific service(s), endpoint(s), and dependency chain being tested.
- **What's explicitly out of scope** — named systems that must NOT be touched even indirectly (e.g., "do not exceed 50 req/s against the shared Stripe test account, it's rate-limited and shared with three other teams' CI").
- **The ceiling** — a hard cap on load (max req/s, max concurrent connections, max duration) that the test tooling itself enforces, not just a target the operator intends to stop at manually.
- **The kill switch** — a specific, tested, sub-minute mechanism to halt load generation immediately. Not "I'll Ctrl+C the script" — a real mechanism: a feature flag the on-call can flip, a load-generator API you can POST a stop command to, an orchestrator job you can kill from a runbook without needing the original operator's laptop.
- **Notification** — who is told the test is happening, when, and how they're told it's over. At minimum: the on-call for every service in the dependency chain, and the on-call for every shared resource identified in the blast-radius table above.

**A game day is the highest-ceremony rung, and the ceremony is the point.** A production game day (sometimes "GameDay," borrowed from AWS's internal practice, also related to chaos engineering per `../sre-reliability-engineering/_index.md`) is a scheduled exercise where a team deliberately induces load or failure conditions against production, with the explicit goal of validating that monitoring, alerting, on-call response, and automated remediation all actually work — not in theory, but against a real, timed, adversarial event. The things that make a game day different from "someone stress-testing prod":

- **It's scheduled and announced**, typically days in advance, to every team whose systems are in the blast radius — not sprung on anyone.
- **It has a designated incident commander for the exercise itself**, separate from whoever is running the load generator, whose only job is to watch overall system health and call the abort.
- **It has explicit go/no-go criteria agreed before it starts** — what does "this game day succeeded" mean, and separately, what does "abort now" mean.
- **It has a rollback/recovery plan written down before load starts**, not improvised after something breaks.
- **It treats "we had to abort" as a valid, useful outcome**, not a failure of the exercise — an abort that trips real alerts and pages the real on-call is often the most valuable data the game day produces, because it proves the alerting path works.

## The workflow

1. **Classify the test against the environment ladder.** Given the hypothesis from L01 and the test type from L01's taxonomy, does answering it require prod-level parity, or will a dedicated performance environment do? Default to the dedicated environment; only escalate up the ladder if you can name the specific thing a lower rung cannot prove.

2. **Fill in the blast-radius table for every dependency in the request path.** For each one: isolated or shared, and if shared, who else is affected and how would they know. This is the artifact below — do this in writing, not from memory, because the dependency you forget is the one that gets paged.

3. **Check staging parity against the five factors** (data volume, sizing, network topology, config, dependency behavior) and write down every gap. If a gap is large enough to invalidate the result, either close it before testing or explicitly discount the result in the report — don't silently report staging numbers as if they transfer.

4. **Set the hard ceiling in the tool, not in your head.** Configure the load generator's own rate cap, VU cap, and duration cap to match the blast-radius scope from step 2. If the test tool is capable of generating more load than the scope allows, that headroom is a bug waiting to happen the day someone fat-fingers a config.

5. **Wire and test the kill switch before load starts.** Not "we have a kill switch" — actually trigger it once against a small test run and confirm load stops within your target window (sub-minute, ideally sub-15-seconds). A kill switch that's never been fired is a hypothesis, not a safety mechanism.

6. **Notify every on-call in the blast radius, with a start time, an expected duration, and how to reach the test operator.** Use the same channel your org uses for planned maintenance windows. Silence here is the single most common cause of "why didn't anyone tell us" postmortems.

7. **Run with a live observer separate from the load generator operator**, watching aggregate system health (error rates, saturation, alerting) across the whole blast radius, not just the target service — this is the person with authority to call the abort.

8. **Define abort criteria before starting, and honor them without renegotiating live.** E.g., "abort immediately if error rate on any in-scope OR adjacent service exceeds 5%, or if any out-of-scope system shows elevated latency." Write it down; don't decide in the moment whether "5.2%, but it's probably fine" counts.

9. **After the test — planned or aborted — send the all-clear to the same notification list**, with a one-line result summary. The people you paged deserve to know it's over and what happened, even (especially) if you aborted.

## Produce the artifact

Build a **load-test safety runbook** — the document a reviewer signs off on before any test touching a shared or production-adjacent environment gets to run. This is not the test plan (traffic shape, tool, hypothesis — that's L01/L04); this is specifically the safety layer that sits on top of it.

---

### Load Test Safety Runbook

**Test name:** `checkout-service-stress-2026-07-14`
**Linked hypothesis (from L01 artifact):** "The order-service API sustains 250 req/s of realistic checkout-mix traffic... [ramped past this to find the knee per L05]"
**Environment rung (per ladder above):** Dedicated performance environment / Canary / Production game day — *(pick one, justify if above rung 1)*
**Scheduled window:** 2026-07-14, 14:00–15:30 UTC (low-traffic window, confirmed against real traffic calendar)
**Test operator:** _______  **Exercise incident commander (if game day):** _______

**1. Blast-radius table**

| Dependency | Isolated or shared? | If shared, who else is affected | Owner notified? |
|---|---|---|---|
| order-service app pods | Isolated (dedicated perf env ASG) | — | N/A |
| Postgres (orders DB) | Shared with staging-wide pool, `max_connections=200` | Any team using shared staging Postgres | ☐ Yes — #platform-db |
| Redis (session cache) | Isolated (dedicated perf-env instance) | — | N/A |
| Stripe test API | Shared test-mode key across 4 teams, rate-limited | Payments team, QA team | ☐ Yes — #payments |
| Shared ALB target group | Shared with checkout-frontend staging | Frontend team | ☐ Yes — #frontend-oncall |

**2. Staging parity gaps and discounting**

| Factor | Matches prod? | Gap and its expected effect on results |
|---|---|---|
| Data volume | No — 2M rows vs. prod's 80M | Query plans may differ; discount any DB-bound knee finding by re-verifying against EXPLAIN ANALYZE at prod scale |
| Instance sizing | Yes — same instance types, same count | — |
| Network topology | Yes — same AZ spread | — |
| Config (pool sizes, timeouts) | Yes — synced from prod config repo this morning | — |
| Dependency behavior | Partial — Stripe test mode has flat 40ms latency vs. prod's p99 300ms | Tail-latency findings involving payment calls are NOT trustworthy; treat as directional only |

**3. Hard ceilings (enforced in tooling config, not memory)**

- Max ramp target: 2,000 req/s (k6 `stages` capped, not open-ended)
- Max duration: 90 minutes wall clock, auto-terminate
- Max VUs: 1,500
- Explicit exclusion: do not exceed 20 req/s against Stripe test endpoint (shared rate limit budget)

**4. Kill switch**

- Mechanism: `k6 run` process managed by orchestrator job `perf-runner-7`; abort via `POST /jobs/perf-runner-7/stop` (Slack `/perf-stop checkout-service-stress-2026-07-14` also wired)
- Tested prior to run: ☐ Yes, confirmed load reached zero within 12 seconds of stop command
- Who can pull it: test operator, exercise IC, any on-call in the notified list above

**5. On-call notification**

- Notified: order-service on-call, #platform-db, #payments, #frontend-oncall
- Notification sent: 48 hours prior + 15-minute reminder before start
- Channel: #eng-planned-maintenance, cross-posted to each team's on-call channel
- All-clear owner: test operator, posted to the same channels within 10 minutes of test end/abort

**6. Abort criteria (agreed before start, not renegotiated live)**

- Error rate > 5% on any in-scope OR adjacent service, sustained > 30 seconds
- Any out-of-scope dependency (per blast-radius table) shows degraded latency or errors
- Kill switch triggered manually by IC or any notified on-call, no justification required in the moment

**7. Rollback / recovery plan**

- Load generator stop is the primary rollback (system should recover once load ceases — this is itself part of what the test validates, per L07)
- If a deploy or feature flag was toggled to enable the test path, name the exact revert step: `feature-flag: checkout-stress-mode → OFF`
- Recovery confirmation: on-call confirms error rate and latency back to baseline before all-clear is sent

---

Keep this as a template in your team's runbook repo or wiki, one filled-in copy per test that touches anything above rung 1 on the environment ladder. A dedicated-performance-environment test still benefits from a lightweight version (sections 3, 4, 6 at minimum) — the kill switch and abort criteria are cheap insurance even when the blast radius is small.

## Pitfalls

- **"It's staging, so it's safe."** Staging is a name, not a property. The blast-radius table is the actual safety check; run it every time, especially against environments you've used dozens of times without incident — shared dependencies get added quietly over time.
- **No kill switch, or an untested one.** "I'll just Ctrl+C it" fails the moment the operator's laptop sleeps, the SSH session drops, or the load generator is running as a distributed cluster the operator can't reach from one terminal. Test the actual stop mechanism before you need it under pressure.
- **Silent escalation past the planned ceiling.** A ramped stress test (L05) is *designed* to keep increasing load — the exact scenario where "just a little further to find the knee" quietly blows past the ceiling that was supposed to protect a shared dependency. The tool-enforced cap (not operator discipline) is what actually holds the line.
- **Treating notification as a courtesy instead of a dependency.** Skipping it because "it's probably fine" removes the fastest signal you have if something goes wrong: a human who already knows this is a test, not an incident, and can help diagnose in seconds instead of paging a full incident-response process (`../incident-response/_index.md`) for something that was expected.
- **Reporting staging results as if they transfer to prod capacity planning, without stating the parity gaps.** The knee you found at 2,000 req/s against a 2M-row staging DB is not "the system's capacity" — it's "the staging environment's capacity," and conflating the two produces a capacity plan (L10) built on a number that was never really about production.
- **Running the highest-ceremony rung (a live game day) for a question a dedicated performance environment could have answered.** Game days cost real coordination overhead and real risk; reserve them for the specific, named class of question — "does the real autoscaling policy actually engage in time" — that literally cannot be answered any lower on the ladder.
- **Treating an abort as a failed test.** A test that got aborted because it correctly tripped a real alert, and the real on-call correctly responded, produced valuable data about your monitoring and response path. Recording it as "the test failed" instead of "the test succeeded at a different, also-useful question" discourages the caution that made the abort possible in the first place.
- **No designated observer separate from the operator.** The person running the load generator is watching the load generator's own dashboard — throughput, VUs, response codes for the target service. They are structurally not watching whether a shared cache three services away just started evicting. Someone else has to be watching the wider blast radius.

## Terms used

- **Blast radius** — the full set of systems, shared resources, and teams that could be affected by a test, beyond just the system nominally under test.
- **Staging parity** — the degree to which a test environment's data volume, sizing, network topology, config, and dependency behavior match production closely enough that test results transfer.
- **Environment ladder** — the ordering of test environments from safest/least-representative (dedicated performance environment) to riskiest/most-representative (production game day), used to pick the lowest rung that still answers the hypothesis.
- **Kill switch** — a specific, pre-tested mechanism to halt load generation immediately, independent of the original operator's continued availability.
- **Ceiling (hard cap)** — a maximum load, connection count, or duration enforced by the test tooling itself, not just intended by the operator.
- **Abort criteria** — conditions, defined before a test starts, under which the test is stopped regardless of how close it is to completion.
- **Canary / percentage-of-production test** — routing a small, real slice of production traffic through the path under test, as a final validation step short of full production exposure.
- **Production game day** — a scheduled, announced, live-production exercise that deliberately induces load or failure conditions to validate monitoring, alerting, and response, with a designated incident commander and rollback plan.
- **Shadow / mirrored traffic** — real production traffic duplicated onto a parity replica so results can be observed without affecting real users.
- **Notification list** — the set of on-call owners for every system identified in the blast-radius table, informed before, and given an all-clear after, a test runs.

## Going deeper

- L05's ramped-load methodology is exactly the technique this lesson exists to contain — the knee you're hunting is a real overload event, and this lesson is what keeps that overload from spilling past its intended scope.
- L06 covers soak and spike dynamics; both extend the *duration* or *suddenness* of the blast radius exposure described here, which is why soak tests especially need the ceiling and kill-switch discipline enforced for hours, not minutes.
- L07's backpressure and graceful-degradation proof is often exactly the thing a canary or game-day rung (this lesson's environment ladder) exists to validate for real, since synthetic environments can't always reproduce the shared-resource contention that triggers real backpressure.
- L09 covers what happens once safe execution is routine — turning individual safety-gated runs into a continuously scheduled CI practice, which raises the stakes on ceilings and kill switches being automatic rather than manual.
- L10 covers the org-wide program that standardizes this runbook, the notification process, and environment ownership across every team, so blast-radius discipline isn't reinvented per test.
- Cross-cutting: `../sre-reliability-engineering/_index.md` for the game-day/chaos-engineering practice this lesson borrows ceremony from; `../incident-response/_index.md` for how abort criteria and on-call notification map onto your actual incident process; `../slos-and-alerting/_index.md` for why a game day's success criteria should be "did our alerts fire correctly," not just "did the system survive"; `../testing-in-ci/_index.md` for where safety gating fits once tests move into automated pipelines (L09).
