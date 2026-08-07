# Compute — The Menu, and How to Choose

> Azure has five different answers to "where does my code run," and the wrong pick costs you either money, cold-start latency, or three weeks of Kubernetes yak-shaving.

**Tier:** Novice
**Lesson handle:** Given a plain-English description of a workload (a .NET Core web API, a nightly batch job, an event-driven queue processor, a fleet of stateful game servers), you can name the correct compute service, justify it against the two runners-up, and sketch the `az` commands or Bicep resource block to stand it up.

## TL;DR

- **App Service** is Azure's PaaS home for web apps and APIs — you give it code or a container, it gives you a URL, TLS, scaling, and deployment slots. This is the default answer for a .NET Core web API unless something specific rules it out.
- **Azure Functions** is for event-driven, short-lived, per-invocation compute. In 2026, **Flex Consumption is the recommended default hosting plan** — it replaced classic Consumption as Microsoft's steer for new projects (classic Linux Consumption is on a retirement clock, Sept 30, 2028).
- **Container Apps** is the serverless-Kubernetes middle ground: you get containers, scale-to-zero, and Dapr/KEDA-style scaling rules without ever touching a `kubectl` command or paying for idle nodes.
- **AKS** is Azure's real Kubernetes — you own the control-plane configuration surface (though Microsoft manages the control plane nodes) and you reach for it only when you actually need Kubernetes primitives (custom operators, service mesh, multi-team multi-tenant clusters) — not just "containers."
- **VMs and VM Scale Sets (VMSS)** are the IaaS floor — full OS control, full ops burden. You land here for legacy Windows Server dependencies, specialized OS configuration, or licensing situations that PaaS can't accommodate.
- The deciding questions, in order: **Do I need a full OS?** → then **Is my workload request/response or event-driven?** → then **Do I need Kubernetes specifically, or just "containers"?**
- Every option except raw VMs ultimately runs your app inside some flavor of container or sandboxed process — the differences are in who manages the layer above that, and how you're billed for idle time.
- A .NET Core Web API with no unusual OS dependency defaults to **App Service**, full stop, until you have a concrete reason to move off it.

## Intuition

Picture five ways to get dinner on the table tonight.

**VMs/VMSS** is buying a house with a full kitchen. You choose the appliances, you do the plumbing, you're on the hook when the stove breaks at 2am — but you can cook literally anything, including dishes with weird equipment nobody else supports.

**AKS** is renting a stall in a shared commercial kitchen with your own equipment and your own staff rota. Someone else built and maintains the building (the Kubernetes control plane), but you still schedule your own cooks, manage your own inventory, and coordinate with the other stalls using the building's shared systems (networking, service discovery). Powerful, but you signed up to run kitchen operations, not just cook.

**Container Apps** is a ghost kitchen — you bring a recipe (a container image), and the platform handles the stove, the staffing, and turns the burner off when nobody's ordering. You get real cooking flexibility without owning any equipment or scheduling any staff.

**App Service** is ordering from a restaurant with a fixed menu of cooking styles (a "plan") — you hand them your dish, they always keep the grill warm (unless you choose the cheapest tier), and they hand you a table with your name already on it (a URL, TLS cert, custom domain). Deployment slots are like having a second table set up in the back where the kitchen tries the new recipe on a friend before it goes on the public menu — then you literally swap which table is "front of house."

**Azure Functions** is a vending machine. Nobody's staffing it between purchases. Someone puts a coin in (an HTTP call, a queue message, a timer), the machine wakes up just long enough to dispense one item, then goes back to sleep. You pay (mostly) for dispenses, not for the machine sitting there. **Flex Consumption** is the newer vending machine model that also lets you keep a few items pre-loaded in the chute so the very first customer of the day doesn't wait for the restocking arm — that's what "always-ready instances" buys you against cold start.

The AWS-literate shortcut: App Service ≈ Elastic Beanstalk crossed with a chunk of App Runner (no exact single analogue — Azure gives you the URL+TLS+scaling bundle as one first-class PaaS primitive, AWS spreads it across services); Azure Functions ≈ Lambda; Container Apps ≈ App Runner/Fargate for the "just run my container, handle the scaling" experience; AKS ≈ EKS; VMSS ≈ EC2 Auto Scaling Groups.

## What's actually happening

### App Service: plans, instances, and slots

An **App Service Plan** is the thing you actually pay for and scale — it's a set of VM instances (sizes ranging from Free/Shared/Basic through Standard, Premium, PremiumV2/V3, and now **PremiumV4**, GA'd around September 2025 on newer AMD-based SKUs with meaningfully better throughput than v3) that host one or more **App Service** (web app) resources. This is the layer people trip on: the *plan* is the compute you pay for; the *app* is the logical site definition (its config, its code, its slots) that runs on that plan. Multiple apps can share one plan (and share its capacity — a noisy app can starve its plan-mates), or you can give each app its own plan for isolation.

Scaling has two axes: **scale up** (bigger VM SKU, more CPU/RAM per instance — you do this to raise a ceiling) and **scale out** (more instances of the same SKU — you do this to handle more concurrent load, and it's the axis autoscale rules actually drive). Below Standard tier you don't get autoscale or slots at all — this is the single most common reason a team's "App Service isn't working right" turns out to be "you're on Basic."

**Deployment slots** are separate live instances of the same app, sharing the plan's compute, each with its own hostname (`myapp-staging.azurewebsites.net`) and — critically — a separately toggleable set of "slot-specific" app settings (so a staging slot can point at a staging connection string while everything else is identical). The operation that makes slots earn their keep is **slot swap**: Azure warms up the target slot (runs it through its actual startup path, including hitting a configurable "warm-up" path) *before* swapping the routing, so production traffic hits a cold-started, already-warmed instance — not a freshly-booting one. This is your zero-downtime deploy primitive for App Service, and it's a live rollback mechanism too: swap back if the new slot misbehaves.

### Azure Functions: five hosting plans, one execution model

Functions execute a single function's code in response to a **trigger** (HTTP call, Storage queue message, Service Bus message, timer, Event Grid event, Cosmos DB change feed, and others) and can write to **bindings** (input/output data connections wired up declaratively instead of hand-rolled SDK calls). The execution model is the same everywhere; what differs across hosting plans is who pays for idle time and how fast a cold instance can start.

As of 2026 there are five hosting options:

1. **Consumption (classic)** — the original serverless plan: true scale-to-zero, billed per execution and per GB-second, cold starts possible. Linux Consumption specifically is **retiring September 30, 2028** — Microsoft's steer is to migrate to Flex Consumption, not build new workloads on classic Consumption.
2. **Flex Consumption** — **the current recommended default** for new serverless Functions work. It keeps scale-to-zero economics but adds private networking (VNet integration without the Premium-plan price tag), per-instance memory sizing (you're not locked to one fixed instance shape), and **always-ready instances** — a configurable number of pre-warmed instances kept standing by specifically to cut cold-start latency for your first requests.
3. **Premium** — pre-warmed instances as standard (not just optional), execution timeouts up to 60 minutes (vs. Consumption's much shorter ceiling), full VNet integration. You reach for this when you need longer-running functions or predictable low-latency under bursty load and Flex's always-ready knobs aren't enough control.
4. **Dedicated (App Service Plan-hosted)** — Functions running on a regular App Service Plan you already pay for, e.g., because you're colocating with a web app and want to use capacity you've already provisioned instead of paying for a separate serverless plan.
5. **Container Apps-hosted Functions** — package your function app as a container and run it on the Container Apps environment described below, useful when your Functions code shares a base image or CI pipeline with other containerized workloads.

The practical decision for a greenfield event-driven workload in 2026: start on **Flex Consumption** unless you specifically need Premium's longer execution ceiling or you're deliberately colocating on infrastructure you already run.

### Container Apps: serverless containers with KEDA under the hood

**Azure Container Apps** runs arbitrary container images on a managed **Container Apps Environment** (a logical boundary that groups apps sharing a virtual network and a Log Analytics workspace). It's built on Kubernetes under the hood, but that layer is fully abstracted away — no cluster to patch, no node pool to size, no `kubectl` required for day-to-day operation.

Two plan types:

- **Consumption** — true serverless: scale-to-zero, pay per vCPU-second/GiB-second actually used, autoscale driven by **KEDA** scale rules (HTTP concurrency, queue depth, CPU/memory, or custom metrics) so a container app can scale on "messages waiting in a Service Bus queue" the same way Functions can, but with a full container instead of a single-function unit of execution.
- **Dedicated plan** — reserved, predictable capacity for workloads that don't want scale-to-zero cold starts or that need workload profiles isolated from noisy neighbors.

Container Apps also bakes in **Dapr** integration (sidecar-based service invocation, pub/sub, state management, bindings) if you want microservice plumbing without hand-wiring it, and built-in **revisions** (versioned deployments you can traffic-split between, conceptually similar to App Service slots but oriented around container image versions rather than a warm-swap of a whole site).

Choose Container Apps over App Service when your unit of deployment is genuinely a container (not a code + framework a buildpack can absorb) and you want KEDA-style event-driven scaling without adopting Kubernetes as an operational discipline. Choose Container Apps over AKS when you don't need Kubernetes primitives directly — no CRDs, no service mesh you're hand-configuring, no multi-tenant cluster-sharing model you're building yourself.

### AKS: real Kubernetes, managed control plane

**Azure Kubernetes Service** gives you an actual Kubernetes API server, actual `kubectl`, actual node pools you size and patch (Azure manages the control-plane nodes and their availability; you still own node pool sizing, upgrades cadence, and everything you deploy into the cluster). You reach for AKS specifically when the team needs Kubernetes-native capabilities Container Apps doesn't expose — custom controllers/operators, a service mesh you're actively configuring (Istio/Linkerd), fine-grained multi-tenant namespace isolation across many teams sharing infrastructure, or an existing Kubernetes manifest/Helm-chart investment you're lifting into Azure rather than rewriting.

The tell that a team picked AKS for the wrong reason: nobody on the team can articulate a Kubernetes primitive they actually need — they just wanted "containers," which Container Apps gives you for a fraction of the operational surface area.

### VMs and VM Scale Sets: the IaaS floor

A **Virtual Machine** is a full OS instance you provision, patch, and secure yourself. A **VM Scale Set (VMSS)** is a group of identical VMs managed as a set, with autoscale rules and rolling-upgrade orchestration across the set — Azure's answer to "many identical machines that come and go together," conceptually parallel to an EC2 Auto Scaling Group.

You land here when something concrete rules out every PaaS/CaaS option above: a legacy Windows Server dependency that won't run in App Service's sandboxed hosting model, licensing that requires OS-level control, specialized hardware/driver requirements, or an existing on-prem VM image you're lifting-and-shifting as a first migration step before re-platforming later. "We're comfortable with VMs" is not, by itself, a reason — it's usually a sign the decision was made by default rather than by elimination.

```mermaid
flowchart TD
    A[What are you deploying?] --> B{Need full OS control<br/>or unsupported licensing?}
    B -->|Yes| VM[VMs / VMSS]
    B -->|No| C{Request/response web app<br/>or API?}
    C -->|Yes| AS[App Service]
    C -->|No, event/trigger-driven| D{Long-running or&gt;10min execution,<br/>or need max cold-start control?}
    D -->|Yes| PF[Functions: Premium]
    D -->|No| FF[Functions: Flex Consumption]
    C -->|Neither — it's a container-first workload| E{Need real Kubernetes primitives<br/>operators, mesh, multi-tenant clusters?}
    E -->|Yes| AKS[AKS]
    E -->|No| CA[Container Apps]
```
*Figure: the elimination order — OS control, then request shape, then "do you really need Kubernetes."*

## The workflow (copy this)

For a typical .NET Core web API landing on App Service:

```bash
# Resource group (see L01 for the resource-model context)
az group create --name rg-myapi-dev --location eastus2

# App Service Plan — Standard tier gets you autoscale + slots
az appservice plan create \
  --name asp-myapi-dev \
  --resource-group rg-myapi-dev \
  --sku S1 \
  --is-linux

# The web app itself, targeting .NET 8
az webapp create \
  --name myapi-dev-contoso \
  --resource-group rg-myapi-dev \
  --plan asp-myapi-dev \
  --runtime "DOTNETCORE:8.0"

# Add a staging slot
az webapp deployment slot create \
  --name myapi-dev-contoso \
  --resource-group rg-myapi-dev \
  --slot staging

# Deploy to staging, verify, then swap
az webapp deploy \
  --name myapi-dev-contoso \
  --resource-group rg-myapi-dev \
  --slot staging \
  --src-path ./publish.zip \
  --type zip

az webapp deployment slot swap \
  --name myapi-dev-contoso \
  --resource-group rg-myapi-dev \
  --slot staging \
  --target-slot production
```

For an event-driven queue processor on Flex Consumption:

```bash
# Storage account backing the Functions runtime (required regardless of plan)
az storage account create \
  --name stmyfuncsdev \
  --resource-group rg-myapi-dev \
  --sku Standard_LRS

# Flex Consumption function app
az functionapp create \
  --name func-queueproc-dev \
  --resource-group rg-myapi-dev \
  --storage-account stmyfuncsdev \
  --flexconsumption-location eastus2 \
  --runtime dotnet-isolated \
  --runtime-version 8
```

A minimal Bicep sketch of the same App Service pair (see L06 for the full IaC lesson):

```bicep
resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: 'asp-myapi-dev'
  location: resourceGroup().location
  sku: {
    name: 'S1'
    tier: 'Standard'
  }
  kind: 'linux'
  properties: {
    reserved: true
  }
}

resource webApp 'Microsoft.Web/sites@2023-12-01' = {
  name: 'myapi-dev-contoso'
  location: resourceGroup().location
  properties: {
    serverFarmId: plan.id
    siteConfig: {
      linuxFxVersion: 'DOTNETCORE|8.0'
    }
  }
}
```

## Produce the artifact

Stand up one App Service Plan (Standard tier, so slots are available) hosting a trivial ASP.NET Core minimal API with a single `GET /health` endpoint. Create a `staging` slot, deploy a version that returns `{"status":"v1"}` to production and a version returning `{"status":"v2"}` to staging, then perform a slot swap and confirm production now serves v2 with zero request failures during the swap (hit the endpoint in a tight loop from a second terminal while the swap runs). Tear it down afterward — this exercise is about feeling the swap mechanism, not keeping a resource group alive.

## Pitfalls

- **Putting unrelated apps on the same plan and being surprised by noisy-neighbor CPU starvation.** The tell: one app's traffic spike degrades another app's response times with no code changes on the victim. Fix is separating plans, not scaling up the shared one.
- **Assuming Basic tier gives you slots or autoscale.** The tell: `az webapp deployment slot create` fails or autoscale rules silently don't apply. Both require Standard tier or above.
- **Sizing Flex Consumption's always-ready instance count to zero and then being shocked by cold-start latency on the very first production request of the day.** The tell: p99 latency spikes specifically on low-traffic windows, not high-traffic ones — that's cold start, not overload.
- **Reaching for AKS because "we need containers" without a concrete Kubernetes primitive in mind.** The tell: nobody can name the operator, mesh, or multi-tenant isolation requirement that Container Apps doesn't already cover; three months later the team is debugging node pool upgrades instead of shipping features.
- **Forgetting that a slot swap warms up the target slot using its *actual* startup path** — if your app's startup does something environment-specific (e.g., reads a config value that's only set in production app settings, not slot-specific settings), the warm-up can succeed against the wrong config and you won't find out until after the swap. The tell: post-swap errors that only appear against real production dependencies, never during staging verification.
- **Treating classic (non-Flex) Consumption as the safe default for new Functions work in 2026.** The tell: onboarding a new event-driven workload without checking Flex Consumption first — it's the currently recommended default, and Linux Consumption specifically is on a retirement clock (Sept 30, 2028).
- **Confusing scale up and scale out when an autoscale rule "isn't working."** The tell: someone bumps the App Service Plan SKU (scale up) to fix a concurrency problem that only scale-out (more instances) actually addresses.

## Common misconception

> "Azure Functions and App Service are basically the same thing — Functions is just App Service for smaller pieces of code."

They share billing DNA under the App Service umbrella (Functions can even run on a Dedicated App Service Plan), but the execution model is fundamentally different: App Service runs a long-lived process that stays up serving whatever traffic arrives at whatever endpoints you define; Functions instantiates on a specific trigger, runs one invocation, and (on serverless plans) can scale to literally zero instances between invocations. The mental model isn't "Functions is App Service but smaller" — it's "App Service is a restaurant that stays open; Functions is a vending machine that only wakes up per-purchase."

> "Container Apps is just AKS with training wheels, so anything Container Apps can do, AKS can do better."

AKS gives you more *control*, not more *capability* for the workloads Container Apps targets — you're trading a fully managed KEDA-driven scaling experience for the operational burden of managing node pools, cluster upgrades, and Kubernetes version skew, in exchange for primitives (custom operators, service mesh you configure yourself) that most web-API and event-processing workloads never touch.

## Check yourself

<details><summary>Q1: A .NET Core web API needs zero-downtime deploys with an easy rollback path. What App Service feature gives you this, and what actually happens under the hood during the operation?</summary>
Deployment slots plus a slot swap. Azure warms up the target slot by running it through its real startup path (including any configured warm-up path) before rerouting production traffic to it — so the swap presents already-warmed code to live traffic, and swapping back is the rollback mechanism.
</details>

<details><summary>Q2: What is the current (2026) recommended default hosting plan for a brand-new Azure Functions workload, and what specifically changed from the older default?</summary>
Flex Consumption. It keeps scale-to-zero billing like classic Consumption but adds private VNet integration without Premium pricing, per-instance memory sizing, and configurable always-ready (pre-warmed) instances to reduce cold starts. Classic Linux Consumption is on a retirement path (Sept 30, 2028).
</details>

<details><summary>Q3: Your team wants "containers" for a new service. What question determines whether that means Container Apps or AKS?</summary>
Whether you need a specific Kubernetes-native primitive — custom operators/CRDs, a service mesh you're actively configuring, or fine-grained multi-tenant cluster isolation across teams. If the honest answer is "we just want to run a container image with autoscaling," that's Container Apps; reaching for AKS without a concrete primitive in mind buys unnecessary operational burden.
</details>

<details><summary>Q4: What's the difference between "scale up" and "scale out" on an App Service Plan, and which one does autoscale actually drive?</summary>
Scale up changes the VM SKU size (more CPU/RAM per instance) to raise a ceiling; scale out adds more instances of the same SKU to handle more concurrent load. Autoscale rules drive scale out, not scale up.
</details>

<details><summary>Q5: Name the two Container Apps plan types and the billing/scaling difference between them.</summary>
Consumption (serverless, scale-to-zero, billed per actual vCPU-second/GiB-second usage, KEDA-driven autoscale) and Dedicated (reserved, predictable capacity for workloads that don't want scale-to-zero cold-start behavior or need workload isolation from noisy neighbors).
</details>

<details><summary>Q6: A workload has a hard requirement for a legacy Windows Server dependency that won't run in a sandboxed PaaS hosting model. Where does it land, and why is that the last resort rather than the first choice?</summary>
VMs or VM Scale Sets — the IaaS floor, where you own the full OS and its patching/security burden. It's the last resort because every layer above it (App Service, Functions, Container Apps, AKS) offloads some or all of that operational burden to Azure; you only drop to VMs when something concrete (OS-level licensing, unsupported dependency, specialized hardware) rules every managed option out.
</details>

## Terms used

- App Service Plan — see [../dictionary.md](../dictionary.md)
- Deployment slot / slot swap — see [../dictionary.md](../dictionary.md)
- Azure Functions trigger and binding — see [../dictionary.md](../dictionary.md)
- Flex Consumption — see [../dictionary.md](../dictionary.md)
- Container Apps Environment — see [../dictionary.md](../dictionary.md)
- KEDA — see [../dictionary.md](../dictionary.md)
- Dapr — see [../dictionary.md](../dictionary.md)
- AKS (Azure Kubernetes Service) — see [../dictionary.md](../dictionary.md)
- VM Scale Set (VMSS) — see [../dictionary.md](../dictionary.md)

## Going deeper

- Previous: [L02 — Identity Is the Foundation](./L02-entra-id-and-managed-identities.md) — the RBAC scopes and managed identities you'll attach to whichever compute you pick here.
- Next: [L04 — Networking and Private Connectivity](./L04-networking-and-private-connectivity.md) — how App Service, Functions, Container Apps, and AKS actually reach a VNet, and why "VNet integration" means something different for each.
- [L06 — Infrastructure as Code and Deployment](./L06-iac-and-deployment.md) — the full Bicep/Terraform/pipeline treatment of standing these resources up repeatably.
- [L09 — Reliability, Scale, and Cost](./L09-reliability-scale-and-cost.md) — autoscale rules, reservations, and reading a bill once these compute choices are live in production.
- If Kubernetes concepts here felt thin, the [kubernetes](../../kubernetes/_index.md) guide covers AKS's underlying primitives in depth; [docker](../../docker/_index.md) covers the container image layer every option except raw VMs ultimately runs.
- For the AWS-side vocabulary this lesson kept nudging against (Lambda, Fargate, EKS, Auto Scaling Groups), the parallel compute lesson lives in [aws](../../aws/_index.md).
