# pnpm: Fast, Disk-Efficient Package Manager — A Complete Mini-Course

pnpm is a drop-in alternative to npm and Yarn that fixes two chronic Node.js problems: slow installs and disk usage that multiplies with every project. It does this with one architectural bet — a single global content-addressable store, wired into each project through hard links and a strict symlink layout — and that bet ripples through everything else pnpm does, from monorepos to security to CI. By the end of this lesson you'll be able to explain and use pnpm from your first `pnpm install` through architecting and migrating a production monorepo.

The ten levels build directly on each other: 1-2 are the everyday CLI surface; 3-4 are the "why" — the store and the strict node_modules layout that make pnpm behave differently from npm; 5-6 harden a single project (lockfile, config, peers, security); 7-9 scale that project into a monorepo (workspaces, filtering, centralized versions); 10 is the master synthesis — migrating a real project and architecting it for production.

**How to use this lesson:** Read it top to bottom once for the full arc, then use it as a reference — jump to any level when you hit that topic in real work. Ask me to go deeper on any concept, quiz you, or walk through a scenario out loud; I have the full depth behind every section here.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Install pnpm via Corepack, run `pnpm install`, use `add`/`add -D`/`remove`/`update`, understand dependencies vs devDependencies |
| 2 | Beginner | Run scripts (`pnpm run`, shorthand, pre/post hooks), use `pnpm exec` and `pnpm dlx`/`pnpm create` |
| 3 | Novice | Explain and demonstrate the content-addressable store and hard-link mechanism; use `pnpm store path`/`prune` |
| 4 | Novice | Explain the non-flat `node_modules`, the `.pnpm` virtual store, and why phantom dependencies fail under pnpm |
| 5 | Intermediate | Read and reason about `pnpm-lock.yaml`; use `--frozen-lockfile` correctly in CI; read lockfile diffs |
| 6 | Intermediate | Configure pnpm via `.npmrc`/`pnpm` field; resolve peer dependency warnings; manage the build-script approval model |
| 7 | Advanced | Build a pnpm workspace/monorepo with the `workspace:` protocol, shared lockfile, and recursive commands |
| 8 | Advanced | Use `--filter` and topological ordering to scope and sequence monorepo tasks precisely |
| 9 | Expert | Use Catalogs and `pnpm.overrides` to centrally govern dependency versions across a monorepo |
| 10 | Master | Migrate a real project to pnpm, choose `node-linker` deliberately, cache the store in CI, and deploy a pruned artifact |

---

## Level 1 — Your First Install: the pnpm CLI and Why It Exists

**Capability:** Install pnpm (via Corepack or standalone), run `pnpm install` in an existing project and read the output, use `add`/`add -D`/`remove`/`update`, and explain why pnpm exists alongside npm and Yarn.

**Cluster:** installing pnpm; the everyday verbs `install`, `add`, `add -D`, `remove`, `update`; why pnpm exists; `dependencies` vs `devDependencies`; reading `pnpm install` output.

### Teaching

Three tools solve the same problem in the Node ecosystem. **npm** ships with Node itself — it invented `package.json`, `node_modules`, and the npmjs.com registry, and is the universal baseline everything else interoperates with. **Yarn** (Classic, then Berry) came from Facebook engineers chasing faster, more reliable installs, and introduced the lockfile as a first-class concept plus workspaces. **pnpm** ("performant") took the most radical architectural bet of the three: instead of flattening every transitive package into one `node_modules`, it keeps one global content-addressable store and hard-links files into each project. The payoff is installs that are typically fastest on repeat runs, dramatically less disk usage across multiple projects, and — as a side effect of the layout — much stricter dependency access rules that catch bugs the other two hide. Crucially, pnpm is otherwise compatible with the same `package.json` format and the same npm registry; adopting it is a local tooling swap, not an ecosystem migration.

The mental picture worth keeping: npm and Yarn work like a photocopier — every project that needs lodash gets its own physical pile of files, so ten projects mean ten copies. pnpm works like a library that owns one physical copy of every book and hands out shelf-location cards instead of photocopies. That one idea explains pnpm's speed and its disk savings, and you'll see it made literal in Level 3.

`package.json`'s two central sections are `dependencies` (packages your program needs at *runtime* — what ships to users, what a published library pulls into consumers) and `devDependencies` (packages needed only to build or test — TypeScript, ESLint, test runners; skipped by `pnpm install --prod` and never pulled into consumers of a published package). Getting this split wrong bloats every downstream consumer of your library, so the heuristic is simple: does your compiled/running output actually `import` this at runtime? If yes, `dependencies`. If it's only in your `tsconfig`, test runner, or bundler, it's `-D`.

Version ranges in `package.json` — `^1.0.0` (compatible with 1.x, i.e. `>=1.0.0 <2.0.0`), `~1.0.0` (compatible with 1.0.x), or an exact pin — express *intent*, not a fixed answer. pnpm resolves the range to one exact version at install time and writes that exact version into the lockfile (full depth in Level 5).

**Corepack** is Node's built-in package-manager version manager. Rather than installing pnpm globally and hoping everyone on the team has the same version, you enable Corepack once (`corepack enable`) and let the `"packageManager"` field in `package.json` (e.g. `"pnpm@9.0.0"`) pin the exact version every contributor and CI run uses — eliminating a whole class of "works on my machine" mismatches. Corepack downloads and caches the pinned version transparently the first time it's needed.

When you run `pnpm install`, pnpm: reads `package.json` and `pnpm-lock.yaml`; resolves the full dependency graph (direct + transitive); downloads anything not already in the global store; hard-links the needed files into a `.pnpm` virtual store inside `node_modules`; creates symlinks so your code can resolve what it imports; and prints a summary (packages added, packages reused from the store, time taken). The first install of any given package pays the network cost; every later install anywhere on the machine reuses the store and just links — this is the entire mechanism behind pnpm's reputation for speed.

`pnpm add <pkg>` does three things at once: fetches/reuses the package, adds it to `dependencies` in `package.json`, and pins the resolved version in the lockfile. `pnpm add -D <pkg>` routes it to `devDependencies` instead. `pnpm remove <pkg>` reverses this (files stay in the global store in case another project needs them — cleanup is a separate, explicit step). `pnpm install` with no arguments does something different from `add`: it only *syncs* `node_modules` to match what's already declared — it does not add new packages. `pnpm update` is different again: it re-resolves version ranges to find newer matching versions and rewrites the lockfile — an intentional upgrade, not a sync. Two more everyday commands: `pnpm list` (what's installed, with `--depth` to control transitive visibility) and `pnpm why <pkg>` (traces whether a package is a direct dep or was pulled in transitively — invaluable for auditing).

**Prove it:** Take an existing repo, install pnpm via Corepack (`corepack enable && corepack prepare pnpm@latest --activate`), run `pnpm install`, then add one runtime dep and one dev dep — and narrate out loud exactly what changed in `package.json` and what pnpm printed after each command.

---

## Level 2 — Scripts, Binaries, and One-Off Tools

**Capability:** Run project scripts with `pnpm run` and its shorthand, understand `pre`/`post` lifecycle hooks, use `pnpm exec` for locally installed binaries, `pnpm dlx` for ephemeral tools, and `pnpm create` for scaffolding.

**Cluster:** `pnpm run` and the implicit shorthand; lifecycle scripts; where binaries live and how PATH injection works; `pnpm exec` vs `pnpm dlx`; `pnpm create`.

### Teaching

Three commands, three distinct jobs. `pnpm run <name>` executes an entry from the `scripts` object in `package.json` — this is the kitchen's order-ticket system: a known recipe fires for a known ticket. Crucially, pnpm temporarily prepends `node_modules/.bin` to `PATH` for the duration of the run, which is why you can write `"lint": "eslint src"` with no path — during the run the shell finds `eslint` in `.bin` as though it were a global command. For any script name that isn't a pnpm reserved word (things like `install`, `add`, `remove`, `publish`), you can drop `run` entirely: `pnpm build` is identical to `pnpm run build`. When a script name collides with a reserved word, the shorthand silently misfires — use the explicit `run` form when in doubt.

**Lifecycle scripts** follow the `pre<name>`/`post<name>` naming convention: if `prebuild` and `postbuild` exist, running `pnpm build` automatically executes all three in order — you never invoke the hooks directly. Note that pnpm's automatic execution of `pre`/`post` for arbitrary custom script names has changed across versions (governed by `enable-pre-post-scripts`), so for anything load-bearing (like type-checking before a build), it's more robust to chain explicitly: `"build": "pnpm run typecheck && vite build"`.

Every package that ships an executable (ESLint, TypeScript, Vite) places a shim in `node_modules/.bin/`. Under the hood these shims resolve back through the symlinked layout into the content-addressable store (Levels 3-4 explain why), but for now: after `pnpm install`, your dependencies' CLIs are simply there.

`pnpm exec <binary>` runs a binary from your project's local `node_modules/.bin` directly — no `package.json` script entry needed, no wrapping required. It's equivalent to `./node_modules/.bin/<binary>` with cross-platform normalization. It **only** looks locally — it will not fall through to a globally installed binary, and it fails if the package isn't a local dependency. Use it for interactive/debug invocations, CI steps, or passing flags that would be awkward to hardcode into a script.

`pnpm dlx <package>` ("download and execute") is categorically different: it fetches the package into a temporary, isolated location — not your project's `node_modules` — runs it once, and discards it. Nothing touches `package.json` or the lockfile. Use it for scaffolding tools, one-time utilities, or evaluating a tool before committing to it. The critical failure mode to avoid: using `dlx` for a tool your team runs *every* CI build — that re-fetches (or cold-cache-waits) every run and bloats build time; if you use something regularly, install it as a `devDependency` and reach it via `exec` or a script instead, so the lockfile pins its version.

`pnpm create <template>` is a thin wrapper over `dlx` specialized for `create-*` scaffolding packages: `pnpm create vite my-app` is exactly `pnpm dlx create-vite my-app` — pnpm auto-prepends `create-`. Don't include the `create-` prefix yourself when using `pnpm create`, or you'll end up asking for a package like `create-create-vite` that doesn't exist.

One more mechanical detail worth internalizing: to pass a flag through a `pnpm run` script to its underlying binary, you need the `--` separator (`pnpm lint -- --fix`), because otherwise pnpm tries to interpret the flag itself. `pnpm exec` doesn't need this — it passes everything through directly.

**Prove it:** Wire up `dev` and `build` scripts, run a project-local linter with `pnpm exec`, scaffold a throwaway project with `pnpm dlx`, and be able to say clearly when `exec` is right versus when `dlx` is right.

---

## Level 3 — The Content-Addressable Store and Hard Links

**Capability:** Explain that pnpm's global store is keyed by file content hash and that installs hard-link (or reflink/copy) from it; locate the store; use `pnpm store path`/`prune`; explain why this makes repeat installs fast and saves disk.

**Cluster:** the content-addressable store; hard links; reflink/copy fallback; the store vs. the package (tarball) cache; the virtual store, briefly previewed.

### Teaching

This is pnpm's flagship mechanism, and it's worth understanding at the filesystem level, not just the marketing level. When pnpm downloads a package it unpacks the tarball and, for every individual file, computes a hash of that file's content. The file is stored at a path derived from that hash inside the global store — **content-addressable** means the address is the content, not the package name or version. This has real consequences: two packages that happen to ship an identical file (a shared license text, say) get exactly one store entry between them; a patch release that changes only three files means only three new hashes get added — everything else keeps pointing at existing store entries; and corrupted files are detectable, because if bytes don't match their hash, pnpm knows something's wrong. The store is append-only during normal installs — entries are removed only by explicit pruning.

The mechanism that gets files from the store into your project without copying them is the **hard link**: a directory entry that points directly at an inode — the kernel structure tracking a file's actual data blocks. Two hard links to the same inode are indistinguishable to the kernel; neither is "the original," and deleting one doesn't free the data — only when the last link disappears does the OS reclaim the blocks. pnpm calls the equivalent of `link(store_path, node_modules_path)`, which is a microsecond-scale syscall regardless of file size — a 5MB bundle links exactly as fast as a 1KB manifest, because no bytes move.

Hard links have one hard constraint: both paths must be on the same filesystem volume. pnpm's fallback chain handles this gracefully: hard link first (same volume); **reflink** (copy-on-write clone) on filesystems that support it (Btrfs, APFS, XFS w/ reflink) — nearly as efficient, since blocks are only duplicated if one copy is later written; full copy as the last resort, which degrades to npm-level performance and disk usage but stays correct. Cross-volume setups (store on an external drive, a Docker container mounting the store from the host but the project on the overlay filesystem, or different drive letters on Windows) silently fall into this fallback — no error, just no sharing, which is worth knowing when disk savings don't materialize as expected.

Two closely related but distinct concepts: the **store** holds actual file content addressed by hash — this is the permanent, shareable backing data. The **package cache** (tarball cache) holds raw downloaded `.tgz` files keyed by package name+version — its job is to avoid re-downloading, and it populates the store when unpacked. In casual conversation "pnpm's cache" usually means both together; `pnpm store path` and `pnpm store prune` operate on the file store specifically.

A first look at the **virtual store**: inside `node_modules/.pnpm`, pnpm keeps every resolved package at every version, each with its own `node_modules` subfolder of its own dependencies — itself populated by hard links from the global store. The top-level `node_modules` holds only symlinks into this virtual store, and only for packages you actually declared. That's the subject of Level 4; here, just note that the virtual store's contents are themselves reached via the exact hard-link mechanism you just learned.

Two everyday commands close the loop: `pnpm store path` prints the absolute store location (varies by OS — don't hardcode it, verify per machine). `pnpm store prune` removes store entries no longer referenced by any installed project, safe to run any time; anything pruned that's needed later is simply re-downloaded.

A concrete way to *see* the mechanism: install the same sizable package (e.g. `typescript`) in two separate projects, then compare inode numbers for the same file in each (`ls -i`) — if hard links are active they're identical, and `stat`'s `Links:` field will read 2 or more. Common gotcha: naive `du -sh` on each project separately makes both look full-size, because `du` only recognizes shared inodes it sees within a single invocation — run it over both directories together (or trust inode inspection) for the true picture.

Never edit a file inside `node_modules` directly: because it's hard-linked, you'd be mutating the one physical copy every other project sharing that version also sees. For legitimate patches, `pnpm patch` (Level 9) is the correct tool.

**Prove it:** Install the same large dependency in two separate projects, locate the store with `pnpm store path`, and demonstrate — via disk usage or inode inspection — that the files are shared rather than duplicated.

---

## Level 4 — The Symlinked node_modules and No Phantom Dependencies

**Capability:** Explain why pnpm's `node_modules` is not flat, what lives in `.pnpm`, how Node resolution still works through symlinks, what a phantom dependency is, and how pnpm's layout makes phantom imports fail loudly. Know `node-linker` modes at a conceptual level.

**Cluster:** non-flat `node_modules`; the `.pnpm` virtual store; symlinks from `node_modules/<pkg>` into `.pnpm`; Node resolution through symlinks; phantom (undeclared) dependencies; `node-linker` modes (`isolated`/`hoisted`/`pnp`).

### Teaching

npm and classic Yarn **hoist**: when you depend on `express`, every one of express's transitive dependencies — `accepts`, `body-parser`, `debug`, and so on — gets dumped directly into your project's top-level `node_modules`, alongside express itself. Node's module resolution algorithm walks up the directory tree looking for `node_modules`, so `require('debug')` finds the hoisted copy even though *you* never declared `debug` anywhere. This works — until it doesn't: if express later drops its dependency on `debug`, or the hoisting lottery lands differently in a fresh environment, your code silently breaks. You shipped an invisible dependency, and you have no record that you ever relied on it.

pnpm refuses to hoist. It uses a two-level structure. **Level one — the virtual store at `node_modules/.pnpm`:** every package in the resolved graph, direct and transitive alike, gets its own `<package>@<version>` directory, each containing a `node_modules` subfolder holding exactly what *that* package itself declared (hard-linked from the global store, per Level 3). **Level two — symlinks at the top of `node_modules`, but only for what you declared:** your project's `package.json` gets a matching symlink per direct dependency, pointing into `.pnpm`. Nothing else appears at the top level. `debug` exists in the store and in `.pnpm` — it's just not reachable from your code unless you declared it.

How does express's own internal `require('debug')` still work if express itself is only a symlink? Node resolves symlinks *before* walking up the tree. When express (really `.pnpm/express@4.18.2/node_modules/express/`) does `require('debug')`, Node looks in that real directory's own `node_modules`, finds `debug` sitting right there (because it's *express's* declared dependency), and resolves successfully. The symlink is the bridge from your declaration to the real location; the virtual store is what enforces isolation between different packages' transitive dependency sets. This is the whole trick — it looks completely normal from inside any given package's perspective, while remaining strict from your project's perspective.

A **phantom dependency** (a.k.a. ghost dependency) is exactly what it sounds like: your code `require`s or `import`s something absent from your own `package.json`, relying on a transitive dependency some other package happened to pull in and a hoisting manager happened to expose. Under npm/Yarn, phantoms are nearly invisible and can survive for months — until a transitive dep is upgraded away, or CI's hoisting lands differently, and then it's a confusing, hard-to-reproduce break. Under pnpm, the same code fails immediately and loudly at `require`-time with `Cannot find module`. This is not pnpm being obstinate — pnpm is surfacing a bug that always existed; it just used to be hidden.

pnpm's node layout is selectable via **`node-linker`**: `isolated` is the default (the symlink + virtual store scheme above — strict, fast, disk-efficient); `hoisted` produces an npm-like flat layout — useful as a migration aid or for a tool that genuinely can't follow symlinks, but it trades away phantom-dependency protection entirely; `pnp` is Yarn-style Plug'n'Play with no `node_modules` at all, resolved via a generated map — the strictest of the three but requiring framework support. The right default for greenfield work is always `isolated`; reach for `hoisted` only when a specific tool demonstrably breaks under symlinks, and treat it as temporary while you push for an upstream fix.

The hands-on proof worth internalizing: install `express` (which pulls in `debug` transitively), then write code that does `require('debug')` without ever declaring it — it fails under pnpm with `Cannot find module 'debug'`, and the exact same file would have silently succeeded under npm. Running `pnpm add debug` fixes it permanently, in a way that survives express changing its own dependencies later, because now *you* own the declaration. This discipline compounds: the lockfile (Level 5) is only trustworthy if declarations are complete; peer handling (Level 6) assumes a clean graph; workspace inter-package links (Level 7) require the same explicitness for local packages that depend on each other.

**Prove it:** Import a package your project never declared, watch it fail under pnpm, add it to `package.json`, watch it resolve — and explain clearly why the identical code would have "worked" under npm.

---

## Level 5 — The Lockfile and Reproducible Installs

**Capability:** Know what `pnpm-lock.yaml` records and why it must be committed; run `--frozen-lockfile` in CI and explain its guarantee; read a lockfile diff in code review; understand that the lockfile encodes the whole resolved graph.

**Cluster:** what the lockfile records (versions, integrity hashes, dependency graph, resolution settings); why commit it; `--frozen-lockfile`; how normal `install` updates the lockfile vs. honoring it; reading diffs; integrity verification against the store.

### Teaching

`package.json` is the recipe — expressive and intentionally flexible (`^18.0.0` covers dozens of published versions). `pnpm-lock.yaml` is the mise-en-place sheet: the *exact* resolved version of every package in the entire graph, not just your direct declarations, plus a cryptographic hash of every tarball, so the content on disk can be verified against what was resolved at lock time. Commit it, and every machine — your laptop, a colleague's, CI — installs an identical tree. Skip it, and "latest compatible" resolves fresh and independently everywhere, which is exactly how subtle, hard-to-bisect breakage enters a codebase.

`pnpm install` actually runs two distinct phases. **Resolution:** reads every `package.json`, fetches registry metadata for the entire transitive graph, and picks one exact version per package satisfying all ranges simultaneously — producing a fully flattened version map. **Installation:** fetches the tarballs matching those resolved versions, verifies integrity, populates the store, and builds the symlinked tree from Level 4. `pnpm-lock.yaml` is the serialized output of the resolution phase — writing it to disk means resolution never has to re-run unless you explicitly ask it to.

Inside the file: `lockfileVersion` is a format marker pnpm uses to detect incompatible-version mismatches (if wrong, pnpm refuses to use the file rather than silently misreading it — pin your team's pnpm major version to avoid this). `settings` bakes in resolution-affecting config at write time (e.g. `autoInstallPeers`) so pnpm can detect drift if config changes later. `importers` is one entry per workspace package (just one in a single-package repo), mapping each declared *specifier* (e.g. `^4.18.0`) to its pinned *resolved version* (e.g. `4.18.2`) — the bridge between intent and reality. `packages` is the heart of the file: every unique `package@version` anywhere in the graph — including transitives you never declared — gets an entry with a `resolution.integrity` (sha512 hash of the tarball), its own `dependencies`/`optionalDependencies` (pinned exact versions, which is *why* the file encodes the full graph rather than just top-level pins), plus `engines`/`os`/`cpu` platform constraints, a `dev: true` marker for dev-only subtrees, and `hasBin: true` where relevant.

**`--frozen-lockfile`** is the CI guarantee: pnpm skips resolution entirely, reads the lockfile as gospel, and fails loudly (non-zero exit) rather than silently updating it if the lockfile is missing or `package.json` implies a different resolution. This converts `pnpm install` from "give me a good install, possibly rewriting the lockfile" into "reproduce the exact recorded graph or fail." The practical payoff: a developer who forgets to commit an updated lockfile after bumping a dependency gets caught in the PR, not three weeks later during a production bisect. Rule of thumb: **CI always uses `--frozen-lockfile`; local development never does** (plain `pnpm install` or `pnpm add`) — these are different modes for different purposes, and using the wrong one in the wrong place is a common, confusing mistake.

Integrity verification is a two-layer guarantee: the lockfile records the *expected* hash at resolution time; installation *proves* the bytes match by recomputing sha512 against the downloaded (or already-stored) file and refusing to proceed on mismatch. Once a file is in the store it's never re-downloaded — it's hard-linked straight in — but if pnpm ever re-validates something you expected to be cached, that's it catching a real discrepancy, not being paranoid for no reason.

Normal `pnpm install` (no `--frozen-lockfile`) re-runs resolution only when it detects the lockfile might be stale: a changed dependency specifier in `package.json`, a missing lockfile, or a `lockfileVersion`/`settings` mismatch against current config. Crucially, re-resolution is conservative — pnpm tries to keep existing pins and only touches what the change actually requires. This is why reading a diff matters: bumping one direct dependency's range can cascade into many changed lines if shared transitives get pulled forward, but it can also touch almost nothing if the bump doesn't affect the shared parts of the graph. When reviewing a lockfile diff, look for: the changed `importers` entry (top-level signal); the removed old `packages` entry and the new one with a different integrity hash; any transitive entries that moved as a ripple effect; and — just as importantly — the transitive entries that *didn't* move, meaning they were shared elsewhere in the tree at a version that still satisfied everyone. Treat "bump axios to latest" PRs with real scrutiny: the nominal change looks small, but an unexpected transitive major bump hiding in the same diff is a real risk that a glance at just the top line would miss.

Lockfile merge conflicts should never be hand-resolved — after resolving `package.json` conflicts, delete `pnpm-lock.yaml` and regenerate it with a fresh `pnpm install`, then commit that. A hand-patched lockfile was never actually produced by pnpm and its guarantees no longer hold.

**Prove it:** Configure CI to run `pnpm install --frozen-lockfile`, deliberately bump a dependency, and read the resulting `pnpm-lock.yaml` diff well enough to explain exactly what changed and why — as if writing the PR description yourself.

---

## Level 6 — Configuration and Peer Dependency Handling

**Capability:** Configure pnpm via `.npmrc` and the `pnpm` field; understand peer-dependency-aware instancing; read and act on peer warnings; manage `auto-install-peers` and optional peers; manage the build-script approval model; use hoist patterns surgically.

**Cluster:** `.npmrc` and the `pnpm` field in `package.json`; peer dependency resolution via distinct instances per peer context; reading/resolving peer warnings; `auto-install-peers`; optional peers; build-script approval (`onlyBuiltDependencies`); hoist patterns.

### Teaching

Configuration flows through a priority order: CLI flags (highest), project `.npmrc`, workspace `.npmrc`, user `~/.npmrc`, global config, then pnpm's built-in defaults. `.npmrc` uses classic `key=value` syntax and is the right home for install-time behavior (store location, concurrency, hoisting, peer handling). The `"pnpm"` field in `package.json` is different in kind — it's for resolution-affecting, structural, team-shared rules (`peerDependencyRules`, `packageExtensions`, `onlyBuiltDependencies`) that should be committed and reviewed like code, not left to individual machines' `.npmrc` files.

**Peer dependencies** express "I work alongside host X at version Y; don't bundle X for me, expect it already present." A plugin ecosystem — bundler plugins, ESLint plugins, Babel presets — leans on this constantly. npm's flat layout handles peers implicitly and fragilely: it hoists everything and hopes the peer requirement happens to be satisfied by whatever landed at the root. pnpm does something structurally different: **peer-dependency-aware instancing**. When different consumers in your graph require a package alongside different peer versions, pnpm creates *distinct* virtual-store entries for that package — one per unique peer context — rather than forcing everyone onto one ambiguous shared copy. You can see this directly in `.pnpm` directory names, which carry the peer context as a suffix: `babel-loader@8.3.0_webpack@5.88.0` alongside `legacy-plugin@1.0.0_webpack@4.46.0`. Both are still hard-linked from the same shared store underneath, so this precision costs no meaningful disk.

Peer warnings look like:
```
✕ unmet peer eslint@">=3.0.0": found 8.50.0
✕ unmet peer react@"^17.0.0 || ^18.0.0": found 16.14.0
```
The first is often benign — the found version genuinely satisfies the declared range, and pnpm is just being visible about it. The second is real trouble. **Read every warning before deciding it's noise** — that discipline is the entire point of this lesson. `auto-install-peers=true` (the default in recent versions — verify against your pnpm's docs) silently adds missing peers as regular dependencies, which is convenient but can surprise you with an undeclared-feeling package suddenly appearing in your graph; the more disciplined choice for a team project is `auto-install-peers=false`, reading every warning, and installing peers explicitly so the graph reflects intent. A peer can be marked optional via `peerDependenciesMeta: { pkg: { optional: true } }` in the *declaring* package — pnpm silently accepts its absence.

The **build-script approval model** is pnpm's supply-chain security feature: `postinstall`/`preinstall`/`install`/`prepare` lifecycle scripts can execute arbitrary code on your machine the moment you install a package, so pnpm requires an explicit allowlist before running any of them. Packages not on the list have their scripts silently skipped, with a notice printed (`Ignored build scripts: esbuild — Run "pnpm approve-builds" to pick which to build.`). The list lives in `package.json` under `pnpm.onlyBuiltDependencies` (an explicit allowlist — the more auditable, more secure posture) or, less preferably, `pnpm.neverBuiltDependencies` (a blocklist). `pnpm approve-builds` runs interactively, lets you approve/deny each candidate, and writes the result to `package.json` for you. The discipline that matters here: before approving anything you didn't consciously choose to install, run `pnpm why <package>` to trace how it got into your graph, and don't approve what you can't explain.

**Hoist patterns** are the surgical escape hatch for tools that scan `node_modules` expecting a flat layout (older CLIs, some IDE integrations): `public-hoist-pattern[]=eslint*` promotes only matching packages to the root while everything else stays strictly isolated. `shamefully-hoist=true` is the nuclear, deliberately-named-to-discourage-use option that replicates npm's fully flat layout — it should be a temporary diagnostic measure at most, never a permanent setting, because it reopens the entire phantom-dependency door from Level 4.

Two more precision tools: **`peerDependencyRules`** (in `package.json → pnpm`) lets you surgically manage peer noise without a blanket switch — `ignoreMissing` (glob patterns to suppress "missing" warnings for), `allowedVersions` (tell pnpm a specific installed version satisfies a peer range even if strict semver disagrees — use only after manually verifying compatibility), and `ignore` (suppress all warnings for named packages — reserved for cases you've fully investigated, never for silencing noise you haven't read). **`packageExtensions`** lets you patch a third-party package's *metadata* in place — adding missing `peerDependencies` a package forgot to declare — without forking it; the key is `"package-name@version-range"` and you can only add fields, never remove existing ones.

**Prove it:** Resolve a real peer-dependency warning in a project with a plugin ecosystem, and explicitly approve a dependency's build script via `pnpm approve-builds` rather than disabling the safeguard wholesale.

---

## Level 7 — Workspaces: Building a Monorepo

**Capability:** Define a workspace with `pnpm-workspace.yaml`, distinguish root from members, link local packages via `workspace:`, run scripts recursively with `-r`, and understand the single shared lockfile at scale.

**Cluster:** `pnpm-workspace.yaml`; workspace root vs. members; the `workspace:` protocol; shared vs. per-package dependencies; `-r` recursive runs; shared root lockfile; store/strictness benefits carrying over to monorepo scale.

### Teaching

A monorepo collapses the publish-and-wait cycle of independently-versioned packages: instead of team A publishing a library, waiting for CI, and team B bumping their `package.json`, all packages live in one repo, and a dependent package links directly to source on disk. Edit the dependency, the consumer sees it immediately (compile step permitting) — no publish loop.

pnpm's implementation is a single manifest: **`pnpm-workspace.yaml`** at the repo root, with a `packages` key listing glob patterns (`packages/*`, `apps/*`). Every directory matching those globs and containing a `package.json` is a **workspace member**. pnpm reads this into an in-memory name-to-disk-path map, consulted every time a dependency resolves.

When a member declares a dependency on another member, it uses the **`workspace:` protocol** instead of a version range: `"@myrepo/utils": "workspace:*"`. This tells the resolver to skip the registry entirely and look up the internal map. At install time this produces a **live link** — a symlink from the consumer's `node_modules/@myrepo/utils` straight into the actual source directory of `utils`. Change a source file in `utils`, and `app` sees it immediately with no reinstall (though any compile step for `utils` itself still needs to run). External dependencies still flow through the normal virtual store and hard-link mechanism from Levels 3-4 — only internal, in-workspace dependencies get this direct source-tree symlink treatment.

There is exactly **one `pnpm-lock.yaml`** at the workspace root, governing every member's external dependencies together, fully deduplicated — if `utils` and `app` both want `lodash@^4`, there's one lockfile entry and one physical store copy, the same deduplication story from Levels 3 and 5, now automatically spanning package boundaries.

The **workspace root** itself has its own `package.json`, typically holding shared tooling (TypeScript, ESLint, test runners) and coordination scripts, and it's almost always marked `"private": true` so it can never be accidentally published — it's a coordination shim, not a distributable artifact. Adding a dependency directly at the root requires the explicit `-w`/`--workspace-root` flag (`pnpm add -D -w typescript`) — pnpm refuses a bare root-level add as a safety guard against accidentally polluting every member.

At **publish time**, `workspace:*` gets rewritten to the real concrete version of the referenced package (`workspace:^` rewrites to a caret range instead). This means the workspace protocol is purely a local-development convenience: the tarball that actually reaches the registry is valid for any consumer, pnpm-based or not. The catch: if you publish a package that depends on another workspace member via `workspace:`, that dependency must *also* be published (to the same registry) — publishing one member while its internal dependency remains private breaks installs for anyone who pulls the published one.

Two everyday operational commands: `pnpm --filter <pkg> add lodash` installs into exactly one member's `package.json` (root lockfile updates; store dedupes as always) — this is your first taste of `--filter`, which Level 8 develops fully. `pnpm -r <script>` (`-r`/`--recursive`) broadcasts a script to every member that defines it — but note `-r` alone gives **no ordering guarantee**; if `app`'s build consumes compiled output from `utils`, running both under bare `-r` can race or fail. That gap is exactly what Level 8 closes.

Common early mistakes: running `pnpm install` from *inside* a member directory instead of the workspace root (ambiguous, sometimes producing a stray nested lockfile — always install from the root); using a bare semver range instead of `workspace:*` for an internal dependency (hits the registry, fails or silently uses stale published code instead of your local source — no live link at all); importing a sibling package by relative path instead of by name (bypasses `node_modules` resolution entirely and breaks the moment the package is published standalone); and forgetting the workspace manifest's glob doesn't actually match where a package physically lives, which surfaces as a confusing "workspace package not found" on a `workspace:` reference.

**Prove it:** Create a workspace with at least two packages where one depends on the other via `workspace:*`, run a build recursively across both, and confirm — by inspecting the symlink — that the local link, not a registry download, was used.

---

## Level 8 — Filtering and Ordered Task Execution

**Capability:** Use `--filter` fluently by name, path, and dependency relationship (`...pkg`, `pkg...`); filter by files changed relative to a git ref; understand pnpm's default topological ordering for recursive runs; choose `--parallel` correctly.

**Cluster:** `--filter`; `...pkg` / `pkg...` propagation; filtering by changed files (`[origin/main]`); topological ordering; parallel vs. sequential recursive runs; composing filters.

### Teaching

Once a workspace has more than a handful of packages, running every task against every package on every change becomes wasteful and, worse, order-fragile. The mental model: a factory floor where Station A's output feeds Station B feeds Station C. Change A's design and you must rebuild the whole downstream chain — but you should leave untouched stations on an unrelated product line completely alone. pnpm builds an internal directed acyclic graph (DAG) of the workspace from every member's `dependencies`/`devDependencies` edges that resolve via `workspace:`, and it exploits two properties of that graph: **reachability** (from any node, walk to all ancestors it depends on, or all descendants that depend on it) and **topological sort** (an ordering where every package appears after everything it depends on).

`--filter` (short `-F`) is a predicate over that graph. Selector forms, and the propagation operator that makes them powerful:

| Selector | Meaning |
|---|---|
| `@scope/pkg` | Exactly that package |
| `./path/to/pkg` | Package rooted at that directory |
| `...@scope/pkg` | That package **plus everything that depends on it** (dependents) |
| `@scope/pkg...` | That package **plus everything it depends on** (dependencies) |
| `...@scope/pkg...` | Both directions |
| `{./packages/**}` / `./packages/**` | Glob over package directories |
| `[origin/main]` | Packages with files changed relative to that git ref |
| `...[origin/main]` | Changed packages plus their dependents |

The ellipsis (`...`) is the "spread in this direction" operator. The mnemonic that actually sticks: dependents sit conceptually *above* a package, so pulling in what's above puts the dots *before* the name (`...pkg`); dependencies sit *below*, so pulling those in puts the dots *after* (`pkg...`). Getting this backwards is a very common real mistake — you rebuild a package's (nonexistent) dependencies instead of everything downstream that actually needed the rebuild. Multiple `--filter` flags are unioned (OR), and selector forms mix freely (e.g. changed-packages-and-dependents, plus one package unconditionally).

**Topological ordering** is the default for recursive commands: `pnpm -r build` (or any filtered recursive command) streams execution so packages with no pending dependencies start immediately, and as each package finishes, pnpm unblocks whatever was waiting on it — siblings with no dependency relationship to each other run concurrently once unblocked. `--parallel` throws this away entirely and starts every matched package simultaneously regardless of dependency edges — correct and fast for order-independent tasks like linting or isolated unit tests, actively dangerous for build tasks where one package imports another's compiled output (you'll get intermittent "Cannot find module" from a race, not a deterministic failure, which makes it a nasty one to debug if you don't already know the mechanism). `--stream` interleaves live output from concurrent processes prefixed by package name — useful in small workspaces, often an unreadable wall of noise once you're running a dozen packages in parallel; the buffered default (each package's full output printed together on completion) trades liveness for readability at scale.

The `[origin/main]` mechanism works by shelling out to `git diff --name-only origin/main...HEAD`, mapping changed files back to the workspace packages that own them, and using that as the initial filter set; prefixing with `...` expands it to include every transitive dependent, which is the actual CI-safe incantation — it doesn't just skip untouched packages, it guarantees that anything consuming a changed package gets rebuilt and retested too. This requires two things commonly missed in CI: a non-shallow git checkout (`fetch-depth: 0` in GitHub Actions — a shallow clone makes `origin/main` unreachable from `HEAD` and the diff silently returns nothing or errors) and an explicit `git fetch origin main` immediately before the filtered command, since `[origin/main]` diffs against the remote ref as your local clone currently understands it, which can be stale if you haven't fetched recently.

Two more precision notes: path-based filters require the `./` prefix (`--filter "./packages/**"`) — omit it and pnpm reads the string as a literal package name instead of a glob, matching nothing. And `pnpm -r <script>` silently skips any package that doesn't define that script — intentional, but it means a missing `build` script in one package won't error, it'll just quietly not run, which can hide gaps if you assumed universal coverage.

**Prove it:** In a multi-package workspace, run a build filtered to one package plus everything that depends on it (`...pkg`); separately, run a build filtered to only packages changed since `origin/main`; and be able to explain out loud the topological order pnpm actually chose in each case.

---

## Level 9 — Catalogs, Overrides, and Centralized Version Control

**Capability:** Define shared versions once via Catalogs and the `catalog:` protocol; use `pnpm.overrides` to force a transitive dependency version repo-wide; use `pnpm patch` when a version bump alone won't fix things; reason about the governance tradeoffs.

**Cluster:** catalogs and the `catalog:` protocol; named catalogs; `pnpm.overrides` (including scoped overrides and redirects); `pnpm patch`; governance tradeoffs of centralizing versions; override vs. code-fix.

### Teaching

Picture a hotel chain where every property orders its own linens independently — technically fine, until an audit reveals one property is still using a recalled supplier, and there's no single place to fix that. **Catalogs** are the master vendor list: define `react: "^18.3.0"` once, in `pnpm-workspace.yaml`, under a `catalog:` key, and every member package references it by name — `"react": "catalog:"` — instead of repeating (and inevitably drifting on) the version string. This solves a real, statistically-inevitable monorepo failure mode: over months of independent development across twenty packages, someone upgrades React in one place and not the others, and even though the shared store means no disk cost, mismatched React instances at runtime cause real, often confusing bugs. The `catalog:` string is a **protocol specifier** exactly like `workspace:` — it evaporates at resolution time; the lockfile records the real resolved version (`18.3.1`), never the literal string `catalog:`.

**Named catalogs** extend this for groups of packages that must intentionally diverge — a legacy package still requiring React 17 while the rest of the monorepo is on React 18:
```yaml
catalogs:
  default:
    react: "^18.3.0"
  legacy:
    react: "^17.0.2"
```
referenced as `"react": "catalog:legacy"`. The bare `catalog:` always means the `default` catalog.

**Overrides** operate at a completely different layer: catalogs govern what you *declare*; `pnpm.overrides` governs what pnpm actually *resolves*, including packages you never directly depend on. The canonical scenario: a framework you depend on (and don't own the source of) pulls in a vulnerable transitive version of some package, and a CVE demands you force a fix repo-wide immediately. In root `package.json`:
```json
{ "pnpm": { "overrides": { "axios": ">=1.6.0" } } }
```
Every resolution of `axios` anywhere in the graph now uses this range regardless of what any individual manifest declared — the override wins over all declared specifiers. You can scope an override to a specific parent (`"some-framework>axios": ">=1.6.0"` only intercepts axios when resolved as a *direct* dependency of `some-framework` — critically, only one level deep; a chain of `A -> C -> B` needs the scope written as `C>B`, not `A>B`), and you can even redirect a package entirely to a different published name via the `npm:` protocol (`"old-broken-package": "npm:new-fixed-fork@^2.0.0"`) as a fork escape hatch. After applying an override and running `pnpm install`, `pnpm why <pkg>` shows every consumer now resolving to the same forced version — proof the override actually reached the whole graph, not just the parts that would have picked the patched version anyway.

**`pnpm patch`** is a related but categorically heavier tool: rather than forcing a different *version*, it lets you apply a local *code* diff to a specific installed package version when no published release contains the fix you need (`pnpm patch pkg@1.2.3`, edit the extracted temp copy, `pnpm patch-commit <dir>` writes the diff and registers it in `pnpm.patchedDependencies`, reapplied automatically on every future install). Default to an override when only the version number matters; reach for `pnpm patch` only when you must change actual code, since patches carry ongoing maintenance burden — they can silently fail to reapply cleanly when upstream ships a new version that touches the same lines you patched.

The governance tradeoff is the real substance of this level: a catalog entry lets one edit ripple atomically across every consumer, but it can also force an unready package to upgrade before its ecosystem has caught up. An override lands a security fix instantly and graph-wide, but it can just as easily *mask* a real incompatibility rather than fix it — forcing `lodash` to `^4.17.21` when some dependency was actually built and tested against `lodash@3.x` APIs that were removed in v4 doesn't make the incompatibility disappear, it just hides it until a code path nobody's tests cover reaches production. **The overriding principle: overrides are emergency levers, not architecture.** Every override should carry a comment or linked issue explaining why it exists, and a plan to remove it once upstream ships the real fix — a permanent, undocumented override is technical debt that silently breaks as its pinned version ages relative to the rest of the ecosystem. A related, very achievable discipline: after applying any override, run the *entire* monorepo's test suite before considering it safe, not just the package you were patching.

**Prove it:** Define a catalog entry consumed by multiple workspace packages; separately, apply an override to pin a vulnerable transitive dependency, and verify via the lockfile (and `pnpm why`) that the override took effect everywhere it should have.

---

## Level 10 — Migration and Architecting a pnpm-Based Repo

**Capability:** Migrate a real npm/yarn project to pnpm end to end; choose `node-linker` deliberately for resistant ecosystems; design CI store-caching; use `pnpm deploy` for a pruned artifact; understand publish-time rewriting of `workspace:`/`catalog:` specifiers; verify uncertain behavior against current docs.

**Cluster:** migrating from npm/yarn (`pnpm import`, dropping the flat layout, fixing phantom-dependency fallout); choosing `node-linker` for resistant ecosystems; CI store caching strategy; `pnpm deploy`; publish rewriting of `workspace:`/`catalog:`; verifying current behavior rather than assuming fixed defaults.

### Teaching

Migration is where everything from Levels 1-9 collides with code that was written for a forgiving flat layout — the apartment-with-a-strict-new-landlord problem: everything on the lease keeps its key; everything that drifted in unaccounted-for does not. The five-phase mental model: **import** (bridge from the old lockfile so you're not re-resolving the whole graph from a cold registry query), **audit** (let pnpm's strictness surface every phantom dependency and fix them one by one), **configure** (`node-linker`, peer handling, targeted hoisting), **cache** (teach CI to reuse the content-addressable store), **deploy** (produce a self-contained artifact carrying exactly its own dependency closure).

**`pnpm import`** reads an existing `package-lock.json` or `yarn.lock` and writes a `pnpm-lock.yaml` seeded from those already-resolved versions, without hitting the registry to re-resolve semver ranges from scratch — this matters because a battle-tested production lockfile shouldn't be discarded and silently re-resolved into potentially different versions. After import you still run `pnpm install` to materialize `node_modules`, and *that's* the moment phantom dependencies (Level 4) surface as `MODULE_NOT_FOUND`/`Cannot find module` errors during your build and test suite. The fix is always the same and worth repeating precisely: add the missing package to the `package.json` of whichever code *actually* imports it (`pnpm --filter <that-package> add <missing>`), not reflexively to the root. Expect a cascade — fixing one phantom can reveal another nested behind it — and be patient; this is the graph becoming honest, not a sign something is wrong with pnpm.

Choosing **`node-linker`** is the central architectural decision of a migration. Default to `isolated` and run your full test suite, including anything with native build tooling (bundlers, Storybook, Metro, Electron packagers). If something genuinely breaks and can't be fixed by declaring a missing dependency or adding a targeted `public-hoist-pattern` entry, `hoisted` is a legitimate, honest escape hatch for ecosystems structurally hostile to symlinks (some React Native/Metro toolchains, certain older Electron build chains) — you keep the content-addressable store's disk benefits while giving up isolation's phantom-dependency protection. `pnp` (Yarn-style Plug'n'Play, no `node_modules` at all) is the strictest option but has a narrow use case requiring broad tool support. The escalation order when something breaks under `isolated`: try a targeted `public-hoist-pattern` entry first; check the tool's own docs for pnpm-compatibility notes second; only fall back to `node-linker=hoisted` — ideally scoped to just the offending workspace via a nested `.npmrc` rather than repo-wide — as the last resort.

**CI store caching** exploits the same property that makes the store fast locally: because every entry is content-addressed, the cache is safe to share across branches, PRs, and even unrelated projects on the same runner. The pattern that works in practice: **primary cache key** = hash of `pnpm-lock.yaml` (unchanged lockfile means everything needed is already in the cached store, so install becomes pure linking — very fast); **restore/fallback key** = a broader prefix, giving partial hits when the lockfile changed but most packages didn't. Most CI platforms' native cache primitives map directly onto this, and `pnpm/action-setup` plus `actions/setup-node`'s `cache: 'pnpm'` option handles path discovery and key generation for you on GitHub Actions; the manual equivalent explicitly runs `pnpm store path`, and caches that path keyed on `hashFiles('**/pnpm-lock.yaml')`. A subtle, common cause of "caching isn't working" is a `hashFiles` glob too narrow to catch a nested lockfile, or a stored path that doesn't actually match what the cache action saved — always log `pnpm store path` in CI to confirm. Scheduling a periodic `pnpm store prune` matters more for persistent shared caches than for ephemeral CI runners, since the store otherwise grows without bound.

**`pnpm deploy`** solves the "don't ship the whole monorepo" deployment problem: `pnpm --filter my-api deploy --prod /path/to/dir` produces a self-contained directory holding just that package's source and a flat `node_modules` of only its *runtime* dependencies — no devDependencies, no symlinks back into the monorepo, nothing else needed. Drop that directory straight into a Docker image with no pnpm or monorepo tooling required inside the container at all. It's the right tool when your build output is Node-native and the deploy directory is literally what you run; it's redundant ceremony if you already bundle everything with a tool like esbuild/Webpack/Rollup, in which case a standard multi-stage Docker build is simpler — pick one pattern and document the choice rather than running both.

At **publish time**, both `workspace:` and `catalog:` specifiers get rewritten automatically by `pnpm publish`/`pnpm pack`: `workspace:*` becomes the exact current version, `workspace:^` becomes a caret range, and a `catalog:` reference resolves to its concrete pinned version — so the published tarball looks entirely ordinary to any consumer, pnpm-based or not. This rewriting is pnpm-specific behavior — if you publish via a different tool (raw `npm publish`, or a CI plugin with its own publish logic) that doesn't understand pnpm workspaces, the raw `workspace:`/`catalog:` strings can leak into the published `package.json`, producing a package that references a version that doesn't exist on the registry and fails to install for consumers. Always route publishing through `pnpm publish`/`pnpm -r publish`, or through a tool (like Changesets) with explicit, verified pnpm-workspace support.

The thread running through this whole level, and stated explicitly in the source material because it's true and important: **verify specific behaviors against current pnpm docs rather than assuming fixed numbers** — exact defaults, flag names, and even catalog/override syntax details have shifted across pnpm's major versions, and this is a fast-moving ecosystem where memorized specifics age out. Document the actual decisions you make — `node-linker` choice, `onlyBuiltDependencies` contents, CI cache key strategy, deploy method — in the repo itself (README or an ADR), because teams that skip this find themselves relitigating the same decisions six months later when someone new finds the config and can't tell if it was intentional.

**Prove it:** Migrate a real npm/yarn project end to end — import the lockfile, fix every phantom-dependency break, set up store caching in CI, produce a deployable pruned artifact via `pnpm deploy` — and write a short rationale for the `node-linker` and CI caching choices you made.

---

## Glossary

**auto-install-peers** — `.npmrc` setting; when true, pnpm silently adds missing peer dependencies as regular dependencies rather than warning about them. In a monorepo, auto-installed peers are typically added at the workspace root to avoid duplication/version conflicts across members.

**build script approval** — pnpm's opt-in security gate requiring explicit allowlisting (via `pnpm.onlyBuiltDependencies`) before a package's lifecycle scripts (`preinstall`/`install`/`postinstall`) are permitted to run. Prevents supply-chain attacks via malicious `postinstall` hooks; non-allowlisted scripts are silently skipped.

**catalog** — A named set of version constraints in `pnpm-workspace.yaml` under `catalog:`/`catalogs:`, referenced by workspace members via the `catalog:` protocol instead of repeating version strings.

**catalog protocol** — The `catalog:<name>` (or bare `catalog:` for default) specifier used in a member's `package.json` to pull its version from the workspace catalog.

**content-addressable store** — pnpm's global on-disk cache where every package file is stored exactly once, keyed by content hash rather than name/version. The core mechanism behind pnpm's disk efficiency.

**Corepack** — Node.js's built-in package-manager version manager, pinning the exact pnpm (or Yarn) version via the `packageManager` field in `package.json`.

**dependencies** — `package.json` field for packages needed at runtime; installed everywhere unless `--prod` excludes devDependencies.

**devDependencies** — `package.json` field for build/test-only packages; skipped by `pnpm install --prod` and never pulled into consumers of a published library.

**.pnpm directory (virtual store)** — `node_modules/.pnpm/`, holding actual installed package files (hard-linked from the content-addressable store) organized flat by `<pkg>@<version>/node_modules/<pkg>`. Root-level `node_modules` entries are symlinks into it.

**--filter** — CLI flag scoping recursive/workspace commands to a subset of members: by name glob, directory pattern, git-changed set (`[origin/main]`), or dependency-graph traversal (`...pkg`, `pkg...`).

**filtering** — The general capability of scoping workspace commands via `--filter`, powered by pnpm's internal workspace dependency graph.

**frozen lockfile** — `--frozen-lockfile` mode where pnpm refuses to update `pnpm-lock.yaml` and fails if it's out of sync with `package.json`. The CI-correct mode for reproducible installs.

**ghost dependency** — See phantom dependency.

**hard link** — A filesystem entry where two directory entries point to the same inode/underlying data. pnpm's mechanism for wiring store files into `node_modules` without copying. Requires same filesystem/volume.

**hoist pattern** — `hoist-pattern`/`public-hoist-pattern` in `.npmrc`; glob patterns controlling which packages get hoisted to root `node_modules` even under isolated mode.

**hoisted mode** — `node-linker=hoisted`; flat `node_modules` like npm/Yarn classic. Sacrifices strict isolation for maximum compatibility with flat-layout-assuming tools.

**ignored build scripts** — Packages whose lifecycle scripts are blocked because they aren't on the `onlyBuiltDependencies` allowlist (or are on `ignoredBuiltDependencies`). Files still install; scripts don't run.

**integrity hash** — SHA-512 checksum (`sha512-...`) in `pnpm-lock.yaml` per tarball; recomputed and verified at install time, rejecting tampered/corrupted downloads.

**isolated mode** — The default `node-linker=isolated`; each package only reaches its explicitly declared dependencies via symlinks into the `.pnpm` virtual store.

**lifecycle scripts** — `preinstall`/`install`/`postinstall`/`prepare`/etc. Run during install/build/publish; gated by pnpm's build script approval system (unlike npm, which runs them unconditionally).

**lockfile / pnpm-lock.yaml** — Records exact resolved versions, integrity hashes, and the full dependency graph. Human-diffable YAML. Must be committed for reproducibility.

**monorepo** — A single repo containing multiple related packages, with first-class pnpm support via workspaces, the workspace protocol, catalogs, and recursive commands.

**node-linker** — `.npmrc` key controlling node_modules layout strategy: `isolated` (default, strict), `hoisted` (flat), `pnp` (Plug'n'Play).

**node_modules** — Standard Node resolution directory; under pnpm's isolated mode, root `node_modules` holds only symlinks into `.pnpm`, not actual files.

**non-flat node_modules** — pnpm's default two-level layout: root symlinks for direct deps only, with each package's own transitive deps nested under `.pnpm/<pkg>@<ver>/node_modules/`.

**optionalDependencies** — Packages pnpm attempts to install but won't fail the overall install over if unresolvable/unbuildable (e.g. platform-specific native binaries).

**overrides** — `pnpm.overrides` in `package.json`; forces specific transitive dependency versions repo-wide, regardless of what upstream packages request. For security patches or conflict resolution; can mask real incompatibilities if used carelessly.

**package cache (tarball cache)** — Directory of raw downloaded `.tgz` files, keyed by name+version. Distinct from the content-addressable store (which holds processed individual files); avoids re-downloads.

**patched dependency** — A package modified locally via `pnpm patch`, tracked as a patch file and re-applied on every install; recorded in `pnpm.patchedDependencies`.

**peer dependency resolution / peer-dependency-aware instancing** — pnpm creates multiple virtual-store instances of a package, one per unique peer-version context required by different consumers, avoiding silent mismatches that flat hoisting causes.

**peerDependencies** — Packages a package expects the consumer to provide, not bundle itself (e.g. a component library expecting `react`).

**phantom dependency** — A package your code imports but never declares in `package.json`; works only because a hoisting-based manager exposed it as a side effect. pnpm's isolated mode eliminates these by design — undeclared imports fail immediately.

**pnpm create** — Scaffolds via a `create-*` starter without permanent install; shorthand over `pnpm dlx` that auto-prepends `create-` to the given template name.

**pnpm deploy** — Copies a workspace member plus its production-only dependency closure into a self-contained, portable output directory for deployment (e.g. into Docker).

**pnpm dlx** — Fetches a package on demand, runs it once, discards it. No permanent install, nothing added to `package.json`/lockfile.

**pnpm exec** — Runs a binary from the project's local `node_modules/.bin/` directly, without a `package.json` script entry. Local-only; does not fall through to global installs.

**pnpm field** — The `"pnpm"` key in `package.json` for pnpm-specific settings (`overrides`, `patchedDependencies`, `onlyBuiltDependencies`, `peerDependencyRules`, `packageExtensions`) kept co-located with the manifest and committed.

**pnpm patch** — `pnpm patch <pkg>` extracts a package to an editable temp dir; `pnpm patch-commit` generates and registers a `.patch` file, reapplied on every install. Vendors upstream bug fixes without forking.

**pnpm-lock.yaml** — See lockfile.

**pnpm-workspace.yaml** — Root config declaring the workspace via a `packages` glob list; optionally a `catalog:`/`catalogs:` key for shared version constraints.

**pruned artifact** — The output of `pnpm deploy`: files needed to run one workspace member in production, with runtime deps resolved into a standalone `node_modules`.

**publish rewriting** — `pnpm publish`'s rewriting of `workspace:`/`catalog:` specifiers to concrete resolved version numbers before the tarball reaches the registry, so it's consumable by any installer.

**recursive command (-r / --recursive)** — Runs across all workspace members, respecting topological order by default; combinable with `--filter` to scope the set.

**reflink** — Copy-on-write filesystem clone (Btrfs, APFS, XFS) where blocks are only duplicated on write. pnpm's fallback when hard links aren't possible across volumes.

**registry** — The package server pnpm fetches from (default: `registry.npmjs.org`); configurable globally or per-scope for private registries.

**reproducible install** — An install producing identical `node_modules` given the same lockfile, anywhere, any time — via pinned versions, integrity hashes, and `--frozen-lockfile` in CI.

**resolved dependency graph** — The full DAG of every package+version needed to satisfy all declared/peer/override constraints; stored in `pnpm-lock.yaml` so it needn't be recomputed each install.

**semver range** — A version specifier describing acceptable versions (`^18.0.0`, `~4.17.0`, `>=3.0.0 <4.0.0`); resolved to one exact pinned version at install time.

**shamefully-hoist** — `.npmrc` flag replicating npm's fully flat hoisting, deliberately named to discourage use. Disables phantom-dependency protection entirely; escape hatch only, never permanent.

**store path** — The filesystem location of the content-addressable store (varies by OS); configurable via `store-dir`. Must share a volume with projects for hard links to work.

**store prune** — `pnpm store prune`; removes store entries no longer referenced by any installed project, reclaiming disk. Safe any time — pruned packages simply re-download if needed later.

**symlink** — A filesystem pointer redirecting one path to another; pnpm's mechanism for wiring `.pnpm` virtual store entries into `node_modules`, transparent to Node's resolution.

**topological ordering** — Execution order for recursive commands where a dependency always runs before its dependents, computed from the resolved workspace graph.

**transitive dependency** — A package not directly declared but required by something that is (or by something that requires that, etc.). Fully recorded in the lockfile; not directly importable under pnpm's isolated layout unless separately declared.

**virtual store** — The `.pnpm` directory holding hard-linked package contents in a deduplicated flat layout, `node_modules/.pnpm/<name>@<version>/node_modules/<name>/`.

**workspace** — A pnpm project of multiple packages managed together, declared via `pnpm-workspace.yaml`.

**workspace member** — A directory matched by workspace globs, with its own `package.json`; independently targetable via `--filter`.

**workspace protocol** — The `workspace:*`/`workspace:^`/`workspace:<version>` specifier that resolves to a local sibling package at install time, rewritten to a concrete version at publish time.

**workspace root** — The top-level directory holding `pnpm-workspace.yaml` and a typically-`private: true` root `package.json` for shared tooling.

**zero-install** — A Yarn-PnP-associated workflow (committing install artifacts so `install` is never needed post-clone); pnpm has no direct native equivalent — verify current docs for its recommended offline strategy.
