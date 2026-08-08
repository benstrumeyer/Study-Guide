# Your First Install: the pnpm CLI and Why It Exists
> **One store, one command, zero confusion**: pnpm does exactly what npm does at the surface, but stores every file once and hard-links it everywhere — making installs fast and your disk happy.

**Tier:** Beginner  ·  **Lesson handle:** Take an existing repo, install pnpm via Corepack, run `pnpm install`, then add one runtime dep and one dev dep — and explain out loud what changed in package.json and what pnpm printed.

---

## Intuition

Imagine you work at a library. Every time a student requests a copy of *The Great Gatsby*, you don't print a new book. You check whether the library already owns that edition. If it does, you hand the student a card that says "your copy is on shelf B-17." The physical book stays in one place; only the card is duplicated.

npm and Yarn work more like a photocopier: every project that needs *lodash* gets its own physical pile of paper. Open ten projects and you have ten copies of the same files. npm improved this somewhat with a cache, but the cache is just a warm-up shortcut — what lands in `node_modules` is still a fresh duplicate every time.

pnpm works like the library. There is a single global store on your machine — one physical copy of every file, for every version of every package you have ever installed. When a project needs *lodash*, pnpm reaches into the store and creates a hard link into that project's `node_modules`. No copying; the same bytes on disk are simply referenced from two places. This is why pnpm installs can feel almost instantaneous after the first time, and why five projects using the same version of React do not multiply your disk usage by five.

That library analogy also captures a second thing pnpm cares about deeply: who is allowed to read which shelf. But that's rung 3 and rung 4. For now, focus on the surface: pnpm is a drop-in replacement for `npm install` and `npm run` that happens to be faster, leaner, and more disciplined.

---

## What's actually happening

### The three tools in the Node.js packaging ecosystem

Before learning pnpm commands, it helps to know why three tools exist at all.

**npm** ships with Node.js itself. It invented `package.json`, the `node_modules` convention, and the registry at npmjs.com. It is the universal baseline; everything interoperates with it.

**Yarn** (originally Yarn Classic, later Yarn Berry) was created by Facebook engineers who needed faster, more reliable installs at scale. It introduced the lockfile as a first-class concept, offline installs, and workspaces. It competed by being faster than early npm.

**pnpm** (the "p" stands for "performant") took a different architectural bet: instead of flattening all packages into a single `node_modules` directory, use a symlink-and-hard-link layout backed by a central content-addressable store. The result is that pnpm is typically the fastest of the three on repeat installs, uses the least disk space across multiple projects, and enforces stricter dependency access rules — but it is otherwise compatible with the same `package.json` format and npm registry.

You do not need to switch your whole world to pnpm. Projects that use pnpm just replace npm/Yarn in day-to-day use. The registry, `package.json`, and the published packages themselves are unchanged.

### package.json: the project's wishlist

Every Node.js project has a `package.json` at its root. The two sections you will touch most in this lesson are:

```json
{
  "dependencies": {
    "axios": "^1.0.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0"
  }
}
```

**`dependencies`** — packages your program needs to *run*. If you ship a web server, everything the server imports at runtime belongs here.

**`devDependencies`** — packages you need to *build or test* the project, but that are never required by end-users or production servers. TypeScript, ESLint, Jest, Prettier, Vite — these all belong in `devDependencies`.

The distinction matters in several real ways:
- When you publish a library to npm, only `dependencies` are pulled in by consumers. `devDependencies` are ignored. Getting this wrong bloats everyone who installs your package.
- In CI environments or Docker builds, you can run `pnpm install --prod` to skip `devDependencies` entirely, keeping your production image lean.
- When reading a `package.json` diff in a code review, a change to `devDependencies` is low-stakes; a change to `dependencies` affects what ships to users.

### Version ranges

The `^` (caret) in `"axios": "^1.0.0"` means "compatible with 1.0.0" — any version `>=1.0.0 <2.0.0` is acceptable. The tilde `~` is narrower: `~1.0.0` means `>=1.0.0 <1.1.0`. An exact pin like `"1.0.0"` (no prefix) means only that exact release.

pnpm (and npm and Yarn) all resolve these ranges at install time and write the resolved exact version to a lockfile. The lockfile is what guarantees reproducible installs. We will go much deeper on lockfiles in rung 5; for now, treat it as a file pnpm manages and that you commit to source control.

### Corepack: the version manager for package managers

Node.js ships with a tool called **Corepack** that manages which version of pnpm (and Yarn) your project uses. Instead of installing pnpm globally with npm, you enable Corepack and let it handle version pinning per project.

The key file is the `"packageManager"` field in `package.json`:

```json
{
  "packageManager": "pnpm@9.0.0"
}
```

When this field is present and Corepack is enabled, any pnpm command you run in that directory automatically uses exactly that version — no more "works on my machine" mismatches caused by different team members having different global pnpm versions.

Corepack transparently downloads and caches the pinned version the first time you use it. After that it is instant.

### What pnpm install actually does

When you run `pnpm install` in a project directory, pnpm:

1. Reads `package.json` and `pnpm-lock.yaml`.
2. Resolves the full dependency graph — your direct deps and all of their transitive deps.
3. Downloads any packages not already in the global content-addressable store (`~/.local/share/pnpm/store` on Linux/macOS, similar on Windows).
4. Hard-links the required files from the store into a `.pnpm` virtual store inside `node_modules`.
5. Creates symlinks so that your code can `import 'axios'` and find it.
6. Prints a summary: how many packages were added, how many were already in the store, and time taken.

The first install for any given dependency is full-speed network. Every subsequent install — for this project or any other on your machine — reuses the store and skips the download entirely. That is the mechanism behind pnpm's reputation for speed.

```mermaid
sequenceDiagram
    participant Dev
    participant pnpm
    participant Lockfile as pnpm-lock.yaml
    participant Store as Global Store
    participant Registry as npm Registry
    participant NM as node_modules

    Dev->>pnpm: pnpm install
    pnpm->>Lockfile: read resolved graph
    pnpm->>Store: check for cached files
    Store-->>pnpm: hit or miss
    pnpm->>Registry: fetch missing packages
    Registry-->>Store: populate store
    pnpm->>NM: hard-link files from store
    pnpm->>NM: create symlinks for declared deps
    pnpm-->>Dev: print summary, added, reused, time
```
*The six steps of `pnpm install`, in order — only the store-miss path touches the network.*

---

## The workflow (copy this)

Follow these steps in a real terminal. You will need Node.js already installed; verify with `node --version`.

### Step 1 — Enable Corepack

Corepack ships with Node.js but is off by default. Enable it once:

```bash
corepack enable
```

You may need administrator/sudo privileges. This only needs to be done once per machine.

### Step 2 — Create (or clone) a project

If you already have a repo, `cd` into it. If you want to create a fresh one for practice:

```bash
mkdir my-pnpm-project
cd my-pnpm-project
npm init -y
```

`npm init -y` creates a minimal `package.json` with default values. We use npm here just to scaffold the file; we will never use npm again in this project.

### Step 3 — Pin pnpm via Corepack

```bash
corepack use pnpm@latest
```

Corepack downloads the latest pnpm, adds a `"packageManager"` field to your `package.json`, and activates it for this directory. From this point forward, typing `pnpm` in this directory routes through Corepack's pinned version.

Verify it worked:

```bash
pnpm --version
```

You should see a version number printed. If you see an error, check that Corepack is enabled.

### Step 4 — Install existing dependencies

If you cloned an existing repo that already has a `package.json` with dependencies listed, install them:

```bash
pnpm install
```

Watch the output. pnpm prints:
- Each package being resolved (briefly)
- A summary line like `added 42 packages in 3.2s`
- Disk usage stats showing how much came from the store vs. the network

If the project had no dependencies yet, the output is nearly instant and says something like `Already up to date`.

### Step 5 — Add a runtime dependency

```bash
pnpm add axios
```

This does three things simultaneously:
- Downloads (or retrieves from store) the `axios` package and all its dependencies
- Adds `"axios": "^<resolved-version>"` to the `dependencies` section of `package.json`
- Writes the exact resolved version into `pnpm-lock.yaml`

You will see output like:

```
 WARN  deprecated ...  (sometimes, if a dep has deprecation warnings)
 Progress: resolved 5, reused 3, downloaded 2, added 5

dependencies:
+ axios <version>

Done in 1.2s
```

"reused 3" means three packages were already in the global store and required zero network traffic.

Open `package.json` — you will find `axios` now listed under `"dependencies"`.

### Step 6 — Add a dev dependency

```bash
pnpm add -D typescript
```

The `-D` flag (long form: `--save-dev`) routes the package into `devDependencies` instead of `dependencies`. TypeScript is a build tool; your running application never needs it, so it belongs here.

After this command, open `package.json` again. You will see:

```json
{
  "dependencies": {
    "axios": "^<version>"
  },
  "devDependencies": {
    "typescript": "^<version>"
  }
}
```

Both packages are physically present in `node_modules` and usable right now. The distinction is purely about what gets shipped to production or to consumers of your library.

### Step 7 — Remove a package

```bash
pnpm remove axios
```

pnpm removes the entry from `package.json`, cleans up `pnpm-lock.yaml`, and removes the symlinks from `node_modules`. The files stay in the global store — they might be needed by another project. If you want to clean up the store, that is a separate command covered in rung 3.

### Step 8 — Inspect what you have

```bash
pnpm list
```

Lists every package currently installed in the project, with version numbers. Add `--depth <n>` to see transitive dependencies at a given depth, or `--depth Infinity` to see the full tree.

```bash
pnpm why axios
```

Shows why a package is installed — whether it is a direct dep you added, or pulled in transitively by some other package. Useful for auditing your dependency graph.

---

## Produce the artifact

By the end of this lesson, your project directory should contain:

**`package.json`** (your final version should look roughly like this):

```json
{
  "name": "my-pnpm-project",
  "version": "1.0.0",
  "packageManager": "pnpm@<version>",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "date-fns": "^<version>"
  },
  "devDependencies": {
    "typescript": "^<version>"
  }
}
```

(Swap `axios` for any runtime package of your choice — `date-fns`, `zod`, `chalk` — and keep TypeScript as your dev dep example.)

**`pnpm-lock.yaml`** — generated automatically. Do not edit it by hand. Commit it to source control. It should have appeared after your first `pnpm install` or `pnpm add`.

**`node_modules/`** — generated automatically. Add this to `.gitignore`. Do not commit it.

**Narrate out loud (or in comments) what changed:**

After `pnpm add date-fns`, say or write:
> "pnpm added `date-fns` to the `dependencies` section of `package.json` because my code will import it at runtime. It printed that N packages were resolved and K were reused from the store, meaning only N-K actually hit the network. The exact pinned version is now in `pnpm-lock.yaml`."

After `pnpm add -D typescript`, say or write:
> "pnpm added `typescript` to `devDependencies` because it is only needed to compile my code, not to run it. If someone `pnpm install --prod`s this project, TypeScript will not be installed. The `-D` flag is the entire mechanism that makes that distinction."

If you can explain those two paragraphs without reading them, you have absorbed the lesson.

---

## Pitfalls

### Pitfall 1 — Running `npm install` out of habit in a pnpm project

**Symptom:** You see both `package-lock.json` (npm's lockfile) and `pnpm-lock.yaml` in the repo. Your teammates get confusing install errors.

**Fix:** Delete `package-lock.json`. In projects using pnpm, only `pnpm-lock.yaml` should exist. You can add a `.npmrc` file with `engine-strict=true` and set the `engines` field in `package.json` to enforce that contributors use pnpm. Alternatively, pnpm's `onlyBuiltDependencies` and `packageManager` field enforcement via Corepack make it hard to accidentally use npm once set up.

The real fix is muscle memory: if you have Corepack enabled and the `"packageManager"` field set, Corepack will intercept `npm install` and warn (or error) that this project uses pnpm. Lean on that guard.

### Pitfall 2 — Adding a build tool to `dependencies` instead of `devDependencies`

**Symptom:** Your published library drags TypeScript, Vitest, or ESLint into every project that installs it. Users complain about bloated installs.

**Fix:** Before running `pnpm add`, ask: "Does production code that runs this package need this dep?" If no, use `-D`. The canonical heuristic: everything in your `tsconfig.json` → `compilerOptions.types`, your test runner, your bundler — all `-D`. Everything your compiled output `import`s at runtime — no flag (goes to `dependencies`).

### Pitfall 3 — Forgetting to commit `pnpm-lock.yaml`

**Symptom:** CI installs a slightly different version of a transitive dependency than you tested locally, causing intermittent failures.

**Fix:** Always commit `pnpm-lock.yaml`. It is not optional. Treat it the same as source code. If your `.gitignore` has a blanket `*.lock` rule from a previous project, remove it.

### Pitfall 4 — Running `pnpm install` when you meant `pnpm add`

**Symptom:** You wanted to install a new package, but `pnpm install` (no arguments) just syncs what is already in `package.json`. Your new package is not there.

**Fix:** Understand the two modes:
- `pnpm install` — reads `package.json`/`pnpm-lock.yaml` and syncs `node_modules` to match. No new packages are added unless they are already declared.
- `pnpm add <package>` — installs a new package AND adds it to `package.json` and the lockfile.

`pnpm install` is for "give me what this project already needs." `pnpm add` is for "I want a new thing."

### Pitfall 5 — Corepack not enabled, so `pnpm` is not found

**Symptom:** After cloning a repo with a `"packageManager": "pnpm@..."` field, you get `command not found: pnpm`.

**Fix:** Run `corepack enable` once on your machine. If you are in a constrained environment where Corepack is not available, you can install pnpm globally via npm (`npm install -g pnpm`) as a fallback, but you lose the version-pinning benefit. For team projects, document the Corepack setup step in your README.

### Pitfall 6 — Checking `node_modules` into source control

**Symptom:** Your repo is gigabytes large. Pull requests contain thousands of changed files. Colleagues curse you.

**Fix:** Add `node_modules` to `.gitignore` immediately. It should never be committed. pnpm can reconstruct it from `package.json` and `pnpm-lock.yaml` in seconds. There is no scenario in which committing `node_modules` is correct.

### Pitfall 7 — Using `pnpm update` when you meant `pnpm install`

**Symptom:** You ran `pnpm update` thinking it would just install what's in the lockfile, but instead it upgraded packages and changed the lockfile unexpectedly.

**Fix:** Know the difference:
- `pnpm install` — installs exactly what the lockfile says. Safe to run anytime.
- `pnpm update` — resolves fresh versions within your `package.json` version ranges and rewrites the lockfile. Intentional upgrade, not a sync.

Use `pnpm install` as your default "sync my node_modules" command.

---

## Terms used

**pnpm** — A package manager for Node.js. Stores packages in a single global content-addressable store and uses hard links to expose them to individual projects, avoiding file duplication.

**Corepack** — A tool bundled with Node.js that manages which version of pnpm (or Yarn) a project uses, based on the `"packageManager"` field in `package.json`. Enables version pinning without a separate installation step.

**`packageManager` field** — A `package.json` field like `"pnpm@9.0.0"` that tells Corepack exactly which package manager version to use for this project.

**`dependencies`** — Packages required by your program at runtime. Installed in all environments (development, CI, production).

**`devDependencies`** — Packages needed only during development or build steps (TypeScript, ESLint, test runners). Not installed when you run `pnpm install --prod`, and not pulled in by consumers of a published library.

**content-addressable store** — pnpm's global cache directory where each package file is stored exactly once, identified by its content hash. Usually located at `~/.local/share/pnpm/store` on Linux/macOS. Covered in depth in rung 3.

**hard link** — A filesystem feature where two directory entries point to the same physical data on disk. pnpm uses hard links to expose store files in `node_modules` without copying bytes. Covered in depth in rung 3.

**`pnpm-lock.yaml`** — The lockfile pnpm writes and reads. Records the exact resolved version of every package in the dependency graph. Guarantees reproducible installs. Must be committed to source control.

**`pnpm add`** — The command to install a new package and record it in `package.json` and the lockfile. Use `-D` to add to `devDependencies`.

**`pnpm install`** — Synchronizes `node_modules` to match what is declared in `package.json` and pinned in `pnpm-lock.yaml`. Does not add new packages.

**`pnpm remove`** — Uninstalls a package, removing it from `package.json`, the lockfile, and `node_modules`.

**`pnpm list`** — Displays currently installed packages and their versions.

**`pnpm why`** — Explains why a particular package is present in the install (direct dep vs. transitive dep pulled in by something else).

**version range** — A semver expression in `package.json` like `^1.0.0` (compatible with 1.x) or `~1.0.0` (compatible with 1.0.x). pnpm resolves these to exact versions at install time.

**transitive dependency** — A package your code does not directly import but that one of your direct dependencies requires. pnpm installs the full graph, not just your direct deps.

**`pnpm update`** — Re-resolves version ranges in `package.json` to find newer matching versions and rewrites the lockfile. Different from `pnpm install`, which respects the existing lockfile.

---

## Going deeper

You now have the command surface of pnpm down. You can bootstrap a project, install its deps, add new packages (distinguishing runtime from dev), and remove packages you no longer need. That covers roughly 90% of day-to-day interaction with the tool.

The natural next question is: once you have pnpm running a project, how do you actually *use* the code you installed? How do you run scripts defined in `package.json`, invoke CLI tools that live in `node_modules/.bin`, or try a tool without installing it at all? That is rung 2 — **Scripts, Binaries, and One-Off Tools** — which teaches `pnpm run`, `pnpm exec`, and `pnpm dlx`.

Beyond that, the deeper you go the more you will want to understand *why* pnpm is fast: the global store and hard-link mechanism (rung 3), and the symlink layout that enforces strict dependency access (rung 4). Those two rungs are where pnpm stops feeling like "npm but faster" and starts feeling like a genuinely different tool with a coherent philosophy. The intuitions you built in this lesson — one store, one copy, declared vs. transitive — are exactly the foundation you need to make sense of what comes next.

**To verify you are ready for rung 2:** Open a project that has at least one script in `package.json` (e.g., `"start": "node index.js"`). Run it with pnpm. If you can do that without looking anything up, you are ready.
