# Google Analytics 4 (GA4) — The Complete Mini-Course

GA4 is Google's current analytics platform — a ground-up rebuild released in 2020 and made mandatory when Universal Analytics (UA) was sunset on July 1, 2023. The single idea underneath everything GA4 does: **every interaction is an event.** Not a pageview, not a hit-type, not a transaction — an event, which is just a name plus a flat bag of key-value parameters. That one architectural choice cascades into how sessions work, how conversions are counted, how consent is enforced, and how the raw data eventually lands in a warehouse.

By the end of this lesson you will be able to: install and validate GA4 tracking, understand exactly what GA4 measures and why the old Universal Analytics mental model actively misleads you, design and fire your own events through either direct code or Google Tag Manager, prove your implementation is correct before you trust it, reason correctly about scope so your reports don't lie to you, promote events into business-critical key events with the right counting and attribution settings, implement privacy-compliant consent tracking, use GA4's advanced exploration and server-side collection tools, and query the raw BigQuery export to build and govern an event taxonomy that an entire organization can trust.

**How to use this lesson:** The ten levels build on each other — each one assumes the mental models from the levels before it. Read straight through the first time. Afterward, use it as a reference: jump to whichever level's concept you need to refresh, and use the glossary at the end as a fast lookup for any term you've forgotten.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why GA4 exists and that every interaction — including `page_view` — is just an event; install the tag and read Realtime |
| 2 | Beginner | Contrast UA's hit-based/session-centric model with GA4's flat event model; translate old concepts (bounce rate, goals) into new ones |
| 3 | Novice | Know the anatomy of an event (name + parameters), the four event categories, and naming hygiene |
| 4 | Novice | Contrast gtag.js direct implementation with Google Tag Manager's dataLayer-driven indirection model |
| 5 | Intermediate | Validate every event in DebugView before trusting it in any report |
| 6 | Intermediate | Reason correctly about the four data scopes (event/user/session/item) and register custom dimensions |
| 7 | Advanced | Promote events to key events, choose counting methods, and understand attribution and lookback windows |
| 8 | Advanced | Implement Consent Mode v2, understand basic vs. advanced consent, and know what data is and isn't collected under denial |
| 9 | Expert | Use Explorations for ad-hoc analysis, understand sampling/cardinality distortion, and send events server-side via Measurement Protocol |
| 10 | Master | Query the unsampled BigQuery export and design a governed event taxonomy (tracking plan) for the whole organization |

---

## Level 1 — Beginner: What GA4 Actually Measures — The Page View Is an Event

**Capability:** Explain why GA4 exists (a ground-up rebuild for a cross-platform, cookieless world, replacing sunset UA), describe the install moment, and understand that GA4 has exactly one hit type — the event.

**Concept cluster:** why GA4 exists; the install moment; the single "hit type" is an event; automatically-collected events (`page_view`, `session_start`, `first_visit`, `user_engagement`); the Realtime report; what a property and data stream are; the gap between "tag fires" and "data is correct."

### Teaching

Before GA4, analytics platforms treated a page load like an old mechanical door-counter — one type of "hit," incremented on arrival. GA4 replaces every distinct hit type (pageview, event, transaction, social, screenview) with a single primitive: the **event**. An event is a JSON-shaped record with an `event_name` string and a flat bag of `parameters` (key-value pairs). That's the entire data model. A page load is not a special object — it's an event named `page_view` that happens to carry `page_location`, `page_title`, and `page_referrer` as parameters. A purchase is an event named `purchase` carrying `transaction_id`, `value`, and `currency`. There is no other kind of thing in GA4's world.

**The three-layer architecture:** the **Google tag** (gtag.js) is JavaScript running in the browser that packages and sends events; the **data stream** is the specific channel (web, iOS, Android) with a unique **Measurement ID** (`G-XXXXXXXXXX` for web) that routes data to the right destination; the **property** is the top-level container that receives, stores, and reports on everything arriving through its streams. One property can have multiple streams — e.g., web + iOS + Android — letting GA4 stitch a cross-platform picture of one product.

The moment you install the tag, GA4 fires a handful of **automatically-collected events** with zero configuration, and you cannot disable the core set: `first_visit` (fires once per user, tied to the browser cookie — clearing cookies resets it), `session_start` (fires at the start of each session), `page_view` (fires on page load or, for single-page apps, on history-state changes), and `user_engagement` (fires after the page has been in the foreground for a continuous stretch — roughly 10 seconds by GA4's default threshold). A returning user generates many `session_start` events but only one `first_visit` — that distinction matters the first time you're confused about why a "new user" count looks different from a "session" count.

Layered on top, **Enhanced Measurement** is a data-stream-level toggle (on by default) that adds JavaScript observers firing additional events without any code: `scroll` (at 90% depth — fixed, not configurable to other thresholds), `click` (outbound links only — links leaving your domain), `view_search_results` (site search, detected via a query-string parameter), `video_start`/`video_progress`/`video_complete` (for embedded YouTube players), and `file_download`. These are heuristic — they can misfire or miss entirely on SPAs, unusual form implementations, or non-standard search URL patterns. You'll learn to validate them properly in Level 5.

**Realtime vs. standard reports** is the first genuinely important distinction to internalize. The **Realtime report** shows events within roughly the last 30 minutes, appearing within seconds — this is your proof-of-life tool while testing. **Standard reports** are built from a processing pipeline that introduces a delay, typically in the 24–48 hour range (verify current guarantees, as they vary by property and traffic). Seeing your event in Realtime does NOT mean it will appear in standard reports yet — this gap trips up nearly everyone the first week.

The most important idea to plant early, though, is this: **a tag that fires is not the same as data that is correct.** You can have a tag firing every second and still end up with garbage data because event names don't match intent, parameters are missing, the tag fires on the wrong pages, or the Measurement ID routes to the wrong property. The rest of this ladder is largely about closing that gap between "it fired" and "it's trustworthy."

**Prove it:** Install the gtag.js snippet on a test page, open the Realtime report, click around, and screenshot your own `page_view` and `session_start` events appearing live — proving the round trip from browser to GA4.

---

## Level 2 — Beginner: From Sessions to Events — Unlearning Universal Analytics

**Capability:** Contrast UA's hit-based, session-centric model with GA4's flat event model, and know precisely what has no direct equivalent.

**Concept cluster:** UA's hit-based/session-centric model (pageviews, events with category/action/label, screenviews) vs. GA4's event-based model; engagement-based/engaged sessions; the death of category/action/label and what replaces it; why GA4 reports look unfamiliar.

### Teaching

Universal Analytics organized the world around **hit types** — pageview hits, event hits (each requiring an `eventCategory` and `eventAction`, with optional `eventLabel`/`value`), transaction hits, screenview hits, social hits, timing hits, exception hits. Each type had its own schema. UA then grouped hits into **sessions** using a strict clock: a session started on the first hit and ended after 30 minutes of inactivity, at midnight, or on a new campaign arrival — all three could force a session reset. Because sessions were the primary unit, most of UA's signature metrics (bounce rate, pages/session, avg. session duration) were session-scoped.

GA4 has one hit type: the event. Every one of UA's distinct hit types collapses into "an event with a name and parameters." The schema for GA4's entire dataset is effectively `(event_name, parameter_key, parameter_value, user, device, timestamp)` — nothing more. This is why the BigQuery export (Level 10) is a single unified `events_*` table rather than separate tables per hit type.

Sessions still exist in GA4, but they are **derived, not primary** — a consequence of the automatic `session_start` event rather than a first-class container. GA4 assigns a `ga_session_id` and `ga_session_number` that travel as event-scoped parameters on every subsequent event in the session, effectively letting you "group by session" even though there's no session object in the schema. Three behavioral differences from UA matter: **no midnight reset** (a session spanning midnight stays one session), **no campaign-change reset** (arriving via a new UTM link mid-session does not force a new session the way it did in UA — actually, GA4 *does* start a new session on a new campaign, which is a nuance worth knowing but differs subtly from UA's harsher reset rules), and the **timeout remains 30 minutes by default** but is configurable up to nearly 8 hours.

**Bounce rate is dead; engagement rate replaces it — and they are not comparable.** UA's bounce rate was: sessions with exactly one hit, divided by all sessions. A 12-minute single-page article read counted as a bounce. GA4 instead defines an **engaged session** as one that meets *at least one* of three criteria: lasted longer than 10 seconds, contained a key event, or had two or more page/screen views. **Engagement rate** = engaged sessions ÷ total sessions, and GA4's "bounce rate" is simply its mathematical inverse — a different metric that happens to share a name with UA's. Never draw a trend line across the UA→GA4 migration date treating these as the same series; the discontinuity is a definitional change, not a real shift in user behavior.

**Goals became Key Events.** UA Goals were admin-configured templates: destination-URL match, session-duration threshold, pages-per-session threshold, or event match. GA4 eliminated the template system — *any* event can be flagged as a key event with a toggle (renamed from "conversions" to "key events" in March 2024; more in Level 7). There is no direct equivalent for duration-based or pages-per-session goals; you must build a custom event that detects the equivalent condition yourself.

**The one thing genuinely gone with no replacement:** the `eventCategory`/`eventAction`/`eventLabel` three-level taxonomy. GA4 has no such fields — only a flat event name plus arbitrary parameters. Teams that try to recreate the old hierarchy by cramming `category` and `action` into parameter names are cargo-culting a structure the platform doesn't enforce or expect; the correct move is to name the event specifically (`header_nav_click` rather than `click` + `category=navigation`) and use parameters for genuine context.

**Prove it:** Write a one-page translation table mapping five UA concepts (pageview, event category/action/label, session, bounce rate, goal) to their GA4 equivalents, with a sentence on what genuinely has no direct equivalent.

---

## Level 3 — Novice: Events and Parameters — The Atomic Unit

**Capability:** Describe the anatomy of a GA4 event and correctly classify any event into one of the four categories.

**Concept cluster:** anatomy of a GA4 event (name + parameters); the four event categories (automatically collected, enhanced measurement, recommended, custom); enhanced measurement toggles; recommended-event naming conventions and why they matter; automatically-collected parameters; event naming hygiene (snake_case, reserved names, case-sensitivity).

### Teaching

Strip away every reporting wizard in GA4 and you're always looking at rows shaped like `event_name | parameter_key | parameter_value`. That's it — the entire richness of GA4 lives in how you name events and what you put in the parameter bag. Under the hood, when a browser sends an event, it's an HTTP POST/GET to a collection endpoint with fields like `en=page_view` (event name) and `ep.page_location=...` (event parameters, `ep.` prefix for strings, `epn.` for numerics) — you never write this raw payload, but knowing it exists demystifies everything downstream.

**The four event categories**, and knowing which is which prevents two classes of mistakes — reimplementing something free, or expecting data you never collected:

1. **Automatically collected** — fire with zero configuration and can't be disabled: `page_view`, `session_start`, `first_visit`, `user_engagement`. Every event also gets a set of automatically-collected *parameters* attached for free: `page_location`, `page_title`, `page_referrer`, `language`, `screen_resolution`, `ga_session_id`, `ga_session_number`.
2. **Enhanced measurement** — a per-data-stream toggle producing `scroll` (90% depth), `click` (outbound only), `view_search_results`, `video_start`/`progress`/`complete`, `file_download`, `form_start`/`form_submit`. Toggleable individually; heuristic and prone to misfiring on SPAs or nonstandard forms — validate before trusting (Level 5).
3. **Recommended events** — names and parameter schemas Google predefines for common interactions (`purchase`, `add_to_cart`, `sign_up`, `generate_lead`, `search`, `share`, `login`). Using the exact prescribed name and schema matters for two concrete reasons: standard reports (like the Ecommerce purchases report) are wired to these names specifically, and Google Ads integrations map recommended event names directly to conversion signals. Naming a purchase `checkout_complete` instead of `purchase` silently breaks both.
4. **Custom events** — anything you invent yourself for product-specific interactions not covered above (`onboarding_step_completed`, `filter_applied`). Maximum flexibility, maximum responsibility — there's no schema enforcement, so a misspelled parameter is silently accepted and your reports are just wrong with no error.

**Naming hygiene, memorized once and never violated:** event names allow letters, numbers, underscores only, must start with a letter, max 40 characters. Names are **case-sensitive** — `Purchase`, `purchase`, and `PURCHASE` are three distinct events that will never aggregate together; there's no dedup layer. The industry convention is strict **snake_case**. Names beginning with reserved prefixes (`ga_`, `firebase_`, `google_`) are rejected or silently dropped. Parameters follow the same character rules, with a hard cap of **25 parameters per event** (auto-collected ones count toward this, leaving roughly 20–22 slots for your own) — anything beyond the limit is silently dropped with no warning.

Crucially: sending a custom parameter does **not** make it appear in reports automatically. You must separately register it as a custom dimension in Admin — this two-step requirement (send, then register) is easy to forget and is the single most common reason a correctly-implemented event still shows nothing useful in the UI. Registration only applies going forward — there's no backfill.

**Prove it:** Enable enhanced measurement on your data stream, then fire one custom event with two custom parameters via `gtag('event', 'your_event_name', { param_one: 'value', param_two: 123 })`, and document for each event you can find whether it was automatic, enhanced, recommended, or custom.

---

## Level 4 — Novice: Wiring the Pipes — gtag.js, GTM, and the dataLayer

**Capability:** Contrast the two ways to send data to GA4, and understand the GTM container/tag/trigger/variable model with the dataLayer as the contract.

**Concept cluster:** direct gtag.js vs. Google Tag Manager; the GTM model (container/tags/triggers/variables); the dataLayer as the code↔GTM contract; the Google tag (config) vs. event tags; why GTM decouples tracking changes from deploys; trade-offs; where consent and load order live.

### Teaching

**Direct gtag.js**: your code calls `gtag('event', 'name', {...})`, which pushes onto `window.dataLayer` internally, and the gtag.js library (loaded async from `googletagmanager.com`) intercepts that push and fires an HTTP request straight to GA4. Fast, minimal — but every tracking change is a code change requiring a PR, review, and deploy.

**GTM**: your code's job shrinks to pushing a *plain object* onto `window.dataLayer` — the dataLayer is the explicit contract between your codebase and GTM. GTM's container script watches the dataLayer; when a push contains an `event` key, GTM evaluates every configured trigger, and any trigger that matches fires its attached tags. The critical architectural payoff: once the dataLayer contract is stable, a marketer or analyst can add a new pixel, rename an event, add a parameter, or reroute data — entirely inside the GTM UI, published in minutes, with zero engineering involvement.

**GTM's four building blocks**, and every screen in the GTM UI is one of these:
- **Container** — the outermost entity (`GTM-XXXXXXX`), holding all tags/triggers/variables for a site.
- **Tags** — actions: what code runs and where data goes. For GA4 specifically there are two distinct tag types: the **Google Tag** (previously "GA4 Configuration tag") which initializes the session and must fire on every page load before anything else works, and the **GA4 Event tag**, which sends a specific named event with parameters on a specific trigger. (Google has been rolling out an opt-in 2026 migration merging the container concept with the Google Tag product itself — check current release notes, but the four-block mental model still holds underneath any UI relabeling.)
- **Triggers** — conditions that fire tags. Built-in types: Page View, Click, Form Submission, Scroll Depth, Timer, History Change, and — the one you'll use constantly for dataLayer-driven tracking — **Custom Event**, which fires when a push contains an `event` key matching a specified string.
- **Variables** — reusable values GTM reads from the dataLayer (Data Layer Variable, the most common type), URL, cookies, or JS globals, referenced with `{{double-brace}}` syntax.

**The dataLayer mechanics matter for correctness.** It's not a key-value store — it's an ordered array of objects that GTM merges into an internal state model in arrival order. When a push includes an `event` key, GTM evaluates triggers *at that moment*, reading whatever's currently merged. This means **atomic pushes** (data and event key in one object) are the safe pattern; splitting a push into separate calls creates a fragile ordering dependency where the trigger can fire before the data arrives, leaving your variables null.

**Why GTM decouples tracking from deploys** is the whole business case: without it, every new tracking need is an engineering ticket with days-to-weeks lead time; with it, an analyst can add a tag, change a parameter, or add a third-party pixel in minutes. The trade-off is real too — GTM opens a deployment surface engineering doesn't control, so a marketer can accidentally fire a tag on every page or ship a privacy-violating tag. This is why publish permissions, version history, and a stable dataLayer treated as a public API matter.

**Load order is where consent lives** (fully covered in Level 8): the correct sequence is (1) initialize `window.dataLayer = window.dataLayer || []`, (2) push consent defaults, (3) *then* load the GTM snippet — because GTM replays the queued dataLayer on init, nothing from steps 1–2 is lost, but getting the order wrong means tags can fire in an unknown consent state on first load, which is a compliance problem, not just a bug.

**Prove it:** Re-implement the same custom event from Level 3 through GTM instead of raw gtag — push to the dataLayer in code, build the GTM trigger and GA4 event tag that reads it, and confirm parity between both approaches in the Realtime report.

---

## Level 5 — Intermediate: Trust Nothing Until DebugView Says So

**Capability:** Verify every implementation via DebugView before it enters any report anyone acts on; diagnose common failure modes.

**Concept cluster:** DebugView and entering debug mode (`debug_mode` parameter, GA Debugger extension, GTM Preview); reading the event stream with per-event inspection; the collect payload; latency differences (near-real-time vs. 24–48hr processing); common failure modes.

### Teaching

Standard GA4 reports process with a delay — events fired now may not appear for 24–48 hours. **DebugView is the exception**: a near-real-time stream (seconds) of events from devices explicitly flagged as debug devices, with per-event, full-parameter inspection. The two paths — near-real-time (feeding DebugView and Realtime) and the processing pipeline (feeding standard reports) — are kept structurally separate, which is exactly why debug events never pollute production data: they're excluded from standard reports by design once flagged.

**Three ways to enter debug mode**, each with distinct tradeoffs: (1) the **Google Analytics Debugger** Chrome extension, which injects `debug_mode: true` into every hit from the active tab — lowest friction, but activates per-tab, so a new tab needs re-activation; (2) **GTM Preview mode**, which opens a Tag Assistant companion pane showing which tags fired on which triggers *and* automatically routes events to DebugView — giving you two debugging views simultaneously (did the tag fire? did GA4 get the right data?); (3) appending `?debug_mode=true` to a URL, useful when you can't install an extension (mobile, shared environments) or want to share a debug link. Never hardcode `debug_mode: true` in a production `gtag('config', ...)` call — that would suppress all production events from standard reports.

**Reading DebugView**: a timeline (dots per event, rightmost = most recent ~60 seconds) and an event stream you can click to expand full parameter payloads — this is where you confirm `item_id` arrived as `"SKU-42"` and not `undefined`. For the deepest verification, inspect the raw network request in DevTools (filter `collect`): look for `en=` (event name), `ep.`/`epn.` prefixes (string/numeric parameters), `tid=` (measurement ID — confirms which property the hit targets), and `_dbg=1` (confirms debug mode was actually active on that request).

**Common failure signatures worth memorizing so recognition becomes reflexive:**
- Debug mode active, but events go to the wrong property — check `tid` in the Network tab against the property you have DebugView open on.
- Events verified in DebugView but never appear in standard reports — either an **internal traffic filter** (Admin → Data Settings → Data Filters) is actively excluding debug-mode traffic (usually correct behavior, but confusing if you forget it exists), or you're relying only on your own debug session rather than a real non-debug user hit.
- Network shows a 200 but DebugView shows nothing — check for `_dbg=1` in the payload (maybe debug mode wasn't actually active), check the device selector isn't filtered to a different device, or simply wait — there's a small lag even on the near-real-time path.
- Parameter shows `(not set)` — the JS variable evaluated to `undefined`/`null` at fire time (common with DOM values pulled before render), or a GTM variable lookup failed because the Data Layer Variable name doesn't match what was actually pushed.
- Event name correct in DebugView but never shows in standard reports even after 48+ hours — GA4 has a cap on distinct event names displayed in standard reports; the event is still queryable in Explorations/BigQuery even if it's not in the canned UI list.

**Prove it:** Put a real event into a deliberately broken state (wrong parameter name or missing value), reproduce the failure in DebugView, then fix it and capture before/after screenshots of the event payload.

---

## Level 6 — Intermediate: Scope Is Everything — Event, User, Session, and Item

**Capability:** Reason correctly about the four scopes and register custom dimensions/metrics so parameters become reportable without corrupting aggregation.

**Concept cluster:** the four scopes (event, user, session, item); `client_id` and `user_id`; how sessions are defined; custom dimensions/metrics registered at a given scope; user properties vs. event parameters; scope mismatch and cardinality; why registration is mandatory.

### Teaching

Every piece of data GA4 collects lives at exactly one **scope** — the level at which it's "true." Mixing scopes in one report produces numbers that are technically computed but analytically meaningless, and this is the single most consequential literacy gap for anyone building reports.

**Event scope** — true for one event occurrence only, the most granular and most common. Built-ins like `page_location` and `session_id` travel with the event and disappear when it's processed.

**User scope** — true about the person (as GA4 can tell) across all their events, set via `gtag('set', 'user_properties', {...})`. User properties are **sticky**: set once, they persist until explicitly overwritten — if a user upgrades and you never re-send the property, GA4 keeps attributing new events to the stale value.

**Session scope — the one that trips people up.** GA4 does **not support custom session-scoped dimensions.** There's no mechanism to register a value that attaches once per session and flows to every event in it — this is a deliberate architectural decision, not an oversight. If you want session-level context (like an A/B test variant), you must send it as an event-scoped parameter on *every* event in the session, typically by reading it into every dataLayer push. Built-in session data (`session_source`, `session_medium`) is computed by GA4 internally, not something you can attach custom values to.

**Item scope** — for e-commerce line items inside the `items` array on events like `view_item`/`add_to_cart`/`purchase` (`item_id`, `item_name`, `price`, etc.). Item-scoped dimensions only have meaning on events that actually carry an `items` array — combining them with non-ecommerce events produces a sea of `(not set)`.

**Identity: client_id vs. user_id.** `client_id` is a randomly-generated ID GA4 writes into the `_ga` first-party cookie, unique per browser/device — the same human on laptop and phone is two different users unless stitched. `user_id` is an identifier *you* supply (your own authenticated user ID, never PII) via `gtag('config', ..., {user_id: '...'})` — when present, GA4 attempts cross-device stitching. Note the distinction from **user properties**, which are arbitrary key-values attached to the user, separate from the `user_id` identity signal itself.

**Session definition**: begins with the automatic `session_start` event; ends after a configurable inactivity timeout (default 30 minutes, adjustable up to nearly 8 hours) or on arrival via a new campaign. Every event in a session automatically carries `session_id` and `session_number` as event-scoped parameters — event-scoped, not session-scoped, but because they're stamped on every event, you can effectively group-by-session in reports.

**Registration is mandatory and has no backfill.** Sending a parameter is step one; GA4 collects it into the raw stream but the reporting UI won't surface it as a dimension until you register it in Admin → Custom Definitions, choosing the correct scope (event/user/item — matching exactly what you sent) and the exact parameter name (case-sensitive). Data before the registration date is invisible in standard reports permanently — there's no retroactive fill, though it's still queryable in BigQuery. Registration limits exist per scope (roughly 50 event-scoped / 25 user-scoped / 10 item-scoped on standard properties — check current docs, GA4 360 raises these).

**The scope-mismatch problem in concrete terms:** every GA4 report is fundamentally a flat table, and combining a user-scoped dimension with an event-scoped metric forces GA4 to make aggregation choices across levels. You'll see `(not set)` rows where GA4 couldn't assign a user-scoped value to an event (property set after the event, or never sent for that user), and you can get inflated or misleading totals when a user property changes mid-lifecycle (e.g., a user upgrades from free to paid — but which purchases "belong" to which tier depends on exactly when the property was set relative to the event). The practical rule: report event-scoped metrics with event-scoped dimensions, user-scoped metrics with user-scoped dimensions; when you must combine them, treat the result with real skepticism and understand what the join actually means. Never register high-cardinality identifiers (client_id, raw URLs) as custom dimensions — they blow past cardinality thresholds and bucket into `(other)`, burning a registration slot for garbage.

**Prove it:** Register one event-scoped custom dimension and one user-scoped user property, then build a report combining a user-scoped and event-scoped field — and write a short explanation of why the numbers look the way they do.

---

## Level 7 — Advanced: Key Events (Conversions) and Where Credit Goes

**Capability:** Promote events to key events with a deliberately-chosen counting method, and understand attribution models, lookback windows, and where GA4/Google Ads diverge.

**Concept cluster:** marking a key event (March 2024 rename from "conversion"); counting methods (once per event vs. once per session); key event rate at session/user scope; attribution models and lookback windows; the Google Ads link and divergence; channel groupings and source/medium; why a key event needs a clean underlying event.

### Teaching

In March 2024, Google renamed GA4's "Conversions" to **Key Events**, reserving "conversion" exclusively for the Google Ads side. This wasn't cosmetic — it names a real conceptual split: a key event is an *analytical* designation (flags something as business-important for reporting), while a conversion is an *optimization* signal that instructs the Ads bidding algorithm. You mark any event as a key event via a toggle in Admin → Events; historical data and measurement logic were untouched by the rename.

**Counting method** is the choice that most silently distorts a key-event number, because GA4's report UI never reminds you which one is active. **Once per event** (default) counts every firing — three purchases in one session = three counts; appropriate whenever each occurrence carries independent business value (revenue events almost always belong here). **Once per session** caps at one count regardless of firings in that session — matches old UA goal behavior, appropriate when you only care "did this happen at all this session" (e.g., "did the user visit the help center"). A `purchase` key event set to once-per-session will silently undercount revenue against Stripe/your order system by exactly the fraction of multi-purchase sessions — and nothing in the UI will flag that this is why the numbers don't match.

**Two rate metrics answer different questions** from the same data: **session key event rate** = % of sessions containing at least one instance (session-scoped denominator); **user key event rate** = % of users who ever triggered it (user-scoped denominator). These commonly diverge substantially — a SaaS trial signup might show 8% user rate but 3% session rate because most converting users needed multiple sessions to get there. Neither is wrong; using one when you meant the other is the actual mistake.

**Attribution** answers "which prior touchpoint deserves credit." GA4 supports **data-driven attribution (DDA)** — the default, an ML model assigning fractional credit based on measured contribution, requiring a minimum conversion volume (roughly 400 conversions per key event per month is the commonly-cited threshold — verify current docs) below which GA4 **silently falls back to last-click without telling you in the interface**. Other models: last-click (Google-paid-only or all-channels), first-click, linear, position-based (40/40/20), and time-decay. The **lookback window** governs how far back GA4 searches for touchpoints — defaults are 30 days for acquisition key events (`first_visit`) and 90 days for everything else, configurable at the property level (not per-event) up to a 90-day maximum. If your sales cycle is longer than your lookback window, early-funnel channels are systematically undercounted — check your Conversion Paths report's time-lag distribution before locking in a window.

**GA4 ↔ Google Ads divergence is expected, not a bug.** After linking, GA4 key events can be imported into Ads as conversions — but the platforms apply independent settings to the same underlying activity: attribution model mismatches (Ads defaults to DDA for Google channels only), lookback/conversion-window mismatches (set independently on each side), counting-method mismatches (Ads has its own "Every" vs. "One" setting that doesn't auto-sync with a GA4 change), and processing lag on import. The practical discipline: be deliberate about *which* key events you import — importing something like `scroll_depth_75` teaches the bidding algorithm to optimize toward an action with zero revenue value. Keep purely analytical key events GA4-only.

**Channel groupings** roll up `source`/`medium` combinations (captured from UTM parameters or inferred from referrers) into human-readable buckets like Organic Search, Paid Search, Email, Direct. "Direct" is not a real channel — it's GA4's catch-all for unknown origin, and a high Direct share in your conversion reports is usually a signal of a UTM-tagging gap (untagged emails, dark social shares) rather than genuine direct-URL traffic.

Underlying all of this: **a key event is only as trustworthy as the event it wraps.** A `form_submit` that fires identically for contact forms, newsletter signups, and demo requests, then gets promoted wholesale as "Form Submit," produces a technically-real but analytically-useless number — and if imported into Ads, teaches the bidding algorithm to optimize equally across outcomes with wildly different business value.

**Prove it:** Promote one event to a key event, choose its counting method deliberately, and write a short rationale connecting the event definition to the business question it answers — plus how it would appear in attribution reports.

---

## Level 8 — Advanced: Consent, Cookies, and the Data You Don't Collect

**Capability:** Implement Consent Mode v2 correctly, understand basic vs. advanced modes, and know exactly what data is (and isn't) collected under each consent state.

**Concept cluster:** cookies and identifiers GA4 uses; Consent Mode v2's four signals; basic vs. advanced consent mode and cookieless pings; conversion/behavioral modeling; IP handling and data-region controls; data retention; the June 15, 2026 `ad_storage` consolidation; how consent surfaces downstream.

### Teaching

GA4 writes `_ga` (the persistent client-ID cookie, default ~2 years) and `_ga_<MEASUREMENT_ID>` (session-scoped), both governed by the `analytics_storage` signal; `_gcl_au` (the Ads conversion-linker cookie) is governed by `ad_storage`. **Consent Mode v2** exposes exactly four boolean signals: `analytics_storage` (gates whether GA4 can write its own cookies and persist identity), `ad_storage` (gates advertising cookies), `ad_user_data` (whether collected data can flow to Google for ads purposes at all — a v2 addition, distinct from local storage), and `ad_personalization` (whether that data can be used to build/target ad audiences). Default consent, if unset, is `"granted"` — the wrong default in the EEA/UK and increasingly elsewhere.

**Basic mode vs. Advanced mode is the single most consequential architectural choice**, and it's not a GA4 Admin checkbox — it's entirely how you wire your tags. **Basic mode**: tags are blocked entirely until consent is granted — simplest to implement, but zero signal from non-consenting users means behavioral/conversion modeling literally has nothing to work with; it never activates. **Advanced mode**: tags load immediately on every visit and, while consent is denied, send a **cookieless ping** — an anonymous, no-identifier signal (event name, coarse page URL, device type, encoded consent state via the `gcd` parameter) with no `_cid`/`_sid`. Once consent is granted, the same tag upgrades to full measurement. These pre-consent pings are what feed Google's ML-based **behavioral modeling** and **conversion modeling**, which estimate what the non-consenting cohort likely did by extrapolating from statistically similar consenting users — activation requires a minimum sustained traffic threshold (check current docs; involves both consenting and non-consenting volume over a rolling window). The practical recommendation for most properties is Advanced mode: identical privacy posture (no cookies without consent) but substantially better measurement recovery.

**Timing is the entire game.** Consent configuration is not a post-hoc filter you apply after data lands — it's a gate that must run *before* any cookie is written and *before* any tag can fire. The correct load order is: initialize `window.dataLayer`, push consent defaults (denied, with a `wait_for_update` pause of a few hundred ms to give a real CMP time to restore a returning visitor's stored choice), *then* load the GTM/gtag snippet. Get this sequence wrong — consent default after the config call fires — and you've already collected data you promised not to.

**The June 15, 2026 consolidation** is a structural change worth knowing precisely: before this date, both the `ad_storage` consent signal *and* the separate Google Signals toggle in GA4 Admin jointly gated whether data flowed to a linked Google Ads account — Signals acted as a backstop even if `ad_storage` was misconfigured. After June 15, 2026, **`ad_storage` is the sole authority**; Google Signals is narrowed to signed-in behavioral reporting *within* GA4 only (cross-device reporting) and no longer gates Ads data flow at all. Practically: there's no longer a safety net if your `ad_storage` implementation has bugs — audit it with full rigor rather than assuming Signals covers you.

**IP handling** in GA4 is non-configurable and architectural, not a setting: full IPs are used momentarily to derive a coarse geographic signal, then discarded — there's no `anonymize_ip` flag because the behavior is always on. **Data retention** (Admin → Data Settings) offers 2 or 14 months for event-level/Exploration data; standard aggregated reports are unaffected by the window regardless. **Data region controls** let you restrict processing to the EEA if your DPA requires it — this changes *where* processing happens, not what's collected.

**Downstream surfacing**: in the BigQuery export, every event row carries a `privacy_info` record (`analytics_storage`, `ads_storage`, `uses_transient_token`) reflecting the consent state at collection time. Critically, **modeled data never appears in the raw BigQuery export** — modeling is applied at UI/report-generation time only. If you count conversions straight from BigQuery, you'll see a lower number than the GA4 UI shows for the denied-consent population, and that gap is expected, not a bug — filter `WHERE privacy_info.analytics_storage = 'Yes'` for observed-only analysis and document the discrepancy rather than chasing it as an error.

**Prove it:** Implement Consent Mode v2 default-denied and update-on-consent calls wired to a consent banner, then verify in DebugView and network requests that all four consent signals flip correctly with the banner choice — and document what data you receive in granted vs. denied states.

---

## Level 9 — Expert: Exploring Data and Sending It Server-Side

**Capability:** Use the Explorations module fluently, understand and detect sampling/cardinality distortion, and architect client + server-side collection without double-counting.

**Concept cluster:** the Explorations module (free-form, funnel, path, segment-overlap); building/comparing segments; sampling and cardinality; Reporting Identity (blended/observed/device-based); the Measurement Protocol for server events; server-side tagging; reconciling client and server sources.

### Teaching

**Explorations** (left nav → Explore) sit above standard reports as GA4's ad-hoc analysis workspace — six types worth knowing: free-form (arbitrary pivot), **funnel** (step-completion sequences, open vs. closed — open lets users enter at any step so a step-3 count can exceed step-1's, which looks like a bug but isn't; closed requires strict order), path (what happens before/after an event), segment overlap (Venn diagrams of user populations), user (single-user event stream), and cohort (retention over time). Segments built here are scoped only to that exploration — distinct from Audiences, which persist and can trigger remarketing.

**Sampling is GA4 lying to you by accident, and knowing when is the core expert skill.** When a query's event volume exceeds the property's per-query processing threshold (roughly 10 million events for standard properties, higher for GA4 360 — check current docs), GA4 samples a subset of sessions and extrapolates. The **data quality icon** (top-right of any exploration) tells you: green = exact, yellow/orange = sampled — click it for the sample fraction. A high fraction (80%+) means the extrapolation is likely close; a low one (10-15%) means treat the number with real suspicion, especially for low-frequency events or narrow date ranges. Fixes: narrow the date range, tighten the segment, or drop to BigQuery (Level 10) for exact counts at scale. **Cardinality** in Explorations behaves slightly differently from standard reports — Explorations tolerate far more distinct values (up to ~2 million rows/day) before bucketing long-tail values, but it's not zero; keep any dimension you plan to use as a funnel breakout reasonably bounded.

**Reporting Identity** (Admin → Property Settings) is a property-level setting controlling cross-device/cross-session de-duplication with three modes: **Blended** (User ID → Google Signals → Device ID → statistical modeling to fill gaps — highest apparent accuracy, but some users are inferred rather than observed), **Observed** (same priority chain minus modeling — only directly observed signals), **Device-based** (client_id only, ignoring User ID entirely — closest to old UA behavior). Switching this setting retroactively changes user counts in every historical Exploration — not because events changed, but because the identity graph did. This is a frequent source of team confusion when analysts expect consistent historical numbers.

**The Measurement Protocol (MP)** is a raw HTTP API for events with no browser origin — server confirmations, webhooks, cron jobs, IoT. POST to `https://www.google-analytics.com/mp/collect?measurement_id=G-XXX&api_secret=YOUR_SECRET` with a JSON body requiring at minimum a `client_id` and an `events` array. A parallel `/debug/mp/collect` endpoint validates a payload (returning a `validationMessages` array) without recording anything — your DebugView-equivalent for server events; always validate there first. **Stitching an MP event into the correct session** requires sending `session_id` (the client-side `ga_session_id` value, persisted server-side at session start) as an event parameter — without it, the event lands as a separate session with `(direct)/(none)` attribution and mostly `(not set)` context. Sending `user_id` at the payload's top level lets Blended/Observed Reporting Identity stitch the server event to the same authenticated user's client-side history, even across devices; Device-based mode ignores `user_id` entirely.

**Preventing double-counting** is the most common MP mistake: GA4's built-in dedup is not reliable across client-side and server-side sources because their fingerprints are generated differently. The discipline is to **own each event type at exactly one layer** — if `purchase` is confirmed server-side by your payment processor, remove the client-side GTM trigger for it entirely rather than running both "just in case." **Server-side tagging** (a GTM Server container or custom code sitting between the browser and Google) lets you validate, enrich, and forward events, reducing client-side JS load and improving resilience against ad blockers and cookie lifetime limits, at the cost of infrastructure you now own. Treat the MP `api_secret` like a database password — there's no domain whitelist or origin check, so anyone holding it can write arbitrary events into your property; never ship it in client-side JS.

**Prove it:** Build a funnel exploration for a multi-step flow, segment it by a custom dimension, then send one event via the Measurement Protocol from a script and confirm it joins the same user's session in DebugView.

---

## Level 10 — Master: The Raw Truth — BigQuery Export and Designing the Event Model

**Capability:** Query the unsampled BigQuery export directly, understand its nested schema, and design/enforce a governed tracking plan as the organizational contract for the whole event taxonomy.

**Concept cluster:** BigQuery export as unsampled source of truth; daily vs. streaming export and `events_YYYYMMDD`/`events_intraday_YYYYMMDD`; the nested/repeated schema (`event_params`, `user_properties`, `items`) and `UNNEST`; export limits; fields absent from intraday tables; designing a governed event taxonomy; auditing implementation via SQL; deduplication and identity reconciliation.

### Teaching

Every number the GA4 UI shows you is computed from rows that live in BigQuery — sampling, cardinality bucketing, and rounding are all applied on top of this raw layer, never in it. Linking GA4 to BigQuery (Admin → BigQuery Links) gives you unsampled, unaggregated, exact rows.

**The table family**: `events_YYYYMMDD` is the finalized daily table (complete, permanent, typically written the following morning UTC — no backfill exists for historical periods before you linked); `events_intraday_YYYYMMDD` exists only if streaming export is enabled, refreshes within minutes throughout the current day, and is **deleted once the daily table finalizes** — critically, three fields (`traffic_source`, `user_ltv`, `is_active_user`) are **never populated** in intraday tables, so any acquisition-reporting query built against intraday data will silently return nulls. `events_fresh_YYYYMMDD` exists only for GA4 360-eligible properties. Standard properties have a daily export ceiling (widely cited around 1M events/day — check current docs); exceeding it **pauses the entire day's export rather than dropping events randomly** — an all-or-nothing gap that's easy to detect (a missing table) but has no automatic recovery.

**The nested/repeated schema is the defining engineering fact of this layer.** Top-level columns (`event_name`, `event_timestamp` — in *microseconds*, not seconds, so always wrap in `TIMESTAMP_MICROS()`) are flat, but `event_params`, `user_properties`, and `items` are each an `ARRAY` of `STRUCT`, where each element has a `key` and a `value` record with four typed sub-fields (`string_value`, `int_value`, `float_value`, `double_value`) — only one populated per row. You cannot dot-notation into an array; you must **`UNNEST`** it. The standard idiom for pulling one named parameter is a correlated subquery:

```sql
(SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'page_location') AS page_location
```

Guessing the wrong value sub-field (e.g., reading `string_value` for a parameter GA4 actually stored as `int_value`, like `ga_session_id`) returns silent nulls — when in doubt, preview a few raw rows to see which sub-field is populated before building a real query.

**Identity and deduplication in the warehouse**: `user_pseudo_id` is the cookie-based anonymous ID (unstable across devices/cookie clears); `user_id` is your first-party stable identifier. The true **session key** is the composite `CONCAT(user_pseudo_id, '_', ga_session_id)` — `ga_session_id` alone is not unique, since two different users opening a tab in the same second can collide. Because GA4 batches client-side events, exact duplicate rows are a real possibility; the standard fix is `ROW_NUMBER() OVER (PARTITION BY user_pseudo_id, event_name, event_timestamp ORDER BY event_timestamp)` filtered to `rn = 1`.

**Reconciling BigQuery against the UI** is the diagnostic skill this level teaches: expect small gaps (1-2%) as normal, and every larger gap traces to one of a known handful of causes — the UI Exploration was sampled (check its data-quality icon), a scope mismatch (UI counting users where your SQL counted sessions or vice versa), a counting-method mismatch (UI applying "once per session" while raw SQL counts every event), or comparing a finalized daily table against a still-incomplete intraday one. This is precisely how you answer "why does our funnel report say 1,240 checkouts but our order system says 1,198" — by tracing the specific mechanism rather than assuming either number is simply "wrong."

**The governed event taxonomy — a tracking plan — is the artifact that keeps all of this trustworthy as a product and team scale.** It's a living document specifying every event's name, trigger, scope, parameters (with types), whether it's a key event, and an owning team. Without it, two engineers independently ship `add_to_cart` and `addToCart` and no query is trustworthy again. The plan only functions as a real contract if it's *enforced* — via a scheduled SQL audit job (e.g., checking that every `purchase` row actually has a non-null `transaction_id` and populated `items` array) that alerts on drift, treated as a blocker like a failing test, not aspirational documentation nobody checks.

**Prove it:** Connect BigQuery export, write a query that `UNNEST`s `event_params` to reconstruct a funnel from raw rows, reconcile the funnel numbers against the GA4 Explorations UI, and publish a one-page tracking plan (event names, params, scopes, key events) that the whole team commits to as the source of truth.

---

## Glossary

**(other) row** — Catch-all bucket in reports when a dimension has too many distinct values to display individually; high-cardinality dimensions (full URLs, SKUs) are the usual cause.

**ad_personalization** — Consent Mode v2 signal controlling whether data can be used to personalize/target advertising.

**ad_storage** — Consent Mode v2 signal controlling advertising cookies/identifiers; sole authority over Google Ads data flow from GA4 as of June 15, 2026.

**ad_user_data** — Consent Mode v2 signal controlling whether user data may be sent to Google for advertising purposes at all, distinct from local storage.

**analytics_storage** — Consent Mode v2 signal controlling whether GA4 may write its own first-party analytics cookies and store a `client_id`.

**attribution model** — The rule distributing credit for a key event across touchpoints: data-driven (default, ML-based), last click, first click, linear, position-based, time decay.

**automatically collected events** — Events gtag.js/Firebase SDK fire with no code changes: `page_view`, `session_start`, `first_visit`, `user_engagement`.

**basic consent mode** — Tags load/fire only after a consent choice; no cookieless ping; simpler but disables behavioral/conversion modeling.

**advanced consent mode** — Tags fire immediately regardless of consent, sending a cookieless ping when denied; enables modeling.

**behavioral modeling** — ML technique estimating non-consenting user behavior from consenting cohort patterns; requires Advanced Consent Mode and sufficient volume.

**BigQuery export** — GA4's connector writing raw, unsampled event data into a linked BigQuery project.

**cardinality** — Count of distinct values a dimension can take; high cardinality causes `(other)` bucketing.

**channel grouping** — Rule-based mapping of source/medium to human-readable channels (Organic Search, Paid Social, etc.); applied at query time, not collection time.

**client_id** — Pseudonymous ID GA4 stores in the `_ga` cookie identifying a browser/device across sessions.

**collect payload** — The HTTP request GA4 sends from browser to server, carrying event name, parameters, client_id, session info, consent state.

**consent mode v2** — Second-gen consent framework (early 2024) adding `ad_user_data`/`ad_personalization` to the original two signals.

**container (GTM)** — The deployable GTM unit (`GTM-XXXXXXX`) holding all tags/triggers/variables for a site.

**conversion** — In Google Ads/Advertising context, a key event imported for bidding/reporting; distinct from GA4's own "key event" term since 2023-2024.

**conversion modeling** — ML estimating conversions attributable to ads when direct measurement is impossible (consent refusal, cross-device gaps).

**cookieless pings** — Anonymized hits GA4 sends under denied consent in Advanced mode; no client_id, no user_id, minimal signal only.

**counting method** — Rule for how many times a key event counts: once per session, or once per event.

**custom dimension** — A registered mapping exposing an event parameter or user property as a reportable dimension; requires explicit registration, no backfill.

**custom event** — Any event you define yourself beyond automatic/enhanced/recommended categories.

**custom metric** — Numeric analog of a custom dimension.

**data retention** — Period GA4 stores event-level data for Explorations/raw queries: 2 or 14 months (standard reports unaffected).

**data sampling** — Computing a report on a representative subset when the full dataset would be too large; flagged with a shield/quality icon.

**data stream** — The connection between a platform (web/iOS/Android) and a GA4 property; has a unique Measurement ID.

**dataLayer** — `window.dataLayer` JavaScript array serving as the contract between site code and GTM.

**DebugView** — Real-time diagnostic screen showing events from debug-mode devices as they stream in.

**debug_mode** — Flag routing hits to DebugView and excluding them from standard reports.

**engagement rate** — % of sessions classified as engaged; GA4's replacement for UA bounce rate (inverse relationship).

**engaged session** — A session lasting >10 seconds, containing a key event, or with ≥2 page/screen views.

**enhanced measurement** — Automatic event-tracking behaviors toggleable per stream: scroll, outbound clicks, site search, video engagement, file downloads.

**event** — The fundamental GA4 data unit: a name plus up to 25 parameters.

**event parameter** — A key-value pair attached to an event providing context.

**event scope** — A dimension/metric attached to a single event occurrence.

**event taxonomy** — The naming/organizational convention a team adopts for events and parameters, documented in a tracking plan.

**event-based data model** — GA4's architecture where every measurement is a discrete event record, replacing UA's hit-type hierarchy.

**events_intraday table** — Streaming BigQuery table refreshed throughout the day; deleted once the daily table finalizes; missing some fields.

**Explorations (Explore)** — GA4's advanced ad-hoc analysis workspace: free-form, funnel, path, segment overlap, cohort, user reports.

**first_visit** — Automatically collected event firing on a user's first-ever visit (per client_id).

**funnel exploration** — Visualizes multi-step conversion paths; open (any entry point) or closed (must start at step 1).

**Google Signals** — Feature associating sessions with signed-in Google users; removed from reporting-identity/deduplication hierarchy in 2024; narrowed further re: Ads data by June 2026.

**Google tag** — The unified `gtag.js` tag routing data to GA4, Ads, and other Google products.

**Google Tag Manager (GTM)** — Tag management system deploying/configuring tracking tags without code changes per change.

**gtag.js** — JavaScript library implementing the `gtag()` function for direct GA4 measurement.

**hit-based model** — UA's data model with distinct hit types (pageview, event, transaction, etc.), obsoleted by GA4's unified event model.

**item scope** — Scope for dimensions/metrics describing individual e-commerce line items within the `items` array.

**key event** — A GA4 event designated as business-important (renamed from "conversion" in 2023-2024); can be imported to Google Ads as a conversion.

**lookback window** — Time period during which a prior touchpoint is eligible for credit; 30 days (acquisition) / 90 days (other) defaults.

**Measurement Protocol** — HTTP API for sending events to GA4 from any server/device without a browser or SDK.

**nested and repeated fields** — BigQuery structure where `event_params`/`user_properties`/`items` are arrays of structs, requiring `UNNEST`.

**page_view** — Automatically collected event firing on page load or SPA history-state change.

**property** — Top-level GA4 organizational unit receiving data from one or more streams.

**recommended events** — Google-predefined event names/schemas for common use cases (`purchase`, `sign_up`, etc.).

**reporting identity** — Setting determining cross-device/session user deduplication: Blended, Observed, Device-based.

**scope (dimension/metric)** — The data-hierarchy level a dimension/metric attaches to: event, session, user, or item.

**segment** — A filter isolating a subset of users/sessions/events within an Exploration.

**server-side tagging** — Architecture where a server-controlled tag container sits between browser and Google's collection servers.

**session** — A group of events within a continuous time window, starting with `session_start`, ending after inactivity or (for GA4) not resetting at midnight the way UA did.

**session scope** — Applies to all events within one session; GA4 does not support custom session-scoped dimensions.

**session_start** — Automatically collected event firing at the beginning of each session.

**session timeout** — Inactivity duration ending a session; default 30 minutes, configurable 5 min–~8 hrs.

**source/medium** — Dimension pair describing traffic origin and channel type, captured from UTM parameters or inferred.

**streaming export** — Optional BigQuery export mode writing near-real-time intraday tables.

**Tag Assistant** — Browser extension/tool for inspecting tag firing and GTM trigger activity.

**tag (GTM)** — A GTM action executed when a trigger fires.

**tracking plan** — Living document specifying every event, parameter, and user property a team intends to collect; the governance contract for the event taxonomy.

**trigger (GTM)** — A GTM condition determining when a tag fires.

**Universal Analytics (UA)** — GA4's predecessor; hit-based, session-centric; sunset July 1, 2023.

**UNNEST** — BigQuery SQL function flattening repeated/nested fields into queryable rows.

**user_id** — Persistent first-party identifier for signed-in users, enabling cross-device stitching in Blended/Observed reporting identity.

**user property** — A persistent attribute attached to a user across sessions, requiring registration to be reportable.

**user scope** — Attached to the user and propagated to all future events.

**variable (GTM)** — A named placeholder holding a dynamic value at tag-fire time, referenced via `{{Variable Name}}`.
