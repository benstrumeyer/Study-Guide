# The Resource Model and How You Touch Azure

> Every button you click, every `az` command you run, every Bicep file you deploy funnels through one gatekeeper — Azure Resource Manager — which organizes everything you own into a strict, nested hierarchy of containers.

**Tier:** Beginner
**Lesson handle:** Given a blank subscription, stand up a resource group with a consistent naming/tagging scheme, deploy one trivial resource into it via `az cli`, then find that same resource in three different places (Portal, `az resource show`, and the ARM template export) and explain why all three agree.

## TL;DR

- Azure's containment hierarchy is **Tenant → Management Group → Subscription → Resource Group → Resource**. Nothing skips a level; policy and access rights flow downward through it.
- **Azure Resource Manager (ARM)** is the single control-plane API that every tool — Portal, `az` CLI, Azure PowerShell, Bicep, Terraform, VS Code extensions — talks to. There is no back door; ARM is the front door for everyone, including Microsoft's own UI.
- A **Resource Group (RG)** is a pure management container — a folder with a lifecycle, no clean AWS analogue (closest is a tag-scoped CloudFormation stack, but an RG has no template of its own and can hold resources from unrelated deployments). Its superpower: delete the RG, delete everything inside it.
- Every resource type (a VM, a storage account, a Key Vault) is owned by a **Resource Provider** — a namespace like `Microsoft.Compute` or `Microsoft.Storage` — and that provider must be *registered* on your subscription before you can create resources of that type.
- **Regions** are physical data-center locations you pick per-resource; **Availability Zones** are physically separate, independently-powered facilities inside some regions that you opt into for resilience. Not every region has zones.
- **Management Groups** exist purely to apply policy and RBAC across many subscriptions at once — they cannot hold a resource directly, ever.
- Naming and tagging are not cosmetic. They are the only durable metadata you get for cost allocation, ownership, and blast-radius reasoning across hundreds of resources, and nobody enforces them for you by default.
- The Portal is a thin, occasionally-lagging skin over ARM. If you learn `az` first, you never get fooled by a Portal quirk into thinking Azure itself works differently than it does.

## Intuition

Think of Azure as a shipping company's warehouse system, not a single warehouse.

The **Tenant** is the company itself — one Microsoft Entra ID directory, one set of employees and their badges. A company might run several warehouses (subscriptions) but there's one HR department (tenant) that issues everyone's badge and knows who they are.

**Management Groups** are regional headquarters — Northeast Division, Southeast Division — that exist purely to hand down company-wide policy ("no warehouse may store flammable goods without a permit") to every warehouse beneath them. Headquarters doesn't hold any boxes itself. It only holds rules.

A **Subscription** is a warehouse: it has its own billing account, its own capacity limits, its own address (which regions it can operate in). Everything physically stored happens inside a warehouse.

Inside the warehouse, a **Resource Group** is a labeled shelving unit — "Q3 Retail Project," "Legacy CRM Migration." You don't have to put related things on the same shelf, and you can put wildly unrelated boxes on one shelf if you want (Azure will let you, and it's usually a mistake). But when the CRM migration project ends, someone unbolts the whole shelving unit and every box on it disappears in one motion. That's the RG's real job: it's a blast-radius unit and a lifecycle unit, not an architectural boundary.

Each **Resource** — a VM, a database, a storage bucket — is a box on that shelf. But here's the twist that trips up AWS veterans: the box itself doesn't know how to be created. To create a "virtual machine" box, the warehouse has to call the **Compute department** (`Microsoft.Compute`), which is a separate internal contractor that only knows how to build, patch, and destroy VM-shaped boxes. To create a storage box, you call the **Storage department** (`Microsoft.Storage`). These departments — **Resource Providers** — have to be *hired* (registered) into your warehouse before they'll take orders, and a brand-new subscription hasn't hired all of them yet.

Every order to any department — whether you place it by walking up to the counter (Portal), phoning it in (`az` CLI), faxing a purchase order (Bicep/ARM template), or having your assistant place it (Terraform, SDKs) — goes through the **same central order desk**: Azure Resource Manager. The desk validates the order against company policy, checks your badge lets you order that thing, then relays it to the right department. No tool has a private line to the departments. That uniformity is why an `az` command and a Portal click that do "the same thing" really are doing the exact same thing underneath.

## What's actually happening

### The hierarchy, precisely

```mermaid
flowchart TD
    T["Tenant<br/>(Microsoft Entra ID directory)"] --> MG["Management Group<br/>(policy/RBAC container only)"]
    MG --> MG2["Management Group<br/>(can nest further)"]
    MG2 --> S1["Subscription A<br/>(billing + quota boundary)"]
    MG2 --> S2["Subscription B"]
    S1 --> RG1["Resource Group<br/>(lifecycle container)"]
    S1 --> RG2["Resource Group"]
    RG1 --> R1["Resource: VM"]
    RG1 --> R2["Resource: Storage Account"]
    RG2 --> R3["Resource: SQL Database"]
```
*Caption: policy and RBAC assignments made high in the tree are inherited by everything below — a role granted at the Management Group level applies to every subscription, RG, and resource underneath it.*

Every tenant has exactly one root management group at the top (you don't create it, it's already there). Below it you can build your own nesting of management groups purely for grouping subscriptions by division, environment, or compliance tier. A management group **cannot** hold a resource. Its entire reason to exist is that Azure Policy assignments and RBAC role assignments made at that level cascade down to every subscription, resource group, and resource nested beneath it. This is how a platform team enforces "every resource in every subscription must be tagged with a cost-center" or "no one outside the security team can create a public IP" company-wide, in one assignment, instead of one per subscription.

A **Subscription** is the real boundary for billing, and for a meaningful chunk of quota (VM core limits, for instance, are tracked per-subscription-per-region). It also used to be the hard security boundary in the earliest Azure days; today RBAC can scope tighter than a subscription, but subscriptions remain the natural unit you'd hand to a different cost center or a different environment (many shops run separate subscriptions for Production and Non-Production specifically so a runaway dev workload can't touch prod's spending caps or its RBAC blast radius).

A **Resource Group** lives inside exactly one subscription and exists in exactly one Azure region for its own metadata (even though the resources inside it can each live in different regions from each other and from the RG's own location — a subtlety worth remembering: RG location is just where the RG's deployment history and locks are stored, not a constraint on where its members must run). The two properties that matter in practice: (1) delete the RG and every resource inside it is deleted, no confirmation per-resource, which makes RGs the natural "throwaway environment" unit for a feature branch's infrastructure; (2) RBAC and Azure Policy can be scoped to an RG, so an RG is also the natural unit to hand a team "here's your sandbox, do what you want inside it."

A **Resource** is the leaf: a specific VM, a specific storage account. Every resource has a fully-qualified **Resource ID**, always the same shape:

```text
/subscriptions/<sub-id>/resourceGroups/<rg-name>/providers/<provider-namespace>/<resource-type>/<resource-name>
```

That path *is* the resource's true address in ARM — everything else (Portal blades, CLI output) is a rendering of this same string.

### Resource Providers — the departments that actually do the work

`Microsoft.Compute`, `Microsoft.Storage`, `Microsoft.Sql`, `Microsoft.KeyVault`, `Microsoft.Web` (App Service lives here, confusingly) — these namespaces are Resource Providers, and each owns a set of resource types plus the API versions that shape their requests. A subscription only has a subset of providers **registered** by default; some show up unregistered until the first time you (or the Portal, silently, on your behalf) trigger registration. This is the single most common "why did my Bicep deployment fail with a provider-not-registered error on a brand-new subscription" moment — and the fix is one command, shown below.

Providers version independently. When you write an ARM/Bicep resource declaration you specify an `apiVersion` for a specific provider's resource type — this is why a Bicep snippet that worked last year might warn about a deprecated API version today: the provider shipped a new one, the old one still works but is no longer the recommended surface.

### ARM: the one control plane

```mermaid
sequenceDiagram
    participant You
    participant Portal
    participant CLI as az CLI / PowerShell
    participant IaC as Bicep / Terraform
    participant ARM as Azure Resource Manager
    participant RP as Resource Provider (e.g. Microsoft.Storage)

    You->>Portal: Click "Create storage account"
    You->>CLI: az storage account create ...
    You->>IaC: az deployment group create -f main.bicep
    Portal->>ARM: PUT /subscriptions/.../storageAccounts/foo
    CLI->>ARM: PUT /subscriptions/.../storageAccounts/foo
    IaC->>ARM: PUT /subscriptions/.../storageAccounts/foo
    ARM->>ARM: Auth check (RBAC) + Policy check
    ARM->>RP: Forward validated request
    RP-->>ARM: Resource created, state returned
    ARM-->>Portal: 200 OK
    ARM-->>CLI: 200 OK
    ARM-->>IaC: 200 OK
```
*Caption: three different front doors, one identical request landing on the same control-plane API — this is why state never drifts between "what the Portal shows" and "what `az` returns."*

This matters practically in a way AWS engineers underestimate: because ARM is genuinely the only path, there is no equivalent of an AWS console doing something the CLI/SDK can't see or reach later. Anything you can click, you can script, because the click *is* a script call to the same endpoint. It also means ARM enforces RBAC and Azure Policy identically no matter which tool triggered the request — a Policy that blocks public storage endpoints blocks it whether a person clicked "Create" in the Portal or a pipeline ran `az deployment group create`.

ARM operations are asynchronous for anything non-trivial: you get back an operation ID and poll it (the CLI and Portal do this polling for you and just show a spinner). Every ARM deployment is also recorded — a Resource Group keeps a **deployment history** you can inspect with `az deployment group list`, which is genuinely useful for "what changed and when" forensics on a resource group you didn't build.

### Regions and Availability Zones

A **region** (`eastus`, `westeurope`, `japaneast`) is a real geographic Azure footprint — a cluster of physical datacenters. You pick a region per-resource (or inherit the RG's default in some tools), and it determines latency to your users, data-residency compliance, and which SKUs/features are even available (new features and VM sizes roll out region-by-region, not everywhere at once).

**Availability Zones** are a layer inside *some* regions: physically separate facilities within the region, each with independent power, cooling, and networking, numbered Zone 1/2/3. Not every region has zones — this is a real gotcha, especially for cheaper/smaller regions. Zone-redundant resources (a zone-redundant storage account, a VM Scale Set spread across zones) survive the loss of one entire datacenter facility, not just one server rack. This distinction — region vs zone — resurfaces hard in reliability design (see L09) but you need the vocabulary now: "multi-region" and "multi-zone" solve different failure classes, and conflating them in an interview is an immediate tell that you're pattern-matching from AWS without checking Azure's actual shape.

### Portal vs `az` CLI vs PowerShell — pick your front door

- **Portal**: best for exploration, for reading resource blades and diagnostic panes, for the visual "what's actually deployed here" sanity check. Worst for reproducibility — nothing you click there is saved as code unless you explicitly export it.
- **`az` CLI**: the cross-platform, scriptable default; what you'll live in day-to-day and what CI/CD pipelines call. JSON output by default (`--output table` for humans, `--query` for JMESPath filtering).
- **Azure PowerShell (`Az` module)**: functionally equivalent to `az` CLI, cmdlet-shaped instead of flag-shaped (`Get-AzResourceGroup` instead of `az group show`). Common in shops with a Windows/on-prem PowerShell legacy — worth knowing it exists and that it hits the identical ARM endpoints, not a different API.

All three are veneers over ARM. None of them is more "real" than another; pick `az` CLI unless the shop you're in has already standardized on PowerShell.

## The workflow (copy this)

```bash
# 1. Confirm which tenant/subscription context you're in — the #1 source of
#    "I deployed to the wrong place" mistakes.
az account show --output table

# List every subscription your account can see, if you're not sure
az account list --output table

# Switch active subscription context
az account set --subscription "<subscription-id-or-name>"

# 2. Check whether the resource provider you need is registered on this
#    subscription (brand-new subscriptions often haven't registered everything).
az provider show --namespace Microsoft.Storage --query registrationState

# Register it if it isn't ("NotRegistered" or "Unregistered")
az provider register --namespace Microsoft.Storage

# 3. Create a resource group with a consistent name and tags.
#    Naming convention example: <workload>-<env>-<region>-rg
az group create \
  --name payroll-dev-eastus-rg \
  --location eastus \
  --tags project=payroll env=dev owner=ben costcenter=eng

# 4. Deploy a trivial resource into it — a storage account, cheapest possible SKU.
az storage account create \
  --name payrolldeveastussa01 \
  --resource-group payroll-dev-eastus-rg \
  --location eastus \
  --sku Standard_LRS \
  --tags project=payroll env=dev

# 5. Confirm it exists, and get its fully-qualified Resource ID.
az resource show \
  --resource-group payroll-dev-eastus-rg \
  --name payrolldeveastussa01 \
  --resource-type Microsoft.Storage/storageAccounts

# 6. List everything in the resource group (this is your blast-radius check
#    before you ever delete one).
az resource list --resource-group payroll-dev-eastus-rg --output table

# 7. When the project is done, the entire shelf goes at once.
az group delete --name payroll-dev-eastus-rg --yes --no-wait
```

A note on step 4's naming: storage account names are globally unique across all of Azure, lowercase-alphanumeric-only, max 24 characters — one of several resource types with unusually strict naming rules you'll hit early and should expect, not be surprised by.

## Produce the artifact

Build a one-page **naming and tagging convention** for yourself, then prove it by using it:

1. Write down a naming pattern you'll use for the rest of this guide, e.g. `<workload>-<env>-<region>-<resource-type-abbrev>`, with a short table of abbreviations you'll reuse (`rg` for resource group, `sa` for storage account, `kv` for Key Vault, `vnet` for virtual network).
2. Write down a minimum tag set every resource you create must carry: `project`, `env`, `owner`, `costcenter` at minimum — these four are the ones that make an Azure bill (see L09) actually attributable to a team instead of a mystery.
3. Create one resource group and one resource using that convention exactly (the commands above), then run:
   ```bash
   az resource show --resource-group payroll-dev-eastus-rg --name payrolldeveastussa01 --resource-type Microsoft.Storage/storageAccounts --query "{id:id, tags:tags, location:location}"
   ```
   and confirm the `id` field is the full `/subscriptions/.../resourceGroups/.../providers/...` string, the `tags` match what you set, and `location` matches what you asked for. Seeing all three agree in raw JSON — no Portal gloss — is the actual rung: you've confirmed your mental model of the hierarchy matches what ARM actually stored.
4. Delete the resource group. Confirm with `az group show --name payroll-dev-eastus-rg` that it now returns a "ResourceGroupNotFound" error — proof the whole shelf really did go in one motion.

## Pitfalls

- **Treating a Resource Group as an architectural boundary instead of a lifecycle boundary.** RGs are commonly organized by *project/lifecycle* (everything that gets created and destroyed together), not by *application tier* (don't make an RG called "databases" that holds every database across every unrelated project — you'll never be able to tear one project down independently). Tell: someone can't safely delete "the dev environment" because dev and prod resources share an RG.
- **Assuming the provider is already registered.** A brand-new subscription, or one an admin locked down, may have common providers unregistered. Tell: a Bicep/Terraform deploy fails with `NoRegisteredProviderFound` or `MissingSubscriptionRegistration` on a resource type you're sure is spelled correctly.
- **Confusing Resource Group location with resource location.** People assume creating an RG in `eastus` forces every resource inside it to live in `eastus`. It doesn't — the RG location only affects where the RG's own metadata/deployment history sits. Tell: a teammate is confused about why their VM ended up in a different region than the RG "should" be in.
- **Naming collisions on globally-unique resource types.** Storage accounts, Key Vaults (soft-delete adds another wrinkle — a deleted vault name stays reserved for a retention period), and a handful of others require globally-unique names across *all* Azure customers, not just your subscription. Tell: `az storage account create` fails with a "name not available" error even though you've never created anything with that name yourself.
- **Working in the wrong subscription without noticing.** `az account show` context can silently persist from a previous session. Tell: a resource "disappears" — it's not gone, you're looking at a different subscription than the one it was created in.
- **No tags, discovered at bill time.** Skipping tagging discipline "for now" on a POC that quietly becomes permanent. Tell: someone opens the Cost Management blade months later and can't tell which team owns 40% of the spend.

## Common misconception

> "A Resource Group is basically a folder for organizing things by type, like putting all my databases in one place and all my VMs in another."

It's a lifecycle and access-control container, not a taxonomy tool. Organize by "things that get created and destroyed together" (a project, an environment, a feature's whole stack), not by resource type.

> "Management groups can hold resources directly, they're just a bigger subscription."

They cannot. A management group only ever holds subscriptions (or other management groups) and exists solely to push RBAC/Policy down the tree. If you find yourself trying to "put a VM in a management group," you're modeling the hierarchy wrong.

> "The Azure Portal has capabilities the CLI doesn't (or vice versa) — some things you can only really do by clicking."

Nearly everything the Portal does is a call to the same ARM API the CLI hits; on the rare occasion the Portal genuinely offers a first-run wizard experience not yet mirrored in a CLI flag, that's a temporary gap in tooling maturity, not a structural difference in what ARM allows.

## Check yourself

<details><summary>Q1: Why can a management group never hold a resource directly — what is it actually for?</summary>
A management group is a pure governance container that exists to cascade Azure Policy assignments and RBAC role assignments down to every subscription (and everything under those subscriptions) nested beneath it. It has no mechanism for holding a resource because that's not its job — subscriptions and resource groups own resources; management groups own rules.
</details>

<details><summary>Q2: You delete a resource group. What actually happens to the resources inside it, and why does this make RGs a natural "throwaway environment" unit?</summary>
Every resource inside the resource group is deleted along with it, in one operation, with no per-resource confirmation. Because tearing down an entire project's infrastructure is a single `az group delete`, teams commonly scope one resource group per feature branch, per ephemeral environment, or per short-lived project specifically so cleanup is one command instead of a manual hunt-and-delete.
</details>

<details><summary>Q3: Your Bicep deployment fails with a provider-registration error on a type you're positive is spelled correctly. What's going on and what's the fix?</summary>
The resource type belongs to an Azure Resource Provider (e.g. `Microsoft.Storage`) that hasn't been registered on this particular subscription yet — new or locked-down subscriptions don't have every provider pre-registered. Fix: `az provider register --namespace <the-provider>`, then re-run the deployment once `az provider show --namespace <the-provider> --query registrationState` reports `Registered`.
</details>

<details><summary>Q4: What's the difference between a region and an availability zone, and why does "not every region has zones" matter in practice?</summary>
A region is a physical geographic Azure footprint (a cluster of datacenters) you select per-resource; an availability zone is one of several physically separate, independently-powered facilities *within* some regions, used to survive the loss of an entire datacenter rather than just a server. Because zone support isn't universal, you can't assume a zone-redundant design is available in every region you might otherwise pick for latency or compliance reasons — you have to check, and sometimes trade region choice against zone availability.
</details>

<details><summary>Q5: You created a resource group in `eastus`. A teammate is confused that a VM inside it ended up provisioned in `westus`. What actually determines a resource's region, and what does the resource group's own location control?</summary>
Each resource specifies its own location at creation time, independent of the resource group's location — the RG's location only determines where the RG's own metadata and deployment history are stored, not where its member resources must live. So a `westus` VM inside an `eastus` resource group is entirely valid; the two locations aren't coupled.
</details>

<details><summary>Q6: Someone claims "the Portal can do things the CLI can't." Is that structurally true, and why or why not?</summary>
No — the Portal, the `az` CLI, Azure PowerShell, and IaC tools like Bicep and Terraform all ultimately issue requests to the same Azure Resource Manager API. Any capability difference you encounter is a temporary tooling gap (a first-run wizard not yet exposed as a flag), not a structural difference in what ARM permits — which is also why RBAC and Azure Policy apply identically no matter which front door triggered the request.
</details>

## Terms used

- Tenant — see [../dictionary.md](../dictionary.md)
- Management Group — see [../dictionary.md](../dictionary.md)
- Subscription — see [../dictionary.md](../dictionary.md)
- Resource Group — see [../dictionary.md](../dictionary.md)
- Azure Resource Manager (ARM) — see [../dictionary.md](../dictionary.md)
- Resource Provider — see [../dictionary.md](../dictionary.md)
- Resource ID — see [../dictionary.md](../dictionary.md)
- Region — see [../dictionary.md](../dictionary.md)
- Availability Zone — see [../dictionary.md](../dictionary.md)
- Azure Policy — see [../dictionary.md](../dictionary.md)

## Going deeper

- Next: identity is what actually gates every one of these ARM calls — [L02: Identity Is the Foundation — Entra ID, RBAC, and Managed Identities](./L02-entra-id-and-managed-identities.md).
- Once you know what you can create, the real question is what to deploy your app onto — [L03: Compute — The Menu, and How to Choose](./L03-compute-menu-and-how-to-choose.md).
- For hand-authoring this same resource hierarchy as code instead of one-off CLI commands, jump ahead to [L06: Infrastructure as Code and Deployment](./L06-iac-and-deployment.md).
- For the naming/tagging discipline paid off at scale, see how it surfaces on an actual bill in [L09: Reliability, Scale, and Cost](./L09-reliability-scale-and-cost.md).
- If you already think in AWS's account/OU/resource model and want the full side-by-side vocabulary instead of inline parentheticals, the companion guide is [../../aws/_index.md](../../aws/_index.md).
- For how this resource model gets exercised inside a CI/CD pipeline day-to-day, see the companion guide [../../cicd-pipelines/_index.md](../../cicd-pipelines/_index.md).
