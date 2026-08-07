# Identity Is the Foundation — Entra ID, RBAC, and Managed Identities

> Every "who can do what, to which resource" question in Azure — from a developer clicking around the portal to a running app reading a secret — resolves back to one directory of identities and one authorization system layered on top of it.

**Tier:** Novice
**Lesson handle:** Stand up an app registration, grant a managed identity `Key Vault Secrets User` scoped to a single resource group, and pull a secret into a .NET app at runtime using `DefaultAzureCredential` — with zero passwords or connection strings in config.

## TL;DR

- **Microsoft Entra ID (formerly Azure Active Directory)** is the one directory of identities — users, groups, and application/service identities — that every Azure subscription trusts for authentication. There is no per-subscription user database (AWS has per-account IAM users as a default trap; Entra ID is tenant-wide and subscriptions merely attach to it).
- A **tenant** is your organization's dedicated instance of Entra ID. A **directory** is effectively the same thing viewed from the data side — in casual speech people say them interchangeably, but "tenant" is the identity boundary and "directory" is the object store inside it.
- **App registrations** define an application's identity in the directory; a **service principal** is the local, tenant-specific instantiation of that identity that actually gets granted permissions (roughly: app registration is the class, service principal is the instance).
- **RBAC (role-based access control)** in Azure is assigned at a **scope** — management group, subscription, resource group, or single resource — and **inherits downward**: a role granted at a resource group applies to every resource inside it, automatically, forever (until someone changes it).
- Azure splits every resource into a **control plane** (ARM — "can this identity manage/configure this resource") and a **data plane** (the resource's own API — "can this identity read/write the data inside it"), and these are authorized *separately*, which trips up almost everyone the first time they hit a "you can see the storage account but not its blobs" wall.
- A **managed identity** is an identity Azure creates and rotates the credentials for automatically, attached to a compute resource, so your code never holds a secret to authenticate itself — it just asks the local Azure infrastructure for a token.
- **System-assigned** managed identities live and die with the one resource they're attached to; **user-assigned** managed identities are standalone objects you can attach to many resources and reuse.
- `DefaultAzureCredential` is the standard .NET pattern that tries a sequence of credential sources (environment variables, managed identity, Visual Studio, Azure CLI, and more) so the *same code* authenticates locally during development and via managed identity once deployed — no `#if DEBUG` credential branching.

## Intuition

Think of Entra ID as the building's central badge office, not a badge office per floor. In an AWS mental model you're used to IAM being scoped per-account — each AWS account effectively runs its own tiny identity system, and cross-account access is a deliberate, visible bridge (a role with a trust policy). Azure inverts that: **the directory is the top-level thing**, and subscriptions are more like floors in the building that all trust the *same* badge office. Your corporate email login, your CI pipeline's identity, and the app running in production are all badges issued by the same office, just with different clearance levels stamped on them.

Now, two separate lines of authority run through that building, and conflating them is the single most common Azure-newcomer mistake. The first line is: **"is your badge even allowed to open this door?"** — that's RBAC, evaluated by ARM, the control plane. The second line is: **"once you're in the room, what can you actually touch?"** — that's the resource's own data-plane authorization, which historically meant separate keys or connection strings, but increasingly (and this lesson's whole point) can *also* be RBAC, just evaluated by the resource itself instead of by ARM. A Contributor role on a Storage Account (control plane) lets you rotate its keys and change its configuration in the portal — it does **not**, by itself, let you list the blobs inside it. That surprises everyone once, expensively, usually at 2am during an incident.

Managed identity is the payoff for getting all of this right: instead of a service principal's password (a "client secret") sitting in a config file or a Key Vault that itself needs a credential to unlock, Azure's own compute host — the VM, the App Service sandbox, the Function's host process — hands your app a short-lived token on request, over a link-local address only that instance can reach. Nobody typed a password in. Nobody can steal a password that was never written down.

```mermaid
sequenceDiagram
    participant App as .NET App (App Service)
    participant IMDS as Instance Metadata Endpoint (169.254.169.254)
    participant Entra as Microsoft Entra ID
    participant KV as Key Vault (data plane)

    App->>IMDS: Request token for Key Vault resource
    IMDS->>Entra: Exchange managed identity for access token
    Entra-->>IMDS: Short-lived access token (~ minutes to hours)
    IMDS-->>App: Access token
    App->>KV: GET secret, Authorization: Bearer <token>
    KV->>KV: Check RBAC: does this identity have Key Vault Secrets User at this scope?
    KV-->>App: Secret value
```
*Caption: the app never sees a password — it exchanges its identity for a token, and Key Vault enforces RBAC on the request.*

## What's actually happening

**Tenant vs. directory, precisely.** When you create an Azure account, Microsoft creates (or attaches you to) a Microsoft Entra ID tenant — a dedicated, logically isolated instance of the directory service identified by a GUID (the tenant ID) and usually a `*.onmicrosoft.com` domain, plus your verified custom domain(s). "Directory" is the noun for the data inside that tenant: users, groups, app registrations, service principals, devices. In the portal, "Microsoft Entra ID" *is* the directory blade. One tenant can have many subscriptions hanging off it (billing/resource containers), and — less commonly, but you'll see it in enterprise engagements — one subscription can only ever trust exactly one tenant at a time for RBAC purposes, though it can be moved between tenants administratively.

**App registrations vs. service principals — the class/instance split.** When you register an application in Entra ID (`az ad app create` or the portal's "App registrations" blade), you create a *global* definition of that app's identity: its name, redirect URIs (for interactive sign-in flows), API permissions it's requesting, and its `client ID` (also called `application ID`). That registration by itself grants nothing and can authenticate nowhere. To actually *use* that identity in your tenant, Entra ID creates a **service principal** — a local, tenant-specific object that is the thing you actually assign RBAC roles to. If your app is multi-tenant (installed into other organizations' directories), each of those directories gets its own service principal referencing the same app registration; the registration is the template, the service principal is the local install. For everyday single-tenant line-of-business apps this distinction feels academic until the day someone asks "why can't I find a role assignment on the app registration" — you can't, because role assignments live on the service principal.

Client secrets and certificates live on the app registration and are handed out to non-Azure-hosted callers (a CI pipeline, an on-prem service, a third-party integrator) that have no managed identity option. Every client secret is a shared password sitting in someone's config, which is precisely the problem managed identities exist to eliminate for anything actually running *inside* Azure.

**RBAC scope and inheritance.** A role assignment is a triple: **(security principal, role definition, scope)**. The scope is a resource ID prefix — management group, subscription, resource group, or a single resource — and Azure evaluates a request by walking *up* from the resource being touched through every scope level, collecting every role assignment that applies at or above that point. A `Contributor` grant at the resource group flows down to every resource inside it, present or future — this is why "assign broad roles high in the hierarchy" is a real production incident waiting to happen, not just a theoretical footgun: add a new resource to that group next quarter, and every principal with a group-level role assignment silently gains access to it, with no additional configuration action taken. The fix pattern most shops converge on is scoping as low as the task allows — a pipeline's service principal gets `Contributor` on exactly the one resource group it deploys into, not the subscription.

Built-in roles worth knowing cold at this tier: `Owner` (full control plus can manage RBAC itself), `Contributor` (full control, cannot manage RBAC or grant others access), `Reader` (read-only, control plane only), and the granular data-plane roles like `Storage Blob Data Reader` or `Key Vault Secrets User` that you'll assign constantly once managed identities enter the picture. Custom roles exist (a JSON document listing allowed/denied `Actions` and `DataActions`) for when the built-ins don't fit, but reach for a built-in first — custom roles are one more thing someone has to understand six months from now when you're gone.

**Control plane vs. data plane, concretely.** ARM (Azure Resource Manager) is the single control plane for *every* resource type in Azure — it's the API the portal, `az` CLI, PowerShell, Bicep, and Terraform all ultimately call to create, read, update, delete, and *authorize management of* resources. Control-plane RBAC governs actions like "restart this VM," "read this Storage Account's configuration," "rotate this Storage Account's access keys." It does not by itself govern the *contents* — the blobs, queue messages, key vault secrets, SQL rows — because those live behind the resource's own data-plane API, which historically used its own credential (a storage account key, a SQL login, a Key Vault access policy) entirely disconnected from Entra ID. The industry-wide (not just Azure) trend for the last several years has been folding data-plane authorization into the *same* RBAC system, so one identity model covers both — that's exactly what `Storage Blob Data Reader` and `Key Vault Secrets User` are: data-plane roles, assignable at resource scope, checked by the resource's own API instead of by ARM, but using the same directory identity and the same `az role assignment` verb you already know. Some services (classic Key Vault access policies being the noteworthy holdout) still support a separate, older, non-RBAC data-plane permission model; know that both exist so a legacy Key Vault doesn't confuse you when RBAC role assignments alone don't unlock its secrets — check whether it's still on the vault's classic access-policy model before troubleshooting.

**Managed identity, system- vs. user-assigned.** A **system-assigned managed identity** is created and destroyed in lockstep with exactly one resource — enable it on an App Service, and Azure creates a service principal in your tenant tied 1:1 to that App Service's lifecycle; delete the App Service, the identity vanishes with it. This is the right default for the common case: one app, one identity, no sharing, no cleanup burden. A **user-assigned managed identity** is a standalone Azure resource in its own right (`Microsoft.ManagedIdentity/userAssignedIdentities`) with its own lifecycle, which you then *attach* to one or more compute resources — three Function Apps that all need the same Key Vault access can share one user-assigned identity instead of you managing three separate role assignments. Reach for user-assigned when identity needs to outlive a single resource (you're about to blue-green swap the App Service and don't want the identity — and its role assignments — to reset) or when multiple resources genuinely share one permission set; default to system-assigned otherwise, because it's one less standalone object to track, secure, and eventually orphan.

**`DefaultAzureCredential`, and why it's the shape it is.** The `Azure.Identity` package's `DefaultAzureCredential` is a *chain of credential attempts*, tried in order until one succeeds: environment variables (`AZURE_CLIENT_ID` etc., for service-principal-with-secret scenarios like some CI runners), then managed identity (works only when actually running in Azure), then Visual Studio's signed-in account, then the Azure CLI's signed-in session, and a few more. The entire point is that the *same unmodified code* runs on your dev machine (falling through to your `az login` session) and in production (falling through to the managed identity) — you are not supposed to write `if (env == "Production") use ManagedIdentityCredential() else use AzureCliCredential()`. That branchless portability is also its one real cost: the chain does real network probing at each attempted step, which adds latency and, worse, ambiguity — if a step's SDK version has a bug or a step times out unexpectedly, diagnosing *which* credential source actually fired (or silently failed and fell through) takes real log-diving. Production-hardened services often pin directly to `new ManagedIdentityCredential()` once they're confident they'll only ever run in Azure, trading the dev/prod code-parity convenience for a single deterministic auth path with no probing overhead.

## The workflow (copy this)

Assumes `az login` has already run and you're pointed at the right subscription (`az account set --subscription <name-or-id>`).

```bash
# 1. Register an app (only needed if something OUTSIDE Azure — e.g. a CI system —
#    needs to authenticate; skip straight to step 4 if it's an in-Azure resource).
az ad app create --display-name "billing-pipeline-app"

# 2. Confirm the service principal Entra created for that registration.
az ad sp list --display-name "billing-pipeline-app" --query "[].{name:displayName, appId:appId, spObjectId:id}"

# 3. If it truly needs a secret (no managed identity option available), mint one.
#    Prefer Workload Identity Federation over this wherever the caller supports it.
az ad app credential reset --id <app-id> --display-name "ci-secret" --years 1

# 4. Enable a system-assigned managed identity on an App Service (the common in-Azure case).
az webapp identity assign --name my-billing-api --resource-group rg-billing-prod

# 5. Grant that identity a data-plane role, scoped to ONE Key Vault, not the subscription.
principalId=$(az webapp identity show --name my-billing-api --resource-group rg-billing-prod --query principalId -o tsv)
vaultId=$(az keyvault show --name kv-billing-prod --query id -o tsv)

az role assignment create \
  --assignee-object-id "$principalId" \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Secrets User" \
  --scope "$vaultId"

# 6. Verify the assignment landed at the scope you expect (not silently inherited from higher up).
az role assignment list --assignee "$principalId" --all -o table
```

```csharp
// Program.cs — .NET app reading a Key Vault-backed secret with zero passwords in config
var builder = WebApplication.CreateBuilder(args);

var keyVaultUri = new Uri("https://kv-billing-prod.vault.azure.net/");
builder.Configuration.AddAzureKeyVault(
    keyVaultUri,
    new DefaultAzureCredential());
    // Locally: falls through to your `az login` / Visual Studio session.
    // In App Service: falls through to the system-assigned managed identity.

var connectionString = builder.Configuration["ConnectionStrings--Sql"];
```

## Produce the artifact

Build a tiny end-to-end proof, not a toy: one App Service, one Key Vault, one secret, one managed identity, zero passwords.

1. Create a resource group, a Key Vault (RBAC authorization mode, not classic access policies — `az keyvault create --enable-rbac-authorization true`), and an App Service running a minimal ASP.NET Core app.
2. Put one secret in the vault (`az keyvault secret set --vault-name kv-demo --name ConnectionStrings--Sql --value "placeholder"`).
3. Enable a system-assigned managed identity on the App Service and grant it `Key Vault Secrets User`, scoped to that one vault — not the resource group.
4. Wire `AddAzureKeyVault` + `DefaultAzureCredential` into the app so the secret surfaces through `IConfiguration`, and add an endpoint that echoes (masked) that it successfully read the value.
5. Deploy, hit the endpoint, confirm the secret resolves with no connection string, key, or password anywhere in App Service configuration.
6. Now the falsification step, which is the part that actually teaches the RBAC scoping lesson: remove the role assignment (`az role assignment delete`) and hit the endpoint again — watch it fail with an authorization error, then restore the assignment and watch it succeed. You've now directly observed the control-plane/data-plane split (the App Service's own control-plane permissions never changed) and RBAC scope taking effect in real time.

## Pitfalls

- **Granting the role at the resource group "just to be safe," then forgetting it's there.** Six months later someone adds an unrelated Storage Account to that group and every service principal with a group-level role assignment now has access to it with no review, no PR, no signal. The tell: `az role assignment list --scope <resource-group>` returns roles nobody remembers granting, or a security review turns up access nobody can justify.
- **Assuming Contributor on a resource means data access to it.** Contributor on a Storage Account lets you rotate its keys and reconfigure it — it does not, alone, let you list or read blobs. The tell: "Access Denied" on a blob read from an identity that clearly shows up as Contributor in the portal's Access Control blade; the fix is a data-plane role (`Storage Blob Data Reader`/`Contributor`), assigned separately.
- **A legacy Key Vault still on classic access policies instead of RBAC authorization mode.** Role assignments silently do nothing there — the vault checks its own access-policy list, not Entra RBAC. The tell: role assignment succeeds, the app still gets a 403; check `az keyvault show --query properties.enableRbacAuthorization` before troubleshooting further.
- **`DefaultAzureCredential` silently falling through to the wrong credential in a shared dev box.** If a colleague's stale `az login` session or an old environment variable is present, the chain may authenticate as *them*, not the managed identity you intended to test — and it'll "work," just as the wrong principal, masking a permissions gap that will only surface in production. The tell: it works locally with confusing permissions (too much or too little) that don't match what you configured for the managed identity.
- **Reusing one user-assigned managed identity across every app in a resource group "for simplicity."** It collapses the blast radius argument entirely — compromise any one app and you've compromised every role assignment ever granted to that identity, across every app that shares it. The tell: an incident review can't answer "which app actually made this call" because the identity is indistinguishable across callers.
- **Confusing an app registration's client secret expiry with "the app broke for no reason."** Client secrets have a hard expiration (commonly 6–24 months); nothing alerts you by default. The tell: an integration that worked for a year suddenly fails all authentication with no code change — check `az ad app credential list --id <app-id>` for an expiry date before assuming anything else is wrong.

## Common misconception

> "Azure AD" is just the old name for what's now called Entra ID, so my existing knowledge and diagrams still apply exactly, no functional change.

Mostly true and worth internalizing precisely *because* it's mostly true: the rename (2023) is branding, not re-architecture — the underlying object model, APIs, and RBAC mechanics are unchanged. The trap is saying "Azure AD" out loud in an interview or a design doc in 2026, which reads as several years out of date to anyone who's been in the ecosystem recently — use "Microsoft Entra ID," or just "Entra ID," on first and later mentions.

> "Managed identity" means my app is automatically secure — I don't need to think about scope.

A managed identity only solves the *credential-handling* half of the problem (no password to leak, no secret to rotate manually). It says nothing about *what* that identity can touch — an over-broadly-scoped managed identity is just as dangerous as an over-broadly-scoped service principal with a client secret; the credential-safety win and the least-privilege win are two separate jobs, and skipping the second while celebrating the first is how a "secure by managed identity" app ends up with subscription-wide Contributor because someone assigned the role at the wrong scope to unblock a deploy and never came back to tighten it.

> "If I gave a service principal Contributor on the subscription, I've covered every resource it'll ever need."

Technically true and exactly the problem — Contributor at subscription scope means that identity now has standing access to *every* resource group and resource that will ever be created under that subscription, forever, which is precisely the "least privilege" property RBAC scoping exists to prevent you from giving away by default.

## Check yourself

<details><summary>Your app has Contributor on a Storage Account and gets a 403 trying to list blobs. What's happening, and what fixes it?</summary>
Contributor is a control-plane role — it governs managing the Storage Account resource itself (keys, configuration, networking), not the data inside it. Blob access is a data-plane operation authorized separately. Fix: grant a data-plane role like `Storage Blob Data Reader` or `Storage Blob Data Contributor`, scoped to that storage account (or container), in addition to (or instead of) Contributor.
</details>

<details><summary>What's the actual difference between an app registration and a service principal, and why does it matter which one you assign a role to?</summary>
The app registration is the tenant-wide definition of the application's identity (name, redirect URIs, requested permissions, client ID) — it's the template and by itself has no permissions. The service principal is the local, tenant-specific instantiation of that identity that Entra ID actually uses for authorization — role assignments live on the service principal, not the app registration. This matters practically for multi-tenant apps, where one registration can have a different service principal (and different role assignments) in every tenant it's installed into.
</details>

<details><summary>You granted a service principal Contributor at a resource group scope. A teammate adds a new Storage Account to that group next month. Does the service principal automatically have access to it, and is that good or bad?</summary>
Yes — RBAC inherits downward from scope, so any resource added to that resource group afterward automatically falls under every role assignment made at that group level, with no additional action taken. This is exactly the mechanism that makes broad, high-scope role assignments risky: access silently expands as the resource group grows, with no review checkpoint. The mitigation is scoping role assignments as low (single resource, not resource group; resource group, not subscription) as the task genuinely requires.
</details>

<details><summary>Why does DefaultAzureCredential exist, and what's the tradeoff of using it versus pinning directly to ManagedIdentityCredential in production?</summary>
It exists to let the same unmodified code authenticate both during local development (falling through to your Azure CLI or Visual Studio session) and once deployed to Azure (falling through to the managed identity), eliminating environment-specific auth branching in application code. The tradeoff: the credential chain does real sequential probing at each step, adding latency and some ambiguity about which credential source actually fired if something misbehaves; production services that are certain they'll only ever run in Azure often pin to `ManagedIdentityCredential` directly for a faster, more deterministic path.
</details>

<details><summary>You enable a system-assigned managed identity on an App Service, grant it a role, then later need three more App Services to share that exact same permission set. What should you have used instead, and why?</summary>
A user-assigned managed identity — it's a standalone resource independent of any one compute resource's lifecycle, so it can be attached to multiple App Services at once, and role assignments are managed once on the identity rather than duplicated per resource. A system-assigned identity is tied 1:1 to the resource it's enabled on and disappears when that resource is deleted, so it can't be shared or reused across multiple compute resources.
</details>

<details><summary>Your Key Vault has an RBAC role assignment granting an app's managed identity Key Vault Secrets User, but secret retrieval still fails with an authorization error. Name two distinct causes worth checking before assuming the role assignment is wrong.</summary>
(1) The vault may still be on the classic access-policy authorization model rather than RBAC mode — check `enableRbacAuthorization` — in which case Entra RBAC assignments are ignored entirely by that vault. (2) The vault may have a network firewall enabled that requires the calling resource's VNet integration/private endpoint to match the vault's allowed network rules, independent of whether the identity's permissions are correct.
</details>

## Terms used

- Microsoft Entra ID (formerly Azure Active Directory) — see [../dictionary.md](../dictionary.md)
- Tenant — see [../dictionary.md](../dictionary.md)
- App registration — see [../dictionary.md](../dictionary.md)
- Service principal — see [../dictionary.md](../dictionary.md)
- RBAC (role-based access control) — see [../dictionary.md](../dictionary.md)
- Scope (Azure RBAC) — see [../dictionary.md](../dictionary.md)
- Control plane / ARM (Azure Resource Manager) — see [../dictionary.md](../dictionary.md)
- Data plane — see [../dictionary.md](../dictionary.md)
- Managed identity (system-assigned / user-assigned) — see [../dictionary.md](../dictionary.md)
- `DefaultAzureCredential` — see [../dictionary.md](../dictionary.md)
- Key Vault — see [../dictionary.md](../dictionary.md)

## Going deeper

- Previous: [L01 — The Resource Model and How You Touch Azure](./L01-resource-model-and-control-plane.md) establishes the tenant/subscription/resource group hierarchy this lesson's RBAC scopes attach to.
- Next: [L03 — Compute, The Menu and How to Choose](./L03-compute-menu-and-how-to-choose.md) — every compute option covered there (App Service, Functions, Container Apps) is where you'll actually enable the managed identities this lesson teaches.
- [L08 — Security and Governance in a Regulated Shop](./L08-security-and-governance.md) goes much deeper on Key Vault patterns, Azure Policy, and landing-zone identity design — this lesson is the prerequisite groundwork for that one.
- For the general (non-Azure-specific) authentication/authorization concepts underneath all of this — tokens, claims, OAuth flows — see the companion [web-auth](../../web-auth/_index.md) and [authorization](../../authorization/_index.md) guides.
- For how secrets like Key Vault-managed connection strings fit into a broader secrets-handling strategy across environments, see [secrets-management](../../secrets-management/_index.md).
