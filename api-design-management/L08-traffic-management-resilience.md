# Traffic management & resilience

> Two jobs the gateway is positioned to do: roll out *change* safely (canary, blue-green), and survive *failure* gracefully (timeouts, retries, circuit breakers). Both are traffic-shaping problems.

## Intuition

When a restaurant tries a new dish, it doesn't reprint every menu overnight — it offers the dish to a few tables, watches whether plates come back clean, and only then rolls it out. That's a canary. And when a supplier fails to deliver, a good kitchen doesn't let the whole service collapse — it 86s that one dish, keeps everything else flowing, and checks back later to see if the supplier recovered. That's a circuit breaker. Traffic management is running your API with both instincts: cautious rollout, graceful failure.

## What's actually happening

**Progressive delivery** — never flip 100% of traffic to new code at once:

```mermaid
flowchart LR
  C[Incoming traffic] --> GW{Gateway split}
  GW -->|95%| Stable[v1 stable]
  GW -->|5% canary| New[v2 canary]
  New --> W{Metrics OK?}
  W -->|yes| Ramp[ramp 5 to 25 to 100%]
  W -->|no| RB[route 100% back to v1]
```

```
Canary      : route a small slice (1% -> 5% -> 25% -> 100%) to the new version, watching
              its error/latency the whole way; auto-rollback if metrics degrade.
Blue-green  : keep TWO full environments; flip ALL traffic at once, but flip back
              instantly if the new one misbehaves.
Feature flag: decouple deploy from release entirely -- code ships dark, enabled per-cohort
              at runtime with no redeploy.
```

**The resilience quartet** protects a caller from a failing dependency; the four work as a set:

```
Timeout         : cap how long you wait for a dependency. WITHOUT it, one slow upstream
                  hangs every caller and the hang cascades.
Retry + backoff : retry TRANSIENT failures, but with EXPONENTIAL backoff + JITTER.
                  Without jitter, all failed clients retry in lockstep -> a synchronized
                  "thundering herd" that re-crushes the recovering service.
Circuit breaker : after N consecutive failures, STOP calling the dead dependency for a
                  cooldown; fail fast instead of piling up blocked callers.
Bulkhead        : isolate resource pools (threads, connections) per dependency, so one
                  saturated dependency can't drain the pool every other path needs.
```

The circuit breaker is the centerpiece and it's a small **state machine**:

```mermaid
stateDiagram-v2
  Closed --> Open: failures exceed threshold
  Open --> HalfOpen: cooldown elapsed
  HalfOpen --> Closed: probe request succeeds
  HalfOpen --> Open: probe request fails
```

```
CLOSED     : calls flow normally, failures counted.
   | failures exceed threshold
   v
OPEN       : calls fail INSTANTLY for a cooldown window. The sick dependency gets
             breathing room; callers aren't left blocking on doomed requests.
   | cooldown elapses
   v
HALF-OPEN  : let ONE probe request through.
             success -> back to CLOSED.  failure -> back to OPEN.
```

**Backpressure and load shedding** are the honest responses to genuine overload:

```
When demand exceeds capacity, DON'T let everything degrade into total collapse.
Deliberately SHED the lowest-value traffic: return 503 to bulk/anonymous callers while
protecting paying/interactive ones. Serving 80% of users well beats serving 100% badly.
```

**Graceful degradation** is the same instinct at the feature level: when the fresh path is down, serve a cached or partial result so users get *something* rather than an error page.

The thread back to design — **retries are only safe if the operation is idempotent**:

```mermaid
flowchart LR
  R[Retry a failed request] --> Q{Idempotent?}
  Q -->|yes: GET/PUT/DELETE or POST + idempotency key| Safe[safe to retry]
  Q -->|no: bare POST| Danger[double-charge / double-create]
```

```
Auto-retrying a NON-idempotent POST can double-charge or double-create.
So the resilience layer and the idempotency-key pattern (api-design L04) are the SAME
conversation: you can only turn on aggressive retries once the operations underneath are
safe to repeat.
```

## Walkthrough

Hardening the dial-testing write path and rolling out a new algorithm:

1. **Timeout** on the Postgres batch write — if a write hangs, fail it fast rather than letting it block the accumulator flush and back up every room.
2. **Retry with backoff + jitter** on transient DB errors — but *only* because each batch write rides an **idempotency key**, so a retried batch never double-writes the same dial samples.
3. **Circuit breaker** around Postgres — if it's down, trip open, stop hammering it, and (graceful degradation) keep the in-memory LiveRoom accumulators serving the live worm from memory while writes are paused, flushing once the breaker half-opens and recovers.
4. **Canary** for a new worm-aggregation algorithm: route 5% of rooms to the new two-level-mean variant, watch the aggregated-curve error metric and p99 latency against the stable path, ramp to 100% only if both hold, auto-rollback the instant the error metric diverges.
5. **Load shedding** under a traffic spike: if the node is saturated, shed new *anonymous* viewer connections with `503` before dropping any active moderator or participant stream.

## Tools

- **Envoy / Istio** — canary and traffic-splitting at the data plane; weight-based routing between versions.
- **Argo Rollouts / Flagger** — automate the canary ramp + metric-driven auto-rollback.
- **opossum (Node circuit breaker)** — the closed/open/half-open state machine as a library around any async call.
- **cockatiel / p-retry** — retry-with-backoff-and-jitter and timeout policies for Node.
- **Feature-flag platforms (LaunchDarkly, Unleash)** — decouple deploy from release for per-cohort enablement.
- **The idempotency-key pattern (`api-design` L04)** — the precondition that makes any of the retry tooling safe on write paths.
