# Integration Runtimes — Azure, Self-Hosted, and SSIS

> The Integration Runtime is the one decision in ADF that, if you get it wrong, no amount of clever pipeline design fixes later — it's the compute, and the compute has to physically be able to reach the data.

**Tier:** Novice
**Lesson handle:** Given a source list for a Wealth Management shop (a cloud SaaS API, an on-prem SQL Server behind the corporate firewall, and a folder of inherited SSIS packages), name the correct IR for each, draw the network path in one sentence per source, and write the specific infrastructure-team ask (box, OS, ports, service account, node count) for the self-hosted case.

## TL;DR

- ADF doesn't execute anything itself — every activity runs on an **Integration Runtime (IR)**, and there are exactly three current types: **Azure IR**, **Self-Hosted IR (SHIR)**, and **Azure-SSIS IR**.
- **Azure IR** is fully managed serverless compute Microsoft owns — you point at it, you never provision it. Use it for cloud-to-cloud movement, dispatching activities to other compute, and running Mapping Data Flows.
- **Self-hosted IR** is a Windows service you install on a machine that lives inside (or with a path into) the corporate network — it's how ADF reaches a SQL Server sitting behind a firewall with no public endpoint. It only makes **outbound** connections; nobody opens an inbound hole for it.
- SHIR scales by registering more nodes to the same logical IR — up to **4 nodes** documented — where **2 or more nodes buys you high availability** (synced credentials/config, automatic failover) and lets a single Copy activity fan out its work **across** nodes instead of being capped by one node's concurrency ceiling.
- **Azure-SSIS IR** is dedicated managed compute that hosts the actual SSIS execution engine, so you can lift-and-shift existing `.dtsx` packages into Azure with minimal rewrite. It is still fully supported in 2026 with no announced retirement date — but it is not where Microsoft is investing further. The honest phrase is **"supported, not strategic."**
- Do not confuse Azure-SSIS IR (open-ended support) with **Azure Database Migration Service (classic)**, which has an actual retirement date: **March 15, 2026**. Different service, different fate — mixing these up in an interview is an instant credibility hit.
- In an enterprise engagement, choosing and sizing the IR is an infrastructure conversation, not a pipeline-design one — you're handing a real ask to a network/server team, and getting it wrong costs days of round-tripping tickets.

## Intuition

Think of ADF's control plane as a dispatcher sitting in a call center that never leaves the building. The dispatcher (the factory/pipeline layer) decides *what* needs to happen — "move these rows from A to B" — but it has no hands. It needs a driver to actually go pick up the cargo and deliver it. The Integration Runtime is the driver, and which driver you hire depends entirely on *where the cargo is*.

If the cargo (your data) lives entirely in the cloud — Blob Storage, an Azure SQL Database, a SaaS API with a public endpoint — you hire **Azure IR**: a driver Microsoft owns, fully insured, always available, you never see the truck, you just pay for the trip. Zero setup.

If the cargo lives inside a building with a locked loading dock — an on-prem SQL Server sitting behind the corporate firewall with no public IP, which describes most Wealth Management back-office systems — Microsoft's driver literally cannot get in. There's no public door for them to knock on. So you install **your own driver** inside the building: a Windows service (the **self-hosted IR**) running on a VM or physical box that already has network access to the source system. That driver walks out the front door with the data (an *outbound* connection you initiate) and hands it off — nobody has to cut a new hole in the firewall for someone to walk in.

And if the cargo is already packed in old-style crates — SSIS packages built over the last fifteen years, full of Control Flow tasks and Data Flow transforms your organization's DBAs already understand — you don't want to re-pack everything into ADF's native format. **Azure-SSIS IR** is a specialized moving truck that's literally built to carry those exact crates, unopened, and run them in Azure. It works, and it's not going away — but the moving company (Microsoft) has stopped designing new crate types for it. All the new engineering goes into a different kind of truck (Fabric Data Factory) instead.

## What's actually happening

### The three current IR types, mechanically

**Azure Integration Runtime.** This is the default. Every dataset/linked service that points at something reachable over the public internet — Azure Blob Storage, Azure SQL Database, Azure SQL Managed Instance with a public endpoint, most SaaS connectors — uses Azure IR unless you tell it otherwise. It's serverless: you don't provision a VM, you don't patch an OS, you don't size anything except (optionally) a region and the throughput knobs covered in [L03](./L03-copy-activity.md) (parallelism, Data Integration Units). Azure IR is also what actually executes **Mapping Data Flows** — see [L05](./L05-transformation-options.md) for the Spark-cluster mechanics behind that.

**Self-hosted Integration Runtime (SHIR).** This is a downloadable Windows service (Microsoft still ships it as an MSI installer) that you register against your factory using an authentication key generated in the ADF portal, then install on a VM or physical server that has network line-of-sight to whatever you need to reach. Two properties matter enormously in a regulated shop:

1. **Outbound-only.** The SHIR node initiates HTTPS connections *out* to the Azure Data Factory service to poll for work and report status. Nobody on the network security team has to open an inbound port from the internet into the corporate network. This is the single fact that gets a self-hosted IR approved by an infrastructure team that would otherwise say no on principle — you're not asking them to expose anything.
2. **Credentials can live encrypted on the node itself**, not just in ADF's control plane. When the SHIR connects to the on-prem SQL Server, the credential material needed for that local hop can be held locally in encrypted form, which is part of why security teams tolerate it.

A SHIR isn't limited to one machine. You **register additional nodes to the same logical self-hosted IR**, forming a cluster — documented as supporting up to **4 nodes**. Node count buys you two different things depending on how many you add:

- **2+ nodes gives you high availability.** Credentials and configuration are synced across the nodes automatically, so if one node goes down mid-run (patching, reboot, hardware fault), another node in the cluster can pick up the work. This is the answer to "what happens if the box running the SHIR reboots at 2am during the batch window" — a question every infrastructure reviewer in a financial shop will ask.
- **2+ nodes also raises your concurrency ceiling.** A single SHIR node has a practical limit on how many concurrent copy jobs it can run well. Registering more nodes lets **one Copy activity fan its work out across multiple nodes**, so a single large copy operation isn't bottlenecked by what one Windows service on one box can push through.

These are related but distinct benefits — you can want HA without needing the extra throughput, or vice versa, but in practice a production SHIR serving a nightly batch load usually wants both.

**Azure-SSIS Integration Runtime.** This is dedicated, provisioned compute (you *do* size and pay for this one, unlike Azure IR) that stands up a managed SSIS execution environment inside Azure. You point your existing `.dtsx` package deployments at it and they run largely unmodified, using the SSIS engine that still ships as part of SQL Server. This exists specifically for **lift-and-shift**: a shop with fifteen years of accumulated SSIS packages doesn't want to rewrite them all as native ADF pipelines just to get off on-prem hardware — Azure-SSIS IR lets those packages keep running, hosted, with Azure handling the compute lifecycle instead of a DBA babysitting a physical SQL Server Integration Services install.

### The "supported, not strategic" framing — and the trap next to it

As of 2026, Azure-SSIS IR has **no Microsoft-announced retirement date**, and neither does SSIS itself — SSIS continues to ship as part of SQL Server releases. That's a genuinely defensible, factual statement. What's also true, and what you need to say in the same breath so you don't sound naive: Azure-SSIS IR is receiving **no significant new functional investment**. Microsoft's active engineering effort on the "next generation of this stuff" is going into Fabric Data Factory and Dataflow Gen2 (see [L10](./L10-architecture-and-judgment.md) for the full ADF/Synapse/Fabric landscape). So the honest, credibility-building sentence is: **"Azure-SSIS IR is supported, not strategic — safe to keep running an inherited estate on, risky to build new work on top of."**

The trap sitting right next to this fact, and one that will make you look sloppy if you conflate it: **Azure Database Migration Service (classic)** — a *different* Azure service, aimed at migrating databases (not running SSIS packages) — has an actual, dated retirement: **March 15, 2026**. It is easy to blur these together because both have "Azure," "Migration," and "legacy tooling" vibes. Say it precisely: Azure-SSIS IR (no retirement date, diminishing investment) is not the same thing as Azure Database Migration Service classic (hard retirement, March 15 2026).

### Why this is the make-or-break decision on the engagement

Every other ADF decision — which activity to use, how to structure control flow, how to handle incremental loads — is reversible with a pipeline edit and a redeploy. The IR choice is not, because it's entangled with **network topology and infrastructure ownership**, not just ADF configuration:

- If you point a pipeline at Azure IR for a source that's actually sitting behind a firewall, the connection simply fails — there's no partial-credit, no slow-but-working state. You find out on day one, but you find out *after* the ADF work is already scoped.
- If you provision a SHIR but undersize the box, or the infrastructure team firewalled outbound traffic more tightly than expected, you're now waiting on a different team's ticket queue to fix a networking problem, not an ADF problem — and that team doesn't report to your project timeline.
- If you assume Azure-SSIS IR will get you a modernization path "for free" because it's Microsoft's product too, you'll be unpleasantly surprised that new capability isn't coming — you inherited the packages, and you inherited whatever technical debt they carry, with a managed host under them but no rewrite happening automatically.

Getting the IR choice right, upfront, in the first design conversation, is what separates someone who's built real ADF pipelines from someone who's only clicked through the portal tutorial.

```mermaid
flowchart LR
    subgraph Azure Cloud
        ADF[ADF Control Plane<br/>pipelines, datasets, activities]
        AzureIR[Azure IR<br/>fully managed, serverless]
        SSISIR[Azure-SSIS IR<br/>dedicated managed compute]
        Blob[(Blob Storage /<br/>Azure SQL DB)]
    end
    subgraph Corporate Network - On-Prem
        SHIR[Self-Hosted IR<br/>Windows service, 1-4 nodes]
        OnPremSQL[(On-Prem SQL Server)]
    end
    ADF -->|dispatch| AzureIR
    ADF -->|dispatch| SSISIR
    ADF -->|dispatch, poll only| SHIR
    AzureIR <--> Blob
    SHIR -->|outbound only<br/>no inbound hole| OnPremSQL
    SSISIR -.->|runs lifted .dtsx packages| SSISIR
```
*Caption: Azure IR and Azure-SSIS IR live entirely in the cloud; the self-hosted IR is the only piece of ADF that runs inside the corporate network, and it only ever calls out.*

## The workflow (copy this)

For a new source, walk this decision every time — don't default to whatever IR the last dataset used:

1. **Ask: can Azure reach this source directly over the public internet, with credentials ADF can hold?** If yes (Azure SQL DB, Blob/ADLS, most SaaS APIs with a public endpoint and API key/OAuth) — use **Azure IR**. No provisioning step; it's the default IR already present in every factory.
2. **Ask: does this source sit behind a corporate firewall, on a private network, or on a box with no public endpoint?** (On-prem SQL Server, a file share on an internal network, an internal API.) If yes — you need a **self-hosted IR**.
   a. In the ADF portal: **Manage → Integration runtimes → New → Azure, Self-Hosted → Self-Hosted**. Name it, and you'll be given an authentication key.
   b. Install the self-hosted IR MSI on the target machine (or machines, if you're building an HA cluster), and register it using that key.
   c. Confirm outbound HTTPS connectivity from that machine to the Azure Data Factory service endpoints — this is the single most common install-day failure, and it's a firewall-rule problem, not an ADF problem.
   d. If this is going into production for a nightly batch window (see [L07](./L07-triggers-and-scheduling.md)), register a second node now, not later — retrofitting HA after a 3am outage is the wrong time to learn the process.
3. **Ask: is this an inherited SSIS package, not a from-scratch pipeline?** If yes — provision an **Azure-SSIS IR**, size it, and deploy the existing `.dtsx` packages into the SSISDB catalog it hosts. Do not attempt to hand-translate the package logic into native ADF activities unless you have a specific reason to (see [L10](./L10-architecture-and-judgment.md) for the lift-vs-rewrite decision framework).
4. **Write down which IR every linked service in the factory is using.** This becomes documentation the infrastructure team will ask for later, and it's the fastest way to catch "someone pointed a new dataset at Azure IR by accident and it's silently failing against an on-prem source" during code review.

## Produce the artifact

Write the actual **infrastructure ticket** you'd file to get a self-hosted IR node stood up for a real on-prem SQL Server source in a Wealth Management shop. This is the artifact that proves you understand the SHIR isn't just an ADF setting — it's a real ask against a real team's real backlog. Include:

- **Box sizing**: CPU/RAM baseline (state it qualitatively — e.g., "a mid-tier VM sized for moderate concurrent copy throughput, not a minimal utility box") and disk headroom for any local staging.
- **OS**: Windows Server (the self-hosted IR ships as a Windows service; state the supported OS family, don't guess a specific build number you haven't verified).
- **Outbound connectivity required**: HTTPS out to the Azure Data Factory service — no inbound rule needed, say so explicitly since that's the line that gets this approved fast.
- **Service account and SQL permissions**: a dedicated service account (not a shared admin login) with least-privilege read access to only the specific databases/tables in scope, following the same discipline you'd want in any [environments](../../environments/_index.md) story.
- **Node count**: state whether you're asking for 1 node (dev/test, no HA) or 2+ (production, HA + fan-out), and say why.
- **Patching owner**: who owns Windows Update and .NET runtime patching on this box long-term — this is infrastructure debt that outlives the ADF project.
- **Offline alerting**: who gets paged when the SHIR node goes offline mid-batch, and how (tie this forward to the monitoring story in [L09](./L09-monitoring-and-operations.md)).

Keep it to one page. If you can't write this ticket crisply, you don't yet understand what you're asking for.

## Pitfalls

- **Assuming Azure IR "just works" for an on-prem source and finding out at connection-test time.** The tell: a linked service test connection fails with a generic network/timeout error, not a permissions error — that's usually a sign you pointed it at the wrong IR entirely, not a credentials problem.
- **Standing up a single-node SHIR for production and treating it as done.** The tell: nobody can answer "what happens if that box reboots during the 2am load," and the honest answer is "the pipeline run fails and someone has to notice." One node with no HA is a fine dev/test setup and a liability in production.
- **Forgetting that SHIR concurrency is a real ceiling.** A single node has a practical limit on concurrent jobs; if a design assumes twenty parallel copy activities all racing through one SHIR node, you'll get throttling and unpredictable run times, not error messages that clearly say why (see the ForEach parallelism trap in [L04](./L04-control-flow-metadata-driven.md), which is the same underlying resource-ceiling problem one level up).
- **Conflating Azure-SSIS IR's open-ended support with active investment.** The tell: someone requests a new ADF-native feature to be "added to SSIS" and is surprised it isn't happening — Azure-SSIS IR runs what SSIS already does, it isn't gaining new capability.
- **Conflating Azure-SSIS IR with Azure Database Migration Service (classic).** The tell: someone says "isn't that the thing retiring in March 2026?" about SSIS — no, that's DMS classic, a different, unrelated service with an actual sunset date.
- **Letting the service account for the SHIR's SQL connection be a shared, over-privileged login.** The tell: nobody can name exactly which tables the SHIR's credential can read, which is an audit finding waiting to happen in a regulated shop.
- **Not budgeting time for the infrastructure team's own approval cycle.** The tell: the ADF pipeline design is "done" in a sprint, but the SHIR box hasn't been provisioned yet because that ticket sat in a different team's queue for two weeks. The IR ask should go in on day one of the engagement, not after the pipelines are built.

## Common misconception

> "ADF runs in the cloud, so it can reach anything my Azure subscription can see."

False — ADF's control plane reaching *your subscription* has nothing to do with it reaching *your on-prem network*. Azure IR has no path into a private, firewalled network at all; that path only exists if you install a self-hosted IR inside that network yourself.

> "Self-hosted IR means Microsoft needs an open port into our network."

Backwards. The self-hosted IR only makes outbound connections to poll for work; this is precisely why network security teams approve it — there is no inbound hole to defend.

> "SSIS is basically dead now that ADF exists."

Not what the record shows. SSIS still ships with SQL Server, and Azure-SSIS IR has no announced retirement date. The accurate statement is that it's not receiving new investment — "supported, not strategic" — which is a meaningfully different and more defensible claim than "deprecated."

## Check yourself

<details><summary>A source is an Azure SQL Database with a public endpoint and firewall rules allowing Azure services. Which IR, and why?</summary>
Azure IR. It's a fully managed, cloud-reachable source with no on-prem network involved — no self-hosted component needed.
</details>

<details><summary>Why does a self-hosted IR only need outbound connectivity, and why does that matter to a security review?</summary>
The SHIR node polls the Azure Data Factory service and initiates data-movement connections itself; nothing calls into the corporate network from outside. This means the security team never has to open an inbound firewall rule, which is usually the difference between fast approval and a multi-week network-change request.
</details>

<details><summary>What two distinct benefits does registering a second node to a self-hosted IR cluster provide, and are they the same thing?</summary>
High availability (credentials/config synced across nodes, so the cluster survives one node going down) and increased throughput (a single Copy activity can fan its work out across nodes past one node's concurrency ceiling). They're related but distinct — you could want one without needing the other, though production nightly-batch scenarios usually want both.
</details>

<details><summary>Is Azure-SSIS IR being retired? What is the accurate, defensible statement instead?</summary>
No — there is no announced retirement date for Azure-SSIS IR or for SSIS itself, which still ships with SQL Server. The accurate framing is "supported, not strategic": it keeps running, but it isn't getting meaningful new functional investment, which is going to Fabric Data Factory instead.
</details>

<details><summary>What is Azure Database Migration Service (classic), and why must you never say it in the same breath as Azure-SSIS IR without distinguishing them?</summary>
It's a separate, unrelated Azure service used for database migrations, and it has an actual scheduled retirement of March 15, 2026. Conflating it with Azure-SSIS IR (which has no retirement date) is a factual error that reads as not knowing the current product landscape.
</details>

<details><summary>Name three items that belong in the infrastructure-team ask for a production self-hosted IR node.</summary>
Any three of: box sizing (CPU/RAM), OS (Windows Server), outbound-only connectivity requirement, a least-privilege service account with named SQL permissions, node count and HA rationale, a patching owner, and offline alerting/paging.
</details>

## Terms used

- Integration Runtime — see [../dictionary.md](../dictionary.md)
- Self-Hosted IR (SHIR) — see [../dictionary.md](../dictionary.md)
- Azure-SSIS IR — see [../dictionary.md](../dictionary.md)
- High availability (HA) — see [../dictionary.md](../dictionary.md)
- Linked service — see [../dictionary.md](../dictionary.md)
- Data Integration Units (DIU) — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L01 — What ADF Actually Is, and Its Object Model](./L01-what-adf-is-object-model.md) — the linked-service/dataset/IR relationship this lesson assumes.
- [L03 — The Copy Activity in Earnest](./L03-copy-activity.md) — where IR choice meets throughput controls like parallelism and DIUs.
- [L07 — Triggers, Windows, and the Nightly Batch Cycle](./L07-triggers-and-scheduling.md) — why SHIR reliability matters most during the overnight batch window.
- [L09 — Monitoring, Failure Handling, and Operations](./L09-monitoring-and-operations.md) — alerting on a SHIR node going offline mid-run.
- [L10 — Architecture, Migration, and Judgment](./L10-architecture-and-judgment.md) — the full ADF/Synapse Pipelines/Fabric landscape, and the SSIS lift-vs-rewrite decision.
- [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) — the conceptual companion guide for ETL/ELT theory this guide doesn't re-teach.
- [../../environments/_index.md](../../environments/_index.md) — least-privilege service account discipline referenced in the artifact section.
