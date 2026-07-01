# Scripts, Binaries, and One-Off Tools
> **Command center**: You can run project scripts and invoke both locally installed and ephemeral CLI tools — and you know exactly which one to reach for.

**Tier:** Beginner  ·  **Lesson handle:** Wire up a `dev` and `build` script, run a project-local linter with `pnpm exec`, and scaffold a throwaway project with `pnpm dlx` — then articulate when exec vs dlx is correct.

---

## Intuition

Think of your project like a professional kitchen. When you hired the kitchen staff (`pnpm install`), each person came with specific tools they know how to use. The knife sharpener knows how to use a whetstone. The pastry chef knows how to use a piping bag. Those tools live in the kitchen's supply closet (`node_modules/.bin`).

Now imagine two different situations:

**Situation A:** You want to use the knife sharpener's whetstone to sharpen a knife for tonight's dinner service. The whetstone is *already in the closet*. You just need to tell the sharpener to use it. That is `pnpm exec` — you already installed the tool, you just need to run it directly.

**Situation B:** You need to deep-clean the walk-in freezer, but you only ever do this once a year. You are not going to hire a full-time freezer-cleaning crew and give them a permanent spot in the kitchen. You call a cleaning service, they come, do the job, and leave. No permanent staff added. That is `pnpm dlx` — you fetch a tool, run it once, and it does not stick around in your dependencies.

And then there is a third, quieter thing happening all the time: `pnpm run`. This is the kitchen's **order ticket system**. When a server puts in a ticket for "the salmon special," the kitchen executes a known sequence of steps to produce that dish. Your `package.json` scripts are the recipe cards; `pnpm run` fires them.

Keep these three mental images — order tickets, closet tools, visiting cleaners — and this whole lesson will feel like labeling things you already understand.

---

## What's actually happening

### The `scripts` field and `pnpm run`

Your `package.json` contains a `scripts` object. Each key is a script name; each value is a shell command. When you run `pnpm run <name>`, pnpm reads that value and executes it in a temporary shell that has your project's `node_modules/.bin` directory prepended to `PATH`.

That last part is crucial and is worth repeating: **pnpm temporarily injects `node_modules/.bin` into `PATH` for the duration of any `pnpm run` command.** This is why you can write `"lint": "eslint src"` without a full path to ESLint — during the run, the shell can find `eslint` in `.bin` just as if it were a global system command.

The command pnpm executes is whatever shell string you put in the script value. On POSIX systems that is usually `sh -c "<value>"`. On Windows, pnpm handles the platform differences for you.

#### The implicit shorthand

For any script whose name is not a pnpm reserved word, you can drop the `run` keyword:

```bash
pnpm run build   # explicit
pnpm build       # identical shorthand
```

Reserved words that you cannot shorthand include things like `install`, `add`, `remove`, `update`, `publish`, and a handful of others that are pnpm's own subcommands. For everything else — `dev`, `build`, `lint`, `test`, `start`, `typecheck`, your custom names — the shorthand works. When in doubt, use the explicit form. The shorthand is purely a convenience.

#### Lifecycle scripts: `pre` and `post`

pnpm recognizes a convention borrowed from npm: if a script named `prebuild` or `postbuild` exists, pnpm automatically runs it before or after `build`. The pattern is `pre<name>` and `post<name>` for any script name.

```json
{
  "scripts": {
    "prebuild": "rimraf dist",
    "build": "tsc",
    "postbuild": "node scripts/copy-assets.js"
  }
}
```

Running `pnpm build` will execute all three in sequence: `prebuild` → `build` → `postbuild`. You do not invoke them manually; pnpm finds and runs them automatically.

One important difference from npm: pnpm does **not** run pre/post hooks for arbitrary scripts by default. It runs them for the conventional lifecycle names. Check current pnpm documentation for the exact behavior with `enable-pre-post-scripts` if this matters to your workflow, because this default has changed across versions.

### Where binaries live and how they get there

When you install a package that ships an executable — ESLint, TypeScript, Vite, Prettier — pnpm places a shim in `node_modules/.bin/`. This directory is a flat collection of scripts, one per binary that any installed package declared in its `bin` field.

pnpm's symlinked `node_modules` layout (covered in depth in L04) means the actual binary files live in the content-addressable store. What you see in `.bin/` are thin shims that resolve back to the real files. For your purposes as a script author, this is invisible — you just know that after `pnpm install`, your declared dependencies' CLIs are available in `.bin/`.

You can inspect this directory yourself:

```bash
ls node_modules/.bin/
```

You will see entries for every binary that any of your direct or transitive dependencies exposed.

### `pnpm exec`: running a local binary directly

`pnpm exec <binary> [args...]` runs a binary from your project's `node_modules/.bin` without going through a `package.json` script. It is equivalent to prefixing the binary with `./node_modules/.bin/` but with platform normalization and less typing.

```bash
# These are all equivalent ways to run ESLint directly:
./node_modules/.bin/eslint src/           # raw path, verbose
pnpm exec eslint src/                     # clean, recommended
```

Use `pnpm exec` when:
- You want to invoke a local binary interactively, from the terminal, without adding a permanent entry to `scripts`.
- You are debugging or exploring what a tool does with specific flags.
- You are writing a CI step or shell script that calls a project-local tool by name.
- You need to pass flags or arguments that would be awkward to embed in `package.json`.

`pnpm exec` only looks in your project's `node_modules/.bin`. If the package is not installed, the command fails with a "not found" error.

### `pnpm dlx`: fetch, run, discard

`pnpm dlx <package> [args...]` does something fundamentally different: it downloads the package into a **temporary, isolated location** (not your project's `node_modules`), runs its binary, and then the installation is gone. Nothing is added to your `package.json` or `pnpm-lock.yaml`. Your project's dependency graph is untouched.

```bash
pnpm dlx cowsay "Hello from dlx"
```

That downloads `cowsay` into a temporary store, runs it, prints the output, and leaves. Run it again tomorrow and pnpm may re-fetch it (or use a cache, depending on version and settings). Either way, it is not a permanent part of your project.

`pnpm dlx` is the right tool when:
- You want to **scaffold** a new project — you need `create-vite` or `create-next-app` exactly once.
- You want to run a **one-time utility** — a migration script, a code formatter on a directory you are exploring, an audit tool.
- You explicitly do **not** want the tool in your project's dependencies. Installing ESLint just to run it once is pollution; dlx keeps the graph clean.
- You are evaluating a tool before committing to it.

pnpm caches dlx downloads so repeat invocations are fast, but the package is never written into your project.

### `pnpm create`: scaffolding shorthand

`pnpm create <template> [args...]` is a thin wrapper around `pnpm dlx` specialized for `create-*` packages. The two commands below are equivalent:

```bash
pnpm create vite my-app --template react-ts
pnpm dlx create-vite my-app --template react-ts
```

pnpm automatically prepends `create-` to the template name. `pnpm create vite` fetches `create-vite`; `pnpm create next-app` fetches `create-next-app`. Use `pnpm create` when scaffolding; use `pnpm dlx` for everything else that is not a `create-*` tool.

---

## The workflow (copy this)

Follow these steps in order to build the muscle memory for this lesson's three commands.

**Prerequisites:** A project initialized with `pnpm init` and a few dev dependencies already installed. If you do not have one, create a scratch directory, run `pnpm init -y`, then `pnpm add -D typescript eslint`.

---

**1. Add a `dev` and `build` script to `package.json`**

Open `package.json` and add (or replace the placeholder `scripts` block with):

```json
{
  "scripts": {
    "dev": "tsc --watch",
    "build": "tsc"
  }
}
```

If you installed Vite or another bundler instead of raw TypeScript, substitute the appropriate commands. The pattern is the same regardless of what lives inside the script value.

---

**2. Run your scripts and observe PATH injection**

```bash
pnpm build         # shorthand — same as pnpm run build
pnpm run build     # explicit — always works
pnpm dev           # start watch mode; Ctrl+C to exit
```

Notice that `tsc` is found even though you never installed TypeScript globally. pnpm injected `node_modules/.bin` into PATH. Type `echo $PATH` inside a pnpm script by adding `"showpath": "echo $PATH"` and running `pnpm showpath` — you will see `.bin` at the front.

---

**3. Add a lifecycle hook**

Add `prebuild` to your `scripts`:

```json
{
  "scripts": {
    "prebuild": "echo 'Cleaning before build...'",
    "build": "tsc",
    "postbuild": "echo 'Build complete.'"
  }
}
```

Run `pnpm build`. Observe that all three lines execute without you invoking `prebuild` or `postbuild` directly.

---

**4. Run your linter with `pnpm exec`**

Make sure ESLint is installed (`pnpm add -D eslint` if not). Then run it directly without a script entry:

```bash
pnpm exec eslint src/
pnpm exec eslint --version       # check which version is installed locally
pnpm exec eslint src/ --fix      # pass arbitrary flags freely
```

Compare this to running `eslint` bare in your terminal — it will likely fail with "command not found" unless you have ESLint installed globally. `pnpm exec` finds the local one.

---

**5. Scaffold a throwaway project with `pnpm dlx`**

Navigate to a scratch directory (outside your project) and run:

```bash
pnpm dlx create-vite throwaway-app --template vanilla
```

Or using the `pnpm create` shorthand:

```bash
pnpm create vite throwaway-app --template vanilla
```

Observe:
- A new directory `throwaway-app/` is created.
- Your original project's `package.json` and lockfile are **unchanged**.
- `create-vite` is not in your `node_modules`. It was fetched to a temp location and discarded after scaffolding.

---

**6. Confirm exec vs dlx by observing failure behavior**

Run a package that is not installed in your project using `pnpm exec`:

```bash
pnpm exec prettier --version
```

If Prettier is not in your `node_modules`, this fails: pnpm exec only looks locally.

Now run it with `pnpm dlx`:

```bash
pnpm dlx prettier --version
```

This succeeds because `pnpm dlx` fetches the package from the registry on demand. That is the definitive behavioral distinction between the two commands.

---

## Produce the artifact

Here is the target state for this lesson's deliverable. Fill in the blanks with your project's actual tooling; the structure is what matters.

### `package.json` (scripts block)

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src --ext .ts,.tsx",
    "lint:fix": "eslint src --ext .ts,.tsx --fix",
    "format": "prettier --write src",
    "prebuild": "pnpm run typecheck",
    "postbuild": "echo 'Build artifacts ready in dist/'"
  },
  "devDependencies": {
    "eslint": "^8.x",
    "prettier": "^3.x",
    "typescript": "^5.x",
    "vite": "^5.x"
  }
}
```

What this demonstrates:
- `dev`, `build`, `preview` — core workflow scripts using a local Vite install.
- `typecheck`, `lint`, `lint:fix`, `format` — secondary scripts, each invoking a locally installed binary by its short name (pnpm adds `.bin` to PATH).
- `prebuild` — automatically runs `typecheck` before every `build`. Your CI catches type errors before the bundle runs.
- `postbuild` — prints a confirmation message after build completes.

### Commands to memorize

```bash
# Run a named script (two equivalent forms)
pnpm run <script-name>
pnpm <script-name>          # shorthand (non-reserved names only)

# Run a local binary directly, with any flags
pnpm exec eslint src/ --max-warnings 0

# Fetch and run a tool without installing it
pnpm dlx <package> [args]

# Scaffold a new project (shorthand for pnpm dlx create-<template>)
pnpm create <template> [project-name] [args]
```

---

## Pitfalls

### Pitfall 1: Using `pnpm dlx` for tools you use every day

**Mistake:** Your team runs `pnpm dlx prettier --write src` in CI. Every CI run downloads Prettier from scratch (or waits for a cold cache). Build times balloon.

**Fix:** If you run a tool more than occasionally, install it as a dev dependency and call it through `pnpm exec` or a `package.json` script. `pnpm dlx` is for genuinely ephemeral use. For CI, the tool should be in `devDependencies` so the lockfile pins its version and `pnpm install --frozen-lockfile` restores it reliably.

---

### Pitfall 2: Forgetting that script shorthand breaks on reserved words

**Mistake:** You have a script named `install-hooks` and run `pnpm install-hooks`. pnpm parses `install` as its own subcommand and produces a confusing error.

**Fix:** Always use `pnpm run install-hooks`. The shorthand is a convenience, not a guarantee. When your script name starts with or contains a word pnpm uses as a subcommand, use the explicit form. If ambiguity is a concern, rename your script (`setup-hooks` is safer).

---

### Pitfall 3: Expecting `pnpm exec` to find globally installed binaries

**Mistake:** You installed `eslint` globally with `npm install -g eslint` but not locally. You run `pnpm exec eslint` expecting it to work.

**Fix:** `pnpm exec` only searches your project's local `node_modules/.bin`. It does not fall through to global installs. If the binary is not a local dependency, `pnpm exec` will not find it. Install it as a dev dependency or use `pnpm dlx`.

---

### Pitfall 4: Relying on implicit pre/post hooks without checking pnpm version behavior

**Mistake:** You write a `pretest` script expecting pnpm to run it automatically before `test`. You deploy and it silently does not run because of a setting or version difference.

**Fix:** Verify the current pnpm documentation for `enable-pre-post-scripts`. This option has existed as a knob and its default has shifted across major versions. For critical hooks (like type-checking before a build), call the pre-step explicitly inside the main script: `"build": "pnpm run typecheck && vite build"`. This is unambiguous and does not depend on hook behavior.

---

### Pitfall 5: Confusing `pnpm create` and `pnpm dlx` for same-package calls

**Mistake:** You run `pnpm create create-vite` instead of `pnpm create vite`. pnpm prepends `create-` automatically, so you end up asking for `create-create-vite`, which does not exist.

**Fix:** With `pnpm create`, omit the `create-` prefix. With `pnpm dlx`, include the full package name. Mnemonic: `pnpm create vite` → pnpm fetches `create-vite`. `pnpm dlx create-vite` → pnpm fetches `create-vite` (same result, you specify the full name).

---

### Pitfall 6: Putting complex logic directly in `package.json` script values

**Mistake:** Your `build` script becomes a 200-character shell one-liner with conditionals, environment variable exports, and multiple piped commands. It is unreadable, untestable, and breaks on Windows.

**Fix:** Write a small Node.js or shell script file (`scripts/build.mjs`, `scripts/build.sh`) and invoke it from `package.json`: `"build": "node scripts/build.mjs"`. This keeps `package.json` a table of contents, not an implementation file. The logic is reviewable, testable, and version-controlled properly.

---

### Pitfall 7: Neglecting `--` to pass flags through to the underlying binary

**Mistake:** You run `pnpm lint --fix` expecting the `--fix` flag to reach ESLint. Instead pnpm tries to interpret `--fix` as a pnpm flag and throws an error or ignores it.

**Fix:** Use `--` to separate pnpm's own flags from arguments you want to pass through to the script:

```bash
pnpm lint -- --fix           # passes --fix to the lint script's binary
pnpm exec eslint src --fix   # no separator needed; exec passes everything through
```

Alternatively, define a dedicated `lint:fix` script in `package.json` that hard-codes the `--fix` flag. For fixed workflows this is cleaner than remembering the separator every time.

---

## Terms used

**`pnpm run`**
The pnpm command that executes a named entry from the `scripts` field of `package.json`. Injects `node_modules/.bin` into PATH for the duration of the script.

**script shorthand**
The ability to call `pnpm <name>` instead of `pnpm run <name>` for any script whose name is not a reserved pnpm subcommand (like `install`, `add`, `remove`, `publish`, etc.).

**lifecycle scripts**
Automatically executed scripts that pnpm runs before (`pre<name>`) or after (`post<name>`) a named script. For example, `prebuild` runs before `build`; `postbuild` runs after. Behavior depends on pnpm configuration and version.

**`node_modules/.bin`**
A flat directory inside `node_modules` that contains executable shims for every binary declared by any installed package. pnpm prepends this directory to PATH when running scripts, making locally installed CLI tools available by name.

**`pnpm exec`**
Runs a binary from the project's local `node_modules/.bin` directly, without needing a `package.json` script entry. Only finds locally installed packages. Equivalent to `./node_modules/.bin/<binary>` but cross-platform.

**`pnpm dlx`**
Fetches a package temporarily from the registry, runs its binary, then discards the installation. Adds nothing to `package.json` or `pnpm-lock.yaml`. Suitable for one-off tools and scaffolding. Short for "download and execute."

**`pnpm create`**
A shorthand over `pnpm dlx` for `create-*` scaffolding packages. `pnpm create vite` fetches and runs `create-vite`. Equivalent to `pnpm dlx create-<template>`.

**PATH injection**
The mechanism by which pnpm temporarily adds `node_modules/.bin` to the front of the shell's `PATH` environment variable when executing scripts, making local binaries findable without their full paths.

**`--` separator**
A shell convention that signals "everything after this is not a flag for the current command." Used with `pnpm run` to pass flags through to the underlying script binary rather than having pnpm try to interpret them.

---

## Going deeper

You can now wire up and run the full day-to-day command surface of a pnpm project: scripts, local binaries, and ephemeral tools. Before moving forward, make sure you can answer these without looking:

- What is the one condition that makes `pnpm <name>` fail even though the script exists? (Answer: the name collides with a pnpm reserved subcommand.)
- What does `pnpm dlx` leave behind in your project after it runs? (Answer: nothing — no changes to `package.json` or the lockfile.)
- If a colleague runs `pnpm exec eslint` and gets "not found," what is the most likely cause? (Answer: ESLint is not installed as a local dev dependency.)

**What to explore before the next lesson:**

Look inside your project's `node_modules/.bin/` directory. Notice the shims point somewhere into the hidden `.pnpm/` virtual store folder, not directly to a `node_modules/eslint/bin/` path. Why is that? That architecture — the content-addressable store and the hard links that tie it to each project — is exactly what L03 unpacks. Understanding it will make you far better at diagnosing install problems and appreciating why pnpm installs are so much faster on a warmed machine.

**Bridge to L03:** The speed and disk-efficiency you observed when running `pnpm install` for the first time comes from a single mechanism: one physical copy of each file version stored globally, linked into every project that needs it. L03 opens that mechanism up completely.
