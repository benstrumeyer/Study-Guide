# Wiring the Pipes: gtag.js, GTM, and the dataLayer

> **Two ways to send the same event**: gtag.js talks directly to GA4; GTM is an indirection layer fed by your dataLayer that fires tags on your behalf — and understanding the difference tells you who owns what, and what breaks when.

**Tier:** Novice  ·  **Lesson handle:** Re-implement the `article_read_complete` event from L03 through GTM — push to the dataLayer in code, build the GTM Custom Event trigger and GA4 event tag that reads it, and confirm in both GTM Preview and GA4 DebugView that you get identical data to the direct gtag.js version.

---

## Intuition

Imagine a large hotel kitchen. Orders come in through two routes.

**Route A — direct line:** A waiter walks up to the chef and says: "Table 12 wants carbonara, extra guanciale, no pepper." The chef hears it and starts cooking. One person, one action, immediate result. If the waiter is sick, nothing works. If the specials change, every waiter has to be retrained.

**Route B — the ticket rail:** The waiter writes the order on a ticket and clips it to the rail above the pass. The sous-chef watches the rail. When a ticket arrives, they route it to the right station: pasta station gets carbonara, grill station gets steaks. The waiter never has to know which station makes what. When the kitchen reorganizes — pasta station moves, a new dessert station opens — the waiter's job is unchanged. Write the ticket. Clip it to the rail.

In GA4 measurement:

- **gtag.js is Route A.** Your JavaScript calls `gtag('event', ...)` directly. The browser fires an HTTP request to Google's collection endpoint. Fast, minimal, but every measurement change is a code change — a pull request, a review, a deploy.
- **GTM with the dataLayer is Route B.** Your code pushes a plain object onto `window.dataLayer` — the ticket rail. GTM's container script is the sous-chef watching the rail. Tags are the stations. You configure in the GTM UI which dataLayer events route to which tags, without touching your codebase.

The *profound* practical consequence of Route B: once the dataLayer contract is stable, a marketer or analyst can add a new marketing pixel, rename a GA4 event, add a parameter, or reroute data to a new tool — in the GTM UI, published in minutes, with no engineering involvement, no PR, no deploy window. The engineer owns the dataLayer. GTM owns everything downstream.

That boundary — **code writes to the dataLayer; GTM reads from it and decides what to fire** — is the single organizing idea of this lesson. Once it clicks, the GTM UI stops being confusing and starts being legible.

---

## What's Actually Happening

### The two paths, precisely

#### Path 1: gtag.js direct

When you add the global site tag snippet and call an event:

```html
<!-- In <head>: load gtag.js and configure it for your GA4 property -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){ dataLayer.push(arguments); }
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

```js
// Somewhere in your page code, when the event occurs:
gtag('event', 'article_read_complete', {
  article_title: 'Getting Started with GA4',
  read_time_seconds: 142
});
```

What actually happens: `gtag()` is a thin wrapper. It pushes an `Arguments` object onto `window.dataLayer`. The gtag.js library — that async script from `googletagmanager.com` — is subscribed to the dataLayer and intercepts the push. It assembles an HTTP request and sends it to `https://www.google-analytics.com/g/collect`. The payload includes your Measurement ID, event name, parameters, and the batch of automatically-attached parameters (page URL, referrer, language, screen resolution). One call, one hit, done.

Notice: even gtag.js uses `window.dataLayer` internally. The function literally pushes to it. GTM and gtag.js share the same array; they are not enemies — but they need to be configured carefully if you run both simultaneously.

#### Path 2: GTM + dataLayer

When you load GTM instead:

```html
<!-- GTM snippet — goes in <head> and at the start of <body> -->
<!-- Head portion -->
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-XXXXXXX');</script>
```

Your code's job becomes simple — push a plain object:

```js
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: 'article_read_complete',   // the key GTM uses to fire triggers
  article_title: 'Getting Started with GA4',
  read_time_seconds: 142
});
```

GTM's container script is already watching `window.dataLayer`. When this push arrives, GTM:

1. Sees `event: 'article_read_complete'`
2. Evaluates every configured trigger to see if any match
3. Finds a Custom Event trigger with event name `article_read_complete`
4. Fires any tags attached to that trigger
5. One of those tags is your GA4 Event tag, which reads `article_title` and `read_time_seconds` from the dataLayer via variables and sends the event to GA4

The HTTP request that ultimately reaches `google-analytics.com/g/collect` is structurally identical to what gtag.js would have sent. The route to get there is different; the destination is the same.

### The GTM object model: four building blocks

GTM has exactly four kinds of things. Every screen in the GTM UI is one of these four.

#### Container

The outermost entity. Identified by a Container ID in the format `GTM-XXXXXXX`. You paste one snippet into your HTML and it loads your container's entire configuration from Google's servers on every page visit. One container per site (or per mobile app, or per server-side environment — GTM has separate container types for each). All tags, triggers, and variables live inside a container.

When you publish a new container version, GTM serves the updated configuration to new page loads immediately. Visitors already on the page keep the old configuration for that session. This is why GTM changes feel instant: there's no CDN cache to bust, no service worker to update.

#### Tags

Tags are the actions. A tag is a piece of code or a configuration that does something: sends an event to GA4, fires a Meta Pixel, injects a custom HTML snippet, initializes an A/B testing tool. Tags are inert — they do nothing until a trigger fires them.

Key distinction for GA4: there are two separate tag types:

- **Google Tag** (previously called "GA4 Configuration tag") — initializes the GA4 session. It sends a `page_view` event and establishes the Measurement ID that event tags will send data to. This tag must fire on every page load. Without it, event tags fire into a void.
- **GA4 Event tag** — sends a named event to GA4 with custom parameters. Fires on a specific user interaction, not on every page.

> **2026 update:** Google has been rolling out an opt-in migration that merges the GTM container concept with the "Google Tag" product, where the container itself acts as a Google Tag and you configure Destinations (GA4, Google Ads, etc.) directly within it. As of mid-2026, this is an opt-in upgrade — your existing containers work unchanged, and the four-building-block model is still the mental model you need. The UI labels on the config tag may say "Google Tag" rather than "GA4 Configuration tag." Check current GTM release notes for the latest state of this rollout, as it changes UI placement but not underlying mechanics.

#### Triggers

Triggers are the conditions that fire tags. GTM evaluates every configured trigger every time the dataLayer is updated. When a trigger's conditions match the current state, it fires all tags that are subscribed to it.

Built-in trigger types include:

| Trigger type | What activates it |
|---|---|
| Page View | Every page load (or history push for SPAs) |
| DOM Ready | After the DOM is fully parsed |
| Window Loaded | After the page fully loads including images |
| Click - All Elements | Any click anywhere on the page |
| Click - Just Links | Clicks specifically on `<a>` tags |
| Form Submission | Any `<form>` submit event |
| Custom Event | A dataLayer push containing a specific `event` key value |
| Scroll Depth | User scrolls to a configured percentage |
| Timer | A fixed millisecond interval |
| History Change | Browser `history` API changes (SPA navigation) |

For tracking custom interactions via the dataLayer, **Custom Event** is the trigger type you will use most often.

#### Variables

Variables are reusable values. A variable is a reference to a piece of data that GTM can read and pass into tags and triggers. Variables can read from:

- The dataLayer (Data Layer Variable — the type you'll use most)
- The current URL (URL Variable)
- Cookies (1st Party Cookie)
- JavaScript globals (JavaScript Variable)
- DOM elements (DOM Element)
- Hardcoded values (Constant)

When you create a Data Layer Variable named `article_title`, you are telling GTM: "whenever any tag or trigger asks for `{{article_title}}`, look up `article_title` in the current dataLayer state and return its value." The double-curly-brace syntax `{{variable name}}` is GTM's template interpolation syntax — use it anywhere in tag configuration to reference a variable.

### How the dataLayer actually works

The dataLayer is not a key-value store. It is an ordered queue — specifically, a JavaScript array of objects at `window.dataLayer`. GTM maintains an internal state model by merging each pushed object into it, in order of arrival.

```js
// Initial state: {}
window.dataLayer.push({ user_id: 'u_12345' });
// GTM state: { user_id: 'u_12345' }

window.dataLayer.push({ plan_tier: 'pro' });
// GTM state: { user_id: 'u_12345', plan_tier: 'pro' }

window.dataLayer.push({ plan_tier: 'enterprise' });
// GTM state: { user_id: 'u_12345', plan_tier: 'enterprise' }
// The previous 'pro' value is overwritten
```

When a push includes an `event` key, GTM also evaluates triggers *at that moment*, reading the current merged state. This means the order of pushes matters:

```js
// Good — data and event in one atomic push
window.dataLayer.push({
  event: 'article_read_complete',
  article_title: 'Getting Started with GA4',
  read_time_seconds: 142
});
// When GTM evaluates the trigger, all three keys are in state simultaneously.
```

```js
// Risky — split pushes
window.dataLayer.push({ article_title: 'Getting Started with GA4' }); // no trigger fires
window.dataLayer.push({ read_time_seconds: 142 });                     // no trigger fires
window.dataLayer.push({ event: 'article_read_complete' });             // trigger fires NOW
// This usually works — because data arrived before the event push.
// But it creates fragile ordering dependency. Push everything atomically.
```

The `event` key in a dataLayer push is a special GTM convention. Its value is the string GTM matches against Custom Event triggers. It is separate from — though you will often make identical to — the GA4 event name you configure in your tag.

```mermaid
sequenceDiagram
    participant Code as Page Code
    participant DL as window.dataLayer
    participant GTM as GTM Container
    participant Tag as GA4 Event Tag
    participant Collect as google-analytics.com/g/collect

    Code->>DL: push({event: 'article_read_complete', article_title, read_time_seconds})
    DL->>GTM: array update observed
    GTM->>GTM: evaluate all triggers against current state
    GTM->>Tag: Custom Event trigger matches, fire tag
    Tag->>Collect: POST event with parameters read from dataLayer
```
*One dataLayer push fans out through GTM's trigger evaluation before reaching the same collection endpoint gtag.js would have hit directly.*

### The Google Tag vs. GA4 Event tags: the config split

People new to GTM often wonder why there are two tag types for GA4 instead of one. The reason is that GA4 needs two separate things:

1. **Session initialization** — happening once per page, telling GA4 "a user is on this page, here is their session, here is the Measurement ID." This is the Google Tag (config tag).
2. **Event data** — happening when specific interactions occur. This is the GA4 Event tag.

If you fire an event tag without a config tag having run first, the event arrives at GA4 without session context. Depending on timing and GA4's server-side processing, the event may be discarded, attributed to a ghost session, or associated with the wrong user. The config tag is the handshake; the event tags are the conversation.

**In modern GTM** (post-2023 migration away from the "GA4 Configuration tag" label), you create a **Google Tag** with your Measurement ID, fire it on **All Pages**, and then each GA4 Event tag specifies the same Measurement ID (or references a GTM Constant variable containing it). The event tags no longer have a "Configuration tag" dropdown pointing at the config tag — they are standalone, each carrying their own Measurement ID reference.

The cleanest pattern: create one GTM **Constant** variable named `GA4 Measurement ID` with your `G-XXXXXXXXXX` as its value. Then both the Google Tag and all your event tags reference `{{GA4 Measurement ID}}`. When you migrate properties or switch environments, you change one variable and every tag updates.

### Why GTM decouples tracking from deploys

This is the architectural payoff worth internalizing.

**Without GTM:** every time an analyst wants to track a new event, they write a ticket to engineering, engineering writes `gtag('event', ...)` calls, the change goes through code review, staging, QA, and a production deploy. Lead time: days to weeks. Velocity of measurement iteration: slow.

**With GTM:** engineering sets up the dataLayer pushes for the events they know will be needed — a one-time investment per interaction type. After that, an analyst can:

- Add a new GA4 event tag for an existing dataLayer push
- Change the name of a GA4 event
- Add or remove parameters
- Add a Facebook Pixel or a Segment call to the same push
- Set conditions (fire only on `/checkout`, fire only if `user_type` equals `paid`)

...all in the GTM UI, published in minutes, without a code change. This is the business case for GTM.

The tradeoff: GTM introduces a deployment surface that engineering does not control. A marketer can accidentally fire a tag on every page, double-fire events, or break the tracking schema. This is why governance matters — publish permissions, container version history, a review step before publishing, and a stable dataLayer contract that everyone treats as a public API.

### Where consent and load order live

Load order is not optional to get right. Three things must happen in sequence:

```html
<head>
  <!-- 1. Initialize the dataLayer array FIRST.
       If GTM loads before this line, window.dataLayer may be undefined.
       Any pushes before this line would throw a reference error. -->
  <script>window.dataLayer = window.dataLayer || [];</script>

  <!-- 2. Push consent defaults BEFORE GTM loads.
       GTM reads consent state when it initializes. If consent defaults
       arrive after GTM starts, tags may fire in an unknown consent state
       on the first page load. This is a compliance problem. -->
  <script>
    window.dataLayer.push({
      event: 'default_consent',
      analytics_storage: 'denied',
      ad_storage: 'denied',
      ad_user_data: 'denied',
      ad_personalization: 'denied'
    });
  </script>

  <!-- 3. Then load the GTM snippet.
       GTM replays the entire dataLayer queue when it initializes,
       so any pushes from steps 1-2 are not lost. -->
  <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
  new Date().getTime(),event:'gtm.js'});...})(window,document,'script','dataLayer','GTM-XXXXXXX');</script>
</head>
```

Consent is covered deeply in L08. The point here is structural: the load order pattern above is where consent signals live in a GTM setup, and it is a consequence of how the dataLayer queue works.

### What happens when both gtag.js and GTM are present

This is a common transition scenario: you have gtag.js on the page and you are adding GTM. Both scripts subscribe to `window.dataLayer`. When you call `gtag('event', ...)`, both listeners see it. This typically causes double-firing: GA4 receives the event once from the gtag.js path and once from a GTM tag, if you have configured one.

The clean solution during migration:

1. Install GTM
2. Create the Google Tag in GTM (which replaces the `gtag('config', ...)` call)
3. Remove the standalone gtag.js snippet from your HTML
4. Switch event calls from `gtag('event', ...)` to `window.dataLayer.push({ event: ... })`
5. Build GTM tags for each event

Do this migration gradually, verifying parity in DebugView at each step (more on DebugView in L05).

---

## The Workflow (copy this)

This procedure re-implements the `article_read_complete` event from L03 through GTM. You will end with two verifiably equivalent implementations and a clear sense of which path owns what.

**Prerequisites:**
- GA4 property with Measurement ID `G-XXXXXXXXXX`
- GTM account and web container with ID `GTM-XXXXXXX`
- GTM snippet installed on your page (both the `<head>` and `<body noscript>` portions)
- The L03 artifact: an `article_read_complete` event with `article_title` and `read_time_seconds` parameters

---

### Step 1: Baseline — confirm the direct gtag.js path still works

Before you change anything, verify your L03 implementation is still firing. Open GA4 DebugView (Admin → DebugView), enable debug mode in your browser, trigger the event, and confirm `article_read_complete` appears with both parameters. Screenshot or note what you see — this is your control.

---

### Step 2: Install GTM on your page (if not already done)

Create a GTM account at [tagmanager.google.com](https://tagmanager.google.com). Create a web container. Copy the container snippet.

Paste the `<head>` snippet as high as possible in your `<head>`, immediately after any `window.dataLayer` initialization. Paste the `<body>` noscript snippet immediately after your opening `<body>` tag. Verify the snippet is loading by opening your browser DevTools Network tab and looking for a request to `googletagmanager.com/gtm.js?id=GTM-XXXXXXX`.

---

### Step 3: Create the Google Tag (config tag)

1. In GTM: **Tags → New**
2. Click **Tag Configuration** → choose **Google Tag**
3. Set **Tag ID** to your Measurement ID: `G-XXXXXXXXXX`
   — Or, first create a Constant variable: **Variables → New → Variable Configuration → Constant**, value = `G-XXXXXXXXXX`, name it `GA4 Measurement ID`. Then reference `{{GA4 Measurement ID}}` in the Tag ID field.
4. Under **Triggering**, select **All Pages** (or **Initialization - All Pages** if you want it to fire before other tags — both work for this purpose)
5. Name the tag: `Google Tag - GA4`
6. **Save**

This tag replaces the `gtag('config', 'G-XXXXXXXXXX')` call in your page code. Once GTM is live, you can remove the standalone `gtag('config', ...)` from your HTML (but keep the `window.dataLayer = window.dataLayer || []` initialization).

---

### Step 4: Replace the gtag.js event call with a dataLayer push

In your page code, find where you fire the event:

```js
// The L03 implementation — you're replacing this
gtag('event', 'article_read_complete', {
  article_title: 'Getting Started with GA4',
  read_time_seconds: 142
});
```

Replace it with:

```js
// The GTM implementation
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: 'article_read_complete',     // triggers the GTM trigger you'll create
  article_title: document.title,      // use real dynamic values
  read_time_seconds: Math.round(timeOnPageSeconds)  // your elapsed timer
});
```

Comment out (do not delete yet) the original `gtag('event', ...)` call. You want to compare against it in Step 9.

This is the only code change. Everything else happens in the GTM UI.

---

### Step 5: Create Data Layer Variables for your parameters

1. In GTM: **Variables → New** (under User-Defined Variables)
2. Click **Variable Configuration** → choose **Data Layer Variable**
3. **Data Layer Variable Name**: `article_title`
4. **Data Layer Version**: Version 2 (the default — use this unless you have a specific legacy reason for Version 1)
5. **Name the variable**: `DLV - article_title`
6. **Save**

Repeat for `read_time_seconds`:
- Data Layer Variable Name: `read_time_seconds`
- Name: `DLV - read_time_seconds`
- Save

You now have two GTM variables that read from any dataLayer push containing those keys.

---

### Step 6: Create a Custom Event trigger

1. In GTM: **Triggers → New**
2. Click **Trigger Configuration** → choose **Custom Event**
3. **Event name**: `article_read_complete`
   — This string must exactly match the `event` value in your dataLayer push. Case-sensitive.
4. **Fire this trigger on**: All Custom Events (you can add conditions later — for example, fire only if `{{Page Path}}` starts with `/blog/`)
5. **Name the trigger**: `Custom Event - article_read_complete`
6. **Save**

---

### Step 7: Create the GA4 Event tag

1. In GTM: **Tags → New**
2. Click **Tag Configuration** → choose **Google Analytics: GA4 Event**
3. **Measurement ID**: `{{GA4 Measurement ID}}` (or your literal `G-XXXXXXXXXX`)
4. **Event Name**: `article_read_complete`
   — You could also use `{{Event}}` here (a built-in GTM variable that returns the current dataLayer `event` value), which makes the tag more generic. For now, explicit is clearer.
5. Under **Event Parameters**, click **Add Row** twice:
   - Row 1 — Parameter Name: `article_title` / Value: `{{DLV - article_title}}`
   - Row 2 — Parameter Name: `read_time_seconds` / Value: `{{DLV - read_time_seconds}}`
6. Under **Triggering**, select `Custom Event - article_read_complete`
7. **Name the tag**: `GA4 Event - article_read_complete`
8. **Save**

---

### Step 8: Verify in GTM Preview mode

1. Click **Preview** in GTM. This opens a Tag Assistant session — a debug overlay on your live site.
2. Navigate to the page where the event fires.
3. Trigger the `article_read_complete` event (whatever interaction fires it on your page).
4. In the Tag Assistant left panel, find `article_read_complete` in the event stream.
5. Click it. Check three panels:
   - **Tags**: `GA4 Event - article_read_complete` should show **Fired** (green). If it shows "Not fired" with no color, the trigger didn't match. If it shows red, the tag fired but threw an error.
   - **Variables**: `DLV - article_title` and `DLV - read_time_seconds` should show the actual values you pushed.
   - **Data Layer**: the raw push object should appear — verify the key names and values are exactly what you expect.

If the tag did not fire: check that the `event` value in your dataLayer push exactly matches the trigger's event name (including case). If variables are empty: check that the Data Layer Variable names exactly match the keys in your push.

---

### Step 9: Confirm parity in GA4 DebugView

With the Preview session still active:

1. Open GA4 → **Admin → DebugView** in a separate tab.
2. Trigger the event again.
3. Confirm `article_read_complete` appears in the DebugView event stream.
4. Click the event. Confirm `article_title` and `read_time_seconds` appear as parameters with correct values.

Now restore your original `gtag('event', ...)` call temporarily, fire the event, and compare what DebugView shows. Both paths should produce identical event names and parameter values. When you have confirmed parity, remove the gtag.js event call permanently.

---

### Step 10: Publish the container

1. Exit Preview mode (or publish directly from it).
2. Click **Submit** in GTM.
3. **Version Name**: `Add article_read_complete via dataLayer`
4. **Version Description**: optionally note what changed and why.
5. Click **Publish**.

The live site now fires the event through GTM. Any future changes — renaming the event, adding a parameter, routing the same dataLayer push to a second tool — happen in GTM, not in your codebase.

---

## Produce the Artifact

Save this as your L04 implementation reference. Fill in the blanks with your actual values.

### Side-by-side comparison

```
┌──────────────────────────────────────┬──────────────────────────────────────┐
│ gtag.js (direct)                     │ GTM + dataLayer                      │
├──────────────────────────────────────┼──────────────────────────────────────┤
│ CODE — the only touch point          │ CODE — the only touch point          │
│                                      │                                      │
│ gtag('event',                        │ window.dataLayer.push({              │
│   'article_read_complete', {         │   event: 'article_read_complete',    │
│   article_title: '...',              │   article_title: '...',              │
│   read_time_seconds: 142             │   read_time_seconds: 142             │
│ });                                  │ });                                  │
├──────────────────────────────────────┼──────────────────────────────────────┤
│ CONFIGURATION                        │ CONFIGURATION (GTM UI only)          │
│                                      │                                      │
│ Nothing — the gtag() call is         │ Trigger: Custom Event                │
│ both the code and the config.        │   event name = article_read_complete │
│                                      │                                      │
│ (Register custom dims in GA4 Admin   │ Variables:                           │
│ to surface params in reports —       │   DLV - article_title                │
│ same requirement either way.)        │   DLV - read_time_seconds            │
│                                      │                                      │
│                                      │ Tag: GA4 Event                       │
│                                      │   Measurement ID = G-XXXX            │
│                                      │   Event Name = article_read_complete │
│                                      │   Params: article_title,             │
│                                      │           read_time_seconds          │
│                                      │   Trigger: ↑ custom event above      │
├──────────────────────────────────────┼──────────────────────────────────────┤
│ WHO CHANGES IT                       │ WHO CHANGES IT                       │
│ Engineer (code deploy required)      │ GTM editor (publish, no code deploy) │
├──────────────────────────────────────┼──────────────────────────────────────┤
│ BEST FOR                             │ BEST FOR                             │
│ Simple setups, small teams,          │ Multi-tool stacks, marketing agility,│
│ full engineering ownership,          │ fast iteration, non-engineering tag  │
│ no multi-tool complexity             │ management                           │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

### Canonical dataLayer push skeleton

```js
// Initialize before GTM loads (once, in <head>)
window.dataLayer = window.dataLayer || [];

// Push when the interaction occurs
window.dataLayer.push({
  event: '<gtm_event_name>',         // string: triggers your Custom Event trigger
  '<param_key_1>': '<value>',        // custom parameter, string or number
  '<param_key_2>': '<value>'         // custom parameter, string or number
  // push everything atomically — data + event in one object
});
```

### GTM tag checklist (before every publish)

```
[ ] Google Tag (config) fires on All Pages with correct Measurement ID
[ ] Constant variable {{GA4 Measurement ID}} created and referenced everywhere
[ ] Custom Event trigger: event name exactly matches dataLayer push (case-sensitive)
[ ] Data Layer Variables created for each custom parameter (Version 2)
[ ] GA4 Event tag:
    [ ] Measurement ID set
    [ ] Event Name set (explicit, not a bug-prone placeholder)
    [ ] Each parameter row references the correct DLV variable
    [ ] Trigger is the Custom Event trigger, NOT All Pages
[ ] Preview mode: tag shows Fired, variables show expected values, Data Layer panel confirms push
[ ] DebugView: event appears with correct parameters
[ ] Container published with descriptive version name
[ ] Direct gtag.js event call removed from page code (if migrating)
```

### My L04 implementation log (fill in)

```markdown
## L04 Implementation Log

### Property
- GA4 Measurement ID: G-___________
- GTM Container ID: GTM-___________

### GTM objects created
- Constant variable: {{GA4 Measurement ID}} = G-___________
- Google Tag: fires on All Pages
- Trigger: Custom Event — event name = _______________
- Variables: DLV - _______________, DLV - _______________
- GA4 Event tag: event name = _______________

### Verification
- GTM Preview: tag Fired = YES / NO
- Variable values in Preview: article_title = _____, read_time_seconds = _____
- DebugView: event appeared = YES / NO
- Parameters in DebugView: article_title = _____, read_time_seconds = _____
- Parity with direct gtag.js confirmed: YES / NO

### Container version published
- Version name: _______________
- Date: _______________
```

---

## Pitfalls

### 1. The GTM `event` key and the GA4 event name are two separate things

**What happens:** Your dataLayer push has `event: 'article_read_complete'`. Your GA4 Event tag also has Event Name `article_read_complete`. They match, so everything works. Then someone renames the trigger to match a new naming convention — `articleReadComplete` — but leaves the GA4 tag Event Name as `article_read_complete`. The trigger fires. The GA4 event is still named correctly. You think you're fine.

Then someone changes the GA4 Event tag's Event Name to `articleReadComplete` to match the trigger name. Now GA4 receives a camelCase event name — a different event from the snake_case one in your tracking plan. You now have two versions of the same event in GA4, split across time.

**Fix:** Establish a convention at project start: GTM `event` key names and GA4 event names are identical, both snake_case. Enforce it in your tracking plan. Treat them as one thing even though they're technically two.

---

### 2. Setting the GA4 Event tag to fire on All Pages

**What happens:** You create a GA4 Event tag and forget to set a trigger. GTM's default is All Pages. Your `article_read_complete` event now fires on every page load. GA4 shows thousands of phantom article completions. Reports are corrupted.

**Fix:** Never leave an event tag on All Pages. Always explicitly select a Custom Event trigger (or a Click/Form trigger) on event tags. Before publishing, scan every tag's triggering section.

---

### 3. Non-atomic dataLayer push — data pushed separately from the event key

**What happens:**

```js
window.dataLayer.push({ article_title: 'Getting Started with GA4' });
window.dataLayer.push({ read_time_seconds: 142 });
window.dataLayer.push({ event: 'article_read_complete' });
```

This seems fine and often works — because data arrives before the event push. But it creates an ordering dependency. If code changes put the event push before the data pushes, the trigger fires before `article_title` is in the dataLayer state, and your DLV variables read empty values. Your GA4 event lands with null parameters.

**Fix:** Always push data and the event key in a single atomic object. One `dataLayer.push()` call, one object, all keys included.

---

### 4. Forgetting the Google Tag (config tag) when migrating from pure gtag.js to GTM

**What happens:** You remove the `gtag('config', 'G-XXXXXXXXXX')` from your HTML, build your event tags in GTM, but forget to create a Google Tag in GTM to replace the config call. Your event tags fire, but there is no session context. GA4 may log the events with no session attribution, drop them, or associate them with a phantom session. Realtime shows nothing. DebugView is confused.

**Fix:** The Google Tag (config tag) is a prerequisite for everything else. Before building any event tags, confirm you have a Google Tag firing on All Pages with the correct Measurement ID.

---

### 5. Data Layer Variable version mismatch

**What happens:** Your DLV is configured for Version 1 but your dataLayer push uses a flat structure (no nested dots). Or your DLV uses a dot-notation path like `ecommerce.items.0.item_name` but is set to Version 2 and the nesting doesn't resolve correctly. Either way, the variable returns undefined.

**Fix:** Use Data Layer Variable Version 2 for all new variables. Version 2 supports both flat keys (`article_title`) and dot-notation paths for nested objects (`ecommerce.items.0.item_name`). Only keep Version 1 if you are maintaining a legacy GTM setup that was originally built on it.

---

### 6. Publishing without Preview

**What happens:** You change an event parameter name in a tag, save it, and publish immediately. You didn't Preview. It turns out the DLV variable name still references the old key name. Every user on the live site fires that event with a null parameter. You don't notice until the next day when someone looks at a report.

**Fix:** Preview is not optional. It takes two minutes. Make it a reflex: no GTM publish without a Preview session that confirms the specific changed tag fired correctly with correct variable values. This principle is reinforced in L05, which is entirely about making validation a habit.

---

### 7. Expecting GTM to eliminate all engineering involvement

**What happens:** A marketer believes GTM means "no engineers needed for tracking." They want to add a new event that requires a new data point — say, the user's subscription tier at the moment they click a button. No dataLayer push sends that data. The trigger fires, but the variable is empty, because the data was never pushed.

**Fix:** Set this expectation clearly at project start. GTM decouples tag configuration from code deploys — it does not eliminate the need for code when new data is required. The contract is:

- **Engineers own the dataLayer** — they push data that represents application state. Adding new data points requires a code change.
- **GTM editors own everything downstream** — they configure how that data routes to tools, and they can do it without a deploy.

GTM can observe some things without a push — click text, form field values, DOM element content — via its built-in variable types. But business-specific data (user tier, product ID, experiment variant) must be explicitly pushed.

---

### 8. Running gtag.js and GTM simultaneously without coordination

**What happens:** You add GTM to a page that already has a standalone gtag.js snippet. You also create a Google Tag in GTM for the same Measurement ID. Every page load now fires two `page_view` events. Every `gtag('event', ...)` call in your page code fires once through the gtag.js path and potentially again through a GTM tag listening on the same dataLayer push.

**Fix:** During a migration, run both temporarily to verify parity. Then remove the standalone gtag.js snippet and the `gtag('config', ...)` call from your HTML — let GTM's Google Tag be the sole initializer. Similarly, replace `gtag('event', ...)` calls with `dataLayer.push()` calls as you migrate each event to GTM.

---

### 9. Treating the dataLayer event name as permanent — forgetting downstream cost of renaming

**What happens:** You name the dataLayer event `article_read_complete` and build a trigger, tag, GA4 custom dimension, and a Looker Studio report around it. Six months later someone wants to rename it to `content_read_complete` for consistency with the new taxonomy. Renaming requires: updating the code push, updating the GTM trigger, updating the GA4 event name in the tag, updating the custom dimension, updating historical exports, and versioning the tracking plan. Renaming is expensive.

**Fix:** Invest time in naming governance before you implement, not after. Use a tracking plan document (introduced in L10). Treat event names as a public API — stable, deliberate, versioned. Changing them is a breaking change.

---

## Terms Used

**dataLayer** — A JavaScript array at `window.dataLayer` that serves as the communication contract between your site code and GTM. You push plain objects onto it; GTM reads from it.

**`dataLayer.push()`** — The method for sending a message to GTM. Each push is processed in arrival order. An object containing an `event` key triggers GTM's trigger evaluation at the moment of the push.

**`event` key** — A special key in a dataLayer push object whose value is the string GTM matches against Custom Event trigger definitions. Separate from (though often identical to) the GA4 event name in your tag configuration.

**Container** — The outermost GTM entity, identified by a Container ID (`GTM-XXXXXXX`). Contains all tags, triggers, and variables for a site or app. Loaded by the GTM snippet.

**Tag** — An action GTM executes when a trigger fires. Examples: Google Tag (GA4 config), GA4 Event tag, Meta Pixel, custom HTML.

**Trigger** — A condition that fires tags. GTM evaluates all triggers on every dataLayer update. Common types: Custom Event, All Pages, Click, Form Submission.

**Variable** — A reusable value GTM can read from the dataLayer, URL, cookies, DOM, or a fixed constant. Referenced in tags and triggers with `{{variable name}}` syntax.

**Data Layer Variable (DLV)** — A GTM variable type that reads a specific key from the merged dataLayer state at the moment a trigger fires. Version 2 supports dot-notation paths for nested objects.

**Google Tag** — A GTM tag type (previously "GA4 Configuration tag") that initializes a Google service for the page. For GA4, it sends `page_view` and establishes session context. Must fire on All Pages before event tags are meaningful.

**GA4 Event tag** — A GTM tag type that sends a named event with optional parameters to a GA4 property. Fires on a specific trigger, not on All Pages.

**Custom Event trigger** — A GTM trigger type that fires when a dataLayer push contains an `event` key matching a specified string. The primary trigger type for dataLayer-driven tracking.

**Container ID vs. Measurement ID** — Container ID (`GTM-XXXXXXX`) identifies the GTM workspace. Measurement ID (`G-XXXXXXXXXX`) identifies the GA4 property. These are distinct systems; GTM routes data to GA4 via the Measurement ID configured in tags.

**Constant variable** — A GTM variable type that holds a fixed string value. Used to store the Measurement ID once and reference it across all tags.

**Tag indirection** — The pattern where site code pushes to the dataLayer (a stable interface) and GTM maps that to specific tag behavior (configurable without a code deploy). The dataLayer is the indirection layer; GTM is the router.

**GTM Preview mode** — A debugging environment (Tag Assistant) that opens your site in a sandboxed state showing which tags fired, which triggers matched, and what variable values were read. No live data is affected.

**Parity verification** — The practice of confirming that two implementations of the same event (e.g., direct gtag.js vs. GTM) produce identical data in DebugView before removing the old implementation.

**Atomic push** — A dataLayer push that includes both the data keys and the `event` key in one object, so all data is in state when the trigger fires.

**Load order** — The sequence in which `window.dataLayer` initialization, consent defaults, and the GTM snippet load. The correct order is: array initialization → consent defaults → GTM snippet.

---

## Going Deeper

**What to study next:**

- **Google's official dataLayer documentation** — [developers.google.com/tag-platform/tag-manager/datalayer](https://developers.google.com/tag-platform/tag-manager/datalayer) — the authoritative reference for push behavior, version differences, and the merge model.
- **Simo Ahava's blog** — [simoahava.com](https://www.simoahava.com) — the most technically precise independent source on GTM internals. His series on dataLayer state management, trigger evaluation order, and the Google Tag architecture is essential once you are past the basics.
- **GTM's built-in triggers and variables** — Explore Variables → Configure in GTM to see the full list. GTM can observe clicks, form submits, scroll depth, video milestones, and element visibility without any dataLayer push. This is complementary to dataLayer-driven tracking, not a replacement, and it is the mechanism behind the enhanced measurement events you learned in L03.
- **The 2026 Google Tag / GTM merger** — The opt-in migration that merges GTM containers with the Google Tag product. Read the current release notes at Google's support site for GTM to understand whether your container has been or should be upgraded.

**Bridge to L05 — Trust Nothing Until DebugView Says So:**

You have now built an event two ways and confirmed parity. But "it showed Fired in Preview" and "GA4 DebugView showed the event" are not the same as "the data is correct and trustworthy at scale." Preview can lie by omission: it shows what fired on your machine, in your session, with your browser extension enabled. L05 turns DebugView into a disciplined validation reflex — you will practice the debug loop on a deliberately broken event, learn to recognize failure signatures (missing parameters, wrong values, events that appear in Realtime but not standard reports), and build the habit that separates rigorous measurement from wishful thinking.

---

*Lesson L04 of 10 — Google Analytics (GA4): Product Analytics*
