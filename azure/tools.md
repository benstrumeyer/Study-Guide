# Azure Tools — The Instrument Panel

This is the staff-level reference on what you actually reach for day to day in Azure: the portal, the CLIs, the IaC authoring tools, the query languages, the ops consoles. Where an AWS tool does roughly the same job, it's named once in a parenthetical — this file is not a comparison table, it's your Azure toolbox.

## Toolbox at a glance

| Tool | What it's for | Right reach when… | Not the reach when… |
|---|---|---|---|
| **Azure Portal** | Visual control plane | First look at a subscription, one-off creation, reading RBAC/metrics without remembering syntax | Anything repeatable, scripted, or code-reviewed |
| **az CLI** | Scriptable control-plane commands | Automation, CI/CD, `--query` JMESPath shaping, bash pipelines | Deep object piping (PowerShell's typed objects win there) |
| **Azure PowerShell (Az)** | Scriptable, object-piped commands | .NET/Windows-shop scripting, typed objects over JSON parsing | Bash-first CI runners |
| **Cloud Shell** | Browser shell, tools preinstalled | Ad-hoc admin off a machine that isn't yours | Unattended or scheduled work — interactive-only |
| **Bicep (+ VS Code)** | Microsoft's recommended ARM authoring layer | Azure-only IaC, day-one support for new resource types | Multi-cloud shops, Terraform-standardized orgs |
| **Terraform (AzureRM)** | Cross-cloud-capable IaC | Multi-cloud footprints, existing TF state/modules | Chasing a brand-new Azure resource the day it GAs |
| **Resource Explorer** | Raw live ARM JSON, any resource | Finding a property with no portal control, checking API versions | Bulk or repeatable operations |
| **Log Analytics / KQL** | Query engine over logs/metrics/traces | "What happened," correlating events, alerts/workbooks | Sub-second live dashboards (use Metrics Explorer) |
| **Application Insights** | APM for app telemetry | Request tracing, dependency latency, exceptions, live deploy metrics | Infra-level metrics (disk IOPS, NSG flow logs) |
| **Storage Explorer** | GUI for Blob/Queue/Table/File | Poking at blobs, testing SAS tokens | High-volume moves (use AzCopy) |
| **Azure Data Studio / SSMS** | Query clients, Azure SQL family | Schema work, tuning, ad-hoc fixes | Provisioning/scaling the database (portal/CLI/Bicep) |
| **Azure DevOps / GitHub Actions** | CI/CD, release orchestration | ADO: enterprise hybrid, Boards-integrated. GH Actions: OSS-adjacent, AI-native tooling | ADO Public Projects (retired); either without WIF-based auth |
| **Azure Migrate** | Discovery/assessment for migration | Sizing lift-and-shift targets, dependency mapping | Day-2 ops of the migrated estate |
| **Defender for Cloud** | CSPM + threat protection | Compliance posture, vulnerability findings | Request-level tracing (App Insights) |
| **Cost Management + Advisor** | Spend analysis, budgets, rightsizing | Reading a bill by tag, idle/oversized resources | Real-time spend enforcement (budgets only alert) |
| **ARM template export** | Snapshot a resource's live state as JSON | Reverse-engineering a portal-built resource, seeding Bicep | Hand-authoring new infrastructure |

## The core tools, deeply

### Azure Portal

The visual front door to every resource in every subscription you have access to. Blades (the panel-based UI sections) map roughly one-to-one to resource properties, and almost everything the portal does is itself a call into ARM — the portal is a client of the same control plane the CLI and Bicep hit (see [L01](./lessons/L01-resource-model-and-control-plane.md)).

**Power move:** most blades have an "Automation" tab showing the exact az CLI, PowerShell, or ARM JSON equivalent of the action you're about to take. When you don't know the CLI incantation for something, do it once in the portal and copy the generated command — the fastest way to learn Azure's naming without memorizing docs.

**Blind spot:** it hides scale. Clicking through 40 resources to check a tag is a portal anti-pattern; that's a one-line `az resource list --query` instead. It also can't show *history* well — for real change tracking over time you want Log Analytics or git history on your Bicep files, not Activity Log blades.

### az CLI

The cross-platform command-line control-plane client (`az`). Every command follows `az <resource-provider-noun> <verb>` — e.g. `az group create`, `az webapp deploy`, `az sql db show`.

```bash
az login
az account set --subscription "Contracting-WealthMgmt"
az group create --name rg-app-prod-eastus --location eastus
az webapp list --resource-group rg-app-prod-eastus --query "[].{name:name, state:state}" -o table
```

**Power move:** `--query` runs JMESPath against the JSON response before it ever hits your terminal, so you can shape output for scripts without piping to `jq`. Combine with `-o tsv` for clean shell-variable capture:

```bash
IP=$(az webapp show -g rg-app-prod-eastus -n app-prod --query "defaultHostName" -o tsv)
```

Also: `az rest` calls *any* ARM REST endpoint directly, including ones with no dedicated `az` command yet — useful the week a new resource type ships and tooling hasn't caught up.

**Blind spot:** output is JSON-first with no typed objects to pipe further — every downstream step re-parses text, unlike PowerShell's object pipeline. Also slower to start per-invocation than you'd want in tight loops (a language SDK fits high-volume scripted operations better).

### Azure PowerShell (Az module)

The object-oriented alternative to az CLI (`Connect-AzAccount`, `Get-AzResourceGroup`, `New-AzWebApp`). If you already think in .NET/PowerShell — and coming from a C#/.NET background, you likely do — this is often the more natural fit than az CLI's string-and-JSON world.

```powershell
Connect-AzAccount
Set-AzContext -Subscription "Contracting-WealthMgmt"
Get-AzWebApp -ResourceGroupName rg-app-prod-eastus | Select-Object Name, State
```

**Power move:** everything returns real .NET objects, so you pipe straight into `Where-Object`, `Sort-Object`, `Select-Object`, or your own C# via the SDK types underneath — no JSON round-trip. Matters for a real automation script, not a one-liner.

**Blind spot:** most docs and community answers default to az CLI examples first — expect to translate a bit more than a CLI-first engineer would.

### Cloud Shell

A free, browser-hosted, ephemeral shell (Bash or PowerShell) with az CLI, kubectl, Bicep, and other tools preinstalled, backed by a small persistent file share you mount on first use.

**Power move:** already authenticated as you and network-adjacent to Azure — useful on a locked-down machine or a client's laptop. The `$Home/clouddrive` share persists scripts between sessions.

**Blind spot:** times out after inactivity, not for anything unattended/scheduled, and the underlying VM is shared/ephemeral — don't treat it as a place to leave state.

### Bicep + the Bicep VS Code tooling

Bicep is Microsoft's domain-specific language that compiles down to ARM JSON — it *is* ARM underneath, just with sane syntax, modules, loops, and type-checking. It is currently Microsoft's recommended authoring layer for Azure-only IaC (see [L06](./lessons/L06-iac-and-deployment.md)). ARM JSON itself is not deprecated, but nobody hand-authors new ARM JSON in 2026; you write Bicep and let it compile.

```bicep
param location string = resourceGroup().location
param appName string

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: '${appName}-plan'
  location: location
  sku: { name: 'P1v3' }
}

resource app 'Microsoft.Web/sites@2023-12-01' = {
  name: appName
  location: location
  properties: {
    serverFarmId: plan.id
  }
}
```

**Power move:** the VS Code Bicep extension type-checks live against the actual ARM schema for every resource type and API version — it red-squiggles a property that doesn't exist, before you ever deploy. Pair with `az deployment group what-if` for a human-readable diff of what a deployment *would* change:

```bash
az deployment group what-if -g rg-app-prod-eastus -f main.bicep -p appName=myapp
```

Also know the two deployment modes: **incremental** (default — only touches what's in the template, leaves everything else alone) vs **complete** (deletes any resource in the resource group that *isn't* in the template — dangerous, rarely what you want).

**Blind spot:** Bicep only targets ARM — if your org has any non-Azure infrastructure (a Cloudflare zone, a GitHub repo config, a Datadog dashboard) Bicep can't touch it; that's Terraform's multi-provider territory.

### Terraform (AzureRM provider)

HashiCorp's cross-cloud IaC tool, using the AzureRM provider to talk to ARM. The right choice when a shop is multi-cloud, or has already standardized tooling, modules, and state-management practices around Terraform (see [Terraform guide](../terraform/_index.md)).

```hcl
resource "azurerm_resource_group" "app" {
  name     = "rg-app-prod-eastus"
  location = "eastus"
}

resource "azurerm_service_plan" "app" {
  name                = "app-plan"
  resource_group_name = azurerm_resource_group.app.name
  location            = azurerm_resource_group.app.location
  os_type             = "Linux"
  sku_name            = "P1v3"
}
```

**Power move:** `terraform plan` gives the same "what would change" preview as Bicep's what-if, but across every provider you use — valuable when one deployment touches Azure *and* Cloudflare *and* Datadog in one apply.

**Blind spot:** the AzureRM provider can lag a brand-new Azure resource type's GA date — Bicep usually gets there first. State-file management (locking, remote backends, drift) is also a separate discipline Terraform imposes that Bicep/ARM's deployment history doesn't.

### Azure Resource Explorer

A dedicated web tool (`resources.azure.com`, or `Explorer (preview)` inside the portal) that shows the *raw* ARM JSON for every resource across every subscription you can see, live, with a tree navigator. It also lets you edit and PUT changes directly for advanced/undocumented scenarios.

**Power move:** when a resource has a property you know exists but can't find a portal control for, Resource Explorer shows it directly, at whatever API version you pick — also the fastest way to answer "what API version does this resource type support" without hunting docs.

**Blind spot:** read-mostly in spirit even though it technically allows writes — treat direct edits as an emergency escape hatch, not a workflow. No version history, no review, no rollback.

### Log Analytics / KQL

Log Analytics is the Kusto-powered query and storage backend underneath Azure Monitor — every log, most metrics, and (via workspace-based Application Insights) application traces all live in workspaces you query with **KQL** (Kusto Query Language) (see [L07](./lessons/L07-observability-and-kql.md)).

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| summarize FailCount = count() by bin(TimeGenerated, 5m), Name
| order by TimeGenerated desc
```

**Power move:** KQL's `join`, `union`, and `render` operators correlate across tables you'd never think to combine — e.g. joining `AppExceptions` against `AppDependencies` on `OperationId` to see what downstream call was in flight when an exception fired. Save recurring queries as a **query pack** so the team reaches for the same starting point instead of reinventing KQL each incident.

**Blind spot:** not real-time — meaningful ingestion latency (often minutes), so "is the VM's CPU spiking *right now*" wants Metrics Explorer, not a `Perf` query. Also sampling: App Insights samples telemetry by default under load, so a KQL count over `AppRequests` can undercount actual traffic unless you know the rate.

### Application Insights

The APM layer for application-level telemetry — requests, dependencies, exceptions, custom events, and distributed traces — surfaced from your .NET app via the Application Insights SDK/OpenTelemetry exporter. As of 2026 it is exclusively **workspace-based**: its data lives inside a Log Analytics workspace rather than a standalone classic resource (classic App Insights was fully retired February 2024 — don't build or study around it as current).

**Power move:** the **Application Map** auto-derives your service topology from real traced calls — no manual diagramming, and often the fastest way to show a client "here's how our services actually talk to each other" in week one. **Live Metrics** gives sub-second-latency signal (unlike the main KQL path) for the moments right after a deploy when you need to know *now* if error rates are climbing.

**Blind spot:** URL Ping Tests (synthetic uptime checks) retire September 30, 2026 — don't build new availability monitoring on them. Also, because it's workspace-based, App Insights now shares ingestion cost/quota with the rest of that Log Analytics workspace — size both together.

### Azure Storage Explorer

A free desktop (and portal-embedded) GUI for browsing Blob containers, File shares, Queues, and Tables across any storage account you have a connection string, SAS, or Entra RBAC access to.

**Power move:** it's one of the few places you can generate and test a SAS token interactively — right-click a container, "Get Shared Access Signature," pick permissions and expiry, copy the URL, verify it works before wiring it into an app.

**Blind spot:** not built for volume — moving thousands of blobs through the GUI is painful; that's **AzCopy** territory. It also won't show the storage account's redundancy/tier/networking config — that's portal or CLI.

### Azure Data Studio + SSMS against Azure SQL

Two query-client options for the Azure SQL family (Database, Managed Instance, or SQL on VM — see [L05](./lessons/L05-data-and-storage.md)): **SSMS** (SQL Server Management Studio, the long-standing Windows-only heavyweight) and **Azure Data Studio** (cross-platform, lighter, notebook-friendly).

**Power move:** both support Entra ID (Universal with MFA) authentication against Azure SQL — connect with your own identity and RBAC-scoped permissions instead of a shared SQL login/password, the pattern a regulated Wealth Management shop expects, and it pairs with the same `DefaultAzureCredential`/managed-identity story your .NET app uses (see [L02](./lessons/L02-entra-id-and-managed-identities.md)). Azure Data Studio's notebooks also mix markdown with runnable T-SQL — useful for a migration runbook.

**Blind spot:** neither tool provisions or scales the database — resizing a tier or standing up geo-replication is portal/CLI/Bicep work, not query-window work.

### Azure DevOps / GitHub Actions

Two CI/CD platforms, both current and supported in 2026 under Microsoft's dual-platform strategy: GitHub Actions is where new AI-native tooling and open-source-facing investment lands; Azure DevOps Pipelines remains the maintained backbone for enterprise/hybrid workflows, and it is *not* being deprecated wholesale (see [L06](./lessons/L06-iac-and-deployment.md), [GitHub Actions guide](../github-actions/_index.md), [CI/CD pipelines guide](../cicd-pipelines/_index.md)).

**Power move:** in either platform, authenticate deployments via a **service connection using Workload Identity Federation** rather than a stored secret or Personal Access Token — the pipeline exchanges a short-lived OIDC token for Azure credentials, nothing long-lived to leak. This matters concretely in 2026: Azure DevOps's **Global PATs fully decommission December 1, 2026**, so any pipeline still authenticating with one needs to move off regardless.

**Blind spot:** Azure DevOps **Public Projects retired** — existing ones auto-convert to private in 2027, anonymous access disabled; new open-collaboration work belongs on GitHub now. A narrower, easy-to-miss date: the Azure DevOps issuer in WIF service connections itself retires July 1, 2027 — existing WIF connections need reconfiguration ahead of that, not just PATs.

### Azure Migrate

A discovery-and-assessment service for planning a move from on-prem (or another cloud) into Azure — it inventories VMs, dependencies, and databases, then sizes and cost-estimates the Azure target before you commit to a migration wave.

**Power move:** its dependency-mapping draws real network-flow-derived diagrams of which on-prem servers actually talk to which — often the first time a client sees their own architecture drawn accurately, and a strong way to earn trust in week one (see [L10](./lessons/L10-architect-judgment.md)). For Azure SQL specifically, its Data Migration Assistant sibling flags SQL Server feature usage that determines whether **Azure SQL Database** is viable or the target has to be **Managed Instance** or **SQL on VM**.

**Blind spot:** planning/assessment only — once workloads are live in Azure, Migrate has nothing more to tell you; that's Azure Monitor/Cost Management territory from day two onward.

### Defender for Cloud

Microsoft's cloud security posture management (CSPM) and workload-protection service — it scores your subscriptions against a secure-configuration baseline and layers on threat detection for VMs, storage, containers, and databases (see [L08](./lessons/L08-security-and-governance.md)).

**Power move:** the **Secure Score** dashboard is a useful shorthand for a regulated shop's compliance conversation — a single number backed by concrete recommendations (enable disk encryption here, restrict this NSG rule there), exactly the artifact an auditor or nervous client stakeholder wants to see trending upward.

**Blind spot:** posture and threat detection, not request-level tracing — it won't tell you why *this specific* call was slow (that's Application Insights), and it doesn't enforce Azure Policy itself (Defender surfaces findings; Policy prevents drift — see [L08](./lessons/L08-security-and-governance.md)).

### Cost Management + Advisor

Cost Management is Azure's native spend-analysis and budgeting tool; Advisor layers on personalized recommendations (rightsizing, reservations, idle-resource cleanup) pulled from your actual usage patterns (see [L09](./lessons/L09-reliability-scale-and-cost.md)).

```bash
az consumption budget create \
  --budget-name monthly-app-budget \
  --amount 5000 \
  --time-grain Monthly \
  --category Cost \
  --scope /subscriptions/<sub-id>
```

**Power move:** cost analysis grouped **by tag** (not just by resource group) is the single most useful lens in a shop with shared infrastructure — it's how you answer "how much did *this specific project/client/environment* actually cost," exactly what a Wealth Management contract's finance stakeholders ask. Only works if tagging discipline (see [L01](./lessons/L01-resource-model-and-control-plane.md)) was enforced from day one.

**Blind spot:** budgets *alert*, they do not by default *block* spend — a firing alert doesn't stop a runaway resource from billing; that needs separate automation (e.g., an Action Group triggering a scale-down). Advisor's recommendations also lag real usage by some days — don't treat them as live telemetry.

### ARM template export

Every resource and resource group has an "Export template" action (portal, or `az group export`) that dumps its *current* live configuration as ARM JSON.

```bash
az group export --name rg-app-prod-eastus --output json > exported.json
bicep decompile exported.json
```

**Power move:** inheriting an unfamiliar subscription with hand-clicked resources and no IaC behind them? Export-then-decompile is the fastest path to a first-draft Bicep file that actually matches reality, instead of guessing at properties from docs.

**Blind spot:** exported templates are noisy — default values, generated names, properties you didn't consciously set — and aren't meant to be final authored IaC. Clean up aggressively, and don't use export as a substitute for actually maintaining Bicep/Terraform going forward.

## Choosing under pressure

**"Something in prod just broke, right now."**
Application Insights **Live Metrics** first (sub-second signal on error/request rate), then a KQL query against `AppExceptions`/`AppRequests` to see what's actually failing and since when. If it smells infrastructural, check Azure Monitor **Metrics Explorer** on the resource before reaching for KQL — Metrics is faster for "is this VM/App Service under load."

**"I need to know what changed."**
Activity Log (`az monitor activity-log list`) for control-plane changes (who deployed/deleted/modified what, when). For application behavior changes, App Insights' release annotations plus a KQL query bounded around the deploy timestamp.

**"Is this a security/compliance problem?"**
Defender for Cloud's Secure Score for posture; Azure Policy compliance state (see [L08](./lessons/L08-security-and-governance.md)) for a specific rule violation; Entra ID sign-in logs for an identity/access question specifically.

**"Why is the bill higher than expected?"**
Cost Management, cost analysis grouped by tag, filtered to the window in question. Cross-reference Advisor for idle/oversized resources. A single resource ballooning usually explains itself via Metrics Explorer (scale-out event, storage growth, egress spike).

**"I need to stand up something quickly and safely."**
`az deployment group what-if` against a Bicep file you already trust — never a hand-clicked portal resource for anything that needs to survive past a demo. Exploring what a resource looks like first? Portal's Automation tab or Resource Explorer, then translate into Bicep.

**"I inherited this subscription and don't know what's in it."**
`az resource list -o table` for a flat inventory, Resource Explorer for structure, Azure Migrate's dependency mapping if this is pre-migration on-prem discovery, Cost Management by tag to see where usage actually concentrates.

## Setup that pays rent

**Log in once, set default context, so every command lands in the right place:**

```bash
az login
az account list -o table
az account set --subscription "Contracting-WealthMgmt"
az configure --defaults group=rg-app-prod-eastus location=eastus
```

`az configure --defaults` means you stop passing `--resource-group`/`--location` on every command — saves keystrokes across a long session.

**PowerShell equivalent:**

```powershell
Connect-AzAccount
Get-AzSubscription
Set-AzContext -Subscription "Contracting-WealthMgmt"
```

**Tagging convention, decided once and enforced everywhere** (this is what makes Cost Management's by-tag view actually useful later — see [L01](./lessons/L01-resource-model-and-control-plane.md)):

```bash
az group create --name rg-app-prod-eastus --location eastus \
  --tags environment=prod project=wealthapp costCenter=CC-4471 owner=ben
```

**A saved KQL query pack**, so incident response starts from a shared query instead of everyone reinventing KQL under pressure:

```kusto
// Recent failures by operation — save this in the workspace's query pack
AppRequests
| where TimeGenerated > ago(2h)
| where Success == false
| summarize Failures = count() by OperationName, ResultCode
| order by Failures desc
```

**A budget alert, so a runaway resource surfaces before the invoice does:**

```bash
az consumption budget create \
  --budget-name app-monthly \
  --amount 3000 \
  --time-grain Monthly \
  --category Cost \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-app-prod-eastus
```

**A Bicep + what-if habit for every deployment**, not just new-resource creation:

```bash
az deployment group what-if -g rg-app-prod-eastus -f main.bicep -p @params.json
az deployment group create -g rg-app-prod-eastus -f main.bicep -p @params.json
```

Running `what-if` as a reflex before every `create` is the cheapest habit that prevents an incremental-mode surprise or an accidental complete-mode deletion.

## See also

- [Resource model and control plane](./lessons/L01-resource-model-and-control-plane.md) — the hierarchy every tool above ultimately operates on
- [Entra ID and managed identities](./lessons/L02-entra-id-and-managed-identities.md) — the identity model behind every `az login`, service connection, and Entra-auth'd SQL connection
- [IaC and deployment](./lessons/L06-iac-and-deployment.md) — Bicep, Terraform, and pipeline patterns in depth
- [Observability and KQL](./lessons/L07-observability-and-kql.md) — Azure Monitor, Application Insights, and real KQL query patterns
- [Security and governance](./lessons/L08-security-and-governance.md) — Key Vault, Azure Policy, Defender for Cloud, landing zones
- [Reliability, scale, and cost](./lessons/L09-reliability-scale-and-cost.md) — Cost Management, reservations, and reading a bill
- [concepts.md](./concepts.md) — the conceptual model behind these tools
- [dictionary.md](./dictionary.md) — Azure terms and their AWS equivalents at a glance
- [../aws/_index.md](../aws/_index.md) — the AWS guide this one is calibrated against
- [../terraform/_index.md](../terraform/_index.md) — Terraform in depth, beyond the AzureRM-provider specifics here
- [../github-actions/_index.md](../github-actions/_index.md) — GitHub Actions in depth
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md) — CI/CD pipeline design patterns generally
