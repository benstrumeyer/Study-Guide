# CI/CD Pipelines: Debugging at Staff Level

> When the conveyor belt lies — a taxonomy of how pipelines fail, the first-fifteen-minutes triage order, how to bisect the search space, the classic nightmare bugs, the false trails that eat afternoons, and when a staff engineer stops root-causing and stabilizes instead.

Debugging a pipeline is not like debugging a program. A program fails *because of its code*; a pipeline fails because of its code, its inputs, its cache, its secrets, the machine it ran on, the clock, the network it touched, or the environment it deployed into — any of which can differ between a run that passed and a run that didn't while *the source stays identical*. That extra dimension is the whole difficulty. This playbook assumes the vocabulary of [the concepts ladder](./concepts.md) — artifact, build-once-promote-many, cache-as-scratch, gates, promotion, GitOps drift, hermeticity, provenance, trust-eroders — and the instruments on [the tools page](./tools.md). The staff skill is not knowing more commands; it is knowing *where to look first and why that order*, and knowing when to stop looking and stabilize.

---

## How this layer fails

The characteristic failure modes of a pipeline are specific, and naming them is half the battle:

- **Input drift, not code drift.** The same commit passed yesterday and fails today because an *input* moved: a dependency floated to a new version, a base image changed under a mutable tag, a toolchain auto-updated, an external endpoint the build reaches now answers differently. The code is innocent; the world moved.
- **Cache corruption and staleness.** A poisoned or stale cache feeds bad inputs into a build, making a broken build look fine or a fine build look broken — and because the cause is invisible in the source, it burns hours.
- **Build-once-promote-many violations.** Somewhere the pipeline *rebuilds* instead of promoting, so production runs an artifact that was never tested. The symptom appears in production; the cause is a rebuild three environments back.
- **Environment/config divergence at the seam.** The artifact is identical across environments (good), but the *config injected at deploy time* differs — a URL, a scaling parameter, a feature target — and the artifact behaves differently because its environment does. "Works in staging, breaks in prod" with a byte-identical artifact is almost always this.
- **Secret and permission failures.** A missing, unmasked, mis-scoped, or fork-exposed credential — the deploy that fails only because a token lacked one permission, or the leak that only shows up when an untrusted pull request runs.
- **Gate gaps and gate theater.** A broken change reaches production because no gate guarded that failure class, a gate passed for reasons unrelated to correctness, or a "required" human approval is rubber-stamped in two seconds.
- **Nondeterminism and flakiness.** A step that fails one run in twenty for reasons unrelated to the change, training everyone to "just re-run it" — which quietly destroys the meaning of green.
- **Reconciler / drift failures (GitOps).** Live state diverges from the declared state, a rollout is stuck mid-converge, or someone changed the environment by hand and the repo no longer describes reality.
- **Provenance gaps.** An artifact of unknown or unverifiable origin advances toward production because nothing checked that it was built by your pipeline from your source.

Notice how many of these are *invisible in the diff*. That is the defining trait of this layer: the failure surfaces far from its cause, and the cause is often not in the code at all.

---

## The triage sequence — the first fifteen minutes

Order matters because it cuts the biggest branches of the search tree first. Work it top to bottom and stop when a step localizes the fault:

1. **Read the verdict, then read the *first* divergence — not the last explosion.** Open the run log and find where the run *first* departed from expectation, not where it finally crashed. Failures are seeded early and surface late; the type error in step nine was seeded by the wrong dependency in step two. *Why first:* it reframes the whole search from "the crash" to "the seed," and the seed is what you actually fix.
2. **Ask: did the code change, or did only the world?** Compare against the last green run. If *this same commit* passed before and fails now, you are almost certainly chasing **input drift or a stale cache**, not a code bug — a completely different investigation. *Why second:* it forks the entire search into "your change" versus "the environment," and getting this fork wrong wastes the most time of any mistake here.
3. **If the world changed, force a cold, cache-disabled run.** This is the fastest way to convict or exonerate the cache. If cold behaves differently from cached, the cache was lying and you fix the *key*, not the symptom. *Why third:* the cache is the highest-probability source-invisible cause, and cold-vs-cached is a cheap, decisive test.
4. **Locate the failure on the belt: build, test, or deploy?** A build failure, a test failure, and a deploy failure are three different worlds. Build → inputs/toolchain/cache. Test → the change or a flake. Deploy → config, secrets, environment, reconciler. *Why fourth:* the stage instantly narrows which instruments are even relevant.
5. **If it's a deploy/prod symptom, verify build-once held before anything else.** Walk digest → version → commit and confirm the *digest* running in the broken environment is byte-identical to what was tested. A matching tag over a differing digest means a silent rebuild — the real bug — and you can stop looking at the code entirely. *Why fifth:* it's the single highest-leverage check for the most dangerous class of pipeline bug, and it's a fast lookup if you instrumented for it.
6. **Then split the artifact from its environment.** If the artifact is provably identical across a working and a broken environment, the fault is in the *injected config* or the environment itself, not the code. *Why last in triage:* by here you've ruled out code, cache, and rebuild, so the remaining suspect is the seam between the artifact and where it runs.

The spine of this order: **cheapest, highest-probability, search-space-halving checks first.** You spend the first fifteen minutes deciding *which world the bug lives in* — your code, the inputs, the cache, the artifact chain, or the environment — before you spend an hour inside any one of them.

---

## Localizing the fault

The core question is always: *how do I cut the search space in half here?* The bisections specific to this domain:

- **Bisect across time (last-green).** Find the last green run of a broken pipeline and the first red one. Everything that changed between them — commits *and* inputs — is your suspect set. If only inputs changed, the code is exonerated in one cut.
- **Bisect across the belt.** Build vs test vs deploy is a three-way cut. Establish which stage owns the failure before diving into any stage's internals; you'd be amazed how often people debug the test stage for a problem the build stage created.
- **Bisect the artifact from the environment.** Deploy the *known-good* artifact to the *broken* environment, or the suspect artifact to a *known-good* environment. If the artifact carries the failure, it's the build; if the failure stays with the environment, it's config or infrastructure. This single swap collapses "is it the thing or the place?" in one move.
- **Bisect cache from source.** Cold run vs cached run. If they diverge, the cache is in your suspect set and the source is (partly) exonerated.
- **Bisect declared from live (GitOps).** Diff what the repo declares against what the reconciler reports live. A gap means out-of-band drift; convergence-but-wrong means the declaration or artifact is at fault. One diff separates two entirely different investigations.
- **Bisect scope on secrets/permissions.** When a deploy fails on access, widen one permission at a time (in a safe context) or compare against a working path's scope. The one permission that unblocks it names the exact gap — then you scope *back* to least privilege deliberately, rather than leaving it wide.

The meta-move: whenever you can construct an A/B where *one variable differs* — same commit / different day, same artifact / different environment, cold / cached, declared / live — you have a bisection, and each one halves the space.

---

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

- **The stale-cache heisenbug.** A build passes or fails for reasons nowhere in the source, and it *changes behavior when you look* because looking often means a fresh run with a different cache state. **Corner it:** force cold, cache-disabled runs to get a stable ground truth, then reintroduce the cache and watch behavior flip. The fix is never "clear the cache" (that's a recurring manual chore that admits defeat) — it's *repairing the cache key* so it invalidates on the input it failed to guard. You've fixed it when a cold and a warm run of the same commit are provably identical.
- **The silent rebuild.** Staging passed, production is broken, and the code is the same — because production ran a *rebuilt* artifact, not the promoted one, and even a floated dependency or a clock-dependent build step made it subtly different from what was tested. **Corner it:** compare *digests*, not version tags. Identical tag, different digest is the smoking gun. The fix is structural — enforce build-once-promote-many so every environment pulls the same digest — and the tell you've succeeded is that "what's in prod?" and "what did we test?" resolve to the same content-addressed thing.
- **The clock/timezone/ordering bug in the build.** A build or test that depends on wall-clock time, date, timezone, or filesystem ordering passes for months and fails at a boundary — midnight UTC, a DST shift, a leap day, a differently-ordered directory listing on a new runner. **Corner it:** suspect anything time- or order-dependent whenever a failure correlates with *when* or *where* it ran rather than *what* changed. The staff move is to make the build hermetic to these — control the clock and ordering as inputs — so the same commit yields the same artifact regardless of when the belt runs it.
- **The flaky gate.** A step fails one run in twenty for reasons unrelated to the change, so the whole org learns to "just re-run it" — and now green means nothing, because a real failure hides indistinguishably among the noise. **Corner it:** measure the flake rate to make it undeniable, then treat the flake as a *bug in the pipeline*, not an annoyance to retry around. Quarantine the flaky check off the release-gating path while you root-cause it, because a flaky step that gates releases is actively training everyone to ignore red. You've won when re-running to get green is no longer a reflex anyone has.
- **The fork-exposed secret.** Everything works until a pull request from an untrusted fork runs pipeline code that can read a secret it should never have seen — a prod-only, attacker-triggered leak that normal runs never reveal. **Corner it:** reason about the *untrusted-input* path explicitly, not the happy path. Assume any workflow reachable by an outside contributor can execute arbitrary code, and verify that secrets are scoped and gated so untrusted runs simply cannot reach them. The fix is architectural (which contexts get which secrets), not a patch to one job.

---

## False trails

Symptoms in this domain that reliably point people at the *wrong* cause:

- **"The test stage is failing, so the tests are wrong."** Often the test stage is faithfully reporting that the *build* handed it a bad artifact. The red is in the test stage; the cause is upstream. Verify what the test stage consumed before you touch a test.
- **"It fails only in CI, so CI is broken / flaky."** Frequently CI is *right* and your laptop is the liar — CI runs in a clean environment with none of your local leftovers, which is exactly why it's trustworthy. "Works on my machine" and "the pipeline is green" are genuinely different claims; when they disagree, suspect your machine first.
- **"Same code, new failure — must be a subtle code bug."** This is the trap that wastes the most time. Same commit failing anew almost always means an *input* moved, not that the code hid a bug for months. Check inputs and cache before you re-read the diff for the tenth time.
- **"Clearing the cache fixed it, so it's fixed."** Clearing the cache treated a symptom and hid the real defect: a cache *key* that fails to invalidate on an input that matters. It will come back. The trail ends at "fixed" but the bug is still loaded.
- **"Prod is broken but staging was green, so a gate failed."** Sometimes the gates did their job on the *tested* artifact and the problem is that prod ran a *different* (rebuilt) artifact, or the same artifact against *different* config. Verify the digest and the injected config before blaming the gate.
- **"The reconciler deployed something bad, so GitOps is the problem."** GitOps faithfully rolled out exactly what the repo *declared*. The reconciler isn't the bug; the *declaration* (or the artifact it named) is. Blaming the mechanism hides the bad merge that caused it.

The unifying lesson: in this domain the symptom's *location* is a notoriously unreliable guide to the cause's *location*, because failures propagate down the belt and across the artifact-to-environment seam. Distrust "it's failing here, so the bug is here."

---

## When to stop debugging

A staff engineer knows that root-causing and stabilizing are different jobs, and that *during an active incident, stabilizing wins.* You stop root-causing and stabilize when:

- **A bad change is live and users are affected.** The clock is running against users, not against your curiosity. **Roll back first** — and because you built the pipeline for this, rollback is cheap: revert to the last-good *digest* (build-once-promote-many means the previous artifact still exists, immutable and ready), or in a GitOps shop *revert the declaration* and let the reconciler converge back. Root-cause after the bleeding stops.
- **The failure is intermittent and blocking everyone.** A flaky gate jamming the whole team's ability to ship is an emergency of its own. Quarantine the flaky check off the release path *now* to unblock delivery, and root-cause it as a tracked bug afterward — a flaky step that gates releases is doing active harm every hour it stays there.
- **You've spent your triage budget without localizing.** If the first fifteen minutes didn't fork the search into a world, and the situation is user-facing, mitigate (roll back, or route around the broken stage) rather than pressing on under pressure where you'll make mistakes.

**Preserve evidence while you stabilize** — this is the part amateurs skip and regret. Before you roll back or clear anything: capture the failing run's *logs*, record the exact *digest and commit* that was live, snapshot the *cache state* and its keys if a cache is implicated, and note the *reconciler's reported state* and any drift. Rolling back a GitOps declaration or clearing a poisoned cache can *destroy the very state that explains the failure*, so you copy it out first. The discipline is: stabilize the system for users, but freeze a forensic snapshot so the post-incident root-cause has something real to work from. A rollback that leaves no evidence buys you tonight's sleep and costs you next week's recurrence.

The staff judgment underneath all of this: your job is not to *understand* the failure as fast as possible — it's to *make shipping boring again* as fast as possible, and understanding is what you do once the belt is safe. Mitigate first, preserve evidence, root-cause second.

---

## See also

- [Tools: the instrument panel](./tools.md) — which instrument answers which question, and each one's blind spot.
- [Concepts ladder](./concepts.md) — the ten rungs this playbook stands on.
- Lessons most relevant to debugging: [L04: the artifact — build once, promote many](./lessons/L04-artifact-build-once-promote-many.md) · [L05: versioning, caching, and a fast pipeline](./lessons/L05-versioning-caching-fast-pipeline.md) · [L09: reproducible, trustworthy pipelines](./lessons/L09-reproducible-trustworthy-pipelines.md)
- Sibling guides: [Incident response](../incident-response/_index.md) · [Release management](../release-management/_index.md) · [SRE reliability engineering](../sre-reliability-engineering/_index.md)
