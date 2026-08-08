Pnpm. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/high-level-lesson.md)
5. [First Install And Cli Basics](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L01-first-install-and-cli-basics.md)
6. [Running Scripts And Dlx](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L02-running-scripts-and-dlx.md)
7. [Store And Hardlinks](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L03-store-and-hardlinks.md)
8. [Non Flat Node Modules And Strictness](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L04-non-flat-node-modules-and-strictness.md)
9. [Lockfile And Reproducible Installs](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L05-lockfile-and-reproducible-installs.md)
10. [Config And Peer Dependencies](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L06-config-and-peer-dependencies.md)
11. [Workspaces And Monorepos](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L07-workspaces-and-monorepos.md)
12. [Filtering And Topological Execution](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L08-filtering-and-topological-execution.md)
13. [Catalogs Overrides And Version Control](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L09-catalogs-overrides-and-version-control.md)
14. [Migration And Architecting Pnpm](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/lessons/L10-migration-and-architecting-pnpm.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/pnpm/dictionary.md)


Part 1. Index.

pnpm, Fast, Disk Efficient Package Manager.
From "I ran pnpm install" to "I run pnpm workspaces and understand its model."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: first install and cli basics
L02: running scripts and dlx
L03: store and hardlinks
L04: non flat node modules and strictness
L05: lockfile and reproducible installs
L06: config and peer dependencies
L07: workspaces and monorepos
L08: filtering and topological execution
L09: catalogs overrides and version control
L10: migration and architecting pnpm


Part 2. Rubric.

pnpm, Fast, Disk Efficient Package Manager: Self Assessment Rubric.

Rate yourself honestly from 1 to 10. Each level describes a concrete capability you can demonstrate right now, not topics you have read about. Most working engineers land between 4 and 6; levels 7, 10 require intentional monorepo or platform work.

Verify specifics, flag names, default values, feature availability, against the official pnpm docs for the version you are running. Defaults and behaviors have changed across major releases.


Part 3. Concepts.

pnpm, Fast, Disk Efficient Package Manager: CONCEPTS Ladder.

pnpm is a drop in alternative to npm and yarn that solves two perennial Node.js problems: slow installs and ballooning disk usage across projects. It achieves both through a global content addressable store and a non flat node modules layout that also happens to eliminate a whole class of silent bugs. This ladder takes you from first install to architecting a production monorepo, ten rungs, each building on the last.

Rung 1, Beginner Your First Install: the pnpm CLI and Why It Exists.

Cluster: Installing pnpm itself (Corepack or standalone); the everyday verbs, install, add, remove, update; why pnpm exists alongside npm and yarn; how package.json declares dependencies vs devDependencies; running in an existing project and reading the summary output.

Take an existing repo, install pnpm via Corepack, run, then add one runtime dep and one dev dep. pnpm came into existence because npm's install performance and per project disk duplication were painful at scale, understanding that motivation makes every subsequent design decision make sense. Your handle: explain out loud what changed in package.json and what pnpm printed after each command.

Rung 2, Beginner Scripts, Binaries, and One Off Tools.

Cluster: and the implicit shortcut for non reserved scripts; lifecycle scripts (pre/post); where package binaries live and how pnpm puts them on PATH for scripts; for running a locally installed binary; for fetching and running a tool you do not want to install permanently; for scaffolding.

Scripts in package.json are how you encode repeatable dev workflows, and pnpm's treatment of them is nearly identical to npm's, with one useful shortcut: any script that isn't a built in reserved word can be invoked as without the run keyword. The exec vs dlx distinction is important: exec runs a binary already installed in the project; dlx fetches a package on demand, runs it once, and discards it. Your handle: wire up dev and build scripts, run a project local linter with, scaffold a throwaway project with, and articulate when each is the right choice.

Rung 3, Novice The Content Addressable Store and Hard Links.

Cluster: The global content addressable store keyed by file hash; how installs hard link (or reflink/copy as fallback) files from the store into node modules instead of copying; why this makes installs fast and saves disk across projects; the store location and; the relationship between the store and the package cache.

This is pnpm's flagship feature. Every file from every package you ever install lands in one global store, identified by its content hash. When two projects need the same version of the same package, their node modules entries are hard links to the same store files, no duplication. A subsequent install of a package you've installed before is nearly instantaneous because no network or disk write is needed, just a new link. Your handle: install the same large dependency in two separate projects, locate the store with, and demonstrate (via disk usage or inode inspection) that the files are shared rather than duplicated.

Rung 4, Novice The Symlinked node modules and No Phantom Dependencies.

Cluster: Why pnpm's node modules is not flat; the virtual store directory holding every package's real location; symlinks from into; how Node resolution still works through the symlinks; what a phantom (undeclared) dependency is and why npm/yarn's flat layout silently allows it; how pnpm's layout makes phantom deps fail at require time; modes (isolated vs hoisted) at a high level.

npm and yarn flatten node modules so that transitive dependencies end up at the top level, a package your dep depends on is freely importable even though you never declared it. pnpm refuses to do this. Only packages you explicitly list in package.json get a symlink at; everything else lives only inside and is reachable only by the package that declared it. This strictness catches entire categories of "works on my machine" bugs at install time rather than in production. Your handle: require a package your project never declared, watch it fail under pnpm, add it to package.json, watch it resolve, and explain why the same code silently worked under npm.

Rung 5, Intermediate The Lockfile and Reproducible Installs.

Cluster: What records (resolved versions, integrity hashes, dependency graph, resolution settings); why it must be committed; for CI and what it guarantees; how updates the lockfile vs honoring it; reading a lockfile diff in code review; integrity verification against the store; why the lockfile encodes the whole resolved graph, not just top level pins.

The lockfile is the contract between your source tree and the exact node modules that will be produced on any machine. Committing it means every developer and every CI run gets identical package trees; skipping it means "latest compatible" is silently resolved fresh each time, which is how subtle breakage enters a project. turns a lockfile mismatch from a warning into a hard failure, essential in CI. Your handle: configure CI to use, deliberately bump a dependency, and read the resulting diff to explain exactly what changed and why.

Rung 6, Intermediate Configuration and Peer Dependency Handling.

Cluster: pnpm settings via and the pnpm field in package.json; how pnpm resolves peer dependencies by creating distinct package instances per peer context; reading and resolving peer warnings; behavior; optional peers; the build/lifecycle script approval model for dependency postinstall scripts and why pnpm gates it; hoist patterns for tools that expect a flatter layout.

Peer dependencies are where package managers differ most visibly in behavior. pnpm's approach is to create a separate instance of a package for each unique peer context, so a plugin ecosystem where different plugins require different versions of the same host can coexist cleanly. The tradeoff is that peer warnings are real and must be addressed rather than silently swallowed. The build script approval model (onlyBuiltDependencies) is a supply chain security feature: postinstall scripts can execute arbitrary code, so pnpm requires you to explicitly permit them. Your handle: resolve a real peer dependency warning in a project with a plugin ecosystem, and approve a dependency's build script explicitly rather than disabling the safeguard.

Rung 7, Advanced Workspaces: Building a Monorepo.

Cluster: Defining a workspace with; the workspace root vs member packages; how local packages link to each other via the protocol instead of being downloaded; shared vs per package dependencies; running scripts across the workspace with (recursive); the shared lockfile at the root; why a monorepo gets the same store and strictness benefits at scale.

A pnpm workspace is declared by placing a at the repo root listing glob patterns for member packages. Once configured, you can add a local package as a dependency using (or a specific version range), and pnpm will symlink it rather than downloading anything, fast, always current, and still strict. The single lockfile at the root captures the entire dependency graph for all packages, which is what makes reproducibility tractable in a monorepo. Your handle: create a workspace with at least two packages where one depends on the other via, run a build recursively across both, and confirm the local link (not a registry download) is used.

Rung 8, Advanced Filtering and Ordered Task Execution.

Cluster: The flag to target packages by name, path, or dependency relationship; selecting a package plus its dependents or dependencies (the and pkg. syntaxes); filtering by changed files relative to a git ref for CI; topological ordering so dependencies build before dependents; parallel vs sequential recursive runs; combining filters to build only what a change affects.

In a large workspace you rarely want to run scripts across every package, you want to run them across the affected slice. is the mechanism: means "mylib and everything that depends on it"; means "everything that changed since the main branch." pnpm automatically respects topological order when running tasks recursively, so a dependency is always built before its consumers. Your handle: run a build filtered to one package plus everything that depends on it; separately run a build filtered to only changed packages since main; explain the topological order pnpm chose in each case.

Rung 9, Expert Catalogs, Overrides, and Centralized Version Control.

Cluster: Catalogs for defining shared dependency versions once and referencing them across workspace packages via the protocol; pnpm.overrides to force a specific version of a transitive dependency repo wide (for security patches or conflict resolution); for patching package source directly; allowed/peer dependency rules; the governance tradeoffs of centralizing versions; when an override is the right tool versus a code level fix.

Catalogs solve a real monorepo pain point: keeping a dependency at the same version across twenty packages without copy pasting the version string and manually keeping it in sync. You define a catalog entry in, reference it as in member package.json files, and updates happen in one place. Overrides are a sharper tool: they force every resolved instance of a transitive dependency to a specific version, which is useful for emergency security patches but should be treated as a temporary measure since it can mask real incompatibilities. Your handle: define a catalog entry consumed by multiple workspace packages, apply an override to pin a vulnerable transitive dependency, and verify the lockfile reflects the override everywhere.

Rung 10, Master Migration and Architecting a pnpm Based Repo.

Cluster: Migrating from npm or yarn (importing existing lockfiles, dropping the flat layout, fixing the phantom dependency failures that strictness exposes); choosing mode for ecosystems that resist isolation (e.g. some React Native or hoisting dependent tooling); CI caching strategy for the store; deploy strategies like for producing a pruned, self contained package; publishing from a workspace and how / specifiers are rewritten on publish; reasoning about tradeoffs and verifying current behavior against official docs rather than assuming fixed numbers.

Migration is where everything you learned collides with existing code that was written for a forgiving flat layout. can translate an existing lockfile, but the real work is hunting down every phantom dependency that pnpm's strictness now surfaces and adding explicit declarations. Some tooling, certain native module setups, older Electron build chains, genuinely requires hoisting, and is a valid escape hatch while you work toward isolation. For CI, caching the pnpm store directory keyed on the lockfile hash gives you the same speed benefit as local development. is underused: it produces a pruned copy of one workspace package with only its production dependencies, exactly what you want for containerized deploys. Verify all specific behaviors against the current official docs before committing to architectural decisions, pnpm moves quickly. Your handle: migrate a real npm/yarn project end to end, fix every phantom dependency break, set up store caching in CI, produce a deployable pruned artifact, and write a short rationale for the and CI caching choices you made.


Part 4. High Level Lesson.

pnpm: Fast, Disk Efficient Package Manager, A Complete Mini Course.

pnpm is a drop in alternative to npm and Yarn that fixes two chronic Node.js problems: slow installs and disk usage that multiplies with every project. It does this with one architectural bet, a single global content addressable store, wired into each project through hard links and a strict symlink layout, and that bet ripples through everything else pnpm does, from monorepos to security to CI. By the end of this lesson you'll be able to explain and use pnpm from your first through architecting and migrating a production monorepo.

The ten levels build directly on each other: 1 2 are the everyday CLI surface; 3 4 are the "why", the store and the strict node modules layout that make pnpm behave differently from npm; 5 6 harden a single project (lockfile, config, peers, security); 7 9 scale that project into a monorepo (workspaces, filtering, centralized versions); 10 is the master synthesis, migrating a real project and architecting it for production.

How to use this lesson: Read it top to bottom once for the full arc, then use it as a reference, jump to any level when you hit that topic in real work. Ask me to go deeper on any concept, quiz you, or walk through a scenario out loud; I have the full depth behind every section here.

The 10 Level Map.

Level 1, Your First Install: the pnpm CLI and Why It Exists.

Capability: Install pnpm (via Corepack or standalone), run in an existing project and read the output, use add//remove/update, and explain why pnpm exists alongside npm and Yarn.

Cluster: installing pnpm; the everyday verbs install, add, remove, update; why pnpm exists; dependencies vs devDependencies; reading output.

Teaching.

Three tools solve the same problem in the Node ecosystem. npm ships with Node itself, it invented package.json, node modules, and the npmjs.com registry, and is the universal baseline everything else interoperates with. Yarn (Classic, then Berry) came from Facebook engineers chasing faster, more reliable installs, and introduced the lockfile as a first class concept plus workspaces. pnpm ("performant") took the most radical architectural bet of the three: instead of flattening every transitive package into one node modules, it keeps one global content addressable store and hard links files into each project. The payoff is installs that are typically fastest on repeat runs, dramatically less disk usage across multiple projects, and, as a side effect of the layout, much stricter dependency access rules that catch bugs the other two hide. Crucially, pnpm is otherwise compatible with the same package.json format and the same npm registry; adopting it is a local tooling swap, not an ecosystem migration.

The mental picture worth keeping: npm and Yarn work like a photocopier, every project that needs lodash gets its own physical pile of files, so ten projects mean ten copies. pnpm works like a library that owns one physical copy of every book and hands out shelf location cards instead of photocopies. That one idea explains pnpm's speed and its disk savings, and you'll see it made literal in Level 3.

package.json's two central sections are dependencies (packages your program needs at runtime, what ships to users, what a published library pulls into consumers) and devDependencies (packages needed only to build or test, TypeScript, ESLint, test runners; skipped by and never pulled into consumers of a published package). Getting this split wrong bloats every downstream consumer of your library, so the heuristic is simple: does your compiled/running output actually import this at runtime? If yes, dependencies. If it's only in your tsconfig, test runner, or bundler, it's.

Version ranges in package.json, (compatible with 1.x, i.e. ), (compatible with 1.0.x), or an exact pin, express intent, not a fixed answer. pnpm resolves the range to one exact version at install time and writes that exact version into the lockfile (full depth in Level 5).

Corepack is Node's built in package manager version manager. Rather than installing pnpm globally and hoping everyone on the team has the same version, you enable Corepack once  and let the field in package.json (e.g. ) pin the exact version every contributor and CI run uses, eliminating a whole class of "works on my machine" mismatches. Corepack downloads and caches the pinned version transparently the first time it's needed.

When you run, pnpm: reads package.json and; resolves the full dependency graph (direct + transitive); downloads anything not already in the global store; hard links the needed files into a virtual store inside node modules; creates symlinks so your code can resolve what it imports; and prints a summary (packages added, packages reused from the store, time taken). The first install of any given package pays the network cost; every later install anywhere on the machine reuses the store and just links, this is the entire mechanism behind pnpm's reputation for speed.

does three things at once: fetches/reuses the package, adds it to dependencies in package.json, and pins the resolved version in the lockfile. routes it to devDependencies instead. reverses this (files stay in the global store in case another project needs them, cleanup is a separate, explicit step). with no arguments does something different from add: it only syncs node modules to match what's already declared, it does not add new packages. is different again: it re resolves version ranges to find newer matching versions and rewrites the lockfile, an intentional upgrade, not a sync. Two more everyday commands: (what's installed, with to control transitive visibility) and (traces whether a package is a direct dep or was pulled in transitively, invaluable for auditing).

Prove it: Take an existing repo, install pnpm via Corepack, run, then add one runtime dep and one dev dep, and narrate out loud exactly what changed in package.json and what pnpm printed after each command.

Level 2, Scripts, Binaries, and One Off Tools.

Capability: Run project scripts with and its shorthand, understand pre/post lifecycle hooks, use for locally installed binaries, for ephemeral tools, and for scaffolding.

Cluster: and the implicit shorthand; lifecycle scripts; where binaries live and how PATH injection works; vs.

Teaching.

Three commands, three distinct jobs. executes an entry from the scripts object in package.json, this is the kitchen's order ticket system: a known recipe fires for a known ticket. Crucially, pnpm temporarily prepends to PATH for the duration of the run, which is why you can write with no path, during the run the shell finds eslint in as though it were a global command. For any script name that isn't a pnpm reserved word (things like install, add, remove, publish), you can drop run entirely: is identical to. When a script name collides with a reserved word, the shorthand silently misfires, use the explicit run form when in doubt.

Lifecycle scripts follow the / naming convention: if prebuild and postbuild exist, running automatically executes all three in order, you never invoke the hooks directly. Note that pnpm's automatic execution of pre/post for arbitrary custom script names has changed across versions (governed by ), so for anything load bearing (like type checking before a build), it's more robust to chain explicitly.

Every package that ships an executable (ESLint, TypeScript, Vite) places a shim in. Under the hood these shims resolve back through the symlinked layout into the content addressable store (Levels 3 4 explain why), but for now: after, your dependencies' CLIs are simply there.

runs a binary from your project's local directly, no package.json script entry needed, no wrapping required. It's equivalent to with cross platform normalization. It only looks locally, it will not fall through to a globally installed binary, and it fails if the package isn't a local dependency. Use it for interactive/debug invocations, CI steps, or passing flags that would be awkward to hardcode into a script.

("download and execute") is categorically different: it fetches the package into a temporary, isolated location, not your project's node modules, runs it once, and discards it. Nothing touches package.json or the lockfile. Use it for scaffolding tools, one time utilities, or evaluating a tool before committing to it. The critical failure mode to avoid: using dlx for a tool your team runs every CI build, that re fetches (or cold cache waits) every run and bloats build time; if you use something regularly, install it as a devDependency and reach it via exec or a script instead, so the lockfile pins its version.

is a thin wrapper over dlx specialized for scaffolding packages: is exactly, pnpm auto prepends. Don't include the prefix yourself when using, or you'll end up asking for a package like that doesn't exist.

One more mechanical detail worth internalizing: to pass a flag through a script to its underlying binary, you need the separator, because otherwise pnpm tries to interpret the flag itself. doesn't need this, it passes everything through directly.

Prove it: Wire up dev and build scripts, run a project local linter with, scaffold a throwaway project with, and be able to say clearly when exec is right versus when dlx is right.

Level 3, The Content Addressable Store and Hard Links.

Capability: Explain that pnpm's global store is keyed by file content hash and that installs hard link (or reflink/copy) from it; locate the store; use /prune; explain why this makes repeat installs fast and saves disk.

Cluster: the content addressable store; hard links; reflink/copy fallback; the store vs. the package (tarball) cache; the virtual store, briefly previewed.

Teaching.

This is pnpm's flagship mechanism, and it's worth understanding at the filesystem level, not just the marketing level. When pnpm downloads a package it unpacks the tarball and, for every individual file, computes a hash of that file's content. The file is stored at a path derived from that hash inside the global store, content addressable means the address is the content, not the package name or version. This has real consequences: two packages that happen to ship an identical file (a shared license text, say) get exactly one store entry between them; a patch release that changes only three files means only three new hashes get added, everything else keeps pointing at existing store entries; and corrupted files are detectable, because if bytes don't match their hash, pnpm knows something's wrong. The store is append only during normal installs, entries are removed only by explicit pruning.

The mechanism that gets files from the store into your project without copying them is the hard link: a directory entry that points directly at an inode, the kernel structure tracking a file's actual data blocks. Two hard links to the same inode are indistinguishable to the kernel; neither is "the original," and deleting one doesn't free the data, only when the last link disappears does the OS reclaim the blocks. pnpm calls the equivalent of, which is a microsecond scale syscall regardless of file size, a 5MB bundle links exactly as fast as a 1KB manifest, because no bytes move.

Hard links have one hard constraint: both paths must be on the same filesystem volume. pnpm's fallback chain handles this gracefully: hard link first (same volume); reflink (copy on write clone) on filesystems that support it (Btrfs, APFS, XFS w/ reflink), nearly as efficient, since blocks are only duplicated if one copy is later written; full copy as the last resort, which degrades to npm level performance and disk usage but stays correct. Cross volume setups (store on an external drive, a Docker container mounting the store from the host but the project on the overlay filesystem, or different drive letters on Windows) silently fall into this fallback, no error, just no sharing, which is worth knowing when disk savings don't materialize as expected.

Two closely related but distinct concepts: the store holds actual file content addressed by hash, this is the permanent, shareable backing data. The package cache (tarball cache) holds raw downloaded files keyed by package name+version, its job is to avoid re downloading, and it populates the store when unpacked. In casual conversation "pnpm's cache" usually means both together; and operate on the file store specifically.

A first look at the virtual store: inside, pnpm keeps every resolved package at every version, each with its own node modules subfolder of its own dependencies, itself populated by hard links from the global store. The top level node modules holds only symlinks into this virtual store, and only for packages you actually declared. That's the subject of Level 4; here, just note that the virtual store's contents are themselves reached via the exact hard link mechanism you just learned.

Two everyday commands close the loop: prints the absolute store location (varies by OS, don't hardcode it, verify per machine). removes store entries no longer referenced by any installed project, safe to run any time; anything pruned that's needed later is simply re downloaded.

A concrete way to see the mechanism: install the same sizable package (e.g. typescript) in two separate projects, then compare inode numbers for the same file in each, if hard links are active they're identical, and stat's field will read 2 or more. Common gotcha: naive on each project separately makes both look full size, because du only recognizes shared inodes it sees within a single invocation, run it over both directories together (or trust inode inspection) for the true picture.

Never edit a file inside node modules directly: because it's hard linked, you'd be mutating the one physical copy every other project sharing that version also sees. For legitimate patches, (Level 9) is the correct tool.

Prove it: Install the same large dependency in two separate projects, locate the store with, and demonstrate, via disk usage or inode inspection, that the files are shared rather than duplicated.

Level 4, The Symlinked node modules and No Phantom Dependencies.

Capability: Explain why pnpm's node modules is not flat, what lives in, how Node resolution still works through symlinks, what a phantom dependency is, and how pnpm's layout makes phantom imports fail loudly. Know modes at a conceptual level.

Cluster: non flat node modules; the virtual store; symlinks from into; Node resolution through symlinks; phantom (undeclared) dependencies; modes (isolated/hoisted/pnp).

Teaching.

npm and classic Yarn hoist: when you depend on express, every one of express's transitive dependencies, accepts, debug, and so on, gets dumped directly into your project's top level node modules, alongside express itself. Node's module resolution algorithm walks up the directory tree looking for node modules, so finds the hoisted copy even though you never declared debug anywhere. This works, until it doesn't: if express later drops its dependency on debug, or the hoisting lottery lands differently in a fresh environment, your code silently breaks. You shipped an invisible dependency, and you have no record that you ever relied on it.

pnpm refuses to hoist. It uses a two level structure. Level one, the virtual store at: every package in the resolved graph, direct and transitive alike, gets its own directory, each containing a node modules subfolder holding exactly what that package itself declared (hard linked from the global store, per Level 3). Level two, symlinks at the top of node modules, but only for what you declared: your project's package.json gets a matching symlink per direct dependency, pointing into. Nothing else appears at the top level. debug exists in the store and in, it's just not reachable from your code unless you declared it.

How does express's own internal still work if express itself is only a symlink? Node resolves symlinks before walking up the tree. When express (really ) does, Node looks in that real directory's own node modules, finds debug sitting right there (because it's express's declared dependency), and resolves successfully. The symlink is the bridge from your declaration to the real location; the virtual store is what enforces isolation between different packages' transitive dependency sets. This is the whole trick, it looks completely normal from inside any given package's perspective, while remaining strict from your project's perspective.

A phantom dependency (a.k.a. ghost dependency) is exactly what it sounds like: your code requires or imports something absent from your own package.json, relying on a transitive dependency some other package happened to pull in and a hoisting manager happened to expose. Under npm/Yarn, phantoms are nearly invisible and can survive for months, until a transitive dep is upgraded away, or CI's hoisting lands differently, and then it's a confusing, hard to reproduce break. Under pnpm, the same code fails immediately and loudly at require time with. This is not pnpm being obstinate, pnpm is surfacing a bug that always existed; it just used to be hidden.

pnpm's node layout is selectable via: isolated is the default (the symlink + virtual store scheme above, strict, fast, disk efficient); hoisted produces an npm like flat layout, useful as a migration aid or for a tool that genuinely can't follow symlinks, but it trades away phantom dependency protection entirely; pnp is Yarn style Plug'n'Play with no node modules at all, resolved via a generated map, the strictest of the three but requiring framework support. The right default for greenfield work is always isolated; reach for hoisted only when a specific tool demonstrably breaks under symlinks, and treat it as temporary while you push for an upstream fix.

The hands on proof worth internalizing: install express (which pulls in debug transitively), then write code that does without ever declaring it, it fails under pnpm with, and the exact same file would have silently succeeded under npm. Running fixes it permanently, in a way that survives express changing its own dependencies later, because now you own the declaration. This discipline compounds: the lockfile (Level 5) is only trustworthy if declarations are complete; peer handling (Level 6) assumes a clean graph; workspace inter package links (Level 7) require the same explicitness for local packages that depend on each other.

Prove it: Import a package your project never declared, watch it fail under pnpm, add it to package.json, watch it resolve, and explain clearly why the identical code would have "worked" under npm.

Level 5, The Lockfile and Reproducible Installs.

Capability: Know what records and why it must be committed; run in CI and explain its guarantee; read a lockfile diff in code review; understand that the lockfile encodes the whole resolved graph.

Cluster: what the lockfile records (versions, integrity hashes, dependency graph, resolution settings); why commit it; how normal install updates the lockfile vs. honoring it; reading diffs; integrity verification against the store.

Teaching.

package.json is the recipe, expressive and intentionally flexible ( covers dozens of published versions). is the mise en place sheet: the exact resolved version of every package in the entire graph, not just your direct declarations, plus a cryptographic hash of every tarball, so the content on disk can be verified against what was resolved at lock time. Commit it, and every machine, your laptop, a colleague's, CI, installs an identical tree. Skip it, and "latest compatible" resolves fresh and independently everywhere, which is exactly how subtle, hard to bisect breakage enters a codebase.

actually runs two distinct phases. Resolution: reads every package.json, fetches registry metadata for the entire transitive graph, and picks one exact version per package satisfying all ranges simultaneously, producing a fully flattened version map. Installation: fetches the tarballs matching those resolved versions, verifies integrity, populates the store, and builds the symlinked tree from Level 4. is the serialized output of the resolution phase, writing it to disk means resolution never has to re run unless you explicitly ask it to.

Inside the file: lockfileVersion is a format marker pnpm uses to detect incompatible version mismatches (if wrong, pnpm refuses to use the file rather than silently misreading it, pin your team's pnpm major version to avoid this). settings bakes in resolution affecting config at write time (e.g. autoInstallPeers) so pnpm can detect drift if config changes later. importers is one entry per workspace package (just one in a single package repo), mapping each declared specifier (e.g. ) to its pinned resolved version (e.g. ), the bridge between intent and reality. packages is the heart of the file: every unique anywhere in the graph, including transitives you never declared, gets an entry with a resolution.integrity (sha512 hash of the tarball), its own dependencies/optionalDependencies (pinned exact versions, which is why the file encodes the full graph rather than just top level pins), plus engines/os/cpu platform constraints, a marker for dev only subtrees, and where relevant.

is the CI guarantee: pnpm skips resolution entirely, reads the lockfile as gospel, and fails loudly (non zero exit) rather than silently updating it if the lockfile is missing or package.json implies a different resolution. This converts from "give me a good install, possibly rewriting the lockfile" into "reproduce the exact recorded graph or fail." The practical payoff: a developer who forgets to commit an updated lockfile after bumping a dependency gets caught in the PR, not three weeks later during a production bisect. Rule of thumb: CI always uses; local development never does (plain or ), these are different modes for different purposes, and using the wrong one in the wrong place is a common, confusing mistake.

Integrity verification is a two layer guarantee: the lockfile records the expected hash at resolution time; installation proves the bytes match by recomputing sha512 against the downloaded (or already stored) file and refusing to proceed on mismatch. Once a file is in the store it's never re downloaded, it's hard linked straight in, but if pnpm ever re validates something you expected to be cached, that's it catching a real discrepancy, not being paranoid for no reason.

Normal  re runs resolution only when it detects the lockfile might be stale: a changed dependency specifier in package.json, a missing lockfile, or a lockfileVersion/settings mismatch against current config. Crucially, re resolution is conservative, pnpm tries to keep existing pins and only touches what the change actually requires. This is why reading a diff matters: bumping one direct dependency's range can cascade into many changed lines if shared transitives get pulled forward, but it can also touch almost nothing if the bump doesn't affect the shared parts of the graph. When reviewing a lockfile diff, look for: the changed importers entry (top level signal); the removed old packages entry and the new one with a different integrity hash; any transitive entries that moved as a ripple effect; and, just as importantly, the transitive entries that didn't move, meaning they were shared elsewhere in the tree at a version that still satisfied everyone. Treat "bump axios to latest" PRs with real scrutiny: the nominal change looks small, but an unexpected transitive major bump hiding in the same diff is a real risk that a glance at just the top line would miss.

Lockfile merge conflicts should never be hand resolved, after resolving package.json conflicts, delete and regenerate it with a fresh, then commit that. A hand patched lockfile was never actually produced by pnpm and its guarantees no longer hold.

Prove it: Configure CI to run, deliberately bump a dependency, and read the resulting diff well enough to explain exactly what changed and why, as if writing the PR description yourself.

Level 6, Configuration and Peer Dependency Handling.

Capability: Configure pnpm via and the pnpm field; understand peer dependency aware instancing; read and act on peer warnings; manage and optional peers; manage the build script approval model; use hoist patterns surgically.

Cluster: and the pnpm field in package.json; peer dependency resolution via distinct instances per peer context; reading/resolving peer warnings; optional peers; build script approval (onlyBuiltDependencies); hoist patterns.

Teaching.

Configuration flows through a priority order: CLI flags (highest), project, workspace, user, global config, then pnpm's built in defaults. uses classic syntax and is the right home for install time behavior (store location, concurrency, hoisting, peer handling). The field in package.json is different in kind, it's for resolution affecting, structural, team shared rules (peerDependencyRules, packageExtensions, onlyBuiltDependencies) that should be committed and reviewed like code, not left to individual machines' files.

Peer dependencies express "I work alongside host X at version Y; don't bundle X for me, expect it already present." A plugin ecosystem, bundler plugins, ESLint plugins, Babel presets, leans on this constantly. npm's flat layout handles peers implicitly and fragilely: it hoists everything and hopes the peer requirement happens to be satisfied by whatever landed at the root. pnpm does something structurally different: peer dependency aware instancing. When different consumers in your graph require a package alongside different peer versions, pnpm creates distinct virtual store entries for that package, one per unique peer context, rather than forcing everyone onto one ambiguous shared copy. You can see this directly in directory names, which carry the peer context as a suffix: alongside. Both are still hard linked from the same shared store underneath, so this precision costs no meaningful disk.

Peer warnings look like:

The first is often benign, the found version genuinely satisfies the declared range, and pnpm is just being visible about it. The second is real trouble. Read every warning before deciding it's noise, that discipline is the entire point of this lesson. (the default in recent versions, verify against your pnpm's docs) silently adds missing peers as regular dependencies, which is convenient but can surprise you with an undeclared feeling package suddenly appearing in your graph; the more disciplined choice for a team project is, reading every warning, and installing peers explicitly so the graph reflects intent. A peer can be marked optional via in the declaring package, pnpm silently accepts its absence.

The build script approval model is pnpm's supply chain security feature: postinstall/preinstall/install/prepare lifecycle scripts can execute arbitrary code on your machine the moment you install a package, so pnpm requires an explicit allowlist before running any of them. Packages not on the list have their scripts silently skipped, with a notice printed. The list lives in package.json under pnpm.onlyBuiltDependencies (an explicit allowlist, the more auditable, more secure posture) or, less preferably, pnpm.neverBuiltDependencies (a blocklist). runs interactively, lets you approve/deny each candidate, and writes the result to package.json for you. The discipline that matters here: before approving anything you didn't consciously choose to install, run to trace how it got into your graph, and don't approve what you can't explain.

Hoist patterns are the surgical escape hatch for tools that scan node modules expecting a flat layout (older CLIs, some IDE integrations): promotes only matching packages to the root while everything else stays strictly isolated. is the nuclear, deliberately named to discourage use option that replicates npm's fully flat layout, it should be a temporary diagnostic measure at most, never a permanent setting, because it reopens the entire phantom dependency door from Level 4.

Two more precision tools: peerDependencyRules (in ) lets you surgically manage peer noise without a blanket switch, ignoreMissing (glob patterns to suppress "missing" warnings for), allowedVersions (tell pnpm a specific installed version satisfies a peer range even if strict semver disagrees, use only after manually verifying compatibility), and ignore (suppress all warnings for named packages, reserved for cases you've fully investigated, never for silencing noise you haven't read). packageExtensions lets you patch a third party package's metadata in place, adding missing peerDependencies a package forgot to declare, without forking it; the key is and you can only add fields, never remove existing ones.

Prove it: Resolve a real peer dependency warning in a project with a plugin ecosystem, and explicitly approve a dependency's build script via rather than disabling the safeguard wholesale.

Level 7, Workspaces: Building a Monorepo.

Capability: Define a workspace with, distinguish root from members, link local packages via, run scripts recursively with, and understand the single shared lockfile at scale.

Cluster; workspace root vs. members; the protocol; shared vs. per package dependencies; recursive runs; shared root lockfile; store/strictness benefits carrying over to monorepo scale.

Teaching.

A monorepo collapses the publish and wait cycle of independently versioned packages: instead of team A publishing a library, waiting for CI, and team B bumping their package.json, all packages live in one repo, and a dependent package links directly to source on disk. Edit the dependency, the consumer sees it immediately (compile step permitting), no publish loop.

pnpm's implementation is a single manifest: at the repo root, with a packages key listing glob patterns. Every directory matching those globs and containing a package.json is a workspace member. pnpm reads this into an in memory name to disk path map, consulted every time a dependency resolves.

When a member declares a dependency on another member, it uses the protocol instead of a version range. This tells the resolver to skip the registry entirely and look up the internal map. At install time this produces a live link, a symlink from the consumer's straight into the actual source directory of utils. Change a source file in utils, and app sees it immediately with no reinstall (though any compile step for utils itself still needs to run). External dependencies still flow through the normal virtual store and hard link mechanism from Levels 3 4, only internal, in workspace dependencies get this direct source tree symlink treatment.

There is exactly one at the workspace root, governing every member's external dependencies together, fully deduplicated, if utils and app both want, there's one lockfile entry and one physical store copy, the same deduplication story from Levels 3 and 5, now automatically spanning package boundaries.

The workspace root itself has its own package.json, typically holding shared tooling (TypeScript, ESLint, test runners) and coordination scripts, and it's almost always marked so it can never be accidentally published, it's a coordination shim, not a distributable artifact. Adding a dependency directly at the root requires the explicit / flag, pnpm refuses a bare root level add as a safety guard against accidentally polluting every member.

At publish time, gets rewritten to the real concrete version of the referenced package ( rewrites to a caret range instead). This means the workspace protocol is purely a local development convenience: the tarball that actually reaches the registry is valid for any consumer, pnpm based or not. The catch: if you publish a package that depends on another workspace member via, that dependency must also be published (to the same registry), publishing one member while its internal dependency remains private breaks installs for anyone who pulls the published one.

Two everyday operational commands: installs into exactly one member's package.json (root lockfile updates; store dedupes as always), this is your first taste of, which Level 8 develops fully. (/) broadcasts a script to every member that defines it, but note alone gives no ordering guarantee; if app's build consumes compiled output from utils, running both under bare can race or fail. That gap is exactly what Level 8 closes.

Common early mistakes: running from inside a member directory instead of the workspace root (ambiguous, sometimes producing a stray nested lockfile, always install from the root); using a bare semver range instead of for an internal dependency (hits the registry, fails or silently uses stale published code instead of your local source, no live link at all); importing a sibling package by relative path instead of by name (bypasses node modules resolution entirely and breaks the moment the package is published standalone); and forgetting the workspace manifest's glob doesn't actually match where a package physically lives, which surfaces as a confusing "workspace package not found" on a reference.

Prove it: Create a workspace with at least two packages where one depends on the other via, run a build recursively across both, and confirm, by inspecting the symlink, that the local link, not a registry download, was used.

Level 8, Filtering and Ordered Task Execution.

Capability: Use fluently by name, path, and dependency relationship (, pkg.); filter by files changed relative to a git ref; understand pnpm's default topological ordering for recursive runs; choose correctly.

Cluster; / pkg. propagation; filtering by changed files; topological ordering; parallel vs. sequential recursive runs; composing filters.

Teaching.

Once a workspace has more than a handful of packages, running every task against every package on every change becomes wasteful and, worse, order fragile. The mental model: a factory floor where Station A's output feeds Station B feeds Station C. Change A's design and you must rebuild the whole downstream chain, but you should leave untouched stations on an unrelated product line completely alone. pnpm builds an internal directed acyclic graph (DAG) of the workspace from every member's dependencies/devDependencies edges that resolve via, and it exploits two properties of that graph: reachability (from any node, walk to all ancestors it depends on, or all descendants that depend on it) and topological sort (an ordering where every package appears after everything it depends on).

(short ) is a predicate over that graph. Selector forms, and the propagation operator that makes them powerful:

The ellipsis  is the "spread in this direction" operator. The mnemonic that actually sticks: dependents sit conceptually above a package, so pulling in what's above puts the dots before the name; dependencies sit below, so pulling those in puts the dots after (pkg.). Getting this backwards is a very common real mistake, you rebuild a package's (nonexistent) dependencies instead of everything downstream that actually needed the rebuild. Multiple flags are unioned (OR), and selector forms mix freely (e.g. changed packages and dependents, plus one package unconditionally).

Topological ordering is the default for recursive commands: (or any filtered recursive command) streams execution so packages with no pending dependencies start immediately, and as each package finishes, pnpm unblocks whatever was waiting on it, siblings with no dependency relationship to each other run concurrently once unblocked. throws this away entirely and starts every matched package simultaneously regardless of dependency edges, correct and fast for order independent tasks like linting or isolated unit tests, actively dangerous for build tasks where one package imports another's compiled output (you'll get intermittent "Cannot find module" from a race, not a deterministic failure, which makes it a nasty one to debug if you don't already know the mechanism). interleaves live output from concurrent processes prefixed by package name, useful in small workspaces, often an unreadable wall of noise once you're running a dozen packages in parallel; the buffered default (each package's full output printed together on completion) trades liveness for readability at scale.

The mechanism works by shelling out to, mapping changed files back to the workspace packages that own them, and using that as the initial filter set; prefixing with expands it to include every transitive dependent, which is the actual CI safe incantation, it doesn't just skip untouched packages, it guarantees that anything consuming a changed package gets rebuilt and retested too. This requires two things commonly missed in CI: a non shallow git checkout ( in GitHub Actions, a shallow clone makes unreachable from HEAD and the diff silently returns nothing or errors) and an explicit immediately before the filtered command, since diffs against the remote ref as your local clone currently understands it, which can be stale if you haven't fetched recently.

Two more precision notes: path based filters require the prefix, omit it and pnpm reads the string as a literal package name instead of a glob, matching nothing. And silently skips any package that doesn't define that script, intentional, but it means a missing build script in one package won't error, it'll just quietly not run, which can hide gaps if you assumed universal coverage.

Prove it: In a multi package workspace, run a build filtered to one package plus everything that depends on it; separately, run a build filtered to only packages changed since; and be able to explain out loud the topological order pnpm actually chose in each case.

Level 9, Catalogs, Overrides, and Centralized Version Control.

Capability: Define shared versions once via Catalogs and the protocol; use pnpm.overrides to force a transitive dependency version repo wide; use when a version bump alone won't fix things; reason about the governance tradeoffs.

Cluster: catalogs and the protocol; named catalogs; pnpm.overrides (including scoped overrides and redirects); governance tradeoffs of centralizing versions; override vs. code fix.

Teaching.

Picture a hotel chain where every property orders its own linens independently, technically fine, until an audit reveals one property is still using a recalled supplier, and there's no single place to fix that. Catalogs are the master vendor list: define once, in, under a key, and every member package references it by name, instead of repeating (and inevitably drifting on) the version string. This solves a real, statistically inevitable monorepo failure mode: over months of independent development across twenty packages, someone upgrades React in one place and not the others, and even though the shared store means no disk cost, mismatched React instances at runtime cause real, often confusing bugs. The string is a protocol specifier exactly like, it evaporates at resolution time; the lockfile records the real resolved version, never the literal string.

Named catalogs extend this for groups of packages that must intentionally diverge, a legacy package still requiring React 17 while the rest of the monorepo is on React 18:

referenced as. The bare always means the default catalog.

Overrides operate at a completely different layer: catalogs govern what you declare; pnpm.overrides governs what pnpm actually resolves, including packages you never directly depend on. The canonical scenario: a framework you depend on (and don't own the source of) pulls in a vulnerable transitive version of some package, and a CVE demands you force a fix repo wide immediately. In root package.json:

Every resolution of axios anywhere in the graph now uses this range regardless of what any individual manifest declared, the override wins over all declared specifiers. You can scope an override to a specific parent ( only intercepts axios when resolved as a direct dependency of, critically, only one level deep; a chain of needs the scope written as, not ), and you can even redirect a package entirely to a different published name via the protocol  as a fork escape hatch. After applying an override and running, shows every consumer now resolving to the same forced version, proof the override actually reached the whole graph, not just the parts that would have picked the patched version anyway.

is a related but categorically heavier tool: rather than forcing a different version, it lets you apply a local code diff to a specific installed package version when no published release contains the fix you need (, edit the extracted temp copy, writes the diff and registers it in pnpm.patchedDependencies, reapplied automatically on every future install). Default to an override when only the version number matters; reach for only when you must change actual code, since patches carry ongoing maintenance burden, they can silently fail to reapply cleanly when upstream ships a new version that touches the same lines you patched.

The governance tradeoff is the real substance of this level: a catalog entry lets one edit ripple atomically across every consumer, but it can also force an unready package to upgrade before its ecosystem has caught up. An override lands a security fix instantly and graph wide, but it can just as easily mask a real incompatibility rather than fix it, forcing lodash to when some dependency was actually built and tested against APIs that were removed in v4 doesn't make the incompatibility disappear, it just hides it until a code path nobody's tests cover reaches production. The overriding principle: overrides are emergency levers, not architecture. Every override should carry a comment or linked issue explaining why it exists, and a plan to remove it once upstream ships the real fix, a permanent, undocumented override is technical debt that silently breaks as its pinned version ages relative to the rest of the ecosystem. A related, very achievable discipline: after applying any override, run the entire monorepo's test suite before considering it safe, not just the package you were patching.

Prove it: Define a catalog entry consumed by multiple workspace packages; separately, apply an override to pin a vulnerable transitive dependency, and verify via the lockfile  that the override took effect everywhere it should have.

Level 10, Migration and Architecting a pnpm Based Repo.

Capability: Migrate a real npm/yarn project to pnpm end to end; choose deliberately for resistant ecosystems; design CI store caching; use for a pruned artifact; understand publish time rewriting of / specifiers; verify uncertain behavior against current docs.

Cluster: migrating from npm/yarn (, dropping the flat layout, fixing phantom dependency fallout); choosing for resistant ecosystems; CI store caching strategy; publish rewriting of /; verifying current behavior rather than assuming fixed defaults.

Teaching.

Migration is where everything from Levels 1 9 collides with code that was written for a forgiving flat layout, the apartment with a strict new landlord problem: everything on the lease keeps its key; everything that drifted in unaccounted for does not. The five phase mental model: import (bridge from the old lockfile so you're not re resolving the whole graph from a cold registry query), audit (let pnpm's strictness surface every phantom dependency and fix them one by one), configure (, peer handling, targeted hoisting), cache (teach CI to reuse the content addressable store), deploy (produce a self contained artifact carrying exactly its own dependency closure).

reads an existing or yarn.lock and writes a seeded from those already resolved versions, without hitting the registry to re resolve semver ranges from scratch, this matters because a battle tested production lockfile shouldn't be discarded and silently re resolved into potentially different versions. After import you still run to materialize node modules, and that's the moment phantom dependencies (Level 4) surface as MODULE NOT FOUND/ errors during your build and test suite. The fix is always the same and worth repeating precisely: add the missing package to the package.json of whichever code actually imports it, not reflexively to the root. Expect a cascade, fixing one phantom can reveal another nested behind it, and be patient; this is the graph becoming honest, not a sign something is wrong with pnpm.

Choosing is the central architectural decision of a migration. Default to isolated and run your full test suite, including anything with native build tooling (bundlers, Storybook, Metro, Electron packagers). If something genuinely breaks and can't be fixed by declaring a missing dependency or adding a targeted entry, hoisted is a legitimate, honest escape hatch for ecosystems structurally hostile to symlinks (some React Native/Metro toolchains, certain older Electron build chains), you keep the content addressable store's disk benefits while giving up isolation's phantom dependency protection. pnp (Yarn style Plug'n'Play, no node modules at all) is the strictest option but has a narrow use case requiring broad tool support. The escalation order when something breaks under isolated: try a targeted entry first; check the tool's own docs for pnpm compatibility notes second; only fall back to, ideally scoped to just the offending workspace via a nested rather than repo wide, as the last resort.

CI store caching exploits the same property that makes the store fast locally: because every entry is content addressed, the cache is safe to share across branches, PRs, and even unrelated projects on the same runner. The pattern that works in practice: primary cache key = hash of (unchanged lockfile means everything needed is already in the cached store, so install becomes pure linking, very fast); restore/fallback key = a broader prefix, giving partial hits when the lockfile changed but most packages didn't. Most CI platforms' native cache primitives map directly onto this, and plus 's option handles path discovery and key generation for you on GitHub Actions; the manual equivalent explicitly runs, and caches that path keyed on. A subtle, common cause of "caching isn't working" is a hashFiles glob too narrow to catch a nested lockfile, or a stored path that doesn't actually match what the cache action saved, always log in CI to confirm. Scheduling a periodic matters more for persistent shared caches than for ephemeral CI runners, since the store otherwise grows without bound.

solves the "don't ship the whole monorepo" deployment problem: produces a self contained directory holding just that package's source and a flat node modules of only its runtime dependencies, no devDependencies, no symlinks back into the monorepo, nothing else needed. Drop that directory straight into a Docker image with no pnpm or monorepo tooling required inside the container at all. It's the right tool when your build output is Node native and the deploy directory is literally what you run; it's redundant ceremony if you already bundle everything with a tool like esbuild/Webpack/Rollup, in which case a standard multi stage Docker build is simpler, pick one pattern and document the choice rather than running both.

At publish time, both and specifiers get rewritten automatically by /: becomes the exact current version, becomes a caret range, and a reference resolves to its concrete pinned version, so the published tarball looks entirely ordinary to any consumer, pnpm based or not. This rewriting is pnpm specific behavior, if you publish via a different tool (raw, or a CI plugin with its own publish logic) that doesn't understand pnpm workspaces, the raw / strings can leak into the published package.json, producing a package that references a version that doesn't exist on the registry and fails to install for consumers. Always route publishing through /, or through a tool (like Changesets) with explicit, verified pnpm workspace support.

The thread running through this whole level, and stated explicitly in the source material because it's true and important: verify specific behaviors against current pnpm docs rather than assuming fixed numbers, exact defaults, flag names, and even catalog/override syntax details have shifted across pnpm's major versions, and this is a fast moving ecosystem where memorized specifics age out. Document the actual decisions you make, choice, onlyBuiltDependencies contents, CI cache key strategy, deploy method, in the repo itself (README or an ADR), because teams that skip this find themselves relitigating the same decisions six months later when someone new finds the config and can't tell if it was intentional.

Prove it: Migrate a real npm/yarn project end to end, import the lockfile, fix every phantom dependency break, set up store caching in CI, produce a deployable pruned artifact via, and write a short rationale for the and CI caching choices you made.

Glossary.

auto install peers, setting; when true, pnpm silently adds missing peer dependencies as regular dependencies rather than warning about them. In a monorepo, auto installed peers are typically added at the workspace root to avoid duplication/version conflicts across members.

build script approval, pnpm's opt in security gate requiring explicit allowlisting (via pnpm.onlyBuiltDependencies) before a package's lifecycle scripts (preinstall/install/postinstall) are permitted to run. Prevents supply chain attacks via malicious postinstall hooks; non allowlisted scripts are silently skipped.

catalog, A named set of version constraints in under /, referenced by workspace members via the protocol instead of repeating version strings.

catalog protocol, The (or bare for default) specifier used in a member's package.json to pull its version from the workspace catalog.

content addressable store, pnpm's global on disk cache where every package file is stored exactly once, keyed by content hash rather than name/version. The core mechanism behind pnpm's disk efficiency.

Corepack, Node.js's built in package manager version manager, pinning the exact pnpm (or Yarn) version via the packageManager field in package.json.

dependencies, package.json field for packages needed at runtime; installed everywhere unless excludes devDependencies.

devDependencies, package.json field for build/test only packages; skipped by and never pulled into consumers of a published library.pnpm directory (virtual store), holding actual installed package files (hard linked from the content addressable store) organized flat by. Root level node modules entries are symlinks into it.

filter, CLI flag scoping recursive/workspace commands to a subset of members: by name glob, directory pattern, git changed set, or dependency graph traversal (, pkg.).

filtering, The general capability of scoping workspace commands via, powered by pnpm's internal workspace dependency graph.

frozen lockfile, mode where pnpm refuses to update and fails if it's out of sync with package.json. The CI correct mode for reproducible installs.

ghost dependency, See phantom dependency.

hard link, A filesystem entry where two directory entries point to the same inode/underlying data. pnpm's mechanism for wiring store files into node modules without copying. Requires same filesystem/volume.

hoist pattern, / in; glob patterns controlling which packages get hoisted to root node modules even under isolated mode.

hoisted mode; flat node modules like npm/Yarn classic. Sacrifices strict isolation for maximum compatibility with flat layout assuming tools.

ignored build scripts, Packages whose lifecycle scripts are blocked because they aren't on the onlyBuiltDependencies allowlist (or are on ignoredBuiltDependencies). Files still install; scripts don't run.

integrity hash, SHA 512 checksum  in per tarball; recomputed and verified at install time, rejecting tampered/corrupted downloads.

isolated mode, The default; each package only reaches its explicitly declared dependencies via symlinks into the virtual store.

lifecycle scripts, preinstall/install/postinstall/prepare/etc. Run during install/build/publish; gated by pnpm's build script approval system (unlike npm, which runs them unconditionally).

lockfile / pnpm lock.yaml, Records exact resolved versions, integrity hashes, and the full dependency graph. Human diffable YAML. Must be committed for reproducibility.

monorepo, A single repo containing multiple related packages, with first class pnpm support via workspaces, the workspace protocol, catalogs, and recursive commands.

node linker, key controlling node modules layout strategy: isolated (default, strict), hoisted (flat), pnp (Plug'n'Play).

node modules, Standard Node resolution directory; under pnpm's isolated mode, root node modules holds only symlinks into, not actual files.

non flat node modules, pnpm's default two level layout: root symlinks for direct deps only, with each package's own transitive deps nested under.

optionalDependencies, Packages pnpm attempts to install but won't fail the overall install over if unresolvable/unbuildable (e.g. platform specific native binaries).

overrides, pnpm.overrides in package.json; forces specific transitive dependency versions repo wide, regardless of what upstream packages request. For security patches or conflict resolution; can mask real incompatibilities if used carelessly.

package cache (tarball cache), Directory of raw downloaded files, keyed by name+version. Distinct from the content addressable store (which holds processed individual files); avoids re downloads.

patched dependency, A package modified locally via, tracked as a patch file and re applied on every install; recorded in pnpm.patchedDependencies.

peer dependency resolution / peer dependency aware instancing, pnpm creates multiple virtual store instances of a package, one per unique peer version context required by different consumers, avoiding silent mismatches that flat hoisting causes.

peerDependencies, Packages a package expects the consumer to provide, not bundle itself (e.g. a component library expecting react).

phantom dependency, A package your code imports but never declares in package.json; works only because a hoisting based manager exposed it as a side effect. pnpm's isolated mode eliminates these by design, undeclared imports fail immediately.

pnpm create, Scaffolds via a starter without permanent install; shorthand over that auto prepends to the given template name.

pnpm deploy, Copies a workspace member plus its production only dependency closure into a self contained, portable output directory for deployment (e.g. into Docker).

pnpm dlx, Fetches a package on demand, runs it once, discards it. No permanent install, nothing added to package.json/lockfile.

pnpm exec, Runs a binary from the project's local directly, without a package.json script entry. Local only; does not fall through to global installs.

pnpm field, The key in package.json for pnpm specific settings (overrides, patchedDependencies, onlyBuiltDependencies, peerDependencyRules, packageExtensions) kept co located with the manifest and committed.

pnpm patch, extracts a package to an editable temp dir; generates and registers a file, reapplied on every install. Vendors upstream bug fixes without forking.

pnpm lock.yaml, See lockfile.

pnpm workspace.yaml, Root config declaring the workspace via a packages glob list; optionally a / key for shared version constraints.

pruned artifact, The output of: files needed to run one workspace member in production, with runtime deps resolved into a standalone node modules.

publish rewriting, 's rewriting of / specifiers to concrete resolved version numbers before the tarball reaches the registry, so it's consumable by any installer.

recursive command ( r / recursive), Runs across all workspace members, respecting topological order by default; combinable with to scope the set.

reflink, Copy on write filesystem clone (Btrfs, APFS, XFS) where blocks are only duplicated on write. pnpm's fallback when hard links aren't possible across volumes.

registry, The package server pnpm fetches from (default: registry.npmjs.org); configurable globally or per scope for private registries.

reproducible install, An install producing identical node modules given the same lockfile, anywhere, any time, via pinned versions, integrity hashes, and in CI.

resolved dependency graph, The full DAG of every package+version needed to satisfy all declared/peer/override constraints; stored in so it needn't be recomputed each install.

semver range, A version specifier describing acceptable versions (, ); resolved to one exact pinned version at install time.

shamefully hoist, flag replicating npm's fully flat hoisting, deliberately named to discourage use. Disables phantom dependency protection entirely; escape hatch only, never permanent.

store path, The filesystem location of the content addressable store (varies by OS); configurable via. Must share a volume with projects for hard links to work.

store prune; removes store entries no longer referenced by any installed project, reclaiming disk. Safe any time, pruned packages simply re download if needed later.

symlink, A filesystem pointer redirecting one path to another; pnpm's mechanism for wiring virtual store entries into node modules, transparent to Node's resolution.

topological ordering, Execution order for recursive commands where a dependency always runs before its dependents, computed from the resolved workspace graph.

transitive dependency, A package not directly declared but required by something that is (or by something that requires that, etc.). Fully recorded in the lockfile; not directly importable under pnpm's isolated layout unless separately declared.

virtual store, The directory holding hard linked package contents in a deduplicated flat layout.

workspace, A pnpm project of multiple packages managed together, declared via.

workspace member, A directory matched by workspace globs, with its own package.json; independently targetable via.

workspace protocol, The // specifier that resolves to a local sibling package at install time, rewritten to a concrete version at publish time.

workspace root, The top level directory holding and a typically root package.json for shared tooling.

zero install, A Yarn PnP associated workflow (committing install artifacts so install is never needed post clone); pnpm has no direct native equivalent, verify current docs for its recommended offline strategy.


Part 5. First Install And Cli Basics.

Your First Install: the pnpm CLI and Why It Exists.
One store, one command, zero confusion: pnpm does exactly what npm does at the surface, but stores every file once and hard links it everywhere, making installs fast and your disk happy.

Tier: Beginner Lesson handle: Take an existing repo, install pnpm via Corepack, run, then add one runtime dep and one dev dep, and explain out loud what changed in package.json and what pnpm printed.

Intuition.

Imagine you work at a library. Every time a student requests a copy of The Great Gatsby, you don't print a new book. You check whether the library already owns that edition. If it does, you hand the student a card that says "your copy is on shelf B 17." The physical book stays in one place; only the card is duplicated.

npm and Yarn work more like a photocopier: every project that needs lodash gets its own physical pile of paper. Open ten projects and you have ten copies of the same files. npm improved this somewhat with a cache, but the cache is just a warm up shortcut, what lands in node modules is still a fresh duplicate every time.

pnpm works like the library. There is a single global store on your machine, one physical copy of every file, for every version of every package you have ever installed. When a project needs lodash, pnpm reaches into the store and creates a hard link into that project's node modules. No copying; the same bytes on disk are simply referenced from two places. This is why pnpm installs can feel almost instantaneous after the first time, and why five projects using the same version of React do not multiply your disk usage by five.

That library analogy also captures a second thing pnpm cares about deeply: who is allowed to read which shelf. But that's rung 3 and rung 4. For now, focus on the surface: pnpm is a drop in replacement for and that happens to be faster, leaner, and more disciplined.

What's actually happening.

The three tools in the Node.js packaging ecosystem.

Before learning pnpm commands, it helps to know why three tools exist at all.

npm ships with Node.js itself. It invented package.json, the node modules convention, and the registry at npmjs.com. It is the universal baseline; everything interoperates with it.

Yarn (originally Yarn Classic, later Yarn Berry) was created by Facebook engineers who needed faster, more reliable installs at scale. It introduced the lockfile as a first class concept, offline installs, and workspaces. It competed by being faster than early npm.

pnpm (the "p" stands for "performant") took a different architectural bet: instead of flattening all packages into a single node modules directory, use a symlink and hard link layout backed by a central content addressable store. The result is that pnpm is typically the fastest of the three on repeat installs, uses the least disk space across multiple projects, and enforces stricter dependency access rules, but it is otherwise compatible with the same package.json format and npm registry.

You do not need to switch your whole world to pnpm. Projects that use pnpm just replace npm/Yarn in day to day use. The registry, package.json, and the published packages themselves are unchanged.

package.json: the project's wishlist.

Every Node.js project has a package.json at its root. The two sections you will touch most in this lesson are:

dependencies, packages your program needs to run. If you ship a web server, everything the server imports at runtime belongs here.

devDependencies, packages you need to build or test the project, but that are never required by end users or production servers. TypeScript, ESLint, Jest, Prettier, Vite, these all belong in devDependencies.

The distinction matters in several real ways:
When you publish a library to npm, only dependencies are pulled in by consumers. devDependencies are ignored. Getting this wrong bloats everyone who installs your package.
In CI environments or Docker builds, you can run to skip devDependencies entirely, keeping your production image lean.
When reading a package.json diff in a code review, a change to devDependencies is low stakes; a change to dependencies affects what ships to users.

Version ranges.

The (caret) in means "compatible with 1.0.0", any version is acceptable. The tilde is narrower: means. An exact pin like (no prefix) means only that exact release.

pnpm (and npm and Yarn) all resolve these ranges at install time and write the resolved exact version to a lockfile. The lockfile is what guarantees reproducible installs. We will go much deeper on lockfiles in rung 5; for now, treat it as a file pnpm manages and that you commit to source control.

Corepack: the version manager for package managers.

Node.js ships with a tool called Corepack that manages which version of pnpm (and Yarn) your project uses. Instead of installing pnpm globally with npm, you enable Corepack and let it handle version pinning per project.

The key file is the field in package.json:

When this field is present and Corepack is enabled, any pnpm command you run in that directory automatically uses exactly that version, no more "works on my machine" mismatches caused by different team members having different global pnpm versions.

Corepack transparently downloads and caches the pinned version the first time you use it. After that it is instant.

What pnpm install actually does.

When you run in a project directory, pnpm:
Reads package.json and.
Resolves the full dependency graph, your direct deps and all of their transitive deps.
Downloads any packages not already in the global content addressable store ( on Linux/macOS, similar on Windows).
Hard links the required files from the store into a virtual store inside node modules.
Creates symlinks so that your code can and find it.
Prints a summary: how many packages were added, how many were already in the store, and time taken.

The first install for any given dependency is full speed network. Every subsequent install, for this project or any other on your machine, reuses the store and skips the download entirely. That is the mechanism behind pnpm's reputation for speed.

The six steps of, in order, only the store miss path touches the network.

The workflow (copy this).

Follow these steps in a real terminal. You will need Node.js already installed; verify with.

Step 1, Enable Corepack.

Corepack ships with Node.js but is off by default. Enable it once:

You may need administrator/sudo privileges. This only needs to be done once per machine.

Step 2, Create (or clone) a project.

If you already have a repo, cd into it. If you want to create a fresh one for practice:

creates a minimal package.json with default values. We use npm here just to scaffold the file; we will never use npm again in this project.

Step 3, Pin pnpm via Corepack.

Corepack downloads the latest pnpm, adds a field to your package.json, and activates it for this directory. From this point forward, typing pnpm in this directory routes through Corepack's pinned version.

Verify it worked:

You should see a version number printed. If you see an error, check that Corepack is enabled.

Step 4, Install existing dependencies.

If you cloned an existing repo that already has a package.json with dependencies listed, install them:

Watch the output. pnpm prints:
Each package being resolved (briefly)
A summary line like
Disk usage stats showing how much came from the store vs. the network

If the project had no dependencies yet, the output is nearly instant and says something like.

Step 5, Add a runtime dependency.

This does three things simultaneously:
Downloads (or retrieves from store) the axios package and all its dependencies
Adds to the dependencies section of package.json
Writes the exact resolved version into

You will see output like:

"reused 3" means three packages were already in the global store and required zero network traffic.

Open package.json, you will find axios now listed under.

Step 6, Add a dev dependency.

The flag (long form: ) routes the package into devDependencies instead of dependencies. TypeScript is a build tool; your running application never needs it, so it belongs here.

After this command, open package.json again. You will see:

Both packages are physically present in node modules and usable right now. The distinction is purely about what gets shipped to production or to consumers of your library.

Step 7, Remove a package.

pnpm removes the entry from package.json, cleans up, and removes the symlinks from node modules. The files stay in the global store, they might be needed by another project. If you want to clean up the store, that is a separate command covered in rung 3.

Step 8, Inspect what you have.

Lists every package currently installed in the project, with version numbers. Add to see transitive dependencies at a given depth, or to see the full tree.

Shows why a package is installed, whether it is a direct dep you added, or pulled in transitively by some other package. Useful for auditing your dependency graph.

Produce the artifact.

By the end of this lesson, your project directory should contain:

package.json (your final version should look roughly like this):

(Swap axios for any runtime package of your choice, zod, chalk, and keep TypeScript as your dev dep example.), generated automatically. Do not edit it by hand. Commit it to source control. It should have appeared after your first or., generated automatically. Add this to. Do not commit it.

Narrate out loud (or in comments) what changed:

After, say or write:
"pnpm added to the dependencies section of package.json because my code will import it at runtime. It printed that N packages were resolved and K were reused from the store, meaning only N K actually hit the network. The exact pinned version is now in."

After, say or write:
"pnpm added typescript to devDependencies because it is only needed to compile my code, not to run it. If someone s this project, TypeScript will not be installed. The flag is the entire mechanism that makes that distinction."

If you can explain those two paragraphs without reading them, you have absorbed the lesson.

Pitfalls.

Pitfall 1, Running out of habit in a pnpm project.

Symptom: You see both (npm's lockfile) and in the repo. Your teammates get confusing install errors.

Fix: Delete. In projects using pnpm, only should exist. You can add a file with and set the engines field in package.json to enforce that contributors use pnpm. Alternatively, pnpm's onlyBuiltDependencies and packageManager field enforcement via Corepack make it hard to accidentally use npm once set up.

The real fix is muscle memory: if you have Corepack enabled and the field set, Corepack will intercept and warn (or error) that this project uses pnpm. Lean on that guard.

Pitfall 2, Adding a build tool to dependencies instead of devDependencies.

Symptom: Your published library drags TypeScript, Vitest, or ESLint into every project that installs it. Users complain about bloated installs.

Fix: Before running, ask: "Does production code that runs this package need this dep?" If no, use. The canonical heuristic: everything in your tsconfig.json becomes compilerOptions.types, your test runner, your bundler, all. Everything your compiled output imports at runtime, no flag (goes to dependencies).

Pitfall 3, Forgetting to commit.

Symptom: CI installs a slightly different version of a transitive dependency than you tested locally, causing intermittent failures.

Fix: Always commit. It is not optional. Treat it the same as source code. If your has a blanket rule from a previous project, remove it.

Pitfall 4, Running when you meant.

Symptom: You wanted to install a new package, but (no arguments) just syncs what is already in package.json. Your new package is not there.

Fix: Understand the two modes, reads package.json/ and syncs node modules to match. No new packages are added unless they are already declared., installs a new package AND adds it to package.json and the lockfile.

is for "give me what this project already needs." is for "I want a new thing."

Pitfall 5, Corepack not enabled, so pnpm is not found.

Symptom: After cloning a repo with a field, you get.

Fix: Run once on your machine. If you are in a constrained environment where Corepack is not available, you can install pnpm globally via npm  as a fallback, but you lose the version pinning benefit. For team projects, document the Corepack setup step in your README.

Pitfall 6, Checking node modules into source control.

Symptom: Your repo is gigabytes large. Pull requests contain thousands of changed files. Colleagues curse you.

Fix: Add node modules to immediately. It should never be committed. pnpm can reconstruct it from package.json and in seconds. There is no scenario in which committing node modules is correct.

Pitfall 7, Using when you meant.

Symptom: You ran thinking it would just install what's in the lockfile, but instead it upgraded packages and changed the lockfile unexpectedly.

Fix: Know the difference, installs exactly what the lockfile says. Safe to run anytime., resolves fresh versions within your package.json version ranges and rewrites the lockfile. Intentional upgrade, not a sync.

Use as your default "sync my node modules" command.

Terms used.

pnpm, A package manager for Node.js. Stores packages in a single global content addressable store and uses hard links to expose them to individual projects, avoiding file duplication.

Corepack, A tool bundled with Node.js that manages which version of pnpm (or Yarn) a project uses, based on the field in package.json. Enables version pinning without a separate installation step.

packageManager field, A package.json field like that tells Corepack exactly which package manager version to use for this project.

dependencies, Packages required by your program at runtime. Installed in all environments (development, CI, production).

devDependencies, Packages needed only during development or build steps (TypeScript, ESLint, test runners). Not installed when you run, and not pulled in by consumers of a published library.

content addressable store, pnpm's global cache directory where each package file is stored exactly once, identified by its content hash. Usually located at on Linux/macOS. Covered in depth in rung 3.

hard link, A filesystem feature where two directory entries point to the same physical data on disk. pnpm uses hard links to expose store files in node modules without copying bytes. Covered in depth in rung 3., The lockfile pnpm writes and reads. Records the exact resolved version of every package in the dependency graph. Guarantees reproducible installs. Must be committed to source control., The command to install a new package and record it in package.json and the lockfile. Use to add to devDependencies., Synchronizes node modules to match what is declared in package.json and pinned in. Does not add new packages., Uninstalls a package, removing it from package.json, the lockfile, and node modules., Displays currently installed packages and their versions., Explains why a particular package is present in the install (direct dep vs. transitive dep pulled in by something else).

version range, A semver expression in package.json like (compatible with 1.x) or (compatible with 1.0.x). pnpm resolves these to exact versions at install time.

transitive dependency, A package your code does not directly import but that one of your direct dependencies requires. pnpm installs the full graph, not just your direct deps., Re resolves version ranges in package.json to find newer matching versions and rewrites the lockfile. Different from, which respects the existing lockfile.

Going deeper.

You now have the command surface of pnpm down. You can bootstrap a project, install its deps, add new packages (distinguishing runtime from dev), and remove packages you no longer need. That covers roughly 90% of day to day interaction with the tool.

The natural next question is: once you have pnpm running a project, how do you actually use the code you installed? How do you run scripts defined in package.json, invoke CLI tools that live in, or try a tool without installing it at all? That is rung 2, Scripts, Binaries, and One Off Tools, which teaches, and.

Beyond that, the deeper you go the more you will want to understand why pnpm is fast: the global store and hard link mechanism (rung 3), and the symlink layout that enforces strict dependency access (rung 4). Those two rungs are where pnpm stops feeling like "npm but faster" and starts feeling like a genuinely different tool with a coherent philosophy. The intuitions you built in this lesson, one store, one copy, declared vs. transitive, are exactly the foundation you need to make sense of what comes next.

To verify you are ready for rung 2: Open a project that has at least one script in package.json (e.g., ). Run it with pnpm. If you can do that without looking anything up, you are ready.


Part 6. Running Scripts And Dlx.

Scripts, Binaries, and One Off Tools.
Command center: You can run project scripts and invoke both locally installed and ephemeral CLI tools, and you know exactly which one to reach for.

Tier: Beginner Lesson handle: Wire up a dev and build script, run a project local linter with, and scaffold a throwaway project with, then articulate when exec vs dlx is correct.

Intuition.

Think of your project like a professional kitchen. When you hired the kitchen staff, each person came with specific tools they know how to use. The knife sharpener knows how to use a whetstone. The pastry chef knows how to use a piping bag. Those tools live in the kitchen's supply closet.

Now imagine two different situations:

Situation A: You want to use the knife sharpener's whetstone to sharpen a knife for tonight's dinner service. The whetstone is already in the closet. You just need to tell the sharpener to use it. That is, you already installed the tool, you just need to run it directly.

Situation B: You need to deep clean the walk in freezer, but you only ever do this once a year. You are not going to hire a full time freezer cleaning crew and give them a permanent spot in the kitchen. You call a cleaning service, they come, do the job, and leave. No permanent staff added. That is, you fetch a tool, run it once, and it does not stick around in your dependencies.

And then there is a third, quieter thing happening all the time. This is the kitchen's order ticket system. When a server puts in a ticket for "the salmon special," the kitchen executes a known sequence of steps to produce that dish. Your package.json scripts are the recipe cards; fires them.

Keep these three mental images, order tickets, closet tools, visiting cleaners, and this whole lesson will feel like labeling things you already understand.

What's actually happening.

The scripts field and.

Your package.json contains a scripts object. Each key is a script name; each value is a shell command. When you run, pnpm reads that value and executes it in a temporary shell that has your project's directory prepended to PATH.

That last part is crucial and is worth repeating: pnpm temporarily injects into PATH for the duration of any command. This is why you can write without a full path to ESLint, during the run, the shell can find eslint in just as if it were a global system command.

The command pnpm executes is whatever shell string you put in the script value. On POSIX systems that is usually. On Windows, pnpm handles the platform differences for you.

The implicit shorthand.

For any script whose name is not a pnpm reserved word, you can drop the run keyword:

Reserved words that you cannot shorthand include things like install, add, remove, update, publish, and a handful of others that are pnpm's own subcommands. For everything else, dev, build, lint, test, start, typecheck, your custom names, the shorthand works. When in doubt, use the explicit form. The shorthand is purely a convenience.

Lifecycle scripts: pre and post.

pnpm recognizes a convention borrowed from npm: if a script named prebuild or postbuild exists, pnpm automatically runs it before or after build. The pattern is and for any script name.

Running will execute all three in sequence: prebuild becomes build becomes postbuild. You do not invoke them manually; pnpm finds and runs them automatically.

One important difference from npm: pnpm does not run pre/post hooks for arbitrary scripts by default. It runs them for the conventional lifecycle names. Check current pnpm documentation for the exact behavior with if this matters to your workflow, because this default has changed across versions.

Where binaries live and how they get there.

When you install a package that ships an executable, ESLint, TypeScript, Vite, Prettier, pnpm places a shim in. This directory is a flat collection of scripts, one per binary that any installed package declared in its bin field.

pnpm's symlinked node modules layout (covered in depth in L04) means the actual binary files live in the content addressable store. What you see in are thin shims that resolve back to the real files. For your purposes as a script author, this is invisible, you just know that after, your declared dependencies' CLIs are available in.

You can inspect this directory yourself:

You will see entries for every binary that any of your direct or transitive dependencies exposed.: running a local binary directly.

runs a binary from your project's without going through a package.json script. It is equivalent to prefixing the binary with but with platform normalization and less typing.

Use when:
You want to invoke a local binary interactively, from the terminal, without adding a permanent entry to scripts.
You are debugging or exploring what a tool does with specific flags.
You are writing a CI step or shell script that calls a project local tool by name.
You need to pass flags or arguments that would be awkward to embed in package.json.

only looks in your project's. If the package is not installed, the command fails with a "not found" error.: fetch, run, discard.

does something fundamentally different: it downloads the package into a temporary, isolated location (not your project's node modules), runs its binary, and then the installation is gone. Nothing is added to your package.json or. Your project's dependency graph is untouched.

That downloads cowsay into a temporary store, runs it, prints the output, and leaves. Run it again tomorrow and pnpm may re fetch it (or use a cache, depending on version and settings). Either way, it is not a permanent part of your project.

is the right tool when:
You want to scaffold a new project, you need or exactly once.
You want to run a one time utility, a migration script, a code formatter on a directory you are exploring, an audit tool.
You explicitly do not want the tool in your project's dependencies. Installing ESLint just to run it once is pollution; dlx keeps the graph clean.
You are evaluating a tool before committing to it.

pnpm caches dlx downloads so repeat invocations are fast, but the package is never written into your project.: scaffolding shorthand.

is a thin wrapper around specialized for packages. The two commands below are equivalent:

pnpm automatically prepends to the template name. fetches; fetches. Use when scaffolding; use for everything else that is not a tool.

The workflow (copy this).

Follow these steps in order to build the muscle memory for this lesson's three commands.

Prerequisites: A project initialized with and a few dev dependencies already installed. If you do not have one, create a scratch directory, run, then.

1. Add a dev and build script to package.json

Open package.json and add (or replace the placeholder scripts block with):

If you installed Vite or another bundler instead of raw TypeScript, substitute the appropriate commands. The pattern is the same regardless of what lives inside the script value.

2. Run your scripts and observe PATH injection

Notice that tsc is found even though you never installed TypeScript globally. pnpm injected into PATH. Type inside a pnpm script by adding and running, you will see at the front.

3. Add a lifecycle hook

Add prebuild to your scripts:

Run. Observe that all three lines execute without you invoking prebuild or postbuild directly.

4. Run your linter with

Make sure ESLint is installed ( if not). Then run it directly without a script entry:

Compare this to running eslint bare in your terminal, it will likely fail with "command not found" unless you have ESLint installed globally. finds the local one.

5. Scaffold a throwaway project with

Navigate to a scratch directory (outside your project) and run:

Or using the shorthand:

Observe:
A new directory is created.
Your original project's package.json and lockfile are unchanged.
is not in your node modules. It was fetched to a temp location and discarded after scaffolding.

6. Confirm exec vs dlx by observing failure behavior

Run a package that is not installed in your project using:

If Prettier is not in your node modules, this fails: pnpm exec only looks locally.

Now run it with:

This succeeds because fetches the package from the registry on demand. That is the definitive behavioral distinction between the two commands.

Produce the artifact.

Here is the target state for this lesson's deliverable. Fill in the blanks with your project's actual tooling; the structure is what matters.

package.json (scripts block).

What this demonstrates:
dev, build, preview, core workflow scripts using a local Vite install.
typecheck, lint, format, secondary scripts, each invoking a locally installed binary by its short name (pnpm adds to PATH).
prebuild, automatically runs typecheck before every build. Your CI catches type errors before the bundle runs.
postbuild, prints a confirmation message after build completes.

Commands to memorize.

Pitfalls.

Pitfall 1: Using for tools you use every day.

Mistake: Your team runs in CI. Every CI run downloads Prettier from scratch (or waits for a cold cache). Build times balloon.

Fix: If you run a tool more than occasionally, install it as a dev dependency and call it through or a package.json script. is for genuinely ephemeral use. For CI, the tool should be in devDependencies so the lockfile pins its version and restores it reliably.

Pitfall 2: Forgetting that script shorthand breaks on reserved words.

Mistake: You have a script named and run. pnpm parses install as its own subcommand and produces a confusing error.

Fix: Always use. The shorthand is a convenience, not a guarantee. When your script name starts with or contains a word pnpm uses as a subcommand, use the explicit form. If ambiguity is a concern, rename your script ( is safer).

Pitfall 3: Expecting to find globally installed binaries.

Mistake: You installed eslint globally with but not locally. You run expecting it to work.

Fix: only searches your project's local. It does not fall through to global installs. If the binary is not a local dependency, will not find it. Install it as a dev dependency or use.

Pitfall 4: Relying on implicit pre/post hooks without checking pnpm version behavior.

Mistake: You write a pretest script expecting pnpm to run it automatically before test. You deploy and it silently does not run because of a setting or version difference.

Fix: Verify the current pnpm documentation for. This option has existed as a knob and its default has shifted across major versions. For critical hooks (like type checking before a build), call the pre step explicitly inside the main script. This is unambiguous and does not depend on hook behavior.

Pitfall 5: Confusing and for same package calls.

Mistake: You run instead of. pnpm prepends automatically, so you end up asking for, which does not exist.

Fix: With, omit the prefix. With, include the full package name. Mnemonic: becomes pnpm fetches. becomes pnpm fetches (same result, you specify the full name).

Pitfall 6: Putting complex logic directly in package.json script values.

Mistake: Your build script becomes a 200 character shell one liner with conditionals, environment variable exports, and multiple piped commands. It is unreadable, untestable, and breaks on Windows.

Fix: Write a small Node.js or shell script file  and invoke it from package.json. This keeps package.json a table of contents, not an implementation file. The logic is reviewable, testable, and version controlled properly.

Pitfall 7: Neglecting to pass flags through to the underlying binary.

Mistake: You run expecting the flag to reach ESLint. Instead pnpm tries to interpret as a pnpm flag and throws an error or ignores it.

Fix: Use to separate pnpm's own flags from arguments you want to pass through to the script:

Alternatively, define a dedicated script in package.json that hard codes the flag. For fixed workflows this is cleaner than remembering the separator every time.

Terms used.

The pnpm command that executes a named entry from the scripts field of package.json. Injects into PATH for the duration of the script.

script shorthand
The ability to call instead of for any script whose name is not a reserved pnpm subcommand (like install, add, remove, publish, etc.).

lifecycle scripts
Automatically executed scripts that pnpm runs before  or after  a named script. For example, prebuild runs before build; postbuild runs after. Behavior depends on pnpm configuration and version.

A flat directory inside node modules that contains executable shims for every binary declared by any installed package. pnpm prepends this directory to PATH when running scripts, making locally installed CLI tools available by name.

Runs a binary from the project's local directly, without needing a package.json script entry. Only finds locally installed packages. Equivalent to but cross platform.

Fetches a package temporarily from the registry, runs its binary, then discards the installation. Adds nothing to package.json or. Suitable for one off tools and scaffolding. Short for "download and execute."

A shorthand over for scaffolding packages. fetches and runs. Equivalent to.

PATH injection
The mechanism by which pnpm temporarily adds to the front of the shell's PATH environment variable when executing scripts, making local binaries findable without their full paths.

separator
A shell convention that signals "everything after this is not a flag for the current command." Used with to pass flags through to the underlying script binary rather than having pnpm try to interpret them.

Going deeper.

You can now wire up and run the full day to day command surface of a pnpm project: scripts, local binaries, and ephemeral tools. Before moving forward, make sure you can answer these without looking:
What is the one condition that makes fail even though the script exists? (Answer: the name collides with a pnpm reserved subcommand.)
What does leave behind in your project after it runs? (Answer: nothing, no changes to package.json or the lockfile.)
If a colleague runs and gets "not found," what is the most likely cause? (Answer: ESLint is not installed as a local dev dependency.)

What to explore before the next lesson:

Look inside your project's directory. Notice the shims point somewhere into the hidden virtual store folder, not directly to a path. Why is that? That architecture, the content addressable store and the hard links that tie it to each project, is exactly what L03 unpacks. Understanding it will make you far better at diagnosing install problems and appreciating why pnpm installs are so much faster on a warmed machine.

Bridge to L03: The speed and disk efficiency you observed when running for the first time comes from a single mechanism: one physical copy of each file version stored globally, linked into every project that needs it. L03 opens that mechanism up completely.


Part 7. Store And Hardlinks.

The Content Addressable Store and Hard Links.
One physical copy, infinite projects: pnpm stores every file version once on disk and hard links it into every project that needs it, that is the entire secret to its speed and efficiency.

Tier: Novice Lesson handle: Install the same large dependency in two separate projects, locate the store with, and demonstrate (via disk usage or inode inspection) that the package's files are shared rather than duplicated.

Intuition.

Imagine a library that owns exactly one physical copy of every book. When you check out a book, the library does not photocopy it and hand you the copy, it hands you a card that says "shelf B 7" and puts your name on the card. When your friend checks out the same book, they get their own card pointing to the same shelf B 7. Two borrowers, one book, zero duplication.

pnpm's global store works the same way. Every file from every package version you have ever installed lives exactly once inside the store, identified by the hash of its contents (that is what "content addressable" means). When you run in a project, pnpm does not copy those files into your node modules. Instead it creates hard links, filesystem level pointers, from node modules back to the one true copy in the store. The bytes on disk are shared. The operating system's file table just records that two paths refer to the same physical data.

The practical consequences are dramatic:
Installing the same package in ten projects costs roughly the disk space of one install.
The second install of a package you already have in the store is nearly instant, every file already exists; pnpm only needs to create the hard links.
Disk usage across a developer machine with many JavaScript projects drops sharply, sometimes by gigabytes.

This is the central mechanism that distinguishes pnpm from npm and Yarn Classic, both of which physically copy files on every install.

What's actually happening.

The content addressable store.

When pnpm downloads a package, it unpacks the tarball and processes each file individually. For every file it computes a cryptographic hash of the file's contents (the exact algorithm is an internal detail; think of it as a fingerprint). The file is then stored at a path derived from that hash inside the global store directory.

Because the store key is the file's content hash, not the package name or version:
Two packages that happen to contain the same file (common for license files, for example) share a single store entry.
If a package releases a patch version in which only three files changed, only those three new file hashes are added to the store. The unchanged files continue to point to their existing store entries.
Corrupted files are detectable: if a file's current bytes do not match its hash, pnpm knows it is stale.

The store is append only in normal operation. Entries are never removed during, only by explicit pruning commands (covered below).

Hard links.

A hard link is a directory entry that points directly to an inode, the kernel data structure that tracks a file's actual data blocks on disk. When two paths share an inode, they are indistinguishable from the kernel's perspective. Neither is "the original"; both are equally real. Deleting one does not affect the other, because the kernel only frees the data blocks when the inode's reference count drops to zero (i.e., all hard links are removed).

pnpm exploits this: after downloading (or locating) the store entry for a file, it calls the equivalent of to create a new directory entry for the same inode. The bytes are not copied. The inode reference count increments by one. From node modules's perspective the file is fully present and readable. From the store's perspective nothing changed.

On a typical Linux or macOS filesystem this is a syscall that takes microseconds per file, regardless of file size. A 5 MB minified bundle hard links in the same time as a 1 KB JSON manifest.

Reflinks and copy fallback.

Hard links have one important constraint: both paths must live on the same filesystem volume. If your store and your project are on different drives (or in some containerized environments where the store is mounted separately), a hard link is impossible.

pnpm handles this gracefully with a fallback hierarchy:
Hard link, tried first, used whenever store and project share a volume.
Reflink (copy on write clone), on filesystems that support it (Btrfs, APFS, XFS with ), pnpm creates a reflink. A reflink is like a hard link in that no bytes are physically duplicated at creation time; the OS only materializes separate data blocks if one copy is written. This is nearly as efficient as a hard link.
Full copy, the last resort, used when neither hard link nor reflink is available. Performance and disk usage degrade to npm level behavior, but correctness is maintained.

pnpm always tries the fastest option first and only falls back when the filesystem forces it to.

You can check which strategy pnpm will use with and by noting whether the store lives on the same volume as your projects. In most single machine setups, hard links are used automatically with no configuration required.

The package cache vs. the store.

These two concepts are related but distinct:
The store is the content addressed file store described above. It holds actual file content, addressed by hash. This is the permanent, shareable backing data.
The package cache (sometimes called the tarball cache) holds the raw tarballs downloaded from the registry, keyed by package name and version. Caching tarballs means pnpm does not re download a package it has seen before, it unpacks the cached tarball and populates the store from it.

In practice you rarely need to distinguish them for day to day work. When people say "pnpm's cache," they usually mean the combination of both. The commands and operate on the file store specifically.

The virtual store.

Inside each project's node modules, pnpm creates a hidden directory called. This is the virtual store, a flat directory of every package at every version actually resolved in the project, each with its own node modules subfolder containing its direct dependencies. The top level node modules contains only symlinks to entries in the virtual store for packages that your package.json directly declares. This layout is the subject of L04; for now just note that the virtual store entries are themselves populated by hard links from the global store.

The workflow (copy this).

This procedure produces the concrete artifact: two projects sharing the same store files for a large package.

Step 1, Confirm pnpm is installed.

If you need to install pnpm, follow the official installation guide at pnpm.io (the recommended method varies by OS and changes over time; do not rely on a memorized command).

Step 2, Locate your global store.

This prints the absolute path to the store directory on your machine. On macOS it is typically somewhere under; on Linux under; on Windows under. The exact path depends on your OS and configuration.

Save this path, you will reference it in later steps.

Step 3, Create two isolated projects.

Step 4, Install a sizable package in both projects.

Pick any package with a reasonably large footprint so the disk difference is visible. typescript is a good choice, it is widely used and contains many files. Substitute any package you prefer.

Notice the second install is noticeably faster than the first. The files were already in the store; pnpm only created hard links.

Step 5, Compare disk usage.

On macOS/Linux, use du to measure apparent disk usage:

On most systems you will see that the combined du total is roughly what you would expect for two installs, but the actual blocks used is close to one install. This is because du counts blocks per inode, and when two paths share an inode only one set of blocks is counted (behavior varies slightly by OS and du flags, see Pitfalls).

Step 6, Inspect inodes to confirm sharing (Linux/macOS).

Find a specific TypeScript file and check its inode in both projects:

If hard links are active, the inode numbers will be identical. Same inode = same physical file on disk. That is the proof.

Also confirm the link count:

Look for (or higher). A link count above 1 confirms this inode is referenced by more than one path, the store entry plus at least one project's node modules.

Step 7, Inspect the store directly.

You will see a directory structure organized by hash. Browsing inside, you can find the actual files. The internal layout is an implementation detail and may change between pnpm versions, treat the store as opaque for everyday use, navigated via pnpm commands rather than manual browsing.

Step 8, Prune the store (optional).

This removes store entries that are no longer referenced by any installed project on this machine. It is safe to run at any time. It does not remove packages that any current node modules depends on, only genuinely orphaned entries (e.g., from projects you have deleted or packages you have since upgraded).

After pruning, still works and the store is intact; it is simply smaller.

Produce the artifact.

Complete this observation log as you run the steps above. This is your proof of concept artifact for L03.

If the inode numbers match and the link count is greater than 1, you have directly observed the hard link mechanism in action. The store works.

Pitfalls.

Pitfall 1: du shows "full size" for both projects.

Symptom: You run on each project's node modules and both show what looks like the full package size. It seems like there is no sharing.

Explanation: du by default counts blocks per unique inode within the scan. When you run it on a single directory, it correctly accounts for hard links within that directory but does not know about inodes shared with other directories outside the scan. So each project looks like it occupies the full space on its own.

Fix: Run du over both directories in the same invocation. Many versions of du will then count shared inodes only once, showing a combined total that is close to a single install's size. Or use the inode inspection approach (Step 6), which is unambiguous.

On macOS, the flag and behavior vary; rely on inode numbers as ground truth.

Pitfall 2: Inode numbers differ between projects.

Symptom: You compare inode numbers for the same file in both projects and they are different. Hard links do not appear to be working.

Explanation: The most common cause is that your store and your projects are on different filesystem volumes. Hard links cannot cross filesystem boundaries, they are a single filesystem concept. This often happens when:
Your store is on an external drive or a separate mount point.
You are running inside a Docker container where the store is volume mounted from the host but the project is on the container's overlay filesystem.
On Windows, the store and project are on different drive letters.

Fix: Ensure both the store and your project directories are on the same filesystem. You can relocate the store by setting in your pnpm configuration (see L06 for configuration details). After moving the store to the same volume, reinstall and the hard links will work.

In cross volume scenarios pnpm automatically falls back to reflinks or copies; you will not see an error, just no sharing.

Pitfall 3: Editing a file in node modules corrupts the store.

Symptom: You directly edit a file inside node modules (debugging, patching) and realize the change affects other projects.

Explanation: Because multiple node modules paths share a single inode with the store, writing to a hard linked file modifies the one physical copy that all projects see. This is almost never what you want.

Fix: Never edit files inside node modules directly. For patching, use (covered in later lessons) or a dedicated patching tool like. These approaches create proper separate copies for your modifications. If you accidentally edited a hard linked file, run in affected projects to restore store consistent copies.

Pitfall 4: Deleting node modules does not free store space.

Symptom: You delete a project's node modules folder expecting disk space to be reclaimed, but df shows almost no change.

Explanation: Deleting the node modules directory removes those hard links, decrementing each inode's reference count. But the inode's data blocks are not freed until the count reaches zero, and the store still holds its hard link. The store is the last reference keeper.

Fix: This is actually correct behavior. If you want to reclaim disk space from packages you no longer use anywhere, run. This removes store entries whose reference count has dropped to zero (no project links them). Only then are the data blocks freed.

Pitfall 5: removes packages you still need.

Symptom: After pruning, a in a project downloads packages you thought were cached.

Explanation: removes entries not referenced by any installed node modules on the machine. If you deleted a project's node modules (or never ran in it yet), the prune sees those packages as unreferenced and removes them.

Fix: is safe to run after confirming all active projects have their node modules installed. If you work on multiple machines or in CI, treat the store as ephemeral, it can always be repopulated from the registry on next install, just more slowly.

Pitfall 6: Windows filesystem limitations.

Symptom: On Windows, you observe lower performance gains or find that hard links do not always work as expected.

Explanation: Windows NTFS supports hard links, but historically there were limits on the number of hard links per file and some tools misbehave when traversing hard linked structures. Additionally, Windows Developer Mode or appropriate permissions may be required in some configurations.

Fix: Ensure Developer Mode is enabled on Windows (required for symlink creation, which pnpm also uses for its layout). On CI Windows agents, check that pnpm has permission to create hard links. Consult current pnpm documentation for the most up to date Windows guidance, as this area has improved significantly across pnpm versions.

Terms used.

Content addressable store
A storage system where each entry is located by the hash of its content rather than by a human chosen name or path. Two identically named files with different contents get different store addresses; two differently named files with the same contents share one address.

Hard link
A directory entry that points to an existing filesystem inode. All hard links to the same inode share the same data blocks. Removing one link does not affect the others; data is freed only when the last link is removed.

Inode
The kernel data structure that tracks a file's metadata (size, permissions, timestamps) and the locations of its data blocks on disk. A file's content lives at an inode; directory entries (including hard links) are just names that point to inodes.

Reflink (copy on write clone)
A filesystem feature where a new "copy" of a file shares the same data blocks as the original. Blocks are only physically duplicated when one copy is written. Supported on Btrfs, APFS, and XFS with reflink support. More efficient than a full copy but requires explicit filesystem support.

Virtual store
The directory inside a pnpm project. It is a flat, deduplicated directory of all resolved packages, each hard linked from the global store. The top level node modules contains only symlinks into the virtual store for directly declared dependencies.

The CLI command that prints the absolute path of the global content addressable store on the current machine.

The CLI command that removes store entries no longer referenced by any installed project, reclaiming disk space.

Tarball cache / package cache
The directory where pnpm caches downloaded tarballs from the registry. Distinct from the content addressable store: the cache holds the raw download, the store holds the processed individual files.

Link count
The number of directory entries (hard links) pointing to a given inode. Visible in and stat output. A link count greater than 1 on a store file confirms it is shared with at least one node modules.

The command to add a new dependency to a project. It resolves the package, populates the store if needed, and hard links files into node modules.

Going deeper.

What to study next.

The symlinked node modules layout (L04), Now that you understand how individual files get into node modules (via hard links from the store), the next question is: what determines which packages appear at the top level of node modules at all? npm and Yarn Classic hoist everything into a flat list, which causes a subtle but serious bug called phantom dependencies. pnpm uses a symlink tree backed by the virtual store to expose only what your package.json declares. L04 is where that layout is explained and where you will learn to diagnose phantom dependency failures.

The lockfile (L05), The store tells pnpm where to find files; the lockfile tells pnpm which exact file versions to use. Understanding the lockfile is what makes installs reproducible across machines and CI environments.

Configuration (L06), If you need to change your store location (e.g., to a faster drive, or to ensure it shares a volume with your projects), in is the setting to reach for. L06 covers the full pnpm configuration surface.

One line bridge to L04.

Every file in node modules arrives via a hard link from the store, but the shape of node modules (which symlinks point where, and which packages are visible to your code) is a separate design decision, and it is pnpm's most opinionated one.


Part 8. Non Flat Node Modules And Strictness.

The Symlinked node modules and No Phantom Dependencies.
The strictest shelf in the room: pnpm only shows you the packages you actually declared, and that strictness catches bugs other managers silently hide.

Tier: Novice Lesson handle: Import a package your project never declared, watch it fail under pnpm, then add it to package.json and watch it resolve, and explain why the same code "worked" under npm.

Intuition.

Imagine a library. npm and Yarn (classic) run it like a big open warehouse floor: every book ever ordered by anyone in the building gets dumped onto one giant set of shelves, and anyone can grab any book at any time regardless of who ordered it. The system works day to day, but it has a hidden flaw: you might accidentally depend on a book that only showed up because a coworker ordered it. The day your coworker stops using that book, your project breaks, even though you never changed anything.

pnpm runs the library completely differently. It gives each tenant (each package) their own locked reading room with shelves stocked only from the books they personally ordered. If you want a book, you have to put it on your own requisition form (your package.json). The books themselves still live in the central warehouse (the content addressable store from L03), but each reading room's shelves hold only pointers (symlinks) to the specific books on that tenant's list.

Those pointers are the symlinks. The reading rooms are the per package directories inside. The requisition form is package.json. And the books you sneak from a coworker's shelf without ordering them yourself are phantom dependencies, the silent bug that pnpm refuses to allow.

This is pnpm's defining architectural decision, and everything else in this lesson flows from it.

What's actually happening.

The flat layout npm creates.

When you run on a project that depends on express, npm does something historically unusual: it puts not just express into node modules, but also every one of express's transitive dependencies, accepts, debug, depd, and so on, directly into your project's top level node modules. This is called hoisting.

Your node modules directory ends up looking roughly like:

Node.js's module resolution algorithm walks up directory trees looking for node modules folders. So when your application code does, Node starts at the current file, looks for, doesn't find it, walks up to the project root, finds (the one that was hoisted there for express's benefit), and silently resolves it. Your code runs. No error.

But debug was never in your package.json. If you upgrade express and express drops its dependency on debug, or pins it to a breaking version, your code silently breaks. You shipped an invisible dependency.

The pnpm layout.

pnpm uses a two level structure:

Level 1, the virtual store at

Every package in your dependency graph, including all transitives, gets its own directory here named. Inside each of those directories is a node modules subdirectory containing exactly what that package declared:

Level 2, symlinks in node modules for declared packages only

Your top level node modules gets symlinks only for the packages you declared in your package.json:

Notice what is absent: debug does not appear as a symlink at the root level. It exists in the store and in the virtual store, but your code cannot reach it directly.

How Node resolution still works through the symlinks.

You might worry: if express is actually a symlink, how does express's own internal code work?

Node resolves symlinks before walking up the directory tree. When express internally requires debug, Node sees that the real location of express is. It looks for there, walks up one level to, and finds debug right there. Resolution succeeds.

From express's point of view, it has a perfectly normal node modules directory next to it containing exactly its declared dependencies. From your project's point of view, only what you declared appears at the root level.

The symlink creates the bridge between your declared dependency and its real location in the virtual store. The virtual store creates isolation between packages' transitive dependency sets.

What a phantom dependency is, precisely.

A phantom dependency (also called a ghost dependency) is any package your source code imports but that does not appear in your package.json (under dependencies, devDependencies, or optionalDependencies). You are relying on the fact that some other package pulled it into node modules as a transitive dependency and the package manager hoisted it within reach.

Under npm and classic Yarn, phantoms are almost invisible. Your code runs fine locally, often for months or years, until:
A transitive dependency gets updated and no longer pulls in the phantom
The direct dependency that brought the phantom in gets removed
You move to a different environment where the hoisting order produces a different structure
Your CI runs a clean install and the hoisting lottery lands differently

Under pnpm, phantoms fail immediately and loudly:

This is not pnpm being obstinate. This is pnpm surfacing a bug that was always there.

The node linker modes.

pnpm supports multiple node module layout strategies via the configuration option:
isolated (the default, described above): the symlink + virtual store layout. Strict, fast, disk efficient.
hoisted: tells pnpm to produce a flat layout similar to npm. All transitive packages are hoisted to the root. Useful as a migration aid or when a tool refuses to follow symlinks, but it gives up pnpm's phantom dependency protection.
pnp: Plug'n'Play mode (Yarn style). No node modules directory at all; resolution is handled by a generated resolution map. Strictest of all, but requires framework support.

For greenfield projects, stay on isolated. Only reach for hoisted when you have a specific third party tool that breaks under symlinks, and treat it as a temporary measure while you file a bug upstream.

The workflow (copy this).

This is the hands on procedure that makes the lesson concrete. Do every step. The failure in step 4 is the point.

Prerequisites: pnpm installed (see L01). A terminal. Node.js available.

Step 1, Create a fresh project

Accept all defaults. You now have a bare package.json with no dependencies.

Step 2, Install one real dependency

Install express. This will pull in debug as one of express's transitive dependencies.

Wait for the install to finish.

Step 3, Inspect the node modules layout

Look at the root node modules:

You should see express and, and very little else. Notice debug is not there at the root level.

Now look inside the virtual store:

You will see a long list of directories, every transitive dependency express needs. Find the one for debug. It exists. It is just not surfaced to your project root.

Verify the symlink for express:

On Unix like systems (including Git Bash / WSL on Windows) you will see it is a symlink pointing into. On Windows with native pnpm, junction points serve the same purpose.

Step 4, Write code that uses the phantom

Create:

Run it:

You should see an error like:

This is the lesson. pnpm's layout made a latent phantom dependency bug immediately visible. Under npm, this same file would have run without error because debug would have been hoisted to your root node modules.

Step 5, Fix it the right way

Add debug to your declared dependencies:

Run again:

It works now. And more importantly, it will keep working even if express drops its own dependency on debug in a future version, because your project now owns that declaration explicitly.

Step 6, Observe what changed in node modules

Now you will see a symlink for debug at the root level, next to express. pnpm created it because you declared it. Both symlinks point into the virtual store, where a single copy of each file lives.

Step 7, (Optional) See what hoisted mode looks like

Create a file in the project root:

Delete node modules and reinstall:

You will now see a flat, npm like layout with debug hoisted to the root, and your phantom code would run again. Then delete and reinstall to return to isolated mode. This comparison concretely illustrates why trades away the safety net.

Produce the artifact.

After completing the workflow, you should be able to produce and explain the following annotated directory tree. Fill in the placeholders based on what you actually observed on disk:

Write a one paragraph explanation (in your own words, without looking at this guide) of:
Why failed before you ran.
Why the same file would have succeeded under npm without that declaration.
What the symlink at represents after the fix.

If you can write that paragraph fluently, you own this lesson.

Pitfalls.

Pitfall 1, "It worked in production, it must be fine".

What happens: You push code that requires an undeclared package. CI uses npm or classic Yarn, hoisting lands in your favor, tests pass, deploy succeeds. Six months later the parent package removes or upgrades the transitive dep and you get a production crash with no local reproduction path.

The fix: Treat phantom dependencies as bugs regardless of whether they currently fail. pnpm's error is a gift; don't suppress it with.

Pitfall 2, Setting node linker=hoisted to "fix" symlink errors.

What happens: A tool (a bundler plugin, an IDE integration, an older CLI) doesn't follow symlinks correctly and throws confusing errors. The quickest fix looks like adding to.

The fix: Check whether the tool has a newer version or a configuration flag for symlink support. Hoisted mode should be a temporary bridge. File an issue upstream. The broader ecosystem has been steadily improving symlink handling as pnpm grows in adoption.

Pitfall 3, Confusing the virtual store with the content addressable store.

What happens: You see and think those are the real files. You wonder why disk usage looks high.

The fix: The files inside are hard linked from the global content addressable store (typically or ). They are not copies. The virtual store is a layout of hard links and symlinks. The real single copy storage is in the global store, covered in L03.

Pitfall 4, Forgetting to declare packages used only in scripts or config files.

What happens: You use only in a startup script that isn't covered by tests. It works under npm because dotenv is hoisted from some other package. Under pnpm it fails at runtime, not at install time, you only discover it in staging.

The fix: Audit all require and import statements in your project, including config files, scripts directories, and test helpers. Each module name must appear in your package.json. Tools like depcheck can automate this audit.

Pitfall 5, Treating.pnpm as a place to manually edit things.

What happens: A developer inspects, gets curious, edits a file in there, and is confused when subsequent runs overwrite or ignore the change.

The fix: Never manually edit anything inside. It is managed entirely by pnpm. If you need to patch a package, use (covered later in the curriculum) which creates a proper, committed patch file.

Pitfall 6, Windows and symlink permissions.

What happens: On Windows, creating symlinks requires either Developer Mode enabled or elevated (Administrator) privileges. Without this, pnpm may fall back to directory junctions or produce errors, depending on the version and configuration.

The fix: Enable Windows Developer Mode (Settings For Developers Developer Mode) to allow symlink creation without elevation. pnpm's documentation covers Windows specific guidance; check current docs for the recommended setup. This is a one time system configuration.

Pitfall 7, Monorepo packages accidentally depending on phantom siblings.

What happens: In a workspace with packages A, B, and C, package A imports from package B without B being declared in A's package.json. In a flat layout this silently works because workspace hoisting puts B's exports within reach. Under pnpm's isolated layout it fails.

The fix: Declare workspace dependencies explicitly using the protocol (covered in L07). This is more work to set up correctly, but it makes inter package dependency relationships explicit, auditable, and correctly reflected in published packages.

Terms used.

Phantom dependency (ghost dependency)
A package that your source code imports but that you did not declare in your package.json. You are implicitly relying on a transitive dependency that another package pulled into node modules for you. Invisible under flat layouts; an immediate error under pnpm's isolated layout.

Flat layout (hoisted layout)
The node modules structure produced by npm and classic Yarn. All packages in the dependency tree, direct and transitive, are hoisted to the root node modules, making them reachable by any file in the project regardless of declaration.

Virtual store
The directory pnpm manages. Contains one subdirectory per in the full dependency graph. Each subdirectory holds hard links to the content addressable store plus a node modules subfolder containing only that package's own declared dependencies (either as hard links or further symlinks). This is where package isolation lives.

Symlink (symbolic link)
A filesystem entry that acts as a pointer to another location. pnpm places symlinks in pointing into the virtual store. Node.js resolves through symlinks, so from Node's perspective the package is reachable, but only if the symlink exists, which only happens for declared dependencies.

Hard link
A filesystem entry that points directly to the same inode as another file. Both names refer to the same underlying data; deleting one leaves the other intact. pnpm uses hard links from the virtual store into the content addressable store so files are not copied but still appear in place. (Covered in depth in L03.)

Content addressable store
pnpm's global on disk cache, typically at on Linux/macOS. Every file from every package version pnpm has ever installed lives here exactly once, addressed by its content hash. The virtual store is populated from here via hard links. (Covered in L03.)

node linker
A pnpm configuration option (set in or ) that controls the node modules layout strategy. Values include isolated (the default: symlink tree), hoisted (npm like flat layout), and pnp (Yarn Plug'n'Play). Check current pnpm documentation for available options and their behavior in your pnpm version.

Module resolution
Node.js's algorithm for finding a module given a require or import path. It starts from the current file's directory and walks up the directory tree looking for node modules folders, resolving symlinks along the way. pnpm's layout is specifically designed to work with this algorithm while enforcing declaration boundaries.

Transitive dependency
A package that your project depends on indirectly: your project depends on A, A depends on B, so B is a transitive dependency of your project. Under flat layouts, transitive dependencies are visible to your code. Under pnpm's isolated layout, they are not, by design.

depcheck
A third party static analysis tool that scans your source files for require/import statements and cross references them against your package.json, reporting undeclared and unused dependencies. Useful for auditing phantom dependencies before migrating to pnpm.

Going deeper.

Why this lesson matters for the rest of the curriculum

The phantom dependency discipline enforced by pnpm's layout is not just a correctness nicety, it is foundational to everything that comes next. The lockfile (L05) is only trustworthy if declarations are complete. Peer dependency handling (L06) only makes sense against a clean dependency graph. Workspace inter package links (L07) require explicit declarations to function correctly in published packages.

Every rung above this one assumes you run in isolated mode with a clean package.json. Get that hygiene right here and the rest builds cleanly.

What to look at next
The pnpm documentation page on "symlinked node modules structure", it has diagrams of the exact symlink paths and is worth bookmarking.
The depcheck npm package, run it against an existing project you maintain under npm to get a concrete list of phantoms waiting to bite you.
The option in the pnpm configuration reference, read the tradeoffs for each mode in the current docs.

Bridge to L05, The Lockfile and Reproducible Installs

Now that you understand what pnpm installs (exactly what you declared, nothing more), L05 turns to the question of which version of each declared package gets installed, and how pnpm guarantees the same answer on every machine, every time, via the lockfile.

L04 of 10, pnpm: Fast, Disk Efficient Package Manager


Part 9. Lockfile And Reproducible Installs.

The Lockfile and Reproducible Installs.
The contract: is the binding agreement between your declared version ranges and the exact graph that every machine must install.

Tier: Intermediate Lesson handle: Configure CI to run, then deliberately bump a dependency and read the resulting diff to explain exactly what changed and why.

Intuition.

Imagine you are a chef who writes a recipe. The recipe says "one medium onion, a handful of thyme, a splash of white wine." That is your package.json, expressive, readable, intentionally flexible. Different cooks reading different days might grab onions of slightly different weights or thyme from different batches.

Now imagine you want to serve the exact same dish at every table, every night, for a year. You need a second document: not the recipe, but the mise en place sheet written by the first cook who nailed it. It says precisely which farm supplied the onions on this batch, exactly how many grams of thyme, exactly which bottle opened, and its lot number. If you follow the mise en place sheet exactly, you get the dish. Every time. Without tasting and adjusting.

is your mise en place sheet.

Your package.json says, meaning "any patch or minor release at or above 18.0.0." That range covers dozens of published versions. On Monday when you first install, React 18.2.0 might be the latest. On Tuesday your colleague clones the repo. By then React 18.3.0 might be out. Without a lockfile, they get something different. Without, CI might quietly drift too.

The lockfile closes that gap. It records the exact resolved version for every package in the entire graph, not just what you declared, but what your dependencies declared, and what their dependencies declared, all the way down. It also records a cryptographic hash of every tarball so the content on disk can be verified against what was resolved at lock time.

Once you commit the lockfile, everyone, your laptop, your colleague's laptop, GitHub Actions, AWS CodeBuild, installs the identical graph. The recipe can still say "medium onion." The lockfile guarantees the onion.

What's actually happening.

Resolution vs. installation.

When you run for the first time (or when no lockfile exists), pnpm does two distinct phases:
Resolution, pnpm reads your package.json manifests, fetches metadata from the registry for every package (and every package those packages depend on), and picks the single best version satisfying all the ranges simultaneously. The result is a complete, flattened version map: every package at a single pinned version.
Installation, pnpm fetches the tarballs that match the resolved versions, verifies their integrity, stores them in the content addressable store, and builds the symlinked node modules tree described in L04.

is written at the end of the resolution phase. It is the full output of step 1, serialized to disk so that step 1 never needs to run again, unless you ask for it.

What the lockfile records.

Open any and you will find several major sections:

lockfileVersion, A format version number pnpm uses to detect when the file was written by an incompatible version of pnpm. If the version is wrong, pnpm will refuse to use the file rather than silently misread it.

settings, Resolution affecting configuration baked into the lockfile at the moment it was created. This currently includes autoInstallPeers and excludeLinksFromLockfile. If these settings change, pnpm knows the lockfile may no longer reflect what the current configuration would resolve.

importers, One entry per package in your workspace (just one entry for a single package repo). Each importer lists the specifiers from package.json (the ranges like ) alongside the resolved versions that were pinned. This is the bridge between intent and reality.

packages, The heart of the file. Every unique in the entire resolved graph gets an entry. For each one you see:
resolution, the exact registry URL and, critically, the integrity field: a sha512 hash of the tarball. This is what lets pnpm verify the file you download is exactly the file that was resolved at lock time.
dependencies and optionalDependencies, the pinned versions of this package's own dependencies, resolving its ranges into exact versions. This is why the lockfile encodes the whole graph rather than just top level pins.
engines if declared, os, cpu, libc, anything that affects whether the package is installable on a given platform., marks packages that only appear in the dev dependency tree, useful for production pruning., signals that the package registers an executable.

Here is a representative excerpt (field names are real; values are illustrative, verify exact format against current pnpm docs):

Notice: accepts is a transitive dependency of express, you did not declare it in your package.json, but it has its own entry in the lockfile because the lockfile encodes the entire resolved graph. This is what makes reproducibility complete rather than shallow.: the CI guarantee.

When you run, pnpm skips the resolution phase entirely. It reads the lockfile as gospel and installs exactly what it says. If the lockfile is absent, or if package.json has changes that would require a different resolution, pnpm exits with a non zero error rather than silently updating the lockfile.

This flag converts from "give me a good install, possibly updating the lockfile" into "reproduce the exact graph on record or fail loudly." It is the difference between a build system that drifts and one that has a hard guarantee.

The practical effect: if a developer forgets to commit an updated lockfile after bumping a dependency in package.json, CI fails immediately and visibly. The problem surfaces in the PR, not three weeks later when someone bisects a production regression.

is the correct mode for any environment that is not actively developing the dependency graph: CI, staging builds, Docker images, deploy pipelines.

Integrity verification and the store.

When pnpm fetches a package into the content addressable store, it verifies the downloaded tarball's sha512 against the integrity field in the lockfile. If they do not match, perhaps because the registry served a different file, or the file was tampered with in transit, pnpm refuses to install and reports the mismatch.

Once a file is in the store, pnpm does not re download it on subsequent installs. It hard links the file directly into node modules from the store (as you learned in L03). But the integrity guarantee still applies: the store entry was validated when it was first written. If you ever see pnpm re validating a store entry you expected to be cached, it has detected a discrepancy and is being appropriately paranoid.

This two layer guarantee, lockfile records the expected hash, install verifies against it, means that a in CI is not just reproducing the same version numbers but proving you have the same bytes.

How updates the lockfile.

When you run without (normal developer workflow), pnpm re runs the resolution phase whenever it detects that the lockfile may be stale. Specifically, it re resolves if:
package.json has added, removed, or changed a dependency specifier.
The lockfile is missing.
The lockfile's lockfileVersion or settings do not match the current pnpm configuration.

Re resolution does not necessarily change everything. pnpm will try to keep existing pins intact and only update the parts of the graph that the change requires. If you bump express from to, pnpm re resolves the express subtree. Packages that express shares with other packages at versions that still satisfy their ranges are left alone.

The same command, takes a very different path depending on the flag and whether the lockfile is still valid.

This conservative re resolution is important to understand when reading lockfile diffs: a seemingly small change to package.json can cascade into many lockfile changes if shared transitive dependencies get pulled to new versions.

The workflow (copy this).

Part A: Configure CI with.

Step 1. Locate or create your CI workflow file. For GitHub Actions it is usually.

Step 2. Ensure pnpm is set up before the install step. The canonical pattern uses the official action followed by the Node.js setup action (which can configure a pnpm cache automatically). Check the current README for both actions for exact versions, do not hardcode versions from this lesson.

Step 3. Commit this workflow. Push a branch. Verify CI passes.

Step 4. As a sanity test: manually edit package.json to add a new package, do NOT run, push the branch. CI should fail with an error indicating the lockfile is out of date. Confirm it does, then revert.

Part B: Bump a dependency and read the diff.

Step 5. Choose a package to bump. For a clean experiment, pick a direct dependency with a few transitive deps, something like axios, zod, or express. Note its current pinned version in before you start.

Step 6. Update the version range in package.json. For example, change to (or whatever the next minor is, use an actual published version).

Step 7. Run. pnpm resolves the new range and rewrites the lockfile.

Step 8. Run:

Step 9. Read the diff carefully. You are looking for:
The changed entry in importers, the line under your package should now point to the new pinned version.
The old packages entry for the previous version, which is now removed.
The new packages entry for the new version, with a different integrity hash.
Any changed transitive dependency entries, if the new version of express brought in a newer version of, for example, you will see the old entry disappear and a new one appear.
Any unchanged transitive entries, packages shared with other parts of the tree that stayed at the same version.

Step 10. Write a one paragraph explanation of the diff in plain English before committing it, as if you were writing a PR description. This is the code review skill the lesson is building toward.

Produce the artifact.

Here is a template for the PR description you should be able to write after reading any lockfile diff. Fill in the bracketed sections from your actual diff output.

PR description template, lockfile change explanation
Dependency bump: from to
Why the lockfile changed:
The importers section now pins at. The old entry is removed and replaced with, which carries a different integrity hash because the tarball content changed.
Transitive ripple. These changed because declares tighter/looser ranges on its own deps than the old version did. Packages not listed here were shared with other parts of the tree and remain at their previous pinned versions.
Verification:
Ran locally after the bump confirmed clean. CI will re verify integrity hashes against the registry.

Below is a concrete diff excerpt with annotations so you know what you are looking at (values are illustrative, your actual diff will vary):

The importer's pinned version moved. This is the top level signal.

The old package entry is deleted and the new one appears. Note the integrity hash changed, a different tarball. Note that also ticked up one patch.

A transitive change. You did not declare in your package.json, but the lockfile records it fully, so the diff shows it.

When you see a diff like this in code review, you are not looking at a mess, you are looking at a precise and auditable record of exactly what changed in the resolved graph. That is the lockfile doing its job.

Pitfalls.
Not committing the lockfile.

Mistake: Adding to or simply forgetting to stage it.

Consequence: Every clone and every CI run re resolves from scratch. Installs drift silently over time as registry versions change. You lose all reproducibility guarantees.

Fix: Commit. It belongs in source control. Always. The only exception is a package you are publishing to npm (a library), where you typically omit the lockfile so consumers resolve against their own graph, but that is a nuanced and separate topic addressed in L10.
Using during development, in CI, or vice versa.

Mistake: Running (without ) in CI, or running locally and being confused when it fails after you edit package.json.

Consequence: CI drifts (wrong mode for CI) or you can never add a dependency without a confusing error (wrong mode for development).

Fix: The rule is simple. In CI: always. Locally when developing: plain (or ). These are different modes for different purposes.
Ignoring lockfile conflicts during merges.

Mistake: When two branches both modify package.json and the lockfile, a merge conflict appears in. A developer accepts one side's lockfile wholesale or uses a generic merge strategy.

Consequence: The lockfile may no longer reflect either branch's resolved graph. You have a lockfile that was never generated by pnpm itself.

Fix: Do not hand resolve lockfile conflicts. Instead, after resolving conflicts in package.json, delete and run to regenerate a fresh, correct lockfile. Commit the result. Some teams configure a merge driver for lockfile conflicts, check current pnpm docs for guidance on that approach.
Treating a lockfile bump as trivial without reading the transitive changes.

Mistake: Seeing a PR that says "bump axios to latest" and approving without looking at what else changed in the lockfile.

Consequence: A transitive dependency silently upgraded to a version with a breaking change or a known vulnerability. The nominal change looks safe; the actual change was not.

Fix: Make it a code review habit to scroll through the full lockfile diff when a package is bumped. Pay particular attention to transitive packages you did not expect to move. If you see unexpected changes, especially major version bumps in transitive packages, ask why before approving. The lockfile diff is the complete truth about what will be installed.
Running in a CI step that is supposed to be read only.

Mistake: A test or lint CI job runs and the lockfile happens to be slightly stale. pnpm updates it silently. The job succeeds, but now CI installed something different from what the lockfile said.

Consequence: Your "green" CI run was not reproducible. If the newly resolved version has a bug, you may not find out until another run also hits it.

Fix: everywhere in CI. If it fails, the fix is: update the lockfile locally, commit it, push. Do not loosen CI to hide the symptom.
Confusing with.

Mistake: Looking for a command analogous to and assuming it does not exist.

Clarification: is pnpm's equivalent of. There is no separate subcommand (verify this against current pnpm docs, as the CLI evolves). is the flag that locks the behavior. Some pnpm versions also support a environment variable that enables frozen mode automatically, check current docs rather than relying on this behavior.
Not understanding what lockfileVersion means when it changes.

Mistake: Seeing a diff where only lockfileVersion changed and assuming it is trivial.

Consequence: If a team member on a different pnpm major version regenerates the lockfile, the format may be incompatible. Older pnpm versions that cannot parse the new format will error. The team must align on the same pnpm major version.

Fix: Pin the pnpm version used across your team. The engines.pnpm field in package.json, or a packageManager field (which pnpm respects), lets you declare the expected pnpm version. in CI should pin to the same version.

Terms used.

lockfile, The file pnpm writes after resolving a full dependency graph. Records pinned versions, integrity hashes, and the full transitive graph. Committing it guarantees reproducible installs.

resolution phase, The step during where version ranges are evaluated against registry metadata and exact versions are selected for every package in the graph.

installation phase, The step after resolution where tarballs are fetched (or hard linked from the store), integrity verified, and placed into node modules., A flag that skips re resolution entirely and installs exactly what the lockfile says. Errors if the lockfile is absent or stale. The correct mode for CI.

integrity hash, A sha512 cryptographic hash of a package tarball. Stored in the lockfile; verified at install time. Proves that the bytes you install are the bytes that were resolved.

importers, The section of that maps each workspace package's declared specifiers to their pinned resolved versions.

packages, The section of listing every resolved package in the graph with its resolution URL, integrity hash, and own pinned dependencies.

lockfileVersion, A format version number in that pnpm uses to detect incompatible lockfile formats produced by different pnpm major versions.

transitive dependency, A package that is not declared in your package.json but is required by something that is, or by something that something requires. The lockfile records these fully.

reproducible install, An install where, given the same lockfile and the same store, every machine produces an identical node modules with identical bytes. is the mechanism that enforces this.

content addressable store, The shared, disk efficient cache described in L03. When is used, pnpm pulls from the store (or fetches and verifies against registry) and hard links into node modules.

specifier, The version range string as written in package.json (e.g. ). Distinguished from the resolved version (e.g. ) that the lockfile records.

Going deeper.

Read the pnpm lockfile format documentation to understand every field, the format is intentionally human readable and well documented. When a field is unfamiliar in a diff, look it up rather than guessing.

Explore, a command that downloads all packages into the store from a lockfile without writing node modules. Useful for pre populating a Docker build cache layer before copying application code, so that dependency installation can be cached separately from source changes.

Learn about, introduced in recent pnpm versions, this command re runs resolution with a goal of deduplicating transitive packages that could be satisfied at a single shared version. Running it after many incremental bumps can clean up unnecessary version proliferation in the lockfile.

Understand, the interactive update workflow lets you view outdated packages and select which to bump, making it easy to do intentional, auditable updates rather than large batch upgrades.

Workspace lockfiles, In a monorepo, a single at the root covers all workspace packages. The importers section grows one entry per workspace member. L07 covers this in full; understanding what you learned here about importers will make the workspace lockfile immediately legible.

Bridge to L06: You have now seen that pnpm's strictness around reproducibility extends to peer dependencies, a class of packages that the lockfile records differently because they are declared by packages as "required to exist in the consumer's tree" rather than installed directly. L06 shows you how pnpm surfaces peer dependency mismatches more explicitly than other managers, how to read and fix them, and how configuration tuning changes what the resolution phase does before it writes the lockfile you just learned to read.


Part 10. Config And Peer Dependencies.

Configuration and Peer Dependency Handling.
Surface what other managers hide: pnpm makes peer mismatches loud and build scripts explicit, learn to read both signals and respond precisely.

Tier: Intermediate Lesson handle: Resolve a real peer dependency warning in a project with a plugin ecosystem (e.g. a bundler plus its plugins), and approve a dependency's build script explicitly rather than disabling the safeguard.

Intuition.

Think of a recording studio. The studio itself is the host: it has a mixing console, microphones, and a specific audio protocol. Plugins, reverb units, compressors, EQ modules, only work if they speak the same protocol as the console. A guitar pedal designed for a 1/4" jack will not plug into a balanced XLR socket, no matter how good the pedal is.

Peer dependencies are that protocol requirement. A plugin says "I work alongside a host; make sure the host is version X." The plugin doesn't bundle the host, it expects to find it already present in the project. npm and Yarn historically stayed silent when the host was missing or the wrong version, leaving you to discover the mismatch at runtime. pnpm turns the volume up: it warns loudly, and in some configurations it refuses to proceed until you resolve the situation.

The second metaphor is a contractor badge system. When a construction crew shows up on site they have to clear security before running power tools. pnpm treats dependency lifecycle scripts (the postinstall hooks that run compiled native addons, generate binaries, or download external resources) the same way: a package does not get to run arbitrary code on your machine just because you installed it. You have to issue the badge explicitly.

Keeping both of these mental pictures in mind, the protocol matching studio and the badged contractor, covers almost everything in this lesson.

What's actually happening.

Configuration layers.

pnpm reads its configuration from several places, merged in priority order (highest to lowest):
CLI flags passed directly to the command
Project at the workspace root (or the current package root in a single package repo)
Workspace if you are inside a monorepo (often the same file as the project root)
User in your home directory
Global at the location reported by
Built in pnpm defaults

The file uses the same format that npm has always used, but pnpm extends it with its own keys. Some keys are also settable under the field in package.json, which is the canonical place for workspace level settings that should be committed and version controlled alongside the code.

A typical project level might look like:

The field in package.json carries settings that are more structural:

Understanding which knob lives where matters. CLI flags are for experimentation. is for team wide install behavior. is for dependency graph rules that affect resolution itself.

How pnpm resolves peer dependencies.

npm (in flat mode) handles peers by hoisting everything into one shared node modules and hoping the peer requirement happens to be satisfied by whatever is already there. The resolution is implicit and fragile.

pnpm uses a fundamentally different strategy: peer dependency aware instancing. When a package has a peer dependency, pnpm may create multiple distinct instances of that package in the virtual store, one per unique combination of peer dependency versions that different consumers require.

Consider this scenario:
Your project has and.
has a peer dependency on webpack.
Another plugin, also has a peer dependency on webpack.

Both plugins end up sharing the same instance. But suppose you have a legacy plugin that only works with, you might install both versions and pnpm will create two separate entries in the virtual store for that legacy plugin, each wired to a different webpack. npm, with its flat layout, cannot do this at all.

You can observe the instancing directly in. The directory names encode the peer context:

The suffix after the is the resolved peer context. Two consumers of the same package, each needing a different peer, get different physical directories, but both are still hard linked from the shared content addressable store, so disk is not wasted.

Reading peer warnings.

When you run in a project with unresolved peers you will see output roughly like:

Each warning gives you:
The package that has the peer requirement
The peer it requires
What was actually found

The first example is benign: satisfies, pnpm is being overly conservative because the plugin's declared range is broad and the found version is valid. The second is real trouble: the plugin requires React 17 or 18 and you have React 16.

The warning is information, not noise. Read it before dismissing it.

auto install peers.

When is set (it became the default in recent pnpm versions, check the current docs), pnpm will automatically add missing peer dependencies as regular dependencies if they are not already present anywhere in the graph. This is convenient for simple cases but can surprise you: a package suddenly appears in your node modules and your lockfile that you never declared.

The safer discipline for a team project is to leave, read the warnings, and explicitly install the peers you actually need. That way the dependency graph reflects intent rather than automatic inference.

Optional peers.

A package can mark a peer as optional by using peerDependenciesMeta in its package.json:

pnpm understands this metadata. If a peer is optional and absent, pnpm stays silent. You only need to worry about non optional peers.

The build script approval model.

pnpm gates lifecycle scripts, preinstall, install, postinstall, prepare, that run in packages you install as dependencies. The concern is supply chain security: a malicious or compromised transitive dependency could run arbitrary code at install time.

The gating works through an approved list. pnpm checks whether a package is allowed to execute scripts. If it is not on the list, pnpm silently skips its lifecycle scripts and prints a notice:

The approved list lives in package.json under:

Only the packages named in this array are allowed to run build scripts. Everything else is blocked.

Alternatively, is a blocklist, allow all scripts except the listed packages. Use the allowlist approach (onlyBuiltDependencies) for better security posture; it is explicit and auditable.

The interactive approval command:

This presents a prompt listing packages that want to run scripts, lets you approve or deny each one, and writes the results to your package.json automatically. Use this rather than editing the JSON by hand.

Hoist patterns.

By default pnpm does not hoist packages into the root node modules. All packages live under with symlinks exposing only what your own package.json declares. This strictness is the whole point of L04.

But some tools, particularly older CLI tools, certain IDE integrations, or tools that resolve modules by crawling upward through node modules directories, assume a flat layout. For those cases you can hoist specific packages:

The bracket syntax appends to an array, so multiple lines accumulate. Packages matching these glob patterns are additionally placed in the root node modules, where flat assumption tools can find them.

is the nuclear option: it hoists everything, replicating npm's flat layout entirely. This defeats the strictness benefit of pnpm and should only be used as a temporary escape hatch while diagnosing a complex compatibility issue, never as a permanent setting.

peerDependencyRules: surgical overrides.

Instead of suppressing all peer warnings or auto installing everything, you can write precise rules in package.json:
ignoreMissing: suppress warnings for peers that match these glob patterns when they are absent.
allowedVersions: tell pnpm that a specific installed version satisfies peer ranges even if semver says otherwise (useful when a package's peer range hasn't been updated yet but the API is compatible).
ignore: suppress all peer warnings for the named packages, regardless of whether they're missing or mismatched.

These rules are a scalpel. Use them when you have confirmed compatibility manually and want to stop pnpm from warning about something you have consciously decided to accept.

packageExtensions: patching third party metadata.

Some packages have incorrect or incomplete peerDependencies in their published package.json. Rather than forking the package or waiting for a new release, pnpm lets you extend its metadata in place:

The key is. The value is merged into that package's package.json metadata at resolution time. You can add peerDependencies, dependencies, and optionalDependencies. You cannot remove existing fields, only add.

The workflow (copy this).

This is the procedure for a real project: you have added a bundler plugin and now pnpm is warning about peers and blocking a build script. Work through it step by step.

Step 1, Read the baseline.

Read all output. Do not scroll past warnings. Copy the peer warning block into a scratch file so you can refer to it while you work.

Step 2, Categorize each warning.

For each warning decide:
Real mismatch / genuine breakage risk becomes you need to either upgrade the host package, downgrade the plugin, or write an allowedVersions rule after confirming compatibility.
False positive / range not updated becomes write an allowedVersions or ignoreMissing rule with a comment explaining why.
Missing peer you actually need becomes install it explicitly.

Do not suppress warnings you have not read.

Step 3, Install a missing peer explicitly.

If the warning says a peer is missing:

Re run and confirm the warning is gone. If it reappears, the plugin may require a different major version than what you installed, investigate the plugin's changelog.

Step 4, Handle a version mismatch with allowedVersions.

Suppose declares but you are on webpack 5, and you have verified the plugin actually works:

Add a comment in the file or in a README noting the verification date and the plugin version you tested against. These rules can go stale.

Step 5, Approve a build script.

After install, check whether pnpm printed a "Ignored build scripts" notice. If it did:

You will see an interactive list. For each package:
Read the package name and think about what it does. esbuild builds a native binary at install time; that is expected and safe. An unfamiliar package you didn't intentionally install should be investigated before approval.
Approve or deny.

After the command, inspect the change to package.json:

Commit this change. The approved list is part of your project's security posture and should live in version control, reviewed like any other code.

Step 6, Verify the install behaves correctly.

If this succeeds cleanly with no warnings (or only warnings you have explicitly accepted), the project is in a reproducible, peer correct state.

Step 7, Run your build and tests.

A clean install that produces a broken build means the peer mismatch was real and your allowedVersions rule was wrong. Revert it and address the actual version incompatibility.

Produce the artifact.

Below is a complete, annotated and the section of a package.json for a Vite project that uses, eslint, and esbuild (which needs a build script). Fill in the blanks marked, then run and.

package.json (relevant section)

Checklist before you declare this done:
completes with zero peer warnings (or only warnings you have documented)
has been run; onlyBuiltDependencies reflects the result
succeeds
starts a working dev server
The and the section of package.json are both committed

Pitfalls.

Pitfall 1: Using as a permanent fix.

Symptom: A tool complains it can't find a module. You add to and the error goes away. You ship it.

What went wrong: You have opted the whole project out of pnpm's strict layout. Phantom dependencies are now possible again. Future additions to node modules may silently start using packages they didn't declare.

Fix: Use to hoist only the specific packages that need it. Then investigate whether the tool has a configuration option to specify where it should find its dependencies (many modern tools do).

Pitfall 2: Suppressing peer warnings without reading them.

Symptom: You add to peerDependencyRules because the warnings are noisy. Three months later a plugin silently breaks because you are on the wrong React version.

What went wrong: You turned off the signal rather than resolving the underlying mismatch.

Fix: Read each warning once. Categorize it. Either fix it properly or write a narrow, documented rule that makes your intent explicit. Never use a blanket ignore on a core package like React or webpack.

Pitfall 3: Not committing onlyBuiltDependencies.

Symptom: runs fine locally. On CI, the build script for esbuild is silently skipped, and the native binary isn't built, causing a runtime error.

What went wrong: onlyBuiltDependencies was written to your local package.json but not committed.

Fix: After, always run and commit the result. The approval list is a team decision that belongs in source control.

Pitfall 4: Approving unknown packages in pnpm approve builds.

Symptom: During you see a package you don't recognize asking to run a build script. You approve it to get the install to succeed.

What went wrong: You may have approved a malicious or compromised transitive dependency. Build scripts can exfiltrate credentials, install backdoors, or tamper with files.

Fix: Before approving any package you didn't intentionally install, run to trace why it is in your graph. Research the package. If you cannot determine what its build script does, do not approve it, deny it and investigate whether removing the dependency that pulled it in is possible.

Pitfall 5: Using allowedVersions to paper over real incompatibilities.

Symptom: A plugin's peer range says and you're on webpack 5. You add an allowedVersions rule and the warning disappears. But the plugin crashes at runtime because it calls an API that was removed in webpack 5.

What went wrong: allowedVersions tells pnpm to stop warning; it does not fix the actual incompatibility. You must verify the plugin actually works before writing the rule.

Fix: Always test the build and the runtime behavior before committing an allowedVersions rule. If the plugin is broken, find a version that supports webpack 5 or choose an alternative.

Pitfall 6: Confusing pnpm config keys with npm config keys.

Symptom: You add to (an npm setting that disables peer checking) expecting pnpm to honor it. pnpm ignores it silently, and your install still warns.

What went wrong: pnpm does not implement all npm config keys. Some npm specific keys are silently no ops in pnpm.

Fix: Consult pnpm's own configuration documentation for the canonical list of supported keys. The pnpm analogue for relaxing peer enforcement is and peerDependencyRules, not npm specific flags.

Pitfall 7: Setting auto install peers=true in a monorepo.

Symptom: In a monorepo with shared internal packages, causes pnpm to install peers at the wrong level, into a leaf package rather than the root, creating duplicate installations and version drift.

What went wrong: Automatic peer resolution in a monorepo context has complex interactions with workspace hoisting logic. The implicit behavior can differ from what you intend.

Fix: In monorepos, set and manage all peer relationships explicitly. Define shared peers at the workspace root. This is the approach covered in L07.

Terms used.

The configuration file read by both npm and pnpm. Key value pairs, one per line. In pnpm, this is the primary file for install time behavior settings like store location, concurrency, hoisting patterns, and peer handling.

pnpm field (package.json)
A dedicated namespace in package.json where pnpm specific settings that affect dependency resolution, peer rules, package extensions, build approvals, are declared. These settings are committed with the project.

peer dependency
A dependency that a package requires to be present in the consuming project's own node modules, rather than bundling it internally. Plugins that extend a host (like webpack loaders, ESLint plugins, or Babel presets) use peer dependencies to express "I work alongside X, not instead of it."

peer dependency aware instancing
pnpm's strategy of creating distinct virtual store entries for a package when different consumers require it alongside different peer versions. Encoded in the virtual store directory name as a suffix (e.g., ). Allows multiple peer contexts to coexist.

A pnpm config setting that, when true, automatically adds missing peer dependencies as regular dependencies during install. Convenient but reduces explicitness.

optional peer
A peer dependency annotated with in peerDependenciesMeta. pnpm suppresses warnings if an optional peer is absent.

build script / lifecycle script
Shell commands declared in a package's package.json under scripts.preinstall, scripts.install, scripts.postinstall, or scripts.prepare. Run automatically by the package manager after the package is placed in node modules. Used to compile native addons, generate platform specific binaries, or perform post download setup.

onlyBuiltDependencies
A pnpm allowlist (in ) of packages permitted to run build scripts. All other packages' build scripts are silently skipped.

neverBuiltDependencies
A pnpm blocklist of packages whose build scripts are always skipped. The inverse of onlyBuiltDependencies. Less secure as a posture because it requires enumerating the bad rather than the good.

An interactive CLI command that presents packages wanting to run build scripts, lets you approve or deny each, and writes the result to onlyBuiltDependencies.

peerDependencyRules
A object containing ignoreMissing, allowedVersions, and ignore arrays that let you surgically suppress or override peer warnings without affecting resolution.

allowedVersions
A field inside peerDependencyRules that tells pnpm "treat the installed version of X as satisfying any peer range requiring X," overriding strict semver checking.

packageExtensions
A object that merges additional metadata (extra peer dependencies, dependencies) into third party packages at resolution time, without forking the package.

An setting that, when true, replicates npm's flat hoisting behavior. Disables pnpm's strict layout. Should only be a temporary diagnostic measure.

An array setting specifying glob patterns for packages that should be additionally hoisted to the root node modules, even in strict mode. A precision tool for IDE integrations and legacy CLI tools.

A CLI command that traces why a given package is installed, showing the dependency chain(s) that pulled it in. Essential for investigating unexpected packages before approving their build scripts.

Going deeper.

You now understand how to configure pnpm's behavior precisely and how to respond to the two signals, peer warnings and build script gating, that pnpm makes visible where other managers stay silent. A few threads worth pulling on:

Deepen peer understanding: The webpack ecosystem is a good laboratory because it has many plugins with explicit peer ranges. Clone a real webpack project, intentionally install mismatched versions, and practice reading and resolving the warnings until the output becomes routine.

Study the security angle: The build script approval model is a partial mitigation for supply chain attacks. Read about the broader category, postinstall script abuse, dependency confusion attacks, to understand what the gating does and does not protect against. pnpm's model is stronger than npm's default but not a complete solution.

Explore packageExtensions in practice: Browse the pnpm issue tracker or community forums for real examples of packages that have incorrect peer metadata and required a packageExtensions fix. Understanding the pattern of which packages need patching tells you a lot about how peer metadata gets wrong in the ecosystem.

Next rung, L07: Workspaces: Everything you learned here about peer handling and configuration becomes critical at scale. In a monorepo, the root block governs resolution for every member package. Peer mismatches that are annoying in a single package can cascade across dozens of workspace members. L07 builds the monorepo structure where all of this comes into play.


Part 11. Workspaces And Monorepos.

Workspaces: Building a Monorepo.
One repo, many packages: pnpm workspaces wire multiple packages together with live local links, a shared store, and a single lockfile, without the overhead of publishing or manually symlinking anything.

Tier: Advanced Lesson handle: Create a workspace with at least two packages where one depends on the other via, then run a build recursively across both and confirm the local link (not a registry download) is used.

Intuition.

Picture a large software company with five teams, each owning a library. Without coordination, every team publishes their library to npm, bumps versions by hand, waits for CI to publish, then tells the downstream team to update their package.json. It is slow, error prone, and means you cannot test a cross cutting change in a single step.

A monorepo collapses that cycle. All five packages live in one repository. When depends on, it does not go to the registry, it links directly to the source on disk. You edit utils, and ui sees the change immediately. You run one command at the root and build everything in the right order.

The analogy that sticks: a monorepo is like a city instead of a collection of isolated houses. Each house (package) has its own address and purpose, but they share infrastructure, the same water mains (the content addressable store), the same road grid (the lockfile), and a zoning map that tells the city where every house is (the workspace manifest). When two residents want to share something, they walk next door, they do not order it from a warehouse on the other side of the country.

pnpm's implementation of this idea is clean and opinionated:
A single at the root declares which directories are packages.
Each package has its own package.json with its own name, version, and dependencies.
Internal dependencies use the protocol instead of a version range, which tells pnpm "find this by name inside the workspace, do not download it."
All external packages still flow through the same content addressable store and hard link system you learned in L03.
One lockfile  at the root governs the entire graph.

What's actually happening.

The workspace manifest.

When pnpm finds a at the root of a project, it enters workspace mode. The file contains a packages key whose value is a list of glob patterns. Every directory matching those patterns is a workspace member (also called a workspace package).

pnpm reads every matching directory, finds its package.json, and builds an in memory map from package name to disk path. This map is consulted every time a dependency is resolved.

The workspace: protocol.

When a package in the workspace declares a dependency on another workspace member, it uses the protocol:

The prefix tells pnpm's resolver to skip the registry entirely and look in its internal name to path map. The part after the colon (, or an exact version) controls what gets written into the lockfile and into node modules during publishing, more on that shortly.

At install time, pnpm creates a symlink from the consuming package's into the actual source directory of the utils package. This is a live link: if you change a source file in utils, the change is visible immediately to anything importing from, no rebuild or reinstall needed (though if you have a compile step, you still need to run it).

How node modules looks in a workspace.

Each workspace member has its own node modules containing symlinks to the packages it declared. External packages still go through the virtual store at the root  and are hard linked from the global content addressable store. Internal packages get a symlink that points straight to the source directory.

Notice that lodash is stored once in the virtual store but hard linked into every package that needs it. No duplication. The workspace protocol replaces the "download from registry" step for internal packages with a symlink to the real directory.

The shared lockfile.

A workspace has exactly one at the root. It records every external dependency across every member, deduplicated. If and both need, the lockfile contains one entry for the resolved version and pnpm stores one physical copy in the global store. This is the same deduplication story from L03 and L05, now working across package boundaries automatically.

The workspace root.

The root of the monorepo has its own package.json. It typically does two things:
Declares tooling that belongs to the whole repo (TypeScript, ESLint, Prettier, testing frameworks, build tools).
Acts as a coordination point for scripts that run across the entire workspace.

The root package.json usually does not publish to npm. It is often marked to prevent accidental publishing.

What means at publish time.

When you publish a package that declares as a dependency, pnpm rewrites the specifier. It replaces with the actual current version of that package as recorded in its package.json. So if is at version, the published tarball for will contain (or if you used ). This means the workspace: protocol is purely a local development convenience, the published artifact is valid for any consumer.

The live link only exists in your source tree; consumers who install from the registry get an ordinary pinned version.

The workflow (copy this).
Create the root directory and initialize it.

Edit the generated package.json to mark it private:
Create the workspace manifest.
Scaffold the member packages.

packages/utils/package.json

packages/utils/src/index.js

packages/app/package.json

packages/app/src/index.js
Install from the root.

Always run from the workspace root, not from inside individual packages. pnpm will walk every member, resolve all dependencies together, and write one lockfile.

You will see output covering all packages. The lockfile is written at the root.
Verify the link is local, not a registry download.

You should see a symlink pointing to (or an equivalent relative path). This is the live link, not a downloaded tarball.

On Windows, pnpm uses junctions instead of symlinks in some configurations. Either way, the path will point back into the workspace source tree, not into the virtual store.
Run a script in a single package.

The flag (covered deeply in L08) scopes a command to one or more members. This is the escape hatch when you do not want to touch everything.
Run scripts across the entire workspace recursively.

The flag (shorthand for ) runs the named script in every workspace member that defines it. You will see utils build, then app build. The order here is arbitrary unless you add with ordering, that is L08's topic.
Run a script at the root level.

Scripts in the root package.json run normally with. They do not propagate to members unless you use.
Add an external dependency to a specific package.

This installs lodash only into. The lockfile at the root is updated. The actual file lives once in the global store, hard linked.
Add a shared dev tool at the root.

The flag (short for ) installs into the root package.json. Without, pnpm will refuse to install at the root when workspace mode is active, this is a safety guard so you do not accidentally pollute all members.

Produce the artifact.

By the end of this lesson you should have a working directory that looks like this:

The key verifications:
shows a symlink into the source tree.
runs successfully and prints.
The lockfile at the root contains entries for both members.
There is no separate lockfile inside or.

Proving the live link.

Edit to change the greeting:

Now run directly (or ). The new text appears immediately, no reinstall required. That is the live link working. If you had downloaded this from npm, you would need to bump the version, publish, and reinstall.

Pitfalls.

Running inside a member package.

Mistake:

What happens: pnpm detects that a workspace root exists above you and will either operate in the context of the whole workspace or warn you, depending on the version and configuration. Either way, the intent is ambiguous and results are surprising, you may get a nested lockfile or a partial install.

Fix: Always run from the workspace root. Period. Use to scope subsequent commands, not cd.

Forgetting and using a bare version range instead.

Mistake:

What happens: pnpm hits the registry. If is not published (which it often is not during development), the install fails. If it is published but stale, you get the old code instead of your local source. No live link is created.

Fix: Use for any dependency on a package that lives inside the same workspace. Use a version range only when you intentionally want a registry download (unusual inside a monorepo).

Installing at the root without.

Mistake: at the workspace root

What happens: pnpm refuses with an error telling you to use. This guard exists because adding to the root is an intentional, somewhat unusual action, it signals "this tool is for everyone."

Fix:

Forgetting on the root package.json.

Mistake: Root package.json has no.

What happens: or will attempt to publish the root as an npm package. This is almost never what you want. The root is a coordination shim, not a distributable artifact.

Fix: Add to the root package.json. pnpm (and npm) will then refuse to publish it.

Expecting to respect dependency order.

Mistake: Running and assuming utils always builds before app.

What happens: alone does not guarantee build ordering. If app's build depends on compiled output from utils, it may run in parallel or in an unexpected order and fail.

Fix: Use with dependency graph awareness (L08 covers and syntax) or configure pnpm with a flag. For now, understand that is a broad broadcast, not an ordered pipeline.

Hardcoding relative paths instead of using the package name.

Mistake:

What happens: It works today, but it bypasses the node modules resolution entirely. The protocol and the symlink become irrelevant. You also break any consumer that tries to use after publishing, because the relative path will not exist in their environment.

Fix: Always import by package name, not by relative path across package boundaries. Each package's package.json main (or exports) field controls what that name resolves to.

Not declaring internal packages in correctly.

Mistake: A package lives at but the workspace manifest only has.

What happens: pnpm does not recognize as a workspace member. references to it fail with "workspace package not found."

Fix: Make sure the glob in matches the actual directory. Use or as needed. You can list multiple glob patterns, there is no limit.

Using in a package you intend to publish without checking the rewrite behavior.

Mistake: You publish and assume is left as is in the tarball.

What happens: pnpm rewrites to the resolved version before publishing. This is correct behavior, but if your has never been published to npm, consumers will get a package that declares a dependency on which does not exist on the registry. Install fails for them.

Fix: If you publish any member of the workspace, all packages it depends on via must also be published (to the same registry). This is fine for public monorepos, it is what tools like Changesets and are designed for. The pitfall is only if you accidentally publish one package while its internal dep is still private.

Terms used.

Workspace, A pnpm project that contains multiple packages managed together. Activated by the presence of at the root.

Workspace member / workspace package, Any directory matched by the globs in that contains a package.json. Each member is an independent npm package with its own name and version.

Workspace root, The top level directory containing and the root package.json. Acts as the coordination point for tooling and shared scripts., The manifest file that tells pnpm which directories are workspace members. Contains a packages key with a list of glob patterns.

protocol, A special dependency specifier prefix (e.g., ) that instructs pnpm to resolve the dependency from inside the workspace rather than from the registry. Creates a live symlink at install time., The most common form of the workspace protocol. Means "use whatever version of this package exists locally." At publish time, pnpm rewrites it to the exact current version., An alternative form that at publish time rewrites to a caret range (e.g., ). Gives consumers more version flexibility when they install the published package.

Live link, The symlink (or junction on Windows) that pnpm creates from a consumer's node modules into the actual source directory of a workspace member. Changes to source are reflected immediately without reinstalling.

/, The pnpm flag that broadcasts a script command to every workspace member that defines it. Does not guarantee ordering (see L08).

/, The flag required when adding a dependency to the root package.json from inside workspace mode. Prevents accidental root installs., The flag used to scope a pnpm command to a subset of workspace members, by name, glob, or dependency relationship. Covered deeply in L08.

Shared lockfile, The single at the workspace root that governs the entire dependency graph across all members. No member has its own lockfile.

Virtual store, The directory at the workspace root (and potentially within members) that holds hard linked copies of external packages, shared across the entire workspace., A package.json field that prevents  from accidentally publishing a package. Should always be set on the workspace root.

Going deeper.

Understand what you just built.

The workspace protocol and live links are pnpm's answer to the oldest monorepo problem: how do you iterate on two packages at once without a publish reinstall loop? The answer is symlinks at install time, maintained by a resolver that understands internal vs external dependencies. Every subsequent lesson builds on this foundation.

The gap this lesson leaves open.

You can run, but you cannot yet control the order in which packages build. If app depends on compiled output from utils, a TypeScript declaration file, a bundled artifact, anything that requires an explicit build step before it can be consumed, running both in parallel or in the wrong order will fail. L08 covers exactly this: with dependency graph aware ordering, topological sort, and how to build only the slice of the monorepo that was affected by a change. That lesson is where graduates into a real CI strategy.

Other things worth reading.
The pnpm documentation's workspace guide covers edge cases around nohoist, workspace link behavior, and how to configure member level files that override the root.
The changesets tool (by Atlassian) is the most common companion for managing versioning and changelogs in a pnpm workspace. It reads your workspace graph and coordinates version bumps across dependent packages.
If you use TypeScript, study the references field in tsconfig.json alongside pnpm workspaces. TypeScript project references mirror the dependency graph and allow the compiler to build packages in topological order, the TS layer equivalent of what L08 achieves at the pnpm layer.
For publishing, look at and understand how the specifier rewrite works in combination with. Knowing what goes into a tarball before you publish saves painful debugging later.

Bridge to L08.

L08, Filtering and Ordered Task Execution, takes the broadcast you learned here and turns it into a precision instrument. You will learn to build only packages downstream of a change, run tasks in dependency correct order, and make large monorepo CI fast by skipping work that cannot possibly be affected. The tool is still pnpm; the new skill is telling it exactly which packages to touch and in what sequence.


Part 12. Filtering And Topological Execution.

Filtering and Ordered Task Execution.
Target the right slice, build in the right order: scope workspace commands to exactly the packages that matter, then let pnpm sequence them correctly.

Tier: Advanced Lesson handle: In a multi package workspace, run a build filtered to one package plus everything that depends on it, and separately build only packages changed since the main branch, explaining the topological order pnpm chose.

Intuition.

Imagine a factory floor with a dozen assembly stations. Station A produces raw castings. Station B machines those castings into parts. Station C does final assembly. Station D packages the result.

If you change the design of Station A's casting, you cannot just re run A in isolation and call it done, B, C, and D all consume something that A produces. You need to rebuild the whole downstream chain. But you also do not need to touch any of the other independent stations that are working on a completely different product line.

A monorepo is that factory floor. Your packages are the stations. The dependency graph tells you who feeds whom. pnpm's flag is the tool that lets you say "start from this station and re run everything downstream." Its topological ordering guarantee means stations always run in the right sequence, no station starts before its upstream supplier has finished.

Without filtering, every CI run would rebuild every package in the entire monorepo, even the ones that nobody touched. Without topological ordering, you might try to build Station C before Station A has produced anything, and the build would fail with a baffling missing module error. Both problems get worse as a monorepo grows. Filtering and ordered execution are the two mechanisms that keep large monorepos tractable.

What's Actually Happening.

The workspace graph.

When pnpm resolves a workspace, it reads every package.json and builds an internal directed acyclic graph (DAG). Each node is a package. Each edge represents a dependencies or devDependencies entry that points to another workspace member (identified by the protocol, covered in L07).

This graph has two important properties pnpm exploits:
Reachability, given any node, pnpm can walk the graph to enumerate all ancestors (packages that this one depends on) and all descendants (packages that depend on this one).
Topological sort, for any subset of the graph, pnpm can produce an ordering where every package appears after all packages it depends on. This is the ordering used for sequential recursive runs.

The filter flag.

(short: ) is a predicate over the workspace graph. You pass it one or more selectors, and pnpm restricts the command to the matching set. Multiple flags are unioned (OR logic). Selectors come in several forms:

The ellipsis  is the propagation operator. Think of it as "and everything connected in this direction." Three dots before the name: "pull dependents upstream." Three dots after the name: "push dependencies downstream." Three dots on both sides: "the whole neighborhood."

Topological ordering in practice.

When you run, pnpm walks the dependency graph and determines which packages can run concurrently (those with no pending dependencies) and which must wait. It uses a streaming topological sort, as soon as a package finishes, pnpm immediately unblocks all packages that were waiting on it.

The flag bypasses this ordering entirely, all matching packages start at the same time, regardless of dependencies. This is appropriate for tasks that do not produce artifacts that other packages consume (linting, unit tests, type checking in isolation). It is dangerous for build tasks where one package imports compiled output from another.

The flag interleaves output from parallel processes in real time, prefixed by package name. Without it, pnpm buffers each package's output and prints it only when that package finishes, which keeps the log readable but delays feedback.

How diffing works.

When you write in a filter, pnpm shells out to (or equivalent), collects the changed files, maps each file back to the workspace package it belongs to, and uses that set as the initial filter. If you add before the selector, pnpm then expands the set to include all packages that transitively depend on any changed package. This is the mechanism that makes CI "build only what changed" actually safe: it not only skips unaffected packages, it also ensures that downstream consumers of changed packages are re tested.

The Workflow (copy this).

The following steps assume you already have a workspace set up (covered in L07). The workspace looks like this:

The dependency chain is: utils becomes core becomes api and core becomes web becomes docs.

The DAG every example in this lesson operates on: utils sits at the root, docs is the furthest leaf.

Step 1, Verify the graph pnpm sees.

This lists every workspace package. Confirm the names match what you expect before writing any filters.

Step 2, Run a build for a single package, no propagation.

Only runs. Nothing else. Use this to quickly iterate on a single package when you know its dependencies are already built.

Step 3, Run a build for a package plus all its dependencies.

Ellipsis after the name: pnpm first builds, then. Order is guaranteed: utils finishes before core starts.

Step 4, Run a build for a package plus all its dependents.

Ellipsis before the name: pnpm builds, then, and then. This is the "I changed core, rebuild everything that uses it" command.

Step 5, Build only packages changed relative to main.

First, make sure is up to date:

Then run:

pnpm diffs your current HEAD against, finds which packages have changed files, and runs build only in those packages. No topological propagation, only the directly changed packages.

Step 6, Build changed packages plus everything downstream of them.

This is the full CI safe incantation: find what changed, expand to include every package that consumes any changed package, then build the whole set in dependency order.

Step 7, Run a task in parallel across all packages (order independent tasks).

All packages run lint simultaneously. Because linting does not consume build artifacts from sibling packages, concurrency is safe and fast.

Step 8, Combine multiple filters.

Both filters are unioned. pnpm builds exactly and. You can mix selector forms freely:

This means: changed packages and their dependents, plus unconditionally.

Step 9, Filter by directory glob.

Matches every package whose root lives under. Useful when your workspace has multiple top level directories (, ) and you only want to target one tier.

Step 10, Dry run to see what would execute.

pnpm does not have a built in for recursive commands, but you can use filtered:

This shows you which packages match the filter without running anything, so you can verify the selection before committing to a long build.

Produce the Artifact.

Here is a complete worked example you can drop into a real workspace. The scenario: you have just pushed a change to and you want to rebuild everything affected.
Set up the workspace.:
Run the "changed + dependents" build.

Expected output (sequential, topological order):

Notice pnpm tells you "Scope: 4 of 4 workspace projects", you can see immediately which packages are in scope. utils builds first. core waits for utils. api and web both depend only on core, so they run concurrently after core finishes.
Verify the filter selection first.

Four packages in scope. If you had expected three and got four, this is where you catch it.
A CI pipeline fragment (GitHub Actions).

Key detail: is required. Without it, GitHub Actions performs a shallow clone (depth 1), and fails because the ancestor commits are not present.

Pitfalls.

Pitfall 1: Forgetting in CI.

Symptom: runs no packages in CI, or fails with a git error about missing commits.

Cause: The CI runner performed a shallow clone. is not reachable from HEAD, so the diff returns nothing or throws.

Fix: Add to your step (or the equivalent in your CI system). Also run explicitly before the pnpm filter command.

Pitfall 2: Using for build tasks that share artifacts.

Symptom: Builds fail with "Cannot find module" errors that work fine when run individually.

Cause: starts all packages simultaneously, so starts building before has finished emitting its folder. The import resolution fails because the artifact does not exist yet.

Fix: Drop for build. Use the default (topological) ordering, or use only for tasks like lint and test that read source files but do not import compiled output from sibling packages.

Pitfall 3: The ellipsis direction is backwards.

Symptom: You changed utils and wanted to rebuild everything downstream, but used instead of. You rebuilt utils and its dependencies (nothing, utils has none), but not core, api, or web.

Cause: The mnemonic trips people up because it feels backwards. Think of the dots as "spread in this direction on the graph."

Fix: Memorize the rule with a spatial metaphor. Dependents are "above" a package (they sit on top of it). To pull in what is above, the dots go before the name. Dependencies are "below." To pull in what is below, the dots go after. The dots point toward the layer you want to include.

Pitfall 4: Forgetting that compares against the remote ref, not local main.

Symptom: The filter picks up packages you did not expect, packages changed by commits on main that you have not merged yet.

Cause: diffs HEAD against as it exists on the remote. If is behind your local main (because someone else merged something), or if you have not fetched recently, the diff base is stale.

Fix: Always run immediately before the filtered pnpm command. In CI, fetch as a dedicated step before any build step.

Pitfall 5: Missing script in some packages causes silent skip.

Symptom: You run and some packages seem to be silently skipped.

Cause: pnpm skips packages that do not have the requested script defined in their package.json. It does not error, it just moves on.

Fix: This is intentional behavior, but if you expect every package to have a build script and one is missing, you will not catch it from the output alone. Audit with or a similar query. Alternatively, configure as a no op in packages where building is genuinely not needed, to make the intent explicit.

Pitfall 6: Glob path filters require the prefix.

Symptom: matches nothing.

Cause: Path based selectors must start with. Without it, pnpm interprets the string as a package name, not a path glob.

Fix: Write. Always lead path selectors with.

Pitfall 7: output is hard to read in large parallel runs.

Symptom: When running, the terminal becomes a wall of interleaved output from a dozen packages at once, making it impossible to find failures.

Cause: interleaves output in real time across all concurrently running packages. In a large workspace, this is overwhelming.

Fix: Drop and let pnpm buffer output per package (the default). Each package's full output appears together when that package finishes. You lose live feedback but gain readable grouped output. Alternatively, use (if available in your pnpm version, check current docs) for a middle ground.

Pitfall 8: Workspace packages not linked yet so the graph is incomplete.

Symptom: You add a new dependency in a package.json but the filter does not traverse that edge.

Cause: pnpm reads the installed dependency graph, not just package.json files in isolation. If you have not run since adding the new dependency, the symlinks do not exist and pnpm cannot see the edge.

Fix: Always run after adding or changing workspace dependencies before running filtered commands. In CI, handles this automatically as long as the lockfile was committed after the change.

Terms Used.

filter / F
The pnpm flag that restricts a recursive command to a subset of workspace packages. Accepts name selectors, path selectors, git diff selectors, and combinations thereof.

Propagation operator
The three dots used in filter selectors to expand a package selection to include its dependents (prefix: ) or its dependencies (suffix: pkg.) transitively.

Dependent
A package that lists another package in its dependencies or devDependencies. If depends on, then is a dependent of.

Dependency
A package that a given package relies on. is a dependency of.

Topological sort / topological ordering
An ordering of nodes in a directed acyclic graph such that every node appears after all nodes it has an edge from. In a monorepo build context: every package builds after all packages it imports from.

DAG (Directed Acyclic Graph)
The data structure pnpm uses to represent the workspace. Directed because dependencies flow one way; acyclic because circular dependencies are disallowed (package A cannot depend on package B if B depends on A).

A flag that bypasses topological ordering and runs a command in all matching packages simultaneously. Safe for order independent tasks; dangerous for builds with inter package artifact dependencies.

A flag that interleaves output from all concurrently running packages in real time, prefixed by package name. Trades readability for immediacy.

/
Run a command in all workspace packages. Implied when using in most contexts, but explicit is needed when no filter is supplied and you want all packages.

Git ref selector
A filter selector that uses to identify packages containing files changed since the specified git ref. Enables "build only what changed" CI patterns.

A flag for that fails if the lockfile would need to be updated. Guarantees CI installs match exactly what was committed.

Shallow clone
A git clone with limited history (e.g., only the latest commit). Breaks git ref based filtering because the diff base commit is not present in the repository.

The protocol used in package.json to declare a dependency on another package in the same workspace, resolved through pnpm's local symlink mechanism rather than the registry.

Going Deeper.

What to study next.

pnpm's flag, like, but restricts the traversal to production dependencies only, excluding devDependencies edges. Useful when building a production deploy artifact that should not trigger rebuilds based on dev only tooling changes.

with filters, you can use not just with script names but with to run arbitrary binaries in the filtered package set. Handy for one off operations like.

Affected package detection with Nx or Turborepo, pnpm's detection works at file to package granularity. Tools like Turborepo layer on top of pnpm and add task level caching and more sophisticated change detection (including detection based on inputs to specific tasks, not just files in a package). These are worth understanding once starts feeling insufficient.

CI store caching strategies (L10 preview), filtering speeds up what you run; caching speeds up the runs themselves by skipping work whose inputs have not changed. The final lesson covers how to mount the pnpm store as a CI cache layer so even the packages you do run finish faster.

pnpm, controls the maximum number of packages that run in parallel during a topological build. Defaults to a sensible value based on CPU count, but you can tune it for CI environments where memory is the bottleneck rather than cores.

Bridge to L09.

L08 gave you control over which packages run and in what order. L09 raises the next governance question: once you have a healthy monorepo with precise build control, how do you stop dependency versions from drifting apart across packages? The answer is pnpm's catalog feature and the overrides field, a centralized version authority that lets you pin a version once in the root and have it flow to every package, and surgically force a transitive dependency to a specific version when a security advisory demands it.

Verify all flag names and options against the current pnpm documentation before using in production, pnpm evolves quickly and flag behavior can change across major versions.


Part 13. Catalogs Overrides And Version Control.

Catalogs, Overrides, and Centralized Version Control.
One source of truth: define a dependency version once at the root; every workspace package and every transitive graph inherits it.

Tier: Expert Lesson handle: Define a catalog entry consumed by multiple workspace packages, then apply an override to pin a vulnerable transitive dependency to a fixed version and verify the lockfile reflects the override everywhere.

Intuition.

Picture a large hotel chain. Every property can order its own linens, different vendors, different thread counts, different prices, and things still work, technically. But the procurement team has a nightmare: a dozen different contracts, no leverage on bulk pricing, and an audit that reveals one property is still using a supplier whose goods were recalled six months ago.

The fix is a master vendor catalogue. Corporate says: "These are the approved suppliers and the approved product lines. When you need linens, you reference the catalogue number, not the vendor directly. The catalogue is the version." Now, when a supplier recall happens, procurement updates one entry, and every property that references it is automatically switched, without each property manager having to notice, remember, or act.

pnpm gives you exactly this for dependency versions:
Catalogs are the master vendor catalogue. You define once in, then every package in the monorepo writes instead of a version number. Change the catalogue, change it everywhere, atomically.
Overrides are a procurement emergency order. You bypass the catalogue entirely and say "no matter what any package asks for, when this transitive package is resolved, use this exact version instead." You reach past declared dependencies into the graph pnpm resolves.

These two tools live at different layers of the dependency stack, and the right choice between them depends on what you're controlling and why. By the end of this lesson, you'll know which lever to pull for every scenario.

What's Actually Happening.

Catalogs: the protocol.

Catalogs were stabilized in pnpm's workspace feature set to solve a specific monorepo pain: version drift. In a monorepo with twenty packages all using React, it is statistically likely that, over months of development, someone will upgrade React in one package and not the others. You end up with in some and in others. The shared store means they don't duplicate disk space, but they can introduce subtle runtime bugs when packages with different React versions interact.

The catalog mechanism adds a new section to:

Each entry is a name to version range mapping, identical syntax to what you'd write in package.json. Once defined, any package in the workspace can reference it:

The string is a protocol specifier, the same way is a protocol specifier for internal packages. When pnpm resolves the graph, it looks up react in the catalog, finds, and resolves from there, exactly as if you'd written directly in that package.json.

The lockfile records the real resolved version, not. If you look at after install, you will see (or whatever the latest resolved version is), not the protocol string. The is a source of truth alias; it evaporates at resolution time.

Named catalogs are an extension of this idea. If you have groups of packages that share a different version of a dependency, say, a legacy package that must stay on React 17 while the rest of the monorepo is on React 18, you can define multiple catalogs:

Then packages reference them by name:

The bare (no name) always refers to the default catalog, which is also the top level block if you use the single catalog syntax.

Overrides: reaching into the transitive graph.

The protocol governs what you declare. Overrides govern what pnpm resolves, including packages you never directly depend on.

Consider this scenario: you depend on, which depends on. A CVE is published against all axios versions before. You cannot change 's package.json, you don't own it. You need to force every installation of axios in your entire graph, regardless of what any manifest says, to resolve to a version that is not vulnerable.

That is what pnpm.overrides does. In your root package.json:

Now pnpm's resolver, when it encounters any package that asks for axios at any version, will resolve axios to the range instead of whatever was declared. The override wins over all declared specifiers in the graph.

The override key is a package name. It can also be scoped to a specific parent:

This says: only override axios when it is being resolved as a dependency of. Other packages that also depend on axios are unaffected. This is the surgical form, you reach exactly the part of the graph you want to touch and nothing else.

You can also use overrides to redirect, point a package to a completely different package name. This is an advanced escape hatch for fork situations:

How the lockfile reflects overrides.

When you add an override and run, pnpm re solves the affected portions of the graph. The lockfile will show the resolved version of the overridden package matching your constraint, and it will appear there for every package in the dependency tree that requested it, not just the ones that would have resolved to the patched version anyway. Run after applying an override and you'll see every package that pulls it in, all now pointing to the same resolved version.: a related tool worth naming.

While not the same as catalogs or overrides, is part of the same family of "centralized control over external code" tools. It lets you apply a local diff to a specific package version:

This writes the diff into and records it in pnpm.patchedDependencies in your root package.json. On every install, pnpm applies the patch. It is more invasive than an override (you're changing code, not just version) and more targeted (it only affects that specific version of that specific package). Use it when the fix you need isn't available in any published version.

Governance tradeoffs.

Centralizing versions is powerful and carries real costs:

The overriding principle: overrides should be temporary. They are emergency levers, not architecture. Every override in your root package.json should have a comment explaining why it exists and a link to an issue or CVE. When the upstream packages release the fix, the override should be removed. Permanent overrides are technical debt that silently breaks when the override version itself ages.

The Workflow (copy this).

This workflow walks through both halves: defining a catalog and applying an override.

Part A: Set up a catalog.

1. Open at the monorepo root.

Add a block. List every shared dependency you want to centralize:

2. Update each workspace package's package.json.

Replace every pinned or ranged version for catalog managed packages with:

Do the same for every other package in.

3. Run.

pnpm resolves references, rewrites the lockfile, and hard links everything into the store as normal. Check the lockfile, you should see the real resolved versions, not.

4. Verify.

You should see (or whatever resolved), matching across every package.

5. Test an upgrade.

Change the catalog entry:

Run. The lockfile updates. Every package that referenced now resolves to the new range. No package.json files in individual packages changed.

Part B: Apply an override.

1. Identify the target.

Suppose a CVE requires you to pin to a version at or above. Find where it appears in your graph:

You'll see the chain: which of your direct dependencies pulls in, and at what version it's currently resolving to.

2. Add the override.

In your root package.json:

3. Run.

pnpm re resolves the graph. Every package that transitively required now gets a version matching.

4. Verify in the lockfile.

You should see one resolved version across all references. If you had set a scoped override (e.g., ), only entries under request's dependency chain would change.

5. Document it.

Add an inline comment next to the override explaining what CVE or issue this addresses and where to track removal:

Add a comment in a companion field or your repo's CHANGELOG / security notes, JSON doesn't support inline comments, so put the context somewhere durable.

6. Plan removal.

Create a ticket or a note to revisit this override once your upstream dependency ships a version that requires natively. At that point, remove the override and run to confirm nothing regresses.

Produce the Artifact.

Below is a complete, working skeleton for a monorepo that uses both catalogs and overrides. Read through it, fill in your real package names and versions, and verify the install.

(root)

Root package.json

(stays on React 17)

After creating these files, run:

The lockfile should reflect:
everywhere except, which gets
at a version satisfying everywhere it appears

Pitfalls.

Pitfall 1: Forgetting to add new packages to the catalog.

You've established the discipline of using for everything, but a new developer adds directly to a package's package.json instead of first adding it to the catalog. Now you have a split: some packages use for axios, one doesn't.

Fix: Enforce catalog usage in CI. You can write a simple script that greps all package.json files for version strings next to packages listed in the catalog, and fails if any are found. Some teams also use pnpm's publishConfig and workspace linting tools to catch this. The simplest gate: make it a code review checklist item.

Pitfall 2: Override hides a real incompatibility.

You override lodash to across the board. One of your dependencies was testing against and uses APIs that were removed in v4. The override silently switches it to v4; the incompatible code path exists but your tests don't cover it; it reaches production.

Fix: After applying any override, run the full test suite of every package in the monorepo. An override is not safe until tests pass. If tests fail, you have a real incompatibility, not just a version number to update, and you need to either fix the code, find a different version range that satisfies both parties, or escalate to a scoped override.

Pitfall 3: Scoped override syntax errors.

The syntax for scoped overrides is subtle. A common mistake is getting the nesting direction wrong or using when you meant the package is a transitive dep several levels deep.

Fix: Always run first to understand the exact chain. A scoped override only intercepts B when resolved as a direct dependency of A. If the chain is, the scope will not match; you'd need or just B (unscoped).

Pitfall 4: Catalog version and direct version conflict.

A package has in one package.json and in another, with the catalog set to. The intent was to use for the old one, but the developer forgot the named catalog and wrote a direct version instead.

Fix: This works at runtime, pnpm will resolve both independently, but it defeats the purpose of the catalog. Worse, it can result in two copies of React being installed in the same application, which React itself will detect and throw errors about. Use periodically to audit React (or any shared singleton) counts across the workspace.

Pitfall 5: Leaving stale overrides in place.

You added an override for semver due to a CVE eighteen months ago. The upstream package released a fix six months ago. Nobody noticed. Now the override is keeping semver at an older major for no reason, and a new package you're adding would benefit from the latest API.

Fix: Audit your pnpm.overrides block on a regular schedule, quarterly works for most teams. For each entry, run and look at the current resolved version of the upstream that caused you to add the override. If that upstream now depends on a safe version natively, remove the override and run to confirm the resolved version is still acceptable.

Pitfall 6: Using when an override would do.

is the right tool when you need to change code in a dependency. If you only need to change which version is used, pnpm.overrides is simpler and leaves no diff to maintain. Patches accumulate maintenance burden, they can fail to apply when the upstream package releases a new version that changed the file you patched.

Fix: Default to overrides for version pinning. Only reach for when there is genuinely no version of the package that has the fix you need, and you must inject code level changes.

Terms Used.

catalog, A named map of dependency names to version ranges, defined in. Workspace packages reference entries using the protocol specifier instead of writing a version directly.

protocol, The specifier string written in a package.json dependency field (e.g., ) that tells pnpm to look up the version from the default catalog in.

named catalog, A catalog defined under a specific key (e.g., catalogs.legacy), referenced in package.json as. Used when different packages in the same monorepo need different versions of the same dependency.

pnpm.overrides, A field in the root package.json under the pnpm key that forces specific packages in the resolved dependency graph to use a particular version, regardless of what any individual manifest declares.

scoped override, An override entry using the syntax (e.g., ) that applies only when the child package is resolved as a dependency of the named parent.

override redirect, An override that uses the protocol to substitute a completely different package in place of the named one (e.g., )., A pnpm command that creates a local diff against a specific installed package version, commits it to the repo, and re applies it on every install. Used for code level fixes when no published version contains the needed change.

pnpm.patchedDependencies, The field in root package.json that records which packages have local patches applied, and where the patch files live.

version drift, The gradual divergence of the same dependency's version across packages in a monorepo, caused by individual packages upgrading independently. Catalogs are the primary prevention mechanism.

transitive dependency, A package that is not directly declared by your code but is pulled in because a package you do declare depends on it. Overrides are primarily used to control transitive dependencies.

protocol specifier, A string prefix in a package.json version field that triggers special pnpm resolution behavior. Examples: for internal packages, for catalog entries, for package redirects.

Going Deeper.

Verify current catalog syntax in the pnpm docs. The feature matured over several minor releases. Before relying on named catalogs or specific edge case behavior, check the official pnpm documentation for the version you are running, the syntax described here is correct for recent stable releases, but defaults and edge cases around multiple catalogs can shift between versions.

Read the pnpm.overrides spec carefully for nesting depth. Scoped overrides using are documented to match only one level of depth in the dependency chain. The exact behavior for deeply nested chains is worth testing in a sandbox before relying on it in production.

Study allowedVersions and peerDependencyRules. pnpm offers finer grained peer dependency handling through pnpm.peerDependencyRules in the root package.json. This lets you suppress false positive peer warnings or declare that a peer is satisfied by a range you know is compatible even though the version number doesn't strictly match. It pairs naturally with overrides when you're holding a dependency at an unusual version.

Explore for automated CVE detection. Rather than waiting to discover that a transitive package has a vulnerability, reports known vulnerabilities in your dependency graph. Running it in CI and pairing the output with a planned override and remove workflow is the production grade security hygiene pattern.

Next rung, L10: Migration and Architecting a pnpm Based Repo. The final lesson takes everything you've built, the store, the symlinked layout, the lockfile, workspaces, filtering, and now catalogs and overrides, and applies it to the full lifecycle problem: migrating an existing project to pnpm, hardening the monorepo for production CI with store caching, and making and defending the architectural tradeoffs that distinguish a thoughtful pnpm setup from one that just happened to end up there.


Part 14. Migration And Architecting Pnpm.

Migration and Architecting a pnpm Based Repo.
The final form: Take any npm or yarn project onto pnpm end to end, import the lockfile, survive the phantom dependency fallout, configure CI store caching, and ship a clean deployable artifact.

Tier: Master Lesson handle: Migrate a real npm/yarn project to pnpm end to end, import the lockfile, fix every phantom dependency break, set up store caching in CI, and produce a deployable pruned artifact, then write a short rationale for the node linker and CI choices you made.

Intuition.

Imagine you have lived in the same apartment for years. Your stuff is everywhere, some of it is yours, some drifted in from roommates who moved out long ago. One day you decide to move into a new building with a strict landlord: every item in the apartment must be on the lease, or it doesn't get a key. Moving day reveals two categories of problem: (1) the things that were legitimately yours but you never bothered to list on the lease, and (2) the truly ghostly items, things nobody can quite account for.

That is what migrating to pnpm feels like. Your old package manager (npm or yarn) ran a flat node modules, which gave every package in your tree access to every other package regardless of who declared it. pnpm's symlinked layout enforces the lease: if your code requires a package your package.json never declared, pnpm won't give it a path. Migration is primarily the exercise of auditing your lease and legitimizing everything that should be there.

The reward for doing this work is substantial: a repo where the dependency graph is honest, installs are fast, CI is efficient because the store can be cached, and deploys are clean because prunes exactly the slice you ship.

The mental model to carry through this lesson:
Import, bridge from the old lockfile so you don't re resolve the entire graph from scratch.
Audit, let pnpm's strictness show you every phantom dependency; fix them one by one.
Configure, decide on mode, peer handling, and any necessary hoisting exceptions.
Cache, teach CI to reuse the content addressable store so installs are near instant after the first cold run.
Deploy, produce a self contained artifact (pruned package or published workspace package) that carries exactly its own dependency closure.

The five phases run in this order, each one assumes the previous phase's fallout has already been cleaned up.

What's actually happening.

Lockfile import.

pnpm ships a command, that reads an existing (npm) or yarn.lock (Yarn classic or Berry) and produces a seeded from the resolved versions in that file. This matters because resolution is not free: it means hitting the registry, evaluating semver ranges, and picking winners for every version conflict. If you already have a lockfile that was battle tested in production, you don't want to throw it away and risk a silent version bump sneaking in. Importing preserves the exact resolved graph; only the format changes.

After import you still run to actually materialize the node modules. At this point pnpm builds its symlinked virtual store and installs only declared direct dependencies into the top level scope. That is when phantom dependencies get exposed.

Phantom dependency exposure.

Under npm/yarn, node modules is flat. If package A depends on lodash and your code also uses lodash but you never declared it, still works, Node finds it in the flat tree. pnpm's layout does not hoist transitive packages to the root. Your code can only resolve packages your own package.json declares. Anything else throws MODULE NOT FOUND.

This strictness is not a bug, it is the feature. It forces you to make the dependency graph honest. The fix is always the same: in whichever package actually uses it.

node linker modes.

pnpm supports three values:
isolated (the default): strict symlinked layout. Maximum correctness; surfaces phantom dependencies immediately.
hoisted: pnpm installs packages but produces a flat node modules like npm does. This is an escape hatch for ecosystems that are deeply hostile to symlinks, certain React Native toolchains, some Electron build tools, or legacy monorepos with hardcoded path assumptions. You lose phantom dependency protection but keep the content addressable store.
pnp: Plug'n'Play mode (borrowed from Yarn Berry). No node modules at all; a loader patch resolves everything. Requires editor and tool support; narrow use case.

Choosing between isolated and hoisted is the central architectural decision of a migration. The right default is isolated. Switch to hoisted only when specific tools break and you have confirmed that isolation is the cause (not just a misconfiguration).

Hoisting exceptions.

When you are running isolated mode but a specific package is known to require hoisting, you can hoist just that package rather than the whole tree. The key lets you name glob patterns that get promoted to the root. pnpm ships sensible defaults for common tooling (ESLint plugins, TypeScript, certain Babel presets). You can extend those defaults without blowing up the entire isolation model.

This is a surgical escape hatch, not a wholesale retreat.

CI store caching.

The pnpm content addressable store lives at a path you can configure ( in or PNPM HOME). Because every file in the store is addressed by content hash, the cache is safe to share across branches, across PRs, and even across projects on the same runner. The cache key strategy that works best in practice:
Primary key: hash of. When the lockfile hasn't changed, every file in the store is already there; becomes a pure linking operation (very fast).
Restore key: hash of just package.json files, then a bare prefix. This gives partial cache hits when the lockfile changed but many packages didn't.

Most CI platforms (GitHub Actions, GitLab CI, CircleCI, Buildkite) have cache primitives that map directly to this pattern. The pnpm team also maintains a dedicated GitHub Actions action  that handles installation of pnpm itself and exposes the store path for caching.

pnpm deploy.

For production services, you do not want to ship your entire monorepo node modules. You want just the dependency closure of the one package you are deploying. does this:

It produces a self contained directory with:
The package source
A node modules containing only that package's runtime dependencies (no devDependencies, no sibling workspace packages as source, they get bundled or included as needed)
No symlinks pointing back into the monorepo

The resulting directory can be dropped into a Docker image, a serverless bundle step, or an EC2 AMI without any monorepo plumbing.

Workspace specifier rewriting on publish.

When you publish a package from a workspace, any specifiers in its package.json dependencies get rewritten to real semver ranges. becomes the exact current version of the referenced package. becomes a caret range. This happens automatically during and during. The published tarball looks like a standalone package with normal version pins, consumers on the registry see nothing unusual.

specifiers (from L9) are similarly rewritten at publish time using the resolved version from the catalog. Downstream consumers receive a concrete version, not a catalog reference.

The workflow (copy this).

This is the full end to end migration procedure. Run it on a branch; do not touch main until the smoke test passes.

Phase 1, Import and initial install.

1. Install pnpm globally.
Follow the official installation docs for your Node version and OS. Verify with. Do not assume a specific version number, check the pnpm docs for the current stable release.

2. Import the existing lockfile.

This reads the existing lockfile and writes. Commit nothing yet.

3. Delete the old lockfile and node modules.

If this is a monorepo, delete all nested node modules directories too.

4. Run the initial install.

Read the output carefully. Note every ERR PNPM PEER DEP ISSUES and every module resolution error, these are your to do list.

Phase 2, Fix phantom dependencies.

5. Run your build and test suite immediately.

Collect every error. These are phantom dependencies.

6. For each phantom dependency, add it to the declaring package.
The rule: add the package to the package.json of the code that imports it, not to the root unless the root actually uses it.

7. Repeat until build and tests pass cleanly.
It is common to have a cascade, fixing one phantom reveals another. Be patient; the graph is becoming honest.

8. Audit peer dependency warnings.

For each warning, decide: (a) add the peer as a direct dependency if your code genuinely uses it, (b) silence the warning with peerDependencyRules in if you are certain the version mismatch is harmless, or (c) update the depending package.

Phase 3, Configure.npmrc for your ecosystem.

9. Decide on node linker.
Start with the default (isolated). Run the full test suite including any native build tools (Storybook, Metro bundler, etc.). If something breaks that you cannot fix by adding a declared dependency or adjusting hoisting patterns, switch to hoisted for that workspace or the whole repo.

For a React Native repo where Metro refuses to resolve symlinks:

10. Add targeted hoisting for tooling that needs it.

11. Gate lifecycle scripts.
By default, pnpm requires explicit approval before running postinstall scripts from packages. Review which packages need it and add them:

Check the current pnpm docs for the exact key name, as this configuration surface has evolved across major versions.

12. Commit and the lockfile together.

Phase 4, CI store caching.

13. Configure pnpm installation in CI.
Using GitHub Actions as the reference:

The option in handles store path discovery and key generation automatically. If you need manual control:

14. Verify cache behavior.
Run CI twice on the same branch. The second run should show cache hit and a dramatically shorter install step. If it doesn't, check that the store path is what you expect ( locally vs. in CI).

15. Prune the store periodically.
Add a weekly or monthly CI job (or a local cron) that runs. This removes packages from the store that are no longer referenced by any lockfile on the machine. Without it, the store grows without bound. In CI this is less critical (runners are typically ephemeral) but matters for persistent shared caches.

Phase 5, Deploy and publish.

16. For services (not libraries): use pnpm deploy.
In your CI deploy job, after building:

Then in your Dockerfile or deploy script, copy as the artifact. No monorepo tooling needed inside the container.

17. For libraries: publish from the workspace.

pnpm rewrites and specifiers in the published package.json to real semver ranges. Verify by running first and inspecting the tarball's package.json with and then extracting the inner package.json.

18. Write your architectural rationale.
This is not optional. At minimum, document in your repo's root README or an ADR (Architecture Decision Record):
Which you chose and why
Which packages are in onlyBuiltDependencies and why
Your CI cache key strategy
Whether you use or bundle for deploys

Teams that skip this step find themselves relitigating the decisions six months later when a new engineer notices the config and wonders if it's intentional.

Produce the artifact.

Below is a complete reference checklist and skeleton for a real migration. Fill in the blanks as you work through the phases above.

Migration checklist.

Skeleton.npmrc for a production monorepo.

Skeleton GitHub Actions CI job.

Skeleton Dockerfile for a pnpm deploy artifact.

Pitfalls.

"I ran pnpm import but versions changed anyway".

Cause: does a best effort translation. Some registry metadata differences or lockfile format gaps mean a handful of packages may resolve differently.

Fix: After import and install, run, then compare against the equivalent output from the old manager. Investigate any version that changed. If the change is a patch level bump and your tests pass, it is almost certainly fine. If it is a major or minor bump, pin explicitly in your package.json.

"MODULE NOT FOUND for a package I definitely installed".

Cause: Almost always a phantom dependency, you are importing a package that a transitive dep installed, but you never declared it yourself.

Fix: Trace the import back to the source file. Find which package.json owns that file. Run. Do not add it to the root just to make the error go away; add it where it is actually used.

"My Storybook / Metro / some build tool breaks with weird resolution errors".

Cause: Some tools walk node modules directly, assume a flat layout, or use their own resolution logic that does not follow symlinks correctly. This is a known ecosystem compatibility gap.

Fix, try in order:
Add targeted entries for the offending packages.
Check the tool's own documentation for pnpm compatibility notes.
As a last resort, switch for just that workspace: you can set in a workspace specific file.

"pnpm install in CI is still slow even with caching".

Cause: Cache miss. The most common reason is that the cache key does not match. Common culprits: the store path changed between runs, has an OS specific line ending difference, or the hashFiles glob is too narrow and misses a nested lockfile.

Fix: Log the store path with in CI and verify it matches what the cache action is saving. Make the hashFiles glob broad. Ensure the cache action includes a fallback prefix so partial hits are still valuable.

"pnpm deploy is missing some files".

Cause: Files that should be in the deploy artifact are not listed in the package's files field in package.json, or they are gitignored and not produced by the build step before runs.

Fix: Always run your build step before. Verify the files field in package.json includes your or directory. You can inspect what would be included with.

"workspace: specifiers are still in the published package.json".

Cause: Publishing happened without going through, for example, calling directly or using a CI plugin that runs its own publish logic.

Fix: Always publish workspace packages through or. The specifier rewriting is a pnpm specific step that other tools do not perform. If you must use another tool (e.g., Changesets), verify that it has explicit pnpm workspace support and follow its pnpm specific instructions.

"Peer dependency warnings are overwhelming; I don't know what's real".

Cause: pnpm surfaces peer dependency mismatches more aggressively than npm. In a large project inherited from npm, there can be dozens of warnings, most of them harmless legacy mismatches.

Fix: Triage by severity. Mismatches on major versions of things your own code directly uses (React, TypeScript) are worth investigating. Mismatches deep in the transitive tree for minor/patch versions of tooling you don't control are usually safe to suppress with peerDependencyRules. Document which suppressions you added and why, otherwise they accumulate silently.

"I'm not sure whether to use pnpm deploy or Docker multi stage builds".

Cause: Both patterns work; the choice depends on your build setup.

Guidance:
is ideal when your build output is Node.js native (the deploy directory is the thing you run). It handles the dependency closure for you with no extra configuration.
Docker multi stage builds are better when your service bundles everything (Webpack/esbuild/Rollup) so node modules in the final image is empty or minimal, in that case, adds ceremony without benefit.
Do not use both. Pick one and document it.

Terms used.

Content addressable store, The shared directory (typically ) where pnpm stores one physical copy of each unique file version, identified by its content hash. All projects hard link into this store rather than storing their own copies. Introduced in L3.

Hard link, A filesystem level pointer to the same inode. Multiple hard links to the same file share storage; changing one is seen by all. The mechanism by which pnpm achieves disk efficiency. Introduced in L3.

Symlinked node modules, pnpm's layout: top level node modules contains only declared direct dependencies (as symlinks into ); transitive dependencies live in the virtual store. Introduced in L4.

Phantom dependency, A package that your code imports but your package.json never declares. Worked silently under flat layouts; breaks under pnpm's isolated layout. Introduced in L4.

pnpm lock.yaml, pnpm's lockfile. The exact resolved graph of every package version, integrity hash, and peer configuration. Introduced in L5.

node linker, Configuration key controlling how pnpm lays out node modules. Values: isolated (default, symlinked), hoisted (flat like npm), pnp (Plug'n'Play). New in this lesson., key accepting glob patterns. Matching packages are hoisted to the root node modules even in isolated mode. New in this lesson.

onlyBuiltDependencies, key listing packages that are explicitly allowed to run lifecycle scripts (postinstall, etc.) during install. pnpm's security gate for build scripts. Introduced in L6; extended here., CLI command that reads an existing or yarn.lock and produces a without re resolving the registry. New in this lesson., CLI command that produces a self contained, pruned directory containing a workspace package's source and its runtime dependency closure, ready to drop into a Docker image or deploy target. New in this lesson.

CI store cache, Saving the pnpm content addressable store between CI runs so that becomes a fast linking operation when the lockfile hasn't changed. New in this lesson., Install flag that fails if the lockfile would need to be updated (the lockfile and package.json are out of sync). Essential in CI to catch accidental divergence. Introduced in L5; reinforced here.

specifier, A dependency version string like or that references a sibling package in the monorepo by name. Rewritten to a real semver range on publish. Introduced in L7.

specifier, A dependency version string that defers resolution to a shared catalog entry in. Rewritten to the resolved version on publish. Introduced in L9.

Architecture Decision Record (ADR), A short document recording a significant architectural choice, its context, and the reasoning. Recommended practice for documenting choices and CI strategy so future engineers understand intent., Command that removes from the content addressable store any file versions no longer referenced by any lockfile on the machine. Prevents unbounded store growth. Introduced in L3; used operationally here.

Going deeper.

You have now covered the full pnpm curriculum from your first install through migration and production architecture. The natural next explorations are:

Official pnpm documentation, pnpm.io is the definitive and current reference. The configuration reference covers every key with accurate defaults for the current major version. Always check there before assuming behavior based on what you learned here, since configuration key names and defaults have changed across major releases.

Changesets, The most popular tool for versioning and changelog generation in a pnpm workspace. It integrates with and handles the complexities of releasing inter dependent packages. Study it after you are comfortable with the workspace primitives from L7, L9.

Turborepo and Nx, Task orchestration tools that layer on top of pnpm workspaces. They add remote caching (cloud stored build artifact caches beyond the pnpm store), smarter task scheduling, and dependency graph visualization. The filtering and ordered execution from L8 becomes more powerful with one of these sitting above it.

Module federation, For frontend monorepos, Webpack/Vite module federation lets separately deployed frontend applications share code at runtime rather than at build time. Understanding how this interacts with pnpm's strict isolation (particularly around singleton packages like React) is the advanced frontend topic that follows naturally from this lesson.

Security scanning in CI, With a honest dependency graph (no phantoms), your lockfile accurately represents your attack surface. Tools like, Snyk, and Socket.dev work better against a pnpm lockfile than a flat npm tree because the graph is more precisely defined. Consider adding as a CI gate.

You have now built the mental model and operational muscle memory to take any project onto pnpm and keep it healthy. The discipline, declare what you use, cache what is stable, prune what you don't need, document what you decided, applies well beyond pnpm itself.


Part 15. Debug.

pnpm: Debugging at Staff Level.
How package manager problems actually fail, and the ordered moves that get you from "the install is haunted" to a precise, provable root cause, without deleting the evidence.

Package manager bugs feel maddening because the symptom (a runtime crash, a CI red, a mysterious duplicate) is almost never where the cause lives. The cause lives in resolution, a decision pnpm made and faithfully recorded in the lockfile and the content addressable store. The staff skill isn't memorizing flags; it's refusing to debug the symptom's neighborhood and instead walking back to the resolution layer where the truth is written down. Everything below is in service of that discipline.

How this layer fails.

pnpm has a characteristic failure surface, distinct from generic Node debugging. Learn the shapes:
Phantom dependency breaks. Code imports a package it never declared. Under npm/yarn's flat layout it silently worked because the transitive dep got hoisted to the top level. Under pnpm's strict non flat node modules, it fails at require time. This is the single most common failure when migrating to pnpm, and it's a feature surfacing a latent bug, not pnpm breaking your code (see L04).
Peer context duplication. pnpm creates a distinct instance of a package per unique peer context. When two consumers pull the same library under different peer sets, you get two physical copies, and "two copies of React," "instanceof fails across module boundaries," or "the singleton isn't a singleton" follow (see L06).
Lockfile drift. package.json and disagree. Without, an install silently re resolves and the produced tree differs from the reviewed one. This is how a green PR becomes a red deploy.
Skipped build scripts. A dependency needs its postinstall to compile a native binary, but it isn't on the onlyBuiltDependencies allowlist, so pnpm skips it. The package "installs fine" and then explodes at runtime with a missing binary. The safeguard did its job; the allowlist just wasn't updated.
Store / link corruption. An aborted install, a disk hiccup, or a fallback from hard link to copy leaves node modules links pointing at wrong or missing store content. The project looks installed but resolves garbage.
Workspace protocol surprises. A or specifier resolved to a local link when you expected a registry version, or got rewritten unexpectedly on publish (see L07, L09).
mismatches. A tool that assumes a flat/hoisted layout misbehaves under the default isolated linker, native module chains, certain bundlers, some React Native setups.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the fault or rules out a whole layer. Do them in this sequence and resist jumping ahead.
Read the actual error, and classify the layer. Is it a resolution error (a version, a missing package, a peer warning), a runtime error (module not found, wrong instance), or an install process error (a build script, a store write)? This one read decides which of the next steps applies. A MODULE NOT FOUND for an undeclared package screams phantom dependency; a "two copies" symptom screams peer duplication. You look here first because the error text already narrows the search space more than any command will.
Run. This is your cheapest, highest signal probe. If it fails, your lockfile is out of sync with package.json, stop; the bug is drift, and you've found it. If it passes, resolution is deterministic and you can trust the lockfile as ground truth for everything downstream. You do this second because it either ends the investigation or validates the evidence you're about to read.
Interrogate the graph with and. Now that resolution is trusted, ask who pulled the offending package and at what version(s). Multiple versions in the output is the tell for peer duplication; an absent package for a phantom dep. You do this third because it's only meaningful once step 2 confirmed the tree matches the lockfile.
Only now open the source / the store. If the graph is correct and the error persists, then it's a runtime or integrity issue, check, check the actual imports. You reach the filesystem and application code last, because 80% of pnpm "bugs" are resolved (pun intended) before you ever get here, and touching node modules early destroys the evidence the earlier steps depend on.

The governing rule: never as a first move. It's the debugging equivalent of rebooting the crime scene. It occasionally "fixes" the symptom by re resolving, which teaches you nothing and lets the real cause recur.

Localizing the fault, cutting the search space in half.

pnpm gives you unusually clean bisection surfaces because so much state is declarative.
Bisect the lockfile, not the code. When a bug reproduces on one checkout and not another, the two files. Because the lockfile encodes the entire resolved graph, this diff is frequently the whole root cause, a moved transitive version, a widened range, delivered before you read any source. This is the highest leverage cut available in this domain.
Bisect by member with. In a monorepo, scope every diagnostic to one package. You halve the graph instantly by asking "does this member alone reproduce it?" rather than reasoning about the whole repo's resolution at once.
Bisect strictness. Suspect a phantom dependency but not sure? The isolated (default) linker is your test, if the code fails under pnpm's strict layout and worked under npm, the delta is precisely the undeclared packages. You don't need to guess which; the failing require names them one at a time as you add declarations.
Bisect the store. For "works on machine A, not B" with identical lockfiles, the divergence is the store or the links. on both isolates integrity from resolution, if the store is clean on both, the bug is above the store; if not, you've localized it to disk.
Bisect by re resolve, deliberately. As a last controlled experiment (after capturing evidence), do a clean install in a throwaway checkout. If the bug vanishes, it lived in stale local state; if it persists, it's encoded in package.json/lockfile/config and will recur everywhere. This tells you whether you're chasing a machine or a commit.

The hard bugs.

These are the ones that eat afternoons. Each has a signature and a cornering move.

The two copies heisenbug (peer duplication). Symptom: instanceof fails, a context provider "isn't found," a supposed singleton has two identities, and it's intermittent because it only manifests when both copies are on the same call path. Corner it with: two resolved versions, or the same version under two peer contexts, is the smoking gun. The fix is aligning the peer requirement (often a entry or an overrides pin) so a single instance is shared, not disabling strictness. The trap is "reinstalling made it go away": it didn't; a re resolve happened to collapse the copies, and it'll split again on the next unrelated bump.

The migration phantom (works then doesn't). Symptom: a project that ran fine under npm throws MODULE NOT FOUND under pnpm for packages that are obviously installed (they're in the tree, just not declared by this package). Corner it by trusting the error: the named package is a phantom dependency this code always relied on and never declared. Add the explicit declaration. Do not reach for to make the error disappear, that hides the class of bug instead of fixing the instance, and you'll ship the same latent defect (see L10).

The silent build script skip (prod only). Symptom: install is green, tests may even pass, then a native module fails at runtime with a missing binary, and it only bites in the environment that actually exercises that code path. Corner it by checking whether the package is on the onlyBuiltDependencies allowlist; if not, pnpm skipped its lifecycle script by design. Add it explicitly and reinstall. The false comfort here is the green install, "installed" and "built" are different states in pnpm, on purpose.

The CI only drift (the environment liar). Symptom: everything passes locally, CI fails resolution or installs a subtly different tree. Corner it by running locally, it reproduces CI's strictness. Nine times out of ten a package.json change landed without the lockfile update, and CI (correctly) refuses to paper over it. The fix is committing the regenerated lockfile; the lesson is that should have been failing earlier, in the PR.

The store corruption ghost. Symptom: nondeterministic module resolution errors that don't match the lockfile, often after an aborted install or on flaky storage. Corner it with to detect content that no longer matches its hash, then repair the store rather than the project. Rare, but it's the one that survives every "delete node modules and reinstall" because the poison is upstream in the shared store, not in the project links.

False trails.

Symptoms in this domain that reliably send people at the wrong cause:
"Delete node modules fixed it" ≠ root cause. It forced a re resolve that happened to reshuffle a peer split or refresh a corrupt link. The underlying resolution decision is unchanged and will recur. Treat this "fix" as a data point (it's state dependent), not a resolution.
Blaming pnpm for a phantom dependency failure. The instinct is "npm worked, pnpm is broken." Inverted: pnpm exposed a real, pre existing undeclared dependency. The code was always wrong; the flat layout hid it.
Chasing application code on a "two copies" bug. The duplicate instance symptom looks like a logic bug in your provider/singleton. It's almost always resolution, a peer context split, and no amount of reading the component will reveal it. Go to first.
Reading a huge lockfile diff as noise. A one line dependency bump that churns hundreds of lockfile lines is signal: the resolution rippled. Waving it through in review is how latent breakage lands.
Assuming a green install means a working install. With the build script allowlist, a package can install cleanly and still be unbuilt. "It installed" answers a narrower question than you think.
Suspecting the network on a slow install. With a warm store, installs are link only. A slow install usually means a cold store or a cache key miss in CI, not the registry, check and your cache config before blaming bandwidth.

When to stop debugging.

Root causing is a means, not a virtue. A staff engineer knows when to stop digging and stabilize, and how to do it without burning the evidence.

Mitigate first when the blast radius is live. If a broken resolution is blocking a release or a deploy, your first duty is to restore a known good state, not to understand the failure. In pnpm terms, the fastest safe rollback is usually reverting to the last known good (and the matching package.json) and installing with. Because the lockfile encodes the whole resolved graph, checking out the previous one deterministically restores the exact tree that worked, a clean, complete rollback in a single revert. For an emergency transitive pin (a vulnerable or broken dep you can't wait for upstream), an overrides entry stabilizes now and buys time for the real fix later, treat it explicitly as temporary debt, not a solution.

Preserve evidence while you stabilize. Before you revert or reinstall, capture the state that will otherwise vanish: save the current (broken), the output of / for the offending package, and the exact error. The moment you re resolve, the broken graph is gone and with it your ability to root cause. The discipline is: snapshot, then stabilize, then investigate, never stabilize blind.

Know the stop condition. Stop root causing in the moment when (a) a mitigation is in place and verified, and (b) further digging no longer reduces user impact, only your curiosity. Reopen it as a follow up with the evidence you preserved, ideally with a gate or an allowlist/catalog change that makes the same failure impossible to reintroduce silently. The goal isn't just this fix; it's closing the door the bug walked through.

See also.
Tools, the instrument panel these moves reach for
Concepts ladder, the resolution model every bug traces back to
supply chain security, build script gating and lockfile integrity as defenses
monorepos, where bisection and catalogs live
cicd pipelines, and store caching as pipeline policy


Part 16. Tools.

pnpm: Tools.
The staff engineer's instrument panel for pnpm, the handful of commands and config surfaces that turn "the install is weird" into "here is exactly which layer lied to us."

Most people know pnpm as three verbs: install, add, run. That gets you through the day. What separates a staff engineer is knowing which instrument answers which question, so that when a monorepo install goes sideways at 4pm before a release you reach for instead of deleting node modules and praying. pnpm's whole design, the content addressable store, the symlinked non flat node modules, the lockfile that encodes the whole resolved graph, means the truth is always recorded somewhere. These are the tools that read it back to you.

The toolbox at a glance.

Core tools, deeply., the dependency archaeologist.

What it is. prints every path through the dependency graph that leads to a given package, from your top level declarations down to the transitive edge that dragged it in.

How a staff engineer actually uses it. The tutorial framing is "see who depends on lodash." The real use is diagnosing duplication and drift. When you see two copies of the same library resolved at different versions, the classic cause of "instanceof is lying" or "two React copies, hooks explode", tells you which dependency is pinning the old one. You're not asking "is it here"; you're asking "which of my dependencies is refusing to let it upgrade," because that's the one you'll need to bump, override, or file an issue against. In a workspace, run it filtered to the member that's misbehaving so you read that package's resolution, not the root's.

Power move. Combine it with the lockfile: when shows a surprising version, open and search the package name to see the exact resolved specifier and the peer context that produced a separate instance. The two together turn "why do I have three copies" into a precise list of the peer contexts pnpm created.

Blind spot. describes the graph as currently resolved. It cannot tell you what the graph would become after an upgrade, and it cannot see a phantom dependency, a package your code imports but never declared, precisely because that package has no declared path to explain. For phantom deps, the tool is a failing require/import, not why., the ground truth of the tree.

What it is. Prints the installed dependency tree. shows only your direct deps; higher depths walk transitively. scopes it to one workspace member.

How a staff engineer actually uses it. As a confirmation instrument, not an exploration one. After a pin, an override, or a catalog change, you don't trust that it worked, you run (optionally across the workspace) and read the resolved version back. The staff habit is "state the expected version out loud, then make the tool contradict you or agree." It's also how you audit a single member in a monorepo without the noise of the whole repo: gives you exactly that package's resolved reality.

Power move. on the one package that's misbehaving, diffed against the same command on a known good branch, localizes a resolution regression faster than reading the whole lockfile diff.

Blind spot. It shows the shape of the tree but not why an edge exists, for causation you need why. And because pnpm's node modules is symlinked into the virtual store, list reflects the logical graph, not the physical link layout on disk; if you suspect a broken symlink or a hoisting anomaly, list will look fine while the filesystem is the actual culprit.

The lockfile, read it, don't fear it.

What it is. A YAML record of the entire resolved dependency graph: exact versions, integrity hashes, the peer contexts that produced distinct instances, and the resolution settings in force. It is the contract between your source and the node modules any machine will produce.

How a staff engineer actually uses it. You read lockfile diffs in code review the way you read code. A PR that claims "bump one dep" but shows two hundred lines of lockfile churn is telling you the resolution rippled, maybe a shared peer moved, maybe a range widened. That's a signal, not noise. The staff move is to treat an unexplained lockfile diff as a defect until proven benign, because that is exactly how "latest compatible" breakage sneaks into a project between two green CI runs.

Power move. When a bug reproduces on one machine and not another, the lockfile between the two checkouts (or between the branch and main). Because the lockfile encodes the whole resolved graph and not just top level pins, that diff is frequently the entire root cause, handed to you before you've opened a single source file.

Blind spot. The lockfile records what was resolved, not whether it's correct for your intent. A lockfile can be perfectly internally consistent and still pin a vulnerable transitive version, or reflect an override you forgot you added. It's an honest mirror, not a judge., the shared foundation.

What it is. prints the location of the global content addressable store; checks whether the files linked into your project still match their recorded hashes; removes store entries no longer referenced by any project.

How a staff engineer actually uses it. Two situations. First, disk forensics: when someone reports "pnpm is using 40GB," you check whether that's the store (shared, expected, prunable) or duplicated project copies (a or reflink fallback problem). Second, integrity: on a machine with flaky disk or an aborted install, distinguishes "the store is corrupt" from "my project's links are wrong," which are completely different fixes.

Power move. In CI, cache the directory reported by, keyed on the hash of. A cache hit means installs are link only, no network, no writes, reproducing local pnpm's speed on ephemeral runners. This is the single highest leverage CI change on a pnpm repo.

Blind spot. The store knows about files by content hash. It has no notion of your project's dependency intent, your lockfile, or which version "should" be installed. A healthy store tells you nothing about whether your resolution is right, only that the bytes it holds are intact.

and the pnpm field, the standing rules.

What it is. Two config surfaces. holds install time settings (strictness, peer behavior, mode, hoist patterns, offline preferences). The pnpm field in package.json holds pnpm specific policy: overrides, onlyBuiltDependencies (the build script allowlist), peer dependency rules.

How a staff engineer actually uses it. This is where you encode decisions so they don't get relitigated per developer. Whether peers auto install, whether a stubborn tool gets a hoist pattern, which dependencies are permitted to run postinstall scripts, these belong in committed config, not in each engineer's head. The build script allowlist in particular is a supply chain control (see supply chain security): pnpm gates arbitrary code execution from postinstall behind explicit approval, and the staff move is to approve the specific package, never to disable the safeguard globally.

Power move. When onboarding a tool that assumes a flat node modules, prefer a targeted hoist pattern over flipping the whole repo to. You keep strictness (and its phantom dependency protection) everywhere except the one place the tool demands otherwise, and the config documents exactly why.

Blind spot. Config expresses policy, not outcome. can declare, but only / the lockfile confirm the peer actually resolved the way you meant. Never assume a setting worked; verify it downstream.

vs, installed vs ephemeral.

What it is. runs a binary already installed in the project (pnpm puts package entries on PATH for you). fetches a package on demand, runs it once, and discards it, nothing lands in your package.json or lockfile.

How a staff engineer actually uses it. The distinction is about reproducibility surface. Anything that runs in CI or that a teammate must be able to reproduce belongs as a real devDependency invoked with (or the bare script shortcut), because its version is then pinned in the lockfile. is for genuinely one off, throwaway work, scaffolding a spike, running a migration tool once, where pinning would be noise. The failure mode is dlx in a build script: now your build depends on "latest" of a tool, resolved fresh every run, and you've reintroduced exactly the non determinism the lockfile exists to kill.

Power move. Grep your scripts and CI config for dlx. Every occurrence in an automated path is a latent reproducibility bug; convert it to a pinned devDependency.

Blind spot. Neither command tells you whether the version it ran is the one you wanted, exec runs whatever the lockfile resolved, dlx runs whatever the registry served today. For version certainty you're back to the lockfile.

Choosing under pressure.

"An unexpected package / a duplicate version is installed." Start with to find who pulled it and whether multiple peer contexts split it. Confirm the exact resolved versions in. Only then decide between a version bump, a alignment, or an overrides pin.

"It works on my machine but not in CI (or vice versa)." Don't debug the code first. Diff between the two environments, and run locally, if it fails, your lockfile is out of sync with package.json and CI is resolving something different. The environment gap is usually resolution, not logic.

"node modules looks corrupt / a symlink is broken / disk is exploding." Go to the store layer, not the project. for integrity, to separate shared store usage from duplicated copies. Reinstalling blindly wastes the evidence.

"Recursive command is slow or building the wrong things in the monorepo." Reach for before anything else: to build a package and its dependents, to build only what changed. pnpm's topological ordering is automatic; your job is to cut the set down to the affected slice (see L08).

Setup that pays rent.

The staff principle: the incident is not the time to add instrumentation. Configure these before you need them, so the tools above have something to read when things break.
Corepack pin the pnpm version. Set packageManager in package.json and enable Corepack. This makes "which pnpm version resolved this" a non question across every developer and every CI run, you eliminate an entire class of "works for me" before it starts.
in CI, always. It converts a lockfile mismatch from a silent re resolve into a hard failure. Without it, CI can quietly install a different tree than the one in code review, and you learn about it in production instead of in the pipeline (see L05 and cicd pipelines).
Cache the pnpm store in CI, keyed on the lockfile hash. Do this on day one, not when installs get slow. tells you what to cache; the lockfile hash is the correct cache key because it changes exactly when the resolved graph changes.
Commit the build script allowlist deliberately. Decide up front which dependencies may run lifecycle scripts (onlyBuiltDependencies) so a new malicious postinstall in the tree can't execute without a reviewed change. This is cheap now and priceless during a supply chain scare.
Adopt catalogs early in a monorepo. Centralizing shared versions in via means the next security bump is a one line change, not a twenty file sweep, you've pre built the lever you'll want under pressure (see L09).
Standardize strictness in committed. Lock in the peer and hoist behavior so every clone installs the same way. A per developer strictness drift is a bug factory; making it repo policy means the phantom dependency protection actually protects everyone.

See also.
Debugging at Staff Level, the playbook for when these instruments show something wrong
Concepts ladder, the model these tools operate on
monorepos, the workspace patterns and catalogs serve
supply chain security, why the build script allowlist and lockfile integrity matter
nodejs, the resolution model underneath pnpm's non flat layout


Part 17. Dictionary.

pnpm, Fast, Disk Efficient Package Manager: Dictionary.
Exhaustive alphabetical glossary of pnpm terms of art. Entries are written for clarity; where version specific behavior may have changed, verify against the current pnpm docs.

A.

auto install peers
A configuration setting ( in ) that tells pnpm to automatically add missing peer dependencies to the installation, rather than warning about them. When enabled, pnpm resolves and installs peers silently; when disabled (the default in stricter configs), it warns and you must declare the peer yourself.

auto install peers (workspace behavior)
In a monorepo, auto installed peers are typically added at the workspace root so they are available across members, rather than duplicated per package. This keeps the lockfile predictable and avoids version conflicts between workspace members.

B.

build script approval
pnpm's opt in security mechanism that requires explicit allowlisting of packages permitted to run lifecycle scripts (install, preinstall, postinstall, etc.) during. Packages not on the allowlist have their build scripts silently skipped. This prevents supply chain attacks from malicious postinstall hooks. Configured via pnpm.onlyBuiltDependencies or pnpm.onlyBuiltDependenciesFile in package.json, or onlyBuiltDependencies in.

C.

catalog
A named set of package version constraints defined in under the (or ) key, allowing multiple workspace members to reference the same version specification by name rather than repeating it. Think of it as a shared "approved versions" list. Example.

catalog protocol
The dependency specifier syntax (or just for the default catalog) used in a workspace member's package.json to reference a version from the workspace catalog. At install time pnpm resolves it to the pinned version in the catalog. Example.

content addressable store
pnpm's central on disk cache where every package file is stored exactly once, keyed by the hash of its content rather than by package name or version. Two different packages that happen to ship the same file share a single copy on disk. This is the core mechanism behind pnpm's disk efficiency.

Corepack
A Node.js built in tool (shipped with Node.js since v16) that manages package manager binaries, npm, yarn, and pnpm, based on the packageManager field in package.json. Using Corepack means you don't install pnpm globally yourself; Corepack downloads and pins the exact version declared in your project, ensuring everyone on a team uses the same pnpm release.

D.

dependencies
The dependencies field in package.json listing packages required at runtime in production. pnpm installs these for both development and production builds unless is specified, which excludes devDependencies.

devDependencies
Packages listed under devDependencies in package.json that are only needed during development, testing, or building, not at runtime. pnpm skips them when you run. Examples: test frameworks, bundlers, TypeScript.pnpm directory
The hidden directory inside that forms pnpm's virtual store. It contains the actual installed package files (via hard links or reflinks to the content addressable store), organized in a flat layout keyed by. Packages in node modules at the project root are only symlinks into this directory.

F.

filter
A CLI flag used with recursive or workspace aware pnpm commands to target a subset of workspace members. Supports package name globs, directory patterns, git based changed sets, and dependency graph traversal ( means pkg and all packages that depend on it). See also: filtering, recursive command.

filtering
The general capability of scoping pnpm workspace commands to a subset of packages using. Filtering lets you run scripts, install, or publish only for the packages relevant to your current work, rather than the entire monorepo. Powered by pnpm's internal dependency graph of workspace members.

frozen lockfile
A mode ( flag, or environment automatically enabling it in some versions) where pnpm refuses to update and fails if the lockfile is out of sync with package.json. Used in CI pipelines to guarantee that installs are exactly reproducible and no one accidentally lands a lockfile drift.

G.

ghost dependency
See phantom dependency.

H.

hard link
A filesystem level mechanism where two directory entries point to the same inode (the same underlying data on disk). pnpm uses hard links to wire files from the content addressable store into each project's virtual store without copying data. On most operating systems, hard links work only within the same filesystem/volume, which is why the pnpm store must reside on the same drive as the project.

hoist pattern
A configuration value ( in ) that controls which packages are hoisted to the root node modules when hoisting is enabled. Accepts glob patterns. Example: hoists all eslint related packages. Narrowing the hoist pattern limits phantom dependency exposure while still making certain tools discoverable at the root.

hoisted mode
A configuration where pnpm installs packages into a flat node modules structure similar to npm/yarn classic, all dependencies end up at the project root rather than nested by package. This mode sacrifices pnpm's strict isolation guarantees but maximizes compatibility with tools that scan node modules directly. See also: isolated mode, shamefully hoist.

I.

ignored build scripts
Packages whose lifecycle scripts (install, postinstall, etc.) are blocked from running, either because is active and the package is not allowlisted, or because ignoredBuiltDependencies lists them explicitly in or package.json. pnpm installs the package files but does not execute its scripts.

integrity hash
A cryptographic checksum (typically SHA 512, encoded as a Subresource Integrity string like ) stored in for each downloaded package tarball. On install, pnpm recomputes the hash and rejects the tarball if it doesn't match, preventing tampered or corrupted packages from being installed silently.

isolated mode
The default configuration where each package only has access to its explicitly declared dependencies. pnpm achieves this by placing only symlinks for direct dependencies inside each package's node modules, and keeping all actual files in the virtual store. Packages cannot accidentally reach transitive dependencies they didn't declare.

L.

lifecycle scripts
Shell scripts attached to npm style events in package.json, preinstall, install, postinstall, prepare, prepublish, prepublishOnly, and others. pnpm runs them during install, build, and publish phases. pnpm's build script approval system controls which packages are permitted to run lifecycle scripts, unlike npm which runs them unconditionally.

lockfile
See pnpm lock.yaml.

M.

monorepo
A single Git repository containing multiple related packages or applications managed together. pnpm has first class monorepo support via workspaces, allowing shared dependencies, cross package references with the workspace protocol, catalogs, and recursive commands. See also: workspace, pnpm workspace.yaml.

N.

node linker
The configuration key ( in ) that controls how pnpm lays out packages on disk. The three supported values are isolated (default, symlink based, strict), hoisted (flat node modules like npm), and pnp (Plug'n'Play, zero installs). Choosing the right linker balances strictness against tooling compatibility.

node modules
The standard directory where Node.js resolves packages. Under pnpm's default isolated mode, the root node modules contains only symlinks to the virtual store, not actual package files. This structure enforces dependency isolation and prevents phantom dependencies while remaining transparent to Node.js's module resolution.

non flat node modules
pnpm's default layout where node modules is not a flat directory of all transitive packages, but instead a two level structure: symlinks at the root for direct dependencies, with each package's own transitive dependencies nested under. Contrast with the flat layout produced by npm or yarn classic, where every transitive dependency is hoisted to the root.

O.

optionalDependencies
Packages listed in optionalDependencies in package.json that pnpm will attempt to install but will not fail the overall install if they cannot be resolved or built (e.g., a native binary that doesn't compile on the current OS). pnpm records them in the lockfile and installs them when possible.

overrides
A pnpm.overrides field in package.json (analogous to npm's overrides or yarn's resolutions) that forces specific versions of transitive dependencies regardless of what upstream packages request. Used to patch security vulnerabilities or resolve conflicting version requirements across the dependency tree. Example.

P.

package cache
The content addressable store on disk that pnpm populates the first time a package version is downloaded. Subsequent installs of the same package, across projects or across time, reuse cached data via hard links or reflinks instead of re downloading. The cache persists across projects globally, so a package installed in Project A is instantly available to Project B.

patched dependency
A package that has been modified locally via and whose changes are tracked in a patch file stored in the repository. pnpm applies the patch automatically on every install. The patch file path is recorded in pnpm.patchedDependencies in package.json.

peer dependency resolution
The process by which pnpm figures out which installed version of a peer dependency to associate with each package that declares it. pnpm creates multiple virtual instances of a package if different consumers require different peer dependency versions, a technique called "peer dependency deduplication by instantiation." This avoids the silent version mismatches that flat hoisting causes.

peerDependencies
Packages listed in peerDependencies that a package expects to be provided by the consuming application, not installed itself. For example, a React component library declares react as a peer dependency so it uses the same React instance as the host app. pnpm warns (or errors, depending on config) when peers are missing or version incompatible.

phantom dependency
A package that a project's code imports but that is not declared in the project's own package.json. It works only because a hoisting based package manager (npm, yarn classic) placed it in the root node modules as a side effect of some other package depending on it. pnpm's isolated mode eliminates phantom dependencies by design: if you didn't declare it, your code can't resolve it.

pnpm catalog
See catalog.

pnpm create
A command that scaffolds a new project using a starter package without permanently installing it. Equivalent to or. Example: fetches, runs it, and discards it. The created project is then a standalone directory you can manage with pnpm.

pnpm deploy
A command that copies a workspace member and all its production dependencies into a self contained output directory suitable for deployment (e.g., into a Docker image). The output directory contains a flat node modules with only runtime dependencies, no workspace symlinks, making it portable outside the monorepo. See also: pruned artifact.

pnpm dlx
("Download and eXecute") Fetches a package on demand, runs its binary, then discards it, similar to npx but using pnpm's store. No global install required. Example. Useful for one off CLI tools or project generators.

pnpm exec
Runs a binary from the project's local (i.e., a locally installed CLI) without needing to wrap it in an npm script. Example. Similar to npx with a locally resolved binary, but without any remote package fetching.

pnpm field
The pnpm key in package.json used to configure pnpm specific behavior at the package level. Common sub keys include overrides, patchedDependencies, onlyBuiltDependencies, and ignoredBuiltDependencies. This keeps pnpm configuration co located with the package manifest rather than scattered across.

pnpm patch
A command  that extracts a package from the store into a temporary editable directory, lets you modify it, then  generates a file and registers it in pnpm.patchedDependencies. Every subsequent re applies the patch. Allows vendoring fixes for upstream bugs without forking the package.

pnpm lock.yaml
The lockfile generated by pnpm that records the exact resolved version, registry URL, and integrity hash of every package in the dependency tree. Committing this file to source control ensures that every developer and CI run installs identical dependency trees. pnpm's lockfile format is YAML (not JSON like npm's) and is human diffable. See also: frozen lockfile, integrity hash.

pnpm workspace.yaml
The configuration file at the monorepo root that declares the workspace. The packages key lists glob patterns identifying which directories are workspace members. Optionally includes a key for shared version constraints. Example.

pruned artifact
The output of, a directory containing only the files needed to run a specific workspace member in production, with its transitive runtime dependencies resolved and written as a standalone node modules. Avoids shipping the entire monorepo or dev tooling into a production container.

publish rewriting
The process pnpm performs when you run: it rewrites protocol specifiers in dependencies to their resolved concrete version numbers before publishing to a registry. This ensures that the published package is consumable by projects that are not using pnpm workspaces.

R.

recursive command
A pnpm command prefixed with (or ) that runs across all workspace members, respecting topological order. Example: builds every package in dependency order. Can be combined with to scope the set of targeted packages. See also: topological ordering, filtering.

reflink
A copy on write filesystem operation available on some filesystems (like Btrfs or APFS on macOS) where a "copy" of a file shares the underlying disk blocks with the original until one of them is written. pnpm uses reflinks where the filesystem supports them as an alternative to hard links, they allow the store and the project node modules to be on different mount points while still avoiding data duplication.

registry
The package server pnpm fetches packages from, by default the public npm registry at. Configurable in via. Private registries (Verdaccio, Artifactory, GitHub Packages, etc.) can be configured per scope.

reproducible install
An install that produces the same node modules result regardless of when or where it is run, given the same lockfile. pnpm achieves this through the lockfile's pinned versions and integrity hashes, plus in CI. Reproducibility eliminates "works on my machine" dependency issues.

resolved dependency graph
The fully computed tree (actually a directed acyclic graph) of all packages and their versions that pnpm determines must be installed to satisfy the entire set of declared dependencies, dev dependencies, peer dependencies, and overrides. pnpm stores this graph in so it doesn't need to be recomputed on every install.

S.

semver range
A version specifier following the Semantic Versioning specification that describes an acceptable range of versions rather than a single pinned version. Examples: (any 18.x.x), (any 4.17.x). pnpm resolves semver ranges against the registry to find the best matching version and pins the result in.

shamefully hoist
A configuration flag ( in ) that makes pnpm hoist all packages to the root node modules as flat as npm does, enabling phantom dependencies. Named deliberately to discourage use; it exists as an escape hatch for projects that cannot yet be migrated to strict isolation (e.g., legacy tools that expect a flat node modules). Prefer fixing the root cause over enabling this flag long term.

store path
The filesystem path where pnpm's content addressable store lives. Defaults to a location inside the user's home directory (e.g., on Linux, on macOS). Configurable via in. The store should reside on the same drive as your projects so hard links work without data copying.

store prune
The operation that scans the content addressable store and removes any package files that are no longer referenced by any installed project. Over time the store accumulates old versions of packages; pruning recovers that disk space. Safe to run any time; pnpm will re download removed packages if a future install needs them.

symlink
A filesystem pointer (symbolic link) that redirects from one path to another. pnpm uses symlinks to wire packages from the virtual store into the project's node modules root and into each package's own node modules. A symlink consumes nearly no disk space and lets Node.js resolve packages through standard node modules lookups without copying files.

T.

topological ordering
The execution order for recursive workspace commands where dependencies are built before the packages that depend on them. If package A depends on package B (both in the workspace), pnpm runs build in B first, then A. This guarantees correct build order in monorepos without manual sequencing. pnpm computes the order from the resolved workspace dependency graph.

transitive dependency
A package that is not directly listed in your package.json but is required by one of your direct dependencies (or by a dependency of a dependency, and so on). In npm's flat model, transitive dependencies appear in the root node modules and can be accidentally imported. In pnpm's isolated mode, transitive dependencies are installed but not directly accessible to your code unless you declare them yourself.

V.

virtual store
The directory inside node modules that holds the actual installed package contents (via hard links from the content addressable store), organized as. Everything else in node modules is symlinks pointing into the virtual store. The virtual store is pnpm's mechanism for providing isolated, deduplicated dependency trees without copying files.

W.

workspace
A collection of packages managed together in a single repository under pnpm. Declared via. Workspace members can reference each other with the protocol, share catalog version pins, and be acted on together via recursive or filtered commands. See also: monorepo, workspace protocol.

workspace member
An individual package directory matched by the glob patterns in. Each member has its own package.json, may declare dependencies on other workspace members via the protocol, and can be targeted independently via.

workspace protocol
The dependency specifier (or, or a specific version like ) used in a workspace member's package.json to declare a dependency on another package in the same monorepo. At install time pnpm resolves it to the local member; at publish time pnpm rewrites it to the concrete version. This prevents accidentally depending on the npm published version of a sibling package during development.

workspace root
The top level directory of a monorepo that contains and typically a root level package.json for shared tooling (linters, TypeScript config, etc.). The workspace root is not necessarily a published package; it commonly uses to prevent accidental publishing. Root level dependencies are available to all workspace members.

Z.

zero install
A workflow (more associated with Yarn PnP but sometimes referenced in pnpm contexts) where the package store or install artifacts are committed to source control so that is never required after cloning. pnpm does not natively support zero install in the same way as Yarn PnP; its equivalent approach would be committing the store or using offline mirrors. Verify current pnpm docs for the recommended offline strategy.
