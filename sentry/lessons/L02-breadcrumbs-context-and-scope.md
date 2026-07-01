# Breadcrumbs, Context, and the Scope That Travels With an Error

> **The story behind the stack trace**: Attach identity, searchable tags, structured context, and a breadcrumb trail so an issue is self-explanatory the moment you open it.

**Tier:** Novice  ·  **Lesson handle:** Take a reproduced error and enrich it so the issue page answers "who, where, and what just happened" without you opening the codebase.

---

## Intuition

Imagine you're an on-call engineer at 2 AM and Sentry pings you. You open the issue. The stack trace says `TypeError: Cannot read properties of undefined (reading 'id')` in `checkout.js`. That's it. No user. No context. No trail of what the user was doing. You now have to:

1. Guess which user triggered it.
2. Guess which part of checkout they were in.
3. Reconstruct their session from server logs, if those even exist.

Now imagine the same alert, but this time the issue page shows:

- **User:** alice@example.com (id: 8823), on plan: `pro`
- **Tags:** `checkout.step = payment`, `currency = USD`, `experiment = new-cart-v2`
- **Context – Cart:** `{ item_count: 3, total_cents: 14700, promo_code: "SAVE10" }`
- **Breadcrumbs:**
  - `[navigation]` User landed on /checkout
  - `[user]` Applied promo code SAVE10
  - `[http]` POST /api/validate-promo → 200
  - `[user]` Clicked "Place Order"
  - `[http]` POST /api/orders → 500
  - `[console.error]` "Promo object missing id field"
  - **CRASH** here

Now you know *exactly* what happened and why, without touching a single log. That is the full power of this lesson: you are going to learn to attach that story to every error before it leaves your application.

The central mechanism is the **scope** — a bag of metadata that Sentry keeps attached to the current execution context and merges into every outgoing event. You fill the scope, Sentry reads it at the moment of capture.

---

## What's Actually Happening

### The Scope: A Bag That Travels With an Event

When the Sentry SDK initializes, it creates a hierarchy of scopes. As of the modern JavaScript SDK (v8+), there are three scope layers that merge in order:

1. **Global scope** — Set once at startup. Good for things that never change: `release`, `environment`, `serverName`.
2. **Isolation scope** — Represents one request or one page view. In a Node server, each incoming HTTP request gets its own isolation scope so user A's data doesn't bleed into user B's event. In a browser, it's the lifetime of the page.
3. **Current scope** — The narrowest scope, meant for short-lived enrichment specific to one operation. `withScope()` creates a new current scope that exists only for the duration of a callback.

When an event fires, Sentry merges all three layers — global overridden by isolation, isolation overridden by current — and ships the result.

The top-level convenience methods (`Sentry.setUser()`, `Sentry.setTag()`, `Sentry.setContext()`, `Sentry.addBreadcrumb()`) write to the **isolation scope** by default. This is almost always what you want: data that belongs to this user's session, not to every event for the entire process lifetime.

### setUser: Identity on the Event

`Sentry.setUser()` accepts an object with well-known fields:

- `id` — your internal identifier (string or number)
- `email` — Sentry recognizes email addresses and can render Gravatars
- `username` — a human-readable label, often shown in the UI instead of the numeric id
- `ip_address` — set to `"{{auto}}"` to let Sentry infer it from the connection

All other keys you pass are stored as extra user data. Only `id`, `email`, `username`, and `ip_address` have first-class treatment in the UI.

Call `Sentry.setUser(null)` to clear the user — important on logout, so you don't misattribute subsequent errors to the previous user.

### setTag: Indexed, Searchable Key-Value Pairs

Tags are string key/value pairs. The critical property: **Sentry indexes every tag**. That means:

- You can filter issues by tag in the Issues view.
- You can write alert rules conditioned on a tag value.
- You can use `is:` syntax in search: `checkout.step:payment`.
- You can see tag distribution histograms on the issue detail page — for example, "this crash occurs on `currency:JPY` 94% of the time."

Tag values must be strings. Tag keys should be short, stable identifiers — think `plan`, `feature_flag`, `region`, `checkout.step`. Because tags are indexed, there is a practical limit on tag cardinality: Sentry handles low-to-medium cardinality well (e.g., a few dozen distinct values per key), but high-cardinality tags like user IDs or order IDs will create index bloat and are better stored as context. Check the current docs for exact cardinality limits on your plan.

```js
Sentry.setTag("checkout.step", "payment");
Sentry.setTag("currency", "USD");
Sentry.setTag("experiment", "new-cart-v2");
```

### setContext: Rich Structured Data, Not Indexed

`Sentry.setContext(name, object)` attaches an arbitrary JSON object under a named section. The context appears in its own collapsible panel on the issue page. It is **not indexed** — you cannot search or filter by context values. Context is purely for human reading at debug time.

Use context for things that are deeply useful once you're *in* the issue but not things you need to query across issues. A cart's full item list, a payment provider's response body, a feature flag map — these are all great candidates for context.

```js
Sentry.setContext("cart", {
  item_count: 3,
  total_cents: 14700,
  promo_code: "SAVE10",
  currency: "USD",
});
```

The first argument is the panel name that will appear in the UI. Keep it short and human-readable. You can call `setContext` multiple times with different names to create multiple panels.

### addBreadcrumb: The Trail of Events Before the Crash

Breadcrumbs are a chronological list of events leading up to an error. The SDK **automatically** records many event types for you:

- **Browser:** DOM clicks, XHR/fetch requests and responses, `console.*` calls, navigation (URL changes), and history state changes.
- **Node:** HTTP requests, console calls, database queries (depending on the integration).

When an error fires, the SDK takes the most recent N breadcrumbs from the current scope and attaches them to the event. The default limit is around 100 breadcrumbs (check current docs for your SDK version — this has varied across SDK generations). The buffer is a ring buffer: when it's full, the oldest breadcrumb falls off.

You can add breadcrumbs manually for business-logic steps that the SDK cannot auto-detect:

```js
Sentry.addBreadcrumb({
  category: "checkout",
  message: "User clicked Place Order",
  level: "info",
  data: {
    cart_total: 147.00,
    item_count: 3,
  },
});
```

The six valid keys on a breadcrumb are:

| Key | Description |
|-----|-------------|
| `type` | Classifies the breadcrumb type. Common values: `default`, `http`, `navigation`, `error`, `debug`. Controls icon in UI. |
| `category` | A dot-separated string for grouping, e.g., `auth`, `checkout`, `http`. |
| `message` | Human-readable description. |
| `level` | Severity: `fatal`, `error`, `warning`, `info`, `debug`. |
| `timestamp` | ISO 8601 string. Most SDKs set this automatically. |
| `data` | An arbitrary object for supplementary data. |

Any keys outside these six are silently dropped by Sentry's ingest pipeline — don't add custom top-level keys.

### configureScope vs withScope: Global vs Local Enrichment

This is where engineers routinely trip up. There are two main patterns for mutating scope:

**Top-level methods (write to isolation scope — persistent for this session):**
```js
Sentry.setUser({ id: "8823", email: "alice@example.com" });
Sentry.setTag("plan", "pro");
```
This is the default and usually what you want. The data persists for all subsequent events in this request/page lifetime.

**`withScope` (creates a temporary current scope — scoped to a callback):**
```js
Sentry.withScope((scope) => {
  scope.setTag("operation", "promo-validation");
  scope.setContext("promo_attempt", { code: "SAVE10", user_id: 8823 });
  Sentry.captureException(error); // carries the extra tag and context
  // After this callback exits, "operation" tag and "promo_attempt" context are gone
});
```
Use `withScope` when you need enrichment for one specific capture call and you do **not** want that data leaking into other events. A classic use case: a background job that processes many items — you want to tag each captured error with the specific item ID without that tag persisting to the next item's errors.

**`Sentry.getCurrentScope()`** gives you direct access to the current scope object if you need to call methods on it imperatively. However, the Sentry docs advise caution: scope forking can happen under the hood, so `getCurrentScope()` may not always return what you expect across async boundaries. Prefer top-level methods or `withScope` in most cases.

The older `configureScope` API was deprecated in recent SDK versions in favor of direct top-level calls. If you see `Sentry.configureScope(scope => { scope.setUser(...) })` in a codebase, it still works but can be flattened to `Sentry.setUser(...)`.

### environment and release as First-Class Scope Fields

Two fields deserve special mention because Sentry gives them first-class UI treatment:

- **`environment`** — Typically set in `Sentry.init({ environment: "production" })` and filters issue views in the sidebar. You can have the same issue exist in both `staging` and `production` and Sentry tracks them separately. Alert rules can be scoped to specific environments.
- **`release`** — Links an error to a specific code version. Covered deeply in L04, but set it now: `Sentry.init({ release: "my-app@1.2.3" })`. It enables "first seen in release" and "regression in release" features.

Both are typically set at init time, not per-event, because they describe the runtime environment rather than any one user session.

---

## The Workflow (Copy This)

Here is the exact procedure to enrich your errors. Work through this after you have a Sentry project set up from L01.

**1. Identify your enrichment points**

Open the file where you initialize Sentry (often `sentry.js`, `instrumentation.ts`, or the root of your app). Identify:
- Where users authenticate (set user here)
- What global properties apply to all events (set tags at init or immediately after login)
- What per-request or per-feature context would help debugging

**2. Set the user on login / session start**

```js
// After successful authentication
Sentry.setUser({
  id: user.id,           // your internal ID — most important
  email: user.email,     // optional but useful for Gravatar + messaging
  username: user.handle, // human-readable label
});
```

And on logout:

```js
Sentry.setUser(null); // clear to avoid misattribution
```

**3. Set searchable tags for dimensions you'll filter by**

Think about what dimensions you'll actually filter on when debugging:

```js
Sentry.setTag("plan", user.plan);               // "free" | "pro" | "enterprise"
Sentry.setTag("region", user.region);           // "us-east" | "eu-west"
Sentry.setTag("feature_flag.new_checkout", isNewCheckoutEnabled ? "true" : "false");
```

**4. Attach a context object for rich structured data**

Pick the most useful runtime state blob. For a checkout flow:

```js
Sentry.setContext("cart", {
  item_count: cart.items.length,
  total_cents: cart.totalCents,
  promo_code: cart.promoCode ?? null,
  payment_method: cart.paymentMethodType,
});
```

For a SaaS app, an "account" context is often golden:

```js
Sentry.setContext("account", {
  id: account.id,
  name: account.name,
  created_at: account.createdAt,
  subscription_status: account.subscriptionStatus,
});
```

**5. Drop manual breadcrumbs at key business-logic steps**

Auto-captured breadcrumbs cover network and console. Add manual ones for state machine transitions:

```js
// Before calling a critical external service
Sentry.addBreadcrumb({
  category: "payments",
  message: "Submitting charge to Stripe",
  level: "info",
  data: { amount_cents: 14700, currency: "USD" },
});
```

```js
// On a meaningful state transition
Sentry.addBreadcrumb({
  category: "checkout",
  message: "Step advanced to confirmation",
  level: "info",
  data: { from: "payment", to: "confirmation" },
});
```

**6. Use withScope for one-off enrichment**

When handling errors in a loop or in a context where you do not want the enrichment to persist:

```js
async function processOrders(orders) {
  for (const order of orders) {
    try {
      await processOrder(order);
    } catch (err) {
      Sentry.withScope((scope) => {
        scope.setTag("order.id", order.id);
        scope.setContext("order", {
          id: order.id,
          status: order.status,
          created_at: order.createdAt,
        });
        Sentry.captureException(err);
      });
    }
  }
}
```

**7. Trigger a test error and verify**

```js
// Paste this somewhere that runs — a button click, a test route, a quick script
Sentry.setUser({ id: "test-9999", email: "test@example.com", username: "tester" });
Sentry.setTag("checkout.step", "test-payment");
Sentry.setContext("test_cart", { item_count: 2, total_cents: 4200 });
Sentry.addBreadcrumb({
  category: "test",
  message: "About to throw test error",
  level: "info",
});
throw new Error("L02 enrichment test");
```

Open Sentry, find the issue. Verify you see:
- The user section populated with your test user
- The tag `checkout.step: test-payment` in the Tags panel
- A `test_cart` context section
- Your manual breadcrumb in the breadcrumb trail
- Auto-captured breadcrumbs above it (console, navigation, etc.)

---

## Produce the Artifact

Copy this snippet and fill it in for your real application. This is the enrichment bootstrap that should run at session start:

```js
// sentry-enrichment.js — call this after auth resolves

import * as Sentry from "@sentry/browser"; // or @sentry/node

/**
 * Call after successful authentication.
 * Sets identity, searchable tags, and session context.
 */
export function enrichSentryScope(user, account, runtimeFlags) {
  // 1. Identity
  Sentry.setUser({
    id: user.id,
    email: user.email,
    username: user.username ?? user.email,
  });

  // 2. Searchable tags — use for dimensions you'll filter on
  Sentry.setTag("plan", account.plan);
  Sentry.setTag("region", account.region);
  // Add more tags for stable, low-cardinality dimensions:
  // Sentry.setTag("locale", user.locale);
  // Sentry.setTag("experiment.checkout_v2", runtimeFlags.checkoutV2 ? "on" : "off");

  // 3. Rich context — not searchable, but visible on the issue page
  Sentry.setContext("account", {
    id: account.id,
    name: account.name,
    created_at: account.createdAt,
    subscription_status: account.subscriptionStatus,
    seat_count: account.seatCount,
  });
}

/**
 * Call on logout or session end.
 * Prevents user data from bleeding into post-logout events.
 */
export function clearSentryScope() {
  Sentry.setUser(null);
}

/**
 * Drop a manual breadcrumb at a key business-logic step.
 * Use for state transitions the SDK cannot auto-detect.
 */
export function breadcrumb(category, message, data = {}) {
  Sentry.addBreadcrumb({
    category,
    message,
    level: "info",
    data,
  });
}
```

Usage throughout your app:

```js
// auth flow
await login(credentials);
enrichSentryScope(user, account, featureFlags);

// checkout
breadcrumb("checkout", "Step advanced", { from: "cart", to: "payment" });
Sentry.setTag("checkout.step", "payment");
Sentry.setContext("cart", { ...cartSnapshot });

// payment submission
breadcrumb("payments", "Submitting to Stripe", { amount_cents: total });
try {
  await stripe.createPaymentIntent(params);
} catch (err) {
  Sentry.captureException(err); // scope already rich — no withScope needed
}
```

---

## Pitfalls

### 1. High-cardinality tags

**Mistake:** `Sentry.setTag("order.id", order.id)` — setting a unique identifier as a tag.

**Why it's bad:** Tags are indexed. One unique value per event means your tag index grows unboundedly and provides no filtering value (every value appears once). Sentry may also begin dropping or truncating high-cardinality tag data after a certain threshold.

**Fix:** Put unique identifiers in `setContext`, not `setTag`. Tags should have a small, bounded set of values: plan names, region names, feature flag states, checkout step names. If you genuinely need to find a specific order's error, search by user instead and filter from there.

```js
// Wrong
Sentry.setTag("order.id", "ord_928374928374");

// Right
Sentry.setContext("order", { id: "ord_928374928374", status: "pending" });
```

### 2. Forgetting to clear user on logout

**Mistake:** Never calling `Sentry.setUser(null)` on session end.

**Why it's bad:** In a browser SPA, if user A logs out and user B logs in on the same page, user B's errors are misattributed to user A until a hard reload.

**Fix:** Call `Sentry.setUser(null)` in your logout handler, before or as part of clearing local session state.

### 3. Using withScope when you meant a persistent set, or vice versa

**Mistake:** Wrapping `Sentry.setUser()` in `withScope`, so the user is only set for one capture call and then vanishes.

**Why it's bad:** All subsequent auto-captured errors in the same request/session will have no user attached.

**Fix:** Use top-level `Sentry.setUser()` for session-level data. Use `withScope` only for data that is specific to a single capture call and should not persist.

```js
// Wrong — user only exists inside the callback
Sentry.withScope((scope) => {
  scope.setUser({ id: user.id }); // disappears after callback
  doSomething();
});

// Right — user persists for the lifetime of this session
Sentry.setUser({ id: user.id });
```

### 4. Adding custom keys to breadcrumbs

**Mistake:**
```js
Sentry.addBreadcrumb({
  category: "checkout",
  message: "Order placed",
  order_id: "ord_12345", // custom top-level key
});
```

**Why it's bad:** Only `type`, `category`, `message`, `level`, `timestamp`, and `data` are in the Sentry breadcrumb interface. Any other top-level key is silently dropped at ingest. You'll see the breadcrumb but `order_id` will be missing.

**Fix:** Put extra data inside the `data` object:
```js
Sentry.addBreadcrumb({
  category: "checkout",
  message: "Order placed",
  data: { order_id: "ord_12345" }, // correct
});
```

### 5. Logging sensitive PII into context

**Mistake:** `Sentry.setContext("user_profile", { ssn: user.ssn, card_number: card.number })`.

**Why it's bad:** Sentry is a third-party service. Sending PII you are not legally or contractually allowed to send is a compliance violation, and once data is in Sentry's cloud it is hard to purge.

**Fix:** Scrub PII before it enters Sentry. For truly sensitive fields, omit them. For moderately sensitive fields, mask or hash them. L09 covers PII scrubbing systematically. For now, apply common sense: never log passwords, payment card numbers, SSNs, or government IDs into any context field.

### 6. Calling setContext with the same name twice (last write wins)

**Mistake:** Setting `Sentry.setContext("request", { ... })` in one middleware and then `Sentry.setContext("request", { ... })` later, expecting them to merge.

**Why it's bad:** `setContext` replaces the entire context object under that name. The second call overwrites the first completely — there is no deep merge.

**Fix:** If you need to build a context object from multiple places, assemble it first and set it once, or use distinct names for distinct panels.

### 7. Assuming breadcrumbs persist across page navigations

**Mistake:** Expecting a user's breadcrumbs from page 1 to appear in an error on page 2.

**Why it's bad:** In a traditional MPA (multi-page app), each navigation creates a fresh page context. The SDK reinitializes and the breadcrumb buffer resets. In a SPA, navigation breadcrumbs are auto-captured as `navigation` type events, but the buffer itself is maintained across route changes.

**Fix:** If you need cross-page session context in an MPA, persist key state to `sessionStorage` and re-set it on each page load via your Sentry initialization bootstrap.

---

## Terms Used

**Scope**
The container of metadata (user, tags, context, breadcrumbs, fingerprint overrides) that Sentry merges into an outgoing event. The SDK maintains a hierarchy of global, isolation, and current scopes that merge in that order.

**Isolation scope**
The scope layer tied to one request (Node) or one page view (browser). Top-level methods like `Sentry.setUser()` write here by default. Prevents data from one user's request from bleeding into another's.

**Current scope**
The narrowest scope layer. `withScope(callback)` creates a temporary current scope that exists only for the duration of the callback, then is discarded. Useful for one-off enrichment on a single capture call.

**setUser**
SDK method that attaches identity to the scope. Accepts `id`, `email`, `username`, `ip_address` as well-known fields. Call with `null` to clear.

**setTag / setTags**
SDK methods that attach indexed, searchable key-value string pairs to the scope. Powers filtering, alert conditions, and distribution histograms in the Sentry UI.

**setContext**
SDK method that attaches an arbitrary JSON object under a named panel. Visible on the issue page but not indexed — cannot be searched or filtered across issues.

**addBreadcrumb**
SDK method that appends one entry to the breadcrumb ring buffer. Valid keys: `type`, `category`, `message`, `level`, `timestamp`, `data`. Auto-captured by the SDK for DOM events, XHR/fetch, console calls, and navigations.

**withScope**
Function that creates a temporary current scope, passes it to a callback, executes the callback, then discards the scope. Used for enrichment that should not persist beyond one capture call.

**Tag cardinality**
The number of distinct values a tag key takes across all events. Low-cardinality tags (e.g., `plan`: three possible values) are healthy. High-cardinality tags (e.g., `order.id`: millions of unique values) bloat the tag index and should be moved to context.

**Ring buffer**
The data structure used to store breadcrumbs on the scope. Fixed-size: when full, adding a new breadcrumb drops the oldest. Controlled by the `maxBreadcrumbs` SDK option.

**environment**
A first-class SDK field (set at `Sentry.init` time) that scopes issues and alerts to a deployment environment like `production`, `staging`, or `development`. Issues are tracked per-environment in the UI.

**release**
A first-class SDK field (set at `Sentry.init` time) that links events to a specific code version. Enables "first seen in release" and regression detection. Covered deeply in L04.

---

## Going Deeper

**Extend your skills:**

- **Breadcrumb filtering:** You can intercept and modify or drop breadcrumbs before they are stored using the `beforeBreadcrumb` init option. This is useful for filtering out noise (e.g., polling XHRs) and for masking sensitive values in auto-captured network breadcrumbs.
- **User feedback:** Once you have `setUser` wired up, Sentry's user feedback widget can prompt the authenticated user for a comment immediately after a crash — the user identity you set is automatically attached.
- **Context7 / Sentry docs:** The official enriching-events pages for your platform break down every field: [docs.sentry.io/platforms/javascript/enriching-events/](https://docs.sentry.io/platforms/javascript/enriching-events/)

**Bridge to the next rung:**

In L03 — Grouping and Fingerprinting — you will learn how Sentry decides whether two events are "the same problem" and groups them into one issue. The tags and context you set here become essential: once you understand grouping, you will use tags to spot when one "issue" is actually three different problems happening in different regions or on different plans — a distinction only visible because you attached those tags in this lesson.

---

*Sources consulted for factual accuracy:*
- [Sentry Scopes — JavaScript](https://docs.sentry.io/platforms/javascript/enriching-events/scopes/)
- [Sentry Breadcrumbs — JavaScript](https://docs.sentry.io/platforms/javascript/enriching-events/breadcrumbs/)
- [Sentry Tags — JavaScript](https://docs.sentry.io/platforms/javascript/enriching-events/tags/)
- [Sentry Context — JavaScript](https://docs.sentry.io/platforms/javascript/enriching-events/context/)
- [Sentry Identify User — JavaScript](https://docs.sentry.io/platforms/javascript/enriching-events/identify-user/)
- [Sentry Breadcrumbs Interface — Developer Docs](https://develop.sentry.dev/sdk/data-model/event-payloads/breadcrumbs/)
