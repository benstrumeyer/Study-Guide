# L08: Types, Observability, and Sourcemaps Across the Boundary

> **A boundary that works but can't be typed or debugged is a liability**: distribute remote `.d.ts` as a versioned contract, serve sourcemaps, and tag every error with remote name and version so a federated stack trace is attributable and readable.

**Tier:** Advanced  ·  **Lesson handle:** Type sharing set up for one exposed module so the host gets real types, plus error attribution so a thrown error reports the remote name, version, and a readable sourcemapped stack.

---

## Intuition

Imagine a factory that assembles precision machinery. One of its suppliers ships a critical component every week — a custom actuator that slots into the main housing. Early in the relationship, the supplier also sent a detailed spec sheet: dimensions, tolerances, thread pitch, expected load ratings. The factory engineers could check the part against the spec before it ever touched the assembly line. If the supplier quietly changed the thread pitch between shipments, the spec sheet would flag the mismatch. The line would catch it in QA, not when the machine seized under load in a customer's plant.

Now imagine the supplier stops sending spec sheets. They still ship the part. It might fit. It might not. You find out on the line.

That is exactly what happens when a remote module has no TypeScript declarations. The host imports it at runtime — it arrives — and if the shape has drifted since the last time anyone manually checked, you find out in production. There is no build-time verification because the bundler has no types to check against. The import specifier resolves to `any`, and `any` is the TypeScript equivalent of "trust me, it fits."

The second half of the analogy is about what happens when that part fails in the field. A field engineer gets a crash report. The serial number has been filed off the component. The report says the machine broke, but it doesn't say which supplier, which batch, which revision. The engineer has to disassemble the entire machine, identify every part by inspection, and guess. That is a federated stack trace without error attribution: a minified, anonymous explosion somewhere in a distributed system, with no provenance attached.

A boundary that works but cannot be typed or debugged is not a finished boundary — it is a liability deferred. This lesson is about closing both gaps: give the host a typed contract for what the remote exposes, and ensure that when anything goes wrong across that boundary, the error report tells you exactly which remote, which version, and which line of real source code was responsible.

---

## What's actually happening

### The type gap and why it exists

When you write a standard import in TypeScript — `import { Button } from './Button'` — the TypeScript compiler resolves the path, reads the type declarations for that module, and gives you static analysis, autocomplete, and type checking. This works because the compiler has physical access to the source or its `.d.ts` declarations at build time.

Module Federation breaks this assumption entirely. A federated import like `import('remoteName/Button')` is resolved at runtime, not at build time. The bundler emits a dynamic call that will, some time after the page loads, reach out over the network, fetch the `remoteEntry`, and pull in the module's chunk. The bundler has no idea what shape `Button` exports, because the remote's source lives in a completely different build artifact that was compiled separately and may not even exist yet when the host is built.

The result: `remoteName/Button` is typed as `any` unless you do something explicit about it. TypeScript stops helping you the moment you cross the boundary.

This is not a theoretical annoyance. It means:

- Props passed to a remote component are never checked. Remove a required prop from the remote and the host compiles clean — then breaks at runtime.
- Return types from remote utility functions are unknown. A remote that once returned `{ id: string; name: string }` can silently start returning `{ id: number; name: string }` after a refactor, and the host's code will happily dereference `.id.toUpperCase()` into a runtime error.
- Autocomplete disappears. Every interaction with a remote module is a leap of faith backed by nothing but a developer's memory.

### The two approaches to distributing types

There are two broad strategies for getting types from the remote to the host. They are not mutually exclusive; mature teams often use both together.

**Strategy 1: Publish types as an npm package.**

The remote team publishes a package — often scoped, like `@company/remote-checkout-types` — that contains only `.d.ts` files and an `index.d.ts` barrel. The host adds this package as a `devDependency`. TypeScript resolves the federated import through a module declaration in the host's type configuration that maps `remoteName/Button` to the corresponding type from the package.

You write a declaration file in the host (or in the types package itself) that looks something like this:

```typescript
// types/remotes.d.ts  (lives in host project)
declare module 'checkout/Button' {
  import type { ButtonProps } from '@company/remote-checkout-types';
  const Button: React.FC<ButtonProps>;
  export default Button;
}
```

The host's `tsconfig.json` includes this file in its `include` array or via `typeRoots`, and suddenly `import('checkout/Button')` has a real type.

The advantage of this approach: it works with any version of Module Federation, any bundler, and requires no special tooling. The disadvantage: it is manual and creates a second artifact that must be published, versioned, and kept in sync with the runtime remote. If someone deploys a new remote but forgets to publish the types package, the host's types are stale. Worse, the host will compile fine — the old types don't error — but the runtime behavior and the type contract no longer match.

**Strategy 2: Automatic type generation and distribution.**

Module Federation 2.0 introduced a type-sharing mechanism in its plugin ecosystem. The core idea: at build time, the remote runs `tsc` (or a similar mechanism) to emit `.d.ts` files for its exposed modules, and makes those declarations available alongside the `remoteEntry`. The host-side plugin fetches those declarations at build time (or when you run a type-fetching command) and drops them into a local directory that TypeScript can pick up.

The tooling involved is evolving, and the exact plugin names and option shapes vary between the Webpack, Rspack, and Vite integrations. The important conceptual points — which you can verify against current documentation for whichever stack you're using — are:

- The remote plugin takes responsibility for generating declaration files from its exposed modules as part of the build.
- The host plugin takes responsibility for fetching those files and writing them somewhere TypeScript can see them.
- This creates an automatic pipeline: when the remote ships a new version, the host can pull fresh types without anyone manually publishing an npm package.

The advantage of this approach: it removes the manual step and makes type sync automatic. The disadvantage: it adds tooling complexity, can slow builds, and is only available in the MF2 ecosystem. It is also worth being clear-eyed that the types generated by automated tooling are only as good as the source. If the remote team writes loose types internally, the distributed declarations will reflect that looseness.

In practice, many teams start with the manual npm-package approach because it is simple and predictable, then adopt automated distribution as the number of remotes grows and the manual approach becomes burdensome. Neither approach is universally correct.

### Types are the contract

This cannot be said strongly enough: in a federated system, the TypeScript type for an exposed module is not a developer convenience — it is the contract between two independently deployed codebases.

In a monorepo or single build, a breaking change to a component's props is caught immediately. TypeScript errors appear, the build fails, the developer fixes the callsites before anything ships. The type system acts as an automated contract enforcement layer, and it fires the moment the contract is violated.

In Module Federation, the remote and host are built separately. If the remote team removes a required prop, renames a function, or changes a return type, their build succeeds. If the host's type declarations are stale (or absent entirely), the host's build also succeeds. The break is invisible at build time and surfaces at runtime in production. This is the breaking-contract failure mode discussed in rung 7, but now compounded by the absence of any static check.

The discipline this demands: treat type changes in exposed modules with the same rigor as runtime API versioning. Removing a prop from an exposed component is a breaking change. Making a previously optional prop required is a breaking change. Changing the shape of a return type is a breaking change. Widening or narrowing a union type in a way that breaks downstream assumptions is a breaking change.

This means:
- Version your types in lockstep with your runtime versioning. A semantic version bump that accompanies a breaking type change is the signal the host team needs to know they must update their callsites before upgrading.
- Document the contract explicitly. The `.d.ts` file for an exposed module should be treated as public API documentation, not an implementation detail.
- Consider making breaking changes in a backward-compatible way: add the new prop alongside the old one, deprecate the old one, and only remove it in a subsequent major version. This buys the host team time to migrate without a hard cutover.

A type that silently widens — a `string` becomes `string | null` — or a prop that silently disappears will not generate a build error on a consumer with stale types. It will generate a runtime error in production, potentially at an arbitrary point after the remote was deployed. The lag between deployment and discovery can be hours or days in low-traffic paths.

### The observability gap

Type safety protects you at build time. Sourcemaps and error attribution protect you at runtime. These are separate concerns and both are necessary.

When a remote module throws an error in production, the error event handler in the host's monitoring infrastructure captures a stack trace. In an un-federated monolith, that stack trace points to a specific file and line in a single codebase. The team responsible for that file owns the bug.

In a federated system, the stack trace crosses at least two codebases. The error might originate in code that was loaded from a remote, but the error handler lives in the host. The stack frames that came from the remote are frames from a chunk the host fetched at runtime — a file the host's error reporter may know nothing about. Unless you have done explicit work to solve this, what you get is:

1. A minified stack trace with frames from multiple unknown origins.
2. No indication of which remote emitted the offending frame.
3. No indication of which version of that remote was running at the time.

The team that saw the alert (typically the host team, because it's their monitoring dashboard) cannot attribute the error to the team that owns it (the remote team). The team that owns it doesn't get the alert. The serial number has been filed off.

### Sourcemaps across the boundary

Sourcemaps translate minified, bundled code back into readable source — original filenames, original line numbers, original variable names. Every serious production deployment generates sourcemaps. The question in a federated system is where those maps live and who can access them.

Each remote is an independently built artifact. Its chunks are minified separately from the host. The sourcemaps for those chunks are produced by the remote's build pipeline and, by default, live wherever the remote's build output lives — a different origin, a different deployment, potentially a different team's infrastructure.

For a minified frame from a remote chunk to resolve in your error monitoring tool, that tool needs to be able to fetch the sourcemap for that chunk. There are two common patterns:

**Serve sourcemaps publicly alongside the chunks.** The remote's chunks are hosted at, say, `cdn.company.com/checkout/v2/Button.abc123.js`. The sourcemap lives at `cdn.company.com/checkout/v2/Button.abc123.js.map`, referenced by the `//# sourceMappingURL=` comment at the end of the chunk. The monitoring tool follows that reference and resolves the frames.

The convenience of this approach is that it requires no extra upload step. The risk is that sourcemaps expose your original source code — including comments, variable names, and sometimes logic — to anyone who fetches the `.map` file. Whether this is acceptable depends on your threat model and how sensitive the code is.

**Upload sourcemaps to your monitoring service and serve chunks without inline references.** Most professional error monitoring services (Sentry, Datadog, Bugsnag, and others) have CLI tools and SDKs for uploading sourcemaps during the build pipeline. You upload the maps alongside a release identifier, and the monitoring service uses those internally to resolve frames — the maps never need to be publicly accessible. The chunks omit the `//# sourceMappingURL=` comment (or point to a path that returns 404 for public requests) so the maps stay private.

For federated systems, this second approach requires each remote team to run their own sourcemap upload as part of their build-and-deploy pipeline, against the same monitoring organization as the host. This is an organizational coordination requirement, not just a technical one.

The practical point: if the remote team doesn't serve or upload sourcemaps, frames from remote chunks will be unresolvable minified noise to anyone debugging them. This is not a hypothetical — it is the default state for any remote that hasn't explicitly addressed sourcemaps.

### Error attribution: tagging errors with provenance

Sourcemaps tell you which line of source code failed. Error attribution tells you which remote and which version was running. These answer different questions and you need both.

Consider this scenario: your monitoring dashboard shows a spike in errors. The stack trace, even with sourcemaps resolved, shows a component that is used in three different remotes. Without attribution, you cannot tell which remote is the culprit. You might spend an hour looking at the wrong team's codebase.

Attribution means embedding provenance metadata — remote name, build identifier, version — into the error context so that every error event carries the information needed to route it to the right team and correlate it with the right deployment.

The mechanism varies by monitoring tool, but the pattern is consistent: when a remote loads, capture its identity and attach it to the error reporting context. In MF2's runtime plugin system, there are lifecycle hooks that fire when a remote is initialized. This is the right place to capture the remote's name and version and attach them to your monitoring SDK's scope or context.

A simplified, generic illustration of the pattern:

```typescript
// In the host's MF runtime configuration
// This is illustrative — exact hook names vary by MF2 plugin version
const runtimePlugin = () => ({
  name: 'error-attribution-plugin',
  beforeLoadRemote({ id, options }) {
    // Called before each remote's entry is fetched
    // 'id' and 'options' shape varies — consult your MF2 version's plugin docs
    return { id, options };
  },
  afterLoadRemote({ id, remoteInfo }) {
    // Called after a remote successfully initializes
    // Attach provenance to your monitoring SDK
    monitoringSDK.setTag(`remote.${id}.version`, remoteInfo?.version ?? 'unknown');
    monitoringSDK.setTag(`remote.${id}.buildId`, remoteInfo?.buildId ?? 'unknown');
  },
  errorLoadRemote({ id, error }) {
    // Called when a remote fails to load entirely
    error.message = `[remote:${id}] ${error.message}`;
    monitoringSDK.captureException(error, {
      tags: { remoteName: id, errorType: 'load-failure' }
    });
    throw error;
  }
});
```

The exact API surface of MF2 runtime plugins has been evolving — check the current documentation for your specific version rather than copying hook names verbatim. The intent here is to illustrate the insertion point: runtime hooks around remote loading give you a clean place to capture identity and annotate errors.

Beyond the plugin hook, you should also embed provenance in the remote's `remoteEntry` itself. One common pattern: include a `version` and `buildId` field in the remote's exposed manifest or as a non-executed export from the entry. The host can read these at load time and store them for later error attribution.

### The standard to hold

The operational bar for a federated system is: no error should reach you without telling you which remote, which version, and which line.

If an error report omits the remote name, you cannot route it to the right team.
If it omits the version, you cannot correlate it with a deployment and establish whether a recent rollout caused it.
If the stack trace is unresolved minified noise, you cannot identify the line and the fix will take substantially longer.

Any federated error that falls short of this standard is a debugging liability. The cost of that liability compounds with scale: more remotes, more teams, more independent deployments, and the probability of an ambiguous error that consumes hours of the wrong people's time grows rapidly.

---

## The workflow (copy this)

**Goal:** Give the host real TypeScript types for one exposed module, and ensure that when that module throws in production, the error report names the remote, its version, and a readable line of source.

**Step 1 — Audit what the host currently sees.**

Open your host project and write a test import:

```typescript
// In any host file
const { default: MyComponent } = await import('remoteName/MyComponent');
```

Hover over `MyComponent` in your editor. If it says `any`, you have the type gap. If TypeScript errors on the import path entirely, you may also need a module declaration.

**Step 2 — Choose your type distribution strategy.**

For a single remote in a smaller team: use the manual npm-package approach. Create a `@company/remote-name-types` package with `.d.ts` files for each exposed module.

For multiple remotes in a larger organization, or if you are already on MF2: evaluate the automated type plugin available in your toolchain. Read the current documentation for whichever MF2 adapter you use (webpack, rspack, or vite) to understand the current plugin API and configuration.

**Step 3 — Author or generate the `.d.ts` for the exposed module.**

If going manual, run `tsc --declaration --emitDeclarationOnly` in the remote project to emit `.d.ts` files, then package and publish them.

If going automated, configure the remote-side plugin to emit type declarations as part of the build. The host-side plugin should be configured to fetch them. Verify by checking that a types directory in the host project is populated after running the host's type-fetch command or build.

**Step 4 — Wire the types into the host.**

Add a declaration file to the host project (if manual):

```typescript
// host/src/types/remotes.d.ts
declare module 'remoteName/MyComponent' {
  import type { MyComponentProps } from '@company/remote-name-types';
  const MyComponent: React.FC<MyComponentProps>;
  export default MyComponent;
}
```

If using automated distribution, the plugin may generate this file for you. Either way, ensure `tsconfig.json` picks it up.

**Step 5 — Verify the types are live.**

Go back to your test import. Hover over `MyComponent` again — you should now see the real type, not `any`. Test autocomplete on the component's props. Intentionally pass a wrong prop type and confirm TypeScript errors at the callsite.

**Step 6 — Configure sourcemap output for the remote.**

In the remote's bundler config, ensure `devtool` (webpack/rspack) or the equivalent sourcemap setting (vite) is set to an appropriate sourcemap mode for production — typically something that emits separate `.map` files rather than inlining them or omitting them.

Decide whether to serve publicly or upload to your monitoring service. If uploading, add the monitoring SDK's CLI to the remote's CI pipeline and run the upload step after the build, keyed to the same release identifier the host uses.

**Step 7 — Embed version and build ID in the remote.**

In the remote's build configuration, inject the package version and a build identifier (commit SHA, CI run ID, or timestamp) into the bundle:

```javascript
// In remote's webpack/rspack config (illustrative)
new webpack.DefinePlugin({
  '__REMOTE_NAME__': JSON.stringify('checkout'),
  '__REMOTE_VERSION__': JSON.stringify(process.env.npm_package_version),
  '__REMOTE_BUILD_ID__': JSON.stringify(process.env.CI_COMMIT_SHA ?? 'local'),
})
```

Expose these as a lightweight module if you want the host to read them at load time:

```typescript
// remote/src/meta.ts (add to exposes)
export const remoteMeta = {
  name: __REMOTE_NAME__,
  version: __REMOTE_VERSION__,
  buildId: __REMOTE_BUILD_ID__,
};
```

**Step 8 — Add the attribution hook in the host.**

At host initialization, after loading each remote, read its meta and attach it to your monitoring context. The exact mechanism depends on whether you are using MF2 runtime plugins, a dynamic remote loader, or manual `loadRemote` calls. The pattern in all cases is the same: capture identity at load time and propagate it to the error reporting scope.

**Step 9 — Test the full attribution pipeline.**

Add a deliberate throw in the remote module:

```typescript
// In the exposed remote module — remove after testing
throw new Error('Attribution test error');
```

Deploy to a non-production environment where sourcemaps are configured. Trigger the error. Check your monitoring dashboard:

- Does the error show the remote name?
- Does it show the version or build ID?
- Does the stack trace resolve to a readable filename and line number?

If all three are yes, the pipeline is working. Remove the test throw.

**Step 10 — Document the checklist and enforce it for new remotes.**

Add the checklist (see next section) to your federation onboarding documentation. Every new remote should meet this bar before its first production deployment.

---

## Produce the artifact

The artifact for this lesson is two things: a type-sharing setup note for one exposed module, and an error attribution hook. They are captured in a template you can adapt for your specific stack.

---

**Type sharing setup note (adapt per remote)**

```markdown
## Type Contract: [remoteName]/[ExposedModule]

Remote: checkout
Exposed key: Button
Distribution method: [manual npm package | MF2 type plugin]
Types package (if manual): @company/checkout-types v1.2.0
Declaration file in host: host/src/types/remotes.d.ts

### Type contract for checkout/Button

Props exported:
- label: string (required)
- onClick: () => void (required)
- variant: 'primary' | 'secondary' (optional, default 'primary')
- disabled: boolean (optional, default false)

Breaking change policy:
- Removing a prop = major version bump
- Adding required prop = major version bump
- Narrowing a type = major version bump
- Adding optional prop = minor version bump
- Widening a type = minor version bump (document explicitly)

Last verified match between types package and deployed remote: [date]
```

---

**Error attribution hook (generic, adapt to your MF2 plugin API)**

```typescript
// host/src/federation/attributionPlugin.ts
// Adapt hook names to your actual MF2 runtime plugin API version.
// The intent: capture remote identity at load time and attach to error context.

import type { MonitoringSDK } from './monitoring'; // your actual SDK import

export function createAttributionPlugin(monitoring: MonitoringSDK) {
  const loadedRemotes: Record<string, { version: string; buildId: string }> = {};

  return {
    name: 'error-attribution',

    // Fires after a remote has loaded successfully.
    // Hook name and signature: check your MF2 version's plugin documentation.
    onRemoteLoaded(remoteId: string, remoteInfo: Record<string, unknown>) {
      const version = (remoteInfo?.version as string) ?? 'unknown';
      const buildId = (remoteInfo?.buildId as string) ?? 'unknown';

      loadedRemotes[remoteId] = { version, buildId };

      monitoring.setContext('federation', loadedRemotes);
    },

    // Fires when a remote fails to load.
    // Hook name and signature: check your MF2 version's plugin documentation.
    onRemoteLoadError(remoteId: string, error: Error) {
      const annotated = new Error(`[remote:${remoteId}] ${error.message}`);
      annotated.stack = error.stack;

      monitoring.captureException(annotated, {
        tags: {
          'federation.remoteName': remoteId,
          'federation.errorType': 'load-failure',
        },
      });

      // Re-throw so the caller's error boundary can handle the UX fallback.
      throw annotated;
    },
  };
}
```

---

**Checklist: what every federated error report must contain**

```markdown
## Federated Error Attribution Checklist

Before a remote is considered production-ready for observability:

### Types
- [ ] All exposed modules have TypeScript declarations (no `any` in host)
- [ ] Type declarations are versioned alongside the runtime remote
- [ ] Breaking type changes trigger a major semver bump
- [ ] Host type declarations are verified to match deployed remote version

### Sourcemaps
- [ ] Remote build emits separate .map files (not inline, not omitted)
- [ ] Sourcemaps are either:
      (a) served publicly alongside chunks, OR
      (b) uploaded to monitoring service during CI
- [ ] Uploaded sourcemaps are keyed to the same release identifier used in error tagging

### Error attribution
- [ ] Remote embeds __REMOTE_NAME__, __REMOTE_VERSION__, __REMOTE_BUILD_ID__ at build time
- [ ] Host reads these at load time and sets them in monitoring context
- [ ] A test error in the remote resolves with:
      - Remote name visible in monitoring
      - Version / build ID visible
      - Stack trace resolves to readable source filename and line
- [ ] Load failures (remoteEntry unreachable) are caught, tagged, and reported

### Standard: no federated error reaches the team without naming:
1. Which remote emitted it
2. Which version of that remote was running
3. Which line of real source code (via sourcemaps)
```

---

## Pitfalls

**Pitfall 1: Shipping remotes as any-typed**

The tell: `import('remoteName/Foo')` resolves to `any` in the host. Props are not checked. Autocomplete does not work. TypeScript is silent when the remote's exported shape changes.

Fix: Add at minimum a hand-authored `declare module` declaration in the host for each consumed remote module. This takes less than five minutes per exposed module and immediately restores type safety. Treat this as a prerequisite for declaring a federated integration complete, not a nice-to-have.

---

**Pitfall 2: Treating type changes as non-breaking**

The tell: a remote developer renames a prop, changes a function signature, or makes an optional field required — and treats it as a small internal change, not a breaking one. The types package is not bumped. The host compiles clean. Production errors appear after the remote deploys.

Fix: Enforce in code review and team norms that any change to an exposed module's public API — the type that the host observes — is a breaking change until proven otherwise. Add an explicit section to the remote's contributing guide. Consider using a tool that automatically detects breaking changes in `.d.ts` diffs as part of CI.

---

**Pitfall 3: No sourcemaps in production**

The tell: an error in a remote chunk produces a stack trace with frames like `at e (main.4f8a2c.js:1:34821)`. Nobody can read it. The team that owns the code cannot find the line. Debugging takes hours instead of minutes.

Fix: Make sourcemap generation non-negotiable in the remote's build config. Decide once on the distribution strategy (serve publicly or upload privately) and automate it in CI. Treat a remote that ships without sourcemaps the same as a remote that ships without tests: not production-ready.

---

**Pitfall 4: Errors with no remote or version tag**

The tell: your monitoring dashboard shows an error that originated in federated code, but the error event has no `federation.remoteName` tag. You see the error. You cannot tell which of your five remotes caused it. You Slack multiple teams.

Fix: Add the attribution hook before any remote goes to production. Even a simple manual approach — read the meta module from each remote after loading and call `monitoring.setTag` — is vastly better than nothing. If your MF2 setup has runtime plugins, this is a first-class insertion point.

---

**Pitfall 5: Serving sourcemaps publicly without considering exposure**

The tell: sourcemaps are served as `.map` files alongside the chunks, accessible to any HTTP client. Anyone can fetch `https://cdn.example.com/checkout/v2/main.js.map` and read the original source of your checkout flow — business logic, comments, internal variable names.

Fix: Evaluate your threat model explicitly. For most B2C applications, the source of a frontend bundle is not a meaningful secret — a motivated attacker can reverse-engineer minified code anyway, and your sensitive logic should live on the server. If your frontend does contain genuinely sensitive logic (cryptographic keys embedded in source, proprietary algorithms, etc.), use the private upload approach and configure your CDN to 403 on `.map` requests from outside your monitoring service's IP range.

---

**Pitfall 6: Type version skew between host's cached types and the deployed remote**

The tell: the host team updated their type declarations six weeks ago and hasn't pulled an update. The remote has deployed three new versions since then, including one that added a new required prop. The host's TypeScript is green. Production errors appear on paths that use the new prop without passing it.

Fix: Treat stale types as a deployment risk, not just a developer convenience issue. If using the manual npm-package approach, automate a CI check that compares the installed types package version against the running remote version. If using the MF2 automated approach, confirm that the type-fetch step runs in the host's CI pipeline against the actual deployed remote, not a local build. In either case: stale types are as dangerous as stale runtime code, and the engineering discipline around them should reflect that.

---

## Terms used

- **Module Federation**: The webpack 5 / MF2 mechanism for loading JavaScript modules from separately built and deployed remotes at runtime in the host's page.
- **host**: The application that consumes remote modules. It owns the shell, loads remotes, and provides the runtime environment.
- **remote**: An independently built and deployed application that exposes modules for the host to load at runtime.
- **remoteEntry**: The manifest file emitted by a remote build. The host fetches this first; it describes the remote's exposed modules, shared dependencies, and chunk graph.
- **exposes**: The field in the remote's Module Federation plugin config that declares which modules are available to hosts.
- **exposed module**: A specific module (component, function, data) that a remote has declared in its `exposes` config and made available for import by a host.
- **import specifier**: The string used in the host's dynamic import, e.g. `'remoteName/ExposedKey'`, that the bundler resolves to a federated module at runtime.
- **async boundary**: The mandatory dynamic import (`import('./bootstrap')`) that defers the host's entry point until the share scope is initialized and remote negotiation can occur.
- **type sharing**: The practice of distributing TypeScript `.d.ts` declaration files from a remote to its host consumers so that federated imports are statically typed.
- **d.ts distribution**: The mechanism by which a remote's TypeScript declaration files are made available to the host — either via an npm package or via an automated MF2 plugin that generates and fetches them at build time.
- **Module Federation 2.0 (MF2)**: The second generation of the Module Federation runtime, developed as a framework-agnostic package (`@module-federation/core` and friends), adding features like the typed runtime plugin system, manifest support, and first-class type sharing.
- **runtime plugin**: A plugin in the MF2 runtime that hooks into the remote-loading lifecycle to add cross-cutting behavior — attribution, logging, retry logic, etc.
- **build id**: A unique identifier for a specific build artifact — typically a commit SHA or CI run ID — used to correlate a deployed remote with its sourcemaps and error reports.
- **provenance**: The metadata that identifies the origin of a piece of code or error: which remote, which version, which build.
- **sourcemap**: A file (`.js.map`) that maps positions in minified/bundled JavaScript back to original source file names, line numbers, and variable names. Used by browsers and monitoring tools to produce readable stack traces.
- **error attribution**: The practice of tagging error events with provenance metadata so that a monitoring report identifies which remote, which version, and which build was responsible.
- **contract versioning**: Treating the public API of an exposed module — including its TypeScript type — as a versioned contract, with semver discipline applied to breaking changes.
- **breaking change**: Any change to an exposed module's public API that would cause a correctly-typed host consumer to break without a corresponding code change on the host side.
- **exposed contract**: The combination of an exposed module's runtime behavior and its TypeScript type declaration. Both must be versioned and kept in sync.
- **shared-version drift**: The state where the host and one or more remotes are running different versions of a shared dependency, potentially causing subtle runtime failures.
- **deploy skew**: The window of time between when a remote deploys and when the host picks up the change, during which old host code runs against a new remote (or vice versa).
- **error boundary**: A React component that catches JavaScript errors in its child tree and renders a fallback UI instead of crashing the host page.
- **blast radius**: The scope of impact when a federated module fails — how many users, features, or pages are affected by a single remote's failure.
- **tell**: An observable symptom that indicates a specific failure mode is occurring.
- **mitigation**: The corrective or preventive action taken to reduce the blast radius or prevent a failure mode from recurring.
- **CORS**: Cross-Origin Resource Sharing. The browser security mechanism that controls whether a page at one origin can fetch resources (including chunks and sourcemaps) from another origin. Remotes hosted on different domains must configure CORS correctly.
- **independent deployability**: The property of a federated system where each remote can be built, tested, and deployed without requiring coordinated deploys with the host or other remotes.
- **Webpack 5**: The bundler that introduced Module Federation as a first-class feature via `ModuleFederationPlugin`.
- **Rspack**: A high-performance Rust-based bundler compatible with webpack's plugin API, including Module Federation.

---

## Going deeper

**Read:**
- The MF2 runtime plugin documentation for your specific adapter (webpack, rspack, vite). The plugin hook API is the authoritative source for what lifecycle events are available and what shape the arguments take — this lesson intentionally stays qualitative because the API surface is still evolving and exact option names vary.
- The documentation for your monitoring service's sourcemap upload CLI. Most major services (Sentry, Datadog, Honeycomb) have dedicated guides for federated or micro-frontend architectures.
- TypeScript's own documentation on declaration files and module augmentation — understanding how `declare module` works gives you the mental model for all type distribution approaches.

**Practice:**
- Take an existing remote in your project that has no type declarations. Add a `declare module` for one of its exposed components, giving it real prop types. Verify that passing a wrong prop now errors in the host.
- Deliberately deploy a remote that exposes a module with a changed function signature, without updating the host's type declarations. Observe that the host compiles clean. This is the exact failure mode type skew creates — experiencing it once makes the discipline real.
- Configure sourcemap upload for one remote in a staging environment. Throw a deliberate error. Confirm that the resolved stack trace shows real filenames.

**Bridge to rung 9:**
Everything in this lesson assumes a relatively simple topology: one host, some remotes, single-environment deployments. Rung 9 asks harder questions. How do you structure the artifact hosting across multiple environments — development, staging, production — so that each environment loads the right remote URLs? How does the `remoteEntry` caching strategy interact with the deploy frequency of each remote, and how do you safely roll back a single remote without breaking the host? And what happens when you try to run Module Federation on the server — in an SSR context — where the share scope cannot be the browser's `window`, where hydration must match the server-rendered HTML, and where two separate share scope initializations (server and browser) must negotiate the same dependencies without conflict? These are the deployment topology and SSR questions that rung 9 addresses.
