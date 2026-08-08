---
title: "Google Analytics (GA4) — Product Analytics: CONCEPTS Ladder"
tags: [google-analytics, ga4, product-analytics, study-guide, concepts]
---

# Google Analytics (GA4) — Product Analytics: CONCEPTS Ladder

GA4 is Google's current analytics platform, released in 2020 and made the default in 2023 when Universal Analytics was sunset. It is built on a single event-based data model: every interaction — page view, click, purchase — is an event, and every event can carry arbitrary key-value parameters. That shift sounds simple, but it rewires how you think about measurement, attribution, and data trust. This ladder takes you from the first tag fire to designing a warehouse-grade event taxonomy.

---

## Rung 1 — [Beginner] What GA4 Actually Measures: The Page View Is an Event

**Cluster:** Why GA4 exists; the install moment; the single "hit type" is an event; automatically-collected events (`page_view`, `session_start`, `first_visit`); the Realtime and "today" reports; what a property and data stream are; the gap between "tag fires" and "data is correct."

GA4 replaces the concept of distinct "hit types" (pageview, event, transaction) with a single primitive: the event. When you add the gtag.js snippet — or load the Google tag via Google Tag Manager — GA4 immediately begins firing a handful of events automatically: `page_view` on each navigation, `session_start` when a new session opens, and `first_visit` for new users. A **property** is your GA4 account unit; a **data stream** is the specific source (web, iOS app, Android app) feeding it. The Realtime report shows hits within the last 30 minutes and is your first proof the plumbing works — but seeing events there does not guarantee your parameters are correct or complete.

**Handle:** Install the GA4 tag (gtag.js snippet) on a test page, open the Realtime report, click around, and screenshot your own `page_view` and `session_start` events appearing live — proving the round trip from browser to GA4.

---

## Rung 2 — [Beginner] From Sessions to Events: Unlearning Universal Analytics

**Cluster:** Universal Analytics' hit-based/session-centric model (pageviews, events with category/action/label, screenviews) vs GA4's event-based model; why there is no "bounce rate" in the old sense; engagement-based sessions and engaged sessions; why GA4 reports look unfamiliar; the death of the UA category/action/label schema and what replaces it.

Universal Analytics organized data around sessions and used a rigid hit taxonomy — pageview hits, event hits (each with a required Category, Action, and optional Label/Value), transaction hits. GA4 abolishes those categories entirely: there is no Category/Action/Label, and every interaction is just an event with parameters you define. The session concept persists but is redefined: a session now qualifies as an "engaged session" if it lasts longer than 10 seconds, contains a key event, or has two or more page views — replacing bounce rate with its inverse, **engagement rate**. Reports look different because the default dimensions and the session model are different; UA muscle memory actively misleads you here.

**Handle:** Write a one-page "translation table" mapping five UA concepts (pageview, event category/action/label, session, bounce rate, goal) to their GA4 equivalents, with a sentence on what genuinely has no direct equivalent.

---

## Rung 3 — [Novice] Events and Parameters: The Atomic Unit

**Cluster:** Anatomy of a GA4 event (event name + parameters); the four event categories (automatically collected, enhanced measurement, recommended, custom); enhanced measurement events and toggling them; recommended-event naming conventions and why they matter; automatically-collected parameters (`page_location`, `language`, etc.); event naming hygiene (snake_case, reserved names, case-sensitivity).

Every GA4 event has a name and zero or more parameters — plain key-value pairs. Events fall into four tiers: **automatically collected** (fired by the tag without any configuration), **enhanced measurement** (opt-in per data stream: `scroll` at 90% depth, `click` for outbound links, `file_download`, `form_start`/`form_submit`, `video_start`/`video_progress`/`video_complete`, and `view_search_results` for site search), **recommended** (named events Google documents for common use cases, like `purchase` or `sign_up`, that unlock richer reporting when used exactly as specified), and **custom** (anything you define). Event names are case-sensitive and must use snake_case; a name like `AddToCart` and `add_to_cart` are two different events. Reserved names (`app_exception`, `session_start`, etc.) cannot be reused as custom event names.

```json
{
  "name": "add_to_cart",
  "params": {
    "currency": "USD",
    "value": 29.99,
    "items": [{ "item_id": "SKU-42", "item_name": "Trail Mug", "price": 29.99 }]
  }
}
```
*The shape every GA4 event reduces to: a name plus a bag of parameters.*

**Handle:** Enable enhanced measurement on your data stream, then fire one custom event with two custom parameters via `gtag('event', 'your_event_name', { param_one: 'value', param_two: 123 })`, and document for each event whether it was automatic, enhanced, recommended, or custom.

---

## Rung 4 — [Novice] Wiring the Pipes: gtag.js, GTM, and the dataLayer

**Cluster:** Two ways to send data — direct gtag.js vs Google Tag Manager; the GTM container/tag/trigger/variable model; the dataLayer as the contract between site and tag manager; the Google tag (config) vs event tags; why GTM decouples tracking changes from code deploys; trade-offs (engineering control vs marketer autonomy); where consent and load order live.

Raw `gtag.js` is fast to implement but bakes tracking logic into your codebase — every change requires a code deploy. Google Tag Manager (GTM) inverts this: your engineers push a thin container snippet and a `dataLayer` array; marketers and analysts then build **tags** (what fires), **triggers** (when it fires), and **variables** (data to read) inside the GTM UI and publish without touching application code. The `dataLayer` is the explicit contract — your code pushes structured objects into it, and GTM reads from it. One GTM container can house the GA4 config tag (which loads gtag globally) plus multiple GA4 event tags. The trade-off is complexity: GTM adds a debugging surface, a publish workflow, and an additional failure mode when the dataLayer push and the GTM trigger disagree.

**Handle:** Re-implement the same custom event from Rung 3 through GTM instead of raw gtag: push to the dataLayer in code, then build the GTM trigger and GA4 event tag that reads it, and confirm parity between both approaches in the Realtime report.

---

## Rung 5 — [Intermediate] Trust Nothing Until DebugView Says So

**Cluster:** DebugView and how to enter debug mode (`debug_mode` parameter, GA Debugger Chrome extension, GTM Preview); reading the event stream with per-event parameter inspection; the GTM Preview/Tag Assistant pane; inspecting the network request / collect payload; latency and the difference between DebugView (near-real-time) and standard reports (processing delay, typically 24–48 hours); common "my event isn't showing up" failure modes.

Standard GA4 reports process with a delay — events you fire now may not appear in most reports for 24–48 hours. DebugView is the exception: it shows a near-real-time stream of events from devices in debug mode, with full parameter payloads expandable per event. You enter debug mode by adding `'debug_mode': true` as a parameter, installing the Google Analytics Debugger Chrome extension, or using GTM's Preview mode. Alongside DebugView, inspecting the raw network request (the `/collect` or `mp/collect` endpoint in browser DevTools) lets you see exactly what the tag sent — the ground truth before any GA4 processing. The most common failure modes are: event fires but parameters are missing or misspelled; the wrong stream measurement ID is configured; an ad blocker or consent denial silently suppresses the hit.

**Handle:** Put a real event into a deliberately broken state (wrong parameter name or missing value), reproduce the failure in DebugView, then fix it and capture before/after screenshots of the event payload.

---

## Rung 6 — [Intermediate] Scope Is Everything: Event, User, Session, and Item

**Cluster:** The four scopes (event, user, session, item); how `client_id` and `user_id` define a user and where they come from; how sessions are defined and the session timeout / new-campaign rules; custom dimensions and custom metrics registered at a given scope; user properties vs event parameters; why mixing scopes in one report produces nonsense (cardinality + scope mismatch); registering custom definitions so parameters become reportable.

GA4 attaches every piece of data to a scope that controls how it joins with other data in reports. **Event scope** means a value belongs to a single event row. **Session scope** spans all events in one session. **User scope** spans all events for that user across all sessions. **Item scope** is for individual products within an e-commerce event. The anonymous identifier is `client_id` (a first-party cookie set by GA4); if you call `gtag('set', 'user_id', ...)` after authentication, GA4 can stitch sessions across devices. You must explicitly **register** any custom event parameter as a custom dimension (or custom metric) inside GA4 Admin before it appears as a selectable dimension in reports — unregistered parameters are collected but not reportable through the UI (though they are available in BigQuery export). Mixing scopes in a single report — for example, trying to see a user-scoped property alongside an item-scoped metric — produces mathematically incorrect aggregations.

**Handle:** Register one event-scoped custom dimension and one user-scoped user property, then build a report combining a user-scoped and event-scoped field — and write a short explanation of why the numbers look the way they do.

---

## Rung 7 — [Advanced] Key Events (Conversions) and Where Credit Goes

**Cluster:** Marking an event as a key event (the March 2024 rename from "conversion"); counting methods (once per event vs once per session); key event rate at session and user scope; attribution models and attribution/lookback window settings; the Google Ads link and why conversion definitions there can diverge from GA4; channel groupings and source/medium; why a key event must map to a clean, deduplicated event.

In March 2024, Google renamed what GA4 called "conversions" to **key events** inside GA4, reserving the word "conversion" for the Google Ads side of the integration. The distinction matters: when you mark a GA4 event as a key event and link GA4 to Google Ads, the event is *imported* into Ads as a conversion — but the two platforms can apply different attribution and counting rules, causing numbers to diverge. In GA4, you choose a counting method: **once per event** (counts every firing) or **once per session** (at most one per session regardless of how many times the event fires). Attribution in GA4 is configurable: you can switch between data-driven, last click, first click, linear, position-based, and time-decay models in Admin settings, and you set a lookback window per key event. A key event is only meaningful if the underlying event is clean — a misconfigured event that double-fires produces a key event count that misrepresents reality at every layer above it.

**Handle:** Promote one event to a key event, choose its counting method deliberately, and write a short rationale connecting the event definition to the business question it answers — plus how it would appear in attribution reports.

---

## Rung 8 — [Advanced] Consent, Cookies, and the Data You Don't Collect

**Cluster:** Cookies and identifiers GA4 uses; Consent Mode v2 and its four signals (`analytics_storage`, `ad_storage`, `ad_user_data`, `ad_personalization`); basic vs advanced consent mode and cookieless pings; conversion and behavioral modeling to recover denied-consent data (check current docs for activation thresholds — they involve minimum daily user and event volume requirements over a rolling window); IP handling and data-region controls; data retention settings; the June 15, 2026 consolidation where `ad_storage` becomes the sole Consent Mode control over Google Ads data from GA4 (Google Signals narrows to signed-in behavioral reporting only); how consent state surfaces downstream in reports and BigQuery.

GA4 uses first-party cookies (`_ga`, `_ga_<ID>`) to persist `client_id` across sessions. Consent Mode v2 introduces four boolean signals that gate what GA4 and Google Ads can collect and use: `analytics_storage` gates GA4 cookie writes; `ad_storage` gates Google Ads cookies and, as of June 15, 2026, is the *sole* Consent Mode control over all Google Ads data flowing from GA4 (previously co-governed by the Google Signals setting, which now controls only signed-in behavioral reporting). `ad_user_data` and `ad_personalization` control how data is used for ad targeting. In **advanced** Consent Mode, GA4 sends cookieless "ping" hits even when consent is denied, which feeds behavioral modeling — a machine-learning layer that estimates conversions and sessions for the denied-consent population; thresholds for model activation involve minimum daily traffic and consent-granted volume requirements, so check current Google documentation for exact figures. Data retention is configurable (2 or 14 months on standard properties); events older than the retention window are deleted from the UI but the BigQuery export retains the raw data independently.

**Handle:** Implement Consent Mode v2 default-denied and update-on-consent calls wired to a consent banner, then verify in DebugView and network requests that all four consent signals flip correctly with the banner choice — and document what data you receive in granted vs denied states.

---

## Rung 9 — [Expert] Exploring Data and Sending It Server-Side

**Cluster:** The Explorations module — free-form, funnel, path, and segment-overlap explorations; building and comparing segments; sampling and cardinality ("(other)" rows) and how they distort exploration results; the Reporting Identity setting (blended/observed/device-based) and its effect on user de-duplication; the Measurement Protocol for server-originated events; server-side tagging via a tag server proxy; reconciling client-side and server-side events without double-counting.

Explorations are GA4's ad-hoc analysis workspace, sitting above the standard reports and offering drag-and-drop free-form tables, funnel visualizations, path analyses, and segment-overlap diagrams. They are powerful but come with two distortions to understand: **sampling** (large date ranges or complex queries trigger sampled results, flagged with an orange icon) and **cardinality** (high-cardinality dimensions get bucketed into an "(other)" row, hiding a portion of data). The **Reporting Identity** setting controls how GA4 merges signals to de-duplicate users across devices — blended (uses modeling), observed (only directly observed cross-device signals), or device-based (no cross-device stitching). The **Measurement Protocol** lets you send events from any server-side context (purchase confirmation, CRM event, offline conversion) by POSTing directly to GA4's collection endpoint with a valid `client_id` and `api_secret` — but you must pass the correct `client_id` from the browser session to avoid creating ghost users. Server-side tagging via a tag server sits between the browser and GA4, enriching or filtering data before forwarding.

```json
{
  "client_id": "1712345678.1698765432",
  "events": [
    { "name": "subscription_renewed", "params": { "session_id": "1712349000", "plan": "pro" } }
  ]
}
```
*A minimal Measurement Protocol payload — `client_id` and `session_id` are what let this server-fired event join the user's existing GA4 session.*

**Handle:** Build a funnel exploration for a multi-step flow, segment it by a custom dimension, then send one event via the Measurement Protocol from a script and confirm it joins the same user's session in DebugView.

---

## Rung 10 — [Master] The Raw Truth: BigQuery Export and Designing the Event Model

**Cluster:** The GA4 BigQuery export as the unsampled source of truth; daily (batch) vs streaming export and the `events_YYYYMMDD` / `events_intraday_YYYYMMDD` tables; the nested/repeated schema (`event_params`, `user_properties`, `items` as RECORDs) and `UNNEST`; export limits on standard properties (check current docs — GA4 360 raises these limits substantially); fields not populated in intraday tables; designing a governed event taxonomy (naming conventions, parameter registry, a tracking plan as the organizational contract); auditing implementation against the plan via SQL; deduplication and identity reconciliation at the warehouse layer.

Enabling the GA4 → BigQuery link gives you unsampled, unthrottled raw data — every event row as it was collected, with no cardinality bucketing. The schema is date-sharded: `events_YYYYMMDD` tables contain finalized daily data; `events_intraday_YYYYMMDD` tables are refreshed throughout the day but are incomplete and missing some fields (notably certain user-level fields are only populated in the final daily table). Every event row has nested repeated records for `event_params`, `user_properties`, and `items` — to query any specific parameter you must `UNNEST` the array and filter by key, then `COALESCE` across the four typed value columns (`string_value`, `int_value`, `float_value`, `double_value`). Standard (free) properties have export volume limits; check current Google documentation for exact row and event limits, as GA4 360 raises them substantially. The BigQuery layer is also where **identity reconciliation** becomes a real engineering problem: the same user may arrive via browser (client_id), authenticated session (user_id), and a Measurement Protocol call from the server — stitching these correctly requires deliberate design, not just hoping GA4 does it. A **tracking plan** — a living document that specifies every event name, each parameter name and type, its scope, and which events are key events — is the governance artifact that makes the BigQuery layer trustworthy. Without it, the warehouse fills with inconsistent event names, misscoped parameters, and no way to audit whether the implementation matches the intent.

```sql
SELECT (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'page_location') AS page_location
FROM `project.dataset.events_20260601`
WHERE event_name = 'page_view'
```
*Reaching into the nested `event_params` array is the one SQL idiom every BigQuery query against the GA4 export needs.*

**Handle:** Connect BigQuery export, write a query that `UNNEST`s `event_params` to reconstruct a funnel from raw rows, reconcile the funnel numbers against the GA4 Explorations UI, and publish a one-page tracking plan (event names, params, scopes, key events) that the whole team commits to as the source of truth.
