---
title: "Tools & Systems: What You'll Actually Touch"
---

# Tools & Systems: What You'll Actually Touch

This is not a finance course and nothing here is investment advice — it's a map of the systems, files, and tools you'll be handed in month one, described neutrally, so you can be productive fast.

## The system landscape at a glance

Every wealth management shop is really a federation of systems that each own one slice of the truth and disagree with each other just often enough to need a reconciliation process. Here are the categories you'll meet, with well-known, neutrally-named examples in each — no rankings, no endorsements, no pricing.

| Category | What it holds | Who uses it | What engineering usually integrates with |
|---|---|---|---|
| Custody platform | Cash and securities in safekeeping; the legal record of ownership and settlement | Operations, compliance, clients (via custodian statements) | Overnight custodian files (positions, transactions, cash, prices) arriving by SFTP; sometimes a custodian API |
| Portfolio accounting / performance reporting | Positions, lots, transactions, valuations, performance results | Portfolio ops, performance analysts, advisors | The system's own database (often the one you're hired to work on); its nightly batch; its reporting outputs |
| CRM | Households, clients, contacts, relationship notes, tasks | Advisors, relationship managers | Client/household master data sync; often the source of "who owns this account" metadata |
| Rebalancing & trading | Target allocations, drift, proposed and executed trades | Traders, portfolio managers | Order files in/out; FIX messaging to venues or brokers; trade blotter for reconciliation against fills |
| Financial planning | Goals, projections, scenario models | Advisors, clients | Usually a separate silo; light integration (account balances in, plan outputs out) |
| Client portal & reporting | Rendered statements, dashboards, documents | Clients, advisors | The "one number, every screen" reporting engine (see [L07](./lessons/L07-performance-and-reporting.md)); document generation/archival |
| Data aggregation / warehouse | Consolidated positions across custodians, held-away assets, analytics | Advisors, analysts, compliance | ETL from multiple custodian feeds; usually where "the truth" gets assembled when no single system owns it |
| Billing | Fee schedules, billing runs, invoices | Finance/billing ops, advisors | Feed of average daily balances or period-end values; feed out to advisor payout and client invoicing |
| Document management | Statements, trade confirms, account agreements, KYC documents | Compliance, operations, advisors | Document generation, archival, retrieval APIs; retention policy enforcement |
| Compliance & surveillance | Trade surveillance, suitability/Reg BI checks, communications archiving | Compliance officers | Read access to trade blotter, account data, communications logs; alerting pipelines |

Recognizable product names you'll hear, stated factually and without ranking: portfolio accounting/reporting platforms such as Orion, Envestnet | Tamarac, Addepar, Black Diamond, and SS&C Advent; custody platforms such as Charles Schwab, Fidelity (National Financial Services), and Pershing; CRM tools such as Redtail and Salesforce Financial Services Cloud; rebalancing/trading tools built into Orion and Tamarac, plus standalone tools in the category; TAMPs such as Envestnet, AssetMark, and GeoWealth. Any given firm typically has one of each category, sometimes two mid-migration — and the migration itself is usually the reason you were hired.

**What this means for the batch:** your first week's real question isn't "which of these is best" — it's "which one is the book of record for positions here, and which ones are just consumers of it." Every integration you build either feeds that book of record or reads from it downstream. Get the direction of truth backwards and you'll spend months debugging phantom discrepancies.

## The data you will be handed

The heartbeat of the whole industry is a set of files that land overnight, usually by SFTP, from the custodian. You will spend more time understanding these files than any API in the stack.

- **Position file** — every account's holdings as of last night's close: security identifier, quantity, market value, and often accrued income. This is what you reconcile your derived book of record against.
- **Transaction file** — buys, sells, dividends, interest, transfers, fees — the events that happened yesterday. This is what your accounting engine posts to build up positions from scratch (see [L06](./lessons/L06-portfolio-accounting.md)).
- **Cash file** — cash balances and cash movements per account.
- **Price file** — closing prices per security, often with a source flag; this feeds valuation.
- **Corporate action file** — splits, mergers, spin-offs, dividend declarations — the events that can retroactively rewrite position history (see [L03](./lessons/L03-securities-and-identifiers.md)).
- **Demographic / cost-basis file** — client and account reference data, and cost-basis details for covered vs. non-covered lots (see [L04](./lessons/L04-positions-lots-cost-basis.md)).

Alongside custodian files: **market data feeds** (independent pricing, used to cross-check or fill gaps), **benchmark/index data** (licensed reference series for performance comparison), and **corporate action data services** (sometimes a separate vendor from the custodian, for cross-verification).

**Format reality:** many of these are still fixed-width positional files — a header record, a run of detail records, a trailer record with control totals (record count, sum of amounts). This isn't legacy laziness; it's stability. A fixed-width layout doesn't silently reinterpret a delimiter that shows up inside a field, and the trailer's control totals give you a cheap, mandatory integrity check before you trust a single row. Defensive parsing means: verify the trailer totals before processing anything, and hard-fail the whole file if they don't match — never coerce, skip, or guess your way past a malformed record.

**What arrives late, wrong, or twice:** custodian files occasionally arrive after your batch window, arrive with a stale price or a missing corporate action, or (because SFTP delivery isn't exactly-once by nature) arrive as a duplicate drop. Production ingestion has to be idempotent (reprocessing the same file is a no-op), replayable (you can rerun a specific business date), alerted (someone finds out immediately, not at quarter-end), and able to quarantine a bad file rather than partially apply it. See [L09](./lessons/L09-data-flows-and-vendors.md) for the full ingestion discipline.

**What this means for the schema:** every table populated from an overnight file should carry a `source_file_id`, the `business_date` it represents, and an ingestion timestamp — not just the data itself. When a break shows up three weeks later, "which file, which run, when" is the first question you'll be asked, and your schema should answer it without archaeology.

## The engineer's toolbox

None of this requires exotic tooling. What it requires is fluency in a few boring tools, used the way this industry actually uses them.

**A SQL client against the accounting database.**
Power move: you will spend most debugging hours here, joining positions to transactions to prices to figure out why yesterday's market value doesn't match today's expectation. Get comfortable with window functions for running balances and lag/lead comparisons across business dates.
Blind spot: the accounting database is rarely the *only* truth — it's one side of a reconciliation. A query that "looks right" against this database alone tells you nothing about whether it agrees with the custodian file.

**A real file-diff tool (not just `diff`).**
Power move: comparing today's custodian position file against yesterday's, or your derived positions against the custodian's file, line by line, field by field. A columnar/structured diff (or a quick script that parses fixed-width fields before diffing) beats raw text diff, which chokes on fixed-width files where a single shifted byte cascades into thousands of false differences.
Blind spot: a diff tells you *that* something changed, not *why* — a diff showing a changed quantity could be a real trade, a corporate action, or a bug, and only the transaction history tells you which.

**A spreadsheet.**
Power move: genuinely, operations and portfolio analysts run large parts of their daily reconciliation and break investigation in spreadsheets, and you need to be able to meet them there — export a query result, pivot it the way they would, and speak their language when a break shows up. This is also usually the fastest way to sanity-check a small sample by hand before you trust an automated process.
Blind spot: spreadsheets round, silently coerce types, and lose precision on large numbers — never let a spreadsheet be the system of record, only a working surface.

**A decimal-safe scratch environment.**
Power move: whatever language you reach for — a REPL, a notebook, a quick script — force it to use a decimal/arbitrary-precision type, not floating point, the moment money or share quantities are involved. This habit catches rounding-rule bugs before they reach production. See [../../floating-point/_index.md](../floating-point/_index.md) for why float is categorically wrong here.
Blind spot: it's easy to prototype in float "just to check the shape of the logic" and forget to swap to decimal before the real implementation — treat that swap as non-optional, not a nice-to-have.

**File-format inspection tools (hex viewer, fixed-width layout parser).**
Power move: when a file fails to parse, you need to see the raw bytes — a hex viewer catches an unexpected line-ending, an encoding mismatch, or a field that's one character too wide, all invisible in a normal text editor.
Blind spot: this only helps once you already suspect a format problem; if the file parses cleanly but is semantically wrong (right shape, wrong values), no amount of byte-level inspection will show you that — you need the control totals and the reconciliation.

**Scheduler/orchestrator visibility.**
Power move: whatever runs the nightly cycle (a workflow orchestrator, a job scheduler, a cron-like system), you need read access to its history — which step ran, in what order, how long it took, and where it failed last night — because the batch is the spine of the whole operation (see [L06](./lessons/L06-portfolio-accounting.md)) and most "the numbers are wrong" tickets start with "did last night's job actually finish."
Blind spot: a green "success" status only means the job didn't throw an exception — it says nothing about whether the reconciliation step it ran actually passed, which is why reconciliation must be a gate in the pipeline, not a status flag you trust blindly.

**Reconciliation query templates.**
Power move: a saved, parameterized query (or small set of them) that joins your book of record to the custodian's file on a match key (account, security, business date) and reports differences above a configured tolerance — built once, run every day, and the first thing you reach for when anything looks off.
Blind spot: a reconciliation query is only as good as its match key and tolerance configuration — too loose and real breaks slip through, too tight and you drown in noise from ordinary rounding. Tuning this is itself a skill, not a one-time setup.

## Setup that pays rent

A short list of things worth building in your first weeks, because they pay back every week after:

- **A reconciliation query template**, as above — parameterized by business date, account, and security, comparing your derived positions/transactions to the custodian file, with a documented tolerance and a clear "break" output format.
- **A glossary of *this firm's* local term usage.** Every shop in this industry uses the same words slightly differently — what one calls a "household" another calls a "relationship," what one calls "settled cash" another scopes differently. Capturing your firm's specific dialect in the first month, before it becomes invisible to you, is one of the highest-leverage things a new engineer can do. Keep it separate from the industry-wide [dictionary.md](./dictionary.md) — this one is local and firm-specific.
- **A data dictionary of the custodian file layout** — field-by-field, with type, meaning, and any known quirks (which fields are sometimes blank, which codes are firm-specific overrides). This turns "why did the parser choke" from an archaeology exercise into a lookup.
- **A known-breaks log** — a running record of reconciliation breaks you've seen, their root cause once found, and how they were resolved. Breaks repeat more than you'd expect (the same corporate-action edge case, the same late file), and a log turns "we've seen this before" into a five-minute fix instead of a re-investigation.

## See also

- [../data-modeling/_index.md](../data-modeling/_index.md) — the general discipline behind the Party/Account/AccountParty shapes in [L02](./lessons/L02-clients-accounts-ownership.md)
- [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md) — for the aggregation/warehouse category and general file-ingestion patterns
- [../floating-point/_index.md](../floating-point/_index.md) — why decimal, not float, for every money and quantity value in this domain
- [../background-jobs/_index.md](../background-jobs/_index.md) — general patterns behind the nightly batch cycle in [L06](./lessons/L06-portfolio-accounting.md)
- [../reading-codebases/_index.md](../reading-codebases/_index.md) — useful when your first task is figuring out which system is the book of record
