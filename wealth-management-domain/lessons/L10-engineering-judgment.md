# Engineering Judgment in a Regulated Shop

> The whole industry runs on a simple, unforgiving question asked every single night: do these two numbers agree — and if not, why not, who's fixing it, and can you prove it later?

**Tier:** Master
**Lesson handle:** explain it back accurately — you should be able to describe, to a portfolio operations analyst, how a break gets caught, categorized, and closed, and why "eventually consistent" is the wrong instinct for a cash balance.

## TL;DR

- Reconciliation — not the UI, not the API, not the algorithm — is the core technical discipline of this industry. Everything else is built to feed it or survive its gate.
- A reconciliation is two independently derived views of the same fact, joined on a match key, compared within a tolerance, and every disagreement (a "break") gets a documented lifecycle: detect, categorize, assign, investigate, resolve, close.
- Design for **detectability**, not just availability. A system that silently drifts and never alerts anyone is worse than one that goes down loudly. Uptime dashboards measure the wrong thing here.
- "Eventually consistent" as a default is a category error for a cash balance or a position — the industry's whole audit posture assumes that at any queried point in time, the number is either correct-and-final or explicitly marked as pending/estimated. Silent, undated convergence has no place in a ledger.
- Regulation shapes the technical requirements directly: books-and-records rules mean immutable, retrievable history; fiduciary duty and Reg BI shape what recommendations code is allowed to surface and to whom; KYC/AML shapes onboarding data flows; none of this is optional "compliance theater" — it's functional spec.
- PII and non-public information (NPI) discipline is not generic privacy hygiene — it includes information barriers between roles that legally must not see certain data, which is a data-access-control requirement, not just an encryption requirement.
- Change control in these shops exists because a bad release during a valuation or billing window can misstate money that clients see on a statement — this is why deploys freeze around month-end and quarter-end and lower environments run on masked (not real) client data.
- Your best month-one move is not writing code — it's finding out what the reconciliation reports currently say, and asking to shadow a break investigation.

## Intuition

Picture a busy restaurant kitchen at 11pm doing the till. The register says $4,213.50 changed hands today. The manager separately counts the cash drawer, the credit card terminal batch, and the tabs marked "comped." If those three don't sum to $4,213.50, nobody shrugs and says "close enough, it'll even out tomorrow." Somebody stays until it's found — a transposed digit, a comped meal that was never rung in, a card that settled at the wrong terminal. The discrepancy isn't rounded away. It's isolated, named, and either fixed or logged as "why we're $4 short and here's the note explaining it, signed."

Wealth management runs that till-count, every night, across every account, for every dollar and every share, at institutional scale — and it's not just conscientiousness, it's the law. The custodian (who actually holds the cash and securities) and the portfolio accounting system (who tracks what should be there based on every transaction it has ever recorded) are two separate ledgers kept by two separate organizations. They must agree. When they don't, that gap is called a **break**, and the firm has to be able to show, months or years later, exactly when it was found, what it was, and how it got fixed. Nobody is allowed to just wait and see if it disappears.

**What this means for you as an engineer:** almost every feature you touch — trade capture, pricing, billing, reporting — exists either to produce one side of a reconciliation, or to consume its output. If you don't know which reconciliation your table feeds, you don't yet understand what you built.

## What's actually happening

### The shape of a reconciliation

A reconciliation always has the same four ingredients:

1. **Two independently derived views** of the same underlying fact — e.g., the portfolio accounting system's computed position for account A, instrument B, as of business date D, versus the custodian's reported holding for the same triple. "Independently derived" is the whole point: if both numbers come from the same calculation, comparing them proves nothing. One side is usually *internal* (built up transaction-by-transaction inside the firm's own book of record) and the other is *external* (reported by a counterparty — the custodian, a sub-advisor, a pricing vendor).
2. **A match key** — the set of fields that identifies "the same fact" on both sides, so record X on one side is compared to record Y on the other and not to something unrelated. For positions this is typically (account identifier, security identifier, business date). Getting the match key wrong — using the wrong security identifier standard, see [L03](./L03-securities-and-identifiers.md), or a stale account-mapping table — silently corrupts the whole reconciliation by comparing the wrong pairs, or worse, produces phantom breaks that are actually just mismatched keys.
3. **A tolerance** — reconciliations rarely require bit-for-bit equality. A share-quantity break might tolerate zero difference (shares are fungible and countable exactly); a market-value break might tolerate a small dollar-and-cents variance driven by rounding or a stale price tick; a cash break usually tolerates none at all, because cash has no "approximately." Tolerances must be **configured, not hardcoded**, and every change to a tolerance is itself an event someone should be able to audit — "why did the acceptable variance widen from $0.01 to $1.00 in March?" is a question compliance will eventually ask, and "an engineer typed a bigger number to make the alerts stop" is the answer nobody wants to give.
4. **A break lifecycle** — the process a mismatch goes through from being noticed to being closed:
   - **Detect** — the comparison job runs (usually as part of the nightly cycle, see [L06](./L06-portfolio-accounting.md)) and flags any pair outside tolerance.
   - **Categorize** — is this a timing difference (a trade settled today but the custodian file cut off before it posted), a data error (wrong CUSIP mapping), a pricing difference, a corporate-action processing gap, or a genuine loss/error?
   - **Assign** — a named person or team owns the investigation. Not "the system." A person.
   - **Investigate** — someone traces the transaction history on both sides back to the divergence point.
   - **Resolve with documented cause** — the break is closed only once there's a stated reason, not just a matching number. A break that "goes away" on its own next night without an explanation is a red flag, not a relief — it usually means the underlying cause is still there and will recur.
   - **Close** — the resolution and its cause are recorded, timestamped, and retained.

A reconciliation system that only does step 1 (compares numbers and shows a diff) hasn't built the discipline — it's built a spreadsheet. The lifecycle, the ownership, and the audit trail are the actual engineering deliverable.

### Detectability over availability

Most system-design training optimizes for uptime and graceful degradation: if a downstream service is slow, cache the last good value and keep serving; if a write fails, retry silently in the background; if two replicas disagree, let the read path pick one and move on. All of that instinct is dangerous here, because in this domain a stale or wrong number that *looks* fine is far more damaging than an outage.

The industry's actual priority order is:

1. **Never silently show a wrong or stale number as if it were current and correct.**
2. **Fail loudly and specifically** — flag positions as stale, mark values as "priced as of [date/time], not current," or block a nightly cycle from closing (see [L06](./L06-portfolio-accounting.md)) rather than let it complete on bad data.
3. **Then**, and only then, worry about availability and smooth degradation.

This inverts the usual "five nines" instinct. A cash balance that's *unavailable* (system down, try again in ten minutes) is an inconvenience. A cash balance that's *available but silently wrong* — because a reconciliation break was swallowed, or a batch partially completed and served through — can mean a client makes a decision, or a fee gets billed, off a number that was never true. Reconciliation gates exist specifically to convert the second failure mode into the first one: better the report doesn't run tonight than the report runs and lies.

**What this means for the batch:** reconciliation should be a *gate*, not a downstream report. If the nightly cycle's post-valuation reconciliation step finds unexplained breaks over the configured tolerance, the correct default behavior is to halt the cycle (or halt that account's processing) and alert a human — not to publish statements, run billing, or open trading for the next day on unreconciled numbers.

### Eventually consistent is the wrong default for a cash balance

"Eventually consistent" is a fine default when the cost of a stale read is low and bounded (a social feed showing a like-count that's a few seconds behind). It is the wrong default when:

- The number is used to make a real financial decision (can the client withdraw this cash today?).
- The number will be billed on, statemented, or reported to a regulator.
- There is no natural "it converges eventually" backstop — an incorrect cash balance doesn't self-heal, it has to be actively found and fixed via the break process above.

That doesn't mean every system component must be synchronously consistent at all times — it means the domain draws a hard line between **provisional/pending** and **settled/final**, and every screen and API response must make that state explicit rather than blend it away. A pending trade's effect on cash is fine to show as "pending" alongside "settled" cash. What's not fine is silently netting them into one number and calling it current, with no way to tell which regime it's in.

**What this means for the schema:** any balance or position field should carry (or be derivable from) an explicit status — reconciled/unreconciled, as-of business date, and whether it reflects trade-date or settlement-date activity (see [L05](./L05-trade-lifecycle-settlement.md)). "Just show the number" is never a complete requirement in this domain; "show the number, and show what regime it's in" is.

```mermaid
flowchart LR
    A["Internal book of record\n(positions from transactions)"] -->|extract as of business date| M["Match on\naccount + security + date"]
    B["Custodian position file\n(external, independent)"] -->|extract as of business date| M
    M --> C{Within tolerance?}
    C -->|yes| D["Auto-match, close"]
    C -->|no| E["Break created"]
    E --> F["Categorize\n(timing / data / pricing / genuine)"]
    F --> G["Assign to owner"]
    G --> H["Investigate"]
    H --> I["Resolve with\ndocumented cause"]
    I --> J["Close, retained for audit"]
```
*The break lifecycle: two independent views, a match key, a tolerance gate, and a human-owned investigation trail.*

### Books-and-records and auditability

Regulated firms are subject to books-and-records obligations under the Exchange Act (for broker-dealers) and the Investment Advisers Act (for RIAs) — the specifics of *which* records and *how long* are legal questions for compliance and counsel, not something to encode from memory or from a blog post, and this guide deliberately does not quote a retention period, because getting that number wrong in a design doc is worse than leaving it blank. What's safe and useful to internalize architecturally is the *shape* of the obligation:

- Records must be **retrievable**, not just retained — a firm that technically kept the data but can't reconstruct "what did this client's statement say as of this date, and why" in a reasonable timeframe is functionally non-compliant even if no bytes were deleted.
- History must be **reconstructable as it was believed to be at the time**, and separately, **as it was later corrected** — this is exactly the bitemporal pattern from [L05](./L05-trade-lifecycle-settlement.md): effective date plus entry timestamp, so a restatement doesn't erase what was originally reported.
- **Immutability of the record of what happened** is the target, not immutability of "the truth" — corrections are made by appending a reversal and a new entry, never by editing history in place, precisely so an examiner can see both the original and the correction.

**What this means for the schema:** never build an UPDATE-in-place path for anything that has ever been reported to a client or a regulator. If you find yourself writing `UPDATE positions SET quantity = ...`, stop — you almost certainly want an append-only correcting entry with a pointer back to what it corrects, the same discipline as append-only tax lots in [L04](./L04-positions-lots-cost-basis.md).

### The regulatory layer, conceptually

You do not need to become a compliance officer, but you need enough of the shape to model data and permissions correctly and to not ask a naive question in a requirements meeting.

- **Fiduciary duty (Investment Advisers Act of 1940).** RIAs owe clients the highest standard of care — duties of loyalty and care, meaning recommendations must be in the client's best interest and conflicts of interest must be disclosed. Architecturally this shows up as: conflict-of-interest flags need to be modelable and disclosable (e.g., "this account holds a proprietary fund the firm also earns a fee on" needs to be a queryable fact, not just a footnote in a PDF).
- **Regulation Best Interest (Reg BI).** A separate, SEC-level standard that applies to broker-dealers making recommendations to retail customers, with a compliance date of June 30, 2020, and — confirmed by FINRA's 2026 exam-priorities materials — still an active examination focus as of 2026. The engineering-relevant point: if a broker-dealer's system generates or surfaces a recommendation (an account type, a rollover suggestion, a strategy), the system needs to be able to show *what basis* the recommendation was made on and to whom it was shown — this is fundamentally an audit-trail requirement on recommendation logic, not just on trade execution.
- **Form ADV.** The disclosure document RIAs file with the SEC/state regulators — Part 1 is structured firm data, Part 2 is the narrative brochure disclosing fees, conflicts, and business practices. If you're building anything that touches fee schedules or conflicts (see [L08](./L08-fees-billing-revenue.md)), know that the numbers you store may need to trace back to what's publicly disclosed in the firm's ADV — a fee schedule in the system that silently diverges from the disclosed one is a compliance problem, not just a data-quality one.
- **KYC/AML under the Bank Secrecy Act framework.** Firms must know who their customers are and screen for money-laundering risk at onboarding and on an ongoing basis. Described only at this conceptual level deliberately — specific thresholds and rule citations are compliance/legal territory, not something to hardcode from memory. What's stable and useful: this is why account-opening workflows collect and retain identity documentation, why there's a distinct "client identity verification" step separate from "account registration" in the onboarding flow (tying back to the Party model in [L02](./L02-clients-accounts-ownership.md)), and why that data has its own retention and access rules distinct from ordinary account data.

None of the above is something you'll implement wholesale — it's context so that when a business analyst says "this needs to go through KYC re-verification" or "compliance flagged this as a Reg BI disclosure gap," you understand which layer of the system they mean and don't waste the meeting asking what the acronym stands for.

### PII, NPI, and information barriers

Two related but distinct concerns:

- **PII (personally identifiable information)** — the standard privacy concern: SSNs, addresses, dates of birth, account numbers. Same discipline as any regulated consumer data system (see the privacy-compliance-law and data-privacy-pii-lifecycle guides linked below) — encryption at rest and in transit, minimized exposure in logs, masked in lower environments (more below).
- **NPI (non-public information) and information barriers** — a wealth-management-specific wrinkle. Certain employees (e.g., research analysts who may have advance knowledge of a firm's own trading intentions, or staff with access to material non-public information about a client relationship) must be structurally prevented from seeing or acting on information available to a different part of the firm. This is sometimes called a "Chinese wall" or "ethical wall." Architecturally this is **not** a UI hiding problem — it's an **authorization boundary** that needs to be enforced at the data-access layer (row-level or attribute-level access control), because the risk isn't an ugly screen, it's a person with a role on one side of the wall being able to query their way to information they are legally barred from having, regardless of what the UI shows them.

**What this means for the schema:** if the requirements mention "some users should never see X," the first question is whether that's an ordinary UI permission (fine to gate in the presentation layer) or an information-barrier requirement (must be enforced in the data layer, ideally with an audit log of who queried what, because the barrier itself may need to be provable to a regulator later). Ask which one it is before you build it — see the workflow below.

### Change control, masked environments, and the release calendar

Two operational habits that surprise engineers coming from consumer software:

- **Lower environments are masked, not real.** Dev, test, and staging environments should never contain real client PII or real account balances — not because someone might casually look, but because a lower environment typically has weaker access controls, more people with access, and less audit rigor than production, and a books-and-records-grade audit trail generally does not exist for what happens in staging. Test data should be synthetic or masked/tokenized from production, with the same *shape* (same distributions, same edge cases: negative cash, corporate-action-adjusted lots, multi-currency accounts) but no real identities or real dollar amounts tied to real people.
- **Deploys avoid month-end and quarter-end.** The nightly cycle (see [L06](./L06-portfolio-accounting.md)) that computes positions and valuations, the performance numbers (see [L07](./L07-performance-and-reporting.md)), and the fee billing run (see [L08](./L08-fees-billing-revenue.md)) are all at their highest stakes right around period boundaries — that's when statements go out, quarterly performance gets reported, and fees get billed. A bug introduced by a release during that window doesn't just break a feature, it can misstate a number a client sees on paper, which is a much harder thing to quietly fix than a UI glitch. Firms typically define change-freeze windows around these dates, and any change that must go in during a freeze goes through a heavier, explicitly-approved emergency-change process rather than the normal pipeline.

**What this means for you:** when planning any change to pricing, accounting, billing, or reporting logic, the first question is "what does the release calendar look like, and are we inside a freeze window" — not "when can I ship this." Asking that question in month one is itself a strong signal that you understand the domain.

## What this means for the schema

The reconciliation discipline needs first-class modeling, not an ad-hoc comparison script. A minimal illustrative shape:

```
ReconciliationRun
  run_id (PK)
  business_date
  recon_type            -- e.g. 'position', 'cash', 'transaction'
  source_a_system        -- e.g. 'internal_book_of_record'
  source_b_system        -- e.g. 'custodian_feed'
  started_at, completed_at
  status                  -- 'in_progress' | 'completed' | 'blocked'

ReconciliationBreak
  break_id (PK)
  run_id (FK -> ReconciliationRun)
  match_key               -- e.g. (account_id, security_id, business_date) serialized
  value_a, value_b        -- the two independently derived values
  difference              -- value_a - value_b, in the relevant unit (shares, currency)
  tolerance_applied        -- the configured tolerance in effect at run time, captured verbatim
  category                -- 'timing' | 'data_error' | 'pricing' | 'genuine_loss' | 'unclassified'
  assigned_to              -- person/team, not a system
  status                  -- 'open' | 'investigating' | 'resolved' | 'closed'
  resolution_cause         -- required, free text or coded reason, non-null before close
  resolved_at, closed_at
  created_at (append-only; never updated in place)
```

Key modeling decisions this shape enforces:

- **`tolerance_applied` is captured per-run, not looked up live.** If tolerances are configurable, you need to know what tolerance was actually in effect when a given break was raised or auto-matched, even if the configuration changes later — otherwise you can't answer "why didn't this get flagged in March" six months from now.
- **`resolution_cause` is required before `status` can become `closed`.** The database (or the application layer enforcing it) should make it structurally impossible to close a break with no stated reason — this is the difference between a real reconciliation process and a dashboard that just stops showing red numbers.
- **`ReconciliationBreak` rows are append-only.** A correction to a break record is a new row referencing the old one, not an UPDATE — same discipline as append-only tax lots ([L04](./L04-positions-lots-cost-basis.md)) and reversal-based trade corrections ([L05](./L05-trade-lifecycle-settlement.md)).
- **`match_key` is explicit and versioned in spirit**, because match-key logic (which fields, which identifier standard) can itself change, and a break that "appeared" after a match-key change is a different animal from a genuine new discrepancy.

## The workflow (copy this)

When you're dropped into a requirements or design conversation involving anything that touches money, positions, or client data, ask — roughly in this order:

1. **"What's the book of record for this number, and what's it being reconciled against?"** Every important number has a counterpart it must agree with. If nobody in the room can answer this, that's the actual requirement hiding under the feature request.
2. **"What's the match key, and what's the tolerance?"** Get specific — which fields, what unit, what threshold, and is it configurable or hardcoded today.
3. **"What happens today when this doesn't match — who gets told, and what do they do?"** If the answer is "nothing, it just doesn't happen" or "someone notices eventually," that's a gap, not a non-issue.
4. **"Is this number final or provisional, and how does the UI/API communicate that?"** If the answer is "we just show the latest value," push on whether that's actually acceptable for this particular number (cash almost always needs the distinction; some analytics may not).
5. **"Does this touch NPI or an information barrier?"** If yes, confirm whether the access control needs to be enforced at the data layer, not just hidden in the UI, and whether querying it needs to be logged.
6. **"Where does this land in the release calendar — is there a freeze window I need to plan around?"** Ask this before estimating, not after a broken deploy during month-end.
7. **"If this number is wrong six months from now, how would we find out, and how would we reconstruct what happened?"** This is the books-and-records question in plain language — it tests whether your design supports the audit trail the firm is legally obligated to be able to produce.

## Produce the artifact

Build a one-page **break-lifecycle glossary** you'd actually hand a new teammate — the terms this specific team uses, mapped to the general concepts above (fill in the left column with your firm's actual vocabulary once you learn it; the right column is the durable concept):

| Firm's term (fill in month one) | General concept |
|---|---|
| ? | Reconciliation run / batch |
| ? | Break (the mismatch itself) |
| ? | Break category (timing / data / pricing / genuine) |
| ? | Tolerance / threshold |
| ? | Break owner / assignee |
| ? | Resolution cause code |
| ? | "As-of" business date vs. "as-of" report/statement date |
| ? | Information barrier / restricted list |
| ? | Change-freeze window |

Filling in that left column accurately in your first two weeks — by attending a break review meeting and asking what each internal term maps to — is a more valuable early deliverable than any code you'll ship in that time.

## Pitfalls

- **Treating a reconciliation as a report instead of a gate.** If breaks are surfaced after the numbers are already published to clients or used to bill fees, the reconciliation caught the problem too late to matter.
- **Hardcoding tolerances in application code.** Tolerances change, need to be auditable, and often differ by account type or asset class — they belong in configuration with a change history, not a magic number in a comparison function.
- **Auto-closing or auto-suppressing recurring breaks.** A break that recurs every night and gets silently auto-matched because "it's always off by the same amount" is not resolved — it's a standing, undiagnosed error that's been normalized. It needs a documented cause like any other break, even if the fix is "known issue, ticket filed."
- **Confusing UI-level hiding with an information barrier.** Restricting NPI by hiding a field in a component, while the underlying API or query layer still returns it to anyone with the right session, is not an information barrier — it's a false sense of one, and it will not survive a regulatory exam or a curious engineer with API access.
- **Building "eventually consistent" caching into cash or position balances by default.** Import the instinct from consumer-scale distributed systems and this is where it bites hardest — asynchronous replication that "catches up" without an explicit pending/settled distinction reads, to this domain, as an unexplained temporary wrong answer.
- **Testing and staging with real client data, lightly obfuscated.** "We just changed the names" is not masking; if the account numbers, balances, and transaction history are real, it's production data with different labels, and it inherits production's compliance obligations without production's controls.
- **Shipping accounting, pricing, or billing changes without checking the release calendar.** A perfectly correct fix, deployed during a month-end freeze without the heavier approval process, can look procedurally identical to an unreviewed change if something goes wrong afterward.
- **Assuming "no error in the logs" means the numbers are right.** The entire premise of reconciliation is that individually correct-looking components (a good trade feed, a working pricing job, a clean batch run) can still produce a wrong aggregate. Absence of exceptions is not evidence of correctness in this domain — only a passing reconciliation is.

## Common misconception

> "If nothing threw an error and the batch completed successfully, the numbers must be right."

Wrong — a clean run only means every step executed without an exception. It says nothing about whether the custodian's independent view agrees with what your system computed. That agreement is a separate, deliberate check, and it's the one that's actually load-bearing for whether the client's statement is correct.

> "Eventual consistency is always the more resilient design; strict consistency is old-fashioned."

Wrong for this domain's ledger-of-record data. Resilience here means the system can tell you, at any moment, precisely which numbers are final and which are provisional — never means it silently converges to an answer that was wrong in the meantime with no record that it was ever wrong.

> "Compliance requirements are the legal team's problem, not something that should shape the schema."

Wrong — fiduciary duty, Reg BI, and books-and-records obligations directly determine what must be immutable, what must be retrievable and by when, and what data a given role is legally allowed to see. These are functional requirements with a regulatory citation attached, not a separate layer bolted on afterward.

## Check yourself

<details><summary>What are the four required ingredients of a reconciliation, and why does "two independently derived views" matter specifically?</summary>
Two independently derived views of the same fact, a match key, a configured/audited tolerance, and a break lifecycle (detect, categorize, assign, investigate, resolve with documented cause, close). Independence matters because comparing two numbers that both came from the same calculation proves nothing — the comparison only has value if a divergence would reveal a real error in one side or the other.
</details>

<details><summary>Why is "detectability over availability" a better design priority than "five nines uptime" for this domain?</summary>
Because a silently wrong-but-available number (e.g., a stale or unreconciled balance served as if current) can cause a real financial decision or a misstated client statement, which is harder to undo than an outage. The system should fail loudly and specifically (block the cycle, flag as stale/pending) rather than smoothly serve a number that hasn't been proven correct.
</details>

<details><summary>Why is "eventually consistent" the wrong default for a cash balance specifically?</summary>
Because cash balances are used for real decisions and reporting, and unlike many consumer systems there's no self-healing convergence — an incorrect cash figure doesn't resolve itself, it requires an active break investigation. The domain instead uses an explicit pending/settled distinction rather than blending states together and hoping they converge.
</details>

<details><summary>What's the difference between an ordinary UI permission and an information-barrier requirement, and why does it matter for where you enforce it?</summary>
An ordinary UI permission just controls what's shown on screen and can be enforced in the presentation layer. An information barrier (for NPI, restricted lists, etc.) is a legal requirement that certain people never access certain data regardless of interface — it must be enforced at the data-access/authorization layer, ideally with query-level audit logging, because a UI-only restriction can be bypassed via direct API or query access.
</details>

<details><summary>Why shouldn't you hardcode a books-and-records retention period into a design doc from memory?</summary>
Because the specific retention periods and rule citations are legal/compliance determinations that change and vary by record type and regulator, and getting them wrong in a design artifact creates a false sense of compliance. The safe architectural target is qualitative: retrievable, reconstructable (as originally reported and as later corrected), and immutable in the sense of never editing history in place — the exact numbers should come from compliance, not from an engineer's recollection.
</details>

<details><summary>Why do firms avoid releasing changes to accounting, pricing, or billing logic around month-end and quarter-end?</summary>
Because those windows are when the nightly cycle's output gets used for statements, performance reporting, and fee billing — the highest-stakes moment for those numbers to be correct. A bug introduced right before or during that window risks misstating figures that go out to clients on record, which is far costlier to unwind than a bug in a quieter period, so firms define change-freeze windows and require heavier approval for anything that must go in during one.
</details>

## Terms used

- Reconciliation, break, match key, tolerance — see [../dictionary.md](../dictionary.md)
- Book of record — see [../dictionary.md](../dictionary.md)
- Fiduciary duty, Regulation Best Interest, Form ADV, KYC/AML — see [../dictionary.md](../dictionary.md)
- PII, NPI, information barrier — see [../dictionary.md](../dictionary.md)
- Change freeze, masked environment — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L06 — Portfolio Accounting: The Engine Room and the Overnight Cycle](./L06-portfolio-accounting.md) — where the reconciliation gate sits in the nightly batch.
- [L09 — Data Flows, Files, and the Vendor Landscape](./L09-data-flows-and-vendors.md) — the custodian file that supplies one of the two independent views.
- [L05 — The Trade Lifecycle: Trade Date, Settlement Date, and the Append-Only Ledger](./L05-trade-lifecycle-settlement.md) — the append-only, bitemporal discipline that underlies auditability.
- [L08 — Fees, Billing, and Revenue](./L08-fees-billing-revenue.md) — why billing runs are especially sensitive to release timing.
- Companion guides: [../../data-privacy-pii-lifecycle/_index.md](../../data-privacy-pii-lifecycle/_index.md), [../../authorization/_index.md](../../authorization/_index.md), [../../incident-response/_index.md](../../incident-response/_index.md), [../../zero-downtime-operations/_index.md](../../zero-downtime-operations/_index.md), [../../floating-point/_index.md](../../floating-point/_index.md), [../../risk-management/_index.md](../../risk-management/_index.md)
