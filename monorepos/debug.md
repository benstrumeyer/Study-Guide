# Monorepos: Debugging at Staff Level

> How a monorepo actually breaks — stale caches that serve lies, phantom deps that travel, affected sets that skip the thing that mattered — and the ordered moves to corner each one before you burn an afternoon on the wrong layer.

Most monorepo bugs are not bugs in your code. They are bugs in the *machinery around* your code — the install layout, the task graph, the cache key, the affected calculation — and they share a signature: the symptom appears far from the cause, and the tooling insists everything is fine because, by its own declarations, it is. Staff-level debugging here is mostly about **not trusting the green**: the cache says hit, the affected run says nothing changed, the install says success — and yet production is wrong. The discipline is knowing which of these layers can lie, in what way, and how to make it confess. This playbook assumes the vocabulary in [concepts.md](./concepts.md) and the instruments in [tools.md](./tools.md).

---

## How this layer fails

The characteristic failure modes of a monorepo, specific to this domain:

- **Stale-cache wrong-hit.** A task's real input changed but the cache key didn't (an input was undeclared), so the orchestrator replays old outputs. The build is green, fast, and wrong. This is the single most insidious failure in the system because *speed and success both lie in the same direction*.
- **Phantom dependency.** Code imports a package it never declared, resolving only because hoisting lifted that package to the root `node_modules`. It works until a dedupe, a hoist elsewhere, or a strict layout removes the accidental path — then it breaks somewhere that never changed.
- **Affected false negative.** A change's real blast radius includes a package the affected engine didn't flag, because a runtime edge (dynamic import, convention-read config, generated file) isn't in the declared graph or inputs. CI runs "only what's affected," passes, and ships the break.
- **Cycle-induced disorder.** A dependency cycle (`a → b → a`) has no valid topological order. Some tools error; worse, some silently pick an order and produce nondeterministic build results depending on scheduling.
- **Lockfile / resolution drift.** Two machines resolve `node_modules` differently — a stale lockfile, a hoisting difference, a `workspace:` specifier not rewritten on publish — producing "works here, fails there" with identical `package.json` files.
- **Boundary erosion.** No single failure; a slow rot where deep imports and illegal edges accumulate until the graph can't be refactored safely. The "bug" is that a change you thought was local wasn't, because something reached into an internal path it shouldn't have.
- **Version-mismatch at the seam.** A shared package's public surface changed, but a consumer cached against the old surface, or a `workspace:` range resolved to an unexpected version on publish. The types say one thing, the runtime does another.

---

## The triage sequence — the first 15 minutes

Order matters because each check is cheaper than the next and rules out a whole class of cause. Do them in this order and stop when one fires.

1. **Reproduce with the cache OFF, first.** Before anything else, run the failing task with caching disabled (force a clean, cacheless execution). This is move number one because it instantly partitions the entire problem space: if the failure *disappears* without the cache, you have a stale-cache wrong-hit and you're now hunting a missing input — a completely different investigation than a real code bug. If it *persists*, the cache is innocent and you've saved yourself from chasing a ghost. Never debug a monorepo failure against cached results; you don't know what you're actually running.

2. **Confirm what actually ran.** Look at the orchestrator's run plan / summary for this command: which packages executed, which were restored from cache, which were skipped as unaffected. The bug is very often "the package that broke was never rebuilt" — an affected false negative or a wrong hit — and the run plan tells you that in one glance. If the broken package shows "cache hit" or "skipped," your cause is upstream of the code.

3. **Diff the install, not the manifests.** If the failure smells like resolution ("cannot find module," a wrong version at runtime, works-here-fails-there), inspect the *resolved* tree with `pnpm why <pkg>` / `pnpm list`, and check the lockfile is current. Identical `package.json` files routinely produce different installed graphs.

4. **Only now, suspect your code.** If the cache is off, the right packages ran, and the install resolved identically — then and only then is it a normal bug in the diff, and you debug it like any other.

The *why* of this order: the cheap machinery checks (cache, run plan, install) each eliminate an entire category of monorepo-specific cause, and each is faster than reading code. Debugging the code first means you might spend an hour finding "the bug" in a package that a stale cache meant never even ran your fix.

---

## Localizing the fault — cutting the search space

The monorepo gives you an unusually clean way to bisect, because the graph *is* the search space.

- **Bisect along the dependency graph, not the file tree.** When a downstream app breaks, the fault is in the app or in something upstream of it. Walk the topological order: does the failing app's *immediate* dependencies build and test clean in isolation? If yes, the fault is in the app; if no, descend to the failing dependency and repeat. Each step halves the graph you're searching, and the graph is usually far shallower than the file count suggests.

- **Bisect the cache key by toggling inputs.** For a suspected wrong-hit, you don't need to find the missing input by reading — you can bisect it. Take the task that lied, and force-run it while changing one candidate input at a time (an env var, a config file, a generated artifact). The input whose change *should* have busted the key but didn't is your culprit. This turns "some input is missing" into a bounded search over the task's declared input list versus what it actually reads.

- **Bisect across the affected boundary.** For a false negative, the question is "which edge did the engine not see?" Compare the affected set the engine computed against the set you *believe* the change touches. The delta — packages you expected but the engine didn't flag — points straight at the missing edge, usually a dynamic import or a convention-based file read that isn't a declared dependency.

- **Bisect in time with git, honestly.** Standard `git bisect` still works, but in a monorepo you must build *cleanly at each step* — a cached artifact from a later commit contaminating an earlier one will send bisect the wrong way. Disable the cache for the bisect run.

---

## The hard bugs

The classic nightmares of this domain and how a staff engineer corners each:

- **The stale-cache heisenbug.** Green build, wrong output, and it vanishes the moment you look too hard (because clearing the cache to "get a clean look" also destroys the evidence). Corner it by *reproducing the hit before you clear anything*: capture the cached output, then force a cacheless run, then diff. Different output proves a missing input; now bisect inputs. The trap is that clearing the cache "fixes" it temporarily and hides the bug until the next machine hits the same stale key.

- **The traveling phantom.** Works on every developer machine, breaks in one CI job or after a dependency bump — because that environment deduped or hoisted differently and the accidental resolution path disappeared. Corner it by reproducing under the *strict* layout (pnpm's symlinked model), which fails the undeclared import immediately and at the exact site, instead of far away. The fix is to declare the dependency you were secretly relying on.

- **The invisible-edge false negative.** A change ships through affected-only CI and breaks a package the tooling swore was untouched, because the real dependency is a dynamic import or a runtime file read, not a declared edge. Corner it by auditing the delta between computed-affected and believed-affected, then making the hidden edge *explicit* — declare it, or move the coupling into a real dependency so the graph can see it. An edge the tooling can't see is an edge it can't protect you from.

- **The cycle that only bites under parallelism.** A dependency cycle produces no deterministic build order; with serial builds it may happen to work, then flakes the moment the orchestrator parallelizes or reorders. Corner it by having the tool print/detect the cycle (graph rendering surfaces it), then break it structurally — extract the shared piece into a third package. Do not "fix" it by pinning the run to serial; that hides a real architectural defect.

- **The publish-time version seam.** Everything works inside the repo, then an *external* consumer of a published package breaks, because a `workspace:` specifier didn't get rewritten to a real semver range on publish, or fixed-vs-independent versioning bumped something wrong. Corner it by inspecting the *published* artifact (a dry-run publish, then read the emitted package.json), not the in-repo source — the bug lives in the transform between them, invisible from inside the monorepo.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The build is slow, so the cache is broken."** Usually the opposite: the cache is fine and the *affected set is large* because a shared library has too many dependents. The fix is architectural (split the shared package), not "clear the cache" — clearing it makes the next run slower, not faster.

- **"Clearing the cache fixed it, so the cache was the problem."** Clearing the cache masks a *missing input*, it doesn't fix it. The bug returns the instant any machine recomputes the same incomplete key. A cache clear that "fixes" a bug is a confession that an input is undeclared — chase that, not the cache.

- **"The `package.json` files are identical, so it's not a dependency issue."** Identical manifests routinely resolve to different installed trees via hoisting or a drifted lockfile. The manifest is the *declaration*; the bug lives in the *resolution*. Diff the resolved tree.

- **"CI is red but it passes locally, so CI is flaky."** Far more often CI is *correct* and your local run is the liar — a local cache hit skipped the very package CI rebuilt from scratch. Distrust the green local run before you distrust red CI.

- **"It's a type error, so it's a TypeScript bug."** Cross-package "cannot find module" or phantom type errors are frequently project-reference or path-mapping drift — the type graph out of sync with the build graph — not a compiler fault. Check that references and emitted declarations are current before blaming `tsc`.

---

## When to stop debugging

Root-causing is a luxury; a broken shared library taking out forty downstream packages is an emergency. The staff judgment is knowing when to switch from *understand it* to *stop the bleeding*.

**Mitigate/rollback-first when the blast radius is wide and growing.** If the fault is in a base library that many packages depend on, every minute of root-causing is a minute of downstream breakage. Revert the offending change (or roll back the release) first, restore green, *then* investigate on your own clock. The monorepo makes this cleaner than a polyrepo: the offending change is usually one atomic commit, so the revert is one commit too.

**A wrong cache hit demands immediate containment.** Because a stale hit propagates — every machine that recomputes the bad key serves the same stale output — you contain before you cure: invalidate or bypass the poisoned key for the affected task so no further machine builds on the lie, *then* hunt the missing input. Containment here is not a fix; it's a tourniquet.

**Preserve evidence while you stabilize.** The tension is that the fastest mitigation (clear the cache, revert, redeploy) also destroys the state you need to diagnose. So before you clear a suspect cache, *capture its output and its key inputs*; before you revert, *note the exact failing commit and save the run summary/logs*. Roll back with a breadcrumb trail, not a broom. A rollback that erases the evidence guarantees the same bug returns because you never learned what fed it.

**Stop root-causing when the next hour of investigation costs more than the outage.** If the system is stable behind a rollback and the bug is intermittent and low-severity, it is legitimate to file it with the evidence you preserved and move on. Staff-level is not "always find the root cause" — it's "spend the debugging budget where the risk actually is."

---

## See also

- [tools.md](./tools.md) — the instruments this playbook drives
- [concepts.md](./concepts.md) — the concept ladder every failure mode maps back to
- [debugging](../debugging/_index.md) — general systematic-debugging discipline
- [cicd-pipelines](../cicd-pipelines/_index.md) — pipeline-level affected, caching, and rollback
- [pnpm](../pnpm/_index.md) — the strict layout that surfaces phantom deps early
