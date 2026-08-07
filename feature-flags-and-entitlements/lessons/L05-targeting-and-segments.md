# Targeting & Segments
> A flag is not on or off — it's a function of who's asking, evaluated fresh on every call.

**Tier:** 5/10 - Targeting & Segments | **Lesson handle:** `targeting-and-segments`

## Intuition

Say "feature flag" and most people picture a light switch: one bit, on or off, for everyone. That model is fine for lesson 1's toy example, but it collapses the moment you have real users. In production you almost never want a feature on for *everyone* or off for *everyone* — you want it on for the beta cohort, off for free-tier users, on for EU traffic but gated behind a consent check, on for your own team no matter what.

The mental shift for this lesson: a flag isn't a value, it's a **function**. It takes an input — the *evaluation context* (who is this user, what plan are they on, where are they, what's their account age) — and returns a decision. Same flag, same code, different answers depending on who's asking. The "on/off" you configure in the dashboard is really "on/off *for this shape of request*."

Once you see flags as functions of context, a lot of downstream lessons click into place: progressive rollout (lesson 6) is just "percentage" becoming part of the context function; entitlements (lesson 7) are a *permanent* version of the same targeting idea; experiments (lesson 8) need targeting plus a random-assignment layer on top.

## What's actually happening

Every flag evaluation has the same shape, whether you're using a vendor SDK or a hand-rolled `if` statement:

```
decision = evaluate(flag_key, context, rules)
```

- **flag_key** — which flag you're asking about (`"new-checkout-flow"`).
- **context** — a bag of attributes describing the current request: user ID, plan tier, account age, region, device, employee/internal flag, whatever your app knows at the point of the check.
- **rules** — an ordered list of targeting conditions attached to that flag, each mapping a condition to an outcome.
- **decision** — the result: which variant/value the caller gets back.

The engine walks the rules top to bottom (or by specificity, depending on the tool) until one matches, then falls through to a default. This is why the *order* of rules matters and why "it worked for me but not for the customer" is almost always an evaluation-context bug, not a flag-service bug — your code built the context differently than you assumed, or a rule you forgot about matched first.

Two attributes account for most real-world targeting rules, and it's worth being precise about the difference:

- **Identity attributes** — user ID, org ID, email domain — used for allowlisting ("these 5 accounts see it") and internal dogfooding ("anyone `@ourcompany.com`").
- **Segment attributes** — plan tier, region, signup cohort, device type — used for cohort-based rollout ("Enterprise customers", "users in the EU", "signed up after March"). A **segment** is just a named, reusable set of targeting rules — instead of copy-pasting "plan = Enterprise AND region = US" into ten different flags, you define a segment once and reference it from any flag.

The context has to be built and passed on *every* evaluation — it isn't stored server-side against the flag. This has a consequence people miss: if your context-building code doesn't have access to plan tier at the point where it checks the flag (say, you're evaluating in a background job that only has a user ID), you literally cannot target on plan there without an extra lookup. Targeting capability is bounded by what context is available at the call site, not by what the flag service supports.

```mermaid
flowchart TD
    A[Evaluation request: flag_key + context] --> B{Rule 1 match?}
    B -- yes --> R1[Return Rule 1 outcome]
    B -- no --> C{Rule 2 match?}
    C -- yes --> R2[Return Rule 2 outcome]
    C -- no --> D{...more rules...}
    D -- no match --> E[Return default value]
```
**Takeaway: rules are evaluated in order against the context until one matches; nothing matching falls through to a default — so rule order and a sane default are both load-bearing.**

> **Common misconception:** "The flag is on for that user, so it's on." No — the flag is on *for the context you sent*. A support ticket that says "it's broken for this customer" is, nine times out of ten, a mismatch between the context the targeting rule expects (e.g., `plan: "enterprise"`) and the context your code actually built (e.g., `plan: "Enterprise"` — case mismatch, or the field wasn't populated at all and defaulted to `null`). Debugging targeting means inspecting the *actual context object* sent for that request, not staring at the rule.

## The workflow (copy this)

A repeatable way to define and verify targeting for any flag:

1. **Name the target population in plain English first.** "Internal team plus 10% of Enterprise customers in the US, excluding anyone on the legacy billing plan." Write this sentence before touching the dashboard — it's your spec and your test oracle.
2. **Identify which attributes the sentence needs.** Here: employee flag, plan tier, region, rollout percentage, legacy-plan flag. Confirm each attribute is actually available in the context at the call site(s) where this flag will be checked. If one isn't, that's a blocker to resolve before you configure anything.
3. **Decide rule order by specificity, not creation order.** Most-specific/most-urgent rules first (e.g., an explicit kill-list or force-off list), broad cohort rules in the middle, catch-all default last.
4. **Configure targeting as segments where the rule is reused across flags**, and as one-off rules where it's specific to this flag. Don't inline "plan = Enterprise" into every flag if you'll want that cohort again next month — make it a segment.
5. **Set an explicit, safe default for "no rule matched."** This is not optional — it's the behavior every user outside your target population gets, including future users, including malformed contexts. Default should almost always be "off" / "old behavior" for a release flag.
6. **Verify by constructing 3-4 concrete contexts and predicting the outcome for each**, then actually evaluating them (test SDK, staging, or the vendor's "preview as user" tool). At minimum: one context that should clearly match, one that should clearly miss, and one edge case at the boundary of your rule (e.g., exactly the Nth percentile user, or a context missing an attribute).
7. **Write down who owns this targeting configuration and when it's expected to simplify** (tie to lesson 9 — flag debt). Targeting rules that made sense during a phased rollout become clutter once the feature is fully released; someone needs to be on the hook to delete them.

## Produce the artifact

Write the targeting spec for a flag before you configure it. Use this table format — it forces you to make the plain-English sentence concrete and gives you a test plan for free.

**Flag:** `new-checkout-flow`
**Plain-English target:** Internal team always on; 10% of US Enterprise customers; everyone else off.

| Order | Condition | Outcome | Why |
|---|---|---|---|
| 1 | `email` ends with `@ourcompany.com` | ON | Dogfooding, always wins |
| 2 | `plan == "legacy_billing"` | OFF | Known incompatible with new checkout |
| 3 | `plan == "enterprise" AND region == "US"` AND in 10% rollout bucket | ON | Controlled rollout cohort |
| default | (no rule matched) | OFF | Safe default — old checkout |

**Test contexts:**

| Context | Expected outcome | Why |
|---|---|---|
| `{email: "a@ourcompany.com", plan: "free"}` | ON | Rule 1 matches regardless of plan |
| `{plan: "legacy_billing", region: "US"}` | OFF | Rule 2 excludes before rollout rule is reached |
| `{plan: "enterprise", region: "US"}`, in bucket | ON | Rule 3 matches |
| `{plan: "enterprise", region: "UK"}` | OFF | Region doesn't match rule 3, falls to default |
| `{plan: null}` (malformed) | OFF | Falls to default — nothing crashes |

That last row matters as much as the happy path: a targeting spec that doesn't say what happens with a missing/malformed attribute isn't finished.

## Pitfalls

- **Treating rule order as "whatever order I added them."** Most tools evaluate top-down; a broad "50% of everyone" rule placed above a narrow "exclude legacy plan" rule will happily include legacy-plan users. Always sanity-check order against your plain-English spec.
- **No default, or a dangerous default.** If "no rule matched" isn't explicitly set to something safe, you're relying on the tool's own fallback behavior (often "off," sometimes "last evaluated value," sometimes an error) — know which one your SDK uses.
- **Context built inconsistently across call sites.** The same flag checked in the API layer, a background worker, and a cron job may each build context differently (worker might not have region; cron job might not have a user at all). Targeting that works in one place silently misfires in another.
- **Case sensitivity and type mismatches.** `"Enterprise"` vs `"enterprise"`, `region: "US"` vs `region: "us"`, a plan ID sent as a string vs an integer — these produce silent non-matches, not errors, so they're hard to catch without deliberate test contexts.
- **Confusing a segment definition with a snapshot.** A segment like "Enterprise customers" is usually live — it re-evaluates against current data, not a frozen list. If you needed "the Enterprise customers as of March 1st" for a cohort analysis, a live segment is the wrong tool; that's a static list or an experiment's exposure log (lesson 8), not a targeting segment.
- **Over-targeting instead of using entitlements.** If a rule is really "this feature is a paid feature, permanently gated by plan," that's not targeting on a temporary flag — that's an entitlement (lesson 7). Targeting is for temporary shaping of a rollout; permanent plan-gating belongs in the billing/plan system.
- **Percentage rollout without a stable bucketing key.** If "10% of users" re-randomizes on every request instead of hashing consistently per user ID, users flip between old and new behavior mid-session. (Full treatment in lesson 6 — flagged here because it's a targeting-context problem: the context needs a stable key to bucket on.)

## Terms used

- **Evaluation context** — the bag of attributes (user ID, plan, region, etc.) passed into a flag check at the moment of evaluation; the input to the targeting function.
- **Targeting rule** — a condition-to-outcome mapping attached to a flag (e.g., "if plan = Enterprise, return true").
- **Segment** — a named, reusable set of targeting conditions that can be referenced from multiple flags instead of duplicated.
- **Default value / fallthrough** — the outcome returned when no targeting rule matches the context.
- **Identity attribute** — a context field that identifies a specific individual or account (user ID, email, org ID), typically used for allowlisting.
- **Cohort** — a group of users sharing a segment attribute, targeted as a unit (e.g., "signed up after March 1st").
- **Bucketing key** — the stable attribute (usually user ID) hashed to deterministically assign a user to a percentage rollout group.

## Going deeper

- Vendor documentation for whatever flag tool you use (LaunchDarkly, Unleash, Flagsmith, Statsig, GrowthBook, or a homegrown service) will describe its specific rule-evaluation order and default-value semantics — these differ enough between tools that "how targeting evaluates" is not portable knowledge; check the actual docs before relying on assumed behavior.
- The general pattern here — evaluate an ordered rule list against a context object, fall through to a default — is the same shape as firewall rules, CSS specificity, and pattern-matching in most languages. If you've debugged "why did this CSS rule not apply" you already have the right instinct for debugging targeting misses.
- Lesson 6 builds directly on this: progressive rollout is targeting where one of the segment attributes is "percentage bucket," and the kill switch is targeting where a single rule (usually rule 1) can override everything else instantly.

## Check yourself

<details><summary>Q1: A targeting rule says "plan == Enterprise" is ON, but a paying Enterprise customer reports the feature is off for them. What's the first thing you check?</summary>

The actual evaluation context sent for that user's request — specifically whether the `plan` field is present, correctly cased, and matches the expected value/type. Targeting misses are usually context bugs, not rule bugs.
</details>

<details><summary>Q2: Why does rule order matter even though each rule's condition is independently correct?</summary>

Because evaluation stops at the first matching rule. A broad rule placed above a narrow exclusion rule will match first and the exclusion never gets checked, even though the exclusion rule itself is written correctly.
</details>

<details><summary>Q3: What's the difference between a segment and a one-off targeting rule?</summary>

A segment is a named, reusable definition of a cohort (e.g., "US Enterprise customers") that can be referenced by many flags. A one-off rule is written inline on a single flag and isn't reused. Use a segment when the same cohort logic will be needed elsewhere.
</details>

<details><summary>Q4: A flag is checked both in the main API and in a background worker. Targeting on "region" works in the API but always falls to default in the worker. Why, most likely?</summary>

The worker's evaluation context doesn't include a `region` field — the code building the context at that call site never populated it, so the rule can never match there regardless of the actual user's region.
</details>

<details><summary>Q5: A rule targets "plan == enterprise, permanently, forever, gating access to the SSO feature." Is this good use of flag targeting?</summary>

No — this describes a permanent business rule tied to what the customer pays for, which is an entitlement (lesson 7), not a flag. It should live in the billing/plan system, not be encoded as a targeting rule on a temporary flag.
</details>

## TL;DR

- A flag's outcome is a function of the **evaluation context** (user, plan, region, attributes), not a single global on/off value.
- Rules are evaluated in order until one matches; unmatched contexts fall to an explicit **default** — always set that default deliberately.
- **Segments** are named, reusable cohort definitions; use them instead of duplicating the same condition across flags.
- Most real targeting bugs are **context-building bugs** (missing/mismatched attributes at the call site), not rule-logic bugs.
- Context must be available at every call site that checks the flag — background jobs and cron tasks often can't target on the same attributes the API layer can.
- Percentage rollouts need a **stable bucketing key** (usually user ID) so users don't flip between variants mid-session — covered fully in lesson 6.
- If a "targeting rule" is really a permanent statement about what a customer paid for, it belongs in entitlements (lesson 7), not in flag targeting.
- Write the plain-English target sentence and a table of test contexts *before* configuring rules — it's your spec and your regression test in one artifact.
