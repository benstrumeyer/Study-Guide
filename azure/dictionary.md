# Microsoft Azure — Dictionary

Azure is a vocabulary problem as much as a technology problem, and it renames things constantly. This file is the lookup table for every term used across [concepts.md](./concepts.md), [tools.md](./tools.md), [debug.md](./debug.md), [high-level-lesson.md](./high-level-lesson.md), and the lesson spine in the lesson files. Where a term is a rename, both names are given, current name first. Where a genuinely close AWS equivalent exists, it's named once in a short parenthetical — Azure is the subject here, not a comparison table. Groups are ordered roughly by the lesson spine; terms are alphabetical within each group.

## Resource model & control plane

### ARM (Azure Resource Manager)
The single API and control plane that every tool — Portal, az CLI, PowerShell, Bicep, Terraform's AzureRM provider, SDKs — ultimately calls through to create, update, or delete anything in Azure. It is not a product you configure; it's the layer that enforces RBAC, applies policy, records activity logs, and turns a deployment template into real resources. The thing people get wrong: they think the Portal and CLI are different systems with different capabilities, when really they're different clients hitting the identical ARM API, so anything doable in one is doable in the other (closest AWS analogue: the CloudFormation/resource-control-plane layer behind the AWS Console and CLI).

### ARM Template
A JSON document that declaratively describes one or more resources for ARM to create. It's the original, lowest-level IaC format in Azure — still fully supported, still what everything else (including Bicep) compiles down to — but Microsoft's own tooling investment has moved to Bicep as the authoring layer. The mistake is hand-writing new ARM JSON in 2026; you'd author in Bicep and let it generate the JSON.

### Az CLI
The cross-platform command-line tool (`az ...`) for talking to ARM — imperative, scriptable, the natural fit for CI/CD pipelines and quick one-off commands. It is not a separate control surface from the Portal; it's a REST client. Command groups roughly mirror the resource hierarchy (`az group create`, `az webapp create`, `az sql db create`).

### Azure Portal
The web GUI for ARM. Excellent for exploration, one-off inspection, and learning a service's shape, but not something you should be building repeatable infrastructure through — anything clicked in the Portal should ideally be captured in Bicep/Terraform afterward, or it becomes invisible, undocumented drift.

### Azure PowerShell
The PowerShell module (`Az.*` cmdlets, e.g. `New-AzResourceGroup`) that does the same job as az CLI against the same ARM API, favored in shops already living in PowerShell (common in .NET/Windows-heavy enterprises). Functionally interchangeable with az CLI; pick one per team for consistency rather than mixing both in the same pipeline.

### Control Plane vs Data Plane
The control plane is "manage the resource" (create/delete/resize a storage account, spin up a VM) and always goes through ARM with RBAC authorization. The data plane is "use the resource" (read a blob, run a SQL query, send a queue message) and often has its own, separate authorization model (SAS tokens, connection strings, or — increasingly — Entra ID data-plane RBAC). The trap: granting someone an RBAC role on a resource does not automatically mean they can touch its data — Storage Blob Data Contributor is a data-plane role that's separate from Contributor, which is control-plane only.

### Management Group
A pure governance container that sits above subscriptions in the hierarchy, used to apply Azure Policy and RBAC to many subscriptions at once by inheritance. Every tenant has exactly one root management group. The one thing people get wrong: management groups cannot hold resources directly — they only exist to group subscriptions for policy/RBAC purposes (no clean AWS analogue; closer to an AWS Organizations OU, but OUs can't hold resources either).

### Region
A geographic area containing one or more datacenters (e.g., East US, West Europe) where you deploy resources; most Azure services are region-scoped, meaning a VM in East US and a VM in West Europe are two independent deployments with no implicit connectivity. Picking regions affects latency, data-residency compliance, and — critically for reliability design — what "region pair" and disaster-recovery story you get (see Region Pair below).

### Resource
The atomic, billable thing ARM manages — a VM, a storage account, a SQL database, a Key Vault. Every resource has a resource ID (a full path like `/subscriptions/.../resourceGroups/.../providers/Microsoft.Storage/storageAccounts/...`), lives in exactly one resource group, and is owned by exactly one resource provider.

### Resource Group
A logical container that groups resources sharing a lifecycle — typically "everything for this app in this environment" — and is the unit at which you most commonly apply RBAC, tags, and delete-everything-at-once cleanup. The mistake: treating resource groups as environment or team boundaries when they're really lifecycle boundaries; a resource group holding a VM and its NIC and disk makes sense because deleting the group should delete all three together (no clean AWS analogue; closest is a tag-scoped CloudFormation stack, but a resource group is a real container, not just a stack's provenance tag).

### Resource Provider
The service-specific backend that implements a namespace of resource types — `Microsoft.Compute` for VMs, `Microsoft.Storage` for storage accounts, `Microsoft.Sql` for SQL databases. A subscription must have a resource provider registered before it can create resources of that type, which is the actual cause behind a surprisingly common error ("NoRegisteredProviderFound") when using a brand-new service in an old subscription.

### Subscription
The billing and quota boundary, and the level at which Azure RBAC and Azure Policy are most commonly scoped in a real org. One subscription can hold many resource groups; a tenant can (and in a real enterprise, does) hold many subscriptions, often split by environment (dev/test/prod) or business unit (closest AWS analogue: an AWS account — subscription is Azure's account-equivalent isolation boundary, not a SaaS-style subscription).

### Tag
A key/value pair attached to a resource or resource group for cost allocation, ownership, and policy filtering (e.g., `env:prod`, `costCenter:1234`). Tags are the primary mechanism for reading a bill by team/project since resource groups alone often mix concerns; the discipline that gets skipped is enforcing tag presence via Azure Policy so cost reports don't silently miss untagged resources.

### Tenant
The Entra ID directory that is the outermost identity boundary — one tenant can contain many subscriptions, and a subscription always trusts exactly one tenant for identity. Don't confuse this with "tenant" in the multi-tenant SaaS sense; here it specifically means an Entra ID directory instance (see Microsoft Entra ID below).

## Identity

### App Registration
The Entra ID object representing an application that needs to authenticate — it defines the app's identity (client ID), redirect URIs, requested API permissions, and credentials (client secret or certificate). Registering an app doesn't grant it access to anything by itself; a separate RBAC role assignment or API permission grant is what actually authorizes it. Commonly confused with the service principal it creates (see below) — the app registration is the global definition, the service principal is the local, tenant-specific identity that's actually granted access.

### Conditional Access
An Entra ID feature that applies sign-in policies based on conditions — require MFA from unfamiliar locations, block legacy authentication, require a compliant device — evaluated at every sign-in. It's a governance/compliance-posture tool a regulated shop (like Wealth Management) leans on heavily; as a developer you mostly encounter it when it blocks a service principal's non-interactive sign-in and you have to carve out an exception or switch to a supported auth flow.

### DefaultAzureCredential
The standard .NET (and other SDK) credential class from `Azure.Identity` that tries a chain of credential sources in order — environment variables, managed identity, Visual Studio/CLI login, and more — so the same code authenticates locally (via your `az login` session) and in Azure (via managed identity) without branching logic. The nuance: it's convenient for dev-to-prod parity, but in production some teams pin directly to `ManagedIdentityCredential` to avoid the overhead and fallback ambiguity of the full probing chain.

### Directory
Another name for the Entra ID tenant when talking about the identity store itself rather than the billing/subscription hierarchy — "directory" emphasizes users, groups, and app registrations; "tenant" emphasizes the trust boundary. In practice the terms are used interchangeably in docs and the Portal.

### Entra ID Governance
A separate product under the Microsoft Entra umbrella (not a synonym for Entra ID itself) covering access reviews, entitlement management, and lifecycle workflows for who has access to what and for how long. Relevant to a regulated Wealth Management shop's audit story, but distinct from the core Entra ID directory/authentication product.

### Microsoft Entra ID (formerly Azure Active Directory)
Azure's identity platform — the directory of users, groups, and application identities, and the issuer of the tokens that authenticate almost everything else in Azure. The 2023 rename is branding only; APIs, existing configs, and functionality are unchanged, but saying "Azure AD" in 2026 reads as dated. "Microsoft Entra" is the broader umbrella brand (Entra ID, Entra ID Governance, Entra Private Access, etc.) — Entra ID is one product under that umbrella, not a synonym for the whole family (closest AWS analogue: IAM plus a slice of AWS Organizations, though Entra ID is a full multi-tenant directory service in a way IAM alone is not).

### Managed Identity (system-assigned)
An identity automatically created and tied to the lifecycle of a single Azure resource (a Web App, a VM) — when the resource is deleted, the identity is deleted with it. Used so an app can authenticate to Key Vault, SQL, or Storage without any credential ever appearing in config or code. The trap: because it's 1:1 with the resource, you can't share it across resources or pre-provision permissions before the resource exists.

### Managed Identity (user-assigned)
A standalone identity resource created independently of any single resource and then attached to one or more resources (e.g., the same identity shared by several Function Apps). Preferred when multiple resources need identical permissions, or when you need the identity to outlive any one resource's lifecycle.

### RBAC (Azure Role-Based Access Control)
The authorization model that decides who can do what at a given scope, by assigning a role (a named bundle of permissions) to a security principal (user, group, service principal, or managed identity) at a scope (management group, subscription, resource group, or resource). Roles are inherited downward — a role assigned at subscription level applies to every resource group and resource beneath it — which is both the power and the most common source of "wait, why can this person touch that" surprises.

### Role Assignment
The actual binding of {principal, role, scope} that grants access — the thing you create with `az role assignment create`. Distinct from a role definition (the permissions bundle itself); you can have many assignments of the same role definition at different scopes.

### Role Definition
The named bundle of allowed/denied actions (e.g., "Storage Blob Data Reader" = read blob data but not manage the storage account). Azure ships many built-in role definitions; you can author custom ones when the built-ins don't fit, but the discipline most shops skip is auditing custom roles for overly broad `*` action wildcards.

### Scope
The level in the resource hierarchy — management group, subscription, resource group, or individual resource — at which a role assignment or policy applies. The thing people get wrong: assigning Owner at subscription scope "to save time" instead of scoping tightly to the resource group that actually needs it, which is exactly the over-broad-blast-radius mistake a regulated shop's auditors will flag.

### Service Principal
The tenant-local security identity that actually gets RBAC role assignments and signs in — created from an app registration (for third-party/multi-tenant apps) or automatically alongside a managed identity. When people say "service account" in an Azure context, this is usually what they mean; the everyday distinction from managed identity is that a service principal typically requires you to manage its own credential (secret or certificate) unless it's backed by a managed identity, which is credential-free (closest AWS analogue: an IAM role assumed by a workload).

### Workload Identity Federation
A mechanism that lets an external system (a GitHub Actions workflow, an Azure DevOps pipeline) exchange its own OIDC token for an Entra ID token, authenticating as a service principal without ever storing a long-lived secret or certificate. This is the modern replacement for pipeline service connections backed by client secrets, and increasingly for Personal Access Tokens too — Azure DevOps's global PATs are being fully decommissioned (Dec 1, 2026), which makes this the pattern to actually use, not just a nice-to-have.

## Compute

### AKS (Azure Kubernetes Service)
Managed Kubernetes — Azure runs and patches the control plane; you manage node pools and what runs on them. The right call when you already need Kubernetes-level orchestration (multi-service, complex scaling/scheduling needs) rather than when App Service or Container Apps would do the job with far less operational surface area (closest AWS analogue: EKS).

### App Service
The managed PaaS for hosting web apps and APIs — you deploy code or a container, Azure handles the OS, patching, and scaling infrastructure. The default landing spot for a typical .NET Core web API that doesn't need Kubernetes-level control. Runs on top of an App Service Plan, which is the actual unit of compute capacity and cost (closest AWS analogue: Elastic Beanstalk, though App Service is more fully managed and has first-class deployment slots).

### App Service Environment (ASE)
A single-tenant, fully isolated deployment of the App Service platform inside your own VNet, for workloads needing network isolation or scale beyond what the multi-tenant App Service platform offers. A regulated shop with strict network-isolation requirements is the kind of place that reaches for this; it's materially more expensive than a normal App Service Plan, so it's not a default choice.

### App Service Plan
The set of compute resources (VM size, instance count, tier) that one or more App Service apps run on — you pay for the plan, not per-app. Tiers run Free/Shared/Basic/Standard/Premium (PremiumV2, PremiumV3, and now PremiumV4, GA'd ~Sept 2025, adding CPU- and memory-optimized SKUs with meaningfully better throughput than v3). The mistake: assuming scaling an app scales its plan automatically — autoscale rules have to be configured on the plan itself.

### Azure Container Registry
A private Docker registry for storing container images that App Service, AKS, Container Apps, or ACI pull from. Integrates with managed identity so a Function App or Container App can pull images without a stored registry password (closest AWS analogue: ECR).

### Azure Functions
The serverless compute service for event-triggered code — an HTTP call, a queue message, a timer — where you pay per execution rather than for always-on capacity (in most hosting plans). As of 2026 there are five hosting options (Consumption, Flex Consumption, Premium, Dedicated, Container Apps-hosted), and picking the right one is a real architectural decision, not a footnote (closest AWS analogue: Lambda).

### Consumption Plan (Functions)
The classic serverless Functions hosting plan — scale-to-zero, pay-per-execution, cold starts on scale-from-zero. Still supported, but its Linux variant is retiring Sept 30, 2028, and Flex Consumption is now Microsoft's recommended default for new serverless Functions work — don't default to classic Consumption for a new 2026 project without a reason.

### Container Apps
A serverless container-hosting service built on Kubernetes/KEDA under the hood but without you managing Kubernetes directly — you deploy a container, it scales (including to zero) based on HTTP traffic or event triggers. Two plan types: Consumption (serverless, scale-to-zero, pay-per-use) and Dedicated (reserved capacity for predictable workloads). The sweet spot between "too much operational surface" (AKS) and "not containerized" (plain App Service) (closest AWS analogue: App Runner, or Fargate without the ECS control plane).

### Container Apps Environment
The secure boundary — shared VNet, logging, and Dapr configuration — that one or more Container Apps run inside; analogous to how an App Service Plan is the shared substrate under multiple App Service apps.

### Dedicated Plan (Functions / Container Apps)
For Azure Functions, hosting on a regular App Service Plan you already own or manage, giving predictable cost and full VNet access at the expense of scale-to-zero. For Container Apps, the plan type trading serverless elasticity for reserved, predictable capacity. Same idea in both services: dedicated capacity when workload is steady enough that consumption billing stops being a win.

### Deployment Slot
A separate, fully-functioning copy of an App Service app (e.g., "staging") that shares the same App Service Plan and can be swapped into production with a near-zero-downtime slot swap, which also warms up the new code before it takes traffic. The mistake: forgetting that some app settings can be marked "slot-specific" (like a connection string that should differ between staging and prod) versus ones that swap with the code.

### Flex Consumption (Functions)
The newer serverless Functions plan and, as of 2026, Microsoft's recommended default over classic Consumption — adds private networking support, per-instance memory sizing, and always-ready instances that meaningfully reduce cold-start latency compared to classic Consumption. If starting a new Functions project today with no constraint pointing elsewhere, this is the plan to reach for.

### Premium Plan (Functions)
A Functions hosting plan with pre-warmed instances (eliminating most cold starts), executions up to 60 minutes, and full VNet integration — for latency-sensitive or long-running function workloads that Consumption/Flex Consumption can't satisfy.

### PremiumV4
The current top App Service Plan tier (GA'd ~Sept 2025), built on AMD Dadsv6/Eadsv6-based hardware, adding CPU-optimized (P0v4–P3v4) and memory-optimized (P1mv4–P5mv4) SKUs scaling up to 32 vCPU/256GB RAM, with meaningfully better throughput than PremiumV3. Present PremiumV3 as still common in the wild, PremiumV4 as the current top-of-line choice for new deployments.

### VM (Virtual Machine)
IaaS compute — you pick the size/image, and you own OS patching, security hardening, and everything above the hypervisor. The fallback when a workload genuinely needs OS-level control or has dependencies that don't fit any PaaS option, including — relevant here — SQL Server on Azure VM for full SQL Server compatibility (closest AWS analogue: EC2).

### VMSS (Virtual Machine Scale Set)
A group of identical, load-balanced VMs that scale in/out together based on rules — the IaaS-level building block under AKS node pools and under any homegrown autoscaling VM fleet (closest AWS analogue: an Auto Scaling Group).

## Networking

### Application Gateway
A regional, layer-7 (HTTP/HTTPS) load balancer with URL-based routing, SSL termination, and a built-in Web Application Firewall (WAF) option — the thing to reach for when you need path-based routing or WAF protection within a region, as opposed to Azure Load Balancer's layer-4 simplicity or Front Door's global scope (closest AWS analogue: Application Load Balancer).

### ExpressRoute
A private, dedicated network connection from an on-premises datacenter into Azure that bypasses the public internet entirely — used by regulated enterprises (a Wealth Management shop's on-prem data center talking to Azure is a textbook case) needing predictable latency, higher bandwidth, or a compliance requirement against traversing the public internet, as an alternative to a VPN Gateway (closest AWS analogue: Direct Connect).

### Front Door
A global, layer-7 entry point that load-balances and routes traffic across regions, with a built-in CDN and WAF — the tool for "route users to the closest healthy region" at internet scale, as distinct from Application Gateway's single-region job (closest AWS analogue: a combination of CloudFront and Global Accelerator).

### Load Balancer
Azure's layer-4 (TCP/UDP) load balancer, distributing traffic across VMs or VMSS instances within a region without inspecting HTTP content. Reach for this when you just need to spread raw connections across a pool of VMs; reach for Application Gateway instead when routing decisions need to look at URL paths or headers.

### NSG (Network Security Group)
A stateful, allow/deny rule set (by port, protocol, source/destination) attached to a subnet or a network interface — Azure's basic firewall primitive, evaluated in priority order. The trap: NSGs on a subnet and NSGs on the NIC both apply, and traffic must pass both, which is a frequent source of "why can't this VM be reached" debugging (closest AWS analogue: a Security Group, though NSGs can attach at the subnet level too, more like a Network ACL in that mode).

### Private DNS Zone
A DNS zone that only resolves within one or more linked VNets, most commonly used to give Private Endpoints their normal-looking hostnames (e.g., `mystorageaccount.blob.core.windows.net` resolving to a private IP instead of the public one) so application code doesn't need to change when traffic moves from public to private connectivity.

### Private Endpoint / Private Link
A network interface with a private IP address, placed inside your VNet, that represents a specific PaaS resource (a storage account, a SQL database) — traffic to it never leaves the Microsoft backbone or touches the public internet. This is the modern, more secure alternative to Service Endpoints; the distinction that trips people up is that a Private Endpoint gives the resource a private IP reachable cross-VNet/cross-region via peering, while a Service Endpoint just tells the PaaS service "trust traffic that looks like it came from this subnet" without giving it a real private address (closest AWS analogue: a VPC Interface Endpoint via PrivateLink).

### Public IP
An Azure resource representing a routable, internet-facing IP address, attached to a Load Balancer, Application Gateway, VM NIC, or similar. Can be Static or Dynamic and Basic or Standard SKU — the SKU matters because Standard is what's required for zone-redundant configurations.

### Service Endpoint
An older mechanism that extends a VNet's identity to a PaaS service over the Azure backbone network (rather than the public internet) by having the subnet's traffic recognized as coming from inside the VNet — but the PaaS resource still has a public endpoint, just one now restricted to trusted subnets. Superseded in most new designs by Private Endpoint, which additionally gives the resource an actual private IP.

### VNet (Virtual Network)
The fundamental network isolation boundary in Azure — your own private IP address space, subdivided into subnets, within which resources can talk to each other and to which you attach NSGs, Private Endpoints, gateways, and peering to other VNets. Nearly everything about Azure networking is "how does this thing relate to a VNet" (closest AWS analogue: a VPC).

### VNet Integration
The mechanism that lets a PaaS compute service without its own dedicated network presence (App Service, Functions on Consumption/Flex) route its outbound traffic through a VNet, so it can reach resources behind Private Endpoints or NSG-restricted subnets. Distinct from Private Endpoints, which control inbound access to a resource — VNet Integration is about a service's outbound reach.

### VPN Gateway
A managed gateway providing an encrypted site-to-site or point-to-site connection between Azure and an on-premises network (or another cloud) over the public internet — the lower-cost, higher-latency alternative to ExpressRoute's dedicated private circuit.

## Data & storage

### Access Tier (Hot / Cool / Archive)
The storage-cost/retrieval-latency tradeoff dial for Blob Storage — Hot for frequently accessed data, Cool for infrequent access with a minimum-storage-duration penalty for early deletion, Archive for rarely accessed data with hours-long rehydration time before it's readable again. The mistake is defaulting everything to Hot and paying for it, or archiving something that turns out to need occasional same-day access.

### Azure Cache for Redis
A managed Redis service for caching and fast key-value access — the default choice whenever a .NET app needs a distributed cache, session store, or rate limiter that plain in-memory caching can't provide across multiple app instances (closest AWS analogue: ElastiCache for Redis).

### Azure Data Factory (ADF)
A managed ETL/ELT orchestration service for building data pipelines that move and transform data between sources. It's fully supported with no announced retirement, but Microsoft's primary R&D investment has shifted to Fabric Data Factory — new capabilities (mirroring, copy jobs, enhanced monitoring) ship there, not backported to classic ADF. Don't call ADF "deprecated"; call it a mature point-solution that's no longer where new features land.

### Azure SQL Database
Fully abstracted PaaS relational database — there's no "server" as a manageable OS concept, patching and HA are entirely Microsoft's problem, and it's the fastest path to production for a cloud-native app with no on-prem SQL Server feature dependencies. The default choice for a new .NET app's primary database absent a specific reason to pick Managed Instance or a VM.

### Azure SQL Managed Instance
PaaS, but single-tenant with dedicated resources and near-full SQL Server compatibility — SQL Agent, cross-database queries, linked servers — making it the standard target for "lift and shift with minimal rework" migrations of an existing on-prem SQL Server estate. Pick this over Azure SQL Database specifically when the app depends on instance-level features Database doesn't expose.

### Blob Storage
Object storage for unstructured data — files, images, backups, logs — accessed over HTTP(S), the storage layer underneath a huge share of Azure services (App Service deployment packages, Function code, static website hosting, data lake storage). Supports the Hot/Cool/Archive tiers and redundancy options described above (closest AWS analogue: S3).

### Cosmos DB
A globally distributed, multi-model NoSQL database with several consistency-level choices (from strong to eventual) and multiple APIs (SQL/Core, MongoDB, Cassandra, Gremlin, Table) over the same underlying engine. Reach for it when an app needs low-latency global distribution or a document/graph model — not as a default replacement for Azure SQL, since it trades relational guarantees and query flexibility for horizontal scale (closest AWS analogue: DynamoDB, though Cosmos DB's multi-API and tunable-consistency story is broader).

### DTU vs vCore (purchasing models)
Two ways to buy Azure SQL Database compute: DTU bundles compute/storage/IO into one blended unit at a few fixed tiers, while vCore lets you choose compute and storage independently and maps more directly to on-prem SQL Server licensing (useful for Azure Hybrid Benefit). vCore is generally the more flexible, more commonly recommended model for new deployments, but check current docs before assuming DTU has been retired outright — treat this pairing as a purchasing-model choice to make explicitly, not a default.

### Queue Storage
Simple, high-throughput message queuing within a Storage Account — a lighter-weight alternative to a full messaging service, commonly used for decoupling a web app from background work it triggers. See the [message-queues](../lessons/../message-queues/_index.md) guide for the broader queuing landscape and how this compares to dedicated messaging services.

### Redundancy (LRS / ZRS / GRS / RA-GRS)
The replication strategy for a Storage Account's durability: LRS copies data within one datacenter, ZRS spreads copies across availability zones in one region, GRS replicates to a paired region asynchronously, and RA-GRS additionally allows read access to that secondary region's copy. Picking this is a real reliability/cost tradeoff, not a checkbox — GRS protects against a whole-region loss that LRS and ZRS don't.

### SAS (Shared Access Signature)
A signed URL granting time-boxed, scope-limited access to a storage resource (a specific blob, a whole container) without sharing the account's full key. The trend in 2026 is to prefer Entra ID data-plane RBAC over SAS tokens where possible, since a leaked SAS token is a credential that's hard to revoke individually before it expires; SAS still has its place for scenarios like short-lived, unauthenticated client uploads.

### SQL Server on Azure VM
Full IaaS — you own the OS, patching, backups, and HA configuration entirely yourself, in exchange for maximum control and compatibility with any SQL Server feature or version. The choice when a workload has dependencies (a specific SQL Server version, OS-level integrations) that even Managed Instance can't satisfy.

### Storage Account
The top-level container resource for Blob, Files, Queue, and Table storage — a single billing and management unit that groups these four services, with shared settings for redundancy and access tier. One app typically uses one or a few storage accounts across its blobs, queues, and tables rather than one per service (closest AWS analogue: no single one-to-one match — think of it as the umbrella over what S3, EFS, SQS, and DynamoDB each do separately).

### Table Storage
A simple, schemaless NoSQL key-value/entity store within a Storage Account — cheaper and simpler than Cosmos DB's Table API, appropriate for high-volume, simple-lookup data that doesn't need Cosmos DB's global distribution or richer query model.

### Azure Files
Fully managed file shares accessible over the SMB or NFS protocol, mountable from Windows, Linux, or App Service instances like a network drive. The go-to when an app or legacy workload genuinely needs a shared filesystem rather than object storage (closest AWS analogue: EFS or FSx).

### Microsoft Fabric
Microsoft's converged SaaS analytics platform — described by Microsoft as effectively "the next version of Synapse" — unifying Power BI, Data Factory, Data Engineering, Data Science, and Real-Time Intelligence workloads over a shared storage layer (OneLake). New data-platform investment goes here, not into classic ADF or Synapse; a migration assistant for moving ADF/Synapse pipelines into Fabric entered public preview March 2026. Position it as an architectural evolution and platform-level unification, not a like-for-like feature replacement of everything Synapse could do.

### OneLake
The single, tenant-wide logical data lake underlying Microsoft Fabric — all Fabric workloads (Data Factory, Power BI, Data Engineering) read and write against this one shared storage layer instead of each workload provisioning its own storage, which is the core "unification" idea behind Fabric.

### Azure Synapse Analytics
Microsoft's prior-generation big-data analytics platform, combining data warehousing, big-data (Spark) processing, and pipeline orchestration in one service. Still exists and is supported, but Fabric is positioned as its architectural successor and where new investment goes — don't call Synapse "deprecated," but expect it to be the thing an interviewer asks "are you familiar with where this is heading" about.

## IaC & deployment

### Azure DevOps
Microsoft's enterprise CI/CD and work-tracking platform (Boards, Repos, Pipelines, Artifacts) — actively maintained in 2026, not being retired in favor of GitHub. Microsoft's real posture is dual-platform: GitHub gets the new AI-native/open-source investment, Azure DevOps stays the supported backbone for enterprise/hybrid pipeline workflows, which is exactly the kind of shop (regulated Wealth Management) still standardized on it. Specific narrow retirements to know: Public Projects retired (existing ones auto-convert to private by 2027), Global Personal Access Tokens fully decommissioned Dec 1, 2026, and the Azure DevOps OIDC issuer for Workload Identity Federation service connections retiring July 1, 2027 — none of that adds up to a platform-wide sunset.

### Azure Pipelines
The CI/CD engine inside Azure DevOps — YAML-defined build and release pipelines with stages, jobs, approvals, and service connections to external systems like Azure subscriptions. Functionally plays the same role GitHub Actions workflows play, just inside the Azure DevOps product rather than GitHub.

### Bicep
A domain-specific language that compiles down to ARM JSON, and Microsoft's recommended authoring layer for native Azure deployments as of 2026 — cleaner syntax than raw ARM JSON, first-class support that tracks new Azure service GA dates closely, and What-If support built in. The default choice for a team deploying only to Azure; Terraform remains the better call for multi-cloud shops or ones already standardized on it.

### Environment (deployment environment + approvals)
In both Azure Pipelines and GitHub Actions, a named deployment target (e.g., "production") that can carry required-approval gates, branch restrictions, and its own secrets/variables — the mechanism that turns "deploy to prod" from a plain pipeline stage into a gated, auditable one. Skipping this and hard-coding prod credentials into a pipeline variable group without environment-scoped protection is a common regulated-shop audit finding.

### GitHub Actions
GitHub's built-in CI/CD, increasingly Microsoft's preferred platform for new, AI-native tooling investment even though it's a separate product from Azure DevOps. Deploying to Azure from GitHub Actions should use Workload Identity Federation for the service connection rather than a stored client secret, matching the same modern pattern Azure DevOps is moving toward.

### Incremental vs Complete (deployment mode)
Two modes for an ARM/Bicep deployment to a resource group: Incremental (the default) only adds/updates resources in the template and leaves anything else in the resource group untouched; Complete deletes any resource in the group that isn't in the template. The mistake that causes real incidents: running a Complete deployment against a resource group that has manually created or shared resources you forgot to include in the template.

### Managed DevOps Pools
A newer Azure DevOps feature for hosting self-managed pipeline agents on Azure compute, including Spot VM-backed pools for cost savings on non-critical pipeline runs — evidence that Azure DevOps is still actively receiving new investment, not just legacy maintenance.

### Service Connection
An Azure DevOps object that stores the credential (or, in the modern pattern, the Workload Identity Federation trust) a pipeline uses to authenticate against an external system, most commonly an Azure subscription. Functionally the Azure DevOps equivalent of a GitHub Actions OIDC-federated cloud credential.

### Terraform (AzureRM provider)
HashiCorp's IaC tool, used against Azure via the AzureRM provider — the right choice for multi-cloud shops or ones that already standardized tooling around Terraform, at the cost of the AzureRM provider sometimes lagging brand-new Azure service launches by some weeks compared to Bicep, which tracks GA dates more closely.

### What-If
A Bicep/ARM deployment preview command (`az deployment group what-if`) that shows exactly what a deployment would create, modify, or delete before it actually runs — the practice that catches "wait, this Complete-mode deployment is about to delete three resources I forgot about" before it happens instead of after.

## Observability

### Action Group
A reusable, named set of notification/automation actions (email, SMS, webhook, Logic App, Function) that an Azure Monitor alert rule triggers when it fires. Decoupling "what to alert on" (the alert rule) from "who/what to notify" (the action group) means one action group can be reused across many alert rules.

### Alert Rule
A condition defined against a metric, log query, or activity-log event that, when breached, fires an alert and triggers an Action Group. The nuance worth knowing for an interview: alert rules can be based on near-real-time metrics (fast, coarse) or on scheduled log/KQL queries (slower, far more flexible in what they can express).

### Application Insights
The application performance monitoring (APM) layer of Azure Monitor — captures request rates, response times, dependency calls, exceptions, and custom telemetry from a running app, most commonly a .NET service via the Application Insights SDK or auto-instrumentation. As of 2026 it's exclusively workspace-based (its data lives inside a Log Analytics workspace); classic, non-workspace-based App Insights was fully retired February 29, 2024, so any material describing classic App Insights as current is out of date (closest AWS analogue: X-Ray plus CloudWatch Application Insights, though the .NET-native integration here is deeper).

### Availability Test / Ping Test
A synthetic monitoring check that Application Insights runs on a schedule against a public URL to verify the app is up and responding, alerting if it isn't. Specifically the classic "URL Ping Test" variant is retiring September 30, 2026 — a narrow feature deprecation distinct from (and much later than) the classic-vs-workspace App Insights migration, which is already long done.

### Azure Monitor
The umbrella observability platform under which Application Insights, Log Analytics, metrics, and alerting all live — not a single tool you configure once, but the overall system whose pieces you assemble for a given monitoring need. When someone says "check Azure Monitor," they usually mean drilling into one of its specific sub-tools (closest AWS analogue: CloudWatch, as the umbrella brand).

### Distributed Tracing
The practice of correlating a single logical request across multiple services (a web app calling an API calling a database) using a shared trace/operation ID, so a slow or failing request can be followed end-to-end instead of investigated one service's logs at a time. Application Insights does this automatically for many common .NET dependency calls via auto-instrumentation, but custom or cross-cutting async work often needs the trace context propagated manually.

### KQL (Kusto Query Language)
The query language used against Log Analytics workspaces (and by extension, Application Insights data) — a pipe-based syntax (`| where`, `| summarize`, `| render`) distinct from SQL, purpose-built for searching and aggregating large volumes of time-stamped log/telemetry data. Genuinely worth practicing hands-on before an interview; being able to write a real KQL query live is a strong signal.

### Log Analytics Workspace
The storage and query backend for logs and metrics across Azure Monitor and Application Insights — the thing you actually run KQL queries against. Modern (workspace-based) Application Insights stores its telemetry inside one of these rather than in a standalone resource, which is the architectural change that made "workspace-based" the qualifier worth knowing.

### Metrics vs Logs vs Traces
The three observability data types Azure Monitor deals with: metrics are numeric time series (cheap, fast, good for dashboards and near-real-time alerting), logs are structured/unstructured event records (richer, queryable via KQL, slightly higher latency), and traces are the distributed-tracing spans tying a request together across services. Alert rules and dashboards should be matched to the right type — trying to alert in near-real-time off a slow log query is a common design mistake.

### Sampling
A cost/volume control in Application Insights that records only a statistically representative subset of telemetry rather than every single event, since capturing 100% of high-volume traffic can get expensive and noisy. The tradeoff to know: aggressive sampling can hide rare but important errors if the sampling algorithm isn't adaptive to error-rate spikes.

### Workspace-based Application Insights
The current (and only, as of 2026) architecture for Application Insights, where telemetry data is stored inside a Log Analytics workspace rather than a standalone classic resource — enabling unified KQL querying across app telemetry and other log sources in the same workspace. This is simply "how Application Insights works now," not an optional mode to opt into.

## Security & governance

### Blast Radius
Not an Azure product term but the working concept behind most of Azure's security-scoping advice — how much damage a compromised credential, an over-broad role assignment, or a misconfigured resource can do. Per-app/per-environment Key Vaults, tightly scoped RBAC assignments, and platform/application landing-zone separation are all blast-radius-limiting design choices, and naming the concept explicitly is a strong interview signal.

### Cloud Adoption Framework (CAF)
Microsoft's prescriptive methodology for planning and governing an Azure estate at enterprise scale, structured as a lifecycle: Strategy → Plan → Ready → Adopt → Govern → Secure → Manage. The "Ready" stage is where landing zones (below) get defined — CAF is the framework a Wealth Management shop's platform team would already be operating under, even if no one calls it "CAF" out loud day to day.

### Defender for Cloud
Azure's cloud security posture management and workload-protection service — surfaces misconfigurations, vulnerable resources, and active threats across subscriptions, and can enforce security recommendations via Azure Policy integration. The tool you'd point to when asked "how do you know if something in this subscription is misconfigured" (closest AWS analogue: Security Hub plus GuardDuty).

### Key Vault
A managed secrets/keys/certificates store — connection strings, API keys, TLS certs — that apps read from instead of hard-coding secrets, ideally authenticating via managed identity rather than a stored access key. The `AddAzureKeyVault()` .NET configuration provider maps vault secrets (e.g., `ConnectionStrings--Sql`) straight into `IConfiguration`. Two easy-to-miss details worth knowing cold: a Key Vault firewall requires VNet integration/matching network rules for the calling app's managed identity to actually resolve secrets, and per-app/per-environment Key Vaults (rather than one shared vault) are the recommended pattern to limit blast radius (closest AWS analogue: Secrets Manager plus KMS, combined).

### Landing Zone (platform vs application)
The CAF concept for how subscriptions are pre-configured before workloads land in them: one platform landing zone (typically per tenant) handles shared concerns — identity, connectivity, central management — while one or more application/workload landing zones hold the actual apps, each inheriting the platform's governance via management-group policy. Confusing "a landing zone" with "a single subscription" is the common mistake; a landing zone is really the whole governed pattern, not one box.

### Policy Initiative
A grouped bundle of individual Azure Policy definitions assigned together as one unit (e.g., a whole regulatory-compliance initiative bundling dozens of individual policies) — the practical unit you actually assign in a real enterprise, rather than assigning dozens of individual policies one at a time.

### Azure Policy
A governance service that evaluates resources against rules and can Audit (flag), Deny (block creation), or Deploy-if-not-exists (auto-remediate) — typically assigned at a management group so it inherits down to every subscription beneath it. This is the enforcement arm that makes tagging discipline, allowed-region lists, and "no public IP on this resource type" rules actually stick, rather than being tribal knowledge someone has to remember.

### Well-Architected Framework
Microsoft's five-pillar model for evaluating architecture tradeoffs: Reliability, Security, Cost Optimization, Operational Excellence, and Performance Efficiency — exactly five pillars; content claiming six is not Microsoft's official framework. Used less as a checklist and more as a structured way to articulate tradeoffs out loud ("this design favors Performance Efficiency at some cost to Cost Optimization, and here's why that's the right call for this workload").

## Reliability & cost

### Autoscale
Rules attached to a compute resource (App Service Plan, VMSS, Container Apps) that automatically add or remove instances based on a metric (CPU, queue length, HTTP concurrency) or a schedule. The mistake worth naming: setting scale-out rules without matching scale-in rules, which leaves a fleet artificially oversized (and overpriced) long after a load spike passes.

### Availability Zone
A physically separate datacenter (with independent power, cooling, and networking) within a region — deploying across multiple zones protects against a single-datacenter failure without the latency and complexity of a multi-region design. Not every region has availability zones, which is a real constraint on the reliability tier you can design for in a given region (closest AWS analogue: an Availability Zone, functionally almost identical).

### Azure Hybrid Benefit
A licensing benefit letting you apply existing on-prem Windows Server or SQL Server licenses (with Software Assurance) toward the cost of Azure VMs, Azure SQL, or App Service, substantially reducing cloud cost for an enterprise that already owns those licenses. A real consideration in a Wealth Management shop's cost conversation if it's migrating existing SQL Server licensing into Azure rather than buying compute-included pricing outright.

### Composed SLA
The practical (and often overlooked) fact that a system's real availability is the product of every dependency's individual SLA multiplied down the chain — three services each rated at 99.9% do not combine to 99.9%, they combine to something meaningfully lower. This is a standard interview probe for "have you actually reasoned about reliability at the system level" versus just quoting a single service's SLA number.

### Region Pair
Two specific regions Microsoft designates as paired for disaster-recovery purposes (e.g., East US paired with West US) — GRS storage replication and several DR services replicate specifically to a resource's paired region, and Microsoft sequences platform updates so paired regions aren't both updated simultaneously, reducing correlated-failure risk.

### Reservations (Reserved Instances)
Committing to 1- or 3-year usage of a specific VM size/region (or SQL/Cosmos DB capacity) in exchange for a substantial discount versus pay-as-you-go — the tradeoff is locking in capacity and losing flexibility to resize or move, so this only makes sense once workload sizing is stable and well understood (closest AWS analogue: Reserved Instances/Savings Plans, conceptually near-identical).

### RTO / RPO
Recovery Time Objective (how long can the system be down before it's unacceptable) and Recovery Point Objective (how much data loss, measured in time, is acceptable) — the two numbers that should drive every disaster-recovery design decision, rather than picking a DR pattern first and backing into whatever RTO/RPO it happens to deliver. A regulated Wealth Management shop will have hard, often externally imposed, numbers here.

### Savings Plan
A more flexible alternative to Reservations — commit to a fixed hourly spend rather than a specific VM size/region, and the discount applies automatically across whatever compute you actually run, at the cost of a somewhat smaller discount than a matched Reservation would give.

### Spot VM
Compute purchased at a steep discount from spare Azure capacity, with the catch that Azure can reclaim it with short notice when it needs the capacity back — appropriate only for interruption-tolerant workloads (batch jobs, some CI agents, stateless scale-out capacity) never for anything stateful or latency-critical (closest AWS analogue: Spot Instances).

## Migration & hybrid

### Azure Arc
A service that extends Azure's management plane — RBAC, Azure Policy, monitoring — over resources that live outside Azure entirely: on-prem servers, other clouds' VMs, Kubernetes clusters anywhere. Relevant to a hybrid enterprise that isn't moving 100% of its estate to Azure but still wants one consistent governance and observability story across what stays on-prem and what moves.

### Azure Migrate
Microsoft's assessment and migration tooling for discovering an on-prem estate (VMs, databases, web apps), sizing what it would cost and look like in Azure, and orchestrating the actual move — typically the first tool touched in a lift-and-shift engagement before any resources actually get created.

### Lift and Shift
The migration pattern of moving a workload to Azure with minimal or no re-architecture — an on-prem VM becomes an Azure VM, an on-prem SQL Server becomes SQL Server on Azure VM or (with a bit more rework) Azure SQL Managed Instance. The fastest, lowest-risk migration path, but it also carries forward whatever operational burden and inefficiency the on-prem design already had, rather than capturing PaaS's cost/ops benefits.
