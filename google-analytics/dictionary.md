---
title: "Google Analytics (GA4) — Product Analytics Dictionary"
tags: [google-analytics, ga4, analytics, product-analytics, dictionary]
---

# Google Analytics (GA4) — Product Analytics Dictionary

Exhaustive, alphabetically sorted glossary of GA4 terms of art. Definitions are plain-language; examples are given where they aid understanding. Exact numeric limits change — always verify current figures in [Google's official configuration limits doc](https://support.google.com/analytics/answer/12229528).

---

## (other) row

A catch-all bucket that appears at the bottom of GA4 reports when a dimension has too many distinct values to display individually. Values that don't fit within the report's row limit are collapsed into `(other)`. High-cardinality dimensions — full page URLs, product SKUs, user-generated strings — are the most common causes. Reducing cardinality (by grouping or truncating values before collection) is the primary fix.

---

## ad_personalization

A Consent Mode v2 signal that controls whether data can be used to personalize advertising for a given user. When denied, Google will not use that user's data to build or target ad audiences, even if `ad_storage` is granted.

---

## ad_storage

A Consent Mode v2 signal that controls whether cookies and identifiers used for advertising (e.g., Google Ads click IDs, remarketing cookies) may be stored on the user's device. When denied, GA4 sends a cookieless ping instead of a full tagged hit, and advertising features are suppressed for that user.

---

## ad_user_data

A Consent Mode v2 signal (introduced alongside v2) that controls whether a user's data may be sent to Google for advertising purposes at all — distinct from `ad_storage`, which covers local storage. Requires explicit user consent under the EU Digital Markets Act. Denying it prevents user data from flowing to Google Ads and related products.

---

## analytics_storage

A Consent Mode v2 signal that controls whether GA4 may write first-party analytics cookies (e.g., `_ga`, `_ga_XXXXXXXX`) and store a `client_id`. When denied, GA4 still fires a cookieless ping but cannot associate the session with a persistent user identity.

---

## attribution model

The rule or algorithm that determines how credit for a key event (conversion) is distributed across the touchpoints in a user's journey. GA4 offers: **data-driven** (default, ML-based), **last click** (paid and organic or Google paid only), **first click**, **linear**, **position-based**, and **time decay**. Data-driven attribution requires a minimum threshold of key events to accumulate before it becomes active; check current docs for the exact minimum. The model affects what you see in Advertising and Conversion reports, not raw event counts.

---

## automatically collected events

Events that gtag.js or the Firebase SDK fires on your behalf with no code changes. Examples include `page_view`, `session_start`, `first_visit`, `user_engagement`, and app-specific events like `app_remove`. They cover baseline engagement without implementation effort, but their parameters are fixed by Google.

---

## behavioral modeling

A privacy-preserving estimation technique GA4 applies under Consent Mode v2. When users decline analytics consent, GA4 observes the behavior of statistically similar consenting users and infers what the non-consenting cohort likely did. The modeled data is blended into aggregate reports (total users, conversions, etc.) so that consent-declining users are not simply dropped from measurement. Modeling requires Advanced Consent Mode implementation and a sufficient consent-granted baseline; check current documentation for minimum traffic thresholds.

---

## basic consent mode

A Consent Mode v2 implementation pattern in which the tag (gtag.js or GTM tag) is loaded and fires only after the user makes a consent choice, or is blocked entirely when consent is denied. No cookieless ping is sent before consent. Simpler to implement than Advanced, but yields no pre-consent behavioral signal, so behavioral and conversion modeling cannot recover non-consenting user data.

---

## advanced consent mode

A Consent Mode v2 implementation pattern in which the GA4 tag fires immediately on page load regardless of consent state, sending a cookieless ping when consent is denied. The pre-consent ping provides an anonymized signal that GA4's ML uses for behavioral and conversion modeling. Advanced mode recovers more lost measurement but requires careful legal review — consult a privacy attorney for EEA/UK compliance.

---

## BigQuery export

GA4's built-in connector that writes raw event data from your property into a linked Google Cloud BigQuery project. The export creates daily tables (`events_YYYYMMDD`) and, if streaming export is enabled, intraday tables (`events_intraday_YYYYMMDD`). BigQuery export is the primary path to unsampled, unaggregated analysis, custom attribution, and long-term data warehousing beyond GA4's default retention window.

---

## cardinality

The count of distinct values a dimension can take. High-cardinality dimensions (e.g., full search query strings, order IDs) cause the `(other)` row in reports, slow query performance in Explorations, and strain GA4's index. Keeping custom dimensions low-cardinality — by bucketing, truncating, or hashing values before collection — preserves report fidelity.

---

## channel grouping

A rule-based classification system that maps `source/medium` combinations to human-readable marketing channels (e.g., Organic Search, Paid Social, Email, Direct). GA4 ships a **Default Channel Group** that covers common channels; you can create **Custom Channel Groups** in the property to override or extend defaults. Channel grouping is applied at query time, not collection time, so changing the rules re-classifies historical data retroactively within GA4 reports.

---

## client_id

A pseudonymous, randomly generated string that GA4 stores in the `_ga` first-party cookie to identify a browser/device across sessions. It takes the form `XXXXXXXXXX.YYYYYYYYYY` (two random integers). A single physical user will have multiple `client_id` values if they clear cookies, use different browsers, or use different devices. It is the baseline identity used when `user_id` is absent. Under Consent Mode v2, when `analytics_storage` is denied, no `client_id` cookie is written.

---

## collect payload

The HTTP POST request (or GET request via image beacon) that GA4 sends from the browser to Google's collection endpoint (`https://www.google-analytics.com/g/collect`). Each payload carries the event name, event parameters, the `client_id`, session information, and Consent Mode state flags. You can inspect payloads in browser DevTools (Network tab, filter by `collect`) or in DebugView. The Measurement Protocol uses the same endpoint for server-sent events.

---

## consent mode v2

The second generation of Google's Consent Mode framework, introduced in early 2024 and required for EEA/UK advertising features. It adds two new signals — `ad_user_data` and `ad_personalization` — alongside the original `analytics_storage` and `ad_storage`. Together the four signals let site owners communicate granular user consent choices to Google tags, triggering appropriate data-collection behavior (full hit, cookieless ping, or no signal). From mid-2025 Google began disabling advertising features for EEA/UK traffic on properties that had not implemented v2.

---

## container (GTM)

The deployable unit in Google Tag Manager. A container holds all tags, triggers, and variables for one site or app. It is identified by a Container ID in the format `GTM-XXXXXXX`. Publishing a container version pushes all its rules to production simultaneously. A single GTM account can hold multiple containers (e.g., one per domain or app).

---

## conversion

In the GA4 Advertising workspace and Google Ads, a "conversion" is a key event that has been imported into or is being shared with Google Ads for bidding and reporting. In GA4's own reports, the analogous concept is a **key event** (see below). The two terms are sometimes used interchangeably in casual usage, but Google formally separated them in 2023–2024: key events live in GA4, conversions live in Google Ads.

---

## conversion modeling

An ML technique that estimates the number of conversions attributable to ad campaigns even when direct measurement is impossible (due to consent refusal, cross-device gaps, or iOS tracking restrictions). GA4 feeds cookieless ping signals and consenting-user patterns into models that produce estimated conversion counts visible in Google Ads and the GA4 Advertising section. Requires Advanced Consent Mode and sufficient traffic; check current docs for thresholds.

---

## cookieless pings

The stripped, anonymized hits that GA4 sends to Google's servers when a user has not consented to analytics or advertising storage (Advanced Consent Mode only). A cookieless ping carries no `client_id`, no `user_id`, no detailed event parameters — only a minimal signal (device type, page URL at a broad level, conversion type) sufficient for aggregate modeling. The pings are never associated with individual users and cannot reconstruct a session.

---

## counting method

The rule that determines how many times a key event is counted per user or session. GA4 supports two counting methods per key event: **once per session** (a key event is counted at most once per session, no matter how many times the underlying event fires) and **once per event** (every instance of the event is counted). The choice significantly affects reported key event totals — e.g., `purchase` typically uses "once per event" while `first_visit` naturally occurs once per user.

---

## custom dimension

A dimension you define in GA4 Admin to expose an event parameter or user property in standard reports and Explorations. Custom dimensions have a scope (event, user, or item) and must be registered before they appear in the UI — data is not backfilled. GA4 allows up to 50 event-scoped and 25 user-scoped custom dimensions per property (verify current limits in docs). High-cardinality values (e.g., full URLs, user IDs) stored in custom dimensions quickly produce `(other)` rows.

---

## custom event

Any event you define and fire yourself, beyond automatically collected and recommended events. Custom events let you track product-specific interactions — e.g., `video_milestone`, `search_filter_applied`, `plan_upgraded`. They appear in GA4 reports only after the event fires at least once; you must also register any parameters as custom dimensions to see them in the UI. Avoid prefixes reserved by Google (e.g., `ga_`, `firebase_`, `google_`).

---

## custom metric

A numeric metric you define from an event parameter, registered in GA4 Admin. Analogous to custom dimensions but for quantitative values. Examples: `article_read_percentage`, `video_seconds_watched`. Scopes are the same as custom dimensions. Registered metrics appear in Explorations and can be used in calculated metrics.

---

## data retention

The period for which GA4 stores event-level data (used in Explorations and raw queries). As of current documentation, GA4 offers two settings: **2 months** and **14 months**. Standard aggregate reports are not affected by the retention window — they are pre-computed and stored indefinitely. Extending retention to 14 months is recommended for any property doing cohort or funnel analysis beyond 60 days. BigQuery export provides unlimited retention under your own GCP billing.

---

## data sampling

The practice of computing a report on a representative subset of data rather than the full dataset, when the query would otherwise be too large to process in time. GA4 Explorations can trigger sampling when the event scope of a query exceeds GA4's processing threshold. Sampled results are marked with a shield icon. Workarounds include narrowing date ranges, reducing segment complexity, or using BigQuery export for unsampled analysis.

---

## data stream

The connection between a digital surface (web, iOS app, Android app) and a GA4 property. Each stream has a unique Measurement ID (web: `G-XXXXXXXXXX`; apps use a Firebase App ID). A property can have multiple streams — e.g., one web stream + one iOS stream + one Android stream — all feeding into the same property. Stream-level settings control enhanced measurement, cross-domain tracking, and data filters.

---

## dataLayer

A JavaScript array (`window.dataLayer`) used by Google Tag Manager to pass structured data from your page or app code to GTM tags, triggers, and variables. You push objects to it: `dataLayer.push({ event: 'add_to_cart', item_name: 'Blue Widget' })`. GTM listens for `dataLayer.push` calls and uses them to fire tags and populate variables. The dataLayer is the standard decoupling layer between engineering and analytics — developers write to it; analytics teams read from it in GTM without needing further code deploys.

---

## DebugView

A real-time diagnostic screen inside GA4 Admin (Admin > DebugView) that displays events from devices in debug mode as they stream in. It shows event names, parameters, user properties, and the order of events within a session. Used to verify implementation during development. Events appear in DebugView only when `debug_mode=1` is active.

---

## debug_mode

A flag that routes GA4 hits to the DebugView interface instead of (or in addition to) normal processing. Activate it by: appending `?_ga_debug=1` to a URL when using the GA4 Debugger browser extension, setting `gtag('set', 'debug_mode', true)` in gtag.js, or enabling debug mode in the GTM Preview panel. Events sent in debug mode are visible in DebugView but are excluded from standard reports to avoid polluting production data.

---

## engagement rate

The percentage of sessions that are classified as engaged sessions. Calculated as: `(engaged sessions / total sessions) × 100`. Engagement rate is GA4's replacement for the Universal Analytics bounce rate concept — a high engagement rate is desirable (the inverse of the old bounce rate). Typical healthy web properties see engagement rates in the 50–70%+ range, though benchmarks vary by industry.

---

## engaged session

A session that meets at least one of three criteria: (1) lasts longer than 10 seconds, (2) contains a key event, or (3) contains two or more page or screen views. GA4 uses engaged sessions rather than bounces as its primary session-quality signal. The 10-second threshold is fixed and cannot be configured.

---

## enhanced measurement

A collection of automatic event-tracking behaviors that GA4 can enable at the data stream level without any code changes. Includes: scroll tracking (90% depth), outbound link clicks, site search (based on query parameter), video engagement (YouTube embeds), file downloads. Each measurement can be toggled individually in stream settings. Enhanced measurement fires events that then appear alongside manually coded events in reports.

---

## event

The fundamental unit of data in GA4. Every interaction — page view, button click, purchase, app open — is represented as an event. An event has a name (e.g., `purchase`) and up to 25 parameters that carry contextual data (e.g., `currency`, `value`, `transaction_id`). GA4's event-based model replaced Universal Analytics's hit-based model, making all interaction types structurally equivalent.

---

## event parameter

A key-value pair attached to an event that provides context about it. Example: for a `purchase` event, parameters might include `transaction_id`, `value`, `currency`, `items`. Each event can carry up to 25 parameters. Parameter names and values have character limits (check current docs). Parameters are not visible in GA4 reports unless registered as custom dimensions or metrics, except for a set of reserved parameters GA4 processes automatically.

---

## event scope

A dimension or metric that is attached to a single event occurrence. Event-scoped custom dimensions capture a parameter value from one specific event hit — e.g., a `button_text` parameter on a `click` event. Contrast with user scope (attached to the user across all future events) and session scope (attached to all events in a session). Event scope is the most granular and most commonly used.

---

## event taxonomy

The structured naming convention and organizational system a team adopts for its GA4 events and parameters. A good taxonomy is consistent (snake_case names, predictable prefixes), scalable, and documented in a tracking plan. Example conventions: verb_noun event names (`add_to_cart`, `start_checkout`), shared parameter names across event types (`item_id`, `page_section`). Taxonomy decisions made early are expensive to reverse because GA4 stores event names exactly as fired.

---

## event-based data model

GA4's core data architecture, in which every measurement — page view, session start, purchase, custom interaction — is stored as a discrete event record. Unlike the hit-based model of Universal Analytics (which had separate hit types for pageviews, events, transactions, social), every interaction in GA4 is structurally identical: an event name plus parameters. This uniformity enables flexible querying, custom funnels across any event types, and a single schema in BigQuery export.

---

## events_intraday table

A BigQuery table (named `events_intraday_YYYYMMDD`) created when streaming export is enabled on a GA4 BigQuery link. It receives events in near-real time throughout the day and is deleted or superseded when the corresponding daily `events_YYYYMMDD` table is finalized after midnight. Intraday tables are useful for real-time dashboards but have known gaps: attribution fields like `first_user_source` are absent or null, because traffic source attribution is finalized only when the daily table is written.

---

## Explorations (Explore)

GA4's advanced analysis workspace, accessed via the "Explore" navigation item. Explorations let you build custom analyses — free-form pivot tables, funnel analyses, path analyses, segment overlaps, cohort tables, user lifetime reports — using drag-and-drop dimensions and metrics. Explorations are private by default (visible only to you or property-level sharing) and are subject to data sampling on large date ranges or complex queries. They do not affect standard reports.

---

## first_visit

An automatically collected event that fires the first time a user visits your website (or opens your app) ever. Used to identify new users and is commonly marked as a key event in acquisition analysis. Fires once per `client_id` lifetime; clearing cookies will cause it to fire again on the next visit.

---

## funnel exploration

An Exploration type that visualizes a multi-step conversion path, showing how many users complete each step and where they drop off. Unlike Universal Analytics Goals funnels, GA4 funnel explorations are closed-ended (users must enter at step 1) or open-ended (users can enter at any step), support event-based steps rather than pageview-only steps, and can be broken down by segments. Funnel data in Explorations may be sampled.

---

## Google Signals

A GA4 feature that, when enabled, allows Google to associate sessions with signed-in Google users who have opted into Ads Personalization, enabling cross-device reporting (users seen on mobile and desktop are recognized as the same person). As of early 2024, Google removed Google Signals from the GA4 reporting identity hierarchy — Signals no longer influence user deduplication in standard reports or Explorations. Enabling Signals with Blended or Observed reporting identity also triggers data thresholding in reports that contain small user counts, to protect user privacy.

---

## Google tag

The unified tag (also called `gtag.js`) that replaced the previous property-specific snippet format. A single Google tag (`<script src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXX">`) can route data to GA4, Google Ads, and other Google products simultaneously. It is the client-side JavaScript library that exposes the `gtag()` function. Not to be confused with Google Tag Manager — the Google tag can be deployed directly without GTM.

---

## Google Tag Manager (GTM)

A tag management system that lets you deploy and configure tracking tags (GA4, Google Ads, pixels, etc.) on your site or app without modifying source code for every change. GTM uses a container snippet on your pages; all tag logic lives inside the GTM interface. GTM consists of tags (what fires), triggers (when it fires), and variables (what data to use). Changes are published as versioned container snapshots, enabling rollback.

---

## gtag.js

The JavaScript measurement library that implements the `gtag()` function for sending data to GA4 (and other Google products) directly from web pages. Loaded via a `<script>` tag pointing to `googletagmanager.com/gtag/js`. Core usage: `gtag('event', 'event_name', { param1: 'value1' })`. Can be deployed standalone or inside a GTM custom HTML tag. GTM's GA4 Event tag uses gtag.js under the hood.

---

## hit-based model

The Universal Analytics (UA) data model in which interactions were classified into distinct hit types: pageview, event, transaction/ecommerce, social, exception, timing. Each hit type had its own fields and processing rules. GA4 replaced this with the unified event-based model, making the hit-type distinction obsolete. Understanding the hit-based model matters when migrating legacy UA implementations or interpreting historical UA data.

---

## item scope

The scope for dimensions and metrics that describe individual line-item products in an ecommerce event. Item-scoped dimensions (e.g., `item_name`, `item_brand`, `item_category`) are passed inside the `items` array parameter on events like `view_item`, `add_to_cart`, and `purchase`. GA4 flattens and aggregates item-scoped data for product-level reporting. In BigQuery, items appear as a nested repeated field inside each event row.

---

## key event

A GA4 event that you have marked as important for your business goals in Admin > Events. Key events are GA4's replacement for what UA called "Goals." Once an event is marked as a key event, it appears in key event metrics throughout standard reports and Explorations, and can be imported into Google Ads as a conversion. Key events are counted using a configurable **counting method** (once per session or once per event). The rename from "conversions" to "key events" within GA4 itself was completed in 2023–2024.

---

## lookback window

The time period during which a prior touchpoint is eligible to receive credit for a key event. GA4 defaults: **30 days** for acquisition key events (`first_visit`, `first_open`) and **90 days** for all other key events. Configurable in Admin > Attribution Settings. A longer lookback window credits more touchpoints; a shorter window focuses credit on recent interactions.

---

## Measurement Protocol

An HTTP API that lets you send events directly to GA4's collection servers from any internet-connected device — servers, IoT devices, CRMs, call centers — without a browser or app SDK. You send an HTTP POST to `https://www.google-analytics.com/mp/collect` with a JSON body containing your events plus a `client_id` or `user_id` and an API secret. Measurement Protocol events appear in GA4 reports exactly like client-side events but cannot be validated by Tag Assistant. Commonly used for server-side event augmentation (e.g., recording offline conversions, enriching server-confirmed purchases).

---

## nested and repeated fields

The BigQuery data structure used in GA4 export tables. `event_params`, `user_properties`, `items`, and several other columns are not flat strings — they are `REPEATED RECORD` types, meaning each row can contain an array of sub-records. For example, `event_params` is an array where each element has a `key` (string) and a `value` (a record with four typed sub-fields: `string_value`, `int_value`, `float_value`, `double_value`). You cannot reference these with dot notation alone; you must `UNNEST` them first.

---

## page_view

An automatically collected event that fires when a user loads a page. In GA4, `page_view` is just another event — it carries parameters like `page_location` (full URL), `page_referrer`, and `page_title`. Enhanced measurement can also fire `page_view` on history state changes for SPAs. Because it is a standard event, it can be used as a funnel step, a segment filter, or the basis of a custom dimension like any other event.

---

## property

The top-level organizational unit in GA4 that receives and processes data from one or more data streams. A property has a unique numeric Property ID and belongs to a GA4 Account. All configuration (custom dimensions, key events, attribution settings, BigQuery links, user permissions) lives at the property level. Standard GA4 properties are free; GA4 360 properties (for enterprise) have higher processing limits and SLAs — check current Google documentation for the full comparison.

---

## recommended events

A set of event names and parameter schemas that Google has pre-defined for common use cases (ecommerce, gaming, travel, etc.). Examples: `purchase`, `add_to_cart`, `sign_up`, `login`, `level_up`. Using recommended event names ensures GA4 can auto-populate specialized reports (e.g., the Monetization > Ecommerce purchases report) without additional configuration. You can add custom parameters beyond the recommended schema, but you must not fire a recommended event name with semantics different from its definition.

---

## reporting identity

The setting that determines how GA4 deduplicates users across sessions and devices when computing user counts in reports. As of 2025 there are three options: **Blended** (uses User ID → Device ID → modeling, in priority order), **Observed** (uses User ID → Device ID, no modeling), and **Device-based** (Device ID only, ignoring User ID). Google Signals was removed from the reporting identity hierarchy in early 2024. Blended and Observed can trigger data thresholding in reports when Google Signals is also enabled.

---

## scope (dimension/metric)

The level of the data hierarchy to which a dimension or metric is attached. GA4 supports four scopes: **event** (one value per event hit), **session** (one value per session, applied to all events in that session), **user** (one value per user, applied to all future events), and **item** (one value per product line item in ecommerce events). Mismatching scope — e.g., trying to use a user-scoped dimension in an event-level report — can produce unexpected aggregation results.

---

## segment

A filter applied to an Exploration to isolate a subset of users, sessions, or events. User segments persist across sessions (e.g., "users who ever purchased"), session segments apply within a session window (e.g., "sessions that included a search"), and event segments filter individual events (e.g., "add_to_cart events with value > 50"). Segments can be combined and compared side-by-side in an Exploration. GA4 segments in Explorations differ from Universal Analytics segments — they cannot be applied to standard reports.

---

## server-side tagging

A deployment architecture in which a server you control (typically running a GTM Server container or custom code) sits between the user's browser and Google's collection servers. The browser sends events to your server endpoint; your server validates, enriches, and forwards data to GA4 (via Measurement Protocol) and other vendors. Benefits: reduced client-side JavaScript load, ability to enrich events with server-side data, improved ad blocker resilience, better first-party cookie lifetimes, and greater control over what data leaves your infrastructure.

---

## session

A group of events from a single user within a continuous time window. GA4 defines a session as starting with a `session_start` event and ending after a configurable period of inactivity (default 30 minutes). A session has a unique `session_id` (a Unix timestamp integer). Unlike UA, GA4 sessions do not reset at midnight or when a user arrives via a new campaign source. Session counting in GA4 can differ meaningfully from UA session counts because of this.

---

## session scope

A dimension or metric value that applies to all events within a single session. Session-scoped dimensions are set at the time of `session_start` and stamped on every subsequent event in that session. Example: `session_source` captures the traffic source that initiated the session. You cannot create session-scoped custom dimensions in GA4's current implementation — session scope is reserved for built-in dimensions.

---

## session_start

An automatically collected event that fires at the beginning of each new session. It carries the `session_id` and `session_number` parameters. GA4 uses `session_start` to anchor session-level attribution (source, medium, campaign for that session). Sessions are defined by a 30-minute inactivity timeout by default.

---

## session timeout

The duration of user inactivity after which a session is considered ended and a new `session_start` is triggered if the user returns. The default is 30 minutes. Configurable per data stream in GA4 Admin (range: 5 minutes to 7 hours 55 minutes). Businesses with long engagement patterns (e.g., users reading long-form content, watching videos) should consider extending the timeout to avoid artificially inflating session counts and splitting conversion paths.

---

## source/medium

A pair of dimensions that describe where a session's traffic originated. **Source** is the origin (e.g., `google`, `newsletter`, `facebook.com`); **medium** is the marketing channel type (e.g., `cpc`, `email`, `referral`, `organic`). Together they form `source / medium` (e.g., `google / cpc`). GA4 captures these from UTM parameters (`utm_source`, `utm_medium`) on URLs, or infers them from referrer headers for organic and referral traffic.

---

## streaming export

An optional BigQuery export mode (enabled in addition to daily export) that writes events to `events_intraday_YYYYMMDD` tables throughout the day as events are processed. Provides near-real-time data in BigQuery (latency is typically a few minutes to an hour). The intraday table is replaced by the finalized daily table after midnight. Note: some fields (first-user attribution, for example) are absent from intraday tables and only populated in the final daily table.

---

## Tag Assistant

Google's browser extension and web tool for inspecting and validating tag implementations. Tag Assistant (companion) shows which Google tags are firing on a page, the GTM container's tag/trigger activity, and whether GA4 events are being sent correctly. Connecting Tag Assistant to a live site opens a recorded session you can step through event-by-event. It does not validate Measurement Protocol hits sent server-side.

---

## tag (GTM)

A piece of code or a pre-built template inside Google Tag Manager that executes when a trigger fires. Tags can be first-party (GA4 Event, GA4 Configuration, Google Ads Conversion Tracking) or third-party (Meta Pixel, LinkedIn Insight, custom HTML). In GTM's terminology, the tag is the "what" — what code runs and where data is sent. A single trigger can fire multiple tags; a single tag can be governed by multiple triggers.

---

## tracking plan

A living document (often a spreadsheet or Notion/Confluence page) that specifies every event, parameter, and user property your team intends to collect, along with their names, data types, allowed values, firing conditions, and owning team. The tracking plan is the contract between product/engineering (who instrument events) and analytics/data (who consume them). It is the foundation of a consistent event taxonomy and prevents naming drift across teams.

---

## trigger (GTM)

A condition inside Google Tag Manager that determines when a tag fires. Triggers evaluate against page data, dataLayer pushes, user interactions (clicks, form submissions, scroll depth), or timer events. Example: "Fire the GA4 Event tag when a Custom Event named `add_to_cart` is pushed to the dataLayer." Triggers are the "when" in GTM's tag-trigger-variable model.

---

## Universal Analytics (UA)

The predecessor to GA4, also known as GA3. UA used a hit-based data model with separate hit types (pageviews, events, transactions), a session-centric reporting paradigm, and JavaScript libraries `analytics.js` and `gtag.js`. Google sunset Universal Analytics standard properties on July 1, 2023 (360 properties followed in 2024), after which UA stopped processing new hits. Historical UA data remained accessible for a period post-sunset but has since been removed. All new implementations use GA4.

---

## UNNEST

A BigQuery SQL function required to work with nested and repeated fields in GA4 export tables. Because `event_params`, `user_properties`, and `items` are `REPEATED RECORD` types, you cannot reference their contents with simple dot notation. You must UNNEST them in the `FROM` or `LEFT JOIN` clause to flatten the array into rows. Example: `LEFT JOIN UNNEST(event_params) AS ep WHERE ep.key = 'page_location'`. Forgetting to UNNEST is the most common SQL error in GA4 BigQuery analysis.

---

## user_id

A persistent, first-party identifier you assign to signed-in users from your own system (e.g., a hashed database user ID). Set via `gtag('set', 'user_id', 'abc123')` or the GTM GA4 Configuration tag. When present, GA4 uses `user_id` as the highest-priority identity signal in Blended and Observed reporting identity, enabling cross-device stitching without relying on cookies. `user_id` values must not be PII (names, emails) — use an opaque internal ID.

---

## user property

A persistent attribute you attach to a user that describes characteristics relevant across sessions — e.g., `plan_type: "premium"`, `account_region: "EMEA"`. Set via `gtag('set', 'user_properties', {...})`. User properties are stored against the `client_id` (or `user_id`) and are stamped on all future events from that user. GA4 allows up to 25 user properties per property (verify in current docs). To appear in reports, user properties must be registered as user-scoped custom dimensions.

---

## user scope

A dimension or metric value that is attached to the user and propagates to all future events they send. User-scoped custom dimensions are populated from user properties set via `gtag` or the SDK. Once set, a user-scoped value persists until explicitly overwritten. Because user-scoped data is applied prospectively (not retroactively), the dimension will be null for events fired before it was first set.

---

## variable (GTM)

A named placeholder in Google Tag Manager that holds a dynamic value at tag-fire time. Variables are the "what data" in GTM's model. Built-in variables include Page URL, Click Element, and Form ID. User-defined variables can read from: the dataLayer (Data Layer Variable), JavaScript on the page (JavaScript Variable), cookies (1st-Party Cookie), DOM elements, and more. Tags and triggers reference variables using double-brace syntax: `{{Variable Name}}`.
