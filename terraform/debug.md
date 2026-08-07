---
title: "Terraform — Infrastructure as Code: Debugging at Staff Level"
tags: [terraform, infrastructure-as-code, iac, devops, study-guide, debugging]
---

# Terraform — Infrastructure as Code: Debugging at Staff Level

> Terraform bugs are rarely in the HCL — they live in the gap between three sources of truth (your code, the state file, and the real cloud) and in the fact that `apply` mutates the world. This is the playbook for cornering them without making it worse.

Debugging Terraform is unlike debugging application code in one decisive way: the thing you're debugging can *change infrastructure while you poke at it*, and the failure is almost never a single system misbehaving — it's a disagreement between systems. Hold that frame and most Terraform mysteries resolve into a simple question: *which of my three sources of truth is lying?* This guide assumes the mechanics from the [concepts ladder](./concepts.md) and the instruments in [tools](./tools.md).

---

## How this layer fails

Terraform has its own characteristic failure modes. Naming them is half the cure, because each points at a different one of the three sources of truth.

- **State/reality divergence (drift).** Someone made a console hotfix, another tool touched a resource, or a provider changed a default. Reality no longer matches state, and it surfaces as a `plan` diff you didn't author. This is the single most common Terraform failure and the root of many others.

- **State/config address mismatch.** You renamed a resource, moved it into a module, or restructured — the *address* changed, but state still holds the old address. Terraform reads this as "the old thing is gone, make a new one," and quietly plans a destroy-and-recreate of a live resource.

- **Unintended replacement.** You changed an argument that turns out to be immutable, so Terraform's only path to your desired state is `-/+` — destroy and recreate. On a database or a stateful resource, that's data loss dressed up as a routine change.

- **`count`/`for_each` renumbering.** A collection built with `count` is positional; remove or reorder an element and every index after it shifts, so Terraform destroys and recreates resources you never meant to touch. The keyed-vs-positional distinction is a whole class of self-inflicted outage.

- **Provider-side eventual consistency and races.** You create a resource and immediately reference it, but the platform's API hasn't made it consistent yet, or a dependency Terraform inferred wrong applies out of order. Intermittent "not found" / "not ready" errors on apply, often non-reproducible.

- **Stuck locks.** A crashed or interrupted apply leaves the backend lock held, and now every apply across the team fails fast with "state locked." The infrastructure is fine; the coordination layer is wedged.

- **Corrupted or lost state.** A half-written state after a crash, a hand-edit gone wrong, a deleted state file. Terraform now has no map, or a wrong one, and a plan against it can propose to recreate the entire estate.

- **Partial applies.** An apply that failed halfway leaves some resources created and some not, with state reflecting only what finished. The next plan starts from an inconsistent middle, and `-target` fixes that half-heal into an even more inconsistent whole.

- **Provider version and lock-file surprises.** A provider upgrade changes a default, a validation, or a computed value, and suddenly a config that was a clean no-op yesterday has a diff today — with no change to your code.

---

## The triage sequence

The first fifteen minutes decide whether you converge or thrash. The order is not arbitrary — it goes from cheapest and least destructive to most, and it isolates *which source of truth is wrong* before you touch anything.

1. **Read the plan, fully — symbols and reasons, not the summary.** First move, always. Is the dangerous action a `-` (destroy), a `-/+` (replacement), or a `~` (in-place)? For a replacement, the plan text names the forcing argument. For an unexpected diff, ask immediately: did *I* write this, or did it appear? A diff you didn't author is drift; a destroy after a refactor is an address mismatch. You often solve the whole thing here, before running anything that changes state.

2. **Separate drift from intent with a refresh-only plan.** If the diff might be reality moving rather than your code, run `plan -refresh-only`. It shows you state-vs-reality with your code changes held out, cleanly answering "did the world change under me?" — which decides whether you're debugging drift or debugging your own change.

3. **Interrogate state.** `state list` and `state show <addr>` tell you what Terraform *believes* it manages and with what recorded attributes. Now you can triangulate: config says X, state says Y, and (from the plan's refresh or the console) reality says Z. The disagreement names the culprit. This is where address mismatches become obvious — the old address still sitting in state next to your renamed one.

4. **If a provider is erroring opaquely, go to the logs.** `TF_LOG=DEBUG` (TRACE if needed) to a file, then find the request/response pair for the failing resource. Read the actual API status. Don't theorize about the surfaced message; it's a lossy summary.

5. **Only now consider mutating anything.** By this point you know which layer is lying. If it's the state map, `state mv`/`moved` block. If it's drift, codify or revert. If it's a lock, verify-then-`force-unlock`. You never reach for a state-mutating fix until steps 1–4 have named the target.

The reason for this order: steps 1–4 are all *read-only*. You gather complete evidence before you touch a system that changes the world. Reversing the order — mutating first, understanding second — is how a small drift becomes a destroyed database.

---

## Localizing the fault

Terraform gives you natural seams to cut the search space in half.

- **Refresh-only vs. full plan splits code from reality.** Run both. If the refresh-only plan is empty but the full plan has a diff, the change is *yours* — it's in the config you edited. If the refresh-only plan itself shows a diff, the change is *the world's* — it's drift. One comparison halves the problem: your code, or reality.

- **Config vs. state vs. reality, three-way.** For any suspect resource, put the three side by side: your HCL, `state show` output, and what the cloud console (or `TF_LOG` API response) reports. Two of the three will agree and one will be the outlier. The outlier is your bug, and *which* one it is tells you the fix: outlier config → edit code; outlier state → state surgery or import; outlier reality → drift, codify or revert.

- **Bisect the change set with the plan diff, not by deleting code.** When a plan is huge and wrong, don't comment out resources at random — read the plan's grouping. A replacement cascade almost always has *one* root cause resource whose change forces everything downstream; find the topmost `-/+` and the rest usually falls out of it. `terraform console` on the derived expressions (the `for_each` keys, the locals feeding the forcing argument) confirms the root.

- **Bisect provider behavior by version.** If a config that was clean is suddenly diffing with no code change, the variable is the provider version. Pin back to the previous version (the lock file records what it was) and plan again. Clean plan at the old version, diff at the new one, isolates it to a provider change — now you read that provider's changelog for the altered default or validation.

- **Shrink blast radius to shrink the search.** If your state is one monolith, everything is entangled and every plan is noisy. The composition discipline (Rung 8) — layers with separate state — is also a *debugging* tool: a fault in the app layer can't be caused by the network layer if they don't share state, so you've pre-partitioned the search space before the bug ever happens.

- **`-target` as a probe, not a cure.** You can `plan -target=<addr>` to see one resource's diff in isolation and confirm a hypothesis about *that* resource. Useful for narrowing. But applying with `-target` to "fix" the problem leaves the rest of the graph un-reconciled — it's a diagnostic scalpel, not a treatment.

---

## The hard bugs

Every domain has its nightmares. Terraform's classics:

- **The phantom replacement (state address drift).** You refactored — renamed a resource, wrapped it in a module — and the plan calmly proposes to destroy your production database and build a new empty one. The bug is that Terraform tracks by address, and the address changed; it has no idea the old and new are the same thing. *How you corner it:* recognize it by shape — a simultaneous destroy of an old address and create of a new one that are obviously the same resource. Never apply through it. Fix it with a `moved` block in config (so every environment gets the no-op automatically) or `state mv` if you must, then confirm plan is a clean no-op before proceeding.

- **The `for_each` / `count` renumber cascade.** You removed the second item from a `count`-based list and Terraform wants to destroy and recreate items three through ten. The bug is positional tracking: index 2 became index 1, so *every* index shifted identity. *How you corner it:* evaluate the key/index set in `terraform console` before and after your change — the renumbering is visible immediately. The durable fix is migrating from `count` to `for_each` keyed by a stable identifier, so identity survives collection changes; the immediate fix may be `state mv` to re-align indices, done carefully with a state backup.

- **The eventual-consistency heisenbug.** Apply fails intermittently with "resource not found" or "not ready" right after creating something, and re-running sometimes works. The bug is that the platform's API is eventually consistent and Terraform queried before the resource was visible, or an inferred dependency ordering is subtly wrong. *How you corner it:* `TF_LOG=TRACE` on a failing run to catch the exact API call and timing, confirm it's a read-after-write race. The fix is usually an explicit `depends_on` to force correct ordering, or a provider-supported readiness/wait behavior — not a `sleep`, and never "just retry the whole apply and hope."

- **The provider-upgrade silent diff.** A config that produced an empty plan now shows changes, and nobody edited it. The bug is a new provider version changing a default, adding a normalization, or computing an attribute differently. *How you corner it:* it's a prod-only-feeling bug that's really a version bug — diff the lock file, pin back to the prior provider version, and confirm the diff disappears. Then read the provider changelog, decide whether to accept the new behavior (codify it) or hold the version, and — critically — do it deliberately rather than letting an unpinned upgrade surprise you.

- **The `ignore_changes` that hid a real problem.** You added `ignore_changes` to silence a noisy attribute months ago, and now real, meaningful drift on that attribute is invisible — a security group rule opened up, a config value changed, and no plan will ever show it. *How you corner it:* when reality and code disagree but plan is stubbornly clean, suspect a `lifecycle` block suppressing the very attribute in question. Grep the config for `ignore_changes`, temporarily remove it, and refresh-plan to see the truth. The lesson is that `ignore_changes` is a debt: it must be narrow and documented, because it's a place where drift goes to hide.

---

## False trails

Symptoms that reliably send people at the wrong cause:

- **"Plan wants to destroy prod — the code is broken."** Usually it isn't the code; it's a *state address mismatch* from a refactor. Chasing the HCL wastes time; the fix is in state (`moved`/`state mv`), not the config.

- **"There's a diff, so my configuration changed."** Not necessarily. A refresh-only plan may show the diff came from *reality* (drift), not your code. People edit config to "fix" a diff that was actually an out-of-band change, and now they've codified nothing and confused themselves.

- **"The apply is hung, so Terraform is broken."** More often the provider is *waiting on the platform* — a resource that takes minutes to provision, a throttled API retrying with backoff. `TF_LOG=DEBUG` shows the polling. Killing the run to "fix the hang" is how you create the stuck-lock and partial-apply problems.

- **"State is locked, so I'll just force-unlock."** The lock is usually doing its job. Force-unlocking without confirming the holder is dead re-introduces the exact concurrent-write corruption locking exists to prevent. The symptom (locked) is not the disease (a possibly-live operation).

- **"It failed, so I'll re-run apply and it'll sort itself out."** For an eventual-consistency race, maybe. For a partial apply, a re-run against inconsistent state can compound the mess. "Run it again" is a hypothesis, not a diagnosis — and an expensive one when apply mutates prod.

- **"The `sensitive` value is safe because it's hidden."** `sensitive` only hides from CLI output; the value is plaintext in state, in plan files, and in DEBUG logs. Treating "hidden in output" as "secured" leaks secrets through the artifacts you generate while debugging.

---

## When to stop debugging

Root cause is a luxury of a stable system. When infrastructure is actively broken, a staff engineer's first duty is to *stop the bleeding*, and only then find out why.

**Stabilize first when:** the current state is causing an outage or data loss, or continuing to debug risks a worse mutation than the one you're investigating. Terraform's stabilizers are specific. If a *recent apply* caused the problem, the fastest safe move is often to revert the change in version control and apply the previous known-good configuration — you roll *forward* to a known state rather than forward-fixing blind. If an apply is *mid-flight and going wrong*, you generally let in-flight resource operations finish rather than killing them (a kill leaves partial state and a stuck lock); you stop the *next* step, not the current API call, when you safely can. If the immediate danger is an impending destroy, `prevent_destroy` on the critical resource is a guard rail you can add to stop Terraform from executing the destroy while you sort out the real fix.

**The rollback-first judgment:** if you're staring at a plan that will destroy something stateful and you're not *certain* why, do not apply to find out. Stabilize by refusing the change — revert to the config that produced a clean plan — and move the debugging to a copy or a lower environment where a wrong guess is cheap. The cost asymmetry is the whole point: a wrong apply against prod can be unrecoverable, while an hour spent understanding is always recoverable.

**Preserve evidence while you stabilize:** the mistake is to stabilize in a way that erases the clues. Before any state surgery or rollback, *pull a copy of the current state* to a timestamped file — that's your forensic snapshot of what Terraform believed at the moment of failure. Capture the failing plan output and, if a provider was involved, the `TF_LOG` trace to a file. Note the provider versions from the lock file. Because state, plan files, and debug logs contain plaintext secrets, store these snapshots somewhere access-controlled — but *do* store them, because the post-incident question "what did state look like before we touched it?" is unanswerable if you overwrote the only copy while firefighting.

The staff instinct: separate the two jobs. Job one is *make it safe* — rollback, guard, or let-it-finish. Job two is *make it understood* — and that job runs on preserved evidence, off the critical path, where being wrong costs nothing.

---

## See also

- [Tools](./tools.md) — the instruments this playbook reaches for
- [Concepts ladder](./concepts.md) — the ten rungs, especially [state](./lessons/L05-state-the-source-of-truth.md), [remote state and locking](./lessons/L06-remote-state-and-locking.md), and [drift, import, and reconciling reality](./lessons/L09-drift-import-and-reconciling-reality.md)
- [Incident response](../incident-response/_index.md) — stabilize-first, preserve-evidence discipline generalized
- [SRE and reliability engineering](../sre-reliability-engineering/_index.md) — blast radius, recovery, and change safety
- [AWS](../aws/_index.md) — the platform whose eventual consistency causes half these races
