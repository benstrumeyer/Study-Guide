# Key Events (Conversions) and Where Credit Goes
> **Promotion with accountability**: turning a raw event into a trustworthy business metric by choosing a counting method and understanding which channel earned the credit.

**Tier:** Advanced  ·  **Lesson handle:** Promote one event to a key event, choose its counting method deliberately, and write a short rationale connecting the event definition to the business question it answers — plus how it would surface in attribution reports.

---

## Intuition

Imagine a store with a single tally counter at the exit. Every time a customer walks out the door, someone clicks it. At the end of the day you have a number — but is it useful? It depends on what you agreed the click means.

Did you click once per customer, or once per bag? If a customer came back twice in a day, did you click twice? And when you look at the tally at the end of the month and ask "which marketing flyer brought these customers in?" — was it the flyer they saw three weeks ago, or the one they saw yesterday?

**Key events in GA4 are that tally counter.** Marking an event as a key event is a declaration: "this thing matters enough to count, report on, and potentially optimize ad spend toward." But the declaration is only half the work. You also have to decide:

1. **What counts as one click** (the counting method).
2. **Which flyer gets credit** (the attribution model).

Get either decision wrong and your number is technically real but analytically worthless. You'll be optimizing toward a metric that doesn't map to the business outcome you actually care about.

The analogy extends one step further: GA4 and Google Ads both have a "conversions" column, but they are not the same tally counter. They can use different counting rules, different attribution windows, and different attribution models. When they diverge, most teams assume one platform is broken — usually neither is, they're just answering different questions.

This lesson makes all of that concrete so you can make deliberate choices rather than accepting defaults that may not fit your situation.

---

## What's actually happening

### The rename: "Conversions" became "Key Events" in March 2024

In March 2024, Google renamed what GA4 previously called "Conversions" to **Key Events** inside the GA4 interface. The word "Conversions" was reserved exclusively for the Google Ads platform, where it already carried specific bidding and optimization implications.

This wasn't just cosmetic. The rename acknowledged a real conceptual split that had been confusing practitioners for years:

- A **key event** in GA4 is an analytical designation — it flags an event as business-important for reporting and exploration.
- A **conversion** in Google Ads is an optimization signal — it instructs the bidding algorithm to maximize occurrences of that action.

The measurement logic and historical data were untouched by the rename. If you had "purchase" marked as a conversion before March 2024, it became "purchase" marked as a key event afterward with all historical reporting intact.

**Practical implication:** When you read older documentation, blog posts from before mid-2024, or talk to colleagues with Universal Analytics muscle memory, "conversion" often means what GA4 now calls a "key event." Translate accordingly.

### How you mark an event as a key event

In the GA4 interface: **Admin → Data display → Events**. Find the event row and toggle the "Mark as key event" switch. The toggle propagates to reports within 24–48 hours for historical data; new events start appearing in the Key Events reports after the next session in which they fire.

You can also create key events from scratch in that same interface if you want to promote a standard collected event (like `scroll` or `click`) that you haven't customized — but in practice, promoting a well-defined custom event you built in Lessons 3–5 is the cleaner path.

There is a limit on how many key events a property can have — check current GA4 documentation for the exact figure, as it has changed over time. In most standard properties it is in the range of a few dozen, which is more than enough for any well-governed tracking plan.

### Counting methods: Once per event vs. once per session

Every key event has a **counting method** that controls how GA4 increments the key event count:

**Once per event** (default for new key events):
GA4 counts the key event every single time the underlying event fires within a session. If a user completes three purchases in one session, you get three key event counts. This is appropriate when each occurrence has independent business value — revenue-generating transactions almost always belong here.

**Once per session** (default for key events migrated from Universal Analytics goals):
GA4 counts the key event at most once per session, regardless of how many times the underlying event fires. If that same user completes three purchases in one session, you get one key event count. This matches UA's old goal counting behavior and is appropriate when you care about "did this session result in the desired behavior at all" rather than "how many times did it happen."

You can change the counting method at any time. The change applies going forward — historical data is not recalculated.

**The silent danger:** GA4 does not remind you which counting method is in effect when you look at a report. A "key events" number of 4,200 could mean 4,200 individual purchases, or it could mean 4,200 sessions that happened to contain at least one purchase, depending on which toggle you set months ago. This is one reason the artifact of this lesson — the written rationale — matters: it creates institutional memory about what the number actually represents.

### Key event rate: session scope vs. user scope

GA4 exposes two rate metrics that use the same underlying key event data but answer different questions:

**Session key event rate**: The percentage of sessions that included at least one instance of the key event. Denominator is total sessions. This is a session-scoped metric — even if you chose "once per event" as your counting method, this rate still only asks "did this session contain the event at all?" Think of it as the efficiency of a session at producing a desired outcome.

**User key event rate**: The percentage of users who triggered the key event at least once (across any number of sessions within the reporting period). Denominator is total users. This answers: "out of all the people who showed up, what fraction did the thing we wanted?"

These two rates often diverge significantly. For a SaaS trial signup, the user key event rate might be 8% (8 of 100 users ever signed up a trial) while the session key event rate is 3% (only 3 of 100 sessions contained the signup — because most users who do sign up needed multiple sessions to get there). Both numbers are useful; neither is "wrong." The mistake is using one when you meant the other, or not knowing which you're looking at.

### Attribution: which touchpoint gets credit

When a key event fires, GA4 asks a backwards-looking question: **which prior touchpoints deserve credit for this conversion?** Attribution is the system that answers it.

The key concepts:

**Attribution model**: The rule for distributing credit across touchpoints. GA4 currently supports:
- **Data-driven attribution (DDA)**: The default. A machine learning model trained on your actual conversion paths assigns fractional credit to each touchpoint based on its measured contribution. Requires a minimum volume of conversions to function — roughly 400 conversions per key event per month is the documented threshold. Check current GA4 docs for the exact requirement, as thresholds can be updated. Crucially, if your property falls below this threshold, GA4 silently falls back to last-click without notifying you in the interface.
- **Last click (Google paid channels)**: All credit to the last Google paid channel touchpoint before the conversion. Non-Google touchpoints are ignored.
- **Last click (all channels)**: All credit to the last touchpoint before the conversion, regardless of channel. This is the simple, auditable baseline.
- **First click**: All credit to the first touchpoint. Useful for brand awareness analysis.
- **Linear**: Credit divided equally across all touchpoints in the path.
- **Time decay**: More credit to touchpoints closer in time to the conversion.
- **Position-based**: 40% to first, 40% to last, 20% distributed across middle touchpoints.

In practice, most GA4 properties use data-driven attribution once they have enough volume, or fall back to last-click (all channels) for smaller properties. The rules-based models (linear, time decay, position-based) are still available but less commonly the default choice.

**Lookback window**: How far back GA4 reaches when looking for prior touchpoints. The defaults are:
- Acquisition key events (first_open, first_visit): 30 days (can be changed to 7 days)
- All other key events: 90 days (can be changed to 30 or 60 days)

The lookback window is a property-level setting, not per-key-event. Found in **Admin → Data display → Attribution settings** (Google moved this in Q3 2025 — if you don't find it there, check Admin → Property settings submenus).

A 90-day lookback means: if a user clicked your email newsletter 85 days ago, then converted today after clicking a paid search ad, both touchpoints are in scope and DDA will assign fractional credit to both. With a 30-day window, that email click would be invisible and paid search would get all the credit (under any model).

**Why this matters operationally:** If your sales cycle is longer than your lookback window, attribution data will consistently undercount the influence of early-funnel channels. B2B properties especially should verify that their lookback window is long enough to capture the actual path to conversion.

### The GA4 ↔ Google Ads divergence

After the 2024 rename, Google Ads still uses the term "Conversions." When you link GA4 to a Google Ads account, you can import GA4 key events into Google Ads as Conversions — but the two platforms apply their own settings to the same underlying data.

**Why the numbers differ:**

1. **Attribution model mismatch**: GA4 might be using data-driven attribution across all channels; Google Ads defaults to data-driven attribution for Google channels only. A conversion path that includes organic search, email, and then a final Google paid search click will be counted differently by each platform.

2. **Lookback window mismatch**: GA4 might have a 90-day window; Google Ads has its own configurable conversion window (30, 60, or 90 days for standard conversions; up to 90 days for view-through conversions). These can be set independently.

3. **Counting method mismatch**: Google Ads has its own counting method setting for imported conversions — "Every" (analogous to once per event) or "One" (analogous to once per session). Changing the setting in GA4 does not automatically update the Google Ads setting for already-imported conversions.

4. **Processing lag**: When you import GA4 key events into Google Ads, the data arrives with a delay (which Google has been reducing, but check current documentation for the current lag). During active campaigns, this means the bidding algorithm is working with slightly stale data.

5. **Conversion import scope**: Not every key event you define in GA4 should be imported into Google Ads. Importing a key event like `scroll` or `video_play` as a Google Ads conversion will cause the bidding algorithm to optimize for scroll depth, which almost certainly does not reflect the business outcome you want to maximize.

**The practical rule**: be deliberate about which key events you import into Google Ads as conversion actions. Limit imports to events that directly represent business value (purchases, qualified leads, trial signups) and keep informational key events (scroll, engagement milestones) in GA4 as analytical signals only.

Since January 2025, Google has progressively improved the automatic import pipeline between GA4 and Google Ads, reducing setup friction. But reducing setup friction does not reduce the need for deliberate configuration decisions.

### Channel groupings, source, and medium

When GA4 attributes a conversion to a touchpoint, it needs to label what that touchpoint was. This is done via **source** (where the traffic came from, e.g., `google`, `newsletter`, `facebook`) and **medium** (the category of channel, e.g., `cpc`, `email`, `organic`). These values come from UTM parameters on links (`utm_source`, `utm_medium`) and from GA4's automatic detection for certain traffic types.

GA4 then rolls source/medium combinations up into **channel groupings** — named buckets like "Organic Search," "Paid Search," "Email," "Direct," "Referral." The channel groupings appear in the Traffic Acquisition and Advertising reports and are the labels most stakeholders recognize.

Key things to know:

- If you don't tag your marketing links with UTM parameters, GA4 will guess or fall back to "Direct" or "Unassigned," which corrupts attribution data.
- GA4 has a default channel grouping definition that you can customize in **Admin → Data display → Channel groups**. If your email campaigns are tagged with `utm_medium=email` but the default grouping doesn't catch it, they land in "Unassigned."
- "Direct" is not a channel. It's GA4's designation for traffic where the source is unknown — direct URL entry, mobile app deep links without UTMs, some forms of dark social sharing. High "Direct" attribution in conversion reports often indicates a UTM tagging gap.

The attribution reports you'll use most for understanding credit:
- **Advertising → Attribution → Model Comparison**: Compare how credit shifts between attribution models for the same set of conversions.
- **Advertising → Attribution → Conversion Paths**: See the actual sequences of touchpoints that led to conversions, and the time-to-conversion distribution that should inform your lookback window decision.

---

## The workflow (copy this)

**Goal**: Promote one event to a key event, set its counting method deliberately, and document the rationale.

**Prerequisite**: You have a custom event that was validated in DebugView (Lesson 5) and has a clearly defined scope for its parameters (Lesson 6). Using a sloppy or unvalidated event as a key event propagates the sloppiness into the metric that the business will use to make decisions.

---

**Step 1: Define the business question the key event will answer.**

Before touching the GA4 interface, write this sentence:

> "We are marking `[event_name]` as a key event because we want to measure [specific business outcome], and this event fires exactly once per [occurrence unit] when that outcome happens."

If you can't complete that sentence cleanly, the event definition needs more work. Common failure modes:
- The event fires multiple times for a single business outcome (e.g., `add_to_cart` fires on page load due to a pre-populated cart, not just user action).
- The event fires for partial or ambiguous completions (e.g., a form `submit` event that fires even when the server returns a validation error).
- The event name is too broad (e.g., `engagement` fires on every scroll, click, and video play).

---

**Step 2: Navigate to Admin → Data display → Events.**

Find the event in the table. Toggle "Mark as key event" to on.

If the event doesn't appear yet (it's new and hasn't fired since you set up the property), you can create a key event manually by name using the "Create key event" button and entering the exact event name. GA4 will start counting it as a key event once events with that name begin arriving.

---

**Step 3: Set the counting method deliberately.**

Click on the key event name to open its detail view. Under "Counting method," choose:

- **Once per event** if each occurrence of the event represents an independently valuable business outcome (purchase, subscription renewal, qualified lead form submission).
- **Once per session** if you care only about whether the session resulted in the behavior, not how many times (useful for engagement goals where multiple completions in a session are noise: e.g., "did the user access the help center at all during this session?").

Write down your choice and the reason in the rationale document (Step 6).

---

**Step 4: Verify the counting method is producing sensible numbers within 48 hours.**

Check **Reports → Engagement → Key events**. Look at the key events count alongside session count and user count for the relevant time period. Sanity-check:

- Is the key event count higher than the session count? That's only possible with "once per event" counting, and only makes sense for events that genuinely can fire multiple times in a session (like purchases in a high-volume ecommerce store). If you see it and you expected once-per-session behavior, the counting method is wrong.
- Is the key event count surprisingly low (close to zero when you expected real volume)? Either the event isn't firing, the event name in the key event definition doesn't match the actual event name exactly (case-sensitive), or traffic is low. Go back to DebugView.

---

**Step 5: Check attribution settings for this property.**

Navigate to **Admin → Data display → Attribution settings** (exact location may have shifted in recent GA4 updates — check the Admin sidebar if it's not there).

Verify:
- **Reporting attribution model**: Is it data-driven? If your property is small (check whether you have enough monthly key event volume to meet DDA's minimum threshold — roughly 400 per key event per month, check current docs), DDA may be silently falling back to last-click. Consider explicitly setting last-click if you know DDA isn't active.
- **Lookback window**: Is the default (90 days for most key events) appropriate for your conversion cycle? If your average path to conversion is longer than a week but you have it set to 30 days, you're cutting off credit for meaningful early-funnel touchpoints.

---

**Step 6: Write the rationale document.**

This is the artifact of this lesson and the most important operational habit in this cluster. It doesn't need to be long. A single paragraph per key event is enough. Template in the next section.

---

**Step 7 (if using Google Ads): Decide whether to import this key event.**

Log into Google Ads. Navigate to **Tools → Conversions**. If you want this key event to feed bidding:
- Import it from GA4 (the "Import" button in the Conversions interface).
- Set the Google Ads counting method explicitly ("Every" or "One") to match your intent.
- Set the Google Ads conversion window to match your GA4 lookback window.
- Verify the attribution model in Google Ads is set as intended (Google Ads default is data-driven for Google channels; it does not inherit the GA4 model).

If this key event is analytical only (engagement signal, UX quality indicator), do not import it.

---

## Produce the artifact

### Key Event Definition and Rationale Document

Fill in one block per key event you promote. Store this document in your team wiki or alongside your tracking plan.

---

```
KEY EVENT RATIONALE

Event name:        purchase
Promoted on:       [date]
Promoted by:       [name]

Business question: What is the rate at which visitors complete a paid transaction,
                   and how does it vary by acquisition channel?

Counting method:   Once per event
Rationale:         Each purchase represents a discrete revenue-generating transaction.
                   A user completing two orders in one session generates two units of
                   revenue, so both should be counted. Once-per-session would hide
                   multi-transaction sessions and undercount total orders.

Attribution:       Data-driven (property default), 90-day lookback
Window rationale:  Purchase decisions on this site take up to 60 days from first
                   visit to checkout based on Conversion Paths analysis. 90-day
                   window gives sufficient buffer.

Google Ads import: Yes — imported as a conversion with counting method "Every,"
                   90-day window. Used for ROAS bidding on Shopping campaigns.

What would corrupt this number:
  - If purchase fires on the order confirmation page load regardless of whether
    payment was processed (server-side deduplication required).
  - If the ecommerce provider fires purchase on both initial checkout and any
    order confirmation email redirects (must deduplicate on transaction_id).

Validation status: Confirmed in DebugView [date]; parameters verified correct [date].
```

---

```
KEY EVENT RATIONALE

Event name:        trial_signup_complete
Promoted on:       [date]
Promoted by:       [name]

Business question: What percentage of users who visit the pricing page ultimately
                   start a free trial?

Counting method:   Once per session
Rationale:         A user can only start one trial. If for any reason the confirmation
                   event fires twice in a session (e.g., double page load), we don't
                   want to double-count. Once per session protects against this without
                   requiring server-side deduplication. We care about sessions that
                   converted, not raw event count.

Attribution:       Data-driven (property default), 90-day lookback
Window rationale:  SaaS sales cycle — first visit to trial conversion frequently takes
                   weeks. Paths analysis showed 15% of conversions involve touchpoints
                   older than 30 days.

Google Ads import: Yes — imported as a conversion with counting method "One,"
                   90-day window. Used for tCPA bidding on branded search campaigns.

What would corrupt this number:
  - If trial_signup_complete fires before the backend confirms the account was
    created (race condition on form submission). Event must fire from a server-side
    confirmation, not from the front-end form submit handler.

Validation status: Confirmed in DebugView [date]; parameters verified correct [date].
```

---

```
KEY EVENT RATIONALE

Event name:        help_center_visit
Promoted on:       [date]
Promoted by:       [name]

Business question: What percentage of sessions involve a user consulting the help
                   center? (Used as a self-service engagement health metric, not an
                   optimization target.)

Counting method:   Once per session
Rationale:         We don't care how many help articles a user reads in a session —
                   only whether they used self-service support at all. Once per session
                   is the right unit.

Attribution:       N/A — this key event is NOT imported into Google Ads.
                   We do not want ad bidding optimizing toward help center visits.
                   This metric is for UX quality monitoring only.

What would corrupt this number:
  - If the event fires on every page load within the help center rather than once
    per help center "entry." Requires deduplication at the GTM or GA4 level.

Validation status: Confirmed in DebugView [date].
```

---

## Pitfalls

### Pitfall 1: Promoting a sloppy event and then trusting the number

**The mistake**: You have a `form_submit` event that fires on every form on your site — contact forms, newsletter signups, demo requests, and support tickets — and you mark it as a key event called "Form Submit." Your dashboard shows 1,200 key events this month and leadership is happy.

**Why it's wrong**: You have no idea what fraction of those 1,200 are qualified leads vs. newsletter signups vs. support requests. The number is technically real but analytically useless. If you import this into Google Ads, you're teaching the bidding algorithm to optimize for contact-form completions, newsletter signups, and support tickets equally — which will not improve revenue.

**The fix**: Before promoting any event to a key event, audit exactly when it fires. If it fires for multiple distinct outcome types, split it into specific events (`demo_request_submitted`, `newsletter_subscribed`, `support_ticket_opened`) and promote only the ones that represent the business outcome you intend to measure.

---

### Pitfall 2: Choosing the wrong counting method and never revisiting it

**The mistake**: You set a `purchase` event to "once per session" when you first created the property. Three months later, ecommerce revenue from GA4 is 30% lower than what Stripe shows for the same period. You assume GA4 is broken.

**Why it's wrong**: GA4 isn't broken — it's counting one purchase per session, hiding all the sessions where customers bought multiple items. Stripe counts every transaction.

**The fix**: Match the counting method to the unit of business value. Revenue events should almost always use "once per event." Behavioral/engagement events often work better with "once per session." Document your choice in the rationale so future team members don't have to rediscover it.

---

### Pitfall 3: Assuming GA4 key event counts equal Google Ads conversion counts

**The mistake**: You look at GA4 and see 500 key events for `purchase` last month. You look at Google Ads and see 320 "Conversions" for the same event. You file a support ticket.

**Why it's wrong**: GA4 counts all key events across all channels using its reporting attribution model and lookback window. Google Ads counts only conversions where a Google touchpoint was in the path (depending on its attribution model setting), using its own lookback window, which you may have configured differently. The numbers answer different questions.

**The fix**: Audit both settings explicitly (GA4 attribution settings and Google Ads conversion settings) and document which channels and windows each is configured to use. Don't expect the numbers to match — expect them to reflect their configuration.

---

### Pitfall 4: Importing every key event into Google Ads

**The mistake**: You mark eight events as key events in GA4 — everything from `purchase` to `scroll_depth_75` — and import all of them into Google Ads as conversions.

**Why it's wrong**: The Google Ads bidding algorithm will optimize toward all eight conversion actions simultaneously. Scroll depth is now weighted alongside purchases. Your CPA bidding will be "efficient" at generating scroll events, which cost nothing and don't generate revenue.

**The fix**: Import into Google Ads only the key events that directly represent business value you want to optimize paid spend toward. Clearly mark the remaining key events in your rationale document as "analytical only, do not import."

---

### Pitfall 5: Letting DDA silently fall back to last-click

**The mistake**: You set your reporting attribution model to data-driven and check it off your list. You're a small-to-mid-size property and don't realize that DDA requires a minimum volume of conversions per key event to function. Without hitting that threshold, GA4 silently uses last-click.

**Why it's wrong**: Your reports say "Data-driven" but are actually reporting last-click attribution for some or all of your key events. Decisions made on this data are implicitly using last-click rules while the team believes they're using a more sophisticated model.

**The fix**: Verify your key event volumes. If you're below the documented minimum threshold for DDA (check current GA4 docs for the exact figure — roughly 400 per key event per 28 days as of the most recent guidance), explicitly set your model to last-click so the labeling matches reality. Last-click is a fine model when applied knowingly.

---

### Pitfall 6: Dark attribution — ignoring "Direct" as a signal of tagging gaps

**The mistake**: Your attribution report shows 40% of conversions attributed to "Direct." You interpret this as 40% of your customers typing your URL directly into the browser.

**Why it's wrong**: "Direct" in GA4 is a catch-all for unknown source. Much of it is likely traffic from sources that aren't passing UTM parameters — email campaigns without UTM tags, social posts without UTMs, Slack and Telegram shares (dark social), mobile apps with untagged deep links. GA4 can't attribute what it can't see.

**The fix**: Audit your top-converting campaigns for UTM tagging completeness. Any email send, social post, or partner link that doesn't carry `utm_source` and `utm_medium` is contributing to your "Direct" bucket. Use Google's Campaign URL Builder or a UTM taxonomy document (a precursor to the tracking plan in Lesson 10) to enforce consistent tagging.

---

### Pitfall 7: Setting a lookback window shorter than your actual conversion cycle

**The mistake**: You leave the non-acquisition lookback window at the default (or change it to 30 days for simplicity) when your actual average path to conversion — visible in the Conversion Paths report — shows that 25% of your customers take more than 45 days from first touch to conversion.

**Why it's wrong**: 25% of your conversions have their early-funnel touchpoints invisibilized. Brand awareness campaigns, top-of-funnel content, and early retargeting all look underperforming. Budget decisions shift toward bottom-of-funnel channels because those are the only ones GA4 can see within the window.

**The fix**: Check the Conversion Paths report's time-lag distribution before locking in a lookback window. Set the window to cover at least the 90th percentile of your conversion lag, up to the platform maximum of 90 days.

---

## Terms used

**Key event**: An event in GA4 that has been designated as business-important and is tracked separately in key event reports and attribution analysis. The term replaced "Conversion" in the GA4 interface in March 2024.

**Conversion (Google Ads)**: After the 2024 rename, "Conversion" is exclusively a Google Ads term — a key event that has been imported into Google Ads as an optimization signal for bidding algorithms.

**Counting method**: The rule that determines how many times a key event is counted in a single session. "Once per event" counts every firing; "once per session" caps at one count per session.

**Session key event rate**: The percentage of sessions that included at least one instance of the key event. Session-scoped metric.

**User key event rate**: The percentage of users who triggered the key event at least once within the reporting period. User-scoped metric.

**Attribution model**: The rule that distributes credit for a conversion across the prior touchpoints in the user's path. Examples: data-driven, last click, first click, linear.

**Data-driven attribution (DDA)**: GA4's ML-based attribution model that assigns fractional credit based on measured contribution to conversion paths. Requires a minimum conversion volume to function; falls back silently to last-click below that threshold.

**Lookback window**: The maximum time before a conversion that GA4 will look backward for prior touchpoints to attribute credit to. Configurable at the property level (not per key event). Maximum is 90 days.

**Touchpoint**: Any interaction between a user and a channel/campaign that GA4 records and that falls within the lookback window before a conversion.

**Channel grouping**: GA4's named buckets for traffic channels (Organic Search, Paid Search, Email, Direct, Referral, etc.), built from source/medium values and the channel grouping definitions in the property settings.

**UTM parameters**: URL query parameters (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`) that tag links with attribution metadata GA4 reads on session start.

**Source/medium**: The raw attribution label for a session — `google / cpc`, `newsletter / email`, `(direct) / (none)`. The building block that channel groupings are constructed from.

**Conversion Paths report**: A GA4 Advertising report that shows the sequences of channel touchpoints that led to conversions, including time-lag distribution from first touch to conversion.

**Dark social**: Traffic that arrives through channels that strip referrer information — messaging apps, email clients, native mobile apps — and therefore appears as "Direct" in attribution reports.

---

## Going deeper

The choices you've made in this lesson — event definition, counting method, attribution model, lookback window — all depend on the underlying data being trustworthy and complete. The next two rungs address the two biggest gaps in that data:

**Lesson 8 (Consent, Cookies, and the Data You Don't Collect)** tackles the problem from the collection side: what happens to GA4's data model when users decline consent, and how to wire a consent banner so GA4 behaves correctly under each state rather than silently collecting data it shouldn't or dropping data it could model.

**Lesson 9 (Exploring Data and Sending It Server-Side)** shows you how to move beyond the canned reports you've been reading in this lesson, use Explorations to build custom analyses, and understand where GA4's client-side collection introduces gaps that only server-side measurement can close — critical for any key event tied to a server-confirmed business outcome like a purchase or a qualified lead submission.

For deeper study on attribution specifically: the GA4 **Conversion Paths** and **Model Comparison** reports are the most hands-on tools. Spend time comparing how credit shifts for the same set of conversions between last-click and data-driven — the delta reveals which of your channels are currently over- or under-credited in the default view that most of your stakeholders are reading.
