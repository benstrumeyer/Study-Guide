# Scope Is Everything: Event, User, Session, and Item

> **Scope mismatches silently corrupt analysis**: every dimension and metric lives at exactly one scope, and putting the wrong scopes together in a single report produces numbers that are technically computed but analytically meaningless.

**Tier:** Intermediate  ·  **Lesson handle:** Register one event-scoped custom dimension and one user-scoped user property, then build a report that combines a user-scoped and event-scoped field and explain why the numbers look the way they do.

---

## Intuition

Imagine a newspaper. The newspaper has multiple levels of information attached to it:

- **The paper itself** (the publication run): printed in New York, edition date June 13.
- **Each article** in that paper: written by a specific reporter, covering a specific topic.
- **Each paragraph** in each article: quoting a specific source, carrying a specific claim.
- **Each product advertised**: brand name, price, SKU.

If a friend asks "how many articles were written by reporters based in Chicago?", that's a clean question because both the thing you're counting (articles) and the filter you're applying (reporter's city) live at the same level — the article level. The answer is unambiguous.

But if they ask "how many *paragraphs* were written by reporters based in Chicago?", suddenly the question breaks. A paragraph doesn't have a city. The reporter who wrote the article has a city. You have to join up from paragraph to article to reporter to get an answer, and depending on how you do that join, you might double-count or drop rows or get something meaningless.

That is scope in GA4. Every piece of data you collect lives at exactly one level: **event**, **user**, **session**, or **item**. The moment you try to combine data from two different levels in a single flat table — which is what every GA4 report is — the system has to make choices about how to join them, and those choices produce numbers that can look plausible while being analytically wrong.

Understanding scope is not an advanced topic. It is the foundational literacy of GA4. Without it, you will spend hours debugging numbers that are wrong for a reason you cannot see.

---

## What's Actually Happening

### The Four Scopes

GA4 organizes all data around four scopes. Each scope defines the grain at which a piece of information is "true."

**Event scope**

An event-scoped value is true for exactly one event occurrence. If you fire a `video_play` event with a parameter `video_title: "Product Demo"`, that title belongs to that one event instance. The next `video_play` event might have `video_title: "Tutorial"`. Event scope is the most granular. It cannot "remember" anything about other events; it exists only in the moment of the event.

This is also the scope of most built-in parameters: `page_location`, `page_title`, `session_id`, `engagement_time_msec`. They travel with the event and disappear when the event is processed.

**User scope**

A user-scoped value is true about the person (as far as GA4 can tell) across all their events. You set a user property like `subscription_tier: "pro"`, and GA4 will associate that value with the user's `client_id` (or `user_id`, if you've wired one). From that point forward, every event this user fires carries that property in the background, even if you don't explicitly include it in the event payload.

Crucially, user properties are sticky. If you set `subscription_tier: "pro"` and the user later upgrades, you have to send the updated value explicitly — GA4 will not infer it.

**Session scope**

This is the scope that trips people up: **GA4 does not support session-scoped custom dimensions.** There is no mechanism to register a custom definition at session scope. GA4 knows about sessions internally (it generates a `session_id` and `session_number` with each event), but you cannot create a custom attribute that attaches once per session and flows to all events in that session. If you want a value to be "session-level," you must send it as an event-scoped parameter on every event in the session. This is a deliberate architectural decision by Google, not an oversight.

The built-in session-level data (like `session_source`, `session_medium`, `session_campaign`) is computed by GA4 on the backend from the first-event attribution rules — it is not a scope you can attach custom data to.

**Item scope**

Item scope exists specifically for e-commerce. When you fire a `purchase` or `add_to_cart` event, the `items` array in the event payload can carry product-level data: `item_id`, `item_name`, `price`, `quantity`, `item_category`, and so on. Custom attributes on those items are item-scoped. They describe the product being interacted with, not the event that wrapped them or the user who triggered it. Item-scoped custom dimensions require registration just like the other scopes, and they have a separate limit.

### How client_id and user_id Define "a User"

GA4's concept of a user is built from two identifiers, and understanding which one is active at any moment matters enormously when you look at user-scoped dimensions.

**client_id** is a randomly generated UUID that GA4's gtag library writes into a first-party cookie named `_ga` in the user's browser. It persists until the cookie expires or the user clears it. The client_id is device-and-browser-specific: the same human on their laptop and their phone will appear as two different users to GA4 unless you stitch them together.

**user_id** is an identifier you supply. It is typically the authenticated user's ID from your own database — an integer, a UUID, whatever you use internally. You set it like this:

```js
gtag('config', 'G-XXXXXXXXXX', {
  user_id: 'usr_7492'
});
```

Or via gtag's `set` command:

```js
gtag('set', 'user_properties', {
  crm_id: 'usr_7492'   // a user property — not the same as user_id
});
```

Note the distinction: `user_id` (the config parameter) is the identity stitching signal. User properties are arbitrary key-value pairs you attach to users. When GA4 has a `user_id`, it attempts to stitch sessions across devices — a logged-in user on mobile and desktop can be counted as one user rather than two. Without `user_id`, GA4 can only use cookies, which fragment at device boundaries.

User properties (set via `gtag('set', 'user_properties', {...})` or via GTM's User Properties section) are the data payloads at user scope — things like `account_type`, `subscription_tier`, `preferred_language`. These are what you register as user-scoped custom dimensions in the Admin UI.

### How Sessions Are Defined

A GA4 session begins when a user sends a `session_start` event (which GA4 fires automatically). A session ends — and a new one begins — under two conditions:

1. **Timeout**: 30 minutes of inactivity by default. You can increase this up to 7 hours and 55 minutes in Admin > Data Streams > Configure Tag Settings. If the user returns after the timeout, GA4 fires a new `session_start`.

2. **New campaign**: If a user arrives via a new UTM-tagged URL, GA4 starts a new session regardless of the timeout. The logic here is that attribution-relevant context changed, so analytically it is a new visit.

Within a session, GA4 automatically assigns a `session_id` (a timestamp-derived integer) and a `session_number` (an incrementing count for this user). These travel on every event in the session as automatically collected parameters. Because they are event-scoped parameters, they are not user-scoped — but because GA4 attaches them to every event, you can effectively "group by session" in Explorations using these fields.

### Custom Definitions: Making Parameters Reportable

Here is the central bureaucratic fact of GA4 custom data: **sending a parameter in an event is not enough to make it appear in reports.** GA4 collects the parameter in the raw data stream, but the reporting UI will not surface it until you register it as a custom dimension or custom metric in Admin.

Think of it as a two-step process:

1. You send the parameter (via gtag or GTM).
2. You tell GA4's reporting layer to "look for" that parameter and create a dimension from it.

Registration creates the column in the report. Before registration, the data is being captured but is invisible in standard reports. After registration, the dimension appears in Explorations, report customization, and segments — but only for data collected *after* the registration date. There is no backfill. This is why you register custom definitions early, even if you are still testing.

**Registration limits (check current docs for exact figures, these can change):**
- Standard properties: approximately 50 event-scoped, 25 user-scoped, 10 item-scoped custom dimensions per property.
- GA4 360 (enterprise): substantially higher limits across all scopes.

Custom metrics (numeric values you want to aggregate) follow the same registration requirement and scope rules.

### The Scope Mismatch Problem in Detail

Here is where things get analytically dangerous.

Every GA4 report is, at its core, a flat table. Rows are dimension values. Columns are metric values. GA4 has to compute a single row for each unique combination of dimension values.

When you mix a user-scoped dimension with an event-scoped metric in the same report, GA4 must aggregate across levels. Consider this scenario:

- User A has user property `subscription_tier: "pro"`.
- User A fires 12 events in a session.
- Three of those events are `purchase` events.

If you build an Exploration with `subscription_tier` (user-scoped) as the dimension and `event_count` (event-scoped) as the metric, GA4 will show "pro" → 12. That looks fine.

But now suppose you add a second dimension: `page_title` (event-scoped). Now GA4 must show one row per `(subscription_tier, page_title)` combination. The metric `event_count` per row will be the count of events where this specific page was viewed AND the user's tier was pro. This can produce totals that, when summed, exceed or fall below the single-dimension total, because the join logic is doing something subtle at each level of aggregation.

The more insidious case: **blanks and (not set).** When GA4 cannot assign a user-scoped value to an event because the property was set later, or on a different device, or never sent for that user, you get `(not set)` in user-scoped dimension cells. This is not a data quality error — it is a scope gap. The event happened, but the user-level attribute was not available at that grain.

**Inflated totals** happen when a user-scoped dimension is combined with a metric that counts events. Because a user property "applies to" all events by a user, GA4 may attribute those events to a user property value that was set later in the user's lifecycle — creating apparent causality that does not exist.

The practical rule: **report on event-scoped metrics with event-scoped dimensions, and user-scoped metrics with user-scoped dimensions.** When you must combine them, be explicit about what the aggregation means and treat the numbers with skepticism.

### Why Item Scope Is Its Own Island

Item-scoped dimensions only make sense in the context of e-commerce events — `view_item`, `add_to_cart`, `purchase`, and their cousins. An item dimension like `item_category` cannot be meaningfully attached to a `page_view` event, because `page_view` carries no items array. If you try to combine `item_category` with a metric derived from non-e-commerce events, you will get `(not set)` for all rows where the event had no items, which is most of your data. Item scope is a specialized tool; keep it confined to e-commerce analysis.

```mermaid
erDiagram
    USER ||--o{ SESSION : "has many"
    SESSION ||--o{ EVENT : "contains"
    EVENT ||--o{ ITEM : "may carry (ecommerce only)"
```
*The four scopes nest like Russian dolls: user, session, and event are always present — item scope only exists inside ecommerce events.*

---

## The Workflow (Copy This)

### Part 1: Register an Event-Scoped Custom Dimension

**Step 1 — Choose a parameter you are already sending (or plan to send).**

Pick something event-specific that varies per event. Good examples: `video_title`, `article_category`, `search_term`, `cta_label`. For this exercise, assume you are sending a `content_type` parameter on your `page_view` events — something like `"blog"`, `"product"`, `"landing"`.

Make sure you are actually sending this parameter:

```js
gtag('event', 'page_view', {
  content_type: 'blog'
});
```

Or in GTM, add `content_type` as an Event Parameter in your GA4 Event tag, mapped to a Data Layer Variable.

**Step 2 — Open Admin.**

Navigate to your GA4 property. Click **Admin** (the gear icon, bottom-left).

**Step 3 — Navigate to Custom Definitions.**

Under the **Property** column, click **Data display** > **Custom definitions**.

**Step 4 — Create the event-scoped dimension.**

Click **Create custom dimension**. Fill in:
- **Dimension name**: `Content Type` (this is the display name in reports)
- **Scope**: `Event`
- **Description**: `Type of content page: blog, product, landing` (optional but useful)
- **Event parameter**: `content_type` (exact parameter name, case-sensitive, must match what you send)

Click **Save**.

**Step 5 — Verify.**

Go to DebugView (Admin > DebugView). Trigger a page view on your site with `?_dbg=1` appended to the URL (or with debug mode enabled in GTM). Find the event, click it, and confirm `content_type` appears in the parameter list. Then go to Explore > Blank Exploration. Add `Content Type` as a dimension. If you registered it in the last 24–48 hours and data has been flowing, you should see values.

---

### Part 2: Register a User-Scoped User Property

**Step 1 — Send a user property.**

User properties are set via gtag with `user_properties`, not as event parameters. Place this in your app where you know the user's account type — typically after authentication:

```js
gtag('set', 'user_properties', {
  account_type: 'free'   // or 'trial', 'paid', etc.
});
```

This applies to all subsequent events for this user in this session. You do not need to re-send it on every event, but you do need to re-send it if the value changes (e.g., the user upgrades mid-session).

If you are using GTM, add a row in the **User Properties** section of your GA4 Configuration tag, mapping the property name `account_type` to a variable that holds the value.

**Step 2 — Register the user property as a user-scoped custom dimension.**

Return to **Admin > Data display > Custom definitions > Create custom dimension**:
- **Dimension name**: `Account Type`
- **Scope**: `User`
- **Description**: `User's subscription tier: free, trial, paid`
- **User property**: `account_type` (exact name, case-sensitive)

Click **Save**.

**Step 3 — Verify the property is being received.**

In DebugView, trigger an event after setting the user property. Click the event. In the "User properties" panel at the bottom of the event detail, you should see `account_type` listed with its value. If it appears in DebugView, GA4 is receiving it.

---

### Part 3: Build a Report that Combines Both Scopes

**Step 1 — Open Explorations.**

Go to **Explore** (the squiggly line icon in the left nav) and create a **Blank exploration**.

**Step 2 — Import your dimensions and metrics.**

Click the **+** next to Dimensions. Search for and add:
- `Account Type` (your user-scoped custom dimension)
- `Content Type` (your event-scoped custom dimension)
- `Page title` (event-scoped, built-in)

Click the **+** next to Metrics. Add:
- `Event count`
- `Active users`

**Step 3 — Build the first view (user-scoped only).**

Drag `Account Type` to **Rows**. Drag `Active users` to **Values**. This is a clean query: user-scoped dimension, user-scoped metric. The numbers should add up sensibly.

**Step 4 — Build the second view (event-scoped only).**

Create a new tab. Drag `Content Type` to **Rows**. Drag `Event count` to **Values**. Again, clean: event-scoped dimension, event-scoped metric.

**Step 5 — Build the mixed view.**

Create a third tab. Drag `Account Type` to **Rows**. Drag `Content Type` to **Columns** (or add it to Rows as a secondary dimension). Drag both `Event count` and `Active users` to **Values**.

**Step 6 — Analyze what you see.**

Look for:
- Rows where `Account Type` is `(not set)` — these are events where GA4 had no user property value, either because it was never sent for that user or because registration happened after those events.
- The row totals for `Event count` under each `Account Type`. Do they add up to the total event count you expect? Or do some events land in `(not set)`?
- If you add `Content Type` as a secondary dimension, notice that the totals stay consistent within each scope's own column but the cross-scope combination can produce surprising distributions.

Write down your observations. The goal is not to get "clean" numbers — it is to understand *why* the numbers look the way they do.

---

## Produce the Artifact

Fill this out for your own property. Use it as a scope register — the canonical reference for your tracking implementation.

```
SCOPE REGISTER — [Property Name]
Created: [Date]
Last updated: [Date]

## Registered Custom Dimensions

### Event-scoped
| Parameter name    | Display name    | Registered | Notes                           |
|-------------------|-----------------|------------|---------------------------------|
| content_type      | Content Type    | 2026-06-13 | Values: blog, product, landing  |
| video_title       | Video Title     |            | Fires on video_play events only |
| cta_label         | CTA Label       |            | Which CTA button was clicked    |

### User-scoped (User Properties)
| Property name     | Display name    | Registered | Notes                           |
|-------------------|-----------------|------------|---------------------------------|
| account_type      | Account Type    | 2026-06-13 | Values: free, trial, paid       |
| signup_cohort     | Signup Cohort   |            | YYYY-MM of first registration   |

### Item-scoped
| Parameter name    | Display name    | Registered | Notes                           |
|-------------------|-----------------|------------|---------------------------------|
| item_variant      | Item Variant    |            | Color/size variant of product   |

## Parameters NOT Registered (captured but not reportable)
| Parameter name    | Reason not registered                        |
|-------------------|----------------------------------------------|
| debug_mode        | Internal only, never report on it            |
| session_id        | Built-in; registering causes cardinality hell |

## Session Scope Workaround Log
| Dimension intent       | Solution chosen                                      |
|------------------------|------------------------------------------------------|
| A/B test variant       | Sent as event param on every event in session        |
| Referral source bucket | Use built-in session_source; no custom dim needed    |

## Scope Mismatch Watchlist
| Report / Exploration   | Dimension scope | Metric scope | Known issue                     |
|------------------------|-----------------|--------------|----------------------------------|
| Account Type × Events  | User            | Event        | ~15% (not set) — pre-reg events  |
```

---

## Pitfalls

**Pitfall 1: Registering a custom dimension after you start sending the parameter**

You fire `content_type` in all your events for two weeks before someone remembers to register it. The parameter is in your raw data stream, but the UI shows no historical values after registration. Fix: register custom definitions as part of your tracking plan *before* or *at the same time* you ship the tracking code. Data is not backfilled.

**Pitfall 2: Treating session-scoped data as if it exists**

You want to track which A/B test variant a user was in for a given session, so you set an event parameter on the first event of the session and expect it to appear on all subsequent events. It will not. If you only set `ab_variant` on `session_start`, then `ab_variant` will be blank on every other event. Fix: send the parameter on every event in the session, typically by setting it in a dataLayer push that your GA4 tag reads on every event.

**Pitfall 3: Sending client_id or user_id as a custom dimension**

These are unique per user or session, giving you potentially millions of distinct values. GA4 will begin bucketing the overflow values under `(other)` in reports once cardinality gets high (the threshold is roughly 500 distinct values in a given reporting window, though this varies). You burn a registration slot and get garbage data. Fix: never register high-cardinality identifiers as custom dimensions. Use them in BigQuery analysis where cardinality is not a problem.

**Pitfall 4: Mixing user-scoped dimensions with event-scoped metrics and trusting the totals**

You build a report: rows = `Account Type`, metric = `Purchase revenue`. The revenue under "free" users looks oddly high. The reason: a user upgraded from free to paid mid-month. Their property now says "paid," but earlier purchase events were attributed when the property said "free" — or vice versa, depending on when the property was processed. Fix: for conversion and revenue reporting by user segment, use BigQuery export where you can precisely join the event timestamp to the user property timestamp.

**Pitfall 5: Forgetting that user properties are sticky until explicitly overwritten**

You set `account_type: "trial"` when a user signs up. Three months later they cancel. If you never send `account_type: "churned"` or clear the property, GA4 will keep attributing events to them as "trial" users. Fix: send user property updates at every account state change — upgrade, downgrade, cancellation.

**Pitfall 6: Using the same parameter name for different semantic meanings at different scopes**

You have an event parameter `category` on your `select_content` event meaning "content category," and someone also sends `category` as a user property meaning "user segment." When you register `category` as event-scoped, then look at user-level data, the values will be confusing. Fix: use distinct, unambiguous names per scope — `content_category` for the event parameter, `user_segment` for the user property.

**Pitfall 7: Expecting item-scoped dimensions to appear on non-e-commerce events**

You register `item_category` as an item-scoped dimension and then look for it in a report that includes `page_view` events. Every page view row shows `(not set)` for item_category. This is correct behavior — page views have no items. Fix: item-scoped dimensions only have values in rows that correspond to e-commerce events carrying an `items` array. Keep item-scoped analysis in dedicated e-commerce explorations.

---

## Terms Used

**Scope** — The level at which a piece of data is "true": event, user, session, or item. Determines how the data aggregates in reports and what other data it can be cleanly combined with.

**Event scope** — A value that belongs to exactly one event occurrence. It does not persist across events unless explicitly re-sent.

**User scope** — A value that belongs to a user (identified by client_id or user_id) and persists across sessions until explicitly updated.

**Session scope** — The level at which session-level context exists in GA4. GA4 does not support custom session-scoped dimensions; session data is computed internally and available only through built-in fields like `session_id`, `session_source`, `session_medium`.

**Item scope** — A value that belongs to a product or item within an e-commerce event's `items` array. Describes what was interacted with at the product level.

**client_id** — A randomly generated identifier stored in the `_ga` first-party cookie by GA4's gtag library. Unique per browser-device combination. The default way GA4 identifies users when no `user_id` is set.

**user_id** — An identifier you provide (typically from your own authentication system) that GA4 uses to stitch together a single user's activity across devices and sessions. Set via `gtag('config', ..., { user_id: '...' })`.

**User property** — A key-value pair you associate with a user at user scope. Set via `gtag('set', 'user_properties', {...})`. Must be registered as a user-scoped custom dimension to appear in reports.

**Custom dimension** — A GA4 concept that promotes an event parameter (at event scope) or user property (at user scope) or item parameter (at item scope) into a reportable dimension column. Requires explicit registration in Admin > Custom definitions.

**Custom metric** — Like a custom dimension, but for numeric values you want to aggregate (sum, average, etc.). Same registration requirement and scope rules apply.

**Registration** — The Admin action of telling GA4's reporting layer to create a column for a given parameter or user property. Data before registration is not visible in standard reports; there is no backfill.

**Cardinality** — The number of distinct values a dimension has in a given reporting window. High-cardinality dimensions cause GA4 to group overflow values under `(other)`, hiding the long tail.

**Scope mismatch** — Combining a dimension at one scope with a metric or another dimension at a different scope in the same report. Produces totals that are technically computed but analytically unreliable — often manifesting as `(not set)` rows, inflated totals, or aggregations that do not sum correctly.

**(not set)** — GA4's placeholder when a dimension value cannot be determined for a given row. In the context of scope, it typically means: GA4 cannot assign a user-scoped property to this event because the property was never sent for this user, was set after the event, or was not available for the device/session that fired the event.

**Session timeout** — The period of inactivity after which GA4 considers a session to have ended. Default: 30 minutes. Configurable up to 7 hours 55 minutes in Admin > Data Streams > Configure Tag Settings.

---

## Going Deeper

**What to study next:**

1. **User Identity Stitching in BigQuery** — Pull the `user_pseudo_id` and `user_id` from the raw export and observe where they agree and disagree. You will see firsthand how the cookie-vs-authenticated-ID gap affects your user counts.

2. **The GA4 dimensions and metrics reference** — The official GA4 developer documentation lists every built-in dimension and metric with its scope. Scan this list once. It will immediately clarify which built-ins are safe to combine and which are not.

3. **Explorations: Segment Overlap** — Build a segment overlap exploration using two user-level segments. This forces you to think purely in user scope and exposes how user property registration quality affects segment membership.

4. **Analytics Mania's custom dimensions guide** — Jules Stuifbergen's tutorials are the most rigorous public resource on GA4 custom definitions and are regularly updated.

**Bridge to Lesson 7 — Key Events (Conversions) and Where Credit Goes:**

Now that you understand scope, you are ready for the conversion measurement layer. A "key event" in GA4 is just a toggle — you mark an event as a key event in Admin, and GA4 starts counting it specially. But *which* events to mark, *how* to count them (once per session vs. once per event), and *how credit is attributed* back to traffic sources are all decisions that depend on the event model you have built. Lesson 7 is where the event you carefully scoped and validated becomes a business metric — and where the definition of that event determines whether the metric is trustworthy or not.
