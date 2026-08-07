# Concepts — Wealth Management for Engineers

> **What this guide is.** A domain map for a working engineer who is about to build or maintain software inside a wealth management firm. It explains what the nouns mean and what each one implies for your schema, your batch, and your reconciliation.
>
> **What this guide is not.** It is not investment education and it is **not investment advice**. Nothing here recommends a security, a strategy, an allocation, a product, or a provider. Where a concept could be misread as advice, it is described strictly for the purpose of modeling data and systems. Vendors are named descriptively, as systems you will meet, with no ranking or endorsement.
>
> **Regulation moves.** Specific rules, thresholds, and retention periods change. Where this guide states a specific, it is one that was verified; everywhere else it describes the *mechanism* and tells you to check the current source. Never quote a rule number from memory in a requirements meeting.

## The engineering thesis

Most software domains are about producing a result. This one is about **proving a result**.

The defining technical discipline in wealth management is **reconciliation**: demonstrating, every single business day, that two systems which ought to agree actually do agree — your book of record against the custodian's, your positions against your transactions, your cash ledger against the cash the bank says is there — and having a defined, auditable process for the cases where they don't. Those cases are called **breaks**, and a firm is judged more by how it handles breaks than by how few it has.

Three structures fall out of that and dominate every architectural decision you will make:

1. **The overnight batch cycle.** Files arrive from custodians and market data providers in a window overnight. They are loaded, posted, valued, reconciled, and the books are closed — before advisors log in and before statements run. The window is not negotiable. It is the hardest real-time constraint in a domain that has no real-time UI requirements at all.
2. **The position / transaction / valuation triangle.** Positions must be derivable from transactions. Valuations must be explainable from positions and prices. If any leg of that triangle is maintained independently rather than derived, the triangle stops closing and you will spend your career reconciling your own system to itself.
3. **The audit trail.** Financial records are append-only in practice. You do not update a transaction; you reverse it and re-post it. You do not fix yesterday; you post an as-of correction that is visible as a correction. "Last write wins" is a data-loss bug here, not a concurrency strategy.

An engineer who internalizes those three things is immediately more useful to a wealth management team than one who knows more about distributed systems. In fact the distributed-systems instinct — favor availability, accept eventual consistency, reconcile later — is often exactly the wrong instinct, because "reconcile later" is already a staffed operational department with a service-level agreement, and your job is to give it less work, not more.

A fourth theme runs through every rung: **precision is correctness**. Money is decimal, never binary floating point. Share quantities carry fractional precision that varies by instrument type. Rounding rules are business rules, not implementation details, because a one-cent rounding difference between your system and the custodian's *is a reconciliation break* and someone will open a ticket about it. See [floating point](../floating-point/_index.md) for why, and treat any `double` in a money path as a defect.

**Companion guides.** This guide is domain knowledge; it deliberately does not teach the engineering craft it leans on. For the modeling work in Rungs 02–04, read alongside [data modeling](../data-modeling/_index.md) and [domain-driven design](../domain-driven-design/_index.md). For the storage and query side of a book of record, [relational databases](../relational-databases/_index.md), [sql-server](../sql-server/_index.md), and [query optimization](../query-optimization/_index.md). For the overnight cycle itself, [background jobs](../background-jobs/_index.md), [data engineering and warehousing](../data-engineering-warehousing/_index.md), and [reporting and analytics backend](../reporting-and-analytics-backend/_index.md). For fee calculation, [billing and subscriptions](../billing-and-subscriptions/_index.md). For the regulated-shop realities in Rung 10, [privacy and compliance law](../privacy-compliance-law/_index.md), [data privacy and PII lifecycle](../data-privacy-pii-lifecycle/_index.md), [authorization](../authorization/_index.md), and [incident response](../incident-response/_index.md).

**How to use the ladder.** Rungs 01–03 are vocabulary and shape — you can read them in an evening and stop being lost in a meeting. Rungs 04–06 are where the real modeling difficulty lives and deserve slow reading. Rungs 07–09 are the surfaces the business actually sees and buys. Rung 10 is judgment, and is the one that makes you a colleague rather than a contractor.

---

## Rung 01 — [Beginner] The Industry Map: Who Holds the Money and Who Just Has Opinions About It

**Cluster:** Registered investment advisers (RIAs), broker-dealers, custodians, trust banks and trust companies, asset managers, TAMPs, transfer agents, clearing firms — and the direction that money, securities, and instructions actually flow between them. Why Wilmington, Delaware is a trust-and-custody centre. What a "wealth management platform" is physically made of.

**Handle:** Draw the flow on a whiteboard from memory — advisor instructs, custodian holds and settles, clearing firm clears, transfer agent registers, your platform records and reports — and correctly place your employer's system inside it. When someone in a meeting says "we'll get that from the custodian," you should already know whether that is plausible.

The single most clarifying distinction in the whole industry is between the party that **holds** the assets and the party that **advises** on them. An RIA is a firm registered under the Investment Advisers Act of 1940 (or its state equivalent), owes clients a fiduciary duty, and typically charges a fee — often based on assets under management — rather than commissions. It generally does *not* hold client money. A **custodian** does: it keeps cash and securities in safekeeping, settles trades, maintains the record of ownership, and produces statements. The separation is deliberate and structural — the advisor can instruct but not abscond. Names you will meet on the custody side include Schwab, Fidelity (National Financial Services), and Pershing (part of BNY); several of them also act as **clearing firms**, handling back-office clearing and settlement on behalf of broker-dealers. A **broker-dealer** is SEC-registered and a FINRA member and executes transactions for clients or for its own account. A **transfer agent** is a separate regulated role again: it maintains the issuer's official register of holders and processes transfers and distributions. A **TAMP** (turnkey asset management platform) is an outsourced bundle — portfolio construction, trading and rebalancing, performance reporting, tax management — sold to advisory firms and billed as a fee; Envestnet, AssetMark, and GeoWealth are named examples of the category. A **trust company** is chartered specifically for fiduciary powers: it can act as trustee or executor, and often provides custody too.

Wilmington's concentration is not an accident of geography. Delaware has a long-established and sophisticated body of trust law, a specialized Court of Chancery that hears these disputes with real expertise, and a legislature that has kept trust structures flexible and durable. That legal infrastructure, plus more than a century of institutional history in the city, produced a dense local supply of trust and corporate-services expertise — the same dynamic that made Delaware the default corporate charter jurisdiction. If you are contracting into a Wilmington shop, expect trust accounts and fiduciary registrations to be first-class citizens of the data model rather than an edge case bolted on later.

**What this means for the schema.** A "wealth management platform" is rarely one system. It is a portfolio accounting engine (the book of record), a CRM, a reporting/statement generator, a trading and rebalancing tool, a billing module, and a document vault — stitched together by nightly file transfers. Your first architectural question at any new firm is not "what's the stack," it is **"which system is the book of record for positions, and which one is downstream of it?"** Every integration bug you will chase for the next year is a disagreement about that answer.

---

## Rung 02 — [Novice] Clients, Accounts, and Ownership: The Model That Gets Rewritten

**Cluster:** Households, clients, legal entities, account registrations (individual, joint, IRA and its variants, trust, custodial, corporate), beneficial ownership, advisors and reps of record, and why "one client, one account" is a schema with a twelve-month shelf life.

**Handle:** Model a family — two spouses, a joint account, two IRAs, a revocable trust, and a custodial account for a minor — such that the billing module, the statement generator, and the performance report can each ask their own question of it without a special case. Then explain to an operations analyst why the *account registration* is a different thing from the *client*.

The naive model is `Client 1—* Account`. It dies on contact with reality. A joint account has two owners. A trust account is owned by the trust, a legal entity, whose trustee may be a trust company and whose beneficiaries are people who do not own it. A custodial account is registered to a minor but controlled by an adult until an age of majority that varies. An IRA is owned by one person but has named beneficiaries who matter enormously at exactly one moment. And the firm bills, reports, and thinks in **households** — a grouping that is a business construct, not a legal one, and that changes when people marry, divorce, or die.

The shape that survives is roughly: a `Party` (person or legal entity) with a type; an `Account` with a **registration type** that encodes the legal form of ownership; and an explicit `AccountParty` relationship table carrying a *role* — owner, joint owner, trustee, beneficiary, custodian, authorized agent, interested party — plus effective dating. Households sit above accounts as a separate, mutable grouping with its own effective dates, because a household is what you bill and report on, and it must be reconstructible as of a past date when someone asks why last quarter's invoice looked different.

| Table | Key columns | The thing juniors get wrong |
|---|---|---|
| `Party` | `PartyId`, `PartyType` (person / trust / corporation / estate), legal name | Modeling only people, then discovering trusts |
| `Account` | `AccountId`, `RegistrationType`, `CustodianId`, `CustodianAccountNumber`, `OpenDate`, `CloseDate` | Treating the custodian account number as the primary key |
| `AccountParty` | `AccountId`, `PartyId`, `Role`, `EffectiveFrom`, `EffectiveTo` | Storing a single `OwnerId` on `Account` |
| `Household` / `HouseholdMember` | grouping + effective dates | Making household membership non-temporal |
| `AdvisorAssignment` | `AccountId`, `AdvisorId`, `Role`, effective dates | Assuming one advisor forever, breaking payout history |

**What this means for the schema.** Ownership is a temporal many-to-many with roles. Bake that in on day one; retrofitting it means rewriting billing, reporting, and entitlements simultaneously. It is also an authorization problem — who may *see* an account is derived from these same relationships, so this table is security-critical, not just descriptive (see [authorization](../authorization/_index.md) and [multi-tenancy](../multi-tenancy/_index.md)).

---

## Rung 03 — [Novice] Securities and Instruments: What You Are Actually Storing

**Cluster:** Instrument types (equity, fixed income, mutual fund, ETF, option, cash, alternatives), identifiers (CUSIP, ISIN, SEDOL, ticker, FIGI), the instrument master, and corporate actions as the mechanism that mutates history.

**Handle:** Explain to an analyst why you are building a cross-reference table instead of picking one identifier, and name the licensing reason CUSIP cannot simply be splashed across a public-facing API.

An **instrument master** is the reference-data table every other table points at. Its hard problem is identity. A **ticker** is assigned by a listing exchange for trading convenience and is emphatically not a stable global key — the same symbol can mean different companies at different times or on different exchanges. A **CUSIP** is a 9-character identifier for US and Canadian securities, administered by CUSIP Global Services; critically for you, it is **proprietary and licensed**, so redistributing it generally requires a licence — a fact that will surface as a legal constraint on your API design, not a technical one. An **ISIN** is the 12-character global standard, country-prefixed, and for US securities typically embeds the CUSIP. A **SEDOL** is a 7-character identifier issued by the London Stock Exchange for UK/Irish and other securities. **FIGI** is a 12-character open standard governed by the Object Management Group, with Bloomberg operating the OpenFIGI service as founding sponsor; its distinguishing practical property is that it is **openly licensed at no cost**, unlike CUSIP and ISIN.

So: no favourite. You need `Instrument` with an internal surrogate key, and `InstrumentIdentifier(InstrumentId, IdentifierType, IdentifierValue, EffectiveFrom, EffectiveTo)`. Effective dating is not optional, because identifiers change — tickers are reassigned, CUSIPs change on reorganisation — and a report run for last year must resolve last year's identifier.

**Corporate actions** are the reason this rung is harder than it looks. They divide into **mandatory** actions that apply automatically (cash dividends, stock splits and reverse splits, mergers, spin-offs, name and ticker changes, mandatory redemptions), **voluntary** actions where the holder must elect (tender offers, rights subscriptions, conversions), and **mandatory with choice** (a cash-or-stock dividend election). The engineering sting is that some of them **rewrite history**: a stock split changes the share count on every past position record if you want holdings history and per-share performance to remain coherent, and spin-offs and mergers require allocating historical cost basis after the fact.

**What this means for the batch.** Corporate action processing is a distinct nightly step with its own ordering constraints — it must run after prices load and before valuation, and a missed or late-arriving action produces a position break the next morning that looks like a data feed failure but isn't. Model actions as their own auditable records with an applied/unapplied state, never as an in-place `UPDATE` to positions, or you will never be able to answer "why did this number change?"

---

## Rung 04 — [Intermediate] Positions, Lots, and Cost Basis: Quantity Is the Easy Part

**Cluster:** Tax lots, lot relief methods (FIFO, LIFO, specific identification, average cost), wash sales, realized vs unrealized gain, the difference between a position and a holding snapshot, and why cost basis generates more support tickets than anything else in the industry.

**Handle:** Given a sequence of buys and a partial sale, produce the resulting lots and realized gain under FIFO and under specific identification, and explain out loud why the two answers differ and why the client cares.

A **position** is "this account holds this instrument, this quantity, right now." A **holding snapshot** is "as of this date, this account held this." They are different tables with different lifetimes, and conflating them is the classic first mistake — you cannot regenerate a March statement from a table that only knows today.

Underneath the position sits the **tax lot**: each acquisition creates a lot with its own quantity, acquisition date, and cost. When you sell part of a position, *which lot you sold* determines the realized gain and its holding period, and that is a choice, governed by the **lot relief method**. FIFO sells the oldest lots first. **Specific identification** lets the client or advisor designate the lot, and is the reason your API needs to accept a lot designation on the sell instruction with a deadline attached. Some brokers support LIFO or other methods; average cost is common for mutual funds. Absent a timely specific-lot instruction, brokers apply a default method — commonly FIFO, with shares of unknown acquisition date typically going first.

Brokers report cost basis to the IRS and the taxpayer on **Form 1099-B** for **covered securities** — broadly, those acquired after the phase-in that began in 2011. For **non-covered** securities the broker is not required to report basis and the burden sits with the taxpayer, which is why real production data contains positions with a null or "unknown" basis that must be displayed honestly rather than defaulted to zero. Defaulting unknown basis to zero is a real bug with a real tax consequence.

The **wash sale rule** disallows a loss when a security is sold at a loss and a substantially identical security is bought within 30 days before *or* after the sale; the disallowed loss is added to the replacement shares' basis. The verified nuance that matters to your design: **brokers are only required to track and adjust wash sales within the same account and for identical CUSIPs.** They do not track them across a client's other accounts or across merely "substantially identical" securities — that broader tracking is the taxpayer's own responsibility. If a product owner asks you to "just do wash sales across the household," you now know that you are being asked to build something beyond what the custodian file will tell you, and you should say so.

**What this means for the schema.** Lots are append-only records with adjustments posted as further records, never mutated. Quantities are decimal with generous fractional scale (fractional shares are ordinary now, and mutual funds have always carried three or more decimals). Cost is decimal money. And every lot needs provenance: which transaction created it, which corporate action adjusted it, which wash sale adjusted it. When a client disputes a gain figure — and they will — that provenance chain *is* the answer. Precision rules here are the same ones described in [floating point](../floating-point/_index.md), and the consequences are audited.

---

## Rung 05 — [Intermediate] The Transaction and Trade Lifecycle: Trade Date, Settlement Date, and the Append-Only Ledger

**Cluster:** Order, execution, allocation, confirmation, clearing, settlement, the T+1 standard, trade date vs settlement date, cancels and corrections (the "as-of" trade), and why transactions are append-only in any system that survives an audit.

**Handle:** In a requirements meeting, correctly ask "is that report trade-date or settlement-date?" before anyone else does — and be able to say what breaks if you get it wrong.

An order is placed, executed (possibly in several fills at different prices), allocated across accounts if it was blocked, confirmed, cleared, and finally **settled** — the moment cash and securities actually change hands and ownership legally transfers. The **trade date** is when the transaction is executed and agreed; the **settlement date** is when it lands. The current US standard is **T+1**: settlement occurs one business day after trade date. The SEC adopted the shortening from T+2 in February 2023 with a compliance date of **May 28, 2024**, and T+1 remains the standard. A move to T+0 is discussed as a long-term aspiration; **there is no scheduled date for it and you should not assert one.**

That one-day gap is the source of an entire genus of bugs. Between trade date and settlement date, the position exists on one basis and not the other, and the cash is committed but not moved. So every position, every cash balance, and every report is *either* trade-date basis or settlement-date basis, and it must say which. Performance reporting typically runs trade-date; cash availability for the next trade is often settlement-date. A screen that mixes them silently is not wrong once — it is wrong intermittently, which is worse.

```mermaid
flowchart LR
  A[Order placed] --> B[Execution / fills]
  B --> C[Allocation to accounts]
  C --> D[Confirmation]
  D --> E[Clearing]
  E --> F[Settlement T+1<br/>cash and securities move]
  B -.trade date.-> G[(Trade-date position)]
  F -.settlement date.-> H[(Settled position and cash)]
```
*The same trade lands in your book twice, on two different dates, on two different bases.*

Trades get cancelled and corrected. The industry mechanism is the **as-of trade**: a correction posted today that is effective as of an earlier date. It does not overwrite the original — it reverses and re-posts, leaving both visible. This is why the transaction table is append-only, why every row carries both an effective date and a posted/entry timestamp (bitemporal, in the textbook sense), and why any "edit transaction" screen is a design smell.

**What this means for the schema.** `Transaction` rows are immutable. Corrections are new rows with a link to what they reverse. Everything downstream — positions, lots, performance, fees — must be *recomputable* from the transaction stream as of any date, because an as-of correction posted in April can change your March numbers, and your March statement must be reproducible both as originally issued and as restated. If your architecture cannot express that, it will not pass an audit.

---

## Rung 06 — [Advanced] Portfolio Accounting: The Engine Room

**Cluster:** The accounting equation applied to a portfolio, market value vs book value, accruals (income, interest, dividends), cash vs accrual reporting, valuation and pricing sources, NAV, income and expense posting, and how the overnight cycle produces a set of books that balance.

**Handle:** Trace a single dividend from the corporate action announcement through accrual, payment, cash posting, and its effect on both market value and performance — and be able to say at which step the books must balance.

A portfolio is a small set of books. Every transaction has two sides: buying a security decreases cash and increases a position; a dividend increases cash and is recorded as income, not as a change in cost. **Book value** (or cost basis) is what you paid; **market value** is quantity times price today; the difference is unrealized gain. **Accruals** capture economics that have been earned but not yet paid — a bond's interest accrues daily, a declared dividend accrues between ex-date and pay date — so a portfolio's value on accrual basis differs from its value on cash basis, and reports must state which they use. **NAV** is the net asset value of the whole portfolio: assets, less liabilities, valued at a point in time.

Valuation depends entirely on the **price source**, and pricing is a first-class subsystem, not a lookup. Prices come from market data vendors and custodian files on a schedule, they arrive stale or missing, they have hierarchies of preference (primary vendor, fallback vendor, custodian, last-known), and every valuation must record *which price it used and where it came from*. "The market value on the screen doesn't match the statement" is nearly always a price-source or as-of-time disagreement, not an arithmetic error.

```mermaid
flowchart TD
  F[Custodian files arrive<br/>positions, transactions, cash] --> L[Load and validate]
  L --> P[Post transactions to ledger]
  P --> CA[Apply corporate actions]
  CA --> PR[Load prices, resolve source hierarchy]
  PR --> AC[Calculate accruals]
  AC --> V[Value positions, compute NAV]
  V --> R{Reconcile to custodian}
  R -->|balanced| C[Close the books, publish]
  R -->|breaks| B[Break queue for operations]
```
*The nightly cycle. Note that reconciliation is a gate, not a report.*

**What this means for the batch.** The cycle has a strict dependency order, a hard finish time, and a required idempotency property: reruns after a fix must produce identical results, because operations *will* fix a file at 4am and rerun. Each step needs a recorded state (loaded / posted / valued / reconciled / closed) per account per business date, so a partial failure resumes rather than restarts. This is orchestration work — see [background jobs](../background-jobs/_index.md) and [resilience and failure handling](../resilience-failure-handling/_index.md) — and the business date, not the wall clock, is the unit of work. Time zones and business-day calendars deserve deliberate attention; see [time, clocks, and timezones](../time-clocks-timezones/_index.md).

---

## Rung 07 — [Advanced] Performance and Reporting: One Number, Every Screen

**Cluster:** Time-weighted vs money-weighted (IRR) return and when each is the honest answer, benchmarks and indices, attribution at a high level, GIPS as a standards regime, the client statement and the quarterly reporting cycle, and the deceptively hard engineering of making the same number appear identically everywhere.

**Handle:** Explain to an analyst, without notes, why the advisor's performance number and the client's "how did I actually do" number can legitimately differ — and which one belongs on which report.

There are two honest ways to measure return and they answer different questions. **Time-weighted return** removes the effect of cash flowing in and out, so it measures how the *investment decisions* performed regardless of when the client added or withdrew money — it is the fair way to compare a manager against a benchmark or another manager. **Money-weighted return** (an internal rate of return) includes the timing and size of those flows, so it measures what the *client's actual money* experienced. Neither is "right"; they answer different questions, and a report that does not label which it used is misleading by omission. This is a description of measurement mechanics, not a recommendation about how to invest.

**Benchmarks** are indices used for comparison, and the engineering surprise is that benchmark data is licensed reference data with its own vendor feeds, its own effective dating, and its own rebalancing conventions. **Attribution** decomposes the difference between a portfolio's return and its benchmark's into contributing factors; at your level, know that it exists, that it is calculation-heavy, and that it is extremely sensitive to the same underlying data quality problems as everything else.

**GIPS** — the Global Investment Performance Standards, administered by CFA Institute — is a voluntary ethical framework for calculating and presenting investment performance so that prospective clients can compare firms on a like-for-like basis. The 2020 edition is the current one, covering GIPS for Firms, Asset Owners, and Verifiers, and firms across roughly fifty markets claim compliance. If your firm claims GIPS compliance, that claim reaches into your code: composite construction, calculation methodology, and the retention of supporting records become requirements with a verifier who will ask to see them.

The hardest engineering problem on this rung is banal and brutal: **the same number must be identical on the advisor dashboard, the client portal, the quarterly PDF, and the ad-hoc export.** That fails when return calculation lives in four places, or when rounding happens at different stages, or when one surface reads a live table and another reads last night's snapshot. The fix is architectural: performance is computed once per business date into an immutable results table, and every surface reads that table. See [reporting and analytics backend](../reporting-and-analytics-backend/_index.md).

**What this means for the schema.** Store computed returns, don't recompute them per request — and store them keyed by entity, period, method, and calculation version, so that when the methodology changes you can reproduce what was published before the change. Statements are documents of record: archive the rendered artifact, not just the inputs.

---

## Rung 08 — [Advanced] Fees, Billing, and Revenue: The Quietest Precision Requirement in the Codebase

**Cluster:** Advisory fee schedules (tiered, breakpoints, flat, blended), billing in advance vs arrears, average daily balance vs period-end valuation, householding and fee aggregation, fee netting and advisor payout.

**Handle:** Given a tiered schedule and a household of four accounts, compute a quarterly fee two ways — blended and marginal-tier — and explain to an operations analyst which one the firm's agreements actually specify.

Advisory fees are usually a percentage of assets under management, applied on a **schedule**. A schedule may be flat, or tiered by asset level with **breakpoints**. The subtlety that generates the most rework: a tiered schedule can be applied **marginally** (each band's rate applies only to the assets in that band) or as a **blended/effective rate** (crossing a breakpoint applies the lower rate to the whole balance). These give different answers. The client agreement decides which, and the agreement is a PDF in a vault that nobody has read since onboarding.

Then: **advance or arrears** — billed at the start of the period for the coming quarter, or at the end for the period just finished. **Valuation basis** — period-end market value, or average daily balance, which requires you to have a valuation for every single business day and therefore couples billing tightly to the correctness of the nightly cycle. **Householding** — accounts aggregated so the household's combined balance determines the breakpoint, then the fee allocated back down to accounts pro rata, which is where rounding must be handled explicitly so that the allocated parts sum exactly to the whole. **Prorating** for accounts opened or closed mid-period. **Fee netting and payout** — the firm's revenue split with the advisor or rep of record, which depends on the advisor assignment history from Rung 02 and is the reason that assignment table needed effective dates.

**What this means for the schema.** Everything is `decimal`, allocation is a deliberate largest-remainder or explicit-residual algorithm rather than naive rounding, and every calculated fee stores its **inputs and its schedule version** — the balance used, the days counted, the rate applied, the schedule identifier as of that date. When a client disputes an invoice eighteen months later, you must reproduce the calculation exactly, including a schedule that has since been amended. Billing is also the module where a silent one-cent error is not a rounding curiosity but a regulatory finding. The mechanics rhyme with [billing and subscriptions](../billing-and-subscriptions/_index.md), with a far lower tolerance for drift.

---

## Rung 09 — [Expert] Data Flows, Files, and the Vendor Landscape

**Cluster:** The custodian data feed as the platform's heartbeat, the daily file cycle and its contents, market data vendors, fixed-format and positional files that predate the web, FIX and SWIFT conceptually, and the categories of system an engineer will meet — described factually and vendor-neutrally.

**Handle:** Read an unfamiliar fixed-width custodian file layout and identify the record types, the as-of date, and the fields your loader must reject on rather than coerce. Then name which downstream step blocks if that file is late.

The custodian file is the heartbeat. Overnight, per custodian, you receive some combination of: a **position file** (what the custodian says each account holds), a **transaction file** (what happened yesterday), a **cash/balance file**, a **price file**, a **corporate action file**, and periodically account demographic and cost-basis files. Your book of record is built from transactions; the position file is what you **reconcile against**. That is the whole game — two independently derived views of the same truth, compared daily.

These files are frequently **fixed-width positional** formats with header/detail/trailer records and control totals, designed decades ago for mainframe transfer, delivered over SFTP on a schedule. Do not be snobbish about this: the control totals and record counts in the trailer are a checksum discipline that many modern JSON APIs lack. Parse defensively — a field that fails to parse must fail the file, not silently become zero, because a zero quantity that loads cleanly is far more dangerous than a file that refuses to load.

**FIX** (Financial Information eXchange) is the de facto global standard for **pre-trade and trade** messaging — orders, quotes, executions — real-time, high-volume, broker-to-broker and broker-to-venue. **SWIFT** carries **post-trade** traffic: settlement instructions, cross-border payments, custody and asset-servicing messages, corporate action notifications, in a store-and-forward paradigm. They are complementary stages of one lifecycle, not competitors. (SWIFT securities messaging has historically used ISO 15022 with an industry-wide ISO 20022 migration under way; do not quote a specific migration deadline without checking a current primary source.)

The system categories, named neutrally and without ranking: **portfolio accounting and performance reporting** (Orion, Envestnet | Tamarac, Addepar, Black Diamond, SS&C Advent); **custody and clearing** (Schwab, Fidelity/NFS, Pershing); **CRM** (Redtail is the wealth-specific recurring name; Salesforce Financial Services Cloud is a common general-purpose entrant); **trading and rebalancing**, often integrated into the accounting platforms; **data aggregation and analytics**, where Addepar positions specifically around complex and alternative holdings; and **TAMPs** (Envestnet, AssetMark, GeoWealth). Know these as names you will hear, not as options you would recommend. Avoid market-share claims — the public numbers are vendor-sourced and unreliable.

**What this means for the batch.** Every inbound file needs: an expected-arrival SLA with alerting on non-arrival, checksum/control-total validation, idempotent loading keyed on (custodian, file type, business date, sequence), quarantine for rejects rather than partial application, and a replay path. Late files are the normal case, not the exception, and your pipeline design is judged on how gracefully it degrades when the 2am file shows up at 6am. See [message queues](../message-queues/_index.md) and [data engineering and warehousing](../data-engineering-warehousing/_index.md).

---

## Rung 10 — [Master] Engineering Judgment in a Regulated Shop

**Cluster:** Reconciliation as the core discipline, the break-resolution workflow, the batch window as an immutable constraint, correctness culture and why "eventually consistent" is often the wrong answer, auditability and books-and-records obligations, PII and material non-public information, change control, and how to be genuinely useful in your first month.

**Handle:** Design a reconciliation for a new data flow end-to-end — what two sources are compared, on what key, with what tolerance, producing what break record, routed to whom, closed how — and defend the tolerance number. Then, in review, be the person who asks "what does operations see at 7am when this fails?"

**Reconciliation** is a comparison between two independently derived views: your positions vs the custodian's positions, your cash vs the custodian's cash, your transactions vs theirs. A mismatch is a **break**. A break has a lifecycle — detected, categorised (timing, pricing, missing transaction, corporate action not applied, quantity mismatch, rounding), assigned, investigated, resolved with a documented cause, closed. Aged breaks are a management metric. Note the implication: your system's job is not to be always right, it is to **surface disagreement fast, explain it richly, and make resolution cheap**. A reconciliation that reports "1,412 breaks" is worthless; one that reports "1,398 timing differences from an unsettled trade, 14 genuine" is a working system. Tolerances are business decisions — a sub-penny cash difference may be auto-closed, a single share never is — and they must be configured and audited, not hardcoded.

This is where the distributed-systems instinct must be held in check. Eventual consistency is fine for a marketing page and wrong for a cash balance that an advisor is about to trade against. The domain's answer to inconsistency is not "it will converge" but "it is a break, it is visible, and someone owns it." Design for **detectability over availability**: a system that refuses to publish an unbalanced set of books is behaving correctly.

Regulated-shop realities you should walk in already respecting. Firms are subject to **books-and-records obligations** — broker-dealers under the Exchange Act, RIAs under the Advisers Act — requiring retention of records in prescribed forms; *do not quote retention periods from memory*, ask compliance, because the specifics matter and change. RIAs owe clients a **fiduciary duty** under the Advisers Act, the highest legal standard, with duties of care and loyalty; broker-dealers are subject to **Regulation Best Interest** (compliance date June 30, 2020, still in force and an active FINRA examination priority) requiring them to act in a retail customer's best interest when making a recommendation. **Form ADV** — Part 1 structured data, Part 2 the narrative brochure disclosing fees and conflicts — is the RIA's public disclosure and is often a source of truth for what your fee module is *allowed* to do. **KYC/AML** obligations exist under the Bank Secrecy Act framework; describe them qualitatively and never invent a threshold. Client data is dense PII — names, addresses, tax identifiers, account numbers, balances — so logging discipline matters (see [data privacy and PII lifecycle](../data-privacy-pii-lifecycle/_index.md)), and where the firm touches non-public information about issuers, information barriers are a real access-control requirement, not a policy poster.

**Change control** is heavier than you are used to and mostly for good reasons: segregation of duties, no production data in lower environments without masking (see [test data management](../test-data-management/_index.md)), documented approvals, and releases scheduled around the month-end and quarter-end reporting cycles — you do not deploy the billing module during quarterly billing. Write it down; [design docs and ADRs](../design-docs-adrs/_index.md) and [engineering communication](../engineering-communication/_index.md) are load-bearing skills here because your reasoning may be read by an auditor years later.

**How to be useful in month one.** Learn the nightly cycle before you learn the codebase — get someone to walk you through last night's run, including a break. Sit with an operations analyst for a morning; they are the real users and they will hand you your backlog. Ask "trade date or settlement date?" and "which system is the book of record?" until you know the answers by heart. When you find a discrepancy, do not fix it quietly — the fact that it existed is itself information the business needs. And carry the humility that the fifty-year-old fixed-width file and the append-only ledger are not legacy cruft; they are the accumulated scar tissue of an industry that learned, expensively, that being able to prove what happened matters more than being fast.
