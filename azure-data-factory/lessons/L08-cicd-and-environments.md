# CI/CD, Environments, and the Factory as Deployment Unit

> A Git-connected factory doesn't ship pipelines one at a time — it ships the whole factory, JSON and all, which means the deployment unit is bigger and blunter than most engineers expect coming from application code.

**Tier:** Advanced
**Lesson handle:** He can explain, without hedging, both the classic `adf_publish`/manual-Publish flow and the ADFUtilities-based automated flow, say which one a shop is likely running and why, wire up parameterization and Key Vault references for a dev→test→prod promotion, and name the "factory is the deployment unit" problem as the reason a team splits factories along ownership lines — not as a surprise he discovers in production.

## TL;DR

- A Git-connected factory works off a **collaboration branch** (usually `main`) plus **feature branches**; the portal designer edits the collaboration branch's JSON, not a deployed factory.
- The **classic mechanism**: clicking **Publish** in the portal validates all resources and writes ARM templates into an auto-managed branch, `adf_publish` by default (name configurable), which a release pipeline then deploys. This still exists and is still the documented default.
- The **currently recommended mechanism** skips the manual click: a build pipeline runs the `@microsoft/azure-data-factory-utilities` (ADFUtilities) npm package against the collaboration branch on every commit, validates the resources, and emits ARM templates as a build artifact — no `adf_publish` branch involved. A release pipeline (or GitHub Actions workflow) then runs ARM Template Deployment tasks against each environment.
- Knowing **both** paths, and which one a given shop is actually running, is the differentiator — plenty of teams are still on the classic flow and don't know the other exists.
- Every environment-specific value (server names, storage account URLs, Function endpoints, secret names) must be an ADF **parameter**, ideally sourced from **global parameters** — a factory-scoped feature Synapse Pipelines does not have.
- Secrets never travel in the ARM template as values — a **Key Vault-backed linked service** means the template ships a *reference* (vault name, secret name), and the secret itself is resolved at runtime. Prefer a **user-assigned managed identity with workload identity federation** for the deployment credential itself, over a stored service-principal secret.
- **Stop and restart triggers** around a deployment — this is the step tutorials routinely skip, and skipping it in real life causes overlapping runs and silent trigger drift.
- Structurally: **the factory is the deployment unit, not the pipeline** — there is no way to ship "just my fix" without also shipping whatever else sits unfinished on the collaboration branch. The coping strategies are splitting factories along ownership/lifecycle boundaries and enforcing an always-deployable collaboration branch.

## Intuition

Think about how a normal .NET web app ships. You merge your controller change to main, CI builds a DLL, and a release pipeline drops that DLL onto a server. If a teammate's half-finished feature branch never got merged, it simply isn't in the build. Your fix ships alone.

Now imagine a coworker who insists everyone edit the *same* solution file, live, in a shared IDE session, and the "build" step packages **the entire solution** — every project in it — regardless of which project you actually touched. If your teammate left a project in a broken, half-wired state on the shared main branch, your unrelated bug fix drags it along for the ride the next time anyone builds.

That's the ADF deployment model. There's no `MyPipeline.dll` — there's one factory, one Resource Manager deployment, one JSON tree checked out of one collaboration branch. When you deploy, you deploy the whole factory: every pipeline, dataset, linked service, trigger, and data flow that currently lives on that branch, finished or not. The factory is the unit of both authorship (the portal designer edits it directly) and the unit of release (ARM deploys it atomically). Coming from app-code CI/CD, that's the single biggest mental adjustment.

## What's actually happening

### Git integration and the two branches that matter

When you connect a factory to a repo (Azure DevOps Git or GitHub), you configure a **collaboration branch** — commonly `main` — and the portal starts committing every save to a **feature branch** you're working on, with pull requests merging into collaboration as usual. Nothing about branch/PR mechanics is ADF-specific here; it's ordinary Git. What's ADF-specific is what the JSON on collaboration *represents*: the literal, authoritative definition of every pipeline, dataset, linked service, trigger, and data flow in the factory, as the portal designer's front end over that JSON (see [L01](./L01-what-adf-is-object-model.md)). The moment a factory is Git-connected, the JSON in the repo is the reviewable artifact, not whatever happens to be live in the "Data Factory (Live)" mode view of the portal.

### The classic flow: Publish → `adf_publish` → release pipeline

This is the mechanism ADF shipped with and the one most tutorials still show first, because it requires no external tooling:

1. An author working in the portal, connected to a feature branch, makes changes and opens a PR into the collaboration branch.
2. Once merged, someone with access to the factory (in the portal, on the collaboration branch) clicks **Publish**.
3. Publish does two things: it **validates** every resource in the factory (broken references, missing required properties, invalid expressions) and, if validation passes, it **generates ARM templates** representing the entire factory's current state, then **commits them to a dedicated branch** — `adf_publish` by default, but the name is configurable in the Git integration settings.
4. A release pipeline (Azure DevOps Classic Release or YAML) is pointed at `adf_publish` as its artifact source. It runs an **ARM Template Deployment** task per target environment (test, then prod), typically with an incremental deployment mode.

This is still fully documented and still the default behavior for a newly Git-connected factory. The catch that trips people up: Publish is a **manual, portal-driven action**. There's no requirement that anyone click it on a schedule, no enforcement that it happens after every merge, and it's easy for a factory to drift — collaboration branch ahead of what's actually in `adf_publish`, and therefore ahead of what's actually deployed anywhere.

### The recommended flow: ADFUtilities, straight from source control

The modern, Microsoft-recommended pattern removes the manual Publish click from the critical path entirely:

1. A **build pipeline** triggers automatically on commit/merge to the collaboration branch — a normal CI trigger, no portal interaction required.
2. The build step installs and runs the **`@microsoft/azure-data-factory-utilities`** npm package (referred to as "ADFUtilities" in Microsoft's own samples and docs) against the factory's JSON as it sits in the collaboration branch. This package **validates** the resources — same validation Publish would have run — and, on success, **generates ARM templates directly from source control**, publishing them as a **build artifact**.
3. A **release pipeline** (or the GitHub Actions equivalent, also a documented supported path) consumes that build artifact and runs **ARM Template Deployment** tasks against each environment in sequence, with approvals/gates between stages exactly as any other ARM-based release would.

The load-bearing difference: there is no `adf_publish` branch anywhere in this flow, and no human clicking Publish in the portal. The collaboration branch **is** the source of truth for CI, full stop. This closes the drift problem above — every merge to main produces a validated build artifact automatically — and it's why this is the currently recommended approach for factories with any real release discipline.

Practically, this means when you're asked in an interview "how do you deploy ADF," the strong answer names both: "the classic path publishes ARM templates into `adf_publish` for a release pipeline to pick up, but the pattern I'd actually set up runs ADFUtilities in a build pipeline against the collaboration branch directly, so validation and ARM generation happen on every commit without anyone needing to remember to click Publish." That sentence alone signals you've operated past the tutorial level.

```mermaid
flowchart TB
    subgraph Classic["Classic flow"]
        A1[Feature branch PR] --> A2[Collaboration branch main]
        A2 --> A3["Manual click: Publish"]
        A3 --> A4["adf_publish branch (ARM templates)"]
        A4 --> A5[Release pipeline: ARM deploy]
    end
    subgraph Recommended["Recommended flow"]
        B1[Feature branch PR] --> B2[Collaboration branch main]
        B2 --> B3["CI trigger on commit"]
        B3 --> B4["Build pipeline: ADFUtilities validate + generate ARM"]
        B4 --> B5[Build artifact]
        B5 --> B6[Release pipeline: ARM deploy]
    end
```
*Caption: same destination, two different sources of truth — a human's Publish click versus an automated build off the collaboration branch.*

### Parameterization: making one ARM template deployable to three environments

Neither flow is useful if the generated ARM template hardcodes `dev-sql-server.database.windows.net`. ADF's default parameterization template already externalizes a broad set of connection-relevant properties on linked services, but real engagements almost always extend it: storage account URLs, Function App endpoints, database names, and — critically — **which Key Vault and which secret name** to pull credentials from, since even "use Key Vault" needs to know *which* vault per environment.

Two mechanisms carry these values across environments:

- **ARM template parameters**, populated per environment via a parameters file or override values in the release pipeline's ARM Template Deployment task (one parameters file per stage, or a single file with environment-specific overrides supplied at release time).
- **Global parameters** — a factory-scoped construct, defined once at the factory level and referenceable from any pipeline as `@pipeline().globalParameters.<name>` without threading a parameter through every single pipeline invocation. Global parameters flow into the ARM template as their own section and get overridden per environment the same way other parameters do. This is a genuine ADF-only feature: **Synapse Pipelines does not have global parameters**, which is one of the concrete feature gaps between the two products (see [L10](./L10-architecture-and-judgment.md) for the fuller product-landscape picture).

### Secrets: Key Vault reference, not Key Vault value

The naive mistake is parameterizing a linked service's password field directly — which means the ARM template (and therefore the Git history, and the release pipeline logs) contains a real credential, or at minimum a parameter slot begging to be filled with one. The correct pattern is a **linked service that points at Azure Key Vault**, with the *dataset or connection linked service* referencing a secret **by name** inside that vault. What ships in the ARM template is the vault's identifier and the secret's name — a reference — never the secret's value. At runtime, ADF resolves the secret from the vault using its own identity.

That resolution identity is itself a design decision worth stating explicitly in an interview: prefer a **user-assigned managed identity** granted access to the target Key Vault, using **workload identity federation** for the deployment pipeline's own credential (so the pipeline authenticates to Azure without a stored client secret or certificate rotting in a pipeline variable group), over a service principal with a stored secret. The credential a pipeline uses to *deploy* and the identity a *pipeline run* uses to *read a secret at runtime* are two different things — don't conflate them when describing the setup, but do note both should avoid long-lived stored secrets.

### The pre/post step tutorials skip: triggers

Deployment tutorials tend to stop at "ARM template deployed successfully," which quietly ignores that **triggers are stateful, running objects**, not just JSON definitions. Deploying over a live factory while triggers are active risks a run kicking off mid-deployment against half-updated pipeline definitions, or a tumbling window trigger's state getting confused by a deployment that changes its window definition underneath it.

The disciplined sequence:

1. **Stop** the triggers that will be affected by this deployment (or all triggers, if the factory is small enough that this is simpler than scoping it) before the ARM deployment runs.
2. Run the ARM Template Deployment.
3. **Restart** the triggers afterward.

This is usually implemented as explicit pre-deployment and post-deployment steps in the release pipeline — a PowerShell or Az CLI/Az PowerShell step that stops named triggers before the ARM task, and a mirror step that starts them again after. It is not automatic, and it is exactly the kind of step that looks optional in a demo (nothing's running yet) and becomes an incident in production (a schedule trigger firing into a pipeline that's half-way through being overwritten).

### The structural pain: the factory is the deployment unit

Everything above assumes you *want* to deploy the whole factory. Sometimes you very much do not. Because ARM deployment targets the factory as a single resource, **there is no mechanism for deploying "just pipeline X."** If a teammate has committed an unfinished, broken, or deliberately-paused pipeline to the collaboration branch, and you need to ship an urgent fix to an unrelated pipeline today, the ARM template you generate — by either flow — contains both. Your fix and their unfinished work deploy together, atomically, because they're both baked into the one JSON tree that produced the one ARM template.

This is a real, recurring operational headache on multi-team ADF estates, and it has exactly two structural coping strategies, not a config flag:

- **Split factories along ownership/lifecycle boundaries.** If team A owns the custodian-reconciliation pipelines and team B owns the marketing-data pipelines, and they deploy on different cadences with different risk tolerances, put them in **separate factories** (with separate Git repos, separate collaboration branches, separate release pipelines) rather than one shared factory with two teams' work interleaved on the same branch. This is a genuine architecture decision made early, not a retrofit — splitting a live factory later means untangling shared linked services, datasets, and any cross-pipeline `Execute Pipeline` calls.
- **Enforce an always-deployable collaboration branch.** If you can't split factories (single team, tightly coupled pipelines that legitimately belong together), the discipline shifts to the branch: nothing merges into collaboration unless it is deployable as-is. Feature flags at the ADF level don't really exist the way they do in app code, so "half-finished" work stays on a feature branch or behind a paused/disabled trigger, not on collaboration. This is a process control, not a technical one, and it needs to be a stated team norm, not an assumption.

Naming this constraint out loud — unprompted, before an interviewer asks "how do you handle partial deployments" — is one of the clearest signals of real ADF operating experience versus tutorial-level familiarity.

## The workflow (copy this)

Setting up the recommended CI/CD path for a new factory, roughly in order:

1. **Connect Git.** In the factory's Manage hub, configure Git integration: repo type (Azure DevOps Git or GitHub), repository, and **collaboration branch** (`main`). Confirm the **publish branch** name if you're keeping the classic path available as a fallback — default `adf_publish`, but note it either way.
2. **Author on feature branches.** Every change goes through a feature branch and a PR into collaboration, reviewed like any other code change — the JSON diff is genuinely readable in a PR view.
3. **Parameterize environment-specific values.** Extend ADF's default parameterization template (or supply a custom one) so every server name, storage URL, Function endpoint, and Key Vault secret name is a parameter, not a literal. Define **global parameters** at the factory level for values shared across many pipelines.
4. **Wire secrets through Key Vault.** Create a Key Vault-backed linked service per environment; reference secrets by name from other linked services rather than entering credential values directly. Grant the factory's identity (or the relevant managed identity) access to the vault.
5. **Set up the build pipeline.** In Azure DevOps (or GitHub Actions), create a build triggered on commit to the collaboration branch. Install Node, install `@microsoft/azure-data-factory-utilities`, and run its validate-and-export step against the factory's repo path, publishing the resulting ARM template and parameters file as a build artifact.
6. **Set up the release pipeline.** Consume the build artifact; add a stage per environment (dev → test → prod) with approvals gating promotion. Each stage: a **pre-deployment step** that stops the relevant triggers, an **ARM Template Deployment** task pointed at that environment's resource group/factory with the environment-specific parameter overrides, then a **post-deployment step** that restarts the triggers.
7. **Validate after each deployment.** Spot-check that linked services resolve (test connection), that a low-risk pipeline runs end to end, and that trigger state matches what you expect (started vs. stopped) before calling the stage done.
8. **Decide the factory-splitting question early**, before the estate grows — is this one factory with disciplined always-deployable collaboration, or does it need to be split by team/lifecycle now, while it's still cheap to do so.

## Produce the artifact

Build (on paper or in a scratch repo, real Azure access not required to demonstrate the shape) a short **CI/CD runbook** for a hypothetical two-team ADF estate — team A owns nightly custodian-reconciliation pipelines, team B owns weekly marketing-data pipelines. The runbook should state, in your own words:

- Whether you'd put these in one factory or two, and the specific reason (reference the deployment-unit constraint, not just "best practice").
- The exact build/release pipeline shape you'd stand up: which tool generates the ARM template (ADFUtilities vs. classic Publish, and why you picked one), what triggers the build, and what the release stages are.
- A short list of the values you'd make ARM parameters vs. global parameters, and why each belongs where it does.
- The Key Vault linked service setup: which vault(s), what gets referenced by name versus stored, and what identity resolves secrets at runtime.
- The two explicit lines in the release pipeline that stop and restart triggers, and what would go wrong if they were omitted.

This is the artifact an interviewer's follow-up question is testing for — not whether you've clicked through the portal once, but whether you can design the release process for a real multi-team estate from a blank page.

## Pitfalls

- **Treating `adf_publish` as "the" CI/CD story and stopping there.** The tell: someone describes ADF deployment purely as "click Publish, then a release pipeline picks it up" with no mention of ADFUtilities or automated build triggers — accurate for the classic path, but it signals unfamiliarity with the currently recommended pattern, and in an interview it reads as tutorial-level knowledge.
- **Shipping secret values in the ARM template.** The tell: a linked service parameter named something like `sqlPassword` with a `securestring` type but no Key Vault reference anywhere near it — meaning the value still has to come from *somewhere* at release time, usually a pipeline variable, which is a worse place to keep a production credential than a vault.
- **Forgetting the trigger stop/start step.** The tell: a deployment that "usually works" but occasionally produces a pipeline run with a stack trace that doesn't match any current pipeline definition, or a tumbling window trigger whose state looks subtly wrong after a release — both symptoms of a trigger firing against a factory mid-update.
- **Assuming global parameters port to Synapse Pipelines.** The tell: a migration plan or POC that references `@pipeline().globalParameters.X` and then hits a wall moving the same pipeline into a Synapse workspace — global parameters are an ADF-only surface, not shared with Synapse Pipelines.
- **Discovering the deployment-unit problem in production instead of naming it up front.** The tell: a team's retro after an incident says some version of "we didn't mean to ship that other pipeline, it just happened to be on main" — this is a design failure to have split factories or enforced an always-deployable branch, not a one-off mistake.
- **Parameterizing connection info but not secret *names*.** The tell: the Key Vault linked service itself is correctly parameterized per environment, but the secret name referenced inside it is hardcoded — which breaks the moment dev and prod name their secrets differently, a surprisingly common naming-convention mismatch between environments set up at different times by different people.
- **No stage approvals between environments.** The tell: prod gets whatever the last successful test deployment happened to contain, with no human gate — fine for a low-stakes analytics factory, disqualifying for anything touching custodian reconciliation in a regulated shop.

## Common misconception

> "Publishing in the portal is how you deploy ADF to production."
Publish, in a Git-connected factory, only writes ARM templates to the `adf_publish` branch — it does not deploy anything to another environment by itself. Deployment to test or prod is a separate step, done by a release pipeline (or the ADFUtilities/GitHub Actions equivalent) running an ARM Template Deployment task. Confusing the two means assuming a factory is "in prod" once someone clicked Publish, when in fact nothing has left the authoring factory yet.

> "The `adf_publish` branch is the modern best practice."
It's the long-standing default, not the currently recommended one. Microsoft's documented modern pattern generates ARM templates directly from the collaboration branch via the ADFUtilities npm package in a build pipeline, bypassing `adf_publish` and the manual Publish click entirely.

> "Global parameters are just regular ADF parameters with a longer name."
They're a distinct, factory-scoped construct available to every pipeline without being passed explicitly, and they don't exist at all in Synapse Pipelines — a genuine feature-parity gap, not a naming difference.

## Check yourself

<details><summary>What does clicking Publish actually produce, and what does it not do?</summary>
It validates all resources in the factory and generates ARM templates representing the factory's current state, committing them to the `adf_publish` branch (default name, configurable). It does not deploy anything to another environment — that's a separate release pipeline step.
</details>

<details><summary>What does the ADFUtilities-based flow replace, and where does its input come from?</summary>
It replaces the manual Publish click and the `adf_publish` branch as the CI source of truth. It reads the factory's JSON directly from the collaboration branch (via a build pipeline triggered on commit) and generates ARM templates as a build artifact, which a release pipeline then deploys.
</details>

<details><summary>Why can't a secret value just be an ARM parameter with type securestring?</summary>
Even as a securestring parameter, the value has to be supplied from somewhere at deployment time — a pipeline variable group, a manual entry — which still means a real credential sits in the deployment tooling. The Key Vault-backed linked service pattern means the ARM template ships only a reference (vault + secret name); the actual secret value never travels through source control, build artifacts, or release logs.
</details>

<details><summary>Name one ADF feature relevant to CI/CD that Synapse Pipelines does not have.</summary>
Global parameters — a factory-scoped parameter surface referenceable from any pipeline without being passed explicitly. It's one of the documented feature-parity gaps between ADF and Synapse Pipelines (see L10).
</details>

<details><summary>Why do triggers need to be stopped before an ARM deployment and restarted after?</summary>
Triggers are live, stateful objects. Deploying over a factory while a trigger is active risks it firing mid-deployment against a partially updated pipeline definition, or — for tumbling window triggers — having its window/state tracking get confused by a definition change happening underneath it. Stopping before and restarting after is a standard pre/post deployment step that basic tutorials tend to omit.
</details>

<details><summary>What is "the factory is the deployment unit" problem, and name both coping strategies.</summary>
Because ARM deployment targets the whole factory as one resource, there's no way to deploy a single pipeline in isolation — a teammate's unfinished or broken work on the collaboration branch ships alongside your unrelated fix. The two coping strategies: split factories along ownership/lifecycle boundaries so unrelated teams don't share a deployment unit, or enforce an always-deployable collaboration branch so nothing half-finished ever sits on it in the first place.
</details>

## Terms used

- Collaboration branch, feature branch, `adf_publish` — see [../dictionary.md](../dictionary.md)
- ARM template, ARM Template Deployment task — see [../dictionary.md](../dictionary.md)
- Global parameters — see [../dictionary.md](../dictionary.md)
- Key Vault-backed linked service — see [../dictionary.md](../dictionary.md)
- User-assigned managed identity, workload identity federation — see [../dictionary.md](../dictionary.md)
- Tumbling window trigger — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L01 — What ADF Actually Is, and Its Object Model](./L01-what-adf-is-object-model.md) — first mention of the factory-as-single-resource constraint that this lesson resolves in full.
- [L07 — Triggers, Windows, and the Nightly Batch Cycle](./L07-triggers-and-scheduling.md) — the trigger mechanics behind why stop/restart-around-deployment matters, especially for tumbling windows.
- [L10 — Architecture, Migration, and Judgment](./L10-architecture-and-judgment.md) — the fuller ADF-vs-Synapse-Pipelines-vs-Fabric landscape, including the global-parameters gap named here.
- [../../cicd-pipelines/_index.md](../../cicd-pipelines/_index.md) — general build/release pipeline concepts this lesson applies to ADF specifically.
- [../../environments/_index.md](../../environments/_index.md) — the dev/test/prod promotion model this lesson's parameterization approach plugs into.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) — the broader secrets-handling discipline behind the Key Vault-reference pattern and managed-identity preference.
