# The Architect: Pattern Selection and Pillar Tradeoffs
> Every pattern in the catalog is a tradeoff wearing a costume — the job is matching the right costume to the right problem, and knowing when to wear nothing at all.

**Tier:** 10/10 - The Architect | **Lesson handle:** `pattern-selection-and-tradeoffs`

## Intuition

You've spent nine lessons collecting tools: health checks, timeouts, retries, circuit breakers, bulkheads, cache-aside, queues, competing consumers, throttling, sidecars, ambassadors, strangler fig, CQRS, saga. Each one solves a real problem. Each one also has a cost — more moving parts, more failure modes, more code someone has to understand at 3am.

The skill this lesson teaches isn't a new pattern. It's the meta-skill: standing in front of a real system with real constraints and picking *which* patterns earn their keep, in *what order*, and — just as important — which ones you deliberately leave on the shelf. A junior engineer reads the catalog and wants to use all of it. A senior engineer reads a system and asks what it's actually short of.

This is also the lesson where the six Well-Architected pillars from Lesson 2 stop being an abstract checklist and become the thing you're actually negotiating over — because every pattern you add nudges some pillars up and others down, and the people in the room (SRE, security, finance) each care about a different subset.

## What's actually happening

### Pattern selection is a diagnosis problem, not a menu

Each pattern in this guide exists because it removes one specific failure mode or cost. That means pattern selection works backward from symptoms, not forward from a checklist:

| Symptom | Pattern | Lesson |
|---|---|---|
| Callers hang forever on a stuck dependency | Timeout | L4 |
| Transient blips (network jitter, brief overload) cause user-visible failures | Retry (with backoff) | L4 |
| A dependency is *actually* down and retries are piling on more load | Circuit breaker | L4 |
| One slow/failing dependency exhausts the thread/connection pool shared by everything else | Bulkhead | L4 |
| Read-heavy traffic is hammering a slow or expensive data source | Cache-aside | L5 |
| Bursty write traffic exceeds what downstream can absorb | Queue-based load leveling | L6 |
| A single consumer can't drain the queue fast enough | Competing consumers | L6 |
| Load exceeds what you're willing to serve even with a queue | Throttling | L6 |
| Cross-cutting concern (logging, TLS, config) duplicated across every service | Sidecar | L7 |
| That cross-cutting concern is specifically outbound network calls | Ambassador | L7 |
| A legacy system needs replacing but can't be stopped or big-banged | Strangler fig | L8 |
| One service's read load and write load have genuinely different shapes/scale | CQRS | L9 |
| A single business transaction spans services with no shared database | Saga | L9 |
| You don't know if the system is even up | Health endpoint monitoring | L3 |

Notice the shape: you don't start with "should I add a circuit breaker." You start with "callers are hanging" or "retries are making the outage worse," and the pattern falls out of the diagnosis. If you can't name the symptom a pattern removes, you don't have a reason to add it yet — you have a hunch, and hunches are how systems get overcomplicated.

### The counter-question: what does this pattern cost?

Every pattern in the catalog trades some pillars for others. None of them are free — a system with **zero** patterns applied is the simplest system, and simplicity is a Well-Architected virtue (operational excellence loves fewer moving parts). So the real question is never "is this pattern good," it's "does the pillar I'm buying outweigh the pillars I'm spending."

| Pattern | Buys | Spends |
|---|---|---|
| Retry | Reliability (survives blips) | Performance efficiency (latency tail), cost (repeated work), can worsen reliability if misused (retry storms) |
| Circuit breaker | Reliability (stops pile-on), performance efficiency (fails fast) | Operational excellence (another state machine to reason about, tune thresholds for) |
| Bulkhead | Reliability (blast radius) | Cost + performance efficiency (resources you now hold in reserve, possibly idle) |
| Cache-aside | Performance efficiency, cost (fewer origin hits) | Reliability (stale/inconsistent data), operational excellence (cache invalidation is famously hard) |
| Queue-based leveling | Reliability, cost (right-sized consumers) | Performance efficiency (added latency), operational excellence (a new piece of infra to run, monitor, and drain) |
| Sidecar/ambassador | Operational excellence (consistent cross-cutting behavior, no per-service reimplementation) | Cost (extra process per instance), performance efficiency (extra hop) |
| Strangler fig | Reliability (no big-bang cutover risk) | Operational excellence, cost (you run two systems and a facade simultaneously, for longer than anyone wants) |
| CQRS | Performance efficiency, scalability of reads vs writes independently | Operational excellence (two models to keep consistent, eventual consistency to explain to the business), security (bigger attack surface, two paths to reason about) |
| Saga | Reliability (no distributed lock across services) | Operational excellence, security (compensating actions are new code paths that must be at least as carefully guarded as the originals) |

This table is the actual content of the job. Everything upstream of this lesson taught you what each pattern *does*. This lesson is about what each pattern *costs*, because that's the half nobody puts on the conference-talk slide.

> **Common misconception:** "More resilience patterns = more resilient system." In practice, stacking patterns you don't need adds failure surface faster than it removes it. A circuit breaker guarding a call that's already behind a five-second timeout and idempotent retry may just be one more thing that trips at the wrong threshold during an incident nobody on-call has memorized. Each added pattern must earn its complexity against a *named* failure mode you've actually seen or can concretely justify — not against a hypothetical.

### "No pattern yet" is a legitimate answer

The single hardest skill in this lesson is resisting the pull to solve problems you don't have yet. Signs you should say "no pattern yet":

- **The failure hasn't happened and isn't likely soon.** You're pre-optimizing for a load level, an outage mode, or a service boundary you don't have evidence for. Wait for the postmortem, the load test, or the actual growth curve.
- **A simpler fix solves it.** Before reaching for CQRS, ask if a read replica and a better index solve the read-latency problem. Before reaching for saga, ask if the operation can be redesigned to fit in one service's transaction boundary. The pattern catalog is a *last resort* toolkit for when the simple version genuinely doesn't fit, not a first resort.
- **The team can't operate it yet.** A queue-based architecture that nobody knows how to monitor, requeue, or drain a poison-pill message from is a liability dressed as a solution. Operational excellence isn't just "did we build it," it's "can the team on call at 3am reason about it."
- **The cost model doesn't pencil out.** A cache that saves $40/month of database load but requires an engineer-week to build and a standing invalidation-bug tax isn't a win under cost optimization *or* operational excellence, even though it looks like a performance-efficiency win in isolation.

This is why the Well-Architected pillars from Lesson 2 matter here specifically: they're the tool for making "no, not yet" a defensible engineering position instead of a gut feeling. You're not saying no because you're lazy. You're saying no because you ran the tradeoff and the pillars don't support it yet.

### Composing patterns without over-composing

Real systems combine patterns — that's expected, not a failure. The quartet (timeout, retry, circuit breaker, bulkhead) is itself a composition. Cache-aside typically sits behind a bulkhead so a cache outage doesn't take down the whole request path. A queue with competing consumers often sits behind throttling so the queue itself doesn't become the thing that falls over.

The discipline is: each layer in the composition should be answering a *different* question.

```mermaid
flowchart TD
    A[Request enters] --> B{Is there a\nnamed failure mode\nthis addresses?}
    B -- No --> Z[Ship without the pattern.\nRevisit when evidence arrives.]
    B -- Yes --> C{Does a simpler\nfix cover it?\ne.g. bigger timeout,\nbetter index, redesign}
    C -- Yes --> Z2[Do the simpler fix.]
    C -- No --> D{Which pillar\nis actually short?}
    D -- Reliability --> E[Quartet / queue / saga\npick the one matching\nthe specific failure]
    D -- Performance / Cost --> F[Cache-aside / CQRS\ncheck staleness tolerance first]
    D -- Op Excellence --> G[Sidecar / ambassador\nfor cross-cutting duplication]
    E --> H{Can the team\noperate it on call?}
    F --> H
    G --> H
    H -- No --> Z3[Simplify or defer.\nInvest in runbooks/training first.]
    H -- Yes --> I[Adopt the pattern.\nDocument the tradeoff\nyou just accepted.]
```
**A pattern only survives this path if it answers a real symptom, beats a simpler fix, and the on-call team can actually run it.**

## The workflow (copy this)

Use this checklist whenever a pattern is proposed — by a teammate, an incident retro, or your own instinct:

1. **Name the symptom.** Write the actual observed or concretely anticipated failure/cost in one sentence. "P99 latency spikes to 8s during payment-provider blips" — not "we should be more resilient."
2. **Map the symptom to the pillar it violates.** Reliability? Cost? Performance efficiency? If you can't name the pillar, you probably can't defend the pattern later.
3. **Check for a simpler fix first.** Bigger timeout, better index, redesigned boundary, a config change. Patterns are for when simple genuinely doesn't work — verify that before reaching for the catalog.
4. **Pick the pattern that matches the symptom, not the trendiest one.** Use the symptom table above. Resist "let's add CQRS" when the actual problem is "add an index."
5. **Price the pattern against the other five pillars.** Use the cost table above as a template — what operational load, security surface, or cost does this pattern add?
6. **Ask if the team can operate it.** Does on-call have a runbook? Is there a dashboard? Would a new hire understand this in an incident?
7. **Decide, and write the tradeoff down.** Even a two-line ADR ("added circuit breaker on X because Y; costs us Z tuning burden") turns a gut call into an auditable decision — the artifact below is exactly this document.
8. **Set a revisit trigger.** "No pattern yet" isn't "never" — note what evidence (load level, incident count, growth milestone) would flip the decision.

## Produce the artifact

Write a **Pattern Decision Record (PDR)** — a lightweight ADR variant scoped specifically to cloud design pattern adoption. One per pattern decision, roughly half a page:

```markdown
# PDR-<n>: <Pattern name> for <component/boundary>

**Symptom:** <one sentence, ideally with a number — latency, error rate, cost, incident count>
**Pillar violated:** <which of the six, and why this one specifically>
**Simpler fix considered:** <what you ruled out and why it didn't cover it>
**Pattern chosen:** <name, and the one sentence of what it does>
**Pillars spent:** <which pillars take a hit, and roughly how much — be honest, not defensive>
**Operability check:** <does on-call have a runbook/dashboard for this? yes/no + link>
**Decision:** Adopt / Defer ("no pattern yet") / Reject
**Revisit trigger:** <the concrete signal that would change this decision>
```

Fill one out for a real or plausible tradeoff in a system you know — pick a pattern from anywhere in this ladder (L3–L9) and write the PDR as if you were defending it in a design review tomorrow. This is the artifact that proves you can do the *whole* job: diagnose, price, and decide — not just recite what a circuit breaker does.

## Pitfalls

- **Cargo-culting the catalog.** Adding a pattern because a blog post said Netflix uses it, with no symptom in your own system that matches. The catalog describes solutions to problems — it is not a checklist of things a "real" cloud system must have.
- **Solving yesterday's incident with tomorrow's pattern.** A one-time bad deploy doesn't justify a permanent circuit breaker if the actual fix was "roll back faster" (an operational excellence fix, not a reliability pattern).
- **Ignoring the audience mismatch.** SRE cares about reliability and operational excellence. Security cares about attack surface and the sidecar/ambassador network boundary. Finance cares about the always-on infrastructure cost of that queue or cache cluster. A pattern decision presented only in reliability terms will get relitigated by whichever pillar-owner you didn't address — bring all three framings into the room, or into the PDR, up front.
- **Treating "no pattern yet" as "no pattern ever."** Deferred decisions rot silently unless you write the revisit trigger down. Without it, the next person re-litigates from zero, or the actual failure mode arrives and nobody remembers it was anticipated.
- **Composing patterns that answer the same question twice.** A circuit breaker *and* aggressive client-side retries *and* a queue in front of the same dependency, none of them tuned to work with the others, is worse than any one of them alone — the failure modes interact (e.g., retries defeating the breaker's cool-down).
- **Skipping the "can the team operate it" check.** The most elegant saga implementation is a liability if the only person who understands the compensation logic is the one person who wrote it and is now on vacation during the incident.
- **Optimizing pillars in isolation.** Chasing pure performance efficiency (aggressive caching, CQRS everywhere) without pricing what it costs operational excellence and security is how systems get "fast" and unmaintainable at the same time.

## Terms used

- **Well-Architected pillars** — the six lenses (operational excellence, security, reliability, performance efficiency, cost optimization, sustainability) introduced in L2, used here as the actual currency traded in pattern decisions.
- **ADR (Architecture Decision Record)** — a short, timestamped document capturing a decision, its context, and its tradeoffs; the PDR in this lesson is a scoped variant.
- **Blast radius** — how much of the system a single failure can take down; bulkheads shrink it (L4).
- **Poison-pill message** — a queue message that repeatedly fails processing and can stall a consumer if not handled (relevant to L6's queue patterns).
- **Compensating action** — the "undo" step in a saga that reverses a prior local commit when a later step fails (L9).

## Going deeper

- AWS Well-Architected Framework — the six-pillar model this lesson uses as its pricing currency; see the whitepapers for the full tradeoff-analysis questions per pillar.
- Azure Architecture Center, Cloud Design Patterns catalog — the canonical source for every pattern named across this ladder, including "when to use this pattern" and "when this pattern is not appropriate" sections worth reading pattern-by-pattern.
- Any of the individual lesson pages in this ladder (L3–L9) for the mechanics of a specific pattern before you price it here.
- `resilience-failure-handling`, `caching`, and `event-driven-architecture` guides in this workspace — deeper treatment of the reliability quartet, cache-aside, and queue/event patterns respectively, beyond what a cloud-patterns overview covers.

## Check yourself

1. A teammate proposes adding a circuit breaker to a call that's already wrapped in a 2-second timeout and is naturally idempotent with a 3x retry. What questions do you ask before agreeing?
2. Give a concrete example of a symptom that CQRS actually fixes, and one where CQRS would be reached for but a simpler fix (read replica, index) would have worked instead.
3. Why is "no pattern yet" different from "no pattern ever," and what artifact turns the former into something durable instead of something that gets silently forgotten?
4. Pick any pattern from this ladder and name one pillar it buys and two pillars it spends.
5. Why does a pattern decision need to be defensible to SRE, security, and finance simultaneously, rather than just to whichever team proposed it?

<details>
<summary>Answers</summary>

1. What specific failure mode is the breaker adding protection against that the timeout+retry doesn't already cover? Is the dependency prone to sustained outages (breaker's actual use case) or just occasional blips (already handled)? Does adding it introduce tuning burden (threshold, cool-down) without a matched benefit — i.e., is this solving a symptom or cargo-culting the catalog?
2. Fixes: a service where write volume is small but reads are 100x larger with a fundamentally different access pattern (e.g., writes are normalized transactional records, reads need a denormalized search-optimized view) — CQRS lets each scale and model independently. Reached-for-but-oversized: a service with moderate read latency complaints that just needs an index or a read replica — CQRS adds a second model and eventual-consistency complexity to solve a problem a five-minute schema change would have fixed.
3. "No pattern yet" is a deferred decision conditioned on evidence that hasn't arrived; "no pattern ever" implies the tradeoff is permanently settled. Without a written revisit trigger (the PDR's last field), the deferral has no way to resurface when the triggering evidence actually shows up — it just gets silently re-litigated or, worse, forgotten until an incident forces the question.
4. Example: Queue-based load leveling buys reliability (absorbs bursts) and spends performance efficiency (adds latency) and operational excellence (a new piece of infra to run and monitor).
5. Because each of those stakeholders owns a different pillar (SRE: reliability/ops excellence, security: attack surface, finance: cost) and a pattern decision that only satisfies one framing will get reopened by whichever pillar-owner wasn't addressed — presenting all three up front (as the PDR template does) avoids re-litigating the same decision three separate times.

</details>

## TL;DR

Pattern selection runs backward from a named symptom, not forward from the catalog: diagnose the failure or cost, check whether a simpler fix already covers it, and only then match it to the pattern in this ladder built for that exact problem. Every pattern buys some Well-Architected pillars and spends others — price that trade honestly, including whether the on-call team can actually operate what you're proposing. "No pattern yet" is a legitimate, even common, answer — the discipline is writing down the revisit trigger so the deferral doesn't rot into "never" or get silently forgotten. Write the tradeoff as a Pattern Decision Record so the decision is defensible to SRE, security, and finance at once, instead of getting re-litigated by whichever pillar-owner wasn't in the room.
