# Knowing the Platform's Own Failure Modes — and Reading the Log
> **The capstone skill**: You no longer just build on AWS — you understand how AWS breaks and can prove from logs exactly what happened.

**Tier:** Master  ·  **Lesson handle:** Run a forensic CloudTrail investigation to reconstruct the API-call lineage behind a security or change event, AND given a regional-outage scenario, identify which of your dependencies sit on the failing control plane vs the surviving data plane — then write the one-paragraph root cause and the architectural change that removes the dependency.

---

## Intuition

Imagine you are a structural engineer, not just an architect. An architect designs the building. A structural engineer understands how the building actually fails — which load paths collapse under which conditions, which connections are the weak points, and how a failure in one column propagates to adjacent spans. The architect trusts the building; the structural engineer can read the forensic report after the earthquake and tell you exactly which bolt gave out first.

That is what this rung is about. After nine lessons you can design sophisticated systems on AWS. Now you learn how the platform itself fails, why those failures cascade in non-obvious ways, and how to read the audit trail afterward with enough precision to reconstruct the exact sequence of events — whether the event was a security breach, an accidental deletion, or a service outage that started in a DNS race condition and degraded 140 services over fourteen hours.

The core mental model has two parts:

**Part 1 — The control plane is not the data plane.** Once you have provisioned a resource, running it does not require the control plane. An EC2 instance does not call the EC2 control plane to keep sending packets. An Auto Scaling group does not call the Auto Scaling API to keep routing traffic through a load balancer that has already been configured. The data plane is the thing that moves your bytes at runtime. The control plane is the thing you use to change configuration. Control planes fail more often than data planes (they have more moving parts), and when they fail, your existing resources can keep running — if you designed for it. If you did not, even a brief control plane impairment becomes an outage.

**Part 2 — CloudTrail is the system of record.** Every API call against every AWS service generates a CloudTrail event. That event records who called it (the full identity chain: IAM user, assumed role, federated identity), from where (IP address, user agent), what they asked for, what AWS responded, and when. If something changed in your infrastructure — a security group was opened, a key was deleted, a bucket was made public — CloudTrail has the receipt. Your job as a staff engineer is to know how to read that receipt quickly and precisely.

---

## What's Actually Happening

### How AWS Itself Fails: The Architecture of an Outage

AWS services are not monolithic. Each service is itself a distributed system with a control plane and a data plane. The control plane handles create/modify/delete operations and the internal management machinery (auto-placement, DNS registration, health-check updates). The data plane handles the actual traffic: serving S3 objects, routing packets, evaluating Lambda invocations.

**The us-east-1 concentration problem.** The US East (N. Virginia) region is not just a region — it is where many of AWS's global control planes are physically anchored. IAM, STS, Route 53, CloudFront, the AWS management console authentication path, and several internal AWS control services run primarily from us-east-1. When us-east-1 degrades, the blast radius is not limited to workloads in us-east-1. It reaches customers in eu-west-1 who suddenly cannot assume IAM roles, customers using CloudFront distributions that cannot update their origin mappings, and Route 53 resolution that behaves inconsistently for global records.

**The October 2025 DynamoDB-DNS cascade.** The most instructive recent example: in October 2025, AWS experienced a 14+ hour degradation in us-east-1. The root cause was a subtle DNS race condition in DynamoDB's internal management system. DynamoDB is not just a customer-facing database — it is also a foundational internal service that dozens of AWS services use for their own control-plane state. When the DNS management layer misbehaved, it caused a cascade: services that needed to resolve internal DynamoDB endpoints for their own bookkeeping began failing. This spread to EC2, Lambda, ECS/EKS, NLB, and over 140 downstream services. The outage affected an estimated 30–40% of global AWS workloads, not because those workloads used DynamoDB directly, but because the services they did use depended on it internally. The lesson: AWS's own internal service dependencies are invisible to you, but they determine your blast radius.

```mermaid
flowchart TD
    A[DNS race condition in DynamoDB's internal management system] --> B[Internal DynamoDB endpoints unresolvable]
    B --> C[Services that use DynamoDB for their own control-plane state fail]
    C --> D[EC2]
    C --> E[Lambda]
    C --> F[ECS / EKS]
    C --> G[NLB]
    D --> H[140+ downstream services degraded]
    E --> H
    F --> H
    G --> H
    H --> I[eu-west-1 customers can't assume IAM roles]
    H --> J[CloudFront can't update origin mappings]
    H --> K[~30-40% of global AWS workloads affected]
```
**A single internal DNS race in one region's DynamoDB control plane cascaded through hidden service-to-service dependencies to degrade 140+ services worldwide — none of it visible from outside AWS.**

**Hidden cross-service dependency chains.** Every managed AWS service has a control plane that depends on other AWS services internally. Lambda's scaling machinery calls internal services to place function containers. RDS failover calls Route 53 to flip the CNAME on your endpoint. EKS calls EC2 APIs to provision and register nodes. You cannot enumerate all of these dependencies from the outside — AWS does not publish them in full detail. What you can do is classify your own architecture's external-facing dependencies into the two categories that matter: control-plane-only (you need this to make configuration changes) and data-plane (you need this for live traffic). Then design so that live traffic never depends on control-plane availability at runtime.

### The Control Plane / Data Plane Split in Practice

Here are the concrete survivability rules for common services:

| Service | Data plane survives control plane impairment? | Notes |
|---|---|---|
| EC2 instances (already running) | Yes | Existing instances keep running; you cannot launch new ones |
| ELB / ALB / NLB (already provisioned) | Yes | In-flight connections continue; you cannot add/remove targets dynamically |
| Auto Scaling groups (already running) | Partial | Existing capacity runs; scale-out may be impaired if EC2 or Auto Scaling API is degraded |
| Lambda (already deployed, in-region) | Usually yes | Invocations of deployed functions continue; new deployments, cold-starts requiring new container placement may fail |
| RDS (already running) | Yes, with caveat | The running instance serves queries; a Multi-AZ failover involves DNS TTL propagation, which requires Route 53 control plane to work correctly |
| Route 53 DNS resolution | Yes (resolvers cache) | Existing cached records resolve; record updates propagate slowly or not at all |
| IAM / STS (role assumption) | Impaired | New AssumeRole calls may fail if us-east-1 IAM control plane is degraded — this is the non-obvious global dependency |
| CloudFront (existing distributions) | Yes for cached content | Origin fetches still work; cannot update distribution configuration |
| Secrets Manager / Parameter Store | Partial | Reads of existing secrets work from the data plane; some rotation control-plane operations may fail |

The practical upshot: **if your application assumes an IAM role at runtime on every request** (rather than at startup, caching the credentials until they expire), a us-east-1 IAM degradation will break your application in eu-west-2. This is not hypothetical — it is a pattern that bit many teams during the October 2025 event.

### Static Stability: The Design Pattern That Prevents This

Static stability means your system can survive in its current state without making any control-plane calls. The goal is to reach a "steady state" before a failure and then coast through it without needing the control plane to do anything new.

Concrete practices:
- **Pre-provision capacity before you need it.** Do not rely on Auto Scaling to add new instances during an outage — provision enough to handle peak load already running.
- **Cache credentials aggressively.** AWS SDKs cache IAM credentials until shortly before they expire. Do not call STS inside a hot request path. Warm your credential cache at startup.
- **Hard-code AMI IDs and configuration into launch templates** rather than calling SSM Parameter Store to look them up at launch time. If Parameter Store is degraded, your ASG cannot launch new instances.
- **Use Route 53 TTLs deliberately.** For DNS records that point to application endpoints, a TTL of 60 seconds means every record change takes 60 seconds to propagate — but it also means resolvers have cached the current answer for up to 60 seconds after a control-plane issue. Know your TTLs; they are your grace period.
- **Gateway endpoints for S3 and DynamoDB.** Gateway endpoints do not go through NAT or any intermediate service — they route directly within the AWS network fabric. They also eliminate a control-plane dependency (NAT Gateway itself) from your data path.
- **Avoid required calls to metadata service (IMDS) or Secrets Manager in the hot path.** Fetch credentials and secrets at cold start, cache them, refresh on a background thread.

### CloudTrail: The System of Record

CloudTrail records every API call made against an AWS service in your account (and, with AWS Organizations, across all accounts). It is the authoritative log for four things: security forensics, operational root cause analysis, compliance audit, and change management.

**Management events vs. data events.** This distinction determines what you are paying for and what gaps you have.

- **Management events** (also called "control plane events" in the CloudTrail documentation) record operations that create, modify, or delete AWS resources: `RunInstances`, `CreateBucket`, `PutBucketPolicy`, `DeleteSecurityGroup`, `AssumeRole`, `CreateUser`, `AttachRolePolicy`. These are logged by default when you create a trail — you get them for free (no per-event charge beyond storage).
- **Data events** record individual operations on or within a resource: `s3:GetObject`, `s3:PutObject`, `DynamoDB:PutItem`, `Lambda:InvokeFunction`. They are off by default because a busy S3 bucket can generate millions of events per hour. You pay per-event for data events. Enable them only where you need the visibility — typically S3 buckets holding sensitive data, DynamoDB tables with audit requirements, and Lambda functions whose invocation history matters for compliance.

**Advanced event selectors** (the current best practice, superseding basic event selectors) let you filter with precision: include only `s3:DeleteObject` on a specific bucket ARN, include only Lambda invocations for functions matching a tag, exclude `GetObject` calls from a known read-heavy service account to reduce noise and cost.

**CloudTrail Insights.** As of late 2025, CloudTrail Insights expanded to cover data events, not just management events. Insights establishes a normal baseline of API call rates and alerts when it detects anomalous spikes or droughts. This is useful for catching credential misuse early: if an IAM role that normally makes 10 `AssumeRole` calls per hour suddenly makes 10,000, Insights fires an event.

**The event anatomy.** Every CloudTrail record is a JSON object. The fields that matter most for forensics:

```json
{
  "eventTime": "2025-10-19T14:32:07Z",
  "eventSource": "sts.amazonaws.com",
  "eventName": "AssumeRole",
  "userIdentity": {
    "type": "IAMUser",
    "principalId": "AIDAIOSFODNN7EXAMPLE",
    "arn": "arn:aws:iam::123456789012:user/alice",
    "accountId": "123456789012",
    "accessKeyId": "AKIAIOSFODNN7EXAMPLE",
    "sessionContext": {
      "attributes": {
        "mfaAuthenticated": "false",
        "creationDate": "2025-10-19T14:30:00Z"
      }
    }
  },
  "requestParameters": {
    "roleArn": "arn:aws:iam::987654321098:role/CrossAccountAdmin",
    "roleSessionName": "alice-session"
  },
  "sourceIPAddress": "203.0.113.44",
  "userAgent": "aws-cli/2.13.0",
  "responseElements": {
    "credentials": {
      "accessKeyId": "ASIAIOSFODNN7EXAMPLE",
      "expiration": "2025-10-19T20:32:07Z"
    }
  },
  "requestID": "...",
  "eventID": "...",
  "readOnly": false,
  "recipientAccountId": "987654321098"
}
```

From this single record you can answer: an IAM user named `alice` in account `123456789012`, using long-term access key `AKIA...`, from IP `203.0.113.44` (not using MFA), assumed a cross-account role granting `CrossAccountAdmin` privileges in account `987654321098` at 14:32 UTC. The temporary credentials she received expire at 20:32. Everything that happens in account `987654321098` under session name `alice-session` in that window is attributable to this one event.

**The role chain.** When a human assumes Role A, and Role A's code then assumes Role B, and Role B calls EC2 to delete an instance, CloudTrail records three events — the two `AssumeRole` calls and the `TerminateInstances` call. The third event's `userIdentity` field contains a `sessionContext.sessionIssuer` pointing back to Role B, and if you query the `accessKeyId` in that event you can trace it back through the chain. This is the "API-call lineage" the lesson handle refers to: reconstructing the full causal chain from a final action back to the original human identity.

```mermaid
sequenceDiagram
    actor alice as alice (IAMUser)
    participant STS
    participant RoleA as Role A session
    participant RoleB as Role B session
    participant EC2

    alice->>STS: AssumeRole(Role A)
    STS-->>alice: temp creds AKID-A
    RoleA->>STS: AssumeRole(Role B)<br/>sessionIssuer = Role A
    STS-->>RoleA: temp creds AKID-B
    RoleB->>EC2: TerminateInstances<br/>sessionIssuer = Role B
    Note over alice,EC2: CloudTrail logs all 3 calls,<br/>each sessionIssuer links back one hop
```
**Three separate CloudTrail events, chained by `sessionIssuer`, let you walk backward from the final destructive call to the original human identity.**

**Querying CloudTrail with Athena.** The standard pattern for forensic investigation:

1. CloudTrail delivers logs as gzipped JSON to an S3 bucket, organized by `account-id/region/year/month/day`.
2. You create an Athena table pointed at the bucket using the CloudTrail partition projection format.
3. You query with SQL.

The Athena table schema for CloudTrail has the useridentity column as a nested struct. To query it correctly use dot notation:

```sql
-- Find all AssumeRole calls from a suspicious IP in the last 24 hours
SELECT
  eventtime,
  useridentity.arn,
  useridentity.type,
  requestparameters,
  sourceipaddress,
  useragent,
  recipientaccountid
FROM cloudtrail_logs
WHERE eventname = 'AssumeRole'
  AND sourceipaddress = '203.0.113.44'
  AND eventtime > to_iso8601(current_timestamp - interval '24' hour)
ORDER BY eventtime;

-- Trace all actions taken by a temporary access key
SELECT
  eventtime,
  eventsource,
  eventname,
  useridentity.sessioncontext.sessionissuer.arn,
  errorcode,
  errormessage
FROM cloudtrail_logs
WHERE useridentity.accesskeyid = 'ASIAIOSFODNN7EXAMPLE'
ORDER BY eventtime;

-- Find DeleteObject calls on a sensitive bucket in the past week
SELECT
  eventtime,
  useridentity.arn,
  requestparameters,
  sourceipaddress
FROM cloudtrail_logs
WHERE eventsource = 's3.amazonaws.com'
  AND eventname = 'DeleteObject'
  AND json_extract_scalar(requestparameters, '$.bucketName') = 'my-sensitive-bucket'
  AND eventtime > to_iso8601(current_timestamp - interval '7' day)
ORDER BY eventtime;
```

**What CloudTrail does not capture.** CloudTrail records the API call, not the payload. If someone calls `PutObject` to upload a file, CloudTrail records that the call happened, but not the file contents. Similarly, CloudTrail records `RunInstances` but not the commands that were later run inside the instance (that's CloudWatch Logs / Systems Manager Session Manager). And CloudTrail has a delivery lag — events typically appear in S3 within 15 minutes, but can be delayed. For real-time alerting, use EventBridge rules on CloudTrail events rather than polling S3.

**CloudTrail Lake (note: review AWS current offerings).** AWS introduced CloudTrail Lake as a managed event data store with SQL query capabilities. As of mid-2026 AWS announced changes to CloudTrail Lake's availability for new customers — check current AWS documentation before designing around it. The S3 + Athena pattern remains a reliable, well-supported alternative.

### Cost Forensics: The Classic Traps

A staff engineer is also responsible for knowing when the bill is telling you something architecturally wrong. The three most common cost surprises in AWS bills are all networking-related:

**Trap 1: NAT Gateway data processing + cross-AZ stacking.** NAT Gateway costs in us-east-1 are approximately $0.045/hour per gateway (roughly $32/month just to exist) plus $0.045/GB of data processed. For traffic that exits to the internet, you also pay egress ($0.09/GB), making internet-bound traffic cost approximately $0.135/GB total when routed through NAT. The cross-AZ multiplier makes this worse: if you have one NAT Gateway in AZ-a and EC2 instances in AZ-b sending traffic through it, each byte crosses an AZ boundary ($0.01/GB per direction) before hitting the NAT Gateway, and then again on the return path. High-throughput applications in a three-AZ architecture with centralized NAT commonly generate thousands of dollars per month in avoidable cross-AZ charges alone.

**Fix:** Deploy one NAT Gateway per AZ (eliminates cross-AZ charges for internet traffic), and add Gateway VPC Endpoints for S3 and DynamoDB (free, eliminates NAT processing charges for those services entirely). Gateway endpoints are the highest-ROI single change in most AWS cost audits.

**Trap 2: Cross-AZ data transfer in general.** Any traffic that crosses an AZ boundary costs $0.01/GB per direction — this includes EC2-to-EC2 traffic, traffic between services in different AZs, and traffic between a load balancer and its targets in different AZs. For high-throughput services (ML training jobs, data pipelines, real-time analytics), this is a meaningful cost. Interface VPC Endpoints for other AWS services ($0.01/GB) are still cheaper than routing through NAT ($0.045/GB).

**Fix:** Use Availability Zone affinity where latency permits (e.g., placement groups, AZ-aware traffic routing). Understand your inter-AZ traffic topology before you scale.

**Trap 3: Idle provisioned capacity.** RDS instances, ElastiCache clusters, Redshift nodes, and EC2 Reserved Instances all charge whether you use them or not. The most expensive word in AWS is "provisioned." DynamoDB provisioned capacity, Kinesis shards, and NAT Gateways (hourly charge regardless of traffic) all accumulate cost in silence. A single forgotten `db.r5.4xlarge` RDS instance running at 2% CPU costs over $1,000/month.

**Fix:** Use Cost Explorer's "Idle Resources" recommendations, set up AWS Budgets with anomaly detection alerts, and build the habit of tagging every resource with an owner and project so idle resources have an accountable team.

**The cost forensic workflow.** When you see an unexpected charge in the AWS bill:
1. Open Cost Explorer, group by Service, then by Usage Type within that service.
2. The Usage Type string is the key: `DataTransfer-Regional-Bytes` is cross-AZ; `NatGateway-Bytes` is NAT processing; `DataTransfer-Out-Bytes` is internet egress.
3. For S3 costs, enable S3 Storage Lens and look at request counts by operation — `LIST` calls from misconfigured clients are a common culprit.
4. For unexpected Compute costs, check CloudTrail for `RunInstances` events you did not author — unexplained capacity is a security signal as much as a cost signal.

### What AWS Will and Won't Tell You in a Post-Incident Report

After a significant outage, AWS publishes a Post-Event Summary (PES) on the AWS Health Dashboard. PES documents remain available for at least five years. Here is what they typically contain and what they consistently omit:

**What you will get:**
- A timeline of when the event started and ended
- The root cause, described at a conceptual level ("a DNS management race condition")
- The scope of impact ("services in us-east-1 experienced elevated error rates")
- Actions AWS has taken to prevent recurrence ("we have added additional validation to the DNS management pipeline")

**What you will not get:**
- The exact percentage of customer requests that failed
- Which specific internal services depend on which other internal services
- The full blast radius across regions for global control plane issues
- Precise financial impact to AWS or customers
- Details about any internal alert failures or delayed detection

**The practical implication:** You cannot use the PES to build a complete dependency map of AWS internals. What you can do is use the event as a signal: whenever AWS publishes a PES for a service you use, check whether your architecture had a hidden dependency on that control plane, and add a resilience test or static stability improvement to your backlog.

The AWS Health Dashboard has two views: the public service health page (every service in every region) and the Personal Health Dashboard (PHD), which shows events that actually affected resources in your account. PHD can be integrated with EventBridge to fire alerts and runbooks automatically when AWS degrades a service you are using. This is the correct operational posture — do not poll the public health page, subscribe to your personal events.

---

## The Workflow (Copy This)

This is a two-part procedure: a CloudTrail forensic investigation, followed by a control-plane dependency audit.

### Part A: CloudTrail Forensic Investigation

**Step 1: Confirm your trail is capturing the right events.**

```bash
# List trails and their status
aws cloudtrail describe-trails --include-shadow-trails

# Verify a specific trail is logging and delivering
aws cloudtrail get-trail-status --name my-org-trail

# Check what event selectors are configured
aws cloudtrail get-event-selectors --trail-name my-org-trail
```

You need: a multi-region trail enabled, delivering to an S3 bucket, with management events on Read/Write. If you also need S3 object-level or Lambda invocation history, data events must be explicitly enabled.

**Step 2: Set up Athena if you have not already.**

In the Athena console, create a new table using the CloudTrail template (under "Create table from S3 bucket data"). Alternatively, use the following DDL, substituting your S3 prefix and account/region:

```sql
CREATE EXTERNAL TABLE cloudtrail_logs (
    eventversion STRING,
    useridentity STRUCT<
        type:STRING,
        principalid:STRING,
        arn:STRING,
        accountid:STRING,
        accesskeyid:STRING,
        username:STRING,
        sessioncontext:STRUCT<
            sessionissuer:STRUCT<
                type:STRING,
                principalid:STRING,
                arn:STRING,
                accountid:STRING,
                username:STRING>,
            attributes:STRUCT<
                mfaauthenticated:STRING,
                creationdate:STRING>>>,
    eventtime STRING,
    eventsource STRING,
    eventname STRING,
    awsregion STRING,
    sourceipaddress STRING,
    useragent STRING,
    errorcode STRING,
    errormessage STRING,
    requestparameters STRING,
    responseelements STRING,
    requestid STRING,
    eventid STRING,
    recipientaccountid STRING,
    serviceeventdetails STRING,
    sharedeventid STRING,
    vpcendpointid STRING
)
PARTITIONED BY (region STRING, year STRING, month STRING, day STRING)
ROW FORMAT SERDE 'com.amazon.emr.hive.serde.CloudTrailSerde'
STORED AS INPUTFORMAT 'com.amazon.emr.cloudtrail.CloudTrailInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION 's3://YOUR-CLOUDTRAIL-BUCKET/AWSLogs/YOUR-ACCOUNT-ID/CloudTrail/';
```

Run `MSCK REPAIR TABLE cloudtrail_logs;` to load partitions.

**Step 3: Identify the triggering event.**

Start broad. If you know an approximate time window and a service, filter on those:

```sql
-- What happened in IAM in the last 2 hours?
SELECT eventtime, eventname, useridentity.arn, sourceipaddress, errorcode
FROM cloudtrail_logs
WHERE eventsource = 'iam.amazonaws.com'
  AND eventtime > to_iso8601(current_timestamp - interval '2' hour)
ORDER BY eventtime DESC
LIMIT 100;
```

**Step 4: Trace the identity chain backward.**

Once you identify the key event, grab the `accessKeyId` from `useridentity` and trace all actions taken with that key:

```sql
SELECT eventtime, eventsource, eventname, awsregion,
       useridentity.sessioncontext.sessionissuer.arn AS issuer_role,
       requestparameters, errorcode
FROM cloudtrail_logs
WHERE useridentity.accesskeyid = 'ASIA...'
ORDER BY eventtime;
```

If the key was a temporary credential from an `AssumeRole` call, find the original `AssumeRole` event:

```sql
-- Find the AssumeRole that issued this access key
SELECT eventtime, useridentity.arn AS caller, requestparameters, sourceipaddress
FROM cloudtrail_logs
WHERE eventname = 'AssumeRole'
  AND responseelements LIKE '%ASIA...%'
ORDER BY eventtime;
```

**Step 5: Reconstruct the full lineage.**

Build a timeline:
```
T-00:00  alice (IAMUser, AKID:AKIA...) called AssumeRole for CrossAccountAdmin from 203.0.113.44 (no MFA)
T-00:03  CrossAccountAdmin session (AKID:ASIA...) called ListBuckets in account 987654321098
T-00:05  CrossAccountAdmin session called PutBucketPolicy on bucket "prod-data" — made public
T-00:07  CrossAccountAdmin session called CreateAccessKey for root account — THIS IS THE SMOKING GUN
```

**Step 6: Write the root cause paragraph.** See "Produce the Artifact" below.

---

### Part B: Control Plane Dependency Audit

**Step 1: List your runtime dependencies.**

For each component in your architecture, ask: "What AWS API calls does this component make while serving live traffic (not during deployment)?"

Common runtime control-plane calls that should be eliminated or cached:
- `sts:AssumeRole` per request
- `ssm:GetParameter` per request
- `secretsmanager:GetSecretValue` per request (not cached)
- `ec2:DescribeInstances` per request (service discovery via polling)
- `route53:ChangeResourceRecordSets` during failover logic (this is fine — just know it requires the Route 53 control plane)

**Step 2: Classify each dependency.**

| Dependency | Control plane or data plane? | Survives us-east-1 impairment? | Mitigation |
|---|---|---|---|
| S3 GetObject | Data plane | Yes | None needed |
| STS AssumeRole at startup | Control plane | No — if cached, yes | Cache credentials; background refresh |
| RDS query | Data plane | Yes (if already connected) | Connection pool; do not reconnect in hot path |
| Route 53 resolution (cached) | Data plane | Yes (TTL-based) | Know your TTL; reduce it before planned changes |
| Secrets Manager GetSecretValue | Partial | Degraded | Cache at startup; use SDK's built-in caching |
| EC2 RunInstances (scaling) | Control plane | No | Pre-provision; use static capacity floors |

**Step 3: For each control-plane dependency in the live path, write the mitigation.**

The form is always one of: cache it, pre-provision it, or eliminate it via a different architectural pattern.

**Step 4: Test static stability.**

Simulate a control-plane outage by blocking outbound calls to the relevant endpoints using a security group or a network ACL in a staging environment. Verify that live traffic continues to flow. This is uncomfortable — it means your service needs to tolerate being "frozen" in its current state. That is the point.

---

## Produce the Artifact

The artifact for this rung has two parts. Write both as if you are presenting to the on-call team and the post-incident review.

### Part 1: Forensic Root Cause Paragraph

This is the standard form for a CloudTrail-based root cause statement. Fill it in from your Athena investigation:

---

**Root Cause Statement (template)**

At `[TIME UTC]`, IAM identity `[ARN]` operating from IP address `[SOURCE IP]` (user agent: `[AGENT]`) assumed role `[ROLE ARN]` in account `[ACCOUNT ID]`. The temporary credentials issued (`[AKID prefix]`) were used over the following `[N minutes]` to perform `[list of eventNames]`. The first anomalous action was `[eventName]` at `[TIME]`, which `[plain-language description of what it did]`. This was followed by `[eventName]` at `[TIME]`, which constituted the primary impact event. The original identity had `[MFA/no MFA]` at the time of role assumption. The role `[ROLE ARN]` was created on `[date]` and had previously been assumed only from `[expected IP range / service]`; this assumption from `[SOURCE IP]` is anomalous. The remediation steps were: `[revoke the temporary credentials via IAM deny policy, rotate the affected access key, remediate the bucket policy / security group / etc.]`.

---

### Part 2: Outage Dependency Table and Architectural Change

Given a hypothetical scenario — "us-east-1 is experiencing degraded IAM/STS and DNS management services, as in October 2025" — fill in this table for your architecture:

| Component | What it calls at runtime | Control plane? | Survives outage? | Change required |
|---|---|---|---|---|
| API service (ECS) | STS:AssumeRole for DynamoDB access | Control plane | No — fix: cache creds | Add SDK credential caching, 6h cache TTL |
| Lambda function | SecretsManager:GetSecretValue per invoke | Control plane | No — fix: cache | Cache in Lambda execution context |
| RDS Multi-AZ | Route 53 CNAME flip on failover | Control plane | Delayed — DNS TTL | Reduce application retry interval; note: failover itself requires Route 53 |
| CloudFront distribution | Already-deployed, no runtime calls | Data plane | Yes | No change needed |
| Auto Scaling group | EC2 RunInstances for scale-out | Control plane | No — fix: pre-warm | Set minimum capacity to handle peak; pre-warm before business hours |

**The architectural change (one sentence per row):** For each "No — fix:" entry, write one sentence describing the exact IaC change or code change that removes the dependency.

---

## Pitfalls

**Pitfall 1: Thinking multi-AZ means multi-everything.**
Multi-AZ protects against a single AZ going dark. It does not protect against a regional control-plane failure, and it does not protect against us-east-1's global control planes degrading. These are orthogonal failure modes. After the October 2025 outage, the phrase "we are multi-AZ" was cold comfort to teams whose IAM credential refresh was failing.

*Fix:* Separate your resilience thinking into three layers: AZ loss (multi-AZ), regional loss (multi-region or static stability), and global control-plane impairment (static stability + cached credentials + pre-provisioned capacity).

**Pitfall 2: CloudTrail gaps because data events were never enabled.**
Management events capture all the create/delete/modify actions, but if someone exfiltrated data via `s3:GetObject` calls, you have no record unless data events were on. Many security incidents are only visible in data events.

*Fix:* Enable data events on S3 buckets that contain secrets, credentials, sensitive PII, or production data. Use advanced event selectors to filter out high-volume low-risk buckets (e.g., static asset CDN buckets) to control cost. At minimum, enable data events for `DeleteObject` on all production S3 buckets.

**Pitfall 3: CloudTrail trail in the same account as the workload.**
If an attacker gains account-level access, their first move is often to stop or delete the CloudTrail trail to erase their footsteps. If the trail delivers to a bucket in the same account, they can delete that too.

*Fix:* Deliver CloudTrail to an S3 bucket in a dedicated security/logging account with a bucket policy that denies `DeleteObject` and `PutBucketPolicy` to all principals except the security team. This is the AWS Organizations approach: a centralized logging account whose CloudTrail bucket cannot be touched by workload account credentials. Enable CloudTrail log file validation (SHA-256 digest files) so you can detect tampering even if delivery was partially interrupted.

**Pitfall 4: Querying CloudTrail by EventTime naively.**
CloudTrail's `eventTime` is when the event was recorded, not when the log file was delivered to S3. Log files can arrive 5–15 minutes after the event. If you are querying by a specific time window, add a buffer on both sides. Also, the Athena partition structure is `year/month/day` — if your event crosses a midnight boundary, you must query two day-partitions.

*Fix:* Always add at least 30 minutes of buffer to your time windows in forensic queries. Use `eventID` as the authoritative deduplication key, not `requestID` (multiple log files may contain the same event if it was delivered redundantly).

**Pitfall 5: Conflating the Personal Health Dashboard with ground truth.**
The Personal Health Dashboard shows you events that AWS's health management system has associated with your account's resources. It is good but not exhaustive — some broad regional events affecting your workload may not show up in your PHD immediately. And PHD events are often lagging behind actual impact.

*Fix:* Build your own canary: a synthetic transaction (a Lambda that calls your service endpoint every 60 seconds and records the latency and error rate in CloudWatch) is more reliable than waiting for PHD. PHD is a supplement, not a replacement for your own health monitoring.

**Pitfall 6: Treating the NAT Gateway as "just a network thing."**
Engineers who do not own the bill often accept NAT Gateways as a given. The hidden cost is not the hourly fee — it is the per-GB data processing charge, especially for traffic to S3 or DynamoDB that could have gone through free Gateway VPC Endpoints instead.

*Fix:* Any new VPC should have Gateway VPC Endpoints for S3 and DynamoDB created as part of the baseline IaC module. This is a five-line Terraform change with zero operational risk. There is essentially no reason not to do it.

**Pitfall 7: Assuming CloudTrail captures all activity.**
Services accessed directly via VPC endpoints (not going through the public AWS API) still generate CloudTrail events — but only if the event goes to the same CloudTrail pipeline. More critically, actions taken via the AWS Management Console generate the same CloudTrail events as API calls — but actions within some services (e.g., clicking "Connect" in the EC2 console to open an SSM session) generate events in Systems Manager Session Manager logs, not in CloudTrail. The console is not opaque, but the log location varies by service.

*Fix:* Know the full log surface for each service you care about: CloudTrail (API calls), VPC Flow Logs (network layer), ALB access logs (HTTP), CloudWatch Logs (application), Session Manager (interactive shell). A complete incident investigation reads all of them.

---

## Terms Used

- **Control plane**: The set of APIs and internal services responsible for creating, configuring, and managing AWS resources. Higher-level, lower-volume, more likely to be impaired during incidents.
- **Data plane**: The runtime machinery that processes your actual traffic — serving requests, routing packets, executing functions. Lower-level, higher-volume, designed for higher availability.
- **Static stability**: An architectural design property meaning that a system can continue operating in its current state without needing to make control-plane calls. Systems with static stability coast through control-plane impairments.
- **Blast radius**: The scope of services, accounts, or customers affected by a failure. us-east-1 has an unusually large blast radius because global AWS control planes are anchored there.
- **Management events**: CloudTrail events that record create/modify/delete API calls on AWS resources (e.g., `RunInstances`, `DeleteBucket`, `AssumeRole`). Enabled by default on all trails.
- **Data events**: CloudTrail events that record individual operations within a resource (e.g., `s3:GetObject`, `DynamoDB:PutItem`). Off by default; priced per event.
- **Advanced event selectors**: CloudTrail configuration that lets you include or exclude specific event fields (EventName, ResourceARN, userIdentity.arn) to filter what is captured, reducing noise and cost.
- **CloudTrail Insights**: An AWS feature that establishes baselines for API call rates and alerts on anomalous patterns, now covering both management and data events.
- **Post-Event Summary (PES)**: AWS's formal post-incident communication document, published on the AWS Health Dashboard for events with broad customer impact. Retained for at least five years.
- **Personal Health Dashboard (PHD)**: The account-specific view of AWS health events that affect your resources specifically, as opposed to the public health page which shows all services.
- **API-call lineage**: The causal chain of CloudTrail events connecting an original human identity through one or more `AssumeRole` calls to a final impactful action.
- **Gateway VPC Endpoint**: A free VPC endpoint type for S3 and DynamoDB that routes traffic entirely within the AWS network fabric, eliminating NAT processing charges and adding a layer of network isolation.
- **Interface VPC Endpoint**: A paid VPC endpoint type (PrivateLink) that creates a private network interface in your VPC for AWS services other than S3/DynamoDB.
- **CloudTrail log file validation**: A feature that generates SHA-256 digest files for each delivered log file, allowing you to detect post-delivery tampering.
- **Cross-AZ data transfer**: Traffic that moves between Availability Zones within a region, charged at approximately $0.01/GB per direction.
- **NAT Gateway data processing charge**: A per-GB fee charged by NAT Gateway for all traffic it processes, independent of the hourly availability charge.
- **DynamoDB race condition (Oct 2025)**: The root cause of the October 2025 us-east-1 outage — a DNS management race condition in DynamoDB's internal control plane that cascaded to 140+ dependent services.
- **EventBridge + CloudTrail**: The integration pattern for real-time alerting on CloudTrail events — EventBridge can match CloudTrail management events and trigger Lambda, SNS, or Step Functions without waiting for S3 delivery.
- **Partition projection (Athena)**: An Athena configuration that automatically infers partition layout from the S3 key structure, eliminating the need to run `MSCK REPAIR TABLE` and enabling queries across arbitrary date ranges efficiently.

---

## Going Deeper

**Canonical AWS sources:**
- [AWS Fault Isolation Boundaries whitepaper](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/static-stability.html) — the authoritative treatment of static stability, AZ isolation, and control/data plane separation from the team that built these patterns
- [Amazon Builders' Library: "Avoiding overload in distributed systems"](https://aws.amazon.com/builders-library/avoiding-overload-in-distributed-systems-by-putting-the-smaller-service-in-control/) — how AWS thinks about load shedding and control-plane protection internally
- [CloudTrail security best practices](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/best-practices-security.html) — the current AWS recommendations for trail configuration, log validation, and cross-account delivery
- [CloudTrail data events best practices](https://aws-samples.github.io/cloud-operations-best-practices/docs/guides/AWS%20CloudTrail/CloudTrail-DataEvents/) — practical guidance on advanced event selectors and cost management
- [Athena CloudTrail query examples](https://docs.aws.amazon.com/athena/latest/ug/query-examples-cloudtrail-logs.html) — the official query reference for CloudTrail forensics
- [Reducing Control Plane Dependencies in US-EAST-1 (AWS re:Post)](https://repost.aws/articles/ARe7BZRCUhRlap9b7yFSagLw/reducing-control-plane-dependencies-in-us-east-1-a-practical-guide-for-aws-customers) — practical post-October 2025 guidance from AWS on architectural changes

**Practice exercises:**
1. Enable a CloudTrail data events trail for one production S3 bucket for one week. Query Athena to identify the five IAM principals that made the most `GetObject` calls. Were any of them unexpected?
2. In a non-production account, deliberately delete a CloudTrail trail (then re-create it). Observe whether the deletion itself was recorded in the trail — and what that implies for attacker dwell time.
3. Draw the full control/data plane dependency graph for your production architecture. Circle every runtime call that touches a control plane. For each circled item, write the one-line change that makes it static.
4. Subscribe your team's ops channel to Personal Health Dashboard events via EventBridge → SNS. Time how long after a real AWS service event the PHD notification arrives versus your synthetic canary.
5. Run a cost anomaly analysis: in Cost Explorer, set Usage Type to `NatGateway-Bytes` and `DataTransfer-Regional-Bytes`. Add up the last month's total. If it exceeds $50, add Gateway VPC Endpoints for S3 and DynamoDB and measure the delta.

**The arc of the curriculum.** This lesson completes the ladder. Rung 1 taught you that everything in AWS is an API call — and this rung shows you that every API call is also a log entry that you can reconstruct, and that the API calls AWS makes internally on your behalf are the hidden variable in your resilience posture. The skill that separates a staff engineer from a competent builder is not knowing more services — it is knowing how the services fail, being able to prove from evidence what happened, and designing so that the next failure mode has a smaller blast radius than the last.

---

*References and further reading:*
- [Understanding the October 2025 AWS US-East-1 Outage (Medium — Piyush Raj)](https://medium.com/@therajpiyush/understanding-the-october-2025-aws-us-east-1-outage-a-deep-developer-level-postmortem-d13cbdac6cc8)
- [AWS Outage Root Cause Analysis — October 2025 (Medium — Leela Kumili)](https://medium.com/@leela.kumili/aws-outage-root-cause-analysis-bd88ffcab160)
- [When Multi-AZ Isn't Enough — Censinet](https://censinet.com/perspectives/aws-us-east-1-failure-resilience-lessons)
- [Static Stability Using Availability Zones — AWS Builders' Library PDF](https://d1.awsstatic.com/builderslibrary/pdfs/static-stability-using-availability-zones.pdf)
- [AWS Fault Isolation Boundaries — Global Services](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/global-services.html)
- [CloudTrail Insights for Data Events (AWS announcement, Nov 2025)](https://aws.amazon.com/about-aws/whats-new/2025/11/cloudtrail-insights-data-events-detect-anomalies-access/)
- [Gateway Endpoints — Amazon VPC documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [AWS NAT Gateway Pricing and Cost Reduction — CloudZero](https://www.cloudzero.com/blog/reduce-nat-gateway-costs/)
- [The Ultimate Guide to AWS Data Transfer Costs 2025](https://policyascode.dev/guides/aws-data-transfer-cost-guide/)
- [Athena CloudTrail log queries — AWS documentation](https://docs.aws.amazon.com/athena/latest/ug/query-examples-cloudtrail-logs.html)
