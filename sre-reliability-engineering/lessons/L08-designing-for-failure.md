# Designing for Failure

> Every network call is a dependency that *will* fail. The only question is whether you decided ahead of time what happens when it does — or whether the failure decided for you, and took the rest of the system down with it.

**Tier:** Resilience
**Lesson handle:** designing-for-failure

## Intuition

Picture a busy kitchen. The pasta station's gas line dies mid-service. In a badly run kitchen, the pasta chef stands frozen, the tickets pile up, the expo can't close any order that includes pasta, the servers stop coming back because they have nothing to deliver, and within ten minutes the *entire* restaurant is paralyzed — including the tables that just wanted a salad. One station failed and the whole room went down with it.

In a well-run kitchen, the moment pasta dies, the expo calls it: "86 the pasta." Salads keep flying. Steaks keep searing. Tables that ordered pasta get told *now* — "kitchen's having an issue, can I bring you something else?" — instead of waiting an hour for a dish that's never coming. The restaurant stays open at reduced capacity. One station went dark; the building kept serving.

That difference is the whole lesson. Failure of a component is not optional — gas lines die, networks drop packets, dependencies time out, disks fill. What *is* optional is whether that component's failure stays contained or cascades into a total outage. The well-run kitchen didn't have better luck. It had a **plan for the failure it knew would eventually come**: a way to detect it fast, isolate it, and keep serving a degraded-but-real experience instead of collapsing.

Software is the same, except your kitchen has a few dozen stations (every service you call, every database, every third-party API) and they fail constantly in tiny ways you mostly don't notice. Designing for failure means you stop treating the happy path as the system and the failure path as an afterthought. The failure path *is* the system — it's just the part most engineers never design on purpose.

## What's actually happening

Here's the mental shift. A junior engineer writes `const user = await fetchUser(id)` and reads it as "get the user." A senior engineer reads the exact same line as: *"open a connection across a network I don't control, to a machine that might be overloaded, garbage-collecting, mid-deploy, or on fire, and block my own thread until it answers — or until I give up."* Every `await` over a network is a little contract with chaos. The senior engineer's job is to decide, in advance, what happens at the "or until I give up" branch — because that branch *will* execute, in production, probably during your highest traffic.

The failure modes you're defending against aren't independent. The dangerous ones *amplify*:

- **Shared fate** — when two things that should fail independently are wired so one drags the other down. The salad station and the pasta station share nothing; good. But if they share the *same single dishwasher* and it breaks, both go down at once. In software: two unrelated features sharing one connection pool, one thread pool, one database. The link is invisible until the day it isn't.
- **Cascading failure** — failure that propagates *along* dependencies. Service C slows down. Service B, which calls C, piles up blocked requests waiting on C. Service A, which calls B, piles up waiting on B. A's threads exhaust, A goes down — and A was the thing users actually touch. C's small problem became A's total outage by flowing *upstream*, one hop at a time.
- **Retry storm / thundering herd** — the failure mode you *cause yourself* trying to be resilient. A dependency hiccups. Every caller's retry logic fires at once. The dependency, already struggling, now gets 3x the traffic at the exact moment it can least handle it. It dies harder. The "thundering herd" is the wall of synchronized retries (or synchronized cache-misses, or clients all reconnecting at the same instant) that turns a blip into an outage. **Naive retries don't add resilience — they add a self-inflicted DDoS.**

So the toolkit below has two jobs. Some patterns keep a *single* call from hanging or failing badly (timeouts, retries, idempotency). The others keep one component's failure from *spreading* (circuit breakers, bulkheads, graceful degradation). You need both, because surviving a failure and stopping it from cascading are different problems.

### The resilience toolkit

**Timeouts — never wait forever.**
*What it is:* an upper bound on how long you'll block waiting for a dependency before giving up and returning control.
*When to use:* on *every* call that crosses a process boundary — HTTP, RPC, DB query, cache, queue. No exceptions. Set them per-call based on what the user can actually tolerate, not some giant default.
*How it fails if misused:* the default failure is *no timeout at all* — an infinite wait. One slow dependency then holds your thread (or connection) hostage forever, and a few hundred of those exhaust your pool and take *you* down. The subtler misuse: a timeout set too long ("30s, to be safe"). A 30-second timeout on a request the user abandons after 3 seconds isn't safety — it's a resource leak with a clock on it. Timeouts should be tight enough that giving up is *useful*.

**Retries with exponential backoff + jitter.**
*What it is:* on a *transient* failure, try again — but wait longer between each attempt (exponential backoff: 100ms, 200ms, 400ms…), and add randomness to each wait (jitter) so callers don't synchronize.
*When to use:* for failures that are plausibly temporary and on operations that are safe to repeat (see idempotency below). A dropped packet, a brief network blip, a 503 from a node mid-restart — good retry candidates.
*How it fails if misused:* naive retries — immediate, fixed-interval, unbounded — are how you build a retry storm. The dependency stumbles, every client retries instantly and in lockstep, and the synchronized wave finishes the dependency off. Exponential backoff spreads the load out over time; **jitter is the part people skip and the part that matters most**, because backoff alone still synchronizes every client onto the same 100/200/400 schedule. Other classic misuses: retrying a *non*-idempotent write (now you've double-charged the card), retrying a failure that will never succeed (a 400 Bad Request — you sent garbage, sending it again won't help), and unbounded retries with no cap. Retry transient and idempotent; cap the attempts; back off; jitter.

**Circuit breakers — fail fast, let a sick dependency recover.**
*What it is:* a wrapper around a dependency that watches its failure rate. Healthy → **closed**, calls pass through. Too many recent failures → it **trips open**, and for a cooldown window it *rejects calls instantly without even trying* the dependency. After the cooldown it goes **half-open**, lets a trickle of test calls through, and closes again if they succeed.
*When to use:* in front of any dependency that can get *sick* — overloaded, degraded, slow — where hammering it with more traffic makes things worse and where you have something useful to do when it's unavailable.
*How it fails if misused:* the breaker is the antidote to cascading failure — when a dependency is down, you stop sending it work, which (a) gives *it* room to recover instead of being pinned under load, and (b) lets *you* fail fast and serve a fallback instead of piling up blocked threads. Misuse it and you get the opposite: thresholds too sensitive and it trips on normal noise, cutting off a healthy dependency (a self-inflicted outage); thresholds too lax and it never trips, so it's decoration. And a tripped breaker with *no fallback behind it* just converts "slow" into "instant error" — better for system health, but you still owe the user a degraded path.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate crosses threshold
    Open --> HalfOpen: cooldown window elapses
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial calls fail
```

*The dependency is in exactly one state at a time, and "half-open" is the deliberate, cautious step back in — not a shortcut.*

**Bulkheads — isolate resource pools.**
*What it is:* named for a ship's watertight compartments — a hole in one floods that compartment, not the whole hull. In software: give each dependency (or each class of work) its *own* isolated resource pool — connections, threads, queue capacity — so exhausting one can't starve the others.
*When to use:* whenever one slow or failing dependency could consume a *shared* resource that healthy paths also need. The canonical case: a slow third-party API and your critical DB calls drawing from the *same* connection pool. The slow API's requests pile up, drain the pool, and now your *healthy* DB calls can't get a connection either. Shared fate, exactly.
*How it fails if misused:* the whole point is to break shared fate, so the failure is *forgetting* to bulkhead — letting everything draw from one global pool. Over-partition, though, and each pool is too small to absorb a normal spike, so you get false rejections under load that a shared pool would've ridden out. Bulkheads trade peak efficiency for blast-radius containment; size them so a single compartment failing is survivable and a normal burst still fits.

**Graceful degradation — a reduced experience beats a hard failure.**
*What it is:* when a dependency is unavailable, serve a *worse but real* version of the feature instead of an error. Stale-but-cached data, read-only mode, a reduced feature set, a sensible default, a "this part is temporarily unavailable" placeholder while the rest of the page works.
*When to use:* anywhere a non-critical dependency sits behind a user-facing feature. This is what circuit breakers and timeouts *enable* — they detect the failure fast; degradation decides what to show instead.
*How it fails if misused:* the common failure is having *no* degraded path, so every dependency is implicitly load-bearing and any single one going down takes the whole experience with it. The opposite failure is degrading *silently* in a way that hides a problem you needed to know about — serving stale prices for an hour because the price service is down and nobody noticed it tripped. Degrade loudly to your monitoring, quietly to the user.

**Idempotency — what makes retries and recovery safe.**
*What it is:* an operation is idempotent if doing it twice has the same effect as doing it once. `GET` is naturally idempotent. `setStatus(id, "paid")` is idempotent. `chargeCard($50)` is *not* — do it twice, charge twice. You make non-idempotent writes safe by attaching an **idempotency key**: the client sends a unique id with the request, the server records it, and a retry carrying the same key is recognized and de-duplicated instead of re-executed.
*When to use:* on every write that a retry, a circuit-breaker half-open probe, a queue redelivery, or a recovering client might repeat — which, once you've added retries, is *most* writes.
*How it fails if misused:* idempotency is the foundation the *entire rest of the toolkit stands on*. Retries, at-least-once queues, recovery replays — all of them can deliver a request more than once. If your writes aren't idempotent, every resilience mechanism you added becomes a *correctness* hazard: the retry that saved you from a timeout also double-charged the customer. The misuse is adding retries *without* the idempotency to back them, which trades an availability problem for a data-corruption problem — a strictly worse trade.

A retried charge, carrying the key that lets the server recognize and de-duplicate it:

```
POST /charges HTTP/1.1
Idempotency-Key: 5b9f2b1a-7c3e-4c9a-9e2b-3a1d6f8c9e11

{ "amount": 5000, "currency": "usd", "customer": "cus_9F3k" }
```

The thread tying these together: **assume the call fails, and design the path where it fails on purpose.** Timeouts decide *when* you give up. Retries (backoff + jitter) decide *how* you try again safely. Circuit breakers decide *when to stop trying* so a sick dependency can heal. Bulkheads decide *what else is allowed to die* with it (nothing). Graceful degradation decides *what the user sees instead*. Idempotency makes all of that safe to repeat. For how these patterns get verified across a real service boundary — contracts, retries, and the integration seams where they actually bite — see the deep-dive sibling on [Integration Reliability](../../processes/integration-reliability/_index.md).

## The workflow (copy this)

When you're designing or reviewing a feature that calls a dependency, walk this:

1. **List every dependency the feature touches.** Every network call, DB query, cache hit, third-party API, queue. If it crosses a process boundary, it's on the list. The ones you forget are the ones that take you down.

2. **For each, ask: critical or not?** Critical = the feature genuinely cannot function without it (the game can't run without the game-state DB). Non-critical = the feature is *better* with it but can survive without it (chat, leaderboards, avatars, recommendations). Be honest and ruthless — most dependencies are less critical than they feel, and "everything is critical" means you've designed no degraded path at all.

3. **For non-critical dependencies, design the degraded path explicitly.** What does the user see when this is down? Cached/stale? Read-only? Hidden with a placeholder? A default? *Write it down.* This is the single highest-leverage step and the one teams skip.

4. **For critical dependencies, harden the call.** Tight timeout. Bounded retries with backoff + jitter (only if the operation is idempotent — make it idempotent first). A circuit breaker if hammering it when it's sick makes things worse. A bulkhead if it shares a resource pool with other critical paths.

5. **Hunt for shared fate.** Do any two of these dependencies share a connection pool, thread pool, or queue? If a non-critical dependency shares a pool with a critical one, that's a latent total outage — split the pools (bulkhead) so the non-critical one can't starve the critical one.

6. **Trace one cascade out loud.** Pick your most-likely-to-fail dependency and follow it upstream: it slows → who blocks on it → do *their* threads exhaust → does that reach the user? Wherever the cascade would propagate, that's where a timeout + circuit breaker belongs to cut it.

## Produce the artifact

Take **one** real feature you've built or could build, and write its **failure-mode table**. One row per dependency. No tooling, just the table:

```
Feature: <the user-facing thing>

| Dependency        | What breaks if it's down        | Degraded behavior (on purpose)          | Critical? |
|-------------------|---------------------------------|-----------------------------------------|-----------|
| <service/db/api>  | <what the user loses>           | <cached / read-only / hidden / default> | yes/no    |
```

Worked example — a live multiplayer game screen with an in-game chat panel:

```
Feature: In-game session (gameplay + live chat sidebar)

| Dependency       | What breaks if it's down            | Degraded behavior (on purpose)                          | Critical? |
|------------------|-------------------------------------|---------------------------------------------------------|-----------|
| Game-state svc   | Player can't play at all            | None — this IS the game; fail clearly, retry to reconnect| yes       |
| Chat svc         | Messages stop sending/receiving     | Chat goes READ-ONLY: show last-loaded history + a banner| no        |
|                  |                                     | "Chat temporarily unavailable." Game keeps running.     |           |
| Presence svc     | "Who's online" dots go stale        | Show last-known presence, greyed; don't block the screen| no        |
| Avatar CDN       | Profile pics won't load             | Fall back to initials/default avatar                    | no        |
```

The chat row is the whole point. Chat going down must **not** take gameplay down with it — they're separate stations. A timeout + circuit breaker in front of the chat service detects the failure fast and trips; the degraded path flips chat to read-only (last-loaded history stays on screen) and shows a quiet banner; the player keeps playing without a hitch. The failure that *would* have collapsed the session — chat calls blocking the render path, sharing the session's thread pool, hanging the screen — never happens, because you put a bulkhead between chat and gameplay and you decided the read-only fallback *before* the outage instead of during it.

If you can produce this table for a feature and defend the "critical?" column and each degraded behavior out loud, you can hold a designing-for-failure conversation with a Director of Systems without bluffing.

## Pitfalls

- **No timeout, or a timeout too long to be useful.** An infinite wait is a thread leak waiting to exhaust your pool. A 30s timeout on a request the user abandoned at 3s is the same leak with extra steps. Set them tight and per-call.
- **Naive retries.** Immediate, fixed-interval, unbounded, no jitter, on non-idempotent writes — every one of these is a way retries make things *worse*. Backoff + jitter + a cap + idempotency, or don't retry.
- **Retries without idempotency.** You traded an availability problem for a double-charge. Make the write idempotent *first*, then add the retry.
- **Treating every dependency as critical.** If nothing has a degraded path, the first non-critical dependency to fail takes the whole feature with it. Most dependencies can degrade — decide how, on purpose.
- **Silent degradation.** Serving stale data for an hour because a breaker tripped and nobody got paged. Degrade quietly to the user, *loudly* to your monitoring.
- **Hidden shared fate.** A non-critical dependency sharing a connection or thread pool with a critical one. The day the non-critical one hangs, it starves the critical one. Bulkhead them apart.
- **Circuit breaker with no fallback.** Tripping the breaker stops the cascade but still hands the user an instant error. The breaker buys you the *chance* to serve a degraded path — you still have to build the path.

## Terms used

Timeout, retry, exponential backoff, jitter, circuit breaker (closed / open / half-open), bulkhead, graceful degradation, idempotency, idempotency key, shared fate, cascading failure, retry storm, thundering herd, blast radius, fallback. Definitions and the rest of the vocabulary live in the [dictionary](../dictionary.md).

## Going deeper

- **Previous rung:** [Capacity Planning & Load](./L07-capacity-planning-and-load.md) — knowing where your limits are tells you which dependencies will fail first under pressure, which is where the patterns here pay off.
- **Next rung:** [Chaos Engineering & Resilience Testing](./L09-chaos-engineering-resilience-testing.md) — these patterns are *claims* until you deliberately break things and prove the degraded path actually fires.
- **The tension behind all of it:** [Reliability vs. Velocity](./L10-reliability-vs-velocity.md) — designing for failure is what *lets* you ship fast, because a contained failure isn't an outage.
- **Sibling guides (deep dives, don't duplicate here):** [Integration Reliability](../../processes/integration-reliability/_index.md) — contracts and retries across real service seams; [Backend Performance](../../backend-performance/_index.md) — pools, timeouts, and the latency tails that trip these patterns; [Distributed Systems](../../distributed-systems/_index.md) — the failure semantics (partial failure, delivery guarantees) these patterns are built on.
