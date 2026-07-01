# The Symlinked node_modules and No Phantom Dependencies
> **The strictest shelf in the room**: pnpm only shows you the packages you actually declared — and that strictness catches bugs other managers silently hide.

**Tier:** Novice  ·  **Lesson handle:** Import a package your project never declared, watch it fail under pnpm, then add it to package.json and watch it resolve — and explain why the same code "worked" under npm.

---

## Intuition

Imagine a library. npm and Yarn (classic) run it like a big open warehouse floor: every book ever ordered by anyone in the building gets dumped onto one giant set of shelves, and anyone can grab any book at any time regardless of who ordered it. The system works day-to-day, but it has a hidden flaw: you might accidentally depend on a book that only showed up because a *coworker* ordered it. The day your coworker stops using that book, your project breaks — even though you never changed anything.

pnpm runs the library completely differently. It gives each tenant (each package) their own locked reading room with shelves stocked only from the books they personally ordered. If you want a book, you have to put it on your own requisition form (your `package.json`). The books themselves still live in the central warehouse (the content-addressable store from L03), but each reading room's shelves hold only *pointers* (symlinks) to the specific books on that tenant's list.

Those pointers are the symlinks. The reading rooms are the per-package directories inside `node_modules/.pnpm`. The requisition form is `package.json`. And the books you sneak from a coworker's shelf without ordering them yourself are **phantom dependencies** — the silent bug that pnpm refuses to allow.

This is pnpm's defining architectural decision, and everything else in this lesson flows from it.

---

## What's actually happening

### The flat layout npm creates

When you run `npm install` on a project that depends on `express`, npm does something historically unusual: it puts not just `express` into `node_modules`, but also every one of express's transitive dependencies — `accepts`, `body-parser`, `debug`, `depd`, and so on — directly into your project's top-level `node_modules`. This is called **hoisting**.

Your `node_modules` directory ends up looking roughly like:

```
node_modules/
  express/
  accepts/
  body-parser/
  debug/          ← express's dependency, hoisted to your root
  depd/           ← express's dependency, hoisted to your root
  ...
```

Node.js's module resolution algorithm walks up directory trees looking for `node_modules` folders. So when your application code does `require('debug')`, Node starts at the current file, looks for `node_modules/debug`, doesn't find it, walks up to the project root, finds `node_modules/debug` (the one that was hoisted there for express's benefit), and silently resolves it. Your code runs. No error.

But `debug` was never in your `package.json`. If you upgrade express and express drops its dependency on `debug`, or pins it to a breaking version, your code silently breaks. You shipped an invisible dependency.

### The pnpm layout

pnpm uses a two-level structure:

**Level 1 — the virtual store at `node_modules/.pnpm`**

Every package in your dependency graph, including all transitives, gets its own directory here named `<package>@<version>`. Inside each of those directories is a `node_modules` subdirectory containing exactly what that package declared:

```
node_modules/
  .pnpm/
    express@4.18.2/
      node_modules/
        express/       ← the actual express files (hard-linked from the store)
        accepts/       ← express's dep, lives here, next to express
        body-parser/   ← express's dep, lives here
        debug/         ← express's dep, lives here, NOT at your root
        ...
    debug@4.3.4/
      node_modules/
        debug/         ← the actual debug files
        ms/            ← debug's own dep
```

**Level 2 — symlinks in `node_modules` for declared packages only**

Your top-level `node_modules` gets symlinks only for the packages you declared in your `package.json`:

```
node_modules/
  .pnpm/             ← real directory, the virtual store
  express -> .pnpm/express@4.18.2/node_modules/express
             ← symlink for YOUR declared dependency
```

Notice what is absent: `debug` does not appear as a symlink at the root level. It exists in the store and in the `.pnpm` virtual store, but your code cannot reach it directly.

### How Node resolution still works through the symlinks

You might worry: if `express` is actually a symlink, how does express's own internal code `require('debug')` work?

Node resolves symlinks before walking up the directory tree. When express internally requires `debug`, Node sees that the real location of express is `.pnpm/express@4.18.2/node_modules/express/`. It looks for `node_modules/debug` there, walks up one level to `.pnpm/express@4.18.2/node_modules/`, and finds `debug` right there. Resolution succeeds.

From express's point of view, it has a perfectly normal `node_modules` directory next to it containing exactly its declared dependencies. From your project's point of view, only what you declared appears at the root level.

The symlink creates the bridge between your declared dependency and its real location in the virtual store. The virtual store creates isolation between packages' transitive dependency sets.

### What a phantom dependency is, precisely

A **phantom dependency** (also called a **ghost dependency**) is any package your source code imports but that does not appear in your `package.json` (under `dependencies`, `devDependencies`, or `optionalDependencies`). You are relying on the fact that some other package pulled it into `node_modules` as a transitive dependency and the package manager hoisted it within reach.

Under npm and classic Yarn, phantoms are almost invisible. Your code runs fine locally, often for months or years, until:

- A transitive dependency gets updated and no longer pulls in the phantom
- The direct dependency that brought the phantom in gets removed
- You move to a different environment where the hoisting order produces a different structure
- Your CI runs a clean install and the hoisting lottery lands differently

Under pnpm, phantoms fail immediately and loudly:

```
Cannot find module 'debug'
Require stack:
- /your-project/src/index.js
```

This is not pnpm being obstinate. This is pnpm surfacing a bug that was always there.

### The node-linker modes

pnpm supports multiple node module layout strategies via the `node-linker` configuration option:

- **`isolated`** (the default, described above): the symlink + virtual store layout. Strict, fast, disk-efficient.
- **`hoisted`**: tells pnpm to produce a flat layout similar to npm. All transitive packages are hoisted to the root. Useful as a migration aid or when a tool refuses to follow symlinks, but it gives up pnpm's phantom-dependency protection.
- **`pnp`**: Plug'n'Play mode (Yarn-style). No `node_modules` directory at all; resolution is handled by a generated resolution map. Strictest of all, but requires framework support.

For greenfield projects, stay on `isolated`. Only reach for `hoisted` when you have a specific third-party tool that breaks under symlinks, and treat it as a temporary measure while you file a bug upstream.

---

## The workflow (copy this)

This is the hands-on procedure that makes the lesson concrete. Do every step. The failure in step 4 is the point.

**Prerequisites:** pnpm installed (see L01). A terminal. Node.js available.

**Step 1 — Create a fresh project**

```bash
mkdir phantom-lab && cd phantom-lab
pnpm init
```

Accept all defaults. You now have a bare `package.json` with no dependencies.

**Step 2 — Install one real dependency**

Install `express`. This will pull in `debug` as one of express's transitive dependencies.

```bash
pnpm add express
```

Wait for the install to finish.

**Step 3 — Inspect the node_modules layout**

Look at the root `node_modules`:

```bash
ls node_modules
```

You should see `express` and `.pnpm` — and very little else. Notice `debug` is not there at the root level.

Now look inside the virtual store:

```bash
ls node_modules/.pnpm
```

You will see a long list of `package@version` directories — every transitive dependency express needs. Find the one for `debug`. It exists. It is just not surfaced to your project root.

Verify the symlink for express:

```bash
ls -la node_modules/express
```

On Unix-like systems (including Git Bash / WSL on Windows) you will see it is a symlink pointing into `.pnpm`. On Windows with native pnpm, junction points serve the same purpose.

**Step 4 — Write code that uses the phantom**

Create `src/index.js`:

```javascript
// We never declared 'debug' in package.json.
// We're relying on express having pulled it in.
const debug = require('debug');
const app = debug('myapp');
app('starting up');
console.log('ran successfully');
```

Run it:

```bash
node src/index.js
```

You should see an error like:

```
Error: Cannot find module 'debug'
```

**This is the lesson.** pnpm's layout made a latent phantom-dependency bug immediately visible. Under npm, this same file would have run without error because `debug` would have been hoisted to your root `node_modules`.

**Step 5 — Fix it the right way**

Add `debug` to your declared dependencies:

```bash
pnpm add debug
```

Run again:

```bash
node src/index.js
```

It works now. And more importantly, it will keep working even if express drops its own dependency on debug in a future version, because your project now owns that declaration explicitly.

**Step 6 — Observe what changed in node_modules**

```bash
ls node_modules
```

Now you will see a symlink for `debug` at the root level, next to `express`. pnpm created it because you declared it. Both symlinks point into the `.pnpm` virtual store, where a single copy of each file lives.

**Step 7 — (Optional) See what hoisted mode looks like**

Create a `.npmrc` file in the project root:

```
node-linker=hoisted
```

Delete `node_modules` and reinstall:

```bash
rm -rf node_modules
pnpm install
ls node_modules
```

You will now see a flat, npm-like layout with debug hoisted to the root — and your phantom code would run again. Then delete `.npmrc` and reinstall to return to isolated mode. This comparison concretely illustrates why `node-linker=hoisted` trades away the safety net.

---

## Produce the artifact

After completing the workflow, you should be able to produce and explain the following annotated directory tree. Fill in the `[?]` placeholders based on what you actually observed on disk:

```
phantom-lab/
  package.json          ← declares: express, debug (after step 5)
  node_modules/
    .pnpm/              ← virtual store; one dir per package@version
      express@[?]/
        node_modules/
          express/      ← hard-linked from content-addressable store
          accepts/      ← express's dep; isolated here, not hoisted
          debug/        ← express's dep; isolated here, not hoisted
          ...
      debug@[?]/
        node_modules/
          debug/        ← hard-linked from content-addressable store
          ms/           ← debug's dep
    express             ← symlink → .pnpm/express@[?]/node_modules/express
    debug               ← symlink → .pnpm/debug@[?]/node_modules/debug
                           (appeared AFTER you ran pnpm add debug)
```

Write a one-paragraph explanation (in your own words, without looking at this guide) of:

1. Why `node src/index.js` failed before you ran `pnpm add debug`.
2. Why the same file would have succeeded under npm without that declaration.
3. What the symlink at `node_modules/debug` represents after the fix.

If you can write that paragraph fluently, you own this lesson.

---

## Pitfalls

### Pitfall 1 — "It worked in production, it must be fine"

**What happens:** You push code that requires an undeclared package. CI uses npm or classic Yarn, hoisting lands in your favor, tests pass, deploy succeeds. Six months later the parent package removes or upgrades the transitive dep and you get a production crash with no local reproduction path.

**The fix:** Treat phantom dependencies as bugs regardless of whether they currently fail. pnpm's error is a gift; don't suppress it with `node-linker=hoisted`.

---

### Pitfall 2 — Setting node-linker=hoisted to "fix" symlink errors

**What happens:** A tool (a bundler plugin, an IDE integration, an older CLI) doesn't follow symlinks correctly and throws confusing errors. The quickest fix looks like adding `node-linker=hoisted` to `.npmrc`.

**The fix:** Check whether the tool has a newer version or a configuration flag for symlink support. Hoisted mode should be a temporary bridge. File an issue upstream. The broader ecosystem has been steadily improving symlink handling as pnpm grows in adoption.

---

### Pitfall 3 — Confusing the virtual store with the content-addressable store

**What happens:** You see `.pnpm/express@4.18.2/node_modules/express/` and think those are the real files. You wonder why disk usage looks high.

**The fix:** The files inside `.pnpm/...` are hard-linked from the global content-addressable store (typically `~/.pnpm-store` or `~/.local/share/pnpm/store`). They are not copies. The virtual store is a layout of hard links and symlinks. The real single-copy storage is in the global store, covered in L03.

---

### Pitfall 4 — Forgetting to declare packages used only in scripts or config files

**What happens:** You use `require('dotenv')` only in a startup script that isn't covered by tests. It works under npm because dotenv is hoisted from some other package. Under pnpm it fails at runtime, not at install time — you only discover it in staging.

**The fix:** Audit all `require()` and `import` statements in your project, including config files, scripts directories, and test helpers. Each module name must appear in your `package.json`. Tools like `depcheck` can automate this audit.

---

### Pitfall 5 — Treating .pnpm as a place to manually edit things

**What happens:** A developer inspects `.pnpm`, gets curious, edits a file in there, and is confused when subsequent `pnpm install` runs overwrite or ignore the change.

**The fix:** Never manually edit anything inside `node_modules/.pnpm`. It is managed entirely by pnpm. If you need to patch a package, use `pnpm patch` (covered later in the curriculum) which creates a proper, committed patch file.

---

### Pitfall 6 — Windows and symlink permissions

**What happens:** On Windows, creating symlinks requires either Developer Mode enabled or elevated (Administrator) privileges. Without this, pnpm may fall back to directory junctions or produce errors, depending on the version and configuration.

**The fix:** Enable Windows Developer Mode (Settings > For Developers > Developer Mode) to allow symlink creation without elevation. pnpm's documentation covers Windows-specific guidance; check current docs for the recommended setup. This is a one-time system configuration.

---

### Pitfall 7 — Monorepo packages accidentally depending on phantom siblings

**What happens:** In a workspace with packages A, B, and C, package A imports from package B without B being declared in A's `package.json`. In a flat layout this silently works because workspace hoisting puts B's exports within reach. Under pnpm's isolated layout it fails.

**The fix:** Declare workspace dependencies explicitly using the `workspace:` protocol (covered in L07). This is more work to set up correctly, but it makes inter-package dependency relationships explicit, auditable, and correctly reflected in published packages.

---

## Terms used

**Phantom dependency (ghost dependency)**
A package that your source code imports but that you did not declare in your `package.json`. You are implicitly relying on a transitive dependency that another package pulled into `node_modules` for you. Invisible under flat layouts; an immediate error under pnpm's isolated layout.

**Flat layout (hoisted layout)**
The `node_modules` structure produced by npm and classic Yarn. All packages in the dependency tree — direct and transitive — are hoisted to the root `node_modules`, making them reachable by any file in the project regardless of declaration.

**Virtual store**
The `node_modules/.pnpm` directory pnpm manages. Contains one subdirectory per `package@version` in the full dependency graph. Each subdirectory holds hard links to the content-addressable store plus a `node_modules` subfolder containing only that package's own declared dependencies (either as hard links or further symlinks). This is where package isolation lives.

**Symlink (symbolic link)**
A filesystem entry that acts as a pointer to another location. pnpm places symlinks in `node_modules/<pkg-name>` pointing into the virtual store. Node.js resolves through symlinks, so from Node's perspective the package is reachable — but only if the symlink exists, which only happens for declared dependencies.

**Hard link**
A filesystem entry that points directly to the same inode as another file. Both names refer to the same underlying data; deleting one leaves the other intact. pnpm uses hard links from the virtual store into the content-addressable store so files are not copied but still appear in place. (Covered in depth in L03.)

**Content-addressable store**
pnpm's global on-disk cache, typically at `~/.local/share/pnpm/store` on Linux/macOS. Every file from every package version pnpm has ever installed lives here exactly once, addressed by its content hash. The virtual store is populated from here via hard links. (Covered in L03.)

**node-linker**
A pnpm configuration option (set in `.npmrc` or `pnpm-workspace.yaml`) that controls the node_modules layout strategy. Values include `isolated` (the default: symlink tree), `hoisted` (npm-like flat layout), and `pnp` (Yarn Plug'n'Play). Check current pnpm documentation for available options and their behavior in your pnpm version.

**Module resolution**
Node.js's algorithm for finding a module given a `require()` or `import` path. It starts from the current file's directory and walks up the directory tree looking for `node_modules` folders, resolving symlinks along the way. pnpm's layout is specifically designed to work with this algorithm while enforcing declaration boundaries.

**Transitive dependency**
A package that your project depends on indirectly: your project depends on A, A depends on B, so B is a transitive dependency of your project. Under flat layouts, transitive dependencies are visible to your code. Under pnpm's isolated layout, they are not, by design.

**`depcheck`**
A third-party static analysis tool that scans your source files for `require()`/`import` statements and cross-references them against your `package.json`, reporting undeclared and unused dependencies. Useful for auditing phantom dependencies before migrating to pnpm.

---

## Going deeper

**Why this lesson matters for the rest of the curriculum**

The phantom-dependency discipline enforced by pnpm's layout is not just a correctness nicety — it is foundational to everything that comes next. The lockfile (L05) is only trustworthy if declarations are complete. Peer dependency handling (L06) only makes sense against a clean dependency graph. Workspace inter-package links (L07) require explicit declarations to function correctly in published packages.

Every rung above this one assumes you run in isolated mode with a clean `package.json`. Get that hygiene right here and the rest builds cleanly.

**What to look at next**

- The pnpm documentation page on "symlinked `node_modules` structure" — it has diagrams of the exact symlink paths and is worth bookmarking.
- The `depcheck` npm package — run it against an existing project you maintain under npm to get a concrete list of phantoms waiting to bite you.
- The `node-linker` option in the pnpm configuration reference — read the tradeoffs for each mode in the current docs.

**Bridge to L05 — The Lockfile and Reproducible Installs**

Now that you understand *what* pnpm installs (exactly what you declared, nothing more), L05 turns to the question of *which version* of each declared package gets installed — and how pnpm guarantees the same answer on every machine, every time, via the lockfile.

---

*L04 of 10 — pnpm: Fast, Disk-Efficient Package Manager*
