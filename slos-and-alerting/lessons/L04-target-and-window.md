# Rung 4 — Choosing a Target and Sizing the Window

> **A target you've never hit is not a target — it's a wish**: set your SLO from measured reality, pick a window whose shape drives the right incentives, then translate the number into concrete allowed failure.

**Tier:** Novice  ·  **Lesson handle:** A justified SLO target and window for one SLI: measured baseline, window length and rolling/calendar choice with its incentive, and the concrete allowed-failure amount.

---

## Intuition

Picture yourself signing up for a marathon. You've been running for three months. Your best long run was two hours and forty minutes. Your coach asks: "What's your race-day goal?"

Two kinds of people answer that question.

The first kind says "Sub-three hours sounds good. That's a round number. That's the kind of time a real runner posts." They've never run three hours. They just like how it sounds on a race bib. They will almost certainly blow up at mile eighteen, walk the last eight miles, and cross the line in three hours forty-five — demoralized, injured, and no clearer on whether their training is actually working.

The second kind pulls out a training log. Their last four long runs were 2:38, 2:41, 2:44, 2:40. Consistent. They say: "I'll target 2:35 — a small stretch below my sustained pace. If I hit it, I'll tighten to 2:30 next season." They set a goal they're already almost achieving, with a little room to grow. They cross the line at 2:34. They have real data. They tighten.

SLO targets work identically. The "four nines" crowd is runner number one. The engineering team that instruments their SLI, watches it for a few weeks, and sets the target just below sustained measured performance is runner number two.

The window is the length of the marathon course. A 5K (short window) tells you a lot about today — but one bad hill poisons your average, and by tomorrow you've forgotten it. A full marathon (long window) is stable and meaningful, but a cramp at mile five still hurts your average at mile twenty-six.

And then there's the shape of the course. A rolling window is like running on a treadmill that continuously scrolls forward — yesterday always falls off the back as today gets added to the front. A calendar window is like a race that resets at midnight on the first of every month: whatever you did on January 31st is gone on February 1st. That reset creates a strange incentive. We'll come back to it.

---

## What's actually happening

### Why measured reality beats aspiration

When you instrument an SLI — say, the fraction of API requests that return a successful response within 500 ms — you get a number. Not a target. A measurement. Over a few weeks that measurement settles into a range. Maybe it's 99.92% on a normal day, 99.85% during a weekly batch job, and 99.97% in the small hours.

That range is your baseline. It is the most important input to your SLO, and it is almost never consulted by teams setting SLOs for the first time.

If your sustained measured performance is 99.92%, setting a target of 99.99% does not make your service more reliable. It makes your error budget perpetually exhausted before you've done anything wrong. Every week you'll be "in violation" of an SLO you have no plausible path to meeting this quarter. The target loses credibility. Teams stop looking at it.

If instead you set the target at 99.9% — just below your typical worst week — you are setting a commitment you can keep right now. Your budget stays healthy during normal operations. When something unusual happens and performance degrades to 99.88%, you notice, because you actually crossed a line you can normally stay above. The alert means something.

The right target is not "the number that sounds impressive." It is "the number that separates normal operations from genuine degradation."

### Tightening over time is the whole point

Setting the target from baseline is not the same as declaring victory. The baseline is your starting line. Over the next quarter, you work to eliminate the sources of badness — the weekly batch job that spikes latency, the memory leak that causes a restart every ten days, the third-party dependency whose errors you're absorbing into your own SLI. As you fix those, the baseline improves. Then you tighten the target to match.

A target is a commitment you can keep this quarter, not a billboard about your ambitions. Tightening it over time is how you make real progress: you have evidence the improvement is durable before you commit to maintaining it.

### The window lever

The measurement window is a dial with two independent settings: length and shape.

**Length** controls how sensitive the SLO is to events over time.

A short window — say, seven days — reacts quickly. If you have a bad afternoon, it shows up fast and dominates your compliance for several days. That sounds good — fast feedback — but it means a single unusual event can put you in apparent violation before you've had a chance to respond and recover. It also means the window forgets quickly. That three-hour outage from ten days ago is completely invisible. Teams often find this either produces alert fatigue (everything's always in violation because the window is small and unforgiving) or false complacency (disaster from two weeks ago is already gone).

A long window — twenty-eight or thirty days — smooths out noise. A bad afternoon degrades your monthly compliance number by a much smaller fraction. You don't panic. But the flip side is that bad events linger. An outage on the second of the month is still weighing on your compliance on the twenty-eighth. The window's sluggishness works against you when you're trying to confirm that a fix actually worked — you may have fixed the root cause two weeks ago, but the window still shows you partially in violation.

Twenty-eight days (four weeks, often aligned with billing cycles) is a common default for services with real user-facing SLAs. It matches the rhythm at which most businesses think about reliability commitments to customers. It's resistant to noise without being so long that it completely hides month-scale trends.

There's no universally right window length. The question is: how quickly does the business need to know about a sustained degradation? And how much do you want individual bad days to dominate the signal?

**Shape** controls the incentive structure.

A rolling window is continuous. "The last 28 days" means today's data is always part of the calculation, yesterday's data is still in it, and data from 29 days ago just dropped off the back. The window rolls forward constantly. There is no reset.

A calendar window resets on a fixed boundary — usually the first of the month. Whatever happened in January is gone on February 1st regardless of how bad it was. New month, fresh slate.

Calendar windows create an insidious incentive. Suppose it's the twenty-second of the month and your error budget is nearly exhausted. You have eight days left in the month. If you ship a risky deployment and it causes an incident, you burn the last of the budget and potentially blow the SLO — but in eight days, you reset. The rational (if perverse) response is: push everything risky into the last week of the month. If it goes wrong, the calendar bails you out.

Rolling windows eliminate this incentive. There is no amnesty at midnight on the first. A bad day's badness lingers in the window for its full length no matter when in the month it happened. Teams that have moved from calendar to rolling windows often report that end-of-month cowboy deploys simply stop — the incentive to coast is gone.

The conventional wisdom in reliability engineering has moved toward rolling windows for this reason. Calendar windows still appear in contractual SLAs (because billing cycles are calendar-aligned and legal teams are comfortable with them), but the internal SLO that your team actually manages against should usually be rolling.

### Translating a target into allowed failure

This is arithmetic, and it's worth doing explicitly every time you set a target, because the raw number is easy to misread.

A target expressed as a percentage has a direct translation to allowed failure over the window.

For a 28-day window:
- 28 days × 24 hours × 60 minutes = 40,320 minutes of total time in the window.
- An SLO of 99.9% means you are allowed 0.1% of time to be "bad."
- 0.001 × 40,320 = 40.32 minutes of allowed bad time per 28-day window.

That's it. Forty minutes. Per month. If your service suffers a single incident that takes forty-five minutes to resolve, you've blown your monthly allowance. If you deploy three times per week and each deploy has a one-minute window of elevated error rate during restarts, you burn about twelve minutes in a typical four-week period — leaving you twenty-eight minutes for actual incidents.

```javascript
const windowMinutes = 28 * 24 * 60;      // 40,320
const sloTarget = 0.999;
const allowedBadMinutes = windowMinutes * (1 - sloTarget);  // 40.32
```

Do the same math for requests if your SLI is event-based rather than time-based. If you handle ten million requests per day over a 28-day window, that's 280 million total requests. At 99.9%, you're allowed 280,000 bad requests in the window. That sounds large — until you realize a single bad deploy that fails one in ten requests for two minutes at peak traffic can burn tens of thousands of them.

The act of translating the percentage into a concrete count or duration almost always produces a reaction. Sometimes: "That's way tighter than I realized. We'd never survive this." Sometimes: "That's surprisingly generous. We could handle a real incident and still be fine." Either reaction is useful. That's the sanity check.

### The two-direction sanity check

Before you commit to a target, ask two questions in sequence.

First: can the business survive the allowed failure? If your SLO translates to forty minutes of badness per month, is there a credible scenario where forty-one minutes of badness causes serious harm to customers or revenue? If yes, your target is too loose — tighten it. If no, you have a realistic target that leaves room to operate.

Second: can the team actually achieve this target? Have you sustained this level of performance over the last few months? If your measured baseline is 99.92% and you're proposing 99.9%, you are well within proven territory. If your baseline is 99.5% and you're proposing 99.9%, you are proposing a five-fold reduction in badness that requires real infrastructure work first — work that should be scoped and scheduled before the target is formally adopted.

Both sanity checks have to pass. A target that is fine for the business but impossible for the team produces the same outcome as an aspirational billboard: it's ignored after the first week it's blown.

### The relationship to SLAs

If your service has a contractual SLA with customers — a promise with consequences, typically financial — the SLO should sit above it with a buffer. This was covered in Rung 2, but it's worth reinforcing here: the SLO is the internal tripwire. The SLA is the external commitment. The buffer between them is the space in which your team can notice a problem, respond, fix it, and confirm recovery — before you've broken a promise to a paying customer.

How large should the buffer be? It depends on your incident response time. If your team can typically detect and resolve reliability events within a few hours, a day or two of SLO-to-SLA buffer is often enough for a monthly window. The point is that the numbers are not the same, and the SLO is always the more stringent one.

---

## The workflow (copy this)

Follow these steps in order for one SLI you want to formalize into a full SLO.

**Step 1: Pull measured performance for the last four to eight weeks.**
Look at the SLI you defined in Rung 3. What is its actual measured value? Not "what do we think it is" — what does the data say? Pull daily or weekly aggregates. Find the range: typical day, best week, worst week.

**Step 2: Identify the sustained floor.**
The sustained floor is the worst performance level your service reliably maintains during normal operations — not your peak disaster, but your reliable bad week. Draw a line there. That is roughly where your SLO target should sit.

**Step 3: Set the target at or just below the sustained floor.**
Give yourself a small margin below the floor. Not so much that the SLO is trivially comfortable, but enough that a single rough day doesn't blow it. You want the SLO to be achievable with current infrastructure, not aspirational.

**Step 4: Choose window length.**
Default to 28 days unless you have a strong reason otherwise. Consider: how often does the business think about reliability? What billing cycle do your customer SLAs follow? A shorter window (7 days) may make sense for very fast-moving services where a month of history is irrelevant. A longer window (90 days) may make sense for very stable services where monthly noise is too loud.

**Step 5: Choose rolling or calendar.**
Choose rolling unless a contractual or legal constraint forces calendar. Document why if you choose calendar, because you'll need to actively counter the coast-at-month-end incentive.

**Step 6: Translate the target into concrete allowed failure.**
Do the arithmetic. For a time-based SLI: minutes in window × (1 - SLO target). For an event-based SLI: events in window × (1 - SLO target). Write both numbers down.

**Step 7: Run the two-direction sanity check.**
Can the business survive that failure amount? Can the team achieve the target? If either check fails, adjust the target and re-translate.

**Step 8: Document the justification.**
Write one short paragraph that says: measured baseline was X, we set the target at Y because Z, we chose a W-day rolling window because V, and the allowed failure translates to roughly N minutes or M requests per window.

**Step 9: Set a review date.**
SLOs should be reviewed quarterly, or after any significant architectural change. Calendar the review now.

---

## Produce the artifact

```
SLO Target & Window Justification
==================================

Service / component:
SLI being targeted:
  (paste the SLI spec from Rung 3, one sentence)

Measured baseline (last 4-8 weeks):
  Typical performance:       _______ %
  Best week:                 _______ %
  Worst week (normal ops):   _______ %
  Data source / tool:        _______

Proposed SLO target:         _______ %
  Rationale (why this number):
    [ ] Set at/just below worst-week floor
    [ ] Verified we have hit this level for __ of the last __ weeks
    [ ] Represents a realistic commitment, not an aspiration
    [ ] Has a buffer below any contractual SLA (SLA target: ______)

Measurement window:
  Length:    _______ days
  Shape:     [ ] Rolling   [ ] Calendar
  Rationale: _______

Allowed failure (translated):
  Window size in minutes:    _______ min
    (days × 24 × 60)
  Allowed bad minutes/window: _______ min
    (window minutes × (1 - target))
  -OR- if event-based:
  Total events in window:    _______
  Allowed bad events:        _______

Sanity checks:
  [ ] Business can survive _______ min / _______ events of badness per window
      Evidence / reasoning: _______
  [ ] Team has sustained _______ % or better for __ of the last __ weeks
      Evidence / reasoning: _______

Review date:   _______
Owner:         _______
```

Fill every field. Leave none blank — a blank field is an assumption you haven't examined.

---

## Pitfalls

**Pitfall 1: The aspirational round number**
The tell: Your target is 99.9% or 99.99% and when asked why, the answer is "that's what good services have" or "our VP wanted four nines." No one has checked whether the service has ever sustained that level.
Fix: Pull four weeks of measured SLI data before you write a single digit into the target field. The target must be justifiable from data, not from aesthetics. If four nines is genuinely where your baseline sits, great — write that down as the justification. If it's not, you're writing fiction.

**Pitfall 2: Window too short — noise becomes signal**
The tell: You set a 3-day or 7-day window and now the on-call team is getting SLO burn alerts every Tuesday because of a known maintenance window, and again every Friday because traffic is lower and statistical noise dominates at small denominators.
Fix: Lengthen the window. A short window has real uses — fast feedback during an active incident — but as the governing window for your SLO, it will produce alert fatigue and cause teams to start ignoring the budget entirely. 28 days is a reasonable default for most user-facing services.

**Pitfall 3: Window too long — slow to learn, slow to act**
The tell: You set a 90-day window because it "smooths out noise." Now your SLO compliance number barely moves after incidents, and engineers have stopped looking at it because it never seems urgent until suddenly you realize the entire quarter is shot.
Fix: The window should be long enough to be stable, short enough to be actionable. If a major incident today wouldn't meaningfully move your compliance number for weeks, the window is too long to drive behavior. 28-30 days hits the sweet spot for most services.

**Pitfall 4: Calendar window coasting**
The tell: Your deploy frequency mysteriously spikes in the last four days of every month. Post-incident reviews note that the month's error budget was already spent before the incident that finally got escalated.
Fix: Switch to a rolling window. If you can't (contractual constraints), at minimum make the coast-at-month-end incentive visible — put the budget remaining and days remaining both on the team dashboard, so the "eight days left, budget nearly spent" situation is obvious to everyone, not just someone who goes looking for it.

**Pitfall 5: Setting a target you have never hit**
The tell: You measure baseline, find you've been running at 99.5%, and set the target at 99.9% anyway because the business "needs" it. The error budget is blown in week one and never recovers.
Fix: Separate the target from the aspiration. The target is where you are (or just below). The aspiration is where you want to be. Write down both — but only the target goes into the SLO. Put the aspiration in the roadmap with the concrete reliability investments required to close the gap. Set the SLO to the aspiration only after you've sustained that level in production.

**Pitfall 6: Translating the percentage but never asking if you can survive it**
The tell: Everyone accepts 99.9% because it "sounds right," but no one does the arithmetic. Later, a forty-minute incident causes a major customer escalation because it turned out that forty minutes is catastrophic for that customer's workflow — and you've now burned your entire monthly allowance in a single event.
Fix: Always do the concrete translation and then ask, out loud, whether the business can survive the allowed failure amount. If the answer is no, tighten the target. If the allowed failure is genuinely survivable, write that reasoning down — it will be useful when you're sitting in a post-incident review trying to explain why an outage of this length was within acceptable bounds.

---

## Terms used

- **SLI (Service Level Indicator):** The actual measured ratio of good events to valid events for a specific behavior of your service. The raw measurement — not the target.

- **SLO (Service Level Objective):** The chosen reliability target for an SLI, expressed as a threshold the ratio must stay above over a defined window. An internal commitment the team makes to itself (and implicitly to the rest of the business).

- **SLO target:** The specific percentage threshold in an SLO (e.g., 99.9%). The line above which the SLI ratio must stay to be "in compliance."

- **Measured baseline:** The actual observed performance of an SLI over a recent historical period — typically the last four to eight weeks — used to anchor the SLO target in reality rather than aspiration.

- **Measurement window:** The span of time over which SLI data is aggregated to compute compliance. Determines how quickly the SLO reacts to events and how long events linger.

- **Rolling window:** A window that continuously advances — "the last 28 days" always means the 28 days ending right now. Events age out naturally; there is no calendar reset.

- **Calendar window:** A window that resets on a fixed calendar boundary (typically the first of the month). Creates an incentive to take risks late in the cycle, since a reset is coming.

- **Allowed failure:** The concrete amount of badness (minutes, requests, bytes, etc.) that the SLO permits within a window before compliance is broken. Computed as: total window size × (1 − SLO target).

- **Error budget:** The total allowed failure for a window expressed as a resource that can be "spent" on risk — deployments, experiments, known flaky dependencies. The flip-side framing of the SLO target. (Explored in depth in Rung 5.)

- **Number of nines:** Shorthand for SLO targets expressed as 99%, 99.9%, 99.99%, etc. Often used aspirationally ("we need four nines") when it should be derived from measurement.

- **SLA (Service Level Agreement):** A contractual commitment to customers, typically with financial consequences for breach. Should sit below the internal SLO target so the SLO triggers before the SLA is at risk.

- **Velocity vs reliability tradeoff:** The fundamental tension between moving fast (deploying often, taking risks) and staying reliable (keeping the SLO in compliance). A healthy error budget funds velocity; an exhausted budget demands caution.

- **Availability SLI:** A specific type of SLI measuring the fraction of time or requests for which the service is successfully responding.

- **Latency SLI:** A specific type of SLI measuring the fraction of requests that complete within a defined latency threshold.

- **Percentile (p99, p99.9):** A statistical threshold: p99 means 99% of measured values fall at or below this number. Used in latency SLIs to capture tail behavior rather than averages.

---

## Going deeper

**Read:** The original Google SRE Book chapter on Service Level Objectives (freely available at sre.google/sre-book) covers the translation from baseline to target and the window-shape tradeoffs in depth. The companion SRE Workbook adds worked examples with concrete arithmetic.

**Practice:** Take the SLI spec you produced in Rung 3. Pull whatever monitoring data you have for it — even a week of rough numbers is enough to start. Fill in the artifact template above. The goal is to touch every field with real data, not ideal data.

**Practice:** Do the allowed-failure arithmetic for three different targets — one that's genuinely aspirational, one that matches your baseline, and one that's deliberately comfortable — and write down the concrete failure amounts for each. Notice how the numbers feel different when they're minutes and requests rather than percentages.

**Bridge to Rung 5:** You have now committed to an SLO: a target, a window, and a concrete allowed-failure amount. That allowed-failure amount is not a forbidden zone — it is a budget. You are permitted, by design, to burn some of it. The next rung flips the SLO from a compliance threshold into a resource your team can spend intelligently. A healthy remaining budget is permission to take risk. An exhausted budget is a signal to slow down. Rung 5 explains how that spending actually works and why it resolves the oldest conflict in software delivery.
