# Transformation Options and How to Choose

> ADF gives you four honest places to put transformation logic — pick the one where the data already lives and the people who own it already work, or you'll be explaining a surprise bill and an unreadable pipeline to two different audiences.

**Tier:** Intermediate
**Lesson handle:** Given a transformation requirement (a join + aggregate + type conversion + upsert into a SQL Server sink), you can name the two or three viable ADF-native ways to implement it, state the cost/readability/maintainability tradeoff of each in plain sentences, and default to the one an enterprise SQL Server shop would actually choose — with a specific, correct reason, not a vibe.

## TL;DR

- ADF gives you roughly four places to put transformation logic: Mapping Data Flows (visual, Spark-backed), Copy-to-staging + Stored Procedure MERGE (SQL-backed), a Databricks/Synapse notebook activity (code, Spark-backed), or an Azure Function activity (code, small bespoke logic).
- Mapping Data Flows are genuinely no-code — joins, aggregates, derived columns, pivots, surrogate keys — but every run provisions an ADF-managed Apache Spark cluster behind the scenes. You are never managing that cluster, but you are always paying for it.
- Data Flow billing is vCore-hour on that managed cluster, and it has a real floor: warm-up time, TTL-warm idle time, and forgotten debug sessions all bill, and the practical minimum footprint is around 8 vCores — so a data flow that transforms 200 rows can cost meaningfully more than one that transforms 20 million.
- The pattern most enterprise SQL Server shops actually run for relational transforms is Copy activity landing raw data in a staging table, then a Stored Procedure activity running the MERGE — readable by the DBAs who already own the target schema, testable with `EXEC` outside of ADF entirely, and running on SQL Server compute the business already pays for.
- Reach for a Databricks or Synapse notebook activity when the workload is genuinely Spark-scale or genuinely non-relational (semi-structured JSON, large-scale dedup, ML feature prep) — not as a default.
- Reach for an Azure Function activity for small, bespoke, code-shaped logic that doesn't belong in SQL or Spark at all — a vendor API call, a file decryption step, a checksum validation.
- Wrangling Data Flows (Power Query-style interactive prep) still exist in the product docs. Their future investment level is unclear — treat them as present, not as deprecated, and don't build a load-bearing pipeline around them without checking current docs.
- The decision heuristic that resolves nearly every ambiguous case: push the transform to where the data already lives and where the people who maintain it already work.

## Intuition

Picture four contractors you could call to renovate a kitchen. The first is a design-build firm that shows up with their own scaffolding, their own crew, and their own equipment truck — they can build almost anything, but the truck has a minimum call-out fee whether they're moving one cabinet or gutting the whole room, and the truck has to roll up and park before anyone lifts a hammer. That's a Mapping Data Flow: a Spark cluster ADF spins up on your behalf, does real work, and tears down — but the truck shows up and idles even for a two-cabinet job.

The second contractor is the electrician who already lives in your building, already has a key, already knows where every wire runs because they wired the place originally. You hand them a punch list and they do the work with tools they already own, using knowledge they already have. That's the Stored Procedure MERGE pattern: SQL Server compute you already pay for, executed by the DBAs who already understand the schema, in a language (T-SQL) they can read and test without touching ADF at all.

The third is a specialist you fly in for something genuinely outside normal scope — structural engineering on a load-bearing wall. Expensive to mobilize, but worth it because the electrician can't do it and shouldn't try. That's Databricks or Synapse notebooks: real Spark-scale or non-relational work that legitimately needs a distributed compute engine and a real programming language.

The fourth is the handyman for one weird, small, specific task — reprogram the garage door remote. Doesn't need a truck, doesn't need the building electrician, just needs fifteen minutes and the right tool. That's an Azure Function activity: a vendor API call, a decrypt step, a bit of glue logic.

The mistake that costs enterprise ADF shops real money is calling the design-build firm — with the truck and the minimum call-out fee — for the garage-door remote. That's what happens when a team defaults to Mapping Data Flows for a routine join-and-MERGE into SQL Server because the visual designer felt approachable, without anyone doing the arithmetic on what "no-code" actually costs to run.

## What's actually happening

### Mapping Data Flows: real Spark, hidden behind a canvas

A Mapping Data Flow is authored as a drag-and-drop canvas — source transformations, joins, conditional splits, aggregates, derived columns, pivots/unpivots, surrogate-key generation, and a sink. It looks and feels like a no-code tool, and for authoring purposes it is: you are not writing Spark code, you are wiring boxes together and writing expressions in ADF's data-flow expression language.

But a Mapping Data Flow does not execute inside the ADF service itself. It compiles down to a Spark job and executes as a pipeline activity — the "Data Flow activity" — dispatched to a scaled-out, ADF-managed Apache Spark cluster. ADF provisions that cluster on demand, runs your transformation across it, and tears it down according to a Time-To-Live (TTL) setting you configure. This is a real, current, actively-maintained execution path — the underlying Spark engine keeps receiving platform version bumps (newer Spark releases land under the hood) even while ADF's overall feature velocity elsewhere has slowed. Mapping Data Flows are not legacy; they are a live, still-invested-in transformation surface. They are just not free, and they are not instant.

The billing model, described conceptually and without dollar figures: you are billed for vCore-hours consumed by the managed Spark cluster while it exists. The rate varies by cluster type (general purpose, memory-optimized, compute-optimized) and by core count. Critically, the meter does not start only when your rows begin processing — it includes:

- **Cluster warm-up/startup time** — the minutes the cluster spends coming online before it can execute anything.
- **TTL-warm idle time** — if you set a TTL so the cluster stays warm for reuse between pipeline runs (to avoid paying startup cost on every single run), that warm-but-idle window still bills.
- **Debug sessions** — the interactive "debug" mode used while authoring a data flow spins up its own cluster session, and it is trivially easy to leave a debug session running in a browser tab and keep paying for it long after you've stopped actively working.

And there is a cost floor under all of it: the practical minimum footprint for a Data Flow cluster is around 8 vCores. That floor doesn't scale down. A data flow that joins two ten-row lookup tables and a data flow that joins two ten-million-row fact tables can be billed on roughly the same cluster-class floor if both are configured similarly — the trivial one just wastes almost all of the capacity it's paying for. This is the single most common "why is our ADF bill higher than expected" surprise in shops that adopted Data Flows enthusiastically for routine relational work.

None of this means Data Flows are a bad choice — for genuinely large-scale transforms, complex reshaping, or transformations that need to run against multiple heterogeneous sources in one pass (files, SQL, and a REST-sourced dataset all joining together, say), a Data Flow is doing real distributed-compute work that a stored procedure cannot do at all. The point is that the "no-code, drag-and-drop" framing hides a real, metered, non-trivial compute substrate underneath, and treating it as free because you didn't write any code is the trap.

### Copy-to-staging + Stored Procedure MERGE: the enterprise SQL Server default

The pattern that dominates real engagements at shops whose data already lives in SQL Server — which describes most enterprise Microsoft-stack shops, and describes Wealth Management back-office data in particular — looks like this:

1. A Copy activity moves source data, as-is or lightly filtered, into a **staging table** in the target SQL Server database (or Azure SQL / Managed Instance). No transformation happens in this step — it's a landing.
2. A **Stored Procedure activity** in the same pipeline then calls a T-SQL stored procedure that does the actual transformation logic: joins, aggregates, type casts, business rules, and — most importantly — the `MERGE` statement that reconciles the staged rows against the target table on a business key (insert new, update changed, optionally handle deletes).

Why this wins on real SQL Server engagements, concretely:

- **Readable by the people who own the schema.** A DBA or a senior developer who has never opened ADF in their life can open the stored procedure in SSMS, read the T-SQL, and understand exactly what the transform does. Nothing about the business logic is locked inside a proprietary visual canvas.
- **Testable outside ADF entirely.** You can `EXEC` the stored procedure directly against a copy of the staging table, step through it, add a `PRINT`, wrap it in a transaction and roll it back, use SSMS's query plan tooling — the full arsenal of SQL Server tooling that already exists in the shop, with zero ADF dependency for the testing loop.
- **Runs on compute the business already owns.** If the target is an on-prem SQL Server or an already-provisioned Azure SQL tier, the transform executes on capacity that is already paid for as a fixed or reserved cost. There is no incremental per-run compute meter being started specifically for the transformation step.
- **Often an order of magnitude cheaper** than doing the equivalent join/aggregate/upsert work in a Mapping Data Flow, precisely because it avoids spinning up a separate managed Spark cluster (with its vCore-hour billing and 8-vCore floor) for logic that a relational database engine — built for exactly this kind of set-based operation — was already going to do efficiently.
- **Fits the existing skill and review culture.** In a shop where the data engineering bench is really "SQL developers who also use ADF for orchestration," code review of a stored procedure diff in source control is a familiar, fast process. Code review of a Data Flow's JSON diff is not.

The tradeoff is real and worth stating plainly: a Stored Procedure MERGE approach only works cleanly when both source and target are relational and the transformation logic is expressible in set-based SQL. It is the wrong tool for genuinely non-relational shapes (nested JSON needing real unpivoting logic across variable schemas, for instance) or for transformations that need distributed compute because the data volume genuinely exceeds what a single SQL Server instance should be asked to chew through inline.

### Databricks / Synapse notebook activity: for genuine Spark-scale or non-relational work

When the transformation is legitimately beyond what a stored procedure should be asked to do — large-scale joins across billions of rows where distributed compute meaningfully outperforms a single SQL Server instance, machine-learning feature engineering, complex processing of semi-structured or unstructured data (JSON documents with wildly variable schema, log files, text) — ADF can invoke a **Databricks notebook activity** or a **Synapse notebook activity** as a pipeline step. ADF is still the orchestrator here (it triggers the notebook, passes parameters, waits for completion, and wires the result into downstream activities) but the actual transformation is real code, running on a real Spark cluster you or the platform team manage more directly than the fully-abstracted Mapping Data Flow cluster.

This is the right default when the honest answer to "could a stored procedure do this" is no — not when a Data Flow felt easier to demo.

### Azure Function activity: for small bespoke logic

For a step that is genuinely small, bespoke, and code-shaped — calling a vendor's REST API to fetch an exchange rate, decrypting a PGP-encrypted vendor file before it can be parsed, computing and validating a checksum — an **Azure Function activity** lets a pipeline invoke a purpose-built function app and use its return value. This is not a transformation engine in the Data Flow or notebook sense; it's a way to embed a small piece of custom logic that doesn't belong inside SQL and doesn't justify spinning up Spark.

### Wrangling Data Flows: present, uncertain trajectory

**Wrangling Data Flows** — a Power Query–style interactive data-prep experience inside the ADF designer, aimed at analysts doing exploratory shaping rather than engineers writing pipelines — still exists in the current product documentation. This lesson will not call it deprecated, because there is no confirmed deprecation signal as of this writing. What can be said honestly: it does not appear to be where current active investment is concentrated, and a candidate should treat it as "still present, uncertain investment level" rather than either "thriving" or "dead." If you inherit a pipeline that uses one, don't panic — but don't build new load-bearing logic on it without checking current Microsoft Learn docs for its status first.

### The decision heuristic

When the choice isn't obvious, one heuristic resolves almost every real case: **push the transform to where the data already lives, and to where the people who already maintain that system already work.**

- Data already lives in SQL Server, and the team maintaining the target schema is DBAs and SQL developers → Copy-to-staging + Stored Procedure MERGE.
- Data genuinely needs distributed compute or is genuinely non-relational, and there's a Spark/Databricks team already operating that estate → notebook activity.
- The step is a small, isolated piece of bespoke code with no natural home in SQL or Spark → Azure Function activity.
- The transformation is complex reshaping across heterogeneous sources at real scale, and no team already owns an equivalent SQL or Spark process to extend → Mapping Data Flow, with the cost floor priced in up front, not discovered on the first invoice.

## The workflow (copy this)

Deciding between the Stored Procedure MERGE pattern and a Mapping Data Flow for a concrete requirement — say, joining a daily transactions file to a positions dimension, aggregating, and upserting into a SQL Server fact table:

1. **Ask where the target lives.** If the sink is SQL Server (on-prem, Azure SQL, or Managed Instance), the Stored Procedure pattern is in play by default. If the sink is a data lake, Synapse dedicated pool at real scale, or something non-relational, weight toward Data Flow or notebook.
2. **Ask who owns the transform logic today.** If DBAs already maintain equivalent SSIS packages or stored procedures doing similar joins/merges, keep the logic in T-SQL — you inherit their review process and their trust.
3. **Build the Copy activity** that lands source rows, unmodified or lightly filtered (see [L03-copy-activity.md](./L03-copy-activity.md) for source/sink mapping and staged-copy mechanics), into a staging table scoped to this pipeline run (truncate-and-reload or a run-ID-partitioned staging table, depending on concurrency needs).
4. **Write the stored procedure** that does the real work: join staging to the dimension/reference tables already in the target database, apply business rules and type casts explicitly (don't rely on implicit conversion — see the type-mapping hazards in L03), and end with a `MERGE` statement keyed on the business key.
5. **Add a Stored Procedure activity** to the pipeline immediately after the Copy activity, passing any needed parameters (batch/run identifiers, watermark values — see [L06-incremental-loading.md](./L06-incremental-loading.md) for the watermark-driven variant of this same shape).
6. **Test the stored procedure standalone first**, in SSMS, against a snapshot of the staging table, before wiring it into the pipeline — this is the whole point of the pattern: you get a fast, ADF-free test loop.
7. **If, during design, you find the join/aggregate genuinely can't be expressed cleanly in set-based SQL** (deeply nested JSON reshaping, a machine-learning scoring step, volumes that make single-instance SQL Server processing impractical), that's your signal to reconsider — evaluate a Mapping Data Flow or notebook activity instead of forcing it into T-SQL.
8. **If you do reach for a Mapping Data Flow**, set the TTL deliberately (not left at a default you haven't read), close debug sessions when you step away, and size the cluster type/core count to the actual workload rather than accepting whatever the designer defaults to — treat the vCore floor as a known, budgeted cost, not a surprise.

## Produce the artifact

Build a small pipeline, `pl_transform_compare`, that implements the **same transformation twice** so you can feel the tradeoff instead of just reading about it:

- **Version A**: Copy activity landing a sample source table (a few thousand rows is plenty) into a staging table, then a Stored Procedure activity running a `MERGE` that joins staging to a reference table, computes one aggregate column, and upserts into a target table on a business key.
- **Version B**: the identical join/aggregate/upsert logic authored as a Mapping Data Flow against the same source and target.

Run both, then write down, in one page:
- The wall-clock duration of each run (including the Data Flow's cluster startup time — don't discard it as "just warm-up").
- What each authoring surface looked like to build and to review — could you hand the Data Flow's logic to a DBA who has never opened ADF and have them understand it as fast as the stored procedure?
- Where you'd point a teammate to test each in isolation, without touching ADF.

This artifact is what lets you answer "when would you use a Data Flow versus a stored procedure" in an interview with a story instead of a definition.

## Pitfalls

- **Defaulting to Mapping Data Flows because the visual designer felt approachable, for a transform that was really just a SQL join and an upsert.** The tell: the pipeline's monthly compute cost line for Data Flow activities is disproportionate to the data volumes it's moving, and nobody on the team can explain why in one sentence.
- **Leaving a Data Flow debug session open in a browser tab overnight.** The tell: a billing anomaly with no corresponding scheduled pipeline run to explain it — the debug cluster was live and billing the whole time nobody was looking at the tab.
- **Setting a long TTL "to make reruns faster" without noticing that TTL-warm time bills too.** The tell: the Data Flow activity's actual execution time is short, but the associated compute cost doesn't match — the warm window between runs is quietly eating the savings.
- **Building genuinely complex business logic inside a Mapping Data Flow's expression builder instead of a stored procedure, then discovering no one on the DBA team can review or maintain it.** The tell: every change to that logic routes through the one person who authored the original Data Flow, because nobody else can read a Data Flow diff in source control the way they can read a T-SQL diff.
- **Implicit type coercion inside a Data Flow's derived-column or join logic silently changing precision**, the same category of hazard covered for Copy activity mappings in L03 — a decimal quietly losing precision through an intermediate Spark type is just as real a defect in a Data Flow as in a Copy activity, and just as unacceptable in a Wealth Management reconciliation context.
- **Reaching for an Azure Function activity for something that's really a bulk data transformation**, because "just write some code" felt simple — Functions have execution-time and payload-size constraints that make them a poor fit for anything beyond small, bounded, per-record or per-file logic; using one to transform an entire dataset row-by-row instead of set-based SQL or Spark is a performance and maintainability trap.
- **Assuming Wrangling Data Flows are either fully deprecated or fully strategic** — neither claim is currently supportable. Building a new, load-bearing pipeline around one without checking current docs, or ripping one out reflexively because "it must be dead," are both unearned conclusions.

## Common misconception

> "Data Flows are the modern, code-free way to do transformations in ADF, so they should be the default choice over writing stored procedures."

This gets the framing backwards. "No-code to author" is not the same as "free or cheap to run" — Data Flows still spin up a real, metered Apache Spark cluster with a meaningful cost floor, warm-up time, and debug-session exposure. For the relational join-aggregate-upsert shape that dominates enterprise SQL Server ETL, the Stored Procedure MERGE pattern is usually both cheaper and more maintainable, precisely because it reuses compute and expertise the shop already has rather than introducing a new, separately-billed, separately-reviewed execution engine.

> "SSIS and stored-procedure-based transforms are the 'old way'; Mapping Data Flows are the 'new way' and therefore strictly better."

Newer is not automatically better-fit. Mapping Data Flows are a legitimate, current, still-invested-in tool for genuinely complex or large-scale reshaping — but "current" doesn't mean "correct for every transform." Choosing the transformation surface is an engineering decision driven by where the data lives and who maintains it, not a chronology of feature releases.

## Check yourself

<details><summary>Q1: A Mapping Data Flow is described as "no-code." What compute actually executes it, and what does that imply for cost?</summary>
It compiles to a Spark job and runs on a scaled-out, ADF-managed Apache Spark cluster that ADF provisions per-run and tears down according to a TTL setting. Cost implication: you're billed vCore-hours on that managed cluster — including startup/warm-up time, TTL-warm idle time, and debug sessions — with a practical floor around 8 vCores, so even a trivial data flow carries a real, non-zero cost floor.
</details>

<details><summary>Q2: Describe the Copy-to-staging + Stored Procedure MERGE pattern and name three concrete reasons enterprise SQL Server shops favor it.</summary>
A Copy activity lands source data unmodified into a staging table; a Stored Procedure activity then runs a T-SQL MERGE that joins/transforms staging against reference/target tables and upserts on a business key. Reasons: (1) readable by DBAs who already own the schema, in a language they already know; (2) testable outside ADF via a direct EXEC in SSMS; (3) runs on SQL Server compute the business already owns, avoiding a separately-metered compute engine, and is often an order of magnitude cheaper than an equivalent Data Flow.
</details>

<details><summary>Q3: When is a Databricks/Synapse notebook activity the right choice over a stored procedure, and when is an Azure Function activity the right choice over either?</summary>
Notebook activity: when the transform is genuinely Spark-scale (volumes or joins beyond what a single SQL Server instance should handle inline) or genuinely non-relational (semi-structured/unstructured data, ML feature work) — situations a stored procedure legitimately cannot do well. Azure Function activity: for small, bespoke, code-shaped logic with no natural home in SQL or Spark — a vendor API call, file decryption, a checksum — not for bulk dataset transformation.
</details>

<details><summary>Q4: Name three specific things that cause a Mapping Data Flow to bill more than its actual transformation time would suggest.</summary>
Cluster warm-up/startup time before any rows are processed; TTL-warm idle time between runs (kept warm to speed up reuse, but still billing while idle); and forgotten/left-open interactive debug sessions that keep a cluster session alive and billing after the author stopped actively working.
</details>

<details><summary>Q5: What is the current, honest status of Wrangling Data Flows, and what's the wrong thing to say about them in an interview?</summary>
Honest status: still present in current ADF documentation, with no confirmed deprecation signal — but also no confirmed strong current investment signal either. The wrong thing to say: flatly calling them "deprecated" (unverified) or flatly calling them a strategic, actively-growing feature (also unverified). The defensible answer is "present, uncertain investment level."
</details>

<details><summary>Q6: State the one-sentence decision heuristic for choosing a transformation surface, and apply it to a case where source and target are both on-prem SQL Server tables maintained by a DBA team.</summary>
Heuristic: push the transform to where the data already lives and where the people who maintain it already work. Applied: since both source and target are SQL Server and a DBA team already owns that schema and tooling, the default choice is Copy-to-staging plus a Stored Procedure MERGE — not a Mapping Data Flow — because that's where the data already lives and who already maintains it.
</details>

## Terms used

- Mapping Data Flow — see [../dictionary.md](../dictionary.md)
- Apache Spark — see [../dictionary.md](../dictionary.md)
- Time-To-Live (TTL) — see [../dictionary.md](../dictionary.md)
- vCore — see [../dictionary.md](../dictionary.md)
- Stored Procedure activity — see [../dictionary.md](../dictionary.md)
- MERGE (T-SQL) — see [../dictionary.md](../dictionary.md)
- Staging table — see [../dictionary.md](../dictionary.md)
- Databricks / Synapse notebook activity — see [../dictionary.md](../dictionary.md)
- Azure Function activity — see [../dictionary.md](../dictionary.md)
- Wrangling Data Flow — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L03-copy-activity.md](./L03-copy-activity.md) — the Copy activity mechanics (staged copy, type-mapping hazards, fault tolerance) that feed the staging step in the Stored Procedure MERGE pattern.
- [L04-control-flow-metadata-driven.md](./L04-control-flow-metadata-driven.md) — how a Stored Procedure activity's parameters get driven by the metadata-driven control-table pattern at scale.
- [L06-incremental-loading.md](./L06-incremental-loading.md) — the watermark loop that this lesson's Copy-to-staging pattern feeds into for incremental, idempotent loads.
- [L10-architecture-and-judgment.md](./L10-architecture-and-judgment.md) — where Data Flows, Databricks Workflows, and dbt sit relative to each other in the broader product/tooling landscape.
- [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) — the conceptual companion guide for ETL/ELT theory, dimensional modeling, and modern-stack transformation patterns (dbt, Airflow) not re-taught here.
- [../../cloud-cost-finops/_index.md](../../cloud-cost-finops/_index.md) — general cloud cost-management discipline that generalizes the Data Flow cost-floor lesson beyond ADF specifically.
