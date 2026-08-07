# Feature Flags & Entitlements — The High-Level Lesson

This is a standalone mini-course. You don't need the rest of the study guide open to use it — everything you need to reason out loud about flags, entitlements, and experiments is in this one file. It walks the same ten-rung ladder as the full guide, but compressed into one continuous conversation: read a part, then use the self-quiz questions to test yourself out loud before moving on. If you're doing this as spoken Q&A, treat each part's quiz as a checkpoint — don't let yourself skate past a question you can't actually answer in your own words.

The one sentence that holds the whole guide together: **three things look identical in code — a flag, an entitlement, and an experiment — but they have completely different lifetimes and owners, and confusing them is the single most expensive mistake a team makes with this machinery.**

---

## Part 1 — What a Flag Is

**Handle:** A flag is an if-statement you can flip without shipping new code.

### The mechanism

Start from the most boring possible definition, because everything else in this guide is a refinement of it. Normally, when you want to change what your software does, you change the source code, run it through a build, and deploy the result. The behavior of the program is fixed at deploy time — whatever logic you wrote is what runs, for every user, until the next deploy.

A feature flag breaks that link. Instead of hard-coding a decision into the source, you write a conditional that asks an external question at the moment the code runs: "is this thing on?" That answer doesn't live in the source code — it lives somewhere else, typically a small key-value store or a dedicated flag service, and it can change without anyone touching the codebase or running a deploy pipeline. The shape in code is almost always some variant of:

```
if (isEnabled("new-checkout-flow")) {
  return renderNewCheckout();
} else {
  return renderOldCheckout();
}
```

The `isEnabled` call is a runtime lookup, not a compile-time constant. That's the entire trick, and it's worth sitting with how simple it is, because everything downstream in this guide — targeting, rollout percentages, kill switches, entitlements, experiments — is just answering the question "okay, but *how* does `isEnabled` decide, and *who* gets to change that decision?" with progressively more sophistication. The first rung is just: the decision moved out of the compiled binary and into something you can edit live.

Why does this matter at all? Because deploying and changing behavior used to be the same act. If you wanted a different behavior in production, you had no choice but to go through code review, CI, and a deploy — even for something as simple as "actually, don't show this button today." A flag decouples those two things. You can deploy code that contains a new behavior, and separately, independently, decide whether anyone experiences that behavior. That decoupling is valuable enough on its own that it's worth building infrastructure around it, and that infrastructure is what the rest of this course covers.

There's a second, quieter benefit that's easy to miss: a flag check reads a value from *outside* the deployed artifact. That means the same deployed binary can behave differently for different requests, different users, different times of day — all without a new deploy. A raw `if` statement baked into source code can't do that; every user gets the same branch, chosen once at build time (or more precisely, hard-coded permanently, since there's no branch at all without the flag). The flag turns a static decision into a dynamic one.

### Worked example

Imagine you've built a redesigned pricing page. Without a flag, shipping it means: merge the PR, deploy, and everyone sees the new page immediately, the moment the deploy finishes rolling out. If something's subtly wrong — a broken layout on Safari, a miscalculated price — your only lever is another deploy, which takes however long your pipeline takes, plus however long it takes someone to notice, write the fix, and get it reviewed.

With a flag: you deploy the new pricing page code, but it's wrapped in `if (isEnabled("new-pricing-page"))`, defaulting to `false`. The deploy ships, nothing visibly changes — the code is *in* production but *dormant*. When you're ready, you flip the flag to `true` in the flag service's dashboard. Now everyone sees the new page, with zero additional deploys. If Safari is broken, you flip it back to `false` — again, no deploy, just an edit to a value the running application reads on its next check. The fix for "something's wrong" went from "write code, deploy" to "click a toggle," which is a difference of minutes versus potentially hours.

### Self-quiz

1. What's the fundamental difference between a raw `if` statement baked into source code and a feature-flagged `if` statement, in terms of *when* the decision it makes gets fixed?
2. If a codebase has zero feature flags, does it have zero runtime conditionals? What's actually missing when people say "we should flag this"?
3. Why is "deploy the code, don't flip the flag yet" a meaningfully different state from "haven't written the code yet"?

<details><summary>Answers</summary>

1. A raw `if` baked into source has its outcome effectively fixed once compiled/deployed — every user gets whichever branch the code always takes, and changing it requires a new deploy. A flagged `if` reads its condition from an external, live-editable source at runtime, so the outcome can change without a new deploy.
2. No — plenty of ordinary conditionals exist in any codebase (validating input, branching on user role, etc.). What's missing when people say "flag this" is specifically an *externally controllable, runtime-editable* condition — one whose value lives outside the deployed binary and can be changed without a build/deploy cycle.
3. "Deployed but flag off" means the code exists in production, has been through CI and code review, and is one toggle-flip away from being live — the risk of "will this even build/run" is already retired. "Haven't written the code" means none of that has happened yet. The flag state is the difference between "verified and dormant" and "doesn't exist."

</details>

---

## Part 2 — Deploy vs Release

**Handle:** Deploy puts the code in production; release lets users see it — a flag cuts the wire between the two.

### The mechanism

Most engineers grow up treating "deploy" and "release" as synonyms — you ship code, users see the new behavior, done. Flags force you to split that into two genuinely separate events, and once you've internalized the split you can't unsee it:

- **Deploy** — the code is now running in production. It has passed CI, passed review, and is physically executing on your servers or in your users' browsers. Nobody outside the team necessarily knows this happened.
- **Release** — users can now actually observe and interact with the new behavior. Something — a flag, a config change, a routing rule — has been flipped so that the code path deployed above is actually reachable.

A flag is the wire between those two events, and its entire job is to let you control that wire independently of the deploy pipeline. Before flags (or in codebases that don't use them), deploy and release happen atomically — the moment the deploy finishes, the release has happened too, whether you meant it to or not. That coupling is the source of a huge amount of operational risk: you cannot deploy without releasing, so every deploy is also a live user-facing event, with all the pressure and blast radius that implies.

Separating them buys you several distinct capabilities, and it's worth naming them individually because each solves a different problem:

**Dark launches.** You can deploy a feature and let it run in production — hitting real infrastructure, real databases, real load — without any user ever seeing it. This is how teams validate that new code doesn't fall over under production conditions (which staging environments notoriously fail to replicate) before a single real user is exposed to it. The code executes, sometimes even on real traffic via shadow requests, but the *result* is discarded or hidden.

**Ship-then-reveal, on your own schedule.** Marketing wants a feature to go live at a specific moment — a keynote, an embargo lift, a coordinated announcement across web and mobile. Deploying the code weeks in advance and flipping the flag at the exact right minute means the risky part (does the deploy work) and the timing-sensitive part (does the reveal happen on schedule) are decoupled. You're not racing a deploy pipeline against a marketing deadline.

**Trunk-based development and frequent merging.** This is the one with the biggest structural effect on how teams work. Without flags, an in-progress feature that isn't ready for users has to live on a long-running branch until it's fully done, which means it drifts further and further from `main`, and merging it back becomes progressively more painful the longer it stays out. With flags, you can merge incomplete work into `main` continuously — behind a flag that's off — and everyone stays on one branch. The flag, not the branch, is what hides unfinished work from users. This is a major reason feature flags became standard practice: they're not just an ops safety net, they're an enabler of a fundamentally different (and generally healthier) branching strategy.

### Worked example

A team is building a redesigned notifications system. Under a branch-based workflow, they'd create `feature/new-notifications`, work on it for six weeks, and merge it back in one large, risky PR at the end — by which point `main` has moved substantially and the merge itself becomes a project.

Under a flag-based workflow: they merge small, incremental PRs into `main` daily, each one adding a piece of the new notifications system, all gated behind `isEnabled("new-notifications")` defaulting to `false`. Every merge is deployed as part of the normal pipeline — the code is in production the whole time, dormant. Nothing about `main` ever drifts far from what's deployed, because it basically *is* what's deployed, continuously. When the feature is finished, there's no giant merge — there's a flag flip. The deploy already happened, incrementally, over six weeks; the release is a single, low-risk toggle.

### Self-quiz

1. Give a scenario where you would deploy code but deliberately never intend to release it to any real user (hint: think about why you'd deploy something users never see).
2. Why does decoupling deploy from release make trunk-based development (frequent merges into one shared branch) more practical than long-lived feature branches?
3. If a deploy and a release always happen atomically together, what does that imply about the blast radius of every single deploy?

<details><summary>Answers</summary>

1. A dark launch to validate real production conditions — the code runs against live infrastructure and load to catch problems staging can't surface, but the flag stays off so no user ever sees or is affected by the output.
2. Because unfinished work can be merged into the shared branch continuously (behind a flag that's off) instead of living on a diverging long-running branch. The flag, not branch isolation, is what hides incomplete work from users, so everyone can stay on one branch without unfinished features leaking to production users.
3. It means every deploy is automatically a live, user-facing event — there's no way to ship code to production without simultaneously exposing whatever that code does to real users, which means every deploy carries full release-level risk and pressure, even ones that are purely internal refactors riding along with a feature.

</details>

---

## Part 3 — The Three Lookalikes

**Handle:** Same switch, three lifetimes — flags you delete, entitlements you keep, experiments you measure.

### The mechanism

This is the spine of the whole guide, so slow down here. Look at this line of code:

```
if (isEnabled("new-checkout-flow", user)) {
  return renderNewCheckout();
}
```

With nothing but that line in front of you, can you tell whether this is a feature being rolled out to 5% of users this week, a premium feature the customer paid for and will have forever, or a randomized A/B test measuring conversion lift? You cannot. The `if` statement, the `isEnabled()` call, and the boolean it returns are identical in all three cases. That's the trap: three completely different systems, with different owners, different lifetimes, and different consequences for getting them wrong, all compile down to the exact same shape.

The three lookalikes, defined properly:

**Flags** — operational levers *engineering* controls to manage the safety of a rollout. A flag exists because deploy and release are different moments (Part 2), and you want a dial between them. Flags are meant to be temporary: once a feature is fully rolled out and proven stable, the flag gets deleted and the code just does the thing, unconditionally, forever.

**Entitlements** — permanent business rules describing what a *customer* is allowed to do because of what they pay for. An entitlement isn't "is this safe to show yet" — it's "did this customer buy this." Entitlements never get cleaned up after a rollout, because they were never scaffolding around a rollout in the first place. They're the pricing model, expressed in code, and they live exactly as long as the pricing tier does.

**Experiments** — flags with a research question attached. An experiment randomly assigns each user to a variant, holds that assignment steady over time, logs who saw what, and measures the effect on some metric. It looks like a flag in the code, but the point isn't operational safety, it's producing a statistically defensible answer to "does B do better than A."

The axes that actually distinguish them never show up in the `if` statement at all — they live in metadata:

| Axis | Flag | Entitlement | Experiment |
|---|---|---|---|
| Why it exists | De-risk a rollout | Enforce what was purchased | Answer a measurement question |
| Who decides the value | Engineering, via rollout plan | Billing system, from the plan | Randomization algorithm |
| Typical lifetime | Days to weeks | Life of the subscription | Weeks, then removed either way |
| What happens when "done" | Flag deleted, code unconditional | Never "done" — it's the product | Winner shipped unconditionally, loser deleted |
| Who owns cleanup | The shipping engineer | Nobody — it's not debt | The experimenter/growth team |
| Where it should live | Flag service | Billing/entitlements service | Experiment platform |

Confusing them in either direction causes real damage. Mistake an entitlement for a flag, and a flag-hygiene sweep six months later sees a toggle that's "been at 100% forever," concludes it's stale, deletes it — and a paid-only feature becomes free for everyone, because nobody decided that, a cleanup script did. Mistake a flag for an experiment, and you ramp a rollout to 50%, watch conversion for a week, see a lift, and ship — except there was no sticky assignment (users got reshuffled bucket to bucket) and no exposure log, so the "lift" you saw has no evidentiary weight; it might be real, might be a weekend effect, and you'll never know. Mistake an experiment for a flag, and when the test concludes, engineering "just leaves the flag at 100%" instead of hard-coding the winner and deleting the loser's code — now there's a permanent conditional whose only reason for existing was a finished measurement question, and its name gives no hint whether it's still being measured or just forgotten.

The single question that sorts any toggle correctly: **"Who decided this value, and why?"** A human on the eng team managing rollout risk → flag. The billing/plan system, based on what was purchased → entitlement. A randomization algorithm, to produce a measurement → experiment. If you can't answer that question about a toggle in front of you, you don't actually know what it is yet.

One nuance worth being precise about: shared *infrastructure* does not imply shared *governance*. It's completely normal — even good practice — for an entitlement to be *implemented* using the same flag-service SDK and targeting-rule mechanism as a flag ("if plan == pro"). That's just convenient plumbing. But that infra choice must never mean the entitlement gets swept into the flag team's "stale flags older than 90 days" report and auto-flagged for deletion. Infrastructure and governance are separate concerns, and this distinction is what Part 10 builds out fully.

### Worked example

A team ships "advanced analytics" gated on a flag literally named `advanced-analytics-enabled`, targeted so that it evaluates `true` only for users on the Pro plan. Functionally, this is working correctly — Pro users get the feature, everyone else doesn't. Eighteen months pass. Someone doing routine flag cleanup runs their "flags stuck at 100% for a long time" report, finds `advanced-analytics-enabled`, sees it's been effectively "on" for its targeted segment forever, reasonably concludes it's a finished rollout that's now stale, and deletes it as part of a batch cleanup. Deleting the flag makes the code path unconditional — meaning *everyone*, including free-tier users, now gets advanced analytics. Nobody decided to give the feature away. A flag-hygiene process did it by accident, because the toggle was never correctly labeled as what it actually was: a permanent entitlement, wearing a flag's name and a flag's targeting mechanism, but governed like it was disposable scaffolding. The fix wasn't a smarter cleanup script — it was naming and metadata that told the truth about what kind of toggle this was from day one.

### Self-quiz

1. Why does the code shape (`if (isEnabled(...))`) give you zero information about whether you're looking at a flag, an entitlement, or an experiment?
2. A toggle's value is set by the billing system based on the customer's subscription record, and no engineer manually flips it. What kind of toggle is this, and should it ever be deleted?
3. Why is "it's implemented with the same flag-service SDK" not evidence that a toggle should be governed (owned, expired, cleaned up) like a flag?

<details><summary>Answers</summary>

1. Because all three compile to the identical runtime pattern — a boolean lookup and a branch. The information that actually distinguishes them (who decided the value, why it exists, when it should end) lives entirely in metadata — a name, a description, a system of record — none of which is visible in the code itself.
2. It's an entitlement. It should never be deleted as "stale" — its value will keep changing as customers upgrade or downgrade plans, but the *check itself* is permanent, lasting as long as the pricing tier exists. Only the tier being discontinued entirely would end it.
3. Because the SDK/flag-service is shared *infrastructure* — convenient plumbing anyone can build targeting rules on top of — not shared *governance*. An entitlement or experiment can be implemented using the exact same targeting mechanism as a flag while having a completely different owner, lifetime, and deletion rule. Using the same tool doesn't make two toggles the same kind of thing.

</details>

---

## Part 4 — The Flag Taxonomy

**Handle:** Four toggles on two axes: how long it lives and how fast it changes.

### The mechanism

Part 3 split the world into flags, entitlements, and experiments by *owner and lifetime*. This rung zooms into the "flag" category specifically (plus keeps entitlements and experiments in the frame) and gives you a finer-grained taxonomy that's useful once you're actually deciding how to build or configure a specific toggle. There are four commonly recognized types, and they sit on two independent axes:

- **Longevity** — how long is this toggle meant to exist? Days-to-weeks (short-lived) or indefinitely (long-lived)?
- **Dynamism** — how often, and by what mechanism, does the value change? Set once and left alone, or continuously re-evaluated per-request against live conditions?

**Release flags** — short-lived, and set relatively statically (a rollout percentage that ramps over days/weeks, not per-request). Their entire purpose is de-risking the release of a specific feature; once the rollout completes and is proven stable, the flag is deleted. This is the flag type from Parts 1-2.

**Ops flags (kill switches)** — long-lived, but highly dynamic — meant to be flipped instantly, at any moment, by an on-call engineer responding to an incident. Unlike release flags, an ops flag isn't scaffolding around a specific launch; it's a permanent safety lever that should exist for as long as the feature it guards exists. You don't delete a kill switch when the feature stabilizes — the whole point is that it's still there a year later if you ever need it.

**Permission flags (entitlements)** — long-lived and relatively static per-customer (a given account's entitlement doesn't change minute to minute, though it changes when their plan changes). These are the entitlements from Part 3, viewed through the taxonomy lens: permanent, business-rule-driven, evaluated per-customer rather than per-rollout.

**Experiment flags** — short-lived and dynamic in a very specific way: not "an engineer changes it," but "a randomization algorithm assigns each user to a bucket, and that assignment is sticky until the experiment concludes." Once the experiment ends, the flag is short-lived by design — it resolves and disappears, just like a release flag, but for a different underlying reason (a measurement question got answered, versus a rollout getting completed).

Plotting these on the two axes gives you a genuinely useful classification tool, because it tells you two separate things you need to know about any new toggle before you build it: **how long should this live** (which determines whether it needs an expiry date and an owner assigned to delete it — see Part 9) and **how should its value actually be set** (a human via a rollout dashboard, an on-call engineer via emergency toggle, a billing system via subscription sync, or a randomization service via a bucketing algorithm). Getting either axis wrong at creation time is exactly how you end up with the Part 3 lookalike confusion later — a release flag that nobody ever intended to be permanent, but that was never given an expiry, drifts into behaving like an accidental, undocumented entitlement.

The taxonomy also tells you where flag debt (Part 9) can and can't occur. Flag debt is specifically a hazard for the short-lived types — release and experiment flags — because those are the ones created with an explicit end state in mind that requires someone to notice and act. Ops and permission flags are *supposed* to live forever; leaving those in place isn't debt, it's the design working correctly. If you ever find yourself auditing "old flags" and flagging an ops kill switch as stale because it's been around for two years, you've mis-applied the taxonomy — check the type before you judge the age.

### Worked example

A team is planning four toggles for a new payments feature launch, and mapping each onto the taxonomy makes the right infrastructure and process obvious for each:

- `new-payment-flow-rollout` — a **release flag**. Percentage-based, ramping over two weeks, owned by the shipping engineer, with an expiry date set for "two weeks after 100%." When the taxonomy label is "release," the checklist that applies is Part 9's discipline: owner, expiry, deletion plan.
- `payments-emergency-disable` — an **ops flag**. Boolean, defaults to "payments enabled," flippable instantly by whoever's on-call, with no expiry at all — it's meant to exist as long as the payments feature does, full stop. Labeling it "ops" tells you not to put it in a stale-flag report.
- `international-payments-enabled` — a **permission flag**. Its value comes from whether the customer's plan includes international payments, synced from the billing system, never manually flipped by an engineer. Labeling it "permission" tells you it belongs in the billing service's data model, not the flag dashboard's percentage-rollout UI.
- `payment-button-copy-test` — an **experiment flag**. Randomly assigns each user to one of two button copy variants, sticky per user, with exposure logging, concluding when the experiment hits statistical significance or a pre-set deadline. Labeling it "experiment" tells you it needs the machinery from Part 8 (random assignment, exposure log), not just a percentage.

Four toggles, same underlying flag-service SDK possibly, four completely different lifecycles — and the taxonomy is what makes each one's correct handling obvious at a glance instead of something you have to rediscover by reading a wall of context every time.

### Self-quiz

1. What are the two axes the flag taxonomy is built on, and why do you need both (rather than just "how long does it live") to fully classify a toggle?
2. Why is a kill switch that's been in the codebase for two years not automatically "flag debt," while a release flag that's been at 100% for two months plausibly is?
3. A team builds a new toggle and can't decide whether it's a release flag or a permission flag. What question from the taxonomy (or from Part 3) resolves the ambiguity?

<details><summary>Answers</summary>

1. Longevity (how long the toggle is meant to exist) and dynamism (how it's evaluated/changed — statically set, per-incident flip, per-customer sync, or per-request randomization). You need both because two toggles can have the same lifespan but be set by completely different mechanisms (e.g., a release flag and an experiment flag are both short-lived, but one is set by a human dashboard and the other by a randomization algorithm) — longevity alone doesn't tell you who or what controls the value.
2. Flag debt specifically applies to toggles created with an end state in mind — release and experiment flags — where someone was supposed to notice completion and remove the toggle. A kill switch is designed to be permanent; its continued existence after two years isn't a broken promise, it's the intended design. Debt is about broken promises to remove something, not about age.
3. The Part 3 question: "who decided this value, and why?" If a human on the rollout team set it to manage launch risk, it's a release flag (short-lived, will be deleted). If the billing/subscription system drives its value based on what the customer purchased, it's a permission flag/entitlement (permanent, lives in billing, never "cleaned up").

</details>

---

## Part 5 — Targeting & Segments

**Handle:** A flag is not on or off — it is a function of who is asking.

### The mechanism

Everything so far has treated a flag as returning a single global boolean — on for everyone, or off for everyone. Real flags almost never work that way. A flag's value is actually a *function* of an evaluation context — a bundle of attributes describing who or what is asking — and that function can return different answers for different contexts even at the exact same moment in time.

The evaluation context typically includes things like: a user ID, an account/organization ID, a plan or tier, a region or country, a device type or OS version, an employee/internal-user flag, a signup date or cohort, or any other attribute your system tracks. When code calls `isEnabled("new-checkout-flow", context)`, the flag service doesn't look up one global boolean — it evaluates a set of *targeting rules* against that specific context and returns whatever the matching rule says.

Targeting rules are typically evaluated in order, each one a condition plus an outcome, with a default (a "fallthrough") if nothing matches. Something like:

```
Rule 1: if user.isInternal == true → true
Rule 2: if user.plan == "enterprise" AND user.region == "EU" → true
Rule 3: if user.id in [allowlist of beta testers] → true
Default: false
```

This is a meaningfully more powerful primitive than a simple boolean, and it's what makes flags useful for things well beyond "ship this feature to everyone at once." A few patterns this unlocks:

**Dogfooding / internal-first rollout.** Target internal employees first, regardless of any percentage rollout, so the team using the feature in production before any customer does is your own.

**Allow lists and beta programs.** Explicitly list specific user or account IDs who should see a feature ahead of everyone else — useful for design partners, beta testers, or high-touch accounts where you want a controlled, named group rather than a random percentage.

**Plan/tier-based gating.** This is where targeting rules and entitlements (Part 7) visually overlap in code — a rule like "if plan == pro → true" *looks* exactly like a percentage rollout rule, but if the underlying reason is "this is what Pro customers paid for," it's governed as an entitlement (permanent, billing-owned), not as flag-cleanup-eligible scaffolding. The mechanism (targeting rules) is shared; the governance (Part 3's question of who decided and why) is not.

**Region/compliance gating.** Some features need to be off in certain jurisdictions for legal or regulatory reasons — targeting by region attribute handles this cleanly, and unlike a rollout percentage, this rule is typically meant to be permanent as long as the regulation exists.

**Kill by segment.** If a rollout reveals a problem specific to one segment (say, one browser or one region), targeting lets you exclude just that segment rather than killing the whole rollout — precision that a single global percentage can't give you.

The key mental shift this rung asks for: stop thinking "is the flag on," and start thinking "what does this context evaluate to." The same flag key, evaluated for two different users at the same instant, can legitimately return two different answers, and that's not a bug or inconsistency — it's the entire point of targeting.

### Worked example

A team is rolling out a redesigned search experience and wants three things simultaneously: their own team should see it immediately regardless of anything else, EU users should not see it yet because a compliance review is still pending, and everyone else should see it via a slow percentage ramp. One flag, three targeting rules, evaluated top to bottom:

```
Rule 1: if user.isInternal == true → true
Rule 2: if user.region == "EU" → false
Rule 3: if bucket(user.id, "new-search") < rolloutPercentage → true
Default: false
```

An internal employee in the EU still gets `true` (Rule 1 fires first and wins — order matters). A non-internal EU customer gets `false` regardless of the rollout percentage (Rule 2 catches them before Rule 3 is even evaluated). A non-internal, non-EU customer's outcome depends on their bucket versus the current rollout percentage, same as an ordinary progressive rollout. This is a single flag doing three different jobs at once, entirely through targeting rules and evaluation order — no separate flags needed, and no code changes required to adjust any of the three groups independently.

### Self-quiz

1. Why is "is this flag on?" the wrong question to ask about a flag that has targeting rules, and what's the better question?
2. In a targeting-rule list evaluated top to bottom, why does rule *order* matter, and what could go wrong if two overlapping rules were accidentally placed in the wrong order?
3. A rule reads `if plan == "pro" → true`. Why can't you tell from the rule itself whether this is an entitlement or a flag doing plan-based beta targeting?

<details><summary>Answers</summary>

1. Because the flag's value isn't a single global fact — it's a function of the evaluation context, and different contexts (users, accounts, regions) can legitimately get different answers at the same instant. The better question is "what does this specific context evaluate to, and which rule produced that answer?"
2. Rules are typically evaluated in order and the first match wins (or at least, order can change which rule "catches" a given context first). If a broad exclusion rule (e.g., "EU users → false") were placed *after* a percentage-rollout rule that would have matched some EU users, those users would incorrectly get `true` before the exclusion rule ever got a chance to apply — order determines precedence, not just presence.
3. Because the rule only encodes the targeting *mechanism* (match on plan attribute), not the *governance* — who decided this value and why (Part 3's question). The same-looking rule can back either a permanent, billing-driven entitlement or a temporary, engineering-driven beta-targeting flag; you have to know the intent and ownership behind it, which isn't visible in the rule's syntax.

</details>

---

## Part 6 — Rollout & Kill Switch

**Handle:** Turn it up slowly; turn it off instantly.

### The mechanism

You don't turn a firehose on by cracking the valve all the way — you open it a little, watch the pressure, open it more. A progressive rollout applies that logic to a flag: instead of jumping straight from 0% to 100% for every user, you ramp the percentage of traffic exposed to the new behavior in steps — 1%, then 5%, then 25%, then 100% — pausing at each step to watch for damage. A kill switch is the opposite motion: an emergency shutoff that doesn't ramp down gracefully, it goes to zero, instantly, for everyone, because something is actively hurting users and every second it stays on makes it worse.

Both are the same underlying mechanism — a flag evaluated at runtime — pointed at two different problems. Rollout answers "how do I find out if this is safe before everyone is exposed?" Kill switch answers "how do I stop the bleeding the instant I know it isn't?" You need both, and treating them as the same control is a real design mistake, because a rollout-percentage field and a kill switch demand different UIs and different urgency, and conflating them leaves nobody able to act fast enough during an incident.

**How rollout bucketing actually works.** Every evaluation context (usually a user ID) gets deterministically hashed into a bucket from 0-99. The flag carries a rollout percentage — say 10. If your bucket number is less than 10, you're in; otherwise you're out. Two properties make this a genuine *rollout* rather than just "a flag with a number attached":

1. **Consistent (stable) bucketing.** Going from 10% to 25% must keep everyone already in the 10% cohort still in — you're *adding* new users to the exposed group, not re-sampling a fresh random 25% each time. Most systems achieve this with a stable hash of `(flag key + user ID)` mapped to a fixed bucket space, so the same input always produces the same bucket. Get this wrong and going from 10% to 20% can *remove* some users who were previously exposed while adding others — nobody has a consistent experience, and any data you collected during the ramp is contaminated.
2. **A gate between steps.** Someone — a human or an automated alerting threshold — has to actively decide it's safe to advance from 10% to 25%. Without that gate, you've built a slow, deploy-shaped rollout that moves on a timer instead of a `git push`, which isn't actually a safety mechanism at all — the value of a rollout is the checkpoint, not the percentage math.

**How a kill switch actually works.** Architecturally it's simpler than a rollout — usually just a boolean, evaluated on a hot path (code executed on nearly every request). The entire design challenge is one property: **turning it off has to work even when the rest of the system is degraded.** If flipping the switch requires the flag service (or the very service that's on fire) to be healthy, it's not a kill switch, it's a hope. This drives several concrete practices: teams cache flag state locally (in-process or in a fast local store) with a short poll or streaming update, specifically so a kill switch flip propagates in seconds without every request needing a live round-trip to a possibly-unhealthy flag service. And every flag needs an explicit **fail-safe default** — what happens if the flag service is unreachable entirely? For a risky, unproven feature, fail closed (default off) is usually right. For something the business now depends on, fail open (default on) is right instead — this has to be a deliberate per-flag decision, never an accident of whatever the SDK ships with by default.

A single flag often carries both a rollout percentage *and* functions as its own kill switch (set percentage to 0 to disable everything). What matters operationally is that the person on-call during an incident has a control that's one click, well-labeled, and doesn't require doing bucket math under pressure — if your incident playbook says "find the flag, edit the percentage field, save," that's slower and more error-prone at 3am than a single, dedicated, obviously-labeled kill toggle.

### Worked example

A team rolls out a new checkout flow. They write a kill condition in advance — "error rate on checkout exceeds 2%, or p95 latency doubles" — a specific, numeric trigger, decided before anyone's staring at a dashboard mid-incident. They confirm the flag fails safe by literally blocking network access to the flag service in a test environment and verifying the app falls back to the old checkout, not a crash. They start the rollout at 1%, bucketed by user ID (so a session doesn't flip between old and new checkout mid-visit), and hold for a soak period — long enough to catch a slow-surfacing problem like a memory leak or a nightly batch job interaction. Seeing no issues, they ramp 1% → 10% → 50% → 100% over several days, re-checking the kill condition at each step. Before the rollout even starts, they've practiced flipping the kill switch in staging and timed it — discovering their cache has a five-minute TTL, meaning "instant" kill switch actually takes up to five minutes to propagate, information they'd much rather have before an incident than during one. At 100%, they don't stop — they log the date and assign an owner and target date for deleting the flag entirely, because 100% is a milestone, not an end state (this hands off directly into Part 9).

### Self-quiz

1. Why must rollout bucketing be stable across percentage increases rather than re-randomized each time the percentage changes?
2. What's the actual difference between "set the rollout percentage to 0%" and "flip a dedicated kill switch," if both technically disable the feature?
3. Why is a kill switch that has never actually been flipped (tested) in anger or in a drill considered unverified, even if the code looks correct on review?

<details><summary>Answers</summary>

1. Because a rollout is meant to grow a cohort's exposure consistently — a user in the 10% group should stay in when it becomes 25%, not get shuffled out. Re-randomizing breaks both the user experience (flicker across steps, a user sees old-then-new-then-old) and the validity of any metrics collected during the ramp, since the exposed population isn't actually growing, it's churning.
2. A kill switch is meant to be a dedicated, obviously-labeled, fast, and independently-resilient control designed specifically for incident response — tested and simple to operate under pressure. A rollout percentage field can technically reach zero too, but relying on it as your incident tool means the on-call playbook depends on someone correctly editing a percentage field at 3am, which is slower and more error-prone than a single-purpose toggle.
3. Because propagation delay lives in places code review can't see — cache TTLs, CDN edge caching, client-bundle staleness, SDK polling intervals. A switch that looks instantaneous in source can still take minutes to actually take effect in production, and the only way to know your real kill-switch latency is to flip it and time it.

</details>

---

## Part 7 — Entitlements & Packaging

**Handle:** Entitlements answer "what did they pay for?" — and that answer lives with billing, not inside a toggle.

### The mechanism

An entitlement is the permanent answer to "is this specific customer allowed to use this specific capability, given what they've paid for." Unlike a flag, an entitlement isn't scaffolding around a temporary rollout — it's a direct expression of the product's pricing model in running code, and it's meant to exist for exactly as long as that pricing model does, which in practice means indefinitely, or at least until the tier itself is discontinued.

Two structurally different flavors of entitlement show up constantly, and conflating them causes real bugs:

**Boolean entitlements** — does this customer have access to this feature at all? "SSO login" either is or isn't available to a given account, based on plan. This is a straightforward on/off check, similar in shape to a flag but permanent and billing-driven rather than temporary and engineering-driven.

**Metered entitlements (quotas and limits)** — not "can they use it" but "how much can they use before something changes." "1,000 API calls per month on the Starter plan, 50,000 on Pro." This isn't a boolean at all — it requires tracking usage against a limit, resetting on a billing cycle, and deciding what happens at the limit (hard block, soft warning, overage billing). Metered entitlements are a genuinely different engineering problem from boolean ones: you need a usage counter, a reset schedule tied to the billing cycle, and a defined behavior at threshold, none of which a simple flag-service boolean gives you out of the box.

**Where entitlement state actually lives.** This is the crux of the rung, and it's the thing that most directly prevents the Part 3 disaster (a paid feature accidentally becoming free via a flag-cleanup sweep). Entitlement truth belongs in the billing or plan/subscription system — the system that already knows what the customer bought, what plan they're on, and when that changes. It should *not* live as a manually-set value in a general-purpose flag tool where any engineer with dashboard access could flip it, and where automated "stale flag" tooling might sweep it up as debt.

That said, the application still needs to check entitlements fast, on the hot path, without a network round-trip to the billing service on every single request. The standard pattern is: billing/plan data is the *source of truth*, and it's synced or cached down into something the application can check quickly — a cached entitlement record attached to the user's session, a fast local cache refreshed on a short interval, or even the same flag-service infrastructure used for targeting rules (recall Part 3's nuance: shared infrastructure, different governance). What must never happen is an engineer manually flipping that cached value to unblock a demo or a support request — that's the wrong actor deciding a value that's supposed to flow exclusively from the plan record. If an entitlement needs to change, the correct lever is changing the customer's plan or granting an explicit, audited override in the billing system, not editing a boolean in a flag dashboard.

**Sync and staleness.** Because entitlement state is cached/synced rather than checked live every time, there's a real question of how fast a plan change propagates. A customer who upgrades from Starter to Pro expects their new limits to apply promptly, not after an unpredictable cache TTL. This is a genuine design decision — push-based sync (billing system notifies the cache immediately on plan change) versus poll-based sync (cache refreshes on an interval) — with the same fail-open/fail-closed tradeoff as Part 6's kill switches: if the entitlement cache is stale or unreachable, does the customer get more access than they're entitled to (fail open, generous, occasionally gives away something they didn't pay for) or less (fail closed, occasionally blocks something they did pay for and generates a support ticket)? There's no universally correct answer — it depends on which failure mode is more costly for a given feature.

### Worked example

A SaaS product has a Starter plan (1,000 API calls/month, no SSO) and a Pro plan (50,000 API calls/month, SSO included). The engineering team implements this as two entitlements: `api_call_limit` (metered, an integer synced from the plan record) and `sso_enabled` (boolean, synced from the plan record). Both are cached in a fast per-account cache, refreshed via a webhook from the billing system the instant a plan changes, with a fallback poll every five minutes in case the webhook is missed. A support engineer wants to manually enable SSO for a Starter customer running a pilot — the correct path is *not* flipping `sso_enabled` in a flag dashboard (which would be invisible to billing, wouldn't survive a re-sync, and would show up as unexplained state to the next person who looks); the correct path is either a documented, audited plan override in the billing system itself, or a genuinely temporary trial flag layered *on top of* — and clearly distinguished from — the permanent entitlement. Six months later, when someone runs a flag-cleanup audit (Part 9), `sso_enabled` and `api_call_limit` don't even appear in the flag service's stale-flag report, because they were never in the flag service's governance scope to begin with — they live in, and are owned by, billing.

### Self-quiz

1. What's the structural difference between a boolean entitlement and a metered entitlement, and why does a metered one need more machinery than a simple flag check?
2. Why shouldn't entitlement state be manually edited by an engineer, even to solve a legitimate, urgent problem like unblocking a demo?
3. What's the fail-open/fail-closed tradeoff for an entitlement cache, and why doesn't it have one universally correct answer?

<details><summary>Answers</summary>

1. A boolean entitlement is a simple on/off check ("does this account have SSO"). A metered entitlement requires tracking cumulative usage against a limit, resetting that usage on a billing-cycle schedule, and defining behavior at the threshold (block, warn, overage bill) — it needs a stateful counter and reset logic, not just a static lookup.
2. Because the entitlement's value is supposed to flow exclusively from the billing/plan system — that's the whole point of keeping it there instead of in a flag tool. An engineer manually flipping it creates state that's invisible to billing, won't survive the next sync, and leaves no audit trail explaining why that customer has access they didn't pay for — exactly the "wrong actor deciding a value that should be decided elsewhere" problem from Part 3.
3. Fail open means if the entitlement cache/sync is unreachable, default to granting access (risk: giving away something the customer didn't pay for); fail closed means default to denying access (risk: blocking something they did pay for, generating support tickets). Which is worse depends on the specific feature's cost of over-granting versus cost of wrongly blocking a paying customer — there's no single right default across all entitlements.

</details>

---

## Part 8 — Experiments & Measurement

**Handle:** It is only an experiment if you are measuring the difference.

### The mechanism

An experiment looks, in code, exactly like a percentage rollout — some users get variant A, some get variant B, decided by a flag-shaped check. The difference is entirely in what surrounds that check. A rollout's goal is operational safety: expose the feature gradually and watch for breakage. An experiment's goal is a defensible answer to a measurement question: does variant B actually perform better than variant A on some metric that matters? Achieving that requires machinery a plain rollout doesn't need, and skipping any piece of it produces a number that looks like a result but isn't trustworthy.

**Random assignment.** Which variant a user gets must be determined by an unbiased randomization process, not by anything correlated with the outcome you're measuring. If you assign variant B to users who signed up more recently, and newer users convert differently than old ones for reasons that have nothing to do with variant B, your "effect" is actually a signup-cohort effect wearing a costume. True randomization (typically a stable hash of user ID plus experiment key, same mechanism as rollout bucketing) is what lets you attribute any observed difference to the variant itself rather than to some other property correlated with who got which bucket.

**Sticky assignment.** Once a user is assigned to a variant, they need to stay in it for the duration of the experiment. If someone sees variant A on Monday and variant B on Wednesday, you can't cleanly attribute any of their behavior to either variant — their experience is contaminated, and so is your data. This is the same underlying stable-bucketing requirement from Part 6's rollout mechanics, but here it's not just a UX nicety, it's a hard requirement for the statistics to mean anything at all.

**Exposure logging.** A record of exactly which users were actually *shown* which variant — not just who was nominally assigned to a bucket, but who actually hit the code path and experienced it. This distinction matters enormously: a user "in" the 50% treatment bucket who never visited the checkout page during the experiment window contributes nothing to a checkout-conversion metric, and counting them as if they did (or didn't) skews the result. Exposure logging is what lets you correctly attribute outcomes to variants instead of guessing.

**Primary vs. guardrail metrics.** The primary metric is the one thing you're actually trying to move — say, checkout conversion rate. Guardrail metrics are things you're watching to make sure you're not accidentally breaking something else while you optimize the primary — page load time, error rate, refund rate. A variant that improves the primary metric while quietly degrading a guardrail metric (faster checkout, but more chargebacks) is not a clean win, and you need to have decided which guardrails matter *before* you look at results, or you'll rationalize away inconvenient ones after the fact.

**Statistical significance and sample ratio mismatch.** A difference between variants needs to clear a statistical bar before you treat it as real rather than noise — with small sample sizes or short observation windows, random fluctuation alone can produce what looks like a meaningful lift. A related, commonly-missed check is sample ratio mismatch: if you intended a 50/50 split but your actual observed split is, say, 54/46, something is wrong with your randomization or logging pipeline, and any result from that experiment should be treated as suspect until you find out what — a skewed ratio is often a symptom of a bug that also biases the metric you're trying to measure.

**The experiment platform.** Because of all the above, experiments typically live on dedicated experiment-platform infrastructure — which may reuse the same underlying flag-service SDK for the assignment mechanic, but adds the exposure logging, the stats engine, the guardrail monitoring, and the sample-ratio checks that a plain flag tool doesn't provide. This echoes Part 3's infrastructure-vs-governance point directly: the *plumbing* can be shared with flags, but the *governance and rigor* cannot be skipped just because "it's basically already a flag."

### Worked example

A team wants to know if a redesigned checkout button color increases conversion. Done properly: users are randomly and stably assigned to control (existing color) or treatment (new color) via a hash of user ID plus experiment key — the same user always gets the same variant for the experiment's duration. Every time a user actually reaches the checkout page, an exposure event is logged with their assigned variant. The primary metric is defined in advance as "checkout completion rate among exposed users." Guardrail metrics — page load time and cart abandonment rate — are also defined in advance. After two weeks, they check the actual split of exposed users (49.6% / 50.4% — close enough, no sample ratio mismatch), confirm the primary metric shows a statistically significant lift for treatment, confirm neither guardrail metric moved for the worse, and only then ship the new color unconditionally, deleting the losing variant's code and the experiment flag entirely. Contrast with the flag-pretending-to-be-an-experiment failure mode from Part 3: skip the exposure log and sticky assignment, eyeball a conversion number that moved during the same two weeks, and you have a number that might be the button color, might be a weekend effect, might be nothing at all — and no way to tell which.

### Self-quiz

1. What's the difference between a user "assigned" to a variant and a user "exposed" to a variant, and why does that distinction matter for measuring an outcome like checkout conversion?
2. Why do you need guardrail metrics defined *before* you look at experiment results, rather than deciding what to check after seeing the primary metric move?
3. What does a sample ratio mismatch (e.g., an intended 50/50 split coming out 54/46) suggest, and why should it make you distrust the experiment's headline result?

<details><summary>Answers</summary>

1. "Assigned" means the randomization algorithm put a user in a bucket, regardless of whether they ever interacted with the feature. "Exposed" means they actually hit the code path and experienced the variant. A user assigned to treatment who never visited checkout contributes nothing meaningful to a checkout-conversion metric — counting assignment instead of exposure would dilute or bias the measured effect with people who never had a chance to be affected by it.
2. Because deciding what to check *after* seeing which metrics moved invites rationalizing away inconvenient results ("that guardrail dip doesn't really matter") or cherry-picking a metric that happened to look good. Pre-registering guardrails forces an honest, pre-committed definition of what counts as an unacceptable side effect, before the data can bias that judgment.
3. It suggests something is broken in the randomization or logging pipeline — a bug causing certain users to be more/less likely to end up in one bucket than intended, or a logging gap undercounting one side. Since that same underlying bug could easily be correlated with (or itself causing) whatever difference you're seeing in the primary metric, a mismatched ratio is a signal that the whole result may be an artifact of the bug rather than a genuine effect of the variant.

</details>

---

## Part 9 — Flag Debt & Cleanup

**Handle:** Every short-lived flag is a promise to delete it; a stale flag is that promise, broken and wired into prod.

### The mechanism

A flag is a promise with two halves. The first half — "I can turn this off safely if something goes wrong" — is the half everyone remembers, because it's the entire reason you reached for a flag instead of just shipping the code directly. The second half — "and once I'm confident, I will remove the flag and the dead code path it disables" — gets forgotten constantly, because nothing forces it. No error, no page, no test failure signals that a flag has outlived its purpose. It just sits there, fully rolled out to 100%, quietly making the codebase harder to read and the next engineer's mental model of "what actually runs" subtly wrong.

This is flag debt, and it behaves exactly like financial debt with interest: it doesn't crash anything today, but it compounds. Recall from Part 4's taxonomy that debt is specifically a hazard for the *short-lived* flag types — release and experiment flags, the ones created with an explicit end state in mind. Ops flags (kill switches) and permission flags (entitlements) are supposed to live forever; leaving those in place is the design working correctly, not debt.

Three things make a stale flag actively worse than harmless clutter, not just annoying clutter:

**It's a dead branch, and dead branches lie.** Once a release flag is at 100% for every segment, the `else` branch never executes — but it still *reads* like a live decision to anyone encountering it fresh. They'll reasonably assume both paths matter, spend time reasoning about the dead one, maybe even "fix a bug" in code that never runs. Every stale flag is a small, permanent tax on comprehension for everyone who reads that file after you.

**It's false safety.** The entire pitch for the flag was "we can turn this off instantly if needed." That's only true if the old code path still *works*. Old paths rot — the schema underneath drifts, a dependency it called gets refactored out from under it, a downstream service stops supporting the old request shape. Nobody tests the `else` of a flag that's been at 100% for six months, because it doesn't run — so the safety net silently develops holes, and you discover this the one day you actually need it, mid-incident, when flipping back makes things *worse* than what you were trying to escape.

**It multiplies combinatorially.** Two live flags means four possible code states. Ten live flags — a completely normal number for a mid-sized service after a year or two — means 1,024 theoretical states, almost none of which anyone has ever actually tested. Nobody decided to accept that risk explicitly; it accumulated one "we'll clean it up later" at a time.

The root cause is structural: creating a flag has a clear trigger (someone wants to ship safely), and removing one has no trigger at all. Nothing breaks when you skip cleanup, so cleanup competes against every task with an actual deadline, and it loses, every time, unless something manufactures urgency.

**The discipline that fixes this** has four parts:

1. **At creation, every short-lived flag gets three required fields**, not just a name and description: an **owner** (a specific person or small accountable team, never an abstraction like "the platform team"), an **expiry** date (set by asking "when will I know this rollout succeeded or failed," not "whenever"), and a **type** (release or experiment, so tooling can distinguish it from permanent ops/permission flags that should be exempt from expiry nagging).
2. **When expiry arrives, someone gets nagged automatically** — a bot, a dashboard, a CI check that fails a build on overdue flags. Manual audits happen roughly never, because they're nobody's actual job description; an automated nag converts a large deferred cost into a small recurring one.
3. **At expiry, resolve to one of three states.** Fully shipped: delete the flag *and* the dead old branch, keep the new behavior unconditional. Killed: delete the flag *and* the dead new branch, keep the old behavior — this direction gets skipped more often, because teams are happy to clean up a win and less happy to formally admit a loss, but a permanently-off flag is exactly as much dead-branch risk as a permanently-on one. Still deciding: extend the expiry explicitly, with a stated reason — a deadline someone consciously chose to move is different from one that silently lapsed unnoticed.
4. **Removal is a real code change, reviewed like one** — delete the flag definition from the flag service, delete the losing conditional branch, inline the winning branch so no condition remains, and delete tests that existed solely to cover the now-dead branch, while keeping tests for the surviving branch.

### Worked example

A team is doing a flag-inventory audit ahead of a cleanup sprint. Among their active flags: `payments-emergency-disable` (ops, no expiry — correctly exempt, this is working as intended); `sso-enabled` (should not even be in this flag service — it's a permission/entitlement, flagged as a "wrong home" finding tying back to Part 7); `new-checkout-flow` (release, at 100% for every segment for four months, no incidents — Verdict: remove, delete the flag and the dead old-checkout branch, keep new checkout as the only path); `legacy-search-v1-fallback` (release, was rolled back to 0% eight months ago after the new search caused latency problems — Verdict: remove, but in the *other* direction, delete the flag and the dead *new*-search branch, keep the old search as the only path — this is the "killed" case that teams more often skip); and `pricing-page-layout-experiment` (experiment, concluded three months ago with variant B winning, but the flag is still sitting at 100% instead of being hard-coded — Verdict: this is exactly the Part 3 "mistaking an experiment for a flag" failure mode; resolve it by hard-coding variant B and deleting the flag entirely, closing the loop that was left open). For each "remove" verdict, the audit spells out precisely which branch survives and which gets deleted — because "the flag service shows removed" and "the dead conditional is actually gone from the code" are two different tasks, and conflating them is exactly how a flag gets archived in the dashboard while a stale `if` keeps rotting in the source forever.

### Self-quiz

1. Why is a release flag stuck at 100% for six months actively risky, rather than merely "unnecessary clutter"?
2. What are the three required fields for a short-lived flag at creation time, and specifically why does the expiry field matter more than it might seem?
3. Why doesn't "flag debt" apply the same way to ops flags and permission flags as it does to release and experiment flags?

<details><summary>Answers</summary>

1. Because the dead `else` branch (the old code path) is still present but never runs, so it silently rots — schemas drift underneath it, dependencies it calls get refactored away, and nobody notices because nothing exercises it. The flag's whole value proposition was "I can flip this back safely," and that promise quietly stops being true without anyone knowing, until the day it's actually needed mid-incident and it fails.
2. Owner, expiry, and type. Expiry matters specifically because removing a flag has no natural trigger — nothing breaks if you skip it — so without an explicit date, cleanup permanently loses to every task that does have a deadline. The date is what turns cleanup from an indefinitely deferrable wish into scheduled, trackable work.
3. Because ops and permission flags are *designed* to be permanent — an ops flag should always exist as an emergency lever, and a permission flag/entitlement exists as long as the underlying business rule does. Flag debt is specifically about toggles created with an explicit end state (release, experiment) that never reached that end state. Leaving a kill switch in place isn't a broken promise; leaving a release flag at 100% for a year with its dead branch still in the code is.

</details>

---

## Part 10 — System Architecture

**Handle:** Right concern, right home — flag service, billing, experiment tool — never one blob of `if`.

### The mechanism

This final rung is the architect's-eye view that ties every previous rung together into a single design principle: **the three kinds of toggle (Part 3) should live in three separate systems of record, even when they share underlying evaluation infrastructure.** Getting this placement right is what actually prevents most of the failure modes covered earlier — the accidental-entitlement-deletion, the flag-pretending-to-be-an-experiment, the ops-flag-mistaken-for-flag-debt — because each of those failures is, at root, a governance boundary that wasn't enforced by where the toggle actually lived.

**Flag service** — owns release and ops toggles. This is where percentage rollouts, targeting rules for beta/internal-first exposure, and kill switches belong. Editable by engineering, subject to the owner/expiry/type discipline from Part 9, and the natural home for "stale flag" auditing tools, because staleness is a meaningful concept *here* — it isn't for the other two systems.

**Billing / entitlements service** — owns permission toggles. This is where "what did the customer pay for" lives, driven by the plan/subscription record, synced or cached down to the application rather than manually edited. It should be structurally excluded from flag-service stale-flag sweeps — not just "hopefully nobody deletes it," but ideally impossible for the flag-cleanup tooling to even see it, because it's a different system entirely.

**Experiment platform** — owns experiment toggles, with the exposure logging, randomization guarantees, and statistics machinery from Part 8 layered on top of assignment. Distinct from the flag service specifically because "stale" means something different here too — an experiment isn't overdue because it's old, it's overdue because it concluded and nobody closed the loop by hard-coding the winner.

**Why shared infrastructure is fine, and where the line actually is.** All three systems can — and often should, for practical engineering reasons — sit on top of the same underlying evaluation SDK and targeting-rule mechanism. There's no need to build three separate boolean-evaluation engines from scratch. The architectural discipline isn't "use different tools for different toggle kinds," it's "use different *systems of record and ownership* for different toggle kinds, regardless of which tool implements the underlying check." A targeting rule that reads `if plan == "pro"` can be technically implemented in the flag service's UI while its *governing truth* is billing's subscription table — as long as the flag service treats that rule as billing-owned (excluded from cleanup sweeps, not manually editable by an on-call engineer) rather than as an ordinary flag.

**Build vs. buy.** Most teams don't build a flag service, billing system, and experiment platform from scratch — they adopt vendor tools (LaunchDarkly, Unleash, Flagsmith, Statsig, Optimizely, or a homegrown internal table for the simplest cases) for one or more of the three. The architectural question doesn't go away when you buy rather than build; it just moves to configuration: does your vendor tool support tagging toggles by type and owner? Can you configure your "stale flag" report to exclude entitlement-governed rules? Is your experiment platform's assignment mechanic actually integrated with (or duplicative of) your flag service's targeting rules? A vendor tool that conflates these concerns in its UI doesn't remove the governance problem — it just means you have to enforce the boundary through naming convention and process discipline instead of tooling, which is strictly harder to sustain.

**Governance and audit.** Beyond the technical placement, someone needs to own the *policy* — who can create a flag of each type, who approves an entitlement change outside the normal billing sync path, who signs off on an experiment's pre-registered metrics before it launches. This is organizational, not technical, but it's what actually prevents the technical boundaries from eroding over time as new engineers join who don't have the Part 3 distinction internalized yet.

**Safe defaults when the flag service is down.** This closes the loop with Part 6's fail-open/fail-closed discussion, generalized: every toggle, in every one of the three systems, needs an explicit, deliberately-chosen answer to "what happens when my source of truth is unreachable." For flags, that's usually fail-closed for risky features. For entitlements, it's a genuine business tradeoff between over-granting and wrongly blocking a paying customer. For experiments, an unreachable assignment service should almost always fail to a safe, single default variant (not a random guess) so at minimum the application keeps working, even though the experiment's data for that window is compromised. None of these defaults should be an accident of what a vendor SDK happens to do out of the box — they're architectural decisions that belong in a design review, not a footnote.

### Worked example

A mid-sized SaaS company is standardizing its toggle architecture after the incident from Part 3's worked example (a paid entitlement got accidentally deleted by a flag-cleanup sweep). The redesign: LaunchDarkly (a vendor flag service) continues to host release and ops flags, tagged by type, with an automated CI check that fails a build if any release-type flag is past its expiry date with no owner acknowledgment. Entitlement checks are moved fully into the billing service's data model — LaunchDarkly is no longer used for any customer-plan-based gating at all, closing off the possibility of an entitlement ever showing up in a flag-cleanup report, because it's structurally not there to find. A new internal experiment service is built specifically because the team realized their "experiments" had been implemented as plain LaunchDarkly percentage rollouts with no exposure logging and no sticky-assignment guarantee beyond LaunchDarkly's default bucketing — the new service wraps the same underlying LaunchDarkly SDK for the assignment mechanic (reusing infrastructure) but adds its own exposure-log table and stats dashboard (adding governance LaunchDarkly never provided). Governance-wise, they write a one-page policy: any toggle whose value should ever be driven by "what the customer paid for" must live in billing, full stop, no exceptions for convenience, and any engineer creating a new release flag must set an owner and expiry in LaunchDarkly's now-mandatory custom fields or the flag creation is blocked by policy. Six months later, a flag audit finds zero mis-homed entitlements and zero stale experiment flags — not because engineers got individually more careful, but because the architecture made the previous failure mode structurally harder to produce.

### Self-quiz

1. Why is "flag service, billing service, and experiment platform can all use the same underlying evaluation SDK" not a contradiction of "these three concerns should live in separate systems of record"?
2. If a team buys a vendor flag tool that doesn't support tagging toggles by type/owner, does the governance problem from Part 3 go away? Why or why not?
3. Give one concrete architectural decision from this rung that, if made correctly up front, would have prevented the Part 3 worked-example incident (an entitlement getting deleted by a flag-cleanup sweep) from being possible at all — not just less likely.

<details><summary>Answers</summary>

1. Because "system of record and ownership" (who decides the value, where the canonical truth lives, who's accountable for its lifecycle) is a governance question, while "which SDK evaluates the boolean at runtime" is an infrastructure question. The same plumbing can correctly serve three different governance regimes as long as each toggle's true owner and lifecycle rules are tracked and enforced independently of which tool renders the check.
2. No — the governance problem doesn't go away, it just loses its cheapest enforcement mechanism (tooling) and has to be enforced entirely through naming convention and manual process discipline instead, which is strictly harder to sustain over time as team membership changes and institutional memory fades.
3. Moving entitlement checks fully out of the flag service and into the billing service's own data model (rather than merely tagging them within the flag service and hoping cleanup tooling respects the tag) makes it structurally impossible for a flag-cleanup sweep to ever encounter the entitlement at all — it's not in that system, so there's nothing there to accidentally delete, regardless of how careful or careless any individual engineer running the sweep happens to be.

</details>

---

## Closing synthesis

If you remember exactly one thing from this entire course, make it the question from Part 3: **"who decided this value, and why?"** Every other rung is either building up to that question (Parts 1-2: what a flag even is, and why decoupling deploy from release makes the question worth asking) or building out the machinery each answer implies (Parts 4-6: how flags specifically work once you know it's a flag; Part 7: how entitlements specifically work once you know it's an entitlement; Part 8: how experiments specifically work once you know it's an experiment) or protecting the distinction over time (Part 9: keeping flags from rotting into accidental permanence; Part 10: making sure the three answers actually live in three different homes so the distinction survives contact with a growing team and a vendor tool that doesn't care about your governance model). A toggle is never just an `if` statement — it's a decision about who owns a piece of behavior and for how long, and the code is the least important part of getting that decision right.
