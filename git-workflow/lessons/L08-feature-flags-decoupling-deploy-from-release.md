# L08 — Feature Flags: Decoupling Deploy From Release

> **The dimmer switch principle**: deploying code and releasing a feature are not the same event — flags let you do the first long before the second, and reverse the second instantly without touching the first.

**Tier:** Advanced  ·  **Lesson handle:** A complete flagged-rollout design for a risky change — category, lifespan, kill-switch plan, and cleanup ticket — as the explicit alternative to a long-lived branch.

---

## Intuition

Picture a dimmer switch wired into the ceiling light of a room that is still under construction. The electrician runs the wire, mounts the fixture, and installs the dimmer plate while the room is full of sawdust and scaffolding. The light is physically connected to the circuit — the wiring is done, deployed, present in the wall — but the switch sits at zero. The room is dark. Workers move in and out. Nobody outside the building knows the light exists.

Then, when the room is ready, someone turns the dimmer up from zero to ten percent. A few people walk in to verify it actually works. They nod. The dial goes to fifty. Complaints? Dim back immediately — no rewiring, no calling the electrician, just a hand on the switch. Everything fine? All the way up. The whole building is lit.

Later — and this is the part teams forget — you come back, pull the dimmer switch out of the wall, and wire the circuit directly. The switch was a temporary construction tool, not a permanent part of the building.

Feature flags work exactly this way. The code is the wiring. The flag is the dimmer. Deploying is running the wire. Releasing is turning the dial. The kill switch is the instant dim-back. And flag removal is pulling the temporary switch out of the wall when construction is permanently done.

The reason this matters in a trunk-based team is that every alternative to flags is a long-lived branch. Long-lived branches accumulate integration debt every hour they live, require a single scary merge at the end, and give you zero ability to dim back without reverting an entire merged history. Flags move that risk earlier — into small, reviewable commits on trunk — and they give you a runtime dial instead of a git revert scramble at 2 AM.

---

## What's actually happening

### The coupling flags break

Most teams treat "deploy" and "release" as synonyms because, for most of their history, they were. You finished the feature, merged it, deployed, and users saw it. The gap between finishing and exposing was measured in minutes.

Trunk-based development breaks this assumption in a useful direction. The goal is to merge to trunk continuously — sometimes daily, sometimes multiple times a day per developer — which means you are merging things that are not finished. A feature that takes three weeks of work cannot wait three weeks to merge; that would be a three-week branch, and three-week branches are exactly the problem trunk-based development was invented to solve.

So you need a way to merge code that is present in production but invisible. That is the core job of a feature flag: it introduces a gap between the two events. Deploy means "this code is running in production." Release means "users can see and interact with this feature." Flags make these independent axes. You can deploy without releasing. You can release to a subset before releasing to everyone. You can release and un-release without a new deploy.

This is not a minor convenience. It is a structural change to how risk is managed.

### A flag is a runtime conditional controlled from outside the code

At its simplest, a feature flag is an `if` statement. Something like: if this flag is on, run the new code path; otherwise run the old code path. The critical word is "runtime." The condition is not evaluated at compile time or merge time or deploy time. It is evaluated when a request comes in, when a function is called, when a page renders.

What makes it powerful is that the value of the condition — on or off, percentage, user segment — is controlled from outside the code itself. The code ships with the flag check baked in. The value of the flag lives somewhere else: a config file, an environment variable, a dedicated flag management service, a database row. Changing the flag value does not require a code change, a PR, a deploy, or a restart. You flip a switch in a dashboard or push a config change, and the behavior changes in production within seconds.

This is why the kill switch works. There is no code to revert. There is no deploy to roll back. You change a value in a config store, and requests that were hitting the new code path start hitting the old one.

### Dark launch — merged but off, present but invisible

When you first merge a flagged change to trunk, the flag starts at off everywhere. The code is physically present in every running instance of the application. If you deployed and opened the flag dashboard, you could flip it on right now. But nothing in the user-facing product has changed. Users see exactly what they saw before the deploy.

This state has a name: dark launch, or shipping dark. The feature is dark — it is there, it is wired, but no light is coming out. You are running a dimmer at zero.

Dark launch is a legitimate and useful state to sit in for a while. It gives you confidence that the deployment itself did not break anything. The new code paths are dormant but present, and if your flag logic has a bug that prevents the flag from being read at all, you will see it immediately without user impact. You can also use dark launch for read-only "shadow" testing — running both paths and comparing outputs without showing users the new one — though that is an advanced technique that requires care.

### Progressive rollout — internal to percentage to full, all without redeploy

Once you are ready to actually start releasing, you do not flip from zero to one hundred. You ramp.

The first gate is usually internal users — your own company's employees, or a set of test accounts. You flip the flag on for them specifically. They use the feature in real production conditions, against real data, with real load. This is not a staging environment. This is the production system with the feature visible only to a controlled audience.

Internal users tend to be forgiving, tend to report bugs, and tend to be sophisticated enough to describe what they see. They catch the embarrassing things: the button that goes nowhere, the error message that exposes a stack trace, the UI that looks fine in Chrome but breaks in Firefox. They catch them before customers do.

When internal users are happy, you open the flag to a small percentage of real users — one percent, five percent, whatever feels proportionate to the risk. This is a canary release. The canary users get the new experience. You watch your metrics: error rates, latency, business conversions, support tickets. If the metrics stay healthy, you ramp. If something spikes, you dim back to zero. No deploy. No revert. Just a number change in your flag configuration.

The ramp schedule is not fixed. You make a judgment call based on what you see. Risky database migrations might ramp slowly over several days. A pure UI change might go from zero to one hundred in an afternoon. The flag gives you the control; you supply the judgment.

When you have seen enough to be confident, you flip to one hundred percent. The feature is now fully released.

### Kill switch — instant disable when something breaks

The kill switch is what you reach for when something goes wrong after a release. It is the flag in its fully off position, and the design discipline of a kill switch means you have thought, before you ever turned the flag on, about how you would turn it off.

Not all problems are detectable automatically. Some require a human to notice a trend, read a support ticket, or see a post on social media. The kill switch is your ability to act on that signal immediately, without waiting for an on-call engineer to write a revert commit, get it reviewed, and deploy it. The response time from "we see a problem" to "the problem is dimmed" should be seconds, not minutes. For a problem that affects a meaningful percentage of users, that difference matters enormously.

A well-designed kill switch means the team has agreed on who can flip it, where the dashboard is, and what the safe state (flag off, old behavior) actually does to the system. It means you have tested what happens when you flip the flag mid-session, mid-transaction, mid-page-load. It means the "off" code path is maintained and actually works, not a dusty fallback that rotted while you were building the new thing.

```mermaid
stateDiagram-v2
    [*] --> Dark : merge to trunk, flag OFF
    Dark --> Internal : enable for internal users
    Internal --> Canary : ramp 1-5%
    Canary --> Ramping : metrics healthy
    Ramping --> Full : ramp to 100%
    Canary --> Dark : kill switch, metrics unhealthy
    Ramping --> Dark : kill switch
    Full --> Removed : stability window, cleanup PR
```

*The flag is a dimmer with one extra move: from any lit state, the kill switch drops it straight back to zero.*

### Flags as inventory with a carrying cost

Here is the part teams almost always underestimate until they are drowning in it: every live flag is a permanent increase in the complexity of your system, for as long as it lives.

A flag with two states — on and off — means your code has two paths through every piece of logic it touches. Two paths means two things to test, two things to reason about, two things that can disagree. If you have two flags that interact, you potentially have four paths. Three flags means eight paths. Four flags means sixteen. This is not theoretical: the interactions are real, and automated test suites almost never cover all of them, because nobody thinks to write a test for "what happens if flag A is on, flag B is off, and flag C is at fifty percent."

```mermaid
flowchart TD
    A["Flag A"] -->|On| AB1["Flag B"]
    A -->|Off| AB2["Flag B"]
    AB1 -->|On| S1["A on, B on"]
    AB1 -->|Off| S2["A on, B off"]
    AB2 -->|On| S3["A off, B on"]
    AB2 -->|Off| S4["A off, B off"]
```

*Two independent flags already fork into four paths — a third flag doubles that again.*

Stale flags — flags that have been fully ramped for months but never removed — are not neutral. They are debt. They are code paths that exist in your mental model of the system but are never actually exercised by users. They are conditions in your logic that your new teammates do not know are vestigial. They are tests that test the wrong thing. They accumulate, and teams that do not aggressively retire their flags eventually find themselves maintaining a system that is twice as complex as it needs to be, with no clear record of which flags are live infrastructure and which are ancient ghosts.

The carrying cost of a flag is real from the moment you create it. Every day the flag lives past its intended retirement date, it is accruing interest. The discipline is not just to create flags but to schedule their death upfront.

### The categories and their radically different lifespans

Not all flags are the same. One of the most clarifying things you can do when creating a flag is to assign it a category, because the category determines the expected lifespan and the appropriate level of engineering investment.

**Release toggles** are the flags you use to ship dark and ramp. They are explicitly temporary. Their job is to protect the team during a rollout of a specific change. Once the change is fully ramped and the team is confident, the flag should be removed — typically within days to a few weeks of full rollout. A release toggle that is still live six months after the feature shipped is a stale flag. Release toggles are the most common category and the most commonly orphaned.

**Ops toggles** (also called kill switches when used in that mode) are flags that control operational behavior — circuit breakers, rate limiters, fallback behaviors for external dependencies that might become unavailable. These are intentionally long-lived. They are not about releasing a feature; they are about controlling a production system. An ops toggle protecting a call to a third-party payment processor might be appropriate to keep live indefinitely, because the scenario it guards against (the processor going down) is a permanent risk. The key distinction is that an ops toggle's long life is intentional and documented, not accidental.

**Experiment toggles** are the flags that run A/B tests and multivariate experiments. Their lifespan is the duration of the experiment — typically measured in days to weeks, whatever the statistical significance target requires. Once the experiment is concluded and the winning variant is known, the toggle should be retired and the winning behavior should be the permanent code path. Experiment toggles that linger past the conclusion of the experiment are dead weight.

**Permissioning toggles** (sometimes called entitlement toggles) control which users or accounts have access to which features based on their tier, their plan, their role, or their geography. These are effectively permanent infrastructure. A "this feature is only visible to enterprise customers" toggle is not going away when you finish a rollout; it is a product decision that might be stable for years. Permissioning toggles require the same engineering hygiene as any long-lived feature: they need to be readable, maintainable, and centrally managed.

The failure mode that causes stale-flag swamps is treating a release toggle as though it were a permissioning toggle. "We'll just leave the flag in place in case we need to roll back" sounds prudent but is actually a quiet accumulation of debt. Release toggles are meant to be removed. If you are afraid to remove one, that fear is a signal that the feature rollout is not actually complete and confident.

### Why mislabeling a release toggle as permanent is how teams drown

The mislabeling happens gradually and entirely understandably. You ship a feature behind a flag. The ramp goes fine. You flip to one hundred percent. Someone says "let's keep the flag in case we need to roll back." That sounds reasonable. Nobody files the cleanup ticket. A quarter passes. The engineer who owned the flag leaves the team. Now nobody is sure which of the twenty live flags are safe to remove and which are load-bearing. The new hire reads the codebase and sees branching logic in every critical path, half of it behind flags whose purpose is undocumented. Every refactor has to reason about all the flag states. Every test matrix doubles.

The discipline is simple in theory: every flag gets an owner, a category, and a documented expiry expectation at creation. Release toggles get a ticket created immediately for their removal, pointed at the milestone or sprint after full rollout. That ticket is not optional. It is part of the flag's birth certificate.

### Flags as the explicit alternative to long-lived branches

Rung 7 argued for trunk-based development — small batches, daily integration, always-releasable trunk. The obvious objection is: "What if the feature takes three weeks? What if it requires touching ten files? What if it's a major rewrite of a hot path?" The answer is flags.

A long-lived branch is what you get when you cannot safely merge unfinished work to trunk. A flag is what makes it safe to merge unfinished work to trunk. They solve the same problem in opposite ways.

The branch-based approach defers integration until the feature is done. All the divergence between your branch and trunk accumulates silently. The merge at the end can be enormous. The conflict surface grows every day the branch lives. The review surface at the end is too large to review meaningfully. And if the feature turns out to be wrong — if product pivots, if a competitor ships, if the approach has a fundamental flaw — you throw away weeks of work in a single operation.

The flag-based approach integrates continuously. Every few days, or more often, you merge to trunk behind an off flag. The change is small, reviewable, and independently deployable. The integration pain is distributed across many small merges instead of concentrated in one enormous one. If the approach turns out to be wrong, you delete the flag and the dark code paths, losing at most a few days of work. And you have been running your test suite against the real trunk the whole time, with no surprise merge conflicts to unwind at the end.

---

## The workflow (copy this)

This is the complete sequence for landing a risky change — a database migration, a hot-path rewrite, a new third-party integration — using a feature flag instead of a long-lived branch.

**Step 1: Design the flag before writing the code.**

Before you write a single line of the feature, decide:
- What is the flag's name? (Prefer something like `enable_new_payment_processor` — a verb phrase that reads clearly in a boolean context.)
- What category is it? (Release toggle, ops toggle, experiment, permissioning?)
- What is the expected lifespan? (For a release toggle: "remove two weeks after full rollout.")
- Who owns it? (Name a person or team.)
- What does "off" mean? (Old behavior, not "crash." Verify the fallback path is real.)
- What is the kill-switch procedure? (Who can flip it, in what dashboard, and how fast?)

Write this down. Put it in the PR description, in a comment in the code, or in your team's flag registry. Do not keep it in your head.

**Step 2: Create a flag entry in your flag management system.**

Whether this is a dedicated flag service, an environment variable in a config file, or a simple boolean in a database table, create the entry before the first commit that checks it. Give it the off state as the default. Document the category and owner there.

**Step 3: Wrap the change behind the flag.**

Write the conditional. The new code path runs only when the flag is on. The old code path runs when the flag is off. Keep the conditional as shallow and centralized as possible — one entry point, not scattered checks throughout a call stack. Ideally, the flag check happens once per request at the boundary of the feature, and the result is passed inward as a plain boolean or a resolved strategy object.

**Step 4: Merge to trunk dark.**

The flag default is off everywhere. Open a PR in the normal way. The review is of the new code path and of the flag wiring. Merge. Deploy. Confirm that the deploy succeeded and that nothing broke — error rates stable, no surprise flag-evaluation errors, old behavior unchanged for all users.

**Step 5: Enable internally.**

Flip the flag on for internal users or a test account segment. Use the feature yourself. Have teammates use it. Verify the on-path works end to end in production. This is real production, not staging. Watch the logs. Watch the error rates. Look for anything surprising.

**Step 6: Ramp by percentage.**

Open the flag to a small percentage of real users — one to five percent is a common starting point for risky changes. Watch your metrics for a meaningful observation window. What counts as meaningful depends on your traffic: a high-traffic service might get statistical confidence in hours; a low-traffic service might need days. You are looking for changes in error rates, latency, business metrics, and support signals.

If anything is wrong, flip to zero. Diagnose. Fix. Re-merge. Ramp again.

**Step 7: Watch and ramp to full.**

If the small percentage looks clean, ramp further — twenty-five, fifty, one hundred percent. The increments and timing are a judgment call. Some teams ramp linearly over a week; some ramp in two jumps; some go straight to one hundred if the risk is low and the internal test was thorough. When you reach one hundred percent, all users are on the new path.

**Step 8: Declare the feature released.**

The feature is now fully released. Update the flag status in your flag registry or tracking system. Notify stakeholders. This is also the moment to ensure the kill switch is still in working order — someone should be able to flip back to zero within seconds if a problem surfaces in the days after full rollout.

**Step 9: Remove the flag and dead code.**

After a stability window — typically a few days to a couple of weeks of full rollout, depending on the risk level — the old code path should be deleted and the flag check should be removed. This means:
- Deleting the old code path (the "off" branch of the conditional).
- Removing the flag check itself.
- Removing the flag entry from the flag management system.
- Deleting any tests that test the off-state behavior.
- Opening and resolving the cleanup ticket you created at flag creation.

This PR should be small and easy. If it is large and scary, that is a signal that the flag was poorly structured — too many scattered checks, too much logic tangled with the toggle.

```mermaid
sequenceDiagram
    participant E as Engineer
    participant T as Trunk/Deploy
    participant F as Flag System
    participant U as Users/Metrics

    E->>T: Merge behind flag, default OFF
    T->>T: Deploy, verify stable
    E->>F: Enable for internal users
    F->>U: Internal users exercise feature
    U-->>E: Feedback, bugs
    E->>F: Ramp to 1-5%, canary
    F->>U: Canary traffic on new path
    U-->>E: Metrics report
    alt Metrics unhealthy
        E->>F: Flip to zero, kill switch
    else Metrics healthy
        E->>F: Ramp to 25%, 50%, 100%
    end
    E->>T: Remove flag and dead code
```

*Steps 4 through 9 collapsed into one exchange, the flag system is the only thing standing between the engineer and the users at every stage.*

**Step 10: Record and retrospect.**

After the cleanup commit merges, do a one-sentence retrospective: did the ramp go as expected? Was the flag lifespan accurate? Did the kill switch ever get used? This is not bureaucracy; it is calibration. Teams that track flag lifespans improve their estimates over time.

---

## Produce the artifact

Here is the flagged-rollout design template for a risky change. Fill this in before writing the first line of code. Include it in your PR description and your flag registry.

```
## Flagged Rollout Design

### Change summary
<One sentence: what the change does and why it is risky.>
Example: Replace the current synchronous payment processor call with an async
queue-based dispatch to improve reliability under load spikes.

### Flag
Name:       enable_async_payment_dispatch
Type:       Boolean (on/off)
Default:    OFF (synchronous path active)
Location:   <flag service / config file / env var>

### Category
[ ] Release toggle       — deploy guard, remove after full rollout (days–weeks)
[ ] Ops/kill-switch      — operational control, long-lived by design
[ ] Experiment toggle    — A/B test, remove when experiment concludes
[ ] Permissioning toggle — entitlement gate, effectively permanent

Selected: Release toggle

### Lifespan
Expected removal: <date or milestone>
Example: Remove 2 weeks after 100% rollout, once no rollback signals observed.

### Owner
Flag owner:     <name or team>
Cleanup ticket: <link to ticket created NOW for flag removal>

### Rollout stages
Stage 1 — Dark launch (flag: OFF everywhere)
  Deploy and verify: no errors, no behavior change for any user.
  Duration: 1 deploy cycle, confirm metrics stable.

Stage 2 — Internal (flag: ON for internal accounts)
  Who: all employees, using production system.
  Success criteria: core payment flows complete without errors.
  Duration: 1–2 business days.

Stage 3 — Canary 1% (flag: ON for 1% of traffic)
  Watch: error rate, p95 latency, payment success rate.
  Success criteria: all metrics within 5% of baseline.
  Duration: 24 hours minimum.

Stage 4 — Ramp to 25%, then 100%
  Watch same metrics at each step.
  Ramp interval: 24 hours per step if metrics clean.

### Kill switch
Kill-switch procedure:
  1. Open flag dashboard at <URL>.
  2. Set enable_async_payment_dispatch to OFF globally.
  3. Confirm: error rate returns to baseline within 60 seconds.
  4. Page on-call if manual rollback does not resolve in 5 minutes.

Who can flip the kill switch: any engineer on the payments team.
Expected time from decision to effect: < 30 seconds.

### Off-path health
The OFF code path (synchronous payment call) has been:
  [ ] Exercised in production within the last 30 days
  [ ] Covered by existing tests that will not be deleted until cleanup
  [ ] Verified to work correctly as of this PR

### Cleanup checklist (to complete at removal)
  [ ] Delete old synchronous code path
  [ ] Remove flag check in PaymentDispatcher
  [ ] Remove flag entry from flag service
  [ ] Delete tests covering the off-state
  [ ] Close cleanup ticket
  [ ] Remove flag from this design doc / flag registry
  [ ] Brief retrospective note: actual lifespan vs. estimated
```

---

## Pitfalls

**Pitfall 1: Flags that never get removed (the stale-flag swamp)**

The tell: your codebase has flags that reference features that shipped six months ago. Nobody knows which ones are safe to remove. Engineers add workarounds rather than touch the flag logic because the blast radius is unclear.

Fix: create the cleanup ticket at flag creation, not after rollout. Make the cleanup ticket a blocking requirement for closing the feature ticket. Assign a flag owner who is responsible for retirement, not just activation. Add flag age to your technical debt review: any release toggle older than its declared lifespan is automatically triaged.

**Pitfall 2: No kill switch on a risky rollout**

The tell: the team has turned a flag on for twenty percent of users but has not verified they can flip it back. The flag dashboard is something one person set up six months ago and nobody else has logged into. The off-path code has not been tested since the flag was created.

Fix: before enabling any flag beyond internal users, do a dry kill-switch drill. Flip it to zero, verify behavior, flip it back. Confirm the procedure is documented and that multiple team members can execute it independently. Verify the off-path code works. The kill switch is useless if it exists but nobody has practiced it.

**Pitfall 3: Flag logic scattered instead of centralized**

The tell: the flag check appears in eight different places across the codebase — in the controller, in the service layer, in the template, in a helper function, in a middleware. When you try to remove the flag, you find conditional logic interleaved with business logic in ways that are hard to untangle.

Fix: check the flag once, at the entry point of the feature. Pass the result inward as a plain value or a resolved strategy object. The rest of the code should not know flags exist; it should see only a clean interface. When you remove the flag, you remove one check and one branch, not a dozen.

**Pitfall 4: Testing only the on-state, never the off-state**

The tell: your test suite tests the new feature thoroughly but has no tests for the old code path. You disable the flag in a production incident and discover that the off-path breaks in ways that were not visible because nobody ran those tests after the flag was created.

Fix: test both states. If the flag is a release toggle, the off-state tests should mirror whatever coverage existed before the feature was built. Run the full suite against both states in CI. When you remove the flag, delete the off-state tests as part of the cleanup — but not before.

**Pitfall 5: Treating a release toggle as permanent infrastructure**

The tell: "we'll leave it in for rollback insurance." The flag is still live a year later. It is now referenced in architectural diagrams. Someone has built monitoring dashboards around it. It has become a permanent knob in the system even though the feature it guarded has been fully shipped and never rolled back.

Fix: enforce the lifespan discipline ruthlessly. "Rollback insurance" for a fully ramped, stable feature is not a real risk — you have git history, you have revert commits, you have a deploy pipeline. The flag is not providing insurance; it is providing complexity. Remove it.

**Pitfall 6: Combinatorial flag interactions nobody reasons about**

The tell: you have twelve live flags, and a production bug only reproduces when flags A, C, and G are all on simultaneously. The on-call engineer cannot reproduce it because their test environment has flag B on instead of C, and flag G is off by default. The incident drags for hours.

Fix: keep the number of live flags small. Retire flags aggressively. Document which flags interact in your flag registry. For high-risk combinations, add explicit integration tests that exercise those specific permutations. The exponential blowup is real — twelve independent flags is four thousand ninety-six potential states. You cannot test them all, so the answer is fewer flags.

**Pitfall 7: Behavior or data leaking while dark**

The tell: a feature is behind an off flag, but analytics events are still firing. Or API responses are including new fields that clients are not supposed to see yet. Or a background job is processing data in the new format even though the user-facing feature is dark.

Fix: the flag must guard all observable effects, not just the visible UI. Audit every output of the feature: API responses, analytics events, background jobs, emails, webhooks, database schema changes. Anything that crosses a boundary should be gated by the flag. Dark launch means dark to the outside world, not just dark in the browser.

---

## Terms used

- **Feature flag / feature toggle**: a runtime conditional whose value is controlled outside the code, used to turn code paths on or off without a deploy. "Flag" and "toggle" are interchangeable; both appear in common usage.

- **Dark launch / ship dark**: merging code to trunk and deploying it with the flag in the off state, so the feature is physically present in production but invisible and inaccessible to users.

- **Deploy vs release**: deploy means code is running in the production environment; release means users can access the new behavior. Feature flags introduce a gap between these two events.

- **Progressive rollout / percentage rollout**: enabling a flag for an incrementally increasing fraction of users or traffic — one percent, five percent, twenty-five percent, one hundred percent — to observe metrics at each step before expanding.

- **Canary release**: enabling a new behavior for a small, representative subset of users (the "canaries") as an early warning system before a wider rollout.

- **Kill switch**: a flag in its fully off position, used to instantly disable a misbehaving feature in production without a code change or deploy. The "off" state is the safe, known-good state.

- **Release toggle**: a feature flag used specifically to guard a feature during its rollout. Explicitly short-lived — should be removed after the feature reaches full rollout and is confirmed stable.

- **Ops toggle**: a feature flag used to control operational behavior — circuit breakers, fallback modes, rate limiters. Intentionally long-lived; its permanent presence is deliberate and documented.

- **Experiment toggle**: a feature flag used to gate an A/B or multivariate experiment. Lives for the duration of the experiment; should be removed when results are conclusive and the winning variant is hardcoded.

- **Permissioning toggle**: a feature flag used to control access by user tier, role, plan, or geography. Effectively permanent infrastructure; its removal would require a product decision, not just a cleanup task.

- **Flag lifespan**: the intended duration a flag will remain in the codebase, from creation to removal. Lifespan varies dramatically by category — hours for a broken release toggle, indefinitely for an ops toggle.

- **Flag debt**: the accumulated complexity cost of live flags past their useful life, analogous to technical debt. Stale flags create unmaintained code paths, confusing logic, and untested combinations.

- **Flag inventory**: the set of all live flags in a system at any moment. Keeping the inventory small and well-documented is an active maintenance discipline, not a passive one.

---

## Going deeper

**Read:**
- Pete Hodgson's article "Feature Toggles (aka Feature Flags)" on martinfowler.com is the canonical taxonomy that the release/ops/experiment/permissioning framework comes from. It is detailed, qualitative, and accurate. Verify it is still current at time of reading, as web content evolves.
- The documentation for any flag management platform your team uses (LaunchDarkly, Unleash, Flipt, Statsig, or your own internal system) — look specifically at how that platform handles flag targeting, percentage rollouts, and flag archival.

**Practice:**
- Take an existing feature in your codebase and trace backward: could it have been shipped behind a release toggle? What would the flag check have looked like? Where would the single entry point have been? This reverse-engineering exercise builds the habit of seeing the flag seam before you write the code.
- Add a flag to a real change end to end: design it, name it, categorize it, merge dark, enable internally, ramp, remove. Do the full cycle at least once before you need to do it under pressure.
- Audit your team's current live flags. Categorize each one. For each release toggle, ask: should it already be retired? For each unowned flag, ask: who should own it? This audit is often humbling and always useful.

**Bridge to Rung 9:**
Trunk-based development with feature flags means your shared history on trunk is made up of many small, focused commits — atomic changes that each represent one logical step, landing continuously rather than accumulating on a branch. That is exactly the shape of history that makes the next layer of skills possible: when something regresses in that dense, well-structured history, you can find the culprit commit with surgical precision. Rung 9 covers `git bisect` — a logarithmic binary search over commit history — along with `git blame` for understanding why code was written the way it was, and the rare but important skill of rewriting shared history when you absolutely must. All three tools work best when the commits they traverse are small, atomic, and reliably green — which is the very thing flags make possible on trunk.
