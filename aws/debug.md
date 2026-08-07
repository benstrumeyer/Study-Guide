# AWS: Debugging at Staff Level

> How the cloud layer actually breaks — the failure taxonomy, the ordered first-fifteen-minutes triage, the bisection moves that halve the search space, the nightmare bugs and how to corner each, the false trails that misdirect everyone, and when a staff engineer stops root-causing and stabilizes instead.

Debugging AWS is not debugging code. The bug is rarely in a function you can set a breakpoint in — it's in the *interaction* between your intent and a distributed control plane you don't own, mediated by four layers of policy, a shared-tenancy network, and a set of services that fail in ways your laptop never will. The [tools doc](./tools.md) is your instrument panel; this is the playbook for flying with it. The organizing belief: on AWS, most of your debugging time should go to *localizing* the fault to a layer, because once you know the layer, the fix is usually obvious. Engineers who flail are engineers who started fixing before they finished localizing.

---

## How this layer fails

The characteristic failure modes of AWS — the ones that don't show up when you run the same code on a single box:

- **Change-induced failures.** The largest single category. A deploy, a Terraform apply, a console click, an SCP rollout, a rotated key — something *changed*, and the change is written down in CloudTrail even when the symptom looks unrelated. "It was working an hour ago" is not a lament; it's a diagnosis pointing you at the change log ([L10](./lessons/L10-platform-failure-modes-and-forensics.md)).

- **Permission failures across four layers.** Access-denied where the identity policy clearly allows the action — because an SCP, a permission boundary, or a resource policy said no. The IAM evaluation engine ([L08](./lessons/L08-advanced-iam-org-governance.md)) means an allow requires *all four* layers to permit and *any* explicit deny to be absent. This is the failure mode that most reliably sends people down the wrong path, because they read one policy and stop.

- **Silent network drops.** Security groups and NACLs don't send rejection messages the app can see — they drop the packet, and the caller experiences a *timeout*, not a refusal. A missing security-group rule, a private subnet with no NAT route, a NACL that blocks the ephemeral return port: all present as a hang with empty application logs ([L02](./lessons/L02-compute-storage-networking-primitives.md)).

- **State and consistency surprises.** Ephemeral state lost when an instance is replaced ([L02](./lessons/L02-compute-storage-networking-primitives.md), [L06](./lessons/L06-scaling-load-balancing-edge.md)); S3 read-after-overwrite and list eventual consistency; DynamoDB's at-design-time access patterns punishing a query you didn't plan for ([L04](./lessons/L04-managed-databases-and-state.md)); a session pinned to one instance that vanishes when the ASG cycles it.

- **Delivery-semantics failures in async pipelines.** At-least-once delivery means duplicates; a non-idempotent consumer double-processes. A visibility timeout shorter than the processing time means the same SQS message gets picked up twice mid-flight. A poison message with no DLQ silently blocks or drops work ([L05](./lessons/L05-decoupling-serverless-and-events.md)).

- **Limits and quotas.** Service quotas (API throttling, concurrent Lambda executions, ENIs per subnet, connections to RDS) that were invisible at low scale and become a hard wall at high scale. These present as sudden throttling errors or capacity failures with no code change — the code didn't change, the *load* crossed a line.

- **Cost as a failure mode.** A workload that works perfectly and quietly bleeds money — NAT Gateway data processing stacked on cross-AZ stacked on egress ([L10](./lessons/L10-platform-failure-modes-and-forensics.md)). It doesn't page you; it shows up on the bill weeks later.

- **Platform failures.** The substrate itself — an AZ event, a regional outage, a global control-plane failure anchored in us-east-1 whose blast radius reaches services in other regions. Rare, correlated, and the one category where the fix is not in your code at all ([L09](./lessons/L09-multi-az-vs-multi-region-resilience.md), [L10](./lessons/L10-platform-failure-modes-and-forensics.md)).

---

## The triage sequence

The first fifteen minutes decide whether you resolve in thirty or in three hours. The ordering below is not arbitrary — each step is placed to *maximize information per minute* and to rule out the cheapest-to-check, highest-blast-radius causes first.

**First — establish "is this me or is it AWS?"** Two minutes on the AWS Health Dashboard (the account-specific view, not just the public status page). This is first because if it *is* AWS, everything you'd do next is wasted motion, and the correlated-weirdness-across-unrelated-services signature is exactly what a platform event looks like. You are cheaply ruling out the one cause you cannot fix.

**Second — establish the *when*.** Go to CloudWatch metrics for the affected symptom and find the exact timestamp the shape changed. This is second because that timestamp is the most valuable fact you will get all incident: it converts an open-ended "why is it broken" into a bounded "what happened at 14:32." Everything downstream keys off this timestamp.

**Third — ask "what changed" in that window.** CloudTrail for the ±15-minute window around the timestamp. Change-induced failures are the biggest category, and this is the fastest way to catch them: a deploy, a policy edit, a scaling event, a manual console change. If you find a mutating call that lines up with the timestamp, you have very likely found your cause and can jump straight to *should I roll it back*.

**Fourth — localize to a layer.** If no change explains it, now you bisect (next section): is it network, permission, application, data, or capacity? You descend into the specific tool for that layer — X-Ray for a slow hop, Flow Logs for a silent timeout, the Policy Simulator for a denial, Logs Insights for an application error.

**Fifth — read the component's own words.** Only once you know *which* component and *when* do you open its logs. Reading logs first, before you've localized, is the classic time sink: you're grepping a haystack without knowing which haystack. Logs are where you confirm and understand a hypothesis, not where you form it.

The discipline is *when* before *what*, *what-changed* before *where*, and *where* before *why*. Skipping ahead — diving into logs before you have a timestamp — is the single most common way staff-track engineers waste the golden fifteen minutes.

---

## Localizing the fault

Bisection on AWS is about cutting the *layer* space and the *scope* space in half, not stepping through code. The moves that halve the search space:

- **Bisect by layer with the silence test.** The fastest first cut: does the failing call produce an *error* or a *timeout*? An error (access denied, 5xx, a thrown exception) means the request reached something that answered — you're in the application or permission layer. A *timeout* with empty application logs means the packet may never have arrived — you're in the network layer. This one observation eliminates half the stack instantly.

- **Bisect by blast radius.** Is it *everything* or *something*? All tenants or one tenant? All AZs or one AZ? All routes or one route? Every-request failure points at a shared dependency (a database, a config value, a policy, a control plane); single-slice failure points at that slice's specific resource. Grouping your logs or metrics by tenant/route/AZ turns "it's broken" into "it's broken *only for X*," which is most of the diagnosis.

- **Bisect the request path with tracing.** For a distributed slowness, X-Ray's waterfall *is* the bisection: the fat span is the half of the path containing the problem. You don't step through six services; you read one waterfall and go straight to the widest span ([tools](./tools.md)).

- **Bisect by "which policy layer" for denials.** For access-denied, the four-layer evaluation ([L08](./lessons/L08-advanced-iam-org-governance.md)) is itself a bisection tree: is there an explicit deny (SCP or boundary) — yes/no? Is a resource policy in play — yes/no? The Policy Simulator collapses the tree to the deciding statement in one query.

- **Bisect network paths with Reachability Analyzer.** Rather than trial-and-error editing security groups, let the analyzer symbolically evaluate the whole path and name the exact hop that breaks it. It halves the search space of "which of route table / security group / NACL / subnet is wrong" in seconds.

- **Bisect by comparison.** When one thing works and a nearly-identical thing doesn't — one bucket accessible and another not, one instance healthy and another failing health checks — diff their configs (AWS Config or a direct describe). The delta between the working and broken twin is the fault, and it's a far smaller search space than either config alone.

---

## The hard bugs

The nightmares — the bugs that eat days because they violate the assumptions your debugging instincts are built on.

**The eventual-consistency heisenbug.** You write to S3 (or edit an IAM policy, or update a Route 53 record) and immediately read it back; sometimes it's the new value, sometimes the old, and the failure never reproduces when you add logging because the logging slowed you down enough to let consistency catch up. *How a staff engineer corners it:* stop trying to reproduce timing; reason about the *contract*. Identify every read that assumes read-after-write consistency and doesn't have it, and design the assumption out — poll with backoff for the expected state, use a strongly-consistent read where the service offers one, or restructure so the write's completion is the signal rather than a subsequent read. You don't fix a consistency heisenbug by catching it in the act; you fix it by removing the assumption that it violates.

**The at-least-once duplicate.** An SQS-driven pipeline processes some messages twice under load, corrupting a counter or double-charging. It's invisible in testing because low volume rarely triggers redelivery, and it's maddening because the code is "correct" for exactly-once semantics that don't exist. *How a staff engineer corners it:* accept the delivery contract instead of fighting it. The bug is not "why did it deliver twice" (it always can) — it's "why isn't my consumer idempotent." Corner it by making the consumer safe to run twice: an idempotency key, a conditional write, a dedup table. Also check the visibility-timeout-vs-processing-time relationship, the mechanical cause of a message reappearing mid-flight ([L05](./lessons/L05-decoupling-serverless-and-events.md)).

**The prod-only permission failure.** Works in dev, denied in prod — and the identity policy is identical. The difference is an SCP or permission boundary that exists only in the production organization/account, or a resource policy on the prod resource, or a condition key (source VPC, MFA, resource tag) that's only satisfied in dev. *How a staff engineer corners it:* refuse to debug this by reading the identity policy, because the identity policy is a red herring by construction. Go straight to the evaluation engine — the Policy Simulator against the *prod* principal and resource, or the encoded reason in the prod denial message — and let it name the layer. The bug lives in the layer you *can't see from dev*, so any method that only looks at what dev and prod share will never find it.

**The disappearing-state bug after a scale event.** Everything is fine until the ASG scales in, or an instance is replaced, or a Lambda cold-starts — and then sessions vanish, cached data is gone, or a "recently written" file isn't there. It's a heisenbug because it only fires when the platform recycles compute, which is exactly when you're not watching. *How a staff engineer corners it:* the symptom *is* the diagnosis — state stored on ephemeral compute. Statelessness is the precondition for scaling ([L06](./lessons/L06-scaling-load-balancing-edge.md)); the bug is any state that lives on an instance instead of in a shared store (ElastiCache, DynamoDB, S3). Corner it by auditing for local state rather than by trying to catch the scale-in, and force the failure in testing by *deliberately* terminating an instance mid-session.

**The us-east-1 cross-region cascade.** Your workload runs in eu-west-1, has no dependency you can name on us-east-1, and yet it degrades during a us-east-1 event — because a "global" control plane (IAM, Route 53, CloudFront, or a DynamoDB global table) that your auth or logging path quietly relies on is anchored there ([L10](./lessons/L10-platform-failure-modes-and-forensics.md)). *How a staff engineer corners it:* you don't corner this one *during* the event — you corner it *before*, by mapping which of your dependencies touch a global control plane, and *during* the event by recognizing the signature (correlated failure that tracks the AWS Health Dashboard, not your deploys) fast enough to stop blaming your own code. The fix is architectural — remove or harden the hidden global dependency — and it belongs to the post-incident, not the incident.

---

## False trails

Symptoms that reliably point people at the wrong cause. Knowing these is what keeps you from spending an hour in the wrong file:

- **Access-denied → "my IAM policy is wrong."** The identity policy is the *least* likely culprit in a prod-only denial, because it's usually the layer that already allows the action. The real cause is disproportionately an SCP, a permission boundary, a resource policy, or a condition key. Reading and re-reading the identity policy is the single biggest permission-debugging time sink ([L08](./lessons/L08-advanced-iam-org-governance.md)).

- **High CPU / high memory → "the host is the problem."** Resource saturation is usually a *symptom*, not a cause — the host is busy *because* of retry storms, a backed-up queue, a slow downstream dependency, or a GC spiral. Chasing the host metric treats the fever instead of the infection. Ask what *drove* the CPU up, not how to give it more CPU.

- **Timeout → "the downstream service is down."** A timeout with empty logs is far more often a *network* problem (security group, NACL, missing NAT route) than a dead service. People restart the healthy downstream service repeatedly while the packet was never arriving. The silence test (error vs timeout) exists precisely to kill this false trail.

- **"It's slow" → "the database is slow."** The database is everyone's favorite suspect and often innocent. Distributed slowness is frequently a *synchronous downstream HTTP call*, a cold start, a cross-AZ hop, or a fan-out — things a trace reveals and a database dashboard hides. Don't accuse the database without a trace that indicts it.

- **Bill spike on a service → "that service got more expensive."** The line item that grew is often a *side effect* usage type (NAT data processing, cross-AZ transfer, egress) attributed to a service that is merely the conduit. "EC2 went up" can actually be "a chatty client crossed an AZ boundary a billion times." Group by usage type, not service, or you'll optimize the wrong thing ([L10](./lessons/L10-platform-failure-modes-and-forensics.md)).

- **Intermittent failure → "it's a flaky network / just retry it."** Intermittent is a *pattern*, and patterns have causes: at-least-once redelivery, a scale event recycling state, eventual consistency, throttling at a quota, one unhealthy instance behind a load balancer serving one request in N. "Flaky" is what we call a bug we haven't localized yet. Group by instance/AZ/tenant and the intermittency usually resolves into something perfectly deterministic.

---

## When to stop debugging

The hardest staff judgment is not *how* to debug — it's *when to stop*. Root cause is a means to reliability, not an end in itself, and there is a point where continuing to root-cause a live incident is actively harming users.

**Mitigate first when the bleeding is ongoing and reversible.** If a recent change lines up with the failure timestamp in CloudTrail, the correct first move is almost always to *roll it back*, not to understand it. You can root-cause a reverted change at leisure with users unharmed; you cannot get back the minutes spent understanding a change while it's still breaking production. The bias is: **stabilize, then investigate.** A staff engineer reaches for rollback the moment change-correlation is plausible, because the cost of an unnecessary rollback is low and the cost of prolonged debugging under fire is high.

**Rollback-first is the default for change-induced incidents; root-cause-first is for the ones where you can't stop the bleeding by reverting** — a platform event, a capacity wall, a data-consistency corruption where rollback doesn't undo the damage. In those, mitigation is *containment* (shed load, fail over to a warm standby per [L09](./lessons/L09-multi-az-vs-multi-region-resilience.md), disable the failing feature via a flag) rather than revert, and you stabilize to a degraded-but-serving state before you dig.

**The stopping heuristic:** if users are actively harmed and a known mitigation exists, take the mitigation *now* and root-cause after. Continue root-causing live only when there is no safe mitigation, or when the mitigation is riskier than the incident. "I almost understand it" is not a reason to let users bleed for ten more minutes.

**Preserve evidence while you stabilize** — this is what separates a clean recovery from an unsolvable post-mortem. Before you roll back, terminate, or clear a queue: snapshot the broken state. Capture the current metric graphs with their timestamps, note the CloudTrail event IDs of the suspect changes, take an EBS snapshot or a memory dump of a wedged instance *before* you replace it, copy the poison messages out of the DLQ *before* you purge it, and export the relevant Logs Insights query results (logs age out and get expensive; the window you need may be gone tomorrow). CloudTrail and Config give you an immutable record of what the configuration *was*, which is why they're worth having on before the incident ([tools](./tools.md)). The rollback fixes the users; the preserved evidence fixes the *bug*, later, without users on the line. Do both — but users first.

---

## See also

- [Tools](./tools.md) — the instrument panel this playbook drives.
- [Concepts ladder](./concepts.md) — the architecture whose failure modes these are.
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — error budgets and the reliability discipline this serves.
- [Incident Response](../incident-response/_index.md) — the human coordination wrapped around the technical debugging.
- [Resilience & Failure Handling](../resilience-failure-handling/_index.md) — designing systems that fail gracefully in the first place.
