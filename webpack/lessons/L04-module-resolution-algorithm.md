# The Module Resolution Algorithm
> **Every "Module not found" has a cause**: webpack turns each import string into a real file path using a deterministic algorithm — and you can learn to trace it by hand.

**Tier:** Novice  ·  **Lesson handle:** Diagnose and fix a real "Module not found" chain: add an alias to kill `../../../` import noise, set `resolve.extensions` so `.ts/.tsx` imports work without extensions, and trace by hand how webpack resolves one bare-package import through `node_modules` and the package's `exports` field.

---

## Intuition

Imagine you are the new hire at a large office building. On your first day, someone hands you a sticky note that says "go talk to **Jordan**." No last name, no room number, no floor. You have to figure out who Jordan is and where they sit.

You follow the same procedure every time:
1. First you check your personal contacts — is "Jordan" someone you know by a short name or nickname (an alias)?
2. If not, you check whether the name looks like a precise address: "Jordan, third floor, east wing, desk 14." If it does, you go directly there (absolute path).
3. If it starts with "the person two desks to my left" you navigate relative to *your* current seat (relative path).
4. If none of the above apply, you walk to the company directory on the ground floor, look Jordan up under the J section, find a department, find a room, and walk there (node_modules walk-up for bare specifiers).

Webpack's **resolver** does the exact same four-step dance every time it encounters an `import`. The sticky note is the import string. The office building is your file system. The company directory is `node_modules`. The process is fully predictable — and that predictability is the key to debugging it.

The goal of this lesson is to make you fluent enough in the algorithm that you can look at any failing `import` and immediately say: "webpack tried these three paths in this order, and none of them existed — here is why."

---

## What's actually happening

### The three specifier shapes

Every import string falls into exactly one of three shapes. Webpack identifies the shape first, then applies a different resolution strategy.

**Relative specifiers** start with `./` or `../`:

```js
import utils from './utils';
import config from '../../config/defaults';
```

The resolver anchors the search at the directory of the file doing the importing. No surprises.

**Absolute specifiers** start with `/` (on Unix-like systems) or a drive letter (Windows). They are taken literally. Almost nobody writes these by hand in application code, but they appear in programmatic webpack API usage.

**Bare specifiers** are everything else:

```js
import React from 'react';
import { merge } from 'lodash-es';
import something from '@myorg/shared';
```

No `./`, no `/`. Webpack treats these as package names and kicks off a `node_modules` walk-up.

### Step 1: Is there an alias?

Before doing anything else, webpack checks `resolve.alias`. An alias is a simple key-to-value rewrite rule applied to the raw import string. If a match is found, the rewritten string replaces the original, and resolution continues with the new string.

```js
// webpack.config.js
module.exports = {
  resolve: {
    alias: {
      '@utils': path.resolve(__dirname, 'src/utils'),
      '@components': path.resolve(__dirname, 'src/components'),
    },
  },
};
```

Now `import Button from '@components/Button'` is rewritten to an absolute path before any directory walk begins. The `@` prefix is just a convention — you could use any string as the key. The value must be an absolute path (use `path.resolve`).

There is also an **exact alias** variant. If you append `$` to the key, the alias only applies when the import string is exactly that string, not a prefix:

```js
alias: {
  // Only 'react' exactly — not 'react-dom' or 'react/jsx-runtime'
  'react$': path.resolve(__dirname, 'vendor/preact-compat'),
}
```

### Step 2: Does the path point to a file?

Once webpack has a candidate path (after alias rewriting, or directly from a relative/absolute specifier), it tries to resolve it to an actual file.

First it tries the path exactly as given. If `src/utils/format` resolves to a real file at that exact path — done.

If that fails, it appends each extension from `resolve.extensions` in order and re-checks. The default list is roughly `['.js', '.json', '.wasm']`. The first path that exists on disk wins.

```js
resolve: {
  extensions: ['.ts', '.tsx', '.js', '.jsx', '.json'],
}
```

With this config, `import { format } from './utils/format'` will try:
1. `./utils/format` (exact)
2. `./utils/format.ts`
3. `./utils/format.tsx`
4. `./utils/format.js`
5. `./utils/format.jsx`
6. `./utils/format.json`

**The order matters.** If you have both `format.ts` and `format.js`, the TypeScript file wins because `.ts` appears first. This is usually what you want, but it is something to be aware of.

### Step 3: Is the path a directory?

If the candidate path is a directory (rather than a file), webpack does not give up. It looks inside for a "main file" using two sub-strategies.

**Sub-strategy A: `package.json` lookup.** If the directory contains a `package.json`, webpack reads the fields listed in `resolve.mainFields` (in order) and uses the first one that exists as the actual file path. The default `mainFields` depend on the webpack `target`:

- For browser targets: `['browser', 'module', 'main']`
- For node targets: `['module', 'main']`

The `browser` field exists because some packages ship different code for browser vs. node environments. The `module` field is the ESM build (important for tree-shaking, covered in L07). The `main` field is the classic CommonJS entry.

**Sub-strategy B: `resolve.mainFiles`.** If there is no `package.json`, or none of the `mainFields` matched, webpack falls back to looking for a file whose name matches one of the `resolve.mainFiles` entries (default: `['index']`), again trying each extension from `resolve.extensions`.

So a directory import of `./components/Button` might resolve as:
1. `./components/Button/package.json` → read `browser` field → use that path
2. If no `package.json`, try `./components/Button/index.ts`, `./components/Button/index.tsx`, etc.

### Step 4: The node_modules walk-up (bare specifiers only)

For bare specifiers, webpack needs to find the package directory itself before it can look inside it. It walks *up* the directory tree from the importing file, appending `node_modules` at each level and checking whether the package name exists there.

Given a file at `/project/src/features/auth/login.js` importing `'react'`, webpack checks:
1. `/project/src/features/auth/node_modules/react/`
2. `/project/src/features/node_modules/react/`
3. `/project/src/node_modules/react/`
4. `/project/node_modules/react/`
5. `/node_modules/react/`
6. (continues to filesystem root)

The first directory that exists wins. This walk-up behavior is what allows monorepos and nested package installations to work. You can override the directories searched with `resolve.modules` — the default is `['node_modules']`, but you can add your own directories to be searched as if they were `node_modules`:

```js
resolve: {
  modules: [path.resolve(__dirname, 'src'), 'node_modules'],
}
```

With this config, bare specifiers that are not real npm packages can resolve against `src/` as a root, letting you write `import Button from 'components/Button'` without any `./`. This works but is somewhat magical — aliases are usually more explicit and debuggable.

### Step 5: The `exports` field (modern packages)

Once webpack has found the package directory (say `/project/node_modules/some-lib/`), it reads that package's `package.json`. Modern packages use the `exports` field, which is a more powerful replacement for `main`. It maps public import paths to actual files and can serve different files based on **condition names**.

```json
{
  "exports": {
    ".": {
      "import": "./dist/esm/index.js",
      "require": "./dist/cjs/index.js",
      "types": "./dist/types/index.d.ts"
    },
    "./utils": {
      "import": "./dist/esm/utils.js",
      "require": "./dist/cjs/utils.js"
    }
  }
}
```

The condition names (`import`, `require`, `types`, `browser`, `node`, `development`, `production`, etc.) are evaluated against `resolve.conditionNames` in your webpack config. Webpack selects the first matching condition.

The `exports` field also acts as an **allowlist** — if a path is not listed in `exports`, webpack will refuse to resolve it, even if the file physically exists. This is a deliberate encapsulation mechanism. If you get a resolution error for a path that does exist on disk, check whether the package uses `exports` and whether that sub-path is exported.

```mermaid
flowchart TD
    A["import string"] --> B{"Alias match in resolve.alias?"}
    B -->|"yes"| C["Rewrite specifier to alias target"]
    B -->|"no"| D{"Specifier shape?"}
    C --> D
    D -->|"relative ./ or ../"| E["Resolve against importing file's directory"]
    D -->|"absolute"| F["Use path literally"]
    D -->|"bare (e.g. react)"| G["Walk up node_modules from importing file"]
    E --> H{"Exact file exists?"}
    H -->|"yes"| Z["Resolved"]
    H -->|"no"| I["Try each resolve.extensions in order"]
    I --> J{"File found, or is it a directory?"}
    J -->|"file found"| Z
    J -->|"directory"| K["Read package.json mainFields,<br/>or fall back to mainFiles/index"]
    K --> Z
    G --> L{"Package directory found?"}
    L -->|"no"| M["Module not found"]
    L -->|"yes"| N["Read package.json exports field<br/>(or mainFields if no exports)"]
    N --> Z
```
*The resolver's four-step dance, condensed into the decisions it actually makes.*

### Symlinks and `resolve.symlinks`

When packages are linked via `npm link`, `yarn link`, or a workspace `node_modules` symlink, the symlink target may live outside your project root. By default, webpack resolves symlinks to their real path before starting resolution (`resolve.symlinks: true`). This can cause subtle issues in monorepos where the same package appears at two real paths.

If you are using a workspace manager that deliberately keeps symlinks unresolved (e.g., pnpm's approach in some configurations), set `resolve.symlinks: false` to tell webpack to treat the symlink path as the real path.

### TypeScript paths and how they relate

TypeScript has its own path mapping system (`paths` in `tsconfig.json`) that parallels webpack aliases. TypeScript uses these for type-checking; webpack knows nothing about them unless you bridge the gap. The two most common bridges are:

1. **Mirror them manually.** Maintain matching entries in both `tsconfig.json` `paths` and `webpack.config.js` `resolve.alias`. Tedious but explicit.
2. **Use `tsconfig-paths-webpack-plugin`.** This plugin reads your `tsconfig.json` and registers each `paths` entry as a webpack alias automatically. One source of truth.

If TypeScript compiles without errors but webpack says "Module not found," the paths are not being bridged — this is one of the most common TypeScript+webpack traps.

---

## The workflow (copy this)

Use this procedure any time you see a "Module not found" error.

**1. Read the error message carefully.** Webpack prints the exact import string and the file that contained it. Copy both.

**2. Identify the specifier shape.** Does the import string start with `./` or `../` (relative), `/` (absolute), or nothing (bare)?

**3. Check for aliases.** If you have `resolve.alias` configured, check whether the import string matches any alias key. If it does, apply the rewrite mentally and restart from step 2 with the new string.

**4. For relative/absolute paths:**
   - Construct the candidate path: directory of the importing file + import string.
   - Check whether that exact file exists on disk.
   - If not, append each extension from `resolve.extensions` and check again.
   - If still not found, treat the candidate as a directory and look for `index.*` or check the directory's `package.json`.

**5. For bare specifiers:**
   - Walk up from the importing file's directory, checking `node_modules/<package-name>/` at each level.
   - Once the package directory is found, read its `package.json`.
   - Check the `exports` field first (if present). Match the import sub-path (e.g., `'lodash-es/merge'` → sub-path `'./merge'`) against the exports map. Apply condition names.
   - If no `exports` field, fall back to `mainFields` order.

**6. Identify the gap.** At which step did the chain break? Common causes:
   - File exists but with a different extension not in `resolve.extensions`
   - Alias missing or pointing to wrong path
   - Package's `exports` does not expose the sub-path you're importing
   - Package not installed (`node_modules` missing entirely)
   - Symlink resolution issue in a monorepo

**7. Fix it at the right level.** Don't just add an alias to paper over a missing package — install the package. Don't add an extension to `resolve.extensions` that doesn't match your source files. Be precise.

---

## Produce the artifact

Below is a complete, annotated webpack config that demonstrates all the resolution knobs from this lesson. Fill in the paths for your project and delete the sections you don't need.

```js
// webpack.config.js
const path = require('path');

module.exports = {
  entry: './src/index.ts',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
  },
  mode: 'development',

  resolve: {
    // 1. Extensions webpack will try (in order) when no extension is given.
    //    Put your primary language's extension first.
    extensions: ['.ts', '.tsx', '.js', '.jsx', '.json'],

    // 2. Aliases: rewrite an import prefix to an absolute path.
    //    Eliminates ../../../ noise. Use path.resolve for safety.
    alias: {
      '@src':        path.resolve(__dirname, 'src'),
      '@components': path.resolve(__dirname, 'src/components'),
      '@utils':      path.resolve(__dirname, 'src/utils'),
      '@hooks':      path.resolve(__dirname, 'src/hooks'),
      // Exact alias (only matches 'lodash', not 'lodash/merge'):
      // 'lodash$': path.resolve(__dirname, 'src/vendor/my-lodash.js'),
    },

    // 3. Where to look for bare-specifier packages.
    //    Usually just ['node_modules']. Add a directory here to make
    //    its contents importable as bare specifiers (use with care).
    modules: ['node_modules'],

    // 4. Which package.json fields to use as the "main" entry for a package.
    //    Order matters: first match wins.
    //    For a browser build, 'browser' and 'module' before 'main'.
    mainFields: ['browser', 'module', 'main'],

    // 5. Condition names matched against the package.json "exports" field.
    //    Webpack merges your list with its own defaults.
    //    Add 'development' or 'production' to activate env-specific exports.
    conditionNames: ['browser', 'import', 'require'],

    // 6. Set to false if you use pnpm or a workspace setup that should
    //    NOT resolve symlinks to their real path.
    symlinks: true,
  },

  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: 'ts-loader',
        exclude: /node_modules/,
      },
    ],
  },
};
```

**The tsconfig-paths bridge** (if you use TypeScript `paths`):

```js
// Install: npm install --save-dev tsconfig-paths-webpack-plugin
const TsconfigPathsPlugin = require('tsconfig-paths-webpack-plugin');

module.exports = {
  // ...
  resolve: {
    extensions: ['.ts', '.tsx', '.js'],
    plugins: [
      new TsconfigPathsPlugin({
        configFile: './tsconfig.json',
        // Only bridge paths; don't interfere with other resolution
      }),
    ],
  },
};
```

**Trace exercise — do this once by hand:**

Pick any bare-specifier import in your project (say `import { useState } from 'react'`). Then:

1. Open your terminal and run `ls node_modules/react/` to confirm the package directory exists.
2. Run `cat node_modules/react/package.json | grep -E '"exports"|"main"|"module"|"browser"'` to see which fields are present.
3. Follow the algorithm: does `exports` exist? What does the `'.'` entry map to under the `'import'` condition? Open that file.
4. You just traced a real resolution chain end to end.

---

## Pitfalls

**Pitfall 1: Extension list does not include your file's extension**

Symptom: `Module not found: Error: Can't resolve './Button'` even though `Button.tsx` clearly exists.

Cause: The default `resolve.extensions` does not include `.tsx`. Webpack tried `Button`, `Button.js`, `Button.json`, `Button.wasm` — and stopped.

Fix: Add `.tsx` (and `.ts`) to `resolve.extensions`. Put them before `.js` so TypeScript files win when both exist.

---

**Pitfall 2: Alias points to a directory but is used as a file**

Symptom: `Module not found` for `import something from '@utils'` after adding an alias for `@utils`.

Cause: The alias maps `@utils` to `src/utils/` (a directory). When the import string is just `'@utils'` with nothing after it, webpack treats the alias target as a directory and looks for an index file. If there is no `src/utils/index.ts`, it fails.

Fix: Either import a specific file (`import x from '@utils/format'`) or create `src/utils/index.ts` that re-exports everything.

---

**Pitfall 3: Package uses `exports` but you are importing an internal path**

Symptom: `Module not found: Error: Package path ./internal/helpers is not exported from package some-lib`.

Cause: The package author intentionally did not list `./internal/helpers` in the `exports` map. The file physically exists but is considered private.

Fix: Import from a public export instead (check the package's documentation or its `exports` map). If you are the package author, add the path to `exports`. Do not use the `resolve.fallback` hack to bypass this — the package is signaling intent.

---

**Pitfall 4: TypeScript compiles fine but webpack fails**

Symptom: `tsc` succeeds with no errors. Webpack says "Module not found" for a path alias.

Cause: TypeScript's `paths` and webpack's `resolve.alias` are independent systems. TypeScript used its own resolver (which knows about `paths`); webpack used its own (which does not, unless you connect them).

Fix: Use `tsconfig-paths-webpack-plugin`, or manually mirror every `tsconfig.json` `paths` entry into `webpack.config.js` `resolve.alias`. Keep them in sync — a mismatch between the two is a maintenance hazard.

---

**Pitfall 5: Monorepo symlink resolution causes duplicate module instances**

Symptom: In a monorepo with `npm link` or Yarn workspaces, you get "two copies of React" errors, or context/state that should be shared is not.

Cause: With `resolve.symlinks: true` (the default), webpack resolves `node_modules/my-package` to its real path (e.g., `/project/packages/my-package/`). Inside that package, its own `node_modules/react` resolves to a different physical copy than the one at `/project/node_modules/react`. Now there are two React instances.

Fix: Add an alias that forces all React imports to the same physical copy:

```js
alias: {
  'react': path.resolve(__dirname, 'node_modules/react'),
  'react-dom': path.resolve(__dirname, 'node_modules/react-dom'),
}
```

Or set `resolve.symlinks: false` if your workspace manager handles deduplication at the symlink level (verify that it actually does before flipping this).

---

**Pitfall 6: `resolve.modules` used instead of aliases, creating ambiguity**

Symptom: A bare import like `import Button from 'Button'` resolves sometimes and fails other times depending on build order or file location.

Cause: Adding `src/` to `resolve.modules` makes every directory inside `src/` act like a top-level package name. If two directories share a name at any level, resolution becomes ambiguous.

Fix: Use `resolve.alias` with explicit, prefixed keys instead. Aliases are unambiguous and self-documenting. Reserve `resolve.modules` for cases where you genuinely want an entire directory tree treated as a package registry (rare outside certain monorepo setups).

---

**Pitfall 7: Forgetting `path.resolve()` in alias values**

Symptom: The alias appears correct but webpack still can't find the file.

Cause: Alias values must be absolute paths. Writing `alias: { '@utils': 'src/utils' }` gives webpack a relative string, which it treats as a bare specifier and tries to find in `node_modules`.

Fix: Always wrap alias values in `path.resolve(__dirname, '...')`. The `__dirname` variable gives the absolute path to the directory containing `webpack.config.js`, making the alias anchor correct regardless of where you run the build from.

---

## Terms used

**Specifier** — The raw string inside an `import` or `require` call (e.g., `'./utils'`, `'react'`, `'@myorg/shared/Button'`).

**Relative specifier** — A specifier starting with `./` or `../`. Resolved relative to the importing file's directory.

**Bare specifier** — A specifier with no leading path separator. Treated as a package name; triggers the `node_modules` walk-up.

**resolver** — The subsystem inside webpack (implemented by the `enhanced-resolve` package) that converts specifiers into absolute file paths.

**`resolve.extensions`** — The ordered list of file extensions webpack appends to extensionless import strings when searching for a file.

**`resolve.alias`** — A map from import prefix strings to absolute paths. Applied before any other resolution step. Rewrites the specifier.

**Exact alias** — An alias key ending with `$` that only matches the import string exactly, not as a prefix.

**`resolve.modules`** — The list of directories webpack searches for bare-specifier packages. Default: `['node_modules']`.

**`resolve.mainFields`** — The ordered list of `package.json` fields webpack reads to find a package's main entry file when resolving a directory import.

**`exports` field** — A `package.json` key that maps sub-paths and condition names to actual files. Acts as an explicit allowlist of public paths. Takes precedence over `main`/`module`/`browser` when present.

**condition names** — Labels like `import`, `require`, `browser`, `node`, `development`, `production` that match branches of the `exports` map. Controlled via `resolve.conditionNames`.

**node_modules walk-up** — The algorithm for finding a bare-specifier package: walk from the importing file's directory toward the filesystem root, checking `node_modules/<package>` at each level.

**`resolve.symlinks`** — When `true` (default), webpack resolves symbolic links to their real path before resolving. Set to `false` to treat the symlink path as canonical.

**`tsconfig-paths-webpack-plugin`** — A webpack resolver plugin that reads TypeScript `paths` from `tsconfig.json` and registers them as webpack aliases, keeping the two systems in sync.

**`enhanced-resolve`** — The npm package that implements webpack's resolver. It is a separate, composable library — webpack just calls it. Understanding it at this depth is not required for day-to-day work, but knowing it exists helps when reading webpack internals.

---

## Going deeper

**Inspect resolution in practice.** Webpack's `stats` output can be verbose about module resolution when you set `stats: { moduleTrace: true }`. For deep dives, the `--display-reasons` flag (or equivalent stats option) shows you exactly which paths were tried. Pair this with a `resolve.plugins` entry using `enhanced-resolve`'s built-in logging to watch each resolution step live.

**Read the `enhanced-resolve` source.** Webpack delegates all resolution to the `enhanced-resolve` package. Its README documents every hook and plugin point. If you ever need to write a custom resolver plugin — for example, to resolve imports against a database of virtual modules — this is where to start.

**The `exports` field in depth.** The Node.js documentation for the `exports` field (applicable to both Node and webpack resolution) covers nested conditions, pattern matching (`"./features/*"`), and the `imports` field (the private counterpart to `exports`). Modern package authors should read this thoroughly; consumers should skim it to understand why some deep imports are blocked.

**Next rung — Plugins and the Build Lifecycle (L05).** Now that you can predict *what* webpack resolves, the next lesson asks: what can you do at each *stage* of the build? Loaders transform files; plugins tap into the compiler's lifecycle hooks to do everything else — injecting environment variables, emitting extra assets, or transforming the entire chunk graph. L05 shows you the Tapable hook model that makes all of that possible.
