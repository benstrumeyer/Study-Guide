# Architect Judgment on an Unfamiliar Estate

> On an estate you didn't design, the job isn't picking the "best" architecture — it's finding the tradeoff the last team already made, naming it, and deciding whether to keep paying for it.

**Tier:** Master
**Lesson handle:** Given read access to an unfamiliar Azure subscription (or a description of one in an interview), produce a one-page Well-Architected assessment — a table scoring each of the five pillars Poor/Adequate/Strong with one sentence of evidence per row — inside your first hour on the estate, without touching a single resource.

## TL;DR

- The Well-Architected Framework's five pillars — **Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency** — are not a checklist to max out. They're in tension with each other; the job is naming which pillar the org is (consciously or not) sacrificing, and asking whether that was a decision or an accident.
- PaaS vs IaaS is not a technical choice made once per resource — it's an organizational bet about who owns operational toil. A shop drowning in tickets from hand-patched VMs made that bet years ago and doesn't know it's revisitable.
- The landing zone (platform landing zone + N application landing zones) is the shape every subscription topology eventually converges toward, whether the org planned it or backed into it through subscription sprawl.
- Migration engagements fail predictably: at the assessment gap (nobody inventoried what's actually running), the "lift and shift" gap (moving a bad architecture faster doesn't fix it), and the cutover gap (DNS and connection strings are where migrations actually die, not compute).
- Week one on someone else's estate is archaeology, not architecture. You read tags, resource groups, and the bill before you propose anything — the bill is the most honest documentation the estate has.
- A Resource Group boundary tells you almost nothing by itself (no clean AWS analogue — closest is a tag-scoped CloudFormation stack, but RGs are a permanent home, not an ephemeral deploy unit) — the naming convention and the RBAC assignments layered on top are where the real intent lives.
- "Cloud Adoption Framework" and "Well-Architected Framework" are different tools for different moments: CAF is what you read before you have a subscription; WAF is what you apply to one that already exists.

## Intuition

Imagine you're handed the keys to a house you didn't build, mid-renovation, with the previous contractor gone. You don't start swinging a hammer. You walk every room first. You look at what's load-bearing and what's cosmetic. You check which wires go where the fuse box says they shouldn't. You notice the room that's suspiciously over-insulated (someone spent a fortune there) next to the room with exposed wiring (someone ran out of budget or time). That imbalance — not any single defect — is the real diagnostic. It tells you what the previous owner was optimizing for, under what constraint, and where the story of "why does this look like this" actually lives.

An Azure estate you inherit is that house. The five WAF pillars are the five things you check in every room — is it structurally sound (Reliability), is it locked (Security), is the heating bill sane (Cost), can someone maintain it without you in the room (Operational Excellence), does it feel responsive when you flip a switch (Performance Efficiency). You will never find a house that's a 10/10 on all five, because insulating perfectly costs money that could have gone into a sounder foundation. Every real estate is a set of tradeoffs someone made under a deadline. Your job in week one is not to grade the house against an ideal house. It's to figure out which tradeoffs were deliberate engineering decisions and which were just what happened when nobody was looking — because those two categories require completely different responses. A deliberate tradeoff you challenge with data. An accidental one you can often fix cheaply, because nobody chose it, they just never got un-chosen.

PaaS vs IaaS is the same shape at a different scale: it's the choice between "the landlord handles the roof" and "you own the roof and get to pick the shingles." Neither is right in the abstract. A regulated shop with idiosyncratic SQL Server extended stored procedures and a DBA team that's been keeping SQL Server humming for fifteen years might rationally choose IaaS (SQL on a VM) for that one workload, while running every stateless web app on App Service. The mistake isn't choosing IaaS. The mistake is choosing it by default, or accident, or "that's how we did it on-prem," rather than because someone weighed the toil against the control it buys.

## What's actually happening

**The five pillars as a tradeoff instrument, not a scorecard.** Reliability, Security, Cost Optimization, Operational Excellence, and Performance Efficiency (watch for blog content inflating this to six pillars — Microsoft's official framework is five) are designed to pull against each other. More redundancy (Reliability) costs more (fights Cost Optimization). Locking down network paths with Private Endpoints and strict NSGs (Security) adds latency and operational surface (fights Performance Efficiency and Operational Excellence). Autoscaling aggressively for headroom (Performance Efficiency) burns budget you didn't reserve (fights Cost Optimization). If an assessment scores every pillar "Strong," that's not a healthy estate — it's a lazy assessment, because nobody pays for five-out-of-five without an infinite budget. The useful output of a WAF review isn't a score. It's a sentence like: "this estate has traded Cost Optimization for Reliability in the payments path (three geo-redundant SQL replicas nobody has failed over to in eighteen months) and traded Operational Excellence for Cost Optimization everywhere else (no IaC, hand-clicked resources, so changes are cheap in compute dollars but expensive in tribal-knowledge risk)." That sentence is what a senior engineer produces in an assessment; a checklist is what a junior one produces.

**PaaS vs IaaS as an organizational choice.** The technical menu is covered in [L03](./L03-compute-menu-and-how-to-choose.md) — App Service, Functions, Container Apps, AKS, VMs. The judgment call sitting on top of that menu is: who, organizationally, is going to own the toil this resource generates for the next three years? PaaS (App Service, Azure SQL Database, Functions) means Microsoft owns patching, OS-level security, and most HA mechanics — you trade control for a smaller ops team and a faster path to compliance evidence (you can point at Microsoft's shared-responsibility documentation for the layers you don't touch). IaaS (VMs, SQL Server on VM) means you own everything below the app, which is right when you have genuine reasons — a legacy dependency that only runs on a specific OS build, a DBA team whose expertise is exactly SQL Server internals and who'd be wasted (and unhappy) managing a PaaS black box, or a compliance regime that requires you to attest to specific OS-level controls PaaS abstracts away. In a Wealth Management shop specifically, expect to find IaaS holdouts around anything touching a decades-old trading or custody system that was never designed to be cloud-native, sitting next to genuinely modern PaaS for the customer-facing web tier. That split is often correct. The judgment is verifying it's correct for a current reason, not a historical one nobody's re-examined since the original migration.

**Subscription and landing-zone topology.** A single subscription is not a security boundary by itself, but it is a hard boundary for a few things that matter: subscription-level quotas, some Azure Policy assignment scopes, and — practically — billing and blast radius. Small orgs start with one subscription and grow resource groups inside it. That works until two teams' NSGs, quotas, or RBAC assignments start colliding, at which point the organization backs into something that looks like a landing zone whether or not anyone called it that. The Cloud Adoption Framework's formal shape is one **platform landing zone** per Entra ID tenant (handling the shared concerns every workload needs: identity, connectivity, central logging, policy) plus multiple **application landing zones**, one or more per workload team, that consume the platform's shared services but own their own resources and, usually, their own subscription. When you inherit an estate, the diagnostic question is: does subscription topology map to *team and blast-radius boundaries*, or does it map to *history* — an accumulation of "we needed a new subscription because we hit a quota" events with no underlying design? The tell for the second case is subscriptions named after project codenames from three reorganizations ago, or a single subscription holding both a team's dev and prod resource groups distinguished only by a "-prod" suffix in the resource group name, with identical RBAC on both.

```mermaid
flowchart TB
    T["Entra ID Tenant<br/>(one directory)"] --> MG["Root Management Group"]
    MG --> PLZ["Platform Landing Zone<br/>identity · connectivity · management · policy"]
    MG --> ALZ1["App Landing Zone<br/>Team A subscription"]
    MG --> ALZ2["App Landing Zone<br/>Team B subscription"]
    PLZ -.shared services.-> ALZ1
    PLZ -.shared services.-> ALZ2
```
*One platform landing zone underpins many application landing zones — the shape most estates converge toward, planned or not.*

**Migration-engagement realities.** Migrations (on-prem-to-Azure or Azure-region-to-Azure-region) fail in three predictable places, and knowing the three in advance is most of the value a senior engineer adds to a migration project:

1. *The assessment gap.* Nobody has an accurate inventory of what's actually deployed, what it depends on, and what would break if it moved. The estate's own tags and naming (or lack of them) are frequently the only ground truth, and they're usually wrong in some corner. Time spent here is never wasted; time skipped here always resurfaces later, more expensively.
2. *The lift-and-shift gap.* Moving a poorly-architected system to Azure VMs (matching Azure SQL Managed Instance or SQL on VM to whatever the on-prem topology was) preserves the bad architecture at cloud prices. It's sometimes the *right* first move — you migrate fast to stop paying a data-center lease, then modernize incrementally from a position of already being in Azure — but it's a mistake when a team believes lift-and-shift *is* the modernization, and stops there.
3. *The cutover gap.* The actual failure mode on migration night is almost never compute. It's DNS TTLs that were left at a day, connection strings pointed at an IP instead of a name, a firewall rule on the new estate that nobody replicated from the old one, or a certificate that was pinned somewhere unexpected. The generic engineering truth "the hard part of a migration is the seams, not the middle" is doubly true in Azure because so much of the platform (Private DNS zones, Private Endpoints, App Service custom domains) is itself DNS-shaped.

**Being useful in week one.** You will not, and should not, propose an architecture change in week one. What you can credibly do: read the resource groups, tags, and RBAC assignments (all free, all read-only, all fast) and build the WAF one-pager described above; read the Azure bill by resource group and tag (see [L09](./L09-reliability-scale-and-cost.md)) because cost allocation is the most honest map of what the org actually cares about versus what it says it cares about; and ask the two questions that separate a deliberate tradeoff from an accidental one for every surprising thing you find — "was this a decision, and if so whose, and when" and "is there a ticket, doc, or person who remembers why." An estate where every surprising configuration traces back to a named decision is healthy even if the decisions were debatable. An estate where surprising configurations trace back to "no idea, it's been like that" is the one carrying hidden risk, regardless of how good it looks on paper.

## The workflow (copy this)

Read-only reconnaissance you can run against any subscription you're handed, in order:

```bash
# 1. Orient: what subscriptions/tenants do you even have access to
az account list --output table

# 2. Inventory every resource group and its tags — the fastest map of intent
az group list --query "[].{name:name, location:location, tags:tags}" --output table

# 3. Full resource inventory, grouped, so you can see density and blast radius
az resource list --output table

# 4. Who can do what, where — RBAC is the real org chart
az role assignment list --all --output table

# 5. Policy assignments — what governance actually exists vs. what's aspirational
az policy assignment list --output table

# 6. Cost by resource group over the last month — the most honest doc in the estate
az consumption usage list \
  --start-date $(date -u -d '30 days ago' +%Y-%m-%d) \
  --end-date $(date -u +%Y-%m-%d) \
  --output table
```

Then, per pillar, ask one grounding question and write down the evidence, not a guess:

- **Reliability** — is anything actually deployed across availability zones or region pairs, or does everything just live in one zone because that's the default? (Check with `az vm list --query "[].zones"` or the equivalent for App Service/SQL.)
- **Security** — are secrets in Key Vault with managed-identity access, or are there connection strings sitting in App Service configuration in plaintext? (`az webapp config appsettings list`)
- **Cost Optimization** — is anything reserved/committed, or is everything pay-as-you-go at list price with no one having ever looked at Cost Management recommendations?
- **Operational Excellence** — is there any IaC (Bicep/Terraform state, a resource group tagged from a pipeline) or is every resource hand-clicked with no deployment history?
- **Performance Efficiency** — is autoscale configured anywhere, or is every App Service plan permanently sized for its worst historical day?

## Produce the artifact

Build the actual one-page assessment. A minimal, honest template:

```markdown
# WAF Snapshot — <subscription name> — <date>

| Pillar                  | Score      | Evidence (one sentence)                                  |
|--------------------------|------------|-----------------------------------------------------------|
| Reliability              | Adequate   | Prod App Service is zone-redundant; SQL DB is not.        |
| Security                 | Poor       | Two app settings contain plaintext SQL passwords.         |
| Cost Optimization        | Poor       | No reservations; all compute is pay-as-you-go.             |
| Operational Excellence   | Adequate   | Bicep exists for networking; app resources are hand-built. |
| Performance Efficiency   | Strong     | Autoscale rules on the two highest-traffic App Services.   |

**Biggest live risk:** plaintext secrets in App Service config (Security).
**Biggest hidden cost:** no reservations on always-on compute (Cost Optimization).
**One decision worth revisiting:** SQL DB is not zone-redundant despite everything upstream of it being HA — the chain's actual availability is bounded by its weakest link.
```

The value of this artifact isn't the table — it's that you can hand it to whoever brought you onto the estate within your first day and it visibly demonstrates you understand tradeoffs, not just services.

## Pitfalls

- **Scoring every pillar "Strong" to be diplomatic.** A real estate always has a weak pillar; refusing to name it is refusing to do the job. The tell: an assessment with no "Poor" row anywhere.
- **Treating IaaS on the estate as a legacy mistake to eliminate.** Sometimes it's the correct current choice for a narrow, genuine reason. The tell that you're wrong to want to "modernize" it: nobody can name the specific compatibility requirement it satisfies, which usually means you haven't asked the right person yet, not that the requirement doesn't exist.
- **Proposing a target architecture before reading the bill.** The bill tells you what's actually running (as opposed to what the diagram says is running) and roughly how much load it carries. Skipping it means your proposal is guessing at scale.
- **Assuming subscription boundaries are security boundaries.** They constrain quotas and are a convenient RBAC/Policy scope, but resources inside a subscription can still reach each other over the network unless NSGs/Private Link say otherwise (see [L04](./L04-networking-and-private-connectivity.md)). Believing "it's a separate subscription so it's isolated" is a common and dangerous shortcut.
- **Treating a migration's compute move as the hard part.** The tell you're about to be surprised: nobody on the migration team can answer "what's our DNS TTL on the production CNAME" or "where does the connection string for the legacy system actually point" without looking it up live.
- **Confusing Cloud Adoption Framework with Well-Architected Framework.** CAF is the lifecycle you follow to *stand up* a new landing zone (Strategy → Plan → Ready → Adopt → Govern → Secure → Manage). WAF is the lens you apply to an *existing* workload or estate. Using CAF language ("which stage are we in?") to assess an estate that's been live for five years, or using WAF language ("what's our Reliability pillar?") to plan a greenfield tenant that doesn't exist yet, signals you're reaching for the wrong tool.

## Common misconception

> "The Well-Architected Framework tells you the right architecture."

It doesn't — it's a lens for making tradeoffs visible and explicit, not an answer key. Two estates can both score "Adequate" across all five pillars with completely different, equally defensible resource choices, because the right balance depends on what the business is actually optimizing for (a trading desk's Reliability requirement is not a marketing site's).

> "PaaS is always the modern/correct choice and IaaS is always legacy debt."

IaaS is sometimes the deliberate, current-day right call for a narrow, specific reason (compliance attestation requirements, a dependency that genuinely can't run any other way, staff expertise that would be wasted on a black-box PaaS). The mistake is defaulting to IaaS without a current reason, not using IaaS at all.

> "A resource group is a strong isolation boundary, like a VPC."

A Resource Group is a lifecycle and management container (things you'd delete together, tag together, apply RBAC to together) — it says nothing about network reachability on its own. Two resources in different resource groups, even different subscriptions, can talk to each other freely over the network unless something (NSGs, Private Link, firewall rules) explicitly stops them. Isolation is a networking and RBAC property, not a resource-hierarchy property.

## Check yourself

<details><summary>Why would a WAF assessment that scores every pillar "Strong" be a red flag rather than good news?</summary>
Because the five pillars actively trade off against each other (more redundancy costs more, tighter security adds latency and ops overhead, aggressive autoscale burns budget). An estate can't max all five without unlimited budget, so an all-Strong scorecard usually means the assessment wasn't rigorous, not that the estate is flawless.
</details>

<details><summary>What organizational question, not technical question, should actually drive a PaaS-vs-IaaS decision?</summary>
Who is going to own the operational toil this resource generates for the next few years — Microsoft (PaaS) or your own team (IaaS) — and is there a specific, current reason (compliance, legacy dependency, staff expertise) that justifies taking on that toil rather than defaulting to it out of habit.
</details>

<details><summary>What's the standard shape of a landing zone, and what's the tell that an estate backed into that shape by accident rather than design?</summary>
One platform landing zone (shared identity, connectivity, management, policy) supporting multiple application landing zones, typically one subscription per workload team. The tell it happened by accident: subscriptions named after old project codenames, or dev/prod separated only by a resource-group naming suffix with identical RBAC on both, rather than any deliberate boundary.
</details>

<details><summary>Name the three places migrations most commonly fail, in the order they tend to bite.</summary>
The assessment gap (no accurate inventory of what's really running and what depends on it), the lift-and-shift gap (moving a bad architecture faster instead of fixing it, or worse, believing the move itself was the fix), and the cutover gap (DNS TTLs, hardcoded connection strings, unreplicated firewall rules, pinned certificates — the seams, not the compute, break first).
</details>

<details><summary>Why is "read the bill" a legitimate first step in assessing an unfamiliar estate, rather than a finance-team task irrelevant to an architect?</summary>
Cost allocation by resource group and tag is the most honest record of what's actually running and how much load and priority the organization gives it — more honest than architecture diagrams or documentation, which drift from reality. It tells you where the real weight of the system sits before you've read a single line of code.
</details>

<details><summary>Why is a Resource Group boundary insufficient evidence that two workloads are network-isolated from each other?</summary>
A Resource Group is a management/lifecycle/tagging/RBAC container, not a network boundary. Resources in different resource groups (or even different subscriptions) can reach each other over the network by default unless NSGs, Private Link/Private Endpoints, or firewall rules explicitly restrict that path.
</details>

## Terms used

- Well-Architected Framework (five pillars) — see [../dictionary.md](../dictionary.md)
- Cloud Adoption Framework (CAF) — see [../dictionary.md](../dictionary.md)
- Landing zone (platform vs application) — see [../dictionary.md](../dictionary.md)
- Management group — see [../dictionary.md](../dictionary.md)
- Resource group — see [../dictionary.md](../dictionary.md)
- Azure Policy — see [../dictionary.md](../dictionary.md)
- Reserved capacity / savings plan — see [../dictionary.md](../dictionary.md)
- Private Endpoint / Private Link — see [../dictionary.md](../dictionary.md)

## Going deeper

- Previous rung, on the numbers behind Reliability and Cost specifically: [L09-reliability-scale-and-cost.md](./L09-reliability-scale-and-cost.md)
- Governance and Policy mechanics that back the Security-pillar and landing-zone conversation: [L08-security-and-governance.md](./L08-security-and-governance.md)
- The resource model and control-plane vocabulary this lesson assumes: [L01-resource-model-and-control-plane.md](./L01-resource-model-and-control-plane.md)
- Networking boundaries that make "resource group isn't isolation" concrete: [L04-networking-and-private-connectivity.md](./L04-networking-and-private-connectivity.md)
- For the equivalent judgment calls on the AWS side of Ben's head (Well-Architected Tool, Landing Zone Accelerator, Organizations) to translate what already transfers: [../../aws/_index.md](../../aws/_index.md)
- For applying this same tradeoff-naming discipline to a specific design pattern rather than a whole estate: [../../cloud-design-patterns/_index.md](../../cloud-design-patterns/_index.md)
- For the cost-allocation discipline underpinning "read the bill first": [../../cloud-cost-finops/_index.md](../../cloud-cost-finops/_index.md)
