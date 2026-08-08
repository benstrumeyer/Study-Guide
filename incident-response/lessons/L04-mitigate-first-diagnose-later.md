# L04 — Mitigate First, Diagnose Later

> **The discipline that separates a 20-minute incident from a 4-hour one**: stop the bleeding before you study the wound — reduce user-visible harm now, then understand why it broke.

**Tier:** Novice  ·  **Lesson handle:** A mitigation-levers inventory for a system you know, plus a written paragraph applying "what changed?" to a plausible incident — naming the symptom, the most likely recent change, and why undoing it first beats diagnosing even though it feels unsatisfying.

---

## Intuition

Imagine a pipe bursts in your house at 2 a.m. Water is sheeting across the basement floor. It is cold, loud, and getting worse by the second.

Here is what you do not do: pull out your phone, open a plumbing-diagnosis YouTube video, and start examining the fitting to figure out whether it failed because of pipe age, pressure surge, installation error, or a manufacturer defect. That investigation is real and eventually necessary. But while you are conducting it, the water is rising. The drywall is soaking. The electrical panel is getting wet.

What you do is find the shutoff valve — probably the one near the meter — and turn it. You do not need to understand what failed in order to stop the flow. The valve does not care why the pipe burst. You turn it, the water stops, and now you have time to look at the problem from dry ground.

That shutoff valve is your rollback. Your feature flag. Your failover. Your "drain the bad node" button. Every one of these is a way to cut off the harm without understanding the cause.

The instinct to diagnose first is nearly universal among engineers, and it is nearly always wrong during a live incident. Engineers are pattern-matchers. We are trained to find the root cause, understand the mechanism, and fix it correctly. That instinct is what makes us good at our jobs on any given Tuesday. But it is a liability at 2 a.m. when users cannot log in, orders are failing, and every passing minute is measurable damage. The instinct to understand before you act will add an hour to an incident that could have been over in twenty minutes.

This lesson is about building the counter-instinct. Not the instinct to act blindly — the instinct to ask "what can I undo?" before you ask "what went wrong?"

---

## What's actually happening

### Mitigation and root-cause analysis are two different jobs

It helps to define these cleanly because most engineers conflate them.

**Mitigation** is any action that reduces or stops user-visible harm right now, regardless of whether you understand the cause. A mitigation does not have to fix anything. It does not have to be pretty. It does not have to address the underlying bug. Its sole job is to get users out of the bad state as quickly as possible. A rollback is a mitigation. Disabling a feature flag is a mitigation. Failing over to another region is a mitigation. Scaling up your application servers to handle an unexpected load spike is a mitigation. Shedding load by dropping requests above a threshold is a mitigation. None of these require you to understand why the problem happened.

**Root-cause analysis** (RCA) is the slower, careful work of understanding what actually went wrong — what conditions existed, what changed, what sequence of events led to the failure, and what systemic factors allowed those conditions to combine in a harmful way. RCA is what produces durable fixes. It is what you write up in the postmortem. It is where the long-term improvement lives.

Both jobs are real and both matter. But they have different urgency profiles. Mitigation is urgent. RCA is important. During a live incident, urgent wins.

The failure mode that turns a 20-minute incident into a 4-hour one is treating these two jobs as if they must happen together, in the same breath, by the same person, in that order. They do not. RCA can wait until the users are no longer suffering. Mitigation cannot.

### The "what changed?" default

Most production incidents trace to a recent change. Not all — hardware fails spontaneously, traffic patterns shift organically, dependencies outside your control break — but the majority of incidents in a well-run system are caused by something that was different an hour ago than it was yesterday.

That recent change might be:
- A code deploy that went out in the last deployment window
- A configuration change pushed via your config management system
- A feature flag that was flipped for a larger audience
- A dependency that released a new version and your system pulled it in
- A scheduled job that ran for the first time, or ran differently than expected
- A traffic event — a marketing email going out, a sale starting, a third-party integration going live

"What changed?" is the single most useful question at the start of a live incident. Not because it always finds the cause — sometimes the answer is "nothing obvious" — but because when it does find something, you have a rollback candidate immediately. You do not need to understand what the change broke. You do not need to reproduce the bug. You do not need to read the diff. You just need to undo the change and watch whether the symptoms clear.

The critical insight here is that you can undo a change without understanding it. The change went in. The incident started. Rolling back the change costs you the work of reverting it — usually minutes — plus whatever risk the rollback itself carries. An unneeded rollback that turns out to have been harmless costs you a deploy cycle and some embarrassment. A needed rollback that you deferred because you wanted to understand the bug first can cost you hours while users suffer.

```mermaid
flowchart TD
    A["Symptom appears"] --> B{"What changed<br/>recently?"}
    B -->|"Found a candidate<br/>(deploy, flag, config)"| C["Undo the change"]
    B -->|"Nothing obvious"| D["Reach for another<br/>mitigation lever"]
    C --> E{"Did symptoms<br/>clear?"}
    E -->|Yes| F["Mitigated —<br/>diagnose later"]
    E -->|No| D
```
*"What changed?" is the first branch, not the whole procedure — it fails closed into the other mitigation levers when nothing recent stands out.*

### Why you do not need to understand the bug to undo the change

This trips people up. The mental model that blocks action goes something like: "I shouldn't roll back until I understand what the bug actually is, because what if the rollback makes things worse?" or "I should at least read the diff before reverting so I know what I'm undoing."

These feel like reasonable cautions. They are usually not. Here is why:

The risk profile of a rollback is almost always lower than the risk profile of continuing to debug while the incident is live. A rollback takes you from a state you know is broken to a state you know was working. You may not know what was in the broken state, but you know the direction of travel is toward stability. Continuing to diagnose while the system is behaving badly keeps you in an unknown broken state for longer, while you also risk well-meaning responders making additional changes that compound the confusion.

There are real exceptions. Rollbacks can fail if the new deploy included a database migration that cannot be reversed without data loss. A rollback might break something that was depending on a new behavior introduced by the change. The deploy pipeline itself might be broken, making rollback unavailable or risky. These are real edge cases and they shift the calculation. But they are exceptions, not the default, and you should know your system well enough to recognize them quickly. The default assumption should be: rollback is available, rollback is reversible, rollback is the first lever to reach for.

### The full spectrum of mitigation levers

Rollback is not the only tool. The right lever depends on what kind of incident you are looking at and what your system can do. A competent responder knows their mitigation inventory before the incident happens, not during it.

**Rollback** reverts a service to a previous known-good artifact. It undoes the most recent deploy. It is the most common mitigation for incidents caused by code changes. The speed of a rollback depends on how your deployment pipeline is built; teams with one-click rollbacks use this early and often, while teams with 30-minute deploy cycles are forced to think harder about other levers.

**Feature flag off** disables a specific feature or code path at runtime without a deploy. A feature flag is a targeted mitigation — instead of reverting the whole deploy, you can flip off the specific thing that is misbehaving. This is faster than a rollback when your deployment pipeline is slow, and it is safer when the deploy contained multiple changes and you are not sure which one is the culprit. The catch is that you need to have instrumented the code with flags in the first place. Teams with mature flag infrastructure treat this as a first-resort mitigation; teams without it cannot use it at all.

Mitigating this way is usually a single write to the flag's config, not a deploy:

```json
{
  "flag": "new-checkout-flow",
  "enabled": false,
  "rollout_percentage": 0,
  "changed_by": "ops-lead@example.com"
}
```

**Regional failover** shifts traffic from an unhealthy region to a healthy one. If your system runs in multiple regions and one of them is experiencing a localized failure — a cloud provider zone is degraded, a database replica is overloaded, a network path is having trouble — routing traffic away from that region can mitigate user harm in seconds. The users in the affected region might see slightly higher latency as requests route around the problem, but they are no longer failing. Failover requires that you have multi-region infrastructure and the runbooks to execute it. It is not a free lever; you have to build it first.

**Drain and remove a bad node** takes a specific instance out of rotation. If one application server is returning errors — misbehaving due to a memory leak, a local configuration problem, a corrupted filesystem — removing it from the load balancer pool stops it from serving traffic while the rest of the fleet continues normally. Kubernetes and modern orchestration systems make this relatively straightforward. The blast radius of draining a node is much smaller than a full rollback; you are only removing capacity, not reverting code.

**Scale up** adds capacity to handle elevated load. If the incident is caused by load that exceeds current provisioning — a traffic spike, a slow query that is blocking more requests than usual, a batch job that is consuming more resources than expected — adding more instances or increasing resource allocations can bring the system back into a healthy operating range. This is a mitigation, not a fix; the underlying cause is still there. But it can restore availability while you figure out the real problem. Auto-scaling handles this automatically in many systems, which is one reason well-configured auto-scaling counts as a mitigation lever even if a human does not have to pull it.

**Shed load / rate limiting** intentionally drops or queues requests above a threshold to protect the core system from becoming completely overwhelmed. If a system is at the edge of falling over entirely, shedding the marginal traffic gracefully — returning a polite error or queuing non-critical requests — can keep the most important functionality working. A degraded-but-partially-working system is usually better than a completely down one. This is sometimes called "graceful degradation" and it requires that you have designed your system to know which functionality is load-shedding-safe and which is not.

**Graceful degradation more broadly** is the idea that you can deliberately turn off or reduce the quality of less-critical functionality to protect the core experience. If your recommendation engine is slow and dragging down page load times, you can serve pages without recommendations. If your image-processing pipeline is backed up, you can serve a placeholder. If a third-party API is failing, you can fall back to cached data. Graceful degradation requires that you have designed these fallback paths in advance, but when they exist they are fast, targeted mitigations.

### Mitigation is cheap and reversible relative to outage

Here is the economic logic that should drive the decision.

An unneeded rollback costs: the time to execute the rollback (minutes for a fast pipeline, longer for a slow one), the cost of re-deploying the reverted change later once you understand and fix the bug, and some minor embarrassment if it turns out the rollback was not needed and the incident cleared on its own.

A delayed mitigation costs: every minute of user impact for as long as the diagnosis takes, plus the compounding risks of additional changes made to a live broken system, plus responder fatigue and cognitive overhead that degrades decision quality over time, plus stakeholder anxiety that grows with silence.

Almost every time, the unneeded rollback is cheaper than the delayed mitigation. The math is not subtle. The reason engineers delay mitigation anyway is psychological, not logical. It feels unsatisfying to undo your own work without understanding why it broke. It feels like admitting defeat, or like being careless about what goes into production. It feels like you are just kicking the can down the road.

All of that is true in a normal, non-urgent context. During a live incident it is beside the point. The point is that users are suffering right now. The rollback is reversible. The outage is not.

### Mitigation versus resolution: a distinction worth keeping

Mitigation stops the harm. Resolution fixes the system properly.

If you have a memory leak in a service and you scale up to add more instances, you have mitigated — you have bought time — but you have not resolved the incident. The leak is still there. Those instances will eventually hit the same problem. Resolution requires finding and fixing the leak.

This distinction matters because there is a real failure mode where a team mitigates, calls the incident resolved, goes to bed, and wakes up to find the same incident three hours later because the underlying cause was never addressed.

When you mitigate, you need to be explicit — to yourself and to your team — that the system is mitigated, not resolved. The incident is still open. The underlying work still needs to happen. You have bought time to do that work in a calm, non-emergency context, which is the right place to do it. But you have not closed the book.

Rung 1 of this guide introduced this distinction. Mitigation reduces harm; resolution restores health. A skilled responder keeps this line visible throughout the incident so the team does not fall into the trap of declaring victory too early.

---

## The workflow (copy this)

This is the sequence to run during a live incident once you have established what the impact is and who is responding.

**Step 1: Confirm the impact is real and ongoing.**
Before you do anything irreversible, make sure you are responding to an actual, currently-active user impact. Check the key health signals for your service. Look at error rates, latency, success rates. If the alert was a flap and the system has already recovered, you may not need to mitigate anything — but you still need to understand why it happened briefly.

**Step 2: Name the user harm in plain language.**
"Users cannot complete checkout." "The API is returning 500s for all authenticated requests." "Latency on the search endpoint is above 10 seconds." This forces specificity and helps you choose the right mitigation lever. "Things seem slow" is too vague to act on. "The search service P99 latency is 12 seconds versus a normal baseline of 400ms" tells you which lever to reach for.

**Step 3: Ask "what changed?" immediately.**
Look at your deployment history, your config change log, your feature flag history, your dependency update log. What happened in the last hour? The last four hours? If you see a recent change that touched the affected service or a service it depends on, that is your rollback candidate. You do not need to read the diff or understand the change. You need to note that it exists.

**Step 4: List your available mitigation levers for this specific impact.**
Run through the inventory mentally or out loud: Can I roll back? Is there a feature flag covering the affected code path? Can I failover to another region? Is there a bad node I can drain? Can I scale up? Can I shed load? Not all levers are available for every incident. Name the ones that are.

**Step 5: Choose the fastest lever with acceptable risk.**
In most cases, this is "roll back the most recent change." The reasoning is not that the most recent change is definitely the cause — it might not be — but that it is the most likely candidate and the rollback is reversible. If rollback is unavailable or the risk profile is genuinely high (a migration that cannot be cleanly reversed, for example), move to the next fastest lever.

**Step 6: Execute the mitigation.**
One person executes. Announce to the response channel what you are doing and when, so other responders can watch for symptoms changing. "Rolling back service-auth to the previous artifact, expected completion in two minutes." Then do it.

**Step 7: Observe whether symptoms clear.**
Watch your dashboards. Did the error rate drop? Did latency come back down? If yes, you have successfully mitigated. The incident is now in a stable-but-not-resolved state. If no, the rollback did not fix it, and you have learned something: the most recent change was probably not the cause. Now move to the next lever on your list or to diagnosis.

**Step 8: When mitigated, declare it explicitly and shift to diagnosis.**
"The service is mitigated as of 2:14 a.m. Error rates are back to baseline. The incident is still open; we are investigating root cause." Now — and only now — do you start looking at why it happened. You are now doing this from safety, with time, with a healthy system under you, which means you will do it better.

---

## Produce the artifact

Below is the template. Fill in the left column for a specific system you know. This should take ten to fifteen minutes and produce something you can reference in a real incident.

```
MITIGATION LEVERS INVENTORY — [Service Name]
======================================================

1. ROLLBACK
   How: [e.g., "one-click via deploy pipeline UI at pipeline.example.internal"]
   Time to take effect: [e.g., "~4 min from trigger to traffic shift"]
   Risk notes: [e.g., "safe if no DB migration in the deploy; check migration log first"]
   Command / link: [specific runbook or UI path]

2. FEATURE FLAG OFF
   How: [e.g., "LaunchDarkly dashboard > toggle flag off for target key"]
   Flags covering high-risk paths: [list the relevant flag keys]
   Time to take effect: [e.g., "~30 sec propagation"]
   Risk notes: [e.g., "users lose feature but do not see errors"]

3. REGIONAL FAILOVER
   How: [e.g., "shift DNS weight to us-west-2 in Route53 weighted routing policy"]
   Available regions: [list]
   Time to take effect: [e.g., "~2 min for DNS TTL to propagate"]
   Risk notes: [e.g., "increases latency for east-coast users; secondary region capacity check"]

4. DRAIN / REMOVE NODE
   How: [e.g., "cordon + drain the bad pod in k8s; or remove from ALB target group"]
   How to identify a bad node: [e.g., "per-instance error rate in Datadog"]
   Time to take effect: [e.g., "immediate for new requests; in-flight requests drain over ~30s"]
   Risk notes: [e.g., "reduces capacity; watch overall error rate for cascade"]

5. SCALE UP
   How: [e.g., "increase desired count in ECS service; or bump HPA min replicas"]
   Trigger condition: [e.g., "CPU > 85% sustained, queue depth > 10k, latency spike"]
   Time to take effect: [e.g., "~3 min for new instances to register and warm up"]
   Risk notes: [e.g., "database connection pool may become the bottleneck"]

6. SHED LOAD / RATE LIMIT
   How: [e.g., "toggle feature flag 'rate-limit-aggressive' to ON; or update nginx rate
         limit config and reload"]
   What gets shed: [e.g., "non-authenticated requests, low-priority background sync calls"]
   Time to take effect: [e.g., "immediate"]
   Risk notes: [e.g., "affected users see 429; verify core authenticated flows still work"]

7. GRACEFUL DEGRADATION
   Degraded modes available: [e.g., "serve cached search results, disable recs widget,
                              skip third-party enrichment"]
   How to enable each: [runbook link or flag name]
   Time to take effect: [varies]
   Risk notes: [user-visible behavior changes; communicate in status update]

======================================================
"WHAT CHANGED?" CHECKLIST — run this in Step 3

Within the last 4 hours:
  [ ] Code deploy to this service or any upstream dependency
  [ ] Config change pushed (env vars, feature flags, infra config)
  [ ] Feature flag flipped to wider audience or new behavior
  [ ] Dependency version bump (package, library, third-party API)
  [ ] Scheduled job that ran or was changed
  [ ] Traffic event (marketing send, sale start, external integration go-live)
  [ ] Infrastructure change (instance type, autoscaling policy, network rules)

First rollback candidate: ________________________________
Rollback available? [ ] Yes  [ ] No — reason: ______________
If no rollback: next lever to try: _______________________

======================================================
"WHAT CHANGED?" APPLICATION EXAMPLE
(fill this in for your system; the one below is illustrative)

Symptom: 
  Checkout completion rate dropped from ~97% to ~12% at 11:42 p.m. 
  Error logs show NullPointerException in PaymentProcessor.apply().

Most likely recent change:
  A deploy to the payments service went out at 11:30 p.m. — 12 minutes before 
  the error rate spike. The deploy touched PaymentProcessor to add a new 
  promotional discount code path.

Why we roll back first instead of diagnosing:
  We do not need to know what the NPE is in order to undo the deploy. 
  The previous artifact was working. Rolling back takes 4 minutes. 
  Diagnosing an NPE in production with limited observability could take 
  30–60 minutes, all while ~88% of checkout attempts are failing. 
  Even if the rollback turns out to be unrelated and does not fix it, 
  we have lost 4 minutes and gained the knowledge that the recent deploy 
  is not the cause — which is useful information for the next step.
  The rollback is reversible. The outage is not.
```

---

## Pitfalls

**Pitfall 1: Debugging while users suffer.**
The tell: Forty minutes into an incident, all responders are deep in log analysis and no mitigation has been attempted. Users are still fully impacted. The Slack channel is full of "looking at X" and "checking Y" and no one has said "rolling back" or "flipping the flag."
Fix: Install a personal rule — before you look at a second log line or a second dashboard panel, ask out loud or in the channel: "Do we have a rollback candidate? Do we have a flag we can flip?" If the answer is yes, do it first. Defer the interesting diagnosis until the harm is stopped.

**Pitfall 2: The clever-in-place-fix trap.**
The tell: A responder has identified what they believe is the root cause and is now attempting to fix it directly in production — a config tweak, a targeted code hotfix, a database update — while the incident is live. The fix requires care and takes time, and it might make things worse if it is wrong. Meanwhile, a rollback would have resolved the user impact in four minutes.
Fix: During a live incident, raise the bar very high for in-place fixes. The question is not "can I fix this?" but "is this faster than reverting to a known-good state?" For most incidents, the answer is no. A rollback is faster and safer. Reserve in-place fixes for situations where there is no rollback button and no other mitigation lever — or where the rollback itself carries higher risk than the fix.

**Pitfall 3: No rollback button, so mitigation is slow.**
The tell: A responder wants to roll back but the deployment pipeline cannot do it in under 20 minutes, or there is no tested rollback procedure, or the rollback requires coordinating three different teams and two approval gates.
Fix: This one is not solvable during the incident — it is solvable before it. After the incident resolves, make "time to rollback" a metric you care about. If rollback takes 25 minutes, your minimum mitigation time for deploy-caused incidents is 25 minutes. Teams that invest in fast rollback paths — one-click, automated, tested regularly — get dramatically shorter incidents. Feature flags are a partial answer here: even when rollback is slow, a flag can be flipped in seconds if the code was wrapped in one.

**Pitfall 4: Forgetting that feature flags exist.**
The tell: A responder reaches for rollback or starts diagnosing without checking whether the affected code path has a feature flag. The flag exists; nobody remembered it. Twenty minutes later someone asks "wait, didn't we flag this?" and flips it off in ten seconds.
Fix: Add "feature flags touching this service" to your mitigation inventory (the template above has a dedicated section for this). Know the flag names before the incident. During Step 3 of the workflow, explicitly check the flag list alongside the deploy history. On teams with many flags, a searchable index of "flag key → what it controls" is worth maintaining.

**Pitfall 5: Declaring resolved when the system is only mitigated.**
The tell: The team mitigates — error rates come back down, users are no longer impacted — and the IC or on-call closes the incident, everyone goes home, and three hours later the same incident fires again because the underlying cause was never addressed.
Fix: Use precise language. "The incident is mitigated as of 2:14 a.m. Users are no longer impacted. The incident remains open for root-cause investigation and resolution." Keep the incident open until the system is genuinely healthy again — not just temporarily stable — and the on-call team has a plan for addressing the underlying cause. This may mean leaving the incident open for the next business day if the RCA requires more attention than a 3 a.m. call warrants. That is fine. What is not fine is calling it resolved when the underlying cause is still live.

**Pitfall 6: Skipping the "observe whether symptoms clear" step.**
The tell: A responder executes a rollback, then immediately moves on to another action — scaling up, draining a node, flipping a flag — without pausing to watch whether the rollback actually worked. Now the system has multiple simultaneous interventions and it is unclear which one (if any) resolved the problem, and whether the other interventions are now interfering.
Fix: One mitigation action at a time. Execute, observe, confirm (or not). If the first action worked, stop. If it did not, say so explicitly in the channel, then move to the next lever. Layering mitigations without observation creates confusion that is hard to unwind.

---

## Terms used

- **Mitigation** — any action that reduces or stops user-visible harm right now, whether or not the underlying cause is understood. Examples: rollback, failover, disabling a feature flag, draining a node, scaling up, shedding load.

- **Root-cause analysis (RCA)** — the slower, careful work of understanding why an incident happened: what conditions existed, what changed, what sequence of events produced the failure. Deliberately deferred until after harm is mitigated during a live incident.

- **Mitigate first, diagnose later** — the discipline of stopping user-visible harm before understanding the cause, which most often shortens an incident.

- **What changed?** — the default diagnostic prompt during a live incident. Because most incidents trace to a recent change, asking this first — and acting on it — is frequently the fastest path to mitigation.

- **Rollback** — reverting a service to a previous known-good artifact as a mitigation. Often the fastest way to stop harm from a recent code deploy.

- **Feature flag** — a runtime toggle that can disable a broken feature or code path as a mitigation, without requiring a full redeploy. Only available when the affected code was wrapped in a flag in advance.

- **Failover** — shifting traffic to a healthy region or replica to mitigate harm from an unhealthy one.

- **Graceful degradation** — intentionally reducing functionality to keep the core experience working, rather than letting the system fail completely. A spectrum from "disable one widget" to "serve full read-only cached mode."

- **Resolution** — the point at which the system is genuinely healthy again, distinct from mitigation. Mitigation stops the harm; resolution addresses the underlying cause.

- **Impact** — how badly users are harmed by an incident. The primary urgency driver when choosing how fast to mitigate.

- **Blast radius** — how many users or how much of the system an incident affects. A wide blast radius raises the urgency of mitigation.

- **Incident lifecycle** — the phases an incident passes through: detection, response, mitigation, resolution, and learning. Mitigation is its own distinct phase, not a side effect of diagnosis.

---

## Going deeper

**Read:** Study your own system's deployment pipeline and understand exactly how long a rollback takes. Time it in a non-production environment if you have never done it in anger. The number should be in your head before an incident happens.

**Practice:** For one service you own, fill out the mitigation-levers inventory template completely. Do not leave any section blank. For each lever, write the exact command or UI path — not "use the rollback tool" but the specific runbook link or command string. Time how long each lever takes from decision to effect.

**Practice:** Think through three plausible incidents for your system. For each one, write the "what changed?" paragraph: what does the symptom look like, what recent change types could cause it, and why you would roll back that change before diagnosing even if you were not sure it was the cause.

**Reflect:** After your next real incident (or after reading a public postmortem), identify the gap between when the incident was detected and when the first mitigation was executed. What happened in between? Was that time spent on mitigation preparation, diagnosis, or something else? How does that compare to the gap you would expect from a team running the workflow in this lesson?

**Bridge to Rung 5:** The workflow above works cleanly when one responder is on the call and the actions are clear. The moment a serious incident pulls in multiple engineers — each with strong opinions about what is causing the problem, each wanting to make changes to a live system — the workflow starts to break down without explicit coordination. Rung 5 introduces the Incident Commander role: a person whose job is not to fix but to hold the live picture, assign work, break ties, and keep the team focused on mitigation and impact rather than scattered across every interesting hypothesis. The discipline you built in this lesson — mitigate first, one lever at a time, observe before acting again — becomes much easier to maintain when someone is explicitly holding the coordination role.
