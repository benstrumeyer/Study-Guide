# Your First Captured Event and the Sentry Mental Model
> **Stop treating Sentry as a magic dashboard**: learn the actual pipeline — SDK captures an event, ships it to a project addressed by a DSN, and Sentry groups events into issues.

**Tier:** Beginner  ·  **Lesson handle:** Install the SDK in a small app, wire up the DSN via `Sentry.init`, deliberately throw an uncaught error, and watch it land as an Issue. Then manually capture a caught exception so you can articulate, in one sentence, the difference between an event and an issue.

---

## Intuition

Imagine you run a hotel with a thousand rooms. Something goes wrong in the building every day — a broken lightbulb, a leaking tap, a door that won't close. You want one place where every incident is logged, similar incidents are grouped together (all leaking taps become a single open work order), and nothing falls through the cracks even if a guest doesn't bother calling the front desk.

Sentry is the front desk, the work-order system, and the maintenance log rolled into one. Your application is the hotel. Every time something goes wrong — a thrown exception, a network failure, even a deliberate log message you decide is important enough to track — your application sends a **report** (an event) to the front desk. The front desk knows that the third leaking tap this week is the same underlying problem as the first two, so it staples all three reports into a single **work order** (an issue) rather than creating three separate tickets.

The analogy breaks down in one important way: you do not rely on guests to report problems. The SDK you install is an invisible concierge standing behind every door, automatically noticing when something breaks and filing the report on your behalf. You can also file reports manually, which is useful when you catch an exception yourself and decide "I handled it, but I still want to know this happened."

That is the entire mental model. Everything else in Sentry — breadcrumbs, releases, performance tracing, quotas — is built on top of this foundation: **events flow in, get grouped into issues, and you investigate the issues.**

---

## What's actually happening

### The ingestion pipeline, step by step

When you call `Sentry.init({ dsn: "..." })` and your app runs, the following machinery is set in motion:

**1. The SDK wires itself into the JavaScript runtime.**
Default integrations attach to `window.onerror` and `window.onunhandledrejection` in browsers, and to `process.on('uncaughtException')` and `process.on('unhandledRejection')` in Node. This is how "automatic" error capture works — the SDK is already listening before you write a single line of your own code.

**2. An event is constructed.**
When an error is caught (automatically or via your call to `Sentry.captureException`), the SDK builds a structured JSON payload called an **event**. This payload contains:
- The exception type, message, and full stack trace
- The platform, SDK version, and environment
- Any context you've attached (user identity, tags, extra data) — more on that in L02
- A timestamp and a unique event ID (a UUID)

The exact shape of this payload is defined by the Sentry Event Payload spec, which is stable and documented at `develop.sentry.dev`. It is not opaque — you can inspect it.

**3. The event is transported to Sentry over HTTPS.**
The SDK serializes the event to JSON and POSTs it to an endpoint derived from your **DSN** (Data Source Name). The transport layer handles retries and buffering so that a brief network hiccup doesn't lose the event. In browser environments there is also a `sendBeacon`-based fallback for events that fire right before the page unloads.

**4. Sentry's ingestion layer (Relay) receives the event.**
Relay is Sentry's ingest proxy. It validates the event, applies any server-side filters you've configured (rate limits, inbound data filters), and forwards eligible events into the processing pipeline. At this stage the event is already persisted — it will not be lost even if downstream processing is slow.

**5. The event is grouped into an Issue.**
Sentry computes a **fingerprint** for the event — a hash that represents "what kind of problem is this." By default the fingerprint is derived from the stack trace, the exception type, and the error message. Events that share a fingerprint are collapsed into the same Issue. This is how ten thousand `TypeError: Cannot read properties of undefined` from the same line of code become one Issue rather than ten thousand separate tickets. (How to control fingerprinting is the subject of L03.)

**6. The Issue appears in your dashboard.**
If this fingerprint has never been seen before, a new Issue is created. If the fingerprint already exists, the event is added to the existing Issue's event count. Either way, any configured alerts fire at this point.

```mermaid
sequenceDiagram
    participant App as Your App
    participant SDK as Sentry SDK
    participant Relay as Relay (ingest)
    participant Sentry as Sentry Backend

    App->>SDK: Uncaught exception, or captureException
    SDK->>SDK: Build event JSON (stack trace, context, event ID)
    SDK->>Relay: POST event over HTTPS
    Relay->>Relay: Validate, apply filters and rate limits
    Relay->>Sentry: Forward eligible event
    Sentry->>Sentry: Compute fingerprint, group into issue
    Sentry-->>App: Issue appears in dashboard, alerts fire
```
*The six-step path from a thrown error to a dashboard issue — each stage can transform or drop the event.*

### The DSN: your project's address

The DSN (Data Source Name) looks like a URL:

```
https://PUBLIC_KEY@o<ORG_ID>.ingest.sentry.io/<PROJECT_ID>
```

It encodes three things:
- **Public key** — authenticates your SDK to Sentry (not a secret; it ships in client-side JS)
- **Organization ID** — which Sentry organization owns this project
- **Project ID** — which specific project the events belong to

One project gets one DSN. If you have a frontend app and a backend API, you typically create two Sentry projects and use two different DSNs, so errors are separated by service. The DSN is the *address* you hand to `Sentry.init`. Without a valid DSN, the SDK initializes but discards all events silently — this is a common trap when you forget to set an environment variable.

### Events vs. Issues: the precise distinction

An **event** is a single occurrence — one error, one message, captured at one point in time. It has a unique UUID. It is immutable once it reaches Sentry.

An **issue** is a grouping of related events. It has a title (derived from the first event), a count (how many times it has occurred), a first-seen and last-seen timestamp, a status (unresolved, resolved, ignored), and an assignee. Issues are the unit of work you triage and fix.

One-sentence version: *an event is the raw incident report; an issue is the work-order folder that collects all reports about the same underlying problem.*

### Automatic vs. manual capture

**Automatic capture** happens when the SDK's default integrations intercept an unhandled exception. The error propagated all the way to the top of the call stack without being caught; the runtime's global error handler fired; the SDK was already listening.

**Manual capture** happens when you catch an exception yourself but still want to record it:

```js
try {
  riskyOperation();
} catch (err) {
  Sentry.captureException(err);
  // continue handling gracefully
}
```

You can also capture a plain message (not an exception) with `Sentry.captureMessage`:

```js
Sentry.captureMessage("Payment webhook received with unknown event type", "warning");
```

`captureMessage` is useful for sentinel events that are not errors per se but that you want tracked and searchable. The second argument is a severity level: `"fatal"`, `"error"`, `"warning"`, `"info"`, or `"debug"`. Note that messages do not have a stack trace by default, though the SDK may attach one depending on SDK version and platform.

The behavioral difference between automatic and manual is consequential: automatic capture sends the event *instead of* propagating the exception (the error still crashes), while manual capture sends the event *in addition to* whatever error handling you've written. You remain in control of the user-facing behavior.

---

## The workflow (copy this)

This is a complete walkthrough you can execute right now against a free Sentry account (sentry.io has a generous free tier — check current docs for exact event quotas).

**Prerequisites:** Node.js installed, a free Sentry account, a new project created in the Sentry UI (choose "Node.js" as the platform for this walkthrough).

### Step 1 — Create a fresh project directory

```bash
mkdir sentry-first-event
cd sentry-first-event
npm init -y
```

### Step 2 — Install the Sentry Node SDK

```bash
npm install @sentry/node
```

As of SDK v8 (the current major version), the package is `@sentry/node`. Earlier tutorials may reference `@sentry/node` combined with `@sentry/tracing` — in v8 tracing is built in and the separate `@sentry/tracing` package is no longer needed.

### Step 3 — Create an instrumentation file

Create `instrument.js` (a separate file, not your app entry point — this ordering matters in Node v8+):

```js
// instrument.js
const Sentry = require("@sentry/node");

Sentry.init({
  dsn: "https://YOUR_PUBLIC_KEY@oYOUR_ORG_ID.ingest.sentry.io/YOUR_PROJECT_ID",
  environment: "development",
  // tracesSampleRate controls performance tracing — covered in L06.
  // Set to 0 here to keep this lesson focused on error capture only.
  tracesSampleRate: 0,
});
```

Replace the DSN value with the one from your Sentry project settings (Settings → Projects → your project → Client Keys (DSN)).

**Why a separate file?** In Node.js, `Sentry.init` must run before any other `require` or `import` so that the SDK can patch built-in modules. If you put `Sentry.init` at the top of `app.js` but below other imports, some auto-instrumentation will miss those already-loaded modules. Keeping instrumentation in its own file and loading it first with `--require` is the pattern Sentry recommends for Node v8+.

### Step 4 — Create your app file

```js
// app.js

// 1. AUTOMATIC CAPTURE — throw an unhandled exception
function brokenFunction() {
  throw new Error("Deliberate uncaught error — L01 test");
}

brokenFunction();
```

### Step 5 — Run it with the instrumentation file loaded first

```bash
node --require ./instrument.js app.js
```

The process will crash (because the error is unhandled). That is expected and intentional. Check your Sentry dashboard — within a few seconds you should see a new Issue titled "Error: Deliberate uncaught error — L01 test" appear in your project's Issues list.

### Step 6 — Verify automatic capture worked

Open the Issue in Sentry. You will see:
- The full stack trace pointing at the line in `app.js` where you threw
- The environment tag `development`
- A timestamp and an event ID

Click "Events" on the Issue page to confirm there is exactly one event underneath this Issue.

### Step 7 — Add manual capture

Update `app.js` to demonstrate manual capture alongside automatic:

```js
// app.js
const Sentry = require("@sentry/node");

// 1. MANUAL CAPTURE — caught exception, still reported
function riskyParse(json) {
  try {
    return JSON.parse(json);
  } catch (err) {
    Sentry.captureException(err);
    return null; // gracefully return null instead of crashing
  }
}

const result = riskyParse("this is not valid json");
console.log("Parse result:", result); // logs: Parse result: null — app keeps running

// 2. MANUAL MESSAGE — not an error, just a sentinel
Sentry.captureMessage("app.js reached end of file successfully", "info");

// 3. AUTOMATIC CAPTURE — unhandled exception
function brokenFunction() {
  throw new Error("Deliberate uncaught error — L01 test");
}

brokenFunction();
```

Run again:

```bash
node --require ./instrument.js app.js
```

Check Sentry. You should now see:
- A new Issue for the `SyntaxError` from `JSON.parse` (manual capture via `captureException`)
- A new Issue for the info-level message (from `captureMessage`)
- Another event on the existing uncaught-error Issue (or a new Issue if the message changed)

The `SyntaxError` Issue and the info message Issue are the proof of manual capture. Notice that despite the `SyntaxError`, the app continued running and printed `Parse result: null` to the console — you handled the error gracefully, but Sentry still received the report.

---

## Produce the artifact

Here is the complete working skeleton. Fill in your real DSN and run it:

```
sentry-first-event/
├── instrument.js
└── app.js
```

**`instrument.js`** (copy, then substitute your DSN):

```js
const Sentry = require("@sentry/node");

Sentry.init({
  dsn: "PASTE_YOUR_DSN_HERE",
  environment: "development",
  tracesSampleRate: 0,
});
```

**`app.js`** (complete working demo):

```js
const Sentry = require("@sentry/node");

// --- Manual capture: caught exception ---
function riskyParse(json) {
  try {
    return JSON.parse(json);
  } catch (err) {
    Sentry.captureException(err);
    return null;
  }
}

const result = riskyParse("not valid json");
console.log("Graceful result:", result);

// --- Manual capture: message event ---
Sentry.captureMessage("Reached checkpoint A", "info");

// --- Automatic capture: unhandled exception ---
throw new Error("Deliberate crash — L01 auto-capture test");
```

**Run command:**

```bash
node --require ./instrument.js app.js
```

**What you should see in Sentry:**

| Issue | Source | How |
|---|---|---|
| `SyntaxError: Unexpected token 'o'...` | `JSON.parse` inside `riskyParse` | Manual — `captureException` |
| `Reached checkpoint A` | `captureMessage` call | Manual — `captureMessage` |
| `Error: Deliberate crash — L01 auto-capture test` | `throw` at end of file | Automatic — unhandled exception |

Three issues from one run. You've exercised the full capture surface.

---

## Pitfalls

### Pitfall 1: DSN in the wrong format or left as placeholder

**Symptom:** No events appear in Sentry; the app runs without errors.
**Why:** If the DSN is malformed, `Sentry.init` may silently no-op (depending on SDK version) or log a warning to stderr. Sentry will never surface a "your DSN is wrong" error to your end users.
**Fix:** Copy the DSN verbatim from the Sentry UI (Settings → Projects → your project → Client Keys). It starts with `https://` and ends with a numeric project ID. Check `process.env.SENTRY_DSN` if you're loading it from an environment variable and verify the variable is actually set.

### Pitfall 2: Calling Sentry.init after other imports in Node

**Symptom:** Some auto-instrumentation works but HTTP client errors or database errors are not captured automatically.
**Why:** In Node, once a module is `require`d, the SDK can no longer patch it. `Sentry.init` patches modules *as they load*; if they've already loaded, they're invisible to the SDK.
**Fix:** Use the `--require ./instrument.js` flag so Node loads `instrument.js` before `app.js`, ensuring `Sentry.init` runs before anything else.

### Pitfall 3: Expecting captureException to swallow the error

**Symptom:** You wrap a throw in `captureException` and are surprised the app still crashes.
**Why:** `captureException` *records* the event — it does not suppress or re-throw the exception. If you call `captureException` outside a try/catch, the exception continues propagating normally.
**Fix:** `captureException` belongs inside a `catch` block (or in a middleware that has already caught the error). It sends the report; your code handles the recovery.

### Pitfall 4: Duplicate issues from rerunning the same error

**Symptom:** You run the app ten times and see ten Issues instead of one.
**Why:** If you vary the error message (e.g., appending a timestamp or user ID to the message string), Sentry sees each as a different fingerprint and creates separate Issues.
**Fix:** Keep error messages static. Vary *context* (tags, extra data), not the message. This becomes the core subject of L02 (context) and L03 (fingerprinting).

### Pitfall 5: Events not flushing before process exit

**Symptom:** The automatic capture event never appears, even though the crash definitely happened.
**Why:** The SDK buffers events and sends them asynchronously. When the process exits immediately after the crash, the in-flight HTTP request can be killed before it completes.
**Fix:** In scripts and short-lived processes, call `await Sentry.flush(2000)` before `process.exit()`, or wrap the exit in a `beforeExit` handler. In long-running servers (Express, Fastify) this is not an issue because the process stays alive.

```js
// For scripts that call process.exit explicitly:
process.on("beforeExit", async () => {
  await Sentry.flush(2000);
});
```

The SDK's Node integrations handle this automatically for uncaught exceptions — `flush` is built into the `uncaughtException` handler — but it is worth knowing for cases where you call `process.exit()` yourself.

### Pitfall 6: Confusing the project DSN with the auth token

**Symptom:** You try to use a Sentry auth token as the DSN (or vice versa) and get authentication errors.
**Why:** Sentry has two credential types. The **DSN** (public key + project ID) is used by the SDK at runtime to submit events — it is safe to ship in client-side bundles. A **Sentry Auth Token** is a personal or CI secret used to call the Sentry API (for uploading source maps, creating releases, etc.) — it must never be in client-side code.
**Fix:** For `Sentry.init`, use the DSN. Auth tokens are only needed for the Sentry CLI and the Management API (covered in L04).

---

## Terms used

**DSN (Data Source Name)**
A URL-shaped string that encodes your public API key, organization ID, and project ID. It is the "address" you hand to `Sentry.init` so the SDK knows where to send events. One project = one DSN. Safe to include in client-side bundles (it is not a secret).

**Event**
A single JSON payload sent to Sentry representing one occurrence of one problem. It has a unique UUID, a timestamp, a stack trace (for exceptions), and any context you've attached. Events are immutable once received. Every call to `captureException` or `captureMessage` produces exactly one event.

**Issue**
A grouping of related events. Sentry creates a new Issue the first time it sees a given fingerprint, and adds subsequent matching events to the existing Issue. Issues have status (unresolved, resolved, ignored), an assignee, a first-seen and last-seen date, and an occurrence count. Issues are the unit of work you triage.

**Fingerprint**
A hash Sentry computes for each event to determine which Issue it belongs to. By default derived from the stack trace, exception type, and message. Can be overridden — the subject of L03.

**Sentry.init**
The SDK's bootstrapping function. Must be called once, before anything else in your app, with at minimum a valid DSN. Sets up default integrations (auto error capture, breadcrumbs, etc.) and establishes the global scope that travels with every subsequent event.

**Sentry.captureException(error)**
Manually sends a caught exception to Sentry as an event. Does not suppress or re-throw the exception. Belongs inside a catch block.

**Sentry.captureMessage(message, level)**
Manually sends a plain text message to Sentry as an event. Useful for sentinel checkpoints and non-error conditions you want tracked. Second argument is severity: `"fatal"`, `"error"`, `"warning"`, `"info"`, or `"debug"`.

**Automatic capture**
The SDK's default integrations listen for unhandled exceptions and unhandled promise rejections at the process or window level and send them as events without any code from you. Requires `Sentry.init` to have run first.

**Manual capture**
Explicitly calling `captureException` or `captureMessage` in your own code. Used when you catch an exception but still want to record it, or when you want to track a non-exception condition.

**Relay**
Sentry's ingestion proxy, the first server-side component to receive your events. It validates payloads, applies rate limits and inbound filters, and forwards eligible events to the Sentry backend. You generally do not interact with Relay directly unless you self-host Sentry or deploy a local Relay for PII scrubbing (covered in L09).

**Integration (SDK)**
A plugin bundled into or registered with the Sentry SDK that adds automatic behavior — attaching breadcrumbs, capturing unhandled errors, instrumenting HTTP clients, etc. Many are enabled by default. You can disable or configure them in `Sentry.init`.

**Event payload**
The raw JSON object the SDK constructs and POSTs to Sentry. Its schema is publicly documented at `develop.sentry.dev/sdk/data-model/event-payloads/`. Understanding the payload helps when debugging why an event looks wrong in the dashboard.

**Severity level**
A string tag on a `captureMessage` event (or on breadcrumbs): `"fatal"`, `"error"`, `"warning"`, `"info"`, `"debug"`. Affects how the event is styled in the dashboard and can be used in alert rules.

---

## Going deeper

**What to study next — L02: Breadcrumbs, Context, and the Scope That Travels With an Error**

You now know how to get events into Sentry. But a raw stack trace only tells you *what* broke, not *who was affected* or *what led up to it*. In L02 you'll learn to attach user identity, searchable tags, structured extra context, and a breadcrumb trail so every Issue is self-explanatory the moment you open it — turning "TypeError on line 42" into "this specific user triggered this flow in this state and here is the last ten things that happened before it blew up."

The bridge: `Sentry.init` establishes a global **scope**. Everything in L02 is about what you put *onto* that scope before an event fires. Understand the scope and you understand why context travels with errors automatically rather than requiring you to pass it everywhere explicitly.

**Supplementary reading (verify URLs are current):**
- Sentry docs: [Capturing Errors — JavaScript](https://docs.sentry.io/platforms/javascript/usage/)
- Sentry docs: [Capturing Errors — Node.js](https://docs.sentry.io/platforms/node/usage/)
- Sentry help center: [What's an Event? What's an Issue?](https://help.sentry.io/product-features/other/what-s-an-event-what-s-an-issue/)
- Sentry developer docs: [Event Payloads](https://develop.sentry.dev/sdk/data-model/event-payloads/)
- Sentry docs: [Configuration Options — JavaScript](https://docs.sentry.io/platforms/javascript/configuration/options/)
