# Control Flow and the Metadata-Driven Pipeline

> The expression language and control activities that turn ADF from "fifty hand-built pipelines" into "one pipeline plus a table of rows" — and the ForEach parallelism trap that bites almost everyone the first time.

**Tier:** Intermediate
**Lesson handle:** Given a control table schema (`SourceTable`, `TargetTable`, `WatermarkColumn`, `IsActive`), you can sketch — on a whiteboard, no ADF in front of you — the exact parent pipeline (Lookup → ForEach → Execute Pipeline) and child pipeline signature that loads every active row, explain in one sentence why the ForEach must not run at full parallelism against a single on-prem SQL Server, and write the three or four `@`-expressions that wire the Lookup's output into the child pipeline's parameters.

## TL;DR

- **Parameters** are set once at pipeline invocation and are immutable for the life of that run — think of them as the function signature. **Variables** are mutable scratch space inside a run, changed only via the **Set Variable** (or **Append Variable**) activity.
- The expression language is JSON-embedded: a whole field is an expression when it starts with `@` (e.g. `@pipeline().parameters.TableName`); a literal string with an expression spliced inside it uses `@{...}` interpolation (e.g. `@concat('SELECT * FROM ', pipeline().parameters.TableName)` or a string literal like `"folder/@{formatDateTime(utcnow(),'yyyy/MM/dd')}/"`).
- **Lookup** reads rows (or a single value) from a source and hands them to the pipeline as activity output — it's how you get external data (a control table) into the pipeline's expression context via `@activity('Lookup1').output.value` or `.firstRow`.
- **ForEach** iterates an array (usually `@activity('Lookup1').output.value`) and runs its inner activities once per item, accessed inside the loop as `@item()` — this is the mechanical heart of the metadata-driven pattern.
- The payoff pattern: one control table in SQL, one row per table to load; a parent pipeline Lookups the table and ForEaches over the rows, invoking one parameterized child pipeline per row via **Execute Pipeline**. Onboarding table fifty-one becomes an `INSERT`, not a pull request.
- **ForEach is parallel by default** with a configurable batch count (max 50). Parallelism is a decision about how much load the *source* can absorb, not about how fast you want the pipeline to finish — twenty concurrent copies hammering one on-prem SQL Server through one self-hosted IR node is usually slower and far less predictable than a sequential loop.
- **If Condition** and **Switch** give you branching; **Until** gives you a bounded polling loop; **Web** and **Webhook** activities call out to arbitrary HTTP endpoints (Web fires-and-reads-response synchronously; Webhook waits for a callback, useful for human-approval or long-running external jobs).

## Intuition

Picture the difference between a spreadsheet you fill in by hand, row by row, and a spreadsheet with a formula in every cell that recalculates when the inputs change. L01 through L03 taught you how to build one pipeline that moves one table well — that's the hand-filled cell. This lesson is the formula.

A pipeline without control flow is a script with no variables: it does exactly the same thing every time it runs, and the only way to make it do something different is to open it and edit it. The moment you introduce **parameters**, the pipeline becomes a function — you can call the same JSON definition with different arguments and get different behavior. The moment you introduce **Lookup + ForEach**, the pipeline becomes a *program*: it can look at data at runtime and decide, based on what it finds, how many times to do something and with what inputs.

The payoff pattern this lesson builds toward is the single most valuable thing you can walk into a Wealth Management ADF shop already knowing. Most shops that haven't discovered it yet have fifty near-identical pipelines — "Load_Positions," "Load_Trades," "Load_Accounts" — each a copy-pasted clone of the last, differing only in a table name and a column list buried three activities deep. Every new source table is a full pipeline build, a code review, a deployment. The metadata-driven version collapses all fifty into one parameterized child pipeline and a SQL table with fifty rows. Table fifty-one is a single `INSERT` statement. This is the rung where you stop being someone who can build an ADF pipeline and become someone who can build an ADF *platform*.

## What's actually happening

### Parameters vs. variables — the core distinction

**Parameters** are declared on a pipeline (or a dataset, or a linked service, or a data flow) and are set by whoever or whatever invokes it — a trigger, a parent pipeline's Execute Pipeline activity, or a manual "Debug" run with values typed into a dialog. Once the run starts, a parameter's value is fixed for that run. You reference a pipeline parameter as:

```text
@pipeline().parameters.TableName
```

**Variables** are declared inside a pipeline and are mutable scratch space for that run only — they don't survive between runs and they aren't passed in from outside. You change a variable's value with a **Set Variable** activity (replace the whole value) or an **Append Variable** activity (push onto an array-typed variable, useful for accumulating a list across ForEach iterations). You read a variable with:

```text
@variables('RowCount')
```

The mental model that keeps these straight: parameters are what you're told when you're called; variables are what you remember while you're running. A common early mistake is trying to use a variable to pass a value into a child pipeline — you can't; only parameters cross a pipeline boundary. If a child pipeline needs a value the parent computed at runtime (say, a watermark it just looked up), the parent sets a variable, then hands `@variables('WatermarkValue')` in as the argument on the Execute Pipeline activity's parameter binding.

### Reading the expression language

ADF's expressions live inside JSON, and there are two distinct forms:

**A whole field is an expression.** When a JSON property's value is a string that starts with `@`, the entire value is evaluated as an expression and replaced with its result — the type of the result (string, number, array, object) becomes the type of the field. Example, a dataset parameter bound to a pipeline parameter:

```json
"TableName": "@pipeline().parameters.TableName"
```

**An expression is spliced into a larger literal.** When you need an expression's result embedded inside a bigger string — a file path, a dynamic query, a folder structure — you wrap the expression in `@{...}` inside a string that is *not* itself prefixed with a bare `@`:

```text
folder/@{formatDateTime(utcnow(),'yyyy/MM/dd')}/data.csv
```

```text
@concat('SELECT * FROM ', pipeline().parameters.TableName, ' WHERE LoadDate > ''', variables('Watermark'), '''')
```

The functions you'll reach for constantly: `concat()` for string building, `formatDateTime()` for date formatting, `utcnow()` for the current run timestamp, `coalesce()` for defaulting a possibly-null value, and — critically for the payoff pattern — the way an activity's output becomes addressable once it has run:

```text
@activity('Lookup1').output.firstRow.TableName
@activity('Lookup1').output.value
@activity('Lookup1').output.value[0].TableName
```

`.output.value` is the array of rows a Lookup returned (when *not* configured for "first row only"); `.output.firstRow` is a shortcut object for just the first row when you only expect — or only want — one. Inside a ForEach, the current item is `@item()`, and if the item is an object (a row), you drill into its columns the same way: `@item().TableName`.

### The control activities

- **Lookup** — runs a query (SQL) or reads a dataset (file, etc.) and returns either a single first row or an array of rows as JSON, available to every downstream activity in the same pipeline as `@activity('<name>').output`. This is how external metadata gets pulled into the pipeline's runtime context. It has a row-count and payload-size ceiling worth knowing about qualitatively — it's built for control-table-sized reads, not for pulling a fact table.
- **ForEach** — iterates an array (typically a Lookup's `.output.value`) and executes its inner activities once per element, with the current element addressable as `@item()`. Configurable as **sequential** or **parallel** with a **batch count** (how many iterations run concurrently) — this is where the parallelism trap below lives.
- **If Condition** — a single boolean expression branching into a True-path and a False-path of activities, evaluated once. Good for "does this table need a full load or an incremental load" style forks.
- **Switch** — a single expression evaluated against multiple discrete cases (think of it as an `If Condition` that scales past two branches) — useful when a control-table row carries a `LoadType` column with several possible values, each needing a different downstream activity chain.
- **Until** — repeats its inner activities until a boolean expression is true or a timeout is hit, evaluated after each iteration. The natural fit is polling something with eventual consistency — waiting for a vendor file to appear, or a Databricks job to report complete — where a fixed wait would be either too short (race) or too long (waste).
- **Execute Pipeline** — invokes another pipeline (with its own parameters) as a step in this one. This is the mechanism that turns "parent Lookups and ForEaches" into "child does the actual work," and it's what lets the child pipeline be reused, tested, and versioned independently of how many rows the parent's control table has.
- **Web** — makes a synchronous HTTP call and returns the response inline (a REST API call, a Logic App trigger, a status check) — the pipeline waits for the response before moving on.
- **Webhook** — calls an endpoint and then pauses the pipeline until *that endpoint* calls back to a special ADF callback URL (or times out) — the standard shape for a human-approval gate ("did a person actually check this batch before it goes downstream") or for kicking off a long-running external process that reports back on its own schedule rather than being polled.

## The workflow (copy this)

This is the sequence for standing up the metadata-driven pattern for a set of source tables that all load the same shape (full truncate-and-load, for now — L06 covers incremental watermarks on top of this same skeleton).

1. **Build the control table** in the target SQL Server (or Azure SQL) database — one row per source table to onboard, columns something like `TableId`, `SourceSchema`, `SourceTable`, `TargetSchema`, `TargetTable`, `IsActive`. Keep it boring; a DBA should be able to read it and know exactly what will run tonight.
2. **Build and parameterize the child pipeline** first, in isolation, exactly as you already know how from L03 — a Copy activity whose source dataset and sink dataset are both parameterized (`SourceSchema`, `SourceTable`, `TargetSchema`, `TargetTable` as pipeline parameters, threaded down into the dataset parameters). Debug it manually with hardcoded values for one table before it's ever called by anything else.
3. **Build the parent pipeline.** Add a **Lookup** activity pointed at the control table, query filtered to `IsActive = 1`, configured to return **all rows**, not first-row-only.
4. **Add a ForEach** activity, `Items` set to `@activity('GetActiveTables').output.value`.
5. **Inside the ForEach, add an Execute Pipeline activity** invoking the child pipeline. Bind each child parameter to the current item's column: `SourceTable` → `@item().SourceTable`, and so on for the rest.
6. **Set the ForEach's concurrency deliberately** — do not leave it on whatever the designer defaults to without thinking about it. Sequential, or a small batch count, when the source is a single on-prem SQL Server behind one self-hosted IR node (see the trap below); a higher batch count only when the source and the IR path can actually take it.
7. **Debug the parent** end to end against a control table with two or three rows before you trust it, then flip `IsActive` for the rest of the estate on once the pattern is proven.
8. **Onboarding a new table from here on is a data change, not a code change** — an `INSERT` into the control table. That sentence is the actual deliverable of this lesson.

## Produce the artifact

Build (in the ADF designer, or sketched as pipeline JSON if you don't have a subscription handy) the two-pipeline skeleton described above against a toy control table of 3-4 fake tables, and write down:

- The control table's `CREATE TABLE` statement.
- The Lookup activity's query and its "first row only" setting (off).
- The exact `Items` expression on the ForEach.
- The exact parameter-binding expressions on the Execute Pipeline activity (one per child parameter).
- One paragraph, in your own words, explaining why you chose sequential vs. a specific batch count for the ForEach, tied to a stated assumption about the source (e.g., "on-prem SQL Server, single self-hosted IR node, business also runs OLTP traffic against it during the batch window — sequential, or batch count 2-3 at most").

If you can produce those five things without looking anything up, you own this rung.

## Pitfalls

- **Treating ForEach parallelism as a free speed dial.** ForEach defaults to parallel execution with a configurable batch count (up to 50). Cranking it up looks like a win in a demo against a cloud source with plenty of headroom, and looks like a disaster against a single on-prem SQL Server: twenty simultaneous Copy activities all queue for the same connection pool, the same disk I/O, the same self-hosted IR node's concurrent-job ceiling (see L02), and the same locks. The result is often slower *and* less predictable than running them one at a time — you get random timeouts on some iterations and inconsistent per-table durations run to run. The tell: pipeline duration varies wildly between runs with the same data volume, and the on-prem DBA starts asking why SQL Server's wait stats spiked at 1am. The fix isn't "more parallelism," it's asking how much concurrent load the source can actually absorb and setting the batch count to that number, not to "however fast ADF will let me go."
- **Confusing `.output.value` with `.output.firstRow`.** Grabbing `firstRow` when you meant to iterate the whole result set silently gives you a pipeline that only ever processes one row — no error, just quietly wrong, and it can pass a Debug run against a one-row test table without anyone noticing.
- **Forgetting that variables don't cross pipeline boundaries.** A child pipeline cannot read a parent's variable directly; the parent has to explicitly hand the value across as a parameter on the Execute Pipeline activity. Missing this shows up as an expression that resolves to null in the child with no obvious reason why.
- **Building "one big pipeline with fifty Copy activities" instead of the metadata-driven pattern**, because it feels more concrete and typing fifty near-identical Copy activities feels like "just getting it done." This is the exact anti-pattern the payoff pattern exists to kill, and it's the single most common thing a competent-but-inexperienced ADF builder does on their first real project.
- **Using Wait activities where an Until belongs**, or vice versa. A hardcoded Wait guessing at how long a vendor file takes to land either races (too short, sometimes) or wastes the batch window (too long, always). An Until polling a condition is the honest version of "wait until this is actually true."
- **Letting a Switch or If Condition silently swallow an unexpected value.** If a control table's `LoadType` column ever contains a value nobody wrote a Switch case for, know exactly what the default/no-match path does — if it's "do nothing and report success," that's an invisible skipped load in a regulated shop, discovered three weeks later during a reconciliation break.
- **Overloading the Lookup activity as a data-mover.** Lookup is metadata plumbing, not a bulk-transfer mechanism — it has a payload/row-count ceiling that will bite you if you point it at anything bigger than a control table or a small reference set.

## Common misconception

> "A variable and a parameter are basically the same thing, just different UI panels — I'll use whichever one is closer to where I'm typing."

They are not interchangeable, and the distinction is exactly the immutable-vs.-mutable line: a parameter is fixed for the run once the pipeline starts (set by whoever invoked it), a variable is the only thing you can change *during* the run. Reach for a parameter when a value must come from outside the pipeline (a caller, a trigger). Reach for a variable when the pipeline itself needs to compute or accumulate something as it goes (a row count, a running watermark, an array built up across ForEach iterations with Append Variable).

> "More parallelism in ForEach is strictly better because it means the pipeline finishes faster."

Parallelism is a resource-allocation decision about the *source system*, not a lever on the pipeline's own speed. A cloud-native, horizontally scalable source can often absorb high concurrency happily. A single on-prem SQL Server serving other traffic through one self-hosted IR node cannot, and pushing concurrency past what it can serve makes the pipeline both slower and less predictable — the opposite of the intended effect.

## Check yourself

<details><summary>You need to pass a value the parent pipeline just looked up into a child pipeline via Execute Pipeline. Do you use a parameter or a variable for the hand-off, and why?</summary>

A parameter. Variables are pipeline-local and don't cross a pipeline boundary — you'd set a variable in the parent to hold the computed value, then bind that variable's value (`@variables('X')`) to a *parameter* on the Execute Pipeline activity, because parameters are the only thing a child pipeline can receive.

</details>

<details><summary>Write the expression that would embed today's date, formatted as yyyy/MM/dd, inside a larger folder-path string literal.</summary>

`folder/@{formatDateTime(utcnow(),'yyyy/MM/dd')}/` — note the `@{...}` interpolation form, used because the whole value is a literal string with an expression spliced inside it, as opposed to a field whose entire value is one bare `@`-prefixed expression.

</details>

<details><summary>Your ForEach's Items field reads `@activity('Lookup1').output.value` and inside the loop you reference `@item().SourceTable`. What would break if the Lookup activity had "First row only" checked?</summary>

`.output.value` wouldn't exist in the shape ForEach expects (or the ForEach would only ever see a single implicit item depending on how it's wired) — "First row only" returns a single-row object via `.output.firstRow`, not an array, so the ForEach would fail to iterate a proper list, or would silently process only one row instead of the whole control table.

</details>

<details><summary>Why would twenty concurrent Copy activities through one self-hosted IR node against one on-prem SQL Server likely be slower than running them sequentially?</summary>

Because parallelism at the ADF layer doesn't create more capacity at the source — the twenty copies all contend for the same SQL Server connection pool, disk I/O, and locks, and for the self-hosted IR node's own concurrent-job ceiling (L02). The result is queuing, timeouts, and lock contention rather than genuine concurrent throughput, making total wall-clock time worse and run-to-run duration far less predictable than a modest batch count or sequential execution.

</details>

<details><summary>A control table row has a `LoadType` column that should route to different downstream activities per value. Which control activity fits, and what's the risk if you build it carelessly?</summary>

Switch, branching on `@item().LoadType`. The risk is an unhandled value falling through to a default path that does nothing and still reports pipeline success — an invisible skipped load that surfaces later as a reconciliation break rather than as a pipeline failure anyone would have noticed that night.

</details>

<details><summary>You want a pipeline to pause until a vendor confirms (via callback) that a manual review is complete, rather than polling on a timer. Which control activity is built for this, and how does it differ from Web?</summary>

Webhook. A Web activity makes a synchronous call and returns as soon as it gets an HTTP response; a Webhook activity calls out and then *waits* — the pipeline stays paused until the called system calls back to ADF's own callback URL (or a timeout is hit) — the right shape for human-approval gates or long-running external processes that report back on their own schedule.

</details>

## Terms used

- Parameter — see [../dictionary.md](../dictionary.md)
- Variable — see [../dictionary.md](../dictionary.md)
- Lookup activity — see [../dictionary.md](../dictionary.md)
- ForEach activity — see [../dictionary.md](../dictionary.md)
- Execute Pipeline activity — see [../dictionary.md](../dictionary.md)
- Self-hosted integration runtime (SHIR) — see [../dictionary.md](../dictionary.md)
- Control table — see [../dictionary.md](../dictionary.md)

## Going deeper

- [./L02-integration-runtimes.md](./L02-integration-runtimes.md) — the self-hosted IR concurrency ceiling that makes the ForEach parallelism trap real, not theoretical.
- [./L03-copy-activity.md](./L03-copy-activity.md) — the Copy activity this lesson's child pipeline wraps and parameterizes.
- [./L05-transformation-options.md](./L05-transformation-options.md) — what the child pipeline does once the row has landed, and how to choose where transformation logic lives.
- [./L06-incremental-loading.md](./L06-incremental-loading.md) — builds directly on this skeleton, adding a watermark column to the control table and a Lookup-driven incremental loop.
- [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) — the conceptual companion guide for ETL/ELT theory this lesson deliberately does not re-teach.
- [../../error-handling-discipline/_index.md](../../error-handling-discipline/_index.md) — general discipline behind the "unhandled Switch case fails silently" pitfall above.
