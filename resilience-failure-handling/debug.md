# Resilience & Failure Handling: Debugging at Staff Level

> Debugging resilience is debugging the machinery that's supposed to handle failure — the breaker that didn't trip, the retry that made things worse, the fallback that failed silently. The failures here are second-order: not "the dependency broke" but "our response to the dependency breaking broke," which is why they hide in exactly the code paths that only run when something else is already on fire.

The cruel irony of this domain is that the bugs live in the failure-handling code, and the failure-handling code only executes when there's already a failure. Your happy path is exercised millions of times a day; your degraded path runs during the worst ten minutes of the quarter, often for the first time in production. So the characteristic resilience bug is not a logic error you can reproduce at your desk — it's a mechanism that was configured from a guess, never triggered, and is now doing precisely the wrong thing while the real dependency failure that revealed it draws all the attention. Staff-level debugging here is mostly about *separating the two*: which part of what you're seeing is the underlying fault, and which part is your resilience machinery amplifying or masking it.

## How this layer fails

The failure modes of resilience machinery have their own taxonomy, distinct from the dependency failures they're meant to handle:

- **The retry storm (self-inflicted amplification).** A dependency has a brief blip; every client retries; the retries land in lockstep (no jitter, [L04](./lessons/L04-retries-backoff-jitter.md)); the synchronized retry wave is now larger than the original traffic and keeps the dependency down long after the blip would have passed. The system's own recovery mechanism has become the outage. Signature: dependency load *increases* right when it starts failing, and each recovery attempt gets crushed by the next retry wave.

- **The breaker that never trips.** Threshold copied from a different dependency, or set above the failure rate a real outage produces, or measured over a window so large the outage ends before enough samples accumulate. The breaker exists, the code runs, and it sails straight through the outage providing zero containment while every caller pays full timeout+retry cost. Signature: cascading resource exhaustion despite a breaker being "in place."

- **The breaker that flaps.** Cooldown shorter than the dependency's real recovery time, so every half-open probe hits a dependency that isn't back yet, reopens, and restarts — oscillating open→half-open→open, adding latency variance and never giving the dependency the uninterrupted window it needed. Signature: breaker state gauge sawtoothing many times a minute.

- **The non-idempotent retry (silent corruption).** A retry fires on a write that wasn't safe to repeat ([L03](./lessons/L03-idempotency-repetition-safe.md)) — the first attempt actually succeeded but the *response* was lost to a timeout, so the retry double-charges, double-ships, or double-inserts. No error is thrown. The damage is data, discovered days later in a reconciliation report. Signature: duplicate side effects with no corresponding error in the logs.

- **The deadline that doesn't propagate.** The top-level caller times out at 3 seconds and gives up, but a downstream service started its own fresh 30-second timeout and keeps working on a request nobody is waiting for anymore ([L02](./lessons/L02-timeouts-deadline-propagation.md)) — burning capacity on orphaned work, sometimes committing writes for a request the user already saw fail. Signature: downstream work completing for requests the frontend already errored.

- **The thundering herd on recovery.** The dependency comes back, or the breaker closes, and all the backed-up traffic hits at once — the concurrent burst equivalent to normal traffic slams a just-recovered dependency with less headroom than usual and knocks it straight back down. Signature: a clean recovery immediately followed by a second, sharper outage.

- **The fallback that failed silently.** The breaker opened correctly and handed off to a fallback that itself was broken — the "cached inventory" was empty, the "default value" was `null`, the degraded path threw an exception nobody caught. The resilience mechanism worked; the thing it fell back *to* didn't, and because it's the cold path, nobody tested it. Signature: users see errors *even though* the breaker is open and "handling" it.

- **Shared-fate resource exhaustion (missing bulkhead).** One slow dependency fills a connection or thread pool that's shared with unrelated calls ([L06](./lessons/L06-bulkheads-blast-radius.md)), so a failure in a non-critical dependency starves a critical one through a resource they had no business sharing. Signature: an outage in feature A takes down unrelated feature B.

## The triage sequence

The first fifteen minutes decide whether you contain the incident or chase your own tail. The order below is not arbitrary — each step either stabilizes or narrows, and doing them out of order wastes the window when the blast radius is still growing.

**First: is this contained or spreading?** Before *anything* about root cause, look at whether the blast radius is stable or growing — are new services starting to error, are thread pools filling, is the error rate on *unrelated* endpoints climbing? A spreading cascade is a stabilize-now situation (see the last section); a contained failure gives you room to diagnose. This is first because a cascade in progress will outrun your debugging.

**Second: is the underlying dependency actually sick, or is our machinery the problem?** Check the failing dependency's own health directly. If it's genuinely down, the question shifts to "is our containment working." If it's *healthy* and we're still failing, the bug is in our resilience layer — a breaker stuck open, a retry exhausting a pool, a timeout too aggressive. This split determines which half of the world you're debugging, so it comes before any deep dive.

**Third: are our resilience mechanisms in the state they should be?** Look at the breaker-state gauges, retry rate, shed rate, and pool saturation you instrumented ahead of time (this is why you instrument the mechanisms, [tools](./tools.md)). Is the breaker open when it should be? Flapping? Is retry rate spiking into a storm? Is a pool at 100%? This is where a misconfigured mechanism reveals itself — and it's third because you need steps one and two to know whether the mechanism is *supposed* to be firing.

**Fourth, only now: why.** With containment assessed, dependency health known, and mechanism state read, you can finally localize the specific fault — and by now the previous three steps have usually pointed straight at it. The reason "why" is last is that starting there, before you know whether you're even looking at the real fault or its amplified shadow, is how people spend an hour fixing the wrong thing.

## Localizing the fault

The search space in a resilience incident is a call graph, and the game is cutting it in half fast.

- **Bisect the call chain with a trace, not by reading code.** A tail-filtered distributed trace ([tools](./tools.md)) collapses "somewhere in these twelve services" to "this one hop" in seconds by showing you which span owns the latency or carries the error. Reading service code top-down is the slow path; the trace *is* the bisection.

- **Split "our fault vs. their fault" by hitting the dependency directly.** The single highest-value cut: call the suspect dependency outside your own call path (a direct probe, a synthetic check). Healthy in isolation but failing through your stack ⇒ the bug is in your layer (breaker, retry, timeout, pool). Sick in isolation ⇒ the dependency is the fault and your job is containment. One probe halves the problem.

- **Split "underlying fault vs. amplification" by looking at load direction.** When a dependency starts failing, does the load on it go *down* (your breaker/shedding is protecting it) or *up* (your retries are amplifying)? Load climbing as health drops is the retry-storm fingerprint and tells you the bug is your retry policy, not the dependency's fragility.

- **Bisect a flapping breaker against the dependency's recovery timeline.** Overlay the breaker-state sawtooth on the dependency's recovery metric. If probes are firing *before* the dependency is back, the cut is clean: cooldown is shorter than real recovery time. If probes fire after recovery but still fail, the fault is downstream of the breaker (the probe itself, or the fallback).

- **Bisect duplicate-side-effect bugs by correlation ID, backward from the damage.** For a suspected non-idempotent retry, take one duplicated record, pull every log line and span for its correlation ID, and you'll see the same logical request executed twice — the second being a retry of a first whose response was lost. The damage points back to the retry; the retry points back to the lost response.

## The hard bugs

**The heisenretry — non-idempotent retry that only bites under timeout.** The first attempt succeeded; the *acknowledgment* was lost to a network timeout, so the retry re-executed a write that already happened. It's a heisenbug because it requires the exact race of "succeeded server-side, timed out client-side," which you can't reproduce by killing the dependency (that fails cleanly) — only by *delaying the response* past the timeout. How a staff engineer corners it: inject latency (not failure) with a fault proxy tuned just above the client timeout, so the server completes but the client gives up, and watch for the duplicate. Then the fix is upstream of the retry — an idempotency key ([L03](./lessons/L03-idempotency-repetition-safe.md)) — never "turn off retries," which just trades corruption for lost writes.

**The prod-only cascade.** In staging, the thread pool never exhausts because there's no real traffic, so the missing bulkhead and the never-tripping breaker are invisible; the cascade only manifests at production concurrency ([L05](./lessons/L05-circuit-breakers-fail-fast.md)'s "pool exhausts in 2 seconds" math needs real req/s to show up). Cornering it: reproduce the *load*, not just the failure — a load test that drives real concurrency while you fault-inject the dependency, so the pool actually fills and the cascade actually propagates where you can watch it.

**The synchronized retry storm.** Every client retries on the same schedule because nobody added jitter, turning independent clients into one coordinated wave that self-perpetuates ([L04](./lessons/L04-retries-backoff-jitter.md)). It's nightmarish because each recovery attempt *causes* the next failure, so it looks like the dependency "can't recover" when actually your clients won't let it. Cornering it: look for the tell-tale periodicity — request rate to the dependency pulsing at exactly the backoff interval — and the fix is jitter plus a retry budget, not a longer backoff (which just spaces out the waves without desynchronizing them).

**The stuck-open breaker (recovery that never happens).** The dependency recovered ten minutes ago but the breaker is still open, so callers are pinned in degraded mode serving stale data long after there's any reason to. Usually the half-open probe path is itself broken — the probe hits a stale connection, a wrong health endpoint, or a fallback-poisoned code path, so probes always "fail" even against a healthy dependency. Cornering it: manually verify the probe *by hand* against the recovered dependency; if your probe fails where a direct call succeeds, the probe is lying and the breaker will never close on its own.

**The clock-skew timeout phantom.** Deadline propagation implemented by passing an *absolute* deadline timestamp across services ([L02](./lessons/L02-timeouts-deadline-propagation.md)) breaks when server clocks disagree — a downstream service whose clock is 5 seconds fast thinks the deadline already passed and rejects every request instantly, or one whose clock is slow never enforces it. It presents as "this one service rejects everything with a deadline-exceeded error even when it's fast." Cornering it: compare the deadline the service *received* against its own clock in the logs; a systematic offset is skew, and the fix is either NTP discipline or propagating a *remaining-duration* budget instead of an absolute wall-clock time.

## False trails

These symptoms reliably point people at the wrong cause. Knowing them saves the hour you'd otherwise lose:

- **"The dependency is slow, so the dependency is the problem."** Often the dependency is slow *because* your retries are hammering it — the slowness is a symptom of your amplification, not its cause. Chasing the dependency's team to "make it faster" fixes nothing; killing the retry storm does. Check load direction before you blame the dependency.

- **"Errors are down, so we fixed it."** A dropped error rate can mean the breaker opened and you're now serving fallbacks — the *errors* stopped but so did the real work. If the fallback is a silent failure or stale data, "errors down" is masking an ongoing outage of actual functionality. Watch goodput, not just error rate.

- **"The breaker is open, so it's working."** An open breaker is only working if its fallback is working. A correctly-tripped breaker handing off to a broken fallback looks healthy on the breaker dashboard and is fully broken to users. "Breaker open" is the start of the check, not the end.

- **"It's not erroring, so it's fine."** The most dangerous degradation — GC-pause latency creep, deadline non-propagation, slow-call pool filling — produces *no errors at all* right up until the pool exhausts and everything fails at once. A green error-rate panel with a climbing p99 is a system about to fall off a cliff, not a healthy one.

- **"We rolled back the deploy and it's still broken."** Once a retry storm or thundering herd is self-sustaining, removing the *trigger* doesn't stop it — the amplification feeds itself. People conclude "the deploy wasn't the cause" when it was the ignition and the retry dynamics are the fuel. You may have to shed load to break the cycle even after removing the original cause.

- **"One pod is fine, so the fleet is fine."** Per-instance breaker state means one pod can be tripped-open and healthy while nine others hammer the dependency ([L05](./lessons/L05-circuit-breakers-fail-fast.md)). Checking a single healthy instance tells you nothing about the fleet's aggregate behavior against the dependency.

## When to stop debugging

The hardest judgment in this domain is knowing when root-causing is the *wrong* activity. During an active, customer-impacting incident, a staff engineer's job is not to understand the failure — it's to stop the bleeding, and *then* understand it. The two are often in tension, because the fastest way to stop the bleeding (rollback, shed, flip a manual breaker) also destroys the live evidence you'd want for diagnosis.

**Mitigate first when the blast radius is still growing.** If unrelated services are starting to fail, the cascade is winning and every minute of root-causing is a minute of spread. Stabilize now: manually open the breaker to the sick dependency, shed load to break a retry storm, roll back the ignition deploy, or fail over. You can diagnose a stable system at leisure; you cannot diagnose a growing cascade faster than it grows.

**Rollback-first when a deploy correlates in time.** If the incident started within minutes of a deploy, roll it back before you understand *why* — the correlation is strong enough that reversing it is the highest-expected-value move, and confirming the fix (does rolling back stop it?) is itself a diagnostic. Understanding the specific bug can wait for the postmortem.

**Preserve evidence while you stabilize — this is the staff move that juniors skip.** Stabilizing destroys state, so capture it *as* you act, not after. Before you roll back or restart: snapshot the dashboards (breaker states, pool saturation, error and goodput curves), grab a handful of failing traces by their IDs, pull the logs for a few correlation IDs of failed requests, and note the exact timestamps of each action you take. A manual breaker flip or a pod restart erases the live evidence; the trace and log snapshots are what let the postmortem reconstruct what the mitigation destroyed. The discipline is: *screenshot before you fix, record every action with a timestamp, and preserve one clean example of the failure* — so that "we stopped the bleeding" doesn't cost you "we never learned why it bled."

The line to hold: root-cause *analysis* is a postmortem activity; incident response is a *stabilization* activity. Confusing the two — debugging while the system burns — is the most common way a five-minute incident becomes a fifty-minute one.

## See also

- [Tools](./tools.md) — the instruments referenced throughout: traces, breaker-state gauges, fault injectors, load tests
- [Concepts](./concepts.md) — the route up, rung by rung
- [Debugging](../debugging/_index.md) — the general systematic-debugging discipline this specializes
- [Incident Response](../incident-response/_index.md) — the stabilize-vs-root-cause judgment, in full
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — how these failures feed error budgets and postmortems
