# The Industry Map: Who Holds the Money and Who Just Has Opinions About It

> Wealth management splits into two jobs that are legally, physically, and technically kept apart: deciding what to do with the money, and holding the money. Nearly every system boundary in this industry exists to keep that separation honest.

**Tier:** Beginner
**Lesson handle:** be able to name every player on the whiteboard in a requirements meeting, say what system-of-record each one implies, and ask "which system is the book of record for positions?" before anyone else in the room does.

## TL;DR

- Wealth management firms are built around a hard separation: **advisors decide, custodians hold**. This isn't a style choice, it's regulatory architecture (the RIA/broker-dealer world runs on it), and it shapes every integration you'll touch.
- The core roles you need cold: **RIA**, **broker-dealer**, **custodian**, **trust company**, **asset manager**, **TAMP**, **transfer agent**, **clearing firm**. Each one owns a different slice of data and a different obligation.
- **Custodians hold the assets and are the ultimate source of truth for what's actually there.** Everything else — CRM, portfolio accounting, reporting — is a derived view that must reconcile back to the custodian, daily, forever.
- Wilmington, Delaware is a trust-and-custody hub because of a century of accumulated legal infrastructure (a specialized Court of Chancery, favorable and flexible trust statutes) plus institutional history dating to firms like Wilmington Trust (founded 1903) — not an accident of geography.
- A "wealth management platform" is not one app. It's a federation of systems — portfolio accounting engine, CRM, reporting, trading/rebalancing, billing, document vault — usually from different vendors, glued together by nightly files.
- **The first question at any new firm is: which system is the book of record for positions?** Get that wrong and every other answer you build is wrong underneath it.
- This lesson describes industry structure and system architecture for engineering purposes only. Nothing here is investment advice, and no product, provider, or strategy is recommended.

## Intuition

Imagine a very expensive storage unit facility. You don't manage the units yourself — you hire a property manager to decide who moves in, negotiate rent, and plan renovations. But the property manager never touches your stuff directly and never holds the keys to the physical gate. A separate security company holds the master keys, controls the gate, and keeps the only authoritative log of what's actually inside each unit. If the property manager's spreadsheet says you have 40 boxes in unit 12 but the security company's gate log says 38, the security company's log wins — because they're the ones who can literally open the door and count.

That's wealth management. The **advisor** (RIA or broker-dealer) is the property manager: makes recommendations, does the paperwork, talks to you on the phone. The **custodian** is the security company: physically (well, electronically) holds the cash and securities, is the only party who can actually move them, and keeps the ledger everyone else's numbers have to match. A **trust company** is a specialized security company that can also legally act *as* the owner on your behalf in certain fiduciary roles (trustee, executor) — a level of authority beyond simple safekeeping. An **asset manager** is more like the architect who designs what should go inside the units at a large scale, sold as a packaged plan (a fund) rather than negotiated unit-by-unit. A **TAMP** is a franchise-in-a-box: it hands a small property-management company an entire back office — the paperwork systems, the renovation crews, the reporting — so they don't have to build all of it themselves.

The engineering lesson buried in that analogy: **you will constantly be tempted to treat the advisor's system as truth, because that's the system with the nice UI and the CRM notes and the client relationship. It is not truth. The custodian's ledger is truth.** Everything you build has to defer to that, explicitly, in the data model.

## What's actually happening

### The separation of advice from custody

At the center of US wealth management is a structural rule, not a convention: the firm that *advises* on your money is, by design, usually not the same firm that *holds* your money. Two regulated categories give the advice:

- **RIA (Registered Investment Adviser)** — registered with the SEC or a state securities regulator under the Investment Advisers Act of 1940 (or a state equivalent). An RIA acts as a **fiduciary** — legally obligated to act in the client's best interest — and typically charges a fee (often a percentage of assets under management) rather than earning commission on trades.
- **Broker-dealer (BD)** — registered with the SEC and a member of FINRA. A BD executes securities transactions for clients and historically operated under a "suitability" standard rather than a full fiduciary one. Since **Regulation Best Interest (Reg BI)**, effective **June 30, 2020** and still an active FINRA examination priority as of 2026, broker-dealers must act in a retail customer's best interest when recommending a securities transaction, account type, or investment strategy — a meaningfully higher bar than the old suitability rule, though industry commentary continues to debate whether it fully equals RIA-level fiduciary duty. (We'll come back to Reg BI and the ADV form in L10, on regulated-shop engineering judgment; for this lesson, just know the labels and that they imply different duty-of-care obligations baked into workflow, disclosure, and audit requirements.)

Neither of those categories, on their own, *holds* anything. That's a separate job:

- **Custodian** — holds client cash and securities in safekeeping, settles trades, and maintains the authoritative record of ownership and holdings. Retail/RIA custody names you'll hear repeatedly: Schwab, Fidelity, Pershing. A custodian is not making investment decisions; it's the vault, the settlement engine, and the record book.
- **Trust company** — a chartered entity (state or federally chartered) whose core license is *fiduciary and trust powers*: it can act as trustee, executor, or in similar fiduciary capacities, and it very often also provides custody as part of that role. The distinguishing feature versus a plain custodian is legal authority to act *as* a fiduciary owner-on-behalf-of, not just to safekeep.

Two more roles round out the map, both narrower and easy to conflate with the others:

- **Transfer agent** — maintains the official register of who owns a given security, on behalf of the *issuer* (the company or fund itself), and processes ownership transfers and dividend/distribution payments. This is a different job from custody: a custodian holds assets on behalf of *your client*; a transfer agent maintains the record of ownership on behalf of the *issuing company or fund*. You'll meet the transfer agent's data most concretely in mutual fund and alternative-investment recordkeeping, where the custodian's position feed and the transfer agent's shareholder register both have to agree.
- **Clearing firm** — handles the back-office clearing and settlement of trades on behalf of broker-dealers. A broker-dealer that outsources this function is an "introducing broker"; the firm doing the clearing (e.g., Pershing, National Financial Services) is the "clearing broker." Clearing and custody functions overlap heavily in practice — several of the same firms show up in both lists — but the *role* being played (clearing a trade vs. custodying an asset) is conceptually distinct.

### Asset managers and TAMPs — who builds what gets held

- **Asset manager** — a firm that builds and manages investment products (mutual funds, ETFs, separately managed accounts) that advisors then select for clients. An asset manager typically never touches a specific client's custody relationship; it manufactures the product, the custodian holds the client's position in that product.
- **TAMP (Turnkey Asset Management Platform)** — a packaged, outsourced service that bundles investment management, portfolio construction, trading/rebalancing, performance reporting, and tax management, usually billed as an AUM-based fee, aimed at RIAs who don't want to build all of that machinery themselves. Named examples that recur consistently in industry sources: Envestnet, AssetMark, GeoWealth. A TAMP integrates with custodians and clearing firms to actually move assets and execute trades — it is a layer *on top of* custody, not a replacement for it.

None of the vendor names above are endorsements or rankings — they're offered purely so you recognize the vocabulary when it appears in a requirements meeting or an integration spec.

### Why Wilmington, Delaware specifically

Delaware — and Wilmington in particular — became a trust-and-custody center for reasons that are legal-infrastructure reasons, not incidental ones:

- A long-standing, sophisticated body of **trust law**, including favorable and flexible statutory treatment for trust structures.
- A specialized **Court of Chancery** — a court built specifically for business and fiduciary disputes, giving trust and corporate matters faster, more predictable, more expert adjudication than a general civil court.
- Over a century of accumulated **institutional history and expertise** — Wilmington Trust, founded in 1903, is a concrete anchor point for how long this concentration has been building.

This is the same underlying dynamic that made Delaware the dominant U.S. corporate-charter jurisdiction generally: legal predictability and specialized courts attract institutions, institutions attract professional service firms (lawyers, trust officers, fund administrators), and that concentration compounds over decades. If you're building software for a firm headquartered in Wilmington, this history is *why* trust-account registrations, fiduciary role modeling, and multi-generational account structures show up constantly in the requirements — trust business isn't a side case here, it's core business. (This lesson deliberately doesn't cite specific statute names or sections — the legal/historical rationale above is well established, but statute-level detail wasn't verified for this guide and shouldn't be asserted from memory.)

### What a "wealth management platform" is actually made of

Here's the part that surprises engineers coming from a single-product SaaS background: there is essentially never one system called "the wealth management platform." It's a federation of specialized systems, frequently from different vendors, that pass data to each other mostly in **batch files, overnight**. The recognizable categories:

- **Portfolio accounting engine** — the system of record for transactions, positions, valuations, and performance calculations. This is the ledger; everything downstream reads from it. (Named category players that recur in industry sources: Orion, Envestnet | Tamarac, Addepar, Black Diamond, SS&C Advent — listed here neutrally, with no ranking implied.)
- **CRM** — client relationships, meeting notes, household structure, communication history. (Redtail is a wealth-management-specific name that recurs in sources; general-purpose CRMs like Salesforce also appear in this space.)
- **Reporting** — client-facing statements and performance presentations, which may live inside the portfolio accounting engine or as a separate rendering layer reading from it.
- **Trading / rebalancing** — generates orders to bring actual holdings in line with a target model, sends them to the custodian or clearing firm for execution.
- **Billing** — computes advisory fees off of valuations (we cover this in depth in L08) and often lives as its own module because the rounding and proration rules are genuinely gnarly.
- **Document vault** — stores signed account paperwork, statements, trade confirmations, tax documents — frequently a separate compliance-driven system with its own retention rules.

These systems are stitched together mostly by **custodian files landing overnight** (positions, transactions, cash, prices — the subject of L09) and by the portfolio accounting engine's own nightly processing cycle (L06). The unglamorous truth: the "platform" is really a nightly ETL pipeline with a CRM bolted on the front and a PDF generator bolted on the back.

**What this means for the batch:** almost none of these systems talk to each other in real time. Design instincts imported from consumer SaaS — "just call the other service's API and get a synchronous answer" — routinely fail here, because the *source of truth for a given business date* often doesn't exist until the overnight cycle finishes reconciling it. Don't assume same-day sync is available just because it would be convenient.

### The first question at any new firm

Given all of the above, here's the single most valuable question you can ask walking into a new wealth management engineering job, before you write a line of code:

**"Which system is the book of record for positions?"**

The honest answer is almost never simple. It might be:
- The custodian's file, full stop — the portfolio accounting engine is just a cached, enriched copy.
- The portfolio accounting engine, built from transactions and *reconciled against* the custodian file daily — meaning it can legitimately diverge from the custodian for hours until reconciliation runs and either confirms agreement or raises a break.
- Two different answers depending on account type (e.g., custodied assets follow the custodian; alternative/illiquid assets that have no custodian feed are manually maintained and are *the* book of record because nothing else has the data).

Whichever it is, that answer determines: what your API layer is allowed to treat as "live," what "as of" means on every screen, and where a reconciliation break gets raised when two systems disagree. Get this wrong at the start and you'll build features on top of a number that quietly isn't authoritative — which is the single most expensive mistake to unwind later, because by the time it surfaces, dozens of screens and reports have been built assuming it was.

```mermaid
flowchart LR
    subgraph Advises
        RIA[RIA]
        BD[Broker-Dealer]
    end
    subgraph Holds
        CUST[Custodian]
        TC[Trust Company]
    end
    subgraph Supports
        AM[Asset Manager]
        TAMP[TAMP]
        TA[Transfer Agent]
        CF[Clearing Firm]
    end

    RIA -- "places orders on behalf of client" --> CUST
    BD -- "executes trades, clears via" --> CF
    CF -- "settles into" --> CUST
    TC -- "acts as fiduciary owner, also custodies" --> CUST
    AM -- "manufactures fund/product held at" --> CUST
    TAMP -- "outsourced ops for" --> RIA
    TA -- "maintains issuer's shareholder register, reconciles to" --> CUST
```
*Caption: advice and custody are separate legal roles; nearly every arrow above ends at "reconciles to the custodian."*

## What this means for the schema

The industry-map lesson has one big, concrete data-modeling consequence: **your entity model needs a first-class notion of "which party plays which role, for which asset, under which legal capacity" — and it needs to distinguish the party who decided from the party who holds.**

A naive schema conflates "advisor firm" and "custodian" into a single `institution` table, or worse, hardcodes an assumption that your own portfolio accounting system's numbers are ground truth. Neither survives contact with a real firm.

An illustrative (not exhaustive — see L02 for the full account/ownership model) sketch of the core distinction to carry from day one:

```
Firm
├── firm_id (PK)
├── legal_name
├── firm_role          -- enum: RIA, BROKER_DEALER, CUSTODIAN, TRUST_COMPANY,
│                          ASSET_MANAGER, TAMP, TRANSFER_AGENT, CLEARING_FIRM
├── regulator           -- e.g. "SEC", "State-XX", "FINRA-member"
└── is_book_of_record_for  -- nullable FK/tag: what data domain, if any,
                              this firm's feed is authoritative for
                              (e.g. "POSITIONS", "SHAREHOLDER_REGISTER")

AccountFirmRelationship
├── account_id (FK)
├── firm_id (FK)
├── relationship_type   -- enum: ADVISOR_OF_RECORD, CUSTODIAN_OF_RECORD,
│                          TRUSTEE, CLEARING_AGENT, TRANSFER_AGENT_OF_RECORD
├── effective_date
└── end_date            -- nullable; these relationships change over time
```

The two fields worth pausing on:

- **`firm_role` as an enum, not free text.** You will be asked, constantly, "who can we show this data to," "who is allowed to place a trade here," "who is the fiduciary of record for this account." Every one of those questions is answerable by joining through `firm_role` and `relationship_type` — but only if the distinction between "advises" and "holds" is structural, not something buried in a firm's display name.
- **`is_book_of_record_for` forces the "which system is truth" conversation into the schema itself**, rather than leaving it as tribal knowledge that new engineers have to be told in a hallway. If a report needs a position number, it should be able to trace, programmatically, which firm's feed that number is sourced from and treated as authoritative.

**Effective-dating on `AccountFirmRelationship` matters more than it looks.** Advisors change firms, custodians get replaced during a firm-wide conversion, trustees get appointed and removed. If this relationship isn't temporal, you cannot correctly answer "who was the advisor of record on this account last March" — which is exactly the kind of question that shows up in an audit or a client dispute. This is the same discipline you'll see recur in L02 (household/account modeling), L05 (bitemporal transactions), and L07 ("compute once, versioned, immutable").

## The workflow (copy this)

When you land in a requirements conversation at a new wealth management shop — or even just reading an unfamiliar system for the first time — work through these questions in this order:

1. **"Which firm(s) are we? RIA, broker-dealer, both (a 'dual-registrant'), custodian, trust company, or a TAMP/vendor serving one of those?"** This tells you what regulatory obligations and what data ownership boundaries apply to *your own* system.
2. **"Which system is the book of record for positions?"** Ask this before you ask about the schema, the API, or the UI. It will save you weeks.
3. **"When our numbers and the custodian's numbers disagree, what happens? Who sees it, and how fast?"** This is the reconciliation question, and the answer tells you whether reconciliation is a real, gated process or an afterthought (a strong signal about the maturity of the shop's engineering culture).
4. **"For account types with no custodian feed — trusts holding real estate, private funds, closely-held business interests — who is the book of record, and how does that data get in?"** These are the accounts where "the custodian is truth" breaks down, because there is no custodian feed at all, and you find out fast whether the team has thought this through.
5. **"Which of these systems (portfolio accounting, CRM, reporting, trading, billing, document vault) exist here, and which vendor, if any, provides each one?"** This tells you the integration surface you're actually going to be working against, and which ones talk to each other only via nightly file.
6. **"Do we operate as a custodian/trust company ourselves, or only as an advisor sending instructions to someone else's custody platform?"** This is the single biggest determinant of whether you'll ever be writing code that actually moves money and securities, versus code that only *requests* that someone else move them.

## Produce the artifact

Build a one-page glossary card — the kind you'd tape to your monitor in week one — mapping each role to (a) what it legally does, (b) what data it's authoritative for, and (c) what to never assume about it. Example starter (extend this as you learn your specific firm's setup):

| Role | Does | Authoritative for | Never assume |
|---|---|---|---|
| RIA | Advises, fiduciary duty | Advisor-of-record, model assignments | That it holds anything |
| Broker-dealer | Executes trades, Reg BI duty | Order/execution records | Fiduciary-level duty equal to an RIA |
| Custodian | Holds assets, settles trades | Positions, cash, settled transactions | That its feed arrives error-free — reconcile it anyway |
| Trust company | Custody + fiduciary ownership role | Positions (if also custodian) + fiduciary capacity | That "trust company" and "custodian" are interchangeable labels |
| Asset manager | Builds investment products | Fund-level holdings/composition | That it has any relationship to a specific client account |
| TAMP | Outsourced ops for RIAs | Model portfolios, rebalancing instructions | That it replaces the custodian relationship |
| Transfer agent | Maintains issuer's ownership register | Registered shareholder records | That it agrees with the custodian by default — reconcile |
| Clearing firm | Back-office trade clearing/settlement | Settlement status, clearing records | That "clearing" and "custody" are the same job just because the same firm often does both |

Keep this card open during your first month of design conversations. Every time a term shows up that isn't on it, add a row.

## Pitfalls

- **Treating your own portfolio accounting engine as ground truth by default.** It's a derived, reconciled copy in most shops. Design every "as of" field and every discrepancy-handling path assuming it can be temporarily wrong.
- **Collapsing "custodian" and "clearing firm" into one concept** because the same company (e.g., Pershing) often plays both roles. They're different jobs even when co-located in one firm — a clearing relationship is about a broker-dealer's trade settlement; a custody relationship is about asset safekeeping for the end client.
- **Assuming every account has a custodian feed.** Trusts holding real estate, closely-held business interests, and other alternative assets frequently have no electronic feed at all — someone is manually keying valuations, and your schema needs to represent "manually maintained, no external reconciliation source" as a legitimate, first-class state, not an error case.
- **Treating advisor-firm and custodian-firm relationships as static.** Advisors move firms, firms get acquired, custodial relationships get renegotiated during platform conversions. If `AccountFirmRelationship` isn't effective-dated, historical questions (audits, disputes, "who was responsible in March") become unanswerable.
- **Conflating "fiduciary" with "does more paperwork."** Fiduciary duty (RIA, trust company acting as trustee) is a specific, elevated legal standard with real audit and disclosure consequences (see L10) — it isn't just a marketing distinction, and systems serving fiduciary roles often need stricter change-control and documentation trails than systems serving suitability-standard relationships.
- **Assuming vendor market position from a single article.** Don't build integration priority or architecture decisions around claimed market-share rankings among portfolio accounting vendors — those claims are frequently vendor-adjacent and unverifiable; ask the firm which vendor *they* actually run.

## Common misconception

> "The advisor's system has the real numbers — the custodian is just where the money technically sits, like a bank account behind the scenes."

Backwards. The custodian's ledger is the legally authoritative record of what is actually owned; the advisor's system (however slick its UI) is a derived, reconciled view that must match it, or a break gets raised. If you build assuming the reverse, you'll eventually ship a feature that trusts a number the industry itself doesn't trust until it's reconciled.

> "A trust company is basically just a bank with a fancier name."

A trust company's defining feature is chartered *fiduciary* authority — the legal power to act as trustee or executor, standing in the owner's shoes for certain decisions — which is a different, higher-stakes capacity than simply holding assets in custody. Many trust companies also provide custody, but the fiduciary-capacity piece is the distinguishing license, not an optional extra.

## Check yourself

<details><summary>What's the structural difference between an RIA and a broker-dealer, and why does it matter for how their software gets designed?</summary>
An RIA is a fiduciary (Investment Advisers Act) obligated to act in the client's best interest; a broker-dealer executes trades and, since Reg BI (compliance date June 30, 2020), must act in the client's best interest when making a recommendation — a higher bar than the old suitability standard, though the two aren't universally agreed to be equivalent. This affects disclosure requirements, audit trails, and how strictly recommendation logic and its documentation need to be tracked in the system.
</details>

<details><summary>Name three things a custodian is authoritative for, and one thing it is not.</summary>
Authoritative for: cash and security positions, settled transactions, official record of ownership. Not authoritative for: investment recommendations/advice, or (typically) assets with no custodian feed at all, such as many alternative/illiquid holdings.
</details>

<details><summary>Why is Wilmington, Delaware specifically a trust-and-custody hub, in verifiable terms (not vague "business friendly" hand-waving)?</summary>
A long-standing, flexible body of Delaware trust law; a specialized Court of Chancery providing expert, predictable adjudication of trust and fiduciary disputes; and over a century of accumulated institutional history and expertise, anchored concretely by firms like Wilmington Trust (founded 1903). This is the same legal-infrastructure dynamic that made Delaware the dominant corporate-charter jurisdiction generally.
</details>

<details><summary>List the six-plus system categories that make up a "wealth management platform" and say, for each, what it is the system of record for.</summary>
Portfolio accounting engine (transactions/positions/valuations/performance); CRM (client relationship data, household/communication history); reporting (client statements — often reads from portfolio accounting); trading/rebalancing (orders to align holdings to a model); billing (fee calculation off valuations); document vault (signed paperwork, confirms, tax docs, often with its own retention rules).
</details>

<details><summary>What is the single most important question to ask on day one at a new wealth management firm, and why does the order matter?</summary>
"Which system is the book of record for positions?" It matters first because every other architectural decision — what "as of" means, what counts as an error vs. an expected temporary divergence, where reconciliation breaks get raised — depends on knowing which system's numbers are allowed to be treated as ground truth.
</details>

<details><summary>Why shouldn't "custodian" and "clearing firm" be modeled as the same role even when one company plays both?</summary>
They represent different legal/functional jobs: custody is asset safekeeping on behalf of the end client; clearing is back-office trade settlement on behalf of a broker-dealer. The same firm (e.g., Pershing) commonly does both, but a schema that merges them loses the ability to correctly represent a firm that does only one, or an account where those two functions are split across two different companies.
</details>

## Terms used

- RIA — see [../dictionary.md](../dictionary.md)
- Broker-dealer — see [../dictionary.md](../dictionary.md)
- Custodian — see [../dictionary.md](../dictionary.md)
- Trust company — see [../dictionary.md](../dictionary.md)
- Asset manager — see [../dictionary.md](../dictionary.md)
- TAMP — see [../dictionary.md](../dictionary.md)
- Transfer agent — see [../dictionary.md](../dictionary.md)
- Clearing firm — see [../dictionary.md](../dictionary.md)
- Reg BI (Regulation Best Interest) — see [../dictionary.md](../dictionary.md)
- Book of record — see [../dictionary.md](../dictionary.md)
- Fiduciary duty — see [../dictionary.md](../dictionary.md)

## Going deeper

- Next rung: [./L02-clients-accounts-ownership.md](./L02-clients-accounts-ownership.md) — how households, clients, legal entities, and account registrations actually get modeled, and why "one client, one account" always dies.
- The nightly file heartbeat referenced above is covered in full in [./L09-data-flows-and-vendors.md](./L09-data-flows-and-vendors.md).
- The overnight portfolio accounting cycle and reconciliation-as-a-gate are covered in [./L06-portfolio-accounting.md](./L06-portfolio-accounting.md).
- The regulatory landscape (Reg BI, Advisers Act fiduciary duty, Form ADV, KYC/AML) gets a full treatment in [./L10-engineering-judgment.md](./L10-engineering-judgment.md).
- For general effective-dated relationship modeling patterns beyond this domain, see [../../data-modeling/_index.md](../../data-modeling/_index.md) and [../../domain-driven-design/_index.md](../../domain-driven-design/_index.md).
