# L08 — Architectural Cost Tradeoffs — Serverless vs Always-On

> **Architecture is the biggest cost lever**: the choice between serverless and always-on, event-driven and synchronous, managed and self-hosted shapes your cost structure more than any operational optimization you will ever run.

**Tier:** Advanced · **Lesson handle:** A cost model comparing the serverless and always-on options for one workload, with the crossover point identified.

---

## Intuition

Two engineers build the same panel research API. Both handle survey submissions, panelist eligibility checks, and researcher dashboards. The only difference is architecture.

Engineer A goes serverless: API Gateway + Lambda + DynamoDB. Zero infrastructure to manage. Scales to zero during off-hours (the platform is used mainly during business hours in the US). Costs $340/month at current traffic (2 million requests/month).

Engineer B goes always-on: ALB + ECS Fargate + Aurora PostgreSQL. More familiar technology. Minimum 2 tasks running 24/7 for availability. Costs $520/month at the same traffic.

At 2 million requests/month, serverless is $180/month cheaper.

At 20 million requests/month, the math flips: Lambda + DynamoDB + API Gateway at this volume costs $3,100/month. ALB + ECS (autoscaled to 8 tasks at peak, 2 at baseline) + Aurora costs $1,400/month.

The serverless architecture starts cheaper and becomes more expensive as request volume grows. The always-on architecture has a higher fixed cost floor and a lower per-request marginal cost. The crossover point determines which architecture is right for a given product stage.

Neither is wrong. Both serve the requirement. The skill is knowing which one you are in, and making the choice with the math in front of you.

---

## What's Actually Happening

### The fundamental cost structure difference

**Always-on (instance-based) architecture:**
- **Fixed cost floor**: you pay for the minimum instance count 24/7, regardless of whether requests are being processed
- **Low marginal cost**: each additional request costs close to nothing once the instance is provisioned. The compute is already paid for
- **Linear scaling cost**: adding a new instance for capacity adds a fixed incremental cost
- **Cost profile**: high at low traffic (you are paying for idle capacity), efficient at high sustained traffic

**Serverless architecture:**
- **Zero idle cost (in theory)**: no requests = no charges for compute (you still pay for storage, any always-on components)
- **High marginal cost**: every request has an explicit per-invocation + per-duration cost
- **Sub-linear scaling cost**: invocation pricing has modest volume discounts, and Lambda automatically handles concurrency
- **Cost profile**: efficient at low traffic or highly variable traffic, expensive at sustained high volume

The crossover point — where the two cost profiles intersect — is determined by your request volume and the specific services chosen. For most API workloads, the crossover is somewhere between 5 and 50 million requests/month, depending on average request duration and complexity.

### Modeling the comparison

**Always-on (ALB + ECS Fargate + Aurora):**

```
ALB: $0.008/LCU-hr + $0.0008/request (at 2M requests/mo = $16/mo in processing)
     + $16/mo hourly charge = ~$32/month

ECS Fargate (2 tasks, 1 vCPU, 2 GB RAM, 24/7):
  = 2 × ($0.04048/vCPU-hr + $0.004445/GB-hr × 2 GB) × 730 hrs
  = 2 × ($0.04048 + $0.00889) × 730
  = 2 × $0.04937 × 730
  = $72.12/month baseline
  (autoscales to 8 tasks at peak; average ~3 tasks = $108/month)

Aurora PostgreSQL Serverless v2 (0.5 ACU minimum):
  = 0.5 ACU × $0.12/ACU-hr × 730 = $43.80/month minimum
  + storage: 50 GB × $0.10/GB-month = $5/month
  ≈ $50/month

Total always-on: $32 + $108 + $50 = $190/month at 2M requests
```

**Serverless (API Gateway + Lambda + DynamoDB):**

```
API Gateway REST: $3.50/million requests
  = 2M × $3.50/million = $7/month

Lambda (200ms avg, 256 MB memory, 2M invocations):
  invocations: 2M × $0.20/million = $0.40
  duration: 2M × 0.2s × 0.256 GB × $0.0000166667/GB-s
           = 2M × 0.0512 GB-s × $0.0000166667
           = $1.71
  Total Lambda: $2.11/month

DynamoDB on-demand:
  reads: 2M × 2 RRUs × $0.25/million = $1.00
  writes: 2M × 1 WRU × $1.25/million = $2.50
  storage: 20 GB × $0.25/GB-month = $5.00
  Total DynamoDB: $8.50/month

Total serverless: $7 + $2.11 + $8.50 = $17.61/month at 2M requests
```

At 2M requests: serverless ($17.61) is dramatically cheaper than always-on ($190).

At 50M requests/month:
- Serverless: $175 (API GW) + $52.75 (Lambda) + $145 (DynamoDB) = $372.75/month
- Always-on (scaled to ~6 tasks average): $32 + $324 + $50 = $406/month

The crossover happens around 40–50M requests/month for this example. Below 40M: serverless wins. Above 50M: always-on wins. At the specific crossover point, consider the operational simplicity advantage of always-on (familiar debugging, no cold starts, SQL) against the cost neutrality.

### Cold starts: the hidden cost of serverless

Lambda cold starts — the latency added when a new container is initialized — are not a direct cost line item, but they drive architectural decisions that have cost implications.

A team that wants to eliminate cold starts might:
- Provision concurrency: $0.0000646/concurrency-hour + $0.0000097/GB-second. For 10 provisioned concurrencies at 512 MB: $0.0000646 × 10 × 730 hrs = $4.72/month in provisioned concurrency, plus duration charges for keep-warm invocations.
- Use Snapstart (Java only): eliminates most cold start overhead without per-hour charges
- Move to always-on containers: eliminates cold starts entirely, at the cost of idle compute

Provisioned concurrency for a heavily-called Lambda can cost $50–$200/month — comparable to the instance cost of an equivalent always-on service. If you are paying for provisioned concurrency, the serverless cost advantage has substantially narrowed.

### Event-driven vs. synchronous patterns

Beyond serverless vs. always-on, the synchronous vs. async choice has a major cost impact:

**Synchronous (REST API, gRPC):**
- Every request consumes a thread/goroutine/Lambda for its full duration
- Long-running operations (waiting for database, calling external APIs) hold compute the entire time
- At high concurrency, even idle-waiting compute is being charged

**Asynchronous (SQS queue + Lambda consumer):**
- Lambda is invoked only when a message arrives; zero cost when the queue is empty
- Long-running processing does not tie up synchronous API capacity
- Can batch SQS messages: one Lambda invocation per batch of 10 messages, reducing invocation count 10×

```python
def handler(event, context):
    # event["Records"] holds up to 10 SQS messages in a single invocation
    for record in event["Records"]:
        body = json.loads(record["body"])
        process_response(body["studyId"], body["panelistId"])
    # one invocation charge covers all 10 messages instead of 10 separate ones
```
- Naturally decouples spikes: messages queue up during traffic bursts; processing rate is controlled by Lambda concurrency

For high-volume, variable-load workloads like survey response processing or panelist profile updates, an async queue-based pattern can reduce Lambda invocation costs significantly through batching, while also smoothing cost over time rather than spiking with traffic.

### Multi-tenancy and per-customer cost isolation

At a panel company, multiple research clients share the same infrastructure. Cost isolation by tenant (client) is important for unit economics and for understanding which clients are profitable at their current pricing tier.

**Account-level isolation**: a separate AWS account per client. Complete cost isolation, but high operational overhead. Appropriate only for very large clients with regulatory requirements.

**Tag-based isolation**: a `Client` or `Tenant` tag on every resource. Enables per-client cost reporting but requires very high tag coverage and accurate attribution for shared resources.

**Application-level metering**: the application tracks resources consumed per tenant (requests processed, storage used, compute-seconds spent) and maps that to cloud cost. More accurate than tag-based attribution for shared infrastructure, but requires building the metering layer.

---

## The Workflow (copy this)

Architectural cost comparison:

1. **Define the workload**: request volume (requests/month), average request duration, data access patterns, traffic variability (flat vs. spiky).
2. **Model Option A (serverless)**: API Gateway + Lambda + DynamoDB (or equivalent). Calculate total monthly cost.
3. **Model Option B (always-on)**: ALB + ECS/EC2 + RDS (or equivalent). Calculate total monthly cost including minimum capacity.
4. **Find the crossover point**: at what request volume do the costs equalize? Is your current and projected volume below or above it?
5. **Model the 10× scenario**: where are you in 2 years at 10× traffic? Does the crossover happen before then?
6. **Add qualitative factors**: cold start latency impact, operational complexity, debugging experience, migration cost.
7. **Write the comparison into the design doc**: make the cost dimension of the architectural decision visible and debatable.

---

## Produce the Artifact

```markdown
## Architectural Cost Comparison — [Workload Name]

**Workload:** [description]
**Current volume:** [requests/month, data volume]

### Option A: Serverless
| Component | Service | Monthly cost |
|-----------|---------|-------------|
| API layer | API Gateway | $[amount] |
| Compute | Lambda | $[amount] |
| Database | DynamoDB | $[amount] |
| **Total** | | **$[sum]** |

### Option B: Always-on
| Component | Service | Monthly cost |
|-----------|---------|-------------|
| Load balancer | ALB | $[amount] |
| Compute | ECS Fargate | $[amount] |
| Database | Aurora PostgreSQL | $[amount] |
| **Total** | | **$[sum]** |

### Crossover analysis
| Volume | Serverless cost | Always-on cost | Winner |
|--------|----------------|----------------|--------|
| Current ([N]/mo) | $[amount] | $[amount] | [A/B] |
| 5× ([5N]/mo) | $[amount] | $[amount] | [A/B] |
| 10× ([10N]/mo) | $[amount] | $[amount] | [A/B] |

**Crossover point:** ~[N] requests/month
**Current position:** [below / above / approaching] crossover
**Architecture choice:** [Option A/B] because [reason]
**Revisit when:** [volume threshold or date]
```

---

## Pitfalls

**Pitfall 1: Assuming serverless is always cheaper**

Serverless is cheaper at low to moderate volume. At sustained high volume, always-on compute is cheaper per request. Know your crossover point before committing to either architecture.

**Pitfall 2: Not modeling provisioned concurrency**

If you need sub-100ms cold start times on a critical Lambda, you may need provisioned concurrency — which adds significant fixed cost. Model the full Lambda cost including provisioned concurrency, not just on-demand invocations.

**Pitfall 3: Underestimating the DynamoDB vs. RDS tradeoff**

DynamoDB on-demand pricing is convenient but can be significantly more expensive than provisioned capacity at sustained high write throughput. At 1 million writes/day, DynamoDB on-demand costs $37.50/month. DynamoDB provisioned at 15 WCU costs $7/month. The on-demand-to-provisioned switch is the biggest DynamoDB cost optimization, and it requires understanding your steady-state write throughput.

**Pitfall 4: Forgetting egress on high-volume always-on APIs**

An always-on API at 50M requests/month with 50 KB average response size generates 2.5 TB/month in egress = $225/month. Add this to the always-on cost model.

---

## Terms Used

- **Always-on**: An architecture where compute resources run continuously, regardless of request volume. EC2 instances, ECS tasks, and RDS instances are always-on.
- **Serverless**: An architecture where compute resources are provisioned per-invocation and scale to zero when idle. Lambda, Cloud Run, and DynamoDB on-demand are serverless.
- **Crossover point**: The request volume at which the total cost of two architectural options is equal. Below this volume, one option is cheaper; above it, the other is.
- **Cold start**: The initialization latency added to a Lambda invocation when a new container must be started. Ranges from tens of milliseconds (Node.js, Python) to seconds (Java without Snapstart).
- **Provisioned concurrency**: A Lambda configuration that pre-initializes containers to eliminate cold start latency, at a per-hour cost per concurrency unit.
- **Event-driven architecture**: A pattern where components communicate via events (messages, streams) rather than synchronous API calls. Naturally suits async processing patterns that reduce compute cost through batching.
- **DynamoDB on-demand**: A DynamoDB capacity mode that charges per read/write request unit. Convenient but expensive at sustained high throughput compared to provisioned capacity.
- **Aurora Serverless v2**: AWS's managed PostgreSQL/MySQL option that scales capacity in fine-grained ACU increments, with a minimum ACU floor that runs continuously.

---

## Going Deeper

**Practice:** Take a feature your team is currently designing. Build the cost model for both a serverless and an always-on implementation. Find the crossover. Discuss the architectural choice with the cost model visible.

**Bridge to L09 — Unit Economics:**

You can now model architectural cost tradeoffs. The next lesson ties cost to the business: unit economics — cost per study completed, cost per active panelist, cost per request processed. Unit economics is what makes cloud cost legible to the business and what lets you answer "are we profitable at this pricing tier?" at a per-customer level.
