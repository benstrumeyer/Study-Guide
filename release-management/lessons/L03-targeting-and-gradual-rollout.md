# Rung 3 — Targeting and Gradual Rollout

> **"On for everyone" is still a big-bang launch wearing a flag**: the real safety comes from deciding *who* "on" applies to, and growing that set slowly enough that problems surface cheaply.

**Tier:** Novice  ·  **Lesson handle:** A rollout rule sheet — rings defined, bucketing key chosen, percentage schedule written out, hold conditions stated.

---

## Intuition

Picture a Broadway show in the weeks before opening night. The first audience isn't the ticket-buying public; it's the cast's friends and family. They're an unusually forgiving crowd. They already want to love the show, and they'll pull the director aside afterward to mention that the third act drags. The director fixes the pacing before anyone important sees it.

The second audience is critics at press previews. They're sharper, but they're still there on purpose — they know the show is not finished. If a set piece collapses, it's embarrassing but not catastrophic. The show hasn't opened.

Opening night is when the full public pays full price and expects a polished experience. By then, the rough edges have already been found and sanded down by two progressively less forgiving audiences.

That sequence — friends-and-family, critics, general public — is exactly how a gradual rollout works. Each ring of users is a preview audience. The internal employees who use your own product every day are the friends-and-family night: they care, they'll report bugs, and a bad experience doesn't cost you a customer. Your opt-in beta users are the critics: engaged, technically comfortable, expecting something new but willing to tolerate rough edges. The general public is the full ticket-paying audience that you protect until the show is ready.

The key insight is that each audience is *more forgiving* than the next and *catches problems more cheaply*. A crash seen by ten internal employees is a Slack message. The same crash seen by ten thousand customers is a P1 incident, a support queue, and a revenue hit. Gradual rollout is the practice of buying down that cost by earning the right to the next audience.

Rung 2 gave you the on/off switch. Rung 3 teaches you how to aim it.

---

## What's actually happening

### Targeting rules: deciding who "on" applies to

A feature flag evaluation is a small decision tree. When a request arrives, the flag-management service doesn't just ask "is this flag enabled?" — it asks "is this flag enabled *for this particular request*?" To answer that, it walks a list of targeting rules in order.

A targeting rule is a condition expressed over attributes attached to the request or the user making it. Common attributes include:

- **User ID** — the stable identifier for a specific account
- **Email domain** — useful for catching all employees (`@yourcompany.com`)
- **Plan tier** — enterprise customers vs. free users
- **Region or data center** — geographic rollout when compliance or latency differs
- **Beta opt-in** — a flag the user explicitly set on their own account
- **Internal employee** — a boolean you store on the user record

The rule evaluation produces a variant for that user: typically `true` (the new behavior) or `false` (the old behavior), though multi-variant flags can return strings or JSON.

The rules are evaluated in priority order, and the first rule that matches wins. A typical arrangement looks like:

1. If `user.is_internal == true`, return `true` (always show internal employees the new feature)
2. If `user.email_domain == "bigcustomer.com"`, return `false` (explicitly exclude a sensitive enterprise customer)
3. If the user falls in the 10% percentage bucket, return `true`
4. Default: return `false`

```mermaid
flowchart TD
    A["Request arrives<br/>(user + flag name)"] --> B{"user.is_internal<br/>== true?"}
    B -->|yes| T["Return: true<br/>(new behavior)"]
    B -->|no| C{"user.email_domain<br/>== bigcustomer.com?"}
    C -->|yes| F["Return: false<br/>(explicit exclusion)"]
    C -->|no| D{"In 10% rollout<br/>bucket?"}
    D -->|yes| T
    D -->|no| E["Return: false<br/>(default)"]
```

*Targeting rules are walked in priority order; the first match wins.*

Rule 2 illustrates an important nuance: targeting is not only about *expanding* the audience. You also use it to carve out exceptions — a customer on a fragile integration, a region with a regulatory constraint, a partner whose contract forbids behavioral changes without notice.

### The difference between targeting, the boolean, and the deploy

It is worth pausing to be precise about what is happening at each layer:

- **The deploy** (rung 4's territory) is about how the new code physically arrived on the servers. The bytes are there regardless of whether the flag is on.
- **The flag default** (rung 2's territory) is the global on/off switch. If the flag is globally off, no targeting rules run — everyone gets the old behavior.
- **Targeting rules** (this rung) are the audience-selection layer. They only run when the flag is globally enabled. They answer the question: of the users the flag *could* reach, which ones actually see it?

This layering matters. You can deploy the code on Monday (rung 4), globally enable the flag for internal users only on Tuesday (rung 3, internal ring), and expand to 5% of all users on Wednesday — all without a new deploy.

### Percentage rollouts and the flicker problem

Once you move beyond named users and explicit attribute rules, you need a way to express "enable this for roughly N% of users." The naive approach is to generate a random number between 0 and 100 on each flag evaluation and return `true` if it falls below N.

This is wrong, and the wrongness has a name: the **flicker problem**.

If the percentage check is stateless — a fresh coin flip every time — then a single user can oscillate between old and new behavior across requests. They log in, see the redesigned checkout flow, add something to their cart, and on the next page load they're back to the old flow. Their cart now references UI state that doesn't exist. Or they read an announcement banner ("try our new feature!"), click the link, and land on the old feature because the random draw came up differently. From the user's perspective, the product is broken. From your perspective, you have a support ticket and a confused engineer who can't reproduce the issue locally.

The root cause is that the decision is not *stable* across requests for the same user. You need stickiness.

### Consistent hashing for stickiness

The solution is to replace the stateless coin flip with a deterministic function of a stable input. The standard technique is consistent hashing.

The idea is conceptually simple. You pick a **bucketing key** — a value that is stable for a given user across all requests, typically the user's ID combined with the flag's name (or a namespace string). You feed that combined key into a hash function that produces a number uniformly distributed across a fixed range, and then you map that number into a bucket from 0 to 99.

Because the hash function is deterministic, the same user ID plus the same flag name always produces the same hash, and therefore always maps to the same bucket. Bucket 47, say. If the rollout percentage is 50, the user is in (bucket 47 < 50, so `true`). If the percentage drops to 30, the user is out (47 >= 30, so `false`). If it rises to 60, the user is still in.

The critical property here is **monotonicity**: raising the percentage only ever adds new users. It never reassigns existing users. Users in bucket 0-49 who were already seeing the new behavior stay in it when you expand from 50% to 60%. Users in buckets 50-59 join them. No one who was in gets shuffled out; no one gets shuffled into a different bucket. The rollout is purely additive.

This is why including the flag name in the bucketing key matters. If you hash only on user ID, then all flags hash the same way, and the 10% of users who happen to land in the first bucket get *every* flag at 10%. You've accidentally correlated your experiments. Including the flag name (or some per-flag salt) decorrelates them, so a user's bucket assignment is independent across different flags.

You don't need to implement this yourself. Every feature flag service provides it. But understanding why it works helps you use it correctly — specifically in choosing what goes into the bucketing key.

The bucketer itself is a handful of lines once you see the shape of it:

```python
import hashlib

def in_rollout(user_id: str, flag_name: str, percentage: int) -> bool:
    key = f"{user_id}:{flag_name}"
    digest = hashlib.md5(key.encode()).hexdigest()
    bucket = int(digest, 16) % 100        # stable 0-99 bucket
    return bucket < percentage

# Same user, same flag -> same bucket, every time.
in_rollout("user_4471", "checkout.new-flow-enabled", 10)   # False today...
in_rollout("user_4471", "checkout.new-flow-enabled", 15)   # ...still False at 15%
in_rollout("user_4471", "checkout.new-flow-enabled", 60)   # True once the bucket is crossed, then stays True
```

### Bucketing key choice: the unit of consistency

The bucketing key determines what "same user" means to your hash function. This choice is not trivial, and getting it wrong is one of the most common gradual-rollout mistakes.

**Per-user keying** uses the authenticated user's account ID. This is correct for most consumer products. Each person gets a stable experience across devices and sessions.

**Per-account (org) keying** uses the organization or workspace ID in a multi-tenant B2B product. This is often the right choice because in B2B, the decision to use a feature isn't individual — it's organizational. If one person in a company sees the new checkout flow and their colleague sees the old one, you have created a support nightmare ("it works for Sarah but not for me"). The whole org should be in the same bucket. You achieve this by hashing on the org ID instead of the user ID.

**Per-session keying** uses a session token or anonymous session ID. This is sometimes appropriate for logged-out experiences or A/B tests on landing pages. But sessions expire. A user who clears cookies gets a new session and may land in a different bucket. For features that touch persistent state — anything saved, anything billed — per-session keying is almost always wrong.

The rule of thumb is: the bucketing key should match the *unit of trust and continuity* in your product. Who is it that experiences this change as a coherent whole? That entity's ID is your bucketing key.

### Rings and cohorts: ordering the audiences

Percentage buckets alone don't give you the full theater-preview structure. You also want to express a *sequence* of audiences, each expanded only after the previous one looks healthy.

The conventional vocabulary uses **rings** or **cohorts**:

- **Ring 0 / Internal ring**: your own employees using the product in their daily work. Sometimes called "dogfooding" — eating your own dog food. This ring is always-on by attribute rule (`is_internal == true`), not by percentage, because you want 100% of internal users in it. The value here is not statistical; it's that people who understand the system are the first to feel its failure modes. They will notice and report problems without any prompting, and they can escalate instantly.

- **Ring 1 / Beta cohort**: users who have explicitly opted into early access, or a small curated set of engaged customers you've invited. Percentage is typically single digits to low double digits. These users expect something new; they will not be surprised by an imperfect experience. Their feedback is high-signal.

- **Ring 2 / General availability (GA)**: the full userbase. You expand here only after rings 0 and 1 have had enough bake time to be confident. "Bake time" means the period you leave a rollout at a given percentage and watch metrics before advancing.

Each ring boundary is a deliberate hold point. You define in advance what "healthy enough to advance" looks like — this is the bridge to rung 5, where guardrail metrics formalize that judgment.

The rings form concentric circles of exposure. The internal ring is the smallest and most forgiving. Each subsequent ring is larger and less forgiving, but by the time you reach it, you've already found the cheap bugs.

### Distinguishing layers one more time

Now that all three concepts are on the table, a clean summary:

| Layer | Question it answers | Who controls it | Speed of change |
|---|---|---|---|
| Deploy strategy | How does new code arrive on servers? | Infrastructure/platform | Minutes to hours |
| Flag default | Is this feature globally enabled? | Feature owner | Seconds |
| Targeting rules | Which users see it as enabled? | Feature owner | Seconds |

A flag being off does not mean the code isn't deployed. A flag being on does not mean all users see it. These are independent knobs, and their independence is the point.

---

## The workflow (copy this)

This is the sequence you follow when launching a feature through rings. Each step is deliberate and verifiable before you advance.

**Step 1: Define your rings on paper before writing any flag config.**

Write down: who is in each ring, what attribute identifies them, and what "healthy enough to advance" means for each transition. Don't start configuring the flag until this is written. You will not have time to think clearly about hold conditions when you're in the middle of a rollout incident.

**Step 2: Create the flag in your flag-management service with a default of `false`.**

Give it a name that is specific to the feature (`checkout_v2_redesign`, not `new_checkout`). Add a description and an owner. Set an expiry date if your system supports it. The flag should be globally off — no users see anything yet.

**Step 3: Write the internal-ring targeting rule.**

Add a rule: `if user.is_internal == true, return true`. Deploy nothing. The new code is already on the servers (rung 4 happened first, or will happen now with the flag safely off). Flip the flag on for internal users. Communicate to your team internally: "this is now live for you, please report anything odd."

**Step 4: Monitor the internal ring for a meaningful bake time.**

"Meaningful" depends on traffic volume. For a low-traffic internal surface, this might be a day. For a high-volume internal tool, an hour may be enough. What are you watching? Error rates on the new code path, any exceptions in your logging service, and — crucially — whether any internal user reports something broken. If the internal ring is quiet and healthy, advance.

**Step 5: Add the beta-cohort rule.**

Add a second rule: `if user.beta_opt_in == true, return true`. Alternatively, use a percentage rule at a low number — 1% to 5% is common for the first external exposure. Confirm that your flag service is using consistent hashing on `user_id + flag_name` (or your equivalent stable key). Verify stickiness manually: pick a specific user ID you control, evaluate the flag ten times in a row, confirm the result is identical every time.

**Step 6: Verify stickiness and monotonicity as you advance percentages.**

Raise from 5% to 10%. Confirm that users who were already in the 5% bucket are still getting `true`. Most flag services let you inspect a specific user's evaluation — use that. Raise to 20%, 50%, and so on, each time after a bake period. Document what you're observing at each step.

**Step 7: At 100%, you have reached general availability.**

At this point the flag is doing nothing useful — everyone is getting `true`, so the conditional is dead code. Schedule cleanup: remove the flag from config, remove the conditional from the codebase, and delete the old code path. Flag debt is real (rung 8 covers it in depth), and a flag that stays past its useful life is a liability.

---

## Produce the artifact

Your lesson handle is a **rollout rule sheet**. This is a lightweight document — a table or structured text — that you fill in before you touch any flag configuration. Its purpose is to make explicit the decisions that are usually left vague until something goes wrong.

```
ROLLOUT RULE SHEET
==================
Feature: [short name, matches flag name]
Flag name: [exact identifier in flag service]
Owner: [person responsible for advancing and retiring this flag]
Created: [date]
Target GA date: [date — used for scheduling cleanup]

BUCKETING KEY
-------------
Key: [user_id | org_id | session_id — pick one]
Reason: [one sentence justifying the choice]
Per-flag salt: [flag name or namespace string combined with key]

RINGS
-----
Ring 0 — Internal
  Rule: user.is_internal == true
  Coverage: ~[N] internal users
  Bake time: [e.g., 2 business days]
  Hold conditions (do NOT advance if):
    - Error rate on new code path > baseline
    - Any internal user reports broken state
    - [feature-specific condition]

Ring 1 — Beta
  Rule: user.beta_opt_in == true OR percentage_bucket < 5
  Coverage: opt-in users + ~5% of logged-in userbase
  Bake time: [e.g., 5 business days]
  Hold conditions:
    - Error rate increase > [threshold]
    - [key business metric] degrades
    - [feature-specific condition]

Ring 2 — General Availability
  Rule: percentage_bucket < 100
  Schedule: advance in steps [5% → 10% → 25% → 50% → 100%]
  Bake time per step: [e.g., 24 hours minimum]
  Hold conditions:
    - [same as Ring 1, adjusted thresholds for scale]

EXPLICIT EXCLUSIONS
-------------------
[List any users/orgs/regions that should be hard-excluded regardless of percentage]
  - Org: BigSensitiveCustomer — reason: custom integration, notify account team first
  - Region: EU — reason: legal review pending

STICKINESS VERIFICATION
------------------------
Test user IDs to verify stickiness after each percentage change:
  - [user_id_1]
  - [user_id_2]
Verify: evaluate flag 5x in a row for each ID, confirm same result every time.

RETIREMENT
----------
Retirement trigger: flag at 100% for [N] days with no issues
Cleanup checklist:
  [ ] Remove targeting rules
  [ ] Remove flag from service
  [ ] Remove conditional from code
  [ ] Delete old code path
  [ ] Update tests
```

Fill this in before you create the flag. Keep it in your team's wiki or your PR description. It is the contract for how this rollout will proceed.

---

## Pitfalls

**Pitfall 1: Unstable bucketing key — "The flicker problem in disguise"**

The tell: users report inconsistent experiences — the feature appears and disappears across page loads, or within the same session. Support tickets say "it worked for me earlier but now it's gone." Engineers can't reproduce the issue because they're always seeing one side.

Fix: audit what your flag service is using as the bucketing key. If it is anything derived from a session token, a request ID, a timestamp, or anything that changes across requests, replace it with the stable user or account ID. After fixing, manually verify stickiness by evaluating the same user ID twenty times in a row from the flag service's inspection tool.

**Pitfall 2: Reshuffling on percentage increase — "The reassignment trap"**

The tell: when you raise the percentage from 20% to 30%, users who were previously in the flag start reporting they lost it, and new users are getting it. Your metrics jump around instead of smoothly trending as new users are added.

Fix: this indicates the hash-to-bucket mapping is not monotonic — likely the implementation is re-sorting or re-modulating after each percentage change rather than using a stable 0-99 bucket assignment. Most production flag services handle this correctly, but if you've built your own or are using a library, verify that the hash produces a stable 0-99 bucket per user, and that percentage checks are `bucket < N` rather than `bucket % total_buckets < pct_buckets`.

**Pitfall 3: Trusting client-supplied attributes**

The tell: your targeting rule evaluates `user.plan == "enterprise"`, but that attribute is being sent in the request header or as a query parameter from the client. A user on a free plan sends `plan=enterprise` in their request and gets the enterprise feature. You discover this when a support team member asks how someone on a free tier got access to a paid feature.

Fix: never evaluate targeting rules on attributes the client can set or forge. Attributes used in targeting rules must come from server-side sources: your auth token, your database, your user service. The flag evaluation should happen server-side, or the attributes fed into it should be fetched server-side from a trusted store. Client-side flag SDKs are legitimate, but they must be bootstrapped with attributes your server has already verified.

**Pitfall 4: No internal ring — "Testing on real users first"**

The tell: the team knows the feature is risky, but the first external exposure is a 5% percentage rollout of actual customers. When a subtle bug surfaces at 5%, you don't know whether it would have been caught by an internal ring, and you've already annoyed some paying customers.

Fix: always include an internal ring, even if your company has only five employees. The value isn't statistical coverage; it's that people who understand the system are the first to experience its failure modes. They have context, they won't churn, and they will tell you what broke without you having to ask. The internal ring is not optional — it's the cheapest bug-finding you'll ever do.

**Pitfall 5: Percentage rollout with no metric to watch**

The tell: you expand from 5% to 50% because you've been at 5% for a week and "nothing caught fire." You don't have a specific metric defined for what "healthy" means on this flag. At 50%, something subtle starts degrading — conversion rate drops slightly, a background job runs slower — but no one notices until 100% because no one was watching for it.

Fix: before your first external exposure, write down at least one metric that this feature could affect. It doesn't need to be a formal SLO (that's rung 5's territory), but it needs to exist. "Watch the checkout completion rate in the analytics dashboard" is enough for now. The discipline of naming the metric forces you to think about what could go wrong, and it gives you a reason to pause at each ring rather than advancing on autopilot.

**Pitfall 6: Targeting on the wrong organizational unit in B2B**

The tell: in your B2B product, you hash on user ID. User A at Acme Corp lands in the 10% bucket and sees the new feature. User B at Acme Corp doesn't. User B calls User A and says "what are you talking about, I don't see that button." Acme Corp's admin opens a support ticket. Your account manager is in an awkward conversation.

Fix: in any product where the unit of value and billing is an organization, hash on org ID (or workspace ID, or tenant ID — whatever your data model calls it). The entire organization should be in or out together. If your product is truly individual (personal tools, consumer apps), user ID is correct. If there's any collaborative or organizational context, consider whether org-level stickiness serves your users better.

---

## Terms used

- **Big-bang launch**: shipping a change to all users simultaneously, with no gradual exposure or ability to retract per-user. High blast radius.

- **Targeting rule**: a condition evaluated against request or user attributes that determines which variant of a feature flag a specific user receives. Rules are evaluated in priority order; the first match wins.

- **Attribute-based targeting**: a style of targeting where rules reference properties of the user or request (email domain, plan tier, region, opt-in status) rather than an explicit list of IDs.

- **Percentage rollout**: a targeting rule that enables a feature for a fraction of users, expressed as a percentage. Requires consistent hashing to avoid the flicker problem.

- **Bucketing key**: the stable input to a hash function that determines which percentage bucket a user falls into. Must be stable across requests for a given user; typically user ID or org ID combined with the flag name.

- **Consistent hashing**: a technique for mapping an input (the bucketing key) to a bucket in a fixed range (0-99) such that the same input always maps to the same bucket. Enables stickiness and monotonic rollout expansion.

- **Stickiness (variant consistency)**: the property that a given user receives the same flag variant on every evaluation, regardless of how many times the flag is evaluated or across which requests. Achieved via consistent hashing.

- **Ring / cohort**: a defined audience segment exposed to a new feature at a given stage of rollout. Rings are ordered from smallest and most forgiving to largest, with a hold period between each.

- **Internal ring / dogfooding**: the first ring in a rollout, consisting of the company's own employees using the product in their daily work. Identified by an attribute rule, not a percentage. The cheapest place to find bugs.

- **Beta cohort**: users who have opted into early access, or a curated set of engaged customers willing to tolerate pre-GA experiences. Usually ring 1 after internal.

- **General availability (GA)**: the state where a feature is available to the full intended user base. Reached by expanding the percentage rollout to 100% after all prior rings are healthy.

- **Bake time**: the period you hold a rollout at a given percentage before advancing to the next, during which you monitor metrics and watch for issues.

- **Flicker problem**: the user experience failure caused by stateless percentage evaluation, where a user's flag result changes from request to request, producing inconsistent UI state.

- **Monotonicity**: the property of a rollout where raising the percentage only ever adds new users to the "on" bucket and never reassigns or removes users who were already in.

- **Flag value / flag evaluation**: the result of asking the flag-management service "for this user, what is the value of this flag?" The answer may be a boolean, a string, or a JSON object depending on the flag type.

- **Default-off / fail-safe default**: the flag's behavior when the flag service is unreachable or evaluation fails. Default-off returns the old/safe behavior. Almost always the correct choice for new features.

- **Release toggle**: a feature flag used to decouple deployment from release, enabling code to be deployed dark and then exposed gradually. The category of flag this lesson primarily discusses.

- **Deploy vs. release (decoupling)**: the separation of getting code onto servers (deploy) from exposing that code's behavior to users (release). Feature flags are the primary mechanism for maintaining this separation.

- **Blast radius**: the scope of users or systems affected if a release goes wrong. Gradual rollout reduces blast radius by limiting exposure at each stage.

---

## Going deeper

**Read:** If you want to understand how flag evaluation works under the hood in a popular open-source system, read the OpenFeature specification (openfeature.dev). It defines a standard provider interface that abstracts over different flag backends and makes the evaluation model concrete without tying you to one vendor.

**Practice:** Take a feature you're currently building and fill out the rollout rule sheet before writing any code. Even if you end up not using a flag service, the exercise of defining rings and hold conditions will sharpen your sense of what could go wrong. Try to identify your bucketing key, your internal ring criteria, and at least one metric to watch.

**Practice:** Implement a toy consistent-hash bucketer in whatever language you're most comfortable in. Take a list of one hundred user IDs, hash each one combined with a flag name, and map to a 0-99 bucket. Plot how many users are in bucket N for N from 1 to 100. Notice that the set is monotonically growing — users already in never fall out. Verify that a different flag name (different salt) produces a different distribution.

**Bridge to Rung 4:** Rung 3 has given you full control over *who sees what* — targeting rules, percentage rollouts, rings. But it has said almost nothing about *how the code physically arrived on the servers in the first place*. That is the territory of deploy strategies. Rung 4 covers recreate, rolling, blue-green, and canary deploys — each a different answer to the question of how you move traffic from old code to new code. Targeting controls exposure; deploy strategy controls how the bytes got there. They are independent knobs, and rung 5 shows you how to use both together for maximum safety.
