# Infrastructure as Code and Deployment

> You describe the resources you want, Azure diffs that description against reality and reconciles the gap — the trick is knowing which authoring layer to write the description in, and which mode governs the diff.

**Tier:** Intermediate
**Lesson handle:** Given a resource group with drift (someone hand-edited a firewall rule in the portal), run a `what-if` against your Bicep template, correctly predict what it will report, then choose incremental vs complete deployment mode with a reason for your choice — and wire a GitHub Actions or Azure DevOps pipeline to do the same deploy via Workload Identity Federation, with zero stored secrets.

## TL;DR

- Every IaC tool on Azure — ARM JSON, Bicep, Terraform — ultimately talks to the same control plane: Azure Resource Manager (ARM). They are different front-ends to the same PUT/PATCH/DELETE API, not different deployment engines.
- **Bicep is Microsoft's recommended authoring layer** for native ARM deployments in 2026 — it compiles down to ARM JSON, so anything ARM can do, Bicep can do, with far less noise. Raw ARM JSON is legacy-but-supported: you'll read it in older repos, you shouldn't hand-author new templates in it.
- **Terraform's AzureRM provider** is the right call for multi-cloud shops or anywhere already standardized on Terraform — but its provider support for brand-new Azure services can lag Bicep by weeks, because Bicep ships from the Azure product teams themselves.
- **Incremental mode** (the default) only touches resources named in the template and leaves everything else in the resource group alone. **Complete mode** deletes anything in the resource group *not* declared in the template — it's the mode that actually enforces "the template is the truth."
- **`what-if`** is a dry-run: it computes and prints the diff between your template and live state without changing anything. Always run it before a complete-mode deploy, and treat "unexpected delete" in the output as a stop-the-line signal.
- Azure DevOps Pipelines and GitHub Actions solve the same problem (build → test → deploy) with different vocabularies — Azure DevOps has "service connections" and "environments with approvals" baked in as first-class governance objects; GitHub Actions has "environments" too but a thinner secrets/approval story unless you deliberately configure it.
- **Workload Identity Federation (WIF)** lets your pipeline authenticate to Azure using a short-lived OIDC token instead of a stored client secret or certificate — this is the current best practice for both platforms and it directly replaces the old "service principal with a secret sitting in a variable group" pattern.
- Environments + approvals give you a deployment gate that isn't code — a human (or a check) has to say yes before the pipeline is allowed to touch production, and Azure logs who approved what, when.

## Intuition

Think of ARM as a very literal building inspector who only ever looks at one thing: does the resource group currently match this blueprint? You can hand the inspector the blueprint in three different notations — dense legalese (ARM JSON), a plain-English summary written by someone who read the legalese for you (Bicep), or a translated version written by a completely different firm that also knows how to talk to this inspector (Terraform). The inspector doesn't care which notation you used; it reconciles either way.

Now the important part: when you hand over a blueprint, do you tell the inspector "add anything on this blueprint that's missing" (incremental — the polite contractor who leaves your existing spare furniture alone) or "make the room match this blueprint *exactly*, remove anything that isn't on it" (complete — the strict renovator who will throw out the lamp your coworker plugged in last week because it wasn't in the plans)? Most of the time you want the polite contractor. Occasionally — say, enforcing that a "locked down" subscription never accumulates untracked resources — you want the strict renovator, but you'd better preview what they're about to throw out first. That preview is `what-if`.

Pipelines are the delivery truck that gets the blueprint to the inspector in the first place. Azure DevOps and GitHub Actions are two different trucking companies with different paperwork — one (Azure DevOps) grew up inside enterprise IT with built-in checkpoints and sign-off forms (environments/approvals, service connections) baked into the org; the other (GitHub Actions) grew up as a lighter, YAML-native tool bolted directly onto your source repo, with governance features you opt into rather than inherit by default. Workload Identity Federation is the modern ID badge system: instead of the driver carrying a physical key that could be stolen or leaked (a client secret), the inspector's front desk trusts a badge that GitHub or Azure DevOps itself vouches for, freshly reissued every time, expiring almost immediately. Nothing sits in a drawer waiting to be stolen.

## What's actually happening

### The three authoring layers, and why they converge on one target

Azure Resource Manager (ARM) is the single control-plane API for every resource in Azure — you met this in L01. Every deployment tool, no matter what language it's written in, ends up submitting a JSON payload to an ARM deployment endpoint (`Microsoft.Resources/deployments` or, for Terraform, direct calls to each resource provider's REST endpoint under the hood). That means the mental model "resources declared, ARM reconciles" is identical across tools — what differs is authoring ergonomics and how each tool tracks *what it deployed last time*.

**ARM JSON templates** are the original, native format — a big JSON document with `parameters`, `variables`, `resources`, and `outputs` sections. They are verbose: a single storage account with a couple of settings can run 40+ lines, string interpolation for resource names requires nested `concat()`/`resourceId()` function calls, and there's no real type checking until deployment time. ARM JSON is **not deprecated** — templates written years ago still deploy fine, and some legacy pipelines and Azure Quickstart templates are still JSON — but Microsoft does not want you hand-authoring *new* ARM JSON in 2026.

**Bicep** is a domain-specific language that compiles 1:1 down to ARM JSON. It is **Microsoft's recommended authoring layer** for anything staying inside native ARM tooling. The pitch: same capability as ARM JSON (because it *is* ARM JSON under the hood, transpiled), radically less syntax, real modules, and — this is the part that matters for a fast-moving cloud — Bicep tracks newly-GA'd Azure resource types and API versions closer to day one, because it's built and maintained directly by the Azure product teams. A brand-new preview feature on a brand-new resource type is far more likely to have a working Bicep type definition on launch day than a working Terraform resource block.

A minimal Bicep file, storage account plus an app setting reference, looks like:

```bicep
param location string = resourceGroup().location
param storageAccountName string = 'st${uniqueString(resourceGroup().id)}'

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
  }
}

output storageAccountId string = storageAccount.id
```

Compare that to the equivalent ARM JSON — same resource, but the `resources` array entry alone runs longer than this entire file, plus a separate top-level `$schema`, `contentVersion`, and `parameters` block wrapping it. That size difference compounds fast once you have a real resource group with a dozen interdependent resources.

**Terraform with the AzureRM provider** is the right tool when the org already has Terraform state, pipelines, and expertise for AWS or GCP and doesn't want a second IaC stack just for Azure, or when multi-cloud is a genuine requirement rather than an aspiration. Terraform's model is subtly different from ARM-native tools: Terraform keeps its *own* state file (locally, or — properly — in a remote backend like an Azure Storage blob container with state locking) that records what it believes it deployed last. On `terraform plan`, it diffs that state file against both the `.tf` config *and* a live read of Azure, then proposes changes. This is a different reconciliation model from Bicep/ARM, which have no separate state file — ARM deployment history *is* the record, queried live at deploy time. The practical consequence: Terraform state can drift from reality or get corrupted/locked in ways that are a whole troubleshooting subject of their own, whereas Bicep/ARM's model has no separate state artifact to protect. See the standalone [terraform](../../terraform/_index.md) guide for the deep dive on state, backends, and workspaces — this lesson only covers the Azure-specific angle.

Equivalent Terraform HCL for the same storage account:

```hcl
resource "azurerm_storage_account" "example" {
  name                     = "st${random_string.suffix.result}"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
  min_tls_version          = "TLS1_2"
  allow_nested_items_to_be_public = false
}
```

Structurally similar to Bicep at this scale — the real difference shows up in provider lag (a service that GA'd last month may not have a Terraform resource yet, or may only expose it via the escape-hatch `azapi` provider) and in the separate-state-file operational overhead.

### Incremental vs complete mode

When you submit an ARM deployment (via `az deployment group create`, whether the source was Bicep or JSON), you choose a deployment mode:

- **Incremental (default):** ARM adds or updates any resource declared in the template. Resources that already exist in the resource group but are *not* mentioned in the template are left completely alone. This is the safe default — it composes well when multiple templates or manual changes coexist in one resource group.
- **Complete:** ARM adds/updates declared resources *and deletes anything in the resource group that isn't in the template*. This is how you actually enforce "this template is the entire truth about this resource group" — useful for tightly-governed resource groups where any undeclared resource is itself a policy violation you want auto-remediated.

Complete mode is powerful and dangerous in the same breath: if someone manually added a Key Vault to "just test something quickly" in a resource group you deploy in complete mode, the next deployment silently deletes it. This is precisely why `what-if` exists.

```bash
az deployment group create \
  --resource-group rg-wealthapp-prod \
  --template-file main.bicep \
  --mode Complete
```

### `what-if`: the dry run

`az deployment group what-if` computes the same diff a real deployment would produce — resources to Create, Modify, Delete, Ignore, NoChange — without touching anything. It works with either mode, but it earns its keep most on complete-mode deploys, where the blast radius of "oops" is a silent deletion rather than a silent no-op.

```bash
az deployment group what-if \
  --resource-group rg-wealthapp-prod \
  --template-file main.bicep \
  --mode Complete
```

Output uses color-coded symbols (`+` create, `~` modify, `-` delete, `=` no change) and, critically, will call out property-level changes inside a resource that's merely being modified — e.g., it will show you that a NSG rule's `sourceAddressPrefix` is changing from `10.0.0.0/8` to `Internet`, not just that "the NSG will be modified." Reading a `what-if` diff carefully for unplanned `-` (delete) lines is the single habit that prevents the worst class of IaC incident: an engineer runs a routine template update, doesn't notice someone's manual Key Vault is about to vanish because they only skimmed for "did my change apply," and finds out in the incident channel twenty minutes later.

```mermaid
flowchart LR
    A[Template: Bicep or ARM JSON] --> B{what-if}
    B --> C[Diff report: create / modify / delete / no-change]
    C -->|looks right| D[az deployment group create]
    C -->|unexpected delete!| E[Stop — investigate drift]
    D --> F[ARM reconciles resource group]
```
*`what-if` is the gate between "I think this template is right" and "this template actually ran."*

### Pipelines: Azure DevOps vs GitHub Actions

Both are CI/CD orchestrators that run YAML-defined jobs on triggers (push, PR, schedule, manual). Azure DevOps Pipelines predates GitHub Actions in the Microsoft ecosystem and is the more enterprise-oriented of the two: it ships with **service connections** (a managed, reusable credential object scoped to a project, referenced by name in pipeline YAML rather than pasted inline) and **environments with approvals/checks** as native, governed objects with an audit trail, independent of whatever repo the pipeline lives in. GitHub Actions is YAML-native and lives directly alongside your code as `.github/workflows/*.yml`; it has its own **environments** concept (protection rules, required reviewers, wait timers, environment-scoped secrets) but you configure that governance yourself per-repo rather than inheriting an org-wide service-connection catalog.

Neither platform is being deprecated — this is a genuinely common misconception worth naming precisely because it's wrong. **Azure DevOps is actively maintained in 2026** and continues to ship new features (for example, Managed DevOps Pools, which run pipeline agents on Spot VM capacity for a cost saving over always-on self-hosted agents). Microsoft's actual posture is a dual-platform strategy: GitHub is where the AI-native and open-source investment goes, Azure DevOps stays as the supported enterprise/hybrid workflow backbone, particularly where an org already has deep Azure Boards/Repos/Pipelines investment. What genuinely *is* changing, narrowly: Azure DevOps Public Projects are retired (existing ones convert to private by 2027), **Global Personal Access Tokens are fully decommissioned December 1, 2026**, and the Azure DevOps OIDC issuer used in Workload Identity Federation service connections is scheduled to retire July 1, 2027 (a newer issuer replaces it — if you're setting up WIF service connections now, use current guidance, not a two-year-old tutorial). None of that is "Azure DevOps is going away" — it's targeted hygiene, mostly pushing people off long-lived secrets and onto federated identity, which is the same direction GitHub Actions is pushing.

A minimal Azure DevOps pipeline that runs a Bicep what-if then deploys:

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: AzureCLI@2
    displayName: What-If
    inputs:
      azureSubscription: 'sc-wealthapp-prod'   # service connection name
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        az deployment group what-if \
          --resource-group rg-wealthapp-prod \
          --template-file infra/main.bicep \
          --mode Incremental

  - task: AzureCLI@2
    displayName: Deploy
    inputs:
      azureSubscription: 'sc-wealthapp-prod'
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        az deployment group create \
          --resource-group rg-wealthapp-prod \
          --template-file infra/main.bicep \
          --mode Incremental
```

Note the pipeline never sees a client secret — `azureSubscription: 'sc-wealthapp-prod'` references a service connection object configured once (in project settings), and that service connection is itself backed by Workload Identity Federation, not a stored credential.

The equivalent in GitHub Actions:

```yaml
name: deploy-infra
on:
  push:
    branches: [main]

permissions:
  id-token: write   # required for OIDC/WIF
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4

      - uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
          # note: no client-secret — federated via OIDC

      - name: What-If
        run: |
          az deployment group what-if \
            --resource-group rg-wealthapp-prod \
            --template-file infra/main.bicep \
            --mode Incremental

      - name: Deploy
        run: |
          az deployment group create \
            --resource-group rg-wealthapp-prod \
            --template-file infra/main.bicep \
            --mode Incremental
```

The `permissions: id-token: write` line is the tell that this job is using OIDC/WIF rather than a secret — GitHub mints a short-lived, workflow-scoped token and Entra ID trusts it because you registered GitHub's OIDC issuer as a federated credential on an app registration ahead of time (no client secret involved anywhere in this file).

### Workload Identity Federation, concretely

The old pattern: create a service principal in Microsoft Entra ID, generate a client secret (or certificate) for it, paste that secret into a pipeline variable group or GitHub encrypted secret, and hope it gets rotated before it leaks or expires. That secret is a standing credential — if it leaks, whoever has it can authenticate as that identity from anywhere, indefinitely, until someone notices and rotates it.

**Workload Identity Federation** removes the standing secret entirely. Instead, you configure a **federated credential** on an Entra ID app registration (or on a user-assigned managed identity) that says, in effect, "trust OIDC tokens issued by *this specific* GitHub Actions workflow (repo + branch/environment) or *this specific* Azure DevOps service connection, with no separate secret required." At runtime, the pipeline's runner requests a short-lived OIDC token from its own platform (GitHub's or Azure DevOps's token endpoint), presents that token to Entra ID, and Entra ID exchanges it for a normal Azure access token — because the federated credential configuration already establishes trust for tokens matching that exact subject claim. The token is minted fresh per run and expires in minutes; there is nothing sitting in a vault or variable group to steal.

Setting this up (conceptual steps, az CLI):

```bash
# 1. Create (or reuse) an app registration
az ad app create --display-name sp-wealthapp-deploy

# 2. Create a federated credential trusting a specific GitHub repo + branch
az ad app federated-credential create \
  --id <app-object-id> \
  --parameters '{
    "name": "github-main-branch",
    "issuer": "https://token.actions.githubusercontent.com",
    "subject": "repo:my-org/wealthapp:ref:refs/heads/main",
    "audiences": ["api://AzureADTokenExchange"]
  }'

# 3. Assign RBAC to the app's service principal at the resource group scope
az role assignment create \
  --assignee <app-client-id> \
  --role Contributor \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-wealthapp-prod
```

Azure DevOps service connections created via the "Workload Identity Federation" auth type do the equivalent wiring for you through the UI, registering Azure DevOps's own OIDC issuer as the trusted subject instead of GitHub's.

### Environments and approvals

An **environment** in either platform is a named deployment target (`dev`, `staging`, `production`) that a pipeline job deploys "into," and which can carry protection rules independent of the pipeline YAML itself. In Azure DevOps, environments live under Pipelines → Environments and support **approvals and checks** — a named list of approvers who must sign off before a deployment job targeting that environment proceeds, plus checks like business-hours restrictions, branch-control gates, or invoking an Azure Function to run a custom gate. In GitHub Actions, environments live in repo Settings → Environments and support **required reviewers**, a **wait timer**, and **deployment branch restrictions** (e.g., only `main` can deploy to `production`), plus environment-scoped secrets that are only injected into jobs targeting that specific environment.

The practical value in a regulated shop (this matters directly for a Wealth Management engagement): approvals give you an audit trail that isn't just "the pipeline ran" — it's "this named human clicked approve, at this timestamp, for this specific deployment." That's frequently a compliance requirement in its own right, separate from whether the deployment itself succeeded.

```mermaid
sequenceDiagram
    participant Dev as Developer (push to main)
    participant CI as Pipeline (build + test)
    participant Env as Environment: production
    participant Appr as Approver
    participant ARM as Azure Resource Manager

    Dev->>CI: push triggers workflow/pipeline
    CI->>CI: build, unit test, what-if
    CI->>Env: request deployment to "production"
    Env->>Appr: notify required reviewer
    Appr-->>Env: approve
    Env->>ARM: run az deployment group create (via WIF token)
    ARM-->>Env: deployment succeeded
```
*The approval gate sits between "pipeline is ready to deploy" and "deployment actually happens" — it is a human checkpoint, not a code checkpoint.*

## The workflow (copy this)

1. Author infrastructure in Bicep (default choice for Azure-only work) under `infra/main.bicep`, with parameter files per environment (`infra/main.dev.bicepparam`, `infra/main.prod.bicepparam`).
2. Validate syntax and catch obvious errors locally: `az bicep build --file infra/main.bicep` (compiles to JSON, surfaces type errors).
3. Run `az deployment group what-if` against the target resource group and actually read the diff — look specifically for unexpected `-` (delete) lines if you're in or moving to complete mode.
4. Choose deployment mode deliberately: incremental for shared/composable resource groups, complete only for resource groups you fully own end-to-end and want auto-remediated against drift.
5. Set up a federated credential (Workload Identity Federation) on an app registration or user-assigned managed identity, scoped to the exact repo/branch or Azure DevOps service connection that will run the deploy — no client secret created.
6. Assign the minimum RBAC role needed (usually `Contributor` scoped to the resource group, not the subscription) to that identity.
7. Wire the pipeline: Azure DevOps service connection (auth type: Workload Identity Federation) or GitHub Actions `azure/login@v2` with `permissions: id-token: write` and no `client-secret` input.
8. Define an `environment` (production, staging) with required approvers, and gate the deploy job behind it so nothing reaches production without a named human sign-off.
9. Run the pipeline: build → what-if → (approval gate) → deploy → post-deploy smoke test.
10. Re-run `what-if` on a schedule (or before every deploy) even against a stable resource group — it's your drift detector, catching anything anyone changed by hand in the portal.

## Produce the artifact

Build a two-file Bicep module (a storage account + an app setting depending on it), commit it to a scratch repo, and:

1. Deploy it once via `az deployment group create --mode Incremental`.
2. Manually add an unrelated resource (a second, throwaway storage account) to the same resource group via the portal.
3. Run `az deployment group what-if --mode Complete` against the original template and read the output — confirm it flags the manually-added storage account for deletion.
4. Write a one-page note (for your own reference) stating: which mode you'd use for this resource group in a real engagement and why, what the `what-if` output told you that a plain deploy wouldn't have, and a sketch of the federated-credential JSON you'd register for a GitHub Actions workflow deploying this template — scoped to exactly one repo and branch.

This exercise is deliberately small — the goal is to *feel* the incremental/complete distinction firsthand rather than read about it, because the failure mode (an unplanned delete in a shared resource group) is exactly the kind of thing that's obvious in hindsight and invisible until you've watched `what-if` catch it once.

## Pitfalls

- **Running complete mode against a resource group other teams also deploy into.** The tell: a deployment that used to be routine now deletes a colleague's resource every time they add something outside your template. Complete mode assumes single-owner, single-source-of-truth resource groups — never share one with anyone using a different pipeline or manual changes.
- **Skipping `what-if` because "it's just a small change."** The tell: an incident retro where someone says "I didn't think that field would touch anything else" — property-level cascades (e.g., changing a VNet's address space forces subnet recreation) are exactly what `what-if` surfaces and a diff-less deploy doesn't.
- **Treating a stored service-principal secret as "temporary until we get to WIF."** The tell: that secret is still in the variable group eighteen months later, because migrating credentials is never anyone's top priority until an audit or a leak forces it. Set up WIF at initial pipeline creation, not as a retrofit.
- **Scoping the federated credential's RBAC assignment at the subscription instead of the resource group.** The tell: a pipeline meant to deploy one app's infrastructure can also touch every other resource group in the subscription — least-privilege violation waiting to be discovered by a security review, not by you.
- **Assuming Terraform's AzureRM provider has day-one support for a just-announced Azure service.** The tell: `terraform plan` errors on an unrecognized resource type or argument for something the Azure docs describe as GA — check the provider's release notes/changelog before committing to Terraform for a service you know is brand-new; the `azapi` provider or a temporary Bicep module can bridge the gap.
- **Confusing environment "approvals" with branch protection rules.** The tell: someone assumes requiring PR review on `main` is equivalent to requiring deployment approval — it isn't; a merged PR can still auto-deploy with no human confirming the *deployment* itself unless the environment's own approval gate is configured separately.
- **Believing Azure DevOps is being phased out and therefore not worth learning.** The tell: skipping Azure DevOps content prep for an interview at a shop that's visibly using Boards/Repos/Pipelines — plenty of enterprise .NET shops, especially regulated ones, run Azure DevOps as their primary CI/CD system in 2026, not GitHub Actions.

## Common misconception

> "ARM JSON is deprecated — you should never see it in a real codebase anymore."

Not accurate. ARM JSON is legacy-but-fully-supported: existing templates keep deploying, and Bicep itself compiles *to* ARM JSON, so it never actually goes away as a wire format — it's the hand-authoring of new JSON templates that's discouraged, not the format's existence.

> "Incremental mode is 'safe' and complete mode is 'dangerous,' so just always use incremental."

Incremental mode is the safer default, but it also means your template is *not actually a complete description of the resource group* — anything added outside it silently persists forever, including things that should have been cleaned up. Complete mode, used deliberately on a resource group you fully own, is how you get real configuration-drift enforcement; the danger is using it carelessly on a shared resource group, not using it at all.

> "Workload Identity Federation is Azure DevOps-only, or GitHub Actions-only."

Both platforms support WIF against Entra ID — the federated-credential concept and the underlying OIDC token exchange are the same on the Entra ID side; only the exact issuer URL and subject-claim format differ between the two platforms' token services.

> "Azure DevOps is being deprecated in favor of GitHub Actions."

Microsoft's actual posture is dual-platform: GitHub gets the newer AI-native investment, Azure DevOps remains the supported enterprise/hybrid CI/CD backbone with its own ongoing feature development. Specific narrow items are retiring (Public Projects, Global PATs by Dec 1 2026, the current WIF service-connection issuer by July 2027) — that is targeted hygiene, not a platform-wide sunset.

## Check yourself

<details><summary>You run `az deployment group what-if --mode Complete` and the output shows a Key Vault marked for deletion that you didn't expect. What does that tell you, and what's your next move?</summary>
It tells you the Key Vault exists in the resource group but is not declared anywhere in your template — either it was created manually/out-of-band, or it belongs in the template and someone forgot to add it. Next move: stop, do not deploy, and find out which — either add it to the template if it's supposed to be there, or confirm with whoever owns it that it's safe to remove before proceeding.
</details>

<details><summary>Why would a shop deliberately choose Terraform's AzureRM provider over Bicep, given Bicep is Microsoft's recommended default?</summary>
Because they're multi-cloud (Terraform gives one tool and one state model across AWS/GCP/Azure) or because the org has already standardized tooling, pipelines, and expertise around Terraform — the cost of a second, Azure-only IaC stack outweighs Bicep's tighter day-one coverage of new Azure services.
</details>

<details><summary>What specifically does Workload Identity Federation eliminate that a traditional service-principal-with-secret setup requires?</summary>
It eliminates the standing, long-lived credential (client secret or certificate) that would otherwise sit in a variable group or encrypted secret store. WIF exchanges a short-lived, per-run OIDC token (minted by GitHub's or Azure DevOps's own token service) for an Azure access token via a pre-registered federated-credential trust relationship — there is no secret to leak, rotate, or expire unexpectedly.
</details>

<details><summary>An Azure DevOps environment has three required approvers configured. A GitHub Actions environment has one required reviewer and a five-minute wait timer. What governance property do both share that a merged pull request alone does not provide?</summary>
Both gate the actual deployment step itself, independent of code review — someone (or a timed pause) must explicitly clear the deployment to production, separate from and after whatever code review already happened on the PR. A PR merge alone only gates the *code*, not the *deployment action*.
</details>

<details><summary>Why is running `what-if` in incremental mode still worth doing, even though incremental mode never deletes anything?</summary>
Because incremental mode can still silently *modify* existing resources in ways you didn't intend — property-level changes (like a firewall rule's address range or a SKU downgrade) that ripple into resource recreation or unexpected downtime. `what-if` surfaces exactly which properties change and whether a resource will be recreated versus updated in place, which a plain deploy log doesn't show you until after the fact.
</details>

<details><summary>Your app registration's federated credential is scoped with subject `repo:my-org/wealthapp:ref:refs/heads/main`. A developer pushes the same workflow from a feature branch. What happens, and why?</summary>
The OIDC token exchange fails — the subject claim in the token from the feature-branch run won't match the `ref:refs/heads/main` condition on the federated credential, so Entra ID refuses to issue an Azure access token. This is by design: the federation trust is scoped to exactly the branch (or environment) you configured, so lower-trust branches can't silently deploy with production-level credentials.
</details>

## Terms used

- **ARM (Azure Resource Manager)** — the single control-plane API every deployment tool ultimately submits to. See [../dictionary.md](../dictionary.md).
- **Bicep** — Microsoft's recommended DSL for authoring ARM deployments; compiles to ARM JSON. See [../dictionary.md](../dictionary.md).
- **Incremental mode** — deployment mode that only adds/updates resources named in the template. See [../dictionary.md](../dictionary.md).
- **Complete mode** — deployment mode that also deletes resources in the resource group not declared in the template. See [../dictionary.md](../dictionary.md).
- **what-if** — a dry-run diff of a deployment against live state, no changes applied. See [../dictionary.md](../dictionary.md).
- **Service connection** — a reusable, managed credential object in Azure DevOps that pipelines reference by name. See [../dictionary.md](../dictionary.md).
- **Workload Identity Federation (WIF)** — OIDC-based token exchange that replaces stored client secrets for pipeline-to-Azure authentication. See [../dictionary.md](../dictionary.md).
- **Environment (pipeline)** — a named deployment target that can carry approval/protection rules independent of pipeline YAML. See [../dictionary.md](../dictionary.md).
- **Federated credential** — the trust configuration on an app registration/managed identity that names which external OIDC issuer and subject claim is trusted. See [../dictionary.md](../dictionary.md).

## Going deeper

- Previous: [L05 — Data and Storage](./L05-data-and-storage.md) — the resources this lesson's templates are usually declaring.
- Next: [L07 — Observability, Azure Monitor, and KQL](./L07-observability-and-kql.md) — once deployed, how you watch what you built.
- Also relevant: [L02 — Entra ID and Managed Identities](./L02-entra-id-and-managed-identities.md) for the app-registration/federated-credential mechanics this lesson assumes.
- Companion guide: [../../terraform/_index.md](../../terraform/_index.md) for the full Terraform state/backend/workspace deep dive not repeated here.
- Companion guide: [../../cicd-pipelines/_index.md](../../cicd-pipelines/_index.md) for pipeline design patterns that generalize beyond Azure specifically.
- Companion guide: [../../github-actions/_index.md](../../github-actions/_index.md) for GitHub Actions mechanics beyond the Azure-deploy slice covered here.
- Companion guide: [../../environments/_index.md](../../environments/_index.md) for the broader environments-and-promotion model this lesson's approval gates plug into.
- If AWS is your reference point: this lesson's ARM/Bicep/Terraform triad is roughly analogous to CloudFormation/CDK/Terraform on AWS — same shape (native-first-party IaC vs a third-party multi-cloud tool), different names.
