# Config, Modes, and Environment Variables
> **The VITE_ prefix is a security boundary, not a convention**: only explicitly opted-in variables ever reach the browser.

**Tier:** Novice  ·  **Lesson handle:** Write a `vite.config.ts` with a resolve alias and a custom mode, create `.env` / `.env.production` / `.env.staging` files, expose a `VITE_`-prefixed variable through `import.meta.env`, and prove that non-prefixed secrets never reach the client bundle.

---

## Intuition

Imagine your project has two kinds of information: things the browser needs to know (the API base URL your frontend calls, the analytics key for tracking page views) and things the browser must never see (your database password, your payment provider secret key, your internal service credentials).

The naïve approach — put everything in a `.env` file and let the build tool decide — is exactly the kind of mistake that has shipped database credentials to production JavaScript bundles. Vite's answer is to draw a hard line and make you opt in deliberately on both sides of it.

Think of the `VITE_` prefix like a customs checkpoint at an international border. Everything in your environment file sits on the server side of the border. If a variable doesn't have a stamp that says `VITE_`, customs will not let it through. The variable will exist for build-time tooling (plugins, your config file, server-side logic), but it will never be written into the JavaScript bundle that ships to users. If a variable does carry the `VITE_` stamp, it passes through, gets baked into the bundle as a literal string, and is accessible at runtime via `import.meta.env.VITE_YOUR_KEY`.

That is the entire mental model. Everything else in this lesson is the machinery that implements it.

---

## What's actually happening

### The config file and `defineConfig`

Vite looks for `vite.config.ts` (or `.js`, `.mjs`, `.cjs`) in your project root. Because it's executed by Node before any browser code runs, you can use full Node APIs and imports.

The `defineConfig` helper is just an identity function — it takes a config object and returns it unchanged. Its only job is to give TypeScript (and your editor) the type information it needs to autocomplete every option. Without it you'd need a JSDoc comment pointing at the `UserConfig` type. With it you get IntelliSense for free.

```ts
// vite.config.ts — simplest possible form
import { defineConfig } from 'vite'

export default defineConfig({
  // options go here
})
```

### The function form: branching on command and mode

The object form is fine when your config is static, but real projects need different behavior in different situations: maybe you want source maps only during development, or a CDN base path only in production. For this, `defineConfig` accepts a function instead of an object.

```ts
export default defineConfig(({ command, mode, isSsrBuild, isPreview }) => {
  // command is 'serve' during `vite dev` and 'build' during `vite build`
  // mode is 'development', 'production', or any custom mode string
  return {
    // conditional options based on command/mode
  }
})
```

The `command` parameter is `'serve'` whenever you run `vite` / `vite dev` / `vite serve`, and `'build'` when you run `vite build`. The `mode` parameter is the currently active mode string. Two additional flags — `isSsrBuild` and `isPreview` — let you distinguish SSR builds from regular builds and `vite preview` from `vite dev`.

Crucially, the function form is how you read env variables inside the config itself. The `.env` files are loaded after the config is first parsed (because the config can change where env files live via `envDir` and `root`), so you cannot simply reference `import.meta.env` inside `vite.config.ts`. Instead you use the `loadEnv` helper, which Vite exports, to manually pull in env values at config time.

### Key config options you'll use every day

**`root`** — the directory Vite treats as the project root. Defaults to the directory containing `vite.config.ts`. Relative paths elsewhere in the config are resolved against this.

**`base`** — the public base path for all URLs in the built output. Defaults to `/`. Set it to `/my-app/` if your app is served from a subdirectory, or to a full CDN URL like `https://cdn.example.com/assets/` for asset delivery.

**`publicDir`** — files placed here are served at the root URL as-is during dev and copied verbatim (without hashing) into the build output. Defaults to `public/`. Files in `publicDir` bypass Vite's module pipeline entirely — no imports, no transforms, no content hashing.

**`resolve.alias`** — maps import prefixes to real paths. The classic use case is replacing deep relative imports (`../../components/Button`) with clean absolute-looking ones (`@/components/Button`).

```ts
import { defineConfig } from 'vite'
import path from 'node:path'

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
    },
  },
})
```

Always use absolute paths for the alias target. Vite will not resolve relative target values against the filesystem — they'll be treated as-is and will likely break.

**`define`** — performs compile-time string replacement across your source. Before building, Vite does a find-and-replace: wherever it sees the key as a literal identifier, it substitutes the value. This is how you can expose constants that don't go through the env-variable system. The replacement is textual, not semantic — the value string is injected as-is into the source, so it needs to be valid JavaScript (wrap strings in `JSON.stringify`).

```ts
export default defineConfig({
  define: {
    __APP_VERSION__: JSON.stringify('1.4.2'),
    __FEATURE_FLAGS__: JSON.stringify({ newDashboard: true }),
  },
})
```

**`envPrefix`** — the prefix filter that decides which env variables pass through to the client. Defaults to `'VITE_'`. You can change it to any string, or to an array of strings. Setting it to `''` (empty string) is an error — Vite will throw — because it would expose every env variable including secrets.

### Modes

A mode is a named slot that controls two things simultaneously: which `.env` files get loaded, and what `import.meta.env.MODE` reports at runtime.

Vite ships with two built-in modes:
- **`development`** — activated by `vite dev`. `import.meta.env.DEV` is `true`, `import.meta.env.PROD` is `false`.
- **`production`** — activated by `vite build`. `import.meta.env.DEV` is `false`, `import.meta.env.PROD` is `true`.

You can define your own modes — `staging`, `qa`, `canary`, anything — and activate them with the `--mode` flag:

```bash
vite build --mode staging
```

This is not just a naming convention. Running with `--mode staging` causes Vite to load `.env.staging` and `.env.staging.local` in addition to the base `.env` and `.env.local` files. It also sets `import.meta.env.MODE` to `'staging'` and, by default, keeps `import.meta.env.PROD` as `true` (because you're still running a production build command). You can override this by setting `NODE_ENV` in the env file if needed, but the usual approach is to let the command determine `DEV`/`PROD` and let the mode name drive your own application logic.

### `.env` file loading order and precedence

Vite loads env files in this order (later files win on conflicts):

1. `.env` — always loaded
2. `.env.local` — always loaded; conventionally gitignored so it holds machine-local secrets
3. `.env.[mode]` — loaded only when that mode is active (e.g., `.env.staging`)
4. `.env.[mode].local` — loaded only for that mode; also gitignored

Shell environment variables (those already set when you run `vite`) take highest precedence — they are never overwritten by `.env` files.

One point that trips people up: **`.env` files are not loaded when the config file is first evaluated**. Vite reads the config first to discover options like `root` and `envDir` (which change where the env files live), then loads the env files. This means you cannot reference `import.meta.env` inside `vite.config.ts`. Use `loadEnv` instead (demonstrated in the workflow below).

### `import.meta.env` built-ins

Regardless of what you put in your `.env` files, Vite always populates these properties on `import.meta.env`:

| Property | Value |
|---|---|
| `MODE` | The active mode string (`'development'`, `'production'`, `'staging'`, …) |
| `DEV` | `true` when the dev server is running |
| `PROD` | `true` when built for production |
| `SSR` | `true` when running server-side rendering |
| `BASE_URL` | The value of the `base` config option |

Put together, a typical `import.meta.env` object looks like this at runtime in a staging build:

```ts
{
  VITE_APP_NAME: "MyApp",
  VITE_API_URL: "https://staging-api.example.com",
  MODE: "staging",
  DEV: false,
  PROD: true,
  SSR: false,
  BASE_URL: "/",
}
```

Note `DATABASE_URL` and `INTERNAL_SECRET` from the `.env` files never appear here — only `VITE_`-prefixed keys and the built-ins make it into this object.

These are **statically replaced** at build time — the bundler finds every reference to `import.meta.env.PROD` in your source and replaces it with the literal `true` or `false`. This means dead-code elimination works: an `if (import.meta.env.DEV) { ... }` block will be completely stripped from production builds.

Consequence of static replacement: **dynamic access does not work**. You cannot do `import.meta.env[someVariable]`. The substitution is a text transform, not a runtime lookup, so the full dotted path must be written out literally. If you ever need to reference `import.meta.env` as a string in source (for example, in a comment or a log message), you can break it with a Unicode zero-width space: `'import.meta​.env.MODE'`.

### `process.env` vs `import.meta.env`

`process.env` is a Node.js concept. In browser code, `process.env` is not available natively. Some older tools (Create React App, older Webpack setups) polyfilled it and shim `process.env.NODE_ENV`. Vite does not do this by default. Vite's browser runtime uses `import.meta.env` exclusively. If you have dependencies that reference `process.env.NODE_ENV`, Vite shims that one specific variable to keep compatibility, but do not rely on `process.env` for your own code in a Vite project. Use `import.meta.env` instead.

---

## The workflow (copy this)

### Step 1: Scaffold the project (if starting fresh)

```bash
npm create vite@latest my-app -- --template vanilla-ts
cd my-app
npm install
```

### Step 2: Write the config file

Replace `vite.config.ts` with this:

```ts
import { defineConfig, loadEnv } from 'vite'
import path from 'node:path'

export default defineConfig(({ command, mode }) => {
  // Load env file based on `mode` in the current working directory.
  // The third argument '' loads ALL env vars, not just VITE_-prefixed ones.
  // This lets us read secrets inside the config without exposing them to client.
  const env = loadEnv(mode, process.cwd(), '')

  console.log('Config running. mode =', mode, '| command =', command)
  // env.DATABASE_URL is available here (for build tooling only, never bundled)
  // env.VITE_API_URL is also available here

  return {
    base: '/',

    resolve: {
      alias: {
        // Now you can write: import Button from '@/components/Button'
        '@': path.resolve(__dirname, './src'),
      },
    },

    define: {
      // Statically replaced at build time — shows up as a literal string in output
      __BUILD_TIME__: JSON.stringify(new Date().toISOString()),
    },

    build: {
      sourcemap: command === 'serve', // source maps only in dev
    },
  }
})
```

### Step 3: Create your `.env` files

Create these four files in the project root:

**.env** — base variables, all environments:
```
# Shared across all modes
VITE_APP_NAME=MyApp
VITE_API_URL=http://localhost:3000

# Secret — no VITE_ prefix, never reaches the bundle
DATABASE_URL=postgres://localhost/mydb_dev
INTERNAL_SECRET=super-secret-do-not-expose
```

**.env.production** — overrides for production builds:
```
VITE_API_URL=https://api.example.com
DATABASE_URL=postgres://prod-host/mydb_prod
```

**.env.staging** — overrides for staging builds:
```
VITE_API_URL=https://staging-api.example.com
DATABASE_URL=postgres://staging-host/mydb_staging
```

**.env.local** — machine-local secrets (add to `.gitignore`):
```
# Only on your machine — never committed
INTERNAL_SECRET=my-local-override
```

Make sure `.env.local` and `*.local` are in your `.gitignore`.

### Step 4: Use `import.meta.env` in source code

In `src/main.ts`:

```ts
// These work — VITE_ prefix means they're bundled
console.log('App name:', import.meta.env.VITE_APP_NAME)
console.log('API URL:', import.meta.env.VITE_API_URL)
console.log('Mode:', import.meta.env.MODE)
console.log('Is dev?', import.meta.env.DEV)
console.log('Is prod?', import.meta.env.PROD)

// The custom define replacement from vite.config.ts
console.log('Built at:', __BUILD_TIME__)
```

### Step 5: Run in different modes and observe

```bash
# Development mode (default for dev server)
npx vite dev
# import.meta.env.MODE === 'development'
# import.meta.env.VITE_API_URL === 'http://localhost:3000'

# Production build (default mode: 'production')
npx vite build
# import.meta.env.MODE === 'production'
# import.meta.env.VITE_API_URL === 'https://api.example.com'  (from .env.production)

# Staging build (custom mode)
npx vite build --mode staging
# import.meta.env.MODE === 'staging'
# import.meta.env.VITE_API_URL === 'https://staging-api.example.com'  (from .env.staging)
```

### Step 6: Prove that secrets don't reach the bundle

After running `npx vite build`, search the output for the secret:

```bash
# Should find nothing — the secret was never bundled
grep -r "super-secret-do-not-expose" dist/

# Should find nothing — DATABASE_URL has no VITE_ prefix
grep -r "DATABASE_URL" dist/

# Should find the value — it has VITE_ prefix
grep -r "MyApp" dist/
```

Open `dist/assets/*.js` in a text editor and search for `INTERNAL_SECRET`. You will find it nowhere. Search for `MyApp` and you will find it as a literal string.

---

## Produce the artifact

Here is the complete skeleton. Fill in your real values and delete the comments before committing.

**`vite.config.ts`**
```ts
import { defineConfig, loadEnv } from 'vite'
import path from 'node:path'

export default defineConfig(({ command, mode }) => {
  const env = loadEnv(mode, process.cwd(), '')
  // env.DATABASE_URL, env.SOME_SECRET — available here, never bundled
  // env.VITE_API_URL — also available here, and will be bundled

  return {
    base: '/',                          // change to '/subpath/' or CDN URL as needed

    resolve: {
      alias: {
        '@': path.resolve(__dirname, './src'),
      },
    },

    define: {
      __APP_VERSION__: JSON.stringify(process.env.npm_package_version),
    },

    server: {
      port: 5173,
    },

    build: {
      sourcemap: command === 'serve',
    },
  }
})
```

**`.env`**
```
VITE_APP_NAME=YourApp
VITE_API_URL=http://localhost:3000
DATABASE_URL=postgres://localhost/yourdb
```

**`.env.production`**
```
VITE_API_URL=https://api.yourdomain.com
DATABASE_URL=postgres://prod-host/yourdb_prod
```

**`.env.staging`**
```
VITE_API_URL=https://staging.api.yourdomain.com
DATABASE_URL=postgres://staging-host/yourdb_staging
```

**`.env.local`** (gitignored)
```
DATABASE_URL=postgres://localhost/yourdb_local
INTERNAL_ADMIN_KEY=your-local-dev-key
```

**`src/main.ts`** (usage)
```ts
const apiUrl = import.meta.env.VITE_API_URL
const appName = import.meta.env.VITE_APP_NAME
const isDev = import.meta.env.DEV
const mode = import.meta.env.MODE

console.log(`[${appName}] running in ${mode} mode`)
console.log(`API: ${apiUrl}`)
```

---

## Pitfalls

### Pitfall 1: Forgetting the `VITE_` prefix and wondering why the variable is undefined

**Symptom:** `import.meta.env.MY_KEY` is `undefined` at runtime even though `MY_KEY=hello` is in your `.env`.

**Fix:** Rename the variable to `VITE_MY_KEY` in the `.env` file and update the reference to `import.meta.env.VITE_MY_KEY`. If the variable is a secret and should not reach the browser, access it only inside `vite.config.ts` via `loadEnv` — do not prefix it.

---

### Pitfall 2: Trying to use `import.meta.env` inside `vite.config.ts`

**Symptom:** You write `import.meta.env.VITE_API_URL` inside `defineConfig` and get `undefined` or a syntax error.

**Why:** The config file runs in Node, not in the browser transform pipeline. The `.env` files haven't been loaded yet when the config is first evaluated.

**Fix:**
```ts
import { defineConfig, loadEnv } from 'vite'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')
  // Now env.VITE_API_URL works
  console.log(env.VITE_API_URL)
  return { /* ... */ }
})
```

---

### Pitfall 3: Dynamic `import.meta.env` access

**Symptom:** You write `import.meta.env[key]` where `key` is a variable, and the value is always `undefined`.

**Why:** Static replacement is textual. At build time, Vite replaces the literal strings `import.meta.env.VITE_FOO` wherever they appear. It cannot know what `key` will be at runtime, so it cannot substitute anything.

**Fix:** Always write out the full property path: `import.meta.env.VITE_FOO`. If you need to select among several env vars, use a plain object:

```ts
const apis = {
  us: import.meta.env.VITE_API_URL_US,
  eu: import.meta.env.VITE_API_URL_EU,
}
const api = apis[region]  // this is fine — the env accesses are static
```

---

### Pitfall 4: Using a relative path for `resolve.alias` target

**Symptom:** Imports using the alias fail to resolve or resolve to the wrong file.

**Fix:** Always use `path.resolve(__dirname, './src')` or `new URL('./src', import.meta.url).pathname`, not `'./src'`. Relative strings in alias targets are not resolved against the config file location — they're treated as-is, which is almost never what you want.

---

### Pitfall 5: `.env.local` committed to git

**Symptom:** Secrets intended for local development appear in the repository.

**Fix:** Add this to your `.gitignore`:
```
.env.local
.env.*.local
```
Vite's project templates do this by default, but if you scaffolded your project another way, check your `.gitignore` before committing.

---

### Pitfall 6: Setting `envPrefix` to an empty string

**Symptom:** Vite throws an error: `envPrefix option contains empty string, which could lead to unexpected exposure of sensitive information`.

**Why:** `envPrefix: ''` would match every variable, including `DATABASE_URL`, `SECRET_KEY`, and everything in your shell environment. Vite refuses to let this happen.

**Fix:** Either leave `envPrefix` at its default (`'VITE_'`) or set it to a specific non-empty prefix. If you need to expose an un-prefixed variable, use `define` in the config:
```ts
define: {
  MY_PUBLIC_CONSTANT: JSON.stringify('visible-to-browser'),
}
```

---

### Pitfall 7: Expecting `process.env` to work in browser code

**Symptom:** `process.env.NODE_ENV` works but `process.env.VITE_API_URL` is undefined.

**Why:** Vite shims `process.env.NODE_ENV` specifically for library compatibility, but it does not polyfill `process.env` as a general object. Vite is an ES-module-first tool and uses `import.meta.env` for the browser context.

**Fix:** Replace all `process.env.VITE_*` references in browser code with `import.meta.env.VITE_*`. In Node-side code (config, plugins, server scripts) `process.env` continues to work normally.

---

### Pitfall 8: Mode does not equal `NODE_ENV`

**Symptom:** You run `vite build --mode staging` and expect `import.meta.env.PROD` to be `false`, but it's `true`.

**Why:** The mode name is decoupled from the `DEV`/`PROD` boolean. `PROD` is derived from the `NODE_ENV` environment variable. When you run `vite build`, `NODE_ENV` defaults to `'production'` regardless of `--mode`. The `--mode` flag controls which `.env.[mode]` files load and what `import.meta.env.MODE` reports — it does not flip `PROD` to `false`.

**Fix:** If your staging environment truly needs `import.meta.env.PROD === false`, set `NODE_ENV=development` in `.env.staging`. Otherwise, use `import.meta.env.MODE === 'staging'` in your application logic rather than relying on `PROD`.

---

## Terms used

**`defineConfig`** — A Vite-exported identity function that wraps your config object (or function) solely to enable TypeScript/editor type checking and autocompletion. It has no runtime effect.

**Function form** — Passing a function (rather than an object) to `defineConfig`. The function receives `{ command, mode, isSsrBuild, isPreview }` and returns a config object. This is the mechanism for conditional configuration.

**`command`** — One of `'serve'` (during `vite dev`) or `'build'` (during `vite build`). Available in the function form of `defineConfig`.

**`mode`** — A string naming the active environment slot. Built-in values are `'development'` and `'production'`. Custom modes are activated with `--mode <name>`. Controls which `.env.[mode]` files load and the value of `import.meta.env.MODE`.

**`base`** — The public URL path under which the app's assets are served. Baked into all asset URLs in the build output. Must end with `/`.

**`publicDir`** — Directory of static files served verbatim (no transforms, no hashing). Defaults to `public/`. Files here are referenced by URL path, not imported in JavaScript.

**`resolve.alias`** — A mapping from import prefixes to filesystem paths, allowing short imports like `@/utils/format` to resolve to `src/utils/format`.

**`define`** — Config option that performs compile-time string replacement in source code. Values must be valid JSON-serializable JavaScript expressions.

**`envPrefix`** — The prefix filter (default `'VITE_'`) that controls which variables from `.env` files are bundled into client code. Variables not matching the prefix are available in the config but never in the browser bundle.

**`.env` file** — A plaintext key=value file loaded by Vite (via the `dotenv` library under the hood). Supports four variants per mode: `.env`, `.env.local`, `.env.[mode]`, `.env.[mode].local`.

**`.env.local`** — A `.env` file that should never be committed. Intended for machine-specific overrides and secrets. Should be gitignored.

**`import.meta.env`** — The browser-side object through which Vite exposes environment variables and built-in constants (`MODE`, `DEV`, `PROD`, `SSR`, `BASE_URL`). Properties are statically replaced at build time.

**Static replacement** — The mechanism by which Vite (and later Rollup/Rolldown during the build) substitutes literal references to `import.meta.env.VITE_FOO` with their actual values before bundling. Enables dead-code elimination but prohibits dynamic key access.

**`loadEnv(mode, cwd, prefix?)`** — A Vite-exported helper that manually loads `.env` files for a given mode, for use inside `vite.config.ts`. Pass `''` as the prefix to load all variables including non-`VITE_` ones.

**`process.env`** — Node.js's environment variable object. Available in `vite.config.ts` and server-side code. Not polyfilled in browser bundles (except `process.env.NODE_ENV` specifically).

---

## Going deeper

You now control Vite's configuration surface: conditional config by command and mode, alias resolution, the security boundary of the `VITE_` prefix, and compile-time replacement with `define`. Everything from here builds on this foundation.

**What to study next:**

- **MDN: ES Modules and `import.meta`** — understanding why `import.meta` exists at all (it's part of the ES module spec, not a Vite invention) helps you reason about what Vite is doing when it populates `import.meta.env`.
- **`dotenv` library docs** — Vite uses `dotenv` under the hood to parse `.env` files; knowing the parsing rules (multiline values, quoting, comments) prevents subtle surprises.
- **Vite `envDir` config option** — if your `.env` files live somewhere other than the project root, `envDir` is how you tell Vite where to look.

**Bridge to rung 5 (Assets, CSS, and Static Handling):** Now that you control where files go and what gets exposed, the next rung asks what happens to the files themselves — images, stylesheets, fonts, and arbitrary binary assets. Vite treats these through a query-suffix system (`?url`, `?raw`, `?worker`, `?inline`) and makes placement decisions (imported vs. `public/`) carry semantic weight. Once you understand the config model here, the asset model will feel like a natural extension of the same philosophy: explicit opt-in, sensible defaults, and no surprises about what ships to production.
