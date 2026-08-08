# L03 — Cost Drivers — Compute, Storage, Egress, Managed Services

> **The causal model**: knowing which system variable moves each cost line item is what lets you predict costs before they arrive and design architectures that scale efficiently.

**Tier:** Novice · **Lesson handle:** For one service on your bill, trace the full cost driver chain — from user action to AWS line item.

---

## Intuition

A panel platform ships a new feature: real-time study dashboards that push live completion counts to researchers as panelists respond. The feature launches and the team is proud. Two weeks later, the AWS bill has grown by $8,000/month.

Where did it go?

The developers did not think carefully about the cost drivers. The dashboard uses WebSocket connections. Each active researcher keeps a connection open. The connection requires a load balancer, which charges per connection-hour. The connection pushes updates via Lambda functions triggered by DynamoDB Streams. Each panelist response triggers a stream event, which triggers a Lambda invocation, which sends a WebSocket message. At 50,000 panelist responses per day, that is 50,000 Lambda invocations and 50,000 API Gateway WebSocket message charges. Each Lambda invocation also calls DynamoDB to read the current count. That is 50,000 additional DynamoDB read request units. Each WebSocket message transmitted through API Gateway has a $0.000006 data transfer charge. Multiply across all the API calls, connection-hours, Lambda invocations, and DynamoDB reads, and the cost adds up fast.

None of these unit prices is large. The cost driver is the *product* of unit prices and volumes. Understanding cost drivers means knowing what volumes flow through each component before you build it.

---

## What's Actually Happening

### Compute cost drivers

For instance-based compute (EC2, ECS on EC2, RDS), the cost driver is simple:

```
cost = (number of instances) × (instance type hourly price) × (hours running)
```

The three levers: reduce instance count, reduce instance size, or reduce hours running. Autoscaling addresses the third: instances run for fewer hours when traffic is low.

For function-based compute (Lambda, Cloud Run), the cost driver is:

```
cost = (invocations × $0.20/million) + (invocations × duration_seconds × memory_GB × $0.0000166667)
```

At typical web API workloads (200ms, 256 MB), Lambda costs approximately $0.84 per million invocations. At high invocation rates, this adds up faster than most engineers expect — 10 million invocations/month = $8.40 in Lambda execution costs, plus the downstream costs of what each invocation does.

The trap with Lambda is that the per-invocation cost looks cheap but Lambda functions have downstream cost multipliers: each invocation often calls DynamoDB, reads from Secrets Manager, pushes to SQS, or logs to CloudWatch. The Lambda execution cost is frequently a minority of the total cost chain.

### Storage cost drivers

Storage cost has two components engineers consistently conflate:

**1. GB-months stored.** The amount of data you have stored, multiplied by how long you store it. The driver is data accumulation rate: how many bytes are written per day, and when are they deleted? A pipeline that writes 10 GB/day and never deletes anything accumulates 300 GB/month = $6.90/month in S3 Standard. After a year, it is 3.6 TB = $82.80/month. After five years, 18 TB = $414/month — from a modest pipeline that was never cleaned up.

The fix is lifecycle policies: rules that automatically transition data to cheaper tiers (Infrequent Access, Glacier) or delete it after a defined period. Setting up lifecycle policies is a one-time five-minute task that prevents years of accumulation.

**2. Request/operation costs.** The number of API calls against stored data. S3 charges $0.005 per 1,000 PUT/COPY/POST/LIST requests and $0.0004 per 1,000 GET/SELECT requests. These are cheap per-request but matter when you have millions of small objects and high request rates. A service that does 100 million S3 GET requests per month pays $40/month in request fees, before any data transfer.

DynamoDB is the most operationally complex storage cost driver. On-demand capacity charges per read/write request unit: $0.25 per million read request units and $1.25 per million write request units. A write-heavy workload at 1 million writes/day incurs 30 million write request units/month = $37.50/month in DynamoDB alone. Provisioned capacity with auto-scaling is almost always cheaper for steady, predictable throughput.

### Egress cost drivers

Egress is the most frequently underestimated cost category. The driver formula:

```
egress cost = (requests/month) × (bytes per response) × ($0.09/GB)
```

Examples for a panel research platform:

- **Survey response endpoint**: 1 million responses/month, 5 KB average payload = 5 GB/month = $0.45/month. Negligible.
- **Dashboard API**: 10 million requests/month, 100 KB average payload = 1 TB/month = $90/month. Significant.
- **Full profile export**: 500 exports/month, 10 MB average = 5 GB/month = $0.45/month. Negligible.
- **Video/media assets**: 100,000 downloads/month, 50 MB average = 5 TB/month = $450/month. Dominant.

The pattern: egress matters most for large-payload responses at high volume, or for media/binary assets. JSON APIs at modest request volumes are usually fine. The optimization — CDN, compression, response minimization — pays off most for the high-volume, large-payload paths.

AZ-to-AZ egress is the hidden egress cost. Every byte that crosses an Availability Zone boundary costs $0.01/GB in each direction. For a multi-AZ Kafka cluster, Redis replica, or RDS read replica, the replication traffic is continuously paying this toll. A Kafka cluster replicating 100 GB/day across AZs generates $6/day in AZ transfer fees = $180/month.

### Managed service cost drivers

Managed services have the most varied cost drivers. The pattern to internalize: every interaction with a managed service is an API call, and API calls are charged at per-call rates that look negligible until they multiply by system volume.

**The Secrets Manager anti-pattern**: An application that calls `GetSecretValue` on each Lambda cold start without caching the result. At 100 Lambda functions, each invoked 10,000 times/day, each doing one Secrets Manager call per invocation: 100 × 10,000 × 30 = 30 million API calls/month. At $0.05 per 10,000 calls: $150/month. The fix: cache secrets in memory and refresh on a schedule, not on every invocation.

**The SQS visibility timeout churn**: An SQS consumer that fails to process a message will receive it again after the visibility timeout expires. If the failure rate is high and the retry delay is short, the same message can be received and re-attempted hundreds of times before reaching the dead-letter queue — each attempt generating an API call. A poorly written consumer processing 1 million messages/day with a 50% failure rate on a 30-second visibility timeout can generate 10× the expected SQS API call volume.

**The CloudWatch Logs verbosity trap**: A Lambda function running at 10 million invocations/month that logs 2 KB of JSON per invocation generates 20 GB of CloudWatch Logs ingestion/month = $10/month in ingestion fees, plus $0.60/month in storage. That is $10.60/month for logging. Multiply by 20 Lambda functions at similar volumes and you have $212/month in logging costs. The fix: structured logging with level control, and using a log sampling strategy for high-volume functions.

### The cost driver chain

The key insight: most cloud cost does not have a single driver. It has a chain:

```
User action → Application behavior → Service calls → AWS resources → Cost
```

For a survey submission:
```
Panelist submits response
  → POST /api/responses (API Gateway: 1 API call)
  → Lambda handler invoked (Lambda: 1 invocation, 200ms, 256 MB)
  → Write to DynamoDB (DynamoDB: 1 write request unit)
  → DynamoDB Stream event (DynamoDB: included)
  → Stream triggers 3 downstream Lambdas (Lambda: 3 invocations)
    → Notification Lambda calls SES (SES: 1 email API call)
    → Analytics Lambda writes to S3 (S3: 1 PUT request, 2 KB stored)
    → Update Lambda updates Redis (ElastiCache: 1 SET command)
  → API Gateway returns 201 (egress: ~200 bytes)
```

```mermaid
sequenceDiagram
    participant Panelist
    participant APIGW as API Gateway
    participant Handler as Lambda Handler
    participant DDB as DynamoDB
    participant Notify as Notification Lambda
    participant Analytics as Analytics Lambda
    participant Update as Update Lambda

    Panelist->>APIGW: POST /api/responses
    APIGW->>Handler: invoke, 200ms, 256 MB
    Handler->>DDB: write response, 1 WRU
    DDB-->>Handler: stream event emitted
    Handler->>Notify: trigger, send confirmation email
    Handler->>Analytics: trigger, write 2 KB to S3
    Handler->>Update: trigger, update Redis count
    Handler-->>APIGW: 201 Created
    APIGW-->>Panelist: 201 Created, ~200 bytes
```
*One survey response fans out into three billed downstream invocations before the request even returns.*

Each of the three downstream Lambdas is invoked with a stream record shaped like this:

```json
{
  "Records": [
    {
      "eventName": "INSERT",
      "eventSource": "aws:dynamodb",
      "dynamodb": {
        "Keys": { "responseId": { "S": "resp_8f2a1c" } },
        "NewImage": {
          "responseId": { "S": "resp_8f2a1c" },
          "studyId": { "S": "study_4471" },
          "panelistId": { "S": "pnl_90231" },
          "submittedAt": { "N": "1754582400" }
        },
        "SequenceNumber": "8901234567890123456789"
      }
    }
  ]
}
```

Total cost per survey response: $0.0000058 in Lambda + $0.00000125 in DynamoDB + $0.0000001 in S3 + $0.00000035 in API Gateway + API call costs for SES, Redis. At 1 million survey responses/month, these add up to roughly $6–12/month depending on the exact volumes. That is fine at this scale. At 100 million responses/month — which is not unusual for a large panel — the same chain costs $600–1,200/month.

Modeling the driver chain for your core user actions, before you build them, is what cost-aware engineering looks like in practice.

---

## The Workflow (copy this)

Cost driver analysis for a new feature or system component:

1. **Identify the user actions or system events** that trigger cost. What are the entry points?
2. **Trace the chain**: for each entry point, list every AWS service interaction in sequence.
3. **Write the cost formula for each interaction**: unit volume × unit price.
4. **Estimate volumes**: use current traffic data or product projections. Include a 10× scenario.
5. **Sum the chain**: what is the cost per user action? Per day? Per month?
6. **Identify the dominant driver**: which step in the chain contributes the most cost?
7. **Ask**: is the dominant driver avoidable? Could caching, batching, compression, or CDN reduce it?

---

## Produce the Artifact

Pick one core user action in your system (a survey submission, a panel member registration, a dashboard load). Produce:

```markdown
## Cost Driver Chain — [Action Name]

**User action:** [description]

**Chain:**
| Step | Service | Unit | Volume/action | Unit price | Cost/action |
|------|---------|------|---------------|------------|-------------|
| 1 | [service] | [unit] | [N] | $[price] | $[N × price] |
| ... | | | | | |

**Total cost per action:** $[sum]

**At current volume ([N]/month):** $[monthly cost]
**At 10× volume ([10N]/month):** $[10× monthly cost]

**Dominant driver:** [step and why]

**Optimization opportunities:** [any steps that could be reduced/eliminated]
```

---

## Pitfalls

**Pitfall 1: Modeling only the happy path**

The tell: your cost model assumes every request succeeds, every message is processed once, and no retries or error paths exist. The actual cost is 2–3× higher because of retries, DLQ traffic, and error logging.

Fix: include an error rate assumption. If your p99 error rate is 1%, model 1.01× the volume through every step. If messages can be retried, model the average number of receive attempts, not just successful processes.

---

**Pitfall 2: Ignoring the downstream chain**

The tell: you model the Lambda cost but not the DynamoDB, SES, and CloudWatch Logs costs that the Lambda triggers. The Lambda itself is cheap; the downstream is not.

Fix: trace the full chain, not just the entry point. Ask "what does this function call?" for every function in your chain.

---

**Pitfall 3: Missing AZ transfer costs**

The tell: your cost model accounts for internet egress but not AZ-to-AZ transfer. You have a multi-AZ Redis cluster or Kafka cluster that is replicating GBs per day across AZs.

Fix: identify every service in your architecture that replicates across AZs. Estimate daily replication volume. Multiply by $0.02/GB (both directions). This is often $50–$500/month that the cost model misses.

---

**Pitfall 4: Assuming managed service pricing is flat per call**

The tell: you calculate Secrets Manager cost assuming a flat $0.05/10,000 calls rate but miss the per-secret monthly charge. Or you calculate SQS cost per message but miss that receive, delete, and send are all separate API calls.

Fix: read the pricing page for each managed service you use, not just the headline number. Managed service pricing has multiple dimensions, and the one that bites you is usually the one not in the headline.

---

## Terms Used

- **Cost driver**: A system variable whose change causes cost to change — request volume, data volume, instance hours, number of API calls.
- **Cost driver chain**: The sequence of AWS service interactions triggered by a single user action or system event, each contributing to the total cost.
- **Request unit (DynamoDB)**: The unit of DynamoDB capacity. One read request unit handles one strongly consistent read of up to 4 KB; one write request unit handles one write of up to 1 KB.
- **AZ-to-AZ transfer**: Data transferred between Availability Zones within the same AWS region, charged at $0.01/GB each direction.
- **Visibility timeout (SQS)**: The period during which a received SQS message is not visible to other consumers. If the consumer does not delete the message before the timeout expires, the message becomes visible again and can be received by another consumer — generating additional API calls.
- **Lifecycle policy**: An S3 rule that automatically transitions objects between storage classes or deletes them after a defined age.

---

## Going Deeper

**Tools:** The AWS Pricing Calculator (calculator.aws) lets you build cost estimates component by component. Use it for any non-trivial architecture decision.

**Practice:** Run the cost driver chain analysis on three user actions in your system. Compare the chain for the cheapest and most expensive actions per request. Ask what architectural pattern makes the expensive one so costly.

**Bridge to L04 — Estimating & Modeling Cost Before You Build:**

You now understand the cost drivers for each category. The next lesson turns this into a pre-build skill: writing cost models before you architect, so that cost consequences are visible at design time rather than at billing time.
