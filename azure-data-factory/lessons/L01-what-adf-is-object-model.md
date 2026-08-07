# What ADF Actually Is, and Its Object Model

> Azure Data Factory doesn't transform your data — it's the thing that tells other systems when and how to move and transform it.

**Tier:** Beginner
**Lesson handle:** Given a plain-English requirement ("copy last night's trades from the on-prem SQL Server into a staging table in Azure SQL, then run a stored procedure"), name which of the six ADF objects you'd create, in what order, and why each one exists — without reaching for a tutorial.

## TL;DR

- ADF is an **orchestrator**, not a compute engine. It has almost no processing muscle of its own — it schedules, sequences, and dispatches work to other systems (SQL Server, Spark clusters, Azure Functions, stored procedures) and moves bytes between stores.
- Six objects, and they nest in one direction only: **factory** → **pipeline** → **activity**, with activities referencing **datasets**, datasets pointing at **linked services**, and everything that actually executes riding on an **integration runtime**.
- **Linked service = the address. Dataset = the specific thing at that address.** One linked service to a SQL Server can back dozens of datasets, one per table or query.
- Activities fall into three documented classes: **data movement** (Copy), **data transformation** (Data Flow, stored procedure, Databricks/Synapse notebook, Azure Function), and **control** (ForEach, If Condition, Lookup, Execute Pipeline, etc.).
- The portal's drag-and-drop designer is a UI over JSON. Every pipeline, dataset, linked service, and trigger is a JSON document underneath, whether you ever open a JSON editor or not.
- Once a factory is Git-connected, that JSON in your repo — not whatever's rendered in the portal at the moment — is the artifact a reviewer actually reviews and a rollback actually restores.
- A factory is a single Azure resource. That convenience (one thing to find in the portal) becomes a real constraint later: the factory is also the unit you deploy, which means everyone's unpublished work ships together. Filed here for now; it's the spine of Rung 8.
- This guide assumes you already know what ETL/ELT is and why staging and dimensional modeling exist — that theory lives in [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md). This guide is the enterprise Microsoft toolbox that implements those ideas against on-prem SQL Server, inherited SSIS, and a regulated batch calendar.

## Intuition

Think of ADF as a **dispatch office at a shipping company**, not the trucks and warehouses themselves.

The dispatch office doesn't own a warehouse (it doesn't store or transform your data at rest). It doesn't drive the trucks (it doesn't run your business logic). What it has is a phone bank, a set of standing agreements with carriers, and a clipboard of instructions: *pick up crate X from Warehouse A, drive it to Warehouse B, and while you're there, have the loading crew there repack it into pallets.*

- A **linked service** is a carrier's phone number and account number — "here is how you reach Warehouse A, and here are the credentials that let you in the gate."
- A **dataset** is the specific crate at that address — "the pallet of size-10 boots sitting in Bay 12," not the warehouse in general.
- An **activity** is one line item on the dispatch instructions — "pick this up," "run it through the repack line," "if the manifest says fragile, route through the careful-handlers lane instead."
- A **pipeline** is the whole dispatch ticket for one job — the ordered list of activities that together accomplish something a person actually asked for ("get last night's shipments reconciled and on the shelf by 6am").
- The **integration runtime** is the truck and driver — the actual compute that shows up, executes the pickup, and (if the warehouse is behind a locked gate on private property) is specifically authorized and equipped to get past that gate.
- The **factory** is the dispatch office itself — the one Azure resource that holds all of this: every carrier's phone number, every crate description, every dispatch ticket, every truck registration.

Nobody at the dispatch office loads a single box by hand. If a pallet genuinely needs repacking mid-route, dispatch calls in the warehouse's own repack crew (a stored procedure, a Spark cluster, an Azure Function) — dispatch just makes sure it happens in the right order and reports back whether it worked. That's the whole mental model. Everything else in this guide is detail on top of it.

## What's actually happening

### The six objects, precisely

**1. Factory.** The top-level Azure resource — the thing you create with `az datafactory` or in the portal, the thing that shows a resource ID, the thing billing and RBAC attach to. Every pipeline, dataset, linked service, trigger, and integration runtime you build lives inside exactly one factory. There is no cross-factory sharing of these objects — a dataset in Factory A cannot be referenced by a pipeline in Factory B. That single-resource boundary is worth remembering the first time you see it; it resurfaces hard in [L08](./L08-cicd-and-environments.md) when it becomes the unit CI/CD deploys as a whole.

**2. Pipeline.** A named, logical grouping of activities that together perform one unit of work — "load the daily positions file," "refresh the customer dimension." A pipeline is a container and a sequencer. It can accept parameters (see [L04](./L04-control-flow-metadata-driven.md)), and it can call other pipelines via an Execute Pipeline activity. Pipelines are the unit you'd point to on a whiteboard and call "a job."

**3. Activity.** A single step inside a pipeline. Microsoft's docs still group activities into three classes, and it's worth keeping the distinction crisp because it maps directly to "what kind of thing am I asking ADF to do":

- **Data movement** — principally the Copy activity: read from a source, write to a sink. This is the workhorse; [L03](./L03-copy-activity.md) is entirely about it.
- **Data transformation** — activities that change the shape or content of data: a Mapping Data Flow activity, a Stored Procedure activity, a Databricks or Synapse notebook activity, an Azure Function activity. Note the pattern: several of these don't transform anything themselves — they invoke a system that does, and ADF's job is to launch it, hand it parameters, and wait for a result.
- **Control activities** — the ones that make a pipeline a program instead of a fixed list: Lookup, ForEach, If Condition, Switch, Until, Execute Pipeline, Wait, Web, Webhook. Full treatment in [L04](./L04-control-flow-metadata-driven.md).

**4. Dataset.** A named, reusable pointer to a specific piece of data — a table, a query result, a folder of files, a single file. A dataset always references exactly one linked service and adds the specifics on top: which table, which container and path, which file format, sometimes a schema. Datasets are what activities actually read from and write to.

**5. Linked service.** Connection information to an external resource — a database, a storage account, a SaaS API, a compute service. Structurally it's the thing that holds (or references, via Key Vault) a connection string, an account key, a service principal, or a managed-identity reference, plus enough metadata to know what kind of system is on the other end. One linked service to "the on-prem SQL Server" can be the address for a hundred different datasets, one per table you care about.

**6. Integration runtime (IR).** The compute infrastructure that actually executes data movement, dispatches transformation activities to their target compute, and runs Data Flow executions. This is the one object that doesn't show up in a pipeline diagram the way the others do — you don't drag an IR onto a canvas — but every linked service is configured to use one, and every activity runs on whichever IR its linked service points at. There are three current types (Azure IR, self-hosted IR, Azure-SSIS IR); the full comparison and the self-hosted IR's on-prem story is [L02](./L02-integration-runtimes.md). For this lesson, the fact to hold onto is simpler: **nothing in ADF executes without an IR underneath it.** A pipeline with no reachable IR just fails to start.

### The nesting, and the one relationship worth memorizing

```mermaid
flowchart TD
    F["Factory (Azure resource)"] --> P["Pipeline"]
    P --> A["Activity"]
    A -->|reads/writes| D["Dataset"]
    D -->|points at| LS["Linked Service"]
    LS -->|reached via| IR["Integration Runtime"]
    A -->|executes on| IR
```
*The factory contains everything; activities are the only object that touches both data (via datasets) and compute (via the IR).*

The relationship that trips people up first: **a linked service is not a dataset.** A linked service says "here is how to get into this SQL Server" — server name, auth. A dataset says "here is the `dbo.Positions` table, specifically, inside that server." You configure the connection once and then create as many datasets against it as you have tables, files, or queries you need to touch. If you find yourself creating a new linked service for every table, you've mixed the two concepts up — that's a real, common early mistake, and it makes environment promotion (dev → test → prod) much messier than it needs to be, because now server names are duplicated across dozens of objects instead of parameterized once. [L08](./L08-cicd-and-environments.md) covers parameterizing this properly for real deployments.

### The portal designer is a JSON editor with a nice paint job

Every object you build by dragging boxes and filling in text fields in the ADF portal is, underneath, a JSON document. A pipeline is JSON with an `activities` array. A dataset is JSON with a `type`, a `linkedServiceName` reference, and type-specific properties. A linked service is JSON holding connection properties (with secrets ideally routed through a Key Vault reference rather than sitting in plaintext — see [../../secrets-management/_index.md](../../secrets-management/_index.md)). You can view and hand-edit this JSON directly in the portal's "code" view for almost every object, and experienced ADF developers do this constantly — it's often faster to fix a typo'd expression in the JSON than to click through five property panes to find the field again.

This matters for a reason beyond convenience. **Once a factory is connected to Git** — a collaboration branch plus feature branches, covered fully in [L08](./L08-cicd-and-environments.md) — what lives in your repository is this same JSON, one file per object, organized into folders (`pipeline/`, `dataset/`, `linkedService/`, `dataflow/`, `trigger/`). That repo is what a pull request diff shows you, what a code reviewer actually reads, and what CI validates and packages into a deployable ARM template. The portal canvas is a rendering of that JSON for humans; the JSON is the artifact of record. If you're used to thinking of "the code" as the source of truth and the UI as just a viewer — which is exactly how you already think about a database migration or a compiled binary — that instinct transfers directly to ADF once Git is wired in. Before Git is connected, there's no real source of truth at all beyond "whatever's currently saved in the portal," which is one of the reasons a Git-disconnected factory is a red flag on any real engagement.

### Why "orchestrator, not compute engine" is the load-bearing sentence

This is the single most common misunderstanding people bring in from other data tools, so it's worth being blunt about what ADF does and doesn't run:

- ADF **does not** execute SQL queries itself, run Python/Spark code itself, or hold data in memory to transform it, except inside the narrow, purpose-built exception of Mapping Data Flows (which, as covered in [L05](./L05-transformation-options.md), is really "ADF provisions and tears down a Spark cluster on your behalf and hands it a visual-designer-generated job" — still not ADF's own compute).
- What ADF actually does at runtime is: read a pipeline definition, walk its activities in dependency order, and for each activity, either (a) move bytes from a source dataset to a sink dataset via an IR, or (b) call out to some other system — a stored procedure endpoint, a Databricks REST API, an Azure Function URL, a Spark job submission — and wait for that system to report success or failure.
- This is precisely why the two "transformation" options enterprise SQL Server shops lean on hardest — a Stored Procedure activity and a Mapping Data Flow — sit at opposite ends of "whose compute is this really." The stored proc runs on SQL Server compute you already pay for and DBAs already know how to tune; the Data Flow spins up compute ADF manages and bills separately. Full tradeoff in [L05](./L05-transformation-options.md).

Framed against the companion guide: [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) covers dbt and Airflow-style stacks where compute and orchestration are more often separate, chosen tools (Airflow orchestrates, Snowflake/BigQuery/Spark compute). ADF collapses "orchestrator" and "the easiest button to click for a movement or transform" into one product, which is convenient for a lift-and-shift-from-SSIS shop and is exactly why so many ADF factories end up doing more actual transformation work inside Data Flows than a purist would recommend — not because it's the best architecture, but because it's the path of least resistance inside one tool. Recognizing that pull, and resisting it when a stored proc would be cheaper and more inspectable, is a running theme through this guide.

### The factory-as-deployment-unit constraint (first mention)

One consequence of "factory is a single Azure resource" won't bite you at this rung, but it's worth planting now because it explains a lot of enterprise ADF politics later: **there is no such thing as deploying one pipeline.** CI/CD for ADF deploys the whole factory's JSON as one ARM template. If your teammate has half-finished, broken work sitting on the shared collaboration branch when you need to ship an urgent fix to your own pipeline, their unfinished work ships with you, in the same deployment, whether either of you wants that or not. [L08](./L08-cicd-and-environments.md) covers the coping strategies (always-deployable collaboration branches, splitting factories along ownership boundaries). For now, just register that the factory being "one resource" is not a neutral organizational convenience — it is a real architectural constraint that a wealth-management shop's release process has to design around.

## The workflow (copy this)

The concrete sequence you'd actually follow in the portal to wire up "move a table from on-prem SQL Server into Azure SQL":

1. **Provision the factory** (if one doesn't exist) — one Azure resource, one region, one resource group. This is a one-time step per environment.
2. **Create the integration runtime(s) you need.** For a cloud-to-cloud copy, the default Azure IR is already there and needs no setup. For anything touching an on-prem SQL Server, you'll need a self-hosted IR registered first ([L02](./L02-integration-runtimes.md)) — do this before step 3, because the linked service will ask which IR to use.
3. **Create the linked services** — one for the on-prem SQL Server (pointed at the self-hosted IR), one for the Azure SQL Database sink (using the Azure IR). Enter connection details; route the password/connection string through a Key Vault linked service reference rather than typing a secret directly into the object.
4. **Create the datasets** — one dataset for the source table (referencing the on-prem linked service), one for the sink table (referencing the Azure SQL linked service). Each dataset names the specific table (or parameterizes it — see [L04](./L04-control-flow-metadata-driven.md) for why you'd want to).
5. **Create a pipeline**, drag a Copy activity onto the canvas, set its source to the source dataset and its sink to the sink dataset. Configure column mapping (explicit or implicit — [L03](./L03-copy-activity.md) covers the hazards of leaving this implicit).
6. **Debug-run the pipeline** from the portal to validate it end-to-end against real connections before attaching any trigger.
7. **Attach a trigger** (or leave it manually/Execute-Pipeline-invoked for now — trigger types are [L07](./L07-triggers-and-scheduling.md)).
8. **Publish** (if not yet Git-connected) or commit to a feature branch and open a PR (if it is — [L08](./L08-cicd-and-environments.md)).

## Produce the artifact

Build exactly this, in a scratch/dev factory, and be able to point at each of the six objects by name when you're done:

- One **factory**.
- One **linked service** to any SQL Server you have access to (a local SQL Server instance is fine, or Azure SQL Database) — do not create a second one for a second table.
- Two **datasets** against that single linked service, pointing at two different tables (or one table and one query).
- One **pipeline** containing a single Copy activity moving data from dataset A to dataset B.
- Open the pipeline's **code view** in the portal and read the raw JSON. Find the line where the activity references the sink dataset by name, and the line in the dataset where it references the linked service by name. Confirm for yourself that these are just string references between separate JSON files (or separate JSON objects, if not yet Git-split) — not nested definitions.

If you can build this from memory and explain out loud why it's two datasets and one linked service rather than two linked services, you've cleared the rung.

## Pitfalls

- **Creating a new linked service per table.** The tell: your factory has fifteen linked services all pointing at the same SQL Server with different names. This is almost always a sign someone confused "linked service" with "dataset." It multiplies the places a connection string or Key Vault reference has to be updated during environment promotion.
- **Building everything in the portal with no Git connection.** The tell: there's no way to answer "what changed since last Tuesday" except by memory. Without Git, "Publish" writes directly into the live factory's ARM-backed store with no diff, no review, and no rollback beyond whatever the portal's limited version history offers. Treat an ungitted factory as a demo environment only.
- **Assuming the portal canvas state is the source of truth once Git is connected.** The tell: someone made changes on a feature branch, the portal now shows those changes, but the collaboration branch (and therefore what CI will actually deploy) hasn't merged them. What's live in the portal and what's true in Git can diverge; check the branch you're actually looking at.
- **Not registering an integration runtime before creating a linked service that needs one.** The tell: a linked service to an on-prem source lets you type in connection details, but "Test connection" fails or the field for choosing an IR is empty. The self-hosted IR has to exist and be online before the linked service configuration makes sense — order matters ([L02](./L02-integration-runtimes.md)).
- **Treating "activity" as a single concept without noting which of the three classes it's in.** The tell: describing a Stored Procedure activity and a Copy activity as "basically the same thing, they both move data." One moves bytes; the other invokes external compute and waits. The distinction matters the moment you're reasoning about cost, IR load, or failure modes — a Copy activity failing because DIU throughput was throttled is a completely different problem from a Stored Procedure activity failing because of a SQL deadlock.

## Common misconception

> "ADF is basically SSIS in the cloud — it's a data transformation engine."

ADF can host SSIS (via Azure-SSIS IR — [L02](./L02-integration-runtimes.md)) and can perform genuine transformation via Mapping Data Flows, but neither of those is what ADF fundamentally *is*. At its core it is an orchestration and movement layer that happens to offer a transformation feature, not a transformation engine that happens to orchestrate. Confusing the two leads directly to the expensive mistake covered in [L05](./L05-transformation-options.md): defaulting to Data Flows for transforms that a cheap, DBA-readable stored procedure would handle better.

> "The portal is the factory. If it's not broken in the portal, it's fine."
Once Git integration exists, the portal shows you whichever branch you're viewing — not necessarily what's deployed, and not necessarily what a reviewer approved. The repo's JSON is the artifact; the portal is a viewer with an edit button attached.

## Check yourself

<details><summary>A vendor sends you a nightly CSV drop to a blob container, and you need it loaded into a SQL Server staging table. Name the minimum set of ADF objects you'd need to create, and how many of each.</summary>

At minimum: one factory (probably already exists), one linked service to the blob storage account, one linked service to the SQL Server (via whichever IR can reach it), one dataset for the CSV file(s), one dataset for the staging table, one pipeline containing a Copy activity referencing both datasets. That's 2 linked services, 2 datasets, 1 pipeline, inside the existing factory — plus an IR reachable for the SQL Server side if it's on-prem.
</details>

<details><summary>Why can't a dataset in Factory A be referenced by a pipeline in Factory B?</summary>

Because the factory is the top-level container and object boundary — every pipeline, dataset, linked service, and trigger belongs to exactly one factory's resource, with no cross-factory reference mechanism. If two factories both need to read the same table, each needs its own linked service and dataset pointing at it; there's no sharing.
</details>

<details><summary>You have a SQL Server linked service and five datasets referencing it, one per table. A DBA renames the server. How many objects need to change?</summary>

Just the one linked service (or, better, just the parameterized value it references, ideally via Key Vault/global parameter rather than a hardcoded server name — see L08). None of the five datasets need to change, because they reference the linked service by name, not by embedding the server address themselves. This is the entire payoff of keeping linked service and dataset conceptually separate.
</details>

<details><summary>Classify each of these as data movement, data transformation, or control: Copy activity, ForEach, Stored Procedure activity, Lookup, Databricks notebook activity.</summary>

Copy = data movement. ForEach = control. Stored Procedure activity = data transformation. Lookup = control. Databricks notebook activity = data transformation.
</details>

<details><summary>What actually executes an activity — which of the six objects is "the compute"?</summary>

The integration runtime. Datasets and linked services describe what and where; pipelines and activities describe what to do and in what order; the IR is the only object that is actual compute doing the moving/dispatching/executing. No IR reachable from an activity's linked service(s) means the activity can't run at all.
</details>

<details><summary>Once a factory is Git-connected, what is the "real" reviewable artifact — the portal canvas, or something else?</summary>

The JSON files in the connected repo (one per pipeline/dataset/linked service/trigger, organized by folder). The portal canvas is a rendering of whichever branch you're currently viewing; a pull request diff against that JSON, not a portal screenshot, is what an actual code reviewer works from and what CI validates and packages for deployment.
</details>

## Terms used

- Factory, pipeline, activity, dataset, linked service, integration runtime — see [../dictionary.md](../dictionary.md)
- ARM template, collaboration branch — see [../dictionary.md](../dictionary.md)
- Data movement / data transformation / control activity classes — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L02-integration-runtimes.md](./L02-integration-runtimes.md) — the compute layer this lesson only gestured at: Azure IR, self-hosted IR, and Azure-SSIS IR in depth.
- [L03-copy-activity.md](./L03-copy-activity.md) — the data-movement activity in earnest, past the demo.
- [L04-control-flow-metadata-driven.md](./L04-control-flow-metadata-driven.md) — parameters, variables, and the control activities that turn a pipeline into a program.
- [L05-transformation-options.md](./L05-transformation-options.md) — where transformation logic should actually live, and why the wrong choice is expensive.
- [L08-cicd-and-environments.md](./L08-cicd-and-environments.md) — the factory-as-deployment-unit constraint, in full, and how real teams cope with it.
- [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) — the conceptual companion: ETL/ELT theory, dimensional modeling, and the modern startup stack this guide deliberately does not re-teach.
