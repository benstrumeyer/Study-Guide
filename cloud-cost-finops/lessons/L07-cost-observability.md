# L07 — Cost Observability — Tagging, Allocation, Anomaly Alerts

> **Seeing cost as it happens**: cost observability means knowing about an anomaly within hours, not when the monthly bill arrives — and being able to trace it to a specific deployment, query, or traffic event within minutes.

**Tier:** Advanced · **Lesson handle:** A tag coverage audit — what percentage of your monthly spend is tagged at team and feature level, and a plan to close the gaps.

---

## Intuition

An engineer merges a pull request that changes a DynamoDB table's read capacity mode from on-demand to provisioned with a provisioned capacity setting that is 10× too high. The table now costs $800/month instead of $80/month. 

In a team without cost observability: the change is discovered when the monthly bill arrives 3–28 days later. By then, the team has forgotten which PR caused it. Tracing the cause takes hours. The fix is deployed. The overcharge has run for weeks.

In a team with cost observability: an anomaly alert fires within 24 hours when daily DynamoDB spend deviates from the rolling 7-day baseline by more than 50%. The alert links to the Cost Explorer view showing DynamoDB costs doubled. The team correlates the alert timestamp with recent deployments. The PR is identified in 10 minutes. The fix is deployed the same day. Total overcharge: $26 instead of $720.

That $694 difference is what cost observability is worth. Multiply it by the number of cost anomalies a team introduces per year (conservatively 4–6), and the value is significant.

---

## What's Actually Happening

### Pillar 1: Tagging

Tags are key-value labels attached to cloud resources. They are the foundational primitive for cost allocation — without them, the only dimensions you can slice cost by are AWS service, region, and account.

**The standard tagging taxonomy:**

```
Environment: prod | staging | dev | test
Team:        platform | product | data | infra
Feature:     survey-engine | panelist-profile | reporting-api
CostCenter:  engineering | research | operations
ManagedBy:   terraform | manual | cdk
```

The `Environment` and `Team` tags are the minimum viable set. `Feature` enables per-feature cost attribution, which is what unit economics (L09) depends on. `ManagedBy` identifies untagged resources that slipped through IaC enforcement.

**Enforcing tags in IaC:**

Tags applied manually after resource creation are unreliable. The only reliable approach is enforcement at the IaC level. In Terraform, this looks like:

```hcl
# variables.tf
variable "tags" {
  type = map(string)
  default = {
    ManagedBy = "terraform"
  }
}

# Each module requires tags as input:
resource "aws_instance" "api_server" {
  # ...
  tags = merge(var.tags, {
    Environment = var.environment
    Team        = var.team
    Feature     = var.feature
  })
}
```

AWS Service Control Policies (SCPs) can deny resource creation without required tags in AWS Organizations, providing a hard enforcement layer for multi-account setups.

**Tag coverage audit:**

AWS Cost Explorer allows filtering by "Tag: [key] is not set" to identify untagged spend. Running this filter on each required tag dimension gives you a tag coverage percentage: what fraction of your monthly spend is attributable to a team and feature.

A healthy tag coverage is >90% of spend tagged at the team level, >80% at the feature level. Below 80% team-level coverage, cost allocation is too imprecise to be actionable.

### Pillar 2: Cost allocation

Cost allocation is the process of attributing spend to the owner or purpose that caused it. It has two implementation models:

**Account-level allocation**: create separate AWS accounts per team or environment (the AWS Well-Architected recommendation for large organizations). All resources in an account belong to the same team/environment. Cost allocation is automatic: the account is the boundary. Requires AWS Organizations and a multi-account strategy, which has upfront complexity but is the most reliable long-term approach.

**Tag-based allocation**: a single AWS account with cost allocation tags applied to every resource. Simpler to set up, harder to enforce completely. Appropriate for teams below ~20 engineers or early-stage products where a multi-account setup is premature overhead.

**Cost allocation in practice:**

1. **Enable cost allocation tags in AWS**: navigate to Billing > Cost allocation tags. Enable each tag key. It takes 24 hours for tags to begin appearing in Cost Explorer.
2. **Build team dashboards**: use Cost Explorer's "Group by tag" feature to build a saved report per team. Or export cost data to S3 (AWS Cost and Usage Report) and build dashboards in Grafana, Quicksight, or Datadog.
3. **Assign monthly budgets**: give each team a monthly cloud budget. The budget is enforced not by blocking (which would cause incidents) but by alerting — the team gets a Slack notification when they approach their budget.
4. **Review in monthly engineering all-hands**: treat cloud spend as a team metric, not a hidden Finance number. Showing "Team X's AWS cost this month: $4,200 vs. $3,800 last month, driven by new search index" normalizes cost ownership.

### Pillar 3: Anomaly detection

Tag coverage and dashboards tell you the current state. Anomaly detection tells you when the state changes unexpectedly.

**AWS Cost Anomaly Detection:**
Native AWS service that uses machine learning to detect unusual spending patterns. Configured at the account, service, or tag level. When an anomaly is detected, it sends an SNS notification.

Setup:
```
1. Open AWS Cost Management > Cost Anomaly Detection
2. Create a monitor: scope to "AWS services" or a tag dimension (e.g., Team: platform)
3. Create an alert subscription: SNS topic + email or Slack webhook via Lambda
4. Set minimum anomaly threshold: $10 (low-noise) or $50 (higher signal-to-noise)
```

**Custom anomaly detection:**
For teams that want more control: export the Cost and Usage Report (CUR) to S3, query it with Athena, and write a Lambda that compares daily spend against a rolling 7-day average. Alert when deviation exceeds a threshold (e.g., 30% above average and >$20 absolute). This approach gives full control over sensitivity and alert routing.

```sql
SELECT
  line_item_usage_start_date,
  product_servicecode,
  SUM(line_item_unblended_cost) AS daily_cost
FROM cur_report
WHERE line_item_usage_start_date >= date_add('day', -7, current_date)
GROUP BY 1, 2
ORDER BY 1 DESC;
```
The Lambda compares each day's `daily_cost` per service against the trailing 7-day average and fires when it deviates past the threshold.

**Alert routing:**
Anomaly alerts must go to the people who can act on them, immediately. The right routing:
- General anomaly (whole account): engineering channel in Slack
- Team-scoped anomaly (Team: platform tag): platform team channel
- Service-scoped anomaly (DynamoDB): whoever owns the DynamoDB configuration

Alerts that go only to email are often ignored. Alerts that go to Slack during working hours are acted on the same day.

```mermaid
sequenceDiagram
    participant CAD as Cost Anomaly Detection
    participant SNS
    participant Router as Alert Router Lambda
    participant Slack as Team Slack Channel
    participant Eng as On-call Engineer

    CAD->>SNS: publish anomaly, DynamoDB spend +220%
    SNS->>Router: deliver notification
    Router->>Slack: post formatted alert
    Slack->>Eng: notify channel
    Eng->>Slack: acknowledge and investigate
```
*The routing chain that decides whether an anomaly is caught in hours or discovered on next month's bill.*

### Building cost dashboards

A useful cost dashboard has four panels:

**1. Daily spend trend (last 30 days, by service)**
A bar or line chart showing total daily spend, stacked by service. The visual makes trends and spikes immediately apparent.

**2. Team allocation (current month, by team tag)**
A pie or bar chart showing current-month spend by team. Lets each team see their share of the bill.

**3. Feature cost trend (last 30 days, by feature tag)**
Spend per feature over time. Reveals which features are expensive and whether cost is growing proportional to usage.

**4. Budget vs. actual**
For each team: budget for the month, actual spend to date, projected end-of-month spend. Flags teams that are tracking above budget before the month ends.

**Tooling options:**
- **AWS Cost Explorer**: native, free, no setup required. Best for ad-hoc investigation.
- **AWS Quicksight + CUR**: more customizable dashboards, requires setup. Good for teams that already use Quicksight.
- **Grafana + CloudWatch or CUR**: works well if the team already runs Grafana for application metrics. Keeps cost metrics in the same observability stack.
- **Datadog Cloud Cost Management**: integrated with Datadog's existing monitoring. Correlates cost with application performance metrics — useful for debugging cost regressions that align with performance incidents.
- **Infracost**: CI/CD integration that shows cost impact of Terraform changes at PR time. Prevents cost regressions from being merged without visibility.

### Connecting cost observability to engineering workflow

Cost observability is most valuable when it is integrated into the existing engineering workflow rather than a separate Finance artifact:

**PR-time cost estimates (Infracost)**: a Terraform PR that adds a new RDS instance automatically gets a comment showing `+$243/month` in estimated cost. The reviewer sees the cost impact before merging.

**Post-deploy cost check**: two weeks after a feature ships, an automated job compares the actual cost impact to the estimate in the design doc. Discrepancies surface as tickets.

**Incident retrospectives**: "did this incident have a cost impact?" is a standard retrospective question. If a bug caused 10× API calls to SQS for 48 hours, the cost of the incident ($240 in SQS fees) is included in the incident report.

**On-call runbooks**: cost anomaly alerts have runbooks, just like latency or error rate alerts. The runbook says: "Go to Cost Explorer. Filter to [service]. Group by usage type. Find the inflection date. Correlate with deployments."

---

## The Workflow (copy this)

Cost observability setup (one-time, ~4 hours):

1. **Audit tag coverage**: pull Cost Explorer filtered to "Tag: Team is not set". What % of spend is untagged at team level?
2. **Define tag taxonomy**: agree on the tag keys and allowed values for your team.
3. **Enforce in IaC**: add required tags to all Terraform modules as variables. Add a pre-commit hook or CI check that validates tag presence.
4. **Enable cost allocation tags**: Billing console > Cost allocation tags > activate each key.
5. **Set up Cost Anomaly Detection**: one monitor per team or per critical service. Set threshold at $20 or 30% deviation, whichever is lower.
6. **Create Slack webhook for alerts**: route anomaly SNS notifications to the right channel.
7. **Build team dashboard**: Cost Explorer saved report per team, bookmarked. Or set up Grafana/CUR dashboard if more sophisticated reporting is needed.
8. **Set monthly budget alerts**: 80% of monthly budget triggers a warning. 100% triggers an escalation.

---

## Produce the Artifact

```markdown
## Cost Observability Audit — [Date]

### Tag coverage
| Tag key | % of spend tagged | Top untagged services |
|---------|------------------|----------------------|
| Environment | [%] | [list] |
| Team | [%] | [list] |
| Feature | [%] | [list] |

**Tag coverage gaps:** [services or resource types consistently missing tags]
**Enforcement gaps:** [IaC modules that do not enforce required tags]

### Anomaly detection
| Monitor | Scope | Threshold | Alert destination | Status |
|---------|-------|-----------|-------------------|--------|
| [name] | [account/service/tag] | $[amount] or [%] | [Slack channel] | [active/needs setup] |

### Dashboard inventory
| Dashboard | Tool | URL | Owner | Last reviewed |
|-----------|------|-----|-------|---------------|
| [name] | [tool] | [url] | [name] | [date] |

### Action items
- [ ] Tag [resource type] with Team and Feature tags
- [ ] Enforce [tag key] in [IaC module]
- [ ] Set up anomaly alert for [service]
- [ ] Create budget alert for [team] at $[amount]
```

---

## Pitfalls

**Pitfall 1: Tags applied manually, not enforced in IaC**

Manually applied tags drift. New resources are created without them. By the next quarter, tag coverage has fallen from 90% to 65%. Enforce tags in Terraform/CDK. Make untagged resources a CI failure.

**Pitfall 2: Anomaly alerts with thresholds too high or too low**

Too low ($5 threshold): constant false positives, alerts get ignored. Too high ($500 threshold): real anomalies run for days before triggering. Start at $20 or 30% deviation (whichever is smaller) and tune based on false-positive rate over the first month.

**Pitfall 3: Alerts that go to email only**

Email alerts for cost anomalies are read after the fact, not during working hours. Route to Slack. Route to the team that owns the cost, not to a generic infrastructure email.

**Pitfall 4: Dashboards that nobody checks**

A dashboard that exists but is never opened is not cost observability. Make cost dashboard review part of the weekly team meeting or on-call rotation. Cost observability is a human process, not just a technical one.

---

## Terms Used

- **Cost allocation tag**: An AWS tag that has been activated for use in Cost Explorer and billing reports, enabling cost filtering and grouping by that tag dimension.
- **Tag coverage**: The percentage of cloud spend that has a given tag applied, indicating what fraction of spend is attributable to an owner.
- **AWS Cost Anomaly Detection**: A native AWS service that uses ML to identify unusual spending patterns and send alerts.
- **Cost and Usage Report (CUR)**: AWS's most detailed billing export — per-resource, per-hour cost data written to S3. The source of truth for custom cost analysis.
- **Budget alert**: A notification triggered when spend exceeds a configured threshold. Separate from anomaly detection — budget alerts fire when absolute spend is high; anomaly alerts fire when spend changes unexpectedly.
- **Service Control Policy (SCP)**: An AWS Organizations policy that can deny API calls at the account level — including denying resource creation without required tags.
- **Infracost**: An open-source tool that integrates with Terraform to show cost estimates at PR time, before infrastructure changes are deployed.

---

## Going Deeper

**Tools:** AWS Cost Anomaly Detection, AWS Cost and Usage Report (CUR), Infracost, Datadog Cloud Cost Management, CloudHealth, Apptio Cloudability.

**Practice:** Set up one Cost Anomaly Detection monitor this week. Set the threshold at 30% deviation or $20, whichever is lower. Route to Slack. Watch for the first alert and practice the diagnostic workflow from L02.

**Bridge to L08 — Architectural Cost Tradeoffs:**

You now have the observability infrastructure to see cost as it happens. The next lesson goes back to the architectural level: how major design decisions — serverless vs. always-on, managed vs. self-hosted, synchronous vs. async — produce fundamentally different cost profiles at scale, and how to reason about those tradeoffs before you build.
