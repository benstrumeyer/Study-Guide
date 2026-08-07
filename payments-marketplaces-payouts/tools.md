# Payments, Marketplaces & Payouts: Tools

> The staff engineer's instrument panel for a two-sided money system — the small set of tools that let you point at any dollar in flight and say who owns it, who's liable, and when it moves next.

Most of the tools here are not command-line utilities. In a marketplace the "instruments" are a handful of ledgers, event logs, simulators, and one drawing you keep on the wall. The tutorial teaches you the provider's SDK. This page is about what a staff engineer actually reaches for when a seller emails "why is my deposit $47 short" or a buyer disputes a charge you paid out three weeks ago. The spine from [concepts](./concepts.md) holds the whole time: the provider owns money-truth, your DB mirrors it, webhooks sync them, reconciliation heals drift. Every tool below is a way of interrogating one of those four things.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| Provider dashboard (Connect view) | "What does money-truth say happened, right now, for this account?" | First stop for any single-transaction or single-seller question. |
| Balance-transaction ledger | "Name every cent: what fees, transfers, refunds, and adjustments composed this balance or this payout?" | Any "why is this amount this amount" question — the [Rung 7](./lessons/L07-payout-scheduling-reconciliation.md) workhorse. |
| Webhook / event log | "What did the provider *tell* us, when, and did we act on it?" | When your DB and the dashboard disagree — a sync problem, not a money problem. |
| Connected-account requirements inspector | "Why can't this seller get paid?" | Payouts blocked, funds stuck in pending, onboarding stalls — [Rung 4](./lessons/L04-kyc-kyb-identity.md). |
| Test clocks / time simulation | "What will this account's payouts and holds do over the next 30 days?" | Before shipping any payout schedule, escrow release, or reserve policy. |
| Idempotency keys | "Did this money movement already happen, or am I about to do it twice?" | Every write that moves money — a discipline, not an afterthought. |
| The funds-flow / liability map | "For this dollar, who owns it, who's liable, when does it move?" | Design time, incident time, and every architecture review — [Rung 10](./lessons/L10-marketplace-money-architecture.md). |
| Your reconciliation report | "Where does our mirror disagree with money-truth, per account?" | Runs on a schedule; you read it when drift or a shortfall is suspected. |

## Core tools, deeply

### Provider dashboard (the Connect view)
**What it is.** The provider's own window onto money-truth — every charge, transfer, application fee, payout, dispute, and connected account, as the system of record sees them. In a marketplace it has a second dimension billing never had: you can pivot from the *platform* balance down into any individual *connected account* and see that seller's world.

**How a staff engineer actually uses it.** Not as a browsing tool — as a tie-breaker. When your database says one thing and a human says another, the dashboard is the referee, because it *is* the money. The move is to resist debugging in your own code first; open the dashboard, find the object, and read its actual state and its event history. Half of "our system is broken" turns out to be "our mirror is stale and the dashboard was right all along," which reclassifies the whole investigation from a money bug to a sync bug.

**Power move.** Follow the object graph by ID instead of by search. A payout links to the balance transactions it bundled; each balance transaction links back to a charge, transfer, or fee; a charge links to its disputes and refunds; a transfer links to its destination account. Starting from any one object and walking the links reconstructs an entire order's money story without guessing.

**Blind spot.** It shows you the provider's truth, never your *intent*. It cannot tell you what your code meant to do, which webhook you dropped, or why your DB says the order shipped. It answers "what is true of the money," never "what did we believe and why did we act."

### The balance-transaction ledger
**What it is.** The line-item truth underneath every balance and every payout: one row per movement — a charge, a processing fee, an application fee, a transfer, a refund, a dispute debit, an adjustment. A payout is a *batch* of these rows, net of the deductions. This is the ledger [Rung 7](./lessons/L07-payout-scheduling-reconciliation.md) is built on.

**How a staff engineer actually uses it.** To reopen the sealed envelope. A seller's payout is a single number to them and a sum of dozens of rows to you. When they ask why a deposit is what it is, you pull the balance transactions that composed that payout, group them by type, and the answer falls out: this much in sales, minus this much in processing fees, minus your application fee, minus a refund from last week, minus a rolling-reserve hold. You never argue about the number — you itemize it.

**Power move.** Reconcile against this ledger, not against charges. Charges tell you what came in; the balance-transaction ledger tells you what actually *settled* net of everything, which is the only figure that matches the seller's bank statement. Matching payouts to orders through this ledger is what makes "every cent has a name" true instead of aspirational.

**Blind spot.** It is a financial ledger, not a causal one. It shows that a reserve was held or a transfer reversed — it does not tell you *which risk rule* fired or *which dispute* triggered the reversal. It's the "what," never the "why fired."

### The webhook / event log
**What it is.** The provider's record of every event it emitted and, if you instrument it, your record of whether you received and processed each one. This is the sync channel of the spine made inspectable.

**How a staff engineer actually uses it.** As the first place to look when the dashboard and your DB disagree. That disagreement is almost always a webhook you dropped, processed out of order, or handled non-idempotently. You line up the event stream against your own processing log and find the gap: the event the provider swears it sent and your handler has no trace of, or the one you processed twice. The provider's event log plus your ingestion log together localize the fault to a single missed or double-applied message.

**Power move.** Treat webhook *replay* as a first-class recovery tool, not an emergency. When you find a dropped event, re-delivering it through an idempotent handler heals the mirror without hand-editing your database — which you should almost never do, because hand-edits desync you from money-truth in a way the next reconciliation run will flag as *new* drift.

**Blind spot.** Events tell you the provider tried to notify you; they cannot prove your handler's side effects completed. An event marked delivered and a database row that never updated both point at the same bug — a handler that acknowledged before it finished — and the event log alone can't see that half.

### Connected-account requirements inspector
**What it is.** The machine-readable gate from [Rung 4](./lessons/L04-kyc-kyb-identity.md): the structured list of what a connected account still owes before it can receive payouts — identity documents, tax ID, beneficial owners, a verified bank account — and which capabilities are consequently enabled or disabled.

**How a staff engineer actually uses it.** As the definitive answer to "why is this seller's money stuck." A seller with funds sitting in pending and no payout is almost never a payout-*engine* bug; it's an account that fell back into "requirements due" — a document expired, a threshold was crossed, a sanctions re-check triggered. You read the requirements state before you touch any payout code, because verification is an ongoing state, not a one-time checkbox, and an account can silently regress.

**Power move.** Wire the requirements state into your own seller-facing UI and alerting *before* it blocks a payout. The requirements object usually distinguishes what's due now from what will become due at a future threshold — surfacing the future set turns a payout-day emergency into a routine "please upload this" nudge weeks ahead.

**Blind spot.** It tells you what's missing, not why a submission was *rejected* by the underlying verification. "Document required" and "document received but not accepted" can look similar from the outside; resolving the second often means the provider's support, not your code.

### Test clocks / time simulation
**What it is.** The provider's mechanism for advancing a test-mode account's clock so time-dependent behavior — payout schedules, hold windows, reserve releases, dispute deadlines — happens on demand instead of over real weeks.

**How a staff engineer actually uses it.** To make the three clocks of [Rung 2](./lessons/L02-charge-hold-payout.md) visible before production does. Charge, hold, and payout happen on separate timelines, and most schedule bugs only appear when those timelines interact — a payout that fires before an escrow release, a reserve that never rolls off. You script the scenario, advance the clock, and watch the sequence, rather than shipping a payout policy you've only reasoned about on paper.

**Power move.** Simulate the *adversarial* timeline, not the happy one: buyer disputes the day after payout, seller's balance already emptied. That's the [Rung 8](./lessons/L08-chargebacks-disputes-refunds.md) clawback-into-negative-balance case, and it's the one you most want to have watched happen in test before it happens in prod.

**Blind spot.** It simulates the passage of time and the provider's scheduled behavior — it does not simulate real bank rails, real card-network dispute timing, or real ACH return delays. It's a clock, not a bank.

### Idempotency keys
**What it is.** The load-bearing discipline inherited from the [billing guide](../billing-and-subscriptions/_index.md): a caller-supplied key that lets you retry a money-moving request safely, because the provider returns the original result instead of doing it twice.

**How a staff engineer actually uses it.** As a design constraint on every write that moves money — charge, transfer, refund, payout trigger — not a patch added after a double-charge incident. The rule of thumb: any operation that would be a disaster to run twice gets a deterministic key derived from the business event (this order, this transfer), so a network retry, a redelivered webhook, or a duplicate queue message collapses to one movement.

**Power move.** Extend the same thinking to your *own* internal steps, not just the provider call. If your handler transfers to a seller and then writes a local row, both need to be replay-safe together, or a retry that succeeds at the provider and fails locally leaves you paying twice on the next attempt.

**Blind spot.** Idempotency protects against duplicate *execution*; it does nothing about wrong *intent*. A perfectly idempotent transfer of the wrong amount to the wrong account executes exactly once, wrongly.

### The funds-flow / liability map
**What it is.** Not software — a diagram. The single most useful artifact in this domain ([Rung 2](./lessons/L02-charge-hold-payout.md), [Rung 10](./lessons/L10-marketplace-money-architecture.md)): the drawing of money coming in one corner of the triangle, being split, held, and routed out another, annotated with *who is liable* at each stage under the Connect model you chose at [Rung 3](./lessons/L03-platform-vs-connected-accounts.md).

**How a staff engineer actually uses it.** As the shared mental model that keeps a room honest. When someone proposes a change — a new hold policy, a faster payout, a different fee split — you trace the proposal on the map and watch where liability moves. Most bad marketplace decisions are invisible in code and obvious on the map: "so in this version, we've paid the seller before the dispute window closes." It's also the fastest onboarding tool you have for a new engineer.

**Power move.** Keep a per-Connect-model version. The liability map for direct-on-seller charges is a different picture from separate-charge-then-transfer, and having both side by side makes the [Rung 3](./lessons/L03-platform-vs-connected-accounts.md) tradeoff — whose name is on the receipt, who eats the dispute — a picture instead of an argument.

**Blind spot.** It's a model, and models lie by omission. It shows the paths you drew; it won't warn you about the currency conversion, the tax obligation, or the edge case you didn't think to draw. Trust it for structure, never for completeness.

## Choosing under pressure

**"A seller says their payout is wrong."** Balance-transaction ledger first. Pull the transactions that composed that specific payout, group by type, and itemize. Do not open your own code until the provider's own math disagrees with the seller — which is rare.

**"Our dashboard and our database disagree."** Webhook/event log first. This is a sync bug until proven otherwise. Find the dropped, doubled, or out-of-order event; replay it through an idempotent handler; let reconciliation confirm the mirror healed. Reach for your DB writes last and reluctantly.

**"A seller's funds are stuck in pending."** Requirements inspector first. Verification regressed far more often than the payout engine broke. Confirm the account is actually payout-eligible before you suspect a single line of scheduling code.

**"A disputed charge is clawing back money we already paid out."** Liability map first, then the ledger. The map tells you *whose* balance the reversal lands on under your model; the ledger tells you whether that balance can cover it. Together they tell you whether you're about to drive a connected account negative — the real emergency of [Rung 8](./lessons/L08-chargebacks-disputes-refunds.md).

## Setup that pays rent

The staff move is that the incident is not the time to add logging. In a money system the cost of missing instrumentation is not a slow debug — it's an unanswerable question in front of a seller or an auditor. Configure these *before* you need them:

- **A correlation ID that spans charge → split → hold → transfer → payout.** One order touches many provider objects on many clocks. If you can't join them by a single business ID in your logs, every incident starts with a reconstruction project. Thread the ID through from the buyer's checkout to the seller's deposit.
- **Idempotency keys on every money write from day one.** Retrofitting them after the first double-charge means auditing history to find the damage. They're cheapest when they're a convention, not a fix.
- **Webhook ingestion logging with received-vs-processed as distinct facts.** Record that you *received* an event separately from that you *finished* handling it. The gap between those two is where dropped-side-effect bugs hide, and you can only see the gap if you logged both halves.
- **Reconciliation running on a schedule, with per-connected-account granularity.** Reconciliation you turn on during an incident tells you today's drift; reconciliation that's been running tells you *when* drift started, which is the actual diagnostic. Scope it per seller so a shortfall points at an account, not just a total.
- **Requirements-state monitoring pushed ahead of the payout date.** Alert on accounts drifting toward "requirements due" before a payout fails, so verification regressions surface as nudges, not emergencies.
- **A liability map checked into the repo, next to the code.** Stale on the wall is worse than absent. Keep it in version control so it changes when the money flow changes, and so a reviewer can diff the *money* alongside the diff of the code.

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when these instruments show something wrong.
- [The route up (concepts)](./concepts.md) — the ten rungs these tools serve.
- [Billing & Subscriptions](../billing-and-subscriptions/_index.md) — the one-sided spine this guide builds on.
- [Webhooks](../webhooks/_index.md) — the sync channel, deep.
