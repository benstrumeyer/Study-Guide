# Deploy Mechanics: Rolling, Blue-Green, Canary, and Draining
> The mechanism that puts new bytes on the fleet decides how long old and new code overlap, and whether a request gets dropped on the way.

**Tier:** 4/10 - Deploy Mechanics | **Lesson handle:** `deploy-mechanics-rolling-blue-green-canary`

## Intuition

Lesson 1 established that a live system can never change atomically — there's always a window where some fraction of your fleet runs old code and some runs new code. Lesson 2 gave you the discipline for surviving that window at the level of a single change (expand, migrate, contract). This lesson is about the window itself: the mechanical act of pushing a new build to a running fleet.

Think of it like renovating a restaurant that never closes. You have choices. You can wall off one dining room, renovate it while the other stays open, then swap which one customers are seated in (blue-green). You can renovate one table at a time while the rest keep serving (rolling). You can renovate a single table, seat your least risk-averse regulars there first, and watch how it goes before touching the rest (canary). In every case, the hard part isn't the renovation — it's making sure nobody gets seated at a table mid-hammer-swing, and nobody's water glass gets orphaned when their table closes for work. That's draining and health-checking.

Deploy mechanics don't remove the coexistence problem. They control its *shape*: how many old-version and new-version instances exist simultaneously, for how long, and how much traffic each one is allowed to see while that's true. Get the shape wrong and it doesn't matter how carefully you designed your parallel change — requests still get dropped, connections still get severed mid-flight, and half your fleet answers a client with a payload shape the other half doesn't understand yet.

## What's actually happening

A deploy is really three separate problems wearing one trenchcoat:

**1. How does new code get onto machines that are currently serving traffic?**
You can't just `kill -9` a process and swap the binary — anything in flight dies. Every real deploy mechanism answers this the same way at its core: bring up a new instance, wait until it's actually ready (not just "started" — ready to serve, meaning it passed its own health check and has warmed whatever it needs to warm), point some or all traffic at it, then stop sending traffic to an old instance and let it finish what it's already doing before killing it. That's the whole game. Rolling, blue-green, and canary are three different traffic-shaping policies wrapped around this same bring-up/drain-down primitive.

**2. How much of the fleet is on new code at any given moment, and for how long?**
This is the coexistence window from Lesson 1, made concrete and measurable. A rolling deploy across 50 instances updating one at a time might leave you with a 2%-then-4%-then-6%... mixed fleet for several minutes. A blue-green deploy might have a near-zero mixed window (or none at all, if the switch is one atomic router flip) — but the two full-size environments existed the whole time, mixed or not, because blue-green's promise is about the *switch* being atomic, not about avoiding a period where old and new both exist. A canary might hold 5% of traffic on new code for hours while you watch dashboards.

This number matters directly to Lesson 2's discipline: every expand-migrate-contract step has to survive being run *during* this window, because the window is guaranteed to happen every time you ship, whether or not you're mid-migration.

**3. How do you stop traffic from being lost at the edges of that window?**
This is draining. When an instance is about to stop receiving traffic (because it's being replaced, or because the router is shifting weight away from it), two things have to happen in order: first, tell the load balancer or service mesh to stop routing *new* requests to it; second, let it finish the requests it already has before killing the process. Skip step one and you keep sending new work to something that's about to disappear. Skip step two and you sever in-flight requests, TCP connections your health checker already validated as fine.

The reason this lesson exists as its own rung, distinct from expand-migrate-contract, is that deploy mechanics are the thing that's true on *every single deploy*, migration or not. You could ship a build with zero schema or API changes and still cause an outage purely from bad draining or a health check that lies. Conversely, a perfectly designed parallel-change migration still needs a deploy mechanism underneath it to actually reach production without dropping requests. This rung is the substrate the other rungs sit on.

### The three shapes, compared

| Strategy | Coexistence window | Blast radius if new build is bad | Rollback speed | Infra cost | Best for |
|---|---|---|---|---|---|
| **Rolling** | Long (minutes), gradually shrinking old fraction | Grows with % rolled before you notice | Slow — must roll backward the same way | Low — reuses existing fleet capacity | Routine deploys, homogeneous fleets, no need to test with real traffic first |
| **Blue-green** | Short or none at steady state, but two full environments coexist during the deploy | All-or-nothing — a bad flip hits 100% of traffic at once | Fast — flip the router back | High — you run 2x capacity during the switch | Changes you want an instant, total rollback for; environments where "just swap it back" beats "roll it back" |
| **Canary** | Long and deliberate (you control it) | Small and bounded — capped at the canary's traffic share | Fast for the canary slice, but anyone already fully rolled out isn't covered | Medium — one or a few extra instances, not a full second fleet | Changes with real behavioral risk you want to observe under live traffic before committing the whole fleet |

> **Common misconception:** "Blue-green means zero downtime and rolling means some downtime." Both, done correctly, are zero-downtime — that's table stakes for all three strategies in this lesson. The real axis they differ on is the *shape and length of the coexistence window* and how much traffic is exposed to a bad build before you find out. Blue-green doesn't avoid coexistence — it runs two complete environments side by side; it just makes the *cutover* a single atomic step instead of a gradual one.

### Rolling deploys

You replace instances a few at a time — one, or a small batch, or a percentage — waiting for each batch to pass health checks before moving to the next. At any moment during the rollout, some requests are answered by old code and some by new code, split roughly according to how much of the fleet has turned over. This is the default in Kubernetes (`RollingUpdate` strategy), most managed platforms, and most homegrown deploy scripts.

The mixed-fleet window here is the most direct, visceral proof of Lesson 1's claim. It's not hypothetical or edge-case — it's the literal, guaranteed state of your system for the entire duration of every rolling deploy you've ever run. If your API response shape changed in a way an old client (or an old server instance, in a service-to-service call) can't parse, a rolling deploy will surface that bug reliably, because for a while, both shapes are live and a random subset of requests hits each one.

### Blue-green deploys

You maintain two complete, independent production environments — call them blue and green. At any time, one is "live" (receiving real traffic) and one is idle or serving only internal/synthetic traffic. To deploy: stand up the new version fully in the idle environment, run whatever validation you want against it while it's not customer-facing, then flip the router (DNS, load balancer target group, service mesh route) so all traffic goes to the newly-updated environment. The formerly-live environment becomes idle, ready to be the target of the *next* deploy — or, more usefully, ready to be flipped back to instantly if the new version misbehaves.

The appeal is the rollback story: reverting is "point the router back," not "redeploy the old artifact and wait for it to roll out." That's minutes turned into seconds. The cost is that you're paying for two full environments (at least during the transition, sometimes permanently), and you still need draining discipline at the flip: in-flight requests against the old environment need to finish before you tear it down, and if you're doing a hard cutover rather than a weighted shift, the flip itself needs to be a single atomic operation from the client's point of view or you've just built a rolling deploy with extra steps.

Blue-green doesn't inherently give you a gradual canary-style traffic ramp — the flip is typically all-or-nothing. Some infrastructure lets you weight traffic between blue and green gradually, which blurs the line into canary territory; the pure form is a single switch.

### Canary deploys

You deploy the new version to a small subset of the fleet — sometimes literally one instance — and route a small, deliberate slice of real production traffic to it (5%, 1%, sometimes traffic from internal users or a specific region first). You watch error rates, latency, business metrics, whatever your abort criteria are (Lesson 8 will formalize abort criteria for flagged cutovers; the same instinct applies here at the infra level). If the canary looks healthy, you widen the slice — 5% to 25% to 100% — either manually or via automated progressive delivery. If it looks unhealthy, you pull it back to zero and you've contained the blast radius to whatever fraction saw it.

Canary is the only one of the three strategies that treats "watch it under real load before trusting it" as a first-class step rather than something bolted on afterward. It costs you time (you're deliberately not rushing to 100%) and it costs you a bit of operational complexity (weighted routing, metric comparison between canary and baseline), but it's the strategy built specifically for changes where you're not fully sure how the new code will behave — which, per Lesson 1's framing, describes almost every non-trivial deploy.

These three aren't mutually exclusive in practice. A common real-world composite: canary a small slice first to catch catastrophic failures cheaply, then, once confident, roll the rest out with an ordinary rolling deploy. Or run blue-green for the instant-rollback guarantee, but ramp the green environment's traffic share gradually rather than flipping 0-to-100 in one step, borrowing canary's gradualism.

### Draining and health checks: the plumbing underneath all three

Every strategy above depends on two pieces of plumbing working correctly. Get either wrong and it doesn't matter which strategy you picked.

**Health checks** answer "is this instance ready to receive traffic?" and, continuously, "is it still healthy?" A naive health check that returns 200 the instant the process starts listening will route traffic to an instance before it's actually warmed up — before its connection pools are established, before its caches are populated, before whatever else "ready" means for your service. That produces a burst of slow or failed requests at the start of every deploy, which looks exactly like the coexistence problem but is actually a self-inflicted readiness bug. The fix is a readiness check distinct from a liveness check: liveness asks "should this instance stay in the fleet at all," readiness asks "should this instance receive new work right now," and they can and should disagree — an instance can be alive but not ready (still warming up, or intentionally draining).

**Draining** is the shutdown-side mirror of readiness. When an instance is about to be removed — because a rolling deploy is replacing it, or a canary is being pulled back, or blue-green is retiring the old environment — the sequence has to be:

1. Mark the instance not-ready (or remove it from the load balancer's target list). New requests stop arriving.
2. Wait for in-flight requests to finish. This has to be a real wait with a bounded timeout, not an assumption — long-running requests, streaming connections, and background work kicked off by a request all need to be accounted for.
3. Only after that, terminate the process.

Skip step 1 and you have a race: requests keep arriving right up until the process dies, some tiny fraction inevitably lands in the gap and gets a connection-reset error. Skip step 2 and you sever work that was already accepted and promised a response — from the client's perspective this is indistinguishable from the server just crashing.

```mermaid
sequenceDiagram
    participant LB as Load Balancer
    participant Old as Instance (old version)
    participant New as Instance (new version)

    Note over LB,New: Deploy begins — new instance starts
    New->>New: boot, warm caches, open pools
    New-->>LB: liveness OK, readiness NOT YET
    New->>New: readiness check passes
    New-->>LB: readiness OK
    LB->>New: begin routing new requests
    Note over LB,Old: Old instance still serving too — coexistence window
    LB->>Old: stop routing NEW requests (mark not-ready)
    Old->>Old: finish in-flight requests
    Old-->>LB: drain complete (or timeout)
    LB--xOld: terminate
    Note over LB,New: Old instance retired, new instance fully live
```
**Caption: nothing gets killed until it stops receiving new work and finishes what it already has — readiness gates the start, draining gates the end.**

Connection draining specifically matters for long-lived connections — WebSockets, gRPC streams, SSE, long HTTP requests — where "finish in-flight work" might mean minutes, not milliseconds. A drain timeout that's too short for your workload will forcibly kill connections that were about to complete cleanly; that's a self-inflicted version of the exact severed-connection problem draining exists to prevent. Size the timeout to your slowest legitimate request, not your median one.

### Choosing a strategy is a risk decision, not a technology decision

None of rolling, blue-green, or canary is intrinsically "better" — the decision runs through the same question every rung in this ladder returns to: how much uncertainty does this specific change carry, and what's the cost of being wrong for a while?

```mermaid
flowchart TD
    A["How confident are you<br/>in this build?"] -->|Routine, well-tested,<br/>low behavioral risk| B[Rolling]
    A -->|Meaningful behavioral risk,<br/>want to observe under real traffic| C[Canary]
    A -->|Want instant total rollback<br/>regardless of confidence| D[Blue-green]
    C --> E{Canary healthy?}
    E -->|Yes| F[Widen traffic gradually to 100%]
    E -->|No| G[Pull back to zero,<br/>fix, retry]
```
**Caption: the choice is driven by how much you trust the build and how fast you need to be able to undo it, not by which tool is "modern."**

## The workflow (copy this)

1. **Pick your health check semantics before you pick your deploy strategy.** Define liveness (should this instance exist) and readiness (should this instance get new traffic) as separate checks. If your platform only supports one check, treat it as readiness and accept a slower, more conservative liveness story.
2. **Set a drain timeout sized to your slowest legitimate request or connection**, not your median. If you have long-lived connections (streaming, WebSockets), give the drain step enough time for those to complete naturally, or design a graceful "please reconnect elsewhere" signal for them.
3. **Choose the strategy per change, not once for the whole org.** Routine, low-risk deploys: rolling. Anything you'd want to instantly and fully revert: blue-green. Anything you're not fully confident in the behavior of: canary, widened gradually.
4. **Confirm the coexistence window is survivable *before* you deploy**, not after — this is where Lesson 2's discipline plugs in. Ask: if half my fleet is on the old version and half on the new version for the next N minutes, does anything break? If the answer is "yes, unless the schema/API change ships in a separate, prior step," you have an ordering dependency — go do that expand step first, as its own deploy.
5. **Watch the right signals during the rollout**, not just "did it start." Error rate, latency, and any canary-specific business metric, compared against a baseline (the still-old instances, or historical norms) — not just an absolute threshold.
6. **Have an explicit, pre-decided abort action** — pause the rollout, shift weight back to zero, or flip the router back — and know who/what triggers it before you start. Deciding this mid-incident is slower and worse than deciding it in advance.
7. **After the rollout completes, confirm the old version is actually gone**, not just unreachable from the load balancer. Straggler instances that missed the drain (stuck in a bad state, a manual box someone forgot about) are a classic source of "why is 0.1% of traffic still getting the old response shape" bugs weeks later.

## Produce the artifact

Take a service you actually run (or a hypothetical one modeled closely on something real — a stateless HTTP API behind a load balancer, three to five instances). Write down, concretely:

- Which deploy strategy you use today (or would use) for a routine, low-risk change, and why.
- Which strategy you'd escalate to for a change you're genuinely unsure about — a new dependency version, a behavioral change to a hot code path, anything where "it passed CI" doesn't fully reassure you.
- Your actual readiness check: what does it verify, and what's one thing currently *not* verified that could cause a "started but not actually ready" instance to receive traffic?
- Your actual drain timeout value, and the single slowest legitimate operation your service performs — is the timeout longer than that operation takes? If you don't know either number, that's the finding: go find them.
- One sentence naming your abort trigger for a canary or gradual rollout: what specific metric, at what threshold, causes an automatic or immediate manual rollback?

This doesn't need to be a polished runbook — five or six honest sentences that show you've actually looked at your own numbers, not generic best practices, is the goal.

## Pitfalls

- **Treating "process started" as "ready for traffic."** The classic self-inflicted deploy blip. Fix with a real readiness check that verifies warm state, not just an open port.
- **No drain step at all — traffic is cut immediately when an instance is marked for removal.** This looks fine in low-traffic testing and causes visible errors under real load, because real load always has something in flight at the moment of the cut.
- **Drain timeout too short for your actual workload.** You built the drain step, but sized it off intuition rather than your slowest real request, so it still severs connections — just fewer of them, which makes the bug intermittent and harder to find.
- **Blue-green without draining the retiring environment.** Teams sometimes assume the atomic router flip means the old environment can be torn down immediately. The flip moves *new* traffic; requests already in flight against the old environment when the flip happens still need to finish.
- **Canary that never gets watched.** Standing up a canary and routing 5% of traffic to it does nothing if nobody (or nothing automated) is comparing its error rate to baseline. A canary with no comparison is just a rolling deploy that goes slower for no benefit.
- **Forgetting the coexistence window applies even when nothing "migration-shaped" changed.** A pure refactor, a dependency bump, a config default — any of these can behave differently under new code, and a rolling deploy will run old and new side by side regardless of whether you think of this as a "migration." The deploy mechanism doesn't know or care what changed.
- **Assuming blue-green's instant-flip rollback also un-does data written by the new version.** If the new code wrote anything (new-shape rows, cache entries, published events) before you flipped back, the rollback of *code* didn't roll back *data*. Deploy-level rollback and migration-level rollback are different guarantees — this rung only covers the former; Lesson 8 covers the latter.

## Terms used

- **Coexistence window** — the period during a deploy when old-version and new-version instances are both live and both receiving traffic. Introduced in Lesson 1; this lesson controls its shape.
- **Rolling deploy** — replacing fleet instances a few at a time, gradually shifting the old/new traffic split over minutes.
- **Blue-green deploy** — maintaining two full environments and cutting traffic from one to the other via a router-level switch.
- **Canary deploy** — routing a small, deliberate slice of production traffic to the new version first, observing it, then widening.
- **Readiness check** — a health check answering "should this instance receive new traffic right now," distinct from liveness.
- **Liveness check** — a health check answering "should this instance continue to exist / not be restarted."
- **Draining** — the shutdown sequence of stopping new traffic to an instance, then waiting for its in-flight work to finish before terminating it.
- **Drain timeout** — the maximum time allotted for in-flight work to finish during draining before the instance is forcibly terminated anyway.
- **Progressive delivery** — the general practice of shifting traffic to a new version gradually and automatically based on observed health, of which canary is the most common form.
- **Abort criteria** — pre-agreed conditions (metric + threshold) under which a rollout is halted or reversed, decided before the rollout starts rather than during an incident.

## Going deeper

- Kubernetes' documentation on `RollingUpdate` strategy, readiness/liveness probes, and `terminationGracePeriodSeconds` is a concrete, widely-applicable reference for how this plumbing is implemented in a real orchestrator — worth reading even if you don't run Kubernetes, since the concepts transfer directly to any load-balanced fleet.
- Look up how your specific load balancer or service mesh implements "connection draining" or "deregistration delay" (the terms vary by vendor) — the mechanism is universal, the exact knobs and default timeouts are not, and the defaults are often too short for anything but the simplest request shapes.
- The concept of progressive delivery (canary plus automated metric-based promotion/rollback) is worth exploring once you're comfortable with manual canaries — tools in this space automate the "watch it, then widen it" loop this lesson describes by hand.

## Check yourself

1. Why is it inaccurate to say "rolling deploys cause downtime, blue-green deploys don't"?
2. A service has a readiness check that returns 200 as soon as the process binds its port. What specific failure mode does this cause during a rolling deploy, and why?
3. You're doing a blue-green deploy and flip the router from blue to green. Is it now safe to immediately terminate blue? Why or why not?
4. Your canary is sitting at 5% traffic with no automated or manual comparison against baseline metrics. What's wrong with this setup, even if the canary build happens to be fine?
5. A drain timeout is set to 5 seconds, but the service has a streaming endpoint where legitimate connections can stay open for 2 minutes. What will happen during every deploy, and how would you fix it?

<details><summary>Answers</summary>

1. Both are zero-downtime when implemented correctly — the real difference is the *shape* of the coexistence window (rolling: gradual, minutes-long, partial-fleet mix; blue-green: two full environments coexist, but the traffic cutover itself is typically a single atomic switch) and how much traffic a bad build is exposed to before detection, not whether downtime occurs.
2. It causes traffic to be routed to instances before they're actually warmed up (connection pools not established, caches not populated), producing a burst of slow or failing requests early in the deploy — a self-inflicted readiness bug that mimics the coexistence problem but is actually a health-check design flaw.
3. Not necessarily. Requests that were already in flight against blue at the moment of the flip need to finish first — blue needs to be drained (stop new traffic, wait for in-flight work) before being terminated, just like any other retiring instance.
4. A canary nobody is watching or comparing to baseline provides no actual safety benefit — it's just a slower rollout. The value of canary comes specifically from observing it under real traffic and using that observation to decide whether to widen or abort; without the watching step, you've paid the time cost with none of the risk-reduction benefit.
5. Every deploy will forcibly sever legitimate long-lived streaming connections at the 5-second mark, even though those connections were behaving correctly — this looks like an intermittent bug to clients rather than an obvious outage. Fix: size the drain timeout to the slowest legitimate operation (here, at least the streaming endpoint's typical/max duration), or design a graceful reconnect/handoff signal for long-lived connections instead of relying purely on the timeout.

</details>

## TL;DR

- A deploy is: bring up new instances, wait for real readiness (not just "started"), shift traffic, drain old instances, then terminate them. Every strategy is a policy layered on this same primitive.
- **Rolling**: gradual instance-by-instance replacement, mixed fleet for minutes, cheap, slow rollback.
- **Blue-green**: two full environments, atomic traffic switch, near-instant rollback, double the infra cost during transition.
- **Canary**: small deliberate traffic slice on new code first, watched against baseline, widened or aborted — the only strategy built to observe real behavior before committing the fleet.
- All three are zero-downtime when done right; they differ in coexistence window shape and blast radius, not in whether downtime happens.
- Readiness checks (should this get new traffic) and liveness checks (should this exist) are different questions — conflating them causes traffic to hit unwarmed instances.
- Draining is: stop new traffic, wait for in-flight work to finish, then terminate — skip either half and you sever live requests.
- Drain timeout must be sized to your slowest legitimate request or connection, not your median.
- The coexistence window this rung produces is exactly what Lesson 2's expand-migrate-contract discipline has to survive — this rung and that one are two halves of the same problem.
- Pick strategy per change based on confidence in the build and how fast you need to be able to undo it — not as a one-time org-wide default.
