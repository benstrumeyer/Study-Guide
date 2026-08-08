# L02 — Reading the Cloud Bill — The Cost Taxonomy

> **The diagnostic skill**: a cloud bill is not a number — it is a structured decomposition of every resource you ran, and reading it correctly is what lets you trace a cost spike to its cause within minutes.

**Tier:** Beginner · **Lesson handle:** A bill audit — categorize every line item from your last month's bill into the four cost families and identify the top driver in each.

---

## Intuition

Your AWS bill goes up $4,200 in a month. You get the alert. You open Cost Explorer. What do you do?

If you do not have a mental model for how cloud bills are structured, you will scroll through hundreds of line items, feel overwhelmed, and eventually conclude that something increased but you are not sure what. This is the most common response to a cost spike, and it is the expensive one — because every day you spend confused is another day the cause is running.

With the right taxonomy, the process is a four-step filter:
1. Which service family increased? (Compute? Storage? Egress? Managed services?)
2. Which service within that family? (EC2? RDS? S3? Lambda?)
3. Which usage type within that service? (Instance hours? Data transfer? I/O requests?)
4. Which specific resource or usage pattern? (Which instance? Which bucket? Which function?)

In a well-tagged environment, you get from step 1 to step 4 in under five minutes. In a poorly-tagged environment, step 4 requires correlating cost timing with deployment timestamps — harder, but still doable.

The taxonomy is what makes step 1 possible. Without it, you have no filter.

---

## What's Actually Happening

### The four cost families

Cloud spend decomposes cleanly into four families. Learning to categorize a cost by family before digging into the service level is the first diagnostic step.

**1. Compute**

Compute cost is *time × size* for instance-based resources, and *invocations × duration × memory* for function-based resources.

- **EC2**: priced per instance-hour (or instance-second for smaller increments). A t3.medium in us-east-1 costs approximately $0.0416/hr on-demand — $30/month if run continuously. The price scales with instance size: an m5.2xlarge (4× larger) costs approximately $0.384/hr — $280/month.
- **ECS/EKS (on EC2)**: you pay for the underlying EC2 instances. The orchestration layer (ECS control plane) is free; the compute is EC2.
- **ECS Fargate**: priced per vCPU-second ($0.04048/vCPU-hr) and GB of memory-second ($0.004445/GB-hr). A task with 1 vCPU and 2 GB RAM running continuously costs about $30/month in vCPU + $6.50/month in memory = $36.50/month. More expensive per unit than EC2, but no instance management.
- **Lambda**: priced per invocation ($0.20/million) plus per GB-second of duration ($0.0000166667/GB-second). At 128 MB memory and 200ms average duration, 1 million invocations costs $0.20 + $0.42 = $0.62. Lambda is very cheap at low invocation rates and adds up quickly at high rates.
- **RDS**: priced per instance-hour (varies by engine and instance type), plus EBS storage, plus I/O requests (for io1/io2 volumes), plus backup storage (first 100% of database storage is free), plus data transfer.

**2. Storage**

Storage cost is *GB stored × time*, plus request/operation costs that are often overlooked.

- **S3**: $0.023/GB-month for Standard tier. The first 2,000 PUT requests and 20,000 GET requests each month are free; beyond that, $0.005/1,000 PUTs and $0.0004/1,000 GETs. S3 is cheap for storage but expensive if you are doing millions of small-object operations.
- **EBS**: $0.08/GB-month for gp2, $0.08/GB-month for gp3 base (with 3,000 IOPS and 125 MB/s throughput included). A 500 GB gp3 volume costs $40/month. EBS volumes continue charging when their attached instance is stopped; they only stop charging when deleted.
- **RDS storage**: $0.115/GB-month for gp2, $0.115/GB-month for gp3 base. A 100 GB RDS database costs $11.50/month in storage alone, before the instance hours.
- **DynamoDB**: on-demand mode charges $1.25 per million write request units and $0.25 per million read request units. Storage is $0.25/GB-month. DynamoDB can become expensive quickly at high write volumes.

**3. Data transfer (egress)**

Egress is *GB transferred out of the cloud × unit price*. It is asymmetric: ingress (data coming into the cloud) is free; egress (data leaving) is charged.

- **AWS egress to internet**: $0.09/GB for the first 10 TB/month in us-east-1. Falls to $0.085/GB for 10–150 TB, and $0.07/GB beyond 150 TB.
- **AWS cross-region transfer**: $0.02/GB for most region pairs. A 100 GB database replication from us-east-1 to eu-west-1 costs $2/day, $60/month.
- **AWS AZ-to-AZ transfer**: $0.01/GB each direction. Invisible until you have a multi-AZ service syncing large amounts of data.
- **CloudFront to internet**: $0.0085–$0.0120/GB (varies by edge location). CloudFront is significantly cheaper than direct S3/EC2 egress for cacheable content.

Egress is the cost category engineers most consistently underestimate. The reason: in development, you are not moving significant data volumes, so egress is never top of mind. At production scale, with real users pulling real payloads, egress can become the dominant cost line item.

**4. Managed services**

Managed services charge per API call, per message, per secret, per request, or per execution. The unit prices look tiny; the volume makes them significant.

- **SQS**: $0.40/million API calls after the first million/month (free tier). Every send, receive, and delete is a separate API call. A queue that processes 1 million messages/day with 3 API calls per message (send, receive, delete) generates 90 million API calls/month = $35.60/month.
- **Secrets Manager**: $0.40/secret/month + $0.05/10,000 API calls. If your application calls `GetSecretValue` on every Lambda invocation (a common mistake), and you have 5 million Lambda invocations/month, that is 500,000 additional API calls = $2.50 extra per secret per month. Multiply by 20 secrets = $50/month from this pattern alone.
- **CloudWatch Logs**: $0.50/GB ingested + $0.03/GB stored/month. An application that logs verbosely at high traffic can generate significant CloudWatch cost. One common surprise: structured JSON logs that include full request/response bodies at debug level, left on in production.
- **API Gateway**: $3.50/million API calls for REST APIs. At 100 million requests/month, that is $350/month in API Gateway alone, before compute.
- **Cognito**: $0.0055 per monthly active user beyond the free tier of 50,000. At 1 million MAUs, $5,225/month. Cognito pricing surprises fast-growing consumer apps.

### Reading Cost Explorer effectively

AWS Cost Explorer is the primary tool for decomposing a bill. Key operations:

**Group by service first.** The default view shows total spend. Switch "Group by" to "Service" to see which service drove the change. This is step 1 of the diagnostic filter.

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-07-01,End=2026-08-01 \
  --granularity DAILY \
  --metrics "UnblendedCost" \
  --group-by Type=DIMENSION,Key=SERVICE
```
This is the exact call behind "group by service, daily granularity" — the response is a list of daily `Groups`, each keyed by service name (e.g. `AmazonDynamoDB`) with an `UnblendedCost.Amount` for that day.

**Compare against a prior period.** Set the date range to the current month and the prior month side by side. Services with significant MoM growth are candidates for investigation.

**Drill into a service.** Click on a service to filter the view. Then switch "Group by" to "Usage type" to see which dimension within that service is growing. For EC2, usage types include `BoxUsage` (instance hours), `DataTransfer-Out-Bytes`, `EBS:VolumeUsage`. This is step 3 of the filter.

**Use tags to get to step 4.** If resources are tagged by environment, team, or feature, switch "Group by" to the relevant tag to see which specific workload is responsible. Without tags, you are stuck at the usage-type level and must cross-reference with deployment timestamps.

**Filter to daily granularity.** Monthly views average out spikes. Switching to daily granularity lets you pinpoint exactly which day a cost change appeared — which correlates with deployment events, traffic spikes, or configuration changes.

### The spike diagnosis protocol

When a cost alert fires:

1. Open Cost Explorer, group by service, daily granularity, compare to prior month.
2. Find the service with the sharpest inflection. Note the date it started.
3. Drill into that service, group by usage type. Find the usage type that inflected.
4. If tags are available: filter by tag to identify the workload. If not: correlate the inflection date with deployment events and configuration changes.
5. Hypothesize the cause. Does a deployment on that date explain the usage type that spiked? Could a traffic event explain the egress increase? Could a configuration change explain the storage growth?
6. Validate the hypothesis by checking application metrics (request rate, error rate, data volume) for the same period.
7. Fix the cause, not the symptom. If the cause is a missing lifecycle policy on an S3 bucket, add the policy. If the cause is a Lambda that logs too verbosely, reduce the log level. If the cause is a traffic spike you did not expect, model the cost at the new traffic level and decide whether it is acceptable.

```mermaid
flowchart TD
    A["Cost alert fires"] --> B["Cost Explorer: group by service,<br/>daily granularity, vs. prior month"]
    B --> C["Find service with sharpest inflection"]
    C --> D["Drill in: group by usage type"]
    D --> E{"Tags available?"}
    E -->|Yes| F["Filter by tag to find the workload"]
    E -->|No| G["Correlate inflection date with<br/>deploy/config logs"]
    F --> H["Hypothesize the cause"]
    G --> H
    H --> I["Validate against app metrics"]
    I --> J["Fix the cause, not the symptom"]
```
*The spike diagnosis protocol as a decision path — tag coverage determines whether step 4 is a filter or a manual correlation.*

---

## The Workflow (copy this)

Monthly cost review — 30 minutes, scheduled:

1. Open Cost Explorer. Set view: monthly, group by service, current month vs. prior month.
2. Identify any service with >15% MoM increase. List them.
3. For each flagged service: drill to daily view. Find the inflection date.
4. For each inflection date: correlate with deployment log or incident log.
5. For each cost change without a clear explanation: open a investigation ticket.
6. Update the cost ownership document with current actuals.
7. Verify budget alert thresholds are still appropriate given current run rate.

This is the minimum viable cost review. It takes 30 minutes if you have never done it and 10 minutes once the habit is established.

---

## Produce the Artifact

The handle for this lesson is a **bill audit**. Pull your last month's bill (or a billing export if you have one) and produce this document:

```markdown
## Bill Audit — [Month, Year]

**Total spend:** $[amount]

### Breakdown by family
| Family | Amount | % of total |
|--------|--------|------------|
| Compute | $[amount] | [%] |
| Storage | $[amount] | [%] |
| Data transfer / egress | $[amount] | [%] |
| Managed services | $[amount] | [%] |
| Other | $[amount] | [%] |

### Top 5 line items
| Service | Usage type | Amount | Notes |
|---------|-----------|--------|-------|
| [name] | [usage type] | $[amount] | [what this is] |

### Surprises
- [Line items that were larger than expected, and why]

### Missing context
- [Line items I cannot explain without more investigation]

### Tag coverage
- [% of spend that is tagged at team/feature level]
- [Top untagged services]
```

---

## Pitfalls

**Pitfall 1: Reading the bill at service level only**

The tell: you know your top five AWS services by spend but cannot tell which usage type within each service is dominant. When a service's cost increases, you do not know where to look inside it.

Fix: practice drilling to usage type for every service in your top five. Understand what each usage type represents. Make this part of your monthly review.

---

**Pitfall 2: Ignoring data transfer until it hurts**

The tell: egress is either absent from or negligible in your mental model of your cost structure. You discover it is significant only when it becomes your top line item.

Fix: calculate your theoretical egress cost before you need to. Take your average API response size, multiply by your request rate, multiply by $0.09/GB. Run this calculation quarterly.

---

**Pitfall 3: No tag coverage means no allocation**

The tell: every resource is tagged with "Environment: prod" and nothing else. When you need to know how much a specific feature costs, you cannot answer the question.

Fix: tag at three levels minimum: environment, team, and feature (or service). Enforce tagging in your IaC — make it a required variable in Terraform modules. Untagged resources should trigger a compliance alert.

---

**Pitfall 4: Looking only at absolute spend, not growth rate**

The tell: you check that monthly spend is below budget but do not look at which services are growing fastest. A service at 3% of your bill that doubled month-over-month is a signal; a service at 40% of your bill that is flat is not.

Fix: make MoM growth rate a primary lens in your cost review, not just absolute spend.

---

## Terms Used

- **Cost Explorer**: AWS's built-in tool for visualizing and analyzing cloud spend by service, usage type, region, account, and tag.
- **Usage type**: The specific dimension of a service's cost — e.g., `BoxUsage:t3.medium` (EC2 instance hours), `DataTransfer-Out-Bytes` (egress), `EBS:VolumeUsage.gp3` (EBS storage).
- **Egress**: Data transferred out of a cloud region to the internet or to another region. Charged per GB, typically at $0.09/GB for the first 10 TB/month on AWS.
- **Tag coverage**: The percentage of cloud spend that has tags applied with sufficient fidelity to attribute to an owner (team, feature, environment).
- **Cost family**: A high-level category of cloud spend: compute, storage, data transfer, or managed services.
- **Budget alert**: A notification triggered when spend exceeds a configured threshold. The minimum viable cost observability tool.

---

## Going Deeper

**Tools:** AWS Cost Explorer is the primary tool. For multi-account or multi-cloud environments, consider Datadog Cloud Cost Management, CloudHealth, or Apptio Cloudability.

**Practice:** Set up a weekly Cost Explorer view as a bookmark. Each Monday, spend five minutes checking whether any service grew more than 10% over the prior week.

**Bridge to L03 — Cost Drivers:**

You can now read the bill and locate a cost spike to a specific service and usage type. The next lesson goes one level deeper: what causes each usage type to grow? Understanding cost drivers is what lets you predict costs before they arrive and design systems that scale cost-efficiently.
