# L02 — Your First Feature Flag

> **The mechanism is trivial; the discipline is everything**: an `if`-statement checked against a value that lives outside your binary gives you the power to deploy code without releasing behavior — and that power is only useful if you exercise it carefully.

**Tier:** Beginner  ·  **Lesson handle:** Add a hand-written, default-off feature flag to a real codebase that wraps a new code path and reads from config or a flag service, flip it live without redeploying, then delete it cleanly and classify which of the four kinds it was.

---

## Intuition

Picture a light switch wired to a bulb in another room. The electrician has already run the wire through the wall — it is permanent, it is live, it carries current. But the bulb in the other room won't illuminate until someone flips the switch. The switch state lives entirely separate from the wiring. You do not need to tear open the wall and rewire anything to turn the light on. You walk to the panel and flip it.

A feature flag is that switch. Your new code path — the wiring — is compiled into the binary and deployed to every server. But the behavior is dark: it produces no visible effect because the conditional that guards it evaluates to `false`. The switch state (the flag value) lives somewhere outside the binary: a config file, a row in a database, a flag-management service. When you are ready, you flip the switch. No rebuild. No deploy. No restart (in most runtimes). The bulb lights up for whoever you choose, right now.

This analogy does real work. Notice what it implies:

- The wire (code path) is already in the walls. You cannot "take it back" without a deploy. That is fine — the code does nothing while the switch is off.
- The switch panel is not inside the house. A visitor cannot reach it. That is the point: only people with access to the panel (your ops team, your flag service) can flip it.
- If the switch panel catches fire (the flag service goes down), the default position of the switch matters enormously. A switch that defaults to "on" in an emergency turns on every unfinished bulb in the building at once. A switch that defaults to "off" leaves the already-working lights alone. This is fail-safe default, and it is the first discipline of feature flags.

The mechanism — a conditional plus an external value — has existed as long as people have been writing configurable software. What changed over the past decade is the surrounding discipline: naming conventions, explicit flag kinds, mandatory ownership, lifecycle management, and the cultural understanding that a flag is a liability as well as an asset. You will add that discipline in this lesson.

---

## What's actually happening

### The conditional and the external value

Strip a feature flag to its skeleton and you get this shape (language is pseudocode — do not read it as any specific runtime API):

```
if flagClient.isEnabled("new-checkout-flow", defaultValue: false) {
    return newCheckoutFlow(cart)
} else {
    return legacyCheckoutFlow(cart)
}
```

Three things are happening:

1. **A named flag is requested.** The name is a stable identifier that both your code and your config/service agree on. It is a contract — change the name in one place and the flag silently evaluates to its default everywhere else.

2. **The value is read from outside the binary.** This is the realization of the insight from Rung 1: deploy and release are decoupled because the value that controls behavior is not baked into the compiled artifact. The artifact is identical on every server; the behavior diverges because the flag value can be different per environment, per user, or per time.

3. **A default value is supplied inline.** If the flag lookup fails for any reason — the config file is missing, the flag service is unreachable, the flag name was misspelled — the code falls back to this default. Setting it to `false` makes the flag fail closed: the new, unfinished behavior stays hidden. Setting it to `true` makes it fail open: if anything goes wrong, users see the half-built path. Fail closed is almost always the correct choice for new-feature flags.

### Where the value lives

There is a spectrum from simplest to most powerful:

**Plain config file (environment variable, YAML, JSON, .properties).**  
The value is a string or boolean in a file that is read at process startup — or, if you are careful, at runtime on each evaluation. This is appropriate for small teams, single services, and flags that rarely change. The cost: changing the value requires either a restart (if read once at startup) or a file-write and file-watch mechanism (if read continuously). There is no audit trail beyond your version-control history. Targeting is impossible without writing it yourself.

**Database-backed config.**  
The flag value is a row in a table. Your application reads it on each evaluation (with a short in-process cache to avoid a database round-trip on every request). Changes take effect in seconds without a restart. You get a primitive audit trail from database write logs. Targeting is still manual.

**Flag-management service.**  
A dedicated system — running either as a self-hosted service or as a vendor offering — stores flag definitions, evaluates targeting rules, streams updates to your application's in-process SDK, and records every evaluation for audit. Changes take effect in milliseconds. You can target by user, account, geography, or any attribute. You get a history of who changed what and when. The cost is an additional dependency: if the service is unavailable, your SDK falls back to cached values and then to defaults.

A flag definition stored in a service like this is a small record, not a bare boolean:

```json
{
  "key": "checkout.new-flow-enabled",
  "kind": "release-toggle",
  "defaultVariant": false,
  "owner": "checkout-team",
  "createdAt": "2026-01-15",
  "removalTrigger": "100% for 14 days with zero P1s"
}
```

The `defaultVariant` is what your SDK falls back to if the service is unreachable — this is the fail-safe default made concrete as a field on the record, not just a convention in your head.

The important thing at Rung 2 is to understand the conceptual shape, not to pick a vendor or memorize any specific API. Every approach boils down to: named value, read from outside the binary, with a default if the read fails.

### Evaluation: where does the decision happen?

In a client-side evaluation model, your application receives the full flag configuration and makes the `true`/`false` decision itself, locally. This is fast and works offline. It requires that the application can receive the configuration without exposing business logic you want to keep server-side.

In a server-side evaluation model, your application calls a service that returns the already-resolved value for a given context. The flag logic stays on the server. This is preferable when targeting rules involve sensitive business logic or when you want a single authoritative source of truth.

At Rung 2, the distinction matters less than the discipline of reading the flag through a single seam — one place in the code where the flag is checked, not scattered across ten call sites.

### Fail-safe defaults: why default-off is a principle, not a preference

Imagine your new checkout flow has a bug that corrupts cart state. You deployed it last week under a default-off flag, and tonight you plan to roll it out to five percent of users. Before you flip the flag, your flag service goes down for thirty minutes.

If your flag defaults to `false`: every user gets the legacy checkout flow. The service outage is invisible to end users. You fix the flag service, confirm the new flow is ready, and proceed.

If your flag defaults to `true`: every user gets the new checkout flow instantly — the one you have not rolled out yet, the one with the cart bug. You have accidentally launched a broken feature to one hundred percent of your users during a service outage, which is exactly when you are least able to diagnose and respond.

Default-off is not pessimism. It is the acknowledgment that failures happen in the infrastructure around your flag, and that exposing half-built features on a service outage is the nightmare case. The default is your last line of defense. Make it conservative.

### The four flag kinds

Feature flags are not a monolith. There are four distinct kinds, and they differ in lifetime, ownership, and the discipline required around them. Conflating them is one of the most common sources of flag debt.

**Release toggle (also called a feature toggle).**  
Purpose: hide an in-progress or not-yet-ready feature so it can be merged to main and deployed without being visible. Lifetime: short. This flag should not exist for more than a few weeks — ideally no more than a sprint or two. Once the feature is fully rolled out and stable, the flag is removed and the old code path is deleted. Release toggles are the most common kind and the most common source of flag debt when nobody removes them.

**Experiment flag.**  
Purpose: drive an A/B test or a multivariate experiment, assigning users to variants and measuring the effect on a metric. Lifetime: as long as the experiment runs — days to weeks, occasionally months. Once the experiment concludes and a winner is declared, the losing variant's code is removed and the flag is cleaned up. Experiment flags are often managed by a product or data team rather than engineering.

**Ops flag (also called a kill-switch flag).**  
Purpose: give operations the ability to disable a specific behavior at runtime — turn off an expensive feature under load, disable an integration with a third-party service that is misbehaving, throttle a background job. Lifetime: deliberately long or permanent. This flag is not a sign of flag debt; it is intentional. Kill-switches are part of your system's operational runbook. They sit quietly at `true` (the safe default for a kill-switch is often "enabled") until an incident demands a fast flip.

**Permission flag (also called an entitlement flag).**  
Purpose: gate a feature by plan, role, or account. Enterprise customers get a feature; free-tier users do not. Admins see a settings panel; regular users do not. Lifetime: permanent. Permission flags are essentially part of your authorization model and should be treated as such. They are not technical debt — they are product features. But they need ownership and documentation so they do not become invisible, untested conditionals that nobody dares touch.

Knowing the kind of a flag before you write it forces you to think about its lifetime, its owner, and what "done" looks like for it. That thinking is the beginning of flag lifecycle management.

### Flag debt: the branch tax

Every feature flag you add is a branch in your codebase. Two branches means two code paths you must mentally track, test, and keep working simultaneously. A single release toggle is fine. Ten release toggles is ten branches — and if they interact (flag A changes how flag B behaves), the number of distinct states your system can be in grows combinatorially.

Flag debt accumulates when flags are not removed after their purpose is served. The old code path silently rots. Nobody is sure whether it is safe to delete. The flag name shows up in the codebase with no comment, no owner listed, no test coverage for the "off" case. Eventually, the flag is so old and unlabeled that a new engineer is afraid to flip it, let alone delete it.

This is not an abstract problem. Teams that do not manage flag lifecycle end up with permanent flags guarding code that was "temporary" two years ago, and a codebase where the effective behavior of the system is impossible to read from the code alone. Rung 8 covers the full lifecycle machinery — ownership, expiry dates, audits, cleanup pipelines. For now, the lesson is simple: when you add a flag, also add its removal trigger. Name the condition that makes the flag obsolete, and write it down.

---

## The workflow (copy this)

The following eight steps cover the full arc of a release toggle from idea to deletion. Steps 1–5 happen before or during deployment. Steps 6–8 happen after the rollout is complete.

**Step 1: Name the flag.**  
Choose a stable, descriptive name that includes a domain prefix and a brief description of what it enables. Agree on a naming convention with your team and stick to it. A good name: `checkout.new-flow-enabled`. A bad name: `newFeature`, `flag1`, `tempToggle`. The name is a contract — it will appear in your code, your config, your flag service, and your logs. Make it readable by a human who was not involved in writing it.

**Step 2: Classify the kind and set an owner.**  
Before writing any code, decide: is this a release toggle, an experiment, an ops flag, or a permission flag? Assign an owner — the person or team responsible for removing it when it is no longer needed. Write both down. A flag without an owner is a flag that outlives its purpose indefinitely.

**Step 3: Set a removal trigger.**  
For a release toggle: "Remove when the new checkout flow has been at 100% for two weeks with no incidents." For an experiment: "Remove after the experiment concludes and a decision is recorded." Write this down alongside the owner. This transforms the flag from an open-ended liability into a task with a known completion condition.

**Step 4: Wrap the new code path.**  
Introduce the conditional at a single seam — the highest appropriate level in your call stack, ideally where the user's request enters the feature rather than scattered through implementation details. Read the flag once at that seam, store the result in a local variable, and pass it through or use it to dispatch to the appropriate code path. Do not read the same flag in five different files; that scatters your removal work and makes it easy for inconsistencies to creep in.

**Step 5: Set the default to off and deploy.**  
The flag value in your config or flag service is `false` (or whatever your system uses for "disabled"). Deploy the code. Verify that nothing visible has changed. The new code path is live in the binary and completely inert. This is a dark launch: the wiring is in the walls, the bulb is dark.

**Step 6: Flip the flag live.**  
Change the flag value to `true` in your config or flag service. Watch your error rate, latency, and any relevant business metric. Confirm the new behavior appears. Do not flip and walk away — stay present for a meaningful bake time (even five minutes matters for obvious failures).

**Step 7: Confirm and stabilize.**  
Once you are satisfied that the new behavior is correct and the system is healthy, you may widen the rollout or declare it complete. Keep the flag at `true` for a stabilization period — long enough that you have confidence the rollback window has passed. The length of this window depends on how risky the change is and how fast your monitoring catches problems. For a low-risk change with good observability, hours may be enough. For a high-risk change, days or a week.

**Step 8: Remove the flag cleanly.**  
Delete the conditional from the code. Delete the old code path. Remove the flag definition from your config or flag service. Remove any tests that tested the "off" behavior (keep the tests that cover the now-unconditional new behavior). Verify the system still works. Merge. This is the step that prevents flag debt from accumulating. It is also the step most often skipped, which is why flag debt exists.

---

## Produce the artifact

The following is the flag definition checklist and wrapped-conditional template you produce when adding a new feature flag. Fill out the checklist in a comment at the flag's definition site, or in your team's flag registry. Copy the code template and adapt it to your language and flag infrastructure.

```
## Flag Definition Checklist

Flag name:        <domain>.<brief-description>  e.g. checkout.new-flow-enabled
Kind:             [ ] release toggle  [ ] experiment  [ ] ops/kill-switch  [ ] permission
Owner:            <team or person responsible for lifecycle>
Default value:    false   (change only for ops/kill-switch flags where "on" is the safe default)
Created:          <date>
Removal trigger:  <condition that makes this flag obsolete — be specific>
                  e.g. "After new-flow has been at 100% for 14 days with no P1s"
Notes:            <link to ticket, experiment doc, or runbook>
```

```
## Wrapped-Conditional Template (pseudocode — adapt to your language/SDK)

# 1. Read the flag ONCE at the entry seam.
#    Pass a default value that fails closed (false for a new-feature flag).
isNewFlowEnabled = flagClient.getBoolean("checkout.new-flow-enabled", defaultValue: false)

# 2. Use the result to dispatch.
if isNewFlowEnabled:
    result = newCheckoutFlow(cart)
else:
    result = legacyCheckoutFlow(cart)

return result

# Notes:
# - Do NOT inline the flag read inside newCheckoutFlow() or legacyCheckoutFlow().
#   Keep the conditional at the seam so removal means deleting exactly this block.
# - Do NOT re-read the flag multiple times in the same request handling path.
#   Cache the boolean in a local variable for the lifetime of the request.
# - If your flag client is async, resolve the value before entering the dispatch block.
```

When you have completed the workflow, fill in the classification at the bottom of your checklist:

```
## Post-Rollout Record

Flipped to 100%:   <date>
Flag removed:      <date>
Final kind:        <confirm or correct the original classification>
Lessons learned:   <optional — what would you do differently?>
```

---

## Pitfalls

**Pitfall 1: Default-on flag.**  
The tell: you add the flag with `defaultValue: true` because "the feature is ready and we're just being cautious." If your flag service goes down during a high-traffic period, every user in your system sees the new behavior instantly — including any users your testing has not covered. This is fail-open. The nightmare case: the new behavior has a bug that only manifests under production load, and you discover it via a surge in error reports during an incident where your flag service is also degraded, so you cannot easily flip it back.  
Fix: default new-feature flags to `false` unless you have an explicit, documented reason not to. For ops/kill-switch flags where "enabled" is the safe state, `true` may be the correct default — but write that reasoning down explicitly.

**Pitfall 2: Vague or colliding flag names.**  
The tell: your codebase contains flags named `newFeature`, `betaMode`, `useNew`, or `flag_v2`. Two teams independently name their flags `checkout.enabled` and have no idea they are looking at the same key. A flag is renamed in the code but not in the config, so the old config key silently falls back to the default.  
Fix: establish a naming convention before you have more than a handful of flags. A common pattern is `<domain>.<feature>-<state>`, like `payments.new-auth-flow-enabled` or `search.vector-ranking-enabled`. The name should be readable in isolation. Add a prefix that is unique to your team or service if you share a config namespace.

**Pitfall 3: Flag read on a hot path with no caching.**  
The tell: you evaluate the flag inside a loop, inside a tight rendering path, or on every database query — and each evaluation is a synchronous network call to your flag service or database. Under load, your flag reads become a latency bottleneck or a new failure mode.  
Fix: read the flag once at the appropriate seam and cache the boolean for the lifetime of the request (or the appropriate scope). Modern flag SDKs handle this with an in-process cache that is refreshed in the background, so you get sub-millisecond evaluation without network round-trips on each call. If you are hand-rolling flag reads from a config file, read it once at startup or on a short polling interval, not on every request.

**Pitfall 4: Never removing the flag.**  
The tell: the feature shipped six months ago, is running at 100%, has had no incidents, and the flag is still in the codebase. The old code path still compiles and tests still run against it. Nobody is sure if removing the flag would break anything. The flag's creator has moved teams.  
Fix: the removal trigger written down at creation time is your protection against this. Treat flag removal as a required task in the ticket that tracked the feature — not a nice-to-have follow-up. If your team does sprint ceremonies, add a standing agenda item: "What flags can we remove this sprint?" Rung 8 covers automated flag lifecycle tooling for teams with enough flags to need it.

**Pitfall 5: A release toggle that quietly becomes permanent.**  
The tell: the release toggle from last quarter is still in the code, but now it guards behavior that is actually different for different customers — some are on the "new" path because they opted in, some are on the "legacy" path because they are grandfathered. What started as a temporary deployment tool has silently become an entitlement flag, but it is named, documented, and managed as if it were still temporary.  
Fix: at review time, if a flag's kind has drifted from its original classification, rename it, re-document it, and manage it as what it actually is. A flag that has become permanent deserves permanent-flag treatment: an owner, a documented reason for permanence, and integration with your authorization or configuration system rather than sitting in the feature-toggle namespace.

**Pitfall 6: Reading the flag in many scattered places instead of one seam.**  
The tell: `flagClient.getBoolean("checkout.new-flow-enabled")` appears in seven files — the controller, two service methods, a helper, and three templates. When the time comes to remove the flag, you spend an hour hunting down every read site, and you miss one, leaving a dead conditional in the codebase that evaluates to `false` forever.  
Fix: introduce the flag at the highest appropriate seam and pass the resolved boolean downstream as a plain parameter or a context value. Your code's interior should not know flags exist — it should receive a boolean and behave accordingly. This also makes testing dramatically simpler: you test the new behavior by calling the function with `isEnabled = true`, the old behavior with `isEnabled = false`, and you never need to mock the flag client deep inside your tests.

---

## Terms used

- **Feature flag (feature toggle):** A named runtime conditional that checks a value from outside the compiled binary, allowing behavior to be enabled or disabled without a code deploy. The "flag" is the named configuration value; the "toggle" is the act of switching it.

- **Flag value / flag evaluation:** The resolved result of looking up a flag by name — typically a boolean, but sometimes a string, number, or structured value. Evaluation happens at runtime, each time the flag is read (or, with caching, on each cache refresh).

- **Default-off / fail-safe default:** The value the code uses when the flag lookup fails or returns no result. Default-off means `false` — the new behavior stays hidden if anything goes wrong. This causes the flag to fail closed.

- **Fail closed vs. fail open:** A flag fails closed when its fallback behavior is to disable the new feature (safe, inert). A flag fails open when its fallback is to enable the new feature (potentially dangerous if the feature is unfinished). Fail closed is the default discipline for new-feature flags.

- **Flag-management service:** A dedicated system (self-hosted or vendor-provided) that stores flag definitions, evaluates targeting rules, streams updates to application SDKs, and records audit history. An alternative to plain config files with richer targeting and observability.

- **Release toggle:** A short-lived feature flag that hides in-progress work until it is ready to ship. Should be removed once the feature is fully rolled out and stable.

- **Experiment flag:** A feature flag used to drive an A/B test or multivariate experiment, assigning users to variants and measuring outcomes against a metric. Lifetime lasts the duration of the experiment.

- **Ops flag / kill-switch flag:** A long-lived or permanent feature flag that gives operations the ability to disable or throttle a specific behavior at runtime without a deploy. The expected steady state is "enabled"; the flag exists to provide a fast off-switch during incidents.

- **Permission / entitlement flag:** A permanent feature flag that gates behavior by user plan, role, or account. Functionally part of the authorization model; treated as a product feature, not technical debt.

- **Flag debt:** The accumulated complexity and risk created by flags that are never removed. Each live flag is a branch; unmanaged branches create combinatorial state complexity, rotting code paths, and conditional logic that nobody dares touch.

- **Flag lifecycle (ownership, expiry, cleanup):** The full arc of a flag from creation to deletion — including naming, classifying, assigning an owner, defining a removal trigger, executing the removal, and auditing outstanding flags.

- **Dark launch / dark code:** Deploying new code to production without exposing its behavior to users. A default-off feature flag is the simplest form of dark launch — the code is in the binary, doing nothing.

- **Deploy vs. release (decoupling):** Deploy is moving a compiled artifact onto servers. Release is making behavior visible to users. Feature flags realize this decoupling: the artifact is deployed once; behavior is released when the flag is flipped.

- **Release:** Making a feature visible and available to users. Distinct from deploy. A feature can be deployed for weeks before it is released.

- **Deploy:** Moving a built artifact — a binary, a container image, a bundle — onto infrastructure. Does not imply any change in user-visible behavior.

---

## Going deeper

**Read:**  
Martin Fowler's essay "Feature Toggles (aka Feature Flags)" is the canonical taxonomy that introduced the four flag kinds discussed in this lesson. It is long, rigorous, and worth reading in full. Search for it by title.

**Practice:**  
Pick the simplest change you made recently that required a deploy to revert if something went wrong. Retroactively design the feature flag that would have given you a flag-flip rollback. Fill in the checklist from this lesson's artifact. Notice: what kind would it be? What would the removal trigger be? How long would you expect it to live?

**Bridge to Rung 3 — Targeting and Gradual Rollout:**  
A boolean flag is the floor of what feature flags can do. In this lesson, the flag evaluates to the same value for every user who hits the code. The next floor is targeting: the flag evaluates differently depending on who is asking. A user in your internal team sees the new path; everyone else sees the old path. Or: ten percent of users, chosen consistently, see the new path. Rung 3 covers how targeting rules are structured, how percentage rollouts work, and the mechanism — consistent hashing on a stable key — that ensures the same user always sees the same variant, even across server restarts and multiple flag evaluations. The boolean you learned here is the atom; Rung 3 builds molecules.
