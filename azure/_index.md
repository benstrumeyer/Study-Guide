# Microsoft Azure

This guide is for a senior .NET engineer who already knows how to build and ship software and now needs to operate on an Azure estate — reading an existing subscription, standing up new resources responsibly, and reasoning about identity, networking, data, and cost the way a platform team does. It assumes solid C#/.NET fundamentals and general cloud literacy (you've used *some* public cloud before), but no prior Azure-specific experience.

What this guide deliberately does not cover: it is not an AWS-to-Azure Rosetta Stone (see the companion guides below if you want that framing), and it is not a certification cram sheet — there's no AZ-104/AZ-204 exam-objective mapping here. The goal is the judgment a senior engineer needs in week one on a real estate, not a passing score.

## Start here

- [Rubric](./rubric.md) — rate yourself against the ladder before you start, so you know which rungs to skim and which to slow down on.
- [Concepts](./concepts.md) — the route up: how the ten lessons connect and build on each other.
- [High-level lesson](./high-level-lesson.md) — the single-file mobile course, for when you want the whole ladder in one read on your phone.
- [Dictionary](./dictionary.md) — Azure's terms, acronyms, and renamed services (Entra ID, Flex Consumption, etc.) in one lookup table.
- [Tools](./tools.md) — az CLI, Azure PowerShell, Bicep, and the other tooling you'll actually run.
- [Debug](./debug.md) — what to check first when something's broken and you don't yet know the estate.

## The ladder

| Lesson | Tier | What you'll be able to do |
|---|---|---|
| [01 — The Resource Model and How You Touch Azure](./lessons/L01-resource-model-and-control-plane.md) | Beginner | Navigate the tenant/management group/subscription/resource group/resource hierarchy, understand ARM as the single control plane, and choose confidently between portal, az CLI, and PowerShell. |
| [02 — Identity Is the Foundation](./lessons/L02-entra-id-and-managed-identities.md) | Novice | Reason about Entra ID tenants, app registrations, service principals, RBAC scope inheritance, and use managed identities with `DefaultAzureCredential` instead of secrets. |
| [03 — Compute — The Menu, and How to Choose](./lessons/L03-compute-menu-and-how-to-choose.md) | Novice | Pick the right compute target for a .NET workload — App Service, Functions (Flex Consumption), Container Apps, AKS, or VMs/VMSS — and justify the choice. |
| [04 — Networking and Private Connectivity](./lessons/L04-networking-and-private-connectivity.md) | Intermediate | Design VNets, subnets, and NSGs; choose Private Endpoints over service endpoints; and pick the right front door among Load Balancer, Application Gateway, and Front Door. |
| [05 — Data and Storage](./lessons/L05-data-and-storage.md) | Intermediate | Navigate Storage Accounts, choose across the Azure SQL family, and place Cosmos DB, Redis, and the ADF/Synapse/Fabric analytics stack correctly. |
| [06 — Infrastructure as Code and Deployment](./lessons/L06-iac-and-deployment.md) | Intermediate | Author infrastructure in Bicep, understand Terraform's AzureRM provider, and wire CI/CD with workload identity federation instead of stored secrets. |
| [07 — Observability — Azure Monitor, Application Insights, and KQL](./lessons/L07-observability-and-kql.md) | Advanced | Write real KQL queries, distinguish metrics/logs/traces, and set up alerting and distributed tracing across .NET services. |
| [08 — Security and Governance in a Regulated Shop](./lessons/L08-security-and-governance.md) | Advanced | Apply Key Vault patterns in .NET, write Azure Policy assignments, and place workloads correctly within a Cloud Adoption Framework landing-zone topology. |
| [09 — Reliability, Scale, and Cost](./lessons/L09-reliability-scale-and-cost.md) | Expert | Reason about composed SLAs, design DR against real RTO/RPO targets, and read an Azure bill by tag to find the actual cost drivers. |
| [10 — Architect Judgment on an Unfamiliar Estate](./lessons/L10-architect-judgment.md) | Master | Apply the Well-Architected Framework's five pillars as a live tradeoff instrument and be immediately useful on a migration engagement in week one. |

## Companion guides

- [AWS](../aws/_index.md) — the sibling cloud ladder; read alongside this one if you're translating concepts across providers rather than learning Azure cold.
- [Cloud-Native Architecture](../cloud-native-architecture/_index.md) — the provider-agnostic architectural patterns this guide's compute and networking rungs are instances of.
- [Cloud Design Patterns](../cloud-design-patterns/_index.md) — the reusable patterns (retry, circuit breaker, competing consumers) that show up inside the reliability and compute lessons here.
- [Terraform](../terraform/_index.md) — go deeper on the AzureRM provider mechanics only touched on in Lesson 06.
- [C#/.NET](../csharp-dotnet/_index.md) — the language and runtime this whole guide assumes as the workload being deployed.
- [SQL Server](../sql-server/_index.md) — the engine underneath Azure SQL Database and Managed Instance, for query and schema depth Lesson 05 doesn't cover.
- [OpenTelemetry](../opentelemetry/_index.md) — the vendor-neutral tracing model underneath Application Insights' distributed tracing in Lesson 07.
- [Secrets Management](../secrets-management/_index.md) — broader secrets-handling practice beyond the Key Vault specifics in Lesson 08.
- [Cloud Cost / FinOps](../cloud-cost-finops/_index.md) — the general cost-discipline practice that Lesson 09's Azure-specific billing mechanics plug into.
