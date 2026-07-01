# L09 — Unit Economics — Cost per Study, User & Request

> **The translation layer**: unit economics converts cloud spend from an opaque monthly number into a business metric — cost per study, cost per active user, cost per request — that connects engineering decisions to the product's margin.

**Tier:** Expert · **Lesson handle:** Define the primary value unit for your product, calculate cost per unit for last month, and set up a monthly tracking dashboard.

---

## Intuition

A panel research company spends $45,000/month on AWS. Is that a lot?

No one can answer that question without knowing what the $45,000 bought. The CFO wants to know whether the spend is proportional to value delivered. The CTO wants to know whether the architecture is efficient. Neither question can be answered from a single aggregate number.

But: "It costs us $0.90 per completed study, and our revenue per completed study is $3.50, giving us a 74% gross margin on cloud costs" — that is a business metric. It tells the CFO whether the pricing model is viable. It tells the CTO what efficiency target to optimize toward. It tells the product team what it costs to run each study type.

Unit economics is the conversion from "cloud spend" — which is an accounting line item — to "cost per unit of value" — which is a business intelligence metric. This conversion is what makes engineering cost decisions legible to everyone else in the company.

---

## What's Actually Happening

### Choosing the right unit

The right unit of measurement depends on your product's business model and value delivery mechanism. The unit should be:
1. **The thing the customer pays for or the thing that drives revenue**
2. **Countable and stable**: you can measure it precisely each month
3. **Causally linked to cost**: more units should mean more cost, in a predictable way

For a panel research platform, candidate units:
- **Completed study**: a researcher-defined study where panelists have responded. This is what the platform sells — the primary revenue unit.
- **Survey response**: a single panelist completing one survey. Higher granularity than a study; useful for pricing by response.
- **Monthly active panelist**: a panelist who was active (screened, invited, or responded) during the month. Good for pricing models based on panel size.
- **Study invitation**: the act of matching and inviting a panelist to a study. Useful for platforms that charge for sampling volume.

A company might track multiple units simultaneously. "Cost per completed study" is the primary revenue metric. "Cost per active panelist" is a capacity planning metric. "Cost per API request" is an engineering efficiency metric.

### Calculating cost per unit: the allocation approach

Not all cloud spend is easily attributable to a specific unit. Infrastructure splits into three cost categories:

**1. Directly allocatable costs**: costs that scale linearly with unit volume and can be attributed per unit.
- Survey response processing Lambda: invoked once per response.
- DynamoDB write for each survey response: 1 write unit per response.
- SES email for each study invitation: 1 email per invitation.
- S3 storage for response data: grows with response count.

Sum these and divide by unit count to get a direct per-unit cost.

**2. Shared infrastructure costs**: costs that support all units but cannot be attributed to a specific one.
- API Gateway baseline
- RDS instance (even if it would run at this size for 1 study or 1,000 studies in the current range)
- NAT Gateway fixed charge
- CloudWatch Logs base ingestion
- Engineering on-call and operational overhead

These should be allocated to units proportionally — either by volume (each unit bears a share of fixed cost proportional to its count) or by revenue (each unit bears shared cost proportional to its revenue contribution).

**3. One-time and amortized costs**: setup, migration, major architectural investments.
Amortize these over their useful life and allocate per unit. A $20,000 data migration project that takes a month and affects all studies equally contributes roughly $1,000 per month in amortized cost if amortized over 20 months.

**The formula:**
```
cost per unit = (directly allocatable costs per unit)
              + (shared infrastructure cost / unit count)
              + (amortized one-time costs / unit count)
```

### A worked example: cost per completed study

Assume the platform runs 10,000 completed studies per month. Infrastructure costs:

```
Direct costs (per study):
  Survey response processing Lambda:    $0.0021/study (200 responses avg, 200ms each)
  DynamoDB reads/writes for responses:  $0.0035/study
  SES study invitation emails:          $0.0010/study (avg 20 invitations)
  S3 storage for response data:         $0.0018/study (ongoing, amortized monthly)
  Eligibility screening Lambda:         $0.0004/study
  -------------------------------
  Direct total:                         $0.0088/study

Shared infrastructure:
  RDS (researcher dashboard queries):   $180/month ÷ 10,000 = $0.018/study
  ECS tasks (API servers):              $320/month ÷ 10,000 = $0.032/study
  NAT Gateway:                          $45/month ÷ 10,000 = $0.0045/study
  CloudFront:                           $35/month ÷ 10,000 = $0.0035/study
  CloudWatch Logs:                      $28/month ÷ 10,000 = $0.0028/study
  -------------------------------
  Shared total:                         $0.0608/study

Amortized one-time:
  Platform setup (amortized 24 months): $0.0042/study
  Panelist verification system build:   $0.0033/study
  -------------------------------
  Amortized total:                      $0.0075/study

Total cost per completed study: $0.0088 + $0.0608 + $0.0075 = $0.077/study

At $3.50 revenue per study and $0.077 cloud cost per study:
  Cloud gross margin: 97.8% (cloud cost is not the primary cost driver)
  
If we add engineer time (fully-loaded $300K/year salary for 3 engineers = $75K/month):
  Total cost per study = $0.077 + ($75,000 / 10,000) = $0.077 + $7.50 = $7.58/study
  All-in gross margin: ($3.50 - $7.58) / $3.50 = -117% (not yet unit-economically positive)
```

This is the full picture: cloud cost per study is negligible ($0.077). Engineering cost per study dominates ($7.50). The path to unit economics is growing study volume, not reducing cloud cost. At 100,000 studies/month with the same engineering team: $0.077 + $0.75 = $0.83/study, yielding 76% gross margin. This is the scale where the unit economics work.

### Cost per API request: the engineering efficiency metric

For engineering teams, cost per API request is the primary efficiency metric:

```
total cloud spend (excluding pure infrastructure)
÷ total API requests processed
= cost per request
```

Benchmarks:
- Very efficient (Lambda + DynamoDB at moderate volume): $0.00001–$0.00005 per request
- Typical ECS + RDS at reasonable utilization: $0.00005–$0.0002 per request
- Overprovisioned or inefficient: $0.001+ per request

Tracking cost per request over time surfaces efficiency regressions. A new endpoint that does unnecessary database calls, a Lambda that was given too much memory, a caching bug that stops reducing database load — these all appear as increases in cost per request.

### Cost per monthly active user: the capacity metric

```
total cloud spend
÷ monthly active users (MAU)
= cost per MAU
```

Benchmarks depend heavily on product type. For a B2B SaaS with low-frequency professional usage: $0.50–$5/MAU is common. For a high-frequency consumer app with significant storage and media: $1–$20/MAU. For a panel platform where panelists are not billed directly but represent infra capacity: $0.05–$0.50/active panelist/month is a reasonable target.

Cost per MAU is what tells you whether a new user cohort is economically viable. If your pricing tier is $5/user/month and your cost per MAU is $4/user, you have 20% gross margin. If cost per MAU drifts to $6, you are losing money on every new user.

### Setting up unit economic tracking

Unit economics must be tracked continuously, not calculated ad-hoc. The setup:

1. **Define your primary unit and its measurement** (completed studies/month from your application database).
2. **Export CUR (Cost and Usage Report) to S3** for detailed cost data.
3. **Build a monthly calculation job** that:
   - Pulls total cost from CUR for the month
   - Pulls the unit count from your application database
   - Calculates cost per unit
   - Writes the metric to a time-series store (Datadog, CloudWatch custom metrics, or a Postgres table)
4. **Display on the team dashboard** alongside latency and error rate.
5. **Set an alert** if cost per unit increases more than 15% month-over-month without a corresponding increase in quality or features.

The monthly calculation job can also break down cost per unit by component: "this month, cost per study increased by $0.02; $0.015 of that came from increased DynamoDB costs on the new eligibility screening feature." This attribution is what drives engineering action.

### Using unit economics in architectural decisions

Unit economics reframes every architectural decision:

**Before unit economics framing**: "Should we add a caching layer to reduce DynamoDB reads?"

**After unit economics framing**: "Our current DynamoDB cost per study is $0.0035. At 100,000 studies/month, that is $350/month. A caching layer (ElastiCache t3.micro, $15/month) could reduce this by 60%, saving $210/month. The ROI on the caching layer is 2 weeks."

The unit economics frame makes the engineering decision quantitative, time-bounded, and linked to business scale. This is the vocabulary that makes cost conversations productive with product managers and finance.

---

## The Workflow (copy this)

Unit economics calculation (monthly, automated):

1. **Pull AWS CUR data for the month**: total cost, broken down by service and tag.
2. **Pull unit count from application database**: completed studies, MAUs, API requests, etc.
3. **Calculate direct costs per unit**: sum all tagged costs attributable to per-unit processing, divide by unit count.
4. **Allocate shared infrastructure costs**: total unattributed cost / unit count.
5. **Sum for total cost per unit.**
6. **Record in time series**: append `{month, unit_type, unit_count, cost_per_unit, total_cost}` to tracking table.
7. **Compare to prior month**: flag if cost per unit increased more than 10% without explanation.
8. **Attribute changes**: if cost per unit changed, which service drove the change? Link to architectural or traffic changes.

---

## Produce the Artifact

```markdown
## Unit Economics Report — [Month, Year]

**Primary unit:** [completed studies / MAU / API requests]
**Unit count this month:** [N]
**Total cloud spend:** $[amount]

### Cost breakdown
| Category | Total cost | Cost per unit | % of total |
|----------|-----------|---------------|------------|
| Direct: compute | $[amount] | $[amount] | [%] |
| Direct: storage | $[amount] | $[amount] | [%] |
| Direct: managed services | $[amount] | $[amount] | [%] |
| Shared infrastructure | $[amount] | $[amount] | [%] |
| **Total** | **$[total]** | **$[cost/unit]** | **100%** |

### Trend
| Month | Unit count | Cost/unit | MoM change |
|-------|-----------|-----------|------------|
| [month-3] | [N] | $[amount] | — |
| [month-2] | [N] | $[amount] | [%] |
| [month-1] | [N] | $[amount] | [%] |
| **This month** | **[N]** | **$[amount]** | **[%]** |

### Notable changes
- [Any cost per unit increase and its attributed cause]
- [Any optimizations that reduced cost per unit]

### Business context
**Revenue per unit:** $[amount]
**Cloud gross margin:** [%]
**All-in gross margin (including engineering cost):** [%]
```

---

## Pitfalls

**Pitfall 1: Choosing a unit that does not correlate with cost**

If you choose a unit that does not causally drive infrastructure cost, cost per unit will be noisy and misleading. Ensure the unit you choose is one where more units actually means more AWS spend.

**Pitfall 2: Forgetting shared infrastructure in the allocation**

Attributing only direct costs produces a per-unit cost that is unrealistically low. Always include a shared infrastructure allocation. Your RDS instance costs money even for the first study of the month.

**Pitfall 3: Calculating unit economics once and not tracking it**

A one-time calculation is not unit economics. Unit economics is a trend, not a snapshot. Set up monthly tracking from day one, even if the initial numbers are rough.

**Pitfall 4: Using unit economics as the only cost metric**

Unit economics answers "are we efficient per unit?" It does not answer "are we spending too much in absolute terms?" A company with excellent unit economics can still have unsustainable total spend if volume is low. Track both total spend and cost per unit.

---

## Terms Used

- **Unit economics**: Revenue and cost expressed per unit of the business — the smallest meaningful commercial transaction or value delivery.
- **Cost per unit**: Total cloud cost divided by the number of units produced in a period. The primary engineering efficiency metric.
- **Directly allocatable cost**: Infrastructure cost that scales linearly with unit count and can be attributed to specific units.
- **Shared infrastructure cost**: Infrastructure cost that supports all units collectively and must be allocated proportionally.
- **Cost and Usage Report (CUR)**: AWS's most detailed billing export, providing per-resource, per-hour cost data suitable for unit economics analysis.
- **Cloud gross margin**: (Revenue − cloud cost) / Revenue. The fraction of revenue not consumed by cloud infrastructure. Distinct from all-in gross margin, which includes engineering labor.
- **All-in gross margin**: (Revenue − cloud cost − engineering cost − other COGS) / Revenue. The true margin on a unit of output including all costs of production.

---

## Going Deeper

**Practice:** Calculate cost per unit for your product for last month using actual AWS cost data. Even a rough calculation — total AWS cost divided by total units — is informative. What is the trend over the last three months?

**Bridge to L10 — Building a Cost-Aware Engineering Culture:**

You now have all the technical skills: modeling, reading the bill, optimization, observability, architectural tradeoffs, and unit economics. The final lesson is about making these skills the team's default, not your personal practice. Cost-aware engineering at scale is a cultural and process problem as much as a technical one.
