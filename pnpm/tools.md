# pnpm: Tools

> The staff engineer's instrument panel for pnpm — the handful of commands and config surfaces that turn "the install is weird" into "here is exactly which layer lied to us."

Most people know pnpm as three verbs: `install`, `add`, `run`. That gets you through the day. What separates a staff engineer is knowing which instrument answers which question, so that when a monorepo install goes sideways at 4pm before a release you reach for `pnpm why` instead of deleting `node_modules` and praying. pnpm's whole design — the [content-addressable store](./concepts.md), the symlinked non-flat `node_modules`, the lockfile that encodes the whole resolved graph — means the truth is always recorded somewhere. These are the tools that read it back to you.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `pnpm why <pkg>` | "Who pulled this in, and by what path?" | A package you didn't expect is installed, or two versions coexist |
| `pnpm list` (`--depth`, `--filter`) | "What is actually resolved in this tree, right now?" | Confirming a version pin took, auditing a member package |
| `pnpm-lock.yaml` (read it directly) | "What will be installed on every machine, deterministically?" | Code review, reproducibility failures, resolution surprises |
| `pnpm store path` / `pnpm store status` | "Where is the global store, and is it intact?" | Disk investigations, corruption suspicion, CI cache design |
| `pnpm install --frozen-lockfile` | "Does the tree match the lockfile exactly?" | CI, and as a local litmus test for lockfile drift |
| `pnpm outdated` (`-r`) | "What is behind, across the whole workspace?" | Planned upgrade sweeps, security triage |
| `pnpm --filter` | "What slice of the monorepo does this change touch?" | Any recursive command in a large workspace |
| `pnpm exec` / `pnpm dlx` | "Run a binary — installed, or fetched-and-forgotten?" | Project-local tools vs one-off scaffolds |
| `.npmrc` + `pnpm` field in `package.json` | "What are the standing rules for this repo's installs?" | Setting strictness, peers, hoisting, build-script policy |
| `pnpm patch` / `pnpm.overrides` | "Bend a dependency I don't control." | Emergency security pins, upstream bugs you can't wait on |

---

## Core tools, deeply

### `pnpm why` — the dependency archaeologist

**What it is.** `pnpm why <pkg>` prints every path through the dependency graph that leads to a given package, from your top-level declarations down to the transitive edge that dragged it in.

**How a staff engineer actually uses it.** The tutorial framing is "see who depends on lodash." The real use is diagnosing *duplication and drift*. When you see two copies of the same library resolved at different versions — the classic cause of "instanceof is lying" or "two React copies, hooks explode" — `pnpm why` tells you which dependency is pinning the old one. You're not asking "is it here"; you're asking "which of my dependencies is refusing to let it upgrade," because that's the one you'll need to bump, override, or file an issue against. In a workspace, run it filtered to the member that's misbehaving so you read that package's resolution, not the root's.

**Power move.** Combine it with the lockfile: when `pnpm why` shows a surprising version, open `pnpm-lock.yaml` and search the package name to see the exact resolved specifier and the peer context that produced a separate instance. The two together turn "why do I have three copies" into a precise list of the peer contexts pnpm created.

**Blind spot.** `pnpm why` describes the graph *as currently resolved*. It cannot tell you what the graph *would* become after an upgrade, and it cannot see a phantom dependency — a package your code imports but never declared — precisely because that package has no declared path to explain. For phantom deps, the tool is a failing `require`/`import`, not `why`.

### `pnpm list` — the ground truth of the tree

**What it is.** Prints the installed dependency tree. `--depth 0` shows only your direct deps; higher depths walk transitively. `--filter` scopes it to one workspace member.

**How a staff engineer actually uses it.** As a *confirmation instrument*, not an exploration one. After a pin, an override, or a catalog change, you don't trust that it worked — you run `pnpm list <pkg>` (optionally `-r` across the workspace) and read the resolved version back. The staff habit is "state the expected version out loud, then make the tool contradict you or agree." It's also how you audit a single member in a monorepo without the noise of the whole repo: `--filter @scope/thing` gives you exactly that package's resolved reality.

**Power move.** `pnpm list --depth Infinity --filter <member>` on the one package that's misbehaving, diffed against the same command on a known-good branch, localizes a resolution regression faster than reading the whole lockfile diff.

**Blind spot.** It shows the *shape* of the tree but not *why* an edge exists — for causation you need `why`. And because pnpm's `node_modules` is symlinked into the `.pnpm` virtual store, `list` reflects the logical graph, not the physical link layout on disk; if you suspect a broken symlink or a hoisting anomaly, `list` will look fine while the filesystem is the actual culprit.

### The lockfile (`pnpm-lock.yaml`) — read it, don't fear it

**What it is.** A YAML record of the entire resolved dependency graph: exact versions, integrity hashes, the peer contexts that produced distinct instances, and the resolution settings in force. It is the contract between your source and the `node_modules` any machine will produce.

**How a staff engineer actually uses it.** You read lockfile *diffs* in code review the way you read code. A PR that claims "bump one dep" but shows two hundred lines of lockfile churn is telling you the resolution rippled — maybe a shared peer moved, maybe a range widened. That's a signal, not noise. The staff move is to treat an unexplained lockfile diff as a defect until proven benign, because that is exactly how "latest compatible" breakage sneaks into a project between two green CI runs.

**Power move.** When a bug reproduces on one machine and not another, `git diff` the lockfile between the two checkouts (or between the branch and main). Because the lockfile encodes the *whole* resolved graph and not just top-level pins, that diff is frequently the entire root cause, handed to you before you've opened a single source file.

**Blind spot.** The lockfile records what was resolved, not whether it's *correct* for your intent. A lockfile can be perfectly internally consistent and still pin a vulnerable transitive version, or reflect an override you forgot you added. It's an honest mirror, not a judge.

### `pnpm store` — the shared foundation

**What it is.** `pnpm store path` prints the location of the global content-addressable store; `pnpm store status` checks whether the files linked into your project still match their recorded hashes; `pnpm store prune` removes store entries no longer referenced by any project.

**How a staff engineer actually uses it.** Two situations. First, *disk forensics*: when someone reports "pnpm is using 40GB," you check whether that's the store (shared, expected, prunable) or duplicated project copies (a `node-linker` or reflink-fallback problem). Second, *integrity*: on a machine with flaky disk or an aborted install, `pnpm store status` distinguishes "the store is corrupt" from "my project's links are wrong," which are completely different fixes.

**Power move.** In CI, cache the directory reported by `pnpm store path`, keyed on the hash of `pnpm-lock.yaml`. A cache hit means installs are link-only — no network, no writes — reproducing local pnpm's speed on ephemeral runners. This is the single highest-leverage CI change on a pnpm repo.

**Blind spot.** The store knows about *files by content hash*. It has no notion of your project's dependency intent, your lockfile, or which version "should" be installed. A healthy store tells you nothing about whether your resolution is right — only that the bytes it holds are intact.

### `.npmrc` and the `pnpm` field — the standing rules

**What it is.** Two config surfaces. `.npmrc` holds install-time settings (strictness, peer behavior, `node-linker` mode, hoist patterns, offline preferences). The `pnpm` field in `package.json` holds pnpm-specific policy: `overrides`, `onlyBuiltDependencies` (the build-script allowlist), peer-dependency rules.

**How a staff engineer actually uses it.** This is where you *encode decisions so they don't get relitigated per-developer*. Whether peers auto-install, whether a stubborn tool gets a hoist pattern, which dependencies are permitted to run `postinstall` scripts — these belong in committed config, not in each engineer's head. The build-script allowlist in particular is a supply-chain control (see [supply-chain-security](../supply-chain-security/_index.md)): pnpm gates arbitrary code execution from `postinstall` behind explicit approval, and the staff move is to approve the specific package, never to disable the safeguard globally.

**Power move.** When onboarding a tool that assumes a flat `node_modules`, prefer a *targeted* hoist pattern over flipping the whole repo to `node-linker=hoisted`. You keep strictness (and its phantom-dependency protection) everywhere except the one place the tool demands otherwise, and the config documents exactly why.

**Blind spot.** Config expresses policy, not outcome. `.npmrc` can declare `auto-install-peers`, but only `pnpm list` / the lockfile confirm the peer actually resolved the way you meant. Never assume a setting worked; verify it downstream.

### `pnpm exec` vs `pnpm dlx` — installed vs ephemeral

**What it is.** `pnpm exec` runs a binary already installed in the project (pnpm puts package `.bin` entries on PATH for you). `pnpm dlx` fetches a package on demand, runs it once, and discards it — nothing lands in your `package.json` or lockfile.

**How a staff engineer actually uses it.** The distinction is about *reproducibility surface*. Anything that runs in CI or that a teammate must be able to reproduce belongs as a real devDependency invoked with `pnpm exec` (or the bare-script shortcut), because its version is then pinned in the lockfile. `pnpm dlx` is for genuinely one-off, throwaway work — scaffolding a spike, running a migration tool once — where pinning would be noise. The failure mode is `dlx` in a build script: now your build depends on "latest" of a tool, resolved fresh every run, and you've reintroduced exactly the non-determinism the lockfile exists to kill.

**Power move.** Grep your scripts and CI config for `dlx`. Every occurrence in an automated path is a latent reproducibility bug; convert it to a pinned devDependency.

**Blind spot.** Neither command tells you whether the *version* it ran is the one you wanted — `exec` runs whatever the lockfile resolved, `dlx` runs whatever the registry served today. For version certainty you're back to the lockfile.

---

## Choosing under pressure

**"An unexpected package / a duplicate version is installed."** Start with `pnpm why <pkg>` to find who pulled it and whether multiple peer contexts split it. Confirm the exact resolved versions in `pnpm-lock.yaml`. Only then decide between a version bump, a `catalog:` alignment, or an `overrides` pin.

**"It works on my machine but not in CI (or vice versa)."** Don't debug the code first. Diff `pnpm-lock.yaml` between the two environments, and run `pnpm install --frozen-lockfile` locally — if it fails, your lockfile is out of sync with `package.json` and CI is resolving something different. The environment gap is usually resolution, not logic.

**"`node_modules` looks corrupt / a symlink is broken / disk is exploding."** Go to the store layer, not the project. `pnpm store status` for integrity, `pnpm store path` to separate shared-store usage from duplicated copies. Reinstalling blindly wastes the evidence.

**"Recursive command is slow or building the wrong things in the monorepo."** Reach for `--filter` before anything else: `--filter "...<pkg>"` to build a package and its dependents, `--filter "[origin/main]"` to build only what changed. pnpm's topological ordering is automatic; your job is to cut the set down to the affected slice (see [L08](./lessons/L08-filtering-and-topological-execution.md)).

---

## Setup that pays rent

The staff principle: the incident is not the time to add instrumentation. Configure these *before* you need them, so the tools above have something to read when things break.

- **Corepack-pin the pnpm version.** Set `packageManager` in `package.json` and enable Corepack. This makes "which pnpm version resolved this" a non-question across every developer and every CI run — you eliminate an entire class of "works for me" before it starts.
- **`--frozen-lockfile` in CI, always.** It converts a lockfile mismatch from a silent re-resolve into a hard failure. Without it, CI can quietly install a different tree than the one in code review, and you learn about it in production instead of in the pipeline (see [L05](./lessons/L05-lockfile-and-reproducible-installs.md) and [cicd-pipelines](../cicd-pipelines/_index.md)).
- **Cache the pnpm store in CI, keyed on the lockfile hash.** Do this on day one, not when installs get slow. `pnpm store path` tells you what to cache; the lockfile hash is the correct cache key because it changes exactly when the resolved graph changes.
- **Commit the build-script allowlist deliberately.** Decide up front which dependencies may run lifecycle scripts (`onlyBuiltDependencies`) so a new malicious `postinstall` in the tree can't execute without a reviewed change. This is cheap now and priceless during a supply-chain scare.
- **Adopt catalogs early in a monorepo.** Centralizing shared versions in `pnpm-workspace.yaml` via `catalog:` means the next security bump is a one-line change, not a twenty-file sweep — you've pre-built the lever you'll want under pressure (see [L09](./lessons/L09-catalogs-overrides-and-version-control.md)).
- **Standardize strictness in committed `.npmrc`.** Lock in the peer and hoist behavior so every clone installs the same way. A per-developer strictness drift is a bug factory; making it repo policy means the phantom-dependency protection actually protects everyone.

---

## See also
- [Debugging at Staff Level](./debug.md) — the playbook for when these instruments show something wrong
- [Concepts ladder](./concepts.md) — the model these tools operate on
- [monorepos](../monorepos/_index.md) — the workspace patterns `--filter` and catalogs serve
- [supply-chain-security](../supply-chain-security/_index.md) — why the build-script allowlist and lockfile integrity matter
- [nodejs](../nodejs/_index.md) — the resolution model underneath pnpm's non-flat layout
