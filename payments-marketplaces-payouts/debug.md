# Payments, Marketplaces & Payouts: Debugging at Staff Level

> How a two-sided money system fails, how to triage it in the first fifteen minutes, and when a staff engineer stops root-causing a money bug and stabilizes instead — because in this domain, every minute of investigation can be a minute of money moving the wrong way.

Debugging a marketplace is not like debugging a service. A crashed service is down and everyone knows it; a broken money flow keeps *working*, cheerfully paying the wrong party the wrong amount, and the first symptom is often a human — a seller, a support ticket, an auditor — not an alert. The stakes are asymmetric: a read bug shows stale data, a write bug moves real money you may not get back. This playbook assumes the spine from [concepts](./concepts.md): provider owns money-truth, your DB mirrors it, webhooks sync them, reconciliation heals drift, idempotency is load-bearing. Almost every bug below is one of those four relationships broken.

## How this layer fails

The characteristic failure modes of a two-sided money system, specific to *this* triangle:

- **Mirror drift.** Your DB and the provider's money-truth disagree. A dropped or double-processed webhook ([Rung 2](./lessons/L02-charge-hold-payout.md) sync) leaves your order marked unpaid while the buyer was charged, or paid while the charge failed. This is the single most common class and the least alarming-looking — nothing crashes.
- **Split arithmetic errors.** The seller's share, your application fee, and the processor's cut don't add up to the buyer's charge ([Rung 5](./lessons/L05-split-payments-and-fees.md)). A cent rounded the wrong way, a fee taken from the wrong party, a multi-seller cart that transferred twice to one seller and never to another.
- **Wrong-clock bugs.** Charge, hold, and payout are three verbs on three clocks ([Rung 2](./lessons/L02-charge-hold-payout.md)), and the bug is one of them firing at the wrong time — a payout that releases before the escrow condition ([Rung 6](./lessons/L06-escrow-and-delayed-payouts.md)), a hold that never releases, a reserve that never rolls off.
- **Stuck funds.** Money sitting in pending with no payout, almost always because a connected account regressed into "requirements due" ([Rung 4](./lessons/L04-kyc-kyb-identity.md)) — an expired document, a crossed threshold, a re-triggered sanctions check — not because the payout engine broke.
- **Clawback into empty.** A dispute or chargeback after payout ([Rung 8](./lessons/L08-chargebacks-disputes-refunds.md)) tries to reverse money the seller already withdrew, driving the connected account negative. The failure isn't the reversal — it's that there's nothing to reverse *from*, and the liability lands somewhere you may not have planned.
- **Reconciliation shortfall.** The totals don't tie out: the sum of what you believe you owe sellers doesn't match money-truth's balance ([Rung 7](./lessons/L07-payout-scheduling-reconciliation.md)). This is drift that accumulated silently until a number failed to match.
- **Refund-order errors.** A refund across a split unwinds the seller's share and your application fee in the wrong order or not at all ([Rung 8](./lessons/L08-chargebacks-disputes-refunds.md)), leaving the platform having refunded the buyer out of its own pocket while the seller keeps their share.

## The triage sequence — the first fifteen minutes

Order matters here, and the order is not arbitrary. You are trying to answer one question before all others: **is money currently moving wrongly, or has it already moved wrongly and stopped?** The first controls whether you mitigate immediately; everything else is diagnosis.

1. **Blast radius and direction — is money still flowing wrong right now?** First look: is this one account or many, and is the bad behavior ongoing or finished? A one-off historical discrepancy on one seller is a diagnosis job. A pattern firing on every new order is an *ongoing* leak — you jump to mitigation (see the last section) before you finish understanding it. You look here first because in a money system the cost of the bug grows every minute it runs.

2. **Money-truth vs mirror — who's actually wrong?** Second look: open the provider dashboard for the affected object and compare it to your DB. This single comparison forks the entire investigation. If the provider is right and your DB is stale, it's a **sync bug** — go to the webhook log, and *no money is actually lost*, which downgrades the urgency. If the provider itself shows the wrong money movement, it's a **real money bug** — your code told the provider to do the wrong thing, and the urgency stays maximal. You do this second because it tells you which of two completely different investigations you're in.

3. **The event trail — what did we tell the provider, and what did it tell us?** Third look: walk the event history on the object and your own webhook-ingestion log side by side. For a sync bug, you're hunting the dropped, doubled, or out-of-order event. For a real money bug, you're finding the request your code sent that moved the money — and the business event that triggered it. You look here third because by now you know which trail to read.

The discipline: resist the instinct to open your application code first. In a mirror-drift bug — the most common kind — your code is innocent and the bug is a missed message. Reading code first sends you debugging logic that was never wrong.

## Localizing the fault — cutting the search space

The domain gives you natural bisection lines. Use them to halve the problem instead of reading everything:

- **Bisect by clock.** A wrong-amount-or-timing bug lives in exactly one of charge, hold, or payout. Ask *which verb* is wrong: did the buyer get charged the right amount (charge is clean), did the funds sit for the right window (hold is clean), did the right net leave for the seller (payout is clean)? The first verb that's wrong is your half. This collapses a vague "the money is off" into a specific stage.
- **Bisect by party.** Is the buyer's side wrong, the seller's side wrong, or the platform's cut wrong? The [Rung 5](./lessons/L05-split-payments-and-fees.md) arithmetic has three pockets; check which pocket holds the wrong amount and you've eliminated two-thirds of the code.
- **Bisect by the money-truth/mirror line.** Established in triage but worth repeating as a bisection tool: the provider is either right or wrong. Right-provider halves you into sync/webhook code; wrong-provider halves you into your money-movement code. These two halves share almost no lines.
- **Bisect by time via reconciliation.** If reconciliation has been running, its history tells you *when* drift began. Bisect the timeline: find the first reconciliation run that failed to tie out, and the change or event just before it is your suspect. This is why scheduled reconciliation is a debugging tool, not just a safety net.
- **Bisect by account scope.** One account wrong points at that account's state — its requirements, its reserve, its Connect configuration. Many accounts wrong points at shared code or a shared config change. The count of affected sellers is itself a bisection.

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

**The clawback-into-negative-balance race ([Rung 8](./lessons/L08-chargebacks-disputes-refunds.md)).** A chargeback lands after the seller has withdrawn. The money to reverse isn't there. The nightmare is that this is a *timing* problem you can't fix reactively — by the time you see it, the funds are gone. Cornering it is proactive: you use test clocks to simulate "dispute the day after payout, balance already empty" *before* production, and you decide in advance whose balance eats it and what your reserve policy ([Rung 9](./lessons/L09-fraud-and-risk-two-sided.md)) holds back. At incident time, the only move is recovery mechanics; the actual fix was a design decision made months earlier.

**The double-transfer heisenbug.** A webhook redelivers, a queue message duplicates, or a retry fires, and a seller gets paid twice. It's a heisenbug because it only appears under retry conditions you can't easily reproduce, and it self-heals in logs that don't record the duplicate. You corner it with idempotency keys derived from the business event — so the second transfer collapses into the first — and you *prove* it's cornered by finding the duplicate in the event log and confirming your handler returned the original result instead of moving money again.

**The rounding-drift shortfall.** Split arithmetic rounds a fraction of a cent per transaction; across a million transactions the platform is short by real money, or a seller is. It's a prod-only bug — invisible at test volumes — and it presents as a reconciliation shortfall that grows. Corner it by reconciling against the balance-transaction ledger (the settled net, not your computed net) and finding the systematic gap; the fix is deciding explicitly who absorbs the sub-cent remainder, per [Rung 5](./lessons/L05-split-payments-and-fees.md).

**The stale-mirror phantom.** Support swears an order is unpaid; the buyer swears they were charged. Both are right: the charge succeeded at the provider and the confirming webhook never landed, so your DB still says unpaid. It looks like a money bug and is actually a sync bug. Corner it by going to money-truth first (triage step 2) — the dashboard shows the charge — then replaying the dropped event through an idempotent handler to heal the mirror. Never hand-edit the DB to "fix" it; that creates *new* drift the next reconciliation flags.

**The requirements-regression stall.** A seller was getting paid for months, then payouts silently stopped. No code changed. A document expired or a volume threshold tripped a fresh KYB check ([Rung 4](./lessons/L04-kyc-kyb-identity.md)) and the account fell back to "requirements due." It's a nightmare because engineers look for a payout-engine bug that isn't there. Corner it by checking the requirements inspector *before* the payout code — verification is an ongoing state, and the "bug" is an account that regressed, resolved by getting the seller to satisfy the new requirement, not by patching anything.

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The seller's payout is wrong" → blame the payout engine.** Usually it's not the engine; it's a *deduction* the seller didn't see — a refund from last week, a rolling reserve, a processing fee, a prior negative balance netting out. The balance-transaction ledger shows the real composition. The payout amount is a symptom of everything upstream, not a bug in the payout itself.
- **"Our numbers are off" → blame our code.** Frequently the provider is right and your mirror is stale — a sync bug wearing a money-bug costume. Check money-truth before you touch a line of your own logic.
- **"Funds are stuck" → blame the payout scheduler.** Far more often the account is payout-*ineligible* (requirements due), so the scheduler is correctly refusing to move money. The scheduler looks broken because it's doing exactly the right thing.
- **"The buyer was double-charged" → blame our charge code.** Sometimes it's an authorization the bank held plus the actual capture, or a pending that will drop — not two real charges. Confirm two *settled* charges in the ledger before you go hunting a duplicate-request bug.
- **"A dispute means fraud" → blame the buyer.** Some disputes are *friendly fraud* or a confused legitimate buyer, and some are the seller's fault (undelivered goods). Diagnosing "fraud" too early sends you building buyer defenses when the real problem is a bad seller ([Rung 9](./lessons/L09-fraud-and-risk-two-sided.md)) — remember the same account can be victim one day and fraudster the next.
- **"Reconciliation failed → something broke today."** The drift may have started weeks ago and only now crossed a threshold that fails the match. Bisect the reconciliation history for the *first* failure, not today's.

## When to stop debugging

A staff engineer knows that in a money system, root-causing and bleeding are sometimes the same activity. You stop investigating and stabilize when:

- **The bug is actively moving money the wrong way.** An ongoing leak — every new order mis-splitting, every payout over-releasing — is not a puzzle to solve live. You **stop the flow first**: pause the affected payout path, flip the feature flag, or halt the risk-holdable accounts, accepting delayed-but-correct over fast-but-wrong. Sellers tolerate a payout delay; they do not tolerate a clawback of money they already spent.
- **You can mitigate without knowing root cause.** If pausing payouts for the affected cohort stops the damage, do that *now* and root-cause after. The classic marketplace mitigation is a **payout hold** — funds keep accruing correctly in pending, nothing leaves wrongly, and you've bought unlimited debugging time with zero additional loss. Holding money is reversible; a wrong payout often isn't.
- **The exposure is growing faster than your understanding.** If the dollar amount at risk is climbing and your hypotheses aren't converging, stabilize. Rolling back the last deploy that touched money movement is almost always safe and almost always faster than finishing the diagnosis.

**Preserve evidence while you stabilize.** Mitigation must not destroy the trail:

- **Never hand-edit the database to make a number look right.** It desyncs you from money-truth and manufactures fresh drift. Heal the mirror by replaying events through idempotent handlers, which leaves an auditable path.
- **Snapshot before you pause.** Capture the current provider object states, the event log around the incident, and the reconciliation output *before* you change anything, so the post-mortem can reconstruct what happened.
- **Hold, don't reverse, when unsure.** A payout hold is reversible and evidence-preserving; a hasty reversal or refund moves more money and can compound the problem. When you don't yet know whose money it is, the safe state is *stopped*, not *undone*.
- **Log the mitigation as its own event.** Record what you paused, when, and why, so the recovery and the reconciliation both know the pause was intentional and not a new bug.

The judgment, in one line: in a money system you optimize for *not losing more money*, not for *fastest root cause* — and a payout you haven't sent yet is the cheapest bug in the domain to fix.

## See also

- [Tools](./tools.md) — the instruments these investigations run on.
- [The route up (concepts)](./concepts.md) — the ten rungs behind every failure mode above.
- [Billing & Subscriptions](../billing-and-subscriptions/_index.md) — the one-sided spine; mirror-drift and idempotency start there.
- [Webhooks](../webhooks/_index.md) — the sync channel where most drift bugs live.
- [Incident Response](../incident-response/_index.md) — the general mitigate-first discipline this domain specializes.
