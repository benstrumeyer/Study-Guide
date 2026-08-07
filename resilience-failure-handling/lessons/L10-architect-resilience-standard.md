# L10 — The Architect: Resilience as an Organizational Standard

## Intuition

Every lesson before this one made you a better tenant of a single system. You learned to bound a call with a timeout (L02), make a write safe to repeat (L03), back off with jitter instead of hammering a wounded dependency (L04), trip a breaker before you pile onto a sick service (L05), wall off a resource pool so one bad neighbor can't starve the rest (L06), push back before you fall over (L07), pick fail-safe or fail-open on purpose (L08), and prove the whole apparatus actually fires under real failure (L09). All nine of those lessons assume the same thing: a competent, motivated engineer sitting down in front of one service, thinking hard about its failure modes, and doing the right thing.

That assumption is the whole problem. It scales to one service. It does not scale to an org with forty services built by twelve teams over six years, half of them under deadline pressure, some of them written before anyone on the team had read a resilience guide at all. In an org that size, "every engineer applies L01 through L09 correctly, every time, on every new service" isn't a plan — it's a hope. And hope is exactly what page 1 of this guide told you not to run production on.

The architect's job in L10 is the same shift you saw in the sibling guides at this rung: move the thing you know how to do well from a *pattern one engineer applies* to a *standard the org can't ship without*. Concretely, that means three things exist that didn't exist before: a **paved road** — a shared library or sidecar that gives every new service sane timeout, retry, and circuit-breaker behavior by default, so "did this engineer remember jitter" stops being a per-service question; a **gate** — a checklist item in design review that makes declaring your resilience posture mandatory, not optional, before a service reaches production; and a **feedback loop** — a mechanism that takes what a 3am retry-storm incident just taught you and pushes it back into the standard, so the next forty services inherit the lesson instead of every team re-learning it independently.

This is also, like every architect-rung lesson, a budget problem. You cannot mandate five-nines resilience posture on every service in the company — the team building the internal timesheet tool does not need a bulkhead-isolated, chaos-tested circuit breaker in front of its database, and forcing one on them is wasted engineering effort that could have hardened something that actually matters. The skill isn't "make everything maximally resilient." It's building a standard that scales the *right amount* of rigor to each service's blast radius, enforces it without becoming theater, and gets smarter every time something breaks.

Picture the org at two different sizes to see why this rung exists at all. At five services and eight engineers, resilience is naturally consistent — everyone sits near each other, everyone's read the same incidents, and a Slack message ("hey, remember to add jitter") actually propagates. At forty services and twelve teams, that same informal propagation silently stops working, and nobody notices it stopped, because nothing forces a check. The org doesn't feel less resilient day to day — most calls still succeed — right up until a shared dependency has a bad afternoon and the services with no retry budget turn a five-minute blip into a two-hour outage for everyone who depends on them, including the teams that did everything right. The architect's job is to notice that the informal mechanism stopped scaling *before* that afternoon, not during the postmortem.

## What's actually happening

L01 through L09 operated inside one service's call graph. The architect operates across the **org's entire dependency graph** and has to answer four questions that no single-service lesson prepares you for.

**1. What does "default" mean when nobody has to think about it — paved-road resilience libraries and defaults.**
A paved road is a shared piece of infrastructure — an HTTP client wrapper, a service-mesh sidecar, an RPC framework plugin — that ships with L02's timeout, L04's retry-with-backoff-and-jitter, and L05's circuit breaker *already wired in and already configured with reasonable defaults*, so that the easiest way to make an outbound call is also the safe way. This is the single highest-leverage move available to an architect, because it converts "resilience" from a skill every engineer needs to independently possess into a property of the infrastructure they can't avoid using. Compare the two worlds: in a world with no paved road, a new engineer writes `httpClient.get(url)`, ships it, and it has no timeout — it will hang forever the day that dependency stalls, and nobody finds out until an incident. In a world with a paved road, that same engineer writes `resilientClient.get(url)`, and the timeout, retry budget, and breaker are already there because they're baked into the client, not because the engineer remembered L02 through L05. The point isn't that engineers shouldn't understand *why* those defaults exist — every lesson in this guide up to now was building that understanding — it's that production shouldn't depend on everyone remembering it correctly under deadline pressure, at 11pm, on their first week.

**2. Where does resilience get checked before it ships — the resilience review gate in design review.**
A paved road handles the default case. It does not handle the service that has a genuinely unusual dependency (a legacy SOAP API with no sane timeout semantics), the service that deliberately opts out of a default because it has a real reason to, or the service that was built before the paved road existed. For those, the org needs a **gate**: a mandatory section in the design doc or ADR template — not a suggestion, a thing a reviewer actually checks before sign-off — that requires every new service (or every material change to an existing one) to declare its resilience posture explicitly. What's the timeout budget for each outbound call? What's the retry policy and is the target idempotent (L03)? Is a circuit breaker required, and if so, what trips it? Is this dependency's failure mode fail-safe or fail-open (L08), and is that the right call for what's behind it? A gate turns "we should probably have a timeout on that" from a hallway comment that gets forgotten into a documented decision a named reviewer signed off on, with a paper trail if it turns out to be wrong.

**3. How much rigor does *this* service actually need — org-wide blast-radius standards.**
Not every service earns the same resilience budget, for the same reason not every asset earned the same security layer budget in the defense-in-depth guide: **applying maximum rigor everywhere is not free.** It's slower ship cycles, more config to maintain, and reviewers who stop reading gate checklists because every service claims the same maximum posture regardless of what it actually touches. The fix is the same move you've now seen at this rung more than once: tier services by blast radius — what breaks if this service's calls to its dependencies misbehave — and set *different floors* per tier. A service on the checkout path that calls the payment processor is a different resilience tier than an internal reporting dashboard that calls a read replica. The org-wide standard has to specify, per tier, the *minimum* acceptable timeout discipline, retry budget, circuit breaker requirement, and bulkhead isolation — not because every service needs the maximum, but because every service needs to have someone deliberately decide its floor instead of inheriting whatever the original author happened to type.

**4. What happens after the postmortem — the resilience-incident feedback loop.**
This is the piece that makes the standard alive instead of a document written once at launch and forgotten, the same failure mode L09 warned about for individual game days but now at the scale of the whole org's defaults. When a retry storm takes down a shared dependency because three unrelated services all retried in lockstep during an outage, the postmortem's job isn't just "fix those three services." It's asking: does the *paved road's default jitter* need to change? Does the *standard* need a new required field — a global retry budget per dependency, not just per caller — that would have caught this class of incident before it shipped? Every real resilience incident is evidence about where the standard itself is wrong, not just where one team's code was wrong. An architect who treats postmortems as service-local and never updates the shared library or the gate checklist is guaranteeing the same incident recurs with a different service's name on it next quarter.

The reason this has to be an org-wide, standard-setting function and not something each team decides for itself is the same reason blast radius doesn't respect team boundaries in the security guide: **a dependency shared across teams inherits the worst resilience posture of any of its callers.** If nine services calling the inventory API all have retry budgets and jitter, and a tenth one added last month by a team in a hurry retries immediately with no backoff, that tenth service can take the inventory API down for all ten — including the nine that did everything right. Local teams are well-positioned to *implement* L02 through L09 correctly once told what's required of them; they are structurally badly positioned to know what every other caller of a shared dependency is doing, which is exactly the visibility only an org-level standard and gate can provide.

Here's the failure playing out concretely, because it's worth seeing the mechanism once before it's abstracted into a policy table. Northwind's inventory service has nine established callers, each with a retry budget and jittered backoff from years of incremental hardening. A tenth caller — a new "check stock before showing the buy button" feature on the storefront, shipped in a sprint, no design-review gate in place yet at the time — retries every failed call immediately, three times, with no jitter. The inventory service has a rough Tuesday: a database failover adds 400ms of latency for ninety seconds. The nine well-behaved callers see slightly slower responses and move on. The tenth caller's immediate, unjittered retries triple its own request rate in the same ninety seconds, tip the already-stressed inventory service past its connection pool limit, and now it's not slow, it's down — for all ten callers, including the nine that never touched a line of bad code. The postmortem for that incident is exactly the moment this lesson's feedback loop earns its keep: the fix isn't just "give the storefront team a code review comment," it's "no service reaches production without the resilience-review gate confirming a retry policy exists," which is Part 3 of the artifact below.

## The workflow

**Step 1 — Map the dependency graph and tier every service by blast radius, not by team size or gut feeling.**
Walk every service and every outbound call it makes. For each service, ask: if this call chain misbehaves under load — hangs, retries without bound, or cascades into the thing it depends on — what's the worst realistic outcome? A service on the order-and-payment critical path is a different tier than an internal analytics job, regardless of which team is prouder of their code.

**Step 2 — Build or adopt the paved-road client/library with defaults tuned to the lowest tier that will use it.**
Ship one shared HTTP/RPC client (or service-mesh sidecar config) that wraps every outbound call with a default timeout, a default retry policy (bounded attempts, exponential backoff, jitter, and a retry budget per L04), and a default circuit breaker (per L05). Defaults should be conservative enough to be safe for the *riskiest* tier that will use them by default, with an explicit, reviewed override path for services that need something looser.

**Step 3 — Write the org resilience standard: floors per tier, in a format a reviewer and a script can both check.**
Turn Step 1's tiers into a table of *minimums*: required timeout ceiling, minimum/maximum retry attempts, required jitter, required circuit breaker for tier-0 and tier-1 dependencies, required bulkhead isolation for shared resource pools serving tier-0 traffic. This is the artifact's spine (see below).

**Step 4 — Wire the standard into the design-review or ADR template as a mandatory, checked gate.**
Add a "Resilience Posture" section to the template that can't be skipped: timeout budget per hop, retry policy and idempotency confirmation, circuit breaker config, fail-safe/fail-open call per dependency, and the tier this service and its dependencies fall into. A named reviewer signs off against the Step 3 floors for that tier; anything below floor requires an explicit, time-boxed exception (Step 5).

**Step 5 — Define who can grant an exception, and what an exception costs.**
An exception isn't "no," it's "not yet, with a plan." Specify: who can approve one (typically a staff-plus engineer or the reliability/platform team, never the author of the service requesting it), what it requires (an owner, an expiry date, and a compensating control — e.g., extra monitoring in place of a missing circuit breaker), and a hard ceiling on how long an exception can live before it must either be fixed or re-justified.

**Step 6 — Close the loop: make postmortems a required input to standard revisions, on a cadence.**
Every incident postmortem gets a mandatory checkbox: "does this change the resilience standard, the paved-road defaults, or the design-review checklist?" If yes, it becomes a tracked action item with an owner, not a suggestion. Independent of incidents, review the whole standard on a fixed cadence (quarterly is typical) so it doesn't silently drift from what the org's dependency graph actually looks like a year later.

## Produce the artifact

The artifact is three linked pieces for Northwind Commerce's order-and-refund platform (the same storefront → order API → refund logic → payments DB → payment-processor chain used elsewhere in this guide): a **tiering table**, a **resilience standard** specifying required mechanisms and config floors per tier, and the **design-review gate + exception policy** that enforces it, plus the **feedback-loop policy** that keeps it current.

**Part 1 — Service tiers by blast radius (excerpt):**

| Service | Tier | Blast radius if resilience mechanisms fail or are absent |
|---|---|---|
| Order & refund API → payment processor | 0 | Unbounded hang or retry storm against the payment processor risks Northwind's processor relationship (rate-limit ban, contract violation) and blocks checkout org-wide |
| Order API → inventory service | 0 | Inventory service is called by 6 other services; an unbounded/unjittered retry from any one caller can take it down for all of them |
| Refund API → notification service (email/SMS) | 1 | Failure delays a customer notification; no revenue or data-integrity impact if it fails open |
| Support tool → order-history read replica | 1 | Failure degrades an internal tool for support agents; no customer-facing impact |
| Analytics pipeline → data warehouse | 2 | Failure delays a dashboard; no operational or customer impact |

**Part 2 — Resilience standard: required mechanisms and config floors per tier:**

| Requirement | Tier 0 | Tier 1 | Tier 2 |
|---|---|---|---|
| Timeout on every outbound call | Mandatory, ≤ 2s per hop, deadline propagated end to end | Mandatory, ≤ 5s per hop | Mandatory, no fixed ceiling below 30s |
| Retry policy | Bounded attempts (≤3), exponential backoff + full jitter, org-shared retry budget per dependency | Bounded attempts (≤3), backoff + jitter | Bounded attempts, backoff recommended |
| Idempotency required before retries enabled | Yes — verified in design review | Yes | Recommended |
| Circuit breaker | Mandatory, thresholds reviewed against real dependency behavior | Mandatory, defaults acceptable | Optional |
| Bulkhead / isolated resource pool | Mandatory — cannot share a connection pool with a lower tier | Recommended | Not required |
| Fail-safe vs fail-open decision documented | Mandatory, per dependency, in design doc | Mandatory | Recommended |
| Chaos/game-day verification (L09) before launch | Mandatory for the critical path | Recommended | Not required |
| Review cadence | Quarterly | Semi-annual | Annual |

**Part 3 — Design-review checklist item (the gate, verbatim as it appears in the ADR template):**

```markdown
### Resilience Posture (required — do not skip)

- [ ] Service tier declared (0/1/2) with one-sentence blast-radius justification
- [ ] Every outbound call has a timeout; deadline propagation confirmed for
      multi-hop chains (link the deadline budget table)
- [ ] Retry policy stated per dependency: max attempts, backoff, jitter,
      retry budget. Idempotency of the retried operation confirmed.
- [ ] Circuit breaker required by tier? If yes, trip threshold + cooldown
      stated. If tier requires it and it's absent, an exception is attached.
- [ ] Bulkhead isolation confirmed for any tier-0 shared resource pool
- [ ] Fail-safe vs fail-open decision stated per dependency, with reasoning
- [ ] Reviewer: _________________  Sign-off date: _________
```

**Part 4 — Exception policy:**

> An exception may be granted only by a staff-plus engineer or the reliability/platform team — never by the requesting service's own author or their direct manager. Every exception requires: (1) a named owner, (2) an expiry date no more than 90 days out, (3) a documented compensating control (e.g., extra alerting in place of a missing circuit breaker, manual on-call review in place of an unverified retry budget). Exceptions past their expiry are treated as a standard violation and escalated in the next architecture review, not silently extended.

**Part 5 — Feedback-loop policy (the piece that keeps the standard from going stale):**

> Every incident postmortem includes a mandatory field: "Standard impact — does this incident indicate a gap in the paved-road defaults, the tiering table, or the design-review checklist above?" A "yes" answer creates a tracked action item owned by the reliability/platform team, due before the next quarterly standard review. Example: a retry storm against the inventory service in Q2, caused by three tier-0 callers retrying without a shared budget, resulted in adding "org-shared retry budget per dependency" as a new mandatory row for Tier 0 (reflected in Part 2 above) — not just a fix to the three offending services.

That five-part artifact is what makes resilience an *organizational* property: the paved road makes the safe path the easy path, the tiering table makes "how much rigor" a documented decision instead of a guess, the gate makes the decision checked instead of assumed, the exception policy makes deviation visible and time-boxed instead of silent, and the feedback loop makes every real incident permanently raise the floor instead of teaching the same lesson to one team at a time.

## Pitfalls

| Failure mode | What it looks like | Why it happens |
|---|---|---|
| **The Paved Road Nobody's On** | A beautifully engineered resilient HTTP client exists in the platform repo with three stars and one internal user | It's opt-in, not the default import path, and there's no migration push or deprecation timeline for the old unsafe client |
| **The Gate That's a Checkbox, Not a Check** | Every design doc has a "Resilience Posture" section, ticked, but no reviewer has ever pushed back on a vague answer like "retries: yes" | The gate exists as a template field, not as a reviewer's actual responsibility with named accountability |
| **Uniform Standard Applied to Every Tier** | The internal analytics job gets the same mandatory circuit-breaker-plus-bulkhead treatment as the payment-processor call | No tiering was done, or tiering was skipped because "just require everything everywhere" felt safer than making an actual risk call — see the Uniform Layers pitfall in the security guide for the identical shape of mistake |
| **The Standard Frozen at Launch** | The resilience standard doc hasn't changed in two years despite four resilience-related incidents in that window | No feedback-loop requirement tying postmortems to standard revisions; the doc is a one-time artifact, not a living one |
| **Exceptions That Never Expire** | Three tier-0 services have been running without a circuit breaker "temporarily" for over a year | No enforced expiry date, or exceptions granted by the same team requesting them instead of an independent approver |
| **Retry Budgets Set Per-Caller, Not Per-Dependency** | Nine services each have a "reasonable" individual retry budget against the inventory service; combined, they can still retry-storm it during an outage, because no one added the totals | The standard specified retry discipline per caller but never required a *shared* budget ceiling on the dependency's side — the org-wide view a single team can't have |
| **Paved Road Drifts From the Standard** | The shared client library's default timeout is 10s; the written standard says Tier 0 requires ≤2s | The library and the document are maintained by different people on different schedules, and nothing checks that the code matches the policy |
| **Gate Applied Only to New Services** | Every new service since the standard launched passes review; the five-year-old services that predate it, including a tier-0 one, were never brought into compliance | "Grandfather in" became permanent because no one owns retroactively auditing legacy services against a standard written after they shipped |
| **Postmortems Blame the Team, Not the Standard** | Every incident review ends with "that team should have added a circuit breaker," never "the standard should have required one by default" | Incident retros default to individual accountability instead of asking whether the paved road or the gate should have caught this before a human had to remember it |

## Terms used

- **paved-road-resilience-defaults** — a shared client library or service-mesh sidecar that ships timeout, retry-with-backoff-and-jitter, and circuit-breaker behavior already wired in, so the easiest way to make an outbound call is also the safe way, instead of resilience depending on every engineer independently remembering L02 through L05.
- **resilience-review-gate** — a mandatory, checked section of the design-review or ADR template requiring every new or materially changed service to declare its timeout budget, retry policy, circuit breaker config, and fail-safe/fail-open decision before it ships, with a named reviewer's sign-off.
- **org-wide-blast-radius-tiering** — classifying every service by what breaks if its resilience mechanisms fail or are missing (not by team size or how proud the team is of the code), then setting different required-mechanism floors per tier so rigor scales to actual risk instead of being applied uniformly everywhere.
- **exception-policy-and-tradeoff-owner** — the written rule for who may approve a service shipping below its tier's floor: never the requesting team itself, always with a named owner, an expiry date, and a documented compensating control, so deviation is visible and time-boxed instead of silent and permanent.
- **resilience-incident-feedback-loop** — the mandatory postmortem question "does this incident indicate a gap in the paved road, the tiering table, or the gate itself" — the mechanism that makes the standard learn from real failures instead of being a document frozen at the moment it was first written.
- **shared-fate-across-callers** (extended from L06's bulkhead reasoning) — a shared dependency inherits the worst resilience posture of any of its callers; nine well-behaved services can still be taken down by a tenth one with no retry budget, which is why retry and circuit-breaker discipline has to be an org standard, not a per-team choice.

## Going deeper

- **Sibling lessons**: This lesson is the synthesis point for the whole guide — every mechanism from [L02 — Timeouts and Deadline Propagation](./L02-timeouts-deadline-propagation.md) through [L09 — Proving Resilience](./L09-proving-resilience-chaos-game-days.md) becomes a row in the standard's requirement table above. [L01 — Everything Fails](./L01-assume-failure-mindset.md) is the founding mindset this lesson turns into a repeatable, enforced org process instead of one engineer's personal discipline. [L05 — Circuit Breakers](./L05-circuit-breakers-fail-fast.md) and [L06 — Bulkheads](./L06-bulkheads-blast-radius.md) are the closest siblings in spirit — this lesson takes their per-service containment logic and applies it one level up, to decide how much containment a whole *tier* of services owes each other before a single line of code ships. [L09 — Proving Resilience](./L09-proving-resilience-chaos-game-days.md) supplies the verification step (chaos/game days) that the standard in Part 2 requires for Tier 0 before launch.
- **Corpus guides**: `../sre-reliability-engineering/_index.md` for SLOs and error budgets as the quantitative backbone a resilience standard's tiers should ultimately trace back to. `../incident-response/_index.md` for the postmortem process this lesson's feedback loop plugs into — the "standard impact" field only works if postmortems already exist and are trusted. `../slos-and-alerting/_index.md` for wiring circuit-breaker state, retry exhaustion, and shed rate (from L09) into the same alerting surface the org already watches. `../distributed-systems/_index.md` and `../microservices/_index.md` for why shared dependencies and cross-team call graphs are the default architecture this standard has to govern, not the exception. `../backend-architecture-patterns/_index.md` for where a paved-road client or service-mesh sidecar physically lives in the stack. `../message-queues/_index.md` for how retry, backoff, and dead-letter handling extend to asynchronous call paths, not just synchronous RPC. `../system-design/_index.md` for placing this standard inside the broader set of org-wide non-functional requirements a staff+ engineer is expected to define. `../processes/_index.md` for the design-review and ADR mechanics the gate in Part 3 has to attach to. `../threat-modeling/_index.md` for the parallel org-wide standardization move made in the security-focused guides in this corpus — the same tiering-plus-gate-plus-exception shape, applied to a different kind of failure.
