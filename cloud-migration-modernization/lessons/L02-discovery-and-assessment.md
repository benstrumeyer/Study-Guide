# Discovery and assessment — you cannot migrate what you cannot see

> Before you can choose a strategy for an application, you have to prove it exists, prove what it talks to, and prove who would notice if it disappeared.

**Tier:** Novice
**Lesson handle:** L02-discovery-and-assessment

## TL;DR

- Discovery is not "run a scanning tool and get a spreadsheet." It's building an inventory that answers three questions per app: what is it, what does it depend on, and who cares if it breaks.
- The Azure Migrate appliance is the current, unified discovery mechanism — it replaced the standalone Movere product (retired March 1, 2024) — and supports agentless discovery for VMware/Hyper-V and agent-based discovery for physical servers and other clouds (AWS, GCP).
- Assessment gives you readiness (will this even run in Azure), right-sizing (based on real performance history, not the label on the VM), and a cost projection — three different outputs, easy to conflate.
- Network-flow-based dependency mapping shows you a connection exists. It cannot tell you what the connection means. A port-1433 line to a SQL Server could be the application's primary database or a linked server touched twice a year at month-end — the tool draws the same line either way.
- The integrations that actually cause incidents are the ones no discovery tool sees well: scheduled tasks, file drops on shares, linked servers, hard-coded IPs, SSIS packages, and service accounts whose original owner left the company two reorgs ago.
- Every app needs two independent scores — business criticality and technical fitness — because either one alone gives you a wrong answer. A business-critical app with terrible technical fitness and a throwaway app with great technical fitness both look like "medium priority" if you only track one axis.
- Tooling is the floor, not the ceiling. It tells you what's there. It never tells you why it's there, or who will be furious if you turn it off. That part is interviews.
- This lesson feeds directly into L03 (the 6 R's) — you cannot make a rehost/replatform/refactor/retire decision on an application you haven't actually characterized.

## Intuition

Picture being handed the keys to a building you've never entered, with an assignment to move everyone inside it to a new building across town, on a deadline someone else picked. You don't get a floor plan. What you get is a list of room numbers from the property manager's badge-access system.

You could start knocking down walls based on the badge log. Room 214 shows heavy foot traffic during business hours — clearly important, move it early. Room 311 shows a single badge-in on the last Friday of every month — looks abandoned, deprioritize it. Except room 311 is where the controller closes the books, and that "occasional" access is the only access it ever needed. Meanwhile room 214 is the break room.

The badge log is real data. It is also not the floor plan, not the org chart, and not the fire-evacuation plan. It tells you traffic. It does not tell you purpose, ownership, or consequence.

Application discovery in a migration is the same instrument with the same blind spot. A network-flow scanner sees traffic — bytes crossing a port between two IPs — with the same fidelity a badge reader sees foot traffic. It cannot see purpose. Purpose lives in a person's head, in a runbook nobody updated since 2019, or nowhere at all because the person who knew retired. Your job in this lesson's rung of the ladder is to build the floor plan: run the instrument, get the traffic data, and then go interview the building's actual occupants until the traffic data and the truth converge — or until you've documented exactly where they don't.

## What's actually happening

### The Azure Migrate appliance, current shape

Azure Migrate is the umbrella hub in the Azure portal for discovery, assessment, and migration — that hasn't changed. What has changed is what used to sit next to it. Movere, a separate discovery and analytics acquisition Microsoft folded in years ago, was retired March 1, 2024. If you see Movere referenced in older material, treat it as dead; its capability lives inside the Azure Migrate appliance now, not as a separate product you'd install.

The appliance is a VM (or set of VMs) you deploy into the source environment — on-prem datacenter, another cloud, doesn't matter — that talks outward to the servers being assessed and phones home to the Azure Migrate project. Two discovery modes, and picking the wrong one for your environment is a classic first-week mistake:

- **Agentless discovery**, for VMware and Hyper-V. The appliance talks to vCenter or the Hyper-V hosts directly, pulls inventory and performance metadata without installing anything on the guest VMs. Fast to stand up, low blast radius (you're not touching production guests), but it depends on hypervisor-level visibility — if a workload has been P2V'd oddly, or lives on infrastructure the appliance can't reach, you get gaps.
- **Agent-based discovery**, for physical servers, VMs on other hypervisors, and workloads sitting in AWS or GCP that you want folded into the same assessment. Requires installing a lightweight agent on each machine. More setup per box, but it's the only path when there's no cooperative hypervisor layer underneath.

You commonly run both in the same engagement: agentless against the VMware farm that's 80% of the estate, agent-based against the physical SQL Server clusters nobody virtualized because "performance" (verify that reasoning before you believe it — sometimes it's true, sometimes it's inertia).

Two capabilities worth knowing exist, both because they're new enough that older training material and older colleagues won't mention them, and both currently narrower than the core VM discovery:

- **Azure Files assessments** — SMB and NFS file-share discovery and migration planning, useful when the estate includes file servers, not just application VMs. Wealth management shops accumulate these: shared drives full of PDFs, statements, scanned signature cards, that nobody catalogued because "it's just files."
- **SAP system discovery** — import-based, currently in public preview, for pulling SAP inventory into the same assessment picture. Narrow relevance unless the estate includes SAP, but worth knowing it exists rather than assuming SAP requires an entirely separate discovery exercise from scratch.

### Assessment: readiness, right-sizing, cost — three different questions

Once discovery has populated the inventory, "assessment" is actually three distinct outputs people tend to run together in conversation:

1. **Azure readiness** — will this VM, as configured, actually run as an Azure VM or as a target PaaS service? This catches things like unsupported OS versions, disk configurations Azure doesn't support as-is, or a boot configuration that won't lift cleanly.
2. **Right-sizing** — and this is where the appliance earns its keep over a guess. Azure Migrate builds its VM-size recommendation from actual collected performance history (CPU, memory, disk IOPS, network throughput over a real observation window), not from the label on the box. The on-prem VM sized for a Black Friday-style peak eight years ago that never recurred gets right-sized to what it actually uses, not what its spec sheet claims it needs. This is one of the few places early in a migration where you can show a sponsor a concrete number ("this tier of VM, this monthly cost") instead of a vibe.
3. **Cost projection** — an estimate built from the right-sized target and current Azure pricing, useful for portfolio-level budgeting and utterly useless as a promise. Treat every number that comes out of this as a planning input for the business case, not a commitment — pricing and licensing shift, and this guide keeps that discussion qualitative on purpose (see the companion guides on cost).

Keep those three straight in your own head even when a sponsor conflates them. "Is it ready" and "what size" and "what will it cost" are three different reports answering three different worries, and a sponsor who only hears "the assessment says $4,200/month" hasn't heard the readiness caveats that number is standing on.

### Dependency mapping and its blind spot

Azure Migrate's dependency visualization draws its map from observed network flows — which server talked to which other server, on which port, how often. This is genuinely useful and genuinely incomplete, and the incompleteness is structural, not a bug you can configure away.

A flow map shows you: `AppServer01 → SqlServer04:1433`, observed daily. It cannot tell you whether that connection is the application's primary read/write path, or a linked server query that fires once, at 11:58 PM on the last business day of the month, to pull a number into a compliance report nobody in engineering has ever opened. Both connections look identical in the flow data: same port, same protocol shape. The frequency differs, and if your observation window happens to straddle a month-end, you'll catch it — if it doesn't, you won't, and the map will simply be silent about a dependency that will break the migration cutover.

This is the single most common way a "clean" discovery turns into a 2 AM incident: the flow map was accurate for everything it saw, and it never saw the thing that mattered because the thing that mattered doesn't run on a schedule discovery bothered to observe.

### The integrations that actually bite

In practice, on real engagements, the dependencies that cause pain cluster into a short, recognizable list — and every one of them is invisible or near-invisible to network-flow discovery:

- **Scheduled tasks** — Windows Task Scheduler jobs, cron-equivalents, SQL Agent jobs, sitting on a box with no entry in any architecture diagram, running a script that moves money, closes a batch, or triggers a downstream system. Nothing about a scheduled task shows up as a "dependency" until it fires.
- **File drops on shares** — Application A writes a CSV to a UNC path; Application B, on a timer, polls that path and picks it up. No network connection between A and B exists in any meaningful sense the flow tool tracks — the coupling is a filesystem, and it is invisible to anything watching sockets.
- **Linked servers** — SQL Server's cross-server query feature. A database on Server X can query tables on Server Y as if they were local. This shows up in flow data as an ordinary SQL connection with no indication that it's structural, no indication of which stored procedures depend on it, and often no indication in the source app's own code, because the linked-server reference is buried in a stored procedure nobody reads.
- **Hard-coded IPs** — connection strings, config files, and scripts that reference `10.4.12.83` instead of a hostname. These survive server renames, survive documentation updates, and turn a routine "swap the database server" step into a grep-the-entire-codebase exercise you discover you need at the worst possible moment.
- **SSIS packages** — SQL Server Integration Services ETL jobs that move data between systems on schedules, frequently authored years ago by someone no longer at the company, frequently touching more source and destination systems than the package's name suggests.
- **Service accounts whose owner left** — a domain account with a name like `svc_reporting` that three applications authenticate as, that nobody currently employed can explain the full blast radius of resetting, disabling, or rotating.

None of these show up cleanly as "the tool found a dependency." They show up as the thing that breaks in week six, and the tell is almost always the same shape: something that ran fine for years suddenly can't find a file, can't reach a server, or can't authenticate, and the person who'd know why isn't in the room anymore.

### Two axes, not one: business criticality and technical fitness

Once you have an inventory and a dependency picture, the temptation is to sort applications into a single priority list. Resist it — you need two independent scores, because collapsing them into one produces the wrong ranking for the two categories that matter most.

**Business criticality**: how much does the organization care if this breaks, and how fast? Ask: revenue impact, regulatory exposure, customer-facing visibility, number of people who'd escalate within the hour if it went down. A trade-settlement system and an internal expense-report tool sit at opposite ends of this axis even if their servers look identical in a CMDB.

**Technical fitness**: how healthy is the thing, independent of who cares about it? Ask: is the platform end-of-support, is the codebase understood by anyone currently employed, does it have tests, does it have a known architecture, is it coupled to a dozen other systems or basically self-contained. A well-architected app on a supported platform has high technical fitness even if almost nobody uses it; a business-critical app running on an unsupported OS with no one left who understands it has terrible technical fitness despite mattering enormously.

The reason you need both, simultaneously, before touching the 6 R's (L03): a single "priority" score hides exactly the two combinations that most determine strategy.

- **High criticality + low fitness** is your highest-risk, highest-attention application. It's also usually the one furthest along in "we've been meaning to deal with this" avoidance, precisely because it's scary. This is where refactor-or-replatform conversations belong, and where a rehost-and-hope approach fails hardest.
- **Low criticality + high fitness** might be a legitimate Retire or Retain candidate, and if you only tracked one score you'd never surface that this app is cheap to leave alone, or cheap to kill outright — both genuinely useful outcomes that a single blended "priority" number obscures.

Score both axes independently, plot every app on a 2x2, and only then start reasoning about strategy per quadrant. This is the artifact for this lesson.

### Interviews as the ceiling; tooling as the floor

Everything above — the appliance, the flow maps, the two-axis scoring — is the floor. It's mechanical, it's repeatable, and it's honest about only ever telling you what it directly observed. None of it will tell you that the "legacy reporting app" nobody's opened in the flow logs is actually opened once a year by an external auditor who will escalate to the CFO if it's gone. None of it will tell you that the service account behind that dusty SSIS package belongs to someone who left eighteen months ago and that the package has been quietly failing and silently retrying for the last six of those months.

That information lives in people, and getting it requires actual interviews — with the app owner if one still exists, with the DBA who's been there longest, with whoever handles the help desk tickets when something in this app's orbit breaks. The interview isn't a formality to check a box before the "real" assessment; it's where the tooling's floor gets raised toward an actual ceiling of understanding. Treat every interview finding as a correction to the tool's inventory, not a footnote next to it — update the dependency map, don't just note the conversation happened.

## The workflow (copy this)

1. **Scope the assessment project.** Stand up an Azure Migrate project in the target subscription. Decide the environment boundary up front (this datacenter, this business unit, this application family) — scope creep during discovery is real and it stalls the whole engagement.
2. **Deploy the appliance.** One or more Azure Migrate appliance VMs in the source environment, with network reachability to what you're discovering. Confirm outbound connectivity to Azure before you assume discovery is running — a firewalled appliance silently produces an empty inventory, not an error you notice immediately.
3. **Choose discovery mode per source.** Agentless against VMware/Hyper-V where the hypervisor gives you visibility; agent-based for physical boxes and any AWS/GCP workloads in scope. Don't default to one mode for the whole estate without checking which servers actually need the other.
4. **Let performance data accumulate over a real window** before you trust right-sizing output — a snapshot of one Tuesday afternoon is not representative of month-end batch load, quarter-end reporting spikes, or the annual close. The longer the collection window, the more the right-sizing reflects reality rather than a moment.
5. **Run the readiness and cost assessments** and separate the three outputs in your own notes and in what you present: what's Azure-ready as-is, what needs right-sizing based on real usage, what the rough cost projection is. Don't hand a sponsor one number that quietly blends all three.
6. **Pull the dependency/flow map** and treat it as a first draft, not a finished picture. Cross-reference it against every scheduled task list, every SSIS catalog, every linked-server inventory (`sys.servers` on each SQL instance), every file share, and every service account's group membership you can pull directly from the source systems — these live outside network-flow visibility entirely.
7. **Interview the owners.** For every application above a criticality threshold you set, and for every dependency the flow map found but couldn't explain, talk to a human. Ask specifically about monthly/quarterly/annual jobs — the discovery window almost never covers a full year, so anything on a longer cadence has to be asked about, not observed.
8. **Score every application on both axes** — business criticality and technical fitness — independently, and plot the portfolio on a 2x2.
9. **Produce the inventory artifact** (below) and get it reviewed by someone who's been at the company longer than the migration project has existed. They will correct entries. That's the process working, not a failure of step 1-8.

```mermaid
flowchart TD
    A[Deploy Azure Migrate appliance] --> B{Discovery mode}
    B -->|VMware / Hyper-V| C[Agentless discovery]
    B -->|Physical, AWS, GCP| D[Agent-based discovery]
    C --> E[Inventory + performance history]
    D --> E
    E --> F[Readiness / right-size / cost assessment]
    E --> G[Network-flow dependency map]
    G --> H[Cross-reference: scheduled tasks, linked servers,\nfile shares, SSIS, service accounts]
    H --> I[Human interviews: owners, DBAs, help desk]
    F --> J[Score: business criticality]
    I --> J
    I --> K[Score: technical fitness]
    J --> L[2x2 portfolio plot]
    K --> L
    L --> M[Feeds L03: the 6 R's decision]
```
*Discovery and assessment pipeline — tooling builds the floor, interviews raise it to a ceiling, both axes feed the 6 R's.*

## Produce the artifact

Build an **application inventory sheet** — one row per application, not per server (a single application is often several servers; a single server sometimes hosts several unrelated applications, which is its own discovery finding worth flagging). Minimum columns:

| Column | What goes here | Source |
|---|---|---|
| Application name | The name people actually use for it, not the CMDB ID | Interview |
| Servers/VMs | Every host involved, roles noted (web, app, db, batch) | Azure Migrate inventory |
| Business owner | A named person, not a department | Interview |
| Business criticality (1-5) | Revenue/regulatory/customer impact if down | Interview + judgment |
| Technical fitness (1-5) | Platform support status, code health, team familiarity | Discovery + code review + interview |
| OS / platform / EOL date | Current support status | Discovery |
| Right-sized target | From performance-history-based assessment | Azure Migrate assessment |
| Known network dependencies | From the flow map | Azure Migrate dependency mapping |
| Off-flow-map dependencies | Scheduled tasks, linked servers, file shares, SSIS, service accounts | Manual cross-reference + interview |
| Cadence risks | Monthly/quarterly/annual jobs discovery's window wouldn't catch | Interview, explicitly asked |
| Open questions | What you still don't know, and who might know it | Ongoing |

The "open questions" column is not optional filler — an inventory that claims full confidence on every row is the tell that interviews were skipped. A field-manual inventory has gaps marked as gaps, not silently filled with assumptions.

Once every row has both scores, plot the 2x2 (criticality × fitness) as a companion artifact. That plot, not the raw spreadsheet, is what you bring into the 6 R's conversation in L03 — it's the thing a sponsor can look at for ten seconds and understand where the risk concentrates.

## Pitfalls

- **Trusting the flow map as complete.** The tell: a migration wave goes smoothly for weeks, then a batch job that only runs on the 15th, or at quarter-end, fails because a dependency the flow map never saw got severed. The fix isn't a better tool — it's explicitly asking, in every interview, "what runs on this monthly, quarterly, or annually that wouldn't have shown up in a few weeks of network traffic?"
- **Treating right-sizing as a one-time number.** The tell: right-sizing was based on a performance window that happened to be a quiet month, and the target VM falls over the first time month-end batch processing hits it in production. Collect over a window long enough to include the cadence risks you're tracking.
- **Collapsing criticality and fitness into one priority score.** The tell: the highest-risk applications (high criticality, low fitness) get the same treatment as merely-popular ones, and the cheap Retire/Retain candidates never surface because they look "medium priority" instead of "actually done, ship it."
- **Skipping interviews because the tooling output looks thorough.** The tell: the inventory has no "open questions" column, or that column is empty everywhere. A completed-looking spreadsheet is not the same as a completed discovery — it's often the sign discovery stopped one step too early.
- **Not asking who owns a service account.** The tell: a migration cutover step involves rotating or reissuing a credential, and three unrelated applications go down because they were all quietly authenticating as the same forgotten service account. Ask about service-account ownership explicitly; it will not surface on its own.
- **Confusing "discovered" with "understood."** The tell: an app shows up cleanly in the inventory with servers, dependencies, and a right-sized target, and everyone treats it as ready for a 6 R's decision — but nobody's actually looked at what the application does, who uses it, or why. Discovery inventories machines. Assessment scores health. Neither one is the same as knowing the business.
- **Assuming one server equals one application, or vice versa.** The tell: a "simple" rehost turns out to involve untangling three unrelated applications sharing a box, or one application turns out to be spread across a dozen VMs nobody had connected. Verify the application-to-server mapping explicitly; don't inherit whatever grouping the CMDB happened to have.

## Common misconception

> "The Azure Migrate appliance gives us a complete dependency map — if it's not in the flow data, it's not a dependency."

Network-flow discovery only sees what crosses a monitored socket during the observation window. It cannot see filesystem-based coupling (file drops on shares), it cannot distinguish a structural linked-server dependency from routine SQL traffic, it cannot see a scheduled task that hasn't fired yet, and it cannot see anything on a cadence longer than the collection window. A "complete" flow map is complete only for what it observed — treat every flow map as a first draft that interviews and manual cross-referencing (scheduled tasks, linked servers, SSIS catalogs, file shares, service accounts) are required to close out.

> "Technical fitness and business criticality are basically the same thing — important apps get more engineering attention, so they end up healthier."

They're independent in practice, often inversely correlated. The most business-critical apps are frequently the ones nobody has dared touch, running on unsupported platforms, understood by nobody currently employed — precisely because their criticality made every past attempt to modernize them feel too risky to start. Score both axes separately or you will misjudge exactly the applications that matter most.

## Check yourself

<details><summary>Why did Movere's retirement (March 1, 2024) matter to how you'd describe current Azure discovery tooling?</summary>
Movere was a separate discovery/analytics product Microsoft had acquired; it's retired now, and its capability has been folded into the Azure Migrate appliance itself rather than existing as a standalone tool. Describing Movere as a current option, or as a separate step from the Azure Migrate appliance, is describing a dead product.
</details>

<details><summary>You're discovering a mixed estate: a VMware farm, a handful of physical SQL Server boxes, and some workloads still running in AWS. Which discovery mode applies to each, and why?</summary>
VMware farm: agentless discovery, since the appliance can pull inventory and performance data directly from vCenter without touching the guest VMs. Physical SQL Server boxes and the AWS workloads: agent-based discovery, since there's no cooperative hypervisor layer to query — an agent has to be installed on each machine directly.
</details>

<details><summary>A dependency flow map shows a daily connection from AppServer01 to SqlServer04 on port 1433. What does this tell you, and what does it not tell you?</summary>
It tells you a SQL Server connection exists and roughly how often it's used. It does not tell you whether that connection is the application's primary data path or something narrower and easy to miss the importance of, like a linked-server query fired only during a specific business process. Frequency and protocol shape alone can't distinguish "this is core to the app" from "this fires rarely for a narrow purpose" — that distinction requires asking a person.
</details>

<details><summary>Why do you need business criticality and technical fitness as two separate scores rather than one blended priority score?</summary>
Because the two most decision-relevant combinations — high criticality with low fitness (your highest-risk apps, candidates for serious refactor/replatform attention) and low criticality with high fitness (candidates for Retire or Retain, genuinely low-effort good outcomes) — both get hidden by a single blended score that averages them into "medium priority." You need the 2x2, not the average.
</details>

<details><summary>Name three dependency types that a network-flow-based discovery tool is structurally unlikely to surface, and why each is invisible to it.</summary>
Any three of: scheduled tasks (invisible until they fire, and may run on a cadence outside the observation window); file drops on shares (the coupling is filesystem-based, not a socket connection); SQL linked servers (show up as ordinary SQL traffic with no marker that they're structurally load-bearing); hard-coded IPs in config/scripts (not a "dependency" the flow tool categorizes at all, just an address); SSIS packages (scheduled ETL jobs, same blind spot as scheduled tasks); service accounts whose owner left (an identity/ownership gap, not a network-traffic pattern at all).
</details>

<details><summary>Why is "the inventory has no open questions left" a warning sign rather than a sign of a thorough discovery?</summary>
Because a real discovery — especially one that includes interviews probing for off-flow-map dependencies and long-cadence jobs — almost always surfaces things you don't yet fully understand (an unexplained service account, a job whose full downstream impact nobody could confirm, an app owner who's unsure themselves). An inventory with zero open questions more often means interviews were skipped or discovery stopped early than that everything was genuinely resolved.
</details>

## Terms used

- Azure Migrate appliance — see [../dictionary.md](../dictionary.md)
- Agentless discovery / agent-based discovery — see [../dictionary.md](../dictionary.md)
- Right-sizing — see [../dictionary.md](../dictionary.md)
- Dependency/network-flow mapping — see [../dictionary.md](../dictionary.md)
- Linked server — see [../dictionary.md](../dictionary.md)
- SSIS (SQL Server Integration Services) — see [../dictionary.md](../dictionary.md)
- Business criticality / technical fitness — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L01-why-migrate-what-goes-wrong.md](./L01-why-migrate-what-goes-wrong.md) — the organizational pressures that determine why discovery is happening at all, and why the deadline was probably set before it started.
- [L03-six-rs-real-decision.md](./L03-six-rs-real-decision.md) — what you do with the inventory and the 2x2 you just built: choosing a strategy per application, not per portfolio.
- [../../reading-codebases/_index.md](../../reading-codebases/_index.md) — companion guide for the technical-fitness half of the scoring: how to actually assess code health on an app nobody currently on the team wrote.
