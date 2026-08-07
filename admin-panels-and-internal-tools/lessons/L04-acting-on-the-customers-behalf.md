# Acting on the Customer's Behalf
> Every support write-action is a transaction wearing a UI button — treat it with the same rigor you'd demand of a payments API, not a form submit.

**Tier:** 4/10 - Acting on the Customer's Behalf | **Lesson handle:** `acting-on-the-customers-behalf`

## Intuition

A support agent looking at a customer's account is reading. The moment they click "Issue Refund" or "Reset Password" or "Grant 3 Months Free," they've crossed into writing — and writing on someone else's behalf is a different category of danger than writing your own data.

Think about what a refund button actually is. In your regular product, a customer requests their own refund through a flow that validates eligibility, checks fraud signals, updates their own order, and emits their own audit trail — all scoped to an account they're authenticated into and legally entitled to change. In the admin panel, a support agent triggers the *same underlying state change* on behalf of a person they are not, using authority the customer never delegated to them for that specific action, through a UI that's usually thinner and less validated than the customer-facing one because "it's just internal."

That inversion is the whole lesson. The admin panel's write actions carry more risk per click than the customer app's, not less — a single support agent can touch thousands of accounts a day, the action is asymmetric (they can't feel the customer's own hesitation before hitting submit), and the guardrails that protect the customer-facing flow (rate limits, confirmation emails, cooldown periods, fraud review) frequently don't exist on the internal tool because nobody designed it as a place where money and access actually move.

The fix is not "make refunds harder." It's "make every write action explainable after the fact" — captured reason, explicit confirmation, safe-to-retry idempotency, routed through the same domain logic the real system trusts, and stamped with who did it to whom. Get those five right and a refund button becomes as safe as it needs to be without becoming so slow nobody uses it.

## What's actually happening

Every support write-action, no matter how it's dressed up in the UI, is the same shape underneath:

**An authenticated staff member, asserting a reason, triggers a state change on a resource they do not own, which must be attributable, reversible-in-record, and safe if repeated.**

Break that down into the five properties that matter:

**1. Reason captured.** Not optional, not free-text-and-forget. A support agent issuing a refund should be forced to pick or write *why* — "duplicate charge," "customer dispute," "goodwill gesture," "billing error." This isn't bureaucracy for its own sake: it's the difference between an audit trail that answers "why did we refund this account" six months later and one that just says "refund: $40.00, admin_id: 88." Reason capture is what turns a raw action log into an actual investigation tool. It's also what lets you *aggregate* — if 40% of refunds this month say "billing error," that's a product bug, not forty independent judgment calls.

**2. Confirmation.** A deliberate second step between "I clicked something" and "the state actually changed." This can be a confirm dialog showing the exact effect ("This will refund $214.50 to card ending 4471 and cannot be auto-reversed"), a typed confirmation for destructive actions ("type the account email to confirm deletion"), or a review queue for actions above a threshold. The goal is to convert autopilot clicking into a moment of actual attention, especially because support agents do repetitive work fast and fatigue is exactly when the wrong account gets refunded.

**3. Idempotency.** The network is unreliable, agents double-click, tabs get duplicated. If "refund $40" is sent twice because a request timed out and got retried, the customer must not get refunded twice. This means every write action carries an idempotency key — client-generated or derived from the action + resource + time window — that the backend uses to collapse duplicate submissions into a single effect. Idempotency is not a nice-to-have for admin actions; it's the thing that keeps "the button felt slow so I clicked it again" from becoming a live incident.

**4. Routed through domain logic.** This is the one teams get wrong most often, because it's invisible until it isn't. The admin panel must call the *same* refund service, the *same* entitlement engine, the *same* password-reset flow that the rest of the system trusts — not a shortcut that writes directly to the database or calls a payment provider API without going through the application's own validation, ledger, and side-effect logic. A refund issued by bypassing the order service doesn't update the order's refund total, doesn't trigger the "notify customer" event, doesn't get caught by fraud rules, and produces a ledger that no longer reconciles with what actually happened. The admin panel is a *client* of your domain logic, never a backdoor around it.

**5. Attributed actor-and-subject.** Every write record answers two questions at once: who did this, and to whom. Not "system" or "admin" — a specific staff SSO identity — acting on a specific customer/account ID, with a timestamp, the reason, and (ideally) a diff of before/after state. This is what rung 5's audit trail is built from, but the attribution has to be captured *at the moment of the action*, correctly, or there's nothing for the audit trail to record.

None of these five is exotic engineering. Idempotency keys, confirmation dialogs, reason fields, and routing through existing services are all things most teams already know how to build. The failure mode isn't ignorance — it's that internal tools get built under time pressure by whoever's free, with the unspoken assumption that "it's just for us, we can be careless." That assumption is exactly backwards: the internal tool is where the least-scrutinized, highest-leverage actions in your whole system happen.

```mermaid
sequenceDiagram
    actor Agent as Support Agent
    participant UI as Admin Panel
    participant Domain as Refund Service<br/>(domain logic)
    participant Ledger as Audit Log

    Agent->>UI: Click "Refund $40"
    UI->>Agent: Show confirm dialog<br/>(amount, reason required)
    Agent->>UI: Confirm + reason: "billing error"
    UI->>Domain: refund(order_id, amount, reason,<br/>idempotency_key, actor=agent_id)
    Domain->>Domain: Validate eligibility,<br/>check refund not already issued
    Domain->>Domain: Call payment provider,<br/>update order + ledger
    Domain->>Ledger: Record: actor, subject,<br/>action, reason, before/after
    Domain-->>UI: Success + new order state
    UI-->>Agent: Confirmation shown
```
**One write action fans out into validation, domain-state change, and an audit record — the admin panel never touches the payment provider or database directly.**

## The workflow (copy this)

Use this as the checklist for *every* support write-action you design or review — refunds, resets, plan changes, manual overrides, anything that mutates a customer's account.

1. **Name the action precisely.** "Refund" is too vague — is it full, partial, to original payment method, as store credit? Each variant may need its own eligibility rules and its own audit shape. Write the action down as a verb + object + constraints before touching code.

2. **Define the reason taxonomy.** Build a short, curated list of reasons (5-10) plus an "other: explain" free-text escape hatch. Don't make reason capture a 200-character essay requirement — that just trains agents to type "asked" and move on. A good taxonomy is one a data analyst could later group into a chart without manual cleanup.

3. **Design the confirmation to show the actual effect, not the intent.** "Refund this order" is intent. "Refund $214.50 to Visa ending 4471; order total will show $0.00 remaining" is effect. Show real numbers, real identifiers, real consequences — that's what catches "oh wait, that's the wrong customer" before it's real.

4. **Generate the idempotency key client-side, at the moment of confirmation.** Not per-page-load — per submission. If the agent hits back and retries after a timeout, decide explicitly whether that's the same key (safe retry) or requires a fresh confirmation (new key). Document which write actions are safe to auto-retry and which require a human to re-confirm.

5. **Call the existing domain service — never write directly to the data store or a third-party API from the admin panel.** If the domain service doesn't yet support the action ("we've never needed to manually add loyalty points before"), that's a signal to build the capability into the domain layer, not to reach around it "just this once." The one-off backdoor is the one that never gets cleaned up.

6. **Attribute actor and subject at the point of the call, not after.** Pass the authenticated staff identity and the target resource ID into the domain call itself, so the resulting audit record is generated from data that was true *during* the action, not reconstructed from a session variable that might have changed.

7. **Emit the audit record synchronously with the state change**, ideally in the same transaction or as a guaranteed-delivery event, so it's not possible for the write to succeed and the audit entry to silently fail to get written. (Full audit trail architecture is rung 5 — for this lesson, the requirement is just: the record gets made, reliably, every time.)

8. **Test the unhappy paths deliberately**: double-submit, network timeout mid-request, refund attempted twice on the same order, confirmation dialog closed without confirming, agent's session expiring between confirm and submit. If any of these silently succeeds twice or fails invisibly, the action isn't done.

```mermaid
flowchart TD
    A[Agent initiates action] --> B{Reason required<br/>and captured?}
    B -- No --> B1[Block: force reason selection]
    B -- Yes --> C{Confirmation shown<br/>with real effect?}
    C -- No --> C1[Block: build effect-preview UI]
    C -- Yes --> D{Idempotency key<br/>attached to request?}
    D -- No --> D1[Block: generate key at confirm time]
    D -- Yes --> E{Call goes through<br/>domain service?}
    E -- No, direct DB/API --> E1[Stop: this is a backdoor,<br/>build the domain capability first]
    E -- Yes --> F{Actor + subject<br/>attributed in the call?}
    F -- No --> F1[Block: pass authenticated staff ID<br/>+ target resource ID explicitly]
    F -- Yes --> G[Execute + write audit record<br/>synchronously]
    G --> H[Done: safe support action]
```
**If any gate fails, the action isn't ready to ship — there's no partial credit on write-action safety.**

> **Common misconception:** "We log the API call, so we have an audit trail." An API access log tells you a request hit an endpoint. It usually doesn't tell you *why* (no reason captured), doesn't show *before/after state* (just the request payload), and is often mutable or has a retention policy built for debugging, not for accountability. A request log and an audit trail solve different problems — treating one as the other is what makes a post-incident review take three days instead of three minutes.

> **Common misconception:** "Idempotency is a backend concern, the admin UI doesn't need to think about it." The idempotency key has to be *generated* somewhere, and if the UI regenerates a fresh key on every render or every retry, the backend's idempotency check is useless — it'll see two "different" requests for the same logical action. The UI and the domain service have to agree on what constitutes "the same submission attempt."

## Produce the artifact

Write a **support-action spec** for one real write-action in your product (refund, password reset, entitlement grant, subscription cancellation override — pick one that actually exists or is planned). Use this exact template, filled in with real values, not placeholders:

```
Action: [verb + object, e.g. "Issue partial refund"]

Preconditions (what must be true before this is allowed):
- e.g. order status = "completed", refund not already issued, amount <= order total

Reason taxonomy:
- [ ] Reason 1
- [ ] Reason 2
- [ ] Reason 3
- [ ] Other (free text, required)

Confirmation copy (exact effect shown to the agent):
"This will [specific effect] to [specific target]. This action [is / is not] reversible."

Idempotency key composition:
[e.g. hash of (action_type, order_id, amount, agent_id, confirm_timestamp_rounded_to_minute)]

Domain service called:
[e.g. OrderService.issueRefund() — NOT direct call to Stripe API]

Audit record fields:
actor_id, actor_name, subject_id (account/order), action, reason,
before_state, after_state, timestamp, idempotency_key

Unhappy paths tested:
- [ ] Double-submit within 1s
- [ ] Retry after timeout
- [ ] Session expiry between confirm and submit
- [ ] Duplicate action on already-actioned resource
```

If you're reviewing an *existing* admin panel rather than designing new, run this same template against a write action that already ships and see how many boxes are actually true today versus assumed true. That gap is usually where the real risk lives.

## Pitfalls

- **The "just this once" direct database write.** An engineer under a support-fire pressure writes a one-off script to fix a customer's data directly, bypassing the domain service because "the UI doesn't support this case yet." This script gets reused, then turned into a button, and now there's a permanent backdoor around your validation and audit logic that nobody remembers is different from the "real" path.

- **Free-text reason with no taxonomy.** Agents type "ok" or "per customer request" for every single refund because there's no faster option and no accountability for vague answers. Six months later the reason field is useless for any real analysis, and nobody can tell a pattern of abuse from a pattern of a broken product feature.

- **Confirmation dialogs that repeat the intent instead of showing the effect.** "Are you sure you want to refund this order?" tells the agent nothing they didn't already know. It doesn't catch the case where they're on the wrong customer's page, or the amount field has a typo, or the order actually already got refunded an hour ago by someone else.

- **Idempotency key generated too early or too late.** Generated at page load, it goes stale and gets reused across genuinely different actions (agent refunds order A, then navigates and refunds order B, but the stale key makes the backend think it's a duplicate and silently no-ops the second refund). Generated fresh on every retry, it defeats the entire purpose — a network timeout followed by an automatic retry now looks like two separate legitimate actions.

- **Attribution captured from session state instead of the request.** If the audit record is built by looking up "whoever is currently logged in" at write time rather than passing the actor ID explicitly through the call chain, a race condition (session refresh, token rotation, shared browser) can attribute an action to the wrong person — which is exactly the failure the audit trail exists to prevent.

- **No distinction between "safe to retry" and "requires new confirmation."** Some actions are naturally idempotent (setting a flag to `true` twice has the same effect as once). Others are not (refunding twice is not "issuing the same refund" — it's issuing a second one) unless the idempotency key correctly collapses them. Treating all actions the same way here either makes safe actions annoyingly slow or makes dangerous actions silently repeatable.

- **Building the confirmation and audit logic per-feature instead of as a shared pattern.** If every new support action reinvents reason-capture, confirmation, and idempotency from scratch, some will inevitably skip steps under deadline pressure. A shared "write-action" component or middleware that enforces these five properties structurally is far more reliable than a checklist every engineer has to remember.

## Terms used

- **Idempotency key** — A unique identifier attached to a write request so that if the same request is received more than once (due to retry, double-click, or network issue), the system applies its effect only once.
- **Domain logic** — The application's core business rules and state-transition code (e.g., the refund service, the entitlement engine) as opposed to raw data-store or third-party API access.
- **Reason taxonomy** — A curated, finite set of selectable reasons for an action, usually with a free-text escape hatch, designed to keep audit data both fast to capture and useful to analyze later.
- **Attribution (actor/subject)** — The record of *who* performed an action (actor) and *on whom or what* it was performed (subject), captured at the moment of the action.
- **Write action** — Any admin-panel operation that changes state (as opposed to a read/browse action), the category this entire lesson concerns.
- **Backdoor (in this context)** — A path to changing production state that bypasses the domain service's validation, side effects, and audit logic — typically created as a shortcut and then never removed.

## Going deeper

- Look at how your payment provider (Stripe, Adyen, etc.) implements idempotency keys on their own API — it's the same pattern support-action design borrows, and their docs are a solid reference for the mechanics (key scope, key expiry, what counts as "the same request").
- Compare your admin panel's write-action UX against your customer-facing self-service flow for the equivalent action (e.g., self-service refund request vs. agent-issued refund). Where the internal one has fewer guardrails than the external one, that's a gap worth closing.
- Read up on the general concept of "two-person control" or "maker-checker" patterns used in banking operations — many high-stakes support actions (large refunds, account merges) benefit from requiring a second approver, a pattern this lesson doesn't cover in depth but rung 6 (Least Privilege) and rung 10 (Governing God-Mode) build on.

## Check yourself

1. Why is a refund button in an admin panel riskier per-click than the equivalent flow in the customer-facing app?
2. What's the difference between an API request log and a proper audit record for a support action, and why does that difference matter during an incident review?
3. An agent's refund request times out and their browser automatically retries it. What two mechanisms (from this lesson) determine whether the customer gets refunded once or twice?
4. Why should the admin panel call the same domain service (e.g. `OrderService.issueRefund()`) rather than calling the payment provider's API directly?
5. What's wrong with a confirmation dialog that says "Are you sure you want to refund this order?" and how would you rewrite it?

<details>
<summary>Answers</summary>

1. A single agent can act on thousands of accounts a day with less individual scrutiny per action than a customer applying their own guardrails (hesitation, fraud checks on their own behalf), and the internal tool typically has fewer built-in protections (rate limits, confirmation emails, cooldowns) than the customer flow, because it was built under the false assumption that "it's internal, so it's safe."

2. An API request log shows that a call happened and its payload; it usually doesn't capture the *reason* the agent gave, doesn't show clean *before/after state*, and isn't necessarily designed for accountability (retention, tamper-resistance). A proper audit record is built specifically to answer "who did what to whom, when, and why" — the thing you actually need during an incident review, which an access log wasn't designed to provide.

3. The idempotency key (so the backend recognizes the retry as the same logical action and applies the effect once) and where/when that key is generated (at confirmation time, not per-render) — together they determine whether a retried request collapses into a no-op or is mistaken for a brand-new refund.

4. Calling the domain service ensures the refund goes through the same validation, updates the same order record and ledger, triggers the same downstream events (customer notification, fraud checks), and stays reconciled with the rest of the system. Calling the payment provider directly bypasses all of that — the money moves, but the internal state doesn't reflect it correctly.

5. It states intent, not effect — it doesn't show the actual dollar amount, the specific customer/order, or the consequence, so it doesn't catch mistakes like being on the wrong account or a typo'd amount. A better version shows the concrete effect: "This will refund $214.50 to Visa ending 4471 for order #8842; the order balance will become $0.00. This cannot be auto-reversed."

</details>

## TL;DR

- Every admin write-action is the same shape: an authenticated staff member, asserting a reason, changes state on a resource they don't own — treat it with payments-API-level rigor.
- **Reason captured**: use a curated taxonomy plus free-text escape hatch, not an optional field.
- **Confirmation**: show the actual effect (real numbers, real identifiers), not a restatement of intent.
- **Idempotency**: generate the key at confirmation time; decide explicitly which actions are safe to auto-retry.
- **Route through domain logic**: the admin panel is a client of your existing services, never a backdoor around them.
- **Attribute actor and subject** at the moment of the call, not reconstructed later from session state.
- Test the unhappy paths on purpose: double-submit, timeout-retry, session expiry mid-action, repeat action on an already-actioned resource.
- The audit record must be written reliably alongside the state change — a request log is not an audit trail.
- The most common failure isn't malice, it's a "just this once" direct write that becomes a permanent, unmonitored backdoor.
