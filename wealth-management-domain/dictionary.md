# Wealth Management for Engineers — Dictionary

This is the file to keep open during a requirements call. It is not a finance course and it is not investment advice — it never recommends a security, strategy, or allocation. It is the vocabulary of the industry's systems, described so you can model the data correctly and ask the question that shows you get it. Where a term has a consequence for a schema, a batch job, or a reconciliation, the entry ends with an **Engineering note**. Terms are grouped by domain area and alphabetical within each group. See [concepts.md](./concepts.md) for the connected narrative and [L01](./lessons/L01-industry-map.md) onward for the full lesson spine.

---

## Industry structure & roles

### Asset Manager
A firm that manages investment portfolios or pooled funds (mutual funds, ETFs, hedge funds) on behalf of investors, distinct from the advisor who sits in front of the end client. Asset managers create the products; RIAs and broker-dealers distribute and advise on them. **Engineering note:** in your data model, an asset manager is usually just an attribute of an instrument (the fund's manager-of-record), not a party with an account relationship to your client.

### Broker-Dealer (BD)
A firm registered with the SEC and a FINRA member that executes securities transactions for clients or its own account; historically held to a "suitability" standard, now also subject to Regulation Best Interest for retail recommendations. Broker-dealers can act as introducing brokers (outsourcing clearing) or clearing brokers (doing it themselves). **Engineering note:** whether your firm is a BD or an RIA changes which compliance checks and disclosures your system must enforce at trade time.

### Clearing Firm
A firm that handles the back-office clearing and settlement of trades on behalf of broker-dealers — the plumbing between "we agreed to trade" and "ownership and cash actually moved." An introducing broker outsources this function to a clearing firm; a clearing broker does it in-house. Pershing and National Financial Services are recognizable names in this category. **Engineering note:** the clearing firm is often the actual source of your settled-trade and cash-movement data, arriving as a distinct feed from the custodian's position file.

### Custodian
The entity that holds client cash and securities in safekeeping, separate from the advisor, and handles trade settlement, the legal record of ownership, and account-level reporting. Schwab, Fidelity, and Pershing are recognizable retail/RIA custodian names. The structural separation of "who advises" from "who holds" is a foundational safeguard in the industry — it is why an advisor typically cannot simply move client money. **Engineering note:** the custodian's nightly file is very often the *other* independently-derived view your books-of-record reconciliation is checked against — see [L09](./lessons/L09-data-flows-and-vendors.md).

### RIA (Registered Investment Adviser)
A firm registered with the SEC or a state securities regulator under the Investment Advisers Act of 1940 (or a state equivalent) that acts as a fiduciary and typically charges asset-based or flat fees rather than commissions. The fiduciary duty — the legal requirement to act in the client's best interest — is the RIA's defining regulatory posture. **Engineering note:** RIA fee models are usually the ones driving the billing engine in [L08](./lessons/L08-fees-billing-revenue.md) — AUM-based, tiered, billed in advance or arrears.

### TAMP (Turnkey Asset Management Platform)
A packaged, outsourced service that bundles investment management, portfolio construction, trading/rebalancing, and performance reporting for RIAs, typically billed as an AUM fee on top of what the RIA charges its own clients. Envestnet, AssetMark, and GeoWealth are recognizable names in this category. **Engineering note:** if your firm is a TAMP, you are simultaneously downstream of a custodian feed and upstream of a reporting feed to the RIAs you serve — you sit in the middle of two reconciliation chains, not one.

### Transfer Agent
The entity that maintains the official register of security holders for an issuer — who owns what, how ownership transfers, and who gets dividend/distribution payments. This is a distinct regulated role from custody or brokerage. **Engineering note:** the transfer agent's record is the ultimate legal source of truth for mutual fund and some direct-registered share ownership, separate from whatever your platform's position table says.

### Trust Company
A state- or federally-chartered entity whose core license is fiduciary/trust powers — it can act as trustee, executor, or in other fiduciary capacities, and often also provides custody. This is distinct from an ordinary bank, whose core license is deposit-taking and lending. Wilmington, Delaware's concentration of trust companies traces to Delaware's sophisticated trust law, its specialized Court of Chancery, and a century-plus institutional history (Wilmington Trust, founded 1903). **Engineering note:** a trust account registration (see Trust below) usually carries more required parties — grantor, trustee(s), beneficiary(ies) — than an individual account, and your Party/Account model has to carry all of them with roles, not just a single owner.

---

## Clients, accounts & registrations

### Account
The unit that holds positions and cash and that trades and reports are scoped to. An account has a registration type (see below) that determines its legal ownership structure and tax treatment. **Engineering note:** account, not client, is almost always the correct unit of work for position, transaction, and valuation processing — see Household below for why "client" is the wrong grain.

### AccountParty
The temporal, role-carrying relationship between a Party and an Account — the join table that says *this person or entity has this role on this account, effective this date range.* Roles include owner, joint owner, trustee, beneficiary, custodian, and authorized agent (someone with trading authority but no ownership). **Engineering note:** this relationship must be effective-dated, not a fixed foreign key — trustees change, beneficiaries are added, powers of attorney expire, and your history has to show who was authorized to do what on any past date, not just today. It is also your authorization surface: "can this person view or trade this account" is answered by querying AccountParty as of now, not by checking whether they're "the owner."

### Authorized Agent
A party granted authority (often via power of attorney) to act on an account — commonly to trade or view — without being an owner or beneficiary. **Engineering note:** authorization must be modeled as its own role with its own effective dates and its own scope (view-only vs. trading), never inferred from ownership.

### Beneficial Ownership
The economic interest in an account or asset, as distinct from the party whose name is on the legal registration (record ownership). A trust's beneficiary has beneficial ownership of trust assets even though the trustee holds legal title. **Engineering note:** reporting and tax documents sometimes need to reflect the beneficial owner rather than the account's registered owner — plan for both to be queryable from the same AccountParty structure.

### Corporate/Entity Account
An account registered to a legal entity (corporation, partnership, LLC) rather than a natural person, requiring documentation of the entity's authorized signers. **Engineering note:** the "owner" of a corporate account is itself a Party record of type Legal Entity, and its own AccountParty rows record which humans are authorized on its behalf — the model is recursive, not a special case.

### Custodial Account
An account (commonly under UTMA/UGMA statutes) held by a custodian party for the benefit of a minor, who becomes the outright owner at a statutory age. **Engineering note:** the custodian-for-a-minor role must be distinguishable in your AccountParty roles from a "custodian" in the institutional-custody sense (see Custodian above) — same word, two completely different meanings, and confusing them in code or conversation is an easy tell that you're new.

### Household
A mutable, effective-dated business grouping of related clients (typically a family) used for aggregated reporting and fee billing, but not itself a legal or custodial entity. Households are added to and split apart as families change. **Engineering note:** household must be modeled as a grouping *of* accounts or parties with its own effective-dating, never as a foreign key on Account — a rigid "one household per account" column is the single most common data model that gets rewritten within the first year, per [L02](./lessons/L02-clients-accounts-ownership.md).

### IRA (Individual Retirement Account)
A tax-advantaged retirement account registration type in the US, with variants (Traditional, Roth, SEP, SIMPLE) that differ in contribution rules and tax treatment. **Engineering note:** IRA variants are registration-type metadata on the Account, driving both contribution-limit validation and 1099-R/5498 tax-document generation — not a separate account entity.

### Joint Account
An account registration owned by two or more parties, commonly with rights of survivorship, meaning ownership passes automatically to the surviving owner(s) rather than through probate. **Engineering note:** joint ownership means two-plus AccountParty rows with role "owner" and equal (or specified) standing, both of whom need independent authorization checks — not one owner plus a linked "secondary."

### Party
An abstract entity — a natural person or a legal entity (trust, corporation, partnership) — that can hold roles on accounts. Modeling Party as its own table, separate from Account, is what lets the same underlying model represent an individual, a trust, and a corporation without three separate schemas. **Engineering note:** this is the shape that survives, per [L02](./lessons/L02-clients-accounts-ownership.md):

```
Party            (party_id, party_type: individual|entity, name, tax_id, ...)
Account          (account_id, registration_type, opened_date, ...)
AccountParty     (account_id, party_id, role, effective_from, effective_to)
Household        (household_id, name, effective_from, effective_to)
HouseholdMember  (household_id, party_id, effective_from, effective_to)
```

### Registration Type
The legal ownership category of an account — individual, joint, IRA (and its variants), trust, custodial, corporate — that determines which parties and roles are required and how the account is taxed. **Engineering note:** registration type should drive validation rules (which AccountParty roles are required or forbidden) via configuration, not via a hardcoded switch statement per type, because new registration types appear over time.

### Rep of Record
The advisor or registered representative officially assigned to an account for compensation and servicing purposes — distinct from any other advisor who might also interact with the client. **Engineering note:** rep of record must be effective-dated on the account (advisors change, teams reorganize) because fee billing and payout calculations in [L08](./lessons/L08-fees-billing-revenue.md) depend on knowing who was rep of record on each historical business date, not just today.

### Trust
A legal arrangement in which a grantor transfers assets to a trustee to hold and manage for the benefit of one or more beneficiaries, governed by a trust document and (for many US trusts of institutional scale) often administered under favorable trust-law jurisdictions like Delaware. **Engineering note:** a trust account typically needs grantor, trustee(s) (who may change), and beneficiary(ies) (who may have partial or contingent interests) all represented as distinct AccountParty roles with their own effective dates — this is usually the registration type that most stresses a naive account-ownership model.

---

## Instruments & identifiers

### Corporate Action
An event initiated by an issuer that affects an outstanding security and, depending on type, may require or invite a shareholder response. See Mandatory, Voluntary, and Mandatory-with-Choice below. **Engineering note:** corporate actions are the reason position history is not simply append-only from trades — some of them (splits, restatements) require going back and adjusting historical share counts and cost basis, which is why lots need full provenance of *what* adjusted them (see Tax Lot in the next section).

### CUSIP
A 9-character alphanumeric identifier for US and Canadian securities, assigned and administered by CUSIP Global Services (operated by FactSet under agreement with the American Bankers Association). It is a licensed, proprietary identifier — redistributing CUSIP data generally requires a license. **Engineering note:** because it's licensed, some vendor feeds substitute or mask CUSIPs; never assume it's freely available to display or export without checking your firm's licensing terms.

### ETF (Exchange-Traded Fund)
A fund that holds a basket of securities and trades on an exchange like a single equity, with intraday pricing (unlike a mutual fund, priced once daily). **Engineering note:** ETFs need the same identifier, pricing, and corporate-action handling as equities, but the fund's own name and category still need to flow from the instrument master, not be inferred from the ticker.

### FIGI (Financial Instrument Global Identifier)
A 12-character identifier, an open standard governed by the Object Management Group, with Bloomberg operating the OpenFIGI service as founding sponsor. Unlike CUSIP and ISIN, FIGI is openly licensed at no cost. **Engineering note:** FIGI is the identifier you can freely embed in open-source tooling, test fixtures, or documentation without a licensing conversation — CUSIP and ISIN generally are not.

### Instrument Master
The system of record for every security a firm can hold or trade, storing type, identifiers, and static/reference attributes (maturity, coupon, share class, etc.), independent of any position or price. **Engineering note:** the instrument master should be a shared reference table keyed by an internal surrogate ID, with all external identifiers (CUSIP, ISIN, SEDOL, FIGI, ticker) hanging off it via a cross-reference table — never let position or transaction rows carry a "favorite" identifier directly, because that identifier can change.

### Instrument Types
The broad categories a position or transaction can be in: equity, fixed income (bonds), mutual fund, ETF, option, cash, and alternatives (private equity, real estate, hedge funds, etc.). **Engineering note:** each type has materially different pricing, valuation, and corporate-action logic, so instrument type is usually a discriminator driving which subsystem handles a given security, not just a display label.

### ISIN (International Securities Identification Number)
A 12-character identifier, the dominant global standard, incorporating a country code plus (for US securities) typically the CUSIP embedded within it, issued via national numbering agencies. **Engineering note:** because a US ISIN typically contains the CUSIP, a naive parser can be tempted to derive one from the other — resist that and keep both as independently maintained cross-reference rows, since the containment relationship isn't guaranteed for every jurisdiction.

### Mandatory Corporate Action
A corporate action applied automatically with no shareholder choice: cash dividends, stock splits and reverse splits, mergers, spin-offs, ticker or name changes, and mandatory redemptions. **Engineering note:** these must process without any human election step in the batch, but splits, spin-offs, and mergers are exactly the ones that retroactively rewrite historical share counts and cost-basis allocations — see Tax Lot.

### Mandatory-with-Choice Corporate Action
A corporate action that is compulsory but lets the shareholder choose the form of the outcome, most commonly a cash-or-stock dividend election. **Engineering note:** unlike a pure mandatory action, this needs an election-capture step with a deadline and a default outcome if no election arrives — structurally closer to Voluntary below than to Mandatory.

### Mutual Fund
A pooled investment vehicle priced once per day at its net asset value (NAV) per share, as opposed to an ETF's continuous intraday pricing. **Engineering note:** mutual fund positions typically settle and price on a different cycle than equities, and your valuation subsystem needs to know which pricing cadence applies per instrument type.

### SEDOL (Stock Exchange Daily Official List)
A 7-character identifier for UK, Irish, and other securities, issued by the London Stock Exchange. **Engineering note:** if your firm holds any non-US securities, expect SEDOL to show up in vendor feeds alongside CUSIP/ISIN — your cross-reference table needs to accommodate all of them per instrument, not assume US-only identifiers.

### Ticker
A short alphanumeric symbol assigned by the listing exchange for trading purposes. Unlike CUSIP, ISIN, SEDOL, or FIGI, a ticker is not globally unique — the same ticker can mean different companies on different exchanges, or the same company at different times. **Engineering note:** never use ticker as a primary or foreign key for an instrument; it is a display convenience and a search aid, sourced from the effective-dated cross-reference table like every other identifier.

### Voluntary Corporate Action
A corporate action requiring an active shareholder election to participate: tender offers, rights subscriptions, optional stock/cash dividend elections, and conversions. No action means no participation (or a defined default, often "do nothing"). **Engineering note:** voluntary actions need an explicit election workflow with an audit trail of what was elected and when — silently defaulting a client's intent is a compliance problem, not just a UX one.

---

## Positions, lots & cost basis

### Average Cost
A lot relief method that treats all shares of a security as fungible for cost-basis purposes, using the average purchase price across all lots rather than tracking specific lots individually. **Engineering note:** average cost changes your data model's shape — you can track it as a single running aggregate per position rather than per-lot, but you lose the ability to selectively harvest specific lots, so make sure the account's actual relief method is stored and honored, not assumed.

### Basis Reporting (Form 1099-B)
The IRS requirement that brokers report cost basis to both the IRS and the taxpayer, for "covered securities," on Form 1099-B. **Engineering note:** basis reporting obligations are per-security-type and per-acquisition-date rules baked into your lot records — see Covered vs. Non-Covered Security below.

### Cost Basis
The original value of a security position for tax purposes, used to calculate gain or loss on sale; it can be adjusted over time by corporate actions, wash sales, and reinvested distributions. **Engineering note:** cost basis lives at the tax-lot level, not the position level, and must never silently default to zero when unknown — an unknown basis is a distinct, explicitly flagged state (see Unknown/Uncovered Basis below), because zero basis overstates gain and understates the client's tax liability.

### Covered vs. Non-Covered Security
A "covered" security is one acquired after the IRS's broker cost-basis-reporting rules took effect (generally securities acquired after 2011, with instrument-type-specific phase-ins), for which the broker must report basis on Form 1099-B. A "non-covered" security was acquired before the applicable phase-in, and the broker isn't required to report its basis — the burden shifts to the taxpayer. **Engineering note:** every lot needs a covered/non-covered flag driven by acquisition date and instrument type, because it changes both what your system is obligated to report and what "unknown basis" means downstream.

### FIFO (First-In, First-Out)
A lot relief method that treats the earliest-acquired shares as the ones sold first. It is the common broker default when no specific-lot instruction arrives in time. **Engineering note:** FIFO must be applied deterministically and be reproducible after the fact — if a report recomputes which lot was sold, it must get the identical answer today that it got the day the trade posted.

### Lot Relief Method
The rule that determines which specific tax lot(s) are considered sold when a partial position is sold: FIFO, LIFO, Specific Identification, or Average Cost. The method can be set per account or per trade instruction, with a broker default (commonly FIFO) applying when no timely instruction arrives. **Engineering note:** the relief method must be stored as an explicit, queryable setting per account (and overridable per trade), not inferred — it changes which lot(s) get closed and therefore the realized gain/loss reported.

### LIFO (Last-In, First-Out)
A lot relief method that treats the most recently acquired shares as the ones sold first; less commonly the default, but supported by some brokers as an election. **Engineering note:** same reproducibility requirement as FIFO — the method used for a historical sale must be retrievable and re-derivable, not just its resulting number.

### Position
A snapshot of how much of a given security (and cash) an account holds as of a point in time — the aggregate, not the individual purchase history beneath it. **Engineering note:** a position table is typically a derived, business-date-keyed snapshot computed from the transaction ledger and lots underneath it, not itself the source of truth — see Holding vs. Position below.

### Holding vs. Position Snapshot
Two related but distinct tables that commonly coexist: a "position" (the current, live aggregate quantity per security per account) and a "holding snapshot" (an immutable, dated record of what the position was as of a specific historical business date, used for reporting and reconciliation). **Engineering note:** you need both — a mutable current-state table for live operations, and an append-only, business-date-keyed snapshot table so that "what did this account hold on March 31" can always be answered exactly, even after later corrections.

### Specific Identification (Spec ID)
A lot relief method in which the client or advisor explicitly designates which lot(s) are being sold at the time of the trade, typically to manage the resulting gain or loss. **Engineering note:** Spec ID requires the trade instruction itself to carry a lot reference (or set of them with quantities), which then flows into the settlement and tax-lot-closing process — it's the one relief method that can't be computed after the fact from quantity alone.

### Tax Lot
A record of a specific acquisition of shares — quantity, acquisition date, and cost basis — that sits beneath the position as the actual unit tracked for tax purposes. A single position is typically made up of multiple lots acquired at different times and prices. **Engineering note:** lots should be append-only with full provenance — which transaction created the lot, and which corporate action or wash-sale adjustment modified it — so that a lot's current state is always explainable by walking its history, never a value edited in place.

### Unknown/Uncovered Basis
The explicit state recorded when a security's cost basis cannot be determined (commonly for non-covered securities transferred in from elsewhere without basis information). **Engineering note:** this must be a distinct, nullable-but-flagged state in the schema — never coerced to zero — because a system that defaults unknown basis to zero silently manufactures phantom capital gains.

### Wash Sale
An IRS rule disallowing a tax loss when a security is sold at a loss and a "substantially identical" security is repurchased within 30 days before or after the sale; the disallowed loss is added to the cost basis of the replacement shares rather than lost. Verified nuance: brokers are only required to track and adjust wash sales *within the same account* and for *identical CUSIPs* — cross-account tracking and "substantially identical but not identical" securities are the taxpayer's own responsibility, not the broker's system's. **Engineering note:** your wash-sale detection logic should be explicitly scoped to same-account, same-CUSIP matches — implementing broader detection is technically defensible but goes beyond what the industry-standard broker system actually guarantees, and claiming to do more than that without saying so is a support-ticket generator.

---

## Transactions & the trade lifecycle

### Allocation
The process of dividing a single block trade execution across the multiple underlying accounts it was intended for, typically pro-rata by pre-specified target amounts. **Engineering note:** allocation is where a single execution record fans out into per-account transaction rows — the rounding remainders from that fan-out are themselves a small reconciliation problem, foreshadowing the same largest-remainder logic used in fee billing ([L08](./lessons/L08-fees-billing-revenue.md)).

### As-Of Trade / Reversal-and-Re-Post
The pattern for correcting a previously posted transaction: never edit the original row in place; instead post a reversing entry and a corrected replacement entry, both timestamped with when the correction was made ("as of" the original effective date). **Engineering note:** this is the core discipline that makes an accounting ledger auditable — an UPDATE or DELETE on a posted transaction row should be treated as a code smell, not a normal operation.

### Bitemporal Transaction
A transaction record carrying two independent time dimensions: the effective date (the business date the transaction pertains to) and the entry timestamp (when it was actually recorded in the system, which may be later, e.g., a late-arriving correction). **Engineering note:** bitemporality is what lets you recompute "what did we believe the numbers were as of March 31, as reported on April 2" versus "what do we now know the true numbers for March 31 were, after a later correction" — both are legitimate, different questions, and a single timestamp column can't answer both.

### Cancel/Correct
The operational category covering trade cancellations and corrections, always implemented via the as-of/reversal pattern above rather than mutating history. **Engineering note:** a cancel-and-correct workflow needs its own audit fields (who corrected it, when, and the stated reason) distinct from the original trade's fields.

### Clearing
The post-trade process (performed by a clearing firm) of reconciling and confirming the details of a trade between counterparties before settlement occurs. **Engineering note:** clearing sits between execution and settlement in your lifecycle model — a trade can be "cleared" but not yet "settled," and your transaction status field should be able to represent that distinct state.

### Confirmation (Confirm)
The formal notice sent to a client (or between broker-dealers) documenting the details of an executed trade — security, quantity, price, trade date, settlement date. **Engineering note:** the confirm is often a generated, archived document distinct from the underlying transaction row — treat it as a document-of-record output of the trade lifecycle, not the trade's data source.

### Execution / Fill
The actual completion of an order (in whole or in part) at a specific price and quantity; a single order can produce multiple fills. **Engineering note:** if your firm handles order routing at all, fills are the raw events an allocation step later aggregates into account-level transactions — don't conflate "order" and "fill" as the same entity.

### Order
An instruction to buy or sell a security, not yet executed. **Engineering note:** an order is pre-transaction — it belongs to the trading/rebalancing subsystem, and should not appear in the position or transaction ledger until it produces a fill.

### Settlement
The point at which cash and securities actually change hands and legal ownership transfers, distinct from and later than trade date. **Engineering note:** settlement date is what actually moves the custodian's cash and position records — your batch and cash-balance logic must know which basis (trade date or settlement date) a given number is reported on, because mixing the two inside one calculation is a classic source of intermittent, hard-to-reproduce bugs.

### T+1
The current US standard settlement cycle: settlement occurs one business day after trade date, for most broker-dealer securities transactions. The SEC adopted this rule in February 2023 with a compliance date of May 28, 2024, shortening the prior T+2 standard. Do not assume or state a scheduled move to T+0 — as of this guide, that is described in industry commentary only as a long-term aspiration with no adopted rule or compliance date. **Engineering note:** every report, cash balance, and position calculation must declare whether it's stated on a trade-date or settlement-date basis, and T+1 makes the gap between the two shorter but does not make it disappear — a batch or report that silently assumes same-day settlement will be wrong.

### Trade Date
The date a transaction is executed and agreed, as distinct from settlement date when ownership and cash actually transfer. **Engineering note:** trade date is usually what drives realized gain/loss recognition and order-of-operations logic, while settlement date drives cash availability — conflating the two in a single "transaction date" column is the most common trade-lifecycle modeling mistake.

```mermaid
sequenceDiagram
    participant Client
    participant Advisor
    participant BD as Broker-Dealer
    participant Clr as Clearing Firm
    participant Cust as Custodian
    Client->>Advisor: Instruction
    Advisor->>BD: Order
    BD->>BD: Execution / Fill
    BD->>BD: Allocation to accounts
    BD->>Client: Confirmation
    BD->>Clr: Clearing
    Clr->>Cust: Settlement (T+1)
    Cust->>Cust: Position & cash updated
```
*The trade lifecycle from instruction to settled position — trade date happens early, settlement date happens one business day later.*

---

## Portfolio accounting

### Accrual
The recognition of income (interest, dividends) as it is earned, before it is actually received in cash — as opposed to cash-basis accounting, which recognizes it only on receipt. **Engineering note:** accruals require a scheduled, dated liability posted ahead of the actual cash receipt, and the nightly batch needs an accrual step distinct from the eventual cash-posting step, or income will be double-counted or missed on the day it's actually paid.

### Accrual Basis vs. Cash Basis Reporting
Two conventions for when income appears in reporting: accrual basis recognizes it as earned; cash basis recognizes it only when received. **Engineering note:** a report or statement must declare which basis it uses, the same way a transaction must declare trade-date vs. settlement-date basis — mixing bases within one calculation produces numbers that don't reconcile to either convention.

### Book Value
The recorded cost-basis value of a position, as opposed to its current market value; the difference between the two is unrealized gain or loss. **Engineering note:** book value tracks with cost basis and its own lot-level adjustments, while market value is recomputed daily from the valuation subsystem — they are two independently maintained numbers that happen to be compared, not one derived from the other.

### Idempotent Rerun
The property that rerunning a batch process for a given business date produces the same result as the first run, with no duplicated postings or double-counted accruals. **Engineering note:** every step in the nightly cycle needs to be safe to rerun — keyed by (account, business date, step) so a partial failure and retry doesn't double-post income or duplicate a valuation.

### Market Value
The current worth of a position, computed as quantity times the latest available price (or a model price for illiquid/alternative assets). **Engineering note:** market value is only as trustworthy as the price behind it — every market value should be traceable to which price was used, from which source, as of when (see Price Source Hierarchy below).

### NAV (Net Asset Value)
The per-share value of a fund, computed as (total assets − total liabilities) ÷ shares outstanding; for mutual funds, calculated once per business day, typically after market close. **Engineering note:** NAV calculation is itself a small version of the whole portfolio-accounting problem (assets, liabilities, valuation) scaled to a fund level — if your firm services funds as well as accounts, expect a parallel NAV batch alongside the account-level valuation batch.

### Nightly Cycle (Overnight Batch)
The ordered sequence of processing steps a portfolio accounting system runs each business day, typically: load (ingest custodian files), post (apply transactions), apply corporate actions, price (fetch and apply valuations), accrue (post income), value (compute market values and NAV), reconcile (compare against the custodian's independent view), and close (finalize the business date). **Engineering note:** reconciliation belongs in this sequence as a gate that can block the close, not as a report generated after the fact — see [L10](./lessons/L10-engineering-judgment.md) and the Reconciliation entry below. The batch should be scoped per-account, per-business-date, so a single account's failure doesn't halt the whole firm's close.

### Price Source Hierarchy
The configured, ordered list of price sources a valuation subsystem tries for a given security (e.g., primary exchange feed, then a secondary vendor, then a manually entered price), used when the preferred source is stale or missing. **Engineering note:** every valued position should record which price and which source was actually used, not just the resulting market value — an unexplained price is an unauditable one, and "stale price" and "missing price" are distinct states that both need explicit handling, not silent fallback to a prior day's number without flagging it as stale.

### Reconciliation (as an accounting gate)
The daily comparison of the firm's internally derived books (built from transactions and corporate actions) against an independent source (the custodian's position file) to confirm they agree, with any disagreement (a "break") categorized and resolved rather than ignored. **Engineering note:** see the dedicated Reconciliation entry under Operations below — this is the single most important discipline in the whole guide, and it deserves to gate the nightly close rather than trail behind it as an after-the-fact audit.

### Unrealized Gain/Loss
The difference between a position's current market value and its book value (cost basis), representing a gain or loss that has not yet been realized through a sale. **Engineering note:** unrealized gain is recomputed every valuation cycle from two independently tracked numbers (market value and book value) — it is a derived, not stored, quantity, and should never itself be treated as an authoritative source for a later calculation.

---

## Performance & reporting

### Attribution
The analysis of which decisions or factors (security selection, sector allocation, timing) contributed to a portfolio's performance relative to a benchmark, described here purely as a measurement and reporting mechanism, not as investment guidance. **Engineering note:** attribution calculations depend on having a stable, versioned benchmark and a stable, versioned set of portfolio holdings for the period — if either is recomputed differently later, attribution numbers must be reproducible from the same versioned inputs that produced the original report.

### Benchmark
A published index or reference return series (e.g., a market index) that a portfolio's performance is compared against, licensed from an index provider and updated on the provider's own schedule. **Engineering note:** benchmark data is externally licensed, effective-dated reference data, structurally similar to a security's price history — store it with its own source and as-of provenance, the same discipline as instrument pricing.

### Client Statement
The periodic (commonly quarterly) formal report sent to a client summarizing holdings, transactions, and performance for the period. **Engineering note:** the rendered statement, once generated, should be archived as an immutable document of record — regenerating "the same" statement later from live data and expecting it to match exactly is not safe unless every underlying number was itself versioned and immutable.

### GIPS (Global Investment Performance Standards)
A voluntary, ethical framework for calculating and presenting investment performance, administered by the CFA Institute, intended to let prospective clients compare performance across firms on a like-for-like basis. The 2020 edition is the current standard referenced by CFA Institute materials, covering GIPS for Firms, GIPS for Asset Owners, and GIPS for Verifiers; compliance is voluntarily claimed by firms across roughly fifty markets (exact firm counts vary by source and should not be quoted precisely without checking a primary CFA Institute page). **Engineering note:** claiming GIPS compliance imposes real code and record-keeping requirements — specific calculation methodologies, disclosure completeness, and multi-year record retention — so if your firm claims it, performance calculation logic and its supporting records need to be built to survive an external verifier's audit, not just to look right on a screen.

### IRR (Internal Rate of Return) / Money-Weighted Return
A performance measure that accounts for the timing and size of cash flows into and out of a portfolio, answering "what was the actual return experienced given when money moved," as opposed to time-weighted return, which isolates the manager's decisions from client cash-flow timing. Described here purely as measurement mechanics, never as a judgment on which number is "better." **Engineering note:** IRR calculation requires a complete, correctly signed cash-flow history for the account — every contribution and withdrawal, not just position snapshots — so it depends on the transaction ledger, not the position table, being complete and correctly dated.

### Performance Results Table (compute-once pattern)
The architectural fix for "the same performance number must be identical on every screen": performance is computed once per business date into an immutable, versioned results table, and every surface (statement, portal, advisor dashboard) reads from that table rather than recomputing independently. **Engineering note:** this is the direct performance-reporting analogue of the position/valuation snapshot pattern — compute once, store immutably, version it, and let every downstream consumer be a reader, never a re-calculator.

### TWR (Time-Weighted Return)
A performance measure that removes the effect of the timing and size of external cash flows, isolating the return attributable to the investment decisions themselves over the period — the standard measure for evaluating a manager's own performance, as distinct from money-weighted return (IRR), which reflects the client's actual experience. Described here purely as measurement mechanics. **Engineering note:** TWR requires sub-period returns to be geometrically linked across every date a cash flow occurred, which means your performance calculation needs position and cash-flow data at daily (or finer) granularity, not just period-start and period-end snapshots.

---

## Fees & billing

### Advisory Fee Schedule
The structure that determines how much a client is charged for advisory services — flat, tiered with breakpoints (different rates apply to different portions of assets), or blended (a single effective rate computed across tiers). **Engineering note:** the fee schedule that produced a historical invoice must be stored and versioned alongside the invoice itself, not just referenced by a current, mutable schedule — see Reproducible Invoice below.

### Billed in Advance vs. in Arrears
Whether a period's advisory fee is charged before the period begins (in advance, based on the prior period's ending value) or after it ends (in arrears, based on the period's own activity). **Engineering note:** billing basis changes which valuation date's numbers feed the fee calculation, and mixing conventions across accounts in the same household requires the billing engine to track the convention per account, not assume one globally.

### Blended Rate
The single effective fee rate produced by applying a tiered schedule's breakpoints across a total balance, as opposed to a marginal-tier calculation where only the portion of assets in each tier is charged at that tier's rate. Which one applies is a term of the specific client agreement, not a system default. **Engineering note:** the client agreement — not a system default — decides marginal vs. blended, so this must be a stored, per-agreement setting, checked at calculation time.

### Fee Netting
The process of subtracting advisory fees from a client's cash balance and routing the resulting amounts to the appropriate parties (the firm, the advisor's payout). **Engineering note:** fee netting is downstream of and dependent on effective-dated advisor assignments (Rep of Record) — an advisor change mid-period means the payout split for that period may itself need to be prorated.

### Householding / Fee Aggregation
Combining multiple accounts' balances (via the Household grouping) to compute a single breakpoint-eligible total, then allocating the resulting fee back down to the individual accounts proportionally. **Engineering note:** the pro-rata allocation back to accounts must use an explicit rounding rule (see Largest-Remainder Rounding below) so the individually billed amounts sum exactly to the household total — a rounding gap here is a reconciliation break, not a cosmetic issue.

### Largest-Remainder Rounding
A defined rounding method for allocating a total (a fee, a corporate action payout) across multiple parts such that each part is rounded individually but the parts are guaranteed to sum exactly to the original total, by assigning the leftover cent(s) to the part(s) with the largest fractional remainder. **Engineering note:** without an explicit rule like this, naive per-account rounding of a pro-rata split will not sum to the household total, and that penny (or cent) discrepancy becomes an unexplained reconciliation break — pick and document the rule once, apply it everywhere money is split.

### Mid-Period Prorating
Adjusting a fee calculation for an account that was opened, closed, or changed schedule partway through a billing period, so the charge reflects only the applicable portion of the period. **Engineering note:** prorating logic needs the account's exact effective dates within the period, which is another reason account and schedule effective-dating can't be an afterthought.

### Reproducible Invoice
The requirement that a historical invoice, once generated, can be recomputed exactly from stored inputs — the fee schedule version in effect, the valuation basis used, the balances on the relevant dates — even months or years later. **Engineering note:** store the fee schedule *version* (not just a foreign key to a schedule that might later change) alongside every invoice, along with the specific valuation numbers used, so an eighteen-month-old invoice can be defended and reproduced exactly if a client or regulator asks.

### Valuation Basis (Billing)
Whether a fee is computed on the account's period-end balance or its average daily balance over the period. Average daily balance is more common in institutional agreements and directly couples the fee calculation's correctness to the nightly valuation cycle running correctly every single day of the period, not just on the period boundary. **Engineering note:** average-daily-balance billing means a single missed or wrong valuation day anywhere in the period corrupts the fee calculation for that whole period — this is one of the sharpest illustrations in the whole domain of why the nightly cycle's reconciliation gate matters.

---

## Data, files & interchange

### Control Total
A summary figure (record count, total dollar amount) included in a file's header or trailer record that the receiving system checks against the actual detail records processed, to detect truncation or corruption. **Engineering note:** parsing a fixed-width or delimited feed should validate the control total before accepting any of the detail records — a file that fails its control-total check should hard-fail the whole load, not silently process the records it managed to parse.

### Custodian Feed
The set of files (position, transaction, cash, price, corporate action, demographic/cost-basis) a custodian sends a firm, typically overnight via SFTP, forming the "heartbeat" of the daily processing cycle. **Engineering note:** the custodian feed is usually the independently-derived view your internally-built books-of-record are reconciled against every day — see [L09](./lessons/L09-data-flows-and-vendors.md) and the Reconciliation entry below.

### DTC (Depository Trust Company)
A central securities depository that holds securities in electronic "street name" form and handles book-entry transfer of ownership between its participant firms, removing the need to physically move paper certificates. **Engineering note:** DTC-eligible securities settle via electronic book entry, which is the mechanism underlying most modern equity settlement — you generally don't need to model physical certificates unless your firm handles unusual legacy holdings.

### Fixed-Width File
A file format in which each field occupies a fixed number of character positions rather than being delimited by a separator, common in legacy custodian and mainframe-originated feeds; typically structured with header, detail, and trailer record types. **Engineering note:** defensive parsing of a fixed-width file means validating field-length and type per position and hard-failing on a mismatch — never silently truncating or coercing a malformed field, because a coerced garbage value in a position or price field is a worse failure mode than a loud crash.

### FIX (Financial Information eXchange)
The de facto global standard protocol for pre-trade and trade communication — orders, executions, quotes — used broker-to-broker and broker-to-venue in real time and at high volume. **Engineering note:** FIX and SWIFT are complementary stages of one pipeline, not competitors — FIX covers the trading step, SWIFT covers what happens after the trade, in [L09](./lessons/L09-data-flows-and-vendors.md).

### NSCC (National Securities Clearing Corporation)
A subsidiary of DTCC that provides clearing, settlement, and central counterparty services for most US equity, corporate bond, and municipal bond trades, netting trades across its members to reduce the number of individual movements required. **Engineering note:** netting means your settled-trade data from the custodian may already reflect a netted position rather than every individual execution — useful context when a settlement number doesn't obviously match a specific trade you see elsewhere.

### Quarantine (Ingestion)
The practice of routing a file or record that fails validation into a held, non-processed state with an alert, rather than either rejecting it silently or forcing it through. **Engineering note:** ingestion should be idempotent and replayable (safe to reprocess a corrected file for the same business date) and alerted (a human is notified) whenever a file is quarantined — silent partial-processing of a bad file is how small data errors become large reconciliation breaks days later.

### SWIFT
A messaging network and message-standard body used for post-trade processes — settlement instructions, cross-border payments, custody and asset-servicing messaging, and corporate action notifications — operating in a batch/store-and-forward paradigm rather than FIX's real-time order routing. **Engineering note:** if your firm exchanges data with custodians or clearing firms internationally, SWIFT messages (historically ISO 15022, with an industry-wide migration toward ISO 20022 in progress) are the likely format for settlement and corporate-action notifications, distinct from the FIX messages used earlier in the trade lifecycle.

---

## Regulation & compliance

### ADV (Form ADV)
The disclosure form RIAs file with the SEC or state regulators, consisting of Part 1 (structured firm data) and Part 2 (a narrative brochure disclosing fees, conflicts of interest, and business practices). **Engineering note:** Form ADV content (fee schedules, conflicts) should be consistent with what your billing engine actually charges — a mismatch between the disclosed fee schedule and the system's actual calculation is a compliance finding waiting to happen.

### AML (Anti-Money-Laundering)
The set of obligations, under the Bank Secrecy Act framework, requiring financial institutions to monitor for and report suspicious activity that could indicate money laundering. Specific rule citations and dollar thresholds vary and should be checked against current regulatory guidance rather than assumed. **Engineering note:** AML monitoring typically needs transaction-pattern analysis and reporting hooks distinct from the core accounting pipeline — a system boundary, not a bolt-on field.

### BSA (Bank Secrecy Act) Framework
The underlying federal statutory framework beneath KYC and AML obligations for financial institutions, enforced with FINRA/SEC oversight and FinCEN rulemaking. **Engineering note:** described here only at a conceptual level — do not hardcode specific BSA thresholds or rule numbers into business logic from memory; treat them as configuration values that must be sourced from current compliance guidance.

### Books-and-Records Obligations
Recordkeeping requirements under the Exchange Act (for broker-dealers) and the Advisers Act (for RIAs) governing what must be retained and for how long. Specific retention periods are not asserted in this guide and should be confirmed against current regulatory text rather than assumed. **Engineering note:** the practical implication for engineers is that historical records — trades, statements, communications — need durable, non-destructive storage and a retrieval path that survives system migrations; treat "we can still produce this record" as a requirement that outlives any particular application's lifetime.

### FINRA (Financial Industry Regulatory Authority)
The self-regulatory organization (SRO), operating under SEC oversight, that writes and enforces conduct rules for broker-dealers and their registered representatives. **Engineering note:** FINRA rule changes are a recurring source of new reporting or disclosure requirements on broker-dealer platforms — treat compliance-rule references in requirements documents as living regulatory dependencies, not one-time features.

### Fiduciary Duty
The legal standard applying to RIAs under the Investment Advisers Act of 1940, requiring the firm to act in the client's best interest with duties of care and loyalty — the highest standard of client-facing legal obligation in the industry. **Engineering note:** described here as a regulatory concept, not as guidance about what serves any client's interest — the engineering implication is that systems must be able to demonstrate the process behind a recommendation or action was followed, not just that an outcome occurred.

### KYC (Know Your Customer)
The requirement for financial institutions to verify a client's identity and understand the nature of their financial activity, forming the foundation for AML monitoring. **Engineering note:** KYC data (identity verification, source-of-funds information) typically needs its own access controls and retention rules distinct from ordinary account data, given its sensitivity.

### MNPI (Material Non-Public Information)
Non-public information about a company or security that could affect its price if disclosed, subject to information-barrier ("Chinese wall") controls to prevent misuse. **Engineering note:** any system that could expose research, order flow, or advisor communications across a firm's internal barriers needs explicit access segmentation modeled around MNPI boundaries — this is an authorization design problem, not just a data-classification label.

### Reg BI (Regulation Best Interest)
An SEC rule for broker-dealers, with a compliance date of June 30, 2020, remaining in force as of this guide, requiring broker-dealers to act in a retail customer's best interest when recommending a securities transaction, investment strategy, or account type — a higher standard than the prior suitability standard. It continues to be an active FINRA examination priority. **Engineering note:** Reg BI implies systems supporting broker-dealer recommendations need to capture and retain the basis for a recommendation (what information was considered, what alternatives existed) as part of the audit trail, not just the recommendation's outcome.

### SEC (Securities and Exchange Commission)
The primary federal regulator of US securities markets, investment advisers (under the Investment Advisers Act of 1940), investment companies, and broker-dealers (via oversight of FINRA). **Engineering note:** SEC rule changes (like the T+1 settlement shift) are the kind of external, scheduled regulatory event that can force a hard compliance-date deadline onto a batch or settlement system — treat "which regulator's compliance date is this" as a standard requirements-gathering question.

---

## Operations & reconciliation

### Audit Trail
The complete, retained record of what happened, when, and by what process or person — every posting, correction, election, and system action traceable after the fact. **Engineering note:** an audit trail is a design property, not a feature you add later — it requires append-only history (never overwriting a posted record) and capturing who/what/when on every mutation from day one.

### Break
A detected discrepancy between two independently derived views of the same fact (most commonly, the internally computed books vs. the custodian's file) that must be categorized, investigated, and resolved with a documented cause before being closed. **Engineering note:** a break lifecycle needs its own workflow states (detected, categorized, assigned, investigating, resolved-with-cause, closed) — a break that's merely "made to go away" without a recorded cause is a control failure waiting to recur.

### Change Control
The formal process governing how and when changes are deployed to a regulated production system, commonly including restrictions around sensitive periods like month-end and quarter-end when billing, statements, and performance calculations are running. **Engineering note:** expect release windows to be constrained by the business calendar (no deploys during month-end close) as much as by any technical readiness criterion — this is worth confirming explicitly in your first weeks at a new firm.

### Detectability over Availability
A design priority, common in regulated financial systems, that favors a system loudly failing or refusing to proceed when it detects a problem over one that stays "available" by masking or guessing past the problem. **Engineering note:** "eventually consistent" is frequently the wrong default here — a cash balance or position that is briefly wrong but silently self-corrects later is worse than one that is unavailable while flagged as under investigation, because a wrong number can be acted on before it corrects.

### Information Barrier ("Chinese Wall")
An internal control separating groups within a firm (e.g., research from trading, or across accounts holding non-public information) to prevent the misuse of material non-public information. **Engineering note:** see MNPI above — this is the access-control mechanism that enforces it in practice.

### Masked Lower Environment
A non-production environment (dev, test, staging) in which real client data has been anonymized or replaced with synthetic equivalents, used so that development and testing don't expose real PII or account data. **Engineering note:** in a regulated shop, expect production data access to be tightly restricted, and expect to build and validate against masked or synthetic data as the norm, not the exception.

### PII Discipline
The set of practices controlling how personally identifiable information is stored, accessed, and transmitted, typically layered on top of ordinary application security. **Engineering note:** client tax IDs, account numbers, and identity-verification data generally warrant stricter access logging and encryption-at-rest treatment than ordinary application data — treat PII fields as a distinct classification in your schema, not an implicit property of "being in the clients table."

### Reconciliation
The process of comparing two independently derived views of the same fact — most centrally, the firm's internally built books (from transactions and corporate actions) against the custodian's independently reported position file — using a defined match key and configured, audited tolerances, to confirm they agree or to surface a break where they don't. This is the defining technical discipline of the industry: everything else (the batch cycle, the position/transaction/valuation triangle, the audit trail) exists in service of being able to prove, every single day, that two systems that should agree do agree. **Engineering note:** reconciliation should be a gate, not a report — it belongs inside the nightly cycle, able to block a business date's close, with a documented break lifecycle (detect, categorize, assign, investigate, resolve-with-cause, close) rather than a downstream dashboard nobody's obligated to act on. See [L10](./lessons/L10-engineering-judgment.md) for the full treatment.

```mermaid
flowchart LR
    A[Transactions + Corporate Actions] --> B[Internally Computed Books]
    C[Custodian Position File] --> D[Independent View]
    B --> E{Match key + tolerance}
    D --> E
    E -->|Agree| F[Close business date]
    E -->|Disagree| G[Break: categorize, assign, investigate, resolve, close]
```
*Two independently derived views compared at a match key — agreement closes the day, disagreement opens a break.*
