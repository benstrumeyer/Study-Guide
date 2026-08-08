# Trunk-Based Development in Practice: Small Batches and Continuous Integration

> **The merge debt compounds invisibly**: every day a branch lives apart from trunk, it accrues interest — and unlike credit-card debt, you don't see the bill until the moment you try to pay it all at once.

**Tier:** Advanced  ·  **Lesson handle:** An incremental landing plan for a substantial feature — decomposed into daily-or-smaller trunk increments, each keeping the build green and the trunk releasable, with explicit annotations for where branch-by-abstraction applies and where a feature flag is needed.

---

## Intuition

Picture two approaches to paying off a credit card.

In the first approach, you make one payment a month — you spend freely all month, then sit down on the 30th and write one large check. Some months you have plenty of cash and it's fine. Other months something unexpected happened and the balance has ballooned, and you're scrambling to cover it. Occasionally you miss the due date entirely and the interest penalty is brutal. This is the long-lived branch model: you work freely for weeks, then on merge day you sit down and pay all the accumulated divergence debt at once.

In the second approach, you pay a small amount every single day. Most days the payment is trivial — three dollars, seven dollars. The balance never compounds because you never let it grow. You always know roughly where you stand. There are no surprise bills. This is trunk-based development: you integrate so frequently — daily or more — that divergence never has time to accumulate into something painful.

The analogy holds in a less obvious way, too. With daily payments you build a habit of discipline. You naturally spend a little more carefully because you're settling the account that same evening. Developers who integrate daily naturally scope their changes more carefully because they know each change has to land cleanly tonight. The practice shapes the work.

That shaping is the real payoff. Trunk-based development is not just a branching rule. It is a forcing function that drives smaller, cleaner, better-understood changes — which are independently valuable regardless of the branching policy.

But the analogy also reveals the hard part. Some purchases are unavoidable and large. You can't always pay the rent in daily installments. In software, some features are genuinely substantial: replacing a core subsystem, adding a new authentication provider, overhauling a data model. You cannot finish those in a day. So the central skill of trunk-based development — the one this lesson teaches — is learning how to decompose large work into a sequence of small, independently safe landings, each of which keeps the trunk green and releasable, even while the feature as a whole is incomplete.

---

## What's actually happening

### The three commitments

Trunk-based development rests on three mutually reinforcing commitments. Violate any one of them and the system degrades toward the long-lived-branch problems it was designed to avoid.

**Commitment one: small changes.** Each unit of work that lands on trunk is small enough that a reviewer can hold it in their head, an automated suite can verify it quickly, and a rollback is cheap if needed. "Small" is not a line count — a ten-line migration can be large, a hundred-line refactor can be small. Smallness is about conceptual scope and risk surface. A change is small if it does one thing, if the diff tells a coherent story, and if it leaves the system in a valid state when it lands.

**Commitment two: constant integration.** Every developer integrates their work to trunk at least once per day, ideally more. This is not a soft suggestion. It is the mechanism by which the divergence math from rung 4 is kept favorable. When you integrate once a day, your branch is at most a few hours old when it merges. The set of changes trunk has accumulated since you branched is small. The probability of a conflict is low. The conflict, if it exists, is small. You resolve it immediately, while the context is fresh, rather than two weeks later when you've forgotten what you were even doing.

**Commitment three: always-releasable trunk.** At any point in time, the code on trunk could be deployed to production. Not "probably could" — definitively could. Trunk is not a staging area for incomplete features; it is a perpetually shippable artifact. This commitment is what makes continuous deployment possible, what allows a hotfix to ship in minutes rather than waiting for the next scheduled release, and what forces incomplete work to be hidden rather than left half-assembled in user-visible paths.

These three commitments are not independent. Small changes make constant integration feasible because there is always something small enough to finish in a day. Constant integration keeps trunks releasable because no single day's changes are large enough to destabilize it. Always-releasable trunk makes it safe to integrate constantly because landing on trunk is a low-stakes event.

### The mechanism: divergence math

Rung 4 established that merge pain scales with divergence. Divergence is a function of two variables: the rate of change on the target branch, and the time since you branched from it. Trunk-based development attacks the time variable directly. When a branch lives for less than a day, divergence is bounded by however much trunk moved in those hours — typically a modest number of commits, rarely touching the same files.

This matters more than it might seem. Merge conflicts are not uniformly distributed. They cluster around high-traffic files — the ones everyone touches. In a long-lived branch environment, those files are almost guaranteed to conflict after two weeks. In trunk-based development, the window is so short that most days those files haven't moved at all since you branched. The rare days they have, the conflict is a handful of lines rather than a wall.

There is a subtler benefit. The real risk in merging is not textual conflict — it's semantic conflict. Rung 5 covered this: code that merges cleanly but breaks behavior. Semantic conflicts are hard to detect even with good tests, and they compound when multiple long-lived branches are merged in sequence. Trunk-based development shrinks the semantic surface the same way it shrinks the textual surface. When you're integrating daily, the behavioral assumptions baked into your changes are hours old, not weeks old. The semantic gap between your model and trunk's model is small.

The colloquial name for what trunk-based development prevents is "merge hell" — the state where two branches have diverged so far that merging them is an open-ended engineering project. Merge hell cannot form in a properly run trunk-based system because the conditions that create it (time + divergence) are structurally prevented.

```mermaid
flowchart LR
    subgraph Long-lived branch
        L1["Day 1<br/>divergence: tiny"] --> L2["Day 5<br/>divergence: small"] --> L3["Day 10<br/>divergence: large"] --> L4["Day 14<br/>merge day<br/>divergence: huge"]
    end
    subgraph Trunk-based
        T1["Day 1<br/>integrate, resets"] --> T2["Day 2<br/>integrate, resets"] --> T3["Day 3<br/>integrate, resets"] --> T4["Day 14<br/>integrate, resets"]
    end
```
*Divergence compounds when it's paid off once at the end; it never accumulates when it's paid off daily.*

### CI as the non-negotiable enabler

None of the three commitments is enforceable without a fast, trusted continuous integration system. This is the most underappreciated prerequisite for trunk-based development, and it is the most common reason trunk-based attempts fail in practice.

Here is what CI does in a trunk-based system: it takes the risk that in a traditional model was concentrated in rare, large, manual merge events and spreads it across constant, tiny, automated checks. Every commit to trunk triggers a build. If the build fails, the team stops and fixes it before anything else. Trunk is only green when every commit passes. The green build is not a milestone — it is the normal, continuous state.

For this to work, the CI pipeline must meet two requirements that are easy to state and hard to achieve.

First, it must be fast. If your pipeline takes forty-five minutes, developers will not wait for it before pushing their next change. They'll queue up work, batch it, and you've effectively re-created the long-lived branch problem in a different form. The target is a pipeline short enough that a developer can push, watch the result, and respond within the time they'd naturally spend on something else — roughly ten to fifteen minutes for the core suite. Achieving this often requires significant investment: parallelization, test sharding, smart change detection, fast-failing on the most likely failure modes.

Second, it must be trusted. A flaky test suite — one that fails intermittently for reasons unrelated to the code change — destroys the entire system. When tests fail randomly, developers learn to re-run rather than investigate. They start merging despite red signals. Trunk-green stops meaning anything. The green build is only a meaningful signal if a red build reliably indicates a real problem. Maintaining that reliability requires treating flaky tests as production incidents: fix them or delete them immediately.

When CI is fast and trusted, the risk profile of trunk-based development is excellent. Each individual integration event is tiny, automated, and fast to catch. When something breaks, it broke within the last commit, which was small, and the author is still at their desk. Compare this to discovering a regression during a quarterly release from a three-week-old branch: the author has long since moved on, the diff is enormous, and the cause is buried somewhere in thousands of lines.

### The hard problem: landing large work

The three commitments work cleanly for small features. The challenge is large work: a feature that genuinely takes weeks to build. This is where trunk-based development is most often misapplied or abandoned.

The naive failure mode is to declare "we do trunk-based development" while running a two-week branch for the large feature. This is not trunk-based development. It is long-lived branching with a different name. The divergence accumulates the same way. The merge day is the same size. Nothing has changed except the terminology.

The correct answer is that large work must be decomposed. Not decomposed as an afterthought — decomposed as a prerequisite to starting. Before writing code, you answer: what sequence of individually-safe steps gets me from the current state to the finished feature, each step landing on trunk without breaking anything? The incremental landing plan is the artifact this lesson asks you to produce.

Two techniques carry most of the weight here.

### Branch by abstraction

Branch by abstraction is the technique for replacing one implementation with another on a running, always-releasable system. It applies whenever you have existing code doing something (the old implementation) and you want to replace it with new code doing the same thing differently — and you cannot do it in one commit.

The pattern has four moves, each landing independently on trunk:

**Move one: introduce a seam.** Wrap the existing implementation behind an interface, abstract class, or indirection layer. The indirection does nothing yet — it just delegates to the old code. Trunk is green. Nothing has changed from the user's perspective.

**Move two: build the new implementation behind the seam.** Write the new code, but don't route anything to it yet. You can land this incrementally over multiple commits. Each commit adds a piece of the new implementation. Trunk stays green because the new code isn't called anywhere in the live path. The old code keeps running. This is dark code — it exists in the codebase but has no live effect.

**Move three: switch.** Route one or more callers to the new implementation. This is the keystone commit — the moment the new path goes live. In a well-prepared branch-by-abstraction, this commit should be small: it's just a routing change. The risk is contained because the seam exists, the new implementation has been in the codebase and tested for days, and rolling back is as simple as switching the routing back.

**Move four: remove the old implementation.** Once you're confident the new path is correct, delete the old code and the indirection layer. Trunk is now fully migrated.

The power of branch by abstraction is that it turns a high-risk big-bang replacement into a sequence of low-risk incremental landings. Each move is individually small and leaves trunk in a valid state. The migration lives on trunk the whole time — there is no long-lived branch accumulating divergence.

```mermaid
flowchart TD
    subgraph M1["Move 1: introduce seam"]
        C1[Caller] --> S1["Seam"] --> O1[Old implementation]
    end
    subgraph M2["Move 2: build new behind seam"]
        C2[Caller] --> S2["Seam"] --> O2[Old implementation]
        S2 -.->|not routed yet| N2["New implementation<br/>(dark code)"]
    end
    subgraph M3["Move 3: switch, keystone commit"]
        C3[Caller] --> S3["Seam"] --> N3[New implementation]
        S3 -.->|kept for rollback| O3[Old implementation]
    end
    subgraph M4["Move 4: remove old"]
        C4[Caller] --> S4["Seam"] --> N4[New implementation]
    end
```
*The seam lets the caller's route be switched with a one-line change, so the risky moment is small even though the migration behind it isn't.*

A concrete example helps. Suppose you're replacing a synchronous in-process job-processing system with an asynchronous queue. Move one: extract a `JobDispatcher` interface that wraps the current synchronous dispatch call. Move two: write the queue-backed implementation of `JobDispatcher` — this can take several days of commits, none of which affect live behavior. Move three: swap the concrete implementation to the queue-backed one (possibly behind a feature flag for safety, but potentially directly if the new implementation is well-tested). Move four: delete the synchronous implementation and the indirection interface.

Each of these four moves lands on trunk. None of them individually makes trunk un-releasable. The total migration, which might have warranted a two-week branch in a traditional model, is now a series of daily commits spanning the same two weeks — but trunk never breaks, any increment is independently rollbackable, and the team can ship other work in parallel without waiting for your branch to land.

### Splitting into independently safe increments

Branch-by-abstraction handles the structural replacement pattern. The more general skill is learning to decompose any large feature into a sequence of independently safe increments.

An increment is independently safe when: it leaves all existing tests passing, it does not expose any incomplete user-visible behavior without hiding it behind a flag or dead code path, and it makes forward progress toward the finished feature. Every increment must satisfy all three conditions.

This decomposition is genuinely difficult. It requires thinking about the feature differently than you would if you were just going to branch for two weeks. You have to understand the dependency order of the work — which pieces must exist before other pieces can land. You have to identify the points where incomplete work would be user-visible, and plan flags or seams to hide them. You have to distinguish preparatory work (adding data model fields, writing tests, extracting interfaces) from the behavioral changes that expose the feature.

A useful mental model: think of your incremental plan as having three categories of commit.

*Preparatory commits* change the shape of the code without changing its behavior. They add the seam, add the schema migration, add the helper functions, add the test fixtures. These land early and are the lowest risk. They also make subsequent increments easier because the groundwork is laid.

*Implementation commits* build the new behavior — but behind the seam, untriggered in the live path. These are dark code. They can be substantial, and they can land over multiple days. Because they're unreachable in production, they don't affect releasability.

*Activation commits* are the keystone commits that route real traffic or real users to the new code path. These are the highest-risk individual commits — not because they're large (they shouldn't be, if preparation was thorough), but because they change live behavior. This is often where a feature flag lives: the activation is gated by a flag, so you can enable it for internal users first, watch for problems, and expand incrementally.

### Keeping incomplete work invisible, not unmerged

This is the philosophical center of trunk-based development, and the thing that most surprises developers coming from a long-lived branch background.

In the long-lived branch model, incomplete work stays invisible by staying off trunk. You don't merge until it's done. Trunk never sees half-finished work.

In trunk-based development, incomplete work stays invisible by being unreachable in the live path — even though it lives on trunk. The code is there. It's even being integrated continuously. But it doesn't affect any user because it's either dark code with no callers, or behind a flag that's off in production.

This distinction matters because keeping work off trunk until it's done is what creates divergence. Keeping work on trunk but invisible is what eliminates divergence while still shipping safely.

Dark code — code that exists on trunk but is unreachable in production — carries some risk. If a developer accidentally adds a call to a half-finished function, things break. The mitigation is tests: the dark code should have its own tests that run in CI, so any accidental wiring is caught immediately. And the flag approach — rung 8's subject — is more explicit: the code is reachable but only when a flag is enabled, and you don't enable it in production until you're ready.

The term "keystone commit" is useful here. In architecture, the keystone is the last stone placed in an arch — the one that locks all the others into place and makes the structure self-supporting. In an incremental landing plan, the keystone commit is the one that makes the feature live: the routing switch, the flag enable, the final activation. Everything before it is preparatory. Everything after it is cleanup.

```mermaid
stateDiagram-v2
    [*] --> Preparatory
    Preparatory --> DarkCode : implementation commits land, unreachable in prod
    DarkCode --> Activated : keystone commit flips the switch
    Activated --> Cleanup : confidence high, old path removed
    Cleanup --> [*]
    note right of DarkCode
        Trunk stays green and releasable in every one of these states
    end note
```
*Nothing here needs a branch to hide in — invisibility comes from the state the code is in, not from where it lives.*

### Short-lived branches as a light variant

Pure trunk-based development means committing directly to trunk. Many teams operate a light variant: short-lived branches that live less than a day, created for the sole purpose of running CI before landing, and merged (often via a fast-forward or squash) before end of day.

This variant satisfies the divergence constraint — a branch that lives four hours and is merged before the end of the working day accumulates almost no divergence. It adds the benefit of a pre-merge CI check on an isolated branch, and it allows for a lightweight PR-based code review even within a trunk-based discipline.

The risk is definitional drift. "Short-lived branch" must mean what it says. Teams that allow short-lived branches often find the definition softens over time: "well, this one needs a bit more work, I'll merge it tomorrow." Then the day after. Short-lived branches become long-lived branches. The enforcement mechanism is social and tooling-based: teams that use short-lived branches often set hard automation that flags or blocks branches older than 24 hours.

Whether the team commits straight to trunk or uses sub-day branches is largely a matter of team culture and comfort. The integration frequency constraint — daily or more — applies either way.

---

## The workflow (copy this)

Use this sequence every time you start work on a feature substantial enough that you can't finish it in one sitting.

**Step 1 — Decompose before you code.** Before writing a single line, produce the incremental landing plan (the artifact below). List every increment. For each increment, identify: what it lands, how it keeps trunk green, and whether any user-visible behavior is exposed (if yes, how is it hidden). If you cannot write this plan without hand-waving, the decomposition is not complete. Keep decomposing.

**Step 2 — Identify seam opportunities.** Find the places where branch-by-abstraction applies: anywhere you're replacing an existing implementation, swapping a dependency, or routing callers to new code. Mark those in your plan as four-move sequences: introduce seam / build new behind seam / switch / remove old.

**Step 3 — Identify activation points.** Find the commits where incomplete work would become user-visible without hiding. Those are your activation points. Decide whether each one is safe to land directly (because nothing user-facing changes) or needs a flag. Mark them in your plan.

**Step 4 — Execute one increment per session.** Sit down with the goal of landing exactly one increment — one coherent, independently safe chunk of work. Write the code. Write or update the tests. Verify locally that nothing breaks. Push.

**Step 5 — Integrate before leaving.** Before you stop working for the day — before you go to lunch, before you close the laptop — your work is on trunk. Not "mostly done and I'll finish tomorrow morning." On trunk, green, releasable. If you cannot finish the current increment today, scope it down until you can. If you truly cannot scope it down, the decomposition in step 1 was wrong — revisit it.

**Step 6 — Watch CI.** After pushing, watch the pipeline. If it goes red, stop everything and fix it immediately. A red trunk is a team emergency, not a personal annoyance. The five minutes you spend fixing it now saves everyone else the overhead of working around a broken build.

**Step 7 — Pull before every session.** Every time you sit down to work, pull trunk first. You want the smallest possible gap between your branch point and your current work.

**Step 8 — Never let a branch outlive a day.** If you are using short-lived branches, they must merge today. If a branch is going to slip past end of day, it is not a short-lived branch — it is a long-lived branch with aspirations. Merge what you have (even if it's just preparatory work) and replan.

---

## Produce the artifact

The output of this lesson is an incremental landing plan for a substantial feature. Below is the template. Fill it in for a real feature you are currently working on or a representative hypothetical. The example in the template is a payment-method overhaul (replacing a direct Stripe integration with an abstracted payment-provider layer), but substitute whatever makes the work concrete for you.

```
# Incremental Landing Plan
## Feature: [Name your feature]
## Target: [What the feature does when fully complete]
## Estimated total duration: [N days of increments]

---

### Why this can't land in one commit
[One paragraph: what makes this large, and why a single commit would break trunk
or expose incomplete work. Be specific.]

---

### Increment table

| # | Description | Type | Trunk green? | Releasable? | Technique / note |
|---|-------------|------|--------------|-------------|------------------|
| 1 | Extract `PaymentProvider` interface, delegate existing Stripe calls through it | Preparatory / seam intro | Yes — behavior unchanged | Yes | Branch-by-abstraction, move 1 |
| 2 | Add `StripePaymentProvider` concrete class implementing the interface | Preparatory / new impl | Yes — not yet wired to callers | Yes | Branch-by-abstraction, move 2a |
| 3 | Add `BraintreePaymentProvider` stub with unit tests (no live callers) | Dark code | Yes — unreachable in prod | Yes | Branch-by-abstraction, move 2b |
| 4 | Implement charge flow in `BraintreePaymentProvider`; all unit tests green | Dark code | Yes — unreachable in prod | Yes | Branch-by-abstraction, move 2c |
| 5 | Implement refund and dispute flows in `BraintreePaymentProvider` | Dark code | Yes — unreachable in prod | Yes | Branch-by-abstraction, move 2d |
| 6 | Add `PAYMENT_PROVIDER` feature flag, default=stripe; wire flag to provider selection | Activation setup | Yes — flag off, existing path unchanged | Yes | Flag gating the keystone |
| 7 | **Keystone commit:** enable `PAYMENT_PROVIDER=braintree` for internal users only | Activation (partial) | Yes — live for internal only | Yes (internal users) | Monitor, validate, stay on flag |
| 8 | Expand `PAYMENT_PROVIDER=braintree` to 10% of users | Activation (progressive) | Yes | Yes | Observe error rates, p99 latency |
| 9 | Roll out to 100%; remove `PAYMENT_PROVIDER` flag | Cleanup / activation complete | Yes | Yes | Flag removal; sets up next step |
| 10 | Remove `StripePaymentProvider` and the old direct Stripe calls | Cleanup / remove old | Yes — old code is dead | Yes | Branch-by-abstraction, move 4 |

---

### Seam locations
[List the interfaces, abstract classes, or indirection points you introduce and where they live in the codebase.]

- `PaymentProvider` interface — `src/payments/PaymentProvider.ts`
- Injected into `OrderService` via constructor (not imported directly)

---

### Flag locations
[List each feature flag, where it's read, what it gates, and when it gets cleaned up.]

- `PAYMENT_PROVIDER` — read in `PaymentProviderFactory.create()`; gates which concrete provider is instantiated; removed after 100% rollout and one release cycle of clean metrics.

---

### Definition of "trunk green" for this feature
[What does your CI need to check to call trunk green while this work is in progress?]

- All existing payment tests pass (no regressions in Stripe path)
- Unit tests for new provider pass
- Integration tests run against Braintree sandbox on activation increments
- No TypeScript errors, no lint failures

---

### Rollback plan per keystone increment
[For each activation commit: how do you roll back if it goes wrong?]

- Increment 7: flip `PAYMENT_PROVIDER` flag back to `stripe` for internal users. No code change required.
- Increment 8: reduce flag percentage to 0. No code change required.
- Increment 9: flag is already removed but old code still exists — if needed, revert the cleanup commit and re-enable.
- Increment 10: standard git revert on the cleanup commit.
```

When you have filled this in for a real feature, read it aloud to yourself. If any increment leaves trunk in a state you would not be comfortable deploying to production, the plan is not done. Identify the problem and add the preparatory work to fix it.

---

## Pitfalls

**Pitfall 1: "Trunk-based" with a slow or flaky CI pipeline nobody trusts.**

The tell: the team claims trunk-based development but CI takes 40+ minutes, or the build fails regularly on tests unrelated to the change, and people have learned to merge despite red signals.

Fix: Trunk-based development without fast, trusted CI is not trunk-based development — it is a fast accumulation of undetected regressions. Fix the CI first. Parallelize the suite. Delete or fix flaky tests; treat them as production incidents. If you cannot fix CI right now, be honest: you are operating a long-lived branch model, and the first priority is CI improvement before changing the branching policy.

---

**Pitfall 2: Landing a half-finished feature unflagged and breaking users.**

The tell: a developer lands a partial implementation of a user-visible feature because "it's mostly done" and "I'll finish it tomorrow." Users see a broken UI element, a non-functional form, or an error from an unimplemented handler.

Fix: Incomplete user-visible behavior must be hidden before it lands on trunk. Either the code path is unreachable (no caller routes to it), or it is behind a flag that is off in production. "Mostly done" is not a sufficient condition for landing. The question is not "is this mostly done?" but "can trunk be deployed to production right now?" If yes, land it. If no, do not land it.

---

**Pitfall 3: Increments that individually land but leave trunk un-releasable in aggregate.**

The tell: each commit technically passes CI, but the combined effect of the last three commits has left trunk in a state where a feature is half-assembled, or a database migration has run but the code that depends on it hasn't landed yet, or an interface exists but no implementation does.

Fix: The unit of releasability is not the individual commit in isolation — it is trunk at the tip of every commit. After each commit, ask: if we deployed this exact SHA right now, would it work? This catches migration/code ordering issues (always deploy code that handles both old and new schema before running the migration) and interface/implementation mismatches (never introduce a call to something that doesn't exist yet).

---

**Pitfall 4: Treating short-lived branches as long-lived by sneaking past "daily."**

The tell: A branch named `feature/user-auth-refactor` was created on Monday. It is now Thursday. There are open comments in the PR saying "I'll address these tomorrow." The author's plan is to merge it "by end of week."

Fix: Short-lived branches must merge today. If the branch is not ready to merge today, it has already failed the short-lived constraint. The response is not to wait until it's ready — it's to land what is ready (even if it's purely preparatory), delete the branch, and replan the remaining work as new increments. Automating this with a hard branch-age limit (alerting or blocking on branches older than 24 hours) turns a social norm into an enforced policy.

---

**Pitfall 5: Big-bang replacement instead of branch-by-abstraction.**

The tell: a developer wants to replace subsystem A with subsystem B. They spend two weeks on a branch building B. On merge day, they delete all of A and replace it with B in a single enormous diff. Code review takes a day. Conflicts are extensive. Something in the old system's behavior is missing in the new one, discovered only in production.

Fix: Any replacement that takes more than a day should use branch-by-abstraction. The seam makes the migration incremental, each step reversible, and the final switch small and well-tested. The additional setup cost of introducing the seam (usually a few hours) is paid back many times over in reduced merge risk, faster code review, and ability to keep shipping other work in parallel.

---

**Pitfall 6: No automated tests, so "trunk green" is a lie.**

The tell: CI passes because it builds successfully, but there are no meaningful test assertions. Every commit is "green" regardless of whether the behavior is correct. Regressions accumulate silently.

Fix: A green build only means something when the test suite actually asserts meaningful behavior. Trunk-based development raises the stakes on test quality because green is used as a proxy for releasable. If your tests don't catch regressions, "always-releasable trunk" is an aspiration, not a reality. This doesn't mean 100% coverage — it means the behaviors you care about most have tests that fail when those behaviors break.

---

## Terms used

- **Trunk-based development** — A branching discipline in which developers integrate to the main branch (trunk) at least once per day, trunk is always releasable, and long-lived feature branches are avoided entirely.

- **Trunk** — The main integration branch, known variously as `main`, `master`, or `trunk`. In trunk-based development, this is the single source of truth for the releasable state of the software.

- **Small batch** — A unit of work small enough to be completed, reviewed, and integrated within a single day, ideally shorter. Smallness is about conceptual scope and risk surface, not just line count.

- **Continuous integration** — The practice of integrating every developer's work to a shared branch frequently (at minimum daily), with automated build and test verification on each integration. Note: CI in this lesson refers to the practice, not merely the tooling.

- **Releasable trunk** — The property that the current tip of trunk could be deployed to production at any moment. Not "probably could" — definitively could, as verified by passing CI.

- **Green build** — The state where all automated checks (compile, lint, tests) pass on a given commit. In trunk-based development, trunk is expected to be in this state continuously.

- **Branch by abstraction** — A technique for replacing one implementation with another on a live, always-releasable codebase. The four moves: introduce a seam (interface/indirection), build the new implementation behind the seam (dark code), switch callers to the new implementation (keystone commit), remove the old implementation.

- **Short-lived branch** — A branch that is created for a single increment of work and merged to trunk within the same working day, typically within a few hours. Distinguished from a long-lived branch by the hard constraint on lifetime, not by intention.

- **Integration frequency** — How often a developer's local work is merged into the shared branch. In trunk-based development, the minimum is once per day; the goal is continuous.

- **Dark code** — Code that exists in the codebase and is deployed to production but is unreachable in the live execution path. Not triggered by any real user action. Used in branch-by-abstraction to build new implementations on trunk before activating them, and more formally managed with feature flags (rung 8).

- **Keystone commit** — The commit in an incremental landing plan that activates previously dark code, making a new behavior live for real users. Analogous to the architectural keystone that locks an arch: everything prior is preparatory, this commit makes the feature load-bearing.

- **CI gate** — An automated check (build, test suite, lint) that runs on every commit or pull request and blocks merging if it fails. In trunk-based development, the CI gate's pass/fail is the definition of whether trunk is green.

- **Divergence** — The measure of how far a branch has moved away from trunk since branching. Quantified by the number of commits or file changes on each side that the other side doesn't have. Merge pain scales with divergence.

---

## Going deeper

**Read:**
- *Continuous Delivery* by Jez Humble and David Farley — the foundational text on always-releasable software, with extended treatment of deployment pipelines and the relationship between integration frequency and delivery risk.
- *Accelerate* by Nicole Forsgren, Jez Humble, and Gene Kim — DORA research quantifying the relationship between trunk-based development, integration frequency, and elite software delivery performance. The data behind the practice.
- The trunkbaseddevelopment.com site (by Paul Hammant) is a dense, free reference on the practice with detailed treatment of branch-by-abstraction and the short-lived branch variant.

**Practice:**
- Take a non-trivial module in your codebase that you've been meaning to rewrite or replace. Write an incremental landing plan using the artifact template in this lesson. Don't execute it yet — just write the plan. Notice where the hard decomposition problems are. That difficulty is the practice.
- Find one place in your codebase where you could apply branch-by-abstraction to a small swap (a logger, a caching layer, a serialization dependency). Execute all four moves over a week of commits, each landing on trunk. This builds the muscle memory before you need it on a larger migration.
- If your team's CI pipeline is over fifteen minutes, profile it. Find the three slowest test stages. Investigate whether they can be parallelized, cached, or split into required vs optional checks.

**Bridge to rung 8:**
This lesson introduced dark code and mentioned feature flags in passing. The incremental landing plan template above shows a flag gating the keystone commit — but treating flags as one-line notes in a landing plan understates both their power and their cost. Rung 8 is entirely about feature flags: how they decouple the act of deploying code from the act of releasing a feature to users, the different flag types (release toggles, ops toggles, experiment toggles, permissioning toggles), and the carrying cost of flag inventory — because flags are not free, they accumulate as debt, and a codebase with fifty unretired flags from three years ago has a serious maintenance problem. The technique that makes trunk-based development viable for genuinely large, long-running features is the feature flag, and rung 8 teaches you to use it deliberately rather than reactively.
