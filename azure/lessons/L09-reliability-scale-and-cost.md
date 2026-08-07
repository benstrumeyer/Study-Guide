# Reliability, Scale, and Cost

> Every architecture diagram promises "highly available" — this lesson is where you learn to do the arithmetic that proves or disproves it, and the same rigor for the bill.

**Tier:** Expert
**Lesson handle:** Given an architecture diagram, compute its composed SLA, name the DR pattern its topology actually implements (not the one it claims), and read one line item on an Azure bill to identify which resource, tag, and pricing model produced it.

## TL;DR

- SLAs **multiply down a dependency chain** — a request touching five 99.9% dependencies is not 99.9% available, it's the product of all five, and every additional hop makes the ceiling lower, not higher.
- **Availability zones (AZs)** protect against a datacenter failure inside one region; **region pairs** protect against losing an entire region. They solve different failure domains and most services need you to opt into both explicitly.
- **RTO** (how long you're down) and **RPO** (how much data you lose) are business decisions dressed up as engineering ones — the architecture only exists to hit numbers someone else picked.
- Azure's DR posture comes in named tiers — locally redundant, zone-redundant, geo-redundant, geo-zone-redundant storage (LRS/ZRS/GRS/GZRS) — and picking one is a cost/RPO tradeoff, not a checkbox.
- **Autoscale** rules are reactive by default (scale on a metric threshold after the fact) unless you layer on scheduled or predictive rules — naive threshold autoscale under-provisions during fast ramps.
- Azure's discount levers — **Reservations**, **Savings Plans**, **Spot VMs**, and **Azure Hybrid Benefit** — trade different things (commitment length, workload flexibility, interruptibility, existing licenses) for discount depth; they are not interchangeable.
- Reading a bill starts with **tags**, not resource names — a well-tagged estate lets you answer "what did the Wealth Management reporting service cost last month" in one Cost Management query; a poorly-tagged one never will.
- The expert-tier failure mode isn't ignorance of any one of these — it's presenting a single-region, single-zone deployment with an SLA claim nobody actually computed.

## Intuition

Picture a relay race where each runner has a 99.9% chance of not tripping. One runner, you're basically fine — 99.9% you finish clean. Now put five runners in the relay, each independently might trip, and suddenly your overall "team finishes clean" probability isn't 99.9% anymore, it's 0.999 raised to the fifth power, which is about 99.5%. Add a sixth and seventh runner (an API Management gateway, a Service Bus queue, a downstream partner API) and you're down further. Nobody lied about any single runner's reliability — the team's number was never the same number as any individual's, and it only ever goes down as the relay gets longer. That's every "our platform is 99.9% available" claim you'll ever review: it's true of one hop and almost certainly false of the whole request path, and your job is to do the multiplication before someone else does it for you in a postmortem.

Availability zones and region pairs are two different insurance policies against two different disasters. A zone is "the building next door has its own power and cooling, so if this building loses power, the building next door doesn't." A region pair is "if the entire city floods, there's a sibling city on a different part of the power grid and a different fault line that has your data too." You buy zone redundancy assuming buildings fail; you buy geo-redundancy assuming regions fail. Most outages are zone-scale (a rack, a datacenter); true region-loss events are rarer and slower to recover from — which is exactly why RTO/RPO conversations exist: they're the honest admission of "if the rare bad thing happens, how long are we down and how much do we lose," priced out in dollars of redundancy against dollars of downtime.

## What's actually happening

### Composed SLA math

Azure publishes an SLA per service (a percentage uptime commitment with a service-credit remedy if missed — not a guarantee, a contractual refund trigger). When a request path depends on N services in series, the **composed availability is the product of each service's SLA**, because all of them must be up simultaneously for the request to succeed:

```
Composed SLA = SLA₁ × SLA₂ × SLA₃ × ... × SLAₙ
```

Example: App Service (99.95%) → Azure SQL Database (99.99%) → Key Vault (99.99%) → a downstream partner API with no published SLA (treat as unknown/lower). Multiply the three you can quantify: 0.9995 × 0.9999 × 0.9999 ≈ 0.9993, or about 99.93% — already below any one link, and that's before adding the partner API whose real number is probably worse. Multiple **independent, redundant** paths compose the other direction: two zone-redundant instances behind a load balancer, each 99.9% available, fail together only if both fail simultaneously, so composed availability for that parallel pair is roughly `1 − (1−0.999)×(1−0.999)` ≈ 99.9999% — parallelism is how you claw availability back after serial dependencies eroded it.

The practical skill isn't memorizing per-service SLA numbers (they change, and are qualitative for this lesson's purposes) — it's recognizing the shape: **every serial hop is a tax on availability, every redundant parallel path is a rebate**, and a real architecture usually has both, so the composed number requires walking the actual request path, not reading the marketing page for any single resource.

### Availability zones vs region pairs

**Availability Zones**: physically separate locations within a region, each with independent power, cooling, and networking, connected by low-latency private fiber. Not every region has zones (check per-region before promising zone redundancy). Enabling zone redundancy on a resource (zone-redundant Storage, a zone-redundant App Service Premium plan, VMSS with zones spread across instances) means a single datacenter failure doesn't take the resource down — traffic shifts to the surviving zones, usually with no application-level intervention. This is your **datacenter-loss insurance**, and it's the default expectation for any production Wealth Management workload today; treat single-zone deployment as something you'd have to justify, not the default.

**Region pairs**: Azure regions are matched into pairs (e.g., East US ↔ West US, or two regions within the same geography for data-residency reasons) with engineering commitments around staggered planned maintenance and prioritized recovery order if a broad-scale outage hits one region of the pair. This is your **region-loss insurance**. It requires you to explicitly replicate data and deploy compute into the paired region — Azure does not do this for you by default for most PaaS services. Geo-redundant storage replicates data asynchronously to the pair; geo-redundant compute (a second App Service, a secondary Azure SQL replica) is something you provision and, in an active-passive design, something you fail over to manually or via Traffic Manager / Front End health probes.

The two are not substitutes. Zone redundancy inside one region does nothing if that whole region goes dark. Region-pair redundancy without zone redundancy inside each region leaves you exposed to the far more common single-datacenter failure. A defensible production design layers both: zone-redundant inside the primary region, geo-replicated to the paired region for the rare regional event.

### DR patterns and RTO/RPO

**RTO (Recovery Time Objective)**: maximum acceptable time between an outage starting and service being restored. **RPO (Recovery Point Objective)**: maximum acceptable data loss, measured in time (how far back does the last durable copy go). These numbers come from the business — "trading desk reporting can be down 4 hours and lose 15 minutes of data" is a conversation with product/compliance, not an architecture decision — and the architecture exists purely to hit them at the lowest cost that satisfies the requirement. A common interview trap is architects who reach for the fanciest DR pattern without ever being told the actual RTO/RPO target; that's solving a problem nobody stated.

Azure DR patterns, cheapest/slowest to most-expensive/fastest:

1. **Backup and restore** — periodic backups (Azure Backup, database point-in-time restore) with no standing secondary infrastructure. Cheapest, but RTO is "however long it takes to provision infrastructure and restore," often hours; RPO is the backup interval, often ≥15 minutes to hours.
2. **Cold/warm standby (pilot light)** — minimal secondary-region infrastructure kept provisioned but scaled down or stopped (a small VM, a paused database), scaled up on failover. Faster RTO than pure backup/restore, still requires an activation step.
3. **Active-passive with async replication** — full secondary region provisioned and running, data replicated asynchronously (geo-redundant storage, Azure SQL geo-replication, Cosmos DB with a secondary write region disabled). Failover is a promotion of the secondary, typically minutes; RPO is bounded by replication lag, not the backup interval, so it's much tighter — but async means some in-flight data can still be lost.
4. **Active-active (multi-region)** — both regions serving live traffic, data replicated near-synchronously or via a globally distributed data store (Cosmos DB multi-region writes). Lowest RTO (often seconds, via traffic rerouting) and lowest RPO, at the highest cost and highest architectural complexity — conflict resolution, data consistency across regions, and doubled operational surface all become real problems you now own.

Storage redundancy tiers map directly onto this ladder and are worth knowing by name because they show up on every architecture review and every bill: **LRS** (locally redundant storage — three copies within one datacenter, cheapest, no zone or region protection), **ZRS** (zone-redundant — three copies across availability zones in one region), **GRS** (geo-redundant — LRS in the primary region plus async-replicated copies in the paired region), **GZRS** (geo-zone-redundant — ZRS in the primary plus geo-replication to the pair, the strongest and most expensive combination). Read-access variants (RA-GRS, RA-GZRS) additionally let you read from the secondary region without a failover, which is a separate decision from whether you can *write* there.

```mermaid
flowchart LR
    subgraph "Primary Region"
        Z1[Zone 1] --- Z2[Zone 2] --- Z3[Zone 3]
    end
    subgraph "Paired Region"
        P1[Zone 1] --- P2[Zone 2] --- P3[Zone 3]
    end
    Z1 -. "async replication (GRS/GZRS)" .-> P1
    Z2 -. zone redundancy inside region .-> Z3
```
*Zones absorb a datacenter failure; region-pair replication absorbs a regional failure — they compose, they don't substitute.*

### Autoscale rules

Azure Monitor autoscale (applied to VM Scale Sets, App Service plans, and other scalable resources) fires on rule sets you define: a metric (CPU%, memory, queue length, HTTP queue length, or a custom Application Insights metric), a threshold, an aggregation window, and a scale action (add/remove N instances, or scale to an exact count). The default posture is **reactive**: the metric has to cross the threshold and stay there for the evaluation window before a scale-out action fires, and then the new instance has to actually boot and warm up (which for a .NET app with JIT and DI-container startup work is not instantaneous). This creates a lag between "load actually increased" and "capacity actually increased" — during that lag, existing instances eat the overflow, which is exactly when users see slow responses or errors.

Three refinements matter in a real engagement:
- **Scheduled/recurring rules** — a separate profile for known-predictable load (market open, month-end reporting batch, overnight settlement jobs) that pre-scales capacity on a calendar schedule instead of waiting for the metric to cross a threshold. This is the single highest-leverage fix for "the autoscaler was too slow" complaints in finance workloads, because financial load is often calendar-predictable.
- **Scale-in caution** — scale-in (removing instances) should have a longer cooldown and more conservative threshold than scale-out, or you get "flapping": scale out under load, load briefly dips, scale in, load returns immediately, scale out again — thrashing that costs more in instance-boot overhead than it saves.
- **Predictive autoscale** (available on VM Scale Sets) uses historical patterns to pre-scale ahead of anticipated load rather than only reacting to current metrics — useful when load is predictable but not on a fixed calendar schedule.

```bicep
resource autoscale 'Microsoft.Insights/autoscalesettings@2022-10-01' = {
  name: 'appsvc-autoscale'
  location: location
  properties: {
    targetResourceUri: appServicePlan.id
    enabled: true
    profiles: [
      {
        name: 'CPU-reactive'
        capacity: { minimum: '2', maximum: '10', default: '2' }
        rules: [
          {
            metricTrigger: {
              metricName: 'CpuPercentage'
              metricResourceUri: appServicePlan.id
              timeGrain: 'PT1M'
              statistic: 'Average'
              timeWindow: 'PT10M'
              timeAggregation: 'Average'
              operator: 'GreaterThan'
              threshold: 70
            }
            scaleAction: { direction: 'Increase', type: 'ChangeCount', value: '2', cooldown: 'PT5M' }
          }
        ]
      }
    ]
  }
}
```

### Cost discount levers

Azure gives you four distinct ways to pay less than pay-as-you-go for compute, and they trade different things away:

- **Reservations (Reserved Instances)** — commit to a specific VM size/family (or database tier, etc.) in a specific region for 1 or 3 years, paid up front or monthly, in exchange for a substantial discount. Inflexible on instance type/region but flexible in the sense that reservation exchanges and instance-size-flexibility within a series are supported. Best for steady-state, predictable baseline load you know you'll run for the commitment term.
- **Savings Plans** — commit to a specific **hourly spend amount** (not a specific VM size or region) for 1 or 3 years; the discount applies automatically to whatever eligible compute you run, up to that committed spend, across VM families and regions. Trades some discount depth (usually less than a matched Reservation) for far more flexibility — the right choice when you know your steady-state dollar spend but not the exact shape of the infrastructure that will produce it.
- **Spot VMs** — bid for Azure's unused compute capacity at a steep discount, with the explicit tradeoff that Azure can evict your instance with short notice when it needs the capacity back for pay-as-you-go customers. Only appropriate for interruptible workloads: batch processing, CI/CD build agents, dev/test, stateless horizontally-scaled workers that tolerate a node disappearing. Never for anything stateful or latency-sensitive to interruption, and never for anything with an SLA commitment riding on it.
- **Azure Hybrid Benefit** — if you already own on-prem Windows Server or SQL Server licenses with Software Assurance (or qualifying subscriptions), apply them to Azure VMs or Azure SQL to avoid paying for the OS/SQL license again inside the Azure meter — you still pay for the underlying compute, you just stop double-paying for the license. This is a licensing-reuse lever, not a compute-commitment lever, and it stacks with Reservations/Savings Plans (the license discount and the compute-commitment discount are separate axes).

None of these substitute for right-sizing. A Reservation on an oversized VM just locks in waste at a discount — the correct order of operations in a real cost engagement is: right-size first, then commit.

### Reading a bill by tag

Azure Cost Management + Billing is where actual spend surfaces, and the entire practice of making it legible depends on **tags** applied consistently at resource, resource-group, or subscription level (Cost Analysis can filter and group by tag). A tagging scheme that includes at minimum `CostCenter`/`BusinessUnit`, `Environment` (prod/staging/dev), and `Application`/`Workload` lets you pivot the bill by "what did the Wealth Management client-reporting workload cost in production last month" — without a tag, that answer requires manually cross-referencing resource names against a mental map that only lives in one person's head.

Two nuances that separate someone who's used the portal from someone who's read a real bill:
- **Not everything is taggable, and not every taggable resource inherits tags from its resource group automatically** — tag policy (via Azure Policy, see the security/governance lesson) is how you enforce the scheme rather than hoping people remember.
- **Shared resources break clean attribution** — a single App Service Plan hosting five apps, or one Azure SQL server hosting many databases for different teams, shows up as one cost line that Cost Analysis can't split by tag if the tag lives on the parent resource, not the workload-specific child. This is a real, recurring finding in cost reviews: shared infrastructure is cheaper to run and *harder to attribute*, and the tradeoff has to be made consciously, not discovered during an audit.

Budgets and alerts (Cost Management → Budgets) let you set a spend threshold per scope (subscription, resource group, or a tag-filtered scope) and fire an action-group alert (see the observability lesson) before the bill surprises anyone — this is the FinOps equivalent of the alerting discipline you'd apply to error rates.

## The workflow (copy this)

1. **Draw the real request path**, not the marketing diagram — every hop a production request actually makes, including third-party APIs, and note each hop's published SLA (or mark it unverified if none exists).
2. **Multiply the SLAs** for the serial portion; for any redundant parallel portion, compute the complement-of-both-failing math instead. This gives you the honest composed availability.
3. **State the failure domain you're actually protecting against** for each redundancy decision — "this protects against a datacenter loss" (zone redundancy) vs "this protects against a regional loss" (geo-replication) — and confirm both are in place if the business needs both.
4. **Get RTO/RPO numbers from the business owner**, not from the architecture — ask "how long can this be down" and "how much data can we lose" before picking a DR pattern.
5. **Pick the cheapest DR pattern (backup/restore → pilot light → active-passive → active-active) that satisfies the stated RTO/RPO** — don't default to active-active because it's impressive.
6. **Check redundancy tier on data services against that RTO/RPO** — LRS/ZRS/GRS/GZRS for Storage, similarly named tiers for SQL/Cosmos — and confirm it matches, not just "whatever the default was."
7. **Review autoscale rules for reactive-only gaps** — if load has a known calendar pattern (open of business, month-end), add a scheduled profile; check scale-in cooldown isn't causing flapping.
8. **Right-size before committing** — verify current VM/tier sizing is correct before layering Reservations or Savings Plans on top of it.
9. **Match the discount lever to the workload's flexibility**: steady-state known shape → Reservation; steady-state unknown shape → Savings Plan; interruptible → Spot; existing licenses → stack Hybrid Benefit on any of the above.
10. **Query Cost Analysis grouped by tag** for the workload in question; if the answer requires manual cross-referencing, that's a tagging-policy gap to raise, not a one-off query to hand-roll every month.

```bash
# az CLI: query cost by tag for the last 30 days (illustrative shape, not exact syntax for every API version)
az costmanagement query \
  --type Usage \
  --timeframe MonthToDate \
  --dataset-grouping name=tagName type=TagKey \
  --scope "/subscriptions/<sub-id>"
```

## Produce the artifact

Build a one-page **Reliability & Cost Brief** for a single real (or realistic) workload — pick something like "client statement generation pipeline: Functions → Service Bus → Azure SQL → Blob Storage." It should contain:

1. A request-path diagram with each hop's SLA labeled and the composed SLA computed and shown as math, not just asserted.
2. A one-line RTO/RPO target (invented but plausible for the workload — e.g., "RTO 2 hours, RPO 15 minutes") and the DR pattern that satisfies it, named.
3. The storage/database redundancy tier chosen (LRS/ZRS/GRS/GZRS or SQL equivalent) and one sentence justifying why that tier and not a cheaper or more expensive one.
4. One autoscale rule (reactive or scheduled) written as Bicep or described precisely enough to write, with the specific metric and threshold.
5. A recommendation on discount lever (Reservation/Savings Plan/Spot/Hybrid Benefit) for the compute in this workload, with the one-sentence reasoning tying it to the workload's flexibility.
6. A tag schema (three or four tag keys) that would let Cost Analysis answer "what does this workload cost per month" cleanly.

This is the artifact a client would actually expect from a senior contractor in week two — not a diagram, a set of decisions with the arithmetic and reasoning attached.

## Pitfalls

- **Claiming a composed SLA that's actually just the highest-SLA component's number.** The tell: the architecture diagram has five hops and the reliability slide has one percentage that matches the database's SLA. Nobody did the multiplication.
- **Zone-redundant but not geo-redundant, presented as "fully HA."** The tell: ask "what happens if the whole East US region goes down" and the answer is a shrug or "that's never happened" — that's not a DR plan, that's an assumption.
- **DR pattern chosen before RTO/RPO was ever asked for.** The tell: the architecture has active-active multi-region for a workload nobody has confirmed needs sub-minute recovery, and the extra operational complexity (conflict resolution, doubled monitoring, doubled cost) was never weighed against a cheaper pattern that would have met the real requirement.
- **Reactive-only autoscale on a workload with known calendar spikes.** The tell: incident reports cluster at market open or month-end, and the fix proposed is "raise the max instance count" instead of "add a scheduled profile that pre-scales before the known spike."
- **Reservation purchased on an oversized VM.** The tell: someone reports a big cost win from a 3-year Reservation, but nobody checked whether the VM was 2x oversized for its actual load first — the discount locked in the waste.
- **Spot VMs under something stateful or SLA-bearing.** The tell: a Spot-backed node holds session state or is the sole instance of a service with an uptime commitment, and an eviction notice becomes an incident instead of a non-event.
- **Untagged or inconsistently-tagged shared resources making a cost question unanswerable.** The tell: someone asks "what does Team X's stuff cost" and the answer takes a week of manual cross-referencing instead of one Cost Analysis query.
- **Confusing Hybrid Benefit with a compute discount.** The tell: someone claims Hybrid Benefit "saves money on compute" — it saves money on license, and only if you already own qualifying licenses; it does nothing for a shop with no existing Windows Server/SQL Server licensing to reuse.

## Common misconception

> "Our platform has 99.9% availability because that's what [Azure service]'s SLA says."
A single service's published SLA is not your platform's availability. Your platform's availability is the composed product of every dependency in the actual request path, and it is very often *lower* than any individual component's number — the direction of travel is always down as you add serial hops, never up.

> "Availability zones mean we're covered if the region goes down."
Zones protect against a datacenter-level failure within one region. A true region-wide event takes zone-redundant resources down along with everything else in that region — region-pair replication is the separate, additional thing that protects against that scenario, and it isn't automatic.

> "Autoscale means we never have to think about capacity again."
Default reactive autoscale still has a lag between load increasing and capacity actually being available, and it does nothing for load spikes you could have predicted from a calendar. Autoscale is a safety net under manual capacity planning, not a replacement for it.

> "Reserved Instances and Savings Plans are basically the same thing with different names."
A Reservation commits to a specific VM size and region for a discount; a Savings Plan commits to an hourly spend amount and applies flexibly across VM families and regions for a (usually smaller) discount. They solve different certainty problems — one requires certainty about shape, the other only requires certainty about spend.

## Check yourself

<details><summary>A request path touches four services with published SLAs of 99.95%, 99.99%, 99.9%, and 99.99%. What's the composed availability, and is it higher or lower than any individual service's SLA?</summary>
Multiply them: 0.9995 × 0.9999 × 0.999 × 0.9999 ≈ 0.9983, or about 99.83%. It's lower than every individual service's SLA — serial composition always pulls the total below the weakest link, and here it's below even the 99.9% link because all four have to hold simultaneously.
</details>

<details><summary>Your app is deployed zone-redundant in East US only. A widespread East US regional outage occurs. What happens, and what would have prevented it?</summary>
Zone redundancy doesn't protect against a regional event — all zones in East US go down together, so the app is unavailable. Only geo-replication to a paired region (with a failover plan, whether backup/restore, pilot light, active-passive, or active-active) would have preserved availability, and only if compute/data were actually provisioned in the pair beforehand, not just theoretically possible.
</details>

<details><summary>Who should decide the RTO/RPO for a workload, and what happens if the architect picks the DR pattern before that number exists?</summary>
The business owner (product, compliance, or whoever owns the risk) sets RTO/RPO based on what the organization can tolerate. If the architect picks a DR pattern first, they're either over-building (paying for active-active when backup/restore would have satisfied an unstated lenient requirement) or under-building (guessing wrong on a strict requirement they never confirmed) — either way it's solving a problem nobody actually specified.
</details>

<details><summary>Why might a Savings Plan be preferred over a Reservation even though it usually offers a smaller discount?</summary>
A Reservation locks in a specific VM size and region for the commitment term; if the workload's shape changes (different VM family, different region, migrated to a different compute type), the Reservation's discount may not apply cleanly. A Savings Plan commits to a spend amount and applies automatically across VM families and regions, so it tolerates infrastructure change without losing the discount — worth the smaller discount when the future shape is uncertain.
</details>

<details><summary>A cost review can't answer "what does the client-reporting workload cost per month" in under a query. What's the root cause, and what's the fix?</summary>
The root cause is almost always inconsistent or missing tagging — either the workload's resources aren't tagged with a consistent key (like `Application` or `Workload`), or the workload shares infrastructure (an App Service Plan, a SQL server) with other workloads at a level where the tag lives on the parent, not attributable to the child. The fix is a tag-governance policy (enforced via Azure Policy) requiring the relevant tags at creation time, and, where sharing makes attribution impossible, a conscious decision about whether that sharing is worth the lost cost visibility.
</details>

<details><summary>Why is a Spot VM a poor fit for a stateful, SLA-bearing service even at a steep discount?</summary>
Spot VMs can be evicted by Azure with short notice whenever the underlying capacity is needed back for pay-as-you-go demand. A stateful service loses its state (or requires expensive replication to tolerate it) on eviction, and an SLA-bearing service's uptime commitment is directly threatened by an eviction Azure can trigger on its own schedule, not yours — the discount isn't worth an SLA breach.
</details>

## Terms used

- Composed SLA — see [../dictionary.md](../dictionary.md)
- Availability Zone — see [../dictionary.md](../dictionary.md)
- Region pair — see [../dictionary.md](../dictionary.md)
- RTO / RPO — see [../dictionary.md](../dictionary.md)
- LRS / ZRS / GRS / GZRS — see [../dictionary.md](../dictionary.md)
- Autoscale profile — see [../dictionary.md](../dictionary.md)
- Reservation (Reserved Instance) — see [../dictionary.md](../dictionary.md)
- Savings Plan — see [../dictionary.md](../dictionary.md)
- Spot VM — see [../dictionary.md](../dictionary.md)
- Azure Hybrid Benefit — see [../dictionary.md](../dictionary.md)
- Cost Management + Billing — see [../dictionary.md](../dictionary.md)
- Resource tag — see [../dictionary.md](../dictionary.md)

## Going deeper

- Previous: [L08-security-and-governance.md](./L08-security-and-governance.md) covers the Azure Policy machinery that can enforce the tagging discipline this lesson depends on.
- Next: [L10-architect-judgment.md](./L10-architect-judgment.md) folds reliability and cost into the Well-Architected Framework's full tradeoff picture, including how this composed-SLA thinking fits the Reliability pillar alongside the other four.
- For the general SLA/error-budget vocabulary this lesson assumes (SLI, SLO, error budgets), see the companion [../../slos-and-alerting/_index.md](../../slos-and-alerting/_index.md) guide.
- For the broader discipline of designing for failure — retries, circuit breakers, bulkheads — that determines whether a composed SLA calculation is even the right lens, see [../../resilience-failure-handling/_index.md](../../resilience-failure-handling/_index.md).
- For FinOps practices beyond a single bill review — showback/chargeback, unit economics, forecasting — see [../../cloud-cost-finops/_index.md](../../cloud-cost-finops/_index.md).
- If you're coming from AWS: the AWS guide's treatment of Multi-AZ vs cross-region replication and Reserved Instances/Savings Plans/Spot is the direct analogue set — see [../../aws/_index.md](../../aws/_index.md) for the mirror-image vocabulary.
