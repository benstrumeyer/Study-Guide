# L05 — Build-vs-Buy Economics

> **The full accounting**: the managed service sticker price and the self-hosted EC2 cost are both wrong inputs to the decision — total cost of ownership, including engineering time, is the correct one.

**Tier:** Intermediate · **Lesson handle:** A TCO comparison of one managed service your team uses versus a self-hosted equivalent.

---

## Intuition

A panel platform team is paying $800/month for a managed search service (Elasticsearch on AWS Elastic Service) to power their panelist search and filtering. Someone on the team suggests self-hosting OpenSearch on a couple of EC2 instances to save money. The EC2 instances would cost $120/month. The argument: "we'd save $680/month, $8,160/year."

The argument is wrong, but not because the math is wrong. It is wrong because it is comparing the managed service's cloud cost against only the EC2 cost of a self-hosted equivalent. It is missing:

- Engineering time to set up the self-hosted cluster: 3–5 days
- Engineering time to handle version upgrades: 2 days/year
- Engineering time when the cluster has a problem: average 4 hours/incident, 2 incidents/year
- On-call burden: 1 additional service in the on-call rotation
- The time cost of the migration from managed to self-hosted

At $100/hour fully-loaded engineering cost (salary + benefits + overhead), the setup cost is $3,000–5,000. Annual maintenance adds 2 days + 8 hours = roughly $2,800/year. The first year TCO of self-hosting: $1,440 (EC2) + $4,000 (setup amortized) + $2,800 (maintenance) = $8,240 — compared to $9,600 for the managed service.

The first-year savings: $1,360. Annual savings in subsequent years: $3,360. After two years, the self-hosted option is ahead by $4,720. Whether that is worth the disruption depends on team size, growth trajectory, and engineering bandwidth — but now the team is working from the right numbers.

Build-vs-buy is not always a clear win for buy. The point is to do the full accounting.

---

## What's Actually Happening

### The TCO equation

Total Cost of Ownership for any infrastructure option:

```
TCO = cloud_cost + (engineering_hours × fully_loaded_hourly_rate)
```

For a managed service (buy):
- Cloud cost: vendor pricing (per unit, per month, per seat)
- Engineering cost: setup time, integration time, configuration maintenance, troubleshooting vendor-specific issues

For a self-hosted equivalent (build):
- Cloud cost: EC2/ECS/GKE compute + EBS/EFS storage + egress + backup storage
- Engineering cost: initial build, ongoing maintenance, version upgrades, on-call response, incident resolution, capacity planning, disaster recovery

The critical insight: the engineering cost of self-hosted infrastructure is almost always underestimated, and the engineering cost of managed services is almost always overestimated. Engineers are optimistic about their ability to set something up and maintain it, and they forget that the maintenance burden is perpetual — it does not end after setup.

### The domains where managed usually wins

Some infrastructure categories are almost always worth buying at startup and early-growth scale:

**Authentication and identity**: Auth0, Cognito, Clerk. Building auth correctly — password hashing, session management, MFA, OAuth flows, token rotation, account recovery, bot protection — is months of engineering work and a perpetual security surface. The risk-adjusted TCO of self-built auth is enormous. This is the clearest build-vs-buy case: always buy.

**Email delivery**: SendGrid, Postmark, SES. Deliverability is a specialized domain involving IP reputation, SPF/DKIM/DMARC configuration, bounce handling, and ISP feedback loops. Building a deliverable email sender from scratch is a multi-week project with ongoing maintenance. SES is cheap and handles the deliverability infrastructure; specialized providers like Postmark are worth the premium for transactional email.

**CDN**: CloudFront, Cloudflare. The value of a CDN is the global edge network — not the software, which is available as open source. You cannot build this; you can only buy it. At any meaningful scale, a CDN pays for itself in egress savings.

**SSL/TLS certificates**: AWS Certificate Manager is free. The alternative is buying, deploying, and rotating certificates manually. Always buy.

**DNS**: Route 53, Cloudflare DNS. Infrastructure DNS is cheap and operationally trivial. The complexity is in the configuration, not the service itself. Always buy.

### The domains where build often wins at scale

Other categories have a scale at which self-hosting makes economic sense:

**Message queues**: SQS and SNS are cheap at low volume and become expensive at high volume. At 1 billion SQS messages/month, you are paying $400/month. A self-hosted RabbitMQ or Kafka cluster on appropriately sized EC2 instances handles that volume for $200–400/month in compute, plus operational overhead. The crossover point depends on your team's operational maturity and the cost of engineering time.

**Caches**: ElastiCache (Redis managed) charges $0.02–$0.30/hr depending on instance type. A self-hosted Redis instance on EC2 is cheaper per compute unit, but you manage replication, failover, and upgrades. At the scale where a dedicated platform team exists, self-hosted caches often make sense. At early stages, ElastiCache is almost always the right answer.

**Search**: Managed Elasticsearch/OpenSearch is expensive per data volume. At large data volumes and high query rates, self-hosting on correctly-sized EC2 instances with automated snapshot backups can be significantly cheaper — if you have the operational maturity to run it reliably.

**Relational databases**: RDS (managed Postgres, MySQL) is more expensive per compute unit than EC2 with self-installed Postgres, but it provides automated backups, read replica management, Multi-AZ failover, and minor version upgrades. For most teams below 20 engineers, RDS is the right answer. Above that, evaluating self-hosted Postgres on well-sized EC2 or Aurora PostgreSQL (which is closer to managed with less overhead) makes sense.

### The hidden costs of self-building

**On-call burden**: every self-hosted service is a service your on-call engineer must respond to at 3 AM. At two engineers, adding one more self-hosted service meaningfully increases alert noise and cognitive load. At ten engineers with a dedicated platform team, the marginal cost is lower.

**Version upgrades**: open source software releases new versions. Security patches must be applied. Major version upgrades require testing. For a managed service, this is the vendor's responsibility. For self-hosted, it is yours — perpetually.

**Disaster recovery**: managed services typically have built-in backup and recovery. Self-hosted requires you to design, implement, test, and maintain DR. A DR system that has never been tested is not a DR system; it is a DR hypothesis.

**Opportunity cost**: every engineering day spent maintaining infrastructure is a day not spent on product. At the founding stage, this is often the dominant factor. Infrastructure maintenance has a direct opportunity cost measured in features not shipped.

### When managed services become the wrong answer

Managed services are not always the right answer at any scale. They can become wrong when:

**Vendor lock-in is too severe**: some managed services expose APIs or data formats that are difficult to migrate away from. If the vendor changes pricing, gets acquired, or shuts down, migration becomes expensive. Evaluate the migration cost as part of the TCO.

**The usage pattern is too irregular**: some managed services have pricing that is optimized for steady, predictable load and penalize bursty or seasonal workloads. DynamoDB provisioned capacity underutilized during off-peak hours is wasted spend. If your load pattern is highly irregular, on-demand pricing modes or self-hosted options that idle cheaply may be better.

**You have built operational maturity**: a mature platform team that runs Kubernetes, has a robust on-call process, and has SRE practices in place can self-host infrastructure more cheaply and more reliably than a team without that investment. The decision is not static; it should be revisited as the team grows.

### Applying this at the panel-company context

For a panel research platform handling PII and running verified panelist data:

- **Auth**: always buy. Auth0 or Cognito. The PII sensitivity makes any auth bug a compliance event. The managed service's security team is an asset.
- **Database**: RDS Aurora PostgreSQL until you have a platform team. The automated backup and failover is worth the premium over raw EC2 Postgres when the data is PII.
- **Queue**: SQS until you hit 500 million+ messages/month. Below that, managed is cheaper than the engineering time to run Kafka.
- **Search**: Managed OpenSearch until you hit 1 TB of indexed data and high query rates. Above that, evaluate self-hosting.
- **Email**: SES for transactional email. The deliverability infrastructure is not buildable.
- **Secrets management**: Secrets Manager. The alternative — storing secrets in environment variables or a config file — is not a cost optimization, it is a security regression.

---

## The Workflow (copy this)

Build-vs-buy TCO analysis:

1. **Define the managed service**: name, current monthly cost, usage tier.
2. **Define the self-hosted equivalent**: what software, what infrastructure, what EC2 type and count.
3. **Estimate self-hosted cloud cost**: compute + storage + egress + backup. Use the cost modeling workflow from L04.
4. **Estimate engineering hours for self-hosted**:
   - Initial setup (one-time)
   - Monthly maintenance (per month, ongoing)
   - Version upgrades (per year)
   - Incident response (hours/incident × incidents/year)
5. **Multiply engineering hours by fully-loaded hourly rate** (typically $80–$150/hr for a software engineer).
6. **Calculate annual TCO for both options**.
7. **Calculate breakeven**: at what annual usage volume does the self-hosted option become cheaper?
8. **Add qualitative factors**: on-call burden, migration risk, vendor lock-in, operational maturity requirement.
9. **Write the decision record**: what you chose, why, and at what scale you would revisit.

---

## Produce the Artifact

```markdown
## Build-vs-Buy TCO — [Service Name]

**Date:** [date]  **Decision owner:** [name]

### Option A: Managed service
**Service:** [name and tier]
**Current monthly cloud cost:** $[amount]
**Annual cloud cost:** $[amount]
**Setup engineering (one-time):** [hours] × $[rate] = $[cost]
**Annual maintenance (ongoing):** [hours/year] × $[rate] = $[cost/year]
**Year 1 TCO:** $[cloud] + $[setup] + $[maintenance] = $[total]
**Year 2+ TCO:** $[cloud/year] + $[maintenance/year] = $[total/year]

### Option B: Self-hosted
**Software:** [name and version]
**Infrastructure:** [EC2 type, count, storage]
**Monthly cloud cost:** $[amount]
**Annual cloud cost:** $[amount]
**Setup engineering (one-time):** [hours] × $[rate] = $[cost]
**Annual maintenance (ongoing):** [hours/year] × $[rate] = $[cost/year]
**Year 1 TCO:** $[cloud] + $[setup] + $[maintenance] = $[total]
**Year 2+ TCO:** $[cloud/year] + $[maintenance/year] = $[total/year]

### Comparison
| | Year 1 | Year 2 | Year 3 |
|--|--------|--------|--------|
| Managed | $[amount] | $[amount] | $[amount] |
| Self-hosted | $[amount] | $[amount] | $[amount] |

**Breakeven year:** [year N or "never within 3 years"]

### Qualitative factors
- [on-call burden, migration risk, lock-in, operational maturity]

### Decision
**Choice:** [managed / self-hosted]
**Rationale:** [2-3 sentences]
**Revisit when:** [scale trigger or date]
```

---

## Pitfalls

**Pitfall 1: Comparing managed service price to EC2 cost only**

The tell: the analysis says "EC2 would cost $120/month vs $800/month for the managed service, so we should self-host." Engineering time does not appear in the comparison.

Fix: TCO always includes both cloud cost and engineering time. If you cannot estimate the engineering time, ask the person who would do the work.

---

**Pitfall 2: Underestimating maintenance burden**

The tell: the setup estimate is 3 days (accurate). The ongoing maintenance estimate is "minimal" (wildly inaccurate). The model shows self-hosting winning by year 2. The reality: a production issue in month 4 costs 2 days of engineering time to diagnose, and a major version upgrade in month 8 costs 3 more days.

Fix: use historical data if you have it — how many hours has your team spent on similar self-hosted infrastructure in the past year? If you do not have data, use the rule of thumb: self-hosted infrastructure costs 2–4 engineering days/year in maintenance for simple services (Redis cache), 5–10 days/year for complex services (Kafka, Elasticsearch).

---

**Pitfall 3: Ignoring the opportunity cost frame**

The tell: the TCO analysis correctly shows self-hosting saves $3,000/year. The team has two engineers and a product roadmap that is already slipping. The analysis does not account for what those 10 engineering days/year could ship instead.

Fix: add a line to every TCO analysis: "10 engineering days/year spent on maintenance is 10 engineering days/year not spent on [product features]." At the founding stage, this is often the decisive factor.

---

**Pitfall 4: Making the decision once and never revisiting**

The tell: the team decided to use the managed service at 10,000 users. They now have 500,000 users and the managed service bill is $8,000/month. The self-hosted option would cost $1,500/month in compute plus 15 engineering days/year. The decision to revisit was never built into the original record.

Fix: every build-vs-buy decision record should include a "revisit when" trigger — a scale threshold or a date.

---

## Terms Used

- **TCO (Total Cost of Ownership)**: The full cost of an option over its lifetime, including direct cloud spend and engineering time to build, operate, and maintain.
- **Fully-loaded cost**: The total cost of an engineer's time including salary, benefits, overhead, and opportunity cost. Typically $80–$150/hour for a US-based software engineer depending on seniority and location.
- **Operational maturity**: The team's capability and process for reliably running, monitoring, upgrading, and recovering infrastructure — determined by team size, SRE practices, tooling, and experience.
- **Vendor lock-in**: The degree to which switching away from a vendor or managed service would require significant engineering effort, data migration, or API compatibility work.
- **Opportunity cost**: The value of what you would have done instead with the same resources. In engineering, the opportunity cost of infrastructure maintenance is product features not shipped.
- **Breakeven**: The point at which the cumulative cost of two options becomes equal. Before the breakeven, one option is ahead; after it, the other is.

---

## Going Deeper

**Think through**: pick the two most expensive managed services your team uses. Write a back-of-envelope TCO for self-hosting each. Does the math favor switching? Are you at the scale and operational maturity where that switch makes sense?

**Bridge to L06 — Optimization:**

You can now model costs before building and evaluate the total economics of build vs. buy. The next lesson covers what to do after the architecture is built: the principal levers for reducing cloud spend — rightsizing, autoscaling, reserved instances, spot, and storage tiering. These are the operational optimizations that apply to any architecture once it is running.
