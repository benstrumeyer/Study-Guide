# Azure High-Level Lesson: The Whole Ladder in One Sitting

## Orientation

You already know cloud. You've shipped on AWS. You know what a VPC is, what IAM does, what an ALB is for. This file is not going to re-teach cloud computing — it's going to teach you Azure's *names* and *shapes*, because Azure will not use any of AWS's words, even when the underlying idea is nearly identical. Where a clean AWS analogue exists, it's named inline in a parenthetical, once, so you can hang the new label on a peg you already own. This is not an AWS-vs-Azure comparison guide — Azure is the subject, AWS is just your existing scaffolding.

The context that matters: you're aiming at a .NET Core / Azure Developer contract inside a Wealth Management shop. That means three things bias everything below. First, regulated-industry gravity — expect Key Vault, Azure Policy, and network isolation to matter more than they would at a scrappy startup. Second, .NET-native tooling — Azure and .NET are built by the same company, so the SDKs, the identity story (`DefaultAzureCredential`), and the deployment story (App Service, Azure DevOps) are unusually well-integrated compared to other clouds. Third, this is very likely a *brownfield* environment — existing subscriptions, existing landing zones, existing conventions you'll inherit rather than design. Lesson 10 is written specifically for that reality.

Ten parts follow, one per rung of the ladder, each a real teaching unit — intuition, mechanism, the thing you'd actually do. Read them in order once, then use the "how to use this on a call" section at the end as your live cheat sheet.

---

## Part 1 — The Resource Model and How You Touch Azure

### The hierarchy: four boxes nested inside each other

Everything in Azure lives inside a strict nesting: **Tenant → Management Group → Subscription → Resource Group → Resource**. Get this shape into your head first, because every permission, every policy, and every bill traces up this chain.

A **tenant** is your organization's identity boundary — one Microsoft Entra ID directory (see Part 2), created when your org first signed up for any Microsoft cloud service. There is exactly one root management group per tenant, automatically. You will rarely create or touch a tenant directly in day-to-day work; it's the outermost shell.

A **management group** is a pure governance container — it exists only to let policies and role assignments cascade down to everything beneath it. It cannot hold a resource directly (no clean AWS analogue; closest is applying a Service Control Policy across an AWS Organization — but SCPs are guardrails-only, while management groups also carry RBAC inheritance). A regulated shop typically has a small tree of these: something like a root, then "Platform" and "Landing Zones" branches, each subdivided further. You'll see this tree in Lesson 8 and Lesson 10 in more depth.

A **subscription** is the actual billing and scale boundary — think of it as the container that owns quota limits, cost reports, and often maps to an environment or a business unit (a "Prod" subscription, a "Dev" subscription). It's the closest Azure concept to an AWS *account*, though subscriptions are lighter-weight and org-designed to be plentiful — mature Azure estates often have dozens.

A **resource group** is the unit you'll interact with constantly. It's a logical bucket — no inherent network or security boundary — that groups resources meant to be managed and deleted together (there's no single clean AWS analogue; it's closest to a tag-scoped CloudFormation stack, minus the templated deployment semantics). Convention: one resource group per application per environment (`rg-claims-portal-prod`). Delete the resource group, and everything inside it goes with it — which makes it Azure's most dangerous "select all, delete" button and also its most useful cleanup tool for a throwaway dev environment.

A **resource** is the leaf: a specific VM, a specific Storage Account, a specific SQL Database. Every resource has a **Resource ID** — a fully qualified path that looks like `/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Storage/storageAccounts/{name}` — and that ID *is* the addressing scheme for RBAC scope, for policy scope, and for cross-resource references in templates. When you see a resource ID in a Bicep file or an error message, read it right to left: resource, resource group, subscription.

```mermaid
flowchart TD
    T[Tenant] --> MG[Management Group]
    MG --> S[Subscription]
    S --> RG[Resource Group]
    RG --> R1[Resource: VM]
    RG --> R2[Resource: Storage Account]
    RG --> R3[Resource: SQL Database]
```
*Caption: the one hierarchy every RBAC scope, policy assignment, and bill rolls up through.*

### ARM: the one control plane underneath everything

Whether you click in the Azure Portal, run `az` CLI commands, run Azure PowerShell cmdlets, or deploy a Bicep template, every single one of those paths ends up as an HTTPS call to the **Azure Resource Manager (ARM)** REST API. ARM is the single control plane for the entire platform — there is no back door where the Portal does something the CLI can't see or vice versa. This matters practically: if a colleague configured something by clicking around the Portal, you can always find the equivalent JSON by hitting "Export template" on that resource, or by querying its Resource ID directly with `az resource show`. Nothing is Portal-only.

ARM itself doesn't know how to create a "storage account" or a "virtual machine" — that knowledge lives in **Resource Providers**, each namespaced like `Microsoft.Compute`, `Microsoft.Storage`, `Microsoft.Sql`, `Microsoft.Web`. A resource provider is registered per-subscription (usually auto-registered on first use, but in a locked-down regulated subscription you may find yourself needing to explicitly `az provider register --namespace Microsoft.ContainerApps` before a new resource type will deploy). When a deployment fails with something like "the subscription is not registered for this resource type," this is the mechanism to think about.

### Regions and availability zones

A **region** is a geographic Azure datacenter cluster (East US, West Europe). Most regions with sufficient scale offer **availability zones** — physically separate datacenter groups within the region, each with independent power and networking, so a zone-level failure doesn't take down the whole region. Not every region has zones; when you're picking a region for a production regulated workload, checking zone support is a real design decision (Lesson 9 goes deep on this for SLA math). Some services also come in **paired regions** — a pre-defined partner region used for platform-level disaster recovery and staged rollout of Azure's own updates.

### How you actually touch it: three doors, one house

The **Azure Portal** is the GUI — fine for looking, dangerous as your only deployment method because it produces no repeatable artifact. The **Azure CLI** (`az`) is cross-platform, scriptable, and the most common day-to-day tool; commands read as `az <noun> <verb>`, e.g. `az group create --name rg-demo --location eastus`. **Azure PowerShell** (the `Az` module) does the same thing with PowerShell verbs and cmdlet naming (`New-AzResourceGroup`) — in a .NET/Windows shop you may find PowerShell is the house style, especially for Azure DevOps pipeline tasks. Pick whichever the team already uses; they're equally capable, just different syntax over the same ARM calls.

### Naming and tagging: the discipline that saves you later

Azure has real naming constraints (length limits, allowed characters, and critically — some resource types like Storage Accounts require *globally* unique names across all of Azure, not just your subscription). Microsoft publishes recommended abbreviations (`rg-` for resource group, `st` for storage account, `vnet-` for virtual network) and a scheme of `<resource-type>-<workload>-<environment>-<region>-<instance>`. In a regulated shop, expect this to be enforced by Azure Policy (Part 8), not just convention.

**Tags** are key-value metadata attached to almost any resource or resource group (`CostCenter: Wealth-Trading`, `Environment: Prod`, `Owner: team-claims`). Tags are how cost gets attributed when many teams share subscriptions, and how automated cleanup scripts identify what's safe to touch. Set tags at resource-group creation time and inherit them down where the platform allows — retrofitting tags across hundreds of orphaned resources is a real, no-fun task you want to avoid inheriting.

**Lesson file:** [L01 — The Resource Model and How You Touch Azure](./lessons/L01-resource-model-and-control-plane.md)

---

## Part 2 — Identity Is the Foundation: Entra ID, RBAC, and Managed Identities

### The rename you must get right

**Microsoft Entra ID** is the current name for what was Azure Active Directory (Azure AD) until the 2023 rebrand. The underlying service, APIs, tokens, and configuration are unchanged — this was a naming and branding shift, not a re-architecture. Saying "Azure AD" in an interview in 2026 reads as dated. Also know that "Microsoft Entra" is now an *umbrella* brand covering a family of identity and network-access products (Entra ID, Entra ID Governance, Entra Permissions Management, Entra Private Access, and more) — Entra ID is one product under that umbrella, the directory service specifically, not a synonym for the whole family. In casual conversation people say "Entra ID" or just "Entra" for the directory; be precise on a call.

Every tenant (Part 1) is backed by exactly one Entra ID directory. Users, groups, and registered applications all live here. This is the identity plane every other Azure security concept is built on top of.

### App registrations, service principals, and the app/SP split

When an *application* (not a human) needs to authenticate to Azure — a web API calling another API, a CI pipeline calling ARM — you register it in Entra ID as an **App Registration**, which defines its identity, its required permissions (scopes), and how it proves who it is (a client secret or certificate). The App Registration itself is a template; the actual security-principal object that gets granted permissions in a given tenant is the **Service Principal** — think of the App Registration as the class and the Service Principal as the instance. In a multi-tenant SaaS scenario a single App Registration can spawn a Service Principal in each customer tenant that installs it; in the far more common single-tenant enterprise case, you'll mostly experience the two as one unit and not dwell on the distinction — until you hit a bug where an app works in one tenant and not another, at which point the split explains why.

### RBAC: roles assigned at a scope, and inheritance flows down

Azure's **Role-Based Access Control (RBAC)** grants a security principal (a user, a group, a service principal, or a managed identity) a **role** (a bundle of permitted actions — `Reader`, `Contributor`, `Owner`, or a fine-grained built-in like `Storage Blob Data Contributor`) at a **scope** (any node in the Part 1 hierarchy: management group, subscription, resource group, or a single resource). The critical mechanic: permissions granted at a higher scope flow down automatically. Grant `Contributor` at the subscription, and it applies to every resource group and resource beneath it, with no separate step. This is exactly why the management-group tree exists — assign a security-relevant role once at the top of a branch, and every subscription under it inherits it, no per-subscription repetition.

This inheritance is a common real-world debugging trap: someone can't understand why they have access to a resource nobody granted them access to directly — check every scope above it in the chain, because one of them is where the grant actually lives.

### Control plane vs. data plane — the split that trips people up

This is one of the more important Azure-specific mental models. The **control plane** is "can you manage the *existence and configuration* of the resource" — create a Storage Account, change its SKU, delete it — and it's governed by ARM-level RBAC roles like `Contributor`. The **data plane** is "can you read/write the *data inside* the resource" — read a blob, run a SQL query — and for many services this is governed by a *separate* set of data-plane RBAC roles (`Storage Blob Data Reader`, `Key Vault Secrets User`) or by the resource's own auth mechanism entirely. Having `Contributor` on a Storage Account does **not** automatically let you read the blobs inside it if the account is configured for Entra-based data-plane auth — control-plane access and data-plane access are deliberately decoupled. When someone says "I have Owner on the resource group but I can't read the secret," this split is almost always the answer.

### Managed identities: the credential you never see

A **managed identity** is an identity Azure automatically creates and manages *for a resource* (an App Service, a Function App, a VM) so that resource can authenticate to other Azure services without you ever handling a stored secret. There are two flavors: a **system-assigned** managed identity is created and destroyed with the lifecycle of that one resource (one-to-one, dies when the resource is deleted); a **user-assigned** managed identity is a standalone Azure resource in its own right that you can attach to multiple resources at once and manage independently of any of their lifecycles. Choose system-assigned for the simple case of "this one App Service needs to read this one Key Vault." Choose user-assigned when several resources need to share the same identity and permission set, or when you need the identity to outlive any single resource's redeploy.

In .NET code, the way you actually consume this is `DefaultAzureCredential` from the `Azure.Identity` package — it's a credential-chain object that tries a sequence of authentication methods (environment variables, managed identity, Visual Studio sign-in, Azure CLI sign-in, and more) until one succeeds. This is what lets the exact same code authenticate via your developer identity on your laptop and via the App Service's managed identity once deployed, with zero branching logic:

```csharp
var credential = new DefaultAzureCredential();
var client = new SecretClient(new Uri("https://myvault.vault.azure.net/"), credential);
```

Worth knowing for production hardening: `DefaultAzureCredential`'s convenience comes from probing multiple credential sources in sequence, which adds latency and a sliver of ambiguity about which credential actually got used. Production code sometimes pins directly to `ManagedIdentityCredential` once the deployment target is fixed, trading dev/prod code parity for a faster, unambiguous auth path.

**Lesson file:** [L02 — Identity Is the Foundation: Entra ID, RBAC, and Managed Identities](./lessons/L02-entra-id-and-managed-identities.md)

---

## Part 3 — Compute: The Menu, and How to Choose

Azure's compute menu is wide, and the honest skill here isn't memorizing every option — it's knowing which one a .NET web app or API actually lands on, and why.

### App Service: the default for a .NET web app or API

**App Service** is Azure's managed PaaS for web apps and APIs — you give it a container image or your published code, and it handles the OS, the runtime, patching, TLS, and scaling underneath (no clean single AWS analogue; closest is Elastic Beanstalk, though App Service is more deeply integrated with the rest of Azure's identity and networking story). You provision an **App Service Plan** first — this is the actual VM-backed capacity (a SKU and instance count) that one or more App Services then run on top of; multiple apps can share one plan to share cost, or each get their own plan for isolation.

Plan tiers run Free, Shared, Basic, Standard, and Premium (now at PremiumV4, the current top tier as of late 2025, alongside the still-common PremiumV3) — climbing tiers buys you more compute, custom domains, staging slots, autoscale, and VNet integration. For a Wealth Management .NET API this is very likely your default landing spot unless there's a specific reason to go lower-level.

**Deployment slots** are a genuinely excellent feature worth knowing cold: a slot is a fully live, separately-addressable copy of your app running under the same App Service Plan. You deploy your new build to a "staging" slot, smoke-test it against production data and production config, then **swap** — Azure re-routes traffic by swapping the slots' routing, essentially instantly, with the old production build now sitting in the staging slot as an instant rollback target. This is blue-green deployment as a built-in platform feature rather than something you build yourself.

### Azure Functions: event-driven and serverless, with a hosting-plan decision inside it

**Azure Functions** is Azure's serverless compute — you write a function, it runs in response to a trigger (HTTP request, queue message, timer, blob upload) and you don't manage any server at all in the simplest tier. But "Functions" isn't one hosting model — it's a function app running on top of one of several plan choices, and this is a real decision point: **Consumption** is the classic scale-to-zero, pay-per-execution plan (its Linux variant is retiring in 2028, migrating toward Flex); **Flex Consumption** is Microsoft's current recommended default for new serverless workloads — it adds private networking support, per-instance memory sizing, and always-ready instances to cut cold-start latency, while keeping scale-to-zero economics; **Premium** gives you pre-warmed instances, much longer execution limits, and full VNet integration for latency- or network-sensitive work; **Dedicated** runs functions on a regular App Service Plan when you want them co-located with predictable capacity you already own; and **Container Apps**-hosted Functions run inside Container Apps' environment when that's already your platform of choice. For a fresh 2026 project, default to Flex Consumption unless you have a specific reason (existing VNet-integration setup, predictable steady load) to pick something else.

### Container Apps: managed Kubernetes-flavored compute without owning Kubernetes

**Azure Container Apps** runs containers with Kubernetes-style concepts — revisions, scaling rules, service discovery, Dapr integration — without you ever touching a Kubernetes API or managing nodes (closest AWS analogue is Fargate: containers without cluster management, though Container Apps' scaling model and Dapr integration go further than Fargate does out of the box). It comes in two plan types: **Consumption**, serverless and scale-to-zero like Functions' Consumption plan, billed per-use; and a **Dedicated** plan for workloads that want reserved, predictable capacity instead of pure pay-per-use. This is a strong fit for microservices or background workers that want container packaging without the operational weight of a full cluster.

### AKS: when you actually need Kubernetes

**Azure Kubernetes Service (AKS)** is managed Kubernetes — Azure runs the control plane, you manage the node pools and everything you deploy onto them. Reach for this when you genuinely need Kubernetes primitives (custom operators, complex multi-team multi-namespace governance, existing Helm-based tooling) rather than by default — it is real operational surface area compared to Container Apps, and a regulated shop adopting it takes on real ongoing platform-team responsibility.

### VMs and VMSS: full control, full ownership

**Virtual Machines** and **Virtual Machine Scale Sets (VMSS)** are Azure's IaaS floor — you own the OS, patching, and everything above it, in exchange for maximum compatibility and control (direct AWS EC2 / Auto Scaling Group analogue). This is where SQL Server on Azure VM (Part 5) lives, and where you land when a workload genuinely can't be re-platformed onto PaaS — a legacy Windows service with hard OS dependencies, for instance.

```mermaid
flowchart LR
    A[.NET web app or API] --> B{Needs full OS control?}
    B -- yes --> VM[VMs / VMSS]
    B -- no --> C{Event-driven, bursty?}
    C -- yes --> F[Azure Functions - Flex Consumption default]
    C -- no --> D{Already containerized?}
    D -- yes, need K8s primitives --> AKS[AKS]
    D -- yes, simpler --> CA[Container Apps]
    D -- no, standard web app --> AS[App Service]
```
*Caption: the practical decision path from "I have a .NET workload" to a compute choice.*

**Lesson file:** [L03 — Compute: The Menu, and How to Choose](./lessons/L03-compute-menu-and-how-to-choose.md)

---

## Part 4 — Networking and Private Connectivity

### VNets and subnets: your private address space

A **Virtual Network (VNet)** is your isolated private IP address space in Azure (direct AWS VPC analogue), carved into **subnets** the same way you'd expect. **Network Security Groups (NSGs)** are stateful allow/deny rule sets attached to a subnet or a network interface — Azure's security-group-and-NACL equivalent rolled into one construct rather than AWS's two-tier split.

### The real conceptual leap: how PaaS services get *into* your private network

Here's where Azure's networking story diverges meaningfully from an IaaS-first mental model, because most of what you'll deploy is PaaS (App Service, Storage, SQL Database) — services that live *outside* your VNet by default, reachable over the public internet unless you deliberately pull them in. There are two mechanisms for that, and confusing them is a common and costly mistake:

A **service endpoint** extends your VNet's identity to a PaaS service over Azure's backbone network — traffic still ultimately reaches the service's public endpoint, but it's restricted to originating from your VNet and never crosses the open internet. It's a firewall-rule-level improvement, not a network topology change.

A **Private Endpoint** (built on **Private Link**) is fundamentally different: it provisions an actual network interface with a private IP address *inside your VNet*, and that private IP maps directly to the specific PaaS resource instance. The service's public endpoint can then be disabled entirely. This is the pattern a regulated shop wants for anything holding sensitive data — Key Vault, SQL Database, Storage — because it removes the public attack surface, not just restricts who's allowed at it. Pair this with a **Private DNS zone** (linked to your VNet) so that the service's normal hostname resolves to the private IP instead of its public one — without this DNS piece your app code still thinks it's talking to a public endpoint even though a private path now also exists, and can end up routing the wrong way.

**VNet integration** (distinct from Private Endpoints) is the mechanism that lets compute *inside* App Service or Functions — which, remember, is platform-managed infrastructure outside your VNet — route its *outbound* traffic through your VNet, so it can reach resources behind Private Endpoints or on-prem systems over a VPN. Private Endpoints control inbound reachability to a service; VNet integration controls where your PaaS compute's outbound calls go. You typically need both configured together for a fully private App-Service-to-SQL-Database path.

### Load balancing and edge, three layers deep

**Azure Load Balancer** operates at layer 4 (TCP/UDP) — fast, protocol-unaware, regional. **Application Gateway** operates at layer 7 (HTTP/HTTPS) — path-based routing, SSL termination, and it can run as a **Web Application Firewall (WAF)** to filter malicious request patterns, scoped to a region. **Azure Front Door** is Azure's global edge and CDN layer — it sits in front of multiple regional backends, does global load balancing and failover, and can also run WAF rules at the edge before traffic ever reaches a region. The mental shorthand: Load Balancer for raw regional TCP, App Gateway for regional HTTP-aware routing, Front Door for global entry point plus CDN.

### Hybrid connectivity

**VPN Gateway** gives you an encrypted tunnel over the public internet between your VNet and an on-prem network or another VNet — cheaper, simpler, adequate for moderate throughput. **ExpressRoute** gives you a private, dedicated circuit through a connectivity provider that never touches the public internet at all — higher bandwidth, more predictable latency, and the expected choice for a Wealth Management shop's serious production hybrid connectivity, though it comes with real provisioning lead time and cost that VPN Gateway doesn't.

**Lesson file:** [L04 — Networking and Private Connectivity](./lessons/L04-networking-and-private-connectivity.md)

---

## Part 5 — Data and Storage: Storage Accounts, the Azure SQL Family, and Beyond

### Storage Accounts: one resource, four services underneath

A **Storage Account** is the umbrella resource that provisions up to four sub-services: **Blob** storage (unstructured object storage — the direct S3 analogue), **Files** (fully managed SMB/NFS file shares you can mount like a network drive — no clean single AWS analogue; closest is EFS but with native SMB support), **Queue** storage (simple, cheap message queuing — a lighter-weight cousin of SQS, see Part 6/message-queue guides for when you'd reach for a fuller message-broker service instead), and **Table** storage (a NoSQL key-value store, DynamoDB's simpler cousin).

Blob storage has **access tiers** — Hot, Cool, Cold, and Archive — trading storage cost against retrieval cost and latency; archive tier is dramatically cheaper to store in exchange for rehydration taking hours, which matters for anything with a compliance-driven long-term retention requirement (very relevant in Wealth Management). Storage Accounts also have **redundancy** options that trade cost for durability and availability scope: **LRS** (Locally Redundant Storage, copies within one datacenter), **ZRS** (Zone-Redundant, copies across availability zones in one region), **GRS**/**GZRS** (Geo-Redundant, adds asynchronous replication to a paired region), and **RA-GRS**/**RA-GZRS** which additionally allow read access to that secondary region's copy.

Authentication to blob data has two real paths, and the direction of travel matters for an interview answer: **Shared Access Signatures (SAS)** are time-boxed, scope-limited tokens baked into a URL — simple, but a leaked SAS token is a live credential until it expires, with no per-identity audit trail. The modern preferred path is **Entra ID data-plane RBAC** — granting a managed identity or user a role like `Storage Blob Data Contributor` scoped to the account or even a container, so access is tied to a real identity, is centrally revocable, and shows up in Entra's audit logs. Default to Entra RBAC for anything new; treat SAS tokens as a narrow tool for cases like handing a short-lived signed URL to an external, non-Azure-identity consumer.

### The Azure SQL family: three distinct products, not three tiers of the same thing

This is a durable, real distinction, not marketing fluff, and it comes up constantly in a .NET shop:

**Azure SQL Database** is fully abstracted PaaS — there's no "server" you manage as an OS concept at all, just a database endpoint. Fastest path to production, best fit for a cloud-native app with no dependency on on-prem-SQL-Server-specific features like SQL Agent jobs or cross-database queries.

**Azure SQL Managed Instance** is also PaaS, but single-tenant with dedicated underlying resources, and it offers near-full SQL Server compatibility — SQL Agent, cross-database queries, linked servers, the works. This is the standard target when migrating an existing on-prem SQL Server database with minimal rework; if a Wealth Management shop is mid-migration off legacy on-prem SQL Server, expect Managed Instance to be the destination, not SQL Database.

**SQL Server on Azure VM** is full IaaS — you own the OS, patching, backups, and HA configuration yourself, on top of a VM. Maximum control and compatibility, maximum operational burden. Reach for this only when even Managed Instance's compatibility ceiling isn't enough.

```mermaid
flowchart TD
    Q{Migrating existing on-prem SQL Server?}
    Q -- no, cloud-native --> SQLDB[Azure SQL Database]
    Q -- yes, needs Agent/linked servers/cross-db --> MI[SQL Managed Instance]
    Q -- yes, needs total OS-level control --> VM[SQL Server on Azure VM]
```
*Caption: the three-way SQL family choice, framed as a migration decision.*

### Beyond relational: Cosmos DB and Cache for Redis

**Azure Cosmos DB** is a globally distributed, multi-model NoSQL database with tunable consistency levels and multiple API surfaces (SQL/Core, MongoDB-compatible, Cassandra-compatible, and more) — reach for it when you need global low-latency reads/writes across regions or a flexible document model, not as a default replacement for relational data. **Azure Cache for Redis** is managed Redis — the standard choice for a distributed cache, session store, or rate-limiter in front of a .NET app (see this library's caching guide for general Redis patterns that apply unchanged here).

### Where ADF, Synapse, and Fabric sit — don't call any of them dead

**Azure Data Factory (ADF)** is a point-solution ETL/ELT orchestration service — still fully supported and sold, but receiving essentially no new feature investment. **Microsoft Fabric** is where Microsoft's actual R&D investment has gone since mid-2024 — a converged SaaS analytics platform (internally described by a Microsoft VP as effectively "the next version of Synapse," an evolution rather than a like-for-like swap) unifying Power BI, Data Factory, Data Engineering, Data Science, and Real-Time Intelligence workloads over a shared storage layer called OneLake. Fabric Data Factory is the module inside Fabric that inherits ADF's job but gets the new capabilities (mirroring, copy jobs, enhanced monitoring) that classic ADF does not. The correct framing for an interview: don't say ADF or Synapse are deprecated — say new investment goes to Fabric, and if you're greenfield-designing a new data platform today, Fabric is where you'd start.

**Lesson file:** [L05 — Data and Storage](./lessons/L05-data-and-storage.md)

---

## Part 6 — Infrastructure as Code and Deployment

### Three authoring layers for the same underlying ARM engine

Every IaC path in Azure ultimately compiles down to and is executed by the same ARM engine from Part 1 — the choice is which authoring language you write in.

**ARM JSON templates** are the original, raw format ARM understands natively. Still fully supported, not deprecated — but verbose, hard to hand-write, and not something you'd choose to author fresh today; you'll mostly meet it as the compiled output of something else, or in an old codebase.

**Bicep** is Microsoft's own domain-specific language that compiles down to ARM JSON, and it is now the explicitly recommended authoring layer for native ARM deployments — far more concise than JSON, with real type-checking, modules, and first-class support that tends to land for brand-new Azure resource types closest to their GA date, because Bicep and ARM ship from the same team. A minimal Bicep resource block:

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: 'stclaimsportalprod'
  location: resourceGroup().location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
}
```

**Terraform**, via the AzureRM provider, is the choice for multi-cloud shops or orgs that already standardized on Terraform elsewhere — it manages Azure and other providers through one consistent workflow and state model. The honest tradeoff: the AzureRM provider can lag behind brand-new Azure service launches by some weeks compared to Bicep, since it's built and maintained on a different cadence than Azure's own tooling.

Interview-ready framing: Bicep for an Azure-only team wanting day-one support for new Azure resources; Terraform for multi-cloud or existing organizational standardization; raw ARM JSON is legacy-but-supported, not something you'd hand-author new.

### Incremental vs. complete deployment mode, and what-if

ARM deployments run in one of two modes. **Incremental** (the default) adds or updates the resources defined in your template but leaves any *other* existing resources in the resource group untouched. **Complete** mode does the opposite — anything in the resource group *not* described in your template gets deleted. Complete mode is powerful for true declarative-state enforcement and genuinely dangerous if your template is incomplete; running `az deployment group create` with `--mode Complete` against a resource group that has manually-created resources you forgot to codify will delete them.

The safety net is `--what-if` (or the Bicep/Terraform equivalent plan step) — it dry-runs the deployment and reports exactly what would be created, modified, or deleted, without touching anything. Never run a Complete-mode deployment against a shared or production resource group without a what-if pass first; treat this as close to a non-negotiable habit.

### CI/CD: Azure DevOps and GitHub Actions, both real, both current

**Azure DevOps Pipelines** is Microsoft's own CI/CD platform, and — despite periodic speculation — it is not being retired or deprecated in favor of GitHub. Microsoft's actual posture is a genuine dual-platform strategy: GitHub gets the newest AI-native tooling investment and is positioned as the open-source-facing hub, while Azure DevOps remains the supported enterprise/hybrid pipeline backbone, still receiving real features (Managed DevOps Pools with Spot-VM-backed agent cost savings, for one). In a Wealth Management enterprise shop, expect Azure DevOps Pipelines to be the incumbent, not something being phased out.

That said, there are real, specific, narrow deprecations worth knowing so you're not caught flat-footed: Public Projects are retired (existing ones auto-convert to private by 2027); **Global Personal Access Tokens are fully decommissioned December 1, 2026** — meaning by the time you're likely interviewing, any legacy pipeline still authenticating with a global PAT is already broken or urgently needs migrating to scoped PATs or, better, Entra Workload Identity Federation; and the Azure DevOps issuer specifically inside Workload Identity Federation service connections is retiring July 1, 2027.

**GitHub Actions** is the alternative — YAML-defined workflows triggered on repo events, deeply integrated if the code already lives in GitHub. Functionally, both platforms do the same job (build, test, deploy) — the choice is usually inherited from wherever the org's source code already lives and what its enterprise agreement covers, not a from-scratch technical decision you'll make yourself.

### Service connections and Workload Identity Federation — the auth story for pipelines

However you deploy, your pipeline needs its own identity to authenticate to Azure — in Azure DevOps this is called a **service connection**, in GitHub Actions it's an equivalent secret/OIDC configuration. The modern pattern, and the one to describe if asked, is **Workload Identity Federation**: instead of storing a long-lived client secret or certificate as a pipeline secret, the pipeline presents a short-lived OIDC token issued by the CI platform itself, and Entra ID trusts that token (via a federated credential configured on the App Registration) to issue a real Azure access token on the fly. No long-lived secret ever sits in the pipeline's secret store waiting to be leaked or rotated. This directly supersedes the old pattern of storing a service-principal client secret as a pipeline variable, and pairs conceptually with the managed-identity story from Part 2 — same "no stored credential" philosophy, applied to CI instead of runtime.

**Environments** in either platform are named deployment targets (Dev, Staging, Prod) that can carry their own required **approvals** — a human gate before a pipeline is allowed to promote into that environment, which in a regulated shop is usually a hard compliance requirement for the production environment specifically, not optional process theater.

**Lesson file:** [L06 — Infrastructure as Code and Deployment](./lessons/L06-iac-and-deployment.md)

---

## Part 7 — Observability: Azure Monitor, Application Insights, and KQL

### The three-layer relationship: Monitor, Log Analytics, App Insights

**Azure Monitor** is the umbrella platform for all observability in Azure — metrics, logs, alerts, dashboards all live under this name. Underneath it, **Log Analytics** is the actual query-and-storage backend: a workspace holds structured log data queried with Kusto Query Language (KQL). **Application Insights** is the application-performance-monitoring layer specifically — request rates, dependency calls, exceptions, custom telemetry from your .NET code — and the important current-state fact is that modern Application Insights is **workspace-based**: its telemetry data physically lives inside a Log Analytics workspace rather than a separate standalone resource. Classic (non-workspace-based) Application Insights was fully retired February 29, 2024 — that's long-settled history by 2026, not an open transition, so any material describing classic App Insights as current or "retiring soon" is out of date and you should correct that instinct if it surfaces. (Separately, and much narrower: Application Insights *URL Ping Tests* specifically are retiring September 30, 2026 — a small feature deprecation, don't conflate it with the classic-to-workspace migration.)

Practical upshot: because App Insights telemetry lives in a Log Analytics workspace, you query your application traces with the exact same KQL you'd use for VM logs or any other Monitor data source — one query language across the whole observability surface.

### Metrics, logs, and traces — different shapes, different questions

**Metrics** are numeric time-series data (CPU percent, request count) — cheap, fast, good for dashboards and simple threshold alerts. **Logs** are structured, queryable records of discrete events — an exception, a specific HTTP request with its full property set — good for "what exactly happened" investigation. **Distributed traces** stitch together the causal chain of calls across services for one logical operation (an incoming request that calls three downstream APIs and a database) — good for "where did the latency actually happen" across a service boundary, which matters once your .NET app isn't a monolith anymore.

### KQL: the query language you'll actually write

Kusto Query Language reads like a pipeline — start with a table, pipe (`|`) through filters and transformations, left to right. It is genuinely worth being comfortable writing a few of these live in an interview:

```kusto
requests
| where timestamp > ago(1h)
| where success == false
| summarize FailCount = count() by resultCode, bin(timestamp, 5m)
| order by timestamp desc
```

That query pulls failed HTTP requests from the last hour, buckets them into five-minute windows, and counts failures by status code — a completely realistic "what just broke" first query. A dependency-latency variant:

```kusto
dependencies
| where timestamp > ago(30m)
| where target == "sql-claims-prod"
| summarize avg(duration), percentile(duration, 95) by bin(timestamp, 1m)
```

### Sampling — because 100% telemetry doesn't scale

At real production volume, capturing every single request's full telemetry gets expensive and can even distort performance by adding overhead to every request. Application Insights supports **sampling** — capturing a representative percentage of telemetry (adaptive sampling adjusts the rate automatically based on volume) while preserving statistically valid aggregate metrics. The tradeoff to be honest about in an interview: sampling means you might not have the exact trace for one specific rare failed request, only a statistical picture — for anything with an audit or compliance requirement to retain every single event, you'd need to say so explicitly and potentially exempt certain telemetry from sampling.

### Alerts and action groups

An **alert rule** watches a metric or a log query against a threshold or condition. When it fires, it doesn't take action directly itself — it triggers an **action group**, a reusable, named bundle of response actions (email, SMS, a webhook, an Azure Function, paging via a third-party incident tool). Decoupling the alert condition from the response action means the same action group (say, "page the on-call engineer") can be wired to dozens of different alert rules without redefining the notification logic each time.

### Distributed tracing across .NET services

.NET's built-in `Activity`/`ActivitySource` APIs (the .NET implementation of the OpenTelemetry trace model — see this library's OpenTelemetry guide for the vendor-neutral standard underneath) integrate with the Application Insights SDK to automatically propagate a trace context across HTTP calls between your services, so a single logical request shows up as one connected trace in App Insights even as it crosses process and service boundaries — the concrete mechanism behind "where did the latency actually happen" from above.

**Lesson file:** [L07 — Observability: Azure Monitor, Application Insights, and KQL](./lessons/L07-observability-and-kql.md)

---

## Part 8 — Security and Governance in a Regulated Shop

This is the rung where the Wealth Management framing matters most directly — everything here is the stuff an auditor asks about.

### Key Vault: where secrets, keys, and certificates actually live

**Azure Key Vault** stores secrets (connection strings, API keys), cryptographic keys, and TLS certificates, with access governed by the same RBAC model from Part 2, at the data-plane level specifically. The standard .NET pattern is to never hardcode a connection string or API key at all — instead, use the `AddAzureKeyVault()` configuration provider so vault secrets flow directly into `IConfiguration` at startup, addressed via naming conventions like `ConnectionStrings--Sql` mapping onto the nested `ConnectionStrings:Sql` config key your code already expects. Combined with a managed identity (Part 2) authenticating via `DefaultAzureCredential`, your app never holds a Key Vault credential in source, config file, or environment variable at all — the identity *is* the credential, and it's rotated and revoked entirely inside Entra.

A real operational nuance: if the Key Vault itself has network firewall rules restricting which networks can reach it, your app's managed identity needs its traffic actually routed through an allowed network path (VNet integration, from Part 4) to resolve secrets at all — a Key Vault firewall and an app's outbound network path have to agree, or you get an access-denied error that looks like an RBAC problem but is actually a networking one. Also standard practice in a regulated shop: per-application, per-environment Key Vaults rather than one shared vault for everything, specifically to limit blast radius if any single vault or its access policy is ever misconfigured.

For SQL specifically, `Microsoft.Data.SqlClient` supports Entra/Active-Directory token-based authentication using the same managed identity — meaning your app can authenticate to Azure SQL Database with zero stored SQL connection-string password at all, closing one more class of leaked-credential risk entirely.

### Azure Policy: governance as code, enforced not just documented

**Azure Policy** lets you define rules ("every Storage Account must have public network access disabled," "every resource must carry a `CostCenter` tag") and assign them at any scope in the Part 1 hierarchy — typically at a management group so the rule applies across every subscription beneath it. Each policy has an **effect**: `Deny` blocks a non-compliant deployment outright; `Audit` lets it through but flags it as non-compliant in reporting; `DeployIfNotExists`/`Modify` can actively remediate — e.g., automatically attaching a required diagnostic setting to any new resource that doesn't have one. This is the enforcement mechanism behind naming conventions and network-isolation rules that would otherwise just be a wiki page nobody reads — in a regulated shop, expect Policy, not a style guide, to be what actually stops a non-compliant resource from ever getting created.

### Cloud Adoption Framework and landing zones

The **Cloud Adoption Framework (CAF)** is Microsoft's prescriptive lifecycle for how an organization adopts Azure at scale: Strategy → Plan → Ready → Adopt → Govern → Secure → Manage. The **landing zone** concept lives inside the "Ready" stage, and the split to know is: one **platform landing zone** per tenant (typically singular) handling shared platform concerns — identity, connectivity, central logging, management — plus multiple **application landing zones**, one or more per individual workload, that consume what the platform landing zone provides rather than re-implementing it. When you join an existing Azure estate, you are almost always being handed an application landing zone that already inherits identity, networking, and policy from a platform landing zone someone else owns — Lesson 10 leans on this directly.

### Defender for Cloud

**Microsoft Defender for Cloud** is Azure's cloud security posture management and workload-protection layer — it continuously assesses resource configuration against security best practices (a secure score), and its paid plans add active threat detection for specific workload types (VMs, SQL, Storage, Containers). In a regulated shop, expect Defender for Cloud's compliance dashboard to be a direct input to audit and compliance reporting, not just an engineering-facing tool.

### The compliance posture, in one sentence

Network isolation (Part 4's Private Endpoints), identity-based access with no stored secrets (Key Vault plus managed identities), and enforced-not-just-documented governance (Policy) are the three legs that together let a regulated org actually answer "how do you know nobody can reach this data who shouldn't" — and that sentence is a genuinely good one to have ready verbatim for an interview.

**Lesson file:** [L08 — Security and Governance in a Regulated Shop](./lessons/L08-security-and-governance.md)

---

## Part 9 — Reliability, Scale, and Cost

### Composed SLAs: multiplication, not addition, and it gets ugly fast

Azure publishes an individual **Service Level Agreement (SLA)** per service — App Service at some percentage, SQL Database at another, Storage at another. The mistake to never make out loud in an interview: assuming your *application's* effective uptime equals whichever single dependency has the worst number. When a request has to succeed through multiple dependencies in sequence, the composed availability is the *product* of each dependency's uptime fraction, not the minimum. Three dependencies each individually rated at 99.9% doesn't compose to 99.9% — it compounds down, and the more services in the critical path, the further the real number drifts from any one of their individual published numbers. This is precisely why architects fight to minimize the number of hard dependencies in a request's critical path, and why redundant/parallel paths (multiple zones, retries with fallback) claw availability back up rather than accepting the naive multiplication.

### Availability zones vs. region pairs — two different failure radii

**Availability zones** (Part 1) protect against a datacenter-level failure within one region — deploy across zones for durability without adding cross-region latency or data-residency complexity. **Region pairs** (also Part 1) protect against an entire region going down — genuinely rare, but the honest disaster-recovery conversation for anything with a serious compliance mandate has to at least name this tier, even if the actual business decision is "we accept zone-level redundancy only, region failover is out of scope for this workload."

### DR patterns and RTO/RPO — the vocabulary that actually gets asked

**RTO (Recovery Time Objective)** is how long you can tolerate being down. **RPO (Recovery Point Objective)** is how much data you can tolerate losing, measured in time — an RPO of 15 minutes means your worst acceptable case is losing the last 15 minutes of writes. These two numbers, not vague language like "highly available," are what a real DR conversation is built around, and a Wealth Management shop's compliance requirements likely dictate hard numbers here rather than leaving them as an engineering nice-to-have. DR patterns range from cheapest-and-slowest to fastest-and-most-expensive: **backup-and-restore** (cheap, slow — hours-scale RTO), **pilot light** (minimal standby infrastructure kept warm, scaled up on failover), **warm standby** (a smaller-scale but fully running secondary, scaled up on failover), and **active-active** (both regions fully live simultaneously, fastest RTO, most expensive and most operationally complex to keep consistent).

### Autoscale — reactive to load, not fixed capacity

Azure's autoscale rules let a compute resource (App Service, VMSS, Container Apps) add or remove instances based on a metric threshold (CPU above X for Y minutes, queue depth above Z) rather than running fixed capacity sized for peak load year-round. Getting the scale-out and scale-in thresholds right — including a cooldown period so it doesn't thrash — is a real tuning exercise, not a set-and-forget checkbox.

### Cost levers: reservations, savings plans, Spot, and Hybrid Benefit

Keep every cost conversation qualitative — no specific dollar figures, but the shape of each lever matters. **Reserved Instances** commit to a specific VM size/region for a one- or three-year term in exchange for a substantial discount versus pay-as-you-go — the tradeoff is flexibility, since you're locked into that shape of capacity. **Savings Plans** commit to a spend *amount* per hour rather than a specific VM shape, trading a slightly smaller discount for the flexibility to shift which resources that commitment applies to. **Spot VMs** offer steep discounts on spare Azure capacity that can be reclaimed with short notice — a real fit for interruption-tolerant batch work, and notably the mechanism behind the Managed DevOps Pools cost savings mentioned in Part 6, but a poor fit for anything stateful or latency-sensitive. **Azure Hybrid Benefit** lets you apply existing on-prem Windows Server or SQL Server licenses (with Software Assurance) toward Azure compute costs — genuinely relevant for a Wealth Management shop migrating off an existing on-prem Microsoft-licensed estate, since it can meaningfully cut the cost of the SQL Managed Instance or SQL-on-VM path from Part 5.

### Reading a bill by tag

Because subscriptions and resource groups can span many teams, the tags from Part 1 are what actually make an Azure Cost Management report legible — filtering spend by `CostCenter` or `Environment` tag is how a shared platform team answers "which team is actually driving this month's spend," rather than everyone staring at one undifferentiated subscription-level total.

**Lesson file:** [L09 — Reliability, Scale, and Cost](./lessons/L09-reliability-scale-and-cost.md)

---

## Part 10 — Architect Judgment on an Unfamiliar Estate

This is the rung that matters most for how you'll actually spend week one in this role, so read it as practical instructions, not abstract theory.

### The Well-Architected Framework's five pillars, as a tradeoff instrument

Microsoft's Well-Architected Framework names exactly five pillars — **Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency** — and be precise about that number; some SEO-blog content inflates this to six, which is not Microsoft's official framework and will read as a factual slip if you repeat it. The pillars are genuinely useful as a *tradeoff* instrument, not a checklist to satisfy simultaneously: every real architecture decision trades one pillar against another (Private Endpoints buy Security at a Cost and Operational-Excellence complexity price; Spot VMs buy Cost Optimization at a Reliability price). When you're asked to justify a design choice, naming which pillar you're optimizing for and which you're consciously trading away is a stronger answer than claiming the choice is free.

### PaaS vs. IaaS as an organizational choice, not just a technical one

By this point in the guide you've seen the PaaS-vs-IaaS choice repeatedly (App Service vs. VMs, SQL Database vs. SQL-on-VM) — the thing worth naming explicitly here is that it's as much an *organizational* decision as a technical one. PaaS trades operational control for reduced ongoing ops burden — you're betting that your team's time is better spent on the application than on patching an OS. IaaS trades the reverse. In a regulated shop with an existing platform team that already owns patching and OS-hardening discipline, IaaS's downside is smaller than it would be at a lean startup with no dedicated ops function — the "right" answer genuinely depends on what the organization around you already looks like, not on some universal PaaS-is-always-better default.

### Subscription and landing-zone topology — what you're actually inheriting

Tie this back directly to Parts 1 and 8: a mature estate has a management-group tree, a platform landing zone providing shared identity/connectivity/logging, and one or more application landing zones per workload. Walking into an existing enterprise environment, your job in week one is to read that topology, not redesign it — find which management group and subscription your workload's resource groups sit in, find which Key Vault and identity setup you're expected to reuse versus which you're expected to provision fresh, and find which Azure Policy assignments are already constraining what you're allowed to deploy before you write a single line of Bicep. A surprising amount of "why won't this deploy" in a regulated brownfield estate traces back to a Policy assignment inherited from three management-group levels up that you didn't know existed.

### Migration-engagement realities

If any part of this role involves migrating existing on-prem SQL Server or legacy Windows workloads (plausible, given the Managed Instance and Hybrid Benefit context above), expect the real-world sequence to be: assess what's actually running and its true dependencies (often messier than any inventory doc claims), pick the SQL family member (Part 5) based on actual feature dependency not aspiration, size the landing zone and network path (Part 4) before touching data, and only then start moving data — with a genuine rollback plan, because "the migration window" in a regulated shop usually has compliance-mandated change-control wrapped around it, not just a maintenance window.

### Being useful in week one

Concretely: read the resource groups you'll own and their tags, find the management group above them and any Policy assignments in effect, confirm which Key Vault and managed identity setup already exists for your app versus what you'd need to provision, check whether Private Endpoints are already the norm for this estate's data services, and locate the existing Azure DevOps pipeline and its service-connection auth pattern before assuming you need to build any of it fresh. Every one of those checks maps directly onto a Part above — that mapping *is* the point of this guide.

**Lesson file:** [L10 — Architect Judgment on an Unfamiliar Estate](./lessons/L10-architect-judgment.md)

---

## How to Use This on a Call

If you're doing this as voice Q&A against this file while away from your desk, here's the practical drill:

**When asked "what's the Azure equivalent of X"** — resist reaching for a 1:1 mapping first. Say what Azure's version actually does, then note the AWS parallel briefly if one genuinely exists (many don't cleanly — resource groups and the control/data-plane split are Azure-native concepts with no clean AWS peer). The interviewer wants to hear you think in Azure's own model, not translate live.

**When asked an architecture question** — reach for Part 10's Well-Architected pillars as your structuring device: name what you're optimizing for, name what you're trading away, and you have a defensible answer even to a question you haven't seen before.

**When asked about identity or secrets** — the answer almost always routes through Part 2 and Part 8 together: Entra ID identity, a managed identity, `DefaultAzureCredential`, Key Vault, and RBAC at the right scope. This combination is the load-bearing pattern of the entire .NET-on-Azure security story, and naming all five pieces together in one answer signals real fluency fast.

**When asked about something you genuinely don't know** — say so plainly rather than guessing at a name. Azure's surface area is enormous and nobody working in it knows every service; what a senior engineer demonstrates instead is the reasoning path to find the answer (check the resource provider, check the scope in the hierarchy, check control-plane vs. data-plane) — and that reasoning path is what this whole file was built to give you.
