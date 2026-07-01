# AWS Dictionary — Staff-Level Engineer Reference

> Exhaustive alphabetical glossary of every term of art used in the Staff-Level AWS guide. One bolded term per entry; 1–3 sentences; examples and analogies where they clarify. Pricing and quota figures are described qualitatively — check current AWS pricing pages for exact numbers.

---

## A

**Active-Active (Multi-Region)**
A disaster-recovery and scalability topology in which two or more regions each serve live production traffic simultaneously, with no "standby" tier sitting idle. Traffic is split by routing policy (latency, geolocation, weighted) and every region's data store must accept writes, requiring conflict-resolution strategies. This pattern delivers the lowest achievable RTO and RPO — potentially near zero — at the highest operational complexity and cost.

**AMI (Amazon Machine Image)**
A pre-baked, immutable template that captures an operating system, application binaries, configuration, and one or more EBS snapshots (or an instance-store root). Launching an EC2 instance is an act of instantiating an AMI; the same AMI can be used to launch identical instances across any AZ in its registered region. AMIs are regional resources and must be copied explicitly to other regions.

**API Gateway**
A fully managed service that exposes HTTP/REST, HTTP/2, and WebSocket APIs to external clients and routes requests to backend targets such as Lambda functions, HTTP endpoints, or other AWS services. It handles TLS termination, authentication, throttling, caching, and request/response transformation. Pairs most naturally with Lambda to form a serverless HTTP backend.

**At-Least-Once Delivery**
A messaging-system guarantee that every message will be delivered to a consumer one or more times — but potentially more than once if an acknowledgment is lost or a timeout fires before deletion. Consumers must be designed for idempotency to survive duplicate deliveries. SQS standard queues and SNS subscriptions both provide at-least-once delivery semantics.

**Aurora (Amazon Aurora)**
AWS's proprietary MySQL- and PostgreSQL-compatible relational engine built on a disaggregated storage layer that replicates data six times across three Availability Zones in a single storage volume, decoupled from the compute tier. Failover to a replica typically completes in under 30 seconds because replicas share the storage layer and lag is usually under 20 ms. Aurora Serverless v2 auto-scales compute capacity in fine-grained increments without stopping the database.

**Auto Scaling Group (ASG)**
A fleet-management construct that maintains a desired number of EC2 instances (or other compute units) and can scale the fleet in or out based on CloudWatch alarms, scheduled actions, or predictive policies. The ASG enforces minimum and maximum bounds and automatically replaces unhealthy instances. Every ASG references a Launch Template that describes what each new instance should look like.

**Availability Zone (AZ)**
An isolated physical datacenter (or cluster of datacenters) within a Region, connected to other AZs in the same Region via low-latency, high-bandwidth redundant fiber. AZs are engineered to be independent failure domains: a power outage, flooding, or networking event in one AZ should not cascade to another. Best practice is to spread stateful resources across at least two (preferably three) AZs for high availability.

**AWS Config**
A continuous compliance and configuration-history service that records the configuration state of AWS resources over time and evaluates them against managed or custom rules. When a resource drifts out of compliance (e.g., an S3 bucket loses its Block Public Access setting), Config flags it and can trigger automatic remediation via SSM Automation. Useful for audit trails, change impact analysis, and regulatory compliance.

**AWS Organizations**
A multi-account management service that groups AWS accounts into a tree of Organizational Units (OUs) and applies governance policies — Service Control Policies, Resource Control Policies, tag policies, and backup policies — centrally. The Management (root) account creates the organization; member accounts are either created within or invited to join. Organizations is the prerequisite for consolidated billing, AWS Control Tower, and centralized security tooling.

---

## B

**Blast Radius**
The scope of damage a single failure or bad deployment can cause; used informally to reason about fault isolation. A change deployed to all regions simultaneously has a large blast radius; a canary deployment to one AZ in one region has a small one. Good architecture limits blast radius by scoping IAM permissions tightly, deploying incrementally, and keeping failure domains isolated.

---

## C

**CDK (AWS Cloud Development Kit)**
An infrastructure-as-code framework that lets engineers define AWS resources using general-purpose programming languages (TypeScript, Python, Java, Go, C#). CDK synthesizes CloudFormation templates under the hood, so the deployment lifecycle is still CloudFormation stacks. High-level constructs ("L2" and "L3") encode opinionated, AWS-recommended defaults, reducing boilerplate compared to raw CloudFormation JSON/YAML.

**CloudFormation**
AWS's native infrastructure-as-code service that provisions and manages resources declaratively from JSON or YAML templates. Resources are grouped into stacks; CloudFormation handles dependency ordering, rollback on failure, and drift detection. A Stack Set extends a template across multiple accounts and regions in a single operation.

**CloudFront**
AWS's global Content Delivery Network (CDN) that caches content at over 600 Edge Locations worldwide, reducing latency for end users and offloading origin traffic. Distributions can sit in front of S3 buckets, ALBs, API Gateways, or custom HTTP origins. CloudFront also integrates with AWS WAF and AWS Shield Advanced for DDoS and layer-7 attack mitigation at the edge.

**CloudTrail**
A service that records API calls made to AWS services as immutable log events — who called what, from where, at what time, and with what parameters. Trails can be scoped to management events, data events, or Insights events, and are typically written to an S3 bucket and optionally streamed to CloudWatch Logs. CloudTrail is the primary audit and forensics tool for AWS API activity.

**CloudWatch**
AWS's native monitoring and observability service for metrics, logs, alarms, dashboards, and anomaly detection. EC2, RDS, Lambda, and most AWS services publish metrics to CloudWatch automatically; custom application metrics can be pushed via the PutMetricData API. CloudWatch Logs Insights allows SQL-like querying of log groups; CloudWatch Alarms trigger SNS notifications or Auto Scaling actions when metrics breach thresholds.

**Cold Start**
The latency penalty incurred when Lambda must initialize a new execution environment — downloading and unpacking the deployment package, starting the runtime, and running initialization code — before handling the first invocation. Cold starts are most noticeable for Java and .NET runtimes and in low-traffic functions. Mitigations include Provisioned Concurrency (keeps environments pre-warmed), Lambda SnapStart (restores from a cached memory snapshot, cutting cold-start time up to 90%, supported on Java 11/17/21, Python 3.12+, .NET 8), and keeping deployment packages small.

**Control Plane**
The administrative API layer of a service responsible for creating, updating, reading, and deleting (CRUD) resources — for example, the EC2 RunInstances API. Control planes are generally more complex, less scaled, and statistically more likely to experience impairment than data planes. A best practice for high availability is to design systems that reach steady state without needing control-plane calls; during an incident, avoid triggering configuration changes that depend on the control plane.

**Cross-AZ Data Transfer**
Network traffic that flows between resources in different Availability Zones within the same Region incurs per-GB data transfer charges. This cost is invisible in small architectures but becomes significant at scale — highly chatty services distributed across AZs can accrue substantial bills. Staff engineers account for cross-AZ traffic costs in architecture reviews, especially for databases, caches, and load balancers.

---

## D

**Data Egress**
Outbound data transfer from AWS to the public internet or to other AWS regions. AWS charges for egress but not (in most cases) for ingress; egress costs are one of the largest variable expenses in cloud bills for data-intensive workloads. Strategies to reduce egress costs include using CloudFront (which has different, often cheaper transfer pricing), co-locating consumers with data, and using VPC endpoints to keep traffic within the AWS network.

**Data Plane**
The runtime execution path of a service that handles live traffic — serving S3 objects, processing EC2 network packets, executing Lambda invocations. Data planes are designed for extreme scale, high availability, and static stability: they operate on locally cached configuration and continue to function even if the control plane is impaired. This is why a running EC2 instance keeps running even if the EC2 API is temporarily unavailable.

**Dead-Letter Queue (DLQ)**
A destination queue (SQS) or topic (SNS) that captures messages or events that could not be successfully processed after a configured number of attempts. DLQs prevent poison-pill messages from blocking a queue indefinitely and provide a safe place to inspect, replay, or alert on failures. Best practice is to set an alarm on the DLQ's ApproximateNumberOfMessagesVisible metric.

**Desired State**
The configuration declared in an IaC template or resource definition that represents what the infrastructure should look like. Tools like CloudFormation, Terraform, and CDK compare desired state with actual state and apply only the necessary changes to reconcile them. Desired state is idempotent by design: applying the same template twice should produce the same result.

**Distributed Tracing**
An observability technique that follows a single request as it propagates through multiple services, attaching a shared trace ID (and per-service span IDs) to every hop. AWS X-Ray is the primary distributed tracing service on AWS; it integrates with Lambda, API Gateway, ECS, and EC2 and generates a service map showing latency and error rates per component. As of late 2025, AWS recommends the OpenTelemetry SDK over the legacy X-Ray SDK for instrumentation.

**Drift (IaC Drift)**
The divergence between the configuration declared in an IaC template and the actual live state of a resource, typically caused by out-of-band changes made through the console, CLI, or SDK. CloudFormation has built-in drift detection and, as of November 2025, drift-aware change sets that can revert drifted resources back to template state. Terraform detects drift on each `plan` run by comparing state file to actual infrastructure.

**DynamoDB**
AWS's fully managed, serverless NoSQL key-value and document database designed for single-digit millisecond latency at any scale. Tables are partitioned by a partition key (and optionally sorted within a partition by a sort key); capacity can be provisioned explicitly or set to on-demand mode. DynamoDB supports global tables (multi-region active-active replication), DynamoDB Streams, and point-in-time recovery.

**Durability vs. Availability**
Two distinct reliability dimensions often conflated. *Durability* is the probability that stored data survives without corruption or loss over time (S3 is designed for 99.999999999% — "11 nines" — durability). *Availability* is the fraction of time a service is accessible and able to accept requests (S3 Standard targets 99.99% availability). High durability does not imply high availability: data can be intact but temporarily inaccessible.

---

## E

**EBS (Elastic Block Store)**
Durable, network-attached block storage volumes that attach to EC2 instances as if they were local disks. EBS volumes persist independently of the EC2 instance lifecycle (unless configured otherwise), are automatically replicated within their AZ, and can be snapshotted to S3. Volume types include gp3 (general purpose), io2 (high-IOPS/durability), st1 (throughput-optimized HDD), and sc1 (cold HDD); io2 Block Express supports Multi-Attach to multiple EC2 instances.

**EC2 (Elastic Compute Cloud)**
AWS's foundational virtual machine service that provides resizable compute capacity in the cloud. Instances run on physical hosts in a chosen AZ, are launched from an AMI, and are billed per second (with a minimum charge). The hundreds of instance families and sizes cover general purpose (M-series), compute optimized (C-series), memory optimized (R/X-series), GPU (P/G-series), and storage optimized (I-series) workloads.

**Edge Location**
A globally distributed Point of Presence (PoP) used by CloudFront, Route 53, AWS Global Accelerator, and Lambda@Edge to serve content or process requests close to end users. There are over 600 Edge Locations in dozens of countries — far more than AWS Regions — allowing sub-10 ms latency for cached or lightweight workloads to users worldwide. Edge Locations are not full Regions; they cannot run general-purpose EC2 or RDS workloads.

**ElastiCache**
A managed in-memory caching service that supports Redis (now called ElastiCache for Redis, also branded as Valkey-compatible) and Memcached engines. Commonly used as a read-through or aside cache in front of RDS or DynamoDB to absorb hot-key read traffic and reduce database latency to sub-millisecond. ElastiCache Redis supports cluster mode, replication groups, backup/restore, and Pub/Sub.

**Elastic Load Balancing (ELB)**
The umbrella brand for AWS's managed load-balancer fleet, comprising three types: Application Load Balancer (ALB, layer-7 HTTP/HTTPS routing), Network Load Balancer (NLB, layer-4 TCP/UDP at ultra-low latency), and Gateway Load Balancer (GWLB, for inline security appliances). Load balancers distribute traffic across targets (EC2, containers, Lambda, IP addresses) in multiple AZs and perform health checks to route away from unhealthy targets.

**EventBridge**
A serverless event bus that routes events from AWS services, SaaS partners, and custom applications to targets such as Lambda, SQS, SNS, Step Functions, and API destinations. Rules match events by pattern on the JSON event envelope. EventBridge Pipes provide point-to-point integrations with optional enrichment and filtering, and EventBridge Scheduler replaces CloudWatch Events for cron/rate-based scheduling.

**Explicit Deny**
An IAM policy statement with `"Effect": "Deny"` that immediately overrides any `"Effect": "Allow"` anywhere in the policy evaluation chain. An explicit deny anywhere — in an identity-based policy, resource-based policy, SCP, RCP, permission boundary, or session policy — results in an unconditional deny. This is used to create non-bypassable guardrails: e.g., an SCP explicit deny on `s3:DeleteBucket` cannot be overridden even by an account administrator.

---

## G

**Gateway VPC Endpoint**
A VPC routing construct (not an ENI) that directs traffic destined for S3 or DynamoDB through the AWS private network rather than over the public internet or through a NAT Gateway. Routes are added to the route table and traffic never leaves the AWS backbone, improving security posture and eliminating NAT Gateway data-processing charges for S3/DynamoDB traffic. As of writing, Gateway endpoints are only available for S3 and DynamoDB; other services use Interface VPC Endpoints (powered by PrivateLink).

**GuardDuty**
A managed threat-detection service that continuously analyzes CloudTrail management and data events, VPC Flow Logs, DNS logs, and EKS audit logs for malicious or anomalous behavior using machine learning and threat intelligence feeds. GuardDuty generates findings (e.g., "EC2 instance communicating with a known C2 server") without requiring agents or infrastructure changes. Enabling GuardDuty takes one click and is strongly recommended as a baseline detective control in every account.

---

## I

**IAM Role**
An IAM identity that is assumed — rather than logged into — and grants temporary security credentials (via STS) to the entity that assumes it: an EC2 instance, a Lambda function, a human user, another AWS service, or a cross-account principal. Roles have trust policies (who may assume them) and permission policies (what they may do). Roles are the primary mechanism for granting AWS service-to-service permissions and for federated human access.

**Idempotency**
The property of an operation such that performing it multiple times produces the same result as performing it once. In distributed systems, idempotency is required wherever at-least-once delivery is in play — a Lambda function triggered by SQS must produce the same outcome whether it processes a message once or three times. Common implementation patterns include idempotency keys, conditional writes (DynamoDB condition expressions), and deduplication IDs (SQS FIFO queues).

**Instance Profile**
The container that associates an IAM Role with an EC2 instance, allowing applications running on that instance to retrieve temporary credentials from the EC2 Instance Metadata Service (IMDS) without storing long-term credentials. Every EC2 instance that needs to call AWS APIs should have an instance profile rather than embedded access keys. The CDK and console typically create instance profiles automatically when you attach a role to an EC2 instance.

**Instance Store**
Physically attached ephemeral NVMe or SSD storage on certain EC2 instance types (e.g., i4i, c5d, m5d). Instance store provides very high I/O throughput with low latency because it is local hardware, but all data is permanently lost when the instance is stopped, terminated, or fails. Suitable for temporary scratch space, caches, and buffers — never for durable application data.

**Internet Gateway (IGW)**
A horizontally scaled, redundant, highly available VPC component that enables bidirectional communication between resources in a VPC and the public internet. A VPC can have at most one IGW attached. Instances in public subnets that have a public IP address (or Elastic IP) and a route to the IGW can send and receive traffic to/from the internet.

---

## K

**KMS (AWS Key Management Service)**
A managed service for creating, rotating, and controlling the use of cryptographic keys. KMS keys can be AWS-managed (free, automatic rotation), customer-managed (more control, small monthly fee per key), or imported. Most AWS storage services (S3, EBS, RDS, DynamoDB) integrate with KMS for server-side encryption, and KMS logs every key usage to CloudTrail. At the staff level, KMS policy design — especially cross-account key grants and key policies vs. IAM policies — is a frequent topic.

---

## L

**Lambda**
AWS's Function-as-a-Service (FaaS) offering that executes code in response to events (HTTP requests via API Gateway, S3 events, SQS messages, scheduled triggers, etc.) without the developer managing servers. Lambda provisions compute, scales to zero when idle, and bills per 1-ms of execution time and GB-seconds of memory used. The execution environment lifecycle includes cold starts; mitigations include Provisioned Concurrency and SnapStart.

**Launch Template**
The EC2 configuration blueprint — AMI ID, instance type, key pair, security groups, IAM instance profile, user data, EBS volumes — that an Auto Scaling Group uses when launching new instances. Launch Templates supersede the older Launch Configurations and support versioning, so you can pin an ASG to a specific template version for reproducibility. They also enable instance-level configurations like Nitro Enclave support and detailed monitoring.

---

## M

**Management Events vs. Data Events (CloudTrail)**
CloudTrail distinguishes two classes of recorded API activity. *Management events* (also called "control-plane events") record operations on AWS resources themselves — creating an S3 bucket, launching an EC2 instance, attaching an IAM policy. *Data events* record operations on the contents of resources — GetObject/PutObject on S3, Invoke on Lambda, PutItem on DynamoDB — and are not enabled by default because of their much higher volume and cost. Enabling data events for sensitive buckets or Lambda functions is a common security requirement.

**Multi-AZ Deployment (RDS)**
An RDS configuration in which AWS maintains a synchronous standby replica in a different Availability Zone from the primary instance. Writes are committed to both primary and standby before acknowledgment, ensuring zero data loss (RPO = 0) on AZ failure. Failover is automatic — typically 60–120 seconds for standard RDS; the new Multi-AZ Cluster option reduces this to ~35 seconds with two readable standbys.

**Multi-Region**
An architectural pattern in which workloads are deployed and operated in more than one AWS geographic Region to survive an entire regional outage or to serve users globally with low latency. Multi-region adds significant complexity around data replication (Aurora Global Database, DynamoDB global tables, S3 Cross-Region Replication), traffic routing (Route 53 health checks, Global Accelerator), and operational runbooks. The DR strategies spectrum runs from Pilot Light → Warm Standby → Active-Active, each with decreasing RTO/RPO and increasing cost.

---

## N

**NAT Gateway**
A managed, highly available network address translation device deployed into a public subnet that allows EC2 instances and other resources in private subnets to initiate outbound connections to the internet (software updates, API calls, etc.) while blocking unsolicited inbound traffic. NAT Gateways are zonal — one per AZ is needed for HA — and incur both hourly charges and per-GB data-processing charges. Use Gateway VPC Endpoints for S3 and DynamoDB to avoid routing that traffic through a NAT Gateway.

**Network ACL (NACL)**
A stateless, subnet-level firewall that evaluates inbound and outbound rules in numeric priority order and applies to all resources in the associated subnet. Because NACLs are stateless, return traffic must be explicitly allowed (contrast with Security Groups, which are stateful). NACLs are most often used as a coarse-grained emergency block (e.g., blacklisting a malicious IP CIDR) rather than fine-grained application security.

---

## P

**Partition Key**
The primary dimension by which DynamoDB distributes data across internal storage partitions. Items with the same partition key are co-located; items with different partition keys may reside on entirely different nodes. Choosing a high-cardinality, evenly accessed partition key is critical — a "hot partition" occurs when a disproportionate share of traffic hits one key value, causing throttling regardless of overall table capacity. Good candidates are UUIDs, user IDs, or composite keys with a random shard suffix.

**Permission Boundary**
An IAM feature that sets the *maximum* permissions an IAM entity (user or role) can have, independent of identity-based policies. A permission boundary does not grant permissions by itself; the effective permissions are the intersection of the permission boundary and the identity-based policy. Used by platform teams to safely delegate permission management to developers while ensuring they cannot exceed a defined ceiling — for example, preventing a developer from granting themselves `AdministratorAccess`.

**Pilot Light**
A disaster-recovery strategy in which the minimal core components of a secondary environment (e.g., a running database replica, pre-configured but stopped EC2 AMIs) are kept ready in a secondary region or AZ but at near-zero scale. Recovery requires "turning up the heat" — scaling out compute, updating DNS — which yields RTO of tens of minutes. Pilot Light is cheaper than Warm Standby because nearly all compute sits idle.

**Point-in-Time Recovery (PITR)**
A backup feature that continuously records transaction-level changes so a database can be restored to any second within a retention window (typically up to 35 days for RDS and DynamoDB). PITR for DynamoDB was enhanced in 2025 to be configurable per-table and supports restoring to a new table without affecting the source. It protects against accidental data deletion or corruption but is not a substitute for multi-region replication for availability.

**Policy Evaluation Logic**
The multi-step algorithm AWS uses to determine whether a given IAM request is allowed or denied. At a high level: (1) any explicit Deny anywhere terminates with Deny; (2) SCPs and RCPs must allow the action; (3) resource-based policies may grant access independently; (4) identity-based policies must allow the action; (5) permission boundaries and session policies further constrain effective permissions; the result must be Allow in all applicable layers for the request to succeed. An implicit deny (no matching Allow) is also a denial.

---

## R

**RCP (Resource Control Policy)**
Introduced by AWS in November 2024, RCPs are an AWS Organizations policy type that restrict what external principals (those outside your organization) can do *to* your resources, regardless of the resource's own policy. Where SCPs limit what principals *within* your accounts can do, RCPs lock down what anyone outside your organization can do to resources you own — for example, preventing any external principal from assuming cross-account access to your S3 buckets. RCPs apply to resource-based policies and are evaluated in the same policy evaluation chain.

**RDS (Relational Database Service)**
AWS's managed relational database service that handles provisioning, patching, backup, replication, and failover for engines including MySQL, PostgreSQL, MariaDB, Oracle, and SQL Server. "Managed" means AWS manages the OS and database engine; the customer manages schema, queries, and parameter tuning. RDS supports Multi-AZ deployments (synchronous standby), read replicas (asynchronous), and point-in-time recovery. For higher performance and availability, Aurora is the AWS-native alternative.

**Read Replica**
An asynchronously replicated copy of a primary database that serves read traffic, offloading query load from the primary instance. RDS supports up to 15 read replicas for PostgreSQL and MySQL; Aurora can have up to 15 replicas with sub-20 ms replica lag because they share the storage layer. Read replicas can be promoted to standalone primary instances in a DR scenario, but because replication is asynchronous, a small amount of data loss (RPO > 0) is possible.

**Region**
A geographically distinct, fully isolated cluster of AWS datacenters organized as multiple Availability Zones. Each Region (e.g., `us-east-1`, `eu-west-1`, `ap-southeast-1`) has independent power, networking, and control planes; a failure in one Region does not affect others. Most AWS services are Regional — resources in one Region are invisible to another unless explicitly replicated. AWS adds new Regions periodically; as of mid-2026 there are over 35 launched Regions globally.

**Reliability Pillar**
One of the six pillars of the AWS Well-Architected Framework, focused on ensuring a workload performs its intended function correctly and consistently. Best practices are organized into four areas: foundations (service quotas, network topology), workload architecture (distributed system design, loose coupling), change management (monitoring, auto-scaling, deployment safety), and failure management (backup, DR, chaos engineering). The core principle is that failures are inevitable — design to detect, respond to, and recover from them automatically.

**Resource-Based Policy**
An IAM policy attached directly to a resource (e.g., an S3 bucket policy, an SQS queue policy, a KMS key policy, a Lambda resource policy) rather than to an identity. Resource-based policies specify *who* (which principals) can perform *what* actions on *that specific resource* and support cross-account access by listing external account ARNs as principals. Unlike identity-based policies, resource-based policies can grant access to AWS services acting on your behalf (e.g., S3 Event Notifications to Lambda).

**Root User**
The AWS account owner identity created when an AWS account is first opened, associated with the account's email address and having unrestricted access to all services and billing. The root user should be used only for the handful of tasks that require it (changing account email, enabling IAM access to billing, closing the account) and otherwise locked away: enable MFA, delete access keys, and never use root for day-to-day operations. In an Organizations setup, the management account root user is especially sensitive.

**Route 53**
AWS's authoritative DNS service and domain registrar, capable of routing traffic with low-latency health-check-aware policies: Simple, Failover, Latency-based, Geolocation, Geoproximity, Multi-Value Answer, and Weighted. Route 53 Health Checks can monitor endpoint availability and automatically remove unhealthy records from DNS responses. Private Hosted Zones allow DNS resolution of internal names within a VPC without public exposure.

**Route Table**
A VPC construct that contains a set of rules ("routes") controlling where outbound traffic from associated subnets is directed. Each subnet in a VPC is associated with exactly one route table. A public subnet's route table has a route directing `0.0.0.0/0` to an Internet Gateway; a private subnet typically routes `0.0.0.0/0` to a NAT Gateway and has additional routes for VPC Endpoints or Transit Gateways.

**RPO (Recovery Point Objective)**
The maximum acceptable amount of data loss, measured as time elapsed since the last good backup or replication event. An RPO of zero means no data can be lost (requires synchronous replication); an RPO of one hour means up to one hour of transactions could be lost in the worst case. RPO drives choices about replication strategy (synchronous vs. asynchronous), backup frequency, and data-tier architecture.

**RTO (Recovery Time Objective)**
The maximum acceptable time from the onset of a disaster to the restoration of normal service. An RTO of five minutes requires a near-instant failover (Active-Active or Warm Standby); an RTO of 24 hours may allow a Backup-and-Restore strategy. RTO drives decisions about automation, pre-provisioned infrastructure, runbook complexity, and multi-region investment.

---

## S

**S3 (Simple Storage Service)**
AWS's object storage service providing virtually unlimited capacity, 11 nines (99.999999999%) durability through redundant storage across at least three AZs (for standard storage classes), and a flat namespace of buckets and objects. S3 is used for backups, data lakes, static website hosting, AMI/EBS snapshot storage, and as the deployment artifact store for most CI/CD pipelines. Access is controlled via bucket policies, ACLs (deprecated), and IAM.

**SCP (Service Control Policy)**
An AWS Organizations policy type that acts as a permission guardrail, setting the maximum permissions available to all IAM principals within a member account or OU — it does not grant permissions, only restricts them. An SCP explicit deny cannot be overridden even by the account's root user. As of September 2025, SCPs support the full IAM policy language including condition keys, individual resource ARNs, `NotAction` with `Allow`, and wildcards mid-string in `Action` values.

**Secrets Manager**
A managed service for storing, rotating, and retrieving sensitive credentials (database passwords, API keys, OAuth tokens) with fine-grained IAM access controls and automatic rotation via Lambda functions. Unlike SSM Parameter Store (which can also store secrets), Secrets Manager is purpose-built for secrets with built-in rotation workflows for RDS, Redshift, and DocumentDB. It integrates with GuardDuty for anomalous access detection and with CloudTrail for audit logging.

**Security Group**
A stateful, instance-level virtual firewall that controls inbound and outbound traffic to EC2 instances, RDS databases, Lambda VPC functions, and other ENI-attached resources. Because security groups are stateful, response traffic is automatically allowed without an explicit outbound rule. Rules can reference IP CIDRs or other security group IDs (enabling relative rather than IP-based rules within a VPC). Security groups are the first-line micro-segmentation control in AWS networking.

**Shared Responsibility Model**
AWS's framework dividing security obligations between AWS and the customer. AWS is responsible for security "of" the cloud — the physical infrastructure, hypervisor, global network, and managed service software. Customers are responsible for security "in" the cloud — OS patching, application code, data encryption, IAM configuration, network access controls. The boundary shifts depending on the service abstraction: EC2 involves more customer responsibility than Lambda, which involves more than a managed SaaS.

**SNS (Simple Notification Service)**
A managed pub/sub messaging service that fans out messages from a topic to multiple subscribed endpoints simultaneously — SQS queues, Lambda functions, HTTP/HTTPS webhooks, email, SMS, and mobile push. SNS provides at-least-once delivery and, like SQS, does not guarantee ordering in standard topics. SNS FIFO topics (paired with SQS FIFO queues) provide ordering and deduplication for strict sequencing requirements.

**SQS (Simple Queue Service)**
AWS's managed message-queuing service for decoupling producers from consumers. Standard queues provide maximum throughput with at-least-once delivery and best-effort ordering; FIFO queues guarantee exactly-once processing (within a message group) and strict ordering at lower throughput. Consumers poll the queue, process messages, then delete them explicitly. Undeliverable messages after a configured number of attempts are moved to a Dead-Letter Queue.

**Static Stability**
An architectural property in which a system continues to operate correctly at steady state without needing to make control-plane calls to AWS APIs. A statically stable system pre-loads configuration at startup, caches it locally, and relies on already-provisioned resources — so an EC2 instance keeps serving traffic even if the EC2 API is down. Static stability is especially important during regional events when control planes may be degraded while data planes continue functioning.

**Storage Class (S3)**
A tier designation that governs how S3 stores an object (number of AZs, retrieval speed) and the price points for storage, retrieval, and requests. Classes include Standard (high availability, all AZs, frequent access), Standard-IA (infrequent access, lower storage cost, retrieval fee), One Zone-IA (single AZ, 20% cheaper than Standard-IA, reduced availability), Glacier Instant/Flexible/Deep Archive (archival at progressively lower cost and longer retrieval times), and Intelligent-Tiering (automatically moves objects between tiers based on access patterns). Check current AWS pricing for exact per-GB rates.

**STS (AWS Security Token Service)**
The service that issues short-lived temporary security credentials (access key ID, secret access key, session token) when an IAM principal calls `AssumeRole`, `AssumeRoleWithWebIdentity` (OIDC federation), or `GetFederationToken`. Temporary credentials expire automatically (default 1 hour, configurable up to 12 hours for most roles), reducing the blast radius of credential leakage. Every EC2 instance profile, Lambda execution role, and federated login flows through STS.

**Subnet**
A range of IP addresses within a VPC, residing entirely in a single Availability Zone. Subnets are classified as *public* (route table has a default route to an Internet Gateway, resources can have public IPs) or *private* (no direct internet route; outbound internet access goes through a NAT Gateway or not at all). A well-layered VPC architecture has public, private-application, and private-data subnet tiers across multiple AZs.

---

## T

**Tagging Strategy**
An organizational practice of attaching metadata key-value pairs to AWS resources to enable cost allocation, access control (ABAC), operational filtering, and compliance reporting. A minimal baseline tag set typically includes `Environment`, `Team`, `CostCenter`, `Application`, and `Owner`. AWS Organizations Tag Policies enforce allowed tag values across accounts, and AWS Cost Allocation Tags activate specific tags for cost reporting. Consistent tagging is a prerequisite for accurate FinOps and for attribute-based access control (ABAC) with IAM.

**Terraform**
An open-source, cloud-agnostic infrastructure-as-code tool from HashiCorp (now IBM) that uses the HCL declarative language to describe desired infrastructure state. Terraform maintains a state file mapping HCL resources to real provider objects and computes a diff on each `plan` run to determine what must be created, updated, or destroyed. Unlike CloudFormation, Terraform is not AWS-native but supports hundreds of providers, making it common in multi-cloud environments.

---

## U

**us-east-1**
The `US East (N. Virginia)` AWS Region — the oldest, largest, and most feature-rich AWS Region, where most new services launch first. Its size and density make it both a feature advantage and a risk: it carries a disproportionate share of global AWS control-plane traffic, so historically it has experienced the most high-profile service events. Production architectures should not treat `us-east-1` as uniquely reliable; active-active or DR configurations should span multiple regions including at least one outside `us-east-1`.

---

## V

**Visibility Timeout**
The period during which SQS hides a message from other consumers after it is received by one consumer, giving that consumer time to process and delete it. If the consumer fails to delete the message before the timeout expires, the message becomes visible again and is eligible for redelivery — the mechanism that makes SQS's at-least-once guarantee possible. The AWS-recommended visibility timeout is at least six times the sum of function timeout and batch window timeout when using Lambda triggers; it can be extended dynamically via `ChangeMessageVisibility`.

**VPC (Virtual Private Cloud)**
A logically isolated, software-defined network in AWS in which you launch resources. Each VPC has a CIDR block (IPv4, optionally IPv6), is scoped to a single Region, and contains subnets, route tables, security groups, NACLs, and gateways. The default VPC in each Region is fully configured for internet connectivity and suitable for exploration; production workloads use custom VPCs designed to the principle of least network access. VPCs can be connected via VPC Peering, AWS Transit Gateway, or PrivateLink.

---

## W

**Warm Standby**
A disaster-recovery strategy that keeps a scaled-down but fully operational replica of the production environment running in a secondary location (another Region or AZ). Unlike Pilot Light, the secondary is live and can handle traffic immediately — just at reduced capacity. Failover involves updating DNS and scaling out compute to full capacity, yielding RTO of minutes and RPO of seconds. Warm Standby is the middle ground between Pilot Light cost efficiency and Active-Active performance.

**Well-Architected Framework**
AWS's official body of architectural best practices, organized into six pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability. Each pillar contains design principles and numbered Best Practices (e.g., `REL11-BP04: Rely on the data plane, not the control plane, during recovery`). The AWS Well-Architected Tool in the console guides teams through a structured review of their workloads against these principles.

---

## X

**X-Ray (AWS X-Ray)**
AWS's distributed tracing service that records requests as they flow through an application's components and visualizes them as a service map with latency histograms and error/fault rates per node. A *trace* represents the full lifecycle of a request; a *segment* is the work done by one service; a *subsegment* is a discrete unit of work within a segment (e.g., an outbound DynamoDB call). AWS is transitioning from the proprietary X-Ray SDK to OpenTelemetry instrumentation (announced late 2025) while keeping the X-Ray backend fully supported.

---

*Last verified against AWS documentation and announcements: June 2026.*
