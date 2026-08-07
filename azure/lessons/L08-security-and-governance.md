# Security and Governance in a Regulated Shop

> In a Wealth Management shop, the resource model tells you where things live; governance tells you what they're allowed to do, and Key Vault + Defender tell you whether someone already broke the rules.

**Tier:** Advanced
**Lesson handle:** Given a subscription, write one Azure Policy definition that denies public network access on a storage account, assign it at a management group, show a non-compliant resource getting flagged, and wire a .NET app to pull its connection string from Key Vault via `DefaultAzureCredential` with zero secrets in `appsettings.json`.

## TL;DR

- **Key Vault** is where secrets, keys, and certificates live — the win for .NET isn't "a place to store passwords," it's that `AddAzureKeyVault()` plus a managed identity means your app authenticates to the vault with no credential at all in config, code, or environment variables.
- **Azure Policy** doesn't grant or deny access like RBAC — it evaluates resource properties against rules and takes an **effect** (Deny, Audit, Append, DeployIfNotExists, Modify) at create/update time or on a periodic compliance scan.
- Policy is assigned at a **scope** — management group, subscription, or resource group — and **inherits down**, the same way RBAC does; assign once at a management group and every subscription under it inherits the rule.
- The **Cloud Adoption Framework (CAF)** is Microsoft's prescriptive lifecycle (Strategy → Plan → Ready → Adopt → Govern → Secure → Manage) for taking an org into Azure at scale; the **landing zone** is the "Ready" stage's deliverable — a pre-provisioned, pre-governed environment workloads land into.
- A landing zone is never one thing: there's exactly one **platform landing zone** per tenant (identity, connectivity, management — the shared substrate) and N **application landing zones** (one or more per workload) that consume it.
- **Defender for Cloud** is Azure's cloud security posture management (CSPM) plus workload protection layer — it scores your posture (Secure Score), flags misconfigurations, and layers in threat detection (Defender plans) per resource type.
- Regulated shops (Wealth Management, in your case) layer network isolation — Private Endpoints, no public network access, VNet-restricted Key Vaults — on top of identity and policy, because auditors want to see that a *network path* to sensitive data doesn't exist, not just that a permission check would have blocked it.
- None of this replaces RBAC from L02 — Policy and RBAC are orthogonal: RBAC says *who can do what*, Policy says *what shapes of resource are allowed to exist*, and both apply simultaneously.

## Intuition

Think of a subscription as a construction site. **RBAC** is the ID badge system — it decides who's allowed through which gate and what tools they're allowed to sign out. That's a person-and-action question, and you already know it from L02.

**Azure Policy** is the building inspector who never sleeps. The inspector doesn't care who you are or whether your badge let you in — the inspector walks the site (continuously, not just once) and checks: is this wall the right thickness? Is this wiring up to code? Are there smoke detectors installed? If a wall doesn't meet code, the inspector can do one of several things depending on how strict the rule is: refuse to let the wall be built at all (**Deny**), let it be built but write it up on a violation report (**Audit**), automatically staple a smoke detector onto anything missing one (**DeployIfNotExists**), or quietly correct a property before the wall goes up (**Modify**). The inspector's authority is scoped — a city inspector's rules apply to every building in the city (management group), a building inspector's rules apply to just one site (subscription or resource group) — and city rules cascade down to every building regardless of what the site foreman wants.

**Key Vault** is the site's locked safe for the stuff that must never end up on a whiteboard anyone can photograph — the master keys, the alarm codes, the signed contracts. The old, bad way to work is: write the safe combination on a sticky note and tape it to the safe (a connection string in `appsettings.json`). The Azure-native way is: the safe has a biometric lock tied to *the building itself* — if you're standing inside this specific building (an Azure resource with a managed identity), the safe recognizes you and opens, no combination needed, no combination to leak.

**Cloud Adoption Framework and landing zones** are the difference between a construction site with a plan and a hundred contractors just showing up and building whatever they want on whatever land is free. CAF is the master plan: figure out why you're building (Strategy), what you're building (Plan), pour the foundation and utilities everyone shares — roads, power, water (the **platform landing zone**: identity, networking, logging, policy) — and only then let individual tenants build their own units on top (each **application landing zone**), each one wired into the shared utilities instead of running its own generator and well.

**Defender for Cloud** is the building's ongoing insurance inspector plus its alarm monitoring service combined — it doesn't just check code compliance once, it gives you a running score of how insurable the building is (Secure Score) and it watches for someone actually trying to break in right now (threat detection).

## What's actually happening

### Key Vault patterns for .NET

Azure Key Vault stores three kinds of objects — **secrets** (arbitrary strings, e.g. connection strings, API keys), **keys** (cryptographic keys for encrypt/decrypt/sign, can be hardware-backed by an HSM), and **certificates** (X.509 certs, with lifecycle management like auto-rotation). Access to a vault has two planes, and this distinction matters as much here as it does everywhere else in Azure:

- **Management plane** — create/delete the vault itself, configure its network rules, set access policies. Controlled by Azure RBAC on the `Microsoft.KeyVault` resource.
- **Data plane** — read/write the actual secrets/keys/certs inside it. Modern vaults use **Azure RBAC for data actions** (roles like `Key Vault Secrets User`) instead of the legacy vault-local access-policy model — meaning secret access shows up in the same RBAC + Entra ID story you already learned in L02, not a separate permission system living only inside the vault.

The .NET pattern that actually matters day to day:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Configuration.AddAzureKeyVault(
    new Uri("https://myapp-prod-kv.vault.azure.net/"),
    new DefaultAzureCredential());

var app = builder.Build();
```

That one call maps every secret in the vault into `IConfiguration` as if it had been in `appsettings.json` all along — a secret named `ConnectionStrings--Sql` (double-dash is Key Vault's stand-in for `:` because `:` isn't a legal secret-name character) becomes `builder.Configuration["ConnectionStrings:Sql"]`, which is exactly what `AddDbContext` already expects. Nothing in source control, nothing in an environment variable, nothing in a pipeline secret store — the app just asks configuration for a value and Key Vault silently backs it.

`DefaultAzureCredential` is the part that makes this work identically on your laptop and in production, and it's worth knowing its actual mechanism rather than treating it as magic: it's a **chain of credential providers**, tried in order, first one that succeeds wins. Locally that typically means it falls through to your `az login` session or Visual Studio's signed-in account; in Azure it finds the **managed identity** attached to the compute resource (App Service, Container App, VM) and gets a token from the platform's local identity endpoint with no interactive login at all. Same code path, different token source, and that's the entire point — the same `DefaultAzureCredential()` call is what you'd also use for Entra-token auth against Azure SQL via `Microsoft.Data.SqlClient`, meaning a connection can skip Key Vault-stored SQL passwords entirely and authenticate the app's identity straight to SQL. (There's no clean AWS analogue for the config-provider trick specifically — the closest AWS pattern is Secrets Manager + a caching client library, but there's nothing in that world that transparently backfills `IConfiguration`; the *identity* half, though, is a direct cousin of an EC2/ECS task IAM role.)

One production nuance worth internalizing: `DefaultAzureCredential` is convenient because it's dev/prod-portable, but its convenience comes from *probing* — trying environment variables, then managed identity, then Visual Studio, then Azure CLI, in sequence, until one works. In a hardened production app you often pin directly to `ManagedIdentityCredential` instead, once you know exactly which identity you're running as — it skips the probing chain, which both shaves latency off cold start and removes ambiguity about which credential source actually won.

The other production nuance: a Key Vault can have its own **firewall** — deny public network access, allow only specific VNets/subnets, or require a Private Endpoint. If you turn that on, your app's outbound path to the vault has to actually be inside (or peered into, or Private-Endpoint-connected to) the allowed network, or `DefaultAzureCredential` will authenticate fine and then get a network-level connection refusal trying to reach the vault's data plane. This is where L04's Private Endpoint material and this lesson's network-isolation material intersect directly. Regulated shops also tend to run **one vault per app per environment** rather than one shared vault for everything — it shrinks blast radius: a compromised app's managed identity can only ever reach its own vault, not every secret the company owns.

### Azure Policy: effects and assignment

A **policy definition** is a JSON (or Bicep, which compiles to the same JSON) document with an `if` condition over resource properties and a `then` effect. The effects you need to actually know:

| Effect | What it does | When it fires |
|---|---|---|
| **Deny** | Blocks the create/update call outright — the ARM request fails | At request time |
| **Audit** | Allows the operation, flags it as non-compliant | At request time + periodic scan |
| **Append** | Adds a field/value to the request before it's created (e.g., force a tag) | At request time |
| **Modify** | Like Append but can also alter/remove existing properties on updates, and can remediate existing resources via a remediation task | At request time + remediation |
| **DeployIfNotExists** | Checks whether a related resource exists (e.g., a diagnostic setting) and deploys one if it doesn't | At request time + periodic scan + remediation |
| **Disabled** | Definition exists, assignment doesn't enforce it | — |

A minimal custom policy denying public network access on storage accounts:

```json
{
  "properties": {
    "displayName": "Deny public network access on storage accounts",
    "mode": "Indexed",
    "policyRule": {
      "if": {
        "allOf": [
          { "field": "type", "equals": "Microsoft.Storage/storageAccounts" },
          { "field": "Microsoft.Storage/storageAccounts/publicNetworkAccess", "notEquals": "Disabled" }
        ]
      },
      "then": { "effect": "deny" }
    }
  }
}
```

**Assignment** is where scope comes in, and it's the same inheritance model as RBAC from L02: a policy assigned at a management group applies to every subscription and resource group underneath it; you can layer an **exemption** on a specific narrower scope if one workload has a legitimate reason to be excepted, without weakening the rule everywhere else. Most real shops don't hand-author every policy — Microsoft ships **built-in initiatives** (bundles of related policy definitions, formerly called "policy sets") like the Azure Security Benchmark initiative, and regulated industries often assign an initiative wholesale at the management-group level rather than picking off individual rules.

```bash
# assign a built-in policy at a management group scope
az policy assignment create \
  --name "deny-public-storage" \
  --policy "<policy-definition-id>" \
  --scope "/providers/Microsoft.Management/managementGroups/wealthmgmt-prod" \
  --display-name "Deny public network access on storage accounts"
```

Compliance isn't instantaneous — new/changed resources get evaluated at request time for Deny/Append/Modify, but the **compliance scan** that populates the Policy dashboard for Audit-effect rules and catches drift runs on its own cycle (roughly every 24 hours, plus triggerable on demand), so "I assigned the policy and the dashboard still shows non-compliant resources from an hour ago" is expected, not broken.

```mermaid
flowchart TD
    A[Tenant root management group] --> B[Management Group: wealthmgmt-prod]
    A --> C[Management Group: wealthmgmt-nonprod]
    B --> D[Subscription: trading-platform]
    B --> E[Subscription: reporting]
    C --> F[Subscription: dev-test]
    D --> G[Resource Group: trading-app-rg]
    style B fill:#4a5568,color:#fff
    style A fill:#2d3748,color:#fff
```
*Policy and RBAC assigned at B inherit down through every box below it — assign once, govern everywhere under it.*

### Cloud Adoption Framework and landing zones

CAF's seven stages are a lifecycle, not a one-time project plan: **Strategy** (why are we moving to the cloud — cost, agility, exit a datacenter), **Plan** (what's the actual roadmap, skills, timeline), **Ready** (build the environment — this is where landing zones live), **Adopt** (migrate or build workloads into it), **Govern** (policy, cost, and compliance guardrails), **Secure** (the security baseline layered across everything), **Manage** (ongoing operations). It's iterative, not waterfall — you don't leave "Govern" behind once you reach "Manage."

The **landing zone** is the concrete output of the "Ready" stage, and its structure is the part most people get vague about: it is not a single environment. It's a **platform landing zone** — typically exactly one per Entra tenant — holding the shared, foundational subscriptions and resources every workload depends on: a management-and-monitoring subscription (Log Analytics, Azure Monitor), an identity subscription (Entra ID configuration, PIM), a connectivity subscription (hub VNet, ExpressRoute/VPN gateways, Azure Firewall, DNS). Then, per workload, one or more **application landing zones** — subscriptions provisioned with a pre-approved policy set already attached, a spoke VNet already peered to the hub, and RBAC already assigned — so an application team drops their app into a landing zone that's already compliant on day one rather than bolting compliance on after the fact.

```mermaid
flowchart LR
    subgraph Platform Landing Zone
        ID[Identity subscription]
        CONN[Connectivity subscription<br/>hub VNet, firewall, DNS]
        MGMT[Management subscription<br/>Log Analytics, policy]
    end
    subgraph "Application Landing Zone A (Trading Platform)"
        APPA[Spoke VNet + app resources]
    end
    subgraph "Application Landing Zone B (Reporting)"
        APPB[Spoke VNet + app resources]
    end
    CONN -->|VNet peering| APPA
    CONN -->|VNet peering| APPB
    MGMT -.->|policy + monitoring inherited| APPA
    MGMT -.->|policy + monitoring inherited| APPB
```
*One shared platform landing zone; every workload's application landing zone peers into it instead of reinventing identity, connectivity, and logging.*

Practically, when you join a shop that's already past this stage (which is the far more common situation for a contractor than greenfield-building one), your job isn't designing the platform landing zone — it's understanding that the subscription you've been dropped into is an application landing zone, that its policies and network topology were handed to you, not chosen by you, and that fighting them (asking for public network access "just for now," requesting Owner instead of Contributor) is exactly the kind of request that gets escalated in a regulated environment.

### Defender for Cloud

Defender for Cloud operates at two layers, and conflating them is the most common mix-up:

1. **Cloud Security Posture Management (CSPM)** — free, always on for every subscription. Continuously assesses resource configuration against a security baseline (the Microsoft Cloud Security Benchmark) and rolls it into a single **Secure Score** — a percentage that quantifies "how many of the recommended hardening controls are actually in place." Recommendations are concrete and actionable ("enable MFA for these accounts," "this storage account allows public blob access") rather than abstract.
2. **Defender plans (workload protection)** — paid, opt-in per resource type: Defender for Servers, Defender for Storage, Defender for SQL, Defender for App Service, Defender for Containers, and others. These add active threat detection — e.g., Defender for Storage flags anomalous access patterns or malware uploaded into blob storage; Defender for SQL flags SQL injection attempts and anomalous query patterns.

A regulated shop's actual workflow is: Secure Score drives a continuous hardening backlog (assigned to teams as tickets, often literally gated by policy — see above), while the paid Defender plans on the sensitive resource types (SQL holding account data, Storage holding statements/documents) provide the "someone is attacking this right now" alerting that feeds an incident-response process. Recommendations frequently *are* policy assignments under the hood — Defender for Cloud's recommendations and Azure Policy share the same evaluation engine, so "fix this Secure Score item" and "this resource violates an assigned policy" are often the same underlying signal viewed from two dashboards.

### Network isolation as the last mile

Everything above — RBAC, Policy, Key Vault, Defender — can be perfectly correct and a regulated auditor will still ask one more question: **is there a network path to this data from outside the boundary we approved?** This is why L04's material (Private Endpoints, service endpoints, NSGs) reappears here as a governance concern, not just a connectivity concern. The pattern a Wealth Management shop actually enforces:

- Storage accounts, Key Vaults, and Azure SQL instances holding sensitive data have `publicNetworkAccess` set to `Disabled` and are reachable only via **Private Endpoint** from inside the VNet.
- That "no public network access" rule is enforced by an **Azure Policy** with a Deny effect (the JSON example above), not by a wiki page telling engineers to remember to turn it off.
- Defender for Cloud's recommendations surface any resource where this drifted (someone flipped it back on for a debugging session and forgot).
- Diagnostic logs from all of the above flow into the Log Analytics workspace from L07, so "who accessed this Key Vault, when, and from where" is a KQL query away, not a support ticket.

The auditor's mental model is closer to "assume every permission check will eventually be misconfigured — the network boundary is the control that still holds when it is." That's the actual reason network isolation outranks "we have RBAC" in a compliance conversation, and it's worth being able to say out loud in an interview.

## The workflow (copy this)

1. **Identify what needs isolating.** List every resource holding sensitive data or secrets (SQL databases, storage accounts, Key Vaults) in the workload.
2. **Turn off public network access and stand up Private Endpoints** for each (from L04): `az storage account update --name <name> --resource-group <rg> --default-action Deny; az network private-endpoint create ...`
3. **Write and assign the Deny policy** enforcing that setting at the management-group scope so it can never silently drift back on:
   ```bash
   az policy definition create --name deny-public-storage --rules deny-public-storage.json --mode Indexed
   az policy assignment create --name deny-public-storage-assign --policy deny-public-storage --scope "/providers/Microsoft.Management/managementGroups/wealthmgmt-prod"
   ```
4. **Create a per-app, per-environment Key Vault** and lock its network rules to the app's VNet/Private Endpoint:
   ```bash
   az keyvault create --name myapp-prod-kv --resource-group myapp-rg --default-action Deny
   az keyvault network-rule add --name myapp-prod-kv --vnet-name myapp-vnet --subnet app-subnet
   ```
5. **Grant the app's managed identity data-plane access** (RBAC role, not a legacy access policy):
   ```bash
   az role assignment create --role "Key Vault Secrets User" \
     --assignee <managed-identity-principal-id> \
     --scope /subscriptions/<sub>/resourceGroups/myapp-rg/providers/Microsoft.KeyVault/vaults/myapp-prod-kv
   ```
6. **Wire the app to the vault** with `AddAzureKeyVault()` + `DefaultAzureCredential()` in `Program.cs` — no connection strings in `appsettings.json` or pipeline variables.
7. **Enable the relevant Defender plans** on the resource types you isolated (Defender for Storage, Defender for SQL) and check Secure Score for anything still flagged.
8. **Confirm compliance end to end**: trigger an on-demand policy compliance scan, check the resource shows Compliant, and confirm the app still resolves its secrets correctly (proving the network rule didn't also block your own app).

## Produce the artifact

Build a one-page **governance map** for a single fictional workload (pick something concrete — "trading-platform-api"): draw the management-group → subscription → resource-group chain it sits in, list the two or three policies assigned above it and what effect each uses, list every secret its Key Vault holds and which managed identity can read them, and mark which resources have public network access disabled with a Private Endpoint. This is the artifact a solutions architect actually hands to an auditor, and building even a fictional one forces you to notice the gaps (a policy with no assignment scope, a Key Vault with no network rule) that are exactly what interviewers probe for.

## Pitfalls

- **Treating Key Vault access policies and RBAC as the same thing.** Legacy vaults use a vault-local access-policy model; modern vaults use Azure RBAC for data actions. If you assign an RBAC role and access still fails, check whether the vault is still on the legacy model (`az keyvault show` and look at `properties.enableRbacAuthorization`) — the two models don't reinforce each other, they're mutually exclusive per vault.
- **Assigning a Deny-effect policy at too broad a scope without testing in Audit mode first.** A Deny policy assigned at a management group can break every subscription under it instantly if the condition is subtly wrong (e.g., a `field` reference that doesn't exist on the resource type you thought it would match against every resource type). Roll out as **Audit**, review the compliance report, then flip to **Deny**.
- **Forgetting that a Key Vault firewall also blocks the Azure portal and CI/CD pipelines**, not just the app. If you lock a vault to a VNet, your deployment pipeline's agent needs network access too (a self-hosted agent inside the VNet, or a documented allow-listed IP/service tag), or "the app can't reach its secrets" becomes "nobody can update the vault either."
- **Assuming `DefaultAzureCredential` "just works" without checking which credential in the chain actually won.** It's a chain, not a single mechanism — a stale Azure CLI login locally, or a missing role assignment on the managed identity in production, both surface as the same generic auth failure. Log which credential type succeeded (it's inspectable) before assuming the whole approach is broken.
- **Confusing Secure Score improvement with actual risk reduction.** Score is a good backlog-prioritization tool, not a compliance certificate — a shop can have a high score and still have one uncovered sensitive resource that matters more than the ten low-severity items driving the score up.
- **Building a platform landing zone from scratch when you're actually joining an established one.** The overwhelmingly more common contractor situation is inheriting an application landing zone someone else built; spend your first week understanding its constraints (which policies are assigned above you, what your RBAC scope actually is) rather than assuming you have platform-level authority you don't have.
- **Treating policy scans as instantaneous.** A resource created five minutes ago that violates an Audit-effect policy may not show as non-compliant yet — the periodic scan cadence (roughly daily) means the dashboard lags reality; don't read "not flagged yet" as "compliant."

## Common misconception

> "RBAC already controls who can touch this resource, so we don't need Azure Policy too." RBAC controls *who* can act; Policy controls *what shapes of resource are allowed to exist regardless of who created them*. A user with full Contributor rights can still be blocked by a Deny policy from creating a publicly-accessible storage account — the two systems check completely different things and both apply at once.

> "Azure AD is what handles Key Vault access." There's no "Azure AD" anymore — it's Microsoft Entra ID (rebranded 2023) — and more specifically, modern Key Vault data-plane access is Azure RBAC roles evaluated against Entra ID identities, not a separate vault-local permission system, unless the vault is still on the legacy access-policy model.

> "A landing zone is just a subscription with some resources in it." A landing zone is a governed environment — pre-attached policy, pre-established network connectivity to the hub, pre-assigned RBAC — not merely a container. An empty subscription with no policy attached and no VNet peering is not a landing zone, it's just a subscription.

> "Defender for Cloud is a firewall or an antivirus product." It's a posture-management and threat-detection layer that assesses configuration and monitors for anomalies across resources you already have — it doesn't sit inline blocking traffic the way a network firewall or an NSG does.

## Check yourself

<details><summary>Your app's managed identity has the "Key Vault Secrets User" RBAC role, but `AddAzureKeyVault()` still throws an auth error in production. What's the first thing to check that a role assignment alone won't fix?</summary>
Whether the vault has network rules (a firewall) restricting access to specific VNets/Private Endpoints — a correct RBAC role grants permission, but if the app's network path to the vault's data plane is blocked, the request never gets far enough to be authorized. Also worth checking: whether the vault is still on the legacy access-policy model instead of RBAC authorization, in which case the RBAC role assignment does nothing.
</details>

<details><summary>You assign a policy with a Deny effect at a management group. A resource created yesterday, before the assignment, still violates the rule. Will it get deleted or blocked retroactively?</summary>
No — Deny only blocks new create/update requests going forward. Existing non-compliant resources are surfaced by the periodic compliance scan as Audit-style findings, not removed; if you want existing resources actually fixed, you need a Modify or DeployIfNotExists effect with a remediation task, not Deny.
</details>

<details><summary>What's the actual difference between a platform landing zone and an application landing zone, and how many of each does a typical enterprise tenant have?</summary>
The platform landing zone is the shared foundation — identity, connectivity (hub VNet, gateways), and management (logging, policy) — and there's typically exactly one per Entra tenant. Application landing zones are per-workload environments (one or more per workload) that consume the platform landing zone's shared services rather than each standing up their own identity/networking/logging from scratch.
</details>

<details><summary>Your Secure Score is 92% but an auditor still flags a finding. How is that possible?</summary>
Secure Score is a prioritization aggregate across many weighted recommendations, not a pass/fail compliance certificate — a single uncovered but high-impact gap (e.g., one sensitive database still reachable over a public endpoint) can coexist with a high overall score built from many other, lower-stakes items being resolved.
</details>

<details><summary>Why would a production .NET app deliberately switch from `DefaultAzureCredential` to `ManagedIdentityCredential` directly?</summary>
`DefaultAzureCredential` works by probing multiple credential sources in sequence until one succeeds, which is convenient for dev/prod parity but adds latency and ambiguity about which source actually authenticated. Once you know the app always runs under a specific managed identity in production, pinning to `ManagedIdentityCredential` skips the probing chain for a faster, more deterministic startup.
</details>

<details><summary>Name one concrete reason a regulated shop enforces "no public network access" via a Deny policy rather than relying only on RBAC to restrict who can access a resource.</summary>
RBAC assumes every permission check is correctly configured and will hold; a Deny policy on network access removes the network path itself, so even a misconfigured or overly broad RBAC assignment can't be exploited over the public internet — the auditor's concern is defense against permission-check failure, not just permission-check design.
</details>

## Terms used

- Key Vault — see [../dictionary.md](../dictionary.md)
- Managed identity (system-assigned / user-assigned) — see [../dictionary.md](../dictionary.md)
- `DefaultAzureCredential` — see [../dictionary.md](../dictionary.md)
- Azure Policy (definition, assignment, effect) — see [../dictionary.md](../dictionary.md)
- Management group — see [../dictionary.md](../dictionary.md)
- Cloud Adoption Framework (CAF) — see [../dictionary.md](../dictionary.md)
- Landing zone (platform / application) — see [../dictionary.md](../dictionary.md)
- Defender for Cloud — see [../dictionary.md](../dictionary.md)
- Secure Score — see [../dictionary.md](../dictionary.md)
- Private Endpoint — see [../dictionary.md](../dictionary.md)
- Microsoft Entra ID — see [../dictionary.md](../dictionary.md)

## Going deeper

- Identity foundations for everything in this lesson: [./L02-entra-id-and-managed-identities.md](./L02-entra-id-and-managed-identities.md) — RBAC scope inheritance and managed identities are the prerequisite for both Key Vault data-plane access and understanding why Policy is a separate system from RBAC.
- Network isolation mechanics referenced throughout (Private Endpoints, NSGs, VNet integration): [./L04-networking-and-private-connectivity.md](./L04-networking-and-private-connectivity.md).
- The logging/monitoring backbone that Defender for Cloud and policy compliance both feed into: [./L07-observability-and-kql.md](./L07-observability-and-kql.md).
- Where landing-zone topology and subscription design get applied as an architectural judgment call rather than a checklist: [./L10-architect-judgment.md](./L10-architect-judgment.md).
- Bicep/Terraform authoring of the policy definitions and Key Vault resources shown here: [./L06-iac-and-deployment.md](./L06-iac-and-deployment.md).
- For the general practice of not putting secrets in code/config across any stack, not just Azure: [../../secrets-management/_index.md](../../secrets-management/_index.md).
- For the broader discipline of modeling attackers and trust boundaries that network isolation is answering: [../../threat-modeling/_index.md](../../threat-modeling/_index.md).
- For how this governance layer factors into cost visibility (tags, policy-enforced tagging feeding a FinOps view): [../../cloud-cost-finops/_index.md](../../cloud-cost-finops/_index.md).
