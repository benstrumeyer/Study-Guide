# Consent, Cookies, and the Data You Don't Collect
> **Consent is a measurement decision, not a legal checkbox**: wire it wrong and your numbers are fiction before anyone opens a report.

**Tier:** Advanced  ·  **Lesson handle:** Implement Consent Mode v2 default + update calls wired to a consent banner, then verify in DebugView/network that the four consent signals flip with the banner choice and document what data you get in granted vs denied states.

---

## Intuition

Imagine you run a coffee shop with a window counter facing the street. When the shutters are open, you can see every passerby, count them, note what they're wearing, log whether they glanced at your menu. When the shutters are half-closed, you can still see shapes moving past — you know *someone* walked by — but you can't read their face or note which pocket they kept their wallet in. When the shutters are fully shut, you see nothing at all.

GA4's consent system works exactly like those shutters. The four consent signals are levers on the shutters. **analytics_storage** controls whether GA4 can write and read its own measurement cookies (the ones that remember who a user is across visits). **ad_storage** controls whether advertising cookies — the ones that connect your site's visitor to a Google Ads click — can be set. **ad_user_data** controls whether the data collected on your site can be sent to Google for ads-related modeling. **ad_personalization** controls whether that data can be used to serve personalized ads.

Each lever has two positions: `"granted"` or `"denied"`. The default, if you don't say anything, is `"granted"` — which is the wrong default almost everywhere in Europe and increasingly in other jurisdictions. The job of a properly wired consent implementation is to set all four levers to `"denied"` before any tag fires, then flip the appropriate ones to `"granted"` only after the user says yes.

The key insight that separates good implementations from bad ones: **consent configuration is not a post-processing filter**. It is not a flag you set after the data lands in GA4. It is a gate that runs *before* cookies are written, *before* identifiers are captured, *before* data is sent. Get the timing wrong and you've already collected the data you promised not to collect.

---

## What's Actually Happening

### The cookies GA4 uses

Before you can understand what consent controls, you need to know what GA4 sets in the first place.

**`_ga`** — The primary GA4 cookie. Contains a randomly-generated client ID that persists across sessions (default two years). This is the cookie that lets GA4 say "this is the same user who visited last Tuesday." It is governed by `analytics_storage`.

**`_ga_<MEASUREMENT_ID>`** — A session-scoped cookie containing session information for a specific GA4 property. Also governed by `analytics_storage`.

**`_gcl_au`** — Google Ads conversion linker cookie. Set by the Google tag when it is also used for Google Ads. Governed by `ad_storage`. This is the cookie that stitches an ad click to a downstream conversion.

When `analytics_storage` is denied, GA4 does not write `_ga` or `_ga_<MEASUREMENT_ID>`. It still *fires* (in Advanced mode — more on that shortly), but without a persistent client ID. Each ping arrives at Google's servers as an anonymous signal with no stable user identifier. `user_pseudo_id` is null. `ga_session_id` is null. The event exists but it cannot be attributed to a person or a session.

When `ad_storage` is denied, `_gcl_au` is not written. The Google Ads tag can still receive URL-based parameters like `gclid` (the click ID appended to landing page URLs), but it cannot set a cookie that survives the session. Attribution windows effectively collapse to the current session.

### The four consent signals in detail

| Signal | What it gates |
|---|---|
| `analytics_storage` | GA4 measurement cookies (`_ga`, `_ga_<ID>`); persistent client identity; session linkage |
| `ad_storage` | Advertising cookies (`_gcl_au`); device-level ad identifiers; Google Ads attribution beyond the current URL |
| `ad_user_data` | Whether data collected on your site flows to Google for ads modeling and audiences |
| `ad_personalization` | Whether Analytics data feeds personalized ad serving and remarketing lists |

The `ad_user_data` and `ad_personalization` signals were added in Consent Mode v2 (the update Google rolled out in early 2024). They exist because European regulators drew a sharper line between measurement (knowing that conversions happened) and personalization (using that measurement to target people). If you only implemented Consent Mode before 2024 and never added these two signals, your implementation is incomplete.

### The June 15, 2026 consolidation

Before June 15, 2026, two separate settings jointly controlled whether GA4 data flowed into Google Ads: the **Google Signals** toggle in GA4 Admin, and the `ad_storage` consent signal. Google Signals provided a secondary backstop — even if your CMP misconfigured `ad_storage`, a disabled Google Signals toggle would still block data from flowing to Ads.

After June 15, 2026, **`ad_storage` is the sole authority**. Google Signals no longer governs whether data flows to linked Google Ads accounts. It is narrowed to Analytics-only purposes: associating sessions with signed-in Google users for behavioral reporting inside GA4 itself (cross-device reporting, user exploration). The implication is direct: if your `ad_storage` consent implementation has bugs, there is no longer a safety net in GA4 Admin. Your CMP configuration is the only gate.

If you are reading this after June 15, 2026, audit your `ad_storage` implementation with the rigor you previously might have spread across two settings.

### Basic mode vs. Advanced mode

This is the most consequential architectural choice in a consent implementation, and it is not a checkbox in GA4 Admin — it falls entirely on how you wire your tags.

**Basic mode** means your Google tags (including the GA4 tag) are blocked entirely until consent is granted. No cookies, no network requests, no cookieless pings. If a user ignores the banner and never responds, you collect zero data about them. Basic mode is the easier implementation (just wrap your tag loading in a consent check), but it makes behavioral and conversion modeling impossible. Google's machine learning models need *some* signal from non-consenting users to estimate the gap — Basic mode gives them nothing to work with.

**Advanced mode** means your Google tags load immediately on every page visit, but they respect the consent signals they receive. Before the user responds to the banner, tags fire in a **cookieless ping** state: they send an anonymous, non-identifiable signal to Google — essentially "a page view happened" with no user identifier attached. When consent is granted, tags upgrade to full measurement: cookies are set, identifiers are captured. When consent is denied, tags continue firing cookieless pings.

Advanced mode is what enables Google's modeling to partially recover the data gap. Because cookieless pings flow in from denied-consent users, Google has enough aggregate signal to estimate what conversions and behavior patterns look like in the non-consenting segment. The recovered fraction varies — check current Google documentation for the most accurate description of modeling thresholds and eligibility requirements, as these change. The rough picture is that Advanced mode with solid traffic volumes allows behavioral modeling to recover a meaningful portion of the attribution signal you would otherwise lose entirely. Basic mode recovers none.

The practical recommendation for most properties: use Advanced mode. The privacy profile is the same (no persistent identifiers are set without consent), and the measurement quality is substantially better.

### Cookieless pings and what they contain

When a tag fires in denied-consent state under Advanced mode, the network request goes to `https://www.google-analytics.com/g/collect` just like a normal event. What it omits:

- No `_cid` (client ID) — the request arrives without a persistent user identifier
- No `_sid` (session ID) — sessions cannot be reconstructed
- No cookie-based identifiers of any kind

What it *does* include: event name, page URL (minus any PII you've scrubbed), user agent, approximate geographic region, and the consent state itself encoded in the `gcd` parameter. These signals are what feed the modeling pipeline.

### IP handling

GA4 truncates and then discards IP addresses at the point of collection. The full IP address is never stored in the GA4 property — Google uses it momentarily to derive an approximate geographic location (city-level and coarser), then drops it. Unlike Universal Analytics, there is no `anonymize_ip` flag to set in GA4; the behavior is non-configurable and always on. You cannot store full IPs in GA4 even if you wanted to. This is architectural, not a setting.

### Data retention

GA4's user-level data retention is configurable under **Admin > Data Settings > Data Retention**. The default is two months. You can extend it to 14 months. You cannot set it longer than 14 months through the standard UI — if your use case requires longer retention, BigQuery Export (covered in L10) is the path. Lowering retention means that users who haven't visited within that window are treated as new when they return; their historical event data is purged from the API-backed Exploration reports. Aggregated data in standard reports is unaffected by the retention window.

If you operate under GDPR or similar regimes, data retention is a real compliance dimension, not a performance tuning knob. Align it with your data processing agreement.

### Data region controls

GA4 lets you specify where data is processed: globally (default), or restricted to the European Economic Area. This is found under **Admin > Data Settings > Data Collection > Data Processing Location**. Choosing the EEA-restricted option means GA4 will route and process data through European infrastructure. This is relevant for organizations whose DPAs require data to stay in Europe. It does not change what data is collected — it changes where the processing happens.

### How consent state surfaces in BigQuery

In the raw GA4 BigQuery export, every event row includes a `privacy_info` record with three subfields:

```
privacy_info.analytics_storage   -- "Yes", "No", or "Null"
privacy_info.ads_storage          -- "Yes", "No", or "Null"
privacy_info.uses_transient_token -- "Yes" or "No"
```

"Yes" = that consent signal was granted when the event fired. "No" = denied. "Null" = Consent Mode was not active, or state was unknown.

The critical fact for BigQuery analysis: **modeled data does not appear in the raw export**. The conversion modeling and behavioral modeling that fills the gap in the GA4 UI is applied at report-generation time; it is not a row in the events table. If you count conversions in BigQuery from raw events, you will see a lower number than the UI shows for users with `analytics_storage = "No"`. This is expected. The UI blends modeled data in; BigQuery gives you the raw signal only.

You also cannot reconstruct sessions or users from cookieless ping rows, because `user_pseudo_id` and `ga_session_id` are null in those rows. Do not include them in user-count or session-count queries without filtering them out first:

```sql
WHERE privacy_info.analytics_storage = 'Yes'
```

---

## The Workflow (copy this)

This workflow assumes you are using gtag.js directly (not GTM). The GTM path follows the same conceptual steps but uses the built-in Consent Initialization trigger and Consent Settings tag type — the conceptual order is identical.

**Prerequisites:** You have a working GA4 property with the gtag.js snippet on your pages. You have a consent banner UI (even a rough one for this exercise). You have DebugView access.

---

**Step 1: Audit what you have now**

Before adding consent logic, open Chrome DevTools > Network tab, filter for `collect`, and reload your page. Note whether a `collect` request fires immediately on load, and inspect the `gcd` parameter in the request URL. A value like `13l1l1l1l5` tells you consent mode is active but all signals are currently denied. A missing `gcd` parameter tells you Consent Mode is not wired at all. Screenshot this as your "before" state.

---

**Step 2: Add the default consent state — before the gtag initialization**

The default consent state must be set *before* the `gtag('config', ...)` call and before any tags can fire. The correct place is in your `<head>`, as the very first thing inside the Google tag snippet, before the `gtag('js', ...)` line:

```html
<script>
  // Step 1 of 2: establish defaults before any tag fires
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}

  gtag('consent', 'default', {
    'analytics_storage':  'denied',
    'ad_storage':         'denied',
    'ad_user_data':       'denied',
    'ad_personalization': 'denied',
    'wait_for_update':    500         // ms to wait for a CMP update before firing
  });
</script>

<!-- Then the normal GA4 snippet follows immediately after -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXX');
</script>
```

`wait_for_update` tells the tag to pause up to 500ms for a consent update to arrive before proceeding with cookieless pings. This is what prevents the tag from firing a cookieless ping on the very first millisecond before your CMP has had a chance to check localStorage for a returning user's stored consent.

---

**Step 3: Wire the update call to your banner**

When the user makes a choice (either "Accept All" or "Reject All"), call `gtag('consent', 'update', {...})` with the new state. Only flip the signals the user actually consented to:

```javascript
// User clicked "Accept All"
function onConsentGranted() {
  gtag('consent', 'update', {
    'analytics_storage':  'granted',
    'ad_storage':         'granted',
    'ad_user_data':       'granted',
    'ad_personalization': 'granted'
  });
  // persist choice to localStorage / cookie for returning visits
  localStorage.setItem('consent_choice', 'granted');
}

// User clicked "Reject All"
function onConsentDenied() {
  gtag('consent', 'update', {
    'analytics_storage':  'denied',
    'ad_storage':         'denied',
    'ad_user_data':       'denied',
    'ad_personalization': 'denied'
  });
  localStorage.setItem('consent_choice', 'denied');
}
```

For returning visitors who already made a choice, restore it before the `wait_for_update` window expires:

```javascript
// At the top of your consent init script, before the snippet loads
const storedChoice = localStorage.getItem('consent_choice');
if (storedChoice === 'granted') {
  gtag('consent', 'default', {
    'analytics_storage':  'granted',
    'ad_storage':         'granted',
    'ad_user_data':       'granted',
    'ad_personalization': 'granted'
  });
} else {
  // will fall through to the denied defaults above
}
```

In practice, a real CMP (Cookiebot, OneTrust, Consent Magic, etc.) handles this restoration automatically. The pattern above is what those CMPs do under the hood.

```mermaid
sequenceDiagram
    participant Page as Page head
    participant GA as gtag / GA4 tag
    participant CMP as Consent Banner
    participant Google as Google Collection Servers

    Page->>GA: gtag('consent', 'default', all denied)
    Page->>GA: load GTM/gtag snippet
    GA->>Google: cookieless ping, denied state, no client_id
    CMP->>GA: gtag('consent', 'update', granted signals)
    GA->>Google: full event with cookies once granted
```
*Defaults must land before the tag loads, so the first ping is already denied — the update call only upgrades what happens after the user decides.*

---

**Step 4: Verify the default state in DebugView and Network**

1. Open your site with `?gtm_debug=1` appended (or `?gtag_debug=1` for gtag.js direct), and navigate to GA4 > Admin > DebugView.
2. Do not interact with the banner — let the `wait_for_update` window expire.
3. In DebugView, you should see events appearing. In the event detail, look for a **Consent State** section. All four signals should show as **Denied**.
4. Simultaneously, in Chrome DevTools Network tab, filter for `collect`. Inspect the `gcd` parameter. The character positions correspond to consent signal states. A value where all signals are denied looks like `13p3p3p3p5` (the exact encoding is internal to Google; what matters is that the value changes when you grant consent — check Google's consent debugging documentation for the current decoding key).
5. Note that no `_ga` cookie has been written. Open Application > Cookies and confirm.

---

**Step 5: Grant consent and verify the flip**

1. Click "Accept All" on your banner.
2. Watch the Network tab. A new `collect` request should fire. The `gcd` parameter should change to reflect granted signals.
3. Check Application > Cookies. `_ga` and `_ga_<ID>` should now appear.
4. In DebugView, the next events should show all four signals as **Granted**.
5. Reload the page without clearing storage. Verify that the banner does not reappear and that the `collect` request on first load already carries granted signals (the stored consent is being restored before `wait_for_update` fires).

---

**Step 6: Test the deny path**

1. Clear localStorage and all GA cookies.
2. Reload the page and click "Reject All".
3. Confirm in Network that `gcd` reflects denied signals.
4. Confirm no `_ga` cookie is written.
5. Reload the page without clearing storage. Confirm that no banner appears on reload (stored denial is respected) and that cookieless pings continue firing without cookies.

---

**Step 7: Verify in GA4 Admin**

Navigate to **GA4 Admin > Data Collection > Consent Settings**. GA4 shows a summary of the consent signals it is detecting from your property. If implementation is correct, it should show that all four signals are being managed. If any signal shows as "Not detected," the default call is missing or malformed.

---

## Produce the Artifact

The deliverable for this lesson is a **Consent Implementation Summary** — a one-page document that captures what your implementation collects under each consent state. This becomes the reference document you hand to a lawyer, a DPO, or a new engineer.

```markdown
# Consent Implementation Summary
**Property:** G-XXXXXXXX  |  **Date:** YYYY-MM-DD  |  **Mode:** Advanced

## Signal defaults on page load (before user choice)
| Signal              | Default |
|---------------------|---------|
| analytics_storage   | denied  |
| ad_storage          | denied  |
| ad_user_data        | denied  |
| ad_personalization  | denied  |

## State: All Denied
**Cookies set:** none  
**user_pseudo_id collected:** no  
**Sessions counted:** no  
**Advertising attribution:** URL parameters only (gclid in landing URL, current session only)  
**Data sent to Google:** cookieless pings (anonymous event signals, no identifiers)  
**Modeling eligible:** yes (Advanced mode) — behavioral and conversion models may partially recover signal  
**BigQuery rows:** privacy_info.analytics_storage = "No"; user_pseudo_id = null  

## State: analytics_storage granted, ad signals denied
**Cookies set:** _ga, _ga_<ID>  
**user_pseudo_id collected:** yes  
**Sessions counted:** yes  
**Advertising attribution:** none beyond current session  
**Remarketing audiences:** not populated  
**BigQuery rows:** privacy_info.analytics_storage = "Yes"; privacy_info.ads_storage = "No"  

## State: All Granted
**Cookies set:** _ga, _ga_<ID>, _gcl_au  
**user_pseudo_id collected:** yes  
**Sessions counted:** yes  
**Advertising attribution:** full (cross-session, cross-device via Google Signals if enabled)  
**Remarketing audiences:** populated  
**BigQuery rows:** privacy_info.analytics_storage = "Yes"; privacy_info.ads_storage = "Yes"  

## Data retention setting
**Current:** [2 months / 14 months]  
**Data processing location:** [Global / European Economic Area]  

## Verification date
DebugView confirmed: [date]  
Network gcd parameter confirmed: [date]  
Returning visitor restoration confirmed: [date]  

## Notes
- June 15, 2026: ad_storage is sole authority for Google Ads data flow; Google Signals no longer gates this.
- Modeled conversions appear in GA4 UI but not in BigQuery raw export.
- Basic mode was NOT used; Advanced mode enables cookieless pings and modeling.
```

Fill this in for your property and store it alongside your measurement plan. Update it whenever you change consent configuration.

---

## Pitfalls

**Pitfall 1: Setting the default after the gtag config call**

The most common implementation error. If `gtag('consent', 'default', {...})` appears after `gtag('config', 'G-XXXXXXXX')`, the config call has already fired with implicit granted state. The consent default must appear before the config call, in the same script block that defines the `gtag` function. Verify timing in the Network tab: the first `collect` request should carry denied signals.

**Fix:** Move the consent default call to the very first code inside your gtag script block, before any `gtag('js', ...)` or `gtag('config', ...)` calls.

---

**Pitfall 2: Implementing only the original two signals and omitting ad_user_data and ad_personalization**

If your implementation predates Consent Mode v2 (roughly early 2024), it likely only sets `analytics_storage` and `ad_storage`. The two new signals — `ad_user_data` and `ad_personalization` — will default to granted if not explicitly set. You can verify this in GA4 Admin > Data Collection > Consent Settings, which will show whether all four signals are being managed.

**Fix:** Add `ad_user_data` and `ad_personalization` to both your default and update calls.

---

**Pitfall 3: Forgetting to restore consent for returning visitors**

If you only set the denied default and wire the update call to banner buttons, returning users who already consented will see cookieless pings fire during the `wait_for_update` window before the CMP has a chance to load their stored preference. This inflates cookieless ping volume and slightly understates consented data.

**Fix:** Read stored consent from localStorage (or your CMP's cookie) *before* the gtag snippet loads, and set the default to granted if a stored granted choice exists. Or use `wait_for_update` with a window large enough for your CMP to initialize (~500–800ms is typical).

---

**Pitfall 4: Using Basic mode and expecting modeling to fill the gap**

Basic mode blocks tags entirely until consent is granted. No cookieless pings are sent. Without cookieless pings, Google's behavioral and conversion models have no signal to work with for the non-consenting population. The modeling feature simply does not activate.

**Fix:** Switch to Advanced mode. The privacy posture is identical (no cookies without consent), but tags load early and send cookieless pings in the denied state, enabling modeling.

---

**Pitfall 5: Trusting that GA4 Admin's Google Signals toggle still gates ad data after June 15, 2026**

Before June 15, 2026, you could disable Google Signals in GA4 Admin as a backstop to prevent data flowing to Google Ads. After that date, `ad_storage` is the only gate. Properties that relied on Google Signals as their primary or backup control for ad data now have no safety net if `ad_storage` is misconfigured.

**Fix:** Audit your `ad_storage` implementation independently. Do not assume the Signals toggle provides any advertising data protection after June 2026.

---

**Pitfall 6: Expecting modeled data to appear in BigQuery**

Analysts who see one conversion count in the GA4 UI and a different (lower) count in BigQuery often assume something is broken. The divergence is expected: the UI blends in modeled conversions; the raw BigQuery export contains only observed events with `privacy_info.analytics_storage = 'Yes'`. Cookieless ping rows have null identifiers and do not represent complete conversion paths.

**Fix:** When querying BigQuery for conversion counts, filter `WHERE privacy_info.analytics_storage = 'Yes'` to work with observed data only, and document that this will undercount relative to the UI by an amount equal to the modeled conversions. For total-picture analysis, use the GA4 UI or API (which includes modeled data) rather than raw BigQuery.

---

**Pitfall 7: Showing the banner on every page load instead of on first visit only**

This is not a GA4 bug, but it destroys user experience and often signals that stored consent is not being read correctly. Every banner re-display means you're firing the denied default again before reading stored state, meaning the first page view of every visit is cookieless even for consented users.

**Fix:** Read stored consent state before the gtag snippet. If a stored choice exists, set the default to that choice rather than always defaulting to denied.

---

## Terms Used

**Consent Mode v2** — Google's framework for communicating user consent state to Google tags. "v2" refers to the March 2024 update that added `ad_user_data` and `ad_personalization` to the original two signals.

**analytics_storage** — The consent signal that governs GA4 measurement cookies (`_ga`, `_ga_<ID>`) and persistent user/session identity. When denied, GA4 cannot link events to a stable user or session.

**ad_storage** — The consent signal governing advertising cookies (notably `_gcl_au`). From June 15, 2026 onward, this is the sole authority over whether GA4 data flows to linked Google Ads accounts.

**ad_user_data** — Controls whether data collected by Google tags on your site can be sent to Google for ads measurement and modeling purposes.

**ad_personalization** — Controls whether Analytics data can be used to serve personalized ads and populate remarketing audiences.

**Consent default** — The `gtag('consent', 'default', {...})` call that sets the consent state before any tag fires. Must precede all other gtag calls.

**Consent update** — The `gtag('consent', 'update', {...})` call that flips consent signals after a user makes a choice on the banner.

**Cookieless ping** — The anonymous event signal GA4 sends in Advanced mode when a user has denied `analytics_storage`. Contains no persistent user identifier. Feeds conversion and behavioral modeling.

**Basic mode** — A consent implementation where Google tags are blocked entirely until consent is granted. No cookieless pings are sent; modeling is disabled.

**Advanced mode** — A consent implementation where Google tags load immediately and send cookieless pings in denied state, enabling modeling while still respecting the no-cookies boundary.

**wait_for_update** — A parameter in the consent default call specifying how many milliseconds to pause before firing tags, giving a CMP time to restore a returning user's stored consent.

**gcd parameter** — A URL parameter appended to GA4 `collect` requests encoding the current consent signal states. Used to verify consent implementation via the Network tab.

**privacy_info** — A record in the GA4 BigQuery export capturing the consent state at the time each event was collected (`analytics_storage`, `ads_storage`, `uses_transient_token`).

**Google Signals** — A GA4 feature that associates sessions with signed-in Google users for cross-device reporting within GA4. As of June 15, 2026, it no longer controls data flow to Google Ads.

**Behavioral modeling** — Google's ML-based process for estimating user behavior in the non-consenting segment, using cookieless ping patterns as input. Only available in Advanced mode.

**Conversion modeling** — The subset of behavioral modeling focused specifically on attributing conversions to campaigns for users who denied ad cookies. Appears in GA4 conversion reports and Google Ads but not in BigQuery raw export.

**Data retention** — The configurable window (2–14 months) after which user-level data is purged from GA4. Affects Exploration reports; does not affect standard aggregated reports.

**Data processing location** — A GA4 Admin setting controlling whether data is processed globally or restricted to the European Economic Area.

---

## Going Deeper

The consent layer is where GA4's data fidelity meets legal reality — get it right and your numbers are defensible; get it wrong and no amount of analysis sophistication rescues you.

Three threads worth pulling next:

**The CMP ecosystem.** Cookiebot, OneTrust, Usercentrics, Consent Magic, and others abstract the banner UI and cookie categorization on top of the Consent Mode API. If you are on a real production site, you will almost certainly use one. Understand what your CMP sends in `gtag('consent', 'update', {...})` and verify it in the Network tab — do not assume the CMP's "GA4 integration" is correct without checking.

**Tag Manager's built-in consent support.** GTM has first-class consent support: a "Consent Initialization" trigger that fires before all other triggers, and a "Consent Settings" tag type that sets defaults without writing custom JavaScript. The concepts are identical to the direct gtag approach, but the mechanics differ enough to warrant its own hands-on session.

**Server-side tagging and consent.** The consent model described here is client-side: the browser applies the consent state before sending data. Server-side tagging (covered in L09) introduces a new dimension: data flows from your server to Google, bypassing client-side cookies entirely. Consent still applies, but the enforcement mechanism moves to your server code rather than the browser. Understanding Advanced mode and cookieless pings is the prerequisite for reasoning clearly about where consent enforcement lives in a hybrid client+server setup.

**Rung 9 bridge:** L09 moves beyond canned reports to Explorations and server-side collection — the place where you confront GA4's identity stitching problem directly and decide whether to solve it with first-party server events. The consent model you built here travels with you: server-side events still carry consent context, and getting that stitching right is what separates trustworthy hybrid measurement from a patchwork of conflicting numbers.

---

*Sources consulted for this lesson (June 2026):*
- [GA4 + Google Ads Data Controls: What Changes June 15, 2026 — Dataslayer](https://www.dataslayer.ai/blog/ga4-google-ads-data-controls-june-15-2026)
- [Google Consent Mode June 2026 Update: Unified Control for All Google Ads Data — UniConsent](https://www.uniconsent.com/blog/google-ads-consent-mode-change-2026)
- [Google Analytics 4 and Google Ads Consent Controls Split on June 15, 2026 — ALM Corp](https://almcorp.com/blog/ga4-google-ads-consent-controls-split-june-2026/)
- [GA4's June 15 Consent Change Can Break Your Tracking — Digital Applied](https://www.digitalapplied.com/blog/ga4-consent-split-june-15-2026-ad-storage-tracking-audit)
- [Basic vs Advanced Google Consent Mode for GA4 — Unified Infotech](https://www.unifiedinfotech.net/blog/google-consent-mode-basic-vs-advanced-ga4/)
- [Consent Mode v2 in GA4: How Basic and Advanced Modes Impact Reporting in BigQuery — Analytics Canvas](https://analyticscanvas.com/consent-mode-v2-in-ga4-how-basic-and-advanced-modes-impact-reporting-in-the-api-and-bigquery/)
- [Consent mode overview — Google for Developers](https://developers.google.com/tag-platform/security/concepts/consent-mode)
- [Troubleshoot consent mode with Tag Assistant — Google for Developers](https://developers.google.com/tag-platform/security/guides/consent-debugging)
- [Top 7 Google Consent Mode Mistakes (2025) — Bounteous](https://www.bounteous.com/insights/2025/07/30/top-7-google-consent-mode-mistakes-and-how-fix-them-2025/)
- [IP Anonymization in GA4 — TagGurus](https://www.taggurus.co.uk/blog/ip-anonymization-in-ga4-no-longer-necessary-in-2025)
