# Resilience Architecture: Multi-AZ vs Multi-Region, Control Plane vs Data Plane

> **How far do you spread, and what does it cost you?**: Every resilience decision is a tradeoff between the blast radius you can survive, the consistency you can maintain, and the money you are willing to spend — and the control-plane/data-plane distinction is what keeps your recovery from failing at the worst possible moment.

**Tier:** Expert  ·  **Lesson handle:** Design and document a warm-standby DR posture for a stateful app across two Regions: state the RTO/RPO, the replication mechanism, the failover trigger, and prove the failover path depends only on data-plane operations — no control-plane API call required to recover.

---

## Intuition

Imagine a hospital system with two campuses — Main Campus and the Satellite Campus twelve miles away. Every night, Main Campus replicates all patient records to Satellite. A skeleton crew and a small ward of pre-made beds wait there, ready to receive patients.

If Main Campus has a burst pipe, the ambulances reroute. Satellite can admit patients immediately at reduced throughput, using the replicated records. No one needs to call the hospital administrator to authorize building a new ward — the beds already exist. That is warm standby.

Now picture a different failure: the hospital system's *central scheduling software* — the thing that authorizes bed assignments — goes down along with Main Campus. If your recovery plan requires that software to spin up the Satellite ward, you are stuck. The very tool you need to recover is part of what failed.

That is the control plane trap. AWS's own services — the APIs you call to provision EC2 instances, create Auto Scaling events, trigger Lambda invocations — have higher failure rates during broad incidents than the services that simply *serve traffic*. EC2's RunInstances API (control plane) is more fragile under large-scale stress than an already-running EC2 instance answering HTTP requests (data plane). A recovery plan that calls `RunInstances` during a regional event may fail at exactly the moment it must succeed.

The Well-Architected Framework's REL11-BP04 distills this into one sentence: **rely on the data plane, not the control plane, during recovery.** Pre-provision everything. Pre-warm every resource. Use DNS — a data-plane operation — to redirect traffic, not API calls to spin up new capacity.

---

## What's Actually Happening

### The Fault-Isolation Hierarchy

AWS infrastructure is organized into a nesting of fault boundaries.

**Availability Zones** are the innermost boundary. Each AZ is physically distinct — independent power substations, separate cooling, independent networking, connected to other AZs in the Region over fully redundant, dedicated metro fiber. AWS designs them to be up to ~100 km apart, close enough for single-digit millisecond inter-AZ latency (which enables synchronous replication) but far enough to prevent correlated physical failures. A tornado, flood, or power-grid failure is unlikely to hit two AZs simultaneously. This is a hard engineering guarantee AWS has published and maintained.

A **Region** is a collection of three or more AZs sharing a common geography and a common set of AWS service endpoints. Critically, a Region also shares a *control plane* — the API surface through which you create, update, and delete resources. When a Region-wide event occurs (not just one AZ, but the broader region-level infrastructure), the control plane is more likely to be impaired than the data plane. The shared-fate events that affect whole Regions — routing misconfigurations, software deployments with broad blast radius, extreme weather affecting multiple AZs at once — are rare but documented.

**Cross-Region** is the outermost boundary. Two Regions are fully independent: separate control planes, separate power grids, separate physical infrastructure. This gives you the highest fault isolation, but at a cost: latency between Regions is measured in tens of milliseconds, replication is inherently asynchronous (unless you accept that latency), and every resource must be provisioned twice.

```mermaid
flowchart TD
    subgraph XR["Cross-Region boundary — fully independent"]
        subgraph R1["Region: us-east-1 (primary)"]
            direction LR
            CP1["Shared control plane<br/>(RunInstances, CreateBucket, ...)"]
            AZ1["AZ-1"]
            AZ2["AZ-2"]
            AZ3["AZ-3"]
            CP1 -.provisions.-> AZ1
            CP1 -.provisions.-> AZ2
            CP1 -.provisions.-> AZ3
        end
        subgraph R2["Region: us-west-2 (recovery)"]
            direction LR
            CP2["Independent control plane"]
            AZ4["AZ-1"]
            AZ5["AZ-2"]
            CP2 -.provisions.-> AZ4
            CP2 -.provisions.-> AZ5
        end
    end
```

**Each ring is a wider fault boundary at a steeper cost: AZs share nothing physical but sit ~100km apart for sync replication; Regions share nothing at all, including the control plane you'd need to recover.**

### Control Plane vs Data Plane

AWS services are split internally into two functional halves:

The **control plane** (sometimes called the management plane) handles CRUDL operations: Create, Read, Update, Delete, List. These are the API calls you make to provision resources. `RunInstances`, `CreateBucket`, `UpdateAutoScalingGroup`, `DescribeInstances` — all control plane. Control planes are optimized for consistency and correctness, not raw availability. They often rely on consensus systems, distributed metadata stores, and coordination mechanisms that are harder to keep available under unusual conditions.

The **data plane** handles the actual work: serving HTTP requests through a load balancer, routing DNS queries, reading and writing from a database, caching key lookups, receiving SQS messages. Data planes are optimized for high availability and low latency. They are architecturally simpler — they serve traffic that was already configured, without needing to reach consensus about new configuration.

The implication: an ALB that is already running will continue routing traffic during a control-plane impairment. But if your DR plan says "spin up new ALB targets in the standby Region," you are making a control-plane call to provision those targets — and that call may fail when you most need it.

**Static stability** (REL11-BP05) is the architectural response: design your system so that it can operate through any single dependency failure using pre-existing resources, without requiring control-plane calls to respond to an event. The capacity exists before the event. The routing decision is pre-wired. Recovery is purely a matter of redirecting traffic.

### The DR Spectrum

AWS defines four canonical recovery strategies along a cost/recovery-speed axis:

**Backup and Restore** is the simplest and cheapest. You snapshot your data regularly (S3, RDS automated backups, EBS snapshots) and replicate those backups cross-region. In a disaster, you provision everything from scratch in the recovery Region. RTO is measured in hours to days. RPO matches your backup interval — potentially hours of data loss. Cost is low: you pay for storage, not for running infrastructure. This is appropriate for non-critical workloads where extended downtime is acceptable.

**Pilot Light** keeps a minimal core always running in the recovery Region — specifically, the parts that take longest to provision or that hold state. For a typical web application, that means a database replica is running and replicating continuously, but the compute tier (EC2, Lambda, containers) is not running. In a failover, you light the pilot: you point DNS at the recovery Region, and you use IaC or automation to provision the compute layer. RTO is measured in tens of minutes to an hour or two (limited by compute provisioning time). RPO is seconds to low minutes (limited by replication lag). Cost is moderate: you pay for the standby database but not idle compute.

**Warm Standby** goes further: the recovery environment is fully provisioned and running at reduced capacity, processing no real traffic but able to do so immediately. The database is a live replica. The application tier has running instances behind a load balancer. All you need to do is scale up and shift DNS. RTO drops to minutes. RPO can be seconds or better, depending on the replication mechanism. Cost is meaningfully higher — you are paying for a second, smaller version of your production environment.

**Active-Active** runs full production load in both (or more) Regions simultaneously. Traffic is distributed across Regions by latency-based or weighted DNS. Both Regions write to state, which means you need a data store that handles multi-region, multi-master writes — DynamoDB Global Tables being the canonical AWS example, with Aurora Global Database as an option under specific consistency constraints. RTO approaches zero (the surviving Region was already handling traffic). RPO can approach zero with multi-region strong consistency, though at additional latency cost. Cost is the highest: you pay for full production capacity in every Region.

### Data Consistency and the Cost of Multi-Region

The hardest problem in multi-region architecture is not networking or capacity — it is **data consistency under concurrent writes**.

When a single Region handles all writes, consistency is straightforward: your database has one authoritative writer. When you go active-active, both Regions accept writes, and the replication between them introduces a window where the two regions hold divergent state. Conflict resolution strategies — last-write-wins, application-level vector clocks, avoid-conflict design patterns — all impose cognitive overhead and correctness constraints on your application code.

DynamoDB Global Tables, as of June 2025, offers multi-Region eventual consistency (MREC) and multi-region strong consistency (MRSC). MRSC synchronously replicates writes to at least one other Region before returning success — giving you consistent reads across regions, but at the cost of additional write latency proportional to the inter-region network round trip. MREC replicates asynchronously and resolves conflicts with last-write-wins, which is acceptable for many workloads but requires your application to be designed around it.

Aurora Global Database replicates storage-level changes from the primary Region's writer to secondary Regions with typical lag under one second, giving you an RPO of roughly one second for unplanned failures. Its managed planned failover (for scheduled maintenance or tested DR drills) achieves RPO of zero by synchronizing before promoting the secondary. The secondary cluster is read-only under normal conditions and must be promoted to accept writes — a process that itself involves control-plane operations — which is why you should rehearse this path and ideally pre-automate it.

### Route 53 and the Data-Plane Failover Principle

Route 53 is a global, highly available DNS service. Its *query-answering path* is a data plane — DNS resolvers around the world are simply returning IP addresses they already know. Route 53 health checks poll your endpoints and, when a health check fails, suppress the record for the unhealthy endpoint, causing resolvers to return the healthy address instead.

The important architectural property: **updating which record is returned is a data-plane operation**. Route 53 does not need to provision new infrastructure when a health check trips — it just changes the answer it serves from a pre-loaded routing policy. This is why health-check-driven DNS failover is the canonical tool for static-stability-preserving multi-region recovery.

**Route 53 Application Recovery Controller (ARC)** is a more sophisticated evolution of this pattern. ARC manages routing controls — on/off switches for traffic — hosted on a cluster of five regional endpoints designed to be available even during broad AWS failures. A routing control is linked to a Route 53 health check. Flipping the routing control (via any of the five cluster endpoints) changes the health check state, which changes DNS resolution, which redirects traffic. Crucially, the routing control cluster is a *data plane* — it serves reads and writes against pre-existing state. The DNS redirection itself is a data plane operation. No new resources are provisioned. ARC also supports safety rules — guardrails that prevent you from accidentally turning off all Regions simultaneously during a failover.

TTL matters here. If your DNS record has a TTL of 300 seconds, clients may keep hitting the failed endpoint for up to five minutes after Route 53 stops returning it. For warm-standby DR, a TTL of 60 seconds on your top-level failover records is a reasonable balance between DNS caching performance and failover speed. During a live failover, you cannot retroactively lower TTL — the cached value is already in resolvers. Set it low before you need it.

### Why Multi-Region Is Expensive and Hard

Going multi-region is not just "twice the cost." The compounding costs are:

**Infrastructure duplication.** Every stateful service — database clusters, caches, message queues, secrets, certificates — must exist in both Regions. Managed services like RDS and ElastiCache charge by the hour whether or not they are serving production traffic.

**Data transfer costs.** Replication traffic between Regions crosses the internet backbone (or AWS's private backbone for some services). The volume can be significant for write-heavy workloads. Check current AWS pricing for cross-region data transfer rates, which vary by source and destination Region.

**Operational complexity.** IaC stacks, deployment pipelines, and monitoring must all be Region-aware. Secrets must exist in both Regions' Secrets Manager or Parameter Store. IAM roles must be replicated or designed to work cross-region.

**Latency impact on active-active writes.** If your application is active-active and uses MRSC or synchronous cross-region replication, every write waits for cross-region acknowledgment. Inter-region latency between, say, us-east-1 and us-west-2 is roughly 60–80ms. That is a meaningful tail-latency hit for any synchronous write path.

**Consistency trade-offs.** Asynchronous replication means your recovery Region may lag behind by seconds. If you failover and the customer's most recent order hasn't replicated yet, you have data inconsistency. Your application and operations runbook must account for this.

For most workloads at most stages, **multi-AZ within one Region is the right default**: it covers the failure modes that are orders of magnitude more common (single AZ loss), at a fraction of the cost, with synchronous replication that gives you zero RPO for database writes. Go multi-region when your business SLA demands an RTO and RPO that multi-AZ cannot deliver, or when a regulatory requirement specifies geographic redundancy across distinct infrastructure domains.

---

## The Workflow (copy this)

This procedure walks you through designing and documenting a warm-standby DR posture for a stateful web application. Use it as a live exercise during an architecture review or as a design template for a real system.

**Step 1: Characterize the workload**

Write down, in plain language:
- What does this application do?
- What is the business cost of one hour of downtime? One day?
- What is the business cost of losing one minute of transaction data? One hour?

These answers drive every subsequent decision. Be specific. "We can tolerate 30 minutes of downtime and 5 minutes of data loss" is a design constraint. "We need high availability" is not.

**Step 2: Choose your RTO and RPO targets**

Based on the business characterization above, commit to numbers:
- RTO target: maximum acceptable time from incident detection to service restoration
- RPO target: maximum acceptable data loss measured in time

Match these to the DR strategy they imply:
- RTO hours / RPO hours → backup-and-restore
- RTO 1–2 hours / RPO minutes → pilot light
- RTO minutes / RPO seconds → warm standby
- RTO seconds / RPO seconds → active-active

**Step 3: Select your recovery Region**

Choose a secondary Region that is geographically distinct from your primary. For a primary in us-east-1, a common choice is us-west-2 or eu-west-1. Ensure the services you depend on are available in the target Region (not all services are available in all Regions). Pre-deploy your VPC, subnets, security groups, and IAM roles in the secondary Region now, before you need them.

**Step 4: Design your state replication**

For each stateful service in your architecture, identify the replication mechanism and its lag:

- RDS Multi-AZ (same Region): synchronous, ~0 RPO within the Region. Does not protect against Region loss.
- Aurora Global Database (cross-region): asynchronous storage replication, typical lag <1 second, RPO ~1 second.
- RDS cross-region read replica: asynchronous, replication lag depends on write volume, RPO typically seconds to low minutes.
- DynamoDB Global Tables MREC: asynchronous, eventual consistency, RPO seconds.
- DynamoDB Global Tables MRSC: synchronous to at least one other Region, RPO ~0, additional write latency.
- S3 Cross-Region Replication (CRR): asynchronous, typically seconds to minutes, does not replicate deletes by default (configurable).
- ElastiCache: no native cross-region replication; rebuild from source of truth on failover, or accept the cache being cold.

For warm standby with a target RPO of seconds, Aurora Global Database or RDS cross-region read replica is the standard choice.

**Step 5: Pre-provision the standby compute tier**

In the recovery Region, deploy your application stack at reduced capacity:
- An ALB in the recovery Region VPC, with a target group.
- An Auto Scaling Group (ASG) with a minimum capacity of 2 instances (one per AZ), using your standard AMI and launch template.
- The instances should be running and passing health checks, but serving no real traffic.

The ASG minimum-2 is critical. During a real DR event, you do not want to rely on ASG scale-out (a control-plane operation involving the EC2 fleet API) to bring up your first instances. They must already exist. During scale-up after failover, the control plane has time to stabilize; the first response must be data-plane only.

**Step 6: Configure Route 53 for failover routing**

Create a Route 53 hosted zone (if you don't already have one) with:
- A primary routing record (type A, Alias to your primary Region's ALB) with a health check attached and a Failover routing policy set to PRIMARY.
- A secondary routing record (same name, Alias to your recovery Region's ALB) with Failover routing policy set to SECONDARY.
- Set TTL on both records to 60 seconds.

Route 53 health checks should check a meaningful endpoint — `/health` on your application — not just whether TCP port 443 is open. The health endpoint should verify the application can reach its database and return a 200 only if the application is genuinely functional.

If you require manual control over failover (rather than automatic health-check-driven DNS), consider Route 53 ARC routing controls in front of these health checks. ARC lets you explicitly flip a switch to failover rather than relying on automated health check evaluation alone — useful when you want human-in-the-loop confirmation before redirecting production traffic.

**Step 7: Automate the database promotion**

When the primary Region fails, your Aurora Global Database secondary cluster must be promoted to become a read-write cluster. Document and automate this step:
- Use an AWS Systems Manager (SSM) runbook or a Lambda function that calls the Aurora `failover-global-cluster` API (a control-plane call — acknowledge this).
- Accept that database promotion requires a control-plane call. This is unavoidable for Aurora. What you can control is whether this automation is pre-built, tested, and runbook-documented, so that it runs in minutes rather than requiring manual portal navigation under stress.
- After promotion, update any application-level DB connection strings if they were pointing to the primary cluster endpoint by name rather than going through Route 53 or a DNS CNAME.

**Step 8: Document and test the failover runbook**

Write, in numbered steps, exactly what happens during a failover. Include:
1. How the incident is detected (CloudWatch alarm, manual observation, pager alert).
2. Who is authorized to declare a failover event.
3. The exact commands or console steps to promote the Aurora secondary.
4. Verification: how do you confirm the recovery Region is serving traffic correctly?
5. Failback: how do you return to the primary Region once it recovers (planned switchover, not another unplanned failover)?

Run a DR drill at least annually. Measure actual RTO and RPO during the drill. The first time you discover your runbook is incomplete should not be during a production incident.

---

## Produce the Artifact

Fill in the following template for your application. This is the deliverable that proves this rung.

---

### Warm-Standby DR Design: `[Application Name]`

**Date:** ___________  
**Author:** ___________  
**Primary Region:** ___________  
**Recovery Region:** ___________

---

#### 1. RTO and RPO Targets

| Metric | Target | Rationale |
|--------|--------|-----------|
| RTO | ___ minutes | [business justification] |
| RPO | ___ seconds | [business justification] |

---

#### 2. Architecture Summary

*Brief description of the application: what it does, key stateful components (databases, caches, queues), approximate write throughput.*

---

#### 3. Replication Mechanism

| Component | Service | Replication Type | Typical Lag | Notes |
|-----------|---------|-----------------|-------------|-------|
| Primary database | Aurora PostgreSQL Global Database | Asynchronous storage replication | < 1 second | Secondary is read-only until promoted |
| Object storage | S3 with Cross-Region Replication | Asynchronous | Seconds to minutes | Delete markers replicated; versioning required |
| Cache | ElastiCache (Redis) | None (cold on failover) | N/A | Rebuilt from DB on first request |
| Session state | DynamoDB Global Tables (MREC) | Asynchronous | Seconds | Acceptable; session loss tolerable |

*Adjust rows for your actual architecture.*

---

#### 4. Pre-Provisioned Standby Resources (Recovery Region)

Confirm each item exists and is running in the recovery Region **before** a DR event:

- [ ] VPC with subnets in at least 2 AZs
- [ ] Security groups mirroring primary Region
- [ ] ALB with listener on port 443, ACM certificate for the domain
- [ ] Target group with health check on `/health`
- [ ] Auto Scaling Group: min=2, desired=2, max=10, using current production AMI
- [ ] EC2 instances passing health checks (traffic = 0, but running)
- [ ] IAM roles and instance profiles
- [ ] Secrets Manager entries (DB credentials, API keys) — replicate via cross-region secret replication
- [ ] Aurora Global Database secondary cluster (read-only)
- [ ] Parameter Store entries for environment-specific config

---

#### 5. Failover Trigger

**Detection mechanism:** CloudWatch Alarm on primary Region ALB `HealthyHostCount < 1` for 2 consecutive 1-minute periods, firing a PagerDuty/SNS notification.

**Decision authority:** On-call engineering lead (manual gate before DNS flip).

**Automation:** SSM Runbook `DR-WarmStandby-Failover` — pre-tested, requires one human approval step.

---

#### 6. Failover Path — Data Plane Operations Only

The following steps require **no new resource provisioning** (no control-plane calls to create resources):

| Step | Action | Mechanism | Control Plane? |
|------|--------|-----------|---------------|
| 1 | Stop traffic to primary | Route 53 health check trips (automatic) or ARC routing control flipped (manual) | **No** — DNS data plane |
| 2 | Route traffic to recovery Region | Route 53 returns secondary ALB alias | **No** — DNS data plane |
| 3 | Recovery Region ALB routes to running EC2 instances | Existing ALB + target group, instances already passing health checks | **No** — existing resources |
| 4 | Promote Aurora secondary to read-write | `aws rds failover-global-cluster` CLI call | **Yes** — unavoidable; pre-scripted |
| 5 | Scale out compute in recovery Region | ASG increases desired count | **Yes** — control plane; runs after traffic is flowing, not before |

**Design intent:** Steps 1–3 complete in under 2 minutes using only data-plane operations. Traffic is flowing before the database promotion (step 4) completes. The application serves read traffic and queues writes (or returns a degraded-mode response) during the brief database promotion window.

**Why steps 4–5 are acceptable here:** Database promotion (step 4) is a control-plane call, but it is pre-scripted and idempotent. The first traffic response (steps 1–3) does not depend on it. Scale-out (step 5) runs after traffic is already flowing; the two pre-warmed instances (min=2) handle reduced capacity until it completes.

```mermaid
sequenceDiagram
    participant CW as CloudWatch Alarm
    participant OC as On-Call Engineer
    participant R53 as Route 53 / ARC (data plane)
    participant ALB as Recovery ALB + pre-warmed EC2
    participant RDS as Aurora Secondary
    participant ASG as Recovery ASG

    CW->>OC: HealthyHostCount < 1, 2 min → page
    OC->>R53: Approve failover (human gate)
    R53->>ALB: Return secondary alias (data-plane DNS change)
    ALB-->>ALB: Already-running instances start serving traffic
    par Traffic flows immediately
        ALB->>ALB: Serve reads / degraded writes
    and Control-plane work happens in parallel
        OC->>RDS: failover-global-cluster (control plane)
        RDS-->>ALB: Read-write endpoint promoted
        R53->>ASG: Scale desired count up (control plane)
        ASG-->>ALB: Full capacity online
    end
```

**Traffic starts flowing within ~2 minutes on data-plane steps alone (1–3); the control-plane calls (4–5) run in parallel afterward, not as a blocking prerequisite.**

---

#### 7. Estimated RTO Breakdown

| Phase | Duration | Notes |
|-------|----------|-------|
| Incident detection | 2–5 min | CloudWatch alarm evaluation period |
| Human decision gate | 5–10 min | On-call lead confirms and approves |
| DNS propagation | 1–2 min | 60-second TTL; resolver caches expire |
| Aurora secondary promotion | 1–5 min | Depends on replication queue flush |
| Scale-out to full capacity | 5–10 min | ASG launching additional instances |
| **Total (worst case)** | **~30 min** | Within RTO target |

---

#### 8. Failback Plan

Once the primary Region is healthy:

1. Verify primary Region infrastructure is stable.
2. Use Aurora Global Database managed planned failover (RPO=0) to promote primary Region back to writer.
3. Drain recovery Region traffic gradually using Route 53 weighted routing (90/10, then 100/0).
4. Verify application health on primary.
5. Reset Route 53 to primary-only routing.
6. Scale recovery Region ASG back to warm-standby min=2.

---

## Pitfalls

**Pitfall 1: Relying on Auto Scaling to spin up the first instances during a failover.**

If your warm-standby ASG has min=0 or desired=0, the first thing that happens during failover is a burst of `RunInstances` API calls. During a large-scale AWS event, the EC2 control plane may be impaired. You get stuck waiting for instances that cannot launch.

Fix: Set min=2 (or whatever your minimum viable capacity is) in your standby ASG. The instances cost you money — but they are insurance, not waste.

---

**Pitfall 2: DB connection strings hardcoded to the primary Region endpoint.**

After Aurora Global Database promotion, the secondary cluster has a new writer endpoint. If your application is configured with a literal endpoint hostname from the primary Region, it will fail to connect after failover.

Fix: Use a CNAME or Route 53 record you control for the DB endpoint, and update it during failover. Or use Aurora's writer endpoint through a discoverable DNS name that updates as part of the promotion. Test this path in your DR drill.

---

**Pitfall 3: High DNS TTL on the failover record.**

You set up perfect health-check-driven failover, but your A record has TTL=3600. When the primary fails, resolvers worldwide continue returning the failed IP for up to an hour.

Fix: Set TTL to 60 seconds on any record that participates in failover logic. Do this before you need it — you cannot reduce TTL retroactively on a cached record.

---

**Pitfall 4: Never testing the DR runbook.**

You have a warm standby environment. You have a runbook. You have never run it. The first time the Aurora promotion command runs is during a 2am production incident.

Fix: Run a full DR drill — actual traffic failover to recovery Region, real database promotion — at least once a year. Measure RTO and RPO from the drill. Update the runbook with what you learn. Some organizations run quarterly partial drills (DNS failover only, without promoting the database) to verify the traffic-switching path.

---

**Pitfall 5: Treating multi-region as a substitute for multi-AZ.**

Multi-AZ failures (a single AZ going down) are far more common than Region-wide events. If your architecture does not survive an AZ loss, you need to fix that first. Adding cross-region replication on top of a single-AZ primary does not help you during the common case.

Fix: Ensure your primary Region architecture is already multi-AZ: RDS Multi-AZ or Aurora with multi-AZ writer, ALB across at least 2 AZs, ASG spanning at least 2 AZs. Multi-region is the outer ring of defense, not the first.

---

**Pitfall 6: Active-active without designing for write conflicts.**

You deploy DynamoDB Global Tables in active-active mode because "zero RTO sounds good." You do not design around the eventual consistency model. Six months later, a customer writes in two Regions simultaneously and one write silently wins last-write-wins, losing an order.

Fix: If you choose active-active, architect your write paths to avoid conflicts — route a given user's writes to a single Region (with failover), use MRSC for workloads that require strong consistency (accepting the latency penalty), or design your data model so that concurrent writes on the same item are impossible.

---

**Pitfall 7: Forgetting non-database state.**

You replicate your RDS database. You forget that your application also stores session tokens in ElastiCache, uploads to an S3 bucket that is not configured with CRR, and has secrets in Secrets Manager that were never replicated to the recovery Region.

Fix: Inventory every piece of state the application writes and reads, not just the primary database. For each piece: what is the replication mechanism, what is the lag, what is the failover behavior? S3 CRR covers object storage. ElastiCache requires either accepting a cold cache or designing the application to rebuild it. Secrets Manager has native cross-region replication — enable it.

---

## Terms Used

- **Availability Zone (AZ):** A physically distinct data center or cluster of data centers within a Region, with independent power, cooling, and networking. The primary fault-isolation boundary within a Region.

- **Region:** A geographic area containing three or more AZs, connected by high-bandwidth private networking. Regions share a control plane and are the unit at which most AWS services are provisioned.

- **Control plane:** The API surface for creating, updating, deleting, and listing AWS resources (CRUDL). Examples: `RunInstances`, `CreateBucket`, `UpdateAutoScalingGroup`. Optimized for consistency; less available than the data plane during broad failure events.

- **Data plane:** The serving path that delivers the actual service to end users — answering DNS queries, routing HTTP traffic, reading database rows, serving cached values. Optimized for high availability and low latency. Pre-existing resources serve traffic without needing control-plane calls.

- **Static stability:** An architectural property where the system can survive any single dependency failure using only pre-existing resources, without requiring control-plane operations to respond to the event.

- **REL11-BP04:** Well-Architected best practice: "Rely on the data plane and not the control plane during recovery." Pre-provision capacity; use DNS for traffic switching; avoid provisioning new resources as part of the recovery path.

- **RPO (Recovery Point Objective):** The maximum acceptable amount of data loss, expressed as a time window. "RPO of 30 seconds" means you can lose at most 30 seconds of transactions.

- **RTO (Recovery Time Objective):** The maximum acceptable duration of service downtime, measured from incident start to service restoration.

- **Backup and Restore:** DR strategy with highest RTO/RPO (hours) and lowest cost. Restores from snapshots/backups in a new Region from scratch.

- **Pilot Light:** DR strategy where only the stateful core (database replica) runs continuously in the recovery Region. Compute is provisioned during failover. RTO: tens of minutes to ~2 hours.

- **Warm Standby:** DR strategy where a scaled-down but fully functional environment is always running in the recovery Region. RTO: minutes. RPO: seconds.

- **Active-Active:** DR strategy where both Regions serve production traffic simultaneously, with shared or replicated state. RTO: seconds. RPO: near zero (with strong consistency). Highest cost and complexity.

- **Aurora Global Database:** Amazon Aurora feature that replicates storage-level changes from a primary Region to one or more secondary Regions with typical lag under one second. Secondary clusters are read-only until promoted.

- **DynamoDB Global Tables:** DynamoDB feature providing multi-active replication across Regions. Supports MREC (eventual consistency, low write latency) and MRSC (strong consistency, higher write latency, available as of June 2025).

- **Route 53 Application Recovery Controller (ARC):** AWS service providing routing controls — on/off switches for traffic between Regions — backed by a highly available five-endpoint cluster. Enables precise, human-controlled or automated DNS-based failover with safety guardrails.

- **S3 Cross-Region Replication (CRR):** S3 feature that asynchronously copies objects from a source bucket to a destination bucket in a different Region. Requires versioning enabled on both buckets.

- **DNS TTL (Time to Live):** How long DNS resolvers and clients cache a record before re-querying. Low TTL (60 seconds) enables faster failover at the cost of more DNS queries under normal operation.

- **Managed planned failover (Aurora):** An Aurora Global Database operation that synchronizes the secondary before promoting it, achieving RPO=0 for scheduled failovers and DR drills.

- **DR drill:** A scheduled test of the disaster recovery runbook in which the actual failover path is executed — including DNS switching and (optionally) database promotion — to measure real RTO and RPO and validate runbook completeness.

---

## Going Deeper

**What to read:**

- AWS Well-Architected Reliability Pillar whitepaper, specifically REL10 (deploy to multiple locations), REL11 (withstand component failures), and REL13 (planning for recovery). Available at the AWS Well-Architected Framework documentation.
- AWS whitepaper: *Disaster Recovery of Workloads on AWS: Recovery in the Cloud* — the canonical reference for all four DR strategies with architecture diagrams.
- AWS whitepaper: *AWS Fault Isolation Boundaries* — explains in detail how AZs, Regions, cells, and shufflesharding bound the blast radius of failures.
- Route 53 ARC documentation: *Getting started with multi-Region recovery in Amazon Application Recovery Controller*.
- AWS Blog: *Pilot light with reserved capacity: How to optimize DR cost using On-Demand Capacity Reservations* — a useful refinement that reduces RTO of pilot light without full warm-standby cost.

**What to practice:**

- Deploy the warm-standby template from this lesson's artifact section for a real (even toy) application. Actually run the failover drill: flip the DNS, promote the database, measure how long it takes.
- Study the Aurora Global Database Workshop on AWS Well-Architected Labs.
- Experiment with Route 53 ARC routing controls and safety rules — the console walkthrough makes the data-plane nature of the failover mechanism concrete.

**Bridge to Rung 10:**

You now understand how far to spread a system and what it costs. The final rung asks a harder question: what happens when AWS itself fails in unexpected ways — not the AZ you planned for, but the service you assumed was always available — and how do you prove from logs what actually happened? That demands everything you have built in this guide: identity (who called what API), networking (where the traffic went), state (what was lost), and resilience posture (what held). The capstone is reading the CloudTrail log and the service health dashboard together to reconstruct the event, assign blame, and design the fix.
