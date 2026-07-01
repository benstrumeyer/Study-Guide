# L04 — Estimating & Modeling Cost Before You Build

> **The most cost-effective moment**: a ten-minute cost model written during design prevents months of expensive surprises — the time to think about cost is before the first line of code.

**Tier:** Novice · **Lesson handle:** A pre-build cost model for an upcoming feature, compared against actuals two weeks after launch.

---

## Intuition

A founding engineer at a panel research company is designing a new system: a real-time eligibility screening API that checks whether a panelist qualifies for a study based on 50 demographic attributes. The API will be called once per study invitation, and the platform sends 5 million invitations per month.

She has two options:
1. A Lambda function that queries a DynamoDB table for each panelist's attributes and runs the screening logic in-memory.
2. A Lambda function that queries a Postgres RDS instance via an Aurora Serverless v2 cluster.

Without a cost model, the choice is made on familiarity and latency. With a cost model, the choice includes a $12,000/year cost difference.

Option 1 (DynamoDB): 5 million reads/month × ~3 read request units/read (panelist record spans multiple items) = 15 million RRUs × $0.25/million = $3.75/month in DynamoDB reads. Lambda: 5 million invocations × 200ms × 512 MB memory = $4.17/month. Total: ~$8/month.

Option 2 (Aurora Serverless v2): minimum 0.5 ACUs always running = ~$30/month baseline. At 5 million queries/month with connection pooling overhead, the cluster scales to ~2 ACUs during peak = ~$120/month. RDS Proxy adds $0.015/hour = $11/month. Total: ~$160/month.

The cost difference is $152/month = $1,824/year. Both options meet the performance requirements. The DynamoDB option is obviously correct once the model is written. Without the model, Aurora Serverless looks appealing because it is familiar and SQL is convenient.

---

## What's Actually Happening

### Why pre-build modeling is the highest-leverage cost activity

There is a well-known asymmetry in engineering decisions: choices made early in the design process are cheap to change and expensive in their consequences; choices made late are expensive to change but cheap in their individual consequences. Cost modeling is this principle applied to finances.

The cost of writing a cost model: 10–60 minutes, a spreadsheet, and the AWS Pricing Calculator.

The cost of *not* writing a cost model: discovering a 5× more expensive architecture three months after launch, when it is load-bearing and changing it requires a migration project.

Post-launch cost optimization is real work — it requires investigation, refactoring, data migration, deployment risk, and rollback planning. Pre-build cost modeling is a one-time intellectual exercise with no rollback risk. The asymmetry is enormous.

The second reason modeling matters at the founding-engineer level: choices made when you have 1,000 users define the architecture you will be running at 100,000 users. Cost structures established early compound. An architecture that costs $0.08 per study at 1,000 studies/month costs $8,000/month at 100,000 studies/month. An architecture that costs $0.008 per study costs $800/month at the same scale. The $7,200/month difference at scale — $86,400/year — was locked in at design time.

### The cost model structure

A useful cost model has four components:

**1. Input assumptions (volume drivers)**
The traffic and data volume numbers that drive cost. Examples:
- Monthly active panelists: 500,000
- Survey invitations sent per month: 5,000,000
- Average survey response size: 4 KB
- Panelist profile size: 8 KB
- Active researchers (dashboard users): 200

State these explicitly. They are the first thing to update when you revisit the model.

**2. Per-component cost formula**
For each architectural component, write the formula:
- DynamoDB reads: `[invitations/month] × [RRUs/read] × $0.25/million`
- Lambda executions: `[invitations/month] × [duration_s] × [memory_GB] × $0.0000166667`
- S3 storage: `[response_size_GB] × [responses/month] × 12 months × $0.023/GB-month`

Do not trust yourself to do this in your head. Write the formula. Plug in numbers. Use the AWS Pricing Calculator for services you are uncertain about.

**3. Base-case and 10× estimate**
Calculate the cost at current expected volume, and at 10× current volume. The 10× scenario reveals non-linearities: managed services with tiered pricing, DynamoDB autoscaling behavior, Lambda concurrency limits that force ECS offloading. The 10× scenario is not a prediction — it is a stress test.

**4. Dominant driver identification**
Which component contributes the most cost at 10×? That is the component to design carefully. If it is egress, invest in a CDN and payload compression before launch. If it is DynamoDB writes, investigate batching before launch. If it is Lambda duration, profile and optimize the hot path before launch.

### Calibration: comparing models to actuals

A cost model that is never compared to actuals is a guess that cannot improve. The feedback loop is:

1. Write the model before the feature ships.
2. Two weeks after launch, pull the actual cost data from Cost Explorer.
3. Compare each line item in the model to the actual.
4. Identify the largest discrepancies.
5. Ask: what did the model miss? Wrong volume assumptions? Missing cost dimension (forgotten that S3 has request fees, or that CloudWatch Logs charges for ingestion)? Incorrect unit price?

Over three or four cycles, you will develop a reliable sense of where your models are systematically wrong. Most engineers consistently underestimate egress (because they model data transfer in isolation from request volume), managed service call volume (because they trace the happy path and miss retries), and CloudWatch Logs ingestion (because they forget that logging is paid, not free).

### The order-of-magnitude principle

Cost models do not need to be precise. They need to be within an order of magnitude and they need to identify the dominant driver. A model that says "this feature will cost between $200 and $800/month, dominated by DynamoDB writes" is far more useful than no model, even though it is not precise. The goal is not to predict the bill to the dollar; it is to avoid architectures that cost 10× more than necessary.

False precision is a trap: spending four hours building a detailed spreadsheet with per-request cost calculations to four decimal places, when the volume assumptions carry a 2× uncertainty, produces an illusion of rigor. A rough model, built quickly and revisited after launch, beats a precise model that is never compared to reality.

### Common modeling mistakes

**Forgetting storage accumulation.** Cost models often estimate the monthly write rate to storage but do not account for data aging. If you write 50 GB/month to S3 and keep data for two years, you are storing 1.2 TB by month 24 — $27.60/month in S3 Standard storage, plus read request fees whenever that data is accessed. Model the steady-state storage footprint, not just the monthly write rate.

**Forgetting log ingestion.** Lambda and ECS tasks emit logs to CloudWatch Logs by default. At high invocation rates, log ingestion can be a significant cost. A Lambda that logs 2 KB per invocation at 10 million invocations/month ingests 20 GB/month of logs = $10/month in ingestion. Model this explicitly.

**Assuming free intra-region traffic.** Traffic within a VPC but crossing AZ boundaries costs $0.01/GB each direction. This is easy to miss because it is not "internet egress" — but a multi-AZ service replicating large amounts of data pays it continuously.

**Not modeling idle costs.** Services like Aurora Serverless v2 have a minimum ACU that runs 24/7 even if no queries are executed. RDS instances charge for hours running, not just queries processed. NAT Gateways charge per hour regardless of data volume. Model the idle cost as a fixed monthly baseline.

---

## The Workflow (copy this)

Pre-build cost modeling process:

1. **List components**: enumerate every AWS service this feature will use.
2. **Identify volume inputs**: what user actions or system events drive each component? What are the expected volumes (per day, per month)?
3. **Write formulas**: for each component, write `volume × unit price`.
4. **Use the pricing calculator**: for services you are uncertain about, use calculator.aws to get accurate unit prices.
5. **Sum the model**: total monthly cost at expected volume.
6. **Run the 10× scenario**: substitute 10× volume. Which component grows fastest?
7. **Identify the dominant driver**: note which component is largest at 10×.
8. **Write the model into the design doc**: one table, one paragraph of interpretation. It does not need to be elaborate.
9. **Set a calendar reminder**: two weeks post-launch, compare actuals to model.

---

## Produce the Artifact

Before your next infrastructure feature or architectural change, produce this document:

```markdown
## Cost Model — [Feature Name]

**Author:** [name]  **Date:** [date]  **Status:** Pre-launch estimate

### Volume assumptions
| Input | Value | Source |
|-------|-------|--------|
| [metric] | [amount] | [data source or assumption] |

### Component cost breakdown
| Component | Service | Formula | Monthly cost (base) | Monthly cost (10×) |
|-----------|---------|---------|--------------------|-----------------|
| [name] | [AWS service] | [formula] | $[amount] | $[amount] |

**Total (base):** $[sum]  **Total (10×):** $[sum]

**Dominant cost driver at 10×:** [component and reason]

**Optimizations considered:**
- [Any architectural choices made specifically to reduce cost]

---
*Compare to actuals: [date, 2 weeks post-launch]*

### Actuals (filled in post-launch)
| Component | Model estimate | Actual | Ratio | Notes |
|-----------|---------------|--------|-------|-------|
| [name] | $[est] | $[actual] | [est/actual] | [what was missed] |
```

---

## Pitfalls

**Pitfall 1: Modeling only the compute, forgetting storage accumulation and egress**

The tell: your cost model has line items for Lambda and RDS but not for S3 storage growth over 12 months, log ingestion, or egress on read-heavy endpoints.

Fix: use a checklist for every model: (1) compute, (2) storage at steady state, (3) egress for all read paths, (4) managed service API calls, (5) log ingestion, (6) AZ transfer if multi-AZ.

---

**Pitfall 2: Using volume assumptions from the optimistic roadmap**

The tell: the product roadmap says 1 million MAUs in 12 months. The cost model uses 1 million MAUs. The actual growth is 200,000 MAUs. The model looks cheap; the actual cost also looks cheap, but the model was never calibrated.

Fix: use your current actual metrics as the base case. The 10× scenario is the stretch case. Do not use aspirational projections as your base case.

---

**Pitfall 3: Never closing the feedback loop**

The tell: cost models are written but never compared to actuals. There is no record of whether past estimates were accurate. Each model starts from zero without any calibration bias correction.

Fix: make the comparison mandatory. Store cost models and their actuals in the same document. After five features, you will have a clear picture of your systematic biases.

---

## Terms Used

- **Cost model**: A document that estimates the expected cloud cost of a feature or architecture before it is built, using usage forecasts multiplied by unit prices.
- **Volume driver**: A product metric (requests/month, users, data written) that determines the input to a cost formula.
- **Steady-state storage**: The amount of data in storage after growth has reached a stable rate — where writes and deletes balance, or after a retention policy has been in effect long enough for old data to age out.
- **Idle cost**: The fixed monthly cost of a resource that runs continuously regardless of whether it is processing requests — NAT Gateway hourly charges, Aurora Serverless minimum ACUs, RDS instance hours.
- **Dominant cost driver**: The architectural component that contributes the largest fraction of total cost, especially at scale. The component to design most carefully.

---

## Going Deeper

**Tools:** AWS Pricing Calculator (calculator.aws) for building component estimates. Infracost for embedding cost estimates in Terraform PRs automatically.

**Read:** The Infracost blog has good examples of cost modeling in the context of IaC. Searching "AWS architecture cost estimate" on the AWS blog surfaces many service-specific worked examples.

**Bridge to L05 — Build-vs-Buy Economics:**

You can now model the cost of an architecture before building it. The next lesson applies this skill to one of the most consequential recurring decisions: whether to use a managed service (buy) or build and run the equivalent yourself. Build-vs-buy is a cost model with an engineering labor term.
