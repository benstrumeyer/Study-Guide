# Cloud Cost & FinOps — Dictionary

Every important term used across the ten lessons of this guide, defined in plain English and arranged alphabetically.

---

- **Anomaly detection (cost)**: An automated system that identifies when cloud spend deviates unexpectedly from historical patterns — a sudden spike, an unusual service appearing, or a cost trend that breaks from the baseline. AWS Cost Anomaly Detection and GCP Cost Anomaly Alerts are native options; custom rules in monitoring platforms also work. Anomaly detection is the difference between learning about a cost problem in real time and learning about it when the monthly bill arrives.

- **Autoscaling**: Automatically adjusting the number of compute instances (or Lambda concurrency, or container replicas) based on current load. Autoscaling lets you provision for average load rather than peak load, paying for headroom only when traffic demands it. The cost benefit is real only if your baseline capacity is set correctly — autoscaling on top of a massively over-provisioned baseline still wastes money.

- **Availability Zone (AZ) data transfer**: Data transferred between Availability Zones within the same region incurs a charge (typically $0.01/GB each direction on AWS). AZ data transfer is one of the most commonly overlooked cost drivers in multi-AZ architectures. Services that replicate heavily across AZs — Redis clusters, Kafka clusters, ECS services with multiple replicas — pay this tax on every byte they synchronize.

- **Budget alert**: A configured threshold on monthly or daily cloud spend that triggers a notification (email, Slack, PagerDuty) when actual or forecasted spend crosses it. Budget alerts are the minimum viable cost observability tool — they do not tell you why spend is high, but they tell you something is wrong faster than waiting for the bill.

- **CDN (Content Delivery Network)**: A geographically distributed network of edge servers that cache and serve content close to end users. CDNs reduce origin egress costs (because content is served from the edge rather than from your origin servers), reduce latency, and shift traffic from expensive cloud egress to cheaper CDN pricing. CloudFront, Cloudflare, and Fastly are the major options.

- **Capacity reservation**: Reserving a specific instance type in a specific Availability Zone without committing to a term. Capacity reservations guarantee availability but do not provide a discount — they are used for mission-critical workloads where you need the assurance of capacity, not savings.

- **Committed use discount (CUD)**: GCP's equivalent of AWS Reserved Instances. A one- or three-year commitment to a specific amount of vCPU and memory in a region, in exchange for a 20–57% discount over on-demand pricing. Like RIs, CUDs are appropriate for stable baseline workloads.

- **Cold storage**: Storage classes designed for data that is accessed rarely — S3 Glacier, S3 Glacier Deep Archive, GCP Archive. Cold storage is dramatically cheaper per GB than standard tiers but has retrieval costs (per GB and per request) and latency (minutes to hours). Appropriate for compliance archives, backups, and historical data you may never need.

- **Cost allocation**: Distributing cloud costs to the business unit, team, feature, or product that caused them. Cost allocation requires tagging (or account/project structure) and is the mechanism that makes cost accountability possible. Without allocation, cloud spend is a single opaque number; with allocation, each team owns its portion of the bill.

- **Cost anomaly**: An unexpected deviation in cloud spend from historical baseline — a service that suddenly spikes, a new resource that appears, a usage dimension that grows faster than traffic. Anomalies have causes: a bad deployment, a traffic event, a misconfigured autoscaler, a forgotten test environment left running.

- **Cost center**: An organizational unit — team, product, department — that is used to allocate costs for accounting and budgeting purposes. In cloud cost management, cost centers map to tagging hierarchies or cloud account structures.

- **Cost Explorer**: AWS's built-in tool for visualizing and analyzing spend. Supports filtering by service, region, tag, account, and usage type; shows historical trends; produces forecasts. Cost Explorer is the starting point for any cost investigation on AWS.

- **Cost model**: A spreadsheet or document that estimates the expected cost of an architecture or feature before it is built, by multiplying usage forecasts by unit prices. A cost model captures the dominant cost driver, a base-case estimate, and a scaled estimate (e.g., at 10× current traffic). It belongs in every design document for non-trivial features.

- **Cost per unit**: The total cost of a system divided by the number of units of value it delivers — cost per study completed, cost per active user per month, cost per GB processed. Cost per unit is the unit economics metric that connects engineering spend to business margin.

- **Data transfer out (egress)**: Bytes transferred from a cloud region to the internet or to another region. Egress pricing is one of the most significant and most underestimated cost drivers in cloud architectures. Ingress (data coming in) is usually free. Egress is charged per GB and does not have volume discounts on most providers until very high tiers. See also: egress.

- **DynamoDB on-demand vs. provisioned**: DynamoDB offers two capacity modes. On-demand charges per read/write request unit — simple, no planning required, but expensive at high and predictable throughput. Provisioned charges for reserved read/write capacity units per second — cheaper at steady, predictable load but wastes money if underutilized. Switching modes is a common optimization.

- **EBS (Elastic Block Store)**: AWS's block storage service, used as the disk for EC2 instances and RDS. EBS volumes cost money even when the attached instance is stopped. Volume type (gp2, gp3, io1, io2) determines both price and performance. gp3 is almost always preferable to gp2 — same base performance, lower cost, with explicit throughput/IOPS configuration.

- **Egress**: Data leaving a cloud region to the public internet or to a different region. AWS charges egress out to the internet at $0.09/GB for the first 10 TB/month in us-east-1 (2024 pricing; check current rates). Intra-region AZ transfer is charged at $0.01/GB each direction. Egress costs are proportional to response payload size × request volume, and to any data pipeline that exports from cloud to on-premises or cross-region.

- **Fargate**: AWS's serverless compute engine for containers. You pay per vCPU-second and GB-second of memory used by your container tasks, with no EC2 instances to manage. Fargate pricing is higher per unit than equivalent EC2, but eliminates instance management overhead and provisions exactly the resources your task requests. Cost-efficient for variable, unpredictable workloads; potentially more expensive than EC2 for steady, predictable baseline load.

- **FinOps**: Financial Operations — the practice of bringing financial accountability to cloud spending by creating a shared responsibility model where engineering, finance, and business teams collaborate on cost visibility, optimization, and decision-making. FinOps is not about cutting costs; it is about making cost-conscious decisions and ensuring spend is proportional to value delivered.

- **Free tier**: Cloud providers offer a free tier for many services — AWS Free Tier includes 750 hours/month of t2.micro EC2, 5 GB of S3, 1 million Lambda invocations/month, etc. Free tiers are useful for development and learning but expire after 12 months (for some services) and do not apply to production-scale usage. Relying on free tier calculations for production cost estimates is a common mistake.

- **Graviton**: AWS's ARM-based processor family (Graviton2, Graviton3). Graviton instances offer approximately 20% better price-performance than equivalent Intel/AMD x86 instances for most workloads. Most modern application code (Go, Node.js, Python, Java) runs on Graviton without modification. Switching from x86 to Graviton is one of the highest-ROI compute optimizations available on AWS.

- **Idle resource**: A cloud resource that is provisioned and being charged but not doing useful work — a stopped EC2 instance still paying for its EBS volume, an RDS instance running a dev database that nobody is using, an Elastic IP not attached to a running instance. Idle resource cleanup is one of the fastest ways to reduce a bill because it removes waste entirely rather than optimizing it.

- **Instance type**: The size and class of a virtual machine — e.g., AWS t3.medium (2 vCPU, 4 GB RAM), m6i.xlarge (4 vCPU, 16 GB RAM), r6i.2xlarge (8 vCPU, 64 GB RAM). Instance types are organized into families (T for burstable, M for general purpose, C for compute-optimized, R for memory-optimized) and generations (3, 4, 5, 6, 7). Newer generations offer better price-performance; staying on older generations is a common source of unnecessary cost.

- **Lambda cold start**: The latency added to a Lambda invocation when a new container is initialized. Cold starts are not a direct cost line item, but they affect architecture — keeping Lambdas warm via scheduled pings adds invocation cost, and over-provisioned memory (to reduce cold start duration) adds per-invocation cost.

- **Lifecycle policy**: A rule that automatically transitions storage objects between tiers or deletes them after a defined period. S3 lifecycle policies can move objects from Standard to Infrequent Access after 30 days, to Glacier after 90 days, and delete them after 365 days. Lifecycle policies on S3 buckets are one of the simplest and highest-leverage storage optimizations.

- **Managed service**: A cloud provider service that abstracts away the operational complexity of running the underlying software — RDS instead of self-hosted Postgres, ElastiCache instead of self-hosted Redis, SQS instead of self-hosted RabbitMQ. Managed services trade per-unit cost (which is higher than equivalent EC2) for operational cost (engineering time, on-call burden). See also: TCO.

- **NAT Gateway**: AWS's managed service for giving private subnet resources outbound internet access. NAT Gateway charges per hour ($0.045/hr in us-east-1) plus per GB of data processed ($0.045/GB). At high data volumes, NAT Gateway cost can be significant — a service that processes 100 TB/month through a NAT Gateway pays $4,500/month in data processing fees alone. VPC endpoints for AWS services eliminate NAT Gateway data processing costs for traffic to those services.

- **On-demand pricing**: The list price for cloud resources with no commitment — pay for what you use, by the hour or second, with no long-term obligation. On-demand is the most flexible and most expensive pricing model. It is the baseline against which all discounts (Reserved Instances, Savings Plans, Spot) are measured.

- **Reserved Instance (RI)**: A commitment to use a specific instance type in a specific region (and optionally AZ) for one or three years, in exchange for a 30–60% discount over on-demand. RIs are appropriate for stable, predictable baseline compute that you know you will run regardless. Unused RIs waste money; over-purchasing is a common mistake. Convertible RIs allow instance type changes but offer a smaller discount.

- **Rightsizing**: Matching the instance type or resource allocation to actual utilization. A workload that uses 15% of a CPU on an m5.2xlarge is a candidate for an m5.large (4× smaller, 4× cheaper). AWS Compute Optimizer and GCP Recommender provide automated rightsizing recommendations based on observed utilization. Rightsizing is typically the first optimization step because it has the fastest payback with the lowest risk.

- **S3 Intelligent-Tiering**: An S3 storage class that automatically moves objects between access tiers (Frequent Access, Infrequent Access, Archive Instant Access) based on observed access patterns, with no retrieval fees. Appropriate for data with unknown or changing access patterns. Has a small per-object monitoring fee; not cost-effective for very small objects or very large numbers of tiny objects.

- **Savings Plan**: AWS's flexible commitment-based discount model. Compute Savings Plans apply a discount to any EC2, Lambda, or Fargate usage regardless of instance family, region, or OS, in exchange for a committed dollar-per-hour spend for one or three years. More flexible than Reserved Instances but slightly smaller discount. EC2 Instance Savings Plans are less flexible but offer a larger discount.

- **Spot Instance / Preemptible VM**: Cloud compute capacity that is available at up to 90% discount compared to on-demand, in exchange for the provider being able to reclaim the capacity with short notice (2 minutes on AWS, 30 seconds on GCP). Appropriate for fault-tolerant batch workloads, ML training, CI/CD runners, and dev/test environments. Not appropriate for production services that cannot tolerate interruption without special design.

- **Tag**: A key-value label attached to a cloud resource (e.g., `Environment: prod`, `Team: platform`, `Feature: survey-engine`). Tags are the foundational mechanism for cost allocation — without them, the bill cannot be decomposed by owner. Tags are most effective when enforced in IaC (Terraform, CDK) rather than applied manually.

- **TCO (Total Cost of Ownership)**: The full cost of an option over its lifetime, including not just direct spend but engineering time to build, ongoing maintenance, on-call burden, incident response, and migration costs. TCO analysis is what makes build-vs-buy decisions honest — the managed service that looks expensive at sticker price is often cheaper in TCO when engineering hours are priced at their true cost.

- **Unit economics**: The revenue and cost associated with a single unit of the business — a customer, a transaction, a study, a request. In FinOps, unit economics means expressing cloud cost in terms of the value unit the product delivers: cost per completed study, cost per active user per month, cost per GB processed. Unit economics is the translation layer between engineering spend and business viability.

- **VPC Endpoint**: An AWS networking construct that allows traffic from your VPC to an AWS service (S3, DynamoDB, Secrets Manager, etc.) to travel over the AWS private network rather than the public internet. VPC endpoints eliminate NAT Gateway data processing charges for that traffic and, for some services, eliminate egress charges entirely. Deploying VPC endpoints for the services you call most is a high-ROI, low-risk optimization.

- **Waste**: Cloud resources that are provisioned but delivering no value — idle instances, unattached EBS volumes, unused Elastic IPs, forgotten test environments, stale snapshots, empty load balancers. Waste removal is distinct from optimization: you are eliminating spend entirely, not reducing unit cost. It is almost always the first optimization to perform because it has zero architectural tradeoff.
