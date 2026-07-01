# SLOs, Error Budgets & Alerting — What To Do When the Numbers Move

A guided ladder from "is the service up?" all the way to running a reliability program that funds its own velocity. Each rung names the concept cluster, orients you to the core ideas, and ends in a concrete handle — a small artifact that forces you to do the reasoning rather than nod along. Work them in order: every rung leans on the vocabulary and the hard truths established below it. The single thread running through all ten is this — perfect reliability is impossible and undesirable, so the entire job is to *decide how good is good enough, measure it from the user's side, spend the gap as a budget, and wake a human only when a human is the only thing that can help.*

---

## Rung 1 — [Beginner] Reliability Is a Number, Not a Vibe

**Cluster: Why "up or down" is the wrong frame**

Ask a fresh engineer "is the service up?" and they'll check whether the homepage loads from their laptop. But a real distributed service is never cleanly up or down. At any instant it's serving most users fine, returning errors to a few, and crawling for a handful behind a slow database shard in one region. "Up" is a comforting binary draped over a fundamentally analog reality. The honest question is not *whether* it works but *what fraction of the things users tried actually worked* — successful requests over total requests, good page loads over total page loads. Reliability is a ratio, and once you see it that way, the whole field opens up: you can have 99.9% of it, you can measure it, you can set a target for it, and you can fall short of it without the site being "down."

The second half of the lesson is that **100% is the wrong target** — not just hard, but wrong. The cost of each additional nine grows roughly exponentially, while the user's ability to *perceive* the improvement vanishes: nobody can tell 99.99% from 100%, especially since their own flaky wifi and overloaded phone inject more failure than your backend does. Chasing perfection burns money and engineering time that would help users more if spent on features. So the goal is never "make it perfect"; it's "make it as reliable as users actually need, and not one expensive nine more." That single reframe — reliability as a tunable number with a cost — is the foundation everything else is built on.

**Handle:** Pick one service or app you know. Write a half-page note that (1) states why "is it up?" fails to capture its real reliability, (2) proposes a ratio-based definition of "working" for it (good things over total things, in plain words), and (3) argues in two sentences why 100% would be the wrong target for it specifically.

---

## Rung 2 — [Beginner] SLI, SLO, SLA — Three Words That Are Not Synonyms

**Cluster: The vocabulary that makes the rest possible**

These three acronyms get used interchangeably by people who should know better, and the confusion is fatal because they live at three different layers. An **SLI**, a Service Level *Indicator*, is a measurement — the actual number coming off your system, like "the proportion of requests served successfully in under 300 milliseconds." It's a fact about reality. An **SLO**, a Service Level *Objective*, is a target *you* choose for that indicator over a defined window — "99.9% of those requests, measured over the trailing 28 days." It's a decision, an internal goal you hold yourself to. An **SLA**, a Service Level *Agreement*, is a contract with a *customer* that carries consequences — refunds, service credits, a breach clause — if you miss it. It's a promise with money attached.

The relationship between them is the whole point. You measure the SLI, you aim at the SLO, and you promise the SLA — and the SLA is always set *looser* than the SLO. If you can internally hit 99.9% (your SLO), you promise the customer maybe 99.5% (your SLA), so that a bad week erodes your internal goal long before it breaches a contract that costs you money or trust. Promising customers exactly what you can barely achieve is how you end up paying out credits every quarter. And an SLA with no tighter internal SLO behind it is flying blind: you'll only learn you're about to breach when you've already breached. Getting these three straight, and getting their ordering right, is the literacy test for everything downstream.

**Handle:** For one concrete service, write all three for the same dimension of reliability: the SLI (the precise measurement), the SLO (your internal target and window), and the SLA (the looser external promise and its consequence). Add one sentence explaining why your SLA number sits below your SLO number.

---

## Rung 3 — [Novice] Writing an SLI That Measures the User's Experience

**Cluster: Turning a wish into a measurable specification**

"The service should be fast and reliable" is a feeling, not an SLI. The work of this rung is to compress that feeling into a specification precise enough that two engineers computing it from the same logs get the same number. Every good SLI has the same skeleton: a ratio of **good events** to **valid events**. So you must define, exactly, three things. What is an *event* (one HTTP request? one page load? one batch job run?). What makes an event *good* (status code 200–299 *and* served in under 300 ms? the answer was correct? the data was less than five minutes stale?). And what is the *valid* set you divide by — which events count at all (you exclude load-balancer health checks, requests the client cancelled, and traffic that isn't really user traffic, because including them lies in both directions).

The classic SLI categories give you a menu: **availability** (did the request succeed?), **latency** (was it fast enough?), **correctness** (was the answer right?), **freshness** (how stale is the data?), **throughput** (is the pipe wide enough?), and **durability** (did we lose the data?). Most services need two or three of these, not all six. Two truths sharpen the spec. First, **latency must be a percentile, never a mean** — the average can be a comfortable 80 ms while your p99 is a brutal 4 seconds, and it's the slow tail where your most frustrated, often most valuable, users actually live. Second, **the vantage point changes the truth**: measured at the load balancer you miss the network and the client; measured with real-user monitoring in the browser you capture what the human actually felt but add noise. You choose the vantage point deliberately, knowing what each one hides.

**Handle:** Write a complete SLI specification for one user journey, in this exact form: *event definition*, *"good" criteria* (with concrete thresholds and status codes), *"valid" set* (what's included and explicitly excluded), the *percentile* if it's a latency SLI, and the *measurement vantage point*. One paragraph. It must be precise enough that someone else could compute the number from your logs.

---

## Rung 4 — [Novice] Choosing a Target and Sizing the Window

**Cluster: Picking a number you can defend**

Now you have an SLI; what target do you set for it? The wrong move is to pick a round, aspirational number — "let's say four nines" — because it sounds impressive. The right move is to **start from measured reality**: instrument the SLI, watch it for a few weeks, see where it actually sits, and set the SLO at or just below current sustained performance. This does two things. It gives you a target you're already meeting (so the budget is real, not perpetually blown from day one), and it lets you *tighten* over time as you earn it, which is far healthier than promising a number you can't hit and being underwater forever. A target should be a commitment you can keep this quarter, not a billboard.

The **window** — the time span over which you evaluate the SLO — is the other lever, and it quietly shapes behavior. A **short window** (say a few days) reacts quickly and resets quickly: one bad afternoon dominates it, then it forgives fast. A **long window** (28 or 30 days, often chosen to match a billing cycle) is stable and resistant to noise, but it also means a single bad day lingers in the math for a month, and it forgives slowly. **Rolling** windows (always "the last 28 days") give continuous evaluation; **calendar** windows (this month, resetting on the 1st) align with business reporting but create a perverse incentive to coast at month-end once the budget's spent. Whichever you pick, you should be able to translate the target into the concrete failure it permits — "99.9% over 28 days" is roughly 40 minutes of total badness a month — and then sanity-check: can the business survive that, and can the team realistically achieve it?

**Handle:** For your SLI from Rung 3, choose an SLO target and a window, and justify both in writing: state the measured baseline you're anchoring to, the window length and whether it's rolling or calendar (with the incentive consequence), and translate the target into the concrete amount of allowed failure it implies over that window. End with one sentence on whether that amount is survivable.

---

## Rung 5 — [Intermediate] The Error Budget: Unreliability You're Allowed to Spend

**Cluster: The reframe that turns a target into a currency**

Here is the conceptual hinge of the entire discipline, and it's deceptively simple. If your SLO is 99.9%, then the remaining **0.1% is not a forbidden zone — it's a budget**. It's the amount of failure you are explicitly *allowed* to incur over the window before anyone should be alarmed. Flip the SLO and you get the error budget: 100% minus the objective, expressed as a quantity of bad events or minutes of downtime. For a service handling ten million requests in the window, a 99.9% SLO means an error budget of ten thousand failed requests. That budget is a real, countable thing you can watch deplete in a dashboard.

The power of the reframe is what it does to decision-making. Reliability and velocity are usually framed as enemies — developers want to ship, operators want stability — but the error budget converts that fight into accounting. **Budget remaining is permission to take risk.** When you have lots of budget left, you ship aggressively, run the risky migration, do the chaos experiment, because you can afford a little failure. When the budget is nearly spent, you slow down and protect what's left. A single bad deploy might burn a week's budget in ten minutes, and that's *fine if you had the budget* — that's literally what it's for. The skill is to stop treating every incident as equally catastrophic and start asking the only two questions that matter: how much of the budget did that cost, and how much is left? That turns reliability from a source of anxiety into a managed resource.

**Handle:** For your SLO from Rung 4, compute the error budget two ways: as an absolute count of allowed bad events over the window (using a realistic traffic volume), and as an equivalent amount of downtime/minutes. Then write a short paragraph describing one risky thing you'd happily do with a full budget and would refuse with an empty one — making the "budget = permission to take risk" idea concrete.

---

## Rung 6 — [Intermediate] Error-Budget Policy: Making the Budget Have Teeth

**Cluster: Pre-agreed rules so the number actually governs behavior**

An error budget that everyone admires but no one acts on is theater. The thing that gives it force is an **error-budget policy**: a short, written document, agreed by *both* engineering and the product/business side *in advance*, that says exactly what happens as the budget depletes. The "in advance" is non-negotiable, and the reason is human nature. In the calm of a planning meeting, both sides can agree that "if we blow the budget, features pause until we're stable." In the heat of a live outage with a launch deadline looming, no one can negotiate that fairly — the loudest or most senior voice wins, and the budget becomes meaningless. You write the rules before you need them, precisely so the rules can be enforced when you do.

A workable policy is **tiered**. Budget healthy (plenty remaining): teams ship freely, take normal risks. Budget low (a defined threshold consumed): risky changes get extra review, the on-call load gets scrutiny, reliability work gets prioritized into the next sprint. Budget exhausted (SLO breached for the window): a **feature freeze** — no new features ship, engineering effort goes entirely to reliability until the service is comfortably back in the black. This is the mechanism that finally dissolves the ancient dev-versus-ops war, because the decision is no longer "whose opinion wins" but "what does the shared number say." Two refinements make it real: an explicit **escape hatch** for genuine emergencies (a security fix ships even during a freeze), and a named **owner** with the authority to actually enforce the freeze — because a policy nobody enforces is back to theater.

**Handle:** Draft a one-page error-budget policy for your service. Include at least three tiers (healthy / low / exhausted) with the specific consumption thresholds that trigger each and the concrete actions each tier mandates, the named owner who enforces it, and the emergency escape hatch. Write the one sentence you'd use to get a skeptical product lead to sign it *before* the next incident.

---

## Rung 7 — [Advanced] Alerting on Symptoms, Not Causes

**Cluster: Paging humans for user pain, diagnosing with everything else**

With budgets and policy in place, the question becomes: *when do we actually wake someone up?* The defining discipline here is the split between **symptom-based** and **cause-based** signals. A symptom is the user hurting *right now* — the SLI is being violated, requests are failing, the page is slow. A cause is a machine-internal condition — CPU is pegged, a queue is backing up, a disk is 90% full. The rule that prevents most operational misery is: **page humans on symptoms, use causes for diagnosis.** High CPU is not a reason to wake someone at 3 a.m. — if the SLI is fine, who cares? It becomes interesting only as a clue *after* a symptom alert tells you users are hurting. Alerting on causes is how you end up paged for a disk that would've been fine, while a subtle latency regression that's actually frustrating users slips by because no single machine looked unhealthy.

Every alert that pages a human should pass four tests: it is **urgent** (needs action now, not next week), **actionable** (there's something a human can do), **requires human judgment** (if a script could fix it, automate it instead of paging), and **reflects real user impact**. Anything failing those tests is not a page — it's a ticket, a dashboard panel, or a deletion. The failure mode this guards against is **alert fatigue**: when the pager cries wolf a dozen times a night for things that didn't matter, responders are *trained* to swipe it away half-asleep, and the one page that genuinely mattered gets the same dismissive swipe. A noisy alert set is not just annoying; it actively destroys your ability to respond to real incidents. The advanced skill is auditing an existing pile of alerts and ruthlessly cutting it — demoting, merging, and deleting until every remaining page earns its interruption.

**Handle:** Take a real or realistic alert set (at least six alerts) and classify each as symptom-based or cause-based. For each, decide: keep as a page, demote to a ticket/dashboard, or delete — and justify the call against the four properties (urgent, actionable, judgment, user impact). End with the single symptom-based page you'd keep if you were allowed only one.

---

## Rung 8 — [Advanced] Burn-Rate Alerting on the Error Budget

**Cluster: Alerting on how fast you're spending, not a fixed line**

A fixed error-rate threshold ("page if error rate exceeds 2%") is a blunt instrument: it fires the same whether you're in mild trouble or catastrophic trouble, and it can't tell a brief harmless blip from a slow, grinding erosion. The superior tool is the **burn rate** — the speed at which you are consuming the error budget, expressed as a multiplier. A burn rate of 1× means you're spending the budget at exactly the pace that would exhaust it precisely at the end of the window — sustainable, by definition. A burn rate of 10× means you're spending ten times too fast and will be broke in a tenth of the window. Alerting on burn rate ties the page directly to *how much trouble you're actually in*, which is exactly what you want a human woken for.

The mature pattern is **multi-window, multi-burn-rate** alerting. You run more than one alert in parallel. A **fast-burn** alert watches a short window (minutes) for a very high burn rate (say tens of times normal) and pages immediately — this catches the catastrophic spike, the bad deploy eating the budget in real time. A **slow-burn** alert watches a long window (hours) for a modest-but-sustained burn rate — this catches the quiet, persistent leak that a single threshold would never notice because at any given minute it looks almost fine, yet over hours it's draining you dry. The design tradeoff you're balancing is a three-way tension between **detection time** (how fast you're told), **budget consumed before notification** (how much damage before you act), and **false-alarm rate** (how often you're woken for nothing). Tighter, faster alerts catch more but cry wolf more; the multi-window approach lets you get fast response to real emergencies *and* quiet patience for noise, by requiring the short window to confirm what the long window suspects.

**Handle:** Design a multi-window, multi-burn-rate alert scheme for your SLO. Specify at least two alerts: for each, give the burn-rate multiplier, the window length(s), whether it pages or just tickets, and — in plain words — what real-world failure that alert is meant to catch. Add a paragraph naming the detection-time / budget-consumed / false-alarm tradeoff your choices make.

---

## Rung 9 — [Expert] On-Call, Runbooks, and Dashboards That Answer Questions

**Cluster: The human and operational layer that turns a page into a fix**

A perfect alert that pages the right person about real user pain is still useless if that person, jolted awake, has no idea what the alert means or where to start. This rung builds the human layer so a page leads to a calm, fast resolution instead of a panicked archaeology dig. **On-call** must be *humane* or it self-destructs: a sustainable rotation, explicit escalation paths to a secondary and beyond, follow-the-sun or sane handoffs so nobody's woken every night, real compensation, and — critically — a hard cap on pages per shift that you treat as a *reliability bug* when exceeded. If on-call is being paged ten times a night, that's not a tough rotation; it's a broken system, and the fix is fewer/better alerts (Rungs 7–8), not a tougher human.

Two artifacts make the page survivable. A **runbook** is the document the responder opens when the alert fires: what this alert actually means, how to confirm there's real impact, the first few diagnostic steps, the known mitigations (restart this, fail over to that, roll back the deploy), and exactly when to escalate. A page without a runbook is a half-finished alert — you've decided to wake someone but not told them what to do. And **dashboards that answer questions**, not dashboards that display every metric: a good dashboard is built top-down to answer "are users in trouble, and if so, where?" — SLIs and budget burn at the top, then the handful of likely causes one layer down, so a responder reads it like a decision tree instead of squinting at a wall of two hundred graphs. Wrapping it all is the **blameless postmortem**: after an incident, you analyze what happened without hunting for someone to punish, and you feed the lessons back into the SLOs, the alerts, the runbooks, and the dashboards — so the system gets measurably smarter after every failure instead of just accumulating scar tissue.

**Handle:** Produce three linked artifacts for one alert from Rung 8: (1) a short on-call expectation note (rotation shape, escalation, the per-shift page cap you'd treat as a bug); (2) a runbook for that specific alert (meaning, confirm-impact step, first diagnostics, known mitigations, escalation trigger); and (3) a sketch of the top-down dashboard layout a responder would open — what's at the top, what's one layer down, and the question each section answers.

---

## Rung 10 — [Master] Composing a Reliability Program That Funds Itself

**Cluster: Synthesis — making every piece reinforce the others**

The final rung isn't a new technique; it's the judgment to assemble everything below into one coherent program where the choices reinforce each other instead of working at cross-purposes. The recurring failure is a setup that's locally sensible and globally incoherent: a beautifully precise SLI nobody set a target for; an SLO with no error budget anyone watches; a budget with no policy, so blowing it changes nothing; gorgeous burn-rate alerts pointing at no runbook, paging an on-call rotation already numb from cause-based noise. Coherence means the SLI measures what users feel, the target comes from data, the budget is computed from the target, the policy gives the budget teeth, the alerts watch the budget burning, the runbooks tell on-call what the alerts mean, and the postmortems feed all of it back. Each piece is load-bearing for the next.

The master move is two-fold. First, **scope**: decide *which* services even deserve this machinery. A critical user-facing payment path needs the full program; an internal batch job that's fine to rerun tomorrow does not, and forcing SLOs onto everything just dilutes attention and breeds the very alert fatigue you're trying to kill. You set different rigor for user-facing versus internal dependencies and you're explicit about it. Second, **defense to the business**: you can sit across from a skeptical VP and explain, in their language, exactly what reliability the company is *buying* (the target, and what it costs in engineering time and infrastructure), what it is deliberately *not* buying (the expensive extra nines users can't perceive), and how the error budget converts that decision into the daily behavior of every engineer — shipping fast when healthy, freezing when not. You treat reliability as a product feature with a price and a budget, not as an absolute or a moral virtue, and you can show the numbers that prove the trade is sound. That's the difference between *having* SLOs and *running* a reliability program.

**Handle:** Produce an end-to-end "reliability program dossier" for a non-trivial product of your choice. It must contain: which services get SLOs and which deliberately don't (with the reasoning); for each in-scope service, its SLI spec, SLO target and window, computed error budget, and a tier of its budget policy; the symptom-based burn-rate alert scheme and the on-call/runbook/dashboard layer that backs it; and a 3–4 paragraph plain-English defense you could deliver to a skeptical VP — what reliability the business is buying, what it's deliberately not buying, and how the budget turns that into daily engineering behavior.
