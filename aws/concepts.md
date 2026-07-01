# AWS — Amazon Web Services at Staff Level: The CONCEPTS Ladder

AWS is the dominant cloud platform, and reaching staff-level fluency on it is not about memorising service names — it is about understanding the architectural decisions those services encode. This ladder takes you from "I have an account" to "I can reason about how the platform itself fails." Each rung names a concept cluster, describes what you learn and why it belongs where it does, and gives you a proof artifact (the lesson handle) that forces real engagement rather than passive reading. Work them in order: every rung builds on the mental model from the one below. Lesson references are formatted L1–L10.

---

## Rung 1 — [Beginner] The Account, the Console, and the Shared Responsibility Line

**Cluster:** The AWS global footprint (Regions, Availability Zones, edge locations); the root user vs IAM identities; the shared responsibility model (AWS secures *of* the cloud, you secure *in* it); the Management Console, the AWS CLI, and the API/SDK as three faces of the same control plane; how billing and the Free Tier work at a high level; reading the Service Health Dashboard.

Everything in AWS happens inside an account, and an account is a trust and billing boundary before it is anything else. This rung establishes what AWS is structurally — a global patchwork of physical Regions (each made of multiple, isolated Availability Zones) and edge locations used for content delivery and DNS — so that every subsequent service you learn has a place to live. You also learn the most important security axiom on the platform before you do anything else: the root user is the nuclear option, not the daily driver, and the shared responsibility model defines exactly where AWS's obligations end and yours begin. Understanding that the Console, CLI, and SDK are all wrappers around the same underlying APIs prevents the cognitive split of thinking of them as separate tools. **This rung unlocks L1.**

**Handle (L1):** Lock down a fresh account: enable MFA on the root user, create an IAM admin user/role for daily use, set a billing alarm, and run the same `describe` call three ways (Console, CLI, SDK) to prove they hit one API.

---

## Rung 2 — [Novice] The Three Primitives: Compute, Storage, and a Network to Put Them In

**Cluster:** EC2 instances, AMIs, instance families, and the EBS volumes attached to them; S3 as object storage (buckets, keys, durability vs availability, storage classes) vs EBS block vs EFS file; the VPC as your private network — subnets, route tables, the internet gateway, security groups vs NACLs; public vs private subnets; key pairs and SSH. The difference between an instance store (ephemeral) and EBS (persistent).

Before you can build anything, you need a compute node, somewhere to store data, and a network that controls who can reach what. EC2, S3, and VPC are the three load-bearing pillars everything else in AWS rests on; learning them together — rather than in isolation — surfaces the coupling immediately (your EC2 instance sits in a VPC subnet, its root volume is EBS, and its static assets live in S3). The ephemeral-vs-persistent storage distinction is not a trivia question: it is the first time you encounter the principle that state and compute should be separated, which you will apply at every subsequent rung. **This rung unlocks L2.**

**Handle (L2):** Stand up a web server reachable from the internet: a VPC with a public subnet, an EC2 instance with a security group allowing 80/443, serving a file you uploaded to S3 — then prove the instance store is wiped on stop while the EBS volume survives.

---

## Rung 3 — [Novice] IAM Done Correctly: Identities, Policies, and Least Privilege

**Cluster:** Users, groups, roles, and why roles (assumed, temporary credentials via STS) beat long-lived access keys; the anatomy of a JSON policy (Effect, Action, Resource, Condition); identity-based vs resource-based policies; the principal; instance profiles so EC2 talks to S3 without baked-in keys; least-privilege as a practice; access keys as the #1 leaked-credential risk.

Long-lived access keys hardcoded into applications remain the single most common cause of AWS breaches — this rung is the antidote. You learn that a role is not a fancier user: it is a temporary-credential vending machine that any authorised principal (a service, a person, another account) can assume, eliminating the need for static secrets entirely. The JSON policy anatomy is small enough to hold in your head but precise enough that a single missing condition can open a blast radius; getting comfortable reading and writing policies is the prerequisite for every advanced security rung. As of 2025–2026, AWS IAM Access Analyzer can generate least-privilege policies from 90 days of CloudTrail logs, making "start broad, tighten later" a defensible workflow rather than an excuse. **This rung unlocks L3.**

**Handle (L3):** Replace a hardcoded access key with an IAM role: attach an instance profile to your EC2 box that grants read-only access to exactly one S3 bucket via a scoped resource ARN, and confirm it cannot touch any other bucket.

---

## Rung 4 — [Intermediate] Stateful Services: Managed Databases and Where State Lives

**Cluster:** RDS (managed relational: Postgres/MySQL/etc.) vs Aurora vs self-managed-on-EC2 and the tradeoffs; DynamoDB as a managed key-value/document store, partition keys, and the cost of designing access patterns up front; Multi-AZ deployments for database failover vs read replicas for scaling reads; ElastiCache for caching; backups, snapshots, and automated point-in-time recovery; the CAP tradeoffs you implicitly accept with each.

Once your stateless compute can scale, the bottleneck becomes the database. This rung teaches the principal AWS managed-database choices and — critically — what you give up by choosing each one. RDS Multi-AZ gives you synchronous replication and automatic failover by swinging a DNS endpoint to the standby, with no connection-string change required; this is the canonical example of AWS hiding operational complexity behind a stable abstraction. DynamoDB forces you to think about access patterns at design time because you cannot add arbitrary indexes cheaply after the fact — a lesson that applies to schema design broadly. Understanding ElastiCache as a caching layer (not a primary store) and the role of point-in-time recovery prevents the category of disasters where a database is the only copy of truth and has no rollback path. **This rung unlocks L4.**

**Handle (L4):** Run an RDS instance in Multi-AZ mode, connect an app from a private subnet, take a manual snapshot, then trigger a failover and observe the DNS endpoint swing to the standby without changing the connection string.

---

## Rung 5 — [Intermediate] Decoupling: Serverless, Queues, and Event-Driven Glue

**Cluster:** Lambda (event-driven functions, cold starts, concurrency, execution role); API Gateway in front of Lambda; SQS (queues, visibility timeout, dead-letter queues) vs SNS (pub/sub fan-out) vs EventBridge (event bus, routing rules); synchronous vs asynchronous invocation; idempotency and at-least-once delivery; the load-leveling and blast-radius-reduction value of putting a queue between producer and consumer.

Tight coupling between services is the enemy of resilience: when A calls B synchronously, B's failure becomes A's failure. This rung introduces the patterns that break that coupling — Lambda for event-driven compute without a managed server, SQS as a buffer that absorbs traffic bursts and isolates downstream failures, SNS for fan-out, and EventBridge for routing events by rule across services and accounts. Cold starts are real (Lambda cold starts typically run 100 ms–1 s depending on runtime and package size; as of August 2025, AWS also began billing the INIT phase), but SnapStart on JVM runtimes and careful packaging mitigate them. The dead-letter queue is not an afterthought — it is the evidence trail that proves work was not silently dropped. **This rung unlocks L5.**

**Handle (L5):** Build an async pipeline with no servers: API Gateway to Lambda that drops a message on SQS, a second Lambda that consumes it, and a dead-letter queue that catches poison messages — then prove a downstream failure backs up the queue instead of dropping work.

---

## Rung 6 — [Advanced] Scaling Out: Load Balancers, Auto Scaling, and the Edge

**Cluster:** Elastic Load Balancing (ALB for L7/HTTP, NLB for L4/TCP) and target groups; Auto Scaling Groups, launch templates, scaling policies, and health checks; horizontal vs vertical scaling; statelessness as the precondition for scaling; CloudFront as a CDN and Route 53 for DNS-based routing (latency, weighted, failover records); spreading an ASG across multiple AZs for in-Region resilience.

Scaling is not just adding more instances — it is the combination of a load balancer that distributes and health-checks, an ASG that replaces unhealthy members and tracks desired capacity, and a stateless application design that makes instances interchangeable. This rung forces you to internalise that statelessness (begun in L2) is the non-negotiable precondition: a session stored locally on an EC2 instance will be lost when that instance is replaced. The multi-AZ spread of the ASG is also the first concrete example of the AZ as a fault-isolation boundary — a design pattern you will formalise in L9. CloudFront and Route 53 extend the resilience story to the edge by allowing latency-based, weighted, and failover DNS records. **This rung unlocks L6.**

**Handle (L6):** Put a multi-AZ Auto Scaling Group behind an ALB with health checks, drive load until it scales out, then terminate an instance and watch the ASG replace it and the ALB drain connections — all without dropping live traffic.

---

## Rung 7 — [Advanced] Infrastructure as Code and Seeing What's Happening

**Cluster:** CloudFormation vs Terraform vs CDK and the declarative-desired-state model; idempotency, drift, and stacks as units of change; CloudWatch metrics, logs, alarms, and dashboards; structured logging and metric filters; AWS X-Ray / distributed tracing for request paths; the observability triad (metrics, logs, traces); tagging strategy as the backbone of both cost allocation and operational queries.

Building infrastructure by clicking in the Console is not reproducible, reviewable, or recoverable. This rung teaches that infrastructure is code — versioned, tested, and deployed like any other software — and that declarative tools (CloudFormation, Terraform, CDK) enforce desired state idempotently, making drift detectable and correctible. The second half of this rung is equally important: you cannot operate what you cannot see. CloudWatch covers the metrics and logs layer; X-Ray provides distributed tracing across service boundaries; together they form the observability triad. Tagging strategy sounds like bureaucracy until the bill arrives and you cannot attribute $40,000 of monthly spend to any team or product. **This rung unlocks L7.**

**Handle (L7):** Define the rung-6 stack (VPC, ASG, ALB) entirely as code, deploy it from scratch in a clean account, intentionally drift it in the console, then detect the drift — and wire a CloudWatch alarm plus a dashboard that proves the system is healthy.

---

## Rung 8 — [Expert] Security at Scale: Organizations, SCPs, Boundaries, and the Evaluation Engine

**Cluster:** AWS Organizations and multi-account strategy (account-per-environment as a blast-radius boundary); Service Control Policies and Resource Control Policies as org-wide guardrails; permission boundaries; the full IAM policy evaluation logic — explicit deny always wins, and an allow requires the intersection of SCP, identity policy, resource policy, and permission boundary to all permit; KMS and encryption-at-rest key policies; cross-account role assumption; Secrets Manager / Parameter Store; GuardDuty, Config, and Security Hub for detection and compliance.

A single AWS account is a convenient development environment and a security nightmare at scale. This rung introduces AWS Organizations as the mechanism for treating multiple accounts as a coherent unit, with Service Control Policies (SCPs) setting the maximum actions any identity in a member account can perform, and Resource Control Policies (RCPs — launched November 2024, now supporting S3, STS, KMS, Secrets Manager, SQS, ECR, and OpenSearch Serverless as of mid-2025) controlling who can access your resources from outside your org. Permission boundaries operate at the individual IAM entity level, not the account level — the two mechanisms are complementary, not redundant. Mastering the evaluation chain (explicit deny anywhere → deny; SCP ∩ identity policy ∩ resource policy ∩ permission boundary must all allow) is the prerequisite for debugging any non-obvious access failure. As of September 2025, SCPs support the full IAM policy language, enabling finer-grained controls than were previously possible. **This rung unlocks L8.**

**Handle (L8):** Build a two-account Organization with an SCP that denies a region or an action org-wide, set a permission boundary on a developer role, and demonstrate the evaluation chain — show a request that an identity policy allows but the SCP or boundary denies, tracing exactly which layer said no.

---

## Rung 9 — [Expert] Resilience Architecture: Multi-AZ vs Multi-Region, Control Plane vs Data Plane

**Cluster:** The Well-Architected Reliability pillar; the AZ as a fault-isolation boundary and the Region as a much harder, costlier boundary to span; control plane (CRUDL APIs, optimised for consistency) vs data plane (serving traffic, optimised for availability) and why recovery must lean on the data plane, not the control plane (REL11-BP04); the DR spectrum — backup-and-restore, pilot light, warm standby, active-active — with their RTO/RPO and cost tradeoffs; data replication and the consistency cost of going cross-region; quorum, failover, and why static stability beats reactive control-plane calls during an event; the real cost and latency penalties of multi-region.

Multi-AZ handles the vast majority of production failure scenarios at low cost. Multi-region is an architectural commitment that increases complexity, cost, and data-consistency difficulty by at least an order of magnitude, and should be justified by explicit RTO/RPO requirements, not instinct. This rung teaches you to distinguish the AZ as a fault-isolation unit (a real, separate power and network domain) from the Region as a near-independent platform, and to make that choice deliberately. The control-plane vs data-plane split (REL11-BP04) is the most underappreciated reliability principle on the platform: during an event the control plane (the APIs you use to create and configure resources) may be degraded, but the data plane (the instances, load balancers, and DNS that serve traffic) often survives intact — so a recovery path that calls the control plane to provision new capacity fails exactly when you need it most. Warm standby is the pragmatic sweet spot for most stateful workloads: a scaled-down but fully functional replica in a second region, pre-provisioned so failover requires only a DNS weight shift, not a new deployment. **This rung unlocks L9.**

**Handle (L9):** Design and document a warm-standby DR posture for a stateful app across two Regions: state the RTO/RPO, the replication mechanism, the failover trigger, and prove the failover path depends only on data-plane operations (pre-provisioned capacity, health-checked DNS) — no control-plane API call required to recover.

---

## Rung 10 — [Master] Knowing the Platform's Own Failure Modes — and Reading the Log

**Cluster:** How AWS itself fails: AZ-level events, full regional outages, and the global-control-plane blast radius — why us-east-1 is special (IAM, Route 53, CloudFront, and many global control planes are anchored there) and how a single-region control-plane failure cascades worldwide, as the October 2025 DynamoDB-DNS event demonstrated when 100+ services degraded for over fifteen hours; hidden cross-service dependencies and the difference between data-plane survival and control-plane paralysis during an event; designing for static stability against these modes; CloudTrail as the system of record — management vs data events, the event lineage of who-did-what-when, and using it for forensics and root-cause; cost forensics for the classic traps (NAT Gateway data processing + cross-AZ + egress stacking at ~$0.045/GB processing plus internet egress on top, idle provisioned capacity, gateway endpoints to bypass NAT for S3/DynamoDB — free to configure, highest-ROI networking optimisation for most workloads); knowing what AWS will and won't tell you in a post-incident report.

Every previous rung has treated AWS as a reliable substrate. This rung removes that assumption. The October 2025 us-east-1 DynamoDB DNS event is the canonical recent case study: a race condition in DNS management automation deleted the regional DynamoDB API endpoint records, and because DynamoDB is a Tier-0 dependency for critical control-plane functions, over 100 services degraded — including workloads in entirely different regions whose authentication or logging pipelines happened to depend on global tables anchored in us-east-1. Staff engineers need to know that IAM, Route 53, CloudFront, and many "global" AWS service control planes run through us-east-1, that CloudTrail management events (logged by default) give you the who-did-what-when lineage for any API call, and that data events (high-volume, opt-in since mid-2025 now with Insights anomaly detection) cover object-level access. Cost forensics closes the loop: a workload generating NAT Gateway charges, cross-AZ traffic charges, and internet egress simultaneously can easily spend an order of magnitude more on networking than on compute, and a single S3 or DynamoDB gateway endpoint (free) eliminates the NAT processing component for those services entirely. **This rung unlocks L10.**

**Handle (L10):** Run a forensic investigation: from a CloudTrail trail, reconstruct the exact API-call lineage behind a security or change event (who assumed which role, from where, doing what), AND given a regional-outage scenario, identify which of your dependencies sit on the failing control plane vs the surviving data plane — then write the one-paragraph root cause and the architectural change that removes the dependency.

---

*Pricing and default limits are described qualitatively throughout. Always verify exact figures against current AWS pricing pages and the AWS Service Quotas console — these change frequently and vary by region.*
