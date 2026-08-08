# Debugging, Profiling, and Production Observability
> **The feedback loop that separates shipping from guessing**: Build the instrumentation that turns "it's slow / it crashes" into a reproducible finding with a stack trace, a fix, and a guardrail.

**Tier:** Expert  ·  **Lesson handle:** Diagnose a real performance or crash issue end to end — reproduce it, profile to find the cause, fix it — then wire up source-mapped crash reporting so the same class of bug surfaces with a readable stack trace from real users' devices.

---

## Intuition

Imagine you're a doctor. A patient walks in and says "I feel awful." No symptoms, no history, no vitals. You could guess — maybe prescribe something generic — but you'll probably miss. What you actually do is measure: temperature, blood pressure, pulse ox. You run targeted tests. You form a hypothesis, confirm it, then treat.

Mobile performance bugs and crashes work the same way. "It's slow" and "it crashes sometimes" are symptoms, not diagnoses. The vague report is the thing users give you; your job is to convert it into a reading on an instrument, locate the cause in code, and fix the actual problem rather than the symptom you imagined.

React Native gives you three distinct instrument panels:

1. **The JS debugger** — inspect component state, step through code, catch thrown errors in development.
2. **The profiler** — measure where wall-clock time is actually going, on both the JS thread and the UI thread.
3. **Production observability** — crash reporting and error monitoring with source-mapped stack traces from real devices you can't touch.

Each panel answers a different question. The debugger answers "what is the program doing right now?" The profiler answers "where is the time going?" Crash reporting answers "what happened on a device I can't reproduce locally?" Conflating them leads to misdiagnosis.

---

## What's Actually Happening

### The two-thread model (and why it matters for debugging)

React Native runs your JavaScript on a separate thread from the UI thread. The UI thread (also called the main thread) is what the OS uses to actually draw frames. The two threads communicate — historically over a serialized bridge, now increasingly via JSI (see Lesson 8). This architecture means a single performance problem can originate in two very different places:

- **JS thread jank**: Your JavaScript is doing too much work between frames — heavy computations, unnecessary re-renders, synchronous I/O. The UI thread is idle waiting for JS to hand it something to draw.
- **UI thread jank**: The native rendering pipeline itself is slow — compositing complex views, too many shadow calculations, off-screen rendering. JS is done; the UI thread can't keep up.

These require different tools to diagnose. A JS profiler won't tell you about UI thread stalls, and tracing the native render pipeline won't reveal a runaway `useEffect`. Knowing which thread is choking tells you which instrument to pick up.

### The JS thread and the "Metro bundle"

When you run your app in development, Metro (the bundler) serves your JS as an unminified, unoptimized bundle. Source maps map each line of that bundle back to your original TypeScript or JSX files. The debugger uses those source maps to show you meaningful file names and line numbers rather than `bundle.js:1:34829`.

In production, the bundle is minified and the source maps are typically not shipped inside the app — they're kept separately and uploaded to your crash reporting service. This is the core of production observability: the app sends a minified stack trace, the reporting service re-symbolizes it using the uploaded source map, and you see the original code location.

```mermaid
sequenceDiagram
    participant Build as Build pipeline
    participant App
    participant User
    participant Reporter as Crash reporting service

    Build->>Reporter: Upload source map for release 47
    Build->>App: Ship minified bundle, release 47
    App->>User: Runs on device
    User->>App: Triggers a crash
    App->>Reporter: Send minified stack trace, tagged release 47
    Reporter->>Reporter: Re-symbolize using the uploaded source map
    Reporter-->>Build: Readable stack trace with original file/line
```

*The bundle sent to the device and the source map sent to the reporting service travel separately, and are reunited by the release tag.*

### Native crash reporting vs. JS error reporting

There are two fundamentally different kinds of failures:

**JS exceptions** — unhandled Promise rejections, thrown errors that bubble past React's error boundaries, or explicit crashes like calling a method on `undefined`. These happen in JavaScript-land and are catchable with tools like Sentry, Bugsnag, or Datadog. The stack trace is a JS stack trace, re-symbolized from the bundle's source map.

**Native crashes** — segfaults, memory access violations, exceptions in Objective-C or Java/Kotlin code (including third-party native modules). These terminate the process immediately. iOS collects crash logs (`.ips` files) and Google Play collects Android vitals crash logs. Crash reporting SDKs install signal handlers before the crash to capture and upload the report on the next launch. The stack traces here are native stack traces — symbolicated using dSYM files on iOS or ProGuard/R8 mapping files on Android.

This distinction matters because the fix path is completely different. A JS error means a code change in your TypeScript. A native crash often means a bug in a native module, a misuse of a native API, or a third-party library bug that needs a workaround or an upgrade.

### Flipper, Hermes, and the modern debugger story

Historically, React Native debugging went through Chrome DevTools over a remote WebSocket. The JS runtime switched to the Chrome V8 engine when you opened the debugger, which introduced subtle differences from the production Hermes runtime. That mismatch caused bugs that only appeared in production.

The modern approach connects the debugger directly to the Hermes engine running in the app. Expo's tooling, the React Native CLI, and Flipper all provide ways to attach to Hermes directly. This means you're debugging the actual production runtime, not a surrogate. React DevTools can also connect to inspect the component tree, view props/state, and trigger re-renders.

Flipper (Meta's desktop debugging tool) adds a plugin architecture on top — network inspection, layout inspection, crash log viewing, and database browsing. It's optional: you can debug productively without it, but it's worth knowing it exists.

---

## The Workflow (copy this)

This is the end-to-end procedure for taking a vague bug report to a fixed, instrumented system.

### Phase 1 — Reproduce and isolate

**Step 1: Reproduce the report in development.**
If it's a crash: follow the exact steps from the report or the crash log. If it's a performance issue: navigate to the screen, perform the action, and observe. Don't profile yet — just confirm you can see the problem.

**Step 2: Classify the problem.**
Ask: does the app crash (process termination) or stutter/hang (performance)? For crashes, ask: does it crash in JS (you see a red screen in dev) or natively (the app silently terminates)? Classification dictates your next tool.

```mermaid
flowchart TD
    A["Bug report"] --> B{"Does the process terminate?"}
    B -- "No, stutter/hang" --> C["Performance issue<br/>go to Phase 3 or 4"]
    B -- "Yes, crash" --> D{"Red screen in dev?"}
    D -- "Yes" --> E["JS exception<br/>go to Phase 2"]
    D -- "No, silent termination" --> F["Native crash<br/>go to Phase 4"]
```

*Classification is the fork in the road: it decides which instrument you reach for next.*

**Step 3: Add temporary logging.**
In JS, `console.log` output appears in the Metro terminal and in the connected debugger console. For events with timing, use `console.time('label')` / `console.timeEnd('label')`. Don't over-log in production (it costs CPU and memory) — but in development, logs are your cheapest instrument.

```typescript
// Temporary timing log — remove before ship
console.time('fetchUserProfile');
const profile = await fetchUserProfile(userId);
console.timeEnd('fetchUserProfile');
// Metro terminal output: fetchUserProfile: 1247.3ms
```

### Phase 2 — Debug JS errors

**Step 4: Open the in-app dev menu.**
On a simulator: `Cmd+D` (iOS) or `Cmd+M` (Android). On a physical device: shake it. Select "Open Debugger" (exact label varies by toolchain version — verify in your current docs).

**Step 5: Attach React DevTools.**
Run `npx react-devtools` in a terminal. The standalone DevTools window connects to your running app and shows the component tree. You can inspect props, state, and hooks without modifying code.

**Step 6: Set a breakpoint or use the debugger statement.**
In your source file, add `debugger;` on the line before the suspected problem. When the JS engine hits it, execution pauses and you can inspect local variables, walk the call stack, and step through line by line. Remove all `debugger;` statements before committing.

```typescript
async function processPayment(orderId: string) {
  const order = await getOrder(orderId);
  debugger; // execution pauses here in the connected debugger
  const result = await chargeCard(order.total, order.paymentMethod);
  return result;
}
```

**Step 7: Catch unhandled errors with an Error Boundary.**
Wrap major screen subtrees in an Error Boundary component. This prevents one component's crash from taking down the whole UI and gives you a recovery path:

```typescript
import React from 'react';

interface Props {
  children: React.ReactNode;
  fallback: React.ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

class ErrorBoundary extends React.Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // Report to your crash service here
    crashReporter.captureException(error, { extra: info });
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback;
    }
    return this.props.children;
  }
}
```

### Phase 3 — Profile JS performance

**Step 8: Enable the Performance Monitor.**
From the dev menu, enable "Show Perf Monitor." You'll see two numbers: JS FPS and UI FPS. A healthy app holds both near 60 (or the device's refresh rate). If JS FPS is low and UI FPS is high, the bottleneck is your JavaScript. If both are low, the native render pipeline is struggling.

```mermaid
flowchart TD
    A["Read Perf Monitor"] --> B{"JS FPS"}
    B -- "~60, healthy" --> C{"UI FPS"}
    B -- "Low" --> D{"UI FPS"}
    C -- "~60, healthy" --> E["No bottleneck"]
    C -- "Low" --> F["UI thread jank<br/>native render pipeline struggling"]
    D -- "High" --> G["JS thread is the bottleneck"]
    D -- "Low" --> F
```

*Both numbers together tell you which thread to profile — a single low reading is ambiguous on its own.*

**Step 9: Profile with the JS thread sampler.**
In the dev menu, select "Start Profiling" (Hermes profiler). Perform the slow action. Stop profiling. The resulting profile can be loaded in Chrome DevTools (navigate to `chrome://inspect` and load the `.cpuprofile` file) or in the Flipper Hermes Debugger plugin. Look for:
- Functions with large "self time" (they're doing expensive work themselves)
- Functions with large "total time" but small "self time" (they're calling expensive children)
- Unexpected repeated calls (a component re-rendering far more than expected)

**Step 10: Check for unnecessary re-renders.**
In React DevTools, enable "Highlight updates when components render." Navigate the app normally. Components that flash on every interaction even when their props haven't changed are candidates for `React.memo`, `useMemo`, or `useCallback`. But measure first — premature memoization adds complexity for no gain.

```typescript
// Before: re-renders every time parent renders, even if items hasn't changed
function ItemList({ items }: { items: Item[] }) {
  return <FlatList data={items} renderItem={renderItem} />;
}

// After: only re-renders when items reference changes
const ItemList = React.memo(function ItemList({ items }: { items: Item[] }) {
  return <FlatList data={items} renderItem={renderItem} />;
});
```

### Phase 4 — Profile native / UI thread performance

**Step 11: Use the system profiler for UI thread issues.**
When UI FPS is low even though JS FPS is healthy, the native side is the bottleneck. Use:
- **Xcode Instruments** (Time Profiler, Core Animation) for iOS
- **Android Studio Profiler** (CPU, GPU) for Android

These tools show native stack traces and rendering timelines. Common findings: too many `View` layers with `overflow: hidden` triggering off-screen rendering, expensive `shadow` properties on iOS, animated values driving layout calculations on the UI thread.

**Step 12: Identify native crash symbols.**
For an iOS crash, open Xcode → Organizer → Crashes, or find the `.ips` file in `~/Library/Logs/DiagnosticReports`. Symbolicate it by dragging it onto Xcode with the matching dSYM present. For Android, the crash log from `adb logcat` or Android Studio shows a Java stack trace that doesn't need symbolication (unless using NDK code with ProGuard).

### Phase 5 — Wire up production observability

**Step 13: Choose and install a crash/error reporting SDK.**
Sentry is the most common choice in the React Native ecosystem — it handles both JS exceptions and native crashes, has first-class Expo support, and manages source map uploads via its CLI. Alternatives include Bugsnag and Datadog. Verify current installation instructions in the SDK's docs; the setup changes with major RN versions.

```bash
# Example with Sentry (verify current docs for exact commands)
npx expo install @sentry/react-native
# or for bare workflow:
npm install @sentry/react-native
npx @sentry/wizard@latest -i reactNative
```

**Step 14: Initialize the SDK at the top of your app.**
The SDK must be initialized before any other code runs — before your root component renders — so it can install its crash handlers:

```typescript
// app/_layout.tsx (Expo Router) or index.js (bare)
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  // In development, you'll see errors in the console too
  debug: __DEV__,
  // Sample rate: 1.0 = capture all errors, 0.1 = 10%
  // Start at 1.0, scale back if volume is high
  tracesSampleRate: 1.0,
});
```

**Step 15: Upload source maps as part of your build.**
This is the step most people skip and then regret. Without uploaded source maps, your production crash reports show minified code: `t(e){return e.n(r)}` instead of `calculateTotalPrice(order){return order.items.reduce(...)}`. Configure your build process to upload maps automatically:

```bash
# With Expo EAS Build, source map upload is configurable in eas.json
# The Sentry wizard sets this up; verify it generated the right hooks
# For bare workflows, add to your release script:
npx sentry-cli releases \
  files "my-app@1.0.0" \
  upload-sourcemaps \
  --dist "1" \
  --rewrite \
  ./dist/
```

The key: every production build gets a unique release identifier (version + build number). Source maps are tagged to that release. When a crash comes in from build 47, Sentry fetches the source map for build 47 and re-symbolizes the stack trace.

**Step 16: Tag releases and add user context.**
Rich context makes a crash report from "TypeError at line 1" into "TypeError in checkout flow, affecting 847 users on iOS 17.4, after they tap 'Place Order' with an empty cart":

```typescript
// After user logs in
Sentry.setUser({
  id: user.id,
  // Don't include PII you don't need — check your privacy policy
});

// Tag the current "route" so crashes cluster by screen
Sentry.setTag('screen', 'CheckoutScreen');

// Add breadcrumbs: a trail of events leading to the crash
Sentry.addBreadcrumb({
  category: 'user-action',
  message: 'Tapped Place Order',
  data: { cartItemCount: cart.items.length },
  level: 'info',
});
```

**Step 17: Set up structured logging.**
`console.log` in production is silent — it goes nowhere. Use a structured logger that can be toggled by environment and optionally forwarded to your observability backend:

```typescript
// lib/logger.ts
const logger = {
  info: (message: string, data?: Record<string, unknown>) => {
    if (__DEV__) console.log(`[INFO] ${message}`, data);
    Sentry.addBreadcrumb({ message, data, level: 'info' });
  },
  warn: (message: string, data?: Record<string, unknown>) => {
    if (__DEV__) console.warn(`[WARN] ${message}`, data);
    Sentry.addBreadcrumb({ message, data, level: 'warning' });
  },
  error: (message: string, error?: unknown, data?: Record<string, unknown>) => {
    if (__DEV__) console.error(`[ERROR] ${message}`, error, data);
    if (error instanceof Error) {
      Sentry.captureException(error, { extra: { message, ...data } });
    } else {
      Sentry.captureMessage(message, { level: 'error', extra: data });
    }
  },
};

export default logger;
```

### Phase 6 — Verify the pipeline end to end

**Step 18: Trigger a test crash and confirm it arrives in your dashboard.**
Most SDKs provide a test method. Don't deploy to production to find out your observability is broken:

```typescript
// In a dev-only debug screen or a temporary button
import * as Sentry from '@sentry/react-native';

function DevDebugScreen() {
  return (
    <Button
      title="Test Crash Reporting"
      onPress={() => {
        Sentry.captureException(new Error('Test crash from DevDebugScreen'));
      }}
    />
  );
}
```

Check your Sentry (or equivalent) dashboard. Confirm: the event arrives, the stack trace is symbolized (not minified), and the release tag matches your current build.

---

## Produce the Artifact

Wire up the complete observability skeleton for a new or existing React Native app. The deliverable is a working integration that you can verify before shipping.

### 1. The logger module

Create `src/lib/logger.ts` (adapt the path to your project structure):

```typescript
import * as Sentry from '@sentry/react-native';

type LogData = Record<string, unknown>;

const logger = {
  info(message: string, data?: LogData): void {
    if (__DEV__) {
      console.log(`[INFO] ${message}`, data ?? '');
    }
    Sentry.addBreadcrumb({
      category: 'app',
      message,
      data,
      level: 'info',
    });
  },

  warn(message: string, data?: LogData): void {
    if (__DEV__) {
      console.warn(`[WARN] ${message}`, data ?? '');
    }
    Sentry.addBreadcrumb({
      category: 'app',
      message,
      data,
      level: 'warning',
    });
  },

  error(message: string, error?: unknown, data?: LogData): void {
    if (__DEV__) {
      console.error(`[ERROR] ${message}`, error ?? '', data ?? '');
    }
    if (error instanceof Error) {
      Sentry.captureException(error, {
        extra: { message, ...data },
      });
    } else {
      Sentry.captureMessage(message, {
        level: 'error',
        extra: { rawError: error, ...data },
      });
    }
  },
};

export default logger;
```

### 2. The root Error Boundary

Create `src/components/RootErrorBoundary.tsx`:

```typescript
import React from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';
import * as Sentry from '@sentry/react-native';
import logger from '../lib/logger';

interface State {
  hasError: boolean;
  error: Error | null;
  eventId: string | null;
}

interface Props {
  children: React.ReactNode;
}

export class RootErrorBoundary extends React.Component<Props, State> {
  state: State = { hasError: false, error: null, eventId: null };

  static getDerivedStateFromError(error: Error): Partial<State> {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo): void {
    const eventId = Sentry.captureException(error, {
      extra: { componentStack: info.componentStack },
    });
    logger.error('Unhandled render error', error, {
      componentStack: info.componentStack ?? undefined,
    });
    this.setState({ eventId });
  }

  handleReset = (): void => {
    this.setState({ hasError: false, error: null, eventId: null });
  };

  render() {
    if (this.state.hasError) {
      return (
        <View style={styles.container}>
          <Text style={styles.title}>Something went wrong</Text>
          <Text style={styles.subtitle}>
            The error has been reported. Try again or restart the app.
          </Text>
          {this.state.eventId && (
            <Text style={styles.eventId}>
              Reference: {this.state.eventId}
            </Text>
          )}
          <Button title="Try Again" onPress={this.handleReset} />
        </View>
      );
    }
    return this.props.children;
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 24,
  },
  title: { fontSize: 20, fontWeight: '700', marginBottom: 8 },
  subtitle: { fontSize: 15, color: '#666', textAlign: 'center', marginBottom: 16 },
  eventId: { fontSize: 12, color: '#999', marginBottom: 24, fontFamily: 'monospace' },
});
```

### 3. App entry point wiring

```typescript
// app/_layout.tsx (Expo Router) or App.tsx (bare)
import * as Sentry from '@sentry/react-native';
import { RootErrorBoundary } from '../src/components/RootErrorBoundary';

// Initialize before anything else
Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN ?? '',
  debug: __DEV__,
  tracesSampleRate: __DEV__ ? 1.0 : 0.2, // sample 20% of traces in prod
  environment: __DEV__ ? 'development' : 'production',
});

export default function RootLayout() {
  return (
    <RootErrorBoundary>
      {/* rest of your navigation / providers */}
    </RootErrorBoundary>
  );
}
```

### 4. Profiling checklist (run this before every release candidate)

```
[ ] Open Perf Monitor — both JS FPS and UI FPS at 60 during normal use
[ ] Navigate to your three busiest screens and scroll/interact
[ ] Run Hermes profiler during the slowest interaction; confirm no JS function
    holds >16ms self time in steady state
[ ] Check React DevTools highlights — no component flashing unexpectedly
[ ] Build a production bundle locally and load it on a physical device
    (performance in development mode is intentionally slower — always verify on prod build)
[ ] Trigger Sentry test event; confirm symbolized stack trace in dashboard
[ ] Confirm source maps are uploaded for this build version
```

---

## Pitfalls

### Pitfall 1: Profiling in development mode
Development bundles include extra runtime checks (prop-types validation, React's strict-mode double-invocations, unminified code) that make everything measurably slower than production. **Never use dev-mode numbers to characterize production performance.** Profile on a release build, on a physical device. "It's fast in the simulator" is meaningless; simulators use your Mac's CPU and have no thermal throttling.

The fix: build a release binary locally (`expo run:ios --configuration Release` or equivalent), sideload it to a physical device, and profile that.

### Pitfall 2: Forgetting source map uploads
You ship, a crash occurs, you open the dashboard, and you see: `at t (index.android.bundle:1:48291)`. The source maps weren't uploaded. Every build is a different minified bundle, and you can't retroactively symbolize crash reports from a build whose maps you discarded.

The fix: make source map upload part of your automated build pipeline, not a manual step. Add it to your EAS Build post-build hook, your CI release job, or your Fastlane lane. Treat an un-uploaded build as a broken build.

### Pitfall 3: Catching errors silently
A common anti-pattern: wrapping every async call in a `try/catch` that swallows the error and renders nothing unusual:

```typescript
// Bad: you'll never know this happened
try {
  await syncUserData();
} catch (e) {
  // oh well
}
```

This feels defensive but creates an observability black hole. Errors are silently discarded; you only find out something is wrong when a user complains about stale data.

The fix: always log errors you catch, even if you don't re-throw them. Use your structured logger so they reach your crash reporting service:

```typescript
try {
  await syncUserData();
} catch (error) {
  logger.error('syncUserData failed', error, { userId });
  // then decide how to handle the UX — show a retry button, show stale data, etc.
}
```

### Pitfall 4: Over-sampling in production
Setting `tracesSampleRate: 1.0` in production sounds like "more data = better" but on a high-traffic app it can overwhelm your event quota and create noise. More events doesn't mean more signal.

The fix: start at a low sample rate (0.1–0.2) for performance traces, keep error capture at 1.0, and increase the trace rate only when you're actively investigating a problem. Configure this per-environment.

### Pitfall 5: Confusing JS thread stalls with UI thread stalls
When the app drops frames, the instinct is to look at JavaScript — that's where your code is. But if your JS FPS is healthy (near 60) and your UI FPS is low, the JS thread isn't the problem. Memoizing components and reducing re-renders will do nothing.

The fix: always check the Perf Monitor first and note which thread is suffering before opening a profiler. UI thread problems require Instruments (iOS) or Android Studio Profiler — not the Hermes JS profiler.

### Pitfall 6: Missing error context in production reports
A crash report with only a stack trace tells you what broke. It doesn't tell you what the user was doing, what data the app had loaded, or what sequence of actions led there. Without context, you're guessing.

The fix: use breadcrumbs systematically. Log meaningful user actions, screen transitions, and key API responses (not their full payloads — just enough to understand state) as breadcrumbs before they happen. When a crash comes in, you get a trail of the last N events that led to it.

### Pitfall 7: Shipping debugger statements
Leaving `debugger;` in production code doesn't cause a visible crash, but it can pause execution in unexpected ways when developer tools happen to be attached, or simply sits as dead weight in the bundle.

The fix: configure your linter to flag `debugger` statements. In an ESLint setup, the `no-debugger` rule is usually included in recommended configs. Make it an error, not a warning.

---

## Terms Used

**JS thread** — The thread where your JavaScript and React rendering logic executes. Kept separate from the UI thread by the React Native architecture.

**UI thread (main thread)** — The OS-managed thread responsible for drawing frames to the screen. If it's blocked for more than ~16ms (at 60fps), the app drops a frame.

**Jank** — Visible frame drops or stuttering caused by either thread failing to complete its work within the frame budget.

**Frame budget** — The time available to complete all work for one frame before the display refreshes. At 60fps, this is approximately 16ms.

**Hermes** — Meta's JavaScript engine, the production runtime for React Native apps. Optimized for mobile: fast startup, low memory, bytecode pre-compilation.

**Metro** — The JavaScript bundler that serves your app's code during development. Transforms JSX/TypeScript, resolves imports, and generates source maps.

**Source map** — A file that maps positions in a minified/compiled output file back to lines and columns in the original source. Enables readable stack traces from minified production code.

**Symbolication** — The process of converting a stack trace with addresses or minified names into human-readable function names and source locations, using a source map or debug symbols.

**dSYM** — "Debug Symbol" file produced by an iOS build. Contains the symbol table for native crash symbolication. Must be archived alongside each App Store submission.

**ProGuard / R8** — Android build tools that minify and obfuscate Java/Kotlin bytecode. The mapping file they produce is used for native crash symbolication on Android.

**Crash reporting SDK** — A library (Sentry, Bugsnag, Datadog, Firebase Crashlytics, etc.) that installs signal handlers and JS error listeners, captures crash reports, and uploads them (with context) to a cloud dashboard.

**Error Boundary** — A React class component that implements `componentDidCatch` and `getDerivedStateFromError`, acting as a try/catch for the render tree beneath it.

**Breadcrumb** — In crash reporting, a structured log entry recording a user action or system event that occurred before a crash. Breadcrumbs form a trail of context around the failure.

**DSN (Data Source Name)** — The connection string provided by your crash reporting service that tells the SDK where to send events. Treat it as a semi-secret: it's safe to ship in the app but don't publish it openly.

**Perf Monitor** — The in-app overlay in development mode that shows real-time JS FPS and UI FPS.

**Hermes profiler** — A CPU sampler built into the Hermes engine. Records which JS functions are running and for how long, exported as a `.cpuprofile` file compatible with Chrome DevTools.

**Release identifier** — A combination of version number and build number (e.g., `1.4.2+47`) used to associate source maps and dSYMs with a specific binary. Every production build must have a unique one.

**Sampling rate** — In tracing/profiling, the fraction of events or transactions that are actually captured (0.0 to 1.0). Used to control data volume and cost in production.

---

## Going Deeper

Now that you can observe and diagnose your app in production, the capstone lesson builds on this foundation in both directions: **Lesson 10 (Build, Release Pipeline, and App Architecture Ownership)** walks through how your debug symbols, source maps, and release identifiers are produced during the build pipeline, how they're archived for symbolication, and how a release train (CI → TestFlight/Internal Track → staged rollout → production) preserves the ability to hot-fix quickly when production observability surfaces a critical crash.

**Dig deeper on the tools themselves:**

- **Sentry React Native docs** — Cover native crash integration, Expo EAS setup, and the source map upload workflow in detail. Start here for the most current integration guide.
- **React DevTools Profiler** — The "Flamegraph" and "Ranked" tabs in the DevTools Profiler show component render timing; worth a focused study session separate from the Hermes profiler.
- **Xcode Instruments — Time Profiler and Core Animation** — Apple's guides walk through reading flame charts and identifying Core Animation overdraw. The "Rendering" instrument is particularly useful for diagnosing UI thread jank on iOS.
- **Android Systrace / Perfetto** — The Android profiling story has evolved toward Perfetto as the unified trace format. Android Studio's profiler surfaces it; the Perfetto web UI allows deep trace analysis.
- **"Reanimated Worklet Profiling"** — After Lesson 7's gesture/animation work, you may want to profile worklet execution specifically. The Reanimated docs describe how to measure worklet frame time.

The connective tissue to Lesson 10: every source map upload, every dSYM archive, and every release tag you've set up in this lesson feeds directly into the build pipeline. A release that isn't associated with its symbols isn't a release you can debug — which means the build pipeline and the observability pipeline must be designed together, not bolted on separately.
