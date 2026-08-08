Azure. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/high-level-lesson.md)
5. [Resource Model And Control Plane](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L01-resource-model-and-control-plane.md)
6. [Entra Id And Managed Identities](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L02-entra-id-and-managed-identities.md)
7. [Compute Menu And How To Choose](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L03-compute-menu-and-how-to-choose.md)
8. [Networking And Private Connectivity](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L04-networking-and-private-connectivity.md)
9. [Data And Storage](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L05-data-and-storage.md)
10. [Iac And Deployment](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L06-iac-and-deployment.md)
11. [Observability And Kql](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L07-observability-and-kql.md)
12. [Security And Governance](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L08-security-and-governance.md)
13. [Reliability Scale And Cost](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L09-reliability-scale-and-cost.md)
14. [Architect Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/lessons/L10-architect-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/azure/dictionary.md)


Part 1. Index.

Microsoft Azure.

This guide is for a senior.NET engineer who already knows how to build and ship software and now needs to operate on an Azure estate, reading an existing subscription, standing up new resources responsibly, and reasoning about identity, networking, data, and cost the way a platform team does. It assumes solid C /.NET fundamentals and general cloud literacy (you've used some public cloud before), but no prior Azure specific experience.

What this guide deliberately does not cover: it is not an AWS to Azure Rosetta Stone (see the companion guides below if you want that framing), and it is not a certification cram sheet, there's no AZ 104/AZ 204 exam objective mapping here. The goal is the judgment a senior engineer needs in week one on a real estate, not a passing score.

Start here.
Rubric, rate yourself against the ladder before you start, so you know which rungs to skim and which to slow down on.
Concepts, the route up: how the ten lessons connect and build on each other.
High level lesson, the single file mobile course, for when you want the whole ladder in one read on your phone.
Dictionary, Azure's terms, acronyms, and renamed services (Entra ID, Flex Consumption, etc.) in one lookup table.
Tools, az CLI, Azure PowerShell, Bicep, and the other tooling you'll actually run.
Debug, what to check first when something's broken and you don't yet know the estate.

The ladder.

Companion guides.
AWS, the sibling cloud ladder; read alongside this one if you're translating concepts across providers rather than learning Azure cold.
Cloud Native Architecture, the provider agnostic architectural patterns this guide's compute and networking rungs are instances of.
Cloud Design Patterns, the reusable patterns (retry, circuit breaker, competing consumers) that show up inside the reliability and compute lessons here.
Terraform, go deeper on the AzureRM provider mechanics only touched on in Lesson 06.
C /.NET, the language and runtime this whole guide assumes as the workload being deployed.
SQL Server, the engine underneath Azure SQL Database and Managed Instance, for query and schema depth Lesson 05 doesn't cover.
OpenTelemetry, the vendor neutral tracing model underneath Application Insights' distributed tracing in Lesson 07.
Secrets Management, broader secrets handling practice beyond the Key Vault specifics in Lesson 08.
Cloud Cost / FinOps, the general cost discipline practice that Lesson 09's Azure specific billing mechanics plug into.


Part 2. Rubric.

Microsoft Azure for.NET Engineers.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do unaided today, on a live subscription, without a tutorial open, not by what you have read or could look up. Each level names three things: what you can do, what you still cannot, and the single observable that separates you from the level below. The observable is the point. If you can't produce it on demand, you are at the level below, however much you have read.

Calibration: most engineers who have shipped one.NET app to App Service land at 3, 4. Engineers who own an Azure workload in production, including its pipeline and its alerts, land at 5, 7. Levels 8, 10 describe people who have made governance and topology decisions that other teams then had to live inside. A guide companion note for interviews: saying "Azure AD" instead of Microsoft Entra ID caps the impression at level 2 regardless of what else you know.

Azure renames things frequently. Before quoting a tier name, SLA figure, or retirement date in an interview or a client document, check the current Microsoft Learn page, this rubric states relationships and judgment, which age slowly, rather than numbers, which do not.


Part 3. Concepts.

Microsoft Azure for.NET Engineers: The CONCEPTS Ladder.

Azure is not "AWS with different names," and treating it that way is the fastest route to sounding like a tourist in an interview. It has a genuinely different control plane (one uniform REST API, Azure Resource Manager, that every tool front ends), a different containment hierarchy (tenant becomes management group becomes subscription becomes resource group becomes resource), and a different center of gravity: identity, via Microsoft Entra ID, sits underneath everything rather than beside it. This ladder takes you from "I can find things in the portal" to "I can walk into an unfamiliar Azure estate on a migration engagement and be useful in week one." Each rung names a concept cluster (the ideas that only make sense together), a handle (a concrete thing you build or prove, so the rung can't be faked by reading), and the reason the rung exists at all. Work them in order, every rung leans on the mental model below it.

Where an AWS equivalent genuinely helps you transfer knowledge, it appears inline in a short parenthetical. That is a crutch, not a curriculum: Azure is the subject here.

Companion guides: aws csharp dotnet sql server query optimization cloud native architecture also useful: terraform, cicd pipelines, secrets management, networking, cloud cost finops.

Rung 1, Beginner The Resource Model and How You Touch Azure.

Cluster: The containment hierarchy, tenant becomes management group becomes subscription becomes resource group becomes resource; Azure Resource Manager (ARM) as the single control plane every tool speaks to; resource providers (Microsoft.Compute, Microsoft.Storage, Microsoft.Web) and why a subscription must register one before it can create that resource type; resource IDs as fully qualified paths; regions, region pairs, and availability zones; the portal vs az CLI vs Az PowerShell vs the REST API as four faces of one API surface; naming conventions and tagging discipline as the thing that keeps an estate legible.

Handle (L1): Create a resource group with, deploy one trivial resource into it, then print that resource's full ARM resource ID and walk the ID out loud from subscription becomes resource group becomes provider becomes type becomes name. Then delete the resource group and prove everything inside went with it. Tag every resource you create from here on with owner, env, and costCenter.

Azure's hierarchy is the thing that most trips up AWS people, because the shapes don't line up cleanly. A subscription is the billing and quota boundary (closest AWS analogue: an account). A resource group has no clean AWS analogue at all, it is a mandatory lifecycle container that every resource must live in exactly one of, and deleting it deletes everything inside, which makes it closer to a CloudFormation stack that also happens to be a permission scope and a required piece of every resource's address. Management groups sit above subscriptions purely for governance: policy and RBAC assignments made there flow down. Every tenant has exactly one root management group, and management groups cannot hold resources directly, they hold subscriptions and other management groups. Get this hierarchy wrong and every later rung (RBAC scope, policy inheritance, landing zones, cost allocation) is built on sand.

The second half of the rung is the realization that ARM is the whole control plane. The portal is a JavaScript client of ARM. az is a Python client of ARM. Bicep compiles to ARM JSON and PUTs it at ARM. This is stronger unification than AWS has, where each service ships its own API dialect, and it pays off later: one auth model, one RBAC model, one deployment model, one activity log for every mutation in the estate. It also explains Azure's most common beginner error, "the resource type isn't available in this subscription" is almost never a region problem, it is an unregistered resource provider.

Rung 2, Novice Identity Is the Foundation.

Cluster: Microsoft Entra ID (formerly Azure Active Directory, the rename completed in 2023, and saying "Azure AD" in 2026 reads as dated); tenant vs directory vs subscription and how a subscription trusts exactly one tenant; users, groups, service principals, and app registrations (an app registration is the global application definition; the service principal is its instance inside your tenant); Azure RBAC, role definitions, role assignments, and the four scopes (management group, subscription, resource group, resource) that inherit downward; built in roles (Owner, Contributor, Reader, User Access Administrator) vs custom roles; the control plane vs data plane split, which is why Contributor on a Key Vault does not let you read a secret; managed identities, system assigned vs user assigned; DefaultAzureCredential in Azure.Identity.

Handle (L2): Give an App Service a system assigned managed identity, grant it a data plane role on a Key Vault, and retrieve a secret from a.NET app with zero credentials in configuration, locally via your session and in Azure via the managed identity, using the same code path. Then delete the app and prove the identity died with it.

Identity is placed at rung 2 rather than rung 8 deliberately. In Azure, identity is not a security topic bolted on at the end, it is the substrate. Entra ID is a tenant wide directory that exists independently of subscriptions; subscriptions trust a tenant for authentication, and Azure RBAC then authorizes what those identities may do to ARM resources. Note the seam carefully, because it is a favorite interview probe: Entra roles (Global Administrator, User Administrator) govern the directory itself; Azure RBAC roles (Owner, Contributor) govern resources. They are different systems with different assignment surfaces, and confusing them is how people over grant Global Admin to solve a resource permissions problem.

Managed identities are the single most important idea on this rung, and they are the thing that ends the connection string era for.NET shops. A system assigned managed identity is a service principal whose lifecycle is welded to one resource, created with it, deleted with it, never has a password you could leak. A user assigned managed identity is a standalone resource you attach to many things, which is what you want when a fleet of apps needs the same permissions or when the identity must exist before the compute does (a chicken and egg you hit constantly in IaC). Combined with DefaultAzureCredential, which probes an ordered chain of credential sources (environment, managed identity, Azure CLI, Visual Studio), you get one code path that runs unchanged on your laptop and in production. The nuance worth carrying into an interview: that probing chain is a dev convenience feature, and hardened production deployments sometimes pin directly to ManagedIdentityCredential to eliminate fallback ambiguity and probe latency. Without this rung, a Wealth Management shop's audit finding writes itself: SQL passwords sitting in app settings.

Rung 3, Novice Compute, The Menu, and How to Choose.

Cluster: App Service and App Service Plans (the plan is the VM fleet you rent; the apps are tenants on it), deployment slots and slot swaps, scale up vs scale out, the tier ladder (Free, Shared, Basic, Standard, Premium, PremiumV2/V3, with PremiumV4 the current top tier); Azure Functions and its five hosting options (Consumption, Flex Consumption, Premium, Dedicated on an App Service Plan, and Container Apps, hosted), triggers and bindings as declarative I/O, cold starts; Azure Container Apps with its Consumption and Dedicated plans, built on Kubernetes but not exposing it; AKS for when you actually need the Kubernetes API; Virtual Machines and Virtual Machine Scale Sets as the escape hatch; where a.NET app physically lands and what "deploy" means on each.

Handle (L3): Deploy the same ASP.NET Core app three ways, to App Service (with a staging slot and a warmed swap into production), to a Container App from a container image, and as an HTTP triggered Function, and write down for each: cold start behavior, what scaling knob you turned, and what you gave up.

The honest framing of Azure compute is that it is a ladder of decreasing abstraction and increasing control, and most.NET work in an enterprise lands on the top two rungs. App Service (closest AWS analogue: Elastic Beanstalk with a lot more polish) is a managed web host that will run your published.NET app with no container involved; you rent an App Service Plan and the apps on it share its CPU and memory, which is the number one surprise for newcomers, noisy neighbor problems inside your own plan. Deployment slots are the feature to actually understand: a slot is a full sibling app with its own hostname, and a swap is a routing exchange after warm up, giving you near zero downtime deploys and instant rollback. Slot sticky settings (marked as deployment slot settings) stay put during a swap, which is how you keep staging pointed at staging config.

Functions is where the plan choice carries real consequence. Classic Consumption scales to zero and charges per execution but pays for it in cold starts, and Linux Consumption is on a retirement path (Sept 30, 2028) with migration to Flex Consumption as the destination. Flex Consumption is the recommended default serverless plan for new work in 2026, private networking, per instance memory sizing, and always ready instances that blunt cold start. Premium buys pre warmed instances, long executions, and full VNet integration; Dedicated puts functions on an App Service Plan you already own. Container Apps is the middle ground that has quietly become the default answer for microservices in Azure: you bring a container, you get scale to zero (Consumption plan), revisions, traffic splitting, and Dapr, without operating a cluster. Reach for AKS only when you need the Kubernetes API itself, CRDs, operators, an existing Helm estate. Choosing AKS because "microservices" is the most expensive unforced error on this rung: you have bought a full time platform job.

Rung 4, Intermediate Networking and Private Connectivity.

Cluster: Virtual Networks and subnets, address space planning, Network Security Groups (stateful, subnet and NIC scoped) and Application Security Groups; the crucial distinction between service endpoints (traffic to a PaaS service stays on the Microsoft backbone, but the service keeps its public IP and you filter by subnet) and Private Endpoints / Private Link (the PaaS service gets a private IP inside your VNet, and public access can be switched off entirely); VNet integration for outbound traffic from App Service and Functions; Azure Private DNS zones and why a Private Endpoint is useless until DNS resolves to it; the load balancing family, Azure Load Balancer (L4), Application Gateway (L7, regional, with WAF), Azure Front Door (L7, global, edge + WAF), Traffic Manager (DNS level); hybrid connectivity via Site to Site VPN and ExpressRoute.

Handle (L4): Put an Azure SQL Database behind a Private Endpoint, disable its public network access entirely, integrate an App Service into the VNet, and get the app connecting, then break it deliberately by pointing DNS back at the public name and read the failure. That failure is the one you will diagnose for real on a client site.

This rung is where financial services Azure work actually lives, because "no public endpoints" is the compliance posture most regulated shops adopt. The service endpoint vs Private Endpoint distinction is the load bearing idea and a reliable interview discriminator. A service endpoint is an optimization and an access control filter: the storage account or SQL server still has a public DNS name and public IP, you have just told it "only accept traffic sourced from these subnets." A Private Endpoint (closest AWS analogue: an interface VPC endpoint / PrivateLink) is topology: a NIC with a private IP in your subnet, mapped to a specific instance of a specific service, letting you turn public access off outright. Private Endpoints are the answer when a policy says the data must never be reachable from the internet; service endpoints are not.

The trap that follows immediately, and that consumes an astonishing share of real Azure debugging time, is DNS. Creating a Private Endpoint does not change what myserver.database.windows.net resolves to. You need a Private DNS zone (privatelink.database.windows.net) linked to the VNet, and the public name CNAMEs into it. Get that wrong and your app resolves the public IP, hits a firewall that now denies everything, and returns a timeout with no useful error text. Beyond that, know the load balancer decision as a two axis question, global vs regional, and L4 vs L7. Front Door for global HTTP entry with edge caching and WAF; Application Gateway for regional L7 with WAF inside the VNet; Load Balancer for raw TCP/UDP; and it is common and correct to see Front Door in front of Application Gateway rather than as a competitor to it.

Rung 5, Intermediate Data and Storage.

Cluster: Storage Accounts as one resource fronting four services, Blob, Files (SMB, the sleeper feature for lift and shift), Queue, and Table; access tiers (Hot/Cool/Cold/Archive) and lifecycle management; redundancy options (LRS, ZRS, GRS, GZRS) and the fact that geo redundancy is not a read anywhere feature unless you choose the RA variants; SAS tokens vs Entra based data plane RBAC and why the latter is now preferred; the Azure SQL family, SQL Database (fully abstracted PaaS), SQL Managed Instance (single tenant PaaS with near full SQL Server surface), SQL Server on Azure VM (pure IaaS); Cosmos DB with its partition key first design, request unit throughput model, and five tunable consistency levels; Azure Cache for Redis; where Azure Data Factory, Synapse, and Microsoft Fabric sit relative to each other.

Handle (L5): Take a working on prem style.NET app with a SQL Server connection string and move it to Azure SQL Database with Entra token authentication via managed identity, no password anywhere. Then write a one page memo arguing for SQL Database vs Managed Instance for that app, citing the specific features (SQL Agent jobs, cross database queries, linked servers, CLR) that decide it.

The Azure SQL three way choice is the single most contract relevant topic in this guide, because a Wealth Management shop is nearly always migrating a SQL Server estate rather than starting clean. Azure SQL Database is fully abstracted PaaS: there is no server you administer as an OS concept, it is the fastest path to production, and it is right for cloud native applications that don't depend on instance scoped SQL Server features. Azure SQL Managed Instance is still PaaS but single tenant with dedicated resources and near full SQL Server compatibility, SQL Agent, cross database queries, linked servers, Service Broker, which makes it the standard lift and shift target when the application was written against a real SQL Server and nobody has budget to rewrite it. SQL Server on an Azure VM is IaaS: you own patching, HA, and backups, and you take it when you need absolute control or a version/feature the PaaS tiers don't offer. The migration conversation is almost always "how much rework does Managed Instance save us versus what SQL Database costs us to accommodate," and being able to run that conversation cleanly is worth more than memorizing tier names.

On the analytics side, keep the positioning current and calibrated. Azure Data Factory is a point solution ETL/ELT orchestrator; it fully exists, is fully supported and sold, and has no announced retirement, but Microsoft's new investment since mid 2024 goes to Fabric Data Factory inside Microsoft Fabric, the converged SaaS analytics platform (OneLake plus unified compute across Power BI, Data Factory, Data Engineering, Data Science, and Real Time Intelligence). Fabric has been described by Microsoft leadership as effectively the next version of Synapse, an architectural evolution that trades infrastructure control for platform unification, not a like for like replacement of every Synapse capability. The correct, defensible sentence in an interview is "ADF and Synapse aren't deprecated; Fabric is where new capability ships." Saying "ADF is dead" is wrong and will be corrected by anyone who runs one. See data engineering warehousing if the role turns out to lean that direction.

Rung 6, Intermediate Infrastructure as Code and Deployment.

Cluster: ARM JSON templates as the native deployment format (supported, not deprecated, but not something you hand author today); Bicep as Microsoft's recommended authoring layer, a domain specific language that transpiles to ARM JSON, with modules, parameters, and existing references; Terraform's AzureRM provider for multi cloud shops; what a deployment actually does, a declarative PUT of desired state at a scope, with incremental (default) vs complete mode and the sharp edge that complete mode deletes resources absent from the template; what if / plan previews; deployment stacks; Azure DevOps Pipelines (YAML) vs GitHub Actions; service connections and Workload Identity Federation replacing secrets; environments, approvals, and gates.

Handle (L6): Author a Bicep module that deploys an App Service Plan, an App Service with a system assigned identity, and a Key Vault with a role assignment granting that identity secret read, then deploy it from a pipeline whose service connection uses Workload Identity Federation, not a stored secret. Run first and read the diff before you apply.

The IaC position to hold is nuanced, not tribal. ARM JSON is not deprecated and still runs everything, but Microsoft's docs, tooling, and feature investment are Bicep first, and nobody starts new hand written ARM JSON in 2026. Bicep is the right choice for Azure only teams: it tracks new Azure services close to GA because it compiles to the same ARM types the platform ships, and it removes JSON's worst ergonomics (no more string soup). Terraform is the right choice when the shop is multi cloud or has already standardized on it, and the tradeoff to name is that the AzureRM provider can lag Azure's newest service launches, qualitatively, by some weeks, where Bicep does not. Say it that way and you sound like someone who has shipped both; don't quote a number you can't source.

The deployment semantics half of this rung is where production incidents come from. An ARM deployment is a declarative submission at a scope (usually a resource group), and incremental mode, the default, leaves untouched anything not mentioned. Complete mode deletes resources in that resource group that aren't in the template, enormously useful for drift control and enormously dangerous the first time someone runs it against a shared group. Always first. On the pipeline side, Azure DevOps is alive and actively developed in 2026, Microsoft runs a deliberate dual platform posture where GitHub gets the AI native investment and Azure DevOps remains the enterprise/hybrid backbone, and a financial shop is very likely running it. Know the real, narrow retirements so you're not caught flat: public projects are retiring (existing ones auto convert to private in 2027), global Personal Access Tokens are fully decommissioned Dec 1, 2026 in favor of scoped PATs or, better, Entra Workload Identity Federation, and the Azure DevOps issuer in WIF service connections retires July 1, 2027. See cicd pipelines and terraform.

A minimal Bicep pair: the plan is the rented compute, the site is the tenant on it, and the identity block is what removes secrets from the app.

Rung 7, Advanced Observability.

Cluster: Azure Monitor as the umbrella platform; Log Analytics workspaces as the query and storage backend, with Kusto Query Language (KQL) as the interface; Application Insights as the APM layer for application telemetry, now workspace based (its data lives inside a Log Analytics workspace); the platform tables you actually query, requests, dependencies, exceptions, traces, customEvents, AzureDiagnostics, AppTraces; metrics (pre aggregated, cheap, fast) vs logs (rich, queryable, costly) vs distributed traces; the operation ID as the correlation spine across services; sampling and why your exception counts lie if you ignore it; alert rules, action groups, and dynamic thresholds; availability tests; workbooks and dashboards; OpenTelemetry as the instrumentation path for.NET.

Handle (L7): Instrument a two service.NET app with Application Insights, generate a failing request that crosses the service boundary, then find it in the Application Map and write a KQL query that joins requests to dependencies on operation Id to show the failing downstream call and its duration percentile.

Observability separates people who can build on Azure from people who can operate on it. The structural fact to get right is the three way relationship: Azure Monitor is the platform brand, Log Analytics is the store and query engine, and Application Insights is the application telemetry product that writes into a Log Analytics workspace. The historical wrinkle matters for reading old material: classic, non workspace based Application Insights was fully retired on February 29, 2024, so anything treating classic App Insights as current, or as a migration still ahead of you, is stale, that transition is long finished. A separate and much narrower deprecation is live: Application Insights URL Ping Tests retire September 30, 2026, so new availability monitoring should use standard tests.

KQL is the skill, and it is learnable in an afternoon and valuable for years. It reads left to right as a pipeline, and its ergonomics are closer to LINQ or a shell pipe than to SQL, which, for a C developer, is a genuine head start. The habit to build is going from an alert to evidence without leaving the query editor: filter by time, summarize by dimension, then drill to the individual operation. Understand sampling before you trust a count: Application Insights adaptively samples under load and stores an itemCount so aggregations can be corrected, but naive count on a sampled dataset understates reality. See opentelemetry and slos and alerting.

Failed requests joined to their downstream dependency calls, the query that answers "is it us or is it them?"

Rung 8, Advanced Security and Governance.

Cluster: Azure Key Vault (secrets, keys, certificates), the RBAC vs legacy access policy permission models, Key Vault references from App Service so secrets never enter app settings, the AddAzureKeyVault configuration provider mapping into IConfiguration, soft delete and purge protection, vault firewalls and why they demand VNet integration to work with your app; Azure Policy, definitions, initiatives, effects (Audit, Deny, DeployIfNotExists, Modify), assignment at management group scope, and remediation tasks; the Cloud Adoption Framework lifecycle (Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage) and landing zones; Microsoft Defender for Cloud, secure score, and regulatory compliance dashboards; resource locks; Privileged Identity Management for just in time elevation; network isolation as a compliance posture.

Handle (L8): Write and assign an Azure Policy at a management group scope that denies creation of any storage account allowing public blob access, then attempt to create one and capture the exact denial. Separately, move an app's connection string into Key Vault and prove via the app's configuration that nothing sensitive remains in app settings, and that per environment vaults limit blast radius.

Governance in Azure is the answer to a question a regulated shop asks constantly: "how do we make the wrong thing impossible rather than merely forbidden?" Azure Policy is that mechanism, and it is more powerful than most newcomers assume because of the DeployIfNotExists effect, a policy can not only block noncompliant resources but automatically deploy the missing diagnostic setting, backup configuration, or tag. Assign at management group scope and inheritance carries it across every subscription beneath, which is exactly why rung 1's hierarchy mattered. Pair this with the Cloud Adoption Framework, whose landing zone concept lives in the Ready stage: an Azure landing zone is one platform landing zone, typically one per Entra tenant, owning identity, connectivity, and management, plus multiple application (workload) landing zones, one or more per workload. That split is the vocabulary a consultant is expected to use on day one.

Key Vault deserves its own attention because it is where.NET meets Azure security concretely. The pattern is: app has a managed identity, identity holds a data plane role on the vault, the app's configuration provider pulls secrets at startup, and the connection string never exists in source control, a pipeline variable, or app settings. Two operational realities to carry: vault firewalls mean that locking a vault to a VNet requires the app's outbound traffic to actually come from that VNet (rung 4's VNet integration), or secret resolution silently fails at startup; and per application, per environment vaults are the recommended shape, because a single shared vault makes every app's blast radius the whole estate. Soft delete and purge protection are on by default for good reason, the failure mode they prevent is a deleted vault taking a production certificate with it. See secrets management and threat modeling.

Governance flows down the hierarchy; secrets flow sideways through identity, never through configuration.

Rung 9, Expert Reliability, Scale, and Cost.

Cluster: How Azure states SLAs per service and how a composed SLA multiplies down across a dependency chain; availability zones (in region, independent power/cooling/network) vs region pairs (cross region, with sequenced platform updates) vs paired region independent services; zone redundant vs zonal deployment; DR patterns, backup and restore, active passive with warm standby, active active, and the RTO/RPO vocabulary that decides between them; failover for stateful services (Azure SQL auto failover groups, storage account failover) and why the database, not the app tier, dictates your DR story; autoscale rules on App Service and VMSS, and Container Apps scale rules including scale to zero; the cost model, pay as you go vs Reserved Instances vs Savings Plans vs Spot, Azure Hybrid Benefit for Windows/SQL licenses, egress charges, and reading Cost Analysis by tag; budgets and anomaly alerts.

Handle (L9): Take a real three tier design, write out each component's stated SLA, multiply the chain, and show the number to yourself. Then change one component to zone redundant and recompute. Separately, open Cost Analysis on a real subscription, group by resource group and by tag, and name the top three line items and what you would do about each.

The composed SLA arithmetic is the fastest way to grow up as a cloud architect, because it converts marketing numbers into engineering constraints. When a request must traverse a gateway, an app tier, a database, and a cache, and each has its own availability figure, the end to end availability is roughly the product of them, dependencies in series multiply, and the number gets worse with every hop you add. That single fact reframes architecture: redundancy for a component in the critical path improves the chain, but adding another required dependency degrades it. It also arms you against the most common design smell, a "highly available" system whose availability is capped by one non redundant component nobody costed.

Zones versus regions is the other durable distinction. Availability zones protect against a datacenter level failure inside one region with synchronous friendly latency, and for most enterprise workloads zone redundant PaaS is the correct default, it's often a checkbox rather than an architecture. Region pairs protect against a regional failure but impose real distance latency, which forces asynchronous replication and therefore a nonzero RPO; that's an application design decision, not an infrastructure toggle. On cost, keep it qualitative and structural: reservations and savings plans trade flexibility for a substantial discount over pay as you go and are the right lever once a workload's baseline is stable; Spot trades availability for a deep discount and belongs only on interruptible work; Azure Hybrid Benefit is often the largest single saving available to a Windows/SQL shop and is routinely left on the table. The habit that matters more than any of them is tagging discipline from rung 1, you cannot allocate what you cannot group. See cloud cost finops and sre reliability engineering.

Rung 10, Master Architect Judgment.

Cluster: The Well Architected Framework's five pillars, Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency, applied as a tradeoff instrument rather than a checklist (and note: it is five, despite blog content that inflates the count); PaaS vs IaaS as an organizational capability question, not a technical one; subscription and landing zone topology as an org chart rendered in ARM; the migration engagement's real shape, assessment, the 5 Rs decision per workload, sequencing by risk, and the political constraints that outrank the technical ones; how to read an unfamiliar Azure estate fast; how to be useful in week one without breaking anything or insulting the incumbent design.

Handle (L10): Given an unfamiliar subscription, produce a one page estate map in under two hours: resource groups and what they mean, the identity model (who has Owner and at what scope), where the data is and how it's reached, how deployments happen, and the top three risks ranked with a first 90 days recommendation for each. Then defend one deliberate WAF tradeoff you'd accept and say which pillar you're spending from.

The pillars only become useful when you notice they conflict. Zone redundant everything raises Reliability and lowers Cost Optimization. Locking every service behind Private Endpoints raises Security and lowers Operational Excellence, because now every developer needs VPN or jump box access to debug anything. Aggressive autoscale raises Performance Efficiency and complicates Reliability, because scale events are themselves a failure mode. A senior engineer says "we should be well architected." An architect says "we are deliberately spending Cost Optimization to buy Reliability here, because this system moves client money and a four hour outage is a regulatory conversation." Naming which pillar you're drawing from, and who signed off, is the whole skill.

The PaaS versus IaaS decision is the one people most often get technically right and organizationally wrong. PaaS is not simply better; it trades control for reduced operational surface, and that trade only pays if the organization can actually absorb it. A shop with a deep Windows server operations team, an on prem derived compliance regime, and an application with instance scoped SQL Server dependencies may rationally land on Managed Instance and VMs rather than SQL Database and Container Apps, and telling them otherwise in week one makes you the consultant nobody listens to in week four. On a migration engagement your leverage comes from sequencing: find the workload where a visible win is cheap, ship it, and buy the credibility to argue the harder ones. Meanwhile, read the estate through its seams, the identity model tells you how mature the governance is, the resource group naming tells you whether anyone owns the topology, and the deployment pipeline tells you what the team can safely change. Those three reads, done fast, are what "useful in week one" actually means. See system design and cloud native architecture.


Part 4. High Level Lesson.

Azure High Level Lesson: The Whole Ladder in One Sitting.

Orientation.

You already know cloud. You've shipped on AWS. You know what a VPC is, what IAM does, what an ALB is for. This file is not going to re teach cloud computing, it's going to teach you Azure's names and shapes, because Azure will not use any of AWS's words, even when the underlying idea is nearly identical. Where a clean AWS analogue exists, it's named inline in a parenthetical, once, so you can hang the new label on a peg you already own. This is not an AWS vs Azure comparison guide, Azure is the subject, AWS is just your existing scaffolding.

The context that matters: you're aiming at a.NET Core / Azure Developer contract inside a Wealth Management shop. That means three things bias everything below. First, regulated industry gravity, expect Key Vault, Azure Policy, and network isolation to matter more than they would at a scrappy startup. Second.NET native tooling, Azure and.NET are built by the same company, so the SDKs, the identity story (DefaultAzureCredential), and the deployment story (App Service, Azure DevOps) are unusually well integrated compared to other clouds. Third, this is very likely a brownfield environment, existing subscriptions, existing landing zones, existing conventions you'll inherit rather than design. Lesson 10 is written specifically for that reality.

Ten parts follow, one per rung of the ladder, each a real teaching unit, intuition, mechanism, the thing you'd actually do. Read them in order once, then use the "how to use this on a call" section at the end as your live cheat sheet.

Part 1, The Resource Model and How You Touch Azure.

The hierarchy: four boxes nested inside each other.

Everything in Azure lives inside a strict nesting: Tenant becomes Management Group becomes Subscription becomes Resource Group becomes Resource. Get this shape into your head first, because every permission, every policy, and every bill traces up this chain.

A tenant is your organization's identity boundary, one Microsoft Entra ID directory (see Part 2), created when your org first signed up for any Microsoft cloud service. There is exactly one root management group per tenant, automatically. You will rarely create or touch a tenant directly in day to day work; it's the outermost shell.

A management group is a pure governance container, it exists only to let policies and role assignments cascade down to everything beneath it. It cannot hold a resource directly (no clean AWS analogue; closest is applying a Service Control Policy across an AWS Organization, but SCPs are guardrails only, while management groups also carry RBAC inheritance). A regulated shop typically has a small tree of these: something like a root, then "Platform" and "Landing Zones" branches, each subdivided further. You'll see this tree in Lesson 8 and Lesson 10 in more depth.

A subscription is the actual billing and scale boundary, think of it as the container that owns quota limits, cost reports, and often maps to an environment or a business unit (a "Prod" subscription, a "Dev" subscription). It's the closest Azure concept to an AWS account, though subscriptions are lighter weight and org designed to be plentiful, mature Azure estates often have dozens.

A resource group is the unit you'll interact with constantly. It's a logical bucket, no inherent network or security boundary, that groups resources meant to be managed and deleted together (there's no single clean AWS analogue; it's closest to a tag scoped CloudFormation stack, minus the templated deployment semantics). Convention: one resource group per application per environment. Delete the resource group, and everything inside it goes with it, which makes it Azure's most dangerous "select all, delete" button and also its most useful cleanup tool for a throwaway dev environment.

A resource is the leaf: a specific VM, a specific Storage Account, a specific SQL Database. Every resource has a Resource ID, a fully qualified path that looks like, and that ID is the addressing scheme for RBAC scope, for policy scope, and for cross resource references in templates. When you see a resource ID in a Bicep file or an error message, read it right to left: resource, resource group, subscription.

Caption: the one hierarchy every RBAC scope, policy assignment, and bill rolls up through.

ARM: the one control plane underneath everything.

Whether you click in the Azure Portal, run az CLI commands, run Azure PowerShell cmdlets, or deploy a Bicep template, every single one of those paths ends up as an HTTPS call to the Azure Resource Manager (ARM) REST API. ARM is the single control plane for the entire platform, there is no back door where the Portal does something the CLI can't see or vice versa. This matters practically: if a colleague configured something by clicking around the Portal, you can always find the equivalent JSON by hitting "Export template" on that resource, or by querying its Resource ID directly with. Nothing is Portal only.

ARM itself doesn't know how to create a "storage account" or a "virtual machine", that knowledge lives in Resource Providers, each namespaced like Microsoft.Compute, Microsoft.Storage, Microsoft.Sql, Microsoft.Web. A resource provider is registered per subscription (usually auto registered on first use, but in a locked down regulated subscription you may find yourself needing to explicitly before a new resource type will deploy). When a deployment fails with something like "the subscription is not registered for this resource type," this is the mechanism to think about.

Regions and availability zones.

A region is a geographic Azure datacenter cluster (East US, West Europe). Most regions with sufficient scale offer availability zones, physically separate datacenter groups within the region, each with independent power and networking, so a zone level failure doesn't take down the whole region. Not every region has zones; when you're picking a region for a production regulated workload, checking zone support is a real design decision (Lesson 9 goes deep on this for SLA math). Some services also come in paired regions, a pre defined partner region used for platform level disaster recovery and staged rollout of Azure's own updates.

How you actually touch it: three doors, one house.

The Azure Portal is the GUI, fine for looking, dangerous as your only deployment method because it produces no repeatable artifact. The Azure CLI (az) is cross platform, scriptable, and the most common day to day tool; commands read as, e.g. Azure PowerShell (the Az module) does the same thing with PowerShell verbs and cmdlet naming, in a.NET/Windows shop you may find PowerShell is the house style, especially for Azure DevOps pipeline tasks. Pick whichever the team already uses; they're equally capable, just different syntax over the same ARM calls.

Naming and tagging: the discipline that saves you later.

Azure has real naming constraints (length limits, allowed characters, and critically, some resource types like Storage Accounts require globally unique names across all of Azure, not just your subscription). Microsoft publishes recommended abbreviations ( for resource group, st for storage account, for virtual network) and a scheme of. In a regulated shop, expect this to be enforced by Azure Policy (Part 8), not just convention.

Tags are key value metadata attached to almost any resource or resource group (, ). Tags are how cost gets attributed when many teams share subscriptions, and how automated cleanup scripts identify what's safe to touch. Set tags at resource group creation time and inherit them down where the platform allows, retrofitting tags across hundreds of orphaned resources is a real, no fun task you want to avoid inheriting.

Lesson file: L01, The Resource Model and How You Touch Azure

Part 2, Identity Is the Foundation: Entra ID, RBAC, and Managed Identities.

The rename you must get right.

Microsoft Entra ID is the current name for what was Azure Active Directory (Azure AD) until the 2023 rebrand. The underlying service, APIs, tokens, and configuration are unchanged, this was a naming and branding shift, not a re architecture. Saying "Azure AD" in an interview in 2026 reads as dated. Also know that "Microsoft Entra" is now an umbrella brand covering a family of identity and network access products (Entra ID, Entra ID Governance, Entra Permissions Management, Entra Private Access, and more), Entra ID is one product under that umbrella, the directory service specifically, not a synonym for the whole family. In casual conversation people say "Entra ID" or just "Entra" for the directory; be precise on a call.

Every tenant (Part 1) is backed by exactly one Entra ID directory. Users, groups, and registered applications all live here. This is the identity plane every other Azure security concept is built on top of.

App registrations, service principals, and the app/SP split.

When an application (not a human) needs to authenticate to Azure, a web API calling another API, a CI pipeline calling ARM, you register it in Entra ID as an App Registration, which defines its identity, its required permissions (scopes), and how it proves who it is (a client secret or certificate). The App Registration itself is a template; the actual security principal object that gets granted permissions in a given tenant is the Service Principal, think of the App Registration as the class and the Service Principal as the instance. In a multi tenant SaaS scenario a single App Registration can spawn a Service Principal in each customer tenant that installs it; in the far more common single tenant enterprise case, you'll mostly experience the two as one unit and not dwell on the distinction, until you hit a bug where an app works in one tenant and not another, at which point the split explains why.

RBAC: roles assigned at a scope, and inheritance flows down.

Azure's Role Based Access Control (RBAC) grants a security principal (a user, a group, a service principal, or a managed identity) a role (a bundle of permitted actions, Reader, Contributor, Owner, or a fine grained built in like ) at a scope (any node in the Part 1 hierarchy: management group, subscription, resource group, or a single resource). The critical mechanic: permissions granted at a higher scope flow down automatically. Grant Contributor at the subscription, and it applies to every resource group and resource beneath it, with no separate step. This is exactly why the management group tree exists, assign a security relevant role once at the top of a branch, and every subscription under it inherits it, no per subscription repetition.

This inheritance is a common real world debugging trap: someone can't understand why they have access to a resource nobody granted them access to directly, check every scope above it in the chain, because one of them is where the grant actually lives.

Control plane vs. data plane, the split that trips people up.

This is one of the more important Azure specific mental models. The control plane is "can you manage the existence and configuration of the resource", create a Storage Account, change its SKU, delete it, and it's governed by ARM level RBAC roles like Contributor. The data plane is "can you read/write the data inside the resource", read a blob, run a SQL query, and for many services this is governed by a separate set of data plane RBAC roles  or by the resource's own auth mechanism entirely. Having Contributor on a Storage Account does not automatically let you read the blobs inside it if the account is configured for Entra based data plane auth, control plane access and data plane access are deliberately decoupled. When someone says "I have Owner on the resource group but I can't read the secret," this split is almost always the answer.

Managed identities: the credential you never see.

A managed identity is an identity Azure automatically creates and manages for a resource (an App Service, a Function App, a VM) so that resource can authenticate to other Azure services without you ever handling a stored secret. There are two flavors: a system assigned managed identity is created and destroyed with the lifecycle of that one resource (one to one, dies when the resource is deleted); a user assigned managed identity is a standalone Azure resource in its own right that you can attach to multiple resources at once and manage independently of any of their lifecycles. Choose system assigned for the simple case of "this one App Service needs to read this one Key Vault." Choose user assigned when several resources need to share the same identity and permission set, or when you need the identity to outlive any single resource's redeploy.

In.NET code, the way you actually consume this is DefaultAzureCredential from the Azure.Identity package, it's a credential chain object that tries a sequence of authentication methods (environment variables, managed identity, Visual Studio sign in, Azure CLI sign in, and more) until one succeeds. This is what lets the exact same code authenticate via your developer identity on your laptop and via the App Service's managed identity once deployed, with zero branching logic:

Worth knowing for production hardening: DefaultAzureCredential's convenience comes from probing multiple credential sources in sequence, which adds latency and a sliver of ambiguity about which credential actually got used. Production code sometimes pins directly to ManagedIdentityCredential once the deployment target is fixed, trading dev/prod code parity for a faster, unambiguous auth path.

Lesson file: L02, Identity Is the Foundation: Entra ID, RBAC, and Managed Identities

Part 3, Compute: The Menu, and How to Choose.

Azure's compute menu is wide, and the honest skill here isn't memorizing every option, it's knowing which one a.NET web app or API actually lands on, and why.

App Service: the default for a.NET web app or API.

App Service is Azure's managed PaaS for web apps and APIs, you give it a container image or your published code, and it handles the OS, the runtime, patching, TLS, and scaling underneath (no clean single AWS analogue; closest is Elastic Beanstalk, though App Service is more deeply integrated with the rest of Azure's identity and networking story). You provision an App Service Plan first, this is the actual VM backed capacity (a SKU and instance count) that one or more App Services then run on top of; multiple apps can share one plan to share cost, or each get their own plan for isolation.

Plan tiers run Free, Shared, Basic, Standard, and Premium (now at PremiumV4, the current top tier as of late 2025, alongside the still common PremiumV3), climbing tiers buys you more compute, custom domains, staging slots, autoscale, and VNet integration. For a Wealth Management.NET API this is very likely your default landing spot unless there's a specific reason to go lower level.

Deployment slots are a genuinely excellent feature worth knowing cold: a slot is a fully live, separately addressable copy of your app running under the same App Service Plan. You deploy your new build to a "staging" slot, smoke test it against production data and production config, then swap, Azure re routes traffic by swapping the slots' routing, essentially instantly, with the old production build now sitting in the staging slot as an instant rollback target. This is blue green deployment as a built in platform feature rather than something you build yourself.

Azure Functions: event driven and serverless, with a hosting plan decision inside it.

Azure Functions is Azure's serverless compute, you write a function, it runs in response to a trigger (HTTP request, queue message, timer, blob upload) and you don't manage any server at all in the simplest tier. But "Functions" isn't one hosting model, it's a function app running on top of one of several plan choices, and this is a real decision point: Consumption is the classic scale to zero, pay per execution plan (its Linux variant is retiring in 2028, migrating toward Flex); Flex Consumption is Microsoft's current recommended default for new serverless workloads, it adds private networking support, per instance memory sizing, and always ready instances to cut cold start latency, while keeping scale to zero economics; Premium gives you pre warmed instances, much longer execution limits, and full VNet integration for latency or network sensitive work; Dedicated runs functions on a regular App Service Plan when you want them co located with predictable capacity you already own; and Container Apps hosted Functions run inside Container Apps' environment when that's already your platform of choice. For a fresh 2026 project, default to Flex Consumption unless you have a specific reason (existing VNet integration setup, predictable steady load) to pick something else.

Container Apps: managed Kubernetes flavored compute without owning Kubernetes.

Azure Container Apps runs containers with Kubernetes style concepts, revisions, scaling rules, service discovery, Dapr integration, without you ever touching a Kubernetes API or managing nodes (closest AWS analogue is Fargate: containers without cluster management, though Container Apps' scaling model and Dapr integration go further than Fargate does out of the box). It comes in two plan types: Consumption, serverless and scale to zero like Functions' Consumption plan, billed per use; and a Dedicated plan for workloads that want reserved, predictable capacity instead of pure pay per use. This is a strong fit for microservices or background workers that want container packaging without the operational weight of a full cluster.

AKS: when you actually need Kubernetes.

Azure Kubernetes Service (AKS) is managed Kubernetes, Azure runs the control plane, you manage the node pools and everything you deploy onto them. Reach for this when you genuinely need Kubernetes primitives (custom operators, complex multi team multi namespace governance, existing Helm based tooling) rather than by default, it is real operational surface area compared to Container Apps, and a regulated shop adopting it takes on real ongoing platform team responsibility.

VMs and VMSS: full control, full ownership.

Virtual Machines and Virtual Machine Scale Sets (VMSS) are Azure's IaaS floor, you own the OS, patching, and everything above it, in exchange for maximum compatibility and control (direct AWS EC2 / Auto Scaling Group analogue). This is where SQL Server on Azure VM (Part 5) lives, and where you land when a workload genuinely can't be re platformed onto PaaS, a legacy Windows service with hard OS dependencies, for instance.

Caption: the practical decision path from "I have a.NET workload" to a compute choice.

Lesson file: L03, Compute: The Menu, and How to Choose

Part 4, Networking and Private Connectivity.

VNets and subnets: your private address space.

A Virtual Network (VNet) is your isolated private IP address space in Azure (direct AWS VPC analogue), carved into subnets the same way you'd expect. Network Security Groups (NSGs) are stateful allow/deny rule sets attached to a subnet or a network interface, Azure's security group and NACL equivalent rolled into one construct rather than AWS's two tier split.

The real conceptual leap: how PaaS services get into your private network.

Here's where Azure's networking story diverges meaningfully from an IaaS first mental model, because most of what you'll deploy is PaaS (App Service, Storage, SQL Database), services that live outside your VNet by default, reachable over the public internet unless you deliberately pull them in. There are two mechanisms for that, and confusing them is a common and costly mistake:

A service endpoint extends your VNet's identity to a PaaS service over Azure's backbone network, traffic still ultimately reaches the service's public endpoint, but it's restricted to originating from your VNet and never crosses the open internet. It's a firewall rule level improvement, not a network topology change.

A Private Endpoint (built on Private Link) is fundamentally different: it provisions an actual network interface with a private IP address inside your VNet, and that private IP maps directly to the specific PaaS resource instance. The service's public endpoint can then be disabled entirely. This is the pattern a regulated shop wants for anything holding sensitive data, Key Vault, SQL Database, Storage, because it removes the public attack surface, not just restricts who's allowed at it. Pair this with a Private DNS zone (linked to your VNet) so that the service's normal hostname resolves to the private IP instead of its public one, without this DNS piece your app code still thinks it's talking to a public endpoint even though a private path now also exists, and can end up routing the wrong way.

VNet integration (distinct from Private Endpoints) is the mechanism that lets compute inside App Service or Functions, which, remember, is platform managed infrastructure outside your VNet, route its outbound traffic through your VNet, so it can reach resources behind Private Endpoints or on prem systems over a VPN. Private Endpoints control inbound reachability to a service; VNet integration controls where your PaaS compute's outbound calls go. You typically need both configured together for a fully private App Service to SQL Database path.

Load balancing and edge, three layers deep.

Azure Load Balancer operates at layer 4 (TCP/UDP), fast, protocol unaware, regional. Application Gateway operates at layer 7 (HTTP/HTTPS), path based routing, SSL termination, and it can run as a Web Application Firewall (WAF) to filter malicious request patterns, scoped to a region. Azure Front Door is Azure's global edge and CDN layer, it sits in front of multiple regional backends, does global load balancing and failover, and can also run WAF rules at the edge before traffic ever reaches a region. The mental shorthand: Load Balancer for raw regional TCP, App Gateway for regional HTTP aware routing, Front Door for global entry point plus CDN.

Hybrid connectivity.

VPN Gateway gives you an encrypted tunnel over the public internet between your VNet and an on prem network or another VNet, cheaper, simpler, adequate for moderate throughput. ExpressRoute gives you a private, dedicated circuit through a connectivity provider that never touches the public internet at all, higher bandwidth, more predictable latency, and the expected choice for a Wealth Management shop's serious production hybrid connectivity, though it comes with real provisioning lead time and cost that VPN Gateway doesn't.

Lesson file: L04, Networking and Private Connectivity

Part 5, Data and Storage: Storage Accounts, the Azure SQL Family, and Beyond.

Storage Accounts: one resource, four services underneath.

A Storage Account is the umbrella resource that provisions up to four sub services: Blob storage (unstructured object storage, the direct S3 analogue), Files (fully managed SMB/NFS file shares you can mount like a network drive, no clean single AWS analogue; closest is EFS but with native SMB support), Queue storage (simple, cheap message queuing, a lighter weight cousin of SQS, see Part 6/message queue guides for when you'd reach for a fuller message broker service instead), and Table storage (a NoSQL key value store, DynamoDB's simpler cousin).

Blob storage has access tiers, Hot, Cool, Cold, and Archive, trading storage cost against retrieval cost and latency; archive tier is dramatically cheaper to store in exchange for rehydration taking hours, which matters for anything with a compliance driven long term retention requirement (very relevant in Wealth Management). Storage Accounts also have redundancy options that trade cost for durability and availability scope: LRS (Locally Redundant Storage, copies within one datacenter), ZRS (Zone Redundant, copies across availability zones in one region), GRS/GZRS (Geo Redundant, adds asynchronous replication to a paired region), and RA GRS/RA GZRS which additionally allow read access to that secondary region's copy.

Authentication to blob data has two real paths, and the direction of travel matters for an interview answer: Shared Access Signatures (SAS) are time boxed, scope limited tokens baked into a URL, simple, but a leaked SAS token is a live credential until it expires, with no per identity audit trail. The modern preferred path is Entra ID data plane RBAC, granting a managed identity or user a role like scoped to the account or even a container, so access is tied to a real identity, is centrally revocable, and shows up in Entra's audit logs. Default to Entra RBAC for anything new; treat SAS tokens as a narrow tool for cases like handing a short lived signed URL to an external, non Azure identity consumer.

The Azure SQL family: three distinct products, not three tiers of the same thing.

This is a durable, real distinction, not marketing fluff, and it comes up constantly in a.NET shop:

Azure SQL Database is fully abstracted PaaS, there's no "server" you manage as an OS concept at all, just a database endpoint. Fastest path to production, best fit for a cloud native app with no dependency on on prem SQL Server specific features like SQL Agent jobs or cross database queries.

Azure SQL Managed Instance is also PaaS, but single tenant with dedicated underlying resources, and it offers near full SQL Server compatibility, SQL Agent, cross database queries, linked servers, the works. This is the standard target when migrating an existing on prem SQL Server database with minimal rework; if a Wealth Management shop is mid migration off legacy on prem SQL Server, expect Managed Instance to be the destination, not SQL Database.

SQL Server on Azure VM is full IaaS, you own the OS, patching, backups, and HA configuration yourself, on top of a VM. Maximum control and compatibility, maximum operational burden. Reach for this only when even Managed Instance's compatibility ceiling isn't enough.

Caption: the three way SQL family choice, framed as a migration decision.

Beyond relational: Cosmos DB and Cache for Redis.

Azure Cosmos DB is a globally distributed, multi model NoSQL database with tunable consistency levels and multiple API surfaces (SQL/Core, MongoDB compatible, Cassandra compatible, and more), reach for it when you need global low latency reads/writes across regions or a flexible document model, not as a default replacement for relational data. Azure Cache for Redis is managed Redis, the standard choice for a distributed cache, session store, or rate limiter in front of a.NET app (see this library's caching guide for general Redis patterns that apply unchanged here).

Where ADF, Synapse, and Fabric sit, don't call any of them dead.

Azure Data Factory (ADF) is a point solution ETL/ELT orchestration service, still fully supported and sold, but receiving essentially no new feature investment. Microsoft Fabric is where Microsoft's actual R&D investment has gone since mid 2024, a converged SaaS analytics platform (internally described by a Microsoft VP as effectively "the next version of Synapse," an evolution rather than a like for like swap) unifying Power BI, Data Factory, Data Engineering, Data Science, and Real Time Intelligence workloads over a shared storage layer called OneLake. Fabric Data Factory is the module inside Fabric that inherits ADF's job but gets the new capabilities (mirroring, copy jobs, enhanced monitoring) that classic ADF does not. The correct framing for an interview: don't say ADF or Synapse are deprecated, say new investment goes to Fabric, and if you're greenfield designing a new data platform today, Fabric is where you'd start.

Lesson file: L05, Data and Storage

Part 6, Infrastructure as Code and Deployment.

Three authoring layers for the same underlying ARM engine.

Every IaC path in Azure ultimately compiles down to and is executed by the same ARM engine from Part 1, the choice is which authoring language you write in.

ARM JSON templates are the original, raw format ARM understands natively. Still fully supported, not deprecated, but verbose, hard to hand write, and not something you'd choose to author fresh today; you'll mostly meet it as the compiled output of something else, or in an old codebase.

Bicep is Microsoft's own domain specific language that compiles down to ARM JSON, and it is now the explicitly recommended authoring layer for native ARM deployments, far more concise than JSON, with real type checking, modules, and first class support that tends to land for brand new Azure resource types closest to their GA date, because Bicep and ARM ship from the same team. A minimal Bicep resource block:

Terraform, via the AzureRM provider, is the choice for multi cloud shops or orgs that already standardized on Terraform elsewhere, it manages Azure and other providers through one consistent workflow and state model. The honest tradeoff: the AzureRM provider can lag behind brand new Azure service launches by some weeks compared to Bicep, since it's built and maintained on a different cadence than Azure's own tooling.

Interview ready framing: Bicep for an Azure only team wanting day one support for new Azure resources; Terraform for multi cloud or existing organizational standardization; raw ARM JSON is legacy but supported, not something you'd hand author new.

Incremental vs. complete deployment mode, and what if.

ARM deployments run in one of two modes. Incremental (the default) adds or updates the resources defined in your template but leaves any other existing resources in the resource group untouched. Complete mode does the opposite, anything in the resource group not described in your template gets deleted. Complete mode is powerful for true declarative state enforcement and genuinely dangerous if your template is incomplete; running with against a resource group that has manually created resources you forgot to codify will delete them.

The safety net is (or the Bicep/Terraform equivalent plan step), it dry runs the deployment and reports exactly what would be created, modified, or deleted, without touching anything. Never run a Complete mode deployment against a shared or production resource group without a what if pass first; treat this as close to a non negotiable habit.

CI/CD: Azure DevOps and GitHub Actions, both real, both current.

Azure DevOps Pipelines is Microsoft's own CI/CD platform, and, despite periodic speculation, it is not being retired or deprecated in favor of GitHub. Microsoft's actual posture is a genuine dual platform strategy: GitHub gets the newest AI native tooling investment and is positioned as the open source facing hub, while Azure DevOps remains the supported enterprise/hybrid pipeline backbone, still receiving real features (Managed DevOps Pools with Spot VM backed agent cost savings, for one). In a Wealth Management enterprise shop, expect Azure DevOps Pipelines to be the incumbent, not something being phased out.

That said, there are real, specific, narrow deprecations worth knowing so you're not caught flat footed: Public Projects are retired (existing ones auto convert to private by 2027); Global Personal Access Tokens are fully decommissioned December 1, 2026, meaning by the time you're likely interviewing, any legacy pipeline still authenticating with a global PAT is already broken or urgently needs migrating to scoped PATs or, better, Entra Workload Identity Federation; and the Azure DevOps issuer specifically inside Workload Identity Federation service connections is retiring July 1, 2027.

GitHub Actions is the alternative, YAML defined workflows triggered on repo events, deeply integrated if the code already lives in GitHub. Functionally, both platforms do the same job (build, test, deploy), the choice is usually inherited from wherever the org's source code already lives and what its enterprise agreement covers, not a from scratch technical decision you'll make yourself.

Service connections and Workload Identity Federation, the auth story for pipelines.

However you deploy, your pipeline needs its own identity to authenticate to Azure, in Azure DevOps this is called a service connection, in GitHub Actions it's an equivalent secret/OIDC configuration. The modern pattern, and the one to describe if asked, is Workload Identity Federation: instead of storing a long lived client secret or certificate as a pipeline secret, the pipeline presents a short lived OIDC token issued by the CI platform itself, and Entra ID trusts that token (via a federated credential configured on the App Registration) to issue a real Azure access token on the fly. No long lived secret ever sits in the pipeline's secret store waiting to be leaked or rotated. This directly supersedes the old pattern of storing a service principal client secret as a pipeline variable, and pairs conceptually with the managed identity story from Part 2, same "no stored credential" philosophy, applied to CI instead of runtime.

Environments in either platform are named deployment targets (Dev, Staging, Prod) that can carry their own required approvals, a human gate before a pipeline is allowed to promote into that environment, which in a regulated shop is usually a hard compliance requirement for the production environment specifically, not optional process theater.

Lesson file: L06, Infrastructure as Code and Deployment

Part 7, Observability: Azure Monitor, Application Insights, and KQL.

The three layer relationship: Monitor, Log Analytics, App Insights.

Azure Monitor is the umbrella platform for all observability in Azure, metrics, logs, alerts, dashboards all live under this name. Underneath it, Log Analytics is the actual query and storage backend: a workspace holds structured log data queried with Kusto Query Language (KQL). Application Insights is the application performance monitoring layer specifically, request rates, dependency calls, exceptions, custom telemetry from your.NET code, and the important current state fact is that modern Application Insights is workspace based: its telemetry data physically lives inside a Log Analytics workspace rather than a separate standalone resource. Classic (non workspace based) Application Insights was fully retired February 29, 2024, that's long settled history by 2026, not an open transition, so any material describing classic App Insights as current or "retiring soon" is out of date and you should correct that instinct if it surfaces. (Separately, and much narrower: Application Insights URL Ping Tests specifically are retiring September 30, 2026, a small feature deprecation, don't conflate it with the classic to workspace migration.)

Practical upshot: because App Insights telemetry lives in a Log Analytics workspace, you query your application traces with the exact same KQL you'd use for VM logs or any other Monitor data source, one query language across the whole observability surface.

Metrics, logs, and traces, different shapes, different questions.

Metrics are numeric time series data (CPU percent, request count), cheap, fast, good for dashboards and simple threshold alerts. Logs are structured, queryable records of discrete events, an exception, a specific HTTP request with its full property set, good for "what exactly happened" investigation. Distributed traces stitch together the causal chain of calls across services for one logical operation (an incoming request that calls three downstream APIs and a database), good for "where did the latency actually happen" across a service boundary, which matters once your.NET app isn't a monolith anymore.

KQL: the query language you'll actually write.

Kusto Query Language reads like a pipeline, start with a table, pipe  through filters and transformations, left to right. It is genuinely worth being comfortable writing a few of these live in an interview:

That query pulls failed HTTP requests from the last hour, buckets them into five minute windows, and counts failures by status code, a completely realistic "what just broke" first query. A dependency latency variant:

Sampling, because 100% telemetry doesn't scale.

At real production volume, capturing every single request's full telemetry gets expensive and can even distort performance by adding overhead to every request. Application Insights supports sampling, capturing a representative percentage of telemetry (adaptive sampling adjusts the rate automatically based on volume) while preserving statistically valid aggregate metrics. The tradeoff to be honest about in an interview: sampling means you might not have the exact trace for one specific rare failed request, only a statistical picture, for anything with an audit or compliance requirement to retain every single event, you'd need to say so explicitly and potentially exempt certain telemetry from sampling.

Alerts and action groups.

An alert rule watches a metric or a log query against a threshold or condition. When it fires, it doesn't take action directly itself, it triggers an action group, a reusable, named bundle of response actions (email, SMS, a webhook, an Azure Function, paging via a third party incident tool). Decoupling the alert condition from the response action means the same action group (say, "page the on call engineer") can be wired to dozens of different alert rules without redefining the notification logic each time.

Distributed tracing across.NET services.NET's built in Activity/ActivitySource APIs (the.NET implementation of the OpenTelemetry trace model, see this library's OpenTelemetry guide for the vendor neutral standard underneath) integrate with the Application Insights SDK to automatically propagate a trace context across HTTP calls between your services, so a single logical request shows up as one connected trace in App Insights even as it crosses process and service boundaries, the concrete mechanism behind "where did the latency actually happen" from above.

Lesson file: L07, Observability: Azure Monitor, Application Insights, and KQL

Part 8, Security and Governance in a Regulated Shop.

This is the rung where the Wealth Management framing matters most directly, everything here is the stuff an auditor asks about.

Key Vault: where secrets, keys, and certificates actually live.

Azure Key Vault stores secrets (connection strings, API keys), cryptographic keys, and TLS certificates, with access governed by the same RBAC model from Part 2, at the data plane level specifically. The standard.NET pattern is to never hardcode a connection string or API key at all, instead, use the AddAzureKeyVault configuration provider so vault secrets flow directly into IConfiguration at startup, addressed via naming conventions like mapping onto the nested config key your code already expects. Combined with a managed identity (Part 2) authenticating via DefaultAzureCredential, your app never holds a Key Vault credential in source, config file, or environment variable at all, the identity is the credential, and it's rotated and revoked entirely inside Entra.

A real operational nuance: if the Key Vault itself has network firewall rules restricting which networks can reach it, your app's managed identity needs its traffic actually routed through an allowed network path (VNet integration, from Part 4) to resolve secrets at all, a Key Vault firewall and an app's outbound network path have to agree, or you get an access denied error that looks like an RBAC problem but is actually a networking one. Also standard practice in a regulated shop: per application, per environment Key Vaults rather than one shared vault for everything, specifically to limit blast radius if any single vault or its access policy is ever misconfigured.

For SQL specifically, Microsoft.Data.SqlClient supports Entra/Active Directory token based authentication using the same managed identity, meaning your app can authenticate to Azure SQL Database with zero stored SQL connection string password at all, closing one more class of leaked credential risk entirely.

Azure Policy: governance as code, enforced not just documented.

Azure Policy lets you define rules ("every Storage Account must have public network access disabled," "every resource must carry a CostCenter tag") and assign them at any scope in the Part 1 hierarchy, typically at a management group so the rule applies across every subscription beneath it. Each policy has an effect: Deny blocks a non compliant deployment outright; Audit lets it through but flags it as non compliant in reporting; DeployIfNotExists/Modify can actively remediate, e.g., automatically attaching a required diagnostic setting to any new resource that doesn't have one. This is the enforcement mechanism behind naming conventions and network isolation rules that would otherwise just be a wiki page nobody reads, in a regulated shop, expect Policy, not a style guide, to be what actually stops a non compliant resource from ever getting created.

Cloud Adoption Framework and landing zones.

The Cloud Adoption Framework (CAF) is Microsoft's prescriptive lifecycle for how an organization adopts Azure at scale: Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage. The landing zone concept lives inside the "Ready" stage, and the split to know is: one platform landing zone per tenant (typically singular) handling shared platform concerns, identity, connectivity, central logging, management, plus multiple application landing zones, one or more per individual workload, that consume what the platform landing zone provides rather than re implementing it. When you join an existing Azure estate, you are almost always being handed an application landing zone that already inherits identity, networking, and policy from a platform landing zone someone else owns, Lesson 10 leans on this directly.

Defender for Cloud.

Microsoft Defender for Cloud is Azure's cloud security posture management and workload protection layer, it continuously assesses resource configuration against security best practices (a secure score), and its paid plans add active threat detection for specific workload types (VMs, SQL, Storage, Containers). In a regulated shop, expect Defender for Cloud's compliance dashboard to be a direct input to audit and compliance reporting, not just an engineering facing tool.

The compliance posture, in one sentence.

Network isolation (Part 4's Private Endpoints), identity based access with no stored secrets (Key Vault plus managed identities), and enforced not just documented governance (Policy) are the three legs that together let a regulated org actually answer "how do you know nobody can reach this data who shouldn't", and that sentence is a genuinely good one to have ready verbatim for an interview.

Lesson file: L08, Security and Governance in a Regulated Shop

Part 9, Reliability, Scale, and Cost.

Composed SLAs: multiplication, not addition, and it gets ugly fast.

Azure publishes an individual Service Level Agreement (SLA) per service, App Service at some percentage, SQL Database at another, Storage at another. The mistake to never make out loud in an interview: assuming your application's effective uptime equals whichever single dependency has the worst number. When a request has to succeed through multiple dependencies in sequence, the composed availability is the product of each dependency's uptime fraction, not the minimum. Three dependencies each individually rated at 99.9% doesn't compose to 99.9%, it compounds down, and the more services in the critical path, the further the real number drifts from any one of their individual published numbers. This is precisely why architects fight to minimize the number of hard dependencies in a request's critical path, and why redundant/parallel paths (multiple zones, retries with fallback) claw availability back up rather than accepting the naive multiplication.

Availability zones vs. region pairs, two different failure radii.

Availability zones (Part 1) protect against a datacenter level failure within one region, deploy across zones for durability without adding cross region latency or data residency complexity. Region pairs (also Part 1) protect against an entire region going down, genuinely rare, but the honest disaster recovery conversation for anything with a serious compliance mandate has to at least name this tier, even if the actual business decision is "we accept zone level redundancy only, region failover is out of scope for this workload."

DR patterns and RTO/RPO, the vocabulary that actually gets asked.

RTO (Recovery Time Objective) is how long you can tolerate being down. RPO (Recovery Point Objective) is how much data you can tolerate losing, measured in time, an RPO of 15 minutes means your worst acceptable case is losing the last 15 minutes of writes. These two numbers, not vague language like "highly available," are what a real DR conversation is built around, and a Wealth Management shop's compliance requirements likely dictate hard numbers here rather than leaving them as an engineering nice to have. DR patterns range from cheapest and slowest to fastest and most expensive: backup and restore (cheap, slow, hours scale RTO), pilot light (minimal standby infrastructure kept warm, scaled up on failover), warm standby (a smaller scale but fully running secondary, scaled up on failover), and active active (both regions fully live simultaneously, fastest RTO, most expensive and most operationally complex to keep consistent).

Autoscale, reactive to load, not fixed capacity.

Azure's autoscale rules let a compute resource (App Service, VMSS, Container Apps) add or remove instances based on a metric threshold (CPU above X for Y minutes, queue depth above Z) rather than running fixed capacity sized for peak load year round. Getting the scale out and scale in thresholds right, including a cooldown period so it doesn't thrash, is a real tuning exercise, not a set and forget checkbox.

Cost levers: reservations, savings plans, Spot, and Hybrid Benefit.

Keep every cost conversation qualitative, no specific dollar figures, but the shape of each lever matters. Reserved Instances commit to a specific VM size/region for a one or three year term in exchange for a substantial discount versus pay as you go, the tradeoff is flexibility, since you're locked into that shape of capacity. Savings Plans commit to a spend amount per hour rather than a specific VM shape, trading a slightly smaller discount for the flexibility to shift which resources that commitment applies to. Spot VMs offer steep discounts on spare Azure capacity that can be reclaimed with short notice, a real fit for interruption tolerant batch work, and notably the mechanism behind the Managed DevOps Pools cost savings mentioned in Part 6, but a poor fit for anything stateful or latency sensitive. Azure Hybrid Benefit lets you apply existing on prem Windows Server or SQL Server licenses (with Software Assurance) toward Azure compute costs, genuinely relevant for a Wealth Management shop migrating off an existing on prem Microsoft licensed estate, since it can meaningfully cut the cost of the SQL Managed Instance or SQL on VM path from Part 5.

Reading a bill by tag.

Because subscriptions and resource groups can span many teams, the tags from Part 1 are what actually make an Azure Cost Management report legible, filtering spend by CostCenter or Environment tag is how a shared platform team answers "which team is actually driving this month's spend," rather than everyone staring at one undifferentiated subscription level total.

Lesson file: L09, Reliability, Scale, and Cost

Part 10, Architect Judgment on an Unfamiliar Estate.

This is the rung that matters most for how you'll actually spend week one in this role, so read it as practical instructions, not abstract theory.

The Well Architected Framework's five pillars, as a tradeoff instrument.

Microsoft's Well Architected Framework names exactly five pillars, Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency, and be precise about that number; some SEO blog content inflates this to six, which is not Microsoft's official framework and will read as a factual slip if you repeat it. The pillars are genuinely useful as a tradeoff instrument, not a checklist to satisfy simultaneously: every real architecture decision trades one pillar against another (Private Endpoints buy Security at a Cost and Operational Excellence complexity price; Spot VMs buy Cost Optimization at a Reliability price). When you're asked to justify a design choice, naming which pillar you're optimizing for and which you're consciously trading away is a stronger answer than claiming the choice is free.

PaaS vs. IaaS as an organizational choice, not just a technical one.

By this point in the guide you've seen the PaaS vs IaaS choice repeatedly (App Service vs. VMs, SQL Database vs. SQL on VM), the thing worth naming explicitly here is that it's as much an organizational decision as a technical one. PaaS trades operational control for reduced ongoing ops burden, you're betting that your team's time is better spent on the application than on patching an OS. IaaS trades the reverse. In a regulated shop with an existing platform team that already owns patching and OS hardening discipline, IaaS's downside is smaller than it would be at a lean startup with no dedicated ops function, the "right" answer genuinely depends on what the organization around you already looks like, not on some universal PaaS is always better default.

Subscription and landing zone topology, what you're actually inheriting.

Tie this back directly to Parts 1 and 8: a mature estate has a management group tree, a platform landing zone providing shared identity/connectivity/logging, and one or more application landing zones per workload. Walking into an existing enterprise environment, your job in week one is to read that topology, not redesign it, find which management group and subscription your workload's resource groups sit in, find which Key Vault and identity setup you're expected to reuse versus which you're expected to provision fresh, and find which Azure Policy assignments are already constraining what you're allowed to deploy before you write a single line of Bicep. A surprising amount of "why won't this deploy" in a regulated brownfield estate traces back to a Policy assignment inherited from three management group levels up that you didn't know existed.

Migration engagement realities.

If any part of this role involves migrating existing on prem SQL Server or legacy Windows workloads (plausible, given the Managed Instance and Hybrid Benefit context above), expect the real world sequence to be: assess what's actually running and its true dependencies (often messier than any inventory doc claims), pick the SQL family member (Part 5) based on actual feature dependency not aspiration, size the landing zone and network path (Part 4) before touching data, and only then start moving data, with a genuine rollback plan, because "the migration window" in a regulated shop usually has compliance mandated change control wrapped around it, not just a maintenance window.

Being useful in week one.

Concretely: read the resource groups you'll own and their tags, find the management group above them and any Policy assignments in effect, confirm which Key Vault and managed identity setup already exists for your app versus what you'd need to provision, check whether Private Endpoints are already the norm for this estate's data services, and locate the existing Azure DevOps pipeline and its service connection auth pattern before assuming you need to build any of it fresh. Every one of those checks maps directly onto a Part above, that mapping is the point of this guide.

Lesson file: L10, Architect Judgment on an Unfamiliar Estate

How to Use This on a Call.

If you're doing this as voice Q&A against this file while away from your desk, here's the practical drill:

When asked "what's the Azure equivalent of X", resist reaching for a 1:1 mapping first. Say what Azure's version actually does, then note the AWS parallel briefly if one genuinely exists (many don't cleanly, resource groups and the control/data plane split are Azure native concepts with no clean AWS peer). The interviewer wants to hear you think in Azure's own model, not translate live.

When asked an architecture question, reach for Part 10's Well Architected pillars as your structuring device: name what you're optimizing for, name what you're trading away, and you have a defensible answer even to a question you haven't seen before.

When asked about identity or secrets, the answer almost always routes through Part 2 and Part 8 together: Entra ID identity, a managed identity, DefaultAzureCredential, Key Vault, and RBAC at the right scope. This combination is the load bearing pattern of the entire.NET on Azure security story, and naming all five pieces together in one answer signals real fluency fast.

When asked about something you genuinely don't know, say so plainly rather than guessing at a name. Azure's surface area is enormous and nobody working in it knows every service; what a senior engineer demonstrates instead is the reasoning path to find the answer (check the resource provider, check the scope in the hierarchy, check control plane vs. data plane), and that reasoning path is what this whole file was built to give you.


Part 5. Resource Model And Control Plane.

The Resource Model and How You Touch Azure.
Every button you click, every az command you run, every Bicep file you deploy funnels through one gatekeeper, Azure Resource Manager, which organizes everything you own into a strict, nested hierarchy of containers.

Tier: Beginner
Lesson handle: Given a blank subscription, stand up a resource group with a consistent naming/tagging scheme, deploy one trivial resource into it via, then find that same resource in three different places (Portal, and the ARM template export) and explain why all three agree.

TL;DR.
Azure's containment hierarchy is Tenant becomes Management Group becomes Subscription becomes Resource Group becomes Resource. Nothing skips a level; policy and access rights flow downward through it.
Azure Resource Manager (ARM) is the single control plane API that every tool, Portal, az CLI, Azure PowerShell, Bicep, Terraform, VS Code extensions, talks to. There is no back door; ARM is the front door for everyone, including Microsoft's own UI.
A Resource Group (RG) is a pure management container, a folder with a lifecycle, no clean AWS analogue (closest is a tag scoped CloudFormation stack, but an RG has no template of its own and can hold resources from unrelated deployments). Its superpower: delete the RG, delete everything inside it.
Every resource type (a VM, a storage account, a Key Vault) is owned by a Resource Provider, a namespace like Microsoft.Compute or Microsoft.Storage, and that provider must be registered on your subscription before you can create resources of that type.
Regions are physical data center locations you pick per resource; Availability Zones are physically separate, independently powered facilities inside some regions that you opt into for resilience. Not every region has zones.
Management Groups exist purely to apply policy and RBAC across many subscriptions at once, they cannot hold a resource directly, ever.
Naming and tagging are not cosmetic. They are the only durable metadata you get for cost allocation, ownership, and blast radius reasoning across hundreds of resources, and nobody enforces them for you by default.
The Portal is a thin, occasionally lagging skin over ARM. If you learn az first, you never get fooled by a Portal quirk into thinking Azure itself works differently than it does.

Intuition.

Think of Azure as a shipping company's warehouse system, not a single warehouse.

The Tenant is the company itself, one Microsoft Entra ID directory, one set of employees and their badges. A company might run several warehouses (subscriptions) but there's one HR department (tenant) that issues everyone's badge and knows who they are.

Management Groups are regional headquarters, Northeast Division, Southeast Division, that exist purely to hand down company wide policy ("no warehouse may store flammable goods without a permit") to every warehouse beneath them. Headquarters doesn't hold any boxes itself. It only holds rules.

A Subscription is a warehouse: it has its own billing account, its own capacity limits, its own address (which regions it can operate in). Everything physically stored happens inside a warehouse.

Inside the warehouse, a Resource Group is a labeled shelving unit, "Q3 Retail Project," "Legacy CRM Migration." You don't have to put related things on the same shelf, and you can put wildly unrelated boxes on one shelf if you want (Azure will let you, and it's usually a mistake). But when the CRM migration project ends, someone unbolts the whole shelving unit and every box on it disappears in one motion. That's the RG's real job: it's a blast radius unit and a lifecycle unit, not an architectural boundary.

Each Resource, a VM, a database, a storage bucket, is a box on that shelf. But here's the twist that trips up AWS veterans: the box itself doesn't know how to be created. To create a "virtual machine" box, the warehouse has to call the Compute department (Microsoft.Compute), which is a separate internal contractor that only knows how to build, patch, and destroy VM shaped boxes. To create a storage box, you call the Storage department (Microsoft.Storage). These departments, Resource Providers, have to be hired (registered) into your warehouse before they'll take orders, and a brand new subscription hasn't hired all of them yet.

Every order to any department, whether you place it by walking up to the counter (Portal), phoning it in (az CLI), faxing a purchase order (Bicep/ARM template), or having your assistant place it (Terraform, SDKs), goes through the same central order desk: Azure Resource Manager. The desk validates the order against company policy, checks your badge lets you order that thing, then relays it to the right department. No tool has a private line to the departments. That uniformity is why an az command and a Portal click that do "the same thing" really are doing the exact same thing underneath.

What's actually happening.

The hierarchy, precisely.

Caption: policy and RBAC assignments made high in the tree are inherited by everything below, a role granted at the Management Group level applies to every subscription, RG, and resource underneath it.

Every tenant has exactly one root management group at the top (you don't create it, it's already there). Below it you can build your own nesting of management groups purely for grouping subscriptions by division, environment, or compliance tier. A management group cannot hold a resource. Its entire reason to exist is that Azure Policy assignments and RBAC role assignments made at that level cascade down to every subscription, resource group, and resource nested beneath it. This is how a platform team enforces "every resource in every subscription must be tagged with a cost center" or "no one outside the security team can create a public IP" company wide, in one assignment, instead of one per subscription.

A Subscription is the real boundary for billing, and for a meaningful chunk of quota (VM core limits, for instance, are tracked per subscription per region). It also used to be the hard security boundary in the earliest Azure days; today RBAC can scope tighter than a subscription, but subscriptions remain the natural unit you'd hand to a different cost center or a different environment (many shops run separate subscriptions for Production and Non Production specifically so a runaway dev workload can't touch prod's spending caps or its RBAC blast radius).

A Resource Group lives inside exactly one subscription and exists in exactly one Azure region for its own metadata (even though the resources inside it can each live in different regions from each other and from the RG's own location, a subtlety worth remembering: RG location is just where the RG's deployment history and locks are stored, not a constraint on where its members must run). The two properties that matter in practice: (1) delete the RG and every resource inside it is deleted, no confirmation per resource, which makes RGs the natural "throwaway environment" unit for a feature branch's infrastructure; (2) RBAC and Azure Policy can be scoped to an RG, so an RG is also the natural unit to hand a team "here's your sandbox, do what you want inside it."

A Resource is the leaf: a specific VM, a specific storage account. Every resource has a fully qualified Resource ID, always the same shape:

That path is the resource's true address in ARM, everything else (Portal blades, CLI output) is a rendering of this same string.

Resource Providers, the departments that actually do the work.

Microsoft.Compute, Microsoft.Storage, Microsoft.Sql, Microsoft.KeyVault, Microsoft.Web (App Service lives here, confusingly), these namespaces are Resource Providers, and each owns a set of resource types plus the API versions that shape their requests. A subscription only has a subset of providers registered by default; some show up unregistered until the first time you (or the Portal, silently, on your behalf) trigger registration. This is the single most common "why did my Bicep deployment fail with a provider not registered error on a brand new subscription" moment, and the fix is one command, shown below.

Providers version independently. When you write an ARM/Bicep resource declaration you specify an apiVersion for a specific provider's resource type, this is why a Bicep snippet that worked last year might warn about a deprecated API version today: the provider shipped a new one, the old one still works but is no longer the recommended surface.

ARM: the one control plane.

Caption: three different front doors, one identical request landing on the same control plane API, this is why state never drifts between "what the Portal shows" and "what az returns."

This matters practically in a way AWS engineers underestimate: because ARM is genuinely the only path, there is no equivalent of an AWS console doing something the CLI/SDK can't see or reach later. Anything you can click, you can script, because the click is a script call to the same endpoint. It also means ARM enforces RBAC and Azure Policy identically no matter which tool triggered the request, a Policy that blocks public storage endpoints blocks it whether a person clicked "Create" in the Portal or a pipeline ran.

ARM operations are asynchronous for anything non trivial: you get back an operation ID and poll it (the CLI and Portal do this polling for you and just show a spinner). Every ARM deployment is also recorded, a Resource Group keeps a deployment history you can inspect with, which is genuinely useful for "what changed and when" forensics on a resource group you didn't build.

Regions and Availability Zones.

A region (eastus, westeurope, japaneast) is a real geographic Azure footprint, a cluster of physical datacenters. You pick a region per resource (or inherit the RG's default in some tools), and it determines latency to your users, data residency compliance, and which SKUs/features are even available (new features and VM sizes roll out region by region, not everywhere at once).

Availability Zones are a layer inside some regions: physically separate facilities within the region, each with independent power, cooling, and networking, numbered Zone 1/2/3. Not every region has zones, this is a real gotcha, especially for cheaper/smaller regions. Zone redundant resources (a zone redundant storage account, a VM Scale Set spread across zones) survive the loss of one entire datacenter facility, not just one server rack. This distinction, region vs zone, resurfaces hard in reliability design (see L09) but you need the vocabulary now: "multi region" and "multi zone" solve different failure classes, and conflating them in an interview is an immediate tell that you're pattern matching from AWS without checking Azure's actual shape.

Portal vs az CLI vs PowerShell, pick your front door.
Portal: best for exploration, for reading resource blades and diagnostic panes, for the visual "what's actually deployed here" sanity check. Worst for reproducibility, nothing you click there is saved as code unless you explicitly export it.
az CLI: the cross platform, scriptable default; what you'll live in day to day and what CI/CD pipelines call. JSON output by default ( for humans, for JMESPath filtering).
Azure PowerShell (Az module): functionally equivalent to az CLI, cmdlet shaped instead of flag shaped ( instead of ). Common in shops with a Windows/on prem PowerShell legacy, worth knowing it exists and that it hits the identical ARM endpoints, not a different API.

All three are veneers over ARM. None of them is more "real" than another; pick az CLI unless the shop you're in has already standardized on PowerShell.

The workflow (copy this).

A note on step 4's naming: storage account names are globally unique across all of Azure, lowercase alphanumeric only, max 24 characters, one of several resource types with unusually strict naming rules you'll hit early and should expect, not be surprised by.

Produce the artifact.

Build a one page naming and tagging convention for yourself, then prove it by using it:
Write down a naming pattern you'll use for the rest of this guide, e.g., with a short table of abbreviations you'll reuse (rg for resource group, sa for storage account, kv for Key Vault, vnet for virtual network).
Write down a minimum tag set every resource you create must carry: project, env, owner, costcenter at minimum, these four are the ones that make an Azure bill (see L09) actually attributable to a team instead of a mystery.
Create one resource group and one resource using that convention exactly (the commands above), then run:

and confirm the id field is the full string, the tags match what you set, and location matches what you asked for. Seeing all three agree in raw JSON, no Portal gloss, is the actual rung: you've confirmed your mental model of the hierarchy matches what ARM actually stored.
Delete the resource group. Confirm with that it now returns a "ResourceGroupNotFound" error, proof the whole shelf really did go in one motion.

Pitfalls.
Treating a Resource Group as an architectural boundary instead of a lifecycle boundary. RGs are commonly organized by project/lifecycle (everything that gets created and destroyed together), not by application tier (don't make an RG called "databases" that holds every database across every unrelated project, you'll never be able to tear one project down independently). Tell: someone can't safely delete "the dev environment" because dev and prod resources share an RG.
Assuming the provider is already registered. A brand new subscription, or one an admin locked down, may have common providers unregistered. Tell: a Bicep/Terraform deploy fails with NoRegisteredProviderFound or MissingSubscriptionRegistration on a resource type you're sure is spelled correctly.
Confusing Resource Group location with resource location. People assume creating an RG in eastus forces every resource inside it to live in eastus. It doesn't, the RG location only affects where the RG's own metadata/deployment history sits. Tell: a teammate is confused about why their VM ended up in a different region than the RG "should" be in.
Naming collisions on globally unique resource types. Storage accounts, Key Vaults (soft delete adds another wrinkle, a deleted vault name stays reserved for a retention period), and a handful of others require globally unique names across all Azure customers, not just your subscription. Tell: fails with a "name not available" error even though you've never created anything with that name yourself.
Working in the wrong subscription without noticing. context can silently persist from a previous session. Tell: a resource "disappears", it's not gone, you're looking at a different subscription than the one it was created in.
No tags, discovered at bill time. Skipping tagging discipline "for now" on a POC that quietly becomes permanent. Tell: someone opens the Cost Management blade months later and can't tell which team owns 40% of the spend.

Common misconception.
"A Resource Group is basically a folder for organizing things by type, like putting all my databases in one place and all my VMs in another."

It's a lifecycle and access control container, not a taxonomy tool. Organize by "things that get created and destroyed together" (a project, an environment, a feature's whole stack), not by resource type.
"Management groups can hold resources directly, they're just a bigger subscription."

They cannot. A management group only ever holds subscriptions (or other management groups) and exists solely to push RBAC/Policy down the tree. If you find yourself trying to "put a VM in a management group," you're modeling the hierarchy wrong.
"The Azure Portal has capabilities the CLI doesn't (or vice versa), some things you can only really do by clicking."

Nearly everything the Portal does is a call to the same ARM API the CLI hits; on the rare occasion the Portal genuinely offers a first run wizard experience not yet mirrored in a CLI flag, that's a temporary gap in tooling maturity, not a structural difference in what ARM allows.

Check yourself.

Q1: Why can a management group never hold a resource directly, what is it actually for?
A management group is a pure governance container that exists to cascade Azure Policy assignments and RBAC role assignments down to every subscription (and everything under those subscriptions) nested beneath it. It has no mechanism for holding a resource because that's not its job, subscriptions and resource groups own resources; management groups own rules.

Q2: You delete a resource group. What actually happens to the resources inside it, and why does this make RGs a natural "throwaway environment" unit?
Every resource inside the resource group is deleted along with it, in one operation, with no per resource confirmation. Because tearing down an entire project's infrastructure is a single, teams commonly scope one resource group per feature branch, per ephemeral environment, or per short lived project specifically so cleanup is one command instead of a manual hunt and delete.

Q3: Your Bicep deployment fails with a provider registration error on a type you're positive is spelled correctly. What's going on and what's the fix?
The resource type belongs to an Azure Resource Provider (e.g. Microsoft.Storage) that hasn't been registered on this particular subscription yet, new or locked down subscriptions don't have every provider pre registered. Fix, then re run the deployment once reports Registered.

Q4: What's the difference between a region and an availability zone, and why does "not every region has zones" matter in practice?
A region is a physical geographic Azure footprint (a cluster of datacenters) you select per resource; an availability zone is one of several physically separate, independently powered facilities within some regions, used to survive the loss of an entire datacenter rather than just a server. Because zone support isn't universal, you can't assume a zone redundant design is available in every region you might otherwise pick for latency or compliance reasons, you have to check, and sometimes trade region choice against zone availability.

Q5: You created a resource group in eastus. A teammate is confused that a VM inside it ended up provisioned in westus. What actually determines a resource's region, and what does the resource group's own location control?
Each resource specifies its own location at creation time, independent of the resource group's location, the RG's location only determines where the RG's own metadata and deployment history are stored, not where its member resources must live. So a westus VM inside an eastus resource group is entirely valid; the two locations aren't coupled.

Q6: Someone claims "the Portal can do things the CLI can't." Is that structurally true, and why or why not?
No, the Portal, the az CLI, Azure PowerShell, and IaC tools like Bicep and Terraform all ultimately issue requests to the same Azure Resource Manager API. Any capability difference you encounter is a temporary tooling gap (a first run wizard not yet exposed as a flag), not a structural difference in what ARM permits, which is also why RBAC and Azure Policy apply identically no matter which front door triggered the request.

Terms used.
Tenant, see./dictionary.md
Management Group, see./dictionary.md
Subscription, see./dictionary.md
Resource Group, see./dictionary.md
Azure Resource Manager (ARM), see./dictionary.md
Resource Provider, see./dictionary.md
Resource ID, see./dictionary.md
Region, see./dictionary.md
Availability Zone, see./dictionary.md
Azure Policy, see./dictionary.md

Going deeper.
Next: identity is what actually gates every one of these ARM calls, L02: Identity Is the Foundation, Entra ID, RBAC, and Managed Identities.
Once you know what you can create, the real question is what to deploy your app onto, L03: Compute, The Menu, and How to Choose.
For hand authoring this same resource hierarchy as code instead of one off CLI commands, jump ahead to L06: Infrastructure as Code and Deployment.
For the naming/tagging discipline paid off at scale, see how it surfaces on an actual bill in L09: Reliability, Scale, and Cost.
If you already think in AWS's account/OU/resource model and want the full side by side vocabulary instead of inline parentheticals, the companion guide is././aws/ index.md.
For how this resource model gets exercised inside a CI/CD pipeline day to day, see the companion guide././cicd pipelines/ index.md.


Part 6. Entra Id And Managed Identities.

Identity Is the Foundation, Entra ID, RBAC, and Managed Identities.
Every "who can do what, to which resource" question in Azure, from a developer clicking around the portal to a running app reading a secret, resolves back to one directory of identities and one authorization system layered on top of it.

Tier: Novice
Lesson handle: Stand up an app registration, grant a managed identity scoped to a single resource group, and pull a secret into a.NET app at runtime using DefaultAzureCredential, with zero passwords or connection strings in config.

TL;DR.
Microsoft Entra ID (formerly Azure Active Directory) is the one directory of identities, users, groups, and application/service identities, that every Azure subscription trusts for authentication. There is no per subscription user database (AWS has per account IAM users as a default trap; Entra ID is tenant wide and subscriptions merely attach to it).
A tenant is your organization's dedicated instance of Entra ID. A directory is effectively the same thing viewed from the data side, in casual speech people say them interchangeably, but "tenant" is the identity boundary and "directory" is the object store inside it.
App registrations define an application's identity in the directory; a service principal is the local, tenant specific instantiation of that identity that actually gets granted permissions (roughly: app registration is the class, service principal is the instance).
RBAC (role based access control) in Azure is assigned at a scope, management group, subscription, resource group, or single resource, and inherits downward: a role granted at a resource group applies to every resource inside it, automatically, forever (until someone changes it).
Azure splits every resource into a control plane (ARM, "can this identity manage/configure this resource") and a data plane (the resource's own API, "can this identity read/write the data inside it"), and these are authorized separately, which trips up almost everyone the first time they hit a "you can see the storage account but not its blobs" wall.
A managed identity is an identity Azure creates and rotates the credentials for automatically, attached to a compute resource, so your code never holds a secret to authenticate itself, it just asks the local Azure infrastructure for a token.
System assigned managed identities live and die with the one resource they're attached to; user assigned managed identities are standalone objects you can attach to many resources and reuse.
DefaultAzureCredential is the standard.NET pattern that tries a sequence of credential sources (environment variables, managed identity, Visual Studio, Azure CLI, and more) so the same code authenticates locally during development and via managed identity once deployed, no credential branching.

Intuition.

Think of Entra ID as the building's central badge office, not a badge office per floor. In an AWS mental model you're used to IAM being scoped per account, each AWS account effectively runs its own tiny identity system, and cross account access is a deliberate, visible bridge (a role with a trust policy). Azure inverts that: the directory is the top level thing, and subscriptions are more like floors in the building that all trust the same badge office. Your corporate email login, your CI pipeline's identity, and the app running in production are all badges issued by the same office, just with different clearance levels stamped on them.

Now, two separate lines of authority run through that building, and conflating them is the single most common Azure newcomer mistake. The first line is: "is your badge even allowed to open this door?", that's RBAC, evaluated by ARM, the control plane. The second line is: "once you're in the room, what can you actually touch?", that's the resource's own data plane authorization, which historically meant separate keys or connection strings, but increasingly (and this lesson's whole point) can also be RBAC, just evaluated by the resource itself instead of by ARM. A Contributor role on a Storage Account (control plane) lets you rotate its keys and change its configuration in the portal, it does not, by itself, let you list the blobs inside it. That surprises everyone once, expensively, usually at 2am during an incident.

Managed identity is the payoff for getting all of this right: instead of a service principal's password (a "client secret") sitting in a config file or a Key Vault that itself needs a credential to unlock, Azure's own compute host, the VM, the App Service sandbox, the Function's host process, hands your app a short lived token on request, over a link local address only that instance can reach. Nobody typed a password in. Nobody can steal a password that was never written down.

Caption: the app never sees a password, it exchanges its identity for a token, and Key Vault enforces RBAC on the request.

What's actually happening.

Tenant vs. directory, precisely. When you create an Azure account, Microsoft creates (or attaches you to) a Microsoft Entra ID tenant, a dedicated, logically isolated instance of the directory service identified by a GUID (the tenant ID) and usually a domain, plus your verified custom domain(s). "Directory" is the noun for the data inside that tenant: users, groups, app registrations, service principals, devices. In the portal, "Microsoft Entra ID" is the directory blade. One tenant can have many subscriptions hanging off it (billing/resource containers), and, less commonly, but you'll see it in enterprise engagements, one subscription can only ever trust exactly one tenant at a time for RBAC purposes, though it can be moved between tenants administratively.

App registrations vs. service principals, the class/instance split. When you register an application in Entra ID ( or the portal's "App registrations" blade), you create a global definition of that app's identity: its name, redirect URIs (for interactive sign in flows), API permissions it's requesting, and its (also called ). That registration by itself grants nothing and can authenticate nowhere. To actually use that identity in your tenant, Entra ID creates a service principal, a local, tenant specific object that is the thing you actually assign RBAC roles to. If your app is multi tenant (installed into other organizations' directories), each of those directories gets its own service principal referencing the same app registration; the registration is the template, the service principal is the local install. For everyday single tenant line of business apps this distinction feels academic until the day someone asks "why can't I find a role assignment on the app registration", you can't, because role assignments live on the service principal.

Client secrets and certificates live on the app registration and are handed out to non Azure hosted callers (a CI pipeline, an on prem service, a third party integrator) that have no managed identity option. Every client secret is a shared password sitting in someone's config, which is precisely the problem managed identities exist to eliminate for anything actually running inside Azure.

RBAC scope and inheritance. A role assignment is a triple: (security principal, role definition, scope). The scope is a resource ID prefix, management group, subscription, resource group, or a single resource, and Azure evaluates a request by walking up from the resource being touched through every scope level, collecting every role assignment that applies at or above that point. A Contributor grant at the resource group flows down to every resource inside it, present or future, this is why "assign broad roles high in the hierarchy" is a real production incident waiting to happen, not just a theoretical footgun: add a new resource to that group next quarter, and every principal with a group level role assignment silently gains access to it, with no additional configuration action taken. The fix pattern most shops converge on is scoping as low as the task allows, a pipeline's service principal gets Contributor on exactly the one resource group it deploys into, not the subscription.

Built in roles worth knowing cold at this tier: Owner (full control plus can manage RBAC itself), Contributor (full control, cannot manage RBAC or grant others access), Reader (read only, control plane only), and the granular data plane roles like or that you'll assign constantly once managed identities enter the picture. Custom roles exist (a JSON document listing allowed/denied Actions and DataActions) for when the built ins don't fit, but reach for a built in first, custom roles are one more thing someone has to understand six months from now when you're gone.

Control plane vs. data plane, concretely. ARM (Azure Resource Manager) is the single control plane for every resource type in Azure, it's the API the portal, az CLI, PowerShell, Bicep, and Terraform all ultimately call to create, read, update, delete, and authorize management of resources. Control plane RBAC governs actions like "restart this VM," "read this Storage Account's configuration," "rotate this Storage Account's access keys." It does not by itself govern the contents, the blobs, queue messages, key vault secrets, SQL rows, because those live behind the resource's own data plane API, which historically used its own credential (a storage account key, a SQL login, a Key Vault access policy) entirely disconnected from Entra ID. The industry wide (not just Azure) trend for the last several years has been folding data plane authorization into the same RBAC system, so one identity model covers both, that's exactly what and are: data plane roles, assignable at resource scope, checked by the resource's own API instead of by ARM, but using the same directory identity and the same verb you already know. Some services (classic Key Vault access policies being the noteworthy holdout) still support a separate, older, non RBAC data plane permission model; know that both exist so a legacy Key Vault doesn't confuse you when RBAC role assignments alone don't unlock its secrets, check whether it's still on the vault's classic access policy model before troubleshooting.

Managed identity, system vs. user assigned. A system assigned managed identity is created and destroyed in lockstep with exactly one resource, enable it on an App Service, and Azure creates a service principal in your tenant tied 1:1 to that App Service's lifecycle; delete the App Service, the identity vanishes with it. This is the right default for the common case: one app, one identity, no sharing, no cleanup burden. A user assigned managed identity is a standalone Azure resource in its own right  with its own lifecycle, which you then attach to one or more compute resources, three Function Apps that all need the same Key Vault access can share one user assigned identity instead of you managing three separate role assignments. Reach for user assigned when identity needs to outlive a single resource (you're about to blue green swap the App Service and don't want the identity, and its role assignments, to reset) or when multiple resources genuinely share one permission set; default to system assigned otherwise, because it's one less standalone object to track, secure, and eventually orphan.

DefaultAzureCredential, and why it's the shape it is. The Azure.Identity package's DefaultAzureCredential is a chain of credential attempts, tried in order until one succeeds: environment variables (AZURE CLIENT ID etc., for service principal with secret scenarios like some CI runners), then managed identity (works only when actually running in Azure), then Visual Studio's signed in account, then the Azure CLI's signed in session, and a few more. The entire point is that the same unmodified code runs on your dev machine (falling through to your session) and in production (falling through to the managed identity), you are not supposed to write. That branchless portability is also its one real cost: the chain does real network probing at each attempted step, which adds latency and, worse, ambiguity, if a step's SDK version has a bug or a step times out unexpectedly, diagnosing which credential source actually fired (or silently failed and fell through) takes real log diving. Production hardened services often pin directly to once they're confident they'll only ever run in Azure, trading the dev/prod code parity convenience for a single deterministic auth path with no probing overhead.

The workflow (copy this).

Assumes has already run and you're pointed at the right subscription.

Produce the artifact.

Build a tiny end to end proof, not a toy: one App Service, one Key Vault, one secret, one managed identity, zero passwords.
Create a resource group, a Key Vault (RBAC authorization mode, not classic access policies, ), and an App Service running a minimal ASP.NET Core app.
Put one secret in the vault.
Enable a system assigned managed identity on the App Service and grant it, scoped to that one vault, not the resource group.
Wire AddAzureKeyVault + DefaultAzureCredential into the app so the secret surfaces through IConfiguration, and add an endpoint that echoes (masked) that it successfully read the value.
Deploy, hit the endpoint, confirm the secret resolves with no connection string, key, or password anywhere in App Service configuration.
Now the falsification step, which is the part that actually teaches the RBAC scoping lesson: remove the role assignment  and hit the endpoint again, watch it fail with an authorization error, then restore the assignment and watch it succeed. You've now directly observed the control plane/data plane split (the App Service's own control plane permissions never changed) and RBAC scope taking effect in real time.

Pitfalls.
Granting the role at the resource group "just to be safe," then forgetting it's there. Six months later someone adds an unrelated Storage Account to that group and every service principal with a group level role assignment now has access to it with no review, no PR, no signal. The tell: returns roles nobody remembers granting, or a security review turns up access nobody can justify.
Assuming Contributor on a resource means data access to it. Contributor on a Storage Account lets you rotate its keys and reconfigure it, it does not, alone, let you list or read blobs. The tell: "Access Denied" on a blob read from an identity that clearly shows up as Contributor in the portal's Access Control blade; the fix is a data plane role (/Contributor), assigned separately.
A legacy Key Vault still on classic access policies instead of RBAC authorization mode. Role assignments silently do nothing there, the vault checks its own access policy list, not Entra RBAC. The tell: role assignment succeeds, the app still gets a 403; check before troubleshooting further.
DefaultAzureCredential silently falling through to the wrong credential in a shared dev box. If a colleague's stale session or an old environment variable is present, the chain may authenticate as them, not the managed identity you intended to test, and it'll "work," just as the wrong principal, masking a permissions gap that will only surface in production. The tell: it works locally with confusing permissions (too much or too little) that don't match what you configured for the managed identity.
Reusing one user assigned managed identity across every app in a resource group "for simplicity." It collapses the blast radius argument entirely, compromise any one app and you've compromised every role assignment ever granted to that identity, across every app that shares it. The tell: an incident review can't answer "which app actually made this call" because the identity is indistinguishable across callers.
Confusing an app registration's client secret expiry with "the app broke for no reason." Client secrets have a hard expiration (commonly 6, 24 months); nothing alerts you by default. The tell: an integration that worked for a year suddenly fails all authentication with no code change, check for an expiry date before assuming anything else is wrong.

Common misconception.
"Azure AD" is just the old name for what's now called Entra ID, so my existing knowledge and diagrams still apply exactly, no functional change.

Mostly true and worth internalizing precisely because it's mostly true: the rename (2023) is branding, not re architecture, the underlying object model, APIs, and RBAC mechanics are unchanged. The trap is saying "Azure AD" out loud in an interview or a design doc in 2026, which reads as several years out of date to anyone who's been in the ecosystem recently, use "Microsoft Entra ID," or just "Entra ID," on first and later mentions.
"Managed identity" means my app is automatically secure, I don't need to think about scope.

A managed identity only solves the credential handling half of the problem (no password to leak, no secret to rotate manually). It says nothing about what that identity can touch, an over broadly scoped managed identity is just as dangerous as an over broadly scoped service principal with a client secret; the credential safety win and the least privilege win are two separate jobs, and skipping the second while celebrating the first is how a "secure by managed identity" app ends up with subscription wide Contributor because someone assigned the role at the wrong scope to unblock a deploy and never came back to tighten it.
"If I gave a service principal Contributor on the subscription, I've covered every resource it'll ever need."

Technically true and exactly the problem, Contributor at subscription scope means that identity now has standing access to every resource group and resource that will ever be created under that subscription, forever, which is precisely the "least privilege" property RBAC scoping exists to prevent you from giving away by default.

Check yourself.

Your app has Contributor on a Storage Account and gets a 403 trying to list blobs. What's happening, and what fixes it?
Contributor is a control plane role, it governs managing the Storage Account resource itself (keys, configuration, networking), not the data inside it. Blob access is a data plane operation authorized separately. Fix: grant a data plane role like or, scoped to that storage account (or container), in addition to (or instead of) Contributor.

What's the actual difference between an app registration and a service principal, and why does it matter which one you assign a role to?
The app registration is the tenant wide definition of the application's identity (name, redirect URIs, requested permissions, client ID), it's the template and by itself has no permissions. The service principal is the local, tenant specific instantiation of that identity that Entra ID actually uses for authorization, role assignments live on the service principal, not the app registration. This matters practically for multi tenant apps, where one registration can have a different service principal (and different role assignments) in every tenant it's installed into.

You granted a service principal Contributor at a resource group scope. A teammate adds a new Storage Account to that group next month. Does the service principal automatically have access to it, and is that good or bad?
Yes, RBAC inherits downward from scope, so any resource added to that resource group afterward automatically falls under every role assignment made at that group level, with no additional action taken. This is exactly the mechanism that makes broad, high scope role assignments risky: access silently expands as the resource group grows, with no review checkpoint. The mitigation is scoping role assignments as low (single resource, not resource group; resource group, not subscription) as the task genuinely requires.

Why does DefaultAzureCredential exist, and what's the tradeoff of using it versus pinning directly to ManagedIdentityCredential in production?
It exists to let the same unmodified code authenticate both during local development (falling through to your Azure CLI or Visual Studio session) and once deployed to Azure (falling through to the managed identity), eliminating environment specific auth branching in application code. The tradeoff: the credential chain does real sequential probing at each step, adding latency and some ambiguity about which credential source actually fired if something misbehaves; production services that are certain they'll only ever run in Azure often pin to ManagedIdentityCredential directly for a faster, more deterministic path.

You enable a system assigned managed identity on an App Service, grant it a role, then later need three more App Services to share that exact same permission set. What should you have used instead, and why?
A user assigned managed identity, it's a standalone resource independent of any one compute resource's lifecycle, so it can be attached to multiple App Services at once, and role assignments are managed once on the identity rather than duplicated per resource. A system assigned identity is tied 1:1 to the resource it's enabled on and disappears when that resource is deleted, so it can't be shared or reused across multiple compute resources.

Your Key Vault has an RBAC role assignment granting an app's managed identity Key Vault Secrets User, but secret retrieval still fails with an authorization error. Name two distinct causes worth checking before assuming the role assignment is wrong.
(1) The vault may still be on the classic access policy authorization model rather than RBAC mode, check enableRbacAuthorization, in which case Entra RBAC assignments are ignored entirely by that vault. (2) The vault may have a network firewall enabled that requires the calling resource's VNet integration/private endpoint to match the vault's allowed network rules, independent of whether the identity's permissions are correct.

Terms used.
Microsoft Entra ID (formerly Azure Active Directory), see./dictionary.md
Tenant, see./dictionary.md
App registration, see./dictionary.md
Service principal, see./dictionary.md
RBAC (role based access control), see./dictionary.md
Scope (Azure RBAC), see./dictionary.md
Control plane / ARM (Azure Resource Manager), see./dictionary.md
Data plane, see./dictionary.md
Managed identity (system assigned / user assigned), see./dictionary.md
DefaultAzureCredential, see./dictionary.md
Key Vault, see./dictionary.md

Going deeper.
Previous: L01, The Resource Model and How You Touch Azure establishes the tenant/subscription/resource group hierarchy this lesson's RBAC scopes attach to.
Next: L03, Compute, The Menu and How to Choose, every compute option covered there (App Service, Functions, Container Apps) is where you'll actually enable the managed identities this lesson teaches.
L08, Security and Governance in a Regulated Shop goes much deeper on Key Vault patterns, Azure Policy, and landing zone identity design, this lesson is the prerequisite groundwork for that one.
For the general (non Azure specific) authentication/authorization concepts underneath all of this, tokens, claims, OAuth flows, see the companion web auth and authorization guides.
For how secrets like Key Vault managed connection strings fit into a broader secrets handling strategy across environments, see secrets management.


Part 7. Compute Menu And How To Choose.

Compute, The Menu, and How to Choose.
Azure has five different answers to "where does my code run," and the wrong pick costs you either money, cold start latency, or three weeks of Kubernetes yak shaving.

Tier: Novice
Lesson handle: Given a plain English description of a workload (a.NET Core web API, a nightly batch job, an event driven queue processor, a fleet of stateful game servers), you can name the correct compute service, justify it against the two runners up, and sketch the az commands or Bicep resource block to stand it up.

TL;DR.
App Service is Azure's PaaS home for web apps and APIs, you give it code or a container, it gives you a URL, TLS, scaling, and deployment slots. This is the default answer for a.NET Core web API unless something specific rules it out.
Azure Functions is for event driven, short lived, per invocation compute. In 2026, Flex Consumption is the recommended default hosting plan, it replaced classic Consumption as Microsoft's steer for new projects (classic Linux Consumption is on a retirement clock, Sept 30, 2028).
Container Apps is the serverless Kubernetes middle ground: you get containers, scale to zero, and Dapr/KEDA style scaling rules without ever touching a kubectl command or paying for idle nodes.
AKS is Azure's real Kubernetes, you own the control plane configuration surface (though Microsoft manages the control plane nodes) and you reach for it only when you actually need Kubernetes primitives (custom operators, service mesh, multi team multi tenant clusters), not just "containers."
VMs and VM Scale Sets (VMSS) are the IaaS floor, full OS control, full ops burden. You land here for legacy Windows Server dependencies, specialized OS configuration, or licensing situations that PaaS can't accommodate.
The deciding questions, in order: Do I need a full OS? becomes then Is my workload request/response or event driven? becomes then Do I need Kubernetes specifically, or just "containers"?
Every option except raw VMs ultimately runs your app inside some flavor of container or sandboxed process, the differences are in who manages the layer above that, and how you're billed for idle time.
A.NET Core Web API with no unusual OS dependency defaults to App Service, full stop, until you have a concrete reason to move off it.

Intuition.

Picture five ways to get dinner on the table tonight.

VMs/VMSS is buying a house with a full kitchen. You choose the appliances, you do the plumbing, you're on the hook when the stove breaks at 2am, but you can cook literally anything, including dishes with weird equipment nobody else supports.

AKS is renting a stall in a shared commercial kitchen with your own equipment and your own staff rota. Someone else built and maintains the building (the Kubernetes control plane), but you still schedule your own cooks, manage your own inventory, and coordinate with the other stalls using the building's shared systems (networking, service discovery). Powerful, but you signed up to run kitchen operations, not just cook.

Container Apps is a ghost kitchen, you bring a recipe (a container image), and the platform handles the stove, the staffing, and turns the burner off when nobody's ordering. You get real cooking flexibility without owning any equipment or scheduling any staff.

App Service is ordering from a restaurant with a fixed menu of cooking styles (a "plan"), you hand them your dish, they always keep the grill warm (unless you choose the cheapest tier), and they hand you a table with your name already on it (a URL, TLS cert, custom domain). Deployment slots are like having a second table set up in the back where the kitchen tries the new recipe on a friend before it goes on the public menu, then you literally swap which table is "front of house."

Azure Functions is a vending machine. Nobody's staffing it between purchases. Someone puts a coin in (an HTTP call, a queue message, a timer), the machine wakes up just long enough to dispense one item, then goes back to sleep. You pay (mostly) for dispenses, not for the machine sitting there. Flex Consumption is the newer vending machine model that also lets you keep a few items pre loaded in the chute so the very first customer of the day doesn't wait for the restocking arm, that's what "always ready instances" buys you against cold start.

The AWS literate shortcut: App Service ≈ Elastic Beanstalk crossed with a chunk of App Runner (no exact single analogue, Azure gives you the URL+TLS+scaling bundle as one first class PaaS primitive, AWS spreads it across services); Azure Functions ≈ Lambda; Container Apps ≈ App Runner/Fargate for the "just run my container, handle the scaling" experience; AKS ≈ EKS; VMSS ≈ EC2 Auto Scaling Groups.

What's actually happening.

App Service: plans, instances, and slots.

An App Service Plan is the thing you actually pay for and scale, it's a set of VM instances (sizes ranging from Free/Shared/Basic through Standard, Premium, PremiumV2/V3, and now PremiumV4, GA'd around September 2025 on newer AMD based SKUs with meaningfully better throughput than v3) that host one or more App Service (web app) resources. This is the layer people trip on: the plan is the compute you pay for; the app is the logical site definition (its config, its code, its slots) that runs on that plan. Multiple apps can share one plan (and share its capacity, a noisy app can starve its plan mates), or you can give each app its own plan for isolation.

Scaling has two axes: scale up (bigger VM SKU, more CPU/RAM per instance, you do this to raise a ceiling) and scale out (more instances of the same SKU, you do this to handle more concurrent load, and it's the axis autoscale rules actually drive). Below Standard tier you don't get autoscale or slots at all, this is the single most common reason a team's "App Service isn't working right" turns out to be "you're on Basic."

Deployment slots are separate live instances of the same app, sharing the plan's compute, each with its own hostname  and, critically, a separately toggleable set of "slot specific" app settings (so a staging slot can point at a staging connection string while everything else is identical). The operation that makes slots earn their keep is slot swap: Azure warms up the target slot (runs it through its actual startup path, including hitting a configurable "warm up" path) before swapping the routing, so production traffic hits a cold started, already warmed instance, not a freshly booting one. This is your zero downtime deploy primitive for App Service, and it's a live rollback mechanism too: swap back if the new slot misbehaves.

Azure Functions: five hosting plans, one execution model.

Functions execute a single function's code in response to a trigger (HTTP call, Storage queue message, Service Bus message, timer, Event Grid event, Cosmos DB change feed, and others) and can write to bindings (input/output data connections wired up declaratively instead of hand rolled SDK calls). The execution model is the same everywhere; what differs across hosting plans is who pays for idle time and how fast a cold instance can start.

As of 2026 there are five hosting options:
Consumption (classic), the original serverless plan: true scale to zero, billed per execution and per GB second, cold starts possible. Linux Consumption specifically is retiring September 30, 2028, Microsoft's steer is to migrate to Flex Consumption, not build new workloads on classic Consumption.
Flex Consumption, the current recommended default for new serverless Functions work. It keeps scale to zero economics but adds private networking (VNet integration without the Premium plan price tag), per instance memory sizing (you're not locked to one fixed instance shape), and always ready instances, a configurable number of pre warmed instances kept standing by specifically to cut cold start latency for your first requests.
Premium, pre warmed instances as standard (not just optional), execution timeouts up to 60 minutes (vs. Consumption's much shorter ceiling), full VNet integration. You reach for this when you need longer running functions or predictable low latency under bursty load and Flex's always ready knobs aren't enough control.
Dedicated (App Service Plan hosted), Functions running on a regular App Service Plan you already pay for, e.g., because you're colocating with a web app and want to use capacity you've already provisioned instead of paying for a separate serverless plan.
Container Apps hosted Functions, package your function app as a container and run it on the Container Apps environment described below, useful when your Functions code shares a base image or CI pipeline with other containerized workloads.

The practical decision for a greenfield event driven workload in 2026: start on Flex Consumption unless you specifically need Premium's longer execution ceiling or you're deliberately colocating on infrastructure you already run.

Container Apps: serverless containers with KEDA under the hood.

Azure Container Apps runs arbitrary container images on a managed Container Apps Environment (a logical boundary that groups apps sharing a virtual network and a Log Analytics workspace). It's built on Kubernetes under the hood, but that layer is fully abstracted away, no cluster to patch, no node pool to size, no kubectl required for day to day operation.

Two plan types:
Consumption, true serverless: scale to zero, pay per vCPU second/GiB second actually used, autoscale driven by KEDA scale rules (HTTP concurrency, queue depth, CPU/memory, or custom metrics) so a container app can scale on "messages waiting in a Service Bus queue" the same way Functions can, but with a full container instead of a single function unit of execution.
Dedicated plan, reserved, predictable capacity for workloads that don't want scale to zero cold starts or that need workload profiles isolated from noisy neighbors.

Container Apps also bakes in Dapr integration (sidecar based service invocation, pub/sub, state management, bindings) if you want microservice plumbing without hand wiring it, and built in revisions (versioned deployments you can traffic split between, conceptually similar to App Service slots but oriented around container image versions rather than a warm swap of a whole site).

Choose Container Apps over App Service when your unit of deployment is genuinely a container (not a code + framework a buildpack can absorb) and you want KEDA style event driven scaling without adopting Kubernetes as an operational discipline. Choose Container Apps over AKS when you don't need Kubernetes primitives directly, no CRDs, no service mesh you're hand configuring, no multi tenant cluster sharing model you're building yourself.

AKS: real Kubernetes, managed control plane.

Azure Kubernetes Service gives you an actual Kubernetes API server, actual kubectl, actual node pools you size and patch (Azure manages the control plane nodes and their availability; you still own node pool sizing, upgrades cadence, and everything you deploy into the cluster). You reach for AKS specifically when the team needs Kubernetes native capabilities Container Apps doesn't expose, custom controllers/operators, a service mesh you're actively configuring (Istio/Linkerd), fine grained multi tenant namespace isolation across many teams sharing infrastructure, or an existing Kubernetes manifest/Helm chart investment you're lifting into Azure rather than rewriting.

The tell that a team picked AKS for the wrong reason: nobody on the team can articulate a Kubernetes primitive they actually need, they just wanted "containers," which Container Apps gives you for a fraction of the operational surface area.

VMs and VM Scale Sets: the IaaS floor.

A Virtual Machine is a full OS instance you provision, patch, and secure yourself. A VM Scale Set (VMSS) is a group of identical VMs managed as a set, with autoscale rules and rolling upgrade orchestration across the set, Azure's answer to "many identical machines that come and go together," conceptually parallel to an EC2 Auto Scaling Group.

You land here when something concrete rules out every PaaS/CaaS option above: a legacy Windows Server dependency that won't run in App Service's sandboxed hosting model, licensing that requires OS level control, specialized hardware/driver requirements, or an existing on prem VM image you're lifting and shifting as a first migration step before re platforming later. "We're comfortable with VMs" is not, by itself, a reason, it's usually a sign the decision was made by default rather than by elimination.

Figure: the elimination order, OS control, then request shape, then "do you really need Kubernetes."

The workflow (copy this).

For a typical.NET Core web API landing on App Service:

For an event driven queue processor on Flex Consumption:

A minimal Bicep sketch of the same App Service pair (see L06 for the full IaC lesson):

Produce the artifact.

Stand up one App Service Plan (Standard tier, so slots are available) hosting a trivial ASP.NET Core minimal API with a single endpoint. Create a staging slot, deploy a version that returns to production and a version returning to staging, then perform a slot swap and confirm production now serves v2 with zero request failures during the swap (hit the endpoint in a tight loop from a second terminal while the swap runs). Tear it down afterward, this exercise is about feeling the swap mechanism, not keeping a resource group alive.

Pitfalls.
Putting unrelated apps on the same plan and being surprised by noisy neighbor CPU starvation. The tell: one app's traffic spike degrades another app's response times with no code changes on the victim. Fix is separating plans, not scaling up the shared one.
Assuming Basic tier gives you slots or autoscale. The tell: fails or autoscale rules silently don't apply. Both require Standard tier or above.
Sizing Flex Consumption's always ready instance count to zero and then being shocked by cold start latency on the very first production request of the day. The tell: p99 latency spikes specifically on low traffic windows, not high traffic ones, that's cold start, not overload.
Reaching for AKS because "we need containers" without a concrete Kubernetes primitive in mind. The tell: nobody can name the operator, mesh, or multi tenant isolation requirement that Container Apps doesn't already cover; three months later the team is debugging node pool upgrades instead of shipping features.
Forgetting that a slot swap warms up the target slot using its actual startup path, if your app's startup does something environment specific (e.g., reads a config value that's only set in production app settings, not slot specific settings), the warm up can succeed against the wrong config and you won't find out until after the swap. The tell: post swap errors that only appear against real production dependencies, never during staging verification.
Treating classic (non Flex) Consumption as the safe default for new Functions work in 2026. The tell: onboarding a new event driven workload without checking Flex Consumption first, it's the currently recommended default, and Linux Consumption specifically is on a retirement clock (Sept 30, 2028).
Confusing scale up and scale out when an autoscale rule "isn't working." The tell: someone bumps the App Service Plan SKU (scale up) to fix a concurrency problem that only scale out (more instances) actually addresses.

Common misconception.
"Azure Functions and App Service are basically the same thing, Functions is just App Service for smaller pieces of code."

They share billing DNA under the App Service umbrella (Functions can even run on a Dedicated App Service Plan), but the execution model is fundamentally different: App Service runs a long lived process that stays up serving whatever traffic arrives at whatever endpoints you define; Functions instantiates on a specific trigger, runs one invocation, and (on serverless plans) can scale to literally zero instances between invocations. The mental model isn't "Functions is App Service but smaller", it's "App Service is a restaurant that stays open; Functions is a vending machine that only wakes up per purchase."
"Container Apps is just AKS with training wheels, so anything Container Apps can do, AKS can do better."

AKS gives you more control, not more capability for the workloads Container Apps targets, you're trading a fully managed KEDA driven scaling experience for the operational burden of managing node pools, cluster upgrades, and Kubernetes version skew, in exchange for primitives (custom operators, service mesh you configure yourself) that most web API and event processing workloads never touch.

Check yourself.

Q1: A.NET Core web API needs zero downtime deploys with an easy rollback path. What App Service feature gives you this, and what actually happens under the hood during the operation?
Deployment slots plus a slot swap. Azure warms up the target slot by running it through its real startup path (including any configured warm up path) before rerouting production traffic to it, so the swap presents already warmed code to live traffic, and swapping back is the rollback mechanism.

Q2: What is the current (2026) recommended default hosting plan for a brand new Azure Functions workload, and what specifically changed from the older default?
Flex Consumption. It keeps scale to zero billing like classic Consumption but adds private VNet integration without Premium pricing, per instance memory sizing, and configurable always ready (pre warmed) instances to reduce cold starts. Classic Linux Consumption is on a retirement path (Sept 30, 2028).

Q3: Your team wants "containers" for a new service. What question determines whether that means Container Apps or AKS?
Whether you need a specific Kubernetes native primitive, custom operators/CRDs, a service mesh you're actively configuring, or fine grained multi tenant cluster isolation across teams. If the honest answer is "we just want to run a container image with autoscaling," that's Container Apps; reaching for AKS without a concrete primitive in mind buys unnecessary operational burden.

Q4: What's the difference between "scale up" and "scale out" on an App Service Plan, and which one does autoscale actually drive?
Scale up changes the VM SKU size (more CPU/RAM per instance) to raise a ceiling; scale out adds more instances of the same SKU to handle more concurrent load. Autoscale rules drive scale out, not scale up.

Q5: Name the two Container Apps plan types and the billing/scaling difference between them.
Consumption (serverless, scale to zero, billed per actual vCPU second/GiB second usage, KEDA driven autoscale) and Dedicated (reserved, predictable capacity for workloads that don't want scale to zero cold start behavior or need workload isolation from noisy neighbors).

Q6: A workload has a hard requirement for a legacy Windows Server dependency that won't run in a sandboxed PaaS hosting model. Where does it land, and why is that the last resort rather than the first choice?
VMs or VM Scale Sets, the IaaS floor, where you own the full OS and its patching/security burden. It's the last resort because every layer above it (App Service, Functions, Container Apps, AKS) offloads some or all of that operational burden to Azure; you only drop to VMs when something concrete (OS level licensing, unsupported dependency, specialized hardware) rules every managed option out.

Terms used.
App Service Plan, see./dictionary.md
Deployment slot / slot swap, see./dictionary.md
Azure Functions trigger and binding, see./dictionary.md
Flex Consumption, see./dictionary.md
Container Apps Environment, see./dictionary.md
KEDA, see./dictionary.md
Dapr, see./dictionary.md
AKS (Azure Kubernetes Service), see./dictionary.md
VM Scale Set (VMSS), see./dictionary.md

Going deeper.
Previous: L02, Identity Is the Foundation, the RBAC scopes and managed identities you'll attach to whichever compute you pick here.
Next: L04, Networking and Private Connectivity, how App Service, Functions, Container Apps, and AKS actually reach a VNet, and why "VNet integration" means something different for each.
L06, Infrastructure as Code and Deployment, the full Bicep/Terraform/pipeline treatment of standing these resources up repeatably.
L09, Reliability, Scale, and Cost, autoscale rules, reservations, and reading a bill once these compute choices are live in production.
If Kubernetes concepts here felt thin, the kubernetes guide covers AKS's underlying primitives in depth; docker covers the container image layer every option except raw VMs ultimately runs.
For the AWS side vocabulary this lesson kept nudging against (Lambda, Fargate, EKS, Auto Scaling Groups), the parallel compute lesson lives in aws.


Part 8. Networking And Private Connectivity.

Networking and Private Connectivity.
Azure's network is a set of nested boxes you build yourself, a VNet you draw the borders of, subnets you carve inside it, and rules you attach to control what crosses each line, and the entire "make it private" story is about routing traffic around the public internet without routing it through insecure shortcuts.

Tier: Intermediate
Lesson handle: Given a resource diagram for a three tier.NET app (App Service, Azure SQL, Key Vault), you can say, and defend, exactly which of Service Endpoints or Private Endpoints each dependency should use, sketch the VNet/subnet layout that supports it, and pick Load Balancer vs Application Gateway vs Front Door for the public entry point, with reasons for each choice.

TL;DR.
A Virtual Network (VNet) is a private IP address space you define; subnets carve it up, and almost everything else in this lesson is about controlling what can cross a subnet boundary.
NSGs (Network Security Groups) are stateful, priority ordered allow/deny rule lists attached to subnets or NICs, Azure's version of a security group, but explicitly rule numbered rather than purely additive.
Service Endpoints keep traffic on Azure's backbone but the PaaS resource still has a public IP and a firewall allow list; Private Endpoints give the PaaS resource an actual private IP inside your VNet, these are not two flavors of the same thing, they are different generations of the same problem, and Private Endpoint is now the default recommendation.
VNet Integration (outbound, for App Service/Functions) and Private Endpoints (inbound, for anything) solve opposite directions of the same "my PaaS resource needs to sit on my private network" problem, conflating them is the single most common Azure networking mistake.
Private DNS zones exist because a Private Endpoint's private IP is useless if every client still resolves the resource's hostname to its public IP, DNS has to be told to lie, on purpose, inside your VNet.
Load Balancer operates at L4 (TCP/UDP, no HTTP awareness), Application Gateway at L7 within a region (HTTP aware, WAF capable), Front Door at L7 globally (same idea, but anycast and edge based), pick by scope (regional vs global) and layer (packets vs HTTP semantics) needed.
VPN Gateway and ExpressRoute are the two ways to connect an on prem network to a VNet, one tunnels over the public internet with encryption, the other is a private circuit through a connectivity provider that never touches the public internet at all.
In a regulated Wealth Management shop, assume every PaaS resource should end up behind a Private Endpoint with public network access disabled, that's the default posture you'll be asked to implement, not an edge case.

Intuition.

Picture Azure as a big office building Microsoft owns, and inside it you get to build your own floor. The VNet is the outline of your floor, you draw where the walls of your company's space are, and you pick the address range (the room numbers) up front. Subnets are the individual rooms on that floor: one room for your web servers, one for your database tier, one for a gateway appliance. An NSG is the guard posted at each room's door with a numbered list of rules, "allow port 443 from the hallway, allow port 1433 from the web server room, deny everything else", checked in order, first match wins, and the guard remembers connections (stateful), so a reply to traffic you let in doesn't need its own explicit rule.

Now here's the part that trips people up. Some services in this building, Azure SQL, Storage, Key Vault, don't actually live on your floor. They live in a shared utility floor elsewhere in the building, and by default anyone in the city (the public internet) can ring their doorbell if they have the address and a key (connection string + firewall rule). Service Endpoints are like telling the building's internal mail system "when my floor sends mail to the SQL utility floor, route it through the internal mail chutes, not out onto the street and back in", faster and more private, but the utility floor still has a street facing front door with a bouncer checking a guest list (IP firewall rules). Private Endpoints are the upgrade: Azure actually installs a physical door for that SQL server directly on your floor, with its own room number (private IP) in your subnet. Nobody outside your floor can even see that door exists unless you told them the address, and you can padlock the utility floor's street entrance entirely (disable public network access).

The catch: everyone in the building still has an old phone book (DNS) that lists the SQL server's street address (public IP), not its new door on your floor. Private DNS zones are you reprinting the phone book for people on your floor only, so when your app looks up myserver.database.windows.net, it gets directed to the door down the hall instead of out to the street.

Getting people into the building at all is a separate problem, that's Load Balancer (a lobby directory that just tells elevators which floor based on nothing but the request coming in, no idea what's inside the envelope), Application Gateway (a lobby attendant who actually opens the envelope, reads the address written in HTTP terms, the URL path, the host header, and can also frisk visitors for weapons, which is the WAF), and Front Door (the same attendant, except now there's one stationed at every building entrance in every city worldwide, and they all know how to route you to whichever city's building is closest and healthy). And if your company already has its own private office building elsewhere (on prem), you either dig a tunnel under the street that only your traffic uses (VPN Gateway, encrypted, over the public internet) or you pay a courier company to run a dedicated private hallway directly between the two buildings that the public street never touches at all (ExpressRoute).

What's actually happening.

VNets and subnets: the address space you own.

A VNet is a logical, isolated network you define inside a region, scoped to a resource group, with an address space you choose in CIDR notation (e.g., ). It does not automatically route anywhere outside itself, that has to be built deliberately (peering, gateways). Subnets are non overlapping ranges carved from that space (e.g., for a web tier, for data). Azure reserves five IP addresses in every subnet (network address, default gateway, two for Azure DNS reservations, broadcast), a subnet with 256 addresses really gives you 251 usable ones, and this catches people who plan capacity too tightly.

Some subnets are special purpose and Azure enforces this: an Application Gateway needs a dedicated subnet with nothing else in it; a VPN Gateway needs a subnet literally named GatewaySubnet; Private Endpoints need a subnet with a specific policy setting enabled (Private Endpoint network policies).

VNet peering connects two VNets (same region or across regions, "Global VNet Peering") so resources in each can talk over Microsoft's backbone using private IPs, as if they were one network, but peering is not transitive: if VNet A peers with B, and B peers with C, A cannot reach C through B without its own direct peering or a hub and spoke topology with a shared routing point.

NSGs: stateful, priority ordered, and evaluated twice.

An NSG holds a list of security rules, each with a priority number (100, 4096, lower wins), a direction (inbound/outbound), and an allow/deny action on source/destination/port/protocol. Rules are evaluated in priority order and the first match wins, there's no "most specific rule wins" logic like some firewalls have, so ordering is the whole game. NSGs are stateful: if you allow an inbound connection, the return traffic is automatically allowed out, so you don't write mirror rules for responses.

The detail that causes real incidents: an NSG can be attached to a subnet, to a NIC (the virtual network interface of a VM), or both, and if both, traffic must pass both for inbound, and both again for outbound, evaluated independently. A rule that looks correct on the subnet NSG can still be blocked by a stricter NIC level NSG nobody remembered was there.

Service Endpoints vs Private Endpoints/Private Link, the real distinction.

This is the part of Azure networking most likely to get tested in an interview, so get the mental model exact.

Service Endpoints extend your VNet's identity onto the Azure backbone for a specific service (Microsoft.Sql, Microsoft.Storage, etc.). Traffic from your subnet to that service travels the Microsoft backbone instead of the public internet, and, critically, the service can now be configured to only accept traffic that is tagged as coming from that specific subnet, via the resource's firewall (e.g., Azure SQL firewall "Virtual Networks" rule). But the resource itself still has a public endpoint and a public IP; you're narrowing who is allowed to knock, not moving the door. DNS resolution is completely unaffected, the hostname still resolves to the public IP, and the security control lives entirely in the destination's firewall.

Private Endpoints (built on the Azure Private Link platform) are the newer, more thorough answer. Azure provisions a network interface with a private IP address, inside your subnet, that maps to that specific PaaS resource instance. Traffic to it never leaves your VNet's private address space and never touches a public IP for that resource at all. You can then disable the resource's public network access entirely, and it becomes genuinely unreachable from the internet, not just firewalled, but doorless from the outside. This is what makes Private Endpoints the right answer for a regulated environment: the security boundary is architectural (no public IP exists to reach) rather than a policy check (an allow list that could be misconfigured).

The tradeoff: Private Endpoints cost more (an hourly charge per endpoint plus data processing), require a subnet with capacity for the extra NICs, and, the part everyone forgets, require Private DNS to actually work end to end (below). Service Endpoints are simpler, free, and fine for less sensitive workloads or dev/test; Private Endpoints are the default you reach for when the data is regulated, which for a Wealth Management shop is presumptively everything touching client PII or financial records.

There is no clean single AWS analogue for this pair, the closest mapping is Service Endpoints resembling VPC Endpoints (Gateway type) for S3/DynamoDB, and Private Endpoints resembling VPC Endpoints (Interface type) backed by AWS PrivateLink, but Azure's split between the two as genuinely different generations, rather than just two endpoint types of one feature, is more pronounced than AWS's framing.

VNet Integration, the outbound half nobody names correctly.

Private Endpoints solve inbound private connectivity to a PaaS resource. VNet Integration solves the opposite direction: it lets an App Service or Function App (which normally runs on shared, Microsoft managed infrastructure with no VNet presence at all) send its outbound calls through your VNet, so those outbound calls can reach things that only exist inside your VNet, a VM on a private subnet, an on prem system over ExpressRoute, or a Private Endpoint fronted resource that requires the caller to be VNet resident to even resolve its DNS correctly.

VNet Integration does not give your App Service a private inbound address, the app's public URL is unaffected; it only changes where outbound traffic exits from. People regularly build the picture backwards: they assume VNet Integration is what makes their App Service reachable privately, when in fact making the App Service itself private only requires Private Endpoints for App Service (a separate, additional feature) plus disabling public access on the app.

Private DNS zones, why the door is useless without a new phone book.

A Private Endpoint gives a resource a private IP, but the resource's hostname (mystorage.blob.core.windows.net, mysql.database.windows.net) still, by default, resolves via public DNS to the public IP. If you stopped there, clients inside your VNet would resolve the name to the public address, hit the (now firewalled off) public endpoint, and fail.

Azure Private DNS zones fix this by hosting an override zone (e.g., privatelink.database.windows.net) linked to your VNet, containing an A record that maps the resource's hostname to its new private IP. When a Private Endpoint is created, Azure can auto register this record for you if the private DNS zone is linked. The mental model: DNS itself doesn't change globally, you're creating a VNet scoped DNS override that only clients attached to that VNet (or linked VNets) will see, so the same hostname resolves differently depending on where you're standing. Get the DNS zone name or the VNet link wrong, and the Private Endpoint exists, works, and is completely invisible to anything trying to use it, a very common "it's provisioned but nothing can reach it" support ticket.

Load Balancer vs Application Gateway vs Front Door.

These three are frequently confused because all three "balance load," but they solve different problems at different layers and different scopes:
Azure Load Balancer operates at Layer 4 (TCP/UDP). It distributes connections based on IP/port tuples with no visibility into HTTP content, no host header routing, no path routing, no TLS termination (in the common configuration it just passes packets through). It comes in public (internet facing) and internal (private IP only, VNet internal) SKUs. Use it when you need raw throughput and don't need HTTP aware decisions, fronting a set of VMs or a backend tier where routing is uniform.
Application Gateway operates at Layer 7, is regional (lives in one VNet, one region), understands HTTP/HTTPS, and can do path based routing, host based routing, TLS termination, cookie based session affinity, and, critically for a regulated shop, has an integrated Web Application Firewall (WAF) mode that inspects requests against OWASP rule sets for things like SQL injection and cross site scripting before they reach your app.
Azure Front Door is also Layer 7 and WAF capable, but it is a global, anycast, edge based service, traffic enters at whichever Microsoft edge point of presence is closest to the user, not at a single region. It does global load balancing and failover across regions, TLS termination at the edge, and CDN like caching. Use it when you have multiple regional deployments and want a single global entry point with automatic failover; use Application Gateway when you have one region (or want per region ingress control) and need L7/WAF within that region, the two are frequently layered together (Front Door globally, Application Gateway per region behind it) rather than treated as either/or.

A useful discipline: ask "is this decision about which region to send a user to, or about what to do with a request once it's in a region?" Front Door answers the first question; Application Gateway and Load Balancer answer the second.

Hybrid connectivity: VPN Gateway vs ExpressRoute.

For an on prem network (a bank's data center, an office) to reach a VNet privately:
VPN Gateway (specifically Site to Site VPN) establishes an IPsec encrypted tunnel over the public internet between your on prem VPN device and an Azure VPN Gateway resource deployed into the GatewaySubnet. It's fast to stand up, cheaper, and bounded by internet dependent throughput and latency characteristics, fine for moderate traffic, DR links, or getting connectivity live quickly.
ExpressRoute is a private, dedicated circuit from your on prem network to Microsoft's network, provisioned through a connectivity provider (a telecom/colo partner), that never traverses the public internet. It offers higher, more predictable bandwidth, lower latency, and higher reliability SLAs, at meaningfully higher cost and longer lead time to provision (it involves a physical circuit, not just a software config).

For a Wealth Management shop with an existing data center and compliance requirements around data never crossing the public internet, ExpressRoute is the credible answer for production connectivity to core banking or trading systems; VPN Gateway is the credible answer for a smaller office, a DR path, or getting a proof of concept connected fast. Both terminate into a Gateway resource in your VNet, and both can coexist (ExpressRoute primary, VPN as failover).

Caption: the app resolves the SQL hostname to the Private Endpoint's private IP via a linked Private DNS zone, then talks to SQL entirely inside Microsoft's backbone, no public IP touched.

The workflow (copy this).

The concrete sequence for locking a.NET App Service + Azure SQL pair behind Private Endpoints, which is the pattern you'll build and defend most often:

Order matters: create the Private Endpoint and DNS zone before disabling public access, so you can verify resolution and connectivity work while you still have a fallback path.

Produce the artifact.

Build and keep a one page network topology diagram plus a decision table for a hypothetical three tier Wealth Management app: App Service (web tier), Azure SQL Database (data tier), Key Vault (secrets), fronted publicly by either Application Gateway or Front Door.

The diagram should show: the VNet and its subnet layout (app subnet, private endpoint subnet, gateway subnet if hybrid connectivity is in scope), which resources sit where, which connections are Service Endpoint vs Private Endpoint, and where the Private DNS zone links attach. The decision table should have one row per resource with columns: Connectivity choice (Service Endpoint / Private Endpoint / VNet Integration), Why this one and not the other, Public network access: on or off, AWS equivalent anchor for your own memory. Being able to produce this from a blank page in under ten minutes is the actual proof of this rung, not reciting definitions.

Pitfalls.
Confusing VNet Integration with making the app private. VNet Integration only changes outbound routing for the App Service; the app's inbound URL stays public unless you separately add a Private Endpoint for the App Service itself and disable public access. The tell: "we VNet integrated the app but it's still reachable from the internet", that's expected, not a bug, unless the inbound side was also configured.
Creating the Private Endpoint but forgetting the Private DNS zone (or linking it to the wrong VNet). The endpoint provisions successfully, everything looks green in the portal, and connections still fail or silently hit the public endpoint. The tell: nslookup from inside the VNet still returns a public IP.
NSG rules that work on the subnet but get blocked at the NIC level, or vice versa, both are evaluated independently for a resource with both attached. The tell: "the rule is definitely there and definitely allows this" while traffic is still dropped; check both attachment points, not just the one you remember creating.
Assuming VNet peering is transitive. Spoke to spoke traffic through a hub does not work over peering alone; it needs either direct peering between the spokes or a routing appliance/User Defined Routes forcing traffic through the hub's Azure Firewall or NVA. The tell: two spokes peered to the same hub VNet cannot reach each other, and the fix people reach for first (adding another peering) is often unnecessary, a hub and spoke with forced tunneling routes is the actual answer.
Disabling public network access before verifying the private path works. This locks the team out with no fallback while they debug DNS or NSG issues live. Always verify the Private Endpoint resolves and connects successfully first, then flip public access off.
Choosing Application Gateway when the real requirement is multi region failover, or choosing Front Door when the real requirement is per region path based routing within one deployment. The tell: a single region app with an Application Gateway that someone is trying to make "global" by adding Traffic Manager on top, when Front Door already does that job natively; or a global Front Door deployment where all the actual routing logic (paths, hosts) lives awkwardly in origin group rules instead of a regional Application Gateway.
Treating Service Endpoints as "good enough" for regulated data by default. They reduce exposure but the resource still has a public IP and DNS name; a misconfigured or overly broad firewall rule (e.g., "Allow Azure services") reopens the door. For anything with compliance weight, the default should be Private Endpoint with public access disabled, not Service Endpoint with a tight firewall.

Common misconception.
"We added a Private Endpoint, so the resource is private now.", Not automatically. Until public network access is explicitly disabled on the resource, the public endpoint still exists and still accepts traffic (subject to its firewall). The Private Endpoint adds a private path; it doesn't remove the public one by itself.
"VNet Integration means the App Service now lives inside the VNet.", It means the App Service's outbound traffic routes through the VNet. The app's compute still runs on Microsoft managed infrastructure outside the VNet; nothing about VNet Integration changes who can reach the app's public URL.
"NSGs work like a simple allow list, more rules just add more access.", NSGs are priority ordered with first match wins semantics. A broad deny rule placed at a lower priority number than a narrower allow rule will block traffic the allow rule was meant to permit, regardless of intent.

Check yourself.

A colleague says "I set up a Service Endpoint for our storage account, so it's now private and unreachable from the internet." What's wrong with this claim, and what would you tell them to check?
Service Endpoints route traffic over the Azure backbone and let you restrict the storage firewall to specific subnets, but the storage account still has a public endpoint and public IP, it is not architecturally unreachable, just firewalled. Anyone bypassing or exploiting a firewall misconfiguration (or an "Allow trusted Microsoft services" exception) could still reach it. To make it genuinely unreachable from the internet, they need a Private Endpoint plus public network access disabled on the storage account.

You create a Private Endpoint for Azure SQL, confirm it exists in the portal with a private IP assigned, but your App Service still can't connect and DNS still resolves to the public IP. What's the most likely missing piece?
The Private DNS zone (privatelink.database.windows.net) either wasn't created, wasn't linked to the VNet the App Service is integrated with, or the Private Endpoint's DNS zone group wasn't configured to auto register the A record. The Private Endpoint working at the network layer doesn't help if nothing is telling DNS to resolve the hostname to that private IP instead of the public one.

Explain, in one sentence each, why VNet Integration and Private Endpoints are not two versions of the same feature.
VNet Integration gives a VNet less compute resource (like App Service) an outbound path into a VNet so it can reach things inside it; a Private Endpoint gives a VNet less PaaS resource (like SQL or Storage) an inbound private IP inside a VNet so things inside it can reach the resource, they solve opposite directions of the same "PaaS lives outside the VNet by default" problem.

Your app is deployed in three Azure regions for resilience, and each region also needs host based routing rules to send traffic to different backend pools within that region. What two networking components do you need, and what does each one own?
Azure Front Door owns the global layer, routing users to the nearest/healthiest region and handling regional failover; a regional Application Gateway (one per region) owns the local layer, host and path based routing to the correct backend pool within that region's deployment, plus WAF inspection if needed. They're typically layered, Front Door in front of each region's Application Gateway, not substitutes for each other.

Why would a Wealth Management client's core banking connectivity to Azure realistically require ExpressRoute rather than a Site to Site VPN, and what's the honest downside of that choice?
ExpressRoute never traverses the public internet, and offers more predictable bandwidth, lower latency, and stronger reliability SLAs, properties that matter for compliance postures where data must stay off the public internet and for latency sensitive core systems. The honest downside is cost and lead time: it requires a physical circuit through a connectivity provider, which is slower to provision and materially more expensive than standing up a VPN Gateway, so it's usually justified for production core system connectivity rather than every environment.

An NSG is attached to both a subnet and the NIC of a VM inside it. A rule on the subnet NSG allows inbound port 443 from the internet, but the connection still fails. What should you check first?
Check the NIC level NSG independently, both are evaluated, and a rule (or the absence of an allow rule, defaulting to deny) at the NIC level can block traffic that the subnet level NSG already permitted. Inbound traffic must pass both layers, not just one.

Terms used.
Virtual Network (VNet), the isolated, address space defined network you create resources inside.
Subnet, a carved out IP range within a VNet used to segment and scope network controls.
Network Security Group (NSG), stateful, priority ordered allow/deny rules attached to subnets or NICs.
Service Endpoint, backbone routing plus subnet based firewall restriction for a PaaS resource that keeps its public IP.
Private Endpoint, a private NIC inside your VNet mapping to a specific PaaS resource instance, built on Private Link.
Azure Private Link, the underlying platform that Private Endpoints are built on.
VNet Integration, routes App Service/Functions outbound traffic through a VNet.
Private DNS zone, a VNet scoped DNS override zone resolving PaaS hostnames to private IPs.
Load Balancer, L4 TCP/UDP traffic distribution, public or internal.
Application Gateway, regional L7 HTTP aware routing with optional WAF.
Azure Front Door, global, edge based L7 routing and failover with optional WAF.
VPN Gateway, encrypted Site to Site tunnel over the public internet to on prem.
ExpressRoute, a private, dedicated circuit to Azure that bypasses the public internet.
VNet Peering, private, non transitive connectivity between two VNets over Microsoft's backbone.

Going deeper.
Previous rung: L03, Compute Menu and How to Choose covers what actually runs inside the subnets you build here.
Next rung: L05, Data and Storage puts Azure SQL and Storage behind the Private Endpoints introduced in this lesson.
L08, Security and Governance in a Regulated Shop builds on this lesson's network isolation posture for Key Vault firewalls and compliance driven landing zones.
For the foundational networking vocabulary (CIDR, routing, DNS resolution mechanics) underneath everything here, see././networking/ index.md and././dns/ index.md.
For the TLS/handshake mechanics behind Application Gateway and Front Door termination, see././tcp tls quic/ index.md.
If you're coming from AWS VPC design and want the full side by side of your existing mental model, the././aws/ index.md guide's networking lessons cover VPCs, Security Groups, and PrivateLink in the terms you already know.


Part 9. Data And Storage.

Data and Storage, Storage Accounts, the Azure SQL Family, and Beyond.
One account holds four different storage services under one roof, one SQL family gives you three different ways to trade control for convenience, and one query language (SQL, mostly) still gets you most of the way through Cosmos DB and Azure Cache for Redis.

Tier: Intermediate
Lesson handle: Given a.NET app that needs blob uploads, a relational database, and a session cache, pick the right storage service for each, wire up Entra based data plane auth instead of connection string secrets, and explain in one sentence why you'd choose SQL Database over Managed Instance over SQL on VM for a given migration.

TL;DR.
A Storage Account is one resource that bundles four distinct data services, Blob, Files, Queue, Table, each with its own API, its own pricing, and its own access model. Provisioning it doesn't commit you to using all four.
Access tiers (Hot/Cool/Cold/Archive) trade storage cost for retrieval cost and latency, pick per blob or per container based on how often the data is read, not how "important" it is.
Redundancy (LRS/ZRS/GRS/GZRS) is a replication decision made at account creation and is expensive to change later, it answers "what disaster survives this data" not "how fast is this data."
Two competing auth models exist for data plane access: SAS tokens (a signed URL granting time boxed, scoped access, a bearer credential, dangerous if leaked) versus Entra ID RBAC (identity based, revocable, auditable, the modern default for anything a.NET app touches).
The Azure SQL family is three products, not one: SQL Database (PaaS, no server concept, fastest to production), SQL Managed Instance (PaaS but near full SQL Server compatibility, the lift and shift target), and SQL Server on Azure VM (full IaaS, you patch everything). Pick based on how much legacy SQL Server surface area you depend on, not on raw performance.
Cosmos DB is Azure's globally distributed, multi model NoSQL database, reach for it when you need multi region active active writes or a document/graph/key value model, not as a default "fast database."
Azure Cache for Redis is a managed Redis instance for session state, output caching, and rate limiting, it is not a database of record.
Azure Data Factory (ADF), Synapse Analytics, and Microsoft Fabric all sit in the "move and analyze data at scale" space; Fabric is where Microsoft's new investment goes, but ADF is still fully supported and commonly what you'll find already running.

Intuition.

Think of a Storage Account as a shipping warehouse with four different loading docks, each built for a different kind of cargo. One dock (Blob) takes shipping containers of arbitrary size and shape, photos, videos, backups, log dumps, and just stores them, unopened, under a name. Another dock (Files) is a fully networked filing cabinet that any machine on the network can mount as a drive letter, because sometimes an old application insists on paths and won't take no for an answer. A third dock (Queue) is a conveyor belt of small work tickets, first in first out, meant to be picked up and processed by a worker. The fourth (Table) is a giant filing system of loosely structured index cards, no rigid schema, just a partition key and a row key telling you which drawer and which card. Same warehouse, same loading dock address (the storage account), completely different cargo handling per dock.

The access tier decision is: how often do you go back to this warehouse shelf? Hot is the shelf by the door, you pay more rent for it but grabbing something is instant and cheap. Cool is the back room, cheaper rent, a small fee every time you actually walk back there. Archive is an off site vault, dirt cheap to store, but retrieving anything means submitting a request and waiting hours. You don't pick the tier based on how important the data is; you pick it based on how often you'll touch it.

Redundancy is a different question entirely: not "how fast can I get this back" but "what disaster can this data survive." LRS keeps three copies in one building. ZRS spreads those copies across different buildings in the same city so a single building fire doesn't lose data. GRS keeps a second full copy in a different region hundreds of miles away, for when the whole city goes dark. This is a decision about blast radius, made once, baked into the account.

The SQL family maps to a familiar apartment hunting spectrum. SQL Database is a fully furnished serviced apartment, you get a database, full stop, no building superintendent role to play, fastest move in, but you can't knock down walls (no cross database queries, no SQL Agent, no linked servers, the deep SQL Server internals). Managed Instance is a condo you own outright inside a building someone else maintains, near total freedom to renovate (SQL Agent, cross DB queries, CLR, linked servers all work), but you're paying for a whole "building" (dedicated resources) even before move in. SQL Server on Azure VM is buying the house outright, total control, but you're now the one calling the roofer when it leaks (OS patching, HA configuration, backup strategy, all yours).

Cosmos DB is the "any shape, any city" warehouse: instead of one warehouse in one city, imagine identical warehouses cloned in every city you operate in, all staying in sync with each other, and each warehouse can store its cargo as documents, graphs, key value pairs, or wide column tables depending on which API you point at it. That global synchronization and model flexibility is the entire value proposition, and the entire cost.

What's actually happening.

Storage Accounts: one resource, four services.

A Storage Account is an ARM resource  that gives you a single globally unique DNS rooted name (, ) and then exposes up to four independent data plane APIs underneath it:
Blob storage, unstructured object storage. Containers (like S3 buckets) hold blobs (objects). Three blob types matter: Block blobs (the default, anything you upload as a whole file, up to very large sizes assembled from blocks), Append blobs (optimized for append only writes, log files), and Page blobs (random read/write access, this is what backs Azure VM disks under the hood).
Azure Files, fully managed SMB/NFS file shares. This is the one with no clean object storage analogue: it's a real network file share you can mount with a drive letter on a Windows VM, or via NFS on Linux. Used for lift and shift of legacy apps that read/write to UNC paths, or for shared config/state across multiple VM instances.
Queue storage, simple, cheap FIFO ish message queuing with at least once delivery, a visibility timeout/lease model (a worker "checks out" a message, and if it doesn't delete it in time, another worker sees it again), and a 7 day max TTL. This is deliberately simpler than Service Bus, no queues within queues, no sessions or dead lettering, and is generally reached for when Azure Functions' Storage Queue trigger is the whole use case.
Table storage, a schemaless NoSQL key value store, addressed by PartitionKey + RowKey. Predates Cosmos DB; still around because it's dramatically cheaper for simple high volume key value workloads that don't need Cosmos's global distribution or secondary indexes. (Cosmos DB actually offers a Table API that is largely wire compatible, letting you "upgrade" without a rewrite.)

You provision the account once, and each service is billed and scaled independently within it, enabling Queue storage costs nothing extra if you never touch it.

Access tiers: Hot, Cool, Cold, Archive.

Tiers apply to Blob storage (at the account level as a default, and overridable per blob or per container). Each tier is a different point on the storage cost vs access cost curve:
Hot, highest storage cost, lowest (near zero) access cost, no retrieval latency. Default for actively read data.
Cool, lower storage cost, a per GB access charge on read, minimum 30 day storage duration (early deletion incurs a penalty). For backups accessed monthly ish.
Cold, cheaper still than Cool, higher access cost, minimum 90 day storage duration. For data touched a few times a year.
Archive, cheapest storage by far, but the blob is offline, you cannot read it directly. Rehydrating it back to Hot/Cool takes hours (standard or high priority rehydration), and there's a minimum 180 day storage duration.

Lifecycle management policies automate tier transitions ("move to Cool after 30 days of no access, Archive after 180") so you don't hand manage this.

Redundancy: LRS, ZRS, GRS, GZRS (and the RA variants).

Redundancy is set at account creation (some options can be changed after, but it's a heavyweight operation with cost and downtime implications, so treat it as a day one decision):
LRS (Locally Redundant Storage), 3 synchronous copies within a single datacenter. Survives disk/node failure, not a datacenter level event.
ZRS (Zone Redundant Storage), 3 synchronous copies across availability zones within one region. Survives a datacenter going dark.
GRS (Geo Redundant Storage), LRS in the primary region, plus an asynchronously replicated copy in a paired secondary region. Survives a regional disaster, with an RPO measured in minutes (async lag).
GZRS (Geo Zone Redundant Storage), ZRS in the primary region plus async geo replication to a secondary region. The strongest option, combining zone and region resilience.
The RA prefix (RA GRS, RA GZRS) adds read access to the secondary region's copy, so your app can read from it directly during a primary region outage rather than waiting on Microsoft to fail over.

SAS tokens vs Entra ID data plane RBAC.

Two fundamentally different ways to authorize a call against blob/queue/table/file data:

Shared Access Signatures (SAS) are cryptographically signed URLs (or signed tokens) granting scoped, time boxed permissions, "read this one blob for the next hour," or "write to this container for the next 24 hours." They come in three flavors: account SAS (scoped to the whole account, multiple services), service SAS (scoped to one blob/container/queue/etc., signed with the account key), and user delegation SAS (signed with an Entra identity's key material instead of the account key, the more auditable variant, since revoking the underlying identity's access invalidates it). The core problem with SAS: it's a bearer token. Whoever holds the URL has the access, full stop, until it expires, there's no way to revoke a plain service SAS early short of rotating the account key (which invalidates every other SAS signed with that key too).

Entra ID RBAC on the data plane is the modern alternative: instead of a signed URL, the calling identity (a user, or more commonly a managed identity, see L02) authenticates to Entra ID, gets a token, and presents that token to the storage API. Azure RBAC roles like Storage Blob Data Reader/Contributor/Owner are assigned to that identity, scoped to the account, container, or even (with newer role based conditions) prefix level. This is revocable instantly (remove the role assignment), auditable (every access ties back to a real identity in the sign in logs), and needs no secret to rotate or leak. The tradeoff: it doesn't work for anonymous/external sharing use cases (a user delegation SAS still fills that gap, e.g., letting a browser upload directly to blob storage without server involvement).

The practical rule for a.NET app: use DefaultAzureCredential and Entra data plane RBAC for anything the app itself does under its own identity; reach for a user delegation SAS only when you need to hand a time boxed capability to something outside your control plane (a browser client, a third party), and never fall back to raw account key SAS or connection strings if you can avoid it, since an account key is an unscoped, unrevokable without rotation master key to the entire account.

The Azure SQL family, in depth.

Azure SQL Database is fully abstracted PaaS: you provision a database, not a server (there's a logical "server" concept purely for connection routing and firewall rules, but no OS, no instance level SQL Agent, no filesystem access). Compute and storage scale independently; it supports both vCore (choose CPU/memory explicitly, plus a serverless compute tier that auto pauses and scales to zero on idle) and DTU purchasing models (bundled compute+storage+IO units, simpler but less granular), vCore is the modern default for new deployments. Best fit: cloud native apps, greenfield builds, anything that doesn't lean on cross database queries, SQL Agent jobs, CLR integration, or linked servers.

Azure SQL Managed Instance is still PaaS (Microsoft patches and manages the underlying instance) but runs as a single tenant, dedicated resource instance with near complete SQL Server surface area compatibility: SQL Agent, cross database queries and transactions, Service Broker, linked servers, CLR, and instance level features that SQL Database can't offer because it has no instance concept. This is the standard target when migrating an existing on prem SQL Server database that leans on those instance level features and a full rewrite isn't in scope, "lift the database, keep the SQL Agent jobs, minimize app code changes." The cost of that compatibility is dedicated (not shared) underlying resources, so the cost floor is higher than SQL Database's cheapest tiers, and provisioning takes longer (a Managed Instance can take hours to spin up versus minutes for a SQL Database).

SQL Server on Azure VM is straight IaaS: you deploy a VM image with SQL Server pre installed, and you own patching, backup strategy, HA/DR configuration (Always On Availability Groups, log shipping, whatever you choose), and licensing (or Azure Hybrid Benefit if you're bringing existing licenses). Reach for this only when you need something neither PaaS tier supports, a specific SQL Server version/edition feature, third party tooling that assumes full OS access, or a truly custom HA topology.

The decision tree in practice: "greenfield app, no legacy SQL Server dependencies" becomes SQL Database. "Migrating an existing SQL Server estate with SQL Agent jobs and cross DB joins, want to get off IaaS" becomes Managed Instance. "Need OS level control or an unsupported PaaS feature" becomes SQL Server on VM.

Cosmos DB.

Cosmos DB is a globally distributed, multi model database service. "Multi model" means one underlying engine exposes multiple wire compatible APIs: Core (SQL) API (documents, queried with a SQL like syntax), MongoDB API, Cassandra API, Gremlin API (graph), and Table API (a drop in upgrade path from Azure Table storage). "Globally distributed" means you can add write regions and reads/writes replicate across them with configurable consistency levels, from Strong (linearizable, but higher latency) down through Bounded Staleness, Session (the common default, a client always sees its own writes), Consistent Prefix, to Eventual (fastest, weakest guarantee). Throughput is provisioned in Request Units (RU/s), an abstracted cost unit representing the resources a given operation consumes, either provisioned per container/database or as serverless (pay per request, no baseline). Reach for Cosmos DB when you genuinely need multi region active active writes, elastic horizontal scale beyond what a relational engine comfortably offers, or a document/graph model that doesn't map cleanly onto rows and columns, not as a default "it's fast so we'll use it for everything" choice, since RU based billing and partition key design decisions punish careless schema modeling.

Azure Cache for Redis.

A managed Redis instance, offered in tiers from Basic (single node, no SLA) through Standard (replicated pair) to Premium/Enterprise (clustering, persistence, VNet injection, geo replication). Used for the classic Redis roles: distributed session state for a horizontally scaled.NET app (so a user's session survives moving between app instances), output/response caching, distributed locking, rate limiting counters, and pub/sub messaging. It is explicitly not a database of record, Redis Basic/Standard has no durable persistence guarantee by default (Premium adds optional RDB/AOF persistence), so anything you can't afford to lose belongs in SQL Database, Cosmos DB, or Blob storage, with Redis as an accelerating layer in front of it. See the caching guide for cache aside, write through, and invalidation patterns that apply directly here.

Where ADF, Synapse, and Fabric sit.

These three answer "how do I move and analyze data at scale," and they overlap rather than cleanly replacing each other:
Azure Data Factory (ADF) is a managed ETL/ELT orchestration service, pipelines of activities (copy data, run a stored procedure, trigger a Databricks notebook) on a schedule or trigger. Still fully supported and commonly what's already running in an existing shop, but receiving minimal new feature investment.
Synapse Analytics bundles data warehousing (dedicated SQL pools), big data Spark pools, and pipeline orchestration (an ADF derived engine) into one workspace, aimed at large scale analytics rather than transactional workloads.
Microsoft Fabric is Microsoft's newer, converged SaaS analytics platform, described by Microsoft as effectively the next evolution of Synapse, unifying Data Factory, Data Engineering, Data Science, Real Time Intelligence, and Power BI on top of a single open storage layer (OneLake). New capabilities (mirroring, copy jobs, enhanced monitoring) are landing in Fabric Data Factory first and are not being backported to classic ADF.

The correct framing for a working engineer: ADF is a point solution you'll likely inherit; Fabric is where new analytics investment goes and what a greenfield analytics platform decision should default toward in 2026; neither is "deprecated," but don't propose net new ADF pipeline architecture in an unfamiliar estate without asking whether Fabric is already the target.

Caption: A typical.NET app's data plane touchpoints, Entra identity for anything the app itself does, SAS reserved for handing capability to something outside the app's control.

The workflow (copy this).

Provisioning a storage account with Entra only data access, no shared keys:

Reading a blob from.NET using the managed identity, no connection string anywhere:

Provisioning Azure SQL Database with Entra only auth and applying a lifecycle policy to age blobs into Cool then Archive:

Connecting.NET to Azure SQL Database via Entra token instead of a password:

Produce the artifact.

Build a small.NET console app (or minimal API endpoint) that, given a client ID:
Reads a client document blob from a container using DefaultAzureCredential and the role (no SAS, no account key anywhere in code or config).
Queries the client's portfolio summary from an Azure SQL Database table using in the connection string.
Checks Azure Cache for Redis for a cached version of that portfolio summary first (cache aside pattern), falling back to SQL and populating the cache on miss.

Provision all three resources with az CLI commands you write yourself (not portal clicks), assign the RBAC roles explicitly, and confirm in the portal's Access Control (IAM) blade that the app's managed identity, and only that identity, holds the roles you assigned. This artifact proves you can wire an app to Azure data services the way a regulated shop actually wants it done: identity based, auditable, no secrets in config.

Pitfalls.
Using account key SAS or the storage account connection string in application code. The tell: a connection string containing sitting in appsettings.json or an environment variable. That key is an unscoped master credential, anyone who gets it has full read/write/delete on every service in the account, forever, until you rotate it (which breaks every other consumer of that key too).
Choosing Archive tier for data you'll need back "eventually" without accounting for rehydration time. The tell: an incident response runbook that assumes "just pull the backup from Blob storage" without noting the backup lives in Archive and rehydration takes hours, a compliance disaster in a regulated shop during an actual incident.
Reaching for Managed Instance by default "to be safe" when the app has no instance level SQL Server dependencies. The tell: a Managed Instance provisioned for a greenfield app, paying for dedicated resources and slower provisioning with zero SQL Agent jobs or cross database queries in sight. Ask "does this app use SQL Agent, linked servers, or cross database transactions?" before defaulting to MI.
Treating Cosmos DB's RU/s billing like a fixed cost SKU. The tell: a container provisioned at a flat RU/s that spikes to throttling (429 responses) under bursty load, or sits mostly idle burning budget, RU consumption is driven by query shape and partition key design, not just data volume, and a badly chosen partition key creates "hot partitions" that throttle even with high overall RU/s provisioned.
Treating Azure Cache for Redis Basic/Standard tier as durable storage. The tell: a data loss incident traced back to a cache eviction or node failover wiping state that had no source of truth elsewhere, Basic/Standard offers no default persistence.
Assuming redundancy tier can be swapped painlessly later. The tell: a "let's start with LRS and upgrade to GRS when we go to prod" plan that discovers converting redundancy tiers on an existing account is a heavyweight, sometimes support ticket requiring operation, not a dropdown flip.
Proposing net new ADF pipeline architecture in a shop that hasn't evaluated Fabric. The tell: a design doc that reaches for ADF as the obvious analytics ingestion tool without a line asking whether Fabric Data Factory is the intended target for new investment, not wrong, but worth surfacing as a decision rather than an assumption.

Common misconception.
"Blob, Files, Queue, and Table are separate products you provision independently, like separate AWS services."

They're not separate resources, they're four data plane APIs exposed by a single Storage Account resource. You provision the account once; which services you actually populate with data is a usage decision, not a provisioning one.
"SAS tokens are the standard way to grant an app access to its own storage account."

SAS is for handing scoped, revocation hostile bearer access to something outside your control plane (a browser, a partner). For your own app's own access, Entra ID data plane RBAC via a managed identity is the current default, it's revocable and auditable in a way SAS fundamentally is not.
"Azure SQL Managed Instance is just 'better' Azure SQL Database, so use it when in doubt."

Managed Instance trades cost and provisioning speed for SQL Server instance level compatibility. If nothing in your app depends on that compatibility, Managed Instance is strictly more expensive and slower to provision for no benefit, SQL Database is the better default, not the lesser one.
"Cosmos DB is just 'the fast NoSQL option', use it whenever performance matters."

Cosmos DB's value is global distribution and multi model flexibility, priced through RU/s and partition key design discipline. A well indexed Azure SQL Database is frequently both cheaper and faster for a single region, relational workload, Cosmos isn't a generic performance upgrade.

Check yourself.

Why can't you simply "convert" a storage account from LRS to GRS the way you'd flip a config flag, and what does that imply for planning?
Redundancy determines how many synchronous/asynchronous copies exist and where, changing it means provisioning new replication targets and copying all existing data across, which is a heavyweight, sometimes support assisted operation, not a live setting. Plan the redundancy tier at account creation based on the actual disaster recovery requirement, not as an afterthought to bolt on later.

An app needs a browser to upload a file directly to Blob storage without the file passing through your server. Should you use Entra RBAC or a SAS token, and why?
A user delegation SAS. The browser isn't running under your app's managed identity, it's an external, unauthenticated to Entra client, so RBAC (which requires an Entra token) doesn't apply. A time boxed, scoped SAS is the correct tool for handing a specific capability to something outside your control plane.

A client is migrating an on prem SQL Server database that runs nightly SQL Agent jobs and does cross database joins against a second local database. Which Azure SQL offering fits, and what would make you reconsider?
SQL Managed Instance, it preserves SQL Agent, cross database queries, and other instance level features with minimal app rework. You'd reconsider only if the migration project also includes rewriting those instance level dependencies away (moving SQL Agent jobs to an external scheduler, refactoring cross database queries), in which case SQL Database becomes viable and cheaper.

Why is storing session state in Azure Cache for Redis Standard tier risky without a separate source of truth?
Standard tier Redis has no default durable persistence, a node failover or restart can lose data that was only ever in memory. Redis should sit in front of a durable store (SQL Database, Cosmos DB) as an accelerator, not serve as the only copy of anything you can't afford to lose.

A teammate proposes building a new analytics ingestion pipeline in classic Azure Data Factory in 2026. What's the one clarifying question worth asking before agreeing?
Whether Microsoft Fabric Data Factory is the intended target for new investment, new capabilities (mirroring, copy jobs, enhanced monitoring) are shipping in Fabric first and not backported to ADF, so a net new build in classic ADF may be starting behind where the platform is headed. It's not wrong to use ADF (it's fully supported), but it's a decision worth surfacing rather than defaulting into.

What's the actual difference between choosing an access tier (Hot/Cool/Archive) and choosing a redundancy level (LRS/ZRS/GRS)?
Access tier is about retrieval frequency and cost, how often you touch the data and how fast you need it back. Redundancy is about disaster blast radius, what physical failure (disk, datacenter, region) the data survives. They're independent axes: you can have Archive+GZRS or Hot+LRS depending on both how often you read the data and how catastrophic losing it would be.

Terms used.
Storage Account, see./dictionary.md
Blob storage / Azure Files / Queue storage / Table storage, see./dictionary.md
Access tier (Hot/Cool/Cold/Archive), see./dictionary.md
Redundancy (LRS/ZRS/GRS/GZRS), see./dictionary.md
Shared Access Signature (SAS), see./dictionary.md
Data plane vs control plane, see./dictionary.md
Azure SQL Database / Managed Instance / SQL Server on VM, see./dictionary.md
Cosmos DB / Request Units (RU/s), see./dictionary.md
Azure Cache for Redis, see./dictionary.md
Azure Data Factory / Synapse Analytics / Microsoft Fabric / OneLake, see./dictionary.md

Going deeper.
Data plane identity depends on managed identities and DefaultAzureCredential covered in L02 entra id and managed identities.md, read that first if RBAC scoping felt unfamiliar here.
Private connectivity to storage accounts and SQL (Private Endpoints instead of public firewall rules) is covered in L04 networking and private connectivity.md.
Provisioning these resources as code (Bicep/Terraform) rather than by hand is covered in L06 iac and deployment.md.
Key Vault patterns for anything that still needs a secret (a legacy connection string you haven't migrated off yet) are covered in L08 security and governance.md.
Composed availability and DR planning across these data services (region pairs, RTO/RPO) is covered in L09 reliability scale and cost.md.
For cache aside and other caching patterns applied against Azure Cache for Redis, see the caching guide.
For query tuning once you're inside Azure SQL Database or Managed Instance, see the query optimization guide and the broader sql server guide.
For ETL/ELT pipeline design patterns that apply regardless of ADF vs Fabric, see data engineering warehousing.
For schema change management against Azure SQL over time, see database migrations schema evolution.
If you're coming from AWS, the nearest map is: Blob storage S3, Azure Files EFS/FSx, Queue storage SQS (simpler), Table storage a lightweight DynamoDB, Cosmos DB DynamoDB global tables (but multi model), Azure Cache for Redis ElastiCache for Redis, Azure SQL Database RDS for SQL Server, ADF Glue/Data Pipeline. See the full aws guide for the reverse direction.


Part 10. Iac And Deployment.

Infrastructure as Code and Deployment.
You describe the resources you want, Azure diffs that description against reality and reconciles the gap, the trick is knowing which authoring layer to write the description in, and which mode governs the diff.

Tier: Intermediate
Lesson handle: Given a resource group with drift (someone hand edited a firewall rule in the portal), run a against your Bicep template, correctly predict what it will report, then choose incremental vs complete deployment mode with a reason for your choice, and wire a GitHub Actions or Azure DevOps pipeline to do the same deploy via Workload Identity Federation, with zero stored secrets.

TL;DR.
Every IaC tool on Azure, ARM JSON, Bicep, Terraform, ultimately talks to the same control plane: Azure Resource Manager (ARM). They are different front ends to the same PUT/PATCH/DELETE API, not different deployment engines.
Bicep is Microsoft's recommended authoring layer for native ARM deployments in 2026, it compiles down to ARM JSON, so anything ARM can do, Bicep can do, with far less noise. Raw ARM JSON is legacy but supported: you'll read it in older repos, you shouldn't hand author new templates in it.
Terraform's AzureRM provider is the right call for multi cloud shops or anywhere already standardized on Terraform, but its provider support for brand new Azure services can lag Bicep by weeks, because Bicep ships from the Azure product teams themselves.
Incremental mode (the default) only touches resources named in the template and leaves everything else in the resource group alone. Complete mode deletes anything in the resource group not declared in the template, it's the mode that actually enforces "the template is the truth."
is a dry run: it computes and prints the diff between your template and live state without changing anything. Always run it before a complete mode deploy, and treat "unexpected delete" in the output as a stop the line signal.
Azure DevOps Pipelines and GitHub Actions solve the same problem (build becomes test becomes deploy) with different vocabularies, Azure DevOps has "service connections" and "environments with approvals" baked in as first class governance objects; GitHub Actions has "environments" too but a thinner secrets/approval story unless you deliberately configure it.
Workload Identity Federation (WIF) lets your pipeline authenticate to Azure using a short lived OIDC token instead of a stored client secret or certificate, this is the current best practice for both platforms and it directly replaces the old "service principal with a secret sitting in a variable group" pattern.
Environments + approvals give you a deployment gate that isn't code, a human (or a check) has to say yes before the pipeline is allowed to touch production, and Azure logs who approved what, when.

Intuition.

Think of ARM as a very literal building inspector who only ever looks at one thing: does the resource group currently match this blueprint? You can hand the inspector the blueprint in three different notations, dense legalese (ARM JSON), a plain English summary written by someone who read the legalese for you (Bicep), or a translated version written by a completely different firm that also knows how to talk to this inspector (Terraform). The inspector doesn't care which notation you used; it reconciles either way.

Now the important part: when you hand over a blueprint, do you tell the inspector "add anything on this blueprint that's missing" (incremental, the polite contractor who leaves your existing spare furniture alone) or "make the room match this blueprint exactly, remove anything that isn't on it" (complete, the strict renovator who will throw out the lamp your coworker plugged in last week because it wasn't in the plans)? Most of the time you want the polite contractor. Occasionally, say, enforcing that a "locked down" subscription never accumulates untracked resources, you want the strict renovator, but you'd better preview what they're about to throw out first. That preview is.

Pipelines are the delivery truck that gets the blueprint to the inspector in the first place. Azure DevOps and GitHub Actions are two different trucking companies with different paperwork, one (Azure DevOps) grew up inside enterprise IT with built in checkpoints and sign off forms (environments/approvals, service connections) baked into the org; the other (GitHub Actions) grew up as a lighter, YAML native tool bolted directly onto your source repo, with governance features you opt into rather than inherit by default. Workload Identity Federation is the modern ID badge system: instead of the driver carrying a physical key that could be stolen or leaked (a client secret), the inspector's front desk trusts a badge that GitHub or Azure DevOps itself vouches for, freshly reissued every time, expiring almost immediately. Nothing sits in a drawer waiting to be stolen.

What's actually happening.

The three authoring layers, and why they converge on one target.

Azure Resource Manager (ARM) is the single control plane API for every resource in Azure, you met this in L01. Every deployment tool, no matter what language it's written in, ends up submitting a JSON payload to an ARM deployment endpoint ( or, for Terraform, direct calls to each resource provider's REST endpoint under the hood). That means the mental model "resources declared, ARM reconciles" is identical across tools, what differs is authoring ergonomics and how each tool tracks what it deployed last time.

ARM JSON templates are the original, native format, a big JSON document with parameters, variables, resources, and outputs sections. They are verbose: a single storage account with a couple of settings can run 40+ lines, string interpolation for resource names requires nested concat/resourceId function calls, and there's no real type checking until deployment time. ARM JSON is not deprecated, templates written years ago still deploy fine, and some legacy pipelines and Azure Quickstart templates are still JSON, but Microsoft does not want you hand authoring new ARM JSON in 2026.

Bicep is a domain specific language that compiles 1:1 down to ARM JSON. It is Microsoft's recommended authoring layer for anything staying inside native ARM tooling. The pitch: same capability as ARM JSON (because it is ARM JSON under the hood, transpiled), radically less syntax, real modules, and, this is the part that matters for a fast moving cloud, Bicep tracks newly GA'd Azure resource types and API versions closer to day one, because it's built and maintained directly by the Azure product teams. A brand new preview feature on a brand new resource type is far more likely to have a working Bicep type definition on launch day than a working Terraform resource block.

A minimal Bicep file, storage account plus an app setting reference, looks like:

Compare that to the equivalent ARM JSON, same resource, but the resources array entry alone runs longer than this entire file, plus a separate top level $schema, contentVersion, and parameters block wrapping it. That size difference compounds fast once you have a real resource group with a dozen interdependent resources.

Terraform with the AzureRM provider is the right tool when the org already has Terraform state, pipelines, and expertise for AWS or GCP and doesn't want a second IaC stack just for Azure, or when multi cloud is a genuine requirement rather than an aspiration. Terraform's model is subtly different from ARM native tools: Terraform keeps its own state file (locally, or, properly, in a remote backend like an Azure Storage blob container with state locking) that records what it believes it deployed last. On, it diffs that state file against both the config and a live read of Azure, then proposes changes. This is a different reconciliation model from Bicep/ARM, which have no separate state file, ARM deployment history is the record, queried live at deploy time. The practical consequence: Terraform state can drift from reality or get corrupted/locked in ways that are a whole troubleshooting subject of their own, whereas Bicep/ARM's model has no separate state artifact to protect. See the standalone terraform guide for the deep dive on state, backends, and workspaces, this lesson only covers the Azure specific angle.

Equivalent Terraform HCL for the same storage account:

Structurally similar to Bicep at this scale, the real difference shows up in provider lag (a service that GA'd last month may not have a Terraform resource yet, or may only expose it via the escape hatch azapi provider) and in the separate state file operational overhead.

Incremental vs complete mode.

When you submit an ARM deployment (via, whether the source was Bicep or JSON), you choose a deployment mode:
Incremental (default): ARM adds or updates any resource declared in the template. Resources that already exist in the resource group but are not mentioned in the template are left completely alone. This is the safe default, it composes well when multiple templates or manual changes coexist in one resource group.
Complete: ARM adds/updates declared resources and deletes anything in the resource group that isn't in the template. This is how you actually enforce "this template is the entire truth about this resource group", useful for tightly governed resource groups where any undeclared resource is itself a policy violation you want auto remediated.

Complete mode is powerful and dangerous in the same breath: if someone manually added a Key Vault to "just test something quickly" in a resource group you deploy in complete mode, the next deployment silently deletes it. This is precisely why exists.: the dry run.

computes the same diff a real deployment would produce, resources to Create, Modify, Delete, Ignore, NoChange, without touching anything. It works with either mode, but it earns its keep most on complete mode deploys, where the blast radius of "oops" is a silent deletion rather than a silent no op.

Output uses color coded symbols ( create, modify, delete, no change) and, critically, will call out property level changes inside a resource that's merely being modified, e.g., it will show you that a NSG rule's sourceAddressPrefix is changing from to Internet, not just that "the NSG will be modified." Reading a diff carefully for unplanned (delete) lines is the single habit that prevents the worst class of IaC incident: an engineer runs a routine template update, doesn't notice someone's manual Key Vault is about to vanish because they only skimmed for "did my change apply," and finds out in the incident channel twenty minutes later.
is the gate between "I think this template is right" and "this template actually ran."

Pipelines: Azure DevOps vs GitHub Actions.

Both are CI/CD orchestrators that run YAML defined jobs on triggers (push, PR, schedule, manual). Azure DevOps Pipelines predates GitHub Actions in the Microsoft ecosystem and is the more enterprise oriented of the two: it ships with service connections (a managed, reusable credential object scoped to a project, referenced by name in pipeline YAML rather than pasted inline) and environments with approvals/checks as native, governed objects with an audit trail, independent of whatever repo the pipeline lives in. GitHub Actions is YAML native and lives directly alongside your code as; it has its own environments concept (protection rules, required reviewers, wait timers, environment scoped secrets) but you configure that governance yourself per repo rather than inheriting an org wide service connection catalog.

Neither platform is being deprecated, this is a genuinely common misconception worth naming precisely because it's wrong. Azure DevOps is actively maintained in 2026 and continues to ship new features (for example, Managed DevOps Pools, which run pipeline agents on Spot VM capacity for a cost saving over always on self hosted agents). Microsoft's actual posture is a dual platform strategy: GitHub is where the AI native and open source investment goes, Azure DevOps stays as the supported enterprise/hybrid workflow backbone, particularly where an org already has deep Azure Boards/Repos/Pipelines investment. What genuinely is changing, narrowly: Azure DevOps Public Projects are retired (existing ones convert to private by 2027), Global Personal Access Tokens are fully decommissioned December 1, 2026, and the Azure DevOps OIDC issuer used in Workload Identity Federation service connections is scheduled to retire July 1, 2027 (a newer issuer replaces it, if you're setting up WIF service connections now, use current guidance, not a two year old tutorial). None of that is "Azure DevOps is going away", it's targeted hygiene, mostly pushing people off long lived secrets and onto federated identity, which is the same direction GitHub Actions is pushing.

A minimal Azure DevOps pipeline that runs a Bicep what if then deploys:

Note the pipeline never sees a client secret, references a service connection object configured once (in project settings), and that service connection is itself backed by Workload Identity Federation, not a stored credential.

The equivalent in GitHub Actions:

The line is the tell that this job is using OIDC/WIF rather than a secret, GitHub mints a short lived, workflow scoped token and Entra ID trusts it because you registered GitHub's OIDC issuer as a federated credential on an app registration ahead of time (no client secret involved anywhere in this file).

Workload Identity Federation, concretely.

The old pattern: create a service principal in Microsoft Entra ID, generate a client secret (or certificate) for it, paste that secret into a pipeline variable group or GitHub encrypted secret, and hope it gets rotated before it leaks or expires. That secret is a standing credential, if it leaks, whoever has it can authenticate as that identity from anywhere, indefinitely, until someone notices and rotates it.

Workload Identity Federation removes the standing secret entirely. Instead, you configure a federated credential on an Entra ID app registration (or on a user assigned managed identity) that says, in effect, "trust OIDC tokens issued by this specific GitHub Actions workflow (repo + branch/environment) or this specific Azure DevOps service connection, with no separate secret required." At runtime, the pipeline's runner requests a short lived OIDC token from its own platform (GitHub's or Azure DevOps's token endpoint), presents that token to Entra ID, and Entra ID exchanges it for a normal Azure access token, because the federated credential configuration already establishes trust for tokens matching that exact subject claim. The token is minted fresh per run and expires in minutes; there is nothing sitting in a vault or variable group to steal.

Setting this up (conceptual steps, az CLI):

Azure DevOps service connections created via the "Workload Identity Federation" auth type do the equivalent wiring for you through the UI, registering Azure DevOps's own OIDC issuer as the trusted subject instead of GitHub's.

Environments and approvals.

An environment in either platform is a named deployment target (dev, staging, production) that a pipeline job deploys "into," and which can carry protection rules independent of the pipeline YAML itself. In Azure DevOps, environments live under Pipelines becomes Environments and support approvals and checks, a named list of approvers who must sign off before a deployment job targeting that environment proceeds, plus checks like business hours restrictions, branch control gates, or invoking an Azure Function to run a custom gate. In GitHub Actions, environments live in repo Settings becomes Environments and support required reviewers, a wait timer, and deployment branch restrictions (e.g., only main can deploy to production), plus environment scoped secrets that are only injected into jobs targeting that specific environment.

The practical value in a regulated shop (this matters directly for a Wealth Management engagement): approvals give you an audit trail that isn't just "the pipeline ran", it's "this named human clicked approve, at this timestamp, for this specific deployment." That's frequently a compliance requirement in its own right, separate from whether the deployment itself succeeded.

The approval gate sits between "pipeline is ready to deploy" and "deployment actually happens", it is a human checkpoint, not a code checkpoint.

The workflow (copy this).
Author infrastructure in Bicep (default choice for Azure only work) under, with parameter files per environment.
Validate syntax and catch obvious errors locally: (compiles to JSON, surfaces type errors).
Run against the target resource group and actually read the diff, look specifically for unexpected (delete) lines if you're in or moving to complete mode.
Choose deployment mode deliberately: incremental for shared/composable resource groups, complete only for resource groups you fully own end to end and want auto remediated against drift.
Set up a federated credential (Workload Identity Federation) on an app registration or user assigned managed identity, scoped to the exact repo/branch or Azure DevOps service connection that will run the deploy, no client secret created.
Assign the minimum RBAC role needed (usually Contributor scoped to the resource group, not the subscription) to that identity.
Wire the pipeline: Azure DevOps service connection (auth type: Workload Identity Federation) or GitHub Actions with and no input.
Define an environment (production, staging) with required approvers, and gate the deploy job behind it so nothing reaches production without a named human sign off.
Run the pipeline: build becomes what if becomes (approval gate) becomes deploy becomes post deploy smoke test.
Re run on a schedule (or before every deploy) even against a stable resource group, it's your drift detector, catching anything anyone changed by hand in the portal.

Produce the artifact.

Build a two file Bicep module (a storage account + an app setting depending on it), commit it to a scratch repo, and:
Deploy it once via.
Manually add an unrelated resource (a second, throwaway storage account) to the same resource group via the portal.
Run against the original template and read the output, confirm it flags the manually added storage account for deletion.
Write a one page note (for your own reference) stating: which mode you'd use for this resource group in a real engagement and why, what the output told you that a plain deploy wouldn't have, and a sketch of the federated credential JSON you'd register for a GitHub Actions workflow deploying this template, scoped to exactly one repo and branch.

This exercise is deliberately small, the goal is to feel the incremental/complete distinction firsthand rather than read about it, because the failure mode (an unplanned delete in a shared resource group) is exactly the kind of thing that's obvious in hindsight and invisible until you've watched catch it once.

Pitfalls.
Running complete mode against a resource group other teams also deploy into. The tell: a deployment that used to be routine now deletes a colleague's resource every time they add something outside your template. Complete mode assumes single owner, single source of truth resource groups, never share one with anyone using a different pipeline or manual changes.
Skipping because "it's just a small change." The tell: an incident retro where someone says "I didn't think that field would touch anything else", property level cascades (e.g., changing a VNet's address space forces subnet recreation) are exactly what surfaces and a diff less deploy doesn't.
Treating a stored service principal secret as "temporary until we get to WIF." The tell: that secret is still in the variable group eighteen months later, because migrating credentials is never anyone's top priority until an audit or a leak forces it. Set up WIF at initial pipeline creation, not as a retrofit.
Scoping the federated credential's RBAC assignment at the subscription instead of the resource group. The tell: a pipeline meant to deploy one app's infrastructure can also touch every other resource group in the subscription, least privilege violation waiting to be discovered by a security review, not by you.
Assuming Terraform's AzureRM provider has day one support for a just announced Azure service. The tell: errors on an unrecognized resource type or argument for something the Azure docs describe as GA, check the provider's release notes/changelog before committing to Terraform for a service you know is brand new; the azapi provider or a temporary Bicep module can bridge the gap.
Confusing environment "approvals" with branch protection rules. The tell: someone assumes requiring PR review on main is equivalent to requiring deployment approval, it isn't; a merged PR can still auto deploy with no human confirming the deployment itself unless the environment's own approval gate is configured separately.
Believing Azure DevOps is being phased out and therefore not worth learning. The tell: skipping Azure DevOps content prep for an interview at a shop that's visibly using Boards/Repos/Pipelines, plenty of enterprise.NET shops, especially regulated ones, run Azure DevOps as their primary CI/CD system in 2026, not GitHub Actions.

Common misconception.
"ARM JSON is deprecated, you should never see it in a real codebase anymore."

Not accurate. ARM JSON is legacy but fully supported: existing templates keep deploying, and Bicep itself compiles to ARM JSON, so it never actually goes away as a wire format, it's the hand authoring of new JSON templates that's discouraged, not the format's existence.
"Incremental mode is 'safe' and complete mode is 'dangerous,' so just always use incremental."

Incremental mode is the safer default, but it also means your template is not actually a complete description of the resource group, anything added outside it silently persists forever, including things that should have been cleaned up. Complete mode, used deliberately on a resource group you fully own, is how you get real configuration drift enforcement; the danger is using it carelessly on a shared resource group, not using it at all.
"Workload Identity Federation is Azure DevOps only, or GitHub Actions only."

Both platforms support WIF against Entra ID, the federated credential concept and the underlying OIDC token exchange are the same on the Entra ID side; only the exact issuer URL and subject claim format differ between the two platforms' token services.
"Azure DevOps is being deprecated in favor of GitHub Actions."

Microsoft's actual posture is dual platform: GitHub gets the newer AI native investment, Azure DevOps remains the supported enterprise/hybrid CI/CD backbone with its own ongoing feature development. Specific narrow items are retiring (Public Projects, Global PATs by Dec 1 2026, the current WIF service connection issuer by July 2027), that is targeted hygiene, not a platform wide sunset.

Check yourself.

You run and the output shows a Key Vault marked for deletion that you didn't expect. What does that tell you, and what's your next move?
It tells you the Key Vault exists in the resource group but is not declared anywhere in your template, either it was created manually/out of band, or it belongs in the template and someone forgot to add it. Next move: stop, do not deploy, and find out which, either add it to the template if it's supposed to be there, or confirm with whoever owns it that it's safe to remove before proceeding.

Why would a shop deliberately choose Terraform's AzureRM provider over Bicep, given Bicep is Microsoft's recommended default?
Because they're multi cloud (Terraform gives one tool and one state model across AWS/GCP/Azure) or because the org has already standardized tooling, pipelines, and expertise around Terraform, the cost of a second, Azure only IaC stack outweighs Bicep's tighter day one coverage of new Azure services.

What specifically does Workload Identity Federation eliminate that a traditional service principal with secret setup requires?
It eliminates the standing, long lived credential (client secret or certificate) that would otherwise sit in a variable group or encrypted secret store. WIF exchanges a short lived, per run OIDC token (minted by GitHub's or Azure DevOps's own token service) for an Azure access token via a pre registered federated credential trust relationship, there is no secret to leak, rotate, or expire unexpectedly.

An Azure DevOps environment has three required approvers configured. A GitHub Actions environment has one required reviewer and a five minute wait timer. What governance property do both share that a merged pull request alone does not provide?
Both gate the actual deployment step itself, independent of code review, someone (or a timed pause) must explicitly clear the deployment to production, separate from and after whatever code review already happened on the PR. A PR merge alone only gates the code, not the deployment action.

Why is running in incremental mode still worth doing, even though incremental mode never deletes anything?
Because incremental mode can still silently modify existing resources in ways you didn't intend, property level changes (like a firewall rule's address range or a SKU downgrade) that ripple into resource recreation or unexpected downtime. surfaces exactly which properties change and whether a resource will be recreated versus updated in place, which a plain deploy log doesn't show you until after the fact.

Your app registration's federated credential is scoped with subject. A developer pushes the same workflow from a feature branch. What happens, and why?
The OIDC token exchange fails, the subject claim in the token from the feature branch run won't match the condition on the federated credential, so Entra ID refuses to issue an Azure access token. This is by design: the federation trust is scoped to exactly the branch (or environment) you configured, so lower trust branches can't silently deploy with production level credentials.

Terms used.
ARM (Azure Resource Manager), the single control plane API every deployment tool ultimately submits to. See./dictionary.md.
Bicep, Microsoft's recommended DSL for authoring ARM deployments; compiles to ARM JSON. See./dictionary.md.
Incremental mode, deployment mode that only adds/updates resources named in the template. See./dictionary.md.
Complete mode, deployment mode that also deletes resources in the resource group not declared in the template. See./dictionary.md.
what if, a dry run diff of a deployment against live state, no changes applied. See./dictionary.md.
Service connection, a reusable, managed credential object in Azure DevOps that pipelines reference by name. See./dictionary.md.
Workload Identity Federation (WIF), OIDC based token exchange that replaces stored client secrets for pipeline to Azure authentication. See./dictionary.md.
Environment (pipeline), a named deployment target that can carry approval/protection rules independent of pipeline YAML. See./dictionary.md.
Federated credential, the trust configuration on an app registration/managed identity that names which external OIDC issuer and subject claim is trusted. See./dictionary.md.

Going deeper.
Previous: L05, Data and Storage, the resources this lesson's templates are usually declaring.
Next: L07, Observability, Azure Monitor, and KQL, once deployed, how you watch what you built.
Also relevant: L02, Entra ID and Managed Identities for the app registration/federated credential mechanics this lesson assumes.
Companion guide././terraform/ index.md for the full Terraform state/backend/workspace deep dive not repeated here.
Companion guide././cicd pipelines/ index.md for pipeline design patterns that generalize beyond Azure specifically.
Companion guide././github actions/ index.md for GitHub Actions mechanics beyond the Azure deploy slice covered here.
Companion guide././environments/ index.md for the broader environments and promotion model this lesson's approval gates plug into.
If AWS is your reference point: this lesson's ARM/Bicep/Terraform triad is roughly analogous to CloudFormation/CDK/Terraform on AWS, same shape (native first party IaC vs a third party multi cloud tool), different names.


Part 11. Observability And Kql.

Observability, Azure Monitor, Application Insights, and KQL.
Azure Monitor is the umbrella; Log Analytics is the queryable warehouse underneath it; Application Insights is the APM lens that populates that warehouse with your app's telemetry, and KQL is the one language you use to ask all of it questions.

Tier: Advanced
Lesson handle: Given a.NET service instrumented with Application Insights, you can write KQL from scratch to find the slowest 5% of requests, correlate a failed request to its downstream dependency call, build an alert on a custom metric with a sane action group, and explain, with numbers, not vibes, why your traces are sampled and what that costs you at debug time.

TL;DR.
Azure Monitor is the platform wide umbrella for metrics, logs, traces, and alerts across every Azure resource, it is not a separate product you "turn on," it's the name for the whole observability plane ARM resources emit into.
Log Analytics is the Kusto backed query/storage engine. A Log Analytics workspace is the actual resource that holds your data, tables, retention, and the KQL query surface all live here.
Application Insights is workspace based, modern App Insights resources store their data inside a Log Analytics workspace, not a standalone silo (the old "classic" model retired February 29, 2024 and is long gone as of 2026). This means AppRequests, AppExceptions, AppDependencies, and friends are just tables in your workspace, joinable with everything else in that workspace.
Metrics, logs, and traces are three different shapes of data with three different cost/fidelity tradeoffs, metrics are cheap pre aggregated numbers, logs are expensive detailed records, distributed traces are logs specifically shaped to reconstruct a request's journey across services.
Sampling exists because 100% trace capture on a busy service is a cost and ingestion volume problem, not a nice to have, adaptive sampling in the SDK throttles itself dynamically; you tune it, you don't disable it and hope.
KQL (Kusto Query Language) is not SQL, it's a pipe forward, verb based language (, ) built for time series and log shapes, and it's the same language across Log Analytics, Application Insights, Microsoft Sentinel, and Azure Data Explorer.
Alerts fire on queries or metric thresholds and hand off to Action Groups, which are the reusable "who/what gets notified" object, decoupling "when to alert" from "who to tell" the same way an SNS topic decouples publishers from subscribers, except action groups also natively fan out to email, SMS, webhook, Azure Function, Logic App, and ITSM connectors in one object.
Distributed tracing across.NET services rides on W3C Trace Context (the traceparent header), Application Insights'.NET SDK and OpenTelemetry both propagate the same standard, so a request that hops through three microservices produces one correlated operation you can reconstruct end to end in the AppRequests/AppDependencies tables.

Intuition.

Picture a hospital. Azure Monitor is the hospital's entire information system, vital sign monitors on every bed, lab results, imaging, nurse call buttons, the works. It's not a machine you can point to; it's "how the hospital knows what's happening."

Metrics are the vital sign monitor at the foot of the bed: heart rate, blood pressure, a number every few seconds, cheap to collect, cheap to store, great for "is this patient trending badly" but useless for "why." A CPU percentage metric graph tells you the server got hot at 2pm; it does not tell you which request caused it.

Logs are the nurse's detailed chart notes, free text, timestamped, rich, but expensive to write and expensive to read back at scale. An exception log entry has a stack trace, a message, custom properties, everything, but it costs storage and ingestion dollars proportional to how much you write.

Traces (specifically distributed traces) are the patient's full visit reconstructed across departments, check in, triage, radiology, the specialist consult, each department stamped the same visit ID on their notes, so afterward you can lay every department's note end to end and see the whole visit, in order, with how long each stop took. That's what a traceparent header does across your three.NET microservices: every hop stamps the same operation ID so Application Insights can glue "the API gateway called the pricing service which called SQL" into one timeline.

Log Analytics is the hospital's central records room, every department's notes end up filed there, in one big searchable archive, and KQL is the request form you fill out to pull records: "give me every chart note from the ICU in the last hour where blood pressure exceeded X, grouped by floor." Application Insights is just the name for "the records room, but specifically for this one hospital wing", it's not a different records room, it's the same room (workspace) with a specific set of forms (tables: AppRequests, AppExceptions, AppDependencies) pre populated by the.NET SDK.

Sampling is the hospital deciding it cannot photograph every single patient interaction in full 4K video, it takes a representative subset and extrapolates, because full capture of everything, always, would drown the archive and bankrupt the hospital. You tune what fraction gets kept, and you keep 100% of the "this patient coded" (failed request) events regardless of the sampling rate, because that's the AI SDK's actual behavior, it prioritizes anomalies.

Alerts + Action Groups are the nurse call system: a rule says "if blood pressure crosses this line, page someone," and the page list itself, who gets paged, by pager or by phone or by overhead announcement, is a separate, reusable roster you attach to any number of rules. You don't rebuild the roster every time you add a new vital sign threshold.

What's actually happening.

The umbrella and its parts, precisely.

Azure Monitor is not a resource you create. It is the name Microsoft gives to the whole telemetry pipeline that every Azure resource, VMs, App Services, SQL databases, Key Vaults, your own app, writes into by default or by configuration. Underneath that umbrella there are, broadly, two storage backends and one visualization/alerting layer riding on top of both:
Azure Monitor Metrics, a separate, lightweight, numeric time series store, purpose built for near real time platform metrics (CPU %, request count, queue depth). Near instant ingestion, short ish default retention, cheap.
Azure Monitor Logs, whose actual storage/query engine is Log Analytics, a Kusto backed workspace that holds structured/semi structured records: activity logs, diagnostic logs, and (critically for you) all of Application Insights' telemetry.
Application Insights is Azure Monitor's Application Performance Monitoring (APM) layer, an SDK plus a thin resource wrapper that ships AppRequests, AppDependencies, AppExceptions, AppTraces, AppPageViews, and AppPerformanceCounters tables into a Log Analytics workspace.

The critical 2026 fact: you cannot create a "classic" (standalone) Application Insights resource anymore, that model was retired February 29, 2024. Every Application Insights resource you provision today is workspace based: at creation time you point it at a Log Analytics workspace (or one is created for you), and its telemetry lands as tables in that workspace. This matters practically because it means you can join your app's AppRequests table against, say, the AzureDiagnostics table from your Azure SQL database in the same workspace, same query, App Insights data was never really "separate," it's Log Analytics with a specific schema and a nicer portal blade on top.

Caption: Azure Monitor is the umbrella label for both stores; Application Insights is the app shaped set of tables inside the Log Analytics workspace.

Metrics vs. logs vs. traces, and why the distinction is load bearing.

These are not three names for the same thing at different verbosity levels, they are architecturally different pipelines with different cost models:
Metrics are numeric, pre aggregated, dimensioned time series. They're cheap because there's no per event payload, a metric point is a timestamp, a value, and a handful of dimension key values. Platform metrics (CPU, memory, HTTP 5xx count) are emitted automatically by every Azure resource at no ingestion cost beyond the resource's own price. You query them fast, over long time ranges, with a simpler query surface (Metrics Explorer, or AzureMetrics in KQL for the subset routed to a workspace).
Logs are structured or semi structured records, one row per event, arbitrary width, arbitrary custom properties. This is where AppExceptions, AppRequests, and your ILogger output (via AppTraces) land. You pay per GB ingested and per GB month retained. This is genuinely expensive at high request volume, which is why sampling exists, it's not a bug you work around, it's the intended cost lever.
Traces (in the distributed tracing sense, not to be confused with the AppTraces table, which is really "log lines from your logger") are logs specifically correlated by an operation ID so a single logical request, as it hops across services, reconstructs into one end to end picture. The mechanism is the W3C Trace Context standard: every hop carries a traceparent HTTP header of the form. Application Insights'.NET SDK (and OpenTelemetry, which App Insights now supports natively as an exporter target) read and rewrite this header automatically via Activity/DiagnosticSource, you don't hand roll correlation IDs unless you're doing something unusual like crossing a non HTTP boundary (a queue message, say) where you have to propagate the header yourself in the message properties.

Sampling, the mechanism, not just the concept.

The Application Insights.NET SDK's default is adaptive sampling: it targets a configurable events per second rate (default around 5/sec per server instance) and dynamically adjusts what fraction of telemetry it keeps to hit that target, using algorithmic sampling that preserves the statistical shape of your traffic, it doesn't just drop random events, it samples correlated telemetry as a unit (an entire request + its exceptions + its dependency calls survive or get dropped together, never split), so a sampled trace is still internally consistent.

Two things every.NET engineer forgets and gets burned by:
Failures are prioritized. The adaptive algorithm is telemetry type aware; exceptions and failed requests are far less likely to be sampled out than successful ones, because the whole point of sampling is to keep signal and drop noise, not to drop things at random.
Sampling is per instance in adaptive mode. If you scale to 20 instances, each one independently targets 5 events/sec, so your effective ingestion is roughly 20 no that, not a global 5/sec cap. If you need a hard global cap regardless of instance count, you use fixed rate sampling instead, which applies a constant percentage you set explicitly (e.g., keep exactly 20% of telemetry) rather than a target rate.

The dial you actually turn, when you turn one, is in appsettings.json or Startup/Program.cs:

or, for fixed rate sampling in code:

The tell you're mis tuned: you can't find a specific failed request in the portal even though your app definitely threw, check whether sampling silently dropped it (rare, given failure prioritization, but possible under extreme load) versus whether it's a query problem (much more common, you filtered on the wrong operation Id or time window).

KQL, the actual language, with real queries.

KQL (Kusto Query Language) is pipe forward: you start with a table, and pipe it through a chain of verbs, each one transforming the tabular result before the next. There is no, instead:

This reads left to right: start with the requests table, keep the last hour, keep only failures, group and count by endpoint name and result code, sort descending. That's the whole mental model, every line either filters, reshapes, or aggregates what came before it.

Some queries you'll actually write in a real.NET service engagement:

Find the slowest 5% of requests in the last 24 hours:

Reconstruct one failed request's full dependency chain (the distributed tracing payoff, this is the query that makes the traceparent propagation concrete):

Because every service on the chain stamped the same operation Id via the propagated traceparent, this single query lays out the gateway call, the pricing service dependency call, the SQL dependency call, and the exception, in chronological order, in one table, without touching three different logging systems by hand.

Find requests correlated with a specific exception type, joined to the request that triggered them:

Custom business metric from TrackMetric / ILogger structured logging:

Dependency call latency by target, to spot which downstream is dragging you down:

The verbs worth having cold: where, summarize (with by for grouping and bin for time bucketing), project (column selection/renaming), extend (add computed columns), join, union, take/limit, and the aggregation functions count, avg, percentile, sum, dcount (distinct count). That vocabulary covers the overwhelming majority of interview and on the job queries.

Alerts and action groups, the decoupling that matters.

An alert rule has three parts: a signal (a metric threshold, or a log query alert, a scheduled KQL query whose result triggers the alert if it returns rows or crosses a threshold), a condition (how often to evaluate, what counts as a breach), and an action, which is where it hands off to an Action Group.

The Action Group is the reusable object: a named bundle of notification channels (email/SMS/push, voice call, webhook, Azure Function, Logic App, ITSM connector, or Event Hub) that any number of alert rules can point at. This is the same decoupling idea as an SNS topic with multiple subscribers, you define "who gets told" once, then wire dozens of alert rules to it, and when the on call rotation changes you edit the action group, not every rule.

A log query alert on the KQL above, in words: "every 5 minutes, run this query over the trailing 15 minutes; if FailCount for any endpoint exceeds 50, fire." You author these via the portal, CLI, or Bicep, for a study guide the important thing to retain is that the query IS the signal, you're not limited to pre built metrics, you can alert on literally anything expressible in KQL, including custom business logic like "more than 10 orders failed payment in the last 10 minutes."

Caption: the same operation Id, carried by the traceparent header, is what lets one KQL query rebuild a multi service request.

The workflow (copy this).
Provision (or confirm) a workspace based Application Insights resource, pointed at a Log Analytics workspace:
Wire the connection string into the.NET app (never the old instrumentation key only pattern, connection strings are current):

Pull the connection string from Key Vault via DefaultAzureCredential in real environments, not appsettings.json in plaintext (see L08 security and governance.md).
Confirm distributed tracing is live across services: check that System.Diagnostics.Activity is propagating (built into HttpClient and ASP.NET Core middleware by default since.NET Core 3+), no code needed for standard HTTP hops; only add manual propagation for non HTTP boundaries like a queue message, where you stash in the message properties and restore it on the consumer side.
Set sampling deliberately, don't leave the default unexamined, decide adaptive vs. fixed rate based on whether you need a predictable percentage (compliance/audit shops often want fixed rate so "we kept exactly 100% of transactions over $10k" is provable) or a predictable cost ceiling (adaptive).
Write the KQL queries you'll actually need before you need them, slowest requests, failed request by endpoint, dependency latency by target, and save them as Log Analytics saved queries or pin them into a Workbook (Azure Monitor's dashboard with parameters tool) so they're one click away during an incident, not re typed from scratch at 2am.
Build alert rules on the queries that matter, pointed at an Action Group you've already staffed correctly:
Verify end to end: trigger a deliberate failure in a non prod environment, confirm it lands in AppExceptions/AppRequests within a couple minutes, confirm the alert fires and the action group notifies, confirm the KQL join across operation Id reconstructs the full chain.

Produce the artifact.

Build a one page Log Analytics Workbook (or a saved query folder if a full workbook feels like overkill for the time you have) titled "Service Health, App Name " containing exactly four tiles, each backed by one of the KQL queries above: (1) failed request count by endpoint over the last 24h, (2) P95 latency trend by hour, (3) top 5 dependency targets by average latency, (4) exception count by exception type. Pin it, and pair it with one working alert rule (on the failure rate query) wired to a real Action Group with your own email. This is the artifact an interviewer or a new team lead can look at and immediately trust you've operated a service in production, not just read about App Insights.

Pitfalls.
Treating Application Insights as "a separate thing from Log Analytics." It isn't, post 2024, it's a schema inside your workspace. The tell: someone insists they need to "export App Insights data into Log Analytics to join it with other logs", no export is needed, it's already there.
Assuming 100% of your telemetry survived sampling, then being confused when a request "vanishes." The tell: you can find the request in your app's own file logs but not in AppRequests. Check the sampling rate and per instance count before assuming a pipeline bug.
Forgetting non HTTP boundaries break trace propagation automatically. HTTP hops get traceparent for free via HttpClient/ASP.NET Core middleware. A queue message, a gRPC call without the right instrumentation, or a fire and forget background job will silently start a new trace unless you manually propagate the context. The tell: your dependency chain query returns a broken chain, a request with no upstream caller that you know had one.
Writing KQL like it's SQL and getting where clause ordering wrong for cost. KQL evaluates top to bottom; filtering with as the first line after the table name is dramatically cheaper than filtering time last, because time range filtering lets Kusto skip whole data shards. The tell: a query that "used to be fast" gets slow as data volume grows, check whether the time filter got buried under other where clauses.
Alerting on raw metric noise instead of a meaningful KQL query. A CPU% 90 alert on an autoscaling group is often just noise, the tell is an action group that pages someone every day for a non event. Prefer alerting on business meaningful log queries (failure rate, queue backlog age) over raw platform metrics when the platform metric alone doesn't predict a real problem.
One Action Group per alert rule instead of a shared roster. The tell: on call rotation changes and someone has to edit fifteen different alert rules instead of one action group. Build the action group first, point every rule at it.
Ignoring retention and cost until the bill arrives. Log Analytics workspaces have a configurable retention period (and an "interactive vs. archive" tiering option for older data), the tell is a workspace quietly retaining verbose debug level AppTraces at full price for 2 years because nobody set an explicit retention policy or a per table retention override.

Common misconception.
"Application Insights is a separate product from Log Analytics, I need to export or copy data between them."

False since the classic to workspace based migration completed in 2024. Modern Application Insights is a Log Analytics workspace with a specific set of pre populated tables and a friendlier portal experience layered on top. There's nothing to export; AppRequests and your VNet's diagnostic logs can be joined in the same query because they're the same store.
"Sampling means I might lose the exception that caused my outage."

Misleading. Adaptive sampling specifically prioritizes keeping failed requests and exceptions together as correlated units, it's tuned to preserve signal, not to drop uniformly at random. The far more common reason you "can't find" a failure is a wrong time window or operation Id in your query, not sampling.
"KQL is basically SQL with different keywords."

Close enough to be dangerous. The pipe forward, verb chained execution model changes how you think about query performance (clause order matters for cost, unlike SQL's declarative optimizer) and the aggregation first mental model ( replaces but composes differently with subsequent pipes). Treating it as "SQL with pipes" gets you 80% of the way and then produces confusing, slow queries at the last 20%.

Check yourself.

Why can't you create a "classic" Application Insights resource today, and what does that imply about querying your app's telemetry alongside other Azure diagnostic logs?
Classic (standalone) Application Insights was retired February 29, 2024. Every App Insights resource is now workspace based, its telemetry tables live directly inside a Log Analytics workspace. This means you can join or union your app's AppRequests/AppExceptions tables with any other data routed into that same workspace (VNet flow logs, SQL diagnostic logs, etc.) in a single KQL query, with no export step.

You scale a service from 2 to 20 instances with adaptive sampling's default target of 5 events/sec. What's your actual approximate ingestion rate, and why?
Roughly 100 events/sec (20 no 5), not 5/sec globally, adaptive sampling targets its rate per instance, independently. If you need a hard global ingestion ceiling regardless of instance count, use fixed rate sampling instead, which applies one constant percentage rather than a per instance target rate.

A request crosses three.NET services over plain HTTP calls, then triggers an async background job via a queue message. Where is distributed tracing likely to break, and why?
At the queue boundary. HTTP hops propagate the W3C traceparent header automatically via HttpClient/ASP.NET Core middleware, no code needed. Queue messages are not HTTP, so unless you manually stash the trace context (e.g., ) into the message properties on the producer side and restore it on the consumer side, the background job starts a brand new, disconnected operation Id.

Why does putting as the first line of a KQL query matter for cost/performance, not just correctness?
KQL executes top to bottom, and Kusto can skip entire data shards outside the time range when the time filter appears early, filtering by time first lets the engine avoid scanning data it will discard anyway. Burying the time filter under other where clauses (or omitting it) forces a much larger scan before any filtering happens, which gets slower and more expensive as data volume grows.

What's the actual relationship between an alert rule and an Action Group, and why is that split useful operationally?
An alert rule defines the signal and condition (a metric threshold or a scheduled KQL query result); the Action Group is a separately defined, reusable bundle of notification channels (email, SMS, webhook, Function, Logic App, etc.) that the rule points to. Because the roster of "who gets told" is decoupled from "when to fire," you can update an on call rotation once, in the action group, and every alert rule that references it picks up the change, instead of editing every rule individually.

Your app throws an exception under load but you can't find it in AppExceptions. What are the two most likely causes, in order of likelihood, before you conclude sampling ate it?
Most likely: a wrong operation Id, wrong time window, or a query bug (e.g., filtering on the wrong exception type or forgetting the correlated request had a different timestamp than the exception). Second: the propagation actually broke (non HTTP boundary, missing instrumentation). Sampling dropping a failure is the least likely explanation, since adaptive sampling specifically prioritizes keeping failed/exception telemetry.

Terms used.
Azure Monitor, see./dictionary.md
Log Analytics workspace, see./dictionary.md
Application Insights (workspace based), see./dictionary.md
KQL (Kusto Query Language), see./dictionary.md
Adaptive sampling / fixed rate sampling, see./dictionary.md
W3C Trace Context / traceparent, see./dictionary.md
Action Group, see./dictionary.md
Log query alert, see./dictionary.md
Workbook (Azure Monitor), see./dictionary.md
operation Id, see./dictionary.md

Going deeper.
Previous: L06 iac and deployment.md, how you'd provision the Log Analytics workspace and Application Insights resource itself as Bicep, rather than by hand with az.
Next: L08 security and governance.md, pulling the Application Insights connection string out of Key Vault correctly instead of hardcoding it, and where audit logging fits alongside application telemetry in a regulated shop.
Also relevant: L09 reliability scale and cost.md, retention tiering and reading a bill by tag, since Log Analytics ingestion/retention is a real cost line, not a footnote.
For the vendor neutral version of everything in this lesson, the OpenTelemetry SDK, the OTLP wire protocol, and how Application Insights fits as one possible exporter destination rather than the only one, see././opentelemetry/ index.md.
For how to turn "what should alert" into a durable practice (burn rate alerting, error budgets, on call design) rather than ad hoc thresholds, see././slos and alerting/ index.md.
For the AWS side mental model this all maps loosely onto (CloudWatch Metrics/Logs, X Ray for distributed tracing, SNS for alert fan out) if you want the one time bridge, see././aws/ index.md, but treat that as a bridge to cross once, not a crutch; Azure's umbrella then workspace shape doesn't split as cleanly as AWS's separate CloudWatch/X Ray services do, which is exactly why the umbrella framing in this lesson matters more here than it would for AWS.


Part 12. Security And Governance.

Security and Governance in a Regulated Shop.
In a Wealth Management shop, the resource model tells you where things live; governance tells you what they're allowed to do, and Key Vault + Defender tell you whether someone already broke the rules.

Tier: Advanced
Lesson handle: Given a subscription, write one Azure Policy definition that denies public network access on a storage account, assign it at a management group, show a non compliant resource getting flagged, and wire a.NET app to pull its connection string from Key Vault via DefaultAzureCredential with zero secrets in appsettings.json.

TL;DR.
Key Vault is where secrets, keys, and certificates live, the win for.NET isn't "a place to store passwords," it's that AddAzureKeyVault plus a managed identity means your app authenticates to the vault with no credential at all in config, code, or environment variables.
Azure Policy doesn't grant or deny access like RBAC, it evaluates resource properties against rules and takes an effect (Deny, Audit, Append, DeployIfNotExists, Modify) at create/update time or on a periodic compliance scan.
Policy is assigned at a scope, management group, subscription, or resource group, and inherits down, the same way RBAC does; assign once at a management group and every subscription under it inherits the rule.
The Cloud Adoption Framework (CAF) is Microsoft's prescriptive lifecycle (Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage) for taking an org into Azure at scale; the landing zone is the "Ready" stage's deliverable, a pre provisioned, pre governed environment workloads land into.
A landing zone is never one thing: there's exactly one platform landing zone per tenant (identity, connectivity, management, the shared substrate) and N application landing zones (one or more per workload) that consume it.
Defender for Cloud is Azure's cloud security posture management (CSPM) plus workload protection layer, it scores your posture (Secure Score), flags misconfigurations, and layers in threat detection (Defender plans) per resource type.
Regulated shops (Wealth Management, in your case) layer network isolation, Private Endpoints, no public network access, VNet restricted Key Vaults, on top of identity and policy, because auditors want to see that a network path to sensitive data doesn't exist, not just that a permission check would have blocked it.
None of this replaces RBAC from L02, Policy and RBAC are orthogonal: RBAC says who can do what, Policy says what shapes of resource are allowed to exist, and both apply simultaneously.

Intuition.

Think of a subscription as a construction site. RBAC is the ID badge system, it decides who's allowed through which gate and what tools they're allowed to sign out. That's a person and action question, and you already know it from L02.

Azure Policy is the building inspector who never sleeps. The inspector doesn't care who you are or whether your badge let you in, the inspector walks the site (continuously, not just once) and checks: is this wall the right thickness? Is this wiring up to code? Are there smoke detectors installed? If a wall doesn't meet code, the inspector can do one of several things depending on how strict the rule is: refuse to let the wall be built at all (Deny), let it be built but write it up on a violation report (Audit), automatically staple a smoke detector onto anything missing one (DeployIfNotExists), or quietly correct a property before the wall goes up (Modify). The inspector's authority is scoped, a city inspector's rules apply to every building in the city (management group), a building inspector's rules apply to just one site (subscription or resource group), and city rules cascade down to every building regardless of what the site foreman wants.

Key Vault is the site's locked safe for the stuff that must never end up on a whiteboard anyone can photograph, the master keys, the alarm codes, the signed contracts. The old, bad way to work is: write the safe combination on a sticky note and tape it to the safe (a connection string in appsettings.json). The Azure native way is: the safe has a biometric lock tied to the building itself, if you're standing inside this specific building (an Azure resource with a managed identity), the safe recognizes you and opens, no combination needed, no combination to leak.

Cloud Adoption Framework and landing zones are the difference between a construction site with a plan and a hundred contractors just showing up and building whatever they want on whatever land is free. CAF is the master plan: figure out why you're building (Strategy), what you're building (Plan), pour the foundation and utilities everyone shares, roads, power, water (the platform landing zone: identity, networking, logging, policy), and only then let individual tenants build their own units on top (each application landing zone), each one wired into the shared utilities instead of running its own generator and well.

Defender for Cloud is the building's ongoing insurance inspector plus its alarm monitoring service combined, it doesn't just check code compliance once, it gives you a running score of how insurable the building is (Secure Score) and it watches for someone actually trying to break in right now (threat detection).

What's actually happening.

Key Vault patterns for.NET.

Azure Key Vault stores three kinds of objects, secrets (arbitrary strings, e.g. connection strings, API keys), keys (cryptographic keys for encrypt/decrypt/sign, can be hardware backed by an HSM), and certificates (X.509 certs, with lifecycle management like auto rotation). Access to a vault has two planes, and this distinction matters as much here as it does everywhere else in Azure:
Management plane, create/delete the vault itself, configure its network rules, set access policies. Controlled by Azure RBAC on the Microsoft.KeyVault resource.
Data plane, read/write the actual secrets/keys/certs inside it. Modern vaults use Azure RBAC for data actions (roles like ) instead of the legacy vault local access policy model, meaning secret access shows up in the same RBAC + Entra ID story you already learned in L02, not a separate permission system living only inside the vault.

The.NET pattern that actually matters day to day:

That one call maps every secret in the vault into IConfiguration as if it had been in appsettings.json all along, a secret named (double dash is Key Vault's stand in for because isn't a legal secret name character) becomes, which is exactly what AddDbContext already expects. Nothing in source control, nothing in an environment variable, nothing in a pipeline secret store, the app just asks configuration for a value and Key Vault silently backs it.

DefaultAzureCredential is the part that makes this work identically on your laptop and in production, and it's worth knowing its actual mechanism rather than treating it as magic: it's a chain of credential providers, tried in order, first one that succeeds wins. Locally that typically means it falls through to your session or Visual Studio's signed in account; in Azure it finds the managed identity attached to the compute resource (App Service, Container App, VM) and gets a token from the platform's local identity endpoint with no interactive login at all. Same code path, different token source, and that's the entire point, the same DefaultAzureCredential call is what you'd also use for Entra token auth against Azure SQL via Microsoft.Data.SqlClient, meaning a connection can skip Key Vault stored SQL passwords entirely and authenticate the app's identity straight to SQL. (There's no clean AWS analogue for the config provider trick specifically, the closest AWS pattern is Secrets Manager + a caching client library, but there's nothing in that world that transparently backfills IConfiguration; the identity half, though, is a direct cousin of an EC2/ECS task IAM role.)

One production nuance worth internalizing: DefaultAzureCredential is convenient because it's dev/prod portable, but its convenience comes from probing, trying environment variables, then managed identity, then Visual Studio, then Azure CLI, in sequence, until one works. In a hardened production app you often pin directly to ManagedIdentityCredential instead, once you know exactly which identity you're running as, it skips the probing chain, which both shaves latency off cold start and removes ambiguity about which credential source actually won.

The other production nuance: a Key Vault can have its own firewall, deny public network access, allow only specific VNets/subnets, or require a Private Endpoint. If you turn that on, your app's outbound path to the vault has to actually be inside (or peered into, or Private Endpoint connected to) the allowed network, or DefaultAzureCredential will authenticate fine and then get a network level connection refusal trying to reach the vault's data plane. This is where L04's Private Endpoint material and this lesson's network isolation material intersect directly. Regulated shops also tend to run one vault per app per environment rather than one shared vault for everything, it shrinks blast radius: a compromised app's managed identity can only ever reach its own vault, not every secret the company owns.

Azure Policy: effects and assignment.

A policy definition is a JSON (or Bicep, which compiles to the same JSON) document with an if condition over resource properties and a then effect. The effects you need to actually know:

A minimal custom policy denying public network access on storage accounts:

Assignment is where scope comes in, and it's the same inheritance model as RBAC from L02: a policy assigned at a management group applies to every subscription and resource group underneath it; you can layer an exemption on a specific narrower scope if one workload has a legitimate reason to be excepted, without weakening the rule everywhere else. Most real shops don't hand author every policy, Microsoft ships built in initiatives (bundles of related policy definitions, formerly called "policy sets") like the Azure Security Benchmark initiative, and regulated industries often assign an initiative wholesale at the management group level rather than picking off individual rules.

Compliance isn't instantaneous, new/changed resources get evaluated at request time for Deny/Append/Modify, but the compliance scan that populates the Policy dashboard for Audit effect rules and catches drift runs on its own cycle (roughly every 24 hours, plus triggerable on demand), so "I assigned the policy and the dashboard still shows non compliant resources from an hour ago" is expected, not broken.

Policy and RBAC assigned at B inherit down through every box below it, assign once, govern everywhere under it.

Cloud Adoption Framework and landing zones.

CAF's seven stages are a lifecycle, not a one time project plan: Strategy (why are we moving to the cloud, cost, agility, exit a datacenter), Plan (what's the actual roadmap, skills, timeline), Ready (build the environment, this is where landing zones live), Adopt (migrate or build workloads into it), Govern (policy, cost, and compliance guardrails), Secure (the security baseline layered across everything), Manage (ongoing operations). It's iterative, not waterfall, you don't leave "Govern" behind once you reach "Manage."

The landing zone is the concrete output of the "Ready" stage, and its structure is the part most people get vague about: it is not a single environment. It's a platform landing zone, typically exactly one per Entra tenant, holding the shared, foundational subscriptions and resources every workload depends on: a management and monitoring subscription (Log Analytics, Azure Monitor), an identity subscription (Entra ID configuration, PIM), a connectivity subscription (hub VNet, ExpressRoute/VPN gateways, Azure Firewall, DNS). Then, per workload, one or more application landing zones, subscriptions provisioned with a pre approved policy set already attached, a spoke VNet already peered to the hub, and RBAC already assigned, so an application team drops their app into a landing zone that's already compliant on day one rather than bolting compliance on after the fact.

One shared platform landing zone; every workload's application landing zone peers into it instead of reinventing identity, connectivity, and logging.

Practically, when you join a shop that's already past this stage (which is the far more common situation for a contractor than greenfield building one), your job isn't designing the platform landing zone, it's understanding that the subscription you've been dropped into is an application landing zone, that its policies and network topology were handed to you, not chosen by you, and that fighting them (asking for public network access "just for now," requesting Owner instead of Contributor) is exactly the kind of request that gets escalated in a regulated environment.

Defender for Cloud.

Defender for Cloud operates at two layers, and conflating them is the most common mix up:
Cloud Security Posture Management (CSPM), free, always on for every subscription. Continuously assesses resource configuration against a security baseline (the Microsoft Cloud Security Benchmark) and rolls it into a single Secure Score, a percentage that quantifies "how many of the recommended hardening controls are actually in place." Recommendations are concrete and actionable ("enable MFA for these accounts," "this storage account allows public blob access") rather than abstract.
Defender plans (workload protection), paid, opt in per resource type: Defender for Servers, Defender for Storage, Defender for SQL, Defender for App Service, Defender for Containers, and others. These add active threat detection, e.g., Defender for Storage flags anomalous access patterns or malware uploaded into blob storage; Defender for SQL flags SQL injection attempts and anomalous query patterns.

A regulated shop's actual workflow is: Secure Score drives a continuous hardening backlog (assigned to teams as tickets, often literally gated by policy, see above), while the paid Defender plans on the sensitive resource types (SQL holding account data, Storage holding statements/documents) provide the "someone is attacking this right now" alerting that feeds an incident response process. Recommendations frequently are policy assignments under the hood, Defender for Cloud's recommendations and Azure Policy share the same evaluation engine, so "fix this Secure Score item" and "this resource violates an assigned policy" are often the same underlying signal viewed from two dashboards.

Network isolation as the last mile.

Everything above, RBAC, Policy, Key Vault, Defender, can be perfectly correct and a regulated auditor will still ask one more question: is there a network path to this data from outside the boundary we approved? This is why L04's material (Private Endpoints, service endpoints, NSGs) reappears here as a governance concern, not just a connectivity concern. The pattern a Wealth Management shop actually enforces:
Storage accounts, Key Vaults, and Azure SQL instances holding sensitive data have publicNetworkAccess set to Disabled and are reachable only via Private Endpoint from inside the VNet.
That "no public network access" rule is enforced by an Azure Policy with a Deny effect (the JSON example above), not by a wiki page telling engineers to remember to turn it off.
Defender for Cloud's recommendations surface any resource where this drifted (someone flipped it back on for a debugging session and forgot).
Diagnostic logs from all of the above flow into the Log Analytics workspace from L07, so "who accessed this Key Vault, when, and from where" is a KQL query away, not a support ticket.

The auditor's mental model is closer to "assume every permission check will eventually be misconfigured, the network boundary is the control that still holds when it is." That's the actual reason network isolation outranks "we have RBAC" in a compliance conversation, and it's worth being able to say out loud in an interview.

The workflow (copy this).
Identify what needs isolating. List every resource holding sensitive data or secrets (SQL databases, storage accounts, Key Vaults) in the workload.
Turn off public network access and stand up Private Endpoints for each (from L04):
Write and assign the Deny policy enforcing that setting at the management group scope so it can never silently drift back on:
Create a per app, per environment Key Vault and lock its network rules to the app's VNet/Private Endpoint:
Grant the app's managed identity data plane access (RBAC role, not a legacy access policy):
Wire the app to the vault with AddAzureKeyVault + DefaultAzureCredential in Program.cs, no connection strings in appsettings.json or pipeline variables.
Enable the relevant Defender plans on the resource types you isolated (Defender for Storage, Defender for SQL) and check Secure Score for anything still flagged.
Confirm compliance end to end: trigger an on demand policy compliance scan, check the resource shows Compliant, and confirm the app still resolves its secrets correctly (proving the network rule didn't also block your own app).

Produce the artifact.

Build a one page governance map for a single fictional workload (pick something concrete, "trading platform api"): draw the management group becomes subscription becomes resource group chain it sits in, list the two or three policies assigned above it and what effect each uses, list every secret its Key Vault holds and which managed identity can read them, and mark which resources have public network access disabled with a Private Endpoint. This is the artifact a solutions architect actually hands to an auditor, and building even a fictional one forces you to notice the gaps (a policy with no assignment scope, a Key Vault with no network rule) that are exactly what interviewers probe for.

Pitfalls.
Treating Key Vault access policies and RBAC as the same thing. Legacy vaults use a vault local access policy model; modern vaults use Azure RBAC for data actions. If you assign an RBAC role and access still fails, check whether the vault is still on the legacy model ( and look at properties.enableRbacAuthorization), the two models don't reinforce each other, they're mutually exclusive per vault.
Assigning a Deny effect policy at too broad a scope without testing in Audit mode first. A Deny policy assigned at a management group can break every subscription under it instantly if the condition is subtly wrong (e.g., a field reference that doesn't exist on the resource type you thought it would match against every resource type). Roll out as Audit, review the compliance report, then flip to Deny.
Forgetting that a Key Vault firewall also blocks the Azure portal and CI/CD pipelines, not just the app. If you lock a vault to a VNet, your deployment pipeline's agent needs network access too (a self hosted agent inside the VNet, or a documented allow listed IP/service tag), or "the app can't reach its secrets" becomes "nobody can update the vault either."
Assuming DefaultAzureCredential "just works" without checking which credential in the chain actually won. It's a chain, not a single mechanism, a stale Azure CLI login locally, or a missing role assignment on the managed identity in production, both surface as the same generic auth failure. Log which credential type succeeded (it's inspectable) before assuming the whole approach is broken.
Confusing Secure Score improvement with actual risk reduction. Score is a good backlog prioritization tool, not a compliance certificate, a shop can have a high score and still have one uncovered sensitive resource that matters more than the ten low severity items driving the score up.
Building a platform landing zone from scratch when you're actually joining an established one. The overwhelmingly more common contractor situation is inheriting an application landing zone someone else built; spend your first week understanding its constraints (which policies are assigned above you, what your RBAC scope actually is) rather than assuming you have platform level authority you don't have.
Treating policy scans as instantaneous. A resource created five minutes ago that violates an Audit effect policy may not show as non compliant yet, the periodic scan cadence (roughly daily) means the dashboard lags reality; don't read "not flagged yet" as "compliant."

Common misconception.
"RBAC already controls who can touch this resource, so we don't need Azure Policy too." RBAC controls who can act; Policy controls what shapes of resource are allowed to exist regardless of who created them. A user with full Contributor rights can still be blocked by a Deny policy from creating a publicly accessible storage account, the two systems check completely different things and both apply at once.
"Azure AD is what handles Key Vault access." There's no "Azure AD" anymore, it's Microsoft Entra ID (rebranded 2023), and more specifically, modern Key Vault data plane access is Azure RBAC roles evaluated against Entra ID identities, not a separate vault local permission system, unless the vault is still on the legacy access policy model.
"A landing zone is just a subscription with some resources in it." A landing zone is a governed environment, pre attached policy, pre established network connectivity to the hub, pre assigned RBAC, not merely a container. An empty subscription with no policy attached and no VNet peering is not a landing zone, it's just a subscription.
"Defender for Cloud is a firewall or an antivirus product." It's a posture management and threat detection layer that assesses configuration and monitors for anomalies across resources you already have, it doesn't sit inline blocking traffic the way a network firewall or an NSG does.

Check yourself.

Your app's managed identity has the "Key Vault Secrets User" RBAC role, but AddAzureKeyVault still throws an auth error in production. What's the first thing to check that a role assignment alone won't fix?
Whether the vault has network rules (a firewall) restricting access to specific VNets/Private Endpoints, a correct RBAC role grants permission, but if the app's network path to the vault's data plane is blocked, the request never gets far enough to be authorized. Also worth checking: whether the vault is still on the legacy access policy model instead of RBAC authorization, in which case the RBAC role assignment does nothing.

You assign a policy with a Deny effect at a management group. A resource created yesterday, before the assignment, still violates the rule. Will it get deleted or blocked retroactively?
No, Deny only blocks new create/update requests going forward. Existing non compliant resources are surfaced by the periodic compliance scan as Audit style findings, not removed; if you want existing resources actually fixed, you need a Modify or DeployIfNotExists effect with a remediation task, not Deny.

What's the actual difference between a platform landing zone and an application landing zone, and how many of each does a typical enterprise tenant have?
The platform landing zone is the shared foundation, identity, connectivity (hub VNet, gateways), and management (logging, policy), and there's typically exactly one per Entra tenant. Application landing zones are per workload environments (one or more per workload) that consume the platform landing zone's shared services rather than each standing up their own identity/networking/logging from scratch.

Your Secure Score is 92% but an auditor still flags a finding. How is that possible?
Secure Score is a prioritization aggregate across many weighted recommendations, not a pass/fail compliance certificate, a single uncovered but high impact gap (e.g., one sensitive database still reachable over a public endpoint) can coexist with a high overall score built from many other, lower stakes items being resolved.

Why would a production.NET app deliberately switch from DefaultAzureCredential to ManagedIdentityCredential directly?
DefaultAzureCredential works by probing multiple credential sources in sequence until one succeeds, which is convenient for dev/prod parity but adds latency and ambiguity about which source actually authenticated. Once you know the app always runs under a specific managed identity in production, pinning to ManagedIdentityCredential skips the probing chain for a faster, more deterministic startup.

Name one concrete reason a regulated shop enforces "no public network access" via a Deny policy rather than relying only on RBAC to restrict who can access a resource.
RBAC assumes every permission check is correctly configured and will hold; a Deny policy on network access removes the network path itself, so even a misconfigured or overly broad RBAC assignment can't be exploited over the public internet, the auditor's concern is defense against permission check failure, not just permission check design.

Terms used.
Key Vault, see./dictionary.md
Managed identity (system assigned / user assigned), see./dictionary.md
DefaultAzureCredential, see./dictionary.md
Azure Policy (definition, assignment, effect), see./dictionary.md
Management group, see./dictionary.md
Cloud Adoption Framework (CAF), see./dictionary.md
Landing zone (platform / application), see./dictionary.md
Defender for Cloud, see./dictionary.md
Secure Score, see./dictionary.md
Private Endpoint, see./dictionary.md
Microsoft Entra ID, see./dictionary.md

Going deeper.
Identity foundations for everything in this lesson./L02 entra id and managed identities.md, RBAC scope inheritance and managed identities are the prerequisite for both Key Vault data plane access and understanding why Policy is a separate system from RBAC.
Network isolation mechanics referenced throughout (Private Endpoints, NSGs, VNet integration)./L04 networking and private connectivity.md.
The logging/monitoring backbone that Defender for Cloud and policy compliance both feed into./L07 observability and kql.md.
Where landing zone topology and subscription design get applied as an architectural judgment call rather than a checklist./L10 architect judgment.md.
Bicep/Terraform authoring of the policy definitions and Key Vault resources shown here./L06 iac and deployment.md.
For the general practice of not putting secrets in code/config across any stack, not just Azure././secrets management/ index.md.
For the broader discipline of modeling attackers and trust boundaries that network isolation is answering././threat modeling/ index.md.
For how this governance layer factors into cost visibility (tags, policy enforced tagging feeding a FinOps view)././cloud cost finops/ index.md.


Part 13. Reliability Scale And Cost.

Reliability, Scale, and Cost.
Every architecture diagram promises "highly available", this lesson is where you learn to do the arithmetic that proves or disproves it, and the same rigor for the bill.

Tier: Expert
Lesson handle: Given an architecture diagram, compute its composed SLA, name the DR pattern its topology actually implements (not the one it claims), and read one line item on an Azure bill to identify which resource, tag, and pricing model produced it.

TL;DR.
SLAs multiply down a dependency chain, a request touching five 99.9% dependencies is not 99.9% available, it's the product of all five, and every additional hop makes the ceiling lower, not higher.
Availability zones (AZs) protect against a datacenter failure inside one region; region pairs protect against losing an entire region. They solve different failure domains and most services need you to opt into both explicitly.
RTO (how long you're down) and RPO (how much data you lose) are business decisions dressed up as engineering ones, the architecture only exists to hit numbers someone else picked.
Azure's DR posture comes in named tiers, locally redundant, zone redundant, geo redundant, geo zone redundant storage (LRS/ZRS/GRS/GZRS), and picking one is a cost/RPO tradeoff, not a checkbox.
Autoscale rules are reactive by default (scale on a metric threshold after the fact) unless you layer on scheduled or predictive rules, naive threshold autoscale under provisions during fast ramps.
Azure's discount levers, Reservations, Savings Plans, Spot VMs, and Azure Hybrid Benefit, trade different things (commitment length, workload flexibility, interruptibility, existing licenses) for discount depth; they are not interchangeable.
Reading a bill starts with tags, not resource names, a well tagged estate lets you answer "what did the Wealth Management reporting service cost last month" in one Cost Management query; a poorly tagged one never will.
The expert tier failure mode isn't ignorance of any one of these, it's presenting a single region, single zone deployment with an SLA claim nobody actually computed.

Intuition.

Picture a relay race where each runner has a 99.9% chance of not tripping. One runner, you're basically fine, 99.9% you finish clean. Now put five runners in the relay, each independently might trip, and suddenly your overall "team finishes clean" probability isn't 99.9% anymore, it's 0.999 raised to the fifth power, which is about 99.5%. Add a sixth and seventh runner (an API Management gateway, a Service Bus queue, a downstream partner API) and you're down further. Nobody lied about any single runner's reliability, the team's number was never the same number as any individual's, and it only ever goes down as the relay gets longer. That's every "our platform is 99.9% available" claim you'll ever review: it's true of one hop and almost certainly false of the whole request path, and your job is to do the multiplication before someone else does it for you in a postmortem.

Availability zones and region pairs are two different insurance policies against two different disasters. A zone is "the building next door has its own power and cooling, so if this building loses power, the building next door doesn't." A region pair is "if the entire city floods, there's a sibling city on a different part of the power grid and a different fault line that has your data too." You buy zone redundancy assuming buildings fail; you buy geo redundancy assuming regions fail. Most outages are zone scale (a rack, a datacenter); true region loss events are rarer and slower to recover from, which is exactly why RTO/RPO conversations exist: they're the honest admission of "if the rare bad thing happens, how long are we down and how much do we lose," priced out in dollars of redundancy against dollars of downtime.

What's actually happening.

Composed SLA math.

Azure publishes an SLA per service (a percentage uptime commitment with a service credit remedy if missed, not a guarantee, a contractual refund trigger). When a request path depends on N services in series, the composed availability is the product of each service's SLA, because all of them must be up simultaneously for the request to succeed:

Example: App Service (99.95%) becomes Azure SQL Database (99.99%) becomes Key Vault (99.99%) becomes a downstream partner API with no published SLA (treat as unknown/lower). Multiply the three you can quantify: 0.9995 no 0.9999 no 0.9999 ≈ 0.9993, or about 99.93%, already below any one link, and that's before adding the partner API whose real number is probably worse. Multiple independent, redundant paths compose the other direction: two zone redundant instances behind a load balancer, each 99.9% available, fail together only if both fail simultaneously, so composed availability for that parallel pair is roughly ≈ 99.9999%, parallelism is how you claw availability back after serial dependencies eroded it.

The practical skill isn't memorizing per service SLA numbers (they change, and are qualitative for this lesson's purposes), it's recognizing the shape: every serial hop is a tax on availability, every redundant parallel path is a rebate, and a real architecture usually has both, so the composed number requires walking the actual request path, not reading the marketing page for any single resource.

Availability zones vs region pairs.

Availability Zones: physically separate locations within a region, each with independent power, cooling, and networking, connected by low latency private fiber. Not every region has zones (check per region before promising zone redundancy). Enabling zone redundancy on a resource (zone redundant Storage, a zone redundant App Service Premium plan, VMSS with zones spread across instances) means a single datacenter failure doesn't take the resource down, traffic shifts to the surviving zones, usually with no application level intervention. This is your datacenter loss insurance, and it's the default expectation for any production Wealth Management workload today; treat single zone deployment as something you'd have to justify, not the default.

Region pairs: Azure regions are matched into pairs (e.g., East US and West US, or two regions within the same geography for data residency reasons) with engineering commitments around staggered planned maintenance and prioritized recovery order if a broad scale outage hits one region of the pair. This is your region loss insurance. It requires you to explicitly replicate data and deploy compute into the paired region, Azure does not do this for you by default for most PaaS services. Geo redundant storage replicates data asynchronously to the pair; geo redundant compute (a second App Service, a secondary Azure SQL replica) is something you provision and, in an active passive design, something you fail over to manually or via Traffic Manager / Front End health probes.

The two are not substitutes. Zone redundancy inside one region does nothing if that whole region goes dark. Region pair redundancy without zone redundancy inside each region leaves you exposed to the far more common single datacenter failure. A defensible production design layers both: zone redundant inside the primary region, geo replicated to the paired region for the rare regional event.

DR patterns and RTO/RPO.

RTO (Recovery Time Objective): maximum acceptable time between an outage starting and service being restored. RPO (Recovery Point Objective): maximum acceptable data loss, measured in time (how far back does the last durable copy go). These numbers come from the business, "trading desk reporting can be down 4 hours and lose 15 minutes of data" is a conversation with product/compliance, not an architecture decision, and the architecture exists purely to hit them at the lowest cost that satisfies the requirement. A common interview trap is architects who reach for the fanciest DR pattern without ever being told the actual RTO/RPO target; that's solving a problem nobody stated.

Azure DR patterns, cheapest/slowest to most expensive/fastest:
Backup and restore, periodic backups (Azure Backup, database point in time restore) with no standing secondary infrastructure. Cheapest, but RTO is "however long it takes to provision infrastructure and restore," often hours; RPO is the backup interval, often ≥15 minutes to hours.
Cold/warm standby (pilot light), minimal secondary region infrastructure kept provisioned but scaled down or stopped (a small VM, a paused database), scaled up on failover. Faster RTO than pure backup/restore, still requires an activation step.
Active passive with async replication, full secondary region provisioned and running, data replicated asynchronously (geo redundant storage, Azure SQL geo replication, Cosmos DB with a secondary write region disabled). Failover is a promotion of the secondary, typically minutes; RPO is bounded by replication lag, not the backup interval, so it's much tighter, but async means some in flight data can still be lost.
Active active (multi region), both regions serving live traffic, data replicated near synchronously or via a globally distributed data store (Cosmos DB multi region writes). Lowest RTO (often seconds, via traffic rerouting) and lowest RPO, at the highest cost and highest architectural complexity, conflict resolution, data consistency across regions, and doubled operational surface all become real problems you now own.

Storage redundancy tiers map directly onto this ladder and are worth knowing by name because they show up on every architecture review and every bill: LRS (locally redundant storage, three copies within one datacenter, cheapest, no zone or region protection), ZRS (zone redundant, three copies across availability zones in one region), GRS (geo redundant, LRS in the primary region plus async replicated copies in the paired region), GZRS (geo zone redundant, ZRS in the primary plus geo replication to the pair, the strongest and most expensive combination). Read access variants (RA GRS, RA GZRS) additionally let you read from the secondary region without a failover, which is a separate decision from whether you can write there.

Zones absorb a datacenter failure; region pair replication absorbs a regional failure, they compose, they don't substitute.

Autoscale rules.

Azure Monitor autoscale (applied to VM Scale Sets, App Service plans, and other scalable resources) fires on rule sets you define: a metric (CPU%, memory, queue length, HTTP queue length, or a custom Application Insights metric), a threshold, an aggregation window, and a scale action (add/remove N instances, or scale to an exact count). The default posture is reactive: the metric has to cross the threshold and stay there for the evaluation window before a scale out action fires, and then the new instance has to actually boot and warm up (which for a.NET app with JIT and DI container startup work is not instantaneous). This creates a lag between "load actually increased" and "capacity actually increased", during that lag, existing instances eat the overflow, which is exactly when users see slow responses or errors.

Three refinements matter in a real engagement:
Scheduled/recurring rules, a separate profile for known predictable load (market open, month end reporting batch, overnight settlement jobs) that pre scales capacity on a calendar schedule instead of waiting for the metric to cross a threshold. This is the single highest leverage fix for "the autoscaler was too slow" complaints in finance workloads, because financial load is often calendar predictable.
Scale in caution, scale in (removing instances) should have a longer cooldown and more conservative threshold than scale out, or you get "flapping": scale out under load, load briefly dips, scale in, load returns immediately, scale out again, thrashing that costs more in instance boot overhead than it saves.
Predictive autoscale (available on VM Scale Sets) uses historical patterns to pre scale ahead of anticipated load rather than only reacting to current metrics, useful when load is predictable but not on a fixed calendar schedule.

Cost discount levers.

Azure gives you four distinct ways to pay less than pay as you go for compute, and they trade different things away:
Reservations (Reserved Instances), commit to a specific VM size/family (or database tier, etc.) in a specific region for 1 or 3 years, paid up front or monthly, in exchange for a substantial discount. Inflexible on instance type/region but flexible in the sense that reservation exchanges and instance size flexibility within a series are supported. Best for steady state, predictable baseline load you know you'll run for the commitment term.
Savings Plans, commit to a specific hourly spend amount (not a specific VM size or region) for 1 or 3 years; the discount applies automatically to whatever eligible compute you run, up to that committed spend, across VM families and regions. Trades some discount depth (usually less than a matched Reservation) for far more flexibility, the right choice when you know your steady state dollar spend but not the exact shape of the infrastructure that will produce it.
Spot VMs, bid for Azure's unused compute capacity at a steep discount, with the explicit tradeoff that Azure can evict your instance with short notice when it needs the capacity back for pay as you go customers. Only appropriate for interruptible workloads: batch processing, CI/CD build agents, dev/test, stateless horizontally scaled workers that tolerate a node disappearing. Never for anything stateful or latency sensitive to interruption, and never for anything with an SLA commitment riding on it.
Azure Hybrid Benefit, if you already own on prem Windows Server or SQL Server licenses with Software Assurance (or qualifying subscriptions), apply them to Azure VMs or Azure SQL to avoid paying for the OS/SQL license again inside the Azure meter, you still pay for the underlying compute, you just stop double paying for the license. This is a licensing reuse lever, not a compute commitment lever, and it stacks with Reservations/Savings Plans (the license discount and the compute commitment discount are separate axes).

None of these substitute for right sizing. A Reservation on an oversized VM just locks in waste at a discount, the correct order of operations in a real cost engagement is: right size first, then commit.

Reading a bill by tag.

Azure Cost Management + Billing is where actual spend surfaces, and the entire practice of making it legible depends on tags applied consistently at resource, resource group, or subscription level (Cost Analysis can filter and group by tag). A tagging scheme that includes at minimum CostCenter/BusinessUnit, Environment (prod/staging/dev), and Application/Workload lets you pivot the bill by "what did the Wealth Management client reporting workload cost in production last month", without a tag, that answer requires manually cross referencing resource names against a mental map that only lives in one person's head.

Two nuances that separate someone who's used the portal from someone who's read a real bill:
Not everything is taggable, and not every taggable resource inherits tags from its resource group automatically, tag policy (via Azure Policy, see the security/governance lesson) is how you enforce the scheme rather than hoping people remember.
Shared resources break clean attribution, a single App Service Plan hosting five apps, or one Azure SQL server hosting many databases for different teams, shows up as one cost line that Cost Analysis can't split by tag if the tag lives on the parent resource, not the workload specific child. This is a real, recurring finding in cost reviews: shared infrastructure is cheaper to run and harder to attribute, and the tradeoff has to be made consciously, not discovered during an audit.

Budgets and alerts (Cost Management becomes Budgets) let you set a spend threshold per scope (subscription, resource group, or a tag filtered scope) and fire an action group alert (see the observability lesson) before the bill surprises anyone, this is the FinOps equivalent of the alerting discipline you'd apply to error rates.

The workflow (copy this).
Draw the real request path, not the marketing diagram, every hop a production request actually makes, including third party APIs, and note each hop's published SLA (or mark it unverified if none exists).
Multiply the SLAs for the serial portion; for any redundant parallel portion, compute the complement of both failing math instead. This gives you the honest composed availability.
State the failure domain you're actually protecting against for each redundancy decision, "this protects against a datacenter loss" (zone redundancy) vs "this protects against a regional loss" (geo replication), and confirm both are in place if the business needs both.
Get RTO/RPO numbers from the business owner, not from the architecture, ask "how long can this be down" and "how much data can we lose" before picking a DR pattern.
Pick the cheapest DR pattern (backup/restore becomes pilot light becomes active passive becomes active active) that satisfies the stated RTO/RPO, don't default to active active because it's impressive.
Check redundancy tier on data services against that RTO/RPO, LRS/ZRS/GRS/GZRS for Storage, similarly named tiers for SQL/Cosmos, and confirm it matches, not just "whatever the default was."
Review autoscale rules for reactive only gaps, if load has a known calendar pattern (open of business, month end), add a scheduled profile; check scale in cooldown isn't causing flapping.
Right size before committing, verify current VM/tier sizing is correct before layering Reservations or Savings Plans on top of it.
Match the discount lever to the workload's flexibility: steady state known shape becomes Reservation; steady state unknown shape becomes Savings Plan; interruptible becomes Spot; existing licenses becomes stack Hybrid Benefit on any of the above.
Query Cost Analysis grouped by tag for the workload in question; if the answer requires manual cross referencing, that's a tagging policy gap to raise, not a one off query to hand roll every month.

Produce the artifact.

Build a one page Reliability & Cost Brief for a single real (or realistic) workload, pick something like "client statement generation pipeline: Functions becomes Service Bus becomes Azure SQL becomes Blob Storage." It should contain:
A request path diagram with each hop's SLA labeled and the composed SLA computed and shown as math, not just asserted.
A one line RTO/RPO target (invented but plausible for the workload, e.g., "RTO 2 hours, RPO 15 minutes") and the DR pattern that satisfies it, named.
The storage/database redundancy tier chosen (LRS/ZRS/GRS/GZRS or SQL equivalent) and one sentence justifying why that tier and not a cheaper or more expensive one.
One autoscale rule (reactive or scheduled) written as Bicep or described precisely enough to write, with the specific metric and threshold.
A recommendation on discount lever (Reservation/Savings Plan/Spot/Hybrid Benefit) for the compute in this workload, with the one sentence reasoning tying it to the workload's flexibility.
A tag schema (three or four tag keys) that would let Cost Analysis answer "what does this workload cost per month" cleanly.

This is the artifact a client would actually expect from a senior contractor in week two, not a diagram, a set of decisions with the arithmetic and reasoning attached.

Pitfalls.
Claiming a composed SLA that's actually just the highest SLA component's number. The tell: the architecture diagram has five hops and the reliability slide has one percentage that matches the database's SLA. Nobody did the multiplication.
Zone redundant but not geo redundant, presented as "fully HA." The tell: ask "what happens if the whole East US region goes down" and the answer is a shrug or "that's never happened", that's not a DR plan, that's an assumption.
DR pattern chosen before RTO/RPO was ever asked for. The tell: the architecture has active active multi region for a workload nobody has confirmed needs sub minute recovery, and the extra operational complexity (conflict resolution, doubled monitoring, doubled cost) was never weighed against a cheaper pattern that would have met the real requirement.
Reactive only autoscale on a workload with known calendar spikes. The tell: incident reports cluster at market open or month end, and the fix proposed is "raise the max instance count" instead of "add a scheduled profile that pre scales before the known spike."
Reservation purchased on an oversized VM. The tell: someone reports a big cost win from a 3 year Reservation, but nobody checked whether the VM was 2x oversized for its actual load first, the discount locked in the waste.
Spot VMs under something stateful or SLA bearing. The tell: a Spot backed node holds session state or is the sole instance of a service with an uptime commitment, and an eviction notice becomes an incident instead of a non event.
Untagged or inconsistently tagged shared resources making a cost question unanswerable. The tell: someone asks "what does Team X's stuff cost" and the answer takes a week of manual cross referencing instead of one Cost Analysis query.
Confusing Hybrid Benefit with a compute discount. The tell: someone claims Hybrid Benefit "saves money on compute", it saves money on license, and only if you already own qualifying licenses; it does nothing for a shop with no existing Windows Server/SQL Server licensing to reuse.

Common misconception.
"Our platform has 99.9% availability because that's what Azure service 's SLA says."
A single service's published SLA is not your platform's availability. Your platform's availability is the composed product of every dependency in the actual request path, and it is very often lower than any individual component's number, the direction of travel is always down as you add serial hops, never up.
"Availability zones mean we're covered if the region goes down."
Zones protect against a datacenter level failure within one region. A true region wide event takes zone redundant resources down along with everything else in that region, region pair replication is the separate, additional thing that protects against that scenario, and it isn't automatic.
"Autoscale means we never have to think about capacity again."
Default reactive autoscale still has a lag between load increasing and capacity actually being available, and it does nothing for load spikes you could have predicted from a calendar. Autoscale is a safety net under manual capacity planning, not a replacement for it.
"Reserved Instances and Savings Plans are basically the same thing with different names."
A Reservation commits to a specific VM size and region for a discount; a Savings Plan commits to an hourly spend amount and applies flexibly across VM families and regions for a (usually smaller) discount. They solve different certainty problems, one requires certainty about shape, the other only requires certainty about spend.

Check yourself.

A request path touches four services with published SLAs of 99.95%, 99.99%, 99.9%, and 99.99%. What's the composed availability, and is it higher or lower than any individual service's SLA?
Multiply them: 0.9995 no 0.9999 no 0.999 no 0.9999 ≈ 0.9983, or about 99.83%. It's lower than every individual service's SLA, serial composition always pulls the total below the weakest link, and here it's below even the 99.9% link because all four have to hold simultaneously.

Your app is deployed zone redundant in East US only. A widespread East US regional outage occurs. What happens, and what would have prevented it?
Zone redundancy doesn't protect against a regional event, all zones in East US go down together, so the app is unavailable. Only geo replication to a paired region (with a failover plan, whether backup/restore, pilot light, active passive, or active active) would have preserved availability, and only if compute/data were actually provisioned in the pair beforehand, not just theoretically possible.

Who should decide the RTO/RPO for a workload, and what happens if the architect picks the DR pattern before that number exists?
The business owner (product, compliance, or whoever owns the risk) sets RTO/RPO based on what the organization can tolerate. If the architect picks a DR pattern first, they're either over building (paying for active active when backup/restore would have satisfied an unstated lenient requirement) or under building (guessing wrong on a strict requirement they never confirmed), either way it's solving a problem nobody actually specified.

Why might a Savings Plan be preferred over a Reservation even though it usually offers a smaller discount?
A Reservation locks in a specific VM size and region for the commitment term; if the workload's shape changes (different VM family, different region, migrated to a different compute type), the Reservation's discount may not apply cleanly. A Savings Plan commits to a spend amount and applies automatically across VM families and regions, so it tolerates infrastructure change without losing the discount, worth the smaller discount when the future shape is uncertain.

A cost review can't answer "what does the client reporting workload cost per month" in under a query. What's the root cause, and what's the fix?
The root cause is almost always inconsistent or missing tagging, either the workload's resources aren't tagged with a consistent key (like Application or Workload), or the workload shares infrastructure (an App Service Plan, a SQL server) with other workloads at a level where the tag lives on the parent, not attributable to the child. The fix is a tag governance policy (enforced via Azure Policy) requiring the relevant tags at creation time, and, where sharing makes attribution impossible, a conscious decision about whether that sharing is worth the lost cost visibility.

Why is a Spot VM a poor fit for a stateful, SLA bearing service even at a steep discount?
Spot VMs can be evicted by Azure with short notice whenever the underlying capacity is needed back for pay as you go demand. A stateful service loses its state (or requires expensive replication to tolerate it) on eviction, and an SLA bearing service's uptime commitment is directly threatened by an eviction Azure can trigger on its own schedule, not yours, the discount isn't worth an SLA breach.

Terms used.
Composed SLA, see./dictionary.md
Availability Zone, see./dictionary.md
Region pair, see./dictionary.md
RTO / RPO, see./dictionary.md
LRS / ZRS / GRS / GZRS, see./dictionary.md
Autoscale profile, see./dictionary.md
Reservation (Reserved Instance), see./dictionary.md
Savings Plan, see./dictionary.md
Spot VM, see./dictionary.md
Azure Hybrid Benefit, see./dictionary.md
Cost Management + Billing, see./dictionary.md
Resource tag, see./dictionary.md

Going deeper.
Previous: L08 security and governance.md covers the Azure Policy machinery that can enforce the tagging discipline this lesson depends on.
Next: L10 architect judgment.md folds reliability and cost into the Well Architected Framework's full tradeoff picture, including how this composed SLA thinking fits the Reliability pillar alongside the other four.
For the general SLA/error budget vocabulary this lesson assumes (SLI, SLO, error budgets), see the companion././slos and alerting/ index.md guide.
For the broader discipline of designing for failure, retries, circuit breakers, bulkheads, that determines whether a composed SLA calculation is even the right lens, see././resilience failure handling/ index.md.
For FinOps practices beyond a single bill review, showback/chargeback, unit economics, forecasting, see././cloud cost finops/ index.md.
If you're coming from AWS: the AWS guide's treatment of Multi AZ vs cross region replication and Reserved Instances/Savings Plans/Spot is the direct analogue set, see././aws/ index.md for the mirror image vocabulary.


Part 14. Architect Judgment.

Architect Judgment on an Unfamiliar Estate.
On an estate you didn't design, the job isn't picking the "best" architecture, it's finding the tradeoff the last team already made, naming it, and deciding whether to keep paying for it.

Tier: Master
Lesson handle: Given read access to an unfamiliar Azure subscription (or a description of one in an interview), produce a one page Well Architected assessment, a table scoring each of the five pillars Poor/Adequate/Strong with one sentence of evidence per row, inside your first hour on the estate, without touching a single resource.

TL;DR.
The Well Architected Framework's five pillars, Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency, are not a checklist to max out. They're in tension with each other; the job is naming which pillar the org is (consciously or not) sacrificing, and asking whether that was a decision or an accident.
PaaS vs IaaS is not a technical choice made once per resource, it's an organizational bet about who owns operational toil. A shop drowning in tickets from hand patched VMs made that bet years ago and doesn't know it's revisitable.
The landing zone (platform landing zone + N application landing zones) is the shape every subscription topology eventually converges toward, whether the org planned it or backed into it through subscription sprawl.
Migration engagements fail predictably: at the assessment gap (nobody inventoried what's actually running), the "lift and shift" gap (moving a bad architecture faster doesn't fix it), and the cutover gap (DNS and connection strings are where migrations actually die, not compute).
Week one on someone else's estate is archaeology, not architecture. You read tags, resource groups, and the bill before you propose anything, the bill is the most honest documentation the estate has.
A Resource Group boundary tells you almost nothing by itself (no clean AWS analogue, closest is a tag scoped CloudFormation stack, but RGs are a permanent home, not an ephemeral deploy unit), the naming convention and the RBAC assignments layered on top are where the real intent lives.
"Cloud Adoption Framework" and "Well Architected Framework" are different tools for different moments: CAF is what you read before you have a subscription; WAF is what you apply to one that already exists.

Intuition.

Imagine you're handed the keys to a house you didn't build, mid renovation, with the previous contractor gone. You don't start swinging a hammer. You walk every room first. You look at what's load bearing and what's cosmetic. You check which wires go where the fuse box says they shouldn't. You notice the room that's suspiciously over insulated (someone spent a fortune there) next to the room with exposed wiring (someone ran out of budget or time). That imbalance, not any single defect, is the real diagnostic. It tells you what the previous owner was optimizing for, under what constraint, and where the story of "why does this look like this" actually lives.

An Azure estate you inherit is that house. The five WAF pillars are the five things you check in every room, is it structurally sound (Reliability), is it locked (Security), is the heating bill sane (Cost), can someone maintain it without you in the room (Operational Excellence), does it feel responsive when you flip a switch (Performance Efficiency). You will never find a house that's a 10/10 on all five, because insulating perfectly costs money that could have gone into a sounder foundation. Every real estate is a set of tradeoffs someone made under a deadline. Your job in week one is not to grade the house against an ideal house. It's to figure out which tradeoffs were deliberate engineering decisions and which were just what happened when nobody was looking, because those two categories require completely different responses. A deliberate tradeoff you challenge with data. An accidental one you can often fix cheaply, because nobody chose it, they just never got un chosen.

PaaS vs IaaS is the same shape at a different scale: it's the choice between "the landlord handles the roof" and "you own the roof and get to pick the shingles." Neither is right in the abstract. A regulated shop with idiosyncratic SQL Server extended stored procedures and a DBA team that's been keeping SQL Server humming for fifteen years might rationally choose IaaS (SQL on a VM) for that one workload, while running every stateless web app on App Service. The mistake isn't choosing IaaS. The mistake is choosing it by default, or accident, or "that's how we did it on prem," rather than because someone weighed the toil against the control it buys.

What's actually happening.

The five pillars as a tradeoff instrument, not a scorecard. Reliability, Security, Cost Optimization, Operational Excellence, and Performance Efficiency (watch for blog content inflating this to six pillars, Microsoft's official framework is five) are designed to pull against each other. More redundancy (Reliability) costs more (fights Cost Optimization). Locking down network paths with Private Endpoints and strict NSGs (Security) adds latency and operational surface (fights Performance Efficiency and Operational Excellence). Autoscaling aggressively for headroom (Performance Efficiency) burns budget you didn't reserve (fights Cost Optimization). If an assessment scores every pillar "Strong," that's not a healthy estate, it's a lazy assessment, because nobody pays for five out of five without an infinite budget. The useful output of a WAF review isn't a score. It's a sentence like: "this estate has traded Cost Optimization for Reliability in the payments path (three geo redundant SQL replicas nobody has failed over to in eighteen months) and traded Operational Excellence for Cost Optimization everywhere else (no IaC, hand clicked resources, so changes are cheap in compute dollars but expensive in tribal knowledge risk)." That sentence is what a senior engineer produces in an assessment; a checklist is what a junior one produces.

PaaS vs IaaS as an organizational choice. The technical menu is covered in L03, App Service, Functions, Container Apps, AKS, VMs. The judgment call sitting on top of that menu is: who, organizationally, is going to own the toil this resource generates for the next three years? PaaS (App Service, Azure SQL Database, Functions) means Microsoft owns patching, OS level security, and most HA mechanics, you trade control for a smaller ops team and a faster path to compliance evidence (you can point at Microsoft's shared responsibility documentation for the layers you don't touch). IaaS (VMs, SQL Server on VM) means you own everything below the app, which is right when you have genuine reasons, a legacy dependency that only runs on a specific OS build, a DBA team whose expertise is exactly SQL Server internals and who'd be wasted (and unhappy) managing a PaaS black box, or a compliance regime that requires you to attest to specific OS level controls PaaS abstracts away. In a Wealth Management shop specifically, expect to find IaaS holdouts around anything touching a decades old trading or custody system that was never designed to be cloud native, sitting next to genuinely modern PaaS for the customer facing web tier. That split is often correct. The judgment is verifying it's correct for a current reason, not a historical one nobody's re examined since the original migration.

Subscription and landing zone topology. A single subscription is not a security boundary by itself, but it is a hard boundary for a few things that matter: subscription level quotas, some Azure Policy assignment scopes, and, practically, billing and blast radius. Small orgs start with one subscription and grow resource groups inside it. That works until two teams' NSGs, quotas, or RBAC assignments start colliding, at which point the organization backs into something that looks like a landing zone whether or not anyone called it that. The Cloud Adoption Framework's formal shape is one platform landing zone per Entra ID tenant (handling the shared concerns every workload needs: identity, connectivity, central logging, policy) plus multiple application landing zones, one or more per workload team, that consume the platform's shared services but own their own resources and, usually, their own subscription. When you inherit an estate, the diagnostic question is: does subscription topology map to team and blast radius boundaries, or does it map to history, an accumulation of "we needed a new subscription because we hit a quota" events with no underlying design? The tell for the second case is subscriptions named after project codenames from three reorganizations ago, or a single subscription holding both a team's dev and prod resource groups distinguished only by a " prod" suffix in the resource group name, with identical RBAC on both.

One platform landing zone underpins many application landing zones, the shape most estates converge toward, planned or not.

Migration engagement realities. Migrations (on prem to Azure or Azure region to Azure region) fail in three predictable places, and knowing the three in advance is most of the value a senior engineer adds to a migration project:
The assessment gap. Nobody has an accurate inventory of what's actually deployed, what it depends on, and what would break if it moved. The estate's own tags and naming (or lack of them) are frequently the only ground truth, and they're usually wrong in some corner. Time spent here is never wasted; time skipped here always resurfaces later, more expensively.
The lift and shift gap. Moving a poorly architected system to Azure VMs (matching Azure SQL Managed Instance or SQL on VM to whatever the on prem topology was) preserves the bad architecture at cloud prices. It's sometimes the right first move, you migrate fast to stop paying a data center lease, then modernize incrementally from a position of already being in Azure, but it's a mistake when a team believes lift and shift is the modernization, and stops there.
The cutover gap. The actual failure mode on migration night is almost never compute. It's DNS TTLs that were left at a day, connection strings pointed at an IP instead of a name, a firewall rule on the new estate that nobody replicated from the old one, or a certificate that was pinned somewhere unexpected. The generic engineering truth "the hard part of a migration is the seams, not the middle" is doubly true in Azure because so much of the platform (Private DNS zones, Private Endpoints, App Service custom domains) is itself DNS shaped.

Being useful in week one. You will not, and should not, propose an architecture change in week one. What you can credibly do: read the resource groups, tags, and RBAC assignments (all free, all read only, all fast) and build the WAF one pager described above; read the Azure bill by resource group and tag (see L09) because cost allocation is the most honest map of what the org actually cares about versus what it says it cares about; and ask the two questions that separate a deliberate tradeoff from an accidental one for every surprising thing you find, "was this a decision, and if so whose, and when" and "is there a ticket, doc, or person who remembers why." An estate where every surprising configuration traces back to a named decision is healthy even if the decisions were debatable. An estate where surprising configurations trace back to "no idea, it's been like that" is the one carrying hidden risk, regardless of how good it looks on paper.

The workflow (copy this).

Read only reconnaissance you can run against any subscription you're handed, in order:

Then, per pillar, ask one grounding question and write down the evidence, not a guess:
Reliability, is anything actually deployed across availability zones or region pairs, or does everything just live in one zone because that's the default? (Check with or the equivalent for App Service/SQL.)
Security, are secrets in Key Vault with managed identity access, or are there connection strings sitting in App Service configuration in plaintext?
Cost Optimization, is anything reserved/committed, or is everything pay as you go at list price with no one having ever looked at Cost Management recommendations?
Operational Excellence, is there any IaC (Bicep/Terraform state, a resource group tagged from a pipeline) or is every resource hand clicked with no deployment history?
Performance Efficiency, is autoscale configured anywhere, or is every App Service plan permanently sized for its worst historical day?

Produce the artifact.

Build the actual one page assessment. A minimal, honest template:

The value of this artifact isn't the table, it's that you can hand it to whoever brought you onto the estate within your first day and it visibly demonstrates you understand tradeoffs, not just services.

Pitfalls.
Scoring every pillar "Strong" to be diplomatic. A real estate always has a weak pillar; refusing to name it is refusing to do the job. The tell: an assessment with no "Poor" row anywhere.
Treating IaaS on the estate as a legacy mistake to eliminate. Sometimes it's the correct current choice for a narrow, genuine reason. The tell that you're wrong to want to "modernize" it: nobody can name the specific compatibility requirement it satisfies, which usually means you haven't asked the right person yet, not that the requirement doesn't exist.
Proposing a target architecture before reading the bill. The bill tells you what's actually running (as opposed to what the diagram says is running) and roughly how much load it carries. Skipping it means your proposal is guessing at scale.
Assuming subscription boundaries are security boundaries. They constrain quotas and are a convenient RBAC/Policy scope, but resources inside a subscription can still reach each other over the network unless NSGs/Private Link say otherwise (see L04). Believing "it's a separate subscription so it's isolated" is a common and dangerous shortcut.
Treating a migration's compute move as the hard part. The tell you're about to be surprised: nobody on the migration team can answer "what's our DNS TTL on the production CNAME" or "where does the connection string for the legacy system actually point" without looking it up live.
Confusing Cloud Adoption Framework with Well Architected Framework. CAF is the lifecycle you follow to stand up a new landing zone (Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage). WAF is the lens you apply to an existing workload or estate. Using CAF language ("which stage are we in?") to assess an estate that's been live for five years, or using WAF language ("what's our Reliability pillar?") to plan a greenfield tenant that doesn't exist yet, signals you're reaching for the wrong tool.

Common misconception.
"The Well Architected Framework tells you the right architecture."

It doesn't, it's a lens for making tradeoffs visible and explicit, not an answer key. Two estates can both score "Adequate" across all five pillars with completely different, equally defensible resource choices, because the right balance depends on what the business is actually optimizing for (a trading desk's Reliability requirement is not a marketing site's).
"PaaS is always the modern/correct choice and IaaS is always legacy debt."

IaaS is sometimes the deliberate, current day right call for a narrow, specific reason (compliance attestation requirements, a dependency that genuinely can't run any other way, staff expertise that would be wasted on a black box PaaS). The mistake is defaulting to IaaS without a current reason, not using IaaS at all.
"A resource group is a strong isolation boundary, like a VPC."

A Resource Group is a lifecycle and management container (things you'd delete together, tag together, apply RBAC to together), it says nothing about network reachability on its own. Two resources in different resource groups, even different subscriptions, can talk to each other freely over the network unless something (NSGs, Private Link, firewall rules) explicitly stops them. Isolation is a networking and RBAC property, not a resource hierarchy property.

Check yourself.

Why would a WAF assessment that scores every pillar "Strong" be a red flag rather than good news?
Because the five pillars actively trade off against each other (more redundancy costs more, tighter security adds latency and ops overhead, aggressive autoscale burns budget). An estate can't max all five without unlimited budget, so an all Strong scorecard usually means the assessment wasn't rigorous, not that the estate is flawless.

What organizational question, not technical question, should actually drive a PaaS vs IaaS decision?
Who is going to own the operational toil this resource generates for the next few years, Microsoft (PaaS) or your own team (IaaS), and is there a specific, current reason (compliance, legacy dependency, staff expertise) that justifies taking on that toil rather than defaulting to it out of habit.

What's the standard shape of a landing zone, and what's the tell that an estate backed into that shape by accident rather than design?
One platform landing zone (shared identity, connectivity, management, policy) supporting multiple application landing zones, typically one subscription per workload team. The tell it happened by accident: subscriptions named after old project codenames, or dev/prod separated only by a resource group naming suffix with identical RBAC on both, rather than any deliberate boundary.

Name the three places migrations most commonly fail, in the order they tend to bite.
The assessment gap (no accurate inventory of what's really running and what depends on it), the lift and shift gap (moving a bad architecture faster instead of fixing it, or worse, believing the move itself was the fix), and the cutover gap (DNS TTLs, hardcoded connection strings, unreplicated firewall rules, pinned certificates, the seams, not the compute, break first).

Why is "read the bill" a legitimate first step in assessing an unfamiliar estate, rather than a finance team task irrelevant to an architect?
Cost allocation by resource group and tag is the most honest record of what's actually running and how much load and priority the organization gives it, more honest than architecture diagrams or documentation, which drift from reality. It tells you where the real weight of the system sits before you've read a single line of code.

Why is a Resource Group boundary insufficient evidence that two workloads are network isolated from each other?
A Resource Group is a management/lifecycle/tagging/RBAC container, not a network boundary. Resources in different resource groups (or even different subscriptions) can reach each other over the network by default unless NSGs, Private Link/Private Endpoints, or firewall rules explicitly restrict that path.

Terms used.
Well Architected Framework (five pillars), see./dictionary.md
Cloud Adoption Framework (CAF), see./dictionary.md
Landing zone (platform vs application), see./dictionary.md
Management group, see./dictionary.md
Resource group, see./dictionary.md
Azure Policy, see./dictionary.md
Reserved capacity / savings plan, see./dictionary.md
Private Endpoint / Private Link, see./dictionary.md

Going deeper.
Previous rung, on the numbers behind Reliability and Cost specifically: L09 reliability scale and cost.md
Governance and Policy mechanics that back the Security pillar and landing zone conversation: L08 security and governance.md
The resource model and control plane vocabulary this lesson assumes: L01 resource model and control plane.md
Networking boundaries that make "resource group isn't isolation" concrete: L04 networking and private connectivity.md
For the equivalent judgment calls on the AWS side of Ben's head (Well Architected Tool, Landing Zone Accelerator, Organizations) to translate what already transfers././aws/ index.md
For applying this same tradeoff naming discipline to a specific design pattern rather than a whole estate././cloud design patterns/ index.md
For the cost allocation discipline underpinning "read the bill first"././cloud cost finops/ index.md


Part 15. Debug.

Azure Debug Playbook.

You've been handed a broken Azure estate. Nobody explains the topology, the pager just says "500s in prod." This file is what to do in the first ten minutes and the next two days. It assumes the resource model vocabulary from L01, identity from L02, and enough of the compute/network/data lessons to recognize the nouns.

The core discipline transfers straight from AWS: you're still doing blast radius triage, control plane vs data plane thinking, and "what changed" archaeology. What's different is the tooling (az instead of aws, KQL instead of CloudWatch Insights) and a few Azure specific traps that don't exist on AWS at all, Private Endpoint DNS being the worst offender.

Failure taxonomy.

Learn to recognize these from the outside before you have logs open. Each signature is what you'd see in the first alert or the first support ticket.

RBAC / permission scope failure. Signature: HTTP 403, or an az CLI command failing with AuthorizationFailed, naming a specific that "does not have authorization to perform action. over scope.". This is Azure RBAC (closest AWS analogue is IAM policy evaluation, but Azure's is a strict allow only union, no explicit deny by default, evaluated per scope in the resource hierarchy rather than per principal policy document). The tell: it names the exact scope and action string, which AWS's AccessDenied usually doesn't.

Managed identity misconfiguration. Signature: works fine from your laptop ( credentials), fails identically in every deployed environment with / from the target service (Key Vault, SQL, Storage), not from Entra ID itself. DefaultAzureCredential silently walked its whole fallback chain and got nothing, or got a token for the wrong identity (common when a resource has both a system assigned and a stale user assigned identity attached). No AWS equivalent as clean as this, closest is an EC2 instance profile with the wrong IAM role, but Azure's credential chain fallback (env vars becomes managed identity becomes Azure CLI becomes VS Code becomes interactive) makes the failure subtler.

Networking reachability / Private Endpoint DNS. Signature: connection timeout or "server not found" from inside a VNet integrated app to a PaaS backend (Storage, SQL, Key Vault) that works fine from the public internet, or the reverse. Almost always DNS resolving to the wrong IP for a name that has both a public and private endpoint. See The hard bugs, this one gets its own subsection because it eats the most hours.

Deployment / ARM Bicep validation failure. Signature: fails before anything is touched, InvalidTemplate, circular dependency, or a diff showing an unexpected delete and recreate (a property that isn't actually mutable in place). Because ARM/Bicep validates and diffs the whole template as a graph before applying, you catch these before anything runs, unlike a CloudFormation stack rolling back mid apply, an Azure deployment usually fails at validation, not mid execution.

Throttling / service limits. Signature: with a header, or ARM control plane calls failing with TooManyRequests while data plane traffic is fine (separate quota buckets). Subscription level resource quotas (vCPU cores per region per VM family, storage account count) fail at deployment time with QuotaExceeded, looks like a deployment bug, is actually capacity planning.

Cold start / scaling lag. Signature: intermittent slow first request latency (seconds, not tens of ms) correlating with idle periods, then vanishing, classic Consumption plan Functions or Container Apps Consumption scaling from zero. On App Service, look right after a slot swap or scale out, new instances need warm up before App Insights shows them fully healthy.

Cost / quota exhaustion. Signature: nothing is "down," but a dependent service errors because a budget alert fired and something (or an Azure Policy deny effect) blocked new resource creation, or a shared resource (Cosmos DB RU/s ceiling, Storage account request rate limit) throttled as usage outgrew provisioning. Looks like a bug, is actually capacity.

Transient dependency fault. Signature: sporadic single request failures with no pattern, self resolving, often from Azure SQL, Cosmos DB, or Service Bus, these platforms deliberately fail fast as part of normal operation (SQL transient error codes like 40613, 40501). Without retry with backoff this reads as a flaky bug when it's expected platform behavior, the reason Polly style resilience patterns exist in the first place.

TLS / certificate failure. Signature: handshake failure, often right after a rotation window, or a custom domain on App Service/Front Door whose cert didn't renew, or an internal service reaching Key Vault behind a firewall where the network path (not the cert) is the real problem, this one commonly masquerades as TLS when it's actually the Private Endpoint DNS bug below.

Region / zone event. Signature: broad, multi service failures scoped to one Azure region, confirmed by Azure Service Health (per subscription, personalized incident feed, closest AWS analogue is the Personal Health Dashboard) rather than the public status page. If Service Health shows an active advisory for your region, stop debugging your code.

Caption: first fork in triage, route by where the error surfaces, not by what you assume broke.

Triage sequence.

The ordered first ten minutes, PaaS first (you usually can't SSH into anything):
Check Azure Service Health for your subscription and region (portal becomes Service Health becomes Service issues, filtered to your subscription). A two minute check that rules out "it's not you" before an hour of proving it yourself.
Check Activity Log for the affected resource group, the control plane audit trail (who/what changed a resource, when, closest AWS analogue is CloudTrail, but scoped to ARM operations). Look for deployments, scaling, or policy changes in the last hour.
Pull the App Insights failure blade (Application Insights becomes Failures), sorted by exception type and dependency call, it tells you in under a minute whether the failure is in your code, in a dependency call, or never reaching your app (pointing back to networking).
Check the resource's own health/metrics blade, App Service's Health Check + Diagnose and Solve Problems, Container Apps' revision level metrics, or for AKS. Faster than KQL for "is the box even up."
If it's an auth failure, separate control plane from data plane immediately. Can you (with your own elevated identity) reach the resource via az/portal? If yes, the resource is healthy and it's specifically the app's identity or token that's broken, jump to managed identity checks.
If it's a networking symptom, check DNS resolution first, connectivity second. nslookup/ the private endpoint fronted hostname from inside the VNet before touching NSGs, disproportionately the actual cause.
Grep recent deployments, a bad deploy in the last hour beats every other hypothesis.
Only now open KQL for anything needing correlation across requests/time (see KQL you will reuse).

Localization and bisection.

In a PaaS stack you can't see the box, so bisection means narrowing which layer owns the fault, not which line of code. Work outside in:

Caption: the request's real path through five independently failable layers, check each hop's own telemetry before blaming the next one.
Edge vs origin: if you have Front Door or Application Gateway in front, check its metrics/logs first, a 502 at the client can originate at the edge (backend pool unhealthy) or at the App Service itself. Front Door and App Gateway log separately from the origin; don't assume the origin's App Insights will show a request that never arrived.
Control plane vs data plane: can you manage the resource (via az/portal) even though the app can't use it? If control plane access works and data plane doesn't, the resource is up and this is an auth or network problem specific to the app's path, not an outage.
Identity vs network vs code: three failure classes produce similar looking timeouts. Get a token manually ( or from DefaultAzureCredential in a scratch console) to rule identity in or out before chasing NSGs. If you can mint a valid token but the call still times out, it's network. If the call succeeds outside VNet integration but not inside it, it's DNS/Private Endpoint, not code.
Bisect by environment: does it fail in every environment or just one (dev/staging/prod)? Config as code (Bicep parameters, App Configuration, Key Vault references) drifting between environments is the single most common source of "works everywhere except prod."
Bisect by identity: does it fail for every managed identity/service principal, or just one? A single broken identity points to an RBAC assignment or expired credential on that specific principal, not a platform issue.
Bisect by time: correlate the first failure timestamp against the Activity Log and any deployment pipeline run. If failures started at a precise second, something changed at that second, find it before theorizing.

The hard bugs.

The ones that eat days, in the order you'll actually meet them.

Private Endpoint DNS resolving to the public IP. The single most common multi hour Azure bug. You've wired a Private Endpoint for Storage/SQL/Key Vault so traffic stays on the VNet, but the app still resolves the resource's hostname to its public IP, traffic either fails (NSG blocks the public path) or, worse, silently succeeds over the public internet, defeating the whole point without erroring at all. Root cause is almost always: the Private DNS zone (e.g. privatelink.blob.core.windows.net) isn't linked to the same VNet the app is integrated into, or a conflicting custom DNS server upstream doesn't forward to Azure DNS with the private zone in play. No clean AWS analogue, VPC endpoints' DNS auto associates more tightly; Azure's split between a public zone and a separate private zone that must be explicitly linked per VNet is the trap. Verify with:

If nslookup from inside the VNet returns a public (Microsoft owned, non RFC1918) address instead of a private one, the zone link is missing or the VNet's DNS settings point elsewhere.

Managed identity working locally but not deployed. DefaultAzureCredential "just works" on your laptop because it fell through to your session, a completely different identity than the system or user assigned managed identity the deployed resource actually has. It then fails in Azure not because managed identity is broken, but because the deployed identity was never granted the RBAC role on the target (Key Vault Secrets User, Storage Blob Data Contributor, etc.) that your personal account happens to already have. The fix is always: confirm the identity is actually attached to the compute resource, then confirm that specific principal ID has the RBAC role on the target resource, not "a" role, that exact object ID.

NSG vs Application Gateway vs Front Door ordering. These evaluate at different layers and a rule at one layer can mask or override the others in non obvious order. Front Door operates at the edge (global, HTTP/S layer 7) before traffic ever reaches your VNet; Application Gateway is a regional layer 7 reverse proxy that can sit inside a VNet with its own WAF rules; NSGs are layer 3/4 packet filters on subnets/NICs. A request can pass Front Door's WAF, get blocked by an NSG before it reaches App Gateway, or pass the NSG and get blocked by App Gateway's own WAF, three separate places to look, three separate log sources, and none of them tell you about the other two.

App Service platform restarts. App Service instances get periodically recycled by the platform (patching, scale operations, plan changes) independent of anything you did, surfaces as a burst of connection resets or a spike in cold start latency with no corresponding deployment or code change in the Activity Log. Check the Container/platform logs, not just App Insights, and check events in the Activity Log for restart/instance count changes before assuming it's application level.

RBAC propagation delay. You assigned a role, it looks correct in the portal, and it still fails for several minutes. Azure RBAC assignments are eventually consistent, allow up to several minutes (rarely longer) before treating a "correct looking but still failing" role assignment as a real bug. This one specifically burns people who script role assignment + immediate deployment in the same pipeline run.

Key Vault reference failures at startup. App Service/Functions app configuration using a Key Vault reference  fails silently at cold start, the app starts with an empty or default config value instead of throwing, because the reference resolution happens outside your code's control and a failure there doesn't always surface as an exception you can catch. Causes cluster around: the app's managed identity isn't in the Key Vault's access policy/RBAC, the Key Vault firewall is blocking the platform's resolution path (needs VNet integration + matching network rules), or the secret name/version in the reference is stale. Check Diagnose and Solve Problems becomes Configuration in the portal, which surfaces Key Vault reference resolution status explicitly, don't rely on app logs alone.

KQL that quietly filters out what you were looking for. A where clause earlier in the pipe silently drops the rows you need before a later summarize, e.g. filtering early in an investigation into failures, or an implicit time range default that's narrower than you think. KQL fails silent, not loud: an over filtered query returns an empty or half populated table with no error, and it's easy to read that as "no problem found" instead of "wrong query." Always sanity check row counts at each pipe stage when a query returns suspiciously clean results.

False trails.

Things that look like the cause and are not, don't burn an afternoon on these before ruling them out cheaply.
"It's a certificate problem." Often it's actually the Private Endpoint DNS issue, you connected to the public endpoint's cert serving IP when you expected the private one, and the error surfaces as a TLS handshake failure rather than a routing failure.
"The NSG is blocking it." Frequently DNS resolved to the wrong address before the packet ever tested the NSG rule. Confirm what IP you're actually trying to reach before auditing NSG rules.
"RBAC role is wrong." Often the identity is wrong (system assigned identity deleted and recreated on redeploy, silently changing its object ID and orphaning the old role assignment), not the role definition. Recheck the principal ID, not just the role name.
"Terraform/Bicep drift caused this." Sometimes true, but check the Activity Log for a manual portal change first, a human clicking a checkbox is a far more common cause of "IaC doesn't match reality" than the tool misbehaving.
"App Insights isn't collecting data, so the app is down." Sampling can be reducing what you see rather than the app being unhealthy, check the sampling percentage first. Classic (non workspace based) App Insights is long retired (Feb 2024), an inherited estate is workspace based, so don't chase a migration issue that already happened.
"Cosmos DB / SQL is down" when it's actually your app hitting a throttling limit (RU/s ceiling, DTU/vCore limit) and retrying without backoff, manufacturing an outage from self inflicted request storms.
"The pipeline's az credentials expired." On Workload Identity Federation (no stored secret) there's no credential to expire in the traditional sense, check the federated credential's subject/issuer claim match instead.
"Global outage." A handful of tenant or subscription scoped failures can look like a platform wide event in overly broad dashboards. Confirm against your subscription scoped Service Health, not a general "is Azure down" search.

KQL you will reuse.

Real Log Analytics/Application Insights queries (KQL, Kusto Query Language), each with what it answers. Adjust table/timespan as needed; these assume workspace based Application Insights.

What's failing, and how often, right now:

Answers: which endpoint is failing and at what rate, in the last hour, the first query to run after an alert fires.

What exception is actually being thrown:

Answers: the concrete exception type/message dominating right now, ranked, tells you where in the taxonomy to start.

Is the failure in a dependency call (SQL, Storage, Key Vault, HTTP) rather than your code:

Answers: which downstream dependency and result code is failing, distinguishes "my code" from "something I called."

Trace a single failed request end to end (distributed tracing across services):

Answers: the full timeline of everything that happened under one request's operation ID, the single most useful query for "what actually happened to this one request."

Managed identity / auth failures specifically:

Answers: which target resource is rejecting auth, isolating identity/RBAC problems from generic failures.

Cold start / scaling correlation:

Answers: whether latency spikes cluster right after idle gaps (scale from zero), plot p95 against request volume over time.

Sanity check that a query isn't silently over filtering:

Answers: the raw row count for your time window before you trust any narrower query, run this first whenever results look suspiciously clean.

Recent Activity Log entries via Log Analytics (if diagnostic settings route it there):

Answers: failed control plane operations (deployments, role assignments, deletions) in the window, the KQL side view of "what changed."

When to stop debugging.

Escalate when:
Service Health shows an active advisory for your region/service, stop debugging your code and track the advisory instead; nothing you do locally fixes a platform incident.
You've localized the fault to a specific Azure service's internal behavior (not your config, RBAC, or network) and can reproduce it with a minimal repro, that's when you open an Azure Support case, not before.
Azure Support tiers: severity/response times scale with your support plan (Basic/Developer/Standard/Premier, or the newer Unified plans), a production down Severity A/1 case gets a fast SLA response, but only if you selected that severity and the case states real business impact, not just "it's broken."
What Support needs, every time: subscription ID, exact resource ID (not a friendly name, resource IDs are globally addressable), a UTC timestamp range, and for request level issues the operation Id or from a failed call. Pulling these before opening the ticket routinely cuts resolution time in half.
Don't escalate past "something in prod is slow" without localizing further, Support correctly bounces vague tickets, costing a round trip you could've avoided with five more minutes in App Insights.
Internal escalation: a landing zone/platform concern (subscription quota, management group policy, network topology owned by a platform team) is a handoff to whoever owns the platform landing zone, not an Azure Support case, see L10 on platform vs application landing zone ownership.

See also.
L02, Entra ID and Managed Identities, the identity model behind most auth failures here
L04, Networking and Private Connectivity, Private Endpoints, DNS zones, NSG/App Gateway/Front Door ordering in depth
L07, Observability, Application Insights, and KQL, the full KQL and Azure Monitor model this file assumes
L08, Security and Governance, Key Vault patterns, Azure Policy effects, Defender for Cloud
L09, Reliability, Scale, and Cost, composed SLAs, DR, autoscale, for when the bug is actually a capacity/design gap
concepts.md, dictionary.md, tools.md, sibling reference files for this guide./aws/ index.md, the AWS guide this one keeps a running dialogue with./incident response/ index.md, general incident triage discipline this file specializes for Azure./resilience failure handling/ index.md, retry/backoff patterns referenced under transient dependency faults./dns/ index.md, general DNS resolution mechanics behind the Private Endpoint DNS bug./tcp tls quic/ index.md, TLS handshake failure mechanics behind the certificate false trail


Part 16. Tools.

Azure Tools, The Instrument Panel.

This is the staff level reference on what you actually reach for day to day in Azure: the portal, the CLIs, the IaC authoring tools, the query languages, the ops consoles. Where an AWS tool does roughly the same job, it's named once in a parenthetical, this file is not a comparison table, it's your Azure toolbox.

Toolbox at a glance.

The core tools, deeply.

Azure Portal.

The visual front door to every resource in every subscription you have access to. Blades (the panel based UI sections) map roughly one to one to resource properties, and almost everything the portal does is itself a call into ARM, the portal is a client of the same control plane the CLI and Bicep hit (see L01).

Power move: most blades have an "Automation" tab showing the exact az CLI, PowerShell, or ARM JSON equivalent of the action you're about to take. When you don't know the CLI incantation for something, do it once in the portal and copy the generated command, the fastest way to learn Azure's naming without memorizing docs.

Blind spot: it hides scale. Clicking through 40 resources to check a tag is a portal anti pattern; that's a one line instead. It also can't show history well, for real change tracking over time you want Log Analytics or git history on your Bicep files, not Activity Log blades.

az CLI.

The cross platform command line control plane client (az). Every command follows, e.g.

Power move: runs JMESPath against the JSON response before it ever hits your terminal, so you can shape output for scripts without piping to jq. Combine with for clean shell variable capture:

Also: calls any ARM REST endpoint directly, including ones with no dedicated az command yet, useful the week a new resource type ships and tooling hasn't caught up.

Blind spot: output is JSON first with no typed objects to pipe further, every downstream step re parses text, unlike PowerShell's object pipeline. Also slower to start per invocation than you'd want in tight loops (a language SDK fits high volume scripted operations better).

Azure PowerShell (Az module).

The object oriented alternative to az CLI (, ). If you already think in.NET/PowerShell, and coming from a C /.NET background, you likely do, this is often the more natural fit than az CLI's string and JSON world.

Power move: everything returns real.NET objects, so you pipe straight into, or your own C via the SDK types underneath, no JSON round trip. Matters for a real automation script, not a one liner.

Blind spot: most docs and community answers default to az CLI examples first, expect to translate a bit more than a CLI first engineer would.

Cloud Shell.

A free, browser hosted, ephemeral shell (Bash or PowerShell) with az CLI, kubectl, Bicep, and other tools preinstalled, backed by a small persistent file share you mount on first use.

Power move: already authenticated as you and network adjacent to Azure, useful on a locked down machine or a client's laptop. The share persists scripts between sessions.

Blind spot: times out after inactivity, not for anything unattended/scheduled, and the underlying VM is shared/ephemeral, don't treat it as a place to leave state.

Bicep + the Bicep VS Code tooling.

Bicep is Microsoft's domain specific language that compiles down to ARM JSON, it is ARM underneath, just with sane syntax, modules, loops, and type checking. It is currently Microsoft's recommended authoring layer for Azure only IaC (see L06). ARM JSON itself is not deprecated, but nobody hand authors new ARM JSON in 2026; you write Bicep and let it compile.

Power move: the VS Code Bicep extension type checks live against the actual ARM schema for every resource type and API version, it red squiggles a property that doesn't exist, before you ever deploy. Pair with for a human readable diff of what a deployment would change:

Also know the two deployment modes: incremental (default, only touches what's in the template, leaves everything else alone) vs complete (deletes any resource in the resource group that isn't in the template, dangerous, rarely what you want).

Blind spot: Bicep only targets ARM, if your org has any non Azure infrastructure (a Cloudflare zone, a GitHub repo config, a Datadog dashboard) Bicep can't touch it; that's Terraform's multi provider territory.

Terraform (AzureRM provider).

HashiCorp's cross cloud IaC tool, using the AzureRM provider to talk to ARM. The right choice when a shop is multi cloud, or has already standardized tooling, modules, and state management practices around Terraform (see Terraform guide).

Power move: gives the same "what would change" preview as Bicep's what if, but across every provider you use, valuable when one deployment touches Azure and Cloudflare and Datadog in one apply.

Blind spot: the AzureRM provider can lag a brand new Azure resource type's GA date, Bicep usually gets there first. State file management (locking, remote backends, drift) is also a separate discipline Terraform imposes that Bicep/ARM's deployment history doesn't.

Azure Resource Explorer.

A dedicated web tool (resources.azure.com, or inside the portal) that shows the raw ARM JSON for every resource across every subscription you can see, live, with a tree navigator. It also lets you edit and PUT changes directly for advanced/undocumented scenarios.

Power move: when a resource has a property you know exists but can't find a portal control for, Resource Explorer shows it directly, at whatever API version you pick, also the fastest way to answer "what API version does this resource type support" without hunting docs.

Blind spot: read mostly in spirit even though it technically allows writes, treat direct edits as an emergency escape hatch, not a workflow. No version history, no review, no rollback.

Log Analytics / KQL.

Log Analytics is the Kusto powered query and storage backend underneath Azure Monitor, every log, most metrics, and (via workspace based Application Insights) application traces all live in workspaces you query with KQL (Kusto Query Language) (see L07).

Power move: KQL's join, union, and render operators correlate across tables you'd never think to combine, e.g. joining AppExceptions against AppDependencies on OperationId to see what downstream call was in flight when an exception fired. Save recurring queries as a query pack so the team reaches for the same starting point instead of reinventing KQL each incident.

Blind spot: not real time, meaningful ingestion latency (often minutes), so "is the VM's CPU spiking right now" wants Metrics Explorer, not a Perf query. Also sampling: App Insights samples telemetry by default under load, so a KQL count over AppRequests can undercount actual traffic unless you know the rate.

Application Insights.

The APM layer for application level telemetry, requests, dependencies, exceptions, custom events, and distributed traces, surfaced from your.NET app via the Application Insights SDK/OpenTelemetry exporter. As of 2026 it is exclusively workspace based: its data lives inside a Log Analytics workspace rather than a standalone classic resource (classic App Insights was fully retired February 2024, don't build or study around it as current).

Power move: the Application Map auto derives your service topology from real traced calls, no manual diagramming, and often the fastest way to show a client "here's how our services actually talk to each other" in week one. Live Metrics gives sub second latency signal (unlike the main KQL path) for the moments right after a deploy when you need to know now if error rates are climbing.

Blind spot: URL Ping Tests (synthetic uptime checks) retire September 30, 2026, don't build new availability monitoring on them. Also, because it's workspace based, App Insights now shares ingestion cost/quota with the rest of that Log Analytics workspace, size both together.

Azure Storage Explorer.

A free desktop (and portal embedded) GUI for browsing Blob containers, File shares, Queues, and Tables across any storage account you have a connection string, SAS, or Entra RBAC access to.

Power move: it's one of the few places you can generate and test a SAS token interactively, right click a container, "Get Shared Access Signature," pick permissions and expiry, copy the URL, verify it works before wiring it into an app.

Blind spot: not built for volume, moving thousands of blobs through the GUI is painful; that's AzCopy territory. It also won't show the storage account's redundancy/tier/networking config, that's portal or CLI.

Azure Data Studio + SSMS against Azure SQL.

Two query client options for the Azure SQL family (Database, Managed Instance, or SQL on VM, see L05): SSMS (SQL Server Management Studio, the long standing Windows only heavyweight) and Azure Data Studio (cross platform, lighter, notebook friendly).

Power move: both support Entra ID (Universal with MFA) authentication against Azure SQL, connect with your own identity and RBAC scoped permissions instead of a shared SQL login/password, the pattern a regulated Wealth Management shop expects, and it pairs with the same DefaultAzureCredential/managed identity story your.NET app uses (see L02). Azure Data Studio's notebooks also mix markdown with runnable T SQL, useful for a migration runbook.

Blind spot: neither tool provisions or scales the database, resizing a tier or standing up geo replication is portal/CLI/Bicep work, not query window work.

Azure DevOps / GitHub Actions.

Two CI/CD platforms, both current and supported in 2026 under Microsoft's dual platform strategy: GitHub Actions is where new AI native tooling and open source facing investment lands; Azure DevOps Pipelines remains the maintained backbone for enterprise/hybrid workflows, and it is not being deprecated wholesale (see L06, GitHub Actions guide, CI/CD pipelines guide).

Power move: in either platform, authenticate deployments via a service connection using Workload Identity Federation rather than a stored secret or Personal Access Token, the pipeline exchanges a short lived OIDC token for Azure credentials, nothing long lived to leak. This matters concretely in 2026: Azure DevOps's Global PATs fully decommission December 1, 2026, so any pipeline still authenticating with one needs to move off regardless.

Blind spot: Azure DevOps Public Projects retired, existing ones auto convert to private in 2027, anonymous access disabled; new open collaboration work belongs on GitHub now. A narrower, easy to miss date: the Azure DevOps issuer in WIF service connections itself retires July 1, 2027, existing WIF connections need reconfiguration ahead of that, not just PATs.

Azure Migrate.

A discovery and assessment service for planning a move from on prem (or another cloud) into Azure, it inventories VMs, dependencies, and databases, then sizes and cost estimates the Azure target before you commit to a migration wave.

Power move: its dependency mapping draws real network flow derived diagrams of which on prem servers actually talk to which, often the first time a client sees their own architecture drawn accurately, and a strong way to earn trust in week one (see L10). For Azure SQL specifically, its Data Migration Assistant sibling flags SQL Server feature usage that determines whether Azure SQL Database is viable or the target has to be Managed Instance or SQL on VM.

Blind spot: planning/assessment only, once workloads are live in Azure, Migrate has nothing more to tell you; that's Azure Monitor/Cost Management territory from day two onward.

Defender for Cloud.

Microsoft's cloud security posture management (CSPM) and workload protection service, it scores your subscriptions against a secure configuration baseline and layers on threat detection for VMs, storage, containers, and databases (see L08).

Power move: the Secure Score dashboard is a useful shorthand for a regulated shop's compliance conversation, a single number backed by concrete recommendations (enable disk encryption here, restrict this NSG rule there), exactly the artifact an auditor or nervous client stakeholder wants to see trending upward.

Blind spot: posture and threat detection, not request level tracing, it won't tell you why this specific call was slow (that's Application Insights), and it doesn't enforce Azure Policy itself (Defender surfaces findings; Policy prevents drift, see L08).

Cost Management + Advisor.

Cost Management is Azure's native spend analysis and budgeting tool; Advisor layers on personalized recommendations (rightsizing, reservations, idle resource cleanup) pulled from your actual usage patterns (see L09).

Power move: cost analysis grouped by tag (not just by resource group) is the single most useful lens in a shop with shared infrastructure, it's how you answer "how much did this specific project/client/environment actually cost," exactly what a Wealth Management contract's finance stakeholders ask. Only works if tagging discipline (see L01) was enforced from day one.

Blind spot: budgets alert, they do not by default block spend, a firing alert doesn't stop a runaway resource from billing; that needs separate automation (e.g., an Action Group triggering a scale down). Advisor's recommendations also lag real usage by some days, don't treat them as live telemetry.

ARM template export.

Every resource and resource group has an "Export template" action (portal, or ) that dumps its current live configuration as ARM JSON.

Power move: inheriting an unfamiliar subscription with hand clicked resources and no IaC behind them? Export then decompile is the fastest path to a first draft Bicep file that actually matches reality, instead of guessing at properties from docs.

Blind spot: exported templates are noisy, default values, generated names, properties you didn't consciously set, and aren't meant to be final authored IaC. Clean up aggressively, and don't use export as a substitute for actually maintaining Bicep/Terraform going forward.

Choosing under pressure.

"Something in prod just broke, right now."
Application Insights Live Metrics first (sub second signal on error/request rate), then a KQL query against AppExceptions/AppRequests to see what's actually failing and since when. If it smells infrastructural, check Azure Monitor Metrics Explorer on the resource before reaching for KQL, Metrics is faster for "is this VM/App Service under load."

"I need to know what changed."
Activity Log  for control plane changes (who deployed/deleted/modified what, when). For application behavior changes, App Insights' release annotations plus a KQL query bounded around the deploy timestamp.

"Is this a security/compliance problem?"
Defender for Cloud's Secure Score for posture; Azure Policy compliance state (see L08) for a specific rule violation; Entra ID sign in logs for an identity/access question specifically.

"Why is the bill higher than expected?"
Cost Management, cost analysis grouped by tag, filtered to the window in question. Cross reference Advisor for idle/oversized resources. A single resource ballooning usually explains itself via Metrics Explorer (scale out event, storage growth, egress spike).

"I need to stand up something quickly and safely."
against a Bicep file you already trust, never a hand clicked portal resource for anything that needs to survive past a demo. Exploring what a resource looks like first? Portal's Automation tab or Resource Explorer, then translate into Bicep.

"I inherited this subscription and don't know what's in it."
for a flat inventory, Resource Explorer for structure, Azure Migrate's dependency mapping if this is pre migration on prem discovery, Cost Management by tag to see where usage actually concentrates.

Setup that pays rent.

Log in once, set default context, so every command lands in the right place:

means you stop passing / on every command, saves keystrokes across a long session.

PowerShell equivalent:

Tagging convention, decided once and enforced everywhere (this is what makes Cost Management's by tag view actually useful later, see L01):

A saved KQL query pack, so incident response starts from a shared query instead of everyone reinventing KQL under pressure:

A budget alert, so a runaway resource surfaces before the invoice does:

A Bicep + what if habit for every deployment, not just new resource creation:

Running as a reflex before every create is the cheapest habit that prevents an incremental mode surprise or an accidental complete mode deletion.

See also.
Resource model and control plane, the hierarchy every tool above ultimately operates on
Entra ID and managed identities, the identity model behind every, service connection, and Entra auth'd SQL connection
IaC and deployment, Bicep, Terraform, and pipeline patterns in depth
Observability and KQL, Azure Monitor, Application Insights, and real KQL query patterns
Security and governance, Key Vault, Azure Policy, Defender for Cloud, landing zones
Reliability, scale, and cost, Cost Management, reservations, and reading a bill
concepts.md, the conceptual model behind these tools
dictionary.md, Azure terms and their AWS equivalents at a glance./aws/ index.md, the AWS guide this one is calibrated against./terraform/ index.md, Terraform in depth, beyond the AzureRM provider specifics here./github actions/ index.md, GitHub Actions in depth./cicd pipelines/ index.md, CI/CD pipeline design patterns generally


Part 17. Dictionary.

Microsoft Azure, Dictionary.

Azure is a vocabulary problem as much as a technology problem, and it renames things constantly. This file is the lookup table for every term used across concepts.md, tools.md, debug.md, high level lesson.md, and the lesson spine in the lesson files. Where a term is a rename, both names are given, current name first. Where a genuinely close AWS equivalent exists, it's named once in a short parenthetical, Azure is the subject here, not a comparison table. Groups are ordered roughly by the lesson spine; terms are alphabetical within each group.

Resource model & control plane.

ARM (Azure Resource Manager).

The single API and control plane that every tool, Portal, az CLI, PowerShell, Bicep, Terraform's AzureRM provider, SDKs, ultimately calls through to create, update, or delete anything in Azure. It is not a product you configure; it's the layer that enforces RBAC, applies policy, records activity logs, and turns a deployment template into real resources. The thing people get wrong: they think the Portal and CLI are different systems with different capabilities, when really they're different clients hitting the identical ARM API, so anything doable in one is doable in the other (closest AWS analogue: the CloudFormation/resource control plane layer behind the AWS Console and CLI).

ARM Template.

A JSON document that declaratively describes one or more resources for ARM to create. It's the original, lowest level IaC format in Azure, still fully supported, still what everything else (including Bicep) compiles down to, but Microsoft's own tooling investment has moved to Bicep as the authoring layer. The mistake is hand writing new ARM JSON in 2026; you'd author in Bicep and let it generate the JSON.

Az CLI.

The cross platform command line tool  for talking to ARM, imperative, scriptable, the natural fit for CI/CD pipelines and quick one off commands. It is not a separate control surface from the Portal; it's a REST client. Command groups roughly mirror the resource hierarchy (, ).

Azure Portal.

The web GUI for ARM. Excellent for exploration, one off inspection, and learning a service's shape, but not something you should be building repeatable infrastructure through, anything clicked in the Portal should ideally be captured in Bicep/Terraform afterward, or it becomes invisible, undocumented drift.

Azure PowerShell.

The PowerShell module ( cmdlets, e.g. ) that does the same job as az CLI against the same ARM API, favored in shops already living in PowerShell (common in.NET/Windows heavy enterprises). Functionally interchangeable with az CLI; pick one per team for consistency rather than mixing both in the same pipeline.

Control Plane vs Data Plane.

The control plane is "manage the resource" (create/delete/resize a storage account, spin up a VM) and always goes through ARM with RBAC authorization. The data plane is "use the resource" (read a blob, run a SQL query, send a queue message) and often has its own, separate authorization model (SAS tokens, connection strings, or, increasingly, Entra ID data plane RBAC). The trap: granting someone an RBAC role on a resource does not automatically mean they can touch its data, Storage Blob Data Contributor is a data plane role that's separate from Contributor, which is control plane only.

Management Group.

A pure governance container that sits above subscriptions in the hierarchy, used to apply Azure Policy and RBAC to many subscriptions at once by inheritance. Every tenant has exactly one root management group. The one thing people get wrong: management groups cannot hold resources directly, they only exist to group subscriptions for policy/RBAC purposes (no clean AWS analogue; closer to an AWS Organizations OU, but OUs can't hold resources either).

Region.

A geographic area containing one or more datacenters (e.g., East US, West Europe) where you deploy resources; most Azure services are region scoped, meaning a VM in East US and a VM in West Europe are two independent deployments with no implicit connectivity. Picking regions affects latency, data residency compliance, and, critically for reliability design, what "region pair" and disaster recovery story you get (see Region Pair below).

Resource.

The atomic, billable thing ARM manages, a VM, a storage account, a SQL database, a Key Vault. Every resource has a resource ID (a full path like ), lives in exactly one resource group, and is owned by exactly one resource provider.

Resource Group.

A logical container that groups resources sharing a lifecycle, typically "everything for this app in this environment", and is the unit at which you most commonly apply RBAC, tags, and delete everything at once cleanup. The mistake: treating resource groups as environment or team boundaries when they're really lifecycle boundaries; a resource group holding a VM and its NIC and disk makes sense because deleting the group should delete all three together (no clean AWS analogue; closest is a tag scoped CloudFormation stack, but a resource group is a real container, not just a stack's provenance tag).

Resource Provider.

The service specific backend that implements a namespace of resource types, Microsoft.Compute for VMs, Microsoft.Storage for storage accounts, Microsoft.Sql for SQL databases. A subscription must have a resource provider registered before it can create resources of that type, which is the actual cause behind a surprisingly common error ("NoRegisteredProviderFound") when using a brand new service in an old subscription.

Subscription.

The billing and quota boundary, and the level at which Azure RBAC and Azure Policy are most commonly scoped in a real org. One subscription can hold many resource groups; a tenant can (and in a real enterprise, does) hold many subscriptions, often split by environment (dev/test/prod) or business unit (closest AWS analogue: an AWS account, subscription is Azure's account equivalent isolation boundary, not a SaaS style subscription).

Tag.

A key/value pair attached to a resource or resource group for cost allocation, ownership, and policy filtering (e.g., ). Tags are the primary mechanism for reading a bill by team/project since resource groups alone often mix concerns; the discipline that gets skipped is enforcing tag presence via Azure Policy so cost reports don't silently miss untagged resources.

Tenant.

The Entra ID directory that is the outermost identity boundary, one tenant can contain many subscriptions, and a subscription always trusts exactly one tenant for identity. Don't confuse this with "tenant" in the multi tenant SaaS sense; here it specifically means an Entra ID directory instance (see Microsoft Entra ID below).

Identity.

App Registration.

The Entra ID object representing an application that needs to authenticate, it defines the app's identity (client ID), redirect URIs, requested API permissions, and credentials (client secret or certificate). Registering an app doesn't grant it access to anything by itself; a separate RBAC role assignment or API permission grant is what actually authorizes it. Commonly confused with the service principal it creates (see below), the app registration is the global definition, the service principal is the local, tenant specific identity that's actually granted access.

Conditional Access.

An Entra ID feature that applies sign in policies based on conditions, require MFA from unfamiliar locations, block legacy authentication, require a compliant device, evaluated at every sign in. It's a governance/compliance posture tool a regulated shop (like Wealth Management) leans on heavily; as a developer you mostly encounter it when it blocks a service principal's non interactive sign in and you have to carve out an exception or switch to a supported auth flow.

DefaultAzureCredential.

The standard.NET (and other SDK) credential class from Azure.Identity that tries a chain of credential sources in order, environment variables, managed identity, Visual Studio/CLI login, and more, so the same code authenticates locally (via your session) and in Azure (via managed identity) without branching logic. The nuance: it's convenient for dev to prod parity, but in production some teams pin directly to ManagedIdentityCredential to avoid the overhead and fallback ambiguity of the full probing chain.

Directory.

Another name for the Entra ID tenant when talking about the identity store itself rather than the billing/subscription hierarchy, "directory" emphasizes users, groups, and app registrations; "tenant" emphasizes the trust boundary. In practice the terms are used interchangeably in docs and the Portal.

Entra ID Governance.

A separate product under the Microsoft Entra umbrella (not a synonym for Entra ID itself) covering access reviews, entitlement management, and lifecycle workflows for who has access to what and for how long. Relevant to a regulated Wealth Management shop's audit story, but distinct from the core Entra ID directory/authentication product.

Microsoft Entra ID (formerly Azure Active Directory).

Azure's identity platform, the directory of users, groups, and application identities, and the issuer of the tokens that authenticate almost everything else in Azure. The 2023 rename is branding only; APIs, existing configs, and functionality are unchanged, but saying "Azure AD" in 2026 reads as dated. "Microsoft Entra" is the broader umbrella brand (Entra ID, Entra ID Governance, Entra Private Access, etc.), Entra ID is one product under that umbrella, not a synonym for the whole family (closest AWS analogue: IAM plus a slice of AWS Organizations, though Entra ID is a full multi tenant directory service in a way IAM alone is not).

Managed Identity (system assigned).

An identity automatically created and tied to the lifecycle of a single Azure resource (a Web App, a VM), when the resource is deleted, the identity is deleted with it. Used so an app can authenticate to Key Vault, SQL, or Storage without any credential ever appearing in config or code. The trap: because it's 1:1 with the resource, you can't share it across resources or pre provision permissions before the resource exists.

Managed Identity (user assigned).

A standalone identity resource created independently of any single resource and then attached to one or more resources (e.g., the same identity shared by several Function Apps). Preferred when multiple resources need identical permissions, or when you need the identity to outlive any one resource's lifecycle.

RBAC (Azure Role Based Access Control).

The authorization model that decides who can do what at a given scope, by assigning a role (a named bundle of permissions) to a security principal (user, group, service principal, or managed identity) at a scope (management group, subscription, resource group, or resource). Roles are inherited downward, a role assigned at subscription level applies to every resource group and resource beneath it, which is both the power and the most common source of "wait, why can this person touch that" surprises.

Role Assignment.

The actual binding of principal, role, scope that grants access, the thing you create with. Distinct from a role definition (the permissions bundle itself); you can have many assignments of the same role definition at different scopes.

Role Definition.

The named bundle of allowed/denied actions (e.g., "Storage Blob Data Reader" = read blob data but not manage the storage account). Azure ships many built in role definitions; you can author custom ones when the built ins don't fit, but the discipline most shops skip is auditing custom roles for overly broad action wildcards.

Scope.

The level in the resource hierarchy, management group, subscription, resource group, or individual resource, at which a role assignment or policy applies. The thing people get wrong: assigning Owner at subscription scope "to save time" instead of scoping tightly to the resource group that actually needs it, which is exactly the over broad blast radius mistake a regulated shop's auditors will flag.

Service Principal.

The tenant local security identity that actually gets RBAC role assignments and signs in, created from an app registration (for third party/multi tenant apps) or automatically alongside a managed identity. When people say "service account" in an Azure context, this is usually what they mean; the everyday distinction from managed identity is that a service principal typically requires you to manage its own credential (secret or certificate) unless it's backed by a managed identity, which is credential free (closest AWS analogue: an IAM role assumed by a workload).

Workload Identity Federation.

A mechanism that lets an external system (a GitHub Actions workflow, an Azure DevOps pipeline) exchange its own OIDC token for an Entra ID token, authenticating as a service principal without ever storing a long lived secret or certificate. This is the modern replacement for pipeline service connections backed by client secrets, and increasingly for Personal Access Tokens too, Azure DevOps's global PATs are being fully decommissioned (Dec 1, 2026), which makes this the pattern to actually use, not just a nice to have.

Compute.

AKS (Azure Kubernetes Service).

Managed Kubernetes, Azure runs and patches the control plane; you manage node pools and what runs on them. The right call when you already need Kubernetes level orchestration (multi service, complex scaling/scheduling needs) rather than when App Service or Container Apps would do the job with far less operational surface area (closest AWS analogue: EKS).

App Service.

The managed PaaS for hosting web apps and APIs, you deploy code or a container, Azure handles the OS, patching, and scaling infrastructure. The default landing spot for a typical.NET Core web API that doesn't need Kubernetes level control. Runs on top of an App Service Plan, which is the actual unit of compute capacity and cost (closest AWS analogue: Elastic Beanstalk, though App Service is more fully managed and has first class deployment slots).

App Service Environment (ASE).

A single tenant, fully isolated deployment of the App Service platform inside your own VNet, for workloads needing network isolation or scale beyond what the multi tenant App Service platform offers. A regulated shop with strict network isolation requirements is the kind of place that reaches for this; it's materially more expensive than a normal App Service Plan, so it's not a default choice.

App Service Plan.

The set of compute resources (VM size, instance count, tier) that one or more App Service apps run on, you pay for the plan, not per app. Tiers run Free/Shared/Basic/Standard/Premium (PremiumV2, PremiumV3, and now PremiumV4, GA'd Sept 2025, adding CPU and memory optimized SKUs with meaningfully better throughput than v3). The mistake: assuming scaling an app scales its plan automatically, autoscale rules have to be configured on the plan itself.

Azure Container Registry.

A private Docker registry for storing container images that App Service, AKS, Container Apps, or ACI pull from. Integrates with managed identity so a Function App or Container App can pull images without a stored registry password (closest AWS analogue: ECR).

Azure Functions.

The serverless compute service for event triggered code, an HTTP call, a queue message, a timer, where you pay per execution rather than for always on capacity (in most hosting plans). As of 2026 there are five hosting options (Consumption, Flex Consumption, Premium, Dedicated, Container Apps hosted), and picking the right one is a real architectural decision, not a footnote (closest AWS analogue: Lambda).

Consumption Plan (Functions).

The classic serverless Functions hosting plan, scale to zero, pay per execution, cold starts on scale from zero. Still supported, but its Linux variant is retiring Sept 30, 2028, and Flex Consumption is now Microsoft's recommended default for new serverless Functions work, don't default to classic Consumption for a new 2026 project without a reason.

Container Apps.

A serverless container hosting service built on Kubernetes/KEDA under the hood but without you managing Kubernetes directly, you deploy a container, it scales (including to zero) based on HTTP traffic or event triggers. Two plan types: Consumption (serverless, scale to zero, pay per use) and Dedicated (reserved capacity for predictable workloads). The sweet spot between "too much operational surface" (AKS) and "not containerized" (plain App Service) (closest AWS analogue: App Runner, or Fargate without the ECS control plane).

Container Apps Environment.

The secure boundary, shared VNet, logging, and Dapr configuration, that one or more Container Apps run inside; analogous to how an App Service Plan is the shared substrate under multiple App Service apps.

Dedicated Plan (Functions / Container Apps).

For Azure Functions, hosting on a regular App Service Plan you already own or manage, giving predictable cost and full VNet access at the expense of scale to zero. For Container Apps, the plan type trading serverless elasticity for reserved, predictable capacity. Same idea in both services: dedicated capacity when workload is steady enough that consumption billing stops being a win.

Deployment Slot.

A separate, fully functioning copy of an App Service app (e.g., "staging") that shares the same App Service Plan and can be swapped into production with a near zero downtime slot swap, which also warms up the new code before it takes traffic. The mistake: forgetting that some app settings can be marked "slot specific" (like a connection string that should differ between staging and prod) versus ones that swap with the code.

Flex Consumption (Functions).

The newer serverless Functions plan and, as of 2026, Microsoft's recommended default over classic Consumption, adds private networking support, per instance memory sizing, and always ready instances that meaningfully reduce cold start latency compared to classic Consumption. If starting a new Functions project today with no constraint pointing elsewhere, this is the plan to reach for.

Premium Plan (Functions).

A Functions hosting plan with pre warmed instances (eliminating most cold starts), executions up to 60 minutes, and full VNet integration, for latency sensitive or long running function workloads that Consumption/Flex Consumption can't satisfy.

PremiumV4.

The current top App Service Plan tier (GA'd Sept 2025), built on AMD Dadsv6/Eadsv6 based hardware, adding CPU optimized (P0v4, P3v4) and memory optimized (P1mv4, P5mv4) SKUs scaling up to 32 vCPU/256GB RAM, with meaningfully better throughput than PremiumV3. Present PremiumV3 as still common in the wild, PremiumV4 as the current top of line choice for new deployments.

VM (Virtual Machine).

IaaS compute, you pick the size/image, and you own OS patching, security hardening, and everything above the hypervisor. The fallback when a workload genuinely needs OS level control or has dependencies that don't fit any PaaS option, including, relevant here, SQL Server on Azure VM for full SQL Server compatibility (closest AWS analogue: EC2).

VMSS (Virtual Machine Scale Set).

A group of identical, load balanced VMs that scale in/out together based on rules, the IaaS level building block under AKS node pools and under any homegrown autoscaling VM fleet (closest AWS analogue: an Auto Scaling Group).

Networking.

Application Gateway.

A regional, layer 7 (HTTP/HTTPS) load balancer with URL based routing, SSL termination, and a built in Web Application Firewall (WAF) option, the thing to reach for when you need path based routing or WAF protection within a region, as opposed to Azure Load Balancer's layer 4 simplicity or Front Door's global scope (closest AWS analogue: Application Load Balancer).

ExpressRoute.

A private, dedicated network connection from an on premises datacenter into Azure that bypasses the public internet entirely, used by regulated enterprises (a Wealth Management shop's on prem data center talking to Azure is a textbook case) needing predictable latency, higher bandwidth, or a compliance requirement against traversing the public internet, as an alternative to a VPN Gateway (closest AWS analogue: Direct Connect).

Front Door.

A global, layer 7 entry point that load balances and routes traffic across regions, with a built in CDN and WAF, the tool for "route users to the closest healthy region" at internet scale, as distinct from Application Gateway's single region job (closest AWS analogue: a combination of CloudFront and Global Accelerator).

Load Balancer.

Azure's layer 4 (TCP/UDP) load balancer, distributing traffic across VMs or VMSS instances within a region without inspecting HTTP content. Reach for this when you just need to spread raw connections across a pool of VMs; reach for Application Gateway instead when routing decisions need to look at URL paths or headers.

NSG (Network Security Group).

A stateful, allow/deny rule set (by port, protocol, source/destination) attached to a subnet or a network interface, Azure's basic firewall primitive, evaluated in priority order. The trap: NSGs on a subnet and NSGs on the NIC both apply, and traffic must pass both, which is a frequent source of "why can't this VM be reached" debugging (closest AWS analogue: a Security Group, though NSGs can attach at the subnet level too, more like a Network ACL in that mode).

Private DNS Zone.

A DNS zone that only resolves within one or more linked VNets, most commonly used to give Private Endpoints their normal looking hostnames (e.g., mystorageaccount.blob.core.windows.net resolving to a private IP instead of the public one) so application code doesn't need to change when traffic moves from public to private connectivity.

Private Endpoint / Private Link.

A network interface with a private IP address, placed inside your VNet, that represents a specific PaaS resource (a storage account, a SQL database), traffic to it never leaves the Microsoft backbone or touches the public internet. This is the modern, more secure alternative to Service Endpoints; the distinction that trips people up is that a Private Endpoint gives the resource a private IP reachable cross VNet/cross region via peering, while a Service Endpoint just tells the PaaS service "trust traffic that looks like it came from this subnet" without giving it a real private address (closest AWS analogue: a VPC Interface Endpoint via PrivateLink).

Public IP.

An Azure resource representing a routable, internet facing IP address, attached to a Load Balancer, Application Gateway, VM NIC, or similar. Can be Static or Dynamic and Basic or Standard SKU, the SKU matters because Standard is what's required for zone redundant configurations.

Service Endpoint.

An older mechanism that extends a VNet's identity to a PaaS service over the Azure backbone network (rather than the public internet) by having the subnet's traffic recognized as coming from inside the VNet, but the PaaS resource still has a public endpoint, just one now restricted to trusted subnets. Superseded in most new designs by Private Endpoint, which additionally gives the resource an actual private IP.

VNet (Virtual Network).

The fundamental network isolation boundary in Azure, your own private IP address space, subdivided into subnets, within which resources can talk to each other and to which you attach NSGs, Private Endpoints, gateways, and peering to other VNets. Nearly everything about Azure networking is "how does this thing relate to a VNet" (closest AWS analogue: a VPC).

VNet Integration.

The mechanism that lets a PaaS compute service without its own dedicated network presence (App Service, Functions on Consumption/Flex) route its outbound traffic through a VNet, so it can reach resources behind Private Endpoints or NSG restricted subnets. Distinct from Private Endpoints, which control inbound access to a resource, VNet Integration is about a service's outbound reach.

VPN Gateway.

A managed gateway providing an encrypted site to site or point to site connection between Azure and an on premises network (or another cloud) over the public internet, the lower cost, higher latency alternative to ExpressRoute's dedicated private circuit.

Data & storage.

Access Tier (Hot / Cool / Archive).

The storage cost/retrieval latency tradeoff dial for Blob Storage, Hot for frequently accessed data, Cool for infrequent access with a minimum storage duration penalty for early deletion, Archive for rarely accessed data with hours long rehydration time before it's readable again. The mistake is defaulting everything to Hot and paying for it, or archiving something that turns out to need occasional same day access.

Azure Cache for Redis.

A managed Redis service for caching and fast key value access, the default choice whenever a.NET app needs a distributed cache, session store, or rate limiter that plain in memory caching can't provide across multiple app instances (closest AWS analogue: ElastiCache for Redis).

Azure Data Factory (ADF).

A managed ETL/ELT orchestration service for building data pipelines that move and transform data between sources. It's fully supported with no announced retirement, but Microsoft's primary R&D investment has shifted to Fabric Data Factory, new capabilities (mirroring, copy jobs, enhanced monitoring) ship there, not backported to classic ADF. Don't call ADF "deprecated"; call it a mature point solution that's no longer where new features land.

Azure SQL Database.

Fully abstracted PaaS relational database, there's no "server" as a manageable OS concept, patching and HA are entirely Microsoft's problem, and it's the fastest path to production for a cloud native app with no on prem SQL Server feature dependencies. The default choice for a new.NET app's primary database absent a specific reason to pick Managed Instance or a VM.

Azure SQL Managed Instance.

PaaS, but single tenant with dedicated resources and near full SQL Server compatibility, SQL Agent, cross database queries, linked servers, making it the standard target for "lift and shift with minimal rework" migrations of an existing on prem SQL Server estate. Pick this over Azure SQL Database specifically when the app depends on instance level features Database doesn't expose.

Blob Storage.

Object storage for unstructured data, files, images, backups, logs, accessed over HTTP(S), the storage layer underneath a huge share of Azure services (App Service deployment packages, Function code, static website hosting, data lake storage). Supports the Hot/Cool/Archive tiers and redundancy options described above (closest AWS analogue: S3).

Cosmos DB.

A globally distributed, multi model NoSQL database with several consistency level choices (from strong to eventual) and multiple APIs (SQL/Core, MongoDB, Cassandra, Gremlin, Table) over the same underlying engine. Reach for it when an app needs low latency global distribution or a document/graph model, not as a default replacement for Azure SQL, since it trades relational guarantees and query flexibility for horizontal scale (closest AWS analogue: DynamoDB, though Cosmos DB's multi API and tunable consistency story is broader).

DTU vs vCore (purchasing models).

Two ways to buy Azure SQL Database compute: DTU bundles compute/storage/IO into one blended unit at a few fixed tiers, while vCore lets you choose compute and storage independently and maps more directly to on prem SQL Server licensing (useful for Azure Hybrid Benefit). vCore is generally the more flexible, more commonly recommended model for new deployments, but check current docs before assuming DTU has been retired outright, treat this pairing as a purchasing model choice to make explicitly, not a default.

Queue Storage.

Simple, high throughput message queuing within a Storage Account, a lighter weight alternative to a full messaging service, commonly used for decoupling a web app from background work it triggers. See the message queues guide for the broader queuing landscape and how this compares to dedicated messaging services.

Redundancy (LRS / ZRS / GRS / RA GRS).

The replication strategy for a Storage Account's durability: LRS copies data within one datacenter, ZRS spreads copies across availability zones in one region, GRS replicates to a paired region asynchronously, and RA GRS additionally allows read access to that secondary region's copy. Picking this is a real reliability/cost tradeoff, not a checkbox, GRS protects against a whole region loss that LRS and ZRS don't.

SAS (Shared Access Signature).

A signed URL granting time boxed, scope limited access to a storage resource (a specific blob, a whole container) without sharing the account's full key. The trend in 2026 is to prefer Entra ID data plane RBAC over SAS tokens where possible, since a leaked SAS token is a credential that's hard to revoke individually before it expires; SAS still has its place for scenarios like short lived, unauthenticated client uploads.

SQL Server on Azure VM.

Full IaaS, you own the OS, patching, backups, and HA configuration entirely yourself, in exchange for maximum control and compatibility with any SQL Server feature or version. The choice when a workload has dependencies (a specific SQL Server version, OS level integrations) that even Managed Instance can't satisfy.

Storage Account.

The top level container resource for Blob, Files, Queue, and Table storage, a single billing and management unit that groups these four services, with shared settings for redundancy and access tier. One app typically uses one or a few storage accounts across its blobs, queues, and tables rather than one per service (closest AWS analogue: no single one to one match, think of it as the umbrella over what S3, EFS, SQS, and DynamoDB each do separately).

Table Storage.

A simple, schemaless NoSQL key value/entity store within a Storage Account, cheaper and simpler than Cosmos DB's Table API, appropriate for high volume, simple lookup data that doesn't need Cosmos DB's global distribution or richer query model.

Azure Files.

Fully managed file shares accessible over the SMB or NFS protocol, mountable from Windows, Linux, or App Service instances like a network drive. The go to when an app or legacy workload genuinely needs a shared filesystem rather than object storage (closest AWS analogue: EFS or FSx).

Microsoft Fabric.

Microsoft's converged SaaS analytics platform, described by Microsoft as effectively "the next version of Synapse", unifying Power BI, Data Factory, Data Engineering, Data Science, and Real Time Intelligence workloads over a shared storage layer (OneLake). New data platform investment goes here, not into classic ADF or Synapse; a migration assistant for moving ADF/Synapse pipelines into Fabric entered public preview March 2026. Position it as an architectural evolution and platform level unification, not a like for like feature replacement of everything Synapse could do.

OneLake.

The single, tenant wide logical data lake underlying Microsoft Fabric, all Fabric workloads (Data Factory, Power BI, Data Engineering) read and write against this one shared storage layer instead of each workload provisioning its own storage, which is the core "unification" idea behind Fabric.

Azure Synapse Analytics.

Microsoft's prior generation big data analytics platform, combining data warehousing, big data (Spark) processing, and pipeline orchestration in one service. Still exists and is supported, but Fabric is positioned as its architectural successor and where new investment goes, don't call Synapse "deprecated," but expect it to be the thing an interviewer asks "are you familiar with where this is heading" about.

IaC & deployment.

Azure DevOps.

Microsoft's enterprise CI/CD and work tracking platform (Boards, Repos, Pipelines, Artifacts), actively maintained in 2026, not being retired in favor of GitHub. Microsoft's real posture is dual platform: GitHub gets the new AI native/open source investment, Azure DevOps stays the supported backbone for enterprise/hybrid pipeline workflows, which is exactly the kind of shop (regulated Wealth Management) still standardized on it. Specific narrow retirements to know: Public Projects retired (existing ones auto convert to private by 2027), Global Personal Access Tokens fully decommissioned Dec 1, 2026, and the Azure DevOps OIDC issuer for Workload Identity Federation service connections retiring July 1, 2027, none of that adds up to a platform wide sunset.

Azure Pipelines.

The CI/CD engine inside Azure DevOps, YAML defined build and release pipelines with stages, jobs, approvals, and service connections to external systems like Azure subscriptions. Functionally plays the same role GitHub Actions workflows play, just inside the Azure DevOps product rather than GitHub.

Bicep.

A domain specific language that compiles down to ARM JSON, and Microsoft's recommended authoring layer for native Azure deployments as of 2026, cleaner syntax than raw ARM JSON, first class support that tracks new Azure service GA dates closely, and What If support built in. The default choice for a team deploying only to Azure; Terraform remains the better call for multi cloud shops or ones already standardized on it.

Environment (deployment environment + approvals).

In both Azure Pipelines and GitHub Actions, a named deployment target (e.g., "production") that can carry required approval gates, branch restrictions, and its own secrets/variables, the mechanism that turns "deploy to prod" from a plain pipeline stage into a gated, auditable one. Skipping this and hard coding prod credentials into a pipeline variable group without environment scoped protection is a common regulated shop audit finding.

GitHub Actions.

GitHub's built in CI/CD, increasingly Microsoft's preferred platform for new, AI native tooling investment even though it's a separate product from Azure DevOps. Deploying to Azure from GitHub Actions should use Workload Identity Federation for the service connection rather than a stored client secret, matching the same modern pattern Azure DevOps is moving toward.

Incremental vs Complete (deployment mode).

Two modes for an ARM/Bicep deployment to a resource group: Incremental (the default) only adds/updates resources in the template and leaves anything else in the resource group untouched; Complete deletes any resource in the group that isn't in the template. The mistake that causes real incidents: running a Complete deployment against a resource group that has manually created or shared resources you forgot to include in the template.

Managed DevOps Pools.

A newer Azure DevOps feature for hosting self managed pipeline agents on Azure compute, including Spot VM backed pools for cost savings on non critical pipeline runs, evidence that Azure DevOps is still actively receiving new investment, not just legacy maintenance.

Service Connection.

An Azure DevOps object that stores the credential (or, in the modern pattern, the Workload Identity Federation trust) a pipeline uses to authenticate against an external system, most commonly an Azure subscription. Functionally the Azure DevOps equivalent of a GitHub Actions OIDC federated cloud credential.

Terraform (AzureRM provider).

HashiCorp's IaC tool, used against Azure via the AzureRM provider, the right choice for multi cloud shops or ones that already standardized tooling around Terraform, at the cost of the AzureRM provider sometimes lagging brand new Azure service launches by some weeks compared to Bicep, which tracks GA dates more closely.

What If.

A Bicep/ARM deployment preview command  that shows exactly what a deployment would create, modify, or delete before it actually runs, the practice that catches "wait, this Complete mode deployment is about to delete three resources I forgot about" before it happens instead of after.

Observability.

Action Group.

A reusable, named set of notification/automation actions (email, SMS, webhook, Logic App, Function) that an Azure Monitor alert rule triggers when it fires. Decoupling "what to alert on" (the alert rule) from "who/what to notify" (the action group) means one action group can be reused across many alert rules.

Alert Rule.

A condition defined against a metric, log query, or activity log event that, when breached, fires an alert and triggers an Action Group. The nuance worth knowing for an interview: alert rules can be based on near real time metrics (fast, coarse) or on scheduled log/KQL queries (slower, far more flexible in what they can express).

Application Insights.

The application performance monitoring (APM) layer of Azure Monitor, captures request rates, response times, dependency calls, exceptions, and custom telemetry from a running app, most commonly a.NET service via the Application Insights SDK or auto instrumentation. As of 2026 it's exclusively workspace based (its data lives inside a Log Analytics workspace); classic, non workspace based App Insights was fully retired February 29, 2024, so any material describing classic App Insights as current is out of date (closest AWS analogue: X Ray plus CloudWatch Application Insights, though the.NET native integration here is deeper).

Availability Test / Ping Test.

A synthetic monitoring check that Application Insights runs on a schedule against a public URL to verify the app is up and responding, alerting if it isn't. Specifically the classic "URL Ping Test" variant is retiring September 30, 2026, a narrow feature deprecation distinct from (and much later than) the classic vs workspace App Insights migration, which is already long done.

Azure Monitor.

The umbrella observability platform under which Application Insights, Log Analytics, metrics, and alerting all live, not a single tool you configure once, but the overall system whose pieces you assemble for a given monitoring need. When someone says "check Azure Monitor," they usually mean drilling into one of its specific sub tools (closest AWS analogue: CloudWatch, as the umbrella brand).

Distributed Tracing.

The practice of correlating a single logical request across multiple services (a web app calling an API calling a database) using a shared trace/operation ID, so a slow or failing request can be followed end to end instead of investigated one service's logs at a time. Application Insights does this automatically for many common.NET dependency calls via auto instrumentation, but custom or cross cutting async work often needs the trace context propagated manually.

KQL (Kusto Query Language).

The query language used against Log Analytics workspaces (and by extension, Application Insights data), a pipe based syntax (, ) distinct from SQL, purpose built for searching and aggregating large volumes of time stamped log/telemetry data. Genuinely worth practicing hands on before an interview; being able to write a real KQL query live is a strong signal.

Log Analytics Workspace.

The storage and query backend for logs and metrics across Azure Monitor and Application Insights, the thing you actually run KQL queries against. Modern (workspace based) Application Insights stores its telemetry inside one of these rather than in a standalone resource, which is the architectural change that made "workspace based" the qualifier worth knowing.

Metrics vs Logs vs Traces.

The three observability data types Azure Monitor deals with: metrics are numeric time series (cheap, fast, good for dashboards and near real time alerting), logs are structured/unstructured event records (richer, queryable via KQL, slightly higher latency), and traces are the distributed tracing spans tying a request together across services. Alert rules and dashboards should be matched to the right type, trying to alert in near real time off a slow log query is a common design mistake.

Sampling.

A cost/volume control in Application Insights that records only a statistically representative subset of telemetry rather than every single event, since capturing 100% of high volume traffic can get expensive and noisy. The tradeoff to know: aggressive sampling can hide rare but important errors if the sampling algorithm isn't adaptive to error rate spikes.

Workspace based Application Insights.

The current (and only, as of 2026) architecture for Application Insights, where telemetry data is stored inside a Log Analytics workspace rather than a standalone classic resource, enabling unified KQL querying across app telemetry and other log sources in the same workspace. This is simply "how Application Insights works now," not an optional mode to opt into.

Security & governance.

Blast Radius.

Not an Azure product term but the working concept behind most of Azure's security scoping advice, how much damage a compromised credential, an over broad role assignment, or a misconfigured resource can do. Per app/per environment Key Vaults, tightly scoped RBAC assignments, and platform/application landing zone separation are all blast radius limiting design choices, and naming the concept explicitly is a strong interview signal.

Cloud Adoption Framework (CAF).

Microsoft's prescriptive methodology for planning and governing an Azure estate at enterprise scale, structured as a lifecycle: Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage. The "Ready" stage is where landing zones (below) get defined, CAF is the framework a Wealth Management shop's platform team would already be operating under, even if no one calls it "CAF" out loud day to day.

Defender for Cloud.

Azure's cloud security posture management and workload protection service, surfaces misconfigurations, vulnerable resources, and active threats across subscriptions, and can enforce security recommendations via Azure Policy integration. The tool you'd point to when asked "how do you know if something in this subscription is misconfigured" (closest AWS analogue: Security Hub plus GuardDuty).

Key Vault.

A managed secrets/keys/certificates store, connection strings, API keys, TLS certs, that apps read from instead of hard coding secrets, ideally authenticating via managed identity rather than a stored access key. The AddAzureKeyVault.NET configuration provider maps vault secrets (e.g., ) straight into IConfiguration. Two easy to miss details worth knowing cold: a Key Vault firewall requires VNet integration/matching network rules for the calling app's managed identity to actually resolve secrets, and per app/per environment Key Vaults (rather than one shared vault) are the recommended pattern to limit blast radius (closest AWS analogue: Secrets Manager plus KMS, combined).

Landing Zone (platform vs application).

The CAF concept for how subscriptions are pre configured before workloads land in them: one platform landing zone (typically per tenant) handles shared concerns, identity, connectivity, central management, while one or more application/workload landing zones hold the actual apps, each inheriting the platform's governance via management group policy. Confusing "a landing zone" with "a single subscription" is the common mistake; a landing zone is really the whole governed pattern, not one box.

Policy Initiative.

A grouped bundle of individual Azure Policy definitions assigned together as one unit (e.g., a whole regulatory compliance initiative bundling dozens of individual policies), the practical unit you actually assign in a real enterprise, rather than assigning dozens of individual policies one at a time.

Azure Policy.

A governance service that evaluates resources against rules and can Audit (flag), Deny (block creation), or Deploy if not exists (auto remediate), typically assigned at a management group so it inherits down to every subscription beneath it. This is the enforcement arm that makes tagging discipline, allowed region lists, and "no public IP on this resource type" rules actually stick, rather than being tribal knowledge someone has to remember.

Well Architected Framework.

Microsoft's five pillar model for evaluating architecture tradeoffs: Reliability, Security, Cost Optimization, Operational Excellence, and Performance Efficiency, exactly five pillars; content claiming six is not Microsoft's official framework. Used less as a checklist and more as a structured way to articulate tradeoffs out loud ("this design favors Performance Efficiency at some cost to Cost Optimization, and here's why that's the right call for this workload").

Reliability & cost.

Autoscale.

Rules attached to a compute resource (App Service Plan, VMSS, Container Apps) that automatically add or remove instances based on a metric (CPU, queue length, HTTP concurrency) or a schedule. The mistake worth naming: setting scale out rules without matching scale in rules, which leaves a fleet artificially oversized (and overpriced) long after a load spike passes.

Availability Zone.

A physically separate datacenter (with independent power, cooling, and networking) within a region, deploying across multiple zones protects against a single datacenter failure without the latency and complexity of a multi region design. Not every region has availability zones, which is a real constraint on the reliability tier you can design for in a given region (closest AWS analogue: an Availability Zone, functionally almost identical).

Azure Hybrid Benefit.

A licensing benefit letting you apply existing on prem Windows Server or SQL Server licenses (with Software Assurance) toward the cost of Azure VMs, Azure SQL, or App Service, substantially reducing cloud cost for an enterprise that already owns those licenses. A real consideration in a Wealth Management shop's cost conversation if it's migrating existing SQL Server licensing into Azure rather than buying compute included pricing outright.

Composed SLA.

The practical (and often overlooked) fact that a system's real availability is the product of every dependency's individual SLA multiplied down the chain, three services each rated at 99.9% do not combine to 99.9%, they combine to something meaningfully lower. This is a standard interview probe for "have you actually reasoned about reliability at the system level" versus just quoting a single service's SLA number.

Region Pair.

Two specific regions Microsoft designates as paired for disaster recovery purposes (e.g., East US paired with West US), GRS storage replication and several DR services replicate specifically to a resource's paired region, and Microsoft sequences platform updates so paired regions aren't both updated simultaneously, reducing correlated failure risk.

Reservations (Reserved Instances).

Committing to 1 or 3 year usage of a specific VM size/region (or SQL/Cosmos DB capacity) in exchange for a substantial discount versus pay as you go, the tradeoff is locking in capacity and losing flexibility to resize or move, so this only makes sense once workload sizing is stable and well understood (closest AWS analogue: Reserved Instances/Savings Plans, conceptually near identical).

RTO / RPO.

Recovery Time Objective (how long can the system be down before it's unacceptable) and Recovery Point Objective (how much data loss, measured in time, is acceptable), the two numbers that should drive every disaster recovery design decision, rather than picking a DR pattern first and backing into whatever RTO/RPO it happens to deliver. A regulated Wealth Management shop will have hard, often externally imposed, numbers here.

Savings Plan.

A more flexible alternative to Reservations, commit to a fixed hourly spend rather than a specific VM size/region, and the discount applies automatically across whatever compute you actually run, at the cost of a somewhat smaller discount than a matched Reservation would give.

Spot VM.

Compute purchased at a steep discount from spare Azure capacity, with the catch that Azure can reclaim it with short notice when it needs the capacity back, appropriate only for interruption tolerant workloads (batch jobs, some CI agents, stateless scale out capacity) never for anything stateful or latency critical (closest AWS analogue: Spot Instances).

Migration & hybrid.

Azure Arc.

A service that extends Azure's management plane, RBAC, Azure Policy, monitoring, over resources that live outside Azure entirely: on prem servers, other clouds' VMs, Kubernetes clusters anywhere. Relevant to a hybrid enterprise that isn't moving 100% of its estate to Azure but still wants one consistent governance and observability story across what stays on prem and what moves.

Azure Migrate.

Microsoft's assessment and migration tooling for discovering an on prem estate (VMs, databases, web apps), sizing what it would cost and look like in Azure, and orchestrating the actual move, typically the first tool touched in a lift and shift engagement before any resources actually get created.

Lift and Shift.

The migration pattern of moving a workload to Azure with minimal or no re architecture, an on prem VM becomes an Azure VM, an on prem SQL Server becomes SQL Server on Azure VM or (with a bit more rework) Azure SQL Managed Instance. The fastest, lowest risk migration path, but it also carries forward whatever operational burden and inefficiency the on prem design already had, rather than capturing PaaS's cost/ops benefits.
