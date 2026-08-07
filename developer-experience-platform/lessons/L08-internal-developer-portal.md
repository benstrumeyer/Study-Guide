# The internal developer portal
> A Backstage-shaped portal gives one front door to the service catalog, ownership, templates, and docs — the platform's UI.

**Tier:** 8/10 - The internal developer portal | **Lesson handle:** `internal-developer-portal`

## Intuition

Picture an engineer's third week at a mid-size company. They need to find out who owns the `billing-events` service, whether it's healthy right now, what its on-call rotation is, how to scaffold a new service like it, and where the runbook lives for the alert that just fired. None of that information is wrong or missing — it's just scattered. The catalog lives in a spreadsheet someone forgot to update. Ownership lives in a Slack channel topic. The scaffolding lives in a README three repos deep. The runbook lives in a wiki page that 404s half the time because someone moved it.

Every lesson before this one in this ladder built a real capability: self-service infra, service templates, CI/CD, docs. The internal developer portal is not a new capability. It's the thing that makes all the others *findable*. It's the front door. Without it, a platform can have excellent self-service provisioning, gorgeous templates, and airtight CI — and still feel broken to the average engineer, because none of it is discoverable from one place. The portal is where "we built a paved road" becomes "everyone can see the road, knows which lane they're in, and can get on it without asking anyone."

The canonical shape of this idea in the industry is Backstage, the open-source developer portal originated at Spotify and now under the CNCF. This lesson is deliberately "Backstage-shaped" rather than "install Backstage" — the pattern matters more than the product, and plenty of teams get most of the value from something far smaller.

## What's actually happening

A developer portal is fundamentally an aggregation and indexing layer sitting on top of everything else the platform already produces. It does not *create* new capability — it exposes existing capability through one consistent surface. Four building blocks recur across essentially every real-world portal:

**1. The software catalog.** A registry of every service, library, website, and data pipeline in the organization, each with a machine-readable descriptor (in Backstage this is a YAML file, `catalog-info.yaml`, checked into the repo it describes). The catalog answers "what exists?" and, critically, is populated by the same repos that produce the services — not maintained by hand in a separate tool that drifts out of date.

**2. Ownership metadata.** Every catalog entry has an owning team, and that team has a real identity (a group in your identity provider, a Slack channel, an on-call rotation) rather than a name typed into a text field. Ownership answers "who do I page, and who do I ask?" This is the single highest-leverage field in the whole system — a catalog with services but no reliable owners degrades into the same graveyard as the spreadsheet it replaced.

**3. Software templates.** The scaffolding lesson's templates, surfaced as a "Create" button in the portal instead of a CLI command or a copy-pasted repo. A developer picks "new Go microservice," fills in a short form, and gets a new repo, CI pipeline, and catalog entry in minutes — this is where the portal and the service-templates rung physically meet.

**4. Docs, plugins, and everything else.** TechDocs-style documentation rendered from markdown that lives next to the code (so it doesn't rot the way wiki pages do), plus whatever plugins expose signal the org cares about: CI status, deploy history, cost, security scan results, on-call state. The portal becomes the place engineers *default to opening* — which is the whole win condition.

Two architectural facts matter more than any feature list:

- **The catalog is federated, not centrally authored.** Each service's descriptor lives in that service's own repo and is discovered/ingested automatically (usually by scanning repos for a well-known file). This is what keeps a catalog of a thousand services from becoming a thousand-entry chore for one platform team. It also means catalog accuracy is a property of the ingestion pipeline, not of anyone's diligence.
- **The portal is a composition layer, not a source of truth.** CI status comes from the CI system. Deploy state comes from the deploy system. On-call comes from the paging tool. The portal's job is to pull these together into one view, not to become yet another system of record that can disagree with reality. When a portal tries to *own* data instead of *reflect* it, you get two ownership records that drift apart — which is worse than no portal at all.

> **Common misconception:** "We stood up Backstage, so we have a developer portal." Standing up the software is the easy 10%. The other 90% is getting every team to actually register their services with accurate owners, getting templates that people choose over copy-pasting an old repo, and getting docs that don't rot. An empty or stale Backstage instance is worse than no portal — it trains engineers that the portal lies, and they stop checking it, which is very hard to undo.

```mermaid
graph TD
    A[Service repo] -->|catalog-info.yaml| B[Catalog ingestion]
    B --> C[Software Catalog]
    D[CI system] -->|plugin| C
    E[Deploy / infra system] -->|plugin| C
    F[On-call / paging tool] -->|plugin| C
    G[Docs in repo] -->|TechDocs build| C
    H[Service templates] -->|Create flow| A
    C --> I[Developer Portal UI]
    H --> I
```
**One takeaway: the portal composes signal from systems that already own it — it doesn't replace any of them.**

## The workflow (copy this)

This is the sequence for standing up a portal that earns trust, not one that becomes another dead tool.

1. **Pick the smallest catalog that's still useful.** Don't try to onboard every service in the company on day one. Start with one org, or the top 20 highest-traffic services, or everything owned by teams that already asked for this. A small, accurate catalog beats a large, half-wrong one.
2. **Define the entity schema before you populate it.** At minimum: name, owner (a real team identity, not free text), type (service/library/website/pipeline), lifecycle (experimental/production/deprecated), and a link to the repo. Resist the urge to add fifteen custom fields before anyone has typed in the first five.
3. **Automate ingestion.** Wire catalog discovery to scan repos automatically (new repo with a descriptor file = new catalog entry, no manual registration step). Manual registration is the single most common cause of catalog rot — if adding a service to the catalog requires a human to remember to do it, some fraction of humans will forget, forever.
4. **Wire ownership to something that pages people.** Link each catalog entry's owner field to your actual on-call/paging system, not just a static team name. The payoff moment for a portal is "this service is alerting, who do I page" — if that resolves to a stale Slack handle, you've lost the trust you needed most.
5. **Connect the templates and docs rungs you already built.** The "Create" flow should invoke the same golden-path templates from the templates lesson. The docs tab should render the same docs-as-code from the docs lesson. The portal is not where you write these — it's where you expose them.
6. **Add one or two high-value plugins, not twenty.** CI status and deploy history are usually the highest-value first plugins because they answer "is this thing okay right now," the question people open the portal to answer most often. Resist plugin sprawl — every plugin is another surface that can go stale and erode trust.
7. **Make it the front door in practice, not just in theory.** Link to the portal from onboarding docs, from PR templates, from the alerting tool's runbook links, from the top of every service's README. A portal nobody's default tab isn't a portal, it's a museum exhibit.
8. **Instrument adoption and prune stale entries.** Track how many services have accurate owners, how many docs pages were touched in the last quarter, how many services are still "experimental" a year later. Treat catalog staleness as a bug to fix, not a fact of life — this loops back into the platform-as-a-product rung later in this ladder.

```mermaid
sequenceDiagram
    participant Eng as Engineer
    participant Portal as Developer Portal
    participant Cat as Catalog
    participant CI as CI/CD system
    participant Page as Paging system

    Eng->>Portal: Open service page for "billing-events"
    Portal->>Cat: Fetch entity metadata
    Cat-->>Portal: owner, repo, lifecycle, docs link
    Portal->>CI: Fetch latest build/deploy status
    CI-->>Portal: green, deployed 2h ago
    Portal->>Page: Fetch on-call owner
    Page-->>Portal: current on-call engineer
    Portal-->>Eng: One page — status, owner, docs, on-call
```
**One takeaway: every portal page is a live composition of other systems' data, fetched at view time, never hand-maintained.**

## Produce the artifact

Write a one-page **Portal Charter** for a hypothetical or real org. It should answer, briefly:

- **Scope for v1**: which services/teams are in the initial catalog, and why that boundary (not "everything").
- **Entity schema**: the exact fields every catalog entry must have (name, owner, lifecycle, etc.) and which are required vs optional.
- **Ingestion mechanism**: how a new service gets into the catalog without a human remembering to register it.
- **Ownership source of truth**: what system owner/on-call data is pulled from, and what happens when it's wrong.
- **First two plugins**: which two pieces of live signal (CI status, cost, deploy history, security scan, etc.) you'll surface first, and why those two before any others.
- **Adoption metric**: the one number you'll check monthly to know if the portal is becoming the default front door or turning into a museum (e.g., % of catalog entries with an owner updated in the last 90 days).

Keep it to one page. If you can't fit it on one page, your v1 scope is too big.

## Pitfalls

- **Building the catalog by hand.** A spreadsheet with extra steps. If entries require a human to type them in and keep them current, the catalog decays at the same rate the spreadsheet did — just with a nicer UI on top.
- **Ownership as free text.** "Owner: platform-team" typed into a field with no link to a real group is decoration, not data. It can't page anyone, can't be validated, and drifts the moment someone reorganizes.
- **Turning the portal into a second source of truth.** If deploy status is manually updated in the portal instead of pulled live from the deploy system, you now have two records that can disagree — and whichever one is wrong will be believed by someone at the worst possible moment.
- **Mandating adoption before the portal earns it.** Forcing every team to register on day one, before the catalog is accurate or the templates are good, burns the one shot at a good first impression. Adoption should follow from the portal being useful, the same paved-road-not-cage principle from earlier in this ladder.
- **Plugin sprawl.** Every plugin added is a promise that its data stays fresh. Ten half-working plugins are worse than two that always work — they teach engineers the portal can't be trusted for anything.
- **No pruning story.** Deprecated services, dead links, and abandoned "experimental" entries pile up forever if nothing ever removes them. A portal that only grows and never prunes becomes exactly the kind of stale directory it was built to replace.
- **Confusing "we deployed Backstage" with "we have a portal."** The software is a shell. The catalog data, the ownership accuracy, and the habit of opening it are the actual product, and none of those ship with the install.

## Terms used

- **Software catalog** — the registry of every service/library/pipeline in an org, with structured metadata per entry.
- **Catalog entity / entity descriptor** — the machine-readable record for one thing in the catalog (in Backstage, typically a `catalog-info.yaml` file checked into that thing's own repo).
- **Federated ownership** — each service's metadata is authored and kept current in that service's own repo, not centrally by a platform team.
- **TechDocs** — the Backstage pattern (and the general practice) of building rendered documentation from markdown that lives in the same repo as the code it describes, so docs and code can't silently drift apart.
- **Plugin** — a portal extension that pulls in live signal from an external system (CI, cost, security scanning, on-call) and surfaces it inside catalog pages.
- **Lifecycle field** — a catalog entity attribute (e.g., experimental/production/deprecated) that signals how much trust to place in a service, distinct from whether it merely exists.
- **Front door** — the informal name for "the one place engineers default to opening" when they need to find or check anything about a service; the portal's actual success criterion.

## Going deeper

- Backstage (CNCF project, originated at Spotify) is the reference implementation of this whole pattern — its documentation on the software catalog and entity model is worth reading even if you never deploy it, because the entity schema design questions it forces are the same ones any homegrown portal has to answer.
- *Team Topologies* (Skelton & Pais) frames the platform team's output as a "thinnest viable platform" consumed as a service by stream-aligned teams — the portal is the concrete UI of that service boundary, and the book's framing helps decide what belongs in the catalog versus what's a stream-aligned team's own concern.
- Look at how your organization's existing tools already half-solve this (a wiki, a spreadsheet, a Slack channel topic) before building anything — the gap between what exists and a real catalog is usually smaller than it looks, and understanding that gap tells you your actual v1 scope.

## Check yourself

1. Why is a catalog populated by hand-maintained entries worse, in the long run, than having no catalog at all?
2. What's the difference between the portal being a "composition layer" and being a "source of truth," and why does that distinction matter for trust?
3. A team wants to add fifteen custom fields to every catalog entity before onboarding a single service. What would you tell them, and why?
4. Why does federated ownership (descriptor files living in each service's own repo) scale better than a platform team centrally maintaining the catalog?
5. Name two things a portal needs to get right before mandating org-wide adoption, and explain what happens if adoption is mandated before they're right.

<details><summary>Answers</summary>

1. A hand-maintained catalog decays the same way the spreadsheet or wiki it replaced did — every entry requires a human to remember to add and update it, so accuracy degrades at the rate of forgetfulness. Worse, it *looks* authoritative because it lives in a nice tool, so people trust stale data more than they'd trust an obviously-out-of-date spreadsheet. Once engineers catch the portal lying, they stop checking it, and stop trusting it, and the whole point (one reliable front door) is lost — which is a worse outcome than never having built it, because the org also spent the effort and burned the credibility.
2. A composition layer pulls live data from the systems that actually own it (CI status from CI, on-call from the paging tool) and displays it, so it can never disagree with reality — it just reflects it. A source of truth is a place where data is authored and can be edited directly, which means it can drift out of sync with the real system it's describing. If the portal becomes a source of truth for something like deploy status, you now have two records of deploy status that can contradict each other, and no way to know which one to trust — exactly the kind of ambiguity the portal was built to eliminate.
3. Push back on scope before schema size. Fifteen required fields on day one guarantees low-quality data (people fill in placeholder junk to get past the form) or non-adoption (people skip it entirely). Start with the five or so fields that are actually load-bearing (name, owner, lifecycle, repo link, type), get those populated accurately across a small pilot set of services, and add fields later only when a specific field is proven necessary by something the portal needs to answer.
4. Federated ownership scales because the team that knows the service best (the team that owns it) is also the team best positioned to keep its descriptor accurate, and that descriptor lives right next to the code it describes, so it changes in the same PRs that change the service. A central platform team trying to hand-maintain metadata for every service in the org doesn't scale past a handful of teams, becomes a bottleneck, and is working from second-hand knowledge that goes stale the moment anything changes.
5. Two examples: (a) ownership data has to reliably resolve to a real, page-able team — if "who owns this" is wrong during an incident, the portal actively wastes time instead of saving it; (b) the "Create" template flow has to produce something people actually want to use instead of copy-pasting an old repo — if templates are worse than the copy-paste habit they're meant to replace, mandating the portal just forces people through a worse tool while resenting it. Mandating adoption before either is solid burns the org's one shot at a good first impression, and teams route around a mandated-but-broken tool exactly the way they route around a cage instead of a paved road.

</details>

## TL;DR

- A developer portal is an **aggregation layer**, not a new capability — it makes the catalog, ownership, templates, and docs the platform already produces *findable* from one front door.
- The **software catalog** is the core: every service with structured metadata, populated via **federated, automated ingestion** (descriptor files in each repo) rather than hand-maintained by a platform team.
- **Ownership must resolve to something real** — a pageable team, not free text — because "who do I ask/page" is the highest-value question the portal answers.
- The portal should be a **composition layer over systems of record** (CI, deploy, paging), never a second source of truth that can drift from reality.
- **Templates** and **docs** from earlier rungs surface through the portal's "Create" flow and docs tab — the portal doesn't author them, it exposes them.
- Start with a **small, accurate catalog** and a **minimal entity schema**; expand scope only once accuracy and adoption are proven.
- **Plugin sprawl and stale entries** erode trust faster than a missing plugin ever will — fewer, reliable signals beat many unreliable ones.
- Adoption must be **earned before it's mandated** — a portal engineers route around is worse than no portal, and this sets up the platform-as-a-product rung later in this ladder.
- Deploying Backstage (or any portal software) is 10% of the work; accurate ownership data and a genuine "default tab" habit are the other 90%.
