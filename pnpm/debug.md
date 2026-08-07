# pnpm: Debugging at Staff Level

> How package-manager problems actually fail, and the ordered moves that get you from "the install is haunted" to a precise, provable root cause — without deleting the evidence.

Package-manager bugs feel maddening because the symptom (a runtime crash, a CI red, a mysterious duplicate) is almost never where the cause lives. The cause lives in *resolution* — a decision pnpm made and faithfully recorded in the [lockfile](./concepts.md) and the [content-addressable store](./concepts.md). The staff skill isn't memorizing flags; it's refusing to debug the symptom's neighborhood and instead walking back to the resolution layer where the truth is written down. Everything below is in service of that discipline.

---

## How this layer fails

pnpm has a characteristic failure surface, distinct from generic Node debugging. Learn the shapes:

- **Phantom-dependency breaks.** Code imports a package it never declared. Under npm/yarn's flat layout it silently worked because the transitive dep got hoisted to the top level. Under pnpm's strict non-flat `node_modules`, it fails at require-time. This is the single most common failure when migrating *to* pnpm — and it's a feature surfacing a latent bug, not pnpm breaking your code (see [L04](./lessons/L04-non-flat-node-modules-and-strictness.md)).
- **Peer-context duplication.** pnpm creates a distinct instance of a package per unique peer context. When two consumers pull the same library under different peer sets, you get two physical copies — and "two copies of React," "instanceof fails across module boundaries," or "the singleton isn't a singleton" follow (see [L06](./lessons/L06-config-and-peer-dependencies.md)).
- **Lockfile drift.** `package.json` and `pnpm-lock.yaml` disagree. Without `--frozen-lockfile`, an install silently re-resolves and the produced tree differs from the reviewed one. This is how a green PR becomes a red deploy.
- **Skipped build scripts.** A dependency needs its `postinstall` to compile a native binary, but it isn't on the `onlyBuiltDependencies` allowlist, so pnpm skips it. The package "installs fine" and then explodes at runtime with a missing binary. The safeguard did its job; the allowlist just wasn't updated.
- **Store / link corruption.** An aborted install, a disk hiccup, or a fallback from hard-link to copy leaves `node_modules` links pointing at wrong or missing store content. The project looks installed but resolves garbage.
- **Workspace protocol surprises.** A `workspace:*` or `catalog:` specifier resolved to a local link when you expected a registry version, or got rewritten unexpectedly on publish (see [L07](./lessons/L07-workspaces-and-monorepos.md), [L09](./lessons/L09-catalogs-overrides-and-version-control.md)).
- **`node-linker` mismatches.** A tool that assumes a flat/hoisted layout misbehaves under the default isolated linker — native-module chains, certain bundlers, some React Native setups.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either localizes the fault or rules out a whole layer. Do them in this sequence and resist jumping ahead.

1. **Read the actual error, and classify the layer.** Is it a *resolution* error (a version, a missing package, a peer warning), a *runtime* error (module not found, wrong instance), or an *install-process* error (a build script, a store write)? This one read decides which of the next steps applies. A `MODULE_NOT_FOUND` for an undeclared package screams phantom dependency; a "two copies" symptom screams peer duplication. You look here first because the error text already narrows the search space more than any command will.

2. **Run `pnpm install --frozen-lockfile`.** This is your cheapest, highest-signal probe. If it *fails*, your lockfile is out of sync with `package.json` — stop; the bug is drift, and you've found it. If it *passes*, resolution is deterministic and you can trust the lockfile as ground truth for everything downstream. You do this second because it either ends the investigation or validates the evidence you're about to read.

3. **Interrogate the graph with `pnpm why <pkg>` and `pnpm list`.** Now that resolution is trusted, ask who pulled the offending package and at what version(s). Multiple versions in the output is the tell for peer duplication; an absent package for a phantom dep. You do this third because it's only meaningful once step 2 confirmed the tree matches the lockfile.

4. **Only now open the source / the store.** If the graph is correct and the error persists, *then* it's a runtime or integrity issue — check `pnpm store status`, check the actual imports. You reach the filesystem and application code last, because 80% of pnpm "bugs" are resolved (pun intended) before you ever get here, and touching `node_modules` early destroys the evidence the earlier steps depend on.

The governing rule: **never `rm -rf node_modules` as a first move.** It's the debugging equivalent of rebooting the crime scene. It occasionally "fixes" the symptom by re-resolving, which teaches you nothing and lets the real cause recur.

---

## Localizing the fault — cutting the search space in half

pnpm gives you unusually clean bisection surfaces because so much state is declarative.

- **Bisect the lockfile, not the code.** When a bug reproduces on one checkout and not another, `git diff` the two `pnpm-lock.yaml` files. Because the lockfile encodes the *entire* resolved graph, this diff is frequently the whole root cause — a moved transitive version, a widened range — delivered before you read any source. This is the highest-leverage cut available in this domain.
- **Bisect by member with `--filter`.** In a monorepo, scope every diagnostic to one package: `pnpm list --filter <member>`, `pnpm why --filter <member>`. You halve the graph instantly by asking "does this member alone reproduce it?" rather than reasoning about the whole repo's resolution at once.
- **Bisect strictness.** Suspect a phantom dependency but not sure? The isolated (default) linker *is* your test — if the code fails under pnpm's strict layout and worked under npm, the delta is precisely the undeclared packages. You don't need to guess which; the failing `require` names them one at a time as you add declarations.
- **Bisect the store.** For "works on machine A, not B" with identical lockfiles, the divergence is the store or the links. `pnpm store status` on both isolates integrity from resolution — if the store is clean on both, the bug is above the store; if not, you've localized it to disk.
- **Bisect by re-resolve, deliberately.** As a *last* controlled experiment (after capturing evidence), do a clean install in a throwaway checkout. If the bug vanishes, it lived in stale local state; if it persists, it's encoded in `package.json`/lockfile/config and will recur everywhere. This tells you whether you're chasing a machine or a commit.

---

## The hard bugs

These are the ones that eat afternoons. Each has a signature and a cornering move.

**The two-copies heisenbug (peer duplication).** Symptom: `instanceof` fails, a context provider "isn't found," a supposed singleton has two identities — and it's intermittent because it only manifests when both copies are on the same call path. Corner it with `pnpm why <pkg>`: two resolved versions, or the same version under two peer contexts, is the smoking gun. The fix is aligning the peer requirement (often a `catalog:` entry or an `overrides` pin) so a single instance is shared — not disabling strictness. The trap is "reinstalling made it go away": it didn't; a re-resolve happened to collapse the copies, and it'll split again on the next unrelated bump.

**The migration phantom (works-then-doesn't).** Symptom: a project that ran fine under npm throws `MODULE_NOT_FOUND` under pnpm for packages that are *obviously* installed (they're in the tree, just not declared *by this package*). Corner it by trusting the error: the named package is a phantom dependency this code always relied on and never declared. Add the explicit declaration. Do not reach for `node-linker=hoisted` to make the error disappear — that hides the class of bug instead of fixing the instance, and you'll ship the same latent defect (see [L10](./lessons/L10-migration-and-architecting-pnpm.md)).

**The silent build-script skip (prod-only).** Symptom: install is green, tests may even pass, then a native module fails at runtime with a missing `.node` binary — and it only bites in the environment that actually exercises that code path. Corner it by checking whether the package is on the `onlyBuiltDependencies` allowlist; if not, pnpm skipped its lifecycle script by design. Add it explicitly and reinstall. The false comfort here is the green install — "installed" and "built" are different states in pnpm, on purpose.

**The CI-only drift (the environment liar).** Symptom: everything passes locally, CI fails resolution or installs a subtly different tree. Corner it by running `pnpm install --frozen-lockfile` locally — it reproduces CI's strictness. Nine times out of ten a `package.json` change landed without the lockfile update, and CI (correctly) refuses to paper over it. The fix is committing the regenerated lockfile; the lesson is that `--frozen-lockfile` should have been failing *earlier*, in the PR.

**The store corruption ghost.** Symptom: nondeterministic module-resolution errors that don't match the lockfile, often after an aborted install or on flaky storage. Corner it with `pnpm store status` to detect content that no longer matches its hash, then repair the store rather than the project. Rare, but it's the one that survives every "delete node_modules and reinstall" because the poison is upstream in the shared store, not in the project links.

---

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"Delete `node_modules` fixed it" ≠ root cause.** It forced a re-resolve that happened to reshuffle a peer split or refresh a corrupt link. The underlying resolution decision is unchanged and will recur. Treat this "fix" as a data point (it's state-dependent), not a resolution.
- **Blaming pnpm for a phantom-dependency failure.** The instinct is "npm worked, pnpm is broken." Inverted: pnpm exposed a real, pre-existing undeclared dependency. The code was always wrong; the flat layout hid it.
- **Chasing application code on a "two copies" bug.** The duplicate-instance symptom looks like a logic bug in your provider/singleton. It's almost always resolution — a peer context split — and no amount of reading the component will reveal it. Go to `pnpm why` first.
- **Reading a huge lockfile diff as noise.** A one-line dependency bump that churns hundreds of lockfile lines is *signal*: the resolution rippled. Waving it through in review is how latent breakage lands.
- **Assuming a green install means a working install.** With the build-script allowlist, a package can install cleanly and still be unbuilt. "It installed" answers a narrower question than you think.
- **Suspecting the network on a slow install.** With a warm store, installs are link-only. A slow install usually means a cold store or a cache-key miss in CI, not the registry — check `pnpm store path` and your cache config before blaming bandwidth.

---

## When to stop debugging

Root-causing is a means, not a virtue. A staff engineer knows when to stop digging and stabilize — and how to do it without burning the evidence.

**Mitigate first when the blast radius is live.** If a broken resolution is blocking a release or a deploy, your first duty is to restore a known-good state, not to understand the failure. In pnpm terms, the fastest safe rollback is usually **reverting to the last known-good `pnpm-lock.yaml`** (and the matching `package.json`) and installing with `--frozen-lockfile`. Because the lockfile encodes the whole resolved graph, checking out the previous one deterministically restores the exact tree that worked — a clean, complete rollback in a single revert. For an emergency transitive pin (a vulnerable or broken dep you can't wait for upstream), an `overrides` entry stabilizes now and buys time for the real fix later — treat it explicitly as temporary debt, not a solution.

**Preserve evidence while you stabilize.** Before you revert or reinstall, capture the state that will otherwise vanish: save the *current* (broken) `pnpm-lock.yaml`, the output of `pnpm why`/`pnpm list` for the offending package, and the exact error. The moment you re-resolve, the broken graph is gone and with it your ability to root-cause. The discipline is: **snapshot, then stabilize, then investigate** — never stabilize blind.

**Know the stop condition.** Stop root-causing in the moment when (a) a mitigation is in place and verified, and (b) further digging no longer reduces user impact — only your curiosity. Reopen it as a follow-up with the evidence you preserved, ideally with a `--frozen-lockfile` gate or an allowlist/catalog change that makes the same failure impossible to reintroduce silently. The goal isn't just this fix; it's closing the door the bug walked through.

---

## See also
- [Tools](./tools.md) — the instrument panel these moves reach for
- [Concepts ladder](./concepts.md) — the resolution model every bug traces back to
- [supply-chain-security](../supply-chain-security/_index.md) — build-script gating and lockfile integrity as defenses
- [monorepos](../monorepos/_index.md) — where `--filter` bisection and catalogs live
- [cicd-pipelines](../cicd-pipelines/_index.md) — `--frozen-lockfile` and store caching as pipeline policy
