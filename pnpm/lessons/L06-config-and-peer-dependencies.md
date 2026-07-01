# Configuration and Peer Dependency Handling
> **Surface what other managers hide**: pnpm makes peer mismatches loud and build scripts explicit — learn to read both signals and respond precisely.

**Tier:** Intermediate  ·  **Lesson handle:** Resolve a real peer-dependency warning in a project with a plugin ecosystem (e.g. a bundler plus its plugins), and approve a dependency's build script explicitly rather than disabling the safeguard.

---

## Intuition

Think of a recording studio. The studio itself is the host: it has a mixing console, microphones, and a specific audio protocol. Plugins — reverb units, compressors, EQ modules — only work if they speak the same protocol as the console. A guitar pedal designed for a 1/4" jack will not plug into a balanced XLR socket, no matter how good the pedal is.

Peer dependencies are that protocol requirement. A plugin says "I work *alongside* a host; make sure the host is version X." The plugin doesn't bundle the host — it expects to find it already present in the project. npm and Yarn historically stayed silent when the host was missing or the wrong version, leaving you to discover the mismatch at runtime. pnpm turns the volume up: it warns loudly, and in some configurations it refuses to proceed until you resolve the situation.

The second metaphor is a contractor badge system. When a construction crew shows up on-site they have to clear security before running power tools. pnpm treats dependency lifecycle scripts (the `postinstall` hooks that run compiled native addons, generate binaries, or download external resources) the same way: a package does not get to run arbitrary code on your machine just because you installed it. You have to issue the badge explicitly.

Keeping both of these mental pictures in mind — the protocol-matching studio and the badged contractor — covers almost everything in this lesson.

---

## What's actually happening

### Configuration layers

pnpm reads its configuration from several places, merged in priority order (highest to lowest):

1. **CLI flags** passed directly to the command
2. **Project `.npmrc`** at the workspace root (or the current package root in a single-package repo)
3. **Workspace `.npmrc`** if you are inside a monorepo (often the same file as the project root)
4. **User `.npmrc`** in your home directory (`~/.npmrc`)
5. **Global `.npmrc`** at the location reported by `pnpm config get globalconfig`
6. **Built-in pnpm defaults**

The `.npmrc` file uses the same `key=value` format that npm has always used, but pnpm extends it with its own keys. Some keys are also settable under the `"pnpm"` field in `package.json`, which is the canonical place for workspace-level settings that should be committed and version-controlled alongside the code.

A typical project-level `.npmrc` might look like:

```ini
# .npmrc

# Use the shared content-addressable store at this explicit path
store-dir=~/.pnpm-store

# Raise the concurrency for installs (default is usually around 5)
network-concurrency=16

# Do NOT hoist everything — keep the strict symlink layout
shamefully-hoist=false

# Auto-install missing peer deps (discussed below)
auto-install-peers=true
```

The `"pnpm"` field in `package.json` carries settings that are more structural:

```json
{
  "pnpm": {
    "peerDependencyRules": {
      "ignoreMissing": ["react-dom"],
      "allowedVersions": {
        "react": "18"
      }
    },
    "packageExtensions": {
      "some-legacy-package@*": {
        "peerDependencies": {
          "react": "*"
        }
      }
    }
  }
}
```

Understanding which knob lives where matters. CLI flags are for experimentation. `.npmrc` is for team-wide install behavior. `package.json → pnpm` is for dependency-graph rules that affect resolution itself.

### How pnpm resolves peer dependencies

npm (in flat mode) handles peers by hoisting everything into one shared `node_modules` and hoping the peer requirement happens to be satisfied by whatever is already there. The resolution is implicit and fragile.

pnpm uses a fundamentally different strategy: **peer-dependency-aware instancing**. When a package has a peer dependency, pnpm may create multiple distinct instances of that package in the virtual store — one per unique combination of peer dependency versions that different consumers require.

Consider this scenario:

- Your project has `webpack@5` and `babel-loader@8`.
- `babel-loader` has a peer dependency on `webpack`.
- Another plugin, `css-loader@6`, also has a peer dependency on `webpack`.

Both plugins end up sharing the same `webpack@5` instance. But suppose you have a legacy plugin that only works with `webpack@4` — you might install both versions and pnpm will create two separate entries in the virtual store for that legacy plugin, each wired to a different webpack. npm, with its flat layout, cannot do this at all.

You can observe the instancing directly in `node_modules/.pnpm`. The directory names encode the peer context:

```
node_modules/.pnpm/
  babel-loader@8.3.0_webpack@5.88.0/
  legacy-plugin@1.0.0_webpack@4.46.0/
```

The suffix after the `_` is the resolved peer context. Two consumers of the same package, each needing a different peer, get different physical directories — but both are still hard-linked from the shared content-addressable store, so disk is not wasted.

### Reading peer warnings

When you run `pnpm install` in a project with unresolved peers you will see output roughly like:

```
 WARN  Issues with peer dependencies found:
.
└─┬ eslint-plugin-react 7.33.0
  └── ✕ unmet peer eslint@">=3.0.0": found 8.50.0
  
.
└─┬ @vitejs/plugin-react 4.0.0
  └── ✕ unmet peer react@"^17.0.0 || ^18.0.0": found 16.14.0
```

Each warning gives you:

- **The package that has the peer requirement** (`eslint-plugin-react`, `@vitejs/plugin-react`)
- **The peer it requires** (`eslint@">=3.0.0"`, `react@"^17.0.0 || ^18.0.0"`)
- **What was actually found** (`8.50.0`, `16.14.0`)

The first example is benign: `eslint@8.50.0` satisfies `>=3.0.0` — pnpm is being overly conservative because the plugin's declared range is broad and the found version is valid. The second is real trouble: the plugin requires React 17 or 18 and you have React 16.

**The warning is information, not noise.** Read it before dismissing it.

### auto-install-peers

When `auto-install-peers=true` is set (it became the default in recent pnpm versions — check the current docs), pnpm will automatically add missing peer dependencies as regular dependencies if they are not already present anywhere in the graph. This is convenient for simple cases but can surprise you: a package suddenly appears in your `node_modules` and your lockfile that you never declared.

The safer discipline for a team project is to leave `auto-install-peers=false`, read the warnings, and explicitly install the peers you actually need. That way the dependency graph reflects intent rather than automatic inference.

```ini
# .npmrc
auto-install-peers=false
```

### Optional peers

A package can mark a peer as optional by using `peerDependenciesMeta` in its `package.json`:

```json
{
  "peerDependencies": {
    "sass": "^1.0.0"
  },
  "peerDependenciesMeta": {
    "sass": { "optional": true }
  }
}
```

pnpm understands this metadata. If a peer is optional and absent, pnpm stays silent. You only need to worry about non-optional peers.

### The build script approval model

pnpm gates lifecycle scripts — `preinstall`, `install`, `postinstall`, `prepare` — that run in packages you install as dependencies. The concern is supply-chain security: a malicious or compromised transitive dependency could run arbitrary code at install time.

The gating works through an approved list. pnpm checks whether a package is allowed to execute scripts. If it is not on the list, pnpm silently skips its lifecycle scripts and prints a notice:

```
╔════════════════════════════════════════════════════╗
║ Ignored build scripts: esbuild                     ║
║ Run "pnpm approve-builds" to pick which to build.  ║
╚════════════════════════════════════════════════════╝
```

The approved list lives in `package.json` under `"pnpm.onlyBuiltDependencies"`:

```json
{
  "pnpm": {
    "onlyBuiltDependencies": ["esbuild", "node-gyp"]
  }
}
```

Only the packages named in this array are allowed to run build scripts. Everything else is blocked.

Alternatively, `"pnpm.neverBuiltDependencies"` is a blocklist — allow all scripts *except* the listed packages. Use the allowlist approach (`onlyBuiltDependencies`) for better security posture; it is explicit and auditable.

The interactive approval command:

```bash
pnpm approve-builds
```

This presents a prompt listing packages that want to run scripts, lets you approve or deny each one, and writes the results to your `package.json` automatically. Use this rather than editing the JSON by hand.

### Hoist patterns

By default pnpm does not hoist packages into the root `node_modules`. All packages live under `node_modules/.pnpm` with symlinks exposing only what your own `package.json` declares. This strictness is the whole point of L04.

But some tools — particularly older CLI tools, certain IDE integrations, or tools that resolve modules by crawling upward through `node_modules` directories — assume a flat layout. For those cases you can hoist specific packages:

```ini
# .npmrc
public-hoist-pattern[]=*types*
public-hoist-pattern[]=eslint*
public-hoist-pattern[]=prettier
```

The bracket syntax appends to an array, so multiple lines accumulate. Packages matching these glob patterns are additionally placed in the root `node_modules`, where flat-assumption tools can find them.

`shamefully-hoist=true` is the nuclear option: it hoists everything, replicating npm's flat layout entirely. This defeats the strictness benefit of pnpm and should only be used as a temporary escape hatch while diagnosing a complex compatibility issue, never as a permanent setting.

### peerDependencyRules: surgical overrides

Instead of suppressing all peer warnings or auto-installing everything, you can write precise rules in `package.json`:

```json
{
  "pnpm": {
    "peerDependencyRules": {
      "ignoreMissing": [
        "babel-plugin-*"
      ],
      "allowedVersions": {
        "react": "18",
        "webpack": "5"
      },
      "ignore": [
        "react-is"
      ]
    }
  }
}
```

- **`ignoreMissing`**: suppress warnings for peers that match these glob patterns when they are absent.
- **`allowedVersions`**: tell pnpm that a specific installed version satisfies peer ranges even if semver says otherwise (useful when a package's peer range hasn't been updated yet but the API is compatible).
- **`ignore`**: suppress all peer warnings for the named packages, regardless of whether they're missing or mismatched.

These rules are a scalpel. Use them when you have confirmed compatibility manually and want to stop pnpm from warning about something you have consciously decided to accept.

### packageExtensions: patching third-party metadata

Some packages have incorrect or incomplete `peerDependencies` in their published `package.json`. Rather than forking the package or waiting for a new release, pnpm lets you extend its metadata in place:

```json
{
  "pnpm": {
    "packageExtensions": {
      "react-beautiful-dnd@*": {
        "peerDependencies": {
          "react-dom": "*"
        }
      }
    }
  }
}
```

The key is `"package-name@version-range"`. The value is merged into that package's `package.json` metadata at resolution time. You can add `peerDependencies`, `dependencies`, and `optionalDependencies`. You cannot remove existing fields — only add.

---

## The workflow (copy this)

This is the procedure for a real project: you have added a bundler plugin and now pnpm is warning about peers and blocking a build script. Work through it step by step.

### Step 1 — Read the baseline

```bash
pnpm install
```

Read all output. Do not scroll past warnings. Copy the peer warning block into a scratch file so you can refer to it while you work.

### Step 2 — Categorize each warning

For each warning decide:

- **Real mismatch / genuine breakage risk** → you need to either upgrade the host package, downgrade the plugin, or write an `allowedVersions` rule after confirming compatibility.
- **False positive / range not updated** → write an `allowedVersions` or `ignoreMissing` rule with a comment explaining why.
- **Missing peer you actually need** → install it explicitly.

Do not suppress warnings you have not read.

### Step 3 — Install a missing peer explicitly

If the warning says a peer is missing:

```bash
pnpm add react@18
```

Re-run `pnpm install` and confirm the warning is gone. If it reappears, the plugin may require a different major version than what you installed — investigate the plugin's changelog.

### Step 4 — Handle a version mismatch with allowedVersions

Suppose `some-plugin` declares `peerDependencies: { webpack: "^4.0.0" }` but you are on webpack 5, and you have verified the plugin actually works:

```json
{
  "pnpm": {
    "peerDependencyRules": {
      "allowedVersions": {
        "webpack": "5"
      }
    }
  }
}
```

Add a comment in the file or in a `README` noting the verification date and the plugin version you tested against. These rules can go stale.

### Step 5 — Approve a build script

After install, check whether pnpm printed a "Ignored build scripts" notice. If it did:

```bash
pnpm approve-builds
```

You will see an interactive list. For each package:

- **Read the package name and think about what it does.** `esbuild` builds a native binary at install time; that is expected and safe. An unfamiliar package you didn't intentionally install should be investigated before approval.
- **Approve or deny.**

After the command, inspect the change to `package.json`:

```json
{
  "pnpm": {
    "onlyBuiltDependencies": ["esbuild"]
  }
}
```

Commit this change. The approved list is part of your project's security posture and should live in version control, reviewed like any other code.

### Step 6 — Verify the install behaves correctly

```bash
pnpm install --frozen-lockfile
```

If this succeeds cleanly with no warnings (or only warnings you have explicitly accepted), the project is in a reproducible, peer-correct state.

### Step 7 — Run your build and tests

```bash
pnpm run build
pnpm run test
```

A clean install that produces a broken build means the peer mismatch was real and your `allowedVersions` rule was wrong. Revert it and address the actual version incompatibility.

---

## Produce the artifact

Below is a complete, annotated `.npmrc` and the `"pnpm"` section of a `package.json` for a Vite project that uses `@vitejs/plugin-react`, `eslint`, `eslint-plugin-react`, and `esbuild` (which needs a build script). Fill in the blanks marked `# FILL`, then run `pnpm install` and `pnpm approve-builds`.

**`.npmrc`**

```ini
# Project: my-vite-app
# Last reviewed: FILL (today's date)

# Point to the shared store — adjust to your machine's preferred location
store-dir=~/.pnpm-store

# Do not auto-install peers; we manage them explicitly
auto-install-peers=false

# Do not hoist everything; keep the strict layout
shamefully-hoist=false

# FILL: if your IDE's ESLint extension can't find eslint, uncomment:
# public-hoist-pattern[]=eslint*
```

**`package.json` (relevant section)**

```json
{
  "name": "my-vite-app",
  "dependencies": {
    "react": "FILL",
    "react-dom": "FILL"
  },
  "devDependencies": {
    "vite": "FILL",
    "@vitejs/plugin-react": "FILL",
    "eslint": "FILL",
    "eslint-plugin-react": "FILL",
    "esbuild": "FILL"
  },
  "pnpm": {
    "peerDependencyRules": {
      "allowedVersions": {
        "react": "FILL"
      }
    },
    "onlyBuiltDependencies": [
      "esbuild"
    ]
  }
}
```

**Checklist before you declare this done:**

- [ ] `pnpm install` completes with zero peer warnings (or only warnings you have documented)
- [ ] `pnpm approve-builds` has been run; `onlyBuiltDependencies` reflects the result
- [ ] `pnpm run build` succeeds
- [ ] `pnpm run dev` starts a working dev server
- [ ] The `.npmrc` and the `"pnpm"` section of `package.json` are both committed

---

## Pitfalls

### Pitfall 1: Using `shamefully-hoist=true` as a permanent fix

**Symptom:** A tool complains it can't find a module. You add `shamefully-hoist=true` to `.npmrc` and the error goes away. You ship it.

**What went wrong:** You have opted the whole project out of pnpm's strict layout. Phantom dependencies are now possible again. Future additions to `node_modules` may silently start using packages they didn't declare.

**Fix:** Use `public-hoist-pattern[]` to hoist only the specific packages that need it. Then investigate whether the tool has a configuration option to specify where it should find its dependencies (many modern tools do).

---

### Pitfall 2: Suppressing peer warnings without reading them

**Symptom:** You add `"ignore": ["react"]` to `peerDependencyRules` because the warnings are noisy. Three months later a plugin silently breaks because you are on the wrong React version.

**What went wrong:** You turned off the signal rather than resolving the underlying mismatch.

**Fix:** Read each warning once. Categorize it. Either fix it properly or write a narrow, documented rule that makes your intent explicit. Never use a blanket ignore on a core package like React or webpack.

---

### Pitfall 3: Not committing onlyBuiltDependencies

**Symptom:** `pnpm approve-builds` runs fine locally. On CI, the build script for `esbuild` is silently skipped, and the native binary isn't built, causing a runtime error.

**What went wrong:** `onlyBuiltDependencies` was written to your local `package.json` but not committed.

**Fix:** After `pnpm approve-builds`, always run `git diff package.json` and commit the result. The approval list is a team decision that belongs in source control.

---

### Pitfall 4: Approving unknown packages in pnpm approve-builds

**Symptom:** During `pnpm approve-builds` you see a package you don't recognize asking to run a build script. You approve it to get the install to succeed.

**What went wrong:** You may have approved a malicious or compromised transitive dependency. Build scripts can exfiltrate credentials, install backdoors, or tamper with files.

**Fix:** Before approving any package you didn't intentionally install, run `pnpm why <package-name>` to trace why it is in your graph. Research the package. If you cannot determine what its build script does, do not approve it — deny it and investigate whether removing the dependency that pulled it in is possible.

---

### Pitfall 5: Using allowedVersions to paper over real incompatibilities

**Symptom:** A plugin's peer range says `webpack: "^4.0.0"` and you're on webpack 5. You add an `allowedVersions` rule and the warning disappears. But the plugin crashes at runtime because it calls an API that was removed in webpack 5.

**What went wrong:** `allowedVersions` tells pnpm to stop warning; it does not fix the actual incompatibility. You must verify the plugin actually works before writing the rule.

**Fix:** Always test the build and the runtime behavior before committing an `allowedVersions` rule. If the plugin is broken, find a version that supports webpack 5 or choose an alternative.

---

### Pitfall 6: Confusing pnpm config keys with npm config keys

**Symptom:** You add `legacy-peer-deps=true` to `.npmrc` (an npm setting that disables peer checking) expecting pnpm to honor it. pnpm ignores it silently, and your install still warns.

**What went wrong:** pnpm does not implement all npm config keys. Some npm-specific keys are silently no-ops in pnpm.

**Fix:** Consult pnpm's own configuration documentation for the canonical list of supported keys. The pnpm analogue for relaxing peer enforcement is `auto-install-peers` and `peerDependencyRules`, not npm-specific flags.

---

### Pitfall 7: Setting auto-install-peers=true in a monorepo

**Symptom:** In a monorepo with shared internal packages, `auto-install-peers=true` causes pnpm to install peers at the wrong level — into a leaf package rather than the root — creating duplicate installations and version drift.

**What went wrong:** Automatic peer resolution in a monorepo context has complex interactions with workspace hoisting logic. The implicit behavior can differ from what you intend.

**Fix:** In monorepos, set `auto-install-peers=false` and manage all peer relationships explicitly. Define shared peers at the workspace root. This is the approach covered in L07.

---

## Terms used

**`.npmrc`**
The configuration file read by both npm and pnpm. Key-value pairs, one per line. In pnpm, this is the primary file for install-time behavior settings like store location, concurrency, hoisting patterns, and peer handling.

**`pnpm` field (package.json)**
A dedicated namespace in `package.json` where pnpm-specific settings that affect dependency resolution — peer rules, package extensions, build approvals — are declared. These settings are committed with the project.

**peer dependency**
A dependency that a package requires to be present in the consuming project's own `node_modules`, rather than bundling it internally. Plugins that extend a host (like webpack loaders, ESLint plugins, or Babel presets) use peer dependencies to express "I work alongside X, not instead of it."

**peer-dependency-aware instancing**
pnpm's strategy of creating distinct virtual store entries for a package when different consumers require it alongside different peer versions. Encoded in the virtual store directory name as a suffix (e.g., `plugin@1.0.0_webpack@5.0.0`). Allows multiple peer contexts to coexist.

**`auto-install-peers`**
A pnpm config setting that, when true, automatically adds missing peer dependencies as regular dependencies during install. Convenient but reduces explicitness.

**optional peer**
A peer dependency annotated with `"optional": true` in `peerDependenciesMeta`. pnpm suppresses warnings if an optional peer is absent.

**build script / lifecycle script**
Shell commands declared in a package's `package.json` under `scripts.preinstall`, `scripts.install`, `scripts.postinstall`, or `scripts.prepare`. Run automatically by the package manager after the package is placed in `node_modules`. Used to compile native addons, generate platform-specific binaries, or perform post-download setup.

**`onlyBuiltDependencies`**
A pnpm allowlist (in `package.json → pnpm`) of packages permitted to run build scripts. All other packages' build scripts are silently skipped.

**`neverBuiltDependencies`**
A pnpm blocklist of packages whose build scripts are always skipped. The inverse of `onlyBuiltDependencies`. Less secure as a posture because it requires enumerating the bad rather than the good.

**`pnpm approve-builds`**
An interactive CLI command that presents packages wanting to run build scripts, lets you approve or deny each, and writes the result to `onlyBuiltDependencies`.

**`peerDependencyRules`**
A `package.json → pnpm` object containing `ignoreMissing`, `allowedVersions`, and `ignore` arrays that let you surgically suppress or override peer warnings without affecting resolution.

**`allowedVersions`**
A field inside `peerDependencyRules` that tells pnpm "treat the installed version of X as satisfying any peer range requiring X," overriding strict semver checking.

**`packageExtensions`**
A `package.json → pnpm` object that merges additional metadata (extra peer dependencies, dependencies) into third-party packages at resolution time, without forking the package.

**`shamefully-hoist`**
An `.npmrc` setting that, when true, replicates npm's flat hoisting behavior. Disables pnpm's strict layout. Should only be a temporary diagnostic measure.

**`public-hoist-pattern`**
An `.npmrc` array setting specifying glob patterns for packages that should be additionally hoisted to the root `node_modules`, even in strict mode. A precision tool for IDE integrations and legacy CLI tools.

**`pnpm why`**
A CLI command that traces why a given package is installed — showing the dependency chain(s) that pulled it in. Essential for investigating unexpected packages before approving their build scripts.

---

## Going deeper

You now understand how to configure pnpm's behavior precisely and how to respond to the two signals — peer warnings and build script gating — that pnpm makes visible where other managers stay silent. A few threads worth pulling on:

**Deepen peer understanding:** The webpack ecosystem is a good laboratory because it has many plugins with explicit peer ranges. Clone a real webpack project, intentionally install mismatched versions, and practice reading and resolving the warnings until the output becomes routine.

**Study the security angle:** The build script approval model is a partial mitigation for supply-chain attacks. Read about the broader category — `postinstall` script abuse, dependency confusion attacks — to understand what the gating does and does not protect against. pnpm's model is stronger than npm's default but not a complete solution.

**Explore `packageExtensions` in practice:** Browse the pnpm issue tracker or community forums for real examples of packages that have incorrect peer metadata and required a `packageExtensions` fix. Understanding the pattern of which packages need patching tells you a lot about how peer metadata gets wrong in the ecosystem.

**Next rung — L07: Workspaces:** Everything you learned here about peer handling and configuration becomes critical at scale. In a monorepo, the root `package.json → pnpm` block governs resolution for every member package. Peer mismatches that are annoying in a single package can cascade across dozens of workspace members. L07 builds the monorepo structure where all of this comes into play.
