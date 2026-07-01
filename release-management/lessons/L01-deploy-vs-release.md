# L01 — Deploy Is Not Release

> **The green checkmark from CI is not the finish line**: it is the starting line of release management — the bridge from "bytes compiled" to "users experiencing new behavior," and those two moments can, and should, be separated.

**Tier:** Beginner  ·  **Lesson handle:** A one-paragraph narration that names the exact deploy moment and the exact release moment for a small feature, plus a before/after of a boolean-gated code path that ships dark and is then turned on.

---

## Intuition

Picture a stage play on opening night.

Weeks before the curtain rises, the crew has been working. Carpenters built the set — flats, risers, a trapdoor — and bolted it to the stage floor. The lighting rig is hung and cabled. The actors have their costumes, their marks, their lines. The sound board is loaded with every cue. The whole show is *there*, completely assembled, sitting in the dark. None of that work is visible to the audience, because the curtain is down.

Then, at exactly eight o'clock, the stage manager calls "House to half" and the front-of-house lights dim. The audience hushes. And then — a decision is made, separately from all that construction — the curtain rises.

That is the moment of release: not when the set was built, not when the actors arrived, but when the audience could first see and experience the show. And crucially, if something goes wrong — an actor forgets a line, a flat falls over — the stage manager can bring the curtain back down. The set is still there. The actors are still there. Nothing was unbuilt. The audience just stops seeing it.

**Deploy** is building and installing the set. **Release** is raising the curtain. They are separate acts, separated in time, and reversible in different ways.

Most software teams nail the deploy. They have CI pipelines, Docker images, Kubernetes rollouts, zero-downtime restarts. The craft of getting bytes onto servers is well understood. What they have not separated out is the curtain — the act of letting users experience the new behavior. Because those two things are welded together by default, every deploy is simultaneously a launch, and that is where the anxiety comes from. The fear is not really "our deployment tooling might fail." It is "the moment this ships, customers see it, and we can't un-launch it surgically."

This lesson is about learning to pull those two acts apart, and understanding why that separation changes the emotional weather around shipping entirely.

---

## What's actually happening

### Defining the two concepts precisely

**Deploy** means new code is running on servers. A deploy happened when:
- A build artifact (a container image, a JAR, a compiled binary, a set of static files) is placed on infrastructure and the processes serving traffic are restarted or updated to run the new code.
- From the server's perspective, the world has changed: new functions exist in memory, new dependencies are loaded, new code paths are present.

**Release** means users are experiencing new behavior. A release happened when:
- A user request, interaction, or background job exercises the new code path and produces a different outcome than it would have before.
- From the user's perspective, the product has changed: a new feature is visible, a redesigned flow is present, a new price tier appears.

These two things can happen at the same instant — and historically they almost always did — but they do not have to. That is the entire insight of this lesson. Once you have internalized the idea that these are separate events, you will never look at a deploy pipeline the same way.

### Why the default workflow welds them together

In a traditional workflow, the merge-to-main branch is the source of truth for what is running in production. A developer finishes a feature, opens a pull request, it gets reviewed, it gets merged, CI runs tests, and then — automatically or with one button press — the new artifact is deployed to production. The deploy is the release. They share an address in time.

This default is not malicious or even particularly careless. It is the simplest possible pipeline. There is nothing wrong with it for small, isolated changes: a dependency upgrade, a bug fix to an edge case, a copy change on a rarely-visited page. For those things, deploy-equals-release is fine.

The problem surfaces when you are shipping something that matters: a new checkout flow, a redesigned navigation, a pricing change, a payment integration. Now the deploy carries enormous weight. Every concern that would be healthy to address over time — "how do users actually interact with this?", "does this perform under real load?", "what happens if we need to reverse it?" — has to be settled at one moment, because that moment is both the technical event and the public commitment.

The pipeline does not distinguish between "getting the code ready" and "exposing it to customers." So the team treats every merge as a launch, and every launch as a big bet. That is the mechanical root of **deploy fear**.

### Deploy fear and its offspring

Deploy fear is the reasonable, understandable, widely-shared anxiety that shipping code to production might break something that you cannot quickly undo. It is reasonable because it is true — if deploy equals release, breaking things in production means breaking the experience for customers, and the undo is a full redeployment of the previous build, which takes minutes or longer and reverts everything, not just the broken feature.

Deploy fear has a set of predictable offspring:

**Friday freezes.** If every deploy is a launch, you do not want to launch on a Friday, because if something breaks you are dealing with it over the weekend. So the team institutes a change freeze from Thursday afternoon through Monday morning. This means that code merged on Thursday afternoon sits undeployed for four days. Four days of drift between what is in the repository and what is running in production. Four days of things accumulating. When the freeze lifts, Monday's deploy is a big-bang: many changes at once, harder to isolate, riskier than Thursday's would have been.

**Big-bang launches.** Because deploys are infrequent and high-stakes, teams batch work together to "make the deploy worth it." A feature that could have shipped in two weeks ships after two months, because the team wanted to polish it, because stakeholders wanted to see the whole thing, because the infrastructure to do smaller releases does not exist. The batch grows. The risk compounds. The launch requires an all-hands on deck. The blast radius, if anything goes wrong, is enormous.

**Rollback anxiety.** When you do need to roll back — and you will, eventually — a full code rollback reverts every change that went out in that deploy. You cannot surgically remove just the broken feature. You remove everything. Including the bug fix that was also in that deploy. Including the innocuous copy change. This all-or-nothing property means rollbacks are a last resort rather than a routine tool, and it makes the team reluctant to pull the trigger even when they should.

These are not cultural problems or discipline problems. They are structural problems caused by the absence of a mechanism to separate deploy from release.

### Dark code: the simplest possible mechanism

The simplest way to separate deploy from release is to deploy code that is present but switched off. This is called **dark code** or a **dark launch**.

The mechanism at its most basic is a conditional branch:

```python
# Before — feature is fully coupled to the code path
def render_checkout(user, cart):
    return new_checkout_page(user, cart)

# After — feature is deployed but dark
SHOW_NEW_CHECKOUT = False  # or read from config

def render_checkout(user, cart):
    if SHOW_NEW_CHECKOUT:
        return new_checkout_page(user, cart)
    else:
        return old_checkout_page(user, cart)
```

When `SHOW_NEW_CHECKOUT` is `False`, the new code is present in the running process — it exists, it compiles, it is loaded — but no user ever executes it. From the user's perspective, nothing has changed. The deploy is a non-event. The release is a separate, later, explicit act: changing `SHOW_NEW_CHECKOUT` to `True`.

The value of this is hard to overstate. It means the deploy can happen at any time, with no ceremony, no war room, no "are we really ready?" conversation. The code is just there, inert, like the set behind the curtain. The release — the moment the curtain rises — can be planned, communicated, rolled back in seconds by flipping the boolean back to `False`, and it does not require a redeployment at all.

The boolean here might live as a literal constant in code (very crude), as an environment variable (better — changeable without a deploy), as a configuration file (better still — often has tooling for live reload), or as a value served by a dedicated flag-management service (the most capable, and what you will see at Rung 2). But the conceptual shape is always the same: a default-off conditional that separates the presence of code from the activation of behavior.

**Default-off** is important. The conditional should evaluate to the old behavior when the flag is absent, unset, or in an unknown state. This is sometimes called a **fail-safe default** or **fail closed**: if the system cannot determine whether the feature should be on, it falls back to the known-working path. A flag that defaults to `True` — that turns the feature on when the flag is missing — is a time bomb. The first time the flag-management service is unreachable, or a configuration value is accidentally deleted, the feature is on for everyone with no warning. Default-off means the failure mode is "feature is absent," which is almost always safer than "feature is unexpectedly present."

### The spectrum of coupling

The deploy/release separation is not a binary. It exists on a spectrum from fully coupled to fully decoupled, and most real engineering organizations operate somewhere in the middle:

**Fully coupled (deploy = release).** Merge to main triggers a deploy. The deploy is the release. No gating mechanism exists. Every merge is a public commitment. This is the default, and it is appropriate for extremely low-stakes changes or for teams with very low traffic and very high ability to deploy quickly.

**Config-gated.** New code exists behind an environment variable or a config value, changed separately from deployments. Better than nothing. The release is now a config change, which can be done without a redeploy, but there is typically no targeting (everyone is on or off together), no tooling for auditing who changed it, and no easy way to do partial rollouts.

**Feature-flagged.** A dedicated flag-management system serves flag values at runtime. The release is a flag flip, done in a UI or via an API call, with no code change and no deploy. Targeting rules are possible: turn the feature on for employees, then for ten percent of users, then for everyone. This is Rung 2, and it is where the real power starts.

**Fully decoupled progressive delivery.** The deploy strategy (how bytes get onto servers) is entirely independent from the release strategy (who sees what behavior, and when). Canary deploys let you test the new build on a subset of servers before rolling it out. Feature flags let you expose behavior to a subset of users regardless of which server they hit. Automated canary analysis closes the loop: the system watches metrics and widens or aborts the rollout without human intervention. This is Rung 5 and beyond.

Understanding where your team sits on this spectrum is more useful than treating it as a pass/fail question. Any movement toward the right — any reduction in coupling — reduces deploy fear, shortens feedback cycles, and makes rollbacks cheaper and faster.

### Rollback, reframed

When deploy equals release, rollback means redeploying the previous build. This is:
- **Slow.** A redeploy takes the same time as a deploy — minutes, sometimes longer.
- **All-or-nothing.** You undo every change in the bad deploy, including changes unrelated to the problem.
- **Sometimes irreversible.** If the bad deploy ran a database migration, rolling back the code does not undo the migration. The schema is already changed.

When deploy and release are separated and the release is a flag flip, rollback means flipping the flag. This is:
- **Fast.** A flag flip is an API call or a button press. It takes seconds.
- **Surgical.** Only the behavior guarded by that flag changes. Everything else keeps running.
- **Observable.** You can watch your metrics recover in real time as the flag flips off.

This reframing — from "rollback as a scary, all-or-nothing last resort" to "rollback as a routine, seconds-fast flag flip" — is one of the most psychologically significant changes a team can make. It means the cost of being wrong is low. And when the cost of being wrong is low, the team is willing to ship more often and more experimentally. That willingness is what compounds into a healthy, fast-shipping engineering culture.

The crude form of rollback (redeploying the old build) never goes away entirely — sometimes you need it, especially if the code itself is crashing the process before the flag is even evaluated. But it becomes a tool of last resort rather than the primary recovery mechanism. Rung 6 covers this in depth.

### Where "ship" happens in a CI/CD pipeline

A typical CI/CD pipeline looks roughly like this:

```
[Code merged to main]
        |
        v
[CI: lint, test, build artifact]
        |
        v
[Deploy to staging]
        |
        v
[Deploy to production]   <--- this is the deploy moment
        |
        v
[???]                    <--- the release moment is often missing or implicit
```

The pipeline ends at "deploy to production." There is no explicit "release" step, because the two things have been conflated. The release happened automatically at the deploy step, without anyone naming it.

A pipeline that takes the deploy/release separation seriously looks more like this:

```
[Code merged to main]
        |
        v
[CI: lint, test, build artifact]
        |
        v
[Deploy to staging]
        |
        v
[Deploy to production — feature dark]   <--- deploy moment (no user impact)
        |
        v
[Verify: no errors, dark code inert]
        |
        v
[Release: flip flag on for X%]          <--- release moment (explicit, observable)
        |
        v
[Monitor: expand, hold, or abort]
```

The deploy step ends with code running but behavior unchanged. The release step is explicit, named, and separately controlled. When you are reading a CI pipeline configuration file and you do not see a release step — just a deploy step — that is the signal that deploy and release are still conflated in that codebase. One of the most valuable things you can do as a beginner in this discipline is to read your team's pipeline and locate exactly where the release moment is, or notice that it is absent.

### Dark code is not free of risk

A common misunderstanding: if dark code is never executed by users, it is perfectly safe to ship without review. This is mostly true but not entirely.

Dark code still:
- **Runs in some paths.** It compiles and loads. If it has a syntax error or a bad import, it can crash the process on startup, before the flag is ever evaluated.
- **Exists in the binary.** Bundlers may include it in client-side JavaScript, expanding bundle size and potentially exposing implementation details to curious developers who read source maps.
- **May run in test suites.** Automated tests might exercise the dark code path explicitly, which is good, but it means bugs in dark code can still break CI.
- **Can accumulate as flag debt.** Code that stays dark for months and is never cleaned up becomes flag debt: confusing dead-looking code that reviewers cannot safely delete because the flag might still flip.
- **Can have side effects in adjacent paths.** If the dark code shares a module with active code, and that module now has a bug introduced by the dark code's refactoring, the bug can surface even without the flag being on.

None of these risks are reasons not to ship dark. They are reasons to treat dark code with the same care as any other code: review it, test it, plan for its cleanup.

---

## The workflow (copy this)

This is the step-by-step to internalize for Rung 1. It is deliberately simple — the machinery gets more sophisticated at higher rungs.

**Step 1: Identify the feature and its boundary.**
Name the new behavior precisely. "Users can apply a promo code at checkout" is a feature. "Refactor the checkout module" is not — that is infrastructure work, and it should be shipped without a flag because it changes no user-visible behavior. The question is: what is the first thing a user would notice if this code were active? That noticing-moment is your release definition.

**Step 2: Design the conditional.**
Find the entry point for the new behavior — the earliest place in the code where the new path diverges from the old one. Wrap it in a default-off conditional. The condition value should come from outside the code: an environment variable, a config file, or (at Rung 2) a flag-management service. Do not hardcode `True` or `False` as literals — hardcoded values require a code change and therefore a redeploy to change, which defeats the purpose.

```python
# Good: value comes from environment, changeable without a redeploy
PROMO_CODE_ENABLED = os.environ.get("PROMO_CODE_ENABLED", "false").lower() == "true"

def render_checkout(user, cart):
    if PROMO_CODE_ENABLED:
        return checkout_with_promo(user, cart)
    return checkout_without_promo(user, cart)
```

**Step 3: Verify the default-off state locally and in staging.**
Before deploying to production, confirm that with the flag off (or the environment variable absent), the application behaves identically to before the change. Run your existing test suite. Manually verify the affected flows. The deploy should change nothing observable.

**Step 4: Deploy to production with the flag off.**
Run your normal deployment process. The new code is now running in production. No user has seen any change. Monitor for a few minutes: error rates, latency, CPU. The deploy was a non-event. If you see a spike in errors — something in the dark code broke the startup path or a shared module — you can roll back the deploy quickly, before any user was affected by the new behavior.

**Step 5: Flip the flag on.**
This is the release. Change the environment variable, update the config value, or flip the flag in your flag-management UI. Watch your monitoring dashboards in real time. The new behavior is now live.

**Step 6: Verify the released state.**
Confirm the new behavior is working as expected. Check error rates, latency, and whatever business metric the feature is meant to move.

**Step 7: Know your rollback.**
If something looks wrong, your rollback is: flip the flag off. That's it. You do not redeploy. You do not roll back the build. You set the environment variable back to `false`, or toggle the flag off in the UI, and the old behavior resumes within seconds (or within one request cycle, depending on how the config is read).

---

## Produce the artifact

The handle for this lesson is a narration template and a before/after code snippet. Write both. Keep them somewhere you can reference when onboarding to a new codebase.

```
LESSON HANDLE: Deploy vs. Release Narration Template
=====================================================

DEPLOY MOMENT
=============
Date/time: ___________
What changed on servers: [New build of <service> deployed with <feature> present but gated off by <flag/env var>]
User-visible change: None. Traffic continues to hit the existing code path. Error rate and latency unchanged.
How to verify: [Check <monitoring dashboard>. Confirm <metric> is flat post-deploy. Manually hit <flow> and confirm old behavior.]
Rollback if something breaks at deploy: Redeploy previous build. Target time: <X minutes>.

RELEASE MOMENT
==============
Date/time: ___________
What changed for users: [<Feature> is now active for <scope: all users / employees only / 10% of users>]
Mechanism: [Set env var FEATURE_X=true / Flipped flag <flag-name> in <flag tool> / Updated config key]
How to verify: [Log in as <test user>, navigate to <flow>, confirm <new behavior is present>]
Rollback if something breaks at release: Flip flag off / set env var back to false. Target time: <30 seconds>.


BEFORE/AFTER: Shipping dark
===========================

--- BEFORE (deploy = release, no gating) ---

def get_search_results(query, user):
    results = new_search_engine.search(query)
    return results

# The moment this deploy ships, every user hits new_search_engine.
# There is no undo except a full redeploy.


--- AFTER (feature deployed dark, released separately) ---

import os
NEW_SEARCH_ENABLED = os.environ.get("NEW_SEARCH_ENABLED", "false").lower() == "true"

def get_search_results(query, user):
    if NEW_SEARCH_ENABLED:
        results = new_search_engine.search(query)
    else:
        results = old_search_engine.search(query)
    return results

# Deploy this with NEW_SEARCH_ENABLED unset (defaults to false).
# The deploy changes nothing for users.
# When ready: set NEW_SEARCH_ENABLED=true in the environment.
# To revert: set it back to false. No redeploy needed.
```

Fill in the blanks for a real feature in your current codebase. If you do not have a feature in progress, pick the last feature that shipped without gating, and write the narration for how it *would* have looked if it had been shipped dark. That exercise of retroactive narration is extremely clarifying.

---

## Pitfalls

**Pitfall 1: Treating merge as launch.**
The tell: your team talks about "shipping" a feature when the PR is merged, not when the flag is flipped. Stakeholders get notified at merge time. QA happens after merge, in production.
Fix: Establish explicit language. "Merged" means the code is ready. "Deployed" means it is on servers. "Released" means users can see it. Use these words precisely in standups, in ticket transitions, and in Slack notifications. The vocabulary shift forces the conceptual shift.

**Pitfall 2: No surgical undo for just the feature.**
The tell: when something goes wrong in production, your only tool is "roll back the entire deploy." You cannot selectively revert a single feature without reverting everything else that shipped in that build.
Fix: Before shipping any significant feature, ask: "If this breaks in production, what is our rollback plan?" If the answer is "redeploy the previous build," that is a sign the feature should have been shipped behind a flag. The flag is not overhead — it is the rollback mechanism.

**Pitfall 3: A flag that defaults on.**
The tell: the flag code reads `if not FEATURE_DISABLED:` rather than `if FEATURE_ENABLED:`, or the default for the environment variable is `"true"`. If the flag-management system is unreachable, or the variable is missing from a newly provisioned environment, the feature is on.
Fix: Always design flags as default-off. The absent or unknown state should produce the old, known-working behavior. If you are wrapping a flag in a way that requires the old behavior to be "disabled," rewrite the conditional to make the new behavior the opt-in path, not the opt-out path.

**Pitfall 4: Assuming dark code is risk-free.**
The tell: code behind a flag is merged without review ("it's not live yet"), not covered by tests ("we'll add tests when we ship it"), or left dark for months ("we haven't gotten to it").
Fix: Treat dark code exactly like active code. Review it. Test it. Set an expiry expectation: if this flag is still off in 90 days, what happens? Has the code rotted? Is it still correct? Dark code accumulates into flag debt, and flag debt makes codebases hard to reason about.

**Pitfall 5: 'We'll add flags later.'**
The tell: the feature is being built first, and the plan is to wrap it in a flag before it goes to production. But the feature is built in a way that makes late gating hard: the new code is deeply entangled with existing paths, shared state is modified, or the new and old paths cannot easily be made to coexist.
Fix: Design the conditional before writing the implementation. The gating point — the earliest place where behavior diverges — should be identified up front. If you design the feature as two coexisting implementations (old path and new path) from the beginning, the flag is trivial to add. If you design it as a single implementation that replaces the old one, retrofitting a flag is painful.

**Pitfall 6: The flag never gets cleaned up.**
The tell: production code has conditionals gating features that have been fully rolled out for over a year. New engineers cannot tell which path is "the real one." Removing the flag feels risky because nobody remembers what the fallback path does.
Fix: At the moment you flip a flag to 100% and it has been stable for some time, create a ticket to remove the flag and the old code path. This is flag lifecycle management, and it is covered at Rung 8. For now, just cultivate the habit of treating a flag as temporary scaffolding, not a permanent part of the architecture.

---

## Terms used

- **Deploy:** The act of placing new code on servers and starting processes that run it. A deploy changes what is happening on infrastructure; it does not necessarily change what users experience.

- **Release:** The act of exposing new behavior to users. A release is the moment users can first experience a changed or new feature.

- **Deploy vs. release (decoupling):** The practice of separating the deploy moment from the release moment, so that code can be present on servers without being active for users.

- **Dark launch / dark code:** Code that has been deployed to production but is gated off so that no user traffic reaches it. The code exists in the running process but produces no user-visible effect.

- **Big-bang launch:** A release in which a large batch of changes goes live simultaneously, with no ability to roll back individual features. Typically the result of infrequent deployments and the absence of feature flags.

- **Deploy fear:** The anxiety that shipping code to production might break the user experience in ways that are difficult or slow to reverse. Structurally caused by the coupling of deploy and release.

- **Friday freeze:** A policy of prohibiting deployments before weekends, instituted as a risk-reduction measure when deploys are high-stakes. A symptom of deploy fear rather than a cure for it.

- **Feature flag (feature toggle):** A runtime conditional whose value is controlled outside the codebase (via config, environment variable, or a flag-management service), used to gate a code path without requiring a code change or redeploy.

- **Default-off / fail-safe default:** A flag design principle where the absent or unknown state of the flag activates the old, known-working code path. The new behavior is opt-in, not opt-out.

- **Release toggle:** A feature flag whose primary purpose is to separate deploy from release — to ship code dark and turn it on explicitly when ready. Contrast with experiment flags, ops flags, and permission flags (introduced at Rung 2).

- **Rollback:** The act of reverting a change. A code rollback means redeploying the previous build (slow, all-or-nothing). A flag-flip rollback means setting a feature flag to off (fast, surgical).

- **CI/CD pipeline (build-to-ship bridge):** The automated system that takes code from a repository, runs tests and builds an artifact, and deploys it to one or more environments. The deploy step is usually present; the release step often is not, being implicit in the deploy.

- **Flag debt:** The accumulation of feature flags whose cleanup has been deferred, leaving dead-looking or confusing conditional code in the codebase.

---

## Going deeper

**Read:**
- Understand the four canonical kinds of feature flags (release toggle, experiment flag, ops flag/kill-switch, permission/entitlement flag) — each has a different lifetime and a different default-off expectation. This is Rung 2.
- Martin Fowler's writing on feature toggles is a widely-cited reference that introduces the taxonomy clearly and discusses the tradeoffs of flag lifetime and coupling. Search for "feature toggles" on martinfowler.com.

**Practice:**
- Find the last feature shipped by your team. Write the deploy narration and the release narration as if the feature had been shipped dark. What would the flag conditional have looked like? What environment variable would you have set? What would "rollback in 30 seconds" have meant?
- Pick a small, self-contained feature currently in development (or in the backlog). Before touching implementation, identify the gating point: the earliest line of code where behavior diverges from the existing path. Write just the conditional — `if FEATURE_X: ... else: ...` — before writing anything else. This is the discipline of designing the flag first.
- Read your team's CI pipeline configuration file. Find the deploy step. Ask: is there a release step? If not, where and how does the release happen? Is it implicit in the deploy? Document your answer.

**Bridge to Rung 2 — Your First Feature Flag:**
The boolean and environment variable approach in this lesson is the conceptual minimum. It works, but it has sharp edges: you cannot target individual users, you cannot do a gradual percentage rollout, you cannot audit who changed the value and when, and changing an environment variable still requires either a restart or a live-reload mechanism. Rung 2 introduces the dedicated flag-management service — the infrastructure that makes flags fast to evaluate, safe to change in real time, targetable by user attribute, and auditable by default. The core concept is the same; the machinery becomes dramatically more capable.

The question Rung 2 answers: if the flag value is not in the code, and not in an environment variable, where does it come from, and how does the running application get it in real time?
