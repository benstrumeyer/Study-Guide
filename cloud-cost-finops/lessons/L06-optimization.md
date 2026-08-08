# L06 — Optimization — Rightsizing, Autoscaling, Reserved & Spot

> **The lever menu**: cost optimization is not one move — it is a menu of levers, each appropriate to different workload shapes, and the skill is knowing which lever applies when.

**Tier:** Intermediate · **Lesson handle:** A rightsizing analysis of your production compute — every overprovisioned instance identified, monthly savings estimated.

---

## Intuition

A team runs a panel platform on AWS. Their monthly EC2 bill is $6,200. An engineer looks at the CloudWatch CPU metrics for the first time and finds that the average CPU utilization across all instances is 12%. The instances are running at 12% of their capacity, 24 hours a day, 7 days a week.

This is not unusual. Industry surveys consistently find that average cloud compute utilization is 15–25%. The cause is a combination of provisioning for peak (and getting peak utilization 2% of the time), provisioning with comfortable headroom that turns into permanent waste, and the fact that it is easy to add capacity and easy to forget to remove it.

Rightsizing those instances — moving each from its current type to the next tier down — would approximately halve the compute bill: $6,200 → $3,100/month, $37,200/year saved. This analysis takes two hours. The change deployment takes another two hours. Total engineering investment: 4 hours. Annual return: $37,200. ROI: extremely positive.

This is why optimization starts with rightsizing: it is the highest-ROI intervention and the lowest-risk one. No architecture changes, no data migrations, no feature flags. Just smaller instances.

---

## What's Actually Happening

### Lever 1: Rightsizing

Rightsizing means choosing the instance type (or memory allocation, or container resource request) that matches actual workload requirements rather than peak or estimated requirements.

**How to rightsize EC2 and RDS:**

1. Pull CloudWatch metrics for CPU utilization and memory utilization over the last 30 days (memory requires the CloudWatch agent for EC2; is available natively for RDS).
2. Identify instances with p99 CPU < 40% and p99 memory < 60%. These are candidates for downsizing.
3. Use AWS Compute Optimizer, which analyzes utilization and provides specific recommendations with projected savings.

```json
{
  "instanceArn": "arn:aws:ec2:us-east-1:111122223333:instance/i-0abc123",
  "currentInstanceType": "m5.2xlarge",
  "finding": "Overprovisioned",
  "recommendationOptions": [
    {
      "instanceType": "m5.xlarge",
      "projectedUtilizationMetrics": [{ "name": "CPU", "statistic": "Maximum", "value": 68.4 }],
      "estimatedMonthlySavings": { "value": 140.16, "currency": "USD" }
    }
  ]
}
```
4. For each candidate: check the downsize target (usually the next tier in the same family, or a move to a newer/more efficient family). Verify that the workload has sufficient headroom at the smaller size.
5. Deploy the change in a staging environment, run load testing, then apply to production with monitoring.

**Rightsizing gotchas:**

- **Memory metrics need the CloudWatch agent** on EC2. Without it, you only have CPU data and may rightsize into an OOM situation. Install the agent before rightsizing.
- **Burstable instances (t-series) have credits**. A t3.medium running at 8% CPU average may be bursting to 100% CPU for brief periods using CPU credits. Check the `CPUCreditBalance` metric before downsizing a t-series instance — a zero credit balance means the instance is already CPU-throttled at its baseline level.
- **Instance generation matters**. An m5.xlarge and an m6i.xlarge are the same price tier but the m6i provides ~10% better price-performance. When rightsizing, prefer newer instance generations even if the price is similar.
- **Graviton (ARM) offers ~20% better price-performance** for compatible workloads. Most Node.js, Python, Go, and Java applications run on Graviton without code changes. A rightsizing exercise that also moves from x86 to Graviton often achieves 30–40% cost reduction.

**Rightsizing Lambda:**
Lambda's memory allocation is both a cost lever and a performance lever. Higher memory allocations also receive more CPU. The relationship is not always linear: a function at 512 MB may complete in 200ms while the same function at 256 MB completes in 800ms. Cost = duration × GB of memory. 200ms × 0.5 GB = 100 GB-ms. 800ms × 0.25 GB = 200 GB-ms. The 512 MB allocation is 2× cheaper despite having 2× more memory, because it runs 4× faster. AWS Lambda Power Tuning (an open source tool) automates this analysis.

### Lever 2: Autoscaling

Autoscaling lets you provision for average load rather than peak load by adding capacity when needed and removing it when not needed. The cost benefit is paying only for what you use during the time you use it.

**EC2 Auto Scaling Groups (ASG):**
Define minimum, desired, and maximum instance counts. Scale out on CPU or custom CloudWatch metrics (application queue depth, request rate). Scale in when load drops. The key parameters:
- **Scale-out threshold and cooldown**: how aggressively to add capacity. Too aggressive wastes money on unnecessary instances; too conservative risks latency.
- **Scale-in protection**: prevent instances from being terminated while processing long-running jobs.
- **Minimum capacity**: the baseline you always run, regardless of demand. This is your "always-on" cost floor.

**ECS Service Autoscaling:**
Scales the desired count of ECS tasks based on metrics. Works with Application Autoscaling policies: step scaling (add N tasks when metric crosses threshold) or target tracking (maintain a target metric value, e.g., 60% average CPU).

**Lambda concurrency autoscaling:**
Lambda automatically scales concurrency in response to demand, up to the account limit. No explicit configuration required. The cost implication: Lambda's scaling is extremely granular (per-invocation), so you naturally pay only for what you use. The optimization levers are memory and duration, not concurrency.

**Autoscaling does not replace rightsizing.** Autoscaling on top of a massively overprovisioned baseline still wastes money. The baseline (minimum capacity) should be rightsized. Autoscaling handles the variable portion above the baseline.

### Lever 3: Reserved Instances and Savings Plans

Commitment-based discounts are the most impactful single optimization for stable baseline compute. In exchange for committing to a defined usage level for one or three years, AWS offers 30–60% off on-demand pricing.

**Reserved Instances (RIs):**
- Commit to a specific instance type, region, and optionally OS and tenancy
- 1-year Standard RI: ~38% off on-demand. 3-year Standard RI: ~57% off
- Convertible RIs allow changing instance type within the same family but offer ~32% and ~50% discounts
- Unused RIs still charge. Purchasing more RIs than your steady-state usage wastes money

**EC2 Instance Savings Plans:**
- Commit to a specific instance family and region (e.g., m-family in us-east-1) for a minimum dollar/hour spend
- More flexible than Standard RIs: covers any instance size within the committed family
- Similar discounts to Standard RIs

**Compute Savings Plans:**
- Commit to a dollar/hour spend on compute across EC2, Lambda, and Fargate, any instance type, any region
- Most flexible: a change in architecture from EC2 to Fargate still benefits from the commitment
- Slightly lower discount (~23% for 1-year) in exchange for flexibility

**The RI/SP decision framework:**
Purchase reservations only for compute that you are confident will run for the commitment period at the committed level. The correct process:
1. Identify your stable baseline: the compute that runs 24/7 regardless of demand.
2. Look at the last 60–90 days of usage to find the floor — the instance count that was running even during the lowest-traffic periods.
3. Purchase reservations for 70–80% of that floor. Leave some on-demand headroom for unexpected changes.
4. Set a calendar reminder to review RI utilization quarterly.

### Lever 4: Spot Instances

Spot instances are spare EC2 capacity available at up to 90% discount. The tradeoff: AWS can reclaim them with two minutes' notice when demand rises. Spot is not suitable for latency-sensitive production services without careful design.

**Where spot works well:**
- **Batch processing**: nightly ETL pipelines, report generation, data exports. When an instance is interrupted, the job is retried or resumes from a checkpoint. The cost savings are substantial.
- **ML training**: Spot is the standard for training runs. Frameworks like PyTorch support checkpoint/resume from S3. A training job that would cost $500 on on-demand runs for $50–$100 on spot.
- **CI/CD runners**: test runners are ephemeral, stateless, and can be retried. Spot is almost always the correct choice for CI compute.
- **Dev/test environments**: non-production environments that can be interrupted during off-hours without impact.

**Spot architecture patterns:**
- **Mixed instance pools**: use an ASG with multiple instance types eligible for spot. When one type's spot price rises or capacity is unavailable, the ASG automatically uses another type. Reduces interruption risk.
- **Spot + on-demand baseline**: run your minimum required capacity on on-demand; run additional capacity on spot. Interruptions reduce capacity below the baseline but do not drop to zero.
- **Capacity-rebalancing**: a newer AWS feature that proactively rebalances to new spot instances before the old ones are interrupted, providing a smoother experience.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> InterruptionWarning: capacity reclaimed<br/>(2-minute notice)
    InterruptionWarning --> Terminated: notice expires,<br/>instance reclaimed
    InterruptionWarning --> Rebalanced: capacity-rebalancing<br/>moves workload first
    Rebalanced --> Running: new spot instance
    Terminated --> [*]
```
*A spot instance is in exactly one of these states at any time — the two-minute warning is the only window to checkpoint or rebalance.*

### Lever 5: Storage tiering

Storage costs money as long as data exists. Data that is not accessed frequently should not live in expensive tiers.

**S3 tiering:**
- Standard: $0.023/GB-month. For frequently accessed data.
- Infrequent Access (IA): $0.0125/GB-month, $0.01/GB retrieval fee. For data accessed less than once per month.
- Glacier Instant Retrieval: $0.004/GB-month, millisecond retrieval. For archives accessed a few times per year.
- Glacier Deep Archive: $0.00099/GB-month, 12-hour retrieval. For long-term retention with rare access.

**Lifecycle policies** automate the tier transitions:
```json
{
  "Rules": [{
    "Status": "Enabled",
    "Transitions": [
      {"Days": 30, "StorageClass": "STANDARD_IA"},
      {"Days": 90, "StorageClass": "GLACIER_IR"},
      {"Days": 365, "StorageClass": "DEEP_ARCHIVE"}
    ]
  }]
}
```

A survey response dataset that grows at 50 GB/month: at 12 months without tiering, 600 GB at Standard = $13.80/month in storage. With lifecycle policy transitioning to IA at 30 days and Glacier at 90 days: approximately $4.20/month for the same data. 70% storage cost reduction, set up once, runs forever.

**EBS right-tiering:**
- gp2 volumes: older generation, $0.10/GB-month
- gp3 volumes: newer generation, $0.08/GB-month base, with independently configurable IOPS and throughput
- Migrating from gp2 to gp3 is a no-downtime operation and reduces cost by ~20% for most workloads

---

## The Workflow (copy this)

Optimization sprint (quarterly cadence, 2 hours):

1. **Rightsizing**: Pull Compute Optimizer recommendations. For each flagged resource, verify utilization data and estimate monthly savings. Prioritize by dollar value. Schedule deployments.
2. **Reservation review**: Check RI and Savings Plan utilization report. Is coverage above 85%? If unused RIs exist, list them in the marketplace for sale.
3. **Spot opportunities**: Review batch and non-production compute. What is still on-demand that could be spot?
4. **Storage tiering**: Review S3 buckets. Which buckets have no lifecycle policy? What would tiering save?
5. **Idle resource cleanup**: Use AWS Trusted Advisor or a tool like Infracost to find stopped EC2 instances with attached EBS, unattached EBS volumes, unused Elastic IPs, and empty load balancers. Delete them.
6. **Document savings**: Record what was done and the projected annual savings. This builds the case for continued optimization investment.

---

## Produce the Artifact

```markdown
## Rightsizing Analysis — [Date]

### Compute candidates
| Resource | Current type | Current cost/mo | p99 CPU | p99 Mem | Recommended | New cost/mo | Savings/mo |
|----------|-------------|----------------|---------|---------|-------------|-------------|------------|
| [name] | [type] | $[amount] | [%] | [%] | [type] | $[amount] | $[savings] |

**Total projected savings:** $[sum]/month ($[sum × 12]/year)

### Reservation opportunities
| Service | Stable baseline | Current RI coverage | Gap | Recommended purchase | Projected savings |
|---------|----------------|---------------------|-----|---------------------|------------------|
| [service] | [hours/mo] | [%] | [amount] | [RI or SP type] | $[savings/mo] |

### Spot opportunities
| Workload | Current cost/mo | Spot-eligible? | Projected spot cost | Savings |
|----------|----------------|----------------|--------------------|---------|
| [name] | $[amount] | [yes/no] | $[amount] | $[savings] |

### Storage tiering
| Bucket | Current storage | Lifecycle policy? | Projected savings with tiering |
|--------|----------------|------------------|---------------------------------|
| [name] | [GB] | [yes/no] | $[savings/mo] |

**Total optimization opportunity:** $[total savings/month]
```

---

## Pitfalls

**Pitfall 1: Rightsizing without memory metrics**

Rightsizing on CPU alone and hitting OOM on the downsized instance. Install the CloudWatch agent and collect memory metrics before rightsizing any instance.

**Pitfall 2: Over-purchasing reservations**

Buying RIs for more capacity than your stable baseline. If your minimum instance count drops during a product pivot or traffic decline, unused RIs charge at on-demand rates without providing capacity. Buy for 70–80% of observed floor, not 100% of current capacity.

**Pitfall 3: Using spot for stateful, latency-sensitive workloads**

A production API server on spot that gets interrupted at 2 AM during a spike in AWS demand. Spot is for fault-tolerant, interruptible workloads only. If you cannot checkpoint and retry, do not use spot.

**Pitfall 4: Running gp2 volumes when gp3 is available**

gp3 is cheaper and more configurable than gp2. The migration is non-disruptive. There is almost no reason to provision new gp2 volumes, and migrating existing ones is a straightforward optimization.

---

## Terms Used

- **Rightsizing**: Matching a resource's allocated capacity to its actual utilization. Reduces cost without architectural changes.
- **Autoscaling**: Automatically adjusting resource count in response to demand, so you pay for peak capacity only during peak periods.
- **Reserved Instance (RI)**: A one- or three-year commitment to use a specific instance type, in exchange for a 30–60% discount over on-demand pricing.
- **Savings Plan**: A commitment to a minimum dollar-per-hour spend on compute, in exchange for a discount. More flexible than RIs.
- **Spot Instance**: Spare EC2 capacity available at up to 90% discount, with two-minute reclaim notice from AWS.
- **Storage tiering**: Moving data to lower-cost storage classes (S3 IA, Glacier) as it ages and is accessed less frequently.
- **Lifecycle policy**: A rule that automatically transitions S3 objects between storage classes or deletes them based on age.
- **CPU credits (T-series)**: Burstable instances earn CPU credits at a baseline rate and spend them when CPU usage exceeds baseline. Zero credits means the instance is throttled.
- **Graviton**: AWS's ARM-based processor family offering ~20% better price-performance than equivalent x86 instances for most application workloads.

---

## Going Deeper

**Tools:** AWS Compute Optimizer, AWS Trusted Advisor (rightsizing and idle resources), AWS Lambda Power Tuning (open source), Infracost (IaC cost estimation), CAST AI (automated Kubernetes rightsizing).

**Bridge to L07 — Cost Observability:**

You now know the principal optimization levers. The next lesson covers the infrastructure that makes optimization systematic rather than reactive: tagging, cost allocation, and anomaly detection — the observability layer that tells you what to optimize and whether your optimizations are working.
