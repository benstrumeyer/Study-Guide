# L08 — Single Points of Failure and Bus Factor

> **The danger isn't always a thing failing — it's too much depending on one thing that could fail.**

**Tier:** Advanced  ·  **Lesson handle:** Two short concentration maps for a real system-and-team: two or three system SPOFs each with a candidate mitigation and rough cost estimate, and one place the bus factor is one, with two sentences on reducing it without insulting the expert.

---

## Intuition

Picture a suspension bridge built the old-fashioned way — a single central stone pillar rising from the river, cables radiating out to the deck from that one point. Every car, every pedestrian, every ton of traffic passes through that pillar. The pillar is almost certainly strong enough. It was engineered to a generous safety margin. Nothing has gone wrong in decades. You could walk across that bridge ten thousand times and never once think about the pillar.

Now imagine a ship strikes it.

The entire bridge — both spans, all the cables, every car on the road at that moment — goes into the water. Not because the engineers were careless, but because the design routed everything through one thing, and that one thing had no backup. The failure mode wasn't a weakness in the pillar. The failure mode was the architecture of dependence itself.

Teams build the software equivalent of this bridge constantly, and they do it without meaning to. A single production database with no read replica and no standby. One engineer who wrote the authentication service three years ago, never documented it, and is currently sitting on a beach in Portugal with their phone off. A shared API credential that lives in one engineer's personal password manager and expires in six weeks. A deployment pipeline that runs entirely through a single managed service with no fallback.

None of these feel dangerous day-to-day. They feel like normal. The database has never gone down. The engineer always comes back from vacation. The credential auto-renews. Until one day, each of them doesn't.

The lesson in this rung is not that you must eliminate every single point of failure. That would be paralyzing and economically absurd. The lesson is that every unexamined concentration of dependence is a risk you are carrying without having chosen to carry it. Once you see the pillar, you can decide: strengthen it, add a second pillar, or consciously accept the risk and stop worrying about it. What you cannot do — not at this level of practice — is keep pretending the pillar isn't there.

---

## What's actually happening

### Concentration risk: the concept behind both problems

Concentration risk is the condition where failure at a single point causes failure across a disproportionately large surface. It shows up in two distinct places in engineering work — the system and the team — and both deserve the same analytical treatment.

The word "concentration" is doing precise work here. The problem is not that something *could* fail; everything can fail. The problem is that one failure propagates into many failures because everything routes through the same narrow channel. Spread the traffic across multiple paths, and a single path going down degrades you. Route everything through one path, and that path going down destroys you.

This is a matter of architecture, not quality. A highly reliable, carefully maintained single database is more dangerous than a less reliable pair of databases in a primary-replica arrangement, because the pair has a fallback and the singleton does not. Reliability delays the failure; redundancy survives it.

### System SPOFs: what they look like in practice

A single point of failure in the system sense is any component whose failure is immediately fatal to critical functionality, with no surviving path around it.

**The one database with no replica.** The most common SPOF in web applications. Every read, every write, every transaction goes to one machine. When the machine has a disk failure, or the cloud provider has a hardware issue on that physical host, or a runaway migration locks up the database — you are down, completely, until the issue is resolved. The repair time is the outage. There is no failover because there is nothing to fail over to.

**The single-region deployment.** Your application runs in one cloud region. The region experiences a partial outage — power event, networking issue, provider incident — and you are unavailable to all users. No traffic shifts to another region because you have no footprint in another region. This is a reasonable tradeoff for most early-stage products. It stops being reasonable as the product grows and the cost of an outage grows with it.

**The shared service everyone calls.** Sometimes SPOFs are not internal. A third-party authentication provider, a payment processor, an email delivery service. All your users log in through service X. If service X is down, nobody can log in. This is a dependency SPOF — you inherit the failure profile of a service you do not control.

**The credential or certificate that lives in one place.** A TLS certificate managed manually, renewed by one engineer, sitting in one place. An API key embedded in a single config file checked in by one person. A service account whose password only one engineer knows. When the certificate expires, when the key gets rotated by the vendor, when that engineer is unavailable — the system depending on that credential stops working.

**The internal shared service nobody else can maintain.** Your team built an internal service three years ago to solve a cross-cutting problem. It works well. It has no documentation, no on-call rotation, and only one engineer on the team has ever deployed or debugged it. It is both a people-SPOF and a system-SPOF simultaneously — the system can fail, and if it does, only one person knows how to fix it.

### Tracing the dependency graph

Finding SPOFs is an exercise in reading the dependency graph from the outside in. You start at the thing that must stay alive — usually a critical user-facing flow — and work backward, asking at each step: "What does this depend on? And what happens if that dependency disappears entirely?"

The question is not "what is likely to fail?" The question is "what single failure here is fatal?" Likelihood matters for prioritization, but it is a separate question. Identify the structural problem first, assess likelihood second.

As you trace, watch for these signals:
- A box in your architecture diagram that has only one arrow going into it — everything passes through it, nothing can bypass it.
- A service with no documented fallback behavior when its dependencies are unavailable.
- A shared resource (database, cache, queue) with no replica, no hot standby, and no manual failover procedure.
- A dependency on a third-party service with no circuit breaker, no timeout, and no degraded mode.
- A configuration, credential, or secret that lives in exactly one place and has no documented recovery procedure.

The goal of the dependency-graph exercise is not an exhaustive audit. It is to surface the two or three places where a single failure puts you in a genuinely bad position — the ones with no survivable path around them.

### Weighing the cost of redundancy against the cost of the failure

Not every SPOF needs to be fixed. This is important to say plainly, because the instinct on discovering concentration risk is to immediately start engineering redundancy everywhere. That instinct is expensive and often wrong.

The correct question is: what does it cost to be down for the expected duration of this failure, and what does it cost to add the redundancy that would prevent it?

Outage cost is a function of duration, probability, and impact. A database failure that takes four hours to recover from, happens roughly once every several years in a well-run environment, and affects a user base generating significant revenue has a meaningful expected cost over time. A credential expiry that causes a two-hour outage, has a known expiration date you can watch, and affects only internal tooling has a much smaller expected cost — especially if you just add a calendar reminder and a runbook.

Redundancy cost is a function of implementation effort, ongoing operational complexity, and the maintenance burden of keeping the redundant path alive and tested. A read replica that you never actually fail over to is not redundancy; it is false confidence. Real redundancy requires not just building the backup path but regularly testing that it works.

The right posture is: examine every SPOF you find, estimate both sides of the ledger, and then make a deliberate choice. Accept the ones where the redundancy cost is not justified. Mitigate the ones where it is. Write down what you decided and why. The worst outcome is not choosing to live with a SPOF — it is living with a SPOF without knowing it is there.

### Bus factor: the people version of the same problem

Bus factor (also called truck factor, lottery factor, or hit-by-a-bus number) is the count of how many people on a team must suddenly become unavailable before a critical piece of knowledge or capability is lost. A bus factor of one means one person holds all the keys. If they disappear — vacation, illness, resignation, promotion out of the team — the capability disappears with them.

Bus factor is the human equivalent of the single database with no replica. The knowledge is stored in one place. The access is held by one person. If that one person is unavailable, you are in serious trouble.

The uncomfortable truth about bus factor is that it is almost never the result of negligence. It accumulates naturally, through a set of organizational dynamics that feel entirely healthy in the moment:

A senior engineer is the best person to write the authentication service. So they write it. They are also the best person to answer questions about it. So they answer questions. Every time there is a problem, the fastest path to resolution runs through them. Over time they become the de facto owner, the person who gets paged first, the person who reviews every change. The knowledge concentrates not through anyone's intention but through the path of least resistance. They become, organizationally, the pillar under the bridge.

### Why the hero is a liability, not just an asset

The engineer described above feels like an asset. They are an asset. Their deep knowledge is genuinely valuable and the team genuinely benefits from having them. None of this is wrong or bad.

The organizational risk is orthogonal to the individual's value. The question is not "is this person good?" — they clearly are — but "what happens to the team's capability when this person is unavailable?" If the answer is "we are significantly degraded or blocked," then their expertise, despite being valuable, has been structured in a way that creates fragility.

There is also a subtler cost to the hero arrangement that teams rarely name: the hero cannot leave. Not easily. The expert who holds all the keys is implicitly locked in. They cannot take a vacation without their phone. They cannot switch teams without a lengthy, painful knowledge transfer that everyone keeps postponing. They cannot grow into a broader role without leaving a gap the team cannot cover. The concentration of knowledge constrains both the team and the expert.

This is worth saying carefully when talking to the expert themselves, because the most common reaction to discovering you are a bus-factor-of-one is mild pride combined with mild defensiveness. "Of course I'm the only one who knows this — I built it." The goal is not to devalue their contribution. The goal is to acknowledge that the current arrangement is a risk to the team that is also a constraint on them, and fixing it is in everyone's interest.

### Mitigations by kind

System SPOFs and people SPOFs are different problems with different solutions.

**For system SPOFs:**

*Redundancy* means building a second path that carries traffic if the first fails. A primary-replica database arrangement. An active-active multi-region deployment. A secondary credential stored in a secrets manager with an alerting policy on expiry.

*Failover* means having a pre-defined, tested procedure for switching from the primary path to the backup path. Redundancy without failover is expensive decoration. The standby database that nobody has ever actually failed over to, never had a real drill, and whose failover procedure lives in a document that may be outdated — that is not redundancy, that is the illusion of redundancy. If the failover procedure has never been exercised under realistic conditions, treat the SPOF as unmitigated.

*Removing the hard dependency* is sometimes the right move. If your entire system falls over when an internal analytics service is unavailable, ask whether the dependency needs to be there at all. Can the calling service degrade gracefully? Can you add a circuit breaker that lets the system continue with reduced functionality when the dependency is down? Sometimes the cheapest mitigation to a SPOF is not building a backup path but making the dependence less total.

**For people SPOFs:**

*Documentation* is the lowest-friction starting point. Not documentation for the sake of compliance, but documentation that captures the two or three things a competent engineer would need to know to diagnose a production issue or deploy a change. Where does the service live? What are its dependencies? What is the runbook for the most common failure modes? How do you deploy a change? This document need not be complete or beautiful. It needs to be good enough that a capable colleague who has never touched the service can make a reasonable decision at 2am.

*Pairing and co-ownership* is more expensive but more durable. Have a second engineer work alongside the expert on meaningful changes — not as a rubber-stamp reviewer but as an active participant who is genuinely building their own understanding of the system. The goal is not to make the second engineer as expert as the first; it is to give them enough context that they can handle the common cases independently.

*Code review as knowledge transfer* is a lightweight way to spread understanding over time. If the expert is required to get approval from at least one other team member — and that team member is genuinely expected to understand and comment — the knowledge spreads incrementally without requiring any large discrete investment.

*Deliberate rotation* means occasionally having other engineers take point on tasks in the concentration zone. Not to perform worse than the expert would — they probably will, at first — but to build the capacity so that coverage is possible when needed.

The goal of all of these is not to make the expert replaceable or interchangeable. It is to get the bus factor to two, or three. That is usually enough. A bus factor of two means one person being out sick does not block the team. A bus factor of three means a resignation does not require an emergency knowledge-transfer sprint. You are not trying to build a world where anyone can do everything; you are trying to build a world where the failure of a single person to show up does not cascade into a team-wide capability failure.

---

## The workflow (copy this)

This workflow produces the two concentration maps that are this lesson's artifact. Block two to four hours, depending on team size and system complexity. Do it with at least one other person if you can — the second perspective surfaces blind spots.

**Step 1: Pick scope.**
Choose the critical path you care most about — the user-facing flow that, if broken, is the most serious failure for your users and your business. Don't try to analyze everything. Narrow to the thing that matters most. You are looking for the two or three worst concentration risks in that path, not a complete catalog of every risk everywhere.

**Step 2: Draw the dependency graph for your critical path.**
Sketch (whiteboard, diagram tool, even a text list) the services, databases, external dependencies, credentials, and configuration that must all work for your critical path to function. Include infrastructure: the database, the hosting region, the load balancer, the DNS provider. Include external services your code calls. Include secrets and credentials. Don't go three levels deep into every dependency — stay focused on the direct dependencies of your critical path.

**Step 3: For each box in the graph, ask: "What single failure here is fatal?"**
A failure is fatal if it breaks the critical path and there is no surviving alternative. Not: it would be slow, or degraded, or annoying — fatal. Apply the filter hard. The goal is not a long list; it is two or three things that are genuinely fatal with no automatic fallback.

**Step 4: For each SPOF you found, estimate both sides.**
Write a one-sentence outage scenario: what fails, what breaks, roughly how long it might take to recover. Then write a one-sentence mitigation: what would neutralize the concentration risk. Then make a rough judgment — is the mitigation clearly worth it, clearly not worth it, or genuinely uncertain? This does not need to be precise. It needs to be honest.

**Step 5: Repeat the exercise for the team.**
List the knowledge or capabilities that your critical path depends on — not just code knowledge, but deployment knowledge, operational knowledge, vendor relationships, access credentials. For each item, ask: "How many people on the team could handle this independently if the others were unavailable?" If the answer is one, you have a bus-factor-of-one.

**Step 6: For each bus-factor-of-one, write two sentences.**
First sentence: what specifically would be blocked if this person were unavailable for two weeks. Second sentence: the one concrete step that would most reduce that concentration — not eliminate it, just reduce it from one to two. Be specific. "We'd document the deployment procedure" is better than "we'd share knowledge." "Alice and Bob will pair on the next two major authentication changes" is better than "we'll pair more."

**Step 7: Produce the artifact and share it.**
Write up both maps — system SPOFs and people bus-factor-of-ones — in the format below. Put it in your risk register or wherever your team keeps working documents. Schedule a short review with the team. The goal of sharing is not to alarm anyone; it is to turn a set of implicit risks into explicit ones that the team has named and chosen a posture on.

---

## Produce the artifact

```
## Concentration Risk Map — [System/Team Name]
## Date: [date]  |  Scope: [critical path you analyzed]

### System SPOFs

| # | Component / Dependency | Failure scenario | Fatality: yes/no | Candidate mitigation | Rough cost | Decision |
|---|------------------------|-----------------|-----------------|----------------------|------------|----------|
| 1 | [e.g., Primary Postgres — no replica] | [Host failure takes DB down; recovery from backup takes 2-6h depending on data volume] | Yes | [Add read replica + failover runbook; test quarterly] | [Moderate — 1 sprint to set up, ongoing replication cost] | [Mitigate — priority high] |
| 2 | [e.g., TLS cert — manual renewal, owned by one engineer] | [Cert expires; HTTPS fails for all users; fix requires that engineer or someone with access to the renewal account] | Yes — if engineer is unavailable | [Move cert to automated renewal; store renewal credentials in team secrets manager] | [Low — a few hours] | [Mitigate immediately] |
| 3 | [e.g., Third-party auth provider] | [Provider outage means no logins; no fallback path] | Yes | [Add graceful degraded mode for ongoing sessions; accept login failure during outage] | [Medium — requires session architecture change] | [Accept for now; revisit at scale] |

### Team Bus-Factor-of-One

| # | Knowledge / Capability | Who holds it | What breaks if they're out | Reduction step |
|---|------------------------|-------------|---------------------------|----------------|
| 1 | [e.g., Auth service internals + deployment] | [Name or role] | [No one can debug auth issues or safely deploy changes; P1 incidents go unresolved] | [Pair on the next two auth deployments with a second engineer as active co-pilot, not reviewer] |
| 2 | [e.g., Vendor relationship and billing access for [provider]] | [Name or role] | [Billing issues, contract questions, and account changes are blocked] | [Add a second team member to the vendor account and cc them on the next contract renewal] |

### Notes
- Items marked "accept" are known risks we are consciously carrying; they will be reviewed again at [date/milestone].
- Mitigations marked "immediately" should be assigned an owner and tracked in the backlog this sprint.
```

---

## Pitfalls

**Pitfall 1: Only looking at systems and ignoring people.**
The tell: your SPOF audit produces a list of infrastructure items — databases, regions, services — and nothing about team knowledge or access. This is the most common failure mode of the exercise. System SPOFs are easier to see because they appear in architecture diagrams. People SPOFs are invisible unless you look for them explicitly.
Fix: Run the team bus-factor analysis as a required second step, not an optional addendum. Block the same deliberate time for it. Ask the direct question out loud: "If this person were unavailable for two weeks, what would we be unable to do?"

**Pitfall 2: Treating the hero as pure asset.**
The tell: when a bus-factor-of-one comes up, the conversation immediately turns to how valuable that person is, how much they know, how glad the team is to have them — and the concentration risk gets quietly dropped.
Fix: Separate the two questions. "This person is a valuable expert" and "this person being unavailable would create a serious team-capability gap" are both true simultaneously and do not contradict each other. Acknowledge the expertise explicitly, then address the concentration as a structural problem — not a reflection on the person.

**Pitfall 3: Eliminating SPOFs regardless of cost.**
The tell: after identifying SPOFs, the team starts a sprint to add redundancy everywhere — multi-region failover, read replicas, circuit breakers on every external call — without stopping to weigh whether the expected cost of each failure justifies the mitigation cost.
Fix: Force the two-sided estimate for every SPOF before committing to a mitigation. Some SPOFs are genuinely cheap to eliminate and should be fixed immediately. Others have a mitigation cost that outweighs the realistic failure cost and are better consciously accepted. Do the math, even roughly, before spending engineering time.

**Pitfall 4: Documentation that's written once and rots.**
The tell: after the exercise, one engineer writes a comprehensive runbook for the bus-factor service, the document is celebrated, and then nobody looks at it again for eighteen months. By the time there is an actual incident, the document describes a deployment process that was replaced a year ago.
Fix: Documentation is not a one-time artifact; it is a maintenance commitment. Attach a review cadence to every piece of critical documentation — at minimum, review it whenever a significant change is made to the system it covers. A short accurate document is more valuable than a long outdated one. Consider putting the documentation review in the definition of done for major changes to the relevant system.

**Pitfall 5: Confusing redundancy with reliability.**
The tell: after setting up a standby database, the team relaxes completely — "we have redundancy now, we're good." The standby has never been tested. Nobody is certain the replication is current. The failover procedure is in a document that may have been updated once.
Fix: Redundancy that has not been exercised is not redundancy. Schedule a failover drill. Confirm that the backup path carries traffic correctly. Confirm that recovery time meets your needs. Until you have done this under realistic conditions, treat the SPOF as still present. Tested redundancy is mitigation. Untested redundancy is future false confidence.

**Pitfall 6: Conflating bus factor reduction with replacing the expert.**
The tell: when you raise bus factor with the expert, the conversation gets defensive — they hear "we want to make you redundant" or "we don't think you're irreplaceable enough." The conversation stalls because it felt like a performance concern.
Fix: Frame the goal explicitly before starting the conversation. The goal is to raise the bus factor from one to two — not to replace the expert or diminish their value. The specific framing that often lands well: "If you got a great opportunity somewhere else and needed to transition out, we'd want to be able to handle that gracefully rather than being stuck. That's good for you too — it means you're not trapped by the knowledge you hold."

---

## Terms used

- **Concentration risk**: The condition where a single point of failure causes disproportionate damage because many things depend on it. Both system SPOFs and bus-factor-of-one situations are instances of concentration risk.

- **Single point of failure (SPOF)**: A component in a system whose failure immediately breaks critical functionality, with no redundant path around it. The defining characteristic is the absence of a fallback.

- **Redundancy**: Duplicate capacity — a second path, a standby component, a replica — that allows the system to survive the failure of the primary. Redundancy is only real if the backup path has been tested.

- **Failover**: The act or procedure of switching from a failed primary to a backup. A planned, tested failover procedure is a key part of what makes redundancy real rather than nominal.

- **Dependency graph**: A representation of what each component in a system depends on — what it calls, what it reads from, what it writes to. Tracing the dependency graph is how you find SPOFs structurally.

- **Bus factor** (also truck factor, lottery factor): The number of people who must become simultaneously unavailable before critical knowledge or capability is lost. Bus factor of one means one person holds it all.

- **Knowledge sharing**: Deliberate practices — pairing, documentation, co-ownership, code review, rotation — designed to spread knowledge and access across more than one person on the team.

- **Documentation**: Written artifacts capturing what an engineer would need to know to operate, debug, and change a system. Only useful as a mitigation if it is kept current.

- **Pairing**: Two engineers working together on a task, with the explicit goal of both building genuine understanding — not just having the expert do the work while the other watches.

- **Rotation**: Deliberately moving responsibility for a system or task among team members over time, to build coverage and prevent knowledge from re-concentrating in one person.

- **Risk register**: The living document that tracks identified risks, their owners, their responses, and when they were last reviewed. The findings from this exercise should live there.

- **Accept (risk response)**: Consciously deciding to carry a known risk without mitigating it, because the mitigation cost is not justified. Accept is legitimate; ignore is not. Accept requires writing it down.

- **Mitigate (risk response)**: Taking deliberate action to reduce the likelihood or impact of a risk, even if not eliminating it entirely.

- **Dependency**: A service, component, or resource that a system requires in order to function. A hard dependency is one the system cannot work without at all.

- **Risk surface**: The total set of things that could go wrong — all the components, dependencies, people, and external services whose failure could hurt you.

---

## Going deeper

**Read:** Any serious treatment of site reliability engineering will cover SPOF analysis and failover design in depth. The general framing of "error budget" — accepting a certain rate of failure rather than pursuing perfect reliability — is directly applicable to the SPOF cost-benefit calculation covered here.

**Practice:** Take one production system you are currently responsible for and run Step 2 through Step 4 of this lesson's workflow this week. Don't try to fix anything yet. Just produce the system SPOF map and share it with one teammate. The act of writing it down and sharing it — making the implicit explicit — is the most valuable thing you can do.

**Practice:** Ask your team in a retrospective or planning meeting: "If you were out for two weeks unexpectedly, what would the team be unable to handle?" Note what comes up. That is your bus-factor-of-one list.

**Bridge to Rung 9:** Everything in this lesson has focused on concentration risk inside your own system and team — the components you built, the people on your payroll. But you are also depending on a layer of components you did not build and do not control: the cloud provider, the database vendor, the authentication service, the payment processor, the open-source library your entire stack runs on. Those dependencies have their own concentration risks, their own reliability profiles, and their own failure modes — and you often have far less visibility into them and far fewer tools to mitigate them. Rung 9 is about learning to see that layer clearly: how to assess vendor and dependency risk across the supply chain by reasoning about criticality, substitutability, and the real cost of lock-in — and how to sketch exit plans for the dependencies that would hurt you most to lose.
