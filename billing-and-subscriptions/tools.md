# Billing & Subscriptions: Tools
> The staff engineer's instrument panel — the handful of places you actually look when money and access disagree, and what each one is honest about.

Billing has an unusual property for a software domain: **the most authoritative tool is not yours.** The provider's dashboard holds the money-truth ([L02 — The Provider Boundary](./lessons/L02-the-provider-boundary.md)); your database holds the access-truth ([L05 — Entitlements](./lessons/L05-entitlements.md)); the webhook log is the channel between them ([L07 — Webhooks and Idempotency](./lessons/L07-webhooks-and-idempotency.md)); and a reconciliation job is the safety net for when that channel drops a message ([L10 — Reconciliation and Billing Architecture](./lessons/L10-reconciliation-and-architecture.md)). Every tool below is really an answer to one question: *when the two ledgers disagree, which one is right, and how did they get out of sync?*

The provider names here are given Stripe-shaped, because that's the object model the guide teaches. The concepts port to any provider — the dashboard, the event log, the CLI, and the API are universal furniture. Where an exact command or menu path would matter, this doc describes the capability in prose rather than inventing syntax; verify the literal name in your provider's own docs.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Provider dashboard** | "What does the money-truth actually say about this customer right now?" | First stop for any single-customer dispute — the authoritative read on subscription state, invoices, and charges. |
| **Provider event log** | "What did the provider tell us, and when?" | When local state looks wrong and you need to know whether the event even fired, or fired and got dropped. |
| **Your webhook-events table** | "Did we *receive* and *process* what the provider sent?" | To find the gap between what the provider emitted and what your handler actually applied. |
| **Provider CLI (event forwarding / trigger)** | "Does my handler behave correctly against a real event shape?" | Local development and reproducing a specific event type against your endpoint without waiting for a real one. |
| **Idempotency / processed-events table** | "Have we already applied this effect?" | Diagnosing double-charges, double-grants, and duplicate emails — the fingerprint of a non-idempotent handler. |
| **Reconciliation job / drift report** | "Which customers' provider state and local state disagree *right now*?" | Scheduled health check, and the fastest way to size the blast radius of an incident. |
| **Your billing audit log / ledger** | "What did *we* do to this account, in what order, and why?" | Refund disputes, "I was charged twice" tickets, and any question that needs a timeline you control. |
| **Provider API (read side)** | "What's the current object, not the stale webhook snapshot?" | Inside handlers and scripts when the payload might be out of date, and for ad-hoc verification of one object. |

## Core tools, deeply

### The provider dashboard
**What it is.** The provider's own web UI over the money-truth — customers, subscriptions, invoices, charges, payment methods, and the event stream, all as the provider sees them. This is the definitional source for anything money-shaped: if the dashboard says the subscription is `past_due`, it is `past_due`, full stop, regardless of what your database believes.

**How a staff engineer actually uses it.** Not as a browsing tool — as an *arbiter*. The junior move is to start in your own database when a ticket comes in. The staff move is to open the customer in the dashboard first and read the money-truth cold, *before* you've formed a theory, because your database is the thing under suspicion. You're establishing ground truth so that every later step is measured against it. You also live in the invoice view, not just the subscription view, because the invoice lifecycle (draft → open → paid → void/uncollectible, per [L04 — The Subscription Lifecycle](./lessons/L04-subscription-lifecycle.md)) is where most "why were they charged that?" questions actually resolve — the subscription tells you the intent, the invoice tells you what really happened.

**One power move.** When a customer swears they were double-charged, pull up the two charges and check whether they share an idempotency key or a common originating request. Two charges from one intended action means a retry that wasn't deduped; two charges from two intended actions (say, a proration plus a renewal that landed the same day) means the system worked and the customer is confused. The dashboard shows you which, in seconds, and it changes your entire response.

**Its blind spot.** The dashboard cannot tell you what *your* system did with any of this. It knows the money-truth flawlessly and knows nothing about entitlements, feature access, or which door your app opened. A customer can be perfectly `active` in the dashboard and still locked out of your product — the dashboard will never surface that, because the drift lives entirely on your side of the boundary.

### The provider event log
**What it is.** The provider's record of every event it generated and every attempt it made to deliver that event to your endpoint — including delivery status, response codes, and retries. This is the ground truth for the *sync channel*.

**How a staff engineer actually uses it.** As the tiebreaker in the classic "our state is wrong" investigation. There are only three possibilities when local state lags reality: the event never fired, the event fired but delivery failed, or the event was delivered and your handler mishandled it. The event log collapses the first two into a definite answer. You filter to the customer, find the event you expected (e.g. `customer.subscription.updated`), and read its delivery attempts. Green delivery with a 2xx means the problem is downstream in *your* handler — stop looking at the network. Repeated failed deliveries mean the provider tried and your endpoint rejected it, and now you're debugging your ingestion, not your business logic. This single check routes the entire rest of the investigation.

**One power move.** When you've shipped a handler fix, use the event log's redelivery capability to replay the exact failed events against your now-corrected endpoint, rather than hand-crafting a synthetic event. You're healing the real backlog with the real payloads, which means you also verify the fix against production-shaped data instead of your imagination of it.

**Its blind spot.** The event log stops at your front door. It tells you the provider delivered the event and you returned 200 — it has no idea whether your handler committed the write, threw after acking, or enqueued a job that later died. A 200 in the event log is "we received it," not "we correctly applied it." That gap is exactly why you need your own events table.

### Your webhook-events table
**What it is.** The table where your receiver durably records every inbound event before doing the work — the inbound half of the idempotency story from [L07](./lessons/L07-webhooks-and-idempotency.md). Ideally it stores the raw event, the provider's event id, a received-at timestamp, and a processed/processing status.

**How a staff engineer actually uses it.** This is the instrument that closes the loop the provider's event log can't. You join the provider's "we delivered event X" against your "we recorded and processed event X," and the mismatches are your bugs. An event the provider delivered that never appears in your table means signature verification rejected it or your endpoint 500'd before persisting — an ingestion failure. An event present but stuck in `processing` means your handler started and died mid-flight, which is where partial-apply corruption hides. The staff instinct is that *this table is your black box recorder*: the incident is not the time to wish you had it, which is why building it is setup that pays rent (below).

**One power move.** Add the provider's event id as a unique constraint and let the duplicate insert fail loudly. That one constraint turns "did we already process this?" from a race-prone read-then-write into a database-enforced fact, and it converts at-least-once delivery from a hazard into a no-op — the second delivery simply can't create a second effect.

**Its blind spot.** It records that you *received and marked processed* — it does not prove the downstream effect was correct. If your handler marks an event processed and then computes the wrong entitlement, this table shows a clean green row over a silent corruption. It answers "did we handle it," never "did we handle it right."

### The provider CLI (event forwarding and triggering)
**What it is.** The provider's command-line companion, whose two load-bearing capabilities for this domain are forwarding live events to your local endpoint and triggering test events of a chosen type. It lets you exercise your webhook handler without deploying and without waiting for a real customer to do the thing.

**How a staff engineer actually uses it.** To make asynchronous, provider-originated events *reproducible on demand*. The whole pain of billing bugs is that you can't easily make a card decline or a renewal fire — they happen on the provider's schedule. The CLI lets you conjure a specific event shape at your local handler and step through it. The staff usage is less "run the happy path" and more "fire the same event twice in a row and confirm the second is a no-op," or "fire an out-of-order pair and confirm the older one doesn't stomp the newer" — you're using it to test the *idempotency and ordering* properties, which are the properties that actually break in production.

**One power move.** Keep a small script of triggered events that reproduces your last three real billing incidents, and run it in CI. You're turning past outages into regression tests against the exact class of failure that hurt you, using real event shapes rather than mocks that drift from the provider's actual payload.

**Its blind spot.** Triggered test events are *representative*, not identical to your live traffic — they carry synthetic ids and sometimes simplified object graphs. They prove your handler's logic is shaped right; they do not prove it survives the messiness of real production events, unusual object states, or the specific customer whose data is weird. Use them to build confidence, then verify against replayed real events.

### The reconciliation job and its drift report
**What it is.** A scheduled process that walks accounts, compares provider state against local state field by field, and reports (or heals) the disagreements — the capstone tool of [L10](./lessons/L10-reconciliation-and-architecture.md). Its output, the drift report, is a list of customers where the two ledgers disagree and on which field.

**How a staff engineer actually uses it.** Two ways, and both matter. In steady state, as a *smoke detector* — a nonzero and growing drift count means your sync channel is silently failing before any customer has complained. During an incident, as a *blast-radius sizer* — the first question after "something's wrong with billing" is "how many customers, and which," and the drift report answers it directly instead of leaving you to guess. The staff move is to treat the drift count as a first-class monitored metric with an alert, not a report someone remembers to run. A healthy billing system's drift trends toward zero and self-heals; a rising line is the earliest possible signal that webhooks are being dropped.

**One power move.** Make reconciliation *dry-run by default* and log every proposed correction before it's authorized to write. When drift appears, you read the proposed heals first — they tell you the shape of the bug (all in one field? all customers who changed plans yesterday?) far faster than reading raw records, and you avoid a reconciliation job that "heals" in the wrong direction and amplifies the damage.

**Its blind spot.** Reconciliation finds *state* drift — it compares snapshots. It is largely blind to *history* and *ordering* problems: a customer who was briefly locked out for six hours and is now correct shows up as zero drift, because the endpoints agree even though the middle was broken. It also can only compare fields you thought to compare; drift in a dimension your job doesn't check is invisible to it.

### Your billing audit log / ledger
**What it is.** Your own append-only record of the money-adjacent actions your system took — grants, revocations, refunds issued, credits applied, plan changes — with actor, timestamp, and reason. The provider owns the money-truth, but this is *your* narrative of what you did in response to it.

**How a staff engineer actually uses it.** As the timeline you control when a dispute becomes adversarial. "I was charged twice and you won't refund me" is a conversation you win or lose on evidence, and the provider's log plus your ledger together reconstruct the full story: what the provider did, what event it sent, and what your system decided in response. The staff move is treating anything that touches money as an event worth recording *with its reason*, because six months later "why does this account have a credit?" is unanswerable without it — and refunds and credits are exactly the operations that manufacture the discrepancies reconciliation later trips over.

**One power move.** Record the *reason* and *originating event id* on every entitlement change, not just the change. When you're chasing a "why did this customer lose access?" bug, a ledger that says "revoked, triggered by `invoice.payment_failed` event evt_…" collapses a multi-hour investigation into one line — it links the access-truth change directly back to the money-truth event that caused it.

**Its blind spot.** It only knows what your system chose to write. Anything a human did directly in the provider dashboard (an ops person issuing a manual refund, say) bypasses your ledger entirely and appears only on the provider side — a permanent gap between the two records that reconciliation, not the ledger, has to catch.

## Choosing under pressure

**"A paying customer says they're locked out."** Dashboard first — confirm the money-truth actually says active (if it says past_due, this is a dunning question, go to [L08](./lessons/L08-dunning-and-failed-payments.md), not a bug). If the provider says active but your app locked them out, the drift is on your side: check your entitlements state, then walk backward through your webhook-events table for the event that should have granted access and either never arrived or mis-applied. You're tracing money-truth → sync channel → access-truth in that order because that's the direction causality flows.

**"A customer was double-charged."** Dashboard first — pull both charges and check whether they share an idempotency key or originating request. Same key means a retry slipped past your outbound idempotency; distinct intended actions means the charges are legitimate and you're explaining, not fixing. The idempotency/processed-events table confirms which, and tells you whether the duplication was inbound (you processed one event twice) or outbound (you sent one request twice).

**"Local subscription state is wrong for a batch of customers."** Provider event log first, for one representative customer — did the events fire and deliver? Failed deliveries point at ingestion; clean 2xx deliveries point at your handler. Then the reconciliation drift report to size the batch and see whether the wrong field is the same across all of them, which almost always names the single broken code path.

**"Metered usage looks over- or under-billed."** Your event store first, not the provider — usage billing is a counting problem ([L09](./lessons/L09-usage-metering-and-aggregation.md)), and the question is whether *you* counted right before you ever reported. Check for duplicate usage events (dedupe failure = over-count) or events that fell outside the aggregation window / past the high-water mark (= under-count), then compare your aggregated total against what the provider recorded. The bug is nearly always in your aggregation, not the provider's arithmetic.

## Setup that pays rent

The staff conviction here is blunt: **the incident is not the time to add logging.** Billing incidents are quiet — no crash, no error spike, just money and access drifting apart while customers slowly notice. By the time you're looking, the diagnostic evidence had to already exist. Configure these *before* you need them:

- **A durable webhook-events table with a unique constraint on the provider's event id.** This is the single highest-leverage thing you can build. It gives you inbound idempotency for free (duplicate insert fails harmlessly) *and* becomes your black-box recorder for every investigation. Add a received-at and a processed status so you can find events that arrived but died mid-handling.

- **Signature verification wired in from day one, failing closed.** It's the one webhook mistake that looks fine in development and becomes a security hole in production, because dashboard-sent test payloads work without it. Turn it on before the endpoint is ever public, and log rejected events rather than silently dropping them, so a signing-secret rotation gone wrong is visible instead of mysterious.

- **A reconciliation job running on a schedule, with its drift count exported as a monitored metric and alerted.** Drift trending up is the earliest possible warning that your sync channel is failing — often days before a customer complains. Running it only "when you suspect a problem" means you find out from a support ticket instead of a graph. Start it in dry-run so its first job is to *report* drift, and only later authorize it to heal.

- **An outbound idempotency key on every write request to the provider.** Attach a stable key to subscription creates, charges, and refunds so that a retried request — from a timeout where you genuinely don't know if the first attempt landed — returns the original result instead of creating a duplicate. This is cheap to add up front and nearly impossible to retrofit cleanly after the duplicate objects already exist.

- **A billing audit log that records reason and originating event id on every money-adjacent action.** The refund you issue today is the dispute you defend in six months. Capturing *why* and *from which event* at the moment of the action is trivial; reconstructing it afterward from raw state is often impossible.

- **A saved set of triggered test events in CI that reproduces your worst past incidents.** Every billing outage you survive should leave behind a regression test built from the real event shape that caused it. This is how a team stops re-learning the same idempotency and ordering lessons.

## See also
- [Concepts — the route up](./concepts.md) — the ten-rung ladder these tools serve.
- [Debugging at staff level](./debug.md) — the playbook that puts these instruments to work.
- [L07 — Webhooks and Idempotency](./lessons/L07-webhooks-and-idempotency.md) and [L10 — Reconciliation and Billing Architecture](./lessons/L10-reconciliation-and-architecture.md) — the two rungs most of this panel exists to support.
- [Webhooks](../webhooks/_index.md) — the general discipline behind the billing-specific handlers here.
- [Payments, Marketplaces & Payouts](../payments-marketplaces-payouts/_index.md) — the money-movement layer underneath subscriptions.
- [Feature Flags & Entitlements](../feature-flags-and-entitlements/_index.md) — the access-truth side of the two-truths model.
