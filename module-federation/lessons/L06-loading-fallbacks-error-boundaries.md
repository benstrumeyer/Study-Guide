# L06 — Loading States, Fallbacks, and Error Boundaries

> **Every federated import is a network call**: treat it like one — suspense covers the wait, an error boundary contains the crash, and a real fallback keeps the user informed when a remote goes dark.

**Tier:** Intermediate  ·  **Lesson handle:** A federated remote wrapped in a loading state plus an error boundary with a real fallback, and a table mapping each failure layer to what the user sees and what gets alerted.

---

## Intuition

Picture a theater. Your host application is the stage, the show, the lighting, the seats — everything the audience came to see. Each federated remote is a guest performer booked to fill a segment of the show. Most nights they show up, hit their marks, and the audience never thinks about the mechanics. But theater directors plan for the night the guest is late, the night they cancel, and the night they walk on and collapse.

When the guest performer is running late — stuck in traffic, their cab is slow — you don't freeze the stage and stare at the audience in silence. You pull the curtain closed for that one segment and play some music. The audience sees an intentional pause, not a broken experience. That curtain is your **loading state**.

When the guest calls in sick an hour before showtime, you don't cancel the whole production. You either bring in the understudy (a cached previous version of the remote, or a simplified local fallback component), or you walk out front and tell the audience, "tonight, that segment will be performed differently." The audience is informed and the show continues. That is your **fallback**.

When the guest walks on stage and — halfway through their act — has a complete breakdown, falls over, and starts screaming incoherently, you do not let that stop the whole show. You have a stage manager waiting in the wings who immediately pulls the curtain on that one segment, escorts the performer off, and signals to the audience that the segment is paused. The rest of the show runs without interruption. The other acts are unaffected. That stage manager is your **error boundary**.

The thing that separates a resilient federated frontend from a fragile one is whether the director ever planned for these three scenarios. Most teams, when they first wire up Module Federation, plan only for the happy path — the performer shows up and nails it. Then production day arrives, one remote has a bad deploy, and the entire host white-screens. Every user, for every team's product, goes down because one team pushed a broken build. That is the failure mode this lesson exists to prevent.

The deeper reframe: in a traditional single-build application, an import that fails to resolve is a build error you catch before shipping. In a federated application, the import happens at runtime over the network. That changes the entire contract. The failure mode is no longer "your CI catches it" — it is "your user sees it." You have to treat every `import('remoteName/Widget')` with the same defensive posture you would give to `fetch('/api/widget')`. You wouldn't write a `fetch` call with no error handling. Don't write federated imports that way either.

---

## What's actually happening

### The anatomy of a federated import at runtime

When your host executes a dynamic import against a remote, several distinct network operations happen in sequence, and each one is a potential failure point. Understanding this sequence is what lets you build a rational defensive strategy.

First, the host needs to know where the remote lives. In a static remote configuration, that URL is baked into the host's webpack config at build time. In a dynamic remote (rung 5), it comes from a runtime config, an API call, or an environment variable. Either way, the host needs to construct or retrieve the URL of the remote's `remoteEntry` file before anything else can happen.

Second, the host fetches the `remoteEntry`. This is a small JavaScript file (or JSON manifest in MF2) that acts as the container's registration — it declares what the remote exposes and what shared dependencies it expects. This is a cross-origin fetch. It can 404. It can time out. It can be served from a CDN that is temporarily unavailable.

Third, the host initializes the share scope. Both host and remote call into the federation runtime to negotiate shared dependencies — this is where version negotiation happens, where singleton enforcement happens, and where version mismatches surface. This step can fail or produce a degraded result if the versions are incompatible and `strictVersion` is set.

Fourth, the host fetches the actual module chunk — the JavaScript that implements the exposed component or function. In content-addressed deployments, these filenames have hashes in them, and those hashes are computed at build time. If a deploy rotated the chunks between when the remoteEntry was fetched and when the chunk is requested, you get a chunk 404.

Fifth, the module evaluates. The JavaScript executes. If the remote has a bug that throws during module evaluation — a bad import, a runtime error at the top level, a failed initialization — this throws.

Only after all five steps succeed do you get a working module. Every one of these steps happens asynchronously, after your host has already rendered. This is why the async boundary matters: the host can't render synchronously with a federated import the way it can with a local one.

```mermaid
sequenceDiagram
    participant Host
    participant Remote as Remote server / CDN

    Host->>Remote: fetch remoteEntry
    Note right of Remote: Layer 1 failure zone —<br/>unreachable, 404, timeout
    Remote-->>Host: remoteEntry.js
    Host->>Host: initialize share scope
    Note right of Host: Layer 4 failure zone —<br/>version negotiation mismatch
    Host->>Remote: fetch module chunk
    Note right of Remote: Layer 2 failure zone —<br/>stale entry, chunk 404
    Remote-->>Host: chunk.js
    Host->>Host: evaluate module
    Note right of Host: Layer 3 failure zone —<br/>throws on evaluation
    Host->>Host: render component
```
*Five sequential steps, four distinct failure zones — each one needs its own fallback and its own alert.*

### Why `async/await` alone is not enough

A common first instinct is to wrap the dynamic import in a try/catch and handle the error that way. This works for some failure modes — specifically, anything that causes the promise to reject. But it leaves you exposed in a critical way: a module that evaluates and then throws during React rendering does not reject the promise. It throws synchronously inside the React render cycle, which propagates up the component tree as an unhandled error. Without an error boundary in the React tree, that propagation reaches the root and unmounts the entire application. Try/catch around the dynamic import does not catch errors that happen inside the component after the import resolves.

This is the non-negotiable nature of error boundaries in federated React applications: they are not optional defensive coding, they are the only mechanism that can catch synchronous render errors and contain them to a subtree.

### Suspense and the loading state

React's `Suspense` component is the standard mechanism for showing a loading state while a lazy-loaded or dynamically-imported component is fetching. When you wrap a component in `React.lazy()` and that component hasn't loaded yet, it throws a Promise — a specific signal to React that says "I'm not ready yet, show the fallback." React catches that thrown Promise, renders the nearest `Suspense` boundary's fallback, and retries the suspended component when the Promise resolves.

Federated components work with `React.lazy()` exactly because they are, mechanically, lazy-loaded modules. The pattern looks like:

```tsx
const RemoteWidget = React.lazy(() => import('remoteApp/Widget'));
```

And the usage:

```tsx
<Suspense fallback={<WidgetSkeleton />}>
  <RemoteWidget />
</Suspense>
```

The critical point is that `React.lazy()` only works with default exports. If your exposed module uses named exports, you need a wrapper:

```tsx
const RemoteWidget = React.lazy(() =>
  import('remoteApp/Widget').then(module => ({ default: module.Widget }))
);
```

While the remote is loading — during the remoteEntry fetch, version negotiation, and chunk fetch — React renders `<WidgetSkeleton />`. The user sees intentional pending UI instead of a frozen frame or a blank space. This is the curtain.

### The error boundary

An error boundary in React is a class component that implements `componentDidCatch` and/or `getDerivedStateFromError`. When any descendant component throws during rendering, React walks up the tree and hands the error to the nearest error boundary. The boundary can then render a fallback UI instead of the crashed subtree. Everything outside the boundary is unaffected.

The most important behavioral property: an error boundary catches errors in:
- The render method of any descendant component
- Lifecycle methods of any descendant component
- Constructors of any descendant component

It does not catch errors in:
- Event handlers (those need their own try/catch)
- Asynchronous code outside the render cycle (promises, setTimeout)
- Server-side rendering
- The error boundary component itself

For federated imports, the render-time coverage is exactly what you need. A remote that throws during its component render is caught by the nearest boundary.

A minimal error boundary looks like this:

```tsx
import React, { Component, ReactNode } from 'react';

interface Props {
  fallback: ReactNode;
  onError?: (error: Error, info: React.ErrorInfo) => void;
  children: ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

class RemoteErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // Report to your error tracking service here
    this.props.onError?.(error, info);
    console.error('[RemoteErrorBoundary] caught:', error, info.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback;
    }
    return this.props.children;
  }
}

export default RemoteErrorBoundary;
```

### Why a global window error handler is not enough

`window.onerror` and `window.addEventListener('unhandledrejection', ...)` are useful for catching JavaScript errors that escape the normal handling chain — a setTimeout callback that throws, a promise that was never given a catch. They are not a substitute for error boundaries because they have no ability to replace part of the React tree with a fallback. By the time a render error reaches `window.onerror`, React has already unmounted the subtree or entered an inconsistent state. You cannot recover the render from there. The window error handler can still alert your monitoring system (and should), but it cannot contain the blast radius the way an error boundary can. Use both; they do different jobs.

### Resetting the boundary for retry

Once an error boundary has caught an error, it stays in the error state. If the underlying remote recovers — the team deployed a fix, the network blip resolved — the user is still looking at the fallback, and a page refresh is the only escape. This is often acceptable but it can be improved.

Error boundaries can be reset by changing their `key` prop (which remounts the subtree) or by building a reset mechanism into the boundary itself. A retry button in the fallback UI that resets the boundary state is often a good pattern for federated remotes that may recover:

```tsx
// Inside RemoteErrorBoundary
resetError = () => {
  this.setState({ hasError: false, error: null });
};

render() {
  if (this.state.hasError) {
    return (
      <div role="alert">
        <p>This section is temporarily unavailable.</p>
        <button onClick={this.resetError}>Try again</button>
      </div>
    );
  }
  return this.props.children;
}
```

When the user clicks "Try again," the boundary resets and React re-attempts to render the children — which re-triggers the `React.lazy()` import. If the remote is now healthy, it loads normally. If it still fails, the boundary catches again.

### Distinguishing the failure layers

Not all remote failures are the same, and designing good fallbacks and alerts means understanding which layer failed. This is the conceptual setup for rung 7's full distributed-system failure catalog — here is the first cut.

**Layer 1: remoteEntry fetch failed.** The host cannot reach the remote's container at all. The URL is wrong, the remote's CDN is down, there is a network partition, or the remote was never deployed to that environment. The dynamic import either throws a network error or hangs until timeout. The user sees the loading state indefinitely, or the error boundary catches the rejected promise. Alert: remote is unreachable. This is the broadest failure — no functionality from this remote is available.

**Layer 2: chunk fetch failed.** The remoteEntry loaded successfully, but when the host tries to fetch the actual module chunk, it gets a 404 or network error. This typically happens when a deploy rotated the chunk filenames (content-addressed hashes) between when the remoteEntry was fetched and when the chunk was requested. The remoteEntry is stale relative to the chunks. The dynamic import throws. Alert: content-addressed chunk is missing — likely a deploy timing issue.

**Layer 3: module threw on evaluation.** The chunk fetched successfully, but executing it threw an error — a bad import inside the remote, a top-level runtime error, a missing global dependency. The dynamic import resolves to a module that then throws when React tries to use it, or throws synchronously during evaluation before React even gets it. The error boundary catches this. Alert: remote module evaluation error — this is a code bug in the remote.

**Layer 4: version negotiation failed or degraded.** The share scope negotiation produced a mismatch. If `strictVersion: true` was set for a shared dependency, this throws a hard error. If it was not, you may get two copies of a library running simultaneously, which can produce subtle runtime errors — the classic Invalid hook call when two React instances exist. This is the hardest failure layer to detect, because it may not throw at all; it may just produce wrong behavior. Alert: share scope version mismatch — this is a configuration/dependency drift issue.

Each layer deserves a different alert label so your observability tooling can route to the right team. A chunk 404 is a deploy ops problem. An evaluation error is a remote team's code bug. A version mismatch is a shared dependency governance problem. Lumping them all into "remote failed" loses actionable signal.

### Fallback craft: the spectrum of options

The fallback you render inside the error boundary is not just a UX concern — it is a product decision about graceful degradation.

**The blank div** is the worst fallback. It communicates nothing, looks broken, and gives the user no path forward. Avoid it. If you find yourself writing `fallback={<></>}`, ask what the user is supposed to think is happening.

**The "temporarily unavailable" message** is the minimum acceptable fallback. "This section is temporarily unavailable. Please try again later." It is honest, it is user-facing, it is not alarming. For most internal tooling or non-critical widgets, this is appropriate.

**A cached previous version** is the ideal fallback when you can pull it off. If the remote was working an hour ago, and you cached its last successful render or kept a stale copy of its bundle, you can serve that stale version instead of an error message. The user gets degraded-but-functional instead of broken. This requires deliberate infrastructure (a service worker caching strategy, or a fallback bundle hosted at a stable URL) and is not free to implement, but the UX improvement is significant.

**A feature flag hiding the region** is the cleanest fallback when the remote is known to be unstable or undergoing a migration. If the host can detect (via the error boundary's `onError` callback or a health check) that a remote is down, it can toggle a feature flag that hides the remote's section entirely, replacing it with either nothing or a simplified alternative built locally. The user sees a simplified experience rather than an error. The risk is that "hidden" can be mistaken for "deleted" if not monitored.

The right choice depends on the criticality of the remote, the effort available, and whether you have the infrastructure for caching. The minimum you should ever ship is a real message — not a blank div.

---

## The workflow (copy this)

This workflow assumes you have a dynamic remote set up from rung 5 — a `RemoteWidget` loaded via a runtime URL. You will wrap it with Suspense, add an error boundary, build a real fallback, and then simulate each failure layer to confirm graceful degradation.

**Step 1: Install or build an error boundary component.**

If you are using React 18+, there is no built-in `ErrorBoundary` export from React — you need to write it as a class component or use a library like `react-error-boundary`. The `react-error-boundary` package is a well-maintained thin wrapper that adds reset functionality and hook-based access. Install it if you don't want to write the class yourself:

```
npm install react-error-boundary
```

If you prefer to own the code, use the `RemoteErrorBoundary` class shown earlier in this lesson.

**Step 2: Build a real fallback component for the remote you're wrapping.**

Give it honest copy and (optionally) a retry affordance. For a sidebar widget:

```tsx
// src/fallbacks/WidgetFallback.tsx
export function WidgetFallback({ onRetry }: { onRetry?: () => void }) {
  return (
    <div className="widget-fallback" role="alert" aria-live="polite">
      <p>This widget is temporarily unavailable.</p>
      {onRetry && (
        <button onClick={onRetry} className="retry-btn">
          Try again
        </button>
      )}
    </div>
  );
}
```

**Step 3: Build a skeleton loading component.**

This renders while the remote chunk is in-flight. Match the approximate shape of the real component so the layout shift is minimal:

```tsx
// src/skeletons/WidgetSkeleton.tsx
export function WidgetSkeleton() {
  return (
    <div className="widget-skeleton" aria-busy="true" aria-label="Loading widget...">
      <div className="skeleton-line skeleton-line--title" />
      <div className="skeleton-line skeleton-line--body" />
      <div className="skeleton-line skeleton-line--body" />
    </div>
  );
}
```

**Step 4: Wrap the lazy remote import.**

```tsx
// src/remotes/RemoteWidget.tsx
import React from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { WidgetSkeleton } from '../skeletons/WidgetSkeleton';
import { WidgetFallback } from '../fallbacks/WidgetFallback';
import { reportRemoteError } from '../monitoring/reportRemoteError';

// Lazy-load the federated remote
const FederatedWidget = React.lazy(() =>
  import('remoteApp/Widget').then(mod => ({ default: mod.Widget ?? mod.default }))
);

export function RemoteWidget() {
  return (
    <ErrorBoundary
      FallbackComponent={({ resetErrorBoundary }) => (
        <WidgetFallback onRetry={resetErrorBoundary} />
      )}
      onError={(error, info) => {
        reportRemoteError({
          remote: 'remoteApp',
          exposed: 'Widget',
          error,
          componentStack: info.componentStack,
        });
      }}
    >
      <Suspense fallback={<WidgetSkeleton />}>
        <FederatedWidget />
      </Suspense>
    </ErrorBoundary>
  );
}
```

Notice the nesting: the error boundary is on the outside, suspense is on the inside. This order matters. If you put Suspense on the outside of ErrorBoundary, a suspension during load passes through the boundary without triggering it — which is correct for loading states. But an error after load also passes through the boundary first — you want the boundary to catch errors, not the Suspense. Outer boundary, inner Suspense, is the correct stacking.

**Step 5: Build the `reportRemoteError` monitor stub.**

For now, this can be a console logger. In production, this is where you call Sentry, Datadog, or whatever observability tooling you use. The important thing is that you do it, that you include the remote name, and that you differentiate failure layers when you can:

```tsx
// src/monitoring/reportRemoteError.ts
interface RemoteErrorReport {
  remote: string;
  exposed: string;
  error: Error;
  componentStack?: string | null;
}

export function reportRemoteError(report: RemoteErrorReport) {
  // Replace with your observability SDK
  console.error(`[MF Error] ${report.remote}/${report.exposed}:`, report.error);
  console.error('Component stack:', report.componentStack);

  // In production:
  // Sentry.captureException(report.error, {
  //   tags: { mf_remote: report.remote, mf_exposed: report.exposed },
  //   extra: { componentStack: report.componentStack },
  // });
}
```

**Step 6: Simulate Layer 1 — remoteEntry unreachable.**

Stop the remote's dev server (or point its URL at a non-existent host). Load the page. Confirm:
- You see `<WidgetSkeleton />` briefly (or immediately if the fetch fails fast)
- The error boundary catches the rejected import
- You see `<WidgetFallback />` with a retry button
- The console (or monitoring stub) logs the error with the remote name

**Step 7: Simulate Layer 2 — chunk 404.**

This is harder to simulate in local dev. One approach: after the remoteEntry loads but before the chunk is fetched, intercept the request in a service worker or proxy and return a 404 for the chunk URL. Alternatively, load the remoteEntry, then rename the chunk file on the remote server before the lazy import fires. Confirm the same graceful degradation as Layer 1 — the error boundary catches the network error thrown by the failed chunk fetch.

**Step 8: Simulate Layer 3 — module throws on evaluation.**

Add a top-level throw to the exposed component in the remote:

```tsx
// In the remote's Widget.tsx — temporary simulation only
throw new Error('Simulated evaluation error from remoteApp/Widget');

export function Widget() { ... }
```

Deploy this to the remote (or run it locally with the throw). Confirm the error boundary catches it, the fallback renders, and `reportRemoteError` fires.

**Step 9: Simulate Layer 4 — version mismatch.**

In the remote's webpack config, change the shared React version to something incompatible with the host, and set `strictVersion: true`. Alternatively, remove the singleton flag so two copies of React load. Confirm either a hard error (caught by the boundary) or an Invalid hook call (which will also propagate as a render error if the component uses hooks).

**Step 10: Add the failure-layer table (produce the artifact, next section).**

Document what you observed during each simulation as the table in the artifact section. This becomes the team runbook for operating this remote.

---

## Produce the artifact

### The wrapped remote component

```tsx
// src/remotes/RemoteWidget.tsx
import React, { Suspense } from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { WidgetSkeleton } from '../skeletons/WidgetSkeleton';
import { WidgetFallback } from '../fallbacks/WidgetFallback';
import { reportRemoteError } from '../monitoring/reportRemoteError';

const FederatedWidget = React.lazy(() =>
  import('remoteApp/Widget').then(mod => ({
    default: mod.Widget ?? mod.default,
  }))
);

/**
 * RemoteWidget — wraps the federated 'remoteApp/Widget' with:
 *   - A skeleton loading state (Suspense)
 *   - An error boundary containing any failure to one recoverable region
 *   - A real fallback with retry that reports to monitoring
 *
 * Failure layers covered: remoteEntry 404, chunk 404, evaluation error,
 * version negotiation hard-fail (strictVersion).
 * Soft version mismatch (two React copies) may produce Invalid hook call,
 * which surfaces as a render error caught by the boundary.
 */
export function RemoteWidget() {
  return (
    <ErrorBoundary
      FallbackComponent={({ resetErrorBoundary }) => (
        <WidgetFallback onRetry={resetErrorBoundary} />
      )}
      onError={(error, info) => {
        reportRemoteError({
          remote: 'remoteApp',
          exposed: 'Widget',
          error,
          componentStack: info.componentStack,
        });
      }}
    >
      <Suspense fallback={<WidgetSkeleton />}>
        <FederatedWidget />
      </Suspense>
    </ErrorBoundary>
  );
}
```

### The failure-layer table

Fill this out per remote. The "user sees" and "alerted" columns are the runbook for whoever is on call.

| Failure layer | Technical cause | User sees | What gets alerted | Recovery path |
|---|---|---|---|---|
| remoteEntry fetch failed | Remote CDN/server down; wrong URL; network partition | Skeleton briefly, then fallback with retry | `[MF Error] remoteApp/Widget: TypeError: Failed to fetch` | Remote team restores server; user retries |
| Chunk fetch failed (404) | Deploy rotated content-addressed filenames; stale remoteEntry | Skeleton briefly, then fallback with retry | `[MF Error] remoteApp/Widget: ChunkLoadError` | Remote team ensures remoteEntry and chunks deploy atomically; hard refresh clears |
| Module evaluation error | Top-level throw in remote code; bad import; null initialization | Fallback with retry (no loading state — chunk already fetched) | `[MF Error] remoteApp/Widget: <actual error message>` | Remote team fixes and redeploys; user retries |
| Version negotiation hard-fail | `strictVersion: true` + incompatible semver; host and remote on incompatible ranges | Fallback with retry | `[MF Error] remoteApp/Widget: Unsatisfied version ...` | Dependency governance: align versions or relax strictVersion |
| Soft version mismatch (two copies) | Missing `singleton: true` on a stateful dep; two React instances | Component misbehaves or throws Invalid hook call; if it throws: fallback renders | May only appear as a React warning before the throw | Add `singleton: true` to shared config for the dep |
| Evaluation succeeds but component is broken | Remote deployed a broken component that throws during React render of specific props | Fallback with retry | `[MF Error] remoteApp/Widget: <render error>` | Remote team hotfixes; boundary resets on retry |

---

## Pitfalls

**Pitfall 1: No error boundary — the white-screen guarantee**

The tell: your host application occasionally goes entirely blank in production, and the error reports trace back to a remote import. The whole page unmounts. Users see a white screen with no explanation and the browser console has an unhandled React error.

Fix: Every federated import must have an error boundary above it in the React tree, scoped to as small a subtree as possible. "I'll add it later" is not a plan — in a federated system, the remote can break independently of the host at any deploy. The boundary must be in place before the remote ships.

**Pitfall 2: A fallback that is just a blank div**

The tell: the error boundary is present and containing the crash, but the fallback prop is `<></>` or `<div />`. Users see a region of the page that simply disappears when the remote fails. They have no idea if it is intentional, if the content is loading, or if something is broken. Support tickets arrive saying "the page is missing something."

Fix: Always write a fallback that communicates what happened and ideally gives the user a path forward. "This section is temporarily unavailable. [Try again]" is the minimum. Match the approximate layout of the real component where possible so the page doesn't visually collapse.

**Pitfall 3: Swallowing the error with no alert**

The tell: the error boundary is working perfectly — users see a graceful fallback, the page keeps running — but nobody on the engineering team knows the remote is broken. The remote has been failing for six hours. The on-call team finds out from a user complaint.

Fix: The `onError` callback (or `componentDidCatch`) is not optional. Wire it to your error tracking service. Include enough context that the alert is actionable: which remote, which exposed module, the error message, the component stack. A contained failure that nobody knows about is still a production incident waiting to compound.

**Pitfall 4: One giant error boundary wrapping the entire host**

The tell: you have one top-level `<ErrorBoundary>` wrapping the whole application. When any remote fails, the entire application is replaced with the fallback. This is marginally better than no boundary (at least it doesn't white-screen), but from a user perspective the difference is small — the whole app disappears over one remote's failure.

Fix: Scope each error boundary to the smallest meaningful region it protects. Each independently deployed remote gets its own boundary. A sidebar widget failing should show a fallback for the sidebar widget, not replace the entire page. Think of it as firewall zones: each remote is its own isolated zone.

**Pitfall 5: No loading state — the frozen UI**

The tell: while the remote chunk is loading, the area of the page where the remote will appear is blank or the surrounding layout jumps unexpectedly when the remote finally loads. On slow connections, users see a visually incomplete page with a sudden appearance of content.

Fix: Always provide a `Suspense` fallback that approximates the shape of the real component. A skeleton UI — placeholder lines matching the rough size and layout of the content — prevents layout shift and communicates that content is incoming. Even a simple spinner is better than nothing. The Suspense boundary must wrap the lazy-loaded component tightly enough that only the loading region shows the skeleton, not the entire page.

**Pitfall 6: Not resetting the boundary after recovery**

The tell: the remote goes down, the error boundary triggers, users see the fallback. The remote team deploys a fix within minutes. But users who are still on the page continue to see the fallback indefinitely — the boundary is stuck in its error state. The only way out is a full page refresh. Support gets tickets saying "it's still broken" even after the fix is confirmed deployed.

Fix: Build a reset mechanism into the fallback. A "Try again" button that calls `resetErrorBoundary` (from `react-error-boundary`) or toggles the boundary's internal `hasError` state causes React to re-attempt rendering the children, which re-fires the dynamic import. If the remote is healthy, the component loads. If not, the boundary catches again. For remotes that recover quickly (transient network issues, rolling deploys), this dramatically reduces the time users are stuck on a degraded experience.

---

## Terms used

**async boundary**: The point in a module graph where synchronous module resolution ends and a dynamic import (returning a Promise) begins. In federated applications, every cross-remote import crosses an async boundary — the module is not available synchronously.

**blast radius**: The scope of user impact when a component or system fails. An error boundary limits the blast radius of a remote failure to the subtree it wraps, rather than the whole host application.

**cached previous version**: A fallback strategy where the last known-good build artifacts for a remote are preserved and served when the current remote is unavailable. Requires deliberate caching infrastructure (service worker, stable fallback URL, or CDN rule).

**chunk 404**: A network error that occurs when the host requests a content-addressed JavaScript chunk from the remote and receives a 404, typically because the remote re-deployed and the chunk hashes changed while a stale remoteEntry was still in use.

**content-addressed chunk**: A JavaScript bundle file whose filename includes a hash of its content, so the filename changes whenever the content changes. Enables long-lived CDN caching but creates the stale-entry/fresh-chunk skew failure mode.

**error boundary**: A React class component that catches JavaScript errors thrown during rendering in its descendant tree and renders a fallback UI instead of the crashed subtree. The only mechanism that can contain synchronous React render errors.

**exposed module**: A module declared in a remote's `exposes` configuration, making it importable by hosts at runtime.

**failure layer**: A distinct stage in the federated import lifecycle (remoteEntry fetch, chunk fetch, module evaluation, version negotiation) at which a distinct class of failure can occur, each with different causes and appropriate mitigations.

**feature flag**: A runtime configuration mechanism that hides or shows functionality without a code deploy. Can be used as a fallback strategy: when a remote is detected as unhealthy, the flag hides the remote's region entirely.

**fallback**: The UI rendered by a Suspense boundary while content is loading, or by an error boundary when a descendant has thrown. In federated applications, the fallback is what the user sees when a remote is unavailable.

**host**: The application that consumes federated modules from one or more remotes. Owns the page shell and coordinates loading of remote components at runtime.

**Invalid hook call**: A React runtime error that occurs when hooks are called from a different React instance than the one that rendered the component. In federated applications, this is the signature failure mode of missing `singleton: true` on the shared React dependency — two copies of React are running simultaneously.

**loading state**: The UI rendered while an asynchronous operation (like a federated chunk fetch) is in progress. In React, typically implemented via a Suspense boundary's fallback prop.

**Module Federation**: A webpack (and now multi-bundler) feature that enables runtime composition of separately built and deployed JavaScript modules across host and remote applications.

**React.lazy()**: A React API that wraps a dynamic import and returns a component that can be rendered inside a Suspense boundary. Works with federated imports because they are mechanically dynamic imports.

**remoteEntry**: The bootstrap file emitted by a remote build that registers the remote's exposed modules and shared dependency requirements. The first thing a host fetches when loading a remote.

**remote**: An application that exposes one or more modules for consumption by a host at runtime via Module Federation.

**share scope**: The negotiated registry of shared module instances maintained by the federation runtime. Holds the resolved singleton instances of shared dependencies and is the site of version negotiation.

**singleton**: A shared dependency configured to have exactly one instance in the page, regardless of how many remotes requested it. Required for stateful libraries like React, React DOM, and global stores.

**stale remoteEntry**: A remoteEntry that was fetched at one point in time and cached, while the remote's actual deployed chunks have since been replaced by a new deploy. Creates the chunk 404 failure mode.

**Suspense**: A React component that renders a fallback while one or more lazy-loaded children are resolving. Used to display loading states during federated chunk fetches.

**version negotiation**: The process by which the federation runtime determines which version of a shared dependency to use when multiple versions have been registered in the share scope by different remotes. Governed by `requiredVersion`, `singleton`, and `strictVersion` configuration.

**strictVersion**: A Module Federation shared dependency configuration option that causes the runtime to throw a hard error when the negotiated version does not satisfy the requesting remote's `requiredVersion`, rather than silently using a mismatched version.

---

## Going deeper

**Read:**
- The React documentation on Error Boundaries covers the class component API, what errors are and are not caught, and the mental model for containment. The section on "Granularity" is directly applicable to how you scope boundaries around individual remotes.
- The `react-error-boundary` library README covers the `FallbackComponent` prop API, `resetErrorBoundary`, `onError`, and the `useErrorBoundary` hook, which lets components throw errors into the nearest boundary imperatively.
- The Module Federation documentation (both webpack 5 and MF2 / `@module-federation/runtime`) covers what the container initialization sequence looks like and where promises are returned vs. thrown, which helps you reason about which failure layers produce rejected promises vs. synchronous throws.

**Practice:**
- Build a `<FederatedRegion>` wrapper component that accepts `remote`, `module`, and `fallback` props and internally manages the `React.lazy()` call, Suspense boundary, error boundary, and monitoring call. This generalizes the pattern so you're not copy-pasting it for every remote.
- Write an integration test that mounts the wrapped remote with a mocked dynamic import that rejects, and asserts that the fallback renders without unmounting the rest of the tree.
- Add a service worker to the host that caches the last successful remoteEntry and chunks for a given remote. Test that when the remote goes down, the service worker serves the cached version and the user sees a working (slightly stale) component instead of the error fallback.

**Bridge to Rung 7:**

Rung 6 gives you the survival skills: you know how to contain a remote failure and show something useful. But "contain and show fallback" is reactive — you're responding to failures as they hit your users. Rung 7 zooms out and asks: what is the full catalog of ways a federated system fails in production, and how do you build infrastructure to detect and mitigate each one before it hits users? You will go deeper on the chunk 404 / stale-entry skew (immutable deploys, atomic chunk rotation), CORS failures (a separate failure class from network partitions), the full surface area of shared-version drift (not just hard fails but subtle behavioral corruption), and synthetic monitoring strategies that let you detect a remote going dark before real users do. Everything in this lesson was reactive tooling. Rung 7 is the shift to proactive operations.
