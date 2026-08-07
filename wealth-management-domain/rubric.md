# Rubric — Wealth Management for Engineers

A self-rating instrument, levels 1–10, mapped to the ten rungs in [concepts.md](./concepts.md).

**How to use it.** Domain knowledge does not show up in a code review; it shows up in a *meeting*. So every level here is anchored to a behavioural observable — something you either can or cannot do in front of a portfolio operations analyst, a compliance officer, or a whiteboard, unaided and without stalling. Rate yourself at the highest level where you clear the observable cleanly. If you have to look something up mid-sentence, you are not at that level yet.

**Honest calibration note.** Levels 1–3 are reachable in a weekend of reading. Levels 4–6 need contact with a real book of record. Levels 7–9 come from shipping in the domain. Level 10 comes from having been on the hook when the batch didn't finish.

**Scope reminder.** This rubric measures domain and systems understanding only. Nothing in it assesses, or requires, the ability to give investment advice — which is out of scope for the guide and for the role.

---

## Level 1 — Oriented

**Can, unaided:** Say what a wealth management firm does and name the three roles that are never the same party — the advisor who instructs, the custodian who holds, and the platform that records. Read a job description in the sector without needing a glossary open.

**Cannot yet:** Distinguish an RIA from a broker-dealer, or say who a trust company is. Explain where any given number on a client statement comes from.

**Observable:** In a kickoff meeting, follows a conversation about "the custodian feed" without silently assuming it means an internal service.

---

## Level 2 — Knows the Map

**Can, unaided:** Draw the industry flow on a whiteboard — RIA, broker-dealer, custodian, clearing firm, transfer agent, trust company, TAMP — with the money and instructions pointing the right way. State why Wilmington is a trust-and-custody centre in terms of Delaware trust law and the Court of Chancery. Ask "which system is the book of record for positions?" as a first question.

**Cannot yet:** Model account ownership. Say what arrives in the nightly file.

**Observable:** Correctly places the employer's own product inside the industry diagram, unprompted, on day two.

---

## Level 3 — Models Ownership and Instruments

**Can, unaided:** Sketch a `Party` / `Account` / `AccountParty` / `Household` model with roles and effective dates, and defend it against "why not just an OwnerId?" Name the common registration types and why a trust account is not a person's account. Explain why identifiers need a cross-reference table rather than a favourite, and name the licensing distinction between CUSIP/ISIN and FIGI.

**Cannot yet:** Reason about tax lots. Anticipate what a corporate action does to history.

**Observable:** In a data-model review, catches a proposed `Account.OwnerId` column and explains the joint-account and trust cases before the analyst has to.

---

## Level 4 — Understands Lots and Basis

**Can, unaided:** Distinguish a position from a holding snapshot and say why both tables exist. Walk a partial sale through FIFO and through specific identification and produce different realized gains. State what a wash sale is, and — the sharp bit — that brokers are only required to track it within the same account for identical CUSIPs. Explain why unknown cost basis must be displayed as unknown, never as zero.

**Cannot yet:** Reason about accruals or the valuation chain. Predict which batch step a break came from.

**Observable:** When a product owner asks for household-wide wash sale tracking, immediately flags that this exceeds what the custodian file provides and asks where the data would come from — rather than estimating the ticket.

---

## Level 5 — Fluent in the Trade Lifecycle

**Can, unaided:** Name the stages from order to settlement. State that T+1 is the current US standard and that settlement is one business day after trade date — and decline to assert a T+0 date because none is scheduled. Explain the as-of trade and why transactions are append-only with both an effective date and an entry timestamp.

**Cannot yet:** Design the overnight cycle. Explain the difference between time-weighted and money-weighted return.

**Observable:** **Asks "is that trade-date or settlement-date?" in a requirements meeting, without being prompted, before the spec is written** — and can say what breaks if the two are mixed on one screen.

---

## Level 6 — Reads the Engine Room

**Can, unaided:** Trace a dividend from declaration through accrual, payment, cash posting, and its effect on market value and on income. Distinguish market value from book value, cash basis from accrual basis. Explain why a price source hierarchy exists and why every valuation must record the price it used and where it came from. Name the ordered steps of a nightly cycle and say which one is a gate rather than a report.

**Cannot yet:** Own the correctness of a reporting surface. Design a fee schedule engine.

**Observable:** Diagnoses "the screen and the statement disagree" as a price-source or as-of-time question rather than an arithmetic bug, and asks for the price provenance record first.

---

## Level 7 — Owns a Reporting Surface

**Can, unaided:** Explain time-weighted vs money-weighted return to a non-technical stakeholder, including why each is the honest answer to a different question, without implying either is a recommendation. Describe GIPS accurately as a voluntary CFA Institute standards regime (2020 edition current) and say what claiming compliance implies for record retention and methodology. Architect "one number everywhere" — computed once per business date into an immutable, versioned results table that every surface reads.

**Cannot yet:** Build billing to audit standard. Own an inbound vendor integration.

**Observable:** In a design review, rejects a proposal that recomputes returns per request, and explains the failure in terms of a client seeing two different numbers in the same afternoon.

---

## Level 8 — Builds to Audit Standard

**Can, unaided:** Implement a tiered fee schedule and know to ask whether the agreement specifies marginal-tier or blended-rate application. Handle advance vs arrears, average daily balance vs period-end, householded breakpoints with pro-rata allocation whose parts sum exactly to the whole, and mid-period prorating. Store every fee with its inputs and schedule version so an eighteen-month-old invoice is reproducible. Insist on `decimal` in every money path and explain the failure mode with reference to [floating point](../floating-point/_index.md).

**Cannot yet:** Design a reconciliation from scratch. Navigate change control and compliance constraints without hand-holding.

**Observable:** Volunteers, before writing code, that the largest-remainder allocation and rounding rule is a business decision needing sign-off — and gets it in writing.

---

## Level 9 — Owns the Pipeline

**Can, unaided:** Read an unfamiliar fixed-width custodian layout, identify record types, as-of date, and control totals, and specify which fields must hard-fail the file rather than coerce. Design idempotent, replayable file loading keyed on custodian/type/business date/sequence, with non-arrival alerting and quarantine. Describe FIX as pre-trade/trade and SWIFT as post-trade messaging, correctly, as complementary stages. Name the vendor categories and the recognizable systems in each — neutrally, with no ranking and no market-share claims.

**Cannot yet:** Set reconciliation tolerance policy or lead break-resolution design. Be the person others ask about the domain.

**Observable:** When told the 2am file arrived at 6am, describes exactly which downstream steps are blocked and what operations will see — from memory, without opening the runbook.

---

## Level 10 — Domain Engineer

**Can, unaided:** Design a reconciliation end to end — the two independently derived sources, the match key, the tolerance and its justification, the break record and its categories, the routing, and the closure workflow — and argue the tolerance in front of operations. Explain why "eventually consistent" is the wrong default for a cash balance and why refusing to publish unbalanced books is correct behaviour. Work inside books-and-records, fiduciary/Reg BI, KYC/AML, and PII constraints while correctly refusing to quote a retention period or threshold from memory. Plan releases around month-end and quarter-end cycles as a matter of course.

**Cannot yet:** (Nothing in this guide's scope. Beyond here lies firm-specific and product-specific depth — and specialist areas such as alternatives, derivatives, and multi-currency, which have their own operational literatures.)

**Observable:** **Is the person in the design review who asks "what does operations see at 7am when this fails?" — and the room recognises it as the right question.** Junior engineers bring domain questions here before they bring them to the business analyst, and the answers hold up.

---

## Quick self-check

If you can do all of the following without notes, you are functioning at Level 5 or above and are safe in a requirements meeting:

- Distinguish trade date from settlement date, and state the current T+1 standard without inventing a T+0 date.
- Say who holds the assets and who merely instructs.
- Explain why the transaction table is append-only.
- Name what a break is and who owns it.
- Say why cost basis is decimal, provenanced, and sometimes legitimately unknown.
