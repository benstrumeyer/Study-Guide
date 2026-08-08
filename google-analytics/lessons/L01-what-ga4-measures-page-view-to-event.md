# What GA4 Actually Measures: The Page View Is an Event
> **Everything is an event**: GA4 collapses every interaction — including a simple page load — into a single primitive called an event, and a data stream is the pipe that carries those events to your property.

**Tier:** Beginner  ·  **Lesson handle:** Install the GA4 tag (gtag.js snippet) on a test page, open the Realtime report, click around, and screenshot your own `page_view` and `session_start` events appearing live — proving the round trip from browser to GA4.

---

## Intuition

Imagine your website is a busy coffee shop. Before Google Analytics 4, the analytics system worked like an old-school door counter: every time someone walked in (loaded a page), a mechanical clicker incremented by one. That was a "hit." The system understood one thing about visitors — that they arrived.

GA4 is more like a barista who writes down *everything*: "New customer walked in at 2:14pm. They looked at the menu for 45 seconds. They asked about oat milk. They ordered a latte. They left at 2:31pm." Every single moment is a discrete, labeled note. Those notes are **events**.

The insight that changes how you think about GA4: **there is no special "page view" object anymore.** A page view is just an event named `page_view` that happens to carry parameters like the page title and URL. A session starting is an event named `session_start`. A user's very first visit is an event named `first_visit`. The system has exactly one type of thing — an event — and everything else is just a name and some attached data.

This sounds abstract until you watch it happen live. You open the Realtime report in GA4, navigate around your own page, and you see `page_view` pop up within a second or two. That moment — seeing your own footprint appear in a data stream in near-real time — is the whole lesson.

---

## What's actually happening

### The architecture in three layers

When you add GA4 to a website, you are connecting three distinct pieces:

1. **The Google tag (gtag.js)** — a JavaScript library that runs in the visitor's browser. It listens for things that happen on the page and sends data packets to Google's collection servers.

2. **The data stream** — a logical channel configured inside GA4 that receives those packets. Every web data stream has a unique **Measurement ID** formatted as `G-XXXXXXXXXX`. This ID is how GA4 knows which property to route data into. Think of it as a postal address printed on every envelope the tag sends.

3. **The property** — your GA4 property is the destination: a named container that stores, processes, and makes reportable everything that arrives through its data streams. One property can have multiple data streams (web, iOS app, Android app), which is how GA4 stitches a single user's cross-platform journey together.

The chain of custody is: **browser fires event → gtag.js packages it → sends to Google's servers → routed to your Measurement ID → lands in your property → appears in reports.**

```mermaid
sequenceDiagram
    participant Browser
    participant Gtag as gtag.js
    participant Collect as Google Collection Servers
    participant Property as GA4 Property
    participant Reports as Realtime / Standard Reports

    Browser->>Gtag: page loads, gtag('config', 'G-XXXX')
    Gtag->>Collect: POST /g/collect with event_name and params
    Collect->>Property: route by Measurement ID
    Property->>Reports: stream to Realtime within seconds
    Property->>Reports: appear in standard reports after 24-48h
```
*The round trip from a fired event to a visible report, and the two speeds data travels at.*

### What an event actually is

At the protocol level, a GA4 event is a JSON object with two required fields and an optional bag:

```
event_name: "page_view"
parameters: {
  page_title: "Home",
  page_location: "https://mysite.com/",
  page_referrer: "",
  ... (plus dozens more auto-populated fields)
}
```

That's it. The event name is a string. The parameters are key-value pairs. Everything GA4 collects — every row in every report — originates from some event with some parameters.

### The three automatically-collected events you will see first

When you install the GA4 tag and visit your page, GA4 fires three events without any code beyond the base snippet:

**`first_visit`** — fires exactly once per user per device/browser combination (tied to the cookie). If you clear your browser cookies and revisit, you get another `first_visit`. This event marks the beginning of a new acquisition data point.

**`session_start`** — fires at the beginning of each session. GA4 defines a session as a period of engagement; a new session begins after 30 minutes of inactivity (this threshold is configurable). One user visiting ten times generates ten `session_start` events but only one `first_visit`.

**`page_view`** — fires each time a page loads, or when the browser history state changes (which is how single-page applications signal navigation without a full reload). It carries `page_title`, `page_location`, and `page_referrer` as parameters automatically.

There is also `user_engagement`, which fires when a page has been in the foreground for at least 10 continuous seconds (another configurable threshold). You will likely see this in Realtime too if you stay on the page.

### What "enhanced measurement" adds on top

When you create a web data stream, GA4 turns on **Enhanced Measurement** by default. This is a separate layer that automatically tracks additional events without custom code: scroll depth (the `scroll` event, at 90% depth by default), outbound link clicks (`click`), site search (`view_search_results`), video engagement (`video_start`, `video_progress`, `video_complete` — for embedded YouTube players), and file downloads (`file_download`). You can toggle these individually in the data stream settings; they are not the same as the automatically-collected events above, which cannot be disabled.

### The Realtime report vs. the standard reports

GA4 has two different views on incoming data:

The **Realtime report** (Reports → Realtime) shows events as they arrive, typically within a few seconds of the browser firing them. It covers approximately the last 30 minutes. This is your proof-of-life tool — use it while actively testing.

The **standard reports** (like the default channel grouping or events report) show data after GA4 has processed and aggregated it. This processing introduces a delay — usually a few hours, sometimes up to 24-48 hours for some metrics. **Data that appears in Realtime will not immediately appear in standard reports.** This gap trips up many beginners who install the tag, see events in Realtime, then check the Events report and find nothing. Wait; it will arrive.

### The gap between "tag fires" and "data is correct"

There is a subtle but critical distinction this lesson wants to plant early: **a tag that fires is not the same as data that is correct.** You can have a tag sending events every second and still end up with unusable data because:

- The event names don't match what you intended
- Parameters are missing or have wrong values
- The tag fires on the wrong pages
- The Measurement ID routes to the wrong property

Seeing your `page_view` in Realtime proves the pipe is open. It does not prove the data inside the pipe is meaningful. Later lessons — especially L05 on DebugView and L07 on conversion integrity — will build the validation habits that ensure correctness. For now, just notice the distinction exists.

---

## The workflow (copy this)

This is the literal sequence to follow. Do it once with a real GA4 property and a test page; seeing it in production is the entire point.

**1. Create a GA4 property (if you don't have one)**

- Go to [analytics.google.com](https://analytics.google.com) and sign in.
- Click the gear icon (Admin) in the bottom-left.
- Under the Account column, select or create an account.
- Under the Property column, click **Create property**.
- Name it something like `My Test Property`, set your timezone and currency, and follow the prompts through the business information screens.
- When asked about your platform, choose **Web**.
- Enter your website URL and a stream name. Click **Create stream**.
- You are now looking at your **Web stream details** page. Copy the **Measurement ID** — it starts with `G-`. Keep this tab open.

**2. Build a minimal test HTML page**

Create a file called `test.html` on your computer with the following content. Replace `G-XXXXXXXXXX` with your actual Measurement ID:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>GA4 Test Page</title>

  <!-- Google tag (gtag.js) -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){ dataLayer.push(arguments); }
    gtag('js', new Date());
    gtag('config', 'G-XXXXXXXXXX');
  </script>
</head>
<body>
  <h1>GA4 Test Page</h1>
  <p>This page is wired to GA4. Open Realtime in Analytics and watch your visit appear.</p>
  <a href="https://example.com">Click an outbound link</a>
</body>
</html>
```

The snippet has two parts: the `<script async src="...">` tag loads the gtag.js library from Google's CDN. The second `<script>` block initializes the library, sets a timestamp, and calls `gtag('config', 'G-XXXXXXXXXX')` which fires the initial `page_view` and `session_start` events.

**3. Serve the page over a local server (not file://)**

GA4 works over HTTP/HTTPS. Opening `test.html` directly from the filesystem (`file:///...`) may cause issues with cookie behavior and referrer attribution. Use a simple local server instead.

If you have Node.js installed:
```bash
npx serve .
```

If you have Python 3:
```bash
python -m http.server 8000
```

Then open `http://localhost:8000/test.html` in your browser. (Note: `localhost` traffic is sent to GA4 — it will show up in your property. If you want to avoid polluting a production property, use a separate test property, which is what you should have done in step 1.)

**4. Open the Realtime report in GA4**

- In GA4, go to **Reports** (the bar-chart icon in the left nav).
- Click **Realtime** (usually the first item under Reports).
- You should see the report update within a few seconds of loading your test page.
- Look for: **Users in last 30 min** counter (should be at least 1 — you), and the **Event count by Event name** table near the bottom.

**5. Trigger events and watch them appear**

- Reload your test page. Each reload fires a `page_view`.
- Scroll to the bottom of the page if the page is long enough — this triggers the `scroll` enhanced measurement event.
- Click the outbound link — this triggers an outbound `click` event.
- Stay on the page for about 10 seconds without switching tabs — this can trigger `user_engagement`.
- Watch the Event count table update in near-real time.

**6. Screenshot the proof**

Take a screenshot showing:
- Your `page_view` event with a count of at least 1
- Your `session_start` event
- Ideally `first_visit` if it is your first visit to this page

This screenshot is your artifact for this lesson. It proves the full round trip: browser → gtag.js → Google's servers → your GA4 property → Realtime report.

**7. (Optional) Verify the Measurement ID routing**

If you see no events after 60 seconds, the most common culprits are:
- Wrong Measurement ID in the snippet (check for typos)
- An ad blocker is blocking `googletagmanager.com` — try in an incognito window or a browser with no extensions
- The page was opened via `file://` instead of a local server

Open your browser's developer tools (F12), go to the **Network** tab, filter for `collect`, and reload the page. You should see network requests going to `google-analytics.com/g/collect`. Each one is a batch of events the tag is sending.

---

## Produce the artifact

Your deliverable is a **screenshot** and a one-paragraph written observation. Fill in the template below after completing the workflow:

---

**Artifact: My First GA4 Event Round-Trip**

*Screenshot:* [attach screenshot showing Realtime report with `page_view` and `session_start` events]

*Observation:*
"I loaded `[URL of test page]` at `[time]`. Within approximately `[N]` seconds, the Realtime report showed `[N]` `page_view` event(s) and `[N]` `session_start` event(s). I also saw `[list any other events that appeared]`. My Measurement ID is `G-[your ID]` connected to a property named `[property name]`. The event I was most surprised to see was `[event name]` because `[reason]`."

---

The goal of writing the observation is to force you to notice what actually appeared — not what you expected. Surprises here are data.

---

## Pitfalls

**Pitfall 1: Using a production property for testing**

If your company already has a GA4 property for a live website, do not install test tags on your local test page using that property's Measurement ID. You will inject fake `page_view` events into real data. Always create a dedicated test property. Property creation is free.

*Fix:* Create a new property specifically for learning. Name it `[YourName] Test` or similar so it's clearly not production.

---

**Pitfall 2: Opening the page via `file://` and seeing no events**

When you double-click an HTML file in Finder or Explorer, the browser opens it as `file:///Users/you/test.html`. The GA4 tag will still attempt to fire, but cookie behavior differs and you may get unexpected attribution or silent failures.

*Fix:* Always serve test pages over HTTP using a local server (`npx serve`, `python -m http.server`, VS Code Live Server extension, etc.).

---

**Pitfall 3: Checking the Events report instead of Realtime**

The Events report under Reports → Engagement → Events shows processed data, which is delayed. You will see nothing there for at least a few hours after your first events fire. Beginners frequently interpret this delay as "GA4 isn't working" and start debugging a non-problem.

*Fix:* For immediate validation, always use the Realtime report. Standard reports are for analysis after data has accumulated. Keep these two tools mentally separate from the start.

---

**Pitfall 4: An ad blocker silently blocking the tag**

Many browser extensions — uBlock Origin, Privacy Badger, Ghostery, Brave's built-in shields — block requests to `googletagmanager.com` and `google-analytics.com` by default. If you test with such extensions active, you will see zero events in Realtime even though your tag code is correct. This is also a real-world data accuracy issue, not just a testing problem; a non-trivial fraction of your real users are in the same situation.

*Fix:* Test in a clean browser profile or incognito window with no extensions, or temporarily disable your ad blocker. Make note that your real-world data will always be somewhat undercounted for this reason.

---

**Pitfall 5: Confusing `first_visit` not appearing with "it's broken"**

`first_visit` fires only on a user's very first session, keyed to the GA cookie. If you install the tag, load the page, see the events, then come back the next day and don't see `first_visit` — that's correct behavior. You are no longer a first-time visitor in GA4's eyes.

*Fix:* To reset and see `first_visit` again, clear your browser's cookies for `localhost` (or whatever domain you're testing on) and reload. This makes you a "new user" again in GA4's model.

---

**Pitfall 6: The tag fires but the Measurement ID is wrong**

It is possible for the gtag.js snippet to execute without errors, send events to Google's servers, and have those events routed to a completely different property — or nowhere — because the Measurement ID was mistyped. The browser console will show no error. The network requests will return 200 OK. You will just never see data in your property.

*Fix:* Triple-check the Measurement ID in your snippet matches the one shown in Admin → Data Streams → your stream. They must be character-for-character identical, including the `G-` prefix.

---

## Terms used

**Event** — The atomic unit of data in GA4. Everything GA4 records is an event: a named interaction with an optional bag of parameters. There is no separate "hit type" hierarchy; a page view, a click, and a purchase are all events.

**Event name** — The string label for an event, such as `page_view`, `session_start`, or `purchase`. Event names are case-sensitive.

**Parameters** — Key-value pairs attached to an event that provide context. For `page_view`, GA4 automatically attaches `page_title`, `page_location`, and `page_referrer`. You can attach custom parameters to any event you send.

**Automatically-collected events** — Events that GA4 fires without any configuration beyond installing the base tag: `page_view`, `session_start`, `first_visit`, and `user_engagement` (among others). These cannot be disabled.

**Enhanced Measurement** — A set of additional events GA4 can collect automatically when enabled on a web data stream: scroll, outbound clicks, site search, video engagement, file downloads. Unlike automatically-collected events, these can be toggled off individually.

**gtag.js** — The JavaScript library Google provides for sending data to GA4 (and other Google products like Google Ads). Loaded via a `<script async src="https://www.googletagmanager.com/gtag/js?id=G-...">` tag.

**Measurement ID** — The unique identifier for a GA4 web data stream, formatted as `G-XXXXXXXXXX`. You include this ID in your gtag.js snippet to route events to the correct property.

**Data stream** — A configured channel inside a GA4 property that receives events from a specific source: web, iOS app, or Android app. One property can have multiple data streams. Think of it as the labeled pipe connecting a data source to your property.

**Property** — The top-level GA4 container that holds all your data streams, event definitions, conversion settings, and reports. You create one property per product or entity you want to measure independently.

**Realtime report** — A GA4 report showing events as they arrive, with roughly a few-second delay. Covers approximately the last 30 minutes. Used for immediate validation and testing, not for analysis.

**Session** — A period of user engagement on your site. GA4 starts a new session after 30 minutes of inactivity (configurable). A session produces a `session_start` event and a unique session ID.

**`first_visit`** — An automatically-collected event that fires exactly once per user per browser/device cookie. Marks the user's first session ever.

**`session_start`** — An automatically-collected event that fires at the beginning of each session. A returning user will produce many `session_start` events but only one `first_visit`.

**`page_view`** — An automatically-collected event that fires when a page loads or when the browser history state changes (for single-page apps). Carries the page title, URL, and referrer as parameters.

---

## Going deeper

Now that you have seen events arrive in Realtime, the next natural question is: "Wait, what exactly *is* a session? And how was it different in the old Google Analytics?" That is exactly what **L02 — From Sessions to Events: Unlearning Universal Analytics** addresses. You will map the conceptual shift from UA's "hit type" model to GA4's flat event model and build a translation table that will serve as a reference for the entire rest of this ladder. If you ever catch yourself asking "where is the pageview report?" or "why doesn't GA4 have bounce rate the same way?" — those instincts come from Universal Analytics, and L02 is where you retire them.

One thing to sit with before you move on: notice that the Realtime report does not tell you whether the data is *correct* — only that it is *arriving*. You saw events. But were the right pages tracked? Were the parameters accurate? Did your ad blocker mean only 60% of page views are being captured? These questions are not answerable from the Realtime report alone, and that gap is what the rest of this curriculum is built to close.
