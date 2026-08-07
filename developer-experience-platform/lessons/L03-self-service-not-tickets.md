# Self-service, not tickets
> Turn provisioning requests into a guardrailed self-serve button so shipping never waits on a human in the loop.

**Tier:** 3/10 - Self-service, not tickets | **Lesson handle:** `self-service-not-tickets`

## Intuition

You need a new database. You need a new Kubernetes namespace. You need a staging environment for a feature branch. You need an S3 bucket with the right IAM policy attached. In a lot of organizations, the way you get any of these things is: you open a ticket.

The ticket sits in a queue. Someone on the infra team picks it up when they get to it — maybe today, maybe Thursday. They ask a clarifying question. You answer six hours later because you're in a different timezone or just heads-down on something else. They provision the thing, by hand, the way they've provisioned the last two hundred of these things, mostly correctly. You get a Slack ping. You resume work. Total elapsed time: two to five days, for something that took the infra engineer eleven minutes of actual work.

That gap — eleven minutes of work stretched across two to five days of elapsed time — is not primarily a speed problem. It's a *queueing* problem, and it compounds. Every service you build needs a database, a namespace, a secret store entry, a DNS record, maybe a message queue. If each of those is a separate ticket with its own queue and its own wait, a single new service can rack up a week of pure waiting before anyone writes a line of business logic. Multiply that by every team, every quarter, every new project, and the ticket queue becomes one of the largest hidden costs in the org — invisible on any burndown chart because nobody logs "waited for infra" as its own line item.

The fix sounds almost too simple to be a whole lesson: replace the ticket with a button. But the button is not the hard part. The hard part is building the button so that pressing it is *safe* — so that the infra team can walk away from the queue without walking away from control. That's the actual subject here: how you turn a human-gated request into a guardrailed, automated one without losing the guardrails.

## What's actually happening

Self-service infrastructure is the second load-bearing pillar of the paved road (Lesson 2 established the road itself — the golden path you *want* people to take). Self-service is the mechanism that makes the road actually faster than going around it. A paved road that still requires a ticket to enter isn't really paved — it's a cage with a nicer paint job, because the bottleneck (a human deciding whether to let you in) hasn't moved.

The core move is this: take a request that used to require a human decision, and encode that decision into policy, ahead of time, so that at request time no human needs to be in the loop. This is not "remove all oversight." It's "move the oversight upstream." Instead of an infra engineer reviewing *your specific request* on Tuesday, the platform team reviewed *the class of requests this belongs to* once, wrote the policy, and now the system enforces it every time, automatically, consistently, faster than a human ever could and without the mood-dependent variance a tired reviewer introduces at 4pm on a Friday.

There's a spectrum here, not a binary. Three tiers are useful to distinguish:

1. **Fully automated, no approval** — the request is entirely within pre-approved bounds (a standard-sized database in a standard region with a standard retention policy), so the system provisions it immediately. No human ever sees it unless something breaks.
2. **Automated with policy-as-code gate** — the request is checked against a machine-readable ruleset at request time (cost ceiling, allowed regions, required tags, network isolation rules). If it passes, it's provisioned immediately. If it fails, it's rejected immediately with a specific, actionable reason — not queued for a human to reject later.
3. **Automated request, human approval for genuine exceptions** — the request is outside pre-approved bounds (unusually large instance, a new third-party integration, production access for a contractor). It still goes through the self-service interface, but routes to a named approver with full context attached, and — critically — this is the *rare* path, not the default one.

Most organizations that still run on tickets have accidentally collapsed all three tiers into tier 3, all the time, for everything, including the 95% of requests that are utterly routine. Self-service done right pushes the overwhelming majority of traffic into tier 1 and 2, and reserves the human-in-the-loop tier for what actually deserves human judgment: genuinely novel, genuinely risky, or genuinely ambiguous requests. If more than a small fraction of your requests are routing to human approval, that's a signal your policies aren't expressive enough yet, not that self-service is unsafe.

The guardrails are what make this possible without becoming reckless. A self-service platform without guardrails isn't self-service — it's just handing everyone root and hoping. The guardrails typically take a few concrete forms:

- **Golden defaults.** The self-serve button doesn't ask "what do you want," it asks a small number of questions and fills in everything else — encryption, backups, logging, network policy, tagging for cost attribution — with the platform team's pre-vetted defaults. The user gets a secure, compliant, observable resource whether or not they'd have known to ask for one.
- **Bounded parameters.** Users pick from a menu (instance sizes, regions, retention windows) rather than free-typing arbitrary configuration. The menu itself *is* the guardrail — you literally cannot request something outside the approved envelope through the normal interface.
- **Policy-as-code checks at request time.** Tools like Open Policy Agent (OPA) or cloud-native policy engines evaluate the request against rules — cost budgets, tag requirements, allowed regions, forbidden configurations — before provisioning happens, not after. Reject fast, reject with a clear reason, and let the requester fix it and resubmit without waiting on a person.
- **Everything is logged and attributable.** Every self-serve action is a first-class audit event tied to an identity: who requested it, when, what policy evaluated it, what got created. This is what lets a platform team sleep at night — they've traded "I personally reviewed every request" for "every request is provable after the fact," which scales and which, done right, is actually *more* auditable than a Slack thread that scrolled off six months ago.
- **Reversibility.** Because provisioning is codified (Lesson 4 covers this via templates), de-provisioning can be too. Mistakes are cheap to undo, which is itself a form of safety — you don't need to prevent every possible error if every error is a two-minute rollback instead of an incident.

The underlying shift in mental model is from **gatekeeping** to **guardrailing**. A gatekeeper stands at the door and decides, case by case, whether you may pass. A guardrail is a wall along the road that lets you drive as fast as you want *within* the lane, and only intervenes when you're about to leave it. Gatekeeping scales with the number of gatekeepers. Guardrailing scales with the number of requests, for free, because the policy — not a person — is doing the work every time.

> **Common misconception:** "Self-service means no oversight." It's the opposite: self-service is oversight applied earlier and more consistently, encoded once instead of re-litigated per request. The oversight doesn't disappear — it moves from "a person reviews this specific ticket" to "a person designed the policy that reviews every ticket like it, forever." That's a *stronger* form of control, not a weaker one, because it can't have an off day.

```mermaid
flowchart TD
    A[Engineer requests resource] --> B{Within pre-approved policy?}
    B -- Yes, standard config --> C[Provision immediately<br/>golden defaults applied]
    B -- Yes, but flagged by policy-as-code rule --> D[Reject immediately<br/>with specific actionable reason]
    B -- No, genuinely novel/risky --> E[Route to named approver<br/>with full context attached]
    E -- Approved --> C
    E -- Denied --> D
    C --> F[Logged: who, what, when, which policy]
    D --> G[Engineer fixes request and resubmits<br/>no wait for a human]
```
**The decision about whether a human is needed happens once, upstream, when the policy is written — not per request.**

## The workflow (copy this)

This is how a platform team typically converts a ticket-based provisioning flow into a guardrailed self-service one. It's iterative — you don't self-serve everything on day one.

1. **Pick one ticket type, not all of them.** Look at your infra ticket queue (or your Jira "DevOps requests" project) and find the single most frequent, most repetitive request type — usually something like "new database," "new environment," or "add me to this IAM group." Frequency matters more than importance here: you want the type that's generating the most queueing pain, and it's almost always the most boring one.

2. **Interview the last 20 tickets of that type.** For each one, write down: what was actually requested, what the human reviewer actually checked before approving, and what they actually typed/clicked to fulfill it. This step exists because the *stated* review criteria ("we check for security issues") and the *actual* review criteria ("I check that the tag is set and the region is us-east-1, then I click approve") are usually different, and you need the real one to encode it.

3. **Separate the requests into "always fine," "policy-checkable," and "needs judgment."** Most of the 20 will fall into the first two buckets. If almost none do, that's a sign this ticket type has genuinely high variance and might not be a good first candidate — pick a more boring one.

4. **Write the golden defaults first, before touching the interface.** Decide what "standard" looks like: encryption on, backups on, network policy applied, tags required, cost ceiling set. This is a design decision, and it's the same decision Lesson 4's templates need — self-service and scaffolding share this artifact, so do it once and reuse it.

5. **Build or configure the guardrail.** This could be a Terraform module with fixed, safe variables exposed and everything else hardcoded; an OPA policy bundle checked in CI or in an admission controller; a form in an internal tool (Backstage software templates, a custom internal app, even a well-designed Slack workflow for the very first version) that only accepts values inside the approved envelope. Don't over-build the interface before the policy exists — the policy is the guardrail, the interface is just the door.

6. **Wire the "needs judgment" bucket to a fast, contextual approval, not a queue.** For the minority of requests that do need a human, make sure the approver gets everything they need in one place (who's asking, what for, what policy it fails and why) so their decision takes minutes, not days. A slow human-approval path for 10% of requests is fine. A slow human-approval path for 100% of requests is the thing you're eliminating.

7. **Ship it to one team, dogfood it, watch what breaks.** Real usage finds the edge cases the last-20-tickets sample missed. Expect to widen or narrow the "always fine" bucket after the first week.

8. **Decommission the ticket path — don't just add the button next to it.** If the ticket queue is still open, people default to what they know, and you now maintain two paths forever. Set a date, communicate it, and close the old path. (This is the same discipline as retiring a legacy system — leaving both open indefinitely is how "temporary" workarounds become permanent technical debt.)

9. **Instrument it.** Track requests served, time-to-fulfillment, percentage that needed human escalation, and — crucially — near-misses where the policy almost let through something bad. This feeds directly into Lesson 9's measurement work; you can't show the self-service investment paid off without before/after numbers.

## Produce the artifact

Write a one-page **Self-Service Conversion Brief** for a real (or realistic) ticket type from your own org. Use this structure:

```
## Ticket type: [e.g. "New PostgreSQL database"]

### Current state
- Median time from request to fulfillment: ___
- Requests per month: ___
- Who fulfills it today: ___

### Last-20-ticket audit
- % that were "always fine" (no real judgment exercised): ___
- % that were policy-checkable (reviewer checked a fixed list of things): ___
- % that genuinely needed judgment: ___

### Golden defaults
List every setting the self-serve path will fix automatically (not ask the user):
- ...

### Bounded parameters
List the small number of things the user actually chooses, and their allowed ranges:
- ...

### Guardrail mechanism
- Policy-as-code tool / config used: ___
- What it checks: ___
- What happens on rejection (message shown to user): ___

### Escalation path
- What routes to a human: ___
- Who is the named approver: ___
- What context do they see: ___

### Rollback plan for the old ticket path
- Decommission date: ___
- Communication plan: ___
```

Fill this in for real if you have a ticket queue to point it at. The exercise is deliberately narrow — one ticket type — because the workflow above only works when applied one type at a time.

## Pitfalls

- **Self-service with no guardrails.** Handing out a Terraform apply with unbounded variables, or admin access to a provisioning UI with no policy checks, isn't self-service — it's just removing the safety without removing the risk. This is how you get an unexpected five-figure cloud bill from an accidentally-oversized instance, or a database with no encryption because nobody set the flag. Guardrails aren't optional friction to strip out; they're the thing that makes going fast safe.
- **Building the fanciest possible interface before the policy exists.** Teams sometimes spend a quarter building a beautiful internal portal UI and only then ask "wait, what should this actually allow?" Do the policy work first — even a crude form on top of solid policy beats a gorgeous form with no policy underneath.
- **Leaving the ticket path open "just in case."** If both paths exist, the self-service path never gets the volume it needs to prove itself, and the old habits never break. Set a decommission date at the start, not as an afterthought.
- **Treating "needs judgment" as the default instead of the exception.** If your escalation path is catching most requests, you haven't actually built self-service — you've built a slightly faster ticket. Go back and ask what's making the policy bucket so small; usually it's under-specified defaults, not genuinely high-risk requests.
- **No feedback loop on rejections.** If policy-as-code rejects a request with a cryptic error ("Error: PolicyViolation42"), you've just moved the ticket queue into a support channel instead of eliminating it. Rejections need to be specific and actionable ("region must be one of: us-east-1, eu-west-1 — you requested ap-south-1") so the requester can self-correct without asking a human.
- **Confusing self-service with "no platform team involvement."** The platform team's job doesn't shrink — it moves from case-by-case reviewing to policy design, guardrail maintenance, and watching the escalation queue for patterns worth turning into new golden defaults. This is a different job, not a smaller one, and teams that don't recognize this under-resource the ongoing policy work and watch guardrails rot as the org's real needs drift away from what was encoded a year ago.
- **Over-restricting the bounded parameters.** If the menu is so narrow that half the org's legitimate use cases fall into "needs judgment," you've pushed the bottleneck right back to a human, just with extra steps. The bounded parameters should be wide enough to cover the genuinely common cases and no wider.

## Terms used

- **Ticket-based provisioning** — the pattern where infrastructure requests are filed as tickets in a queue and fulfilled by a human, one at a time, at whatever pace they're picked up.
- **Guardrail** — a constraint enforced by policy or tooling that bounds what a self-service action can do, so the action can be automated without being unsafe. Contrast with a gate, which requires a human decision every time.
- **Golden defaults** — pre-vetted, secure, compliant configuration values that a self-service system applies automatically, so the requester doesn't have to know (or remember) to ask for them.
- **Bounded parameters** — the small set of choices a self-service interface actually exposes to the user, deliberately narrower than the full configuration space, so every possible request stays inside the approved envelope.
- **Policy-as-code** — expressing approval/rejection rules (cost ceilings, allowed regions, required tags, etc.) as machine-evaluable code rather than as a human reviewer's mental checklist, so the rules can be checked automatically at request time. Tools in this space include Open Policy Agent (OPA) and various cloud-native policy engines.
- **Escalation path** — the route a request takes when it falls outside pre-approved bounds and genuinely needs a human decision; the exception path, not the default one.
- **Time-to-fulfillment** — the elapsed wall-clock time from when a request is made to when the requested resource is actually usable; the metric self-service is trying to collapse from days to minutes or seconds.
- **Provisioning** — the act of creating and configuring an infrastructure resource (a database, a namespace, a bucket, an environment) so it's ready to use.

## Going deeper

- **Open Policy Agent (OPA)** — the most widely adopted open-source policy-as-code engine; worth understanding conceptually even if your org uses a different tool, because the pattern (write rules in a declarative policy language, evaluate them against a request, get an allow/deny plus reason) generalizes.
- **Team Topologies** (Skelton & Pais) — the platform-team-as-internal-product framing that this whole guide leans on; specifically relevant here is their concept of a platform reducing cognitive load for stream-aligned teams by absorbing complexity behind a self-service interface, rather than by adding a coordination step.
- Cloud provider "service catalog" style products (each major cloud has some form of a curated, pre-approved resource catalog) are a useful reference point for what golden-defaults-plus-bounded-parameters looks like in practice, even though the specifics vary by vendor and change over time.
- Lesson 4 (Service templates & scaffolding) and this lesson are close siblings — templates are the *shape* of what gets provisioned, self-service is the *mechanism* by which provisioning happens without a ticket. Read them as a pair.

## Check yourself

<details>
<summary>1. A teammate says "we made provisioning self-service — now anyone can spin up a database with any config they want, no approval needed." What's the problem with this framing, and how would you push back?</summary>

That's not self-service, it's the removal of a gate with nothing put in its place. Genuine self-service still has guardrails — golden defaults and bounded parameters — that constrain what's possible even without a human reviewer. "Any config, no approval" describes unbounded access, which trades a slow, safe process for a fast, unsafe one. The fix is the same speed with policy-as-code checks and a bounded menu, not the absence of any check at all.
</details>

<details>
<summary>2. Why does the workflow say to interview the last 20 tickets before building anything, rather than just asking the team "what should the policy be"?</summary>

Because stated review criteria and actual review criteria usually diverge — a reviewer might say "we check for security issues" but actually just verify a tag is set and click approve. Auditing real historical tickets surfaces what's actually being checked (and how often judgment is genuinely exercised vs. rubber-stamped), which is the ground truth the policy needs to be built on. Designing from the stated process risks encoding a policy that either misses real risks or blocks things that were always rubber-stamped anyway.
</details>

<details>
<summary>3. What's the difference between a gatekeeper and a guardrail, and why does that distinction matter for scaling a platform team?</summary>

A gatekeeper reviews each request individually and decides whether it passes — this scales linearly with the number of gatekeepers (more requests need more reviewers). A guardrail is a policy that constrains what's possible within a lane, checked automatically at request time — it scales with the number of requests for free, since no additional human time is needed per request. This matters because a platform team's headcount is fixed while request volume grows with the org, so anything that requires a human per request eventually becomes the bottleneck regardless of team size.
</details>

<details>
<summary>4. Your org's escalation path (the "needs judgment" bucket) is catching 60% of all requests. Is that a healthy self-service system? What would you investigate?</summary>

No — a healthy self-service system routes the large majority of requests through automated tiers, reserving human escalation for genuinely rare, novel, or risky cases. A 60% escalation rate means the self-service path isn't actually eliminating the queue for most traffic. Investigate whether the golden defaults and bounded parameters are too narrow to cover common legitimate use cases (pushing normal requests into the exception path) rather than assuming the underlying requests are genuinely that risky.
</details>

<details>
<summary>5. Why is it important to set a decommission date for the old ticket path before launching self-service, rather than just leaving both paths open?</summary>

If both paths stay open, people default to the familiar one (the ticket queue), so the self-service path never gets enough real volume to prove itself or surface its edge cases, and the platform team ends up maintaining two systems indefinitely instead of one. Setting and communicating a decommission date forces the migration to actually happen and keeps "temporary" dual-path maintenance from becoming permanent.
</details>

## TL;DR

- Ticket-based provisioning turns minutes of real work into days of queueing — the cost is invisible but compounds across every team and every request.
- Self-service doesn't remove oversight, it moves oversight upstream: the platform team designs policy once instead of reviewing each request individually.
- Three tiers of request handling: fully automated (within bounds), automated with a policy-as-code gate (checked and immediately allowed/rejected), and human-approval-for-exceptions (rare, not default).
- Guardrails — golden defaults, bounded parameters, policy-as-code, audit logging, reversibility — are what make self-service safe rather than reckless.
- Build the guardrail workflow one ticket type at a time: audit real tickets, find the golden defaults, write the policy, wire a fast escalation path for real exceptions, then decommission the old ticket path on a set date.
- If your escalation ("needs judgment") path is catching most requests, the self-service system isn't actually working — go widen the bounded parameters, don't accept it as normal.
- Self-service and service templates (Lesson 4) share the same underlying artifact — what "standard and safe" looks like — applied through different mechanisms.
- The platform team's job under self-service shifts from case-by-case reviewing to policy design and maintenance — not a smaller job, a different one.
