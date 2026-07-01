# From Sessions to Events: Unlearning Universal Analytics
> **The hardest part of GA4 is not the interface — it is evicting the old mental model**: UA taught you to think in sessions built from typed hits; GA4 thinks in a flat stream of named events, and until you swap the model in your head, every report will feel wrong.

**Tier:** Beginner  ·  **Lesson handle:** Write a one-page translation table mapping five UA concepts (pageview, event category/action/label, session, bounce rate, goal) to their GA4 equivalents, with a sentence on what genuinely has no equivalent.

---

## Intuition

Imagine you are a librarian. In the old library (Universal Analytics), books are filed in a rigid system: every item must belong to a **section** (category), then a **shelf** (action), then a **slot** (label). A librarian could always tell you "this is in Science > Biology > Cell Division." Pageviews, events, e-commerce hits, and social hits were all different *types* of items shelved in different wings of the building.

Now the library burned down and a new one opened across the street (GA4). The new library has no wings, no sections, no shelves. There is only **one kind of thing**: a card. Every card has a name printed on the front — `page_view`, `scroll`, `video_start`, `purchase`, `add_to_cart` — and as many sticky notes on the back as you like, each sticky note being a parameter. The card for a page view looks like this:

```
Event name: page_view
sticky: page_location = "https://example.com/pricing"
sticky: page_title = "Pricing"
sticky: page_referrer = "https://google.com"
```

The card for a video play looks like this:

```
Event name: video_start
sticky: video_title = "Product Demo"
sticky: video_percent = 0
sticky: video_provider = "youtube"
```

Same shelf. Same format. No hierarchy. This is the entire conceptual shift. Everything else in this lesson is a consequence of it.

The pain you feel when you open GA4 and cannot find "bounce rate" where you left it, or when your old event with category/action/label has vanished, is not a bug in the interface. It is the old library's filing system colliding with a building that has no filing system. The fix is not to hunt for the old shelf — it is to stop expecting one to exist.

---

## What's actually happening

### The UA hit model

Universal Analytics organized data around **hit types**. When you loaded a page, UA sent a `pageview` hit. When a user clicked a button you had instrumented, UA sent an `event` hit containing three required fields — `eventCategory`, `eventAction` — and one optional field — `eventLabel`. There were also `transaction` hits, `timing` hits, `social` hits, `screenview` hits, and `exception` hits. Each had its own schema. They were fundamentally different kinds of data packets.

UA then grouped hits into **sessions** using a strict clock: a session started when the first hit arrived and ended after 30 minutes of inactivity or at midnight. Campaign changes could also force a new session mid-visit. Every session was stamped with exactly one traffic source — the source at the moment the session opened.

Because UA sessions were the primary unit of analysis, the platform built everything around session-level aggregations. Bounce rate, pages per session, session duration: these are all session-level metrics. The session was king.

### The GA4 event model

GA4 has one hit type: the **event**. A pageview is an event named `page_view`. A scroll to the 90% mark is an event named `scroll`. A click on an external link is an event named `click`. A purchase is an event named `purchase`. There is no separate hit schema for any of these. They are all cards with a name and a bag of parameters.

This means GA4's data structure is deliberately flat. The schema for every event in your entire property is `(event_name, parameter_key, parameter_value, user_id, device_data, timestamp)`. That is it. The BigQuery export — which you will examine in rung 10 — bears this out: there is one table, `events_*`, and every event you have ever sent lives there, regardless of type.

### Sessions in GA4 — still exist, but demoted

GA4 still has sessions, but they are derived, not primary. A session is defined by the automatic `session_start` event, which GA4 fires when a user arrives on a page or opens the app and no session is already active. GA4 assigns that session a `ga_session_id` parameter and a `ga_session_number`. Every subsequent event in that visit carries the same `ga_session_id`, creating the grouping.

Key behavioral changes from UA sessions:

- **No midnight reset.** A UA session that started at 11:55 PM ended at midnight and a new one opened. GA4 sessions do not reset at midnight.
- **No campaign-change reset.** In UA, if a user arrived from organic search, left, and came back from a paid ad within 30 minutes, UA opened a new session and attributed the traffic to the ad. GA4 does not start a new session on campaign change.
- **30-minute inactivity timeout** is the default, same as UA, but it is configurable (check current docs for the upper limit — it is measured in hours, not days).

Because sessions are derived from events rather than the primary container, GA4 can report on users, sessions, and events independently at any granularity. You are not forced to think in sessions.

### Engaged sessions and the death (and return) of bounce rate

UA's bounce rate was: sessions with exactly one hit, divided by all sessions. A user could arrive, read a 3,000-word article for 12 minutes, and leave — UA called that a bounce because no second hit was sent. This was always a flawed metric; it penalized single-page applications and rich content that captured real attention without triggering navigation.

GA4 replaced the concept with **engaged sessions**. A session is engaged if it meets *at least one* of three conditions:

1. Lasted longer than 10 seconds
2. Included at least one key event (conversion)
3. Included at least two pageviews or screenviews

GA4 then surfaces **engagement rate** as the primary quality metric: engaged sessions divided by all sessions. Bounce rate exists in GA4 as the mathematical inverse — sessions that were not engaged divided by all sessions — but it is not calculated the same way as UA bounce rate and the numbers are not comparable. Treat them as different metrics that happen to share a name.

### Goals become Key Events

UA had **Goals**: you configured them in the admin panel with specific destination URLs, session durations, pages per session, or event matches. When a goal was completed, it showed as a conversion in reports.

GA4 replaced Goals with **Key Events** (the terminology shifted officially in March 2024; you may still see the word "conversions" in older tutorials or in the Google Ads integration context). In GA4, *any event can be a key event* — you flip a toggle in the Events table in Admin. There are no destination-URL goals or pages-per-session goals. If you want to track "user reached the /thank-you page," you create an event that fires on that page and mark it as a key event. The concept of a goal as a pre-defined template in the admin panel is gone. What replaces it is covered in detail in rung 7.

### The category/action/label schema — genuinely gone

This is the concept with no clean equivalent, and it is worth being explicit about it.

In UA, events had `eventCategory`, `eventAction`, and `eventLabel`. This was a three-level taxonomy baked into the data model. Analytics teams often used it to impose hierarchy: Category = "Videos", Action = "Play", Label = "Homepage Hero". Reports grouped by category, then drilled into action, then into label.

GA4 has no such fields. The closest equivalent is:

- **Event name** — a flat string, like `video_start`
- **Event parameters** — arbitrary key/value pairs, like `video_title`, `video_percent`, `video_provider`

The three-level taxonomy is replaced by a many-parameter flat bag. You can reconstruct a hierarchy in your event naming convention or parameter naming if you want — but the platform does not enforce or expect one. This is more flexible and also more dangerous: without a naming convention, events from different developers on the same property quickly become incoherent. That governance problem is the subject of rung 10 (the tracking plan).

---

## The workflow (copy this)

This workflow walks you through building the translation table that is this lesson's artifact. Set aside 30 minutes, have your old UA property and your new GA4 property open side by side if possible (if UA is gone, work from memory and documentation).

**Step 1 — List your five UA anchors.**
Write down: Pageview, Event (Category/Action/Label), Session, Bounce Rate, Goal. These are the concepts you are translating.

**Step 2 — For each UA concept, answer three questions:**
- What was the UA mechanism? (What did it measure and how was it stored?)
- What is the GA4 equivalent? (What concept, metric, or feature serves the same role?)
- What changed in practice? (How does the equivalent behave differently from the original?)

**Step 3 — Flag where there is no equivalent.**
For any UA concept that has no clean GA4 equivalent, write one sentence explaining what you do instead. The category/action/label schema falls here.

**Step 4 — Add one "false friend" warning per row.**
A false friend is a term that exists in both systems but means something different. Bounce rate is the obvious one. Session is another — it exists in both but resets on different triggers. Writing these warnings forces you to confront where old intuitions will mislead you.

**Step 5 — Make it physical.**
Print the table or paste it into a notes document you can reach from your browser. You will need it in rungs 3 through 7 every time you sit down to design or audit tracking.

---

## Produce the artifact

Below is the skeleton translation table. Fill in the shaded cells; the unshaded cells are pre-filled as a start. The filled-in version at the bottom shows completed entries — build your own first, then compare.

### Skeleton (fill in the right two columns yourself)

| UA Concept | UA Mechanism | GA4 Equivalent | What Changed / Warning |
|---|---|---|---|
| **Pageview** | Dedicated `pageview` hit type sent by the tracking snippet on each page load | | |
| **Event (Category / Action / Label)** | `event` hit type with three named fields: `eventCategory`, `eventAction`, `eventLabel` | | |
| **Session** | Time-bounded group of hits; resets after 30 min inactivity or at midnight or on new campaign | | |
| **Bounce Rate** | % of sessions with exactly one hit (no second hit sent) | | |
| **Goal** | Admin-configured conversion trigger: destination URL, duration, pages/session, or event match | | |

---

### Completed reference (compare after you fill in the skeleton)

| UA Concept | UA Mechanism | GA4 Equivalent | What Changed / Warning |
|---|---|---|---|
| **Pageview** | Dedicated `pageview` hit type sent by the tracking snippet on each page load | `page_view` **event** — same data, but now it is just another event in the flat stream, not a distinct hit type | False friend warning: GA4 counts page_view events; if you have a SPA that does not trigger navigation events, you must fire `page_view` manually or use history-change triggers. The number looks the same in most reports but the mechanism is different. |
| **Event (Category / Action / Label)** | `event` hit type with three named fields: `eventCategory`, `eventAction`, `eventLabel` | **Event name + event parameters** — a flat name like `video_start` plus arbitrary key/value parameters like `video_title`, `video_percent` | **No equivalent for the three-level taxonomy.** Category/Action/Label do not exist as fields in GA4. If you have reports or dashboards that group by event category, they will break. You must redesign your event schema using parameters. The flexibility gained is real; the migration cost is real. |
| **Session** | Time-bounded group of hits; resets after 30 min inactivity, at midnight, or on new campaign | **Session** — still exists as a derived grouping via the automatic `session_start` event and `ga_session_id` parameter | False friend warning: GA4 sessions do not reset at midnight and do not reset on campaign change. If you compare UA session counts to GA4 session counts for the same date range, they will differ — not because data is wrong, but because they measure different things. |
| **Bounce Rate** | % of sessions with exactly one hit, regardless of time on page | **Engagement Rate** (primary) / Bounce Rate (inverse) — bounce rate in GA4 = sessions that were NOT engaged (< 10 seconds, no key event, < 2 pageviews) | **Not comparable to UA bounce rate.** A 12-minute read on a single page was a bounce in UA; it is not a bounce in GA4. GA4 bounce rates will almost always be lower than UA bounce rates for the same site. Do not draw trend lines across the migration date. |
| **Goal** | Admin-configured conversion trigger: destination URL, event match, duration, or pages/session | **Key Event** (as of March 2024; previously called "conversion" in GA4) — any event can be marked as a key event in the Events admin table | No equivalent for destination-URL goals or pages-per-session goals as admin templates. You must create an event that fires under the desired condition and mark that event as a key event. Counting method (once per session vs. once per event) matters enormously — covered in rung 7. |

---

## Pitfalls

**Pitfall 1: Drawing trend lines across the UA-to-GA4 migration date.**
This is the most common mistake teams make in the first six months after switching. You have a dashboard showing bounce rate for the past 18 months. The line has a dramatic drop on the day GA4 took over. That is not an improvement in user engagement — it is the metric definition changing. Fix: keep UA data and GA4 data in separate charts or clearly labelled data series, never in the same trend line.

**Pitfall 2: Rebuilding UA's category/action/label taxonomy in GA4 parameter names.**
The impulse is understandable — you had a working taxonomy, you want to recreate it. The problem is GA4 is not designed around a three-level hierarchy, and trying to force one often produces events like `button_click` with a parameter called `category = "navigation"` and another called `action = "header"`. This is cargo-culting. The GA4 way is to name the event specifically (`header_nav_click`) and use parameters for context (`link_text`, `link_url`, `section`). Fix: design your event schema around what the event *is* and use parameters for context, not for hierarchy.

**Pitfall 3: Assuming UA session counts equal GA4 session counts.**
They will not. The midnight reset, campaign-change reset, and hit-type counting all differ. Teams that compare "sessions this month" between UA historical data and GA4 current data and call the difference a data quality problem are misdiagnosing. Fix: when explaining a session count discrepancy to a stakeholder, lead with "these are different metrics that share a name" before diving into specifics.

**Pitfall 4: Treating Key Events as a direct drop-in for Goals.**
Goals had multiple trigger types — destination, duration, pages/session, event. Key Events only cover the event trigger. If you had duration or pages-per-session goals in UA, they have no automatic equivalent. Fix: audit your UA Goals list before concluding that your GA4 Key Events capture the same conversions. You may need to create new events that detect the old goal conditions (e.g., a timer event that fires after N seconds of engagement).

**Pitfall 5: Expecting GA4 to have a "Behavior" or "Events" report that looks like UA.**
UA had a dedicated Events > Overview report where you drilled down by Category > Action > Label. GA4 has an Events report that shows event names as a flat list, and the parameters within each event are not surfaced there directly — they appear in custom reports or Explorations. Fix: build a custom report or Exploration (covered in rung 9) for the specific event + parameter breakdown you need. Accept that the canned reports are not a replacement for UA's category drill-down.

**Pitfall 6: Ignoring the "no midnight reset" session behavior when building cohort analyses.**
If you are analyzing user behavior within sessions that span midnight — rare but it happens on apps — your session counts for a given calendar day may look odd compared to UA. A single long session that straddles midnight now belongs to the day it started, not split across two days. Fix: know this behavior exists; for most sites it is a rounding-error issue, but for apps with overnight usage it can be material.

---

## Terms used

**Hit type** — in Universal Analytics, the distinct packet types the tracking snippet could send: `pageview`, `event`, `transaction`, `timing`, `social`, `exception`, `screenview`. Each had its own required fields. GA4 eliminated hit types; everything is an event.

**Event model** — the data model underlying an analytics platform's raw data. UA's event model was hierarchical (hit types inside sessions). GA4's event model is flat (named events with parameters).

**Session** — a group of user interactions on your site within a contiguous time window. In both UA and GA4 a session starts on first interaction and ends after 30 minutes of inactivity by default. The key difference is that GA4 sessions do not reset at midnight or on campaign change.

**session_start** — the automatic GA4 event fired when a new session begins. GA4 uses this event to assign a `ga_session_id` and `ga_session_number` parameter to all subsequent events in that session.

**ga_session_id** — a parameter GA4 attaches to every event to identify which session it belongs to. This is how GA4 groups events into sessions despite having no formal session container in the data model.

**Engaged session** — a GA4 session that meets at least one of: (1) lasted longer than 10 seconds, (2) included at least one key event, (3) included at least two pageviews or screenviews.

**Engagement rate** — GA4's primary session-quality metric: engaged sessions divided by all sessions. The primary replacement for UA's bounce rate.

**Bounce rate (GA4)** — the inverse of engagement rate: sessions that were not engaged divided by all sessions. Exists in GA4 but is defined differently from UA bounce rate and cannot be compared to it across the migration date.

**eventCategory / eventAction / eventLabel** — the three named fields required (category, action) or optional (label) on UA event hits. These fields do not exist in GA4.

**Event parameters** — in GA4, arbitrary key/value pairs attached to an event that provide context about the event. They replace the role that category/action/label played in UA, but without the enforced three-level hierarchy.

**Key Event** — GA4's term (since March 2024) for an event that has been designated as a conversion signal for the property. You mark any event as a key event in the Admin > Events table. Replaces the UA Goals concept; has no direct equivalent to UA's destination-URL or pages-per-session goal types.

**Goal (UA)** — a conversion trigger configured in UA Admin. Could be triggered by a destination URL match, a session duration threshold, a pages-per-session threshold, or an event match. Goals have no direct successor in GA4; only the event-match type has an equivalent in Key Events.

**False friend** — a term that exists in both UA and GA4 (e.g., "session," "bounce rate") but means something different in each, creating the risk that analysts apply old interpretations to new data.

---

## Going deeper

You now have the map between the two worlds. The logical next question is: if everything is an event, what exactly is an event made of? You named it in the translation table — an event name and a bag of parameters — but you have not yet seen all the ways GA4 populates that bag for you automatically versus the ways you must fill it yourself.

That is rung 3: **Events and Parameters: The Atomic Unit**. It takes the flat event model you now understand and adds precision: which parameters GA4 collects automatically, how the four event categories (automatically collected, enhanced measurement, recommended, custom) differ, and how to fire your first deliberate custom event. The translation table you produced here becomes your reference when you hit the first design question in rung 3: "if category/action/label are gone, what do I put in the parameters bag?"
