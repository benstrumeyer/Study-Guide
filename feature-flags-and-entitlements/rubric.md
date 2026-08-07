# Feature Flags & Entitlements — Rate Yourself 1-10

Read each level from the top. Your real level is the **highest one where every descriptor is honestly true of you** without looking it up. It is normal to plateau at 3-4 (the conceptual split) and again at 9 (cleanup discipline) — those are the two rungs where most teams actually get hurt.

---

## Level 1 — What a Flag Is
- You can explain a feature flag as a runtime conditional that changes behavior without a new deploy.
- You can point to the `if (flag) { new } else { old }` shape in code and say which branch is "on."
- You know a flag is read at runtime, not baked in at build time.

## Level 2 — Deploy vs Release
- You can state the difference between deploying code (it is in production, dormant) and releasing a feature (users can see it).
- You can explain "ship it dark, turn it on later" and why that de-risks a launch.
- You understand why flags pair naturally with frequent merges to a shared trunk.

## Level 3 — The Three Lookalikes
- You can distinguish a **flag** (temporary, you intend to delete it), an **entitlement** (permanent, driven by what the customer pays for), and an **experiment** (temporary, measured) — by lifetime and owner, not by syntax.
- You catch yourself (or a teammate) about to encode a pricing rule as a throwaway release flag, and you name why that is wrong.
- You can say who owns each: engineering owns flags, product/billing owns entitlements, data/product owns experiments.

## Level 4 — The Flag Taxonomy
- You can name the four common flag types — release, ops, permission, experiment — and give a real example of each.
- You can place any two of them on the two axes that matter: how **long-lived** it is and how **dynamic** (how often it changes) it is.
- You know that a permission toggle is long-lived while a release toggle is short-lived, and you treat them differently.

## Level 5 — Targeting & Segments
- You can explain that a flag is not just on/off but a function of the evaluation context (user id, plan, region, attributes).
- You can write a targeting rule ("on for internal users and 5% of everyone else") and predict who it hits.
- You understand why the same flag returns different answers for different users in the same request.

## Level 6 — Rollout & Kill Switch
- You can design a progressive/percentage rollout that ramps a feature from 1% to 100% and describe what you watch between steps.
- You can explain a kill switch: an ops flag whose only job is instant, no-deploy shutdown of a misbehaving feature.
- You know why sticky bucketing matters so a user does not flicker between variants on each request.

## Level 7 — Entitlements & Packaging
- You can model a plan/tier as a set of entitlements (features, limits, quotas, metering) and explain why that state lives in the billing/plan system, not the flag tool.
- You can explain the difference between a boolean entitlement ("has feature X") and a metered one ("500 seats", "10k API calls/mo").
- You can describe how an entitlement check reaches the app (synced/cached from billing) without the app querying the payment processor on every request.

## Level 8 — Experiments & Measurement
- You can explain why an A/B test is not just a flag: it requires random assignment, exposure logging, and a metric you compare.
- You can name a guardrail metric and a primary metric for an experiment and say what a "win" would look like.
- You can spot invalid results: sample ratio mismatch, peeking, or shipping the winner but leaving the experiment flag wired in forever.

## Level 9 — Flag Debt & Cleanup
- You can articulate the stale-flag hazard: a flag left in code after its purpose ended is dead branches, false safety, and a landmine for the next reader.
- You treat every short-lived flag as carrying a delete-by date and an owner, and you can describe a cleanup discipline (expiry, dashboards, "definition of done includes removal").
- You can reason about testing with flags — that N flags create 2^N code paths, so you test the combinations that will actually be live, not all of them.

## Level 10 — System Architecture
- You can decide, for any given switch, where it belongs: flag service, billing/entitlement system, or experiment platform — and defend the choice by lifetime, owner, and blast radius.
- You can weigh build vs buy for each concern and describe the governance around it (audit log, change review, who can flip a production flag).
- You can design the whole so the three systems stay separate, degrade safely (sane defaults when the flag service is unreachable), and never collapse into one tangled `if`.
