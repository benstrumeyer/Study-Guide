# L01 — What the User Feels

> **Three separate promises, three separate ways to break them**: LCP, INP, and CLS are not flavors of the same problem — they are genuinely different moments a human notices something going wrong.

**Tier:** Beginner  ·  **Lesson handle:** A short written paragraph, produced after interacting with a real throttled page, naming which of the three vitals feels worst and the exact moment it was felt — written before opening any tool.

---

## Intuition

Imagine you are lost in an unfamiliar city. You spot a stranger and ask for directions.

Three things can go wrong, and they feel completely different.

The stranger might take a very long time to respond at all. You stand there, staring at their face, waiting for the first word. The conversation has started — they have not walked away — but nothing useful has come out yet. You feel the particular unease of not knowing whether help is coming. That is the **loading harm**.

The stranger eventually starts giving directions. You nod along, then say "wait, did you say left or right at the fountain?" The stranger pauses. They do not react. A full two seconds pass before they respond. You wonder if they heard you. You say it again. That frozen, unresponsive pause after you acted — that is the **responsiveness harm**.

The stranger is gesturing clearly at a building. You commit to walking that way. And then, right as you are about to step off the curb, they shift their arm to point somewhere completely different, because they just remembered something. You almost walked into traffic. That unexpected lurch — the world rearranging itself just as you were acting on it — that is the **stability harm**.

These three failures are separable. A page can be slow to load but perfectly responsive once it arrives. It can respond instantly to clicks but its layout can thrash unpredictably. It can be completely stable and fast but melt down under a single tap. You do not understand what is wrong with a page until you can name *which* of these three promises it is breaking, and at what moment.

The Core Web Vitals — LCP, INP, and CLS — are an attempt to capture exactly these three distinct felt experiences in measurable form. Before you look at a single number or open a single tool, you should be able to sit with a slow page and say: "The thing that bothered me most was X, and it happened at the moment Y." That is the skill this lesson builds.

---

## What's Actually Happening

### The Loading Harm: Largest Contentful Paint (LCP)

When you land on a page, your browser has to do an enormous amount of work before you see anything meaningful. It fetches HTML, builds a tree of nodes, fetches stylesheets, processes them, figures out the visual geometry of every element, and then actually draws pixels to the screen. All of this takes time. During that time, from the user's perspective, the page is blank or shows a spinner or skeleton.

The question LCP tries to answer is: **when did the user see the main thing?**

Not the first pixel. Not the logo in the corner. Not a loading indicator. The *largest* content element visible in the viewport — the hero photograph on a news article, the product image on an e-commerce listing, the big headline on a landing page, a video poster frame. That element is the one users actually came for. When it finishes painting, the user's brain stops registering the page as "loading."

LCP is measured as the time from when navigation began (from the user's perspective — not from the server's perspective, not from when the HTML arrived) to when that largest element finished rendering. If LCP takes too long, the felt experience is staring at blankness or a skeleton while the real content stubbornly refuses to appear.

A few nuances that often trip people up:

**LCP is about viewport-visible content, not page content.** A giant image below the fold does not count. The browser is tracking what the user can actually see.

**The "largest element" can change as the page loads.** Early in load, the largest painted thing might be a paragraph of text. As the hero image loads in, it takes over as the LCP candidate. The final LCP time is anchored to the last element that qualifies — the browser keeps updating its candidate as content appears.

**LCP stops updating once the user interacts.** If a user scrolls or clicks before the hero image paints, LCP is finalized at that moment. This is by design — after interaction, the page's loading experience is effectively over from a UX standpoint.

```mermaid
stateDiagram-v2
    [*] --> Blank
    Blank --> TextPainted: paragraph renders
    TextPainted --> ImageCandidate: hero image starts painting
    ImageCandidate --> ImageCandidate: bigger element paints, candidate swaps
    ImageCandidate --> Finalized: user scrolls or clicks
    Finalized --> [*]
```

*LCP keeps swapping in a bigger candidate until the user acts or nothing bigger arrives.*

The felt harm is narrow but vivid: you are waiting for the page to "be there," and it is not there yet.

### The Responsiveness Harm: Interaction to Next Paint (INP)

LCP measures loading. But loading finishes. After the page arrives, users start doing things — clicking buttons, typing into fields, opening accordions, submitting forms. INP measures how well the page *responds* to those actions throughout the entire time the user is on the page, not just during load.

The definition is precise: INP is the latency from a discrete user interaction — a tap, a click, a keypress — to the moment the browser presents the next visual update in response to that action. If you click "Add to cart" and the cart icon does not update for 600 milliseconds, your INP for that interaction is 600ms.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    U->>B: Tap "Add to cart"
    Note over B: Input handler runs, state updates
    B->>B: Processing, may block main thread
    B-->>U: Next paint, cart icon updates
    Note over U: The gap is this interaction's INP
```

*INP is the gap between the tap and the next pixel the browser actually shows in response.*

The critical word is **discrete**. INP is not about hovering over something. It is not about scrolling. It is specifically about deliberate actions where the user took an intentional step and expected the interface to react. The gap between their action and the visible acknowledgment is the thing being measured.

INP is reported as the worst such interaction during a visit (with some statistical trimming to remove flukes on long sessions). This matters: a page that responds snappily to everything except one particular action that took two seconds — a complex filter operation, say — will have a bad INP, because that one moment is what the user remembers.

The felt harm is the frozen-button feeling: you did something, and nothing happened, and you wonder if it registered, and you might tap again, and then two things happen at once.

INP replaced an older metric called First Input Delay (FID) because FID only measured the *first* interaction after load — missing the reality that pages can degrade as more JavaScript runs, more state accumulates, and more third-party scripts start doing background work.

### The Stability Harm: Cumulative Layout Shift (CLS)

CLS measures something fundamentally different from the other two: not a duration, but an accumulation of unexpected movement.

When a page is loading, elements are often painted before their neighbors arrive. An image placeholder expands when the real image loads. An advertisement pushes down a paragraph that had already rendered. A cookie banner appears over a button the user was about to click. The text you were reading jumps three paragraphs down because a font loaded late and changed the line metrics.

```mermaid
flowchart TD
    A["Image placeholder expands<br/>when real image loads"] --> E["Each shift adds to<br/>the cumulative CLS score"]
    B["Ad loads, pushes<br/>a paragraph down"] --> E
    C["Cookie banner appears<br/>over a button"] --> E
    D["Late font swaps in,<br/>text reflows"] --> E
```

*Every one of these is a separate shift; CLS just adds them up across the whole session.*

Each of these is a layout shift — a visible, unexpected displacement of content that was already on screen. CLS is the cumulative score of those shifts across the entire page session. The scoring formula accounts for both how much of the viewport was affected and how far elements moved; the details of the formula are documented at web.dev and can evolve, so refer there rather than memorizing constants.

What you need to internalize is the felt experience: CLS is not about slowness. It is about the interface moving when you did not ask it to. And the worst version of CLS is not the mildly annoying paragraph-jump while you are reading — it is the button that shifts just as your finger descends, so your tap lands somewhere else entirely. You did not mis-tap. The page moved.

CLS is cumulative, meaning a page that shifts a little bit five times throughout a session scores worse than a page that shifts once. It also measures the page's entire life, not just the load window. A delayed ad that loads thirty seconds in and shoves content around still counts.

### Why These Three and Not a Dozen

Web performance has never lacked for metrics. There are dozens of timing points you can measure: Time to First Byte, First Contentful Paint, Time to Interactive, Speed Index, Total Blocking Time, and many more. The question is: which ones map to moments a real human actually notices and cares about?

LCP, INP, and CLS were chosen because they correspond to three **genuinely distinct perceptual events**:

- "Has the thing I came for appeared?" (loading, LCP)
- "Does the thing respond when I touch it?" (responsiveness, INP)
- "Is the thing staying where I can act on it?" (stability, CLS)

A blended score that averaged all three would be nearly useless for diagnosis. A page with great stability and responsiveness but terrible loading would average out to "decent" — but users are leaving before the content arrives. A page with great loading and stability but bad INP would average to "decent" — but users are rage-tapping unresponsive buttons. Separating the three lets you identify **which promise you are breaking** and work on it specifically.

Every other metric you will encounter in performance work (TTFB, FCP, TBT, TTI) has value as a *diagnostic* or *proxy* — something that helps you understand why a CWV is bad. But the Core Web Vitals themselves are the ones worth holding as the primary scoreboard, because they are the ones that map directly to what a user experiences.

### Lab vs. Field: Two Truths About Your Page

Here is a critical distinction that trips up almost every beginner: there are two completely different ways to measure a page's performance, and they are measuring different things.

**Lab data** is synthetic. You run a tool — Lighthouse, WebPageTest, Chrome DevTools — and it loads your page once, in a controlled environment, with a specific network speed and CPU throttle applied. The result is repeatable, debuggable, and entirely hypothetical. It tells you what performance would be like if a user with exactly those conditions loaded that exact page right now.

Think of lab data as a flight simulator. A flight simulator is enormously useful for training, for reproducing crashes, for testing specific failure modes. But the simulator is not the sky. No real passenger ever experienced your Lighthouse run.

**Field data** is real. It comes from actual users who visited your actual page on their actual devices with their actual network conditions. It is aggregated over time — days or weeks of real visits. Google collects this through the Chrome User Experience Report (CrUX). You can collect it yourself by instrumenting your pages with the `web-vitals` library and sending results to your analytics backend.

Think of field data as the black box recorder. After something goes wrong — or right — the black box tells you what actually happened, in the real world, to real people.

The two will disagree. Your lab score might be excellent because you are running on a fast desktop with a clean cache and a fast connection. Your field score might be poor because a meaningful fraction of your users are on mid-tier Android phones on variable LTE. When they disagree, **field data wins ties**. Field data is what actually happened. Lab data is a hypothesis about what might happen.

This does not make lab data unimportant — it is far better for debugging, because you can reproduce a problem, change one thing, and measure again. But you always hold lab improvements accountable to what they actually do for field scores.

### The 75th Percentile: You Optimize a Distribution

When you look at Core Web Vitals scores, they are not averages. They are reported at the **75th percentile** of real visits. What this means: if you have a thousand visits, sort them from fastest to slowest, and go to the 750th — that is what your score represents. For your page to pass, that 750th visit must be in the "good" range.

This is a deliberate and important choice. Averages are easy to game and easy to misread. A page that loads in one second for 900 users but takes fifteen seconds for 100 users would average roughly two seconds — which sounds fine, but those 100 users had a genuinely bad experience. The 75th percentile ensures that the scoring reflects the experience of users in the slow part of the distribution, not just the majority.

The practical implication: you are not trying to make the *typical* visit fast. You are trying to make **three out of four visits** fast. The slow tail — whether caused by slower devices, worse network conditions, cold caches, or your page behaving differently on the tenth visit than the first — cannot be averaged away.

There are also p95 and p99 tails worth watching, especially for high-traffic pages. A passing p75 can still hide a genuinely miserable experience for users at the 95th or 99th percentile. Passing the threshold is the floor, not the ceiling.

### Rough Thresholds as Pointers, Not Gospel

The web.dev documentation publishes rough numeric thresholds for what counts as "good," "needs improvement," or "poor" for each vital. These change over time as Google recalibrates them against field data, and any specific numbers written here could be stale by the time you read this. **Always verify against the current web.dev documentation.**

What you should internalize as rough orientation rather than memorized constants:

- LCP is in the range of **a couple of seconds** for a good score — fast pages get their main content painted well within two seconds of navigation.
- INP is in the range of **a couple hundred milliseconds** for a good score — most interactions feel instant at this scale; above a few hundred milliseconds users start to notice delay.
- CLS is a **small decimal fraction** for a good score — a score of zero means no unexpected shifting; small fractions mean minor shifts the user might not notice.

The specific cutoffs matter when you are measuring and reporting. As orientation for what "fast feels like" to a user, these rough ranges are what you need right now. Do not tattoo the numbers to memory — look them up fresh when you need them.

### Why a Single Score Is a Summary, Not the Thing

Performance tools often produce a single summary number — a score out of 100, a pass/fail badge, a letter grade. These are useful communications shorthand for stakeholders. They are not the thing you optimize.

Two pages can have identical summary scores and feel completely different. One might have excellent LCP and CLS but sluggish INP — fine when loading, maddening to interact with. Another might have great INP and CLS but mediocre LCP — snappy to use, slow to arrive. Their scores might average to the same number while delivering opposite experiences.

When you use a summary score, treat it as an alarm, not a diagnosis. It tells you something might be worth investigating. It does not tell you what is wrong or what to fix. You always drill into the three individual vitals — and then the diagnostic metrics beneath each — to find the actual problem.

---

## The Workflow (Copy This)

This workflow produces the lesson artifact: a plain-language note about which vital felt worst and when. **Do this before opening DevTools or any performance panel.**

**What you need:**

- Chrome or a Chromium-based browser
- A page you want to evaluate (use a real one — your own project, a competitor, a public site)
- CPU and network throttling turned on

**Steps:**

1. Open Chrome DevTools (F12). Go to the Network tab. Set the throttle to "Slow 3G" or "Fast 3G." Go to the Performance tab (or the Settings gear in Lighthouse) and enable CPU throttling — 4x or 6x slowdown simulates a mid-tier phone.

2. Close DevTools. You do not want to be looking at a panel while experiencing the page as a user.

3. Do a hard reload of the page (Ctrl+Shift+R / Cmd+Shift+R to bypass cache). Sit and watch. Do not click anything. Notice the moment you would have closed the tab in real life if this were a page you found in search results. Notice when the main content — the thing the page is actually about — appeared.

4. Interact with the page deliberately. Click the most important interactive element — a button, a form field, a dropdown. Pause for a half-second after each interaction. Notice whether the page reacted immediately or whether there was a perceptible delay.

5. Watch for layout shifts. Notice any moment where text or elements moved unexpectedly. Note whether any shift happened right as you were about to click something.

6. Before opening any tool: write a paragraph in plain words. Name the worst moment. Was it the wait for the main content? The frozen response to your click? A layout lurch you were not expecting?

7. Now you have your artifact. Open DevTools, run Lighthouse or look at the CrUX data, and see how your felt experience maps to the measured scores.

---

## Produce the Artifact

Write your felt-harm note using this template. Filling it out in plain words — before looking at any score — trains the perceptual muscle that makes the rest of this guide useful.

```
FELT-HARM NOTE
==============

Page: [URL]
Device/network simulated: [e.g., Chrome 4x CPU, Slow 3G]
Date:

LOADING (LCP)
-------------
How long did the main content take to appear?
(e.g., "The hero image was blank for what felt like 4–5 seconds. I saw a gray rectangle.")

Did you feel the urge to reload or leave before it arrived?
[ ] Yes — how many seconds in? ___
[ ] No

RESPONSIVENESS (INP)
--------------------
Which element did you interact with?
(e.g., "I clicked the 'Add to cart' button")

Did the page respond immediately, or was there a noticeable delay?
[ ] Immediate — felt < 100ms
[ ] Slight delay — noticeable but not alarming (~200–400ms)
[ ] Frustrating delay — I wondered if my click registered (> 400ms)

STABILITY (CLS)
---------------
Did any content move unexpectedly while you were reading or interacting?
[ ] No
[ ] Yes — describe: ___

Did any shift cause or nearly cause a mis-tap?
[ ] Yes
[ ] No

VERDICT
-------
Which of the three felt worst on this page, in one sentence?
(e.g., "The biggest problem was INP — clicking the filter dropdown felt completely unresponsive for almost a second.")

If you had to guess the root cause before looking at any tool, what would you guess?
(e.g., "Maybe the button is waiting for a large JavaScript calculation to finish before updating the UI.")
```

The last two questions — your verdict and your guess — are the most important. Forming a hypothesis before you open the profiler is a discipline that will save you hours. When the tool confirms your guess, your mental model is correct. When the tool surprises you, you learn something real.

---

## Pitfalls

**Pitfall 1: Treating the score as the goal.**
The tell: you ship a "fix" that moves the Lighthouse score from 58 to 72, declare victory, and close the ticket without checking whether field scores improved.
Fix: Always close the loop against field data. Lab scores are a leading indicator. Field scores — measured over the following days — are the result. The goal is users having a better experience, not a number on a dashboard.

**Pitfall 2: Conflating INP with load time.**
The tell: you diagnose a slow page, fix the LCP, and assume INP will follow. Users still report the page feels sluggish.
Fix: INP is not a load metric. A page can have excellent LCP and terrible INP. After the main content paints, JavaScript may start running background tasks, hydrating components, or processing deferred work — all of which can block the main thread and make interactions feel frozen minutes into a session. Measure them separately.

**Pitfall 3: Optimizing the average.**
The tell: you look at your analytics dashboard, see that average LCP is 1.8 seconds, and conclude you have no problem.
Fix: Averages hide the tail. Check your p75 specifically — that is the threshold that matters for Core Web Vitals pass/fail. Then look at the p95 to understand how bad the worst experiences are. A 1.8s average can coexist with a 6s p95 if the distribution is skewed.

**Pitfall 4: Trusting lab over field when they disagree.**
The tell: your Lighthouse score is 95 but your CrUX data shows failing LCP. You conclude the CrUX data is wrong or the users are on bad networks and that's not your problem.
Fix: Field data is the ground truth. When lab is good and field is bad, that is a signal your lab setup does not reflect real user conditions — you need to investigate which users are failing, what devices and networks they are on, and whether your lab throttle settings match that reality. "Not your problem" is not a valid position when those users are real people who visited your page.

**Pitfall 5: Reciting thresholds as gospel.**
The tell: you tell a colleague "LCP must be under 2.5 seconds" as if that is a law of physics, and base architectural decisions on the exact cutoff without verifying the current docs.
Fix: Thresholds are calibrated against real-world data and updated by Google periodically. Always link to the current web.dev documentation when sharing numbers. Internalize the rough order of magnitude — a couple of seconds, a couple hundred ms, a small decimal — and look up the precise current values when they matter.

**Pitfall 6: Measuring a page only once and only with a warm cache.**
The tell: you run Lighthouse from your developer laptop, on a fast connection, with browser extensions disabled, and the cache populated from your earlier development work.
Fix: Always test with a cleared cache (simulate a first visit), apply real throttling, and run multiple times. Single runs have variance. Developers' machines and connections are dramatically better than median user conditions. The page you experience in development is not the page your users experience.

---

## Terms Used

- **Core Web Vitals (CWV):** Google's deliberately small set of three user-centric metrics — LCP, INP, and CLS — each mapping to a distinct moment a real user feels something go wrong.

- **Largest Contentful Paint (LCP):** The loading vital. Measures the time from navigation start until the largest image or text block visible in the viewport finishes rendering. The felt harm is staring at a blank page or spinner.

- **Interaction to Next Paint (INP):** The responsiveness vital. Measures the latency from a discrete user interaction — tap, click, keypress — to the next visual update the browser presents in response. The felt harm is a frozen, unresponsive UI.

- **Cumulative Layout Shift (CLS):** The stability vital. A score accumulating the unexpected movement of already-painted content during the page's life. The felt harm is content lurching so you mis-tap.

- **Lab data:** Performance measured from one synthetic, controlled, repeatable load — a flight simulator. Ideal for reproducing and debugging specific problems, but hypothetical about real users.

- **Field data:** Performance collected from real users in their real conditions, aggregated over time. The ground truth. What people actually experienced.

- **Real User Monitoring (RUM):** Instrumenting actual visitors to collect field performance data from their real sessions, devices, and networks.

- **75th percentile (p75):** The threshold at which field vitals are judged: at least three of four real visits must be good. You optimize a distribution, not an average.

- **Percentile tail (p95/p99):** The slow end of the distribution representing the worst real experiences. A passing p75 can still hide a miserable tail for users on bad devices or networks.

- **First Contentful Paint (FCP):** When the first piece of any content — any text or image — paints. An early loading milestone, not itself a Core Web Vital. Useful as a diagnostic, not a primary target.

- **Total Blocking Time (TBT):** A lab-only metric summing main-thread blockage beyond 50ms between FCP and interactivity. Used as a lab proxy for INP but not identical to it.

- **Time to First Byte (TTFB):** The gap between requesting the document and the first byte of the response arriving. A slow TTFB delays everything downstream and is often a backend or network problem.

- **CPU and network throttling:** DevTools settings that simulate slower devices and connections, so a lab trace reproduces conditions closer to what slower real users experience.

---

## Going Deeper

**Read:**
- web.dev/vitals — the canonical, current reference for LCP, INP, and CLS definitions and thresholds. Read this now if you have not. It is short and authoritative, and the thresholds in it supersede any number you encounter in third-party articles.
- web.dev/crux — an overview of the Chrome User Experience Report, which is how Google collects field data at scale.

**Practice:**
- Repeat the workflow from this lesson on three different pages: one you own, one from a competitor in your industry, and one that is generally considered well-optimized (a major news site or large e-commerce retailer). Notice how differently the three harms manifest across domains. A media-heavy page will likely have different failure modes than a JavaScript-heavy single-page app.
- After forming your hypothesis in plain words, run Lighthouse and see which vital scores worst. Notice when your felt prediction matches the tool and when it surprises you. Both outcomes are useful.

**Bridge to Rung 2:**
You can now name what went wrong. But naming it is not the same as knowing why it happened or how to fix it. To answer those questions, you need to understand how a page actually assembles — from the moment a user types a URL to the moment pixels appear on screen. The next lesson walks through that load story step by step: what TTFB means for everything that follows, how the browser turns HTML and CSS into a visible page, and what a network waterfall actually shows you. Once you can read the waterfall, you can trace the felt harm you identified in this lesson back to its specific cause.
