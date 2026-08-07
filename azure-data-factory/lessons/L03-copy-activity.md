# The Copy Activity in Earnest

> Past the demo, the Copy activity is the workhorse of every ADF factory — and the place where a quiet type coercion turns into a reportable defect at a wealth management firm.

**Tier:** Novice
**Lesson handle:** Given a source table with a `decimal(18,4)` positions column and a destination you don't control the DDL for, you can name the exact failure mode if the sink type-maps that column to a float, explain why ADF won't raise an error for it, and describe the staged-copy + bulk-load path you'd configure to move a multi-million-row nightly file into a SQL-family sink without falling back to row-by-row inserts.

## TL;DR

- The Copy activity moves data from a source dataset to a sink dataset. That's the entire job description — no transformation logic lives here beyond column mapping and type coercion.
- **Implicit mapping** (by column name) is the default and is fine for stable, well-known schemas. **Explicit column mapping** is the correct default for anything the business will reconcile against, because it fails loudly on drift instead of silently on drift.
- Type mapping between source and sink is negotiated per connector pair, and a **narrowing conversion — most dangerously `decimal` to `float` — can succeed with data loss and no error.** That's a precision bug your monitoring will not catch unless you go looking for it.
- **Staged copy** lands data in an interim Blob/ADLS location so the sink can use its own bulk-load path (PolyBase or `COPY INTO` for Synapse SQL-family sinks) instead of row-by-row inserts. This is a mechanism you configure, not a feature that turns on by itself.
- **Parallelism and Data Integration Units (DIUs)** are the two throughput knobs. Turning them up doesn't help once the bottleneck moves to the source system's ability to hand you rows — and on an on-prem SQL Server behind a self-hosted IR, that ceiling arrives fast.
- **Fault tolerance / skip-and-log settings** are a business decision disguised as a technical checkbox: fine for a marketing feed where 12 bad rows out of 400,000 is noise, unacceptable for a positions file that must foot to a custodian statement to the penny.
- Binary copy moves files byte-for-byte with no schema awareness (fastest, dumbest); tabular copy understands rows and columns and is where all the mapping and type hazards above actually live.

## Intuition

Picture a moving crew hired to move furniture from one house to another. **Binary copy** is the crew that shows up, doesn't care what's in the boxes, and just moves boxes — fast, cheap, zero risk of "improving" anything, because they never open a box. That's fine for a couch. It is not fine when what you're moving is a filing cabinet full of numbered folders that need to land in the *same* numbered slots at the other end.

**Tabular copy** is the crew that unpacks each box, reads the label on every item, and re-shelves it at the destination according to some scheme. Implicit mapping is: "put it wherever the shelf has the same label as the box." That's usually right, and it's fast to set up. But if the destination shelving unit was relabeled last week and nobody told you, your grandmother's china ends up in a shelf that quietly resizes it to a slightly-off shape — no alarm goes off, because from the mover's point of view a china cabinet is a china cabinet and the resize is *within tolerance*. That resize is exactly what happens when a `decimal(18,4)` maps into a `float(53)` sink column: the numbers still look like numbers, ADF completes the run with green checkmarks, and three weeks later reconciliation flags a nine-cent-off cost-basis figure that nobody can explain until someone diffs the DDL.

Staged copy is the loading-dock trick a moving company uses for a container full of identical boxes: instead of walking each box up three flights of stairs one at a time (a row-by-row `INSERT`), they land the whole container on the driveway (Blob/ADLS staging) and then use the building's own freight elevator that's built for pallets (PolyBase / `COPY INTO`) to bulk-load the lot in one motion. It's a two-hop trip that's dramatically faster than a thousand one-hop trips, because the loading dock and freight elevator exist specifically to avoid the person-carries-one-box model.

DIUs and parallelism are how many moving trucks and how many workers per truck you dispatch. More trucks help only while the *house being emptied* can produce boxes as fast as the trucks can take them. Past that point, adding trucks just means trucks idling in the driveway — the bottleneck moved to the source, and no amount of sink-side throughput fixes a source-side ceiling.

## What's actually happening

### The shape of a Copy activity

A Copy activity always has exactly one **source** (pointing at a dataset backed by a linked service) and one **sink** (same, on the destination side). Between them sit, at minimum:

- a **mapping** — implicit or explicit — that decides which source column/field lands in which sink column/field
- **type conversion**, driven by each connector's documented source-type-to-sink-type conversion matrix
- optional **settings**: fault tolerance, staged copy, parallelism/DIU, and format-specific options for binary vs. tabular movement

None of this is "transformation" in the L05 sense (joins, derived columns, aggregates). Copy activity logic is strictly: read rows/fields from here, optionally rename/reshape/retype them one-for-one, write rows/fields there.

### Implicit vs. explicit mapping

**Implicit mapping** means you configure nothing — ADF matches source fields to sink fields by name (case-insensitive), and for tabular-to-tabular copies it falls through to ordinal position if names don't line up cleanly, depending on the connector. This is genuinely fine for the common case: a fixed, versioned schema copying from one known system to another known system where both sides are under change control together.

**Explicit column mapping** means you author the source-to-sink field list yourself in the Copy activity's mapping configuration (visually in the designer, or as an explicit `mappings` array in the underlying JSON). The value isn't stylistic — it's a fail-fast property. With implicit mapping, if the source drops a column, renames one, or a new column shows up that happens to share a name with something unexpected on the sink side, the pipeline can still succeed, silently moving the wrong data into the wrong place or leaving a sink column null. With explicit mapping, a name in your mapping that no longer exists on the source or sink surfaces as a real activity failure — you get a `SUCCESS` you can trust or a `FAILED` you can triage, not a green checkmark hiding a landmine.

For a wealth management shop specifically: any pipeline whose output feeds reconciliation, regulatory reporting, or client-facing statements should default to explicit mapping. The extra ten minutes of authoring cost buys you the property that schema drift becomes a pipeline failure at 1am instead of a discrepancy discovered at quarter-end.

### The type-mapping hazard, in full

Every ADF connector pair documents (or at least implies through its behavior) a conversion table: which source data types are compatible with which sink data types, and what happens on conversion. The dangerous zone is **narrowing numeric conversions** — a source `decimal(38,10)` or SQL Server `decimal(18,4)` landing in a sink column typed as `float`/`double`, or a sink whose schema was auto-generated to a looser type than the source's true precision.

Why this matters: `float` and `double` are binary floating-point types that cannot represent every decimal value exactly — the classic 0.1 + 0.2 problem, just at a scale most people don't notice until money is involved. A `decimal` value like `1234567.8901` copied into a `float` sink can come back as `1234567.8900999999` or similar. The Copy activity does not throw an error for this. From ADF's perspective the conversion *succeeded* — a valid decimal converted to a valid float. There's no data-quality gate in the base Copy activity checking "did this round-trip losslessly." The row count matches, the activity is green, and the discrepancy is now living silently in a downstream table waiting for someone doing a penny-level tie-out to notice the numbers don't foot.

This is precisely the kind of defect that reads as "a bug" to an engineer and reads as "a reportable control failure" to a compliance officer at a regulated firm, because positions, NAV, and cost-basis figures are exactly the numbers regulators and auditors expect to reconcile exactly. The fix isn't a Copy-activity setting — it's discipline: know the sink schema before you build the pipeline (don't let ADF or a downstream tool auto-create sink tables from inferred types), match precision/scale deliberately, and treat any sink DDL you don't control as something to verify, not assume.

### Staged copy and why bulk load exists

By default, a tabular Copy activity writing to a database sink can insert data using the sink's native insert mechanism — which for many connectors means batched `INSERT` statements. That works, but it does not scale to enterprise nightly-batch volumes: a custodian positions file with several million rows, inserted row-by-row (or even in modest batches), spends most of its wall-clock time on transaction log overhead and network round-trips rather than actual data transfer.

**Staged copy** changes the path: instead of writing source data directly into the sink table, ADF first lands the data in an interim storage location — Blob storage or ADLS — in a landing format (commonly compressed text or Parquet-family). Once staged, the sink side pulls from that staged data using its own **bulk-load mechanism**: for SQL Server family and Synapse SQL-family sinks, this is **PolyBase** or **`COPY INTO`** (the modern, simpler successor Microsoft steers new work toward for Synapse SQL pools). Both bypass row-by-row insert semantics entirely — they treat the staged files as an external, bulk-ingestible data source and load them as sets, which is an order-of-magnitude-class difference in throughput for large volumes.

The mental model: staged copy exists because moving from an arbitrary source (an on-prem SQL Server behind a SHIR, a SaaS API, a flat file) directly into a bulk-load-capable sink isn't always possible — the bulk-load path usually expects to read from a specific staging shape (blob/ADLS) it's built to consume efficiently. Staging is the adapter that lets any source take advantage of a sink's fast-path loader.

### Parallelism and DIUs — throughput knobs, not free wins

**Data Integration Units (DIUs)** are ADF's abstracted unit of compute power (CPU, memory, network) allocated to a single Copy activity run on the Azure Integration Runtime. You can let ADF auto-determine DIUs or set them explicitly within the supported range for that connector pair. More DIUs generally means more parallel read/write threads and higher achievable throughput — *up to the point where something else becomes the constraint.*

**Parallelism** in Copy activity context (distinct from the ForEach-level parallelism covered in L04) refers to how many concurrent read/write operations the activity itself issues against source and sink — partitioning the copy across multiple concurrent streams where the connector and data shape support it (e.g., partitioned reads off a SQL table).

The trap for someone new to ADF: treating DIUs like a universal "make it faster" dial. They don't help once the bottleneck is upstream of ADF's own execution. The clearest case is a single on-prem SQL Server behind a self-hosted IR (L02): that source server has a finite number of connections, a finite amount of I/O bandwidth, and — in a financial shop — its own OLTP workload it's trying to serve during business-adjacent hours. Cranking DIUs and parallelism on the Copy activity in that scenario doesn't make the source server produce rows any faster; it just means ADF opens more connections against a server that was already the constraint, which can make things *worse* — contention, timeouts, or an angry DBA whose reporting queries just got starved. The throughput ceiling in an enterprise ADF estate is very often "how fast can the source system hand us rows," not "how much compute did we throw at the Copy activity." Tune DIUs and parallelism with the source's actual capacity in mind, not as a reflexive first response to a slow run.

### Fault tolerance and skipped-row logging: a business decision wearing a technical hat

Copy activity fault-tolerance settings let you configure what happens when individual rows fail — a type conversion error, a constraint violation, a malformed record. The options generally boil down to: fail the whole activity on the first bad row, or skip incompatible rows (optionally logging which rows were skipped and why to a specified location) and let the rest of the copy succeed.

This setting *looks* like an engineering knob. It is actually a business-risk decision, and the correct answer depends entirely on what the data represents:

- A marketing engagement feed where a handful of malformed email-click records get skipped out of half a million rows: skip-and-log is exactly right. Blocking the whole pipeline over 12 unparseable rows in a non-critical feed is worse than losing them.
- A custodian positions file that must reconcile to the penny against an external statement: skip-and-log is a silent failure mode dressed as success. If three rows out of forty thousand get silently dropped because of a bad date format, the pipeline goes green, the load "completes," and the positions table is now wrong in a way nobody will notice until it fails a downstream tie-out — at which point the investigation starts from zero, because the pipeline's own run history says everything succeeded.

The engagement takeaway: never accept a default fault-tolerance setting without asking "what does a skipped row mean for this specific feed, and who is accountable if it happens silently." For anything that has to reconcile, fail loud, log everything, and make the skip count itself a monitored metric (L09) rather than a buried log file nobody reads.

### Binary copy vs. tabular copy

**Binary copy** treats the source as an opaque byte stream and writes it to the sink unchanged — no schema is read, no mapping happens, no type conversion occurs. It's used for moving files as files: PDFs, images, arbitrary blobs, or files you intentionally don't want ADF to interpret. It's the fastest and simplest mode precisely because it does the least.

**Tabular copy** treats the source as rows and columns (or nested fields, for formats like JSON/Parquet) and is where mapping, type conversion, and every hazard discussed above lives. If your source and sink are both structured data — SQL tables, delimited files with a schema, Parquet — you're doing tabular copy, and everything in this lesson about implicit/explicit mapping and type coercion applies. The decision between the two isn't really a decision most of the time — the nature of the data dictates it — but it matters to know which mode you're in so you know whether "the copy succeeded" implies "the schema was respected" (tabular) or says nothing at all about schema (binary).

```mermaid
flowchart LR
    A[Source dataset] -->|read| B{Copy activity}
    B -->|tabular: mapping + type conversion| C[Interim staging<br/>Blob / ADLS]
    C -->|bulk load: PolyBase / COPY INTO| D[(SQL-family sink)]
    B -->|binary: byte-for-byte, no schema| E[File sink]
    F[Fault tolerance setting] -.governs.-> B
    G[DIUs + parallelism] -.throttled by source capacity.-> A
```
*Caption: one Copy activity, two very different paths depending on whether it's binary or tabular, with staging as the on-ramp to bulk load.*

## The workflow (copy this)

1. **Define source and sink datasets first**, each pointing at its linked service. Confirm you know the *actual* sink DDL — column names, types, precision/scale — before you touch the mapping tab. If the sink table doesn't exist yet and something will auto-create it from inferred types, stop and specify the DDL explicitly instead.
2. **Add a Copy activity** to a pipeline; wire in the source and sink datasets.
3. **Decide binary vs. tabular** based on what the data actually is — this is usually obvious from the source format, not a real choice.
4. **On the Mapping tab, go explicit** for anything reconciliation-sensitive: pull the source schema, pull the sink schema, and map field-by-field by hand (or generate the default mapping once and then treat it as a reviewed artifact, not a rubber stamp). For low-stakes, stable-schema copies, implicit mapping is an acceptable, faster default — just know you've made that trade.
5. **Inspect the type-conversion result for every numeric/precision-bearing column.** Specifically check any `decimal`/`numeric` source column against its sink type. If the sink type is `float`/`double`/`real`, either fix the sink DDL to a matching `decimal(p,s)` or flag it to whoever owns that schema — do not ship a pipeline that silently narrows precision on a financial column.
6. **For large tabular loads into a SQL-family sink, enable staged copy**: point it at a Blob/ADLS staging linked service and folder, and confirm the sink connector is using its bulk-load path (PolyBase / `COPY INTO`) rather than falling back to row-by-row insert.
7. **Set DIUs and parallelism deliberately, not reflexively.** Start from the source system's known capacity (how many concurrent connections/reads it can tolerate) and size up from there; don't max out DIUs as a first move, especially against an on-prem source behind a self-hosted IR.
8. **Set fault tolerance explicitly, as a documented decision**: name, for this specific feed, whether a skipped row is acceptable, and if so, where the skipped-row log goes and who reviews it. Default to "fail on first error" unless you can articulate why skip-and-log is the right call for this data.
9. **Run it, and check more than the green checkmark.** Confirm rows-read vs. rows-written counts match expectations, spot-check a precision-bearing column's actual values on both sides, and confirm the staged files (if used) landed and were consumed as expected.

## Produce the artifact

Build a two-pipeline pair against a scratch SQL Server (or Azure SQL) database you control on both ends:

1. A source table with at least one `decimal(18,4)` column holding values with real cents-level precision (e.g., a mock positions table: `AccountId`, `Symbol`, `Quantity decimal(18,4)`, `MarketValue decimal(18,4)`).
2. **Pipeline A**: Copy activity, implicit mapping, sink table auto-created or pre-created with `MarketValue` typed as `float`. Run it. Query both sides and diff the `MarketValue` values — capture at least one row where the round-trip visibly lost precision.
3. **Pipeline B**: Copy activity, explicit mapping, sink table with `MarketValue` correctly typed `decimal(18,4)`, staged copy through a Blob container, sink using the bulk-load path. Run it and confirm a lossless round-trip.
4. Write up the diff between A and B in three sentences: what broke, why ADF didn't error on it, and what config choice fixed it. That write-up — with the actual before/after values — is the artifact; it's also almost verbatim the answer to the interview question "tell me about a data-quality issue you caught in an ETL pipeline."

## Pitfalls

- **Letting the sink table be auto-created from inferred types.** Auto-generated DDL frequently picks a "reasonable-looking" type that isn't the precise type you need. The tell: nobody on the team can point to where the sink DDL came from, and the numbers "look a little off" only under close inspection.
- **Trusting implicit mapping across a schema you don't control end-to-end.** The tell: a source or sink change ships from a different team, the pipeline keeps succeeding, and a downstream consumer reports data that's subtly wrong or has unexpected nulls.
- **Treating skip-and-log as a safe default because it "keeps the pipeline green."** The tell: the pipeline's success rate looks great in monitoring, but periodic manual reconciliation keeps finding small discrepancies nobody can trace to a specific run.
- **Maxing out DIUs/parallelism on a run that's slow, without first checking source-side load.** The tell: throughput doesn't improve (or gets worse) as DIUs go up, and the DBA on the source system reports connection pressure or blocking during the pipeline's window.
- **Skipping staged copy on "just a quick load" that turns out not to be quick.** The tell: a Copy activity into a SQL sink that runs fine in dev against a few thousand rows falls over or crawls in production against millions, because row-by-row insert scales linearly-at-best while everyone assumed it'd scale like the dev test did.
- **Not checking rows-read vs. rows-written after enabling fault tolerance.** The tell: the activity reports success, but nobody configured or ever looks at the skipped-row count, so a real ongoing data-loss problem has zero visibility.

## Common misconception

> "If the Copy activity says the run succeeded, the data made it across correctly."

Success in ADF's run history means the activity completed its configured contract — read what it was told to read, wrote what it was told to write, following whatever mapping and fault-tolerance settings you gave it. It says nothing about whether a narrowing type conversion silently degraded precision, whether skip-and-log quietly dropped rows you needed, or whether implicit mapping matched the wrong columns after an upstream schema change. "Succeeded" describes the *plumbing*; it does not certify the *data*.

> "More DIUs / more parallelism always makes a Copy activity faster."

Only true up to the point where the source system's own capacity to produce rows becomes the constraint — which, for an on-prem SQL Server behind a self-hosted IR under its own OLTP load, arrives earlier than most people expect.

## Check yourself

<details><summary>Why can a `decimal(18,4)` column copied into a `float` sink column succeed with no error, and why is that dangerous specifically in a financial context?</summary>
Float/double are binary floating-point types that cannot represent every decimal value exactly, so a decimal-to-float conversion is a valid, non-erroring type coercion that can still lose precision. ADF's Copy activity only checks that the conversion is type-compatible, not that it's lossless. In a financial context — positions, NAV, cost basis — even sub-cent discrepancies are exactly the kind of thing regulators and auditors expect to reconcile exactly, so a silent precision loss becomes a reportable control failure, not just an engineering annoyance.
</details>

<details><summary>What does staged copy actually do, and why does bulk load (PolyBase / COPY INTO) need it?</summary>
Staged copy lands the source data in an interim Blob/ADLS location before the sink loads it. Bulk-load mechanisms like PolyBase and COPY INTO are built to ingest data from external staged files as a set operation, not to accept an arbitrary inbound stream row-by-row — so staging is the adapter that lets any source take advantage of the sink's fast bulk-load path instead of falling back to row-by-row inserts.
</details>

<details><summary>Your Copy activity from an on-prem SQL Server (behind a self-hosted IR) is running slower than expected. Why might increasing DIUs make no difference, or make things worse?</summary>
DIUs scale ADF-side compute/parallelism, but if the bottleneck is the source server's own capacity to produce rows — limited connections, I/O bandwidth, or contention with the source system's live OLTP workload — adding DIUs just means ADF opens more concurrent demand against a server that was already the constraint, which can increase blocking or contention rather than improving throughput.
</details>

<details><summary>When is skip-and-log fault tolerance the right choice, and when is it dangerous?</summary>
It's reasonable for lower-stakes, high-volume feeds where a small number of malformed records (a marketing/engagement feed, for example) don't materially affect downstream use and blocking the whole load over them is worse than dropping them. It's dangerous for anything that must reconcile exactly — like a custodian positions file — because it lets the pipeline report success while silently dropping rows, and the resulting discrepancy typically surfaces much later during a manual tie-out with no trail back to which run caused it.
</details>

<details><summary>What's the practical difference between implicit and explicit column mapping, in terms of failure behavior?</summary>
Implicit mapping matches source and sink fields by name (or ordinal position as a fallback) with no configuration, so schema drift on either side can silently produce wrong-column matches or nulls while the activity still succeeds. Explicit mapping requires naming every source-to-sink field pairing up front, so if a mapped field disappears from the source or sink, the activity fails loudly instead of succeeding on stale assumptions.
</details>

<details><summary>What's the actual difference between binary copy and tabular copy, and why does it matter which one you're using?</summary>
Binary copy moves bytes with no schema awareness — fast, but it never reads or validates structure, so it's used for files like PDFs/images you intentionally don't want interpreted. Tabular copy reads rows/columns (or structured fields) and is where mapping and type conversion happen — and therefore where all the precision and schema-drift hazards live. It matters because "the copy succeeded" only implies "the schema was respected" for tabular copy; for binary copy, success says nothing about content correctness at all.
</details>

## Terms used

- Copy activity — see ../dictionary.md
- Implicit mapping / explicit mapping — see ../dictionary.md
- Data Integration Unit (DIU) — see ../dictionary.md
- Staged copy — see ../dictionary.md
- PolyBase — see ../dictionary.md
- COPY INTO — see ../dictionary.md
- Fault tolerance (skip and log) — see ../dictionary.md
- Binary copy / tabular copy — see ../dictionary.md
- Linked service — see ../dictionary.md
- Self-hosted integration runtime (SHIR) — see ../dictionary.md

## Going deeper

- Previous: [L02 — Integration Runtimes](./L02-integration-runtimes.md) — the compute (especially the self-hosted IR) that a Copy activity actually runs on, and why its ceiling caps what DIUs/parallelism can achieve.
- Next: [L04 — Control Flow and the Metadata-Driven Pipeline](./L04-control-flow-metadata-driven.md) — how a single Copy activity becomes a parameterized, reusable pattern driven by a control table.
- [L05 — Transformation Options and How to Choose](./L05-transformation-options.md) — where real transformation logic belongs once data has landed via Copy, and why copy-to-staging plus a stored procedure MERGE is the common enterprise pattern.
- [L09 — Monitoring, Failure Handling, and Operations](./L09-monitoring-and-operations.md) — turning skipped-row counts and reconciliation checks into something a non-technical operations owner can trust.
- Companion guide: [data-engineering-warehousing](../../data-engineering-warehousing/_index.md) — for the general ETL/ELT theory (type systems, batch design) this lesson deliberately doesn't re-teach.
