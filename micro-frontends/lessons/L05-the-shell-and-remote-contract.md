# L05 — The Shell and Remote Contract

> **The boundary is a published API**: the host↔remote contract — lifecycle, props, events, routing surface, and shared-dependency version policy — must be versioned and documented like any public interface.

**Tier:** Intermediate  ·  **Lesson handle:** An explicit shell↔remote contract for one boundary: the mount/unmount interface, the props passed in and events emitted out, the claimed routing surface, and the shared-dependency list with a version policy for each singleton.

---

## Intuition

Picture the wall sockets in a building. Behind the drywall there is copper wire, breaker panels, grounding runs, conduit — a whole internal universe of decisions the building's electrician made. In front of the drywall there is a small rectangular hole with a precisely standardized plug shape, a voltage spec (120 V or 240 V), and an amperage rating. Every appliance manufacturer in the world treats those three facts as gospel. The toaster does not know what gauge wire runs in the wall. The building does not know what heating elements are inside the toaster. Either side can be replaced — rewire the building to a new panel, or swap the toaster for a kettle — as long as the socket spec holds.

The shell and remote in a micro-frontend architecture are the building and the appliance. The shell has its own internal wiring: a global router, an authentication session, an analytics SDK, a design system, a state store. The remote has its own internal wiring: its own component tree, its own service calls, its own local state. Neither should ever peer inside the other's walls. What they must agree on, with the same contractual force as that socket spec, is the shape of the plug: how the remote gets mounted and unmounted, what data flows in, what events flow out, which surface of the URL the remote owns, and which shared libraries the two sides will run as a single copy rather than two.

That agreement is the shell↔remote contract. And the rung-5 insight — the one that separates an intermediate practitioner from a beginner — is that the moment you split a UI across independently deployed teams, this contract becomes the most important artifact in your system. It is more important than any individual component, more important than the CI pipeline, more important than the tech stack choice. Because all of those are contained inside one side of the wall. The contract is the wall.

If the contract lives only in someone's head, or in undocumented runtime behavior, you have not yet paid for the split. You have taken all the operational cost of independent deployment and none of the resilience benefit, because a single engineer misremembering a prop name can silently break a remote in production.

---

## What's actually happening

### The five things that cross the boundary

When a shell loads a remote, exactly five categories of information cross the integration seam. If you can name them, version them, and write them down, you have a contract. If any of them are implicit — understood by convention, inferred from code, or passed by hope — you have a liability.

**1. The mount/unmount lifecycle**

The shell does not render the remote the way React renders a child component. It invokes a lifecycle. The shell loads the remote's entry point (via Module Federation, an import map, a `<script>` tag, or some equivalent mechanism), calls a well-known mount function with a DOM node and a configuration object, and later calls a well-known unmount function when the route changes away. The contract must specify: what is the name of the mount function, what is the name of the unmount function, what does the DOM node contract look like (does the shell provide a bare div, a div with a specific ID, a shadow root?), and what is the behavior contract for unmount (does the remote clean up its own event listeners, does it release timers, is it safe to call unmount before mount has fully resolved if the user navigates away quickly?).

This sounds obvious written out. In practice, teams skip it. They hard-code `window.MyRemote.mount(document.getElementById('my-remote'))` in the shell, and the remote exports that function with no documentation. Three months later someone renames the export to `bootstrap` to match another remote's convention, and the shell silently renders nothing. There was never a contract to violate, so there was never a compile-time error.

```mermaid
sequenceDiagram
    participant User
    participant Shell
    participant Remote
    User->>Shell: navigates to /checkout
    Shell->>Remote: load remoteEntry.js
    Shell->>Remote: mount(container, props)
    Remote-->>Shell: remote:navigate event, on user action
    Shell->>Remote: mount(container, updatedProps)
    User->>Shell: navigates away
    Shell->>Remote: unmount(container)
    Remote-->>Shell: listeners removed, timers cancelled
```
*The mount/unmount lifecycle across time: props flow in, events flow out, and unmount must leave nothing running.*

**2. Props in**

The shell passes configuration and data to the remote at mount time, and sometimes updates them after mount. These props constitute a typed surface. The contract must specify: what keys exist, what type each carries, which are required versus optional, and what the remote is supposed to do if a required prop is absent (throw loudly, render a fallback, no-op silently?).

Props typically carry: the user context object (user ID, roles, display name — whatever the remote needs to render correctly without making its own auth call), feature flags, the base path the remote is mounted under, locale and internationalization settings, and any domain-specific context the shell owns and the remote consumes. The common mistake is passing too little (the remote then makes its own duplicate auth call, creating token duplication) or passing the entire shell state as a giant object (the remote then becomes tightly coupled to the shell's internal state shape, which is the distributed monolith anti-pattern wearing a micro-frontend costume).

**3. Events out**

The remote communicates back to the shell by emitting events. The contract must specify: the event names, the shape of each event's payload, and the semantics (what does it mean, what is the shell expected to do in response?). Common events include: navigation requests ("the user clicked something that should navigate to /checkout"), authentication failures ("my token is expired, I cannot render"), user actions that the shell needs to know about for analytics or cross-remote state updates, and errors that the remote cannot handle gracefully on its own.

The key discipline is that events flow out and props flow in — the remote never directly calls a function on the shell, never reads from a global store the shell owns, never mutates a shared variable. This one-directional contract is what keeps the integration seam clean. The moment a remote reaches into `window.shellStore.dispatch(...)`, you no longer have a contract; you have coupling disguised as integration.

**4. The routing surface**

The remote claims a portion of the URL namespace. The contract must specify: which path prefix the remote owns, whether the remote uses client-side sub-routing under that prefix, and whether the remote can or cannot change the URL above its base path. If the shell mounts a remote at `/account`, the remote may own every URL under `/account/**`. It may not navigate to `/checkout` by calling `router.push('/checkout')` directly — that violates the shell's ownership of top-level routing. Instead, the remote emits a navigation event and the shell decides whether and how to navigate.

The routing surface also includes deep links: if the shell needs to open the remote at a specific sub-route (the user is landing on `/account/billing` from an email link), the contract must specify how that sub-route is communicated to the remote at mount time. Often this is simply done by passing the full current URL path as a prop and letting the remote's internal router consume it. The key constraint is that the remote never assumes it controls browser history above its own namespace.

**5. Shared dependencies and singletons**

This is where the most real-world pain lives, so it gets its own extended treatment below.

---

### The singleton problem in depth

Imagine loading React twice in the same browser tab. Two module instances. Two React internals. Two reconciler states. Now render a component from one React into a tree that the other React is managing. The result is typically either a silent rendering failure, a crash with an inscrutable internal React error, or — worst of all — subtly wrong behavior that only manifests in specific interaction sequences. The same applies to your router. A client-side router works by owning the browser history object. If two router instances both subscribe to `popstate` events, both try to handle every navigation, and both update their own state, you get double-handling: the URL changes once, two routers fire, and your application ends up in a state that neither intended.

These libraries — React, Vue, Angular, your router, your i18n provider, anything that maintains global singleton state — cannot safely run as two copies over one browser context. The technical term is singleton dependency: a module that must exist as exactly one instance in the runtime, because correctness depends on shared internal state.

The shell↔remote contract must enumerate every singleton dependency and state a version policy for each. The version policy answers three questions: (a) who provides the canonical copy, (b) what version range is acceptable, and (c) what happens if the remote is built against a version outside that range?

The typical answer to (a) is: the shell provides all singletons. The remote declares them as external dependencies — it does not bundle its own copy. At runtime, the shell's singleton instance is shared to the remote through the module system. In Module Federation, this is done through the `shared` configuration. In import maps, it is done by both the shell and the remote pointing to the same URL for the framework package. The mechanism is different, but the principle is identical: one copy, owned by one party (the shell), consumed by both.

The answer to (b) requires a judgment call. If your framework uses semantic versioning, patch versions are almost always safe to share across. Minor versions usually are too, for mature libraries. Major versions are almost never safe to share. The contract should state a version range (e.g., "React 18.x, any patch") rather than a pinned version, so that the shell can take security patches without requiring all remotes to redeploy simultaneously. But the range must be narrow enough that the API surface is stable.

The answer to (c) is the enforcement mechanism. If the remote is built against a version outside the stated range, the safest outcome is a loud failure at startup — not a silent runtime inconsistency. Some module-sharing systems can be configured to fall back to loading a second copy if the shared version does not satisfy the remote's range. This fallback exists for good reasons (it prevents hard failures when ranges don't overlap), but in practice it is often the path to exactly the bundle duplication and two-router problem you were trying to avoid. The contract should state whether this fallback is allowed or prohibited, and the CI pipeline should enforce it.

---

### Version skew and why it hurts

Version skew is what you get when the shell and one or more remotes are built and deployed on different timelines against different versions of a shared dependency. In a monolith, all dependencies are pinned together in one lockfile, so skew is impossible. In a micro-frontend system, each team has its own lockfile and its own deploy cadence. Skew is the default state. The contract is the only mechanism that prevents it from becoming a runtime problem.

There are three common failure modes:

**Duplicate copies.** The remote bundles its own copy of React because the version it requires is outside the shell's stated range, or because the singleton sharing configuration was set up incorrectly. The bundle grows. The two copies do not share state. Hook calls cross the boundary and fail.

**Incompatible singleton versions.** The shell is on router version 6 and a remote is still expecting router version 5's API shape. The remote mounts and immediately tries to call a function that no longer exists in the shared instance. The remote crashes. If the remote has no error boundary, the entire page may crash.

**Silent behavioral drift.** The shell is on a version of a shared utility library that changed a function's return shape in a minor version. The remote was built against the old shape and silently handles the wrong data. This one is the worst because it does not produce an error — it produces wrong behavior that might only appear in edge cases.

All three failure modes have the same root cause: the singleton version policy was not stated in the contract, was not enforced in CI, or was violated without a coordinated rollout.

---

### The implicit-contract failure modes

Before you write down a contract, you have an implicit contract. The shell and remote already agree on something — it is just that the agreement lives in informal convention, tribal knowledge, and the shared GitHub history of two repos. Implicit contracts fail in predictable ways:

**Prop-shape drift.** The shell team renames a prop key from `currentUser` to `user` because a new design system component uses that name. They update the shell's mount call. They forget there are three remotes depending on the old prop name. The remotes receive `undefined` for a required prop, fall back to their default rendering, and silently show the wrong state in production. There was no type check because the seam is crossed at runtime, not compile time — the bundler never sees both sides of the boundary together.

**Two routers double-handling navigation.** The remote team upgrades their router and changes the shared configuration to allow two copies (because the version ranges no longer overlap). Now there are two router instances. Every navigation event fires both. The URL updates correctly, but internal state in both routers diverges, and certain back-button behaviors start producing a blank page.

**Duplicate framework copies bloating the bundle.** Each remote correctly bundles its own copy of the framework because no singleton sharing was configured. The user downloads the same 40 KB library five times — once for the shell and once for each remote. Performance degrades. Initial load time increases. Users on slow connections notice.

**Silent unmount side effects.** The remote mounts an interval timer to poll for notifications. When the shell unmounts the remote (user navigates away), the unmount function is called, but the contract never specified that the remote must clean up timers. The interval keeps firing. It makes API calls. It updates state in a now-detached DOM node. The state updates throw warnings. Enough of these accumulate to cause memory leaks.

---

### Versioning the contract itself

A contract that never changes is not a real contract — it is a snapshot. Real systems evolve, and the contract must version along with them. Semantic versioning is the right discipline here, applied to the contract document itself (not just the code).

A backward-compatible change — adding an optional prop the remote can ignore, adding a new event type the shell handles but old remotes never emit — is a minor or patch bump. Remotes do not need to change. They can be deployed on their own schedule.

A breaking change — renaming a required prop, removing an event the shell currently handles, changing the mount function signature, narrowing a singleton version range — requires a coordinated rollout. The shell must support the old and new contract simultaneously during the transition. That usually means the shell accepts both old and new prop names (with a deprecation warning for the old one) for a defined deprecation window, then removes the old behavior only after all remotes have been confirmed migrated. The deprecation window is not a courtesy — it is the mechanism that makes independent deployability real. Without it, a breaking contract change forces simultaneous deployment of shell and all remotes, which is the coordination paperover anti-pattern: you have independent deployments in name only.

Contract versions should be explicit in the mount call or in a metadata object exposed by the remote. When the shell loads a remote, it can check the remote's declared contract version against its own expected range and refuse to mount (with a clear error) if the versions are incompatible. This is far better than mounting and getting a silent runtime failure thirty seconds into a user session.

---

### Making the contract testable

The contract is not fully real until it has tests. This is covered in depth at rung 9, but the seed is planted here: every item in the contract is a thing that can be asserted. Does the remote export a `mount` function? Does calling it with a valid props object render without throwing? Does calling `unmount` after `mount` leave no dangling event listeners? Does emitting a navigation event produce the expected event object shape?

These assertions are contract tests — tests that run against the integration seam, not against the internals of either side. They are the cheapest possible way to catch a prop-shape drift or an API rename before it reaches production. They run fast (no browser, no full app boot) and they fail loud (a compile-time-equivalent signal for a runtime boundary). The contract document you produce in this lesson is exactly the specification that contract tests assert against.

---

## The workflow (copy this)

Follow these five steps every time you formalize a new shell↔remote boundary. Do them in order. Do not skip step 2 because it feels like documentation overhead — it is the step where you catch the prop-shapes that were never written down.

**Step 1 — List the boundary surface.**
Sit down with both teams (or alone, wearing both hats) and enumerate everything that currently crosses the boundary, even if it crosses it implicitly. Write a rough list: what does the shell pass to the remote when it mounts it? What does the remote communicate back? What URL prefix does the remote appear under? What libraries do both sides use? Do not evaluate yet — just list.

**Step 2 — Write down each item with types and shapes.**
For every item on the list, write its name, its type or shape, whether it is required or optional, and what the behavior should be if it is absent or invalid. Use TypeScript interface syntax if your codebase is typed, or plain structured prose if not. The goal is that a new engineer could read this document and implement either side of the boundary correctly without asking anyone.

**Step 3 — Classify shared dependencies as singleton or duplicable.**
Go through your shared dependency list. For each one, answer: does correctness require a single instance in the browser tab? If yes, mark it as singleton and note who provides it (almost always the shell). If no, it can be bundled separately by each remote. Be conservative: when in doubt, treat it as a singleton. The cost of an unnecessary singleton policy is a slightly tighter version coupling. The cost of a missed singleton is a two-router or two-framework failure at runtime.

**Step 4 — Set a version policy per singleton.**
For each singleton, state: the current version the shell provides, the acceptable version range for remotes, and the behavior when a remote requests a version outside that range (fail loudly, fall back to duplicate, or require shell upgrade first). Write this policy down. It is easy to agree on informally and easy to forget; writing it means it exists when the person who agreed on it leaves the team.

**Step 5 — Version the contract and define a change process.**
Give the contract a version number (start at 1.0.0). Write down, in the same document, the process for changing it: who can propose a change, how breaking changes are communicated to remote teams, what the deprecation window is, and who has authority to merge a breaking change. The change process is often one sentence ("breaking changes require a two-week deprecation window and sign-off from all consuming teams") but that one sentence prevents a significant class of production incidents.

---

## Produce the artifact

The following is a template for one shell↔remote contract document. Copy it, fill it in for your boundary, and treat it as a first-class versioned artifact checked into source control alongside your code.

```markdown
# Shell ↔ Remote Contract: [Remote Name]

**Contract version:** 1.0.0
**Remote team:** [Team name]
**Shell team:** [Team name]
**Last updated:** [Date]
**Status:** Active

---

## 1. Mount / Unmount Lifecycle

**Mount function name:** `mount`
**Unmount function name:** `unmount`

### Mount signature

```ts
mount(
  container: HTMLElement,   // required — bare div provided by shell
  props: RemoteProps        // required — see section 2
): void | Promise<void>
```

### Unmount signature

```ts
unmount(container: HTMLElement): void
```

### Unmount contract
- The remote MUST remove all event listeners it registered during mount.
- The remote MUST cancel all pending async operations it owns.
- The remote MUST NOT throw if unmount is called before mount has fully resolved.

---

## 2. Props In

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `user` | `{ id: string; roles: string[] }` | Yes | Current authenticated user. Remote MUST render an error state if absent. |
| `basePath` | `string` | Yes | The URL prefix the remote is mounted under (e.g. `/account`). |
| `locale` | `string` | No | BCP 47 locale tag. Default: `'en-US'`. |
| `featureFlags` | `Record<string, boolean>` | No | Shell-evaluated flags. Remote treats missing flags as `false`. |

### Prop update contract
Props may be updated after mount by calling `mount` again with the new props on the same container. The remote MUST handle this without full re-initialization. Alternatively, if the remote exposes an `update(props)` function, the shell will prefer that.

---

## 3. Events Out

All events are dispatched as `CustomEvent` on the `container` element passed at mount.

| Event name | Payload shape | Semantics |
|------------|--------------|-----------|
| `remote:navigate` | `{ path: string }` | User action requires shell to navigate to `path`. Shell decides whether to honor it. |
| `remote:auth-error` | `{ code: 'token-expired' \| 'forbidden' }` | Remote cannot render due to auth failure. Shell should refresh token or redirect to login. |
| `remote:error` | `{ message: string; fatal: boolean }` | Remote encountered an unrecoverable error. If `fatal: true`, shell should unmount and show a fallback. |

### Event contract
- The remote MUST NOT directly call shell functions, read shell globals, or mutate shell state.
- All outbound communication goes through CustomEvents on the container.

---

## 4. Routing Surface

**Owned prefix:** `/account`
**Sub-routing:** Yes — the remote owns all routes under `/account/**`.
**Deep-link contract:** The remote reads `window.location.pathname` at mount time to initialize its internal router. The shell MUST NOT intercept popstate events within the remote's prefix.
**Upward navigation:** The remote MUST NOT push routes above `/account` directly. It MUST emit `remote:navigate` and let the shell act.

---

## 5. Shared Dependencies (Singletons)

| Package | Provider | Version the shell provides | Acceptable range for remotes | Out-of-range policy |
|---------|----------|---------------------------|------------------------------|----------------------|
| `react` | Shell | 18.x (current patch) | `>=18.0.0 <19.0.0` | Fail loudly at boot; do not allow duplicate copy |
| `react-dom` | Shell | same as react | same as react | Same |
| `[your-router]` | Shell | current major | same major only | Fail loudly at boot |
| `[i18n-provider]` | Shell | current minor | same major | Warn, allow duplicate if minor mismatch |

### Singleton enforcement
- The remote's module bundler config MUST mark all singletons as external/shared.
- CI MUST verify no singleton appears in the remote's own bundle output.
- The shell's module sharing config MUST set `singleton: true` and `strictVersion` behavior for packages marked "Fail loudly."

---

## 6. Contract Versioning and Change Process

**Current version:** 1.0.0

### Change classification
- **Patch (x.x.N):** Documentation clarification, adding an optional prop the remote can ignore, adding a new event type.
- **Minor (x.N.0):** Adding a required prop with a defined default so old remotes continue working, narrowing an acceptable version range with advance notice.
- **Major (N.0.0):** Renaming or removing a prop, changing an event name or payload shape, changing mount/unmount signatures, dropping a singleton or changing its provider.

### Breaking change process
1. Propose the change in writing to all consuming remote teams.
2. Implement the change in the shell behind the old interface (support both old and new).
3. Notify remote teams; set deprecation window of [N weeks].
4. Remote teams migrate during the deprecation window.
5. After all remotes confirm migration, remove the old interface.
6. Bump contract major version.

---

## 7. Contract Test Coverage (pointer)

Contract tests asserting this document live at: `[path/to/contract-tests]`
They are run in CI for every remote deployment and every shell deployment.
```

---

## Pitfalls

**Pitfall 1: Leaving the contract implicit**
The most common failure mode is not a wrong contract — it is no contract at all. Teams rely on "we all know how it works" and shared Slack channels to maintain the boundary. This works fine until the first team member turnover, the first simultaneous deploy of two remotes, or the first time someone refactors a prop name without remembering all the callers. The tell: nobody can point to a document that describes the mount function signature. Fix: make writing the contract document a mandatory step before the first production deploy of any remote. It does not need to be long. It needs to be written.

**Pitfall 2: Not declaring shared singletons**
The remote team sets up their development environment, installs React locally, builds their component, and it works in isolation. They deploy. The shell loads the remote. Now there are two React instances. The tell: inscrutable React errors about hooks being called outside a React tree, or errors referencing "two copies of React" appearing in the browser console. Fix: every singleton must be explicitly declared in the shared dependency section of the contract, and the remote's bundler configuration must be verified to treat it as external. A CI bundle analysis step that fails if a singleton appears in the remote's own output is the enforcement mechanism.

**Pitfall 3: Two router instances double-handling navigation**
The singleton version ranges for the router fall out of sync. The module sharing system falls back to loading a second copy. The tell: navigation events appear to fire twice, or the back button produces unexpected behavior — navigating two steps instead of one, or landing on a blank page because two router states diverged. Fix: router singleton policy must be `strictVersion: true` (or equivalent). When the ranges fall out of sync, the fix is a coordinated version bump, not a silent duplicate-load fallback.

**Pitfall 4: Prop-shape drift with no runtime validation**
The shell team renames a prop. They update their side. They forget the remote. The remote receives `undefined` for a field it expected. It does not throw (it has a default or a guard). It silently renders wrong data. This ships to production. The tell: no error, but the remote is visually wrong in ways that are hard to reproduce because the defect only appears when the shell and remote are integrated, not in isolated remote testing. Fix: the mount function should validate its props object at runtime and emit a loud `remote:error` event (or throw) if a required prop is missing or the wrong type. Even a simple guard (`if (!props.user) throw new Error(...)`) catches the failure at the integration point rather than five components deep.

**Pitfall 5: Treating a breaking contract change as routine**
A team needs to rename an event from `navigate` to `remote:navigate` for namespace consistency. They update the shell's event handler. They deploy. Three remotes still emit the old event name. The shell ignores them. The tell: navigation from those remotes silently stops working. No error is thrown. Fix: any change to an event name, event payload shape, prop name, or mount signature must go through the breaking-change process with a deprecation window. The discipline is the same as changing a public npm package API — even if all the consumers are internal, even if the team is small, even if the change seems minor.

**Pitfall 6: No deprecation window so a contract change breaks a remote mid-deploy**
The shell ships a breaking change. It removes the old prop interface on the same deploy that adds the new one. Three remote teams receive the change at different times — some have deployed the new version, some have not. For the 90-minute window during which remotes are rolling out, some combinations of shell and remote are incompatible. The tell: user-visible errors that appear and then resolve on their own as deploys finish. Fix: the deprecation window exists precisely for this. The shell must support both old and new interfaces simultaneously for long enough that all remotes can be updated and deployed before the old interface is removed.

---

## Terms used

- **Shell (Host):** The top-level application that loads and mounts remotes, owns the top-level route table, and provides shared singletons.
- **Remote:** An independently deployed micro-frontend that exposes a mount/unmount lifecycle and is loaded by the shell at runtime.
- **Shell-remote contract (Published API):** The explicit, versioned agreement describing everything that crosses the integration seam between shell and remote.
- **Mount/unmount lifecycle:** The pair of functions a remote exposes so the shell can initialize it into a DOM node and cleanly tear it down.
- **Props:** Data and configuration passed from the shell to the remote at mount time (and on updates).
- **Event bus / Events out:** The mechanism by which a remote communicates back to the shell — typically CustomEvents or a lightweight event emitter — without directly calling shell functions.
- **Routing surface:** The portion of the URL namespace a remote claims and owns, specified in the contract.
- **Shared dependency:** A library used by both shell and remote.
- **Singleton dependency:** A shared dependency that must exist as exactly one instance in the runtime because its correctness depends on shared internal state (e.g., a framework runtime, a client-side router).
- **Version negotiation:** The process by which the shell's stated version of a singleton and the remote's required version are compared to determine whether they are compatible.
- **Version range:** A specification of acceptable versions (e.g., `>=18.0.0 <19.0.0`) rather than a pinned exact version, allowing patch and minor updates without forcing a contract change.
- **Version skew:** The state in which shell and remote have been built and deployed against different versions of a shared dependency, potentially causing runtime incompatibility.
- **Semantic versioning:** A versioning convention (major.minor.patch) where major bumps signal breaking changes, minor bumps signal backward-compatible additions, and patch bumps signal backward-compatible fixes.
- **Breaking change:** Any modification to the contract that causes an existing remote to fail or behave incorrectly without updating on its side.
- **Deprecation window:** A defined period during which both the old and new contract interfaces are supported simultaneously, giving all remote teams time to migrate before the old interface is removed.
- **Prop-shape drift:** The failure mode where the props a shell passes no longer match the shape the remote was built expecting, causing silent wrong behavior.
- **Module Federation:** A webpack (and compatible bundler) feature that enables runtime code sharing between separately built applications, including singleton sharing via the `shared` configuration.
- **Import map:** A browser-native or tooling-managed JSON structure that maps module specifiers to URLs, enabling multiple remotes to reference the same URL for a shared library.
- **Bundle duplication:** The failure mode where a shared library is included in multiple remote bundles, inflating download size and risking duplicate singleton instances.
- **Distributed monolith:** The anti-pattern where independently deployed services (or micro-frontends) are so tightly coupled at runtime that they must be deployed in coordination, losing the primary benefit of the architecture.
- **Contract testing:** Tests that assert against the published contract rather than the internals of either side, verifying that the mount signature, prop shapes, and event shapes match their specification.
- **Integration seam:** The boundary between two independently deployable units — the exact point where the contract is enforced or violated.

---

## Going deeper

**Read:**
- The Module Federation documentation for your bundler (webpack, Rspack, Vite/vite-plugin-federation) covers the `shared` configuration in detail, including singleton modes and version matching behavior. Read it specifically for the section on `strictVersion` and `requiredVersion` — these are the enforcement knobs for your singleton version policy.
- The concept of "published language" in Domain-Driven Design (Evans, *Domain-Driven Design*) is the intellectual ancestor of treating a boundary as a published API. The same discipline that keeps bounded contexts decoupled in a backend system applies here.
- "Micro Frontends in Action" by Michael Geers covers contract patterns with worked examples across several integration styles.

**Practice:**
- Take one existing remote in your system (or a toy project) and write its contract document using the template above. Do not look at the code first — write down what you think the contract is, then check the code. The gap between your mental model and the code is the implicit contract risk.
- Add a runtime prop-validation guard to the remote's mount function. Confirm that calling mount with a missing required prop now throws a clear error rather than producing a silent wrong render.
- Run a bundle analysis on your remote's output and verify that no singleton dependency appears in the remote's own chunks. If it does, trace back to the bundler sharing configuration and fix it.

**Bridge to Rung 6 — Routing and Navigation Across Remotes:**
The routing surface section of the contract you just wrote is the starting point for Rung 6. You have declared which prefix the remote owns and stated that the remote must not navigate above it. Rung 6 goes deeper: how does the shell actually build and maintain a top-level route table across all remotes? How does cross-remote navigation work when Remote A needs to send the user to a URL owned by Remote B? What happens when the user deep-links into a remote's sub-route directly? And how do route collisions happen and how are they prevented? The routing surface in the contract is the plug shape — Rung 6 is the full wiring diagram for how that plug connects to a working navigation system.
