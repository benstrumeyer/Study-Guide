# Config, Transforms, and TypeScript
> **You own the pipeline**: understand every field in `jest.config.ts` so you can wire TypeScript, path aliases, and the right environment from scratch — and justify each choice to a teammate.

**Tier:** Advanced  ·  **Lesson handle:** Stand up Jest on a TypeScript project from scratch — pick and justify a transform, wire `moduleNameMapper` for path aliases, set the right `testEnvironment`, and add a `setupFilesAfterEnv` file — then explain each config field to a teammate.

---

## Intuition

Picture Jest as a movie projector. Your test files are the film reels — but they arrive in raw, unprocessed form: TypeScript syntax, JSX, CSS imports, path aliases like `@/utils`. The projector cannot run raw film. It needs a **lab** to develop the negatives first.

The `jest.config` file is the blueprint for that lab. It answers four questions:

1. **Which files are the film?** (`testMatch` / `testPathPattern`)
2. **Which lab develops them?** (`transform` — the transformer)
3. **What screen do we project onto?** (`testEnvironment` — browser-shaped or Node-shaped globals)
4. **What do we hang on the walls before anyone walks in?** (`setupFilesAfterEnv` — global mocks, matchers, polyfills)

Everything else — `moduleNameMapper`, `moduleDirectories`, presets — are refinements of those four concerns. Once you see it that way, a config file stops being a wall of mystery keys and becomes a readable set of answers to specific questions.

The single trickiest decision is which "lab" (transformer) you pick for TypeScript. This lesson is largely about that choice, because it shapes your CI speed, your error feedback, and your team's day-to-day workflow.

---

## What's Actually Happening

### The transform pipeline

When Jest encounters a file to run, it does not execute it as raw source. It first checks `transform`: an ordered map of regular-expression patterns to transformer packages. If a file's path matches a pattern, the corresponding transformer gets the raw source text and returns a CommonJS module string (or an ES module, depending on config). Jest then evaluates that string in an isolated VM context.

```
raw .ts file
     ↓
  transform (e.g. ts-jest, SWC, babel-jest)
     ↓
 CommonJS / ESM string
     ↓
  Jest's module registry (VM context)
     ↓
  test runs
```

Critically, **the transform happens per-file, at runtime**, not as a separate ahead-of-time build step. This is why Jest can run individual test files in isolation and why `--watch` can re-run only what changed.

### Two families of TypeScript transformer

There are two philosophically different ways to handle TypeScript in a transformer:

**Type-checking transformers (`ts-jest`)**
These call the TypeScript compiler (`tsc`) under the hood. They parse the AST, resolve types, and emit diagnostics. A type error in your source *fails the test run* before the test even executes. The price is speed: invoking the full compiler per file is slow, especially in large projects.

**Type-stripping transformers (Babel with `@babel/preset-typescript`, SWC-based transformers like `@swc/jest`)**
These treat TypeScript as "JavaScript with annotations that we erase." They do no type inference, no cross-file type resolution — they just strip the type syntax and hand the result to Jest. A type error in your source is *invisible* to the test run; you only catch it when you run `tsc --noEmit` separately (typically in CI). The payoff is dramatic speed: SWC is written in Rust and can be 10–30x faster than `ts-jest` depending on project size.

Neither is objectively correct. The choice is a team policy decision:

| | ts-jest | babel-jest / @swc/jest |
|---|---|---|
| Type errors caught in tests? | Yes | No |
| Speed | Slower | Faster |
| Config complexity | Moderate | Low |
| Monorepo / project refs | Supported | Simpler |
| Good when | You want the compiler as a first-class gate | You run `tsc` separately and want fast feedback |

Most modern projects with good CI pipelines pick a fast stripper and run `tsc --noEmit` as a separate CI step. This separates concerns cleanly: Jest answers "does the logic behave correctly?", the compiler answers "are the types correct?".

### testEnvironment

Every Jest worker runs your code inside a simulated environment that provides globals. There are two built-in options:

- **`node`** — pure Node.js globals only (`process`, `Buffer`, `setTimeout`, etc.). No `window`, no `document`. This is the correct choice for backend code, CLI utilities, and pure library logic.
- **`jsdom`** — a DOM simulation (via the `jsdom` package) that adds `window`, `document`, `localStorage`, `fetch` (in newer versions), and the rest of the browser API surface. This is the correct choice for React components, browser utilities, and anything that touches the DOM.

`jsdom` is heavier. Using it for a backend-only test suite adds startup cost and can introduce subtle fake-DOM bugs. Starting from Jest 27, the default flipped from `jsdom` to `node`, so if you upgrade and your React tests suddenly fail with "document is not defined", this is why.

You can also set the environment per-file with a docblock:

```ts
/**
 * @jest-environment jsdom
 */
```

This is useful in a monorepo where most files use `node` but a few component test files need the DOM.

### moduleNameMapper

Jest's module resolver runs before Node's. `moduleNameMapper` intercepts `require()` or `import` calls whose path matches a regex and substitutes a different path or module. Two canonical uses:

**Path aliases**: If your `tsconfig.json` maps `@/*` to `./src/*`, TypeScript understands it but Node (and Jest) does not. You must teach Jest the same mapping.

```js
moduleNameMapper: {
  '^@/(.*)$': '<rootDir>/src/$1',
}
```

**Asset stubs**: CSS, image, and SVG imports will crash Jest because they are not valid JavaScript. You stub them out with a tiny identity module.

```js
moduleNameMapper: {
  '\\.(css|scss|sass)$': '<rootDir>/__mocks__/styleMock.js',
  '\\.(png|jpg|svg|gif)$': '<rootDir>/__mocks__/fileMock.js',
}
```

Order matters: Jest evaluates patterns top-to-bottom and stops at the first match.

### setupFilesAfterEnv

These files run *after* the test framework is installed but *before* any tests execute. They have access to `describe`, `it`, `expect`, and all Jest globals. Common uses:

- Extending `expect` with custom matchers (`@testing-library/jest-dom` adds `.toBeInTheDocument()`, etc.)
- Installing global mocks (e.g., mocking `fetch` with `whatwg-fetch` or `jest-fetch-mock`)
- Configuring global `beforeEach`/`afterEach` cleanup (e.g., `@testing-library/react`'s cleanup hook)

Contrast with `setupFiles` (no "AfterEnv"): those run *before* the framework is installed, so `expect` doesn't exist yet. They're for polyfills and environment preparation, not for Jest-specific setup.

### Presets

A preset is a shareable config object — essentially someone else's `jest.config` that you spread into yours. Common ones:

- **`ts-jest`'s preset** — wires `transform` and some `moduleFileExtensions` for TypeScript automatically.
- **`@testing-library/jest-dom`** — not a Jest preset but a `setupFilesAfterEnv` package.
- **`jest-expo`** / **React Native presets** — handle the Metro-like resolution and platform-specific module maps that React Native requires. They remap native modules, set the right environment, and configure the transform for JSX and TypeScript in one shot.
- **`nx`/`turborepo` presets** — configure `roots`, `testMatch`, and `cacheDirectory` for monorepo layouts where each package has its own `jest.config.js` but shares a root config.

A preset reduces boilerplate but hides decisions. Know what a preset does before committing to it; if you can't explain each field it injects, you cannot debug it when it breaks.

```json
// jest.config.json — a preset spreads its own transform/testMatch/etc.
// into this config before your own fields are applied
{
  "preset": "ts-jest",
  "testEnvironment": "node"
}
```

---

## The Workflow (Copy This)

This procedure stands up Jest on a TypeScript project using `@swc/jest` (fast, type-stripping) with `jsdom`, path aliases, and a `setupFilesAfterEnv` file. Adapt the transformer step if you choose `ts-jest` instead.

**Step 1 — Install dependencies**

```bash
# Core
npm install --save-dev jest @types/jest

# Fast TypeScript transformer (SWC-based)
npm install --save-dev @swc/jest @swc/core

# jsdom environment (needed if you test browser / React code)
npm install --save-dev jest-environment-jsdom

# Optional: DOM matchers for React Testing Library
npm install --save-dev @testing-library/jest-dom
```

If you prefer `ts-jest` instead of SWC, replace the SWC packages with:
```bash
npm install --save-dev ts-jest
```

**Step 2 — Write `jest.config.ts`**

```ts
import type { Config } from 'jest';

const config: Config = {
  // --- 1. What screen are we projecting onto?
  testEnvironment: 'jest-environment-jsdom',   // swap for 'node' on backend projects

  // --- 2. Which lab develops the film?
  transform: {
    '^.+\\.(t|j)sx?$': ['@swc/jest', {
      jsc: {
        parser: { syntax: 'typescript', tsx: true },
        transform: { react: { runtime: 'automatic' } },
      },
    }],
  },

  // --- 3. Which files are the film?
  testMatch: [
    '**/__tests__/**/*.[jt]s?(x)',
    '**/?(*.)+(spec|test).[jt]s?(x)',
  ],

  // --- 4. Teach Jest your path aliases
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
    '\\.(css|scss|sass|less)$': '<rootDir>/__mocks__/styleMock.js',
    '\\.(png|jpg|jpeg|gif|svg|webp)$': '<rootDir>/__mocks__/fileMock.js',
  },

  // --- 5. Extensions Jest will resolve (order matters)
  moduleFileExtensions: ['ts', 'tsx', 'js', 'jsx', 'json', 'node'],

  // --- 6. Run after framework is installed
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
};

export default config;
```

**Step 3 — Create asset stub files**

```js
// __mocks__/styleMock.js
module.exports = {};

// __mocks__/fileMock.js
module.exports = 'test-file-stub';
```

**Step 4 — Create `jest.setup.ts`**

```ts
// jest.setup.ts
import '@testing-library/jest-dom';   // extends expect with .toBeInTheDocument() etc.

// Add any global beforeEach/afterEach cleanup here, e.g.:
// import { cleanup } from '@testing-library/react';
// afterEach(cleanup);  // Usually auto-configured by RTL; include explicitly if needed.
```

**Step 5 — Add `tsconfig` path aliases (if not already present)**

```json
// tsconfig.json (excerpt)
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

`tsc` uses `paths`; Jest uses `moduleNameMapper`. They must match each other, but they are independent systems — changing one does not change the other.

**Step 6 — Add scripts to `package.json`**

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "typecheck": "tsc --noEmit"
  }
}
```

Note the separate `typecheck` script. If you chose `@swc/jest`, your test run will not catch type errors — `npm run typecheck` (run in CI alongside `npm test`) is how you close that gap.

**Step 7 — Verify with a smoke test**

```ts
// src/__tests__/smoke.test.ts
import { add } from '@/math/add';   // uses the path alias

describe('path alias resolution', () => {
  it('resolves @/ to src/', () => {
    expect(add(1, 2)).toBe(3);
  });
});
```

```ts
// src/math/add.ts
export const add = (a: number, b: number): number => a + b;
```

Run `npm test`. If the alias resolves and the assertion passes, every layer of the config is wired correctly.

---

## Produce the Artifact

Here is the complete annotated config you should be able to produce and explain line-by-line. Think of this as the reference card.

```ts
// jest.config.ts
import type { Config } from 'jest';

const config: Config = {
  //
  // ENVIRONMENT
  // Which DOM/Node globals exist during tests?
  // 'node'               — backend, CLI, pure library (default since Jest 27)
  // 'jest-environment-jsdom' — browser/React components
  //
  testEnvironment: 'jest-environment-jsdom',

  //
  // TRANSFORM
  // How do .ts/.tsx/.js files become runnable code?
  //
  // Option A — fast, type-stripping (SWC):
  transform: {
    '^.+\\.(t|j)sx?$': ['@swc/jest', {
      jsc: {
        parser: { syntax: 'typescript', tsx: true },
        transform: { react: { runtime: 'automatic' } },
      },
    }],
  },
  //
  // Option B — type-checking (ts-jest):
  // transform: {
  //   '^.+\\.tsx?$': ['ts-jest', { tsconfig: './tsconfig.json' }],
  // },

  //
  // FILE DISCOVERY
  // Which files are tests? (Default covers most conventions)
  //
  testMatch: [
    '**/__tests__/**/*.[jt]s?(x)',
    '**/?(*.)+(spec|test).[jt]s?(x)',
  ],

  // Ignore compiled output and node_modules
  testPathIgnorePatterns: ['/node_modules/', '/dist/'],

  //
  // MODULE RESOLUTION OVERRIDES
  // Intercepts require/import before Node sees them.
  //
  moduleNameMapper: {
    // Path alias: mirrors tsconfig "paths"
    '^@/(.*)$': '<rootDir>/src/$1',

    // Asset stubs: prevent CSS/image imports from crashing
    '\\.(css|scss|sass|less)$': '<rootDir>/__mocks__/styleMock.js',
    '\\.(png|jpg|jpeg|gif|svg|webp|ico)$': '<rootDir>/__mocks__/fileMock.js',
  },

  //
  // EXTENSION RESOLUTION ORDER
  // Jest tries these suffixes when an import has no extension.
  //
  moduleFileExtensions: ['ts', 'tsx', 'js', 'jsx', 'json', 'node'],

  //
  // GLOBAL SETUP (runs after test framework is installed)
  // Use for: custom matchers, global mocks, RTL cleanup.
  //
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],

  //
  // COVERAGE (optional — only active with --coverage flag)
  //
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/index.ts',     // barrel files: usually just re-exports, low value
  ],
  coverageThresholds: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80,
    },
  },
  coverageDirectory: 'coverage',
};

export default config;
```

---

## Pitfalls

### 1. "Cannot use import statement in a module" — transform not covering a dependency

**Symptom:** Jest crashes on an import statement inside `node_modules`.
**Cause:** By default, Jest does not transform `node_modules` (for speed). Some packages ship as pure ESM with no CommonJS build, which Jest's default Node environment cannot evaluate.
**Fix:** Add the offending package to `transformIgnorePatterns`'s exception list:

```ts
// Override the default to allow specific packages through the transformer
transformIgnorePatterns: [
  '/node_modules/(?!(some-esm-package|another-package)/)',
],
```

The double negative reads: "ignore node_modules EXCEPT for these packages." This is one of the most common breakages when adding a new ESM-only dependency.

---

### 2. Path alias works in app but fails in tests

**Symptom:** `Cannot find module '@/utils/format'` only in Jest.
**Cause:** `tsconfig.json` `paths` and Jest `moduleNameMapper` are independent. TypeScript's compiler uses one; Jest uses the other. Changing one does not automatically update the other.
**Fix:** Keep them in sync manually. Some teams use `tsconfig-paths-jest` or a helper like `pathsToModuleNameMapper` from `ts-jest` to derive the Jest map from the `tsconfig` automatically:

```ts
import { pathsToModuleNameMapper } from 'ts-jest';
import { compilerOptions } from './tsconfig.json';

const config: Config = {
  moduleNameMapper: pathsToModuleNameMapper(compilerOptions.paths, {
    prefix: '<rootDir>/',
  }),
};
```

This keeps a single source of truth and eliminates drift.

---

### 3. Using `ts-jest` but skipping type checking for speed — and getting neither

**Symptom:** You installed `ts-jest` hoping for type safety, but the test run still feels slow without catching many type errors.
**Cause:** `ts-jest` by default performs full type-checking, but some teams set `diagnostics: false` to silence errors without realizing they also lost the safety they paid for in speed.
**Fix:** Be explicit about your policy. Either:
- Keep diagnostics on and accept the speed cost (valid choice for smaller projects)
- Turn diagnostics off and add `tsc --noEmit` to CI (the clean separation approach)
- Switch to SWC and run `tsc --noEmit` in CI (fastest, same safety level as above)

Do not accidentally land in the middle: slow because you are using `ts-jest`, but with `diagnostics: false` so you are not catching errors either.

---

### 4. `setupFilesAfterEnv` vs `setupFiles` confusion

**Symptom:** You put `import '@testing-library/jest-dom'` in `setupFiles` and `expect` is undefined, causing a crash.
**Cause:** `setupFiles` runs before the test framework loads — there is no `expect` yet.
**Fix:** Move Jest-aware setup (custom matchers, calls to `jest.mock()`, anything that needs `expect` or `describe`) to `setupFilesAfterEnv`. Reserve `setupFiles` for pure environment setup: polyfills, environment variable initialization, global patches that don't require Jest's API.

---

### 5. Wrong `testEnvironment` for your project type

**Symptom A:** Backend tests pass locally but `window is not defined` errors appear when CI upgrades Jest.
**Cause:** Old Jest defaulted to `jsdom`; new Jest defaults to `node`. Your backend tests never needed jsdom but tolerated it.
**Fix:** Explicitly set `testEnvironment: 'node'` for backend projects. Never rely on the default.

**Symptom B:** React component tests fail with `document is not defined` after upgrading.
**Cause:** Same default flip.
**Fix:** Set `testEnvironment: 'jest-environment-jsdom'` explicitly and install the package separately (it was bundled before but is now external).

---

### 6. `jest.config.ts` itself is not transformed

**Symptom:** `SyntaxError: Cannot use import statement` on the config file itself.
**Cause:** `jest.config.ts` is read by Jest before the transform pipeline is configured. It needs to be compiled separately. Jest uses `ts-node` or `esbuild-register` to handle this, but only if the right packages are installed.
**Fix:** Either:
- Install `ts-node` (and set `"ts-node"` in `tsconfig`) so Jest can parse `jest.config.ts` at startup, or
- Rename your config to `jest.config.js` and use CommonJS (`module.exports = { ... }`). This removes the chicken-and-egg problem entirely and is still perfectly valid.

Many teams keep the config in `.js` for this reason, even when the rest of the project is TypeScript.

---

### 7. Monorepo: tests from the wrong package leaking in

**Symptom:** Running `jest` from the repo root picks up tests across all packages, making `--watch` unusably slow and mixing coverage numbers.
**Cause:** `testMatch` globs across all subdirectories if `roots` or `projects` is not set.
**Fix:** Either run Jest from inside each package directory (common with `nx run package:test` or `turbo run test`), or use the `projects` field to register each package:

```ts
const config: Config = {
  projects: [
    '<rootDir>/packages/api/jest.config.ts',
    '<rootDir>/packages/web/jest.config.ts',
  ],
};
```

Each package config sets its own `testEnvironment`, `transform`, and `roots`. The root config orchestrates them.

---

## Terms Used

**transform**
A `jest.config` field mapping regex patterns to transformer packages. Each matched source file is passed through the transformer before Jest executes it.

**transformer**
A package that converts one file format into runnable JavaScript. Examples: `@swc/jest`, `ts-jest`, `babel-jest`.

**type-checking transformer**
A transformer (like `ts-jest`) that invokes the TypeScript compiler, resolves types, and emits type errors during the test run.

**type-stripping transformer**
A transformer (like `@swc/jest` or `babel-jest` with `@babel/preset-typescript`) that erases TypeScript syntax without performing type inference. Faster; requires a separate `tsc --noEmit` step for type safety.

**testEnvironment**
Determines which global object surface is available to tests. `node` gives Node.js globals; `jest-environment-jsdom` adds a simulated browser DOM.

**jsdom**
A JavaScript implementation of the browser's DOM and Web APIs, used by `jest-environment-jsdom` to simulate a browser inside Node.js.

**moduleNameMapper**
A `jest.config` field that intercepts `import`/`require` calls matching a regex and redirects them to a different module or path. Used for path aliases and asset stubs.

**setupFilesAfterEnv**
A list of script paths that Jest runs after installing the test framework but before running any tests. Has access to all Jest globals. Used for custom matchers, global mocks, and shared `beforeEach`/`afterEach` hooks.

**setupFiles**
A list of script paths that Jest runs before installing the test framework. Used for polyfills and environment initialization; does not have access to Jest's API.

**transformIgnorePatterns**
A list of regex patterns. Files whose paths match are excluded from transformation. Defaults to ignoring all of `node_modules`.

**preset**
A shareable `jest.config` object distributed as an npm package. Spreads its fields into your config, reducing boilerplate. Examples: `ts-jest/presets/default`, `jest-expo`.

**moduleFileExtensions**
The ordered list of file extensions Jest appends when resolving an import with no extension. The order determines which `.ts` file wins over a `.js` file of the same name.

**`<rootDir>`**
A Jest token that resolves to the directory containing `jest.config.*` (or the `package.json` with a `jest` key). Use it in path strings instead of `__dirname` to keep configs portable.

**asset stub**
A tiny fake module (`module.exports = {}` or `module.exports = 'stub'`) returned by `moduleNameMapper` in place of CSS or image files. Prevents Jest from crashing on non-JavaScript imports.

**path alias**
A short import prefix (e.g., `@/components/Button`) that maps to an absolute path (e.g., `src/components/Button`). Defined in `tsconfig.json` `paths` for the compiler and mirrored in `moduleNameMapper` for Jest.

---

## Going Deeper

**What to study next:**

1. **`tsc` project references** — If your monorepo grows large, TypeScript's `--build` mode and `composite: true` projects let the compiler cache incremental output. Understanding how `ts-jest` interacts with project references (it has dedicated support) becomes important before the suite slows down unacceptably.

2. **ESM in Jest** — The Jest ecosystem has been migrating toward native ES module support for several years. Running Jest with `--experimental-vm-modules` and `"type": "module"` in `package.json` changes how `jest.mock()` hoisting works (L06) and how transforms export their result. If your project is fully ESM, study the experimental ESM docs carefully before assuming CommonJS patterns apply.

3. **Custom environments** — You can write your own `testEnvironment` class by extending `jest-environment-node` or `jest-environment-jsdom`. This is how tools like `jest-environment-miniflare` simulate Cloudflare Workers. Useful if you're testing code that runs in a non-browser, non-Node runtime.

4. **`globalSetup` and `globalTeardown`** — These run once before and after the entire suite (not per-worker), with no access to Jest globals. They're the right place for spinning up a test database or a local server. Contrast with `setupFilesAfterEnv`, which runs in every worker before every test file.

**Bridge to L09:** You now control how tests are compiled and what environment they run in. The next rung takes the suite as a whole: how many workers should run in parallel, how to shard across CI machines, how to read coverage reports without worshipping the number, and how to hunt down the open handles and zombie workers behind flaky runs. Configuration was about making the suite correct; L09 is about making it fast and trustworthy at scale.
