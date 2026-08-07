# Architecture, Migration, and Judgment

> Knowing exactly where ADF sits in Microsoft's product line, and being able to defend a boring architecture to an auditor, is what separates someone who has used ADF from someone who owns it.

**Tier:** Master
**Lesson handle:** You can draw the ADF / Synapse Pipelines / Fabric Data Factory relationship correctly on a whiteboard without hedging into nonsense, you can lay out a phased SSIS-estate migration plan that doesn't quietly double the team's ETL surface area forever, and you can explain to a compliance officer — in their language, not yours — why a given pipeline is trustworthy.

## TL;DR

- Synapse Pipelines is not a different product from ADF — it's the same orchestration engine (same activity types, same designer, same data-flow expression language) repackaged inside a Synapse workspace, with a few feature gaps like no global parameters.
- Microsoft Fabric Data Factory is the SaaS-native next generation, billed on Fabric capacity units, and it's where active engineering investment is going — new connectors, Dataflow Gen2, Copilot land there first.
- ADF itself has no announced retirement date and is fully supported and billable today — but Microsoft publishes migration guidance from ADF/Synapse *to* Fabric and nothing for the reverse. That asymmetry is the tell. The honest framing is "supported, not strategic."
- Inherited SSIS estates get migrated per-package through a phased methodology (inventory → classify → architect → convert → validate → cutover), never as a single big-bang rewrite.
- Lifting a package into Azure-SSIS IR buys time, not resolution — every package left un-converted is a second ETL technology your team carries indefinitely unless the plan names a decommissioning date.
- In a regulated wealth-management shop, the pipeline that wins is the boring, inspectable one: a DBA or auditor can read what it does without you in the room.
- Idempotent re-runnable loads and tie-out to the custodian file are not nice-to-haves — they are the actual acceptance criteria of a financial ETL pipeline.
- The best architecture in the world loses to the clearest explanation, delivered calmly, to the person who has to sign off on it.

## Intuition

Picture three restaurants owned by the same parent company, all run out of the same central commissary kitchen. The commissary is the orchestration engine — chops the same vegetables, runs the same ovens, follows the same recipes. Restaurant one is the original diner (ADF): full menu, open every day, nobody's closing it, but the corporate test kitchen stopped inventing new dishes for it years ago. Restaurant two is the food-court outpost (Synapse Pipelines): same kitchen, same recipes, but a smaller menu because the counter has less room. Restaurant three is the new flagship across town (Fabric Data Factory): same commissary, brand-new dining room, and every new dish debuts there first. If someone asks "which restaurant should I open," the honest answer is "the flagship, unless you already have a lease at the diner" — and that's the entire ADF-vs-Fabric conversation.

Now picture the SSIS estate: a filing cabinet of a few hundred manila folders (packages), each one a contract someone wrote years ago and nobody has fully read since. You are not asked to retype the whole cabinet overnight. You are asked to open each folder, decide if it's worth retyping or just fine photocopied as-is, and to have an actual plan for when the photocopier gets unplugged — because if you never unplug it, you now run two filing systems forever.

And the regulated-firm angle: imagine explaining your pipeline not to another engineer but to an auditor who has never seen a data-flow canvas and doesn't care how clever it is. The pipeline that wins her trust is the one that reads like a boring flowchart — copy this, load that, check this row count — not the one with the most impressive branching logic she can't follow.

## What's actually happening

### The product landscape, precisely

There are, as of today, three things in this family and people routinely confuse all three:

1. **Azure Data Factory (ADF)** — the original standalone product. A supported, GA, billable Azure resource. No Microsoft-announced end-of-life, no official "maintenance mode" label. Existing estates are not being forced off it.
2. **Synapse Pipelines** — the same orchestration engine (same activity types, same visual designer, same data-flow expression language) embedded inside an Azure Synapse Analytics workspace. It is not architecturally different from ADF; it is ADF's pipeline engine wearing a different Azure resource's clothes, with a handful of feature-parity gaps — no global parameters (see [L08](./L08-cicd-and-environments.md) on why global parameters matter for CI/CD), and fewer linked-service connector types than standalone ADF.
3. **Microsoft Fabric Data Factory** — the SaaS-native next generation. It runs on Fabric capacity units rather than ADF's pay-per-activity/ARM billing model, and it is where Microsoft's active engineering effort is visibly going: new connectors, Dataflow Gen2, Copilot integration land there first.

The evidence for "where this is headed" isn't a leaked roadmap slide — it's simpler and more defensible than that: Microsoft has published migration guidance for moving *from* ADF/Synapse Pipelines *to* Fabric Data Factory, and no equivalent guidance exists for the reverse direction. Nobody writes a migration guide toward the product they're deprecating. That asymmetry, not a rumor, is the evidence a candidate should cite.

The defensible sentence to say out loud in an interview: *"ADF is supported but not strategic — existing estates aren't being forced off, but net-new work is steered toward Fabric, and I'd expect a multi-year glide path shaped like the SSIS-to-ADF transition a decade ago."* Do not go further than that. Do not assert a retirement date for ADF — none has been announced, and inventing one is the single fastest way to sound like you read a blog post instead of the docs. Do not quote a specific Fabric capacity-unit price; describe the billing model shape only ("consumption against a shared capacity pool" versus ADF's "pay per activity run and Integration Runtime hour") and move on.

### ADF versus the other orchestrators people actually compare it to

An interviewer testing judgment, not memorization, will ask "why not just use X." The honest comparison:

- **Apache Airflow** — wins when the orchestration logic itself is complex and best expressed as code by a team that already thinks in Python (dynamic DAG generation, rich custom operators, deep programmatic control flow). ADF's visual designer and expression language get unwieldy once branching logic gets sufficiently intricate; Airflow's DAGs-as-Python don't. Airflow loses on native on-prem reach (nothing like the Self-Hosted IR's zero-inbound-hole story out of the box) and on enterprise procurement — a Microsoft shop's security and compliance function has usually already blessed ADF.
- **dbt** — not actually a competitor; it's a companion. dbt owns in-warehouse transforms with built-in lineage, tests, and documentation generation. A very common and sane architecture is ADF (or its successor) moving raw data into the warehouse and dbt owning everything that happens to it after landing. Don't frame this as either/or in an interview — frame it as "ADF for movement and orchestration, dbt for in-warehouse transformation with testing," which is exactly the kind of answer that signals you've actually built something instead of read a comparison chart.
- **Databricks Workflows** — wins in Spark-centric shops already living in the Databricks/Lakehouse world, where notebooks are the native transformation unit and the team already owns Spark cluster management as a skill. ADF can still call into Databricks (a notebook activity, discussed in [L05](./L05-transformation-options.md)) as one step in a broader pipeline, so this is rarely all-or-nothing either.

**Where ADF wins outright:** connector breadth (hundreds of documented source/sink connectors covering both cloud SaaS and on-prem systems), genuine on-prem reach via the Self-Hosted Integration Runtime with outbound-only connectivity (see [L02](./L02-integration-runtimes.md)), enterprise procurement and compliance acceptance because it's already inside the Azure boundary the security team has already approved, and native hosting of an inherited SSIS estate via Azure-SSIS IR — nobody else on this list will run your legacy SSIS packages for you.

**Where ADF is the wrong tool:** any transformation that genuinely wants to be code — complex string/regex logic, iterative algorithms, anything a data scientist would reach for a notebook to write — is miserable to express in the Mapping Data Flow canvas and should go to a notebook activity or a Function instead. Sub-minute end-to-end latency across the board is not ADF's game; it's a batch-and-micro-batch orchestrator, and even its closest-to-real-time construct (the CDC factory resource from [L06](./L06-incremental-loading.md)) is measured in configurable latency windows, not milliseconds. And if there's no existing Azure footprint at all — greenfield, no Azure subscription, no reason to be in this ecosystem — there's no argument for starting here over a lighter-weight cloud-native tool.

### Migrating an inherited SSIS estate

This is the single most common real-world ADF engagement in an enterprise .NET/SQL Server shop, and it is never "rewrite everything." It's a per-package decision inside a phased methodology:

1. **Inventory** — catalog every SSIS package in the estate: what it does, what it touches, how often it runs, who owns it, and — critically — whether anyone actually knows what it does anymore. Packages with no known owner are exactly the ones nobody wants to touch and exactly the ones most likely to be quietly load-bearing.
2. **Classify** — for each package, decide: retire (nobody needs this anymore, confirm and kill it), lift-and-shift as-is into Azure-SSIS IR, or convert into a native ADF pipeline (Copy activities, control flow, a Stored Procedure activity doing the transform per [L05](./L05-transformation-options.md)). The classification driver is usually: how much does this package matter, how often does it change, and how much would it cost to leave it as SSIS forever?
3. **Architect** — for the packages slated to convert, design the target ADF pattern before touching anything: what's the parameterized metadata-driven shape ([L04](./L04-control-flow-metadata-driven.md)), what's the watermarking strategy ([L06](./L06-incremental-loading.md)), what's the CI/CD story ([L08](./L08-cicd-and-environments.md)).
4. **Convert** — do the actual rebuild, package by package, in priority order (usually highest-change-frequency or highest-risk packages first, since those are where staying on legacy SSIS costs the most ongoing).
5. **Validate** — run old and new side by side against the same inputs and diff the outputs, row for row where feasible, before cutting over. This is where the tie-out discipline described below earns its keep even during migration, not just in steady-state operation.
6. **Cutover** — retire the SSIS package (or leave it correctly parked in Azure-SSIS IR if it was classified as lift-only), update the runbook, and make sure monitoring ([L09](./L09-monitoring-and-operations.md)) is watching the new pipeline from day one.

The strategic point that separates a competent answer from a great one: **lifting a package into Azure-SSIS IR buys time, it does not resolve anything.** Every package left running as lifted SSIS is a second ETL technology stack the team now staffs and maintains indefinitely — SSIS skills, SSIS deployment tooling, SSIS-specific monitoring — layered on top of native ADF development for everything else. That's fine as a deliberate, time-boxed bridge. It's a slow-motion staffing problem if the plan doesn't name a decommissioning path — a date, or a trigger condition, by which every lifted package is either converted or formally accepted as permanent legacy with an owner. An interviewer asking about SSIS migration is really asking "will you let this fester," and the answer that lands is naming the decommissioning path unprompted.

### Designing for a regulated wealth-management firm

Everything in this guide up to now has been mechanism. This is where mechanism meets the actual client. A wealth-management shop's ETL isn't graded on cleverness — it's graded on whether it survives an audit and a bad night.

**Boring, inspectable transforms.** A Mapping Data Flow with twelve chained transformation steps and nested conditional splits is a technical accomplishment and an audit liability — nobody but you can review it in five minutes. A staged copy into a landing table followed by a single, well-commented Stored Procedure doing the MERGE (the pattern from [L05](./L05-transformation-options.md)) is boring, and boring is exactly the point: a DBA can read the T-SQL, an auditor can be walked through it in one sitting, and a new hire can maintain it without you.

**Lineage and run history past the 45-day default.** ADF's own retained run history is roughly 45 days by default ([L09](./L09-monitoring-and-operations.md)) — nowhere near long enough for financial recordkeeping obligations, which routinely run to years. Two things have to exist on top of the platform default: diagnostic settings routing run history to Log Analytics (or storage) for long-term retention, and a self-written audit schema in SQL — your own table of "pipeline X ran at time Y, moved Z rows, watermark advanced to W" — because the platform's telemetry was built for operational debugging, not for an examiner's records request eighteen months later.

**Idempotent, re-runnable loads.** The nightly batch window ([L07](./L07-triggers-and-scheduling.md)) has no slack for "let's just restart it and see." If a load fails at 3am, the on-call engineer needs to be able to re-run it — the whole pipeline or the specific failed activity — and get the correct end state whether it ran once or three times. This is the payoff of the MERGE-on-business-key discipline from [L06](./L06-incremental-loading.md); without it, a rerun after a partial failure either double-counts or silently drops rows, and either one is a reconciliation break discovered by someone downstream, not by you.

**Tie-out to the custodian file as a pipeline-failing test.** In wealth management, the custodian (the institution that actually holds the assets) sends a file of positions or transactions that is the ground truth. The pipeline's job is not merely to load data — its job is to load data that *matches the custodian's numbers*, and the reconciliation check against that file should be a step that can fail the pipeline, not a report someone glances at the next day. A pipeline that "succeeds" while quietly loading 40,000 rows instead of an expected 400,000 has produced a reportable discrepancy dressed up as a green checkmark.

**PII discipline on staging.** Every staging blob or table touched during a Copy activity ([L03](./L03-copy-activity.md)) is holding client PII — names, account numbers, SSNs, balances — for however long it sits there before the next step consumes it. Treat every staging location as a classification surface: it needs the same access controls, encryption, and retention/cleanup discipline as the production system it's feeding, not a "well, it's just a temporary landing spot" exemption. See [../data-privacy-pii-lifecycle/_index.md](../../data-privacy-pii-lifecycle/_index.md) for the fuller lifecycle treatment of this — classification, retention, and deletion obligations don't pause just because the data is mid-flight.

**The politics.** All of the above is necessary but not sufficient. The engagement that actually succeeds is the one where you can sit across from a compliance officer who has never opened the ADF portal and explain, in plain language, what the pipeline does, what happens when it fails, and how you'd prove to an examiner that a number is right. That conversation, done well, beats the most elegant Mapping Data Flow in the building. Judgment at this tier is knowing that the audience for your architecture is not always another engineer.

```mermaid
flowchart LR
    A[ADF: standalone, GA,\nno announced EOL] -->|Microsoft's migration\nguidance points here| C
    B[Synapse Pipelines: same engine,\nfewer features, in Synapse workspace] -->|Microsoft's migration\nguidance points here| C
    C[Fabric Data Factory: SaaS-native,\ncapacity-unit billing, active investment]
    C -.->|no reverse guidance published| A
    C -.->|no reverse guidance published| B
```
*The arrows Microsoft actually documents only point toward Fabric — that asymmetry is the evidence, not a leaked roadmap.*

```mermaid
flowchart TD
    Inv[Inventory every package] --> Cls{Classify}
    Cls -->|no longer needed| Ret[Retire]
    Cls -->|keep as-is for now| Lift[Lift into Azure-SSIS IR]
    Cls -->|worth rebuilding| Arch[Architect native ADF pattern]
    Arch --> Conv[Convert]
    Conv --> Val[Validate side-by-side vs legacy]
    Val --> Cut[Cutover + retire SSIS package]
    Lift -.->|must have a named\ndecommission path| Cut
```
*Lift-and-shift is a valid classification outcome only if it carries a decommission path back to this diagram — otherwise it's a second ETL stack forever.*

## The workflow (copy this)

This lesson is judgment more than click-path, but here's the concrete sequence for the two situations that come up on a real engagement:

**Landscape conversation (interview or client kickoff):**
1. State what ADF, Synapse Pipelines, and Fabric Data Factory each are, in one sentence each, without hedging or inventing a date.
2. Name the evidence for where investment is going (migration guidance points one direction only) rather than asserting a belief.
3. Give the "supported, not strategic" framing as your recommendation for an existing ADF estate; give "start in Fabric" as your recommendation for genuinely greenfield work.

**SSIS estate migration (real engagement):**
1. Pull an inventory of every package: name, schedule, source/sink systems touched, last-modified date, known owner.
2. For each package, sit down with whoever's closest to it and classify: retire / lift / convert. Write the reason down, not just the verdict.
3. For "convert" packages, prioritize by change-frequency and business risk, not by ease.
4. Architect the target pattern (metadata-driven control table, watermark loop, stored-procedure MERGE) before writing a single pipeline.
5. Convert, then validate old-vs-new output side by side before ever pointing production traffic at the new pipeline.
6. Cut over, and for every "lift" package, write down the decommission trigger — a date or a condition — in the same document. No undated lifts.

**Regulated-firm design checklist (apply per pipeline, before it ships):**
1. Can a DBA who has never seen ADF before read the transform logic and understand it? If not, simplify.
2. Where does this pipeline's run history live past 45 days, and is there a self-written audit-schema row per run?
3. If this pipeline is re-run from a partial failure, does the output end up correct regardless of how many times it ran?
4. Is there a step that fails the pipeline if the loaded totals don't tie out to the custodian file?
5. What touches PII in staging, and is that location under the same access/retention discipline as production?

## Produce the artifact

Write a one-page **"ADF Estate Position Paper"** as if you were handing it to a new engineering manager at a wealth-management firm on day one. It should contain, in your own words:
- A three-sentence, dated statement of where ADF/Synapse Pipelines/Fabric Data Factory currently stand relative to each other and to Microsoft's investment, citing the migration-guidance asymmetry as your evidence — not a specific EOL date.
- A short table of 4-5 hypothetical inherited SSIS packages (invent plausible names — `LoadDailyPositions.dtsx`, `ArchiveClosedAccounts.dtsx`) each with a retire/lift/convert classification and one sentence of reasoning.
- A five-bullet "what makes a pipeline audit-ready here" checklist, using the five items from the workflow section above as your seed but written in your own language.

This is the artifact that proves you can operate one level above "I can build a pipeline" — you can tell a room full of non-engineers where the technology is going and why a given migration decision is sound.

## Pitfalls

- **Asserting an ADF retirement date.** None has been announced. Saying "ADF is being deprecated in [year]" in an interview is worse than not knowing the landscape at all — it signals you're repeating a rumor, not reading documentation. The tell: if you can't name the source for a date, you don't have one.
- **Treating Synapse Pipelines as a wholly separate product to learn from scratch.** It shares ADF's engine. The tell: if someone describes needing to relearn activities, expressions, or the designer for Synapse Pipelines, they've misunderstood the relationship — the real gaps are narrow (global parameters, some connectors), not architectural.
- **Big-bang SSIS rewrite plans.** A plan that says "we will rewrite all 200 packages in six months" ignores that some of those packages haven't been touched in years for a reason, and some are one missed edge case away from a reconciliation break. The tell: no per-package classification step, no retire option offered at all.
- **Undated lift-and-shift.** Lifting every package into Azure-SSIS IR and calling the migration "done" quietly commits the team to running two ETL technologies forever. The tell: a migration plan with a "lift" column and no decommission column next to it.
- **Clever transforms that no one else can read.** A Mapping Data Flow with deeply nested conditional splits and nine derived-column stages might be a fine technical solution and a terrible audit artifact. The tell: you're the only person on the team who can explain what a given pipeline does without opening it.
- **Treating the 45-day run history as sufficient audit trail.** It's an operational debugging window, not a compliance record. The tell: when asked "how would you prove this pipeline moved these exact rows fourteen months ago," the honest answer without a Log Analytics/audit-schema plan is "I can't."
- **Presenting cost-cutting cleverness as the win.** In this domain, the pipeline that's slightly more expensive but explainable to an auditor beats the cheaper one nobody can walk through. The tell: an architecture decision justified purely on compute cost with no mention of who has to sign off on it.

## Common misconception

> "Synapse Pipelines and Fabric Data Factory are Microsoft's attempt to replace ADF because it's being deprecated."

This gets the relationship backwards on two counts. First, ADF has no announced retirement — it remains supported, GA, and billable, and existing estates aren't being forced off it. Second, Synapse Pipelines isn't a replacement at all; it's the same orchestration engine wearing different packaging. The real, defensible story is investment migration, not deprecation: new engineering effort goes to Fabric Data Factory, evidenced by Microsoft publishing migration guidance in one direction only — toward Fabric, never back toward ADF or Synapse.

> "Lift-and-shift into Azure-SSIS IR is the end of the SSIS migration project."

Lift-and-shift is a checkpoint, not a destination. It removes the on-prem SSIS server as a dependency, but it doesn't remove SSIS as a technology the team maintains. Without a named decommission path, "lifted" quietly becomes "permanent," and the team now staffs SSIS expertise and native ADF expertise side by side indefinitely.

## Check yourself

<details><summary>What's the actual relationship between ADF and Synapse Pipelines — same product, competing products, or something else?</summary>
Same underlying orchestration engine — identical activity types, the same visual designer, the same data-flow expression language — packaged differently inside a Synapse workspace, with a handful of feature-parity gaps (no global parameters, fewer connector types). Not a competing or separate architecture.
</details>

<details><summary>What is the single strongest piece of evidence that Microsoft's investment has shifted toward Fabric Data Factory, short of an announced EOL for ADF?</summary>
Microsoft has published migration guidance for moving from ADF/Synapse Pipelines to Fabric Data Factory, and no equivalent guidance exists for the reverse direction. Nobody publishes a migration guide toward the thing they're deprecating.
</details>

<details><summary>Name the six phases of a sound SSIS-to-ADF migration methodology, in order.</summary>
Inventory → classify → architect → convert → validate → cutover.
</details>

<details><summary>Why does lifting an SSIS package into Azure-SSIS IR not fully solve the migration problem on its own?</summary>
It buys time by removing the on-prem dependency, but every lifted package is still SSIS — the team now maintains two ETL technologies (SSIS and native ADF) side by side. Without a named decommission path or date, "lifted" becomes permanent by default.
</details>

<details><summary>Why is ADF's default ~45-day run history not an acceptable audit trail for a regulated wealth-management firm?</summary>
It's built for operational debugging, not long-term compliance recordkeeping, which typically needs to span months to years. The fix is routing diagnostic settings to a Log Analytics workspace (or storage) for retention, plus a self-written audit schema recording what each run actually did.
</details>

<details><summary>What makes tie-out to the custodian file different from an ordinary data-quality check, in how it should be implemented?</summary>
It should be a pipeline-failing test, not an informational report reviewed after the fact — a pipeline that "succeeds" while its totals don't match the custodian's ground-truth file has produced a reportable discrepancy dressed up as a green checkmark.
</details>

## Terms used

- Integration Runtime — see [../dictionary.md](../dictionary.md)
- Self-Hosted Integration Runtime (SHIR) — see [../dictionary.md](../dictionary.md)
- Mapping Data Flow — see [../dictionary.md](../dictionary.md)
- Watermark — see [../dictionary.md](../dictionary.md)
- Tumbling window trigger — see [../dictionary.md](../dictionary.md)
- Global parameters — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L02-integration-runtimes.md](./L02-integration-runtimes.md) — the Azure-SSIS IR mechanics behind any lift-and-shift decision.
- [L05-transformation-options.md](./L05-transformation-options.md) — the copy-to-staging-plus-stored-procedure pattern that underlies "boring, inspectable transforms."
- [L06-incremental-loading.md](./L06-incremental-loading.md) — the idempotency and watermark mechanics that make re-runnable loads possible.
- [L07-triggers-and-scheduling.md](./L07-triggers-and-scheduling.md) — the batch window constraint that makes idempotency non-negotiable.
- [L08-cicd-and-environments.md](./L08-cicd-and-environments.md) — why Synapse Pipelines lacking global parameters is a real, not cosmetic, gap.
- [L09-monitoring-and-operations.md](./L09-monitoring-and-operations.md) — the 45-day retention limit and building an audit-grade monitoring surface.
- [../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) — the modern ELT/dbt/Airflow stack this guide deliberately contrasts against.
- [../data-privacy-pii-lifecycle/_index.md](../../data-privacy-pii-lifecycle/_index.md) — full treatment of staging-blob PII classification and retention obligations.
