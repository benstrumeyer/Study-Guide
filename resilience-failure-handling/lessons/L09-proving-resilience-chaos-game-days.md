# L09 — Proving Resilience: Chaos, Game Days, and Watching the Mechanisms

## Intuition

You shipped timeouts, retries with backoff, a circuit breaker, bulkheads, and a load shedder. Code review approved it. It's been in production for six months and nothing bad has happened. Do you actually know it works?

No. You know it *compiled* and that *nothing has triggered it yet*. Those are different claims. A circuit breaker that has never opened in production has never been tested in production — it's been tested in your head, and in whatever unit test mocked the dependency as down. The gap between "the code path exists" and "the code path executes correctly under real conditions, with real timing, real concurrency, and real operator response" is exactly where resilience mechanisms go to die quietly.

The failure mode isn't dramatic. It's boring: a threshold that's off by an order of magnitude because nobody ran the math with production traffic. A bulkhead sized in a config file that was never load tested. A breaker whose "half-open" probe never actually fires because of a bug in state transition logic that nobody could see without watching it happen. A retry budget that's technically enforced but alerts nobody so it silently doubles load during an outage nobody's aware of. All of these pass code review. All of these pass unit tests. None of them are proven until something breaks — and by definition you don't get to choose when that is, unless you inject the failure yourself.

This lesson is the shift from "I wrote a mechanism, therefore it works" to "I broke something on purpose, watched the mechanism, and have a screenshot proving it fired correctly." That's the entire discipline: chaos engineering supplies the *broke something on purpose* part, game days supply the *organizational rehearsal* part, and resilience-mechanism observability supplies the *watched it and can prove it* part. Skip any one of the three and you're back to assuming.

## What's actually happening

Three distinct practices get bundled under "chaos engineering" and it's worth separating them, because they answer different questions and live at different scales.

**1. Failure injection (the technical mechanism).** This is the actual act of introducing a fault into a running system: killing a process, adding latency to a network call, dropping packets, filling a disk, throttling CPU, returning 500s from a dependency, partitioning a network. Tools: Chaos Monkey / the Netflix Simian Army lineage, Gremlin, Chaos Mesh (Kubernetes-native), AWS Fault Injection Simulator, Toxiproxy (for network-layer faults in lower environments), or hand-rolled scripts that `tc qdisc` in latency or `iptables` a dependency's IP. Failure injection can run continuously in production (chronic, automated, low-blast-radius) or as a single deliberate act during a scheduled exercise.

**2. Game days (the organizational rehearsal).** A game day is a scheduled event where a team deliberately triggers a failure — often in a controlled but real environment — and watches how the *system and the humans* respond. It's failure injection plus people: on-call gets paged (or watches dashboards), the incident process activates, someone narrates what they're seeing, and afterward the team writes down what worked and what didn't. A game day tests your alerting, your runbooks, your dashboards, and your team's muscle memory, not just your code.

**3. Resilience-mechanism observability (the verification layer).** This is what turns "we think the breaker tripped" into "here is the exact timestamp the breaker opened, here is the shed rate that spiked, here is the retry-exhaustion count." Without this, injecting failure just produces a vague "yeah it seemed to recover" — which is not a pass/fail criterion, it's a vibe. You need first-class metrics and dashboards for the mechanisms themselves: breaker state transitions, retry counts and exhaustion, bulkhead queue depth and rejections, shed-request counts, fallback invocation counts. These are usually *not* the metrics teams instrument first — teams instrument the business metrics (checkout success rate, API latency) and treat the resilience mechanisms as invisible plumbing. That's backwards. The plumbing is exactly what you need visibility into, because when the plumbing fails silently, the business metrics degrade with no explanation and no page.

The relationship between these three: failure injection is the stimulus, resilience-mechanism observability is the sensor, and a game day is the scheduled, human-supervised occasion where you apply the stimulus and read the sensor together, on purpose, with people watching and a clear answer at the end: did it work, yes or no.

### The maturity ladder

Most orgs progress through stages, and it's fine to be honest about which stage you're actually at rather than pretending you do continuous chaos when you've never once run a game day:

| Stage | What happens | Failure mode this catches |
|---|---|---|
| 0 — Nothing | Resilience code exists, never exercised | Everything — you're flying blind |
| 1 — Staging fault injection | Kill a dependency in staging, watch manually | Gross bugs: breaker never opens, retries loop forever |
| 2 — Scheduled game day (prod or prod-like) | Team-wide exercise, single scenario, dashboards watched live | Threshold miscalibration, alert gaps, runbook gaps |
| 3 — Automated chronic chaos (prod) | Chaos Monkey-style continuous low-grade fault injection | Regression — new deploys that silently break resilience |
| 4 — Chaos as CI gate | Fault injection required to pass before merge/deploy for critical paths | Prevents shipping resilience regressions in the first place |

You don't need stage 4 to get value. Stage 1 and 2, done rigorously, catch the overwhelming majority of "the breaker doesn't actually work" bugs. Stage 3 is where large, mature orgs (Netflix is the canonical example) live, because at their scale *something* is always failing in production and they want failure to be routine rather than exceptional. Most teams reading this guide should aim for stage 2 as a recurring habit — quarterly or per-major-release — before worrying about stage 3.

### What you're actually trying to falsify

Every game day scenario should be framed as an attempt to falsify a specific claim, not a vague "let's see what happens." Examples of claims worth falsifying:

- "The circuit breaker for the pricing service opens within 5 failed requests and callers see a fallback within 2 seconds of the dependency going fully down."
- "When the recommendations service is unreachable, checkout still completes, just without personalized upsells."
- "Retry storms don't happen — when the payment gateway degrades, our retry budget caps additional load at 20% instead of doubling or tripling it."
- "The bulkhead around the third-party fraud-check call means a hang there doesn't exhaust the thread pool used for checkout itself."
- "When load exceeds capacity, the load shedder rejects the least important requests first (background exports) and 500s are user-visible only after real capacity is gone, not before."

Notice each one is falsifiable — it names a mechanism, a trigger, an expected behavior, and a way to measure it. "Let's inject some chaos and see" is not a plan; it's an invitation to generate incident-shaped noise with no verdict.

## The workflow

Running a real game day, start to finish:

**1. Pick one critical path and one specific mechanism to prove.** Don't try to test five things at once. "What happens if the payment gateway goes down" is a path; "does the circuit breaker in front of it open correctly" is the mechanism you're proving on that path. Resist scope creep — a game day that tries to validate the whole resilience story in one afternoon validates nothing precisely.

**2. Write the hypothesis before you touch anything.** State, in writing, what you expect to happen, with numbers where possible: "Breaker opens after 5 consecutive failures within a 10s window. Callers receive the cached-price fallback within 500ms of the breaker opening. Shed rate stays at zero — this path shouldn't need shedding, only breaking." This is your pass/fail bar, decided *before* you have any incentive to move the goalposts because the real behavior looked "close enough."

**3. Confirm the blast radius and the abort button before you start.** Decide: staging or production? If production, what's the smallest population you can target (a canary, a single AZ, a percentage of traffic, an internal-only account)? Who has the authority and the literal access to stop the experiment immediately, and how long does that take? If you can't answer "how do I turn this off in under 60 seconds," you're not ready to start it. This is non-negotiable — the whole point of a controlled exercise is that it stays controlled.

**4. Instrument first, inject second.** Before triggering anything, confirm the dashboard panel you'll be reading during the exercise is live and showing real data right now — breaker state, retry count, shed count, error rate, latency. If you can't see the mechanism's current (healthy) state clearly, you won't be able to tell when it changes. This step alone catches a shocking number of "we thought we had a breaker-state metric, turns out it was never wired up" bugs, entirely without injecting any failure at all.

**5. Announce, then inject.** Post in the incident/game-day channel that the exercise is starting, what's being injected, and the expected duration. Then trigger the fault: kill the process, add the latency, black-hole the dependency's DNS, whatever the scenario calls for. Use a real tool (Gremlin, Chaos Mesh, Toxiproxy, a scripted `iptables` rule) rather than something improvised and hard to reverse.

**6. Watch the mechanism, not just the symptom.** This is the step teams skip. It's easy to watch checkout-success-rate and declare victory when it doesn't crater. But that doesn't tell you the breaker did its job — it might mean the dependency call was fast-timing-out and retries happened to mask it, which is a *different* and possibly worse story (it means you're one retry-budget bug away from a retry storm). Watch the breaker-state panel transition CLOSED → OPEN. Watch the retry-exhaustion counter. Watch the shed-rate panel. These are the actual proof.

**7. Let it run long enough to see recovery, not just onset.** A breaker opening is half the story. Stop the fault injection and confirm the breaker's half-open probe correctly detects recovery and transitions back to CLOSED without a thundering herd of pent-up traffic slamming the now-healthy dependency. This is one of the most common real bugs: everything downstream queued up while the breaker was open, and the moment it closes, they all fire at once and re-trip it. If you don't test the recovery leg, you haven't tested the breaker — you've tested half of it.

**8. Score it against the hypothesis, not against vibes.** Go back to the written pass/fail bar from step 2. Did the breaker open within the stated window? Did the fallback latency stay under budget? Was the shed rate what you expected? Write down actual numbers, not "seemed fine."

**9. Debrief blameless, log every gap, and open tickets immediately.** The most common outcome of a first game day is finding 2-4 real gaps: a metric that didn't exist, a threshold that was miscalibrated, an alert that never fired, a runbook step that referenced a dashboard that had been renamed. This is success — that's the entire value of the exercise. A game day with zero findings either means you tested something trivial or you didn't look closely enough.

**10. Schedule the next one.** A resilience mechanism proven once, six months ago, is trending back toward "unverified" the moment code around it changes. Recurrence — quarterly at minimum for genuinely critical paths — is what keeps this from becoming a one-time compliance exercise.

## Produce the artifact

**A game-day script for one critical path.** Below is a filled-in real example (payment gateway circuit breaker in a checkout flow) followed by a blank template.

```markdown
# Game Day: Payment Gateway Circuit Breaker

## Scenario
Path under test:      Checkout → Payment Service → Stripe API
Failure injected:      Simulate Stripe API returning 503s for 100% of
                        requests, using Toxiproxy in front of the Stripe
                        SDK endpoint in staging (mirrored prod config).
Injection method:      toxiproxy-cli toxic add stripe_proxy \
                          --type timeout --attributes timeout=0 \
                          --toxicity 1.0
Duration:               8 minutes fault-on, then remove toxic and observe
                        3 minutes recovery.
Blast radius:           Staging only, this run. (Prod exercise scheduled
                        as a follow-up, canary 5% of EU traffic, after
                        this run passes.)
Abort:                  toxiproxy-cli toxic remove stripe_proxy — takes
                        effect in <2s. Owner: @ben, on call in channel.

## Mechanism expected to fire
Circuit breaker (resilience4j) wrapping PaymentClient.charge():
  - failureRateThreshold: 50%
  - slidingWindowSize: 10 calls
  - waitDurationInOpenState: 30s
  - permittedCallsInHalfOpenState: 3

Expected sequence:
  1. First 5 of 10 calls in window fail -> failure rate hits 50%
  2. Breaker transitions CLOSED -> OPEN
  3. Subsequent calls short-circuit immediately (no Stripe call attempted)
  4. Checkout falls back to "payment pending, we'll email you" flow
     (fail-safe: no charge attempted, order held, not silently dropped)
  5. After 30s, breaker transitions OPEN -> HALF_OPEN, allows 3 probes
  6. Once toxic is removed, probes succeed -> HALF_OPEN -> CLOSED

## Dashboard panel that proves it fired
Grafana: "Payment Resilience" dashboard, panels:
  - `payment_breaker_state` (gauge, 0=closed/1=open/2=half_open)
       -> must show 0 -> 1 transition within 10 calls of fault onset
  - `payment_breaker_calls_not_permitted_total` (counter)
       -> must start incrementing the instant breaker opens
  - `payment_fallback_invocations_total` (counter)
       -> must match calls_not_permitted count (every short-circuit
          hits the fallback, none silently swallowed)
  - `payment_client_call_duration_seconds` (histogram, p99)
       -> during OPEN state, p99 should drop to ~0ms (fast-fail,
          not hanging on the 30s injected timeout)
  - `payment_breaker_state` again for the OPEN -> HALF_OPEN -> CLOSED
       recovery leg, watched after toxic removal

## Pass / fail criteria
PASS requires ALL of:
  [ ] Breaker opens within 10 calls of fault onset (not 50, not never)
  [ ] p99 call duration during OPEN state < 100ms (proves fast-fail,
      not just "eventually times out")
  [ ] Zero orders silently lost — fallback invocation count equals
      calls_not_permitted count, exactly
  [ ] No PagerDuty page fires for "checkout down" — only a lower-severity
      "degraded: payment fallback active" alert (proves this is a known,
      handled degradation, not an incident)
  [ ] Breaker returns to CLOSED within 60s of dependency recovery,
      with no more than 3 probe calls before full recovery (proves
      half-open isn't thundering-herding Stripe)

FAIL if any of:
  - Breaker never opens (falls back to raw timeouts instead)
  - Checkout silently drops the order instead of using the fallback
  - Breaker flaps (OPEN -> HALF_OPEN -> OPEN repeatedly without
    stabilizing once the dependency is healthy again)
  - No dashboard signal exists to distinguish "breaker open" from
    "everything is just slow" (observability gap, counts as a fail
    even if behavior is technically correct)

## Result (fill in after running)
Date run:
Outcome: PASS / FAIL / PARTIAL
Findings:
Follow-up tickets:
```

The blank template to reuse per critical path:

```markdown
# Game Day: <critical path name>

## Scenario
Path under test:
Failure injected:
Injection method:      (exact command/tool)
Duration:
Blast radius:          (env, % traffic, population)
Abort:                  (exact command, time-to-effect, owner)

## Mechanism expected to fire
(breaker / retry / bulkhead / shed / fallback — name it, name its config)
Expected sequence:
  1.
  2.
  3.

## Dashboard panel that proves it fired
(exact metric names, panel names, expected transition/values)

## Pass / fail criteria
PASS requires ALL of:
  [ ]
  [ ]
FAIL if any of:
  -
  -

## Result (fill in after running)
Date run:
Outcome:
Findings:
Follow-up tickets:
```

The discipline that makes this an artifact rather than a wish list: every line names something *checkable*, not something aspirational. "Should probably fail over gracefully" is not in this document anywhere. "p99 call duration during OPEN state < 100ms, measured via `payment_client_call_duration_seconds`" is.

## Pitfalls

**Testing only in staging, forever.** Staging traffic patterns, data volumes, and concurrency almost never match production. A breaker threshold tuned against staging's trickle of synthetic traffic can be wildly wrong for production's real concurrency. Staging game days are a necessary first pass, not a substitute for eventually running the same exercise against real (even if canaried/limited) production traffic.

**No abort plan, or an abort plan nobody tested.** "We can just redeploy" is not an abort plan if redeploy takes 12 minutes and the fault is actively causing customer harm. The abort mechanism needs its own dry run before the actual exercise.

**Watching business metrics instead of mechanism metrics.** Checkout-success-rate staying flat during an outage doesn't prove the breaker worked — it might mean retries are quietly masking the failure while burning 3x the normal call volume against an already-struggling dependency. Without breaker-state and retry-count panels, you can't tell the difference between "resilient" and "about to fall over."

**Chaos as spectacle instead of falsification.** Running Chaos Monkey because it's a well-known practice, without a written hypothesis or pass/fail bar, produces incident-shaped noise and a lot of Slack messages, but no verdict anyone can point to later. Every exercise needs the "what claim are we falsifying" framing from the workflow section, or it's theater.

**Skipping the recovery leg.** Teams reliably stop watching the moment the breaker opens, declare success, and never check the OPEN → HALF_OPEN → CLOSED transition. The thundering-herd-on-recovery bug is common and only shows up if you watch that leg.

**Running it once and calling it "proven" forever.** A breaker verified against last quarter's code is not verified against this quarter's code. Someone can "simplify" the retry logic in a refactor and silently remove the jitter, and nothing will catch it until the next real outage — unless the game day recurs, or better, unless the fault injection is wired into CI for that critical path (stage 4 on the maturity ladder).

**No blameless framing, so findings get hidden.** If the debrief turns into "who configured this threshold wrong," the next game day gets fewer honest observations and more defensive silence. The finding that the breaker was misconfigured is exactly what the exercise is for — treat it as the win, not the incident.

**Injecting failure at a layer that doesn't match real failure modes.** Killing a process is a different failure shape than a slow, degrading dependency that returns 200s at 8-second latency. Circuit breakers tuned only against hard-down dependencies can completely miss slow-and-technically-alive dependencies, which are the more common and more dangerous real-world case. Vary the failure shape across exercises: hard down, slow, partial (some requests fail, some succeed), and flapping.

**No one owns the follow-up tickets.** A debrief that produces findings but no assigned, tracked tickets is a documented gap that will still be a gap at the next game day. The artifact's "Follow-up tickets" line isn't optional decoration.

## Terms used

- **Chaos engineering** — the discipline of deliberately injecting failure into a system to build confidence it can withstand turbulent conditions, rather than assuming it can.
- **Failure injection** — the technical act of introducing a specific fault (latency, error, crash, partition) into a running system, manually or via tooling.
- **Game day** — a scheduled, team-supervised exercise where a specific failure is injected and the system's and team's response is observed and scored against a hypothesis.
- **Blast radius** — the scope of what can be affected by an experiment (percentage of traffic, environment, user population); should be the smallest scope that still produces a meaningful signal.
- **Resilience-mechanism observability** — dashboards and metrics for the resilience mechanisms themselves (breaker state, retry count, shed rate, bulkhead rejections), distinct from business-level metrics.
- **Breaker state transition** — the CLOSED → OPEN → HALF_OPEN → CLOSED lifecycle of a circuit breaker; each transition should be independently visible and measurable.
- **Retry exhaustion** — the event where a caller has used up its full retry budget without success and must surface the failure (or fall back) rather than retry again.
- **Shed rate** — the rate at which a load shedder is actively rejecting requests to protect system capacity; a non-zero shed rate under normal load is itself a signal worth alerting on.
- **Thundering herd (on recovery)** — the failure mode where traffic that queued up or backed off during an outage all arrives simultaneously the instant the dependency recovers, potentially re-triggering the outage.
- **Hypothesis (in a game day)** — a specific, falsifiable, written claim about expected system behavior, stated before the exercise runs, that the exercise either confirms or refutes.
- **Chronic chaos** — continuous, low-grade, automated failure injection running in production as a standing practice (as opposed to a one-off scheduled game day).
- **Blameless debrief** — a post-exercise or post-incident review focused on system and process gaps rather than individual fault, structured to surface honest findings.

## Going deeper

- Netflix's Chaos Monkey and the broader Simian Army are the canonical origin of production chaos engineering — worth reading the original engineering blog posts for the reasoning, not just the tool list.
- The *Principles of Chaos Engineering* (principlesofchaos.org) is a short, widely-cited manifesto worth reading end to end; it frames chaos engineering as an experimental discipline with hypotheses, not a testing checklist.
- *Chaos Engineering* (Rosenthal & Jones, O'Reilly) goes deep on running game days at organizational scale, including how to get buy-in from teams who are (reasonably) nervous about deliberately breaking production.
- Gremlin's game-day playbooks and Chaos Mesh's documentation (Kubernetes-native fault injection) are good concrete references for the tooling side of step 5 in the workflow above.
- For the observability side specifically, look at how resilience4j, Polly (.NET), and Hystrix (legacy but influential) expose breaker-state and retry metrics natively — most modern breaker libraries ship Micrometer/Prometheus integration out of the box; the gap is almost always that teams don't wire the dashboard, not that the metric doesn't exist.
- Cross-reference [[../incident-response/_index]] for how a game day's findings feed into incident-response readiness, and [[../slos-and-alerting/_index]] for how shed-rate and breaker-state metrics should factor into your SLO burn-rate alerting, not just dashboards nobody watches until an exercise forces them to.
- See sibling lessons L05 (circuit breakers), L06 (bulkheads), L07 (backpressure/shedding), and L08 (fail-safe vs fail-open) for the mechanisms this lesson's game-day script is designed to prove — this lesson is the verification layer sitting on top of all four.
- L10 (next) takes this from "one team runs game days" to "the org requires it" — the organizational-standard version of the same discipline.
