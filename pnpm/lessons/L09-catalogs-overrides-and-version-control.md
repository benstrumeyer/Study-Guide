# Catalogs, Overrides, and Centralized Version Control
> **One source of truth**: define a dependency version once at the root; every workspace package and every transitive graph inherits it.

**Tier:** Expert  ·  **Lesson handle:** Define a catalog entry consumed by multiple workspace packages, then apply an override to pin a vulnerable transitive dependency to a fixed version and verify the lockfile reflects the override everywhere.

---

## Intuition

Picture a large hotel chain. Every property can order its own linens — different vendors, different thread counts, different prices — and things still work, technically. But the procurement team has a nightmare: a dozen different contracts, no leverage on bulk pricing, and an audit that reveals one property is still using a supplier whose goods were recalled six months ago.

The fix is a **master vendor catalogue**. Corporate says: "These are the approved suppliers and the approved product lines. When you need linens, you reference the catalogue number, not the vendor directly. The catalogue is the version." Now, when a supplier recall happens, procurement updates one entry, and every property that references it is automatically switched — without each property manager having to notice, remember, or act.

pnpm gives you exactly this for dependency versions:

- **Catalogs** are the master vendor catalogue. You define `react: "^18.3.0"` once in `pnpm-workspace.yaml`, then every package in the monorepo writes `react: "catalog:"` instead of a version number. Change the catalogue, change it everywhere, atomically.

- **Overrides** are a procurement emergency order. You bypass the catalogue entirely and say "no matter what any package asks for, when this transitive package is resolved, use *this exact version* instead." You reach past declared dependencies into the graph pnpm resolves.

These two tools live at different layers of the dependency stack, and the right choice between them depends on what you're controlling and why. By the end of this lesson, you'll know which lever to pull for every scenario.

---

## What's Actually Happening

### Catalogs: the `catalog:` protocol

Catalogs were stabilized in pnpm's workspace feature set to solve a specific monorepo pain: version drift. In a monorepo with twenty packages all using React, it is statistically likely that, over months of development, someone will upgrade React in one package and not the others. You end up with `"react": "^17.0.2"` in some and `"react": "^18.3.0"` in others. The shared store means they don't duplicate disk space, but they can introduce subtle runtime bugs when packages with different React versions interact.

The catalog mechanism adds a new section to `pnpm-workspace.yaml`:

```yaml
catalog:
  react: "^18.3.0"
  react-dom: "^18.3.0"
  typescript: "^5.4.0"
  zod: "^3.22.0"
```

Each entry is a name-to-version-range mapping, identical syntax to what you'd write in `package.json`. Once defined, any package in the workspace can reference it:

```json
{
  "dependencies": {
    "react": "catalog:",
    "react-dom": "catalog:"
  },
  "devDependencies": {
    "typescript": "catalog:"
  }
}
```

The `catalog:` string is a **protocol specifier**, the same way `workspace:` is a protocol specifier for internal packages. When pnpm resolves the graph, it looks up `react` in the catalog, finds `"^18.3.0"`, and resolves from there — exactly as if you'd written `"^18.3.0"` directly in that `package.json`.

The lockfile records the real resolved version, not `catalog:`. If you look at `pnpm-lock.yaml` after install, you will see `18.3.1` (or whatever the latest resolved version is), not the protocol string. The `catalog:` is a source-of-truth alias; it evaporates at resolution time.

**Named catalogs** are an extension of this idea. If you have groups of packages that share a different version of a dependency — say, a legacy package that must stay on React 17 while the rest of the monorepo is on React 18 — you can define multiple catalogs:

```yaml
catalogs:
  default:
    react: "^18.3.0"
    react-dom: "^18.3.0"
  legacy:
    react: "^17.0.2"
    react-dom: "^17.0.2"
```

Then packages reference them by name:

```json
{
  "dependencies": {
    "react": "catalog:legacy"
  }
}
```

The bare `catalog:` (no name) always refers to the `default` catalog, which is also the top-level `catalog:` block if you use the single-catalog syntax.

### Overrides: reaching into the transitive graph

The `catalog:` protocol governs what you *declare*. Overrides govern what pnpm *resolves* — including packages you never directly depend on.

Consider this scenario: you depend on `some-framework`, which depends on `axios@^0.27.0`. A CVE is published against all `axios` versions before `1.6.0`. You cannot change `some-framework`'s `package.json` — you don't own it. You need to force every installation of `axios` in your entire graph, regardless of what any manifest says, to resolve to a version that is not vulnerable.

That is what `pnpm.overrides` does. In your root `package.json`:

```json
{
  "pnpm": {
    "overrides": {
      "axios": ">=1.6.0"
    }
  }
}
```

Now pnpm's resolver, when it encounters any package that asks for `axios` at any version, will resolve `axios` to the range `>=1.6.0` instead of whatever was declared. The override wins over all declared specifiers in the graph.

The override key is a package name. It can also be *scoped* to a specific parent:

```json
{
  "pnpm": {
    "overrides": {
      "some-framework>axios": ">=1.6.0"
    }
  }
}
```

This says: only override `axios` when it is being resolved as a dependency of `some-framework`. Other packages that also depend on `axios` are unaffected. This is the *surgical* form — you reach exactly the part of the graph you want to touch and nothing else.

You can also use overrides to **redirect** — point a package to a completely different package name. This is an advanced escape hatch for fork situations:

```json
{
  "pnpm": {
    "overrides": {
      "old-broken-package": "npm:new-fixed-fork@^2.0.0"
    }
  }
}
```

### How the lockfile reflects overrides

When you add an override and run `pnpm install`, pnpm re-solves the affected portions of the graph. The lockfile will show the resolved version of the overridden package matching your constraint, and it will appear there for *every* package in the dependency tree that requested it — not just the ones that would have resolved to the patched version anyway. Run `pnpm why axios` after applying an override and you'll see every package that pulls it in, all now pointing to the same resolved version.

### `pnpm patch`: a related tool worth naming

While not the same as catalogs or overrides, `pnpm patch` is part of the same family of "centralized control over external code" tools. It lets you apply a local diff to a specific package version:

```bash
pnpm patch some-package@1.2.3
# ... edit the files in the temp directory pnpm creates ...
pnpm patch-commit /path/to/temp/dir
```

This writes the diff into `.pnpm/patches/` and records it in `pnpm.patchedDependencies` in your root `package.json`. On every install, pnpm applies the patch. It is more invasive than an override (you're changing code, not just version) and more targeted (it only affects that specific version of that specific package). Use it when the fix you need isn't available in any published version.

### Governance tradeoffs

Centralizing versions is powerful and carries real costs:

| Decision | Benefit | Risk |
|---|---|---|
| Catalog entry | One upgrade touches all packages atomically | An incompatible package is forced to upgrade before it's ready |
| Override | Security patch lands immediately, graph-wide | You may hide version incompatibilities that surface at runtime |
| Scoped override | Minimal blast radius | More verbose; easy to get the scope selector wrong |
| pnpm patch | Apply fix before upstream releases | Patch bit-rots against future upstream versions |

The overriding principle: **overrides should be temporary**. They are emergency levers, not architecture. Every override in your root `package.json` should have a comment explaining why it exists and a link to an issue or CVE. When the upstream packages release the fix, the override should be removed. Permanent overrides are technical debt that silently breaks when the override version itself ages.

---

## The Workflow (copy this)

This workflow walks through both halves: defining a catalog and applying an override.

### Part A: Set up a catalog

**1. Open `pnpm-workspace.yaml` at the monorepo root.**

Add a `catalog:` block. List every shared dependency you want to centralize:

```yaml
packages:
  - "packages/*"

catalog:
  react: "^18.3.0"
  react-dom: "^18.3.0"
  typescript: "^5.4.0"
  zod: "^3.22.0"
  vitest: "^1.6.0"
```

**2. Update each workspace package's `package.json`.**

Replace every pinned or ranged version for catalog-managed packages with `catalog:`:

```json
{
  "name": "@acme/ui",
  "dependencies": {
    "react": "catalog:",
    "react-dom": "catalog:",
    "zod": "catalog:"
  },
  "devDependencies": {
    "typescript": "catalog:",
    "vitest": "catalog:"
  }
}
```

Do the same for every other package in `packages/*`.

**3. Run `pnpm install`.**

pnpm resolves `catalog:` references, rewrites the lockfile, and hard-links everything into the store as normal. Check the lockfile — you should see the real resolved versions, not `catalog:`.

**4. Verify.**

```bash
pnpm ls --depth 0 --filter @acme/ui
```

You should see `react 18.3.x` (or whatever resolved), matching across every package.

**5. Test an upgrade.**

Change the catalog entry:

```yaml
catalog:
  react: "^18.3.1"
```

Run `pnpm install`. The lockfile updates. Every package that referenced `catalog:` now resolves to the new range. No `package.json` files in individual packages changed.

---

### Part B: Apply an override

**1. Identify the target.**

Suppose a CVE requires you to pin `tough-cookie` to a version at or above `4.1.3`. Find where it appears in your graph:

```bash
pnpm why tough-cookie
```

You'll see the chain: which of your direct dependencies pulls in `tough-cookie`, and at what version it's currently resolving to.

**2. Add the override.**

In your root `package.json`:

```json
{
  "name": "acme-monorepo",
  "private": true,
  "pnpm": {
    "overrides": {
      "tough-cookie": ">=4.1.3"
    }
  }
}
```

**3. Run `pnpm install`.**

pnpm re-resolves the graph. Every package that transitively required `tough-cookie` now gets a version matching `>=4.1.3`.

**4. Verify in the lockfile.**

```bash
grep -A 3 "tough-cookie" pnpm-lock.yaml
```

You should see one resolved version across all references. If you had set a scoped override (e.g., `request>tough-cookie`), only entries under `request`'s dependency chain would change.

**5. Document it.**

Add an inline comment next to the override explaining what CVE or issue this addresses and where to track removal:

```json
{
  "pnpm": {
    "overrides": {
      "tough-cookie": ">=4.1.3"
    }
  }
}
```

Add a comment in a companion field or your repo's CHANGELOG / security notes — JSON doesn't support inline comments, so put the context somewhere durable.

**6. Plan removal.**

Create a ticket or a note to revisit this override once your upstream dependency ships a version that requires `tough-cookie>=4.1.3` natively. At that point, remove the override and run `pnpm install` to confirm nothing regresses.

---

## Produce the Artifact

Below is a complete, working skeleton for a monorepo that uses both catalogs and overrides. Read through it, fill in your real package names and versions, and verify the install.

**`pnpm-workspace.yaml`** (root)
```yaml
packages:
  - "packages/*"
  - "apps/*"

catalog:
  # UI layer
  react: "^18.3.0"
  react-dom: "^18.3.0"

  # Shared utilities
  zod: "^3.22.0"
  date-fns: "^3.6.0"

  # Dev tooling
  typescript: "^5.4.0"
  vitest: "^1.6.0"
  eslint: "^8.57.0"

# Named catalog for any package that must stay on an older React
catalogs:
  default:
    react: "^18.3.0"
    react-dom: "^18.3.0"
  legacy:
    react: "^17.0.2"
    react-dom: "^17.0.2"
```

**Root `package.json`**
```json
{
  "name": "acme-monorepo",
  "private": true,
  "scripts": {
    "build": "pnpm -r build",
    "test": "pnpm -r test",
    "lint": "pnpm -r lint"
  },
  "pnpm": {
    "overrides": {
      "tough-cookie": ">=4.1.3",
      "semver": ">=7.5.4"
    }
  },
  "devDependencies": {
    "typescript": "catalog:",
    "eslint": "catalog:"
  }
}
```

**`packages/ui/package.json`**
```json
{
  "name": "@acme/ui",
  "version": "1.0.0",
  "dependencies": {
    "react": "catalog:",
    "react-dom": "catalog:",
    "zod": "catalog:"
  },
  "devDependencies": {
    "typescript": "catalog:",
    "vitest": "catalog:"
  }
}
```

**`packages/legacy-widget/package.json`** (stays on React 17)
```json
{
  "name": "@acme/legacy-widget",
  "version": "0.9.0",
  "dependencies": {
    "react": "catalog:legacy",
    "react-dom": "catalog:legacy"
  },
  "devDependencies": {
    "typescript": "catalog:",
    "vitest": "catalog:"
  }
}
```

**`apps/web/package.json`**
```json
{
  "name": "@acme/web",
  "version": "0.1.0",
  "dependencies": {
    "@acme/ui": "workspace:*",
    "react": "catalog:",
    "react-dom": "catalog:",
    "date-fns": "catalog:"
  },
  "devDependencies": {
    "typescript": "catalog:",
    "vitest": "catalog:",
    "eslint": "catalog:"
  }
}
```

After creating these files, run:

```bash
pnpm install
pnpm why react          # confirm versions in the graph
pnpm why tough-cookie   # confirm override is applied
```

The lockfile should reflect:
- `react 18.3.x` everywhere except `@acme/legacy-widget`, which gets `17.0.x`
- `tough-cookie` at a version satisfying `>=4.1.3` everywhere it appears

---

## Pitfalls

### Pitfall 1: Forgetting to add new packages to the catalog

You've established the discipline of using `catalog:` for everything, but a new developer adds `"axios": "^1.7.0"` directly to a package's `package.json` instead of first adding it to the catalog. Now you have a split: some packages use `catalog:` for axios, one doesn't.

**Fix:** Enforce catalog usage in CI. You can write a simple script that greps all `package.json` files for version strings next to packages listed in the catalog, and fails if any are found. Some teams also use pnpm's `publishConfig` and workspace linting tools to catch this. The simplest gate: make it a code review checklist item.

### Pitfall 2: Override hides a real incompatibility

You override `lodash` to `"^4.17.21"` across the board. One of your dependencies was testing against `lodash@3.x` and uses APIs that were removed in v4. The override silently switches it to v4; the incompatible code path exists but your tests don't cover it; it reaches production.

**Fix:** After applying any override, run the full test suite of every package in the monorepo (`pnpm -r test`). An override is not safe until tests pass. If tests fail, you have a real incompatibility, not just a version number to update — and you need to either fix the code, find a different version range that satisfies both parties, or escalate to a scoped override.

### Pitfall 3: Scoped override syntax errors

The syntax `parent>child` for scoped overrides is subtle. A common mistake is getting the nesting direction wrong or using `>` when you meant the package is a transitive dep several levels deep.

**Fix:** Always run `pnpm why <package>` first to understand the exact chain. A scoped override `A>B` only intercepts `B` when resolved as a *direct* dependency of `A`. If the chain is `A -> C -> B`, the scope `A>B` will not match; you'd need `C>B` or just `B` (unscoped).

### Pitfall 4: Catalog version and direct version conflict

A package has `"react": "catalog:"` in one `package.json` and `"react": "^17.0.0"` in another, with the catalog set to `^18.3.0`. The intent was to use `catalog:legacy` for the old one, but the developer forgot the named catalog and wrote a direct version instead.

**Fix:** This works at runtime — pnpm will resolve both independently — but it defeats the purpose of the catalog. Worse, it can result in two copies of React being installed in the same application, which React itself will detect and throw errors about. Use `pnpm ls --depth 0 -r | grep react` periodically to audit React (or any shared singleton) counts across the workspace.

### Pitfall 5: Leaving stale overrides in place

You added an override for `semver` due to a CVE eighteen months ago. The upstream package released a fix six months ago. Nobody noticed. Now the override is keeping `semver` at an older major for no reason, and a new package you're adding would benefit from the latest API.

**Fix:** Audit your `pnpm.overrides` block on a regular schedule — quarterly works for most teams. For each entry, run `pnpm why <package>` and look at the current resolved version of the upstream that caused you to add the override. If that upstream now depends on a safe version natively, remove the override and run `pnpm install` to confirm the resolved version is still acceptable.

### Pitfall 6: Using `pnpm patch` when an override would do

`pnpm patch` is the right tool when you need to change *code* in a dependency. If you only need to change which *version* is used, `pnpm.overrides` is simpler and leaves no diff to maintain. Patches accumulate maintenance burden — they can fail to apply when the upstream package releases a new version that changed the file you patched.

**Fix:** Default to overrides for version pinning. Only reach for `pnpm patch` when there is genuinely no version of the package that has the fix you need, and you must inject code-level changes.

---

## Terms Used

**catalog** — A named map of dependency names to version ranges, defined in `pnpm-workspace.yaml`. Workspace packages reference entries using the `catalog:` protocol specifier instead of writing a version directly.

**`catalog:` protocol** — The specifier string written in a `package.json` dependency field (e.g., `"react": "catalog:"`) that tells pnpm to look up the version from the default catalog in `pnpm-workspace.yaml`.

**named catalog** — A catalog defined under a specific key (e.g., `catalogs.legacy`), referenced in `package.json` as `"react": "catalog:legacy"`. Used when different packages in the same monorepo need different versions of the same dependency.

**`pnpm.overrides`** — A field in the root `package.json` under the `pnpm` key that forces specific packages in the resolved dependency graph to use a particular version, regardless of what any individual manifest declares.

**scoped override** — An override entry using the `parent>child` syntax (e.g., `"request>tough-cookie": ">=4.1.3"`) that applies only when the child package is resolved as a dependency of the named parent.

**override redirect** — An override that uses the `npm:` protocol to substitute a completely different package in place of the named one (e.g., `"old-package": "npm:new-package@^2.0.0"`).

**`pnpm patch`** — A pnpm command that creates a local diff against a specific installed package version, commits it to the repo, and re-applies it on every install. Used for code-level fixes when no published version contains the needed change.

**`pnpm.patchedDependencies`** — The field in root `package.json` that records which packages have local patches applied, and where the patch files live.

**version drift** — The gradual divergence of the same dependency's version across packages in a monorepo, caused by individual packages upgrading independently. Catalogs are the primary prevention mechanism.

**transitive dependency** — A package that is not directly declared by your code but is pulled in because a package you do declare depends on it. Overrides are primarily used to control transitive dependencies.

**protocol specifier** — A string prefix in a `package.json` version field that triggers special pnpm resolution behavior. Examples: `workspace:*` for internal packages, `catalog:` for catalog entries, `npm:` for package redirects.

---

## Going Deeper

**Verify current catalog syntax in the pnpm docs.** The `catalog:` feature matured over several minor releases. Before relying on named catalogs or specific edge-case behavior, check the official pnpm documentation for the version you are running — the syntax described here is correct for recent stable releases, but defaults and edge cases around multiple catalogs can shift between versions.

**Read the `pnpm.overrides` spec carefully for nesting depth.** Scoped overrides using `parent>child` are documented to match only one level of depth in the dependency chain. The exact behavior for deeply nested chains is worth testing in a sandbox before relying on it in production.

**Study `allowedVersions` and `peerDependencyRules`.** pnpm offers finer-grained peer dependency handling through `pnpm.peerDependencyRules` in the root `package.json`. This lets you suppress false-positive peer warnings or declare that a peer is satisfied by a range you know is compatible even though the version number doesn't strictly match. It pairs naturally with overrides when you're holding a dependency at an unusual version.

**Explore `pnpm audit` for automated CVE detection.** Rather than waiting to discover that a transitive package has a vulnerability, `pnpm audit` reports known vulnerabilities in your dependency graph. Running it in CI and pairing the output with a planned override-and-remove workflow is the production-grade security hygiene pattern.

**Next rung — L10: Migration and Architecting a pnpm-Based Repo.** The final lesson takes everything you've built — the store, the symlinked layout, the lockfile, workspaces, filtering, and now catalogs and overrides — and applies it to the full lifecycle problem: migrating an existing project to pnpm, hardening the monorepo for production CI with store caching, and making and defending the architectural tradeoffs that distinguish a thoughtful pnpm setup from one that just happened to end up there.
