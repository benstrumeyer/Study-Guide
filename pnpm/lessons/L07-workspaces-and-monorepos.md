# Workspaces: Building a Monorepo
> **One repo, many packages**: pnpm workspaces wire multiple packages together with live local links, a shared store, and a single lockfile — without the overhead of publishing or manually symlinking anything.

**Tier:** Advanced  ·  **Lesson handle:** Create a workspace with at least two packages where one depends on the other via `workspace:*`, then run a build recursively across both and confirm the local link (not a registry download) is used.

---

## Intuition

Picture a large software company with five teams, each owning a library. Without coordination, every team publishes their library to npm, bumps versions by hand, waits for CI to publish, then tells the downstream team to update their `package.json`. It is slow, error-prone, and means you cannot test a cross-cutting change in a single step.

A monorepo collapses that cycle. All five packages live in one repository. When `packages/ui` depends on `packages/utils`, it does not go to the registry — it links directly to the source on disk. You edit `utils`, and `ui` sees the change immediately. You run one command at the root and build everything in the right order.

The analogy that sticks: a monorepo is like a city instead of a collection of isolated houses. Each house (package) has its own address and purpose, but they share infrastructure — the same water mains (the content-addressable store), the same road grid (the lockfile), and a zoning map that tells the city where every house is (the workspace manifest). When two residents want to share something, they walk next door — they do not order it from a warehouse on the other side of the country.

pnpm's implementation of this idea is clean and opinionated:

- A single `pnpm-workspace.yaml` at the root declares which directories are packages.
- Each package has its own `package.json` with its own name, version, and dependencies.
- Internal dependencies use the `workspace:` protocol instead of a version range, which tells pnpm "find this by name inside the workspace, do not download it."
- All external packages still flow through the same content-addressable store and hard-link system you learned in L03.
- One lockfile (`pnpm-lock.yaml`) at the root governs the entire graph.

---

## What's actually happening

### The workspace manifest

When pnpm finds a `pnpm-workspace.yaml` at the root of a project, it enters workspace mode. The file contains a `packages` key whose value is a list of glob patterns. Every directory matching those patterns is a **workspace member** (also called a **workspace package**).

```yaml
# pnpm-workspace.yaml
packages:
  - "packages/*"
  - "apps/*"
```

pnpm reads every matching directory, finds its `package.json`, and builds an in-memory map from package name to disk path. This map is consulted every time a dependency is resolved.

### The workspace: protocol

When a package in the workspace declares a dependency on another workspace member, it uses the `workspace:` protocol:

```json
{
  "dependencies": {
    "@myrepo/utils": "workspace:*"
  }
}
```

The `workspace:` prefix tells pnpm's resolver to skip the registry entirely and look in its internal name-to-path map. The part after the colon (`*`, `^`, `~`, or an exact version) controls what gets written into the lockfile and into `node_modules` during publishing — more on that shortly.

At install time, pnpm creates a symlink from the consuming package's `node_modules/@myrepo/utils` into the actual source directory of the `utils` package. This is a **live link**: if you change a source file in `utils`, the change is visible immediately to anything importing from `@myrepo/utils` — no rebuild or reinstall needed (though if you have a compile step, you still need to run it).

### How node_modules looks in a workspace

Each workspace member has its own `node_modules` containing symlinks to the packages it declared. External packages still go through the virtual store at the root (`node_modules/.pnpm`) and are hard-linked from the global content-addressable store. Internal packages get a symlink that points straight to the source directory.

```
my-monorepo/
  node_modules/
    .pnpm/                  ← virtual store for external deps
    @myrepo/
      utils -> ../../packages/utils   ← symlink if root depends on it
  packages/
    utils/
      src/
      package.json
      node_modules/
        lodash -> ../../../node_modules/.pnpm/lodash@.../node_modules/lodash
    app/
      src/
      package.json
      node_modules/
        @myrepo/
          utils -> ../../../packages/utils   ← live link to source
        lodash -> ../../../node_modules/.pnpm/lodash@.../node_modules/lodash
```

Notice that `lodash` is stored once in the virtual store but hard-linked into every package that needs it. No duplication. The workspace protocol replaces the "download from registry" step for internal packages with a symlink to the real directory.

### The shared lockfile

A workspace has exactly one `pnpm-lock.yaml` at the root. It records every external dependency across every member, deduplicated. If `packages/utils` and `packages/app` both need `lodash@^4`, the lockfile contains one entry for the resolved version and pnpm stores one physical copy in the global store. This is the same deduplication story from L03 and L05, now working across package boundaries automatically.

### The workspace root

The root of the monorepo has its own `package.json`. It typically does two things:

1. Declares tooling that belongs to the whole repo (TypeScript, ESLint, Prettier, testing frameworks, build tools).
2. Acts as a coordination point for scripts that run across the entire workspace.

The root `package.json` usually does **not** publish to npm. It is often marked `"private": true` to prevent accidental publishing.

### What `workspace:*` means at publish time

When you publish a package that declares `"workspace:*"` as a dependency, pnpm rewrites the specifier. It replaces `workspace:*` with the actual current version of that package as recorded in its `package.json`. So if `@myrepo/utils` is at version `1.2.0`, the published tarball for `@myrepo/app` will contain `"@myrepo/utils": "1.2.0"` (or `"^1.2.0"` if you used `workspace:^`). This means the workspace: protocol is purely a local-development convenience — the published artifact is valid for any consumer.

```json
// packages/app/package.json — in your source tree
{
  "dependencies": {
    "@myrepo/utils": "workspace:*"
  }
}
```

```json
// dist/package.json inside the tarball — after pnpm publish rewrites it
{
  "dependencies": {
    "@myrepo/utils": "1.2.0"
  }
}
```
*The live link only exists in your source tree; consumers who install from the registry get an ordinary pinned version.*

---

## The workflow (copy this)

### 1. Create the root directory and initialize it

```bash
mkdir my-monorepo && cd my-monorepo
pnpm init
```

Edit the generated `package.json` to mark it private:

```json
{
  "name": "my-monorepo",
  "private": true,
  "version": "0.0.0"
}
```

### 2. Create the workspace manifest

```bash
# pnpm-workspace.yaml at the root
cat > pnpm-workspace.yaml << 'EOF'
packages:
  - "packages/*"
EOF
```

### 3. Scaffold the member packages

```bash
mkdir -p packages/utils packages/app
```

**packages/utils/package.json**

```json
{
  "name": "@myrepo/utils",
  "version": "1.0.0",
  "main": "src/index.js",
  "scripts": {
    "build": "echo 'building utils...' && node -e \"require('fs').mkdirSync('dist',{recursive:true});require('fs').writeFileSync('dist/index.js', require('fs').readFileSync('src/index.js'))\""
  }
}
```

**packages/utils/src/index.js**

```js
// packages/utils/src/index.js
function greet(name) {
  return `Hello from utils, ${name}!`;
}

module.exports = { greet };
```

**packages/app/package.json**

```json
{
  "name": "@myrepo/app",
  "version": "1.0.0",
  "dependencies": {
    "@myrepo/utils": "workspace:*"
  },
  "scripts": {
    "build": "echo 'building app...' && node src/index.js"
  }
}
```

**packages/app/src/index.js**

```js
// packages/app/src/index.js
const { greet } = require("@myrepo/utils");

console.log(greet("monorepo"));
```

### 4. Install from the root

Always run `pnpm install` from the workspace root, not from inside individual packages. pnpm will walk every member, resolve all dependencies together, and write one lockfile.

```bash
# from my-monorepo/
pnpm install
```

You will see output covering all packages. The lockfile is written at the root.

### 5. Verify the link is local, not a registry download

```bash
ls -la packages/app/node_modules/@myrepo/utils
```

You should see a symlink pointing to `../../../packages/utils` (or an equivalent relative path). This is the live link — not a downloaded tarball.

On Windows, pnpm uses junctions instead of symlinks in some configurations. Either way, the path will point back into the workspace source tree, not into the `.pnpm` virtual store.

### 6. Run a script in a single package

```bash
pnpm --filter @myrepo/app build
```

The `--filter` flag (covered deeply in L08) scopes a command to one or more members. This is the escape hatch when you do not want to touch everything.

### 7. Run scripts across the entire workspace recursively

```bash
pnpm -r build
```

The `-r` flag (shorthand for `--recursive`) runs the named script in every workspace member that defines it. You will see `utils` build, then `app` build. The order here is arbitrary unless you add `--filter` with ordering — that is L08's topic.

### 8. Run a script at the root level

Scripts in the root `package.json` run normally with `pnpm <script>`. They do not propagate to members unless you use `-r`.

### 9. Add an external dependency to a specific package

```bash
pnpm --filter @myrepo/utils add lodash
```

This installs `lodash` only into `packages/utils/package.json`. The lockfile at the root is updated. The actual file lives once in the global store, hard-linked.

### 10. Add a shared dev tool at the root

```bash
pnpm add -D -w typescript
```

The `-w` flag (short for `--workspace-root`) installs into the root `package.json`. Without `-w`, pnpm will refuse to install at the root when workspace mode is active — this is a safety guard so you do not accidentally pollute all members.

---

## Produce the artifact

By the end of this lesson you should have a working directory that looks like this:

```
my-monorepo/
  pnpm-workspace.yaml
  package.json              (private: true, no dependencies)
  pnpm-lock.yaml            (generated, one file for the whole repo)
  node_modules/
    .pnpm/
  packages/
    utils/
      package.json          (name: @myrepo/utils, version: 1.0.0)
      src/
        index.js            (exports greet())
      node_modules/         (may be empty or contain only external deps)
    app/
      package.json          (name: @myrepo/app, deps: {"@myrepo/utils": "workspace:*"})
      src/
        index.js            (imports greet from @myrepo/utils)
      node_modules/
        @myrepo/
          utils -> ../../../packages/utils   ← this symlink is the proof
```

The key verifications:

1. `ls -la packages/app/node_modules/@myrepo/utils` shows a symlink into the source tree.
2. `pnpm -r build` runs successfully and `app/src/index.js` prints `Hello from utils, monorepo!`.
3. The lockfile at the root contains entries for both members.
4. There is no separate lockfile inside `packages/utils` or `packages/app`.

### Proving the live link

Edit `packages/utils/src/index.js` to change the greeting:

```js
function greet(name) {
  return `Greetings from live-linked utils, ${name}!`;
}
```

Now run `node packages/app/src/index.js` directly (or `pnpm --filter @myrepo/app build`). The new text appears immediately — no reinstall required. That is the live link working. If you had downloaded this from npm, you would need to bump the version, publish, and reinstall.

---

## Pitfalls

### Running `pnpm install` inside a member package

**Mistake:** `cd packages/app && pnpm install`

**What happens:** pnpm detects that a workspace root exists above you and will either operate in the context of the whole workspace or warn you, depending on the version and configuration. Either way, the intent is ambiguous and results are surprising — you may get a nested lockfile or a partial install.

**Fix:** Always run `pnpm install` from the workspace root. Period. Use `--filter` to scope subsequent commands, not `cd`.

### Forgetting `workspace:` and using a bare version range instead

**Mistake:**

```json
{
  "dependencies": {
    "@myrepo/utils": "^1.0.0"
  }
}
```

**What happens:** pnpm hits the registry. If `@myrepo/utils` is not published (which it often is not during development), the install fails. If it is published but stale, you get the old code instead of your local source. No live link is created.

**Fix:** Use `workspace:*` for any dependency on a package that lives inside the same workspace. Use a version range only when you intentionally want a registry download (unusual inside a monorepo).

### Installing at the root without `-w`

**Mistake:** `pnpm add typescript` at the workspace root

**What happens:** pnpm refuses with an error telling you to use `--workspace-root`. This guard exists because adding to the root is an intentional, somewhat unusual action — it signals "this tool is for everyone."

**Fix:** `pnpm add -D -w typescript`

### Forgetting `"private": true` on the root package.json

**Mistake:** Root `package.json` has no `"private": true`.

**What happens:** `pnpm publish` or `pnpm -r publish` will attempt to publish the root as an npm package. This is almost never what you want. The root is a coordination shim, not a distributable artifact.

**Fix:** Add `"private": true` to the root `package.json`. pnpm (and npm) will then refuse to publish it.

### Expecting `-r` to respect dependency order

**Mistake:** Running `pnpm -r build` and assuming `utils` always builds before `app`.

**What happens:** `-r` alone does not guarantee build ordering. If `app`'s build depends on compiled output from `utils`, it may run in parallel or in an unexpected order and fail.

**Fix:** Use `--filter` with dependency graph awareness (L08 covers `--filter ...@myrepo/app` and `--filter @myrepo/app...` syntax) or configure `pnpm` with a `--sort` flag. For now, understand that `-r` is a broad broadcast, not an ordered pipeline.

### Hardcoding relative paths instead of using the package name

**Mistake:**

```js
// Inside packages/app/src/index.js
const { greet } = require("../../utils/src/index");
```

**What happens:** It works today, but it bypasses the `node_modules` resolution entirely. The `workspace:` protocol and the symlink become irrelevant. You also break any consumer that tries to use `@myrepo/app` after publishing, because the relative path will not exist in their environment.

**Fix:** Always import by package name (`require("@myrepo/utils")`), not by relative path across package boundaries. Each package's `package.json` `main` (or `exports`) field controls what that name resolves to.

### Not declaring internal packages in `pnpm-workspace.yaml` correctly

**Mistake:** A package lives at `tools/scripts/my-tool/` but the workspace manifest only has `"packages/*"`.

**What happens:** pnpm does not recognize `my-tool` as a workspace member. `workspace:` references to it fail with "workspace package not found."

**Fix:** Make sure the glob in `pnpm-workspace.yaml` matches the actual directory. Use `"tools/**"` or `"tools/scripts/*"` as needed. You can list multiple glob patterns — there is no limit.

### Using `workspace:*` in a package you intend to publish without checking the rewrite behavior

**Mistake:** You publish `@myrepo/app` and assume `workspace:*` is left as-is in the tarball.

**What happens:** pnpm rewrites `workspace:*` to the resolved version before publishing. This is correct behavior, but if your `@myrepo/utils` has never been published to npm, consumers will get a package that declares a dependency on `@myrepo/utils@1.0.0` which does not exist on the registry. Install fails for them.

**Fix:** If you publish any member of the workspace, all packages it depends on via `workspace:` must also be published (to the same registry). This is fine for public monorepos — it is what tools like Changesets and `pnpm publish -r` are designed for. The pitfall is only if you accidentally publish one package while its internal dep is still private.

---

## Terms used

**Workspace** — A pnpm project that contains multiple packages managed together. Activated by the presence of `pnpm-workspace.yaml` at the root.

**Workspace member / workspace package** — Any directory matched by the globs in `pnpm-workspace.yaml` that contains a `package.json`. Each member is an independent npm package with its own name and version.

**Workspace root** — The top-level directory containing `pnpm-workspace.yaml` and the root `package.json`. Acts as the coordination point for tooling and shared scripts.

**`pnpm-workspace.yaml`** — The manifest file that tells pnpm which directories are workspace members. Contains a `packages` key with a list of glob patterns.

**`workspace:` protocol** — A special dependency specifier prefix (e.g., `"workspace:*"`) that instructs pnpm to resolve the dependency from inside the workspace rather than from the registry. Creates a live symlink at install time.

**`workspace:*`** — The most common form of the workspace protocol. Means "use whatever version of this package exists locally." At publish time, pnpm rewrites it to the exact current version.

**`workspace:^`** — An alternative form that at publish time rewrites to a caret range (e.g., `^1.2.0`). Gives consumers more version flexibility when they install the published package.

**Live link** — The symlink (or junction on Windows) that pnpm creates from a consumer's `node_modules` into the actual source directory of a workspace member. Changes to source are reflected immediately without reinstalling.

**`-r` / `--recursive`** — The pnpm flag that broadcasts a script command to every workspace member that defines it. Does not guarantee ordering (see L08).

**`-w` / `--workspace-root`** — The flag required when adding a dependency to the root `package.json` from inside workspace mode. Prevents accidental root installs.

**`--filter`** — The flag used to scope a pnpm command to a subset of workspace members, by name, glob, or dependency relationship. Covered deeply in L08.

**Shared lockfile** — The single `pnpm-lock.yaml` at the workspace root that governs the entire dependency graph across all members. No member has its own lockfile.

**Virtual store** — The `node_modules/.pnpm` directory at the workspace root (and potentially within members) that holds hard-linked copies of external packages, shared across the entire workspace.

**`"private": true`** — A `package.json` field that prevents `pnpm publish` (and `npm publish`) from accidentally publishing a package. Should always be set on the workspace root.

---

## Going deeper

### Understand what you just built

The workspace protocol and live links are pnpm's answer to the oldest monorepo problem: how do you iterate on two packages at once without a publish-reinstall loop? The answer is symlinks at install time, maintained by a resolver that understands internal vs external dependencies. Every subsequent lesson builds on this foundation.

### The gap this lesson leaves open

You can run `pnpm -r build`, but you cannot yet control the *order* in which packages build. If `app` depends on compiled output from `utils` — a TypeScript declaration file, a bundled artifact, anything that requires an explicit build step before it can be consumed — running both in parallel or in the wrong order will fail. L08 covers exactly this: `--filter` with dependency-graph-aware ordering, topological sort, and how to build only the slice of the monorepo that was affected by a change. That lesson is where `-r` graduates into a real CI strategy.

### Other things worth reading

- The pnpm documentation's workspace guide covers edge cases around `nohoist`, workspace link behavior, and how to configure member-level `.npmrc` files that override the root.
- The `changesets` tool (by Atlassian) is the most common companion for managing versioning and changelogs in a pnpm workspace. It reads your workspace graph and coordinates version bumps across dependent packages.
- If you use TypeScript, study the `references` field in `tsconfig.json` alongside pnpm workspaces. TypeScript project references mirror the dependency graph and allow the compiler to build packages in topological order — the TS-layer equivalent of what L08 achieves at the pnpm layer.
- For publishing, look at `pnpm publish -r` and understand how the `workspace:` specifier rewrite works in combination with `pnpm pack`. Knowing what goes into a tarball before you publish saves painful debugging later.

### Bridge to L08

L08 — *Filtering and Ordered Task Execution* — takes the `-r` broadcast you learned here and turns it into a precision instrument. You will learn to build only packages downstream of a change, run tasks in dependency-correct order, and make large-monorepo CI fast by skipping work that cannot possibly be affected. The tool is still pnpm; the new skill is telling it exactly which packages to touch and in what sequence.
