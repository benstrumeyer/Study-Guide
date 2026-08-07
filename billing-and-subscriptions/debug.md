# Billing & Subscriptions: Debugging at Staff Level
> Billing bugs don't crash — they drift. Two ledgers that should agree quietly stop agreeing, and someone's money or someone's access is wrong until a human notices.

Everything in this playbook rests on the guide's spine: the provider owns the money-truth, your database owns the access-truth, webhooks are the channel that syncs them, and reconciliation is the safety net for when the channel fails ([concepts](./concepts.md)). Almost every billing bug is a failure of that sync — a message dropped, applied twice, applied out of order, or applied wrong — and the whole art of debugging this domain is figuring out *where in that pipeline* the two truths came apart. Get oriented on that map and most "weird billing bugs" resolve into "an event did or didn't do what I assumed."

What makes this domain distinct is the *silence*. A rendering bug is visible; a null-pointer throws. A billing bug sits there looking fine — a subscription that's `active` on both sides but grants the wrong features, a usage total that's off by 3%, a customer locked out while their card is perfectly valid. There's no stack trace pointing at the line. The evidence has to have been captured before you arrived, which is why this playbook and [tools.md](./tools.md) are two halves of one thing.

## How this layer fails

The characteristic failure modes of billing are not generic "the code is wrong" bugs — they're specific to a system where an external source of truth, an asynchronous channel, and your own state are all trying to stay in agreement.

- **Sync-channel drops.** A webhook the provider sent never got applied — signature verification rejected it, your endpoint 500'd before persisting, or a background job died after the ack. The two ledgers silently diverge and stay diverged until reconciliation or a customer catches it. This is the single most common billing failure and the reason the sync channel is called load-bearing.

- **Double-apply.** A non-idempotent handler processes the same at-least-once-delivered event twice, or a retried outbound request creates a second object. The symptom is doubling: double charge, double grant, double dunning email, usage billed twice.

- **Out-of-order application.** Events for one subscription arrive in a different order than they were generated, and a naive "set local status = payload.status" handler applies an older event after a newer one, stomping correct state with stale data.

- **Two-truths drift.** The provider's plan (money-truth) and your entitlements (access-truth) fall out of alignment in one of two directions: a paying customer locked out (access lags a successful payment), or a churned customer still using premium (access lags a cancellation). Both are drift; they're mirror images with very different business consequences.

- **Proration and anchor surprises.** A mid-cycle plan change computes an unexpected credit or charge, or shifts the billing anchor so the next renewal lands on a date nobody expected. The math is *correct* per the provider's proration rules but *surprising* relative to what the customer or the code assumed.

- **Metering miscounts.** Usage is billed twice (dedupe failed on a retried event) or missed entirely (event landed outside the aggregation window or after the period's high-water mark). A counting problem wearing a money hat, and the count went wrong before anything was reported.

- **Boundary confusion.** Someone trusted the wrong ledger — read the provider as authoritative for access, or the local DB as authoritative for money — and built logic on the ledger that isn't the source of truth for that fact.

- **Test/live and key leakage.** State that looks broken is actually state created in the wrong mode, or an event signed with a rotated secret, or a key from the wrong environment. Not a logic bug at all — a configuration bug wearing a logic bug's clothes.

## The triage sequence

The first fifteen minutes decide whether you spend the next two hours in the right place. The order below is not arbitrary — it walks the sync pipeline from the authoritative end toward the suspect end, so each step either clears a stage or hands you the next.

**First: establish the money-truth.** Open the affected customer in the provider dashboard and read their real state cold — subscription status, latest invoice, latest charge — *before* forming a theory. Your database is the thing under suspicion, so you cannot use it to define "correct." This one read reframes the entire bug: if the provider says `past_due`, you're not debugging a code bug, you're looking at dunning ([L08](./lessons/L08-dunning-and-failed-payments.md)) working as designed. If the provider says `active` and your app disagrees, *now* you have a real drift to chase.

**Second: locate the pivotal event.** Whatever should have changed — a grant, a revoke, a plan change — was driven by an event. Go to the provider's event log and find it. This collapses three possibilities into one answer: the event never fired (a provider-side or configuration issue), it fired but delivery failed (an ingestion issue — the log shows failed delivery attempts), or it delivered cleanly with a 2xx (your handler is the suspect). You look here second because it definitively routes the rest of the investigation and takes thirty seconds.

**Third: check what your receiver did with it.** Cross-reference the event against your own webhook-events table. Present and processed cleanly, but state is still wrong? The bug is in your handler's *logic*, not its delivery — you're now debugging business rules. Absent? Ingestion dropped it. Stuck in `processing`? Your handler started and died mid-flight, and you may be looking at a partial apply. You look here third because it's the only place that distinguishes "we handled it" from "we handled it correctly," and it's the last stage before the bug is provably in your own code.

The *why* of this order: you move from the ledger you trust most (provider) through the channel between them (event log) to the ledger under suspicion (your DB), so you never waste time debugging your handler for an event that never arrived, and you never blame the network for a bug that's actually in your logic.

## Localizing the fault

Billing search spaces are large — thousands of customers, months of events — so cut them in half deliberately rather than reading records one at a time.

- **Bisect by the two-truths line.** The very first cut: is the provider right and your DB wrong, or the reverse? The dashboard read settles it. This single split routes you to entirely different halves of the system — a provider-right/DB-wrong bug lives in your sync-and-handler code; a DB-right/provider-wrong bug (rarer) usually means an outbound write failed or double-fired.

- **Bisect by time against a deploy.** Pull the drift report and sort the affected customers by *when* they diverged. If the drift all starts at a sharp timestamp, line it up against your deploy history — a wall of drift beginning at 14:32 names the release that shipped the broken handler. Drift that's evenly smeared across weeks is a different animal: a slow leak, not a regression, usually a race or an edge case that only some customers hit.

- **Bisect by event type.** Group the failing customers by what happened to them. If every broken account changed plans, or every broken account is metered, or every broken account hit a trial-end, you've named the code path without reading any code — the bug lives in the handler for that one transition, not in billing generally.

- **Bisect by field.** Reconciliation compares field by field; read *which* field drifted. All the disagreements in `status`? Your status-sync handler. All in entitlement/quota fields? Your entitlement derivation ([L05](./lessons/L05-entitlements.md)). The drifting field points almost surgically at the code that owns it.

- **Replay to bisect handler vs data.** Take one failing customer's real events and replay them against your current handler (via the provider's redelivery or the CLI). If the replay now produces correct state, the bug was already fixed or was transient — you're looking at old damage, and the job is a backfill. If the replay reproduces the wrong result, the bug is live in your handler and you've got a deterministic repro.

## The hard bugs

**The duplicate that only doubles sometimes (the idempotency heisenbug).** A customer is occasionally double-charged or double-granted, but you can't reproduce it — most events process once, cleanly. This is at-least-once delivery meeting a handler with a check-then-act race: two deliveries of the same event arrive close enough together that both read "not yet processed" before either writes "processed," and both do the work. It vanishes under a debugger because slowing anything down serializes the two. **How a staff engineer corners it:** stop trying to reproduce timing and make duplication *impossible* instead — put a unique constraint on the provider's event id so the second insert fails at the database, converting the race into a no-op. Then confirm by firing the same event twice back-to-back with the CLI and watching the second be rejected. You don't win this by catching it in the act; you win it by removing the state where it can happen.

**The stale stomp (out-of-order application).** A subscription's local status flips to something correct, then mysteriously flips back to something wrong seconds later, with no user action. What happened: a newer event processed first, then an older retried event arrived and a naive handler applied it on top, overwriting good state with stale. It looks like a phantom write because nothing in *your* recent actions caused the regression. **How a staff engineer corners it:** look at the webhook-events table ordered by received-at and compare against the events' own generated-at timestamps — you'll see a later-received event that's actually older. The fix is to make the handler refuse to apply an event older than what it has already applied for that object (compare the event timestamp or a monotonic field), so retries of stale events become no-ops instead of stomps.

**The prod-only signature failure.** Everything worked in development and staging; in production the endpoint silently rejects real webhooks and state stops updating. The cause is almost always signature verification against the wrong secret — a rotated signing secret, a secret from the wrong environment, or verification run against re-serialized JSON instead of the raw request bytes (re-serializing changes the bytes and breaks the HMAC). It's prod-only because dev testing often used dashboard-sent payloads or a permissive path. **How a staff engineer corners it:** check the provider's event log for a wall of failed deliveries with a consistent non-2xx, then confirm your endpoint is verifying against the *raw body* and the *current* secret. The tell is that the provider says "delivered and rejected" while your events table is empty — the events are arriving and being turned away at the door.

**The reconciliation that heals the wrong way.** Drift appears, the reconciliation job runs, and instead of fixing it the job *spreads* it — now more customers are wrong, or the same customers are wrong in a new way. This happens when the job trusts the wrong ledger for a field: it "heals" access-truth from a stale local read, or overwrites correct local entitlements from a provider field that isn't actually authoritative for that concept. It's a nightmare because your safety net became the attacker. **How a staff engineer corners it:** run reconciliation dry-run only and read the *proposed* corrections before authorizing any write — the proposed heals reveal the job's assumption about which side wins per field, and a proposal that would overwrite known-good state exposes the inverted authority immediately. Never let a reconciliation job write in an incident until you've read what it wants to do.

**The clock-and-anchor edge case.** A renewal charges on an unexpected date, or a proration credit is off, or a metered period seems to double-count around a boundary. The root is time: billing anchors, period boundaries, month-length differences (a monthly anchor on the 31st, DST shifts, a usage event whose timestamp straddles a period cutoff). It's a classic because the math is *right* and the assumption about *when* is wrong. **How a staff engineer corners it:** pin down the exact anchor and period boundaries for the affected subscription from the provider, then check whether the surprising event's timestamp falls where you assumed relative to those boundaries. For metering, verify the aggregation window and high-water mark — an event counted in two windows, or dropped past a closed period, is nearly always a boundary-timestamp problem, not an arithmetic one ([L09](./lessons/L09-usage-metering-and-aggregation.md)).

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves hours.

- **"The provider double-charged us."** Two charges on a customer usually is *not* a provider bug and *not* a code bug — it's a proration charge plus a renewal that legitimately landed the same day, or a genuine retry after a decline. Check whether the charges share an idempotency key (real duplicate) or represent distinct intended actions (working as designed) before you touch any code.

- **"Our webhook handler is broken."** When state is wrong, the reflex is to debug the handler — but if the provider's event log shows failed *delivery*, the handler never ran. You'd be debugging code that was never the problem. Confirm delivery before you open the handler.

- **"The customer's card is fine, so this isn't a payment issue."** A valid card can still fail a charge — an SCA/3-D Secure challenge the customer never completed, a fraud block, a temporary bank hold. "Card is fine" is not "charge succeeded." Read the actual decline reason on the invoice, not the card's validity.

- **"Reconciliation shows zero drift, so we're fine."** Zero drift means the *endpoints* agree *now*. It says nothing about a customer who was locked out for six hours this morning and is correct again, and nothing about drift in a field the job doesn't compare. A clean drift report is necessary, not sufficient.

- **"It works in test mode."** Test-mode success proves your logic shape, not your production reality — different keys, different data, dashboard-sent payloads that mask a missing signature check, no real decline behavior. A bug that only appears live is often a test/live boundary bug, not the logic you keep re-reading.

- **"The number is wrong, so the math is wrong."** In metering especially, a wrong total almost never means broken arithmetic — it means an event was counted twice or not at all, or landed in the wrong window. Chase the *count* and the *window*, not the sum.

## When to stop debugging

Billing bugs are money bugs, and money bugs have a property most software bugs don't: **every minute you spend root-causing is a minute the wrong thing keeps happening to real customers' money or access.** A staff engineer knows when to stop understanding and start stabilizing.

**Mitigate first when the bug is actively compounding.** If customers are being double-charged *right now*, or a broken handler is drifting more accounts every minute, stop root-causing and stem the flow: disable the offending path, pause the job, roll back the deploy that lined up with the drift's start timestamp. A rollback that stops new damage is worth more than a diagnosis that arrives after another hundred customers are affected. You can understand *why* at leisure once the bleeding stops; you cannot un-charge the customers who got hit while you were reading logs.

**Roll back, don't fix forward, when a deploy is the obvious trigger.** If the drift report shows a sharp onset lining up with a release, revert the release. Do not try to patch forward under incident pressure — a forward fix is unverified and might deepen the drift, and you already have a known-good state one revert away. The bisect-by-time-against-deploy move exists precisely so you can make this call fast.

**Preserve evidence while you stabilize.** The discipline that separates staff-level mitigation from panic: stabilize *without destroying the crime scene*. Before you roll back or run a heal, snapshot the drift report and the affected customer list so you know the exact blast radius and can verify the fix healed all of it. Never run a reconciliation job in *write* mode as your first mitigation — run it dry, capture what it *would* do, and only then authorize healing, because a reconciliation that heals the wrong way turns your safety net into a second incident. Keep the raw webhook-events rows for the affected accounts; they're your black-box recorder and the only way to later prove what actually happened versus what you assumed.

**The stabilized state is a correct one, not a convenient one.** Mitigation means putting customers back on the right side of the two-truths line — a paying customer regains access, a churned one loses it — even if the elegant root-cause fix comes tomorrow. Reconcile the known-affected accounts back to money-truth, confirm zero drift on that set, communicate to anyone financially impacted, and *then* go find out why. The order is: stop the harm, heal the harmed, preserve the evidence, understand the cause. Understanding first is a luxury that billing incidents rarely afford.

## See also
- [Tools — the instrument panel](./tools.md) — the dashboard, event log, events table, and reconciliation job this playbook drives.
- [Concepts — the route up](./concepts.md) — the ten-rung model of money-truth, access-truth, sync channel, and safety net.
- [L07 — Webhooks and Idempotency](./lessons/L07-webhooks-and-idempotency.md), [L08 — Dunning and Failed Payments](./lessons/L08-dunning-and-failed-payments.md), and [L10 — Reconciliation and Billing Architecture](./lessons/L10-reconciliation-and-architecture.md) — the rungs where most of these bugs live.
- [Webhooks](../webhooks/_index.md) — the general event-delivery discipline behind the sync channel.
- [Feature Flags & Entitlements](../feature-flags-and-entitlements/_index.md) — the access-truth side of the two-truths drift.
- [Payments, Marketplaces & Payouts](../payments-marketplaces-payouts/_index.md) — the money-movement layer these subscriptions sit on.
