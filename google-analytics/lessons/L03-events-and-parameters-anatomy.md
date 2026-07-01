# Events and Parameters: The Atomic Unit

> **Everything is an event, and every event is a name plus a bag**: master this mental model and the rest of GA4 clicks into place.

**Tier:** Novice  ·  **Lesson handle:** Enable enhanced measurement, then send one custom event with two custom parameters via `gtag('event', ...)`, and document for each whether it was automatic, enhanced, recommended, or custom.

---

## Intuition

Imagine you run a coffee shop and you want to track everything that happens in a single day. You could write down every action on a notepad in this form:

```
customer_arrived    { time: "09:14", door: "front" }
order_placed        { item: "flat white", size: "large", price: 5.50 }
payment_taken       { method: "card", amount: 5.50 }
customer_left       { time: "09:22", duration_minutes: 8 }
```

Each line is the same structure: a **name** (what happened) and a **bag of facts** about that specific occurrence. The name tells you *what* happened. The bag tells you *how*, *how much*, *to what*, and *when*.

GA4's entire data model is exactly this. An **event** is a name plus a bag of **parameters**. There is no other primitive. A page view is an event. A scroll is an event. A button click you care about is an event. When a user hits your checkout confirmation page, GA4 does not see "a conversion" — it sees a `purchase` event with a `value` parameter, a `currency` parameter, and an `items` array. Strip away all the UI chrome and reporting wizardry and you are always looking at rows that look like:

```
event_name    |  parameter_key   |  parameter_value
--------------|------------------|------------------
page_view     |  page_location   |  https://shop.example.com/checkout
page_view     |  page_title      |  Checkout — MyShop
page_view     |  session_id      |  1718304000
scroll        |  percent_scrolled|  90
```

This is worth pausing on. In Universal Analytics, different *types* of hits (pageviews, events, transactions, social interactions) had different shapes, different fields, and different reporting tables. In GA4, every single thing collapses to the same row shape. That is the flat event model you met in L02, and it is what makes GA4 simultaneously simpler and more confusing until the mental model locks in.

The bag of parameters is where richness lives. Two `page_view` events from different users will have different `page_location` values. Two `video_start` events will have different `video_title` values. The event name categorizes; the parameters individuate.

---

## What's actually happening

### The anatomy of one event

When your browser (or a server) sends an event to GA4, the payload looks roughly like this under the hood:

```
POST https://www.google-analytics.com/g/collect

v=2
&tid=G-XXXXXXXX          ← your Measurement ID
&en=page_view             ← event name
&ep.page_location=https://example.com/blog
&ep.page_title=My+Blog
&ep.page_referrer=https://google.com
&_p=1234567890            ← page-load internal token
```

The `ep.` prefix signals an event-scoped parameter (as opposed to `up.` for user-scoped or `ep.` on an item). You never write this raw HTTP payload yourself — gtag.js or GTM constructs it for you — but knowing it exists means you understand that GA4 is just a POST request and that every parameter you see in the UI was originally a key-value pair in that payload.

### The four event categories

Not all events are born equal. GA4 divides them into four buckets, and understanding the difference prevents two categories of mistakes: (1) re-implementing something GA4 already does for free, and (2) expecting something in your reports that was never collected.

#### 1. Automatically collected events

These fire the moment you add the GA4 tag to your site, with zero additional configuration. You cannot turn them off (for the core set). They happen because the gtag.js library or the Firebase SDK observes the browser environment and fires them automatically.

Key examples:
- `page_view` — fires on every page load (and on virtual page changes if you configure them)
- `session_start` — fires when a new session begins
- `first_visit` — fires once per user on their first visit
- `user_engagement` — fires when the page has been in the foreground for at least one second

Each of these carries a standard set of automatically collected parameters. Every event — not just automatically collected ones — gets these parameters appended by the library before the payload is sent:

| Parameter | What it holds |
|---|---|
| `page_location` | Full URL of the current page |
| `page_title` | The document title |
| `page_referrer` | The URL of the referring page |
| `language` | Browser language setting |
| `screen_resolution` | e.g. `1920x1080` |
| `ga_session_id` | Unique ID for this session |
| `ga_session_number` | Ordinal count of this user's sessions |

You get all of this without writing a single line of extra code. It fills in the bag for free.

#### 2. Enhanced measurement events

Enhanced measurement is a toggle in your data stream settings. When switched on, GA4 uses JavaScript observers on the page to fire additional events automatically — still no code required on your end.

The current enhanced measurement events (verify the current list in GA4 Admin > Data Streams > your stream > Enhanced measurement):

| Event name | Trigger |
|---|---|
| `scroll` | User scrolls to 90% of the page depth |
| `click` | User clicks a link that leaves the current domain (outbound click) |
| `view_search_results` | Page URL contains a query parameter that looks like a search query |
| `video_start` | YouTube embed begins playing |
| `video_progress` | YouTube embed reaches 10%, 25%, 50%, 75% |
| `video_complete` | YouTube embed finishes |
| `file_download` | User clicks a link to a file with a common extension (pdf, doc, xlsx, mp4, etc.) |
| `form_start` | User first interacts with a form |
| `form_submit` | User submits a form |

Important caveats for every enhanced measurement event:

- The `scroll` event fires at exactly 90% — not 25%, not 50%, not 100%. If you want granular scroll depth, you need a custom implementation.
- The `click` event for outbound links fires for any link pointing off your domain. It does not fire for internal links.
- The `view_search_results` event relies on GA4 detecting a query-string parameter on the URL. If your site search uses a different URL pattern (hash-based routing, POST forms) it will not fire.
- Enhanced measurement events are heuristic. They work well on standard HTML but can miss or misfire on single-page apps, heavily JavaScript-rendered content, or non-standard form implementations. You will validate these in L05 before trusting them.
- You can selectively disable individual enhanced measurement events from the toggle panel without disabling the others.

#### 3. Recommended events

Recommended events are events that Google has predefined — given a name and a parameter schema — because they describe common interactions across many types of sites. You are not required to implement them, but if you do implement the interaction they describe, you should use Google's name and parameter structure rather than inventing your own.

Why does this matter? Two reasons:

First, Google's reporting templates, funnel explorations, and audience suggestions are built around these names. If you track a purchase but call it `checkout_complete` instead of `purchase`, the e-commerce report in the standard interface will be empty and you will spend an afternoon confused.

Second, if you ever connect GA4 to Google Ads for smart bidding or audience import, recommended event names (especially `purchase`, `generate_lead`, `add_to_cart`) map directly to conversion signals that the Ads platform knows how to consume. A custom name requires manual mapping everywhere downstream.

Examples of recommended events, grouped by site type:

**E-commerce / retail:**
- `view_item` — user views a product page
- `add_to_cart` — user adds a product
- `begin_checkout` — user starts checkout
- `purchase` — order confirmed (requires: `transaction_id`, `value`, `currency`, `items`)
- `refund`

**Content / media:**
- `select_content` — user selects specific content type
- `search` — user searches (parameter: `search_term`)
- `share` — user shares content

**Onboarding / engagement:**
- `sign_up` — user creates an account (parameter: `method`, e.g. `"google"`, `"email"`)
- `login` — user logs in
- `tutorial_begin` / `tutorial_complete`

**Lead generation:**
- `generate_lead` — user completes a lead form

The full canonical list lives at [developers.google.com/analytics/devguides/collection/ga4/reference/events](https://developers.google.com/analytics/devguides/collection/ga4/reference/events). Check current docs — the list grows as Google adds new verticals.

#### 4. Custom events

Custom events are everything else: events you define yourself, with names and parameters you choose, to describe interactions specific to your product that don't fit any of the above categories.

Examples: `onboarding_step_completed`, `filter_applied`, `report_exported`, `invite_sent`.

Custom events have the most flexibility and the most responsibility. There is no schema enforcing correctness — if you misspell a parameter name, GA4 accepts the event silently and your reports are wrong. This is why L05 (DebugView) and L06 (custom dimension registration) exist.

---

### Event naming rules and hygiene

Before you fire anything custom, memorize these rules:

**Allowed:** letters, numbers, underscores. Must start with a letter. Maximum 40 characters.

**Not allowed:**
- Spaces (use underscores)
- Hyphens (`filter-applied` will be rejected or silently mangled — use `filter_applied`)
- Any name starting with `ga_`, `firebase_`, or `google_` — these prefixes are reserved
- Case variants of existing names: `Page_View` and `page_view` are different event names to your data but both try to occupy the reserved namespace — avoid entirely

**Case sensitivity:** GA4 event names are case-sensitive. `Button_Click`, `button_click`, and `BUTTON_CLICK` are three different events in your reports. This is a major source of data fragmentation on teams where different developers send the same event with inconsistent casing. The industry convention is **snake_case for everything** — all lowercase, underscores between words. Enforce this in a tracking plan before you have a problem.

**Parameter naming rules:** Same constraints as event names. Maximum 40 characters for the name. Maximum 100 characters for string values (check current documentation for exact figures — limits occasionally change). Each event can carry up to 25 parameters. The automatically collected parameters (page_location, etc.) count toward this limit, so in practice you have roughly 20–22 slots for your own parameters. Exceeding the limit causes parameters to be silently dropped — no error, no warning.

**Reserved parameter names to avoid:** `engagement_time_msec`, `session_id`, `ga_session_id`, `gclid`, and others. See the current reserved names list in Google's documentation before finalizing your parameter schema.

---

## The workflow (copy this)

This is your procedure for every new site you instrument. Do it in order; don't skip steps.

### Step 1: Confirm enhanced measurement is on

1. Open GA4 Admin (the gear icon in the lower-left).
2. Navigate to **Data Streams** and click your web stream.
3. In the stream details, find the **Enhanced measurement** toggle. Ensure it is **on**.
4. Click the gear icon next to the toggle to see individual event toggles. Confirm Scrolls, Outbound clicks, Site search, File downloads, and Form interactions are all checked (you can uncheck any you don't want).
5. Leave the settings panel and open the **Realtime** report.
6. In a separate tab, open your site and scroll past 90% of a long page.
7. Return to Realtime and look for a `scroll` event. It should appear within seconds. This confirms the enhanced measurement pipeline is live.

### Step 2: Identify one interaction that is not covered by any of the three automatic buckets

Good candidates for a first custom event:
- A specific button click (not just any outbound link)
- A tab switch inside a content area
- A filter or sort being applied
- An error state the user hits

For the purposes of this lesson, you will send: **`article_cta_clicked`** — the user clicked a call-to-action button inside a blog article. This is not covered by automatic, enhanced, or recommended events. It is genuinely custom.

Choose two parameters that give this event analytical value:
- `cta_label` — the text on the button (e.g. `"Start free trial"`)
- `article_slug` — the URL slug of the article (e.g. `"how-to-brew-espresso"`)

### Step 3: Send the custom event via gtag

In your site's HTML, after the GA4 snippet that loads `gtag.js`, add the following (swap the example values for real ones, or trigger this from a real click handler):

```html
<!-- GA4 base snippet — already on your page from L01 -->
<!-- gtag('config', 'G-XXXXXXXX'); -->

<!-- Your custom event -->
<script>
  document.querySelector('#article-cta-button').addEventListener('click', function() {
    gtag('event', 'article_cta_clicked', {
      cta_label: this.textContent.trim(),
      article_slug: window.location.pathname.replace(/\//g, '').replace('.html', '')
    });
  });
</script>
```

The `gtag('event', ...)` call signature is:

```
gtag('event', '<event_name>', { <parameter_key>: <parameter_value>, ... });
```

- The first argument is always the string `'event'`.
- The second argument is your event name — a string, snake_case, 40 chars max.
- The third argument is a plain JavaScript object where each key is a parameter name and each value is the parameter's value.

That is the entire API for sending a custom event. The library handles batching, attaching the automatic parameters, and POSTing to the collection endpoint.

### Step 4: Verify the event fired correctly

Before trusting any data, verify in DebugView. Full procedure is covered in L05, but the quick version:

1. Add `?gtm_debug=x` to your URL (or use the GA4 DebugView Chrome extension / GTM Preview mode).
2. Enable debug mode by adding `debug_mode: true` to your gtag config call, or by using the extension.
3. Perform the click.
4. In GA4 Admin > DebugView, watch for the `article_cta_clicked` event to appear on the event timeline.
5. Click the event to expand it and confirm `cta_label` and `article_slug` are present with the values you expect.

If the event does not appear, the most common causes are: the selector in your click handler does not match any element, the gtag call is inside a function that never runs, or you are looking at the wrong GA4 property.

### Step 5: Register custom dimensions so parameters appear in reports

Sending a custom parameter does not automatically make it available as a dimension in your reports. You must register it.

1. GA4 Admin > Data Display > **Custom definitions**.
2. Click **Create custom dimension**.
3. Set Dimension name to `CTA Label` (human-readable), Scope to `Event`, and Event parameter to `cta_label` (must exactly match the parameter name in your code).
4. Repeat for `article_slug`.

Parameters typically begin appearing in reports within 24–48 hours of registration. This is covered in depth in L06.

### Step 6: Produce your classification table (the artifact)

See the next section.

---

## Produce the artifact

Create a table in your team's documentation (or a spreadsheet) that lists every event your site currently emits and classifies each one. This becomes your living event inventory.

**Template:**

| Event name | Category | Source | Parameters sent | Notes |
|---|---|---|---|---|
| `page_view` | Automatically collected | gtag.js / GA4 library | `page_location`, `page_title`, `page_referrer`, `language`, `screen_resolution` | Cannot be disabled |
| `session_start` | Automatically collected | gtag.js / GA4 library | `ga_session_id`, `ga_session_number` | Cannot be disabled |
| `first_visit` | Automatically collected | gtag.js / GA4 library | *(standard auto params)* | Once per user lifetime |
| `user_engagement` | Automatically collected | gtag.js / GA4 library | `engagement_time_msec` | Fires after 1s foreground |
| `scroll` | Enhanced measurement | Enhanced measurement toggle | `percent_scrolled` (value: 90) | Only fires at 90% |
| `click` | Enhanced measurement | Enhanced measurement toggle | `link_url`, `link_domain`, `link_classes`, `outbound` (true) | Outbound links only |
| `file_download` | Enhanced measurement | Enhanced measurement toggle | `file_extension`, `file_name`, `link_url` | Predefined extensions only |
| `form_start` | Enhanced measurement | Enhanced measurement toggle | `form_id`, `form_name`, `form_destination` | Heuristic; verify on your forms |
| `form_submit` | Enhanced measurement | Enhanced measurement toggle | `form_id`, `form_name`, `form_destination` | Heuristic; verify on your forms |
| `view_search_results` | Enhanced measurement | Enhanced measurement toggle | `search_term` | Requires query param in URL |
| `purchase` | Recommended | Custom implementation | `transaction_id`, `value`, `currency`, `items` | Must use this name for e-commerce reports |
| `sign_up` | Recommended | Custom implementation | `method` | Maps to Ads conversion signals |
| `article_cta_clicked` | **Custom** | Custom implementation | `cta_label`, `article_slug` | **This lesson's artifact** |

Fill in rows for every event your site emits. If you cannot fill in the "Parameters sent" column, that event is not yet fully specified — go back and define it before shipping it.

**The completed table is the artifact.** It should live in your team's wiki, not just your head. Every future event starts here before any code is written.

---

## Pitfalls

### Pitfall 1: Sending a custom event when a recommended event already exists

You instrument `checkout_finished` because it describes what you see in your UI. Six months later you wonder why the GA4 e-commerce funnel report is empty. The fix: always check the recommended events list before naming a custom event. If Google has a name for the interaction, use it.

**Fix:** Before creating any event, search `developers.google.com/analytics/devguides/collection/ga4/reference/events` for the interaction. If a match exists, use that name and the prescribed parameter schema.

---

### Pitfall 2: Trusting enhanced measurement without validating

Enhanced measurement sounds like "free data." It is free in the sense that you wrote no code, but it is not free from errors. The `form_submit` event is notorious for misfiring on single-page apps where the form submission happens via JavaScript and the standard `submit` DOM event never fires. The `scroll` event tells you "90% of users scrolled this far" but nothing else — which sounds like engagement until you realize the page is short and 90% is reached in two seconds.

**Fix:** Validate every enhanced measurement event in DebugView as if you had written it yourself. Do not report on it until you have confirmed it fires correctly on your actual pages.

---

### Pitfall 3: Inconsistent casing in event names

Your analytics team sends `button_clicked`. Your marketing ops contractor sends `Button_Clicked`. Your A/B testing platform sends `buttonClicked`. These are three separate events in GA4 reports. You can never aggregate them unless you fix the source — there is no deduplication layer in GA4.

**Fix:** Document the casing rule (snake_case, all lowercase) in your tracking plan and enforce it in code review. Some teams add a wrapper function that enforces casing before calling `gtag`:

```javascript
function trackEvent(name, params) {
  const safeName = name.toLowerCase().replace(/[^a-z0-9_]/g, '_');
  gtag('event', safeName, params);
}
```

---

### Pitfall 4: Sending parameters but never registering custom dimensions

You send `article_slug` with every `article_cta_clicked` event. You open the Events report in GA4 two days later and see the event but cannot break it down by article. That is because the parameter was collected but not registered as a custom dimension. Parameters sit in the raw data layer; they do not become reportable dimensions automatically.

**Fix:** After defining a new parameter, immediately register it under Admin > Data Display > Custom definitions. Do not wait until you need it in a report — the dimension only starts populating from the registration date forward. You cannot backfill.

---

### Pitfall 5: Exceeding 25 parameters per event

You have an enthusiastic teammate who decides to send 30 parameters with the `purchase` event "just in case." GA4 silently accepts the event and drops the parameters beyond the 25-parameter limit with no error or warning. You will not discover this until someone tries to report on `warehouse_location` and finds it missing.

**Fix:** Count your parameters before shipping. Automatically collected parameters count toward the limit. Build a simple comment in your implementation that lists all parameters for each event:

```javascript
// purchase event — 8 custom params + ~7 auto-collected = 15 total (under 25 limit)
gtag('event', 'purchase', {
  transaction_id: orderId,   // 1
  value: orderTotal,          // 2
  currency: 'USD',            // 3
  // ... etc.
});
```

---

### Pitfall 6: Using reserved prefixes or names

You create an event called `google_promo_click` to track a promotional banner. GA4 will reject or silently drop it because the `google_` prefix is reserved. The same applies to `ga_` and `firebase_`.

**Fix:** Never start a custom event or parameter name with `ga_`, `firebase_`, or `google_`. If you are unsure whether a name is reserved, test it in a development property and verify it appears in DebugView before deploying to production.

---

### Pitfall 7: Mistaking "event count" for "user count" when classifying events

The `scroll` enhanced measurement event fires once per page load (at 90% depth). If the same user loads 10 pages and scrolls each one, you have 10 scroll events from 1 user. Beginners sometimes read the scroll event count as "users who engaged deeply" — it is not. It is page-scroll-completions.

**Fix:** When reporting on any event, always clarify whether you mean event count (how many times it fired) or the count of distinct users who triggered it. These are different columns in the Events report. This distinction deepens in L06 (Scope) where you will learn exactly why this confusion happens structurally.

---

## Terms used

**Event** — The atomic unit of data in GA4. A named occurrence with a bag of parameters. Every interaction GA4 tracks is an event.

**Parameter** — A key-value pair attached to an event that provides context about that specific occurrence. Parameters are how you distinguish one `purchase` from another.

**Automatically collected events** — Events that GA4's library fires without any configuration, simply by being present on the page. Examples: `page_view`, `session_start`, `first_visit`.

**Automatically collected parameters** — Parameters that GA4 appends to every event automatically, regardless of event type. Examples: `page_location`, `page_title`, `language`, `screen_resolution`.

**Enhanced measurement** — A GA4 feature, toggleable per data stream, that adds JavaScript observers to the page to fire additional events (scroll, outbound clicks, file downloads, form interactions, video engagement) without requiring code changes.

**Recommended events** — Events with names and parameter schemas predefined by Google for common interaction types. Using them correctly unlocks built-in reports and Ads integrations. Examples: `purchase`, `sign_up`, `add_to_cart`.

**Custom events** — Events you define yourself for interactions not covered by the three automatic categories. Maximum flexibility; maximum responsibility for correctness.

**Event name** — A string, snake_case, max 40 characters, letters/numbers/underscores only, must start with a letter. Case-sensitive.

**Custom dimension** — A registered mapping in GA4 Admin that makes a custom event parameter available as a reportable dimension in the UI. Parameters are collected but invisible in reports until registered.

**snake_case** — The naming convention where words are separated by underscores and all letters are lowercase. `article_cta_clicked` not `ArticleCtaClicked` or `article-cta-clicked`.

**Reserved prefixes** — Prefixes (`ga_`, `firebase_`, `google_`) that GA4 reserves for internal use. Custom events and parameters must not start with these.

**25-parameter limit** — The maximum number of parameters (including automatically collected ones) per event. Parameters beyond this limit are silently dropped.

---

## Going deeper

**What to study next:**

1. **The full recommended events reference** at `developers.google.com/analytics/devguides/collection/ga4/reference/events` — bookmark it and check it every time you name a new event.

2. **Enhanced measurement edge cases** — the Analytics Mania post "Enhanced Measurement in Google Analytics 4" covers the failure modes on SPAs and non-standard forms in detail.

3. **The automatically collected events table** in Google's support documentation (`support.google.com/analytics/answer/9234069`) — a complete list of every event GA4 fires with no code, and all their parameters.

4. **Parameter character limits** — check the current limits in Google's documentation before finalizing your event schema; they are subject to change and errors are silent.

**Bridge to L04:** You now know the event model and can fire a custom event from inline `<script>` code. But in real products, the person who writes JavaScript and the person who configures analytics are often different people — and you don't want a tracking change to require a full code deploy. L04 introduces Google Tag Manager as an indirection layer: the `dataLayer` is a JavaScript object your code pushes events into, and GTM listens and forwards them to GA4. You will rebuild the `article_cta_clicked` event you wrote today, but this time entirely from the GTM interface, without touching the application code.

---

*Sources used in preparing this lesson: [GA4 Automatically Collected Events — Google Support](https://support.google.com/analytics/answer/9234069), [Enhanced Measurement — Analytics Mania](https://www.analyticsmania.com/post/enhanced-measurement-in-google-analytics-4-the-guide/), [GA4 Event Parameters — FiveUp Technologies](https://fiveuptech.com/ga4-event-parameters/), [Recommended Events Reference — Google Developers](https://developers.google.com/analytics/devguides/collection/ga4/reference/events), [GA4 Naming Conventions — Analytify](https://analytify.io/ga4-and-google-tag-manager-naming-conventions/), [GA4 Limits — Analytify](https://analytify.io/google-analytics-limits/).*
