Aws. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/high-level-lesson.md)
5. [Account Foundations And The Console](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L01-account-foundations-and-the-console.md)
6. [Compute Storage Networking Primitives](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L02-compute-storage-networking-primitives.md)
7. [Iam Policies And Identity](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L03-iam-policies-and-identity.md)
8. [Managed Databases And State](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L04-managed-databases-and-state.md)
9. [Decoupling Serverless And Events](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L05-decoupling-serverless-and-events.md)
10. [Scaling Load Balancing Edge](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L06-scaling-load-balancing-edge.md)
11. [Infrastructure As Code And Observability](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L07-infrastructure-as-code-and-observability.md)
12. [Advanced Iam Org Governance](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L08-advanced-iam-org-governance.md)
13. [Multi Az Vs Multi Region Resilience](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L09-multi-az-vs-multi-region-resilience.md)
14. [Platform Failure Modes And Forensics](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/lessons/L10-platform-failure-modes-and-forensics.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/aws/dictionary.md)


Part 1. Index.

AWS Amazon Web Services at Staff Level.
From "I have an account" to "I architect multi region systems and read a CloudTrail log to find the smoking gun."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: account foundations and the console
L02: compute storage networking primitives
L03: iam policies and identity
L04: managed databases and state
L05: decoupling serverless and events
L06: scaling load balancing edge
L07: infrastructure as code and observability
L08: advanced iam org governance
L09: multi az vs multi region resilience
L10: platform failure modes and forensics


Part 2. Rubric.

AWS, Amazon Web Services at Staff Level.

Self Assessment Rubric (1, 10).

Rate yourself honestly by what you can do on demand today, not what you have read, heard of, or could look up. The goal is to locate your floor, not your ceiling. Most engineers who have shipped production systems on AWS sit somewhere between 4 and 6; most "AWS experts" who haven't operated at scale sit at 6 or 7. Levels 8, 10 describe people who have been paged at 2 am for problems that aren't their fault and learned something from the experience.

Check current AWS pricing pages before making cost decisions, exact per GB and per hour rates change and vary by region.


Part 3. Concepts.

AWS, Amazon Web Services at Staff Level: The CONCEPTS Ladder.

AWS is the dominant cloud platform, and reaching staff level fluency on it is not about memorising service names, it is about understanding the architectural decisions those services encode. This ladder takes you from "I have an account" to "I can reason about how the platform itself fails." Each rung names a concept cluster, describes what you learn and why it belongs where it does, and gives you a proof artifact (the lesson handle) that forces real engagement rather than passive reading. Work them in order: every rung builds on the mental model from the one below. Lesson references are formatted L1, L10.

Rung 1, Beginner The Account, the Console, and the Shared Responsibility Line.

Cluster: The AWS global footprint (Regions, Availability Zones, edge locations); the root user vs IAM identities; the shared responsibility model (AWS secures of the cloud, you secure in it); the Management Console, the AWS CLI, and the API/SDK as three faces of the same control plane; how billing and the Free Tier work at a high level; reading the Service Health Dashboard.

Everything in AWS happens inside an account, and an account is a trust and billing boundary before it is anything else. This rung establishes what AWS is structurally, a global patchwork of physical Regions (each made of multiple, isolated Availability Zones) and edge locations used for content delivery and DNS, so that every subsequent service you learn has a place to live. You also learn the most important security axiom on the platform before you do anything else: the root user is the nuclear option, not the daily driver, and the shared responsibility model defines exactly where AWS's obligations end and yours begin. Understanding that the Console, CLI, and SDK are all wrappers around the same underlying APIs prevents the cognitive split of thinking of them as separate tools. This rung unlocks L1.

Handle (L1): Lock down a fresh account: enable MFA on the root user, create an IAM admin user/role for daily use, set a billing alarm, and run the same describe call three ways (Console, CLI, SDK) to prove they hit one API.

Rung 2, Novice The Three Primitives: Compute, Storage, and a Network to Put Them In.

Cluster: EC2 instances, AMIs, instance families, and the EBS volumes attached to them; S3 as object storage (buckets, keys, durability vs availability, storage classes) vs EBS block vs EFS file; the VPC as your private network, subnets, route tables, the internet gateway, security groups vs NACLs; public vs private subnets; key pairs and SSH. The difference between an instance store (ephemeral) and EBS (persistent).

Before you can build anything, you need a compute node, somewhere to store data, and a network that controls who can reach what. EC2, S3, and VPC are the three load bearing pillars everything else in AWS rests on; learning them together, rather than in isolation, surfaces the coupling immediately (your EC2 instance sits in a VPC subnet, its root volume is EBS, and its static assets live in S3). The ephemeral vs persistent storage distinction is not a trivia question: it is the first time you encounter the principle that state and compute should be separated, which you will apply at every subsequent rung. This rung unlocks L2.

Handle (L2): Stand up a web server reachable from the internet: a VPC with a public subnet, an EC2 instance with a security group allowing 80/443, serving a file you uploaded to S3, then prove the instance store is wiped on stop while the EBS volume survives.

Rung 3, Novice IAM Done Correctly: Identities, Policies, and Least Privilege.

Cluster: Users, groups, roles, and why roles (assumed, temporary credentials via STS) beat long lived access keys; the anatomy of a JSON policy (Effect, Action, Resource, Condition); identity based vs resource based policies; the principal; instance profiles so EC2 talks to S3 without baked in keys; least privilege as a practice; access keys as the number 1 leaked credential risk.

Long lived access keys hardcoded into applications remain the single most common cause of AWS breaches, this rung is the antidote. You learn that a role is not a fancier user: it is a temporary credential vending machine that any authorised principal (a service, a person, another account) can assume, eliminating the need for static secrets entirely. The JSON policy anatomy is small enough to hold in your head but precise enough that a single missing condition can open a blast radius; getting comfortable reading and writing policies is the prerequisite for every advanced security rung. As of 2025, 2026, AWS IAM Access Analyzer can generate least privilege policies from 90 days of CloudTrail logs, making "start broad, tighten later" a defensible workflow rather than an excuse. This rung unlocks L3.

Handle (L3): Replace a hardcoded access key with an IAM role: attach an instance profile to your EC2 box that grants read only access to exactly one S3 bucket via a scoped resource ARN, and confirm it cannot touch any other bucket.

Rung 4, Intermediate Stateful Services: Managed Databases and Where State Lives.

Cluster: RDS (managed relational: Postgres/MySQL/etc.) vs Aurora vs self managed on EC2 and the tradeoffs; DynamoDB as a managed key value/document store, partition keys, and the cost of designing access patterns up front; Multi AZ deployments for database failover vs read replicas for scaling reads; ElastiCache for caching; backups, snapshots, and automated point in time recovery; the CAP tradeoffs you implicitly accept with each.

Once your stateless compute can scale, the bottleneck becomes the database. This rung teaches the principal AWS managed database choices and, critically, what you give up by choosing each one. RDS Multi AZ gives you synchronous replication and automatic failover by swinging a DNS endpoint to the standby, with no connection string change required; this is the canonical example of AWS hiding operational complexity behind a stable abstraction. DynamoDB forces you to think about access patterns at design time because you cannot add arbitrary indexes cheaply after the fact, a lesson that applies to schema design broadly. Understanding ElastiCache as a caching layer (not a primary store) and the role of point in time recovery prevents the category of disasters where a database is the only copy of truth and has no rollback path. This rung unlocks L4.

Handle (L4): Run an RDS instance in Multi AZ mode, connect an app from a private subnet, take a manual snapshot, then trigger a failover and observe the DNS endpoint swing to the standby without changing the connection string.

Rung 5, Intermediate Decoupling: Serverless, Queues, and Event Driven Glue.

Cluster: Lambda (event driven functions, cold starts, concurrency, execution role); API Gateway in front of Lambda; SQS (queues, visibility timeout, dead letter queues) vs SNS (pub/sub fan out) vs EventBridge (event bus, routing rules); synchronous vs asynchronous invocation; idempotency and at least once delivery; the load leveling and blast radius reduction value of putting a queue between producer and consumer.

Tight coupling between services is the enemy of resilience: when A calls B synchronously, B's failure becomes A's failure. This rung introduces the patterns that break that coupling, Lambda for event driven compute without a managed server, SQS as a buffer that absorbs traffic bursts and isolates downstream failures, SNS for fan out, and EventBridge for routing events by rule across services and accounts. Cold starts are real (Lambda cold starts typically run 100 ms, 1 s depending on runtime and package size; as of August 2025, AWS also began billing the INIT phase), but SnapStart on JVM runtimes and careful packaging mitigate them. The dead letter queue is not an afterthought, it is the evidence trail that proves work was not silently dropped. This rung unlocks L5.

Handle (L5): Build an async pipeline with no servers: API Gateway to Lambda that drops a message on SQS, a second Lambda that consumes it, and a dead letter queue that catches poison messages, then prove a downstream failure backs up the queue instead of dropping work.

Rung 6, Advanced Scaling Out: Load Balancers, Auto Scaling, and the Edge.

Cluster: Elastic Load Balancing (ALB for L7/HTTP, NLB for L4/TCP) and target groups; Auto Scaling Groups, launch templates, scaling policies, and health checks; horizontal vs vertical scaling; statelessness as the precondition for scaling; CloudFront as a CDN and Route 53 for DNS based routing (latency, weighted, failover records); spreading an ASG across multiple AZs for in Region resilience.

Scaling is not just adding more instances, it is the combination of a load balancer that distributes and health checks, an ASG that replaces unhealthy members and tracks desired capacity, and a stateless application design that makes instances interchangeable. This rung forces you to internalise that statelessness (begun in L2) is the non negotiable precondition: a session stored locally on an EC2 instance will be lost when that instance is replaced. The multi AZ spread of the ASG is also the first concrete example of the AZ as a fault isolation boundary, a design pattern you will formalise in L9. CloudFront and Route 53 extend the resilience story to the edge by allowing latency based, weighted, and failover DNS records. This rung unlocks L6.

Handle (L6): Put a multi AZ Auto Scaling Group behind an ALB with health checks, drive load until it scales out, then terminate an instance and watch the ASG replace it and the ALB drain connections, all without dropping live traffic.

Rung 7, Advanced Infrastructure as Code and Seeing What's Happening.

Cluster: CloudFormation vs Terraform vs CDK and the declarative desired state model; idempotency, drift, and stacks as units of change; CloudWatch metrics, logs, alarms, and dashboards; structured logging and metric filters; AWS X Ray / distributed tracing for request paths; the observability triad (metrics, logs, traces); tagging strategy as the backbone of both cost allocation and operational queries.

Building infrastructure by clicking in the Console is not reproducible, reviewable, or recoverable. This rung teaches that infrastructure is code, versioned, tested, and deployed like any other software, and that declarative tools (CloudFormation, Terraform, CDK) enforce desired state idempotently, making drift detectable and correctible. The second half of this rung is equally important: you cannot operate what you cannot see. CloudWatch covers the metrics and logs layer; X Ray provides distributed tracing across service boundaries; together they form the observability triad. Tagging strategy sounds like bureaucracy until the bill arrives and you cannot attribute $40,000 of monthly spend to any team or product. This rung unlocks L7.

Handle (L7): Define the rung 6 stack (VPC, ASG, ALB) entirely as code, deploy it from scratch in a clean account, intentionally drift it in the console, then detect the drift, and wire a CloudWatch alarm plus a dashboard that proves the system is healthy.

Rung 8, Expert Security at Scale: Organizations, SCPs, Boundaries, and the Evaluation Engine.

Cluster: AWS Organizations and multi account strategy (account per environment as a blast radius boundary); Service Control Policies and Resource Control Policies as org wide guardrails; permission boundaries; the full IAM policy evaluation logic, explicit deny always wins, and an allow requires the intersection of SCP, identity policy, resource policy, and permission boundary to all permit; KMS and encryption at rest key policies; cross account role assumption; Secrets Manager / Parameter Store; GuardDuty, Config, and Security Hub for detection and compliance.

A single AWS account is a convenient development environment and a security nightmare at scale. This rung introduces AWS Organizations as the mechanism for treating multiple accounts as a coherent unit, with Service Control Policies (SCPs) setting the maximum actions any identity in a member account can perform, and Resource Control Policies (RCPs, launched November 2024, now supporting S3, STS, KMS, Secrets Manager, SQS, ECR, and OpenSearch Serverless as of mid 2025) controlling who can access your resources from outside your org. Permission boundaries operate at the individual IAM entity level, not the account level, the two mechanisms are complementary, not redundant. Mastering the evaluation chain (explicit deny anywhere becomes deny; SCP ∩ identity policy ∩ resource policy ∩ permission boundary must all allow) is the prerequisite for debugging any non obvious access failure. As of September 2025, SCPs support the full IAM policy language, enabling finer grained controls than were previously possible. This rung unlocks L8.

Handle (L8): Build a two account Organization with an SCP that denies a region or an action org wide, set a permission boundary on a developer role, and demonstrate the evaluation chain, show a request that an identity policy allows but the SCP or boundary denies, tracing exactly which layer said no.

Rung 9, Expert Resilience Architecture: Multi AZ vs Multi Region, Control Plane vs Data Plane.

Cluster: The Well Architected Reliability pillar; the AZ as a fault isolation boundary and the Region as a much harder, costlier boundary to span; control plane (CRUDL APIs, optimised for consistency) vs data plane (serving traffic, optimised for availability) and why recovery must lean on the data plane, not the control plane (REL11 BP04); the DR spectrum, backup and restore, pilot light, warm standby, active active, with their RTO/RPO and cost tradeoffs; data replication and the consistency cost of going cross region; quorum, failover, and why static stability beats reactive control plane calls during an event; the real cost and latency penalties of multi region.

Multi AZ handles the vast majority of production failure scenarios at low cost. Multi region is an architectural commitment that increases complexity, cost, and data consistency difficulty by at least an order of magnitude, and should be justified by explicit RTO/RPO requirements, not instinct. This rung teaches you to distinguish the AZ as a fault isolation unit (a real, separate power and network domain) from the Region as a near independent platform, and to make that choice deliberately. The control plane vs data plane split (REL11 BP04) is the most underappreciated reliability principle on the platform: during an event the control plane (the APIs you use to create and configure resources) may be degraded, but the data plane (the instances, load balancers, and DNS that serve traffic) often survives intact, so a recovery path that calls the control plane to provision new capacity fails exactly when you need it most. Warm standby is the pragmatic sweet spot for most stateful workloads: a scaled down but fully functional replica in a second region, pre provisioned so failover requires only a DNS weight shift, not a new deployment. This rung unlocks L9.

Handle (L9): Design and document a warm standby DR posture for a stateful app across two Regions: state the RTO/RPO, the replication mechanism, the failover trigger, and prove the failover path depends only on data plane operations (pre provisioned capacity, health checked DNS), no control plane API call required to recover.

Rung 10, Master Knowing the Platform's Own Failure Modes, and Reading the Log.

Cluster: How AWS itself fails: AZ level events, full regional outages, and the global control plane blast radius, why us east 1 is special (IAM, Route 53, CloudFront, and many global control planes are anchored there) and how a single region control plane failure cascades worldwide, as the October 2025 DynamoDB DNS event demonstrated when 100+ services degraded for over fifteen hours; hidden cross service dependencies and the difference between data plane survival and control plane paralysis during an event; designing for static stability against these modes; CloudTrail as the system of record, management vs data events, the event lineage of who did what when, and using it for forensics and root cause; cost forensics for the classic traps (NAT Gateway data processing + cross AZ + egress stacking at $0.045/GB processing plus internet egress on top, idle provisioned capacity, gateway endpoints to bypass NAT for S3/DynamoDB, free to configure, highest ROI networking optimisation for most workloads); knowing what AWS will and won't tell you in a post incident report.

Every previous rung has treated AWS as a reliable substrate. This rung removes that assumption. The October 2025 us east 1 DynamoDB DNS event is the canonical recent case study: a race condition in DNS management automation deleted the regional DynamoDB API endpoint records, and because DynamoDB is a Tier 0 dependency for critical control plane functions, over 100 services degraded, including workloads in entirely different regions whose authentication or logging pipelines happened to depend on global tables anchored in us east 1. Staff engineers need to know that IAM, Route 53, CloudFront, and many "global" AWS service control planes run through us east 1, that CloudTrail management events (logged by default) give you the who did what when lineage for any API call, and that data events (high volume, opt in since mid 2025 now with Insights anomaly detection) cover object level access. Cost forensics closes the loop: a workload generating NAT Gateway charges, cross AZ traffic charges, and internet egress simultaneously can easily spend an order of magnitude more on networking than on compute, and a single S3 or DynamoDB gateway endpoint (free) eliminates the NAT processing component for those services entirely. This rung unlocks L10.

Handle (L10): Run a forensic investigation: from a CloudTrail trail, reconstruct the exact API call lineage behind a security or change event (who assumed which role, from where, doing what), AND given a regional outage scenario, identify which of your dependencies sit on the failing control plane vs the surviving data plane, then write the one paragraph root cause and the architectural change that removes the dependency.

Pricing and default limits are described qualitatively throughout. Always verify exact figures against current AWS pricing pages and the AWS Service Quotas console, these change frequently and vary by region.


Part 4. High Level Lesson.

AWS at Staff Level: A Ten Level Mini Course.

AWS is not 200 plus disconnected services, it is a small set of architectural decisions (where compute lives, where state lives, who is allowed to do what, how far you spread across failure domains) that get re expressed at increasing scale. This lesson takes you from "I have an account" to "I can reason about how the platform itself fails and prove it from the log." By the end you will be able to: stand up a secure account and network from scratch; grant least privilege identity instead of leaking keys; choose the right managed database and state tradeoff; decouple services so failures don't cascade; scale horizontally and self heal; codify and observe your infrastructure; govern many accounts with one security model; choose deliberately between multi AZ and multi region; and read AWS's own failure modes from CloudTrail and the bill. Each level builds directly on the mental model of the one before, do not skip around on a first pass.

How to use this lesson.

Read a level, then say the "Teaching" section back in your own words before moving on, that's the comprehension check. Use the "Prove it" line as a concrete exercise to actually do (or narrate as if doing) before advancing; it's designed to be undoable if you didn't actually absorb the level. Ask me to quiz you, drill into any pitfall, or go deeper on any concept, I have the full depth behind every line here.

The 10 Level Map.

Level 1, The Account, the Console, and the Shared Responsibility Line.

Cluster: the AWS global footprint (Regions, AZs, edge locations); root user vs IAM identities; the shared responsibility model; Console/CLI/SDK as one API surface; billing and Free Tier; the Service Health Dashboard.

Teaching.

Everything in AWS lives inside an account, which is a trust and billing boundary before it's anything else. AWS's physical footprint is organized as Regions (named geographic clusters like ) each built from at least three Availability Zones, physically separate datacenters with independent power and networking, close enough for single digit millisecond replication but far enough apart that one physical disaster doesn't take out its neighbors. Beyond Regions sit hundreds of edge locations (Points of Presence) used by CloudFront, Route 53, and Global Accelerator, smaller facilities that cache and route but cannot run general purpose compute.

The most important security axiom on the platform is the shared responsibility model: AWS secures of the cloud (physical facilities, hypervisor, global network); you secure in the cloud (OS patches, firewall rules, IAM policies, encryption, data). The split shifts by service abstraction, EC2 leaves you more to manage than RDS, which leaves you more than S3 or Lambda, but your IAM and data configuration responsibility never disappears, no matter how managed the service gets. A perfectly uptime S3 bucket with a public policy is still your failure.

Every account starts with a root user, omnipotent, tied to the signup email, restricted only by nothing. Root should be used for a handful of tasks (change account email, close the account, enable Organizations) and otherwise locked behind MFA and never touched again. Daily work happens through IAM identities: IAM users (long lived, human, increasingly discouraged), IAM roles (no permanent credentials, assumed for temporary access, the correct model), and IAM Identity Center (AWS's SSO for federating a corporate IdP to permission sets across accounts, the recommended path for teams).

The second core mental model: the Management Console, the AWS CLI, and the AWS SDKs are three keyboards on the same piano. Every click, every aws command, every boto3 call is serialized into a SigV4 signed HTTPS request against the same regional API endpoint. There are no Console only features, understanding this collapses a lot of perceived complexity.

Billing runs on a Free Tier with three flavors (always free limits, 12 months free limits, short trials) that are easy to blow past by forgetting a running resource or a stray resource in an unfamiliar Region. Billing metrics live exclusively in regardless of where your resources run, so a billing alarm must be created there. The AWS Health Dashboard has two faces: the public Service Health page (platform wide status, no login) and your personal Account Health (events affecting your specific resources), check both, since the public page can show all green while your account has a real, specific problem.

Prove it: Lock down a fresh account, MFA on root, an IAM admin identity for daily use, a billing alarm in us east 1, and the same DescribeRegions call run three ways (Console, CLI, SDK) to prove they hit one API.

Level 2, The Three Primitives: Compute, Storage, and a Network to Put Them In.

Cluster: EC2 instances/AMIs/instance families; EBS vs instance store; S3 (buckets, keys, durability vs availability, storage classes) vs EBS block vs EFS file; VPC, subnets, route tables, IGW, security groups vs NACLs; public vs private subnets; key pairs and SSH.

Teaching.

Strip away 200 plus services and three irreducible categories remain: compute (EC2), storage (EBS/S3/EFS), and networking (VPC). An EC2 instance is a VM launched from an AMI (a template capturing OS, initial volume contents, and optionally software, Region scoped, must be copied to use elsewhere). Instance families (T burstable, M general, C compute, R memory, I storage, P/G accelerated) trade CPU/memory/network shape; naming follows (g=Graviton ARM, i=Intel, a=AMD). Key pairs (RSA/ED25519) grant SSH access, AWS keeps the public half, you keep the private; production teams increasingly prefer SSM Session Manager (no open port 22, every session logged) over raw SSH.

Storage has three distinct models and confusing them causes real incidents. EBS is network attached block storage, a USB drive that lives in the network, attached to one instance at a time, persisting independently of instance lifecycle. gp3 is the current default (baseline 3,000 IOPS/125 MiB/s, independently tunable IOPS/throughput up to 80,000/2,000 MiB/s); io2 Block Express is for IOPS hungry transactional DBs; st1/sc1 are HDD tiers for sequential/cold data. EBS volumes are AZ local, moving one across AZs requires a snapshot (stored in S3, Region wide) and a restore. Instance store is NVMe SSD physically bolted to the host: blazing fast, but ephemeral, it survives a reboot (same host) but is wiped on stop/terminate (host reassignment). Never put anything you care about on it. S3 is not a filesystem, it's a flat key value store (bucket + key, no real directories, no in place rename) offering 11 nines of durability (redundant across ≥3 AZs) and near infinite capacity, completely decoupled from any compute instance. Storage classes (Standard, Standard IA, One Zone IA, Glacier tiers, Intelligent Tiering) trade retrieval speed/availability SLA for cost, all sharing the same durability guarantee. S3 has offered strong read after write consistency for all operations since December 2020, the old eventual consistency caveats are obsolete. EFS is a managed NFS filesystem mountable by many instances simultaneously, the right answer whenever multiple compute nodes need shared, POSIX compliant storage.

A VPC is your private, logically isolated software defined network, sliced into subnets (each pinned to one AZ). The public vs private distinction is a routing decision, not a flag: a subnet is public only if its route table sends to an Internet Gateway (one per VPC, no capacity limit); private subnets route outbound traffic through a NAT Gateway instead (which costs per hour and per GB, and is itself AZ scoped). Security groups are stateful, instance level firewalls, allow only rules, automatic return traffic allowance. NACLs are stateless, subnet level firewalls evaluated in numbered order, requiring explicit rules for both directions, used mainly as a coarse subnet wide deny backstop, not day to day traffic control. The mental model: security groups are the lock on your door; NACLs are the building's checkpoint.

Prove it: Stand up a web server reachable from the internet, a VPC with a public subnet, an EC2 instance with a security group open on 80/443, serving a file uploaded to S3, then prove the instance store is wiped on stop while the EBS volume survives.

Level 3, IAM Done Correctly: Identities, Policies, and Least Privilege.

Cluster: users/groups/roles and why roles (STS, temporary credentials) beat long lived access keys; JSON policy anatomy (Effect, Action, Resource, Condition); identity based vs resource based policies; the principal; instance profiles; least privilege; access keys as the number 1 leaked credential risk.

Teaching.

Long lived access keys are master keys handed to every contractor; IAM roles with STS issued temporary credentials are visitor badges that expire on their own. The core shift: you never give a workload a permanent identity, you tell AWS "this workload may assume this role," and STS vends a short lived access key ID/secret/session token triple (15 minutes to 12 hours). A leaked temporary credential is bounded by TTL and role scope; a leaked long lived key is bounded by nothing until someone notices and rotates it, which is why access keys remain the number 1 source of real world AWS breaches.

IAM users are persistent human identities (increasingly discouraged in favor of federated SSO); groups bundle users for convenience and cannot be assumed by services; roles have no permanent credentials and are the correct primitive for everything non human (and increasingly for humans too, via Identity Center). A role carries a trust policy (who may call on it, the Principal) and one or more permission policies (what the assumed identity may then do).

Every policy is JSON with a Version and a Statement array; each statement has Effect (Allow/Deny, deny always wins, anywhere), Action (the API operation, wildcards discouraged), Resource (the specific ARN(s), is a red flag unless the service genuinely has no resource level granularity), and optional Condition (source IP, MFA presence, VPC endpoint, encryption requirement, powerful and underused). Principal appears only in resource based policies (attached to the resource itself, S3 bucket policies, SQS queue policies, KMS key policies, which can grant cross account access that identity policies alone cannot) and trust policies, never in ordinary identity based policies (attached to a user/group/role, where the "who" is implicit).

On EC2, an instance profile is the container binding a role to an instance; the instance's IMDS (, a link local address unreachable from outside) vends temporary credentials automatically to any SDK on the box, no key ever touches disk. IMDSv2 requires a session token handshake before metadata reads, closing the SSRF credential theft path that plain IMDSv1 left open; enforce it via. Least privilege is a discipline, not a one time setup: permissions accumulate as developers unblock themselves with and never clean up, so periodic audits via IAM Access Analyzer (which can generate a least privilege policy from 90 days of observed CloudTrail activity) are how you keep the blast radius honest over time.

Prove it: Replace a hardcoded access key with an instance profile granting read only access to exactly one S3 bucket via a scoped resource ARN, and confirm the same credentials fail against any other bucket.

Level 4, Stateful Services: Managed Databases and Where State Lives.

Cluster: RDS vs Aurora vs self managed on EC2; DynamoDB partition keys and up front access pattern design; Multi AZ failover vs read replicas; ElastiCache; backups/snapshots/PITR; the CAP tradeoffs each choice implies.

Teaching.

Compute is disposable; a database is a vault you must design deliberately because bad day one decisions (wrong engine, wrong partition key, single AZ) are expensive or impossible to undo once data is inside. RDS manages a familiar relational engine (Postgres, MySQL, MariaDB, Oracle, SQL Server) for you, AWS patches the OS and engine, you own schema and queries. Aurora is AWS's cloud native, wire compatible rebuild: it writes six copies across three AZs simultaneously and acknowledges on a four of six quorum, giving sub 10ms replica lag (replicas share the storage layer instead of shipping logs) and tolerance for losing an entire AZ plus one more node. Choose Aurora when Multi AZ is a hard requirement, you need more than five read replicas, or you want storage that auto scales in 10GB increments; choose plain RDS for Oracle/SQL Server (Aurora doesn't support them) or a low traffic lift and shift.

DynamoDB is not relational, no SQL, no joins, schema enforced nowhere. Every item needs a partition key (optionally a sort key); DynamoDB hashes the partition key to route items to internal partitions, each capped around 3,000 RCU/1,000 WCU per second. Because the physical layout is fixed by the partition key chosen at table creation, access patterns must be decided up front, you cannot cheaply add an index later the way you would in SQL. A low cardinality key (like a three value status field) creates a hot partition that throttles regardless of overall table capacity; the fix is a high cardinality key or write sharded suffixes, and Global Secondary Indexes for queries by other attributes (eventually consistent by default). Choose Provisioned capacity for predictable load, On Demand for spiky/unpredictable traffic.

Multi AZ on RDS maintains a synchronous, non readable standby in a second AZ; every write commits to both before acknowledgment (RPO=0), and on failover RDS promotes the standby and swings the DNS CNAME (TTL 5s), your app must never cache the resolved IP, or it will keep talking to a dead host. This is distinct from read replicas, which are asynchronous, readable, and exist for scaling reads, not failover. A newer Multi AZ DB cluster variant gives two readable standbys and 35 second failover instead of 60 120s. RDS Proxy absorbs the reconnect storm that follows any failover, especially valuable for Lambda's connect per invocation pattern.

Automated backups (daily, 1 35 day retention, enable point in time recovery to any second in window) differ from manual snapshots (on demand, persist until deleted, copyable cross region/account, the standard DR pattern). DynamoDB's PITR mirrors this, off by default, turn it on for anything production. ElastiCache (Valkey now recommended over Redis OSS; Memcached for pure caching) is a performance layer in front of the database, never the source of truth, data can be evicted under memory pressure. Every choice here is an implicit CAP position: RDS Multi AZ trades availability (brief failover downtime) for consistency; DynamoDB defaults to eventual consistency for availability and cost, with strongly consistent reads available at 2x RCU cost. State these tradeoffs explicitly in design docs rather than discovering them in an incident.

Prove it: Run RDS in Multi AZ, connect from a private subnet, take a manual snapshot, trigger a forced failover, and watch the DNS endpoint swing to the standby with zero connection string change.

Level 5, Decoupling: Serverless, Queues, and Event Driven Glue.

Cluster: Lambda (cold starts, concurrency, execution role); API Gateway; SQS (visibility timeout, DLQ) vs SNS (fan out) vs EventBridge (rule based routing); sync vs async invocation; idempotency and at least once delivery; the blast radius value of a queue.

Teaching.

Tight coupling is the enemy of resilience: when A calls B synchronously, B's failure becomes A's failure. Lambda runs your code in an AWS managed execution environment in response to events, with no server to patch. A cold start happens when no warm environment exists, AWS provisions a micro VM, unpacks code, runs runtime init, then your handler; a warm invocation skips all that. Cold starts range from tens of milliseconds to a few seconds depending on runtime and package size (init time has been billed since August 2025); provisioned concurrency pre warms environments to eliminate this for latency sensitive paths, while reserved concurrency caps a function's ceiling so it can't starve others sharing the account's default 1,000 concurrent execution limit. Every Lambda assumes an execution role at invocation, its entire permission surface, and the most common Lambda security mistake is making that role too broad. Invocation happens three ways: synchronous (caller waits, API Gateway's default, 29 second max integration timeout), asynchronous (Lambda queues internally, returns 202 immediately, retries twice before optionally routing to a DLQ or Destination), and event source mapping (Lambda polls SQS/Kinesis/DynamoDB Streams itself and delivers batches).

SQS durably decouples producer from consumer. Visibility timeout hides a received message from other consumers while one processes it (default 30s, set to 6x expected processing time); if the consumer doesn't delete it before the timeout expires, the message reappears, this is the mechanism behind SQS's at least once delivery guarantee, meaning duplicates are a documented possibility, not a bug. Standard queues optimize throughput with best effort ordering; FIFO queues guarantee strict order and exactly once within a dedup window at lower throughput and higher cost, use only when ordering is a genuine business requirement. A dead letter queue captures messages that exceed maxReceiveCount, giving you a diagnostic trail instead of silently dropped work; DLQs are your primary tool for proving nothing vanished. Report Batch Item Failures lets a Lambda SQS integration retry only the specific messages that failed in a batch, instead of the whole batch.

SNS is dumb, fast broadcast: publish once to a topic, every subscription gets a copy near simultaneously, but SNS does not store messages, so a down subscriber simply misses it unless you've fanned out to an SQS queue behind each subscription (the standard SNS becomes SQS becomes Lambda durable fan out pattern). EventBridge is a smart, content aware router: JSON events matched by rules against field values, routed to Lambda, SQS, SNS, Step Functions, or third party SaaS targets, the right tool when the event's shape, not just its existence, determines who handles it.

The consumer side of any at least once system must be idempotent, running it twice produces the same result as once (via conditional writes, dedup IDs, or naturally idempotent operations like "set" rather than "increment"). The architectural payoff throughout is the blast radius reduction and load leveling value of a queue: a downstream outage backs up the queue rather than cascading to the caller, and the API in front never has to know or care that its consumer is struggling.

The caller is freed the moment the message hits the queue, a struggling or failing consumer backs up the queue instead of cascading failure back to the caller.

Prove it: Build a fully serverless async pipeline, API Gateway becomes producer Lambda becomes SQS becomes consumer Lambda becomes DLQ, and prove a downstream failure backs the queue up instead of dropping work or breaking the caller.

Level 6, Scaling Out: Load Balancers, Auto Scaling, and the Edge.

Cluster: ALB (L7) vs NLB (L4) and target groups; Auto Scaling Groups, launch templates, scaling policies, health checks; horizontal vs vertical scaling; statelessness as precondition; CloudFront; Route 53 routing policies; multi AZ ASG spread.

Teaching.

ALB operates at Layer 7, it reads the HTTP request and can route on host, path, headers, or query string, and it terminates TLS so one certificate covers every backend instance. NLB operates at Layer 4, no content inspection, sub millisecond latency at massive throughput, static IPs, native source IP preservation, the choice for extreme scale or non HTTP protocols. A listener holds ordered rules that forward to a target group, a health checked pool of destinations; a failed target is silently pulled from rotation within seconds.

An Auto Scaling Group is a declaration of intent, min/max/desired, that AWS continuously reconciles. Every new instance is stamped from a versioned launch template (AMI, instance type, IAM profile, security groups, user data). Four scaling mechanisms exist: target tracking (pick a metric and target value, e.g. 50% CPU, the default answer for 90% of workloads, scaling out fast and in slow to avoid thrashing), step scaling (explicit alarm threshold to adjustment mapping for finer control), scheduled scaling (cron based, for predictable daily/weekly cycles), and predictive scaling (ML forecasted, adds capacity before the spike arrives, solving the lag inherent in purely reactive policies).

Two health check layers matter: EC2 health checks catch hypervisor level failure (hardware, kernel panics); ELB health checks (opt in but mandatory in practice) hit an application endpoint and catch deadlocks, exhausted connection pools, and other app level failures the hypervisor can't see, always enable both. When an instance is terminated, the ASG first deregisters it from the target group; the ALB enters a deregistration delay (default 300s) during which in flight requests finish but no new ones arrive, this is connection draining, and it's why a healthy scale in is invisible to users. Lifecycle hooks can pause termination for up to two hours to drain a custom queue or flush state first.

None of this works without statelessness: if a user's session lives in one instance's local memory, replacing that instance logs them out. Sticky sessions are a trap, they defeat load balancing and still lose the session when that instance dies. The correct fix is externalizing all state (ElastiCache for sessions, RDS/Aurora for data, S3 via presigned URLs for uploads) so every instance is interchangeable, a precondition, not an optimization. Spreading the ASG across at least two AZs means an AZ failure reduces capacity rather than taking the service down entirely, but note the ASG does not automatically inflate desired capacity to compensate for a lost AZ, so size your minimum with full AZ loss headroom in mind.

CloudFront caches content at 400+ edge locations, serving cache hits in 5 15ms instead of a cross continent round trip to origin, and doubles as a free TLS termination/DDoS absorption layer (AWS Shield Standard included) even for low cache hit dynamic traffic. Route 53 is DNS with teeth: beyond simple records it offers weighted (canary splits), latency based (multi region active active without custom routing logic), failover (primary/secondary with health checks), geolocation/geoproximity, and multivalue policies. Alias records let you point even a zone apex at an AWS resource (ALB, CloudFront, S3) with no CNAME workaround and no per query charge.

Prove it: Put a multi AZ ASG behind an ALB with health checks, drive load until it scales out, then terminate an instance and watch the ASG replace it and the ALB drain connections, with zero dropped live traffic.

Level 7, Infrastructure as Code and Seeing What's Happening.

Cluster: CloudFormation vs Terraform vs CDK and declarative desired state; idempotency, drift, stacks; CloudWatch metrics/logs/alarms/dashboards; structured logging and metric filters; X Ray/distributed tracing; the observability triad; tagging strategy.

Teaching.

Clicking infrastructure into existence in the Console is not reproducible, reviewable, or recoverable, it's un auditable engineering drawings that don't match what's standing. Infrastructure as Code makes the template the source of truth: CloudFormation (AWS native JSON/YAML, resources grouped into stacks as the unit of change), Terraform (HCL, cloud agnostic, a state file mapping resources to real objects, plan computes the diff), and CDK (write in a real language, synthesize to CloudFormation underneath, with L1/L2/L3 constructs encoding AWS recommended defaults to cut boilerplate). All three share the declarative desired state model: you describe the end state, the engine diffs it against reality, and applies only what's needed, idempotent by design, so running the same template twice changes nothing. A change set previews exactly what will happen before you commit, always check for, since some updates (changing RDS storage type, an ASG's immutable launch template fields) silently delete and recreate a resource.

Drift is the gap between the template's desired state and what's actually live, almost always caused by an out of band console fix. CloudFormation's finds it after the fact; late 2025 drift aware change sets can revert it as part of a normal deployment. Discipline here means treating the console as read only for anything stack managed, and scheduling drift detection (daily, via EventBridge) rather than discovering it only when a deployment behaves strangely.

You cannot operate what you cannot see, this is the second half of the rung. CloudWatch covers metrics (time series numbers, auto published by most services), logs (with Logs Insights for SQL like querying and metric filters to extract numeric signals from log text), alarms (a state machine watching a metric against a threshold, wired to SNS/Auto Scaling actions, set to avoid single spike noise, and choose TreatMissingData deliberately so sparse dev environment metrics don't page anyone at night), and dashboards that answer "is the system healthy right now?" Structured logging (JSON lines, not free text) is what makes Logs Insights queries actually useful, only works if userId is a real field. X Ray (AWS increasingly recommends OpenTelemetry instrumentation over the legacy SDK) follows one request across service boundaries as a trace made of per service segments and per call subsegments, rendering a service map with latency and error rates per hop, but only if the trace ID header propagates through every hop, which raw HTTP clients that bypass the SDK wrapper will silently break. Together, metrics + logs + traces form the observability triad.

Tagging strategy (Environment, Team, CostCenter, Application, Owner as a minimum baseline) sounds like bureaucracy until a $40,000 monthly bill can't be attributed to anyone, tags must be explicitly activated as cost allocation tags in Billing (up to 24 hours to propagate) before Cost Explorer will break spend down by them, and Organizations Tag Policies enforce allowed values org wide.

Prove it: Define the Level 6 stack (VPC, ASG, ALB) entirely as code, deploy it clean, intentionally drift it in the console, detect the drift, and wire a CloudWatch alarm plus dashboard proving the system's health.

Level 8, Security at Scale: Organizations, SCPs, Boundaries, and the Evaluation Engine.

Cluster: AWS Organizations and multi account strategy; Service Control Policies and Resource Control Policies; permission boundaries; the full IAM evaluation chain (explicit deny always wins; allow requires SCP ∩ identity ∩ resource ∩ boundary); KMS key policies; cross account role assumption; Secrets Manager/Parameter Store; GuardDuty, Config, Security Hub.

Teaching.

A single account is a fine dev environment and a security liability at scale. AWS Organizations groups accounts into a tree, a management account at the root (SCPs never apply to it, treat it as radioactive, workload free, admin only) and Organizational Units below, with policies attached at any level. The account itself is the strongest blast radius boundary AWS offers: an action in Account A fundamentally cannot touch Account B without explicit cross account grant, which is why the dominant pattern is one account per environment plus dedicated security/logging/shared networking accounts.

Service Control Policies are org wide guardrails, written in ordinary IAM JSON, attached to the org root/an OU/an account, setting the ceiling on every principal in scope, they never grant, only restrict. The default deny list strategy keeps FullAWSAccess and layers explicit denies on top (e.g., region lockdowns using NotAction to exempt global services like IAM/STS/CloudFront); the allow list strategy removes FullAWSAccess and enumerates only what's permitted, maximally restrictive but operationally heavier. As of September 2025 SCPs support the full IAM policy language (conditions, individual ARNs, NotAction with Allow). Resource Control Policies (November 2024) work the opposite direction from SCPs: instead of capping what your principals can do, they cap what any principal, including ones outside your org, can do to your resources, closing the gap SCPs structurally cannot (an SCP cannot stop an external attacker from exploiting a misconfigured bucket policy; an RCP can). RCPs currently cover S3, STS, KMS, SQS, and Secrets Manager.

Permission boundaries operate at the individual identity level, not the account level, a managed policy attached to a role/user setting the ceiling on what that identity's own identity based policies can grant. The classic use: let developers create roles freely, while a boundary guarantees no role they create can exceed what the developer themselves is allowed. Effective permission is always the intersection, never the union, and at the org level. The full evaluation order: (1) an explicit deny anywhere stops everything immediately; (2) SCP must allow; (3) RCP must allow; (4) resource based policy may grant directly for same account calls, but cross account calls need both resource based and identity based allows; (5) identity based policy must allow; (6) permission boundary must allow; (7) session policy (if using AssumeRole with an inline policy) must allow. Debugging "why was this denied" means walking this chain layer by layer, the IAM Policy Simulator does this for you and names the exact layer responsible.

A single explicit deny at any layer wins immediately; otherwise every applicable layer, SCP, RCP, resource based, identity based, boundary, session policy, must independently allow.

KMS is the one service where the resource based policy (the key policy) is not optional, no IAM identity policy can grant key access without the key policy also permitting it; cross account key use needs both the key policy in the key's account and an IAM policy in the caller's account. Secrets Manager (built in rotation, cross account sharing) and SSM Parameter Store (lighter, no native rotation) both layer resource policies and IAM policies for access control. GuardDuty (ML driven threat detection over CloudTrail/VPC Flow Logs/DNS logs), AWS Config (continuous configuration recording and compliance rule evaluation), and Security Hub (aggregates GuardDuty/Config/Access Analyzer/Inspector/Macie into a normalized, cross account view against CIS/PCI/AWS Foundational standards) each need a delegated administrator account designated at the org level so findings aggregate centrally rather than siloing per account.

Prove it: Build a two account Organization with an SCP denying a region or action org wide, set a permission boundary on a developer role, and trace a specific request through every layer to name exactly which one said no.

Level 9, Resilience Architecture: Multi AZ vs Multi Region, Control Plane vs Data Plane.

Cluster: the Well Architected Reliability pillar; AZ as fault isolation boundary vs Region as a harder/costlier one; control plane (CRUDL, consistency optimized) vs data plane (serving traffic, availability optimized) and REL11 BP04; the DR spectrum (backup and restore, pilot light, warm standby, active active) with RTO/RPO/cost tradeoffs; cross region replication consistency cost; static stability; the real cost/latency penalty of multi region.

Teaching.

Multi AZ handles the overwhelming majority of production failures cheaply; multi region is an architectural commitment that multiplies cost, complexity, and consistency difficulty by an order of magnitude, and must be justified by an explicit RTO/RPO, not instinct. AZs are hard, engineered, independent failure domains (separate power, cooling, networking, up to 100km apart), a properly designed multi AZ system loses capacity, not availability, when one goes dark. A Region is a collection of AZs sharing a control plane; when broad regional events happen, the control plane degrades more often than the data plane. Cross region is the outermost, fully independent boundary, separate control planes and power grids, but tens of milliseconds of latency and inherently asynchronous replication unless you pay the latency cost for synchronicity.

The control plane handles CRUDL, RunInstances, CreateBucket, UpdateAutoScalingGroup, optimized for consistency via harder to keep available consensus machinery. The data plane serves already configured traffic, an ALB routing to already registered targets, DNS answering from cached records, optimized for availability and simpler by construction. REL11 BP04 distills the entire lesson: rely on the data plane, not the control plane, during recovery. A DR plan that says "spin up new capacity in the standby Region" is making a control plane call exactly when that call is statistically most likely to fail. Static stability (REL11 BP05) is the architectural answer: pre provision everything, pre warm every dependency, use DNS (a data plane operation) to redirect traffic rather than API calls to create new resources, the system should behave identically in normal and degraded conditions, no bimodal behavior.

The DR spectrum, in increasing cost and decreasing RTO/RPO: Backup and Restore (snapshot regularly, rebuild from scratch on disaster; RTO hours to days, RPO matches backup interval, cheapest); Pilot Light (only the hardest to provision core, usually the database replica, runs continuously; compute is provisioned during failover; RTO tens of minutes to 2 hours); Warm Standby (a scaled down but fully live and functional replica runs continuously, just at reduced capacity, failover is a DNS weight shift plus a scale out, not a new deployment; RTO minutes, RPO seconds, the pragmatic sweet spot for most stateful workloads); Active Active (both/all Regions serve full production traffic simultaneously, both accept writes, needing conflict resolution, DynamoDB Global Tables or Aurora Global Database; RTO near zero, RPO near zero with strong consistency, highest cost/complexity).

Each step down the DR spectrum buys lower RTO/RPO at a real, compounding cost, pick the cheapest tier that still meets your stated business SLA.

Cross region data replication carries a real consistency cost. DynamoDB Global Tables offer MREC (multi region eventual consistency, async, last write wins) and, since June 2025, MRSC (multi region strong consistency, synchronous to at least one other Region, extra write latency). Aurora Global Database replicates storage level changes with typical lag under one second, but the secondary is read only until an explicit, and itself control plane, promotion. Route 53 health check driven failover is the canonical static stability tool precisely because changing which record resolves is a data plane operation, not a provisioning one; Route 53 Application Recovery Controller formalizes this into human or automation controlled routing controls on a five endpoint cluster designed to survive broad AWS events, with safety rules preventing an accidental all Regions off mistake. Set DNS TTLs low (60s is a reasonable failover balance) before you need them, you cannot retroactively shrink a cached TTL during a live incident.

Multi region's real costs compound: duplicated stateful infrastructure billed whether or not it serves traffic, cross region data transfer fees, Region aware IaC/monitoring/secrets, and latency bound synchronous writes (60 80ms round trip between, say, us east 1 and us west 2) if you choose strong consistency. For most workloads at most stages, multi AZ within one Region is the correct default; go multi region only when a stated business SLA or regulatory requirement demands it.

Prove it: Design and document a warm standby DR posture across two Regions, state the RTO/RPO, the replication mechanism, the failover trigger, and prove the failover path depends only on data plane operations (pre provisioned capacity, health checked DNS), with no control plane call required to recover traffic.

Level 10, Knowing the Platform's Own Failure Modes, and Reading the Log.

Cluster: how AWS itself fails (AZ events, regional outages, global control plane blast radius, why us east 1 is special); hidden cross service dependencies and data plane survival vs control plane paralysis; designing for static stability against these modes; CloudTrail as system of record (management vs data events, event lineage, forensics); cost forensics (NAT+cross AZ+egress stacking, idle provisioned capacity, gateway endpoints); what AWS will and won't tell you post incident.

Teaching.

Every prior level treated AWS as a reliable substrate; this one removes that assumption. is not just another Region, many of AWS's global control planes (IAM, STS, Route 53, CloudFront, the console auth path) are physically anchored there, so a us east 1 degradation reaches customers running entirely in other Regions the moment their workload needs a fresh AssumeRole call or a DNS record update. The canonical case study is the October 2025 DynamoDB DNS event: a race condition in DynamoDB's internal DNS management microservice deleted regional API endpoint records; because DynamoDB is a Tier 0 dependency for many other AWS services' own internal bookkeeping (not because those services expose DynamoDB to you), the cascade degraded 100+ services, some estimates put it at 30 40% of global AWS workloads, for over fourteen hours. The lesson is not "avoid us east 1" but "you cannot enumerate AWS's internal dependency graph, so assume any global control plane call in your hot path is a latent single point of failure."

The concrete survivability rule: data planes tend to survive control plane impairment; control planes do not. Already running EC2 instances, already provisioned ALBs, already cached DNS answers, and already deployed Lambda functions keep serving traffic; you simply can't create, modify, or redeploy anything new. The non obvious trap is any application that calls a control plane API inside its hot request path rather than at cold start, assuming a fresh per request, calling or uncached on every invocation, or relying on Auto Scaling's RunInstances to produce your first standby instances during a failover. Static stability is the fix at every layer: cache credentials aggressively and refresh in the background rather than per request; hard code AMI IDs into launch templates rather than looking them up at launch time; pre provision a non zero minimum in every standby fleet; use Gateway VPC Endpoints so S3/DynamoDB traffic never depends on NAT Gateway's own control plane adjacent machinery.

CloudTrail is the system of record for every API call in your account: who (the full identity chain, IAM user, assumed role, source IP, MFA status), what, when, and what AWS answered. Management events (control plane CRUDL, RunInstances, AssumeRole, PutBucketPolicy) are logged by default and free beyond storage. Data events (resource level operations, ) are off by default due to volume and cost, and enabling them selectively (advanced event selectors let you scope to specific buckets/tags) is the only way to see exfiltration style access after the fact, many real incidents are invisible without them. CloudTrail Insights (extended to cover data events in late 2025) baselines normal call rate patterns and flags anomalous spikes. Forensic reconstruction means tracing the API call lineage: a human assumes Role A, Role A's code assumes Role B, Role B calls TerminateInstances, three separate CloudTrail events, chained by matching accessKeyId and sessionContext.sessionIssuer fields back to the original human identity. The standard tooling pattern is CloudTrail to S3 to Athena, querying with SQL over the nested useridentity struct; always pad time window queries by at least 30 minutes, since delivery lags the actual event by up to 15 minutes. Ship the trail to a dedicated logging account whose bucket policy denies delete/modify to workload account credentials, an attacker's first move is often deleting the trail that would incriminate them, and enable log file validation (SHA 256 digests) to detect tampering.

Cost forensics closes the loop with three classic traps, all networking shaped. First, NAT Gateway charges stack invisibly: hourly existence fee, plus $0.045/GB processing, plus internet egress on top, plus, worst of all, cross AZ transfer ($0.01/GB each direction) if your NAT Gateway sits in a different AZ than the instances routing through it. The single highest ROI fix in most cost audits is a Gateway VPC Endpoint for S3 and DynamoDB: free to configure, routes that traffic entirely within the AWS network fabric, eliminating the NAT processing component for those services entirely. Second, general cross AZ data transfer ($0.01/GB per direction) accumulates for any chatty multi AZ service topology. Third, idle provisioned capacity, an oversized RDS instance running at 2% CPU, an allocated but unattached Elastic IP, unused NAT Gateways, bills whether or not anyone uses it; Cost Explorer's idle resource recommendations and disciplined tagging are the detection mechanism.

Finally, know the shape of an AWS Post Event Summary: you'll get a timeline, a conceptual root cause, the stated scope of impact, and preventive actions taken, you will not get exact failure percentages, AWS's internal dependency map, or precise financial impact. Use every published PES as a prompt to check whether your own architecture has a hidden runtime dependency on the control plane that just misbehaved, and add a static stability fix to the backlog rather than waiting to be surprised by the same class of failure again.

Prove it: Run a forensic investigation, from a CloudTrail trail, reconstruct the exact API call lineage behind a security or change event (who assumed which role, from where, doing what), and, given a regional outage scenario, classify which of your dependencies sit on the failing control plane versus the surviving data plane, then write the one paragraph root cause and the architectural change that removes the dependency.

Glossary.

Active Active (Multi Region): Two or more Regions serve live traffic simultaneously with no idle standby; every Region accepts writes, requiring conflict resolution. Lowest achievable RTO/RPO, highest cost/complexity.

AMI (Amazon Machine Image): An immutable, Region scoped template (OS, binaries, config, EBS snapshots) instantiated to launch an EC2 instance.

API Gateway: Managed HTTP/WebSocket API proxy handling TLS, auth, throttling, and routing to backends, typically Lambda via proxy integration.

At Least Once Delivery: A guarantee that a message may be delivered more than once; consumers must be idempotent. Standard SQS and SNS both provide this.

Aurora: AWS's MySQL/PostgreSQL compatible engine on a disaggregated storage layer (6 copies, 3 AZs, 4 of 6 write quorum); replicas share storage, giving sub 10ms lag.

Auto Scaling Group (ASG): Maintains a desired EC2 fleet size, replaces unhealthy instances, and scales per policy; references a versioned Launch Template.

Availability Zone (AZ): An isolated physical datacenter cluster within a Region with independent power/networking; the primary fault isolation boundary.

AWS Config: Records resource configuration history and evaluates it against compliance rules, with optional auto remediation.

AWS Organizations: Groups accounts into an OU tree and applies centralized SCPs/RCPs/tag/backup policies from a management account.

Blast Radius: The scope of damage one failure or bad deploy can cause; architecture should scope permissions and deployments to minimize it.

CDK: Infrastructure as code framework using real programming languages that synthesizes CloudFormation templates via opinionated L1/L2/L3 constructs.

CloudFormation: AWS native declarative IaC service; resources grouped into stacks with dependency ordering, rollback, and drift detection.

CloudFront: AWS's CDN, 400+ edge locations, integrates with WAF/Shield for edge layer DDoS mitigation.

CloudTrail: Immutable log of every API call (who/what/when/from where); split into management events (default on) and data events (opt in, high volume).

CloudWatch: Metrics, logs, alarms, dashboards, and anomaly detection; Logs Insights offers SQL like log querying.

Cold Start: Lambda's initialization latency when no warm execution environment exists; mitigated by Provisioned Concurrency and SnapStart.

Control Plane: The CRUDL administrative API layer (e.g. RunInstances); optimized for consistency, statistically more failure prone than the data plane.

Cross AZ Data Transfer: Per GB charged traffic between AZs in one Region; invisible at small scale, significant at volume.

Data Egress: Outbound transfer to the internet or other Regions; one of the largest variable cloud cost lines.

Data Plane: The runtime path serving live traffic (S3 GetObject, EC2 packet processing); optimized for availability, designed to survive control plane impairment via static stability.

Dead Letter Queue (DLQ): Captures messages/events that failed processing after a configured retry count; the diagnostic trail for poison messages.

Desired State: The IaC declared target configuration; tools reconcile actual state toward it idempotently.

Distributed Tracing: Following one request across service boundaries via a shared trace ID; AWS X Ray is the native implementation.

Drift: Divergence between an IaC template's declared state and live reality, usually from out of band console changes.

DynamoDB: Managed, serverless key value/document store with single digit ms latency; partitioned by hashed partition key, requiring access pattern design up front.

Durability vs. Availability: Durability = probability data survives intact over time (S3: 11 nines); availability = fraction of time the service can be reached (S3 Standard: 99.99%). Distinct dimensions.

EBS (Elastic Block Store): Durable, network attached, AZ local block storage for EC2; gp3 is the current default type.

EC2: AWS's foundational VM service; instances launch from an AMI into a chosen AZ, billed per second.

Edge Location: A CloudFront/Route 53/Global Accelerator PoP; far more numerous than Regions but cannot run general compute.

ElastiCache: Managed in memory cache (Valkey/Redis OSS/Memcached) sitting in front of a database; never the source of truth.

Elastic Load Balancing (ELB): Umbrella for ALB (L7 HTTP), NLB (L4 TCP/UDP), and GWLB (inline security appliances).

EventBridge: Serverless event bus routing JSON events to targets via content matching rules; supports scheduling and third party SaaS sources.

Explicit Deny: A policy Deny statement that overrides any Allow anywhere in the evaluation chain.

Gateway VPC Endpoint: Free routing construct for S3/DynamoDB traffic that bypasses NAT Gateway and the public internet entirely.

GuardDuty: ML driven threat detection over CloudTrail, VPC Flow Logs, and DNS logs; no agents required.

IAM Role: An identity with no permanent credentials, assumed via STS for temporary credentials; the correct primitive for service to service and increasingly human access.

Idempotency: An operation that produces the same result whether performed once or many times; required wherever at least once delivery exists.

Instance Profile: The container binding an IAM role to an EC2 instance, letting IMDS vend temporary credentials with no embedded keys.

Instance Store: Physically attached, ephemeral NVMe storage; wiped on stop/terminate, survives reboot only.

Internet Gateway (IGW): The horizontally scaled, one per VPC gateway enabling public subnet internet connectivity.

KMS: Managed key service for encryption; the key policy is the non optional root of authorization for any key access.

Lambda: FaaS compute executing in response to events, scaling to zero, billed per ms and GB second.

Launch Template: Versioned EC2 configuration blueprint (AMI, type, profile, security groups, user data) an ASG uses to launch instances.

Management Events vs. Data Events (CloudTrail): Management = control plane CRUDL, logged by default. Data = resource content operations (GetObject, Invoke), opt in due to volume/cost.

Multi AZ Deployment (RDS): Synchronous standby in a second AZ; failover promotes the standby and swings the DNS CNAME. RPO=0.

Multi Region: Deploying across more than one Region for regional outage survival or global latency; adds replication, routing, and operational complexity.

NAT Gateway: Managed, AZ scoped NAT device for private subnet outbound internet; charges hourly plus per GB processed, stacks with cross AZ and egress fees if misplaced.

Network ACL (NACL): Stateless, subnet level firewall requiring explicit rules for both directions; used mainly as a coarse backstop.

Partition Key: DynamoDB's data distribution dimension; low cardinality causes "hot partition" throttling.

Permission Boundary: An IAM feature capping the maximum permissions an identity's own policies can grant; effective permission is the intersection.

Pilot Light: DR strategy keeping only the stateful core running continuously; compute provisioned during failover. RTO tens of minutes 2 hours.

Point in Time Recovery (PITR): Continuous transaction log backup enabling restore to any second within a retention window (up to 35 days).

Policy Evaluation Logic: Explicit deny anywhere becomes deny; otherwise SCP, RCP, resource based, identity based, permission boundary, and session policy must all allow, the effective result is their intersection.

RCP (Resource Control Policy): Org level policy (Nov 2024) restricting what any principal, including external ones, can do to your resources, regardless of the resource's own policy.

RDS: Managed relational database service handling provisioning, patching, backup, and failover for standard engines.

Read Replica: Asynchronous copy of a primary DB for read scaling, not failover; can be promoted manually in a DR scenario with possible data loss.

Region: A geographically distinct, isolated cluster of AZs with an independent control plane; most AWS resources are Region scoped.

Reliability Pillar: One of the Well Architected Framework's six pillars; core principle is designing to detect, respond to, and recover from inevitable failures automatically.

Resource Based Policy: A policy attached to a resource (S3 bucket, KMS key, SQS queue) naming a Principal; can grant cross account access unlike identity based policies alone.

Root User: The omnipotent, email tied account owner identity; used only for a handful of account level tasks, otherwise MFA locked and untouched.

Route 53: Authoritative DNS with health check aware routing policies (simple, failover, latency, geolocation, weighted, multivalue); Alias records target AWS resources at the zone apex for free.

Route Table: Per subnet routing rules; the presence of a route is what makes a subnet public.

RPO (Recovery Point Objective): Maximum acceptable data loss, measured in time.

RTO (Recovery Time Objective): Maximum acceptable downtime from incident to restoration.

S3: Object storage with 11 nines durability across ≥3 AZs; flat bucket/key namespace, storage classes trading cost for retrieval speed.

SCP (Service Control Policy): Org level guardrail capping maximum permissions for all principals in scope; never grants, only restricts; explicit deny cannot be overridden even by root.

Secrets Manager: Managed secret storage with automatic rotation and cross account sharing via resource and IAM policies together.

Security Group: Stateful, instance level firewall; allow only rules, automatic return traffic allowance.

Shared Responsibility Model: AWS secures the cloud's infrastructure; the customer secures everything configured on top of it, the boundary shifts by service abstraction but customer responsibility never reaches zero.

SNS: Pub/sub fan out to multiple subscribers simultaneously; no storage/retry without a backing SQS queue.

SQS: Managed queue decoupling producer from consumer; visibility timeout and at least once delivery are its core mechanics; DLQ captures poison messages.

Static Stability: A system's ability to keep operating in its current state using only pre existing resources, with zero control plane calls required to survive an event.

Storage Class (S3): Cost/retrieval speed/availability tier (Standard, IA, One Zone IA, Glacier tiers, Intelligent Tiering) sharing the same durability.

STS: Issues temporary credentials on AssumeRole/federation; every instance profile and Lambda execution role flows through it.

Subnet: A single AZ slice of a VPC's CIDR; public or private by virtue of its route table, not a flag.

Tagging Strategy: Metadata key value pairs enabling cost allocation, ABAC, and operational filtering; must be explicitly activated for Cost Explorer visibility.

Terraform: Cloud agnostic HCL based IaC tool maintaining a state file and diffing it against real infrastructure on each plan.

us east 1: AWS's oldest, largest Region and the physical anchor for many "global" control planes (IAM, Route 53, CloudFront); a degradation there has global blast radius regardless of where your workloads run.

Visibility Timeout: The window an SQS message is hidden from other consumers after being received; too short causes duplicate processing, too long delays legitimate retries.

VPC: A logically isolated, Region scoped private network containing subnets, route tables, gateways, security groups, and NACLs.

Warm Standby: DR strategy running a live, scaled down replica continuously; failover is a DNS shift plus scale out. RTO minutes, RPO seconds.

Well Architected Framework: AWS's six pillar best practices body (Operational Excellence, Security, Reliability, Performance, Cost, Sustainability), each with numbered best practices (e.g. REL11 BP04).

X Ray: AWS's distributed tracing service; a trace is composed of per service segments and per call subsegments, rendered as a service map with latency/error rates per edge.

Pricing, quotas, and dated figures throughout are described qualitatively and reflect the source material's snapshot in time, always verify current numbers against AWS's pricing pages and Service Quotas console before making cost or capacity decisions.


Part 5. Account Foundations And The Console.

The Account, the Console, and the Shared Responsibility Line.
Everything is an API call: AWS is a global API surface, and the Console, CLI, and SDK are three ways to call the same endpoints, securing that surface starts the moment you create an account.

Tier: Beginner Lesson handle: Lock down a fresh account, MFA on root, an IAM admin identity for daily work, a billing alarm, and the same DescribeRegions call run three ways to prove they all hit one API.

Intuition.

Imagine a managed data center where you rent space. There is a hard physical fence: the building, the power, the cooling, the locks on the server room door. That is the landlord's problem. But once you are inside your cage, what you mount in the rack, how you cable it, which ports you leave open, whether you put a padlock on the cabinet, that is entirely yours. The landlord cannot see your passwords and will not save you from running an open SSH port.

AWS is the same arrangement, scaled to planetary size and automated. The "fence" is called the Shared Responsibility Model, and the line it draws is one of the most important mental models in cloud engineering. AWS secures of the cloud: the physical facilities, the hypervisor, the global fiber, the managed service hardware. You secure in the cloud: your operating systems, your firewall rules, your IAM policies, your S3 bucket permissions, your encryption keys.

Here is the second core mental model: the AWS Console, the AWS CLI, and the AWS SDKs are not different systems. They are three different keyboards attached to the same piano. Every click you make in the Console's EC2 panel, every you type in the terminal, every call in your Python script, each one is serialized into an HTTPS request, signed with your credentials, and dispatched to the same regional API endpoint. The Console just generates those calls on your behalf and renders the JSON response as a web page. Understanding this collapses a lot of perceived complexity: there are no "Console only" features or "CLI only" behaviors. There is only the API.

Console, CLI, and SDK are three keyboards on one piano, they all end up signing and sending the identical API call.

The third mental model for this rung: AWS is organized geographically, not as one global monolith. Every API call you make is scoped to a Region, a named geographic cluster like (Northern Virginia) or (Ireland). Resources you create in one Region generally stay there and are invisible from others. This matters immediately for security (billing alarms live in ), for latency (pick the Region closest to your users), and for compliance (some regulations require data to stay in a specific country).

What's actually happening.

The global footprint.

As of mid 2026, AWS operates more than 38 Regions, comprising over 120 Availability Zones, with several more announced. Each Region is a collection of at least three Availability Zones (AZs), physically separate data centers within a geographic area, close enough for synchronous replication (low single digit millisecond round trips) but far enough apart that a power failure, flood, or fire in one does not take down the others. AZs are the unit of fault isolation inside a Region.

Beyond Regions and AZs, AWS runs edge locations (also called Points of Presence) in hundreds of cities worldwide. These serve Amazon CloudFront (CDN), Route 53 (DNS), and AWS Global Accelerator. Edge locations are not full Regions, you cannot launch EC2 instances there, but they are the outermost layer of the infrastructure that makes global content delivery fast.

When you pick as your Region, your API requests go to endpoints like. The URL is the address, your IAM credentials are the key, and the JSON body is the command. Every service in that Region is reachable this way.

The Shared Responsibility Model in detail.

AWS publishes a diagram that splits responsibility along a service type axis. The split is different depending on whether you are using infrastructure services (EC2), container services (RDS), or abstracted services (S3, Lambda):
Infrastructure services (EC2): AWS manages physical host, hypervisor, and network fabric. You manage guest OS, patches, firewall rules (security groups), application, and data.
Container services (RDS, Elastic Beanstalk): AWS takes the OS and database engine patching. You manage network access, encryption at rest and in transit, database user permissions, and backup configuration.
Abstracted services (S3, DynamoDB, Lambda): AWS manages almost everything underneath. You manage data classification, IAM policies, bucket/function permissions, and encryption settings.

The more managed the service, the less OS work you do, but your IAM and data responsibilities never shrink to zero.

The key insight: the more managed the service, the less OS level work you do, but your IAM and data configuration responsibilities stay constant or grow. A misconfigured S3 bucket policy can expose everything even though AWS has perfect uptime. The security line does not disappear as services become more managed, it shifts.

The root user vs. IAM identities.

Every AWS account is created with a single root user, identified by the email address you used to sign up. The root user is omnipotent, no IAM policy can restrict it. It can delete the account, remove all IAM users, cancel Support plans, and close billing. This is both its purpose and its danger.

AWS's current guidance (enforced as of mid 2025) is unambiguous: MFA is now mandatory for root users across all account types. AWS has begun automatically enforcing this for member accounts in Organizations. The root user should be used for approximately six tasks that literally require it (change account email, close account, restore access when all IAM admin users are locked out, change Support plan, enable Organizations, and a handful of marketplace and tax settings). For everything else, including daily administration, you use an IAM identity.

An IAM identity can be one of three things:
IAM user, a long lived identity with permanent credentials (username/password and/or access keys). Still exists and works, but AWS's current best practice guidance discourages creating IAM users for human access. Use roles and federation instead.
IAM role, an identity with no permanent credentials. A principal (a person, another AWS service, a CI system) assumes the role and receives temporary credentials good for 15 minutes to 12 hours. This is the correct model.
IAM Identity Center (formerly AWS SSO), the recommended approach for new accounts. You create users in Identity Center, federate with your corporate IdP (Entra ID, Okta, Google Workspace), and assign permission sets that map to roles in target accounts. Humans never hold long term AWS access keys.

Root is for break glass only; daily work always goes through an IAM identity, ideally a role or Identity Center, not a long lived IAM user.

For a brand new solo account without a corporate IdP, the pragmatic setup is: lock root behind hardware MFA, create a single IAM user or Identity Center user with AdministratorAccess for daily work, and never let access keys for that user leave your machine unencrypted.

The control plane: Console, CLI, SDK.

Every action in AWS goes through one of these three surfaces, all backed by the same set of HTTPS endpoints:

The Management Console is a browser application at console.aws.amazon.com. It authenticates you (IAM or SSO), discovers your permissions, and translates UI interactions into API calls. It is the right tool for exploration, learning a new service's concepts, and one off manual operations. It is the wrong tool for repeatable infrastructure.

The AWS CLI is a Python based command line tool (aws) that signs API requests using credentials from your environment (, environment variables, or instance metadata). makes exactly the same API call as clicking the region selector in the Console, but the output is JSON you can pipe, script, and version control. Install it from the official AWS documentation for your OS.

The AWS SDKs (boto3 for Python, aws sdk for JavaScript/TypeScript, the Java/Go/Rust/etc. equivalents) are libraries that wrap the same API calls in language native functions. hits the same endpoint as the CLI call above and the Console click. The SDK is the right tool for application code, automation, and Infrastructure as Code tooling that calls AWS APIs directly.

The request lifecycle for all three is identical: construct the API call becomes sign it with AWS Signature Version 4 (SigV4) using your credentials becomes send it over HTTPS to the regional endpoint becomes receive a JSON response becomes handle errors. The Console hides all of this; the CLI and SDK expose it progressively.

Billing and the Free Tier.

AWS bills per resource, per second or per request or per GB, depending on the service, check current AWS pricing pages for exact numbers, as they change. The Free Tier offers three types of free usage on a new account:
Always free: certain services up to a monthly limit that never expires (Lambda invocations, DynamoDB read/write units, CloudWatch metrics, etc.)
12 months free: services free for the first 12 months after account creation at defined limits (EC2 t2.micro/t3.micro hours, S3 storage, RDS db.t3.micro, etc.)
Trials: short term free usage for specific new services

The danger is that Free Tier limits are easy to blow past. Leaving an EC2 instance running past the monthly free hours, or accidentally creating resources in multiple Regions (where you forget about the ones in ), generates real charges. Setting a billing alarm before you do anything else is not paranoia, it is a prerequisite.

Billing metrics in CloudWatch are stored exclusively in the Region and represent worldwide account charges. You must switch to us east 1 to create billing alarms, regardless of where your resources live.

The AWS Health Dashboard.

There are two faces of the AWS health system:
Service Health (public): health.aws.amazon.com, visible to anyone without login, shows current and historical status of every AWS service in every Region. This is your first stop when something breaks and you suspect the platform.
Your Account Health (personal): The "AWS Health" section inside your Console, shows events that actually affect your resources, scheduled maintenance windows, service disruptions impacting your specific instances, notices about upcoming API deprecations in services you use. You can route these to EventBridge for automated alerting.

The distinction matters in practice: the public dashboard can show "all green" for a Region while your specific account has an issue with a service you are using (capacity constraints, account level limits hit, etc.). Check both when diagnosing outages.

The workflow (copy this).

This is the setup sequence for a brand new AWS account. Run it before creating any other resources. Steps 1, 5 take about 30 minutes; step 6 is a 5 minute proof exercise.

Prerequisites: A phone or hardware key for MFA. The AWS CLI installed locally. Python 3.8+ and boto3 for the SDK step.

Step 1, Create the account and immediately lock root
Sign up at aws.amazon.com. Use an email alias you control ( or a personal equivalent), not your daily email. Write down the root email and a strong password in a password manager.
Log in as root. Navigate to your account name (top right) becomes Security credentials.
Under "Multi factor authentication (MFA)", click Assign MFA device.
Choose your device type:
Authenticator app (TOTP): Google Authenticator, Authy, 1Password, scan the QR code and enter two consecutive codes to verify.
Security key / passkey (FIDO2 hardware key, e.g., YubiKey): AWS's strongly preferred option. Plug it in and follow the browser prompt.
You can register up to 8 MFA devices. Register at least two (a hardware key + an authenticator app) if you can.
Verify MFA is active: sign out, sign back in as root. You should be prompted for your second factor.
Sign out of root immediately. You are done with root for a long time.

Step 2, Enable billing alerts

You must do this while signed in as root the first time, or as an IAM user with billing permissions after enabling delegated billing access.
Go to Billing and Cost Management becomes Billing Preferences.
Under "Alert preferences", click Edit and enable both:
"Receive AWS Free Tier usage alerts", sends an email when you approach Free Tier limits.
"Receive CloudWatch billing alerts", enables the billing metric in CloudWatch.
Save. This populates the CloudWatch namespace in.

Step 3, Create a billing alarm in CloudWatch
Switch your Console Region to US East (N. Virginia) / us east 1. Billing metrics are only available here.
Open CloudWatch becomes Alarms becomes Create alarm.
Click Select metric becomes Billing becomes Total Estimated Charge.
Select the metric with currency USD and click Select metric.
Set the threshold: "Greater than" a dollar amount you are comfortable with (e.g., $5 or $10 for a new account, whatever makes a surprise charge visible).
Under "Notification", create or select an SNS topic that sends email to your address. Confirm the subscription email.
Name the alarm. Create it.

You now have a financial tripwire. Any month your account charges exceed your threshold, you get an email.

Step 4, Create your daily use IAM admin identity

For a new single person account without a corporate IdP, an IAM user with console access is the pragmatic starting point. (In a team or organization context, you would use IAM Identity Center instead, see Going Deeper.)
Open IAM becomes Users becomes Create user.
Name it something like. Enable console access.
Set a strong password; require a password reset on first login if you like (you're the only user, so optional).
On the permissions page, choose Attach policies directly and attach AdministratorAccess. (You will replace this with a more targeted policy once you learn IAM in rung 3; for now this is appropriate for a single person admin account.)
Enable MFA on this user too: navigate to the user becomes Security credentials becomes Assign MFA device. Use your authenticator app (reserve the hardware key for root).
If you want CLI access, create access keys: Security credentials becomes Create access key becomes Command Line Interface. Download the CSV and run on your local machine, pasting in the key ID and secret. Set your default Region.

Sign out of root entirely. From this point forward, you log in as this IAM user or use its access keys.

Step 5, Verify your setup
Sign into the Console as your IAM user (not root). Confirm you can access EC2, S3, IAM.
Check IAM becomes Dashboard: the Security Recommendations section should show no critical issues (root MFA enabled, no root access keys, etc.).
Check Cost Management becomes Budgets or CloudWatch becomes Alarms and confirm your billing alarm is in an OK state.

Step 6, Run the same call three ways

This is the rung's proof artifact. The goal: run from the Console, the CLI, and the SDK, and observe that you get the same list back from all three.

See the next section for the exact commands.

Produce the artifact.

The three way DescribeRegions proof.

Via the Console:
Log in as your IAM user.
Navigate to EC2 becomes (left sidebar) becomes Regions and Zones, or simply open.
You will see a table of AWS Regions with their status (enabled/disabled for your account). The Console made a DescribeRegions API call to render this page.

Alternatively: in the Console, open CloudShell (the terminal icon in the top nav bar, requires no local setup) and run the CLI command from there.

Via the CLI:

Expected output (truncated):

To filter to only opted in Regions:

Via the SDK (Python / boto3):

Run this with (assumes boto3 is installed: ).

What to verify: All three outputs list the same Regions. The CLI and SDK outputs should be identical JSON structures, the flag is just a display formatter. The Console is rendering the same JSON data as a web UI. All three are calling becomes with action DescribeRegions in the request body.

The account security checklist (your artifact).

Save this as a markdown file or text document alongside your account notes:

Pitfalls.

Pitfall: Using the root user for daily work.
You log in as root to set up the account and never bother creating an IAM user because "it's just me." Then you accidentally generate root access keys, or your session token gets phished, or you run a destructive CLI command with full root privileges. Fix: the moment you finish the root MFA setup, create the IAM user and never log in as root again. Most AWS savvy engineers go weeks or months without touching root credentials.

Pitfall: Forgetting to confirm the SNS email subscription for billing alerts.
You create the billing alarm, the email arrives, you ignore it. The alarm exists but the SNS topic has no confirmed subscriber, so the notification goes nowhere. Fix: open the email from immediately after creating the alarm and click the confirmation link. Then test by temporarily lowering the threshold, waiting for the alarm to fire, raising it back.

Pitfall: Billing metric not visible in CloudWatch.
You navigate to CloudWatch becomes Metrics becomes Billing and see nothing. The billing preferences opt in is the prerequisite. Fix: go to Billing and Cost Management becomes Billing Preferences and confirm "Receive CloudWatch billing alerts" is enabled. The metric appears within a few hours of opt in.

Pitfall: Billing alarm created in the wrong Region.
You are working in and create the billing alarm there. It does not fire because billing metrics are only populated in. Fix: always switch to us east 1 before creating billing alarms, regardless of where your other resources live.

Pitfall: Root access keys exist.
During account creation, or in a moment of "I'll fix this later," root access keys are created. This is the single most dangerous credential in cloud computing, root keys with no IAM policy guardrails whatsoever. Fix: navigate to the root user's Security credentials page and delete any access keys that exist. Verify the IAM Dashboard shows "No root access keys."

Pitfall: Treating Regions as equivalent.
You put resources in because the default, then forget you also created an S3 bucket in while clicking around. Resources in other Regions are billing you and are not visible in the us east 1 console view. Fix: use the Resource Groups becomes Tag Editor or AWS Config (rung 7) to see all resources globally. For now: always check the Region indicator (top right of the Console) before creating anything.

Pitfall: Sharing access keys in code or files committed to git.
You run and then accidentally add to a public GitHub repo, or paste access key values into application code. AWS has an automated key scanner on GitHub that detects and alerts on exposed keys. Fix: store credentials only in (which should be in your globally), use environment variables for CI/CD, and use IAM roles for anything running inside AWS. Never put AWS SECRET ACCESS KEY in source code.

Pitfall: MFA on root but not on the daily IAM user.
You carefully hardware key the root user and then leave the IAM admin user unprotected. If those access keys leak, an attacker has AdministratorAccess. Fix: enable MFA on every identity that has elevated permissions. For the IAM user approach, you can enforce this with an IAM policy that denies all actions unless MFA is present in the session.

Terms used.
AWS Region: A named geographic cluster of AWS data centers (e.g., ). Resources and API calls are scoped per Region. Regions are independent; failure in one does not affect others.
Availability Zone (AZ): A physically separate data center (or cluster of data centers) within a Region, with independent power and networking. At least three per Region. Named like.
Edge location / Point of Presence (PoP): A smaller AWS facility in a major city used by CloudFront, Route 53, and Global Accelerator for content caching and low latency DNS. Not a full Region; no compute services.
Shared Responsibility Model: AWS's contract with customers dividing security duties. AWS secures of the cloud (physical infrastructure, hypervisor, managed service hardware). Customers secure in the cloud (OS, apps, data, IAM policies, network config).
Root user: The identity tied to the AWS account email address. Omnipotent, no policy can restrict it. Should be used only for account level administrative tasks, never for daily work, and always protected by MFA.
IAM (Identity and Access Management): AWS's service for managing who can do what. Provides users, roles, policies, and groups. Enforces least privilege access control.
IAM user: A long lived identity with a username/password and optional access keys. AWS's current guidance recommends using roles/federation for human access instead, but IAM users remain common in single person or legacy setups.
IAM role: An identity with no permanent credentials. Assumed by a principal (person, service, EC2 instance) to receive temporary credentials. The correct model for granting AWS access.
IAM Identity Center: AWS's managed SSO service (formerly AWS SSO) for human federated access to multiple accounts. The recommended approach for teams and organizations.
MFA (Multi Factor Authentication): A second proof of identity beyond password. AWS supports TOTP authenticator apps, FIDO2 hardware security keys, and synced passkeys. Hardware FIDO2 keys are AWS's strongly preferred option.
Access keys: A key ID + secret key pair used to authenticate programmatic API calls (CLI, SDK). Long lived and should be treated like a password. Not appropriate for workloads running inside AWS, use roles instead.
Management Console: The browser based GUI at console.aws.amazon.com. A web application that makes API calls on your behalf and renders responses as a UI.
AWS CLI: A command line tool (aws) that makes signed HTTPS calls to AWS API endpoints. The same API calls as the Console, but scriptable.
AWS SDK: A language native library (boto3 for Python, aws sdk for JS/TS, etc.) that wraps AWS API calls. Same endpoints as CLI and Console.
SigV4 (Signature Version 4): AWS's request signing protocol. Every API call is signed with your credentials using SigV4, which proves identity and prevents tampering.
Free Tier: A set of per service usage limits that AWS offers at no charge, split into always free, 12 months free, and short term trial categories.
CloudWatch: AWS's metrics, logs, alarms, and dashboards service. Billing alarms are a CloudWatch alarm on the metric namespace.
SNS (Simple Notification Service): A pub/sub messaging service. CloudWatch alarms send notifications to SNS topics, which fan out to email subscribers, Lambda functions, etc.
AWS Health Dashboard: Two part dashboard: public Service Health (health.aws.amazon.com) showing platform wide status, and your personal Account Health showing events affecting your specific resources.: The AWS EC2 API action that lists Regions and their opt in status. Used here as a proof that Console, CLI, and SDK all hit the same API.

Going deeper.

Immediate practice:
Read the AWS Shared Responsibility Model official page, it includes service level diagrams that clarify how responsibility shifts for EC2 vs RDS vs S3.
Read Security best practices in IAM, the canonical AWS guidance for credential hygiene.
Explore the AWS Global Infrastructure map and note the Regions relevant to your work.

Recommended next reads:
AWS Well Architected Framework, Security Pillar (free whitepaper): shared responsibility in the context of the five pillars.
AWS CLI Getting Started guide: how to configure profiles, assume roles from the CLI, and output formatting.
boto3 Quickstart: credential chain resolution (how boto3 picks up credentials from env, config file, instance metadata in that order).

What to watch for in rung 2:
Rung 1 established that you interact with AWS through API calls scoped to a Region. Rung 2, The Three Primitives: Compute, Storage, and a Network to Put Them In, introduces the irreducible building blocks you will actually deploy inside those Regions. The moment you launch your first EC2 instance, everything from this rung becomes load bearing: which Region it lives in, which IAM identity has permission to launch it, whether your billing alarm will catch the cost if you forget to stop it. The "every action is an API call" and "security is your responsibility in the cloud" mental models apply to every resource from here forward.


Part 6. Compute Storage Networking Primitives.

The Three Primitives: Compute, Storage, and a Network to Put Them In.
The irreducible building blocks: Every AWS workload is ultimately a box, a disk, a bucket, and a network, learn these and you have the foundation for every service on the platform.

Tier: Novice Lesson handle: Stand up a public web server serving a file from S3, then prove that the instance store is wiped on stop while the EBS volume survives.

Intuition.

Imagine you are setting up a small office from scratch. Before any software, any database, any workflow, you need three physical things: a computer to run code on, somewhere to store files, and a network so that machine can talk to the outside world. Everything else is built on top of those three.

AWS is the same. Strip away the 200 plus services and you find three irreducible categories:
Compute, a virtual machine that runs your code (EC2)
Storage, somewhere durable for bytes to live (EBS for the disk attached to that machine, S3 for files that live independently of any machine, EFS for a shared file system)
Networking, the wiring that connects your machine to itself, to other machines, and to the internet (VPC, subnets, route tables, gateways, security groups)

The lesson ending artifact asks you to wire all three together: a VPC provides the office floor plan, EC2 is the computer on the floor, EBS is the local hard drive, and S3 is the shared filing cabinet in the cloud. When you can do that, and explain what happens to each storage layer when the machine stops, you own the foundation.

One important mindset shift before going further: in AWS, every operation is an API call. When you click "Launch Instance" in the console, you are sending a RunInstances API call to the EC2 control plane in a specific Region. When that instance starts, it is talking to EBS storage APIs, and its network interface card is a software abstraction managed by VPC APIs. Nothing here is physical hardware you can touch. That means every behavior, every limit, every quirk is programmable and auditable, which is the core promise of the cloud and the reason the rest of this curriculum exists.

What's Actually Happening.

EC2: Elastic Compute Cloud.

An EC2 instance is a virtual machine running on AWS managed physical hardware. You never see the host; you interact only with the virtualized surface.

AMIs (Amazon Machine Images) are the templates. An AMI specifies the operating system, the initial root volume contents, and optionally pre installed software. When you launch an instance you are telling EC2: "stamp a new VM from this template, on this instance type, in this subnet." AMIs are Region scoped, to use the same image in another Region you must copy it there.

Instance families organize the hardware underneath. In 2026, EC2 spans over 850 configurations. The families that matter most early:

The naming convention follows a pattern. So m7g.large is the M family, 7th generation, Graviton processor (AWS's own ARM chip), large size. The g suffix consistently means Graviton; i means Intel; a means AMD. Graviton4 (used in 8th generation instances) and Intel Xeon 6 (Granite Rapids) are the current top generation processors as of 2026, delivering roughly 30% better price performance than their predecessors.

Key pairs are RSA or ED25519 keypairs used for SSH access. AWS stores the public key; you keep the private key. You assign a key pair at launch. Lose the private key and you cannot SSH in, period. For production systems, most teams use AWS Systems Manager Session Manager (SSM) instead, which requires no open port 22 at all and logs every session. But understanding key pairs is important because the mental model, public key on the server, private key on the client, is fundamental to cloud access patterns.

Storage: Block, Object, and File.

AWS offers three fundamentally different storage models. They are not interchangeable; confusing them leads to real outages and unnecessary cost.

EBS, Elastic Block Store (block storage).

EBS volumes are network attached block devices. Think of them as a USB drive that lives in the AWS network rather than in the machine's chassis. They are attached to exactly one EC2 instance at a time (with the exception of multi attach io2 volumes used for specialized clustered workloads). They persist independently of the instance, if you stop or terminate the instance, the EBS volume survives unless you explicitly told it not to.

Current EBS volume types:
gp3, The default for most workloads. As of late 2025 updates: baseline 3,000 IOPS and 125 MiB/s throughput, provisionable up to 80,000 IOPS and 2,000 MiB/s, max size 64 TiB. IOPS and throughput can be scaled independently of volume size, this was the key improvement over gp2, where IOPS were locked to 3 IOPS/GB.
io2 Block Express, For mission critical transactional databases requiring consistent low latency at high IOPS (up to 256,000 IOPS). Carries a 99.999% durability SLA (five nines of durability), one step above gp3.
st1, Throughput optimized HDD. Sequential big data workloads, log processing. Cheaper per GB but high latency for random access. Cannot be used as a boot volume.
sc1, Cold HDD. Cheapest storage, for data accessed less than once per day.

gp3 is the right default. Use io2 when you can articulate exactly why you need more IOPS than gp3 can deliver.

EBS volumes live within a single Availability Zone. If you want your data in another AZ, you create a snapshot (stored in S3 internally) and restore from it in the target AZ.

Instance Store, Ephemeral block storage.

Some EC2 instance types (the I family most prominently, and some M and C types) ship with NVMe SSDs that are physically attached to the host machine. This is the instance store. It is blindingly fast, sub 100 microsecond latency because there is no network hop. But it is ephemeral: when the instance stops, hibernates, or terminates, the data is gone. Not soft deleted, gone. The hardware is returned to the fleet.

Instance store survives a reboot (the OS restarts but the instance keeps its host assignment). It does not survive a stop/start (the instance moves to a different physical host).

Only a reboot keeps instance store data, stop, start, and terminate all reassign the host and wipe it, while the EBS volume rides along untouched through every one of these transitions.

The lesson artifact is designed to make you feel this distinction viscerally: you will write a file to instance store, stop the instance, start it back up, and find the file gone, while the file you wrote to EBS remains intact.

Valid uses for instance store: shuffle space for Spark, temp sort buffers for databases, Redis cache that you can rebuild from a backing store. Invalid use: anything you care about keeping.

S3, Simple Storage Service (object storage).

S3 is not a filesystem. It is a flat key value store where the keys look like paths  and the values are opaque blobs of bytes. There are no directories, the slashes in key names are cosmetic. You cannot rename an object in place; you copy it to a new key and delete the old one. There is no partial write: an object either exists fully or it does not.

What S3 offers in exchange is extraordinary scale and durability:
11 nines of durability (99.999999999%), AWS achieves this by storing objects redundantly across a minimum of three Availability Zones for Standard class. To put it in concrete terms: if you store ten million objects, you expect to lose one object every 10,000 years.
Near infinite capacity, no pre provisioning, no capacity planning, no quotas on total storage.
Independent of any EC2 instance, your instance can die and your S3 data is completely unaffected.

S3 storage classes trade cost for retrieval speed and availability SLA:

S3 Intelligent Tiering automatically moves objects between Standard and IA tiers based on access patterns, a pragmatic choice when access frequency is unpredictable.

The key S3 concepts to internalize:
Bucket: a named container for objects, globally unique across all of AWS (the namespace is shared). Buckets are associated with a Region.
Key: the full "path" of the object within the bucket., is the key.
Versioning: when enabled, S3 retains every version of every object. Deletes create delete markers instead of actually deleting. This is your first line of defense against accidental deletion.
Bucket policies vs IAM policies: both can grant or deny access to S3 objects. Bucket policies are resource based (attached to the bucket). IAM policies are identity based (attached to users, roles). Both must allow an action for cross account access to succeed. We explore the evaluation engine in depth in Rung 8.
Pre signed URLs: a time limited URL that carries an HMAC signature. Anyone with the URL can perform the specified action (GET, PUT) without having AWS credentials. Used constantly for letting users upload files or download private objects without making the bucket public.

A word on eventual consistency that used to bite beginners: as of December 2020, S3 offers strong read after write consistency for all operations (PUTs, DELETEs, and list operations) in all Regions. An object you just wrote is immediately visible to any subsequent GET. The old eventual consistency caveats you may encounter in older blog posts and Stack Overflow answers are obsolete.

EFS, Elastic File System (file storage).

EFS is a managed NFS (Network File System) file system that can be mounted simultaneously by multiple EC2 instances. It scales automatically with usage, spans multiple AZs within a Region, and presents a standard POSIX filesystem interface. It costs more per GB than EBS but eliminates the "which instance owns this disk" coordination problem. It is the right choice for shared content repositories, CMS media stores, machine learning training data shared across a fleet, and containerized workloads where multiple containers need to read and write a common set of files.

For this lesson, EFS is introduced but not exercised in the hands on, it shows up more naturally in the scaling and containers rungs ahead.

VPC: Your Private Network.

Every EC2 instance, every RDS database, every Lambda function that needs network isolation lives inside a VPC. A VPC is a software defined private network that you own within a Region. It is logically isolated from every other AWS customer's VPC and from the public internet, until you explicitly punch holes in it.

CIDR block: When you create a VPC you assign it a private IP range in CIDR notation (e.g., ). This gives you 65,536 IP addresses to slice up. RFC 1918 ranges (, ) are the conventional choices because they do not conflict with public internet addresses.

Subnets: A subnet is a slice of your VPC's CIDR block, scoped to a single Availability Zone. carved out of your gives 256 addresses in one AZ. You typically create at least one public subnet and one private subnet per AZ you care about. The AZ pinning is important: an EC2 instance launched in can only attach an EBS volume also in.

Public vs private subnets: The distinction is not a tag or a flag, it is a routing decision. A subnet is public if its route table contains a default route  pointing to an Internet Gateway. A subnet is private if its default route points to a NAT Gateway (or has no default route at all). Instances in a public subnet can receive inbound traffic from the internet (if their security group allows it). Instances in a private subnet can initiate outbound connections through the NAT Gateway, but no inbound traffic can reach them from the internet.

Public vs. private is decided entirely by where the subnet's default route points, nothing else about the subnet configuration matters.

Internet Gateway (IGW): A horizontally scaled, redundant AWS managed component that you attach to your VPC. It provides the target for the public subnet's default route. There is no capacity to provision, no bandwidth limit, no single point of failure. One IGW per VPC.

NAT Gateway: A managed NAT service that lives in a public subnet and has an Elastic IP. Private subnet instances route outbound internet traffic through it. It is not free, you pay per hour and per GB of data processed. A NAT Gateway is AZ scoped; for true AZ independence you deploy one per AZ. (A NAT Instance is the DIY alternative, an EC2 instance configured as a NAT, but it is fragile and no longer recommended for production.)

Route Tables: Every subnet has an associated route table. A route table is just a list of destination CIDR ranges and their targets (local, an IGW, a NAT Gateway, a Transit Gateway, etc.). The local route is always present and handles traffic within the VPC. You add a entry to make a subnet public. Multiple subnets can share a route table; each subnet can have exactly one route table.

Security Groups: Stateful, instance level firewalls. You define inbound and outbound rules by protocol, port range, and source/destination (CIDR or another security group ID). "Stateful" means: if you allow an inbound connection on port 80, the response traffic is automatically allowed outbound without an explicit rule. Security groups are the primary traffic control mechanism in practice. They default to denying all inbound and allowing all outbound, you only add allow rules, never deny rules.

NACLs (Network Access Control Lists): Stateless, subnet level firewalls. Unlike security groups, NACLs evaluate inbound and outbound rules independently (no connection tracking). Rules are numbered and processed in ascending order; the first match wins. Because they are stateless, if you allow inbound TCP on port 80 you must also explicitly allow outbound on the ephemeral port range (1024, 65535) for the response traffic. In practice, most teams leave NACLs at their default (allow all) and rely on security groups. NACLs are most useful when you need an explicit subnet wide DENY rule, something security groups cannot express, or when you need a backstop layer of defense between subnets.

The mental model for security groups vs NACLs: security groups are like the lock on your front door (applies to the specific instance, stateful), NACLs are like the security checkpoint at the building entrance (applies to everyone in the subnet, stateless).

Elastic IP (EIP): A static public IPv4 address that you allocate to your account and associate with an instance or a NAT Gateway. Without an EIP, a public IP assigned to an instance changes every time the instance stops and starts. EIPs are free while in use; AWS charges if you hold one that is not attached to a running instance (to discourage address hoarding).

Default VPC: Every AWS account comes with a default VPC in every Region. It has a public subnet in every AZ, an Internet Gateway already attached, and a default security group. It is a convenience for getting started quickly. For anything production grade, create a purpose built VPC. The default VPC is fine for this lesson.

The Workflow (copy this).

This procedure creates a VPC with a public subnet, launches an EC2 web server, serves a file from S3, and then proves the instance store vs EBS durability distinction. Follow the steps in order. Approximate time: 60, 90 minutes.

Step 1, Create your VPC and public subnet.

Step 2, Create a security group.

Step 3, Create an S3 bucket and upload a file.

Step 4, Launch the EC2 instance.

Step 5, SSH in and serve the web page.

Now open in your browser. You should see your HTML file.

Step 6, Write to instance store and EBS, then prove durability.

Not all instance types have instance store. If your t3.micro has no instance store, there are two options: (a) launch an additional instance of type m5d.large or c5d.large which includes NVMe instance store, or (b) observe the concept by writing to (which is on the root EBS volume) and a separate attached EBS volume.

If you have an instance store (e.g., m5d.large):

Stop the instance (not reboot, stop) in the EC2 console. Wait for it to fully stop.

Start the instance again. Wait for 2/2 status checks.

SSH back in (the public IP may have changed, grab the new one from the console):

The instance store was wiped when the VM was reassigned to a different physical host. The EBS volume survived because it lives on the network, not on the host.

Step 7, Clean up to avoid ongoing charges.

Produce the Artifact.

The proof artifact for this rung is a screenshot (or terminal output) showing all four of the following:
returning the content of your S3 hosted index.html, proving compute, storage, and networking are wired together.
(or equivalent) before stop, file exists.
after stop/start, file is gone.
after stop/start, file still exists.

If you are working through this curriculum in a team, share the four terminal screenshots and narrate what each one proves. If you are working alone, write a two paragraph summary explaining the observation and why it matters for production system design.

Pitfalls.

Pitfall 1: Hardcoding AWS credentials into user data or on the instance

The most common beginner mistake when connecting EC2 to S3 is running on the instance and pasting in an access key and secret. Those credentials now live in on the instance, and if anyone gets shell access they have your keys. The fix is what you did in Step 4: attach an IAM role to the instance. The EC2 instance metadata service (IMDS) dispenses temporary credentials automatically and rotates them. No credentials to leak.

Pitfall 2: Confusing stop with reboot, and trusting instance store after a reboot

Stop/start migrates the instance to a new physical host. Reboot keeps it on the same host. Instance store survives a reboot but not a stop. Relying on instance store for anything important because "I only ever reboot, never stop" is a ticking clock, Auto Scaling, spot interruptions, and host maintenance events all trigger stop/start events without warning.

Pitfall 3: Subnet is public on paper but instances cannot reach the internet

The two most common causes: (a) the route table was not associated with the subnet, the subnet got the main route table, which has no IGW route; (b) auto assign public IPv4 was not enabled and the instance launched with only a private IP. Check: does the instance have a public IP? Does the subnet's route table have?

Pitfall 4: Security group blocks port 80 but you are testing from a browser that upgrades to HTTPS

Modern browsers auto upgrade to. If you only opened port 80, the browser redirect to 443 fails. Test with (note the explicit ) to avoid this. Alternatively, open both ports 80 and 443 in your security group and install a cert, but for a learning environment, curl with is sufficient.

Pitfall 5: S3 bucket name collision

S3 bucket names are globally unique across all AWS customers in a partition. is taken. test is taken. is taken. Append your account ID, a random suffix, or your domain name. The creation will fail immediately with a clear error if the name is taken, this is not a subtle failure.

Pitfall 6: Assuming gp2 when you should be using gp3

Some older documentation, CloudFormation templates, and tutorials still default to gp2. When creating EBS volumes today, default to gp3. It is cheaper per GB and allows you to independently tune IOPS and throughput without paying for more storage capacity. The only reason to use gp2 is if you have an existing volume you have not migrated.

Pitfall 7: Forgetting that EBS volumes are AZ local

You cannot attach an EBS volume in to an instance in. This surprises engineers coming from SAN environments. To move data between AZs, take an EBS snapshot (which lands in S3 and is Region wide), then restore it in the target AZ. Automated snapshots and cross Region copy are how you accomplish cross AZ and cross Region EBS data movement.

Pitfall 8: Leaving resources running after the lesson

An m5d.large instance costs real money per hour. An unattached EIP costs money. S3 buckets do not cost anything just sitting there, but the data in them does. The clean up step is not optional, treat it as part of the lesson to build the habit.

Terms Used.
EC2 (Elastic Compute Cloud), AWS's virtual machine service. An EC2 instance is a running VM; you choose the instance type, AMI, and network placement.
AMI (Amazon Machine Image), A snapshot template containing an OS, launch permissions, and block device mappings. The blueprint for an EC2 instance.
Instance family, A grouping of instance types with a shared performance characteristic (general purpose, compute optimized, memory optimized, etc.). Families have multiple generations (M5, M6, M7) and processor variants (Intel, AMD, Graviton).
Instance type, The specific configuration of CPU, memory, network bandwidth, and storage available to an EC2 instance (e.g., t3.micro, m7g.large).
Key pair, An RSA or ED25519 keypair used for SSH authentication. AWS stores the public key; you keep the private file.
EBS (Elastic Block Store), Network attached block storage for EC2. Persists independently of the instance lifecycle. Comes in SSD (gp3, io2) and HDD (st1, sc1) varieties.
gp3, The current default general purpose SSD EBS volume type. Decouples IOPS and throughput from volume size; baseline 3,000 IOPS and 125 MiB/s.
Instance store, NVMe SSDs physically attached to the EC2 host machine. Extremely fast, but ephemeral: data is lost on stop, termination, or host failure. Survives reboots.
Ephemeral, Temporary; does not survive the instance lifecycle beyond a reboot. Describes instance store storage.
S3 (Simple Storage Service), AWS's object storage. Stores arbitrary size blobs (objects) addressed by a globally unique bucket name plus a key string. 11 nines of durability.
Bucket, A named container for S3 objects. Globally unique across all AWS accounts. Associated with a specific Region.
Object key, The unique identifier for an object within an S3 bucket. Often looks like a path but is a flat string.
Storage class, An S3 tier that trades retrieval speed and availability SLA for cost (Standard, Standard IA, Glacier, etc.). All classes share the same 11 nines durability guarantee.
EFS (Elastic File System), A managed NFS file system that can be mounted by multiple EC2 instances simultaneously and scales automatically.
VPC (Virtual Private Cloud), A logically isolated software defined network you own within an AWS Region. All compute resources are launched into a VPC.
CIDR block, The IP address range assigned to a VPC or subnet, expressed in CIDR notation (e.g., ).
Subnet, A slice of the VPC CIDR range, scoped to a single Availability Zone. Can be public (routes to an IGW) or private (routes to a NAT Gateway or nothing).
Public subnet, A subnet whose route table contains a default route  pointing to an Internet Gateway, allowing instances to receive inbound internet traffic.
Private subnet, A subnet with no direct internet route. Instances can reach the internet via a NAT Gateway but cannot receive unsolicited inbound connections.
Internet Gateway (IGW), A fully managed, horizontally scaled gateway that connects a VPC to the public internet. One per VPC; no capacity to provision.
NAT Gateway, A managed network address translation service that allows private subnet instances to initiate outbound internet connections while blocking inbound.
Route table, A list of routing rules (destination CIDR becomes target) associated with one or more subnets. Determines where traffic is sent.
Security group, A stateful, instance level firewall. Rules are allow only (no explicit denies). Connection tracking means return traffic is automatically permitted.
NACL (Network Access Control List), A stateless, subnet level firewall. Rules are numbered, processed in order, and support both allow and deny. Requires explicit rules for both request and response traffic.
Elastic IP (EIP), A static public IPv4 address you can allocate to your account and associate with an EC2 instance or NAT Gateway.
Pre signed URL, A time limited URL with an embedded HMAC signature that grants the holder permission to perform a specific S3 operation (GET or PUT) without AWS credentials.
IAM role (on EC2), An identity attached to an EC2 instance that the instance metadata service uses to vend temporary credentials. The correct way to grant EC2 access to other AWS services.
IMDS (Instance Metadata Service), An HTTP endpoint  accessible only from within an EC2 instance that returns instance metadata and temporary role credentials.

Going Deeper.

Practice variations on the artifact:
Serve a different file per S3 prefix, and add a path based rule in Apache that proxies requests directly to an S3 pre signed URL. This previews the CDN and origin patterns you will encounter with CloudFront.
Launch a second instance in a private subnet. Confirm it cannot be reached from the internet but can reach S3 via a NAT Gateway (you will need to create one). Observe the cost: the NAT Gateway charges per GB of data processed.
Create an additional EBS volume (not the root volume), attach it to your instance, format and mount it, write data to it, detach it, re attach it to a different instance in the same AZ, and confirm the data is still there. This cements that EBS volumes are independent objects, not bound to a single instance.

Dig into the documentation:
AWS docs: Amazon EC2 instance types, scroll through all families; look for the "instance store volumes" column.
AWS docs: Amazon EBS volume types, understand gp3's independent IOPS/throughput provisioning.
AWS docs: Amazon S3 storage classes, read the comparison table and understand what the minimum storage duration charge means.
AWS docs: How Amazon VPC works, the canonical routing walkthrough.
AWS docs: Security groups for your VPC vs Network ACLs, read both reference pages side by side.

Bridge to Rung 3:

You can now place resources in a network and give them storage. But the question of who is allowed to talk to those resources, not at the network layer, but at the AWS API layer, is unanswered. Rung 3 introduces IAM: the system that authenticates every API call and evaluates whether the caller is authorized. The IAM role you attached to your EC2 instance in Step 4 was your first encounter with it. Rung 3 explains what that role actually is, how the temporary credentials it vends are evaluated against S3's bucket policy, and why roles over access keys is not just a recommendation but the only sensible model at scale.


Part 7. Iam Policies And Identity.

IAM Done Correctly: Identities, Policies, and Least Privilege.
Identity is the perimeter: in the cloud, a stolen credential is a stolen castle key, IAM roles and temporary credentials are how you stop handing keys out.

Tier: Novice Lesson handle: Replace a hardcoded access key with an IAM role, attach an instance profile to an EC2 instance that grants read only access to exactly one S3 bucket via a scoped resource ARN, then confirm it cannot touch any other bucket.

Intuition.

Imagine you run a secure office building. Early days, you give every contractor a copy of the master key. It is fast, it works, and it feels fine, until a contractor loses their lanyard in a taxi. Now you have no idea which doors have been compromised, and rekeying the whole building is expensive. So you switch to a visitor badge system: a contractor shows up, the front desk issues them a badge that works only on the rooms they need, and only for the hours they are in the building. When the shift ends, the badge expires. A lost badge is annoying, not catastrophic.

AWS IAM access keys are master keys. IAM roles with STS temporary credentials are visitor badges.

The mental shift is this: you do not give your EC2 instance (or Lambda, or container) a permanent identity. Instead, you tell AWS "this workload is allowed to assume this role," and AWS vends a short lived credential automatically. The credential expires. It rotates. Your code never sees a secret at all.

That is the whole lesson. Everything below is just spelling it out precisely.

What's actually happening.

The cast of characters.

IAM Users are human operated identities with a permanent username and optional long term credentials: a password (for the Console) and/or access keys (for the API/CLI). AWS still has them, but the guidance is increasingly clear: users are for humans, and even human access is better handled through identity federation (your company's SSO provider becomes an IAM role) than via native IAM users. Never create IAM users for application code.

IAM Groups are collections of users that share a set of permissions. They are a convenience for human administration, you add a new engineer to the "developers" group and they inherit the group's policies. Groups cannot be assumed by services; they have no role in programmatic access.

IAM Roles are identities with no permanent credentials. A role has a trust policy (who is allowed to assume it) and one or more permission policies (what the assumed identity can do). When a principal assumes a role, AWS STS issues a set of temporary credentials: an access key ID, a secret access key, and a session token. All three are required together; the session token is the proof that this is a temporary credential. The credentials expire, from 15 minutes to 12 hours depending on how the role is configured.

STS (Security Token Service) is the under the hood API that issues temporary credentials. The two calls you will see most often are AssumeRole (a principal requests temporary access to a different role) and the implicit call that happens when an EC2 instance retrieves credentials from the Instance Metadata Service.

The Principal is the entity that is making a request. In a policy, Principal names who the policy applies to. In a trust policy attached to a role, the Principal element specifies who is allowed to assume the role. A principal can be an AWS account, an IAM user, another IAM role, or an AWS service like ec2.amazonaws.com.

The anatomy of a JSON policy.

Every IAM policy is a JSON document. Every document has a Version (always, this is the policy language version, not a date you update) and a Statement array. Each statement has the following elements:
Effect, either or. By default everything is denied; you write Allow statements to open things up. Explicit Deny statements cannot be overridden by any Allow.
Action, the AWS API operation(s) this statement covers, written as. Wildcards are valid, but using them is almost always wrong in production. Note the action applies to the bucket itself while applies to objects inside it, which is why you need two separate ARNs in the Resource block.
Resource, the ARN(s) of the specific AWS resource(s) this statement covers. means all resources, which is a red flag unless the service has no resource level granularity (e.g., on a specific role ARN is best practice; some older actions require ).
Condition, optional key value block that further constrains when the statement fires. You can require MFA, restrict to a source IP range, require that requests come from a specific VPC endpoint, or enforce encryption. Conditions are powerful and frequently underused.
Sid, optional Statement ID. Just a human readable label; use it generously.

Everything is denied unless an Allow says otherwise, and one explicit Deny beats any number of Allows.

The Principal element is present in resource based policies and trust policies, but not in identity based policies. If you put Principal in a policy you attach to a role or user, the policy will fail validation.

Identity based vs resource based policies.

Identity based policies are attached to an IAM identity, a user, group, or role. They define what that identity can do. The identity making the request is implicit; you do not name it.

Resource based policies are attached to the resource itself, most famously the S3 bucket policy, but also SQS queue policies, KMS key policies, Lambda resource policies, and others. They name a Principal (who is allowed) and specify what that principal can do. They can grant access to principals in other AWS accounts, which identity based policies alone cannot do.

For the scenario in this lesson, you only need an identity based policy on the role. The S3 bucket needs no bucket policy at all as long as the EC2 instance's role has permission and the bucket is not intentionally public.

How the EC2 instance gets the credentials: the Instance Metadata Service.

When you attach an IAM role to an EC2 instance via an instance profile, AWS places temporary credentials at a well known local address inside the instance. This address (169.254.169.254) is a link local address, reachable only from inside the instance, it is not on the internet.

The AWS CLI and all AWS SDKs check this address automatically as part of their credential provider chain. Your application code does not need to retrieve or pass credentials; just instantiate an S3 client normally and the SDK handles the rest.

IMDSv1 vs IMDSv2. The original metadata service (v1) responded to a plain HTTP GET with no authentication, any process on the instance (or any server side request forgery that could reach it from the internet) could pull credentials. IMDSv2 adds a session token: you first make a PUT request to get a token, then include that token as a header in subsequent GET requests. As of mid 2024, newly launched EC2 instance types require IMDSv2 by default. You should enforce IMDSv2 on all instances by setting in the instance metadata options. The SDKs support IMDSv2 transparently.

Your code never sees or handles a secret, the SDK fetches short lived, auto rotating credentials from IMDS on every request cycle.

Instance profiles.

An instance profile is the container object that holds an IAM role and allows it to be attached to EC2. The confusion: in the Console, when you create a role for EC2, an instance profile with the same name is created automatically and invisibly. In CloudFormation or the CLI, you must create them as distinct resources. Every EC2 instance can have at most one instance profile (and therefore one role) attached. If you need multiple permission sets, consolidate them into one role.

Why access keys are the number one leaked credential.

Long lived access keys (the AWS ACCESS KEY ID / AWS SECRET ACCESS KEY pair) are a secret that exists outside AWS. Once generated, they must be stored somewhere: an environment variable, a config file, a CI/CD secret. Every one of those storage locations is a potential exposure point. The GitHub secret scanning team has documented thousands of real AWS key leaks per week. When a key leaks:
The attacker has all the permissions of that user or key, indefinitely, until the key is manually rotated or deactivated.
Finding the key in logs after the fact is hard.
You usually do not know when the exposure started.

Temporary credentials from STS, by contrast, expire on their own. A leaked session token is still bad, but the blast radius is bounded by the TTL and the scope of the role.

The workflow (copy this).

This procedure replaces a hypothetical hardcoded key with a role backed instance profile and verifies the scope is correct. All AWS CLI commands assume your local machine already has credentials (e.g., via AWS SSO or your own IAM user) with sufficient permissions to manage IAM and EC2.

Step 1, Identify (and remove) the hardcoded key

If your EC2 instance is currently running code that was given AWS ACCESS KEY ID / AWS SECRET ACCESS KEY in an environment variable, a config file, or baked into AMI user data: find it and delete it. You will replace it with nothing, the SDK will find credentials on its own via the metadata service.

Step 2, Create the permission policy

Create a file called:

Replace with the exact bucket name. Do not use as the resource.

Step 3, Create the role with a trust policy

Create a file called:

This says: only the EC2 service is allowed to assume this role. No human, no Lambda, no other account, just EC2.

Step 4, Attach the permission policy to the role

Step 5, Create an instance profile and add the role to it

In the Console this happens automatically. From the CLI, do it explicitly:

Step 6, Attach the instance profile to your EC2 instance

If the instance is already running:

If launching a new instance, use the flag in.

Step 7, Enable IMDSv2 on the instance

Step 8, Verify from inside the instance

SSH in and confirm:

The second command failing with AccessDenied is the proof that scope is working. An policy would let you list any bucket; a scoped ARN stops you at the boundary you drew.

Produce the artifact.

The deliverable for this rung is a screenshot or terminal output showing three things side by side:
The contents of your, demonstrating the scoped ARN.
succeeding from inside the EC2 instance.
returning.

If you want to go further, add a Condition element to the policy that restricts access to requests made via a specific VPC endpoint:

This means even if the credentials leaked outside the VPC, they could not call S3, the condition would always fail.

Pitfalls.

Pitfall 1: Using out of habit.
This is the single most common mistake when writing a first IAM policy. A wildcard resource grants the action against everything in your account (and for some actions, across accounts). Always ask: "Do I actually need this action against every resource?" The answer is almost always no. Scope to the specific ARN.

Fix: For S3, remember that ListBucket targets the bucket ARN and GetObject targets the objects ARN (with at the end). They are different. Both need to be listed explicitly.

Pitfall 2: Forgetting the trust policy.
Creating an IAM policy and attaching it to a role is not enough. If the trust policy does not name the right principal, nothing can assume the role, and the EC2 instance will behave as though it has no credentials at all. The SDK will silently fail over to other credential sources (environment variables, ), which may hide the problem.

Fix: Always check and inspect the AssumeRolePolicyDocument to confirm it says.

Pitfall 3: Confusing the role with the instance profile.
In the Console, AWS auto creates a matching instance profile when you create an EC2 role and presents it as one step. In the CLI or CloudFormation, the instance profile is a separate resource. Forgetting to create it or add the role to it results in failing with a "NoSuchEntity" error.

Fix: In CloudFormation, explicitly declare both and, and reference the role in the instance profile's Roles property.

Pitfall 4: vs.
lists the objects inside a named bucket. lists the bucket names in your account. They sound similar. If you grant only, the command will return AccessDenied even though you can read objects, because listing is a separate permission.

Fix: For a read only "the app needs to read files from a bucket" use case, grant (objects ARN) and (bucket ARN) together.

Pitfall 5: Leaving IMDSv1 enabled.
SSRF (server side request forgery) vulnerabilities in application code have been used to exfiltrate AWS credentials via the metadata service. IMDSv1 requires only a plain GET to, no authentication. A vulnerable HTTP client in your app can be weaponized by an attacker to fetch those credentials.

Fix: Set at launch, or enforce it account wide via a Service Control Policy that denies launching instances without. The AWS SDKs (v2+) and CLI support IMDSv2 automatically.

Pitfall 6: Thinking "least privilege" is a one time setup.
Permissions tend to accumulate. A developer adds to unblock themselves during a debug session and never removes it. IAM Access Analyzer, AWS Config rules, and the IAM console's "Last accessed" column all give you data on which permissions have never been used. That data is actionable.

Fix: Periodically audit roles with AWS IAM Access Analyzer and generate a least privilege policy from actual CloudTrail activity. The Console can generate a policy suggestion based on 90 days of observed usage.

Pitfall 7: Storing credentials in the AMI or user data.
EC2 user data is visible to anyone who can describe the instance. AMI metadata is persisted and shared if you share or copy the AMI. Both are common accidental credential baking locations.

Fix: No credentials belong in user data or baked into an AMI. If a bootstrap script needs to pull a secret (like a database password), it should call AWS Secrets Manager or SSM Parameter Store using the instance's role, not with a static key.

Terms used.
IAM (Identity and Access Management), The AWS service that controls who (users, roles, services) can do what (actions) to which resources, and under what conditions.
IAM User, A persistent identity with a name, password, and optional long term access keys. Appropriate only for humans who cannot federate through SSO.
IAM Group, A named collection of IAM users that share attached policies. Groups cannot be used by services or assumed programmatically.
IAM Role, An identity with no permanent credentials. Assumed by a principal (a service, a user, another account) to obtain temporary credentials via STS. The correct identity primitive for all non human access.
Trust Policy, A resource based policy attached to an IAM role that specifies who is allowed to call on it. The Principal in a trust policy can be a service, user, role, or account.
Permission Policy, A policy attached to an identity (user, group, or role) that defines what API actions the identity can perform and against which resources.
STS (Security Token Service), The AWS service that issues temporary credentials. Called implicitly when EC2 retrieves credentials from IMDS, and explicitly when you call AssumeRole.
Temporary Credentials, A three part credential set (access key ID, secret access key, session token) with a built in expiration time. Issued by STS. Cannot be used without the session token.
Instance Profile, A container object that holds exactly one IAM role and allows it to be associated with an EC2 instance. In the Console, created automatically when you create an EC2 role; in CLI/CloudFormation, a distinct resource.
IMDS (Instance Metadata Service), A link local HTTP endpoint inside every EC2 instance at. Serves instance metadata including temporary IAM role credentials. IMDSv2 adds a session token for security.
IMDSv2, The current and recommended version of IMDS. Requires a pre flight PUT request to obtain a session token before metadata can be retrieved. Mitigates SSRF based credential theft.
ARN (Amazon Resource Name), A globally unique identifier for any AWS resource, in the form. Used in policy Resource fields to scope permissions precisely.
Least Privilege, The principle of granting only the minimum permissions necessary for a task, scoped to the minimum resources, for the minimum duration.
Identity based policy, A policy attached to an IAM identity. Defines what actions that identity can take. No Principal element.
Resource based policy, A policy attached to a resource (e.g., an S3 bucket policy). Names a Principal (who is allowed) and defines what that principal can do. Can grant cross account access.
Condition, An optional element in a policy statement that restricts when the statement applies, using context keys (source IP, VPC, MFA presence, request time, etc.).
Access Key, A long lived API credential consisting of an Access Key ID and Secret Access Key. Associated with an IAM user. The primary source of credential leaks; avoid for all non human use cases.
IAM Access Analyzer, An AWS service that identifies resources shared with external principals and can generate least privilege policy suggestions based on observed CloudTrail activity.

Going deeper.

IAM policy simulator, Before attaching a policy to a role in production, test it with the IAM Policy Simulator in the Console. It evaluates a simulated request against all applicable policies and tells you Allow or Deny with the reason. Essential for debugging "why is this still denied?"

Permissions boundaries, An advanced IAM feature that sets the maximum permissions an identity based policy can grant to a role. Used primarily to delegate IAM administration safely: you can let a developer create roles, but a permissions boundary ensures no role they create can exceed a ceiling you define. This is a rung 8 topic, but worth knowing exists.

IAM Access Analyzer policy generation, In the Console, navigate to a role's "Generate policy" option. It examines up to 90 days of CloudTrail events and produces a least privilege policy based on what the role actually called. Run this quarterly on your production roles.

AWS Organizations Service Control Policies (SCPs), Organization wide guardrails that cap what any identity in a member account can do, regardless of what IAM policies say. An SCP Deny is the highest precedence deny in the policy evaluation chain. Covered in rung 8.

Cross account role assumption, The ExternalId condition key in a trust policy prevents the "confused deputy" problem: when a third party (SaaS vendor, partner) assumes a role in your account, requiring them to pass a secret ExternalId you both share prevents a compromised vendor from pivoting into other customers' accounts. A two line Condition block in the trust policy is all it takes.

What to read:
AWS documentation: IAM Identities (users, user groups, and roles), the canonical reference.
AWS documentation: Policies and permissions in IAM, the full grammar of the JSON policy language.
AWS Security Blog: Techniques for writing least privilege IAM policies, real world examples.

Bridge to rung 4: The next lesson covers managed databases and stateful services, RDS, DynamoDB, Aurora. Every database connection in AWS passes through IAM in some form: RDS IAM authentication lets you skip password management entirely for database users, and DynamoDB fine grained access control lets you scope a policy to individual table items. The role and policy mechanics you learned here carry forward directly, same JSON grammar, same ARN scoping, just applied to database resources instead of S3.


Part 8. Managed Databases And State.

Stateful Services: Managed Databases and Where State Lives.
The hardest problem in distributed systems: choosing where durable state lives, and accepting the tradeoffs that come with the answer.

Tier: Intermediate Lesson handle: Run an RDS instance in Multi AZ mode, connect an app from a private subnet, take a manual snapshot, then trigger a failover and observe the DNS endpoint swing to the standby without changing the connection string.

Intuition.

Everything up to this point has been stateless. EC2 instances boot from AMIs, die, and get replaced. S3 objects are immutable blobs. IAM roles are ephemeral tokens. None of that requires you to care about where a byte lives after it was written.

Databases break that contract. When a row is committed to a database, it must survive power failures, network partitions, disk corruption, and availability zone outages, and your application must be able to find it again on the exact same terms it left it. That is a fundamentally different engineering problem than deploying a web server.

The best analogy is safe deposit boxes at a bank. A stateless compute workload is like a teller, you can add more tellers, route customers to any of them, and fire one without losing anything. The database is the vault. You cannot "scale out" the vault by nailing another box to the wall; you have to design the vault architecture deliberately, because a bad decision made on day one (the wrong engine, a poorly chosen partition key, a single AZ deployment) is expensive or impossible to undo after data is inside it.

AWS gives you several vaults to choose from:
RDS, the managed equivalent of running a familiar relational engine (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server) yourself, but without touching the OS.
Aurora, AWS's cloud native relational engine, wire compatible with MySQL and PostgreSQL but rebuilt from scratch around a distributed storage layer.
DynamoDB, a fully managed key value and document store that trades schema flexibility and SQL for boundless horizontal scale and single digit millisecond latency at any size.
ElastiCache, a managed in memory cache (Valkey, Redis OSS, or Memcached) that sits in front of your database to absorb reads.

Each vault has a different lock, a different backup process, and a different fire rating. This lesson is about learning to read the label before you choose.

Takeaway: engine choice is a decision tree driven by access pattern and scale needs, not preference, DynamoDB for key based scale, Aurora for HA and read heavy relational, RDS for everything else (including Oracle/SQL Server).

What's Actually Happening.

RDS: A Managed Engine on Your Behalf.

When you launch an RDS instance, AWS provisions an EC2 like host, installs the database engine you chose, configures storage backed by EBS (Elastic Block Store), and takes responsibility for patching, minor version upgrades, automated backups, and monitoring metrics. You never SSH into the host; you interact with the endpoint DNS name RDS gives you, and AWS manages everything underneath.

Storage is provisioned separately from compute. You choose an instance class (the CPU/RAM shape) and a storage volume (size and IOPS). General Purpose SSD (gp3) is the default and suits most workloads; Provisioned IOPS SSD (io1/io2) is for latency sensitive OLTP. Storage can be auto scaled upward (never downward automatically), and you can change instance class with a restart.

Supported engines as of 2026: PostgreSQL, MySQL, MariaDB, Oracle, SQL Server. Each engine runs its own version line with its own minor version cadence. RDS manages the OS and engine but not the schema or queries, that is still your job.

Read replicas are asynchronous copies of the primary. They accept read traffic from a separate endpoint, reducing read pressure on the primary. They are not failover targets for standard RDS Multi AZ; they are read scaling tools.

Aurora: A Different Vault Design.

Aurora looks like MySQL or PostgreSQL to your application, the wire protocol is identical, but the internals are entirely different.

The distributed storage layer is the key innovation. Aurora does not write to an EBS volume on a single instance. Instead, it writes across six storage nodes spread across three Availability Zones simultaneously. A write is acknowledged once four of the six nodes confirm it (a quorum). This means Aurora can tolerate losing an entire AZ, plus one additional node, without data loss. The storage layer self heals: if a node fails, the quorum promotes a replacement automatically.

Takeaway: Aurora survives losing a whole AZ plus one more node because every write needs only 4 of 6 cross AZ copies to commit.

The practical consequences:
Replication lag for Aurora read replicas is typically under 10 milliseconds, compared to seconds on RDS because replicas share the same underlying storage layer, they don't ship binlogs across the network, they just replay storage operations from the shared log.
Storage auto scales in 10 GB increments automatically, up to 128 TiB. You never provision storage size for Aurora.
Aurora Serverless v2 allows compute to scale in fine grained Aurora Capacity Units (ACUs), meaning the database scales up and down in response to actual load within seconds, useful for variable workloads. Serverless v1 had a cold start problem; v2 largely eliminated it.
pgvector is supported on Aurora PostgreSQL, enabling vector similarity search alongside relational data, increasingly useful for LLM adjacent applications.

When should you choose Aurora over RDS?
Multi AZ is a hard requirement and you want zero operational storage management: Aurora.
You need more than five read replicas (Aurora supports up to 15): Aurora.
You are migrating an existing vanilla PostgreSQL or MySQL app and want zero code changes with no particular scale requirements: standard RDS is fine and slightly cheaper at low traffic.
You need Oracle or SQL Server: RDS only, Aurora does not support them.

DynamoDB: Access Patterns First, Schema Never.

DynamoDB is not a relational database. There is no SQL, no joins, no schema enforced at write time. It is a managed key value and document store that scales horizontally without you doing anything.

The data model in one sentence: every item in a table must have a partition key, and optionally a sort key. That is the entire required structure.

How partitioning works: DynamoDB hashes your partition key and routes each item to one of many internal partitions. Each partition handles a fixed throughput budget: approximately 3,000 Read Capacity Units (RCUs) and 1,000 Write Capacity Units (WCUs) per second. If all your writes land on the same partition key value, you hit that ceiling instantly, this is the "hot partition" problem and it is DynamoDB's most common failure mode.

Access patterns must be decided up front. Unlike a relational database where you can add an index later to support a new query, DynamoDB's physical layout is determined by the partition key you chose at table creation. You cannot change it after the table exists without migrating all data to a new table. This forces a discipline that experienced DynamoDB practitioners call "access pattern driven design": list every query your application will ever need to run, then design the table (keys, Global Secondary Indexes, sort key patterns) to serve all of them efficiently.

Global Secondary Indexes (GSIs) let you query by attributes other than the primary key. A GSI is essentially a separate projection of the table with its own partition key. They are eventually consistent by default.

On Demand vs Provisioned capacity:
Provisioned: you set RCU/WCU targets and pay for reserved capacity. Auto scaling can adjust these targets, but it is not instantaneous. Best for predictable workloads.
On Demand: DynamoDB handles any traffic and you pay per request. More expensive per unit at sustained load, but no capacity planning. Best for spiky or unpredictable workloads.

When DynamoDB is the right choice:
Very high throughput at any scale, with simple access patterns (look up by ID, look up by user, look up a session token).
Serverless architectures where you want zero DB infrastructure.
Session stores, leaderboards, IoT event streams, shopping carts.

When DynamoDB is the wrong choice:
Ad hoc queries (you need to filter by arbitrary combinations of fields, that requires scanning the whole table or GSIs for each pattern).
Complex joins across entities.
Strong consistency with complex transactions across many items (DynamoDB has transactions, but they are limited and expensive).
When your team does not yet know their access patterns, the "figure it out with SQL first" argument is real.

Multi AZ: The Failover Mechanism.

Multi AZ is an RDS feature (not to be confused with Aurora's built in multi AZ storage). When you enable Multi AZ on an RDS instance, AWS provisions a synchronous standby replica in a different Availability Zone. Every write committed to the primary is synchronously replicated to the standby before the write is acknowledged to the application. This means zero data loss on failover, the standby is always at the same transaction position as the primary.

The standby is not readable. It exists solely for failover. It is not an endpoint you point read traffic at. This is the key difference from a read replica.

How failover works:
RDS detects that the primary is unhealthy (failed health check, OS failure, AZ network disruption, or you manually trigger a failover via the console/CLI).
RDS promotes the standby to primary.
RDS updates the CNAME record of the DB instance's DNS endpoint to point at the new primary. The TTL on this record is set to 5 seconds to allow fast propagation.
Your application, which has always connected to the DNS endpoint, never a hard coded IP, re resolves the name and connects to the new primary.

Takeaway: the app never changes its connection string, RDS swings the DNS CNAME to the promoted standby, so failover is transparent as long as the app re resolves DNS instead of caching an IP.

Total failover time is typically 60, 120 seconds for a Multi AZ DB instance and around 35 seconds for a Multi AZ DB cluster (a newer option with two readable standby instances). The 35 second figure for the cluster variant comes from the fact that one of the standbys is already in the same AZ as a replica, reducing promotion latency.

Critical application side requirement: your application must not cache the IP address of the DNS endpoint. If your JDBC connection pool or ORM resolves the hostname once at startup and caches the IP, it will keep sending traffic to the dead instance after failover. The fix is to set socketTimeout and connectTimeout appropriately, and ensure your connection pool retries DNS resolution on reconnect. Java applications are particularly susceptible because the JVM's default DNS cache TTL can be indefinite; set it to 60 seconds or less in production.

Multi AZ DB Cluster (the newer variant).

In late 2022, AWS introduced a second Multi AZ option for RDS: the Multi AZ DB cluster, which provisions one primary and two readable standby instances across three AZs. This reduces failover time to roughly 35 seconds and allows the standbys to serve reads. It is available for MySQL and PostgreSQL. Choose it for new deployments where you want faster failover and want to offload read traffic without Aurora's pricing.

RDS Proxy: Smoothing the Reconnect Storm.

After a failover, every application instance simultaneously tries to reconnect to the new primary, creating a reconnect storm that can overwhelm the database. RDS Proxy sits between your application and RDS and maintains a warm connection pool. During failover, the Proxy absorbs the connection storm: it queues incoming application requests and replays them against the new primary once it is healthy, reducing failover impact to a few seconds from the application's perspective. RDS Proxy is particularly useful for Lambda functions, which open and close connections on every invocation, and which can exhaust a database's connection limit rapidly.

Backups, Snapshots, and Point in Time Recovery.

RDS supports two distinct backup mechanisms, and understanding the difference matters operationally.

Automated backups:
Taken once per day during a configurable backup window.
Retained for 1, 35 days (you configure the retention period; the default is 7 days for new instances).
Enable point in time recovery (PITR): you can restore to any second within the retention window. RDS does this by replaying transaction logs (binary logs for MySQL, WAL for PostgreSQL) against the most recent automated snapshot.
The LatestRestorableTime is typically within 5 minutes of the current time.
Restoring always creates a new DB instance, you cannot restore in place. You point your application at the new endpoint after validating the restored data.

Manual snapshots:
Taken on demand, at any time.
Persist indefinitely (until you delete them), even after the source instance is deleted.
You can copy snapshots across regions and accounts, this is the standard pattern for cross region disaster recovery of relational state.
Snapshots are stored in S3 (managed by RDS, not visible in your own S3 bucket) and billed at S3 storage rates.

A note on RDS and automated backup configuration in 2026: As of February 2026, AWS added the ability to configure backup retention and backup windows directly at snapshot restore time, giving you more flexibility when restoring to different environments with different retention requirements.

DynamoDB backups:
On demand backups: full table snapshots you trigger manually. Do not consume table throughput.
Point in time recovery: enables continuous backups with 35 day retention. You can restore to any second in that window. Enabled per table, off by default, turn it on for production tables.
Restoring DynamoDB PITR creates a new table, like RDS.

ElastiCache: The Cache in Front of the Vault.

ElastiCache is not a database, it is a cache that reduces the read pressure on your database. The mental model is simple: the first time a query runs, your application fetches the result from the database and writes it to the cache with a TTL. Subsequent requests for the same data are served from memory in sub millisecond time without touching the database.

As of 2026, ElastiCache supports three engines:
Valkey, an open source, Redis compatible key value store maintained by the Linux Foundation and the now recommended engine for new deployments. ElastiCache for Valkey is priced 20% lower than Redis OSS on node based deployments and 33% lower on Serverless.
Redis OSS, the original ElastiCache engine, fully supported but no longer the recommended default for new workloads.
Memcached, simple, multi threaded, no persistence, horizontal sharding. Use it when you need pure caching with no data structures beyond strings.

Deployment modes:
Serverless: you create a cache in under a minute and pay per request and data stored. No capacity planning, scales automatically. Starting cost around $6/month.
Node based clusters: you provision instance types. Better for predictable, high throughput workloads where you want deterministic performance.

Caching patterns:
Cache aside (lazy loading): application checks cache first; on miss, fetches from DB and populates cache. Stale data is possible until TTL expires.
Write through: application writes to cache and DB together. Data is always fresh but adds write latency.
Session store: use ElastiCache to store user session state so that any application instance can serve any user, a key enabler of horizontal auto scaling.

Important: ElastiCache is not a replacement for a database. It holds data in memory and does not provide the durability guarantees of RDS or DynamoDB. Always treat the cache as a performance layer, not a source of truth.

The CAP Tradeoffs You Are Implicitly Accepting.

Every choice in this lesson involves picking a position on the CAP triangle (Consistency, Availability, Partition tolerance, you can have at most two):

Staff level architects do not stumble into these tradeoffs accidentally. They state them explicitly in design documents and choose them deliberately.

The Workflow (Copy This).

This walkthrough provisions a PostgreSQL RDS instance in Multi AZ, connects to it from a private subnet, takes a manual snapshot, triggers a failover, and confirms the DNS endpoint swings to the standby.

Prerequisites: a VPC with at least two private subnets in different AZs, a bastion host or SSM enabled EC2 instance in one of those subnets, and the AWS CLI configured with sufficient IAM permissions.

Step 1, Create a DB Subnet Group.

A DB subnet group tells RDS which subnets it may place instances in. You need at least two subnets in different AZs for Multi AZ to be possible.

Step 2, Create a Security Group for the DB.

Allow inbound PostgreSQL (port 5432) only from the security group attached to your application instances. Never open the DB to.

Step 3, Launch the RDS Instance in Multi AZ Mode.

Save the master password somewhere safe (Secrets Manager is the right answer, see the Pitfalls section). The instance will take 5, 10 minutes to become available.

Step 4, Retrieve the Endpoint.

You will see output like:

This DNS name is your stable connection string. It will survive failovers.

Step 5, Connect from the Private Subnet.

From your bastion or SSM session into an EC2 instance in the private subnet:

Run a trivial query to confirm connectivity:

Write down the IP address returned by inet server addr. After failover, this will change.

Step 6, Take a Manual Snapshot.

Wait for it to complete:

Step 7, Trigger a Failover.

The flag is what triggers the promotion of the standby. Without it, this is an ordinary reboot on the primary.

Step 8, Observe the DNS Swing.

While the failover is in progress, run this loop from your bastion. Watch the IP change:

You will see the IP address change once, from the old primary's AZ to the standby's AZ. The DNS name stays the same. Your application connection string stays the same. The physical machine behind it changed.

Once the instance is back in available state:

Reconnect via psql and run again. The IP is different. The endpoint is the same. That is Multi AZ in action.

Step 9, Clean Up.

Snapshot and subnet group persist until you delete them explicitly.

Produce the Artifact.

The deliverable for this rung is a written database design decision record (DDR) for a hypothetical e commerce application. Fill in each section honestly.

A correct answer for this exercise uses at least two different AWS data stores (the full text search requirement alone should force a choice), explicitly states the consistency model, and sets RPO/RTO targets that align with the backup retention period.

Pitfalls.

Storing DB credentials as plaintext environment variables.

Problem: Hard coded credentials in application config or files are frequently leaked through source control, container image layers, or CloudWatch logs.
Fix: Store the master password in AWS Secrets Manager at creation time. RDS can rotate the secret automatically. Grant your application's IAM role on the specific secret ARN. The application fetches credentials at runtime and caches them with a short TTL. Never store a DB password in an environment variable you set manually.

Assuming the standby is a read replica.

Problem: "I have Multi AZ, so I'll point my reporting queries at the standby."
Fix: The standby in a standard RDS Multi AZ instance is not accessible. It is a hot warm spare. Read replicas are a separate construct with a separate endpoint. If you need readable standbys, use a Multi AZ DB cluster or Aurora.

Caching the RDS IP address in the application.

Problem: The application resolves the RDS endpoint at startup and caches the IP. After failover, the cached IP still points to the old primary (which is now the standby or is unhealthy). The application cannot reconnect.
Fix: Always connect to the DNS hostname, never the IP. Set the JVM DNS cache TTL to 60 seconds or less ( in java.security). Configure connection pool retry logic. Use RDS Proxy to absorb the reconnect storm for Lambda or high concurrency workloads.

DynamoDB hot partitions from low cardinality partition keys.

Problem: Using status (values: PENDING, SHIPPED, DELIVERED) as a partition key. Every write lands on one of three partitions. When order volume spikes, you throttle.
Fix: Use a high cardinality key (order id as a UUID is ideal). If you need to query by status, create a GSI with status as the partition key and add write sharding to the main table (e.g., append a random shard suffix: ). This is uncomfortable but necessary.

Designing DynamoDB tables relationally.

Problem: Creating one table per entity (users, orders, products) and trying to join them in the application. This works at small scale and becomes a performance disaster at volume.
Fix: Consider single table design for DynamoDB. Entities of different types coexist in the same table with a PK/SK composite key scheme that encodes entity type and relationship. This requires reading resources like the AWS Prescriptive Guidance on DynamoDB data modeling. The discipline is real and takes practice.

Skipping automated backups or setting retention to 1 day.

Problem: The default backup retention on some paths is 0 days (automated backups disabled), or teams set 1 day to save storage costs.
Fix: For any production database, set retention to at least 7 days. Enable DynamoDB PITR explicitly, it is off by default. The cost of 35 day backup storage is nearly always smaller than the cost of the incident where you need it and don't have it.

Confusing RDS Multi AZ with read scaling.

Problem: Teams enable Multi AZ expecting their read performance to improve. It does not.
Fix: Multi AZ is purely a high availability feature. The standby does not serve reads. To scale reads, add read replicas (separate endpoint) or place ElastiCache in front of your primary. These are orthogonal features that can be combined.

Not setting.

Problem: Someone runs or the wrong Terraform destroy and the primary database disappears.
Fix: Enable DeletionProtection on every production instance. Attempting to delete a protected instance fails. You must explicitly disable protection first, which adds a speed bump to accidental deletions. This is one of the cheapest guard rails available.

ElastiCache as source of truth.

Problem: The application writes to ElastiCache only, treating it as the durable store. A cache node failure loses data.
Fix: ElastiCache (even with persistence enabled on Redis) is not a database. Data may be evicted under memory pressure. Always treat the relational or DynamoDB store as the authoritative source. The cache is a performance layer in front of truth, not truth itself.

Terms Used.
RDS (Relational Database Service): AWS's managed service for running traditional relational engines (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server) without managing the underlying host OS.
Aurora: AWS's cloud native relational engine, MySQL and PostgreSQL compatible, backed by a distributed storage layer that writes six copies across three AZs and auto scales storage.
Aurora Serverless v2: Aurora compute that scales in fine grained Aurora Capacity Units (ACUs) automatically in response to load, with no cold start penalty.
DynamoDB: AWS's fully managed key value and document database. Scales horizontally without any infrastructure configuration. Requires access pattern driven design.
Partition key: The attribute that DynamoDB hashes to determine which internal partition stores an item. Must be chosen for high cardinality to avoid hot partitions.
Sort key: An optional second dimension of a DynamoDB primary key. Items with the same partition key are stored together, sorted by the sort key, enabling range queries within a partition.
GSI (Global Secondary Index): A DynamoDB projection of a table using a different partition key. Allows queries against attributes other than the primary key. Eventually consistent by default.
Hot partition: A DynamoDB anti pattern where many requests concentrate on a single partition key value, throttling at the per partition throughput limit (3,000 RCU / 1,000 WCU per second).
Multi AZ: An RDS feature that maintains a synchronous standby replica in a second AZ. On failure, RDS promotes the standby and updates the DNS CNAME. Zero data loss (RPO = 0), brief downtime ( 60, 120s for instance, 35s for cluster).
Multi AZ DB cluster: A newer RDS option with one primary and two readable standbys across three AZs. Faster failover ( 35s) and readable standbys, available for MySQL and PostgreSQL.
Read replica: An asynchronous copy of an RDS primary, accessible via a separate read endpoint. Used to offload read traffic, not for failover. Replication lag is typically seconds for RDS, sub 10ms for Aurora.
PITR (Point in Time Recovery): The ability to restore a database to any second within the backup retention window by replaying transaction logs against the last snapshot.
Automated backup: Daily RDS snapshot taken during a backup window, enabling PITR. Retained for 1, 35 days. Deleted when the instance is deleted (unless you promote them to manual snapshots first).
Manual snapshot: An on demand snapshot that persists until explicitly deleted, independent of instance lifecycle. Used for pre change checkpoints, cross region DR, and account migrations.
RPO (Recovery Point Objective): The maximum acceptable age of data at the time of recovery. Multi AZ + automated backups = RPO of 5 minutes (last restorable time). Multi AZ with synchronous standby = RPO of 0.
RTO (Recovery Time Objective): The maximum acceptable time to restore service. Multi AZ failover gives RTO of 35, 120 seconds. Restoring from a snapshot gives RTO of 15, 30 minutes or more depending on database size.
ElastiCache: AWS's managed in memory cache service. Supports Valkey (recommended for new deployments), Redis OSS, and Memcached. Used as a read aside cache in front of relational or DynamoDB databases.
Valkey: An open source, Redis compatible key value store stewarded by the Linux Foundation. As of 2026, it is the recommended ElastiCache engine for new deployments, priced lower than Redis OSS.
RDS Proxy: A managed connection pooler that sits between your application and RDS. Multiplexes application connections into a smaller number of DB connections, reduces reconnect storms during failover, and integrates with Secrets Manager.
DB Subnet Group: An RDS construct that specifies which VPC subnets RDS may place instances in. Must span at least two AZs to enable Multi AZ.
CAP theorem: A theoretical framework stating that a distributed data store can guarantee at most two of: Consistency (every read sees the latest write), Availability (every request receives a response), and Partition tolerance (the system continues operating during network partitions).
Deletion protection: An RDS and Aurora flag that prevents an instance from being deleted until protection is explicitly disabled. A free guard rail against accidental data loss.

Going Deeper.

Immediate practice:
Complete the DDR artifact above for a real service you have built or are building. The exercise of listing every access pattern before choosing an engine is the entire point.
Read the AWS DynamoDB Developer Guide on partition key design, the section on write sharding is the conceptual unlock for high throughput DynamoDB.
Run the Multi AZ failover workflow above in a personal AWS account and measure the actual time between the call and the first successful reconnect.

Deepen on Aurora: The Aurora FAQ explains the quorum write mechanism in plain language. Understanding why Aurora can survive losing an entire AZ informs your resilience reasoning for the later rungs.

Deepen on DynamoDB single table design: Alex DeBrie's The DynamoDB Book is the canonical resource. The AWS Prescriptive Guidance on DynamoDB data modeling is free and thorough.

Bridge to rung 5: You now have durable state. The next challenge is what happens to the system around that state when load spikes or a service fails. Rung 5 introduces serverless compute (Lambda), queues (SQS), and event driven glue (SNS, EventBridge), the architectural patterns that let the stateful core you just built absorb traffic bursts gracefully, and where at least once delivery and idempotency become the central engineering problems.


Part 9. Decoupling Serverless And Events.

Decoupling: Serverless, Queues, and Event Driven Glue.
The blast radius principle: when a downstream service fails or slows down, a decoupled system absorbs the shock, the queue backs up, not the user facing call stack.

Tier: Intermediate Lesson handle: Build an async pipeline with no servers, API Gateway becomes producer Lambda becomes SQS becomes consumer Lambda becomes dead letter queue, then prove downstream failure backs up the queue instead of dropping work.

Intuition.

Think about a busy restaurant kitchen. When the front of house takes an order, it doesn't stand next to the grill waiting for the food to cook. The server writes the ticket, slaps it on the rail, and goes back to the dining room. The kitchen processes tickets at its own pace. If the kitchen gets slammed and backs up, the dining room keeps taking orders, the tickets stack up on the rail. If the kitchen burns a dish, the ticket doesn't vanish; it stays there for a retry. The two parts of the operation are decoupled: they communicate through a shared, durable medium, and neither side's failure immediately destroys the other's ability to function.

That rail is SQS. The server is your producer Lambda. The kitchen is your consumer Lambda. API Gateway is the host stand that takes the initial guest request.

Without decoupling, your architecture looks like this: a caller makes an HTTP request, your service does all the work synchronously, and the caller waits. If downstream processing is slow (writing to a database, calling a third party API, generating a report), the HTTP connection stays open. If the downstream service is down, the request fails. If traffic spikes tenfold, your service either falls over or you've had to provision for peak load at all times. Every one of those problems is a coupling problem.

Decoupling replaces that synchronous chain with an asynchronous pipeline. The caller gets an immediate acknowledgment ("I received your request"), and the work happens separately, at the pace the system can handle, with automatic retries and a safety net for messages that keep failing.

This rung introduces the AWS primitives that make decoupling practical: Lambda (code that runs in response to events, with no servers to manage), SQS (durable message queues), SNS (broadcast fan out), EventBridge (content based event routing), and the API Gateway surface that ties them together for HTTP facing workloads.

The caller gets its 202 the instant the message hits SQS, everything downstream, success or failure, happens outside the request path.

What's Actually Happening.

Lambda: The Execution Model.

Lambda is not a server. It is an execution environment that AWS manages on your behalf. You give Lambda a function, a zip file or container image containing code and a handler entrypoint, and it runs that code in response to events: an HTTP request, a message on a queue, a file uploaded to S3, a scheduled cron expression, or a direct invocation.

The key concepts:

Execution environment lifecycle. When Lambda receives an invocation and no warm environment is available, it provisions a new micro VM, downloads your code, runs the language runtime initialization (the part outside your handler), and then calls your handler. This is a cold start. Subsequent invocations that reuse the same environment skip initialization and only pay for handler execution, this is a warm invocation. Cold starts add latency ranging from tens of milliseconds (small Node.js or Python functions) to several seconds (large JVM functions). Cold start initialization time has been billed at execution rates since August 2025, which has real cost implications for Java and C workloads.

Concurrency model. Lambda is inherently concurrent, each simultaneous invocation gets its own execution environment. Your account has a default soft limit of 1,000 concurrent executions per region across all functions. This is the single most important Lambda quota to understand. Hitting it doesn't cause errors immediately; Lambda throttles new invocations with a 429 TooManyRequests response. You can request a limit increase. You can also set reserved concurrency on a function (guaranteeing it gets up to N environments) and provisioned concurrency (which pre warms environments to eliminate cold starts entirely for latency sensitive paths).

Invocation modes. Lambda can be invoked three ways:
Synchronous: the caller waits for the response. API Gateway uses this by default. You get the return value back in the HTTP response.
Asynchronous: Lambda places the event in an internal queue and immediately returns 202 to the caller. A separate internal poller processes it. Built in retry behavior: Lambda retries async invocations up to twice on failure, then optionally routes failures to a dead letter queue or a Lambda Destination.
Polling / Event source mapping: Lambda polls a source (SQS, Kinesis, DynamoDB Streams, Kafka) on your behalf, batches records, and invokes your function. This is the mechanism for SQS triggered Lambda.

Execution role. Every Lambda function assumes an IAM role at invocation time. This is the function's identity: it controls what AWS APIs the function can call. A function that reads from S3 and writes to DynamoDB needs a role with those permissions and nothing more. Getting this wrong is the most common Lambda security mistake (too broad roles, often AdministratorAccess because "it worked in dev").

SQS: Durable Queuing.

SQS is a fully managed message queue. Producers write messages; consumers read them. The critical mechanics:

Visibility timeout. When a consumer reads a message, SQS hides it from other consumers for the visibility timeout duration (default 30 seconds, maximum 12 hours). The consumer is expected to process the message and delete it before the timeout expires. If it fails to delete, because the consumer crashed, threw an exception, or ran out of time, the message becomes visible again and another consumer can pick it up. This is the mechanism that makes SQS an at least once delivery system: the same message can be delivered multiple times. Set visibility timeout to roughly 6x your expected processing time. If your Lambda typically takes 10 seconds, set 60+ seconds.

Standard vs. FIFO queues. Standard SQS queues deliver messages at least once with best effort ordering. FIFO queues deliver messages exactly once within the deduplication window (5 minutes by default, configurable up to 12 hours) and in strict order within a message group. FIFO throughput is lower, up to 3,000 messages/second with batching, and FIFO queues cost more. Use FIFO only when ordering or exactly once semantics are a genuine business requirement, not as a default.

Dead letter queues (DLQ). A DLQ is just another SQS queue that receives messages that couldn't be processed successfully after a configured number of attempts. You configure a maxReceiveCount on your source queue; when a message's ReceiveCount exceeds that value, SQS moves it to the DLQ. The default is 10; a reasonable production value is 3, 5, depending on how deterministic your failure modes are. DLQs should be in the same account and region as the source queue. They are your primary diagnostic tool when messages fail silently.

A message loops between Available and InFlight until it's deleted or exhausts maxReceiveCount, at which point it's exiled to the DLQ.

Lambda event source mapping for SQS. When you add SQS as a trigger on a Lambda function, Lambda's internal poller long polls the queue and delivers batches to your function. Default batch size is 10 (maximum 10,000 for standard queues). Lambda starts with 5 concurrent pollers and scales up by up to 300 additional instances per minute, to a maximum of 1,000 concurrent batches by default. A newer provisioned mode for SQS event source mappings scales 3x faster and supports 16x higher concurrency for high throughput workloads. If the function returns an error for a batch, Lambda retries the entire batch (by default). Use Report Batch Item Failures to allow partial batch success: your function returns a list of specific message IDs that failed, and only those are retried rather than the entire batch.

SNS: Pub/Sub Fan Out.

SNS (Simple Notification Service) is a publish/subscribe message broker. A producer publishes to a topic; SNS delivers a copy of the message to every subscription. Subscriptions can be Lambda functions, SQS queues, HTTP endpoints, email addresses, SMS numbers, or mobile push endpoints. The key property: all subscribers receive the message nearly simultaneously, which makes SNS the right tool when one event needs to trigger multiple independent workflows.

SNS does not store messages for later retrieval. If a subscriber is unavailable when the message is published, the message is gone (unless you've put an SQS queue behind the SNS subscription, which is the standard fan out pattern: SNS topic becomes multiple SQS queues, each with their own consumer). SNS has no concept of at least once with retry in the queue sense, for durable delivery, you fan out to SQS.

EventBridge: Content Based Routing.

EventBridge is an event bus with routing rules. Events are JSON documents. You write rules that match events based on their content (field values, prefixes, numeric ranges, exists / checks) and route matching events to targets, Lambda functions, SQS queues, SNS topics, Step Functions state machines, other event buses, API destinations (external HTTPS endpoints), and more.

The default event bus receives events from AWS services automatically: EC2 state changes, S3 object creation, CodePipeline state changes, etc. You create custom event buses for your own application events. EventBridge also supports a Schema Registry that can auto discover event schemas from the bus traffic, generate code bindings, and enforce schema contracts between teams.

EventBridge vs. SNS vs. SQS, the mental model:
SQS: durable queue; one consumer processes each message; used for load leveling, async work, and retry/DLQ patterns.
SNS: dumb broadcast; multiple subscribers get the same message simultaneously; used for fan out where you need real time multi consumer delivery.
EventBridge: smart router; content aware rules; used when the event schema determines which downstream service handles it, or when you want to decouple the routing logic from the producer entirely. EventBridge also integrates natively with third party SaaS event sources (Datadog, PagerDuty, Segment, etc.) and supports scheduled rules (replacing CloudWatch Events, which it absorbed).

Pick EventBridge when routing depends on content, SNS when many consumers need the same event at once, and SQS when one consumer needs durable, load leveled delivery.

API Gateway: The HTTP Front Door.

API Gateway is AWS's managed API proxy service. It accepts HTTP requests, applies authentication (IAM sigv4, Cognito JWT, Lambda authorizers), validates request shapes, and routes calls to backends, Lambda, HTTP endpoints, other AWS services directly. For the serverless pattern, the typical configuration is a Lambda proxy integration (aws proxy), where API Gateway forwards the entire request as a structured event to a Lambda function and returns whatever the Lambda returns as the HTTP response.

The important constraint for this lesson: API Gateway's lambda proxy integration is synchronous by default. The client waits for Lambda to return a response, with a maximum integration timeout of 29 seconds. This is fine for your producer Lambda (which just validates the request and drops a message on SQS, a fast operation), but you cannot have API Gateway wait while a slow consumer does background work. The async decoupling is architectural: the producer Lambda returns quickly after writing to SQS, and the consumer Lambda runs independently.

Idempotency: The Non Optional Requirement.

SQS standard queues guarantee at least once delivery. This is not "mostly once." Under normal operation you will see exactly once delivery; under certain server side conditions (a storage node coming back online after a brief outage), you will receive the same message twice. This is not a bug; it is the documented contract.

Your consumer Lambda must be idempotent: running it twice with the same message produces the same final state as running it once. Approaches:
Track processed message IDs in a DynamoDB table with a conditional write (only proceed if the ID doesn't already exist). AWS's Lambda Powertools Idempotency utility automates this pattern using DynamoDB.
Use database upsert semantics rather than inserts where the record already existing is not an error.
Ensure the operation is naturally idempotent (setting a field to a specific value is idempotent; incrementing a counter is not).

FIFO queues with MessageDeduplicationId give you exactly once delivery within the 5 minute deduplication window, which eliminates the need for application level deduplication, but only within that window and only for exact ID duplicates. FIFO is not a substitute for idempotent application logic if messages can arrive with different IDs representing the same logical operation.

The Workflow (Copy This).

This walk through builds the complete pipeline in the AWS console, step by step. You will create: two Lambda functions (producer and consumer), one standard SQS queue, one dead letter queue, and an API Gateway HTTP API in front of the producer.

Prerequisites: an AWS account, a user or role with IAM write access and permission to create Lambda functions, SQS queues, and API Gateway resources. Do this in a non production account.

Step 1, Create the Dead Letter Queue.
Open the SQS console. Click Create queue.
Type: Standard. Name.
Leave all defaults. Click Create queue.
Copy the ARN from the queue details page. You will need it in Step 2.

Step 2, Create the Main Processing Queue.
In the SQS console, click Create queue again.
Type: Standard. Name.
Visibility timeout: set to seconds (we will simulate slow processing).
Scroll to Dead letter queue. Enable it. Paste the ARN of. Set to.
Click Create queue. Copy this queue's URL, you will pass it to the producer Lambda as an environment variable.

Step 3, Create the Consumer Lambda (First, so you have something to trigger).
Open the Lambda console. Click Create function. Author from scratch.
Name. Runtime: Python 3.12 (or Node.js 22, adjust the code below accordingly). Architecture: x86 64.
Under Permissions, click Change default execution role becomes Create a new role with basic Lambda permissions. Name it. You will modify this role in a moment.
Click Create function.
In the Code tab, replace the default code with:
Click Deploy.
Under Configuration becomes Permissions, click the role link to open IAM. Add an inline policy granting, and on the ARN. (You will add the SQS trigger next, which also needs this.)

Step 4, Add the SQS Trigger to the Consumer Lambda.
In the consumer Lambda's Function overview, click Add trigger.
Select SQS. Choose.
Batch size: (for this exercise, so failures are per message and clear).
Leave Report batch item failures unchecked for now (you'll see full batch retry behavior).
Click Add.

Step 5, Create the Producer Lambda.
Back in Lambda, click Create function. Author from scratch.
Name. Runtime: Python 3.12.
Create a new execution role named. You will attach SQS write access next.
Click Create function.
Under Configuration becomes Environment variables, add:
Key: QUEUE URL, Value: the URL of from Step 2.
Under Configuration becomes Permissions, click the role becomes add an inline policy granting on the ARN.
In the Code tab, replace the default code with:
Click Deploy.

Step 6, Wire Up API Gateway.
Open the API Gateway console. Click Create API.
Select HTTP API (simpler, lower latency, and cheaper than REST API for Lambda proxy use). Click Build.
Under Integrations, click Add integration. Choose Lambda. Select. Leave the default payload format version (2.0).
For routes, create.
Click through to create. Note the Invoke URL on the API overview page.

Step 7, Test the Happy Path.

Use curl or any HTTP client:

You should receive a 202 response immediately:

In CloudWatch Logs for, within a few seconds you should see the processing log line. The consumer's success or failure is invisible to the API caller, that's the point.

Step 8, Prove the DLQ Behavior.

The consumer has a 30% random failure rate. Send 20, 30 messages and then watch:

After a few minutes:
Open the SQS console. Note Messages in flight (being retried) and Messages available (waiting for a poller).
After 3 receive attempts per message, some messages should appear in. Open that queue and click Send and receive messages becomes Poll for messages to see the failed messages in the DLQ.
Open CloudWatch Logs for. You'll see the errors and Lambda retrying.

This is the core demonstration: the producer API call never errored. The API returned 202 for every request. Processing failures are fully isolated to the consumer + queue layer.

Produce the Artifact.

By the end of this exercise, you should be able to show:
The pipeline exists: API Gateway invoke URL becomes Lambda becomes SQS becomes Lambda becomes on repeated failures.
The async contract holds: the API always returns 202 even while the consumer is failing. Screenshot or capture the curl output showing 202 responses alongside CloudWatch consumer logs showing exceptions.
The DLQ captures poison messages: after running the batch of 25+ requests, the contains messages. Screenshot the SQS console showing messages in the DLQ.
Queue backup under simulated downstream failure: disable the consumer Lambda's SQS trigger (in the Lambda console, toggle the trigger to disabled). Send another 10 messages via the API. Check, the count climbs. Re enable the trigger; the consumer drains the backlog. The API caller was never affected.

A clean artifact includes a screenshot or CLI output of each of those four points, plus the IAM role policies for both Lambda functions (showing least privilege SQS access).

Pitfalls.

Visibility Timeout Too Short.

Symptom: the same message is processed multiple times by concurrent consumers, or a single consumer processes a message, crashes before deleting it, and the message is redelivered, causing duplicate side effects.

Fix: set visibility timeout to at least 6x your typical processing time. If your consumer Lambda times out at 30 seconds, set visibility timeout to at least 180 seconds. For the Lambda event source mapping specifically, Lambda sets the visibility timeout to 6x the function timeout automatically, but only if you haven't set a visibility timeout manually that's shorter. If you've manually set a short timeout, Lambda's auto adjustment won't go below it.

Lambda Function Timeout Shorter Than Batch Processing Time.

Symptom: Lambda times out processing a batch, the batch goes back to the queue, all messages in the batch are redelivered, and you see the same records processed over and over.

Fix: if you use batch sizes greater than 1, your Lambda timeout must be long enough to process a full batch in the worst case. Size your timeout conservatively. Consider reducing batch size if individual message processing time is variable.

Not Handling Partial Batch Failures.

Symptom: one message in a batch of 10 fails; Lambda throws an exception; all 10 messages are retried; the 9 that succeeded are now processed twice.

Fix: enable Report Batch Item Failures on the SQS trigger. Change your handler to catch per record exceptions and return a batchItemFailures list containing only the message IDs that actually failed. The 9 successful messages are deleted from the queue; only the 1 failure is retried.

Forgetting the Consumer Lambda Needs SQS Permissions in Its Execution Role.

Symptom: the SQS trigger is configured, but Lambda logs show AccessDenied and no messages are consumed. The SQS console shows messages backed up.

Fix: the consumer's execution role needs, and on the source queue ARN. The Lambda console's "Add trigger" wizard creates the trigger configuration but does not modify the execution role's permissions, you must add the IAM policy yourself.

Using raise / Throwing Exceptions for Expected No Ops.

Symptom: messages that are legitimately "no action needed" (e.g., an event that's a duplicate you've already processed) throw an exception, causing retries and eventually ending up in the DLQ.

Fix: distinguish between transient failures (worth retrying: database unreachable, downstream API 503) and permanent failures (not worth retrying: duplicate detected, malformed message you cannot parse). For permanent failures, log the issue and return successfully so the message is deleted from the queue. Reserve exceptions for retry worthy failures. For malformed messages you cannot parse, returning successfully is correct, the DLQ is for messages that fail processing repeatedly, not messages that are definitively invalid and should be discarded.

Concurrency Limit Exhaustion During Bursts.

Symptom: a traffic spike causes the consumer Lambda to saturate your account's 1,000 concurrent execution limit, throttling other functions in the same region. Messages back up in the queue.

Fix: set a reserved concurrency on your consumer Lambda to isolate its ceiling. This protects other functions from being starved, and it makes the trade off explicit: the queue backs up (which is fine, it's durable) rather than other functions being throttled (which may not be acceptable). Set the reserved concurrency to the maximum you want the consumer to use, not the maximum you expect it to need during normal operation.

Producer Lambda Timing Out Waiting for SQS send message.

Symptom: occasionally the API returns a 504 or the Lambda logs show a timeout error on sqs.send message.

Fix: SQS send message is a fast API call (single digit milliseconds in the same region under normal conditions). If it's timing out, check for VPC misconfiguration: a Lambda in a VPC without a VPC endpoint for SQS will route SQS calls through the internet. Add an SQS VPC interface endpoint, or ensure your Lambda has a route to the public endpoint via a NAT Gateway. Also verify the Lambda's execution role has.

SNS Fan Out Without a Queue Behind Each Subscriber.

Symptom: a downstream Lambda subscribed directly to SNS fails; the message is lost. SNS retries a small number of times with backoff and then gives up.

Fix: for durable fan out, subscribe SQS queues to the SNS topic, not Lambda functions directly. Then each SQS queue has a Lambda consumer with proper visibility timeout, retry, and DLQ behavior. This is the standard SNS becomes SQS becomes Lambda fan out pattern.

Terms Used.
Lambda execution environment: the isolated micro VM that runs a single concurrent invocation of a Lambda function; initialized on cold start, reused on warm invocations.
Cold start: the latency added when Lambda must initialize a new execution environment before running your handler; includes downloading code, starting the runtime, and running initialization code outside the handler.
Warm invocation: a Lambda invocation that reuses an already initialized execution environment; no cold start penalty.
Provisioned concurrency: a Lambda feature that pre initializes a fixed number of execution environments, eliminating cold starts for those instances; incurs an hourly cost independent of invocations.
Reserved concurrency: a per function ceiling on simultaneous executions; prevents a function from starving others but also prevents it from scaling past the limit.
Synchronous invocation: a Lambda invocation mode where the caller waits for the function to return; used by API Gateway and direct RequestResponse calls.
Asynchronous invocation: a Lambda invocation mode where Lambda queues the event internally and immediately returns 202 to the caller; the function runs in the background.
Event source mapping: a Lambda resource that polls a source (SQS, Kinesis, DynamoDB Streams) and invokes the function with batches of records.
SQS (Simple Queue Service): AWS's managed message queue; producers write messages, consumers read and delete them; guarantees at least once delivery on standard queues.
Visibility timeout: the period during which SQS hides a received message from other consumers, giving the receiver time to process and delete it; if not deleted before expiry, the message becomes visible again for redelivery.
Dead letter queue (DLQ): a separate SQS queue that receives messages that have exceeded the maxReceiveCount on the source queue; used for diagnosing and handling poison messages.
maxReceiveCount: the number of times SQS will deliver a message before moving it to the DLQ; configurable per queue.
Batch item failure reporting: a Lambda SQS trigger feature where the function returns the specific message IDs that failed, allowing only those messages to be retried rather than the entire batch.
At least once delivery: the delivery guarantee of standard SQS queues, every message is delivered one or more times; the "or more" requires consumers to be idempotent.
Idempotency: the property of an operation that produces the same result whether run once or many times; required for any consumer of an at least once delivery system.
SNS (Simple Notification Service): a pub/sub messaging service where a message published to a topic is delivered to all subscribers simultaneously; no durability/retry on the subscriber side without a backing SQS queue.
SNS topic: the named channel to which producers publish; subscribers register against a topic.
SNS subscription: a registered delivery endpoint for a topic (SQS queue, Lambda function, email, SMS, HTTP endpoint).
Fan out pattern: the architecture of publishing once to SNS and having multiple SQS queues (each with a Lambda consumer) receive a copy independently and durably.
EventBridge: AWS's event bus service; routes JSON events to targets based on content matching rules; integrates with AWS services, custom applications, and third party SaaS providers.
EventBridge rule: a matching expression evaluated against incoming events; events that match are forwarded to one or more targets.
EventBridge Schema Registry: a component that auto discovers and stores schemas for events flowing through an event bus; can generate code bindings for producers and consumers.
API Gateway HTTP API: a lightweight, low latency API proxy; cheaper and faster than REST API for Lambda proxy use cases; maximum integration timeout of 29 seconds.
Lambda proxy integration (aws proxy): an API Gateway integration type that forwards the entire HTTP request as a structured Lambda event and returns the Lambda function's return value as the HTTP response.
Load leveling: the architectural benefit of a queue between producer and consumer: traffic bursts fill the queue, and the consumer processes at a steady rate rather than being overwhelmed.
Blast radius reduction: the benefit of decoupling where a consumer failure affects only the queue backlog, not the producer's availability or the caller's experience.
FIFO queue: an SQS queue variant that delivers messages in strict order within a message group and exactly once within a 5 minute deduplication window; lower throughput and higher cost than standard queues.
MessageDeduplicationId: an ID attached to an SQS FIFO message used to detect and discard duplicates within the deduplication window.

Going Deeper.

On Lambda internals: The AWS Lambda team has published detailed documentation on the execution environment lifecycle, including the init, invoke, and shutdown phases. The distinction between init duration (billed) and restore duration (for SnapStart) is worth understanding if you operate Java workloads. Search the AWS Lambda developer guide for "execution environment."

On SQS patterns: The AWS re:Invent talk "Building event driven architectures on AWS" (available on YouTube) covers the SQS/SNS/EventBridge decision matrix in depth. The AWS Builder Center has a dedicated guide on resilient queue design with DLQs.

On idempotency: The AWS Lambda Powertools library (available for Python, Java, TypeScript, and.NET) provides a production ready idempotency decorator backed by DynamoDB. Using it correctly takes about 20 lines of configuration. This is the fastest path from "theoretically idempotent" to "provably idempotent."

On EventBridge vs. SQS/SNS: EventBridge's schema registry and third party SaaS integrations make it the default choice for new event driven architectures at many organizations, but SQS remains the right tool whenever durable queueing and backpressure are the primary concerns. The two are complementary: EventBridge for routing and SNS for fan out, both feeding SQS for durable consumption.

On Step Functions: for workflows that exceed Lambda's 15 minute execution limit, or that require complex branching, parallel execution, and human approval steps, AWS Step Functions is the natural successor. Step Functions can call Lambda, SQS, SNS, and EventBridge as integrated actions. The Express Workflow variant runs at higher throughput for short lived workflows; Standard Workflows provide durable execution history for long running orchestrations.

The bridge to rung 6: You now have a pipeline that accepts and processes work asynchronously. Rung 6 asks: what happens when that pipeline is serving real users at scale, and what happens when an Availability Zone goes down? Load balancers and Auto Scaling Groups are the elastic, self healing capacity layer that sits in front of (and around) the services you have just learned to decouple. The techniques there build directly on your understanding of how a queue absorbs spikes: an ASG does for compute what SQS does for messages, it smooths and absorbs, so individual component failure doesn't cascade to total system failure.


Part 10. Scaling Load Balancing Edge.

Scaling Out: Load Balancers, Auto Scaling, and the Edge.
Elastic self healing capacity: teach AWS how big your fleet should be, and it will grow, shrink, and repair itself, without dropping a single in flight request.

Tier: Advanced Lesson handle: Put a multi AZ Auto Scaling Group behind an ALB with health checks, drive load until it scales out, then terminate an instance and watch the ASG replace it and the ALB drain connections, all without dropping live traffic.

Intuition.

Picture a highway toll plaza. On a quiet Sunday morning two booths are open and traffic flows freely. Friday at 5 p.m., cars are backed up a kilometre; the plaza opens six more booths automatically, and the backup clears. An hour later, one booth attendant calls in sick, traffic shifts immediately to the remaining booths, and a replacement is called in. By midnight the extra booths are closed again and costs drop.

That is exactly what an AWS Auto Scaling Group (ASG) behind an Application Load Balancer (ALB) does. The ALB is the plaza entrance, it sees every arriving car (request), picks the least loaded open booth (healthy instance), and sends the car there. The ASG is the plaza manager, watching booth utilisation, opening new booths when the queue grows, closing them when it shrinks, and calling in a replacement the moment a booth goes dark.

The analogy extends to geography. AWS Regions are cities, Availability Zones (AZs) are districts within the city. Spreading your toll plaza across three districts means that if one district floods (an AZ loses power), the other two absorb the load without the highway closing.

CloudFront and Route 53 sit further upstream. CloudFront is a network of thousands of roadside rest stops worldwide, it serves cached copies of common content so cars never have to drive all the way to the city. Route 53 is the GPS system that tells each driver which city entrance is fastest right now.

Together, these four services, ALB, ASG, CloudFront, Route 53, form the canonical AWS pattern for running a web workload that survives instance failure, AZ failure, and demand spikes, all without waking anyone up at 3 a.m.

What's actually happening.

Elastic Load Balancing: two tools, two OSI layers.

AWS Elastic Load Balancing (ELB) is the umbrella brand. Under it live three distinct products; at Advanced level you work with two of them constantly.

Application Load Balancer (ALB) operates at Layer 7, it reads the HTTP/HTTPS request before deciding where to send it. That means it can route on:
Host header (api.example.com vs www.example.com)
Path ( to one target group, to another)
Query string or HTTP header values
Source IP CIDR (useful for internal vs public traffic)

The ALB terminates TLS, so your backend instances never see raw encrypted bytes, they receive plain HTTP on their private port. This simplifies certificate management enormously: one ACM certificate on the ALB covers all instances regardless of how many you run.

Network Load Balancer (NLB) operates at Layer 4, it routes on TCP/UDP/TLS port numbers and source IP only, without inspecting application content. Because it never parses HTTP, it is orders of magnitude faster (sub millisecond latency at millions of requests per second) and preserves the client's source IP natively. Use NLB when you need extreme throughput, static Elastic IP addresses on the load balancer (useful for firewall allowlisting), or non HTTP protocols (game servers, IoT, gRPC over TCP).

For the majority of web application workloads the answer is ALB.

Listeners and target groups.

An ALB listener is a process that checks for connection requests on a protocol/port combination, most commonly HTTPS/443 and HTTP/80. A listener has an ordered list of rules. Each rule says: if the request matches this condition, forward to this target group (or redirect, or return a fixed response).

A target group is a logical pool of destinations. Targets can be EC2 instances, ECS tasks, Lambda functions, or IP addresses. The ALB performs health checks against each target in the group independently. A target that fails health checks is removed from rotation; it receives no new requests until it passes again. This is the foundational isolation mechanism, a crashed instance is invisible to users within seconds of failing its first health check.

Crucially, one ALB can have many target groups, and a single target group can hold instances in multiple AZs. Cross zone load balancing (enabled by default on ALB) distributes traffic evenly across all healthy targets regardless of which AZ they live in.

Auto Scaling Groups: desired state for your fleet.

An Auto Scaling Group is a declaration of intent: "I want between min and max instances of this configuration, targeting desired at steady state." EC2 Auto Scaling reconciles reality toward that declaration continuously.

Launch templates.

A launch template is the immutable blueprint for each new instance the ASG creates. It specifies:
AMI ID (your golden image)
Instance type (or a list of types for mixed instances groups)
IAM instance profile
Security groups
User data script (bootstraps the application on first boot)
EBS volume configuration
Network settings (subnet, public IP assignment)

Launch templates replaced the older Launch Configurations. Unlike configurations, templates are versioned, you can update to a new AMI, set it as the default version, and trigger an instance refresh to roll out the new image across the fleet in batches, with automatic rollback if health checks degrade beyond a configured threshold.

Scaling policies.

Four mechanisms govern how the ASG moves toward capacity targets:

Target tracking is the default recommendation for most workloads. You pick a metric and a target value, for example "keep average CPU at 50%" or "keep ALBRequestCountPerTarget at 1000 requests per target", and the ASG writes and manages the underlying CloudWatch alarms for you. It scales out aggressively (to not drop load) and scales in conservatively (to avoid thrashing). This is the right starting point for 90% of services.

Step scaling fires when a CloudWatch alarm crosses a threshold and applies a specified adjustment. You can define multiple steps: at CPU 60% add 1 instance, at CPU 80% add 3 instances. Step scaling gives you finer control when target tracking cannot express your metric shape, but you take on alarm management yourself.

Scheduled scaling changes desired capacity on a cron schedule. Use it for predictable traffic patterns: scale to 10 instances at 08:00 Monday, Friday, scale back to 2 at 20:00.

Predictive scaling uses machine learning to analyse your historical load patterns and proactively add capacity before the demand arrives. It works well for workloads with regular daily or weekly cycles and solves the latency problem inherent in reactive scaling: by the time a reactive policy has fired, launched an instance, and bootstrapped your application, the spike may already be receding.

Health checks: two layers, both mandatory.

The ASG performs its own health checks and optionally delegates to the load balancer. Understanding the difference matters.

EC2 health checks (always active): the ASG watches the EC2 system status check and instance status check. If an instance fails either for a sustained period, the ASG marks it unhealthy, terminates it, and launches a replacement in the same AZ. This catches hardware failure, kernel panics, and networking problems at the hypervisor level.

ELB health checks (opt in, strongly recommended): the ALB periodically sends an HTTP request to a dedicated health endpoint on each target (e.g., ). Your application returns 200 if it is ready to serve traffic. If it returns anything else, or times out, the ALB removes the target from rotation. If you configure the ASG to respect ELB health checks, it will also terminate and replace an instance that the ALB has declared unhealthy, even if the EC2 status checks are clean. This catches application level failures: deadlocked thread pools, exhausted database connections, corrupt application state, things the hypervisor cannot see.

Always enable ELB health checks on your ASG for production workloads. The combination of both layers means the system responds to a much wider class of failures automatically.

The scale in lifecycle and connection draining.

When the ASG decides to terminate an instance, either from a scale in event or a health failure, it does not pull the network cable immediately. The process:
The ASG instructs the ALB to deregister the instance from its target group.
The ALB enters a deregistration delay (default 300 seconds, configurable from 0 to 3600). During this window, the instance receives no new connections but existing in flight requests are allowed to complete.
After the delay expires, the ALB considers the target fully drained.
The ASG proceeds to terminate the EC2 instance.

The ALB finishes draining in flight requests before the ASG kills the instance, that's why a healthy scale in is invisible to users.

This is connection draining (or "deregistration delay" in ALB terminology). It is the reason a healthy scale in event appears seamless to users. Tune the deregistration delay to match your longest expected request duration, 30, 60 seconds for typical APIs, longer for applications with slow streaming responses or large file uploads.

Lifecycle hooks extend this: you can pause an instance in a state for up to two hours, long enough to drain a custom queue, flush a write back cache, or emit a final metric snapshot, before the instance is actually terminated.

Statelessness: the precondition for all of this to work.

Before you can put multiple instances behind a load balancer, you must solve state. If instance A holds a user's session in local memory and the ALB routes the user's next request to instance B, the user appears logged out. There are two naive solutions and one correct one.

Sticky sessions (avoid for new systems): The ALB can bind a user to a specific instance via a session cookie. The user always goes to the same booth. This defeats load balancing, a single slow instance becomes a bottleneck, and it means that when that instance terminates, the user's session is gone anyway.

Correct approach: externalise all state. Stateless instances are replaceable. Session state goes in ElastiCache (Redis). Database writes go to RDS/Aurora. File uploads go directly to S3 via presigned URLs. The instance itself holds no data that cannot be reconstructed by any other instance. An ASG can then terminate and replace an instance without the user noticing, because every instance can serve every request equally.

This is the mandatory prerequisite for scaling out. If your application is not stateless, fix that first. The rest of this lesson assumes it is.

Multi AZ spread: tolerating an AZ failure.

Configure your ASG with subnets in at least two (preferably three) AZs. The ASG automatically balances instances across the configured AZs, if you have three AZs and desired capacity is 6, you get 2 instances per AZ.

When an entire AZ becomes unavailable:
The ALB stops routing to targets in the failed AZ immediately (those targets fail their health checks).
The ASG detects that its instances in the failed AZ are unreachable and launches replacements in the surviving AZs.
Within a few minutes the full desired capacity is running in the surviving AZs, serving 100% of traffic.

This is the baseline resilience posture for a single region service. Note the important nuance: the ASG's desired capacity does not automatically increase when an AZ fails. If desired is 6 (2 per AZ) and one AZ vanishes, the ASG replaces the 2 lost instances in the remaining AZs, giving you 2 + 2 = 4 instances temporarily, potentially more load per instance. Size your instances and your minimum capacity with this in mind: your fleet at full AZ failure should still have enough headroom to handle peak load.

CloudFront: the edge cache layer.

CloudFront is AWS's globally distributed Content Delivery Network. It has 400+ edge locations (Points of Presence) worldwide, plus a second tier of Regional Edge Caches that sit between the edge and your origin.

When a user in Tokyo requests, CloudFront:
Routes the DNS request via Anycast to the nearest edge location (Tokyo).
Checks its cache. On a hit, returns the object immediately, round trip latency of 5, 15 ms instead of the 150 ms it would take to reach a US East origin.
On a miss, fetches from the Regional Edge Cache or origin, caches the response, and returns it.

CloudFront sits in front of your ALB origin for static and cacheable content. For dynamic, personalised content, you can still use CloudFront as a TLS termination and DDoS absorption layer even if cache hit rate is low, AWS Shield Standard is included free with every CloudFront distribution.

Key concepts:
Distribution: the CloudFront endpoint for your site (e.g., d1a2b3c4.cloudfront.net). You ALIAS your custom domain to it in Route 53.
Origin: where CloudFront fetches on a cache miss, your ALB, an S3 bucket, or any HTTP endpoint.
Cache behaviour: rules that map URL path patterns to origins and cache settings. can go to S3; bypasses the cache and goes directly to the ALB.
Cache Control headers: CloudFront obeys standard HTTP caching semantics. Your origin sets for assets, for API responses, and CloudFront behaves accordingly.
Origin Shield: an optional centralised caching tier that reduces the number of cache miss requests that hit your origin, useful when you have many edge locations all potentially missing the same object simultaneously after a cache expiry.

Route 53: DNS based global routing.

Route 53 is AWS's authoritative DNS service. Beyond simple A/CNAME records it provides routing policies that make DNS an active participant in traffic management:
Simple: one or more IP addresses, no intelligence. The client picks randomly from multiple values.
Weighted: split traffic between record sets by percentage. Use it for canary deployments, send 5% to the new version, 95% to the old one, widen gradually.
Latency based: Route 53 measures round trip time from the user's resolver to each configured AWS Region and sends traffic to the lowest latency Region. This is how you do multi region active active without building a custom routing layer.
Failover: a primary record and a secondary record with associated health checks. If the primary health check fails, Route 53 automatically begins resolving to the secondary. This is the DNS layer fallback for a disaster recovery setup.
Geolocation: route based on the geographic location of the request origin, useful for data residency requirements or serving region specific content.
Geoproximity: like geolocation but with a bias dial, you can shift traffic boundaries toward or away from a Region.
Multivalue answer: return up to eight healthy records; the client picks one. A basic client side load balancing primitive.

Alias records are Route 53's superpower: they let you point an apex domain (example.com, not www.example.com) directly at an AWS resource, an ALB, CloudFront distribution, S3 website endpoint, or Global Accelerator, without a CNAME (which the DNS spec forbids at the zone apex). Alias records are resolved internally by Route 53, do not incur per query charges for the alias resolution, and automatically follow IP address changes to the target resource.

The workflow (copy this).

This procedure builds the canonical ALB + ASG setup, drives load to observe scale out, and then validates self healing by terminating an instance manually.

Prerequisites: VPC with subnets in at least two AZs, an AMI with your application already baked in (or a user data script that installs it on boot), a security group for instances (port 80 inbound from the ALB's security group), and an ALB security group (port 443/80 inbound from 0.0.0.0/0).

Step 1: Create the ALB and target group.

Step 2: Create a launch template.

Step 3: Create the ASG.

gives the application 120 seconds to finish booting before the ASG considers ALB health check results. Set this to at least your application's startup time.

Step 4: Attach a target tracking scaling policy.

The asymmetric cooldowns are intentional: scale out quickly (60 s) when load arrives, scale in slowly (300 s) to avoid terminating instances prematurely.

Step 5: Drive load to observe scale out.

From an EC2 instance or your laptop (install wrk or hey):

Within 1, 3 minutes you should see Desired and Instances increase as the target tracking policy responds to rising CPU.

Check the ALB metrics in CloudWatch, TargetResponseTime and HTTPCode Target 5XX Count should remain stable as new instances absorb load.

Step 6: Validate self healing by terminating an instance.

Observe the sequence: the terminated instance transitions to Terminating, the ASG launches a new one (state Pending), then, then InService. Meanwhile, the ALB has already stopped sending traffic to the dying instance as its health checks fail.

Every instance passes through explicit, observable lifecycle states, that's what lets you watch a replacement happen instead of just trusting it did.

While this is happening, keep the load test running. Check the ALB's RequestCount metric, you should see no gap in successful responses. This is the core proof: the system absorbed an instance loss without dropping user traffic.

Step 7: Set the deregistration delay (tune for your workload).

Produce the artifact.

The deliverable for this rung is a running AWS environment that demonstrates elastic, self healing capacity under live load. Checklist:

Architecture diagram (draw or describe).

Evidence of scale out.

Screenshot or CLI output showing:
ASG DesiredCapacity increased from 2 to N during the load test
New instances transitioned through
ALB RequestCount remained continuous (no zeroes) during the event
ALB HTTPCode Target 5XX Count stayed at zero (or baseline) during scale out

Evidence of self healing.

Screenshot or CLI output showing:
Instance terminated manually
ASG launched a replacement instance
ALB health check for the terminated instance transitioned to unused during deregistration delay
ALB RequestCount remained continuous throughout
Replacement instance reached InService and began receiving traffic

Optional: add CloudFront in front.

Then point your Route 53 Alias record at the CloudFront distribution domain name rather than directly at the ALB.

Pitfalls.
Forgetting to enable ELB health checks on the ASG.

Symptom: An instance whose application has crashed keeps receiving traffic because its EC2 status checks are clean. Users get 502 errors from the ALB for the percentage of requests that land on the dead instance.

Fix: Always set on your ASG. EC2 health checks alone are insufficient for any application level failure.
Health check grace period too short.

Symptom: The ASG terminates new instances almost immediately after launch. The ASG activity log shows instances failing ELB health checks before the application finishes booting. You get a termination loop.

Fix: Set to at least the time it takes for your application to be ready to serve its first request, including OS boot, application startup, and any database connection pool warmup. Measure it once; add a 50% buffer. A common mistake is leaving it at the default (300 s for EC2 checks, 0 s for ELB checks when you switch types) without accounting for a slow JVM startup.
Stateful application behind a stateless load balancer.

Symptom: Users are randomly logged out; shopping carts disappear; in progress form submissions fail. No errors in the ALB metrics, it's routing correctly. Application logs on specific instances show sessions that abruptly vanish.

Fix: Externalise all session state to ElastiCache/Redis before deploying behind an ASG. This is the hardest refactor to do after the fact and the most common reason scaling efforts get abandoned.
Deregistration delay longer than the scale in cooldown.

Symptom: Instances appear to linger in a state and your costs don't drop as fast as expected after load subsides. Worse, if you have lifecycle hooks stacked on top of deregistration delay, instances can sit idle for many minutes consuming billing hours.

Fix: Set the deregistration delay to the minimum value that safely drains your longest lived connections. For an API with sub 5 second responses, 30, 60 seconds is plenty. For a WebSocket service with long lived connections, you need to explicitly close connections on the application side before relying on draining.
Scale in removing instances from one AZ, leaving the fleet AZ imbalanced.

Symptom: After a scale in event you have 4 instances in us east 1a and 0 in us east 1b. The fleet is no longer multi AZ resilient.

Fix: EC2 Auto Scaling's default termination policy attempts to rebalance across AZs before removing instances. Verify your subnets are correctly listed in the ASG (VPCZoneIdentifier). Also enable capacity rebalancing if you use Spot Instances, which proactively replaces instances at elevated interruption risk before they are reclaimed.
Not setting a scale in cooldown.

Symptom: The ASG oscillates, scales out to 6, then back to 2, then out to 6 again, every few minutes. The instance churn itself generates CPU spikes that trigger more scale out.

Fix: Set ScaleInCooldown in your target tracking policy (300 seconds is a conservative start). The cooldown prevents the ASG from taking additional scale in actions while the fleet is still stabilising after the previous one.
CloudFront caching dynamic API responses.

Symptom: Users see stale data. Two users see different prices for the same product. An admin deletes a record and it reappears. API responses are correct on the origin but wrong at the edge.

Fix: Set on all API responses from your origin. Create a dedicated CloudFront cache behaviour for that uses the CachingDisabled managed cache policy. Never rely on the default cache policy for application paths.
ALB security group allows direct instance access.

Symptom: A security researcher bypasses your WAF/CloudFront by directly hitting instance IPs. Your rate limiting and TLS policies are irrelevant.

Fix: The instance security group should only allow inbound on port 80 from the ALB security group ID, not from. This is a mandatory pattern: instances are unreachable except through the load balancer.

Terms used.
Application Load Balancer (ALB): An AWS load balancer that operates at Layer 7 (HTTP/HTTPS), capable of routing requests based on host, path, headers, and query strings. Terminates TLS.
Network Load Balancer (NLB): An AWS load balancer that operates at Layer 4 (TCP/UDP/TLS). Extremely high throughput, sub millisecond latency, static Elastic IPs, source IP preservation.
Listener: A process on a load balancer that checks for incoming connections on a specified protocol and port. Contains an ordered set of routing rules.
Target group: A logical pool of registered targets (EC2 instances, ECS tasks, Lambda functions, or IP addresses) that a load balancer routes requests to. Has its own health check configuration.
Auto Scaling Group (ASG): An EC2 Auto Scaling resource that maintains a desired number of instances, replaces unhealthy ones, and adjusts capacity according to scaling policies.
Launch template: A versioned, immutable specification of how to configure each instance the ASG launches, AMI, instance type, security groups, IAM profile, user data.
Target tracking scaling: A scaling policy where you specify a metric and target value; the ASG manages the alarms and adjustments automatically to maintain that target.
Step scaling: A scaling policy where specific CloudWatch alarm states trigger specific capacity adjustments, with multiple steps for different alarm magnitudes.
Predictive scaling: A scaling policy that uses ML based forecasts of historical load to schedule proactive capacity additions before demand arrives.
Health check grace period: The number of seconds after a new instance enters InService during which the ASG ignores ELB health check failures, giving the application time to start.
Deregistration delay: The window (default 300 s, configurable 0, 3600 s) during which an ALB allows in flight requests on a deregistering target to complete before marking it unused. This is connection draining.
Lifecycle hook: A pause inserted into the ASG launch or termination flow, during which you can run custom logic (drain a queue, take a snapshot) before the lifecycle event proceeds.
Instance refresh: An ASG managed rolling replacement of all instances to a new launch template version, with configurable batch size and automatic rollback on health check failure.
Cross zone load balancing: ALB feature (on by default) that distributes traffic evenly across all healthy targets in all configured AZs, regardless of the number of instances per AZ.
Stateless application: An application instance that holds no user specific state locally. All session and persistent state is externalised. Statelessness is the prerequisite for horizontal scaling.
CloudFront: AWS's globally distributed CDN. Caches content at 400+ edge locations worldwide. Reduces latency and shields origins from direct request volume.
CloudFront distribution: The CloudFront configuration entity representing one website or API endpoint. Has a domain; typically aliased via Route 53.
Cache behaviour: A rule within a CloudFront distribution that maps a URL path pattern to an origin and a set of cache settings.
Route 53: AWS's authoritative DNS service, supporting advanced routing policies: weighted, latency based, failover, geolocation, geoproximity, and multivalue.
Alias record: A Route 53 record type that points a domain (including zone apex) to an AWS resource (ALB, CloudFront, S3) by internal resolution, no CNAME indirection, no per query alias resolution charge.
Latency based routing (Route 53): Routes each DNS query to the AWS Region that provides the lowest latency from the requesting resolver's location.
Failover routing (Route 53): Routes traffic to a primary record; switches automatically to a secondary record when the primary's health check fails.

Going deeper.

Read next:
AWS Well Architected Framework, Reliability Pillar: the official AWS guidance on failure management patterns. Pay particular attention to the sections on workload architecture and change management.
EC2 Auto Scaling User Guide, Instance lifecycle: the full state machine for instance launch, termination, standby, and refresh, including lifecycle hooks.
Elastic Load Balancing, Access logs: enable access logs to S3 and run Athena queries on them. This is where you verify your health check tuning and find slow upstream responses before users notice.
CloudFront Developer Guide, Cache key and origin request settings: the Cache Policy and Origin Request Policy model replaced the older per distribution forwarding settings; understand it before building production distributions.
Route 53, Health checks and DNS failover: practice configuring a failover pair end to end, and understand the TTL/propagation interaction that determines how quickly DNS layer failover takes effect.

Practice:
Replace the target tracking policy with a step scaling policy. Compare how the two feel differently during a load spike: observe the delay in step scaling's response vs. target tracking's aggressiveness.
Deploy a second version of your application, create a new launch template version, and perform an instance refresh. Watch the rolling replacement happen with zero traffic disruption.
Put CloudFront in front of your ALB. Use CloudFront's real time logs (Kinesis Data Streams) to see cache hit/miss ratios per path. Tune your headers until static assets achieve 90% hit rate.
Create a Route 53 weighted record splitting 90% / 10% traffic between two target groups. This is the foundational pattern for canary deployments.

Bridge to rung 7, Infrastructure as Code and Observability:

You have now built a real multi AZ, self healing system by hand. The problem is you cannot reproduce it reliably, and you cannot tell what it is doing at 3 a.m. Rung 7 solves both: CloudFormation (or Terraform) makes the entire architecture above a text file you can version control and replay in any Region, and CloudWatch metrics, alarms, and dashboards give you the eyes to know whether the system is healthy before your users do.


Part 11. Infrastructure As Code And Observability.

Infrastructure as Code and Seeing What's Happening.
Reproducibility meets visibility: codify every resource so the infrastructure can be re created from scratch, then instrument it so you always know whether it's healthy.

Tier: Advanced Lesson handle: Define the rung 6 stack (VPC, ASG, ALB) entirely as code, deploy it from scratch in a clean account, intentionally drift it in the console, detect the drift, and wire a CloudWatch alarm plus dashboard that proves the system is healthy.

Intuition.

Imagine you are a city's chief engineer. You have been running the same bridge for ten years. Every year a contractor patches a cable here, adds a guardrail there, and no one writes it down. Now a flood destroys the bridge. Can you rebuild it? Not without a complete set of engineering drawings, and the drawings you have are from ten years ago and no longer match what's standing.

Infrastructure as Code (IaC) is the discipline of being the drawings. Every resource, the VPC, the subnets, the load balancer, the Auto Scaling Group, exists first as a file in version control, and the console is merely a window to verify what the file already describes. If the bridge (your stack) is ever destroyed, you run one command and rebuild it identically. If someone patches a cable directly in the console, your drawings are now out of date, that gap is called drift, and detecting it is the first act of operational discipline.

Observability is the complementary discipline: even when the bridge is standing perfectly, you need gauges and cameras to know whether traffic is flowing, whether a cable's tension is anomalous, and whether a failure is developing. CloudWatch metrics, logs, alarms, and dashboards are those gauges. AWS X Ray is the camera that follows a single car's path across the entire bridge, span by span.

Together, IaC and observability are what convert "a pile of hand clicked AWS resources" into "a system a team can operate safely."

What's actually happening.

The declarative desired state model.

Every major IaC tool, CloudFormation, Terraform, CDK, shares the same core contract: you describe the desired state of your infrastructure declaratively, and the tool is responsible for computing the difference between that desired state and the current real state, then issuing the API calls to close the gap.

This is the opposite of imperative scripting. A bash script that calls will create a second instance every time you run it. A CloudFormation template that declares one EC2 instance will refuse to create a second one if one already exists, it will instead compare properties and update only what changed.

The desired state engine has three phases every time you deploy:
Plan / preview, compute what would change (CloudFormation change sets, ).
Apply, issue the API calls to reach desired state.
Record, store a record of what was deployed so the next diff has a baseline (CloudFormation's stack state, Terraform's state file, CDK's cloud assembly).

CloudFormation: stacks as atomic units of change.

CloudFormation is the AWS native declarative engine. A stack is a named collection of AWS resources that are created, updated, and deleted together. You submit a template (YAML or JSON), CloudFormation parses it, builds a dependency graph, and issues the API calls in topological order, subnets before route tables, security groups before instances.

Change sets are the plan step made explicit. Before executing an update, you create a change set, a preview of which resources will be added, modified, or replaced. Replacement is the dangerous word: CloudFormation distinguishes between an update that modifies a resource in place (no interruption, or brief interruption) and one that requires destroying and recreating it (replacement). A change set tells you which one you are facing before you commit.

As of late 2025, AWS introduced drift aware change sets that combine drift detection and change set execution in a single operation, they compare the template against the actual live state and can revert drift as part of an update deployment, rather than requiring a separate remediation step.

Idempotency is built into CloudFormation stacks. Running on a stack that is already in its desired state produces no changes and succeeds immediately. This is the property that makes IaC safe to run in CI/CD pipelines without guards.

The three IaC tools: choosing your weapon.

CloudFormation is the lowest level AWS native option. Every AWS service supports it on day one (or close). Its templates can be verbose, a moderately complex stack runs to hundreds of lines of YAML, but it has no external state management problem (state lives in AWS, not in a file you have to protect), and the drift detection and stack events model is mature.

Terraform uses its own declarative language (HCL) and maintains a separate state file. Its key advantages are provider agnosticism (use the same tool for AWS, GCP, Azure, and dozens of SaaS providers) and a very large ecosystem of published modules. As of 2025, Terraform holds roughly 65% market share by job postings. Its main operational liability is that the state file is the source of truth and must be stored remotely (in S3 + DynamoDB for AWS teams) and protected carefully, a corrupted or stale state file is a serious incident.

AWS CDK (Cloud Development Kit) is a framework that lets you write infrastructure in a general purpose programming language (TypeScript, Python, Java, C, Go) and synthesizes CloudFormation templates from that code. CDK's L2 and L3 constructs are the killer feature: rather than writing 200 lines of CloudFormation YAML to configure a VPC with sensible defaults, you call and the construct fills in best practice subnets, route tables, NAT gateways, and internet gateways automatically. CDK inherits CloudFormation's state management and drift detection, which means no state file to manage. The tradeoff: it only works for AWS, and deploys are 2, 3 no slower than raw CloudFormation because the synthesis and CloudFormation execution are separate steps. In March 2026, CDK Mixins shipped, further widening CDK's abstraction advantage for AWS native teams. CDKTF (CDK for Terraform) was deprecated by HashiCorp in 2025, eliminating what had been a theoretical "best of both worlds" path.

For this lesson, the workflow examples use CloudFormation directly (no CDK synthesis step, no external state file), because it is the lowest common denominator, understanding it makes CDK and Terraform easier to reason about, not harder.

Drift: when reality diverges from the template.

Drift occurs when someone modifies a resource outside of the IaC tool, editing a security group rule in the console, manually resizing an instance, or running a one off CLI command. The resource now has a different state than the template describes. The next deployment may silently overwrite the manual change, or worse, it may leave the stack in a state where some resources match the template and others don't.

CloudFormation drift detection scans all resources in a stack, compares live property values to the template, and reports each resource as IN SYNC or DRIFTED. For drifted resources, it shows the exact property level difference: which property changed, expected value, and actual value. With drift aware change sets (late 2025), you can choose to reconcile the drift as part of your next deployment rather than running a separate remediation step.

The correct operational response to detected drift is not always "revert to template." Sometimes the manual change was correct and the template needs updating. The important discipline is that drift is visible and acknowledged, not silently accumulating.

Drift is a gap that must be closed one of two ways, revert the console change or update the template, never left to accumulate silently.

The observability triad: metrics, logs, traces.

Observability is the property of a system that lets you answer questions about its internal state by examining its external outputs. The three canonical signal types each answer different questions:

Metrics answer "how much, how many, how fast, over time?" They are numeric time series: CPU utilization, request count, p99 latency, queue depth. CloudWatch Metrics stores these as time series data. Metrics are cheap to collect, cheap to store, and fast to alarm on.

Logs answer "what exactly happened at this moment?" They are textual records of discrete events. CloudWatch Logs ingests log streams from EC2 (via the CloudWatch agent), Lambda (automatic), ECS, and many managed services. The critical modern discipline is structured logging, emitting logs as JSON rather than free text strings so that CloudWatch Logs Insights can query them with SQL like syntax and metric filters can extract numeric fields automatically.

Traces answer "which path did this specific request take through my system, and where did it spend its time?" AWS X Ray instruments requests at the entry point, propagates a trace ID through downstream service calls (Lambda invocations, HTTP calls, DynamoDB operations, SQS messages), and stitches the segments into a waterfall diagram. A trace shows you: this HTTP request arrived at the ALB, hit Lambda function A (12 ms), called DynamoDB (47 ms), called Lambda function B (8 ms), and returned in total 94 ms, with the DynamoDB call as the obvious bottleneck.

X Ray stitches every hop into one waterfall, making the DynamoDB call the obvious bottleneck in an otherwise opaque 94 ms request.

All three signals are necessary. Metrics tell you that p99 latency spiked. Logs tell you which requests errored. Traces tell you where in the call chain the time went.

CloudWatch mechanics.

CloudWatch Metrics, every AWS service emits a set of predefined metrics automatically (EC2 CPUUtilization, ALB RequestCount, RDS DatabaseConnections). You can also emit custom metrics via the PutMetricData API or via the Embedded Metric Format (EMF). EMF is the modern approach: you emit a specially structured JSON object to stdout (in Lambda) or to a log group, and CloudWatch Logs extracts the metric automatically without a separate API call or additional IAM permissions (only required).

CloudWatch Alarms, a state machine (OK / ALARM / INSUFFICIENT DATA) that evaluates a metric against a threshold over a time window. When the alarm transitions to ALARM state, it can notify an SNS topic, trigger an Auto Scaling action, or stop/start an EC2 instance. Alarms evaluate on missing data in configurable ways: breaching (conservative, treats missing data as bad), notBreaching (optimistic), ignore (hold the last state), missing (set to INSUFFICIENT DATA). Choosing breaching for availability metrics and ignore for latency metrics under low traffic is a common pattern.

CloudWatch Logs Insights, a query language for log data. Queries run against a log group (or multiple groups) and can extract fields from JSON logs, filter, aggregate, and sort. Useful for post incident investigation and for building dashboards from log derived data.

Metric filters, rules attached to a log group that scan each new log event with a pattern (text string or JSON field comparison) and increment a CloudWatch metric when the pattern matches. The canonical use case: count the occurrences of in your application logs and alarm when the count exceeds a threshold.

CloudWatch Dashboards, shareable, JSON defined collections of widgets (time series, alarms, number, log query results). Dashboards defined in code (as CloudFormation resources or CDK constructs) are version controlled alongside the infrastructure they describe.

X Ray and distributed tracing.

X Ray traces a request by injecting a trace ID header  at the entry point and propagating it through all downstream calls. The SDK, available for Node.js, Python, Java, Go.NET, and Ruby, wraps HTTP clients, AWS SDK calls, and SQL drivers to automatically record timing for each hop. In Lambda, tracing can be enabled with a single configuration flag  without code changes to capture the Lambda invocation itself; adding the X Ray SDK to function code captures the downstream calls within the function.

X Ray groups requests into service maps, a visual graph where nodes are services (Lambda functions, DynamoDB tables, external HTTP endpoints) and edges show call volume and latency distributions. This is the fastest way to find a degraded downstream dependency during an incident.

A production grade sampling strategy matters: tracing every request is expensive. X Ray's default sampling rule (1 request per second plus 5% of additional requests) is a reasonable starting point, but custom sampling rules let you increase the sample rate for specific paths (your payment flow, for example) and reduce it for health checks.

Tagging as the backbone of cost and operations.

AWS resources support up to 50 user defined tags (key value pairs). Tags serve three distinct purposes that compound each other:
Cost allocation, tags activated in the Billing console appear as dimensions in Cost Explorer, enabling you to see spend by environment, team, application, and cost center.
Operational queries, the Resource Groups & Tag Editor console lets you query "show me all resources tagged " across all services and regions. During an incident, this is how you find every component of a system without maintaining a manual inventory.
IAM policy conditions, policies can require or conditions, enabling attribute based access control (ABAC): "developers can stop instances tagged with but nothing else."

A minimal mandatory tag set for most organizations:
env, prod, staging, dev
app, the application or service name
team, the owning team (for cost chargeback and paging), cloudformation, terraform, or cdk (to surface manually created orphan resources)

Tags are most useful when they are mandatory and enforced, not aspirational. AWS Config's managed rule flags non compliant resources. SCPs (covered in rung 8) can prevent resource creation that lacks required tags.

The workflow (copy this).

This workflow assumes you already have the VPC, ASG, and ALB running (from rung 6). You will codify them as a CloudFormation template, deploy it to a clean stack, drift it, detect the drift, and add observability.

Prerequisites: AWS CLI configured with credentials that have, and permissions. A terminal with the AWS CLI (v2) installed.

Step 1, Write the stack template.

Create a file stack.yaml. At minimum it must declare:
A VPC with two public and two private subnets across two AZs
An Internet Gateway and route tables
A security group for the ALB (inbound 80/443 from 0.0.0.0/0)
A security group for the EC2 instances (inbound 80 from the ALB security group only)
An Application Load Balancer with a listener and target group
A launch template for your EC2 instances
An Auto Scaling Group referencing the launch template and target group

Tag every resource with at least env, app, and.

Traffic enters through the Internet Gateway and is filtered by two layered security groups, instances are reachable only through the ALB, never directly from the internet.

Step 2, Preview with a change set before first deploy.

Read the change set output. Every resource should show. If you see on a first deploy, something is wrong.

Step 3, Execute the change set.

Wait for the stack to reach CREATE COMPLETE. This is the baseline, reality now matches the template.

Step 4, Intentionally introduce drift.

In the AWS console, navigate to EC2 becomes Security Groups, find the ALB security group created by the stack, and manually add an inbound rule: port 8080 from 0.0.0.0/0. Do not touch the template. You have now made a change that the template does not know about.

Step 5, Detect the drift.

You should see the ALB security group listed as DRIFTED with a PropertyDifferences entry showing the added port 8080 rule. The ExpectedValue is your template's security group rules; the ActualValue includes the extra rule.

Resolution options:
Revert the manual change in the console (remove the rule), appropriate if the change was a mistake.
Update the template to add the rule intentionally, appropriate if the change was correct and needs to be permanent.
Use a drift aware change set (if you want to reconcile automatically): create a change set with and let CloudFormation revert the drift as part of the next deployment.

Step 6, Add a CloudWatch alarm.

Add the following to stack.yaml (in the Resources section):

The alarm fires if the UnHealthyHostCount metric is greater than 0 for two consecutive one minute periods. prevents false alarms when there is no ALB traffic yet.

Step 7, Add a CloudWatch dashboard.

Step 8, Deploy the updated stack.

Navigate to CloudWatch becomes Dashboards becomes to see your dashboard live.

Step 9, Enable X Ray on the application layer.

If your instances run a web application, install the X Ray daemon on each instance (it listens on UDP port 2000 and forwards segments to the X Ray service). For Lambda functions, set in the CloudFormation resource definition, no agent needed. Once traces are flowing, navigate to CloudWatch becomes X Ray traces becomes Service map to see the request path.

Step 10, Verify the full loop.
Send a few HTTP requests to the ALB DNS name.
Confirm that RequestCount is rising on the dashboard.
Manually stop one EC2 instance.
Confirm the UnHealthyHostCount alarm transitions to ALARM state within 2 minutes.
Restart the instance.
Confirm the alarm returns to OK state.

This is the proof: the system detects its own health failures through instrumentation, and the infrastructure that defines those alarms lives in version control alongside the infrastructure being monitored.

Produce the artifact.

Below is a skeleton CloudFormation template for the rung 6 stack with observability wired in. Fill in the AMI ID, your key pair name, and your certificate ARN. The structure is complete; the values marked are account specific.

To deploy:

The command is a convenience wrapper: it creates a change set, waits for it to compute, executes it, and waits for completion, suitable for CI/CD pipelines.

Pitfalls.

Pitfall 1, Treating the console as the source of truth

The most common anti pattern: you deploy a CloudFormation stack, then "just quickly" fix something in the console. The template is now wrong. The next deployment silently reverts your fix. The fix: treat the console as read only for stack managed resources. All changes go through the template.

Pitfall 2, Drift accumulating silently for months

Drift detection is not automatic by default. If no one runs, drift accumulates silently for months and is only discovered when a deployment behaves unexpectedly. The fix: schedule drift detection to run daily (AWS EventBridge + Lambda, or use AWS Config's managed rule).

Pitfall 3, Alarms with on sparse metrics

If your ALB has zero traffic (a dev environment at night), metrics like TargetResponseTime have no data points. An alarm with will fire at night and page your on call engineer. Use notBreaching for availability metrics where you expect data to always exist, and ignore or missing for latency and throughput metrics that naturally go to zero under no load.

Pitfall 4, CloudWatch Alarms firing on a single data point

An alarm that evaluates over 1 period with EvaluationPeriods = 1 is very noisy, a single 1 minute spike in unhealthy hosts fires it. Use or to require consecutive out of range observations before firing, and for more nuanced "2 out of 3 periods" evaluation semantics.

Pitfall 5, Logging free text strings instead of structured JSON

A log line like is impossible to query efficiently. CloudWatch Logs Insights cannot extract the user ID or count occurrences by error type from free text without complex regex. The fix: log JSON. is immediately queryable with.

Pitfall 6, Stack updates that trigger resource replacement without a change set review

Some CloudFormation updates require replacing the resource rather than modifying it in place. Changing an RDS instance's storage type, or a subnet's CIDR block, or an ASG's launch template immutable field will cause CloudFormation to delete and recreate the resource. Without reviewing the change set first, you can accidentally destroy a database. Always review the change set and look for before executing.

Pitfall 7, X Ray trace IDs not propagated between services

X Ray only produces a connected service map if the trace ID header  is forwarded through every hop. ALB and Lambda do this automatically. EC2 applications using the X Ray SDK do it automatically if you use the SDK wrapped HTTP client. But if you make a raw HTTP call (curl, bare requests library, fetch) you will lose the trace at that hop. The fix: use the X Ray SDK's wrapper for all outbound HTTP calls, or in Lambda, rely on the X Ray SDK's automatic patching of the AWS SDK and common HTTP libraries.

Pitfall 8, Forgetting to activate cost allocation tags in Billing

Tags exist on resources from day one, but they do not appear in Cost Explorer until you explicitly activate them as cost allocation tags in the Billing and Cost Management console. Activation can take up to 24 hours to propagate. The fix: activate your standard tag keys (env, app, team) on day one of account setup, not after you realize you can't break down costs by team.

Pitfall 9, One monolithic stack for an entire application

A single CloudFormation stack with 200 resources creates two problems. First, CloudFormation has a limit of 500 resources per stack. Second, any update to any resource can potentially affect any other resource in the stack, a stack rollback on a failed deployment can take down unrelated resources. The fix: split stacks by lifecycle and blast radius. Networking (VPC, subnets) changes rarely and should be a separate stack from compute (ASG, ALB), which changes frequently. Use CloudFormation exports and or SSM Parameter Store to share ARNs and IDs between stacks.

Terms used.
Infrastructure as Code (IaC), the practice of defining and managing cloud infrastructure through version controlled code files rather than manual console actions.
Stack (CloudFormation), a named collection of AWS resources managed as a single unit; resources in a stack are created, updated, and deleted together.
Desired state, the infrastructure configuration as declared in a template; the IaC tool's job is to reconcile real world state with desired state.
Change set, a preview of the API changes CloudFormation will make to reach the desired state; must be reviewed before execution to catch unintended replacements.
Drift, the condition where a live AWS resource's actual configuration differs from the configuration declared in the managing IaC template, typically caused by manual console changes.
Drift aware change set, a CloudFormation feature (launched late 2025) that combines drift detection with change set execution, allowing drift to be reverted as part of a deployment rather than as a separate step.
Idempotency (in IaC), the property that running a deployment against an already correct stack produces no changes; safe to run repeatedly.
CloudFormation stack events, the ordered log of API calls and status transitions that CloudFormation emits while creating or updating a stack; the primary diagnostic tool for failed deployments.
AWS CDK, Cloud Development Kit; a framework that generates CloudFormation templates from general purpose programming languages using typed constructs (L1/L2/L3).
L2 construct (CDK), a high level CDK abstraction that fills in AWS best practice defaults for a resource category (e.g., ec2.Vpc creates subnets, route tables, and NAT gateways automatically).
Terraform state file, a JSON file that records the current known state of all Terraform managed resources; the source of truth for what Terraform believes is deployed.
CloudWatch Metrics, time series numeric data about AWS resources and applications; the foundation for alarms and dashboards.
CloudWatch Alarm, a state machine (OK/ALARM/INSUFFICIENT DATA) that monitors a metric and triggers actions when a threshold is crossed.
CloudWatch Logs, the AWS managed log storage and query service; log groups contain log streams, which contain individual log events.
CloudWatch Logs Insights, a SQL like query language for log data stored in CloudWatch Logs.
Metric filter, a rule on a CloudWatch log group that extracts a numeric metric from log event text patterns.
Embedded Metric Format (EMF), a JSON specification that allows applications to embed metric definitions inside log lines; CloudWatch Logs extracts the metrics automatically without a separate PutMetricData call.
CloudWatch Dashboard, a configurable, shareable display of metrics, alarms, and log queries; definable as a CloudFormation resource for version controlled observability.
AWS X Ray, the AWS distributed tracing service; records timing for each service to service call in a request path and stitches segments into a trace waterfall.
Trace (X Ray), a complete record of a single request's path through a system, composed of segments (one per service) and subsegments (one per downstream call within a service).
Service map (X Ray), a visual graph of services and their call relationships, with latency percentiles and error rates shown on each edge.
Observability triad, the three canonical signal types: metrics (how much/how many), logs (what happened), and traces (where did this request go).
Structured logging, the practice of emitting log lines as JSON objects with consistent field names, enabling machine readable parsing, filtering, and metric extraction.
Cost allocation tag, an AWS resource tag that has been activated in the Billing console so that it appears as a dimension in Cost Explorer and cost reports.
TreatMissingData, a CloudWatch Alarm configuration option that controls how the alarm behaves when no data points exist in an evaluation period; options are breaching, notBreaching, ignore, and missing.
CAPABILITY IAM, a CloudFormation deployment flag that explicitly acknowledges that the template creates or modifies IAM resources; required to prevent accidental privilege escalation.

Going deeper.

What to practice:
CDK version of this stack, rewrite stack.yaml as a CDK TypeScript app using ec2.Vpc, elbv2.ApplicationLoadBalancer, and autoscaling.AutoScalingGroup L2 constructs. Notice how much less YAML equivalent code you write, and notice what shows versus.
Terraform equivalent, rewrite the same stack in Terraform HCL using the aws provider. Set up an S3 backend for remote state and a DynamoDB table for state locking. Run and compare the output to a CloudFormation change set.
Cross stack references, split the stack into a networking stack (VPC, subnets) and a compute stack (ASG, ALB, observability) that imports VPC outputs via. Experience how stack dependency works.
CloudWatch Logs Insights queries, with structured JSON logs flowing into your log group, write queries that count errors per minute, find the slowest 5% of requests, and identify which user IDs appear most in error logs.
X Ray full path, add the X Ray SDK to a Lambda function that the ALB invokes, have that function call DynamoDB, and observe the trace waterfall in the X Ray console.
Automated drift remediation, set up an EventBridge scheduled rule to run drift detection daily and send the results to an SNS topic for review.

What to read:
AWS CloudFormation User Guide, especially the "Best practices" section and the "Resource attribute reference" for DeletionPolicy and UpdateReplacePolicy
AWS Well Architected Framework, Operational Excellence pillar; maps directly to this rung's concepts
AWS Observability Best Practices guide at
Terraform documentation on remote state and the S3 backend
CDK Workshop at cdkworkshop.com for hands on L2 construct experience

Bridge to rung 8:

The stacks and dashboards you built in this lesson live inside a single AWS account. As soon as you operate multiple accounts, a production account, a staging account, a security account, you need a governance layer that prevents any individual account's IAM policies from overriding organizational rules. Rung 8 introduces AWS Organizations, Service Control Policies (SCPs), and the precise multi layer policy evaluation engine that decides every request across all accounts. The IaC discipline you just learned maps directly onto that rung: StackSets let you deploy a single CloudFormation template across dozens of accounts simultaneously, and the tagging strategy you defined here becomes enforceable at the organizational boundary via SCPs and AWS Config aggregators.


Part 12. Advanced Iam Org Governance.

Security at Scale: Organizations, SCPs, Boundaries, and the Evaluation Engine.
The true perimeter is the intersection of every policy layer, not just one of them: IAM at scale means governing thousands of identities across dozens of accounts with rules that cannot be overridden locally, and understanding precisely why a request was denied.

Tier: Expert Lesson handle: Build a two account Organization with an SCP that denies a region or action org wide, set a permission boundary on a developer role, and trace a request through every evaluation layer to identify exactly which layer said no.

Intuition.

In rung 3 you learned IAM as a conversation between an identity and a resource: attach a policy, grant the action, done. That model breaks down the moment you have more than one account. A clever developer in your staging account can still attach AdministratorAccess to their role, unless something at a higher layer prevents it. A misconfigured S3 bucket policy can let anyone in the world read your data, unless something at the resource layer prevents that too. And when someone asks "why was my request denied?", you cannot answer by looking at only the identity policy.

The mental model for this rung is a seven layer filter stack. Think of it like a series of security doors in a building. To reach the resource room, a request must pass through every door in sequence. Most doors are normally open, they only stop you if an explicit rule slams them shut. But a few doors work in reverse: they are normally closed and only open if you have an explicit pass. One door has a master override: even if every other door is open, if this one is locked, you do not get through. That door is the explicit deny.

The layers, in evaluation order, are:
Explicit deny anywhere (master override, immediate stop)
AWS Organizations Service Control Policies (SCPs)
AWS Organizations Resource Control Policies (RCPs), introduced November 2024
Resource based policies
Identity based policies
Permission boundaries
Session policies (when using STS AssumeRole with inline policy)

A request is allowed only when every layer that applies to it says yes. The effective permission is the intersection of all permitting layers, not the union.

A request must get a "yes" from every applicable layer, one "no" anywhere ends the request, and an explicit deny ends it immediately.

What's Actually Happening.

AWS Organizations and the account hierarchy.

AWS Organizations is the service that groups AWS accounts into a tree. The root of the tree is the management account (formerly called the master account). Below it sit Organizational Units (OUs), named containers, like "Production", "Development", or "Security". Each OU can nest child OUs. At the leaves sit individual AWS accounts.

The management account has a hard AWS rule: SCPs never apply to it. This is a critical fact. The management account is trusted at the platform level and cannot be restricted by organization policy. Everything this implies, that the management account is a high value target, that you should do almost nothing in it, follows directly.

Why one account per environment? An account is the strongest isolation boundary AWS offers. IAM policies within an account can be misconfigured. VPC network controls can be bypassed. But an action in Account A fundamentally cannot touch Account B unless you have explicitly granted cross account access. Blast radius is bounded by the account boundary. The dominant pattern for serious organizations is: one account for each environment (dev, staging, prod), one account for the security tooling, one account for shared networking, all grouped into OUs with SCPs applied at the OU level.

SCPs attach at any level of this tree and apply to every account nested beneath, the management account itself is the one node they can never reach.

Service Control Policies (SCPs): the principal guardrail.

An SCP is a policy document, written in the same IAM JSON syntax, that you attach to the organization root, an OU, or an individual account. It acts as a maximum permissions boundary for all principals in that scope, every IAM user, every IAM role, every service linked role in every account under that attachment point.

SCPs do not grant permissions. They define the ceiling. Even if an IAM role in the account has with, the SCP can carve out whatever it wants. The effective permission is the intersection: whatever the SCP allows AND whatever the identity policy allows.

There are two SCP strategies:

Deny list (the default): AWS attaches a default FullAWSAccess SCP to every account and OU. You then add explicit Deny statements to block what you do not want. This is operationally simpler because new services are accessible by default.

Allow list: You remove FullAWSAccess and enumerate only what is permitted. This is maximally restrictive but operationally expensive, every new service requires a policy update.

For a region lockdown using a deny list, the SCP looks like this:

Notice NotAction rather than Action. The policy denies every action except the listed global services (IAM, Organizations, CloudFront, Route 53, etc. are global APIs that must be reachable from any region). This is the canonical AWS pattern for region restriction.

As of September 2025, AWS extended SCPs to support the full IAM policy language: conditions, individual resource ARNs, and NotAction with Allow statements. This was not available in earlier SCP syntax.

Resource Control Policies (RCPs): the resource guardrail.

Introduced in November 2024, RCPs are a sibling policy type to SCPs but work from the opposite direction. An SCP restricts what principals (identities) in your org can do. An RCP restricts what can be done to your resources, regardless of who the caller is.

The canonical use case: you want to ensure that no S3 bucket in your org can be accessed by a principal outside your organization, even if the bucket policy is misconfigured to be public. An SCP cannot solve this, SCPs only govern your own identities, not external callers. An RCP solves it:

RCPs currently support: Amazon S3, AWS STS, AWS KMS, Amazon SQS, and AWS Secrets Manager. As the service list expands, RCPs become an increasingly powerful complement to SCPs.

Permission boundaries: the developer role guardrail.

A permission boundary is an IAM managed or customer managed policy that you attach to an IAM role or user to set the maximum permissions that the identity can have from its identity based policies.

This is different from an SCP. An SCP applies to an entire account or OU and cannot be set by account administrators. A permission boundary is set per identity, you attach it when you create the role or user, and it can be set by anyone with or with the boundary ARN.

The classic use case: you want to let developers create IAM roles for their services, but you want to prevent any role they create from escalating beyond what the developer themselves is allowed to do. You enforce a permission boundary on developer roles and require them to pass the same boundary to any role they create. Even if a developer attaches AdministratorAccess to their Lambda role, the permission boundary is the ceiling, the Lambda can only do what the boundary allows.

The effective permission for a principal with a boundary is:

If the boundary does not allow S3 PutObject, the identity cannot perform S3 PutObject even if the identity policy grants it.

The full evaluation engine.

AWS evaluates every API call through the following logic. Understanding this precisely is what separates an expert from a competent engineer.

Step 1, Explicit deny anywhere. AWS checks every applicable policy (SCPs, RCPs, resource based, identity based, boundaries, session policies) for an explicit. If any policy at any layer says Deny for this action on this resource, the request is rejected immediately. No further evaluation. The error message is AccessDenied.

Step 2, SCP filter. Is there an SCP attached to the account's OU hierarchy that allows this action? If the account has the default FullAWSAccess SCP, all actions are allowed here. If a deny list SCP blocks the action, the request is denied (technically this would have been caught in Step 1 as an explicit Deny, but conceptually the SCP is evaluated as a guardrail before identity policies matter).

Step 3, RCP filter. Does an RCP attached to the OU hierarchy allow this action on this resource? Like SCPs, RCPs are evaluated as a guardrail over resource access.

Step 4, Resource based policy. Does a resource based policy (S3 bucket policy, KMS key policy, SQS queue policy, etc.) apply to this request? If the resource based policy grants the action directly to the caller's principal ARN or their account, it can short circuit the identity policy evaluation for same account calls. For cross account calls, both the resource based policy AND the identity based policy must allow.

Step 5, Identity based policy. Does the identity's attached policies allow the action?

Step 6, Permission boundary. If a boundary is attached, does it allow the action?

Step 7, Session policy. If the call is made using temporary credentials from STS AssumeRole with an inline session policy, does the session policy allow it?

For the request to succeed, there must be an allow path through every layer that applies. The absence of an explicit allow is an implicit deny. An explicit deny anywhere overrides all allows.

The cross account nuance. When Account A assumes a role in Account B:
Account B's SCP must allow the action.
Account B's trust policy (the resource based policy on the role) must allow Account A's principal.
Account A's identity policy must allow on the Account B role ARN.
Any permission boundary on the assumed role in Account B caps effective permissions.

All four of these must permit. This is the intersection rule made concrete.

Cross account access needs a "yes" from all four gates, Account A's own policy, Account B's trust policy, Account B's SCP, and Account B's boundary, not just one.

KMS key policies and encryption governance.

KMS is the one AWS service where the resource based policy (the key policy) is not optional, if you do not explicitly grant access in the key policy, no IAM identity policy can grant it. The key policy is the root of KMS authorization.

For customer managed keys (CMKs), the canonical setup is:
A key administrator statement granting the key owning account's admin roles.
A key usage statement granting application roles.
A cross account usage statement when another account's roles need to use the key.

For cross account KMS access, both the key policy in the key's account AND an IAM policy in the caller's account must allow the action. One without the other is insufficient.

Secrets Manager and Parameter Store.

AWS Secrets Manager stores secrets (database passwords, API keys, OAuth tokens) with automatic rotation, cross account sharing, and fine grained access via both resource policies and IAM policies. AWS Systems Manager Parameter Store is a lighter alternative, no automatic rotation, lower cost, two tiers (Standard and Advanced).

The access pattern for cross account secrets:
The secret's resource policy in Account A grants Account B's role.
If the secret is encrypted with a CMK, Account B's role must also have KMS permissions as described above.
Account B's IAM role policy must allow on the secret's ARN.

Detection services: GuardDuty, Config, Security Hub.

Amazon GuardDuty is a threat detection service. It continuously analyzes CloudTrail events, VPC Flow Logs, and DNS logs using ML models and threat intelligence to surface anomalous behavior: unusual API call patterns, cryptocurrency mining, compromised credentials calling from unexpected IP addresses. You enable it per region per account, but in a multi account org you designate a delegated administrator account, typically the security tooling account, and GuardDuty aggregates all findings there.

AWS Config is a configuration change recorder and compliance evaluator. It records every resource configuration change (an EC2 instance launched, a security group rule added, an S3 bucket ACL changed) and evaluates configurations against Config Rules. Rules can be AWS managed (e.g., ) or custom Lambda functions. Organizations Config aggregation gives a single pane of glass showing compliance status across all accounts.

AWS Security Hub is a findings aggregator and standards checker. It ingests findings from GuardDuty, Config, IAM Access Analyzer, Macie, Inspector, and third party tools, normalizes them to the AWS Security Finding Format (ASFF), and evaluates accounts against security standards: AWS Foundational Security Best Practices, CIS AWS Foundations Benchmark, PCI DSS. Like GuardDuty, it uses a delegated administrator in the security tooling account for org wide aggregation.

The three services complement each other: Config tells you what changed and whether it violates a policy; GuardDuty tells you if active behavior looks malicious; Security Hub gives you the cross account aggregated view with prioritized remediation.

The Workflow (copy this).

This walkthrough creates a minimal two account Organization, attaches a region denying SCP, and traces the evaluation chain. You need two AWS accounts and the ability to create an Organization. If you only have one account, you can simulate the SCP effect by reading the evaluation output from the IAM Policy Simulator with an explicit Deny attached to a role.

Phase 1: Set up the Organization.

1. Create the Organization from the management account.

ALL enables SCPs and RCPs. If you choose CONSOLIDATED BILLING, policy features are disabled.

2. Invite your second account.

Accept the invitation from the second account:

3. Create an OU under the root.

4. Move the second account into the OU.

Phase 2: Apply the region denying SCP.

5. Create the SCP policy document (save as ):

6. Create and attach the SCP.

7. Verify the SCP is effective from Account B. In Account B, attempt to launch an EC2 instance in. The call should fail with AccessDenied and the error will indicate it was blocked by an organization policy.

Phase 3: Create a permission bounded developer role.

8. Create the permission boundary policy in Account B (save as ):

9. Create the developer role with the boundary attached. Save trust policy as:

10. Attach a permissive identity policy to the role (broader than the boundary):

AdministratorAccess grants everything. The boundary allows only S3 and CloudWatch Logs. Effective permission is the intersection: only S3 and Logs actions work.

Phase 4: Trace the evaluation chain.

11. Assume the DeveloperRole from Account B.

Export the returned credentials as AWS ACCESS KEY ID, AWS SECRET ACCESS KEY, AWS SESSION TOKEN.

12. Test an allowed action (S3 ListBuckets, permitted by boundary and identity policy, in us east 1):

This should succeed.

13. Test a boundary blocked action (EC2 DescribeInstances, permitted by identity policy via AdministratorAccess, but not in boundary):

This should fail with AccessDenied. The layer that said no: permission boundary.

14. Test an SCP blocked action (S3 ListBuckets in eu west 1, permitted by identity policy and boundary, but SCP denies non approved regions):

This should fail with AccessDenied. The layer that said no: SCP.

15. Use the IAM Policy Simulator to confirm. In the AWS Console, navigate to IAM becomes Policy Simulator. Select the DeveloperRole from Account B. Test with set to. The simulator will show "denied" with the reason pointing to the SCP.

Produce the Artifact.

The completed artifact for this rung is a written evaluation trace for the three test calls in Phase 4. Format it like this for each call:

Request: in by DeveloperRole in Account B

Request: in by DeveloperRole in Account B

Request: in by DeveloperRole in Account B

Produce this trace for your specific setup. If any layer's actual policy differs from the example, update the trace accordingly. The trace is the proof artifact, not the infrastructure itself.

Pitfalls.

Forgetting that the management account ignores SCPs.
SCPs never apply to the management account, not even deny all policies. Operations performed from the management account are fully unconstrained by organization policy. Treat the management account as radioactive: use it only for organization management tasks (account creation, SCP administration, billing). Never deploy workloads there. Create a separate "infrastructure" or "platform" account for shared tools.

Fix: Use AWS Config Rules and CloudWatch Alarms in the management account to alert on any EC2 launches, IAM user creations, or workload looking activity. Enforce MFA and break glass access patterns.

Using in SCPs when you mean to use a deny list.
If you remove the default FullAWSAccess SCP and do not explicitly allow the services you need, you have accidentally created an allow list SCP with nothing in it, blocking everything for all accounts in scope.

Fix: When adopting a deny list strategy, never remove FullAWSAccess from any OU or account until you have verified a replacement allow list SCP is in place and tested. Prefer the deny list strategy unless you need airtight allowlisting.

SCPs blocking service linked roles and breaking AWS services.
AWS managed service linked roles (e.g., AWSServiceRoleForAutoScaling) perform actions on your behalf. If your SCP denies the actions those roles perform, even in an approved region, those services will silently fail or error.

Fix: Use the condition in SCPs to exclude service linked roles from deny statements:

Confusing permission boundaries with SCPs.
Both cap permissions but at different scopes. SCPs are org wide, set by org admins, and the account administrator cannot override them. Permission boundaries are per identity, set by account IAM admins, and apply only to that identity.

Fix: Use SCPs for org wide guardrails (region lockdowns, deny risky services, require encryption). Use permission boundaries for developer self service patterns where you want to let devs create roles without privilege escalation risk.

Missing the KMS key policy for cross account encryption.
If a role in Account B tries to use a CMK in Account A, an IAM policy in Account B granting is not sufficient. The key policy in Account A must also explicitly grant Account B's role (or Account B's root) access.

Fix: For every cross account CMK usage, verify both the key policy (in the key's account) and the IAM policy (in the caller's account) permit the action. Use the IAM Policy Simulator in the key's account to test cross account access.

Setting a permission boundary and then not enforcing it on child roles.
A developer role with a boundary can still call and create a child role without a boundary, then use that role to exceed the original boundary.

Fix: Add a condition to the permission boundary and to the identity policy:

This denies role creation unless the caller passes the required boundary.

Ignoring the difference between implicit deny and explicit deny in error messages.
Both produce AccessDenied errors, but the root causes are opposite. An implicit deny means nothing granted it. An explicit deny means something actively blocked it. GuardDuty and CloudTrail record the same error code for both.

Fix: Use CloudTrail + Athena or CloudWatch Logs Insights to inspect the errorCode and errorMessage fields of denied API calls. For the IAM evaluation engine, the relevant field in CloudTrail is additionalEventData. Also use the IAM Policy Simulator, it explicitly names the policy and layer responsible.

Enabling GuardDuty and Config without designating a delegated administrator.
If you enable GuardDuty independently in each account without org level delegation, findings are siloed per account and your security team has to log into every account separately.

Fix: In the management account, designate the security tooling account as the delegated administrator for GuardDuty, Security Hub, and Config:

Then from the security tooling account, enable auto enrollment of new accounts.

Terms Used.
AWS Organizations, The service that groups multiple AWS accounts into a tree hierarchy (root becomes OUs becomes accounts) and enables centralized policy management and billing.
Management account, The root level account of an Organization. SCPs never apply to it. Should be used only for org level administration, never for workloads.
Organizational Unit (OU), A named container within an Organization hierarchy. SCPs attached to an OU apply to all accounts and child OUs nested under it.
Service Control Policy (SCP), An organization level authorization policy that sets the maximum permissions available to principals (users and roles) in member accounts. Does not grant permissions; only restricts them.
Resource Control Policy (RCP), An organization level authorization policy (introduced November 2024) that sets the maximum permissions available for resources in member accounts, governing access by any principal, including external ones. Currently supports S3, STS, KMS, SQS, and Secrets Manager.
Permission boundary, An IAM managed policy attached to an IAM role or user that sets the maximum permissions that identity can obtain from its identity based policies. The effective permission is the intersection of identity policy and boundary.
Identity based policy, A policy attached to an IAM user, group, or role that grants or denies permissions for the identity performing actions.
Resource based policy, A policy attached to a resource (S3 bucket, KMS key, SQS queue, IAM role trust policy) that controls which principals can access it and how.
Session policy, An inline policy passed when calling, or similar. Caps the permissions of the resulting session to the intersection of the role's policies and the session policy.
Explicit deny, A policy statement with that immediately and unconditionally blocks the matched action. Overrides any number of allows elsewhere in the evaluation engine.
Implicit deny, The default outcome when no policy grants the requested action. Not caused by a Deny statement, just the absence of an Allow. Both produce AccessDenied errors but have different diagnostic paths.
Evaluation engine, The AWS authorization logic that processes every API call through all applicable policy layers and produces an allow or deny decision.
Customer Managed Key (CMK), A KMS key you create and control, as opposed to an AWS managed key. CMKs have an explicit key policy that governs all access, including cross account access.
Delegated administrator, An organization member account designated to manage a specific AWS service (GuardDuty, Security Hub, Config) on behalf of the entire organization, receiving aggregated findings from all accounts.
AWS Config, A service that records resource configuration changes and evaluates configurations against compliance rules across all accounts in an organization.
Amazon GuardDuty, A threat detection service that analyzes CloudTrail, VPC Flow Logs, and DNS logs to surface anomalous or malicious behavior.
AWS Security Hub, A findings aggregation and security standards evaluation service that consolidates results from GuardDuty, Config, Inspector, Macie, and third party tools.
AWS Secrets Manager, A service for storing, rotating, and retrieving secrets (database credentials, API keys). Supports resource based policies and cross account sharing.
AWS Systems Manager Parameter Store, A simpler secret and configuration store, lower cost than Secrets Manager but without native automatic rotation.
Deny list strategy, An SCP approach that keeps the default FullAWSAccess SCP and adds explicit Deny statements for disallowed actions. New services are accessible by default.
Allow list strategy, An SCP approach that removes FullAWSAccess and enumerates only permitted services. Maximally restrictive; requires active maintenance as new services are needed.

Going Deeper.

What to read and practice next:
AWS IAM Policy Evaluation documentation. The canonical source for the evaluation order. Read the section on cross account evaluation specifically.
AWS Organizations SCP evaluation. Explains how SCPs at multiple OU levels compose, every level in the path from root to account must allow.
AWS Security Blog: "How to use SCPs to set permission guardrails", Practical deny list and allow list examples from the AWS security team.
IAM Access Analyzer, A service that uses formal mathematical reasoning (Zelkova) to analyze resource based policies and identify resources shared externally or with excess permissions. An essential complement to manual policy review at scale.
AWS Control Tower, A higher level service that sets up a landing zone, a pre configured multi account structure with SCPs, Config Rules, CloudTrail, and account vending, on top of Organizations. If you are building from scratch, Control Tower is the operational starting point; Organizations + manual SCPs is the educational one.
Practice: Set up IAM Access Analyzer in Account B and observe which resources it flags as externally accessible. Then write an SCP that prevents new resource based policies from granting access outside the organization, and re run the analyzer.

Bridge to rung 9: You now have the governance and security layer that makes multi account architectures safe to operate. Rung 9, Resilience Architecture, asks the question of what happens when a Region or Availability Zone fails, and how you spread a system across accounts and Regions deliberately. The account boundaries you set in this rung are the containers that rung 9 will fill with active active and active passive patterns. The SCP region lockdown you just built is also the constraint that forces explicit decisions about which Regions your resilience architecture spans.


Part 13. Multi Az Vs Multi Region Resilience.

Resilience Architecture: Multi AZ vs Multi Region, Control Plane vs Data Plane.
How far do you spread, and what does it cost you?: Every resilience decision is a tradeoff between the blast radius you can survive, the consistency you can maintain, and the money you are willing to spend, and the control plane/data plane distinction is what keeps your recovery from failing at the worst possible moment.

Tier: Expert Lesson handle: Design and document a warm standby DR posture for a stateful app across two Regions: state the RTO/RPO, the replication mechanism, the failover trigger, and prove the failover path depends only on data plane operations, no control plane API call required to recover.

Intuition.

Imagine a hospital system with two campuses, Main Campus and the Satellite Campus twelve miles away. Every night, Main Campus replicates all patient records to Satellite. A skeleton crew and a small ward of pre made beds wait there, ready to receive patients.

If Main Campus has a burst pipe, the ambulances reroute. Satellite can admit patients immediately at reduced throughput, using the replicated records. No one needs to call the hospital administrator to authorize building a new ward, the beds already exist. That is warm standby.

Now picture a different failure: the hospital system's central scheduling software, the thing that authorizes bed assignments, goes down along with Main Campus. If your recovery plan requires that software to spin up the Satellite ward, you are stuck. The very tool you need to recover is part of what failed.

That is the control plane trap. AWS's own services, the APIs you call to provision EC2 instances, create Auto Scaling events, trigger Lambda invocations, have higher failure rates during broad incidents than the services that simply serve traffic. EC2's RunInstances API (control plane) is more fragile under large scale stress than an already running EC2 instance answering HTTP requests (data plane). A recovery plan that calls RunInstances during a regional event may fail at exactly the moment it must succeed.

The Well Architected Framework's REL11 BP04 distills this into one sentence: rely on the data plane, not the control plane, during recovery. Pre provision everything. Pre warm every resource. Use DNS, a data plane operation, to redirect traffic, not API calls to spin up new capacity.

What's Actually Happening.

The Fault Isolation Hierarchy.

AWS infrastructure is organized into a nesting of fault boundaries.

Availability Zones are the innermost boundary. Each AZ is physically distinct, independent power substations, separate cooling, independent networking, connected to other AZs in the Region over fully redundant, dedicated metro fiber. AWS designs them to be up to 100 km apart, close enough for single digit millisecond inter AZ latency (which enables synchronous replication) but far enough to prevent correlated physical failures. A tornado, flood, or power grid failure is unlikely to hit two AZs simultaneously. This is a hard engineering guarantee AWS has published and maintained.

A Region is a collection of three or more AZs sharing a common geography and a common set of AWS service endpoints. Critically, a Region also shares a control plane, the API surface through which you create, update, and delete resources. When a Region wide event occurs (not just one AZ, but the broader region level infrastructure), the control plane is more likely to be impaired than the data plane. The shared fate events that affect whole Regions, routing misconfigurations, software deployments with broad blast radius, extreme weather affecting multiple AZs at once, are rare but documented.

Cross Region is the outermost boundary. Two Regions are fully independent: separate control planes, separate power grids, separate physical infrastructure. This gives you the highest fault isolation, but at a cost: latency between Regions is measured in tens of milliseconds, replication is inherently asynchronous (unless you accept that latency), and every resource must be provisioned twice.

Each ring is a wider fault boundary at a steeper cost: AZs share nothing physical but sit 100km apart for sync replication; Regions share nothing at all, including the control plane you'd need to recover.

Control Plane vs Data Plane.

AWS services are split internally into two functional halves:

The control plane (sometimes called the management plane) handles CRUDL operations: Create, Read, Update, Delete, List. These are the API calls you make to provision resources. RunInstances, CreateBucket, UpdateAutoScalingGroup, DescribeInstances, all control plane. Control planes are optimized for consistency and correctness, not raw availability. They often rely on consensus systems, distributed metadata stores, and coordination mechanisms that are harder to keep available under unusual conditions.

The data plane handles the actual work: serving HTTP requests through a load balancer, routing DNS queries, reading and writing from a database, caching key lookups, receiving SQS messages. Data planes are optimized for high availability and low latency. They are architecturally simpler, they serve traffic that was already configured, without needing to reach consensus about new configuration.

The implication: an ALB that is already running will continue routing traffic during a control plane impairment. But if your DR plan says "spin up new ALB targets in the standby Region," you are making a control plane call to provision those targets, and that call may fail when you most need it.

Static stability (REL11 BP05) is the architectural response: design your system so that it can operate through any single dependency failure using pre existing resources, without requiring control plane calls to respond to an event. The capacity exists before the event. The routing decision is pre wired. Recovery is purely a matter of redirecting traffic.

The DR Spectrum.

AWS defines four canonical recovery strategies along a cost/recovery speed axis:

Backup and Restore is the simplest and cheapest. You snapshot your data regularly (S3, RDS automated backups, EBS snapshots) and replicate those backups cross region. In a disaster, you provision everything from scratch in the recovery Region. RTO is measured in hours to days. RPO matches your backup interval, potentially hours of data loss. Cost is low: you pay for storage, not for running infrastructure. This is appropriate for non critical workloads where extended downtime is acceptable.

Pilot Light keeps a minimal core always running in the recovery Region, specifically, the parts that take longest to provision or that hold state. For a typical web application, that means a database replica is running and replicating continuously, but the compute tier (EC2, Lambda, containers) is not running. In a failover, you light the pilot: you point DNS at the recovery Region, and you use IaC or automation to provision the compute layer. RTO is measured in tens of minutes to an hour or two (limited by compute provisioning time). RPO is seconds to low minutes (limited by replication lag). Cost is moderate: you pay for the standby database but not idle compute.

Warm Standby goes further: the recovery environment is fully provisioned and running at reduced capacity, processing no real traffic but able to do so immediately. The database is a live replica. The application tier has running instances behind a load balancer. All you need to do is scale up and shift DNS. RTO drops to minutes. RPO can be seconds or better, depending on the replication mechanism. Cost is meaningfully higher, you are paying for a second, smaller version of your production environment.

Active Active runs full production load in both (or more) Regions simultaneously. Traffic is distributed across Regions by latency based or weighted DNS. Both Regions write to state, which means you need a data store that handles multi region, multi master writes, DynamoDB Global Tables being the canonical AWS example, with Aurora Global Database as an option under specific consistency constraints. RTO approaches zero (the surviving Region was already handling traffic). RPO can approach zero with multi region strong consistency, though at additional latency cost. Cost is the highest: you pay for full production capacity in every Region.

Data Consistency and the Cost of Multi Region.

The hardest problem in multi region architecture is not networking or capacity, it is data consistency under concurrent writes.

When a single Region handles all writes, consistency is straightforward: your database has one authoritative writer. When you go active active, both Regions accept writes, and the replication between them introduces a window where the two regions hold divergent state. Conflict resolution strategies, last write wins, application level vector clocks, avoid conflict design patterns, all impose cognitive overhead and correctness constraints on your application code.

DynamoDB Global Tables, as of June 2025, offers multi Region eventual consistency (MREC) and multi region strong consistency (MRSC). MRSC synchronously replicates writes to at least one other Region before returning success, giving you consistent reads across regions, but at the cost of additional write latency proportional to the inter region network round trip. MREC replicates asynchronously and resolves conflicts with last write wins, which is acceptable for many workloads but requires your application to be designed around it.

Aurora Global Database replicates storage level changes from the primary Region's writer to secondary Regions with typical lag under one second, giving you an RPO of roughly one second for unplanned failures. Its managed planned failover (for scheduled maintenance or tested DR drills) achieves RPO of zero by synchronizing before promoting the secondary. The secondary cluster is read only under normal conditions and must be promoted to accept writes, a process that itself involves control plane operations, which is why you should rehearse this path and ideally pre automate it.

Route 53 and the Data Plane Failover Principle.

Route 53 is a global, highly available DNS service. Its query answering path is a data plane, DNS resolvers around the world are simply returning IP addresses they already know. Route 53 health checks poll your endpoints and, when a health check fails, suppress the record for the unhealthy endpoint, causing resolvers to return the healthy address instead.

The important architectural property: updating which record is returned is a data plane operation. Route 53 does not need to provision new infrastructure when a health check trips, it just changes the answer it serves from a pre loaded routing policy. This is why health check driven DNS failover is the canonical tool for static stability preserving multi region recovery.

Route 53 Application Recovery Controller (ARC) is a more sophisticated evolution of this pattern. ARC manages routing controls, on/off switches for traffic, hosted on a cluster of five regional endpoints designed to be available even during broad AWS failures. A routing control is linked to a Route 53 health check. Flipping the routing control (via any of the five cluster endpoints) changes the health check state, which changes DNS resolution, which redirects traffic. Crucially, the routing control cluster is a data plane, it serves reads and writes against pre existing state. The DNS redirection itself is a data plane operation. No new resources are provisioned. ARC also supports safety rules, guardrails that prevent you from accidentally turning off all Regions simultaneously during a failover.

TTL matters here. If your DNS record has a TTL of 300 seconds, clients may keep hitting the failed endpoint for up to five minutes after Route 53 stops returning it. For warm standby DR, a TTL of 60 seconds on your top level failover records is a reasonable balance between DNS caching performance and failover speed. During a live failover, you cannot retroactively lower TTL, the cached value is already in resolvers. Set it low before you need it.

Why Multi Region Is Expensive and Hard.

Going multi region is not just "twice the cost." The compounding costs are:

Infrastructure duplication. Every stateful service, database clusters, caches, message queues, secrets, certificates, must exist in both Regions. Managed services like RDS and ElastiCache charge by the hour whether or not they are serving production traffic.

Data transfer costs. Replication traffic between Regions crosses the internet backbone (or AWS's private backbone for some services). The volume can be significant for write heavy workloads. Check current AWS pricing for cross region data transfer rates, which vary by source and destination Region.

Operational complexity. IaC stacks, deployment pipelines, and monitoring must all be Region aware. Secrets must exist in both Regions' Secrets Manager or Parameter Store. IAM roles must be replicated or designed to work cross region.

Latency impact on active active writes. If your application is active active and uses MRSC or synchronous cross region replication, every write waits for cross region acknowledgment. Inter region latency between, say, us east 1 and us west 2 is roughly 60, 80ms. That is a meaningful tail latency hit for any synchronous write path.

Consistency trade offs. Asynchronous replication means your recovery Region may lag behind by seconds. If you failover and the customer's most recent order hasn't replicated yet, you have data inconsistency. Your application and operations runbook must account for this.

For most workloads at most stages, multi AZ within one Region is the right default: it covers the failure modes that are orders of magnitude more common (single AZ loss), at a fraction of the cost, with synchronous replication that gives you zero RPO for database writes. Go multi region when your business SLA demands an RTO and RPO that multi AZ cannot deliver, or when a regulatory requirement specifies geographic redundancy across distinct infrastructure domains.

The Workflow (copy this).

This procedure walks you through designing and documenting a warm standby DR posture for a stateful web application. Use it as a live exercise during an architecture review or as a design template for a real system.

Step 1: Characterize the workload

Write down, in plain language:
What does this application do?
What is the business cost of one hour of downtime? One day?
What is the business cost of losing one minute of transaction data? One hour?

These answers drive every subsequent decision. Be specific. "We can tolerate 30 minutes of downtime and 5 minutes of data loss" is a design constraint. "We need high availability" is not.

Step 2: Choose your RTO and RPO targets

Based on the business characterization above, commit to numbers:
RTO target: maximum acceptable time from incident detection to service restoration
RPO target: maximum acceptable data loss measured in time

Match these to the DR strategy they imply:
RTO hours / RPO hours becomes backup and restore
RTO 1, 2 hours / RPO minutes becomes pilot light
RTO minutes / RPO seconds becomes warm standby
RTO seconds / RPO seconds becomes active active

Step 3: Select your recovery Region

Choose a secondary Region that is geographically distinct from your primary. For a primary in us east 1, a common choice is us west 2 or eu west 1. Ensure the services you depend on are available in the target Region (not all services are available in all Regions). Pre deploy your VPC, subnets, security groups, and IAM roles in the secondary Region now, before you need them.

Step 4: Design your state replication

For each stateful service in your architecture, identify the replication mechanism and its lag:
RDS Multi AZ (same Region): synchronous, 0 RPO within the Region. Does not protect against Region loss.
Aurora Global Database (cross region): asynchronous storage replication, typical lag 1 second, RPO 1 second.
RDS cross region read replica: asynchronous, replication lag depends on write volume, RPO typically seconds to low minutes.
DynamoDB Global Tables MREC: asynchronous, eventual consistency, RPO seconds.
DynamoDB Global Tables MRSC: synchronous to at least one other Region, RPO 0, additional write latency.
S3 Cross Region Replication (CRR): asynchronous, typically seconds to minutes, does not replicate deletes by default (configurable).
ElastiCache: no native cross region replication; rebuild from source of truth on failover, or accept the cache being cold.

For warm standby with a target RPO of seconds, Aurora Global Database or RDS cross region read replica is the standard choice.

Step 5: Pre provision the standby compute tier

In the recovery Region, deploy your application stack at reduced capacity:
An ALB in the recovery Region VPC, with a target group.
An Auto Scaling Group (ASG) with a minimum capacity of 2 instances (one per AZ), using your standard AMI and launch template.
The instances should be running and passing health checks, but serving no real traffic.

The ASG minimum 2 is critical. During a real DR event, you do not want to rely on ASG scale out (a control plane operation involving the EC2 fleet API) to bring up your first instances. They must already exist. During scale up after failover, the control plane has time to stabilize; the first response must be data plane only.

Step 6: Configure Route 53 for failover routing

Create a Route 53 hosted zone (if you don't already have one) with:
A primary routing record (type A, Alias to your primary Region's ALB) with a health check attached and a Failover routing policy set to PRIMARY.
A secondary routing record (same name, Alias to your recovery Region's ALB) with Failover routing policy set to SECONDARY.
Set TTL on both records to 60 seconds.

Route 53 health checks should check a meaningful endpoint, on your application, not just whether TCP port 443 is open. The health endpoint should verify the application can reach its database and return a 200 only if the application is genuinely functional.

If you require manual control over failover (rather than automatic health check driven DNS), consider Route 53 ARC routing controls in front of these health checks. ARC lets you explicitly flip a switch to failover rather than relying on automated health check evaluation alone, useful when you want human in the loop confirmation before redirecting production traffic.

Step 7: Automate the database promotion

When the primary Region fails, your Aurora Global Database secondary cluster must be promoted to become a read write cluster. Document and automate this step:
Use an AWS Systems Manager (SSM) runbook or a Lambda function that calls the Aurora API (a control plane call, acknowledge this).
Accept that database promotion requires a control plane call. This is unavoidable for Aurora. What you can control is whether this automation is pre built, tested, and runbook documented, so that it runs in minutes rather than requiring manual portal navigation under stress.
After promotion, update any application level DB connection strings if they were pointing to the primary cluster endpoint by name rather than going through Route 53 or a DNS CNAME.

Step 8: Document and test the failover runbook

Write, in numbered steps, exactly what happens during a failover. Include:
How the incident is detected (CloudWatch alarm, manual observation, pager alert).
Who is authorized to declare a failover event.
The exact commands or console steps to promote the Aurora secondary.
Verification: how do you confirm the recovery Region is serving traffic correctly?
Failback: how do you return to the primary Region once it recovers (planned switchover, not another unplanned failover)?

Run a DR drill at least annually. Measure actual RTO and RPO during the drill. The first time you discover your runbook is incomplete should not be during a production incident.

Produce the Artifact.

Fill in the following template for your application. This is the deliverable that proves this rung.

Warm Standby DR Design.

Date:
Author:
Primary Region:
Recovery Region:
RTO and RPO Targets.
Architecture Summary.

Brief description of the application: what it does, key stateful components (databases, caches, queues), approximate write throughput.
Replication Mechanism.

Adjust rows for your actual architecture.
Pre Provisioned Standby Resources (Recovery Region).

Confirm each item exists and is running in the recovery Region before a DR event:
VPC with subnets in at least 2 AZs
Security groups mirroring primary Region
ALB with listener on port 443, ACM certificate for the domain
Target group with health check on
Auto Scaling Group: min=2, desired=2, max=10, using current production AMI
EC2 instances passing health checks (traffic = 0, but running)
IAM roles and instance profiles
Secrets Manager entries (DB credentials, API keys), replicate via cross region secret replication
Aurora Global Database secondary cluster (read only)
Parameter Store entries for environment specific config
Failover Trigger.

Detection mechanism: CloudWatch Alarm on primary Region ALB for 2 consecutive 1 minute periods, firing a PagerDuty/SNS notification.

Decision authority: On call engineering lead (manual gate before DNS flip).

Automation: SSM Runbook, pre tested, requires one human approval step.
Failover Path, Data Plane Operations Only.

The following steps require no new resource provisioning (no control plane calls to create resources):

Design intent: Steps 1, 3 complete in under 2 minutes using only data plane operations. Traffic is flowing before the database promotion (step 4) completes. The application serves read traffic and queues writes (or returns a degraded mode response) during the brief database promotion window.

Why steps 4, 5 are acceptable here: Database promotion (step 4) is a control plane call, but it is pre scripted and idempotent. The first traffic response (steps 1, 3) does not depend on it. Scale out (step 5) runs after traffic is already flowing; the two pre warmed instances (min=2) handle reduced capacity until it completes.

Traffic starts flowing within 2 minutes on data plane steps alone (1, 3); the control plane calls (4, 5) run in parallel afterward, not as a blocking prerequisite.
Estimated RTO Breakdown.
Failback Plan.

Once the primary Region is healthy:
Verify primary Region infrastructure is stable.
Use Aurora Global Database managed planned failover (RPO=0) to promote primary Region back to writer.
Drain recovery Region traffic gradually using Route 53 weighted routing (90/10, then 100/0).
Verify application health on primary.
Reset Route 53 to primary only routing.
Scale recovery Region ASG back to warm standby min=2.

Pitfalls.

Pitfall 1: Relying on Auto Scaling to spin up the first instances during a failover.

If your warm standby ASG has min=0 or desired=0, the first thing that happens during failover is a burst of RunInstances API calls. During a large scale AWS event, the EC2 control plane may be impaired. You get stuck waiting for instances that cannot launch.

Fix: Set min=2 (or whatever your minimum viable capacity is) in your standby ASG. The instances cost you money, but they are insurance, not waste.

Pitfall 2: DB connection strings hardcoded to the primary Region endpoint.

After Aurora Global Database promotion, the secondary cluster has a new writer endpoint. If your application is configured with a literal endpoint hostname from the primary Region, it will fail to connect after failover.

Fix: Use a CNAME or Route 53 record you control for the DB endpoint, and update it during failover. Or use Aurora's writer endpoint through a discoverable DNS name that updates as part of the promotion. Test this path in your DR drill.

Pitfall 3: High DNS TTL on the failover record.

You set up perfect health check driven failover, but your A record has TTL=3600. When the primary fails, resolvers worldwide continue returning the failed IP for up to an hour.

Fix: Set TTL to 60 seconds on any record that participates in failover logic. Do this before you need it, you cannot reduce TTL retroactively on a cached record.

Pitfall 4: Never testing the DR runbook.

You have a warm standby environment. You have a runbook. You have never run it. The first time the Aurora promotion command runs is during a 2am production incident.

Fix: Run a full DR drill, actual traffic failover to recovery Region, real database promotion, at least once a year. Measure RTO and RPO from the drill. Update the runbook with what you learn. Some organizations run quarterly partial drills (DNS failover only, without promoting the database) to verify the traffic switching path.

Pitfall 5: Treating multi region as a substitute for multi AZ.

Multi AZ failures (a single AZ going down) are far more common than Region wide events. If your architecture does not survive an AZ loss, you need to fix that first. Adding cross region replication on top of a single AZ primary does not help you during the common case.

Fix: Ensure your primary Region architecture is already multi AZ: RDS Multi AZ or Aurora with multi AZ writer, ALB across at least 2 AZs, ASG spanning at least 2 AZs. Multi region is the outer ring of defense, not the first.

Pitfall 6: Active active without designing for write conflicts.

You deploy DynamoDB Global Tables in active active mode because "zero RTO sounds good." You do not design around the eventual consistency model. Six months later, a customer writes in two Regions simultaneously and one write silently wins last write wins, losing an order.

Fix: If you choose active active, architect your write paths to avoid conflicts, route a given user's writes to a single Region (with failover), use MRSC for workloads that require strong consistency (accepting the latency penalty), or design your data model so that concurrent writes on the same item are impossible.

Pitfall 7: Forgetting non database state.

You replicate your RDS database. You forget that your application also stores session tokens in ElastiCache, uploads to an S3 bucket that is not configured with CRR, and has secrets in Secrets Manager that were never replicated to the recovery Region.

Fix: Inventory every piece of state the application writes and reads, not just the primary database. For each piece: what is the replication mechanism, what is the lag, what is the failover behavior? S3 CRR covers object storage. ElastiCache requires either accepting a cold cache or designing the application to rebuild it. Secrets Manager has native cross region replication, enable it.

Terms Used.
Availability Zone (AZ): A physically distinct data center or cluster of data centers within a Region, with independent power, cooling, and networking. The primary fault isolation boundary within a Region.
Region: A geographic area containing three or more AZs, connected by high bandwidth private networking. Regions share a control plane and are the unit at which most AWS services are provisioned.
Control plane: The API surface for creating, updating, deleting, and listing AWS resources (CRUDL). Examples: RunInstances, CreateBucket, UpdateAutoScalingGroup. Optimized for consistency; less available than the data plane during broad failure events.
Data plane: The serving path that delivers the actual service to end users, answering DNS queries, routing HTTP traffic, reading database rows, serving cached values. Optimized for high availability and low latency. Pre existing resources serve traffic without needing control plane calls.
Static stability: An architectural property where the system can survive any single dependency failure using only pre existing resources, without requiring control plane operations to respond to the event.
REL11 BP04: Well Architected best practice: "Rely on the data plane and not the control plane during recovery." Pre provision capacity; use DNS for traffic switching; avoid provisioning new resources as part of the recovery path.
RPO (Recovery Point Objective): The maximum acceptable amount of data loss, expressed as a time window. "RPO of 30 seconds" means you can lose at most 30 seconds of transactions.
RTO (Recovery Time Objective): The maximum acceptable duration of service downtime, measured from incident start to service restoration.
Backup and Restore: DR strategy with highest RTO/RPO (hours) and lowest cost. Restores from snapshots/backups in a new Region from scratch.
Pilot Light: DR strategy where only the stateful core (database replica) runs continuously in the recovery Region. Compute is provisioned during failover. RTO: tens of minutes to 2 hours.
Warm Standby: DR strategy where a scaled down but fully functional environment is always running in the recovery Region. RTO: minutes. RPO: seconds.
Active Active: DR strategy where both Regions serve production traffic simultaneously, with shared or replicated state. RTO: seconds. RPO: near zero (with strong consistency). Highest cost and complexity.
Aurora Global Database: Amazon Aurora feature that replicates storage level changes from a primary Region to one or more secondary Regions with typical lag under one second. Secondary clusters are read only until promoted.
DynamoDB Global Tables: DynamoDB feature providing multi active replication across Regions. Supports MREC (eventual consistency, low write latency) and MRSC (strong consistency, higher write latency, available as of June 2025).
Route 53 Application Recovery Controller (ARC): AWS service providing routing controls, on/off switches for traffic between Regions, backed by a highly available five endpoint cluster. Enables precise, human controlled or automated DNS based failover with safety guardrails.
S3 Cross Region Replication (CRR): S3 feature that asynchronously copies objects from a source bucket to a destination bucket in a different Region. Requires versioning enabled on both buckets.
DNS TTL (Time to Live): How long DNS resolvers and clients cache a record before re querying. Low TTL (60 seconds) enables faster failover at the cost of more DNS queries under normal operation.
Managed planned failover (Aurora): An Aurora Global Database operation that synchronizes the secondary before promoting it, achieving RPO=0 for scheduled failovers and DR drills.
DR drill: A scheduled test of the disaster recovery runbook in which the actual failover path is executed, including DNS switching and (optionally) database promotion, to measure real RTO and RPO and validate runbook completeness.

Going Deeper.

What to read:
AWS Well Architected Reliability Pillar whitepaper, specifically REL10 (deploy to multiple locations), REL11 (withstand component failures), and REL13 (planning for recovery). Available at the AWS Well Architected Framework documentation.
AWS whitepaper: Disaster Recovery of Workloads on AWS: Recovery in the Cloud, the canonical reference for all four DR strategies with architecture diagrams.
AWS whitepaper: AWS Fault Isolation Boundaries, explains in detail how AZs, Regions, cells, and shufflesharding bound the blast radius of failures.
Route 53 ARC documentation: Getting started with multi Region recovery in Amazon Application Recovery Controller.
AWS Blog: Pilot light with reserved capacity: How to optimize DR cost using On Demand Capacity Reservations, a useful refinement that reduces RTO of pilot light without full warm standby cost.

What to practice:
Deploy the warm standby template from this lesson's artifact section for a real (even toy) application. Actually run the failover drill: flip the DNS, promote the database, measure how long it takes.
Study the Aurora Global Database Workshop on AWS Well Architected Labs.
Experiment with Route 53 ARC routing controls and safety rules, the console walkthrough makes the data plane nature of the failover mechanism concrete.

Bridge to Rung 10:

You now understand how far to spread a system and what it costs. The final rung asks a harder question: what happens when AWS itself fails in unexpected ways, not the AZ you planned for, but the service you assumed was always available, and how do you prove from logs what actually happened? That demands everything you have built in this guide: identity (who called what API), networking (where the traffic went), state (what was lost), and resilience posture (what held). The capstone is reading the CloudTrail log and the service health dashboard together to reconstruct the event, assign blame, and design the fix.


Part 14. Platform Failure Modes And Forensics.

Knowing the Platform's Own Failure Modes, and Reading the Log.
The capstone skill: You no longer just build on AWS, you understand how AWS breaks and can prove from logs exactly what happened.

Tier: Master Lesson handle: Run a forensic CloudTrail investigation to reconstruct the API call lineage behind a security or change event, AND given a regional outage scenario, identify which of your dependencies sit on the failing control plane vs the surviving data plane, then write the one paragraph root cause and the architectural change that removes the dependency.

Intuition.

Imagine you are a structural engineer, not just an architect. An architect designs the building. A structural engineer understands how the building actually fails, which load paths collapse under which conditions, which connections are the weak points, and how a failure in one column propagates to adjacent spans. The architect trusts the building; the structural engineer can read the forensic report after the earthquake and tell you exactly which bolt gave out first.

That is what this rung is about. After nine lessons you can design sophisticated systems on AWS. Now you learn how the platform itself fails, why those failures cascade in non obvious ways, and how to read the audit trail afterward with enough precision to reconstruct the exact sequence of events, whether the event was a security breach, an accidental deletion, or a service outage that started in a DNS race condition and degraded 140 services over fourteen hours.

The core mental model has two parts:

Part 1, The control plane is not the data plane. Once you have provisioned a resource, running it does not require the control plane. An EC2 instance does not call the EC2 control plane to keep sending packets. An Auto Scaling group does not call the Auto Scaling API to keep routing traffic through a load balancer that has already been configured. The data plane is the thing that moves your bytes at runtime. The control plane is the thing you use to change configuration. Control planes fail more often than data planes (they have more moving parts), and when they fail, your existing resources can keep running, if you designed for it. If you did not, even a brief control plane impairment becomes an outage.

Part 2, CloudTrail is the system of record. Every API call against every AWS service generates a CloudTrail event. That event records who called it (the full identity chain: IAM user, assumed role, federated identity), from where (IP address, user agent), what they asked for, what AWS responded, and when. If something changed in your infrastructure, a security group was opened, a key was deleted, a bucket was made public, CloudTrail has the receipt. Your job as a staff engineer is to know how to read that receipt quickly and precisely.

What's Actually Happening.

How AWS Itself Fails: The Architecture of an Outage.

AWS services are not monolithic. Each service is itself a distributed system with a control plane and a data plane. The control plane handles create/modify/delete operations and the internal management machinery (auto placement, DNS registration, health check updates). The data plane handles the actual traffic: serving S3 objects, routing packets, evaluating Lambda invocations.

The us east 1 concentration problem. The US East (N. Virginia) region is not just a region, it is where many of AWS's global control planes are physically anchored. IAM, STS, Route 53, CloudFront, the AWS management console authentication path, and several internal AWS control services run primarily from us east 1. When us east 1 degrades, the blast radius is not limited to workloads in us east 1. It reaches customers in eu west 1 who suddenly cannot assume IAM roles, customers using CloudFront distributions that cannot update their origin mappings, and Route 53 resolution that behaves inconsistently for global records.

The October 2025 DynamoDB DNS cascade. The most instructive recent example: in October 2025, AWS experienced a 14+ hour degradation in us east 1. The root cause was a subtle DNS race condition in DynamoDB's internal management system. DynamoDB is not just a customer facing database, it is also a foundational internal service that dozens of AWS services use for their own control plane state. When the DNS management layer misbehaved, it caused a cascade: services that needed to resolve internal DynamoDB endpoints for their own bookkeeping began failing. This spread to EC2, Lambda, ECS/EKS, NLB, and over 140 downstream services. The outage affected an estimated 30, 40% of global AWS workloads, not because those workloads used DynamoDB directly, but because the services they did use depended on it internally. The lesson: AWS's own internal service dependencies are invisible to you, but they determine your blast radius.

A single internal DNS race in one region's DynamoDB control plane cascaded through hidden service to service dependencies to degrade 140+ services worldwide, none of it visible from outside AWS.

Hidden cross service dependency chains. Every managed AWS service has a control plane that depends on other AWS services internally. Lambda's scaling machinery calls internal services to place function containers. RDS failover calls Route 53 to flip the CNAME on your endpoint. EKS calls EC2 APIs to provision and register nodes. You cannot enumerate all of these dependencies from the outside, AWS does not publish them in full detail. What you can do is classify your own architecture's external facing dependencies into the two categories that matter: control plane only (you need this to make configuration changes) and data plane (you need this for live traffic). Then design so that live traffic never depends on control plane availability at runtime.

The Control Plane / Data Plane Split in Practice.

Here are the concrete survivability rules for common services:

The practical upshot: if your application assumes an IAM role at runtime on every request (rather than at startup, caching the credentials until they expire), a us east 1 IAM degradation will break your application in eu west 2. This is not hypothetical, it is a pattern that bit many teams during the October 2025 event.

Static Stability: The Design Pattern That Prevents This.

Static stability means your system can survive in its current state without making any control plane calls. The goal is to reach a "steady state" before a failure and then coast through it without needing the control plane to do anything new.

Concrete practices:
Pre provision capacity before you need it. Do not rely on Auto Scaling to add new instances during an outage, provision enough to handle peak load already running.
Cache credentials aggressively. AWS SDKs cache IAM credentials until shortly before they expire. Do not call STS inside a hot request path. Warm your credential cache at startup.
Hard code AMI IDs and configuration into launch templates rather than calling SSM Parameter Store to look them up at launch time. If Parameter Store is degraded, your ASG cannot launch new instances.
Use Route 53 TTLs deliberately. For DNS records that point to application endpoints, a TTL of 60 seconds means every record change takes 60 seconds to propagate, but it also means resolvers have cached the current answer for up to 60 seconds after a control plane issue. Know your TTLs; they are your grace period.
Gateway endpoints for S3 and DynamoDB. Gateway endpoints do not go through NAT or any intermediate service, they route directly within the AWS network fabric. They also eliminate a control plane dependency (NAT Gateway itself) from your data path.
Avoid required calls to metadata service (IMDS) or Secrets Manager in the hot path. Fetch credentials and secrets at cold start, cache them, refresh on a background thread.

CloudTrail: The System of Record.

CloudTrail records every API call made against an AWS service in your account (and, with AWS Organizations, across all accounts). It is the authoritative log for four things: security forensics, operational root cause analysis, compliance audit, and change management.

Management events vs. data events. This distinction determines what you are paying for and what gaps you have.
Management events (also called "control plane events" in the CloudTrail documentation) record operations that create, modify, or delete AWS resources: RunInstances, CreateBucket, PutBucketPolicy, DeleteSecurityGroup, AssumeRole, CreateUser, AttachRolePolicy. These are logged by default when you create a trail, you get them for free (no per event charge beyond storage).
Data events record individual operations on or within a resource. They are off by default because a busy S3 bucket can generate millions of events per hour. You pay per event for data events. Enable them only where you need the visibility, typically S3 buckets holding sensitive data, DynamoDB tables with audit requirements, and Lambda functions whose invocation history matters for compliance.

Advanced event selectors (the current best practice, superseding basic event selectors) let you filter with precision: include only on a specific bucket ARN, include only Lambda invocations for functions matching a tag, exclude GetObject calls from a known read heavy service account to reduce noise and cost.

CloudTrail Insights. As of late 2025, CloudTrail Insights expanded to cover data events, not just management events. Insights establishes a normal baseline of API call rates and alerts when it detects anomalous spikes or droughts. This is useful for catching credential misuse early: if an IAM role that normally makes 10 AssumeRole calls per hour suddenly makes 10,000, Insights fires an event.

The event anatomy. Every CloudTrail record is a JSON object. The fields that matter most for forensics:

From this single record you can answer: an IAM user named alice in account, using long term access key AKIA., from IP (not using MFA), assumed a cross account role granting CrossAccountAdmin privileges in account at 14:32 UTC. The temporary credentials she received expire at 20:32. Everything that happens in account under session name in that window is attributable to this one event.

The role chain. When a human assumes Role A, and Role A's code then assumes Role B, and Role B calls EC2 to delete an instance, CloudTrail records three events, the two AssumeRole calls and the TerminateInstances call. The third event's userIdentity field contains a sessionContext.sessionIssuer pointing back to Role B, and if you query the accessKeyId in that event you can trace it back through the chain. This is the "API call lineage" the lesson handle refers to: reconstructing the full causal chain from a final action back to the original human identity.

Three separate CloudTrail events, chained by sessionIssuer, let you walk backward from the final destructive call to the original human identity.

Querying CloudTrail with Athena. The standard pattern for forensic investigation:
CloudTrail delivers logs as gzipped JSON to an S3 bucket, organized by.
You create an Athena table pointed at the bucket using the CloudTrail partition projection format.
You query with SQL.

The Athena table schema for CloudTrail has the useridentity column as a nested struct. To query it correctly use dot notation:

What CloudTrail does not capture. CloudTrail records the API call, not the payload. If someone calls PutObject to upload a file, CloudTrail records that the call happened, but not the file contents. Similarly, CloudTrail records RunInstances but not the commands that were later run inside the instance (that's CloudWatch Logs / Systems Manager Session Manager). And CloudTrail has a delivery lag, events typically appear in S3 within 15 minutes, but can be delayed. For real time alerting, use EventBridge rules on CloudTrail events rather than polling S3.

CloudTrail Lake (note: review AWS current offerings). AWS introduced CloudTrail Lake as a managed event data store with SQL query capabilities. As of mid 2026 AWS announced changes to CloudTrail Lake's availability for new customers, check current AWS documentation before designing around it. The S3 + Athena pattern remains a reliable, well supported alternative.

Cost Forensics: The Classic Traps.

A staff engineer is also responsible for knowing when the bill is telling you something architecturally wrong. The three most common cost surprises in AWS bills are all networking related:

Trap 1: NAT Gateway data processing + cross AZ stacking. NAT Gateway costs in us east 1 are approximately $0.045/hour per gateway (roughly $32/month just to exist) plus $0.045/GB of data processed. For traffic that exits to the internet, you also pay egress ($0.09/GB), making internet bound traffic cost approximately $0.135/GB total when routed through NAT. The cross AZ multiplier makes this worse: if you have one NAT Gateway in AZ a and EC2 instances in AZ b sending traffic through it, each byte crosses an AZ boundary ($0.01/GB per direction) before hitting the NAT Gateway, and then again on the return path. High throughput applications in a three AZ architecture with centralized NAT commonly generate thousands of dollars per month in avoidable cross AZ charges alone.

Fix: Deploy one NAT Gateway per AZ (eliminates cross AZ charges for internet traffic), and add Gateway VPC Endpoints for S3 and DynamoDB (free, eliminates NAT processing charges for those services entirely). Gateway endpoints are the highest ROI single change in most AWS cost audits.

Trap 2: Cross AZ data transfer in general. Any traffic that crosses an AZ boundary costs $0.01/GB per direction, this includes EC2 to EC2 traffic, traffic between services in different AZs, and traffic between a load balancer and its targets in different AZs. For high throughput services (ML training jobs, data pipelines, real time analytics), this is a meaningful cost. Interface VPC Endpoints for other AWS services ($0.01/GB) are still cheaper than routing through NAT ($0.045/GB).

Fix: Use Availability Zone affinity where latency permits (e.g., placement groups, AZ aware traffic routing). Understand your inter AZ traffic topology before you scale.

Trap 3: Idle provisioned capacity. RDS instances, ElastiCache clusters, Redshift nodes, and EC2 Reserved Instances all charge whether you use them or not. The most expensive word in AWS is "provisioned." DynamoDB provisioned capacity, Kinesis shards, and NAT Gateways (hourly charge regardless of traffic) all accumulate cost in silence. A single forgotten db.r5.4xlarge RDS instance running at 2% CPU costs over $1,000/month.

Fix: Use Cost Explorer's "Idle Resources" recommendations, set up AWS Budgets with anomaly detection alerts, and build the habit of tagging every resource with an owner and project so idle resources have an accountable team.

The cost forensic workflow. When you see an unexpected charge in the AWS bill:
Open Cost Explorer, group by Service, then by Usage Type within that service.
The Usage Type string is the key: is cross AZ; is NAT processing; is internet egress.
For S3 costs, enable S3 Storage Lens and look at request counts by operation, LIST calls from misconfigured clients are a common culprit.
For unexpected Compute costs, check CloudTrail for RunInstances events you did not author, unexplained capacity is a security signal as much as a cost signal.

What AWS Will and Won't Tell You in a Post Incident Report.

After a significant outage, AWS publishes a Post Event Summary (PES) on the AWS Health Dashboard. PES documents remain available for at least five years. Here is what they typically contain and what they consistently omit:

What you will get:
A timeline of when the event started and ended
The root cause, described at a conceptual level ("a DNS management race condition")
The scope of impact ("services in us east 1 experienced elevated error rates")
Actions AWS has taken to prevent recurrence ("we have added additional validation to the DNS management pipeline")

What you will not get:
The exact percentage of customer requests that failed
Which specific internal services depend on which other internal services
The full blast radius across regions for global control plane issues
Precise financial impact to AWS or customers
Details about any internal alert failures or delayed detection

The practical implication: You cannot use the PES to build a complete dependency map of AWS internals. What you can do is use the event as a signal: whenever AWS publishes a PES for a service you use, check whether your architecture had a hidden dependency on that control plane, and add a resilience test or static stability improvement to your backlog.

The AWS Health Dashboard has two views: the public service health page (every service in every region) and the Personal Health Dashboard (PHD), which shows events that actually affected resources in your account. PHD can be integrated with EventBridge to fire alerts and runbooks automatically when AWS degrades a service you are using. This is the correct operational posture, do not poll the public health page, subscribe to your personal events.

The Workflow (Copy This).

This is a two part procedure: a CloudTrail forensic investigation, followed by a control plane dependency audit.

Part A: CloudTrail Forensic Investigation.

Step 1: Confirm your trail is capturing the right events.

You need: a multi region trail enabled, delivering to an S3 bucket, with management events on Read/Write. If you also need S3 object level or Lambda invocation history, data events must be explicitly enabled.

Step 2: Set up Athena if you have not already.

In the Athena console, create a new table using the CloudTrail template (under "Create table from S3 bucket data"). Alternatively, use the following DDL, substituting your S3 prefix and account/region:

Run to load partitions.

Step 3: Identify the triggering event.

Start broad. If you know an approximate time window and a service, filter on those:

Step 4: Trace the identity chain backward.

Once you identify the key event, grab the accessKeyId from useridentity and trace all actions taken with that key:

If the key was a temporary credential from an AssumeRole call, find the original AssumeRole event:

Step 5: Reconstruct the full lineage.

Build a timeline:

Step 6: Write the root cause paragraph. See "Produce the Artifact" below.

Part B: Control Plane Dependency Audit.

Step 1: List your runtime dependencies.

For each component in your architecture, ask: "What AWS API calls does this component make while serving live traffic (not during deployment)?"

Common runtime control plane calls that should be eliminated or cached:
per request
per request
per request (not cached)
per request (service discovery via polling)
during failover logic (this is fine, just know it requires the Route 53 control plane)

Step 2: Classify each dependency.

Step 3: For each control plane dependency in the live path, write the mitigation.

The form is always one of: cache it, pre provision it, or eliminate it via a different architectural pattern.

Step 4: Test static stability.

Simulate a control plane outage by blocking outbound calls to the relevant endpoints using a security group or a network ACL in a staging environment. Verify that live traffic continues to flow. This is uncomfortable, it means your service needs to tolerate being "frozen" in its current state. That is the point.

Produce the Artifact.

The artifact for this rung has two parts. Write both as if you are presenting to the on call team and the post incident review.

Part 1: Forensic Root Cause Paragraph.

This is the standard form for a CloudTrail based root cause statement. Fill it in from your Athena investigation:

Root Cause Statement (template)

At, IAM identity operating from IP address (user agent: ) assumed role in account. The temporary credentials issued  were used over the following to perform. The first anomalous action was at, which. This was followed by at, which constituted the primary impact event. The original identity had at the time of role assumption. The role was created on and had previously been assumed only from; this assumption from is anomalous. The remediation steps were.

Part 2: Outage Dependency Table and Architectural Change.

Given a hypothetical scenario, "us east 1 is experiencing degraded IAM/STS and DNS management services, as in October 2025", fill in this table for your architecture:

The architectural change (one sentence per row): For each "No, fix:" entry, write one sentence describing the exact IaC change or code change that removes the dependency.

Pitfalls.

Pitfall 1: Thinking multi AZ means multi everything.
Multi AZ protects against a single AZ going dark. It does not protect against a regional control plane failure, and it does not protect against us east 1's global control planes degrading. These are orthogonal failure modes. After the October 2025 outage, the phrase "we are multi AZ" was cold comfort to teams whose IAM credential refresh was failing.

Fix: Separate your resilience thinking into three layers: AZ loss (multi AZ), regional loss (multi region or static stability), and global control plane impairment (static stability + cached credentials + pre provisioned capacity).

Pitfall 2: CloudTrail gaps because data events were never enabled.
Management events capture all the create/delete/modify actions, but if someone exfiltrated data via calls, you have no record unless data events were on. Many security incidents are only visible in data events.

Fix: Enable data events on S3 buckets that contain secrets, credentials, sensitive PII, or production data. Use advanced event selectors to filter out high volume low risk buckets (e.g., static asset CDN buckets) to control cost. At minimum, enable data events for DeleteObject on all production S3 buckets.

Pitfall 3: CloudTrail trail in the same account as the workload.
If an attacker gains account level access, their first move is often to stop or delete the CloudTrail trail to erase their footsteps. If the trail delivers to a bucket in the same account, they can delete that too.

Fix: Deliver CloudTrail to an S3 bucket in a dedicated security/logging account with a bucket policy that denies DeleteObject and PutBucketPolicy to all principals except the security team. This is the AWS Organizations approach: a centralized logging account whose CloudTrail bucket cannot be touched by workload account credentials. Enable CloudTrail log file validation (SHA 256 digest files) so you can detect tampering even if delivery was partially interrupted.

Pitfall 4: Querying CloudTrail by EventTime naively.
CloudTrail's eventTime is when the event was recorded, not when the log file was delivered to S3. Log files can arrive 5, 15 minutes after the event. If you are querying by a specific time window, add a buffer on both sides. Also, the Athena partition structure is, if your event crosses a midnight boundary, you must query two day partitions.

Fix: Always add at least 30 minutes of buffer to your time windows in forensic queries. Use eventID as the authoritative deduplication key, not requestID (multiple log files may contain the same event if it was delivered redundantly).

Pitfall 5: Conflating the Personal Health Dashboard with ground truth.
The Personal Health Dashboard shows you events that AWS's health management system has associated with your account's resources. It is good but not exhaustive, some broad regional events affecting your workload may not show up in your PHD immediately. And PHD events are often lagging behind actual impact.

Fix: Build your own canary: a synthetic transaction (a Lambda that calls your service endpoint every 60 seconds and records the latency and error rate in CloudWatch) is more reliable than waiting for PHD. PHD is a supplement, not a replacement for your own health monitoring.

Pitfall 6: Treating the NAT Gateway as "just a network thing."
Engineers who do not own the bill often accept NAT Gateways as a given. The hidden cost is not the hourly fee, it is the per GB data processing charge, especially for traffic to S3 or DynamoDB that could have gone through free Gateway VPC Endpoints instead.

Fix: Any new VPC should have Gateway VPC Endpoints for S3 and DynamoDB created as part of the baseline IaC module. This is a five line Terraform change with zero operational risk. There is essentially no reason not to do it.

Pitfall 7: Assuming CloudTrail captures all activity.
Services accessed directly via VPC endpoints (not going through the public AWS API) still generate CloudTrail events, but only if the event goes to the same CloudTrail pipeline. More critically, actions taken via the AWS Management Console generate the same CloudTrail events as API calls, but actions within some services (e.g., clicking "Connect" in the EC2 console to open an SSM session) generate events in Systems Manager Session Manager logs, not in CloudTrail. The console is not opaque, but the log location varies by service.

Fix: Know the full log surface for each service you care about: CloudTrail (API calls), VPC Flow Logs (network layer), ALB access logs (HTTP), CloudWatch Logs (application), Session Manager (interactive shell). A complete incident investigation reads all of them.

Terms Used.
Control plane: The set of APIs and internal services responsible for creating, configuring, and managing AWS resources. Higher level, lower volume, more likely to be impaired during incidents.
Data plane: The runtime machinery that processes your actual traffic, serving requests, routing packets, executing functions. Lower level, higher volume, designed for higher availability.
Static stability: An architectural design property meaning that a system can continue operating in its current state without needing to make control plane calls. Systems with static stability coast through control plane impairments.
Blast radius: The scope of services, accounts, or customers affected by a failure. us east 1 has an unusually large blast radius because global AWS control planes are anchored there.
Management events: CloudTrail events that record create/modify/delete API calls on AWS resources (e.g., RunInstances, DeleteBucket, AssumeRole). Enabled by default on all trails.
Data events: CloudTrail events that record individual operations within a resource (e.g., ). Off by default; priced per event.
Advanced event selectors: CloudTrail configuration that lets you include or exclude specific event fields (EventName, ResourceARN, userIdentity.arn) to filter what is captured, reducing noise and cost.
CloudTrail Insights: An AWS feature that establishes baselines for API call rates and alerts on anomalous patterns, now covering both management and data events.
Post Event Summary (PES): AWS's formal post incident communication document, published on the AWS Health Dashboard for events with broad customer impact. Retained for at least five years.
Personal Health Dashboard (PHD): The account specific view of AWS health events that affect your resources specifically, as opposed to the public health page which shows all services.
API call lineage: The causal chain of CloudTrail events connecting an original human identity through one or more AssumeRole calls to a final impactful action.
Gateway VPC Endpoint: A free VPC endpoint type for S3 and DynamoDB that routes traffic entirely within the AWS network fabric, eliminating NAT processing charges and adding a layer of network isolation.
Interface VPC Endpoint: A paid VPC endpoint type (PrivateLink) that creates a private network interface in your VPC for AWS services other than S3/DynamoDB.
CloudTrail log file validation: A feature that generates SHA 256 digest files for each delivered log file, allowing you to detect post delivery tampering.
Cross AZ data transfer: Traffic that moves between Availability Zones within a region, charged at approximately $0.01/GB per direction.
NAT Gateway data processing charge: A per GB fee charged by NAT Gateway for all traffic it processes, independent of the hourly availability charge.
DynamoDB race condition (Oct 2025): The root cause of the October 2025 us east 1 outage, a DNS management race condition in DynamoDB's internal control plane that cascaded to 140+ dependent services.
EventBridge + CloudTrail: The integration pattern for real time alerting on CloudTrail events, EventBridge can match CloudTrail management events and trigger Lambda, SNS, or Step Functions without waiting for S3 delivery.
Partition projection (Athena): An Athena configuration that automatically infers partition layout from the S3 key structure, eliminating the need to run and enabling queries across arbitrary date ranges efficiently.

Going Deeper.

Canonical AWS sources:
AWS Fault Isolation Boundaries whitepaper, the authoritative treatment of static stability, AZ isolation, and control/data plane separation from the team that built these patterns
Amazon Builders' Library: "Avoiding overload in distributed systems", how AWS thinks about load shedding and control plane protection internally
CloudTrail security best practices, the current AWS recommendations for trail configuration, log validation, and cross account delivery
CloudTrail data events best practices, practical guidance on advanced event selectors and cost management
Athena CloudTrail query examples, the official query reference for CloudTrail forensics
Reducing Control Plane Dependencies in US EAST 1 (AWS re:Post), practical post October 2025 guidance from AWS on architectural changes

Practice exercises:
Enable a CloudTrail data events trail for one production S3 bucket for one week. Query Athena to identify the five IAM principals that made the most GetObject calls. Were any of them unexpected?
In a non production account, deliberately delete a CloudTrail trail (then re create it). Observe whether the deletion itself was recorded in the trail, and what that implies for attacker dwell time.
Draw the full control/data plane dependency graph for your production architecture. Circle every runtime call that touches a control plane. For each circled item, write the one line change that makes it static.
Subscribe your team's ops channel to Personal Health Dashboard events via EventBridge becomes SNS. Time how long after a real AWS service event the PHD notification arrives versus your synthetic canary.
Run a cost anomaly analysis: in Cost Explorer, set Usage Type to and. Add up the last month's total. If it exceeds $50, add Gateway VPC Endpoints for S3 and DynamoDB and measure the delta.

The arc of the curriculum. This lesson completes the ladder. Rung 1 taught you that everything in AWS is an API call, and this rung shows you that every API call is also a log entry that you can reconstruct, and that the API calls AWS makes internally on your behalf are the hidden variable in your resilience posture. The skill that separates a staff engineer from a competent builder is not knowing more services, it is knowing how the services fail, being able to prove from evidence what happened, and designing so that the next failure mode has a smaller blast radius than the last.

References and further reading:
Understanding the October 2025 AWS US East 1 Outage (Medium, Piyush Raj)
AWS Outage Root Cause Analysis, October 2025 (Medium, Leela Kumili)
When Multi AZ Isn't Enough, Censinet
Static Stability Using Availability Zones, AWS Builders' Library PDF
AWS Fault Isolation Boundaries, Global Services
CloudTrail Insights for Data Events (AWS announcement, Nov 2025)
Gateway Endpoints, Amazon VPC documentation
AWS NAT Gateway Pricing and Cost Reduction, CloudZero
The Ultimate Guide to AWS Data Transfer Costs 2025
Athena CloudTrail log queries, AWS documentation


Part 15. Debug.

AWS: Debugging at Staff Level.
How the cloud layer actually breaks, the failure taxonomy, the ordered first fifteen minutes triage, the bisection moves that halve the search space, the nightmare bugs and how to corner each, the false trails that misdirect everyone, and when a staff engineer stops root causing and stabilizes instead.

Debugging AWS is not debugging code. The bug is rarely in a function you can set a breakpoint in, it's in the interaction between your intent and a distributed control plane you don't own, mediated by four layers of policy, a shared tenancy network, and a set of services that fail in ways your laptop never will. The tools doc is your instrument panel; this is the playbook for flying with it. The organizing belief: on AWS, most of your debugging time should go to localizing the fault to a layer, because once you know the layer, the fix is usually obvious. Engineers who flail are engineers who started fixing before they finished localizing.

How this layer fails.

The characteristic failure modes of AWS, the ones that don't show up when you run the same code on a single box:
Change induced failures. The largest single category. A deploy, a Terraform apply, a console click, an SCP rollout, a rotated key, something changed, and the change is written down in CloudTrail even when the symptom looks unrelated. "It was working an hour ago" is not a lament; it's a diagnosis pointing you at the change log (L10).
Permission failures across four layers. Access denied where the identity policy clearly allows the action, because an SCP, a permission boundary, or a resource policy said no. The IAM evaluation engine (L08) means an allow requires all four layers to permit and any explicit deny to be absent. This is the failure mode that most reliably sends people down the wrong path, because they read one policy and stop.
Silent network drops. Security groups and NACLs don't send rejection messages the app can see, they drop the packet, and the caller experiences a timeout, not a refusal. A missing security group rule, a private subnet with no NAT route, a NACL that blocks the ephemeral return port: all present as a hang with empty application logs (L02).
State and consistency surprises. Ephemeral state lost when an instance is replaced (L02, L06); S3 read after overwrite and list eventual consistency; DynamoDB's at design time access patterns punishing a query you didn't plan for (L04); a session pinned to one instance that vanishes when the ASG cycles it.
Delivery semantics failures in async pipelines. At least once delivery means duplicates; a non idempotent consumer double processes. A visibility timeout shorter than the processing time means the same SQS message gets picked up twice mid flight. A poison message with no DLQ silently blocks or drops work (L05).
Limits and quotas. Service quotas (API throttling, concurrent Lambda executions, ENIs per subnet, connections to RDS) that were invisible at low scale and become a hard wall at high scale. These present as sudden throttling errors or capacity failures with no code change, the code didn't change, the load crossed a line.
Cost as a failure mode. A workload that works perfectly and quietly bleeds money, NAT Gateway data processing stacked on cross AZ stacked on egress (L10). It doesn't page you; it shows up on the bill weeks later.
Platform failures. The substrate itself, an AZ event, a regional outage, a global control plane failure anchored in us east 1 whose blast radius reaches services in other regions. Rare, correlated, and the one category where the fix is not in your code at all (L09, L10).

The triage sequence.

The first fifteen minutes decide whether you resolve in thirty or in three hours. The ordering below is not arbitrary, each step is placed to maximize information per minute and to rule out the cheapest to check, highest blast radius causes first.

First, establish "is this me or is it AWS?" Two minutes on the AWS Health Dashboard (the account specific view, not just the public status page). This is first because if it is AWS, everything you'd do next is wasted motion, and the correlated weirdness across unrelated services signature is exactly what a platform event looks like. You are cheaply ruling out the one cause you cannot fix.

Second, establish the when. Go to CloudWatch metrics for the affected symptom and find the exact timestamp the shape changed. This is second because that timestamp is the most valuable fact you will get all incident: it converts an open ended "why is it broken" into a bounded "what happened at 14:32." Everything downstream keys off this timestamp.

Third, ask "what changed" in that window. CloudTrail for the ±15 minute window around the timestamp. Change induced failures are the biggest category, and this is the fastest way to catch them: a deploy, a policy edit, a scaling event, a manual console change. If you find a mutating call that lines up with the timestamp, you have very likely found your cause and can jump straight to should I roll it back.

Fourth, localize to a layer. If no change explains it, now you bisect (next section): is it network, permission, application, data, or capacity? You descend into the specific tool for that layer, X Ray for a slow hop, Flow Logs for a silent timeout, the Policy Simulator for a denial, Logs Insights for an application error.

Fifth, read the component's own words. Only once you know which component and when do you open its logs. Reading logs first, before you've localized, is the classic time sink: you're grepping a haystack without knowing which haystack. Logs are where you confirm and understand a hypothesis, not where you form it.

The discipline is when before what, what changed before where, and where before why. Skipping ahead, diving into logs before you have a timestamp, is the single most common way staff track engineers waste the golden fifteen minutes.

Localizing the fault.

Bisection on AWS is about cutting the layer space and the scope space in half, not stepping through code. The moves that halve the search space:
Bisect by layer with the silence test. The fastest first cut: does the failing call produce an error or a timeout? An error (access denied, 5xx, a thrown exception) means the request reached something that answered, you're in the application or permission layer. A timeout with empty application logs means the packet may never have arrived, you're in the network layer. This one observation eliminates half the stack instantly.
Bisect by blast radius. Is it everything or something? All tenants or one tenant? All AZs or one AZ? All routes or one route? Every request failure points at a shared dependency (a database, a config value, a policy, a control plane); single slice failure points at that slice's specific resource. Grouping your logs or metrics by tenant/route/AZ turns "it's broken" into "it's broken only for X," which is most of the diagnosis.
Bisect the request path with tracing. For a distributed slowness, X Ray's waterfall is the bisection: the fat span is the half of the path containing the problem. You don't step through six services; you read one waterfall and go straight to the widest span (tools).
Bisect by "which policy layer" for denials. For access denied, the four layer evaluation (L08) is itself a bisection tree: is there an explicit deny (SCP or boundary), yes/no? Is a resource policy in play, yes/no? The Policy Simulator collapses the tree to the deciding statement in one query.
Bisect network paths with Reachability Analyzer. Rather than trial and error editing security groups, let the analyzer symbolically evaluate the whole path and name the exact hop that breaks it. It halves the search space of "which of route table / security group / NACL / subnet is wrong" in seconds.
Bisect by comparison. When one thing works and a nearly identical thing doesn't, one bucket accessible and another not, one instance healthy and another failing health checks, diff their configs (AWS Config or a direct describe). The delta between the working and broken twin is the fault, and it's a far smaller search space than either config alone.

The hard bugs.

The nightmares, the bugs that eat days because they violate the assumptions your debugging instincts are built on.

The eventual consistency heisenbug. You write to S3 (or edit an IAM policy, or update a Route 53 record) and immediately read it back; sometimes it's the new value, sometimes the old, and the failure never reproduces when you add logging because the logging slowed you down enough to let consistency catch up. How a staff engineer corners it: stop trying to reproduce timing; reason about the contract. Identify every read that assumes read after write consistency and doesn't have it, and design the assumption out, poll with backoff for the expected state, use a strongly consistent read where the service offers one, or restructure so the write's completion is the signal rather than a subsequent read. You don't fix a consistency heisenbug by catching it in the act; you fix it by removing the assumption that it violates.

The at least once duplicate. An SQS driven pipeline processes some messages twice under load, corrupting a counter or double charging. It's invisible in testing because low volume rarely triggers redelivery, and it's maddening because the code is "correct" for exactly once semantics that don't exist. How a staff engineer corners it: accept the delivery contract instead of fighting it. The bug is not "why did it deliver twice" (it always can), it's "why isn't my consumer idempotent." Corner it by making the consumer safe to run twice: an idempotency key, a conditional write, a dedup table. Also check the visibility timeout vs processing time relationship, the mechanical cause of a message reappearing mid flight (L05).

The prod only permission failure. Works in dev, denied in prod, and the identity policy is identical. The difference is an SCP or permission boundary that exists only in the production organization/account, or a resource policy on the prod resource, or a condition key (source VPC, MFA, resource tag) that's only satisfied in dev. How a staff engineer corners it: refuse to debug this by reading the identity policy, because the identity policy is a red herring by construction. Go straight to the evaluation engine, the Policy Simulator against the prod principal and resource, or the encoded reason in the prod denial message, and let it name the layer. The bug lives in the layer you can't see from dev, so any method that only looks at what dev and prod share will never find it.

The disappearing state bug after a scale event. Everything is fine until the ASG scales in, or an instance is replaced, or a Lambda cold starts, and then sessions vanish, cached data is gone, or a "recently written" file isn't there. It's a heisenbug because it only fires when the platform recycles compute, which is exactly when you're not watching. How a staff engineer corners it: the symptom is the diagnosis, state stored on ephemeral compute. Statelessness is the precondition for scaling (L06); the bug is any state that lives on an instance instead of in a shared store (ElastiCache, DynamoDB, S3). Corner it by auditing for local state rather than by trying to catch the scale in, and force the failure in testing by deliberately terminating an instance mid session.

The us east 1 cross region cascade. Your workload runs in eu west 1, has no dependency you can name on us east 1, and yet it degrades during a us east 1 event, because a "global" control plane (IAM, Route 53, CloudFront, or a DynamoDB global table) that your auth or logging path quietly relies on is anchored there (L10). How a staff engineer corners it: you don't corner this one during the event, you corner it before, by mapping which of your dependencies touch a global control plane, and during the event by recognizing the signature (correlated failure that tracks the AWS Health Dashboard, not your deploys) fast enough to stop blaming your own code. The fix is architectural, remove or harden the hidden global dependency, and it belongs to the post incident, not the incident.

False trails.

Symptoms that reliably point people at the wrong cause. Knowing these is what keeps you from spending an hour in the wrong file:
Access denied becomes "my IAM policy is wrong." The identity policy is the least likely culprit in a prod only denial, because it's usually the layer that already allows the action. The real cause is disproportionately an SCP, a permission boundary, a resource policy, or a condition key. Reading and re reading the identity policy is the single biggest permission debugging time sink (L08).
High CPU / high memory becomes "the host is the problem." Resource saturation is usually a symptom, not a cause, the host is busy because of retry storms, a backed up queue, a slow downstream dependency, or a GC spiral. Chasing the host metric treats the fever instead of the infection. Ask what drove the CPU up, not how to give it more CPU.
Timeout becomes "the downstream service is down." A timeout with empty logs is far more often a network problem (security group, NACL, missing NAT route) than a dead service. People restart the healthy downstream service repeatedly while the packet was never arriving. The silence test (error vs timeout) exists precisely to kill this false trail.
"It's slow" becomes "the database is slow." The database is everyone's favorite suspect and often innocent. Distributed slowness is frequently a synchronous downstream HTTP call, a cold start, a cross AZ hop, or a fan out, things a trace reveals and a database dashboard hides. Don't accuse the database without a trace that indicts it.
Bill spike on a service becomes "that service got more expensive." The line item that grew is often a side effect usage type (NAT data processing, cross AZ transfer, egress) attributed to a service that is merely the conduit. "EC2 went up" can actually be "a chatty client crossed an AZ boundary a billion times." Group by usage type, not service, or you'll optimize the wrong thing (L10).
Intermittent failure becomes "it's a flaky network / just retry it." Intermittent is a pattern, and patterns have causes: at least once redelivery, a scale event recycling state, eventual consistency, throttling at a quota, one unhealthy instance behind a load balancer serving one request in N. "Flaky" is what we call a bug we haven't localized yet. Group by instance/AZ/tenant and the intermittency usually resolves into something perfectly deterministic.

When to stop debugging.

The hardest staff judgment is not how to debug, it's when to stop. Root cause is a means to reliability, not an end in itself, and there is a point where continuing to root cause a live incident is actively harming users.

Mitigate first when the bleeding is ongoing and reversible. If a recent change lines up with the failure timestamp in CloudTrail, the correct first move is almost always to roll it back, not to understand it. You can root cause a reverted change at leisure with users unharmed; you cannot get back the minutes spent understanding a change while it's still breaking production. The bias is: stabilize, then investigate. A staff engineer reaches for rollback the moment change correlation is plausible, because the cost of an unnecessary rollback is low and the cost of prolonged debugging under fire is high.

Rollback first is the default for change induced incidents; root cause first is for the ones where you can't stop the bleeding by reverting, a platform event, a capacity wall, a data consistency corruption where rollback doesn't undo the damage. In those, mitigation is containment (shed load, fail over to a warm standby per L09, disable the failing feature via a flag) rather than revert, and you stabilize to a degraded but serving state before you dig.

The stopping heuristic: if users are actively harmed and a known mitigation exists, take the mitigation now and root cause after. Continue root causing live only when there is no safe mitigation, or when the mitigation is riskier than the incident. "I almost understand it" is not a reason to let users bleed for ten more minutes.

Preserve evidence while you stabilize, this is what separates a clean recovery from an unsolvable post mortem. Before you roll back, terminate, or clear a queue: snapshot the broken state. Capture the current metric graphs with their timestamps, note the CloudTrail event IDs of the suspect changes, take an EBS snapshot or a memory dump of a wedged instance before you replace it, copy the poison messages out of the DLQ before you purge it, and export the relevant Logs Insights query results (logs age out and get expensive; the window you need may be gone tomorrow). CloudTrail and Config give you an immutable record of what the configuration was, which is why they're worth having on before the incident (tools). The rollback fixes the users; the preserved evidence fixes the bug, later, without users on the line. Do both, but users first.

See also.
Tools, the instrument panel this playbook drives.
Concepts ladder, the architecture whose failure modes these are.
SRE & Reliability Engineering, error budgets and the reliability discipline this serves.
Incident Response, the human coordination wrapped around the technical debugging.
Resilience & Failure Handling, designing systems that fail gracefully in the first place.


Part 16. Tools.

AWS: Tools.
The staff engineer's instrument panel for the platform, what each AWS native tool actually answers, how to wield it past the tutorial, and what to wire up before the pager goes off.

The concepts ladder taught you the architecture. This doc is about the instruments you read that architecture through. AWS gives you dozens of consoles, CLIs, and query languages; most engineers use three of them and stumble through incidents blind to the rest. A staff engineer knows which pane of glass answers which question, reaches for the right one first, and, the move that separates seniors from staff, has already instrumented the system before anyone needed to look. The incident is not the time to add logging.

A note on scope: everything here is a diagnostic and operational instrument. The build time tools (CloudFormation, Terraform, CDK) live in L07 as the way you create infrastructure; here we care about how you observe and interrogate what's running.

The toolbox at a glance.

Core tools, deeply.

CloudWatch Metrics and Alarms, the vital signs.

What it is. A time series store for numeric signals emitted by nearly every AWS service (and by your own code via custom metrics). Alarms watch a metric against a threshold over a number of evaluation periods and change state (OK / ALARM / INSUFFICIENT DATA), optionally firing an SNS notification.

How a staff engineer actually uses it. Not by staring at CPU. The tutorial teaches you to alarm on host metrics; the staff move is to alarm on symptoms the user feels, error rate, p99 latency, queue depth, DLQ message count, and treat host metrics as explanatory, not primary. When paged, you don't ask "what's high," you ask "what does the shape say": a step change points at a deploy or config change (correlate with CloudTrail); a smooth ramp points at a leak, a growing backlog, or organic load crossing a limit; a sawtooth points at retry/GC/scaling oscillation. You read the edges of the graph, because the timestamp where normal became abnormal is the single most valuable fact in the first five minutes.

One power move. Metric math and anomaly detection bands. Instead of a static threshold you'll forever be re tuning, express the alarm as a ratio (errors ÷ requests) or wrap the metric in an anomaly detection band so the alarm fires on deviation from the learned daily/weekly pattern rather than an absolute number. This kills the two failure modes of alarms, the ones that never fire because traffic grew, and the ones that cry wolf every Monday morning.

Its blind spot. A metric is a number stripped of its story. It tells you the error rate tripled; it cannot tell you why, which request, or what the code was doing. Standard metric resolution is also coarse (one minute granularity unless you pay for high resolution), so a sub minute brownout can hide entirely between data points. Metrics point; they never explain.

CloudWatch Logs and Logs Insights, the component's own words.

What it is. The log aggregation layer: log groups and streams collect stdout/stderr and structured logs from Lambda, ECS, EC2 (via agent), and API Gateway. Logs Insights is a purpose built query language over those groups.

How a staff engineer actually uses it. The difference between a junior and a staff engineer in Logs Insights is structured logging done up front. If your logs are freeform strings, Insights is grep with extra steps. If every log line is JSON with a request id, tenant, route, and duration ms, Insights becomes a real analytics engine: you filter by field, aggregate by route, bucket latency, and pivot on tenant in seconds. The staff engineer arrives at the incident already able to type a query that says "count errors grouped by route over the last fifteen minutes" and get a ranked culprit list, because they made the logs queryable months ago.

One power move. Carry a correlation ID end to end. Stamp a single request id at the edge (API Gateway / ALB) and thread it through every Lambda, queue message, and downstream call. When something breaks, one Insights query on that ID reassembles the entire distributed request from a dozen log groups into one timeline, the poor engineer's distributed trace, and often faster to read.

Its blind spot. Logs only contain what you chose to write. The bug in the code path with no log line is invisible here, and verbose logging is expensive at scale (ingestion is billed per GB, and unbounded console.log in a hot Lambda is a genuine line item). Logs also lag, there is ingestion delay, so "nothing in the logs yet" during a live incident may mean not yet, not never.

CloudTrail, the system of record.

What it is. An immutable ish audit log of API calls against your account. Management events (control plane actions: who created, modified, deleted, or assumed) are recorded by default; data events (object level access like S3 GetObject or DynamoDB item reads) are high volume and opt in.

How a staff engineer actually uses it. CloudTrail is the answer to "it was working an hour ago." Roughly half of all incidents are change induced, and CloudTrail is where the change is written down. The staff reflex on any sudden onset incident is: pull the metric timestamp where it broke, then query CloudTrail for every mutating call in the ±15 minute window around it. You are looking for the RunInstances, the PutBucketPolicy, the ModifyDBInstance, the role assumption that shouldn't have happened. This is also the forensic backbone of L10, reconstructing who assumed which role, from where, doing what.

One power move. Trace the credential chain, not just the actor. A CloudTrail event carries the userIdentity, including whether it was a role assumed via STS, the source IP, and the session name. When you see a suspicious action, you can walk backwards: which principal assumed that role, and which principal assumed that one, until you reach the human or the leaked key at the root. That chain is the difference between "an EC2 instance did it" and "a specific developer's leaked key assumed an admin role from an unfamiliar IP."

Its blind spot. CloudTrail tells you the API call happened and succeeded or was denied; it does not tell you the payload or the effect. It records that PutObject ran, not what bytes landed. Management events don't cover data plane reads unless you enabled data events (and paid for them), so "who read this S3 object" is unanswerable retroactively if you never turned it on. And there is delivery latency, CloudTrail is a forensic tool, not a real time trip wire (that's GuardDuty's job).

AWS X Ray / distributed tracing, the request's journey.

What it is. Distributed tracing: each request carries a trace ID; each service segment records its span (duration, status, downstream calls), and X Ray stitches them into a service map and per request waterfall.

How a staff engineer actually uses it. In a monolith you profile; in a distributed system you trace, because the slow thing is rarely where the symptom appears. A user complains the checkout is slow; the API Gateway looks fine, the checkout Lambda looks fine, and the trace reveals a downstream DynamoDB call fanning out to a synchronous third party HTTP call that p99s at two seconds. The staff engineer reads the service map for the fattest edge and the waterfall for the widest span, and ignores everything else. Tracing turns "the system is slow" into "this specific hop is slow", the only version of the sentence you can act on.

One power move. Annotate spans with business dimensions (tenant, plan tier, feature flag) so you can slice traces by who is affected. "It's slow" and "it's slow only for enterprise tier tenants whose requests route through the new caching path" are different bug reports, and the second one is nearly solved already.

Its blind spot. Tracing needs instrumentation on every hop; an un instrumented service is a black hole in the map where latency vanishes and reappears with no explanation. Sampling (you rarely trace 100% of traffic) means the specific slow request a user reported may not have been sampled at all. And tracing shows you where time went, not why, a fat span still sends you to logs and metrics for the root cause.

Cost Explorer and the Cost & Usage Report, following the money.

What it is. Cost Explorer is the interactive spend analysis console (filter and group by service, account, tag, usage type). The Cost & Usage Report (CUR) is the exhaustive line item export you query in Athena when Cost Explorer's granularity runs out.

How a staff engineer actually uses it. Cost is a diagnostic signal, not just an accounting one. A staff engineer treats a bill spike like a latency spike: what changed, and when. The move is to group by usage type, not just by service, because "EC2" going up means nothing, but "EC2, NAT Gateway data processing" going up tells you exactly which architectural trap you fell into (see L10: NAT processing + cross AZ + egress stacking is the classic order of magnitude networking overspend). Tags are what make this possible; without a tagging strategy you get one undifferentiated number and cannot attribute $40k/month to any team.

One power move. Query the CUR in Athena for cost per unit of work. Dividing spend by requests, tenants, or transactions turns an abstract bill into an efficiency metric you can trend, and it surfaces the workload whose cost grows faster than its traffic, which is where the architectural leak is.

Its blind spot. Cost data is delayed by up to a day and is not real time, you cannot watch a runaway cost live here. It also attributes spend to usage types, not to root causes: it tells you NAT processing cost $9k, not that a chatty S3 client should have used a gateway endpoint. It shows the what, and leaves the why to your architectural knowledge.

IAM policy evaluation and the Policy Simulator, the "why is this denied".

What it is. The Policy Simulator lets you test whether a given principal is allowed a given action on a given resource, showing which statement decides. Behind it sits the full evaluation engine from L08: explicit deny always wins, and an allow requires SCP ∩ identity policy ∩ resource policy ∩ permission boundary to all permit.

How a staff engineer actually uses it. Access denied errors are the most misdiagnosed failures on AWS because the answer lives across four policy layers and most people only read one. The staff move is to stop reading the identity policy in isolation and ask the evaluation engine directly: is there an explicit deny anywhere (an SCP at the org level, a boundary on the role)? Is the resource policy in play (S3 buckets, KMS keys, and cross account access are governed by the resource side too)? The simulator collapses hours of squinting at JSON into one authoritative answer with the deciding statement highlighted.

One power move. Read the encoded reason in the denial itself. A well formed AWS access denied message frequently names the deciding mechanism, an explicit deny, a missing permission, an SCP, or a boundary. Learning to parse which layer the error is quoting tells you which of the four policy documents to open before you touch the simulator at all.

Its blind spot. The simulator evaluates policy as written; it can miss context that only exists at runtime, condition keys that depend on request context (source IP, MFA state, tags on the actual resource), session policies passed at assume role time, and eventual consistency lag right after a policy edit. A simulation that says "allowed" while production says "denied" usually means a runtime condition the simulator couldn't reproduce.

VPC Flow Logs and Reachability Analyzer, did the packet arrive.

What it is. Flow Logs record accepted/rejected connection metadata (source, dest, port, action) at the VPC/subnet/ENI level. Reachability Analyzer statically evaluates whether a path could work given your route tables, security groups, and NACLs, without sending a packet.

How a staff engineer actually uses it. When the application logs show nothing, a timeout, not a connection refused, the failure is below the app, and the app layer tools are all blind. The staff engineer's tell for a network problem is silence: no error, no log, just a hang. Flow Logs answer "did the packet even get here, and was it ACCEPTed or REJECTed," and a REJECT immediately incriminates a security group or NACL. Reachability Analyzer is the pre incident version: it proves a path is valid before you deploy, and during an incident it tells you exactly which hop breaks the chain without trial and error.

One power move. Reach for Reachability Analyzer before Flow Logs when you have a suspected but not yet broken path. It reasons over your network config symbolically, so it can say "this security group has no rule for that port" in seconds, no waiting for traffic to reproduce the failure.

Its blind spot. Flow Logs capture connection metadata, not payload, they tell you a packet was accepted, not that the application on the other end answered correctly. They also don't cover every scenario (some traffic like certain link local and DNS paths is excluded), and there's aggregation delay. A green Flow Log with a broken app means the network is fine and your problem is a layer up.

Choosing under pressure.

The instinct to build muscle memory around: read the signal that localizes fastest, then descend. Concretely, for the situations you'll actually face:
"The site is throwing errors / is slow" (sudden onset). Metrics first, find the timestamp the shape changed. Then CloudTrail for the ±15 minute change window (was it a deploy?). If it's a distributed slowness with no obvious change, X Ray to find the fat hop, then Logs Insights on that component. Order matters: metrics give you when and which, CloudTrail gives you what changed, tracing gives you where, logs give you why.
"Access denied and I don't understand why." Skip the logs entirely, this is a policy question. Read the denial message for the deciding layer, then the Policy Simulator to confirm which of SCP / identity / resource / boundary said no. Do not start editing policies until the engine has told you which document to edit (L08).
"Service A can't reach service B" (timeout, not refusal). Network until proven otherwise. Reachability Analyzer for the path if it's a new/changed route; Flow Logs for ACCEPT/REJECT if it was working and stopped. Only after the network is cleared do you go to the app's logs, the silent hang is almost never an application bug.
"The bill jumped." Cost Explorer grouped by usage type (not service) to name the line item, then map that usage type to the architecture (NAT processing becomes missing gateway endpoint; cross AZ becomes chatty co located services in different AZs; idle provisioned capacity becomes forgotten resources). CUR in Athena only when Cost Explorer's granularity runs out.
"Everything is weird across unrelated services." Check the AWS Health Dashboard first. Before you spend an hour blaming your code, rule out that us east 1 or a shared control plane is having a day (L10). "Is this me or is it AWS" is a two minute question that saves an hour of misdirected effort.

Setup that pays rent.

Every tool above is only as good as the instrumentation you did before the incident. This is the staff move that no tutorial teaches, because tutorials are written in peacetime. Wire these up now, while nothing is on fire:
Symptom based alarms, not resource alarms. Alarm on error rate, p99 latency, queue depth, and DLQ count, the things a user or an SLA feels, routed to an SNS topic that actually pages someone. Alarming on CPU tells you a machine is busy; alarming on error rate tells you a customer is hurting. Get the DLQ alarm especially: a silently backing up dead letter queue is work being lost with no symptom until someone notices missing data days later (L05).
Structured JSON logging with a correlation ID, from day one. Retrofit is painful; greenfield is free. Every log line as JSON, every request stamped with an ID at the edge and threaded through every hop. This is the single highest leverage thing you can do to make future incidents fast, because it turns Logs Insights from grep into a query engine and gives you a distributed timeline without full tracing.
CloudTrail on, organization wide, delivering to a locked down account. Management events are on by default, but a staff engineer ensures the trail is org wide, that the destination bucket is in a separate security/logging account an attacker can't reach, and decides deliberately whether the extra cost of data events is worth it for your sensitive buckets. You cannot forensically reconstruct an event that was never recorded.
A tagging strategy, enforced. Tags are the join key for both cost attribution and operational queries. Decide the tag taxonomy (owner, environment, service, cost center), enforce it with SCPs or tag policies, and you get both a legible bill and the ability to answer "show me everything this team owns" in one query. Untagged infrastructure is invisible infrastructure.
Tracing instrumentation on service boundaries. Enable X Ray (or your tracing stack) on the hops between services before you have a latency mystery, so the service map is already populated when you need it. An un instrumented boundary during an incident is the one hop you can't see, exactly where the bug likes to hide.
VPC Flow Logs enabled on production subnets. Cheap insurance. When the silent timeout incident arrives, you want the ACCEPT/REJECT record already flowing, you cannot enable Flow Logs retroactively for a failure that already happened.

The through line: observability is not a tool you buy during the incident, it's a posture you establish before it. The engineers who resolve incidents in minutes are not faster typists, they instrumented the system in peacetime so that when the pager fires, every question they need to ask already has a place to get answered.

See also.
Debugging at Staff Level, the playbook that drives these instruments during an actual incident.
Concepts ladder, the architecture these tools observe.
SRE & Reliability Engineering, SLOs, error budgets, and the operational discipline these tools serve.
Incident Response, the human process wrapped around the technical diagnosis.
Cloud Cost & FinOps, going deeper on Cost Explorer, CUR, and the economics behind the networking traps.


Part 17. Dictionary.

AWS Dictionary, Staff Level Engineer Reference.
Exhaustive alphabetical glossary of every term of art used in the Staff Level AWS guide. One bolded term per entry; 1, 3 sentences; examples and analogies where they clarify. Pricing and quota figures are described qualitatively, check current AWS pricing pages for exact numbers.

A.

Active Active (Multi Region)
A disaster recovery and scalability topology in which two or more regions each serve live production traffic simultaneously, with no "standby" tier sitting idle. Traffic is split by routing policy (latency, geolocation, weighted) and every region's data store must accept writes, requiring conflict resolution strategies. This pattern delivers the lowest achievable RTO and RPO, potentially near zero, at the highest operational complexity and cost.

AMI (Amazon Machine Image)
A pre baked, immutable template that captures an operating system, application binaries, configuration, and one or more EBS snapshots (or an instance store root). Launching an EC2 instance is an act of instantiating an AMI; the same AMI can be used to launch identical instances across any AZ in its registered region. AMIs are regional resources and must be copied explicitly to other regions.

API Gateway
A fully managed service that exposes HTTP/REST, HTTP/2, and WebSocket APIs to external clients and routes requests to backend targets such as Lambda functions, HTTP endpoints, or other AWS services. It handles TLS termination, authentication, throttling, caching, and request/response transformation. Pairs most naturally with Lambda to form a serverless HTTP backend.

At Least Once Delivery
A messaging system guarantee that every message will be delivered to a consumer one or more times, but potentially more than once if an acknowledgment is lost or a timeout fires before deletion. Consumers must be designed for idempotency to survive duplicate deliveries. SQS standard queues and SNS subscriptions both provide at least once delivery semantics.

Aurora (Amazon Aurora)
AWS's proprietary MySQL and PostgreSQL compatible relational engine built on a disaggregated storage layer that replicates data six times across three Availability Zones in a single storage volume, decoupled from the compute tier. Failover to a replica typically completes in under 30 seconds because replicas share the storage layer and lag is usually under 20 ms. Aurora Serverless v2 auto scales compute capacity in fine grained increments without stopping the database.

Auto Scaling Group (ASG)
A fleet management construct that maintains a desired number of EC2 instances (or other compute units) and can scale the fleet in or out based on CloudWatch alarms, scheduled actions, or predictive policies. The ASG enforces minimum and maximum bounds and automatically replaces unhealthy instances. Every ASG references a Launch Template that describes what each new instance should look like.

Availability Zone (AZ)
An isolated physical datacenter (or cluster of datacenters) within a Region, connected to other AZs in the same Region via low latency, high bandwidth redundant fiber. AZs are engineered to be independent failure domains: a power outage, flooding, or networking event in one AZ should not cascade to another. Best practice is to spread stateful resources across at least two (preferably three) AZs for high availability.

AWS Config
A continuous compliance and configuration history service that records the configuration state of AWS resources over time and evaluates them against managed or custom rules. When a resource drifts out of compliance (e.g., an S3 bucket loses its Block Public Access setting), Config flags it and can trigger automatic remediation via SSM Automation. Useful for audit trails, change impact analysis, and regulatory compliance.

AWS Organizations
A multi account management service that groups AWS accounts into a tree of Organizational Units (OUs) and applies governance policies, Service Control Policies, Resource Control Policies, tag policies, and backup policies, centrally. The Management (root) account creates the organization; member accounts are either created within or invited to join. Organizations is the prerequisite for consolidated billing, AWS Control Tower, and centralized security tooling.

B.

Blast Radius
The scope of damage a single failure or bad deployment can cause; used informally to reason about fault isolation. A change deployed to all regions simultaneously has a large blast radius; a canary deployment to one AZ in one region has a small one. Good architecture limits blast radius by scoping IAM permissions tightly, deploying incrementally, and keeping failure domains isolated.

C.

CDK (AWS Cloud Development Kit)
An infrastructure as code framework that lets engineers define AWS resources using general purpose programming languages (TypeScript, Python, Java, Go, C ). CDK synthesizes CloudFormation templates under the hood, so the deployment lifecycle is still CloudFormation stacks. High level constructs ("L2" and "L3") encode opinionated, AWS recommended defaults, reducing boilerplate compared to raw CloudFormation JSON/YAML.

CloudFormation
AWS's native infrastructure as code service that provisions and manages resources declaratively from JSON or YAML templates. Resources are grouped into stacks; CloudFormation handles dependency ordering, rollback on failure, and drift detection. A Stack Set extends a template across multiple accounts and regions in a single operation.

CloudFront
AWS's global Content Delivery Network (CDN) that caches content at over 600 Edge Locations worldwide, reducing latency for end users and offloading origin traffic. Distributions can sit in front of S3 buckets, ALBs, API Gateways, or custom HTTP origins. CloudFront also integrates with AWS WAF and AWS Shield Advanced for DDoS and layer 7 attack mitigation at the edge.

CloudTrail
A service that records API calls made to AWS services as immutable log events, who called what, from where, at what time, and with what parameters. Trails can be scoped to management events, data events, or Insights events, and are typically written to an S3 bucket and optionally streamed to CloudWatch Logs. CloudTrail is the primary audit and forensics tool for AWS API activity.

CloudWatch
AWS's native monitoring and observability service for metrics, logs, alarms, dashboards, and anomaly detection. EC2, RDS, Lambda, and most AWS services publish metrics to CloudWatch automatically; custom application metrics can be pushed via the PutMetricData API. CloudWatch Logs Insights allows SQL like querying of log groups; CloudWatch Alarms trigger SNS notifications or Auto Scaling actions when metrics breach thresholds.

Cold Start
The latency penalty incurred when Lambda must initialize a new execution environment, downloading and unpacking the deployment package, starting the runtime, and running initialization code, before handling the first invocation. Cold starts are most noticeable for Java and.NET runtimes and in low traffic functions. Mitigations include Provisioned Concurrency (keeps environments pre warmed), Lambda SnapStart (restores from a cached memory snapshot, cutting cold start time up to 90%, supported on Java 11/17/21, Python 3.12+.NET 8), and keeping deployment packages small.

Control Plane
The administrative API layer of a service responsible for creating, updating, reading, and deleting (CRUD) resources, for example, the EC2 RunInstances API. Control planes are generally more complex, less scaled, and statistically more likely to experience impairment than data planes. A best practice for high availability is to design systems that reach steady state without needing control plane calls; during an incident, avoid triggering configuration changes that depend on the control plane.

Cross AZ Data Transfer
Network traffic that flows between resources in different Availability Zones within the same Region incurs per GB data transfer charges. This cost is invisible in small architectures but becomes significant at scale, highly chatty services distributed across AZs can accrue substantial bills. Staff engineers account for cross AZ traffic costs in architecture reviews, especially for databases, caches, and load balancers.

D.

Data Egress
Outbound data transfer from AWS to the public internet or to other AWS regions. AWS charges for egress but not (in most cases) for ingress; egress costs are one of the largest variable expenses in cloud bills for data intensive workloads. Strategies to reduce egress costs include using CloudFront (which has different, often cheaper transfer pricing), co locating consumers with data, and using VPC endpoints to keep traffic within the AWS network.

Data Plane
The runtime execution path of a service that handles live traffic, serving S3 objects, processing EC2 network packets, executing Lambda invocations. Data planes are designed for extreme scale, high availability, and static stability: they operate on locally cached configuration and continue to function even if the control plane is impaired. This is why a running EC2 instance keeps running even if the EC2 API is temporarily unavailable.

Dead Letter Queue (DLQ)
A destination queue (SQS) or topic (SNS) that captures messages or events that could not be successfully processed after a configured number of attempts. DLQs prevent poison pill messages from blocking a queue indefinitely and provide a safe place to inspect, replay, or alert on failures. Best practice is to set an alarm on the DLQ's ApproximateNumberOfMessagesVisible metric.

Desired State
The configuration declared in an IaC template or resource definition that represents what the infrastructure should look like. Tools like CloudFormation, Terraform, and CDK compare desired state with actual state and apply only the necessary changes to reconcile them. Desired state is idempotent by design: applying the same template twice should produce the same result.

Distributed Tracing
An observability technique that follows a single request as it propagates through multiple services, attaching a shared trace ID (and per service span IDs) to every hop. AWS X Ray is the primary distributed tracing service on AWS; it integrates with Lambda, API Gateway, ECS, and EC2 and generates a service map showing latency and error rates per component. As of late 2025, AWS recommends the OpenTelemetry SDK over the legacy X Ray SDK for instrumentation.

Drift (IaC Drift)
The divergence between the configuration declared in an IaC template and the actual live state of a resource, typically caused by out of band changes made through the console, CLI, or SDK. CloudFormation has built in drift detection and, as of November 2025, drift aware change sets that can revert drifted resources back to template state. Terraform detects drift on each plan run by comparing state file to actual infrastructure.

DynamoDB
AWS's fully managed, serverless NoSQL key value and document database designed for single digit millisecond latency at any scale. Tables are partitioned by a partition key (and optionally sorted within a partition by a sort key); capacity can be provisioned explicitly or set to on demand mode. DynamoDB supports global tables (multi region active active replication), DynamoDB Streams, and point in time recovery.

Durability vs. Availability
Two distinct reliability dimensions often conflated. Durability is the probability that stored data survives without corruption or loss over time (S3 is designed for 99.999999999%, "11 nines", durability). Availability is the fraction of time a service is accessible and able to accept requests (S3 Standard targets 99.99% availability). High durability does not imply high availability: data can be intact but temporarily inaccessible.

E.

EBS (Elastic Block Store)
Durable, network attached block storage volumes that attach to EC2 instances as if they were local disks. EBS volumes persist independently of the EC2 instance lifecycle (unless configured otherwise), are automatically replicated within their AZ, and can be snapshotted to S3. Volume types include gp3 (general purpose), io2 (high IOPS/durability), st1 (throughput optimized HDD), and sc1 (cold HDD); io2 Block Express supports Multi Attach to multiple EC2 instances.

EC2 (Elastic Compute Cloud)
AWS's foundational virtual machine service that provides resizable compute capacity in the cloud. Instances run on physical hosts in a chosen AZ, are launched from an AMI, and are billed per second (with a minimum charge). The hundreds of instance families and sizes cover general purpose (M series), compute optimized (C series), memory optimized (R/X series), GPU (P/G series), and storage optimized (I series) workloads.

Edge Location
A globally distributed Point of Presence (PoP) used by CloudFront, Route 53, AWS Global Accelerator, and Lambda@Edge to serve content or process requests close to end users. There are over 600 Edge Locations in dozens of countries, far more than AWS Regions, allowing sub 10 ms latency for cached or lightweight workloads to users worldwide. Edge Locations are not full Regions; they cannot run general purpose EC2 or RDS workloads.

ElastiCache
A managed in memory caching service that supports Redis (now called ElastiCache for Redis, also branded as Valkey compatible) and Memcached engines. Commonly used as a read through or aside cache in front of RDS or DynamoDB to absorb hot key read traffic and reduce database latency to sub millisecond. ElastiCache Redis supports cluster mode, replication groups, backup/restore, and Pub/Sub.

Elastic Load Balancing (ELB)
The umbrella brand for AWS's managed load balancer fleet, comprising three types: Application Load Balancer (ALB, layer 7 HTTP/HTTPS routing), Network Load Balancer (NLB, layer 4 TCP/UDP at ultra low latency), and Gateway Load Balancer (GWLB, for inline security appliances). Load balancers distribute traffic across targets (EC2, containers, Lambda, IP addresses) in multiple AZs and perform health checks to route away from unhealthy targets.

EventBridge
A serverless event bus that routes events from AWS services, SaaS partners, and custom applications to targets such as Lambda, SQS, SNS, Step Functions, and API destinations. Rules match events by pattern on the JSON event envelope. EventBridge Pipes provide point to point integrations with optional enrichment and filtering, and EventBridge Scheduler replaces CloudWatch Events for cron/rate based scheduling.

Explicit Deny
An IAM policy statement with that immediately overrides any anywhere in the policy evaluation chain. An explicit deny anywhere, in an identity based policy, resource based policy, SCP, RCP, permission boundary, or session policy, results in an unconditional deny. This is used to create non bypassable guardrails: e.g., an SCP explicit deny on cannot be overridden even by an account administrator.

G.

Gateway VPC Endpoint
A VPC routing construct (not an ENI) that directs traffic destined for S3 or DynamoDB through the AWS private network rather than over the public internet or through a NAT Gateway. Routes are added to the route table and traffic never leaves the AWS backbone, improving security posture and eliminating NAT Gateway data processing charges for S3/DynamoDB traffic. As of writing, Gateway endpoints are only available for S3 and DynamoDB; other services use Interface VPC Endpoints (powered by PrivateLink).

GuardDuty
A managed threat detection service that continuously analyzes CloudTrail management and data events, VPC Flow Logs, DNS logs, and EKS audit logs for malicious or anomalous behavior using machine learning and threat intelligence feeds. GuardDuty generates findings (e.g., "EC2 instance communicating with a known C2 server") without requiring agents or infrastructure changes. Enabling GuardDuty takes one click and is strongly recommended as a baseline detective control in every account.

I.

IAM Role
An IAM identity that is assumed, rather than logged into, and grants temporary security credentials (via STS) to the entity that assumes it: an EC2 instance, a Lambda function, a human user, another AWS service, or a cross account principal. Roles have trust policies (who may assume them) and permission policies (what they may do). Roles are the primary mechanism for granting AWS service to service permissions and for federated human access.

Idempotency
The property of an operation such that performing it multiple times produces the same result as performing it once. In distributed systems, idempotency is required wherever at least once delivery is in play, a Lambda function triggered by SQS must produce the same outcome whether it processes a message once or three times. Common implementation patterns include idempotency keys, conditional writes (DynamoDB condition expressions), and deduplication IDs (SQS FIFO queues).

Instance Profile
The container that associates an IAM Role with an EC2 instance, allowing applications running on that instance to retrieve temporary credentials from the EC2 Instance Metadata Service (IMDS) without storing long term credentials. Every EC2 instance that needs to call AWS APIs should have an instance profile rather than embedded access keys. The CDK and console typically create instance profiles automatically when you attach a role to an EC2 instance.

Instance Store
Physically attached ephemeral NVMe or SSD storage on certain EC2 instance types (e.g., i4i, c5d, m5d). Instance store provides very high I/O throughput with low latency because it is local hardware, but all data is permanently lost when the instance is stopped, terminated, or fails. Suitable for temporary scratch space, caches, and buffers, never for durable application data.

Internet Gateway (IGW)
A horizontally scaled, redundant, highly available VPC component that enables bidirectional communication between resources in a VPC and the public internet. A VPC can have at most one IGW attached. Instances in public subnets that have a public IP address (or Elastic IP) and a route to the IGW can send and receive traffic to/from the internet.

K.

KMS (AWS Key Management Service)
A managed service for creating, rotating, and controlling the use of cryptographic keys. KMS keys can be AWS managed (free, automatic rotation), customer managed (more control, small monthly fee per key), or imported. Most AWS storage services (S3, EBS, RDS, DynamoDB) integrate with KMS for server side encryption, and KMS logs every key usage to CloudTrail. At the staff level, KMS policy design, especially cross account key grants and key policies vs. IAM policies, is a frequent topic.

L.

Lambda
AWS's Function as a Service (FaaS) offering that executes code in response to events (HTTP requests via API Gateway, S3 events, SQS messages, scheduled triggers, etc.) without the developer managing servers. Lambda provisions compute, scales to zero when idle, and bills per 1 ms of execution time and GB seconds of memory used. The execution environment lifecycle includes cold starts; mitigations include Provisioned Concurrency and SnapStart.

Launch Template
The EC2 configuration blueprint, AMI ID, instance type, key pair, security groups, IAM instance profile, user data, EBS volumes, that an Auto Scaling Group uses when launching new instances. Launch Templates supersede the older Launch Configurations and support versioning, so you can pin an ASG to a specific template version for reproducibility. They also enable instance level configurations like Nitro Enclave support and detailed monitoring.

M.

Management Events vs. Data Events (CloudTrail)
CloudTrail distinguishes two classes of recorded API activity. Management events (also called "control plane events") record operations on AWS resources themselves, creating an S3 bucket, launching an EC2 instance, attaching an IAM policy. Data events record operations on the contents of resources, GetObject/PutObject on S3, Invoke on Lambda, PutItem on DynamoDB, and are not enabled by default because of their much higher volume and cost. Enabling data events for sensitive buckets or Lambda functions is a common security requirement.

Multi AZ Deployment (RDS)
An RDS configuration in which AWS maintains a synchronous standby replica in a different Availability Zone from the primary instance. Writes are committed to both primary and standby before acknowledgment, ensuring zero data loss (RPO = 0) on AZ failure. Failover is automatic, typically 60, 120 seconds for standard RDS; the new Multi AZ Cluster option reduces this to 35 seconds with two readable standbys.

Multi Region
An architectural pattern in which workloads are deployed and operated in more than one AWS geographic Region to survive an entire regional outage or to serve users globally with low latency. Multi region adds significant complexity around data replication (Aurora Global Database, DynamoDB global tables, S3 Cross Region Replication), traffic routing (Route 53 health checks, Global Accelerator), and operational runbooks. The DR strategies spectrum runs from Pilot Light becomes Warm Standby becomes Active Active, each with decreasing RTO/RPO and increasing cost.

N.

NAT Gateway
A managed, highly available network address translation device deployed into a public subnet that allows EC2 instances and other resources in private subnets to initiate outbound connections to the internet (software updates, API calls, etc.) while blocking unsolicited inbound traffic. NAT Gateways are zonal, one per AZ is needed for HA, and incur both hourly charges and per GB data processing charges. Use Gateway VPC Endpoints for S3 and DynamoDB to avoid routing that traffic through a NAT Gateway.

Network ACL (NACL)
A stateless, subnet level firewall that evaluates inbound and outbound rules in numeric priority order and applies to all resources in the associated subnet. Because NACLs are stateless, return traffic must be explicitly allowed (contrast with Security Groups, which are stateful). NACLs are most often used as a coarse grained emergency block (e.g., blacklisting a malicious IP CIDR) rather than fine grained application security.

P.

Partition Key
The primary dimension by which DynamoDB distributes data across internal storage partitions. Items with the same partition key are co located; items with different partition keys may reside on entirely different nodes. Choosing a high cardinality, evenly accessed partition key is critical, a "hot partition" occurs when a disproportionate share of traffic hits one key value, causing throttling regardless of overall table capacity. Good candidates are UUIDs, user IDs, or composite keys with a random shard suffix.

Permission Boundary
An IAM feature that sets the maximum permissions an IAM entity (user or role) can have, independent of identity based policies. A permission boundary does not grant permissions by itself; the effective permissions are the intersection of the permission boundary and the identity based policy. Used by platform teams to safely delegate permission management to developers while ensuring they cannot exceed a defined ceiling, for example, preventing a developer from granting themselves AdministratorAccess.

Pilot Light
A disaster recovery strategy in which the minimal core components of a secondary environment (e.g., a running database replica, pre configured but stopped EC2 AMIs) are kept ready in a secondary region or AZ but at near zero scale. Recovery requires "turning up the heat", scaling out compute, updating DNS, which yields RTO of tens of minutes. Pilot Light is cheaper than Warm Standby because nearly all compute sits idle.

Point in Time Recovery (PITR)
A backup feature that continuously records transaction level changes so a database can be restored to any second within a retention window (typically up to 35 days for RDS and DynamoDB). PITR for DynamoDB was enhanced in 2025 to be configurable per table and supports restoring to a new table without affecting the source. It protects against accidental data deletion or corruption but is not a substitute for multi region replication for availability.

Policy Evaluation Logic
The multi step algorithm AWS uses to determine whether a given IAM request is allowed or denied. At a high level: (1) any explicit Deny anywhere terminates with Deny; (2) SCPs and RCPs must allow the action; (3) resource based policies may grant access independently; (4) identity based policies must allow the action; (5) permission boundaries and session policies further constrain effective permissions; the result must be Allow in all applicable layers for the request to succeed. An implicit deny (no matching Allow) is also a denial.

R.

RCP (Resource Control Policy)
Introduced by AWS in November 2024, RCPs are an AWS Organizations policy type that restrict what external principals (those outside your organization) can do to your resources, regardless of the resource's own policy. Where SCPs limit what principals within your accounts can do, RCPs lock down what anyone outside your organization can do to resources you own, for example, preventing any external principal from assuming cross account access to your S3 buckets. RCPs apply to resource based policies and are evaluated in the same policy evaluation chain.

RDS (Relational Database Service)
AWS's managed relational database service that handles provisioning, patching, backup, replication, and failover for engines including MySQL, PostgreSQL, MariaDB, Oracle, and SQL Server. "Managed" means AWS manages the OS and database engine; the customer manages schema, queries, and parameter tuning. RDS supports Multi AZ deployments (synchronous standby), read replicas (asynchronous), and point in time recovery. For higher performance and availability, Aurora is the AWS native alternative.

Read Replica
An asynchronously replicated copy of a primary database that serves read traffic, offloading query load from the primary instance. RDS supports up to 15 read replicas for PostgreSQL and MySQL; Aurora can have up to 15 replicas with sub 20 ms replica lag because they share the storage layer. Read replicas can be promoted to standalone primary instances in a DR scenario, but because replication is asynchronous, a small amount of data loss (RPO 0) is possible.

Region
A geographically distinct, fully isolated cluster of AWS datacenters organized as multiple Availability Zones. Each Region (e.g., ) has independent power, networking, and control planes; a failure in one Region does not affect others. Most AWS services are Regional, resources in one Region are invisible to another unless explicitly replicated. AWS adds new Regions periodically; as of mid 2026 there are over 35 launched Regions globally.

Reliability Pillar
One of the six pillars of the AWS Well Architected Framework, focused on ensuring a workload performs its intended function correctly and consistently. Best practices are organized into four areas: foundations (service quotas, network topology), workload architecture (distributed system design, loose coupling), change management (monitoring, auto scaling, deployment safety), and failure management (backup, DR, chaos engineering). The core principle is that failures are inevitable, design to detect, respond to, and recover from them automatically.

Resource Based Policy
An IAM policy attached directly to a resource (e.g., an S3 bucket policy, an SQS queue policy, a KMS key policy, a Lambda resource policy) rather than to an identity. Resource based policies specify who (which principals) can perform what actions on that specific resource and support cross account access by listing external account ARNs as principals. Unlike identity based policies, resource based policies can grant access to AWS services acting on your behalf (e.g., S3 Event Notifications to Lambda).

Root User
The AWS account owner identity created when an AWS account is first opened, associated with the account's email address and having unrestricted access to all services and billing. The root user should be used only for the handful of tasks that require it (changing account email, enabling IAM access to billing, closing the account) and otherwise locked away: enable MFA, delete access keys, and never use root for day to day operations. In an Organizations setup, the management account root user is especially sensitive.

Route 53
AWS's authoritative DNS service and domain registrar, capable of routing traffic with low latency health check aware policies: Simple, Failover, Latency based, Geolocation, Geoproximity, Multi Value Answer, and Weighted. Route 53 Health Checks can monitor endpoint availability and automatically remove unhealthy records from DNS responses. Private Hosted Zones allow DNS resolution of internal names within a VPC without public exposure.

Route Table
A VPC construct that contains a set of rules ("routes") controlling where outbound traffic from associated subnets is directed. Each subnet in a VPC is associated with exactly one route table. A public subnet's route table has a route directing to an Internet Gateway; a private subnet typically routes to a NAT Gateway and has additional routes for VPC Endpoints or Transit Gateways.

RPO (Recovery Point Objective)
The maximum acceptable amount of data loss, measured as time elapsed since the last good backup or replication event. An RPO of zero means no data can be lost (requires synchronous replication); an RPO of one hour means up to one hour of transactions could be lost in the worst case. RPO drives choices about replication strategy (synchronous vs. asynchronous), backup frequency, and data tier architecture.

RTO (Recovery Time Objective)
The maximum acceptable time from the onset of a disaster to the restoration of normal service. An RTO of five minutes requires a near instant failover (Active Active or Warm Standby); an RTO of 24 hours may allow a Backup and Restore strategy. RTO drives decisions about automation, pre provisioned infrastructure, runbook complexity, and multi region investment.

S.

S3 (Simple Storage Service)
AWS's object storage service providing virtually unlimited capacity, 11 nines (99.999999999%) durability through redundant storage across at least three AZs (for standard storage classes), and a flat namespace of buckets and objects. S3 is used for backups, data lakes, static website hosting, AMI/EBS snapshot storage, and as the deployment artifact store for most CI/CD pipelines. Access is controlled via bucket policies, ACLs (deprecated), and IAM.

SCP (Service Control Policy)
An AWS Organizations policy type that acts as a permission guardrail, setting the maximum permissions available to all IAM principals within a member account or OU, it does not grant permissions, only restricts them. An SCP explicit deny cannot be overridden even by the account's root user. As of September 2025, SCPs support the full IAM policy language including condition keys, individual resource ARNs, NotAction with Allow, and wildcards mid string in Action values.

Secrets Manager
A managed service for storing, rotating, and retrieving sensitive credentials (database passwords, API keys, OAuth tokens) with fine grained IAM access controls and automatic rotation via Lambda functions. Unlike SSM Parameter Store (which can also store secrets), Secrets Manager is purpose built for secrets with built in rotation workflows for RDS, Redshift, and DocumentDB. It integrates with GuardDuty for anomalous access detection and with CloudTrail for audit logging.

Security Group
A stateful, instance level virtual firewall that controls inbound and outbound traffic to EC2 instances, RDS databases, Lambda VPC functions, and other ENI attached resources. Because security groups are stateful, response traffic is automatically allowed without an explicit outbound rule. Rules can reference IP CIDRs or other security group IDs (enabling relative rather than IP based rules within a VPC). Security groups are the first line micro segmentation control in AWS networking.

Shared Responsibility Model
AWS's framework dividing security obligations between AWS and the customer. AWS is responsible for security "of" the cloud, the physical infrastructure, hypervisor, global network, and managed service software. Customers are responsible for security "in" the cloud, OS patching, application code, data encryption, IAM configuration, network access controls. The boundary shifts depending on the service abstraction: EC2 involves more customer responsibility than Lambda, which involves more than a managed SaaS.

SNS (Simple Notification Service)
A managed pub/sub messaging service that fans out messages from a topic to multiple subscribed endpoints simultaneously, SQS queues, Lambda functions, HTTP/HTTPS webhooks, email, SMS, and mobile push. SNS provides at least once delivery and, like SQS, does not guarantee ordering in standard topics. SNS FIFO topics (paired with SQS FIFO queues) provide ordering and deduplication for strict sequencing requirements.

SQS (Simple Queue Service)
AWS's managed message queuing service for decoupling producers from consumers. Standard queues provide maximum throughput with at least once delivery and best effort ordering; FIFO queues guarantee exactly once processing (within a message group) and strict ordering at lower throughput. Consumers poll the queue, process messages, then delete them explicitly. Undeliverable messages after a configured number of attempts are moved to a Dead Letter Queue.

Static Stability
An architectural property in which a system continues to operate correctly at steady state without needing to make control plane calls to AWS APIs. A statically stable system pre loads configuration at startup, caches it locally, and relies on already provisioned resources, so an EC2 instance keeps serving traffic even if the EC2 API is down. Static stability is especially important during regional events when control planes may be degraded while data planes continue functioning.

Storage Class (S3)
A tier designation that governs how S3 stores an object (number of AZs, retrieval speed) and the price points for storage, retrieval, and requests. Classes include Standard (high availability, all AZs, frequent access), Standard IA (infrequent access, lower storage cost, retrieval fee), One Zone IA (single AZ, 20% cheaper than Standard IA, reduced availability), Glacier Instant/Flexible/Deep Archive (archival at progressively lower cost and longer retrieval times), and Intelligent Tiering (automatically moves objects between tiers based on access patterns). Check current AWS pricing for exact per GB rates.

STS (AWS Security Token Service)
The service that issues short lived temporary security credentials (access key ID, secret access key, session token) when an IAM principal calls AssumeRole, AssumeRoleWithWebIdentity (OIDC federation), or GetFederationToken. Temporary credentials expire automatically (default 1 hour, configurable up to 12 hours for most roles), reducing the blast radius of credential leakage. Every EC2 instance profile, Lambda execution role, and federated login flows through STS.

Subnet
A range of IP addresses within a VPC, residing entirely in a single Availability Zone. Subnets are classified as public (route table has a default route to an Internet Gateway, resources can have public IPs) or private (no direct internet route; outbound internet access goes through a NAT Gateway or not at all). A well layered VPC architecture has public, private application, and private data subnet tiers across multiple AZs.

T.

Tagging Strategy
An organizational practice of attaching metadata key value pairs to AWS resources to enable cost allocation, access control (ABAC), operational filtering, and compliance reporting. A minimal baseline tag set typically includes Environment, Team, CostCenter, Application, and Owner. AWS Organizations Tag Policies enforce allowed tag values across accounts, and AWS Cost Allocation Tags activate specific tags for cost reporting. Consistent tagging is a prerequisite for accurate FinOps and for attribute based access control (ABAC) with IAM.

Terraform
An open source, cloud agnostic infrastructure as code tool from HashiCorp (now IBM) that uses the HCL declarative language to describe desired infrastructure state. Terraform maintains a state file mapping HCL resources to real provider objects and computes a diff on each plan run to determine what must be created, updated, or destroyed. Unlike CloudFormation, Terraform is not AWS native but supports hundreds of providers, making it common in multi cloud environments.

U.

us east 1
The AWS Region, the oldest, largest, and most feature rich AWS Region, where most new services launch first. Its size and density make it both a feature advantage and a risk: it carries a disproportionate share of global AWS control plane traffic, so historically it has experienced the most high profile service events. Production architectures should not treat as uniquely reliable; active active or DR configurations should span multiple regions including at least one outside.

V.

Visibility Timeout
The period during which SQS hides a message from other consumers after it is received by one consumer, giving that consumer time to process and delete it. If the consumer fails to delete the message before the timeout expires, the message becomes visible again and is eligible for redelivery, the mechanism that makes SQS's at least once guarantee possible. The AWS recommended visibility timeout is at least six times the sum of function timeout and batch window timeout when using Lambda triggers; it can be extended dynamically via ChangeMessageVisibility.

VPC (Virtual Private Cloud)
A logically isolated, software defined network in AWS in which you launch resources. Each VPC has a CIDR block (IPv4, optionally IPv6), is scoped to a single Region, and contains subnets, route tables, security groups, NACLs, and gateways. The default VPC in each Region is fully configured for internet connectivity and suitable for exploration; production workloads use custom VPCs designed to the principle of least network access. VPCs can be connected via VPC Peering, AWS Transit Gateway, or PrivateLink.

W.

Warm Standby
A disaster recovery strategy that keeps a scaled down but fully operational replica of the production environment running in a secondary location (another Region or AZ). Unlike Pilot Light, the secondary is live and can handle traffic immediately, just at reduced capacity. Failover involves updating DNS and scaling out compute to full capacity, yielding RTO of minutes and RPO of seconds. Warm Standby is the middle ground between Pilot Light cost efficiency and Active Active performance.

Well Architected Framework
AWS's official body of architectural best practices, organized into six pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability. Each pillar contains design principles and numbered Best Practices (e.g., ). The AWS Well Architected Tool in the console guides teams through a structured review of their workloads against these principles.

X.

X Ray (AWS X Ray)
AWS's distributed tracing service that records requests as they flow through an application's components and visualizes them as a service map with latency histograms and error/fault rates per node. A trace represents the full lifecycle of a request; a segment is the work done by one service; a subsegment is a discrete unit of work within a segment (e.g., an outbound DynamoDB call). AWS is transitioning from the proprietary X Ray SDK to OpenTelemetry instrumentation (announced late 2025) while keeping the X Ray backend fully supported.

Last verified against AWS documentation and announcements: June 2026.
