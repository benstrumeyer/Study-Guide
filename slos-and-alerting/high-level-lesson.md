# SLOs, Error Budgets & Alerting — What To Do When the Numbers Move

Reliability engineering answers one question at ten levels of depth: since perfect reliability is impossible and not even desirable, how do you decide how good is good enough, measure that honestly from the user's side, spend the gap as a budget, and wake a human only when a human is truly needed? By the end of this lesson you'll be able to reframe any service's uptime as a measurable ratio, write precise SLIs, set defensible SLO targets and windows, compute and spend an error budget, write a policy that gives that budget teeth, design alerting that pages on symptoms instead of noise, build burn-rate alerts that catch both spikes and slow leaks, stand up a humane on-call/runbook/dashboard layer, and finally assemble all of it into a reliability program you can defend to a skeptical executive. Each level leans on the vocabulary and hard truths of the ones below it — work through them in order.

**How to use this lesson:** Read it top to bottom once for the whole arc, then treat each level as something you can be quizzed on aloud — the "Teaching" sections carry the substance; the "Prove it" lines are hands-on exercises you can talk through rather than write. Ask to go deeper on any level's mechanisms, pitfalls, or worked numbers at any time.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | See reliability as a ratio of good events to total events, not an up/down binary; know why 100% is the wrong target |
| 2 | Beginner | Cleanly distinguish SLI (measurement) / SLO (internal target) / SLA (external contract) and their ordering |
| 3 | Novice | Write a precise SLI spec: event, good criteria, valid set, percentile, vantage point |
| 4 | Novice | Set an SLO target from measured baseline and choose a window (length + rolling/calendar) |
| 5 | Intermediate | Compute the error budget and treat remaining budget as permission to take risk |
| 6 | Intermediate | Write a tiered error-budget policy with an owner and an escape hatch |
| 7 | Advanced | Alert on user-facing symptoms, not machine-internal causes; audit and cut noisy alerts |
| 8 | Advanced | Design multi-window, multi-burn-rate alerts that catch both spikes and slow leaks |
| 9 | Expert | Build humane on-call, real runbooks, top-down dashboards, and blameless postmortems |
| 10 | Master | Scope which services deserve this machinery and defend the whole program to a VP |

---

## Level 1 — Reliability Is a Number, Not a Vibe

**Capability:** See reliability as a ratio, not a binary; know why 100% is the wrong target.

**Concepts in this level's cluster:** the fundamental ratio (good events / total events), why "is it up?" fails, the analog reality behind the binary status page, number-of-nines arithmetic, and the case against 100%.

**Teaching**

Ask "is the service up?" and you get a comforting lie. A real distributed system is never cleanly up or down — at any instant it's serving most users fine, erroring for a few, and crawling for a handful behind a slow shard or distant region. Different users hit different infrastructure, different network conditions, and different code paths; failures are rarely total, they're partial and localized. The honest question replaces "is it up?" with "what fraction of the things users tried actually worked?" That fraction — **good events divided by total events** — is the entire foundation of the field. Everything downstream is elaboration on this one ratio.

"Up or down" checks (ping the homepage, check CPU, check that the process is running) are all diagnostic signals, but none of them measures reliability as the user experiences it: a homepage ping hits your fastest path and a monitoring agent's local network, not a user on a distant, degraded replica; CPU tells you about strain, not whether requests succeed; a running process says nothing about whether it's serving correct responses.

Once you accept reliability is a continuous, measurable ratio, the second half of the lesson lands: **100% is the wrong target**, not just unreachable but actively undesirable. The cost of each additional "nine" grows roughly exponentially — going from three nines to four nines is a ten-fold reduction in failure rate, and four to five nines repeats that lift — while the user's ability to *perceive* the improvement below a certain point vanishes entirely. Their own flaky wifi, crashing browser, and overloaded phone already inject more failure into their experience than your backend could ever remove. Chasing the sixth nine also forbids planned maintenance, and it burns engineering hours that would help users more if spent on features — an **opportunity cost** hidden inside every extra nine. "Number of nines" (99% = two nines, 99.9% = three, 99.99% = four) is useful shorthand, but the target should be set by what users actually need and can perceive, not by how impressive the digits sound. The mental model to adopt: reliability is a **tunable, costed number** — spend just enough to satisfy users, and treat every nine past that as a tax on the roadmap.

**Prove it:** Pick a service you know. Write a half-page note: (1) why "is it up?" fails to capture its real reliability, (2) a ratio-based definition of "working" for it in plain words, (3) two sentences on why 100% would be the wrong target for it specifically.

---

## Level 2 — SLI, SLO, SLA: Three Words That Are Not Synonyms

**Capability:** Cleanly define and order the three terms; explain why the SLA sits below the SLO.

**Concepts in this level's cluster:** SLI as measurement, SLO as chosen internal target + window, SLA as external contract with consequences, the measure→aim→promise ordering, and the headroom argument for why SLA < SLO.

**Teaching**

These three acronyms get used interchangeably by people who should know better, and the confusion is fatal because they sit at three different layers of reality. Think of a thermostat: the thermometer reading is a **fact** you didn't choose — that's the **SLI** (Service Level *Indicator*), a measurement like "the proportion of requests served in under 300ms," computed as good events over valid events, from a real system, at a real vantage point. The thermostat setting is a **decision** you made — that's the **SLO** (Service Level *Objective*): an internal target for that SLI over a defined window, e.g. "99.9% over 28 days." Nobody sues you for missing an SLO; it triggers internal process, not legal consequence. The lease clause promising a minimum temperature with a rent-credit penalty is the **SLA** (Service Level *Agreement*): an external contract, usually with a paying customer, that carries named consequences — credits, refunds, breach clauses — when violated.

The ordering is: **measure the SLI, aim at the SLO, promise the SLA** — and the SLA is always set *looser* than the SLO. This isn't dishonesty toward customers; it's engineering prudence. If your SLO is 99.9% and your SLA is also 99.9%, a single bad week simultaneously blows your internal target and breaches a paying contract — no warning layer, no time to communicate proactively with affected customers. Set the SLA meaningfully below the SLO (a common approach: look at your worst historical month and set the SLA below even that), and you get headroom — space in which real variance can happen without becoming a financial or legal event. The single most common trap is an **SLA with no SLO behind it**: sales promises "99.9% uptime" in a contract with no internal monitoring, error budget, or target backing it up. The first time a customer asks for a credit, engineering scrambles to reconstruct uptime from raw logs and can't even agree what the number means. The SLO's error budget is supposed to be the early-warning system that lets you see an SLA breach coming before it happens — an SLA with no SLO is flying blind over a real financial obligation.

Not every service needs an SLA — internal, non-customer-facing services typically have SLIs and SLOs but no external contract, and that's correct; SLAs make sense where a paying customer has leverage to enforce a promise.

**Prove it:** For one service, write all three for the same dimension: the SLI (precise measurement), the SLO (internal target + window), the SLA (looser external promise + consequence), plus one sentence on why the SLA sits below the SLO.

---

## Level 3 — Writing an SLI That Measures the User's Experience

**Capability:** Turn a vague reliability wish into a precise, computable SLI spec.

**Concepts in this level's cluster:** event / good / valid, the six SLI categories (availability, latency, correctness, freshness, throughput, durability), percentile vs. mean and the long tail, and measurement vantage point.

**Teaching**

"The service should be fast and reliable" is a feeling. An SLI is a rule precise enough that two engineers, given the same raw logs, compute the same number independently — like a soccer referee's exact, pre-agreed line rule rather than a vibe about whether the shot "looked good." Every SLI reduces to good events over **valid events**, and the precision lives entirely in how carefully you define both halves.

**Event**: the smallest unit of user interaction a user would notice failing — one HTTP request, one page load, one job run — not a big aggregate like "a session," which hides the granularity needed for diagnosis and must be countable from data you actually have.

**Good**: concrete, testable criteria, never a feeling. For status: which codes count (2xx generally good, 5xx generally bad, 3xx/4xx need explicit decisions). For latency: a **percentile**, never a mean — this is one of the most important ideas in the whole discipline. A mean of 445ms can hide a distribution where 900 of 1,000 requests took 50ms and 100 took 4 seconds; the mean says "a bit slow," the p99 says "one in a hundred users waited four full seconds." The long tail — the slow, worst-off slice of the distribution — is disproportionately made of your highest-traffic users, users on bad networks, and users deep in long sessions; averaging over it erases exactly the people you should care most about. p50 is a sanity check, not an SLI; p99 is the standard for interactive services; p99.9 is for the most latency-sensitive flows (payments, auth), though it gets statistically noisy at low traffic volumes. For correctness: does the response body actually contain the right answer, not just a 200? For freshness: is the data within an agreed staleness bound?

**Valid set**: everything you're willing to be held accountable for, with explicit, justified exclusions — health checks and synthetic monitors (a restarting pod isn't a user experiencing anything), client-cancelled requests (a browser navigating away isn't your failure), non-user traffic (internal calls, load tests, migration scripts), and known-invalid inputs where a 4xx is correct behavior, not a reliability failure. Every exclusion needs a one-sentence justification; unjustified exclusions are how you lie to yourself in your own favor.

**The six categories** — availability (did it respond?), latency (was it fast?), correctness (was it right?), freshness (how stale?), throughput (could it handle the volume?), durability (is the data still retrievable?) — are a menu, not a checklist; most services need two or three, matched to the failure modes users actually complain about.

**Vantage point** changes the truth you see. Load-balancer/edge measurement is easy but blind to DNS, client network, and rendering time. Server-side instrumentation gives control and correctness/freshness signal but is blind to everything outside the process. **Real-user monitoring (RUM)** — telemetry from the actual browser or app — captures the true end-to-end experience including network and render time, at the cost of noise from device diversity and the need for sampling. Pick one vantage point per SLI, document it, and don't blend measurements from different vantage points into one ratio — you'll lose track of what you're actually measuring.

**Prove it:** Write a complete SLI spec for one user journey — event definition, good criteria with concrete thresholds, valid set with explicit exclusions, percentile choice if latency, and measurement vantage point — precise enough someone else could compute it from your logs.

---

## Level 4 — Choosing a Target and Sizing the Window

**Capability:** Set a defensible SLO target and window, and translate it into concrete allowed failure.

**Concepts in this level's cluster:** measured baseline over aspiration, tightening over time, window length tradeoffs, rolling vs. calendar windows and their incentives, and translating a target into allowed failure.

**Teaching**

The wrong move is picking a round, impressive-sounding number — "let's say four nines" — with no relationship to what your system actually does. The right move: instrument the SLI, watch it for weeks, find your **measured baseline** — specifically the sustained floor, your reliable *bad* week, not your best day — and set the target at or just below that floor. This gives you a target you're already meeting (so the budget is real, not perpetually blown from day one) and a target you can *tighten* over time as you earn real improvement, which is healthier than promising a number you can't hit and staying underwater indefinitely. A target is a commitment you can keep this quarter, not a billboard about ambition.

The **window** is a dial with two settings. **Length**: a short window (days) reacts fast and forgives fast — one bad afternoon dominates it, then vanishes; a long window (28–30 days, often matched to a billing cycle) is stable and resistant to noise, but a bad day lingers in the math for the full month, and confirming a fix worked feels sluggish. 28 days is a common default because it's noise-resistant without hiding month-scale trends. **Shape**: a **rolling window** ("always the last 28 days") slides forward continuously with no reset — a bad day's badness lingers for its full length no matter when it happened. A **calendar window** (resets on the 1st) is easy to report to the business but creates a real perverse incentive: near month-end, with budget already low and only days left before the reset wipes the slate, teams are tempted to push risky changes late in the cycle, betting the calendar will bail them out if it goes wrong. Rolling windows eliminate that "coast to the reset" incentive; calendar windows tend to survive only in contractual SLAs where legal/billing alignment matters.

Once you have a target and window, **translate the percentage into concrete allowed failure** — this arithmetic is simple but essential, because raw percentages are easy to misread. For a 28-day window: 40,320 total minutes; a 99.9% SLO permits 0.1% × 40,320 ≈ 40 minutes of badness for the whole month. For an event-based SLI: (1 − target) × total events in the window. Then run the **two-direction sanity check**: can the business survive that much allowed failure (if not, tighten), and can the team actually sustain that level given its measured history (if not, either loosen the target or invest in reliability work first, scheduled explicitly, before adopting the tighter number)? If the service has an SLA, the SLO must sit above it with a buffer sized to your actual incident-response time — enough room to detect, respond, and confirm recovery before a promise to a customer is broken.

**Prove it:** Choose an SLO target and window for your Level 3 SLI. State the measured baseline you're anchoring to, the window length and rolling/calendar choice with its incentive consequence, and translate the target into the concrete allowed-failure amount over that window — then say in one sentence whether it's survivable.

---

## Level 5 — The Error Budget: Unreliability You're Allowed to Spend

**Capability:** Compute the error budget and use remaining budget as a permission system for risk.

**Concepts in this level's cluster:** the SLO-to-budget subtraction, budget as event count vs. equivalent downtime, budget as the currency that resolves velocity-vs-reliability, budget remaining as permission to take risk, and what actually counts toward the budget.

**Teaching**

This is the conceptual hinge of the whole discipline. If your SLO is 99.9%, the remaining 0.1% is not a forbidden zone — it is a **budget**: the amount of failure you are explicitly *allowed* to incur before anyone should be alarmed. The conversion is one subtraction: allowed failure rate = 100% − SLO target. Denominate it however makes it feel real: as a **bad-event count** (0.1% of 10 million requests in the window = 10,000 allowed bad requests) or as **equivalent downtime** (0.1% of a 30-day month's 43,200 minutes ≈ 43 minutes). Both represent the same budget; use whichever unit your audience — engineers watching a dashboard, or executives thinking in outage-minutes — grasps faster.

The power of this reframe is what it does to organizational conflict. Before error budgets, reliability and velocity were framed as enemies with no shared unit of measurement: developers wanted to ship, operators wanted stability, and every disagreement was a values argument. The budget converts it into accounting: "we have 21,000 bad events remaining; this risky migration historically costs about 2,000; do we want to spend 10% of our remaining budget on it?" Both sides speak the same language, and the number — not seniority or volume — settles the question.

**Budget remaining is permission to take risk.** With a full or near-full budget, you should be shipping aggressively, running the risky migration, doing the chaos experiment — that's exactly what the budget is *for*. As budget drops to the middle range, normal caution applies and you start watching burn rate (Level 8). At low budget, the signal reverses: freeze changes to the code paths your SLI measures, prioritize reliability work, stop shipping features into a service with little runway left. None of these thresholds are universal — they're starting points a team tunes to how its budget actually depletes, and Level 6 turns them into an enforceable policy.

A crucial mindset shift: **a fast, ten-minute burn is not categorically worse than a slow two-week leak** — both cost the same currency. A bad deploy that burns a week's budget in ten minutes is fine *if you had the budget*; a long tail of small degradations can quietly drain the same amount over two weeks with no single alarming moment, which is part of why watching burn *rate*, not just remaining balance, matters. Stop asking "did something break?" (of course things break) and start asking only: **how much did that cost, and how much is left?**

What counts toward the budget is exactly and only what your SLI spec's "bad events" definition says counts — this ties the budget inseparably back to the precision work of Level 3. If planned maintenance is excluded from valid events in the SLI, it doesn't burn budget either; sloppy counting here erodes trust in the number as a governance tool.

**Prove it:** Compute the error budget for your SLO two ways — bad-event count and equivalent downtime, using a realistic traffic volume — then write a paragraph naming one risky action you'd happily take with a full budget and refuse with an empty one.

---

## Level 6 — Error-Budget Policy: Making the Budget Have Teeth

**Capability:** Write a pre-agreed, tiered, owned policy that turns the budget number into governance.

**Concepts in this level's cluster:** why pre-agreement (not mid-crisis negotiation) is the only kind that works, the three tiers (healthy/low/exhausted) and what changes at each, how tiers dissolve the dev-vs-ops conflict, calibrating thresholds to historical data, the escape hatch, the named owner, and exit criteria.

**Teaching**

A budget everyone admires but no one acts on is theater. What gives it force is an **error-budget policy** — a short document, agreed by *both* engineering and product/business *in advance*, specifying exactly what happens as the budget depletes. "In advance" is non-negotiable, because humans are terrible at negotiating rules mid-crisis: loss aversion, sunk cost, and social pressure all conspire to override cooler judgment when a launch is on the line and the budget is thin. A policy negotiated when the budget was full and nobody had skin in the game reflects everyone's actual values; a policy invented at 11pm before a launch reflects whoever had more political capital that night.

A workable policy uses three named tiers. **Healthy** (a meaningful majority of budget remaining): normal velocity, features ship, risky deploys get standard review — an explicit green light, not just the absence of red. **Low** (budget meaningfully consumed but SLO not yet breached): not a freeze but *friction* — risky changes get mandatory extra review and a verified rollback plan, reliability work gets bumped into the sprint, and stakeholders get notified of status. **Exhausted** (SLO breached or imminent): a **feature freeze** — no new features or risky changes ship, all engineering effort redirects to reliability until the budget recovers to the low threshold. This is the tier most likely to draw pushback, which is exactly why pre-sign-off matters: the engineer isn't blocking a launch out of stubbornness, they're both following a rule both sides already agreed to.

This mechanism is precisely what **dissolves the classic dev-versus-ops conflict** — "should we ship this?" becomes "what does the pre-agreed policy say at this budget level?", replacing a values dispute with a shared, neutral number. It only works if both sides actually signed; an engineering-only policy is a wish, not a governance instrument.

Thresholds must be **anchored to measurement**, not round numbers pulled from intuition — pull twelve months of historical budget consumption, find levels that stayed quiet during genuinely healthy periods and would have triggered during genuinely bad ones, and write the exact threshold precisely enough that two people reading it couldn't disagree about whether it's been crossed.

Two refinements make the policy real rather than a roadblock. An **escape hatch**: a narrow, explicit exception — typically active security vulnerabilities and in-progress-outage mitigations — that ships regardless of tier, with a notification requirement (e.g., owner informed within an hour) so it isn't abused as a loophole for "this feature is really important." And a named **policy owner** — a role, not a person, with the organizational standing to actually call and hold a freeze, plus a backup for when they're unreachable — because a policy nobody enforces is theater again. Finally, **exit criteria**: the freeze lifts when budget recovers to the low threshold *and* the owner makes an explicit declaration that root causes have been addressed — budget recovery alone doesn't auto-lift it, because an automatic exit undermines the sense that governance is actually happening.

**Prove it:** Draft a one-page policy with three tiers and their specific thresholds/actions, a named enforcing owner, an emergency escape hatch, and the one sentence you'd use to get a skeptical product lead to pre-sign it.

---

## Level 7 — Alerting on Symptoms, Not Causes

**Capability:** Page humans only for user-facing pain; use internal causes for diagnosis, not for waking people up.

**Concepts in this level's cluster:** symptom-based vs. cause-based alerts, the four properties every page must pass (urgent, actionable, requires judgment, reflects real impact), alert fatigue as an active destroyer of response quality, and the audit workflow (inventory → classify → score → keep/demote/delete → consolidate → verify thresholds).

**Teaching**

A **symptom-based alert** fires because the user is hurting *right now* — the SLI is violated, requests are failing, latency has crossed a threshold users feel. A **cause-based alert** fires because some internal machine-level condition crossed a threshold — CPU at 85%, a queue backing up, a disk filling. Both are real signals, but they answer different questions: "is the user hurting?" versus "is something inside running hot?" The discipline that prevents most operational misery: **page on symptoms, diagnose with causes.** High CPU that isn't affecting the SLI is not a reason to wake anyone at 3am; it becomes interesting only as a clue *after* a symptom alert says users are already hurting. Wiring every internal thermal probe straight to the siren (to borrow the lesson's smoke-alarm image) means the siren screams for the fridge compressor cycling every night, and after a week of that, nobody gets out of bed for the real fire either.

Every alert that pages a human should pass four tests. **Urgent** — needs action now, not next sprint; urgency is about time-to-harm, not time-to-notice. **Actionable** — there's a concrete step a human takes right now (not "investigate further" in the abstract); if the honest answer to "what does the responder do?" is "look at it and see," it's a notification, not a page. **Requires human judgment** — if the correct response is always the same safe, mechanical sequence, automate it instead of waking a person; the reason to interrupt a human is genuine novelty or ambiguity. **Reflects real user impact** — the connection to user harm must be direct and present, not theoretical and three failure-steps removed. Anything failing one of these four is not a page; it's a ticket, a dashboard panel, or a deletion.

**Alert fatigue** is not merely an annoyance — it actively destroys the detection mechanism itself. After weeks of noisy, non-actionable pages, responders develop, correctly from their statistics, a prior that "pages are probably noise," and they respond to genuine incidents with the same half-asleep dismissal as the forty-seventh CPU spike. This is why cause-based signals shouldn't disappear — they remain essential for diagnosis, feeding **dashboards** (where an engineer, already alerted by a symptom page, drills into cause), **tickets** (a cause metric trending toward eventual user harm — disk filling over two weeks — deserves a human fixing it during business hours, not a 3am page), or **automated remediation** (a cause condition with a safe, known-good mechanical response should be handled by a bot, with the human reviewing the log the next morning).

The **audit workflow**: inventory every alert (name, expression, threshold, current routing); classify each as symptom or cause (can you describe the condition in SLI terms? then it's probably symptom; does it require internal implementation knowledge to interpret? probably cause); score pager-routed alerts against the four properties; assign a decision — **keep** (pager, symptom-based, passes all four), **demote** (dashboard/ticket/chat — cause-based or failing a property), or **delete** (no diagnostic value, redundant, or reliably harmless); **consolidate** duplicate alerts that would co-fire for the same incident, keeping the single highest-level symptom alert and demoting the derivative ones; and finally verify that kept thresholds trace back to the SLO/error-budget math, not to a number someone typed years ago.

**Prove it:** Classify at least six real or realistic alerts as symptom or cause; for each, decide keep/demote/delete and justify against the four properties; name the single symptom-based page you'd keep if allowed only one.

---

## Level 8 — Burn-Rate Alerting on the Error Budget

**Capability:** Alert on the speed of budget consumption, using multiple windows in parallel to catch both spikes and slow leaks.

**Concepts in this level's cluster:** burn rate as a present-tense multiplier, why fixed thresholds fail (ignore duration, ignore the SLO target, fire on blips, miss slow leaks), fast-burn vs. slow-burn alerts, multi-window confirmation to cut false alarms, and the three-way tradeoff (detection time / budget consumed before notification / false-alarm rate).

**Teaching**

A fixed threshold ("page if error rate exceeds 2%") is a blunt instrument: it fires identically whether the badness has lasted thirty seconds (probably noise) or six hours (a genuine slow drain), and it's indifferent to what your actual SLO target implies is dangerous. The better tool is **burn rate**: how fast you're spending the error budget right now, relative to the pace that would exhaust it exactly at the end of the window. Burn rate 1× means sustainable — spend at this rate for the rest of the window and you land at exactly zero remaining, by design. Burn rate 10× means you'll be broke in a tenth of the window; burn rate 60× means hours, not days. Crucially, **burn rate is a present-tense multiplier, not a prediction** — it says "if this continues exactly as it is right now, here's when you hit zero," not "this will definitely get worse."

Fixed thresholds fail in four specific ways burn rate fixes: they ignore duration (folding severity and time into one number), ignore the SLO target (3% error rate is fine against a 99% SLO, catastrophic against 99.99%), fire on transient blips that self-heal and train responders into alert fatigue, and miss slow leaks that sit just above target for weeks and quietly exhaust the whole month's budget while looking harmless minute to minute.

The mature pattern is **multi-window, multi-burn-rate alerting** — running more than one alert rule in parallel because different failure shapes need different lenses. A **fast-burn alert** uses a short window (minutes to an hour) and a high burn-rate threshold, designed to catch acute, high-severity incidents — a bad deploy, a dependency going dark — and page immediately; the short window gives speed, the high threshold filters out a ninety-second retry-storm blip. A **slow-burn alert** uses a long window (hours) and a lower, sustained threshold, designed to catch chronic, moderate degradation — a subtle regression, a slowly worsening dependency — that never trips the fast-burn's high bar but would still exhaust the whole budget over days; this typically routes to a ticket, not a page, since it's urgent-but-not-3am-urgent. The two are complementary, not redundant — each covers a failure shape the other structurally cannot see.

A refinement, **multi-window confirmation**, requires both a short window *and* a slightly longer window to simultaneously exceed the fast-burn threshold before paging — this trades a small amount of detection speed for a meaningful cut in false alarms, because a genuine ongoing incident shows up in both windows while a self-resolving thirty-second spike gets diluted out of the longer one.

Every alerting configuration lives inside an unavoidable **three-way tradeoff**: **detection time** (how fast you learn), **budget consumed before notification** (how much damage accrues before a human is paged), and **false-alarm rate** (how often you're woken for nothing). Tightening any one worsens at least one of the others — shorter windows detect faster but get noisier; higher thresholds cut noise but miss slow leaks; earlier firing on less evidence lowers budget-consumed-before-page but raises false alarms. There is no configuration that optimizes all three; the discipline is writing the tradeoff down explicitly ("we accept ~5% of monthly budget consumed before page for this level of detection speed, given our traffic and on-call response time") rather than leaving it implicit. Thresholds and windows should be derived from *your* SLO window, traffic volume, deploy cadence, and incident-response capability — not copied wholesale from a book's worked example.

**Prove it:** Design a scheme with at least two alerts — for each, the burn-rate multiplier, window length(s), page-vs-ticket routing, and the real-world failure it's meant to catch — plus a paragraph naming the detection-time / budget-consumed / false-alarm tradeoff your choices make.

---

## Level 9 — On-Call, Runbooks, and Dashboards That Answer Questions

**Capability:** Build the human and operational layer so a page leads to calm, fast resolution instead of a panicked archaeology dig.

**Concepts in this level's cluster:** humane on-call design (coverage, follow-the-sun, compensation, the per-shift page cap treated as a reliability bug), the five-part runbook (meaning, confirm-impact, diagnostics, mitigations, escalation), top-down dashboards vs. bottom-up walls of metrics, and blameless postmortems that feed the system.

**Teaching**

A perfect alert that pages the right person about real user pain is still useless if that person, jolted awake, has no idea what it means or where to start. **On-call** must be humane or it self-destructs: a sustainable rotation with a real primary and secondary and a written, tested escalation chain (not "escalate to your manager" as a vague gesture, but a named person with a named number); **follow-the-sun** handoffs across time zones where feasible, with a disciplined written handoff of what happened and what's still open; real compensation for the burden of carrying a pager; and — the concept most teams learn only after something breaks badly — a hard **per-shift page cap** (a reasonable starting point is three to five actionable pages per twelve-hour overnight shift) that you treat as a **reliability bug when exceeded**, not evidence the engineer needs to be tougher. Ten pages a night means Levels 7–8's alert discipline is broken; the fix is fewer, better alerts, never a tougher human.

Two artifacts make a page survivable. A **runbook** is the document opened the moment the alert fires — not comprehensive documentation, but decisive, answering five specific questions: (1) what does this alert mean, in one plain-English paragraph — not a query string; (2) how do I confirm real impact before touching anything, naming two or three specific signals; (3) what are the first three to five diagnostic steps, specific and numbered, not "investigate logs"; (4) what are the known mitigations, ordered least-to-most invasive, each stating what it does, how to execute it, and how to verify it worked (rollback, failover, feature-flag disable are the common shapes); (5) when and how to escalate, with a named person, a named channel, and a time-based trigger so the engineer doesn't have to make a judgment call about whether they're "allowed" to ask for help. **A page without a runbook is a half-finished alert** — you decided to wake someone and told them nothing.

A **dashboard that answers questions** is built backward from the questions an engineer needs answered during an incident, not forward from every metric the system happens to emit. The **top-down** structure has three layers: the first row answers "are users in trouble right now?" (SLIs for key journeys, budget remaining, current burn rate — green means most pages can stop right here); the second layer answers "where is the trouble?" (broken down by region, dependency, or endpoint — narrowing the search); the third layer answers "what is likely causing it?" (the leading cause-based indicators — database latency, queue depth, recent deploys — that belong here, one layer down, never at the top). A **bottom-up** dashboard that opens with infrastructure metrics trains responders to reason about causes before they've even confirmed a symptom exists, wasting time fixing things that were never the problem.

The **blameless postmortem** wraps it all: a structured review that assumes engineers made reasonable decisions given the information and tools available, asking not "who missed this?" but "what about our system made this signal hard to catch?" This isn't moral relativism — it's a recognition that punishing the human who happened to be on call does nothing to close the actual observability or runbook gap, and actively teaches the *next* on-call engineer to hide uncertainty rather than escalate honestly. A useful postmortem has a factual timeline (written within 48 hours, from logs and timestamps, not memory), a quantified impact section tied back to SLO/budget terms, root-cause-and-contributing-factors analysis, a "what went well" section, and — the part that actually matters — **action items**: specific, owned by a named person, tracked to completion, feeding directly back into SLIs, SLOs, runbooks, alerts, and dashboards so the system is measurably smarter after every failure.

**Prove it:** For one alert from Level 8, produce (1) an on-call expectation note (rotation shape, escalation, per-shift page cap), (2) a runbook (meaning, confirm-impact, diagnostics, mitigations, escalation trigger), and (3) a sketch of the top-down dashboard a responder would open.

---

## Level 10 — Composing a Reliability Program That Funds Itself

**Capability:** Assemble every level into one coherent program, scoped correctly, and defend it in the language of cost and trade-off.

**Concepts in this level's cluster:** the coherence chain (each piece load-bearing for the next), service scoping criteria, differentiated rigor for user-facing vs. internal dependencies, the four-question VP defense, and the distinction between having SLOs and running a program.

**Teaching**

The final level isn't a new technique — it's the judgment to assemble everything below into a program where the pieces reinforce each other instead of standing alone. The recurring failure mode is **locally sensible, globally incoherent**: a beautifully precise SLI with no target set for it; an SLO with no one watching the resulting budget; a budget with no policy, so blowing it changes nothing; gorgeous burn-rate alerts pointing at no runbook, paging an on-call rotation already numb from cause-based noise. The fix is to treat each piece as explicitly load-bearing for the next: the SLI measures what users feel → the SLO target comes from measured baseline → the error budget is computed directly from the SLO → the policy gives the budget pre-agreed teeth → burn-rate alerts watch it drain, fast and slow → the alerts point at runbooks → runbooks and alerts feed postmortems → postmortems update the SLI, SLO, runbooks, and policy, closing the loop. Break any single link and everything downstream becomes decorative.

**Master move one is scope**: deciding *which* services even enter the full program, and being explicit about it. A service earns the full treatment if a real user directly feels its failure, if it's a critical dependency of something users feel (an auth service or pricing engine no user ever sees by name but that every user-facing request depends on), or if there's a contractual SLA consequence attached to it. An internal batch job that simply reruns cleanly tomorrow does not need a pager, a burn-rate scheme, or a tiered policy — forcing SLOs onto everything dilutes attention and breeds exactly the alert fatigue the discipline exists to prevent. Rigor should scale with blast radius: a user-facing checkout path gets RUM-based SLIs, p99/p99.9 latency, a tight policy with a real freeze trigger, both fast- and slow-burn alerting, and a tested runbook; an internal auth dependency might get a synthetic-probe availability SLI, p95 latency, a single-tier policy, and only a fast-burn alert (a slow burn there is a product conversation, not an incident); a non-time-sensitive internal pipeline might get a completeness check and a ticket-level alert with no pager and no formal runbook at all.

**Master move two is defense**: being able to sit across from a skeptical VP and answer, in their language, four questions — what reliability are we buying (the SLO, translated into plain-English minutes of badness per month); what are we deliberately *not* buying (why not one more nine, and what would it cost); how does the error budget convert that decision into daily engineering behavior (what changes at each tier, and who decides); and what does an actual budget-exhaustion event look like. If the VP can't answer these, the policy can't be enforced — when the budget drains and engineering says "we need to freeze," an executive who never bought into the framework will simply override it, once, then again, until the policy is understood as advisory and the whole program rots. The single most effective reframe: **reliability is a product feature with a price and a budget, not an absolute or a moral virtue.** "We owe users 100% reliability" sets you up to fail and feel bad about it forever; "we deliver 99.9%, it costs X in engineering time and Y in infrastructure, and we've chosen not to spend Z more for a marginal nine users can't perceive at our current scale" is a defensible, revisable business decision that the budget then enforces day to day.

The difference between *having* SLOs and *running* a program is the difference between a gym membership and a training regimen: a program has a named owner, a cadence (monthly SLO reviews, quarterly scope reviews, postmortems triggered by real budget draws, annual policy reviews), a feedback loop where postmortem learnings actually change the SLI/SLO/runbooks/policy, and genuine business integration where budget status is a first-class input to sprint prioritization, not an afterthought on a dashboard nobody opens.

**Prove it:** Produce an end-to-end reliability-program dossier for a product: which services are in scope and which deliberately aren't (with reasoning); for each in-scope service, its SLI spec, SLO target/window, computed error budget, and a policy tier; the burn-rate alert scheme and on-call/runbook/dashboard layer that backs it; and a 3–4 paragraph plain-English VP defense — what reliability the business is buying, what it's deliberately not buying, and how the budget turns that into daily engineering behavior.

---

## Glossary

- **Actionable alert**: An alert telling the responder exactly what decision to make right now; "wait and see" is not actionable.
- **Alert audit**: A periodic review of every alert asking whether each is still urgent, actionable, and distinct — pruning duplicates and noise before they erode trust.
- **Alert fatigue**: The state where excessive low-signal pages train engineers to ignore or reflexively dismiss the pager — the single biggest enemy of responsive on-call.
- **Allowed failure**: The complement of the SLO target — the fraction of events permitted to be bad before the objective is violated.
- **Availability SLI**: An SLI measuring the fraction of requests that received a successful (non-error) response.
- **Blameless postmortem**: An incident review focused on what happened and why the system allowed it, not on assigning personal fault.
- **Budget consumption**: The fraction of the error budget spent so far in the current window.
- **Budget remaining**: The inverse of consumption — allowed failure not yet spent; high remaining signals permission to take risk, low signals time to stabilize.
- **Budget tier (healthy / low / exhausted)**: The three bands of an error-budget policy, each triggering different engineering and product behavior.
- **Burn rate**: The speed of error-budget consumption relative to the rate that would exactly exhaust it by window's end; 1× is sustainable, 10× exhausts it in a tenth of the window.
- **Burn-rate multiplier**: The numeric factor defining "fast" vs. "slow" burn thresholds.
- **Calendar window**: A measurement window resetting on a fixed calendar boundary; easy to report, but creates a coast-to-the-reset incentive near the boundary.
- **Cause-based alert**: An alert firing on an internal machine condition (CPU, queue depth); useful for diagnosis, wrong as a primary page trigger.
- **Correctness SLI**: An SLI measuring whether responses are semantically right, not merely status-code successful.
- **Dashboard that answers questions**: A dashboard designed around the specific questions asked during an incident, not a flat wall of every available metric.
- **Detection time**: Elapsed time between degradation onset and alert firing.
- **Dev-versus-ops conflict**: The structural tension between shipping-speed and stability incentives, resolved by making reliability a shared quantified constraint.
- **Durability SLI**: An SLI measuring the probability that written data can still be read back correctly later.
- **Error budget**: The total quantity of allowed failure derived from the SLO over the window — a countable resource, not a forbidden zone.
- **Error-budget policy**: The written, pre-approved document specifying mandatory actions at each budget tier.
- **Escalation path**: The pre-agreed sequence of contacts notified if the primary responder can't resolve an incident in time.
- **Escape hatch**: A policy clause allowing narrow, defined risky actions (security fixes, active-outage mitigations) even during a freeze.
- **False-alarm rate**: The proportion of pages that fire with no real user-facing problem; the primary driver of alert fatigue.
- **Failover**: Shifting traffic from a failing component to a healthy replica — a mitigation, not a root-cause fix.
- **Fast-burn alert**: A short-window, high-threshold burn-rate alert catching acute, high-severity incidents; typically pages immediately.
- **Feature freeze**: The state, triggered by an exhausted budget, where no new features or risky changes ship until reliability recovers.
- **Fixed-threshold alert**: An alert firing on an absolute metric value regardless of duration or SLO context; blunter than burn-rate alerting.
- **Follow-the-sun**: An on-call model rotating responsibility across time zones so engineers are only on-call during local waking hours.
- **Freshness SLI**: An SLI measuring how recently served data was updated.
- **Good events**: The subset of valid events meeting the success criteria — the SLI's numerator.
- **Health-check exclusion**: Removing synthetic/internal probe traffic from SLI calculations so it doesn't artificially inflate the number.
- **Latency SLI**: An SLI measuring response-time distribution, typically expressed at a percentile.
- **Long tail**: The slow/failed portion of a distribution invisible in averages but disproportionately impactful.
- **Mean vs. percentile**: The mean hides outlier magnitude; percentiles directly expose the slowest N% of requests.
- **Measured baseline**: Historical SLI performance used to anchor a defensible SLO target.
- **Measurement vantage point**: Where SLI data is collected (RUM, load balancer, server, synthetic probe) — different points see different failure modes.
- **Measurement window**: The time span over which SLI data is aggregated for a compliance verdict.
- **Mitigation**: Any action reducing user impact during an incident without necessarily fixing root cause.
- **Multi-window multi-burn-rate alerting**: Evaluating burn rate over at least two windows simultaneously to catch both spikes and slow leaks while suppressing noise.
- **Number of nines**: Shorthand for availability targets (99.9% = three nines); each additional nine roughly divides allowed downtime by ten and raises cost sharply.
- **On-call rotation**: The schedule determining who responds to pages, designed for sustainable, fairly distributed burden.
- **Page**: A high-urgency, immediate-response alert reserved for present, real user impact requiring human judgment.
- **Per-shift page cap**: A limit on pages per shift; exceeding it signals an alerting problem, not a tougher-engineer problem.
- **Percentile (p99, p99.9)**: The value below which a given percentage of observations fall; higher percentiles characterize worst-case experience.
- **Policy owner**: The named role accountable for enforcing, updating, and declaring the lift of an error-budget policy.
- **Real-user monitoring (RUM)**: Performance/error telemetry from actual user clients, capturing the full end-to-end experience.
- **Reliability**: The continuous ratio of good events to total events for a system, scoped to a specific population and interaction — never a binary.
- **Reliability as a product feature**: Framing reliability as a costed, deliberate product decision, not an absolute virtue.
- **Reliability program**: The full organizational system connecting scoping, SLIs, SLOs, budgets, policy, alerting, on-call, and postmortems into one coherent, owned practice.
- **Rollback**: Reverting to a previously known-good deployment; usually the fastest mitigation for a regression caused by a code change.
- **Rolling window**: A continuously advancing measurement window with no calendar reset.
- **Runbook**: A document tied to a specific alert telling the responder what it means, how to confirm impact, first diagnostics, mitigations, and when to escalate.
- **Service Level Agreement (SLA)**: An external contract with consequences, set looser than the internal SLO to provide headroom.
- **Service Level Indicator (SLI)**: The precise, measured ratio of good events to valid events — a fact, not a target.
- **Service Level Objective (SLO)**: The internal, chosen reliability target for an SLI over a window — a commitment, not a contract.
- **Service scoping (SLO eligibility)**: Deciding which services deserve the full SLO/budget/alerting machinery.
- **Slow-burn alert**: A long-window, moderate-threshold burn-rate alert catching sustained, quiet degradation.
- **SLO target**: The numeric threshold defining SLO success; a deliberate choice informed by baseline and user expectations, not a technical ceiling.
- **Symptom-based alert**: An alert firing on user-facing degradation, the correct trigger for pages regardless of internal cause.
- **Throughput SLI**: An SLI measuring whether a service successfully processed the required rate/volume of work.
- **Ticket vs. page**: The routing decision between queued work (ticket) and immediate interrupt (page).
- **Top-down dashboard**: A dashboard organized from user-facing health down through causes, so a responder drills only as deep as necessary.
- **Uptime**: A coarse, colloquial reachability measure that misses partial degradation, latency, and correctness failures.
- **User-facing vs. internal dependency**: The distinction driving how much SLO rigor a service deserves.
- **Valid events**: The full denominator set for an SLI, with justified inclusions and exclusions.
- **Velocity vs. reliability tradeoff**: The fundamental tension the error budget makes explicit and quantitative — remaining budget funds speed, an exhausted budget demands caution.
