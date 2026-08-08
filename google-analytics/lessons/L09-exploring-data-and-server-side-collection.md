# L09 — Exploring Data and Sending It Server-Side
> **Move beyond canned reports**: Ad-hoc exploration, honest limits, and server-side collection via the Measurement Protocol.

**Tier:** Expert  ·  **Lesson handle:** Build a funnel exploration for a multi-step flow, segment it by a custom dimension, then send one event via the Measurement Protocol from a script and confirm it joins the same user's session.

---

## Intuition

Imagine a newspaper that publishes a pre-set front page every morning — a fixed layout of the most important stories. That is GA4's standard Reports section: fast, reliable, optimized for common questions. But sometimes you need to dig deeper. You want to lay the raw articles out on a table, reorder them by whatever you feel like, cut some out, stack them differently. That is what Explorations give you.

The analogy breaks down in one important place: this newspaper can lie to you by accident. If the pile of articles is enormous, the newspaper secretly hands you a representative sample and calls it the full pile. The headline numbers look precise — down to the unit — but they are projections, not counts. Knowing when that substitution has happened, and exactly how much it distorts what you are reading, is the central skill of expert-level GA4 analysis.

The second half of this lesson is about a different kind of lie: the assumption that every meaningful event originates in a browser. A subscription renewal fires on your payment processor's server at 3 a.m. A refund is issued by a customer-service agent in your back office. A fraud-flag fires on a webhook from your fraud-detection vendor. None of these things happen in a browser. If you only collect client-side, these events are invisible. The Measurement Protocol is the answer: an HTTP endpoint you can POST to from anywhere — a Python script, a Node.js webhook handler, a cron job — and have the event join the same user's session in GA4 as if it had been fired from the page.

Put both together and you have moved from reading GA4 to reasoning about it critically.

---

## What's Actually Happening

### The Explorations Module

Explorations live in the left nav under **Explore**. They are completely separate from the Reports section. The data comes from the same underlying store, but the query engine is different — it is purpose-built for ad-hoc slice-and-dice rather than fast, cached aggregation.

There are six exploration types you should know:

| Type | What it answers |
|---|---|
| Free-form | "Give me a pivot table of any dimensions and metrics I choose." |
| Funnel | "What fraction of users complete each step of a defined sequence?" |
| Path | "After event X, what do users do next (or just before)?" |
| Segment overlap | "How many users belong to both segment A and segment B?" |
| User | "Show me the individual event stream of a single user." |
| Cohort | "How do groups of users who started at different times retain over time?" |

This lesson focuses on the **Funnel exploration** because it most directly exposes the sampling and segmentation mechanics that matter at expert level.

### How a Funnel Exploration Works

A funnel is a sequence of steps you define. Each step is an event — or a combination of event name plus parameter conditions. GA4 evaluates whether a user triggered step 1, then step 2, and so on, optionally within a time constraint you choose (e.g., "all steps must occur within the same session" or "within 30 days").

Two funnel types exist:

- **Open funnel**: Users can enter at any step. If someone completed step 3 without completing step 1, they still appear in the step-3 count. Useful for flows where entry point varies.
- **Closed funnel**: Users must complete steps in order. They are excluded if they skipped any step. Useful for linear checkout or onboarding flows where skipping a step is impossible by design.

### Segments in Explorations

Segments in Explorations are more powerful than the Comparisons in standard Reports. You can build three kinds:

- **User segments**: Include or exclude entire users based on any behavior at any point in time.
- **Session segments**: Include or exclude entire sessions based on what happened within that session.
- **Event segments**: Include or exclude individual events.

Critically, you can apply multiple segments side-by-side in a single funnel. This lets you answer questions like "Does the checkout funnel differ between users who arrived via paid search and users who arrived via organic?" without leaving the interface.

Segments in Explorations are scoped to that exploration — they are not the same as the Audiences you build in the Configure section. A segment you define here lives only here.

### Sampling: When GA4 Lies to You By Accident

This is the most important concept in this half of the lesson. GA4 processes a query in Explorations against event data. When the number of events that need to be scanned exceeds the property's quota for a single exploration query, GA4 takes a random sample of sessions, runs the query on the sample, and then extrapolates the result to the full population.

The current limit for standard (free) properties is approximately **10 million events per query**. GA4 360 raises this dramatically — check current Google documentation for the precise figure because it changes. When you exceed this, GA4 samples.

How do you know if sampling has kicked in? Look at the **data quality icon** in the top-right corner of an exploration:

- **Green shield / checkmark**: No sampling. The numbers are exact counts.
- **Yellow / orange icon**: Sampling has applied. The number shown is an extrapolation.

When you see the yellow icon, click it. GA4 will tell you what fraction of sessions were sampled (e.g., "based on 34.7% of sessions for this property"). If the sample fraction is high (80%+ of sessions), the extrapolation is likely close. If it is low (10–15%), the numbers could be substantially wrong — especially for low-frequency events or narrow date ranges.

**How to reduce sampling:**
- Narrow the date range. Sampling is triggered by the event count in the query window, so a shorter window often eliminates it.
- Narrow your segment. A tightly defined user segment that reduces the qualifying population can drop the event count below the threshold.
- Use BigQuery Export (the subject of L10) for queries that must be both large and exact.

### Cardinality and the (other) Row

You learned about `(other)` in standard reports in L06. The behavior is slightly different in Explorations. Explorations are **not** subject to the same cardinality bucketing as standard reports — they can show up to 2 million rows per day. But when a dimension has an extremely large number of unique values, low-volume values can still be grouped. This is a separate mechanism from standard-report cardinality and tends to be less aggressive, but it is not zero.

The practical implication: if you are slicing a funnel by a dimension with thousands of unique values (like a URL path on a high-traffic site), some long-tail values will disappear into a bucket. For any dimension you plan to use as a funnel breakout, keep cardinality bounded. A `plan_tier` custom dimension with four values (`free`, `starter`, `pro`, `enterprise`) is safe. A dimension holding raw product SKUs from a catalog of 50,000 items is not.

### Reporting Identity and Its Effect on Explorations

Reporting Identity controls how GA4 stitches together cross-device, cross-session behavior. It is a property-level setting you find under **Admin → Property Settings → Reporting Identity**. There are three modes:

| Mode | How identity is resolved |
|---|---|
| **Blended** | Uses User ID → Google Signals → Device ID → Modeling (fills gaps with statistical inference). Gives the highest apparent user count accuracy and the best cross-device picture, but some users are modeled in, not observed. |
| **Observed** | Uses User ID → Google Signals → Device ID, but without modeling. Only directly observed signals. No inferred stitching. |
| **Device-based** | Uses only the device/cookie ID (client_id). Ignores User ID and Google Signals entirely. Closest to how old Universal Analytics worked. |

This setting affects de-duplication: if the same human used two devices and their two device-IDs both fired the same conversion, Blended mode may correctly count them as one user; Device-based mode counts them as two.

For exploration analysis, the mode you are in determines which "user" is being counted when you build user-scoped segments and metrics. If you are comparing user counts across a funnel and you switch Reporting Identity, the numbers will change — not because the underlying events changed but because the identity graph changed. This is a source of confusion when analysts on the same team are working under different expectations.

A key rule: **if you are sending User ID via the Measurement Protocol (see the second half of this lesson), the Observed and Blended modes will stitch that server-side user to the same user's client-side events, provided the User IDs match**. Device-based mode ignores User ID and will not stitch them.

### The Measurement Protocol: Server-Side Event Collection

The Measurement Protocol (MP) is a raw HTTP API. You send a `POST` request to Google's collection endpoint, and if the request is valid, the event lands in your GA4 property. There is no browser, no JavaScript SDK, no GTM. It is just an HTTP call.

**The endpoint:**
```
POST https://www.google-analytics.com/mp/collect
  ?measurement_id=G-XXXXXXXXXX
  &api_secret=YOUR_API_SECRET
```

For validation (testing before going live), use the debug endpoint:
```
POST https://www.google-analytics.com/debug/mp/collect
  ?measurement_id=G-XXXXXXXXXX
  &api_secret=YOUR_API_SECRET
```

The debug endpoint returns a JSON response telling you whether the payload is valid and what validation errors exist, without recording anything in your property. This is your DebugView equivalent for server-side events.

**Creating the API secret:**
1. Go to Admin → Data Streams → (your stream) → Measurement Protocol API secrets.
2. Click **Create** and give it a nickname (e.g., `server-subscription-events`).
3. Copy the secret value. Treat it like a password — it is the only authorization mechanism for the MP. Anyone who has it can write arbitrary events into your property.

**The minimum valid payload:**
```json
{
  "client_id": "1712345678.1698765432",
  "events": [
    {
      "name": "subscription_renewed",
      "params": {
        "plan": "pro",
        "renewal_month": 3
      }
    }
  ]
}
```

`client_id` is required. It is the GA4 cookie value — the `_ga` cookie that the browser set when the user first visited your site. The format is typically two numeric segments separated by a period (the old GA1.2 cookie format), though GA4 accepts any non-empty string. If you capture and store the `client_id` server-side at session start, you can use it later in a webhook or background job.

### Stitching Server-Side Events to a Real User's Session

Sending a valid `client_id` tells GA4 which device (or device-cookie) this event belongs to. But by itself, a late-arriving server-side event may appear as a separate session with `(not set)` attribution — because GA4 does not know which session on that device this event belongs to.

To stitch the event into the correct session, send `session_id` as an event parameter:

```json
{
  "client_id": "1712345678.1698765432",
  "events": [
    {
      "name": "subscription_renewed",
      "params": {
        "session_id": "1712349000",
        "plan": "pro",
        "renewal_month": 3
      }
    }
  ]
}
```

The `session_id` is the Unix timestamp (in seconds) of when the session started on the client side. GA4 exposes this in the `ga_session_id` event parameter that is automatically sent with every client-side event. You read it at session start and persist it alongside the `client_id`.

You can optionally also send `user_id` at the top level of the payload to use the same authenticated-user identity as your client-side events:

```json
{
  "client_id": "1712345678.1698765432",
  "user_id": "user_abc_123",
  "events": [...]
}
```

When Reporting Identity is set to Blended or Observed, GA4 uses the `user_id` to link this event to the same user as all other events from that authenticated user, even if the `client_id` does not match (e.g., the user switched devices).

```mermaid
sequenceDiagram
    participant Browser
    participant GA4 as GA4 Property
    participant Backend as Your Server
    participant MP as Measurement Protocol

    Browser->>GA4: client-side events carry client_id + ga_session_id
    Browser->>Backend: persist client_id and session_id for this user
    Backend->>MP: POST /mp/collect with same client_id + session_id
    MP->>GA4: server event joins the existing session
```
*The client_id and session_id captured in the browser are the only thread that lets a server-fired event land in the same session as everything else the user did.*

### Preventing Double-Counting

The most common MP mistake is sending an event server-side that is also fired client-side — and having both arrive. GA4 does have a deduplication mechanism based on an internal event fingerprint, but it is not reliable across client-side and server-side events because the fingerprints are generated differently.

The safe approach: **choose one source per event type and stick to it**. For events that originate in the browser (button clicks, page views, form submissions), fire them client-side. For events that originate on your server (payment confirmed, subscription renewed, refund issued, fraud flagged), fire them server-side and do not replicate them in your browser tags.

If you are migrating an event from client-side to server-side, delete the client-side tag in GTM at the same time you deploy the server-side MP call. Never run both in parallel for the same event.

---

## The Workflow (copy this)

### Part A: Build and Segment a Funnel Exploration

1. **Open Explorations.** In GA4, click **Explore** in the left nav. Click the **Blank** canvas (or start from the **Funnel exploration** template).

2. **Set the date range.** Use a range where you expect enough data to see funnel drop-off. Start with the last 28 days. Watch the data quality icon — if you see a yellow indicator, narrow the range until it turns green.

3. **Define your funnel steps.** In the Variables panel on the left, look for the Steps section. Click the pencil icon. Add steps for your multi-step flow, for example:
   - Step 1: Event name equals `page_view` AND `page_path` equals `/pricing`
   - Step 2: Event name equals `begin_checkout`
   - Step 3: Event name equals `add_payment_info`
   - Step 4: Event name equals `purchase`

   Choose **Closed funnel** if users cannot skip steps (a linear checkout). Choose **Open funnel** if users can enter at different points.

4. **Add a segment breakout.** In the Variables panel, click the **+** next to Segments. Build a user segment:
   - Segment A: Users where `plan_tier` (your custom dimension from L06) equals `free`
   - Segment B: Users where `plan_tier` equals `pro`

   Drag both segments into the **Segment Comparisons** area in the Tab Settings panel. The funnel will now show side-by-side bars for each segment.

5. **Inspect the data quality icon.** In the top-right of the exploration canvas. Green = proceed with confidence. Yellow = note the sample fraction and decide whether the result is precise enough for your purpose.

6. **Read the funnel.** For each step, note:
   - The absolute user count
   - The completion rate from the previous step (step-by-step rate)
   - The overall completion rate from step 1
   - Whether the two segments behave differently at the same drop-off points

7. **Save the exploration.** Click the exploration name at the top and give it a descriptive title (e.g., "Checkout funnel — free vs. pro — 28d"). Explorations are saved per user, not shared by default. To share, use the sharing icon, but note that anyone you share with can see the full exploration including any user-level data it surfaces.

### Part B: Send a Server-Side Event via the Measurement Protocol

1. **Create an API secret.** Admin → Data Streams → your web stream → Measurement Protocol API secrets → Create. Name it something descriptive. Copy the secret value.

2. **Capture client_id and session_id in the browser.** Somewhere early in the user session, read these values from the gtag data layer and persist them (in your database, in a cookie you read server-side, or in localStorage synced to your backend):

   ```javascript
   // In your browser code, after gtag loads
   gtag('get', 'G-XXXXXXXXXX', 'client_id', (clientId) => {
     // Persist clientId for this user — send it to your server
     // or store it where your backend can read it
     fetch('/api/store-ga-ids', {
       method: 'POST',
       body: JSON.stringify({ client_id: clientId })
     });
   });

   // Capture session_id from the ga_session_id event parameter
   // or by reading the _ga_XXXXXXXX cookie directly
   ```

3. **Write a minimal server-side script.** Here is a Python example:

   ```python
   import requests
   import json
   import time

   MEASUREMENT_ID = "G-XXXXXXXXXX"
   API_SECRET     = "your_api_secret_here"

   # Values retrieved from your database for the specific user
   client_id  = "1712345678.1698765432"   # from _ga cookie
   session_id = "1712349000"               # from ga_session_id param
   user_id    = "user_abc_123"             # your internal user ID

   payload = {
       "client_id": client_id,
       "user_id":   user_id,
       "events": [
           {
               "name": "subscription_renewed",
               "params": {
                   "session_id":     session_id,
                   "plan":           "pro",
                   "renewal_month":  3,
                   "engagement_time_msec": "1"
               }
           }
       ]
   }

   # --- STEP 1: Validate first ---
   debug_url = (
       f"https://www.google-analytics.com/debug/mp/collect"
       f"?measurement_id={MEASUREMENT_ID}&api_secret={API_SECRET}"
   )
   resp = requests.post(debug_url, json=payload)
   print("Validation response:", json.dumps(resp.json(), indent=2))

   # --- STEP 2: Send for real only after validation passes ---
   # production_url = (
   #     f"https://www.google-analytics.com/mp/collect"
   #     f"?measurement_id={MEASUREMENT_ID}&api_secret={API_SECRET}"
   # )
   # requests.post(production_url, json=payload)
   ```

   Note the `engagement_time_msec` parameter. GA4 uses this to determine whether a session was "engaged." Server-side events without it may not contribute to engagement metrics.

4. **Run the validation call.** Check the response from `/debug/mp/collect`. A valid payload returns an empty `validationMessages` array. Common errors at this stage:
   - `VALUE_INVALID`: a parameter value is the wrong type (e.g., a number sent as a string when GA4 expects a number, or vice versa)
   - `NAME_RESERVED`: you used a reserved event name
   - `NAME_INVALID`: the event name contains disallowed characters (spaces, leading digits, etc.)

5. **Once validation passes, switch to the production endpoint** (uncomment the production block, comment the debug block). Run the script.

6. **Confirm in GA4 Realtime.** Open GA4, go to Reports → Realtime. Look for your event in the Event count table. If you sent a valid `client_id`, the event should appear attributed to the same user and — if you sent a matching `session_id` — within the same session.

7. **Confirm in DebugView.** If you add `"debug_mode": 1` to the event params, the event will also appear in DebugView (Admin → DebugView), making it easier to inspect all parameters.

8. **Check Reporting Identity.** Go to Admin → Property Settings → Reporting Identity. Confirm it is set to Blended or Observed if you want `user_id` stitching to work. Device-based mode will ignore the `user_id` and may show the event as a separate user.

---

## Produce the Artifact

### Artifact A: Funnel Exploration (in GA4 UI)

Fill in this template with your own flow:

```
Exploration name: [Flow name] — [Segment A] vs [Segment B] — [date range]

Funnel type:  [ ] Open   [ ] Closed

Steps:
  1. [Event name + parameter condition]
  2. [Event name + parameter condition]
  3. [Event name + parameter condition]
  4. [Event name + parameter condition]

Segments applied:
  Segment A: users where [custom dimension] = [value A]
  Segment B: users where [custom dimension] = [value B]

Data quality: [ ] Green (unsampled)  [ ] Yellow — sample fraction: ____%

Findings:
  - Biggest drop-off step overall: Step ___ → Step ___  (___ % completion)
  - Biggest difference between segments: Step ___ → Step ___
    Segment A: ____%    Segment B: ____%
  - Conclusion: [one sentence on what this tells you about user behavior]
```

### Artifact B: Measurement Protocol Validation Record

```
Date: ____________
Property: G-__________
API secret nickname: ____________

Event sent: ____________
client_id used: ____________
session_id used: ____________
user_id used: ____________

Validation result (/debug/mp/collect):
  [ ] No validation errors
  [ ] Errors found: ________________________________

Confirmed in Realtime: [ ] Yes  [ ] No
Confirmed in DebugView: [ ] Yes  [ ] No
Attribution stitched to correct user: [ ] Yes  [ ] No / Not applicable

Notes: _________________________________________________
```

---

## Pitfalls

**1. Trusting a sampled exploration as if it were exact.**
The number `14,302 users` in a sampled exploration does not mean exactly 14,302 users. It means GA4 sampled some fraction of sessions and extrapolated. Before sharing any exploration result with a stakeholder, check the data quality icon. If it is yellow, state the sample fraction in your report ("based on approx. 40% of sessions") or narrow the date range to eliminate sampling.

*Fix:* Shorten the date range, tighten the segment, or use BigQuery Export for precision at scale.

**2. Using an open funnel when you mean closed — or vice versa.**
Open funnels can show step-2 counts that are *higher* than step-1 counts because users who skipped step 1 are counted in step 2. This looks like a bug but is expected behavior. It just means the funnel has multiple entry points in practice.

*Fix:* Think carefully about whether your flow is genuinely linear. If seeing step 3 without step 1 is impossible in your product, use a closed funnel. If you are studying a content journey where users can arrive at any step via search, use open.

**3. Sending an MP event without session_id.**
GA4 will create a new, separate session for the event, attribute it to `(direct) / (none)`, and show `(not set)` for almost every dimension that depends on session context. The event lands in the property but tells you almost nothing about the user's context.

*Fix:* Always capture and store `session_id` (the `ga_session_id` parameter value from a client-side event, or the `_ga_XXXXXXXX` session cookie) at the time the user's session begins, and pass it as an event parameter in every MP call for that session.

**4. Double-counting by firing the same event client-side and server-side.**
GA4's built-in deduplication does not reliably catch cross-source duplicates. If `purchase` fires from GTM on the confirmation page AND your backend sends it via MP when the payment processor confirms, you get two `purchase` events.

*Fix:* Own each event type at exactly one layer. Move purchase confirmation to server-side MP and remove the GTM trigger. Or keep it client-side and do not add an MP duplicate. Audit your tracking plan (the L10 artifact) to mark which layer owns which event.

**5. Exposing the API secret.**
The Measurement Protocol has no concept of a domain whitelist or browser origin check. Anyone with your `api_secret` and `measurement_id` can write arbitrary events into your property. If you accidentally commit the secret to a public repo or log it somewhere accessible, your data is poisoned.

*Fix:* Treat the API secret like a database password. Store it in an environment variable or a secrets manager. Rotate it (create a new secret in GA4 and update your env var) if you suspect it has been exposed. Never include it in client-side JavaScript.

**6. Interpreting Reporting Identity changes as data changes.**
If someone switches the property's Reporting Identity from Device-based to Blended, every Exploration that shows user counts will change — even for historical date ranges. The underlying events did not change, but the user-stitching graph did.

*Fix:* Document your Reporting Identity setting in your tracking plan. If you change it, annotate the change date. When comparing metrics over time that straddles an identity-setting change, treat the two periods as methodologically different.

**7. Confusing Exploration segments with Audiences.**
Exploration segments exist only inside the exploration you created them in. They do not appear in the Audiences section, cannot be used in other explorations by default, and do not trigger audience-based remarketing.

*Fix:* If you want a segment to be reusable across explorations or to trigger audience actions, build it as an Audience in Configure → Audiences, then reference it as a segment when building explorations (GA4 allows you to import Audiences as segments).

**8. The exploration expiration you didn't expect.**
Explorations are not permanent by default. GA4 deletes explorations that have not been viewed or edited after a certain period (check current Google documentation for the exact retention window — it has changed over time). An exploration you built three months ago for an important quarterly review may be gone.

*Fix:* Export the exploration as a PDF or CSV after finalizing it for any report that needs to be preserved. Treat explorations as scratch work and export the conclusions, not the exploration itself, as your deliverable.

---

## Terms Used

**Exploration**
A report type in GA4 that lets you define custom dimensions, metrics, date ranges, segments, and visualization types in an ad-hoc canvas. Separate from the standard Reports section.

**Funnel exploration**
An exploration type that evaluates what fraction of users completed each step in a sequence you define. Can be open (any entry point) or closed (must start at step 1).

**Open funnel**
A funnel where users can enter at any step. Step counts are independent — a user appears in step 3 whether or not they completed step 1.

**Closed funnel**
A funnel where users must complete steps in order from step 1. A user who skips step 1 is excluded entirely.

**Sampling**
When the number of events in a query exceeds GA4's per-query threshold, GA4 evaluates a random subset of sessions and extrapolates the result. Sampled results are estimates, not exact counts. Indicated by the yellow data quality icon.

**Data quality icon**
A shield icon in the top-right of an Exploration. Green = unsampled / exact. Yellow/orange = sampled or otherwise impaired. Click it to see details.

**Cardinality (in Explorations)**
The number of unique values a dimension takes. Very high-cardinality dimensions can cause low-volume values to be collapsed into a bucket in both standard reports and (less aggressively) explorations.

**Reporting Identity**
A property-level setting controlling how GA4 stitches events from different devices and sessions into a single "user." Modes: Blended (most stitching, includes modeling), Observed (stitching without modeling), Device-based (cookie only, no cross-device).

**Measurement Protocol (MP)**
GA4's raw HTTP collection API. Accepts POST requests from any environment — servers, scripts, IoT devices — and records events in the property as if they were client-side events.

**API secret**
An alphanumeric credential you create in GA4 Admin that authorizes Measurement Protocol requests to your property. Required as a query parameter on every MP request.

**client_id**
A unique identifier for a browser/device instance. In a browser context, stored in the `_ga` cookie. Must be passed in every MP request as the primary identity anchor.

**session_id**
The Unix timestamp (in seconds) of the session's start time. Stored in the `_ga_XXXXXXXX` cookie or accessible via the `ga_session_id` event parameter. Passing this in an MP event stitches the event to the correct session and its attribution.

**user_id**
Your application's internal identifier for an authenticated user. Can be sent client-side and server-side. When Reporting Identity is Blended or Observed, GA4 uses it to link cross-device and cross-session events to a single user.

**Debug endpoint**
`/debug/mp/collect` — the validation version of the MP endpoint. Returns a JSON validation report without writing any data to your property. Use it to confirm a payload is valid before switching to the production endpoint.

**engagement_time_msec**
An event parameter that tells GA4 how long (in milliseconds) the user was engaged during the event. Server-side MP events need at least a nominal value (e.g., `"1"`) to contribute to engagement metrics and session quality signals.

**Double-counting**
The result of sending the same logical event via both client-side and server-side collection. GA4's deduplication is not reliable across sources, so both events are recorded separately.

**Path exploration**
An exploration type that shows, given a starting event, what events users triggered next — or working backwards, what events preceded a chosen endpoint.

**Segment overlap exploration**
An exploration type that renders a Venn diagram of two or three user segments, showing how many users belong to each combination.

---

## Going Deeper

**On Explorations:**
- Read the official GA4 Explorations documentation carefully for the current list of limitations (row limits, date range limits, number of segments per exploration). Google updates these periodically.
- Practice path explorations to find unexpected navigation patterns — they often surface UX problems that funnel explorations miss because they assume you already know what the steps are.
- Try a segment overlap exploration to understand how much your "paid traffic" and "mobile users" segments overlap. Surprising answers here often explain why single-dimension analyses produce contradictory conclusions.

**On the Measurement Protocol:**
- Read the official Measurement Protocol reference at `developers.google.com/analytics/devguides/collection/protocol/ga4/reference` for the complete parameter list and current limitations (e.g., maximum events per request, reserved event names, and parameter name rules).
- Study the changelog at `developers.google.com/analytics/devguides/collection/protocol/ga4/changelog` — the MP has been updated meaningfully over time, including the February 2026 update that added support for cookie-format `client_id` and `session_id` values.
- Investigate server-side GTM as an alternative to raw MP calls for high-volume use cases. Server-side GTM runs in a container on your server, receives client requests, and can forward them to GA4's MP endpoint — giving you tag-manager-style flexibility for server-side events without writing raw HTTP calls for every event type.

**Bridge to L10:**
Everything you have done in Explorations and the Measurement Protocol is ultimately built on raw event rows stored in BigQuery — the subject of L10. The sampling that distorts large explorations does not exist in BigQuery; the `(other)` that hides long-tail values does not exist in BigQuery; the Reporting Identity stitching that changes your user counts can be reconstructed manually in SQL. L10 is where you stop trusting GA4 to aggregate for you and start operating on the ground truth yourself.
