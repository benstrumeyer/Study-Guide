---
tags: [git, workflow, trunk-based-development, debugging, team]
---

# Git Workflow: Debugging at Staff Level

> Most "Git problems" are not Git problems — they are workflow failures wearing a Git costume. This is the playbook for diagnosing when a team's shared-history machine is malfunctioning, in what order to look, and when to stop root-causing and stabilize the trunk instead.

The bugs at this layer are rarely a broken command. They are a teammate's commit that vanished, a trunk that has been red for two days, a "clean" merge that shipped a broken build, or a hundred stale feature flags nobody dares remove. Debugging here means reading the *social and mechanical system* — who integrated what, when, against which base — not just the diff in front of you. What follows assumes you own the tools on the [instrument panel](./tools.md); this is how you point them at a failure.

---

## How this layer fails

The characteristic failure modes of team Git workflow — the ones specific to *this* domain, not generic bugs:

- **The lost commit.** Someone's work is simply *gone* from the trunk. Almost always the fingerprint of a force-push over diverged history, or a bad conflict resolution that silently chose one side and dropped the other. The commit usually still exists in the reflog or a stale remote-tracking branch — it was orphaned, not destroyed — but the team experiences it as data loss.
- **The clean merge that broke the build.** No conflict markers, a green-looking merge, and a broken trunk. This is the *semantic conflict*: two changes that don't touch the same lines but break each other's meaning — a function renamed on one branch, a new call to the old name added on another. Git is textual; it cannot see this. It is the single most dangerous failure mode in the whole domain precisely because nothing warns you.
- **The persistently red trunk.** The build has been failing for hours or days and people have started working around it — merging on top of red, ignoring the badge. In trunk-based development this is not an inconvenience; it is the core discipline collapsing. Every commit landed on a red trunk compounds the problem and hides which change is actually at fault.
- **The unreviewable PR.** A 2,000-line change that got a rubber-stamp "LGTM" because no human could hold it. The bug it contains was never really reviewed; the gate was open. This is a *process* failure that only surfaces later, as a production incident whose PR "was reviewed."
- **The long-lived branch's merge-hell.** A branch that drifted from trunk for two weeks now cannot be integrated without days of conflict resolution, and each resolution risks introducing new semantic breaks. The failure was *created* the day the branch was allowed to live that long; the pain is just deferred and compounded.
- **Flag-combinatorics bugs.** A bug that appears only when flag A is on *and* flag B is off *and* the user is in cohort C — a path no test exercised because N flags create up to 2^N combinations. The code "works" in every configuration anyone checked and fails in the one nobody did.
- **The rebase that stranded collaborators.** Someone rebased a *shared* branch, rewriting hashes that teammates had already based work on. Now everyone's local history and the remote disagree, and naive pulls produce duplicated commits and tangled graphs across the whole team.

Notice the through-line: nearly every one is a *divergence* or a *coupling* problem — two histories, or two changes, that drifted apart or were wrongly assumed independent. That is the lens.

---

## The triage sequence

When something is wrong with the shared history, the first fifteen minutes have an order, and the order is chosen to answer the cheapest, most disqualifying questions first.

1. **First: read the state, don't act on it.** `git fetch` and look at ahead/behind/diverged before touching anything. The most destructive workflow mistakes happen when someone *reacts* to a rejected push or a weird graph by force-pushing or hard-resetting before they understand what state they are in. Establish ground truth first. *Why first:* every subsequent decision depends on knowing whether history diverged, and acting blind is how a recoverable situation becomes real data loss.
2. **Second: is the trunk red, and since when?** Look at CI on the trunk before you look at anyone's branch. If the trunk itself is broken, that is the emergency — everything built on top of it is suspect, and individual-branch debugging is premature. Find the commit where green turned red. *Why second:* a red trunk poisons every diagnosis downstream; you cannot trust any branch's CI while its base is broken.
3. **Third: did this merge *clean but wrong*, or did it conflict?** If there were no conflict markers but the build broke, you are hunting a *semantic* conflict, and the culprit is the interaction between two changes, not either one alone. If it conflicted and someone resolved it, suspect the resolution dropped a side. *Why third:* this fork determines your entire search strategy — a semantic conflict needs the *pair* of commits, a bad resolution needs the *one* merge commit.
4. **Fourth: whose history, and is it shared?** Before any repair that rewrites history, determine whether the affected commits are private to one person or already shared. *Why fourth:* the safe repair for private history (rebase, reset) is *catastrophic* on shared history — it strands everyone. This question gates whether you can fix it alone or must coordinate.

The order is cheapest-and-most-disqualifying-first: you read state before acting (cheap, prevents catastrophe), check the trunk before branches (disqualifies whole subtrees), classify the failure before hunting (picks your tool), and check shared-ness before repairing (picks your blast radius).

---

## Localizing the fault

The core question is always *how do I cut the search space in half* — and this domain has sharp, specific bisection strategies.

- **Bisect the commit range for a regression.** The canonical move: `git bisect` between a known-good and known-bad commit turns "which of 300 commits" into a handful of tests, and `git bisect run <script>` automates it entirely. This is *only* fast if commits were atomic and green at each step — a history of thousand-line dumps makes each bisect step ambiguous and can point you at the wrong commit. When bisect is unreliable, that unreliability is itself a diagnosis: your history hygiene is the deeper bug.
- **Bisect the *pair*, not the commit, for a semantic conflict.** A clean merge that broke the build usually breaks because of *two* commits that were individually green. Standard bisect assumes a single culprit and can mislead you. The move is to test each parent of the merge *in isolation* — if both parents are green and only the merge is red, you have confirmed a semantic conflict, and now you diff the two changes looking for a shared symbol one renamed and the other still calls.
- **Bisect the flag space for a combinatoric bug.** When a bug appears only in some configurations, hold the code fixed and bisect the *flag combinations*: toggle one flag at a time from a known-good configuration until the bug appears. The flag whose flip reproduces it is your seam.
- **Narrow "when did the commit vanish" with the reflog and remote-tracking branches.** A lost commit is rarely destroyed; it is orphaned. The reflog records where branch tips *used to point*, and a stale `origin/*` snapshot from before someone's force-push may still hold the dropped commit. You are bisecting *time*, not commits — find the last moment the commit was reachable.
- **Localize a bad conflict resolution by re-reading the merge with the base.** With `diff3` output you can reconstruct what each side intended (base → ours, base → theirs) and see which intent the resolution silently dropped. The dropped side is your fault.

---

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each.

**The semantic conflict (the clean-merge heisenbug).** Two changes merge with zero markers and break each other — the domain's signature bug, because *nothing warns you*. You corner it by refusing to trust "no conflicts" as "safe": you test each merge parent in isolation to confirm both were green, then diff the two changes for a shared contract one side changed and the other still depends on (a renamed symbol, a changed signature, an altered invariant). The real fix is upstream — fast CI and small, frequent integration shrink the window in which two changes can silently diverge, so the semantic conflict has less room to form. You cannot make Git see meaning; you can only shorten the fuse.

**The lost commit after a force-push.** A teammate's work is gone from the trunk. You corner it by treating it as *orphaned, not deleted*: check the reflog for where the tip pointed before the force-push, check whether anyone still has a local branch or stale remote-tracking snapshot holding the commit, and recover it from there. The lesson you install afterward is that `--force-with-lease` (which refuses to clobber commits the pusher hasn't seen) should have been the only force allowed, and that shared branches should be protected against force-push entirely.

**The two-week branch's merge-hell.** A long-lived branch cannot be integrated without days of conflict resolution, and every resolution risks a new semantic break. You cannot "debug" your way out cleanly — the bug was created by letting it diverge. You corner it by *stopping the bleeding first* (freeze the branch, rebase or merge trunk in *now* before it drifts further) and then decomposing the integration into a sequence of small, individually-testable merges rather than one heroic all-at-once resolution. The permanent fix is the discipline that prevents it: collapse branch lifetime toward hours so divergence never accumulates.

**The flag-combinatorics bug.** A failure that only appears in one untested combination of flags and cohorts. You corner it by reconstructing the *exact* runtime configuration from the incident — which flags were on, which cohort — then reproducing it deterministically by pinning those flags, because the bug is invisible in every other configuration. The deeper fix is inventory hygiene: fewer live flags means fewer combinations, so aggressively retiring stale flags is a *debugging* investment, not just tidiness.

**The stranded-team rebase.** Someone rebased a shared branch; now everyone's history disagrees with the remote and naive pulls duplicate commits. You corner it by *coordinating*, not by everyone independently thrashing: agree on the single canonical history, have everyone reset their local branch to it in a controlled way, and communicate clearly so no one force-pushes their stale version back over it. This is the same protocol as an intentional shared-history rewrite, run in reverse to clean up an accidental one.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The merge is broken" → blaming the merge.** A clean merge that breaks the build was almost never *caused* by the merge mechanics; it was caused by two changes that were semantically incompatible before they ever met. Staring at the merge commit for a bug in *its* logic wastes the first hour. Look at the two parents' *interaction*, not the merge itself.
- **"My push was rejected, Git is broken" → force-pushing.** A rejected push is Git *correctly* protecting a teammate's commit you haven't seen. The reflexive `--force` "fix" is what actually causes the lost-commit incident three paragraphs up. The rejection is the system working, not failing.
- **"The conflict is resolved, no markers left" → shipping it.** "No markers" means the *text* is reconciled, never that the result is correct. Treating marker-absence as done is exactly how a resolution that dropped a real change sails through. The only valid definition of resolved is *builds and passes tests*.
- **"CI is flaky, just re-run it" → ignoring a real intermittent bug.** Sometimes the red *is* flake — but "flaky" is also the label teams slap on a genuine race or ordering bug they don't want to investigate. A test that fails intermittently on the trunk can be a real defect hiding behind the flake excuse, and it will also silently corrupt any bisect you run through that range.
- **"This engineer keeps causing conflicts" → blaming the person.** Chronic conflicts are usually a *structural* signal — branches living too long, batches too large, no fast CI — not an individual's carelessness. The workflow is leaking; the person is just where it happens to surface.
- **"The trunk is red because of the last commit" → reverting the last commit.** On a trunk that's been red for a while, the last commit is often just the newest thing piled on top of an earlier break. Find where green actually turned red before you revert anything.

---

## When to stop debugging

The staff-level judgment is knowing when root-causing is the wrong use of the next hour — when you should *stabilize first and diagnose later*.

**Mitigate-first when the trunk is red and blocking the team.** A broken trunk stops everyone, and every commit landed on top compounds the mess. The move is to get the trunk green *now* — revert the offending merge, or roll forward with a trivial fix if one is obvious and safe — and root-cause afterward, off the critical path. Reverting to restore green is not giving up on the diagnosis; it is buying the whole team back their ability to work while you investigate calmly.

**Rollback-first when a flagged rollout is misbehaving in production.** This is where feature flags earn their keep: if a gradual rollout is causing incidents, *flip the kill switch* before you debug. You have decoupled deploy from release precisely so that mitigation is a config change, not a redeploy. Turn it off, stabilize, then diagnose the disabled code path at your leisure.

**Stop and coordinate, don't solo-repair, when shared history is tangled.** If the fix requires rewriting history that other people share, the failure mode of "just fix it quietly" is stranding the whole team. Stop, communicate, and run it as a coordinated operation — everyone pauses, one person repairs and force-pushes with `--force-with-lease`, everyone re-syncs together. The debugging can wait; the coordination cannot.

**How you preserve evidence while stabilizing.** Mitigating must not destroy the forensic trail. Before you revert or reset, *capture the failing state*: note the exact commit hashes involved, the reflog entries, the CI logs, and the flag configuration at the time of failure. A revert is itself a recorded commit, so the original bad merge remains in history to bisect later — that is a feature. The rule is that stabilization and investigation are *sequential, not exclusive*: you restore the team's ability to work, and you keep enough breadcrumbs that the calm post-incident diagnosis is still possible.

The meta-skill: a staff engineer separates *stopping the bleeding* from *understanding the wound*. Under pressure, less experienced engineers conflate them and try to root-cause while the team is blocked and production is degraded. You stabilize first — with the discipline to preserve evidence — and you do the real diagnosis once the clock is no longer against you.

---

## See also

- [Tools](./tools.md) — the instrument panel these debugging moves reach for
- [Concepts ladder](./concepts.md) — the underlying model, rung by rung
- [L05: resolving conflicts at team scale](./lessons/L05-resolving-conflicts-at-team-scale.md) — where semantic conflicts get their full treatment
- [L09: investigating and recovering shared history](./lessons/L09-investigating-and-recovering-shared-history.md) — bisect, blame, and safe rewrites in depth
- [cicd-pipelines](../cicd-pipelines/_index.md) — the fast, trusted CI that most of this debugging depends on
- [debugging](../debugging/_index.md) — general systematic debugging discipline this specializes
- [incident-response](../incident-response/_index.md) — the mitigate-first, preserve-evidence posture at full scale
