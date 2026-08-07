# Entitlements
> What an account is allowed to do is a fact about your product, not a fact Stripe knows — so you have to derive it, store it, and keep it honest.

**Tier:** 5/10 - Entitlement Deriver | **Lesson handle:** `entitlements`

## Intuition

Stripe (or whichever provider you're standing behind) knows that customer `cus_abc123` has an active subscription to price `price_pro_monthly`. That is all it knows. It has no idea that "Pro" means five projects, unlimited exports, and API access, while "Free" means one project and no API access. That mapping — plan name to product behavior — lives nowhere in the provider. It lives in your head when you design the pricing page, and it has to live in your database when your app makes a decision.

Every time a request hits your server and your code asks "can this account do X," it is asking an entitlements question. "Can they create a sixth project?" "Can they call the API?" "Can they invite a ninth teammate?" None of those questions can be answered by calling Stripe. Stripe would just shrug and tell you the subscription status is `active`. The gate logic — the actual rule that turns a plan into a set of permissions — is product logic, and product logic belongs in your system, not the payment provider's.

This lesson is about drawing that line deliberately: what the provider is authoritative for (is this subscription active, what price is it on) versus what your database is authoritative for (given that price, what can this account do). Get the line right and feature gating is a boring, reliable lookup. Get it wrong and you end up with two systems that each think they're the source of truth, silently disagreeing, until a customer discovers they can use a feature they cancelled, or worse, can't use a feature they're paying for.

## What's actually happening

Zoom out to the shape of the problem. A subscription lifecycle (covered in Lesson 4) produces state changes: created, past_due, canceled, plan changed. Each state change is a fact about billing. Entitlements are a *translation layer* that sits between those billing facts and your application's authorization checks.

Concretely, there are three pieces of data at play, and they change at different speeds:

1. **The plan catalog** — the set of plans you sell and what each one includes. This changes rarely, maybe a few times a year when you ship a new tier or adjust limits. It's config, and it should live in your codebase or your database as data, not be scattered across `if` statements.
2. **The account's current plan** — which catalog entry applies to this specific customer right now. This changes whenever a subscription is created, upgraded, downgraded, or canceled. It's derived from provider webhook events (Lesson 7) but stored in your DB.
3. **The account's entitlements** — the actual computed permissions: `max_projects: 5`, `api_access: true`, `seats: 10`. This is a *function* of the plan, not independent data. `entitlements = f(current_plan)`.

The mistake that causes the most pain is collapsing these three into one thing, or worse, letting entitlements be computed at read time by calling out to the provider. Neither is right. The plan catalog is config. The current plan is a cached, webhook-updated fact. Entitlements are computed from the plan, ideally at the moment the plan changes, and stored so that every authorization check is a cheap local read — not a network call to Stripe, and not a live recomputation from five joined tables on every request.

```mermaid
flowchart TD
    A[Provider webhook: subscription.updated] --> B[Look up price ID on the event]
    B --> C[Map price ID -> plan in your catalog]
    C --> D[Compute entitlements for that plan]
    D --> E[Write entitlements to account record]
    E --> F[App authorization checks read local entitlements]
    F -.never calls provider.-> F
```
**Every authorization check is a local read against data your webhook handler already wrote — never a live call to the provider.**

Why does the mapping have to be a deliberate table rather than inline conditionals? Because pricing pages lie about their own structure. "Free, Pro, Enterprise" on the marketing site might map to six actual price objects in the provider (monthly/annual × three tiers), and "Enterprise" might not even be a real price object — it might be a flag your sales team sets manually after a custom contract. Your plan-to-entitlements mapping needs to handle all of those cases, including the ones with no clean provider price at all.

## The workflow (copy this)

This is the shape of building an entitlements system from scratch, or bolting one onto an existing subscription flow.

1. **Enumerate the plans you actually sell**, not the marketing names. List every distinct provider price ID (or price ID + billing interval combination) that a customer could be subscribed to, including legacy prices you no longer sell but existing customers are grandfathered into.
2. **Define the entitlement schema** — the fixed set of fields every plan produces a value for. Keep it flat and typed: booleans for feature flags (`api_access: bool`), integers for limits (`max_seats: int`, use a sentinel like `-1` or `null` for "unlimited"), not free-text.
3. **Build the plan-to-entitlements table** as data, not code — a config map, a database table, or a JSON file checked into the repo. `price_id -> { max_projects, max_seats, api_access, ... }`. This is the one place plan definitions live.
4. **Add an `entitlements` (or `plan_limits`) column or table on the account record** in your own database. This is the cache — the thing your app actually reads.
5. **Recompute and write entitlements whenever the subscription changes** — inside the webhook handler for `subscription.created`, `subscription.updated`, and `subscription.deleted` (Lesson 7 covers making this idempotent). Look up the new price ID, run it through the plan table, write the result.
6. **Gate every feature check against the cached entitlements**, never against a live provider call and never against a hardcoded plan-name string comparison scattered through the codebase. Centralize it: one function, `can(account, capability)`, that reads the cached row.
7. **Handle the no-subscription and past-due cases explicitly** in the same table — "no active subscription" should map to Free-tier entitlements (or zero), not to a null that every call site has to remember to check.

```mermaid
sequenceDiagram
    participant U as Customer
    participant P as Provider (Stripe-shaped)
    participant W as Your webhook handler
    participant DB as Your DB (accounts.entitlements)
    participant App as App request handler

    U->>P: Upgrades to Pro
    P->>W: subscription.updated (price=price_pro)
    W->>W: map price_pro -> {max_projects:5, api:true}
    W->>DB: write entitlements onto account
    Note over W,DB: idempotent, keyed by event id
    App->>DB: read account.entitlements
    DB-->>App: {max_projects:5, api:true}
    App-->>U: allow 6th project? check 5 vs current count
```
**Entitlements are written once at plan-change time and read many times at request time — the expensive translation happens once, not on every request.**

## Produce the artifact

Sketch your own entitlement schema and mapping table for a plausible three-tier SaaS product. This is the artifact worth producing because it forces the two hardest decisions: what fields belong in the schema, and what happens on cancellation.

```
// plan_entitlements.json — the one file that defines what every plan grants
{
  "price_free":        { "max_projects": 1,  "max_seats": 1,  "api_access": false, "export_formats": ["csv"] },
  "price_pro_monthly":  { "max_projects": 10, "max_seats": 5,  "api_access": true,  "export_formats": ["csv","pdf"] },
  "price_pro_annual":   { "max_projects": 10, "max_seats": 5,  "api_access": true,  "export_formats": ["csv","pdf"] },
  "price_team_monthly": { "max_projects": -1, "max_seats": 25, "api_access": true,  "export_formats": ["csv","pdf","xlsx"] },
  "no_active_subscription": { "max_projects": 1, "max_seats": 1, "api_access": false, "export_formats": ["csv"] }
}
```

Then write the one function every authorization check should funnel through:

```
function entitlementsFor(account):
    return account.cached_entitlements  // written by webhook handler, never computed live

function can(account, capability, amount=None):
    ent = entitlementsFor(account)
    if capability == "create_project":
        return ent.max_projects == -1 or account.project_count < ent.max_projects
    if capability == "api_access":
        return ent.api_access
    ...
```

Notice `price_free` and `no_active_subscription` are separate keys with the same values — that's deliberate, not a shortcut. A customer with no subscription row at all (never signed up for billing) and a customer explicitly on the free price are different states that happen to grant the same access today. Keeping them separate means a future change — like giving free-price customers a trial banner but not the no-subscription ones — doesn't require restructuring the table.

## Pitfalls

> **Common misconception:** "I'll just check the plan name against a string in each feature's code — `if account.plan == 'pro' or account.plan == 'enterprise'`." This scales fine until you have twelve features and four plans, at which point you have forty-eight scattered conditionals, and adding a plan means auditing every one of them. Centralize into a table and a `can()` function from day one, even with two plans.

- **Deriving entitlements at read time from a live provider call.** This adds provider latency and a hard dependency to every single request in your app, and it turns a provider outage into a total product outage instead of a billing-write outage. Cache locally, refresh on webhook.
- **Letting the plan catalog live only in the provider dashboard.** Provider price objects have names and metadata fields, and it's tempting to stuff your limits into Stripe's price metadata and read them back. This works until someone edits a price in the dashboard without understanding it changes production behavior, and it makes your entitlements untestable without hitting the provider. Keep the authoritative mapping in your own code or DB; treat the price ID as just a lookup key.
- **Forgetting the "no subscription" and "past-due" states in the mapping.** If your table only has rows for paying plans, every code path that reads entitlements for a free or lapsed user has to special-case `null`, and someone will forget to, silently granting or denying the wrong thing.
- **Recomputing entitlements from raw subscription fields instead of the price ID.** If your handler tries to infer entitlements from `subscription.status == 'active'` plus some ad hoc logic, you've smeared the plan-to-permission mapping across multiple code paths. Always go through price ID → plan table.
- **Not versioning grandfathered plans.** When you retire a price and launch a new one, existing subscribers often stay on the old price. If you delete the old price's row from your entitlements table because "we don't sell that anymore," those customers silently lose access to what they're paying for.
- **Treating entitlements as a permissions system for arbitrary access control.** Entitlements answer "what does this plan grant," not "is this specific user an admin of this account." Keep billing-derived entitlements and user-level roles as separate concerns that combine, not one system.

## Terms used

- **Entitlement** — a specific capability or limit an account has, derived from its plan (e.g., `api_access: true`, `max_seats: 10`).
- **Plan catalog** — the authoritative mapping from provider price IDs to the entitlements they grant, owned by your application, not the provider.
- **Two-truths drift** — the failure mode where the provider's record of what a customer is subscribed to and your database's record of what that customer can do fall out of sync, because the write from webhook to your entitlements cache failed, was skipped, or raced.
- **Grandfathering** — keeping old customers on a retired price (and its associated entitlements) even after that price is no longer sold to new customers.
- **Feature gate** — a single code checkpoint (`can(account, capability)`) that all authorization checks for a given capability funnel through, rather than scattered plan-name comparisons.
- **Sentinel value** — a reserved value like `-1` used in a numeric field to mean "unlimited," so limit-checking code has one comparison instead of a branch for "unlimited vs. numeric."

## Going deeper

The two-truths problem previewed here — provider state and your DB's cached copy of that state disagreeing — is the direct subject of Lesson 10 (Reconciliation and Billing Architecture), where you'll build the periodic reconciliation job that catches drift the webhook-driven cache missed (a webhook that never arrived, a handler that threw after writing halfway). This lesson assumes the happy path where webhooks always land; Lesson 7 covers making sure they actually do, reliably and exactly-once-in-effect, and Lesson 8 covers what should happen to entitlements specifically when a payment fails and a subscription goes `past_due` — do you cut access immediately or grace-period it? That's an entitlements decision informed by a dunning state, which is why it's called out again in Lesson 8 rather than fully resolved here.

## Check yourself

1. Why can't you compute entitlements by calling the provider's API on every request?
2. What are the three distinct pieces of data described in this lesson, and which one changes fastest?
3. Why should "no active subscription" and "on the free-price plan" be separate rows in your entitlements table even if they currently grant identical access?
4. What goes wrong if you delete a retired price's row from the plan-to-entitlements table?
5. Where should the plan-to-entitlements mapping live, and where should it not live?

<details>
<summary>Answers</summary>

1. It adds provider network latency to every request, creates a hard dependency where a provider outage becomes a total app outage, and duplicates logic that should be computed once and cached. Entitlements should be derived once when the subscription changes (via webhook) and read locally afterward.
2. The plan catalog (rarely changes, config), the account's current plan (changes on subscription events, webhook-driven), and the account's computed entitlements (a function of the plan, recomputed and cached whenever the plan changes). The current plan changes fastest of the three.
3. Because they represent different underlying situations — someone who never subscribed at all versus someone deliberately on the free tier — and a future product decision (like showing a signup nudge only to the no-subscription group) may need to treat them differently even though today they grant the same access.
4. Existing customers still subscribed to that price lose their entitlements mapping and fall through to whatever the default/null case does — typically silently losing access they're still paying for. Retired prices need to stay in the table as long as any customer is on them.
5. It should live in your own application's code or database as an explicit, testable table (price ID → entitlements). It should not live only in the provider's dashboard metadata, and it should not be computed live from raw subscription status fields scattered across multiple code paths.

</details>

## TL;DR

- The provider knows subscription status and price ID; only your application knows what a price ID means in product terms — that mapping is entitlements, and it lives in your DB.
- Three layers, three speeds: plan catalog (rarely changes) → current plan (webhook-driven) → computed entitlements (cached, derived from current plan).
- Compute entitlements once, at plan-change time, inside the webhook handler; every request reads the cache, never calls the provider live.
- Centralize authorization behind one `can(account, capability)` function backed by the entitlements table — never scatter plan-name string comparisons through feature code.
- Explicitly define entitlements for "no active subscription" and "past_due," don't let those fall through to an unhandled null.
- Keep grandfathered/retired prices in the mapping table as long as any customer is still on them.
- Entitlements answer "what does this plan grant," not "is this user an admin" — keep billing-derived permissions separate from user-role permissions.
- The gap between provider truth and your cached entitlements is "two-truths drift" — this lesson assumes it's rare; Lesson 10 builds the reconciliation job that catches it when it isn't.
