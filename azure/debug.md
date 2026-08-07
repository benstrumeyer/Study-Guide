# Azure Debug Playbook

You've been handed a broken Azure estate. Nobody explains the topology, the pager just says "500s in prod." This file is what to do in the first ten minutes and the next two days. It assumes the resource-model vocabulary from [L01](./lessons/L01-resource-model-and-control-plane.md), identity from [L02](./lessons/L02-entra-id-and-managed-identities.md), and enough of the compute/network/data lessons to recognize the nouns.

The core discipline transfers straight from AWS: you're still doing blast-radius triage, control-plane-vs-data-plane thinking, and "what changed" archaeology. What's different is the tooling (`az` instead of `aws`, KQL instead of CloudWatch Insights) and a few Azure-specific traps that don't exist on AWS at all — Private Endpoint DNS being the worst offender.

## Failure taxonomy

Learn to recognize these from the outside before you have logs open. Each signature is what you'd see in the first alert or the first support ticket.

**RBAC / permission scope failure.** Signature: HTTP 403, or an `az` CLI command failing with `AuthorizationFailed`, naming a specific `Microsoft.<Provider>/<resourceType>/<action>` that "does not have authorization to perform action... over scope...". This is Azure RBAC (closest AWS analogue is IAM policy evaluation, but Azure's is a strict allow-only union — no explicit deny by default, evaluated per-scope in the resource hierarchy rather than per-principal-policy-document). The tell: it names the exact scope and action string, which AWS's `AccessDenied` usually doesn't.

**Managed identity misconfiguration.** Signature: works fine from your laptop (`az login` credentials), fails identically in every deployed environment with `401`/`403` from the *target* service (Key Vault, SQL, Storage) — not from Entra ID itself. `DefaultAzureCredential` silently walked its whole fallback chain and got nothing, or got a token for the wrong identity (common when a resource has both a system-assigned and a stale user-assigned identity attached). No AWS equivalent as clean as this — closest is an EC2 instance profile with the wrong IAM role, but Azure's credential-chain fallback (env vars → managed identity → Azure CLI → VS Code → interactive) makes the failure subtler.

**Networking reachability / Private Endpoint DNS.** Signature: connection timeout or "server not found" from inside a VNet-integrated app to a PaaS backend (Storage, SQL, Key Vault) that works fine from the public internet, or the reverse. Almost always DNS resolving to the wrong IP for a name that has both a public and private endpoint. See [The hard bugs](#the-hard-bugs) — this one gets its own subsection because it eats the most hours.

**Deployment / ARM-Bicep validation failure.** Signature: `az deployment group create` fails before anything is touched — `InvalidTemplate`, circular dependency, or a `what-if` diff showing an unexpected delete-and-recreate (a property that isn't actually mutable in place). Because ARM/Bicep validates and diffs the whole template as a graph before applying, you catch these before anything runs — unlike a CloudFormation stack rolling back mid-apply, an Azure deployment usually fails at validation, not mid-execution.

**Throttling / service limits.** Signature: `429` with a `Retry-After` header, or ARM control-plane calls failing with `TooManyRequests` while data-plane traffic is fine (separate quota buckets). Subscription-level resource quotas (vCPU cores per region per VM family, storage account count) fail at deployment time with `QuotaExceeded` — looks like a deployment bug, is actually capacity planning.

**Cold start / scaling lag.** Signature: intermittent slow first-request latency (seconds, not tens of ms) correlating with idle periods, then vanishing — classic Consumption-plan Functions or Container Apps Consumption scaling from zero. On App Service, look right after a slot swap or scale-out — new instances need warm-up before App Insights shows them fully healthy.

**Cost / quota exhaustion.** Signature: nothing is "down," but a dependent service errors because a budget alert fired and something (or an Azure Policy `deny` effect) blocked new resource creation, or a shared resource (Cosmos DB RU/s ceiling, Storage account request-rate limit) throttled as usage outgrew provisioning. Looks like a bug, is actually capacity.

**Transient dependency fault.** Signature: sporadic single-request failures with no pattern, self-resolving, often from Azure SQL, Cosmos DB, or Service Bus — these platforms deliberately fail-fast as part of normal operation (SQL transient error codes like 40613, 40501). Without retry-with-backoff this reads as a flaky bug when it's expected platform behavior — the reason Polly-style resilience patterns exist in the first place.

**TLS / certificate failure.** Signature: handshake failure, often right after a rotation window, or a custom domain on App Service/Front Door whose cert didn't renew, or an internal service reaching Key Vault behind a firewall where the network path (not the cert) is the real problem — this one commonly masquerades as TLS when it's actually the Private Endpoint DNS bug below.

**Region / zone event.** Signature: broad, multi-service failures scoped to one Azure region, confirmed by [Azure Service Health](https://portal.azure.com) (per-subscription, personalized incident feed — closest AWS analogue is the Personal Health Dashboard) rather than the public status page. If Service Health shows an active advisory for your region, stop debugging your code.

```mermaid
flowchart TD
    A[Symptom arrives] --> B{Where's the error from?}
    B -->|Entra ID / RBAC 403| C[Permission scope]
    B -->|Target service 401/403,\nworks locally not deployed| D[Managed identity]
    B -->|Timeout/DNS to PaaS backend| E[Private Endpoint DNS]
    B -->|az deployment fails pre-apply| F[ARM/Bicep validation]
    B -->|429 + Retry-After| G[Throttling/limits]
    B -->|Slow first request after idle| H[Cold start/scaling]
    B -->|Multi-service, one region| I[Check Service Health first]
```
*Caption: first fork in triage — route by where the error surfaces, not by what you assume broke.*

## Triage sequence

The ordered first ten minutes, PaaS-first (you usually can't SSH into anything):

1. **Check Azure Service Health for your subscription and region** (portal → Service Health → Service issues, filtered to your subscription). A two-minute check that rules out "it's not you" before an hour of proving it yourself.
2. **Check Activity Log for the affected resource group** — the control-plane audit trail (who/what changed a resource, when — closest AWS analogue is CloudTrail, but scoped to ARM operations). Look for deployments, scaling, or policy changes in the last hour.
3. **Pull the App Insights failure blade** (Application Insights → Failures) — sorted by exception type and dependency call, it tells you in under a minute whether the failure is in your code, in a dependency call, or never reaching your app (pointing back to networking).
4. **Check the resource's own health/metrics blade** — App Service's Health Check + Diagnose and Solve Problems, Container Apps' revision-level metrics, or `kubectl get events` for AKS. Faster than KQL for "is the box even up."
5. **If it's an auth failure, separate control-plane from data-plane immediately.** Can you (with your own elevated identity) reach the resource via `az`/portal? If yes, the resource is healthy and it's specifically the *app's* identity or token that's broken — jump to managed-identity checks.
6. **If it's a networking symptom, check DNS resolution first, connectivity second.** `nslookup`/`Resolve-DnsName` the private-endpoint-fronted hostname from inside the VNet before touching NSGs — disproportionately the actual cause.
7. **Grep recent deployments** — `az deployment group list --resource-group <rg> --query "[].{name:name, timestamp:properties.timestamp, state:properties.provisioningState}"` — a bad deploy in the last hour beats every other hypothesis.
8. **Only now open KQL** for anything needing correlation across requests/time (see [KQL you will reuse](#kql-you-will-reuse)).

## Localization and bisection

In a PaaS stack you can't see the box, so bisection means narrowing which *layer* owns the fault, not which line of code. Work outside-in:

```mermaid
sequenceDiagram
    participant Client
    participant FD as Front Door / App Gateway
    participant NSG as NSG / VNet integration
    participant App as App Service / Container App
    participant MI as Managed Identity / Entra
    participant Data as SQL / Storage / Key Vault
    Client->>FD: request
    FD->>NSG: forwarded
    NSG->>App: allowed?
    App->>MI: acquire token
    MI->>Data: authenticated call
    Data-->>App: data or 401/403/timeout
    App-->>Client: response
    Note over FD,Data: Bisect by checking each hop's own logs/metrics — don't assume the failure is where the symptom surfaced
```
*Caption: the request's real path through five independently-failable layers — check each hop's own telemetry before blaming the next one.*

- **Edge vs origin**: if you have Front Door or Application Gateway in front, check *its* metrics/logs first — a 502 at the client can originate at the edge (backend pool unhealthy) or at the App Service itself. Front Door and App Gateway log separately from the origin; don't assume the origin's App Insights will show a request that never arrived.
- **Control plane vs data plane**: can you manage the resource (via `az`/portal) even though the app can't use it? If control-plane access works and data-plane doesn't, the resource is up and this is an auth or network problem specific to the app's path — not an outage.
- **Identity vs network vs code**: three failure classes produce similar-looking timeouts. Get a token manually (`az account get-access-token` or from `DefaultAzureCredential` in a scratch console) to rule identity in or out before chasing NSGs. If you can mint a valid token but the call still times out, it's network. If the call succeeds outside VNet integration but not inside it, it's DNS/Private Endpoint, not code.
- **Bisect by environment**: does it fail in every environment or just one (dev/staging/prod)? Config-as-code (Bicep parameters, App Configuration, Key Vault references) drifting between environments is the single most common source of "works everywhere except prod."
- **Bisect by identity**: does it fail for every managed identity/service principal, or just one? A single broken identity points to an RBAC assignment or expired credential on that specific principal, not a platform issue.
- **Bisect by time**: correlate the first failure timestamp against the Activity Log and any deployment pipeline run. If failures started at a precise second, something changed at that second — find it before theorizing.

## The hard bugs

The ones that eat days, in the order you'll actually meet them.

**Private Endpoint DNS resolving to the public IP.** The single most common multi-hour Azure bug. You've wired a Private Endpoint for Storage/SQL/Key Vault so traffic stays on the VNet, but the app still resolves the resource's hostname to its public IP — traffic either fails (NSG blocks the public path) or, worse, silently succeeds over the public internet, defeating the whole point without erroring at all. Root cause is almost always: the Private DNS zone (e.g. `privatelink.blob.core.windows.net`) isn't linked to the *same VNet* the app is integrated into, or a conflicting custom DNS server upstream doesn't forward to Azure DNS with the private zone in play. No clean AWS analogue — VPC endpoints' DNS auto-associates more tightly; Azure's split between a *public* zone and a separate *private* zone that must be explicitly linked per-VNet is the trap. Verify with:
```bash
az network private-endpoint dns-zone-group list \
  --resource-group <rg> --endpoint-name <pe-name>
nslookup mystorageacct.blob.core.windows.net
```
If `nslookup` from inside the VNet returns a public (Microsoft-owned, non-RFC1918) address instead of a private one, the zone link is missing or the VNet's DNS settings point elsewhere.

**Managed identity working locally but not deployed.** `DefaultAzureCredential` "just works" on your laptop because it fell through to your `az login` session — a completely different identity than the system- or user-assigned managed identity the deployed resource actually has. It then fails in Azure not because managed identity is broken, but because the *deployed* identity was never granted the RBAC role on the target (Key Vault Secrets User, Storage Blob Data Contributor, etc.) that your personal account happens to already have. The fix is always: confirm the identity is actually attached to the compute resource (`az webapp identity show`), then confirm *that specific principal ID* has the RBAC role on the target resource — not "a" role, that exact object ID.

**NSG vs Application Gateway vs Front Door ordering.** These evaluate at different layers and a rule at one layer can mask or override the others in non-obvious order. Front Door operates at the edge (global, HTTP/S layer 7) before traffic ever reaches your VNet; Application Gateway is a regional layer-7 reverse proxy that can sit inside a VNet with its own WAF rules; NSGs are layer 3/4 packet filters on subnets/NICs. A request can pass Front Door's WAF, get blocked by an NSG before it reaches App Gateway, or pass the NSG and get blocked by App Gateway's own WAF — three separate places to look, three separate log sources, and none of them tell you about the other two.

**App Service platform restarts.** App Service instances get periodically recycled by the platform (patching, scale operations, plan changes) independent of anything you did — surfaces as a burst of connection resets or a spike in cold-start latency with no corresponding deployment or code change in the Activity Log. Check the **Container/platform logs**, not just App Insights, and check `Microsoft.Web/sites` events in the Activity Log for restart/instance-count changes before assuming it's application-level.

**RBAC propagation delay.** You assigned a role, it looks correct in the portal, and it still fails for several minutes. Azure RBAC assignments are eventually consistent — allow up to several minutes (rarely longer) before treating a "correct-looking but still failing" role assignment as a real bug. This one specifically burns people who script role assignment + immediate deployment in the same pipeline run.

**Key Vault reference failures at startup.** App Service/Functions app configuration using a Key Vault reference (`@Microsoft.KeyVault(...)`) fails silently at cold start — the app starts with an empty or default config value instead of throwing, because the reference resolution happens outside your code's control and a failure there doesn't always surface as an exception you can catch. Causes cluster around: the app's managed identity isn't in the Key Vault's access policy/RBAC, the Key Vault firewall is blocking the platform's resolution path (needs VNet integration + matching network rules), or the secret name/version in the reference is stale. Check **Diagnose and Solve Problems → Configuration** in the portal, which surfaces Key Vault reference resolution status explicitly — don't rely on app logs alone.

**KQL that quietly filters out what you were looking for.** A `where` clause earlier in the pipe silently drops the rows you need before a later `summarize` — e.g. filtering `success == true` early in an investigation into failures, or an implicit time-range default that's narrower than you think. KQL fails silent, not loud: an over-filtered query returns an empty or half-populated table with no error, and it's easy to read that as "no problem found" instead of "wrong query." Always sanity-check row counts at each pipe stage when a query returns suspiciously clean results.

## False trails

Things that look like the cause and are not — don't burn an afternoon on these before ruling them out cheaply.

- **"It's a certificate problem."** Often it's actually the Private Endpoint DNS issue — you connected to the *public* endpoint's cert-serving IP when you expected the private one, and the error surfaces as a TLS handshake failure rather than a routing failure.
- **"The NSG is blocking it."** Frequently DNS resolved to the wrong address before the packet ever tested the NSG rule. Confirm what IP you're actually trying to reach before auditing NSG rules.
- **"RBAC role is wrong."** Often the *identity* is wrong (system-assigned identity deleted and recreated on redeploy, silently changing its object ID and orphaning the old role assignment) — not the role definition. Recheck the principal ID, not just the role name.
- **"Terraform/Bicep drift caused this."** Sometimes true, but check the Activity Log for a manual portal change first — a human clicking a checkbox is a far more common cause of "IaC doesn't match reality" than the tool misbehaving.
- **"App Insights isn't collecting data, so the app is down."** Sampling can be reducing what you see rather than the app being unhealthy — check the sampling percentage first. Classic (non-workspace-based) App Insights is long retired (Feb 2024) — an inherited estate is workspace-based, so don't chase a migration issue that already happened.
- **"Cosmos DB / SQL is down"** when it's actually your app hitting a throttling limit (RU/s ceiling, DTU/vCore limit) and retrying without backoff, manufacturing an outage from self-inflicted request storms.
- **"The pipeline's `az` credentials expired."** On Workload Identity Federation (no stored secret) there's no credential to expire in the traditional sense — check the federated credential's subject/issuer claim match instead.
- **"Global outage."** A handful of tenant- or subscription-scoped failures can look like a platform-wide event in overly broad dashboards. Confirm against your subscription-scoped Service Health, not a general "is Azure down" search.

## KQL you will reuse

Real Log Analytics/Application Insights queries (KQL — Kusto Query Language), each with what it answers. Adjust table/timespan as needed; these assume workspace-based Application Insights.

**What's failing, and how often, right now:**
```kql
requests
| where timestamp > ago(1h)
| summarize total = count(), failed = countif(success == false) by name
| extend failureRate = round(100.0 * failed / total, 1)
| where failed > 0
| order by failureRate desc
```
*Answers: which endpoint is failing and at what rate, in the last hour — the first query to run after an alert fires.*

**What exception is actually being thrown:**
```kql
exceptions
| where timestamp > ago(1h)
| summarize count() by type, outerMessage
| order by count_ desc
```
*Answers: the concrete exception type/message dominating right now, ranked — tells you where in the taxonomy to start.*

**Is the failure in a dependency call (SQL, Storage, Key Vault, HTTP) rather than your code:**
```kql
dependencies
| where timestamp > ago(1h)
| where success == false
| summarize count() by target, type, resultCode
| order by count_ desc
```
*Answers: which downstream dependency and result code is failing — distinguishes "my code" from "something I called."*

**Trace a single failed request end-to-end (distributed tracing across services):**
```kql
requests
| where timestamp > ago(1h) and success == false
| project timestamp, name, operation_Id
| take 1
| join kind=inner (union requests, dependencies, exceptions, traces) on operation_Id
| order by timestamp asc
```
*Answers: the full timeline of everything that happened under one request's operation ID — the single most useful query for "what actually happened to this one request."*

**Managed identity / auth failures specifically:**
```kql
dependencies
| where timestamp > ago(2h)
| where resultCode in ("401", "403")
| summarize count() by target, resultCode
| order by count_ desc
```
*Answers: which target resource is rejecting auth, isolating identity/RBAC problems from generic failures.*

**Cold-start / scaling correlation:**
```kql
requests
| where timestamp > ago(6h)
| summarize p50 = percentile(duration, 50), p95 = percentile(duration, 95), count() by bin(timestamp, 5m)
| order by timestamp asc
```
*Answers: whether latency spikes cluster right after idle gaps (scale-from-zero) — plot p95 against request volume over time.*

**Sanity-check that a query isn't silently over-filtering:**
```kql
requests
| where timestamp > ago(1h)
| summarize count()
```
*Answers: the raw row count for your time window before you trust any narrower query — run this first whenever results look suspiciously clean.*

**Recent Activity Log entries via Log Analytics (if diagnostic settings route it there):**
```kql
AzureActivity
| where TimeGenerated > ago(2h)
| where ActivityStatusValue != "Success"
| project TimeGenerated, OperationNameValue, ResourceGroup, Caller, ActivityStatusValue
| order by TimeGenerated desc
```
*Answers: failed control-plane operations (deployments, role assignments, deletions) in the window — the KQL-side view of "what changed."*

## When to stop debugging

Escalate when:
- **Service Health shows an active advisory** for your region/service — stop debugging your code and track the advisory instead; nothing you do locally fixes a platform incident.
- **You've localized the fault to a specific Azure service's internal behavior** (not your config, RBAC, or network) and can reproduce it with a minimal repro — that's when you open an Azure Support case, not before.
- **Azure Support tiers**: severity/response times scale with your support plan (Basic/Developer/Standard/Premier, or the newer Unified plans) — a production-down Severity A/1 case gets a fast SLA response, but only if you selected that severity and the case states real business impact, not just "it's broken."
- **What Support needs, every time**: subscription ID, exact resource ID (not a friendly name — resource IDs are globally addressable), a UTC timestamp range, and for request-level issues the `operation_Id` or `x-ms-request-id` from a failed call. Pulling these before opening the ticket routinely cuts resolution time in half.
- **Don't escalate** past "something in prod is slow" without localizing further — Support correctly bounces vague tickets, costing a round trip you could've avoided with five more minutes in App Insights.
- **Internal escalation**: a landing-zone/platform concern (subscription quota, management-group policy, network topology owned by a platform team) is a handoff to whoever owns the platform landing zone, not an Azure Support case — see [L10](./lessons/L10-architect-judgment.md) on platform vs application landing-zone ownership.

## See also

- [L02 — Entra ID and Managed Identities](./lessons/L02-entra-id-and-managed-identities.md) — the identity model behind most auth failures here
- [L04 — Networking and Private Connectivity](./lessons/L04-networking-and-private-connectivity.md) — Private Endpoints, DNS zones, NSG/App Gateway/Front Door ordering in depth
- [L07 — Observability, Application Insights, and KQL](./lessons/L07-observability-and-kql.md) — the full KQL and Azure Monitor model this file assumes
- [L08 — Security and Governance](./lessons/L08-security-and-governance.md) — Key Vault patterns, Azure Policy effects, Defender for Cloud
- [L09 — Reliability, Scale, and Cost](./lessons/L09-reliability-scale-and-cost.md) — composed SLAs, DR, autoscale — for when the bug is actually a capacity/design gap
- [concepts.md](./concepts.md), [dictionary.md](./dictionary.md), [tools.md](./tools.md) — sibling reference files for this guide
- [../aws/_index.md](../aws/_index.md) — the AWS guide this one keeps a running dialogue with
- [../incident-response/_index.md](../incident-response/_index.md) — general incident triage discipline this file specializes for Azure
- [../resilience-failure-handling/_index.md](../resilience-failure-handling/_index.md) — retry/backoff patterns referenced under transient dependency faults
- [../dns/_index.md](../dns/_index.md) — general DNS resolution mechanics behind the Private Endpoint DNS bug
- [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md) — TLS handshake failure mechanics behind the certificate false trail
