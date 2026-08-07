# AWS: Tools

> The staff engineer's instrument panel for the platform — what each AWS-native tool actually answers, how to wield it past the tutorial, and what to wire up before the pager goes off.

The [concepts ladder](./concepts.md) taught you the architecture. This doc is about the instruments you read that architecture *through*. AWS gives you dozens of consoles, CLIs, and query languages; most engineers use three of them and stumble through incidents blind to the rest. A staff engineer knows which pane of glass answers which question, reaches for the right one first, and — the move that separates seniors from staff — has already instrumented the system before anyone needed to look. The incident is not the time to add logging.

A note on scope: everything here is a *diagnostic and operational* instrument. The build-time tools (CloudFormation, Terraform, CDK) live in [L07](./lessons/L07-infrastructure-as-code-and-observability.md) as the way you *create* infrastructure; here we care about how you *observe and interrogate* what's running.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **CloudWatch Metrics + Alarms** | "Is a numeric signal outside its normal band, and since when?" | First glance in any incident; the shape of the graph tells you *when* it broke. |
| **CloudWatch Logs + Logs Insights** | "What did this component actually say while it was failing?" | Once metrics tell you *which* component and *when*; you go read its words. |
| **CloudTrail** | "Who did what, from where, with which credentials, and when?" | Any change-induced incident, any security event, any "it was working an hour ago." |
| **AWS X-Ray / distributed tracing** | "Which hop in this request path ate the latency or threw the error?" | Multi-service request that is slow or failing and you don't know which service. |
| **Cost Explorer + Cost & Usage Report** | "Where is the money going, and what changed?" | Bill spike, cost review, or capacity/architecture decisions with a price tag. |
| **IAM Policy Simulator + `iam` evaluation** | "Would this principal be allowed to do this action on this resource — and which policy decides?" | Any access-denied you can't explain by reading one policy. |
| **VPC Flow Logs + Reachability Analyzer** | "Did the packet even arrive, and if not, which network control dropped it?" | Connectivity failures where the app logs show *nothing* (timeouts, not refusals). |
| **Service Health Dashboard + Health Dashboard (account view)** | "Is this me, or is it AWS?" | Broad, correlated weirdness across unrelated services — before you burn an hour blaming your code. |
| **AWS Config** | "What was this resource's configuration at 3:04am, and how did it drift?" | Compliance drift, "who opened this security group," point-in-time config forensics. |

---

## Core tools, deeply

### CloudWatch Metrics and Alarms — the vital signs

**What it is.** A time-series store for numeric signals emitted by nearly every AWS service (and by your own code via custom metrics). Alarms watch a metric against a threshold over a number of evaluation periods and change state (OK / ALARM / INSUFFICIENT_DATA), optionally firing an SNS notification.

**How a staff engineer actually uses it.** Not by staring at CPU. The tutorial teaches you to alarm on host metrics; the staff move is to alarm on *symptoms the user feels* — error rate, p99 latency, queue depth, DLQ message count — and treat host metrics as explanatory, not primary. When paged, you don't ask "what's high," you ask "**what does the shape say**": a step change points at a deploy or config change (correlate with CloudTrail); a smooth ramp points at a leak, a growing backlog, or organic load crossing a limit; a sawtooth points at retry/GC/scaling oscillation. You read the *edges* of the graph, because the timestamp where normal became abnormal is the single most valuable fact in the first five minutes.

**One power move.** Metric math and anomaly-detection bands. Instead of a static threshold you'll forever be re-tuning, express the alarm as a *ratio* (errors ÷ requests) or wrap the metric in an anomaly-detection band so the alarm fires on deviation from the learned daily/weekly pattern rather than an absolute number. This kills the two failure modes of alarms — the ones that never fire because traffic grew, and the ones that cry wolf every Monday morning.

**Its blind spot.** A metric is a number stripped of its story. It tells you the error rate tripled; it cannot tell you *why*, *which request*, or *what the code was doing*. Standard metric resolution is also coarse (one-minute granularity unless you pay for high-resolution), so a sub-minute brownout can hide entirely between data points. Metrics point; they never explain.

### CloudWatch Logs and Logs Insights — the component's own words

**What it is.** The log aggregation layer: log groups and streams collect stdout/stderr and structured logs from Lambda, ECS, EC2 (via agent), and API Gateway. Logs Insights is a purpose-built query language over those groups.

**How a staff engineer actually uses it.** The difference between a junior and a staff engineer in Logs Insights is *structured logging done up front*. If your logs are freeform strings, Insights is grep with extra steps. If every log line is JSON with a `request_id`, `tenant`, `route`, and `duration_ms`, Insights becomes a real analytics engine: you filter by field, aggregate by route, bucket latency, and pivot on tenant in seconds. The staff engineer arrives at the incident already able to type a query that says "count errors grouped by route over the last fifteen minutes" and get a ranked culprit list — because they made the logs queryable *months ago*.

**One power move.** Carry a correlation ID end-to-end. Stamp a single `request_id` at the edge (API Gateway / ALB) and thread it through every Lambda, queue message, and downstream call. When something breaks, one Insights query on that ID reassembles the entire distributed request from a dozen log groups into one timeline — the poor engineer's distributed trace, and often faster to read.

**Its blind spot.** Logs only contain what you chose to write. The bug in the code path with no log line is invisible here, and verbose logging is expensive at scale (ingestion is billed per GB, and unbounded `console.log` in a hot Lambda is a genuine line item). Logs also lag — there is ingestion delay — so "nothing in the logs yet" during a live incident may mean *not yet*, not *never*.

### CloudTrail — the system of record

**What it is.** An immutable-ish audit log of API calls against your account. **Management events** (control-plane actions: who created, modified, deleted, or assumed) are recorded by default; **data events** (object-level access like S3 GetObject or DynamoDB item reads) are high-volume and opt-in.

**How a staff engineer actually uses it.** CloudTrail is the answer to "**it was working an hour ago.**" Roughly half of all incidents are change-induced, and CloudTrail is where the change is written down. The staff reflex on any sudden-onset incident is: pull the metric timestamp where it broke, then query CloudTrail for every mutating call in the ±15-minute window around it. You are looking for the `RunInstances`, the `PutBucketPolicy`, the `ModifyDBInstance`, the role assumption that shouldn't have happened. This is also the forensic backbone of [L10](./lessons/L10-platform-failure-modes-and-forensics.md) — reconstructing *who assumed which role, from where, doing what*.

**One power move.** Trace the credential chain, not just the actor. A CloudTrail event carries the `userIdentity` — including whether it was a role assumed via STS, the source IP, and the session name. When you see a suspicious action, you can walk *backwards*: which principal assumed that role, and which principal assumed *that* one, until you reach the human or the leaked key at the root. That chain is the difference between "an EC2 instance did it" and "a specific developer's leaked key assumed an admin role from an unfamiliar IP."

**Its blind spot.** CloudTrail tells you the API call happened and succeeded or was denied; it does not tell you the *payload* or the *effect*. It records that `PutObject` ran, not what bytes landed. Management events don't cover data-plane reads unless you enabled data events (and paid for them), so "who read this S3 object" is unanswerable retroactively if you never turned it on. And there is delivery latency — CloudTrail is a forensic tool, not a real-time trip wire (that's GuardDuty's job).

### AWS X-Ray / distributed tracing — the request's journey

**What it is.** Distributed tracing: each request carries a trace ID; each service segment records its span (duration, status, downstream calls), and X-Ray stitches them into a service map and per-request waterfall.

**How a staff engineer actually uses it.** In a monolith you profile; in a distributed system you *trace*, because the slow thing is rarely where the symptom appears. A user complains the checkout is slow; the API Gateway looks fine, the checkout Lambda looks fine, and the trace reveals a downstream DynamoDB call fanning out to a synchronous third-party HTTP call that p99s at two seconds. The staff engineer reads the service map for the *fattest edge* and the waterfall for the *widest span*, and ignores everything else. Tracing turns "the system is slow" into "this specific hop is slow" — the only version of the sentence you can act on.

**One power move.** Annotate spans with business dimensions (tenant, plan tier, feature flag) so you can slice traces by *who* is affected. "It's slow" and "it's slow only for enterprise-tier tenants whose requests route through the new caching path" are different bug reports, and the second one is nearly solved already.

**Its blind spot.** Tracing needs instrumentation on every hop; an un-instrumented service is a black hole in the map where latency vanishes and reappears with no explanation. Sampling (you rarely trace 100% of traffic) means the *specific* slow request a user reported may not have been sampled at all. And tracing shows you *where* time went, not *why* — a fat span still sends you to logs and metrics for the root cause.

### Cost Explorer and the Cost & Usage Report — following the money

**What it is.** Cost Explorer is the interactive spend-analysis console (filter and group by service, account, tag, usage type). The Cost & Usage Report (CUR) is the exhaustive line-item export you query in Athena when Cost Explorer's granularity runs out.

**How a staff engineer actually uses it.** Cost is a diagnostic signal, not just an accounting one. A staff engineer treats a bill spike like a latency spike: *what changed, and when*. The move is to group by usage type, not just by service — because "EC2" going up means nothing, but "EC2 — NAT Gateway data processing" going up tells you exactly which architectural trap you fell into (see [L10](./lessons/L10-platform-failure-modes-and-forensics.md): NAT processing + cross-AZ + egress stacking is the classic order-of-magnitude networking overspend). Tags are what make this possible; without a tagging strategy you get one undifferentiated number and cannot attribute $40k/month to any team.

**One power move.** Query the CUR in Athena for cost-per-unit-of-work. Dividing spend by requests, tenants, or transactions turns an abstract bill into an efficiency metric you can trend — and it surfaces the workload whose cost grows *faster* than its traffic, which is where the architectural leak is.

**Its blind spot.** Cost data is delayed by up to a day and is not real-time — you cannot watch a runaway cost live here. It also attributes spend to *usage types*, not to *root causes*: it tells you NAT processing cost $9k, not that a chatty S3 client should have used a gateway endpoint. It shows the *what*, and leaves the *why* to your architectural knowledge.

### IAM policy evaluation and the Policy Simulator — the "why is this denied"

**What it is.** The Policy Simulator lets you test whether a given principal is allowed a given action on a given resource, showing which statement decides. Behind it sits the full evaluation engine from [L08](./lessons/L08-advanced-iam-org-governance.md): explicit deny always wins, and an allow requires SCP ∩ identity policy ∩ resource policy ∩ permission boundary to *all* permit.

**How a staff engineer actually uses it.** Access-denied errors are the most-misdiagnosed failures on AWS because the answer lives across four policy layers and most people only read one. The staff move is to stop reading the identity policy in isolation and ask the evaluation engine directly: is there an *explicit deny* anywhere (an SCP at the org level, a boundary on the role)? Is the *resource* policy in play (S3 buckets, KMS keys, and cross-account access are governed by the resource side too)? The simulator collapses hours of squinting at JSON into one authoritative answer with the deciding statement highlighted.

**One power move.** Read the *encoded reason* in the denial itself. A well-formed AWS access-denied message frequently names the deciding mechanism — an explicit deny, a missing permission, an SCP, or a boundary. Learning to parse which layer the error is quoting tells you *which* of the four policy documents to open before you touch the simulator at all.

**Its blind spot.** The simulator evaluates policy as written; it can miss context that only exists at runtime — condition keys that depend on request context (source IP, MFA state, tags on the actual resource), session policies passed at assume-role time, and eventual-consistency lag right after a policy edit. A simulation that says "allowed" while production says "denied" usually means a runtime condition the simulator couldn't reproduce.

### VPC Flow Logs and Reachability Analyzer — did the packet arrive

**What it is.** Flow Logs record accepted/rejected connection metadata (source, dest, port, action) at the VPC/subnet/ENI level. Reachability Analyzer statically evaluates whether a path *could* work given your route tables, security groups, and NACLs — without sending a packet.

**How a staff engineer actually uses it.** When the application logs show *nothing* — a timeout, not a connection refused — the failure is below the app, and the app-layer tools are all blind. The staff engineer's tell for a network problem is silence: no error, no log, just a hang. Flow Logs answer "did the packet even get here, and was it ACCEPTed or REJECTed," and a REJECT immediately incriminates a security group or NACL. Reachability Analyzer is the *pre-incident* version: it proves a path is valid before you deploy, and during an incident it tells you exactly which hop breaks the chain without trial-and-error.

**One power move.** Reach for Reachability Analyzer *before* Flow Logs when you have a suspected-but-not-yet-broken path. It reasons over your network config symbolically, so it can say "this security group has no rule for that port" in seconds — no waiting for traffic to reproduce the failure.

**Its blind spot.** Flow Logs capture connection metadata, not payload — they tell you a packet was accepted, not that the *application* on the other end answered correctly. They also don't cover every scenario (some traffic like certain link-local and DNS paths is excluded), and there's aggregation delay. A green Flow Log with a broken app means the network is fine and your problem is a layer up.

---

## Choosing under pressure

The instinct to build muscle memory around: **read the signal that localizes fastest, then descend.** Concretely, for the situations you'll actually face:

- **"The site is throwing errors / is slow" (sudden onset).** Metrics first — find the *timestamp* the shape changed. Then CloudTrail for the ±15-minute change window (was it a deploy?). If it's a distributed slowness with no obvious change, X-Ray to find the fat hop, then Logs Insights on that component. Order matters: metrics give you *when* and *which*, CloudTrail gives you *what changed*, tracing gives you *where*, logs give you *why*.

- **"Access denied and I don't understand why."** Skip the logs entirely — this is a policy question. Read the denial message for the deciding layer, then the Policy Simulator to confirm which of SCP / identity / resource / boundary said no. Do not start editing policies until the engine has told you which document to edit ([L08](./lessons/L08-advanced-iam-org-governance.md)).

- **"Service A can't reach service B" (timeout, not refusal).** Network until proven otherwise. Reachability Analyzer for the path if it's a new/changed route; Flow Logs for ACCEPT/REJECT if it was working and stopped. Only after the network is cleared do you go to the app's logs — the silent hang is almost never an application bug.

- **"The bill jumped."** Cost Explorer grouped by *usage type* (not service) to name the line item, then map that usage type to the architecture (NAT processing → missing gateway endpoint; cross-AZ → chatty co-located services in different AZs; idle provisioned capacity → forgotten resources). CUR-in-Athena only when Cost Explorer's granularity runs out.

- **"Everything is weird across unrelated services."** Check the AWS Health Dashboard *first*. Before you spend an hour blaming your code, rule out that us-east-1 or a shared control plane is having a day ([L10](./lessons/L10-platform-failure-modes-and-forensics.md)). "Is this me or is it AWS" is a two-minute question that saves an hour of misdirected effort.

---

## Setup that pays rent

Every tool above is only as good as the instrumentation you did *before* the incident. This is the staff move that no tutorial teaches, because tutorials are written in peacetime. Wire these up now, while nothing is on fire:

- **Symptom-based alarms, not resource alarms.** Alarm on error rate, p99 latency, queue depth, and DLQ count — the things a user or an SLA feels — routed to an SNS topic that actually pages someone. Alarming on CPU tells you a machine is busy; alarming on error rate tells you a customer is hurting. Get the DLQ alarm especially: a silently backing-up dead-letter queue is work being lost with no symptom until someone notices missing data days later ([L05](./lessons/L05-decoupling-serverless-and-events.md)).

- **Structured JSON logging with a correlation ID, from day one.** Retrofit is painful; greenfield is free. Every log line as JSON, every request stamped with an ID at the edge and threaded through every hop. This is the single highest-leverage thing you can do to make future incidents fast, because it turns Logs Insights from grep into a query engine and gives you a distributed timeline without full tracing.

- **CloudTrail on, organization-wide, delivering to a locked-down account.** Management events are on by default, but a staff engineer ensures the trail is org-wide, that the destination bucket is in a separate security/logging account an attacker can't reach, and decides *deliberately* whether the extra cost of data events is worth it for your sensitive buckets. You cannot forensically reconstruct an event that was never recorded.

- **A tagging strategy, enforced.** Tags are the join key for both cost attribution and operational queries. Decide the tag taxonomy (owner, environment, service, cost-center), enforce it with SCPs or tag policies, and you get both a legible bill and the ability to answer "show me everything this team owns" in one query. Untagged infrastructure is invisible infrastructure.

- **Tracing instrumentation on service boundaries.** Enable X-Ray (or your tracing stack) on the hops *between* services before you have a latency mystery, so the service map is already populated when you need it. An un-instrumented boundary during an incident is the one hop you can't see — exactly where the bug likes to hide.

- **VPC Flow Logs enabled on production subnets.** Cheap insurance. When the silent-timeout incident arrives, you want the ACCEPT/REJECT record already flowing — you cannot enable Flow Logs retroactively for a failure that already happened.

The through-line: observability is not a tool you buy during the incident, it's a posture you establish before it. The engineers who resolve incidents in minutes are not faster typists — they instrumented the system in peacetime so that when the pager fires, every question they need to ask already has a place to get answered.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook that drives these instruments during an actual incident.
- [Concepts ladder](./concepts.md) — the architecture these tools observe.
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — SLOs, error budgets, and the operational discipline these tools serve.
- [Incident Response](../incident-response/_index.md) — the human process wrapped around the technical diagnosis.
- [Cloud Cost & FinOps](../cloud-cost-finops/_index.md) — going deeper on Cost Explorer, CUR, and the economics behind the networking traps.
